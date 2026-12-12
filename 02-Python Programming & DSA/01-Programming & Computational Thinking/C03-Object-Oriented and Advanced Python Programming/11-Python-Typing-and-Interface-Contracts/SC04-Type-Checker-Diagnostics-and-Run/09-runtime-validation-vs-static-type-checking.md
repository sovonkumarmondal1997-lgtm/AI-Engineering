# 11.09 — Runtime Validation vs Static Type Checking

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C03-Object-Oriented and Advanced Python Programming/`  
**Module:** `11-Python-Typing-and-Interface-Contracts/`  
**Subcategory:** `SC04-Type-Checker-Diagnostics-and-Runtime-Validation/`  
**File:** `09-runtime-validation-vs-static-type-checking.md`  
**Scheduled design position:** C03 29/69 · M11 11/17  
**Python baseline:** 3.13  
**Suggested study time:** 4–6 hours including guided lab; allow more for independent exercises and remediation.

## 1. Purpose, prerequisites and learning outcomes

Suppose a model-evaluation application receives a JSON request containing a run identifier, a batch of samples, numerical scores and evaluation options. The programmer defines a `TypedDict` describing the request. The service still receives missing keys, booleans where scores should be integers, repeated identifiers, very large arrays and malformed JSON. The annotation describes an intended contract; it does not make the request conform to that contract.

The engineering objective of this lesson is to establish a trustworthy transition from **untrusted input** to **validated typed data**. You will separate the static description of a value from the work of inspecting the actual value and from the business rules that determine whether it is acceptable. The distinction is essential in backend APIs, ETL, model-serving gateways, retrieval pipelines, configuration loaders and agent tool interfaces. Those systems often receive values from a different process or from an AI model that the Python type checker cannot examine in advance.

This is the final theoretical lesson of Module 11. It integrates earlier typing and object-modelling lessons and prepares you to design the typed-validation-contracts project. It is not a replacement for the stage's full validation-library project, production API security, database transactions, data-engineering schema governance or ML model monitoring.

| Prerequisite | Owning lesson/module | Admission task |
|---|---|---|
| Built-in types, comparisons, truthiness, dictionaries and lists | M02–M03, M05 | Distinguish `0`, `False`, `None`, a missing dictionary key and `'0'` |
| Functions, return values, exceptions and input validation | M04, M06 | Implement an integer range check that raises `ValueError` rather than uses `assert` |
| JSON processing and resource boundaries | C02 structured-data lessons | Decode a small synthetic JSON string; handle invalid JSON |
| Environments and automated tests | M08–M09 | Identify the interpreter and write a test that expects a specific exception |
| Dataclasses and frozen models | M10.08–09 | Explain why a frozen dataclass containing a list is not deeply immutable |
| Type annotations, generics and narrowing | M11.01–03 | Narrow `object` using `isinstance` and preserve the narrowed type |
| Advanced typing, TypedDict and metadata | M11.04–05, M11.11 | Explain `NotRequired`, `None`, `Annotated`, and why custom narrowing predicates need tests |
| Protocols, interfaces and callable contracts | M11.06–07, M11.10 | Distinguish a typed signature from a behavioral contract |
| Diagnostics, Any, object and cast | M11.08 | Explain how `cast(int, '3')` differs from `int('3')` |

**Admission diagnostic:** without AI assistance, predict what happens for `isinstance(True, int)`, `int(2.9)`, `bool('false')`, and `json.loads('null')`. Explain whether valid JSON guarantees a valid request. Write a tiny parser accepting an integer zero and rejecting a negative number. If you cannot explain your implementation, revisit the relevant lesson before attempting the guided lab.

After this lesson you should be able to:

- Identify boundaries and write an explicit data contract with shape, type, range, cross-field rules, missing-value policies and error behavior.
- Explain what static checking and runtime inspection can and cannot prove; choose `object` at an uncertain boundary.
- Validate nested structures without laundering untrusted values through `Any`, casts, or assertions.
- Distinguish strict rejection, conversion, normalization, defaults and intentional coercion; state what information changes.
- Produce a fresh `TypedDict` or domain model, protect its invariants through ownership and appropriate construction, and reject malformed data before side effects.
- Explain validation-library capabilities and limitations; reproduce a small optional strict/coercive comparison.
- Verify passing and failing static fixtures separately from runtime tests, including semantic counterexamples.

**Learning method:** predict → trace → hand-write → execute → compare → deliberately introduce a defect → test → explain the mechanism without AI. D-numbered programs are standalone runtime demonstrations with expected outputs, not a single strict-checked module. A few deliberately violate static assumptions to show their runtime consequences. The guided lab has separate checker targets and runtime tests. Do not interpret expected results as records of your own execution.

## 2. The two verification gates and the application boundary

### 2.1 Four different questions

| Question | Mechanism | Example | What it does not prove |
|---|---|---|---|
| Is the source syntactically valid Python? | Parser/compiler | `python -m py_compile parser.py` | That a call uses compatible types |
| Do the declared/inferred types fit together? | Static checker | A function accepting `int` rejects a `str` argument statically | That the integer is within the allowed domain range |
| Is this particular value acceptable? | Runtime validation | The score is exactly an integer between 0 and 100 | That the full algorithm is correct or the user is authorized |
| Does the system satisfy its intended behavior? | Behavioral tests and wider verification | No write occurs when any sample is invalid | That all possible future behavior is correct |

Static analysis uses annotations, inferred types, imported declarations and control flow to reason about program operations. It normally does not execute the business program on every possible input. Python execution instead uses actual objects: their type, state, methods and values. Runtime type inspection asks questions about these objects. Validation interprets the answers under application policy. A runtime validator is ordinary executable logic, so it can be wrong, incomplete or bypassed.

A **boundary** is where data enters a component with a different set of guarantees. External HTTP requests, queue messages, environment variables, CSV rows, JSON documents, model-generated tool arguments, third-party SDK responses and data loaded from a database may all cross boundaries. A component receiving a validated model directly from its own parser under documented ownership is a different boundary from a network-facing endpoint receiving arbitrary bytes.

```text
 DESIGN TIME                               EXECUTION TIME
 ---------------------------              ---------------------------------------
 Type declarations + source                Untrusted bytes / objects
            |                                         |
            v                                         v
       Static checker                           Decode / inspect shape
            |                                         |
            v                                         v
   Passing or diagnostics                    Validate values + relationships
                                                      |
                                         failure -----+----- success
                                            |                  |
                                     Safe error code     New typed model
                                                               |
                                                     Business logic / effect
                                                               |
                                                     Independent behavior tests
```

The gates are complementary, not sequential prerequisites for Python to execute. A file can run even when a checker rejects it. A valid checker result can coexist with a validation failure or behavioral error. A correct input validator cannot replace authentication, authorization, concurrency control, resource quotas, output validation or tests of the consumer. The diagram shows an architectural flow, not a guarantee that every possible data source is safe.

### D01 — Statically compatible is not semantically valid

```python
def percentage(score: int) -> str:
    return f'{score}%'

print(percentage(-5))  # Expected: -5%
print(percentage(101))  # Expected: 101%
```

A checker can accept both calls: each argument is an integer and the implementation returns a string. If this API promises percentages in the closed interval [0, 100], the implementation fails the business contract. A checker cannot infer that range from the type `int`. A test based on a requirement, not the implementation, must reject those inputs or the parser must establish the invariant before the function is called.

### D02 — Annotations do not rewrite a runtime object

```python
from typing import cast

raw: object = '12'
claimed = cast(int, raw)
print(type(claimed).__name__, claimed is raw)  # Expected: str True
converted = int('12')
print(type(converted).__name__, converted)  # Expected: int 12
```

The cast tells a checker to use a different static view. Conversion is an operation that can create a different value. Neither establishes a nonnegative bounded score on its own. A validator checks that the policy accepts the result. A cast of untrusted data has no runtime proof behind it; do not use it as a substitute for a parser.

### D03 — TypedDict is a static dictionary-shape contract

```python
from typing import TypedDict

class Row(TypedDict):
    qty: int

row = Row(qty='two')
print(type(row).__name__, row['qty'])  # Expected: dict two
try:
    print(isinstance(row, Row))
except TypeError:
    print('no TypedDict instance check')  # Expected: no TypedDict instance check
```

The `Row` call constructs a dictionary, even when the value contradicts its annotated field. The checker should flag the wrong field type; the interpreter does not validate it. `isinstance` cannot use a `TypedDict` class as a schema. When returning a `Row` from a validator, construct it from separately validated field values. That connects a runtime proof to the static declaration without requiring an unchecked assertion of type.

## 3. Design the data contract before the parser

A **data contract** describes acceptable inputs and outputs, their meaning, and what happens when the rules are violated. A schema is often a machine-readable representation of some of these requirements, while a contract also includes semantic rules, error behavior, versioning and ownership. Start with written requirements, not a collection of ad hoc `if` statements. Ask these questions for each field:

| Dimension | Questions to settle | Score example |
|---|---|---|
| Shape | Object, array, scalar? Which keys? | Record containing `qty` |
| Presence | Must a key exist? Is a default provided? | `qty` required |
| Nullability | Is explicit `None`/JSON `null` allowed? | No |
| Type | Exact built-in or compatible subclasses? | Exactly `int`, excluding `bool` |
| Value domain | Range, allowed values, length, units? | 0 to 100 inclusive |
| Relationships | Unique? Ordered? Must match another field? | Sample ID unique in a batch |
| Transformation | Reject or convert? Normalize strings? | No silent conversion |
| Ownership | Retain original object? Copy? Freeze? | Fresh model with immutable members |
| Failure | Exception, error result, aggregation? | First failure with fixed field path and code |
| Resource policy | Max bytes, nesting, count, work? | 4096 bytes, max 8 samples in lab |

The checker describes types but does not generally encode all these restrictions. `Literal` can represent a small finite set of allowed values statically; it is still not automatically enforced at runtime. `Annotated` can carry range metadata; metadata has no effect unless a consumer interprets it. A `NewType` can distinguish an identifier statically but does not make a malformed string valid. `Final` or a frozen model is not a proof of valid construction.

### 3.1 Missing, null and false are distinct

A dictionary lookup using `.get()` without a separate presence check collapses a missing key and an explicit `None` into the same result. Sometimes that is the contract, sometimes it is a bug. A truthiness check collapses even more states: empty string, zero, `False`, empty list and `None` all evaluate as false in ordinary Python contexts. These values are often legal and semantically different. The previous narrowing lesson established `is None` as the precise way to distinguish a null value.

### D04 — Missing versus explicit null

```python
records = [{}, {'limit': None}, {'limit': 0}, {'limit': False}]
for record in records:
    if 'limit' not in record:
        print('missing')  # Expected: missing
    elif record['limit'] is None:
        print('null')  # Expected: null
    else:
        print(type(record['limit']).__name__, record['limit'])
        # Expected on subsequent iterations: int 0 / bool False
```

Trace all four rows. The first needs an explicit missing-key policy; the second is present but null; the third may be a legitimate zero; the fourth is present but a different exact type. The values `0` and `False` compare equal in Python, so equality is insufficient for distinguishing an exact type policy. If a contract permits omitted and null label values to mean the same thing, document that choice rather than letting `.get()` decide accidentally.

### 3.2 Unknown keys and schema evolution

Reject unknown keys when typos and unexpected fields are high risk, especially for configuration and tool arguments. Ignore unknown keys only under a documented forward-compatibility policy, and ensure they cannot influence decisions or be propagated to trusted outputs. Preserve unknown keys only when a consumer explicitly needs them, and validate their representation too. These are alternatives, not universally correct defaults. Strict rejection makes version mismatches visible but can break older consumers when senders add fields. A versioned contract or compatibility adapter can make changes intentional. Do not claim `TypedDict` enforces an unknown-key policy at runtime. The lab deliberately chooses reject; a later interface can adopt a different policy with new tests.

## 4. Runtime type inspection and its limitations

### 4.1 `isinstance`, exact type and subtypes

`isinstance(value, SomeClass)` tests whether a value is an instance of the specified class or an accepted subclass/registered relationship. A tuple of types or compatible runtime union can express alternatives. `type(value) is SomeClass` asks whether the object's concrete type is exactly that class. Use normal `isinstance` for substitutable application types; use exact-type checks for a documented plain-data policy when subclasses or `bool` must not pass. Exact checks intentionally reject otherwise valid subclasses and may be too restrictive for general Python interfaces. Some classes customize instance checks; do not treat arbitrary plugin objects as inert data merely because a test succeeds.

### D05 — Why booleans need deliberate handling

```python
class Count(int):
    pass

