# Module 11 — Python Typing and Interface Contracts: Practice Questions

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C03-Object-Oriented and Advanced Python Programming/`  
**Module:** `11-Python-Typing-and-Interface-Contracts/`  
**File:** `practice-questions.md` (module root)  
**Baseline:** Python 3.13; one configured static checker (mypy or Pyright).  
**Purpose:** Independent practice, transfer, diagnostic reasoning and preparation for the existing module completion gate.

## 1. How to use this question bank

Start with the [module README](README.md), then complete the relevant lessons in the order given there. This file is a formative assessment bank, not an additional project, a replacement completion policy, or a hidden answer key. It does not certify mastery. The six questions originating in the category roadmap are identified in the coverage map; the remaining questions and synthetic cases extend that starting bank. No complete solutions or review answers are provided.

**Before executing or consulting AI:** write your answer, sketch any object/alias relationships, predict runtime behavior and separately predict static behavior. For each prediction state the condition, branch, expected type, value or exception, and reason. If the result depends on a checker or version, say so rather than inventing a diagnostic. Then write a minimal local experiment and compare the observations with your predictions. Preserve the first attempt, including mistakes. Correct your reasoning, not merely the code.

For conceptual questions, give a definition, mechanism, one suitable use, one limitation, and a counterexample when relevant. For code-reading questions, trace statements in order, distinguish declared type from runtime class and checker-inferred type, record aliases and mutation, and identify whether execution reaches each statement. For diagnostic exercises, save the supplied fragment unchanged in a separate intended-negative fixture; predict every targeted incompatibility, then use the actual checker to record its output. Repair a separate copy, preserve the original test oracle, and rerun the relevant checks. Do not run checker-only snippets as part of the passing runtime suite. Some are intentionally statically invalid, even though the Python syntax is valid.

For implementation questions, create a disposable local workspace outside the curriculum tree. Write a contract and independent test expectations before implementing; test successful, missing, malformed, boundary and failure cases as applicable. Use meaningful `unittest` assertions, not a test that merely calls a function. Keep runtime tests that deliberately violate annotations separate from the passing strict checker target, but include them in the appropriate runtime suite. Compare direct observations of invalid-input rejection with positive and negative checker evidence. Use `assert` only as an experiment/test, not as validation of external inputs.

### 1.1 Suggested progression and effort

| Phase | Questions | Suggested practice time | Evidence |
|---|---|---:|---|
| Foundation | B01–B33 | 60–90 min | Written explanations and short syntax sketches |
| Intermediate | I01–I22 | 90–150 min | Predictions, traces, separate checker logs and repaired copies |
| Advanced | A01–A11 | 3–5 h | Independent programs and behavioral/static tests |
| Integration | P01–P04 | 2–4 h | Small transfer designs, code, independent contract evidence |
| Review | V01–V06 | 30–60 min | Review record, proposed disposition and retest plan |

These are suggested estimates for the full bank, not official course hours or an additional mandatory completion threshold. Spread the work over multiple sessions alongside the owning lessons. Start with a small subset, remediate gaps, and revisit a fresh variant without notes. Full assessment requirements remain in [completion-gate.md](completion-gate.md). Practice should not be counted twice as both independent transfer evidence and a guided exercise merely because they resemble one another.

### 1.2 Environment and boundaries

Use the isolated environment and checker policy already defined in the [project guide](Projects/README.md) and completion gate. Use a supported patch release of Python 3.13. The previously selected mypy teaching pin is `1.15.0`; this is not a latest-version recommendation. Verify the installed version, approved dependency source and effective configuration. If a different compatible checker or version is authorized, record the adaptation and actual diagnostic categories. No network calls, model API, real personal data, paid service, elevated privileges or production credentials are necessary. Use local synthetic values and small bounded data; do not run downloaded code from unknown sources. Temporary files and logs belong in your practice workspace, not in the original curriculum tree.

From the practice workspace with the selected virtual environment active (or its interpreter explicitly invoked), verify:

```bash
python --version
python -m pip --version
python -m mypy --version
```

For the standalone checker exercise workflow, use a local configuration consistent with the project:

```ini
[mypy]
python_version = 3.13
strict = True
show_error_codes = True
warn_unused_ignores = True
```

Create `trace_i01.py` from I01, `negative_i02.py` from I02 and `repaired_i02.py` from your independently corrected I02 copy, before using these representative commands. Substitute actual filenames for later exercises. These commands are proposed learner actions, not claims of checker outcomes.

```bash
python trace_i01.py
python -m mypy --config-file mypy.ini negative_i02.py
python -m mypy --config-file mypy.ini repaired_i02.py
```

For implementation tasks, create `tests/` and actual test modules first; verify discovery is nonempty and exercises the intended implementation, then run:

```bash
python -m unittest discover -s tests -v
python -O -m unittest discover -s tests -v
```

Record command, target files, actual output, exit status, interpreter and checker versions. For a shell, capture the exit status immediately after the native command using the platform-appropriate mechanism (`echo $?` in POSIX shells; `$LASTEXITCODE` in PowerShell). A missing checker is a blocker for static evidence, not an excuse to invent checker messages. Runtime experiments may still be completed. If using Pyright, use equivalent configured targets instead of mypy commands. Mypy flags and diagnostic wording can vary by release. Do not treat a runtime `reveal_type` message as the static result.

## 2. Lesson-to-question navigation

Study in the roadmap's prerequisite-aware order. The authoring sequence placed M11.10 earlier; the recommended study sequence below remains unchanged. Follow links for explanations **after** your first attempt. The future [module study roadmap](roadmap-Python-Typing-and-Interface-Contracts.md) is the scheduled final support file.

| Lesson and source | Foundation | Trace and diagnostic | Advanced transfer |
|---|---|---|---|
| [M11.01 — Annotations, Optional, unions and collections](SC01-Type-Annotations-Aliases-and-Generics/01-annotations-optional-union-and-collection-types.md) | B01–03 | I01–02 | A01 |
| [M11.02 — Type aliases and generics](SC01-Type-Annotations-Aliases-and-Generics/02-type-aliases-and-generics-with-typevar.md) | B04–06 | I03–04 | A02 |
| [M11.04 — Advanced typing essentials](SC01-Type-Annotations-Aliases-and-Generics/04-advanced-typing-essentials.md) | B07–09 | I05–06 | A03 |
| [M11.05 — Modern generics and TypedDict](SC01-Type-Annotations-Aliases-and-Generics/05-modern-generics-typeddict-and-type-parameter-syntax.md) | B10–12 | I07–08 | A04 |
| [M11.03 — Narrowing, overloads and literals](SC02-Type-Narrowing-Overloads-and-Advanced-Type-Semantics/03-type-narrowing-overloads-and-literal-types.md) | B13–15 | I09–10 | A05 |
| [M11.11 — Variance, Annotated, TypeGuard and TypeIs](SC02-Type-Narrowing-Overloads-and-Advanced-Type-Semantics/11-type-variance-annotated-typeguard-and-typeis.md) | B16–18 | I11–12 | A06 |
| [M11.06 — Protocols and dependency inversion](SC03-Protocols-Interfaces-and-Callable-Contracts/06-protocols-interfaces-and-dependency-inversion.md) | B19–21 | I13–14 | A07 |
| [M11.07 — Structural/nominal typing and test doubles](SC03-Protocols-Interfaces-and-Callable-Contracts/07-structural-vs-nominal-typing-and-protocol-test-doubles.md) | B22–24 | I15–16 | A08 |
| [M11.08 — Diagnostics, Any, object and cast](SC04-Type-Checker-Diagnostics-and-Runtime-Validation/08-type-checker-diagnostics-any-object-and-cast.md) | B25–27 | I17–18 | A09 |
| [M11.09 — Runtime validation versus static checking](SC04-Type-Checker-Diagnostics-and-Runtime-Validation/09-runtime-validation-vs-static-type-checking.md) | B28–30 | I19–20 | A10 |
| [M11.10 — ParamSpec and callable interfaces](SC03-Protocols-Interfaces-and-Callable-Contracts/10-param-spec-and-typing-callable-interfaces.md) | B31–33 | I21–22 | A11 |

Integration: [Typed Validation Contracts](Projects/01-typed-validation-contracts.md), P01–P04 and V01–V06. The six roadmap starter questions correspond to B02, B16, B18, B26, B22 and B28. They are retained as questions; review answers remain withheld until after independent attempts. In particular, P01–P04 are transfer practice, not replacements for existing project acceptance IDs or the A01–A03 formal independent transfer exercises in the completion gate. Question IDs in this file are local to the practice bank.

## 3. Foundation — concepts, syntax and terminology (B01–B33)

### M11.01 — Annotation foundations

**B01 — Three separate claims.** What are a variable annotation, parameter annotation and return annotation? Write one example of each. Explain the difference between the annotation, the runtime type of the object and a checker-inferred type. Can a syntactically valid program violate an annotation? Describe one way to verify each claim.

**B02 — Optionality.** What does `Optional[int]` mean versus an optional argument? Write signatures representing a required non-nullable argument, a required nullable argument, and an omittable nullable argument. For each, predict whether omission, `None`, and `0` are permissible, separately at static and runtime binding levels.

**B03 — Collection contracts.** Compare `list[int]`, `tuple[int, ...]`, `tuple[str, int]`, `dict[str, list[int]]`, and `set[str]`. Write a function signature for a lookup returning either a matching record or `None`. Identify what is and is not guaranteed by the element annotations. How would you distinguish a missing key from an existing key mapped to zero? Why might `bool` be a concern when the domain expects quantities?

### M11.02 — Aliases and generics

**B04 — Aliases versus domain identities.** What does a traditional assignment alias such as `Scores = dict[str, int]` communicate? Contrast with a new class and `NewType`. Would two differently named aliases of the same dictionary type automatically become incompatible? Propose two meaningful aliases and explain when introducing them would harm readability.

**B05 — Type relationships.** Define generic programming and `TypeVar` in your own words. Compare functions returning `object`, `Any`, or the same `T` as their input. Sketch a generic function that preserves an input element type, and specify its empty-input behavior. What relationship would a checker infer at two distinct call sites? Why isn't `T` an ordinary argument value?

**B06 — Bounds and constraints.** Compare an unconstrained type variable, `TypeVar('T', bound=str)` and a type variable constrained to `str` or `bytes`. Consider a subclass of `str`: what information may be retained or promoted when a type variable is solved? Sketch a generic class storing a single value; explain why its methods should share the class's type parameter rather than each declaring an unrelated parameter.

### M11.04 — Advanced essentials

**B07 — Names, instances and semantic roles.** Explain `Final`, `ClassVar`, `NewType`, and `Self`. Choose which would express a shared unit label, a configuration constant, distinct user/job IDs, and a fluent method returning its receiver. Which are static restrictions and which require additional behavioral implementation? Can a frozen dataclass containing a list guarantee deep immutability?

**B08 — Unreachable cases.** Compare `Never`, `NoReturn`, and `None` as return annotations. Give a plausible exhaustive finite-state example and describe why `assert_never` belongs at an impossible branch. What happens if an unsupported runtime value reaches the supposedly impossible branch? Why should a public parser still reject invalid values explicitly?

**B09 — Annotation evaluation.** Explain a forward reference, a recursive type alias, and `TYPE_CHECKING`. Describe the import problem that a type-checking-only import may avoid and the problem it may introduce for runtime introspection. Distinguish `TypeAlias` from modern `type` syntax, and explain why you might avoid a variadic type parameter (`TypeVarTuple`) for a simple fixed-shape record. What changes about annotation evaluation when opting into future annotations on Python 3.13, and why should you not evaluate untrusted annotation expressions?

### M11.05 — Modern generics and typed dictionaries

**B10 — Modern syntax.** Translate an identity function from `TypeVar` syntax into Python 3.12+ type-parameter syntax, then sketch a generic class and generic alias. Where are the modern type parameter names visible? Explain why a type-parameter bound is not a runtime constraint enforced by calling the function. What interpreter minimum is required for the new syntax, even with future annotations?

**B11 — Keys versus values.** Compare `TypedDict`, a homogeneous ordinary dictionary, and a dataclass. Distinguish `Required`, `NotRequired`, `total=False`, and a nullable value. Write the shape of a record with a required string identifier, a required nullable integer, and an omittable non-nullable note. List the permitted key-presence cases without confusing missing with `None`.

**B12 — Boundaries and compatibility.** What does a `TypedDict` declaration establish for a checker? Can an ordinary dict produced from an external payload have extra keys or wrong values at runtime? Can `isinstance` validate it against the `TypedDict` class? Describe a migration to modern generics while maintaining a legacy interpreter target. Distinguish backporting a typing API from backporting Python grammar.

### M11.03 — Type refinement and overloads

**B13 — Narrowing evidence.** Define a union and control-flow narrowing. For a function accepting `int | str | None`, explain what facts are learned from an explicit `is None` test, `isinstance(value, str)`, and an ordinary truthiness test. Which falsy values might a programmer discard accidentally? Distinguish narrowing a reference from converting its referent.

**B14 — Literal contracts.** What does `Literal['raw', 'label']` express that `str` does not? Design a mode-dependent API and a tagged result union. What static and runtime evidence is needed to establish safe behavior? Explain why a runtime value from an external string field still needs validation.

**B15 — Overloading.** Compare a union result with overload variants that relate input and output. What must the implementation accept and return relative to its variants? Why can putting a broad variant before a narrow one be problematic? Explain the difference between typing overloads and runtime dispatch; where does runtime branching actually occur?

### M11.11 — Variance and custom narrowing

**B16 — Mutable containers.** Why is `list[int]` not assignable to `list[object]`? Draw an alias diagram and show the consequence of allowing the assignment, then consider a read-only `Sequence` interface. Distinguish the static interface's read-only nature from physical immutability of the underlying object.

**B17 — Producers, consumers and metadata.** Define covariance, contravariance and invariance. Give one producer and one consumer example, and explain the direction of substitution for callable parameters and returns. Compare explicit variance declarations and modern variance inference. What does `Annotated[int, 'nonnegative']` add, and who must interpret the metadata? Is the value actually validated?

**B18 — Custom predicates.** How does `TypeIs` differ from `TypeGuard`? Explain compatibility of the target with the input, positive and negative branches, and why a subset test such as nonempty strings is a risky promise for `TypeIs[str]`. How can alias mutation invalidate the narrowed knowledge? Specify a predicate test plan that checks true positives, true negatives, false positives and false negatives.

### M11.06 — Protocols and dependency inversion

**B19 — Interface contracts.** Define software interface, duck typing and structural subtyping. Sketch a protocol with a `get(name: str) -> int` operation. Can an unrelated class satisfy it without inheritance? Why does method compatibility require more than an attribute with the same name?

**B20 — Dependency direction.** Describe a high-level inventory availability service that directly constructs its own storage adapter, and redesign the dependency relationship using composition and a small protocol. Where should selection of the concrete adapter occur? Distinguish dependency inversion as a design relationship from constructor or parameter injection as a mechanism. When would a concrete dependency be simpler?

**B21 — Narrow interfaces and invariants.** Compare a read-only property in a protocol with a writable attribute. Discuss which operations a consumer should be allowed to perform. Specify behavior for missing records, zero quantity and provider failure, including exception propagation. What could a signature-compatible but incorrect provider do, and how would tests expose it?

### M11.07 — Nominal typing and test doubles

**B22 — Nominal versus structural.** How do `Protocol` and ABC differ? Compare declared inheritance, abstract implementation requirements and implicit structural compatibility. What can a runtime `isinstance` check against a runtime-checkable protocol establish, and what does it leave unproved? Include the distinction between methods and data attributes for `issubclass` checks.

**B23 — Test doubles.** Explain the roles of a dummy, stub, fake, spy and mock at an awareness level. Select a double for a fixed document response, a small in-memory repository, and recording the number of calls. What would be lost if the tests never exercised the actual local adapter? Do not introduce a mocking framework merely to count calls.

**B24 — Substitutability.** Describe a common behavioral contract for a fake document reader and a real UTF-8 file reader. Define results for empty text, missing document, oversized text and invalid encoding where applicable. Which tests can be shared and which belong only to the I/O adapter? Explain why a double must not invent success when the real adapter's contract requires an error.

### M11.08 — Diagnostics and type escapes

**B25 — Diagnostic categories.** Explain how a checker uses declarations, inferred types and control-flow information. Give separate examples of an assignment, argument, return, missing-member and union-related incompatibility. Describe how you would record source location, category and root cause before repairing each one. Why might checker versions disagree in wording or precision?

**B26 — Cast and validation.** Why can a `cast` be wrong at runtime? Contrast `Any`, `object`, narrowing, `cast(int, x)` and `int(x)`. Discuss a situation where a cast is defensible and the evidence it would require. Why should an unchecked incoming payload not be cast into a validated domain model?

**B27 — Configuration and stubs.** Compare runtime `.py` modules, `.pyi` stubs and inline annotations. How can missing imports or untyped dependencies propagate `Any`? Define a justified targeted suppression and its review/removal condition; contrast it with a blanket ignore. What would you record about interpreter, checker, environment, dependencies and configuration to reproduce a reported error?

### M11.09 — Validation boundaries

**B28 — Independent evidence.** What evidence proves both runtime validation and static contract? Give examples of a checker-accepted but domain-invalid record and a statically rejected expression that still executes in Python. What would each result establish? Why is a runtime test that accepts only correct inputs insufficient to establish rejection behavior?

**B29 — Domain invariants.** Distinguish parsing, validation, coercion, normalization and construction. Compare strict exact-type policies and a deliberately documented coercive policy. Design a nested record contract with required keys, numeric bounds, uniqueness and ownership. How can mutable nested lists undermine a validated object? Why is freezing the outer model not sufficient for mutable contents?

**B30 — Safe errors and resources.** Design a bounded JSON request boundary with explicit policy for unknown keys, duplicate keys, invalid encoding, malformed syntax and non-standard numeric constants. Explain what a schema library might do and what it would not automatically guarantee. What must happen before a queue admission or external callback? Why is returning a raw exception or unbounded input representation in logs risky?

### M11.10 — Callable interfaces

**B31 — Function contracts.** Define first-class functions, higher-order functions and closures. Compare `Callable[[int], str]`, `Callable[..., str]` and a callback protocol specifying keyword-only arguments. Explain parameter-kind compatibility and why accepting a broader input type and returning a narrower type may be compatible with a callable requirement.

**B32 — ParamSpec and Concatenate.** Explain what a `ParamSpec` relates across callable types. Contrast a signature-preserving wrapper using `P.args` and `P.kwargs` with one using only `Callable[..., R]`. When is `Concatenate` useful for a leading positional context argument? What does it not support as an arbitrary signature transformation?

**B33 — Four callable contracts.** Distinguish static call compatibility, actual Python argument binding, metadata/introspection, and behavioral preservation. Can `functools.wraps` alone make a defective forwarding wrapper correct? Describe how you would separately verify one invocation, keyword argument forwarding, return identity, and exception propagation. When is a synchronous wrapper's return not proof that deferred work completed?

## 4. Intermediate — trace, predict and diagnose (I01–I22)

Each odd-numbered question includes a small executable runtime experiment. Predict its output before running; a runtime counterexample is deliberately included where needed and any expected exception is caught. Each even-numbered question is a checker-only intended-negative fixture: Python syntax is valid, but at least one static incompatibility is intentional. Identify errors without running these files; exact diagnostic codes are deliberately not supplied. Keep your repairs in separate files. Do not count absence of errors caused by a weakened configuration as a repair.

### I01 — Optional values and aliasing (runtime; M11.01)

```python
from typing import Optional

