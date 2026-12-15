# 10 — Designing Declarative APIs and Mini-DSLs

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C07-Advanced Python Language and Runtime Engineering/`  
**Module:** `26-Metaprogramming-and-Dynamic-Python/`  
**Subcategory:** `SC04-AST-Code-Generation-and-Safe-Declarative-Design/`  
**Lesson:** 26.10 — Core; DSL design extension  
**Schedule:** Category 21/44; module 10/16  
**Teaching runtime:** CPython 3.13; standard library only  
**Suggested study time:** 4–6 hours, plus independent practice and remediation.

## 1. Purpose and learning outcomes

Suppose a feature-processing service must support several approved numeric transformations. Today a team asks for `double`; tomorrow another team wants to square a value and then double it. The service should allow operators to select and compose supported transformations without editing the application or deploying arbitrary Python programs. The problem is not how to make Python execute arbitrary text. It is how to design a small, stable language for expressing the permitted work.

A **declarative API** lets a consumer describe a desired operation or result through an agreed interface, leaving implementation details to the service. A **domain-specific language (DSL)** is a vocabulary and set of rules designed for a particular problem domain. A mini-DSL has a deliberately small expressiveness budget. It can be represented as JSON, a typed Python object, or even a few function calls. It does not need a custom parser, arbitrary expressions, a compiler or a metaclass.

After this lesson, you should be able to:

- Distinguish imperative and declarative approaches, and identify the abstraction boundary rather than classifying every program as exclusively one or the other.
- Specify an internal or external DSL's vocabulary, grammar, schema, semantics, version and limits before writing its executor.
- Separate transport decoding, parsing, structural validation, semantic validation, authorization, execution planning and execution.
- Normalize external input into typed records and select trusted code through explicit registration rather than user-controlled code, imports or attributes.
- Validate an entire ordered sequence before executing its first step; distinguish static validation from checks that require runtime results.
- Design predictable error contracts, resource budgets, compatibility policies and safe extension mechanisms.
- Test normal, boundary, malformed, unauthorized, partial-failure and handler-contract scenarios; defend the architecture independently.
- Decide whether a direct function, configuration object, explicit command API or small DSL is appropriate for a concrete requirement.

**Scope boundary:** 26.09 owns dynamic execution and its risks; 26.08 owns AST manipulation. This lesson uses structured data and trusted callables rather than either mechanism. 26.11 owns comparative registry architecture and the module project applies the entire module. The project roadmap's proposed single-job contract (`op`, `value`, `double`, `square`, input [-100,100], 256 bytes) remains unchanged. This lesson introduces a separate, versioned sequence contract to teach planning and failure semantics; it is not a modification of the project's specification. Full parser/compiler engineering, distributed workflow execution, authorization infrastructure, transactional storage and agent orchestration belong to later work.

## 2. Prerequisites and entry diagnostic

Complete the following without AI. Use the indicated earlier lesson or module for remediation; do not advance merely because you recognize the terminology.

| Owner | Entry diagnostic | Readiness evidence |
|---|---|---|
| 02–05 | Explain dictionaries, tuples, loops, exact integer types and pure functions. | Predict `type(True) is int` and explain why a list preserves step order. |
| 06, 07, 15 | Decode UTF-8 bytes, parse JSON, distinguish syntax errors from invalid values. | Reject invalid encoding without running business logic. |
| 09, 20 | Write negative tests and use a spy callable. | Prove rejected input causes zero handler invocations. |
| 10, 11 | Explain dataclasses, `Callable` and runtime validation. | Demonstrate a type hint is not a runtime constraint. |
| 16 | Design public contracts, strategy selection and explicit registries. | Draw a composition root and explain duplicate handling. |
| 17, 18 | Identify trust boundaries, resource limits and side effects. | Explain why authorization differs from a valid input shape. |
| 24 | Distinguish tested from documented compatibility. | Record actual interpreter and platform. |
| 26.01, 26.05 | Inspect a callable and explain registration lifecycle. | Use signature binding; explain its limits. |
| 26.08–09 | Explain parse, compile and execution separately. | Explain why an AST filter or restricted namespace is not a secure sandbox. |

If you struggle with the last item, return to 26.09 before building this lesson's executor. For a small diagnostic, implement a pure function accepting only an exact integer from -100 through 100. Show successful boundary values, rejected `True`, and one test in which an invalid value never reaches the function. The function's contract is the basis of a safe external interface, not a substitute for the interface's validation.

## 3. Environment and learning method

Use a fresh local practice directory, a maintained CPython 3.13 installation and UTF-8 files. The standard library is sufficient. No credentials, paid services, network requests, production input, privileged access or external packages are needed. Examples use only synthetic data and fixed developer-authored functions. Use a normal interpreter (not `-O`) because some small demonstrations use assertions as learning checks. The lab uses explicit validation and `unittest` instead of assertions to enforce contracts.

```bash
python --version
python -c "import platform,sys; print(sys.implementation.name, platform.python_version(), platform.system(), platform.machine())"
```

Choose the correct interpreter consistently (`python3` or `py -3.13` may be appropriate on your machine). Save each demonstration in a separate file and run `python -W error demo.py`. The lab uses two separate files, indicated below. Suggested sequence: read, predict, type, execute, trace, alter one assumption, add a negative test, then solve the independent exercises. Capture actual command output rather than copying the expected results. Stop a program if it behaves unexpectedly; use only small bounded workloads. Delete the disposable workspace when finished or retain only synthetic evidence.

Useful operational references: [Python 3.13 JSON](https://docs.python.org/3.13/library/json.html), [dataclasses](https://docs.python.org/3.13/library/dataclasses.html), [inspect](https://docs.python.org/3.13/library/inspect.html), [unittest](https://docs.python.org/3.13/library/unittest.html), [RFC 8259](https://www.rfc-editor.org/rfc/rfc8259). Read the relevant API sections as needed. The feature-transform rules in this lesson are application-specific teaching decisions, not Python or JSON standards.

## 4. Imperative and declarative programming

### 4.1 The difference is the contract, not the punctuation

Imperative code specifies the actions used to accomplish work: assign a value, call a function, update a variable, repeat a loop. Declarative code describes the work in terms of an abstraction, such as a set of constraints or a specification. The executor supplies the operational details. SQL queries, build configurations and validation schemas often expose declarative interfaces, while their implementations contain imperative code.

```python
# D01 — the same work expressed in two ways

def double(x):
    return x * 2


def square(x):
    return x * x

# Imperative caller: directly specifies function calls.
value = 3
value = double(value)
value = square(value)
assert value == 36

# Declarative caller: specifies an ordered transformation recipe.
recipe = ("double", "square")
handlers = {"double": double, "square": square}
value = 3
for operation in recipe:
    value = handlers[operation](value)
assert value == 36
print(value)
```

Expected result: `36`. The second approach is declarative **at the consumer boundary** because the caller chooses names, not function bodies. The loop is still imperative. The recipe is ordered, so it describes a sequence rather than an unordered desired state. Calling something declarative does not guarantee that it is order-independent, idempotent, reversible, optimized or side-effect free. Those are separate semantic properties.

Trace the second version: Python creates two function objects, binds their names, creates a dictionary holding references to them, then iterates over two strings. The dictionary lookup selects an existing callable; no new Python program is constructed. The arithmetic happens only when the executor calls the callable. This first demonstration assumes trusted fixed input and lacks production validation; do not expose it directly to a request.

### 4.2 When the direct version wins

If all consumers always double and then square, a function `square(double(x))` is the most direct design. It gives static tools a visible call graph, keeps configuration errors out of the system, and is easy to debug. If many approved pipelines must be chosen at runtime, a declaration can remove repeated control-flow code. The price is a new interface to version, validate, test, document, and operate.

| Requirement | Smallest reasonable mechanism |
|---|---|
| One fixed action | Function call |
| Same behavior with a few settings | Configuration record passed to a function |
| One of several approved actions | Command API with explicit dispatch |
| A bounded ordered combination of approved actions | Structured mini-DSL and planner |
| Arbitrary programs, branches or loops | A separate language/runtime design problem; not a lesson requirement |

A feature request for a new operation is not automatically a request for a new language. Start from the first row and move down only when the requirement cannot be expressed simply.

## 5. DSL terminology and interface design

A **domain** is the problem space, here bounded integer feature transformations. A **vocabulary** lists the meaningful symbols (`double`, `square`). **Syntax** describes the permitted structure of a declaration. **Semantics** defines what a well-formed declaration means. A **schema** defines shapes and field constraints. An **executor** carries out approved operations. An **execution plan** is a normalized, validated description ready for a particular executor, not a Python code object. A **registry** maps approved symbolic identifiers to trusted implementations. An **operation contract** defines input, output, behavior, failure and resource expectations.

An **internal DSL** borrows the host language's syntax. For example, Python functions might construct records rather than execute operations immediately. This is appropriate for developers already trusted to write Python; Python source itself is not a safe external input format. An **external DSL** is a separate representation consumed by an interpreter or translator. Our external DSL uses JSON grammar with application-specific structure and semantics, so it does not require a new lexer or parser.

```python
# D02 — internal DSL as ordinary data constructors
from dataclasses import dataclass


@dataclass(frozen=True)
class Recipe:
    value: int
    steps: tuple[str, ...]


