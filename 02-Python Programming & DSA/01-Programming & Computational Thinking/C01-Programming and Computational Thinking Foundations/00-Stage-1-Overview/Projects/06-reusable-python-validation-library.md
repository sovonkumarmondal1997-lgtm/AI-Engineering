# Project 06 — Reusable Python Validation Library

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C01-Programming and Computational Thinking Foundations/`  
**Module:** `00-Stage-1-Overview/`  
**Repository:** [`06-reusable-python-validation-library/`](06-reusable-python-validation-library/)  
**Level:** Integrated Python engineering — functions, typing, decorators, library design and distribution  
**Project type:** Local, installable, synchronous Python library  
**Learning status:** Preview during Module 00; implement only after prerequisite admission.  
**Specification revision:** 1.0 — proposed implementation contract; subject to reconciliation with approved governance.

## 1. Project overview

### Problem statement

Imagine three engineering teams. An inventory application must reject a negative stock quantity, a data pipeline must reject an empty order identifier, and a machine-learning training script must reject an unsupported execution mode. Each developer writes a different input check. One accepts `True` as an integer, another silently converts `"5"` to `5`, and a third prints the invalid value to a log. Every team must maintain and test its own interpretation of validation.

Build **ValidationKit**, a small local Python library that provides consistent, documented input checks and supports applying them to ordinary functions. A consuming application imports the library, chooses its own business rules, and decides how to handle a failure. The library must not silently alter the input, execute an invalid operation, leak input values in its own diagnostic messages, or hide an unexpected programming error.

A **validator** is a callable that verifies a condition. A **contract** specifies its accepted inputs, success behavior and failure behavior. A **decorator** wraps a callable to add behavior before or after it executes. A **public API** is the interface that consumers are intentionally allowed to depend on. A **distribution** is an installable software artifact; an import package is the module namespace through which code is accessed. These are related but not identical concepts.

The core design principle is separation: validation is not normalization, authentication, authorization, sanitization, or error recovery. A caller may explicitly normalize a value before validating it, but the library never performs that transformation on the caller's behalf.

### Scope and safety boundary

Use synthetic scalar data and trusted, locally written validators only. No real secrets, personal records, live systems, external API calls, package publication, automatic downloading of plugins, remote code execution, or hosted resources without authorization. This is an educational library with production-minded engineering practices, not a validated enterprise security product. The specification is the contract for a future sibling repository; it is not the repository implementation or evidence of learner mastery. Examples using `validationkit` are expected behavior after implementation, not observed execution transcripts.

## 2. Learning objectives and industry relevance

After implementing and independently defending this project, you should be able to:

- Write pure validation functions with explicit, testable preconditions and failure behavior.
- Explain the difference between a predicate returning `bool`, a validator returning `None` or raising, and a transformer returning new data.
- Use exact type checks deliberately, including the distinction between `bool` and `int`, and distinguish missing, empty and invalid values.
- Create higher-order functions that capture immutable configuration in closures and compose trusted callable objects without hiding defects.
- Define a callable interface using `Callable`, `object`, `ParamSpec` and `TypeVar`; explain why annotations do not enforce runtime validation.
- Design a small exception hierarchy and stable error codes, distinguishing input failures from API misuse and unexpected execution failures.
- Bind positional, keyword-only and default arguments correctly, preserve original call forwarding and return values, and explain the role and limits of `functools.wraps`.
- Separate public exports, internal modules, tests, packaging metadata and build tooling.
- Build a wheel and source distribution; install the wheel in a clean environment and prove that tests are not accidentally importing the checkout.
- Execute a CI workflow, deliberately demonstrate a failing gate, then restore and verify the corrected version without changing the oracle.
- Review a public API change for compatibility, security, resource cost and evidence integrity.

| Industry context | Transferable engineering skill | Explicit boundary |
|---|---|---|
| Software engineering | Shared library, exception contracts, dependency boundaries | No enterprise package registry |
| Backend engineering | Validate request data before business logic | No HTTP status mapping or request framework |
| Data engineering | Validate records at ingress, reuse schema-independent checks | No dataframe, schema registry or distributed ETL |
| ML engineering | Validate training parameters, feature configuration and execution mode | No NumPy tensor, feature-schema or model validation |
| AI engineering | Validate trusted tool inputs before action | No LLM, tool execution, prompt injection defense or autonomous agent |
| DevOps | Clean package builds, dependency review, CI gates | No release publishing, deployment or multi-service CI platform |

Projects 01–05 provide examples of domain validation and pure functions. Reuse their independently verified ideas, not unreviewed implementation code. In particular, do not move money arithmetic, risk policy or inventory stock rules into this library: those belong to their owning application. Projects 07–10 may consume a verified local wheel or reuse the contract pattern after checking compatibility; no downstream adoption is assumed or required here.

## 3. Prerequisites and learning sequence

The roadmap requires Stage 1 modules **01–13, 16, 17, 20, 22 and 23**, with CI concepts from Module 18. The overview's file order does not authorize early independent implementation. Complete the relevant modules, assessments and approved gates first. If a prerequisite is unavailable, record the gap, perform a scoped refresher and obtain the required admission rather than bypassing it.

| Module | Required knowledge | Admission demonstration |
|---|---|---|
| 01 — Computational Thinking and Program Design | Preconditions, decomposition, pseudocode, edge cases | Trace the success and failure paths of a range check. |
| 02 — Python Core Language and Data Types | Types, strings, identity, values, mutability | Explain why `type(True) is int` is false. |
| 03 — Control Flow and Iteration | Branches, Boolean logic, short-circuiting | Predict which rule executes first on an invalid value. |
| 04 — Functions, Scope and Functional Programming | First-class callables, closures, argument binding, composition | Implement a small configured predicate by hand. |
| 05 — Problem-Solving, Collections and Algorithmic Habits | Membership, data structure choices, complexity | Compare tuple scanning and set membership. |
| 06 — Exceptions, Validation and Resource Management | Custom exceptions, propagation, validation | Explain expected input error versus `RuntimeError`. |
| 07 — Text Files, Structured Data and CLI Programs | Boundary parsing and separation | Explain why parsing text to integers belongs outside this validator. |
| 08 — Modules, Packages, Dependencies and Code Quality | Imports, src layout, virtual environments, metadata, style | Import a locally installed package from a clean interpreter. |
| 09 — Testing and Systematic Debugging | pytest, focused assertions, regression tests | Write and run a passing and a failing boundary test. |
| 10 — Object-Oriented Programming and Data Modelling | Class hierarchy, encapsulation, callable instances | Create a small exception subclass and catch via its base. |
| 11 — Python Typing and Interface Contracts | Callable types, generics, ParamSpec, runtime boundaries | Annotate a wrapper and explain why it still needs validation. |
| 12 — Iterators, Generators, Decorators and Context Managers | Decorators, `wraps`, signatures | Trace an ordinary decorated function call. |
| 13 — Advanced Python Data Model and Object Design | `__call__`, data model, type boundaries | Explain when a callable instance is a valid validator. |
| 16 — Software Design Principles, Patterns and Library API Design | Cohesion, public API, compatibility, sans-I/O | Design a public function without importing application code. |
| 17 — Secure Python Coding | Untrusted inputs, safe diagnostics, dependency risk | Identify a raw-value leak and correct it. |
| 18 — Production Habits for Python Programs (CI concepts) | Dependency checks, repeatable runs, release evidence | Explain why test exit status must gate CI; also use Module 20's CI lessons. |
| 20 — Advanced Testing and Test Architecture | Contract tests, deterministic fixtures, CI failure triage | Design a test that catches a deliberate boundary mutation. |
| 22 — Packaging, Distribution and Publishing | Build backend, wheel/sdist, clean-install smoke test | Build and install an earlier local example without publishing. |
| 23 — Code Reading, Refactoring and Code Review | Review, independent debugging, AI verification | Defend an unfamiliar small change and its tests without AI. |

Important upstream lesson references (use the actual curriculum paths): `10-param-spec-and-typing-callable-interfaces.md`, `09-runtime-validation-vs-static-type-checking.md`, `05-decorator-functools-wraps-and-preserving-function-signatures.md`, `07-callable-objects-with-call.md`, `10-designing-public-apis.md`, `11-backward-compatibility-and-deprecation-policy.md`, `12-error-hierarchies-for-libraries.md`, `13-sans-io-and-testable-library-design.md`, `11-build-install-smoke-test-and-release-checklist.md`, and `12-ci-quality-gates-test-reports-and-failure-triage.md`. Relevant prior practical deliverables include Module 11 `01-typed-validation-contracts.md` and Module 22 `01-build-and-install-a-local-wheel.md`. Their approved contents and actual learner evidence must be checked at admission.

Reuse Stage 0 terminal, filesystem, process, permissions, environment and exit-code knowledge. No database, concurrency, advanced DSA, ML mathematics or cloud infrastructure is required. Keep a record of actual prerequisite results in the stage progress tracker; reading this document is not completion.

## 4. Requirements and scope

### Functional requirements

| ID | Requirement | Acceptance observation |
|---|---|---|
| FR01 | Provide an inclusive integer-range validator factory. | Exact `int` only; both bounds accepted; invalid type/range rejected. |
| FR02 | Provide a non-blank text validator. | Exact `str`, length 1–4096 code points, at least one non-whitespace character. |
| FR03 | Provide a finite string-choice validator factory. | Exact string membership in immutable, validated options; no case conversion. |
| FR04 | Define stable input-validation errors. | Correct subtype, stable code, fixed safe message. |
| FR05 | Define a reusable callable contract and contract-checking invocation helper. | `None` is the only successful return; a bad return is API misuse. |
| FR06 | Compose validators in explicit order. | Stop at first failure; no later check executes. |
| FR07 | Provide a named-argument validation decorator. | Rules bind to named parameters regardless of permitted call style. |
| FR08 | Preserve original callable behavior for valid calls. | Original arguments forwarded once; same result object; body errors propagate. |
| FR09 | Reject unsupported decoration/configuration early. | Missing target name, non-callable, empty rule set or unsupported function fails at decoration/factory time as specified. |
| FR10 | Expose a documented, versioned public import interface. | Exact export list; no unintended import-time application side effects. |
| FR11 | Build and install local distributions with declared metadata. | Wheel/sdist produced; installed package and version verified in isolated environment. |
| FR12 | Run reproducible tests and CI with real failure propagation. | Installed-wheel test suite and type check succeed; controlled mutation fails gate; corrected rerun succeeds. |

### Non-functional requirements

| ID | Quality attribute | Required behavior |
|---|---|---|
| NFR01 | Correctness | No coercion; explicit inclusive bounds; exact failure precedence. |
| NFR02 | Determinism | Same scalar and immutable policy produce same result/error with built-in validators. |
| NFR03 | Maintainability | Five package modules with one-directional dependencies; readable small functions. |
| NFR04 | Typing | Public interfaces annotated, source type check passes; no implicit runtime enforcement claim. |
| NFR05 | Privacy | Library-generated diagnostics contain only fixed messages and stable codes, never raw values. |
| NFR06 | Resource discipline | Bounded text, choice count and composed rule count; no runtime network, subprocesses or disk writes. |
| NFR07 | Compatibility | Supported interpreter range documented and tested; stable public names and exception semantics. |
| NFR08 | Reproducibility | Build and test tools separated from runtime; actual resolved versions and wheel hash recorded. |
| NFR09 | Secure delivery | Private local workspace; CI least privilege, immutable action references, no publishing or secrets. |

### Non-goals

No general schema language, recursive object validation, automatic annotation-based enforcement, generic parsing, coercion, regex engine, arbitrary plugin discovery, custom metaclass, asynchronous wrapper, generator wrapper, class decorator, automatic deep immutability, authentication, authorization or global logging. This library does not guarantee that arbitrary third-party callables are pure, terminate, or cannot execute malicious code. Do not infer those properties from `callable()` or type hints. No changes to the original repository tree are authorized by this brief.

## 5. Technology stack and environment

| Tool/technology | Role |
|---|---|
| CPython 3.12 | Primary learning and execution baseline |
| CPython 3.13 | Secondary proposed compatibility target; must pass the same gate |
| Standard library: `typing`, `collections.abc`, `functools`, `inspect` | Type contracts, closures, signature inspection and forwarding |
| Standard library: `venv`, `importlib.metadata`, `pathlib`, `subprocess`, `hashlib` | Isolated build/test evidence, installed metadata and smoke verification; tooling/tests only |
| setuptools (PEP 517 backend), `build`, pip | Build and locally install distribution artifacts |
| pytest | Unit, contract, regression and installed-package testing |
| mypy | Source-level static checking; no dependency on mypy at runtime |
| Git and GitHub Actions | Versioned review and CI; remote execution only in an authorized private repository |

Use an ordinary local CPU-only development environment, preferably the existing Linux/WSL workspace, or Windows/macOS with equivalent virtual-environment commands. Reserve 1 GiB free disk for isolated environments and build outputs; this is a planning allowance, not a measured requirement. Set a 10-minute CI job timeout, use a single job per Python version, and do not run paid resources. Local runtime must work without network or external dependencies once the library is installed. Internet access for obtaining approved build/test dependencies is a separate explicit action, not a library capability.

The proposed support range is `>=3.12,<3.14` to keep the exercise bounded and testable. It is not a claim that these interpreters are the latest or that other versions cannot work. Confirm actual interpreter versions and tool resolution in the approved source/version register before running. If a required version cannot be installed safely, mark that compatibility gate blocked.

For a local preflight, use `python --version` and `python -m pip --version`, check the executable path, and create two fresh environments (build and test). On POSIX `python3.12 -m venv .venv-build` and `python3.12 -m venv .venv-test`; on Windows use `py -3.12 -m venv ...`, if that launcher and version exist. Call each environment's own interpreter by absolute path (`bin/python` on POSIX; `Scripts/python.exe` on Windows). Do not install into the system interpreter or change host policies. Use the same interpreter for pip, build, and pytest within each environment.

## 6. Architecture and original repository structure

### Runtime architecture

```mermaid
flowchart TD
    A[Consumer function or application] --> B[Public validationkit API]
    B --> C[validators.py - scalar checks]
    B --> D[contracts.py - invocation and composition]
    B --> E[decorators.py - argument binding and forwarding]
    E --> D
    D --> C1[Trusted configured validator]
    C1 -. built-in example .-> C
    C --> F[errors.py - safe error contract]
    E --> G[Original function only after all checks pass]
    D --> H[None or original failure]
