# 02 — Separation of Concerns and Dependency Direction

> **Discipline:** `02-Python Programming & DSA/`  
> **Stage:** `01-Programming & Computational Thinking/`  
> **Category:** `C04-Software Design, Architecture and Package Engineering/`  
> **Module:** `16-Software-Design-Principles-Patterns-and-Library-API-Design/`  
> **Subcategory:** `SC01-Design-Principles-Layers-and-Dependency-Boundaries/`  
> **Lesson:** `16.02` | **Python teaching baseline:** 3.13 | **Level:** foundational → applied architecture reasoning

## 1. Purpose, prerequisites and learning path

In lesson 16.01 you compared a calculation that also handled delivery with smaller cooperating components. You learned that cohesion describes how well responsibilities belong together and coupling describes how much components depend on one another. This lesson turns those ideas into a concrete architectural skill: deciding **which code should know about which other code**.

Imagine that a report currently reads amounts from a CSV file. Tomorrow a notebook needs the same calculation with in-memory values. If the calculation requires a filename, every caller inherits a storage decision that it may not need. If the CSV reader imports a command-line module for configuration, simply importing the reader may trigger unintended application startup. The problem is not merely that there are too many lines. The problem is where knowledge and dependencies are located.

You will learn to identify concerns, establish contracts, draw source dependency graphs, trace runtime collaborations, diagnose import cycles, select a sensible dependency direction, and verify that an input source can be replaced without rewriting the business rule. This prepares you for the later lessons on side effects (16.03), layered boundaries (16.04), and dependency injection (16.15). It also supports the module project, a plugin-based task runner. Here we stay within one Python process; distributed architecture, advanced plugin discovery and full interface lifecycle engineering are later work.

### 1.1 Learning outcomes

By the end, you should independently be able to:

- Classify requirements by concern and explain the responsibility of each function, class and module.
- Identify direct, transitive, explicit and hidden dependencies, and distinguish an import graph from a call or data-flow graph.
- Explain Python compilation, module initialization, import caching and runtime collaboration at the depth necessary to reason about design.
- Identify volatile decisions and stable behavioral contracts; propose a justified boundary around a changeable implementation.
- Draw source dependency arrows and runtime arrows for both a direct design and an interface-based design.
- Diagnose a circular import from a traceback and repair its architectural cause rather than merely postponing it.
- Implement a small CSV-backed report and replace its source with an in-memory implementation without editing the calculation.
- Test behavior, error propagation and a narrowly defined source dependency policy; show that a deliberate violation is detected.
- Explain when an ordinary function is sufficient, when an interface is useful, and why additional layers may be wasteful.

### 1.2 Prerequisite diagnostic

| Curriculum owner | Required knowledge | Remediation if uncertain |
|---|---|---|
| C01 Modules 01 and 04 | Decomposition, contracts, function arguments, return values and callables | Write a function receiving another function; draw the two calls. |
| C02 Modules 06–07 | Exceptions, `with`, paths, CSV and CLI basics | Read a synthetic two-row file using `csv.reader`; handle a missing path deliberately. |
| C03 Module 10 | Classes, composition and object state | Create an object that calls a method on another object. |
| C03 Module 11 | Type annotations and structural protocols | Explain why matching a method signature does not guarantee matching behavior. |
| C03 Module 12 | Resource cleanup and ownership | Explain why a file opened with `with` is closed on exception. |
| C04 Module 08 | Modules, regular packages, absolute imports, `-m`, main guard, local environments | Import a module twice in a fresh interpreter and predict top-level execution. |
| C05 Module 09 | Unit tests, independent expectations and debugging | Write a test for a known result and a specific exception. |
| C04 16.01 | Coupling, cohesion, SRP, DIP, simplicity and trade-offs | Identify two independent change drivers in a report function. |

Before proceeding, answer: (a) Does `from x import y` call `y`? (b) Can a module import another module without calling a function from it? (c) Does a type hint validate external data? (d) If a class receives an object as a constructor argument, must its source import the object's concrete class? Answers: no, yes, no, and no. If these are not intuitive, reproduce examples from the corresponding prerequisite before beginning the lab. This lesson assumes no experience with architecture frameworks.

### 1.3 How to study

Read Sections 2–6, drawing each graph yourself. Predict the cycle failure in Section 6 before running it. In Sections 7–9 establish a baseline and execute the refactor and tests. Then attempt Section 10 independently before consulting feedback. Finish the project, review and mastery activities. Suggested workload: 4–6 focused hours, plus independent practice and remediation. Time spent is not evidence of mastery.

## 2. Separation of concerns from first principles

A **concern** is an identifiable aspect of a system that matters to someone: a business rule, input representation, storage decision, presentation requirement, authorization policy or operational diagnostic. **Separation of concerns (SoC)** means organizing software so that distinct aspects can be understood and changed with minimal unintended impact on others. A **responsibility** is what a particular component is accountable for. A concern can be implemented across cooperating components; a component can own multiple closely related responsibilities. Do not equate a concern mechanically with a class or file.

Think of a restaurant: a recipe determines what is prepared, procurement obtains ingredients, and the server delivers the meal. A change in supplier should not rewrite the recipe. But creating a separate employee role for every teaspoon of an ingredient would make a small kitchen inefficient. Good separation reflects actual change and coordination needs.

### 2.1 Identify responsibilities from requirements

Consider these requirements for a local report:

| Requirement | Concern | Reason it may change | Proposed owner |
|---|---|---|---|
| Read one-column CSV input | External representation | Header or delimiter policy | CSV source |
| Sum nonnegative integers | Domain rule | Business definition of valid amount | Calculation |
| Obtain amounts and return a total | Use-case coordination | Workflow changes | Report service |
| Select CSV or memory and display a number | User interaction and configuration | CLI or notebook interface changes | Entry point |
| Surface missing or invalid input | Error behavior | Recovery requirements | Source, domain and caller each own their part |

The error concern crosses several components. The source detects representation errors, the domain rejects invalid amounts, and the application decides how to communicate failures. Separating concerns does not mean every concern lives in one file. It means ownership is clear and duplication of decisions is intentional or eliminated.

A **component boundary** is an agreement about what a caller may use and what the implementation can change independently. The agreement includes arguments, returned values, errors, relevant state and side effects. A filename, directory or class alone cannot enforce that agreement. Python's underscore naming conventions communicate non-public intent but do not create an access-control sandbox.

### 2.2 How to identify a useful boundary

1. Describe the behavior users actually need, independent of implementation.
2. Identify different stakeholders, policies or expected changes.
3. Highlight details of representation, libraries, globals and external resources.
4. Group closely related decisions; name components by their purpose rather than vague names such as `utils` or `manager`.
5. Specify what crosses each boundary and which side owns the decision.
6. Compare the cost of keeping the code together against the cost of another interface and its tests.
7. Verify the predicted change with a real modification. If a boundary creates only forwarding code and no useful constraint, reconsider it.

### 2.3 SoC, SRP, cohesion and coupling

| Concept | Question it answers |
|---|---|
| Separation of concerns | Which different aspects should we reason about separately? |
| Single Responsibility Principle | Which coherent change driver should this component answer to? |
| Cohesion | Do the contents of this component belong together? |
| Coupling | What knowledge or behavior from another component must remain compatible? |
| Dependency direction | Which component's source relies on which other component or contract? |

A function that validates and sums amounts can be cohesive if both operations implement the same report policy. A function that opens a CSV, computes a sum, chooses the display format and emails the report has independent change drivers. Splitting it may be helpful. However, separating the validation condition into five unrelated classes would not necessarily improve cohesion or maintainability.

Maintainability is not measured solely by file count or the number of dependencies. Useful indicators include the scope of a change, the number and kind of contracts affected, the ease of writing isolated tests, understandable errors, and the time required to safely review a change. These are observations, not universal numerical targets.

### 2.4 Cross-cutting concerns

Logging, validation, security and observability often touch several parts of a program. A useful design assigns each action to the component that has enough context. For example, the parser knows why a row is malformed; the use case knows which operation failed; the CLI knows what message is suitable for the caller. Avoid logging the same exception at every boundary or exposing raw data in diagnostics. A shared helper may be appropriate for one common policy, but a universal global utility object often hides dependencies. A boundary is not a security guarantee; permission enforcement and threat modeling belong to the applicable security lessons.

## 3. Dependencies: what code knows and needs

A **dependency** exists when one unit relies on another unit, contract, resource or assumption to compile, initialize, execute or preserve its promised behavior. A direct dependency is relied on immediately. A transitive dependency is reached through another component. A dependency may exist without an explicit import (a method passed as an argument, a global variable, a file format, an environment variable, an assumption about ordering).

### 3.1 Function, class and module dependencies