def recipe(value: int, *steps: str) -> Recipe:
    return Recipe(value, steps)


job = recipe(3, "double", "square")
assert job.steps == ("double", "square")
assert job.value == 3
# Constructors do not enforce annotations or business rules automatically.
assert recipe(True, "unknown").value is True
print(job)
```

The object represents an intention; creating it has not executed a transformation. The frozen dataclass is useful to reduce accidental changes but is not an authorization mechanism, deep freeze or runtime type validator. Even in a typed application, check values received across a trust boundary. Do not execute an externally provided Python file just because it is called an internal DSL.

### External representation and vocabulary

```json
{"version": 1, "value": 3, "steps": [{"op": "double"}, {"op": "square"}]}
```

A JSON object describes the initial value and an array of steps. Object field order is not semantically meaningful; array order is. `op` names are data, not executable expressions or import paths. A small grammar is easier to document and test than arbitrary Python syntax. JSON itself is only the serialization format; the application-level vocabulary, constraints and meaning make this a feature-transform DSL.

Do not introduce string interpolation, arbitrary attribute paths, conditions, loops, user-defined functions, expressions, plugin import paths or recursive pipelines in this first version. Each would substantially enlarge the language's semantics and review burden. If a later requirement truly calls for one, write a new specification and threat model before implementation.

## 6. Write the schema and semantics before the executor

### 6.1 Version 1 protocol

The following table is the lesson's complete input contract. It is an intentionally narrow subset of general JSON.

| Location | Allowed | Rejected examples |
|---|---|---|
| Transport | Exact `bytes`, 1–256 bytes, strict UTF-8, no BOM | `str`, empty bytes, oversized or invalid UTF-8 |
| Document | One JSON object with exactly `version`, `value`, `steps` | Array, extra key, trailing document |
| `version` | Exact integer 1 | `True`, 1.0, 2, missing |
| `value` | Exact integer in [-100,100] | `True`, `"3"`, 101 |
| `steps` | Array of 1–4 objects in intended order | Empty, five entries, object instead of array |
| `steps[i]` | Exactly one field `op` | Missing `op`, arbitrary parameters |
| `op` | ASCII lowercase identifier `[a-z][a-z0-9_]{0,31}` and registered operation | Dotted paths, blank, unregistered name |
| JSON numbers | Integer tokens with at most six digits excluding sign; no float or nonfinite tokens | `1e0`, `3.0`, `NaN`, `Infinity` |
| JSON members | Unique decoded key names at every object level | Repeated or escape-equivalent names |

Built-in production-like example handlers are `double` and `square`. Other trusted handlers can be registered at startup only; doing so changes the vocabulary available in that deployment and requires documentation and authorization. No caller can submit a handler, class or registration instruction. The registry has capacity 8. The version field denotes the application contract, not the Python release or build number.

A compact notation for the structural grammar (not a runnable parser) is:

```text
Document ::= Object(version: 1, value: Integer, steps: Sequence(Step))
Step     ::= Object(op: Identifier)
Sequence ::= [Step, ...] with 1 <= length <= 4
Identifier ::= lowercase_ascii_letter followed by 0..31 lowercase_ascii_letters/digits/underscores
```

Objects require exactly the fields shown in any order. This notation leaves JSON escaping and lexical validity to the JSON decoder. It cannot express every runtime rule: whether `op` exists in the deployment registry and whether the caller is authorized are semantic checks.

### 6.2 Operational semantics and invariants

Let the initial integer be v0. For an ordered sequence of n operations, compute vi = handler_i(v_(i-1)) for i from 1 through n. Every intermediate and final result must be an exact integer in [-10000,10000]. The declared initial value is restricted further to [-100,100]. Built-in handlers accept any integer within the intermediate range, but some inputs produce an out-of-range output and must fail the step. A step never starts with an unchecked intermediate value. A permitted operation name does not mean every possible arithmetic result is permitted.

| Initial | Ordered operations | Intermediate results | Outcome |
|---:|---|---|---|
| 3 | double, square | 6, 36 | 36 |
| 3 | square, double | 9, 18 | 18 |
| -3 | square | 9 | 9 |
| -100 | square | 10000 | 10000 |
| 100 | square, double | 10000, 20000 (rejected) | `result` at `steps[1]` |
| 3 | double, unknown | None | planning fails before execution |

The order matters: `(2*3)^2 = 36`, while `2*(3^2) = 18`. The first failure example is syntactically valid, semantically valid at planning time, and invalid at execution time. The last one is invalid at planning time, even though its first step would be executable. This distinction is central to avoiding partial execution due to malformed later steps.

### 6.3 Separate schemas from permission

A valid operation is not necessarily an authorized operation. A caller may be allowed to double but not square. The authorization set is supplied by trusted application policy, not by JSON. A role named in an untrusted request is a claim, not a trusted permission. Validate every requested operation against that policy before starting execution and recheck policy at the execution boundary. Real services obtain policy from authenticated identity and a maintained authorization system; this lesson models the resulting permission set, not authentication itself.

```python
# D03 — retain an exact runtime type policy

def valid_initial(value):
    return type(value) is int and -100 <= value <= 100

assert valid_initial(-100) and valid_initial(100)
assert not valid_initial(True)
assert not valid_initial(100.0)
assert not valid_initial(101)
print("boundary checks passed")
```

An `isinstance(value, int)` check alone would allow booleans. Using `int(value)` as validation would silently coerce values and change the protocol. Choose coercion only when deliberately specified and tested, not to make inconvenient inputs pass.

## 7. Parsing and validation pipeline

Parsing recognizes a representation. Structural validation checks the data's shape, types and declared limits. Semantic validation checks meaning and constraints, including registry membership. Authorization answers who may perform the operation. Planning produces an ordered representation of the intended work. Execution performs the work. Result validation checks what happened. These phases can be combined physically in a small function, but the responsibilities should remain conceptually separate.

```text
UNTRUSTED DATA                          TRUSTED APPLICATION CONFIGURATION
    bytes                                             startup wiring
      |                                                     |
  size / UTF-8                                  register vetted handlers
      |                                                     |
  JSON decoding                                  independent snapshot
      |                                                     |
  shape + values -> normalized Plan <--- known names + authorization policy
                                  |
                     revalidate all steps at execution boundary
                                  |
                       trusted function calls in order
                                  |
                      validate each returned value
                                  |
                     final integer OR stable error
```

### 7.1 Decoder behavior and explicit policies

Python's JSON parser by default keeps the last occurrence of duplicate object names and accepts certain nonfinite numeric tokens. This lesson uses decoder hooks to reject them and disallows floating-point numbers entirely. RFC 8259 recommends unique member names for interoperability; this application requires uniqueness rather than treating duplicates as a syntax error in every JSON implementation. Strict UTF-8 decoding is done explicitly before parsing; passing raw bytes directly to `json.loads` would permit additional encodings.

```python
# D04 — see default behavior, then reject ambiguity
import json

assert json.loads('{"value":1,"value":2}') == {"value": 2}


def unique_pairs(pairs):
    result = {}
    for key, value in pairs:
        if key in result:
            raise ValueError("duplicate key")
        result[key] = value
    return result


try:
    json.loads('{"value":1,"value":2}', object_pairs_hook=unique_pairs)
except ValueError as exc:
    assert str(exc) == "duplicate key"
else:
    raise AssertionError("duplicate accepted")
assert json.loads('{"value":1}', object_pairs_hook=unique_pairs) == {"value": 1}
print("duplicate policy verified")
```

The hook receives a sequence of decoded name/value pairs for each object. It sees duplicates even when two input spellings decode to the same key. The normal dictionary would already have lost earlier duplicate entries. `parse_int` receives an integer token as text, `parse_float` receives a non-integer numeric token, and `parse_constant` can reject nonfinite extension tokens. JSON booleans are decoded separately, so numeric hooks do not reject them; validate exact types afterward.

```python
# D05 — bounded integer token conversion
import json


def bounded_integer(token):
    digits = token.removeprefix("-")
    if len(digits) > 6:
        raise ValueError("integer token too long")
    return int(token)


def reject_number(_token):
    raise ValueError("unsupported number")


for text in ("1234567", "3.0", "1e0", "NaN"):
    try:
        json.loads(text, parse_int=bounded_integer,
                   parse_float=reject_number, parse_constant=reject_number)
    except ValueError:
        pass
    else:
        raise AssertionError("invalid number accepted")
assert json.loads("-100", parse_int=bounded_integer) == -100
assert json.loads("true", parse_int=bounded_integer) is True
print("numeric policy verified")
```

The token-length rule bounds conversion work for numbers in this small domain. It is not a numeric value range check, and it does not guarantee arbitrary parser safety. The raw-byte cap must be applied before decoding and parsing, not merely after constructing Python values. A server also needs upstream body-size limits, timeouts, quotas and an appropriate resource isolation policy. Passing a short input to a parser is a risk reduction, not proof against all denial-of-service cases. Do not deliberately stress parsers or construct massive nested inputs in these exercises.

### 7.2 Validation is not silent repair

If the client submits `"doubl"`, reject it rather than guessing `double`. If it submits five operations, reject rather than truncating. If it submits version 2, reject unless version 2 is explicitly supported. Validation should be deterministic, and failures should be stable enough for clients and tests. Avoid exposing arbitrary input values in messages: unknown names, invalid JSON fragments and underlying handler exception strings may contain sensitive data. Use safe field paths derived from your schema and bounded indexes.

## 8. Execution planning and typed representations

A plan should be small and explainable. It need not be a complex DAG or an optimizer. Here it is a version, an integer and a tuple of operation identifiers. It can be inspected and reviewed before calling any implementation. A tuple avoids retaining the mutable list constructed by the decoder; a frozen dataclass makes accidental reassignment harder. Names in a plan are still not capabilities by themselves.

```python
# D06 — normalized data is independent of a mutable source list
from dataclasses import dataclass


