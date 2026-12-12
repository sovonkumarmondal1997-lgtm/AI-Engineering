# 11.03 — Type Narrowing, Overloads and Literal Types

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C03-Object-Oriented and Advanced Python Programming/`  
**Module:** `11-Python-Typing-and-Interface-Contracts/`  
**Subcategory:** `SC02-Type-Narrowing-Overloads-and-Advanced-Type-Semantics/`  
**File:** `03-type-narrowing-overloads-and-literal-types.md`  
**Scheduled position:** C03 23/69 · M11 05/17  
**Language baseline:** Python 3.13  
**Level:** Foundational to advanced application within the lesson scope  
**Suggested study time:** 5–7 hours, including independent practice and verification; allow additional time for remediation.

## 1. Purpose, prerequisites and learning outcomes

A function that receives a string or an integer cannot safely assume that every input supports string methods. A function that returns a number in one mode and text in another may be entirely correct at runtime, yet its caller may still receive an imprecise static return type. An ingestion service may return either a successful parsed record or an error record; those records have different fields. These three situations illustrate the problems this lesson solves: **uncertainty about an input, uncertainty about a return type, and uncertainty about the shape of a result**.

In M11.01, you learned how to describe multiple possible types with a union. M11.02 established generic relationships. M11.04 introduced `Never`, `assert_never`, `Any`, and `object`. M11.05 introduced structured dictionary contracts. Now learn how control flow establishes a more specific type, how exact allowed values can be represented in the type system, and how an interface can describe different input/output relationships without changing Python's function dispatch mechanism.

This matters in software engineering, typed data ingestion, backend adapters, ML evaluation and AI model-provider interfaces. The objective is not to add as many type hints as possible. The objective is to make legal calls and their consequences explicit, while preserving independently verified runtime behavior.

### 1.1 Prerequisites and remediation

| Owning lesson/module | Knowledge to recall | Remediation if uncertain |
|---|---|---|
| C01 M02 | Strings, integers, booleans, `None`, dictionaries, identity and equality | Trace `0`, `False`, `None`, `''`, absent keys and present-null keys |
| C01 M03/M04 | Conditions, short-circuiting, early return, function parameters and returns | Write a branch-based function and trace all return paths |
| C02 M06 | Exceptions, validation and explicit failure policy | Reject invalid input using `ValueError` and test it |
| M10 | Classes, subclass relationships, enum states and dataclasses | Compare an instance of a subclass with its base class |
| M11.01 | `str | int`, `T | None`, annotations versus runtime behavior | Explain why a wrongly typed call can still run |
| M11.02 | `TypeVar`, generic relationships and aliases | Implement a generic first-element function |
| M11.04 | `Any`, `object`, `Never`, `assert_never` | Explain why a static assertion of a type is not validation |
| M11.05 | `TypedDict`, required keys, `NotRequired` and typed records | Define two records with different required fields |
| M08/M09 basics | Isolated environment, checker invocation, `unittest`, reading errors | Run a local unit test and record a checker version |

The roadmap's immediate prerequisites are M11.01–02, with M11.04 useful. The scheduled M11.05 lesson supplies the tagged dictionary vocabulary. M11.11 will treat variance, `Annotated`, `TypeGuard` and `TypeIs` in detail. M11.08–09 own systematic diagnostics and runtime-validation architecture. Protocols, dependency inversion, callable wrappers and dispatch design are not expanded here.

### 1.2 Admission diagnostic (no AI)

1. Write `def label(value: str | None) -> str` and handle a missing value without confusing it with `''`.
2. Explain why `isinstance(True, int)` is true and why accepting a boolean as an inventory quantity may still be wrong.
3. Describe why `def identity(value: object) -> object` loses static information that a generic identity function preserves.
4. Draw two possible dictionary shapes: a successful result containing `quantity`, and a failed result containing `reason`.
5. State what a checker can establish about a call, what an interpreter executes, and what a runtime test can establish about results.

If you cannot explain the five answers, revise the owning topics. You can read this file while checker setup is pending, but do not mark mastery verified without checker and runtime evidence.

### 1.3 Learning outcomes and method

By the end, you should be able to:

- Reason about operations permitted across a union, and trace conditional type refinement through branches, early exits and assignments.
- Use `isinstance`, explicit `None` checks and comparisons with literal tags correctly; recognize the limitations of each.
- Express exact finite values using `Literal`; distinguish an allowed value, a normal string or integer, an enum member, and a runtime validation rule.
- Design overload signatures that preserve input-dependent return types, including defaults, keyword arguments, fallback cases and union inputs.
- Explain the difference between static overload resolution and runtime dispatch, including signature ordering, overlapping variants and implementation compatibility.
- Build a tagged union of structured records and handle every variant; keep the external-data boundary explicit.
- Verify intended-positive and intended-negative checker cases separately from behavior, and defend the simplest adequate design independently.

Learning sequence: predict → read → hand-write → execute → inspect → modify → test → explain independently. For each standalone demonstration below, save it in a temporary file, run it and compare with the expected output. The examples are independent unless a filename is explicitly specified. The expected output comments are learning oracles, not evidence of a run. The lab includes its own tests and checker fixtures. Keep deliberately incorrect code separate from passing code.

## 2. Union reasoning from first principles

### 2.1 A set of possible values, not a combined object

Think of `int | str` as a static description of the values that may arrive at a point in a program. A particular runtime value is not simultaneously an integer and a string merely because it has this annotation. `value = 12` binds a name to an integer; `value = '12'` binds it to a string. The union tells the reader and checker that either is permitted.

A union is helpful when genuinely different representations are accepted. If a method is only available on one alternative, the checker needs evidence that the other alternatives have been excluded. Operations common to every alternative may be possible without further checking. This is a model for reasoning about assignability, not a complete set-theoretic formalization of Python's gradual type system: `Any`, subclass relationships, and checker rules require additional care.

**Terminology:** declared type = the annotation or contract; inferred type = the checker's best static conclusion at a location; runtime type = the type of the actual object at execution; narrowing = refining the set of statically plausible alternatives after evidence; widening = using or returning a broader type than previously known. A branch is a path in the program's control flow. A join is where paths merge.

### D01 — Common operations versus alternative-specific operations

```python
# D01

def describe(value: int | str) -> str:
    return str(value)

print(describe(42), describe('ready'), sep=' / ')
# EXPECT: 42 / ready
```

Both alternatives can be passed to `str`. In contrast, `value.upper()` is not safe for arbitrary `int | str`. A checker-negative example appears in §12. Do not assume that an integer can be converted to text just because an annotation mentions `str`; conversion requires a call or other explicit operation.

### 2.2 Trace a union before implementing it

Suppose a value is either a numeric quantity or a text label. We want to double numeric quantities, uppercase labels, and produce text in both cases.

```text
Incoming value: int | str
           |
     isinstance(value, str)?
       /                 \
    true                 false
  value: str            value: int
  uppercase             multiply then format
       \                 /
           result: str
```

The branch does not alter the type of the object. It changes the knowledge available on that path. If the actual input violates the declared contract, the false branch is not automatically safe; boundary validation must establish the original domain.

### D02 — Branch-specific operations

```python
# D02

def transform(value: int | str) -> str:
    if isinstance(value, str):
        return value.upper()
    return str(value * 2)

print(transform('batch'), transform(3), sep=' / ')
# EXPECT: BATCH / 6
```

| Input | Check | Runtime branch | Expected result |
|---|---|---|---|
| `'batch'` | true | uppercasing | `'BATCH'` |
| `3` | false | multiplication and formatting | `'6'` |
| `True` | false | boolean is also an integer by subclassing | `'2'` (not necessarily business-valid) |

This table exposes a key engineering distinction. The static type `int` accepts booleans under ordinary subtyping. An inventory contract may explicitly reject booleans; that is a separate semantic restriction. We will apply it in the lab.

## 3. Conditional type refinement and control flow

### 3.1 How a checker reasons internally

A simplified mental model: a checker parses the code, associates names and expressions with type information, identifies possible control-flow paths and applies supported refinement rules. It checks operations using the information available on each path, then merges surviving possibilities. This is not the interpreter's execution algorithm, and no requirement forces every checker to implement precisely the same flow-analysis algorithm.

Consider a function that accepts `int | str | None`. Removing `None` leaves two alternatives; removing `str` leaves `int`. If a branch returns or raises, the following code is only reached from paths that did not terminate. In more complex programs a checker may be conservative because aliases, calls, mutable fields and relationships between variables are difficult to model.

### D03 — Early exits accumulate evidence

```python
# D03

def display(value: int | str | None) -> str:
    if value is None:
        return 'missing'
    if isinstance(value, str):
        return value.strip()
    return f'count={value + 1}'

print(display(None), display(' x '), display(2), sep=' / ')
# EXPECT: missing / x / count=3
```

Dry-run `display(2)`: first `None` is excluded, then `str` is excluded. The last line operates on `int`. For a text argument the second branch returns before numeric addition. No runtime instruction inserts a cast into the code. The `return` itself is essential evidence for the final line.

### D04 — Join points and assignment

```python
# D04

def inspect_value(value: int | str) -> str:
    if isinstance(value, int):
        result = f'number {value}'
    else:
        result = f'text {value}'
    # result is str on both paths; value may again be int | str.
    value = len(result)
    return f'{result}; length={value + 1}'

