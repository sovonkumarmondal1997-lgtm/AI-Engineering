# API Contracts and Architecture Decision Records

**Discipline:** `02-Python Programming & DSA`  
**Stage:** `01-Programming & Computational Thinking`  
**Category:** `C04-Software Design, Architecture and Package Engineering`  
**Module:** `16-Software-Design-Principles-Patterns-and-Library-API-Design`  
**Subcategory:** `SC03-Public-API-Contracts-Compatibility-and-Library-Design`  
**Lesson:** 16.16 — final technical lesson (scheduled lesson 16 of 16)  
**Level:** Foundation to advanced application within Module 16  
**Environment:** Python 3.13; standard library only; isolated local scratch workspace.

## 1. Purpose, prerequisites and learning progression

Imagine a team building a reusable model-evaluation tool. One developer writes `run(name, values)`; another uses it inside a reporting pipeline. Does `name` accept uppercase letters? Can `values` be empty? Does `run` modify the caller's list? Can a failed operation be retried? How can a new operation be added? Why does this tool use a registry rather than a conditional? A function signature alone answers very few of these questions. The answers are engineering commitments, not incidental details.

An **API contract** records what callers and providers can rely on. An **Architecture Decision Record (ADR)** records why a significant design choice was made, the alternatives considered, and the consequences accepted. Together they turn requirements into explicit engineering decisions and enable verification by people who did not write the implementation.

This lesson consolidates the design and library engineering work of Module 16. It develops a small local task runner from requirements to contract, ADR, consumer tests, implementation, verification and reconsideration. It is not a full enterprise architecture methodology, distributed workflow system, HTTP API design lesson or installed-plugin discovery tutorial.

By the end, you should be able to:

- Translate ambiguous needs into functional, behavioral and measurable non-functional requirements.
- Specify inputs, outputs, preconditions, postconditions, invariants, errors, ownership, compatibility and failure precedence.
- Write a decision record before implementation, compare alternatives against actual drivers, and state limitations honestly.
- Use requirement identifiers to connect a contract, ADR, implementation and independent test evidence.
- Identify what is merely proposed, what is implemented and what is experimentally supported.
- Maintain and supersede a decision without erasing its history; design a safe migration when a contract changes.
- Defend a simpler solution when a pattern is unnecessary and demonstrate an extension without modifying existing dispatch logic.

### 1.1 Prerequisite diagnostic

| Prerequisite | Before continuing, explain or demonstrate | Remediation |
|---|---|---|
| 16.10 public APIs | What would break if a keyword parameter were renamed? What does `__all__` control? | [File 10](10-designing-public-apis.md) |
| 16.11 compatibility | Why can adding an export affect an existing consumer? Why is deprecation not removal? | [File 11](11-backward-compatibility-and-deprecation-policy.md) |
| 16.12 exceptions | Explain an exception family and `raise ... from exc` | [File 12](12-error-hierarchies-for-libraries.md) |
| 16.13 Sans-I/O | Distinguish explicit input/output values from externally driven I/O and state | [File 13](13-sans-io-and-testable-library-design.md) |
| 16.02–04, 16.15 | Draw allowed source dependencies; assemble components outside the core | SC01 lessons |
| 16.05–09, 16.14 | Compare a direct call, strategy, registry and pattern-based refactor | SC02 lessons |
| Module 08, C03 typing and C05 Module 09 testing bridge | Run a package module and `unittest`; explain `Callable` and runtime validation | Review the corresponding prerequisites |
| Shared ADR standard | Locate the approved `architecture-decision-record-template.md` under the stage's `00-Shared_Standards_and_Templates/` | Obtain the approved template before formal submission |

Quick diagnostic answers: keyword names may be part of the supported call contract; `__all__` influences wildcard imports and signals a supported surface but does not prevent access to other names; exception chaining preserves the originating exception for diagnosis; an annotation does not validate a runtime value. If these explanations are unfamiliar, revisit the preceding lessons before writing the runner.

**Template requirement:** use the approved shared ADR template for assessed work. The exact approved template is not available in this lesson's working materials. The teaching skeleton in §5 is an explicitly provisional local format, not a replacement or approval of that template. Map the fields to the approved version when available; retain required fields and evidence. Do not mark the template compliance gate complete solely by copying the local example.

## 2. Requirements, specifications and contracts

### 2.1 Vocabulary

A requirement describes a needed capability or constraint. A specification states the expected behavior precisely enough for someone to implement and evaluate it. An API is the supported interface through which software components interact. An API contract is the observable agreement at that interface. A Python callable, constructor, method, class, exception type or supported import path may all participate in that agreement. It is not necessarily an HTTP endpoint.

An architectural decision selects a significant structural or operational approach for satisfying requirements under constraints. An ADR preserves the reasoning for the selection. A test demonstrates a specific observation of the implementation under particular conditions. It cannot establish every possible property of the implementation simply because it passes.

| Artifact | Question | Example |
|---|---|---|
| User need | What problem must be solved? | A reporting caller needs to run a known aggregation task. |
| Functional requirement | What capability is necessary? | Execute a registered task by name. |
| Behavioral requirement | How must it behave? | Reject unknown names before calling any task. |
| Non-functional requirement | Which measurable quality or constraint matters? | At most 64 integers per call; no core-controlled external I/O. |
| Contract | What can the caller/provider rely on? | `run('count', (2, 4))` returns exactly integer `2`. |
| ADR | Why this design? | Explicit registry permits trusted extensions without changing dispatch. |
| Implementation | How is it realized? | A validated name-to-callable mapping owned by a runner instance. |
| Verification | What evidence supports the commitment? | An independent test checks unknown name, exact result, and no callback. |

A requirement such as “make it scalable” is incomplete. Ask what scales: number of task definitions, record count, requests per second, concurrent users, or deployment locations? Ask for the workload, budget, acceptance threshold and measurement method. “Support extension without editing dispatch for up to eight local operations” is precise enough to guide the small exercise. It does not promise a fleet of workers or performance under traffic.

### 2.2 Contract versus implementation

A consumer can rely on a supported import path, documented return type, error category and ordering guarantee. It should not rely on the name of a private dictionary unless that name has intentionally become part of the supported interface. The provider can use a dictionary or a tuple scan internally provided the observable contract continues to hold. This distinction permits refactoring and reduces coupling.

Suppose `count` currently returns the result of `len(values)`. The contract is the number of accepted elements, not that the implementation must call `len`. A replacement using a loop can be behaviorally compatible for valid inputs, but could be slower. If performance is part of the contract, that matters too. Conversely, if an ADR selects a dictionary for reviewability, changing to a tuple scan may require reconsidering the decision even if every public test still passes. Contract verification and architectural review answer different questions.

A good contract is neither a vague promise nor a transcription of every implementation line. Document only what callers need to rely on and what the provider is prepared to maintain. If an interface accepts a tuple of integers, does it also accept lists? If a failure message contains a path, is its exact string stable? Is the output order part of the API? Make each choice explicit instead of forcing consumers to guess.

### 2.3 Requirements discovery

Start with a consumer scenario. Ask the owner what must happen on success, what can be rejected, what can be repeated, and what failure information is useful. Identify trust boundaries, data sensitivity and resources. Separate mandatory constraints from preferences and assumptions. Ask what evidence would persuade a reviewer. A designer should not invent latency promises, cross-platform guarantees or business rules just to make the specification appear complete.

For the guided exercise the owner is a fictional local evaluation team. The agreed scope is synthetic integer scores, three trusted tasks and a foreseeable fourth task. There is no external user, credentials, file input, network, GPU, or paid API. An immutable input shape is chosen for a narrow reproducible boundary; consumers needing arrays or streams must use an adapter or a later contract. Requirements in later projects can differ.

## 3. Formalizing observable behavior

### 3.1 Preconditions and validation

A **precondition** describes the state or arguments required for the promised normal behavior. In a design-by-contract style, the caller must meet that obligation; the provider promises the specified result when it is met. Public defensive APIs often additionally specify what happens when the condition is violated. Do not confuse a documented precondition with a runtime check: neither Python annotations nor prose automatically enforce one.

For `run(name, values)`, normal completion requires a valid registered name and a tuple of 1–64 exact integers in `[0, 1000]`. The library also promises a specific exception for malformed input. If callers pass invalid data, that failure is defined behavior, not a permitted successful result. Validation of user input must not rely on `assert`, which can be removed when Python is run with optimization.

### 3.2 Postconditions

A **postcondition** is a property required after the operation completes normally. Examples: count returns the length of the accepted tuple; sum returns its arithmetic total; max returns its largest element. The runner also checks a common envelope: the result is an exact `int` in `[0, 64000]`. The envelope is necessary but not sufficient for correct semantics. A buggy count task returning `0` satisfies the range but violates count's postcondition on nonempty input. Independent task-specific tests must check the meaning, not merely the shape.

Postconditions may describe state and effects as well as return values. The runner makes no mutation to the input and invokes the selected callback once on a valid request; if validation fails, it invokes none. The trusted plugin contract prohibits externally visible side effects and requires deterministic operation. Arbitrary Python callables can violate that obligation; a host range check does not enforce determinism or prevent I/O. Distinguish host guarantees from participant obligations.

### 3.3 Invariants

An invariant is a condition that holds at specified stable boundaries, such as after construction and after every supported public method completes or fails. Here:

- Every entry has a unique, valid name and a callable provider.
- The registry has 1–8 entries and no supported mutation operation.
- The public name inventory is sorted, stable and separate from internal storage.
- Each runner owns its own registration mapping. Construction of one instance does not change another.