@dataclass(frozen=True)
class Plan:
    value: int
    steps: tuple[str, ...]


raw_steps = ["double", "square"]
plan = Plan(3, tuple(raw_steps))
raw_steps.append("unknown")
assert plan.steps == ("double", "square")
print(plan.steps)
```

Expected result: `('double', 'square')`. The example demonstrates shallow immutability with immutable scalar elements; it does not demonstrate authorization or constructor validation. A frozen dataclass can still be created with inappropriate values by trusted Python callers, and Python's reflection facilities can bypass ordinary assignment protections. The lab rechecks the internal plan at execution. It does not deserialize arbitrary Python objects or accept remote plan instances.

### 8.1 Why plan the whole sequence?

```python
# D07 — check every step before invoking any handler
calls = []


def double(x):
    calls.append("double")  # spy for this demonstration only
    return x * 2


registry = {"double": double}
steps = ("double", "missing")
if all(name in registry for name in steps):
    value = 3
    for name in steps:
        value = registry[name](value)
assert calls == []
print("no calls")
```

Checking membership inside the execution loop would allow the first operation to happen before discovering the second was invalid. All structural, semantic and permission checks that do not require runtime results should run up front. However, a plan cannot guarantee a handler returns a valid result; a handler may fail or violate its contract. Preflight and runtime checks complement each other. Planning must not call a handler merely to see whether it will work, since that would itself execute it.

### 8.2 Plan binding and dry-run semantics

A dry-run in this lesson means `make_plan`: validate and return the normalized data without invoking any handler. It does not promise successful execution or compute the result. The same executor's stable registry determines meaning; a saved plan is not portable to arbitrary registry versions. Real persisted plans should carry a contract version plus an operation manifest or deployment identity, have an expiration and be reauthorized on use. A policy may change after planning. The lab receives a fresh permission set at execution; it does not solve mid-execution revocation, multi-process policy consistency or replay protection. For pure in-process operations those concerns can remain separate from this minimal lesson.

## 9. Registry and operation contracts

The composition root is the trusted part of the program that explicitly chooses implementations and wires their dependencies. It calls a registration routine before accepting external inputs. A registry is not a discovery mechanism or a security sandbox. No caller supplies a Python module name, dotted path, class object or expression. A registered handler must be developer-controlled, reviewed and tested.

```python
# D08 — dynamic read-only view vs independent snapshot
from types import MappingProxyType

original = {"double": lambda x: x * 2}
view = MappingProxyType(original)
snapshot = MappingProxyType(dict(original))
original["square"] = lambda x: x * x
assert "square" in view
assert "square" not in snapshot
try:
    snapshot["square"] = original["square"]
except TypeError:
    pass
else:
    raise AssertionError("write succeeded")
print(snapshot["double"](4))
```

Expected result: `8`. A mapping proxy blocks assignment through the proxy but reflects mutations of its underlying dictionary. Copy before wrapping if you want independent membership. The copy is shallow: functions may hold mutable closures or access global state. Stable registry membership does not make handlers thread-safe or immutable. Prefer startup-only publication; use an explicit synchronization and lifecycle policy if future requirements introduce concurrent updates.

### 9.1 Shape verification and static typing

```python
# D09 — signature shape is not behavior
from inspect import signature
from collections.abc import Callable


def correct(x: int) -> int:
    return x * 2


def misleading(x: int) -> int:
    return True


def wrong_arity(x, y):
    return x + y


handlers: tuple[Callable[[int], int], ...] = (correct, misleading)
for fn in handlers:
    signature(fn).bind(0)  # does not call fn
assert type(misleading(3)) is bool
try:
    signature(wrong_arity).bind(0)
except TypeError:
    pass
else:
    raise AssertionError("wrong arity accepted")
print("signature and result checks differ")
```

A callable accepting one positional integer and returning an integer is the intended interface. Binding one positional argument to the inspected signature rejects obvious incompatible shapes, but wrappers can advertise misleading signatures, native callables may not expose signatures, and annotations do not enforce return values. Inspect only trusted registration inputs. The demo deliberately contains an annotation/behavior mismatch; it is not a model for correct handler typing. Real static checking, contract tests, source review and runtime result checks are complementary.

### 9.2 Explicit handler contract

| Dimension | Lesson contract |
|---|---|
| Callable | Synchronous trusted function accepting one positional integer |
| Precondition | Exact integer in [-10000,10000] |
| Postcondition | Exact integer in [-10000,10000], or failure |
| Side effects | None for real example handlers; tests use spies intentionally |
| Work | Bounded local arithmetic; no I/O, network, sleeps, external subprocesses or recursion |
| Error | Unexpected ordinary exception becomes sanitized `handler` error; invalid return becomes `result` |
| Ownership | Startup-only explicit registry, maximum eight entries |

The executor cannot prove purity, bounded work or correct arithmetic by inspecting a callable. Even trusted code can have bugs. Review, tests and operational controls are required. Replacing a handler changes system behavior; do not silently change semantics under the same version.

## 10. Failure semantics, security and versioning

### 10.1 Define failure before adding features

For a pure synchronous pipeline, no external state is committed and no partial result is returned when a step fails. Subsequent handlers are not called. Already executed functions are not magically undone; purity is a design precondition. If an operation writes a database record or calls a paid API, this guarantee no longer means rollback. A database transaction can cover some local state, not arbitrary network calls. Distributed effects may require idempotency keys, durable workflow state, compensation and explicit retry policies; that is outside this lesson.

```python
# D10 — failure stops subsequent calls; previous calls are not undone
seen = []


def first(x):
    seen.append("first")
    return x * 2


def fail(x):
    seen.append("fail")
    raise RuntimeError("synthetic failure")


def last(x):
    seen.append("last")
    return x

try:
    value = 3
    for fn in (first, fail, last):
        value = fn(value)
except RuntimeError:
    pass
assert seen == ["first", "fail"]
print(seen)
```

The spy demonstrates observable calls only; real handlers in this lesson are pure. Distinguish request rejection before any calls from a runtime failure after one or more calls. Never swallow an error and continue with an unvalidated previous value. Never retry an operation automatically simply because it raised an exception.

### 10.2 Error vocabulary

Use `DSLFailure`, a `ValueError` subtype, with stable `code` and `path` fields. A caller can react to codes rather than parsing free text. The path is generated by the program: `$` for document, known field names and bounded step indexes. For unknown keys use the enclosing object's path. No raw submitted values, exception texts, stack traces or secrets in public messages.

| Error code | Meaning | Example path |
|---|---|---|
| `transport`, `size`, `encoding` | Transport boundary violation | `$` |
| `json`, `duplicate`, `number` | Invalid syntax or decoder policy | `$` |
| `shape`, `version`, `value`, `steps`, `name` | Schema violation | `version`, `steps[0].op` |
| `unknown`, `forbidden` | Registry or authorization failure | `steps[1].op` |
| `plan` | Invalid internal plan representation | `$` |
| `handler`, `result` | Execution failure or invalid output | `steps[0]` |
| `registry` | Startup registration failure | `$` |

The local teaching service distinguishes unknown from forbidden. A real service may choose one external code to avoid revealing operation inventory; define and test that decision. Do not confuse hidden diagnostics with a substitute for authorization. Catch expected parse exceptions specifically; translate ordinary handler exceptions at the business boundary and do not catch process-control exceptions such as `KeyboardInterrupt` or `SystemExit`. Exception chaining suppressed in the lab's public exception display does not erase internal exception context; serialize only the public code and path rather than printing raw tracebacks to consumers.

### 10.3 Interface evolution and backward compatibility

Version the declaration contract separately from source and interpreter releases. A change to operation meaning, required fields, defaults, error codes or ordering can break clients. Adding a new handler need not break existing requests if their vocabulary and semantics remain unchanged, but authorization and discovery policies must still be reviewed. Adding fields to an exact-key schema is breaking for old strict readers unless supported through a negotiated version or adapter. Do not weaken strict validation to accept unknown fields without a compatibility decision.

Lesson 26.09 used a one-operation document; the module project retains a single-job contract with `op` and `value`. The sequence format in this lesson is a separate versioned interface. Do not automatically guess that an unversioned input belongs to this protocol. If a migration is necessary, build an explicit adapter for a named legacy endpoint and run old and new contract tests. Keep version 1 semantics stable, record a migration window and retire legacy support according to the public API policy in Modules 16 and 24.

```python
# D11 — explicit legacy translation for a trusted, already validated record

def translate_legacy(op, value):
    # Caller must have validated the legacy contract first.
    return {"version": 1, "value": value, "steps": [{"op": op}]}

