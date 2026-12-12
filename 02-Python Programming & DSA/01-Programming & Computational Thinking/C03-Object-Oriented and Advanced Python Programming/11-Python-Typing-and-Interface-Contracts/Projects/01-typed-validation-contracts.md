# Module 11 Project — Typed Validation Contracts

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C03-Object-Oriented and Advanced Python Programming/`  
**Module:** `11-Python-Typing-and-Interface-Contracts/`  
**Directory:** `Projects/`  
**File:** `01-typed-validation-contracts.md`  
**Scheduled design position:** C03 30/69 · M11 12/17  
**Project type:** Integrated, independent implementation with guided checkpoints  
**Difficulty:** Intermediate Python; introductory software-contract engineering  
**Environment:** Python 3.13, standard library, one static type checker  
**Suggested workload:** 6–9 hours including tests and review; allow extra time for remediation. The optional wrapper revisit is separate.

## 1. Project charter and learning objectives

A small inventory service receives records from different upstream components. One producer sends `{'sku': 'A', 'qty': 2}`. Another sends a quantity represented as the string `'2'`. A third sends `True`, assuming a quantity can be interpreted as a flag. A fourth adds an unsupported field. Each may look plausible to the application, but accepting these interchangeably would make the downstream contract ambiguous.

Your task is to design and implement a local validation component that accepts an **untrusted Python object**, either rejects it with a documented error or returns a validated, precisely typed record, and makes downstream code independent of the concrete validation implementation. You will produce a structured dictionary for interchange and an immutable-by-convention domain value for internal use. You will also create a small generic collection helper, an optional lookup, a protocol-based test double, and independent static and runtime verification suites.

The project is a single-process educational component. It does not require a database, a web server, a real inventory system, an external AI model, an API key, a schema-validation dependency or deployment infrastructure. It validates data that is already decoded into Python objects. Authorization, untrusted byte decoding, transport limits, schema evolution, persistence and packaging are outside the core scope. The earlier M11.09 JSON lab is a useful precedent but is not the system you are being asked to reproduce.

### 1.1 Outcomes

By the end, you should be able to explain and demonstrate:

- Why an annotation or a passing checker cannot establish that a particular external record is valid.
- How an `object` boundary, explicit narrowing, a `TypedDict` and a frozen dataclass work together without unnecessary casts.
- How a type variable preserves the relationship between a validator's return type and a collection of validated outputs.
- Why `Literal` is useful for stable error categories and why `T | None` is useful when lookup may fail without an exception.
- How a narrow `Protocol` permits different collaborators to satisfy the same consumer contract through structural typing.
- How to design deterministic failure behavior and distinguish boundary validation, domain invariants and consumer behavior.
- How to execute positive and negative static fixtures separately, repair diagnostics, and independently test runtime semantics.
- How to document actual evidence, limitations and design choices without treating a generated program as demonstrated mastery.

### 1.2 What this project is not

A project specification is not a completed learner implementation. The starter fragments are intentional scaffolding; `NotImplementedError` marks work you must implement. Expected outputs and diagnostics are predictions or acceptance targets, not evidence that your code has passed. Do not copy a full solution from AI or treat the supplied sample tests as the entire specification. The independent exercises and final defense are part of the project.

## 2. Prerequisites and admission checks

| Owning module or lesson | Required capability | Admission task |
|---|---|---|
| M06 — validation and exceptions | Distinguish type, value and failure policies | Hand-write a function rejecting a negative integer and `True` with an exception. |
| M08 — environment | Isolate a local workspace | Show interpreter version and identify which Python invokes pip. |
| M09 — testing | Arrange, act, assert and failure tests | Write a test that fails for a missing exception. |
| M10 — composition, dataclasses | Design an invariant-bearing value object and inject a collaborator | Explain frozen versus deeply immutable; construct two independent objects. |
| M11.01 | Annotations, union and optional types | Explain why `int \| None` does not mean zero is missing. |
| M11.02 | Aliases, `TypeVar`, generic functions | Explain how a callable returning `T` can produce `tuple[T, ...]`. |
| M11.04 | `Any`, `object`, advanced typing | Explain why `cast(int, '2')` does not convert the string. |
| M11.05 | `TypedDict`, modern generics | Describe required keys and why a typed dictionary is mutable at runtime. |
| M11.03 | Narrowing and `Literal` | Explain what a successful exact-type test establishes. |
| M11.11 | Variance, custom predicates | Show why a predicate checking only `dict` does not prove dictionary shape. |
| M11.06–07 | Protocols, dependency inversion, test doubles | Inject two compatible objects into one consumer. |
| M11.10 | Callable contracts | Describe `Callable[[object], T]`; explain the parameter-preservation role of `ParamSpec`. |
| M11.08–09 | Diagnostics and runtime boundary validation | Isolate a static negative fixture; explain how an invalid but statically compatible value is possible. |

**Admission decision:** attempt these tasks yourself. If a capability is missing, return to its owning lesson and record the gap. Authoring or reading a lesson is not evidence of mastery. No advanced decorators are required for the core implementation. M04 closure knowledge and M11.10 provide orientation; revisit the optional `ParamSpec` extension after M12.05, as directed by the roadmap.

### Study sequence

| Phase | Suggested time | Outcome |
|---|---:|---|
| Contract design and admission | 45–60 min | Written policies, diagrams and predictions |
| Guided scaffolding and parser | 75–110 min | Error, dictionary shape, domain model and boundary functions |
| Independent composition and generics | 60–90 min | Protocol, consumer, fake, batch and lookup |
| Static verification | 45–75 min | Passing fixture, isolated negatives, diagnostic repair |
| Runtime verification and mutation checks | 75–120 min | Acceptance cases, independent tests, restored baseline |
| Review, evidence and defense | 60–85 min | Evidence package and remediation plan |

Use the contract tables below as the specification; the time estimates are not deadlines or performance targets.

## 3. Functional requirements and precise contracts

### 3.1 Input boundary and output shape

The raw boundary is `object`: the caller need not prove that its input is a dictionary before passing it to the validator. The parser must examine the object and return a **new** `StockRow` containing exactly two keys, or raise `ValidationError`. Internal consumers work with a `StockRecord`, whose `sku` and `qty` satisfy the same value rules.

| Field or property | Accepted | Rejected / out of scope |
|---|---|---|
| Record container | Exact built-in `dict` | Lists, strings, `None`, arbitrary mapping implementations, dictionary subclasses |
| Keys | Exact built-in strings `sku` and `qty`, both required | Extra or missing keys, non-string keys, key subclasses |
| `sku` | Exact built-in nonempty `str` | Empty string, non-string, string subclass |
| `qty` | Exact built-in `int`, greater than or equal to zero | `True`, `False`, int subclasses, floats, decimal strings, negative ints, `None` |
| Transformation | Copy the accepted values into fresh typed structures | Mutation of raw dictionary; conversion, trimming, rounding, default substitution |
| Ownership | Caller keeps raw dictionary; returned dictionary is fresh; internal record holds immutable scalar values | Retaining raw dictionary as model state or returning it as a validated result |
| Validation | Deterministic exception on first violation under the precedence below | Returning `None` for invalid input, printing raw values, `assert` as external validation |

The project chooses strict types to avoid implicit coercion and overridden behavior in built-in subclasses. This is an instructional policy, not a universal rule. `sku` is nonempty, not necessarily nonblank: `' '` and `' A '` are accepted unchanged. No Unicode normalization, case conversion, pattern restriction or quantity upper bound is introduced. A real inventory domain would need explicit identifier, byte-size and quantity-limit requirements. Do not silently add them to this project.

`bool` is a subclass of `int`; static `int` annotations often accept `bool`. The runtime rule is deliberately narrower. Similarly, a Python string has no type-level guarantee of nonemptiness. These are examples of **static compatibility without domain validity**.

### 3.2 Error vocabulary and precedence

Use `ValidationError`, derived from `ValueError`, with public attributes `field: FieldName` and `code: ErrorCode`. Both aliases use `Literal`. The message is exactly `f'{field}:{code}'` using only trusted fixed vocabulary. Do not include raw values, exception representations of incoming objects, unexpected key text or identifiers in messages. Exception tracebacks may still expose information; never publish real input data or unrestricted traces.

| Priority | Condition | `field` | `code` |
|---:|---|---|---|
| 1 | Object is not an exact dictionary | `record` | `not_dict` |
| 2 | Any unsupported key, non-exact-string key, or more than two keys | `record` | `extra_key` |
| 3 | `sku` absent | `sku` | `missing_key` |
| 4 | `qty` absent | `qty` | `missing_key` |
| 5 | `sku` not exact string or empty | `sku` | `invalid_sku` |
| 6 | `qty` not exact int or negative | `qty` | `invalid_qty` |

When multiple errors exist, report the earliest applicable row. `{}` reports `sku:missing_key`; `{'qty': '2', 'extra': 1}` reports `record:extra_key`, not missing SKU or invalid quantity. The exact precedence is part of the testable contract. The model's direct construction checks only SKU then quantity, since it receives fields instead of a dictionary. For the generic batch helper, `batch:too_many` is a separate error before any callback invocation. Do not catch every exception and reclassify programming bugs as invalid data.

### 3.3 Representative inputs and expected outcomes

These are synthetic cases, not checker output or learner execution logs.

| Raw value | Expected result / error |
|---|---|
| `{'sku': 'A', 'qty': 2}` | `StockRecord(sku='A', qty=2)` |
| `{'sku': 'Ω', 'qty': 0}` | `StockRecord(sku='Ω', qty=0)` |
| `{'sku': ' A ', 'qty': 0}` | Preserved string and zero |
| `{}` | `sku:missing_key` |
| `{'sku': 'A'}` | `qty:missing_key` |
| `{'sku': 'A', 'qty': 2, 'note': 'x'}` | `record:extra_key` |
| `{1: 2}` | `record:extra_key` |
| `['A', 2]` | `record:not_dict` |
| `{'sku': '', 'qty': -1}` | `sku:invalid_sku` (precedence) |
| `{'sku': 'A', 'qty': True}` | `qty:invalid_qty` |
| `{'sku': 'A', 'qty': '2'}` | `qty:invalid_qty` |
| `{'sku': 'A', 'qty': -1}` | `qty:invalid_qty` |
| `{'sku': 'A', 'qty': None}` | `qty:invalid_qty` |
| `{'sku': 'A', 'qty': 2.0}` | `qty:invalid_qty` |

### 3.4 Additional callable, batch and lookup requirements

A generic collection helper is justified because it validates a bounded tuple of untrusted records using a caller-supplied callable and preserves the callable's output type. It must accept `tuple[object, ...]` (a caller-owned, stable outer tuple) and `Callable[[object], T]`, returning `tuple[T, ...]`. A tuple of zero through 100 items is permitted. The helper rejects larger inputs before calling the parser; processing is left to right, each item once. On the first ordinary error the original exception propagates; no later items are processed and no partial result is returned. This is not transactional rollback: a callback can have side effects, so the core contract requires pure validation callbacks. Test spies may count calls using local synthetic state. The caller must provide a tuple and a compatible callable; this typed internal API is not another arbitrary-object parser.

Use a separate lookup `find_record(records, sku) -> StockRecord | None` over a tuple of validated models. It returns the first record whose SKU exactly equals the requested string, otherwise `None`. Empty tuples return `None`; repeated SKUs are allowed in this project; lookup preserves the first matching object's identity. This is a simple internal read operation, not validation of the search argument or a persistent index.

A `Validator` protocol describes a single operation `validate(raw: object) -> StockRecord`. A consumer `receive(validator, raw)` delegates exactly once and returns the same model object. Known `ValidationError` and unexpected ordinary exceptions propagate unchanged; this deliberately small consumer has no storage, retries or fallback. A correct implementation does not hard-code its concrete parser.

## 4. Architecture and responsibility boundaries

```text
              already-decoded untrusted object
                              |
                              v
     parse_row(raw: object) -> StockRow (fresh dict)
                 |                       |
                 |                       v
      ValidationError           StockRecord(sku, qty)
      safe field + code           frozen scalar fields
                                          ^
                                          |
   LocalValidator.validate(raw) ----------+
                 :
                 : structural conformance
                 v
      Validator protocol <........ FakeValidator (tests)
                 ^                         |
                 |                         | configured result/error
                 +--------- receive(validator, raw)
                                      |
                                      v
                               validated StockRecord

  validate_many(items, parse) -> tuple[T, ...]
       parse = parse_row or LocalValidator.validate
  find_record(records, sku) -> StockRecord | None
