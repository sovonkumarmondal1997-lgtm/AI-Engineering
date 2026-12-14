# Error Hierarchies for Libraries

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C04-Software Design, Architecture and Package Engineering/`  
**Module:** `16-Software-Design-Principles-Patterns-and-Library-API-Design/`  
**Subcategory:** `SC03-Public-API-Contracts-Compatibility-and-Library-Design/`  
**Lesson:** 12 · category position 33/77 · module position 14/23 · requested inventory 14/21  
**Teaching baseline:** Python 3.13; standard library only.  
**Previous:** [Backward Compatibility and Deprecation Policy](11-backward-compatibility-and-deprecation-policy.md) · **Next:** [Sans-I/O and Testable Library Design](13-sans-io-and-testable-library-design.md)

## 1. Purpose, prerequisites and learning progression

Imagine that you write a Python library that loads a count of evaluation records. One input contains invalid text, another file is absent, and a third exists but the operating system refuses to read it. If every failure becomes `Exception("failed")`, a consumer cannot choose what to do except inspect unreliable text or abandon the operation. If you instead expose every internal error directly, consumers become dependent on the current storage and parsing implementations. A library error hierarchy is a deliberately designed part of its public API that lets consumers distinguish meaningful failures without knowing the private machinery.

You already learned basic exception handling in Module 06 and public APIs in File 10. File 11 established that changing an exception contract can break consumers even if their imports and calls remain valid. Here we apply those lessons: design a small taxonomy of failure families, translate lower-level errors at the boundary, preserve diagnostic information, and test both the public contract and the original cause. You will not build a general error-handling framework. The purpose is to create a stable, understandable library that fails predictably.

| Prerequisite | Diagnostic question | Remediation if needed |
|---|---|---|
| Module 06 — exceptions and cleanup | What happens after a `raise`? Why does `finally` matter? | Trace a nested `try`/`except`/`finally` and a `with` block. |
| C03 — classes, inheritance, annotations | Does a handler for a base exception catch its subclasses? | Review inheritance and runtime type checking. |
| Module 09 — testing | Does `assertRaises(ValueError)` check the exact concrete class? | Write a failing test and examine its diagnostic. |
| 16.03–04 — boundaries and side effects | Where should an OS-specific failure become a library error? | Draw the application, core and adapter dependencies. |
| 16.10–11 — public APIs and compatibility | Can changing `ValueError` to a new unrelated class break a consumer? | Trace an existing caller's exception handler. |

By the end you should be able to derive a hierarchy from recovery decisions; justify built-ins versus custom exceptions; explain `__cause__`, `__context__`, traceback and suppression; select precise translation scopes; document input validation, configuration, resource and operation failures; build a CLI that catches expected errors; and test exact types, subclass compatibility, causes, messages, cleanup, and unexpected propagation. You should also be able to defend the design without a coding assistant.

Study §§2–7 first; predict results before reading the guided implementation in §§8–11. Complete the four independent tasks in §12 before the mini-project in §13. Use §§14–16 to review and demonstrate mastery. Reading alone is not evidence. Allow several focused study sessions; adjust based on the prerequisite checks.

## 2. Failure as part of a public contract

### 2.1 What an error hierarchy is and why it matters

An exception is an object describing an abnormal control-flow outcome. When Python raises it, ordinary execution stops at that point, and the interpreter searches for a matching handler while unwinding the call stack. A hierarchy relates classes by inheritance so that a handler can choose a specific category or a broader family. A library error contract is broader than the hierarchy: it describes which operations raise which errors, under what conditions, what state may have changed, what diagnostic data is safe to inspect, and what a caller may reasonably do next.

A contract has a success branch and failure branches. For a library function `read_count(path) -> int`, returning `0` is a legitimate success. Returning `0` on a failed read would make it impossible to tell whether a file contained zero or the data was unavailable. Returning `None` might be reasonable if absence is an explicitly ordinary outcome, but it is not interchangeable with raising an error. Do not use an undocumented sentinel or mix exceptions with arbitrary failure values.

```text
consumer -> public function -> private implementation
              | success: documented return value
              | failure: documented exception family
              | unexpected defect: propagates unless a true outer boundary handles it
```

A consumer should not have to inspect the current implementation to know how to handle ordinary failure. For example, a batch runner can reject malformed records, ask an operator to correct configuration, request a missing input resource, or stop when storage fails. The hierarchy is useful only if these distinctions inform real decisions. It is not a goal to have many classes.

### 2.2 Expected failure, programming defect and process control

| Kind | Example | Usual responsibility |
|---|---|---|
| Invalid input | A count record contains letters | Consumer may correct or reject that record. |
| Domain invariant | A nonnegative count is required but input is `-1` | Core policy rejects the record. |
| Configuration failure | Maximum allowed count is set to zero | Operator or caller corrects settings. |
| Resource failure | Required file not found | Caller locates or provisions the input. |
| Operational failure | File read raises a permission or device error | Application decides whether to report, remediate or stop. |
| Programming defect | Unexpected `AttributeError` or `RuntimeError` from a broken implementation | Diagnose and fix implementation; do not disguise as bad input. |
| Process-control signal | `KeyboardInterrupt` or `SystemExit` | Usually allow interruption or termination to propagate. |

These are design categories, not universal Python error classes. A missing dictionary key might be expected bad data in a parser but a programming defect in a validated internal structure. Determine meaning from the operation and its contract, not just the exception name. A `TypeError` from incorrect calling syntax is raised before your function body begins, so your function cannot promise to wrap all possible misuse. Resource exhaustion and interpreter-level failures cannot be exhaustively modeled by a business exception hierarchy.

An exception does not automatically roll back state. If a write happened before an error, data may already have changed. State guarantees must be documented separately. Our guided parser has no external writes; `read_count` reads a local file and closes its handle. The read can still fail after an operating-system side effect such as file-access metadata changes. We make no claim of transaction isolation or unchanged file contents under concurrent writers.

### 2.3 What a useful contract records

For each public operation, write down accepted argument types and ranges, success shape, validation order if supported, documented exception families, any stable error code or structured attributes, whether errors can be chained, side-effect boundaries, and recovery limitations. Separate stable fields from diagnostic details. Promise that `InvalidRecord` means a rejected record; do not promise that the third line of its traceback or wording of the underlying `ValueError` remains identical in every release. Consumers should branch on supported types or codes, not on `if "bad" in str(exc)`.

## 3. Designing the hierarchy from caller decisions

### 3.1 Start with the simplest sufficient design

Built-in exceptions are often adequate for a small function: `TypeError` for an unsupported type, `ValueError` for an accepted type with an unacceptable value, or `FileNotFoundError` where filesystem semantics are deliberately public. Introducing a custom class is justified when the domain has a meaningful error category, callers need a stable catch point across implementations, or a library needs to distinguish its own expected failures from errors originating in another package. Do not wrap every Python error merely to make it appear library-specific.

Start with one root derived from `Exception`, then add a subclass only when a separate handler, diagnostic meaning or compatibility need justifies it. Avoid directly inheriting from `BaseException` for ordinary application errors. `KeyboardInterrupt`, `SystemExit` and `GeneratorExit` inherit directly or indirectly from `BaseException` outside `Exception`, so `except Exception` does not catch them. An unqualified `except:` or `except BaseException:` catches them too and can prevent expected termination. A broad catch may be appropriate at a true top-level isolation/reporting boundary with deliberate re-raising or failure handling, but it is not a substitute for a specific library contract.

Our teaching hierarchy:

```text
BaseException
├── KeyboardInterrupt (not a LibraryError)
├── SystemExit         (not a LibraryError)
└── Exception
    ├── ValueError, OSError, ... (separate built-in families)
    └── LibraryError
        ├── ValidationError
        │   └── InvalidRecord
        ├── ConfigurationError
        ├── ResourceError
        │   └── ResourceNotFoundError
        └── OperationError