print(inspect_value('a'))
# EXPECT: text a; length=7
```

When a branch does not terminate, the checker generally merges possibilities at the join. Here `result` is text along both branches. The subsequent assignment to `value` gives new information about that variable, within its declared union. A narrower assignment is not a change to the public parameter annotation.

### 3.2 Context-sensitive inference: `reveal_type` and `assert_type`

A variable can have a broader declared type and a more precise flow-sensitive type. For example, a `str | None` parameter inside an `if value is not None:` block can be treated as `str`. Different checkers may display different spellings, or retain a more specific literal, especially when the value is a local assignment. Use parameter-based examples for repeatable evidence instead of depending on a checker's treatment of an obvious constant.

`reveal_type(expression)` asks a checker to display the inferred type. In Python 3.11+ you can import it from `typing`; at runtime the imported function reports the actual runtime class to stderr and returns the value. That runtime message does **not** prove the static type. `assert_type` requests a checker comparison with the type you specify; at runtime it returns its argument without checking that assertion. The positive fixture in §12 uses both and is intended for checker execution, not ordinary application use. Do not add them to production solely to obtain runtime validation.

## 4. Runtime checks that can support static narrowing

### 4.1 `isinstance()` and subclass behavior

Syntax: `isinstance(value, classinfo) -> bool`. The second argument can be a class, an appropriate tuple of classes or (on Python 3.10+) a union of suitable runtime classes. It recognizes subclasses, including registered/structural runtime checks provided by certain classes; it is not a recursive inspection of annotated element types. `type(value) is SomeClass` checks exact runtime class identity instead, not subclass membership.

### D05 — Subclass versus exact type

```python
# D05
class Sample:
    pass

class SpecialSample(Sample):
    pass

item = SpecialSample()
print(isinstance(item, Sample), type(item) is Sample)
print(isinstance(True, int), type(True) is int)
# EXPECT: True False
# EXPECT: True False
```

Use `isinstance` when subclasses should participate in a contract. Use exact identity only when the requirement genuinely excludes subclasses. For example, the lab deliberately rejects booleans but permits other integer subclasses for its local trusted-code inputs; it is not a sandbox for hostile custom Python objects. Avoid using exact type checks just to make a checker happy.

### D06 — Valid runtime classes versus parameterized types

```python
# D06
print(isinstance('x', int | str))
print(isinstance(3, (int, str)))
print(isinstance(['x', 2], list))
try:
    isinstance(['x'], list[str])  # deliberate runtime-error demonstration
except TypeError:
    print('parameterized list is not a runtime class test')
# EXPECT: True
# EXPECT: True
# EXPECT: True
# EXPECT: parameterized list is not a runtime class test
```

The last line is deliberately invalid for a runtime class test. Do not run this demonstration as part of a positive checker suite. In the third line a list containing mixed types still passes the outer container check. `list[str]` describes the element contract statically. To verify arbitrary input, inspect elements and construct a correctly typed output. Be aware that an empty collection vacuously satisfies `all(...)`; whether emptiness is permitted is another rule.

### D07 — Construct a validated result instead of asserting an element type

```python
# D07

def collect_names(raw: object) -> list[str]:
    if not isinstance(raw, list):
        raise ValueError('expected list')
    if len(raw) > 100:
        raise ValueError('too many names')
    result: list[str] = []
    for item in raw:
        if not isinstance(item, str):
            raise ValueError('expected string element')
        result.append(item)
    return result

print(collect_names(['a', 'b']))
try:
    collect_names(['a', 2])
except ValueError as exc:
    print(str(exc))
# EXPECT: ['a', 'b']
# EXPECT: expected string element
```

The function validates an outer collection and each element, then appends proven strings to a new list. A checker may infer `list[Any]` after the outer check because it cannot establish the element type. The subsequent checks are still real. This example is scoped to built-in lists/safe local data; it neither limits the total memory consumed upstream nor safely executes arbitrary custom objects. It performs O(n) element checks and stores O(n) references, where n is the number of items, bounded here by 100. It does not copy the immutable string contents. It establishes a fresh list so a later mutation of the original container does not change the returned list. More general recursive validation belongs to M11.09.

## 5. Nullable values, truthiness and narrowing limits

### 5.1 Prefer explicit absence checks

`value is None` tests whether the name refers to the singleton `None`. `if value:` asks for the object's truth value. The second test also treats zero, empty text, empty containers and `False` as false. Both conditions can narrow types, but they have different semantics. The fact that a checker accepts a truthiness test does not make it suitable for missing-value handling.

### D08 — A correct missing-value policy

```python
# D08

def with_default(value: int | None) -> int:
    return 10 if value is None else value

def flawed_default(value: int | None) -> int:
    return value or 10

print(with_default(0), with_default(None))
print(flawed_default(0), flawed_default(None))
# EXPECT: 0 10
# EXPECT: 10 10
```

The second function is an intentionally flawed domain policy, not an annotation error. A return annotation of `int` cannot guarantee that zero is preserved. Your tests must include zero, `None`, and a positive quantity. The same issue occurs with empty labels and empty batches.

### D09 — Narrowing with short-circuit logic

```python
# D09

def is_nonempty_text(value: str | int | None) -> bool:
    return isinstance(value, str) and len(value) > 0

print(is_nonempty_text(None), is_nonempty_text(7), is_nonempty_text(''), is_nonempty_text('ok'))
# EXPECT: False False False True
```

The second operand of `and` runs only after the first succeeds; the checker can use that path information. With `or`, the second operand runs when the first is false. Negation can reverse a supported condition's refinement. Do not reason about short-circuit operators as if both operands must always run. A helper returning an ordinary `bool` does not necessarily convey its internal refinement to a caller. The next scheduled lesson introduces explicit type predicates.

### D10 — Capture a stable local value before working with mutable state

```python
# D10
from dataclasses import dataclass

@dataclass
class Job:
    name: str | None

def take_label(job: Job) -> str:
    name = job.name
    if name is None:
        return 'unknown'
    job.name = None
    return name.upper()

job = Job('batch')
print(take_label(job), job.name)
# EXPECT: BATCH None
```

The local `name` refers to an immutable string. Resetting the attribute does not rebind that local variable. In general an earlier attribute check can become stale if a function call, alias or concurrent operation mutates the object. Capturing a reference is not a deep copy; for mutable referents, the contents may still change. Static analysis cannot prove arbitrary temporal stability, and different checkers handle attribute and container narrowing differently. Concurrency and soundness of custom narrowing are later topics. Avoid unsafe claims such as "a successful isinstance check permanently guarantees all related values are safe".

## 6. Literal types — exact values as static contracts

### 6.1 From a broad type to a finite domain

A function taking `mode: str` accepts arbitrary strings at its static interface. If only `"text"` or `"number"` has meaning, a finite type communicates that restriction more precisely. A `Literal` type represents a specific value rather than every instance of its class. A value with type `Literal['text']` is compatible with `str`; the reverse is not generally valid. `Literal['text', 'number']` expresses two alternatives. Use exact spelling and case.

Allowed forms include literal integer, string, bytes and boolean values, `None`, and enum members. Unions and aliases of valid literal forms can be used. Floating-point values, computed expressions such as `Literal[2 + 3]`, arbitrary instances and mutable collections are not valid static literal arguments. The runtime `typing` machinery may construct some expressions a checker rejects; this does not make them valid type hints. `Literal[0]` and `Literal[False]` are distinct despite Python's runtime equality of `0` and `False`. Literal annotations do not manufacture a distinct runtime class.

### D11 — Declare a mode, validate a raw value

```python
# D11
from typing import Literal, TypeAlias

Mode: TypeAlias = Literal['text', 'number']

def parse_mode(raw: object) -> Mode:
    if isinstance(raw, str):
        if raw == 'text':
            return 'text'
        if raw == 'number':
            return 'number'
    raise ValueError('unsupported mode')

print(parse_mode('text'), type(parse_mode('number')).__name__)
try:
    parse_mode('xml')
except ValueError as exc:
    print(exc)
# EXPECT: text str
# EXPECT: unsupported mode
```

Return exact literal constants after checking; this avoids relying on a particular checker's refinement of arbitrary equality expressions. Reject unsupported values rather than silently defaulting unless a business requirement explicitly specifies a default. A `Mode` returned by this function is still an ordinary string at runtime. `isinstance(value, Mode)` is not a valid membership test for this alias. Use ordinary equality or membership checks at runtime and independently check the declared static type.

### 6.2 Literal inference is context-dependent

```text
'number' at a call site             → may match Literal['number']
mode: Literal['number'] = 'number'  → precise declared contract
mode: str = read_mode()            → any str, not necessarily 'number'
parse_mode(raw)                    → Literal['text', 'number']
```

Literal inference for unannotated locals differs across tools; a bare `mode = 'text'` may be inferred as `str` in one checker and a more specific literal in another. An explicit `Literal` annotation is preferable for a stable public contract. `Final` can also affect literal inference in some contexts, but a final name is not automatically an exact literal in every tool and does not freeze the object.

### D12 — Literal enum members

```python
# D12
from enum import Enum
from typing import Literal

class State(Enum):
    READY = 'ready'
    FAILED = 'failed'

def ready_message(state: Literal[State.READY]) -> str:
    return f'state={state.value}'

print(ready_message(State.READY))
# EXPECT: state=ready
```

`State.READY` is an enum member, not the raw string `'ready'`. The annotation does not enforce the member when called; it communicates a requirement to tools. Enums can be a stronger runtime representation when state identity, methods or centralized validation matter; a string literal is often simpler for JSON-shaped configuration. Converting between them requires an explicit boundary policy. Use literal enums sparingly rather than restricting every function to a single value for no reason.

## 7. Why overloads exist: relating input and output

Consider the roadmap's quantity formatter. A numeric mode returns an integer, while a text mode returns a string. A union signature communicates the permissible result types but not their relationship to input mode.

### D13 — A correct function with an imprecise static result

```python
# D13
from typing import Literal

def format_qty(n: int, mode: Literal['text', 'number']) -> str | int:
    if mode == 'text':
        return str(n)
    if mode == 'number':
        return n
    raise ValueError('unknown mode')