```

The dotted relationship means static structural compatibility, not inheritance or a runtime check. The local parser performs actual validation; the fake is a controlled collaborator for specified scenarios, not a general input sanitizer. The composition root constructs a chosen validator and passes it to the consumer. The consumer imports the contract and domain model, not a concrete implementation for selecting dependencies. The parser does not know who calls it. A future storage adapter should consume validated data, not be responsible for enforcing the raw boundary.

| Component | Responsibility | Must not do |
|---|---|---|
| `contracts.py` | Aliases, typed dictionary and minimal `Validator` protocol; import the domain model | Parse arbitrary input, perform I/O |
| `errors.py` | Stable error vocabulary and exception implementation | Depend on model or validators |
| `models.py` | `StockRecord` and shared scalar invariant checks | Interpret arbitrary record shapes or store raw input |
| `validators.py` | Raw dictionary parsing, `LocalValidator`, generic batch helper | Mutate inputs, coerce invalid values, implement storage |
| `consumer.py` | Protocol-based delegation and optional lookup | Instantiate a concrete validator, swallow exceptions |
| `tests/` | Independent runtime cases, scenario fake, shared consumer contract | Depend on live services or weaken tests to pass |
| `typing_cases/` | Passing, deliberate static-negative and semantic-counterexample fixtures | Run negative fixtures as normal tests |

Avoid circular imports: `errors` imports only standard library; `models` imports `errors`; `contracts` imports `models`; `validators` imports contracts, model and errors; `consumer` imports contracts and model. Tests may import all of them. The protocol could be made generic in a larger system, but here its single domain-specific operation is sufficient. The batch helper has a genuine generic relationship, so do not make every class generic by default.

### Proposed temporary implementation workspace

Create this layout in a disposable workspace separate from the original curriculum tree. It is a **learner-created project output**, not new Markdown files to be added to the approved project tree. The only curriculum artifact here is this project brief; the project index belongs to the next scheduled file.

```text
typed-validation-lab/
├── errors.py
├── models.py
├── contracts.py
├── validators.py
├── consumer.py
├── demo.py
├── mypy.ini
├── tests/
│   ├── test_contracts.py
│   ├── test_parser.py
│   ├── test_batch.py
│   └── test_runtime_only.py  # only intentionally statically invalid runtime probes
├── typing_cases/
│   ├── positive.py
│   ├── negative_fields.py
│   ├── negative_signature.py
│   ├── negative_calls.py
│   ├── negative_attributes.py
│   └── false_predicate.py
└── evidence/
    ├── environment.txt
    ├── decisions.md
    ├── static-positive.txt
    ├── static-negative.txt
    ├── runtime-tests.txt
    ├── defect-checks.md
    └── acceptance.md