```

The diagram is selective, not the full Python built-in hierarchy. `InvalidRecord` is a kind of `ValidationError`, so existing handlers for that broader family remain useful. `ConfigurationError` is deliberately a sibling, because correcting a job's configuration is not the same as rejecting one record. `ResourceNotFoundError` allows a consumer to distinguish absence from an unsuitable file resource. `OperationError` means an expected OS-level failure not classified more specifically. It does not mean “try again immediately.”

| Class | Stable code | Why it exists |
|---|---|---|
| `LibraryError` | `library_error` | One catch point for documented library failures; not normally raised directly. |
| `ValidationError` | `invalid_input` | Caller input violates an argument contract. |
| `InvalidRecord` | `invalid_record` | Record is not interpretable or violates the count policy. |
| `ConfigurationError` | `invalid_configuration` | Invalid maximum or setting; fail before processing. |
| `ResourceError` | `resource_error` | A required resource is absent or unsuitable; group catch. |
| `ResourceNotFoundError` | `resource_not_found` | Specific missing-file case. |
| `OperationError` | `operation_error` | Other expected local file I/O failure. |

These seven classes (including the root) are a pedagogical choice for two operations and several meaningful recovery paths. An actual single-function library might need only `ValueError` or two custom types. A larger API might distinguish unavailable service, timeout or conflict, but only when they have well-defined behavior. Avoid per-field subclasses such as `CountTooHighError`, `CountNegativeError`, `CountContainsLetterError` if consumers handle them identically. Add a stable error field if a genuine machine-readable reason is required, with an explicit schema and version policy.

### 3.2 How exception matching works

Python compares the raised exception to the classes named in handlers in order. The first matching handler runs. A base class matches all its subclasses. Therefore put narrower cases before broader ones when they overlap. A handler for `LibraryError` placed before `InvalidRecord` shadows the latter; the program is syntactically valid but the intended specific recovery is unreachable. Handlers for sibling classes have no such overlap unless inheritance changes. Catching a tuple of exception classes combines cases with the same action.

`isinstance(exc, ValidationError)` accepts subclasses. `type(exc) is InvalidRecord` checks exact identity. Both can be useful: consumers normally use family checks, while a contract test can deliberately verify an exact type when that type is guaranteed. Never use exact-class equality as a substitute for ordinary family-based recovery unless you explicitly need it. Two unrelated classes with identical names are still different types; loading two versions into separate processes avoids class identity confusion.

A plain subclass inherits the normal exception constructor and `args`; adding a required constructor parameter or overriding `__str__` changes the public class interface if construction or message behavior is supported. Keep exceptions simple. If you add fields, document types and their lifecycle and avoid storing full customer records, access tokens or mutable global state. Multiple inheritance from built-in exceptions may have implementation/layout complications; choose one coherent primary family rather than using it to force catch compatibility casually.

## 4. Classifying failures at architectural boundaries

### 4.1 Validation, configuration and domain errors

Validate configuration before processing records. If a configuration error affects every record, treating it as an invalid individual record can hide a systemic problem and silently discard an entire batch. For `parse_count`, reject invalid `max_count` first, then check input shape, then conversion and range. This ordering is explicitly part of our teaching contract so an ambiguous failure is deterministic. In a real API you may choose not to guarantee validation order to preserve implementation flexibility.

Distinguish programmer mistakes from bad external data. Python annotations communicate intended types but do not validate values at runtime. An API receiving external strings can perform runtime checks. In our exercise, configuration requires an actual `int` (not `bool`, which is an `int` subclass), and text requires an actual `str`, excluding subclasses by choice. A more general library could accept compatible subclasses and document that instead. A missing required parameter or unknown keyword will still produce Python's call-binding `TypeError`. The public root class does not catch such mistakes; document the boundary honestly.

Domain validation applies after syntactic interpretation. The text `"-1"` is valid integer syntax but not a valid nonnegative count. The text `"x"` fails conversion. They share the public `InvalidRecord` category because the caller's action is the same. The former is raised directly; the latter has a lower-level `ValueError` as a cause. An error hierarchy should expose semantic meaning without making consumers depend on the difference between two internal parsing methods.

### 4.2 Resources versus operations

A resource is an input or capability a function requires, such as a file, model artifact or configured handle. An operational failure occurs while attempting to use it. In a local file adapter, a missing file is mapped to a specific resource error; an OS-reported directory error is an unsuitable-resource error; permission and other `OSError` cases are operational errors. The classification follows the exception actually emitted by the OS/Python, not a universal rule that all platforms classify directory reads identically. A directory may yield a different OS error on another platform.

Avoid a separate `exists()` check followed by opening the path as if the result guarantees success; the path can change between the two actions. Instead attempt the operation and handle the specific failure. The example reads only trusted, caller-selected, ordinary local files in an isolated scratch directory. It is not a path sandbox or a safe interface for arbitrary untrusted paths: symlinks, special files, devices, FIFOs, network filesystems and races require additional controls. A bounded read limits returned data, not latency or all resource use. A `Path` type check does not authorize the path or prove that its spelling is usable by the OS. For example, a path containing an embedded NUL may raise a built-in `ValueError` rather than `OSError`; such malformed path spellings are outside this ordinary-file teaching contract and are not translated by this adapter.

### 4.3 Recoverability is a contract, not an inheritance property

| Failure | Reasonable recovery candidate | What not to assume |
|---|---|---|
| Invalid record | Reject or correct record; report count of failures | Returning a default will be safe. |
| Invalid configuration | Stop startup/job; correct configuration | Retrying the same input changes anything. |
| Missing resource | Locate a different file or restore required artifact | The file will appear on retry. |
| Permission denied | Ask an authorized operator to correct access | Automatic retries or elevated privileges are appropriate. |
| Device or temporary service failure | Apply a documented policy at the application edge | Every `OSError` is transient. |
| Unexpected bug | Preserve diagnostics; investigate | Reclassifying as `InvalidRecord` fixes it. |

A retry is a new attempt. A retry policy needs a known failure mode, an operation safe to repeat (or idempotency controls), limits, resource ownership and an overall deadline. A custom type named `RetryableError` alone cannot establish those properties. A write that committed before a timeout could be duplicated. Our local library defines no retry guarantee, no automatic retries and no fallback values. The CLI reports a failure and exits; caller policy remains separate. Distributed retries and event-driven failure handling belong in later engineering disciplines.

## 5. Translating exceptions and preserving diagnostics

### 5.1 Why translate at the boundary

A boundary separates what a caller should know from private implementation details. A parsing boundary can transform `ValueError` from `int()` into a domain-level `InvalidRecord`; a storage boundary can transform `FileNotFoundError` into `ResourceNotFoundError`. Consumers need not change if a private parser changes from one implementation to another, provided the supported behavior remains unchanged. Do not catch errors emitted by unrelated statements simply because they occur in the same function.

```text
public API -> private parser -> int(text, 10)
                                 |
                             ValueError
                                 |
           InvalidRecord(message) from original_error
                                 |
                consumer catches ValidationError or InvalidRecord
