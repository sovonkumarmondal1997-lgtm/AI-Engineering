# 11.04 — Advanced Typing Essentials

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C03-Object-Oriented and Advanced Python Programming/`  
**Module:** `11-Python-Typing-and-Interface-Contracts/`  
**Subcategory:** `SC01-Type-Annotations-Aliases-and-Generics/`  
**Lesson:** `04-advanced-typing-essentials.md`  
**Scheduled position:** C03 21/69; M11 03/17  
**Baseline:** Python 3.13; traditional `TypeVar`/`Generic` syntax where needed  
**Level:** Foundational typing → precise semantic and object-oriented contracts  
**Suggested study time:** 4–6 hours, excluding remediation (planning estimate).

## 1. Purpose, prerequisites and learning outcomes

You can already annotate a function, describe a nullable value, name a complicated type expression and write a generic function that preserves its input type. But these tools cannot express every engineering intention. Two IDs can both be integers while belonging to different domains. A builder method can return its receiver while retaining the receiver's subclass type. A constant should not be reassigned. A class variable belongs to the class rather than each instance. A function that always raises does not return `None`: it never finishes by returning a value at all.

This lesson teaches the typing vocabulary for those situations. Its purpose is to improve the precision of contracts while keeping runtime behavior, state ownership and validation explicit. More annotations are not automatically better. A useful annotation makes an important assumption visible to callers or enables the checker to catch a meaningful defect.

After completing this lesson, you should be able to:

- Explain the different roles of `Any`, `object`, concrete types and generics; preserve static information rather than disabling checks.
- Model functions that cannot return normally using `Never` and `NoReturn`, and verify an exhaustive internal state-handling function with `assert_never`.
- Use `Final` and `ClassVar` to communicate distinct reassignment and ownership restrictions; distinguish both from runtime immutability.
- Use `NewType` to separate semantic identifier domains without creating a runtime wrapper class.
- Use `Self` for fluent methods and appropriately designed alternative constructors; preserve subclass-specific return contracts.
- Declare explicit and recursive type aliases, resolve forward references and reason about annotation evaluation on Python 3.13.
- Use `TYPE_CHECKING` to avoid unnecessary runtime imports, while recognizing the implications for runtime introspection and tools that consume annotations.
- Recognize generic interface contracts and inference limitations; select the smallest useful typing abstraction.
- Verify positive and negative static examples separately from behavioral tests and independently defend the design.

### 1.1 Prerequisite map

| Curriculum owner | Knowledge required here |
|---|---|
| C01 M02, M03, M05 | Names, objects, identity, mutation, lists, dictionaries, tuples, branching, elementary complexity and recursion |
| C01 M04 | Functions, return values, argument binding and scope |
| C02 M06 | Explicit validation, `TypeError`/`ValueError`, exception propagation |
| C03 M10.02–04, 10.06–11 | Instance/class attributes, classmethods, inheritance, dataclasses, enums and valid states |
| C03 M11.01 | Annotations, `None`, unions, collection contracts and basic introspection |
| C03 M11.02 | Type aliases, `TypeVar`, bounds, generic functions and classes |
| C04 M08 and C05 M09 bridge skills | Isolated environments, imports, basic checker invocation and unit tests |

Earlier Computer Fundamentals knowledge helps you distinguish source analysis from executing a program; no compiler, bytecode or memory-layout expertise is needed. Reuse the preceding lessons rather than relearning collections or inheritance here. The next lesson (11.05) owns native type-parameter syntax and `TypedDict`. Lesson 11.03 owns formal narrowing, `Literal` and overloads; 11.11 owns variance, `Annotated`, `TypeGuard` and `TypeIs`; 11.06–07 own protocols; 11.10 owns advanced callable contracts; 11.08–09 own diagnostic repair and comprehensive validation. Modules 12, 13, 24 and 26 deepen execution mechanisms, object contracts, compatibility and metaprogramming. This lesson uses only the minimum preview needed to understand its own constructs.

### 1.2 Admission diagnostic — attempt without AI

1. Write a function taking `str | None`, returning a non-null string, and explain its runtime behavior when given `None`.
2. Write an annotated generic `first(items: list[T]) -> T`. Explain why an empty list requires an explicit failure policy.
3. Draw two instances that share a class attribute but hold separate instance attributes. Predict what happens if one instance shadows that attribute.
4. Define a two-state `Enum` and write a function that maps each state to a description.
5. Explain the difference between returning `None` and raising an exception.

If a task fails, revisit its owning lesson before continuing. If type-checker setup is unavailable, proceed with theory and runtime activities but record static verification as pending. Reading code is not evidence of independent implementation ability.

### 1.3 How to study the lesson

Read one concept at a time. For every demonstration, write down the expected runtime output **and** the expected static interpretation before running it. Save each independently runnable demonstration as a separate temporary Python script outside the curriculum tree. Use a normal interpreter without `-O`. Examples explicitly identified as runtime-only may contain deliberate static misuse; do not include them in the passing checker suite. The guided lab later specifies dedicated passing and failing checker fixtures. Do not execute the failing fixtures.

After each example, alter one assumption, predict the result, and test it. Complete the guided lab, independently implement the exercises, and finish the mastery gate. All printed outputs and diagnostics below are expectations for your own run, not substitutes for recording your observed results.

## 2. Mental model — three kinds of reasoning

Consider an inference service that receives a job ID, configuration options, a dataset reference and a job state. There are three independent questions:

| Question | Responsible mechanism |
|---|---|
| Is a value used consistently according to its declared type? | Static analysis of source code and declared interfaces |
| What does Python actually do when an expression executes? | Runtime object behavior, operations, exceptions and state |
| Is this particular value authorized, well formed and meaningful? | Explicit runtime validation, domain rules and authorization |

```text
Source code + annotations  ──► type checker ──► diagnostics
          │
          └──────────────────► Python interpreter ──► objects and behavior

External data ──► validate/parse ──► typed internal values ──► business logic
```

A checker can catch a `DatasetId` accidentally passed where a `JobId` is required. It cannot decide whether a caller owns that dataset, whether the ID exists in a database or whether a job is allowed to start. A Python annotation is ordinarily metadata, not a runtime assertion. Some libraries interpret annotations to implement their own validation or serialization; that is library behavior, not an automatic property of annotations.

The core typing constructs in this lesson fall into four groups: unknown versus general values (`Any`, `object`); precise semantic or control-flow relationships (`NewType`, `Self`, `Never`); declaration qualifiers (`Final`, `ClassVar`, `TypeAlias`); and annotation/import mechanisms (forward references and `TYPE_CHECKING`). We also preview variadic type parameters without building a tensor type system.

## 3. Any, object and preservation of static information

### 3.1 Why an unknown static type differs from a general type

Every ordinary Python value is an object. Annotating a parameter as `object` is appropriate when the caller may provide any value but the implementation must establish what operations are valid. In contrast, `Any` means the static type is not known to the checker. It can be assigned to or from other types, allowing many operations that could fail at runtime. It is an escape hatch for gradual typing, not a safer universal type.

| Contract | Caller may supply | What the implementation can assume |
|---|---|---|
| `value: str` | A statically compatible string | String operations are available |
| `value: object` | Any ordinary object | Only operations supported by the general object contract, until more evidence is available |
| `value: Any` | Values of any type | Static restrictions are relaxed; unsupported operations can pass checking |
| `value: T` (generic function) | Values satisfying `T`'s restrictions | Relationships with other `T` positions are preserved; an unconstrained `T` has no arbitrary extra methods |

**D01 — a safe broad input and explicit refinement.**

```python

def describe(value: object) -> str:
    if isinstance(value, str):
        return value.upper()
    return type(value).__name__


print(describe("ready"))
print(describe(7))
print(describe(None))
```

Expected output:

```text
READY
int
NoneType
```

The branch establishes that `value` supports string operations. In the second branch the function does not need to assume any particular type. This is a small preview of narrowing, not a comprehensive runtime validation strategy.

**D02 — runtime-only demonstration of an `Any` leak.** The second call is intentionally unsafe. Run only as an isolated demonstration.

```python
from typing import Any


def legacy_value(flag: bool) -> Any:
    return "ready" if flag else 7


def uppercase_legacy(flag: bool) -> str:
    value: str = legacy_value(flag)
    return value.upper()


print(uppercase_legacy(True))
try:
    print(uppercase_legacy(False))
except AttributeError:
    print("AttributeError: actual value is not a string")
```

Expected output:

```text
READY
AttributeError: actual value is not a string
```

The assignment did not turn an integer into a string. The declared return type of `legacy_value` allowed the checker to accept an otherwise suspect assignment. A particular checker configuration may flag explicit or propagated `Any`, but this does not validate runtime values. `Any` is not a useful argument to `isinstance`; it is not a wildcard runtime class. Do not insert `Any` into a public signature simply to remove a diagnostic.

A reasonable migration approach for a legacy API is to place a narrow adapter at the boundary: receive uncertain data, verify the permitted shapes, and return a concrete type. If the shape cannot be established yet, `object` may be the safer internal starting point. Document any deliberate escape hatch and test the boundary. M11.08 will teach a systematic diagnostic workflow and `cast` in detail; M11.09 will build nested runtime validators.

### 3.2 Preserve relationships with a generic rather than `Any`

**D03 — compare a general object result with a type-preserving result.**

```python
from typing import TypeVar, assert_type