```

You can create an additional `stretch/` workspace after M12.05. Do not add its code to the core checker targets until its own verification is complete. Do not commit `.venv`, cache files, credentials or real records. Files in `evidence/` should contain actual results, not pasted expected results.

## 5. Environment, tools and reproducibility

Use a supported Python 3.13 patch release. Runtime code uses only the standard library. The earlier M11 lessons use mypy 1.15.0 as a reproducible teaching pin, not a claim that it is the newest release. Use it for consistency if obtainable, or select another authorized compatible checker and explicitly record the version, configuration and diagnostic differences. Do not silently change the checker to make a broken fixture pass.

From a new, empty project workspace (choose a writable path; do not reuse a directory containing important files):

```bash
python --version
python -m venv .venv
```

Activate using the command appropriate to your shell. PowerShell: `.\.venv\Scripts\Activate.ps1` (if local policy permits; do not disable policy). POSIX shell: `source .venv/bin/activate`. If activation is not available, invoke `.venv`'s Python directly (`.venv/Scripts/python.exe` on Windows or `.venv/bin/python` on POSIX). Confirm the interpreter with:

```bash
python -c "import sys; print(sys.executable); print(sys.version)"
python -m pip --version
python -m pip install "mypy==1.15.0"
python -m mypy --version
```

The installation command needs an authorized package source and network access or an approved local wheel cache. Inspect dependencies and use your organization's trusted package policy. If it fails, record the exact error and continue local runtime development; the static gate stays blocked until actual checker execution. Do not install random packages or alter system Python. Optional Pyright is an alternative, not an additional mandatory dependency; if using it, set its Python version to 3.13 and strict checking, record its actual invocation and confirm the same intended error sites.

Create `mypy.ini`:

```ini
[mypy]
python_version = 3.13
strict = True
show_error_codes = True
warn_unused_ignores = True
```

The set of options bundled into strict mode is checker/version-specific. Review the effective config; do not globally ignore missing imports or errors. For independent fixtures, use explicit paths rather than `mypy .` because intentional negatives are expected to fail. The runtime test suite must not import negative fixtures.

| Feature | Minimum standard-library availability / syntax | Project choice |
|---|---|---|
| `dataclass(frozen=True)` | 3.7 | Use for scalar value object |
| `Protocol`, `TypedDict`, `Literal` | 3.8 | Use for contracts |
| `list[T]`, `dict[K, V]`, `tuple[T, ...]`, subscripted `collections.abc.Callable` | 3.9 | Use modern built-in collections |
| `X \| Y`, `TypeAlias`, `TypeGuard`, `ParamSpec`, `Concatenate` | 3.10 for ordinary runtime usage/API | Use union, alias, guard; wrapper later |
| `assert_type`, runtime `reveal_type`, `Self` | 3.11 | Use `assert_type` in positive fixture |
| `type Alias = ...`, `def f[T]` | 3.12 parser syntax | Optional migration only; use classic TypeVar for core |
| `TypeIs` | 3.13 | Not needed in core parser |

Core source is designed for Python 3.13. Older versions require separate verification; a backport cannot enable unsupported parser syntax. `typing_extensions` may backport specific APIs, but this project does not depend on it. No claim of compatibility with older interpreters should be made without testing.

## 6. Guided checkpoints — partial implementation scaffolding

Work through the checkpoints in order. Type the declarations, implement TODO bodies yourself, then run focused tests. A scaffold may compile and be statically consistent while still raising `NotImplementedError`; neither result makes it complete. The starter code deliberately does not contain the complete parser, model invariant checks, generic helper, consumer or fake implementation.

### G01 — Define the error and model contracts

Create `errors.py` using the following vocabulary. It is a small, provided infrastructure component; explain why it must not embed raw input.

```python
# file: errors.py
from typing import Literal, TypeAlias

FieldName: TypeAlias = Literal['record', 'sku', 'qty', 'batch']
ErrorCode: TypeAlias = Literal[
    'not_dict', 'extra_key', 'missing_key', 'invalid_sku', 'invalid_qty', 'too_many'
]


class ValidationError(ValueError):
    def __init__(self, field: FieldName, code: ErrorCode) -> None:
        self.field: FieldName = field
        self.code: ErrorCode = code
        super().__init__(f'{field}:{code}')
```

The error class is for trusted construction sites using fixed literals. Its annotations alone do not prevent arbitrary calls by runtime Python code. Keep construction under your application's control; don't accept user-provided error codes or values.

Create `models.py`. Write reusable scalar validation functions so that both `parse_row` and direct model construction apply the same rules. The implementation must return the narrowed value on success, not a coercion. Use explicit exceptions for invalid data. The direct model constructor is typed for trusted calls, but its post-init checks also reject values such as `True` at runtime.

```python
# file: models.py
from dataclasses import dataclass
from errors import ValidationError


def require_sku(value: object) -> str:
    # TODO: exact type, nonempty; return original scalar or raise ValidationError.
    raise NotImplementedError


def require_qty(value: object) -> int:
    # TODO: exact type (not bool/subclass), nonnegative; no coercion.
    raise NotImplementedError


@dataclass(frozen=True)
class StockRecord:
    sku: str
    qty: int

    def __post_init__(self) -> None:
        # TODO: check both field invariants in the specified order.
        raise NotImplementedError
```

**Guidance:** an exact type test compares `type(value)` to a built-in type. If the checker does not infer the desired type under your chosen version, use an explicit `isinstance` check in combination with the exact-type rule, then return the value from the narrowed branch. Do not use a cast to quiet the checker. A frozen dataclass blocks normal reassignment, not malicious reflection. Its scalar fields here avoid nested mutable aliasing. Do not use `object.__setattr__` to bypass the invariant. Verify construction directly, not only through the parser.

### G02 — Define the dictionary shape and interface

Create `contracts.py`:

```python
# file: contracts.py
from typing import Protocol, TypedDict
from models import StockRecord


class StockRow(TypedDict):
    sku: str
    qty: int


class Validator(Protocol):
    def validate(self, raw: object) -> StockRecord: ...
```

The `StockRow` type describes named fields and their static types. It is not a runtime class for `isinstance`. The ordinary dictionary returned by a parser is mutable: if a caller changes it after validation, the previous guarantee may no longer hold. The domain model copies scalar values into independent fields and does not share a mutable dictionary.

The protocol establishes required method name, parameter and return compatibility. A structurally compatible implementation need not inherit from it. Neither a protocol assignment nor `@runtime_checkable` would prove that an implementation rejects `True` or observes error precedence. This project does not require runtime protocol introspection.

### G03 — Implement the raw boundary parser

Create `validators.py` from the following declarations. You own the bodies.

```python
# file: validators.py
from collections.abc import Callable
from typing import TypeVar
from contracts import StockRow
from errors import ValidationError
from models import StockRecord, require_qty, require_sku

T = TypeVar('T')


def parse_row(raw: object) -> StockRow:
    # TODO: inspect container, keys and fields in documented order.
    # TODO: use require_sku and require_qty and construct a new StockRow.
    raise NotImplementedError


class LocalValidator:
    def validate(self, raw: object) -> StockRecord:
        # TODO: delegate to parse_row; create an invariant-bearing model.
        raise NotImplementedError


def validate_many(
    raw_items: tuple[object, ...], parse: Callable[[object], T]
) -> tuple[T, ...]:
    # TODO: enforce the 100-item limit before invoking any callbacks.
    # TODO: process each item once, stop on failure, return a tuple.
    raise NotImplementedError