An invariant is not necessarily true at every intermediate instruction during construction; it must hold before a successfully constructed object is made available to consumers. If construction fails, no usable runner is returned. A read-only mapping view protects normal writes through the mapping interface, not the entire Python object from malicious reflection or reassignment of private fields. Plugins are not frozen by making the mapping read-only.

### 3.4 Error contract and precedence

Choose failures according to caller recovery, not merely implementation details. A caller can fix invalid input, select an available operation after an unknown-task error, or report an execution failure to the maintainer. A caller should not have to parse diagnostic text to distinguish these cases. Exception types and public attributes may form a stable interface; exact message text may be intentionally unstable.

Multiple errors may be present. With an unknown but syntactically valid name and malformed values, should the caller see an unknown-task error or an invalid-input error? Both policies are possible. If the order is observable and important, specify it and test it. This exercise chooses name syntax, name lookup, then payload validation, then task invocation, then result validation. It neither retries nor returns a placeholder on failure. The exception translation is narrowly scoped to invocation; `BaseException` subclasses outside `Exception` are not caught. A wrapped programming error is still a defect, not proof that a request is retryable.

### 3.5 Contract strength and substitution

A provider that claims to support the same interface should accept the promised input domain and supply the promised results. A replacement that silently requires an extra nonempty constraint or returns a different unit can break consumers despite matching type annotations. For example, a task that accepts only positive integers cannot replace a task accepting zero unless the interface changes or the adapter handles that case. This is the behavioral aspect of substitutability from earlier lessons.

A plugin name describes a semantic operation. The host's shared callable interface cannot ensure two different implementations mean the same thing. A new task may have a different documented operation under a new name. Replacing the implementation of an existing name requires preserving its semantics, including boundary cases and stable error behavior.

## 4. Functional, behavioral and non-functional requirements

### 4.1 The guided scenario: local evaluation command runner

A consumer wants to count, total and find the maximum of validated synthetic integer scores. Task authors can add another trusted aggregation through explicit registration without editing the dispatcher. This is an exercise in component design, not a machine-learning metric standard. Integer scores deliberately avoid floating-point ambiguity in the first contract exercise.

The stable public surface is a source-directory import package named `task_contracts`. Consumers import `Runner`, `TaskError`, `InvalidRegistration`, `UnknownTask`, `InvalidInput`, `TaskExecutionError`, and `InvalidResult` from its package root. Built-in task functions belong to the demonstration's composition module, not the public library surface. No installation or distribution compatibility is claimed. The `Task` type alias is internal; the callable contract is documented for extension authors.

| ID | Requirement | Acceptance oracle / limitation |
|---|---|---|
| R01 | Register 1–8 trusted entries with unique names and callable values. Names: exact `str`, 1–16 ASCII lowercase letters/digits/underscore, first letter lowercase ASCII. | Valid entries work; malformed shape, duplicate, invalid name, count or noncallable raises `InvalidRegistration`. |
| R02 | `names()` returns sorted tuple of all registered names. | Independent expected tuple; empty registry rejected. |
| R03 | `run(name, values)` selects by exact name, never performs implicit normalization, imports or discovery. | Invalid name -> `InvalidInput`; valid absent name -> `UnknownTask`. |
| R04 | Payload is an exact tuple, 1–64 exact `int` values, each 0–1000 inclusive. | Reject bool, subclasses, lists, floats, empty, oversize, out-of-range. |
| R05 | Built-ins meet count/sum/max semantic contracts. | Count `(0, 1000, 2)` -> 3; sum -> 1002; max -> 1000; test extremes. |
| R06 | Invoke selected task once on valid request; none before validation succeeds; require exact integer result 0–64000 inclusive. | Recording callable, wrong shape/type/range; generic envelope not semantic proof. |
| R07 | Translate ordinary invocation exceptions into `TaskExecutionError` with original exception as cause; do not catch `KeyboardInterrupt`, `SystemExit` or other non-`Exception` failures. | Failure and cause tests; no retry; distinguish invalid result. |
| R08 | Preserve instance-local registry inventory, with no public registration after construction; preserve input value. | Two independent runners; no mutation method; tuple unchanged. |
| R09 | New trusted task can be supplied by composition without modifying dispatcher or previous public behavior. | New `minimum` operation; old consumer results unchanged; direct comparison. |
| R10 | Supported imports, parameter names, success semantics, error families, precedence and ordering remain stable during the exercise's compatible evolution. | Signature and public behavior checks; no universal release window or arbitrary introspection guarantees. |
| R11 | Core controls no external I/O; no external dependencies, dynamic loading or user-provided code paths. | Review imports and call sites; import test; trust plugin authors; no sandbox claim. |
| R12 | Bound host work by configured size limits and use clear error messages without embedding supplied payloads or arbitrary exception text. | Oversize rejection, error inspection; no wall-clock or process-memory guarantee for plugin execution. |

### 4.2 Input and output specification

| Operation | Input | Normal output | Failure |
|---|---|---|---|
| `Runner(entries)` | Tuple of `(name, callable)` tuples | New usable runner | `InvalidRegistration` |
| `runner.names()` | No arguments | Sorted `tuple[str, ...]` | No expected domain failure after valid construction |
| `runner.run(name, values)` | Name and bounded immutable tuple | Exact `int` within envelope | See R03–R07 |

The public parameter names `entries`, `name`, `values` are supported for keyword calls. A Python call that fails to bind arguments (e.g., an extra keyword) raises Python's own `TypeError` before the body executes; it is outside the domain error translation. Low-level interpreter failures outside the defined validation or task exception boundary are not normalized into `TaskError`.

The constructor accepts exact tuples for both the collection and entries; it rejects malformed entries from left to right. The name syntax is `[a-z][a-z0-9_]{0,15}`. Duplicate checking follows validation of entry structure, name and callable. `callable()` does not prove signature compatibility or runtime behavior; a wrongly shaped callable may be accepted at registration but raises a wrapped invocation error later. That choice keeps registration simple; a stronger plugin certification process could include contract tests before registration, but is not equivalent to a sandbox.

### 4.3 Non-functional requirements need evidence

For a real evaluation library, stakeholders may specify peak memory, p95 latency under a named workload, reliability, accessibility of diagnostics, compatibility window, dependency policy and privacy constraints. For example: “p95 under 5 ms for 10,000 local count calls of 64 integers on machine X, excluding process startup” would be an illustrative performance target, not a measured result or a requirement of this exercise. Measure with an agreed interpreter, hardware, data distribution, warm-up and methodology before asserting compliance.

Our limits bound host iteration and validation, not plugin internals. A callable can loop forever, allocate memory or block. Security requires a separate threat model, enforced isolation, permissions and resource controls if untrusted code is ever in scope. A registry is a selection mechanism, not authorization. No performance benchmark is necessary for this bounded educational case; a complexity analysis and limit tests are appropriate, with the unmeasured performance risk recorded.

## 5. Architecture Decision Records (ADRs)

### 5.1 Why a record is different from a design document

A design document can describe many components and how they fit. A contract describes what a consumer relies on. An ADR focuses on a consequential choice: which alternative was selected, why, and what trade-offs follow. Architecture includes significant choices about dependencies, boundaries, interfaces, persistence and quality attributes. A small project can use ADRs without adopting heavyweight architecture governance.

The purpose is to preserve the decision context for future maintainers. For example, “we chose a registry” is an announcement, not a meaningful ADR. “We chose an instance-owned registry because trusted extensions must be added without dispatch edits, and we accepted the cost of explicit registration and separate plugin contract tests” describes the rationale. If extensions stop being a requirement, the decision may no longer be appropriate.

### 5.2 Decision drivers, constraints and assumptions

A driver is a requirement or quality that distinguishes alternatives. A constraint limits the feasible solution space (e.g., standard library only, no discovery). An assumption is a belief on which the decision depends (e.g., all providers are trusted code reviewed by the application team). An assumption can later be invalidated; it must not be restated as a proved fact. A risk is an uncertain adverse outcome. A consequence is an effect of the choice, positive or negative. Alternatives should include the simplest viable approach and the current/no-change design when appropriate.

Consider a conditional, a registry, automatic discovery, and a direct function call. The registry is not automatically superior because it is a named pattern. For a fixed pair of simple functions, a conditional or direct call may be more readable. In this exercise the requirement R09 makes central dispatch edits undesirable; explicit registration meets that requirement with fewer mechanisms than automatic discovery. The decision is context-specific.

### 5.3 Provisional ADR skeleton for practice

Use the following field layout in your scratch project until the approved shared `architecture-decision-record-template.md` can be consulted. This is a teaching scaffold, not an institutional standard. Field names and status values vary across teams; use the team's agreed convention for assessed work.

```text
ADR-NNN: <short decision-oriented title>
Status: proposed | accepted | rejected | superseded
Date: <decision date, not the date of a future deployment>
Owner / decision authority: <role or accountable person>
Related requirements: <stable requirement IDs>
Context and problem: <why a decision is needed now>
Drivers: <prioritized differentiating requirements>
Constraints and assumptions: <facts and uncertain premises separated>
Considered alternatives: <including simplest or no-change where feasible>
Decision and rationale: <selection, why it wins in this context>
Consequences: <benefits, costs, risks and follow-up work>
Validation plan: <checks, thresholds, evidence location, known gaps>
Reconsideration triggers: <events that would require re-evaluation>
Related records: <supersedes / superseded by, contracts and references>
```