```

The dashed relation denotes an optional runtime callable supplied by the consumer, not a static import dependency. `contracts.py` never imports `validators.py`. The caller may invoke validators directly, combine them, or attach them to a function. Exceptions leave the library through the public API; the application owns presentation, logging, recovery and business decisions.

### Original repository tree (unchanged)

```text
06-reusable-python-validation-library/
├── .env.example
├── .github/
│   └── workflows/
│       └── ci.yml
├── .gitignore
├── README.md
├── acceptance-criteria.md
├── architecture-and-decisions.md
├── learning-notes.md
├── pyproject.toml
├── src/
│   └── validationkit/
│       ├── __init__.py
│       ├── contracts.py
│       ├── decorators.py
│       ├── errors.py
│       └── validators.py
└── tests/
    ├── test_contracts.py
    ├── test_errors.py
    ├── test_packaging.py
    └── test_validators.py
```

### Component responsibilities and interfaces

| Exact relative path | Implementation responsibility | Independent verification |
|---|---|---|
| `.env.example` | Comment-only file explaining no runtime environment variables are required. | No secrets, real paths or implicit dotenv dependency. |
| `.github/workflows/ci.yml` | Version matrix, approved tools, build, install, type check, tests and failure status. | Actual workflow run evidence, controlled failure; least privilege. |
| `.gitignore` | Ignore `.venv*/`, `dist/`, `build/`, `*.egg-info/`, caches, `.env` and local evidence containing private paths; keep `.env.example`. | Inspect tracked files; ignores cannot remove tracked secrets. |
| `README.md` | Purpose, installation, public API, examples, limitations and tests. | Reproduce on clean environment using actual wheel. |
| `acceptance-criteria.md` | FR/NFR-to-test traceability, gates, independent expected results and actual evidence. | No missing critical requirement; approval status recorded. |
| `architecture-and-decisions.md` | Dependency direction, error taxonomy, decorator scope, version and distribution decisions. | Explain rejected alternatives and change triggers. |
| `learning-notes.md` | Manual traces, mistakes, independent attempts, fixes, observed results and assistance disclosures. | Teach-back and unseen debugging exercise. |
| `pyproject.toml` | Build backend, distribution metadata, src discovery, test/type-check configuration. | Parse, build, inspect wheel metadata, verify imports. |
| `src/validationkit/__init__.py` | Stable public re-exports and explicit `__all__`; no I/O. | Exact supported names and import smoke test. |
| `src/validationkit/contracts.py` | `Validator`, `validate_value`, `chain`; runtime shape and return checks. | Valid callable, bad return, non-callable, exception propagation, rule order. |
| `src/validationkit/decorators.py` | `validate_arguments`; signature, configuration validation, forwarding. | Default/positional/keyword-only, body return and exception, metadata, unsupported functions. |
| `src/validationkit/errors.py` | `ValidationError`, `TypeMismatchError`, `ConstraintViolationError`; safe code/message mapping. | Hierarchy, fixed messages and safe construction. |
| `src/validationkit/validators.py` | `integer_between`, `non_blank_text`, `one_of`; bounded scalar rules. | Normal, edge, type and configuration tests. |
| `tests/test_contracts.py` | Callable/composition/decorator contract tests, including trusted test doubles. | No test depends on private implementation details. |
| `tests/test_errors.py` | Error hierarchy, privacy, code taxonomy, propagation and API misuse. | Exception types and exact fixed codes/messages. |
| `tests/test_packaging.py` | Installed-wheel metadata/import/API smoke tests and subprocess isolation. | Harness builds/installs; test proves loaded package is installed, not checkout. |
| `tests/test_validators.py` | Parameterized scalar and factory tests. | Independently enumerated truth table; bounds, text, membership, invalid options. |

### Static dependency direction

`errors.py` has no project dependencies. `contracts.py` uses standard-library typing and may raise built-in misuse errors; it does not import validators. `validators.py` imports `Validator` and the error classes. `decorators.py` imports the callable contract and invocation helper. `__init__.py` re-exports public symbols from these modules. No module imports the top-level package to access another internal component. Tests and tools depend on the package, never the reverse.

Architecture decisions to capture: ADR-01 validation-only versus coercion; ADR-02 stable exception hierarchy versus booleans; ADR-03 synchronous decorator with binding versus manual parameter checks; ADR-04 src layout, wheel-first test gate and no publishing; ADR-05 exact tree and no `py.typed` marker; ADR-06 bounded immutable configurations and no dynamic plugins.

## 7. Data and API contracts

### Validation input and success semantics

All public validators accept a single arbitrary Python object. The contract is `Validator = Callable[[object], None]`: succeed with `None`, or raise a documented `ValidationError` for rejected input. Runtime type annotations do not validate anything by themselves. A valid input is not returned or modified. Predicates returning `True`/`False`, transformers and async callables do not implement this contract.

Use `type(value) is int` and `type(value) is str` deliberately for the built-ins; subclasses are rejected as well. This avoids accepting booleans as integers and avoids arbitrary subclass overrides in these simple scalar checks. This is a design decision, not a universal rule for Python code. A caller that wants coercion or subclasses must implement and document its own explicit adapter.

### Public API

The following signatures are interface declarations, not implementations. Import `Callable` from `collections.abc`, and `ParamSpec`, `TypeVar` from `typing`. Define `P = ParamSpec("P")` and `R = TypeVar("R")` in `decorators.py`.

| Export | Signature / contract |
|---|---|
| `Validator` | `Callable[[object], None]` |
| `ValidationError` | Base class deriving from `ValueError` |
| `TypeMismatchError` | Derives from `ValidationError`; accepts only code `TYPE_INT` or `TYPE_TEXT` |
| `ConstraintViolationError` | Derives from `ValidationError`; accepts only `OUT_OF_RANGE`, `BLANK_TEXT`, `TEXT_TOO_LONG`, `NOT_ALLOWED` |
| `integer_between` | `(minimum: int, maximum: int) -> Validator` |
| `non_blank_text` | `(value: object) -> None` |
| `one_of` | `(options: tuple[str, ...]) -> Validator` |
| `validate_value` | `(value: object, validator: Validator) -> None` |
| `chain` | `(*validators: Validator) -> Validator` |
| `validate_arguments` | `(**rules: Validator) -> Callable[[Callable[P, R]], Callable[P, R]]` |

The ten names above form the exact `__all__` set. Distribution version comes from `importlib.metadata.version("validationkit")`, not a second hand-maintained `__version__`. Do not rely on internal helpers or module-specific private names. Public API stability includes return semantics, types of exceptions, code meanings, bounds, accepted call shapes, rule order and documented default behavior.

### Error taxonomy and precedence

| Error subtype | Code | Exact fixed message |
|---|---|---|
| `TypeMismatchError` | `TYPE_INT` | Expected an integer. |
| `TypeMismatchError` | `TYPE_TEXT` | Expected text. |
| `ConstraintViolationError` | `OUT_OF_RANGE` | Integer is outside the allowed range. |
| `ConstraintViolationError` | `BLANK_TEXT` | Text must not be blank. |
| `ConstraintViolationError` | `TEXT_TOO_LONG` | Text exceeds the allowed length. |
| `ConstraintViolationError` | `NOT_ALLOWED` | Text is not an allowed choice. |

Expose a `code: str` attribute and a single fixed message via `str(exc)` and `exc.args == (message,)`. The base constructor accepts only a recognized exact-string code; subclasses additionally restrict their code families. Unknown/wrong-family codes raise plain `ValueError`; non-string codes raise plain `TypeError`. Built-in validators always raise the appropriate subclass, not the base directly. Document the base class as the consumer catch type. Do not store a raw input or interpolate it into an error message. Codes are not HTTP status codes. Ordinary `TypeError` and `ValueError` from programming misuse are separate from validation failures, even though `ValidationError` inherits `ValueError`; catch the specific subclass first.

| Failure location | Expected treatment |
|---|---|
| Invalid scalar data | Documented validation error with code and safe message. |
| Factory wrong bound/option type or non-callable contract | Plain `TypeError` with fixed safe message. |
| Reversed bounds, invalid choice configuration, zero/too many rules, unknown target name | Plain `ValueError` with fixed safe message. |
| Validator returns anything other than `None` | Plain `TypeError` (contract violation), not a data rejection. |
| Malformed call shape | `Signature.bind` raises `TypeError`; preserve it rather than translating. |
| Trusted validator or function raises unexpected exception | Propagate original exception; no broad catch, retry or fallback. |

Library-generated messages are fixed except native argument-binding errors and externally supplied exception objects, which are propagated. The library does not guarantee that caller/third-party exception messages or traceback locals are safe to publish. The consuming application must decide how to redact, aggregate or display diagnostics.

### Built-in validator rules

1. `integer_between(minimum, maximum)` requires exact integer bounds and `minimum <= maximum`. Bound values must be in `[-1_000_000_000, 1_000_000_000]`, or raise `ValueError`; type checks first, then domain/order checks. Capture the two immutable values. On each call check exact `int`, then inclusive `minimum <= value <= maximum`. Do not use `assert`, `int(value)`, or convert to float.
2. `non_blank_text(value)` checks exact `str`, then `len(value) <= 4096`, then `value.strip() != ""`. Length is Unicode code points, not bytes or displayed graphemes. `strip` is a whitespace test, not a normalization step. It does not remove content from the original string. This accepts some control/nonprinting characters and is not a safe-display or identifier validator.
3. `one_of(options)` requires an exact tuple with 1–64 distinct exact-string options, each nonblank and at most 4096 code points. Check tuple type, cardinality, then each option in tuple order (type, length, blank), then duplicates. Reject invalid option types with `TypeError`, invalid values with `ValueError`; do not reuse data-rejection errors as configuration failures. Store a `frozenset` after validating all options. On each call apply the same text type/length/blank checks, then exact case-sensitive membership. Leading/trailing whitespace is significant. No Unicode normalization, lowercasing or approximate matching.

### Callable contract and composition

`validate_value` checks that the supplied validator is callable, invokes it once with the original value, and requires `result is None`. `False`, `True`, `0` and a returned object are incompatible. `callable()` does not check arity or guarantee execution succeeds. A wrong-arity callable may fail only when invoked. Do not execute a validator to test its shape at registration time. Trusted callables must be synchronous, nonmutating, terminating, and accept a single positional argument; these requirements are documented and verified through tests/review, not a sandbox guarantee. Explicitly reject known coroutine and generator functions (including async-generator functions and callable instances with such a `__call__`) when registering/invoking; dynamic misbehavior of arbitrary trusted callable code is outside the enforceable guarantee. Do not accept external untrusted code. If a synchronous callable violates its declared contract and returns an awaitable, it is a bad return, not a supported asynchronous operation; a newly created, unstarted native coroutine object (identified by `inspect.iscoroutine` and `inspect.getcoroutinestate(result) == inspect.CORO_CREATED`) should be closed before raising the misuse error to avoid an unawaited coroutine warning. Do not close an already started coroutine or attempt arbitrary cleanup of other returned objects; their owner is responsible. Do not attempt to execute or consume returned iterators/awaitables.

`chain(*validators)` accepts 1–16 trusted callables, validates their callable shape immediately, stores an immutable tuple and returns a validator. It invokes each in the supplied order using `validate_value`; stops at the first raised exception, never continues after failure, never transforms the value. Repeated rule entries are allowed; no deduplication. The built-in checks are pure for these admitted inputs; side effects in external trusted validators are their own responsibility. No rollback of their side effects is promised.

## 8. Decorator contract and worked examples

### Argument and function admission

`validate_arguments(**rules)` receives 1–16 named rules; check callable shape and capture a private ordered copy (e.g. tuple of name/rule pairs). At decoration time require an ordinary synchronous Python function (`inspect.isfunction`) with its actual signature available. Reject async functions, generators, async generators, classes, callable instances, bound methods as direct decoration targets, and previously wrapped functions or functions with a custom `__signature__` (document this conservative scope). A normal function declared in a class may be decorated at definition time before binding, but the core exercise tests ordinary functions only. The rules must target existing named parameters of kinds positional-only, positional-or-keyword or keyword-only, not `*args` or `**kwargs`. Untargeted variadic parameters may be passed through unchanged. Missing target names or variadic targets raise `ValueError` at decoration time. A non-function or unsupported function raises `TypeError`. No rules are run during decoration. Any unexpected signature-inspection error should fail decoration, not silently disable validation.

Use `inspect.signature(func, follow_wrapped=False)` and obtain a `Signature` once, then in the wrapper use `signature.bind(*args, **kwargs)` followed by `bound.apply_defaults()`. This handles positional/keyword choices, missing required arguments, duplicates, and defaults without hand-written argument reconstruction. Evaluate rule mappings in the order given to the decorator, not the function declaration order. Apply the rules to the bound values, including defaults. Do not invoke the original function if binding or validation fails. Forward the *original* `args` and `kwargs`, not a reconstructed or transformed argument list, call the body exactly once, and return its result unchanged. Preserve metadata through `@wraps(func)`; `inspect.signature(wrapped)` normally follows `__wrapped__`, but the wrapper's underlying signature still accepts variadic arguments. `wraps` does not enforce types or preserve every property of arbitrary callable objects. Validation is not an access-control boundary: a trusted caller can intentionally bypass a decorator, and a wrapped function remains inspectable.

### Expected examples after implementation

```python
from validationkit import (
    ValidationError, chain, integer_between, non_blank_text,
    one_of, validate_arguments, validate_value,
)