T = TypeVar("T")


def opaque(value: object) -> object:
    return value


def identity(value: T) -> T:
    return value


name: str = "dataset-a"
assert_type(opaque(name), object)
assert_type(identity(name), str)
print(opaque(name), identity(name))
```

Expected output: `dataset-a dataset-a`. `assert_type` asks the checker to confirm an inferred type; when executed, it returns its input without performing that confirmation. The two functions return the same runtime object, but the first loses static precision at the interface. The second preserves the relationship established by the caller. This distinction matters when a downstream caller invokes a method specific to that type. Prefer a concrete type when only one type is supported and a generic when the relationship is genuinely needed.

## 4. Never, NoReturn and exhaustive control flow

### 4.1 Normal return versus termination

A function that returns no meaningful result generally has the annotation `-> None`. It still completes normally and produces the value `None`. By contrast, a function that always raises an exception or otherwise never returns normally has a bottom-type return contract. The bottom type is a static concept representing the absence of possible ordinary values. `Never` and `NoReturn` have equivalent typing meaning; conventionally, `NoReturn` is often used for non-returning functions and `Never` for unreachable values or impossible branches. Neither makes Python stop executing by itself.

**D04 — return and raise.**

```python
from typing import NoReturn


def record_success() -> None:
    print("recorded")


def fail_configuration() -> NoReturn:
    raise ValueError("invalid configuration")


print(record_success())
try:
    fail_configuration()
except ValueError as error:
    print(type(error).__name__)
```

Expected output:

```text
recorded
None
ValueError
```

A checker can use the fact that normal execution does not proceed after a `NoReturn` call. An exception handler outside the call may still execute, as shown here. An infinite loop can also satisfy a non-returning contract, but do not run one to demonstrate typing. The return annotation is incorrect if any reachable ordinary path returns a value or falls off the end. A generator or coroutine requires reasoning about its own call/iteration/await contract, deferred to later modules.

### 4.2 Exhaustiveness over a small enum

A set of allowed internal states is useful only if every state has a defined meaning. As you add enum members, you want a checker to identify forgotten branches rather than silently applying an unrelated default.

**D05 — exhaustive state descriptions.**

```python
from enum import Enum
from typing import Never, assert_never


class JobState(Enum):
    QUEUED = "queued"
    RUNNING = "running"
    DONE = "done"


def unreachable(value: Never) -> Never:
    return assert_never(value)


def describe_state(state: JobState) -> str:
    if state is JobState.QUEUED:
        return "waiting"
    if state is JobState.RUNNING:
        return "executing"
    if state is JobState.DONE:
        return "finished"
    return unreachable(state)


for state in JobState:
    print(state.value, describe_state(state))
```

Expected output:

```text
queued waiting
running executing
done finished
```

Trace the statically possible states: initially `{QUEUED, RUNNING, DONE}`; after the first returning branch `{RUNNING, DONE}`; after the second `{DONE}`; after the last `{}`. The argument to `unreachable` should therefore have no possible ordinary value. A supporting checker should accept this complete case analysis. Add a `FAILED` member without updating the function: the last path is now reachable and the checker should report that the value cannot be passed where `Never` is expected. At runtime, `assert_never` raises `AssertionError` if reached; it is an executable library call, not the `assert` statement. It is not an appropriate validation API for raw user input, nor a replacement for a business transition table. Parse an external status into a permitted enum at the boundary and handle invalid input explicitly. Do not put secrets in values passed to error reporting functions.

The next lessons will generalize this reasoning to literal discriminants and unions. For now, use a small enum and explicit branches. Do not annotate a function as `Never` merely because it returns an empty list, an empty string or `None`.

## 5. Final — limiting reassignment, not freezing an object

### 5.1 Names, references and mutation

An ordinary uppercase name such as `DEFAULT_BATCH_SIZE` communicates a convention. `Final` adds a static restriction against reassigning that name (and, for a final attribute, relevant overriding restrictions). It does not make the referred-to object immutable or prevent Python from performing ordinary assignments. It is a qualifier on a declaration, not a new value class. Use explicit type arguments for public constants when they clarify the intended contract.

**D06 — constant reference and mutable content.**

```python
from typing import Final

DEFAULT_BATCH_SIZE: Final[int] = 8
ALLOWED_MODES: Final[tuple[str, ...]] = ("fast", "accurate")
EVENTS: Final[list[str]] = []

EVENTS.append("started")
print(DEFAULT_BATCH_SIZE)
print(ALLOWED_MODES)
print(EVENTS)
```

Expected output:

```text
8
('fast', 'accurate')
['started']
```

`EVENTS` is a fixed name for a mutable list in the intended static contract. Calling `append` mutates the list rather than assigning a new list to the name. The checker should permit this operation. If you need a collection whose membership cannot be changed by callers, choose an appropriate representation such as a tuple, or enforce ownership and read-only access; a tuple containing mutable objects is still only shallowly immutable. A mutable global log is not a recommended production design: concurrent writers, growth and ownership must be addressed separately.

```text
EVENTS (final binding) ─────► list object ['started']
                                  ↑
                            append changes contents
```

**D07 — runtime-only demonstration: rebinding is not blocked by the interpreter.**

```python
from typing import Final

LIMIT: Final[int] = 8
LIMIT = 16  # Intended static violation; runtime demonstration only.
print(LIMIT)
```

Expected output: `16`. In the dedicated negative checker exercise, a supporting checker should reject the second assignment. Runtime execution does not inspect the qualifier to enforce the restriction.

### 5.2 Attribute restrictions and alternatives

A final instance attribute can be initialized once, typically in `__init__`, and communicates that later assignments and overrides are not intended. A final class attribute is declared on the class according to the applicable typing rules. Avoid assuming a single rule for all dataclass fields: dataclasses have special field-processing semantics. Use explicit annotations and review the actual class contract. If a value must be protected at runtime, choose an immutable representation, a property, a carefully designed frozen dataclass or explicit state-management rules (M10, M13). None is a security boundary against arbitrary code executing in the same process.

The related lowercase decorator `@final` expresses a restriction on subclassing a class or overriding a method to a checker. It does not normally prevent runtime inheritance/overriding. This lesson focuses on `Final`; do not confuse the two forms or apply final restrictions to every method unnecessarily.

## 6. ClassVar — making state ownership visible

### 6.1 Class state and per-instance state

`ClassVar[T]` communicates that an attribute is intended to belong to the class rather than being assigned on individual instances. It is useful when reviewing shared configuration and dataclass fields. It does not allocate storage, copy data, synchronize writes or make an attribute read-only. A class attribute can be changed through the class unless another constraint prohibits it. Ordinary runtime attribute lookup and assignment still apply.

**D08 — class ownership and independent instance values.**

```python
from typing import ClassVar


class Worker:
    engine: ClassVar[str] = "cpu"

    def __init__(self, name: str) -> None:
        self.name = name


first = Worker("A")
second = Worker("B")
Worker.engine = "gpu"
print(first.name, first.engine)
print(second.name, second.engine)
print(vars(first))
```

Expected output:

```text
A gpu
B gpu
{'name': 'A'}
```

Both instances resolve `engine` on the class because neither defines an instance attribute of that name. The checker should reject `first.engine = "other"`; Python's ordinary instance assignment could still shadow the class attribute at runtime. Reading `first.engine` is permitted. Use `Worker.engine` in code that intentionally reads/writes class-wide configuration to make ownership explicit. The lesson on class and instance attributes owns detailed reference and shadowing mechanics.

**D09 — dataclass fields versus class metadata.**

```python
from dataclasses import dataclass, fields
from typing import ClassVar


@dataclass
class ModelSpec:
    schema_version: ClassVar[int] = 1
    name: str


spec = ModelSpec("small-model")
print([field.name for field in fields(ModelSpec)])
print(spec.name, ModelSpec.schema_version)
```

Expected output:

```text
['name']
small-model 1
```

Dataclasses are an example of a standard-library consumer of annotations: `ClassVar` is excluded from normal dataclass fields and thus from the generated initializer. This does not imply that the field annotation `name: str` validates the value. The library uses certain annotation categories to select behavior; it does not enforce all static type contracts.

### 6.2 Generic classes and shared mutable state

A `ClassVar` must not contain a type variable, even nested inside a collection: `ClassVar[T]` and `ClassVar[list[T]]` are invalid static declarations when `T` is a type variable. A generic class's instances may be specialized differently, yet an ordinary class-level list can be shared among them. A per-instance value of type `T` belongs on the instance. For a genuinely shared attribute, select a concrete shared contract and deliberately manage its lifetime. Prefer independent instance lists for independent state. Do not try to use `ClassVar` as a thread-safety or resource-management mechanism.

On Python 3.13 the typing API permits nesting `Final` and `ClassVar`; checker support must be established for the chosen version. This lesson avoids nested qualifiers for compatibility and clarity. A constant module-level binding and separately owned instance state are often sufficient.

## 7. NewType — distinguishing semantic domains

### 7.1 The problem: equal representations, different meanings

Suppose a service stores jobs and datasets under numeric IDs. Aliases such as `JobId = int` and `DatasetId = int` improve naming but do not distinguish the two types to a checker. If both are supplied as integers, an accidental interchange can silently operate on the wrong record.

`NewType(name, base_type)` lets a checker distinguish a nominal subtype of an existing type. Here, nominal means the declared type identity matters, not just the supported operations or representation. Two independent `NewType` declarations with the same base type are not interchangeable in a typed call. At runtime the constructor-like callable returns the original input, not a wrapped or newly allocated domain object. `NewType` is a class in modern Python, but calling a `NewType` declaration to label a value does not instantiate a new value class.

**D10 — distinct ID contracts and runtime identity.** This demonstration includes an intentional cross-domain equality comparison to observe runtime representation; it is not a strict-checker fixture.

```python
from typing import NewType, assert_type