assert translate_legacy("double", 3) == {
    "version": 1, "value": 3, "steps": [{"op": "double"}]
}
print("legacy shape translated; new validator still required")
```

This helper is not an input validator. It is intentionally not wired into the lab's normal parser. For real migration, validate the old representation before translation and validate the new representation afterward; preserve error semantics deliberately. An explicit adapter is easier to audit than a parser that silently guesses the consumer's intent.

## 11. Guided engineering lab — versioned feature-transform mini-DSL

### 11.1 Problem, decomposition and acceptance criteria

**Difficulty:** Intermediate–Advanced. **Purpose:** combine the ideas above into a small, deterministic interpreter for a structured declaration. **Prerequisites:** Sections 4–10 and Modules 06, 09, 11, 16, 17. **Tools:** CPython 3.13, standard library, a text editor and terminal. A normal local laptop is sufficient; no special OS, GPU, accounts or elevated permissions. Use the disposable directory from Section 3. Use only synthetic requests and developer-authored callables. Keep the module project itself independent of this lab.

First write the expected results from Section 6.2 on paper. Then implement the following responsibilities separately, even though we put them in one small source file for readability:

1. Transport decoder: enforce exact bytes, cap size, decode UTF-8, reject ambiguous members and unsupported numbers.
2. Normalizer: require exact keys, protocol version, initial value, and ordered step objects. Copy normalized step names into a tuple.
3. Composition root: build a private registry of trusted implementations, reject duplicate keys, incompatible shapes and excess entries; publish an independent read-only mapping.
4. Planner: check every operation and permission before returning a plan. Do not run any handlers.
5. Executor: recheck the whole plan and the current permission set against a trusted snapshot, resolve callables, invoke each once in order, validate each result and fail closed.
6. Error adapter: return only stable error fields at the caller boundary. No logging of raw requests or internal tracebacks.

| ID | Acceptance criterion |
|---|---|
| A1 | Valid ordered requests return the independently calculated results, including boundaries and four steps. |
| A2 | Invalid encoding, size, JSON, duplicate members, unsupported tokens, invalid version, type or shape fail before a handler is called. |
| A3 | Unknown and forbidden later steps fail without any earlier call; planning itself performs zero business calls. |
| A4 | Registration rejects duplicate names, invalid callable shapes and over-capacity configuration; snapshots are independent and read-only. |
| A5 | A changed permission set or malformed in-process plan fails before execution. |
| A6 | Handler errors and bad return values stop execution; no later handler runs; errors do not echo sensitive data. |
| A7 | No arbitrary code execution, imports, attribute dispatch, user-controlled registrations or unbounded iteration; explain residual risks. |
| A8 | Document the versioning policy, rerun meaningful tests against deliberate defects, restore correct implementation and defend the simpler alternative. |

### 11.2 Implementation — `feature_dsl.py`

Copy the following block as a single Python file. Read the docstrings as interface contracts; do not merge the validation and execution loops to shorten the implementation.

```python
# LAB — feature_dsl.py
import inspect
import json
import re
from collections.abc import Callable, Mapping, Sequence
from dataclasses import dataclass
from types import MappingProxyType

MAX_BYTES = 256
MAX_STEPS = 4
MAX_HANDLERS = 8
INPUT_LIMIT = 100
RESULT_LIMIT = 10000
Handler = Callable[[int], int]


class DSLFailure(ValueError):
    def __init__(self, code: str, path: str = "$"):
        self.code = code
        self.path = path
        super().__init__(f"{code} at {path}")


@dataclass(frozen=True)
class Plan:
    version: int
    value: int
    steps: tuple[str, ...]


def _valid_name(name: object) -> bool:
    return (type(name) is str and 1 <= len(name) <= 32
            and re.fullmatch(r"[a-z][a-z0-9_]*", name) is not None)


def _bounded_int(value: object, limit: int) -> bool:
    return type(value) is int and -limit <= value <= limit


def _unique_pairs(pairs):
    result = {}
    for key, value in pairs:
        if key in result:
            raise DSLFailure("duplicate")
        result[key] = value
    return result


def _integer_token(token: str) -> int:
    if len(token.removeprefix("-")) > 6:
        raise DSLFailure("number")
    return int(token)


def _reject_number(_token: str):
    raise DSLFailure("number")


def decode(raw: bytes) -> object:
    """Decode bounded external data; never execute it."""
    if type(raw) is not bytes:
        raise DSLFailure("transport")
    if not 1 <= len(raw) <= MAX_BYTES:
        raise DSLFailure("size")
    try:
        text = raw.decode("utf-8", errors="strict")
    except UnicodeDecodeError:
        raise DSLFailure("encoding") from None
    if text.startswith("\ufeff"):
        raise DSLFailure("encoding")
    try:
        return json.loads(text, object_pairs_hook=_unique_pairs,
                          parse_int=_integer_token,
                          parse_float=_reject_number,
                          parse_constant=_reject_number)
    except (json.JSONDecodeError, RecursionError):
        raise DSLFailure("json") from None


def normalize(data: object) -> Plan:
    """Consume decoder-produced ordinary JSON values, not arbitrary objects."""
    if type(data) is not dict or set(data) != {"version", "value", "steps"}:
        raise DSLFailure("shape")
    version = data["version"]
    if type(version) is not int or version != 1:
        raise DSLFailure("version", "version")
    value = data["value"]
    if not _bounded_int(value, INPUT_LIMIT):
        raise DSLFailure("value", "value")
    steps = data["steps"]
    if type(steps) is not list or not 1 <= len(steps) <= MAX_STEPS:
        raise DSLFailure("steps", "steps")
    names = []
    for index, step in enumerate(steps):
        path = f"steps[{index}]"
        if type(step) is not dict or set(step) != {"op"}:
            raise DSLFailure("shape", path)
        name = step["op"]
        if not _valid_name(name):
            raise DSLFailure("name", path + ".op")
        names.append(name)
    return Plan(version, value, tuple(names))


def build_registry(entries: Sequence[tuple[str, Handler]]) -> Mapping[str, Handler]:
    """Trusted startup configuration only; publish an independent snapshot."""
    if len(entries) > MAX_HANDLERS:
        raise DSLFailure("registry")
    registry: dict[str, Handler] = {}
    for name, fn in entries:
        if not _valid_name(name) or name in registry or not callable(fn):
            raise DSLFailure("registry")
        # Reject obvious non-synchronous function forms. This is not a proof
        # that a callable has bounded work, is pure, or returns an integer.
        if (inspect.iscoroutinefunction(fn) or inspect.isgeneratorfunction(fn)
                or inspect.isasyncgenfunction(fn)):
            raise DSLFailure("registry")
        try:
            inspect.signature(fn).bind(0)
        except (TypeError, ValueError):
            raise DSLFailure("registry") from None
        registry[name] = fn
    return MappingProxyType(dict(registry))


def _resolve(plan: Plan, registry: Mapping[str, Handler],
             allowed: frozenset[str]) -> tuple[Handler, ...]:
    """Recheck the complete internal plan and resolve all names without calls."""
    if (type(plan) is not Plan or type(plan.version) is not int
            or plan.version != 1 or not _bounded_int(plan.value, INPUT_LIMIT)
            or type(plan.steps) is not tuple
            or not 1 <= len(plan.steps) <= MAX_STEPS):
        raise DSLFailure("plan")
    resolved = []
    for index, name in enumerate(plan.steps):
        path = f"steps[{index}].op"
        if not _valid_name(name):
            raise DSLFailure("name", path)
        if name not in registry:
            raise DSLFailure("unknown", path)
        if name not in allowed:
            raise DSLFailure("forbidden", path)
        resolved.append(registry[name])
    return tuple(resolved)


def make_plan(raw: bytes, registry: Mapping[str, Handler],
              allowed: frozenset[str]) -> Plan:
    """Dry run: return a checked declaration, without invoking a handler."""
    plan = normalize(decode(raw))
    _resolve(plan, registry, allowed)
    return plan


def run(plan: Plan, registry: Mapping[str, Handler],
        allowed: frozenset[str]) -> int:
    """Internal execution with current trusted snapshot and permission set."""
    handlers = _resolve(plan, registry, allowed)
    value = plan.value
    for index, handler in enumerate(handlers):
        path = f"steps[{index}]"
        try:
            result = handler(value)
        except MemoryError:
            raise  # no promise of recovery from system resource exhaustion
        except Exception:
            raise DSLFailure("handler", path) from None
        if not _bounded_int(result, RESULT_LIMIT):
            raise DSLFailure("result", path)
        value = result
    return value


def execute(raw: bytes, registry: Mapping[str, Handler],
            allowed: frozenset[str]) -> int:
    """Convenience facade for a single local request."""
    return run(make_plan(raw, registry, allowed), registry, allowed)


def double(value: int) -> int:
    return value * 2


def square(value: int) -> int:
    return value * value


def default_registry() -> Mapping[str, Handler]:
    return build_registry((("double", double), ("square", square)))


if __name__ == "__main__":
    registry = default_registry()
    allowed = frozenset({"double", "square"})
    raw = b'{"version":1,"value":3,"steps":[{"op":"double"},{"op":"square"}]}'
    plan = make_plan(raw, registry, allowed)
    print(plan)
    print(run(plan, registry, allowed))
    try:
        execute(b'{"version":1,"value":3,"steps":[{"op":"unknown"}]}',
                registry, allowed)
    except DSLFailure as exc:
        print({"code": exc.code, "path": exc.path})