Create a temporary `small_example.py` and run `python small_example.py` from its directory. Predict the two outputs first.

```python
# file: small_example.py

def valid_amount(value: int) -> bool:
    return type(value) is int and value >= 0


def total(values: tuple[int, ...]) -> int:
    if not all(valid_amount(value) for value in values):
        raise ValueError("expected nonnegative integers")
    return sum(values)


class Report:
    def __init__(self, values: tuple[int, ...]) -> None:
        self.values = values

    def run(self) -> int:
        return total(self.values)


if __name__ == "__main__":
    print(Report((4, 6)).run())
    print(total(()))
```

Expected stdout:

```text
10
0
```

`Report.run` directly calls `total`; `total` directly calls `valid_amount`, `all` and `sum`. At the class level, `Report` relies on the calculation. At the module level, all these names are defined in one file and there is no inter-module import edge between them. **The level of the graph matters.** A call graph and a module dependency graph will not look the same.

The generator in `all(...)` short-circuits when validation fails. Empty input passes `all` and has sum zero. The exact-type check deliberately rejects `bool` and integer subclasses; the teaching contract requires built-in integers. The example raises one `ValueError` for invalid elements; the larger exercise later distinguishes invalid types from invalid values explicitly. Type annotations alone do not enforce either contract.

| Dependency kind | Example | Design implication |
|---|---|---|
| Explicit source dependency | `from domain import total` | Easy to locate by reading source. |
| Explicit runtime collaborator | `source.load()` on a parameter | Concrete implementation need not be imported by the caller. |
| Hidden state | `total()` reads a mutable global list | Callers and tests may be affected by invisible state. |
| Data/schema dependency | A CSV reader expects `amount` header | The producer and consumer must agree on representation. |
| Temporal dependency | Calling `connect` before `read` | Correctness requires an ordering contract. |
| Transitive dependency | `cli` imports `service`, which imports `domain` | A change in the domain may affect the CLI indirectly. |

A method call is a real dependency even when there is no import. Removing imports alone does not make a program decoupled. A string-based service locator, for example, can hide dependencies without removing them. Explicit contracts and composition are preferred when they make the dependency easier to understand.

### 3.2 What exactly does a dependency arrow mean?

Throughout this lesson the notation **A → B means A's source relies on B** when the diagram is marked *source*. When marked *runtime*, the arrow means A calls or invokes B. Return values and data flow are described separately. This convention avoids ambiguity: some graph algorithms and build tools draw dependencies in the opposite direction.

```text
Source graph (module imports):

cli.py ──> service.py ──> domain.py
```

`cli` is a direct dependent of `service`; `domain` is a transitive dependency of `cli`. `domain` has no dependency on `cli` in this graph. A change to a stable domain implementation might leave both unchanged; a breaking domain contract can affect both. An arrow is a relationship, not a promise that a change will propagate.

### 3.3 Python compilation, import-time and runtime

Python is not simply an interpreter that ignores compilation. For ordinary Python source, CPython compiles source into code objects containing bytecode and executes those code objects. Importing a module can cause code to be loaded and executed. The Python language does not require every implementation to use CPython's bytecode details. Module 27 owns interpreter internals; here the architectural distinction is enough.

| Phase | What can occur | Example |
|---|---|---|
| Source parsing/compilation | Syntax checks; code objects prepared | A syntax error prevents ordinary execution of the file. |
| Import-time execution | Module-level statements run; names are bound | `from service import ReportService` loads/initializes a module as needed and binds a name. |
| Function or method execution | Function body runs when called | `ReportService.run()` calls `source.load()`. |
| Static analysis | Separate tools inspect source/type relationships without ordinary application execution | A checker can analyze annotations and imports before running the app. |

`import` is an executable statement, not merely a declaration. Top-level statements typically run when a module is first successfully imported into a fresh interpreter; ordinary subsequent imports use the cached module in `sys.modules`. Definitions themselves are statements: class bodies execute when the class is defined, and decorators/default expressions may run when definitions execute. Function bodies normally execute when called. Module-level imports can therefore create startup dependencies even when the imported names are never used in a function.

An import inside a function delays the actual import until that statement executes; the source still relies on that other module. `if TYPE_CHECKING:` can guard imports used for static analysis; that does not erase the design/type-level dependency. Annotation evaluation in Python 3.13 may require the relevant names unless postponed or quoted. Do not use import deferral or annotation tricks to conceal a boundary violation. Use them only when justified and tested. Python 3.13 behavior is the teaching baseline, not a guarantee for every future version.

### 3.4 Three graphs for one program

| Graph | Nodes | Edges | Question |
|---|---|---|---|
| Source dependency graph | Files, packages or symbols | Import/reference to a contract | Which source code knows about which? |
| Runtime collaboration graph | Actual objects/functions | Calls or messages | Who executes whom for this input? |
| Data-flow graph | Steps or data stores | Movement of information | Where does input originate and where does output go? |

An import graph alone does not show execution frequency, object lifetimes, conditional call paths or data sensitivity. A single execution trace cannot reveal all source dependencies. You need both when reviewing architecture.

## 4. Dependency direction and change stability

The goal is to avoid making important policies unnecessarily dependent on decisions that change for unrelated reasons. In this example the calculation is more stable than the source format. That is a working assumption, not a universal law: a fast-moving business rule can change more often than a well-established file format. Stable means a contract is intentionally relied upon and changes are controlled; it does not mean code never changes.

### 4.1 Direct dependency: acceptable when requirements are simple

```text
Source: report.py ──> csv
Runtime: report() calls csv.reader, then sum
```

If the only requirement is one disposable CSV report, a single function may be the simplest correct design. It has a concrete dependency and that is not intrinsically wrong. It is a problem when callers now need the same policy without CSV, or when testing the calculation requires filesystem fixtures for every case.

### 4.2 Separating policy from mechanism

Policy describes what must be true (the sum of nonnegative amounts). Mechanism describes how a particular input is obtained (CSV parsing or memory). Move the policy into a plain function accepting ordinary values. The source converts external representation to those values. A caller chooses the source and invokes the policy.

```text
Source dependency (simple composition)

          main.py
         /       \
        v         v
    csv_source   domain

Runtime and data movement:
main calls csv_source.load() -> values returned to main
main calls domain.total(values) -> result returned to main
```

This already permits reuse. A service and protocol are not mandatory. Use this simple design when the workflow is small and there is no need to substitute collaborators inside a coordinating component.

### 4.3 Interface-based boundaries and dependency inversion

Suppose a use case called `ReportService` needs to obtain values from different sources itself. Directly creating `CsvSource` inside its constructor ties it to that implementation. Instead give it a narrow behavioral contract: `load() -> tuple[int, ...]`. The service owns the requirement; the CSV and memory sources satisfy it. This applies the Dependency Inversion Principle (DIP) from 16.01: important policy relies on a suitable abstraction instead of knowing a volatile concrete mechanism.

```text
BEFORE (source):
  service ──> csv_source ──> csv/pathlib
  service ──> domain

AFTER (source, arrows denote imports):
  cli ──> service ──> contracts
   │         └──────> domain
   └────> sources ──> csv/pathlib

Behavioral conformance (not an import arrow):
  CsvSource    - - satisfies - -> AmountSource
  MemorySource - - satisfies - -> AmountSource
```

The sources use structural typing: they do not need to import or inherit `AmountSource`. If you explicitly inherit or annotate with the contract, draw that source dependency too. The conceptual dependency on the expected behavior is still present. The important rule is that `service` does not import the concrete sources.

The **composition root** is the small assembly point that knows which implementations to construct and connect. Here it is the CLI's `main()` function. It is allowed to import the service and concrete sources. It is not a global locator that other modules secretly consult.

### 4.4 Source direction versus runtime direction

```text
Source dependencies                    Runtime calls for CSV input

cli -> service -> contracts             main() -> CsvSource(...)
cli -> sources                           main() -> ReportService(source)
service -> domain                        main() -> service.run()
                                                   ├-> source.load()
                                                   └-> total_amounts(values)
```

At runtime the service calls `CsvSource.load`. At source level it does not import `CsvSource`. A method lookup on the actual supplied object resolves the implementation dynamically. The source graph is not reversed simply because a callback runs. Data travels back from `load` to the service, then the service passes the values to the domain function. **Control flow, data flow and source knowledge are distinct.**

### 4.5 A contract is more than its shape

`Protocol` describes a structural interface for static type checking. A class with the necessary compatible methods can satisfy a protocol without inheriting it. A method returning the wrong values, performing undocumented actions or raising unexpected errors may have a matching name and signature while violating the behavioral agreement. Tests must cover semantics. In ordinary Python calls, annotations do not enforce types or verify the contract; adding `@runtime_checkable` would provide only limited structural checks, not behavioral validation. We do not use it here.