for value in [0, True, Count(2), '2']:
    print(isinstance(value, int), type(value) is int)
    # Expected in order: True True / True False / True False / False False
```

`bool` is a subtype of `int`. For many APIs accepting integer-compatible values, a subtype is acceptable. For a wire contract that distinguishes JSON numbers from JSON booleans, accepting `True` as quantity 1 is a defect. Test this explicitly. The same applies to other built-in subclasses if your declared boundary promises plain decoded data. Rejecting an integer subclass is an application policy, not a general rule of Python typing.

### D06 — Parameterized collection hints are not runtime schema predicates

```python
values = [1, 'two']
print(isinstance(values, list))  # Expected: True
try:
    print(isinstance(values, list[int]))
except TypeError:
    print('generic alias is not a runtime element test')  # Expected: generic alias is not a runtime element test
print(all(isinstance(value, int) for value in values))  # Expected: False
```

A runtime check on the outer container does not inspect its elements. `all` short-circuits on the first false condition, and it is true for an empty iterable. Therefore an element predicate must be supplemented by a length rule when emptiness is disallowed. An `isinstance` tuple with a parameterized generic may fail only on certain paths because instance checks can short-circuit; do not rely on that accident.

### D07 — Inspecting a protocol does not validate behavior

```python
from typing import Protocol, runtime_checkable

@runtime_checkable
class Reader(Protocol):
    def read(self) -> str: ...

class WrongReader:
    def read(self) -> int:
        return 3

reader = WrongReader()
print(isinstance(reader, Reader), type(reader.read()).__name__)  # Expected: True int
```

The runtime check sees the required member but does not inspect its return annotation or its behavior. A static structural assignment of `WrongReader` to `Reader` should fail. If the actual result comes from an untrusted integration, its data must still be checked. This connects M11.06–07 with boundary validation without re-teaching the whole protocol mechanism.

### 4.2 Runtime introspection is not a security sandbox

Reading `__annotations__` or `get_type_hints()` can help tools interpret contracts. Some annotation evaluation can execute code. Arbitrary objects can define properties, custom iteration, custom equality and conversion hooks. Do not evaluate annotations or execute object methods originating from untrusted code as if they were plain data. Reject non-plain built-in objects where the boundary promises JSON-shaped data. This reduces exposure to surprising hooks, but it is not isolation against malicious code already executing inside the interpreter. For hostile byte inputs, parse with an appropriate bounded decoder and control process-level resource use. Never use `eval` or unsafe deserialization as a validation shortcut.

## 5. Explicit validation: from raw object to a typed result

### 5.1 Separate inspection from construction

A useful small parser has a precise signature:

```text
parse(raw: object) -> ValidatedType
precondition: input may be invalid, subject to documented resource/ownership assumptions
success: returns a freshly constructed value satisfying the data contract
failure: raises a documented validation exception; does not mutate input or commit effects
```

Here `object` permits the caller to supply uncertain data while forcing the implementation to establish useful types before operations. Unlike `Any`, it does not automatically permit arithmetic, indexing or arbitrary member access statically. It is not a runtime restriction. After `isinstance` the checker may infer the outer type, but `isinstance(raw, dict)` alone cannot prove the key or value types. Assign uncertain contents to `object` variables and validate them. Construct the output from values that have been narrowed. Avoid returning the original mutable object as a more specific typed container merely because one pass of inspection succeeded.

### D08 — The roadmap's minimal typed parser

```python
from typing import TypedDict

class Row(TypedDict):
    qty: int

def parse(raw: object) -> Row:
    if not isinstance(raw, dict):
        raise ValueError('expected mapping')
    qty: object = raw.get('qty')
    if not isinstance(qty, int) or isinstance(qty, bool) or qty < 0:
        raise ValueError('invalid qty')
    return {'qty': qty}

print(parse({'qty': 2}))  # Expected: {'qty': 2}
for bad in [{}, {'qty': True}, {'qty': -1}]:
    try:
        parse(bad)
    except ValueError as exc:
        print(str(exc))  # Expected: invalid qty (three times)
```

Execution trace for `{'qty': 2}`: inspect outer dictionary → extract uncertain `qty` → establish integer type → exclude booleans → check nonnegative range → create a new dictionary. The output satisfies the small contract of this demonstration. It deliberately uses the roadmap's permissive mapping behavior: dictionary subclasses can pass, unknown fields are ignored, a missing key and explicit null have the same error, and integer subclasses other than `bool` can pass. Those are limitations, not a production recommendation. The later lab chooses stricter exact built-in types, explicit missing/unknown-key errors, and resource bounds. That is an extension of the example, not a silent change to its requirements.

### D09 — Explicit missing, extra and range checks

```python
from typing import TypedDict

class Row(TypedDict):
    qty: int

def strict_row(raw: object) -> Row:
    if not isinstance(raw, dict) or type(raw) is not dict:
        raise ValueError('shape')
    if len(raw) != 1 or 'qty' not in raw:
        raise ValueError('keys')
    qty: object = raw['qty']
    if not isinstance(qty, int) or type(qty) is not int:
        raise ValueError('type')
    if not 0 <= qty <= 100:
        raise ValueError('range')
    return {'qty': qty}

for candidate in [{'qty': 0}, {'qty': '0'}, {'qty': 101}, {'qty': 0, 'x': 1}]:
    try:
        print(strict_row(candidate))
    except ValueError as exc:
        print(exc)
# Expected: {'qty': 0} / type / range / keys
```

The order matters: range checks run only after establishing the integer type. This small example assumes JSON-like keys from a plain data source; for direct arbitrary Python objects, key inspection before lookup is safer. The lab explicitly validates keys before lookup. A parser should not call `str(raw)` or convert unknown keys to strings simply to make the shape match. Treat value type and semantic range as distinct errors.

### 5.2 Why not `assert`?

Use assertions to express developer assumptions or demonstrate expected results, not to reject external input. The interpreter can omit assertions under optimized execution (`python -O`). Explicit conditionals and exceptions remain operational. Validation failure is not an optimization-dependent event; the API must reject invalid data regardless of that interpreter setting. Tests using the `unittest` assertion methods are ordinary calls and remain present in optimized mode, although normal development and checker fixtures should still use the baseline mode for reproducibility.

### D10 — A conditional is a boundary contract

```python
def quantity(value: object) -> int:
    if not isinstance(value, int) or type(value) is not int or value < 0:
        raise ValueError('invalid quantity')
    return value

print(quantity(0))  # Expected: 0
try:
    quantity(-1)
except ValueError:
    print('rejected')  # Expected: rejected
```

Reason about the conditions left to right. Only a plain integer reaches the comparison. On the success path, the returned value meets type and domain requirements. This is a small, testable proof obligation, not a claim that all callers have been validated.

## 6. Conversion, coercion and normalization

A strict parser accepts only representations in the contract. A coercive parser accepts a wider documented set and transforms it into a canonical representation. Normalization transforms values within the representation, for example removing surrounding whitespace if allowed or converting case for a case-insensitive identifier. A default fills in an explicitly permitted omitted value. These are policy choices; they are not interchangeable.

| Operation | Input | Output or outcome | Concern |
|---|---|---|---|
| Strict integer validation | `'12'` | Reject | Clear contract, less permissive integration |
| Integer conversion | `'12'` | `12` | May erase representation information |
| Integer conversion | `2.9` | `2` | Truncates rather than verifies integer value |
| Boolean constructor | `'false'` | `True` | Truthiness is not textual boolean parsing |
| String normalization | `' A '` | `'A'` if specified | May collapse distinct identifiers |
| Default | missing key | chosen value | Should not replace explicit null unless specified |

### D11 — Ordinary conversion has its own semantics

```python
print(int('12'), int(2.9), int(True))  # Expected: 12 2 1
print(bool('false'), bool(''))  # Expected: True False
print(int('  +02 '))  # Expected: 2
```

`int` accepts forms that a wire protocol may forbid. For example, a service can require canonical nonnegative decimal text with at most three digits and no leading zero except `0`. Calling `int()` alone would not enforce this grammar. Do not silently turn `2.9` into 2 in model settings or convert a boolean into a score. Where conversion is needed, first validate the original representation, then convert, then check the resulting domain value. This prevents accidentally broad coercion and bounds expensive conversions.

### D12 — Deliberate bounded coercion

```python
import re

def parse_decimal_score(value: object) -> int:
    if not isinstance(value, str) or type(value) is not str:
        raise ValueError('text required')
    if len(value) > 3 or re.fullmatch(r'(?:0|[1-9][0-9]{0,2})', value) is None:
        raise ValueError('noncanonical decimal')
    score = int(value)
    if score > 100:
        raise ValueError('out of range')
    return score

for raw in ['0', '100', '02', '٢', '+2', '101']:
    try:
        print(parse_decimal_score(raw))
    except ValueError:
        print('reject')
# Expected: 0 / 100 / reject / reject / reject / reject
```

The regular expression uses ASCII digits intentionally rather than a more general Unicode decimal category. No whitespace stripping or normalization occurs. The grammar, conversion and semantic bound are separate. This is a distinct input contract from the strict integer lab. If the application accepts both text and integers, implement both cases deliberately, document errors and test every permitted and prohibited form. Do not accept an arbitrary object via `int(value)` because it may implement a conversion hook with side effects.

### 6.1 Cross-field and numerical validity

A real ML input may contain vectors of floats. `float` includes non-finite values. A type check cannot guarantee finiteness, dimension, distribution, sensible units or consistency across features. An actual validation rule should verify the numeric type policy, shape, dimensions, finite values and relevant ranges. Statistical drift and model-quality evaluation are different tasks; they require observations and cannot be deduced from a single input check.

### D13 — Finiteness is a value property

```python
import math

for number in [0.0, float('inf'), float('nan'), -1.0]:
    print(math.isfinite(number), 0.0 <= number <= 1.0)
# Expected: True True / False False / False False / True False
```

`math.isfinite` answers a different question from a range check. For a probability field, both should be considered; for an unrestricted finite feature, the probability range is inappropriate. Do not infer an application's domain policy from the Python type alone. The lab uses bounded integer scores so floating-point behavior is not part of the lab's main contract.

## 7. Nested structures, aliasing and stable outputs

For a list of records, validate the outer type and count first, then validate each record, then each field, then any rules relating records. If the shape can recurse arbitrarily, use an explicit depth/size limit and a well-defined traversal strategy, including cycle handling for in-process Python object graphs. JSON data itself does not encode cycles or shared object identity, but directly supplied Python containers may contain both. The lab accepts one fixed finite structure, not an arbitrary recursive schema.

```text
raw request (dict)
  ├── run_id (str)                   → exact type + identifier grammar
  ├── samples (list)                → type + count
  │     ├── item 0 (dict)           → required/allowed keys
  │     │     ├── sample_id (str)   → grammar
  │     │     └── score (int)       → exact type + range
  │     └── item 1 ...             → same field rules + uniqueness across items
  └── options (dict)                → keys + threshold + optional label
