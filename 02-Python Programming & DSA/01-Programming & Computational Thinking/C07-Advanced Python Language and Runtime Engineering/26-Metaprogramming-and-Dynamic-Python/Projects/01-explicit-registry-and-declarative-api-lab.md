# 01 — Explicit Registry and Declarative API Lab

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C07-Advanced Python Language and Runtime Engineering/`  
**Module:** `26-Metaprogramming-and-Dynamic-Python/`  
**Directory:** `Projects/`  
**Schedule:** Category 23/44; module 12/16  
**Classification:** Integrated practical engineering project  
**Target:** CPython 3.13, conventional build; standard-library application, pytest for verification  
**Suggested effort:** 8–12 hours across multiple sessions, plus prerequisite remediation and independent extension.

> This is a project specification, not a completed implementation or an answer key. All expected results, test cases and acceptance conditions below describe what your implementation must demonstrate. No learner acceptance criterion is passed until you produce and defend your own evidence.

## 1. Business problem, objective and scope

Imagine a small feature-processing service that receives a job from a model evaluation pipeline. One request asks the service to double an integer feature; another asks it to square an integer. Different clients can select a supported transform without the deployment team changing the executor for each request. At the same time, the client must not be able to choose an arbitrary Python function, modify the registry, trigger a module import, execute source code, or make the service run an unintended operation.

A naive solution may interpret an expression from configuration, use dynamic attribute lookup on a module, or ask every subclass to register itself at import time. These approaches can obscure the authority boundary and make failure behavior dependent on import order or class construction. They also create more complexity than the two-operation requirement needs. A conventional direct function call is perfectly appropriate if the application never needs runtime selection. Here, runtime selection is the actual functional requirement, so an explicitly assembled registry is a useful abstraction.

Build a small **data-transform executor** that accepts a bounded declarative job, validates it, selects exactly one developer-registered synchronous callable, and returns a validated integer result. The application must have a visible composition root and an injected independent registry snapshot. Demonstrate that the selection mechanism can be extended without changing the parser or execution algorithm. Compare it experimentally with automatic registration and more advanced Python mechanisms, but retain the simplest satisfactory implementation as the default.

### 1.1 Learning outcomes

By the end, you should independently be able to:

- Translate a business requirement into functional, non-functional, interface and failure contracts.
- Define a constrained declarative vocabulary and distinguish data parsing from code execution.
- Use ordinary functions, a frozen dataclass, typed callable contracts, `inspect.signature`, and a mapping-based explicit registry appropriately.
- Enforce registration, lookup, duplicate and publication policies, and explain shallow read-only behavior versus deep immutability.
- Separate input decoding, structural validation, semantic validation, trusted operation selection and result validation.
- Design tests that establish rejection, no unintended handler invocation, deterministic outputs, and isolated registry ownership.
- Compare decorator, subclass-hook, factory, dynamic class and metaclass alternatives without turning the production path into a metaprogramming demonstration.
- Review and defend a design using actual execution evidence, an architecture decision record (ADR), an independent change and a deliberate defect experiment.

### 1.2 In scope and out of scope

| Required baseline | Not required in this project |
|---|---|
| One synchronous job, two pure integer operations | Multi-step workflows, asynchronous execution, concurrent registry mutation |
| Local Python library with a composition root and bytes-to-result API | HTTP server, UI, database, message broker, authentication service |
| Exact structured JSON schema and bounded input | Custom grammar engine, AST evaluator, general-purpose interpreter |
| Trusted developer-authored functions | Loading third-party plugins or importing modules from user data |
| Independent registry snapshots | Hot reloading, distributed plugin discovery, lifecycle orchestration |
| Unit, integration, security, compatibility tests | GPU, ML libraries, deployment infrastructure or paid services |

The project is a **single-operation executor**, not the multi-step versioned mini-DSL from Lesson 26.10 and not the model-evaluation metric runner from Lesson 26.11. Those lessons supply engineering techniques, not replacement project requirements. Do not add sequence fields or version fields to the baseline schema. Do not introduce an optional extension until the original baseline passes all tests. If future product requirements justify a sequence, use a separately documented contract, a bounded number of steps, full pre-execution validation and a defined failure/rollback policy; it is not part of this assignment.

## 2. Prerequisites and readiness gate

Required knowledge: Lessons 26.01–26.11; Modules 10–11 (objects and interface contracts), 13 (attribute semantics), 16 (plugin architecture), 17 (secure input validation), and 09 (tests). Reuse Module 24's compatibility approach, Module 23's code review, and Module 19's synchronization reasoning when discussing future extensions. Do not reimplement prior lessons.

| Diagnostic (complete without AI) | Owner | Minimum evidence before starting |
|---|---|---|
| Store two function references in a dictionary and select one without calling the other. | 04, 05, 26.11 | Trace a valid lookup and an unknown key. |
| Explain a callable, class, instance, bound method and factory. | 10–11, 13, 26.01 | Identify what `signature(...).bind(0)` checks and does not check. |
| Create two independent mappings and explain why a read-only view can change if its backing mapping changes. | 26.05, 26.11 | Predict live view versus copied snapshot behavior. |
| Validate the difference between `True`, `1`, `1.0` and `"1"`. | 02, 17, 26.09 | State why `isinstance(True, int)` is insufficient. |
| Explain registration at decorator application, subclass construction and metaclass construction. | 26.03–07 | Draw a small lifecycle trace. |
| Distinguish parsing, validation, authorization, dispatch and execution. | 26.08–10 | Draw trust boundaries and explain why `eval` is not a parser. |
| Write a positive test, negative test and a spy recording calls. | 09, 23 | Assert both an error and zero handler calls. |

If a diagnostic fails, revisit the owning lesson, repeat the exercise without copying a solution, and record the result in `evidence/readiness.md`. The existence of completed curriculum files is not proof that you have mastered them. Record any dependency you cannot verify instead of claiming readiness.

## 3. Environment, tools and reproducibility

Use a fresh local practice directory, separate from the curriculum tree. Use your own maintained CPython 3.13 interpreter. Application dependencies are standard library only: `dataclasses`, `inspect`, `json`, `types.MappingProxyType`, and `typing` (as needed). Use pytest as a development/test dependency; optional static checking may use a tool you already studied in Module 11. No network access is needed at runtime, no secrets or credentials, and no cloud resources.

```bash
python --version
python -m venv .venv
```

Activate the environment using the appropriate command for your operating system:

```bash
# Linux/macOS (Bash or compatible shell)
source .venv/bin/activate
```

```powershell
# Windows PowerShell; if local activation is not allowed, use .venv\Scripts\python.exe directly
.venv\Scripts\Activate.ps1
```

Use the approved package index or a pre-provisioned environment. Choose a pytest release that supports your actual Python version, record the exact installed version and lock the resolved development dependencies using your Module 15/20 workflow. Do not install packages suggested by untrusted configuration. If pytest cannot be provisioned, mark pytest verification blocked; an equivalent `unittest` diagnostic can help investigate but is not a silent replacement for the required test suite.

```bash
python -m pip install pytest
python -m pytest --version
python -m pip check
```

The install command is a bootstrap step, not a reproducible lock. Record the resolved test dependencies before reporting reproducibility; reinstall from that reviewed record in a clean environment for the final run. Avoid capturing private package index URLs, tokens or full environment dumps in evidence. A sanitized fingerprint can be collected with the following standalone diagnostic:

```python
import platform
import sys
import sysconfig
from importlib.metadata import PackageNotFoundError, version

