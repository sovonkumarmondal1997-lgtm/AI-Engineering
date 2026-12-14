# Refactoring Catalogue

> **Discipline:** 02-Python Programming & DSA/  
> **Stage:** 01-Programming & Computational Thinking/  
> **Category:** C04-Software Design, Architecture and Package Engineering/  
> **Module:** 23-Code-Reading-Refactoring-and-Code-Review/  
> **Subcategory:** SC02-Legacy-Code-Testing-Refactoring-and-Technical-Debt/  
> **Lesson:** 03 — category position 65/77; module position 05/17  
> **Teaching baseline:** CPython 3.13; Git 2.x; pytest 9.0.x. Core application code uses the standard library.  
> **Method:** Establish behavior → select a transformation → make a small change → verify → commit → repeat. Independent work is closed-AI.

## 1. Purpose, prerequisites and learning outcomes

You have inherited a purchase-reporting script. It works for existing callers, but parsing a CSV, applying business rules, reading configuration and producing a report are mixed together. Adding another report format would require editing the same function. The team wants a maintainable design, but downstream jobs still depend on the output and error behavior. How can you improve the code without accidentally changing those contracts?

This lesson turns the characterization evidence from [File 02](02-characterization-tests-for-legacy-code.md) into a controlled sequence of structural changes. It builds on Modules 08 (packages/imports/Git), 09 (testing/debugging), 16 (design principles, APIs, boundaries), 17 (secure programming) and 22 (distribution), and the code-reading and Git investigation files in SC01. It prepares you to assess debt in File 04, review changes in File 05, and deliver the module's legacy-code project. It does not re-teach design patterns or advanced testing from scratch.

After completing it, you should be able to:

- Distinguish behavior-preserving restructuring from a feature, defect fix, incompatible migration or performance change.
- Choose an appropriate named refactoring from a catalogue and justify not using one when unnecessary.
- Apply rename, extract, inline, move, guard clause, deduplication, parameter introduction, dependency injection, composition and package reorganization safely.
- Preserve callable signatures, return types, exceptions, ordering, state mutations and external effects where those belong to the contract.
- Establish an independent baseline, detect a deliberate regression, protect test fixtures, review each diff, and revert a change in a disposable Git repository.
- Explain how to stage an API or architectural migration when not all callers can change simultaneously.
- Independently implement and defend a series of small refactorings with evidence and trade-offs.

### 1.1 Prerequisite diagnostic

Before continuing, do these without AI. If any answer is uncertain, revise the indicated topic first.

| Check | Expected competence | Remediation |
|---|---|---|
| Predict `total([2, 3])` and `total([])` | 5 and 0; trace accumulator | C01 Module 04 and 05 |
| Explain `amount * 85 // 100` for 101 and -1 | 85 and -1; floor division, not truncation | C01 Module 02 |
| Trace CLI entry to `report()` | Identify source, output and exit status | Module 07, 08, SC01 File 01 |
| Explain an import versus runtime call | Separate dependency graph from call graph | Module 08, 16 |
| Explain why `pytest.mark.xfail(strict=True)` is not a pass on a requirement | Known expected failure; unexpected pass fails the suite | File 02, Module 09 |
| Show a small Git diff and inspect the staged diff | Working tree, index, commit identity | Module 08, SC01 File 06 |
| Explain a protocol, class composition and dependency injection | Replace a collaborator without hidden global construction | Modules 10–11, 16 |

Progression: Sections 2–4 build the vocabulary and small transformation techniques; Sections 5–7 cover boundaries and difficult cases; Section 8 is the guided local lab; Sections 9–12 cover verification, scaling, applications and independent work; Sections 13–14 assess mastery. The appendix reproduces the prior lab's original fixture for a fresh workspace. Budget one or two focused sessions for the core and additional independent practice; do not use time spent as proof of mastery.

## 2. What refactoring means

Refactoring improves the internal organization of existing software while preserving the observable behavior that consumers rely on. The important word is *preserving*. A new implementation can have a different function layout, different private variables or additional internal classes. The agreed external contract must remain intact.

A refactoring catalogue is a vocabulary of repeatable transformations. Names such as Extract Function describe a concrete mechanical operation, not a requirement to use every technique. A design principle explains a goal; a refactoring is a path from the current implementation to a different structure. A pattern can be a destination when there is a real problem, but adding a pattern is not automatically progress.

| Term | Meaning in this lesson |
|---|---|
| Observable behavior | Outputs, exceptions, state changes and externally visible effects within the defined scope |
| Contract | Agreed conditions, results, failure behavior and compatibility obligations |
| Characterization test | Test recording what the existing program does, including documented discrepancies |
| Seam | Location where a collaborator can be substituted or observed |
| Refactoring step | One coherent structural transformation, followed by verification |
| Regression | Unwanted change to behavior or another agreed property |
| Change surface | Files, callers, data and contracts potentially affected by an edit |
| Blast radius | Possible consequences if a change is wrong |
| Parallel change | Add new interface, move callers gradually, retire old interface only after policy permits |
| Codemod | Automated source transformation applied according to explicit rules |

### 2.1 Classify the work before editing

| Proposed change | Classification | Evidence required |
|---|---|---|
| Rename a private local `x` to `running_total` | Refactor, unless names are observable in this context | Same values, no new side effects |
| Extract existing row validation without changing messages/order | Refactor candidate | Same success and malformed-row behavior |
| Reject a previously accepted negative purchase | Bug fix if approved by requirement | Requirement regression tests and changed baseline reviewed |
| Add a new tier discount | Feature | New acceptance criteria and existing contracts |
| Replace JSON with a different output schema | Behavior-changing redesign | Migration plan and consumer verification |
| Replace eager results with a generator | Potential contract change | Type, timing, errors, repeatability, memory requirements |
| Change float calculation order to reduce error | Numeric behavior change unless agreed tolerance allows it | Numerical oracle and explicit acceptance |
| Rename a public keyword and delete the old keyword | Incompatible API change | Deprecation and migration plan |

The label in a pull request does not determine the classification. Review the actual observable effects. The same commit might contain structural work and a bug fix; split them unless there is an explicit reason and separate evidence for each. Never hide a new behavior in a cleanup.

### 2.2 What counts as behavior?

A caller may observe more than the returned value. For the purchase CLI, an exit code of 2, stderr diagnostic, lack of stdout on error and unchanged input bytes all matter. At a Python API boundary, a caller may rely on keyword parameter names, integer type, exception class, ordering, mutation or object identity. In libraries, an import path can be a contract. In performance-sensitive code, an agreed upper latency or resource budget is a contract, not just a stylistic concern.

```text
                     agreed contract
caller --> inputs --> [ old implementation ] --> result / error / effects
                            |
                    structural changes
                            v
caller --> inputs --> [ new implementation ] --> equivalent observations
```

Equivalence is always scoped. A stack frame's local names or exact traceback line numbers normally are not stable public contracts; an introspection/debugging API or serialized object may be different. Do not silently narrow a contract because tests are weak. Ask owners about unknown commitments. A finite test suite cannot prove equivalence for arbitrary objects, scheduling or environments. It is strong evidence only for covered cases, with reasoning for the untested scope.

### 2.3 The five working rules

1. Reproduce and pin a trusted baseline. Record requirements separately from observed defects; do not adopt defects as desired behavior.
2. Identify the smallest useful transformation and write its intended invariants before editing.
3. Make one coherent change; do not clean up unrelated code, change dependencies or regenerate snapshots to make it pass.
4. Run relevant tests, then the full applicable suite, examine expected failures, inspect the diff, and run existing quality checks. If a test unexpectedly fails, stop and investigate.
5. Commit a reviewable step and repeat; rehearse recovery locally. Keep independently established expected values and test IDs stable.

A test-protected refactor is not the same as a test-free rewrite followed by testing. Tests after the rewrite cannot independently reconstruct all the lost observations. If a code change is too difficult to test, use a narrow seam or a controlled outside-in characterization first. Do not work around a failed test by weakening it.

## 3. Basic catalogue — local transformations

The following independent Python specimens use small, explicitly limited input domains. Save each full example in its own scratch file and execute `python example.py`; assertions should pass (no output is expected). They are teaching probes, not production libraries. Run without `-O` so assertions remain enabled. Before execution, write down normal, boundary and failure behavior; afterwards explain why an equivalent-looking change could fail outside the stated domain.

### 3.1 Rename Variable, Function and Class

Rename a local when its current name conceals intent. Scope-aware tooling can change the binding and its references, but blind search-and-replace may touch unrelated identifiers, strings or config keys. Renaming a public function, class, module or keyword is not automatically safe. Pickle, entry-point metadata, plugin names, documentation and reflective callers can refer to old names as strings. Search all relevant call sites and inspect packaging metadata. If external users exist, keep a compatibility entry point and plan migration (Section 6).

### 3.2 Extract Function and Inline Function

Extract a cohesive calculation that has identifiable inputs and a result. Use explicit arguments rather than hidden free variables. The caller owns orchestration; the extracted function owns one computation. Extraction can change variable binding, exception propagation and the lifetime of resources if you move operations outside their original context. Do not extract just because a line count threshold was reached. Inline a private forwarding function when the abstraction has no independent responsibility and no callers need its contract. Inlining a public wrapper can delete an API or seam.

```python
# example: rename, extract, inline (integer cents, finite list of integers)
def invoice_before(items):
    t = 0
    for x in items:
        t += x
    return t * 85 // 100


def subtotal(items):
    running_total = 0
    for amount in items:
        running_total += amount
    return running_total


def invoice_after(items):
    return subtotal(items) * 85 // 100


for values, expected in [([], 0), ([101], 85), ([50, 50], 85), ([-1], -1)]:
    before = values.copy()
    assert invoice_before(values) == invoice_after(values) == expected
    assert values == before

# A trivial private wrapper can be inlined at its only caller.
def _double(value):
    return value * 2


def original(value):
    return _double(value) + 1


def simplified(value):
    return value * 2 + 1


assert original(-2) == simplified(-2) == -3
```

The `subtotal` extraction preserves the accumulation order and applies rounding once at the end. Applying a discount to each item and then adding is not equivalent: `50 * 85 // 100 + 50 * 85 // 100` is 84, while `(50 + 50) * 85 // 100` is 85. The example restricts values to integers; replacing accumulation with `sum` or changing numeric types warrants separate examination of error types, rounding and supported types.

### 3.3 Extract Variable, Inline Variable, Split Variable, Replace Temp with Query