For `AmountSource` the contract will state that `load` returns a tuple of built-in integers, may return an empty tuple, does not apply the nonnegative domain rule, and propagates input failures. Negative integers are representable data but invalid under the calculation policy. The service propagates the source and domain failures instead of turning them into zero. Keep stable behavior and changes explicit.

Dependency inversion is a design principle; passing the source into the service is one mechanism (dependency injection). A container is not needed. Detailed injection and lifetime choices are covered in lesson 16.15, and layered design in 16.04.

### 4.6 When not to invert a dependency

Do not write a protocol for `sum`, `len`, or every standard-library call simply to avoid all concrete dependencies. A small function accepting values already provides a useful boundary. If there is one stable local implementation, no substitution need, and no testability problem, the cost of an extra interface may exceed the benefit. For the two-source use case an interface makes a present requirement explicit. If a future source changes the meaning of the values, an adapter alone cannot guarantee correct behavior: revisit the contract.

## 5. Architectural dependency analysis

### 5.1 Build an import graph manually

For each project module, list the imported internal modules, including conditional and function-local imports. Then list important non-import dependencies separately (globals, environment, callbacks, formats, state assumptions). Give each source node a unique name and use one arrow convention consistently. Inspect `__init__.py` as well: re-exports and initialization can introduce hidden edges.

| Module | Direct internal imports | Direct external imports | Hidden/behavioral assumptions |
|---|---|---|---|
| `cli` | `service`, `sources` | `argparse`, `pathlib` | Input choice, output convention |
| `service` | `contracts`, `domain` | None | Source contract and failure propagation |
| `contracts` | None | `typing` | `load` semantics |
| `domain` | None | None | Exact built-in integer values |
| `sources` | None | `csv`, `pathlib` | File dialect, path, encoding |

If `cli` imports `service` and `service` imports `domain`, the graph contains two edges. It does not need a direct `cli -> domain` edge unless that import actually exists. At this level a package initializer and standard-library internals can be recorded separately; be explicit about scope rather than claiming a complete dependency graph for the interpreter.

### 5.2 Analyze the graph

- **Fan-out:** count of distinct direct outgoing edges in the chosen graph. High fan-out may mean coordination or too many unrelated concerns. `cli` has two direct internal imports in the example.
- **Fan-in:** count of distinct direct incoming edges. A widely used domain may have high fan-in and should protect its contract. High fan-in is not automatically a defect.
- **Reachability:** whether one node can reach another through edges. `cli` can reach `domain` transitively.
- **Cycle:** a path from a node back to itself. A directed acyclic graph (DAG) has no directed cycles. Acyclicity alone does not guarantee appropriate direction: a domain importing an unrelated CLI can still be wrong even if no cycle exists.

These simple counts are graph-specific observations. Do not invent a mandatory threshold. A composition root is expected to know more concrete implementations than the domain. An import with a broad dependency can be more costly than several imports of stable interfaces.

### 5.3 Change-impact worksheet

For each proposed requirement, predict which components must change, which contracts might break, and which tests to rerun.

| Change request | Expected source edits | Evidence |
|---|---|---|
| Accept an in-memory source instead of CSV | `sources`/entry-point assembly; no calculation edit | Same output for equivalent values; domain unchanged |
| Permit negative amounts | Domain and its documented policy/tests; review callers | Boundary test now deliberately changes; this is a feature change, not a pure refactor |
| Change CSV header | CSV source and representation tests | Domain test suite unaffected |
| Change CLI label | CLI and integration expectations | Domain and source behavior unchanged |
| Change `load` return type | Contract, implementations, service assumptions and callers | Contract suite and migration review |

A structural assertion can guard the first prediction; behavior tests guard the result. A design is not proven superior merely because the graph is smaller. A stable but unsuitable abstraction may cause widespread changes when its contract must evolve.

## 6. Circular dependencies and import-time failures

### 6.1 Why cycles occur

A circular source dependency can exist at the function, class or module level. Python imports deserve special attention because module-level statements execute during initialization. Python places a module object in `sys.modules` before executing its body; this allows recursive imports to find the object rather than repeatedly creating it. If the second module attempts to access a name that has not yet been defined, the import can fail. Some cyclic imports succeed when names are accessed only after both modules initialize, so a cycle is a design risk, not a guarantee of an exception.

### 6.2 Guided negative example — reproduce a circular import

In a new temporary directory (not the report package), create these two files. This is intentionally broken. Do not copy it into a production package.

```python
# file: cycle_a.py
from cycle_b import label


def calculate() -> int:
    return 10


def show() -> str:
    return label(calculate())
```

```python
# file: cycle_b.py
from cycle_a import calculate


def label(value: int) -> str:
    return f"Total: {value}"


def default_label() -> str:
    return label(calculate())
```

Run in a fresh interpreter:

```bash
python -c "import cycle_a"
```

Expected: nonzero exit and `ImportError` because `calculate` is not yet bound in `cycle_a`. The traceback identifies the circular import path; the message may mention a partially initialized module or suggest renaming a module, depending on the interpreter and environment. Diagnose the import sequence, not just the wording. The failure is a successful observation of the negative exercise, not a successful import.

Trace:

```text
import cycle_a
  └─ initialize cycle_a; execute import of cycle_b
      └─ initialize cycle_b; execute from cycle_a import calculate
          └─ cycle_a is present but calculate has not been bound
             -> ImportError
```

`calculate` is not inherently broken. The initialization order creates the failure. Moving its definition above the import may hide this particular symptom, but the two files still depend on each other.

### 6.3 Repair the direction, not just the symptom

Here the calculation and formatting are independent concerns. Move the calculation to a neutral module and let a coordinator assemble both. Replace the two broken files and add the third in the temporary directory only.

```python
# file: cycle_core.py

def calculate() -> int:
    return 10
```

```python
# file: cycle_b.py
from cycle_core import calculate


def label(value: int) -> str:
    return f"Total: {value}"


def default_label() -> str:
    return label(calculate())
```

```python
# file: cycle_a.py
from cycle_b import label
from cycle_core import calculate


def show() -> str:
    return label(calculate())
```

```bash
python -c "from cycle_a import show; from cycle_b import default_label; print(show()); print(default_label())"
```

Expected stdout:

```text
Total: 10
Total: 10
```

The source graph is now `cycle_a -> cycle_b`, `cycle_a -> cycle_core`, `cycle_b -> cycle_core`. `cycle_core` imports neither caller. The previous `default_label` behavior remains available. A further simplification might move the default composition into a single entry point, but that would change its public location and is unnecessary for this repair. Do not place all shared code into one enormous common module. Extract only a genuine shared decision or contract.

### 6.4 Other troubleshooting cases

| Symptom | Investigate | Correction |
|---|---|---|
| `ImportError` for partially initialized module | Trace the first and repeated imports, locate missing binding | Extract stable responsibility or invert dependency; retest in fresh interpreter |
| `ModuleNotFoundError` | Interpreter, package path, command working directory, name typo | Use correct project root/environment; follow Module 08 installation guidance |
| Imports work from IDE but not shell | IDE-injected paths or interpreter mismatch | Reproduce from documented entry command |
| Import prints output or opens a file | Top-level statements and package initializers | Move application startup to explicit entry point; do not perform I/O just to import |
| Cycle disappears with local import | Source still contains dependency | Reassess architectural direction; use deferred import only for justified initialization needs |
| Module name matches a standard library module | Inspect module origin in a trusted local project | Rename the colliding file, avoid patching `sys.path` as a shortcut |

Do not run unknown repositories merely to inspect imports. Start with source reading; importing untrusted Python executes code. The temporary examples above are local and authored for this lesson.

## 7. Guided practical exercise — baseline, boundary and refactor

**Difficulty:** intermediate. **Objective:** make source selection independent of calculation while preserving existing behavior for the CSV use case. **Prerequisites:** Sections 2–6. **Tools:** Python 3.13, a text editor, a terminal; standard library only. No pip installs, external network, databases, credentials or cloud services are needed. The exercises use small synthetic files and can run offline.

### 7.1 Requirements and contracts

The input CSV has exactly one header field `amount` and one field per subsequent row. Header-only input is a valid empty report. Missing header, empty physical row, wrong field count, invalid integer text or malformed CSV detected by `csv.reader(..., strict=True)` raises `ValueError`. Fields are converted with Python's `int()` (so surrounding whitespace and a leading `+` are accepted; this is not a strict decimal-text validation schema). The parser uses the default CSV dialect and does not claim to validate every CSV dialect or external schema. Encoding is UTF-8; decode errors and missing-file/permission errors propagate. Negative integer input raises `ValueError` in the domain. The calculation accepts a tuple of exact built-in integers and returns an integer sum, including zero for an empty tuple. Non-tuples or wrong element types raise `TypeError`. Do not silently drop rows or treat any failure as a zero total. The CLI prints the result on success and does not attempt a custom error presentation policy in this lesson; unhandled errors produce a nonzero exit and traceback. Production error handling and resource limits are separate requirements.

