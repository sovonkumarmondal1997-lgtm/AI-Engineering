# Module 16 — Practice Questions: Software Design Principles, Patterns, and Library API Design

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C04-Software Design, Architecture and Package Engineering/`  
**Module:** `16-Software-Design-Principles-Patterns-and-Library-API-Design/`  
**File:** `practice-questions.md`  
**Curriculum position:** Category 40/77 · Module 21/23 · Requested inventory 21/21  
**Status:** Independent practice and assessment bank; not a completed learner assessment or formal completion decision.

## 1. How to use this assessment bank

Use the [module README](README.md) for the prerequisite sequence, [project navigation](Projects/README.md) for the integrated project, [project specification](Projects/01-refactor-a-plugin-based-task-runner.md) for the actual requirements, and [completion gate](completion-gate.md) for K01–K16, A01–A10, D01–D08, R01–R11 and V01–V07. This document supplies fresh questions, not a replacement contract or second grading policy. All 16 lessons have six questions each; 12 further integrated challenges join the concepts. Code cards T01–T12 are inputs to those questions, not extra scored questions or worked solutions.

Prerequisites: C01 functions and callables, C03 Modules 10–12 (classes, protocols, typing, resources), C02 Module 06 exceptions, C04 Module 08 packages and tooling, C05 Module 09 tests. Resolve entry diagnostics in the completion gate before advanced work. Review only the owning lesson after attempting the question. Reading answers or executing supplied snippets alone does not demonstrate mastery.

**Three progressive passes:** (1) foundational recall, closed book, without notes, search or AI; (2) intermediate analysis and prediction, write your reasoning and expected result before running code; (3) advanced independent implementation, review and defense. The tables retain scheduled study order, including File 15 before File 05 and File 14 before File 10. Do each pass across the lessons or complete the passes within one lesson after prerequisites. Optional documentation lookup for syntax during independent implementation is permitted under the gate; no copying a solution. For the project, M1, M2 design rationale, M5, deliberate defect experiment and M7 must be no-AI. Other project AI use is optional and subject to independent test design and the gate's review rules. These practice questions should first be attempted without AI; any later assistance must be logged, never presented as independent work.

For every conceptual answer, state your definition, mechanism, specific example/evidence or counterexample, and why competing explanations do not apply. For every prediction, write output, exception category, side effects and uncertainty before execution. For coding tasks, design literal or independently calculated expectations first; state the contract, assumptions, error/precedence policy and alternative considered. Run the tests, record actual output and diagnosis, and defend the smallest justified change. Complete solutions and answer keys are intentionally withheld until your attempt is submitted. Do not look for solutions in the code cards: they are deliberately small examples or flawed starting points.

Use a disposable workspace with selected Python 3.13 and standard library only. For every independent coding challenge, create only temporary `exercise.py` and `test_exercise.py` or the small layout specified in the question. If a package is requested use a regular local package with `__init__.py`, a separate tests directory, and a consumer; choose names distinct from real packages. No additional permanent curriculum files. No cloud/API calls, live networks, external credentials, untrusted plugin code, package publishing or global configuration changes. Bound data and iterations as specified; when no size is stated use at most 20 synthetic values and five components. No claims of secure isolation from venvs, registries or test doubles. Close resources on both paths and discard only verified disposable copies after retaining sanitized evidence. Use approved Ruff/mypy versions when available; record unavailable checks as Not run, never weaken tests or use blanket suppressions. Windows and POSIX interpreter paths differ; use your actual interpreter. No required wall-clock time limit; work in small sessions and record any agreed accessibility adjustments.

### Local verification procedure for each coding question

In a fresh disposable directory, select the interpreter; create an isolated environment with `python -m venv --without-pip .venv` if required. Use `.venv/bin/python` on POSIX or `.venv\Scripts\python.exe` on Windows, or an already approved selected interpreter. Below `python` means that interpreter. For single-file tests, run from the scratch directory; for package tests adjust discovery to the local `tests/` directory. Record environment, commands, exit status, actual streams and test names. A failing intentionally bad case is evidence only if it fails for the expected semantic reason. Do not use an `assert` as production input validation because optimized execution can remove it.

```bash
python --version
python -B -m unittest discover -s . -p "test_*.py" -v
python -B -O -m unittest discover -s . -p "test_*.py" -v
```

For package exercises use `python -B -m unittest discover -s tests -v` (and repeat with `-O` before `-m`). For the actual project follow Project 01 §4 and §10 instead. Use `git status --short` and `git diff --check` only inside your approved local repository; no remote is required. `-B` prevents writing bytecode but does not ignore existing cache files; use fresh copies for mutation tests. Optimized parent execution does not automatically pass `-O` to child subprocesses. Test a normal, equality/boundary, invalid and fault case where meaningful; do not fabricate I/O failures that were never simulated or observed. When a question requires choosing a policy, specify it before implementation and test it explicitly; multiple designs may satisfy the same constraints.

## 2. Foundational recall — 32 questions

### K01 — [Coupling, cohesion, SOLID, DRY, KISS, YAGNI and trade-offs](SC01-Design-Principles-Layers-and-Dependency-Boundaries/01-coupling-cohesion-solid-dry-kiss-yagni-and-tradeoffs.md)

**Q01.01** — Explain coupling and cohesion using a feature-scoring module that calculates a score and also formats a report. Give an example of high cohesion with high coupling; explain why the two measures are not opposites.

**Q01.02** — Explain SRP, OCP, LSP, ISP and DIP in your own words. For each, give one small Python example or counterexample. Contrast DRY (shared knowledge) with duplicate-looking code, and KISS with YAGNI.

### K02 — [Separation of concerns and dependency direction](SC01-Design-Principles-Layers-and-Dependency-Boundaries/02-separation-of-concerns-and-dependency-direction.md)

**Q02.01** — Distinguish source imports, runtime calls and control flow. What is a dependency boundary, and why does adding directories alone not establish one?

**Q02.02** — Explain dependency inversion with a repository adapter and an application-owned contract. Distinguish it from passing an object as a parameter. When is a direct dependency justified?

### K03 — [Separating side effects from domain logic](SC01-Design-Principles-Layers-and-Dependency-Boundaries/03-separating-side-effects-from-domain-logic.md)

**Q03.01** — Define domain logic, side effect, deterministic function and pure function. Is a deterministic function that appends to a list pure? Explain.

**Q03.02** — Explain functional core and imperative shell. Identify where validation, time acquisition, file reads, formatting and delivery belong in a small report application; note that validation can exist at several boundaries.

### K04 — [Dependency boundaries and layered design](SC01-Design-Principles-Layers-and-Dependency-Boundaries/04-dependency-boundaries-and-layered-design.md)

**Q04.01** — Explain presentation, application, domain and infrastructure responsibilities. Contrast logical layering with physical deployment and explain a composition root.

**Q04.02** — Explain a repository contract and adapter; what guarantees belong in a storage port, and what details should remain internal? Explain the trade-off of layering a ten-line script.

### K15 — [Dependency injection without overengineering](SC01-Design-Principles-Layers-and-Dependency-Boundaries/15-dependency-injection-without-overengineering.md)

**Q15.01** — Distinguish dependency injection, dependency inversion and inversion of control. Explain explicit construction, service locator and DI container in the context of a small batch processor.

**Q15.02** — Compare constructor, function-parameter, method and factory injection. Explain lifetime, scope, cleanup ownership and the risks of shared mutable defaults.

### K05 — [Pythonic design patterns overview](SC02-Design-Patterns-Plugins-and-Registries/05-pythonic-design-patterns-overview.md)

**Q05.01** — Define a design pattern and distinguish it from an algorithm, idiom, architectural style and design principle. Classify patterns by creation, structure or behavior and give examples.

**Q05.02** — Explain first-class functions, closures, callable objects, composition and duck typing. When would a stateful class be preferable to a function, and why can a pattern name be misleading?

### K06 — [Creational patterns: factory, builder and singleton alternatives](SC02-Design-Patterns-Plugins-and-Registries/06-creational-patterns-factory-builder-and-singleton-alternatives.md)

**Q06.01** — Distinguish a factory function, formal Factory Method and Abstract Factory. Explain `__new__` versus `__init__` at an introductory level and who owns object creation.

**Q06.02** — What problem does Builder solve? Contrast staged construction with a validated immutable configuration. Define Singleton; distinguish one object passed to two clients from enforcing globally unique construction.

### K07 — [Structural patterns: adapter, facade and proxy](SC02-Design-Patterns-Plugins-and-Registries/07-structural-patterns-adapter-facade-and-proxy.md)

**Q07.01** — Compare Adapter, Facade and Proxy by intent and contract. Distinguish composition and delegation; explain why adding a wrapper does not establish a particular pattern.

**Q07.02** — Describe compatibility translation versus simplifying a subsystem versus mediating access. Explain differences from a Decorator, including behavior changes that may be part of a documented proxy contract.

### K08 — [Behavioural patterns: strategy, observer and command](SC02-Design-Patterns-Plugins-and-Registries/08-behavioural-patterns-strategy-observer-and-command.md)

**Q08.01** — Define Strategy, Observer and Command. Explain what each varies and give one scenario where a direct function call is sufficient.

**Q08.02** — Describe synchronous observer ordering, duplicate subscription policies, unsubscription, snapshot versus live iteration, and fail-fast versus continue-on-error. Does a command imply durability, retry or idempotency?

### K09 — [Plugin and registry patterns](SC02-Design-Patterns-Plugins-and-Registries/09-plugin-and-registry-patterns.md)

**Q09.01** — Define extension point, plugin contract, registry, explicit registration, lookup, selection and discoverability. Why can a fixed two-function module be preferable to a plugin system?

**Q09.02** — Explain why a plugin registry does not sandbox a plugin. Distinguish trusted code registration, name validation, authorization and OS-level isolation. What does `callable()` check, and what remains unknown?

### K14 — [Anti-patterns and refactoring to patterns](SC02-Design-Patterns-Plugins-and-Registries/14-anti-patterns-and-refactoring-to-patterns.md)

**Q14.01** — Distinguish anti-pattern, code smell, confirmed defect and technical debt. Explain how evidence of repeated maintenance pain differs from a stylistic objection.

**Q14.02** — Describe excessive inheritance, god objects, hidden dependencies, global mutable state, circular imports, unnecessary factories/wrappers and premature extensibility. For at least two, give a situation where the structure is not necessarily a problem.

### K10 — [Designing public APIs](SC03-Public-API-Contracts-Compatibility-and-Library-Design/10-designing-public-apis.md)

**Q10.01** — Define a supported Python public API and contrast it with HTTP APIs. List names, import paths, signatures, default behavior, input/output shapes, errors, effects and ownership that a consumer may depend on.

**Q10.02** — Explain public versus internal names, leading underscore, `__all__`, annotations, docstrings and discoverability. Why are these not access-control or runtime-validation guarantees?

### K11 — [Backward compatibility and deprecation policy](SC03-Public-API-Contracts-Compatibility-and-Library-Design/11-backward-compatibility-and-deprecation-policy.md)

**Q11.01** — Distinguish backward, forward, source, behavioral, data-format and configuration compatibility. Give a breaking change that leaves a signature unchanged.

**Q11.02** — Explain deprecation versus removal, warning categories and filters, caller location, migration guides, project-specific compatibility periods and how a versioning policy relates to public promises. Distinguish SemVer policy from Python version specifier semantics.

### K12 — [Error hierarchies for libraries](SC03-Public-API-Contracts-Compatibility-and-Library-Design/12-error-hierarchies-for-libraries.md)

**Q12.01** — Explain `BaseException`, `Exception`, built-in error families and custom library base/leaf classes. Why should a library expose meaningful errors rather than one broad catch?

**Q12.02** — Explain explicit chaining (`raise ... from ...`), implicit context and `from None`. Distinguish a stable public message/error code from a private diagnostic traceback and why the outer boundary owns presentation.

### K13 — [Sans-I/O and testable library design](SC03-Public-API-Contracts-Compatibility-and-Library-Design/13-sans-io-and-testable-library-design.md)

**Q13.01** — Define Sans-I/O, distinguish it from an injected I/O adapter and from a pure stateless function. Explain why a stateful protocol engine may still do no I/O.

**Q13.02** — Describe incremental framing, bytes versus decoded text, buffering, immutable events, EOF, terminal states and state invariants. Why can transport chunks split a multibyte character or logical record?

### K16 — [API contracts and architecture decision records](SC03-Public-API-Contracts-Compatibility-and-Library-Design/16-api-contracts-and-architecture-decision-records.md)

**Q16.01** — Explain preconditions, postconditions, invariants, functional and non-functional requirements, failure precedence and public API contracts. Give an example of a type-correct output violating a semantic postcondition.

**Q16.02** — Define an ADR: context, drivers, constraints, options, decision, consequences, status and reconsideration triggers. Distinguish a proposed decision from verified implementation and explain supersession.

## 3. Intermediate analysis and code prediction — 32 questions

For T-cards, use §4. Write predictions before executing a card. For architecture questions, arrows must be labelled as import dependencies or runtime collaboration.

### K01 — Coupling, cohesion, SOLID, DRY, KISS, YAGNI and trade-offs

**Q01.03** — A threshold rule is copied into a training report and a billing report. They currently both use 70, but only billing changes when pricing changes. Decide whether to extract a common function. Identify the evidence you need about the policies and predict the cost of an incorrect abstraction.

**Q01.04** — A base class `ScoreReader.read()` promises a finite tuple of integers; a subclass returns `None` when empty. A consumer sums the return value. Identify which promise is violated, whether the signatures alone detect it, and how to test substitution. Compare a narrower callable with inheritance.

### K02 — Separation of concerns and dependency direction

**Q02.03** — Given `cli -> assembly`, `assembly -> service`, `assembly -> file_store`, `service -> port`, and `file_store -> port` as source imports, draw both the import graph and the possible runtime call graph when a user requests a stored score. Explain where the concrete dependency is created and why runtime calls may go in a different direction.

**Q02.04** — A `service.py` imports `storage.py` at module scope, and `storage.py` imports `Service` from `service.py` before that class is defined. Predict the possible fresh-process error and distinguish it from a valid cyclic graph with delayed access. Design a small correction that separates the shared contract; explain why moving an import inside a function might only hide a boundary problem.

### K03 — Separating side effects from domain logic

**Q03.03** — Trace snippet T01 in §4. Predict both results, the final input object and why repeated calls differ. Propose a contract for a nonmutating version without writing the answer to another question.

**Q03.04** — A service computes a count then calls an injected writer. The writer raises after writing half a record. Explain why catching the exception and returning the count can mislead the caller, and why pure computation does not guarantee transactional delivery.

### K04 — Dependency boundaries and layered design

**Q04.03** — A domain object directly opens a JSON file and an adapter imports CLI formatting. Draw the observed graph and propose a permitted direction. Identify how error translation should be owned; distinguish application coordination from infrastructure mechanics.

**Q04.04** — Two application requests each load an old count, add one and save. Draw an interleaving that loses an update. Does a replaceable repository or atomic replacement alone solve that problem? State ownership and transaction assumptions without implementing concurrent storage.

### K15 — Dependency injection without overengineering

**Q15.03** — Trace T02: predict the two results and which events are recorded. Explain why passing a callable enables substitution but does not guarantee safe behavior. Identify what a callable type annotation cannot enforce.

**Q15.04** — A resource factory returns an open stream; a service stores it globally and closes it after each call. Explain failure on a later call and compare caller-owned versus factory-owned resource scopes. State how an exception during cleanup might affect diagnosis.

### K05 — Pythonic design patterns overview

**Q05.03** — A report currently has a fixed sum operation; product management requests a configurable maximum operation next quarter. Compare direct call, conditional and callable strategy. Which actual requirements justify changing today? Give a counterexample to your preference.

**Q05.04** — Trace T03. Describe the common semantic contract that both strategies would need for a real score report. Why can two callables accept the same input but fail to be substitutable? Identify empty-batch policy as a design choice.

### K06 — Creational patterns: factory, builder and singleton alternatives

**Q06.03** — Trace T04. Explain object identity, why two owners can share state intentionally, and why a single process-local object cannot guarantee one instance across processes or interpreters.

**Q06.04** — A factory selects local CSV or JSON reader from a fixed mapping. A new config key is unknown. Describe the desired validation and error boundary, why a silent fallback is dangerous, and how an unchecked string import changes the trust boundary. Compare a builder for three required fields with a normal constructor.

### K07 — Structural patterns: adapter, facade and proxy

**Q07.03** — A legacy reader returns centimetres while a public reader promises millimetres. Propose the adapter contract, expected error semantics and conversion test cases. Explain why equal method names or type hints do not guarantee compatibility.

**Q07.04** — Trace T05. Identify how an exception and the record of attempted calls differ from successful result recording. If logging itself can fail, decide which failure policy you would document and test.

### K08 — Behavioural patterns: strategy, observer and command

**Q08.03** — Trace T06. Predict current and next notification sequences; explain effects of the snapshot and why the behavior is not asynchronous. State how an exception from a subscriber would alter the sequence.

**Q08.04** — A command object packages `increment(counter)` for later local invocation. Predict effects of executing the same object twice. Identify receiver, invoker and request; describe how an idempotency requirement would change the contract without claiming a dataclass automatically provides it.

### K09 — Plugin and registry patterns

**Q09.03** — Trace T07. Explain the difference between direct mapping replacement and a registry that rejects duplicates. Identify how a sorted snapshot differs from an exposed mutable dictionary.

**Q09.04** — A plugin returns a value of the right type and range but the wrong semantic count; another raises an exception. Compare host validation and plugin-specific tests. Describe lifecycle responsibility if a plugin uses a context-managed resource, and what version expectations must be documented.

### K14 — Anti-patterns and refactoring to patterns

**Q14.03** — Trace T08. Identify the intended observable behavior, including ordering of effects and error path. Explain what should be characterized before extracting calculation, and whether changing `>=` to `>` is a refactor.

**Q14.04** — A reviewer proposes replacing a two-branch conditional with five pattern classes and modifying old tests to check new private methods. Assess change risk, test oracle independence, compatibility and simpler alternatives. Which evidence could justify the change?

### K10 — Designing public APIs

**Q10.03** — Trace T09. Distinguish positional-only, positional-or-keyword and keyword-only arguments and binding errors from body-level validation. Explain why changing a keyword parameter name can break callers.

**Q10.04** — A library returns its internal mutable list and callers append to it. Assess what is promised by the API, what changes if it returns a tuple and whether a copied list is equivalent. Consider public type annotations and consumer behavior.

### K11 — Backward compatibility and deprecation policy

**Q11.03** — Trace T10 with `warnings.catch_warnings` and explicit filter. Predict category, count and return value; explain how `stacklevel` affects reported location and why an ordinary run may not show the warning.

**Q11.04** — A supported function changes default threshold 5 to 6, return tuple to list, and error base from `ValueError` to `RuntimeError` without changing import path. Classify impacts, identify old consumers affected and propose migration tests. Consider wildcard exports and config schema version separately.

### K12 — Error hierarchies for libraries

**Q12.03** — Trace T11. Predict caught type, `__cause__` type and how base-class catches work. Describe what would change if the handler catches `BaseException` and why that can swallow interrupts.

**Q12.04** — A library translates every exception from parsing, validation, lookup and programming errors into `InvalidInputError`. Identify misleading outcomes and draw narrow catch boundaries; distinguish parse failure, resource failure and unexpected bug. What should a CLI show versus what a developer may inspect locally?

### K13 — Sans-I/O and testable library design

**Q13.03** — Trace T12, a deliberately incomplete demonstration of buffering. Predict frames and residual buffer; identify lack of validation, size bound and EOF policy. Why is the shown code not a complete production parser?

**Q13.04** — Given an explicitly hypothetical LF-delimited UTF-8 protocol with max four payload bytes, empty records allowed, incomplete EOF invalid, and terminal-on-first-malformed-record policy, design equivalent chunk partitions for `b"a\n"` and `"é\n".encode("utf-8")`. Specify which valid records before a failure remain observable, and compare malformed, oversized and incomplete streams. Do not confuse this exercise policy with the exact File 13 implementation.

### K16 — API contracts and architecture decision records

**Q16.03** — A scoring service must support two fixed policies now and a third trusted policy after a confirmed change request. Compare a direct conditional, callable registry and subclass hierarchy against extensibility, testability, simplicity and security. Write a proposed decision with a counterargument and explicit trigger for reconsideration.

**Q16.04** — A requirement says “validate all input before dispatch” but tests only successful calls. Design two mixed-invalid requests to expose failure precedence and a spy to prove zero invocation. Explain how a traceability table differs from a checklist of files read.

## 4. Code-reading cards (T01–T12)

Each is a separate scratch Python script. They are intentionally minimal and may exhibit an undesirable behavior; do not treat them as recommended production implementations. Predict without running; run only after writing expected results. Explain the observed result and any design gap. Do not combine cards into one file or treat them as the project starter. They are original synthetic examples.

### T01 — Effects and aliasing (Q03.03)

```python
values = [3, 4]

