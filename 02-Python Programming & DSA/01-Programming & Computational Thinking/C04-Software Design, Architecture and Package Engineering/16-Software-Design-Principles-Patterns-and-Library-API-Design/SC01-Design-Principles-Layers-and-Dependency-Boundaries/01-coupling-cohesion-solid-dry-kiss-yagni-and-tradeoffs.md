# 01 — Coupling, Cohesion, SOLID, DRY, KISS, YAGNI and Trade-offs

> **Discipline:** `02-Python Programming & DSA/`  
> **Stage:** `01-Programming & Computational Thinking/`  
> **Category:** `C04-Software Design, Architecture and Package Engineering/`  
> **Module:** `16-Software-Design-Principles-Patterns-and-Library-API-Design/`  
> **Subcategory:** `SC01-Design-Principles-Layers-and-Dependency-Boundaries/`  
> **Lesson:** `16.01` | **Python teaching baseline:** 3.13 | **Level:** foundational design → applied engineering judgment

## 1. Purpose and learning path

So far, you have learned to make Python programs work: define functions, model objects, handle errors, organize modules and write tests. This lesson introduces a different question: **how can we organize a working program so it remains understandable and correct when requirements change?**

A program can give the right result today while being expensive to modify tomorrow. Software design is the deliberate organization of responsibilities, data, contracts and collaborations to satisfy requirements within constraints. Design principles are reasoning aids. Python does not enforce SOLID, DRY, KISS or YAGNI, and no principle guarantees correctness, security or good performance by itself.

This lesson establishes the vocabulary and reasoning you will use in the remainder of Module 16. You will compare a combined reporting implementation with a separate calculation and delivery mechanism, protect behavior using tests, and decide which abstractions are worth keeping. Later lessons address dependency direction, side-effect boundaries, layered design and injection in depth; later subcategories cover patterns and public APIs. Do not build a framework or a distributed system here.

### 1.1 What you should be able to do

After completing the lesson and independently passing its mastery checks, you should be able to:

- Identify responsibilities, dependencies, contracts, change drivers, coupling and cohesion in a small Python codebase.
- Explain and apply each of the five SOLID principles, including when applying one would be counterproductive.
- Distinguish repeated knowledge from coincidental code similarity, and simplicity from missing requirements.
- Choose between a direct function, composed functions, a callable or a narrow interface, based on evidence of change.
- Refactor a program while preserving its documented return values, output, error behavior and effect ordering.
- Design meaningful normal, boundary, invalid-input and failure tests; identify a mutation that those tests reject.
- Explain the cost of added indirection, the risk of speculative flexibility and the impact of changes on callers and tests.
- Transfer these ideas to reusable data transformations, ML preprocessing and model-delivery components without pretending that local design alone makes them production-ready.

### 1.2 Prerequisites and diagnostic checkpoint

| Prior topic | What to recall | If you are unsure |
|---|---|---|
| C01 Module 01, computational thinking | Requirements, preconditions, postconditions and edge cases | Write the contract for a sum of nonnegative integers. |
| C01 Module 04, functions | Parameters, returned values, first-class functions, composition and side effects | Pass a function as an argument and trace its call. |
| C02 Module 06, exceptions | `TypeError`, `ValueError`, propagation and validation | Reject a negative value and predict what executes afterward. |
| C02 Module 07, structured data | Text input, formatting and local I/O | Convert a small string to a sequence of integers. |
| C03 Module 10, OOP | Class, instance, composition and polymorphism | Create two classes with the same operation; explain differences in behavior. |
| C03 Module 11, interfaces | Annotations, callable contracts and `Protocol` | Explain why a matching signature is not proof of correct behavior. |
| C03 Module 12 | Resource ownership and context managers | Explain who should close a stream supplied by its caller. |
| C04 Module 08 | Modules, imports, interpreter, documentation and small changes | Import a function from a local file without executing a demo. |
| C05 Module 09 | Test isolation, expected results and debugging | Write a test that fails when a known rule is violated. |

Before reading the rest, answer these questions without AI: (1) What does a function with no explicit `return` produce? (2) What is the difference between changing a list in place and returning a new value? (3) Why can `True` be accepted by `isinstance(True, int)`? (4) How do you check a specific exception in a test? If you cannot answer, revisit the relevant prerequisites and reproduce a small example. You do not need advanced metaprogramming, web services, dependency injection frameworks or cloud tooling.

### 1.3 Study procedure

Read Sections 2–6; predict the demonstrations before running them. In Sections 7–8, reproduce the baseline, establish independent expectations, separate responsibilities, execute tests, then change formatting. Attempt Section 9 without assistance before reading any feedback. Close with code review, transfer and the mastery check. Revisit after one or two days with a fresh problem. A suggested workload is 4–6 focused hours plus remediation; learning time is not a pass criterion.

## 2. Software design fundamentals

### 2.1 From requirements to design

Consider a report generator. Its users need to add up amounts and receive a report. The report could be displayed, written to a file or sent to a notification system. Finance controls the calculation; the presentation team controls formatting; operations controls delivery. They can change independently.

```text
Requirement: compute a total and deliver a report
                 |
                 v
       Identify responsibilities
         /       |       \
   Read data   Calculate   Deliver result
                    |
                 Contract
                    |
                 Verify
```

This is not a prescribed directory tree. A five-line local script may only need one function. A shared library used by multiple applications may need separate modules, narrow interfaces and tests. A design is useful when its boundaries make the intended change cheaper or safer without making ordinary work unnecessarily hard.

| Term | Meaning | Example |
|---|---|---|
| Responsibility | A coherent obligation or area of knowledge | Calculate the report total. |
| Component | A unit of software with an identifiable purpose | A function, class or module. |
| Dependency | Something a component needs to behave correctly | A calculation calls a validation rule. |
| Contract | The behavior clients may rely on | Valid inputs, result, errors and allowed effects. |
| Abstraction | A useful description that hides irrelevant implementation details | A callable that renders an integer as text. |
| Implementation | The concrete code that fulfills the contract | `format_text` or `format_json`. |
| Change driver | A reason requirements or constraints may evolve | A new output format or revised business rule. |
| Indirection | An extra step between a caller and the work | A function calls a supplied formatter instead of formatting directly. |
| Maintainability | How readily engineers can understand, correct and change code safely | A formatting change needs no edits to arithmetic. |
| Refactoring | Improving internal structure while preserving intended observable behavior | Extract calculation from a report function without changing its output. |

A **functional requirement** describes behavior (e.g. empty input yields zero). A **non-functional requirement** describes a constraint or quality attribute (e.g. predictable error handling, no network for this lesson). Quality attributes may conflict: an extra boundary can improve testability but increase indirection, and a highly generic interface can be harder to understand. Preserve required behavior first.

### 2.2 A practical design process

1. Write input, output, error and effect contracts before introducing abstractions.
2. Identify actual change drivers, distinct owners and parts that usually change together.
3. Implement the smallest correct solution. Establish a baseline and independent tests.
4. Locate a concrete pain point: repeated rule, difficult test setup, risky change propagation or required alternate implementation.
5. Compare at least two alternatives including the direct implementation.
6. Refactor in small, reversible steps; keep feature changes separate from structure changes.
7. Run the original tests, negative cases and new requirements. Document the decision and reconsider when evidence changes.

## 3. Coupling and cohesion

### 3.1 Coupling: relationships between components

Coupling describes the nature and strength of dependencies. When A needs B's behavior, A is coupled to B's contract. If A also knows B's private representation, construction details, global state and unrelated operations, A is more exposed to changes in B.