These are intentionally narrow teaching requirements; they are not a complete financial CSV schema. Values are unitless counts, not floats or currency. Inputs are small trusted fixtures; do not use untrusted large files, personal data or arbitrary paths supplied by strangers. The file source owns the handle it opens and must close it even on failure. The service does not own file handles.

### 7.2 Prepare a disposable workspace

Create a new empty folder named `lesson16_02_work` outside the curriculum tree. Use your editor to create the paths shown. The lesson itself is the only curriculum file being delivered; all scripts here are temporary exercise files, not additions to the official project tree.

```text
lesson16_02_work/
├── amounts.csv
├── legacy_report.py
├── concern_demo/
│   ├── __init__.py
│   ├── contracts.py
│   ├── domain.py
│   ├── sources.py
│   ├── service.py
│   └── cli.py
└── tests/
    ├── test_behavior.py
    └── test_boundaries.py
```

From the workspace root, run `python --version` and confirm it reports Python 3.13.x; use `python3` or `py -3.13` consistently if that is your installed command. You may use `python -m venv .venv` and invoke `.venv/bin/python` on POSIX or `.venv\Scripts\python.exe` on Windows instead of `python` below. This optional environment is for dependency hygiene, not execution isolation. No package installation is necessary. The flat package layout is deliberate for a small local exercise; it is not an installed distribution test. Run module commands from the workspace root.

In `amounts.csv` put the following UTF-8 text:

```csv
amount
4
6
0
```

### 7.3 Baseline: a combined CSV report

A working baseline is important because refactoring must be distinguished from changing behavior. First write the expected outputs on paper: the total of 4, 6 and 0 is 10; a header-only file gives 0; negative values and malformed rows must not yield a result.

```python
# file: legacy_report.py
import csv
from pathlib import Path


def report_from_csv(path: Path) -> int:
    values: list[int] = []
    try:
        with path.open(encoding="utf-8", newline="") as stream:
            rows = csv.reader(stream, strict=True)
            if next(rows, None) != ["amount"]:
                raise ValueError("expected amount header")
            for row in rows:
                if len(row) != 1:
                    raise ValueError("expected one field per row")
                values.append(int(row[0]))
    except csv.Error as exc:
        raise ValueError("malformed CSV") from exc
    for value in values:
        if value < 0:
            raise ValueError("amount cannot be negative")
    return sum(values)


if __name__ == "__main__":
    print(report_from_csv(Path("amounts.csv")))
```

```bash
python legacy_report.py
```

Expected stdout: `10`. The function is not bad because it is short or uses CSV. It is bad for the new two-source requirement because its input is a path and a caller cannot reuse its calculation without reading a file. Parsing, validation and aggregation share one scope. Note the ordering: read and parse all rows, then reject negative values, then sum. Preserve this ordering for equivalent CSV input; changing it can change which error is reported first when multiple errors are present.

### 7.4 Split the concerns

Create an empty `concern_demo/__init__.py` file. It deliberately performs no re-exports or startup actions. Use the four code blocks below as complete files.

```python
# file: concern_demo/contracts.py
from typing import Protocol


class AmountSource(Protocol):
    """Load integer data; representation/IO errors propagate.

    Return a tuple of built-in integers, possibly empty. Negative
    integers are data and will be checked by the domain. Do not
    translate a failed load into an empty tuple.
    """

    def load(self) -> tuple[int, ...]:
        ...
```

```python
# file: concern_demo/domain.py

def total_amounts(values: tuple[int, ...]) -> int:
    """Sum nonnegative built-in integers without external I/O."""
    if type(values) is not tuple:
        raise TypeError("expected a tuple of integers")
    for value in values:
        if type(value) is not int:
            raise TypeError("expected built-in integers")
        if value < 0:
            raise ValueError("amount cannot be negative")
    return sum(values)
```

```python
# file: concern_demo/sources.py
import csv
from pathlib import Path


class CsvSource:
    def __init__(self, path: Path) -> None:
        self.path = path

    def load(self) -> tuple[int, ...]:
        values: list[int] = []
        try:
            with self.path.open(encoding="utf-8", newline="") as stream:
                rows = csv.reader(stream, strict=True)
                if next(rows, None) != ["amount"]:
                    raise ValueError("expected amount header")
                for row in rows:
                    if len(row) != 1:
                        raise ValueError("expected one field per row")
                    values.append(int(row[0]))
        except csv.Error as exc:
            raise ValueError("malformed CSV") from exc
        return tuple(values)


class MemorySource:
    def __init__(self, values: tuple[int, ...]) -> None:
        if type(values) is not tuple:
            raise TypeError("expected a tuple of integers")
        if any(type(value) is not int for value in values):
            raise TypeError("expected built-in integers")
        self._values = values

    def load(self) -> tuple[int, ...]:
        return self._values
```

```python
# file: concern_demo/service.py
from concern_demo.contracts import AmountSource
from concern_demo.domain import total_amounts


class ReportService:
    def __init__(self, source: AmountSource) -> None:
        self._source = source

    def run(self) -> int:
        return total_amounts(self._source.load())
```

**Walkthrough:** `contracts.py` describes the minimum source behavior needed by the service. `domain.py` knows only Python values and business validation. `sources.py` owns concrete representation and acquisition decisions. Both source classes satisfy the contract structurally, so they need not import it. `service.py` coordinates one load and one calculation and owns neither source selection nor formatting. `MemorySource` validates the tuple at construction so its `load` produces valid representation; it intentionally accepts negative built-in integers. The domain still validates its own independent entry point and can detect some broken source implementations. This is not comprehensive validation of every possible collaborator behavior.

The file parser duplicates the baseline while the baseline is retained for comparison. In a real migration retire obsolete implementation after preserving its supported caller contract; keeping two implementations indefinitely risks divergence. Converting a list to a tuple preserves the input order and makes the returned collection immutable (its elements are built-in integers). No file access occurs in source constructors. `with` closes the file before returning or propagating an error. A source class is not required to inherit a base class for Python to dispatch its method.

### 7.5 Assemble the application

```python
# file: concern_demo/cli.py
import argparse
from pathlib import Path

from concern_demo.service import ReportService
from concern_demo.sources import CsvSource, MemorySource


def main() -> int:
    parser = argparse.ArgumentParser(description="Local amount report")
    parser.add_argument("--csv", type=Path, help="trusted local CSV fixture")
    args = parser.parse_args()
    if args.csv is None:
        service = ReportService(MemorySource((4, 6, 0)))
    else:
        service = ReportService(CsvSource(args.csv))
    print(service.run())
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

```bash
python -m concern_demo.cli --csv amounts.csv
python -m concern_demo.cli
```

Each command is expected to print `10` followed by a newline and exit with status 0. The second command deliberately uses a fixed synthetic in-memory sample, not arbitrary user input. The entry point constructs dependencies only after argument parsing. `-m` runs the named module using Python's module machinery; the main guard prevents ordinary import from invoking `main`.

### 7.6 Runtime dry run

| Step | CSV input | Memory input |
|---|---|---|
| 1 | `main()` parses `--csv amounts.csv` | No CSV argument |
| 2 | Constructs `CsvSource` with a path | Constructs `MemorySource` with `(4, 6, 0)` |
| 3 | Passes object into `ReportService` | Same service, different object |
| 4 | `run` calls the actual object's `load` | `load` returns stored tuple |
| 5 | File opened, header and rows parsed, handle closed | No file opened |
| 6 | Domain receives `(4, 6, 0)` | Same values |
| 7 | Domain validates and returns `10` | Same result |
| 8 | CLI prints `10` | Same result |

For a missing file, the source raises `FileNotFoundError`; the domain never runs and the CLI does not print a successful total. For a CSV with header `amount` and a single row `-1`, parsing succeeds, but the domain raises `ValueError`. This distinction helps debugging: identify the earliest boundary where the contract fails. No blanket exception suppression is used.

### 7.7 Cost and limitations

Let `n` be the number of small bounded-size integer fields in a valid CSV, and `b` the input text length. The parser processes input and stores `n` integer values. Under a bounded-size integer model it takes O(b + n) time and O(n) storage for values (in addition to parser/row buffers); the tuple conversion temporarily allocates another O(n) reference array. The domain validates then sums in O(n) time and O(1) auxiliary slots under the same model. Arbitrary-size integer parsing, arithmetic and result bit length can change those costs. The baseline also materializes the list; the refactor adds tuple allocation and a small fixed amount of object/method overhead. No measured latency or memory improvement is claimed. If the data were large or untrusted, streaming, input limits and careful numeric constraints would need separate design and tests; this lesson is not that solution.

The main benefit is change locality and testability, not raw speed. The service currently performs one line of coordination. In a program where the caller can do `total_amounts(source.load())` directly, remove the service and possibly the protocol; the interface-based version here is useful to illustrate the observed two-source requirement and separate source-selection logic from use-case policy. Do not copy its structure indiscriminately.

## 8. Verify behavior and boundaries

### 8.1 Design the test oracle before executing

For each requirement record an independent expected result. Do not calculate the expected value with the production function or reuse its validation logic. Keep these expected values and tests unchanged during refactoring. For the baseline comparison, use the same fixture in both implementations and assert each result against the independently derived answer. A baseline may itself contain a bug; agreement alone is not enough.

| Case | Expected |
|---|---|
| Values 4, 6, 0 | 10 |
| Header only or empty tuple | 0 |
| Single zero | 0 |
| `-1` | `ValueError` |
| Wrong field count, blank row, wrong header or malformed quote | `ValueError` |
| Non-integer text | `ValueError` |
| Negative row followed by invalid integer text | Representation error before domain rejection |
| Missing file | `FileNotFoundError` |
| Invalid UTF-8 | `UnicodeDecodeError` |
| Tuple containing `True` | `TypeError` |
| Source fails | Propagate failure; no successful result |
| CLI CSV and memory | stdout `10` and exit 0 |
| CLI missing file | nonzero exit; no successful stdout |
| Forbidden domain import | Architecture test fails even if behavior tests pass |

### 8.2 Automated behavioral tests

Create `tests/test_behavior.py`. It uses `TemporaryDirectory` so fixtures are isolated and cleaned up. Tests intentionally exercising invalid data are negative fixtures, not recommended application code. `unittest` assertions remain active regardless of Python optimization mode.

```python
# file: tests/test_behavior.py
import subprocess
import sys
import tempfile
import unittest
from pathlib import Path
from typing import cast