```

Do not start storing individual validated items as you go if the entire batch is required to be valid. Build a local result; only publish it after all rules pass. If an item is invalid at index 5, the first five may be valid individually but the batch is invalid. A later streaming or partial-success API can choose a different contract, but must specify whether partial results are accepted. Transaction semantics in a real database are not supplied by local validation.

### D14 — `all` is not a size policy

```python
empty: list[object] = []
print(all(isinstance(x, str) for x in empty))  # Expected: True
print(1 <= len(empty) <= 8)  # Expected: False
```

A common mistake is validating each element but forgetting the collection itself. A one-element heterogeneous list, empty list, excessive count and a non-list object must each receive the specified behavior. Validate counts before processing elements so an excessively large input can be rejected without walking it. A count bound does not bound the byte size of each element; separate limits are necessary.

### D15 — A fresh immutable representation avoids a stale check

```python
from typing import TypeGuard

def all_strings(values: list[object]) -> TypeGuard[list[str]]:
    return all(isinstance(x, str) for x in values)

raw: list[object] = ['A']
alias = raw
if all_strings(raw):
    snapshot = tuple(raw)
    alias.append(9)
    print(snapshot, raw)  # Expected: ('A',) ['A', 9]
```

The original list was valid at the instant the predicate ran, but another reference can mutate it later. The checker may continue to regard the narrowed list as `list[str]`. The tuple here contains only immutable strings, so the snapshot remains stable. A tuple containing mutable lists would not solve the nested ownership issue. The lab constructs new frozen objects with immutable leaves and an immutable tuple. Its direct-Python-data interface assumes exclusive access during validation; concurrent mutation is outside its guarantee. For external input, the byte decoder creates a new private graph. No generic deep copy is a substitute for establishing valid values.

## 8. Domain models and invariant enforcement

`TypedDict` is useful for a wire-shaped result that still needs ordinary dictionary operations and serialization. A dataclass can express a domain value with attributes, generated methods and an explicit construction policy. A frozen dataclass prevents normal attribute rebinding but is not automatically a validated object, and it does not recursively freeze mutable children. Validation may be implemented in a parser/factory, in the model constructor, or both, depending on who can create the object and what invariants every instance must uphold.

### D16 — Frozen is not the same as validated

```python
from dataclasses import dataclass

@dataclass(frozen=True)
class Score:
    value: int

bad = Score(-10)
print(bad.value)  # Expected: -10
```

The constructor accepts a statically valid integer with an invalid semantic value. Choose constructor validation when all ordinary instances must satisfy invariants regardless of their origin. Choose a trusted-constructor policy when parsing is the explicit architectural boundary and model construction is controlled inside the component. The second choice is simpler for some internal value representations but must not be described as universal instance validity. The lab uses a trusted-constructor policy, and its consumer assumes a validated origin. A public reusable model can strengthen that policy through constructor checks, which you will practice independently.

### D17 — `__post_init__` can enforce a model invariant

```python
from dataclasses import dataclass

@dataclass(frozen=True)
class Score:
    value: int

    def __post_init__(self) -> None:
        if type(self.value) is not int or not 0 <= self.value <= 100:
            raise ValueError('invalid score')

print(Score(0).value)  # Expected: 0
for value in [True, -1, 101]:
    try:
        Score(value)
    except ValueError:
        print('model rejected')  # Expected: model rejected (three times)
```

With the generated initializer, dataclass initialization assigns fields and calls `__post_init__`. Our check raises for invalid values before the constructor returns successfully. It is still ordinary Python code, not a security isolation mechanism: someone executing arbitrary code in the process can bypass ordinary construction or mutate state through low-level mechanisms. If nested members are mutable, constructor validation does not keep them valid after mutation. Prefer immutable leaves and ownership boundaries for values intended to remain stable.

### 8.1 Validation representation decision

| Approach | Use when | Main limitation |
|---|---|---|
| `dict[str, object]` | Inspecting heterogeneous uncertain fields | Caller still must inspect values |
| `TypedDict` | Precise static shape of trusted dictionary data | Mutable and no automatic runtime enforcement |
| Frozen dataclass + parser | Domain data used repeatedly in internal computation | Must control construction and nested immutability |
| Constructor invariants | Every normal constructor call must uphold essential rules | May duplicate validation unless rules are factored carefully |
| Schema/model library | Large nested schemas, recurring error handling, serialization needs | Dependency, coercion defaults, configuration and version semantics |

Do not create a new class for every scalar merely because a type checker can express it. Likewise, do not keep repeatedly validating a mutable raw dictionary in multiple layers when a single explicit parser can create a stable internal value. The right design reflects what varies and where trust changes.

## 9. JSON decoding, schema validation and safe errors

JSON decoding and domain validation are separate. The standard decoder maps JSON objects, arrays, text, numbers, booleans and null into Python values. A syntactically valid JSON document can decode to a scalar, a list, a dictionary missing required fields or a dictionary with wrong values. Store the result in a variable annotated `object` to prevent uncertain decoder results from spreading unchecked static `Any` into your application.

### D18 — Successful decoding does not establish a domain contract

```python
import json

for text in ['null', '[]', '{"qty": true}', '{"qty": -1}', '{"qty": 2}']:
    raw: object = json.loads(text)
    print(type(raw).__name__)
# Expected: NoneType / list / dict / dict / dict
```

All five strings are valid JSON. Only the last meets the strict positive example for a nonnegative integer quantity. In an application, a decoder failure and a contract failure may both be reported as client-input errors, but they have different causes. Preserve a stable code distinguishing these situations for remediation and tests.

### 9.1 Duplicate keys and non-standard numbers

A decoded dictionary no longer retains a duplicate key from the original JSON text. By default the standard decoder accepts repeated names and keeps the last value. It also accepts non-standard number tokens such as `NaN` and `Infinity`. A contract that rejects these must configure decoding itself; checking the final dictionary is too late for duplicate keys. `object_pairs_hook` receives the pairs for each object before they are collapsed. `parse_constant` can reject the non-standard constants. The two hooks are a small, justified use of the callable contracts studied earlier.

### D19 — Loss of duplicate-key information

```python
import json

text = '{"qty":1,"qty":2}'
print(json.loads(text))  # Expected: {'qty': 2}

def unique_pairs(pairs: list[tuple[str, object]]) -> dict[str, object]:
    result: dict[str, object] = {}
    for key, value in pairs:
        if key in result:
            raise ValueError('duplicate key')
        result[key] = value
    return result

try:
    json.loads(text, object_pairs_hook=unique_pairs)
except ValueError:
    print('duplicate rejected')  # Expected: duplicate rejected
```

Even repeated keys with identical values are rejected by this policy. The hook runs for nested objects as well. It deliberately does not echo the offending key, which might contain sensitive or attacker-controlled content. The hook sees decoded objects, so it does not provide streaming resource guarantees. Enforce payload bounds before decoding and consider decoder-level nesting restrictions and outer process limits for real hostile inputs.

### 9.2 Validation errors and information exposure

A useful validation error carries an error code, an application-controlled field path and a safe description. Do not concatenate untrusted values into error messages sent to a client or log. A parser that fails fast is simpler and limits work; a form-validation UI may choose to collect multiple errors, but must bound the count and avoid disclosing confidential content. Catch expected exceptions at the narrow boundary where they arise. Unexpected programming errors, unavailable dependencies and resource failures are different from invalid user input; do not broadly catch `Exception` and label everything a bad request.

For example, `samples[1].score: range` is enough to help a caller locate a rule violation without printing the invalid score or entire request. For unknown keys, use the controlled parent path and code `extra`, not the actual key. Python exception chaining can contain raw input inside the original exception; `raise ... from None` suppresses display of implicit chaining, not storage of the exception context. Do not export exception internals or full stack traces to an untrusted caller. Log only an allowlisted code/path and appropriate request metadata under a separate authorization/privacy policy. Never use actual customer data, credentials, prompts or tokens in this lesson's fixtures.

## 10. Runtime validation libraries — optional comparison

A schema library can reduce repetitive field inspection and supply structured errors, nested validation and serialization support. It interprets annotations and field metadata through its own runtime implementation; these features are not built into ordinary Python annotations. The roadmap does not require a schema dependency for the main lesson or project. The following optional comparison uses Pydantic v2; all main demonstrations, lab code and required unit tests otherwise use the standard library.

Pydantic's `BaseModel` defines fields; `Field` supplies constraints; `model_validate` validates Python data; `model_validate_json` validates JSON input using the library's own parsing path. Configuration determines whether extras are accepted/ignored/forbidden and whether input coercion is allowed. `ValidationError` indicates validation failure and can contain detailed input information. Different validation methods, types, options and library versions can have different conversion semantics even when strict mode is requested. Strict mode is not a blanket proof of every domain invariant, identical behavior across JSON and Python inputs, or protection against resource exhaustion. Test the exact behavior required by your application.

### D20 — Optional Pydantic strict versus coercive validation

```python
from pydantic import BaseModel, ConfigDict, Field, ValidationError

class ScoreModel(BaseModel):
    model_config = ConfigDict(extra='forbid')
    score: int = Field(ge=0, le=100)

print(ScoreModel.model_validate({'score': '2'}).score)  # Expected: 2
for payload in [{'score': '2'}, {'score': True}, {'score': 101}, {'score': 0, 'extra': 1}]:
    try:
        ScoreModel.model_validate(payload, strict=True)
    except ValidationError:
        print('rejected')  # Expected: rejected (four times)