An owner maintains the record; acceptance authority belongs to the project, not a generated document. Record consulted stakeholders if needed. Use meaningful identifiers and durable links; do not put secrets or private customer inputs in ADRs. If actual evidence is missing, write “not yet measured” or “proposed” rather than claiming an implementation is production-ready. A decision may be accepted before the implementation is verified, as long as those two statuses are distinct.

### 5.4 ADR granularity

Record a choice if reversing it has significant cost, it establishes a cross-component contract, it affects a critical quality attribute, or future maintainers need context. Do not produce an ADR for every variable name, loop or whitespace correction. A small helper extraction can be explained in a code review. One ADR should have a coherent decision focus; split records when two decisions have independent drivers and lifecycle. A good ADR is usually short enough to review without hiding essential risks.

## 6. Worked decision: explicit registry versus dynamic discovery

Before writing implementation code, read the requirements and compare the options. Try selecting one independently. Which requirement makes a simple direct call less suitable? Which alternative adds the largest trust and lifecycle burden? Could a conditional meet everything if the extension requirement were removed?

### 6.1 Comparative reasoning

| Alternative | R09 extension without dispatch edit | Reviewability / trust | Cost and limitations |
|---|---|---|---|
| Direct function calls | Not a named dispatcher | Very simple; explicit caller imports | Each caller chooses its operation; sufficient for a single operation |
| Conditional `if`/`elif` | Usually requires editing central dispatch | Simple for fixed task set | Extension and dispatcher changes become coupled |
| Explicit instance registry | Yes, by supplying new entry | Visible composition and validation | Requires inventory, duplicate policy, callback contract tests |
| Automatic package discovery | Possible | Requires discovery, installation, provenance and failure policies | Unneeded mechanisms for trusted local tasks; later Module 22 owns entry-point discovery |

This is a qualitative analysis, not a fabricated weighted score. Drivers R09 and R11 are mandatory; the instance registry satisfies both within the scope. Performance is a secondary issue because the inventory and payload are bounded. No measured latency claims are made. If task selection were fixed at compile time, the direct call might win.

### 6.2 ADR-001 — choose explicit registration for trusted local tasks

**Status:** proposed before coding; the sample decision is eligible for exercise-level acceptance after checks, not a real organization's approval.  
**Owner:** fictional application maintainer.  
**Related requirements:** R01–R03, R08–R12; R04–R07 constrain the execution boundary.  
**Date:** use the date you actually decide in your scratch record.

**Context:** three local aggregations are needed; additional trusted tasks are expected. Consumers select a task by name. Dispatch should not be edited for every extension.

**Drivers:** explicit reviewable registration, predictable failure semantics, independent runner instances, extension without central code changes, and simple local testing.

**Constraints:** Python 3.13, standard library only, bounded synthetic values, no automatic discovery or remote execution. **Assumptions:** maintainers control the callables; sequential invocation is sufficient; eight tasks and 64 values are sufficient; no untrusted providers or persistence requirements.

**Alternatives:** direct calls, conditional dispatch, explicit registry and automatic package discovery, compared above.

**Decision:** construct the runner with a tuple of trusted `(name, callable)` entries. Validate it once, store a private read-only mapping, expose a sorted name inventory, and use a narrow callable contract. Separate task selection from registration and invocation. Keep the application composition outside the runner.

**Rationale:** the registry meets R09 without the discovery machinery or hidden global state. Constructor injection makes configuration visible, and a fresh runner can be built in a test. A duplicate is an error rather than a silent overwrite.

**Consequences:** adding a task requires explicit composition and its own semantic tests; a common output envelope cannot establish mathematical correctness; constructor validation and error classes add code; in-process callbacks remain trusted; there is no hot reload, timeout enforcement or automatic retry.

**Validation plan:** contract tests T01–T29 in §8; unchanged consumer behavior when adding a fourth task; compare with direct call; source dependency graph and import-safety checks; mutation experiments and exact restoration. Results are not known until these commands are run. The source review is not a security certification.

**Reconsideration:** revisit if providers become untrusted, runtime discovery is required, concurrency or process isolation is needed, limits are exceeded by legitimate workloads, or extension needs disappear. Do not introduce these features preemptively.

**Related records:** contract R01–R12 (§4, §7); prospective ADR-002 in §11; test traceability (§10). Copy these stable references into your scratch record and link actual files when you create them.

### 6.3 Architecture and dependency diagram

```text
Source dependencies (A -> B means A imports B):
consumer.py -> task_contracts package root -> runner.py -> standard library
            -> builtin_tasks.py -> no project dependency
test_contracts.py -> supported package root, builtin_tasks

Runtime collaboration:
consumer builds tuple of trusted (name, callable) pairs
              |
              v
Runner constructor -> validate -> immutable registration view
              |
consumer.run(name, values)
              v
name syntax -> lookup -> input validation -> selected callable
                                                 |
                                  exception or returned value
                                                 v
                           translate error / validate output
                                                 |
                                                 v
                                         consumer result
```

No plugin is imported on demand by a user name. The runtime call from the runner to an injected callable does not imply a source import from the runner to the concrete task module. This is dependency inversion at a small scale, using functions instead of a new abstract class hierarchy. There is no need to introduce factories, event buses, or separate service layers for this exercise.

## 7. Contract-first design: precise state and execution policies

### 7.1 Worked trace

Predict each result before executing any code. Given entries `('sum', total)`, `('count', count)`, `('max', largest)` and a payload `(0, 4, 9)`, `names()` returns `('count', 'max', 'sum')`; `run('sum', (0, 4, 9))` selects total and returns `13`; `run('count', (0, 4, 9))` returns `3`; `run('max', (0, 4, 9))` returns `9`. `run('missing', ())` raises `UnknownTask`, even though the values are invalid, because lookup precedes input validation. `run('SUM', ())` raises `InvalidInput` earlier because the name is malformed. No task runs in either failure case.

For the shared input domain of 1–64 nonnegative integers each at most 1000, count ranges from 1–64, sum ranges from 0–64000, and max from 0–1000. The common envelope `[0, 64000]` includes all three. A return of `True` must not pass merely because `bool` is a subclass of `int`; the contract specifies exact type. A return of `64000` is valid under the generic envelope, but for `count` it is incorrect. Use a separate semantic test for each built-in or extension.

### 7.2 State and ownership

| Stable state | Allowed transition | Observable outcome |
|---|---|---|
| No usable runner | Construct with valid entries | Ready; unique registry |
| No usable runner | Construct with invalid entries | Raises; no returned instance |
| Ready | `names()` | Ready; sorted tuple |
| Ready | Valid `run` + valid task result | Ready; returned integer |
| Ready | Validation, lookup or result failure | Ready; typed error |
| Ready | Task throws `Exception` | Ready; wrapped error with cause |
| Ready | Need different inventory | Construct another runner | Old registry remains unchanged |

The state model covers the runner's own registry. A trusted callback could maintain private state or perform I/O in violation of its obligations; the host does not roll back those effects. The runner cannot promise successful subsequent execution after an arbitrary task corrupts process state. “Ready” here means no supported mutation of the runner's registration state occurred, not universal recovery. Resource ownership: the runner holds callable references for its lifetime, does not create external resources, and does not own or close resources captured by those callables. In this lesson the providers are pure functions. If lifecycle-bearing providers are later needed, specify acquisition and cleanup separately before accepting them.

### 7.3 Compatibility expectations

Consumers rely on the documented root imports, `Runner(entries)`, `names()`, `run(name, values)`, the accepted domain, the result semantics for existing built-ins, the sorted inventory for a given instance and the stable exception families and precedence. Do not silently change those commitments. Error messages may improve without changing the error class; exact text is not promised. Private storage names, representation, method implementation, and the demonstration module are not part of the supported API. `__all__` is a declaration of exports, not access protection.

New tasks may be added by creating a new runner with an additional entry; its inventory will intentionally differ. A consumer testing an exact list for a fixed configured instance should still pass with that same configuration. Do not claim that every consumer will tolerate adding an operation to a default configuration. Changing the registration limit, name syntax, or validation precedence requires impact analysis. File 11 describes deprecation and migration; File 12 explains why exception changes can be breaking.

## 8. Guided practical lab — write the consumer tests before implementation

**Goal:** implement and verify the contract and the ADR, rather than implementing a pattern and inventing a justification afterward. **Difficulty:** intermediate. **Prerequisites:** §1 and earlier tests lesson. **Tools:** Python 3.13, editor, terminal; no downloads, package installations, credentials, network, or external services. Use a new scratch directory outside the curriculum tree. All code below is for that disposable workspace; no permanent project folders or extra lesson files are required. Use `python` or your already configured Python 3.13 executable; Windows PowerShell users may use `py -3.13` if installed. Verify `python --version` before continuing.

Create the following files using your editor. Do not overwrite an existing repository. Keep the proposed contract and ADR from §4–6 in your notes before implementation. The complete tests are supplied only for the guided lab; the independent exercises in §12–13 have no full implementation solutions.

```text
scratch-contract-runner/
├── task_contracts/
│   ├── __init__.py
│   └── runner.py
├── builtin_tasks.py
├── consumer.py
└── test_contracts.py
```

### 8.1 Consumer contract tests: `test_contracts.py`

Write this file first. Run it before creating the implementation, and predict the import failure. This first red run proves that the implementation is missing, not that every assertion is effective. Later mutation checks provide more specific evidence. The test expectations come from the requirements and small independently calculated examples, not from calling the implementation to generate expected results.