from concern_demo.domain import total_amounts
from concern_demo.service import ReportService
from concern_demo.sources import CsvSource, MemorySource
from legacy_report import report_from_csv


class FailingSource:
    def load(self) -> tuple[int, ...]:
        raise OSError("fixture unavailable")


class RecordingSource:
    def __init__(self) -> None:
        self.calls = 0

    def load(self) -> tuple[int, ...]:
        self.calls += 1
        return (2, 3)


class BehaviorTests(unittest.TestCase):
    def setUp(self) -> None:
        self.temp = tempfile.TemporaryDirectory()
        self.addCleanup(self.temp.cleanup)
        self.path = Path(self.temp.name) / "amounts.csv"

    def write(self, text: str) -> None:
        self.path.write_text(text, encoding="utf-8", newline="")

    def test_normal_csv_parity(self) -> None:
        self.write("amount\n4\n6\n0\n")
        self.assertEqual(report_from_csv(self.path), 10)
        self.assertEqual(ReportService(CsvSource(self.path)).run(), 10)

    def test_empty_csv_parity(self) -> None:
        self.write("amount\n")
        self.assertEqual(report_from_csv(self.path), 0)
        self.assertEqual(ReportService(CsvSource(self.path)).run(), 0)

    def test_memory_replacement(self) -> None:
        self.assertEqual(ReportService(MemorySource((4, 6, 0))).run(), 10)
        self.assertEqual(ReportService(MemorySource(())).run(), 0)

    def test_domain_zero(self) -> None:
        self.assertEqual(total_amounts((0,)), 0)

    def test_domain_negative(self) -> None:
        with self.assertRaisesRegex(ValueError, "negative"):
            total_amounts((-1,))

    def test_domain_wrong_type(self) -> None:
        with self.assertRaises(TypeError):
            total_amounts((True,))
        # Deliberate invalid input; cast affects static typing only.
        with self.assertRaises(TypeError):
            total_amounts(cast(tuple[int, ...], [1]))
        with self.assertRaises(TypeError):
            MemorySource((True,))

    def test_negative_csv_parity(self) -> None:
        self.write("amount\n-1\n")
        with self.assertRaisesRegex(ValueError, "negative"):
            report_from_csv(self.path)
        with self.assertRaisesRegex(ValueError, "negative"):
            ReportService(CsvSource(self.path)).run()

    def test_bad_csv_parity(self) -> None:
        for text in ("", "other\n1\n", "amount\n\n", "amount\n1,2\n",
                     "amount\nabc\n", 'amount\n"1\n'):
            with self.subTest(text=text):
                self.write(text)
                with self.assertRaises(ValueError):
                    report_from_csv(self.path)
                with self.assertRaises(ValueError):
                    ReportService(CsvSource(self.path)).run()

    def test_error_precedence(self) -> None:
        # Parsing the entire representation precedes domain validation.
        self.write("amount\n-1\nnot_an_int\n")
        for report in (lambda: report_from_csv(self.path),
                       lambda: ReportService(CsvSource(self.path)).run()):
            with self.assertRaisesRegex(ValueError, "invalid literal"):
                report()

    def test_int_text_policy(self) -> None:
        self.write("amount\n +2 \n3\n")
        self.assertEqual(report_from_csv(self.path), 5)
        self.assertEqual(ReportService(CsvSource(self.path)).run(), 5)

    def test_missing_file(self) -> None:
        with self.assertRaises(FileNotFoundError):
            report_from_csv(self.path)
        with self.assertRaises(FileNotFoundError):
            ReportService(CsvSource(self.path)).run()

    def test_bad_encoding(self) -> None:
        self.path.write_bytes(b"amount\n\xff\n")
        with self.assertRaises(UnicodeDecodeError):
            report_from_csv(self.path)
        with self.assertRaises(UnicodeDecodeError):
            ReportService(CsvSource(self.path)).run()

    def test_source_failure_propagates(self) -> None:
        with self.assertRaisesRegex(OSError, "fixture unavailable"):
            ReportService(FailingSource()).run()

    def test_source_called_once(self) -> None:
        source = RecordingSource()
        self.assertEqual(ReportService(source).run(), 5)
        self.assertEqual(source.calls, 1)

    def test_cli_paths(self) -> None:
        self.write("amount\n4\n6\n0\n")
        for args in ([], ["--csv", str(self.path)]):
            with self.subTest(args=args):
                result = subprocess.run(
                    [sys.executable, "-m", "concern_demo.cli", *args],
                    capture_output=True, text=True, timeout=5, check=False,
                )
                self.assertEqual(result.returncode, 0, result.stderr)
                self.assertEqual(result.stdout, "10\n")
                self.assertEqual(result.stderr, "")

    def test_cli_failure(self) -> None:
        result = subprocess.run(
            [sys.executable, "-m", "concern_demo.cli", "--csv", str(self.path)],
            capture_output=True, text=True, timeout=5, check=False,
        )
        self.assertNotEqual(result.returncode, 0)
        self.assertEqual(result.stdout, "")
        self.assertIn("FileNotFoundError", result.stderr)

    def test_quiet_import(self) -> None:
        result = subprocess.run(
            [sys.executable, "-c", "import concern_demo.cli; import legacy_report"],
            capture_output=True, text=True, timeout=5, check=False,
        )
        self.assertEqual(result.returncode, 0, result.stderr)
        self.assertEqual(result.stdout, "")
        self.assertEqual(result.stderr, "")
```

`setUp` creates one temporary directory per test method and registers cleanup even if the test raises. `subTest` checks multiple related cases without reporting them as distinct test methods. `subprocess.run` executes the same interpreter, captures output and uses a finite timeout; it does not invoke a shell. `check=False` is deliberate because tests assert exit status explicitly, including expected failures. The import test checks output and status, not the absence of every possible side effect. Inspect code for hidden actions as well. The cast is a targeted test-only way to pass a deliberately invalid object; it does not convert the list into a tuple. Never use it to bypass application validation.

Run from the workspace root:

```bash
python -m unittest discover -s tests -p test_behavior.py -v
```

Expected: 17 test methods, all pass. Subtests add cases without changing that count. If a test fails, read the full traceback, locate the first violated contract and correct the implementation, not the independent expected answer. The command's exit code must be zero for a successful run.

### 8.3 Architectural tests: enforce a narrow source policy

Behavior tests alone cannot reveal a dependency that is imported but never used. A source policy is a separate requirement. For this deliberately small, regular, flat package, choose the following allowed internal and external imports. We enforce exact absolute module names, including imports in nested functions or conditions. Relative imports and `from concern_demo import ...` are excluded from this exercise's policy to avoid ambiguous resolution. This is a local design decision, not a general Python restriction.

```text
__init__ -> none
contracts -> typing
domain -> none
sources -> csv, pathlib
service -> concern_demo.contracts, concern_demo.domain
cli -> argparse, pathlib, concern_demo.service, concern_demo.sources
```

`ast` parses source to an abstract syntax tree without executing the module. `ast.walk` traverses the tree; `ast.Import` records imported module names and `ast.ImportFrom` records a source module and relative level. Use this to compare actual syntax against the policy. You are reusing a standard-library inspection tool, not implementing a Python import resolver. Keep the check small and restricted to these known files.

```python
# file: tests/test_boundaries.py
import ast
import unittest
from pathlib import Path