print(type(format_qty(2, 'text')).__name__, type(format_qty(2, 'number')).__name__)
# EXPECT: str int
```

A caller passing `'text'` knows from the implementation that the return is a string, but a normal signature `-> str | int` does not express that guarantee. A checker need not inspect the implementation at each call site. Calling `.upper()` directly on the union result is therefore unsafe from the interface's perspective, even if the specific call happens to work. Type variables are useful when the output preserves a type relationship directly, but here the same input type `int` can yield different output types based on a mode value. An overload is a better description.

### D14 — The roadmap's worked example, with separate result observations

```python
# D14
from typing import overload, Literal

@overload
def format_qty(n: int, mode: Literal['text']) -> str: ...
@overload
def format_qty(n: int, mode: Literal['number']) -> int: ...
def format_qty(n: int, mode: str) -> str | int:
    if mode == 'text':
        return str(n)
    if mode == 'number':
        return n
    raise ValueError('unknown mode')

assert format_qty(2, 'text') == '2'
print(format_qty(2, 'text').upper(), format_qty(2, 'number') + 1)
# EXPECT: 2 3
```

A checker sees two call signatures: `(int, Literal['text']) -> str` and `(int, Literal['number']) -> int`. The interpreter runs the final implementation. The parameter `mode: str` in that implementation must accommodate both variants; the return annotation covers both return types. Passing `'xml'` is not authorized by either public overload even though the final implementation accepts `str` and handles the failure. This distinction is central: **the implementation signature is not an extra public overload**.

| Call | Expected static return type | Expected runtime result |
|---|---|---|
| `format_qty(2, 'text')` | `str` | `'2'` |
| `format_qty(2, 'number')` | `int` | `2` |
| `format_qty(2, mode)` for `mode: Literal['text', 'number']` | `str | int` | depends on mode |
| `format_qty(2, raw)` for `raw: str` | rejected unless narrowed or a fallback variant is declared | may return or raise |
| `format_qty(2, 'xml')` | rejected | `ValueError` |

The checker is not proving that every return branch behaves as promised. A programmer could swap the results and still return a member of the implementation's union. Test each variant, including exact runtime types.

## 8. Function overloading mechanics and implementation requirements

### 8.1 Declaration pattern and runtime binding

For an ordinary implementation in a `.py` module, group two or more `@overload` definitions with the same name, followed by one undecorated implementation. Use `...` as the bodies of the declarations. In a `.pyi` stub file, declarations describe an external implementation and do not need the executable body; abstract/protocol definitions have special rules not needed here. Keep variants together and maintain the same interface semantics. Decorator combinations for methods have consistency rules; avoid mixing static, class and instance binding across variants.

Python executes `def` statements as definitions and binds their results to a name. The `typing.overload` decorator records the declared variant for runtime introspection in supported versions and returns a placeholder that is not a usable implementation. The final `def` replaces the name with the function actually invoked. No overload-selection branch is generated by the decorator. It is your responsibility to implement appropriate branches or delegate to a real dispatch mechanism.

### D15 — Repeated definitions do not create runtime overloads

```python
# D15 — deliberately illustrates replacement, not a positive checker fixture

def convert(value: int) -> int:
    return value * 2

def convert(value: str) -> str:
    return value.upper()

print(convert('a'))
try:
    convert(3)
except AttributeError:
    print('last definition wins')
# EXPECT: A
# EXPECT: last definition wins
```

In other languages a compiler may select a function from a set of overload implementations. Python's ordinary definition mechanism instead binds the final definition. `@overload` describes static signatures but still leaves one implementation. Runtime single dispatch (e.g. `functools.singledispatch`) can choose an implementation according to the runtime class of one argument; multiple dispatch refers to selection based on several arguments. Neither is what `typing.overload` does. Runtime dispatch architecture belongs to later design topics.

### D16 — Inspect declared variants without invoking them

```python
# D16
from typing import get_overloads, overload

@overload
def normalize(value: int) -> str: ...
@overload
def normalize(value: bytes) -> str: ...
def normalize(value: int | bytes) -> str:
    if isinstance(value, bytes):
        return value.decode('utf-8')
    return str(value)

print(len(get_overloads(normalize)), normalize(4), normalize(b'hello'))
# EXPECT: 2 4 hello
```

`get_overloads` (Python 3.11+) retrieves registered declaration objects for a function. Introspection can help inspect an interface, but it does not enforce arguments or select a variant. Here the return type is always `str`, so a plain union parameter would have been simpler. This is a deliberately small introspection illustration, not a recommendation to overload every function. `bytes.decode` can fail on invalid UTF-8; whether to propagate or wrap the error is part of the behavioral contract.

### 8.2 What an implementation must support

1. Every call permitted by any public variant must be accepted by the implementation's parameter contract, including required/default arguments and positional/keyword rules.
2. Each variant's return type must fit the implementation's declared return type. The implementation must actually deliver the promised result on that path.
3. Each overload describes a different meaningful relationship, not a second executable branch. Keep body logic and declaration order consistent.

For example, `def f(x: int, /) -> int` cannot implement a variant that permits `f(x=2)` because the `/` means positional-only. An implementation requiring a mode cannot satisfy a variant that permits an omitted mode. Conversely a broad implementation return type does not entitle a caller to expect a broad public overload.

### D17 — Overloads with an omitted mode and a keyword-only option

```python
# D17
from typing import overload, Literal

@overload
def render(n: int, *, mode: Literal['text'] = 'text') -> str: ...
@overload
def render(n: int, *, mode: Literal['number']) -> int: ...
def render(n: int, *, mode: str = 'text') -> str | int:
    if mode == 'text':
        return str(n)
    if mode == 'number':
        return n
    raise ValueError('unknown mode')

print(type(render(5)).__name__, render(5, mode='number') + 1)
# EXPECT: str 6
```

The `*` in each declaration and the implementation makes the mode keyword-only. `render(5)` is accepted by the first variant because it declares a default. The other variant requires the caller to explicitly select `'number'`. The implementation supplies the matching actual default. Test omission and keyword calls; a checker-only signature cannot ensure the default behavior was implemented correctly.

## 9. Overload ordering, overlapping variants and ambiguity

### 9.1 Conceptual call selection

A useful model of static overload resolution is to first filter variants by call shape (argument count, keywords and binding), then by type compatibility. If a union argument does not fit a single signature, a checker may expand the union's alternatives and combine the return types of the resulting valid calls. With multiple plausible matches, specificity, variadic parameters, gradual types and declaration order can affect the result. Do not oversimplify this into a universal "always first matching overload" rule. The typing specification has a detailed selection procedure, and tools/versions may differ in edge cases. Use a pinned checker and simple, disjoint variants where possible.

Consider a literal-specific overload and a broad string fallback. If the broad variant appears first, it can make the narrow variant unreachable to a checker. Put the more specific one before the broader one and ensure overlapping return types are compatible. Where disjoint cases are possible, avoid the overlap entirely.

### D18 — Safe fallback: broad input has a broad result

```python
# D18
from typing import overload, Literal

@overload
def choose(n: int, mode: Literal['number']) -> int: ...
@overload
def choose(n: int, mode: str) -> str | int: ...
def choose(n: int, mode: str) -> str | int:
    if mode == 'number':
        return n
    return str(n)

print(type(choose(8, 'number')).__name__, type(choose(8, 'other')).__name__)
# EXPECT: int str
```

This example implements a different contract from the strict formatter: all other strings select the textual form. The broad fallback intentionally permits arbitrary strings. The narrow return `int` is assignable to the broad return `str | int`, so the overlapping signatures do not give incompatible promises for the same input. Do not add such a fallback to a strict mode parser simply to silence a checker; it weakens the set of accepted static calls. If you add a fallback that raises for invalid modes, communicate the failure explicitly.

### 9.2 Unsafe overlap and shadowing

Read these examples as design sketches, not as runnable application code:

| Proposed overloads (in order) | Problem | Correction |
|---|---|---|
| `f(str) -> str | int`, then `f(Literal['n']) -> int` | Broad first variant can shadow specific variant | Put literal variant first |
| `f(Literal['n']) -> int`, then `f(str) -> str` | Both can match `'n'`, but return promises conflict | Make fallback `str | int`, or make variants disjoint |
| `f(int) -> int`, then `f(bool) -> str` | `bool` is an `int` subtype; first variant can shadow bool | Decide domain policy; if distinguishing, use compatible return types and order |
| One variant `f(int) -> int`, then implementation | Too few overload variants | Use a single ordinary definition |
| `f(int, mode=...)` variant, implementation requires mode | Call shape mismatch | Align defaults and binding |

Example of a dangerous case: a function accepts `str` and promises `str` in a broad variant, but returns `int` for a particular literal in a specific variant. A caller with a variable typed `str` could unknowingly pass that literal and receive an integer. Reordering alone cannot solve incompatible promises. The second negative fixture in §12 contains intentionally broken definitions.

### 9.3 Union calls, ambiguous inputs and inference limits

For the strict quantity formatter, `mode: Literal['text', 'number']` may select either variant; a checker can infer `str | int`. That is appropriate uncertainty, not an error. If the caller knows the mode, narrow it first or call the API within the branch. If the caller merely passes a `str`, neither literal-only variant covers all possible strings. If `Any` reaches a call, multiple variants may be viable and the inferred result may degrade; behavior is checker-dependent. Do not replace a precise type with `Any`, `cast`, or an ignore merely to force an overload match.

Some overlaps arise with empty collections, e.g. an empty list may fit several possible element-type contexts. Avoid signatures like `f(list[int]) -> int` and `f(list[str]) -> str` if the runtime code cannot distinguish empty lists and the input contract does not establish how to handle them. Prefer an explicit mode or one result type with a documented empty-input policy. The full variance analysis of mutable generics is deferred to M11.11.

## 10. Tagged unions and structured result contracts

### 10.1 One record shape or another

A `TypedDict` can describe a fixed group of fields. A tagged union (also called a discriminated union) describes several distinct record shapes with a common discriminator key and a unique literal value per shape. The key must be present in every variant, and its value establishes which other fields exist. This makes the type of the record and its data mutually informative.

```text
ParseResult
   ├─ Parsed:   {kind: 'ok',    quantity: int}
   └─ Rejected: {kind: 'error', reason: str}