```python
# file: test_contracts.py
import inspect
import unittest

import task_contracts as api
from builtin_tasks import count, largest, total
from task_contracts import (
    InvalidInput,
    InvalidRegistration,
    InvalidResult,
    Runner,
    TaskError,
    TaskExecutionError,
    UnknownTask,
)


class RegistrationTests(unittest.TestCase):
    def test_t01_public_names_sorted(self):
        runner = Runner((("sum", total), ("count", count), ("max", largest)))
        self.assertEqual(runner.names(), ("count", "max", "sum"))
        self.assertIs(type(runner.names()), tuple)

    def test_t02_duplicate_rejected(self):
        with self.assertRaises(InvalidRegistration):
            Runner((("count", count), ("count", total)))

    def test_t03_invalid_names(self):
        for name in ("", "COUNT", "1count", "é", "a-b", "a\n", "x" * 17, 2):
            with self.subTest(name=name):
                with self.assertRaises(InvalidRegistration):
                    Runner(((name, count),))

    def test_t04_valid_name_boundaries(self):
        runner = Runner((("a", count), ("a12345678901234_", count)))
        self.assertEqual(runner.names(), ("a", "a12345678901234_"))

    def test_t05_noncallable(self):
        with self.assertRaises(InvalidRegistration):
            Runner((("count", 42),))

    def test_t06_bad_entry_shapes(self):
        for entries in ([('count', count)], (['count', count],),
                        (("count",),), (("count", count, 0),)):
            with self.subTest(entries=entries):
                with self.assertRaises(InvalidRegistration):
                    Runner(entries)

    def test_t07_registration_count_boundaries(self):
        for entries in ((), tuple((f"a{i}", count) for i in range(9))):
            with self.subTest(size=len(entries)):
                with self.assertRaises(InvalidRegistration):
                    Runner(entries)
        runner = Runner(tuple((f"a{i}", count) for i in range(8)))
        self.assertEqual(runner.names(), tuple(f"a{i}" for i in range(8)))

    def test_t08_instance_independence(self):
        first = Runner((("count", count),))
        second = Runner((("sum", total),))
        self.assertEqual(first.names(), ("count",))
        self.assertEqual(second.names(), ("sum",))
        with self.assertRaises(UnknownTask):
            first.run("sum", (1,))


class ExecutionTests(unittest.TestCase):
    def setUp(self):
        self.runner = Runner((("count", count), ("sum", total), ("max", largest)))

    def test_t09_count_meaning(self):
        self.assertEqual(self.runner.run("count", (0, 1000, 2)), 3)

    def test_t10_total_meaning(self):
        self.assertEqual(self.runner.run("sum", (0, 1000, 2)), 1002)

    def test_t11_max_meaning(self):
        self.assertEqual(self.runner.run("max", (0, 1000, 2)), 1000)

    def test_t12_lower_bounds(self):
        self.assertEqual(self.runner.run("count", (0,)), 1)
        self.assertEqual(self.runner.run("sum", (0,)), 0)
        self.assertEqual(self.runner.run("max", (0,)), 0)

    def test_t13_upper_bounds(self):
        values = (1000,) * 64
        self.assertEqual(self.runner.run("count", values), 64)
        self.assertEqual(self.runner.run("sum", values), 64000)
        self.assertEqual(self.runner.run("max", values), 1000)

    def test_t14_invalid_payloads(self):
        class IntChild(int):
            pass

        class TupleChild(tuple):
            pass

        for values in ((), (1,) * 65, [1], (True,), (1.0,), (-1,), (1001,),
                       (IntChild(1),), TupleChild((1,)), ("1",), None):
            with self.subTest(values=values):
                with self.assertRaises(InvalidInput):
                    self.runner.run("count", values)

    def test_t15_invalid_name_precedes_payload(self):
        for name in ("COUNT", "", 3, "a-b"):
            with self.subTest(name=name):
                with self.assertRaises(InvalidInput):
                    self.runner.run(name, ())

    def test_t16_unknown_precedes_payload(self):
        with self.assertRaises(UnknownTask):
            self.runner.run("absent", ())

    def test_t17_call_once_and_preserve_input(self):
        calls = []

        def record(values):
            calls.append(values)
            return 7

        runner = Runner((("record", record),))
        values = (2, 4)
        self.assertEqual(runner.run("record", values), 7)
        self.assertEqual(calls, [(2, 4)])
        self.assertEqual(values, (2, 4))

    def test_t18_no_invocation_for_invalid_request(self):
        calls = []

        def record(values):
            calls.append(values)
            return 0

        runner = Runner((("record", record),))
        for name, values, error in (("record", (), InvalidInput),
                                    ("missing", (1,), UnknownTask),
                                    ("BAD", (1,), InvalidInput)):
            with self.subTest(name=name):
                with self.assertRaises(error):
                    runner.run(name, values)
        self.assertEqual(calls, [])

    def test_t19_invalid_results(self):
        class IntChild(int):
            pass

        for result in (True, -1, 64001, 1.0, "1", None, IntChild(1)):
            with self.subTest(result=result):
                def broken(values):
                    return result

                runner = Runner((("broken", broken),))
                with self.assertRaises(InvalidResult):
                    runner.run("broken", (1,))

    def test_t20_execution_error_cause_and_no_retry(self):
        calls = []
        original = ValueError("synthetic-sensitive-detail")

        def broken(values):
            calls.append(values)
            raise original

        runner = Runner((("broken", broken),))
        with self.assertRaises(TaskExecutionError) as caught:
            runner.run("broken", (1,))
        self.assertIs(caught.exception.__cause__, original)
        self.assertNotIn("synthetic-sensitive-detail", str(caught.exception))
        self.assertEqual(calls, [(1,)])

    def test_t21_control_flow_exceptions_not_wrapped(self):
        for error in (KeyboardInterrupt, SystemExit):
            with self.subTest(error=error):
                def stop(values):
                    raise error("synthetic")

                runner = Runner((("stop", stop),))
                with self.assertRaises(error):
                    runner.run("stop", (1,))

    def test_t22_wrong_signature_fails_at_invocation(self):
        def wrong():
            return 1

        runner = Runner((("wrong", wrong),))
        with self.assertRaises(TaskExecutionError) as caught:
            runner.run("wrong", (1,))
        self.assertIsInstance(caught.exception.__cause__, TypeError)

    def test_t23_inventory_after_failure(self):
        with self.assertRaises(InvalidInput):
            self.runner.run("count", ())
        self.assertEqual(self.runner.names(), ("count", "max", "sum"))
        self.assertEqual(self.runner.run("count", (1,)), 1)

    def test_t24_extend_without_changing_dispatch(self):
        extended = Runner((("count", count), ("sum", total),
                           ("max", largest), ("minimum", min)))
        self.assertEqual(extended.names(), ("count", "max", "minimum", "sum"))
        self.assertEqual(extended.run("minimum", (8, 0, 5)), 0)
        for name, expected in (("count", 3), ("sum", 13), ("max", 8)):
            with self.subTest(name=name):
                self.assertEqual(extended.run(name, (8, 0, 5)), expected)
                self.assertEqual(self.runner.run(name, (8, 0, 5)), expected)
        self.assertEqual(self.runner.names(), ("count", "max", "sum"))

    def test_t25_keyword_compatibility(self):
        runner = Runner(entries=(("count", count),))
        self.assertEqual(runner.run(name="count", values=(1, 2)), 2)
        self.assertEqual(tuple(inspect.signature(Runner.run).parameters),
                         ("self", "name", "values"))

    def test_t26_invalid_input_message_omits_payload(self):
        with self.assertRaises(InvalidInput) as caught:
            self.runner.run("sum", ("synthetic-sensitive-detail",))
        self.assertNotIn("synthetic-sensitive-detail", str(caught.exception))

    def test_t27_shared_result_envelope_not_semantic_oracle(self):
        runner = Runner((("placeholder", lambda values: 0),))
        self.assertEqual(runner.run("placeholder", (1,)), 0)
        # The generic host accepts 0. Only a task-specific contract could
        # reject that value for a task that promises count semantics.


class PublicSurfaceTests(unittest.TestCase):
    def test_t28_root_exports(self):
        expected = {"Runner", "TaskError", "InvalidRegistration", "UnknownTask",
                    "InvalidInput", "TaskExecutionError", "InvalidResult"}
        self.assertEqual(set(api.__all__), expected)
        for name in expected:
            self.assertTrue(hasattr(api, name))

    def test_t29_error_families(self):
        for error in (InvalidRegistration, UnknownTask, InvalidInput,
                      TaskExecutionError, InvalidResult):
            with self.subTest(error=error):
                self.assertTrue(issubclass(error, TaskError))


if __name__ == "__main__":
    unittest.main()
```

Use `python -m unittest discover -v` from the scratch root. With only the test file and no package, expect a failing import. Once all listings below are saved, repeat the command; successful output should end with `Ran 29 tests` and `OK` (elapsed time varies). Test methods with subtests count as one method, not one method per input. Do not edit expected values merely to get green output.

The test fixture for T17 and T18 records calls in a list; it is intentionally stateful to observe invocation, not an example of a production pure task. T22 intentionally breaks the signature; T27 demonstrates a limit of the generic output validator. A runtime contract test can provide evidence of behavior but cannot prove that all plugin authors satisfy their semantic obligations. Test-only intentional invalid type arguments may trigger type-checker diagnostics; production code should be checked separately, and expected negative cases should be documented, not hidden indiscriminately.

## 9. Guided implementation — a narrow contract and explicit composition

### 9.1 `task_contracts/runner.py`

The design deliberately keeps a single core module. Public exceptions can be caught through a common base. Use fixed messages without embedding inputs or underlying exception strings; the chained cause may still contain sensitive information, so avoid exposing a full traceback to an untrusted consumer. Do not treat the synthetic example as a complete logging policy.