PACKAGE = Path(__file__).resolve().parents[1] / "concern_demo"
ALLOWED = {
    "__init__": set(),
    "contracts": {"typing"},
    "domain": set(),
    "sources": {"csv", "pathlib"},
    "service": {"concern_demo.contracts", "concern_demo.domain"},
    "cli": {"argparse", "pathlib", "concern_demo.service", "concern_demo.sources"},
}


def violations(module: str, source: str) -> list[str]:
    allowed = ALLOWED[module]
    found: list[str] = []
    for node in ast.walk(ast.parse(source)):
        if isinstance(node, ast.Import):
            for alias in node.names:
                if alias.name not in allowed:
                    found.append(f"line {node.lineno}: {alias.name}")
        elif isinstance(node, ast.ImportFrom):
            target = "." * node.level + (node.module or "")
            if node.level or target not in allowed:
                found.append(f"line {node.lineno}: {target}")
    return found


class BoundaryTests(unittest.TestCase):
    def test_module_inventory(self) -> None:
        files = {path.stem for path in PACKAGE.glob("*.py")}
        self.assertEqual(files, set(ALLOWED))

    def test_allowed_imports(self) -> None:
        for module in ALLOWED:
            with self.subTest(module=module):
                source = (PACKAGE / f"{module}.py").read_text(encoding="utf-8")
                self.assertEqual(violations(module, source), [])

    def test_checker_detects_forbidden_import(self) -> None:
        self.assertEqual(
            violations("domain", "from concern_demo.sources import CsvSource\n"),
            ["line 1: concern_demo.sources"],
        )

    def test_checker_detects_nested_import(self) -> None:
        source = "def hidden():\n    import csv\n"
        self.assertEqual(violations("domain", source), ["line 2: csv"])

    def test_checker_detects_relative_import(self) -> None:
        self.assertEqual(
            violations("service", "from . import sources\n"),
            ["line 1: ."],
        )