Read result['kind']
   ├─ 'ok'    → quantity is available
   └─ 'error' → reason is available
```

Do not represent this as `dict[str, str | int]` if you want to preserve per-key meaning. Do not represent both fields as optional unless they genuinely are independently optional: that alternative allows invalid combinations and makes callers handle missing fields unnecessarily.

### D19 — Discriminate on a required literal key

```python
# D19
from typing import TypedDict, Literal, TypeAlias, assert_never

class Parsed(TypedDict):
    kind: Literal['ok']
    quantity: int

class Rejected(TypedDict):
    kind: Literal['error']
    reason: str

Result: TypeAlias = Parsed | Rejected

def summarize(result: Result) -> str:
    if result['kind'] == 'ok':
        return f"quantity={result['quantity']}"
    if result['kind'] == 'error':
        return f"rejected: {result['reason']}"
    assert_never(result)

print(summarize({'kind': 'ok', 'quantity': 0}))
print(summarize({'kind': 'error', 'reason': 'invalid count'}))
# EXPECT: quantity=0
# EXPECT: rejected: invalid count
```

The discriminator comparison is intended to tell the checker which `TypedDict` variant remains. `assert_never` asks for exhaustiveness: after handling all variants, the remaining static type should be impossible. If you add a third variant without a branch, the checker should complain at the final call. At runtime `assert_never` raises if reached; it is an internal invariant check, not a safe external parser. A raw malformed dictionary may fail much earlier. `TypedDict` produces ordinary dicts at runtime and cannot be used in `isinstance` to discriminate variants.

### D20 — Compare class-based alternatives

```python
# D20
from dataclasses import dataclass

@dataclass(frozen=True)
class Success:
    quantity: int

@dataclass(frozen=True)
class Failure:
    reason: str

def summarize(result: Success | Failure) -> str:
    if isinstance(result, Success):
        return f'quantity={result.quantity}'
    return f'rejected: {result.reason}'

print(summarize(Success(4)), summarize(Failure('missing')), sep=' / ')
# EXPECT: quantity=4 / rejected: missing
```

Use a class-based union when object identity, methods, invariants or runtime class distinction matter; use tagged records when a simple serializable dictionary representation fits the interface. Dataclasses still do not automatically validate annotations. Frozen records prevent ordinary field reassignment but do not recursively freeze contents. In mutable tagged dictionaries, changing tags or fields through aliases can invalidate earlier knowledge; avoid inconsistent in-place edits. Prefer constructing a fresh variant when a state transition changes its shape.

## 11. Guided practical lab — Typed quantity parser and mode-dependent formatter

### 11.1 Problem, objectives and constraints

**Difficulty:** Intermediate. **Associated lesson:** M11.03. **Prerequisites:** §§2–10, C02 M06, basic unit tests, M11.05 `TypedDict`. **Tools:** Python 3.13, standard library `typing`, `unittest`, and an authorized compatible mypy installation. No database, HTTP calls, GPU, real records, or other third-party runtime libraries are needed.

Build a small in-memory inventory record component. It accepts raw numeric quantities or bounded ASCII-decimal text and an external mode, produces a typed parser result, and formats successful quantities according to that mode. The purpose is to distinguish raw values from validated ones and to express input-dependent output types. This is a local lab, not a deployment or a full schema validation system.

| ID | Requirement |
|---|---|
| Q01 | Accept integer quantities from 0 through 1,000,000 inclusive, excluding bool. |
| Q02 | Accept nonempty strings of 1–7 ASCII decimal digits, including leading zeroes, provided the converted quantity satisfies Q01. Reject whitespace, signs, decimals, unicode digits, longer strings, and other types. |
| Q03 | Return a fresh `Parsed` record for valid values or a fresh `Rejected` record with a fixed reason for invalid values. No input is mutated. |
| Q04 | `parse_mode(raw: object)` accepts only exact case-sensitive mode spellings `text` and `number`, returns a literal-typed value, or raises `ValueError`. |
| Q05 | `format_qty(qty, 'text')` returns a real string; `format_qty(qty, 'number')` returns the integer input. Unsupported modes and invalid quantities raise `ValueError`. |
| Q06 | Callers handle both tagged variants; invalid quantity results are never formatted as if successful. |
| Q07 | All positive checker fixtures pass; every intended-negative call/definition is independently diagnosed. |
| Q08 | Unit tests cover normal, boundary, malformed, unknown mode and ownership cases; tests detect deliberately introduced defects. |

The length restriction is an explicit local teaching policy; a raw input could already occupy memory before the function sees it. This lab assumes ordinary built-in values from trusted local code or decoded synthetic data, not arbitrary attacker-controlled Python objects with custom methods. Do not use `eval`, arbitrary `exec`, pickle or downloaded code to parse external data. No secrets, customer records or real identifiers belong in this lab or its logs.

### 11.2 Architecture and execution plan

```text
raw quantity: object ──> parse_quantity ──> Parsed | Rejected
                                            |         |
raw mode: object ──────> parse_mode ──> Mode  |         └─ summarize error
                                        |   |
                                        v   v
                                  format_qty(int, Mode)
                                         |
                                      str | int
                                (precise per literal mode)
```

Responsibilities: parse and validate inputs before invoking trusted functions; use the tag to narrow result shape; select an overload with a known literal value or handle the union result if mode is not yet known; format data without changing its state. No class is needed just to group these pure functions. Each returned dictionary is newly created. Errors contain fixed messages rather than the raw payload. If a caller has a typed value from another source, runtime checks in the formatter defend the quantity and mode constraints; no static annotation enforces business ranges.

### 11.3 Environment and temporary layout

Create a disposable directory outside the curriculum tree, with only these temporary files:

```text
m1103-lab/
  quantity.py
  test_quantity.py
  checker_positive.py
  checker_negative_calls.py
  checker_negative_definitions.py
  mypy.ini
```

Use the approved environment workflow from M08. Example commands, from that new directory:

```bash
python --version
python -m venv .venv
# Linux/macOS: source .venv/bin/activate
# Windows PowerShell: .venv\Scripts\Activate.ps1
python -m pip --version
# Only if your authorized package source and dependency policy allow this pin:
python -m pip install mypy==1.15.0
python -m mypy --version
```

The checker pin is the continuity pin used in earlier lessons, not a claim that it is latest or suitable for every environment. If installation is blocked, record the command and error, and continue runtime exercises without claiming static verification. Do not disable system execution safeguards to activate a venv; invoke its Python executable directly if activation is restricted. Do not install unknown packages in a system environment. The runtime tests require only Python. Run without optimized mode. Save the snippets under their specified names; do not paste all snippets into one file. The temporary files are practice artifacts, not additions to the curriculum project tree.

### 11.4 Implement the reference component: `quantity.py`

Hand-write the public contracts first. Trace two successful quantities, one rejected value, and both modes on paper. Then implement the code and compare your trace. Check the type and semantic constraints at the raw boundary before performing conversion.

```python
# LAB: quantity.py
from typing import Literal, TypeAlias, TypedDict, overload, assert_never

MAX_QUANTITY = 1_000_000
MAX_DIGITS = 7
Mode: TypeAlias = Literal['text', 'number']

class Parsed(TypedDict):
    kind: Literal['ok']
    quantity: int

class Rejected(TypedDict):
    kind: Literal['error']
    reason: str

Result: TypeAlias = Parsed | Rejected


def parse_quantity(raw: object) -> Result:
    if isinstance(raw, bool):
        return {'kind': 'error', 'reason': 'invalid type'}
    if isinstance(raw, int):
        qty = raw
    elif isinstance(raw, str):
        if not 1 <= len(raw) <= MAX_DIGITS:
            return {'kind': 'error', 'reason': 'invalid length'}
        if not raw.isascii() or not raw.isdecimal():
            return {'kind': 'error', 'reason': 'invalid digits'}
        qty = int(raw)
    else:
        return {'kind': 'error', 'reason': 'invalid type'}
    if not 0 <= qty <= MAX_QUANTITY:
        return {'kind': 'error', 'reason': 'out of range'}
    return {'kind': 'ok', 'quantity': qty}


def parse_mode(raw: object) -> Mode:
    if isinstance(raw, str):
        if raw == 'text':
            return 'text'
        if raw == 'number':
            return 'number'
    raise ValueError('unsupported mode')


@overload
def format_qty(qty: int, mode: Literal['text']) -> str: ...
@overload
def format_qty(qty: int, mode: Literal['number']) -> int: ...
def format_qty(qty: int, mode: str) -> str | int:
    if not isinstance(qty, int) or isinstance(qty, bool):
        raise ValueError('invalid type')
    if not 0 <= qty <= MAX_QUANTITY:
        raise ValueError('out of range')
    if mode == 'text':
        return str(qty)
    if mode == 'number':
        return qty
    raise ValueError('unsupported mode')


def summarize(result: Result) -> str:
    if result['kind'] == 'ok':
        return f"quantity={result['quantity']}"
    if result['kind'] == 'error':
        return f"rejected: {result['reason']}"
    assert_never(result)