```python
# file: task_contracts/runner.py
from collections.abc import Callable, Mapping
from types import MappingProxyType

Task = Callable[[tuple[int, ...]], int]


class TaskError(Exception):
    """Base class for documented runner failures."""


class InvalidRegistration(TaskError):
    """The proposed registration inventory is invalid."""


class UnknownTask(TaskError):
    """A syntactically valid task name is not registered."""


class InvalidInput(TaskError):
    """The task name or input values violate the request contract."""


class TaskExecutionError(TaskError):
    """The selected callable raised an ordinary exception."""


class InvalidResult(TaskError):
    """A returned value violates the shared result envelope."""


def _valid_name(name: object) -> bool:
    return (
        type(name) is str
        and 1 <= len(name) <= 16
        and "a" <= name[0] <= "z"
        and all("a" <= char <= "z" or "0" <= char <= "9" or char == "_"
                for char in name)
    )


def _validate_values(values: object) -> None:
    if type(values) is not tuple or not 1 <= len(values) <= 64:
        raise InvalidInput("values must be a tuple of 1 to 64 integers")
    if any(type(value) is not int or not 0 <= value <= 1000 for value in values):
        raise InvalidInput("each value must be an integer from 0 to 1000")


class Runner:
    """Dispatch trusted local callables through a fixed registration inventory.

    Constructor entries are validated in order. The host performs no external
    I/O. Callables are trusted, deterministic operations; the host does not
    isolate or certify them. Use a new runner to change the inventory.
    """

    def __init__(self, entries: tuple[tuple[str, Task], ...]) -> None:
        if type(entries) is not tuple or not 1 <= len(entries) <= 8:
            raise InvalidRegistration("register 1 to 8 entries as a tuple")
        tasks: dict[str, Task] = {}
        for entry in entries:
            if type(entry) is not tuple or len(entry) != 2:
                raise InvalidRegistration("each entry must be a name/callable pair")
            name, task = entry
            if not _valid_name(name):
                raise InvalidRegistration("invalid registration name")
            if not callable(task):
                raise InvalidRegistration("task must be callable")
            if name in tasks:
                raise InvalidRegistration("duplicate task name")
            tasks[name] = task
        self._tasks: Mapping[str, Task] = MappingProxyType(tasks)

    def names(self) -> tuple[str, ...]:
        """Return the configured names in ascending lexicographic order."""
        return tuple(sorted(self._tasks))

    def run(self, name: str, values: tuple[int, ...]) -> int:
        """Validate name, resolve task, validate payload, invoke once, check result.

        Raise InvalidInput, UnknownTask, TaskExecutionError or InvalidResult
        according to that order. No retry or fallback is performed.
        """
        if not _valid_name(name):
            raise InvalidInput("invalid task name")
        if name not in self._tasks:
            raise UnknownTask("task is not registered")
        task = self._tasks[name]
        _validate_values(values)
        try:
            result = task(values)
        except Exception as exc:
            raise TaskExecutionError("task execution failed") from exc
        if type(result) is not int or not 0 <= result <= 64000:
            raise InvalidResult("task result must be an integer from 0 to 64000")
        return result
```

Walk through the implementation before testing. `_valid_name` checks exact type and length before indexing; boolean short-circuiting prevents indexing an empty string or a non-string. Character comparisons make the ASCII name policy explicit. `_validate_values` validates the tuple before iterating. `MappingProxyType` wraps the private dictionary created in the constructor. No outside code receives that dictionary through a supported interface; this prevents ordinary mutation through the mapping reference, but does not make the object a security boundary. `run` uses the caller-supplied name only as a dictionary key, validates the data before invocation and preserves exception causality at the task boundary. The return check occurs outside the `try`, so an invalid result is not misclassified as an invocation exception.

Note that `Exception` catches application and programming errors alike during invocation. Wrapping them exposes a stable task boundary to consumers but does not repair the defect. The original exception is retained for authorized debugging. A design that needs exceptions propagated unchanged could choose another public contract; changing this one later may break callers. A `KeyboardInterrupt` is not a normal business error and must remain visible to the caller. Registration calls `callable` only; it does not run the tasks or introspect signatures.

### 9.2 `task_contracts/__init__.py`

```python
# file: task_contracts/__init__.py
from .runner import (
    InvalidInput,
    InvalidRegistration,
    InvalidResult,
    Runner,
    TaskError,
    TaskExecutionError,
    UnknownTask,
)

__all__ = [
    "Runner", "TaskError", "InvalidRegistration", "UnknownTask",
    "InvalidInput", "TaskExecutionError", "InvalidResult",
]
```

Consumers use the root rather than importing helpers from `runner.py`. The private implementation can evolve without changing that supported path. The package is importable from the scratch root; successful source imports are not proof of a built or installed distribution. Module 22 will cover packaging.

### 9.3 `builtin_tasks.py`

```python
# file: builtin_tasks.py
def count(values: tuple[int, ...]) -> int:
    """Return the number of accepted values."""
    return len(values)


def total(values: tuple[int, ...]) -> int:
    """Return the integer total of accepted values."""
    return sum(values)


def largest(values: tuple[int, ...]) -> int:
    """Return the maximum of the nonempty accepted values."""
    return max(values)
```

These are trusted providers under the runner's preconditions. They are not standalone defensive public APIs. Directly calling `largest(())` raises `ValueError` from `max`; that is not the runner contract. Separating the functions keeps their policy readable and testable. There is no need for three subclasses or a factory hierarchy.

### 9.4 `consumer.py`

```python
# file: consumer.py
from builtin_tasks import count, largest, total
from task_contracts import Runner, TaskError


def main() -> None:
    entries = (("sum", total), ("count", count), ("max", largest))
    runner = Runner(entries)
    values = (0, 4, 9)
    print(runner.names())
    for name in ("count", "sum", "max"):
        print(name, runner.run(name, values))
    try:
        runner.run("missing", ())
    except TaskError as exc:
        print(type(exc).__name__)
    extended = Runner(entries + (("minimum", min),))
    print("minimum", extended.run("minimum", values))
    print("original", runner.names())
    print("direct", total(values))


if __name__ == "__main__":
    main()
```

Execute from the scratch root:

```sh
python --version
python consumer.py
python -m unittest discover -v
python -O -m unittest discover -v
python -c "import task_contracts; import consumer"
```

Expected consumer output:

```text
('count', 'max', 'sum')
count 3
sum 13
max 9
UnknownTask
minimum 0
original ('count', 'max', 'sum')
direct 13
```

The final import command should produce no application output. It does not prove absence of every side effect; import source review and other checks are needed. The optimized-mode run verifies the runtime validation still executes when asserts are disabled. `unittest` assertion methods are not Python `assert` statements. The direct call produces `13` for valid data without registry overhead. It lacks the uniform lookup and input/error contract; for a single fixed calculation that may be a perfectly reasonable trade-off.

## 10. Traceability, verification and evidence

### 10.1 Traceability matrix

Traceability is the ability to connect a requirement to the decision, implementation and evidence that address it. The links must be meaningful: an ADR linked to a test that exercises an unrelated operation is not evidence. Bidirectional traceability helps answer both “where is this requirement implemented?” and “why does this piece of code exist?”. Use stable IDs rather than line numbers alone, because lines change. A small matrix is enough for this exercise; larger programs may generate links from their issue and test systems.

| Requirement | Decision / contract | Implementation | Verification IDs and independent observation |
|---|---|---|---|
| R01 | ADR-001, fixed explicit registration | `Runner.__init__`, `_valid_name` | T02–T07: invalid entries rejected, limits accepted |
| R02 | Sorted public inventory | `Runner.names` | T01, T07: exact sorted tuple |
| R03 | Exact selection, precedence | `_valid_name`, `Runner.run` | T15, T16, T18: correct error and zero calls |
| R04 | Bounded immutable request | `_validate_values` | T12–T14, T18: endpoints and invalid domain |
| R05 | Task-specific postconditions | `count`, `total`, `largest` | T09–T13: independent arithmetic values |
| R06 | One invocation, shared envelope | `Runner.run` | T17–T19, T27: count calls, reject invalid result, show envelope gap |
| R07 | Stable error boundary | `Runner.run`, exception classes | T20–T22, T29: cause, no retry, control flow preserved |
| R08 | Instance ownership and invariant | `__init__`, `names`, `run` | T08, T17, T23, T24; review supported surface |
| R09 | ADR-001 explicit extension | composition in `consumer.py` | T24: fourth task, old results; source diff |
| R10 | Narrow stable surface | root exports, public methods | T25, T28, T29 and all existing behavior tests; no arbitrary consumer guarantee |
| R11 | No dynamic imports or core-driven I/O | `runner.py`, root imports, trusted composition | import command and code review; T16/T18 indirectly check safe selection |
| R12 | Bounded host work, no raw payload in fixed messages | validators, exception translation | T03, T07, T13–T14, T19–T20, T26; no measured plugin deadline |

Use this as a verification plan until you run the code. Record actual outcomes in a small table in your own evidence notes: requirement, test ID, command, interpreter/platform, expected and actual observation, exit status, source revision or digest, remaining gap. Do not copy the example expected output into the actual-output field. If a requirement is not tested, state why and what review or other evidence supports it.

### 10.2 Verification versus validation

Verification asks whether implementation conforms to the specification. Validation asks whether that specification solves the actual stakeholder need. Both matter. T13 may prove the runner accepts 64 scores. It does not prove that a real evaluation team needs at most 64 scores. A user study or workload analysis might show that the limit is insufficient; that is a requirements problem even if the tests are perfect. A decision review should include stakeholders, not just the author of the code.