def display(value: Optional[int] = None) -> str:
    if not value:
        return "missing"
    return str(value)

stock: dict[str, list[int]] = {"P": [0, 3]}
other = stock["P"]
other.append(7)
print(display(), display(0), display(3))
print(stock["P"], other is stock["P"])
```

Predict the three results of `display`, the list contents and identity test. Draw the dictionary-to-list reference diagram before and after the append. The intended contract is that only `None` means missing; identify the defect, make an independent repair and test all three calls. Does changing the annotation alone enforce the new policy? Describe how you would isolate a copy if independent list ownership were required.

### I02 — Assignment, argument and return mismatch (checker only; M11.01)

```python
def total(values: list[int]) -> int:
    return "5"

quantity: int = "4"
result = total([1, "2"])
```

Identify each targeted incompatibility; for the return, preserve a numerical sum contract rather than hard-code the expected value. Decide whether the string values should be rejected or parsed in a separate boundary function; the declared internal API expects integers. Repair the fixture without `Any`, cast or ignores, add tests with empty and mixed input where applicable, and document actual positive/negative checker results.

### I03 — Generic storage and identity (runtime; M11.02)

```python
from typing import Generic, TypeVar
T = TypeVar("T")

class Box(Generic[T]):
    def __init__(self, value: T) -> None:
        self.value = value

    def get(self) -> T:
        return self.value