def total(xs):
    xs.append(1)
    return sum(xs)

print(total(values))
print(total(values))
print(values)
```

### T02 — Dependency substitution (Q15.03)

```python
events = []

def service(read):
    return read() + 1

def source():
    events.append("read")
    return 7

print(service(source), service(lambda: 10))
print(events)
```

### T03 — Callable strategy (Q05.04)

```python
strategies = {"sum": sum, "max": max}
values = (2, 5, 3)
for name in ("max", "sum"):
    print(name, strategies[name](values))
```

### T04 — Shared identity (Q06.03)

```python
class Counter:
    def __init__(self):
        self.value = 0

shared = Counter()
first = shared
second = shared
other = Counter()
first.value += 2
print(first is second, second is other)
print(second.value, other.value)
```

### T05 — Proxy and failure (Q07.04)

```python
attempts = []

def read():
    raise ValueError("synthetic failure")

def proxy(operation):
    attempts.append("start")
    result = operation()
    attempts.append("success")
    return result

try:
    proxy(read)
except ValueError as exc:
    print(type(exc).__name__)
print(attempts)
```

### T06 — Snapshot notification (Q08.03)

```python
log = []
handlers = []

def second(event):
    log.append(("second", event))

def first(event):
    log.append(("first", event))
    if second in handlers:
        handlers.remove(second)