DatasetId = NewType("DatasetId", int)
JobId = NewType("JobId", int)


def job_label(job_id: JobId) -> str:
    return f"job-{job_id}"


raw = int("1024")
job_id = JobId(raw)
dataset_id = DatasetId(raw)
assert_type(job_id, JobId)
assert_type(job_id + 1, int)
print(job_label(job_id))
print(job_id is raw, dataset_id is raw)
print(type(job_id).__name__)
print(job_id == dataset_id)
```

Expected output:

```text
job-1024
True True
int
True
```

The same input object is returned by both labeling calls. `job_label(dataset_id)` should be rejected statically, while `job_label(job_id)` is valid. However, at runtime both identifiers are ordinary integers. Their equality and hash behavior remain integer behavior. Avoid relying on `NewType` to prevent collisions in a mixed-key dictionary, distinguish serialized values, validate range or enforce access control. A `JobId` can be used in an `int` position, but an arbitrary `int` is not a `JobId` to the checker. Arithmetic with the integer ID returns an ordinary `int`; any relabeling must be intentional. `isinstance(job_id, JobId)` is not a valid runtime type test; use runtime classes or explicit validation if runtime discrimination is needed.

### 7.2 Parse before assigning domain meaning

**D11 — validate an external ID, then apply the static label.**

```python
from typing import NewType

JobId = NewType("JobId", int)


def parse_job_id(raw: object) -> JobId:
    if not isinstance(raw, int) or isinstance(raw, bool):
        raise TypeError("job ID must be an integer")
    if raw <= 0:
        raise ValueError("job ID must be positive")
    return JobId(raw)


for value in (42, True, -1, "42"):
    try:
        print(parse_job_id(value))
    except (TypeError, ValueError) as error:
        print(type(error).__name__)
```

Expected output:

```text
42
TypeError
ValueError
TypeError
```

The local policy accepts positive integers other than booleans; `bool` is a subclass of `int` in Python, so the second check is intentional. The example does not coerce numeric strings and does not check whether a job exists. The policy accepts ordinary `int` subclasses other than `bool`; use a stricter concrete-type policy if a trust boundary requires that. No validation in this lesson should be assumed to safely execute arbitrary hostile Python objects. At external service boundaries decode untrusted bytes into bounded primitive values using an appropriate parser, then validate; do not execute untrusted Python objects or code.

### 7.3 Design choice: alias, NewType or real class?

| Need | Choose | What it cannot establish on its own |
|---|---|---|
| Shorter readable type expression | Alias | Domain distinction or runtime validation |
| Prevent mixing same-representation IDs in checked code | `NewType` | Runtime distinction, validity or authorization |
| Runtime identity and domain-specific behavior | Real value class (often dataclass) | Automatic security, deep immutability or all invariants |
| Same relationship across multiple permitted types | Generic with `TypeVar` | Runtime constraints unless explicitly checked |

A real wrapper object has a different runtime class and can enforce invariants at construction. It may require serialization rules and more allocation. `NewType` is simpler if your only additional requirement is preventing accidental semantic mix-ups at typed call sites. Do not invent a `NewType` for every variable; identify which confusions actually matter to the domain.

## 8. Self — receiver-specific contracts

### 8.1 The problem with a fixed base-class result

A fluent method returns an object so the caller can continue calling methods in a chain. If a method defined on `Builder` is annotated to return `Builder` and a subclass inherits it, a checker sees the result as the base class even when the runtime object is still the subclass. Subclass-only methods then appear inaccessible. `Self` expresses the relationship between the receiver's type and the result type. In a simple class, it serves the role of a type variable bounded by that class.

**D12 — preserve subclass-specific methods.**

```python
from typing import Self, assert_type


class Builder:
    def __init__(self) -> None:
        self.batch_size = 8

    def with_batch_size(self, size: int) -> Self:
        if size <= 0:
            raise ValueError("batch size must be positive")
        self.batch_size = size
        return self


class GPUBuilder(Builder):
    def for_low_latency(self) -> Self:
        return self.with_batch_size(1)


builder = GPUBuilder()
result = builder.with_batch_size(4).for_low_latency()
assert_type(result, GPUBuilder)
print(result is builder, result.batch_size)
```

Expected output: `True 1`.

| Step | Runtime receiver/result | Expected static type |
|---|---|---|
| `GPUBuilder()` | New subclass instance | `GPUBuilder` |
| `.with_batch_size(4)` | Same instance, size becomes 4 | `GPUBuilder` |
| `.for_low_latency()` | Same instance, size becomes 1 | `GPUBuilder` |

If `with_batch_size` instead declared `-> Builder`, the next method might be rejected statically even though runtime method lookup succeeds. The `Self` annotation does not perform binding or change the result; the method implementation returns the receiver. The builder is mutable, so aliases to it observe changes. Do not share one mutable builder across unrelated requests without an ownership policy. The guided lab will use explicit input checks including `bool` rejection. This simple demonstration assumes trusted typed inputs apart from a size range check.

### 8.2 Alternative constructors and return guarantees

**D13 — classmethod with a receiver-specific constructor result.**

```python
from typing import Self, assert_type


class Settings:
    def __init__(self, name: str) -> None:
        self.name = name

    @classmethod
    def from_text(cls, text: str) -> Self:
        name = text.strip()
        if not name:
            raise ValueError("name is empty")
        return cls(name)


class SpecializedSettings(Settings):
    def display(self) -> str:
        return self.name.upper()


settings = SpecializedSettings.from_text("  demo  ")
assert_type(settings, SpecializedSettings)
print(type(settings).__name__, settings.display())
```

Expected output: `SpecializedSettings DEMO`.

The classmethod receives the calling class as `cls`. A subclass must honor the inherited factory's construction assumptions, or override the factory appropriately. If a subclass introduces a required constructor argument without adapting the factory, the call may fail at runtime; `Self` does not solve incompatible construction. `Self` does not mean the returned object is identical to the receiver: the factory produces a fresh instance of the corresponding class.

Do not annotate a method with `Self` if it always returns a base-class instance, a different object type, or a value that is not guaranteed to match the receiver-specific contract. Annotate that fixed type explicitly. `Self` is valid in suitable class-scoped annotation positions, not as a global type parameter or runtime constructor. Advanced uses in generic class attributes and parameter positions can have subtle substitutability implications; keep your first designs centered on return relationships.

## 9. TypeAlias, forward references and recursive types

### 9.1 A type is not necessarily defined yet

A forward reference describes a type whose name may only become available later. For example, a node may contain another node. On the Python 3.13 baseline, ordinary function and class/module annotation expressions are generally evaluated when their definitions execute, unless deferred through the future import or a string annotation. A reference to a class name inside its own class body can therefore fail if evaluated before the class is bound. Local variable annotations in functions have different evaluation/storage behavior; do not extrapolate from the following module and class examples to all annotation contexts.

**D14 — quoted forward reference and runtime inspection.**

```python
from typing import get_type_hints


class Node:
    def __init__(self, value: int, child: "Node | None" = None) -> None:
        self.value = value
        self.child = child


root = Node(1, Node(2))
print(Node.__init__.__annotations__["child"])
print(get_type_hints(Node.__init__)["child"] == (Node | None))
child = root.child
print(None if child is None else child.value)
```

Expected output:

```text
Node | None
True
2
```

The annotation string is saved without immediately resolving `Node`. After class creation, `get_type_hints` can resolve it using the appropriate namespaces. For a normal user-defined function, `__annotations__` gives the annotation metadata, whereas `get_type_hints` attempts to resolve names and normalize typing information. Resolution can fail if required names are unavailable. **Do not call annotation evaluation on untrusted code or untrusted annotation expressions.** Evaluating annotations can execute code. A string from JSON is not an annotation you should evaluate using `eval`.

### 9.2 Explicit aliases and recursive representations

In M11.02 you used aliases to improve readability. `TypeAlias` explicitly distinguishes a type alias declaration from an ordinary value assignment, especially when the right-hand side is a quoted forward reference. Use the capitalized alias name convention. The `TypeAlias` marker was introduced in 3.10 and deprecated in 3.12 in favor of the `type` statement; it remains supported in the Python 3.13 baseline. For legacy code or compatibility with 3.10–3.11, you will still encounter it. The modern `type` statement is covered in M11.05, including its different runtime representation and lazy alias evaluation.

**D15 — recursive type alias for a small nested integer tree.**

```python
from typing import TypeAlias

IntTree: TypeAlias = int | list["IntTree"]


def total(tree: IntTree) -> int:
    if isinstance(tree, int):
        return tree
    return sum(total(child) for child in tree)