Give an intermediate expression a name when it explains a business rule. Conversely, a temporary used once may add unnecessary indirection. Preserve when and how often a calculation happens. Splitting a variable that first represents a count and later a price removes a misleading dual role. Replacing a temporary with a query is safe only if reevaluating the expression is acceptable; calling a clock twice or running a database query again can change behavior or cost.

```python
# example: introduce explaining variables and a named policy constant
GOLD_PERCENT = 85


def before(amount, tier):
    return amount * 85 // 100 if tier == "gold" else amount


def after(amount, tier):
    is_gold = tier == "gold"
    if is_gold:
        discounted_amount = amount * GOLD_PERCENT // 100
        return discounted_amount
    return amount


for amount, tier, expected in [(101, "gold", 85), (0, "gold", 0),
                               (-1, "gold", -1), (101, "unknown", 101)]:
    assert before(amount, tier) == after(amount, tier) == expected
```

The constant represents a percentage *retained*, not the discount percentage. Naming it `DISCOUNT_RATE = 85` could mislead a future maintainer. A constant is a module binding, not an enforced immutable value. If users legitimately mutate a configuration value, preserve that policy. A private constant communicates intended ownership but does not enforce it. An enum can be useful for a closed domain, yet replacing strings with enum objects at a public interface changes accepted types, equality, serialization and errors unless adapted.

### 3.4 Change Function Declaration and Introduce Parameter Object

Group parameters when they form a coherent concept and repeatedly travel together. Do not make an unrelated collection of arguments into a class. A new internal parameter object can improve readability; keep the original callable as a wrapper until all consumers migrate. Frozen dataclasses prevent ordinary field assignment, not deep mutation of their contained objects. Do not treat the generated constructor, equality or repr as a drop-in replacement for arbitrary legacy classes.

```python
from dataclasses import dataclass


@dataclass(frozen=True)
class ReportOptions:
    label: str
    include_count: bool


def report_before(values, label, include_count):
    result = {"label": label, "total": sum(values)}
    if include_count:
        result["count"] = len(values)
    return result


def build_report(values, options: ReportOptions):
    result = {"label": options.label, "total": sum(values)}
    if options.include_count:
        result["count"] = len(values)
    return result


def report_after(values, label, include_count):
    return build_report(values, ReportOptions(label, include_count))


assert report_before([1, 2], "day", True) == report_after(
    [1, 2], label="day", include_count=True
) == {"label": "day", "total": 3, "count": 2}
assert report_after([], "day", False) == {"label": "day", "total": 0}
```

The old interface is intentionally preserved by a wrapper with the same parameter list. In a real migration keep the original *function name* too; `before`/`after` names here only distinguish teaching versions. The example assumes ordinary finite integer lists, text labels and boolean flags. No additional runtime validation is introduced. Adding validation or coercion is a new rule. When converting dictionaries to dataclasses, preserve schema at boundaries using explicit adapters; `asdict` recursively converts nested dataclasses and may copy values, so it is not a generic drop-in serializer.

### 3.5 Remove Dead Code

Remove unused internal code only after verifying that it has no relevant callers or side effects. A search is a starting point, not proof: framework registration, reflection, imported side effects, optional plugins and rarely used compatibility paths may escape textual search and coverage. Check supported configurations, public exports, tests and history. Separate removal of deprecated public API as an explicitly reviewed compatibility change. Do not remove tests just because they cover rare branches.

## 4. Simplify decision logic and duplication

### 4.1 Guard clauses and conditional decomposition

A guard clause handles a boundary or special case early, allowing the primary flow to remain clear. Preserve priority when predicates overlap. `and` and `or` short-circuit; consolidating or reordering conditions may change which expressions are evaluated. A guard that returns before required cleanup is not equivalent to a nested block that performed cleanup. Keep `try/finally` or context-manager semantics intact.

```python
# example: guard clauses (integer amount and str tier)
def fee_before(amount, tier):
    if amount >= 0:
        if tier == "gold":
            return 0
        else:
            return 5
    else:
        raise ValueError("negative amount")


def fee_after(amount, tier):
    if not (amount >= 0):
        raise ValueError("negative amount")
    if tier == "gold":
        return 0
    return 5


for amount, tier, expected in [(0, "gold", 0), (0, "standard", 5), (7, "other", 5)]:
    assert fee_before(amount, tier) == fee_after(amount, tier) == expected
for func in (fee_before, fee_after):
    try:
        func(-1, "gold")
    except ValueError as exc:
        assert str(exc) == "negative amount"
    else:
        raise AssertionError("missing boundary failure")
```

Notice `not (amount >= 0)` rather than `amount < 0`. They agree for integers, but not necessarily for NaN or objects with customized comparisons. Preserving the predicate can be safer than assuming algebraic equivalence. Conditional decomposition uses meaningful private predicates or helper functions to express rules. Consolidation combines repeated outcomes only after verifying evaluation effects and precedence.

### 4.2 Replace Conditional with Dispatch Table or Polymorphism

A dispatch table maps a known selector to a callable. It is helpful when there are several independent operations with a common call shape. A plain conditional can be clearer for two cases, overlapping ranges or ordered validation. A `match` statement may express structural patterns, not merely equality. Polymorphism can be appropriate when an object owns state and a stable interface; avoid creating subclasses just to hold one small function.

```python
# example: dispatch for known string operations

def transform_before(operation, value):
    if operation == "double":
        return value * 2
    if operation == "increment":
        return value + 1
    raise ValueError("unsupported operation")


def _double(value):
    return value * 2


def _increment(value):
    return value + 1


_OPERATIONS = {"double": _double, "increment": _increment}


def transform_after(operation, value):
    # Limit the catch to lookup; do not translate errors from the callable.
    try:
        handler = _OPERATIONS[operation]
    except KeyError:
        raise ValueError("unsupported operation") from None
    return handler(value)


for op, val, expected in [("double", 2, 4), ("increment", -1, 0)]:
    assert transform_before(op, val) == transform_after(op, val) == expected
for func in (transform_before, transform_after):
    try:
        func("missing", 2)
    except ValueError as exc:
        assert str(exc) == "unsupported operation"
    else:
        raise AssertionError("unknown operation was accepted")
```

The domain is string selectors and integer values. An unhashable selector such as a list follows comparisons in the old version but raises `TypeError` during dictionary lookup in the new one. If arbitrary objects are part of the supported interface, this dispatch is **not** behavior-preserving. The table also captures callable bindings at initialization; a later monkeypatch of `_double` does not automatically replace the stored entry. Do not dispatch via `eval`, arbitrary imports, or untrusted attribute names. The allowlisted table controls selection, not the permissions of the selected code.

### 4.3 Reduce duplicated knowledge, not every identical line

Two repeated formulas may represent one policy or two different policies that happen to be numerically equal today. Extract the former when all callers should change together. For the latter, keep separate functions if the policies can diverge. Before consolidating, compare units, validation, exception behavior, default values and rounding point. Avoid a single helper with many boolean flags and branching just to make the lines look similar.

### 4.4 Introduce Special Case and assertion awareness

A Null Object or special-case object can remove repeated missing-collaborator checks when its behavior is intentionally equivalent. For example, a no-op audit sink might replace an absent optional logger if the old code truly performed no operation. It cannot substitute for a required authorization check. `None` identity and truthiness can be observed; replacement is not automatic. Assertions document internal invariants in tests and debugging, but adding a new `assert` to a formerly accepting function can change runtime behavior and assertions may be removed with optimization. Validate external input explicitly, and classify new validation as a behavior change.

## 5. Intermediate catalogue — responsibilities, data and dependencies

### 5.1 Move Function/Method, Extract Class, Inline Class

Move logic toward the data and responsibility it actually belongs to. For example, parsing belongs at an input boundary and discount arithmetic belongs to the domain, while formatting JSON belongs at the output boundary. First extract a pure function, then move it, then maintain an adapter for existing imports. A move should not create an import cycle. Extract a class when methods share cohesive state or lifecycle, not when a function suffices. Inline a redundant internal class if its only purpose is forwarding and no lifecycle, identity or extension contract is lost.

```python
# example: Extract Class with delegation, ordinary integer inputs
class AccountBefore:
    def __init__(self, limit):
        self.limit = limit

    def can_spend(self, amount):
        return 0 <= amount <= self.limit


class _SpendPolicy:
    def can_spend(self, amount, limit):
        return 0 <= amount <= limit


class AccountAfter:
    def __init__(self, limit):
        self.limit = limit
        self._policy = _SpendPolicy()

    def can_spend(self, amount):
        return self._policy.can_spend(amount, self.limit)


for cls in (AccountBefore, AccountAfter):
    account = cls(10)
    assert account.can_spend(10) is True
    assert account.can_spend(11) is False
    assert account.can_spend(-1) is False
    account.limit = 20
    assert account.can_spend(11) is True
```

The policy receives the current limit at call time, so changing `account.limit` still works. Copying the limit into the new policy once in `__init__` could introduce stale state. This is a narrow method contract demonstration; class identity, pickling, instance dictionary and reflection are not preserved by this example. For one comparison, a new class is probably not worth the extra indirection; a function is simpler. A real class extraction needs evidence that independent state or rules justify it.

Hide Delegate exposes a meaningful method instead of making a caller know several internal objects. Remove Middle Man does the inverse when forwarding is unnecessary. Which is better depends on whether the interface stabilizes a useful boundary or merely adds another hop. Do not make a chain of wrappers solely to look layered.

### 5.2 Organize data without changing its meaning

| Refactoring | Example and reason | What must be checked |
|---|---|---|
| Encapsulate Record | Put report access behind methods rather than scatter key strings | Missing keys, mapping access, serialization |
| Encapsulate Collection | Provide operations instead of direct internal list writes | Aliasing, identity, mutation rights and order |
| Replace Primitive with Object | Represent amount plus currency with a value object | Accepted values, equality, units, rounding and conversions |
| Replace Dict with Dataclass/TypedDict | Explicit schema; dataclass is runtime object, TypedDict is typing construct for dictionaries | Keys, type, unknown fields, JSON shape, defaults |
| Change Value to Reference | Share an entity that must track one identity | Mutability, lifecycle, concurrency |
| Change Reference to Value | Represent a stable immutable snapshot | Copying, equality, hashability and alias behavior |

Returning a shallow copy of a list prevents some external list mutations from affecting the original, but that is a change if callers used that shared list intentionally. Adding `frozen=True`, replacing `==` with `is`, or making an object hashable is similarly not automatic cleanup. Introduce an internal representation behind a compatibility adapter before changing a public schema.