```

Decompose `parse_row` into steps: check the exact built-in container; reject oversized key sets before traversing them; examine keys using safe exact-type and equality tests; check presence of the two required keys; retrieve values as `object`; call the scalar invariant functions; create a new typed dictionary. Do not inspect arbitrary key representations. For an exact dictionary with at most two entries, iterate its keys and reject non-exact-string keys before performing lookup for known keys. This avoids interacting with unexpected key classes after the boundary check. Assume no concurrent mutation while validating. A hostile Python object can already execute code elsewhere in the process; this validator is not a sandbox.

When narrowing from `object` to an ordinary dictionary, a checker may infer unknown element types. At the trusted local reference immediately describe the uncertain contents as `dict[object, object]` (or an appropriate read-only view with object values). This is not a claim that the contents satisfy `StockRow`: inspect and construct the typed output. Do not add explicit `Any`, blanket ignores, or cast the entire dictionary to `StockRow`. The interpreter does not enforce the variable annotation; the explicit container test must precede it. Record any implicit-Any inference discovered by your checker and isolate it rather than propagating it into domain logic.

For the generic helper, reason about the relationship: if `parse_row` is passed, the checker should infer `T = StockRow`; if `LocalValidator().validate` is passed, `T = StockRecord`. A tuple is used for the result so that the outer collection cannot be appended to after validation. If elements are mutable dictionaries, their contents are still mutable. For the core exercise the callable is an ordinary synchronous operation; no asynchronous or lazy execution policy is assumed.

### G04 — Create the protocol-based consumer

Create `consumer.py`:

```python
# file: consumer.py
from contracts import Validator
from models import StockRecord


def receive(validator: Validator, raw: object) -> StockRecord:
    # TODO: call the injected validator once and return its result unchanged.
    raise NotImplementedError


def find_record(records: tuple[StockRecord, ...], sku: str) -> StockRecord | None:
    # TODO: first matching record, or None; preserve identity.
    raise NotImplementedError
```

Do not import `LocalValidator` here. For the successful path there is no need to catch `ValidationError`, retry or instantiate another model. The caller can choose whether to present a safe error code or let the exception propagate. The lookup result is optional because no match is an ordinary outcome, not invalid input.

### G05 — Predict and trace a minimal smoke run

Create `demo.py` once the core functions are implemented. This is an acceptance sample, not a reference implementation. Before executing it, trace object creation, dependency selection, raw input ownership, and the failure path.

```python
# file: demo.py
from consumer import find_record, receive
from errors import ValidationError
from validators import LocalValidator, parse_row, validate_many


def main() -> None:
    raw: object = {'sku': 'A', 'qty': 2}
    provider = LocalValidator()
    row = parse_row(raw)
    record = receive(provider, raw)
    rows = validate_many((raw,), parse_row)
    records = validate_many((raw, {'sku': 'B', 'qty': 0}), provider.validate)
    print(row)
    print(record)
    print(len(rows), len(records))
    found = find_record(records, 'B')
    print(found.qty if found is not None else 'missing')
    print(find_record(records, 'Z') is None)
    print(raw == {'sku': 'A', 'qty': 2}, row is raw)
    try:
        receive(provider, {'sku': 'A', 'qty': True})
    except ValidationError as exc:
        print(str(exc))


if __name__ == '__main__':
    main()
```

Expected output (after implementation):

```text
{'sku': 'A', 'qty': 2}
StockRecord(sku='A', qty=2)
1 2
0
True
True False
qty:invalid_qty
```

Run `python demo.py`. Predict why the returned row is a different dictionary from the raw one. Predict what happens when `qty` is a string. Use a debugger or temporary local trace of types and call counts if an assumption fails; remove diagnostic prints before submission. Do not use an assertion as the only validation mechanism in the implementation.

## 7. Independent implementation tasks

These tasks form the assessed part of the project. Complete each yourself using the contracts and guided declarations. The scaffolds intentionally raise `NotImplementedError` until implemented. Do not request a completed answer before recording your own attempts.

### I01 — Strict boundary and model invariant design

**Objective:** complete `require_sku`, `require_qty`, `StockRecord.__post_init__`, `parse_row` and `LocalValidator.validate`. Produce a fresh typed dictionary, enforce direct construction invariants, and preserve raw values. Difficulty: intermediate. Prerequisites: M10, M11.01, .03, .05, .08, .09. Use standard library only.

**Deliverable:** annotated source and tests for every rule in section 3, including direct constructor behavior and raw ownership. Demonstrate the same safe error field/code for an invalid quantity in the parser and direct model construction. Explain why the model validates again after the parser; explain the trade-off between duplicated checks and a trusted construction path. Explain why using scalar shared validation functions reduces drift.

**Graduated hints:** first identify the first failing rule without writing code. Next split shape checks from field checks. If a checker refuses a return, inspect the narrowed value with a separate `reveal_type` probe; combine exact-type and `isinstance` checks if needed. Finally hand-trace `{1: 2}` and `{'sku': '', 'qty': -1}` against the precedence table. Avoid a single compound expression that obscures which error should be reported.

**Independent challenge:** create trivial subclasses of `str`, `int` and `dict` and prove they are rejected where the exact built-in types are required. Add a key subclass case without invoking its custom methods in the validator. Verify the parser neither modifies raw input nor aliases its dictionary. Do not use a blanket catch to pass these tests.

### I02 — Replaceable collaborators and generic outputs

**Objective:** complete `receive`, `validate_many`, `find_record`, and design a scenario-based `FakeValidator` in `tests/test_contracts.py`. Difficulty: intermediate. Prerequisites: M11.02, .06, .07, .10 and testing basics.

The fake must expose a compatible `validate(raw: object) -> StockRecord`, without inheriting the concrete parser. Configure it with either a preconstructed `StockRecord` or a known `ValidationError` instance. For each call, count invocations and record the last raw object for **synthetic tests only**; return the configured object unchanged or raise the configured exception unchanged. Its behavior is scenario-specific: it does not promise to validate arbitrary input. Do not delegate the fake to `parse_row`, because that would obscure the consumer's independence. Its small configured result resembles a stub with spy-like observation; it is a scenario fake/test double for the project, not a full production-equivalent validator.

**Deliverable:** the fake, two common contract cases on fake and local implementation, explicit interaction tests, two different batch output types, empty and max-size batches, failure-short-circuit tests, lookup identity tests, and a positive checker fixture. Use a different manually defined callback (e.g., validates a scalar and returns an `int`) as one independent proof of the generic helper. Record why an output of `tuple[object, ...]` would lose useful information.

**Graduated hints:** first identify which component owns the concrete parser. Next implement one consumer operation only; test injection rather than copying implementation. For generics, consider `T` as inferred from callback results, not an input type that must be the same for every raw object. Use a bounded tuple and a local accumulator, then return a tuple; no partial return on error. For lookup, distinguish absence from falsiness; use explicit `is not None` when consuming the result.

**Independent challenge:** write a callback that records input identities and raises a preconstructed exception on its second invocation. Prove that the first two items are processed in order, the third is never processed, and the same exception object reaches the caller. Local test-only counters are not rolled back; document this.

### I03 — Diagnostic repair and independent verification

**Objective:** run checker positive and negative cases, fix actual type errors, and show why false narrowing may still pass static analysis. Difficulty: intermediate/advanced. Prerequisites: M11.08–09, .11 and M09 tests.

**Deliverable:** original diagnostic, minimal reproduction, expected and actual inferred types, root cause, corrected version, positive checker result, runtime counterexample, and at least one new independent test per root-cause category. Keep negative fixtures separate. Do not add `Any`, casts, broad ignores or change the acceptance rule to make the checker quiet.

**Graduated hints:** read the file/line and code; compare expected and actual contracts; narrow a value only after real evidence; distinguish incompatible method signature from invalid domain value. A wrongly annotated predicate can return a Boolean while lying about what the Boolean establishes. Test it with counterexamples, not just the happy path.

**Independent challenge:** construct a statically well-typed `StockRow` with a negative quantity and show that the runtime parser rejects it. Write a wrong-signature validator that has the expected method name; compare a static diagnostic with runtime method presence. Explain why adding `@runtime_checkable` cannot replace the static contract or acceptance tests.

## 8. Static verification — passing contracts, intentional failures and semantic counterexamples

### 8.1 Positive fixture

Create `typing_cases/positive.py` after completing the core implementation. `assert_type` asks a checker to confirm a particular inferred type; at runtime it returns its argument unchanged. It is not a validator. This fixture should pass both a strict checker and a runtime import after the implementation is complete.

```python
# file: typing_cases/positive.py
from typing import assert_type
from consumer import find_record, receive
from contracts import StockRow, Validator
from models import StockRecord
from validators import LocalValidator, parse_row, validate_many