```

Run:

```bash
python -W error feature_dsl.py
```

Expected output:

```text
Plan(version=1, value=3, steps=('double', 'square'))
36
{'code': 'unknown', 'path': 'steps[0].op'}
```

### 11.3 Execution walkthrough and design reasoning

For the successful request, `decode` accepts the 256-byte-or-smaller UTF-8 payload and returns a dictionary. The object-pairs hook constructs dictionaries only after checking each decoded member name for repetition. Numeric hooks bound token length and reject floats and nonfinite constants. `normalize` checks the entire schema and creates a `Plan(1, 3, ('double', 'square'))`. It does not retain the original list of step dictionaries. `_resolve` checks plan structure, both name memberships and both permissions, and returns references to the two trusted callables. `make_plan` discards those references because this is a dry run; `run` resolves them again, using the policy supplied at execution. `double(3)` returns 6; the result passes the range/type check. `square(6)` returns 36; the second result passes, so 36 is returned.

For a request whose second operation is forbidden, the planner checks the first name but has not called its function. When the second permission check fails, it raises `DSLFailure('forbidden', 'steps[1].op')`. There is no `Plan` returned to the caller and no operation has executed. If a new policy prohibits an operation between `make_plan` and `run`, the execution boundary rechecks both operations and also rejects before calling either. This only models a current policy snapshot; no asynchronous revocation or distributed authorization protocol is implied.

For `value=100` and `square, double`, the planner cannot reject on the basis of the output of an arbitrary trusted handler without executing it. Execution returns 10000 from the first function, accepts that intermediate, then rejects 20000 from the second. It does not return 10000 as though the whole request succeeded. There are no external effects to undo in the defined pure handlers. If a future implementation has side effects, this design's no-partial-result policy will not provide transactional rollback.

The helper `_resolve` intentionally rejects a malformed in-process `Plan`. A dataclass annotation is not evidence that the field has the advertised type. The externally reachable boundary is `execute` or a wrapper around `make_plan`; `run`, `normalize` and `build_registry` are internal APIs with trusted Python object contracts. They are not safe interfaces for arbitrary objects supplied through deserialization. `registry` must be the stable startup snapshot and `allowed` must be a trusted frozenset. Passing malicious mapping objects, monkey-patching classes or providing arbitrary callables is outside the trust boundary. Registry construction's `Sequence` is trusted and finite, not a user-controlled iterable; registration inspection may itself run custom object behavior. Use plain vetted functions. Do not expose `build_registry` to a remote caller.

### 11.4 Automated tests — `test_feature_dsl.py`

Write the expected-value and failure tables before reading these tests. The suite specifies outcomes independently of the implementation; no tests compute expected values by calling the same handler under test. Keep the implementation and tests in separate files. The tests use controlled spies only to prove call order and absence of execution; the production-like example handlers remain pure.

```python
# TEST — test_feature_dsl.py
import json
import unittest
from dataclasses import FrozenInstanceError
from feature_dsl import (DSLFailure, MAX_BYTES, Plan, build_registry,
                         default_registry, execute, make_plan, run)


def request(value=3, ops=("double", "square"), version=1):
    return json.dumps({"version": version, "value": value,
                       "steps": [{"op": name} for name in ops]},
                      separators=(",", ":")).encode("utf-8")


class DSLTests(unittest.TestCase):
    def setUp(self):
        self.registry = default_registry()
        self.allowed = frozenset({"double", "square"})

    def check_error(self, raw, code, path=None, registry=None, allowed=None):
        with self.assertRaises(DSLFailure) as caught:
            execute(raw, self.registry if registry is None else registry,
                    self.allowed if allowed is None else allowed)
        self.assertEqual(caught.exception.code, code)
        if path is not None:
            self.assertEqual(caught.exception.path, path)
        return caught.exception

    def test_arithmetic_and_order(self):
        for value, ops, expected in (
            (3, ("double", "square"), 36),
            (3, ("square", "double"), 18),
            (-3, ("square",), 9),
            (-100, ("square",), 10000),
            (100, ("double",), 200),
            (0, ("square",), 0),
            (1, ("double",) * 4, 16),
        ):
            with self.subTest(value=value, ops=ops):
                self.assertEqual(execute(request(value, ops), self.registry,
                                         self.allowed), expected)

    def test_object_field_order_is_irrelevant(self):
        raw = b'{"steps":[{"op":"double"}],"value":3,"version":1}'
        self.assertEqual(execute(raw, self.registry, self.allowed), 6)

    def test_transport_and_encoding(self):
        for raw, code in (("{}", "transport"), (bytearray(b"{}"), "transport"),
                          (b"", "size"), (b" " * (MAX_BYTES + 1), "size"),
                          (b"\xff", "encoding"), (b"\xef\xbb\xbf{}", "encoding")):
            with self.subTest(code=code, kind=type(raw).__name__):
                self.check_error(raw, code, "$")
        raw = request(3, ("double",))
        padded = raw + b" " * (MAX_BYTES - len(raw))
        self.assertEqual(execute(padded, self.registry, self.allowed), 6)
        self.check_error(padded + b" ", "size", "$")

    def test_invalid_json(self):
        for raw in (b"{", b"{} {}", b'{"version":1,}'):
            with self.subTest(raw=raw):
                self.check_error(raw, "json")

    def test_duplicate_keys_including_decoded_names(self):
        for raw in (
            b'{"version":1,"version":1,"value":3,"steps":[{"op":"double"}]}',
            b'{"version":1,"value":3,"steps":[{"op":"square","op":"double"}]}',
            br'{"version":1,"value":3,"\u0076alue":4,"steps":[{"op":"double"}]}',
        ):
            with self.subTest(raw=raw):
                self.check_error(raw, "duplicate")

    def test_numeric_token_policy(self):
        for token in (b"1.0", b"1e0", b"NaN", b"Infinity", b"-Infinity", b"1234567"):
            raw = b'{"version":1,"value":' + token + b',"steps":[{"op":"double"}]}'
            with self.subTest(token=token):
                self.check_error(raw, "number")

    def test_initial_value_and_version(self):
        for value in (True, False, "3", None, -101, 101, []):
            with self.subTest(value=value):
                self.check_error(request(value), "value", "value")
        for version in (True, 2, "1", None):
            with self.subTest(version=version):
                self.check_error(request(version=version), "version", "version")

    def test_schema_and_step_bounds(self):
        for raw, code, path in (
            (b'[]', "shape", "$"),
            (b'{"op":"double","value":3}', "shape", "$"),
            (b'{"version":1,"value":3,"steps":[],"extra":0}', "shape", "$"),
            (b'{"version":1,"value":3,"steps":{}}', "steps", "steps"),
            (request(3, ()), "steps", "steps"),
            (request(3, ("double",) * 5), "steps", "steps"),
            (b'{"version":1,"value":3,"steps":[{"op":"double","arg":0}]}',
             "shape", "steps[0]"),
            (b'{"version":1,"value":3,"steps":["double"]}', "shape", "steps[0]"),
        ):
            with self.subTest(raw=raw):
                self.check_error(raw, code, path)

    def test_identifier_policy(self):
        for name in ("", "a" * 33, "Double", "a.b", "ä", "a\n", None, 1):
            with self.subTest(name=name):
                self.check_error(request(3, (name,)), "name", "steps[0].op")
        self.check_error(request(3, ("a" * 32,)), "unknown", "steps[0].op")

    def test_preflight_and_dry_run_no_calls(self):
        calls = []
        def spy(x):
            calls.append(x)
            return x * 2
        registry = build_registry((("double", spy), ("square", spy)))
        self.check_error(request(3, ("double", "unknown")), "unknown",
                         "steps[1].op", registry)
        self.check_error(request(), "forbidden", "steps[1].op", registry,
                         frozenset({"double"}))
        self.check_error(request(3, ("double", "bad.name")), "name",
                         "steps[1].op", registry)
        self.check_error(request(True), "value", "value", registry)
        self.check_error(b'{"version":1,"value":3,"steps":[{"op":"double"},{}]}',
                         "shape", "steps[1]", registry)
        plan = make_plan(request(), registry, self.allowed)
        self.assertEqual(calls, [])
        self.assertEqual(plan, Plan(1, 3, ("double", "square")))
        self.assertEqual(run(plan, registry, self.allowed), 12)  # both spies double
        self.assertEqual(calls, [3, 6])

    def test_permission_recheck(self):
        calls = []
        def spy(x):
            calls.append(x)
            return x
        registry = build_registry((("double", spy), ("square", spy)))
        plan = make_plan(request(), registry, self.allowed)
        with self.assertRaises(DSLFailure) as caught:
            run(plan, registry, frozenset({"double"}))
        self.assertEqual((caught.exception.code, caught.exception.path),
                         ("forbidden", "steps[1].op"))
        self.assertEqual(calls, [])

    def test_plan_rechecks_and_frozen_record(self):
        plan = make_plan(request(), self.registry, self.allowed)
        with self.assertRaises(FrozenInstanceError):
            plan.value = 4
        for bad in (Plan(True, 3, ("double",)), Plan(1, True, ("double",)),
                    Plan(1, 3, ["double"]), Plan(1, 3, ()),
                    Plan(1, 3, ("double",) * 5)):
            with self.subTest(bad=bad):
                with self.assertRaises(DSLFailure) as caught:
                    run(bad, self.registry, self.allowed)
                self.assertEqual(caught.exception.code, "plan")

    def test_registry_validation(self):
        fn = lambda x: x
        async def async_fn(x):
            return x
        for entries in (
            (("double", fn), ("double", fn)),
            (("bad.name", fn),), (("bad", 5),),
            (("bad", lambda x, y: x),), (("bad", async_fn),),
            tuple((f"op{i}", fn) for i in range(9)),
        ):
            with self.subTest(entries=len(entries)):
                with self.assertRaises(DSLFailure) as caught:
                    build_registry(entries)
                self.assertEqual(caught.exception.code, "registry")
        self.assertEqual(len(build_registry(tuple((f"op{i}", fn)
                                                  for i in range(8)))), 8)

    def test_registry_independence_and_read_only(self):
        entries = [("double", lambda x: x * 2)]
        first = build_registry(entries)
        entries.append(("square", lambda x: x * x))
        second = build_registry(entries)
        self.assertNotIn("square", first)
        self.assertIn("square", second)
        with self.assertRaises(TypeError):
            first["square"] = lambda x: x
        self.assertEqual(first["double"](3), 6)

    def test_handler_failure_stops_and_sanitizes(self):
        calls = []
        def first(x):
            calls.append("first")
            return x
        def fail(x):
            calls.append("fail")
            raise RuntimeError("synthetic confidential detail")
        def last(x):
            calls.append("last")
            return x
        registry = build_registry((("first", first), ("fail", fail), ("last", last)))
        exc = self.check_error(request(3, ("first", "fail", "last")), "handler",
                               "steps[1]", registry,
                               frozenset({"first", "fail", "last"}))
        self.assertEqual(calls, ["first", "fail"])
        self.assertNotIn("confidential", str(exc))

    def test_result_contract_and_no_later_call(self):
        for invalid in (True, "3", 3.0, None, -10001, 10001):
            calls = []
            def invalid_handler(x):
                calls.append("bad")
                return invalid
            def last(x):
                calls.append("last")
                return x
            registry = build_registry((("bad", invalid_handler), ("last", last)))
            with self.subTest(invalid=invalid):
                self.check_error(request(3, ("bad", "last")), "result", "steps[0]",
                                 registry, frozenset({"bad", "last"}))
                self.assertEqual(calls, ["bad"])
        self.check_error(request(100, ("square", "double")), "result", "steps[1]")

    def test_unknown_error_does_not_echo_input(self):
        exc = self.check_error(request(3, ("private_name",)), "unknown", "steps[0].op")
        self.assertNotIn("private_name", str(exc))