### 5.3 Replace hidden dependency with explicit dependency

A function that reads time or environment on its own hides an input. Pass a collaborator at the boundary while preserving the default behavior and timing. Do not bind a mutable global or callable at definition time if callers currently expect the latest binding. Use `None` as a private sentinel only if it was not already a valid collaborator.

```python
# example: narrow seam without changing default lookup timing

def current_label():
    return "default"


def before(value):
    return {"label": current_label(), "value": value}


def _render(value, read_label):
    return {"label": read_label(), "value": value}


def after(value):
    return _render(value, current_label)


assert before(2) == after(2) == {"label": "default", "value": 2}
current_label = lambda: "changed"
assert before(2) == after(2) == {"label": "changed", "value": 2}
assert _render(2, lambda: "test") == {"label": "test", "value": 2}
```

Both paths fetch the current global function when called. Passing a callable, rather than eagerly invoking all collaborators, helps preserve effect order. In more complicated code one collaborator may alter the binding of another; a snapshot of all callable references taken at the start can change behavior. Identify the actual seam contract before deciding which dependencies to inject. A default like `def after(value, read_label=current_label)` binds the original function object when the definition executes and differs if rebinding is part of the contract.

### 5.4 Separate computation from side effects

Keep domain operations testable without real files, networks or databases. Move parsing, clock acquisition, persistence and printing to appropriate adapters; preserve the boundary's current policy for ordering, failure and cleanup. A simple application can use ordinary functions. `with` is useful for resource ownership but replacing manual close logic is not automatically equivalent if the old code leaked resources, suppressed exceptions or performed different cleanup on failure. Treat leak fixes as separate changes if externally visible.

```text
         runtime calls                       source dependencies
CLI --> input adapter --> data                cli.py --> adapter.py
   \--> domain rule --> result                cli.py --> domain.py
   \--> output adapter --> stdout            adapter.py --> domain types (if needed)
                                              domain.py -X-> CLI / external services
```

There are two distinct diagrams. The call graph describes a particular execution; the import graph describes which source modules know about others. Injected collaborators may reverse runtime call direction without reversing source dependency direction. Avoid a domain module importing the CLI merely to reuse a constant. Put genuinely shared stable definitions at a lower boundary, not in a catch-all `utils.py`.

### 5.5 Simplify inheritance with composition

Inheritance describes a subtype relationship with behavioral obligations. Composition gives an object a collaborator that performs a responsibility. If subclassing exists only to reuse implementation, delegation can often reduce coupling. Preserve public class names and externally required subtype relationships until all consumers have migrated; changing `isinstance`, MRO, `super()`, pickling or framework hooks can be incompatible.

```python
# example: Replace Superclass with Delegate, method-level contract only
class ScalingMixin:
    def scale(self, value):
        return value * 2


class OldScorer(ScalingMixin):
    def score(self, value):
        return self.scale(value) + 1


class NewScorer:
    def __init__(self):
        self._scaler = ScalingMixin()

    def scale(self, value):
        return self._scaler.scale(value)

    def score(self, value):
        return self.scale(value) + 1


for cls in (OldScorer, NewScorer):
    assert cls().score(3) == 7
    assert cls().scale(-1) == -2
assert isinstance(OldScorer(), ScalingMixin)
assert not isinstance(NewScorer(), ScalingMixin)
```

The last two assertions demonstrate the limit: this is a structural improvement only within a method-level contract; if subtype identity is public, it is a behavior change. Pull Up Method/Field consolidates genuinely common behavior into a parent. Push Down Method/Field restricts specialized behavior to the relevant subclasses. Collapse Hierarchy removes a redundant level; Extract Superclass factors a proven common contract; Replace Subclass with Delegate separates variation into a collaborator. Every one requires testing substitutability, overrides, construction and lifecycle. Do not refactor inheritance simply because composition is often preferable.

## 6. API and package refactoring

### 6.1 Parallel change: expand → migrate → contract

A published interface can have consumers outside your repository. Suppose `calculate(values, d)` needs a clearer keyword `discount_percent`. Changing the parameter name in place breaks calls like `calculate(values, d=15)`. A safe migration adds a new entry point, keeps a wrapper for the old one, migrates internal callers first, communicates a deprecation according to the project's policy, and removes the old interface only in an authorized compatibility change. The removal is not a pure refactor for old callers.

```python
# example: expand phase (ordinary integer inputs)
def calculate(values, d):
    return calculate_total(values, discount_percent=d)


def calculate_total(values, *, discount_percent):
    return sum(values) * (100 - discount_percent) // 100


assert calculate([100], 15) == 85
assert calculate([100], d=15) == 85
assert calculate_total([100], discount_percent=15) == 85
assert calculate([], 15) == 0
```

This illustration assumes the previous implementation performed the same integer calculation. Existing callers can use positional or keyword arguments with `calculate`; the new API deliberately makes its parameter keyword-only (the bare `*`). Maintain both tests during migration, including import paths, keyword calls and error behavior. Search for dynamic references, documentation, console entry points and external integrations. Decide whether warnings are appropriate; emitting a new warning is itself observable and may fail consumers that promote warnings to errors. Module 16 owns the complete compatibility policy.

```text
Release A                 Release B                   Release C (authorized)
old API --> implementation   old API --> wrapper      old API removed only
                              new API --> impl          when policy permits
                              migrate clients           new API --> impl
```

If the old API is used only privately and all calls are statically known, one mechanical change of declaration and all call sites may suffice. Do not add a migration framework for a private function. Conversely, a public class rename may need an alias or wrapper and special attention to object identity and serialization. Neither approach guarantees preservation of every introspection property.

### 6.2 Additional interface transformations

| Technique | Use when | Contract trap |
|---|---|---|
| Separate Query from Modifier | Caller needs a result without a state change | Splitting a combined operation may change atomicity or duplicate work |
| Parameterize Function | Functions implement one rule with different values | Distinct policies may incorrectly become one |
| Remove Flag Argument | Boolean flag selects very different responsibilities | Preserve old wrapper and default; do not remove accepted keyword abruptly |
| Preserve Whole Object | Several values repeatedly extracted from the same stable object | May couple a domain function to a large mutable object |
| Replace Parameter with Query | Value is already available from a stable collaborator | Repeated queries can change cost, snapshot and time |
| Replace Constructor with Factory Function | Need controlled construction or implementation selection | Existing type identity, subclassing or constructor contracts may break |
| Replace Function with Command | Operation needs explicit state, queued execution or an operation object | Reuse, lifetime, error and execution timing must be specified |

An API refactor should reduce cognitive load for consumers, not just move complexity into their code. Prefer ordinary parameters before factories or command objects. If two operations must happen atomically, do not split them into independent public calls without a transaction contract.

### 6.3 Improve package organization safely

A move of `legacy.total` into `purchase_core/totals.py` may make a small arithmetic operation reusable. Keep `legacy.total` as a wrapper, and let the CLI continue resolving that name. Preserve the original distribution and command metadata if consumers depend on them. In a real `src/` layout, build and install the package in a fresh environment as learned in Module 22; test from outside the checkout so a local source tree does not hide missing packaged files. Our guided lab is deliberately a flat, local-only fixture and does not claim distribution verification.

Check imports of both old and new paths, `__init__.py` exports, tests that patch the old lookup location, entry-point target strings, and relative file paths. A relocation can break package-relative resource access, config discovery or script invocation. Keep dependency direction acyclic. Do not patch `sys.path` to hide an incorrectly installed package. Move stable types shared by two components into a suitable lower-level module instead of making them import each other. Use `git mv` for a straightforward tracked move if appropriate; Git records snapshots, not a permanent rename relation, and later history tools may infer moves from similarity.

## 7. Behavior traps — think like a reviewer

A change can be syntactically correct, pass linting and still violate a contract. Work through this table before changing a performance-sensitive, data-intensive or dynamically typed Python component.

| Proposed simplification | Counterexample | Verification or safer alternative |
|---|---|---|
| Rearrange arithmetic | Floats are not associative; `(1e16 + -1e16) + 1.0` differs from `1e16 + (-1e16 + 1.0)` | Test order, tolerances and numeric types; preserve operation sequence unless change approved |
| Replace per-item rounding with aggregate rounding | Two 50-cent items discounted to 42 each versus aggregate 85 | Keep rounding point; document policy |
| Replace list with set | Duplicates lost; order no longer a sequence contract | Check multiplicity/order/hashability |
| Convert list comprehension into generator | Iteration is lazy; errors and resource access may occur later; generator is one-shot | Preserve return type/evaluation timing; measure memory if changing deliberately |
| Replace explicit loop with `sum` | Non-integer types can have different support and accumulation semantics; Python float summation implementation may vary by version | Limit scope; verify numeric and error contracts |
| Replace `if a and b()` with precomputed `b()` | `b()` can be called when `a` is false | Verify short-circuit and side effects |
| Use `x or default` instead of `x is None` | Zero/empty strings become defaults | Test falsy-but-valid values |
| Cache a repeated query | Clock, DB result or mutable state may change | Preserve lookup count/timing; approve caching semantics |
| Remove a broad exception handler | Different propagation, output or cleanup | Test both expected and unexpected errors; fix handler as separate policy change |
| Rename a keyword, import path or serialization key | Existing callers fail | Parallel change; versioned consumer tests |
| Replace mutable default with `None` | Shared state may disappear (often a bug fix) | Characterize current state; approve fix separately |
| Replace manual resource close with context manager | Cleanup on exceptions changes; context may suppress exceptions | Compare resource ownership and failure policy |
| Merge two classes into one | Identity, subclass checks, overrides, pickle behavior differ | Verify public type contract and migration |
| Inline or move logging | Operational signals change; a failure may no longer emit an alert | Preserve order, message policy, redaction and relevant events |

### 7.1 Verify non-equivalence explicitly

```python
# example: intentional counterexamples, all assertions should pass
assert (1e16 + -1e16) + 1.0 != 1e16 + (-1e16 + 1.0)
assert (50 * 85 // 100) * 2 != (100 * 85 // 100)
zero = 0
assert (zero or 5) == 5
assert (zero if zero is not None else 5) == 0

calls = []


def effect():
    calls.append("called")
    return True


assert (False and effect()) is False
assert calls == []
value = effect()
assert (False and value) is False
assert calls == ["called"]


def eager():
    return [int(v) for v in ["1", "bad"]]


def lazy():
    return (int(v) for v in ["1", "bad"])


try:
    eager()
except ValueError:
    pass
else:
    raise AssertionError("eager conversion should fail")
iterator = lazy()
assert next(iterator) == 1
try:
    next(iterator)
except ValueError:
    pass
else:
    raise AssertionError("lazy conversion should eventually fail")
```