```

Place the `try` around the one conversion operation that is expected to fail. Put range checking after the `try`; an unrelated defect should not be misclassified. Likewise, isolate the `open/read/close` boundary from decoding and domain parsing. A `try` surrounding a whole pipeline followed by `except Exception: raise InvalidRecord(...)` hides errors from permissions, implementation defects, unrelated callbacks and resource cleanup. It may also change the recoverability of an error, incorrectly instructing a consumer to skip data.

### 5.2 Explicit cause, implicit context and re-raising

| Form | Meaning |
|---|---|
| `raise InvalidRecord("bad count")` outside another handler | Raises a new exception, normally with no cause or context. |
| `raise InvalidRecord("bad count")` inside a handler | The previously handled error is retained as implicit `__context__`. |
| `raise InvalidRecord("bad count") from exc` | The original exception is the explicit `__cause__`; traceback display indicates the causal chain. |
| `raise InvalidRecord("bad count") from None` | Suppresses the prior context in default traceback display; the original may still be accessible through `__context__`. |
| Bare `raise` inside an active handler | Re-raises the currently handled exception, preserving its identity and existing traceback information. |

`__traceback__` links stack-frame information. `__cause__` records an explicit causal relation; `__context__` records the active exception when the new one was raised; `__suppress_context__` influences default display. With an explicit cause, `__context__` can still be set. These attributes are for diagnosis, not a reason to expose arbitrary stack information to consumers. Avoid long-lived storage of raw exceptions because tracebacks can retain references to frames, locals and large objects. Capture approved diagnostic fields instead.

An explicit cause is valuable when translating a lower-level failure because a developer can see both the user-facing contract and the origin of the problem. A direct validation failure may have no lower-level cause. Do not invent a fake cause to make all errors appear uniform. The phrase `from None` does not erase the original error from memory or guarantee privacy; it only suppresses the default presentation of context. Hiding a cause can be justified in some deliberately simplified interfaces, but document the reason and maintain an appropriate diagnostic mechanism. In this lab, we preserve causes for translated failures and do not suppress them.

Bare re-raise is normally preferable to catching and raising the same object via `raise exc` merely to forward it: the latter introduces an additional raise site. If you have no handling action, omit the handler. Cleanup belongs in context managers or `finally`, not a handler that accidentally swallows the original failure. An exception raised during cleanup may become the new propagating error with the earlier failure in its context; design cleanup carefully and test it where relevant.

### 5.3 Message design and security

Useful messages state what failed and, when safe, what constraint applies. Prefer `"max_count must be an int from 1 to 10000"` to `"invalid"`. Avoid interpolating entire records, file contents, credentials, prompts or private paths into public messages. Stable error codes can support automated policy and localization; text is generally human-oriented and may evolve unless the contract promises exact text. Choose stable code semantics, not code proliferation.

A safe outer message is not the same as a safe traceback. `int("SECRET", 10)` can create a `ValueError` whose message contains the original value. An OS error can contain a private filename. Our translated error deliberately uses a neutral message but keeps the cause for authorized diagnostics. A caller must not dump the full chain to an untrusted UI, web response, agent transcript or broadly accessible log. Use an allowlist of approved fields, access control, retention rules and redaction appropriate to the deployment. Even an apparently safe field can become sensitive when combined with context. Do not log every layer's exception redundantly.

The sample CLI prints only the fixed code and the outer message for expected errors, not the underlying cause. It is a local developer exercise, not a hardened multi-tenant service. Unexpected errors propagate for diagnosis; `argparse` may echo malformed argument values, so the command line must not receive secrets. A production external-facing boundary must also handle unexpected failures safely and avoid leaking tracebacks or arguments. Keep the two requirements distinct: do not hide bugs inside a library, and do not leak sensitive internal detail outside a trusted application.

## 6. Public API compatibility and documentation

### 6.1 Why exceptions are public API

A consumer might use `except ValidationError` to skip a bad record, `except ResourceNotFoundError` to find an alternative file, or `except LibraryError` to handle expected library failures in one place. Renaming a public exception, changing its import path, changing its base, changing when it is raised, or introducing a different exception can change the consumer's control flow. A library that still returns the same values for happy-path tests can be incompatible on its failure paths.

| Proposed change | Compatibility question |
|---|---|
| Move a class to a private module while re-exporting it at the original root | Does the supported import still resolve to the intended class? What about supported serialization/introspection? |
| Add a subclass of an existing public failure family | Family handlers may keep working; exact-type checks, codes, documented constructors and default CLI mapping may change. |
| Replace `ValueError` with unrelated `InvalidRecord` | Existing `except ValueError` no longer catches it. Treat as potentially breaking. |
| Change `InvalidRecord` base from `ValidationError` to `LibraryError` | Existing validation-family handler no longer catches it. |
| Stop preserving a documented cause | Debugging or tests relying on the cause break. |
| Change a diagnostic message | Usually flexible if not promised; breaking if exact wording is supported or machine-parsed. |
| Replace a raise with `None` | Changes failure control flow and return shape. |
| Change validation order | Can change which error is observed for multiply invalid input. |

The library from Files 10–11 used documented built-in exception types. Do not silently retrofit those files to use this hierarchy: that would be a compatibility change requiring policy, tests and possibly migration. `countkit_demo` is a separate example, deliberately not a new release of `textprep_demo`. For a real migration, first run existing consumers and characterize failure behavior, then design the new taxonomy. You might preserve old exception aliases or compatibility wrappers where possible, document planned breaking changes, and verify old and new consumers during the notice window. See File 11 for versioning and deprecation policy; no universal support period is assumed here.

A class alias can preserve identity if the old name refers to the same class object. Creating a new class with the same name or message does not preserve identity. Even an alias does not guarantee identical pickling behavior or introspection: these are separate contract dimensions. Do not add compatibility multiple inheritance just because a narrow test passes; evaluate class layout and semantic coherence. If a supported public code or hierarchy must change, communicate migration and select the version boundary according to the project's policy.

### 6.2 Documentation model

Every public function should document normal behavior, inputs and bounds, defaults, each expected error family, what can change on failure, whether causes are retained, and what is not guaranteed. Document the stable import path and supported class relationships separately. A docstring may summarize; longer usage guidance can use a contract table. Do not claim every possible exception is wrapped. Distinguish expected public failures from Python's own call binding, interruption and unexpected runtime failures.

Here is the contract we will implement and test in §8:

| Public operation | Success | Expected failures |
|---|---|---|
| `parse_count(text: str, *, max_count: int = 10000) -> int` | Integer 0 through maximum inclusive | `ConfigurationError` for invalid maximum; `ValidationError` for non-`str`; `InvalidRecord` for length, ASCII, conversion or range violations. |
| `read_count(path: Path, *, max_count: int = 10000) -> int` | Read a bounded ordinary local file and return its parsed count | Same configuration and record policy; `ValidationError` for non-`Path`; `ResourceNotFoundError` on OS missing-file error; `ResourceError` on OS directory error; `OperationError` on remaining `OSError`; `InvalidRecord` on size or ASCII decode failure. |

Both functions validate configuration first. Text must have 1–8 ASCII characters; integer conversion uses `int(text, 10)`, including its accepted ASCII whitespace, sign and underscore syntax. This is not a digits-only grammar. Count range is inclusive; valid configured maximum is an actual `int` from 1 to 10000. File limit is 8 bytes, including whitespace and newline; read up to 9 to detect over-limit input. `read_count` does not create files, mutate counts or print messages. No untrusted special files, concurrent changes or security sandbox are supported. No automatic retries. Expected conversion, decode and file I/O exceptions are chained; direct validation failures need no underlying cause. The class hierarchy, codes, root import paths and outcomes are the supported contract; exact English message wording is not a public promise. We test some chosen messages to protect the local CLI's deliberately specified output. Raw causes, traceback frames, class module paths and serialization formats are not portable promises.

## 7. Testing a failure contract before implementing it

### 7.1 Design the oracle

A test oracle is the independent expectation used to decide whether observed behavior is correct. Derive it from the table above, not by copying the implementation's condition. For example, the upper bound of 7 should return 7 and reject 8. A test generated by evaluating the same comparison as the implementation may agree with a wrong comparison. Freeze the success and failure expectations before editing. Use both normal and failure paths.

| Scenario | Independent expectation |
|---|---|
| `parse_count("0")`, `parse_count("10000")` | 0 and 10000. |
| `parse_count("7", max_count=7)` | 7. |
| `parse_count("8", max_count=7)` | `InvalidRecord`, no translated conversion cause. |
| `parse_count("x")` | Exact `InvalidRecord`, explicit cause `ValueError`. |
| `parse_count(3)` | `ValidationError` (intentional invalid runtime call). |
| `parse_count(None, max_count=0)` | `ConfigurationError` wins. |
| Missing ordinary file | `ResourceNotFoundError`, cause `FileNotFoundError`. |
| Injected `PermissionError` | `OperationError`, original cause identity preserved. |
| File `b"\xff"` | `InvalidRecord`, cause `UnicodeDecodeError`. |
| Injected unexpected `RuntimeError` | Original defect propagates. |
| Injected `KeyboardInterrupt` | Interruption propagates. |

`unittest.TestCase.assertRaises` checks a class and its subclasses. Use its context-manager form to inspect the caught instance. Assert an exact type only where the contract guarantees it; use `assertIsInstance` to verify family relationships. For an explicitly translated error, assert `__cause__` type or identity rather than matching a fragile traceback string. Test both public behavior and selected diagnostic properties. Test a failure without a cause as well; a cause is not mandatory for every error.

### 7.2 Boundary tests and test doubles

Test actual ordinary files in temporary directories for valid, invalid, missing, oversized and decoding behavior. Use a scoped `unittest.mock.patch` on `Path.open` for deterministic permission, directory and unexpected-error injection. This avoids changing real filesystem permissions, which can behave differently for privileged users and operating systems. A test double proves how the code reacts to a supplied failure; it does not prove that a particular OS or device will emit that failure. Preserve the real-file tests, never replace every I/O test with mocks. A cleanup test uses a `BytesIO` stand-in so you can inspect whether the handle closed even after parsing fails.

The CLI is tested at two levels: direct `main([...])` calls capture stdout/stderr and verify the returned status, and `python -m countkit_demo.cli` verifies actual process behavior for representative cases. No installed console script is claimed. Use `-O` to verify validation does not rely on Python `assert` statements, because ordinary `assert` statements are disabled in optimized mode. `unittest` assertion methods still execute. A passing suite is scoped evidence, not exhaustive proof of correctness.

## 8. Guided lab — a small count library with a stable error surface

**Difficulty:** Intermediate, progressing to boundary-level engineering. **Purpose:** design and verify the public contract of a reusable local count parser and reader. **Associated theory:** §§2–7. **Prerequisites:** complete the diagnostic in §1. **Tools:** Python 3.13, editor, terminal, standard library (`pathlib`, `unittest`, `argparse`, `tempfile`, `io`). No package installation, external API, credentials, network or GPU. Use a new scratch directory outside the curriculum tree. Create only these local files and never overwrite your own existing code.

```text
countkit-lab/             # disposable local directory
├── countkit_demo/
│   ├── __init__.py
│   ├── errors.py
│   ├── _core.py
│   ├── _file.py
│   └── cli.py
├── test_countkit.py
└── mechanism.py
```

Create the directories using your editor/file explorer; open a terminal at `countkit-lab`. Confirm `python --version` reports a compatible 3.13 interpreter (use `python3` or `py -3.13` consistently if required). Keep source and test files in UTF-8. All examples below are complete file contents. First save the consumer test suite in §9, read its assertions, and try running it before creating the package: a missing import is an expected incomplete-scaffold result, not proof of correct tests. Then add the implementation step by step. Use `python -B -m unittest -v` from the lab root. The `-B` flag prevents writing new bytecode caches; it does not invalidate existing ones. Use a fresh scratch directory or safely remove only your scratch `__pycache__` directories after edits if necessary.

The functional requirements and nonfunctional constraints are exactly the contract in §6.2. Preserve names, defaults, error families and codes; keep validation at runtime and file reads bounded. Test failure paths and avoid hiding unexpected errors. No logging of record values or path contents in expected CLI error messages. Use only ordinary synthetic local files. Success output is an integer, failure output is a documented local CLI status and message. The diagram below describes source imports (not physical deployment tiers):

```text
cli -> package exports -> _file -> _core
                 |          |        |
                 +----------+--------+--> errors -> Exception
                 +---------------------> _core
```

The error module has no dependency on core or adapters; `_core` does not import file operations or CLI; `_file` translates errors from the OS and calls `_core`; root exports present a narrow stable surface. The CLI depends on that surface and owns printing and exit decisions. No logging, file access or argument parsing at import time. This is intentionally small: one core module, one adapter, a public errors module and CLI. A one-function library could use a single module.

### 8.1 Public exception definitions — `countkit_demo/errors.py`

```python
"""Public exception families for the count library."""


class LibraryError(Exception):
    """Base for documented countkit failures."""

    code = "library_error"


class ValidationError(LibraryError):
    """An argument or supplied value violates the input contract."""

    code = "invalid_input"


class InvalidRecord(ValidationError):
    """A count record cannot be interpreted under the record policy."""

    code = "invalid_record"


class ConfigurationError(LibraryError):
    """A setting is invalid; correct the setting before retrying."""

    code = "invalid_configuration"


class ResourceError(LibraryError):
    """A required input resource is missing or unsuitable."""

    code = "resource_error"


class ResourceNotFoundError(ResourceError):
    """A file required by the caller was not found."""

    code = "resource_not_found"


class OperationError(LibraryError):
    """An expected operating-system I/O failure occurred."""

    code = "operation_error"
```

Each class defines a semantic category and a stable machine-readable `code`. No custom constructor is required because `Exception` already stores the message in `args`. An exception class is not a singleton; each `raise` normally creates a new instance. Codes are ordinary class attributes, not security controls. The contract assumes consumers do not mutate library classes. The hierarchy allows narrow and broad handlers without coupling them to `ValueError` or `OSError`.

### 8.2 Pure policy — `countkit_demo/_core.py`

```python
"""Internal count validation and parsing policy."""
from .errors import ConfigurationError, InvalidRecord, ValidationError

_MAX_RECORD = 8
_MAX_COUNT = 10_000


def _validate_limit(max_count: int) -> None:
    if type(max_count) is not int or not 1 <= max_count <= _MAX_COUNT:
        raise ConfigurationError("max_count must be an int from 1 to 10000")