if __name__ == "__main__":
    unittest.main(verbosity=2)
```

Run from the disposable directory:

```bash
python -W error -m unittest -v test_feature_dsl
```

Expect all 17 test methods to pass, including their subtests. A test method with seven cases still counts as one method in the runner; do not confuse the number of subtests with the number of methods. Save the actual output, interpreter version and exit status. An expected result in this lesson is not evidence that your copy has executed successfully.

### 11.5 Verify the tests can fail

Create a separate copy of the workspace. Change exactly one behavior at a time, keep the test source unchanged, run the suite and inspect the failure. Restore the original implementation before the next change. Suggested controlled defects:

- Remove the duplicate-member check in `_unique_pairs` (the duplicate-policy test must fail).
- Skip the permission test in `_resolve` (preflight and reauthorization tests must fail).
- Remove the runtime result check in `run` (result-contract tests must fail).

These mutations are only local synthetic teaching activities. Never ship the faulty implementation, relax tests to fit it, or use mutations to test a real service's security controls. Record the exact edit, failure, unchanged test hash if available, restoration and final successful run. Explain why the test detects an actual change in contract rather than merely a changed implementation detail.

### 11.6 Review the lab's boundaries

The exercise implements a versioned local protocol with explicit policy input, not an authenticated network endpoint. It does not solve transport rate limiting, distributed consistency, deep immutability, external transaction rollback, policy revocation during a call or untrusted handler isolation. A registry snapshot is stable only by the trusted startup contract. The example maps names to functions, not to permissions embedded in user data. The finite byte and step bounds reduce resource exposure but do not prove JSON parser safety or enforce arbitrary callable CPU/memory limits. Handle those concerns in the enclosing infrastructure as requirements warrant.

Deliver `feature_dsl.py`, `test_feature_dsl.py`, a short schema description, independent expected-value table, execution evidence and one architecture decision record (ADR). The filenames are practice workspace names, not additions to the original curriculum tree. Apply the actual shared exercise, test and evidence templates when available. A passing reference solution is not evidence of your independent skill; implement one extension without AI and explain the entire boundary in your own words.

## 12. Independent programming exercises

Complete these in order without copying the guided implementation wholesale or requesting AI-generated solutions. Every exercise shares the local, standard-library, CPython 3.13 environment from Section 3. Use fixed synthetic data; no dynamic execution, arbitrary imports, remote calls, large workloads or credentials. Run `python -W error -m unittest -v` in each exercise directory with `test_*.py` files, and capture the actual results. For each exercise submit a contract, source, tests, actual outputs, at least one deliberate negative scenario, and a short explanation of limitations. Keep the evidence independent from the reference tests. Stop on unexpected resource consumption and delete temporary artifacts after review.

### E01 — Direct API versus a configuration record (foundation–intermediate)

**Goal:** decide when a declaration is unnecessary. Implement `transform(value: int, *, square_first: bool) -> int` that applies both operations in one of two orders. Use an ordinary function and explicit boolean, not a registry or DSL. Initial value must be an exact integer in [-10,10]; `square_first` must be an exact bool. Reject invalid types and out-of-range values with `ValueError`. The function must be pure, with no configuration file or reflection.

**Hints:** first write the two arithmetic expressions on paper; next validate both inputs before evaluating either expression. If you get the same result for 3 in both branches, inspect order. **Acceptance:** results for 3 are 18 when square-first and 36 otherwise; -3 has 18 or 36 respectively; 0 gives 0; -10 and 10 meet the stated bounds; `True` as the value and `1` as the flag fail. Write at least eight independent cases. Explain why a mini-DSL would add unnecessary schema/version management for this requirement. Record the chosen interface and actual test output.

### E02 — Versioned compatibility adapter (intermediate)

**Goal:** add a separate legacy endpoint for the original project-shaped single-job request, not an implicit fallback in the new parser. Legacy input is exact UTF-8 bytes up to 256 bytes, an object with exactly `op` and `value`, unique keys, a recognized name (`double` or `square`) and exact integer [-100,100]. Use the same number-token policy as Section 6. Translate a validated legacy record into the version-1 shape; ensure new validation runs afterward and the existing permission policy still applies. Keep the version-1 endpoint strict.

**Hints:** separate legacy decoding from legacy schema validation; do not catch a new-format error and retry with another format. Use JSON serialization only for the validated representation if your adapter goes through the public bytes interface. **Acceptance:** legacy `square,-3` returns 9, legacy `double,100` returns 200; duplicates, unknown keys, floats and bools reject; legacy input sent directly to the new endpoint rejects; forbidden operations reject on both endpoints. Include a contract test comparing legacy/new output and an explicit mapping of old error codes to the new ones. Write an ADR stating when to retire the adapter and how to verify backward compatibility. Do not alter the original project contract.

### E03 — Add an explicit clamp operation (intermediate–advanced)

**Goal:** extend the vocabulary using trusted startup registration only. Add `clamp10(x)` returning -10 for values below -10, 10 for values above 10, and the input otherwise. Use the existing intermediate type and range contract; define behavior for all allowed inputs and no side effects. Do not change the grammar or introduce parameters for this one operation. Compare adding a registry entry against changing the interpreter.

**Hints:** the function is just a bounded pure transform; the planner should already know how to validate a newly registered name. Permission policy must explicitly include the new name. **Acceptance:** inputs -100, -10, 0, 10, 100 return -10, -10, 0, 10, 10. Pipeline `square, clamp10` with 4 gives 10. A registry without it rejects; a registry with it but without permission rejects before any earlier call. Duplicate startup registration fails, old operation tests remain unchanged, and output remains exact integer. Record the documentation and compatibility change, test data and one alternative design. Explain why registering a function is not a security review of that function.

### E04 — Permission changes and dry-run semantics (advanced)

**Goal:** implement a small application boundary taking a trusted policy snapshot from a local fixed provider. Create a plan with a permission set containing both operations, then execute after the provider changes its set to allow only `double`. Use spies to prove `double` is not called before detecting a forbidden later step. Do not accept permission flags from the request. Do not add threads or an authentication server. Define a policy version as a local monotonic revision number and include it in a diagnostic report, not the untrusted grammar.

**Hints:** separate the provider from the executor; pass the current snapshot at the final boundary; test `make_plan` independently. A revision number alone does not authorize anything. **Acceptance:** dry run has zero calls, changed permission rejects with correct path and zero calls, unchanged allowed policy yields both calls in order, all malformed requests remain rejected, and error output contains no request value or private policy detail. Document how a real system would handle mid-execution revocation and why this experiment does not solve it. Include a sequence diagram and at least six tests.

### E05 — Review a deliberately overcomplicated workflow design (advanced)

**Goal:** independently design a safer alternative to a hypothetical service that accepts operation names, arbitrary module paths, optional expressions, retries and recursive subflows. Do not implement or execute those unsafe features. The actual business requirement is to choose one or two of three vetted scalar transformations with no external side effects. Write a bounded protocol specification and implement only that requirement, or argue for an ordinary command API if the variability does not need sequences.

**Hints:** separate business requirements from accidental flexibility; enumerate grammar, trust boundary, failure modes and resource limits before choosing the architecture. **Acceptance:** implement at most two steps or justify a one-command interface; reject every unknown key, invalid value, unauthorized operation and excess step before calls; prove correct ordering and no-call rejection with spies; test a handler error and bad result; provide one migration plan from the hypothetical service, an ADR comparing direct function, config object, explicit command and mini-DSL, and at least ten independently designed tests. Introduce one harmless local implementation defect and show a failing test followed by a successful restored run. No malicious inputs, sandbox bypasses, untrusted imports or dynamic execution. Defend the result without AI or notes.

## 13. Systematic debugging and code review

When a declarative system fails, trace one request through the boundary rather than immediately inspecting metaclasses or adding magic to the registry. Record the stable error code, safe field path, protocol version and a synthetic reproduction. Do not dump external payloads, raw exceptions or environment variables.

| Symptom | Likely phase | Investigation and corrective action |
|---|---|---|
| Correct-looking JSON fails | Decoder | Check UTF-8, actual bytes, BOM, duplicate keys, unsupported tokens and syntax; reproduce locally. |
| `True` accepted as a number | Schema | Check exact-type policy; add a negative test before fixing. |
| Same operations yield different result | Semantics | Verify array order, operation version and intermediate values with fixed fixtures. |
| Unknown operation | Planning | Inspect trusted startup manifest and exact spelling; do not dynamically import missing names. |
| Forbidden operation | Authorization | Check trusted policy snapshot; never grant permission merely to make the request pass. |
| A late malformed step still causes a call | Planning/execution split | Move whole-plan checks before any dispatch; assert spy call count is zero. |
| Correct signature, incorrect return | Execution | Inspect trusted callable, its tests and wrapper; add result-contract tests. |
| `handler` at step 1 | Execution | Reproduce with synthetic values; inspect underlying exception only in authorized diagnostics; don't retry automatically. |
| Pipeline produces partial output after failure | Error semantics | Confirm fail-closed behavior; return no success value; revisit rollback assumptions if effects exist. |
| Legacy requests stopped working | Compatibility | Check endpoint version and adapter contract; rerun legacy tests and avoid silent fallback. |

A disciplined bug workflow is: reproduce, isolate the phase, write a failing regression test, modify one responsibility, rerun all tests, record the change and evidence. For observability, prefer operation IDs already validated against the manifest, stable error codes, bounded counts, elapsed durations and protocol versions. Never use unchecked user text as an unbounded metric label. Redaction at the logging boundary is necessary even if the business error itself is sanitized.

Code review questions: Is the externally reachable function only receiving data? Are registry and policy developer-controlled? Are all operations validated before any call? Are intermediate results checked? Is a frozen object incorrectly treated as security? Does the code silently ignore fields, coerce numbers, retry failures or default to dynamic execution? Does a test prove an invalid request cannot call *any* handler, not just that an exception was raised? Can the entire feature be expressed more simply?

## 14. Performance, memory and engineering trade-offs

### 14.1 Cost model

Let B be the raw request byte length, n the number of steps, r the number of registered handlers, and H_i the cost of handler i. For ordinary well-formed inputs in this small schema, decoding and shape processing typically scale with the input size, and name validation and registry lookup are bounded by identifier length. Under ordinary dictionary hashing assumptions, resolution and execution cost O(n) plus the sum of handler costs. Dictionary lookup is commonly constant time on average, not a universal worst-case guarantee. The registry build costs O(r) plus signature inspection cost and stores O(r) references. Normalization and resolution each store O(n) references; decoded data uses space proportional to the represented input plus Python object overhead. These are design-level estimates, not guarantees for hostile parser inputs or arbitrary callables. The byte/step/registry caps make the supplied workload small; they cannot bound arbitrary registered code or all allocator behavior.

The planner and runner each resolve the plan, so combined validation repeats a small amount of work. That duplication buys a clear execution boundary and reauthorization. Do not optimize it away without specifying how current policy and stable registry identity are preserved. A direct function call avoids JSON, schema, registry and planning overhead. For one fixed request, the simpler API is often preferable. At high throughput, measure parse/plan/execute separately rather than assuming the overhead is negligible or dominant.

```python
# D12 — benchmark_feature_dsl.py (run beside feature_dsl.py)
from statistics import median
from timeit import repeat
from feature_dsl import default_registry, double, execute, make_plan, run, square