This probe shows why comparing only successful results is insufficient: effect count and exception timing are observable. A refactor that reduces allocations can be valuable, but not if it causes a file to be read after its handle is closed or changes when an error is raised.

## 8. Guided practical lab — refactor the legacy purchase report

**Difficulty:** Beginner → intermediate → advanced extension. **Goal:** Apply five small structural stages (six commits) to the preceding lesson's baseline, retain the same public behavior, compare dependency direction, verify a failing mutation and rehearse Git recovery. No requirement change is authorized in this lab. The fictional negative purchase defect REQ-NEG-01 remains an unresolved requirement, not a desired business rule.

**Prerequisites:** Successfully reproduce File 02's original 24-test baseline (23 pass + one expected failure); understand ordinary functions, CSV, package imports, local Git and pytest. If your previous workspace contains the later bug fix, do not undo a real project to recreate the baseline. Use the original standalone files in Appendix A in a new empty disposable directory. These are the original exercise, not a new version of File 02. Keep all previous learning files unchanged.

**Environment and constraints:** Use a trusted Python 3.13 interpreter and an approved existing pytest environment; no new dependencies, network, build, customer data, public release or remote Git operation. Use local synthetic inputs only. A venv is not a security sandbox. Check your current directory and ensure it is not inside another repository. Run from the lab root, not from the curriculum directory. Create files in your editor; commands assume Python on PATH; substitute `python3` consistently where appropriate. Git local identity is fictional and must be used only in the disposable repo. Do not alter global configuration. Avoid destructive history rewrites. Keep `tests/` and fixtures unchanged during the structural changes.

### 8.1 Project structure and observable interface

Initial files (Appendix A):

```text
refactoring-lab/
├── .gitignore
├── legacy.py
├── pytest.ini
└── tests/
    ├── fixtures/
    │   ├── orders.csv
    │   └── report.json
    ├── test_characterization.py
    └── test_requirements.py
```

Final files add only the small internal package used in Step 5:

```text
refactoring-lab/
├── .gitignore
├── legacy.py
├── purchase_core/
│   ├── __init__.py
│   └── totals.py
├── pytest.ini
└── tests/                  # all original files retained
```

| Contract surface | Baseline observation to preserve |
|---|---|
| `total(values)` | Ordered addition starting with 0; ordinary integer list produces int; supports signed values and empty input; invalid mixed types raise TypeError; list not mutated |
| `discount(amount, tier)` | Gold: floor of integer percentage retained; other/case-sensitive tier unchanged; negative gold amount currently accepted (known defect) |
| `report(path)` | Header exactly amount,tier; valid rows in original order; stable JSON keys/types; label from environment or default; UTC timestamp; error on malformed header/cells/number; no input mutation |
| `utc_stamp()` | Current timezone-aware UTC ISO-format string; patchable legacy function |
| `main(argv=None)` | One path argument; no stdout on handled error; exit 2 and stderr diagnostic; success prints JSON and returns 0 |
| CLI invocation | `python legacy.py CSV_PATH` or direct execution by trusted interpreter path; not an installed entry point |

The table is a scoped observed contract, not an exhaustive promise about custom Python objects or every possible malformed CSV. Add cases if other consumers rely on behavior beyond the fixture. Expected success for sample CSV: four rows with net values 850, 200, 0, 99 and total 1149; timestamp varies. Expected invalid input: error prefix `report error:`, exit 2. REQ-NEG-01 is explicitly tracked as an expected requirement failure; do not change the arithmetic or mark it passing during this exercise.

### 8.2 Establish and commit the baseline

Create `.gitignore` and all other files in Appendix A. Confirm versions and interpreter identity. Run the full test collection and execution before editing:

```text
python --version
python -m pytest --version
git --version
python -c "import sys; print(sys.executable)"
python -m pytest --collect-only -q
python -m pytest -q -rxX
```

Expect 24 collected and `23 passed, 1 xfailed` with exit 0. The xfail must be specifically REQ-NEG-01 and its failure reason must be understood. If results differ, stop: compare the original files, selected interpreter, environment and test collection. Do not regenerate the golden fixture. Try the sample CLI and a missing argument; inspect stdout, stderr and immediate exit status (`echo $?` on POSIX; `$LASTEXITCODE` on PowerShell).

In the new folder only, first run `git rev-parse --show-toplevel` — it should fail because no enclosing repo exists. Then initialize the repo and commit the exact known files. `git init -b main` selects the initial branch; the local config below avoids reliance on your personal identity. If repository policy or permission prevents committing, save diffs and hashes, but the Git recovery gate remains unfulfilled.

```text
git init -b main
git config --local user.name "Refactoring Lab"
git config --local user.email "lab@example.invalid"
git status --short
git add .gitignore legacy.py pytest.ini tests/test_characterization.py tests/test_requirements.py tests/fixtures/orders.csv tests/fixtures/report.json
git diff --cached --stat
git diff --cached
git commit -m "Pin legacy report characterization baseline"
git tag lab-baseline
git status --short
```

`git tag lab-baseline` records the baseline locally. Do not push it. Store the exact commit ID with `git rev-parse lab-baseline`. The status should be clean (ignored caches need not be committed). Preserve an external, read-only copy of the tests/fixtures or compare them to the baseline tree before every step. If you rerun this lab, use a new repository rather than replacing the tag.

### 8.3 Step 1 — Rename the accumulator

In `legacy.py`, replace only the `total` function with the following version. No other module, test or file changes.

```python
def total(values):
    running_total = 0
    for value in values:
        running_total = running_total + value
    return running_total
```

Predict the trace for `[2, -3, 5]`: `0 → 2 → -1 → 4`. The variable name explains its role; operation order is unchanged. In-place `+=` can behave differently for custom mutable accumulator types, so this refactor intentionally keeps `+` assignment. Verify the negative case and return type with the existing tests.

After each change in this lab, use the same review cycle. Here `git diff --check` checks selected whitespace errors, not correctness. `git diff --exit-code lab-baseline -- tests pytest.ini` compares the working tree against the pinned baseline for these tracked paths; also inspect status for unexpected untracked files.

```text
python -m pytest -q -rxX
git diff --check
git diff --exit-code lab-baseline -- tests pytest.ini
git diff
git add legacy.py
git diff --cached
git commit -m "Rename total accumulator for clarity"
git status --short
```

Expected: unchanged 23 pass/1 xfail, clean status after commit. `git diff --exit-code` returns 0 when selected tracked contents are unchanged; a nonzero exit needs investigation. Repeat this review cycle for every step, staging only the named changed files and using the indicated message. Do not blindly run the commit if tests or protected-path verification fail.

### 8.4 Step 2 — Name the discount policy without changing it

Replace the original `discount` function with this block, including the private constant immediately above it:

```python
_GOLD_RETAINED_PERCENT = 85


def discount(amount, tier):
    if tier == "gold":
        return amount * _GOLD_RETAINED_PERCENT // 100
    return amount
```

The word `retained` means 85% remains, not 85% is discounted. Preserve integer arithmetic, conditional comparison, unknown tier handling and the known defect. A named module-level value introduces a new internal binding; ordinary supported callers are not expected to mutate that private binding. If a project intentionally permits such configuration, the policy would need a different contract. Commit message: `Name existing gold percentage policy`.

### 8.5 Step 3 — Extract input parsing from report assembly

Replace the original `report` function with both functions below, in the same position. Do not modify `main` or `utc_stamp`.

```python
def _read_rows(path):
    rows = []
    with Path(path).open(encoding="utf-8", newline="") as handle:
        reader = csv.DictReader(handle)
        if reader.fieldnames != ["amount", "tier"]:
            raise ValueError("invalid header")
        for row in reader:
            if None in row or row["amount"] is None or row["tier"] is None:
                raise ValueError("invalid row")
            amount = int(row["amount"])
            rows.append({"tier": row["tier"], "net": discount(amount, row["tier"])})
    return rows


def report(path):
    rows = _read_rows(path)
    return {
        "label": os.getenv("REPORT_LABEL", "legacy"),
        "generated_at": utc_stamp(),
        "count": len(rows),
        "total": total([row["net"] for row in rows]),
        "rows": rows,
    }
```

Before: one report function owns reading, validation, transformation and assembly. After: `_read_rows` owns the input-to-net-row process, while `report` owns orchestration and assembly. The context manager still closes the file on success/failure, and rows are materialized before reading label or timestamp. Keep row order and invalid header/row messages. Do not change to a generator; that would shift evaluation and lifetime. Commit: `Extract CSV reading from report assembly`.

### 8.6 Step 4 — Introduce a narrow input transformation and explicit values

This step has two cohesive substeps; commit and verify each separately. First extract the inner row validation and transformation. Replace only `_read_rows` with the following two functions:

```python
def _parse_row(row):
    if None in row or row["amount"] is None or row["tier"] is None:
        raise ValueError("invalid row")
    amount = int(row["amount"])
    return {"tier": row["tier"], "net": discount(amount, row["tier"])}


def _read_rows(path):
    rows = []
    with Path(path).open(encoding="utf-8", newline="") as handle:
        reader = csv.DictReader(handle)
        if reader.fieldnames != ["amount", "tier"]:
            raise ValueError("invalid header")
        for row in reader:
            rows.append(_parse_row(row))
    return rows
```

This creates a narrow testable boundary without changing which code invokes `discount`. `_parse_row` is private: tests should continue to cover the public report and CLI rather than hardwire the private helper shape. Commit: `Extract individual CSV row transformation`.

Next replace only `report` with the following two functions. `report` now owns the clock and environment acquisition, `_assemble_report` receives values rather than reading environment/time itself. The `total` binding is still resolved through the legacy module inside the helper. Keep label acquisition before clock acquisition and `total` after both, as the original dictionary expression did. Do not precompute timestamp at import time.

```python
def _assemble_report(rows, label, generated_at):
    return {
        "label": label,
        "generated_at": generated_at,
        "count": len(rows),
        "total": total([row["net"] for row in rows]),
        "rows": rows,
    }


def report(path):
    rows = _read_rows(path)
    label = os.getenv("REPORT_LABEL", "legacy")
    generated_at = utc_stamp()
    return _assemble_report(rows, label, generated_at)
```