a = Box([1, 2])
b = a.get()
b.append(8)
print(a.get(), a.get() is b)
print(Box("ok").get())
```

Predict the two printed lines and the inferred value types at the call sites. Does the generic wrapper copy its argument? If the class promises ownership isolation, what extra contract and tests are needed? Explain whether choosing `Box[object]` for every caller would preserve the same static information. Add checker-only `assert_type` calls in a separate positive fixture and record actual analysis.

### I04 — Constraints and generic result (checker only; M11.02)

```python
from typing import TypeVar
Text = TypeVar("Text", str, bytes)
T = TypeVar("T")

def join_pair(left: Text, right: Text) -> Text:
    return left + right

def first(items: list[T]) -> T:
    return items[0]

wrong = join_pair("x", b"y")
count: int = first(["red", "blue"])
```

Predict which uses violate the generic relationships. Explain why accepting independent union-typed parameters would not convey the same contract. Repair the call sites by preserving the intended homogeneous input types. After M11.05, translate `first` into modern syntax in a new file and design an explicit empty-list policy with tests; explain how the policy changes the return contract, if at all. Use a separate passing fixture for both valid generic instantiations.

### I05 — Advanced static forms at runtime (runtime; M11.04)

```python
from typing import Final, NewType, ClassVar, Self

JobId = NewType("JobId", int)
raw_id = 9
identifier = JobId(raw_id)
DEFAULT: Final[list[int]] = [1]
DEFAULT.append(2)

class Base:
    calls: ClassVar[int] = 0

    def touch(self) -> Self:
        Base.calls += 1
        return self

class Child(Base):
    pass

item = Child()
print(identifier is raw_id, type(identifier).__name__)
print(DEFAULT, item.touch() is item, Base.calls)
```

Trace the value and identity of `identifier`, the list mutation, the class-level counter and receiver. Explain how `NewType` differs from runtime construction, whether `Final` restricts list mutation, and what `Self` conveys for `Child.touch`. Predict how the checker would react if `DEFAULT` were rebound or an instance tried to assign a `ClassVar`. Test those changes in a separate negative fixture, not in the original program.

### I06 — Domain identity and static restrictions (checker only; M11.04)

```python
from typing import ClassVar, Final, NewType, Self
JobId = NewType("JobId", int)
DatasetId = NewType("DatasetId", int)
LIMIT: Final[int] = 10
LIMIT = 20

def load_job(job: JobId) -> int:
    return int(job)

load_job(DatasetId(7))

class Runner:
    kind: ClassVar[str] = "local"

    def reset(self) -> Self:
        return Runner()

Runner().kind = "remote"
```

Identify the independent errors and explain the contract of the receiver-specific return. Repair the code with an intentional job ID, a single constant definition, correct shared state ownership and a reset operation consistent with subclass identity. Do not simply remove the annotations. Add a subclass caller and demonstrate the desired inferred type separately. As a follow-up, design an exhaustive enum-handling function with a deliberate omitted member and use `assert_never` to obtain checker evidence.

### I07 — Typed dictionary presence and modern generics (runtime; M11.05)

```python
from typing import TypedDict, NotRequired

class Event(TypedDict):
    name: str
    score: int | None
    note: NotRequired[str]

type Events = list[Event]

def head[T](values: list[T]) -> T:
    return values[0]

records: Events = [{"name": "m", "score": None}]
first = head(records)
first["note"] = "local"
print(first is records[0], "note" in records[0])
print(first["score"] is None, type(first).__name__)
try:
    print(isinstance(first, Event))
except TypeError:
    print("TypeError")
```

Trace the key additions, aliases, score state and the final type check. Distinguish the absence of `note` before mutation from a present null score. Predict the generic return type of `head`. Explain why the dictionary shape annotation does not copy or validate the record. In a new file, implement an explicit ownership policy and compare it with this trace.

### I08 — Key requiredness and incompatible values (checker only; M11.05)

```python
from typing import TypedDict, Required, NotRequired

class Payload(TypedDict, total=False):
    job: Required[str]
    attempts: NotRequired[int]
    label: str | None

missing: Payload = {"attempts": 2}
null_attempts: Payload = {"job": "a", "attempts": None}
extra: Payload = {"job": "a", "unknown": 3}
```

Predict the intended diagnostic on each assignment and classify requiredness independently of nullability. Can the same underlying mapping still be constructed at runtime? Repair the fixtures so they meet the existing declared shape, then write a separate raw-object parser specification that rejects unknown keys and does not mistake an omitted value for null. Distinguish static excess-key checking on a literal from the broader structural assignability rules for typed dictionaries.

### I09 — Union control flow and overload implementation (runtime; M11.03)

```python
from typing import Literal, overload