tree: IntTree = [1, [2, [3, 4]], []]
print(total(tree))
print(total([]))
```

Expected output:

```text
10
0
```

Trace: the outer list contains integer `1`, another list and an empty list. The middle list contributes `2 + 3 + 4`; the empty list contributes zero. The recursive type describes a nested shape; the recursive function performs the traversal. The alias does not allocate any nodes, prove termination or forbid cycles. A list can contain a reference to itself, and a deeply nested tree can exhaust the recursion limit. The example is restricted to small, trusted, acyclic trees; do not run it on arbitrary or unbounded external structures. For `n` visited integer leaves and list nodes (counting visits) and maximum depth `d`, the traversal is O(n) time for unit-cost integer arithmetic and O(d) active recursion frames plus per-frame iterator/generator state; huge integer costs and cycles are outside those assumptions. Validation, cycle detection and iterative traversal belong to their respective owning modules. For the displayed example no cyclic input is constructed.

An alias is not a new nominal type or runtime validator. Do not assume `isinstance(value, IntTree)` can validate nested parameterized collections. A checker uses the recursive shape statically, but the runtime alias is a type expression. Prefer a simpler dataclass when a recursive entity needs stable field names, identity, explicit invariants or operations.

## 10. Annotation evaluation and TYPE_CHECKING

### 10.1 Postponed annotations on Python 3.13

A file can place `from __future__ import annotations` after its module docstring and before ordinary imports/statements. On this baseline it stores ordinary annotations in string form instead of immediately evaluating their expressions. This helps with forward references and type-only dependencies. It does not postpone evaluation of arbitrary expressions such as a normal alias assignment's right-hand side, a base-class expression, or a call to `NewType`. It does not backport new parser syntax to an older interpreter.

**D16 — future annotations and successful resolution.**

```python
from __future__ import annotations

from typing import get_type_hints


def link(value: Later) -> Later:
    return value


class Later:
    pass


print(link.__annotations__["value"] == "Later")
print(get_type_hints(link)["value"] is Later)
print(type(link(Later())).__name__)
```

Expected output:

```text
True
True
Later
```

Without the future import or quotes, the not-yet-bound name would generally fail when this function definition executes on Python 3.13. Quoting the name or postponing annotations gives a later resolver a chance to interpret it. In Python 3.14, the default annotation evaluation model changes to deferred evaluation (PEP 649/749); `annotationlib` offers explicit introspection formats. Do not assume the exact 3.13 annotation storage representation on 3.14 or beyond. The future import has its own compatibility behavior; use documentation for the version your code actually targets.

### 10.2 Type-checking-only imports

Static checkers analyze `if TYPE_CHECKING:` as a type-checking branch. Python's normal execution sees that constant as false, so the enclosed imports are not executed. This can avoid importing an expensive dependency solely to describe a signature, or help break a cycle caused only by annotation references. It does not fix genuine runtime dependency cycles. A name available only to the checker cannot be used as an ordinary runtime base class, constructor or `isinstance` argument unless actually imported where used.

**D17 — skipped import and intentional resolution failure (runtime-only).**

```python
from __future__ import annotations

from typing import TYPE_CHECKING, get_type_hints

if TYPE_CHECKING:
    from decimal import Decimal


def display(amount: Decimal) -> str:
    return str(amount)


print(TYPE_CHECKING)
print(display.__annotations__["amount"] == "Decimal")
try:
    get_type_hints(display)
except NameError:
    print("NameError: type name unavailable at runtime")

from decimal import Decimal

print(display(Decimal("1.25")))
print(get_type_hints(display)["amount"] is Decimal)
```

Expected output:

```text
False
True
NameError: type name unavailable at runtime
1.25
True
```

This is an isolated runtime demonstration of a missing name followed by a deliberate ordinary import, not a recommendation to place duplicate imports in production. The function body itself only uses `str(amount)`, so no runtime `Decimal` name is necessary until introspection or the caller creates a value. The later import supplies the missing name in the module's globals. A framework that immediately resolves annotations during registration or schema construction would not necessarily tolerate the initial missing name.

A different approach is to supply a carefully prepared namespace to `get_type_hints` for a trusted object, or import the required annotation dependency normally. If a library performs runtime introspection, follow its supported approach and test that integration rather than blindly moving every import under `TYPE_CHECKING`.

```text
checker:     TYPE_CHECKING branch considered ─► Decimal known statically
runtime:     branch skipped ─► Decimal absent in module ─► call may still work
introspection: resolve "Decimal" ─► NameError unless a suitable namespace is available
```

### 10.3 Architecture example — dependencies used only for types

Imagine a report formatter that receives a domain model but only reads `model.name`. The report module can use a type-only import if it never constructs the model or resolves the annotation during normal execution. The domain model need not import the report module at all. If both modules must execute each other's code at import time, restructure responsibilities or move shared types to a small lower-level module; hiding imports from the interpreter is not a cure for poor dependency direction.

Do not use `TYPE_CHECKING` to conceal a missing dependency, a failing runtime import, unsafe code or behavior required for correctness. Type-only dependencies still need to be available to the checker, and may require stubs or appropriate package configuration. The lab will demonstrate this with a real two-module relationship and a separate introspection test.

## 11. Generic interface awareness, inference limits and compatibility

### 11.1 Accept the capabilities you need

Generic types can describe not only concrete containers but also interface-shaped inputs. If a function merely reads from a sequence, it should not unnecessarily demand a list; if it mutates a list, the contract must reflect that. For now, use a standard interface with element types and keep custom `Protocol` design for SC03.

**D18 — read-only generic sequence contract.**

```python
from collections.abc import Sequence
from typing import TypeVar, assert_type

T = TypeVar("T")


def first_or_none(items: Sequence[T]) -> T | None:
    if len(items) == 0:
        return None
    return items[0]


numbers: tuple[int, ...] = (5, 9)
labels: list[str] = ["A", "B"]
assert_type(first_or_none(numbers), int | None)
assert_type(first_or_none(labels), str | None)
print(first_or_none(numbers), first_or_none(labels), first_or_none([]))
```

Expected output: `5 A None`.

The signature does not promise append support or immutable storage. A list passed through a read-only interface may still be mutated by its owner. If a stable snapshot is required, take explicit ownership or copy when appropriate. The function uses only length and indexing; for ordinary built-in lists and tuples those operations are O(1), but a custom sequence may have different costs. Generic interface variance is deferred to 11.11.

### 11.2 Inference is evidence, not omniscience

A checker reasons from expressions, annotations and context, not from all possible runtime events. Some empty collections lack enough information to infer element types. Mixing disparate element types may lead to different inferred types in different checkers or contexts; do not depend on a guessed type. Add an annotation at a genuine contract boundary. `Self` also cannot magically recover subclass knowledge that has already been hidden behind a base-class interface.

**D19 — provide an explicit expected type.**

```python
from typing import assert_type

pending: list[str] = []
pending.append("dataset-a")
assert_type(pending, list[str])
print(pending)
```

Expected output: `['dataset-a']`. If you remove the annotation, checker inference may depend on surrounding code. A declared `list[str]` expresses the intended element contract even before elements are appended. `assert_type` is a precise static expectation and has no runtime validation role. The function `typing.reveal_type` can request the inferred static type; it also has runtime behavior (writes runtime type information to standard error and returns its argument) if executed. Keep inference probes in a separate checker-only file and label reported types as expected until a checker run confirms them.

### 11.3 Optional orientation — TypeVarTuple

A regular type variable represents one type relationship. A type-variable tuple represents a sequence of zero or more types that can be unpacked within an annotation. This can express preservation of heterogeneous tuple positions. It does not encode actual tensor dimension sizes, compute shapes, or validate array values. Learn the idea, not an elaborate shape system, at this stage.

**D20 — preserve a heterogeneous tuple shape.**

```python
from typing import TypeVarTuple, assert_type

Ts = TypeVarTuple("Ts")


def preserve(values: tuple[*Ts]) -> tuple[*Ts]:
    return values