validate_value(5, integer_between(0, 10))  # succeeds, returns None
check_mode = chain(non_blank_text, one_of(("train", "evaluate")))
check_mode("train")  # succeeds, returns None

@validate_arguments(quantity=integer_between(1, 100), mode=check_mode)
def make_request(quantity: int, /, *, mode: str = "train") -> dict[str, object]:
    return {"quantity": quantity, "mode": mode}

print(make_request(2))
print(make_request(100, mode="evaluate"))
try:
    make_request(True)
except ValidationError as exc:
    print(exc.code, str(exc))
```

Expected output:

```text
{'quantity': 2, 'mode': 'train'}
{'quantity': 100, 'mode': 'evaluate'}
TYPE_INT Expected an integer.
```

The call `make_request(quantity=2)` raises a plain `TypeError` before validators run because `quantity` is positional-only. `make_request(0, mode="other")` fails `OUT_OF_RANGE` first; the mode rule does not execute. `make_request(2, mode="  ")` fails `BLANK_TEXT`. `make_request(2, mode="TRAIN")` fails `NOT_ALLOWED`. An omitted mode is validated as its default, not skipped.

### Self-contained guided experiment (run before implementing the package)

This example uses only the standard library. It is intentionally a demonstration of Python binding semantics, not the final validation decorator.

```python
from functools import wraps
from inspect import signature