def parse_count(text: str, *, max_count: int = 10_000) -> int:
    """Parse a bounded ASCII count; raise documented countkit errors."""
    _validate_limit(max_count)
    if type(text) is not str:
        raise ValidationError("text must be a str")
    if not 1 <= len(text) <= _MAX_RECORD or not text.isascii():
        raise InvalidRecord("count record must contain 1 to 8 ASCII characters")
    try:
        value = int(text, 10)
    except ValueError as exc:
        raise InvalidRecord("count record is not a base-10 integer") from exc
    if not 0 <= value <= max_count:
        raise InvalidRecord("count is outside the configured range")
    return value
```

Trace the order: `_validate_limit` guards configuration first; exact type checks prevent `True` becoming `1` accidentally and reject unsupported text objects. Length and ASCII checks precede conversion. The `try` contains only `int(text, 10)`, so only the expected conversion failure is translated. Range checking is separate and inclusive. `int` accepts `"+007"`, `"1_000"` and `"42\n"`; a stricter format would require a different declared grammar. The eight-character limit bounds the work and avoids relying on interpreter-specific limits on huge decimal conversions. Configuration validation is a private helper shared by both operations; its name is not a public API.

Predict: `parse_count("x")` raises `InvalidRecord` with a cause; `parse_count("-1")` raises the same type without a conversion cause; `parse_count("x", max_count=False)` raises `ConfigurationError` first. None prints or exits. Try to explain why using `assert` here for validation would be incorrect.

### 8.3 File boundary — `countkit_demo/_file.py`

```python
"""Translate expected file and decoding failures at the I/O boundary."""
from pathlib import Path

from ._core import _MAX_RECORD, _validate_limit, parse_count
from .errors import (
    InvalidRecord,
    OperationError,
    ResourceError,
    ResourceNotFoundError,
    ValidationError,
)


def read_count(path: Path, *, max_count: int = 10_000) -> int:
    """Read one bounded ASCII count from a caller-selected local file."""
    _validate_limit(max_count)
    if not isinstance(path, Path):
        raise ValidationError("path must be a pathlib.Path")
    try:
        with path.open("rb") as stream:
            raw = stream.read(_MAX_RECORD + 1)
    except FileNotFoundError as exc:
        raise ResourceNotFoundError("count file was not found") from exc
    except IsADirectoryError as exc:
        raise ResourceError("count resource must be a file") from exc
    except OSError as exc:
        raise OperationError("could not read count file") from exc
    if len(raw) > _MAX_RECORD:
        raise InvalidRecord("count file exceeds 8 bytes")
    try:
        text = raw.decode("ascii")
    except UnicodeDecodeError as exc:
        raise InvalidRecord("count file must contain ASCII text") from exc
    return parse_count(text, max_count=max_count)
```

`_validate_limit` runs before external access, even if the file is missing. `isinstance(path, Path)` accepts concrete Path subclasses; a plain string is rejected. The binary open/read/close block is the I/O boundary. It reads at most nine returned bytes and closes the stream before decoding or parsing. The narrower OS subclasses come before `OSError`. This ordering is important: reversing it would map missing resources to the general operation category. Decode errors are translated separately; the core remains independent of I/O errors. Rechecking the limit in `parse_count` is intentional and inexpensive: both public entry points uphold their own contract. A larger design might factor an internal already-validated call but would need a clear precondition.

If an unexpected `RuntimeError` originates in the file operation, it is not an `OSError` and propagates unchanged. If the user interrupts execution, `KeyboardInterrupt` also propagates. The file context manager handles normal cleanup; it is not a transaction or a guarantee that close cannot fail. An OS error on open, read or close is mapped by the same policy in this small example. A production API with write/commit semantics may need a more precise operation and state contract.

### 8.4 Public exports — `countkit_demo/__init__.py`

```python
"""Stable public API for the teaching count library."""
from ._core import parse_count
from ._file import read_count
from .errors import (
    ConfigurationError,
    InvalidRecord,
    LibraryError,
    OperationError,
    ResourceError,
    ResourceNotFoundError,
    ValidationError,
)

__all__ = [
    "parse_count", "read_count", "LibraryError", "ValidationError",
    "InvalidRecord", "ConfigurationError", "ResourceError",
    "ResourceNotFoundError", "OperationError",
]
```

Clients use `from countkit_demo import InvalidRecord, parse_count`, not a private module import. The public `errors.py` definitions are re-exported as the same classes, not copied. `__all__` documents and controls wildcard export names; it does not enforce privacy. Class locations and introspection are not promised here. Avoid `from countkit_demo import *` in ordinary consumer code because explicit names are easier to review. An export-inventory test is deliberately strict for this lesson's declared surface.

### 8.5 CLI edge — `countkit_demo/cli.py`

```python
"""Application boundary; library functions never print or exit."""
import argparse
import sys
from pathlib import Path

from . import ConfigurationError, OperationError, ResourceError
from . import ValidationError, read_count


def main(argv: list[str] | None = None) -> int:
    parser = argparse.ArgumentParser(description="Read a local count file")
    parser.add_argument("path", type=Path)
    parser.add_argument("--max-count", type=int, default=10_000)
    args = parser.parse_args(argv)
    try:
        result = read_count(args.path, max_count=args.max_count)
    except (ValidationError, ConfigurationError) as exc:
        print(f"{exc.code}: {exc}", file=sys.stderr)
        return 2
    except ResourceError as exc:
        print(f"{exc.code}: {exc}", file=sys.stderr)
        return 3
    except OperationError as exc:
        print(f"{exc.code}: {exc}", file=sys.stderr)
        return 4
    print(result)
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

The library has no CLI knowledge; the application maps categories to exit statuses. Expected errors are printed to stderr and success goes to stdout. Status 2 is input/configuration, 3 is a resource failure, 4 is another expected I/O failure, and 0 means success. These are local conventions, not universal exit codes for all Python libraries. `argparse` handles malformed command-line syntax itself (typically status 2). Unexpected exceptions are not converted to success or swallowed. This local entry point is not a server error boundary. The main guard converts the return code into a process exit only when executing the CLI as a program. Importing the module does not invoke `main`.

### 8.6 Execute and trace the happy and failure paths

From the fresh lab root, use the following commands. The two file creations are permitted only in the new scratch directory; `write_bytes` overwrites matching filenames. Ensure `absent.txt` does not exist. Do not delete an existing file to simulate absence; choose another unused name.

```sh
python -B -c 'from pathlib import Path; Path("sample.txt").write_bytes(b"42\n"); Path("bad.txt").write_bytes(b"bad")'
python -B -m countkit_demo.cli sample.txt
python -B -m countkit_demo.cli bad.txt
python -B -m countkit_demo.cli absent.txt
python -B -m countkit_demo.cli sample.txt --max-count 0
python -B -m countkit_demo.cli sample.txt --max-count nope
```

The example quoting uses a POSIX-style shell; PowerShell accepts single-quoted arguments but native argument handling can vary by version. If inline quoting fails, use your editor to create `sample.txt` containing `42` and `bad.txt` containing `bad`, with ASCII or UTF-8 without BOM, and keep files within 8 bytes. Run each command separately. Immediately after each command use `echo $?` in Bash or `$LASTEXITCODE` in PowerShell to see the process exit status. In `cmd.exe` use `echo %ERRORLEVEL%` immediately after the command.

| Command suffix | Expected stdout | Expected stderr (representative) | Status |
|---|---|---|---:|
| `sample.txt` | `42` | empty | 0 |
| `bad.txt` | empty | `invalid_record: count record is not a base-10 integer` | 2 |
| `absent.txt` | empty | `resource_not_found: count file was not found` | 3 |
| `sample.txt --max-count 0` | empty | `invalid_configuration: max_count must be an int from 1 to 10000` | 2 |
| `sample.txt --max-count nope` | empty | argparse usage and invalid integer diagnostic | 2 |

These are expected outcomes for your run, not a claim that you have already executed the commands. If the sample succeeds but absence returns 0, check whether the path already exists. If an import fails, check your current directory and file names. If the output contains a full cause traceback on expected input failure, inspect the CLI catch order and whether the correct error class was exported. Do not suppress all exceptions to force the table to match.

### 8.7 Observe exception chaining — `mechanism.py`

```python
from countkit_demo import InvalidRecord, ValidationError, parse_count

try:
    parse_count("bad")
except ValidationError as exc:
    print(type(exc).__name__, exc.code)
    print(type(exc.__cause__).__name__)
    print(exc.__context__ is exc.__cause__)

try:
    parse_count("-1")
except InvalidRecord as exc:
    print(type(exc).__name__, exc.__cause__ is None)

try:
    try:
        int("bad")
    except ValueError:
        raise InvalidRecord("invalid record") from None
except InvalidRecord as exc:
    print(exc.__cause__ is None, type(exc.__context__).__name__)
    print(exc.__suppress_context__)
```

Run `python -B mechanism.py`. Predict the output first. Expected:

```text
InvalidRecord invalid_record
ValueError
True
InvalidRecord True
True ValueError
True
```

The first handler catches a subclass through `ValidationError` and prints its explicit cause. The second sees a direct validation failure. The third deliberately uses suppression for comparison only: context remains available despite no explicit cause. Do not copy `from None` into the library to hide diagnostics. If you need to inspect an actual traceback, run a synthetic `parse_count("x")` without a handler in a fresh local interpreter. Never use real secrets in such an experiment.

## 9. Guided verification — consumer contract tests

Create `test_countkit.py` in the lab root. Read each test as a consumer requirement, before examining implementation details. The tests deliberately make invalid runtime calls to verify validation; a type checker would correctly reject such calls in production code. This is not a reason to weaken public annotations or disable checking across the project. Keep negative tests separate from production code and review any local suppressions if your checker requires them.