```text
Tightly coupled example                 More focused dependency

Report                                  Report
  |-- fixed database schema               |-- data contract
  |-- total rule                           |-- total rule
  |-- mail client                          |-- delivery contract
  `-- display format                             |
                                                 `-- concrete implementation
```

Read arrows as "needs knowledge of" in this conceptual diagram, not as exact Python import statements. Source dependency direction and runtime execution direction will be treated separately in the next lesson.

| Dependency form | Design observation |
|---|---|
| Explicit data input | `total(amounts)` reveals the data it needs; callers still depend on input semantics. |
| Shared mutable state | A global list or global current model can be changed by unrelated callers; execution order becomes significant. |
| Representation dependency | A report reads `repository._cache["records"]`; changing private storage breaks clients. |
| Concrete service dependency | A domain rule constructs a database or email client; testing now requires or must replace external mechanisms. |
| Control or ordering dependency | Caller must call `connect()` before `send()`; order and lifecycle must be documented. |
| Behavioral contract dependency | Caller depends on a narrow operation and its guarantees; implementation can vary if it honors the contract. |

Low coupling does **not** mean zero dependencies. A calculation must depend on its input contract, and a client must depend on an agreed interface. Adding ten forwarding functions does not automatically reduce coupling. A well-defined, explicit and stable dependency is often safer than hidden global configuration or a string-based lookup. A simple direct dependency on Python's `sum` is usually sensible.

### 3.2 Cohesion: relationships within a component

Cohesion describes how strongly the responsibilities within a component belong together. High cohesion means the elements contribute to a coherent purpose. Low cohesion means unrelated policies and operations have been grouped for convenience rather than because they change together.

For example, `ReportCalculator` containing `total` and a closely related calculation invariant can be cohesive; adding `send_email`, `rotate_credentials` and `load_user_preferences` would mix independent concerns. But `generate_report` may legitimately orchestrate several steps of one use case. A cohesive orchestrator is not necessarily a single-operation function; it delegates details instead of owning unrelated rules.

| | High cohesion | Low cohesion |
|---|---|---|
| Lower coupling | A focused validator with explicit inputs | An isolated `utils.py` containing unrelated operations |
| Higher coupling | A focused formatter tied to an external schema | A class that calculates, accesses storage and sends email using hidden globals |

High cohesion and appropriately low coupling are useful design goals, not absolute numerical targets. The number of imports, lines or methods is a signal, not a universal metric. A cohesive module can have several legitimate dependencies. Small classes can be badly designed; a long, focused algorithm can be cohesive.

### 3.3 Change-impact analysis

Imagine a business rule changes from adding all values to adding only approved values. In a combined component you must inspect the formatting and delivery path too. With a well-tested computation contract, the change is likely concentrated in the calculation and relevant tests. A change to output formatting should not require rewriting that calculation. If the report changes its contract (for example, total becomes a range), affected callers must still change; abstraction cannot erase a genuine semantic dependency.

Use these questions during review: Can I test the rule without external services? Which private details does each caller need to know? If one policy changes, what else must be re-tested? Are the components grouped by related behavior? Is a new interface easier to use than the original dependency? Document actual edits, not speculative complexity scores.

## 4. SOLID: five design principles

SOLID is a family of design heuristics originating in object-oriented design. In Python the underlying ideas apply to functions, classes and modules. You may use ordinary functions and composition instead of constructing an inheritance hierarchy.

### 4.1 S — Single Responsibility Principle (SRP)

**Idea:** Group responsibilities that change for the same reason; separate responsibilities that respond to different business concerns. A reason to change is a change in the policy or stakeholder need that the component represents, not merely a bug fix or the number of statements in a function.

A report calculation and an email-delivery policy can evolve independently. If one class owns both, a change in message format risks disturbing arithmetic. A focused computation can return an integer and a separate formatter can consume it. The calling function can still coordinate both, provided it does not duplicate their policy.

**Mechanism:** A well-chosen function boundary encapsulates a decision. Callers send values and receive a documented result. Changes to the internal algorithm need not affect callers if its contract remains unchanged. Section 7 shows a complete before/after example and tests for this property.

**When to apply:** independent change drivers, repeated cross-cutting edits, or tests for a rule that require unrelated setup. **When not to split:** when operations collectively fulfill one small responsibility and extraction would create confusing forwarding functions. One method per class is not an SRP requirement.

### 4.2 O — Open–Closed Principle (OCP)

**Idea:** For an identified axis of variation, enable new behavior through extension while preserving the stable part of the system as much as practical. It does not prohibit bug fixes or all modifications. A caller or assembly point may need to change to select an extension.

Suppose a report initially supports text. If every new format requires changing the calculation-and-delivery function, the core becomes vulnerable to unrelated formatting changes. In Python, a callable is often a sufficient extension point. A two-case conditional may still be the better solution for two fixed options that rarely change.

Section 7 supplies a text and JSON formatter that both accept a total and return a string. After the common report pipeline is established, another compliant formatter can be supplied without editing that pipeline. Changing the actual report requirements, however, may require changing the interface itself. Do not promise that an API can accommodate all future changes.

### 4.3 L — Liskov Substitution Principle (LSP)

**Idea:** If clients rely on a base contract, replacing an implementation with a subtype (or other implementation of the same behavioral interface) must preserve what the client is entitled to expect. Correct method names, annotations and return types are necessary parts of some contracts but insufficient to prove behavioral substitutability.

A contract can describe accepted inputs (preconditions), results (postconditions), ongoing guarantees (invariants), permissible exceptions and effects. A replacement must not demand stronger preconditions or provide weaker postconditions than the base contract. It must also preserve relevant invariant and history/effect guarantees. Additional behavior is fine only when it does not violate those promises.

Example: all policies must accept nonnegative integer tuples including the empty tuple and return their mathematical sum. A policy rejecting empty input violates that contract. A function returning an average instead of a sum also violates it even if both return integers.

**Demonstration — `substitution_demo.py`** (standalone; expected output follows):

```python
from typing import Protocol


class TotalPolicy(Protocol):
    def calculate(self, amounts: tuple[int, ...]) -> int: ...


class BuiltinTotal:
    def calculate(self, amounts: tuple[int, ...]) -> int:
        return sum(amounts)


class LoopTotal:
    def calculate(self, amounts: tuple[int, ...]) -> int:
        result = 0
        for amount in amounts:
            result += amount
        return result


class RejectsEmpty:
    def calculate(self, amounts: tuple[int, ...]) -> int:
        if not amounts:
            raise ValueError("empty input is not allowed")
        return sum(amounts)


def check_contract(policy: TotalPolicy) -> None:
    # This contract is scoped to valid, nonnegative integer tuples.
    for amounts, expected in [((2, 3), 5), ((), 0), ((0,), 0)]:
        actual = policy.calculate(amounts)
        if actual != expected:
            raise AssertionError((amounts, expected, actual))


if __name__ == "__main__":
    for policy in (BuiltinTotal(), LoopTotal()):
        check_contract(policy)
        print(type(policy).__name__, "passed sampled contract cases")
    try:
        check_contract(RejectsEmpty())
    except ValueError as error:
        print("Contract violation:", error)
    else:
        raise AssertionError("Expected contract violation was not detected")
```

Expected output:

```text
BuiltinTotal passed sampled contract cases
LoopTotal passed sampled contract cases
Contract violation: empty input is not allowed
```