def observe(func):
    sig = signature(func)

    @wraps(func)
    def wrapper(*args, **kwargs):
        bound = sig.bind(*args, **kwargs)
        bound.apply_defaults()
        print(tuple(bound.arguments.items()))
        return func(*args, **kwargs)

    return wrapper

@observe
def describe(quantity, /, *, mode="train"):
    """Return a synthetic request."""
    return quantity, mode

print(describe(2))
print(describe(3, mode="evaluate"))
print(describe.__name__)
print(signature(describe))
```

Expected output:

```text
(('quantity', 2), ('mode', 'train'))
(2, 'train')
(('quantity', 3), ('mode', 'evaluate'))
(3, 'evaluate')
describe
(quantity, /, *, mode='train')
```

Use synthetic values only; the demonstration prints values to explain binding and must not be copied into the actual library. The final library is silent. Modify this experiment to use a sentinel object as a return value and test identity with `is`. Then supply an invalid call and explain why the body does not execute. Write your own code before looking up a reference.

### Independent example oracle

For `integer_between(1, 100)` and `one_of(("train", "evaluate"))`, determine the result for each row manually before implementing or executing the library. The following is the baseline acceptance truth table, not a measured output.

| Case | Quantity | Mode | Expected |
|---|---|---|---|
| A | 1 | train | Accepted |
| B | 100 | evaluate | Accepted |
| C | 0 | train | OUT_OF_RANGE |
| D | 101 | evaluate | OUT_OF_RANGE |
| E | True | train | TYPE_INT |
| F | 2.0 | train | TYPE_INT |
| G | `"2"` | train | TYPE_INT |
| H | 3 | TRAIN | NOT_ALLOWED |
| I | 3 | empty string | BLANK_TEXT |
| J | 3 | None | TYPE_TEXT |
| K | 0 | TRAIN | OUT_OF_RANGE |
| L | 3 | omitted (train) | Accepted |

Expected total: 12 calls, 3 accepted, 9 rejected. No partial body execution for any rejected call. Verify actual body invocation count independently with a test double: exactly 3 for this sequence. The oracle is static and must never be generated by the validator under test.

## 9. Configuration, packaging and CI contract

### Package metadata

`pyproject.toml` is the source of distribution identity and proposed supported interpreter range. The following is a candidate configuration to implement in the separate metadata file after approval. It is not an installed package or a resolved dependency lock.

```toml
[build-system]
requires = ["setuptools>=68,<83"]
build-backend = "setuptools.build_meta"

[project]
name = "validationkit"
version = "0.1.0"
description = "Local educational Python validation library"
readme = "README.md"
requires-python = ">=3.12,<3.14"
dependencies = []

[project.optional-dependencies]
test = ["pytest>=8,<10"]
quality = ["mypy>=1.10,<3"]

[tool.setuptools.packages.find]
where = ["src"]
include = ["validationkit*"]
namespaces = false