provider: Validator = LocalValidator()
raw: object = {'sku': 'A', 'qty': 2}
row = assert_type(parse_row(raw), StockRow)
record = assert_type(receive(provider, raw), StockRecord)
rows = assert_type(validate_many((raw,), parse_row), tuple[StockRow, ...])
records = assert_type(validate_many((raw,), provider.validate), tuple[StockRecord, ...])
found = assert_type(find_record(records, 'A'), StockRecord | None)
if found is not None:
    assert_type(found.qty, int)
```

From the workspace root:

```bash
python -m mypy --config-file mypy.ini errors.py models.py contracts.py validators.py consumer.py demo.py typing_cases/positive.py tests/test_contracts.py tests/test_parser.py tests/test_batch.py
```

Expected: zero diagnostics from the completed passing code, successful exit. No claim is made here about your actual checker result. The tests you write should also be typed (test methods return `None`, fixture containers have explicit types where needed). If using a different checker, the equivalent acceptance target is an actual successful strict check of the same passing source set. The optional runtime fixture command is `python -m typing_cases.positive`; Python's namespace-package mechanism permits this from the workspace root without an `__init__.py` in `typing_cases`.

### 8.2 Intentional static-negative fixtures

Create the four files below. The markers N01–N08 identify intended error sites; comments are not suppressions. Do not execute these files at runtime, import them from passing code, or include them in a success-target discovery command. Each file has independent errors that should survive if any other error is repaired. The exact diagnostic wording and additional related errors can vary by checker/version.

```python
# file: typing_cases/negative_fields.py
from contracts import StockRow

bad_qty: StockRow = {'sku': 'A', 'qty': '2'}  # N01
missing: StockRow = {'sku': 'A'}             # N02
extra: StockRow = {'sku': 'A', 'qty': 2, 'note': 'x'}  # N03
```

```python
# file: typing_cases/negative_signature.py
from contracts import Validator
from models import StockRecord


class NarrowValidator:
    def validate(self, raw: str) -> StockRecord:
        return StockRecord(raw, 1)


class WrongReturnValidator:
    def validate(self, raw: object) -> str:
        return 'A'


bad_parameter: Validator = NarrowValidator()       # N04
bad_result: Validator = WrongReturnValidator()      # N05
```

```python
# file: typing_cases/negative_calls.py
from consumer import find_record
from validators import LocalValidator, validate_many


def bad_callback(value: int) -> int:
    return value + 1


wrong = validate_many((object(),), bad_callback)    # N06
find_record((LocalValidator().validate({'sku': 'A', 'qty': 2}),), 9)  # N07
```

```python
# file: typing_cases/negative_attributes.py
from consumer import find_record
from models import StockRecord


def bad_lookup(records: tuple[StockRecord, ...]) -> int:
    found = find_record(records, 'A')
    return found.qty  # N08: the result may be None
```

| ID | Expected diagnostic category | Reason to investigate |
|---|---|---|
| N01 | TypedDict item type | Quantity is a string rather than int |
| N02 | TypedDict missing key | `qty` is required |
| N03 | TypedDict extra key | Unsupported literal field in construction |
| N04 | Incompatible assignment / protocol member | Narrow validator does not accept every object allowed by the protocol |
| N05 | Incompatible assignment / protocol member | Return type is wrong |
| N06 | Argument type / callable mismatch | Callback accepts only int, not arbitrary object |
| N07 | Argument type | Lookup requires a string SKU |
| N08 | Union attribute access | `None` lacks `qty` |

Run individually so an unrelated failure does not conceal the intended test:

```bash
python -m mypy --config-file mypy.ini typing_cases/negative_fields.py
python -m mypy --config-file mypy.ini typing_cases/negative_signature.py
python -m mypy --config-file mypy.ini typing_cases/negative_calls.py
python -m mypy --config-file mypy.ini typing_cases/negative_attributes.py
```

For each, record the exit status, file/line, error code, explanation and any extra diagnostics. Nonzero status alone is insufficient; a missing dependency, syntax error or import failure can also produce it. Inspect the intended error sites. Copy a negative case into a disposable repair file, fix the underlying issue, and rerun that repaired copy as a passing case. Preserve the original negative fixture. In PowerShell `$LASTEXITCODE` reports the most recent native command's exit status; in POSIX shells `echo $?` does so. Record it immediately after each command.

### 8.3 Deliberately false narrowing predicate: a different kind of negative evidence

The roadmap asks for a false narrowing predicate. Such a predicate may be accepted by a checker because a checker cannot generally prove its Boolean logic. Treat it as a **semantic negative**, not an expected diagnostic. Create this separate safe demonstration file; it is not part of the production validator or success suite.

```python
# file: typing_cases/false_predicate.py
from typing import TypeGuard, assert_type
from contracts import StockRow


def claims_row(value: object) -> TypeGuard[StockRow]:
    # Intentionally unsound: container type does not prove shape or values.
    return isinstance(value, dict)


def demonstrate(raw: object) -> None:
    if claims_row(raw):
        assert_type(raw, StockRow)
        print('predicate returned true')
        try:
            print(raw['qty'] + 1)
        except KeyError:
            print('missing key disproves the guard')
        except TypeError:
            print('wrong value type disproves the guard')


if __name__ == '__main__':
    demonstrate({})
    demonstrate({'sku': 'A', 'qty': '2'})
```

```bash
python -m mypy --config-file mypy.ini typing_cases/false_predicate.py
python -m typing_cases.false_predicate
```

Expected static result: a checker may accept the declaration and narrowed branch; record actual output rather than insist on an error. Expected runtime output:

```text
predicate returned true
missing key disproves the guard
predicate returned true
wrong value type disproves the guard
```

Explain exactly why `TypeGuard` is a claim about the successful branch and why the checker cannot enforce the body to validate all keys and values. An additional alias could mutate a mutable object even after a correct predicate; constructing fresh outputs avoids depending on the raw object's future state. The solution to the core task is explicit parsing and construction, not trusting this predicate or replacing it with `cast(StockRow, raw)`.

### 8.4 Diagnose before changing code

| Observation | Next investigation | Unacceptable shortcut |
|---|---|---|
| Passing source has an assignment error | Inspect inferred expression type and target; verify initialization | Annotate both as `Any` |
| Protocol incompatibility | Compare method names, parameter acceptance and result type | Change consumer to use a concrete class |
| Optional lookup cannot access `.qty` | Handle `None` explicitly | Cast to `StockRecord` |
| Checker is green but invalid input accepted | Review runtime predicates, ordering and coercion; add counterexamples | Declare validation complete |
| A negative unexpectedly passes | Check target selection, import resolution, config, Any leaks and the actual inferred type | Delete the negative fixture |
| Missing checker or dependency | Record tooling error and use authorized environment later | Label expected diagnostics as actual |

Capture at least one actual repaired diagnostic from your own implementation or a copied negative fixture. Explain the fix independently; don't merely repeat a checker message. A typed signature or `assert_type` passing does not substitute for runtime verification.

## 9. Runtime tests and independently measurable behavior

Use `unittest` from the standard library. The following is a small provided seed suite, not a comprehensive solution or complete acceptance suite. You must expand it from the specification in section 3 and the matrices below. Test expected values chosen independently of the parser; avoid computing expected values by calling the implementation a second time.

Create `tests/test_parser.py` with the sample tests and add your own:

```python
# file: tests/test_parser.py
import unittest
from errors import ValidationError
from models import StockRecord
from validators import LocalValidator, parse_row