```

Run the entire suite:

```bash
python -m unittest discover -s tests -v
```

Expected: 22 test methods all pass. The boundary tests deliberately test the checker itself, including a forbidden import, a function-local import, and a relative import. The inventory assertion avoids silently ignoring additional top-level Python files. It is not a complete package inventory check for nested packages, and it does not resolve re-exports, dynamic `importlib`/`__import__`, execution of code strings, import hooks, runtime monkey patching, data or temporal dependencies. The policy assumes a trusted, fixed, flat package, uses no dynamic imports in the actual example, and requires manual review for those bypasses. AST success is not security isolation or proof of correctness. A general architecture linter or graph tool is outside this lesson.

### 8.4 Demonstrate rejection of a real dependency regression

1. Record the successful test output and preserve the original `domain.py` in your editor's local history or a separate temporary backup outside the package. Do not modify the official curriculum or an existing repository.
2. Insert this intentionally forbidden line at the beginning of the disposable `concern_demo/domain.py`: `from concern_demo.sources import CsvSource`. It is unused, so the normal results should not change. The resulting graph is still acyclic, demonstrating why acyclicity is not enough.
3. Run the complete test command. Predict the result: the `test_allowed_imports` subtest for `domain` fails and the process exits nonzero. The behavioral tests should still pass because the source module has no startup effects in this example.
4. Restore the original file and rerun the suite. All 22 methods must pass again. Record expected versus actual outcomes for baseline, mutation, and restoration. If the mutation unexpectedly passes, stop and inspect the test policy; do not weaken the test to obtain green results.

As a separate optional behavioral regression, in a disposable copy change the domain's `< 0` condition to `<= 0`. Predict that `test_domain_zero` and other zero-containing cases reject it. Restore and retest. Never change the expected zero result just to pass the mutation.

### 8.5 Static checking and reproducibility

If Module 08's reviewed Ruff and mypy environment is already available, record their versions and run the approved project configuration or these local read-only checks:

```bash
ruff --version
ruff check concern_demo legacy_report.py tests
mypy --version
mypy --python-version 3.13 concern_demo
```

Do not install tools solely to complete the core exercise. The test-only negative fixtures may intentionally violate static assumptions; production checks should remain strict and exclusions documented. No global ignores, autofixes or unreviewed dependency installation. Record `Not run` if tools are unavailable; do not confuse static analysis with runtime testing. No wheel, lockfile, package publication or installed-package behavior is claimed here. The relevant installation standards belong to Modules 08 and 22.

### 8.6 Troubleshooting the exercise

| Symptom | Likely cause | Investigation |
|---|---|---|
| `Ran 0 tests` | Wrong working directory or discovery pattern | Check filenames, command, and test discovery output; zero tests is not acceptance |
| `ModuleNotFoundError: concern_demo` | Wrong workspace or interpreter | Run from root, confirm exact directory names and `__init__.py` |
| `TypeError: expected a tuple` | Adapter returns list or wrong shape | Check the source contract and inspect the actual returned value |
| `ValueError` for a blank row | Deliberate strict row shape | Verify fixture and documented policy; do not silently drop rows |
| Missing file despite existing file | Relative path resolved from current working directory | Confirm path using `Path.cwd()` and use correct fixture |
| Unexpected 0 on failure | Exception swallowed or empty fallback | Add failure test; let failure propagate as specified |
| AST test fails but runtime succeeds | Import violates architecture without affecting current output | Remove unjustified dependency or explicitly reconsider policy with evidence |
| Test process times out | Unexpected blocking behavior or environment issue | Inspect stderr and reproduce one trusted command locally; do not increase timeout blindly |

### 8.7 Evidence and acceptance for the guided exercise

Produce a small local record containing interpreter version, OS, exact commands and exit codes, baseline expected and actual outputs, normal/negative test results, a graph of the imports before/after, the mutation failure and restored test results. Preserve the implementation diff or record exact changes. Record unavailable static tooling honestly. The core exercise passes only if equivalent sources produce the same result, documented failures propagate, the core imports no source/CLI module, the deliberate violation is rejected, and restored tests pass. Independently explain why the extra service might be unnecessary for a one-off report.

## 9. Engineering trade-offs and design review

### 9.1 Choose among three valid designs

| Design | Benefits | Costs | Choose when |
|---|---|---|---|
| One function reading CSV and calculating | Minimal code, few names, fast onboarding | Policy hard to reuse, filesystem needed for many tests | One-off script with fixed representation |
| Pure calculation + simple caller and reader | Easy test/reuse, low indirection | Caller coordinates every operation | Small reusable component; simple workflow |
| Source contract + coordinating service + composition root | Explicit substitutable input and workflow boundary | Additional symbols and contracts, more design review and tests | Multiple sources, nontrivial coordination or demonstrated reuse |

There is no universal winner. Prefer the smallest design that satisfies current requirements, expected change and verification needs. Testable design is not the same as a design optimized for mocking; real local integration tests still matter. Avoid abstractions that merely forward calls without a reason. Do not change output, error policy or interpretation while labeling the work a refactor.

### 9.2 Review a proposed change

Suppose someone proposes adding `from concern_demo.cli import main` to `domain.py` so a failed calculation can print a user-friendly message. Review it before editing:

- The domain would know the presentation implementation, reversing the intended responsibility boundary.
- With the existing imports, `domain -> cli -> service -> domain` forms a cycle. Import behavior may fail depending on initialization order.
- The domain should communicate failure through the documented exception. CLI-specific handling can be implemented in the CLI when required, with a separate behavioral change and tests.
- Reject the proposed edge. A new layer or framework is unnecessary.

Now consider a proposal to replace `CsvSource` with a memory source. That is already supported by construction at the entry point. Verify the contract rather than adding an `if source_type == ...` branch in the service. A source implementation that returns a list rather than a tuple is incompatible despite having a method named `load`.

### 9.3 Review checklist

- Identify each independent concern and owner. Can you describe each module in a short sentence without unrelated conjunctions?
- List allowed import edges and actual edges; check package initializers, function-local imports and globals.
- Trace normal and failing runtime calls separately; do not infer them from the source graph alone.
- Identify stable and volatile contracts; justify why a dependency points in its chosen direction.
- Check actual return/error/state semantics, not just annotations.
- Keep startup and assembly explicit. Do not use globals as a shortcut.
- Inspect the smallest reasonable alternative; avoid unnecessary protocols, layers and wrappers.
- Run independent normal, boundary, failure and architectural tests. Preserve negative evidence and restore mutations.
- Verify no unapproved packages, secrets, user data, arbitrary imports or destructive commands were introduced.

## 10. Independent coding exercises (attempt without AI)

Do not copy a solution from the guided example mechanically. The following exercises specify requirements, contracts and acceptance criteria, but deliberately do not provide implementations. Use a new disposable workspace for each or a separate local copy of the guided package. Keep original baseline tests unchanged. Common tools and constraints: Python 3.13, standard library, trusted synthetic data, finite inputs, no external network or package installation; record version and OS. For all exercises run your own `python -m unittest discover -s tests -v` from the exercise root, inspect actual discovered test counts, record normal/boundary/failure results, and clean up temporary files using `TemporaryDirectory` or your editor's ordinary local cleanup. No new official curriculum directories are needed. Reuse the architecture review checklist and evidence format from Sections 8.7 and 9.3.

### Exercise A — Dependency inventory and change impact (foundational)

**Purpose:** distinguish module dependency, runtime collaboration and data flow. **Input:** the source files in Section 7. **Deliverables:** three diagrams, direct/indirect internal dependencies for each module, a change-impact table, and a short review.

Requirements: identify actual import edges, including `__init__`; mark the contract and concrete implementations separately; trace a successful CSV run and a missing-file run; label return data. Compute internal fan-in/fan-out for `service` and `domain` (ignore standard-library nodes). Predict changes for a revised header, CLI label, and source implementation. Verify predictions by reading code and making one local label-only change while keeping domain tests unchanged. Add or adjust a separate CLI expectation for the intentional label change and explain why this is not a behavior-preserving refactor.

Hints: start at `cli`, list imports, then follow each edge; do not count `source.load()` as a source import. For failure trace, stop at the first raised exception. Acceptance: graphs use explicit arrow conventions, no invented imports, predictions match observed edits and tests, and the label change affects no domain behavior. Restore the original label afterward.

### Exercise B — Small independent reader substitution (intermediate)

**Purpose:** choose the smallest suitable abstraction. **Problem:** add a trusted text source whose input is a single string containing comma-separated integers, with no header. The empty string means no values; otherwise every field must be a valid `int()` argument. Empty fields and non-integer fields raise `ValueError`; negative values are valid representation but invalid in the domain. Use an ordinary source object satisfying `AmountSource`. Do not change `domain.py`, `contracts.py` or `service.py`.

| Input | Expected total/error |
|---|---|
| `"2,3,5"` | 10 |
| `""` | 0 |
| `"0"` | 0 |
| `"2,,3"` | `ValueError` from source |
| `"a"` | `ValueError` from source |
| `"-2,3"` | `ValueError` from domain |

Place implementation beside the other sources in the disposable `sources.py`; add contract/behavior tests, not a new framework. Demonstrate construction in a test or small local entry script. Do not weaken the boundary policy. Hints: distinguish empty input from an empty field, decide when conversion happens, keep domain validation where it belongs. Acceptance: existing suite unchanged and passing, new tests pass, graph shows no new core imports, and the learner can explain why the source interface was or was not useful. Compare with a direct function returning values and state which design you would use for a one-off call.

### Exercise C — Repair a circular initialization failure (intermediate)

**Purpose:** diagnose source direction without hiding it. Create two local modules, `pricing.py` and `receipt.py`. In your first variant make pricing import a formatter from receipt and receipt import a price function from pricing, with the imported definitions below the imports. Reproduce the failure in a fresh interpreter. Write a contract: `price(quantity)` returns `quantity * 5` for built-in nonnegative integers, rejects wrong types with `TypeError` and negative values with `ValueError`; `receipt(quantity)` returns `"Total: N"`. Required examples: 3 → `"Total: 15"`, 0 → `"Total: 0"`, -1 → `ValueError`, `True` → `TypeError`. Build a cycle-free implementation, preserving the two public operations and testing import in both orders. Add tests for invalid input and quiet import. Hints: identify which module should own the rule and which needs formatting; a coordinator can import both if necessary. Acceptance: record initial nonzero exit and traceback, draw both graphs, show successful imports and tests after repair, explain why local import deferral alone is insufficient. Do not modify the interpreter's search path.

### Exercise D — Detect an architectural regression (advanced within this lesson)

**Purpose:** test both behavior and source policy. In a disposable copy of the guided package, add a new top-level module `presentation.py` with a small formatting function returning `"Report: N"` for integer N. Update CLI behavior intentionally to use it; update the import-policy inventory and allow the CLI edge only. Preserve old domain and service tests and document why the CLI-specific expectation changes. Add a new formatter test and an architecture-checker test for a forbidden `service -> presentation` import. Verify normal, empty and negative domain cases plus CLI output; reproduce failure when you deliberately insert the forbidden service import and restore it. Hints: only the caller should format; policy changes require justification; a package-level re-export would alter the graph. Acceptance: new module explicitly inventoried, correct edges, forbidden edge rejected, restored suite green, no broad allow-all exceptions. If the checker misses a dynamic import, explain the limitation rather than claiming full coverage.

## 11. Integrated mini-project — source-independent evaluation summary

**Difficulty:** advanced application of this lesson. **Scope:** a local summary of synthetic evaluation outcomes for an ML workflow; no model training, external services, numeric libraries or real user data. This is a precursor to the official plugin runner project, not a replacement for it.

### 11.1 Problem and contract

A team receives evaluation results from CSV and in-memory test fixtures. Each record represents whether one sample passed a deterministic check. A report must return `(passed_count, total_count)`; input may be empty, producing `(0, 0)`. The domain accepts a tuple of exact built-in integers, each either 0 or 1. Reject other types with `TypeError` and other integer values with `ValueError`. CSV header must be `passed`; each row must have exactly one field convertible with `int()`. Missing file and invalid representation propagate. Never report a failed load as an empty evaluation. The CLI prints `Passed: P/T` with a newline on success and exits nonzero on failure. Do not calculate percentages, accuracy confidence intervals or model metrics beyond these defined counts; real evaluation is a later discipline.

| Fixture | Expected |
|---|---|
| `(1, 0, 1, 1)` | `(3, 4)` and `Passed: 3/4` |
| `()` | `(0, 0)` and `Passed: 0/0` |
| `(0,)` | `(0, 1)` |
| `(2,)` | `ValueError` |
| `(True,)` | `TypeError` |
| Missing CSV path | `FileNotFoundError`, no success output |
| CSV header only | `(0, 0)` |
| Bad header, row or text | `ValueError` |

### 11.2 Deliverables and architecture decisions

Use an isolated local exercise workspace. Plan a small package with an empty initializer, a calculation, source implementation(s), an optional source contract and service, a CLI assembly point, and tests. Select exact module layout yourself. You may choose plain functions or an interface-based service; if you choose the former, demonstrate how both sources feed the same calculation without making it import representation code. If you choose the latter, demonstrate dynamic collaboration without concrete source imports in the service. Draw your source graph, runtime call graph for each source, and data flow. Record alternatives, decision, costs and reconsideration trigger. This is a small decision note, not the formal ADR template taught in 16.16.

### 11.3 Implementation stages

1. Write independent expected results and failure cases before writing code. Implement and verify a minimal working baseline.
2. Identify representation, domain, coordination and presentation concerns. Specify each boundary and its behavioral contract.
3. Implement the calculation and test it without a file or mock. Implement CSV input and memory input with contract tests.
4. Assemble the CLI without import-time execution. Trace a missing file and malformed row.
5. Add an explicit import rule for the calculation; use manual source inspection plus a narrow AST test or another justified local check. Demonstrate a forbidden dependency fails. Restore the code and rerun tests.
6. Add a new requirement: accept a tuple from a notebook caller without CLI arguments. Show that calculation remains unchanged. If a new interface is unnecessary, defend that choice.
7. Record baseline and restored results, exact commands, version, graph and diff. Perform the independent defense below.

### 11.4 Acceptance and safety

- All documented normal, boundary, invalid and failure cases pass with independent expected values.
- Both input sources produce identical results on equivalent data; source replacement requires no edit to domain rules.
- Domain has no import of a concrete source, CLI, filesystem or vendor SDK; any proposed exception is justified and reviewed.
- Source errors are not silently converted into successful reports; resources close on error; no import-time startup.
- Negative architecture mutation fails and restoration passes. Tests are neither deleted nor weakened.
- Source and runtime diagrams accurately reflect implementation. A small decision note compares alternatives, cost and expected changes.
- No real data, credentials, external calls, dependencies or publishing. Only local synthetic fixtures and standard-library tools; record unavailable optional checks.

Do not submit a complete solution before attempting it. This project has no hidden provided implementation. Your evidence should be reproducible by a reviewer using the documented commands. Use the module project's later specification for plugin and registry behavior.

## 12. Transfer to professional engineering

| Domain | Useful concern boundary | Example of a source dependency to avoid | Verification idea |
|---|---|---|---|
| Backend engineering | Business rules vs HTTP presentation | Validation policy importing route handler | Unit test policy; separately test HTTP adapter later |
| Data engineering | Data-quality rules vs file/database connectors | Rule importing database client | Test rule on synthetic records; connector contract test |
| DevOps/platform engineering | Configuration policy vs execution mechanism | Policy importing a concrete shell runner | Fake execution boundary plus approved local integration test |
| ML engineering | Feature transformation vs dataset acquisition | Transformation importing training CLI | Reuse same transform contract in training and inference; test equivalence |
| MLOps | Model metadata policy vs registry adapter | Policy importing one registry vendor SDK | Contract tests for model metadata; integration tests per supported adapter |
| LLM engineering | Prompt input policy vs provider client | Token budget decision importing one provider implementation | Verify policy on synthetic token counts; separately validate provider-specific semantics |
| AI agents | Tool-call policy vs tool implementation | Authorization decision importing arbitrary plugin code | Validate explicit tool contracts and trusted execution boundaries; deeper security later |
| AI infrastructure | Resource allocation policy vs accelerator/runtime adapters | Policy importing one concrete device runtime | Synthetic resource model tests; separate hardware benchmarks and failure tests |

These examples transfer design reasoning, not production-readiness guarantees. ML systems also need data contracts, correct training/inference transformations, evaluation and reproducibility. Provider APIs, quotas, retries, security, distributed reliability and hardware performance require downstream discipline-specific validation. A shared interface must not erase essential differences (for instance provider-specific capabilities or model input semantics).

The stage-level plugin task engine will use a contract and a runner whose source does not import each concrete task. The inventory and validation-library projects will use the same reasoning to separate business invariants from acquisition and presentation. The next lesson will deepen side-effect control; do not jump ahead to plugin discovery or release workflows.

## 13. AI-assisted code review and independent defense

For the mandatory exercises, first implement and debug without AI. If you later use an assistant, give it only synthetic code and the explicit contract, not secrets or customer data. Review each proposed diff before executing; code suggested by a tool is not automatically trusted. Reject new packages, arbitrary imports, hidden network calls, global state, deleted tests or unsupported claims. Do not let the same generated implementation define the expected results. Preserve baseline tests and write independent tests from requirements.

Review this hypothetical assistant suggestion: “To simplify `ReportService`, remove the source parameter, import `CsvSource`, and instantiate it internally. Since the report still returns 10, the refactor is successful.” Identify the architectural defect, the requirement it violates, and the tests that would catch it. A successful CSV output is not enough; the memory requirement and source policy must hold. Also reject the opposite extreme of adding an interface for every standard-library operation without evidence of benefit. Ask for a smaller change and explain it yourself.

Independent defense: close the lesson and reconstruct the dependency graph from memory; write a minimal source-independent calculation with a different rule; diagnose one unseen invalid input; explain why the runtime call may target a concrete object even though the service imports only its contract; and modify an input adapter without editing the policy. Preserve exact evidence and record whether AI was used. Inability to explain significant changes is a remediation requirement, not a pass.

## 14. Knowledge assessment

Attempt closed-book before consulting the feedback below. These questions complement, rather than replace, coding evidence.

1. What is a concern, and how does it differ from a component responsibility?
2. Why does moving a function to another file not automatically establish a boundary?
3. Give an example of a dependency that has no import statement.
4. Given `cli -> service -> domain`, identify direct and transitive dependencies of `cli`.
5. Can a function be executed without an inter-module source dependency? Explain.
6. Distinguish source dependency, runtime call and data flow in the report example.
7. Why can a service call a concrete source it never imports?
8. Why can a circular import fail during initialization, and why do some cycles appear to work?
9. Does moving an import inside a function remove the architectural dependency?
10. What makes a contract stable? Can a frequently changing domain still be separated from a stable mechanism?
11. Does `Protocol` enforce behavioral compatibility at runtime?
12. Why is a dependency graph without cycles not necessarily a good architecture?
13. Why might a direct function be preferable to a service and protocol?
14. If a CSV header changes, which components should change and which should remain unchanged?
15. If an architecture test passes, can you claim dynamic imports and side effects are absent?
16. What evidence distinguishes a behavior-preserving refactor from an intentional behavior change?

### Feedback after attempting

1. A concern is an aspect of requirements; responsibility assigns an obligation to a component. They need not map one-to-one. 2. The new file might still depend on unrelated internals or hidden globals; the contract and direction matter. 3. A supplied object with a required `load` method, or a shared global. 4. Service is direct; domain is transitive through service. 5. Yes, a local function can call another function in the same module. 6. Imports determine source knowledge, calls determine collaboration, values move between components and return to callers. 7. The actual supplied object resolves its method dynamically; the source knows the abstraction. 8. One module can observe another before names are bound; delayed access may avoid the symptom. 9. No, it changes timing, not the source's reliance. 10. Stability concerns relied-on behavior and controlled change; separation may still be useful when either side changes. 11. No; static structure and behavioral verification differ. 12. Wrong-direction edges may be acyclic. 13. A tiny stable workflow may not justify added coordination and interface cost. 14. Change the CSV source and its representation tests, preserve domain and service behavior unless the contract changes. 15. No, the checker has a defined syntactic scope and manual review remains necessary. 16. Independent before/after expected behavior, preserved tests, explicit documentation of any changed requirements and a reviewed diff.

## 15. Mastery and completion evidence

Use the following lesson-level practice rubric, not a replacement for the approved module/stage completion gates. Score each dimension only using observed independent evidence.

| Dimension | Points | Required evidence |
|---|---:|---|
| Correct concepts and graph reasoning | 20 | Accurate dependency and runtime diagrams, closed-book explanations |
| Behavioral correctness | 25 | Independent expected results, source substitution and negative tests |
| Boundary design and trade-offs | 20 | Justified alternatives, import policy and change-impact analysis |
| Debugging and verification | 15 | Cycle reproduction/repair, architecture mutation rejected/restored |
| Reproducibility and safety | 10 | Environment and commands, local synthetic fixtures, limitations |
| Independent technical defense | 10 | Implement and debug a fresh variant without AI; explain every material change |

Suggested practice threshold: 80/100 and no veto. Veto any unresolved correctness or safety defect, fake evidence, weakened protected tests, unapproved external actions, unclear source/data rights, or inability to explain significant changes. A passing score is not a formal stage gate. Record `Pass`, `Failed`, `Not run`, or `Not applicable (reason)` for each required check. Do not mark a task completed on reading alone.

Evidence record (fill in, do not fabricate):

```text
Lesson: 16.02
Date:
Python / OS:
Workspace or local revision:
Expected versus actual baseline output:
Cycle reproduction command / exit / diagnosis:
Source graph and runtime graph locations:
Behavior test command / count / exit:
Architecture test command / count / exit:
Deliberate violation / failed test / exit:
Restored test results:
Source substitution diff and changed files:
Independent exercise and mini-project results:
Optional static checks / versions / not run reason:
Assumptions, limitations, AI use, review findings:
Remediation and retest evidence:
Independent defense outcome:
```

If you fail a concept, redraw the graph for a two-module example. If you fail a test, locate the first contract violation and fix the smallest relevant component. If you cannot defend a design choice, implement the simpler alternative and compare it under a changed requirement. Reattempt an unseen case after one or two days. Do not advance merely because the guided code runs.

## 16. Key takeaways and curriculum handoff

Separation of concerns makes decisions and ownership visible. Dependency direction determines which source code relies on which contracts and implementations. Source dependency is distinct from runtime calls and data flow; runtime collaboration with a concrete object does not require a concrete import in the coordinating service. A narrow stable contract can isolate change, but extra abstraction is a cost. Architectural tests complement behavior tests and must state their limits. A cycle-free graph is useful but not enough: assess whether edges represent appropriate knowledge.

**Next lesson:** `03-separating-side-effects-from-domain-logic.md` (same subcategory). Deepen how to locate I/O, time, randomness and other effects at deliberate boundaries. Bring your tested calculation, sources and diagrams forward. Wait until you can independently explain the current lesson's mechanism, reproduce its failure and defend the simplest appropriate design.