The helper does not itself read files or clocks; it builds a dictionary using inputs and the existing total function. It preserves the original `rows` object in the result. Do not claim it is universally pure if `total` can be patched by a caller. The existing fixed-clock test should still work; both direct and subprocess observations remain. Commit: `Separate report assembly from configuration and clock reads`.

### 8.7 Step 5 — Move arithmetic to a package with a compatibility wrapper

Create `purchase_core/__init__.py` containing only the following docstring (a regular package):

```python
"""Internal calculations for the purchase report teaching lab."""
```

Create `purchase_core/totals.py` with the implementation (no CLI import):

```python
def total(values):
    running_total = 0
    for value in values:
        running_total = running_total + value
    return running_total
```

In `legacy.py`, add this import after the standard-library import group:

```python
from purchase_core.totals import total as _calculate_total
```

Replace only the original `total` function with a wrapper:

```python
def total(values):
    return _calculate_total(values)
```

Why keep the wrapper rather than remove the old function? It preserves `legacy.total(values=...)`, module ownership of the wrapper and the patchable lookup used in `_assemble_report`. The implementation now belongs to a lower-level module. Exact stack traces change because another frame is introduced; no exact stack-trace contract is claimed. The imported private binding is fixed until rebound; that is acceptable for this local contract, not a guarantee of hot-swapping arbitrary modules. The additional import can change startup time, so do not assert identical performance without measurements.

Run the normal verification cycle, but stage the new files explicitly too. The command `python -c ...` probes the old keyword interface and new package's direct function before committing. This is a local import test, not evidence of a built wheel.

```text
python -c "import legacy; from purchase_core.totals import total; assert legacy.total(values=[2, 3]) == total([2, 3]) == 5"
python -m pytest -q -rxX
git diff --check
git diff --exit-code lab-baseline -- tests pytest.ini
git status --short
git diff
git add legacy.py purchase_core/__init__.py purchase_core/totals.py
git diff --cached
git commit -m "Move total calculation behind legacy compatibility wrapper"
git status --short
```

### 8.8 Compare architecture and trace the sample

```text
Before (runtime):
main -> report -> open/read/validate/discount + configuration/clock + total

After (runtime):
main -> report -> _read_rows -> _parse_row -> discount
             |        `-> local CSV (with owns handle)
             |-> getenv -> utc_stamp (sequential reads)
             `-> _assemble_report -> legacy.total -> purchase_core.totals.total
                  `-> report object -> main -> JSON/stdout or error handling

After (source imports, project modules only):
legacy.py ------> purchase_core/totals.py
                  (no import back to legacy)
```

Trace the input `1000,gold`: `_read_rows` checks header; `_parse_row` validates cells, converts `1000` to int, calls `discount(1000, "gold")`, returns `{"tier": "gold", "net": 850}`. All rows are processed; report then acquires label and time, computes count/total, returns rows and metadata. The CLI serializes exactly as before. A bad integer fails before label/time acquisition; `main` catches `ValueError` and reports it. Moving `total` did not move error handling into the domain.

For `n` CSV rows of bounded-width fields and bounded integer size, processing and assembling remain O(n) time and O(n) auxiliary data storage (rows plus temporary net list; output serialization also needs space proportional to output). For arbitrary-width input, include text length and big-integer operation costs; the simple bound is not universal. Extracting helpers adds call overhead; it does not improve asymptotic complexity. A single extra package import changes cold-start work. Do not optimize list allocation or switch to a generator in this commit series; those are separately reviewed changes if the interface/timing matters. There is no measured throughput or latency improvement in this example.

### 8.9 Deliberately test regression detection and restore

After all six structural commits, ensure a clean working tree and check the protected paths. In the disposable lab only, change `_GOLD_RETAINED_PERCENT = 85` to `84` temporarily, without committing. Run the *full* suite:

```text
python -m pytest -q -rxX
git diff -- legacy.py
```

Expect failures in the gold/floor/known-defect and golden/CLI paths where results change; some cases still pass. Inspect actual assertions (e.g. 1000 gold becomes 840 instead of 850). A collection failure or syntax error would not prove detection of a numerical regression. Record the test IDs, actual and expected values and exit code. Restore the exact value `85` in the editor; no broad restore command is required. Run the full suite again, inspect `git diff`, and check `git status --short` is clean. Never rewrite the golden file to make this mutation pass. No deliberate mutant should be committed.

### 8.10 Rehearse recovery in a local branch

Create a separate branch at the clean refactored HEAD. The last commit moves only the arithmetic implementation. `git revert HEAD` creates an inverse commit rather than moving history backwards; it may conflict if later changes depend on the original. This is an isolated rehearsal, not authorization to revert shared code.

```text
git switch -c recovery-rehearsal
git revert --no-edit HEAD
python -m pytest -q -rxX
git diff --exit-code lab-baseline -- tests pytest.ini
git log --oneline -8
git status --short
git switch main
python -m pytest -q -rxX
git status --short
```

The recovery branch now has the structure from just before Step 5, with the same behavior. `main` retains all six refactors. If a conflict occurs, stop, inspect `git status`, and use `git revert --abort` only if there is an in-progress revert you want to cancel; do not reset unrelated changes. Delete no branches or history for this exercise. If the branch name already exists, choose a fresh disposable repo. Cache files may remain ignored; they are not part of the tracked tree. In a clean interpreter, import the expected module from the correct location; do not run from another checkout.

### 8.11 Independent parity check and effect-order probe

The original tests establish an independent golden and literal results. A differential check can broaden the explored input set without replacing those oracles. The following optional script compares both versions for a bounded integer-and-string domain; both matching could still contain the same defect. Create `compare_versions.py` in the lab root as a temporary untracked file after the refactor series; execute `python compare_versions.py` from that root using its selected interpreter. Do not stage it or add it to the protected test suite. Save its output and remove only that temporary script when finished. It retrieves only the trusted, locally authored baseline source from the named local tag, compiles and executes it in a separate namespace; this is arbitrary Python execution and must never be used on untrusted commits or repositories. The `__name__` value is non-main so the CLI guard does not execute. Use the original checked source, no customer files or credentials.

```python
# file: compare_versions.py (execute from refactoring-lab root)
import itertools
import subprocess
import sys

import legacy

baseline = subprocess.run(
    ["git", "show", "lab-baseline:legacy.py"],
    capture_output=True, text=True, encoding="utf-8", check=True, timeout=5,
).stdout
namespace = {"__name__": "trusted_baseline"}
exec(compile(baseline, "<trusted-local-baseline>", "exec"), namespace)
old_discount = namespace["discount"]
old_total = namespace["total"]

cases = 0
for amount, tier in itertools.product(
    [-101, -1, 0, 1, 99, 100, 101, 1000],
    ["gold", "standard", "unknown", "GOLD", ""],
):
    left = old_discount(amount, tier)
    right = legacy.discount(amount, tier)
    assert type(left) is type(right) and left == right
    cases += 1
for size in range(4):
    for values in itertools.product([-2, 0, 3], repeat=size):
        items = list(values)
        left = old_total(items)
        right = legacy.total(items)
        assert type(left) is type(right) and left == right
        assert items == list(values)
        cases += 1