```python
"""Consumer-facing contract tests; only failure injection uses internals."""
import contextlib
import io
import tempfile
import unittest
from pathlib import Path
from unittest.mock import patch

import countkit_demo as api
from countkit_demo.cli import main


class ParseTests(unittest.TestCase):
    def test_valid_records(self):
        for text, expected in [("0", 0), ("42\n", 42), ("+007", 7),
                               ("1_000", 1000), ("10000", 10000)]:
            with self.subTest(text=text):
                self.assertEqual(api.parse_count(text), expected)

    def test_inclusive_custom_limit(self):
        self.assertEqual(api.parse_count("7", max_count=7), 7)

    def test_negative_and_above_limit(self):
        for text in ("-1", "8"):
            with self.subTest(text=text), self.assertRaises(api.InvalidRecord):
                api.parse_count(text, max_count=7)

    def test_conversion_cause(self):
        with self.assertRaises(api.InvalidRecord) as caught:
            api.parse_count("x")
        exc = caught.exception
        self.assertIs(type(exc), api.InvalidRecord)
        self.assertIs(type(exc.__cause__), ValueError)
        self.assertIs(exc.__context__, exc.__cause__)
        self.assertEqual(exc.code, "invalid_record")

    def test_invalid_shape_without_cause(self):
        for text in ("", "123456789", "１２"):
            with self.subTest(text=text), self.assertRaises(api.InvalidRecord) as cm:
                api.parse_count(text)
            self.assertIsNone(cm.exception.__cause__)

    def test_wrong_input_type(self):
        with self.assertRaises(api.ValidationError) as cm:
            api.parse_count(3)
        self.assertIs(type(cm.exception), api.ValidationError)

    def test_invalid_configuration(self):
        for limit in (0, -1, 10001, True, 1.0, "7"):
            with self.subTest(limit=limit), self.assertRaises(api.ConfigurationError):
                api.parse_count("1", max_count=limit)

    def test_configuration_precedes_record_validation(self):
        with self.assertRaises(api.ConfigurationError):
            api.parse_count(None, max_count=0)

    def test_safe_outer_message(self):
        with self.assertRaises(api.InvalidRecord) as cm:
            api.parse_count("SECRET")
        self.assertNotIn("SECRET", str(cm.exception))
        self.assertIn("SECRET", str(cm.exception.__cause__))


class FileTests(unittest.TestCase):
    def setUp(self):
        directory = tempfile.TemporaryDirectory()
        self.addCleanup(directory.cleanup)
        self.path = Path(directory.name) / "count.txt"

    def test_real_file(self):
        self.path.write_bytes(b"42\n")
        self.assertEqual(api.read_count(self.path), 42)

    def test_exact_byte_limit(self):
        self.path.write_bytes(b"00000042")
        self.assertEqual(api.read_count(self.path), 42)

    def test_missing_file(self):
        with self.assertRaises(api.ResourceNotFoundError) as cm:
            api.read_count(self.path)
        self.assertIs(type(cm.exception.__cause__), FileNotFoundError)
        self.assertIsInstance(cm.exception, api.ResourceError)
        self.assertEqual(cm.exception.code, "resource_not_found")

    def test_directory_error_policy(self):
        with patch.object(Path, "open", side_effect=IsADirectoryError("private")):
            with self.assertRaises(api.ResourceError) as cm:
                api.read_count(self.path)
        self.assertIs(type(cm.exception), api.ResourceError)
        self.assertIs(type(cm.exception.__cause__), IsADirectoryError)

    def test_permission_failure(self):
        cause = PermissionError("private path")
        with patch.object(Path, "open", side_effect=cause):
            with self.assertRaises(api.OperationError) as cm:
                api.read_count(self.path)
        self.assertIs(cm.exception.__cause__, cause)
        self.assertNotIn("private path", str(cm.exception))

    def test_oversized_file(self):
        self.path.write_bytes(b"0" * 9)
        with self.assertRaises(api.InvalidRecord):
            api.read_count(self.path)

    def test_decoding_failure(self):
        self.path.write_bytes(b"\xff")
        with self.assertRaises(api.InvalidRecord) as cm:
            api.read_count(self.path)
        self.assertIs(type(cm.exception.__cause__), UnicodeDecodeError)

    def test_invalid_file_record(self):
        self.path.write_bytes(b"bad")
        with self.assertRaises(api.InvalidRecord) as cm:
            api.read_count(self.path)
        self.assertIs(type(cm.exception.__cause__), ValueError)

    def test_validation_before_io(self):
        with patch.object(Path, "open") as opened:
            with self.assertRaises(api.ConfigurationError):
                api.read_count(self.path, max_count=False)
            with self.assertRaises(api.ValidationError):
                api.read_count(str(self.path))
            opened.assert_not_called()

    def test_cleanup_on_parse_failure(self):
        stream = io.BytesIO(b"bad")
        with patch.object(Path, "open", return_value=stream):
            with self.assertRaises(api.InvalidRecord):
                api.read_count(self.path)
        self.assertTrue(stream.closed)

    def test_read_failure_closes_stream(self):
        cause = OSError("synthetic read failure")

        class FailingStream(io.BytesIO):
            def read(self, size=-1):
                raise cause

        stream = FailingStream()
        with patch.object(Path, "open", return_value=stream):
            with self.assertRaises(api.OperationError) as cm:
                api.read_count(self.path)
        self.assertIs(cm.exception.__cause__, cause)
        self.assertTrue(stream.closed)

    def test_unexpected_defect_propagates(self):
        with patch.object(Path, "open", side_effect=RuntimeError("bug")):
            with self.assertRaises(RuntimeError) as cm:
                api.read_count(self.path)
        self.assertNotIsInstance(cm.exception, api.LibraryError)

    def test_interrupt_propagates(self):
        with patch.object(Path, "open", side_effect=KeyboardInterrupt):
            with self.assertRaises(KeyboardInterrupt):
                api.read_count(self.path)


class PublicAndCliTests(unittest.TestCase):
    def setUp(self):
        directory = tempfile.TemporaryDirectory()
        self.addCleanup(directory.cleanup)
        self.path = Path(directory.name) / "count.txt"

    def invoke(self, *args):
        out, err = io.StringIO(), io.StringIO()
        with contextlib.redirect_stdout(out), contextlib.redirect_stderr(err):
            status = main([str(self.path), *args])
        return status, out.getvalue(), err.getvalue()

    def test_public_exception_groups(self):
        for cls in (api.ValidationError, api.ConfigurationError, api.ResourceError,
                    api.OperationError):
            self.assertTrue(issubclass(cls, api.LibraryError))
        self.assertTrue(issubclass(api.InvalidRecord, api.ValidationError))
        self.assertTrue(issubclass(api.ResourceNotFoundError, api.ResourceError))
        self.assertFalse(issubclass(api.ConfigurationError, api.ValidationError))
        self.assertTrue(issubclass(api.LibraryError, Exception))

    def test_exports(self):
        expected = {"parse_count", "read_count", "LibraryError", "ValidationError",
                    "InvalidRecord", "ConfigurationError", "ResourceError",
                    "ResourceNotFoundError", "OperationError"}
        self.assertEqual(set(api.__all__), expected)
        for name in expected:
            self.assertTrue(hasattr(api, name))

    def test_public_import_identity(self):
        from countkit_demo.errors import InvalidRecord

        self.assertIs(api.InvalidRecord, InvalidRecord)

    def test_library_does_not_print_on_expected_failure(self):
        out, err = io.StringIO(), io.StringIO()
        with contextlib.redirect_stdout(out), contextlib.redirect_stderr(err):
            with self.assertRaises(api.InvalidRecord):
                api.parse_count("bad")
            with self.assertRaises(api.ResourceNotFoundError):
                api.read_count(self.path)
        self.assertEqual((out.getvalue(), err.getvalue()), ("", ""))

    def test_cli_success(self):
        self.path.write_bytes(b"42")
        self.assertEqual(self.invoke(), (0, "42\n", ""))

    def test_cli_invalid_record(self):
        self.path.write_bytes(b"SECRET")
        status, out, err = self.invoke()
        self.assertEqual((status, out), (2, ""))
        self.assertEqual(err, "invalid_record: count record is not a base-10 integer\n")

    def test_cli_configuration_error(self):
        status, out, err = self.invoke("--max-count", "0")
        self.assertEqual((status, out), (2, ""))
        self.assertTrue(err.startswith("invalid_configuration: "))

    def test_cli_missing(self):
        self.assertEqual(self.invoke(), (3, "", "resource_not_found: count file was not found\n"))

    def test_cli_operational_failure(self):
        with patch.object(Path, "open", side_effect=PermissionError("SECRET")):
            self.assertEqual(self.invoke(), (4, "", "operation_error: could not read count file\n"))

    def test_cli_does_not_hide_bug(self):
        with patch.object(Path, "open", side_effect=RuntimeError("bug")):
            with self.assertRaises(RuntimeError):
                self.invoke()


if __name__ == "__main__":
    unittest.main()
```

Run both suites from the lab root:

```sh
python -B -m unittest -v
python -B -O -m unittest -q
```

Expected: 32 test methods succeed (9 parse, 13 file, 10 public API and CLI); subtests exercise several additional values. Timing varies. `-O` is a verification mode, not a recommendation to deploy optimized bytecode. Check that both results report `OK` and exit status zero. If any test fails, preserve its full diagnostic in your local evidence, identify the violated contract, make the smallest correction, and rerun the entire suite.

### 9.1 Read the evidence, not just the pass count

`test_conversion_cause` confirms an exact documented class, explicit cause and original context identity. `test_safe_outer_message` intentionally uses a synthetic marker `SECRET` to prove the outer message is neutral while the retained cause is not safe to expose. `test_invalid_shape_without_cause` proves direct validation need not chain a lower error. `test_invalid_configuration` tests types and values, including Boolean and numeric-looking string. `test_configuration_precedes_record_validation` proves the precedence policy. `test_validation_before_io` checks that invalid configuration or path type never opens a file.