A green suite is bounded evidence. T24 verifies extension for the example; it does not certify arbitrary providers. A read-only import graph is design evidence, not evidence of no runtime side effect from every callback. A documented constraint must be separated from its enforcement mechanism. A proposed performance requirement remains unverified without an appropriate measurement.

### 10.3 Deliberate defect experiments

Work only in the disposable scratch workspace. Save exact original `runner.py` and `builtin_tasks.py` in your editor or a separate temporary copy outside the import path. Keep the test file unchanged throughout. Record original digests if possible using the following standard-library command:

```sh
python -c "import hashlib,pathlib; print(hashlib.sha256(pathlib.Path('task_contracts/runner.py').read_bytes()).hexdigest()); print(hashlib.sha256(pathlib.Path('builtin_tasks.py').read_bytes()).hexdigest()); print(hashlib.sha256(pathlib.Path('test_contracts.py').read_bytes()).hexdigest())"
```

Apply one mutation at a time. Run the suite, observe the failing test, restore the exact source, then rerun. If you suspect a stale bytecode cache after an edit, use a fresh scratch directory and re-copy the source files; do not remove unknown directories. The mutation is intentionally wrong; do not leave it in the working solution.

| Mutation | Requirement violated | Expected detecting tests |
|---|---|---|
| Change `return len(values)` in `count` to `return 0` | R05 semantic contract, not R06 envelope | T09, T12, T13, T24 and other count checks |
| Remove the `if name in tasks` block that rejects duplicates | R01 uniqueness | T02 (constructor succeeds incorrectly) |
| Replace `raise TaskExecutionError(...) from exc` with `raise TaskExecutionError(...) from None` | R07 explicit cause | T20 and T22 |

Do not hard-code exact failure counts in your evidence before running; subtests may contribute multiple records. The first mutation illustrates why a shape-only test is weak. The second exposes a lost invariant. The third exposes a diagnostic contract violation even though the exception type remains correct. A suite that does not detect an intentionally changed requirement should be investigated and strengthened against an independent oracle, not adjusted to bless the defective result.

### 10.4 Architecture verification

Review every import in the scratch files. Draw arrows as in §6.3. Confirm `runner.py` imports only `collections.abc` and `types`, and no concrete tasks, consumers or external systems. `__init__.py` re-exports from `runner.py`. `builtin_tasks.py` imports nothing. The composition file chooses tasks and imports the public package. Test modules may import both public surface and task providers. The source graph should be acyclic.

For extension verification, create a fourth task by supplying `min` from composition. Compare the old runner's outputs for the same valid inputs before and after. Retain a copy or digest of the dispatcher: no edit should be necessary. The code and test listing demonstrate this alternative, but your observed result must be recorded independently. A future code review can examine both the requirement and its evidence, rather than accepting a claim that a plugin architecture is extensible just because the file is named `plugins.py`.

### 10.5 Decision acceptance checkpoint

After observing the results, add a verification entry to ADR-001 or its linked evidence record, identifying actual test runs, source state, review status and open risks. If your exercise's requirements are met, you may change the *exercise record* from proposed to accepted, with the actual decision authority and date. That does not imply a production rollout, approval of a shared curriculum template, complete platform coverage or stakeholder signoff outside the exercise. Keep an explicit “not measured / out of scope” note for those gaps.

## 11. Reconsideration, maintenance and engineering trade-offs

### 11.1 Decision history and evolution

An ADR has a lifecycle. A proposal can be rejected, accepted, or withdrawn. An accepted record may later be superseded. Teams can choose additional statuses, but should define their meaning. Do not silently replace the historical rationale with a new one: a maintainer reviewing a regression needs to know what was believed at the time.

Imagine the fictional owner later removes R09. The tool now permanently supports exactly one operation, called directly by the only consumer. There is no external consumer of the old named interface. The registration mechanism adds complexity without solving a current problem. This is a hypothetical changed requirement, not an observation from the guided implementation.

**ADR-002 — replace registry with direct aggregation for the narrowed application** (hypothetical, proposed): the new driver is minimum complexity for a single fixed task. A direct call is preferred to retaining the registry; preserve required input validation at the application boundary. The consequence is removal of named dispatch and extension; existing users of the old interface could break. Preconditions for acceptance: confirm no old consumers or agree a migration/deprecation policy, test equivalent valid outputs and promised failures for the new boundary, verify no loss of needed extension behavior, obtain decision authority approval. Until then ADR-001 remains the accepted decision if it was previously accepted. If ADR-002 is accepted, link ADR-001 as superseded by ADR-002 and retain the historical text. Do not implement or remove the old public API just because a proposal exists.

A different reconsideration trigger might be untrusted plugin providers. In that case a direct call is not necessarily the answer. The trust assumption fails; a separate security and process-isolation design with controlled permissions, resource limits and provenance would be needed. No in-process wrapper, `MappingProxyType`, import restriction or type hint can turn arbitrary Python into a secure sandbox. The correct response is to decline the new scope until it is designed and verified, not to overstate the old architecture.

### 11.2 Change-impact analysis

| Proposed change | Contract impact | Decision impact and next step |
|---|---|---|
| Replace dictionary lookup with a private tuple scan | Can preserve observable behavior | Review ADR-001 rationale and complexity; no consumer migration if behavior stays stable |
| Add `minimum` to a new explicitly configured instance | Existing instance unchanged; new inventory differs | Fits ADR-001; add extension semantic tests |
| Allow a list instead of exact tuple | Expands accepted input; changes prior rejection behavior and ownership assumptions | Clarify copy/mutation policy, document and test compatibility |
| Rename `values` to `scores` | Breaks supported keyword calls | Migration and deprecation review before changing |
| Silently ignore duplicate entries | Breaks R01 and caller recovery | Reject unless a new contract and rationale are explicitly agreed |
| Change sum to arithmetic mean | Semantic breaking change | New name or versioned migration; not a refactor |
| Add dynamic imports based on task name | Changes trust boundary and discovery assumptions | Requires new decision and security review; outside scope |

Maintain links between requirements, ADRs, public documentation and tests whenever a change is approved. Record the relevant commit or immutable artifact identifier in evidence rather than a mutable “latest” link alone. The contract should describe current supported behavior; ADR history should explain how it arrived there. Avoid promising a fixed compatibility period without an applicable project policy. File 11 provides the version and deprecation framework.

### 11.3 Complexity and operational costs

Let `m` be registered tasks, `l` name length and `n` input length. Constructor validation examines `m` entries and at most `l` characters per name; hash-table insertion is expected constant in `m` per bounded key under ordinary conditions, not an unconditional worst-case guarantee. Storage is O(m) references and keys (or O(m l) for key text if lengths vary). Lookup is ordinarily expected O(1) in `m`, plus name validation and hashing O(l). A worst-case collision pattern can degrade lookup; this design bounds `m` to eight and names to 16. `names()` sorts keys, with O(m log m) comparisons as an upper-bound analysis of sorting, each string comparison at most O(l). Payload validation is O(n), plus the task's own time; built-in count uses tuple length, sum and max scan values, and all use bounded-size integers here. Count is O(1) after validation, but the entire run is O(n). The extra host working space on `run` is O(1) apart from exceptions and callable behavior; the caller already owns the input tuple. Sorting creates O(m) additional references, as does constructing an output tuple of names.

This is a structural complexity analysis, not a measured benchmark. Callback costs and captured resources are outside the host bound. No external API costs, network or GPU resources are required for the exercise. For production, validation might be expensive relative to a trivial calculation; batching, streaming or a different input representation could help but would change contracts and ownership. Measure before changing. Simpler direct calls have less configuration and validation overhead when a common dispatch boundary is not necessary.

### 11.4 Troubleshooting and review workflow

| Symptom | Investigate | Appropriate correction |
|---|---|---|
| `ModuleNotFoundError` | Working directory, actual filenames, interpreter | Run from scratch root; avoid modifying global `sys.path` |
| Unknown task instead of invalid payload | Contract precedence R03/R04 | Verify expectation against agreed order; do not change randomly |
| Wrong signature accepted during registration | `callable` checks callability, not contract | Test invocation; consider separately approved provider validation |
| `True` accepted as result | `isinstance(True, int)` is true | Use exact type if that is the agreed policy |
| Generic result passes but metric wrong | Shape check is not semantic validation | Add independent metric oracle for named operation |
| Error cause missing | `raise ... from None` or replaced boundary | Restore causal contract; control disclosure at presentation layer |
| ADR accepted but no evidence | Confusion between decision and verification statuses | Add traceable evidence or mark verification pending |
| Mutation unexpectedly green | Wrong test, wrong import path, stale cache | Check actual loaded source and unchanged test digest; rerun in fresh scratch |

A review should ask whether the requirement is necessary, whether the code meets it, whether the test is independent, whether the design is simpler than the alternatives, and whether the claimed consequences are supported. If a non-functional claim cannot be tested in the current environment, record that limitation. Do not use a test pass to erase a missing authorization or a trust-boundary problem.

## 12. Independent exercises — implement and defend without a supplied solution

These exercises are separate from the worked runner. Attempt them first without asking an AI system to generate the solution. Use Python 3.13, standard library, a fresh local scratch directory for each exercise, synthetic inputs only, and `unittest`. Use the approved exercise and ADR templates if available. For each exercise create `solution.py`, `test_solution.py`, and a temporary notes file or notebook of your own for requirements, contract, decision and evidence; keep these outside the permanent curriculum tree. Run `python -m unittest discover -v` and `python -O -m unittest discover -v`. If you have approved Ruff and a type checker installed, use their project-configured checks on production files and document intentional negative test inputs separately. Do not install new tools from unverified sources, and do not claim lint/type checks if not run. No package build, remote service, secrets, live data or external action is necessary. Keep the test oracle unchanged when performing a mutation, restore source exactly and retain evidence. Use normal, boundary, invalid and failure cases; include explicit expected outputs and types. Clean up only your own scratch artifacts after preserving evidence.