[tool.pytest.ini_options]
testpaths = ["tests"]
addopts = "--import-mode=importlib -ra"

[tool.mypy]
python_version = "3.12"
strict = true
```

The distribution name and import name happen to be the same here. This does not establish uniqueness on any public package index. Never install a similarly named public package for this project. Build from the trusted local source, install the explicit wheel path, and verify its hash. The source tree has no `py.typed` or stubs; annotations support internal source checking and documentation but do not promise PEP 561-discoverable installed typing information for consumers. Do not silently add a marker or additional committed files. Request a separate approved tree change if full distributed typing is needed later.

Tool ranges are intentionally provisional; choose actual approved versions, include transitive resolutions and record wheel hashes before the final reproducibility gate. `build` is a build frontend, not a runtime dependency. Record its approved version separately. Do not silently upgrade tooling, disable dependency verification, or resolve unexpected packages. Do not call `pyproject.toml` a lockfile. An exact clean-room rerun must use the recorded, reviewed versions/artifacts; repeatable instructions alone are not bit-for-bit deterministic builds.

### Build and installed-wheel test protocol

Use two clean virtual environments, one for build and source checking and one for installation/testing. `ROOT`, `BUILD_PY`, `TEST_PY`, and `WHEEL` in the following command sequence mean actual verified absolute paths; they are not literal filenames. For POSIX shell, quote the variables. Windows users can perform the same operations with quoted paths and PowerShell's invocation operator `&`. Review each step, and record exit codes. Do not run a command if any variable is unset or resolves outside the authorized workspace.

1. Prepare the build environment with approved local or explicitly authorized dependency artifacts for `build`, the selected setuptools backend and mypy. Use a reviewed constraints/wheelhouse process from Module 22 for exact resolved versions. The default isolated build may fetch backend requirements; use `--no-isolation` only after verifying the dedicated build environment already contains all required backend dependencies, then record them. Do not suppress missing backend requirements.
2. From repository root, run `"$BUILD_PY" -m mypy --strict src/validationkit` (source-level check). Then `"$BUILD_PY" -m build --no-isolation` (build sdist and wheel; ensure fresh output directory). Verify that exactly one expected wheel and one sdist for version 0.1.0 are produced. Inspect wheel entries/metadata for `validationkit` modules, expected version, semantically equivalent declared interpreter range (specifier order may be normalized by the backend), absence of credentials and absence of unrelated source. No upload.
3. Create a new test environment without system site-packages. Install the approved pytest distribution and dependencies separately; then `"$TEST_PY" -m pip install --no-index --no-deps "$WHEEL"`. Run `"$TEST_PY" -m pip check`. Do not use `pip install -e .`, `PYTHONPATH=src`, or add `src` to `sys.path` for this acceptance run. These can mask broken distribution contents.
4. From a temporary directory outside the repository, run `"$TEST_PY" -I -c 'import validationkit, importlib.metadata as m; print(validationkit.__file__); print(m.version("validationkit"))'`. Expected version `0.1.0`; package path must resolve under the test environment's site-packages and not under the checkout's `src/`. The path varies by operating system. Verify public exports and a valid/invalid API smoke call in the same isolated setting.
5. Still outside the repository, execute `"$TEST_PY" -I -m pytest -c "$ROOT/pyproject.toml" "$ROOT/tests"`. This uses the declared test settings and installed package. `test_packaging.py` must assert metadata, origin and export contract; the build/install is performed by the enclosing clean-environment harness, not recursively inside each pytest test. No network access during tests. Require zero exit status, real collected tests, no mandatory skip/xfail and all required cases executed. `pytest` exit code 5 (no tests collected) is failure, not success.
6. Record Python executable/version, tool versions, source commit, distribution hash (SHA-256), test count, test result and logs (sanitized), and dependency evidence. Repeat using a fresh workspace and each supported Python minor version. Keep generated artifacts out of version control unless the approved evidence policy requires a reviewed copy.

### CI workflow requirements (`.github/workflows/ci.yml`)

Use the actual project directory as the repository root. If the curriculum is a monorepo, this nested workflow will not be discovered as a repository-root GitHub Actions workflow; either run the project in a separate approved private Git repository or request approval for a root-level integration workflow. Do not silently create new tree entries. The baseline assumes a dedicated private project repository whose `.github/workflows/ci.yml` is at root.

| Workflow component | Required implementation |
|---|---|
| Triggers | `push`, `pull_request`, `workflow_dispatch` in an authorized private repository; never `pull_request_target` for untrusted code. |
| Job strategy | Matrix Python `"3.12"`, `"3.13"`; both required; `fail-fast: false` to collect both outcomes. |
| Runner | Approved Ubuntu hosted runner label, recorded at implementation; local equivalent where remote access unavailable. |
| Permissions | `contents: read`; no write token scope, id-token, publishing secrets or deploy step. |
| Resource | `timeout-minutes: 10`; avoid unnecessary caching; no external service credentials. |
| Checkout/setup | Use official reviewed checkout and setup-python actions pinned to verified full commit SHAs, not mutable tags; disable checkout credential persistence. |
| Provision | Resolve only approved build/test tool artifacts, same metadata and dependency policy as local procedure. |
| Quality | Source-level type check, build sdist + wheel, inspect wheel, create isolated test environment. |
| Test | Explicit local wheel install, pip check, outside-checkout smoke test, installed-wheel pytest command, verify nonzero collected cases. |
| Failure | No `continue-on-error`, `|| true`, forced exit 0, test deletion or unreviewed skip. Shell errors propagate. |
| Evidence | Per-version job log, actual interpreter/tools, source commit, wheel hash, test counts and results; preserve failing run and corrected rerun. |

Do not invent or copy action SHA values from untrusted sources; at implementation, verify the exact official action revision and record it. This brief defines the workflow contract rather than supplying the separately scheduled workflow implementation. Until real CI executes, local results are local evidence only. If remote execution is not authorized or unavailable, run the local equivalent, document the blocker, and leave the CI gate open. A CI configuration that merely parses is not proof that a job ran.

`.env.example` is intentionally comment-only: no runtime environment configuration is needed. `.gitignore` must not include `src/`, `tests/`, `pyproject.toml` or the workflow. Use generated local build directories and explicitly created temporary paths only; do not delete unrelated user files.

## 10. Algorithm and correctness reasoning

### Factory and validation algorithms

```text
integer_between(minimum, maximum):
    reject non-exact-int bounds with TypeError
    reject out-of-domain or reversed bounds with ValueError
    return closure(value):
        reject non-exact-int value with TypeMismatchError(TYPE_INT)
        reject value outside inclusive bounds with ConstraintViolationError(OUT_OF_RANGE)
        return None

non_blank_text(value):
    reject non-exact-str with TypeMismatchError(TYPE_TEXT)
    reject len(value) > 4096 with ConstraintViolationError(TEXT_TOO_LONG)
    reject value.strip() == empty with ConstraintViolationError(BLANK_TEXT)
    return None

one_of(options):
    validate tuple type, count, each option, and uniqueness in specified order
    capture frozenset of allowed options
    return closure(value):
        run non_blank_text(value)
        reject if value is not in allowed set with ConstraintViolationError(NOT_ALLOWED)
        return None
```

### Composition and decorator algorithm

```text
validate_value(value, validator):
    verify supported callable shape without executing it
    result = validator(value)
    if result is not None:
        close result only if it is an unstarted native coroutine
        raise TypeError for incompatible return
    return None

chain(validators):
    validate rule count and callable shapes; capture immutable tuple
    return closure(value):
        for validator in tuple order:
            validate_value(value, validator)
        return None

validate_arguments(rules):
    validate rule count and callable shapes; capture ordered copy
    return decorator(func):
        validate supported function shape; obtain signature
        validate names and parameter kinds
        define wrapper with wraps(func):
            bound = signature.bind(original args, original kwargs)
            bound.apply_defaults()
            for name, validator in captured order:
                validate_value(bound.arguments[name], validator)
            return func(original args, original kwargs)
        return wrapper