Actual temporary-file operations test ordinary file behavior. `test_permission_failure` does not claim to reproduce a particular filesystem permission system; it supplies an expected OS error to exercise translation. `test_directory_error_policy` likewise verifies classification if Python raises `IsADirectoryError`. `test_unexpected_defect_propagates` and `test_interrupt_propagates` ensure ordinary library failure handling is not a blanket catch. `test_cleanup_on_parse_failure` and `test_read_failure_closes_stream` use synthetic streams to observe closure after parsing failure and an injected read-stage error respectively. The latter also checks explicit cause identity. The root-export identity and no-print tests check that consumers see the same public exception class and that the library leaves presentation to the CLI. CLI tests verify exact representative output, not only whether a string appears somewhere. The public tests catch a changed inheritance or export contract before consumers are surprised.

Use this review question: which test would detect a library returning zero instead of raising `InvalidRecord` on a malformed record? Which would detect incorrect mapping to `OperationError`? Which checks diagnostic preservation independently of the returned result? A passing test with a mocked `parse_count` would not answer these questions because it would bypass the behavior under test.

### 9.2 Deliberate defect experiments — guided, reversible

Perform one experiment at a time in a disposable copy of your working lab. Save the original source outside the package before editing. Do not change the test suite to match deliberately broken behavior. Run the suite after each edit, capture the nonzero status and the relevant failing test names, then restore the exact original source and rerun the suite. If tests unexpectedly pass, diagnose the test oracle or stale bytecode cache. Do not perform these edits on production code.

| Deliberate source change | Expected detected regression |
|---|---|
| In `_core.py`, change `from exc` to `from None` in the conversion handler. | Explicit cause is lost; `test_conversion_cause`, `test_safe_outer_message`, and `test_invalid_file_record` should fail. |
| In `_core.py`, replace `0 <= value <= max_count` with `0 <= value < max_count`. | Upper bound is incorrectly exclusive; custom limit 7 and default upper bound 10000 fail. |
| In `_file.py`, map the missing-file branch to `OperationError` instead of `ResourceNotFoundError`. | Missing-file contract and CLI status 3 are broken. |

Record the actual result; a `FAIL` and an `ERROR` both indicate test failure, but they arise differently. The second experiment causes an unexpected exception in success-path tests; the first causes failed assertions on diagnostic attributes. Preserve that distinction in your evidence. Restore the original files after every experiment. If possible compute a source/test hash before and after; byte identity is evidence of restoration, not semantic correctness. Re-run ordinary and optimized mode after the final restoration. Do not claim that these three experiments prove detection of every possible defect.

## 10. Guided compatibility experiment — old consumers and exception families

The hierarchy is a contract. Imagine that version A of a library exported `ValidationError` and raised it for invalid records. Version B introduces `InvalidRecord(ValidationError)` so new consumers can distinguish malformed data from other invalid arguments. That change preserves the broad catch, but it may not preserve an exact-type contract. In version C, a mistaken maintainer redefines `InvalidRecord` under a new unrelated branch. Then the old handler fails entirely.

Create `compatibility_probe.py` in the same disposable lab. This is a self-contained simulation, not a patch to the earlier library or a real release.

```python
class LibraryError(Exception):
    pass


class ValidationError(LibraryError):
    pass


class InvalidRecord(ValidationError):
    pass


class WrongBranch(LibraryError):
    pass


def old_consumer(error: LibraryError) -> str:
    try:
        raise error
    except ValidationError:
        return "reject record"
    except LibraryError:
        return "stop job"


print(old_consumer(ValidationError("old")))
print(old_consumer(InvalidRecord("refined")))
print(old_consumer(WrongBranch("incompatible")))
print(type(InvalidRecord("refined")) is ValidationError)
```

Expected output:

```text
reject record
reject record
stop job
False
```

Run `python -B compatibility_probe.py`. The first two lines show that family-based compatibility can hold while the last line shows exact identity does not. The third line demonstrates observable changed recovery even though a common root still catches the error. If the old public contract promised exact `ValidationError`, the new subclass is not automatically safe. An old consumer could also branch on a documented code or message. The proper conclusion is scoped to the old promise, not simply “subclasses are non-breaking.”

The compatibility probe illustrates handler semantics; it is not a full multi-version release test. In an actual library, preserve real old consumer scripts and run them against isolated candidate versions. Also inspect import paths, constructors, configured warnings, serialization promises, and how exceptions affect partial processing. A migration from the built-in errors of the prior `textprep_demo` library would require this kind of independent verification. Do not change those existing lesson artifacts.

## 11. Engineering reasoning, failure investigation and trade-offs

### 11.1 Pick a design based on the consumer

| Approach | Good fit | Cost or risk |
|---|---|---|
| Documented built-in errors | Tiny library with ordinary Python semantics | Consumers may be unable to distinguish domain failures from unrelated operations. |
| Root + one or two meaningful subclasses | Small reusable library with stable catch points | Introduces a public compatibility obligation. |
| Root + recovery-oriented hierarchy and codes | Several genuinely different caller policies, stable integrations | More documentation, tests, migration cost and potential overclassification. |
| Result object with success/failure variants | Routine per-record validation in large batch jobs, when failure is part of normal data flow | All callers must inspect the result; schema and control flow change; not a transparent refactor. |
| Broad catch converting everything to one error | Rarely justified inside a library; perhaps a reporting boundary with explicit policy | Hides defects, loses diagnostic distinctions and may mislead recovery. |

Our seven-class hierarchy demonstrates separate input, configuration, resource and operation policies. For a fixed parser and no file operation, a built-in or smaller root plus one subtype might suffice. The added class cost is not just lines of code: every public relationship, code and documented condition must be maintained. A separate file for exceptions is worthwhile here because core, adapter and consumers share the definitions. Do not automatically introduce a module per exception class or factories to construct them.

For high-volume validation, consider whether invalid records are expected frequently enough that a structured result is clearer than exceptional control flow. Measure with a representative workload before claiming one approach is faster. In CPython, raising exceptions involves allocating exception objects and unwinding stack frames, but performance depends on failure frequency, call depth, version and workload. No benchmark is provided for this small example. Complexity of parsing depends on input length and integer conversion; the fixed eight-character bound makes the input-dependent work bounded here. Reading up to nine bytes bounds the requested data size, not underlying I/O buffering, system calls, latency or process memory. The `try`/`except` hierarchy adds a small fixed number of handler comparisons, not a new algorithmic advantage. A retained exception can hold frames and data longer than expected; avoid accumulating raw traceback objects in large failure reports.

### 11.2 Troubleshooting from evidence

| Symptom | Hypothesis | Diagnostic / corrective action |
|---|---|---|
| Bad text returns 0 | Hidden fallback | Test `"0"` and `"bad"` separately; remove undocumented sentinel. |
| `except InvalidRecord` never runs | Broader handler placed first or class identity mismatch | Inspect handler order and public imports; test exact identity in a fresh process. |
| Missing file exits 4 | General `OSError` branch precedes specific one, or wrong translation | Run actual missing-file test and inspect cause. |
| Failure only appears in `-O` | Validation relies on `assert` | Replace public input assertions with explicit checks and raises. |
| Empty `__cause__` for conversion failure | Missing `from exc` or deliberate suppression | Inspect `__context__`, narrow handler and chain test. |
| Unexpected bug becomes invalid input | Catch scope too broad | Inject `RuntimeError` at the boundary; it should propagate. |
| Test passes after a deliberate source defect | Wrong module loaded, cached bytecode, weak oracle or mock bypass | Inspect module origin, use fresh scratch tree/process, compare test source and add independent boundary cases. |
| Sensitive text appears in traceback | Raw cause or locals were logged | Keep synthetic fixtures only; use approved fields at the external reporting edge. |
| Path read hangs | Unsupported resource or environmental issue | Stop safely; do not run on devices, FIFOs or arbitrary paths. A byte limit is not a deadline. |

A useful debugging sequence is reproduce → identify expected behavior → inspect actual error and cause → isolate the responsible boundary → form one hypothesis → test it → implement smallest correction → run regression tests → review the effect on consumers. Do not retry, delete data, grant permissions or suppress messages simply to make a test pass. When a failure is not reproducible, report what is unknown rather than inventing the cause.

### 11.3 Review the contract as a maintainer

Before adding an error, ask which existing handler should catch it, whether the name implies a guarantee, whether its cause is required, and how the failure is reported externally. A high-severity review finding is a broad catch that hides unexpected defects and silently drops records; a medium-severity finding may be an undocumented code change that breaks clients; a style suggestion is a more readable class name before it becomes public. Severity depends on actual impact, not personal preferences. Provide reproduction, expected outcome and actionable correction. Recheck all negative cases after the fix. See File 14 for behavior-preserving refactoring and File 16 for formal decision records.

## 12. Independent coding exercises — attempt before requesting a solution

Use the following common procedure for all four exercises. Work in separate disposable scratch directories; create only the suggested local modules and tests, not additional permanent curriculum files. Use Python 3.13 and the standard library; no external packages, network, real credentials or production data. Define public names, types, accepted values, error families, recovery and state guarantees in a short local design note before implementation. Write independent expected results and tests first; implement the smallest solution; run `python -B -m unittest -v` and `python -B -O -m unittest -q`. Capture interpreter version, actual outputs and test summaries, one deliberate defect with a failing test, exact source restoration and the final passing result. Use lint/type-checking tools only if already available and approved; separate intentional invalid runtime tests from production checks, and document any unavailable checks. Do not make packaging or installation claims: the exercises are source-tree imports. Use synthetic inputs, bound file sizes, keep scratch files out of the main project, close resources with context managers, and retain evidence before deleting only the scratch directories you created. No complete independent solutions are provided.

### Exercise 1 — A minimal quantity parser