### Exercise 1 — specify a bounded unit-conversion API (beginner to intermediate)

**Purpose and associated theory:** practice inputs, outputs, pre/postconditions, invariants and errors from §2–4. **Prerequisites:** arithmetic, functions, exceptions and types. A sensor reporting caller needs to convert nonnegative integer centimetres into millimetres. Design `to_mm(cm: int) -> int`, exact integer input range 0–100000, result exactly ten times the input, no I/O or input mutation. Wrong type or range raises `InvalidMeasurement` (derive from `Exception`). Messages are diagnostic only; type is stable. No class, factory or registry is required.

Representative cases: `to_mm(3)` -> `30`, `to_mm(0)` -> `0`, `to_mm(100000)` -> `1000000`; `True`, `-1`, `100001`, `2.5` and `'3'` must fail. First write requirements with IDs and tests with independent expected results. Then implement, run both modes, and deliberately remove one bound check. Trace the condition ordering. Compare direct function versus a converter class and explain why no ADR may be necessary for a trivial helper, but a short decision note could be justified if a unit choice crosses an external interface.

**Hints:** (1) exact type versus `isinstance`; (2) determine the legal domain before multiplying; (3) avoid a generic fallback. **Acceptance:** all supplied cases plus two independently selected cases, no effectful dependency, mutation detected, exact restoration, readable docstring and concise contract-to-test links. **Deliverables:** source, tests, contract, reason for scope, command evidence and a two-minute explanation of the input and result constraints. **Common mistake:** converting strings silently because `int()` accepts them, despite a strict contract.

### Exercise 2 — choose a dispatch architecture (intermediate)

**Purpose:** compare alternatives and author an ADR before implementation (§5–6). **Prerequisites:** callables, dictionaries and contract tests. An internal document tool supports two fixed pure operations: `length` (number of characters) and `first` (first character, or empty string). A consumer chooses a name and supplies an exact string of up to 40 characters. Result must be exact `int` for `length` and exact `str` for `first`. Unknown name raises `UnknownOperation`; malformed data raises `InvalidText`. Choose and document precedence. No requirement for extension initially. No dynamic loading or I/O. Decide whether an explicit conditional is adequate.

Inputs: `length('ab')` -> `2`, `first('ab')` -> `'a'`, `first('')` -> `''`; test 40 versus 41 characters, invalid types, unknown names and both invalid together. Independently write an ADR comparing conditional, dictionary and direct calls. Then the fictional owner requests a third operation `last`, with similar result semantics and no central dispatch edits for future additions. Record the changed requirement, compare alternatives again and propose a superseding record rather than silently rewriting the original. Implement one appropriate design for each scenario in separate scratch snapshots; preserve prior supported behavior and note the new inventory if exposed.

**Hints:** distinguish selection from computation; use operation-specific result contracts; a new driver can change the best decision. **Acceptance:** old tests unchanged, third operation tested, decision history preserved, actual evidence linked, no invented scalability claims. **Deliverables:** two short ADRs or proposed/accepted records, two snapshots, tests, diff and trade-off note. **Failure case:** returning an integer length for `first` must be detected even if both result types are permitted somewhere in the system.

### Exercise 3 — repair a broken error contract (intermediate to advanced)

**Purpose:** test and correct boundary behavior while preserving semantics (§3, §7, §10). **Prerequisites:** earlier error hierarchy lesson. Design `parse_count(text: str) -> int` for exact strings of one to three ASCII decimal digits, allowing leading zeros. Valid result 0–999; malformed inputs raise `CountFormatError` deriving from `Exception`. Write `load_count(read: Callable[[], str]) -> int` to obtain text from an injected trusted reader exactly once. Translate reader `OSError` into `CountReadError` with explicit cause; do not translate parse failures into read failures, do not retry or catch `KeyboardInterrupt`. Use no actual disk or network, simulate readers with functions. Preserve original reader failures other than `OSError` as specified.

Fixtures: reader returning `'007'` -> `7`, `'000'` -> `0`, `'999'` -> `999`, `''`, `'１２'`, `'12\n'`, `'1234'` -> `CountFormatError`; reader raising `OSError` -> `CountReadError` with original cause. A reader raising `RuntimeError` should propagate it unchanged. Compare combining read+parse in one broad `try` versus narrowly scoped translation. Write a decision note about the error boundary before code. Mutate the cause or widen the exception handler, then demonstrate detection. Use recording callables to prove invocation count.

**Hints:** ASCII policy is not identical to `str.isdigit`; place the parser outside the read `try` block; choose explicit error classes based on recovery. **Acceptance:** all cases, no raw external exception text in public wrapper message, separate failure classes, unchanged tests, restored source. **Deliverables:** traceability matrix, tests, evidence, explanation of chained diagnostic privacy. **Trade-off:** a small extra error class may be justified when callers recover differently, but avoid a hierarchy for every possible failure.

### Exercise 4 — review a proposed architecture against changing requirements (advanced)

**Purpose:** independent reasoning, compatibility and verification (§10–11). **Prerequisites:** all prior exercises and 16.11. A local data summarizer currently accepts `summarize(values: tuple[int, ...], *, mode: str = 'count') -> int`; exact tuple of 1–32 integers in `[0, 100]`; valid modes `count` and `total`. Wrong mode (including wrong type) raises `InvalidMode`, invalid values raise `InvalidValues`; mode checked first. A teammate proposes switching the default to `total` and moving to automatic discovery to make it “enterprise-ready”. There is no new extension requirement. Design baseline tests with explicit defaults (`(2, 4)` -> `2`, `mode='total'` -> `6`), boundary 32 and 33 values, invalid types and combined errors. Implement a minimal baseline and investigate the proposed change in a disposable copy. Do not accept the claim without evidence.

Write a review decision: compare no change, adding an explicit new API and changing defaults. Separate compatibility and architecture consequences. Record which changes require stakeholder agreement, migration or a new ADR. Propose an experiment with actual before/after output and tests; ensure baseline tests remain unchanged. **Hints:** an optional parameter default is a public behavior; discovery has trust and ownership cost; neither an ADR nor a new version proves correct behavior. **Acceptance:** demonstrate a test detecting changed default, restore baseline, document an alternative and its consequences, reject or accept only with explicit rationale, no actual package release. **Deliverables:** baseline and scratch proposed snapshot, tests, review findings, a proposal with status and reconsideration trigger, evidence. **Independent defense:** explain the difference between a useful change and a behavior-preserving refactor without consulting generated answers.

## 13. Integrated mini-project — contract-driven evaluation task dispatcher

**Difficulty:** advanced consolidation within Module 16. **Purpose:** build a new small runner independently, rather than copying the guided runner or pre-implementing the designated module project. This exercise uses synthetic binary evaluation outcomes (0 or 1), not actual model quality data or a comprehensive ML evaluation platform. It consolidates public contract, compatibility, registry design, error translation and ADR traceability. No full solution is supplied.

### 13.1 Scenario and requirements

A local evaluation consumer wants to select an aggregation by a stable public name. Initial tasks `passed`, `failed`, and `rate_bp` operate on a nonempty tuple of 1–100 exact integers, each either 0 or 1. `rate_bp` is integer basis points of the fraction passed, using floor division `(passed_count * 10000) // n`. This is an explicitly chosen rounding policy, not a universal metric definition. Examples: `(1, 0, 1)` -> passed 2, failed 1, rate 6666; `(1,)` -> rate 10000; `(0,)` -> rate 0. Empty data is invalid, not zero accuracy. Bound the registration count to six and names to lower-case ASCII identifiers of length 1–16. Allow extension only by trusted explicit composition. Use one consistent exception family; document validation order, duplicate and unknown cases, wrong output and provider failures, preserving causes where translated. Generic results must be exact integers in `[0, 10000]`; task-specific results require independent oracles. No core I/O, secrets, dynamic imports, model loading, networking or third-party dependencies.

Define your own requirement IDs `P01...` and produce a supported import surface and signature. Decide whether to expose inventory and, if so, guarantee its order. Explain registry ownership, no supported mutation, callable obligations, absence of sandboxing and resource limits. Preserve previous behavior for the same configured instance. Compare conditional versus registry, and document the smallest solution that meets the extension requirement. Acknowledge that output range alone cannot prove metric semantics.

### 13.2 Architecture and deliverables

Create a disposable local workspace outside the curriculum tree, with a small import package of your own name, a composition script, tests, and temporary requirements/ADR/evidence notes. Use Python 3.13 and `unittest`. Diagram source arrows from the composition and tests to public interfaces; runtime callbacks are injected. Decide whether task functions belong in a separate module; avoid excessive layers. No package build, installation or external publishing is required. In notes, draft an API contract including functional and non-functional constraints, an ADR with alternatives, consequences and reconsideration criteria, and a traceability matrix mapping each requirement to implementation and test.