class ParserSeedTests(unittest.TestCase):
    def test_valid_record_preserves_input(self) -> None:
        raw = {'sku': 'A', 'qty': 2}
        row = parse_row(raw)
        self.assertEqual(row, {'sku': 'A', 'qty': 2})
        self.assertIsNot(row, raw)
        self.assertEqual(raw, {'sku': 'A', 'qty': 2})
        model = LocalValidator().validate(raw)
        self.assertEqual(model, StockRecord('A', 2))
        row['qty'] = 5
        self.assertEqual(raw['qty'], 2)
        self.assertEqual(model.qty, 2)

    def test_quantity_boolean_rejected(self) -> None:
        with self.assertRaises(ValidationError) as captured:
            parse_row({'sku': 'A', 'qty': True})
        self.assertEqual(captured.exception.field, 'qty')
        self.assertEqual(captured.exception.code, 'invalid_qty')
        self.assertEqual(str(captured.exception), 'qty:invalid_qty')

    def test_extra_key_precedes_missing(self) -> None:
        with self.assertRaises(ValidationError) as captured:
            parse_row({'qty': '2', 'private-fixture': 1})
        self.assertEqual(str(captured.exception), 'record:extra_key')
        self.assertNotIn('private-fixture', str(captured.exception))
```

### 9.1 Contract tests for real implementation and test double

Create `tests/test_contracts.py`. Design your fake from I02 and run the same consumer assertions with both collaborators. Construct scenario inputs and expected outputs *before* invoking the consumer. The shared contract test code must exercise `receive`, not compare the fake to itself. Use a factory or a local tuple of compatible providers so both run independently. The sample below specifies the common success and failure checks as helpers; you must implement the fake and the actual tests that call these helpers.

```python
# Add these helpers inside tests/test_contracts.py.
import unittest
from consumer import receive
from contracts import Validator
from errors import ValidationError


def check_success(test: unittest.TestCase, provider: Validator) -> None:
    raw = {'sku': 'A', 'qty': 2}
    result = receive(provider, raw)
    test.assertEqual(result.sku, 'A')
    test.assertEqual(result.qty, 2)
    test.assertEqual(raw, {'sku': 'A', 'qty': 2})


def check_known_failure(test: unittest.TestCase, provider: Validator) -> None:
    with test.assertRaises(ValidationError) as captured:
        receive(provider, None)
    test.assertEqual(captured.exception.field, 'record')
    test.assertEqual(captured.exception.code, 'not_dict')
```

Configure a fresh fake with `StockRecord('A', 2)` for the success case and another fake with `ValidationError('record', 'not_dict')` for failure. Use the real `LocalValidator()` for each corresponding case. A fixed-result fake intentionally does not validate arbitrary data, so it is **not** sufficient to run the full raw-input parser suite against that fake. Run parser-specific tests against the actual local implementation; the common consumer suite checks the agreed scenarios with both collaborators. Add separate fake interaction tests for call count, raw input identity, returned model identity and exception identity. Also use a collaborator that raises an unexpected ordinary exception and prove it is not silently reclassified or swallowed.

### 9.2 Required runtime scenario matrix

These identifiers extend the roadmap acceptance IDs, rather than replace them. They are test objectives, not required method names; `subTest` can cover multiple parameterized cases but must actually run each case. Use the standard-library runner to record counts; never claim that a test method count equals the total scenario count.

| Scenario | Required runtime verification | Roadmap link |
|---|---|---|
| R01 | Valid A/2; values, model equality, fresh dictionary, unchanged raw input | TYP-01 |
| R02 | Zero, Unicode SKU, whitespace-only/space-preserved string, nonnegative large integer accepted unchanged | TYP-01 |
| R03 | `{}`, missing each required field, deterministic missing-key order | TYP-02 |
| R04 | Unsupported key, non-string key, too many keys, extra-key precedence | TYP-02 |
| R05 | Non-dicts: `None`, list, string, arbitrary mapping, dict subclass | TYP-02 |
| R06 | Both Boolean quantities, string, float, `None`, negative, int subclass | TYP-03 |
| R07 | Empty and non-string SKUs, string subclass, key subclass; SKU-before-qty precedence | TYP-02/03 |
| R08 | Direct model construction rejects bad fields; frozen normal assignment rejected; no raw alias | TYP-01/03 |
| R09 | Same success and known-failure consumer cases against local and configured fake | TYP-05/08 |
| R10 | Fake call count exactly one, same input identity, same output identity | TYP-05 |
| R11 | Known and unexpected ordinary exceptions propagate with original identity | TYP-08 |
| R12 | A statically compatible `StockRow` with `qty=-1` is rejected at runtime | TYP-06 |
| R13 | False predicate counterexamples: empty dictionary and wrong item type | TYP-06 |
| R14 | Batch with typed rows and models; independent integer-returning callback; ordered results | Extended generic contract |
| R15 | Empty batch returns empty tuple; exactly 100 accepted; 101 rejected before callbacks | Extended batch contract |
| R16 | Failure in middle of batch stops remaining calls; same exception propagates | Extended batch contract |
| R17 | Lookup first match (including duplicates), no match and empty tuple; zero preserved | Extended optional contract |
| R18 | Invalid raw values never appear in validation error messages; original data unmodified on failure | TYP-02/03 |

A frozen-assignment test should demonstrate ordinary runtime behavior without making the positive static target fail. For example, use `setattr(record, 'qty', 5)` inside `assertRaises(dataclasses.FrozenInstanceError)`. Do not introduce `# type: ignore` into the passing suite solely to force a statically invalid assignment. For the direct model validation case that is statically incompatible (e.g. wrong SKU type), place the deliberate statically invalid constructor call in `tests/test_runtime_only.py` and keep it separate from the passing static target; a negative quantity and `True` are enough to show statically compatible direct inputs can violate domain invariants. Do not weaken the runtime tests to satisfy strict checking; choose and record clear fixture boundaries.

### 9.3 Commands and actual results

From the workspace root, after completing tests:

```bash
python -m unittest discover -s tests -v
python -O -m unittest discover -s tests -v
```

The second run tests that validation doesn't disappear under optimization. `unittest` assertion methods continue to execute, while Python `assert` statements can be removed. Keep external validation as explicit conditional checks and exceptions. Keep nonessential demonstrations using assertions out of the optimized verification claim. Use independent test methods or correctly grouped subtests and ensure each failure is attributable to a contract case. Record actual results and runner exit status, including failures. A successful run is evidence of the executed cases, not proof of every possible input.

Keep the deliberately incompatible runtime constructor calls in `tests/test_runtime_only.py`; the explicit mypy target in §8.1 excludes only that runtime-only fixture. Document this exclusion and execute the file through normal and optimized unittest discovery. Do not exclude ordinary passing implementation code or runtime test methods simply to hide typing errors.

## 10. Controlled defects, debugging and review

A passing suite can be weak. Introduce each defect separately in a disposable copy or a version-controlled working branch. Predict a particular test that should fail, make only the stated change, run the suite, record the failing assertion and restore the original code. Run the baseline again after each restoration. Never edit or delete tests to make a deliberately incorrect implementation appear correct. Do not ship any defect in the final project.

| Defect experiment | Intentionally wrong change | Test evidence required |
|---|---|---|
| M01 | Use `isinstance(qty, int)` alone for exact integer policy | Boolean/subclass rejection tests fail |
| M02 | Return the input dictionary or change it in-place | Ownership test fails even if values initially match |
| M03 | Skip extra-key rejection | Extra key and precedence tests fail |
| M04 | Replace injected collaborator with a concrete parser, or call it twice | Fake interaction/identity test fails even when business result is correct |
| M05 | Swallow `ValidationError` and return a default valid model | Known-failure case fails |
| M06 | Invoke one later callback despite earlier failure, or enforce the size limit after callbacks | Batch order/short-circuit/resource tests fail |