Trace: Python passes the instance to `check_contract`. For each case it looks up the object's `calculate` method and invokes it. Both good objects accept `()` and yield zero. `RejectsEmpty` succeeds for `(2, 3)` but raises at the second case. The protocol describes a structural method signature; it does not enforce the sum or the empty-input guarantee at runtime. The demonstration tests only the declared valid domain, not arbitrary invalid Python values, and passing sampled cases is not mathematical proof for every input.

**Use:** interchangeable storage, models, rules and formatters with the same semantic guarantees. **Avoid:** claiming that a concrete subtype is interchangeable simply because it has the same method name. If two implementations intentionally have different valid domains or outputs, define different contracts rather than hiding the difference in a broad interface.

### 4.4 I — Interface Segregation Principle (ISP)

**Idea:** Clients should not be required to depend on operations they do not need. A narrow interface reduces unrelated obligations for implementers and test doubles. In Python a `Protocol` may describe the required methods; a simple function signature can be an even smaller interface.

A reporting client that only reads predictions should not require a `delete_all()` or `train()` method. Requiring those methods may force dummy implementations or unnecessarily grant the client access to mutating operations. A narrow type annotation expresses what the client should use; it does not enforce a security permission boundary by itself.

### 4.5 D — Dependency Inversion Principle (DIP)

**Idea:** High-level policy should not be unnecessarily tied to low-level implementation details. Where a volatile dependency matters, let the policy and the implementation meet at an appropriate abstraction; define that abstraction in terms of the policy's needs rather than a vendor's accidental representation. The concrete implementation satisfies the abstraction.

For example, a prediction summary should not construct a specific cloud-storage client to count records. The summary needs a way to read the predictions; a caller can provide an implementation. A supplied collaborator is an example of dependency injection, but **DIP is a design principle, while injection is a wiring technique**. You can inject a concrete dependency and still be tightly coupled to its details. Full dependency direction and injection are covered in Lessons 02, 04 and 15.

**Combined ISP/DIP demonstration — `reader_demo.py`**

```python
from typing import Protocol


class PredictionReader(Protocol):
    def read(self) -> tuple[int, ...]: ...


class MemoryReader:
    def __init__(self, predictions: tuple[int, ...]) -> None:
        self._predictions = predictions

    def read(self) -> tuple[int, ...]:
        return self._predictions


class FailingReader:
    def read(self) -> tuple[int, ...]:
        raise OSError("simulated read failure")


def count_predictions(reader: PredictionReader) -> int:
    # Contract: return count; propagate operational read failure.
    return len(reader.read())


if __name__ == "__main__":
    print(count_predictions(MemoryReader((1, 0, 1))))
    print(count_predictions(MemoryReader(())))
    try:
        count_predictions(FailingReader())
    except OSError as error:
        print("Read failed:", error)
    else:
        raise AssertionError("Expected read failure was not propagated")
```

Expected output:

```text
3
0
Read failed: simulated read failure
```

`PredictionReader` is the minimal capability for this use case. `MemoryReader` does not need to subclass it explicitly for structural type checking. At runtime Python calls `reader.read()` on the supplied object; annotations generally do not perform input validation. A runtime check for method presence would still not prove that the method returns the promised tuple. The faulting reader models an explicitly permitted operational failure, so it does not violate the contract by raising `OSError`. The demo intentionally accepts only collaborators trusted to satisfy this protocol. No real model, network or storage credentials are needed.

```text
count_predictions -----> PredictionReader <----- MemoryReader
                              ^
                              |
                         FailingReader

Runtime: count_predictions(reader) calls that object's read().
```

The diagram shows conceptual contract dependencies, not physical imports (all definitions are in one teaching script). ISP focuses on the size and relevance of the contract; DIP focuses on dependency direction and implementation knowledge. Here they reinforce each other. Do not add a protocol around every built-in or stable function merely to fulfill a checklist. An extra abstraction must pay for itself through a real change driver, a meaningful test boundary or a required separation.

### 4.6 SOLID decision summary

| Principle | Question to ask | Concrete failure to look for | Prefer |
|---|---|---|---|
| SRP | What changes independently? | A display update requires editing a business rule. | Separate actual change drivers. |
| OCP | What varies repeatedly or is required to vary? | Every new format modifies stable execution logic. | A stable callable contract for that variation. |
| LSP | Can I replace this collaborator safely? | A new policy rejects valid inputs or changes result meaning. | Shared contract checks. |
| ISP | Does this client need every operation? | Read-only client must implement deletion. | Minimal coherent interface. |
| DIP | Is core policy tied to volatile details? | Domain calculation creates a vendor client. | Policy-owned abstraction where justified. |

## 5. DRY, KISS and YAGNI

### 5.1 DRY — Don't Repeat Yourself

The central concern is duplicated knowledge or policy. If a fee or validation rule is encoded in several places, changing one copy can leave the others inconsistent. Put a genuinely shared policy behind a single authoritative implementation where appropriate, then make callers depend on it.

Identical syntax does not establish shared meaning. An age rule for registration and an independently governed age rule for access might both use the same number today but change separately tomorrow. Combining them creates a false coupling. Tests should also keep independently derived expected values rather than calculating the expected result using the very function under test. That apparent duplication protects the test oracle.

**Demonstration — `shared_rule_demo.py`**

```python
MINIMUM_ORDER_CENTS = 500


def meets_order_minimum(cents: int) -> bool:
    # Valid-domain example: cents is a nonnegative integer.
    return cents >= MINIMUM_ORDER_CENTS


def checkout_allowed(cents: int) -> bool:
    return meets_order_minimum(cents)


def quote_eligible(cents: int) -> bool:
    return meets_order_minimum(cents)


def promotion_eligible(cents: int) -> bool:
    # Independent promotion policy, intentionally not shared.
    return cents >= 500


if __name__ == "__main__":
    for cents in (499, 500):
        print(cents, checkout_allowed(cents), quote_eligible(cents),
              promotion_eligible(cents))
```

Expected output:

```text
499 False False False
500 True True True
```

Assume the business explicitly says checkout and quote use the same minimum, while promotions are independent. Now predict what happens at 500 if the order minimum becomes 600: the first two decisions change to `False`; promotion remains `True`. A shared function is appropriate because the knowledge is shared, not because the lines look alike. The two small wrappers represent separate consumer-facing decisions for this example; in a real codebase direct calls to the shared rule may suffice.

### 5.2 KISS — Keep It Simple

Choose the simplest design that meets the actual requirements, including failure handling, correctness and security. Simplicity is about how easily a reader can understand and verify the code, not about character count. A compact nested expression with hidden side effects may be harder than a few clear statements.

For adding known integers in a small script, `sum(amounts)` is clear. A `SumEngineFactory`, a singleton manager, an abstract provider and a plugin registry do not improve this task just by existing. Conversely, when the same calculation must be used by multiple consumers, extracting a function may reduce overall complexity even though it adds an interface. Required validation is not optional in the name of simplicity. For a known small list, a direct conditional may be clearer than a new class hierarchy.

### 5.3 YAGNI — You Aren't Gonna Need It

Do not implement speculative capabilities merely because they might become useful later. Each unused extension mechanism adds implementation, test and maintenance work. This does not mean ignoring requirements you already know (including security, performance constraints or contractual obligations) or avoiding refactoring that keeps code easy to change. It means avoiding unnecessary future capability now.

For a local task that only outputs text, begin with a direct formatter. If JSON output becomes an accepted requirement, introduce the smallest useful formatter interface. Do not implement remote plugins, retry queues, a distributed execution engine or an extension marketplace before an actual need exists. Preserve safe contracts and clear code so adding a feature later remains feasible.