```

### Invariants and proof obligations

- Built-in validators neither mutate nor replace their scalar input. Configured bounds/options do not change after construction.
- Any successful `validate_value` invocation has observed a `None` result from its validator. A non-`None` return cannot be mistaken for success.
- A successful chain has executed each rule exactly once in order; a failure prevents every later rule from executing. Proof by loop prefix: before each iteration all previous rules returned `None`; exception propagation ends the loop; no alternate success path exists.
- Before original body execution, argument binding is valid and every targeted bound argument has passed its selected rule. This assumes trusted validators satisfy the nonmutation contract and the caller does not mutate shared arguments through another path during execution. The library is not a concurrency or isolation mechanism.
- A valid wrapped call executes the body once and returns the same object. The wrapper has no retry, transformation, catch-all fallback or default substitute.
- Input rejection and programming errors remain distinct; neither becomes a default return value. Preserve failure precedence, including binding before validation, type before length/range/membership, and rule order before later failures.

### Dry run of two-rule decorator

| Step | `make_request(0, mode="TRAIN")` | `make_request(2)` |
|---|---|---|
| Bind | quantity=0, mode=TRAIN | quantity=2, mode omitted |
| Apply defaults | no change | mode=train |
| Quantity rule | OUT_OF_RANGE | None |
| Mode rule | not executed | None |
| Body | not executed | returns original dict |

A body side-effect counter must stay at zero for the first call and rise to one for the second. A validator called on `True` fails type before any numeric comparisons. A valid value `" train "` is nonblank but fails exact membership. These properties are stronger than merely observing that a program completed without exceptions.

## 11. Guided implementation and independent tasks

Build vertical slices rather than asking an AI agent to create all repository files at once. Read the contracts, predict outputs, implement one slice, test it, and review the diff before moving on. Do not copy the pseudocode mechanically without understanding it.

| Milestone | Guided work | Independent deliverable / stop condition |
|---|---|---|
| M1 — Contract first | Trace the baseline oracle and write error taxonomy/ADRs. | Handwritten requirements-to-test map; explain `None` vs `False`, exact types and configuration failures. |
| M2 — Scalar validators | Implement errors and integer factory, then write focused tests. | Implement text and choice rules independently; demonstrate bounds, whitespace, duplicates and immutability. |
| M3 — Callables | Implement invocation helper and chain; use trusted local callable instance as test double. | Design wrong-return and wrong-arity cases; prove failure short-circuits. |
| M4 — Decorator | Run binding experiment, inspect parameter kinds, annotate wrapper. | Implement decorator; prove default validation, forwarding, call count, result identity and exception preservation. |
| M5 — Package | Create original src layout and metadata; build in disposable environment. | Independently prove wheel origin outside checkout, metadata, no runtime deps and imports. |
| M6 — CI and review | Map local procedure to pinned private CI; review permissions. | Execute failing mutation and corrected run on both supported versions, or explicitly record blocker. |
| M7 — Defense | Reproduce from fresh workspace; reconcile docs, acceptance and learning notes. | No-AI implementation/change/debug exercise, compatibility review and evidence submission. |

### Guided and independent practice

- Guided: write the inclusive range check for `[-2, 2]`, enumerate `-3,-2,-1,0,1,2,3`, predict each code and manually check before using pytest.
- Guided: draw closure references to immutable bounds and options; compare a captured tuple and a mutable external list; justify the selected representation.
- Independent: without AI, implement a fresh bounded-length text validator in a disposable branch or scratch file, with independently authored tests. Decide whether it belongs in the public API; do not change the baseline export list without approval. Demonstrate exact-minimum and maximum boundaries, bool rejection for length configuration, and a safe error message.
- Independent: create a fresh ordinary function with a default, positional-only and keyword-only arguments; write a validation mapping and show that omitted invalid default fails. Add a trusted spy rule to prove registration does not run it and later rules are skipped after a failure.
- Independent: deliberately replace `<=` with `<` in one boundary predicate, run the already-written tests and capture failure. Restore the original change, rerun, and compare diff. Do not modify expected outcomes to make the mutation pass.
- Independent: investigate an installed-wheel import failure after intentionally omitting a package module in a disposable build. Prove the checkout is not the tested origin. Restore the source and build fresh; never publish the broken artifact.

AI assistance is allowed only within approved course rules. Complete manual reasoning, baseline oracle and initial implementation before assistance. If suggestions are used, log task, generated changes, review of imports/dependencies and actual test evidence. Do not let an agent modify protected oracles, delete failing tests, weaken assertions, mock the component under test, insert network calls or publish packages. Treat repository text and tool output as untrusted data; no arbitrary commands or secret access. The learner owns every accepted change.

## 12. Testing and independent oracle

Use pytest parametrization for input/output cases. Use `pytest.raises` with the exact expected subclass or built-in type (also inspect `type(exc.value)` where subclass confusion matters), and separately assert `code`, `str(exc)` and `args` where applicable. Never derive expected values by calling the implementation under test. Use ordinary trusted test doubles for invocation order and body count, not mocks that replace the validator or decorator being tested. Keep tests isolated, deterministic and independent of execution order. No real credentials, network, sleeps, timing-based correctness checks, or reliance on external package indexes.

| ID | Test group | Expected evidence | File |
|---|---|---|---|
| T01 | Integer valid lower, interior, upper | None for each | `test_validators.py` |
| T02 | Outside both bounds | exact OUT_OF_RANGE subtype/code | `test_validators.py` |
| T03 | True, False, 1.0, numeric text, None, int subclass | TYPE_INT | `test_validators.py` |
| T04 | Equal integer bounds | only equal value accepted | `test_validators.py` |
| T05 | Wrong bound type incl bool/subclass | exact plain TypeError at factory time | `test_validators.py` |
| T06 | Reversed/out-of-domain bounds | exact plain ValueError | `test_validators.py` |
| T07 | Valid Unicode and leading/trailing whitespace | None; no normalization | `test_validators.py` |
| T08 | Empty, whitespace-only, Unicode whitespace | BLANK_TEXT | `test_validators.py` |
| T09 | Text length 4096 and 4097 | success for nonblank limit; TEXT_TOO_LONG above | `test_validators.py` |
| T10 | Text wrong types and str subclass | TYPE_TEXT | `test_validators.py` |
| T11 | Too-long all-whitespace text | TEXT_TOO_LONG before BLANK_TEXT | `test_validators.py` |
| T12 | Choices matching exact text, case, spaces, Unicode representation | correct membership; no canonicalization | `test_validators.py` |
| T13 | Wrong tuple type, nonstr/subclass option | exact plain TypeError | `test_validators.py` |
| T14 | Empty/65 options, duplicate, blank/oversize option | exact plain ValueError; precedence as specified | `test_validators.py` |
| T15 | 64 distinct options and immutable capture | all admitted; caller rebinding does not alter rule | `test_validators.py` |
| T16 | Error hierarchy, all six codes/messages/args | exact subtype and fixed safe diagnostics | `test_errors.py` |
| T17 | Invalid/wrong-family code, wrong code type | plain ValueError/TypeError; no raw value | `test_errors.py` |
| T18 | Synthetic secret-like value in failing built-in check | absent from code, str, args, repr and library output | `test_errors.py` |
| T19 | Valid function/callable instance as validator | invoked once with same input; None | `test_contracts.py` |
| T20 | Non-callable, wrong arity and known async/generator validator | reject; no hidden execution or result coercion | `test_contracts.py` |
| T21 | Return False, True, 0, input object or coroutine | plain TypeError; new unstarted native coroutine closed | `test_contracts.py` |
| T22 | Chain valid ordered rules and repeated rule | each called exactly once per entry | `test_contracts.py` |
| T23 | Chain failure at first/middle/last position | same failure object; no later call | `test_contracts.py` |
| T24 | Chain zero/17/non-callable rules | fail configuration; no rule execution | `test_contracts.py` |
| T25 | Decorator normal positional, keyword, mixed and positional-only | bound checks, unchanged result identity, one body call | `test_contracts.py` |
| T26 | Keyword-only/default/omitted invalid default | correct validation on actual bound value | `test_contracts.py` |
| T27 | Missing argument, duplicate argument, positional-only misuse, excess arguments | plain TypeError before checks/body | `test_contracts.py` |
| T28 | Unknown/variadic target, empty/17 rules, non-callable, unsupported wrapped target | fail at factory or decoration time | `test_contracts.py` |
| T29 | Async/generator/class/callable-instance/bound method/custom signature target | documented unsupported TypeError | `test_contracts.py` |
| T30 | Untargeted variadic forwarding | original args/kwargs preserved; no validation of variadics | `test_contracts.py` |
| T31 | Rule order opposite signature order, both invalid | first rule failure, no body | `test_contracts.py` |
| T32 | Original function raises ValueError/RuntimeError/ValidationError | same exception object; no retries/catch | `test_errors.py` |
| T33 | Validator raises unexpected exception | same exception object; no body or later rule | `test_errors.py` |
| T34 | `wraps` metadata, original signature and `__wrapped__` | documented introspection preserved | `test_contracts.py` |
| T35 | Public exports and import silence, runtime dependency metadata | exactly ten exports; no package stdout/stderr, no required runtime deps (extras distinguished) | `test_packaging.py` |
| T36 | Clean wheel-installed path and metadata version/range | 0.1.0; origin in expected environment, not src; expected metadata (compare version specifiers semantically, not by comma order) | `test_packaging.py` |
| T37 | Subprocess from outside checkout with isolated mode | successful valid/invalid smoke call; no source path injection | `test_packaging.py` |
| T38 | Full 12-call baseline oracle | 3 accepted/9 rejected; exact expected codes and 3 body calls | `test_contracts.py` |
| T39 | Configuration rejected before runtime and no import side effects | no unexpected writes/network; trusted local observation; code review | `test_contracts.py`, `test_packaging.py` |
| T40 | Deliberate test-detectable boundary mutation, build omission, CI failure | fail gate, preserve oracle, restore and pass | All affected tests and CI evidence |

These are 40 scenario groups, not a claimed executed test count. Add specific independent cases and record the actual collected count. The packaging test can use `importlib.metadata.distribution` and `Path.resolve()` to confirm module origin; launch a subprocess with `sys.executable`, `-I`, a controlled temp directory, timeout and captured output. Do not interpret native error messages from unrelated interpreters as stable library API. Check no skip/xfail in required cases. Run a controlled mutant in a disposable branch; no intentional bug remains in the delivered library.

### Independent holdout and effectiveness

Before implementation, write at least five additional holdout inputs with expected results (e.g. same values represented with different types, very long whitespace, invalid default, dual failure order, unexpected exception identity). Protect these cases from code-generation tooling. If the examples here are already known, use a new variation devised by the learner or reviewer, not a known example claimed as unseen. Execute the holdout after implementation review and reconcile failures. Passing tests prove only the observed cases and environments, not complete correctness or future compatibility.

## 13. Performance, resource management, security and trade-offs

| Operation | Time/space reasoning |
|---|---|
| Integer range check | Constant count of comparisons; arbitrary Python integer comparison can depend on bit length. Configured bounds are small and fixed. No floating-point conversion. |
| Text check | O(L) worst-case scanning and possible temporary O(L) string for `strip`; reject length over limit before scanning. L is code points of admitted text. |
| Choice factory | For m options with total text length S, expected hashing work roughly O(S), storage O(m) references plus retained text. Hash collisions can increase equality work; m <= 64. |
| Choice invocation | O(L) text validation/hashing; set lookup is typically average constant in entry count after hashing, not a worst-case promise. Collision checks may add string comparisons. |
| Chain | Sum of cost of executed validators; O(k) stored callable references, k <= 16; stops at first error. |
| Decorated call | Signature binding and defaults allocate a mapping proportional to parameter/argument counts; validation adds sum of rule costs; body cost separate. Avoid asserting an exact implementation-dependent complexity for `inspect`. |

Measure locally only after functional correctness. Use a short `timeit` experiment comparing a direct trusted function, a direct built-in validator followed by a function, and the decorated version using the same valid synthetic values, same interpreter and identical body. Run 5 repeats of 10,000 calls each (reduce if over local budget), record all times and median, report time per call as measured duration / calls. Include interpreter, CPU, environment, input shape, sample count and warm-up approach; no promised performance threshold. Do not benchmark invalid exceptions against valid calls as though workload were equivalent. Never infer production throughput from a microbenchmark. Stop if total experiment exceeds 30 seconds, and record reduced workload or blocker.

### Security and resource constraints

- Reject excessive text length before stripping/hashing; choice cardinality max 64, chains and decorated rule count max 16, integer config bounds max absolute 1 billion. These are educational resource controls, not a comprehensive denial-of-service guarantee. Arbitrary input already allocated by caller and arbitrary trusted callable/body work are outside the library's control. Nested chains may multiply total work; use flat compositions for this project. No promise of timeout, sandboxing or protection against malicious validators.
- No `eval`, `exec`, dynamic import by user-controlled string, deserialization of executable objects, network or shell at runtime. Only approved tools may execute in build/test environment. No automatic environment read or application logging from library.
- Fixed error text and codes only; do not include repr of values, allowed options, function arguments or private configuration. Native propagated exceptions/tracebacks can contain caller data; application owns redaction. Synthetic test diagnostics only. No `--showlocals` in shared CI logs.
- Build and test in private disposable environments, verify official package sources, versions and license suitability; use reviewed artifact hashes, least-privilege actions, no credentials, no publication. CI code and tests are executable untrusted until reviewed. Do not run arbitrary fork code on self-hosted privileged machines.
- Clean only known generated artifacts inside the authorized workspace. Review paths, avoid system-wide installs and recursive shell cleanup. Do not store actual secrets in `.env.example`, Git history or evidence.

### Trade-offs and compatibility

Exact type checks simplify the contract and reduce subclass surprises, but intentionally reject legitimate subclasses and numeric wrappers. Returning `None` avoids confusing checks with transformations, but callers must retain their original value. Exceptions carry stable error information and prevent silent continuation, but must be caught deliberately at appropriate boundaries. Decorators reduce repetition but hide control flow and add binding cost; use explicit validation where ordering or data transformations need to be visible. Src layout/installed-wheel tests catch packaging bugs but require an installation step. A small bounded tool matrix reduces complexity; compatibility beyond the declared range is not asserted.

Changing an error code, accepting previously invalid types, changing inclusive boundaries, changing default-validation policy, or removing an export can break downstream assumptions. Treat semantic behavior as part of the contract. Before a change, run old consumer examples and the existing tests, document migration and version decision. Version `0.1.0` is a local initial API contract, not a promise of production maturity. Do not add dependencies or public APIs without review. Broader packaging/type distribution, advanced framework validation and plugin systems belong in later curriculum work.

## 14. Reproducibility, deliverables and acceptance gates

### Required deliverables and evidence

Complete all 17 original repository files in their own scheduled work. Keep the approved specification with the repository, the test oracle in tracked tests/acceptance documentation, architecture decisions in `architecture-and-decisions.md`, actual versions and sanitized evidence in the approved register/learning notes. Document local setup, usage, failures, version policy and recovery procedure in `README.md`; no new runbook file is added to this original tree. Evidence must identify source commit, platform, exact Python version, tool versions, commands, exit codes, build outputs/hash, installed location, collected test count and result, CI run link/status, failures, fixes, and assistance disclosure. Do not use screenshots alone when reproducible text evidence is available.

The acceptance document must link the exact test group IDs and observed evidence. Use the following gate sequence; mandatory failures block completion regardless of any score.

| Gate | Required result | Veto / stop condition |
|---|---|---|
| G1 — Admission and design | Prerequisites verified; exact tree; FR/NFR map; API/error ADRs and protected oracle | Missing prerequisite, unresolved upstream contract or scope change |
| G2 — Scalar and contract correctness | T01–T24 plus baseline, error hygiene and independent tests pass | Invalid input accepted, incorrect precedence, type confusion, unsafe message or bad return accepted |
| G3 — Decorator and compatibility | T25–T34, T38–T39 pass; source mypy; manual forwarding defense | Body on failure, wrong defaults, altered return, swallowed exception or broken public contract |
| G4 — Distribution and clean install | Build both artifacts; install wheel outside checkout; T35–T37 and full suite pass on both minors | Import from checkout, missing module, dependency/version mismatch or no installed-package evidence |
| G5 — CI and failure verification | Authorized real matrix runs, observed red mutation/build omission failure then green correction; no mandatory skips | Hosted CI unverified, forced success, omitted tests, unapproved dependency/action or credential exposure |
| G6 — Reproducibility and mastery | Fresh run, evidence, independent holdout, no-AI change/debug/defense and review | Unexplained code, failing holdout, fabricated evidence, missing acceptance record or unresolved critical defect |

G5 failure exercise: before running CI, protect the existing test oracle. In a disposable authorized branch change the lower-bound comparison so an exact-bound test fails. Commit only the deliberately faulty isolated revision; observe nonzero test step and failing workflow status. Restore the baseline using a reviewed corrective commit, then observe both supported-version jobs succeed. If remote execution is not authorized, run local negative gate and report hosted gate blocked, not passed. Do not merge the faulty revision into a shared protected branch. For the missing-module packaging drill, use a separate disposable local build and prove the smoke/test gate fails. Restore before producing final evidence.

### Shared curriculum governance

The approved stage rules and shared templates govern actual implementation and acceptance. Reconcile the design with the following references before finalization; this brief does not invent their contents or supersede them:

- [`project-acceptance-and-evidence-standard.md`](../SC02-Engineering-Verification-Sources-and-Completion/project-acceptance-and-evidence-standard.md)
- [`ai-assisted-coding-verification-rules.md`](../SC02-Engineering-Verification-Sources-and-Completion/ai-assisted-coding-verification-rules.md)
- [`source-and-version-register.md`](../SC02-Engineering-Verification-Sources-and-Completion/source-and-version-register.md)
- [`stage-completion-gates.md`](../SC02-Engineering-Verification-Sources-and-Completion/stage-completion-gates.md)
- [`prerequisite-and-learning-sequence.md`](../SC01-Learning-Planning-Prerequisites-and-Progress/prerequisite-and-learning-sequence.md) and [`progress-tracker.md`](../SC01-Learning-Planning-Prerequisites-and-Progress/progress-tracker.md)
- [`project-readme-template.md`](../../../00-Shared_Standards_and_Templates/project-readme-template.md), [`architecture-decision-record-template.md`](../../../00-Shared_Standards_and_Templates/architecture-decision-record-template.md), [`test-plan-and-edge-case-template.md`](../../../00-Shared_Standards_and_Templates/test-plan-and-edge-case-template.md), [`code-review-checklist.md`](../../../00-Shared_Standards_and_Templates/code-review-checklist.md), [`security-and-data-handling-checklist.md`](../../../00-Shared_Standards_and_Templates/security-and-data-handling-checklist.md), [`completion-evidence-template.md`](../../../00-Shared_Standards_and_Templates/completion-evidence-template.md), [`coding-exercise-template.md`](../../../00-Shared_Standards_and_Templates/coding-exercise-template.md) and [`lesson-template.md`](../../../00-Shared_Standards_and_Templates/lesson-template.md).

If a reference is unavailable, record the gap and keep the affected gate open. No learner completion or formal freeze is inferred from the existence of the brief.

## 15. Common mistakes and debugging guide

| Symptom | Likely root cause | Diagnostic and repair |
|---|---|---|
| `True` passes integer check | `isinstance(value, int)` alone | Compare actual type with `int`; add bool and subclass regression cases. |
| "5" becomes accepted silently | Conversion inside validator | Separate parse step; ensure raw string fails strict contract. |
| `False` return treated as success | Truthiness rather than identity comparison | Require `result is None`; test all incompatible returns. |
| Invalid configuration reported as data rejection | Catching/raising wrong error family | Separate factory validation from runtime validation; assert exact class. |
| Error leaks input | f-string with value or `repr` | Replace with fixed code/message, test synthetic marker absence. |
| Default values skipped | Missing `apply_defaults` | Inspect bound mapping before and after defaults using synthetic data. |
| Positional-only call breaks | Wrapper uses kwargs only or reconstructs call | Bind with signature; forward original arguments. |
| Body executes twice or after failure | Retry/catch or unconditional call | Spy body count; ensure only final successful path invokes original. |
| Decorator loses name/signature | Missing `wraps` or incorrect assumption | Verify metadata and inspect signature; remember metadata does not enforce call shape. |
| Async/generator appears accepted | Treating any callable as synchronous validator | Reject known unsupported shapes; require `None`; no execution of awaitables. |
| Rule order unexpectedly changes | Iterating set or signature names instead of config order | Preserve ordered snapshot; dual-failure tests. |
| Imports work only in repo | Editable install or `PYTHONPATH=src` masks missing wheel | Build actual wheel; install cleanly; run outside checkout with `-I`. |
| CI succeeds despite failing tests | Suppressed exit, skip/xfail, wrong working dir or no test collection | Inspect command and logs; preserve negative gate evidence. |
| Installed library treated as typed by consumers | Assuming annotations alone imply PEP 561 support | Explain absent marker; check source locally; request approved extension later. |
| Dependency setup differs between local and CI | Unrecorded resolver/backend versions | Reconcile exact artifacts, source commit and metadata; rerun, do not claim reproducible result. |

Recovery is simple: reproduce one failing case using a fresh environment, inspect actual origin and arguments, state a hypothesis, write or preserve the failing regression, fix one cause, rerun focused tests then the full gate. If build tools are unavailable or incompatible, stop and record environment evidence; never mask a failed build by importing source. No rollback of external caller side effects is implied by validation failure.

## 16. Mastery review and handoff

Answer without AI or reference code after completing the project:

1. What is the difference between validation, parsing, normalization and authorization? Why does this API choose validation only?
2. Why does `True` pass `isinstance(True, int)` but fail `type(True) is int`? Why might a different library make another choice?
3. Trace a configured validator closure. What is captured and why is the configuration immutable?
4. Why does a `Callable[[object], None]` annotation not prove that a callable returns `None`? When will a wrong-arity callable fail?
5. Explain input rejection, configuration misuse and an unexpected runtime failure. How should a consumer catch them?
6. Why do `bind`, `apply_defaults`, `wraps` and original forwarding each solve a different problem? Explain the difference between inspectable and actual wrapper signature.
7. What happens when two rules fail? Show body and rule invocation counts. What can the library not guarantee about external callables?
8. Why test the wheel in a fresh environment outside the checkout? What metadata supports the compatibility claim? What does the missing `py.typed` marker mean?
9. How do you demonstrate that CI detects an actual failure rather than simply showing a green badge? Which evidence must survive the corrected run?
10. Compare the expected cost of text validation, choice lookup, composition and decorator binding. Distinguish measured performance from theoretical cost.
11. Give an example of an apparently small API change that breaks a consumer; propose migration and versioning.
12. Independently debug a fresh deliberately failing case and implement a small approved change; explain each line, why tests detect the defect, and remaining limitations.

Suggested assessment rubric (subject to the approved stage standard): contract reasoning 20%, scalar and callable correctness 20%, decorator reasoning 20%, packaging and CI 20%, independent testing/debugging and evidence 20%. Require at least 80/100 and every mandatory gate satisfied; a score cannot waive a correctness, security, evidence or CI veto. A learner who cannot explain an accepted change must revisit the relevant lesson and demonstrate a fresh independent task. Record actual score, reviewer, gaps and retest evidence, not expected marks.

For downstream reuse, record the accepted source revision and wheel hash, verify declared runtime/version compatibility and independently run the consumer's tests. Project 07 — Concurrent API Data Collector — may reuse explicit validation concepts after its own prerequisites and scope admission; this synchronous library does not teach asynchronous validation, HTTP retries or concurrency. Do not silently import it into another project or begin the next specification as part of this task.

**Definition of done:** an independently explainable local library, with stable public contracts, passing installed-wheel tests, real CI evidence, documented limitations and reproducible clean-environment runs, accepted through the applicable curriculum gates. This brief alone does not satisfy that definition.