def render_input(raw: object, raw_mode: object) -> str | int:
    # Error precedence: quantity first, mode second.
    result = parse_quantity(raw)
    if result['kind'] == 'error':
        raise ValueError(result['reason'])
    mode = parse_mode(raw_mode)
    return format_qty(result['quantity'], mode)
```

### 11.5 Walkthrough and contracts

`parse_quantity('00012')`: reject bool? no. Integer? no. Text? yes. Length 5 falls within 1–7. `isascii` and `isdecimal` both succeed. Convert to 12, range-check, create `{'kind': 'ok', 'quantity': 12}`. `parse_quantity(True)`: first branch rejects immediately, even though `True` is an `int` subclass. `parse_quantity('١٢')`: non-ASCII digits fail the explicit policy, although some unicode decimal strings can be converted to integers. `parse_quantity(None)`: final type branch rejects. `parse_quantity('1000001')`: seven digits pass lexical checks but quantity fails the range. These are different validation layers.

`render_input('0', 'number')`: parser returns an `ok` variant; the error branch is excluded, so the success quantity is available; mode parser returns a member of `Mode`; formatter returns integer `0`. `render_input('0', 'text')` returns the string `'0'`. `render_input(None, 'xml')` raises `ValueError('invalid type')` before inspecting the mode because the stated error precedence is quantity first. `render_input(3, 'xml')` rejects the mode. The outer function has an intentionally broad return type: its external mode is unknown statically. The inner typed API is precise for literal callers. This separation prevents overload signatures from claiming that unvalidated `object` inputs always yield a particular type.

| Input | Expected parser output / overall behavior |
|---|---|
| `0` | `{'kind': 'ok', 'quantity': 0}` |
| `'0000012'` | `{'kind': 'ok', 'quantity': 12}` |
| `1_000_000` | successful upper boundary |
| `True` | rejected, invalid type |
| `'1.2'`, `' 2'`, `'+2'`, non-ASCII digits | rejected, invalid digits |
| `''`, `'00000000'` | rejected, invalid length |
| `-1`, `'1000001'` | rejected, out of range |
| `render_input('12', 'number')` | exact `int`, 12 |
| `render_input('12', 'text')` | exact `str`, '12' |
| `render_input('12', 'xml')` | `ValueError('unsupported mode')` |

### 11.6 Reason about cost and ownership

With n text characters and a fixed maximum of seven, the lexical checks and bounded conversion have constant upper bounds relative to unbounded external input length in this implementation; conceptually lexical scanning of accepted strings is O(n). The length of an ordinary built-in string is available without scanning its contents in CPython; do not generalize this to arbitrary custom objects. Rejected long built-in strings are not converted. Accepted integer values are bounded, so formatting them allocates at most seven decimal digits (ignoring interpreter object overhead). For unbounded integers, conversion and arithmetic costs depend on representation size; no general O(1) guarantee is implied. Each record has a fixed number of fields, fresh per call. The functions do not store global mutable state or retain raw input. There are no open resources to close; remove temporary artifacts only after saving required evidence.

## 12. Verify static contracts and runtime behavior independently

### 12.1 Positive checker fixture: `checker_positive.py`

The following function definitions are intended for static analysis. Do not invoke `prove_contracts` solely to obtain runtime `reveal_type` output. `assert_type` tests a checker conclusion, not the runtime value. Expected result types are shown in comments; check your tool's output instead of treating comments as execution evidence.

```python
# LAB: checker_positive.py
from typing import assert_type, reveal_type
from quantity import Mode, Parsed, Rejected, Result, format_qty, parse_mode, parse_quantity


def prove_contracts(raw: object, mode: Mode, result: Result) -> None:
    text = format_qty(2, 'text')
    number = format_qty(2, 'number')
    assert_type(text, str)
    assert_type(number, int)
    assert_type(format_qty(2, mode), str | int)
    reveal_type(text)  # expected str
    reveal_type(number)  # expected int
    reveal_type(format_qty(2, mode))  # expected str | int
    assert_type(parse_mode(raw), Mode)
    assert_type(parse_quantity(raw), Result)
    if result['kind'] == 'ok':
        assert_type(result, Parsed)
        assert_type(result['quantity'], int)
    else:
        assert_type(result, Rejected)
        assert_type(result['reason'], str)


def prove_narrowing(value: str | int | None) -> str:
    if value is None:
        return 'missing'
    if isinstance(value, str):
        assert_type(value, str)
        return value.upper()
    assert_type(value, int)
    return str(value + 1)
```

The static checker should accept the file and `quantity.py` without error and report the intended types. `reveal_type` may show qualified names or alternative union spellings. Some checker releases differ in the exact result of flow inference; investigate a mismatch, do not assume the expected report was observed. Avoid relying on `Any` to make positive tests appear successful.

### 12.2 Negative checker fixture: `checker_negative_calls.py`

This file intentionally violates interface contracts. Run only the checker on it, never invoke the functions as normal code. For each marked line, predict the diagnostic before running. The cases are isolated to reduce cascading errors.

```python
# LAB: checker_negative_calls.py
from typing import Literal
from quantity import Mode, Result, format_qty


def n01(value: int | str) -> str:
    return value.upper()  # N01: int alternative lacks upper


def n02(value: str | None) -> str:
    return value.strip()  # N02: None alternative lacks strip


def n03() -> None:
    mode: Mode = 'xml'  # N03: invalid literal


def n04() -> str:
    return format_qty(1, 'xml')  # N04: no matching overload


def n05(mode: str) -> str | int:
    return format_qty(1, mode)  # N05: unrestricted str is not Mode


def n06() -> int:
    return format_qty(1, 'text')  # N06: result is str


def n07(mode: Mode) -> int:
    return format_qty(1, mode)  # N07: union not always int


def n08(result: Result) -> int:
    return result['quantity']  # N08: not present on error variant


def n09() -> None:
    only_zero: Literal[0] = False  # N09: distinct literal types
```

### 12.3 Negative checker fixture: `checker_negative_definitions.py`

These are design-time failures in declarations and implementation consistency. They must not be imported into the passing lab.

```python
# LAB: checker_negative_definitions.py
from typing import Literal, overload

@overload
def shadow(mode: str) -> str | int: ...
@overload
def shadow(mode: Literal['n']) -> int: ...  # N10: shadowed

def shadow(mode: str) -> str | int:
    return 1 if mode == 'n' else mode


@overload
def unsafe(mode: Literal['n']) -> int: ...  # N11: unsafe overlap
@overload
def unsafe(mode: str) -> str: ...

def unsafe(mode: str) -> str | int:
    return 1 if mode == 'n' else mode


@overload
def missing_default(mode: Literal['text'] = 'text') -> str: ...
@overload
def missing_default(mode: Literal['number']) -> int: ...

def missing_default(mode: str) -> str | int:  # N12: missing permitted default
    return 1 if mode == 'number' else mode


@overload
def wrong_return(mode: Literal['number']) -> int: ...
@overload
def wrong_return(mode: Literal['text']) -> str: ...

def wrong_return(mode: str) -> str:  # N13: int variant incompatible
    return mode
```

### 12.4 Checker workflow and diagnostic oracles

Save this configuration as `mypy.ini`:

```ini
[mypy]
python_version = 3.13
strict = True
show_error_codes = True
```

Run each command separately and capture its complete output and exit status. A passing command exits with zero; the negative commands should fail because of the intended errors, not because of imports, syntax or tool installation errors.

```bash
python -m mypy --config-file mypy.ini quantity.py checker_positive.py
python -m mypy --config-file mypy.ini quantity.py checker_negative_calls.py
python -m mypy --config-file mypy.ini checker_negative_definitions.py
```

| Case | Expected diagnostic category | Repair principle |
|---|---|---|
| N01, N02 | Member access on unresolved union (`union-attr` or equivalent) | Narrow using explicit branch or handle absent value |
| N03, N09 | Literal assignment incompatible | Use allowed exact value or correct the domain contract |
| N04, N05 | No overload matches call | Validate raw mode; pass literal-typed value |
| N06, N07 | Incompatible return type | Preserve output type or narrow result |
| N08 | Missing key in a union variant | Check required discriminator first |
| N10 | Shadowed overload | Order narrower signature before wider fallback |
| N11 | Incompatible overlapping variants | Use compatible return types or disjoint input domains |
| N12 | Implementation does not accept a permitted call | Supply matching default |
| N13 | Implementation cannot accommodate variant return type | Correct return annotation AND behavior |

These are intended diagnostics, not verbatim promises about a particular tool release. More than one diagnostic may point to a single case. Map each diagnostic to the source line, retain the raw output, and independently check each expectation. If a checker fails earlier because of a broken import or if a negative case passes, it is not sufficient that the overall command failed. Investigate the case in isolation. If a tool cannot support a necessary feature, record the precise limitation and do not mark that case verified. Do not suppress the errors or weaken types to get a green run.

### 12.5 Runtime tests: `test_quantity.py`

Write independent oracles from Q01–Q08 before looking at implementation. Use normal unittest assertions; do not treat `assert` as application input validation. This suite intentionally sends some statically invalid arguments to verify runtime behavior; it is **not** part of the positive checker target. It checks exact return classes where `==` alone could hide a type mismatch.

```python
# LAB: test_quantity.py
import unittest
from quantity import format_qty, parse_mode, parse_quantity, render_input, summarize