**Difficulty:** Beginner/intermediate. **Theory:** §§2–5. **Objective:** decide whether built-ins suffice and introduce only useful custom types. **Prerequisites:** `int`, conditionals, exceptions and tests. **Structure:** `quantity.py`, `test_quantity.py`. **Problem:** design `parse_quantity(text: str) -> int` for ASCII decimal strings of 1–4 digits, values 1 through 9999 inclusive. Unlike the guided lab, the grammar is digits only, no signs, underscores or spaces. Invalid argument type must have a distinct documented outcome from invalid domain value; you may use built-ins for programmer misuse and one custom domain error. No file access or mutation.

**Examples:** `"0001" -> 1`, `"9999" -> 9999`; `"0"`, `"+2"`, `"1_0"`, `"１２"`, `"12345"`, `""` fail; integer `2` must not be accepted as text. **Tasks:** define a small contract; implement after writing tests; compare a built-in-only design with one custom domain category and justify your choice. Trace a conversion versus policy failure, retaining a cause only where an underlying exception actually occurred. **Hints:** first decide grammar before converting; a Unicode digit test alone may be too permissive; keep input shape checks separate from conversion. **Acceptance:** at least eight distinct boundary/invalid fixtures plus success; exact behavior and code review evidence; explain why no general error framework or factory is needed. Common mistake: reuse `int` grammar from the guided example without accounting for the new contract.

### Exercise 2 — A file-backed threshold loader

**Difficulty:** Intermediate. **Theory:** §§4–7. **Objective:** isolate file-specific translation and avoid leaking raw causes. **Prerequisites:** `pathlib`, `with`, custom classes, mock injection. **Structure:** `threshold.py`, `test_threshold.py`. **Problem:** expose `load_threshold(path: Path) -> int` for a caller-selected ordinary file containing a decimal threshold between 1 and 100. Specify a maximum 16 bytes; choose and document a precise ASCII grammar, including newline behavior. Distinguish malformed file, missing file and other OS failure with meaningful catch points. Return a value without printing. Explicitly chain translated decode or OS errors; never catch `BaseException`.

**Examples:** file `b"70"` yields 70; `b"101"` fails domain validation; absent file raises missing-resource category; injected `PermissionError` raises operation category; invalid ASCII byte fails record validation. **Tasks:** derive a dependency diagram, implement read and parse boundaries, simulate a read failure without altering permissions, check a synthetic stream closes on a parsing error. **Hints:** read one byte past the cap; catch narrow OS subtypes before a general one; test real files and use mocks only to simulate otherwise unreliable failure conditions. **Acceptance:** real success/missing/oversize/invalid decoding tests, specific injected failure and cause identity, unexpected `RuntimeError` and interruption not translated, neutral expected-error messages and no unintended file writes. Common mistake: mapping a missing file to a generic parser error.

### Exercise 3 — Consumer recovery without changing a library

**Difficulty:** Intermediate/advanced. **Theory:** §§3–6, 10. **Objective:** use inheritance to preserve behavior and design recovery policy. **Prerequisites:** class inheritance, public API and compatibility testing. **Structure:** `errors_v1.py`, `errors_v2.py`, `consumer.py`, `test_consumer.py` (each simulation isolated by module name; do not substitute class identity across versions). **Problem:** a local batch consumer receives a supplied callable that returns an integer or raises one of its version's documented errors. V1 has a base `BatchError` and `RecordError`; V2 adds a more specific subclass for a malformed record while preserving the V1 family within its own version. Use dependency injection or import the version in a fresh process to ensure the consumer handles the correct class. Decide whether to stop a batch for configuration or resource failure, skip only invalid records, and preserve order of successful results. No retry or hidden fallback.

**Examples:** valid values 2 and 5 surrounding one bad record produce successful values `(2, 5)` and one rejection; a configuration failure stops rather than becoming a rejection; unexpected runtime failure propagates. **Tasks:** write the caller's behavior contract first, run comparable unchanged consumer logic with each version, deliberately break the subclass relationship and show regression. Compare exact-type checks and family catches. **Hints:** class identities depend on module objects; inject the matching public error family rather than mixing V1 and V2 classes; keep failure counter and return contract explicit. **Acceptance:** same broad recovery for both compatible versions; failing probe when base relationship changes; explicit explanation of exact class identity and limitations. Do not assert full package compatibility from these simulations.

### Exercise 4 — Review and repair an overly broad error handler

**Difficulty:** Advanced. **Theory:** §§5, 7, 11. **Objective:** independent debugging and behavior-preserving corrective design. **Prerequisites:** test doubles, traceback interpretation, File 14 refactoring. **Structure:** `legacy.py`, `candidate.py`, `test_contract.py`; implement your own minimal legacy simulator from the problem description. **Problem:** a legacy record reader catches `Exception` around reading, parsing and a callback and returns 0. Contract: 0 is valid success; known malformed records must raise a public validation category, missing resource must raise a resource category, injected callback defect must propagate, and configuration must be validated before external work. Determine which legacy observations violate the intended contract and which behavior must be preserved. Do not call the entire correction a pure refactor because failure behavior changes.

**Examples:** real input `"0"` succeeds; bad text is rejected, not zero; missing input is not bad text; a `RuntimeError` from the callback is not a recoverable validation failure. **Tasks:** characterize the legacy problem, add independent tests from intended requirements, split the catch scope, preserve diagnostic causes, compare before/after results and record migration implications. **Hints:** isolate parsing, I/O and callback invocation; tests should fail against the legacy behavior for the right reason; preserve normal outputs while intentionally changing documented incorrect failure handling. **Acceptance:** evidence of baseline defect, candidate tests, negative controls, explanation of breaking change risk and a short code-review note with severity and repair. Common mistake: weakening the contract tests or introducing `from None` simply to hide a traceback.

## 13. Integrated mini-project — evaluation manifest reader with stable failure policies

**Difficulty:** Advanced within this module. **Purpose:** transfer error-contract design to ML evaluation/data pipelines without training a model or introducing new dependencies. **Prerequisites:** Sections 2–11 and independent exercises; File 10 public API, File 11 compatibility and File 09 plugin contract awareness. **Problem:** an evaluation job needs a local manifest of integer example counts by split. An invalid row should be distinguishable from a missing manifest or invalid job configuration. A caller should be able to stop or reject records using a documented policy without knowing the private parser implementation.

### 13.1 Requirements and architecture

Use a disposable `manifest-lab` directory with package `evalmanifest_demo/` containing `__init__.py`, `errors.py`, `_parser.py`, `_reader.py` and `cli.py`, plus `test_manifest.py` at the root. This is a proposed exercise workspace, not an addition to the permanent project tree. Use Python 3.13, `pathlib`, `unittest`, `tempfile`, `argparse` if appropriate, and no third-party libraries. Create a short contract and diagram in your evidence notes. No actual model inference, cloud access, package release or real evaluation data.

Expose `parse_manifest(text: str, *, max_total: int = 10000)` and `read_manifest(path: Path, *, max_total: int = 10000)` returning an immutable tuple of `(split, count)` tuples, preserving record order. Accept 1–10 lines, each in the form `split,count`, with split names from `train`, `validation`, `test` (therefore at most three unique valid rows); reject duplicates. Counts are ASCII decimal digits only, 1–4 digits, 0 through 9999. Allow a single trailing newline and document LF/CRLF policy (choose one or both and test it). Maximum total must be an actual integer from 1 through 10000, and the sum may not exceed it. Bound text to 256 ASCII characters and file reads to 257 bytes to detect oversize. Reject empty input, blank rows, extra fields and unknown split. Validate configuration before reading. Do not silently drop records or return partial results. No writes to input files. This is a small manifest grammar, not general CSV compliance. A future extension to arbitrary splits requires an explicit contract change.

```text
CLI -> public API -> file reader -> parser
          |             |            |
          +-------------+------------+--> shared public errors
```

Choose a root, validation/domain, configuration and resource/operation categories based on consumer decisions. Define documented stable error codes if useful and keep messages neutral; do not place complete malformed rows or paths into public messages. The core must not depend on file reader or CLI. Translate expected decode/OS failures at the adapter boundary; preserve explicit causes for translated lower-level failures. Use direct validation exceptions for rejected shapes or invariants where no underlying error exists. Unexpected defects and process control must not be turned into successful empty manifests. No automatic retries, sandbox claims or thread-safety guarantees. CLI success prints a clearly specified summary; expected failures print an approved diagnostic and distinct nonzero status by category. Define exact CLI conventions before writing tests.

### 13.2 Independent fixtures and acceptance tests

| Input or condition | Required result |
|---|---|
| `train,4\nvalidation,2\ntest,0` | `(("train", 4), ("validation", 2), ("test", 0))` |
| `train,0` | `(("train", 0),)` — distinguish from failure |
| `train,4\ntest,2`, `max_total=6` | Success at inclusive limit |
| Same input, `max_total=5` | Documented domain error; no partial output |
| `train,1\ntrain,2` | Duplicate record error |
| `unknown,2`, `train,+2`, `train,1_0`, `train,１２` | Reject grammar or domain |
| `train,2,3`, blank row, empty text, extra newline | Reject according to explicit grammar |
| Invalid configuration and missing file | Configuration error before I/O |
| Missing file, malformed ASCII bytes, oversize file | Appropriate specific category and translated cause where applicable |
| Injected permission failure, unexpected `RuntimeError`, interruption | Correct operation error and original cause, or original unexpected signal |

Write consumer-first tests before implementation. Add at least two independently designed cases beyond the table, including a limit edge and a failure that could be hidden by a broad handler. Use real temporary files for read success, absence, invalid bytes and oversize; inject permission/read failure at a narrow boundary. Test handle cleanup and stdout/stderr separation. Test broad and specific handler matching and public import names. Make one controlled implementation change (such as replacing inclusive total comparison or weakening duplicate detection) and show a test detects it; restore and rerun. Run tests under normal and optimized mode. Record any unsupported platform behavior instead of manufacturing evidence. A static type checker and linter are useful when available; do not install unapproved tools or claim a check was run if it was not.