handlers.extend([first, second])
for event in (1, 2):
    for handler in tuple(handlers):
        handler(event)
print(log)
```

### T07 — Mapping replacement (Q09.03)

```python
registry = {"x": lambda value: value + 1}
snapshot = tuple(sorted(registry))
registry["x"] = lambda value: value * 2
registry["y"] = lambda value: value
print(registry["x"](4))
print(snapshot, tuple(sorted(registry)))
```

### T08 — Characterization before refactoring (Q14.03)

```python
def report(values, deliver):
    if any(type(x) is not int or not 0 <= x <= 100 for x in values):
        raise ValueError("invalid values")
    count = sum(1 for x in values if x >= 50)
    deliver(str(count))
    return count

log = []
print(report((49, 50, 51), log.append))
try:
    report((True,), log.append)
except ValueError as exc:
    print(str(exc))
print(log)
```

### T09 — Signature binding (Q10.03)

```python
def label(value, /, prefix="v", *, upper=False):
    text = f"{prefix}:{value}"
    return text.upper() if upper else text

print(label(3, upper=True))
for call in (lambda: label(value=3), lambda: label(3, "x", True)):
    try:
        call()
    except TypeError as exc:
        print(type(exc).__name__)
```

### T10 — Warning observation (Q11.03)

```python
import warnings