print(ScoreModel.model_validate({'score': 0}, strict=True).score)  # Expected: 0
```

This demonstrates a specific field contract under a specific configuration. It does not establish that Pydantic enforces the lab's exact built-in type policy for all possible classes, that it rejects duplicate JSON names, or that every model instance must stay valid after construction. Model configuration, mutable state, assignment validation, trusted construction APIs and serialization require explicit attention. Do not bypass validation with construction methods intended for trusted values. Avoid printing full validation exceptions in an external response. For nested models, field constraints and cross-record checks must be designed and tested independently.

If you run this optional example, create a separate environment or use an already authorized installation of a compatible v2 version. Record the exact version with `python -m pip show pydantic` and consult its corresponding documentation. The comparison was designed for v2; the report records the author-side environment, not a recommendation to use a particular package release in production. Do not download random packages with similar names or install dependencies into a system interpreter. If the library is unavailable, skip this comparison and complete the standard-library lab instead. Functional reference for optional exploration: [Pydantic models and configuration](https://docs.pydantic.dev/latest/concepts/models/).

Other schema-validation approaches include JSON Schema validators, useful for language-neutral wire contracts. They have dialect and configuration differences; schema validation still needs business rules and a typed mapping into Python. Introducing schema registries, custom model plugins or framework-specific integration is outside the current lesson. Choose a library because it solves real maintenance problems, not because annotation syntax alone appears convenient.

## 11. G01 — Guided practical lab: Bounded evaluation-batch validation

### 11.1 Exercise definition and implementation contract

| Exercise property | Specification |
|---|---|
| Title and overview | G01: Decode a small model-evaluation request, validate nested data and build a stable model before admitting it to a local queue |
| Purpose | Separate type declarations, byte decoding, explicit validation, model construction, business calculation and side effects |
| Associated lesson | M11.09; reuses M11.05, 11.08, M10 dataclasses and M06 exceptions |
| Prerequisites | Admission diagnostic in section 1; dictionary/list access; `unittest`; local environment |
| Difficulty | Intermediate, guided |
| Tools/environment | Python 3.13, text editor, terminal, standard library `dataclasses`, `json`, `re`, `typing`, `unittest`; one pinned checker when available |
| Problem statement | A local synthetic evaluation service must accept only specified batch requests, report stable validation failures and enqueue no partially valid batch |
| Input | `parse_payload(raw: object)` for plain Python data; `parse_json(raw: bytes)` for bounded UTF-8 JSON |
| Output | Fresh `EvaluationBatch` on success; `ValidationError(path, code)` on invalid data; `BatchSummary` for validated models |
| Class/object requirements | Frozen `Sample`, `Options`, `EvaluationBatch`; tuple of frozen samples; immutable scalar leaves; simple typed summary dictionary |
| Interface/behavior | No mutation of input; no effect on validation failure; first encountered validation error; exact built-in data types; no implicit coercion |
| Assumptions | Direct-Python inputs are JSON-like plain data without concurrent mutation; no arbitrary code execution or hostile object internals; caller owns the queue |
| Concepts | `object`, explicit narrowing, TypedDict, model construction, exception contracts, callback hooks, ownership, tests |
| Resources | At most 4096 bytes per JSON document, 1–8 samples, identifier length 1–24, label length 1–40, fixed-depth domain schema |
| Evidence | Source files, independent test log, checker version/configuration and separate positive/negative logs, defect detection, design explanation |

### 11.2 Functional requirements and acceptance criteria

The request must be an exact built-in dictionary with exactly `run_id`, `samples`, and `options`. Keys must be plain strings. `run_id` and each `sample_id` contain 1–24 ASCII letters, digits, underscores or hyphens (no spaces, no normalization). Samples must be a plain list of 1–8 exact built-in dictionaries, each containing exactly `sample_id` and `score`. `score` is a plain integer from 0 through 100. Each sample identifier must be unique within the batch, compared case-sensitively. Options must contain `threshold`, a plain integer from 0 through 100, and may contain `label`, which is absent, `None`, or 1–40 printable characters in a plain string. An absent label and an explicit null intentionally produce the same internal `None`. Reject unknown keys at every level. Do not coerce values or modify them to fit.

`parse_json` accepts exact built-in `bytes` encoded in UTF-8, limits the byte length before decoding, rejects duplicates anywhere and rejects `NaN`/`Infinity`/`-Infinity` tokens. All normal malformed documents and expected decoder limitations handled by the code are reported under a stable error contract. It does not guarantee a universal CPU/memory or depth budget for every decoder implementation. `parse_payload` has no byte-decoding step and cannot detect duplicate keys that were previously collapsed. It validates the fixed-depth schema without traversing arbitrary extras.

| ID | Required outcome |
|---|---|
| G01-A01 | Valid nested request produces equal expected model fields; no input modification |
| G01-A02 | Reject wrong top-level type, missing keys, unknown keys and non-string keys |
| G01-A03 | Reject wrong identifier type, empty/overlong identifier and invalid characters |
| G01-A04 | Reject non-list, empty list, list over 8 samples |
| G01-A05 | Reject invalid item shape, missing/extra nested keys and wrong score type |
| G01-A06 | Accept score and threshold endpoints 0 and 100; reject out-of-range integers, booleans, subclasses, floats and text |
| G01-A07 | Reject repeated sample IDs; allow distinct IDs even if scores are equal |
| G01-A08 | Treat missing and explicit-null label identically; reject other types, empty, overlong or nonprintable strings |
| G01-A09 | Return newly constructed model with immutable ordinary members; changes to raw nested lists/dicts do not affect model |
| G01-A10 | Reject bad UTF-8, malformed JSON, excess bytes, duplicate names, non-standard constants and non-object JSON values |
| G01-A11 | Error messages contain only controlled path/code, not raw values or unknown key names |
| G01-A12 | Summary includes total count and count meeting inclusive threshold; zero is legitimate |
| G01-A13 | Submit appends exactly one valid batch; any failed validation appends nothing |
| G01-A14 | Positive static fixtures pass; isolated negative cases exhibit intended diagnostics; no unchecked casts or blanket ignores |
| G01-A15 | Runtime tests pass independently, intentional defects are detected, original implementation restored and tests rerun |

**Validation order:** for objects, type → object field-count bound → key types → required keys in declared tuple order → unknown keys. At a field, type precedes length/range. For a batch, top-level shape → run ID → samples container/count → samples in order (including duplicate check) → options shape/fields → model. The field-count bound is intentionally an early rejection: a record with too many fields reports `extra` even if a required key is missing. For JSON, type/size precede decode; decoding errors precede domain validation. Multiple simultaneous violations need not all be reported. Each isolated failure in the test suite has a known expected code.

### 11.3 Architecture and state transitions

```text
 bytes -- size/encoding/JSON hooks --> object (private decoded tree)
                                            |
 direct plain Python object ----------------+
                                            v
                                   checked plain objects
                                            |
                                +-----------+------------+
                                |                        |
                         validate samples         validate options
                                |                        |
                                +-----------+------------+
                                            v
                            EvaluationBatch (frozen)
                            |       |             |
                          run_id   tuple[Sample]  Options
                                    (frozen)      (frozen)
                                            |
                                  summarize(batch) → BatchSummary
                                            |
                                 submit() → local queue append

 Any validation failure before the model return → ValidationError → no append
```

The parser owns the construction of validated models. `Sample`, `Options` and `EvaluationBatch` are internal data carriers: their ordinary constructors are trusted and do not themselves enforce the semantic contract. Do not call them with untrusted values. Their frozen configuration prevents normal field rebinding, and immutable member types ensure the parser's returned graph is not aliased to the raw mutable containers. A caller deliberately constructing a malformed instance can bypass the parser; the tests demonstrate that limitation. `summarize` assumes a validated origin rather than revalidating all fields. If the consumer were publicly callable with arbitrary data, this assumption would need to be enforced by a boundary of its own. Real authorization and queue capacity policies are not model-validation rules and are outside the local lab.

### 11.4 Set up the lab workspace

Use a disposable local folder named `evaluation_batch_lab` outside the curriculum Markdown tree. The code files are exercise outputs, not new curriculum files. Create the following structure using your editor or your authorized shell.

```text
 evaluation_batch_lab/
 ├── batch_validation.py
 ├── test_batch_validation.py
 ├── checker_positive.py
 ├── checker_negative.py
 └── evidence/                  (your actual logs and notes)
```

Run `python --version`. Use `python -m venv .venv` if you need a new environment, activate it using the M08 instructions for your operating system, and check `python -m pip --version`. If authorized and the package is available, use the curriculum's teaching pin `python -m pip install mypy==1.15.0` and record `python -m mypy --version`. This is a reproducibility pin, not a claim it is the newest or an appropriate production security baseline. Do not overwrite a shared environment. The main lab runs without any third-party runtime dependency. Use synthetic data exclusively; no real model endpoint, GPU, network calls or service credentials are needed.

### 11.5 Implement the complete guided solution — `batch_validation.py`

Hand-write the helpers first. After each helper, predict its output for normal and boundary values. Then assemble the model and consumer. The implementation checks exact built-in types first for the plain-data contract and uses `isinstance` as explicit narrowing evidence. Checking exact type first also avoids querying custom instance behavior for rejected objects. It constructs typed dictionaries from checked key/value information rather than casting an unknown dictionary to a narrower one.

```python
import json
import re
from dataclasses import dataclass
from typing import Never, TypedDict

MAX_BYTES = 4096
MAX_SAMPLES = 8


class ValidationError(ValueError):
    def __init__(self, path: str, code: str) -> None:
        self.path = path
        self.code = code
        super().__init__(f'{path}: {code}')


@dataclass(frozen=True)
class Sample:
    sample_id: str
    score: int


@dataclass(frozen=True)
class Options:
    threshold: int
    label: str | None


@dataclass(frozen=True)
class EvaluationBatch:
    run_id: str
    samples: tuple[Sample, ...]
    options: Options


class BatchSummary(TypedDict):
    run_id: str
    total: int
    meeting_threshold: int


def checked_object(
    raw: object,
    path: str,
    required: tuple[str, ...],
    optional: tuple[str, ...] = (),
) -> dict[str, object]:
    if type(raw) is not dict or not isinstance(raw, dict):
        raise ValidationError(path, 'shape')
    if len(raw) > len(required) + len(optional):
        raise ValidationError(path, 'extra')
    fields: dict[str, object] = {}
    key: object
    value: object
    for key, value in raw.items():
        if type(key) is not str or not isinstance(key, str):
            raise ValidationError(path, 'key_type')
        fields[key] = value
    for name in required:
        if name not in fields:
            raise ValidationError(f'{path}.{name}', 'missing')
    for name in fields:
        if name not in required and name not in optional:
            raise ValidationError(path, 'extra')
    return fields


def identifier(raw: object, path: str) -> str:
    if type(raw) is not str or not isinstance(raw, str):
        raise ValidationError(path, 'type')
    if not 1 <= len(raw) <= 24 or re.fullmatch(r'[A-Za-z0-9_-]+', raw) is None:
        raise ValidationError(path, 'identifier')
    return raw


def score_value(raw: object, path: str) -> int:
    if type(raw) is not int or not isinstance(raw, int):
        raise ValidationError(path, 'type')
    if not 0 <= raw <= 100:
        raise ValidationError(path, 'range')
    return raw


def label_value(raw: object, path: str) -> str | None:
    if raw is None:
        return None
    if type(raw) is not str or not isinstance(raw, str):
        raise ValidationError(path, 'type')
    if not 1 <= len(raw) <= 40 or not raw.isprintable():
        raise ValidationError(path, 'label')
    return raw


def parse_samples(raw: object) -> tuple[Sample, ...]:
    if type(raw) is not list or not isinstance(raw, list):
        raise ValidationError('$.samples', 'shape')
    if not 1 <= len(raw) <= MAX_SAMPLES:
        raise ValidationError('$.samples', 'count')
    samples: list[Sample] = []
    seen: set[str] = set()
    entry: object
    for index, entry in enumerate(raw):
        path = f'$.samples[{index}]'
        fields = checked_object(entry, path, ('sample_id', 'score'))
        sample_id = identifier(fields['sample_id'], f'{path}.sample_id')
        score = score_value(fields['score'], f'{path}.score')
        if sample_id in seen:
            raise ValidationError(f'{path}.sample_id', 'duplicate_id')
        seen.add(sample_id)
        samples.append(Sample(sample_id, score))
    return tuple(samples)


def parse_payload(raw: object) -> EvaluationBatch:
    fields = checked_object(raw, '$', ('run_id', 'samples', 'options'))
    run_id = identifier(fields['run_id'], '$.run_id')
    samples = parse_samples(fields['samples'])
    options = checked_object(fields['options'], '$.options', ('threshold',), ('label',))
    threshold = score_value(options['threshold'], '$.options.threshold')
    label = label_value(options.get('label'), '$.options.label')
    return EvaluationBatch(run_id, samples, Options(threshold, label))


def unique_pairs(pairs: list[tuple[str, object]]) -> dict[str, object]:
    result: dict[str, object] = {}
    for key, value in pairs:
        if key in result:
            raise ValidationError('$', 'duplicate_key')
        result[key] = value
    return result


def reject_constant(token: str) -> Never:
    # The decoder supplies the token; do not echo it into errors.
    raise ValidationError('$', 'nonfinite_token')


def parse_json(raw: bytes) -> EvaluationBatch:
    if type(raw) is not bytes:
        raise ValidationError('$', 'byte_type')
    if len(raw) > MAX_BYTES:
        raise ValidationError('$', 'byte_limit')
    try:
        text = raw.decode('utf-8')
        payload: object = json.loads(
            text,
            object_pairs_hook=unique_pairs,
            parse_constant=reject_constant,
        )
    except ValidationError:
        raise
    except UnicodeDecodeError:
        raise ValidationError('$', 'encoding') from None
    except (ValueError, RecursionError):
        # JSONDecodeError is a ValueError; conversion limits can also raise it.
        raise ValidationError('$', 'invalid_json') from None
    return parse_payload(payload)


def summarize(batch: EvaluationBatch) -> BatchSummary:
    meeting = sum(sample.score >= batch.options.threshold for sample in batch.samples)
    return {'run_id': batch.run_id, 'total': len(batch.samples), 'meeting_threshold': meeting}


def submit(raw: bytes, queue: list[EvaluationBatch]) -> None:
    batch = parse_json(raw)
    queue.append(batch)