try:
    pytest_version = version("pytest")
except PackageNotFoundError:
    pytest_version = "not installed"
print({
    "implementation": sys.implementation.name,
    "python": platform.python_version(),
    "os": platform.system(),
    "architecture": platform.machine(),
    "debug_build": sysconfig.get_config_var("Py_DEBUG"),
    "free_threaded_build": sysconfig.get_config_var("Py_GIL_DISABLED"),
    "pytest": pytest_version,
})
```

### 3.1 Supported-target policy

| Environment | Required disposition |
|---|---|
| CPython 3.13 conventional build on your local OS | Primary target; actually run all tests and record patch version/build. |
| Second CPython 3.13 OS or patch version | Optional compatibility run if available; otherwise not run. |
| CPython 3.12, 3.14 or alternative implementations | Optional separate environments only; no compatibility claim until tested. |
| Free-threaded/debug builds | Outside baseline; report separately if intentionally investigated. |

The APIs used are documented for Python 3.13. A passing suite on one machine does not establish support on other platforms or interpreter builds. Python annotations do not establish runtime types, nor does a passing static checker replace runtime validation. You do not need to install additional interpreters or spend money to finish the primary local project. Record all unavailable environments honestly.

## 4. Original domain contract

### 4.1 Request grammar

The external public operation accepts **exact `bytes`**, at most **256 bytes** inclusive, decoded using strict UTF-8. The data must be a single JSON object containing **exactly two distinct keys**, `op` and `value`, in any order. Whitespace permitted by JSON is allowed, provided the complete raw byte length stays within the cap. Duplicate keys are rejected rather than silently overwritten; neither trailing data nor comments are accepted. Do not silently trim, normalize, coerce or case-fold operation names. JSON escapes are interpreted by the JSON decoder; validate the decoded key and value, not the spelling of an escape.

```text
Job := JSON object with exactly {"op": Name, "value": Integer}
Name := nonempty ASCII Python identifier, length 1..32 characters
Integer := JSON integer token whose decoded Python type is exactly int,
           and whose value is in [-100, 100]
```

Here "ASCII Python identifier" means `name.isascii()` and `name.isidentifier()` both hold, after exact `str` type and length checks. That is a shape check, not a permission check; Python keywords and underscore-prefixed identifiers may pass it but cannot dispatch unless explicitly registered in an authorized snapshot. The baseline only publishes `double` and `square`. An identifier like `__class__` is not an instruction to access a Python attribute. It is merely an unknown mapping key and must fail without dispatch. This preserves the roadmap's identifier rule rather than inventing a different vocabulary.

The following are invalid: unknown or missing fields, nested value objects/arrays, booleans, strings used as numbers, fractional or exponent-form numbers (even `3.0` or `3e0`), nonfinite numeric constants, out-of-range integers, invalid UTF-8, a UTF-8 BOM (this project chooses strict UTF-8 text without BOM), duplicate decoded keys and trailing JSON documents. The domain has no `null`, arrays, callbacks, file paths, expressions, user-supplied function names beyond registry identifiers, or import paths.

### 4.2 Handler and result contract

| Operation | Meaning | Valid input | Expected result |
|---|---|---|---|
| `double` | Two times the integer | -100 through 100, inclusive | -200 through 200 |
| `square` | Integer multiplied by itself | -100 through 100, inclusive | 0 through 10,000 |

Every operation accepts **one positional argument** and returns an object of exact type `int` in **[-10,000, 10,000]** inclusive. This shared result envelope is intentionally broader than either operation's individual mathematical range. Correctness tests must verify each operation's formula, not just the envelope. No handler may perform external I/O, mutate shared state, launch work, import modules based on a request, or call an untrusted callable. Production handlers must be synchronous, deterministic and side-effect-free. Tests may use trusted spies and failure doubles to measure calls.

### 4.3 Independent expected-value table

| Input bytes (UTF-8 representation) | Expected outcome |
|---|---|
| `{"op":"double","value":3}` | 6 |
| `{"op":"square","value":-3}` | 9 |
| `{"value":0,"op":"square"}` | 0 |
| `{"op":"double","value":-100}` | -200 |
| `{"op":"double","value":100}` | 200 |
| `{"op":"square","value":-100}` | 10,000 |
| `{"op":"square","value":100}` | 10,000 |
| `{"op":"double","value":-0}` | 0 |
| `{"op":"triple","value":3}` | Unknown operation; zero handler calls |
| `{"op":"square","value":101}` | Invalid value; zero handler calls |
| `{"op":"double","value":true}` | Invalid value; zero handler calls |
| `{"op":"double","value":3,"extra":0}` | Invalid shape; zero handler calls |
| `{"op":"square","op":"double","value":3}` | Duplicate field; zero handler calls |

Before coding, independently calculate at least eight additional outputs, including negative and boundary inputs. Store expected values in tests as literals or use an independent oracle. An oracle is a separate source of expected behavior, not the implementation under test. Do not obtain expected results by calling the same function under test.

## 5. Functional and non-functional requirements

| ID | Functional requirement | Verification |
|---|---|---|
| FR-01 | Accept exact `bytes` within cap; strict UTF-8 and strict JSON/domain policy. | Boundary, invalid encoding and decoder tests |
| FR-02 | Normalize valid data to a frozen `Job(op, value)` representation. | Parser unit tests and direct construction checks |
| FR-03 | Validate trusted callable registration identifiers and signature shape; reject duplicates and invalid registrations before mutation. | Registry tests |
| FR-04 | Publish an independent read-only mapping of trusted callables. | Two registry instances, multiple snapshots, mutation attempt |
| FR-05 | Inject only the approved snapshot into the executor; lookup by exact symbolic key, with no fallback. | Construction/lookup tests and spy |
| FR-06 | Validate all request data before invoking exactly one selected handler. | Call-count tests, invalid-request table |
| FR-07 | Implement `double` and `square` under the common contract. | Formula and boundary tests |
| FR-08 | Validate output and handle known failures using meaningful exceptions. | Wrong type, wrong range, handler failure tests |
| FR-09 | Keep extension via developer-controlled registration; parser and executor do not branch on individual supported names. | Independent extension test, diff review |
| FR-10 | Compare alternate registration mechanisms under the same contract in an isolated experiment. | Shared behavior tests and ADR |

| ID | Non-functional requirement | Acceptance signal |
|---|---|---|
| NFR-01 | Security: code/data separation, explicit approved names, no untrusted code execution or dynamic lookup. | Source review and zero-dispatch negatives |
| NFR-02 | Resource awareness: cap bytes before decode/parse; one bounded arithmetic operation. | 256/257-byte tests and code review |
| NFR-03 | Reliability: deterministic result/error categories, no silent defaults, no partial registration. | Repeated runs and failure injection |
| NFR-04 | Maintainability: small modules, visible dependencies, no global mutable registry. | Dependency diagram and independent instances |
| NFR-05 | Testability: injection and explicit boundaries; compare behavior, not mere line coverage. | Unit/integration suite and mutation check |
| NFR-06 | Portability: Python 3.13 target, record interpreter and dependency facts; no unverified support promises. | Environment and compatibility evidence |
| NFR-07 | Privacy: sanitized error messages, no raw request logging or traceback disclosure to callers. | Error-message tests and review |
| NFR-08 | Cost: local CPU-only synthetic inputs, no services, bounded test workload. | Reproduction commands and resource notes |

These are proposed engineering contracts for this assignment, not a production SLA. No arbitrary latency target, throughput guarantee or exact memory ceiling is implied. A byte cap is not proof against every parser or runtime resource-exhaustion condition. If you later expose this library to a network, enforce transport limits before buffering, authentication and authorization, rate limits, request deadlines, observability, and isolation appropriate to that service. Those are future architecture concerns, not an excuse to expand the current lab.

## 6. Architecture and trust model

### 6.1 Logical component diagram

```text
TRUSTED STARTUP (developer/application owner)
  handlers.py: double, square (trusted code)
        |
        v
  composition root --> Registry.register(name, fn)
                               |
                               v
                        independent snapshot
                               |
                               | dependency injection
                               v