These are controlled defect demonstrations for learning, not a complete formal mutation-testing system. A detected defect means a particular test caught a particular regression. If a defect survives, inspect why the suite lacks independent evidence, add a legitimate test, and run both broken and restored variants. Maintain the original contract and evidence of the initial survival.

### Debugging workflow

1. Reproduce one failing input or static line, then write its expected outcome independently.
2. Confirm the actual Python executable, checker/configuration and test target; read the traceback or diagnostic.
3. Identify whether the failure is at shape, scalar, model, protocol, generic relationship or consumer layer.
4. Trace the smallest path (e.g. `raw -> type -> keys -> require_qty -> error`) using synthetic values only.
5. Repair the root cause, rerun the failing test and complete suite, then rerun positive and negative checker targets as relevant.
6. Check for unintended changes to interface signature, error precedence, mutation, return identity or other behavior.

A useful review question is: if a parser falsely accepts `True`, would the checker notice? It might not: the annotation is `int`, and the runtime policy is more restrictive. If a fake returns a plausible result without actually being invoked, would a result-only test notice? It might not. Test both the result and the required interaction.

### Code review and AI-assisted development policy

Write the core parser and at least one test per acceptance family without AI assistance. Keep a short independent attempt log. If you later use a coding assistant, inspect the diff line by line, explain each changed function without the assistant, confirm that acceptance tests and negative fixtures were not removed, and repeat your own tests. Do not allow an assistant to change rules, silently downgrade tooling, add broad suppressions, convert values automatically, claim tests passed without logs, or execute untrusted commands. Never pass credentials or non-synthetic payloads to external services. If you cannot defend a change, revert it or reimplement it yourself.

## 11. Optional typed wrapper revisit — after M12.05

The roadmap specifies a typed wrapper as a stretch after the decorator lesson, but also lists TYP-07 as a project acceptance case. Preserve both requirements: core project acceptance covers all non-wrapper cases and the generic callable helper; full TYP-07 evidence is recorded as deferred until the designated revisit. Do not mark the wrapper case passed merely because M11.10 was studied or the batch helper type-checks. If your curriculum gate requires all eight IDs before sign-off, that sign-off remains conditional on the revisit.

After completing M12.05, implement `observed(fn, on_attempt)` in a separate temporary `stretch/` directory. This wrapper calls the provided zero-argument observer once before forwarding the original callable's arguments unchanged. The observer is trusted to return normally; if it fails, the original callable is not invoked and the failure propagates. The wrapper must not log raw arguments, retry, catch arbitrary exceptions, or change results. Core code must not depend on this stretch.

Starter signature (body intentionally omitted):

```python
# file: stretch/observed.py
from collections.abc import Callable
from typing import ParamSpec, TypeVar

P = ParamSpec('P')
R = TypeVar('R')


def observed(fn: Callable[P, R], on_attempt: Callable[[], None]) -> Callable[P, R]:
    # TODO after M12.05: nested function, forwarding P.args / P.kwargs,
    # call observer once, preserve return/exception, functools.wraps as appropriate.
    raise NotImplementedError
```

Design a function with a positional-only argument and a required keyword-only argument. The wrapper should preserve valid calls statically, including return type, and reject a wrong positional or keyword call. Use `assert_type` in a passing fixture and one separately stored negative fixture. Independently verify normal results, argument forwarding, call count, observer failure and original exception propagation. If using `functools.wraps`, explain metadata preservation versus physical runtime argument binding and static checking. Do not pretend that preserving an introspected signature makes the implementation behave correctly. Record this evidence under TYP-07 in a later authorized revisit; do not prematurely alter a frozen curriculum file.

## 12. Engineering constraints, safety and performance

- **Resource boundaries:** run only synthetic data locally. The raw parser checks a maximum of two keys before iterating; it does not parse bytes or arbitrary serialized objects. The batch helper checks 100-item maximum before any callback. This bounds selected operations, not total upstream memory or CPU. A preconstructed raw dictionary and strings may already occupy large memory; a real ingress layer would enforce transport/size constraints before decoding. Do not construct massive inputs to test resource exhaustion.
- **Complexity:** with two fixed keys and no normalization or scan of SKU characters, the parser performs a bounded number of field/key operations and constructs a two-entry dictionary. Exact costs of hashing/equality, large integer comparison and Python implementation operations are not universal constant-time guarantees. The model stores two scalar references. For `n` accepted batch items the helper uses `O(n)` callback invocations and `O(n)` output references, plus callback cost and any temporary accumulator; `n <= 100`. A first-match lookup performs at most `n` comparisons (`O(n)` comparisons, not necessarily `O(n)` character operations). Do not build an index unless a measured repeated-lookup need exists.
- **Ownership and concurrency:** assume no concurrent mutation of raw dictionaries or their contents during parsing. The tuple prevents outer-container mutation, not mutation of raw elements. The models contain only immutable scalar values and are frozen against normal assignment; they are not a security sandbox or tamper-proof. No threads, async scheduling or transaction manager are part of this project.
- **Trust:** protocol-compatible callbacks are trusted code, not untrusted executable input. Static checking, `TypedDict`, `Literal`, `Protocol`, type guards and frozen classes are not authorization or isolation mechanisms. Exact-type checks avoid some unexpected subclass behavior in this narrow design but cannot make arbitrary Python code safe. Do not use `eval`, `exec`, unsafe deserialization, or dynamically import code from records.
- **Data and errors:** only report fixed field and code. Do not print unexpected input values, unknown key strings, credentials, sensitive traces, or real inventories. The fake may retain the last synthetic object for a test; it is not a production logging pattern. Clear local references after tests and avoid writing raw data to evidence.
- **Cleanup:** this project does not create external resources. Remove only the disposable workspace's own generated caches or temporary test files using inspected, exact paths. Deactivate the virtual environment (`deactivate` if activated); retain source and evidence intentionally. Do not run recursive deletion commands on unspecified paths. No external model calls or paid service are needed.

Trade-offs: an exception-based interface is simple for fail-fast validation and fits this project. A typed result union might be appropriate when consumers need to collect errors instead of stop, but changes the contract. `TypedDict` is convenient for interchange, a frozen dataclass for internal stable value data. A schema library could reduce boilerplate at scale but would bring configuration/coercion decisions and dependencies; no external library is needed here. A protocol pays off when the collaborator varies or tests require offline substitution; do not use abstractions for their own sake. For a full service, authorization, bounded transport, concurrent access, operational monitoring and integration tests would be separately designed.

## 13. Acceptance matrix and required evidence

Use the original roadmap IDs unchanged. Rows below state expected evidence, not actual outcomes. Mark `Pass` only when you have observed and recorded the relevant results. Mark `Fail`, `Blocked`, or `Deferred` when appropriate.

| Acceptance ID | Required evidence | Completion rule |
|---|---|---|
| TYP-01 | Valid typed dictionary/model, unchanged raw input; R01–R02/R08 | Passing runtime cases and positive type evidence for model/row |
| TYP-02 | Missing, extra and non-dict rejection; deterministic shape precedence | R03–R05/R07/R18 passed; negative field diagnostics N02–N03 recorded |
| TYP-03 | `True`, `'2'`, `-1` rejected without coercion | R06 and direct invariant tests passed; N01 diagnostic recorded |
| TYP-04 | Wrong validator method signatures | N04–N05 actual intended checker diagnostics; corrected copy passes |
| TYP-05 | Correct fake and actual parser both pass the consumer contract; injected dependency used | R09–R10 passed; both structurally compatible in checker-targeted tests |
| TYP-06 | Annotation alone does not enforce runtime validity | R12–R13 observed; semantic-negative guard result distinguished from checker-negative cases |
| TYP-07 | Correct typed wrapper calls retain result; wrong calls rejected | Deferred stretch after M12.05; separate runtime and checker evidence required for this ID |
| TYP-08 | Validator raises known error, according to contract | R09/R11 passed; propagation and original exception identity verified |