sample: tuple[str, int, bool] = ("job", 3, True)
assert_type(preserve(sample), tuple[str, int, bool])
print(preserve(sample) is sample, preserve(sample))
```

Expected output: `True ('job', 3, True)`. A tuple of element types is not the same thing as a tuple of runtime objects. Unpacking a type-variable tuple is a typing operation; the method here returns the existing tuple. For real tensor shape and dtype checking you need suitable libraries and runtime invariants. This example is orientation only; its static behavior still requires a supporting checker. Avoid variadic generics when a regular `tuple[T, ...]` or explicit fixed tuple is sufficient.

### 11.4 Version and tool compatibility

| Feature | First standard-library availability / syntax baseline | Practical note |
|---|---|---|
| `Any`, `TypeVar`, `TYPE_CHECKING`, `get_type_hints` | `typing` era: `Any`/`TypeVar`/`get_type_hints` 3.5; `TYPE_CHECKING` present from 3.5.2 | Do not target unsupported Python versions merely because an API exists |
| `NewType` | 3.5.2 | Callable representation changed in 3.10; labeled value remains original object |
| `ClassVar` | 3.6 | Nested `ClassVar`/`Final` supported by typing in 3.13; checker compatibility must be verified |
| `NoReturn` | 3.6.2 | Same static bottom type as `Never` |
| Future annotations | 3.7 | Python 3.13 string-storage behavior; not arbitrary-expression deferral |
| `Final`, `@final` | 3.8 | Static restrictions; no automatic runtime immutability |
| Built-in `list[T]`, `dict[K,V]` and `collections.abc.Sequence[T]` as runtime type expressions | 3.9 | Earlier runtimes need compatible syntax/API alternatives |
| `TypeAlias`, `X \| Y` as type expression | 3.10 | Legacy marker deprecated in 3.12; native aliases introduced in 3.12 |
| `Self`, `Never`, `assert_never`, `assert_type`, `reveal_type`, `TypeVarTuple`, `Unpack` | 3.11 | Star-unpack syntax for type-variable tuples needs compatible parser; `Unpack` can help on older versions |
| `type` statement and native type-parameter syntax | 3.12 | Next lesson; cannot be backported merely by importing a package |
| Default deferred annotation evaluation and `annotationlib` | 3.14 | Do not apply 3.13 introspection assumptions unchanged |

Some APIs are available on older supported interpreters through a compatible release of the third-party `typing_extensions` package. This does not upgrade the Python parser. Verify actual library versions and checker feature support before using a backport. In this lesson, all required executable examples use the Python 3.13 standard library. Type-checker execution uses a separately installed tool, not a built-in interpreter feature. A checker targeting 3.13 does not establish that a program actually ran on 3.13 or that all dependencies support it.

## 12. Guided practical lab G01 — Typed job-plan contracts

### 12.1 Problem, requirements and safety

**Difficulty:** Intermediate, integrating semantic IDs, object contracts and annotation dependencies. **Prerequisites:** Sections 2–11, M10 classes/dataclasses/enums, M11.01–02 and basic unit tests. **Goal:** Model the internal plan of a hypothetical local inference job without performing actual inference, contacting an API or allocating hardware.

You are given a synthetic job ID, dataset ID and batch size. Separate these IDs statically; validate positive integer input explicitly; create a small immutable plan and a mutable builder with an inherited fluent interface; render it using a module that does not require a runtime model import. Describe a finite job-state vocabulary exhaustively. This is a teaching component, not the Module 11 project or a production job scheduler.

| ID | Contract and acceptance example |
|---|---|
| G01-A | `parse_job_id(7)` → `JobId` with value 7; `parse_dataset_id(9)` → `DatasetId` with value 9; reject `True`, strings and floats with `TypeError`, and nonpositive integers with `ValueError` |
| G01-B | Default batch size is 8; positive integer override is accepted, invalid override leaves builder state unchanged |
| G01-C | `LatencyBuilder().with_batch_size(4).low_latency()` retains the subclass contract; size becomes 1 |
| G01-D | `JobPlan` owns job ID, dataset ID and batch size; constructor validates positive integer representation; normal field reassignment is rejected by frozen dataclass machinery |
| G01-E | `schema_version` is shared class metadata, not a dataclass field; `DEFAULT_BATCH_SIZE` is a static final binding |
| G01-F | Every declared state has a description; adding a state must require corresponding handling |
| G01-G | `render(plan)` returns `job=7 dataset=9 batch=1` for the low-latency plan; formatter's type-only dependency is absent from its runtime namespace |
| G01-H | Positive checker fixture succeeds; each negative probe is rejected for its intended reason; runtime tests independently pass |

The raw inputs are synthetic primitive values. The explicit policy rejects bool, accepts other `int` instances and rejects implicit conversion. The maximum batch size is intentionally unspecified: this lab only builds metadata and never allocates a batch. A real service must enforce a resource-aware maximum, authorization, ID existence, quotas and schema policy. `NewType` cannot tell the runtime which integer belongs to which domain. The builder remains local and mutable; plans store integers only and are frozen against ordinary field assignment. No I/O, subprocess execution, paid APIs, files containing personal data or GPU is needed.

```text
primitive input ──► parse/validate ──► JobId / DatasetId
                                          │
LatencyBuilder ──► configure ──► build ──► JobPlan (frozen)
                                          │
                                          └──► render(plan) ──► string
JobState ──► exhaustive state_label(state)

contracts.py owns models and rules
render.py    -- type-only import --> contracts.JobPlan
positive.py / negative.py / test_contracts.py --> public contracts
```

### 12.2 Local setup and execution boundaries

Create a disposable directory, for example `m11_04_lab`, outside the curriculum tree. Use your own authorized local workspace. Do not add these temporary scripts to the original project tree. Check that `python --version` reports a supported Python 3.13 patch version. Create a virtual environment, activate it, and verify that `python -m pip --version` refers to that environment.

```bash
python --version
python -m venv .venv
```

Activate on Linux/macOS with `source .venv/bin/activate` or on Windows PowerShell with `.\.venv\Scripts\Activate.ps1`. If execution policy prohibits activation, invoke the environment's interpreter directly (`.venv/bin/python` or `.venv\Scripts\python.exe`). Do not weaken organization-wide execution policy.

The earlier lessons selected the instructional continuity pin `mypy==1.15.0`. If approved and available, use a vetted installation from an authorized index or wheelhouse. This historical pin is not a recommendation that it is the latest or most secure release; use an approved compatible version if your policy requires it, record the exact version, and reverify diagnostics. The pin alone does not lock transitive dependencies. Review package provenance, use an isolated environment, do not disable TLS and do not run unfamiliar commands. A download requires network access and authorization. Stop if the package source is unexpected or installation fails; do not retry indefinitely.

```bash
python -m pip install --only-binary=:all: "mypy==1.15.0"
python -m mypy --version
```

The runtime lab uses only the standard library and can be completed offline. If the checker is unavailable, write predictions for every static case and retain the fixtures, but mark static acceptance pending. Restrict this exercise to small synthetic values and short, single-process local runs; no elevated privileges are needed. If a command unexpectedly performs network activity outside the approved install, hangs, or writes outside your workspace, stop it and inspect the cause. After preserving evidence, deactivate the environment and delete only your disposable lab directory when no longer needed.

### 12.3 Implement the core contracts (guided)

Save as `contracts.py`. Type the code yourself. Before running, write a decision table for valid and invalid inputs, and predict how the builder and plan are related after `build`.

```python
from dataclasses import dataclass
from enum import Enum
from typing import ClassVar, Final, NewType, NoReturn, Self, assert_never

JobId = NewType("JobId", int)
DatasetId = NewType("DatasetId", int)
DEFAULT_BATCH_SIZE: Final[int] = 8


def reject_nonpositive(field: str) -> NoReturn:
    raise ValueError(f"{field} must be positive")


def positive_int(raw: object, field: str) -> int:
    if not isinstance(raw, int) or isinstance(raw, bool):
        raise TypeError(f"{field} must be an integer")
    if raw <= 0:
        reject_nonpositive(field)
    return raw


def parse_job_id(raw: object) -> JobId:
    return JobId(positive_int(raw, "job ID"))


def parse_dataset_id(raw: object) -> DatasetId:
    return DatasetId(positive_int(raw, "dataset ID"))


@dataclass(frozen=True)
class JobPlan:
    schema_version: ClassVar[int] = 1
    job_id: JobId
    dataset_id: DatasetId
    batch_size: int

    def __post_init__(self) -> None:
        positive_int(self.job_id, "job ID")
        positive_int(self.dataset_id, "dataset ID")
        positive_int(self.batch_size, "batch size")


class PlanBuilder:
    def __init__(self) -> None:
        self._batch_size: int = DEFAULT_BATCH_SIZE

    def with_batch_size(self, size: int) -> Self:
        checked = positive_int(size, "batch size")
        self._batch_size = checked
        return self

    def build(self, job_id: JobId, dataset_id: DatasetId) -> JobPlan:
        return JobPlan(job_id, dataset_id, self._batch_size)


class LatencyBuilder(PlanBuilder):
    def low_latency(self) -> Self:
        return self.with_batch_size(1)


class JobState(Enum):
    QUEUED = "queued"
    RUNNING = "running"
    DONE = "done"


def state_label(state: JobState) -> str:
    if state is JobState.QUEUED:
        return "waiting"
    if state is JobState.RUNNING:
        return "executing"
    if state is JobState.DONE:
        return "finished"
    assert_never(state)
```

**Walkthrough.** `positive_int` receives a general object rather than pretending that an untrusted input is already an integer. The first branch excludes wrong representations and bool. The second calls a non-returning failure function; every normal result is a positive integer according to the specified policy. The parse functions apply the semantic type labels only after checking. `JobPlan.__post_init__` protects the value-range invariant even for ordinary direct construction with typed values (but cannot verify which ID label was intended). The builder validates before mutating `_batch_size`; an invalid update does not modify the previous state. `build` copies the integer references into a new plan; the existing plan is not changed when the builder is later reconfigured. `schema_version` describes class-level metadata; it is not a field in the generated initializer. `state_label` is an internal total mapping over the declared enum members, not a runtime parser of arbitrary statuses.

Do not confuse `Final` with a hard-coded deployment configuration: this is a local default constant, not an immutable production environment. Do not expose the mutable builder to concurrent tasks. The two parse functions intentionally share one validation helper; use the constant labels inside the library rather than constructing errors from raw payloads.

Save as `render.py`:

```python
from __future__ import annotations

from typing import TYPE_CHECKING

if TYPE_CHECKING:
    from contracts import JobPlan


def render(plan: JobPlan) -> str:
    return f"job={plan.job_id} dataset={plan.dataset_id} batch={plan.batch_size}"
```

The formatter depends on the type contract but does not create a model, inspect annotations or use `JobPlan` in an expression at runtime. The caller supplies a real plan. If a future framework needs resolved annotations for `render`, move the import to normal runtime scope or provide an approved resolver with the correct namespace. Do not use arbitrary runtime annotation evaluation on untrusted functions.

### 12.4 Positive and intentionally negative static fixtures

Save as `positive.py`. It can also be run to demonstrate runtime output, but only checker execution establishes the `assert_type` expectations.

```python
from typing import assert_type