class QuantityTests(unittest.TestCase):
    def test_integer_zero(self) -> None:
        self.assertEqual(parse_quantity(0), {'kind': 'ok', 'quantity': 0})

    def test_leading_zeros(self) -> None:
        self.assertEqual(parse_quantity('0000012'), {'kind': 'ok', 'quantity': 12})

    def test_upper_bound(self) -> None:
        self.assertEqual(parse_quantity(1_000_000), {'kind': 'ok', 'quantity': 1_000_000})

    def test_range_rejection(self) -> None:
        for raw in (-1, 1_000_001, '1000001'):
            with self.subTest(raw=raw):
                self.assertEqual(parse_quantity(raw), {'kind': 'error', 'reason': 'out of range'})

    def test_type_rejection(self) -> None:
        for raw in (True, False, None, 2.0, [], {}):
            with self.subTest(raw=raw):
                self.assertEqual(parse_quantity(raw), {'kind': 'error', 'reason': 'invalid type'})

    def test_invalid_digits(self) -> None:
        for raw in ('+2', '-1', ' 2', '1.2', '١٢', '²'):
            with self.subTest(raw=raw):
                self.assertEqual(parse_quantity(raw), {'kind': 'error', 'reason': 'invalid digits'})

    def test_invalid_length(self) -> None:
        for raw in ('', '00000000'):
            with self.subTest(raw=raw):
                self.assertEqual(parse_quantity(raw), {'kind': 'error', 'reason': 'invalid length'})

    def test_valid_modes(self) -> None:
        self.assertEqual(parse_mode('text'), 'text')
        self.assertEqual(parse_mode('number'), 'number')

    def test_invalid_modes(self) -> None:
        for mode in ('xml', 'TEXT', '', None, 1):
            with self.subTest(mode=mode):
                with self.assertRaisesRegex(ValueError, '^unsupported mode$'):
                    parse_mode(mode)
        with self.assertRaisesRegex(ValueError, '^unsupported mode$'):
            format_qty(2, 'xml')  # deliberate invalid runtime call

    def test_formatter_exact_types(self) -> None:
        text = format_qty(2, 'text')
        number = format_qty(2, 'number')
        self.assertIs(type(text), str)
        self.assertEqual(text, '2')
        self.assertIs(type(number), int)
        self.assertEqual(number, 2)

    def test_formatter_rejects_bad_quantity(self) -> None:
        with self.assertRaisesRegex(ValueError, '^invalid type$'):
            format_qty(True, 'number')
        with self.assertRaisesRegex(ValueError, '^invalid type$'):
            format_qty('2', 'text')  # deliberate invalid runtime call
        with self.assertRaisesRegex(ValueError, '^out of range$'):
            format_qty(-1, 'text')

    def test_tagged_summary(self) -> None:
        self.assertEqual(summarize({'kind': 'ok', 'quantity': 0}), 'quantity=0')
        self.assertEqual(summarize({'kind': 'error', 'reason': 'invalid type'}), 'rejected: invalid type')

    def test_end_to_end(self) -> None:
        text = render_input('0', 'text')
        number = render_input('0', 'number')
        self.assertIs(type(text), str)
        self.assertEqual(text, '0')
        self.assertIs(type(number), int)
        self.assertEqual(number, 0)
        with self.assertRaisesRegex(ValueError, '^invalid type$'):
            render_input(None, 'xml')
        with self.assertRaisesRegex(ValueError, '^unsupported mode$'):
            render_input(3, 'xml')

    def test_fresh_records(self) -> None:
        a = parse_quantity(2)
        b = parse_quantity(2)
        self.assertIsNot(a, b)
        if a['kind'] == 'ok':
            a['quantity'] = 9
        self.assertEqual(b, {'kind': 'ok', 'quantity': 2})

if __name__ == '__main__':
    unittest.main()