Extended requirements (core, not new roadmap IDs):

| ID | Evidence required |
|---|---|
| EXT-01 | Type-preserving generic collection helper; two return types plus independent scalar callback; R14–R16; positive `assert_type` and N06 |
| EXT-02 | Optional lookup; R17, correct narrowing in positive fixture, N07–N08 diagnostics |
| EXT-03 | Controlled defects M01–M06 detected; restored source passes baseline and optimized runtime tests |
| EXT-04 | No unjustified casts, explicit `Any` or broad suppressions; actual checker/configuration recorded and one root-cause repair demonstrated |
| EXT-05 | Architecture, error precedence, ownership, constraints, security limitations and actual evidence documented; independent defense completed |

Core project readiness requires TYP-01–06 and TYP-08 plus EXT-01–05. TYP-07 is explicitly deferred rather than waived. Do not count deferred evidence as passed; if the governing completion gate requires all original IDs, full acceptance remains pending. A tool installation failure may allow further runtime practice, but does not satisfy any requirement for static diagnostics. Likewise no authoring review can grant the learner's acceptance.

### 13.1 Evidence package

| Deliverable | Contents |
|---|---|
| Annotated source | All local core modules, demo, protocol test double and tests; no TODO bodies remaining |
| Checker config and fixtures | Exact tool/version and Python target; passing file set, separately isolated negatives and semantic counterexample |
| `environment.txt` | OS, interpreter executable/version, checker version, dependency versions, working directory, date/time and relevant commands |
| `decisions.md` | Contract table, diagram, policy rationale, exception precedence, trust and ownership model, complexity notes, scope exclusions |
| `static-positive.txt` | Actual output, target files, exit status, config and version; do not paste predicted types as observed results |
| `static-negative.txt` | Actual diagnostics mapped to N01–N08, exit statuses, repair before/after; false predicate logged as semantic negative separately |
| `runtime-tests.txt` | Normal/optimized actual logs, scenario-to-test mapping, fail/pass results |
| `defect-checks.md` | Six isolated defect descriptions, predicted failing tests, actual failures, restoration evidence, any surviving defects and fixes |
| `acceptance.md` | TYP IDs and EXT IDs; status, evidence file/line or test name, unresolved issues, corrective actions |
| Independent defense notes | Your own explanation and hand-written changes; AI-assistance disclosure if applicable |

Use a table of the form:

| ID | Expected | Actual | Evidence reference | Status | Corrective action |
|---|---|---|---|---|---|
| TYP-01 | Valid typed value; unchanged input | Not yet executed | Pending | Pending | Implement and verify |
| TYP-04 | Wrong method signature diagnosed | Not yet executed | Pending | Pending | Run isolated checker fixture |
| TYP-07 | Wrapper preserves valid calls; rejects invalid call statically | Not yet attempted | After M12.05 | Deferred | Revisit stretch |

Replace these placeholders with your actual records. Include a reproducible way for another learner to run your code without hidden files, external data or secrets. Record the exact local workspace path; do not confuse it with the preserved curriculum directory path. The corresponding project README will be the curricular project entry point, not evidence that you have implemented this brief.

## 14. Independent review and mastery defense

Answer the following without AI assistance after your implementation. Use your own source and evidence rather than memorized definitions. These questions are not supplied with solutions.

1. Trace a record with `qty=True` from boundary through each check. Why might a checker accept that field as an `int`?
2. Trace `{'qty': -1, 'extra': 0}`. Which exact error must occur first, and why?
3. Explain why the raw input is annotated `object` instead of `StockRow`. What proof justifies constructing a `StockRow`?
4. Show a valid record and the identity difference between the raw dictionary, typed dictionary, and frozen model. Mutate the returned row; what is protected?
5. Explain what `TypedDict` proves statically and what it cannot establish at runtime.
6. Explain why validation in the model's `__post_init__` may still be needed after parsing.
7. Show the `Validator` protocol, local implementation, scenario fake and consumer. Explain which module depends on which and why the consumer does not select a concrete parser.
8. Explain which behavioral guarantees a fixed-result fake cannot verify. Demonstrate the corresponding local implementation test.
9. Show a negative protocol-signature diagnostic. Explain parameter acceptance and return compatibility rather than changing the protocol to fit a wrong class.
10. Explain how `T` is inferred for each batch callback. Why does `Callable[[int], int]` fail the contract for arbitrary raw objects?
11. Explain why zero is not `None`. Show a correct optional lookup branch and first-match identity.
12. Explain why a false `TypeGuard` can pass a checker. Demonstrate a counterexample and explain why the parser is a better boundary.
13. Describe the failure-short-circuit guarantee and why it is not transaction rollback.
14. Demonstrate a defect caught by an interaction test even though business values could look correct.
15. Explain the difference between a successful syntax check, successful static check, successful validation and successful behavioral tests.
16. Show an actual diagnostic you repaired without suppressions; explain the root cause and the fix.
17. Explain why optimizing Python with `-O` should not remove the runtime validation.
18. Describe the parser's trust boundary, batch resource limit and why no claim of total memory safety is justified.
19. Describe how to migrate to modern type-parameter syntax while preserving behavior; state the minimum parser version and retest requirements.
20. After M12.05 only: explain the `ParamSpec` wrapper, its call contract, metadata limits and original exception behavior.

### Independent modification challenge

After the baseline passes, choose a small change in a separate working copy: add a caller-facing `is_available(record: StockRecord) -> bool` contract returning true only for positive stock, or implement an explicit optional result that distinguishes absence from a record with quantity zero. Write the contract and tests first. Keep the existing parser policy and roadmap acceptance IDs unchanged. Explain the design, predict cases, implement it without AI, run static and runtime verification, and show that the original baseline still passes. Do not change the approved curriculum file or silently expand the core requirements.

### Mastery checklist

| Criterion | Required demonstration |
|---|---|
| Contract design | Clearly state shape, value, ownership and error policies |
| Static reasoning | Explain inferred types and show actual positive/negative checker evidence |
| Explicit validation | Handle every boundary case without coercion or cast shortcuts |
| Domain modelling | Demonstrate direct construction invariants and frozen scalar state |
| Dependency inversion | Substitute independently built collaborator without editing consumer |
| Generic relationship | Preserve two or more output types and reject incompatible callable |
| Behavioral correctness | Pass shared consumer contract, actual parser cases and optional lookup tests |
| Test sensitivity | Detect the six controlled defects and restore baseline |
| Independent competence | Defend source and modify one small behavior without AI |
| Evidence and limitations | Submit reproducible actual evidence; accurately mark blocked/deferred requirements |

Treat any failed criterion as a remediation task. A missing checker cannot be replaced by runtime output. TYP-07 remains deferred as documented until the decorator revisit. The project's authoring status, your implementation status, your acceptance status and your mastery status are four separate facts.

## 15. Downstream reuse and handoff

This project consolidates all eleven Module 11 theory lessons, but it does not redesign the remaining module support files or claim upstream completion. Use the error vocabulary, parser boundary, typed contracts, tests and consumer separation as conceptual building blocks for the stage's `06-reusable-python-validation-library/` (`contracts.py`, `validators.py`, `errors.py` and tests). Re-evaluate the policy for the later project's domain and risk review rather than copying inventory assumptions unchanged. Packaging and publication remain in M22; the typed wrapper revisit belongs after M12.05. More advanced schema validation, dependency injection, service architecture and deployment belong in their respective modules.

The next curricular file, `Projects/README.md`, is the project index and reproducibility entry point. It will describe prerequisites, acceptance IDs, synthetic fixtures and evidence location. For now, complete this brief in your local workspace and retain honest records. Do not proceed to another module merely because the project brief exists.