if __name__ == '__main__':
    request = b'{"run_id":"run-1","samples":[{"sample_id":"s1","score":0},{"sample_id":"s2","score":100}],"options":{"threshold":100}}'
    queue: list[EvaluationBatch] = []
    submit(request, queue)
    print(summarize(queue[0]))
    try:
        submit(b'{"run_id":"run-2","samples":[]}', queue)
    except ValidationError as exc:
        print(exc)
    print(len(queue))
```

Run `python batch_validation.py`.

Expected output:

```text
{'run_id': 'run-1', 'total': 2, 'meeting_threshold': 1}
$.options: missing
1
```

The second request has multiple violations, but its top-level required-key check fails before sample validation. It demonstrates the specified error precedence rather than a failure to check empty lists. The queue already contains the first valid batch and remains length one after the failed submission.

### 11.6 Walk through the mechanism line by line

`checked_object` establishes a plain dictionary and a small field-count bound. It copies key/value references into a new `dict[str, object]` only after checking keys; it does not convert keys. Values remain unknown and are not regarded as validated merely because the dictionary's keys are well-typed. This temporary shallow dictionary is safe for the subsequent fixed-path reads under the exclusive-access assumption. It is not the final domain model. Unknown key names never become error paths: only the fixed required-field names and controlled path prefixes do.

`identifier`, `score_value` and `label_value` each have one clear reason to exist: their semantic policy is shared across fields. They check type before invoking operations such as regular-expression matching or ordering. The exact integer policy intentionally excludes bool and subclasses even though the static type system permits some of them where an `int` is expected. The identifier pattern uses explicit ASCII ranges, and the length check runs before the regex. Labels use Unicode printability and a character-count bound (not a UTF-8 byte-count bound); the separate payload byte limit applies to JSON. A printable space-only label is permitted by this specific contract. Do not silently add a whitespace-trimming rule. If the product needs normalization, define it and test collisions separately.

`parse_samples` checks the count before walking the list. It uses an initially empty `list[Sample]` for local accumulation and a `set[str]` for uniqueness. Each record is fully validated before it becomes a `Sample`. If the sample ID repeats, the path contains only the controlled index and field name. The function returns a tuple rather than the raw list or a list of raw dictionaries. The model contains only validated immutable leaves. The intermediate list and set are local work, not shared externally; on failure they are not published.

`parse_payload` orchestrates parsing. It validates samples before options because that is the chosen error order. If options are invalid after samples were successfully parsed, the temporary sample tuple is discarded rather than appended to the queue. The lab uses `options.get('label')` deliberately because omitted label and explicit null have the same documented meaning. Do not generalize that pattern to required fields. Using typed output construction also keeps the checker informed about field types without asserting an entire external shape via a cast.

`parse_json` performs a separate byte/decoding gate. Exact bytes and length are checked first. `decode('utf-8')` uses strict decoding by default. JSON hooks check each object and non-standard constants. `ValidationError` is a subclass of `ValueError`, so the handler must re-raise it before the general expected decoder-error handler; otherwise the more specific safe code would be lost. The decoder may produce a float such as infinity from an overflowing exponent even without a literal non-standard token; the subsequent domain checks reject every float in score fields and reject extras. The implementation does not claim full lexical JSON-policy enforcement beyond the specified hooks and encoding. It does not set a recursion limit globally. It catches decoder `RecursionError` as an invalid document; that is not equivalent to enforcing a predetermined maximum nesting depth before decoding.

`summarize` operates only on the internal contract. The generator expression contributes one boolean per sample; `sum` counts true comparisons as integers. For scores `[0, 100]` with threshold 100, the comparisons are `[False, True]`, so the count is 1. The invariant is `0 <= meeting_threshold <= total`. With a threshold of zero, every validated score meets it. `submit` performs its sole local effect after the parser returns. A real storage adapter needs its own durability, idempotency, permissions, capacity and transaction policy; a list append is just a minimal demonstration.

| Step | State for the valid example |
|---|---|
| Raw bytes | UTF-8 JSON, below 4096-byte limit |
| Decoded object | Plain nested dict and list owned by the decoder call |
| Run ID | `run-1` accepted |
| First sample | `Sample('s1', 0)`, seen contains `s1` |
| Second sample | `Sample('s2', 100)`, seen contains both IDs |
| Options | `Options(100, None)` |
| Output | New `EvaluationBatch` with tuple of two samples |
| Local effect | Queue appended once |
| Summary | Total 2, meeting threshold 1 |

### 11.7 Complexity, memory and practical resource reasoning

Let `B` be the encoded byte length, `n` the number of accepted samples, and `L` the bounded maximum identifier/label length. For the ordinary bounded JSON inputs in this exercise, parsing visits the document and constructs a representation roughly proportional to the input, with decoder stack and allocations affected by nesting and implementation. Do not claim a universal exact linear-time or fixed-memory guarantee for all hostile JSON or integer conversions. `B <= 4096` limits the initial bytes, not an exact memory bound on all decoded objects. The domain shape has fixed key counts, and the sample loop uses a bounded count (`n <= 8`); assuming ordinary hash-table operations and bounded scalar work, validation visits each item once, so its work is O(n) for this fixed schema. If scalar sizes vary, include their validation costs. Average-case set membership is O(1), not a worst-case guarantee. The model and local accumulation use O(n) records plus bounded-size scalar values; the temporary decoded graph can consume more memory than the bytes alone. Summary computation also visits each sample once and needs only a running aggregate beyond its output. The queue itself grows with submitted batches: a real application must cap or drain it. The lab's demonstration and tests submit only finite small cases.

Do not stress-test with multi-gigabyte data, unbounded nesting, live APIs, or adversarial object code. The lab's local data uses no open file handle, network or accelerator. The interpreter reclaims unreachable local objects according to its memory-management behavior, but that is not a deterministic cleanup promise for arbitrary resources. Remove only your disposable local workspace when finished, or retain it as evidence. Do not use broad deletion commands outside it.

## 12. Independent runtime verification of the guided lab

### 12.1 Test design before execution

The expected outcome for a test comes from the contract, not from observing the parser and copying its response. Test the success path, failure path, endpoints, absence versus null, invalid but statically compatible values, nested invalid elements, duplicate identifiers, decoder policy, ownership and effect boundary. Check exception class **and** code/path so an unrelated exception cannot satisfy the test. Use a fresh fixture for each test or subtest; reusing a mutated fixture can make tests depend on execution order. Equality alone can conceal `True` versus `1`; verify exact types where the policy demands them.

Implement `test_batch_validation.py`. Read each test before running it. Predict the exact case that fails when a rule is removed.

```python
import json
import unittest
from dataclasses import FrozenInstanceError

from batch_validation import (
    EvaluationBatch, Options, Sample, ValidationError,
    parse_json, parse_payload, submit, summarize,
)


def sample_payload() -> dict[str, object]:
    return {
        'run_id': 'run-1',
        'samples': [
            {'sample_id': 's1', 'score': 0},
            {'sample_id': 's2', 'score': 100},
        ],
        'options': {'threshold': 100},
    }


def encoded(payload: object) -> bytes:
    return json.dumps(payload).encode('utf-8')


class IntegerSubclass(int):
    pass


class DictSubclass(dict[str, object]):
    pass


class ListSubclass(list[object]):
    pass


class StringSubclass(str):
    pass