### 5.4 Distinguish the three principles

| Principle | Main concern | Misapplication | Better choice |
|---|---|---|---|
| DRY | Prevent inconsistent copies of the same knowledge | Deduplicate every repeated line | Share genuine policy; keep independent expected test values. |
| KISS | Minimize incidental complexity | Remove error handling to shorten code | Use the clearest correct solution. |
| YAGNI | Avoid building unsupported future capability | Ignore known compatibility or safety requirements | Defer speculative features, not essential constraints. |

## 6. Engineering trade-offs and appropriate abstraction

### 6.1 Conflicts between principles

The principles are not independent laws. Applying one mechanically can undermine another.

| Conflict | Situation | Decision and reasoning |
|---|---|---|
| DRY vs SRP | Two services have similar validation but separate business owners. | Keep separate until shared policy is confirmed; false sharing increases change propagation. |
| OCP vs YAGNI | One report format and a hypothetical future of 20 formats. | Start directly; add an extension point when another format becomes real or a committed requirement. |
| DIP vs KISS | A function only calls stable `sum`. | Direct call is enough; extra protocol adds little useful flexibility. |
| ISP vs KISS | Every method is put in a separate protocol. | Group capabilities actually used together; avoid needless interface proliferation. |
| LSP vs flexibility | A new reader must reject a previously valid empty request. | Do not disguise a behavioral incompatibility; separate the contract or make an explicitly approved change. |
| DRY vs test integrity | A test computes its expected total using production `calculate_total`. | Use manually derived expected values; otherwise the same defect may exist on both sides. |
| Maintainability vs performance | An abstraction performs expensive repeated conversion in a tight loop. | Measure the real workload before optimizing; preserve semantics and isolate the necessary optimization. |

### 6.2 How to decide how much abstraction you need

Consider a small report application with three possible designs:

| Alternative | Benefit | Cost / failure mode | Fit |
|---|---|---|---|
| One direct function | Minimal indirection and setup | Calculation and presentation must be read together; harder to reuse separately | Disposable, stable, one-purpose script |
| Composed functions | Independent calculation and output; straightforward tests | Extra named interfaces, integration checks, small call overhead | Reused computation or independently changing presentation |
| Generic plugin architecture | Independent extension by approved task authors | Registry, contract validation, compatibility, security and lifecycle maintenance | Real extension requirement, not this initial lesson |

The middle option is the target for our report example because the requirement explicitly includes a formatting change without altering arithmetic. The lesson's interface is a callable, not a dependency injection container. If a future program only needs to call `sum`, the middle option may be unnecessary. If multiple independently developed task implementations need stable extension, later lessons introduce a registry and its trade-offs.

### 6.3 A decision worksheet

For any significant design choice record: (a) current requirement, (b) known likely changes and their evidence, (c) constraints and risk, (d) simplest feasible option, (e) proposed alternative, (f) benefits and costs, (g) contract and tests that protect behavior, (h) condition to reconsider. This is an introductory engineering decision note; the formal Architecture Decision Record format belongs to Lesson 16.

Do not assign universal scores or claim quantified maintenance savings without measured evidence. Observe how many responsibilities and consumers actually change in a controlled exercise. File count, line count and number of design patterns are not proxies for correctness or maintainability.

## 7. Guided practical lab — From a combined report to composed functions

### 7.1 Objective, setup and safety

**Level:** beginner → intermediate. **Prerequisites:** Sections 2–6, functions, `Protocol`, exceptions, basic module importing and unit tests. **Problem:** calculate the total of synthetic nonnegative integer amounts and deliver a text report. Preserve the original behavior, then support a second output format without modifying the computation. No actual database or email is used; a string simulates incoming data and a text stream simulates a destination.

**Tools:** Python 3.13, editor, shell, standard library only (`io`, `typing`, `json`, `unittest`). No installation, paid API, model, internet connection, privileged access or third-party dependency is required. Use the interpreter selected in Module 08; verify with `python --version`. In Windows, use `py -3.13` in place of `python` if it is the configured interpreter. Do not change a system Python installation. Test with the same executable used to run the script.

Create a new, empty practice directory outside your curriculum repository. The following is a temporary learner workspace, **not** an addition to the original curriculum tree. Do not overwrite existing files. Open a terminal in this folder and create the named files with your editor. The commands below read and execute your own source and may create normal `__pycache__` files; they do not write outside the working folder intentionally. Run without administrator privileges. Use only small synthetic fixtures (at most 20 amounts, each at most six decimal digits, for manual practice); no customer data, production paths, network or real email. These bounds are exercise limits, not enforced production input limits. Stop on unexpected paths, excessive output, unexpected processes or a command taking more than 10 seconds; use Ctrl+C, inspect the source and interpreter, and correct the smallest issue. At the end retain evidence and remove only the scratch files you created if desired using your file manager; do not run recursive deletion commands.

```text
report-design-practice/
├── substitution_demo.py       # from Section 4.3
├── reader_demo.py             # from Section 4.5
├── shared_rule_demo.py        # from Section 5.1
├── combined_report.py
├── report_core.py
├── report_service.py
└── test_report_design.py
```

### 7.2 Define the behavior before refactoring

| Contract item | Requirement |
|---|---|
| Input representation | A Python `str` of comma-separated amounts; each token after stripping whitespace contains only ASCII decimal digits. Empty/whitespace-only string means no amounts. |
| Invalid input | Empty fields, negative amounts, signs, decimals, underscores, letters and non-ASCII digits are invalid and raise `ValueError` before delivery. Non-string raw values raise `TypeError` (explicitly validated). |
| Core representation | `tuple[int, ...]`, each item a built-in nonnegative `int` (reject `bool` and non-int values). No mutation. Empty tuple yields zero. |
| Return value | Mathematical sum of amounts as `int`. |
| Original delivery | Write `Total: <number>\n` once to a supplied writable text destination. |
| New delivery | With explicit JSON formatter selection, write a JSON object containing `total`, followed by newline. Default format must remain unchanged. |
| Destination contract | Supports `write(text)`; trusted destination accepts all text or raises an error. Return count is unused. Caller owns destination lifetime. |
| Failure behavior | Invalid input writes nothing; formatter error propagates before any destination write; destination error propagates (a real writer might have partially written before raising). No automatic retry or transaction guarantee. |
| Non-goals | Real database access, email, streaming, resource limits for hostile input, distributed transactions, dynamic plugins, production currency accounting. |

The raw grammar uses `strip()`, then checks ASCII decimal digits explicitly. We use integer units to avoid distracting floating-point issues. The invalid-input contract applies to small exercise inputs; Python's integer conversion may additionally reject very long tokens. The tests do not attempt hostile large inputs. The core accepts a tuple, not an arbitrary iterable; a function must validate that requirement if it is promised, even though Python annotations alone do not enforce it.

Manually calculate the oracle for `"100,200,300"` (600), `" 7 , 5 "` (12), `"0"` (0) and `""` (0). Think about `"1,,2"` and `"1,-2"`. What happens if delivery fails? Predict before executing.

### 7.3 Baseline: combined implementation

Create `combined_report.py`:

```python
from io import StringIO
from typing import Protocol


class Destination(Protocol):
    def write(self, text: str, /) -> int: ...


def generate_report(raw: str, destination: Destination) -> int:
    """Calculate the total and write the original text report."""
    if not isinstance(raw, str):
        raise TypeError("raw input must be a string")
    total = 0
    if raw.strip():
        for token in raw.split(","):
            token = token.strip()
            if not token.isascii() or not token.isdecimal():
                raise ValueError("amount must contain ASCII decimal digits")
            amount = int(token)
            total += amount
    report = f"Total: {total}\n"
    destination.write(report)
    return total


if __name__ == "__main__":
    with StringIO() as destination:
        total = generate_report("100,200,300", destination)
        print(destination.getvalue(), end="")
        print("Returned:", total)
```

Run `python combined_report.py`. Expected stdout:

```text
Total: 600
Returned: 600
```

Walk through the loop: `total` starts at zero; token `100` passes validation and converts to integer, so total becomes 100; `200` makes 300; `300` makes 600. Only then is the string rendered and written. `StringIO` holds text in memory; `getvalue()` returns that text. `end=""` avoids adding an extra newline already present. The caller opens/closes the destination with `with`; `generate_report` does not own it. The positional-only `/` in the protocol method allows ordinary text streams whose `write` argument need not be named `text`.

This baseline is intentionally reasonable for a small fixed-purpose script. It already exposes the destination and avoids a real external service; it is not an example of every possible design defect. Its limitation is that parsing, arithmetic and formatting share one implementation, so the computation cannot be exercised directly without the delivery path. A real combined report function might also open a database and send email, adding independent change drivers; we simulate only the behavior needed for the lesson.

### 7.4 Establish independent expectations first

Before extracting anything, write a small test plan in your notes from the contract, not from the implementation. Identify success, boundary, invalid input and operational failures. Copy the test file from Section 7.7 after implementing the new files, or temporarily create only tests against the baseline using `unittest` and the table below. Keep your expected outputs fixed during refactoring. The completed suite in Section 7.7 applies the same original cases to both implementations.

| Case | Raw input | Return / error | Destination effect |
|---|---|---|---|
| Normal | `"100,200,300"` | 600 | `Total: 600\n` |
| Whitespace | `" 7 , 5 "` | 12 | `Total: 12\n` |
| Empty | `""` or `"   "` | 0 | `Total: 0\n` |
| Zero | `"0"` | 0 | `Total: 0\n` |
| Bad fields | `"1,,2"`, `"1,"`, `"1,-2"`, `"1.2"`, `"+2"`, `"1_0"`, `"x"`, `"١"` | `ValueError` | No write |
| Wrong input type | `None` | `TypeError` | No write |
| Destination unavailable | valid input, simulated failing destination | `OSError` | Propagates; no retry |

### 7.5 Extract the cohesive computational core

Create `report_core.py`:

```python
def parse_amounts(raw: str) -> tuple[int, ...]:
    """Parse a small comma-separated string of nonnegative ASCII integers."""
    if not isinstance(raw, str):
        raise TypeError("raw input must be a string")
    if not raw.strip():
        return ()
    amounts = []
    for token in raw.split(","):
        token = token.strip()
        if not token.isascii() or not token.isdecimal():
            raise ValueError("amount must contain ASCII decimal digits")
        amounts.append(int(token))
    return tuple(amounts)


def calculate_total(amounts: tuple[int, ...]) -> int:
    """Return the sum; reject values outside the declared input domain."""
    if not isinstance(amounts, tuple):
        raise TypeError("amounts must be a tuple")
    total = 0
    for amount in amounts:
        if type(amount) is not int:
            raise TypeError("amount must be a built-in integer")
        if amount < 0:
            raise ValueError("amount must be nonnegative")
        total += amount
    return total
```

Why keep validation in both functions? They validate different boundaries: lexical representation in `parse_amounts`, typed-domain invariants in `calculate_total`. A direct consumer of `calculate_total` can bypass parsing. The lexical digits rule ensures parsed amounts are nonnegative; the core still rejects a negative supplied directly. If the core were strictly internal and the caller always enforced the same invariant, redundant validation could be reconsidered, but not silently removed from a public contract. We reject `bool` even though it is an `int` subclass, because a flag is not a numeric amount in this teaching domain. The strict built-in `int` check also rejects integer subclasses; this is a deliberate contract choice, not a general Python rule for number validation.

The core imports no destination or format logic. It returns deterministic values for these immutable inputs and does not mutate external state. `parse_amounts` builds a local list and converts it into a tuple; this local mutation is not an externally visible effect. Extraction makes each operation independently testable.

### 7.6 Keep orchestration small; add a justified extension point

Create `report_service.py`:

```python
import json
from collections.abc import Callable
from io import StringIO
from typing import Protocol

from report_core import calculate_total, parse_amounts


class Destination(Protocol):
    def write(self, text: str, /) -> int: ...


def format_text(total: int) -> str:
    return f"Total: {total}\n"


def format_json(total: int) -> str:
    return json.dumps({"total": total}) + "\n"


def generate_report(
    raw: str,
    destination: Destination,
    formatter: Callable[[int], str] = format_text,
) -> int:
    """Calculate and deliver using a trusted, contract-compliant formatter."""
    amounts = parse_amounts(raw)
    total = calculate_total(amounts)
    text = formatter(total)
    if not isinstance(text, str):
        raise TypeError("formatter must return a string")
    destination.write(text)
    return total


if __name__ == "__main__":
    with StringIO() as destination:
        total = generate_report("100,200,300", destination)
        print(destination.getvalue(), end="")
        print("Returned:", total)
    with StringIO() as destination:
        total = generate_report("100,200,300", destination, format_json)
        print(destination.getvalue(), end="")
        print("Returned:", total)
```

Run `python report_service.py`. Expected stdout:

```text
Total: 600
Returned: 600
{"total": 600}
Returned: 600
```

Here `Callable[[int], str]` describes a one-argument function that returns text. `format_text` is the default function object, not a call that executes at definition time. `formatter(total)` invokes the supplied object. A formatter should render the exact total without changing its meaning; it should not perform I/O or mutate external state for this exercise. Runtime checks catch the wrong return type but cannot prove the string is meaningful or that an arbitrary callable is safe. Supply only reviewed functions. Both formatting and delivery exceptions propagate. The destination may have written partially if it raises; this lesson promises no atomicity. `StringIO` is not a secure sandbox or a model of every possible external service.

In a real incremental change, first extract `parse_amounts` and `calculate_total`, retain original formatting, then introduce `format_text`; run the existing tests after each extraction. That is refactoring. Next introduce the optional formatter parameter and add `format_json` with new tests: that is a deliberate interface/feature extension, not pure refactoring. Existing two-argument callers retain their expected behavior in this specimen; that is a tested subset of compatibility, not a guarantee for all possible consumers. The duplicate small `Destination` declarations deliberately keep the baseline independently runnable and comparable; do not leave two copies of a single contract in an actual shared application without a reason.

```text
generate_report (orchestrator)
   |-- 1. parse_amounts(raw)          -> amounts
   |-- 2. calculate_total(amounts)   -> total
   |-- 3. formatter(total)           -> text
   `-- 4. destination.write(text)    -> write effect
   (returns total after successful delivery)

Source dependencies between the example files:
report_service.py ---- imports ----> report_core.py
report_core.py -------- no import --> report_service.py
combined_report.py ---- independent baseline (comparison only)
```

The calculation no longer needs a destination or a format. The orchestrator still coordinates the use case. Changing text to JSON does not require a calculation edit. The dependency is now on explicit contracts; callers must still honor them. The extension mechanism has a real cost: an extra callback, a new return-type check, and contract tests. We do not introduce a framework, class hierarchy or registry for two formatters.

### 7.7 Automated verification — `test_report_design.py`

This uses `unittest` because no installation is required. Read the tests before running them. `subTest` labels each input/implementation case; `assertEqual` checks independently determined expected values; `assertRaises` requires the specified error. A recording or failing destination is a small test double, not a claim about production email or database reliability.

```python
import json
import unittest
from io import StringIO