```

Run:

```bash
python -m unittest -v test_quantity
```

The expected baseline is 14 passing tests. The subtests cover multiple inputs; the test count is the number of test methods, not the number of independent inputs. Check the exit status. Do not claim that the test suite proves correctness for every possible Python object.

### 12.6 Controlled defect experiments and debugging

In the disposable directory, save a clean copy of the implementation or use version control. Introduce one defect at a time, rerun the full suite, record failures and restore before the next experiment. Do not change the test expectations to match the defect.

| Defect ID | Mutation | Expected detector |
|---|---|---|
| DFT-01 | Remove the initial bool rejection in `parse_quantity` | `test_type_rejection` (True and False become success records) |
| DFT-02 | In `format_qty`, return `qty` instead of `str(qty)` for text mode | `test_formatter_exact_types` and `test_end_to_end` |
| DFT-03 | In `parse_quantity`, remove `not raw.isascii() or` from digit checking | `test_invalid_digits` (non-ASCII decimal digits may now parse) |

A formatter returning the wrong type can still satisfy the broad implementation return annotation; the unit test detects the violated input/output relationship. Restore the clean implementation, run the complete suite again and record the result. If a mutation survives, improve your independently derived tests; retain the original failure history. Do not inject defects into approved or shared curriculum files.

### 12.7 Acceptance criteria and deliverables

| Evidence | Required acceptance |
|---|---|
| Implementation | Q01–Q06 and documented error precedence, fresh records and bounded conversion |
| Positive checker | Successful exit and precise `assert_type` conclusions |
| Negative checker | N01–N13 individually accounted for, with intended error categories |
| Runtime | Baseline 14 tests pass, all three controlled defects detected, restored suite passes |
| Explanation | Hand-trace three examples, explain overload implementation versus declarations, absence policy and tag narrowing |
| Independent variation | Add a new mode or new result kind in a disposable copy, update declarations and runtime branches, demonstrate checker and test evidence |
| Evidence log | Actual Python/checker versions, commands, outputs, exit codes, test inputs, defect diffs, assumptions and blockers |

If a mandatory checker or prerequisite is unavailable, mark the affected acceptance item blocked, not passed. The lab is part of learning evidence, not the completion of the module project.

## 13. Systematic debugging, review and engineering trade-offs

### 13.1 Diagnose the layer before fixing the problem

When code fails, first decide whether the reported issue is a static interface mismatch, an incorrect runtime branch, a domain-validation defect, or an inconsistency in the contract itself. A checker is not a substitute for a traceback, and a successful runtime run is not a substitute for checking a caller's type assumptions.

| Symptom | Investigation | Corrective approach |
|---|---|---|
| A string method is rejected on a union | Write the declared type and trace both branches | Narrow before the operation; check every alternative |
| A nullable value fails at runtime | Inspect actual value and the path that reaches the operation | Handle `None` explicitly; test zero and empty values separately |
| No overload matches a configuration string | Inspect static argument type, not just its current value | Parse into `Mode` or redesign the declared API if arbitrary strings are truly legal |
| Literal overload is never selected | Compare parameter coverage and declaration order | Place specific before general; prefer disjoint domains |
| Overloads overlap unsafely | Consider a caller typed using the wider input | Make output promises compatible or separate functions |
| Positive checker passes but text mode returns int | Inspect implementation and expected return class | Correct the runtime branch; test exact types per mode |
| Tagged result raises `KeyError` | Determine tag, actual keys and validation origin | Narrow validated variants; reject raw malformed records at the boundary |
| New tag breaks exhaustiveness | Identify the new result variant and all consumers | Implement its behavior; update tests rather than remove `assert_never` |
| `reveal_type` prints a runtime class | Determine whether Python or the checker ran | Use checker output for static evidence |
| Negative suite fails with an import error | Check environment, file paths and tool version | Repair setup; do not mark intended cases verified |

Work from a minimal reproducible case. Write the expected static and runtime result on paper, locate the exact mismatch, change one assumption at a time, and rerun positive checks, negative checks and runtime tests. Do not infer absence from falsehood, rely on implicit conversion, or replace a contract with `Any` merely to silence errors. The diagnostic catalog and responsible use of casts are studied more deeply in M11.08.

### 13.2 Choose the smallest adequate abstraction

| Need | Prefer | Trade-off |
|---|---|---|
| One representation is sufficient | A concrete parameter/return type | Clearer than a union; less flexible by design |
| Several input representations, same output | Union parameter plus appropriate branch | No duplicated signatures; callers may need validation |
| Preserve the type of an element | Generic parameter and return relationship | Scales to many types; not suitable for arbitrary mode-to-type mapping |
| Small finite set of accepted config values | `Literal` alias, explicit parser | Cheap to communicate; raw runtime values still need checks |
| Output type changes with mode or argument shape | Overload variants | More precise for callers; declarations and tests must evolve together |
| Many combinations or complex mode-dependent behavior | Separate named functions, dedicated result classes, or a single typed result | Fewer overlapping variants, more explicit intent; changes call sites |
| Mutually exclusive record shapes | Tagged union or class-based union | Safer field access; a new variant requires handling in consumers |

A union annotation alone is a good choice when callers must handle every result regardless of the input. Overloads are valuable when a stable relationship is known and callers benefit from using the specific result without redundant checks. If a function grows a large table of unrelated overloads, reconsider the interface. A small set of separate operations such as `format_text` and `format_number` may be easier to document, test and evolve. Do not confuse flexibility with maintainability.

Adding a new literal or overload can change static inference and runtime semantics. For example, adding `'json'` to `Mode` without extending `format_qty` leaves a legal parser result that no formatter variant handles. Adding an overlapping broad variant can make previously rejected strings legal or alter the inferred return. Treat public typing signatures as compatibility contracts: update the implementation, every relevant caller, boundary rules, checker fixtures and behavioral tests together. When changing accepted inputs or error policy, record the decision and its migration implications. A successful check of an implementation in isolation is not a compatibility guarantee for its consumers.

### 13.3 Correctness, memory, security and code review checklist

Before accepting a change, ask:

- Does every operation have sufficient evidence on every reachable branch? Does an early return or exception actually exclude the alternatives it is supposed to exclude?
- Do `None`, zero, empty text, invalid text, booleans and missing keys remain distinguishable according to the stated requirements?
- Are the overloads disjoint or safely overlapping? Do defaults, keyword names, positional-only rules and runtime returns agree with them? Does every accepted mode have an explicit branch?
- Are literal values validated before external input crosses into a typed API? Is a raw `dict`, `Any`, or `cast` being used to bypass that boundary? Is the tag required and consistent with the fields?
- Are results fresh where ownership requires it? Could a mutable record or attribute change after narrowing? Are input size bounds checked before expensive work? Are complexity claims tied to actual operations rather than annotations?
- Is the error policy deliberate? Avoid silently substituting zero for invalid input; keep raw payloads, secrets, credentials and sensitive records out of error text and test evidence. Do not execute input as Python code.
- Are negative checker fixtures separate? Are tests derived from requirements rather than copied from the implementation? Do they verify actual classes as well as values where important? Can you reproduce the results from recorded commands?

Annotations and overload declarations contribute metadata and checker work; they do not perform the actual algorithm. Narrowing itself is static reasoning; the runtime conditions you write still have ordinary execution costs. For example, a type check, string comparison or length check is cheap for the small built-in values in this lesson, while scanning a large input is not. No benchmark or speedup claim is made here. The lab uses bounded synthetic inputs to isolate semantic correctness.

## 14. Independent practical exercises and industry applications

Attempt these without AI or copying the guided implementation. No full solutions are included. Use a fresh temporary workspace, Python 3.13, `typing`, `unittest`, and the same authorized checker configuration from §12. Use synthetic built-in values, not production payloads. Each exercise requires positive and negative static fixtures, independent runtime oracles, and a written design decision. If checker setup is blocked, record the missing evidence and revisit; do not self-certify.

### Exercise I01 — Nullable identifier normalization (foundation)

**Purpose:** Practice precise narrowing and distinguish absence from invalidity. **Prerequisites:** §§2–5; function definitions, `None`, string methods and exceptions. **Problem:** A local ingestion component receives `str | int | None`. Implement a function `normalize_id(value: str | int | None) -> str | None` that returns `None` only for a missing input. For integer input, reject bool and negative values, allow zero and values through 999,999, and convert to text. For strings, allow at most 20 characters before trimming, strip surrounding whitespace, reject an empty result and reject non-ASCII alphanumeric characters. Preserve case and leading zeroes for accepted strings. If an external value of an unrelated runtime type arrives, raise `ValueError` rather than implicitly converting it. Use only local data.

| Input | Expected output |
|---|---|
| `None` | `None` |
| `0` | `'0'` |
| `'  A09  '` | `'A09'` |
| `'0001'` | `'0001'` |
| `False`, `-1`, `1_000_000` | `ValueError` |
| `''`, `'   '`, `'ab-c'`, `'é'` or 21 characters | `ValueError` |
| `2.5` through an intentional runtime-negative call | `ValueError` |

**Implementation guidance:** Start with a branch diagram. Separate the absence path from invalidity. Hint 1: check `is None` before using any truthiness. Hint 2: `isinstance(value, bool)` matters even after `int` is established. Hint 3: inspect size before normalization, and use ASCII and alphanumeric checks separately. No class is necessary. Use no blanket diagnostic suppression. Bound the work on accepted strings; document why no unbounded scan is needed for rejected long built-in strings. Avoid logging raw identifiers.

**Verification and acceptance:** Add a test for every table row and at least two extra boundary inputs. Verify `None` and `''` do not become equivalent. Use a positive checker fixture that narrows the returned optional value and calls a string method. Use a negative fixture attempting that method without narrowing. Demonstrate a mutation that replaces the absence test with a truthiness test and a test that catches the defect. Restore the code. Deliver your implementation, test and checker evidence, branch trace and explanation of why the optional return does not permit arbitrary output. Clean up disposable files after preserving evidence.

### Exercise I02 — Mode-dependent batch summary (intermediate)

**Purpose:** Design overloads and prove input/output relationships. **Prerequisites:** §§6–9 and collection processing. **Problem:** Given a `list[int]` of synthetic request counts, implement `summarize_counts` with keyword-only `mode`. The default `'total'` returns the integer sum; `'label'` returns `total=<sum>` as text; `'values'` returns a fresh copy of the list. Accept an empty list. Reject unknown modes and, at runtime, non-lists, noninteger elements, bool elements, negative counts, values above 100,000, and lists longer than 1000. Do not modify input. Reject a raw invalid mode explicitly. Keep `mode` in a literal alias and write a small `parse_summary_mode(raw: object)` with a stated error policy.

| Call | Expected static type | Expected runtime result |
|---|---|---|
| `summarize_counts([2, 3])` | `int` | `5` |
| `summarize_counts([2, 3], mode='label')` | `str` | `'total=5'` |
| `summarize_counts([2, 3], mode='values')` | `list[int]` | new list `[2, 3]` |
| `summarize_counts([], mode='total')` | `int` | `0` |
| mode typed as all three literal values | `int | str | list[int]` | selected result |
| unsupported mode, boolean element, overlong list | rejected or invalid at runtime as appropriate | `ValueError` |

**Implementation guidance:** Sketch public call shapes, then one implementation accepting all of them. Hint 1: only the default variant permits omission. Hint 2: validate every element before performing the operation. Hint 3: if returning the input list in values mode, ask who owns it; a fresh copy is required. Avoid an unrestricted `str` overload solely to permit raw data. Runtime tests may intentionally call the typed interface with invalid arguments; keep those calls out of checker-positive fixtures. No class or network service needed.

**Verification and acceptance:** Verify three exact return types, default and keyword-only binding, a mode union call, empty results, max input length and out-of-range elements. Provide negative cases for invalid mode, wrong positional use of mode and incompatible expected return. Compare a union-only signature with your overload version in a checker; explain which one gives the caller more information. Write tests for output ownership by mutating the returned list and checking original contents. Explain O(n) processing and O(n) references for the returned copy, with n bounded by 1000. Introduce a mutation that returns the original list, detect it and restore. Deliver source, fixtures, outputs, a small decision record comparing separate functions versus overloads and your acceptance evidence. Clean up temporary files after saving the record.

### Exercise I03 — Tagged model-evaluation result (advanced application)

**Purpose:** Model mutually exclusive states and exhaustive handling. **Prerequisites:** §§10–12, M10 enums/dataclasses and M11.05 `TypedDict`. **Problem:** For synthetic local model evaluation, describe three required-tag variants: `kind='ok'` with `score: float`; `kind='skipped'` with `reason: str`; `kind='failed'` with `error_code: Literal['invalid_input', 'timeout']`. A small boundary function receives a raw built-in dictionary and produces a fresh validated result or raises `ValueError`. Require the exact key set for each variant, reject unsupported tags, require a finite numeric score in [0.0, 1.0], exclude bool, normalize int scores to float, and require a nonblank reason of at most 100 characters (after validating type and checking length). Accept only the two specified error codes. The formatter receives the typed union, handles all three branches and uses `assert_never` for its exhausted internal path. Define and document deterministic display strings, using two decimal places for scores. No external inference calls or real model metrics.

| Raw input | Expected behavior |
|---|---|
| `{'kind': 'ok', 'score': 0}` | fresh ok record with `0.0`; display e.g. `score=0.00` |
| `{'kind': 'ok', 'score': 1.0}` | successful upper boundary |
| `{'kind': 'ok', 'score': True}` | rejected |
| `{'kind': 'ok', 'score': float('nan')}` or infinities | rejected |
| `{'kind': 'skipped', 'reason': 'no samples'}` | fresh skipped record |
| `{'kind': 'failed', 'error_code': 'timeout'}` | fresh failed record |
| unknown tag, missing field, extra field, wrong field, null reason | rejected |

**Implementation guidance:** Draw the variant table and error behavior before writing code. Hint 1: check outer dictionary type and expected field set before reading values; bound key count before copying or building sets. Restrict the lab to ordinary built-in dictionaries with synthetic string keys; state that assumption. Hint 2: reject boolean first and compare numeric range before conversion of possibly huge ints; avoid converting an unbounded integer to float before a range check. Use finite checks for floats (standard-library `math.isfinite`). Hint 3: return a fresh dictionary of the appropriate shape using known literal constants. Use a type alias for the union and narrow with the tag. No casts or raw `TypedDict` construction to evade validation. Decide whether a dataclass alternative would better serve an internal domain model; keep serialization separate.

**Verification and acceptance:** Create a positive checker fixture that accesses fields only within the corresponding branches. Negative cases: wrong tag assignment, accessing score before checking tag, and adding a fourth tag to a disposable union without updating the formatter. Expect the exhaustiveness check to report the unhandled variant. Write unit tests for each valid and invalid scenario plus score endpoints, non-finite values, invalid error code, blank and overlong reason, and input/result ownership. Test mutation by removing the boolean rejection or by replacing a branch with one that accesses the wrong key. Restore and retest. Describe the bounded local resource policy and avoid raw data in errors. Deliver a branch/record diagram, implementation, evidence, and comparison of tags versus class-based alternatives. Clean up after saving evidence.

### 14.4 Applications across the curriculum

| Discipline | Representative use | Design boundary |
|---|---|---|
| Software and backend engineering | Mode-dependent output formats, success/error responses, versioned API clients | A Python hint does not validate an HTTP payload or replace a schema |
| Data engineering | Parsed rows versus rejected rows, optional field handling, export modes | Preserve missing, zero and invalid as distinct states; keep rejection policy explicit |
| DevOps/SRE | Typed command options, successful versus failed status results | A literal mode does not enforce access control, authorization or safe shell execution |
| ML engineering | Inference or evaluation result variants; numeric versus explanatory output | Score range, tensor shape/dtype and numerical validity need separate contracts and checks |
| MLOps | Job-status and model-registry response types | Static exhaustiveness is useful when adding states; distributed state consistency remains a separate problem |
| GenAI and agentic AI | Typed tool results, success/error tags, structured configuration modes | Validate untrusted model outputs, tool arguments and authorization independently; never treat a type hint as a security boundary |
| AI infrastructure | Provider adapter output variants, usage summaries and configuration flags | Overload relationships do not guarantee latency, availability, resource budgets or correct billing |
| DSA and algorithm design | Selecting output format or processing union-valued records | Complexity belongs to the underlying algorithm, not the presence of a type annotation |

The common pattern is an explicit boundary: accept raw input, validate and construct a known typed value, process it through a precise interface, and test both legal behavior and failures. These are simplified use cases, not prescriptions for production systems. Full schemas, protocols, dependency direction, concurrency, security, deployment, and model-specific engineering are owned by their respective later modules.

## 15. Knowledge assessment — answer before checking

Do not run code or use AI for the first pass. Explain each answer using a short reasoning trace, not a memorized definition. You may then consult the lesson and create a minimal experiment. The questions are unsolved assessments; examples elsewhere in this lesson are references after your attempt.

1. What does the union `int | str` express, and what does it not say about the actual object?
2. Why can `str(value)` be safe for the two alternatives but `value.upper()` not be safe without refinement?
3. Draw the possible types before and after an early return for `None` and an `isinstance(value, str)` test for `int | str | None`.
4. What information survives a join where both branches assign a string to a new name but the original variable remains a union?
5. Explain why `isinstance(True, int)` is true and how an inventory contract can exclude booleans.
6. Why is `isinstance(raw, list[str])` not a reliable runtime validation operation? How would you return a verified `list[str]` instead?
7. Compare `if count:` and `if count is not None:` for `count=0`.
8. Explain the evaluation order in `isinstance(value, str) and len(value) > 0`.
9. Why can a check of a mutable attribute become invalid later? What does capturing an immutable local reference accomplish?
10. Compare static `reveal_type`, runtime `type` and `assert_type`.
11. Which of `Literal[3]`, `Literal[3.0]`, `Literal['a', 'b']`, `Literal[2+3]`, and `Literal[False]` are valid static forms? Why?
12. Why are `Literal[0]` and `Literal[False]` distinct despite runtime equality?
13. What type should an external mode parser return, and why should it reject unsupported values explicitly?
14. What does a union-return signature fail to communicate for a mode-dependent formatter?
15. Explain how `@overload` declarations and a final implementation are bound in an ordinary Python module. Why is this not runtime multiple dispatch?
16. Why is an argument accepted by the implementation but rejected at a call site possible for an overloaded function?
17. Describe the static return type expected for each literal call and for a union-typed mode.
18. Why can placing a broad string overload first shadow a literal-specific overload?
19. Why does reordering overlapping signatures not fix incompatible return promises?
20. How do omitted defaults and keyword-only parameters affect overload compatibility?
21. A checker accepts an implementation returning `str | int` but it returns `int` in text mode. What proof is missing, and how do you obtain it?
22. Draw the fields of both tagged parser result variants; explain which field access is illegal before discriminating and how to prove exhaustiveness.
23. Why is `assert_never` not a replacement for external dictionary validation?
24. Compare a literal overload, an ordinary union, a generic `TypeVar` relationship and separate named functions. Give a case where each is simplest.
25. Design a negative fixture and runtime test that would catch different failures in the quantity formatter. Explain why both are required.
26. State the local lab's error precedence, bound on accepted text length, and result ownership policy. Which of these are established by annotations alone?

### Assessment procedure

Use a three-column record: question ID, independent explanation, counterexample or experiment. Mark each as correct, partially understood or incorrect after comparing with the relevant section and running a suitable experiment. For incorrect answers, return to the associated concept and explain the corrected mechanism in your own words before attempting a fresh variation. Do not mark a guessed or copied answer as mastery. If possible, have another learner review a branch trace and challenge one assumption. At the end, write your own question about an overloaded API whose runtime behavior could violate its static promise, then design a test that exposes the failure.

## 16. Mastery verification and downstream handoff

### 16.1 Lesson completion gate

| ID | Skill/evidence | Acceptance criterion |
|---|---|---|
| M03-01 | Admission diagnostic | Explain all five prerequisite questions and implement a small example without assistance |
| M03-02 | Union and control-flow reasoning | Correctly trace `int | str | None` through branch, join and early return, including zero and empty values |
| M03-03 | Runtime type reasoning | Explain bool/int subtyping, outer versus element check, and the limits of mutation-sensitive narrowing |
| M03-04 | Literal contract | Design a finite mode alias and an explicit raw parser; demonstrate invalid-mode rejection |
| M03-05 | Overload contract | Write disjoint mode overloads with correct return types, defaults, binding and a single implementation |
| M03-06 | Static verification | Positive fixture passes; N01–N13 each diagnosed as intended, with raw logs and checker version |
| M03-07 | Tagged union | Independently model two or more variants and demonstrate narrowing and exhaustiveness |
| M03-08 | Runtime verification | All 14 tests pass; detect DFT-01–03, restore and rerun; test additional independent boundary inputs |
| M03-09 | Independent implementation | Complete I01–I03 without copying solutions; show tests and intended checker outcomes for each |
| M03-10 | Design and security reasoning | Defend bounded validation, errors, ownership and choice of abstraction; identify one counterexample for static-only reasoning |
| M03-11 | Evidence and independent defense | Reproduce the environment and commands, explain all code changes without AI, answer assessment and remediate gaps |

All applicable critical checks must pass before marking mastery. A runtime-only pass is partial evidence. If a checker is unavailable, keep M03-06 and any checker-dependent exercises blocked. If a negative fixture produces an unexpected diagnostic or silently passes, investigate rather than averaging the outcome into a completion score. Missing evidence, unsafe behavior, an incorrect branch, or unresolved error policy prevents acceptance.

### 16.2 Record learning evidence

In your existing stage progress/evidence location (do not add new curriculum folders), record:

```text
Lesson: M11.03 / 03-type-narrowing-overloads-and-literal-types.md
Workspace:
Python executable / version / implementation / OS:
Checker / exact version / config / authorized dependency source:
Admission diagnostic: pass / gaps / remediation
Expected static types and actual checker output:
Positive checker command / exit code / output:
Negative case IDs / actual diagnostic / exit code / disposition:
Runtime commands / exit codes / actual outputs:
Acceptance test IDs / inputs / expected / observed / status:
Controlled defect ID / diff / failed tests / restoration result:
Independent exercise evidence and design decisions:
Security, input size and ownership assumptions:
No-AI defense: what I implemented, traced and changed independently:
Outstanding limitations / blockers / next remediation step:
Mastery gate status: pending / blocked / verified with evidence
```

When using AI assistance after the independent attempt, compare the suggested signatures with the stated call contract and inspect every changed line. Keep an independent test oracle. Reject a suggestion that deletes negative fixtures, substitutes `Any` or casts for missing evidence, hides diagnostic output, mocks the function under test, widens a fallback without justification, removes validation, or changes expected results merely to pass tests. Test a new input the suggestion has not seen. Explain why the proposed fix changes behavior, rerun positive and negative checks, inspect the diff and retain an honest record of actual versus expected results. Do not include secrets or real application data in prompts, examples or logs.

### 16.3 Compatibility and portability reference

| Feature | Standard-library / syntax baseline | Migration note |
|---|---|---|
| `typing.overload`, `typing.Union`, `typing.Optional` | Python 3.5+ | Traditional spelling for older supported runtimes; check actual support policy |
| `Literal`, `TypedDict` | Python 3.8+ | Older runtimes may have compatible `typing_extensions` backports; choose only supported versions |
| `list[T]` as an ordinary runtime expression | Python 3.9+ | Use traditional `typing.List` for older environments where necessary |
| `X | Y` for ordinary runtime type expressions, including suitable classes in `isinstance` | Python 3.10+ | `Union[X, Y]` for traditional typing spelling; tuple of classes for runtime tests |
| `typing.TypeAlias` | Python 3.10+ | Explicit legacy alias form; a normal type alias assignment may suffice |
| `typing.assert_never`, `typing.assert_type`, `typing.reveal_type`, `typing.get_overloads` | Python 3.11+ | Check a compatible `typing_extensions` release for applicable backports; do not assume every API exists in every release |
| `type Alias = ...`, modern type parameter syntax | Python 3.12+ | Parser syntax cannot be installed on an older interpreter via `typing_extensions` |

These are feature introduction versions, not recommendations to use unsupported interpreters. This lesson uses the roadmap's Python 3.13 baseline, traditional explicit aliases where appropriate, and no new syntax beyond that baseline. Check interpreter and checker target versions separately. A checker can analyze code targeting a specified Python version but it does not replace actually executing the code on the deployment interpreter. For migration, compare the same positive and negative cases before and after the change; do not assume precise inference is identical across tools. The exact previous checker pin is retained for continuity, not as a claim that it is the newest. Record the actual installed version and review its compatibility with the target interpreter before use.

### 16.4 Handoff

This lesson prepares you for the next scheduled file, `11-type-variance-annotated-typeguard-and-typeis.md`. That file will explain generic assignability and custom narrowing predicates, including when a user-defined predicate can lead a checker to an incorrect conclusion. Later M11.06–07 develop structural interfaces and test doubles; M11.10 develops callable signature relationships; M11.08–09 deepen diagnostics and runtime validation. Do not proceed as if an unchecked assertion of a type is equivalent to validated data.

The typed parser and formatter patterns contribute to Module 11's `Projects/01-typed-validation-contracts.md` and the stage-level reusable Python validation library project. They are practice components, not the completed projects. The module's project and completion gate require independent checker and runtime evidence; completing this document alone does not fulfill them.