class ValidationTests(unittest.TestCase):
    def check_error(self, raw: object, path: str, code: str) -> None:
        with self.assertRaises(ValidationError) as caught:
            parse_payload(raw)
        self.assertEqual((caught.exception.path, caught.exception.code), (path, code))
        self.assertEqual(str(caught.exception), f'{path}: {code}')

    def check_json_error(self, raw: bytes, code: str) -> None:
        with self.assertRaises(ValidationError) as caught:
            parse_json(raw)
        self.assertEqual((caught.exception.path, caught.exception.code), ('$', code))

    def test_valid_model_and_summary(self) -> None:
        raw = sample_payload()
        before = encoded(raw)
        model = parse_payload(raw)
        self.assertEqual(model, EvaluationBatch('run-1', (Sample('s1', 0), Sample('s2', 100)), Options(100, None)))
        self.assertEqual(summarize(model), {'run_id': 'run-1', 'total': 2, 'meeting_threshold': 1})
        self.assertIs(type(model.samples[0].score), int)
        self.assertEqual(encoded(raw), before)

    def test_top_level_shape(self) -> None:
        for raw in [None, [], 1, 'request', DictSubclass(sample_payload())]:
            with self.subTest(raw_type=type(raw).__name__):
                self.check_error(raw, '$', 'shape')

    def test_top_level_keys(self) -> None:
        for field in ('run_id', 'samples', 'options'):
            raw = sample_payload()
            del raw[field]
            self.check_error(raw, f'$.{field}', 'missing')
        raw = sample_payload()
        raw['private-key'] = 'private-value'
        self.check_error(raw, '$', 'extra')
        wrong_keys: dict[object, object] = {1: 'x', 'samples': [], 'options': {}}
        self.check_error(wrong_keys, '$', 'key_type')

    def test_identifier_policy(self) -> None:
        for invalid, code in [(True, 'type'), (None, 'type'), (StringSubclass('x'), 'type'), ('', 'identifier'), ('x' * 25, 'identifier'), (' x', 'identifier'), ('é', 'identifier')]:
            raw = sample_payload()
            raw['run_id'] = invalid
            with self.subTest(code=code, value_type=type(invalid).__name__):
                self.check_error(raw, '$.run_id', code)
        raw = sample_payload()
        raw['run_id'] = 'a' * 24
        self.assertEqual(parse_payload(raw).run_id, 'a' * 24)

    def test_sample_collection(self) -> None:
        for invalid, code in [((), 'shape'), (None, 'shape'), (ListSubclass(), 'shape'), ([], 'count'), ([None] * 9, 'count')]:
            raw = sample_payload()
            raw['samples'] = invalid
            self.check_error(raw, '$.samples', code)
        raw = sample_payload()
        raw['samples'] = [{'sample_id': f's{i}', 'score': i} for i in range(8)]
        self.assertEqual(len(parse_payload(raw).samples), 8)

    def test_nested_shape_and_keys(self) -> None:
        for invalid, path, code in [
            (3, '$.samples[0]', 'shape'),
            ({'sample_id': 's1'}, '$.samples[0].score', 'missing'),
            ({'sample_id': 's1', 'score': 1, 'extra': 'x'}, '$.samples[0]', 'extra'),
            ({'sample_id': '', 'score': 1}, '$.samples[0].sample_id', 'identifier'),
        ]:
            raw = sample_payload()
            raw['samples'] = [invalid]
            self.check_error(raw, path, code)

    def test_exact_integer_scores(self) -> None:
        for invalid in [True, False, IntegerSubclass(3), '3', 3.0, None]:
            raw = sample_payload()
            raw['samples'] = [{'sample_id': 's1', 'score': invalid}]
            self.check_error(raw, '$.samples[0].score', 'type')
        for invalid in [-1, 101]:
            raw = sample_payload()
            raw['samples'] = [{'sample_id': 's1', 'score': invalid}]
            self.check_error(raw, '$.samples[0].score', 'range')

    def test_duplicate_sample_ids(self) -> None:
        raw = sample_payload()
        raw['samples'] = [{'sample_id': 's1', 'score': 0}, {'sample_id': 's1', 'score': 1}]
        self.check_error(raw, '$.samples[1].sample_id', 'duplicate_id')
        raw['samples'] = [{'sample_id': 's1', 'score': 0}, {'sample_id': 'S1', 'score': 0}]
        self.assertEqual(len(parse_payload(raw).samples), 2)

    def test_options_shape_and_threshold(self) -> None:
        for invalid, path, code in [
            ([], '$.options', 'shape'),
            ({}, '$.options.threshold', 'missing'),
            ({'threshold': False}, '$.options.threshold', 'type'),
            ({'threshold': '0'}, '$.options.threshold', 'type'),
            ({'threshold': -1}, '$.options.threshold', 'range'),
            ({'threshold': 101}, '$.options.threshold', 'range'),
            ({'threshold': 1, 'unknown': 2}, '$.options', 'extra'),
        ]:
            raw = sample_payload()
            raw['options'] = invalid
            self.check_error(raw, path, code)
        raw = sample_payload()
        raw['options'] = {'threshold': 0}
        self.assertEqual(summarize(parse_payload(raw))['meeting_threshold'], 2)

    def test_label_presence_and_validation(self) -> None:
        raw = sample_payload()
        self.assertIsNone(parse_payload(raw).options.label)
        raw['options'] = {'threshold': 1, 'label': None}
        self.assertIsNone(parse_payload(raw).options.label)
        for invalid, code in [(False, 'type'), (5, 'type'), ('', 'label'), ('x' * 41, 'label'), ('a\nb', 'label'), ('\ud800', 'label')]:
            raw['options'] = {'threshold': 1, 'label': invalid}
            self.check_error(raw, '$.options.label', code)
        raw['options'] = {'threshold': 1, 'label': 'é' * 40}
        self.assertEqual(parse_payload(raw).options.label, 'é' * 40)

    def test_snapshot_is_independent(self) -> None:
        row = {'sample_id': 's1', 'score': 0}
        rows = [row]
        options = {'threshold': 0}
        raw = {'run_id': 'run-1', 'samples': rows, 'options': options}
        model = parse_payload(raw)
        row['score'] = 99
        rows.clear()
        options['threshold'] = 100
        self.assertEqual(model, EvaluationBatch('run-1', (Sample('s1', 0),), Options(0, None)))
        with self.assertRaises(FrozenInstanceError):
            setattr(model, 'run_id', 'other')

    def test_json_success_and_byte_boundary(self) -> None:
        raw = encoded(sample_payload())
        self.assertEqual(parse_json(raw), parse_payload(sample_payload()))
        padded = raw + b' ' * (4096 - len(raw))
        self.assertEqual(parse_json(padded), parse_json(raw))
        self.check_json_error(padded + b' ', 'byte_limit')

    def test_invalid_json_and_encoding(self) -> None:
        self.check_json_error(b'\xff', 'encoding')
        self.check_json_error(b'{"run_id":', 'invalid_json')
        self.check_json_error(b'', 'invalid_json')
        self.check_json_error(b'null', 'shape')
        self.check_json_error(b'[]', 'shape')
        self.check_json_error(b'42', 'shape')

    def test_duplicate_json_keys(self) -> None:
        self.check_json_error(b'{"run_id":"x","run_id":"y"}', 'duplicate_key')
        self.check_json_error(b'{"run_id":"x","samples":[],"options":{"threshold":0,"threshold":1}}', 'duplicate_key')

    def test_nonstandard_number_tokens(self) -> None:
        for token in (b'NaN', b'Infinity', b'-Infinity'):
            self.check_json_error(b'{"score":' + token + b'}', 'nonfinite_token')
        raw = b'{"run_id":"x","samples":[{"sample_id":"s","score":1e999}],"options":{"threshold":0}}'
        with self.assertRaises(ValidationError) as caught:
            parse_json(raw)
        self.assertEqual((caught.exception.path, caught.exception.code), ('$.samples[0].score', 'type'))

    def test_safe_error_path(self) -> None:
        raw = sample_payload()
        raw['options'] = {'threshold': 0, 'secret-key': 'secret-value'}
        with self.assertRaises(ValidationError) as caught:
            parse_payload(raw)
        self.assertEqual(str(caught.exception), '$.options: extra')
        self.assertNotIn('secret', str(caught.exception))

    def test_submit_before_side_effect(self) -> None:
        queue: list[EvaluationBatch] = []
        submit(encoded(sample_payload()), queue)
        self.assertEqual(len(queue), 1)
        before = list(queue)
        raw = sample_payload()
        raw['options'] = {'threshold': -1}
        with self.assertRaises(ValidationError) as caught:
            submit(encoded(raw), queue)
        self.assertEqual(caught.exception.code, 'range')
        self.assertEqual(queue, before)

    def test_second_sample_failure_no_partial_commit(self) -> None:
        queue: list[EvaluationBatch] = []
        raw = sample_payload()
        raw['samples'] = [{'sample_id': 's1', 'score': 0}, {'sample_id': 's2', 'score': True}]
        with self.assertRaises(ValidationError) as caught:
            submit(encoded(raw), queue)
        self.assertEqual(caught.exception.path, '$.samples[1].score')
        self.assertEqual(queue, [])

    def test_model_construction_is_a_trusted_boundary(self) -> None:
        # This is a deliberate counterexample, not a valid parsed model.
        model = EvaluationBatch('run-1', (Sample('s1', -1),), Options(0, None))
        self.assertEqual(model.samples[0].score, -1)
        raw = sample_payload()
        raw['samples'] = [{'sample_id': 's1', 'score': -1}]
        self.check_error(raw, '$.samples[0].score', 'range')


if __name__ == '__main__':
    unittest.main()
```

From the lab folder run:

```bash
python -m unittest -v test_batch_validation
```

Expected: 19 test methods succeed, ending in `OK`. Elapsed time depends on your environment. Loops exercise additional inputs; do not describe the number of methods as the number of all assertions or all possible inputs. If testing the explicit boundary checks under optimized execution, run `python -O -m unittest -v test_batch_validation` separately. The unit tests do not rely on bare assertions for validation. Record both actual logs if both commands are executed; a successful normal run does not establish optimized-mode results until that second run occurs.

The suite checks the type and value of valid scores, exact error path and code for isolated failures, model independence and local effect invariants. A separate independent probe in the next subsection checks error precedence on conflicting field-count violations. It deliberately tests a constructor bypass to make the trust assumption visible. The fact that the bypass test succeeds is not evidence that the bypass is acceptable for production input. It is evidence that the model constructor is not the validating boundary. If your own requirements demand constructor-level invariants, change the design and its acceptance criteria accordingly; do not simply delete that test because it seems inconvenient.

### 12.2 Extend the suite independently before asking for a review

After the guided tests succeed, add tests for explicit byte-type rejection by supplying a string through a dynamic boundary (keep that intentional misuse out of the passing static fixture). Add an isolated `dict` with a subclassed key, a threshold of 100 with no sample meeting it, and a cycle in the raw `samples` list that violates the expected item shape. Specify expected error codes before executing. The fixed schema should reject the cycle as an invalid shape without recursively walking it. Add a top-level record with too many fields and a missing required field; confirm the documented early `extra` precedence. The independent tasks are not counted in the guided test total.

## 13. Static verification, negative fixtures and controlled defects

### 13.1 Two separate verification targets

Static checking is a central requirement, not a cosmetic step. The runtime suite intentionally exercises arbitrary objects, while a positive checker fixture demonstrates that the parser's interface exposes useful types to callers. Keep negative checker cases out of the normal positive target. A checker exit status other than zero could indicate an import/configuration failure rather than the intended diagnostic. Record the exact version, target files, configuration and full relevant diagnostic log. The commands below are proposed learner commands; verify your actual environment before executing them. Do not claim success based on the expected behavior alone.

Create `checker_positive.py`:

```python
from typing import assert_type
from batch_validation import EvaluationBatch, BatchSummary, parse_payload, parse_json, summarize, submit

raw: object = {
    'run_id': 'x', 'samples': [{'sample_id': 's', 'score': 0}],
    'options': {'threshold': 0},
}
model = parse_payload(raw)
assert_type(model, EvaluationBatch)
assert_type(model.samples[0].score, int)
assert_type(model.options.label, str | None)
report = summarize(model)
assert_type(report, BatchSummary)
assert_type(report['total'], int)
encoded = b'{"run_id":"x","samples":[{"sample_id":"s","score":0}],"options":{"threshold":0}}'
assert_type(parse_json(encoded), EvaluationBatch)
queue: list[EvaluationBatch] = []
submit(encoded, queue)
assert_type(queue[0], EvaluationBatch)
```

`assert_type` communicates an exact-type expectation to the checker. At runtime it returns its argument rather than checking that the inferred type is correct. Execute the positive fixture as an ordinary smoke test if desired, but do not mistake that for a checker run. For the static gate use:

```bash
python -m mypy --version
python -m mypy --strict --python-version 3.13 --show-error-codes batch_validation.py checker_positive.py
```

Expected: no type errors in the selected targets and imported relevant code under the teaching configuration. The check is not limited to compiling Python syntax. `--strict` represents a bundle of checker settings that can differ between versions; it does not disallow every use of `Any`. Read the exact output and review code for loss of type information even if the checker passes. The positive targets do not include the intentionally incompatible demos or negative fixture. If you choose Pyright instead, record its version, configure the Python version and strict checking in the disposable workspace, and select the same targets. Do not assume the diagnostic categories or exact inferred types are identical across checkers. One checker is sufficient for the curriculum unless a separate project explicitly requires both.

### 13.2 Isolated negative cases

Create `checker_negative.py`. Do not import or execute this file as a runtime test. Each N-number marks an intended static mismatch. To isolate one diagnostic, copy only that case and its required setup into a scratch fixture and run the checker separately. The combined fixture is also useful when every diagnostic can be mapped to the intended line.

```python
from batch_validation import BatchSummary, EvaluationBatch, Options, Sample, parse_json, parse_payload, summarize, submit

model = parse_payload({'run_id': 'x', 'samples': [{'sample_id': 's', 'score': 1}], 'options': {'threshold': 0}})

N1: int = model.run_id  # N1: assignment incompatibility
parse_json('not bytes')  # N2: wrong argument type
summarize({'run_id': 'x'})  # N3: wrong model argument
Sample('s', '1')  # N4: wrong constructor field type
Options(0, 1)  # N5: wrong optional field type
N6: BatchSummary = {'run_id': 'x', 'total': 1}  # N6: missing required key
N7: BatchSummary = {'run_id': 'x', 'total': 1, 'meeting_threshold': '1'}  # N7: wrong field type
model.options.label.upper()  # N8: nullable member access
model.samples.append(Sample('s2', 2))  # N9: tuple has no append
bad_queue: list[str] = []
submit(b'{}', bad_queue)  # N10: incompatible mutable list element type
model.run_id = 'changed'  # N11: frozen attribute assignment
N12: EvaluationBatch = {'run_id': 'x'}  # N12: structural dictionary is not a nominal dataclass
```

```bash
python -m mypy --strict --python-version 3.13 --show-error-codes checker_negative.py
```

Expected diagnostics (descriptions, not captured logs): N1 assignment; N2–N5 incompatible arguments; N6 missing `TypedDict` key; N7 wrong `TypedDict` item type; N8 operation on a possibly null value; N9 unknown tuple member; N10 incompatible list contract; N11 read-only/frozen field assignment; N12 assignment incompatibility. Exact wording and codes may vary. The goal is to identify all twelve intended rejection sites, not force the checker to emit exactly twelve diagnostic lines. Resolve unrelated import, tool and configuration errors first. A checker that cannot run or does not analyze a target produces missing evidence, not a passing result.

### D21 — A positive static type may still be invalid

```python
from typing import TypedDict

class SampleInput(TypedDict):
    score: int

record: SampleInput = {'score': True}
print(isinstance(record['score'], int), type(record['score']) is int)  # Expected: True False
```

This is an important counterexample for the checker gate: the type system ordinarily accepts `bool` where `int` is allowed, but the lab's exact-type contract rejects it. Similarly, `Sample('s', -1)` may be statically compatible but is not valid as a parsed domain value. The actual runtime tests must detect the latter cases. Not every intended validation failure should be a negative checker fixture. A passing checker result for this example would not be a checker defect.

### D22 — `reveal_type` is not a range or schema validator

```python
from typing import reveal_type

raw: object = 7
if isinstance(raw, int):
    value = reveal_type(raw)
    print(value)  # Expected stdout: 7; stderr: Runtime type is 'int'