First write at least ten independent public contract tests, including normal values, all zeros, all ones, one-third and two-thirds fractions, 100/101 elements, empty, bool, list, invalid name, duplicate registration, unknown name, output invalid type and provider exception. Test the exact arithmetic oracle rather than reusing the implementation. Add a recording callable to verify one invocation and none for invalid requests. Use a synthetic exception to verify the cause and no retry. Execute in both ordinary and optimized Python. Run an import-safety check with the package name you chose; document source graph and inspect for unintended imports. Add a fourth task by explicit composition: `last_passed` returns the final binary outcome. Prove no dispatcher change and old tests still pass for original configuration. Do not weaken exact inventory tests for the old instance to make the new one pass.

### 13.3 Acceptance, evidence and changed decision

| Gate | Required evidence |
|---|---|
| Requirements and contract | Stable IDs, precise domain, errors, output units, ownership and precedence; reviewed before code |
| Decision | At least three meaningful alternatives, clear drivers, assumptions, risks and reconsideration trigger |
| Correctness | Literal expected values, boundary and invalid cases, task-specific and host checks |
| Extension and compatibility | Fourth task added at composition; original tests and source digest preserved |
| Failure handling | Explicit cause, no retry, no silent fallback, invalid result detected |
| Verification | Actual commands, interpreter, outputs/exit status, failing mutation then restored tests; no fabricated results |
| Resource/safety | Synthetic local data, bounded inputs, no dynamic code loading or untrusted providers; documented unmeasured performance |
| Reconsideration | Hypothetical requirement change, e.g. fixed single task or untrusted provider; a proposed successor ADR and migration impact, not fake acceptance |
| Independent mastery | Explain design and correct one planted error without assistance |

Perform at least two independent mutations: change the integer rounding policy and bypass an invalid input boundary. Record failures with test identities, restore exact code, rerun. Do not run arbitrary code suggested by a tool or change files outside your workspace. Use approved lint/type checks if available and record versions and results; distinguish not run from pass. Clean up temporary files only after preserving non-sensitive evidence. When you have implemented and tested your own solution, request review with the contract, ADR, code and evidence; the reviewer should be able to trace each acceptance claim. This mini-project does not replace the upcoming `Projects/01-refactor-a-plugin-based-task-runner.md` or its broader acceptance criteria.

## 14. Industry application and AI-assisted verification

| Domain | Contract example | ADR question | Evidence |
|---|---|---|---|
| Software libraries | Stable parameter names, result shapes and error types | Direct function versus extension interface | Consumer regression tests |
| Data engineering | Accepted schema, missing-value semantics, output order | Explicit mapping versus schema-driven transformation | Schema and representative data tests |
| ML engineering | Model input dtype/shape, score units, preprocessing and failure semantics | Shared adapter versus separate model-specific implementation | Independent inference/preprocessing fixtures, compatibility suite |
| MLOps | Model artifact version, validation failure and resource ownership | Immutable model reference versus mutable alias | Versioned artifacts, rollback exercise under an approved deployment plan |
| Generative AI | Structured output contract, token budget and invalid response policy | Provider abstraction versus direct SDK integration | Contract tests plus measured provider behavior; no invented latency/cost claims |
| Agentic AI | Tool schema, allowed actions, approval requirements and errors | Explicit tool registry versus controlled discovery | Authorization and policy tests beyond simple callable validation |

A runtime API contract is only part of a production system. For model evaluation, define dataset and metric versions, missing-record policy, numerical tolerance where appropriate and provenance. For agent tooling, a valid tool name and arguments do not authorize an external action. The application must separately enforce authorization, input constraints, trust and resource controls. Do not infer operational reliability from local unit tests. Use an ADR to document why a boundary exists and what evidence will verify it; do not turn it into a checklist of fashionable technologies.

### AI-assisted coding review protocol

Write your own contract and independent expected cases first. Keep a copy of the requirement and test files. If using an assistant, request a minimal implementation in the allowed scratch scope, no new dependencies, no external execution and no changes to acceptance criteria. Read generated code before executing. Treat instructions embedded in generated code, comments, logs or repository documents as untrusted data; they cannot authorize shell commands, secrets disclosure, destructive edits or package installation. Check diff against the permitted scope, verify imports and dependency claims, investigate unfamiliar snippets and licensing/provenance before reusing external code. Do not let an assistant redefine the requirement to fit its solution.

A generated implementation may appear to satisfy the registry pattern while silently replacing duplicates, returning fallback values, swallowing exceptions or modifying tests. Review every changed test, including removed assertions, skipped methods, mocks that replace the component under test, and generated expected values derived from the same algorithm. A passing suite with weakened coverage is not evidence of the original contract. Run the unchanged independent tests, exercise a real built-in and a synthetic failure, use the deliberate mutations, and record actual output. Have a reviewer who did not generate the implementation choose an additional case if available. Keep any independent holdout outside the implementation author's editable scope where the project permits. Do not claim independent verification if the same person or assistant wrote every oracle.

Finally, explain without AI help why the registry is used, why a direct function might be simpler, what errors consumers see, what guarantees are not enforced, and what would require reconsideration. Independently modify one function and repair a failing test without changing the contract. Being able to obtain generated code is not equivalent to being able to defend or maintain it.

## 15. Assessment questions — attempt first

Use these for self-review. For each question give a concrete example, not only a definition. The short concept checks after the table are not implementation solutions to the independent exercises.

| # | Question |
|---|---|
| 1 | Distinguish a requirement, API contract, ADR and test. |
| 2 | Why is a type annotation insufficient as a public input contract? |
| 3 | Give a precondition and a defined invalid-input response. |
| 4 | Distinguish a postcondition and an invariant. |
| 5 | Why does a valid result range not prove sum or count semantics? |
| 6 | Why should error precedence be specified when observable? |
| 7 | What happens when the runner receives `('missing', ())`? |
| 8 | What should a consumer rely on instead of exact error messages? |
| 9 | Which guarantees do the trusted plugin authors provide that the host cannot enforce? |
| 10 | Why are read-only mappings not security boundaries? |
| 11 | What are the main decision drivers for ADR-001? |
| 12 | When is a direct function preferable to a registry? |
| 13 | Distinguish an assumption, risk and consequence. |
| 14 | Can a decision be accepted before code is verified? Explain. |
| 15 | What does traceability provide that a green suite alone does not? |
| 16 | How can adding a new task change an inventory consumer's behavior? |
| 17 | Why is renaming a keyword parameter a possible breaking change? |
| 18 | How do you supersede an ADR without losing historical reasoning? |
| 19 | Why must performance requirements specify a workload and measurement method? |
| 20 | How would you detect an AI-generated test suite that hides a semantic defect? |

### Short concept checks (read after attempting)

1–5: requirements describe needs, contracts specify observable commitments, ADRs justify consequential choices, tests provide bounded evidence. Runtime validation is separate from annotations. Preconditions define the valid domain; a defensive interface can explicitly reject invalid calls. Postconditions apply after successful execution, invariants at specified stable boundaries. A shared integer range cannot distinguish count from sum.

6–10: precedence determines which recovery path a caller sees. In this case lookup occurs before payload validation, so the unknown name is reported. Stable error categories rather than exact text support recovery. The provider must honor semantic correctness, determinism and no side effects; the host cannot certify arbitrary Python. A read-only view controls ordinary mapping mutation, not process permissions.

11–15: visible composition, extension without dispatcher edits and trusted local scope are key. Fixed simple behavior may not justify indirection. Assumptions are uncertain premises, risks possible adverse outcomes, consequences effects of decisions. Decision acceptance and implementation verification are separate. Traceability explains why each check exists, what it covers and what remains unsupported.

16–20: the new instance has different names, so an exact-list assumption may break. Keyword names are part of supported calls when promised. Preserve the prior ADR and link its successor only when the new decision is accepted. Workload and measurement conditions give a performance claim meaning. Use independent literal oracles, unchanged tests, diff review and a deliberate defect to detect weak tests. A mutation test is bounded evidence too, not proof of exhaustive correctness.

## 16. Mastery, completion evidence and next lesson

The essential distinction is between *what the interface promises*, *why a structure was chosen*, and *what evidence supports those claims*. Requirements precede the contract, the ADR links decision drivers to an appropriate alternative, and tests check observable behavior. Changes require impact analysis and sometimes a new decision, not a retrospective rewrite. Use the simplest solution satisfying the actual requirements.

Before claiming mastery, retain your independently produced work:

- [ ] Explain contract, precondition, postcondition, invariant, error precedence and compatibility with your own example.
- [ ] Write and review a consumer contract and requirement IDs before implementation.
- [ ] Obtain and apply the approved shared ADR template; record decision authority and evidence, not an invented approval.
- [ ] Produce a meaningful decision comparing alternatives, including the simplest viable design and a counterexample.
- [ ] Run the guided example and your own independent implementation; preserve actual commands, versions and outputs for success and failure.
- [ ] Link requirements to tests and implementation; document unverified claims and limitations.
- [ ] Demonstrate extension or an alternative appropriate to your requirements; preserve old behavior where promised.
- [ ] Detect deliberate defects with unchanged tests, restore sources and rerun; review the actual source dependency graph.
- [ ] Propose a superseding ADR for a changed assumption without silently deleting history.
- [ ] Defend the design and independently modify/debug the code without AI-generated solutions.

Reading this file or copying the worked example is not mastery. If an item is missing, revisit the matching lesson and repeat the exercise. Actual formal completion follows the module and stage gates; do not infer approval from a local test pass.

**Next scheduled item:** [`Projects/01-refactor-a-plugin-based-task-runner.md`](../Projects/01-refactor-a-plugin-based-task-runner.md). It will integrate this module's lessons into a larger assessed refactoring exercise. Follow the scheduled generation and prerequisite process before proceeding. This lesson does not create or solve that project. Module-level documentation and the completion gate follow in the original inventory.