from contracts import DatasetId, JobId, JobPlan, JobState, LatencyBuilder, parse_dataset_id, parse_job_id, state_label
from render import render

job = parse_job_id(7)
dataset = parse_dataset_id(9)
assert_type(job, JobId)
assert_type(dataset, DatasetId)

builder = LatencyBuilder().with_batch_size(4).low_latency()
assert_type(builder, LatencyBuilder)
plan = builder.build(job, dataset)
assert_type(plan, JobPlan)
assert_type(state_label(JobState.DONE), str)
print(render(plan))
```

Expected runtime output: `job=7 dataset=9 batch=1`.

Save as `negative.py`. **Do not run this file with Python.** It contains independent static contract violations; Python execution would not demonstrate the intended diagnostics and would stop at a different failure point. Check separately. The ID mistakes use valid integers so the difference is semantic rather than a range check.

```python
from enum import Enum
from typing import ClassVar, Final, Generic, NoReturn, Self, TypeVar, assert_never

from contracts import DatasetId, JobId, JobPlan, LatencyBuilder, PlanBuilder

builder = LatencyBuilder()
builder.build(DatasetId(9), DatasetId(9))  # N01: first argument wrong domain
builder.build(JobId(7), 9)  # N02: unlabelled integer

LIMIT: Final[int] = 8
LIMIT = 16  # N03: reassign a final binding

plan = JobPlan(JobId(7), DatasetId(9), 8)
plan.schema_version = 2  # N04: class metadata assigned through instance


def unsafe_upper(value: object) -> str:
    return value.upper()  # N05: unsupported operation on object


def supposed_failure() -> NoReturn:
    return None  # N06: normal return from bottom-return function


class State(Enum):
    NEW = "new"
    DONE = "done"
    FAILED = "failed"


def label(state: State) -> str:
    if state is State.NEW:
        return "new"
    if state is State.DONE:
        return "done"
    assert_never(state)  # N07: FAILED still possible


class BadBuilder(PlanBuilder):
    def wrong_result(self) -> Self:
        return PlanBuilder()  # N08: fixed base instance does not satisfy Self


T = TypeVar("T")


class BadShared(Generic[T]):
    value: ClassVar[list[T]] = []  # N09: class variable depends on type variable
```

| Probe | Expected checker reason (not observed output) |
|---|---|
| N01–02 | Incompatible argument type for semantic ID position |
| N03 | Final name cannot be reassigned |
| N04 | Class variable cannot be assigned through an instance; frozen-model restrictions may also be reported |
| N05 | `object` does not guarantee the requested attribute |
| N06 | Normal return inconsistent with `NoReturn` |
| N07 | `assert_never` receives a reachable enum member |
| N08 | Incompatible receiver-specific return type |
| N09 | `ClassVar` cannot depend on a type variable |

Invoke the same approved checker with the same target version and no blanket error suppression. Passing commands should exit zero. The negative fixture should exit nonzero, with each marked line's intended reason represented; diagnostic wording, count and codes may vary. If one early error obscures another, move each probe to a separate temporary checker file with the needed imports and check it independently. A nonzero exit caused by a missing dependency, parse error or unrelated configuration issue is not proof of intended rejection.

```bash
python -m mypy --strict --python-version 3.13 contracts.py render.py positive.py
python -m mypy --strict --python-version 3.13 negative.py
python positive.py
```

For a separate inference probe, save `inference.py`. Run it only through the checker; the runtime form of `reveal_type` is not evidence of static inference.

```python
from typing import reveal_type

from contracts import LatencyBuilder, parse_job_id

reveal_type(parse_job_id(7))
reveal_type(LatencyBuilder().with_batch_size(4))
```

```bash
python -m mypy --strict --python-version 3.13 inference.py
```

Expected inferred types: `JobId` and `LatencyBuilder`, possibly qualified by the module name. In a checker that supports the feature, independently run D20 as an additional orientation probe and record whether the expected tuple type is recognized. The runtime-only demonstrations D02, D07, D10 and D17 are not included in the passing target; D02 demonstrates how an unsafe operation can escape static checking, whereas D07 demonstrates an intended final-reassignment violation. The lab's checker execution does not replace the learner's separate observation of illustrative scripts.

## 13. Runtime verification, debugging and engineering review

### 13.1 Independent test oracle

Before reading this test code, derive test cases from the requirement table. Runtime tests verify values, exceptions and state, not the static distinctness of two `NewType` IDs. Save as `test_contracts.py`. One test intentionally attempts normal frozen-field mutation through `setattr` to verify runtime behavior without writing an invalid assignment to the statically checked core. Introspection test calls only trusted local functions. Error checks use exception classes rather than unstable traceback wording.

```python
import unittest
from dataclasses import FrozenInstanceError, fields
from typing import get_type_hints

import render as formatter
from contracts import (
    DatasetId,
    JobId,
    JobPlan,
    JobState,
    LatencyBuilder,
    PlanBuilder,
    parse_dataset_id,
    parse_job_id,
    state_label,
)


class ContractTests(unittest.TestCase):
    def test_valid_ids(self) -> None:
        self.assertEqual(parse_job_id(7), 7)
        self.assertEqual(parse_dataset_id(9), 9)

    def test_invalid_id_representations(self) -> None:
        for raw in (True, False, "7", 7.0, None):
            with self.subTest(raw=raw):
                with self.assertRaises(TypeError):
                    parse_job_id(raw)
                with self.assertRaises(TypeError):
                    parse_dataset_id(raw)

    def test_nonpositive_ids(self) -> None:
        for raw in (0, -1):
            with self.subTest(raw=raw):
                with self.assertRaises(ValueError):
                    parse_job_id(raw)
                with self.assertRaises(ValueError):
                    parse_dataset_id(raw)

    def test_default_and_independent_builders(self) -> None:
        first, second = PlanBuilder(), PlanBuilder()
        first.with_batch_size(4)
        self.assertEqual(first.build(JobId(7), DatasetId(9)).batch_size, 4)
        self.assertEqual(second.build(JobId(7), DatasetId(9)).batch_size, 8)

    def test_failed_update_preserves_state(self) -> None:
        builder = PlanBuilder().with_batch_size(4)
        for invalid in (0, -1):
            with self.subTest(invalid=invalid):
                with self.assertRaises(ValueError):
                    builder.with_batch_size(invalid)
                self.assertEqual(builder.build(JobId(7), DatasetId(9)).batch_size, 4)
        with self.assertRaises(TypeError):
            builder.with_batch_size(True)
        self.assertEqual(builder.build(JobId(7), DatasetId(9)).batch_size, 4)

    def test_fluent_subclass_and_render(self) -> None:
        builder = LatencyBuilder()
        returned = builder.with_batch_size(4).low_latency()
        self.assertIs(returned, builder)
        self.assertIsInstance(returned, LatencyBuilder)
        plan = returned.build(JobId(7), DatasetId(9))
        self.assertEqual(formatter.render(plan), "job=7 dataset=9 batch=1")
        returned.with_batch_size(3)
        self.assertEqual(plan.batch_size, 1)

    def test_frozen_plan_and_direct_validation(self) -> None:
        plan = JobPlan(JobId(7), DatasetId(9), 8)
        with self.assertRaises(FrozenInstanceError):
            setattr(plan, "batch_size", 3)
        self.assertEqual(plan.batch_size, 8)
        with self.assertRaises(ValueError):
            JobPlan(JobId(0), DatasetId(9), 8)
        with self.assertRaises(ValueError):
            JobPlan(JobId(7), DatasetId(-1), 8)
        with self.assertRaises(ValueError):
            JobPlan(JobId(7), DatasetId(9), 0)
        with self.assertRaises(TypeError):
            JobPlan(JobId(7), DatasetId(9), True)

    def test_metadata_is_not_a_dataclass_field(self) -> None:
        self.assertEqual(JobPlan.schema_version, 1)
        self.assertEqual(
            [field.name for field in fields(JobPlan)],
            ["job_id", "dataset_id", "batch_size"],
        )

    def test_exhaustive_labels(self) -> None:
        expected = {
            JobState.QUEUED: "waiting",
            JobState.RUNNING: "executing",
            JobState.DONE: "finished",
        }
        self.assertEqual(set(JobState), set(expected))
        for state, label in expected.items():
            with self.subTest(state=state):
                self.assertEqual(state_label(state), label)

    def test_type_only_import_and_introspection(self) -> None:
        self.assertNotIn("JobPlan", vars(formatter))
        with self.assertRaises(NameError):
            get_type_hints(formatter.render)
        namespace = dict(vars(formatter), JobPlan=JobPlan)
        self.assertIs(get_type_hints(formatter.render, globalns=namespace)["plan"], JobPlan)


if __name__ == "__main__":
    unittest.main()