raw = b'{"version":1,"value":3,"steps":[{"op":"double"},{"op":"square"}]}'
registry = default_registry()
allowed = frozenset({"double", "square"})
plan = make_plan(raw, registry, allowed)

initial = 3

def direct():
    return square(double(initial))

def planned():
    return run(plan, registry, allowed)

def full():
    return execute(raw, registry, allowed)

for fn in (direct, planned, full):
    assert fn() == 36
    for _ in range(100):
        fn()
    samples = repeat(fn, repeat=5, number=1000)
    print(fn.__name__, "seconds for 1000 calls:", samples,
          "median:", median(samples))
```

This compares direct calls to the same two arithmetic handlers with a planned execution and complete request handling. The baseline omits validation and permission checks; it is not a like-for-like business endpoint. The benchmark is illustrative, not a production SLA or a claim that DSLs are inherently slow. Run with `python -W error benchmark_feature_dsl.py`, save every sample, actual platform/runtime and workload. The sample order is fixed; for a real performance study randomize or balance order, control hardware/runtime, compare equivalent contracts and use Module 21 methodology. `timeit` normally disables garbage collection during its timing; record the limitation rather than extrapolating to production latency. No memory/RSS measurement is claimed here; use a separate controlled experiment if memory becomes a requirement.

### 14.2 Architecture decision matrix

| Mechanism | Benefits | Costs / risks | Use when |
|---|---|---|---|
| Ordinary function | Visible behavior, simple tests, fewer states | Caller must change code to vary sequence | Work is fixed |
| Typed configuration | Familiar types, manageable options | Must validate values and version fields | Variability is a few settings |
| Explicit command registry | New vetted operations independent of caller | Name and lifecycle policy | Exactly one operation is selected |
| Bounded structured DSL | Composable and inspectable plans | New grammar, limits, permissions and compatibility burden | Real ordered runtime variability |
| General-purpose interpreter | Very broad expressiveness | Much larger semantic, security and maintenance burden | Separate justified engineering problem, not this service |

A small DSL reduces coupling between clients and the implementation, but increases the number of contracts the service owns. Prefer a stable small vocabulary; do not equate syntactic elegance with maintainability. Keep domain functions reusable and testable without the DSL. If your consumer is only Python code you control, an internal configuration object may be enough. External JSON is valuable for cross-language boundaries and persistent declarations, but introduces an explicit parsing and validation surface.

## 15. Compatibility, trust boundaries and production readiness

The baseline is CPython 3.13, with no special build or nonstandard libraries. The examples use `dataclasses` (introduced in 3.7), built-in generic annotations and `str.removeprefix` (3.9), JSON decoder hooks and `MappingProxyType`. They intentionally avoid 3.14+ syntax. This is not a claim of support for every interpreter with those features; test the actual target environment, Python patch, operating system and architecture according to Module 24. Documented availability differs from observed compatibility. The protocol itself is separate from Python version: a change from 3.13 to 3.14 does not imply version 2 of the DSL. Test exact bytes, parsing policies and arithmetic across any supported runtime. Python's internal JSON accelerator, interpreter dispatch and allocation details are implementation-dependent; do not rely on them for correctness. No CPython-specific opcode, pointer or allocator assumption is used here.

| Threat or failure | Defensive boundary | Residual requirement |
|---|---|---|
| Arbitrary execution request | Finite vocabulary, no dynamic source evaluation or import selection | Review trusted code and dependencies |
| Unexpected operation or unauthorized choice | Membership and explicit trusted permission set, rechecked before dispatch | Authentication and current authorization policy in enclosing service |
| Ambiguous fields or types | Duplicate-key, exact-shape and type rejection | Consistent client implementation and version policy |
| Oversized or costly input | Byte cap before parsing, integer-token cap, bounded steps | Transport limits, time/memory budgets, rate limits and appropriate isolation |
| Bad or compromised handler | Vetted startup registration and result validation | Provenance, code review, least privilege, resource limits; result checks cannot undo effects |
| Sensitive data in diagnostics | Stable code/path, no raw payload or exception in response | Redacted logs, protected telemetry, retention policy |
| Shared registry changes | Independent read-only mapping, startup-only ownership | Deployment lifecycle and concurrency policy if required |
| Runtime failure after earlier step | Stop, no success result, pure handlers | Explicit transaction/compensation design if effects are introduced |

The lab is not a sandbox. Do not accept Python source, pickle objects, arbitrary callbacks or module paths as declarations. A JSON decoder does not execute submitted Python, but its hooks are application code and the parser can consume resources. A frozen dataclass and read-only mapping are maintainability tools, not security boundaries against hostile Python code in the same process. No user input should select `getattr`, `eval`, `exec` or imports. Use only explicitly registered vetted functions. Even valid input must be authorized; even authorized work must fit budgets. No claim of guaranteed parser resilience, deployment security or arbitrary code isolation follows from passing local tests.

For a real service, add request limits before allocation, authentication, per-operation permissions, bounded work per handler, timeouts and appropriate process isolation where applicable, sanitized diagnostics, dependency pinning, contract fixtures and migration monitoring. Do not expand the lesson into an enterprise orchestration platform. Module 17 owns secure coding, Module 18 production reliability, Module 19 concurrency and Module 20 broader test architecture; later disciplines own infrastructure-level control planes.

## 16. Real-world engineering applications

| Engineering discipline | Declarative interface example | Practical architectural boundary |
|---|---|---|
| Software/backend engineering | Validated command descriptions for a service | Stable public schema, authenticated permission checks, no dynamic imports from requests |
| Data engineering | Approved data cleansing steps with typed settings | Validate the whole pipeline and data contracts before work; bound dataset size and execution cost separately |
| DevOps/platform engineering | Desired deployment configuration | A reconciler may implement imperative actions; define ownership, convergence and failure behavior separately from syntax |
| ML engineering | Feature transformations or metric selection | Train/serve parity, deterministic versioned transformations, trusted implementation registry |
| MLOps | Evaluation workflow specifications | Record model/data versions, approved evaluation steps, resource budgets and reproducible results |
| Generative AI engineering | Structured model outputs requesting named operations | Treat model output as untrusted data; validate schema, permissions, costs and effects outside the model |
| Agentic AI engineering | Tool selection from a permitted vocabulary | Tool availability is not authorization; constrain arguments, gate sensitive effects, limit loops and costs |
| AI infrastructure engineering | Bounded inference-routing or processing policies | Declarative choices do not imply unrestricted runtime code or arbitrary provider selection; enforce budgets in the control plane |

A model-generated JSON request may look well formed but still be semantically invalid or unauthorized. Do not let the model assign its own privileges, invent handler paths, or decide whether validation should be bypassed. Treat the model as a proposer and the trusted application as the decision/execution boundary. For costly or irreversible actions, use explicit approval and idempotency policies outside the DSL. The lab's arithmetic is a transferable pattern, not a full agent runtime, workflow engine or production ML feature store.

## 17. Independent knowledge assessment

Answer these questions without notes, code execution or AI. Then compare with the answer guide, reproduce any uncertain behavior in a local example, and remediate before moving on.

1. Why can a declarative interface have an imperative implementation?
2. What distinguishes a mini-DSL from JSON itself?
3. When is an internal DSL appropriate, and why should external Python source not be accepted?
4. Distinguish syntax, structural validation, semantic validation and authorization.
5. Why must duplicate JSON keys be handled before normal dictionary conversion loses information?
6. Why do numeric decoder hooks not reject JSON `true`?
7. What does the input byte cap protect against, and what does it not prove?
8. Calculate both orders of `double` and `square` for initial 3. Explain the difference.
9. What should happen if the last operation name is unknown but all earlier operations are valid?
10. Why does dry-run planning not guarantee execution success?
11. Why recheck permissions at `run` after successful planning?
12. Does `MappingProxyType` alone provide a stable independent registry? Explain.
13. What can signature binding prove, and what can it not prove?
14. What should happen for input 100 with operations `square`, `double` under this contract?
15. Why does stopping a sequence not roll back already performed external effects?
16. Is adding a new required JSON field backward-compatible for strict clients? How would you migrate?
17. How should a public error report a failed step without exposing private data?
18. A service always runs the same two functions. Should it use the DSL? Explain trade-offs.

### Answer guide (open only after attempting the assessment)

1. The declaration specifies the work at the public boundary; the executor may implement it with loops and ordinary function calls.
2. JSON is a general serialization format; the domain vocabulary, schema, ordering, semantic rules and limits constitute the DSL.
3. Use a host-language DSL for trusted developers when it improves clarity. Python code remains executable code; do not treat it as safe external data.
4. Syntax concerns representation, structure concerns fields/types, semantics concerns permitted meaning and constraints, authorization concerns whether the caller may perform the work.
5. Default decoding can collapse duplicates; decoded pairs retain information needed to reject ambiguity, including escape-equivalent names.
6. Booleans are separate JSON literals; numeric hooks do not receive them. Exact runtime type validation is needed.
7. It limits data passed to decoding/parsing, reducing exposure. It does not prove resource isolation or bound arbitrary handler work or upstream request allocation.
8. Double then square: 3→6→36. Square then double: 3→9→18. Ordered transformations need not commute.
9. Reject the whole plan with no calls. The unknown name is detectable before any business execution.
10. Planning checks facts available before execution. Handler exceptions and output contracts can still fail at runtime.
11. Permission may have changed; revalidate all names and permissions against the current trusted policy before the first call. This is not mid-call revocation.
12. No. A proxy observes backing mapping mutations. A private copied backing mapping gives stable membership; referenced handlers may still have mutable state.
13. It checks whether the supplied argument shape fits the advertised signature, not types, purity, authorization, return values or hidden effects.
14. Square produces 10000, which is allowed. Double produces 20000, which fails `result` at `steps[1]`; return no successful value.
15. Calls are not undone automatically. The lab uses pure handlers; side effects require separately designed transactions or compensation.
16. Usually not for exact-key strict clients. Introduce a negotiated version or explicit adapter, preserve old tests and document migration and retirement.
17. Use stable code and schema-derived path such as `handler`/`steps[1]`. Do not echo raw exception, payload, secrets or tracebacks.
18. Prefer ordinary functions unless runtime variability warrants a new contract. A DSL adds validation, authorization, planning, testing, compatibility and operational cost.

## 18. Mastery verification, evidence and curriculum handoff

### 18.1 Evidence and AI-assisted coding verification

Use the existing shared completion-evidence, code-review, security, exercise and test-plan templates when available. Record the date, exact Python patch, implementation, OS, architecture, selected interpreter, source revision, commands, input fixtures, actual output, failures, corrections, test totals, resource observations and unresolved limitations. Do not include real credentials, full environment variables, customer records or sensitive traces. Keep expected output and actual observations separate. Report not-run environments as such. Do not claim a security certification from a local test run.

After solving the exercises independently, you may ask an AI tool to critique your implementation. Treat its output as a proposal, not as evidence. Review every change: Does it introduce `eval`, `exec`, import selection, unsafe lookup, unbounded execution, weaker schema validation or untrusted permissions? Did it delete or weaken tests, mock out the code under test, merely assert the same calculation used by the implementation, or invent test logs? Run the original and independently written negative tests; add a holdout case unknown to the generated implementation. Reproduce a failure and fix it without AI. Explain all changed lines and why the fix preserves contracts. Keep original test evidence and AI-assisted changes separately identified. Never execute unreviewed generated code or install a suggested package without provenance review. No packages are required for this lesson.

### 18.2 Proposed lesson mastery gate

- [ ] I can explain imperative/declarative boundaries and internal/external DSLs without confusing data with executable code.
- [ ] I can write the versioned schema and semantics, including bounds, ordering and failure policy from memory.
- [ ] I can trace a request through decode, normalize, plan, authorization, execution and result checking.
- [ ] I can prove an invalid or unauthorized later operation causes zero handler calls, and explain why an invalid runtime result may occur after earlier calls.
- [ ] I can implement the guided lab, pass all local tests, demonstrate a deliberate defect detected by unchanged tests, restore the correct code and record actual evidence.
- [ ] I have independently completed E01–E05 or documented remediation for any failed criterion. I can defend my implementation without AI.
- [ ] I score at least 15/18 in the closed-notes assessment, correct every mistake, and independently answer all security-critical questions (3–7, 9–11, 14–15, 17).
- [ ] I can explain the residual security/resource risks and cannot proceed if a mandatory safety, correctness or independent-learning check remains unsatisfied.
- [ ] I can write an ADR choosing the simplest suitable architecture, document the version policy and identify untested compatibility rows honestly.

This threshold is a proposed lesson-level learning check. It does not override the module's actual completion gate, project acceptance criteria, shared standards or stage requirements. Passing the author-provided reference tests alone does not demonstrate learner mastery. If you cannot defend the separation between declaration and execution, revisit 26.09 and Sections 6–11 and repeat the no-call test independently.

### 18.3 Handoff

The next topic is `11-prefer-explicit-registries-over-unnecessary-metaprogramming.md`. It compares registration approaches under identical requirements and makes architecture selection explicit. Retain your lesson ADR and registry/permission tests for that discussion. The later module project integrates the single-operation declarative interface and registry specified in the roadmap; do not replace its contract with this lesson's sequence extension without authorization. Module 27 will examine compilation and runtime implementation, not teach an unrestricted DSL executor. Do not advance until the applicable learning and curriculum verification requirements have been met.