@overload
def render(n: int, mode: Literal["label"]) -> str: ...
@overload
def render(n: int, mode: Literal["raw"]) -> int: ...
def render(n: int, mode: str) -> str | int:
    if mode == "label":
        return f"n={n}"
    if mode == "raw":
        return n
    raise ValueError("unsupported mode")

print(render(0, "label"), render(0, "raw"))
try:
    render(4, "other")
except ValueError as exc:
    print(type(exc).__name__, str(exc))
```

Predict outputs and exception behavior; the invalid-mode call is intentional runtime evidence, not a passing-checker example. Determine the inferred return type of each valid call and explain what the overload declarations do not do at runtime. Write a separate positive fixture, a negative mode fixture, and an independent assertion for each exact return type. Consider how a mode variable of type `str` differs from a supported literal union. The lab's business rule for input `n` is separate from the mode contract.

### I10 — Overload ordering and unsafe union access (checker only; M11.03)

```python
from typing import Literal, overload

@overload
def describe(x: str) -> str: ...
@overload
def describe(x: Literal["size"]) -> int: ...
def describe(x: str) -> str | int:
    return 4 if x == "size" else x

size: int = describe("size")

def length(value: str | None) -> int:
    return len(value)
```

There are multiple issues in this design; inspect both overload reachability and semantic overlap. Do not assume reordering alone solves unsafe overlap when a broad parameter can contain the narrow case and the return types disagree. Choose a revised truthful interface (for example, a finite literal contract or a broad union result), preserve runtime behavior where specified and document any intentional API restriction. Fix the nullable length contract with an explicit missing-value policy. Check valid and invalid callers independently.

### I11 — Unsound narrowing and metadata (runtime; M11.11)

```python
from typing import Annotated, TypeGuard, TypeIs, get_type_hints

Count = Annotated[int, "nonnegative"]
def echo(n: Count) -> Count:
    return n

def all_text(items: list[object]) -> TypeGuard[list[str]]:
    return all(isinstance(item, str) for item in items)

def has_text(value: object) -> TypeIs[str]:
    return isinstance(value, str) and bool(value)

items: list[object] = ["a"]
alias = items
if all_text(items):
    alias.append(3)
    print(items)
    try:
        print(items[-1].upper())
    except AttributeError:
        print("AttributeError")
print(has_text(""), echo(-2))
print(get_type_hints(echo)["n"] is int)
```

Draw both references and predict the mutation and failure. Explain whether the `all_text` observation was valid before mutation and why it is no longer sufficient afterward. Assess both branches of the `has_text` promise, including the empty string. Compare default introspection with `include_extras=True` in a fresh experiment. Propose a safe immutable snapshot design and tests that independently expose both unsound assumptions. A guard's acceptance by a checker is not evidence of correct predicate behavior.

### I12 — Variance and incompatible narrowing target (checker only; M11.11)

```python
from collections.abc import Callable, Sequence
from typing import TypeIs

numbers: list[int] = [1, 2]
objects: list[object] = numbers
read_only: Sequence[object] = numbers

def handle_text(value: str) -> int:
    return len(value)

accept_object: Callable[[object], int] = handle_text

def wrong_target(value: list[object]) -> TypeIs[list[str]]:
    return all(isinstance(item, str) for item in value)
```

Identify the intended incompatibilities and the valid control assignment. Show a hypothetical mutation counterexample for the list relation. Explain the callable's substitution requirement and the target-compatibility restriction of `TypeIs`; distinguish it from the possible `TypeGuard` declaration. Repair each with the smallest accurate type or design. Do not change every parameter to `Any`. Provide a pair of independent predicates over stable inputs and record branch inference using the selected checker.

### I13 — Injected dependency and behavioral mismatch (runtime; M11.06)

```python
from typing import Protocol

class Reader(Protocol):
    def read(self, key: str) -> int: ...

class Memory:
    def __init__(self) -> None:
        self.calls = 0

    def read(self, key: str) -> int:
        self.calls += 1
        return 0

class Other:
    def read(self, key: str) -> int:
        return 8

def available(reader: Reader, key: str) -> bool:
    return reader.read(key) >= 0

memory = Memory()
print(available(memory, "a"), memory.calls)
print(available(Other(), "a"))
```

The business contract says strictly positive stock is available. Predict the results and the call count before fixing anything. Which function depends on the protocol, and where is the concrete choice made? Is either provider's declared signature incompatible? Write a contract test that catches the business-rule bug and another that detects a substituted or twice-invoked provider. Repair the consumer while leaving both providers interchangeable.

### I14 — Method compatibility and writable member (checker only; M11.06)

```python
from typing import Protocol

class Source(Protocol):
    count: int
    def get(self, key: str) -> int: ...

class Bad:
    count: bool = True
    def get(self, key: int) -> str:
        return str(key)

class NoCount:
    def get(self, key: str) -> int:
        return 1

first: Source = Bad()
second: Source = NoCount()
```

Explain the three member-level mismatches in `Bad` and the missing member in `NoCount`. For the writable attribute, consider a consumer assigning an arbitrary integer. If the consumer needs only to read a count, propose an alternative property-based interface and assess whether it changes the assignment relation. Preserve the expected `get` operation. Create one valid unrelated provider and a contract test independent of static assignability.

### I15 — ABC versus runtime-checkable protocol (runtime; M11.07)

```python
from abc import ABC, abstractmethod
from typing import Protocol, runtime_checkable

class NominalReader(ABC):
    @abstractmethod
    def read(self) -> str: ...

@runtime_checkable
class Reader(Protocol):
    def read(self) -> str: ...

class Unrelated:
    def read(self) -> int:
        return 17

class Incomplete(NominalReader):
    pass

item = Unrelated()
print(isinstance(item, Reader), isinstance(item, NominalReader))
print(item.read(), type(item.read()).__name__)
try:
    Incomplete()
except TypeError:
    print("TypeError")
```

Predict each line. Does the runtime protocol check establish the return type? Why can an incomplete explicit subclass be different from an unrelated object? Explain the evidence needed before treating `item` as a legitimate reader. Design a real/fake shared contract test that checks the return type and value, not merely member presence. Record any version-specific runtime behavior separately.

### I16 — Structural and nominal assignment (checker only; M11.07)

```python
from abc import ABC, abstractmethod
from typing import Protocol

class ReaderABC(ABC):
    @abstractmethod
    def read(self) -> str: ...

class Reader(Protocol):
    def read(self) -> str: ...

class Fake:
    def read(self) -> str:
        return "fixture"

class Wrong:
    def read(self) -> int:
        return 1

structural: Reader = Fake()
nominal: ReaderABC = Fake()
incompatible: Reader = Wrong()
```

Predict which declarations are valid and which are not. Explain whether adding explicit inheritance is necessary for the structural case. If a framework actually demands the nominal ABC, design a legitimate adapter or subclass and justify the integration cost. Repair the wrong-return provider without replacing the consumer's expected contract. Design tests for a fixed successful result and a specified failure; a fake-only test cannot establish I/O adapter behavior.

### I17 — Cast, narrowing and runtime type (runtime; M11.08)

```python
from typing import cast, Any

raw: object = "12"
claimed = cast(int, raw)
print(claimed is raw, type(claimed).__name__)
if isinstance(raw, str):
    print(raw.lower(), int(raw))

unknown: Any = raw
try:
    unknown.missing_operation()
except AttributeError:
    print("AttributeError")
```

Trace identity, runtime type, conversion and unavailable operation. Predict what a checker knows about `claimed`, `raw` inside the conditional, and `unknown`. Explain the difference between static permission and runtime success. Write a corrected boundary contract for either an accepted exact integer or a documented decimal-string conversion; do not silently combine the two policies. Add a case for an input that cannot be converted.

### I18 — Root-cause diagnostic repair (checker only; M11.08)

```python
def measure(value: object) -> int:
    return len(value)

def consume(value: str | None) -> str:
    return value.upper()

class Item:
    def __init__(self) -> None:
        self.name = "item"

record = Item()
record.quantity = 4
amount: int = measure(3)
```

Find the intended static errors, separating the incorrect body of `measure` from a legal call to its declared broad input boundary. Decide whether `measure` should accept only strings or explicitly validate a broad object; defend your choice and update the call contract accordingly. Choose a policy for `None` and explicitly declare legitimate object fields instead of suppressing member errors. Compare the diagnostic log before and after repair. Explain why a successful type check of `measure(3)` alone says nothing about its behavior.

### I19 — Frozen model without domain validation (runtime; M11.09)

```python
from dataclasses import dataclass