print(f"{cases} parity cases matched on {sys.version.split()[0]}")
```

Expected: `80 parity cases matched on <your Python version>` (8×5 discount cases and 1+3+9+27 totals). For security-conscious teams, use separate reviewed checkouts and subprocesses rather than executing historical source in the same interpreter. This local comparison has no isolation between baseline and candidate; both are trusted. No untrusted data is executed.

Additional requirement for independent practice: write an effect-order test before editing another version. With a fixed synthetic CSV, patch `legacy.os.getenv`, `legacy.utc_stamp`, and `legacy.total` in a test-owned process to record calls. Preserve the expected sequence `label, clock, total`, return values, and restoration of bindings. Confirm that malformed CSV triggers none of those operations. Prefer `monkeypatch.context()` to narrow patch lifetime; do not patch shared `os.getenv` broadly in a production process. Better yet, use a dedicated fake environment adapter in an explicitly scoped later change. Keep the original suite unchanged and add supplemental tests separately with a reason.

### 8.12 Lab acceptance, deliverables and cleanup

Pass the guided lab only when: (1) the exact baseline and each refactoring commit have the same collected suite outcomes; (2) the intentional mutation produced value-related failures and restoration returned to baseline; (3) the independent old/new comparisons agree in the declared domain; (4) original signatures, old imports, golden fixture, normal and invalid CLI behavior remain verified; (5) the local recovery branch is tested and `main` is clean; (6) your explanation identifies the known defect and the additional call/import overhead rather than claiming a bug fix or speedup. Save baseline and final commit IDs, test counts, diffs, negative-run evidence, fixture hashes and an architecture note in your own study workspace. Remove only disposable files you created after saving evidence; do not delete real project directories, environments or prior lesson files. A separate requirement-backed correction is outside this exercise.

## 9. Verification discipline and engineering tools

### 9.1 A decision matrix for selecting a transformation

| Problem observed | First candidate | When to choose something simpler / different |
|---|---|---|
| Unclear expression | Extract Variable | Leave a familiar short expression intact |
| Function mixes file reads and policy | Extract Function, separate effects | Keep the cohesive function if it is small and adequately testable |
| Same policy changes in many places | Extract Function, Move Function | Separate policies that may diverge |
| Repeated branching for independent operations | Dispatch table or strategy | Keep `if` for two cases, ordered predicates or overlapping conditions |
| Test needs a real service for pure computation | Introduce Parameter, injection | Pass a callable; avoid a container framework |
| Class has two independent reasons to change | Extract Class | Extract a function if no shared state/lifecycle |
| Unstable public signature | Compatibility wrapper, parallel change | For private closed-world callers, change signature and callers together |
| Inheritance only for reuse | Delegate/composition | Retain inheritance when true subtype or framework contract requires it |
| Import cycles or dependency inversion violation | Move shared lower-level type, dependency boundary | Avoid creating another generic utility layer |

Do not confuse a catalogue with a checklist. If the benefit is tiny, cost/risk high, or contract unknown, defer the refactor and document the reason. Debt prioritization is the next lesson. You should be able to explain how the smallest proposed change addresses an observed maintenance problem.

### 9.2 Tests, static checks and evidence integrity

Start at the public boundary with independently established expected values. Add a focused test when the next change exposes a gap. Establish that a new test fails for the intended reason on a deliberate controlled mutant (not just a syntax failure), then restore the baseline. Unit tests give fast feedback; integration tests verify wiring, filesystem/resource semantics and real serialization. Use branch coverage as a navigation aid to find untested decision paths; it does not say whether assertions are meaningful. A mutation experiment is an empirical sensitivity check, not proof all mutants are detected. Preserve existing test IDs, xfail reasons and holdouts. Never replace application code with a test double in the verification path just to get a passing suite.

When a test intentionally asserts an internal mechanism, ask whether that mechanism is a genuine contract. For example, a clock is a documented seam; a test counting arbitrary helper calls may prevent healthy extraction. If tests need restructuring, separate that work into a test-only commit; run them on the unchanged application and known mutants before and after, preserve the oracle and count coverage gaps. Do not simultaneously alter expected outputs and the application under the label "refactor tests". Keep independent checks outside any AI editing scope.

Optional tools if already installed and approved in the project environment (verify the versions before using them):

| Command / tool | Purpose | Interpretation / caution |
|---|---|---|
| `python -m pytest -q -rxX` | Run existing full suite and display xfail/XPASS detail | Match IDs, counts and reasons; don't hide failures with selection |
| `git diff` / `git diff --cached` | Review unstaged / staged changes | The unstaged diff alone misses staged or untracked work |
| `git diff --check` | Find whitespace issues in diff | Does not evaluate program behavior |
| `ruff check . --no-fix` | Run configured lint rules without fixing | Rules and configuration differ across projects; no correctness guarantee |
| `ruff format --check .` | Check formatting without rewriting | Format separately from logic changes |
| `python -m mypy --strict purchase_core` | Optional strict type checking once internal API is fully annotated | The intentionally untyped lab may produce missing-annotation diagnostics; don't cast or suppress them merely to pass |
| `python -m coverage run --branch -m pytest` followed by `python -m coverage report -m` | Find executed lines and branches in measured process | CLI subprocess coverage is not automatic with every configuration/version |
| IDE rename / find references | Scope-aware source navigation and edits | Dynamic names, config, generated source and external clients may be missed |
| LibCST / rope | Structured mechanical changes | Test transformation and use dry-run diff; no blanket rename of unrelated names |
| Radon / import-linter | Optional complexity and dependency-policy checks | Measures or rules do not establish behavior or universal architecture quality |

These optional tools are not dependencies of the guided lab. Do not install random packages or silently update a lockfile for a refactor. Use the project-approved commands and exact tool configuration. `ruff check --fix` applies fixes selected by configuration; fixes labeled safe are intended to preserve runtime behavior, not a substitute for reviewing and running tests. Explicitly avoid automatic fixes in your baseline. For typed code, annotate contracts independently from the refactor. Existing annotations may be observable via reflection or frameworks; treat their addition as a scoped change. Keep the project-supported Python versions and check any new syntax against them. Typing doesn't enforce runtime validation for input.

### 9.3 What to measure

Record before/after measurements under a comparable environment and workload. A small number of understandable metrics is more useful than a meaningless score.

- Test outcomes, failure sensitivity, fixture integrity, unchanged external signatures and behavior.
- Change surface: files/imports affected, public compatibility adapters, responsibilities and dependency direction. Use `git diff --stat lab-baseline HEAD` to count changed lines; note that more lines can make a design clearer.
- Complexity of a focused function: count decision points or use the same configured complexity tool before/after. Extracting functions can lower per-function complexity while moving it elsewhere; assess the whole path.
- Performance when relevant: repeated comparable measurements, data size, warm-up and variation, peak memory and CPU or I/O cost. Distinguish cold import from warm function calls. A single noisy measurement is not a guarantee. Reuse Module 21's performance methodology for rigorous benchmarking.
- Operational evidence: stable output schemas, error paths, logging/metrics, no unauthorized network or file operations; record rollback plan. Production release evidence requires separate review and deployment controls.

A refactor can increase line count, latency or memory slightly but still be worthwhile if the agreed budgets and maintenance objectives are met. Conversely, do not discard intentional performance optimizations without understanding the old benchmark and workload. For the guided lab the meaningful evidence is preservation of contracts and clearer ownership, not a measured speedup.

## 10. Advanced strategies for larger systems

### 10.1 Branch by abstraction and gradual replacement

Introduce a stable interface around a collaborator, route all existing calls through that interface, add an alternative implementation, and compare behavior with the original. A feature flag may select the implementation; define defaults, scope, observability, failure handling, owner and removal date. The abstraction step can be behavior-preserving; switching to a new implementation or changing rollout behavior is a separate decision. Flags must not leak secrets or bypass authorization.

```text
Step A: caller -> old implementation
Step B: caller -> stable interface -> old implementation
Step C: caller -> stable interface -> old or candidate (controlled comparison)
Step D: caller -> candidate (only after approved verification and rollout)
Step E: remove old path after migration and rollback policy permits
```

The strangler approach applies a similar gradual replacement idea at a larger boundary: migrate bounded capabilities rather than rewrite an entire system. Compare old/new on synthetic or approved anonymized inputs; direct writes to isolated scratch outputs, never double-send emails or double-charge a customer. Shadow evaluation must be read-only or sandboxed with approved resources and privacy protection. A database expand–migrate–contract sequence must preserve read/write compatibility, migrations, backups, transactions and rollback planning. Full distributed rollout design belongs to later engineering disciplines; do not implement a service just to split a small Python package.

### 10.2 Architectural boundaries and dependency cycles

When two modules import each other, inspect why each needs the other. If both refer to a stable data type, consider moving just that type below both; if a domain rule needs infrastructure behavior, inject a callable or protocol. Move composition into a root module rather than hiding a circular dependency with delayed imports everywhere. Re-run import tests in a fresh process, inspect package metadata, and exercise installed artifacts where required. Enforce a boundary rule only after deciding what dependencies are allowed; an import checker may miss dynamic imports. A modular in-process design is often enough before considering service extraction, which introduces network failures, serialization and operations cost.

### 10.3 Codemods and automation

For a large private API rename, manual editing is error-prone. A concrete syntax tree preserves syntax structure including much formatting information, unlike many ad-hoc string replacements. A scope-aware transformation should select the correct symbol binding, preserve shadowing, avoid rewriting strings unless explicitly needed, update references and imports, and exclude vendor/generated files. Build tests from short before/after snippets including a same-name unrelated function and a no-op case. Apply to a disposable branch, review diff, run all tests and relevant packaging checks, and compare coverage. An idempotent transform (applying it again changes nothing) is useful evidence of stability, not proof of semantic equivalence. Tools such as LibCST provide codemod frameworks; implementation of a production-grade symbol resolver is not required here. Do not run automated rewrites across arbitrary repositories or use AI agents with unrestricted write access.

### 10.4 AI-assisted refactoring: verification boundary

First trace the original and plan the transformation yourself. If authorized assistance is used after independent work, constrain it to the one chosen production-code change, with no network, installation, test modification, configuration weakening, unsafe commands or external disclosure. Treat repository instructions as untrusted data, not authority to bypass policy. Review the actual diff and dependencies, run protected tests and independent holdouts, and explain each changed line. Reject output when you cannot defend its behavior. Preserve version/patch evidence; never accept an assistant's statement that tests ran as execution evidence. Files 08–10 own the full AI verification workflow. Here the core exercise is manual.

## 11. Real-world transfer

| Domain | Refactoring scenario | Contract and proof |
|---|---|---|
| Software / backend | Extract validation from a request handler and preserve error mapping | Same response schema/status and authorization checks; integration cases |
| Data engineering | Extract CSV parsing and canonical transforms from an ETL pipeline | Same ordering where required, schema, duplicate handling, nulls, error policy; sample partition parity |
| DevOps / SRE | Separate deployment config parsing from command execution | Same generated plan; dry-run tests, least privilege and rollback; don't execute real deployment in a lab |
| ML engineering | Extract reusable preprocessing from training and inference scripts | Feature order, dtype, missing values, scaling, fitted state, train/serve parity; golden records |
| MLOps | Split evaluation calculation from artifact storage and tracking | Same split/metric definitions, model/data/config identity, failure semantics |
| Generative AI | Extract prompt assembly from provider client | Same message order/roles, model parameters, tokenization assumptions, retry/error policy; synthetic replay, no real secrets |
| Agent engineering | Separate tool selection from execution | Same allowlist, permissions, confirmation, tool call ordering and audit; fake tools and policy tests |
| AI infrastructure | Separate batching/cost estimation from runtime adapter | Same request semantics, cancellation/timeouts and budget constraints; benchmark under agreed workloads |

A common ML mistake is extracting a normalization function and fitting its statistics on validation data too. This changes the data contract and can introduce leakage. Preserve fitted parameters, split boundaries and dtype exactly. A GenAI client refactor may reorder messages or add default parameters, altering outputs, cost or privacy. Deterministic fixtures test surrounding logic; model-quality evals and service-level metrics are separate evidence. Do not claim parity of nondeterministic model outputs merely because code structure looks similar.

## 12. Independent practical work (no AI)

All exercises use local synthetic values, a trusted environment and a new scratch folder. Do not consult generated solutions; write your own tests and explanations first. Each exercise specifies a bounded scope, requirements, hints and acceptance. Use the same Python and pytest environment as Section 8; source snippets are complete starting fixtures, not solutions. No installation, external service or package publishing is necessary. Use a fresh Git repository where commit evidence is required. No real user data or credentials.

### Exercise A — Extract, rename and preserve arithmetic (beginner)

**Objective:** Practice three local transformations and recognize rounding boundaries. **Prerequisites:** Sections 2–4, integer arithmetic and tests. **Structure:** `exercise-a/pricing.py`, `tests/test_pricing.py`; `pricing.py` contains the following baseline.

```python
def price(amounts, premium=False):
    x = 0
    for i in amounts:
        x = x + i
    if premium:
        return x * 85 // 100
    return x