from combined_report import generate_report as baseline
from report_core import calculate_total, parse_amounts
from report_service import format_json, generate_report


class FailingDestination:
    def __init__(self) -> None:
        self.calls = 0

    def write(self, text: str, /) -> int:
        self.calls += 1
        raise OSError("simulated destination failure")


class RecordingDestination:
    def __init__(self) -> None:
        self.writes: list[str] = []

    def write(self, text: str, /) -> int:
        self.writes.append(text)
        return len(text)


def broken_formatter(total: int) -> str:
    raise RuntimeError("simulated formatter failure")


class TestReportDesign(unittest.TestCase):
    def test_original_valid_cases(self) -> None:
        cases = [("100,200,300", 600), (" 7 , 5 ", 12),
                 ("", 0), ("   ", 0), ("0", 0), ("0002", 2)]
        for implementation in (baseline, generate_report):
            for raw, expected in cases:
                with self.subTest(implementation=implementation.__module__, raw=raw):
                    destination = RecordingDestination()
                    self.assertEqual(implementation(raw, destination), expected)
                    self.assertEqual(destination.writes, [f"Total: {expected}\n"])

    def test_original_invalid_cases(self) -> None:
        cases = ("1,,2", "1,", ",1", "1,-2", "1.2", "+2", "1_0", "x", "١")
        for implementation in (baseline, generate_report):
            for raw in cases:
                with self.subTest(implementation=implementation.__module__, raw=raw):
                    destination = RecordingDestination()
                    with self.assertRaises(ValueError):
                        implementation(raw, destination)
                    self.assertEqual(destination.writes, [])

    def test_original_wrong_type(self) -> None:
        for implementation in (baseline, generate_report):
            with self.subTest(implementation=implementation.__module__):
                destination = RecordingDestination()
                with self.assertRaises(TypeError):
                    implementation(None, destination)  # intentional invalid test
                self.assertEqual(destination.writes, [])

    def test_destination_failure(self) -> None:
        for implementation in (baseline, generate_report):
            with self.subTest(implementation=implementation.__module__):
                destination = FailingDestination()
                with self.assertRaises(OSError):
                    implementation("1,2", destination)
                self.assertEqual(destination.calls, 1)

    def test_parser(self) -> None:
        self.assertEqual(parse_amounts(" 7 , 5 "), (7, 5))
        self.assertEqual(parse_amounts(""), ())

    def test_core_normal_and_empty(self) -> None:
        self.assertEqual(calculate_total((100, 200, 300)), 600)
        self.assertEqual(calculate_total(()), 0)
        self.assertEqual(calculate_total((0,)), 0)

    def test_core_negative(self) -> None:
        with self.assertRaises(ValueError):
            calculate_total((1, -1))

    def test_core_wrong_types(self) -> None:
        for amounts in ((True,), (1.0,), [1]):
            with self.subTest(amounts=amounts):
                with self.assertRaises(TypeError):
                    calculate_total(amounts)  # intentional invalid test

    def test_json_extension(self) -> None:
        with StringIO() as destination:
            result = generate_report("100,200,300", destination, format_json)
            text = destination.getvalue()
            self.assertEqual(result, 600)
            self.assertEqual(json.loads(text), {"total": 600})
            self.assertTrue(text.endswith("\n"))

    def test_formatter_failure(self) -> None:
        destination = RecordingDestination()
        with self.assertRaises(RuntimeError):
            generate_report("1,2", destination, broken_formatter)
        self.assertEqual(destination.writes, [])

    def test_invalid_formatter_return(self) -> None:
        destination = RecordingDestination()
        with self.assertRaises(TypeError):
            generate_report("1,2", destination, lambda total: total)
        self.assertEqual(destination.writes, [])

    def test_invalid_input_prevents_formatting(self) -> None:
        destination = RecordingDestination()
        calls = []

        def recording_formatter(total: int) -> str:
            calls.append(total)
            return str(total)

        with self.assertRaises(ValueError):
            generate_report("1,-2", destination, recording_formatter)
        self.assertEqual(calls, [])
        self.assertEqual(destination.writes, [])


if __name__ == "__main__":
    unittest.main()
```

From the practice directory, run:

```text
python --version
python substitution_demo.py
python reader_demo.py
python shared_rule_demo.py
python combined_report.py
python report_service.py
python -m unittest -v test_report_design
```

Expected final suite summary (elapsed time varies):

```text
Ran 12 tests in ...s