@dataclass(frozen=True)
class Batch:
    label: str
    values: list[int]

raw = [1, 2]
batch = Batch("", raw)
raw.append(-1)
print(batch.label == "", batch.values, batch.values is raw)
try:
    setattr(batch, "label", "changed")
except AttributeError as exc:
    print(type(exc).__name__)
```

Predict the mutation and the error class. The intended domain requires a nonempty label and a stable nonnegative sequence. Explain what freezing actually restricts here and which invariant is not enforced. Propose a trusted immutable output shape and an explicit constructor/boundary validation strategy. Write independent tests for direct construction, alias mutation, negative items and missing label. Explain which of those failures static annotations cannot express.

### I20 — Static shape failures versus runtime-only failures (checker only; M11.09)

```python
from typing import TypedDict

class Row(TypedDict):
    sku: str
    qty: int

def send(row: Row) -> int:
    return row["qty"]

send({"sku": "S"})
send({"sku": "S", "qty": "3"})
send({"sku": "S", "qty": True})
send({"sku": "", "qty": -3})
```

The intended domain rejects booleans, negative quantities and empty SKUs. Which calls have ordinary static shape/type incompatibilities, and which can type-check but violate domain rules? Record actual checker results and then build a separate runtime parser test matrix for all four cases. Do not force an incorrect checker diagnostic for a semantic-invalid but type-compatible value. Describe why altering `Row` to accept all inputs would be the wrong repair for a trusted consumer.

### I21 — Metadata does not establish forwarding (runtime; M11.10)

```python
from collections.abc import Callable
from functools import wraps
from inspect import signature
from typing import ParamSpec, TypeVar
P = ParamSpec("P")
R = TypeVar("R")

def instrument(fn: Callable[P, R]) -> Callable[P, R]:
    @wraps(fn)
    def wrapped(*args: P.args, **kwargs: P.kwargs) -> R:
        fn(*args, **kwargs)
        return fn(*args, **kwargs)
    return wrapped

calls: list[int] = []
def scale(value: int, *, factor: int) -> int:
    calls.append(value)
    return value * factor

wrapped = instrument(scale)
print(wrapped(3, factor=2), calls)
print(signature(wrapped) == signature(scale))
```

Predict the result, exact call sequence and introspection comparison. The wrapper is required to invoke the target once. Identify why a correct signature and correct result can still conceal a behavioral defect. Write tests for exactly-one invocation and propagation of a known exception instance, then repair without losing parameter relationships. This is callable-contract practice, not completion of TYP-07.

### I22 — Callable protocols and preserved parameter shape (checker only; M11.10)

```python
from collections.abc import Callable
from typing import Protocol, ParamSpec, TypeVar
P = ParamSpec("P")
R = TypeVar("R")

class Scorer(Protocol):
    def __call__(self, n: int, *, weight: int) -> int: ...

def positional(n: int, weight: int, /) -> int:
    return n * weight

def transparent(fn: Callable[P, R]) -> Callable[P, R]:
    return fn

def score(n: int, *, weight: int) -> int:
    return n * weight