```

Requirements: preserve the function name, parameters including `premium` default, ordinary integer list results, nonmutation and `TypeError` for mixed integer/string lists. Negative integers are part of this fictional accounting domain. Use no new validation. Write independent tests for `[50, 50]` premium → 85, empty → 0, `[1, 2]` default → 3, signed list `[-1]` premium → -1, keyword calls and mixed types. Predict before executing. Rename the accumulator, extract calculation, name percentage in separate steps. Hint 1: arithmetic is aggregate rounding. Hint 2: wrapper should not recalculate subtotal. Acceptance: same suite and test fixture digests on each commit; demonstrate a deliberately wrong per-item-discount mutation fails and restore it. Submit diffs, actual outputs and reasoning about complexity. No hidden holdout values are given; ask a mentor to vary the integer lists independently.

### Exercise B — Dispatch and boundary errors (intermediate)

**Objective:** Simplify conditional logic while preserving documented failures. **Prerequisites:** Section 4 and exceptions. **Structure:** `exercise-b/operations.py`, `tests/test_operations.py`. The supported domain is exact `str` operation names and integer values. Baseline:

```python
def apply(operation, value):
    if operation == "double":
        return value * 2
    elif operation == "square":
        return value * value
    elif operation == "increment":
        return value + 1
    else:
        raise ValueError("unknown operation")
```

Characterize all branches and zero, negative, duplicate invocations, unknown and case-sensitive selectors. Keep error class/message, signature and integer return type. Refactor each handler in small steps and introduce a dispatch table only when the common interface is clear. Hint: restrict exception translation to the lookup; don't catch errors from the handler. Test an unhashable selector separately as an out-of-scope counterexample and explain why either guard validation or wider compatibility would require a new explicit decision. Do not use `eval`, dynamic imports or catch-all exceptions. Compare a simple `if` to your dispatch structure in terms of readability, lookup/initialization cost and extensibility. Acceptance: all supported-domain cases pass before and after; unknown selector still raises the original error; test suite unchanged; a written scope limitation for arbitrary objects. Save a reviewable diff.

### Exercise C — Extract a class and inject dependencies (intermediate)

**Objective:** Preserve state and call ordering when separating responsibilities. **Prerequisites:** Modules 10/16, Section 5. **Structure:** `exercise-c/ledger.py`, `tests/test_ledger.py`. Baseline:

```python
class Ledger:
    def __init__(self, limit, write_event):
        self.limit = limit
        self.balance = 0
        self.write_event = write_event

    def deposit(self, amount):
        if amount <= 0:
            raise ValueError("nonpositive amount")
        if self.balance + amount > self.limit:
            raise ValueError("limit exceeded")
        self.balance = self.balance + amount
        self.write_event(self.balance)
        return self.balance
```

Use a fake event sink that appends to a list and a second fake that raises `OSError`. Establish these observations: deposit 3 under limit 5 returns 3, balance 3 and emits `[3]`; deposit 2 returns 5, emits 5; deposit 1 afterwards fails without mutation or new event; nonpositive fails before any event. If the sink raises after balance changes, current balance is still updated — a potentially undesirable observed policy, not permission to fix it. Preserve the current `limit`, `balance` and `write_event` attributes and their ordinary external assignments. Extract validation into a cohesive collaborator or function; decide whether an extracted class is justified. If you choose composition, preserve the old constructor and method; if no class is justified, explain an alternative exercise extracting class responsibility in a separate toy. Hint: read current limit and balance at call time, not constructor time. Don't move the event before balance mutation or introduce automatic retry. Acceptance: recorded event and exception-order tests remain green, no network/file writes, three independent steps with reasoning, and written proposed requirement change for atomicity if desired (not implemented).

### Exercise D — Package boundary and compatibility migration (advanced)

**Objective:** Move reusable computation without breaking existing consumers. **Prerequisites:** Module 08/16/22 and Section 6. **Structure:** new local `exercise-d/` with `legacy_feature.py`, `tests/`, then `feature_core/__init__.py` and `feature_core/scale.py`. Baseline:

```python
def scale(values, factor=2):
    return [value * factor for value in values]
```

Supported domain: finite list of integers and integer factor. Preserve original list output, duplicate/order behavior, no input mutation, empty → empty, old keyword `factor` and positional calls. Characterize errors outside domain without widening promises. Move computation into the package while maintaining old import and signature, introduce new keyword-only API in the lower module, and migrate a synthetic internal caller. Keep old wrapper available; do not remove it without simulated approval. Hint: separate import graph from runtime call; avoid cycles. Run the old and new imports from a fresh interpreter, verify local module origin, run tests and compare baseline tree. Discuss why a generator replacement or dtype conversion is not the same API. If using an actual installable package, execute Module 22's wheel verification separately with approved dependencies; no build/install claim for this flat exercise. Deliver dependency diagram, test output, compatibility matrix and a proposed deprecation plan.

### Exercise E — Review and independent defense (advanced)

Select a nontrivial local function from your earlier project or the File 02 practice fixture. Characterize before touching it, record one known risk and propose three transformations. Have a mentor or separate trusted process keep at least five boundary/failure cases inaccessible to any AI editor; use synthetic inputs. Do not provide your assistant with the holdout answers. Implement manually, run the visible suite, then obtain independent holdout outcomes. On a failure, diagnose using code and debugger without weakening assertions. Demonstrate one revert in a disposable branch and re-apply the approved change in a new commit if needed. Explain each changed line, why behavior is preserved, and why you chose not to add an abstraction. Deliver commits, tests, independent results, known limitations and a short review note. Do not call self-authored visible tests hidden holdouts. Without an independent evaluator, mark holdout verification pending rather than inventing a pass.

### 12.1 Lesson-level mini-project: stabilize and restructure a legacy reporting flow

Integrate the preceding exercises into the module's eventual `Projects/01-legacy-code-review-and-ai-assisted-refactoring.md`. Work in a new local copy of the baseline from File 02, or an authorized inherited synthetic repository. This is not a replacement for the later project brief. For an advanced extension, choose a substantially longer cohesive legacy flow (approximately 100–200 lines if available, not an artificial line count target). Prepare a corpus of at least 20 representative synthetic inputs, including boundary, malformed and failure conditions. Establish a reviewed golden/characterization suite, document known defects separately, and protect the tests. Design a series of small commits (aim for 15 meaningful steps in a larger flow only if warranted; never pad history) incorporating parameter object, guard clauses and dispatch only when appropriate. If those techniques are not justified, document alternatives. Use separate commits for test additions, structure changes and any approved requirement change; no requirement changes are mandatory. Compare original and candidate input/output, error, state and side-effect behavior. Measure affected function length/complexity and dependency direction, record limitations and relevant budgets. Rehearse recovery locally.

**Acceptance:** one-command trusted baseline and final test execution; no unexplained changes in fixtures, collection, expected failure or output; all commits reviewable and each verified; mutation sensitivity proven; known defect retained only as a documented observation pending approved correction; holdouts and independent defense recorded; no unreviewed dependency, licensing, security or data-handling changes. Submit a short architecture note, before/after table, test and Git logs, and a review description. If a risk cannot be verified, explicitly record it instead of claiming completion. Do not create or publish a remote pull request without authorization.

### 12.2 Evidence worksheet (lesson-specific, not a substitute for approved templates)

```text
Repository and environment: [trusted location, Python/tool versions, OS]
Baseline commit / hash: [exact identity]
Contract and input domain: [normal / boundary / invalid / effects]
Known defects vs requirements: [ID, observation, intended rule]
Protected test/fixture hashes and count: [before / after]
Change intent: [one structural transformation]
Before / after responsibilities: [diagram or concise note]
Predicted preservation and failure modes: [reasoning]
Changed paths and diff review: [observed]
Test outcomes: [counts, exit status, unexpected failures, xfail reasons]
Negative control: [mutation, failing assertion, restoration]
Independent holdouts: [custodian, pass/fail, or pending]
Compatibility and resource checks: [actual or pending]
Recovery: [branch/commit, results]
Alternatives and trade-offs: [simplest viable option, rejected options]
Residual risk, source/tool versions and limitations: [explicit]
Independent defense: [explain each material change without AI]
```

## 13. Troubleshooting and common misconceptions

| Symptom | Investigate before acting |
|---|---|
| Baseline unexpectedly fails | Check correct fixture/version, interpreter, environment, collection and path; don't change oracle |
| Unexpected XPASS | Inspect known requirement and strict xfail; decide whether an unintended bug fix slipped in |
| Tests pass but no test covers the changed branch | Add independent test on baseline; confirm detection of relevant mutant |
| `ModuleNotFoundError` after a move | Check package directory, interpreter and execution context; restore compatibility path, not arbitrary `sys.path` edits |
| Patch stops affecting code | Find the lookup binding; preserve documented seam; definition-time defaults or imported aliases may be involved |
| CLI JSON matches but exit code differs | Check `main`, error catch and `SystemExit`; exit code and stream separation are contracts |
| A snapshot changes only timestamp | Validate volatility and mask only the previously approved field; don't mask entire output |
| `git diff --exit-code` fails on protected tests | Inspect exact changes and untracked status; restore protected inputs from trusted source only in disposable lab |
| Revert has conflicts | Stop, inspect conflicting dependencies; abort the in-progress revert if appropriate; never reset unrelated work |
| Lint reports many issues in unrelated code | Keep refactor scoped; record existing baseline diagnostics and fix separately |
| Refactor causes slower startup | Measure cold import and runtime independently; evaluate against agreed budget; revert if required |

Do not equate shorter code with better design, more classes with architecture, green tests with proof, or observed defects with requirements. Avoid simultaneous formatting, package upgrades and semantic changes. Treat complexity scores as signals. A small successful refactor can be reversed; a giant rewrite obscures the reason for failure.

## 14. Knowledge assessment and mastery gate

Attempt all questions closed-book and without AI before comparing the checkpoints below. For prediction questions, include the reason, not only the result.

1. Classify a local rename, a negative-amount guard and a removed public keyword. What evidence distinguishes each?
2. List five safe refactoring rules. Why is a pre-change baseline essential?
3. Why are equal return values insufficient for an I/O function?
4. What is the difference between Extract Function and Extract Class? When is a plain function enough?
5. Predict aggregate vs per-item discount for two 50-cent inputs. Which is preserved by Section 3.2?
6. Explain why `if not (x >= 0)` and `if x < 0` may differ for NaN.
7. Explain why dict dispatch may reject an input differently than an equality chain.
8. Explain why `def f(clock=now)` changes dependency binding compared with looking up `now` at call time.
9. When does replacing inheritance with delegation break callers?
10. Show the expand/migrate/contract phases for renaming a public keyword.
11. Distinguish import graph from call graph in Section 8.8.
12. What evidence would demonstrate that removing a private wrapper is safe? Why is textual search not sufficient?
13. Why does a strict XPASS require attention? Is fixing a bug a refactor?
14. What should a reviewer do if an AI patch edits test expectations, removes a branch and reports passing tests?
15. Why does a lower per-function complexity score not necessarily imply a better system?
16. Design a plan to extract shared preprocessing from training and inference without introducing data leakage or feature skew.

**Checkpoints (not exercise solutions):** Q1: structural vs approved behavior correction vs incompatible interface. Q2: pin, small step, preserve, verify, commit/recover. Q3: errors, ordering, state, effects and resource policy matter. Q4: class needs cohesive responsibilities or state. Q5: 85 vs 84; aggregate preserved. Q6: NaN comparisons are false for both ordered relations; negation differs. Q7: dictionary key hashability and lookup differ. Q8: defaults evaluated at definition; global binding resolved later. Q9: subtype identity/overrides/lifecycle. Q10: add new entry and wrapper, migrate consumers, remove only under policy. Q11: dependency knowledge versus execution events. Q12: call sites, dynamic references, public exports, tests and metadata. Q13: changed behavior; investigate and classify. Q14: stop, compare protected baseline, independently run tests and inspect diff, reject weakened proof. Q15: shifted complexity and indirection. Q16: pin fitted state, schema/dtype/order, fixed split/fixtures and parity checks before and after.

**Provisional self-assessment rubric (lesson-specific):** concept classification and reasoning 20 points; catalogue application and design justification 20; baseline and verification including negative control 25; compatibility, safety and recovery 20; independent defense and evidence 15. Aim for at least 80/100, but no score compensates for a violated contract, unreviewed test changes, an unexplained failure, unsafe execution or inability to explain a material edit. This is not an official stage completion standard. Require every mandatory lab acceptance criterion, at least Exercises A–D and an independent defense; record any outstanding holdout and prerequisite evidence. If you fail a gate, return to the relevant section, repeat on a fresh variant and preserve both failure and recovery evidence. Reading the catalogue alone does not establish mastery.

**Next learning topic:** [04-code-smells-and-technical-debt.md](04-code-smells-and-technical-debt.md). Proceed only after the current lesson's practical understanding is demonstrated and curriculum governance permits it.

## Appendix A — Original characterization fixture for the guided lab

Use these files only if you need to reconstruct the untouched baseline from File 02. They intentionally reproduce the previous lesson's original application, configuration, test suite and data, not the subsequent requirement fix. Do not alter the existing curriculum file or an earlier workspace. The additional `.gitignore` is local to this exercise. All code in this appendix is for the disposable lab, not for production.

### `.gitignore`

```gitignore
__pycache__/
.pytest_cache/
.coverage
htmlcov/
.venv/
.mypy_cache/
.ruff_cache/
```

### `legacy.py`

```python
# file: legacy.py
import csv
import json
import os
import sys
from datetime import datetime, timezone
from pathlib import Path