```

When a checker analyzes this program, it can report the inferred type at the `reveal_type` call (normally `int` here, subject to tool behavior). The runtime function prints information about the actual type to stderr and returns the object. Runtime introspection cannot prove what the static tool inferred. The line shows a useful debugging technique, not a replacement for the checker log. Even a precise static integer type says nothing about allowed semantic ranges.

### 13.3 Controlled defects: test the tests, not just the code

In a disposable copy of the lab, introduce each change separately. Predict the exact test that must detect it. Run the unchanged suite, save the failing test output, restore the original implementation, and rerun. Do not keep defective code in the accepted implementation or weaken the tests to manufacture a pass. Use your editor or version control to restore only the changed file.

| Mutation | Introduce in a disposable copy | Test evidence expected |
|---|---|---|
| M1 — Broad numeric acceptance | In `score_value`, remove `type(raw) is not int or`, retaining the `isinstance` check | `test_exact_integer_scores`, threshold check, and second-item effect test catch boolean/subclass acceptance |
| M2 — Missing uniqueness | Remove the `if sample_id in seen` and its exception; leave other checks | `test_duplicate_sample_ids` fails because duplicate IDs pass |
| M3 — Silent decoder overwrite | Remove `object_pairs_hook=unique_pairs` from the JSON call | `test_duplicate_json_keys` fails to observe the expected duplicate-key error |
| M4 — Incorrect threshold comparison | Replace `sample.score >= batch.options.threshold` with `>` | Valid summary and threshold-zero tests detect an off-by-one defect |
| M5 — Unsafe early effect | Insert a temporary sentinel batch append before `batch = parse_json(raw)` in `submit` | Effect tests detect extra append and partial/invalid commit |

For M5 use a harmless synthetic sentinel such as `EvaluationBatch('sentinel', (), Options(0, None))` only in your disposable copy. It is deliberately outside the validated-domain contract. Do not deploy it. Restoring the original code is part of the exercise. The tests should reject incorrect behavior even though all five changes can be syntactically valid and some may also remain statically compatible.

Mutation exercises demonstrate sensitivity to selected faults; they do not establish complete test coverage. Add independent cases with fresh data and do not treat a coverage percentage or a green check as proof of security. A broader project would include integration tests at its true HTTP, file, database or message boundary and resource tests appropriate for that environment.

### 13.4 Systematic debugging workflow

| Symptom | Investigate | Corrective action | Verify |
|---|---|---|---|
| `TypeError` before validation exception | Ordering of type checks and arithmetic/access | Inspect type before comparing or indexing | Invalid types get controlled error |
| Missing key becomes `None` | `.get()` and presence policy | Check required membership explicitly | Distinguish missing, null, zero |
| `True` accepted as score | `isinstance(True, int)` | Apply the declared exact integer rule | Explicit bool/subclass tests |
| Valid JSON rejected | Decoder policy versus domain shape; byte limits | Locate failing layer; change contract only if required | Decode and domain tests separately |
| Invalid item buried in list passes | Outer-only inspection or early return | Validate every item and enforce count | Invalid second/last element cases |
| Duplicate key no longer visible | Decoded dictionary loses duplicate information | Reject while decoding using pairs hook | Top-level and nested duplicate fixtures |
| Model changes after validation | Retained raw mutable references | Construct new immutable member graph | Mutate source after parse and compare |
| Error response contains raw data | Exception detail or attacker-chosen key in path | Stable code and controlled field identifiers | Safe error message test |
| Checker reports `Any` | Uncertain dependency or weak narrowing | Use `object`, precise output construction and correct stubs | Positive checker fixtures; independent runtime evidence |
| All tests pass despite defect | Missing assertions or incorrect oracle | Derive test from contract; use controlled mutation | Restore test sensitivity without deleting requirements |

If a checker cannot resolve `typing` or imported modules, first verify the active interpreter and environment as in M11.08. Never change a return type to `Any` or insert `cast` simply to suppress the symptom. A checker limitation may justify a narrow, documented workaround in another project, but this lab uses ordinary type relations that do not require one. Verify each change by rerunning both passing and negative checker targets and the runtime suite.

## 14. Independent practice and industry application

These exercises deliberately do not provide completed solutions. Use the guided lab as a reference for concepts, not as code to copy. Start by writing the contract, then implement and test from memory. The same requirements for local safety, recorded versions, evidence integrity and no unsupported casts apply to all three exercises. Create separate disposable workspaces so you do not damage the guided lab or change its passing tests.

### I01 — Strict model-parameter parser (foundational/intermediate)

| Exercise property | Requirement |
|---|---|
| Purpose / lesson | M11.09: presence, exact types, ranges, typed output, no implicit conversion |
| Prerequisites / difficulty | M11.05 TypedDict, M11.08 diagnostics, M06 exceptions; foundational/intermediate |
| Problem / functional requirements | Parse one synthetic model configuration object. Required keys `max_tokens` and `stream`; optional `model_label` |
| Input / output | `parse_config(raw: object) -> Config`, with `Config` a `TypedDict` containing all three keys after parsing |
| Type and semantic contract | `max_tokens` exact `int` in 1..2048; `stream` exact `bool`; `model_label` missing or None or 1..20 printable characters; missing label becomes None; reject extras and non-string keys |
| Class and state requirements | No class hierarchy; a fresh dictionary with scalar leaves; never mutate source |
| Tools / environment | Python 3.13, standard library, unittest and one checker; synthetic inputs only |
| Examples | `{'max_tokens': 1, 'stream': False}` produces `{'max_tokens': 1, 'stream': False, 'model_label': None}`; `max_tokens=True` rejected; `'false'` rejected for `stream` |
| Decomposition / guided activity | Write the field and error contract, implement outer shape inspection, validate fields separately, return a new typed dictionary; trace one success by hand |
| Independent task / hints | Implement without AI. Hint 1: presence differs from truthiness. Hint 2: use `type(value) is bool` or an equivalent exact policy. Hint 3: assign uncertain field to `object` before narrowing |
| Failure scenarios | Wrong outer type, missing each required field, unknown key, non-string key, 0, 2049, bool as integer, invalid label, explicit null on required field |
| Static requirements | Positive returned shape; isolated invalid calls to a consumer expecting `Config`; no unchecked casts or broad ignores |
| Runtime requirements | Exact field types and ranges; independent tests for normal/boundary/invalid data, no mutation and error codes |
| Debugging / complexity | Inspect order of checks, distinguish false from missing; bounded fixed-shape work assuming small scalar values, length checks before costly operations |
| Security / cleanup | No real model calls or secret keys; fixed safe error paths; remove only disposable workspace when appropriate |
| Deliverables / acceptance | Contract, implementation, expected-output table, runtime tests, checker positive/negative logs, one caught defect and restored run |
| Mastery | Explain why `Config` cannot reject raw invalid values itself and defend the omission/null policy independently |

### I02 — Deliberately coercive ETL row parser (intermediate)

| Exercise property | Requirement |
|---|---|
| Purpose / lesson | M11.09: explicit conversion grammar, semantic ranges, stable representation and model construction |
| Prerequisites / difficulty | I01, M10 dataclasses, basic regex awareness; intermediate |
| Problem / functional requirements | Parse a synthetic ETL row with `record_id` and `count`, accepting two documented representations of count |
| Input / output | `parse_row(raw: object) -> Record`, frozen dataclass with `record_id: str` and `count: int` |
| Contract | Exact dict, exactly two plain string keys; record ID 1..16 ASCII letters/digits/underscore; count exact int 0..9999 or canonical ASCII decimal text (no leading zero except `'0'`, at most 4 characters); reject bool, float, signed text, whitespace, other digits and extras |
| Class / object relationships | New frozen model; constructor must enforce its canonical field invariants even for normal direct construction; separate raw conversion from model invariants |
| Tools / environment | Python 3.13, `re`, `dataclasses`, unittest, one checker; no data files required |
| Examples | `{'record_id':'A_1','count':'12'}` → canonical count 12; integer 12 produces equivalent value; `'0012'` and `12.0` rejected; direct constructor with count -1 rejected |
| Decomposition / guided activity | Write the accepted grammar, decide error classes/codes, implement conversion then construct model, trace a text input and a numeric input |
| Independent task / hints | Avoid blanket `int(raw)`. Hint 1: inspect exact types. Hint 2: length before conversion. Hint 3: factor a shared canonical invariant check for constructor and parser where appropriate |
| Failure scenarios | Missing/wrong key, invalid ID, empty text, non-ASCII decimal, negative number, >9999, Boolean subclass relationship, direct invalid constructor, normalization ambiguity |
| Static requirements | Typed return and consumer, checker rejects incompatible constructor arguments, note that negative integer is statically compatible |
| Runtime requirements | Test equivalence of two accepted forms, every prohibited representation, both bounds, direct constructor invariants, unchanged input |
| Debugging / resource considerations | Check conversion happens only after representation validation; bounded text prevents uncontrolled conversion work; no mutation or retained mutable graph |
| Security / cleanup | Synthetic data only; no external schemas or untrusted code; use safe errors, retain only intended local evidence |
| Deliverables / acceptance | Runnable code, tests, trace, checker results, mutation that permits leading zeros or bool detected; restore and rerun |
| Mastery | Explain which information is lost during coercion and why this contract is different from the strict G01 score policy |

### I03 — Nested evaluation-plan parser and side-effect contract (advanced within lesson scope)

| Exercise property | Requirement |
|---|---|
| Purpose / lesson | M11.09 integration: nested structures, cross-field validity, trusted model output and all-or-nothing local admission |
| Prerequisites / difficulty | I01–I02, M11.06–07 contracts, dataclass ownership, JSON and unittest; advanced for this lesson |
| Problem / functional requirements | Build a parser for a synthetic evaluation plan, with nested jobs and dependency-free configuration. Add a typed consumer that admits a plan only after complete validation |
| Input / output | Exact bytes UTF-8 JSON up to 2048 bytes; `parse_plan(raw: bytes) -> Plan`; `admit(raw: bytes, plans: list[Plan]) -> None` |
| Schema | Top object exactly `plan_id`, `jobs`; IDs plain ASCII `[A-Za-z0-9_-]` length 1..16; jobs exact list of 1..5 records with exactly `job_id`, `weight`, `enabled`; weights exact int 0..100; enabled exact bool |
| Semantic contract | Unique job IDs; at least one enabled job; sum of enabled weights exactly 100; disabled jobs must have weight zero; duplicate JSON names and non-standard constants rejected; no coercion |
| Model / relationships | Frozen `Job`, frozen `Plan` holding `tuple[Job, ...]`; document whether parser or constructor establishes invariants; never expose partial model |
| Tools / environment | Python 3.13, stdlib JSON hooks, dataclasses, unittest, one checker; local synthetic fixtures only |
| Examples | Plan `p1` jobs `j1` enabled weight 60, `j2` enabled weight 40, `j3` disabled weight 0 succeeds; enabled weights 60+39 fail; `enabled=1` fails; invalid final job must not append |
| Decomposition / guided activity | Separate decoder, item parser, cross-item rules and effect; trace one valid and one invalid plan from bytes to result; specify deterministic first-error order |
| Independent task / hints | Design the solution from the written contract; hint 1: cross-item sum and uniqueness require inspecting the collection; hint 2: local list/set accumulation before publish; hint 3: error paths use fixed field names and controlled indexes |
| Failure scenarios | Invalid encoding/JSON, duplicate name, excessive bytes/count, duplicate IDs, wrong type, missing/extra key, disabled nonzero weight, all disabled, wrong sum, invalid last job |
| Static requirements | Passing typed consumer and parser, isolated negative argument/field cases; checker cannot enforce weight sum |
| Runtime requirements | Verify exact shape/types, ranges, cross-field rules, resource boundaries, safe error paths, raw independence where applicable, queue unchanged on failure |
| Debugging / complexity | Trace failing layer, compare expected sum and actual intermediate values, bound work before traversing; expected O(n) domain traversal for bounded records, no exact decoder resource guarantee |
| Security / cleanup | No actual agent execution, job scheduling, network or GPU; no unbounded input; remove disposable local data only |
| Deliverables / acceptance | Contract and architecture diagram, source, independent tests with expected cases, checker logs, two detected controlled defects, restored run and explanation |
| Mastery | Explain why a structurally correct model can still violate cross-field invariants; justify your constructor and admission policies without AI |

### 14.1 Real-world engineering transfer

| Domain | Where validation belongs | Example of static/runtime division |
|---|---|---|
| Backend software | API input DTO → validated domain object | Route parameter type annotation does not independently establish user permission or numeric range |
| Data engineering | Ingestion schema and per-row rules | A `TypedDict` row guides internal processing, while ingestion rejects malformed fields, inconsistent units and unknown schema versions |
| ML engineering | Dataset features and model inference request | Vector types and interface signatures guide development; runtime checks enforce feature dimension, finite values and missing-value policy |
| MLOps | Model configuration and deployment metadata | Typed configuration consumers require validated hardware/batch limits; rollout safety and observability are additional gates |
| Generative AI | Model-generated structured outputs | Expected schema may describe tool arguments, but parser must examine actual values and reject unknown or malformed fields |
| Agent engineering | Tool-call boundary and state transitions | Type-compatible tool payload is not proof of tool authorization or safe effects; validate arguments, then authorize and apply effect policy |
| AI infrastructure | Job quotas and resource controls | Integer annotations cannot enforce valid GPU/CPU limits, token budgets or tenant quotas; runtime enforcement and monitoring are required |

The reusable pattern is `uncertain input → boundary checks → validated type → behavior`. It helps separate responsibilities and concentrate data checks near their true trust transitions. In a production architecture, do not assume one validation event proves validity forever: a new version, transformed output, mutable object, stale model or changed external permission may create a new boundary. Use the simplest contract that provides the required guarantees, make failures observable without exposing sensitive data, and review resource limits separately from field validation.

## 15. Knowledge assessment — answer independently

Answer these without AI assistance first. Then write minimal counterexamples or run isolated checks. The expected outputs of the guided examples are not an answer key for these questions; explain each answer in your own words. Record any uncertainty and revisit the relevant section before attempting the module project.

1. Define static checking, runtime inspection, runtime validation and behavioral verification. What evidence distinguishes them?
2. Why does a valid annotation not make an untrusted value conform to it?
3. Draw the boundary between a JSON byte stream and a validated internal object.
4. Why is `object` preferable to `Any` for uncertain input? Does it enforce anything at runtime?
5. Explain what `cast(int, '3')` does and how it differs from `int('3')`.
6. Explain why a nonnegative `int` policy cannot be expressed by the ordinary `int` annotation alone.
7. Under what policy would `isinstance(True, int)` be a problem? When might accepting a subtype be legitimate?
8. Why is `isinstance(values, list)` insufficient for a list of records? Why is `isinstance(values, list[int])` unsuitable?
9. Compare absent keys, explicit `None`, `False` and zero. Give a bug caused by truthiness checking.
10. Explain why a `TypedDict` constructor does not perform schema validation.
11. Design a strict unknown-key policy and a contrasting forward-compatible one. What tests distinguish them?
12. Give an example where a valid JSON document is invalid domain data.
13. At what stage must duplicate JSON keys be detected and why?
14. Explain the difference between `int` conversion and a bounded canonical decimal grammar.
15. What should a probability validator check beyond the `float` type? Is every finite float a probability?
16. Explain why `all(predicate for x in [])` is insufficient for a nonempty collection contract.
17. How can alias mutation invalidate a successful narrowing result? What is a safe snapshot policy?
18. Compare a `TypedDict` result, a frozen dataclass with parser-only validation and a constructor that validates invariants.
19. What does a frozen dataclass with a list field fail to guarantee?
20. Why does the guided lab not claim direct construction of `EvaluationBatch` is always valid?
21. What are the failure order and partial-effect policy for a batch with two good items and a bad options object?
22. Why is a fixed byte bound not an exact memory or CPU bound on decoding?
23. Explain why error paths should avoid arbitrary unknown key names and raw values.
24. What is a useful distinction between Pydantic strict mode and the lab's exact-type policy? What evidence would you need for a migration?
25. Explain why a successful runtime smoke test of `assert_type` is not static-checker evidence.
26. Construct a statically compatible but invalid input, and an intended checker-negative fixture. Which gates should detect each?
27. Why is merely observing a nonzero checker exit status insufficient for a negative fixture?
28. Design a test that distinguishes inclusive and exclusive threshold comparison, and a test that proves no partial commit.
29. If an AI-generated patch makes the checker pass by changing types to `Any`, what review steps would you take?
30. Which additional protections are required before applying a typed model-generated tool request to a real system?

## 16. Version compatibility, mastery verification and downstream dependencies

### 16.1 Environment and compatibility

| Feature | Minimum standard-library version or condition | Implication |
|---|---|---|
| `json.loads`, `object_pairs_hook`, `parse_constant` | `object_pairs_hook` available since Python 3.1; bytes accepted by `loads` since 3.6 | Lab explicitly decodes UTF-8 before calling `loads`; hooks are not schema validation |
| `dataclass` / `frozen=True` | Python 3.7+ | Frozen field rebinding restrictions are not deep validation |
| `TypedDict`, `Protocol`, `runtime_checkable` | Python 3.8+ in `typing` | No automatic TypedDict instance checks; runtime protocol behavior is version-sensitive |
| Built-in generic syntax `list[T]`, `dict[K,V]` | Python 3.9+ for ordinary runtime use | Older baselines may require legacy `typing.List`/`Dict` annotations |
| Union syntax `T \| None`, `TypeGuard` | Python 3.10+ for ordinary runtime use | Older versions may need `Optional[T]` and a compatible backport |
| `Never`, `assert_type`, `reveal_type` | Python 3.11+ in `typing` | Main code uses `Never`; positive fixture uses `assert_type`; D22 uses `reveal_type` |
| Decoder integer conversion length limit | Python 3.11+ default `parse_int` benefits from interpreter's integer-string limit | Configuration/version matters; lab keeps a separate byte limit |
| `typing_extensions` | Compatible third-party releases provide selected typing backports | Verify exact feature and installed version; not a parser-syntax backport |
| Pydantic v2 | Third-party, optional, installed compatible version only | Test version-specific strict/coercive behavior and error policies; do not require it for main lab |
| Mypy / Pyright | Third-party tools, compatible with chosen interpreter and target | Record actual tool, version, config, target Python version and analyzed paths |

Python 3.13 is the curriculum baseline, not a declaration that earlier interpreters have been tested. The main lab uses standard-library features available by Python 3.11, but older environments need separate verification (including version-specific JSON and runtime protocol behavior in demonstrations). The minimum feature version is not identical to a supported deployment version. Use a supported patch version appropriate to your environment. Modern generic syntax and `TypeIs` belong to the preceding lessons; this lab does not require them. Do not claim that one checker, one interpreter, or one optional library version proves compatibility across releases and implementations.

### 16.2 Independent engineering and AI-assisted coding review

Complete I01 manually before using AI for review. If an AI assistant proposes a validator or tests, treat them as unverified implementation changes. Read the diff yourself, compare each condition to the data contract, check that shape and type checks run before access and comparison, and review what actually happens for invalid nested fields. Verify that a library configuration truly rejects extra fields and unwanted coercion. Never accept a claim that a checker ran without its actual tool/version/command/output evidence. Never substitute deleted tests, broad ignores, excessive mocking or an AI-provided assertion of correctness for independent evidence.

Run your own held-out test with an invalid late element, a statically compatible semantic failure and a boundary case not given to the coding assistant. Verify exact errors, absence of side effects and no leakage of synthetic sentinel values. Ask the assistant for a critique only after your own explanation. Then independently modify one rule, update the contract first, write a test from that requirement, implement the change and rerun all affected checks. If you cannot explain the change without assistance, revisit the relevant theory rather than adding more generated code.

### 16.3 Evidence record

Maintain an evidence note in the lab folder. Use this format as a working record, not as a prefilled claim of passing results.

| Evidence field | Record your actual result |
|---|---|
| Interpreter, platform, date | Python version, environment and OS |
| Dependencies | Checker exact version; optional library exact version if used |
| Source identity | File names, revision or checksum if available |
| Contract version and assumptions | Strict/coercive policy, field constraints, ownership, effect policy |
| Positive static gate | Actual command, target files, exit code and output |
| Negative static gate | Each intended site, actual diagnostic and any unrelated findings |
| Runtime gate | Actual command, test count, exit code and output |
| Controlled defects | Mutation, predicted failure, actual failure, restored run |
| Optional library comparison | Configuration, exact version, observed inputs/outputs |
| Independent exercise and held-out tests | Source, independent oracle, evidence, explanation |
| Outstanding limitation | Missing tools, unsupported environments, failed checks, unresolved contract question |

Keep expected, observed and inferred results distinct. Do not share raw confidential data, environment credentials, API tokens or stack traces containing such values. The guided lab uses only synthetic data; actual system use requires its own data handling and security assessment.

### 16.4 Lesson mastery gate

| Criterion | Required demonstration | Blocking condition |
|---|---|---|
| MG01 — Concept distinction | Explain the four questions of section 2 without notes | Equates static typing with runtime enforcement |
| MG02 — Data contract | State all field, missing/null, exact-type, unknown-key and error policies | Undefined or contradictory contract |
| MG03 — Explicit parser | Implement a parser using `object`, narrowing and fresh output | Unsupported cast, broad `Any` or assert replaces validation |
| MG04 — Nested validation | Detect invalid late item and uniqueness/range failure | Only validates top-level shape |
| MG05 — Conversion | Explain and test strict and coercive policies | Accidental broad coercion |
| MG06 — Model invariant and ownership | Demonstrate stable output and explain trusted construction limitation | Claims frozen/typed objects automatically valid |
| MG07 — Safe boundary | Show size-before-decode, safe errors and no effect on invalid input | Uncontrolled effect or sensitive data disclosure |
| MG08 — Static evidence | Execute positive and all intended negative checker cases with recorded tool/configuration | Missing checker evidence, unrelated failure or hidden diagnostics |
| MG09 — Runtime evidence | Pass guided suite; write and pass independent test scenarios | Critical test fails or is weakened |
| MG10 — Defect sensitivity | Detect at least two guided mutations, restore original and rerun | Mutations not detected or untested restoration |
| MG11 — Independent competence | Complete I01 and one of I02/I03; explain changes without AI | Cannot justify implementation or reproduce behavior |

All relevant critical criteria must pass; missing evidence is unresolved rather than a pass. If a checker is not available, complete the runtime and conceptual work, record MG08 as blocked and rerun that gate in an authorized compatible environment when available. Do not claim module completion from authorship of files, a green runtime suite or a self-reported percentage. These lesson criteria supplement, not replace, the module's project and completion gate. Review and remediate the smallest failed concept, then rerun the complete affected verification set.

### 16.5 Next learning activity

The next scheduled curriculum file is [Typed Validation Contracts — module project](../Projects/01-typed-validation-contracts.md). Its original path is `11-Python-Typing-and-Interface-Contracts/Projects/01-typed-validation-contracts.md`. The project integrates the module's type annotations, generics, interface protocols, diagnostics and runtime validation into a separate inventory-record validator specification. Do not confuse the evaluation-batch exercise in this lesson with that project or claim that the project is completed. Its document and associated acceptance criteria will be maintained separately. Complete the required prerequisite diagnostics and gather your own evidence before starting the project. The rest of Module 11 includes its project README, module README, completion gate, practice questions and roadmap.

This lesson establishes the practical distinction between typed program structure and validated actual data. In later modules, carry the same distinction into typed decorators, reusable resource-management abstractions, data processing and production AI system boundaries.