UNTRUSTED REQUEST        executor.py
  raw bytes                 ^          |
      |                     |          | exact lookup (no fallback)
      v                     |          v
  parser.py --> Job ------->+       trusted handler (one call)
      |                                |
      | validation errors              v
      +-------------------------- result contract
                                       |
                                  int or error
```

The snapshot is published only after startup validation succeeds. Do not publish a partially built registry on failed registration. Requests cannot call `register`, pass a callable, change membership or pick a different registry instance. A registry snapshot belongs to the application composition root, not to an external caller. The executor's input interface and the registry's trusted construction interface are distinct trust boundaries.

**Authorization scope:** for this local baseline, the two published operations are permitted for the assumed authorized local caller. A request can select only a key present in the approved injected snapshot. A name that is syntactically valid but not published is not authorized through this interface. Registry membership is an operation allowlist, not identity authentication or per-user authorization. If you add per-principal permissions later, inject a separate trusted policy; never accept permissions or a registry from request data. Verify the absence of fallback behavior even if an operation exists in another registry or as an attribute in the process.

### 6.2 Proposed workspace

Create this implementation workspace outside the curriculum directory. These are **suggested implementation files**, not modifications to the approved learning-file inventory. Only this Markdown project brief is the current scheduled deliverable.

```text
explicit-registry-lab/
├── transform_lab/
│   ├── __init__.py
│   ├── domain.py
│   ├── errors.py
│   ├── parser.py
│   ├── registry.py
│   ├── handlers.py
│   ├── executor.py
│   └── composition.py
├── tests/
│   ├── test_domain.py
│   ├── test_parser.py
│   ├── test_registry.py
│   ├── test_handlers.py
│   ├── test_executor.py
│   ├── test_integration.py
│   └── test_alternatives.py
├── experiments/
│   └── alternatives.py
├── evidence/
│   ├── readiness.md
│   ├── environment.md
│   ├── expected-results.md
│   ├── test-results.txt
│   ├── mutation-evidence.md
│   ├── compatibility.md
│   ├── review.md
│   └── independent-extension.md
├── requirements-dev.txt
├── architecture-and-decisions.md
└── README.md
```

`errors.py`, `composition.py`, the package wrapper and evidence subdivisions are proposed organizational conveniences. They do not mandate a specific packaging tool. Use the original workspace roles even if you choose an equivalent minimal layout. The workspace `README.md` is your application documentation, not the curriculum's forthcoming `Projects/README.md`.

| Component | Responsibility | Must not depend on |
|---|---|---|
| `domain.py` | Job representation and reusable name/value invariants | Registry state, JSON parsing, handlers |
| `errors.py` | Public error categories and stable safe messages | Request data or application composition |
| `parser.py` | Raw bytes to validated Job; duplicate and numeric policies | Handler code or operation dispatch |
| `registry.py` | Trusted registration, validation, publication | Raw request parsing or business math |
| `handlers.py` | Pure arithmetic | JSON, registry or executor |
| `executor.py` | Validate Job, select handler, enforce result/failure contract; expose bytes-to-result façade | Concrete handler implementations or mutable registry builder |
| `composition.py` | Assemble approved dependencies and expose configured application | User-supplied registration specifications |
| `experiments/alternatives.py` | Isolated comparative implementations | Default application execution path |

The preferred dependency direction is toward domain/interface contracts. The composition root can depend on concrete implementations; business handlers do not depend on it. Avoid import cycles. Importing the package must not automatically build or mutate a process-wide registry. A caller explicitly asks the composition root to assemble an application.

## 7. API, invariants and failure contract

### 7.1 Interfaces to implement

The following are interface requirements, not starter implementations. Choose consistent names or document a mapping if you use equivalent interfaces.

| API | Input | Output / obligation |
|---|---|---|
| `Job` | `op: str`, `value: int` | Frozen dataclass; enforce domain invariants at construction or revalidate before use. |
| `parse_job(raw: bytes) -> Job` | Raw request | Valid normalized Job or controlled request error; no handler invocation. |
| `Registry.register(name, handler) -> None` | Trusted identifier and callable | Add once, validate before changing state; duplicate/invalid fails. |
| `Registry.snapshot()` | Trusted builder | Independent `Mapping[str, Callable[[int], int]]`, read-only via proxy. |
| `double(value: int) -> int` / `square(value: int) -> int` | Valid bounded integer from executor | Mathematical result; pure and synchronous. |
| `execute(job: Job, handlers: Mapping[...]) -> int` | Validated job, approved mapping | Exactly one selected handler or a defined error. |
| `run(raw: bytes, handlers: Mapping[...]) -> int` | Raw bytes, trusted injected snapshot | Parse then execute; no registration or implicit discovery. |
| `build_registry()` | Trusted startup call | Build with the two baseline operations; publish snapshot only on success. |

You can use a type alias such as `Callable[[int], int]` to document the intended interface. The Python typing system and dataclass annotations do not reject `True`, floats or invalid direct construction automatically. For a frozen dataclass, normal assignment is prevented; it does not establish a hostile-code security barrier. Keep fields simple immutable `str` and `int` values. The executor must reject forged or invalid direct `Job` data before dispatch (e.g., if a public `execute` is called without using `parse_job`). Choose one shared invariant validator to avoid drift. It is not required to defend against malicious in-process Python code that can modify internal objects or pass a malicious mapping; that code is outside the trust model.

### 7.2 Registration and lookup policy

- Only developer-controlled startup code may register. Validate names using the same identifier rules as parser validation, but registration does not require the two original names: an approved extension can add another valid name.
- Reject duplicate names even when the callable is identical. No overwrite, merging, case normalization or "last registration wins". Invalid registration must leave every existing entry unchanged.
- Accept trusted synchronous callable objects whose signature can bind one positional argument. `inspect.signature(handler).bind(0)` checks whether that call shape is accepted by the reported signature, not types, return value, safety, purity, actual execution or truthfulness of metadata. Optional extra parameters may be legal; required extra parameters are not. Do not call a handler during validation. Reject non-callables and unsupported/uninspectable signatures; do not silently skip validation. Ordinary synchronous functions are the baseline; class/factory alternatives may adapt a known instance method to this interface. Do not load unknown objects merely to inspect them.
- `MappingProxyType` provides a read-only view. Wrap a copy of the builder mapping for a stable membership snapshot; do not return a proxy over mutable builder storage. Builder changes after publication do not affect previously published snapshots. Snapshots are shallow; handler state, external resources and concurrent writes are not made immutable by this mechanism.
- Use exact key lookup. An absent key produces `UnknownOperationError`, a subclass of `ValueError`. No default handler, dynamic `getattr`, import fallback, expression evaluation or scanning subclasses.
- Build and publish on one startup thread. Do not design concurrent mutation. Multiple independent instances must not share mutable backing mappings. If future requirements change, revisit synchronization, lifetime, atomic publication and idempotency rather than assuming a dictionary operation makes a multi-step update atomic.

### 7.3 Error model

Use a small hierarchy with stable codes and safe messages. These names/codes are a proposed concrete design for the project; equivalent structured exceptions are acceptable if they preserve the observable contract, including the roadmap's `ValueError` for an unknown operation.

```text
ValueError
├── JobError
│   ├── RequestError          (boundary/decoder/schema/semantic failures)
│   └── UnknownOperationError
└── RegistrationError        (startup contract failures)