OK
```

`-m unittest` runs the standard library test module; `-v` lists test names; `test_report_design` selects the local module. Record the real output, exit status and Python version. A passing suite establishes only the tested contract cases. Type-error calls and the wrong-return callback are deliberate negative fixtures: a static checker may flag those test expressions. Do not silence production diagnostics just to make them pass; if using your Module 08 tool configuration, check the normal implementation files separately and document intentional negative test cases. Ruff/mypy are optional here if already available in the approved environment; no new dependencies are required. Do not treat formatting, typing or successful tests as certification of production readiness.

### 7.8 Guided verification tasks

1. Import `report_core` and `report_service` using `python -c "import report_core; import report_service"`. Expect no stdout from the examples; importing should not run the main guards. Explain why.
2. Save a copy of your known-good `report_core.py` in your private scratch folder before editing. Introduce one deliberate defect: change only `return total` in `calculate_total` to `return total + 1`. Run the same test suite **without changing any tests**. Expect failures, including the empty-total case. Record them as defect detection, not successful implementation. Restore the exact original line, run the suite again and confirm all tests pass. If no test fails, stop and verify that you are running the intended file and unmodified test suite.
3. Predict the effect of moving `destination.write(text)` before validation (you cannot produce valid `text` before calculation without changing semantics). Explain which contract obligation would be threatened by an early side effect. Do not change the reference implementation for this thought experiment.
4. Review the default and JSON execution traces. Identify the function that changes output format. Verify that calculation has no dependency on output. In your scratch notes, record the before/after conceptual dependency diagrams and a small change-impact table.

### 7.9 Complexity, operational limits and design interpretation

Let `n` be the number of amounts and `L` the number of input characters. Both versions scan the input and perform one aggregation pass; ignoring integer digit costs, processing is roughly O(L + n). `split` materializes tokens in both versions. The refactored version additionally builds a list/tuple of parsed amounts and checks typed invariants; it has extra O(n) element storage and extra work compared with the combined loop, apart from token storage, integer representations and output. Python integers have arbitrary precision; the cost of conversion and addition depends on digit length, so do not generalize the simplified estimate to arbitrary inputs. Both versions are deliberately small and non-streaming. No speed or memory improvement has been demonstrated. Measure before making performance claims in Module 21; use streaming only when input requirements justify it.

The key design result is not a shorter file. It is that output variation has a narrow, explicit change point and computation can be tested without delivery. The added functions, type check and integration tests cost some effort. This is justified for a reused calculation or committed output-format extension, not automatically for every script.

## 8. Debugging, review and change reasoning

| Symptom | Investigate | Corrective action |
|---|---|---|
| Format changes cause arithmetic failures | Which components were edited? Compare the fixed test cases and core contract. | Restore behavior; separate the policy change from the presentation change. |
| A new implementation has a valid-looking signature but raises on empty input | Run the shared contract cases, not just a happy path. | Fix its valid-input behavior or give it a different contract. |
| Tests unexpectedly pass after a known mutation | Confirm interpreter, import origin and test selection; compare independent expected values. | Restore protected tests and add a genuine detection case; never fake results. |
| `ModuleNotFoundError` | Confirm working directory, file names and interpreter from Module 08. | Run inside the scratch directory; do not patch `sys.path` blindly. |
| `TypeError` in a test | Distinguish deliberately invalid inputs from actual implementation bugs. | Fix the real mismatch; keep negative tests explicit. |
| A dependency error is turned into a zero total | Inspect broad exception handling and lost diagnostic context. | Propagate the agreed error; do not invent a successful result. |
| Too many classes for one rule | Trace the call chain and compare a direct function. | Remove needless forwarding if no required behavior is lost. |

### 8.1 Professional code review checklist for this lesson

Read requirements first, trace successful and failure paths, and inspect whether each component's responsibilities are coherent. Check the contract before implementation details. Verify that calculation and format changes are independent where intended; ensure exceptions, data shape and output semantics remain intact. Evaluate actual need for extension and reject speculative dependencies. Keep a small diff or before/after copy. Check that tests have not been deleted, weakened, over-mocked or made tautological. Verify results using independent values. If you use Git in the scratch repository after Module 08, inspect the local diff; no remote push is needed. Document why you accepted an abstraction and when you would remove it.

Example of actionable review feedback: “The proposed formatter rejects zero, but the input contract permits an empty report with total zero. Add an independently specified zero case; preserve that behavior in each formatter. Do not change the calculation to fit the formatter.” This identifies a concrete failure rather than merely declaring the code not SOLID.

### 8.2 AI-assisted coding discipline

Perform the first implementation and mutation test without AI. If you later ask an assistant to review your scratch code, provide only synthetic data and the original contract; do not allow it to redefine requirements, install packages, invoke external services or modify unrelated files. Treat its claims as hypotheses. Inspect the actual changes, check new APIs, rerun fixed tests, add at least one case of your own and manually explain every material edit. Review provenance before reusing external code; do not claim license compliance merely because a model generated it. An AI assistant saying “all tests passed” is not execution evidence. If it removes the failing empty-input test or replaces the oracle with the implementation, reject the patch. Full AI-assisted review workflows belong to Module 23 and the dedicated AI-assisted engineering discipline.

## 9. Independent practice — no complete solutions supplied

All tasks below are independent assessments for Lesson 16.01. Use the same local Python environment, safety limits and evidence protocol as Section 7.1. Each task uses a fresh scratch script or a separate copy of the guided workspace; no changes to curriculum source files, no new packages, no real data, no external actions. Run `python <your_script.py>` and `python -m unittest -v <your_test_module>` with the filenames you create. Define expected values before implementation. Retain original tests and compare actual output; optional local static checks must not conceal diagnostics. Stop and remediate rather than weakening an acceptance condition. The examples below are input/output requirements, not solutions. The hints are graduated; read only after an independent attempt.

### Exercise A — Compare cohesion and coupling (foundational)

**Problem and goal:** A small function accepts `tuple[int, ...]` of nonnegative token counts, calculates the total, prints it and returns it. A second caller needs the numeric total without printing. Design a more cohesive solution using no more abstractions than necessary.

**Requirements:** preserve numeric result and printed format `Tokens: <total>\n` for the first caller; enable the second caller to calculate without output; reject negative values with `ValueError` and non-built-in integers or non-tuple with `TypeError`. Empty input is valid. No output before validation. No files or network needed. Keep a baseline and a revised implementation in your scratch workspace, plus tests; use the module/function concepts already learned.

**Examples:** `(3, 7)` returns 10; first caller prints `Tokens: 10\n`, second prints nothing. `()` yields 0; `(2, -1)` raises `ValueError`; `(True,)` raises `TypeError`. Use `StringIO` to observe text if you choose a supplied stream, or capture stdout locally; state your choice. Compare change impact when the display text changes.

**Hints:** identify computation vs presentation; a return value can be reused; decide who owns the destination. **Deliverables and acceptance:** two implementations or preserved baseline plus refactor, dependency sketch, normal/empty/invalid tests, proof that the numeric-only call has no delivery effect, and a short SRP/KISS trade-off explanation. All specified cases must pass, and you must describe why a class hierarchy was or was not needed.

### Exercise B — Separate a genuinely shared rule (intermediate)

**Problem and goal:** Synthetic data imports and batch validation must obey the same minimum record count of 4. An unrelated monitoring-alert threshold is also 4 today, but has a different owner. Write functions for import acceptance, batch acceptance and alert activation; define their distinct meanings and share only the actual shared rule.

**Contract:** accept built-in nonnegative integer counts, reject `bool`/wrong types with `TypeError` and negatives with `ValueError`. Import and batch acceptance are true at or above the minimum; monitoring activates at or above its independently governed threshold. After the baseline is tested, change only the shared minimum to 5. At 4, import and batch should become false; alert stays true. At 5 all three are true. At 0 all false; negative values invalid. No hidden mutable global change during a call; choose named policy constants or explicit validated configuration.

**Hints:** ask whose rule it is; sharing a general validation function can be justified separately from sharing the business threshold. **Deliverables and acceptance:** implement baseline and controlled change, tests before/after, change note, and explanation of DRY vs false coupling. Do not change monitoring behavior to make tests pass; keep its independent oracle.

### Exercise C — Behavioral substitution and minimal interfaces (intermediate)

**Problem and goal:** Two trusted implementations of a `ScoreReader` operation return tuples of nonnegative built-in integers, including an empty tuple. A consumer computes the count of scores at least 5. Design the smallest useful read contract; one implementation can return a fixed tuple and the other can read supplied in-memory data. A reader may raise `OSError` on an operational failure; it must not return an invented empty result in that case.

**Examples:** `(2, 5, 9)` → 2; `()` → 0; `(5,)` → 1; invalid returned data (e.g. `(-1,)`, `(True,)` or a list) must be rejected by the consumer (`ValueError` for negative, `TypeError` for wrong representation). A deliberate third implementation rejects empty data with `ValueError`; demonstrate that this violates the reader contract with a shared valid-input case. A simulated operational error must propagate rather than becoming zero. Only trusted local code; no actual files, model or credentials.

**Hints:** write the contract before the protocol; implement reusable contract cases; do not mistake an allowed operational failure for rejecting a valid input. **Deliverables and acceptance:** interface, at least two conforming readers, consumer and shared contract tests, evidence of rejection of the intentional violating implementation, and a concise ISP/DIP/LSP comparison. No extra administrative methods. Explain whether a callable could replace the protocol.

### Exercise D — Extend a report without speculative infrastructure (advanced within scope)

**Problem and goal:** In your copy of the guided report, a user requests a third output format consisting of exactly `total,<number>\n`. Add it using the existing explicit callable boundary. Then decide whether a plugin registry is justified for just these three formats. Do not build one in this exercise.

**Requirements:** retain all original behavior and tests; for `"3,7"` with the new formatter expect return 10 and output `total,10\n`; empty input writes `total,0\n`; invalid input produces no write and no format call. Formatter errors and destination failures retain the existing policy. No change to `report_core.py` for this extension. No network, dynamic imports or external package.

**Hints:** compare the two existing formatter contracts; extend at the assembly/caller selection point; preserve the original test suite and add new independent tests. **Deliverables and acceptance:** new formatter, test cases, exact diff or comparison, evidence the core is unchanged, decision worksheet comparing direct branching, callable and hypothetical registry, and a no-AI explanation. A separate integration test is needed for the new path, even if core source did not change.

### Mini-project — Independent synthetic feature report (integrated)

This is a local practice task within the lesson, not a new curriculum project directory or the Module 16 capstone. Build a feature-count report for a synthetic ML workflow: accept a tuple of nonnegative feature counts, compute total and number of items, deliver a text summary, and then introduce a second format only after the baseline is tested. Keep no more components than the real variation requires. Contract: `(2, 4, 0)` → `(6, 3)` and text `total=6; count=3\n`; `()` → `(0, 0)` and corresponding text; invalid negative counts raise `ValueError`, non-int/`bool` or non-tuple raise `TypeError`; no write before validation; a failing destination raises `OSError` without retry. JSON format contains numeric `total` and `count` keys and newline. No actual model training, remote APIs, real datasets or file overwrites. Document contracts and trust assumptions. Test original and new cases, intentionally mutate a boundary condition, restore and retest. Compare direct solution and composed functions using evidence of change. **Acceptance:** all specified cases, unchanged original default behavior, independent arithmetic oracle, justified design, safe failure behavior and technical defense without AI. Keep code, tests, observed logs and a brief decision note in the temporary workspace.

## 10. Industry transfer and curriculum handoff

| Domain | Example of applying this lesson | Caveat |
|---|---|---|
| Software and backend engineering | A pricing rule independent of HTTP presentation and storage; narrow client contract | Network reliability and transactions require later system design. |
| Data engineering | Validation and transformation rules reusable across ingestion adapters | Large-data resource management and schema evolution need separate verification. |
| ML engineering | Training and inference share a fitted preprocessing policy or its artifact contract | Do not fit scaling separately on evaluation data; shared code alone does not prevent data leakage or training-serving skew. |
| MLOps / DevOps | Build or validation logic independent of deployment environment; explicit artifact metadata | Package release, CI permissions and observability belong to later modules. |
| Generative AI engineering | A normalized response contract for required model capabilities | Providers differ in token accounting, error behavior, safety limits and structured outputs; identical signatures do not guarantee interchangeable semantics. |
| Agent engineering | A small task interface and trusted tool dispatch | An interface or registry is not a security sandbox; authorization and untrusted-tool isolation require dedicated engineering. |
| AI infrastructure | Independent cost-accounting rule and reporting output | GPU performance and cost claims must be measured on actual workloads; this lesson does not optimize inference. |

Apply the same analysis to stage projects: separate ledger arithmetic from storage in `01-personal-expense-ledger-cli/`, parsing from reporting in `02-log-investigation-and-reliability-cli/`, validation from I/O in `03-data-quality-and-transformation-pipeline/`, independent rule policies in `04-rule-based-risk-review-engine/`, and service responsibilities in `05-inventory-management-system/`. Reuse focused contracts in `06-reusable-python-validation-library/`; defer concurrency and streaming mechanics for projects 07 and 08 to their owners. The main integration target of Module 16 is `09-plugin-based-task-execution-engine/`, with a later explicit task extension requirement; use these design principles to justify the simplest working dispatch before learning registries. `10-production-python-application/` integrates the category with broader quality and production verification. These are future applications, not completed project evidence.

## 11. Assessment and mastery verification

### 11.1 Closed-book questions

Answer in your own words and support each answer with a concrete example, counterexample or test evidence. Do not look up solutions until you have attempted them.

1. Why can correct code be expensive to change? Give two independently changing responsibilities.
2. Compare coupling and cohesion. Can a highly cohesive module still be tightly coupled?
3. Why is SRP not equivalent to one method per class?
4. What does OCP actually preserve, and what can still change when adding behavior?
5. Provide a same-signature implementation that violates LSP. Which contract condition fails?
6. How do ISP and DIP differ? Give a case where both help and a case where neither requires a new interface.
7. Distinguish DIP from dependency injection. Can a function parameter be sufficient?
8. Explain why two identical numeric thresholds might not be the same knowledge.
9. Give a KISS example where adding a validation step is appropriate.
10. Give an example of a YAGNI mistake and a known requirement that must not be postponed.
11. Trace the report pipeline for invalid input and for an operational destination failure. Why is returning zero not safe recovery in the latter case?
12. Explain why the refactored version may use more memory than the combined version. Does this prove which is better for a particular workload?
13. What is the difference between behavior-preserving refactoring and adding a JSON format?
14. How do you distinguish a passing test suite from independent mastery and production readiness?
15. A coding assistant removes a failing test and announces success. What evidence would you request and what would you do?

### 11.2 Evidence and self-assessment

Use your approved completion-evidence and testing templates if available. Record the following in your private learning notes; do not fabricate results.

| Evidence item | Required record |
|---|---|
| Environment | Python exact version/implementation, OS, working directory, dependencies (standard library only), optional tool versions if used. |
| Contract | Inputs, outputs, errors, allowed effects, assumptions and change requirement. |
| Baseline and refactor | Original and revised source identifiers or local commits, conceptual dependency sketches, actual comparison. |
| Test plan | Independent expected values, normal/boundary/invalid/failure cases. |
| Execution | Exact commands, actual stdout or diagnostics, exit status, deviations from expected output. |
| Defect-detection check | Deliberate mutation, observed failing tests, restored source, observed passing suite. |
| Independent work | Your exercises, mini-project, additional test, no-AI modification and technical explanation. |
| Decision | Alternatives, costs, security and resource constraints, reconsideration trigger. |
| Limitations | Unrun checks, unresolved failures, compatibility not tested, remediation. |

A proposed lesson-level self-check (not an official stage grading policy) uses the following weights: correctness and failure handling 25, architecture and reasoning 25, testing and debugging 20, independent technical defense 20, safe reproducible documentation 10. Award points only for actual evidence. As a practice threshold aim for at least 80/100, with every critical contract and safety case passing. Missing essential evidence, unresolved correctness/security defects, weakened tests, unauthorized operations, or inability to explain the implementation are vetoes regardless of score. Mark evidence `Pass`, `Fail`, `Not run` or `Not applicable` with rationale. Revisit the relevant section and retest any deficiency.

**Mastery gate:** you can identify and justify design changes without pattern memorization; independently implement Exercise D's extension or a fresh comparable variation without editing computation; show that a deliberately wrong implementation fails a meaningful test; and explain a case where the direct implementation is preferable. Do not mark mastery from reading or running copied code alone. Re-attempt a fresh variant after a delay and explain it without AI. The module-wide completion gate additionally requires its task-runner project and later topics; passing this lesson is not completing Module 16.

## 12. Key takeaways and next topic

- Design is about satisfying requirements while controlling the cost and risk of change.
- Aim for related responsibilities together and explicit, appropriate dependencies between components.
- SOLID guides reasoning about change, contracts and interfaces; DRY targets duplicated knowledge; KISS limits needless complexity; YAGNI defers speculative capability.
- Apply principles proportionately. Use behavior, independent tests and change evidence to justify abstractions.
- Preserve original contracts during refactoring; test intentional feature extensions separately. Do not confuse annotations or a local test pass with semantic or production guarantees.

Next lesson: [`02-separation-of-concerns-and-dependency-direction.md`](02-separation-of-concerns-and-dependency-direction.md). It will distinguish source dependencies from runtime collaboration and make architectural direction explicit. Continue only after the independent evidence and prerequisite checks are satisfactory. The link is a curriculum navigation target and may not exist yet.