wrong_callback: Scorer = positional
wrapped = transparent(score)
wrapped(2, 3)
wrapped(2, weight="3")
```

Explain the incompatibility of a positional-only function with a keyword-only caller requirement, and the two invalid wrapped calls. Repair the callback interface and call sites, preserving the keyword-only contract. Provide a passing checker fixture for the repaired callback and return type. Explain why replacing the wrapper's parameter contract with `Callable[..., R]` can conceal these errors rather than repair them. Sketch a `Concatenate` signature to bind a leading positional context, without claiming it can remove arbitrary keyword-only parameters.

## 5. Advanced — independent implementation and engineering choices (A01–A11)

The following tasks transfer each lesson to a new local problem. They are specifications rather than starter implementations. Complete them one at a time, in separate practice files; do not overwrite the integrated project or the original lessons. Each task has a measurable contract, examples and verification requirements. Example outputs are acceptance oracles, not implementation answers. Record your own test predictions before writing code. All examples are synthetic. The limits here are task-specific and do not revise the project requirements.

### A01 — Typed metric lookup (M11.01)

**Problem and contract.** Implement `read_metric(metrics: dict[str, int], key: str) -> int | None` and `label_metric(value: int | None, *, unit: str = "count") -> str`. A missing key returns `None`; an existing zero is not missing. The label for a missing value is `"missing"`; a present value is formatted as the decimal value, a space and the supplied unit. The mapping is a trusted typed internal input; no coercion, mutation or network access. Do not introduce an unnecessary domain class.

**Inputs and expected examples:** `{"seen": 0, "done": 4}`, keys `seen`, `done` and `unknown`, and units `"count"` and `"rows"`. Results for lookups are `0`, `4`, and `None`; labels for `0` with `rows` and missing with any unit are `"0 rows"` and `"missing"` respectively.

**Verification:** include empty mapping, zero, missing, explicit unit, omitted unit, unchanged mapping, and a checker-only wrong mapping item or incorrect nullable use. Compare a version with truthiness-based defaulting against the zero case. Supply a typed source file, tests, positive and negative checker records, and a concise explanation of where runtime validation would belong if the mapping came from an external source. Complexity: reason about the single lookup without asserting an unconditional worst-case constant bound for arbitrary dictionaries.

### A02 — Generic stable selection (M11.02)

**Problem and contract.** Design a generic helper `pick_last` over a nonempty `tuple[T, ...]`, returning the last item of type `T`; raise `ValueError("empty input")` for an empty tuple. Design a `Box[T]` whose accessor returns the stored reference, not a copy. Supply one legacy generic signature and a separate modern equivalent. For an additional operation that combines two text values, choose a type-variable constraint or bound and explain why that choice accurately describes the operation.

**Inputs and expected examples:** `(1, 8)` returns `8`; `("m", "n")` returns `"n"`; an empty tuple raises the specified exception. A box containing a synthetic list returns the very same list. The text operation should accept two `str` or two `bytes` values and reject mixing them in a checker fixture, if that is the contract you choose.

**Verification:** use two distinct types and an identity-bearing object; add tests for empty tuple, object identity, mutation through a returned alias and unsupported mixed text at the typed boundary. Check two inferred return types without forcing them through `Any`. State why generics do not validate element values, and compare the cost and semantics of aliasing versus copying. Do not insert a runtime element-type validator merely because a generic type parameter exists.

### A03 — Domain identifiers and safe configuration builder (M11.04)

**Problem and contract.** Create distinct static `TaskId` and `RunId` identities using `NewType` over `int`. Accept a `TaskId` at an internal lookup API. Create a fluent builder with a method that sets a retry count from 0 through 5 inclusive and returns its receiver using `Self`; reject invalid values with a fixed `ValueError` message. Use a `ClassVar` to label the kind of builder and a `Final` module-level default. Add an enum of two allowed local modes and a separately typed exhaustive handler. Do not perform retries; this is configuration only.

**Examples:** a valid subclass builder retains identity after a setting of 0 or 5; invalid inputs `-1`, `6`, `True` and `"2"` must not update it (exact built-in int policy at the boundary; test intentional incompatible calls outside the positive checker fixture). A wrong ID category must be a static error. Explain whether ID construction by itself rejects a negative number, and choose explicit validation for any positive-ID domain rule you add.

**Verification:** test prior state preservation on failure, subclass `Self` relation, shared versus per-instance state, and one missing enum branch in a checker-only exhaustiveness fixture. Draw the builder ownership relationship. In a separate two-file experiment explain a forward reference that is available only under `TYPE_CHECKING`; record what happens when introspecting it without providing the missing runtime name. Do not evaluate annotations originating in unknown external code. No complete class implementation is supplied.

### A04 — Typed event envelope (M11.05)

**Problem and contract.** Define a typed dictionary with required `event: str`, required `duration_ms: int | None` and `NotRequired[str]` field `note`. `parse_event(raw: object)` must return a fresh typed dictionary containing exactly the accepted fields, or raise `ValueError` with a fixed safe message. Accept exact built-in dict with exact string keys, exact nonempty event string, duration `None` or exact nonnegative int, and, if present, exact string note (empty note allowed); reject extra keys. Do not mutate the incoming object. Define a modern generic `Envelope[T]` typed dictionary with a single required `data: T` field and a helper extracting its value. No extra schema dependency.

**Examples:** `{"event": "eval", "duration_ms": None}` is accepted with no note; explicit `"note": ""` is accepted and retained. Missing `duration_ms`, `"note": None`, `duration_ms=True`, negative duration and an unknown key fail. A valid returned envelope preserves its data's declared type.

**Verification:** test all these cases, wrong outer container, input identity versus fresh output, and mutation of the returned dictionary not affecting the input. Create separate checker-positive and checker-negative literals, including a missing required nullable field. Include a traditional equivalent for the generic extraction helper and specify the minimum interpreter versions for your code and any alternative API. Justify TypedDict at the dictionary boundary versus a frozen dataclass for an internal stateful invariant. Do not treat `isinstance(raw, Event)` as a validation strategy.

### A05 — Tagged result and mode-dependent formatting (M11.03)

**Problem and contract.** Define a tagged union of two typed dictionaries, one with `kind: Literal["ok"]` and integer field `count`, the other with `kind: Literal["error"]` and a safe error code. A function accepting this union must return a user-visible string with a fixed format: success `"count=N"`, failure `"error:CODE"`. Design a separate formatting API for an already validated count, supporting literal modes `"plain"` (returns int unchanged) and `"text"` (returns decimal str). Unsupported runtime modes raise `ValueError("unsupported mode")`. Express the valid call/return relationships using overloads.

**Examples:** a success count of zero gives `"count=0"`; an error code `"missing"` gives `"error:missing"`; formatting 0 in plain and text modes yields `0` and `"0"` with different runtime types. Mode `"unknown"` must fail rather than default. The tagged result is a trusted internal value, not an arbitrary raw dictionary parser.

**Verification:** include each branch, zero, invalid mode, exact runtime types, and checker-inferred return types from valid literal calls. Add checker-only wrong-mode, wrong-return-assignment and incorrect tagged-field cases. Show that removing the runtime mode check or exchanging the return types is detected by a meaningful test. Explain how a broad `str` overload could conflict with literal-specific return types. Do not rely on runtime overload dispatch.

### A06 — Sound predicates and stable text snapshots (M11.11)

**Problem and contract.** Implement a `TypeIs[str]` predicate over `object` that recognizes strings according to `isinstance(value, str)`, including empty strings and string subclasses. Separately implement `TypeGuard[list[str]]` over `list[object]` to inspect all current items. Create a local `snapshot_text(raw: object) -> tuple[str, ...]` boundary accepting only exact built-in list of at most 20 exact built-in strings, each at most 32 characters; return a fresh tuple snapshot, or raise `ValueError("invalid text batch")`. Empty list and empty string are valid. No mutation or normalization. This snapshot exercise assumes single-threaded, stable input while checking and copying; it is not a concurrent security sandbox.

**Examples:** `[]` gives `()`, `["", "z"]` gives `("", "z")`; `["a", 2]`, tuple input, an over-limit list, a string subclass and an overlength string fail. An accepted list changed afterward does not change the tuple. Introduce an `Annotated` alias with limit metadata as a design aid, but do not imply that metadata enforces the limit.

**Verification:** independently exercise the predicate on empty/nonempty strings, subclass strings, integers, `None`, and a list. Verify positive/negative inference for `TypeIs` versus true-only narrowing for `TypeGuard` using suitable union/list parameters. Create an intended-negative variance fixture involving a mutable list, a covariant `Sequence` and a callable with too-narrow parameters. Include a semantic counterexample to the list predicate after alias mutation and an independently tested stable snapshot. Reason about linear validation work, size limit, ownership and the limits of a static read-only view. Do not conflate the exact-type snapshot policy with the broader predicate's declared truth condition.

### A07 — Replaceable feature availability provider (M11.06)

**Problem and contract.** Define a narrow `FeatureSource` protocol exposing `get_count(key: str) -> int`. Implement two local representations of the same synthetic feature counts (a dictionary and a tuple of key/count pairs). A consumer accepts an injected provider, calls it exactly once, and returns whether a feature has strictly positive count. Missing keys raise `KeyError`; provider errors propagate unchanged. Provider constructors receive trusted small fixtures with nonnegative integers; declare duplicate-key policy for the tuple representation, and enforce it or document it as an explicit precondition. The consumer does not construct either adapter internally.

**Examples:** `alpha=0`, `beta=2`, no `gamma`. Expected availability `False`, `True` and a `KeyError` respectively. Both providers must agree for these fixtures. No external feature-store service.

**Verification:** design a shared behavior test and a call-count/identity test for each injected provider; supply a deliberately incompatible method signature in a negative checker fixture. Add a failing provider and check error identity. Draw the dependency arrows and specify the composition location. Explain the trade-off between dictionary lookup, bounded tuple search, and an unnecessary abstract interface on a trivial pure function. If you extend the interface with a count property, explain when writable versus read-only is necessary; do not add methods unrelated to the consumer's need.

### A08 — Real adapter, fake and spy under one contract (M11.07)

**Problem and contract.** Design `TextSource` with `read() -> str` and a consumer returning the number of characters in one read. The real local adapter reads a learner-owned synthetic UTF-8 file, using a bounded binary read of at most 129 bytes to detect a violation of the 128-byte maximum before decoding, strict UTF-8 decoding, no modification of bytes and deterministic file closure. The fake implements the same successful/missing/oversized contract with local synthetic bytes or a documented simulation of the declared error. For this task specify one common error type or explicit mapping of expected I/O failures; choose and document the exception contract before implementing. A spy records read attempts without changing behavior. Use `tempfile.TemporaryDirectory` for authorized file fixtures only; never accept arbitrary external filesystem paths or claim this lab prevents symlink/path attacks.

**Examples:** bytes for `"é"` decoded as UTF-8 yield one character but two bytes; empty file yields zero characters; 129 ASCII bytes must fail; missing file and invalid byte sequence must follow the documented failure policy. One successful consumer call performs exactly one read.

**Verification:** exercise real and fake adapters using one shared contract test where applicable, plus real-adapter tests for decoding, limit and cleanup. Test an invalid encoding case without logging raw contents. Compare a nominal ABC design with an implicit protocol design and explain which constraint is actually necessary. Write an unrelated provider with an incompatible return type for a checker-only failure and a controlled runtime presence-check experiment. Include a test that fails if the consumer reads twice, and demonstrate cleanup after success and failure. Do not use fake-only success to claim real I/O correctness.

### A09 — Typed legacy adapter and diagnostic remediation (M11.08)

**Problem and contract.** In an isolated practice folder, create a local synthetic legacy `.py` module exposing `fetch_limit(key)` that returns one of `None`, a nonnegative integer, or malformed data. Provide a truthful sibling `.pyi` declaring `fetch_limit(key: str) -> object`. The typed adapter returns a validated `int | None`: `None` means missing, zero is valid, exact nonnegative integers are allowed, anything else raises `ValueError("invalid limit")`. No broad ignores or unchecked cast. One adapter call must invoke the dependency exactly once; use small in-memory fixtures.

**Examples:** local responses `None`, `0`, `3`, `True`, `"3"`, `-1`. The first three pass and the rest fail. A missing input key may yield `None` if the legacy module's declared behavior explicitly says so; no silent fallback for dependency exceptions.

**Verification:** check the positive source with the stub in place; separately test actual runtime behavior of the `.py` implementation and a deliberately incompatible signature/unsafe attribute use in negative fixtures. Compare the actual checker behavior when the stub is absent versus present; tool import settings may affect the observation. Identify and correct the root cause of one `Any` leak without weakening the checker. Demonstrate `cast` identity with a safe synthetic value, not a cast used to skip parsing. Document the genuine dependency/stub relationship, exact version and config, and explain when a narrowly scoped suppression could be justified, without adding one merely to demonstrate syntax.

### A10 — Nested, bounded evaluation request (M11.09)

**Problem and contract.** Design a new local parser for a bytes payload representing an evaluation run. Maximum 512 bytes. Decode strict UTF-8 and parse JSON; reject malformed syntax, duplicate keys (including nested duplicates), nonstandard constants and extra/missing keys. The exact top-level shape is `{"run": str, "samples": list}`. `run` is nonempty; samples are 1–5 dicts with exact fields `{"id": str, "score": int}`. Each ID is nonempty and unique in the run; scores are exact built-in ints in 0–10 inclusive. Return a frozen domain model containing immutable sample values in a tuple. Use a fixed safe error code policy and document precedence; no raw payloads in error messages. A consumer appends the model to a local queue only after the full parse succeeds. Restrict experiments to small synthetic byte fixtures; the byte limit is not a complete security or memory sandbox. Handle parsing failure and excessive nesting errors with your documented safe boundary policy.

**Examples:** `{"run":"r1","samples":[{"id":"s1","score":0}]}` encoded as bytes produces a model with one sample and score zero; score `true`, `11`, duplicate `id` values across samples, duplicate JSON keys, invalid UTF-8, missing fields, empty list and unknown keys must be rejected. Queue remains unchanged on every failed request. An empty run name is invalid. No coercion or implicit default.

**Verification:** include a case with score 10, 512-byte valid payload constructed by adding legal JSON whitespace if needed, 513-byte payload rejection before decode, malformed nested data, duplicate keys, invalid constants, and direct model construction where the domain invariant requires it. Verify immutable ownership, normal and optimized runtime suites, and positive static contracts versus intended-negative shape/type calls. Add a spy queue or local call counter to detect a side effect before validation completes. If you compare Pydantic, keep it an optional separate experiment with a pinned compatible version and explicit strict/coercive settings; the standard-library solution remains sufficient. Document resource and logging limitations.

### A11 — Typed synchronous wrapper and bound context (M11.10)

**Problem and contract.** Implement a typed `counted` helper that accepts `Callable[P, R]` and a caller-owned local counter, returning `Callable[P, R]`, or returns a pair containing the typed wrapper and a fresh counter. Declare the ownership policy so that tests can observe the count without changing the target call signature. Preserve positional-only, positional-or-keyword and keyword-only calls, the result object and original ordinary exception. Count one attempt per call, one success per normal return, and one failure per ordinary `Exception`; no retry, no swallowed exception, no logging arbitrary arguments. Specify the treatment of process-control exceptions separately rather than catching `BaseException` indiscriminately. The state is local, single-threaded and synchronous. Add a second helper binding a leading positional context using `Concatenate[Context, P]`; the remaining parameter relationship is preserved and the captured context identity is retained.

**Examples:** wrap a callable `combine(a: int, /, *, b: int) -> int`, with `combine(2, b=5)` yielding `7`; preserve identity if a target returns a mutable sentinel. A deliberately failing target raises the exact synthetic exception supplied to it. A bound context target receives the original context and one invocation, not a copy. `combine(a=2, b=5)` and `combine(2, 5)` are intended-negative checker cases for the wrapped contract.

**Verification:** create actual positive/negative checker fixtures, runtime binding tests, one-call and exception identity tests, counter isolation test, and metadata/introspection comparison. Use `wraps` only when the advertised signature genuinely represents the wrapper; for a context-binding adapter explain how blindly exposing the original signature could mislead. Demonstrate a defect in forwarding or duplicate invocation and detect it with a test. This task is a preliminary callable exercise; repeat the project wrapper stretch after M12.05 before asserting TYP-07 acceptance. Deferred generator/coroutine execution, comprehensive decorator design, asynchronous instrumentation and concurrency are outside this task.

## 6. Integrated practical transfer (P01–P04)

These independent drills combine multiple lessons. They complement the [original project brief](Projects/01-typed-validation-contracts.md); do not replace its specified `StockRow`, `StockRecord`, `Validator`, `receive`, batch, lookup or acceptance contracts. Preserve existing TYP-01–08 and EXT-01–05 evidence separately. Choose a transfer drill after you can explain the associated advanced questions. For each drill, start from a blank file and write your own tests; if working alone, reserve a few fresh input variations until after implementation, then run them without changing the expected behavior to match a defect.

### P01 — Dataset metadata boundary and independent contract

**Scenario.** A local experiment registry receives untyped dataset descriptors. Define a dictionary boundary and a frozen internal model for `dataset: str` (nonempty exact string), `rows: int` (exact nonnegative integer), and optional `split` field restricted to `Literal["train", "test"]` when present. Preserve the distinction between absent split and invalid explicit null; choose a model representation that retains that semantic distinction or document why a nullable internal field represents absence after validation. Exact built-in dictionaries and exact string keys only; reject unknown keys and all invalid types. A consumer accepts a validator protocol, delegates once and returns a model. Provide an unrelated local fake with an explicitly shared behavior contract.

**Acceptance examples:** valid `{"dataset":"d1","rows":0}`; valid `{"dataset":"d1","rows":2,"split":"test"}`; missing `rows`, `True`, `"2"`, negative rows, `split=None`, `split="dev"`, extra key and non-dict are rejected. Input remains unchanged. The real parser and fake agree on the declared shared consumer cases; test a known exception path and identity of the returned model.

**Tasks:** draw the dependency and ownership diagram; define exact signatures, structured shape, model invariants, error vocabulary, and policy precedence. Implement without unjustified casts, `Any` or broad suppression. Design a negative static fixture for invalid key/value or validator signature and at least one semantic-invalid but statically compatible case. Verify the actual parser as well as the fake. Record normal and optimized runtime tests, static-positive and intended-negative outputs, and one controlled defect experiment. Explain where a real registry would need persistence or authorization, but do not implement them. Cross-reference TYP-01–06, TYP-08 and EXT-04–05 as concepts practiced, not passed project acceptance.

### P02 — Typed batch transform and optional lookup

**Scenario.** A local analytics component applies an injected transformation to a tuple of raw synthetic inputs, up to 12 items. It returns a tuple preserving the transform's output type, processes left to right once each, propagates the first exception unchanged and does not return a partial result. Reject over-limit input before callback execution. Callbacks are pure for the functional contract; local spies used by tests may observe call order. This is not transactional rollback. Design an optional lookup over validated immutable records that returns the first matching object or `None`. Distinguish a missing record from a present record whose numerical field is zero.

**Acceptance examples:** two valid inputs transformed to strings return a tuple of strings; an integer-transform produces a tuple of integers with the same order. An empty tuple gives an empty tuple without invoking the callback. At 12 items, process all; at 13, reject before any invocation. A failure on item 2 prevents item 3. For repeated identifiers, return the first matching object by identity; absent match returns `None`. Define the local record and identifier contract explicitly.

**Tasks:** implement a generic function, positive inference fixtures for two distinct output types, negative incompatible callback and unsafe optional access fixtures, and an independent runtime test for each case. Explain covariance/contravariance at the callback and sequence boundary, and why a mutable shared result container could be unsafe. Detect the controlled defect that moves the bound check after callback execution. Record algorithmic work in terms of number of processed items plus callback cost; do not claim a time or memory speedup without measurement. Relates to EXT-01–03, TYP-05 and TYP-08; it does not change the integrated project's 100-item limit.

### P03 — Offline provider contract review

**Scenario.** A model-evaluation consumer accepts a provider of local synthetic status reports. Provider input is a nonempty run identifier (trusted internal `str`), output a tagged `ok`/`error` union. `ok` includes integer score 0–10; `error` includes one fixed safe code from a declared finite set. Unknown run identifiers follow the declared error-result policy; unexpected provider exceptions propagate unchanged, and the consumer calls the provider exactly once. Use an in-memory adapter and a scenario-based fake; optional real local adapter reads a learner-created UTF-8 fixture with a documented 256-byte limit, strict decode and temporary workspace cleanup. No remote model or credential.

**Acceptance examples:** successful score 0 remains a successful result; a missing run returns the chosen documented error tag/code, not success with zero; a failing provider is invoked once and raises its original exception. Malformed tagged output is not valid data simply because a method's signature claims it is. Define where such external output would be validated; distinguish an internal provider contract violation from a user request error.

**Tasks:** design the protocol, tagged union, consumer narrowing and contract tests for real local behavior and fake behavior; if the optional file adapter is added, test its failure paths separately. Add an invalid provider signature, deliberately lying predicate, and one broad-except fallback defect; determine which should be detected statically, which by runtime tests and which require both. Compare a nominal ABC alternative with implicit conformance and justify the smallest useful interface. Document dependency direction, behavior, error identity, ownership, test limitations and cleanup. Relates to TYP-04–06 and TYP-08 and EXT-03–05.

### P04 — Type-checking incident investigation and callable reuse

**Scenario.** A colleague or AI-assisted coding tool reports that a local typed adapter is now "fixed" because strict checking exits successfully. The patch changes the raw boundary from `object` to `Any`, replaces a validated model constructor with an unchecked cast, adds a global missing-import ignore, and uses a wrapper annotated `Callable[..., R]`. The wrapper calls the target twice and replaces any `ValueError` with a new exception. No evidence has been supplied that the checker examined the intended source set or that the previous tests were preserved.

**Tasks:** write a review rejecting or accepting each change on its technical merits, and identify separate static, runtime and evidence failures. Create your own tiny reproducible examples rather than editing the real project first. Show how a precise truthful `.pyi` can isolate a legacy dependency, how a runtime boundary can establish a model invariant, and how a callable contract can preserve the original parameter relationship. Test one correct call, one invalid static call, one failing target, and exact invocation count. Explain why metadata, annotations, nonzero checker exit and a test count are individually insufficient. Propose a small root-cause repair, rerun positive and negative fixtures and unchanged runtime tests; document whether the issue was solved, failed or blocked. Do not execute unknown AI-supplied commands or install unverified packages. This is review and callable preparation only: TYP-07 still belongs to the post-M12.05 revisit. Relates to TYP-04, TYP-06, TYP-08 and EXT-03–05.

## 7. Verification and engineering judgment (V01–V06)

These scenarios prepare you to defend the project and apply the existing [completion gate](completion-gate.md). State evidence, missing evidence, risks, and a proposed status. Do not treat this file as authorizing a new progression decision. Where you mention G01–G09, use their exact definitions in the completion gate. Every scenario below is hypothetical; none describes an actual learner result.

**V01 — Distinguish three kinds of failure.** A positive checker fixture exits successfully, a negative fixture exits with a missing-import error, and a runtime test accepts `qty=True` despite the strict domain rule. Which observations count toward S01, S02 and runtime acceptance, and which do not? Which project acceptance IDs are affected? Explain the difference between `bool` as a static subtype and the declared exact-integer runtime rule. Write a remediation and rerun plan that does not hide the known runtime failure while waiting for the checker.

**V02 — Diagnostic triage and reproducibility.** A colleague runs mypy from a system interpreter rather than the project environment; the checker appears to accept a wrong validator return signature. Another colleague enables global `ignore_missing_imports` and removes a negative fixture. Explain how you would identify the actual module resolution, checker version, target files and configuration, then recover the missing test. Specify what evidence would show the intended N04/N05 failure and the repaired copy passing. Do not infer from a nonzero status alone that a particular diagnostic occurred. Explain what must be recorded if the selected checker is not available.

**V03 — Meaningful test sensitivity.** For the integrated project, inspect the six M01–M06 experiments in the existing brief. Choose two and design an independent test oracle before introducing a defect in a disposable copy. Propose one additional regression that could survive a superficial test, such as returning a new equal model when identity preservation is required. Describe baseline, mutation, targeted observed failure, restoration and full-suite rerun evidence. Why is a mutation that introduces an unrelated import failure not persuasive? Explain how you would detect deleted tests, altered assertions, over-mocking and skipped discovery.

**V04 — Type refinement under changing state.** A shared mutable list was narrowed by a correctly implemented `TypeGuard` at one moment, but a collaborator changes it before the consumer reads it. Another guard uses `TypeIs[str]` while rejecting empty strings. Explain how the promised type relationship can become unsafe, and design independent counterexamples. Compare a local immutable snapshot, an ownership convention and a read-only protocol. Identify what each approach can and cannot guarantee; choose a minimal design for a single-threaded bounded ingestion component. Do not claim that an interface annotation is a synchronization mechanism.

**V05 — Safety, resources and compatibility.** A proposed project enhancement uses Python 3.12 type syntax while declaring Python 3.10 support, accepts unlimited records, logs raw invalid input, and silently coerces strings to numbers. Review the proposal against the existing curriculum and project contracts. Decide which changes require a documented migration or revised contract and which are defects under the current requirements. Explain how to keep tests synthetic, bounded, locally authorized and reproducible. Identify the smallest changes necessary to keep the current project valid. Do not install a backport expecting it to alter the interpreter parser.

**V06 — Readiness is not completion.** Suppose runtime tests pass, but actual static diagnostics are unavailable; later the checker is installed and all core G01–G09 evidence is independently reviewed, while TYP-07 is still scheduled after M12.05. Finally suppose the revisit passes, but upstream approval is still unavailable. For each of these three hypothetical states, use the completion gate's status vocabulary, list evidence or approval still needed, and distinguish content authorship, curriculum freeze, core learner readiness, full project acceptance and authorized progression. Explain why an authored question bank or completed self-rating is not independent mastery evidence.

## 8. Cross-check coverage, independent evidence and remediation

### 8.1 Transfer and verification matrix

| Skill family | Main question IDs | Evidence to bring to the existing gate |
|---|---|---|
| Optional, unions, collections, aliasing | B01–03, I01–02, A01 | Written trace, zero/missing tests, precise type contract |
| Generics, aliases, bounds and constraints | B04–06, I03–04, A02, P02 | Two inferred outputs, identity/empty-policy tests, intended-negative fixture |
| NewType, Self, Final, ClassVar, Never and references | B07–09, I05–06, A03 | Domain ID/static restrictions, subclass return, runtime invariant, exhaustive branch test |
| Modern syntax, dictionary shapes and presence | B10–12, I07–08, A04 | Minimum version, missing/null tests, typed dictionary fixtures and ownership evidence |
| Narrowing, overloads, Literal and tags | B13–15, I09–10, A05, P03 | Valid inferred outputs, overlap review, invalid-mode runtime test |
| Variance, metadata and custom narrowing | B16–18, I11–12, A06, V04 | Substitution argument, positive/negative branch evidence, alias mutation counterexample |
| Protocols, interface design and composition | B19–21, I13–14, A07, P01 | Dependency diagram, real/fake contract and injected identity/count test |
| Nominal/structural typing, ABC and doubles | B22–24, I15–16, A08, P03 | Shared and adapter-specific tests, limited runtime checks, substitution decision |
| Checker diagnostics, cast, Any/object, stubs | B25–27, I17–18, A09, P04, V02 | Actual diagnostic log, root-cause repair, stub/runtime separation, no unsafe type escapes |
| Validation and domain modelling | B28–30, I19–20, A10, P01, V01 | Invalid/boundary tests, fresh immutable model, safe errors and no premature side effects |
| Callable contracts, ParamSpec and Concatenate | B31–33, I21–22, A11, P04 | Parameter preservation, binding/metadata distinction, one-call and exception identity tests |
| Engineering integrity, compatibility, evidence | P01–04, V01–06 | Test integrity, reproducible runs, defensible trade-offs and accurate status |

### 8.2 Evidence worksheet (copy to your disposable practice notes)

| Field | Learner record — leave blank until attempted |
|---|---|
| Question ID, owning lesson and date | |
| First independent answer / prediction | |
| Assumptions and contract | |
| Intended static result and rationale | |
| Intended runtime result and rationale | |
| Reference/alias trace or dependency sketch | |
| Source revision and files examined | |
| Actual interpreter, checker and dependency versions | |
| Command, target, actual result and exit status | |
| Expected diagnostic site versus observed diagnostic | |
| Independent test oracle and counterexample | |
| Observed mismatch and root-cause explanation | |
| Repair and evidence of restored behavior | |
| AI or external help used, and independent re-attempt | |
| Remaining uncertainty / status | |

Use the project's existing seven-file evidence package when recording actual project acceptance; this worksheet is a lightweight practice aid, not an approved replacement for `completion-evidence-template.md` or the shared review standards. Keep only necessary synthetic values and redact environment paths or other details if they would expose personal information. Retain logs for the actual source revision; never paste predicted output into an actual-output field. Do not claim an executed checker diagnostic when the tool was missing or only compilation was performed.

### 8.3 Review the first attempt before asking for solutions

Use `Pending` if not yet attempted, `Needs review` if an explanation or prediction remains unverified, `Corrected in practice` if a mismatch was reproduced, repaired and retested, and `Blocked` if necessary tooling/evidence is absent. These are informal practice notes, not gate outcomes. No numerical practice score can compensate for a critical failure under G01–G09.

For every wrong answer, return to its linked lesson and identify the smallest mistaken mechanism. Create a new input or change one design constraint, then implement or explain the variant from memory and demonstrate one failing case. Repeat the actual static and runtime checks relevant to the change. Examples: distinguish zero from missing, change a writable protocol member to read-only, introduce a narrower callback input, replace a shared list with a tuple snapshot, or add a missing required typed-dictionary key. Do not read a full solution before attempting the new variant. When seeking assistance, first share the attempted answer, prediction, actual evidence and the specific uncertainty. Ask for feedback or a bounded hint, then repair independently. Ask for complete solutions only after your own attempt; none is supplied here.

### 8.4 Handoff

After independent practice, continue to the original integrated project and verify its actual acceptance evidence. The practice bank does not change TYP-01–06, TYP-08, EXT-01–05 or the mandatory G01–G09 core checks. TYP-07 remains deferred until after M12.05 and must receive its own actual evidence; callable exercises here do not mark it passed. Full completion and progression depend on the [completion gate](completion-gate.md) and applicable authorized policy. The last scheduled Module 11 supporting file is the [module study roadmap](roadmap-Python-Typing-and-Interface-Contracts.md), which will organize the learning sequence without inventing a new completion policy.