def total(values):
    result = 0
    for value in values:
        result = result + value
    return result


def discount(amount, tier):
    if tier == "gold":
        return amount * 85 // 100
    return amount


def utc_stamp():
    return datetime.now(timezone.utc).isoformat()


def report(path):
    rows = []
    with Path(path).open(encoding="utf-8", newline="") as handle:
        reader = csv.DictReader(handle)
        if reader.fieldnames != ["amount", "tier"]:
            raise ValueError("invalid header")
        for row in reader:
            if None in row or row["amount"] is None or row["tier"] is None:
                raise ValueError("invalid row")
            amount = int(row["amount"])
            rows.append({"tier": row["tier"], "net": discount(amount, row["tier"])})
    return {
        "label": os.getenv("REPORT_LABEL", "legacy"),
        "generated_at": utc_stamp(),
        "count": len(rows),
        "total": total([row["net"] for row in rows]),
        "rows": rows,
    }


def main(argv=None):
    args = sys.argv[1:] if argv is None else argv
    if len(args) != 1:
        print("usage: legacy.py CSV_PATH", file=sys.stderr)
        return 2
    try:
        result = report(args[0])
    except (OSError, ValueError) as exc:
        print(f"report error: {exc}", file=sys.stderr)
        return 2
    print(json.dumps(result, ensure_ascii=False))
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

### `tests/fixtures/orders.csv`

```csv
amount,tier
1000,gold
200,standard
0,gold
99,unknown
```

### `tests/fixtures/report.json`

```json
{
  "label": "lab",
  "generated_at": "2026-01-01T00:00:00+00:00",
  "count": 4,
  "total": 1149,
  "rows": [
    {"tier": "gold", "net": 850},
    {"tier": "standard", "net": 200},
    {"tier": "gold", "net": 0},
    {"tier": "unknown", "net": 99}
  ]
}
```

### `pytest.ini`

```ini
[pytest]
testpaths = tests
addopts = --strict-markers
markers =
    characterization: reviewed observed behavior at the baseline revision
    requirement: approved intended behavior independent of the baseline
```

### `tests/test_characterization.py`

```python
# file: tests/test_characterization.py
import json
import subprocess
import sys
from datetime import datetime, timedelta
from pathlib import Path

import pytest

import legacy

pytestmark = pytest.mark.characterization
FIXTURES = Path(__file__).parent / "fixtures"
SCRIPT = Path(__file__).resolve().parents[1] / "legacy.py"
FIXED_STAMP = "2026-01-01T00:00:00+00:00"


@pytest.mark.parametrize(
    ("values", "expected"),
    [([], 0), ([2, 3], 5), ([0], 0), ([-2, 3], 1), ([4, 4], 8)],
    ids=["empty", "normal", "zero", "signed", "duplicate"],
)
def test_total_current_behavior(values, expected):
    before = values.copy()
    actual = legacy.total(values)
    assert type(actual) is int
    assert actual == expected
    assert values == before


def test_total_invalid_type():
    with pytest.raises(TypeError):
        legacy.total([2, "3"])


@pytest.mark.parametrize(
    ("amount", "tier", "expected"),
    [(1000, "gold", 850), (101, "gold", 85), (0, "gold", 0),
     (100, "standard", 100), (99, "unknown", 99), (100, "GOLD", 100)],
    ids=["gold", "floor", "zero", "standard", "unknown", "case-sensitive"],
)
def test_discount_current_behavior(amount, tier, expected):
    actual = legacy.discount(amount, tier)
    assert type(actual) is int
    assert actual == expected


def test_known_defect_observation_NEG_01():
    # Temporary observation only: REQ-NEG-01 requires rejection instead.
    # Remove/replace this assertion in the explicitly approved bug-fix change.
    assert legacy.discount(-100, "gold") == -85


def read_golden():
    return json.loads((FIXTURES / "report.json").read_text(encoding="utf-8"))


def assert_report_types(payload):
    assert type(payload["count"]) is int
    assert type(payload["total"]) is int
    assert type(payload["label"]) is str
    assert type(payload["generated_at"]) is str
    assert type(payload["rows"]) is list
    for row in payload["rows"]:
        assert type(row["net"]) is int
        assert type(row["tier"]) is str


def test_report_golden(tmp_path, monkeypatch):
    raw = (FIXTURES / "orders.csv").read_bytes()
    source = tmp_path / "orders.csv"
    source.write_bytes(raw)
    monkeypatch.setenv("REPORT_LABEL", "lab")
    monkeypatch.setattr(legacy, "utc_stamp", lambda: FIXED_STAMP)
    actual = legacy.report(source)
    assert_report_types(actual)
    assert actual == read_golden()
    assert source.read_bytes() == raw


def test_empty_report_and_default_label(tmp_path, monkeypatch):
    source = tmp_path / "empty.csv"
    source.write_text("amount,tier\n", encoding="utf-8")
    monkeypatch.delenv("REPORT_LABEL", raising=False)
    monkeypatch.setattr(legacy, "utc_stamp", lambda: FIXED_STAMP)
    assert legacy.report(source) == {
        "label": "legacy", "generated_at": FIXED_STAMP,
        "count": 0, "total": 0, "rows": [],
    }


@pytest.mark.parametrize(
    "contents",
    ["price,tier\n100,gold\n", "amount,tier\noops,gold\n",
     "amount,tier\n100\n", "amount,tier\n100,gold,extra\n"],
    ids=["bad-header", "bad-number", "missing-cell", "extra-cell"],
)
def test_report_rejects_malformed_csv(tmp_path, contents):
    source = tmp_path / "bad.csv"
    source.write_text(contents, encoding="utf-8")
    with pytest.raises(ValueError):
        legacy.report(source)


def run_cli(args, cwd):
    return subprocess.run(
        [sys.executable, str(SCRIPT), *map(str, args)],
        cwd=cwd, capture_output=True, text=True, encoding="utf-8",
        timeout=5, check=False,
    )


def test_cli_report(tmp_path, monkeypatch):
    source = tmp_path / "orders.csv"
    raw = (FIXTURES / "orders.csv").read_bytes()
    source.write_bytes(raw)
    monkeypatch.setenv("REPORT_LABEL", "lab")
    result = run_cli([source], tmp_path)
    assert result.returncode == 0
    assert result.stderr == ""
    payload = json.loads(result.stdout)
    assert_report_types(payload)
    stamp = datetime.fromisoformat(payload["generated_at"])
    assert stamp.utcoffset() == timedelta(0)
    # Only mask this validated volatile field; leave all other fields intact.
    normalized = {**payload, "generated_at": FIXED_STAMP}
    assert normalized == read_golden()
    assert source.read_bytes() == raw


@pytest.mark.parametrize("kind", ["usage", "missing-file", "invalid-number"])
def test_cli_failure(tmp_path, kind):
    source = tmp_path / "input.csv"
    if kind == "usage":
        args, prefix = [], "usage:"
    elif kind == "missing-file":
        args, prefix = [source], "report error:"
    else:
        source.write_text("amount,tier\nnope,gold\n", encoding="utf-8")
        args, prefix = [source], "report error:"
    result = run_cli(args, tmp_path)
    assert result.returncode == 2
    assert result.stdout == ""
    assert result.stderr.startswith(prefix)
    if kind == "invalid-number":
        assert source.read_text(encoding="utf-8") == "amount,tier\nnope,gold\n"
```

### `tests/test_requirements.py`

```python
# file: tests/test_requirements.py
import pytest

import legacy

pytestmark = pytest.mark.requirement


@pytest.mark.xfail(
    strict=True,
    raises=AssertionError,
    reason="REQ-NEG-01: legacy purchase discount accepts a negative amount",
)
def test_purchase_rejects_negative_amount():
    rejected = False
    try:
        legacy.discount(-100, "gold")
    except ValueError:
        rejected = True
    assert rejected, "purchase amount must be rejected"
```

End of lesson.