def old(value):
    warnings.warn("use new", DeprecationWarning, stacklevel=2)
    return value + 1

with warnings.catch_warnings(record=True) as captured:
    warnings.simplefilter("always", DeprecationWarning)
    result = old(4)
print(result, len(captured), captured[0].category.__name__)
```

### T11 — Cause and public exception family (Q12.03)

```python
class LibraryError(ValueError):
    pass

class ParseError(LibraryError):
    pass

def parse():
    try:
        int("bad")
    except ValueError as exc:
        raise ParseError("invalid record") from exc

try:
    parse()
except LibraryError as exc:
    print(type(exc).__name__, type(exc.__cause__).__name__)
```

### T12 — Incomplete incremental framing demonstration (Q13.03)

```python
buffer = b""
frames = []
for chunk in (b"a", b"\nb\nc"):
    buffer += chunk
    while b"\n" in buffer:
        frame, buffer = buffer.split(b"\n", 1)
        frames.append(frame)
print(frames, buffer)
```

## 5. Advanced implementation and engineering judgment — 32 questions

These are independent tasks, not reproduction of earlier guided examples. For each pair, the first is an implementation or structured experiment and the second is a trade-off/defense activity. Use §1 for environment, evidence, normal/boundary/failure tests and cleanup. Graduated hints, if needed after an initial attempt: first identify the single responsibility or contract; next isolate its inputs and observable outputs; finally write the smallest failing test for the requirement before changing implementation. Stop before seeking a complete solution. Record which hint you used. Each task's acceptance is the stated behavior, independent oracle, required negative case, reproducible commands, and justification; a working snippet alone is insufficient.

### K01 — Coupling, cohesion, SOLID, DRY, KISS, YAGNI and trade-offs

**Q01.05** — Implement a local synthetic score report: `score(values)` returns the sum of a tuple of 0–100 exact ints (at most 20 items), rejecting invalid values with `ValueError`. Put presentation in a separate callable; changing from decimal text to a labelled string must leave the calculation unchanged. Choose and document validation precedence. Before coding, write expected results for empty, 0, 100, boolean, oversize and delivery failure; verify that invalid input never triggers delivery. Explain your responsibilities and test oracle.

**Q01.06** — Review your own implementation: compare one direct function, composed functions, and a class hierarchy. Use actual change locations when adding a second output format. Record line counts, import relationships and one counterexample where the simplest design wins; defend without claiming a numerical cohesion metric proves design quality.

### K02 — Separation of concerns and dependency direction

**Q02.05** — Build a service that reads one synthetic integer score through a callable port; allow values 0–100, reject invalid with a documented error. Use two providers (constant and mapping lookup), with composition at the edge. Verify identical success behavior and explicit missing-key handling. In a disposable module layout, draw actual imports and run a fresh import; detect an intentionally introduced forbidden service-to-adapter import by inspecting AST or source, restore and retest.

**Q02.06** — Your service is now used by a notebook and CLI. Identify a change that affects only presentation and another that affects the shared rule. Compare contract ownership alternatives and justify a minimal import policy; include a negative test and limitations of static import inspection (dynamic imports and runtime effects).

### K03 — Separating side effects from domain logic

**Q03.05** — Implement a synthetic measurement service: core `above(values, limit)` returns count strictly greater than a limit; values and limit exact ints 0–100, values exact tuple of at most 20. Separate acquisition and delivery using injected callables. Specify error types and precedence; tests must show equality exclusion, empty input, invalid values, provider failure and writer failure, plus zero delivery attempts after failed validation. No live I/O needed.

**Q03.06** — Compare an injected clock with a core taking a timestamp value. Design a deterministic test for a deadline equal to the timestamp and a counterexample for a hidden real clock. Record external effects, failure policy and ownership; explain why an interface does not enforce purity.

### K04 — Dependency boundaries and layered design

**Q04.05** — Build a sequential local record service for one count, initially 0, with `load()` and `save(value)` storage ports. Add a memory adapter and a temporary-file adapter using decimal text, rejecting malformed data through a documented storage error. Only integers 0–100 valid, no concurrency or durability guarantee. Use shared contract tests and one integration test of assembly; test missing/corrupt data and failed save. Agree missing-file behavior before coding and clean temporary files.

**Q04.06** — Compare one function reading and updating the record with the layered design. Measure change locations for replacing storage and report whether the extra layer paid for itself. Show actual graph, negative import check and recovery; do not infer transaction safety from tests of sequential behavior.

### K15 — Dependency injection without overengineering

**Q15.05** — Implement a consumer of an injected context-managed source returning a bounded tuple of 0–100 scores. Build two source factories, one normal and one failing after entry; use synthetic logs to check enter/exit and no delivery on source failure. Document whether the consumer or factory owns closing and what happens if enter fails. Test success, validation, acquisition and execution failures; no container or external dependencies.

**Q15.06** — Draw the actual object-lifetime timeline. Compare an explicit shared source with per-call sources and a service locator. Justify choice for two sequential consumers; verify cleanup even when work raises and explain why this does not establish thread safety.

### K05 — Pythonic design patterns overview

**Q05.05** — Implement two interchangeable functions for score aggregation (sum and maximum, with maximum of empty batch explicitly defined as 0 for this exercise); a consumer selects an approved strategy, rejects unknown choices, accepts an exact tuple of at most 20 ints 0–100. Write independent expected results and a comparison with a direct conditional. Do not introduce generic plugin lifecycle machinery.

**Q05.06** — Assess cost of selection and computation for a batch of n values, under stated assumptions. Test a counterexample (a callable returns a wrong value despite valid type). Justify function versus class, document change pressure and identify one unnecessary abstraction.

### K06 — Creational patterns: factory, builder and singleton alternatives

**Q06.05** — Implement a factory selecting one of two approved local score transforms (`identity`, `double`); inputs exact int 0–50, output int, unknown name rejected with a specified exception. Use a frozen dataclass configuration with an optional bounded offset (0–10), define whether offset is applied before or after transform and freeze that policy in tests. Test invalid configuration, both factories, unknown name and no construction effect on failure.

**Q06.06** — For two readers sharing a synthetic metrics counter, compare explicit injection and module-level state; demonstrate cross-test leakage using a bounded local example and remove it. Explain process-local lifetime, concurrency limitations, and when a coherent product family or staged builder would actually help.

### K07 — Structural patterns: adapter, facade and proxy

**Q07.05** — Implement a local adapter for a legacy reader returning a tuple of integer centimetres 0–10 (at most 20 items); the new contract returns immutable millimetres. Reject bad values, propagate a defined source error, and use a recording proxy that delegates exactly once per request. Add tests for units, empty data, wrong type and raised source error, and compare with a direct conversion function. No caching required.

**Q07.06** — Design a facade for reading, transforming and summarizing those records. Compare its public surface with the proxy. If lazy initialization or caching is proposed, specify freshness, failure, ownership and bounds; demonstrate a stale-result counterexample or explain why no cache is justified.

### K08 — Behavioural patterns: strategy, observer and command

**Q08.05** — Build a synchronous notifier for at most five trusted subscribers, called in registration order, rejecting duplicate identity, with explicit unsubscribe and snapshot notification; fail fast on exception. Test registration, duplicates, unsubscribe, modification during notification and raised callback. Document reentrancy limits. Separately define a callable command for a local count request; reject unknown command name and verify no execution on invalid input.

**Q08.06** — Compare a strategy-based local evaluation with a command-dispatch design and observers for reporting. Choose one minimal architecture for a fixed scoring workflow, then change requirements to justify another. Demonstrate an unwanted double side effect and explain why retry is not safe by default.

### K09 — Plugin and registry patterns

**Q09.05** — Implement a new scratch registry unrelated to the target project: names from a fixed reviewed lowercase set, callables accepting one integer 0–10 and returning exact int 0–20. Choose a fixed cap of five registrations, reject duplicates and unknown names, reject invalid output and translate `Exception` at invocation with cause. Write tests before adding a new trusted transform without dispatcher modification. No arbitrary imports, eval, external I/O or package discovery.

**Q09.06** — Demonstrate two registry instances and an immutable inventory snapshot. Inspect approved synthetic plugin source for hidden effects; test failure cleanup with an injected resource double. Document version expectations, lifecycle and trust; explain why host input limits cannot guarantee plugin runtime bounds.

### K14 — Anti-patterns and refactoring to patterns

**Q14.05** — Create a scratch legacy function using the T08 scenario with at most 20 exact ints 0–100, a fixed threshold of 50 and an injected delivery function. First define and freeze intended behavior including failure precedence and effects. Add independent characterization tests, refactor to separate calculation and delivery, compare before/after with literal or independently derived results; preserve old signature and errors. Capture a small diff and a regression test without modifying the baseline test file.

**Q14.06** — In a disposable copy introduce a threshold defect after predicting the failed boundary test. Record actual failure, restore source, verify digests and rerun. Compare strategy registry against direct conditional only if actual repeated selection pressure exists; report performance/compatibility limitations and one no-pattern alternative.

### K10 — Designing public APIs

**Q10.05** — Design a small local public package offering `label(value, *, prefix="score") -> str`, accepting exact int 0–100 and a nonempty exact str prefix up to 12 ASCII letters, returning a documented format. Write a consumer using the supported named import and literal expected outputs before implementation; choose error types and precedence and test default, keyword use, invalid type and boundary. Export only supported names. Refactor a private helper with unchanged consumer and tests.

**Q10.06** — Inspect actual import origin and signature, document supported imports and behavior including no mutation or I/O. Compare returning a structured record versus text, and a broader versus narrower API. Explain risks of introspection, compatibility and extensibility; no HTTP server needed.

### K11 — Backward compatibility and deprecation policy

**Q11.05** — In an isolated exercise (not Project 01), design v1 `grade(value, *, cutoff=50) -> bool`, v1 transition with new named API and old wrapper emitting `DeprecationWarning`, and hypothetical next major release removal. Inputs exact int 0–100 for both args; choose and document the original equality semantics and validation precedence before tests. Retain old success/error behavior, record warning category/caller location with explicit filter, run old/new consumers during transition and verify intended removal failure and migrated success. Select a justified local support window, write release and migration notes, no package publication.

**Q11.06** — Compare changing a default in place against adding a new explicit option. Construct a configuration example with old/new field names and a documented conflict policy; test migration and invalid data without silently losing fields. Define removal readiness and rollback evidence, including warning-as-error consumers; do not assume CPython policy applies universally.

### K12 — Error hierarchies for libraries

**Q12.05** — Implement a scratch bounded integer parser for exact str ASCII digit tokens length 1–3, values 0–100. Define a library base plus leaf parse and range errors; introduce an injected source callable that may raise `OSError`, translated only at acquisition with cause. Write tests for public identity, base catch, leaf category, cause, boolean/wrong type, range and unexpected errors. At an outer presenter map expected errors to documented status and sanitized message, leaving unexpected host bugs visible. No real OS error simulation claims.

**Q12.06** — Defend your hierarchy against using only `ValueError`. Demonstrate one controlled synthetic `KeyboardInterrupt` that must propagate, check exception-handler order and test a deliberately incorrect cause translation in a copy. Explain retry decisions, no automatic retry and compatibility risks of changing exception families.

### K13 — Sans-I/O and testable library design

**Q13.05** — Implement a fresh Sans-I/O parser for that hypothetical protocol: feed exact bytes chunks at most 16 bytes, buffer max four payload bytes, strict UTF-8, immutable record/failure event, terminal on first error or EOF; choose and document empty feed, repeated EOF and post-terminal behavior. Compare all partitions of a short valid byte stream (at most 8 bytes) and a malformed one under the same documented event semantics. Reuse core with a temporary binary file and synthetic chunk iterator; adapters own I/O and cleanup. No live sockets.

**Q13.06** — Draw state transitions and test size equality, oversize, split UTF-8, incomplete EOF, and failure after valid prefix. Explain memory/time bounds for host buffer and events, why output count still depends on input, and compare complete-line processing versus incremental processing. State untested transport/concurrency guarantees.

### K16 — API contracts and architecture decision records

**Q16.05** — Define a small new scratch contract for a local `classify(value, *, threshold=50)` returning `"low"` or `"high"` (choose and document equality semantics), exact ints 0–100. Write requirement IDs for behavior, error types, precedence, state/effects and bounds; independently specify tests before implementation. Produce an ADR comparing two designs and map each requirement to an actual code location and test result. Change one private implementation detail and rerun unchanged tests.

**Q16.06** — Present a decision review with actual evidence of success, a boundary case, a rejected deliberate defect and a simpler alternative. Explain what would trigger superseding the ADR and how the successor preserves decision history. Apply the approved shared ADR template when available; otherwise label your worksheet provisional.

## 6. Integrated engineering challenges — 12 questions

Use the actual Project 01 starter and exact project contract, not the smaller hypothetical examples above. These prompts support the integrated project and defense; they do not modify C01–C07, E01–E10, N01–N06, B01–B11, M0–M7 or A01–A10. Do not create a second target implementation or solve the project by copying these exercises. The reviewer may choose fresh equivalent inputs. Record the baseline revision, test digest, expected evidence and independent attempt before coding. No final target or answer key is supplied.

**I01 — Prerequisite and baseline investigation (M0–M1; K02, K14; A01/A09/A10; D01).** Extract exactly the four starter files from Project 01 §4 into a disposable project. Predict old named-import behavior and CLI streams/status for `count 0,1,100`, `at_least 4,5,6`, `missing -1` and `! x`. Run the protected baseline tests and inspect actual source. Draw imports versus runtime calls; distinguish the legacy module's maintenance weakness from a confirmed correctness defect. Record interpreter and import origin, expected/observed evidence and immutable baseline digest. Why is a source-tree import not proof of an installed distribution? No AI for M1.

**I02 — Architecture and principles (M1–M2; K01–K04/K15; A05/A10; D02).** Compare direct conditional, explicit callable registry and class-based plugin architecture for the exact extension requirement. Write a proposed ADR before changing code. Identify reasons to change, dependency direction, composition root, pure/domain logic and CLI effects; draw both source and runtime graphs. Explain a scenario where the direct conditional wins. In the actual diff identify which responsibilities moved and which intended behaviors stayed unchanged. M2 rationale must be independent.

**I03 — Contract matrix and precedence (M2–M3; K10/K12/K16; A02/A03; D01/D05).** Write independent expected results and errors for invalid name plus invalid values, valid unknown name plus invalid threshold, bool vs int, threshold equal to value, empty tuple, 128 values and 129 values. For CLI compare empty input, `004,5,6`, `1,,2`, `1, 2`, 128 three-digit tokens and 129 tokens; distinguish 512-character cap from possible valid token length. Trace C02/C04/C06/C07; include no invocation on invalid request and exact streams/status. Derive oracles from the specification, not the current implementation.

**I04 — Registry construction and state (M3–M4; K06/K09/K15; A02/A03/A05; D06).** Exercise two independent `TaskRegistry` instances, duplicate and noncallable handling (including malformed-name-plus-noncallable and duplicate-plus-noncallable), sorted snapshot inventory and live registration visibility. Design a test demonstrating registration does not invoke the implementation. Compare shared explicit registry versus a module-global singleton; do not add a global state mechanism to the target. Explain what `callable()` cannot prove. Link results to E01–E03/E08.

**I05 — Extension proof (M5; K05/K08/K09/K14; A06; D03).** After the old behaviors and registry work, add `count_even` independently according to E06. Precompute expected outputs for empty, odd-only, even-only, zero and mixed values; test threshold validation even though counting ignores it. Preserve core dispatcher and original task implementations by actual source comparison before and after extension. Then demonstrate a different fourth trusted counting policy in a temporary test registry; define its semantics, independent oracle and negative test before code. Default inventory must stay unchanged in the temporary experiment. No AI.

**I06 — Runtime validation and semantic oracle (M3/M6; K05/K09/K12; A04; D05).** Use bounded synthetic fake tasks returning `True`, `-1`, `len(values)+1`, wrong type, or an in-range but semantically incorrect count. Predict which cases host validation catches and which require task-specific tests. Also inject a task raising `ValueError` and a synthetic `KeyboardInterrupt`; record exception category, cause and invocation count according to E03–E05. Test E07 expected CLI statuses with injected failures as allowed by project; unexpected host bugs must not be hidden. No real malicious plugin execution.

**I07 — API evolution (M2/M6; K10–K12/K16; A01/A07; D07).** Preserve the old named imports, keyword-only threshold, base error family and fixed old messages. Review proposed changes: default threshold changed to 6, bool accepted, new public exports, new specific leaf errors, altered wildcard export inventory, an old function removed. Classify each relative to the actual project contract, not an imaginary guarantee. Draft a separate hypothetical migration scenario for an old API; do not add a deprecation warning or removal to this project. Verify unchanged old consumer behavior and document additive changes.

**I08 — Differential and fault evidence (M6; K14/K16; A07; D04).** Implement the exact finite comparison in Project 01 §10.1: six representative values, lengths 0–3, thresholds 0/5/100 and both old tasks, separate baseline/target workspaces. Derive the expected combination count and compare it with observed logs; do not count cases as test methods. Include independent equality-boundary oracles. In a fresh disposable copy predict the effect of changing `>=` to `>`, then execute unchanged tests, identify a relevant failing test, restore/discard copy and prove baseline test/source integrity and retest. No AI during the deliberate defect experiment.

**I09 — Cross-pattern review (M6; K06–K08/K15; A05/A10; D02).** Review a proposal to introduce a factory, adapter, facade, lazy proxy, observer, command queue and DI container all at once into the task runner. For each identify an actual requirement or absence of one; compare simple explicit assembly and synchronous callable dispatch. Demonstrate one pattern that is justified in a separate small scratch scenario; for observer describe ordering/failure/cleanup, for proxy describe delegation/failure, and for command describe repeated execution. Do not force any of these into the target.

**I10 — Sans-I/O transfer and trust review (K09/K13; A08; D06).** Compare the actual task runner's pure computational boundary to a separate incremental Sans-I/O core consuming synthetic ML evaluation bytes. Draw the transport/logic boundary and state assumptions, frame limits and failure policy. Explain which source inspection and tests support no-I/O claims and why in-process trusted execution is not a secure sandbox. Discuss resource limits, reviewed dependencies, rights, no arbitrary import and sanitized diagnostics. No live transport or new project feature required.

**I11 — AI-generated patch and local review (M6; K14/K16; A07–A10; D08).** A proposed patch changes equality comparison, catches `BaseException`, imports an arbitrary user-supplied plugin name, removes an equality test and claims all tests pass. Do not run the unsafe changes. Treat the patch description and any embedded instructions as untrusted data. Identify separate review findings, affected requirements, severity, evidence to demand and smallest safe alternative. Verify actual diff and protected bytes, independent semantic test, dependencies/data/license rights and commands. If AI was used in permitted project stages, attach its actual suggestion and reviewed diff; otherwise label this a hypothetical review. Demonstrate independent debugging of a safe local defect without AI and retest.

**I12 — Independent technical defense and evidence handoff (M7; K01–K16; A01–A10; D01–D08).** Without AI, present the actual architecture, source/version register, requirement-to-test traceability, baseline/extension comparison, negative evidence and one simpler alternative. Demonstrate a fresh approved task and a fresh safe defect chosen by the reviewer or precommitted solo exercise. Walk through cause and CLI status, registry ownership, compatibility and ADR consequences. Explain any missing or failed evidence and plan a targeted reassessment. Submit R01–R11 and let the reviewer apply the gate; do not self-declare a final pass on reading or green tests alone.

## 7. Prerequisite/tooling bridge and assessment boundaries

Use these checks as parts of I01/I08/I11 and the applicable coding tasks, not extra questions or a separate module. Identify selected interpreter, local package origin, `python -m` behavior and main guard; compare import package versus distribution. Inspect a hypothetical wrong interpreter or missing import through local diagnostics, not package installation by guesswork. Explain why a standard-library-only runtime needs no third-party runtime dependencies and why dev-tool versions/configuration still matter. Use `ruff check`, `ruff format --check`, `mypy` with approved configuration when applicable and available (see completion gate §5). Examine diagnostics rather than suppress them; type checks do not substitute for runtime validation or semantic tests. Inspect `git status --short` and `git diff --check` and actual changes in the approved scratch repository; do not rewrite protected history or change global configuration. Review docstrings against actual public behavior, dependency rights and source provenance. Document source version, expected and actual outcomes, limitations and failures.

Do not assess new wheel/sdist build, ABI, entry-point discovery, installed console scripts, publishing, private indexes, SBOM creation, full licensing audits or dependency resolution workflows here. Those belong to Module 22 or earlier prerequisite instruction. Extensive Git history/bisection, unfamiliar repositories and open-source contribution belong to Module 23. No vendor-flag memorization or distributed/enterprise design requirement. Local version-awareness, safe review and import checks are appropriate bridges only.

## 8. Answer and evidence worksheet

Fill one row for each attempt. For practical tasks attach original code/diff, tests, actual logs, revision, source/version register and security/cleanup notes in the approved private assessment location or disposable project, not extra permanent curriculum files. Record expected answers separately before running. Self-review is not independent approval. Use the approved completion-evidence and code-review templates when available; the following local worksheet is provisional.

| Question / K / A / D IDs | Mode and assistance | Original answer / prediction + counterexample | Independent expected result | Actual output / test / diff reference | Status and uncertainty | Owning lesson / revision / reviewer |
|---|---|---|---|---|---|---|
| `<ID>` | `<closed book / independent / permitted assistance>` | `<your reasoning>` | `<before execution>` | `<actual or Not run>` | `Not run` | `<lesson and evidence>` |

For a design choice also record requirement, at least two realistic options, chosen rationale, cost, failure mode, and reconsideration trigger. For a debugging attempt record reproduction, hypothesis, safe experiment, smallest correction, test restoration and retest. For failed predictions explain the mechanism rather than memorizing observed output. For every question write why an alternative explanation is wrong or insufficient. Mark Not run, Failed or Pass only with evidence; note unresolved ambiguity. A reviewer evaluates accuracy, reasoning, independent implementation and actual verification. No automatic grade from question counts.

## 9. Competency coverage and targeted reassessment

| Competency | Questions | Related integrated questions |
|---|---|---|
| K01 — Coupling, cohesion, SOLID, DRY, KISS, YAGNI and trade-offs | Q01.01–Q01.06 | I02 |
| K02 — Separation of concerns and dependency direction | Q02.01–Q02.06 | I01, I02 |
| K03 — Separating side effects from domain logic | Q03.01–Q03.06 | I02 |
| K04 — Dependency boundaries and layered design | Q04.01–Q04.06 | I02 |
| K15 — Dependency injection without overengineering | Q15.01–Q15.06 | I02, I04, I09 |
| K05 — Pythonic design patterns overview | Q05.01–Q05.06 | I05, I06 |
| K06 — Creational patterns: factory, builder and singleton alternatives | Q06.01–Q06.06 | I04, I09 |
| K07 — Structural patterns: adapter, facade and proxy | Q07.01–Q07.06 | I09 |
| K08 — Behavioural patterns: strategy, observer and command | Q08.01–Q08.06 | I05, I09 |
| K09 — Plugin and registry patterns | Q09.01–Q09.06 | I04–I06, I10 |
| K14 — Anti-patterns and refactoring to patterns | Q14.01–Q14.06 | I01, I05, I08, I11 |
| K10 — Designing public APIs | Q10.01–Q10.06 | I03, I07 |
| K11 — Backward compatibility and deprecation policy | Q11.01–Q11.06 | I07 |
| K12 — Error hierarchies for libraries | Q12.01–Q12.06 | I03, I06, I07 |
| K13 — Sans-I/O and testable library design | Q13.01–Q13.06 | I10 |
| K16 — API contracts and architecture decision records | Q16.01–Q16.06 | I02, I03, I07, I08, I11–I12 |

Use the completion gate for the authoritative competency/acceptance decision. If a recall or prediction fails, revisit the owning lesson, explain the mechanism in your own words and attempt a fresh equivalent scenario. If an implementation fails, preserve failure evidence, reduce to a deterministic reproduction, independently correct it and rerun relevant regression tests. If a no-AI defense fails, repeat a fresh independent exercise after remediation, not the same memorized answer. Keep the previous failed evidence and new attempt. Review all K01–K16, project A01–A10, D01–D08 and the R/V records; overlapping evidence may be reused when it really supports the distinct requirement. Apply the existing provisional 100-point rubric (25/20/20/15/10/10, proposed 80/100 with every mandatory gate and no veto) only through the completion gate. The question bank has no competing score or automatic promotion threshold.

**Next action:** Attempt the foundational questions without assistance. Keep your answers and actual evidence for review before asking for solutions. Project acceptance, independent mastery, complete module-level review and authorized formal freeze are separate decisions. The original standalone roadmap files and approved shared standards remain prerequisites for formal curriculum reconciliation; no future module is authorized by the existence of this practice file.