```

Run from the disposable directory:

```bash
python -m unittest -v test_contracts
python -m mypy --strict --python-version 3.13 test_contracts.py
```

Expected runtime result: ten test methods pass. The second command is a separate checker target for the test code; keep its result distinct from the core static fixture. The test using `get_type_hints` demonstrates the intended missing dependency and explicit resolution in a trusted namespace, not a general-purpose evaluator. `JobId(0)` and `DatasetId(-1)` are valid static labels on integer values but invalid under the lab's runtime policy. The bool size is statically compatible with `int` and is rejected at runtime by the explicit domain rule. This illustrates why both gates are required.

### 13.2 Controlled fault simulation — prove tests detect defects

Make one local change at a time to `contracts.py`; keep an untouched copy or use a local version-control diff. Do not edit the tests to accept the defect.

| Mutation | Expected failed test / oracle |
|---|---|
| Remove `or isinstance(raw, bool)` from `positive_int` | `test_invalid_id_representations`, `test_failed_update_preserves_state` and `test_frozen_plan_and_direct_validation` detect acceptance of `True` |
| Change `LatencyBuilder.low_latency` from size `1` to size `2` | `test_fluent_subclass_and_render` detects the incorrect batch size/output |
| Optional static-only change: return `PlanBuilder()` from a method annotated `Self` | Checker should reject receiver-specific return mismatch; use negative N08 as the controlled fixture rather than damaging the main implementation |

For each mutation, run the full runtime suite, capture the failures, restore the original source and rerun all ten tests. Recheck positive/negative fixtures after any final code change. A test that never fails when the requirement is violated may be insufficient. If the test fails before reaching the intended behavior (e.g., a syntax mistake), correct the mutation setup and repeat. Do not claim mutation coverage for every possible defect; these are targeted sensitivity checks.

### 13.3 Debug systematically

| Symptom | What to investigate | Repair principle |
|---|---|---|
| A job function accepts a dataset ID | Did the API use `int`, an alias or `Any`? Was the call checked? | Use separate semantic types and a typed boundary; don't label arbitrary IDs merely to silence a checker |
| `.low_latency()` reported missing after a builder call | Did the preceding method return a fixed base class annotation? | Use `Self` only if implementation preserves receiver type |
| `get_type_hints` raises `NameError` | Missing runtime type-only import, local scope or unresolved forward reference? | Use supported namespace resolution or actual import where appropriate |
| Constant contents changed despite `Final` | Was the name rebound or the object mutated? | Choose immutable value or explicit ownership if needed |
| `ClassVar` appears to be per-instance | Did an ordinary instance assignment create a shadow? | Use class ownership intentionally; review instance namespaces |
| `assert_never` is reachable | Added enum member or invalid input? | Handle all valid internal states; parse external values separately |
| `Any` hides an incompatible assignment | Does an untyped dependency return unknown data? | Establish its contract at a narrow adapter; avoid broad ignores |
| Type checker rejects recursive type | Is a forward name correctly quoted or lazily defined? Is tool compatible? | Verify baseline, alias syntax and tool configuration; don't weaken types as a shortcut |

Use the smallest reproducer, record the first meaningful diagnostic, trace actual objects and values, and inspect the declared contract. Separate a static mismatch from a runtime exception. Do not catch every exception merely to keep the program running. When a tool fails to start, record the failure as an environment blocker rather than a passing or intended failing checker case.

### 13.4 Correctness, costs and design review

The core invariants are positive numeric representations, semantic ID separation in checked callers, unchanged builder state after a rejected update, stable plan fields and complete state descriptions. Given ordinary primitive inputs of bounded size, the builder operations and validation use a fixed number of checks and assignments (constant work under unit-cost arithmetic). One plan holds three references to integer values plus normal object/dataclass overhead; no batch of data is allocated. Rendering is proportional to the length of the formatted identifiers and output; large integer conversion is not constant-cost. Actual timings and memory usage are not measured here. Checker processing occurs separately from runtime and depends on codebase size, configuration and dependencies.

Review the public contract before adding features. `NewType` reduces a class of programming errors but cannot implement database existence checks, authorization or multi-tenant isolation. Frozen dataclasses prohibit ordinary field assignments but do not protect all reachable objects or arbitrary code within the interpreter. `ClassVar` does not synchronize shared state. The enum function maps states to descriptions and deliberately does not implement a workflow engine. The formatter avoids a runtime dependency only because its current behavior permits it. A future design may prefer a shared model module and normal import if introspection is required. Record that decision and its conditions rather than applying `TYPE_CHECKING` indiscriminately.

### 13.5 Guided lab completion evidence

Deliver temporary source files, test oracle table, actual Python/checker versions, configuration and commands, positive/negative diagnostic records, runtime test logs, two mutation results, restored test log, and a short design explanation. Explain why an ID can pass type checking but fail validation; why runtime ID equality cannot prove semantic correctness; why an existing plan remains unchanged when the builder changes; and why the renderer can execute despite unresolved annotations. All G01 acceptance IDs must have evidence; blocked checker work remains pending. If you cannot explain the code without AI, reimplement the core from the contract table before proceeding.

## 14. Independent implementation and transfer to engineering practice

Attempt these problems before looking for a solution. No complete solutions are supplied. Reuse the local environment and evidence standard above. For each, write expected tests before implementation. Use only small synthetic values, standard-library code, no paid services and no unbounded recursion or large allocations. Keep files outside the curriculum tree. Stop and remediate any failed prerequisite instead of copying a generated answer.

### I01 — Semantic IDs and constants (foundational to intermediate)

**Purpose:** Apply `NewType`, `Final`, explicit aliases and positive validation. **Problem:** Model `ModelId` and `DeploymentId` as distinct integer domains, with a final default timeout of 30 seconds and a `TypeAlias` for a mapping of deployment IDs to model IDs. Build two parsing functions and a small lookup function accepting only a deployment ID and returning `ModelId | None`. The input mapping is caller-owned and must not be mutated by lookup. Use Python 3.13 and unit tests; no database, network request or deployment is performed.

Requirements: accept positive integer IDs, reject booleans and noninteger values with `TypeError`, reject nonpositive integers with `ValueError`. Lookup must return the correct model or `None` for a missing key. Use concrete types in public signatures. Static probes must reject an exchanged ID, an unlabelled integer where a semantic ID is expected, and reassignment of the final binding. Independently demonstrate that same-valued IDs compare equal at runtime. Discuss why mixed semantic domains need separate storage or a real wrapper if runtime separation is required.

Representative oracle: mapping `{DeploymentId(1): ModelId(4)}` and deployment ID 1 → model ID 4; deployment ID 2 → `None`; raw `True` → `TypeError`; raw `0` → `ValueError`. An empty map returns `None`. For ordinary dict access with small integer keys, expected average lookup work is constant; worst-case behavior and implementation details are deferred. Do not rely on runtime inspection of parameterized aliases.

Hints (in order): decide how the two ID meanings differ; write one explicit parsing helper; choose an alias only to improve readability; use a typed dictionary lookup; verify the static negative fixture separately. Deliver source, independent tests, checker logs and a one-paragraph choice between alias, NewType and class. Acceptance: all specified runtime cases pass and intended static violations are reported; no broad `Any`, casts or ignores.

### I02 — Fluent configuration and metadata (intermediate)

**Purpose:** Apply `Self`, `ClassVar`, dataclasses and ownership rules. **Problem:** Build an `EvaluationBuilder` that has a positive sample count default of 10. A subclass `QuickEvaluationBuilder` exposes `quick()` to set count to 2. `with_count(n)` must preserve the receiver's type, validate before mutation and return the receiver. `build()` creates a frozen `EvaluationConfig` containing the sample count, with a class-level version of 1 that is excluded from fields. Provide an alternative constructor on the builder accepting a positive integer (with compatible subclass constructors) and returning the receiving subclass.

Examples: `QuickEvaluationBuilder().with_count(8).quick().build()` has count 2; alternative construction on the subclass produces a subclass instance; an invalid update with `0` or `True` leaves the previous count unchanged; updating one builder leaves another unaffected; an already-built config remains unchanged; normal field assignment raises `FrozenInstanceError`. Validate ordinary direct config construction too. Do not run any actual model evaluation. Positive type fixture must establish the subclass result of the fluent method and classmethod. Negative fixture must demonstrate a base-class result incorrectly declared as `Self` and class metadata assignment through an instance.

Hints: draw a separate builder and immutable config; set the default in each builder initializer; use `cls(...)` or a compatible no-argument construction plus validated method; return the receiver from the fluent method; inspect dataclass fields and implement tests from the listed cases. Time and storage are bounded for small primitive inputs, with no data allocation beyond model objects. Deliver source, tests, checker evidence and an explanation of why `Self` does not imply immutability or object identity. Acceptance: all stated cases pass, separate fixtures show the intended type contracts, no unneeded inheritance beyond the one meaningful subclass.

### I03 — Exhaustive reporting with a type-only dependency (challenging)

**Purpose:** Combine `Never`, `NoReturn`, forward references, recursive alias awareness and `TYPE_CHECKING`. **Problem:** Build a `ReportState` enum (`PENDING`, `READY`, `FAILED`) and a dataclass holding a synthetic report name and state. Place these definitions in `report_models.py`. Place a formatter in `report_display.py` with postponed annotations and a type-only import of the report model. The model module owns the exhaustive state-description logic (for example, expose it through a small model method). The formatter calls that behavior and reads the model's name, returning `name: state-description`; it must not reference the enum name at runtime unless it is imported normally. Choose fixed descriptions: pending → `waiting`, ready → `available`, failed → `error`. A separate raw-state parser must raise `ValueError` through a `NoReturn` helper for unsupported external strings, without displaying raw data in errors.

Add a recursive alias for a **trusted**, acyclic, bounded integer tree and a pure counting function that counts integer leaves. Limit your test trees to depth 4 and no more than 20 nodes; `[]` → 0, `[1, [2, 3]]` → 3. Use no `eval`, untrusted annotation evaluation, arbitrary recursion or external packages. Discuss whether you would use a data model or explicit structural validation for an external report tree. Keep the nested-tree helper separate from the formatter; it is a secondary contract exercise, not a reason to introduce unnecessary report inheritance.

Expected cases: all three enum descriptions correct; invalid raw state → `ValueError`; `Report("demo", READY)` → `demo: available`; missing runtime type-only name yields expected `NameError` on `get_type_hints`; a trusted supplied namespace or a documented normal-import redesign resolves it. Negative static fixture: introduce one extra enum member and omit its description; require an exhaustiveness error. Another negative probe should use the recursive alias with an incompatible leaf. Positive fixture should check the formatter and nested-tree helper. If the checker is unavailable, record predicted diagnostics and mark the static gate pending. Hints: start with a transition-free state mapping; keep the parser separate; prove exhaustiveness before adding a model; defer annotations for the formatter; test normal execution and introspection independently; choose a base case for recursion. Deliver source, tests, checker logs, a dependency diagram and written rationale. Acceptance: satisfy all stated oracles without blanket suppression or unnecessary runtime dependency cycles.

### 14.1 Real engineering applications

| Domain | Concrete application and limitation |
|---|---|
| Software/backend engineering | Separate tenant, user and order IDs with semantic types; authentication and database integrity are separate controls |
| Data engineering | Type dataset and pipeline run IDs, name nested schemas and avoid unnecessary imports in pure formatters; validate incoming records explicitly |
| DevOps/SRE | Use named final defaults and finite operation states in local automation; runtime configuration, resource limits and secret management remain mandatory |
| ML and MLOps | Preserve model-builder subtype contracts, distinguish experiment/checkpoint IDs and model job states; enforce actual shape, dtype, model availability and compute quotas elsewhere |
| Generative AI and agent engineering | Distinguish tool-call IDs from conversation IDs and exhaustively handle local tool statuses; type labels cannot prevent prompt injection, authorize actions or validate tool results |
| AI infrastructure/platform engineering | Keep contracts between planners and adapters explicit, reduce accidental ID mix-ups, and keep import dependencies minimal; typing does not optimize GPU memory or inference latency by itself |

Stage project 05 (inventory management) can use distinct stock/item identifiers and class metadata; project 06 (reusable Python validation library) can separate typed internal contracts from raw validators; projects 07–10 can reuse configuration and state contracts, without assuming this lesson establishes concurrency, streaming or production deployment competence. The Module 11 project integrates static and runtime contract checks after the remaining lessons. Do not start those full projects prematurely.

### 14.2 AI-assisted coding verification

First implement an exercise unaided from its requirements. If using AI afterward, ask for a narrow review, not for replacement of all type hints or tests. Inspect each proposed change, compare the type and runtime contracts, and independently verify checker diagnostics. In particular, watch for replacing `object` with `Any`, relabeling arbitrary values using `NewType`, hiding missing imports under `TYPE_CHECKING`, removing an `assert_never`, changing a return annotation to satisfy a checker without changing the implementation, or weakening tests. Do not paste credentials, private source or real data into external tools. Review suggested commands and dependencies before execution. Preserve independent test oracles and negative fixtures. Rerun tests after edits and explain the final design without AI assistance.

## 15. Knowledge assessment — attempt before checking references

Answer in your own words before running experiments. Write predicted static and runtime outcomes where relevant. No answer key for the independent implementation tasks is supplied.

1. Why does `object` accept arbitrary values without allowing arbitrary method calls? How is `Any` different?
2. Explain why assigning an `Any` result to `name: str` does not convert or validate it.
3. Compare `opaque(x: object) -> object` and `identity(x: T) -> T` when called with a string.
4. Distinguish `None`, `NoReturn` and `Never` using one normal function and one always-raising function.
5. What happens statically and at runtime if an enum member is added but `assert_never` is reached for that member?
6. Explain the difference between appending to a final list and rebinding its name.
7. Why is a `Final` annotation not a security boundary? What additional representation might prevent ordinary mutation?
8. Why can `ClassVar` be read through an instance but should not be assigned through it? What might Python do anyway?
9. Why is `ClassVar[list[T]]` invalid for a generic class? What state-ownership problem can arise even without a checker?
10. Compare a type alias, `NewType` and a real wrapper class in terms of static distinction, runtime representation and validation.
11. Predict the runtime identity and static type of `JobId(raw)` when `raw` is an integer. What happens to the static type after ordinary integer addition?
12. Why is `JobId(-1)` not sufficient to prove a valid positive job ID? Why must you consider bool when accepting integers?
13. In a fluent subclass, why does annotating an inherited method as `-> Self` differ from annotating it as `-> BaseBuilder`? Does `Self` imply the same object is returned?
14. When is a classmethod returning `cls(...)` an unsuitable implementation of a receiver-specific factory contract?
15. Explain why a quoted forward reference and a future annotation import can avoid a definition-time error in Python 3.13. Do they also defer ordinary assignment expressions?
16. Why can a function with a type-only import run successfully while `get_type_hints` fails? What changes if a framework resolves the annotation at registration time?
17. Why does a recursive type alias not prove that traversal terminates? What assumptions bound the tree example's time and recursion space?
18. Compare `Sequence[T]`, `list[T]` and a variadic `tuple[*Ts]` for interface precision. When is the last form unnecessary?
19. Why does runtime execution of `assert_type` not prove static correctness? What evidence is needed instead?
20. Explain which annotation evaluation assumptions change between Python 3.13 and 3.14, and why checker target configuration is insufficient to establish runtime compatibility.

For code-reading review, choose D02, D05, D07, D10, D12 or D17. Change one requirement and predict what the interpreter and checker should do before executing the safe portion. If a check contradicts your prediction, explain the cause, correct the implementation or contract, and record the actual observation. Use the independent exercises as holdout tasks; do not modify their oracles to fit your first implementation.

## 16. Lesson mastery gate and downstream handoff

This is a lesson-level acceptance checklist subordinate to the approved shared standards and module completion gate. It does not certify the entire category. Mark each criterion verified only when you can show the corresponding evidence.

| Gate | Required independent evidence |
|---|---|
| L11.04-01 | Explain `Any` vs `object` vs `T`, and write a safe broad-input function plus a meaningful negative static probe |
| L11.04-02 | Correctly use `NoReturn` and `Never`, show a complete enum mapping and detect the omitted member in a checker |
| L11.04-03 | Demonstrate `Final` reassignment rejection statically and allowed mutable-content behavior at runtime |
| L11.04-04 | Explain and verify class versus instance ownership, including dataclass field exclusion |
| L11.04-05 | Implement distinct IDs, reject cross-domain use statically, and validate actual value policy separately |
| L11.04-06 | Implement fluent and alternative-constructor `Self` contracts; defend the subclass guarantee and test object/state behavior |
| L11.04-07 | Explain explicit and recursive aliases, forward references, evaluation timing and bounded recursion; show a trusted introspection result |
| L11.04-08 | Demonstrate a type-only dependency, normal runtime operation, expected resolution failure and a documented resolution strategy |
| L11.04-09 | Explain generic interface selection, inference limitations, variadic orientation and version/tool compatibility |
| L11.04-10 | Complete G01, all runtime tests, intended checker diagnostics, two controlled defects and restored test run |
| L11.04-11 | Complete I01–I03 independently with tests and defend the design, including one corrected defect and one deliberate trade-off |

**Pass rule:** all applicable required criteria evidenced, no unresolved critical correctness or safety defect and no static suppression used to mask a failed requirement. If a checker or required environment is unavailable, the corresponding criteria are blocked rather than passed. Remediate the smallest missing prerequisite, rerun related checks and repeat the gate. Do not infer completion from elapsed time or from reading a reviewed lesson.

Record evidence using the applicable approved completion-evidence template when available. At minimum include:

```text
Lesson: 11.04 — advanced typing essentials
Learner / date:
Python version and platform:
Checker version, target version, configuration:
Temporary workspace and source revision or checksum:
Demonstration IDs: predicted and observed outputs:
G01 acceptance IDs and actual evidence:
Runtime command, exit code, test counts and failure details:
Static positive command/result:
Negative cases N01–N09: expected and observed diagnostic/reason:
Inference probes: expected and observed types:
Mutations, failed oracle, restoration and retest:
Independent exercises, source and own test oracles:
Design decision and alternative rejected:
Security/compatibility assumptions and known limitations:
AI assistance used and independent review performed:
Gate status: verified / pending / blocked (per criterion)
```

Keep evidence free of sensitive values. A checker invocation is not proof of runtime behavior and a passing test suite is not proof of static correctness. You should be able to reconstruct a small contract from the requirements, explain it line by line, diagnose a deliberate violation and defend the simplest correct design without AI.

### Next lesson (only after the applicable gate)

`05-modern-generics-typeddict-and-type-parameter-syntax.md` introduces native Python 3.12+ type parameters and aliases, plus dictionary shape contracts. Carry forward explicit type relationships, the difference between aliases and semantic types, the distinction between annotation evaluation and normal expressions, and the rule that a typed contract is not automatic runtime validation. Later lessons will revisit inference, narrowing, callable interfaces and boundary checks in their own technical depth.