RuntimeError
└── ExecutionError
    ├── HandlerExecutionError
    └── InvalidResultError
```

| Error code (example) | Detection stage | Handler calls | Public meaning |
|---|---|---:|---|
| `INPUT_TYPE` / `INPUT_SIZE` | Request boundary | 0 | Expected bounded bytes |
| `ENCODING` / `JSON_SYNTAX` | Decode / parse | 0 | Invalid request data |
| `DUPLICATE_FIELD` / `NONFINITE` | Decoder policy | 0 | Disallowed JSON data |
| `SHAPE` / `NAME` / `VALUE` | Structural/semantic checks | 0 | Invalid job contract |
| `UNKNOWN_OPERATION` | Lookup | 0 | Operation not available |
| `REGISTRATION_NAME` / `DUPLICATE_OPERATION` / `SIGNATURE` | Startup | 0 | Invalid registration |
| `HANDLER_FAILURE` | Selected handler invocation | 1 attempted | Operation failed |
| `RESULT_CONTRACT` | Result validation | 1 attempted | Invalid operation result |

An input with several independent defects need not report every defect. Define a stable validation order: type/size, encoding, parse policy, shape, name, value, lookup. The decoder may encounter the first syntax or policy issue according to parsing order; avoid promising a specific first error for multiple simultaneous defects. Use single-defect fixtures when checking a precise code. At the handler boundary, translate ordinary application exceptions consistently (a narrowly scoped `except Exception` around the selected invocation is acceptable). Do not swallow `KeyboardInterrupt`, `SystemExit` or other `BaseException` control-flow events. No fallback, automatic retry, or partial output on failure. Catch specific decoder/validation exceptions where possible rather than masking internal programming errors across the whole pipeline. If using exception chaining, never serialize a traceback, raw parser exception or cause to the external response. `from None` controls presentation, not removal of sensitive context; restrict what is logged.

## 8. Implementation plan (independent work)

### Milestone 1 — Understand the application and design the contract

Write your own problem statement, domain grammar, expected-value table and trust diagram. Explain why direct calls alone are insufficient for configurable runtime selection. Define the two allowed operations, exact types/ranges, boundary and error policy before implementation. Mark the non-functional constraints. Record the environment and create test files with at least six positive and six negative cases before building the executor.

**Checkpoint:** No runnable application is required yet. You can explain where each invalid request is rejected, what is trusted, why `bool` needs exact-type rejection, and what is unknown versus unauthorized in the baseline.

### Milestone 2 — Implement pure operations and explicit registration

Implement `double` and `square` independently and check your expected-value table. Then implement registry construction with an instance-local dictionary. Validate identifier, duplicate policy, callability and signature before insertion. Use `inspect.signature` on known developer-authored objects only. Test registration does not invoke the operation. Publish a read-only independent copy. Create two registries with the same key but different trusted implementations and verify they do not affect one another.

**Hints:** Think about what happens when the second registration fails and when a caller retains a snapshot while the builder changes. Use `bind`, not `bind_partial`, because required missing arguments must be detected. Do not mistake a signature string for runtime validation. A wrapper with misleading metadata can bind successfully and still fail during invocation.

**Checkpoint:** Passing handler and registry tests, including snapshot independence and wrong-arity rejection. Do not implement automatic registration in the baseline.

### Milestone 3 — Parse and normalize structured input

Check the exact raw type and byte limit before decoding. Strictly decode UTF-8. Parse JSON with an `object_pairs_hook` that checks for duplicate keys before constructing a mapping, and a `parse_constant` hook that rejects non-standard `NaN`, `Infinity` and `-Infinity` constants. Exact integer validation after parsing rejects floating-point numbers, including a large exponent that decodes to infinity; optionally reject all float tokens at parse time if documented consistently. Do not rely on JSON's default duplicate or nonfinite behavior. Reject syntax errors, invalid UTF-8 and controlled recursion errors as invalid input without echoing raw data. Validate exact shape and then name/value. Construct a frozen Job with the validated data. No calls to operation handlers during these stages.

**Hints:** `len` of bytes is not the number of Unicode characters in decoded text. A duplicate key may be spelled using an escape and still decode to the same key. Python's `int` conversion limits and parser implementation are not your application policy. A bounded 256-byte input is a useful risk reduction, not a universal defense; do not test by allocating huge strings or attacking your system.

**Checkpoint:** All parser contract tests, including exact-size fixtures, decoded duplicate names, invalid UTF-8, nonfinite constants, Boolean rejection, shape errors and valid whitespace.

### Milestone 4 — Controlled execution and composition

Implement the executor with a validated Job and injected snapshot. If direct construction of Jobs is possible, enforce domain invariants before lookup. Reject an unknown name rather than dispatching a fallback. Call the selected callable exactly once; validate result exact `int` and range; preserve the public error contract on ordinary handler failure. Assemble `double` and `square` in the composition root. Implement a bytes-to-result façade using parser and executor. Do not allow user-controlled dynamic imports, attribute access, code strings, classes or callables. Keep trusted dependencies out of the external schema.

**Checkpoint:** Integration tests from raw bytes to result/error. Prove malformed inputs and unknown names cause zero calls; valid calls select one handler only. Check independent instances, failure handling and output bounds. A selected operation may fail after invocation; validation cannot undo arbitrary side effects, which is why only pure trusted baseline operations are permitted.

### Milestone 5 — Comparative registration experiments

In `experiments/alternatives.py`, use only local developer-authored examples. Keep separate state for each implementation. Reproduce the same registration/lookup contract with a parametrized decorator and a subclass hook. Compare a class factory or dynamic class alternative and a metaclass policy; a minimal isolated metaclass demonstration of the same duplicate/selection requirement is recommended, not required in the default executor. At minimum, provide a concrete trace or pseudocode and a defensible comparison for the metaclass and factory alternatives. If you cannot execute a comparative mechanism, label its evidence unverified; do not present a predicted trace as an observation. See Section 10 for the shared behavioral checks and ADR requirements.

**Checkpoint:** Same behavior tests for explicit, decorator and subclass variants. Notes explain when registration happens, when errors occur and what import-time or class-creation side effects remain. No experiment is imported by the baseline composition root.

### Milestone 6 — Independent verification and extension

Complete the test matrix, run the full suite in a clean process, conduct a security review, and independently make a small extension in a separate branch or copy. Introduce a controlled duplicate or boundary defect and prove the unchanged tests fail for the intended reason. Restore the correct implementation and show passing regression output. Write documentation, an ADR, a compatibility matrix and a no-AI defense. Do not weaken tests to make a defect pass. Acceptance is based on evidence and engineering judgment, not on how many advanced Python mechanisms appear in the code.

## 9. Test design and required verification matrix

Use pytest. Parametrize input families, keep each fixture small and construct fresh registry instances per test unless a test explicitly checks lifetime. Tests must check the public result/error contract and side effects, not implementation internals alone. Do not assert a broad generic exception merely because a failing test happens to pass. Test stable error codes if your public exceptions expose them. For parser unit tests, syntactically valid but unknown names can parse into Job; they are rejected at dispatch, not by the generic parser. That separation allows an approved extension without changing the grammar.

### 9.1 Parser and domain tests

| ID | Fixture / case | Expected outcome |
|---|---|---|
| P01 | Valid double and square; reordered keys; legal surrounding whitespace | Exact Job, correct field types |
| P02 | `b''`, truncated JSON, trailing second object, trailing comma, comments | Controlled parse failure |
| P03 | String instead of bytes, bytearray, memoryview, `None` | Input-type rejection before decoding |
| P04 | Valid JSON padded with ASCII spaces to exactly 256 bytes | Accepted if remaining fields valid |
| P05 | Same fixture padded to 257 bytes | Size rejection before decoding/parsing |
| P06 | Invalid UTF-8 bytes (e.g. `b'\xff'`); BOM prefix | Controlled encoding or syntax rejection |
| P07 | Duplicate `op`, duplicate `value`, escaped duplicate decoded key | Duplicate-field rejection, no last-wins |
| P08 | Missing key, extra key, empty object | Shape rejection |
| P09 | Top-level array, number, string, Boolean, null | Shape rejection |
| P10 | `value`: -100, 0, 100, -0 | Accepted integer boundaries |
| P11 | `value`: -101, 101 | Value rejection |
| P12 | `value`: true, false, `"3"`, null, `3.0`, `3e0`, object, array | Rejection; no coercion |
| P13 | `value`: NaN, Infinity, -Infinity, `1e999` | Rejection; no nonfinite result |
| P14 | `op`: empty string, non-ASCII text, digit-first, dotted name, whitespace, punctuation, non-string | Name rejection |
| P15 | Name of 32 ASCII identifier characters, then 33 | 32 accepted structurally; 33 rejected |
| P16 | Valid request with a Unicode-escaped ASCII operation name | Decoded name obeys same rule |
| P17 | Direct invalid Job (Boolean, bad identifier or out-of-range int) | Rejected at construction or before handler invocation |
| P18 | Invalid request containing a unique synthetic marker | Public error message does not contain marker or raw payload |

For P04/P05 use a valid base request and padding, and assert fixture length independently. Do not accidentally test malformed JSON at the size boundary. For P15 use an otherwise valid value and a valid 32-character identifier. Its later lookup may fail because it is not registered; parser acceptance is still correct. P13 includes non-standard constants plus a standard exponent token whose decoded floating-point result can overflow; neither belongs to this integer-only DSL.

### 9.2 Registration and publication tests

| ID | Fixture / case | Expected outcome |
|---|---|---|
| R01 | Register two trusted functions under different names | Snapshot contains both and the correct callable identities |
| R02 | Register existing name with same callable, then with different callable | Both reject; previous mapping unchanged |
| R03 | Invalid identifiers: empty, >32, non-ASCII, dotted, non-string | Rejected without mutation |
| R04 | Non-callable or callable requiring zero/extra mandatory args or keyword-only value | Signature or callability rejection |
| R05 | One positional argument; extra optional argument | Accepted shape; runtime behavior tested separately |
| R06 | Trusted callable whose signature cannot be inspected (controlled fixture) | Reject; no invocation and unchanged state |
| R07 | Spy handler at registration and publication | Zero handler calls |
| R08 | Assign/delete through a snapshot | `TypeError`; membership unchanged |
| R09 | Publish A, add new key to builder, publish B | A unchanged, B contains new key |
| R10 | Separate builders use same name with different functions | Isolated results and membership |
| R11 | Failed second registration while assembling application | No partially built app/snapshot returned by composition root |

R04's zero-argument case is a function with no positional parameter and no `*args`; a variadic callable might accept one positional argument, so do not reject purely on parameter count. R06 can use a trusted local test double deliberately exposing an invalid `__signature__` (not a user-controlled object). For all invalid registration tests compare the snapshot before and after. A callable can be introspectable and still incorrect: execution tests are needed.

### 9.3 Handlers, executor and end-to-end tests

| ID | Fixture / case | Expected outcome |
|---|---|---|
| H01 | Independently calculated double values (negative, zero, positive, extremes) | Exact expected ints |
| H02 | Independently calculated square values, including -100 and 100 | Exact expected ints |
| X01 | Two different spies; request one named operation | Only selected spy invoked once with the exact int |
| X02 | Unknown but valid name, including `__class__`, and name in another unpublished registry | `ValueError` subclass, zero calls |
| X03 | Invalid request families from P02–P18 at public `run` boundary | Zero calls for every rejection |
| X04 | Handler returns `True`, float, string, None, integer subclass | Result-contract failure, one call |
| X05 | Handler returns -10001, 10001 | Result-contract failure, one call |
| X06 | Trusted test handler returns -10000, 10000 | Accepted result envelope boundaries |
| X07 | Selected handler raises an ordinary exception | Controlled handler error, no retry/fallback, one call |
| X08 | Selected handler raises `KeyboardInterrupt` in controlled test | Propagates (do not catch `BaseException`) |
| X09 | Direct invalid Job passed to executor | Controlled failure before lookup/invocation |
| X10 | Valid bytes against two independently assembled snapshots | Correct isolated dispatch |
| X11 | Payload resembles a dotted path, expression or extra callable selector | Rejected as data; no interpretation |
| X12 | Handler raises error containing unique synthetic marker | Safe public error; no cause/traceback exposed externally |
| X13 | Full valid domain (201 values for each of 2 ops, optional exhaustive check) | 402 independent formula checks |

X13 is recommended because the domain is so small: the number of integers from -100 to 100 inclusive is 201, so two operations yield 402 input/operation combinations. This is exhaustive for the baseline mathematical input domain, not exhaustive for encodings, malicious input, handler behavior or Python environments. Use independent expected formulas and explicit boundary literals; do not use the handler implementation as the expected function. Runtime result validation does not prove that a plausible in-range result is mathematically correct.

### 9.4 Example test shape, not a completed test suite

This standalone example shows fixture construction and an independent arithmetic expectation. It does not call the project implementation or solve any project task. Adapt the pattern to actual tests; do not report this snippet alone as a passed project test.

```python
base = b'{"op":"double","value":3}'
exact_limit = base + b" " * (256 - len(base))
over_limit = exact_limit + b" "
assert len(exact_limit) == 256
assert len(over_limit) == 257
expected = 6  # independently calculated; never obtained from double(3)
print(len(exact_limit), len(over_limit), expected)
```

In your pytest implementation, use `pytest.raises` for the correct error category and inspect the code/message only if it is part of your public contract. For invalid input, use spies that append their input to a local list and assert the list stays empty after rejection. Keep fresh spies for each independent case. When testing a selected-handler failure, assert the call list contains exactly the one intended invocation and that the other spy has not been called.

### 9.5 Test commands and evidence

From the implementation workspace root, using the intended interpreter and resolved test dependencies:

```bash
python -m compileall -q transform_lab tests experiments
python -m pytest --collect-only -q
python -W error -m pytest -q
python -m pip check
```

Treat warnings as errors during verification; if the test runner or a dependency emits a warning, investigate and document its cause rather than blanket-filtering it. In a clean pytest-only environment, unnecessary third-party plugins should not be loaded. If an unrelated globally installed plugin interferes, record the warning and isolate the environment; for a diagnostic run with no required third-party plugins, set `PYTEST_DISABLE_PLUGIN_AUTOLOAD=1` (shell environment variable) before invoking pytest. This disables automatic third-party plugin discovery, not warnings or built-in test collection. Do not disable a plugin that your tests actually require, and verify collection counts after changing the test environment. The `compileall` command only checks compilation of your trusted local source, not semantic correctness or code safety. Do not compile or run untrusted submitted source. Record commands, collected count, exit status, failures/skips and exact runtime in evidence. Tests must be collected and actually executed, not only syntax-checked. A CI job for your verified target may reproduce these commands, but CI is not a mandatory infrastructure component here. If you test another runtime, use an independent environment and record actual dependency versions and results; do not copy a passing primary run into other matrix rows.

## 10. Architecture experiment and decision record

### 10.1 Comparative requirements

The advanced techniques studied in Module 26 are tools, not mandatory ingredients. In the isolated experiment reproduce a small shared registration/lookup contract: add two trusted operations, reject duplicate identifiers without replacing the first callable, select by known name, reject unknown name without execution, verify independent registry ownership and confirm no unexpected invocation during registration. Run the same behavior checks for the explicit, decorator-based and subclass-hook-based versions. Add a minimal factory/dynamic-class and metaclass comparison (an executable experiment or accurately labelled design trace), avoiding complex lifecycle policies that do not satisfy a real requirement.

| Mechanism | When registration could occur | What to observe / compare |
|---|---|---|
| Explicit function call | At trusted composition | Visible order, isolated instance, easy duplicate checks and test injection |
| Parametrized decorator | When a decorated definition is executed | Often import time for module-level definitions; who owns registry? Does decorator preserve callable identity? |
| `__init_subclass__` | When a subclass is constructed | Cooperative `super()`, declaration-time failures, registration before later class decorators, inheritance coupling |
| Class factory / dynamic type | When factory invoked | Type identity and lifetime, class versus instance, metadata and callable adapter overhead |
| Metaclass | During class construction | Class-creation policy, namespace preservation, metaclass conflict and hidden effects |

A decorator can be explicit if you deliberately inject its registry and control where it is applied; it is not automatically poor design. Similarly, subclass hooks can express legitimate framework invariants. The question is whether any such capability is required for this two-operation application. Do not fabricate equivalent behavior: if your comparison only demonstrates declaration-time policy and does not implement the full lookup contract, mark the missing behavior and discuss the difference.

### 10.2 Required comparison evidence

For each executable registration variant, run a shared parametrized contract test or equivalent adapter-based suite. Record observed registration order and error behavior for duplicate and unknown names. Ensure all variants use developer-authored trusted code. Test isolated fresh state to avoid contamination from definition-time registration. For an import-time experiment, use only your own small local modules in a fresh process; do not import arbitrary installed modules or reload modules with side effects in real services. Show what happens if a required module or explicit construction call is omitted. Do not claim class hooks or metaclasses automatically improve runtime speed.

### 10.3 ADR template (complete independently)

Write `architecture-and-decisions.md`, with a record such as `ADR-001 — Select registration mechanism`:

- Status: proposed, then accepted after testing; date and commit/diff reference.
- Context: actual runtime variability, approved operations, trust boundary, lifecycle, change frequency.
- Decision drivers: readability, deterministic startup, duplicate behavior, test isolation, extensibility, error visibility, maintenance cost, security.
- Options considered: direct calls, explicit mapping/registry, decorator, subclass hook, class factory/dynamic class, metaclass. For each, state the capability gained, behavior not required, risks and evidence.
- Decision and justification: explain which approach satisfies the requirements with least unnecessary complexity. The expected baseline is an explicit registry; if proposing an alternative, demonstrate an actual requirement that cannot be met as simply and retain the baseline acceptance contract.
- Consequences: what improves, what remains limited, future changes that would trigger reconsideration.
- Verification: link to test identifiers, comparison run and independent review; distinguish predicted from measured evidence.

A second optional ADR can address error/authorization boundaries or snapshot publication. Do not add an abstraction solely to have more ADRs. Do not conflate registry membership with identity-based permissions. If future requirements involve mutable plugins, concurrent updates, third-party code, network access or transactional operations, document why this project architecture would need revision.

## 11. Security, resource management and engineering review

### 11.1 Threat model

| Threat / failure | Required defensive control | Residual limitation |
|---|---|---|
| External operation interpreted as Python | Data-only JSON; fixed vocabulary; mapping lookup, no eval/exec/compile of submitted data | Trusted code can itself be unsafe; review and test it |
| Arbitrary import or attribute traversal | No import path or getattr-based selection; only developer-approved snapshot | In-process malicious code is not sandboxed |
| Duplicate field changes meaning | Pair hook rejects duplicate decoded keys before mapping collapse | Parser still performs parsing work |
| Type confusion or numeric coercion | Exact int, exact shape, range checks | Domain changes require new contract and tests |
| Oversized/malformed data | Cap bytes before decode; strict UTF-8/JSON; reject recursion errors if encountered | Not a complete CPU/memory isolation or transport cap |
| Unknown or unpublished operation | Exact lookup; no fallback; zero handler calls | A production caller also needs independent authentication/authorization |
| Registration poisoning or duplicate replacement | Trusted startup owner; validate before mutation; reject duplicates | Snapshot is shallow and cannot protect malicious backing code |
| Wrong return or handler exception | Exact result contract, one call, safe public error | Result checks cannot undo side effects or prove mathematical correctness |
| Sensitive data disclosure | Fixed error categories/messages; synthetic test data; no raw logs | Trusted internal tracebacks still need access controls |

Do not attempt sandbox escape techniques, load unknown packages to demonstrate security, run code supplied by an outside party, or try denial-of-service payloads. Small invalid fixtures are sufficient to verify intended rejections. The lab's goal is preventing an external data string from becoming executable authority. It is not an untrusted-code sandbox. The size check happens after receiving bytes; a future transport must also prevent unbounded allocation before handing data to the library.

### 11.2 Resource reasoning and performance

A 256-byte request, two startup handlers and exactly one synchronous bounded integer transform imply a deliberately small workload. With fixed trusted functions, arithmetic results fit the defined domain. Dictionary lookup is normally efficient but no constant-time worst-case or universal performance guarantee is needed. Snapshot creation copies membership, so cost grows with the number of registrations. Signature inspection belongs at startup, not every request. Avoid storing raw jobs or tracebacks indefinitely. There is no automatic timeout for arbitrary Python callables; only reviewed bounded functions belong in the registry.

A microbenchmark is optional, not an acceptance requirement. If you measure, compare a direct function call against a registry-selected call and separately the full parse/validate/execute path. Use the same fixed synthetic input and correct outputs, repeat uninstrumented measurements, record interpreter/hardware and raw samples, and do not use a single sample as a throughput claim. Keep the experiment bounded (e.g., five batches of at most 1,000 calls on the local CPU); stop if resources are constrained. A faster or slower result is not a reason to choose unnecessary metaprogramming. The project tests semantic correctness first.

### 11.3 Independent code review checklist

Review the complete implementation yourself before consulting AI. Then optionally request an additional independent human or AI review. In `evidence/review.md`, record finding ID, severity, reproduction, expected/actual behavior, fix, rerun evidence and unresolved issues.

- [ ] Public API accepts only bounded exact bytes; decoder duplicate and numeric policy is explicit.
- [ ] Every raw input rejection occurs before dispatch; direct Job calls cannot bypass invariants.
- [ ] Registry mutation occurs only through trusted startup construction; invalid registrations leave prior state unchanged.
- [ ] Snapshot copies mapping membership; a retained builder cannot change an old snapshot.
- [ ] Callable shape checked without execution; annotations/signatures not mistaken for actual validation.
- [ ] No request-directed code execution, imports, attribute lookup, class creation, discovery, or arbitrary callback selection.
- [ ] Known operation dispatch invokes only selected handler once; failure does not trigger fallback or retries.
- [ ] Result range and exact type checked; mathematical correctness tested independently.
- [ ] Exception handling is scoped; control-flow exceptions propagate; public messages do not contain raw data.
- [ ] Imports do not secretly initialize global mutable application registries; alternate mechanisms isolated.
- [ ] Test isolation, boundaries, side-effect spies and mutation evidence intact; no deletion, mock bypass or assertion weakening.
- [ ] Dependencies and interpreter versions documented; no credentials, sensitive paths or unsupported security/compatibility claims.

## 12. Troubleshooting guide

| Symptom | Likely cause | Investigation / correction |
|---|---|---|
| Known name yields unknown operation | Registry never populated or wrong snapshot injected | Inspect construction order and approved membership, not all installed modules |
| Duplicate silently wins | Ordinary mapping assignment without duplicate check | Reproduce with same key, compare snapshot and callable identity |
| Old snapshot changes after registration | Proxy wraps builder's original dict | Test retained snapshot before/after builder update; copy membership |
| JSON duplicate field accepted | Default decoder collapses pairs | Check `object_pairs_hook` with escaped duplicate fixture |
| Boolean accepted as integer | `isinstance(value, int)` or coercion | Compare exact types and negative boundary fixtures |
| Input just over 256 bytes passes | Cap measured after decoding/trimming or uses character length | Assert raw byte lengths and reject before decode |
| Signature passes but invocation fails | Metadata/callable contract differs from runtime | Inspect trusted signature and traceback locally; test wrong arity and behavior |
| `square(-100)` rejected | Incorrect exclusive bound or too-narrow result envelope | Compare independent value table; test inclusive boundaries |
| Unknown name runs a default handler | Fallback lookup or dynamic selection | Spy on all candidate handlers; reject explicitly |
| Invalid request triggers spy | Validation occurs after dispatch or shared mutable job | Trace parse/validate/execute boundaries; revalidate direct Job path |
| Public error leaks synthetic marker | Raw exception string or payload exposed | Use stable message; restrict cause/traceback to authorized internal diagnostics |
| Comparison passes alone but fails as suite | Shared globals or class-definition state | Fresh registries, fresh process for import experiment, avoid reload hacks |

Debug method: reproduce one failing case, preserve failing test output, identify which boundary violated the contract, inspect only relevant trusted code, make a focused fix, rerun that case and the entire suite. Do not catch all exceptions or weaken the contract just to suppress the symptom. Use a local debugger only on your authorized practice process; never attach to a real service for this lab.

## 13. Independent extension, mutation experiment and AI-use rules

### 13.1 No-AI extension task

After baseline completion, independently choose a third trusted pure integer operation, for example a sign inversion operation, in an isolated branch/copy. Name it using the same identifier contract, specify exact behavior over the full input domain and output envelope, write expected values and negative tests first, implement it and register it explicitly at the composition root. Show that the parser and executor did not require changes to recognize the new name, that an original baseline snapshot still rejects the new name, and that both original operations still pass all tests. Keep the baseline two-operation release intact. Do not ship an extension that silently changes the original acceptance contract. Explain why it needs no new class factory, decorator or metaclass.

Submit the before/after diff, independently calculated examples, tests and a short design explanation. You must be able to reconstruct the change without an AI coding agent. No complete extension solution is supplied here.

### 13.2 Controlled defect experiment

Choose at least one defect from the roadmap's required duplicate or boundary category:

1. Temporarily remove duplicate rejection, so second registration would replace the first; or change an inclusive input bound to an exclusive bound.
2. Before changing code, run the relevant tests and record baseline pass and a hash/commit of the unchanged tests.
3. Make only the targeted defect in an isolated copy/branch. Run the same test suite; record failing assertion, case ID and nonzero exit status. A syntax error or unrelated test collection error is not successful defect detection.
4. Restore the implementation. Verify the test source is unchanged and rerun the full suite. Record the restored passing output and diff.
5. Optionally repeat with live proxy publication or missing result validation. Explain why each test catches the actual defect.

If a defect survives, strengthen the tests without removing any original assertions, re-establish a passing baseline, and repeat the experiment. Do not leave defective code in the submitted baseline. Do not intentionally introduce harmful behavior; these are benign local correctness defects only.

### 13.3 AI-assisted coding verification

You may use AI to clarify documentation, brainstorm test categories or review your finished code outside the no-AI tasks. You must inspect every generated diff, explain all dependencies, confirm that no arbitrary dynamic execution or unexpected registration has been introduced, and run tests yourself. Do not let an agent remove failing tests, replace the executor with mocks, change expected values to match faulty output or execute commands you cannot explain. Reject suggested dependencies and tools that are not necessary or approved. Keep an AI-use log describing what was suggested, what you accepted/rejected and the independent evidence that supports the decision. A passing AI-written suite alone is not mastery. The extension, mutation diagnosis and oral/written defense must be completed independently.

## 14. Roadmap acceptance criteria (mandatory)

All eight identifiers below retain the original roadmap conditions. Evidence must come from your own implementation, not from reading the project specification or from a demonstration in an earlier lesson. Mark each `Pass`, `Fail`, or `Blocked/Pending` with a link to actual evidence. A blocked item cannot be counted as a pass.

| ID | Acceptance condition | Minimum required evidence |
|---|---|---|
| M26-A1 | Only exact permitted shape and bounded values accepted; invalid UTF-8, duplicate fields and booleans rejected. | Negative parser tests P01–P18 and public integration rejection, byte boundary evidence |
| M26-A2 | Duplicate names fail without replacing the previous handler; unknown names do not dispatch. | R02, X02 and spy results; unchanged membership |
| M26-A3 | Signature-shape check and result contract enforced; explain what introspection cannot prove. | R04–R07, X04–X08 and explanation |
| M26-A4 | Registry instances and snapshots independent; read-only snapshot cannot be changed via mapping. | R08–R10, X10 with before/after membership |
| M26-A5 | Both trusted operations produce expected values, including bounds and failure cases. | H01–H02, integration fixtures, independent oracle and result/failure tests |
| M26-A6 | No untrusted code execution/import/attribute lookup; input size cap and trusted handler policy documented. | Security checklist, P04–P05, X02–X03, X11 and source review |
| M26-A7 | Compare class hook/decorator/metaclass alternatives; justify simplicity with an ADR. | Same behavioral tests for executable alternatives, side-by-side notes, metaclass comparison and ADR |
| M26-A8 | Independent extension and deliberate duplicate or boundary defect detected. | No-AI change, unchanged-test failing/passing evidence and restored baseline |

A test can pass because the code raises the wrong exception or bypasses execution altogether; check result values, exact failure categories, state and call counts. All required criteria are conjunctive. A high test coverage percentage does not compensate for failing M26-A6 or M26-A8. Do not mark a project accepted with unresolved correctness/security failures. Record review limitations, compatibility rows not run and any proposed future enhancements separately.

### 14.1 Suggested assessment rubric (supplementary, not a substitute for the gate)

| Dimension | Points | Evidence |
|---|---:|---|
| Domain, parsing, exact validation | 20 | M26-A1 |
| Registration, snapshot ownership and interfaces | 20 | M26-A2–A4 |
| Execution correctness and failure behavior | 15 | M26-A3, A5 |
| Security and resource reasoning | 15 | M26-A6 |
| Alternative comparison and ADR | 10 | M26-A7 |
| Independent extension and mutation verification | 15 | M26-A8 |
| Reproducibility, documentation and defense | 5 | Environment, evidence index, no-AI defense |
| **Total** | **100** | |

Proposed mastery threshold: at least 85/100 and all M26-A1–A8 passed. Award points only for independently demonstrated evidence. A high score without the mandatory gates is not acceptance. This is a project-specific suggested rubric; the later module completion gate will define module-level readiness separately.

## 15. Deliverables and evidence index

Submit your own implementation workspace and a concise evidence index. Keep curriculum files unchanged. The following are learner deliverables, not files generated by this project brief.

| Deliverable | Contents |
|---|---|
| Application code | Domain, parser, registry, handlers, executor, composition and errors under the agreed interfaces |
| Automated tests | Parser, registry, handler, executor, integration and alternative comparison tests |
| Application `README.md` | Purpose, exact schema, setup, commands, successful and invalid examples, error contract, trust limits, extension procedure |
| `architecture-and-decisions.md` | Component/trust diagrams, dependency direction, comparison and accepted ADR |
| `requirements-dev.txt` / approved lock | Resolved test dependencies and reproduction instructions, no secrets |
| `evidence/readiness.md` | Prerequisite diagnostics, independently completed |
| `evidence/environment.md` and `compatibility.md` | Actual runtime/build, OS/architecture, dependency versions, executed and unexecuted rows |
| `evidence/expected-results.md` | Independent value table and edge-case rationale |
| `evidence/test-results.txt` | Actual collection/run commands, exit codes, output, failures/skips |
| `evidence/mutation-evidence.md` | Baseline, intended defect, unchanged-test failure, restoration, passing rerun |
| `evidence/review.md` | Security/quality checklist, findings, corrections, reruns and limitations |
| `evidence/independent-extension.md` | No-AI change/diff, new operation contract and regression evidence |
| Acceptance matrix and defense notes | Eight gate outcomes, artifact paths and answers to independent defense questions |

Use relative paths in the evidence index. Record the baseline revision or content hashes, not invented commit identifiers. Never attach credentials, private datasets, raw production payloads or unredacted traceback dumps. Use synthetic markers to test error confidentiality. Do not substitute screenshots of successful terminals for complete machine-readable test output where you can capture it.

## 16. Independent defense and final learner checklist

Explain or demonstrate the following without AI assistance. If you cannot, revisit the relevant lesson and implement a small change yourself rather than memorizing explanations.

1. Why is explicit registration appropriate here, and when would a direct call be better?
2. Walk through a valid request from raw bytes to the final result, identifying every boundary.
3. Explain how the composition root registers and selects trusted callables. Why is registry membership not user authentication?
4. Why must byte length be checked before decoding? How are duplicate keys handled before a mapping loses information?
5. Why are `true`, `3.0`, `3e0`, and `"3"` rejected even if they look numerically equivalent to integers?
6. Explain why parsing and validation do not establish that arbitrary code is safe. What code can the request cause to execute?
7. Explain what `signature(...).bind(0)` proves and what it cannot prove; demonstrate a failing handler with a valid signature.
8. Distinguish a live mapping proxy from an independent snapshot. Why does neither deeply freeze a callable's internal state?
9. What happens when `square(-100)` is requested, and how do you independently know the expected result?
10. Show zero handler calls for an unknown or invalid request; show exactly one attempted invocation on handler failure.
11. Compare registration timing, hidden control flow, failure behavior, typing and test isolation for explicit/decorator/subclass/metaclass mechanisms.
12. Explain why dynamic class creation or metaclass policy does not solve an unmet requirement in this baseline.
13. Show your independent extension and why existing parser/executor behavior is preserved; show how an old snapshot behaves.
14. Demonstrate the deliberate defect and explain the exact test that detected it. Why does test integrity matter?
15. Explain which runtime/platform/dependency conditions were actually tested, what remains unverified, and why snapshot publication is not a concurrency guarantee.
16. Explain remaining security, resource, maintainability and performance trade-offs and what would change for a network-facing system or untrusted plugins.

Final learner gate:

- [ ] Prerequisites independently checked.
- [ ] Baseline implementation satisfies FR/NFR contracts and retains single-operation scope.
- [ ] All eight M26-A1–A8 acceptance conditions evidenced and passed.
- [ ] Actual tests run, independent expected values and negative behavior verified.
- [ ] Security review, compatibility record and unresolved limitations documented.
- [ ] Comparative experiments and ADR complete; baseline uses simplest appropriate design.
- [ ] Independent extension and deliberate defect detection completed without AI; baseline restored.
- [ ] Documentation/reproducibility checked and implementation defended independently.

If a gate is not passed, record why and return to the relevant milestone. Do not confuse completion of a written brief, execution of a small example, or a suggested score with learner competence or production readiness.

## 17. Curriculum handoff

After completing the independent project, use the forthcoming curriculum [Projects README](README.md) as the project navigation and tracking entry point. The next supporting files will be the module [README](../README.md), [completion gate](../completion-gate.md) and [practice questions](../practice-questions.md). These links point to the scheduled original paths; their contents are not supplied or claimed complete by this brief. Return to the preceding [explicit registry lesson](../SC04-AST-Code-Generation-and-Safe-Declarative-Design/11-prefer-explicit-registries-over-unnecessary-metaprogramming.md) if you need to review ownership and alternatives. The later CPython internals module owns bytecode, interpreter and profiling investigations; this project does not require implementing or optimizing an interpreter.

The project is successful when you can implement, verify and defend a small controlled system and explain why its simplicity is deliberate. No mastery status is assigned until your actual evidence is reviewed.