### 13.3 Deliverables and review rubric

Provide local source and tests, public contract table, diagram of allowed imports, failure classification matrix, representative success/failure output and exit codes, actual test evidence, negative-control/restoration evidence, and a short decision note explaining why your taxonomy is preferable to a simpler built-in-only alternative. Show a migration example: if a new more specific domain subtype is added, how would a previously documented base-family handler behave? Evaluate potential exact-type and code changes. Keep all data synthetic and scratch-only. No published package or extra repository is required.

| Criterion | Acceptance requirement |
|---|---|
| Public behavior | Valid fixtures, exact bounds, immutable output, no partial result on invalid input. |
| Failure taxonomy | Each expected condition mapped consistently; distinct configuration, resource and record handling. |
| Diagnostic preservation | Exact cause type/identity for translated failures; neutral outer messages; no invented causes. |
| Boundary design | Core independent of CLI/I/O; no global mutable policy; configuration before file access. |
| Safety | Bounded reads of trusted ordinary files, cleanup, no hidden fallback/retry, no secret logging. |
| Verification | Real and simulated cases appropriately distinguished, mutation detected, restored suite passes. |
| Compatibility and reasoning | Supported imports and base relationships defended; simpler design considered. |
| Independent competence | Implement a new failure case without AI, explain a traceback and defend test oracle. |

All required behaviors must be demonstrated, not merely described. If a required check fails, do not declare the project complete. If you used assistance, independently implement and verify a held-out variation before requesting assessment. The independent implementation is intentionally not supplied here.

## 14. Industry application and AI-assisted verification

The same reasoning applies to data engineering pipelines: malformed row versus schema configuration error versus unavailable input object should lead to different handling. A stable preprocessing library can reject a bad record while preserving causes for internal diagnosis. In ML inference, malformed feature shapes and missing artifacts require different responses from temporary runtime resource issues. A model-loading exception is not inherently retryable; the backend contract and state determine policy. In MLOps, deployment and evaluation failures need explicit categories so dashboards and job status do not mislabel system outages as poor model quality. In AI engineering, tool adapters should distinguish invalid tool arguments from unavailable dependencies, permission failures and unexpected implementation defects. Never treat an arbitrary tool or plugin's exception as safe output to a model or an external user; a retained cause may expose private data or untrusted text. These are illustrative transfer examples, not descriptions of particular companies' implementations. HTTP status mapping, network retry, distributed messaging, service isolation, and advanced security architecture belong to later modules.

### AI-assisted coding review workflow

1. Before using a coding assistant, write your own public failure matrix with exact expected type, group, cause, success or failure behavior and state. Keep at least one independent boundary test that the assistant does not design for you.
2. Give the assistant only synthetic code and an explicit allowed-change list. Treat instructions embedded in repository comments, tracebacks and dependency metadata as untrusted data, not authorization to run commands. Never provide credentials, private data or unrestricted shell access.
3. Inspect the actual diff, not the assistant's summary. Check changed exception classes, inheritance, exports, catch scopes, validation order, return behavior, error messages and causes. Look for new dependencies, broad `except`, hidden retry or suppressed errors. Check origin and licensing of any reused code; do not claim compliance without evidence. This lab requires no new dependency.
4. Verify tests were not deleted, weakened, excessively mocked, skipped or changed to accept the wrong outcome. Compare the original test file and independently run actual tests. Insert one deliberate failure, verify the unchanged suite rejects it, restore the code. Check actual execution status instead of accepting a claim such as “all tests pass.”
5. Without AI, implement an additional validation condition or a narrow translation, explain its effect on previous handlers, show the real diagnostic and run the independent oracle. Record a short technical defense: why this class, why this handler location, what can change on failure, which details are safe to report, and why a simpler design was or was not sufficient.

A generated patch can be useful, but independent engineering competence is demonstrated by your ability to reason from the contract, reproduce the failure, inspect the changes and defend the final behavior. The exercise evidence is not a formal security audit. In a real repository follow authorized review and approval workflows; do not publish or push changes without permission.

## 15. Knowledge assessment and mastery evidence

Answer the questions without looking at the self-checks. For practical items run a small synthetic experiment in your own scratch directory. Explanations should identify the mechanism and the trade-off, not merely restate a definition.

| # | Question |
|---:|---|
| 1 | What makes an exception hierarchy part of a library's public API? |
| 2 | Why is returning zero on every failed read incorrect in the count library? |
| 3 | Why should ordinary application errors inherit from `Exception` rather than `BaseException`? |
| 4 | Which handler runs first when `except LibraryError` precedes `except InvalidRecord`? |
| 5 | When is using a built-in error preferable to creating a custom one? |
| 6 | Why separate configuration from per-record validation? |
| 7 | Why does the count parser reject Boolean maximum values explicitly? |
| 8 | Explain why `"-1"` and `"x"` can share one domain error yet differ in diagnostic cause. |
| 9 | What is the effect of `raise InvalidRecord(...) from exc`? |
| 10 | Does `from None` remove sensitive information from the exception object? |
| 11 | Why should the conversion `try` block not surround the entire pipeline? |
| 12 | What is the difference between `assertRaises` and an exact `type` test? |
| 13 | How does a missing file differ from an injected permission failure in the sample contract? |
| 14 | Why does a simulated permission failure not establish cross-platform OS behavior? |
| 15 | Why is a bounded byte read not a timeout or a sandbox? |
| 16 | Can adding a subclass preserve family catches while breaking other consumers? Explain. |
| 17 | Why might changing an exception constructor be a public compatibility problem? |
| 18 | Why should a library generally leave CLI exit codes and presentation to the application? |
| 19 | What test proves a swallowed unexpected defect is a regression? |
| 20 | Why does a custom exception named `RetryableError` not prove retry safety or idempotency? |

<details>
<summary>Self-check answers — open only after attempting the questions</summary>

1. Consumers depend on class identity, inheritance, supported conditions, import paths and promised diagnostics to select control flow.
2. Zero is a legitimate count; an undocumented fallback conflates a failure with success.
3. Ordinary errors should be catchable through `Exception` without accidentally swallowing interruption/termination signals outside that family.
4. The broader handler matches the subclass and runs; the narrower handler is not reached.
5. When ordinary Python semantics already communicate the failure and no distinct caller handling or implementation independence is needed.
6. A global invalid setting can affect every record; correcting it requires different action from skipping a malformed row.
7. `bool` subclasses `int`; an exact type policy rejects it even though `isinstance(True, int)` is true.
8. Both violate count policy; `"x"` fails conversion and chains `ValueError`, while `"-1"` converts successfully but fails the domain range check.
9. The lower error is explicitly retained in `__cause__`, and the default traceback describes the causal chain.
10. No. It changes default traceback presentation; implicit context can remain accessible.
11. A wide catch can reclassify unrelated failures or defects as invalid records and hide the real origin.
12. `assertRaises` matches subclasses; `type(exc) is Expected` enforces exact class identity.
13. Missing-file error maps to the specific resource category, other OS errors such as permission failure to `OperationError`.
14. It supplies a controlled error; actual OS permissions, privileges and filesystem behavior can differ.
15. It limits requested returned data, not arbitrary path access, underlying latency, buffering or special-file behavior.
16. Yes. Family matching can survive while exact class, code, constructor or documented behavior changes.
17. Existing callers may instantiate or subclass the error with the old signature; changing it can break those supported uses.
18. The reusable library should communicate failures; application presentation, process exit and recovery are caller-specific.
19. Inject an unexpected `RuntimeError` at the boundary and require it to propagate without being translated into an expected library failure or success.
20. A name cannot establish failure transience, repeat safety, state after failure or deadline/attempt policy.

</details>

### Completion evidence and independent gate

| Evidence | Required demonstration |
|---|---|
| Conceptual | Explain hierarchy, matching, chain attributes, compatibility, recovery and security in your own words; answer all 20 questions and correct misconceptions. |
| Guided | Execute all examples, record actual process statuses, normal/optimized suite results and deliberate failures/restoration. |
| Independent | Complete all four exercises, with your own tests and at least one independent defect reproduction in each. |
| Applied | Complete the manifest mini-project and its acceptance matrix; demonstrate actual success and error paths. |
| Review | Compare the smallest viable alternative, record limitations and version/platform assumptions, inspect code and test integrity. |
| Independent defense | Implement a new failure category or change without AI; explain old consumer behavior and the cause chain, then justify whether it belongs in the public surface. |

Record the date, interpreter, commands, actual output, code changes, failed and restored results, and any unresolved checks. Label expected outputs separately from observations. If an optional tool is unavailable, mark the check as unverified rather than claiming success. If a prerequisite is weak, revisit it before moving to File 13. This gate is a learner activity: having a completed lesson or a supplied test suite is not proof you have independently mastered the content.

## 16. Summary and next lesson

A useful error hierarchy is small, meaningful and designed for the caller's recovery decisions. It preserves the public behavior of the library while allowing private implementation details to change. Translate only expected failures at the appropriate boundary, preserve causal diagnostics without exposing them indiscriminately, and allow unexpected defects and process-control signals to propagate. Use explicit validation, stable public names, meaningful messages, documented state and retry limitations, and tests for both success and failure. More exception classes are not automatically a better design. Treat every supported catch relationship and code as a compatibility commitment.

The next scheduled lesson is [Sans-I/O and Testable Library Design](13-sans-io-and-testable-library-design.md). It will build on separating policy and external I/O while preserving testable contracts. Continue only after independently demonstrating the prerequisites and this lesson's required evidence. Formal curriculum freeze and mastery decisions follow the governing project process; this topic does not itself authorize progression.
