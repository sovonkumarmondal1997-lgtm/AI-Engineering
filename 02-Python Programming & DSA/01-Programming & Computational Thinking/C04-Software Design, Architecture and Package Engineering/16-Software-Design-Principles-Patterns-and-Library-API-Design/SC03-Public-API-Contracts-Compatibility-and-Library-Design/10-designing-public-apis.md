# Designing Public APIs

**Discipline:** 02-Python Programming & DSA/  
**Stage:** 01-Programming & Computational Thinking/  
**Category:** C04-Software Design, Architecture and Package Engineering/  
**Module:** 16-Software-Design-Principles-Patterns-and-Library-API-Design/  
**Subcategory:** SC03-Public-API-Contracts-Compatibility-and-Library-Design/  
**File:** `10-designing-public-apis.md`  
**Sequence:** Category 31/77 · Module 12/23 · Requested inventory 12/21  
**Instructional baseline:** Python 3.13; standard library only.

## 1. Purpose, prerequisites and learning progression

You have learned how to decompose software, control dependencies, choose patterns and refactor implementations. Now learn how to make your software usable by another programmer without requiring that programmer to understand its internals. A good library API provides a small, discoverable and predictable contract. It also gives maintainers room to change the implementation while consumers continue to work.

Imagine two teams: a training team cleans text before training a model, and an inference team cleans incoming text before prediction. If both copy an undocumented preprocessing function, one team may remove whitespace while the other preserves it. The model receives different inputs even when both teams believe they are using the same preprocessing. A shared library with a precise contract, explicit options and regression tests can reduce that risk. The API itself does not guarantee that preprocessing is appropriate for a particular model; the model and data owners must validate that policy separately.

By the end, you should be able to specify public function and class contracts, design import paths and package exports, select parameters and defaults, specify results and errors, validate inputs, document and test observable behavior, evaluate extensibility and compatibility costs, and refactor a private implementation without rewriting the consumer. This prepares you for File 11 (compatibility and deprecation), File 12 (library error hierarchies), File 13 (Sans-I/O), and File 16 (contracts and ADRs).

| Prerequisite | Diagnostic question | Revision if needed |
|---|---|---|
| C01 Module 04 | What is the difference between a required argument and a default argument? What does `*` do in a signature? | Function arguments, binding and call contracts |
| C02 Module 06 | Why might a wrong input type raise `TypeError` but a disallowed value raise `ValueError`? | Exception handling and boundary validation |
| C03 Modules 10–11 | Can a class expose a stable method while hiding its data layout? Do annotations validate arguments automatically? | Composition, dataclasses, interface contracts and runtime validation |
| C04 Module 08 | Can you import a function from a package root and distinguish an import package from an installable distribution? | Modules, package layout and documentation |
| C05 Module 09 | Can you run a test that verifies an exception? | Testing and systematic debugging |
| Module 16 SC01 and SC02 | Can you explain why a compatibility facade or adapter can protect consumers? | [Dependency direction](../SC01-Design-Principles-Layers-and-Dependency-Boundaries/02-separation-of-concerns-and-dependency-direction.md), [Structural patterns](../SC02-Design-Patterns-Plugins-and-Registries/07-structural-patterns-adapter-facade-and-proxy.md), [Refactoring](../SC02-Design-Patterns-Plugins-and-Registries/14-anti-patterns-and-refactoring-to-patterns.md) |

Self-check before advancing: a keyword-only parameter cannot be supplied positionally; annotations generally do not impose runtime type checks; `from package import function` binds a name in the consumer; refactoring is intended to preserve observable behavior. Explain each with a small example from memory. If you cannot, revisit the corresponding prerequisite first.

Study progression: understand the consumer problem → design a contract before implementation → write consumer code and tests → implement the narrow API → execute negative cases → refactor internals → compare alternative designs → complete independent tasks → defend your design. Allow roughly 4–6 hours plus independent practice. This is a suggested workload, not a completion threshold.

## 2. What an API is and is not

**API** means Application Programming Interface. It is a set of operations, types and rules through which software components interact. In a Python library the consumer might call a function, construct a class, catch a documented exception or use a protocol. A public API is the supported part of this interface: what maintainers agree consumers may rely on. Visibility alone does not make a name supported.

| Term | Meaning | Example |
|---|---|---|
| Consumer / caller | Code using the interface | Training script importing a normalizer |
| Provider / library | Code implementing the interface | Text preprocessing package |
| Signature | Parameters and calling conventions of a callable | `normalize(text, *, strip=True)` |
| Contract | Supported inputs, outputs, behavior, errors and other guarantees | NFC normalization with optional whitespace stripping |
| Implementation | Internal code that fulfills the contract | Calls to the standard library |
| Public surface | Supported names, paths, operations and associated promises | `textprep_demo.normalize` |
| Internal interface | Communication intended for implementation code only | `_validate_text` |
| Compatibility | Ability for existing supported consumers to continue using the API as promised | Existing call still produces the same result after internal refactoring |
| Invariant | A property that must remain true during valid operation | Configuration flag stays a Boolean |

An API is not necessarily a network service. The same term is used for different boundaries:

| Python library API | HTTP web API |
|---|---|
| Usually a direct call in the same Python process | A request/response across an HTTP interface, often a process or network boundary |
| Arguments are Python objects | Inputs may be URL components, headers or serialized body data |
| Return values and raised Python exceptions | Response status, headers and serialized body; client-side code may translate failures into exceptions |
| Import paths and supported signatures matter | Routes, methods, schemas and protocol behavior matter |
| A call may still perform I/O, depending on the contract | Network failures, timeouts and authentication are part of the service context |

Do not confuse the library API with its possible HTTP wrapper. A later service can call the same library function, but its wire format, error mapping and authorization are separate design concerns. REST and distributed system design are outside this lesson.

```text
Python consumer                           Python library
  import supported name  ----------------> public package entry point
  call normalize(text)   ----------------> validation -> transformation
  receive str / error    <---------------- promised result or exception
                                           private implementation
```

The arrows in this diagram represent runtime interactions, not a network request. In source code the consumer depends on the supported interface; the library does not import the consumer. The same distinction between source dependency and runtime flow appeared in SC01.

### 2.1 Contract versus code

A signature alone cannot tell you whether a function modifies an argument, performs network I/O, treats `None` as missing, preserves ordering, accepts subclasses, rounds numbers or raises errors. These are semantic questions. For example, two functions returning `str` may apply different Unicode normalization forms. Both satisfy a simple return annotation, yet they are not interchangeable for callers relying on exact text.

A supported contract has a scope. A developer can document ordinary string inputs and decline to support unusual objects with overridden methods. There is no need to promise internal function names, exact temporary allocations, traceback formatting or every implementation detail. Do not use “private” as a reason to disregard a documented promise or a heavily used legacy behavior without impact analysis.

## 3. Design from consumer requirements

Before writing a class or selecting a pattern, write a small consumer program. Ask: What must the caller accomplish? What inputs exist? What output is needed? What choices should the caller control? What failure can the caller recover from? What must never occur silently? Which assumptions are stable? Who owns the resources? What is intentionally unsupported?

For our teaching library the user story is: “As a Python developer, I want to normalize text consistently in a training script and a serving script, using the same explicit whitespace policy.” The minimum viable API needs one function. A reusable configured object becomes useful if a batch job repeatedly uses the same option. We will implement both to learn class contracts; for a real one-call tool, the function alone may be enough.

| Requirement | API consequence | Verification idea |
|---|---|---|
| Canonically equivalent Unicode spellings should normalize consistently | Choose NFC explicitly; don't invent a generic ‘clean’ operation | Composed and decomposed accent examples |
| Outer whitespace removed by default, but optionally preserved | Keyword-only Boolean `strip`, default `True` | Both settings and whitespace-only input |
| No silent type coercion | Wrong types raise `TypeError` | Integer, bytes, `None` and invalid flags |
| No hidden I/O or mutation | Function returns a string, batch returns new immutable tuple of results | Input snapshots and import-safety checks |
| Repeated calls use a consistent option | Frozen configured `Normalizer` | Two instances with different policies |
| Supported consumer paths remain stable | Export `normalize` and `Normalizer` at package root | Tests import only documented names |

The exact Unicode policy matters. NFC combines canonically equivalent sequences where appropriate; it does not mean lowercase, remove punctuation, remove internal spaces, remove accents, sanitize HTML, reject control characters, collapse compatibility equivalents, or tokenize. These are separate requirements. NFKC may change compatibility characters that NFC leaves alone. Do not switch forms without checking the semantic implications for identifiers, labels, natural-language text and downstream models. Normalization is not a security sanitizer or a guarantee against visually confusable strings.

Use examples to resolve ambiguities before implementation. For input `"  Cafe\u0301  "`, the default should produce `"Caf\u00e9"`; `strip=False` should produce `"  Caf\u00e9  "`. Both are Python string literals using Unicode escapes. The caller controls whitespace handling, not the Unicode form. Empty input is valid. The original input is unchanged. This contract does not guarantee preservation of code-point counts or byte offsets. If a caller maps model token spans to original text, it must account for transformations.

### 3.1 Requirements and non-goals

A good contract explicitly distinguishes obligations from preferences. The exercise requires stable names, correct transformation, deterministic results for the same supported environment and inputs, consistent errors, no input mutation, and no external I/O. It does not require the library to infer language, accept arbitrary iterators, use an ML model, detect dangerous content, support all Python versions, guarantee constant memory, or serialize configuration. This keeps the design focused and testable.

Document assumptions such as the supported interpreter range, the Unicode database version relevant to exact reproducibility and the trusted-input context. The teaching baseline is Python 3.13. In a real library, decide a supported-version range based on actual compatibility testing rather than selecting a version label because a snippet runs once. A promised API must be feasible to maintain.

## 4. Public and internal names, imports and package exports

### 4.1 Naming choices

Use descriptive names that reveal domain intent. Prefer `normalize` over `process`, `Normalizer` over `Manager`, `strip` over `flag`, and `normalize_many` over `run`. Python convention uses lower-case names with underscores for functions and methods, CapWords for classes, and an initial underscore for non-public names. Constants often use upper-case names. Names should follow the surrounding project's established conventions. A method called `get_result` should not unexpectedly send an email or delete a file. A name conveys expectations but does not replace documentation.

A leading underscore communicates an internal convention; it does not prevent an import or access. Double-leading underscores in class definitions invoke name mangling in relevant cases; that is not access control either. Do not hide a secret in an underscore-prefixed field and assume it is secure. Public versus internal is a support-policy distinction, not a permission mechanism.

### 4.2 Re-export from a stable package path

A small package may present a stable root while organizing its implementation into private modules:

```text
textprep_demo/
├── __init__.py        # supported import surface
└── _core.py           # private implementation
```

The consumer uses `from textprep_demo import normalize`. The package's `__init__.py` imports the implementation and binds it to the root namespace. Consumers need not import `_core`. A root re-export is valuable when it hides a changing directory structure and makes common operations easy to locate. It also becomes a maintenance commitment: avoid exporting unrelated types or imports just because they are available.

`__all__` lists names for wildcard import from that module or package. It may also serve as a useful explicit export inventory. It does not prevent direct imports of other names; it does not make a missing name valid or authenticate a caller. Prefer named imports in consumer code. The documented public surface, signatures and support policy define what consumers can rely on. A package may intentionally expose selected public submodules; a giant root namespace can cause collisions or costly import-time dependencies. In a large library, organize public namespaces by coherent concepts rather than re-export everything.

A source layout is not an installable distribution by itself. In the exercise, we will import a local regular package from a scratch project root, using Python's normal search behavior. Do not claim that this verifies wheel installation, distribution metadata or release readiness. Module 22 owns those activities. Do not publish the example package name.

### 4.3 Import-time design

A consumer should be able to import the teaching library without file writes, network calls, model loading, CLI parsing or unexpected output. Imports execute module-level statements, so initialization choices matter. Define lightweight classes, functions and constants at import time; explicitly create resource-owning objects at the call boundary when needed. Imports of dependencies may themselves have effects; a package root that re-exports a heavyweight subsystem can increase startup costs. Measure a real startup budget before claiming performance benefits from lazy imports. Do not indiscriminately modify `sys.path` to make a package work.

## 5. Parameter design, defaults and type annotations

### 5.1 Anatomy of a function signature

Read `def normalize(text: str, *, strip: bool = True) -> str:` from left to right. `text` is required and may be supplied positionally or by keyword. `*` makes following named parameters keyword-only. `strip` has a default. `-> str` states the intended return type. Python binds arguments before executing the body; missing arguments, duplicate values and unexpected keyword names cause binding errors. The function then validates supported values. The interpreter does not enforce the annotations themselves.

For comparison, run this small demonstration as `signature_demo.py` in a scratch folder:

```python
from inspect import signature


def scale(value: int, /, factor: int = 2, *, offset: int = 0) -> int:
    return value * factor + offset


print(signature(scale))
print(scale(3))
print(scale(3, factor=4, offset=1))
try:
    scale(value=3)
except TypeError:
    print("positional-only rejected")
try:
    scale(3, 4, 1)
except TypeError:
    print("keyword-only rejected")
```

Expected output:

```text
(value: int, /, factor: int = 2, *, offset: int = 0) -> int
6
13
positional-only rejected
keyword-only rejected
```

`/` makes preceding parameters positional-only. It can be useful when a parameter name is not meaningful to consumers and you do not want to commit to it. It is not necessary for every API. `factor` is positional-or-keyword; `offset` is keyword-only. Changing a supported calling convention or renaming a keyword-capable parameter can break existing callers. Use explicit signatures instead of `*args, **kwargs` unless forwarding or genuine variability warrants them. Flexible catch-all signatures may hide mistakes and make introspection, static checking and documentation harder. `scale` illustrates binding only, not validation of annotated types; do not infer a production numeric contract from the example.

### 5.2 Defaults are behavior

Defaults make routine calls concise, but they are part of the supported behavior. A change from `strip=True` to `strip=False` is observable even when the signature is still callable in exactly the same way. Choose conservative defaults appropriate to the domain and document them. An operation that writes files, transmits data or overwrites records should not perform those effects by surprise. If a risky action requires opt-in, make the option explicit.

Avoid a shared mutable default unless intentional and carefully documented. A list default is evaluated when the function definition executes, not newly on every call. That can leak state between consumers. When an absent collection should mean a fresh collection, use `None` and create a local list, or use a dataclass `default_factory` for per-instance defaults. If `None` is itself a valid meaningful input, distinguish absence through a sentinel or separate operation; do not collapse missing, empty, zero and false using `value or default` unless the contract requires it. Avoid a large number of speculative flags whose combinations multiply validation and test cases. A separate operation or immutable configuration may be clearer when real usage justifies it.

### 5.3 Runtime validation is a policy choice

`str`, `bool`, unions and collection annotations help editors and type checkers. They do not establish runtime validity or enforce invariants. An `int` annotation cannot express “nonnegative integer, excluding Boolean” by itself; Python's `bool` is a subclass of `int`. A checker may accept a subclass that the documented runtime policy rejects. Use the type system to communicate as much as practical, then validate actual input at the appropriate public boundary. Do not use `assert` for input validation; optimized Python may remove assertions.

In our example, choose strict built-in `str`, `bool`, `list` and `tuple` inputs. This is a deliberate teaching policy, not a universal best practice: it avoids surprising custom method behavior in the exercise and gives a precise failure contract, but reduces interoperability with subclasses and general iterable types. Public type hints are a useful approximation, not an exact representation of this strict policy. A more generic library might instead accept `isinstance(text, str)` or a structural protocol and document its assumptions. For a real library, balance defensive boundaries, interoperability and overhead. Reject wrong types with informative errors without embedding sensitive values.

### 5.4 Options versus configuration object

For one option, `normalize(text, strip=False)` is easy to read. For multiple related options repeated across many operations, an immutable configuration or configured class may prevent accidental drift. But a configuration object has its own contract, construction and compatibility obligations. Don't introduce a builder for two arguments. Don't mutate a global option to switch training versus inference behavior. Independent instances with explicit configuration reduce unwanted coupling. Avoid storing request-specific input on a long-lived object when the operation can simply return a result.

## 6. Return values, errors and class contracts

A predictable return shape is as important as a predictable input. If a function returns a string for a normal value, `None` for empty input and a dictionary for errors, consumers have to guess which shape they received. Prefer a consistent return type; use an explicit optional type when absence is a real part of the domain. For multiple meaningful fields, a documented immutable value object or a typed mapping may be suitable. Avoid making callers depend on undocumented tuple positions or mutable internal objects.

| Choice | Good when | Cost or danger |
|---|---|---|
| Scalar `str` | A single normalized result is required | Adding metadata to the return shape later can break consumers |
| Tuple of strings | Ordered materialized batch with immutable results | Materialization costs memory; no streaming |
| List of strings | Caller is expected to edit a collection | Must clarify whether returned list is owned by caller or aliases state |
| Dataclass result | Several named fields carry stable meaning | Public fields, equality, constructors and possibly matching become commitments |
| Iterator | Large data or lazy operation | Errors may arise during iteration; lifecycle and one-shot behavior need contracts |

An error contract explains which failures the caller should expect and how to respond. For the teaching library, wrong types (including non-Boolean flags) raise `TypeError`, and no input-dependent `ValueError` is required because every supported string, including empty text, is accepted. A wrong argument binding also raises `TypeError` before body execution. Later independent exercises add domain values that can be invalid and should raise `ValueError`. Do not invent a custom hierarchy just to use classes; File 12 explores domain-specific exceptions and translation. Never catch `Exception` and return an empty string to conceal failure. A successful empty string and a failed transformation are distinct outcomes.

Exception type is usually a more stable contract than exact wording. Document whether messages, structured error fields or chained causes are stable. Our example promises useful messages and exception type but not exact message text. Unexpected implementation errors propagate; do not promise that all conceivable runtime failures are `TypeError`. Resource exhaustion and interruption remain possible. A library typically raises instead of exiting the interpreter or printing an error; an application boundary may decide to catch and format errors.

### 6.1 State and class semantics

A configured class should have valid state after construction, and each public method should preserve invariants. Specify the constructor, public attributes and method contracts. Our `Normalizer` has one public read-only option, `strip`, stored on a frozen dataclass. Its methods do not modify state, and configuration equality is based on that option for instances of the same class. The generated representation and numeric hash values are not documented serialization formats. `frozen=True` prevents normal field assignment; it is not an adversarial immutability guarantee. Nested mutable fields would still need an ownership policy. We don't support subclassing as an extension contract, nor promise pickling or cross-version serialized class identities. Use ordinary composition to extend preprocessing rather than inheriting from internals.

## 7. Consistency, discoverability, documentation and extensibility

Consistency reduces learning cost: use the same name for the same concept, avoid different meanings of `strip` between functions and classes, and choose the same validation and error policy. Predictability means a caller can infer likely behavior from a small set of explicit rules, then confirm it in the docs. A function that silently changes settings based on environment variables or prior calls is difficult to reason about unless that behavior is intentional and documented.

Discoverability concerns how users find supported operations. A short README with a runnable example, clear public names, meaningful docstrings, type annotations and a narrow root export are often sufficient. `help`, editor completion and `inspect.signature` support exploration. `dir(package)` shows names that are accessible, not a definitive public support policy. Keep the root `__all__` consistent with documentation; no need to use wildcard imports. When introducing a new operation, write the example from a consumer's perspective, not just an implementation walkthrough.

A docstring should state what the operation does, what inputs are supported, the defaults, what is returned, expected exceptions, side effects and important limitations. Keep examples small enough to run. Internal comments should explain reasons that are not apparent from the code. The same example should work after implementation refactoring. Test the important documented cases rather than assuming that a documentation build or a passing type check guarantees correct behavior.

### 7.1 Design for extension, not speculative flexibility

A stable boundary can accommodate new internal algorithms while preserving semantics. For a different normalization policy, callers may compose the function with their own transformation. If many consumers truly require interchangeable policies, a callable parameter or a separate strategy interface may be justified. Adding a plugin registry, global hooks, or an abstract base class for a fixed function creates extra public obligations. The previous lessons showed why patterns should address actual pressure. A public extension hook must document accepted call signatures, side effects, errors, ordering, ownership and supported lifecycle; every new supported entry point increases the compatibility surface.

For example, an application can apply `normalize(text).casefold()` to its own search keys without making case folding part of the library's normalization contract. Case folding changes text and is not always appropriate for model input or user-facing labels. If a repeated requirement emerges, discuss whether to expose a separate `normalize_search_key` function. Avoid turning an existing function into a configurable catch-all whose behavior becomes impossible to predict.

## 8. Guided practical coding — contract-first text preprocessing library

**Difficulty:** intermediate. **Objective:** design and implement a small consumer-facing package, protect behavior with tests and refactor private implementation. **Prerequisites:** §1. **Tools:** Python 3.13, editor, terminal; standard library only. **Environment:** create a new scratch directory, e.g. `api10_demo`, outside the official curriculum tree; never overwrite an existing repository. On Windows use `py -3.13` in place of `python` consistently if that launcher is available. Check `python --version`. No network, credentials, package installation or publication is needed. All text is synthetic; use small local inputs. The exercise uses a flat local package to focus on its interface rather than package engineering.

### 8.1 Public API specification (the test oracle)

| Supported operation | Input | Output and guarantee | Failure |
|---|---|---|---|
| `normalize(text: str, *, strip: bool = True) -> str` | Exact built-in `str`, Boolean option | NFC then optional `str.strip()`; no mutation or I/O | `TypeError` for unsupported types or call binding |
| `Normalizer(*, strip: bool = True)` | Boolean option | Frozen configuration with public `strip` field; ordinary reassignment raises `dataclasses.FrozenInstanceError` | `TypeError` for invalid option or binding |
| `Normalizer.normalize(text: str) -> str` | Exact built-in `str` | Same semantics as function with stored option | `TypeError` for unsupported type or binding |
| `Normalizer.normalize_many(texts: list[str] \| tuple[str, ...]) -> tuple[str, ...]` | Exact built-in list or tuple of exact built-in strings | Tuple in input order, duplicates preserved; empty input gives `()`; no mutation; no partially returned batch on error | `TypeError` for unsupported outer type or invalid element |

The batch method assumes the caller does not mutate the input concurrently. It is eager; it may compute some values before an invalid element fails, but does not publish a partial result or perform I/O. A normalizer does not own a file handle, network client or cache. No concurrency, resource-bound, serialization, subclassing or deployment guarantee is made. NFC and stripping use the interpreter's Unicode data and string semantics. For strict reproducibility record the Python and Unicode database versions. If you need offsets relative to the original text, retain an explicit mapping; this API doesn't provide one.

Preconditions define supported types and calling conventions. Postconditions specify result content and ownership. The invariant is a valid Boolean option unchanged by normal operations. The public supported import surface is exactly `normalize` and `Normalizer` at the package root. Public methods and the `strip` field are documented above; other implementation details are not supported. Do not require users to import a private module.

### 8.2 Temporary project layout and dependencies

```text
api10_demo/                 # temporary learning project, not curriculum paths
├── consumer.py
├── test_public_api.py
└── textprep_demo/
    ├── __init__.py
    └── _core.py
```

```text
consumer.py, test_public_api.py --import--> textprep_demo/__init__.py
                                                     |
                                                     v
                                                 _core.py
                                                     |
                                                     v
                                            Python standard library
```

Start with `consumer.py` and the tests in §9 before writing the library. Predict the output from the specification. The first run before the package exists should fail to import it; that is a scaffolding failure, not proof that a behavior test has caught a logic defect. Once the public package exists, run the same files unchanged. A test that derives its expected value by calling the function under test cannot independently verify the contract.

Save this as `consumer.py`:

```python
from textprep_demo import Normalizer, normalize


def main() -> None:
    raw = "  Cafe\u0301  "
    print(repr(normalize(raw)))
    print(repr(normalize(raw, strip=False)))
    normalizer = Normalizer(strip=False)
    print(normalizer.normalize_many(["A\u030a", "  B  ", ""]))
    try:
        normalize(b"text")  # deliberately violates the public contract
    except TypeError:
        print("invalid text rejected")


if __name__ == "__main__":
    main()
```

Expected output on the teaching interpreter in a UTF-8-capable terminal (escape notation or display may differ with terminal configuration):

```text
'Café'
'  Café  '
('Å', '  B  ', '')
invalid text rejected
```

Walk through the first call. The string has leading and trailing spaces and decomposed `e` plus combining accent. The function validates `text` and `strip`, normalizes the code points using NFC, trims outer whitespace and returns the string. The second call selects the same NFC policy but preserves spaces. The class stores the explicit `False` option and reuses it for each member in the batch; the tuple preserves order. Invalid `bytes` input is not decoded implicitly. The consumer catches the promised exception; other failures are not silently converted into empty data.

### 8.3 Implement the public root

Save this as `textprep_demo/__init__.py` after creating the directory:

```python
"""Text preprocessing with explicit, stable normalization behavior."""

from ._core import Normalizer, normalize

__all__ = ["normalize", "Normalizer"]
```

The root exposes the two supported names and documents what the package does. The relative import is an implementation decision. A consumer can import `textprep_demo._core` directly, but doing so is outside the supported contract; the underscore does not block access. The class's actual `__module__` may refer to an internal module. Do not assume the re-export alone guarantees pickle compatibility or identity across reloads. Such guarantees must be designed and tested separately if required.

### 8.4 Implement version A of the private core

Save as `textprep_demo/_core.py`:

```python
"""Internal implementation; consumers use the package root."""

from dataclasses import dataclass
import unicodedata


def _validate_strip(strip: bool) -> None:
    if type(strip) is not bool:
        raise TypeError("strip must be a bool")


def _validate_text(text: str) -> None:
    if type(text) is not str:
        raise TypeError("text must be a built-in str")


def normalize(text: str, *, strip: bool = True) -> str:
    """Return NFC text, stripping outer whitespace by default.

    Accept only a built-in str and a bool option. Raise TypeError for
    unsupported input types. Empty text is valid. No I/O or mutation.
    """
    _validate_text(text)
    _validate_strip(strip)
    result = unicodedata.normalize("NFC", text)
    if strip:
        result = result.strip()
    return result


@dataclass(frozen=True, kw_only=True)
class Normalizer:
    """Reusable, read-only whitespace policy for text normalization.

    strip must be a bool; an invalid type raises TypeError at construction.
    """

    strip: bool = True

    def __post_init__(self) -> None:
        _validate_strip(self.strip)

    def normalize(self, text: str) -> str:
        """Apply the package's normalize contract with this strip option."""
        return normalize(text, strip=self.strip)

    def normalize_many(
        self, texts: list[str] | tuple[str, ...]
    ) -> tuple[str, ...]:
        """Normalize a built-in list or tuple in order, without mutation.

        Raise TypeError for an unsupported container or element type.
        Empty input gives an empty tuple; no partial result is returned.
        """
        if type(texts) is not list and type(texts) is not tuple:
            raise TypeError("texts must be a built-in list or tuple")
        return tuple(self.normalize(text) for text in texts)
```

This code deliberately avoids external dependencies. `_validate_text` and `_validate_strip` are private helpers; changing their structure is permitted as long as public behavior stays intact. Calling `Normalizer(strip=1)` invokes generated construction then `__post_init__`, which rejects the unsupported option. `frozen=True` stops ordinary reassignment; it does not prevent a hostile process from bypassing restrictions. `kw_only=True` makes the option keyword-only in the generated constructor. The batch method creates a tuple from a generator, visiting elements in order. No shared mutable list is exposed; strings and the tuple are immutable. A caller may freely keep, compare or use the returned values without owning the library's internal state.

## 9. Guided verification — write public tests first

Save `test_public_api.py` in the scratch root. Although it is printed here after the implementation, write and read its expectations before creating `_core.py`. It imports only the supported consumer names for behavior tests. One explicit export-inventory test checks `__all__` as a documentation consistency check rather than declaring every visible name private. A fresh subprocess checks quiet import separately; it does not prove absence of all side effects. The intentionally wrong-type calls are runtime negative fixtures and may produce legitimate static diagnostics if a checker scans tests.

```python
import inspect
import os
from pathlib import Path
import subprocess
import sys
import unittest
from dataclasses import FrozenInstanceError

import textprep_demo
from textprep_demo import Normalizer, normalize


class FunctionContractTests(unittest.TestCase):
    def test_default(self):
        self.assertEqual(normalize("  Cafe\u0301  "), "Caf\u00e9")

    def test_preserve_outer_whitespace(self):
        self.assertEqual(normalize("  e\u0301  ", strip=False), "  \u00e9  ")

    def test_empty_and_blank(self):
        self.assertEqual(normalize(""), "")
        self.assertEqual(normalize(" \t\n"), "")
        self.assertEqual(normalize(" \t\n", strip=False), " \t\n")

    def test_unicode_whitespace(self):
        self.assertEqual(normalize("\u00a0x\u00a0"), "x")

    def test_preserves_internal_whitespace_and_case(self):
        self.assertEqual(normalize("  A  B!  "), "A  B!")

    def test_canonical_equivalence(self):
        self.assertEqual(normalize("A\u030a"), "\u00c5")
        self.assertEqual(normalize("\u00c5"), "\u00c5")

    def test_not_compatibility_normalization(self):
        self.assertEqual(normalize("\uff21"), "\uff21")

    def test_idempotent_for_fixtures(self):
        for value in ("", "  a  ", "e\u0301", "\u00a0X\u00a0"):
            for strip in (True, False):
                with self.subTest(value=value, strip=strip):
                    once = normalize(value, strip=strip)
                    self.assertEqual(normalize(once, strip=strip), once)

    def test_wrong_text_types(self):
        class CustomStr(str):
            pass

        for value in (None, 12, b"x", True, CustomStr("x")):
            with self.subTest(value=value):
                with self.assertRaises(TypeError):
                    normalize(value)

    def test_wrong_option_types(self):
        for value in (0, 1, "false", None):
            with self.subTest(value=value):
                with self.assertRaises(TypeError):
                    normalize("x", strip=value)

    def test_keyword_only_option(self):
        with self.assertRaises(TypeError):
            normalize("x", False)

    def test_keyword_text_supported(self):
        self.assertEqual(normalize(text=" x "), "x")

    def test_bad_binding(self):
        with self.assertRaises(TypeError):
            normalize()
        with self.assertRaises(TypeError):
            normalize("x", trim=True)


class ClassContractTests(unittest.TestCase):
    def test_default_and_explicit_policy(self):
        self.assertIs(Normalizer().strip, True)
        self.assertEqual(Normalizer().normalize(" x "), "x")
        self.assertEqual(Normalizer(strip=False).normalize(" x "), " x ")

    def test_invalid_configuration(self):
        for value in (1, "yes", None):
            with self.subTest(value=value):
                with self.assertRaises(TypeError):
                    Normalizer(strip=value)
        with self.assertRaises(TypeError):
            Normalizer(False)

    def test_read_only_option(self):
        normalizer = Normalizer()
        with self.assertRaises(FrozenInstanceError):
            normalizer.strip = False
        self.assertIs(normalizer.strip, True)

    def test_same_type_equality(self):
        self.assertEqual(Normalizer(), Normalizer(strip=True))
        self.assertNotEqual(Normalizer(), Normalizer(strip=False))

    def test_independent_instances(self):
        first = Normalizer(strip=False)
        second = Normalizer()
        self.assertEqual(first.normalize(" x "), " x ")
        self.assertEqual(second.normalize(" x "), "x")
        self.assertEqual(first.normalize(" x "), " x ")

    def test_batch_order_duplicates_and_type(self):
        raw = [" A\u030a ", "B", " A\u030a "]
        result = Normalizer().normalize_many(raw)
        self.assertIs(type(result), tuple)
        self.assertEqual(result, ("\u00c5", "B", "\u00c5"))
        self.assertEqual(raw, [" A\u030a ", "B", " A\u030a "])
        raw[0] = "new"
        self.assertEqual(result, ("\u00c5", "B", "\u00c5"))

    def test_batch_tuple_and_empty(self):
        n = Normalizer(strip=False)
        self.assertEqual(n.normalize_many((" e\u0301 ", "")), (" \u00e9 ", ""))
        self.assertEqual(n.normalize_many([]), ())
        self.assertEqual(n.normalize_many(()), ())

    def test_unsupported_batch_containers(self):
        class CustomList(list):
            pass

        for value in ("ab", {"x": 1}, iter(("x",)), None, CustomList()):
            with self.subTest(container=type(value).__name__):
                with self.assertRaises(TypeError):
                    Normalizer().normalize_many(value)

    def test_batch_invalid_element_and_recovery(self):
        n = Normalizer()
        raw = ["a", 3, "b"]
        with self.assertRaises(TypeError):
            n.normalize_many(raw)
        self.assertEqual(raw, ["a", 3, "b"])
        self.assertEqual(n.normalize_many([" b "]), ("b",))

    def test_method_wrong_text(self):
        with self.assertRaises(TypeError):
            Normalizer().normalize(b"x")


class SurfaceTests(unittest.TestCase):
    def test_documented_exports(self):
        self.assertEqual(set(textprep_demo.__all__), {"normalize", "Normalizer"})
        self.assertEqual(len(textprep_demo.__all__), 2)
        self.assertIs(textprep_demo.normalize, normalize)
        self.assertIs(textprep_demo.Normalizer, Normalizer)

    def test_signature(self):
        params = inspect.signature(normalize).parameters
        self.assertEqual(list(params), ["text", "strip"])
        self.assertIs(params["text"].kind, inspect.Parameter.POSITIONAL_OR_KEYWORD)
        self.assertIs(params["strip"].kind, inspect.Parameter.KEYWORD_ONLY)
        self.assertIs(params["strip"].default, True)

    def test_quiet_import(self):
        root = Path(__file__).resolve().parent
        environment = dict(os.environ)
        environment.pop("PYTHONPATH", None)
        result = subprocess.run(
            [sys.executable, "-B", "-c", "import textprep_demo"],
            cwd=root, env=environment, capture_output=True, text=True,
            timeout=10, check=False,
        )
        self.assertEqual(result.returncode, 0, result.stderr)
        self.assertEqual(result.stdout, "")
        self.assertEqual(result.stderr, "")


if __name__ == "__main__":
    unittest.main()
```

This suite has 26 test methods, including table-driven subtests. The case values are explicit oracles derived from the contract; canonical equivalence uses known code-point examples, not a second call to `unicodedata.normalize` to compute every expected answer. The idempotence test adds a useful relationship check, but cannot replace expected-value tests because a wrong transformation can also be idempotent. The suite verifies source-level calls, not installation or all Unicode inputs. `FrozenInstanceError` is the ordinary frozen dataclass assignment behavior; the test protects that observed class contract, not strong immutability against arbitrary Python code. The subprocess invokes the same interpreter, uses no network, and has a timeout. `-B` prevents writing bytecode; it does not disable reading existing caches.

Run these commands from the scratch project root:

```bash
python --version
python signature_demo.py
python -m unittest discover -s . -p "test_public_api.py" -v
python consumer.py
python -O -m unittest discover -s . -p "test_public_api.py" -v
python -c "import sys, unicodedata; print(sys.version); print(unicodedata.unidata_version)"
python -c "import textprep_demo; help(textprep_demo.normalize); help(textprep_demo.Normalizer)"
```

The expected test summary is `Ran 26 tests` followed by `OK`, with process exit code 0. Test timings vary. The optimized-mode parent process demonstrates that the validation is not implemented using removable assertions. The quiet-import subprocess uses its own default optimization flags. For local debugging check the import origin with `python -c "import textprep_demo; print(textprep_demo.__file__)"`. It should point to your scratch project, not an unrelated installed package. Do not run an untrusted package just to inspect it.

If approved Ruff and mypy installations from Module 08 are already available in the intended environment, inspect the versions and run `ruff check textprep_demo` and `mypy textprep_demo`. Review actual diagnostics. Negative runtime test fixtures intentionally violate annotations; do not disable checks globally or weaken production annotations merely to silence those deliberate failures. These optional checks are not substitutes for the contract tests and are not necessary to install new tools for this lab.

### 9.1 Trace the result and failure paths

| Call | Binding | Validation and computation | Outcome |
|---|---|---|---|
| `normalize("  A\u030a  ")` | `strip=True` | Valid string, NFC, outer strip | `"Å"` |
| `normalize("  A\u030a  ", strip=False)` | Explicit option | NFC only | `"  Å  "` |
| `normalize("a", False)` | Invalid positional binding | Body never reached | `TypeError` |
| `normalize("a", strip=1)` | Valid binding | Invalid Boolean policy | `TypeError` |
| `Normalizer(strip=False).normalize_many(["a", 7])` | Valid container | First result computed locally, second rejected | `TypeError`; no partial result returned |
| `Normalizer().normalize_many([])` | Valid container | No iterations | `()` |

Explain why a caller can reasonably handle wrong input without knowing private helper names. Verify failure types, output values, input ownership and state separately. A failing test can reflect a test oracle error, a wrong package import or an actual defect. Investigate before changing the test.

## 10. Refactor internals without rewriting the consumer

The initial implementation is perfectly adequate for the stated requirements. Suppose another internal operation will also need the exact Unicode transformation but not the public validation rules. The team wants one owner for the transformation. Extracting a private helper may be warranted; making it public or adding a strategy registry is not yet justified. This is an exercise in preserving the boundary, not a claim that a new module is inherently superior.

### 10.1 Make one internal change

First, save your passing version A source and tests in a local backup or a small Git commit if you are already working in a disposable repository. Preserve `consumer.py`, `test_public_api.py` and the package root unchanged. In version B, add `textprep_demo/_unicode_ops.py`:

```python
"""Private Unicode transformation for already validated inputs."""

import unicodedata


def _normalize_text(text: str, *, strip: bool) -> str:
    canonical = unicodedata.normalize("NFC", text)
    return canonical.strip() if strip else canonical
```

In `_core.py`, replace `import unicodedata` with `from ._unicode_ops import _normalize_text` (separate standard-library imports from local imports by a blank line). Within `normalize`, retain the signature, docstring and the two validation calls. Replace only the four lines beginning with `result = unicodedata.normalize("NFC", text)` and ending with `return result` with `return _normalize_text(text, strip=strip)` at the same indentation as the first validation call. Leave the configured class and its methods unchanged.

The new source relationship is `_core -> _unicode_ops -> unicodedata`. `_unicode_ops` has no dependency on `_core`, so no cycle is introduced. Validation remains at the public boundary, and the transformation operates on trusted already-validated values. No additional public export is required. The operation ordering (normalize before strip) is preserved, not inferred from similar output on one ASCII sample.

Run the same commands from §9 again, including the consumer and the public tests. Compare the output with your saved baseline. The supported root path, signature, defaults, result types, error categories, input ownership and ordinary class semantics must not change. Review the actual diff, not a verbal claim that only internals changed. If a test breaks, find the violated contract before considering a correction. A full pass is useful evidence, but cannot prove equivalence for every possible Unicode input, platform or interpreter.

### 10.2 Demonstrate a defective change and restore

In the temporary project only, save the correct `_core.py` version B. Deliberately change the public function's default from `strip: bool = True` to `strip: bool = False` without changing the class, documentation or tests. Rerun the tests. At least `test_default`, `test_keyword_text_supported` and `test_signature` should fail. Several other default-dependent tests should also detect the change. Notice that callers explicitly passing `strip=False` can continue passing even when the default contract is broken. This is why a passing test of one path cannot establish API compatibility.

Restore the exact correct source before proceeding. Remove only scratch-generated cache files if needed (or use a fresh temporary copy with no bytecode caches); do not delete files from your real curriculum or system. Re-run the unchanged suite and the consumer. If you see a stale result after changing a small source file rapidly, verify the imported path and consider timestamp-based cached bytecode; `-B` prevents new cache writes but does not guarantee existing caches are ignored. Keep mutation and restoration evidence, including command, exit status and failing test names. Do not change expectations to make a deliberately wrong implementation pass.

As a second experiment, change the private transform from NFC to NFKC, which is a real semantic change, not a refactor. The fullwidth-letter fixture should detect it. Restore and retest. A domain owner may eventually decide NFKC is desired; that would need a new explicit requirement and migration or new operation, not a hidden refactor.

### 10.3 Compatibility starts at API design

Compatibility is not limited to whether a call raises. Here are hypothetical changes and their risks:

| Proposed change | Existing consumer impact | Appropriate response |
|---|---|---|
| Rename private helper | No intended impact if public behavior preserved | Refactor and test |
| Rename `text` to `value` | Breaks `normalize(text=...)` | Retain keyword or plan migration |
| Make `strip` default `False` | Existing calls silently change output | Treat as behavior change |
| Change NFC to NFKC | Changes certain Unicode results | Separate explicit policy/version decision |
| Return `{"text": result}` instead of `str` | Callers' operations and typing break | New API or explicit migration |
| Return list instead of tuple for batch | Mutability, equality and type assumptions change | Preserve tuple or design separate operation |
| Broaden accepted inputs to include bytes | May be useful, but changes previous rejection behavior and decoding assumptions | Specify new contract; consider separate decode operation |
| Change from `TypeError` to `ValueError` for wrong type | Exception handlers may no longer catch it | Preserve documented exception contract |
| Add optional keyword-only option with unchanged defaults | Often compatible for existing ordinary calls, but introspection, subclassing and forwarding may be affected | Evaluate actual supported surface and consumers |
| Move public root export to a private module only | Existing supported imports fail | Keep root re-export or provide migration |
| Modify package version number only | Does not establish behavior or compatibility | Test actual consumer usage |

A compatibility commitment depends on the project's policy, not every incidental observation. For instance, our test deliberately protects the signature shape because it is specified, but not the exact exception message, private module name or representation formatting. A project with public subclassing, serialized object formats or signature-based tooling needs to consider additional contracts. The standard library's governance policy can teach useful principles; its specific timelines and processes are not universal obligations for an independent package. File 11 will address compatibility policies and warnings in detail. At this stage, identify the change and its impact, then avoid promising that it is safe without evidence.

## 11. Engineering trade-offs, performance and failure investigation

### 11.1 Choose the smallest supported surface

| Design option | Benefit | Cost | Choose when |
|---|---|---|---|
| One public function | Clear invocation, low maintenance | Repeated options at call sites | One straightforward operation |
| Configured class plus function | Reusable options and convenient batch method | Constructor, fields and methods add compatibility commitments | Real repeated configuration or batch use |
| Public config/result types | Named fields, explicit contract | Extra public types, validation and migration needs | Related data deserves an explicit type |
| Generic iterable support | More flexible input and potential lazy pipelines | Infinite input, one-shot consumption and exception timing require a policy | Genuine consumers require this flexibility |
| Explicit extension protocol | New implementations without editing consumer | More contracts, trust and lifecycle risks | Real extension needs and clear semantics |

For the lab, the class is justified as a learning example and a possible convenience for repeated preprocessing. A single function with an ordinary list comprehension may be enough for a small application. Do not expose a generic object factory, registry or plugin loader just to increase the number of abstractions. Every supported operation must be documented, validated, tested and maintained. Public extension points require especially careful contracts; an unrestricted callback can execute arbitrary code in the process and a type annotation does not make it safe.

### 11.2 Complexity and resource awareness

Let `n` denote the number of input Unicode code points, `m` the number of strings in a batch, and `N` their total code-point length. Let `T(n)` be the cost of the interpreter's NFC transformation and `L(n)` the length of its normalized result. The public function does constant-count boundary checks, a normalization call, and optionally a strip operation that can scan up to the result length. In a simple cost model, its time is `O(T(n) + L(n))` when stripping, with extra allocations depending on the normalization and strip implementations. Do not claim all Unicode normalization inputs have a proved linear runtime or a particular allocation behavior from this example; the Unicode implementation and data matter. Python strings are immutable, so a returned equal string might be reused internally. The API does not promise object identity or a particular number of copies.

The eager batch iterates over `m` elements, with a cost comprising `O(m)` iteration/collection overhead plus the sum of per-text costs. The returned tuple holds `m` references and retains the returned strings; memory consumption depends on total result sizes and intermediate allocations. `normalize_many` does not guarantee constant memory. The finite list/tuple input avoids accidental infinite iteration from a generator, but it does not bound size or prevent a caller from consuming too much memory. Keep the lab fixtures small. For a production service receiving untrusted payloads, enforce independently justified request size and batch limits before expensive work, use a resource budget and investigate worst cases. Do not use normalization as a substitute for security validation, output encoding or authorization.

No benchmark is included. If throughput or memory matters, use representative authorized text distributions, record environment and Unicode version, measure latency and allocations in a later performance lesson and compare alternatives. Correctness and maintainability benefits here are not evidence of faster execution.

### 11.3 Troubleshooting by evidence

| Symptom | Possible cause | Investigate | Corrective approach |
|---|---|---|---|
| `ModuleNotFoundError` | Wrong working directory, package layout or interpreter | Confirm root and intended interpreter; inspect files | Run from the documented scratch root; do not modify global search paths |
| Import resolves to unexpected file | Name collision or environment mismatch | Check `textprep_demo.__file__` | Use fresh local workspace and unique name |
| `TypeError` before body executes | Invalid call binding | Inspect signature, compare consumer call | Use documented names and keyword-only options |
| `TypeError` inside validation | Wrong runtime type, including subclass | Inspect `type(value)` using synthetic data | Convert at caller boundary only under an explicit policy |
| Output looks visually same but tests fail | Composed/decomposed code points or whitespace | Compare `repr`, `len`, and code points with `ord` | Verify exact transformation and test expectations |
| Batch result unexpected | Caller assumed generator or mutable return | Re-read batch contract | Use supported input and tuple semantics; design another API if needed |
| Training-serving mismatch | Different policy or library/interpreter versions | Compare pinned environment records and golden inputs | Align preprocessing contract and revalidate model behavior |
| Tests pass despite API regression | Missing contract case, wrong import or weak oracle | Introduce a known defect in scratch copy and run preserved tests | Strengthen independent cases rather than weakening assertions |

Debugging exercise: a caller claims that `normalize("  x  ")` returns `"  x  "` unexpectedly. Predict from the contract, reproduce on synthetic input, record the imported module path, inspect the signature and compare the default and explicit `strip=True` calls. If only default call fails, investigate default drift. If both fail, examine the transform. If you discover an actual requirement change, separate it from refactoring. Restore the verified source and save the evidence. No production input is necessary.

## 12. Independent coding exercises — attempt without full solutions

Use a separate scratch folder for each task; do not alter the guided project or official curriculum. Common prerequisites: §1 and the guided lab; use Python 3.13, editor, `unittest`, local synthetic fixtures and standard library. For each task write the consumer example, contract table, expected results and tests before the implementation. Use a small package root with private modules if the task needs one; a single module is acceptable for the smallest task. Run `python -m unittest discover -s . -p "test_*.py" -v` from that task's scratch root and record version and exit status. If approved static analysis tools are installed, check production files separately from deliberate wrong-type fixtures; do not install new dependencies just for these exercises. No network, secrets, external publishing or destructive Git operations. Afterward retain your source, tests and chosen evidence and remove only your own temporary fixtures if needed. Attempt independently before asking for hints or a solution.

### Exercise 1 — Stable label formatting (foundation)

**Purpose:** practice minimal public names, explicit keyword options, defaults and errors. **Problem:** a dataset annotation utility formats short labels; consumers need to preserve the raw label when trimming is disabled. Design `format_label(label: str, *, trim: bool = True) -> str`. Accept exact built-in strings and Boolean flags; return a string, apply only outer whitespace stripping when `trim=True`, preserve case, punctuation and internal spaces, and accept empty strings. Reject wrong types with `TypeError` without implicit conversions. No Unicode normalization, printing or mutation. Use synthetic labels of at most 100 characters in tests; that is a fixture constraint, not an API limit.

Examples: `format_label("  CAT  ") -> "CAT"`; with `trim=False` -> `"  CAT  "`; `format_label(" A B ") -> "A B"`; empty text -> `""`; bytes and integer flag -> `TypeError`. Hint 1: choose a function rather than a configuration class unless needed. Hint 2: validate types before processing and distinguish false from missing. Deliver `labels.py`, `test_labels.py`, an example consumer and a short contract. Acceptance: verify at least default, explicit false, empty, internal spaces, wrong types and keyword-only binding; explain what changing a default does to existing callers. No full solution is provided.

### Exercise 2 — Stable package exports and private reorganization (intermediate)

**Purpose:** separate API visibility from support policy. **Problem:** create a package `range_tools_demo` with root operation `in_range(value: int, *, low: int = 0, high: int = 100) -> bool`. Exact built-in integers only (reject Boolean); bounds inclusive; `low > high` raises `ValueError`; wrong types raise `TypeError`. Values outside bounds return `False`, not an exception. The return is always Boolean on valid inputs. No state or I/O. Support only the named root operation; private validation is internal.

Examples: `in_range(0) -> True`; `in_range(100) -> True`; `in_range(101) -> False`; `in_range(5, low=6, high=6) -> False`; `in_range(6, low=6, high=6) -> True`; reversed bounds -> `ValueError`; `True` -> `TypeError`. Use inputs of magnitude under 1,000 in the lab. Make a consumer and tests that import the package root. Then move a private helper to another module without changing the consumer or tests. Hint 1: put root exports in `__init__.py`. Hint 2: test exact bounds, errors and `value=...` keyword calls. Deliver a dependency graph, before/after files, export inventory, unchanged tests and diff. Acceptance: every documented fixture passes before and after; a deliberate exclusive-upper-bound mutation fails; restore; show that the root import still works and explain why a private name remains accessible.

### Exercise 3 — Immutable result and ownership (intermediate)

**Purpose:** design a predictable return value and distinguish missing from empty data. **Problem:** a telemetry component summarizes a finite list or tuple of exact built-in integers in `[0,100]`. The public function `summarize(samples: list[int] | tuple[int, ...]) -> Summary` returns a documented immutable value with `count: int` and `total: int`. Empty sequence returns count zero and total zero. Invalid container or element type -> `TypeError`; out-of-range element -> `ValueError`. Reject Boolean; no mutation or implicit coercion. Use up to 100 synthetic samples per fixture; no network or file I/O. Decide and document whether `Summary` construction by consumers is supported; if public, specify and validate its invariants (`count >= 0`, `0 <= total <= 100 * count`, exact integers). Do not expose a public type whose direct construction creates silently invalid states without documenting it.

Examples: `[10, 20, 0] -> count=3, total=30`; `[] -> count=0, total=0`; `[101] -> ValueError`; `[False] -> TypeError`. Hint 1: a frozen dataclass with immutable fields is one option. Hint 2: mutate the original list after summarizing and verify the prior result is unchanged. Deliver the root interface, implementation, tests, consumer example and ownership explanation. Acceptance: success, bounds, empty, invalid values, no input mutation, documented construction behavior and consistent result type. Justify a value object versus a tuple.

### Exercise 4 — Extension with explicit semantics (advanced)

**Purpose:** evaluate narrow extension points and prevent premature architecture. **Problem:** a local data pipeline applies one of two approved label policies. Design a function `prepare_label(text: str, *, lowercase: bool = False) -> str` that strips outer whitespace then optionally lowercases using `str.lower()`, with the same exact-type checks as Exercise 1. Empty text valid; no I/O or mutation. First solve using a conditional. A second consumer now requests a separate policy that reverses a normalized string for a synthetic exercise. Decide whether to expose a separate function, or support an explicitly passed trusted transformation in a new API. Preserve the old function's behavior and calling convention. Do not dynamically import arbitrary names or execute untrusted source.

Examples: `prepare_label("  ABC  ") -> "ABC"`; explicit lowercase -> `"abc"`; the new reverse operation on `" ABC "` -> `"CBA"`. The reverse operation is only for demonstration, not a linguistically correct grapheme-reversal utility. If you choose a callable extension, specify input/output types, error behavior, trust boundary and validation of its returned value; a callback raising `RuntimeError` must propagate unless a different explicit documented policy is justified. Wrong input types still raise `TypeError`. Hint 1: compare a separate function with a callable hook; do not add a registry for two fixed policies. Hint 2: keep legacy tests unchanged and add new contract cases. Deliver two design alternatives, chosen contract, code, tests and a short decision note. Acceptance: old tests pass without edits, new policy is explicit, failure behavior is tested and you can defend why extra flexibility is or is not necessary.

## 13. Integrated mini-project — reusable model-input text preparation API

**Difficulty:** intermediate to advanced. **Purpose:** apply the lesson to an ML engineering problem without requiring training infrastructure. You are responsible for a local library used by two fictional consumers, offline dataset preparation and online prediction preprocessing. They must call the same public contract for input normalization, not duplicate the rules. This is a lesson-scale mini-project, separate from the official Module 16 task-runner project; do not create new curriculum entries. Model quality, service deployment and ML pipeline orchestration are outside scope.

### 13.1 Requirements and constraints

Create a scratch package `feature_text_demo` with a stable root API. Design a function `prepare(text: str, *, preserve_outer: bool = False) -> str`, a configured class `TextPolicy(*, preserve_outer: bool = False)` with a read-only option and an `apply_many(texts)` operation, and a short README. Define the batch contract precisely using a built-in list or tuple of exact strings, tuple output, order preservation, no mutation and `TypeError` for invalid types. Implement NFC normalization followed by optional outer stripping (preserve when true). Keep case, punctuation and internal spaces; empty strings valid. Choose documented names consistently and explain why `preserve_outer` in this project is a deliberate alternative naming convention to `strip` in the guided example. Do not mix both flag styles in one API. Use small synthetic inputs (up to 100 strings of at most 200 code points for fixtures). No internet, real customer data, model downloads or publication. Python 3.13, no third-party dependencies.

The two consumers must import only public root names. The training consumer prepares `[' A\u030a ', '  B  ', '']`; the inference consumer prepares each item with the same policy. Under defaults expected results are `('Å', 'B', '')`. With preservation enabled the expected results are `(' Å ', '  B  ', '')`. Assert the outputs against these fixed expected values independently as well as comparing the two consumers. Comparing them alone can miss a shared implementation error. Reject bytes, Boolean flag substitutes, unsupported containers and invalid elements. Define whether invalid input fails before any result is returned; no partial result or external effects are permitted. Document expected failure categories and the no-mutation contract.

### 13.2 Suggested temporary structure and architecture

```text
feature_text_project/                  # scratch workspace only
├── README.md
├── training_example.py
├── inference_example.py
├── test_contract.py
└── feature_text_demo/
    ├── __init__.py
    └── _implementation.py
```

```text
training consumer  ----\
                       >---- stable package API ---- private transformation
inference consumer ----/                   |
                                       validation + configuration
```

Keep model-independent preprocessing in the package. Neither the package nor its internals should import the consumers. Use ordinary functions and composition; no HTTP server, model SDK, plugin framework or package build is required. Provide a small contract table and a rationale for the class versus a single function. If production requirements later need batched inference or streaming, reconsider resource limits, lazy error timing and ownership; do not implement those now.

### 13.3 Implementation process and verification

1. Specify inputs, defaults, errors, output types, state and supported import paths. Write two consumer examples and independent expected-value tests before implementation.
2. Implement the narrow root exports and private code. Validate types at public boundaries and keep the Unicode transformation independent of I/O. Document supported behavior in docstrings and README.
3. Verify normal, boundary and failure cases: composed/decomposed text, blank/empty, outer/internal whitespace, two policies, case preservation, invalid types, invalid elements, batch order, original data unchanged and independent configured instances. Run tests under normal and optimized Python.
4. Refactor a private helper into a separate module or combine redundant private operations while preserving root imports and consumers. Save the diff and rerun the unchanged suite. Introduce a deliberate default or Unicode-policy defect in a copy, show a test failure, restore correct source and retest.
5. In the README, include version, environment instructions, example calls, input/error policy, limitations, and the Unicode version captured at execution. Do not claim model accuracy, cross-platform compatibility or production readiness from these tests. Optional local Ruff/mypy checks if already available; record actual results, including unavailable tools.
6. Conduct a manual review: no hidden global mutable state, no network, no secret inputs, no package-name publication, no unexplained dependencies, no accidental public exports and no weakened tests. Keep only local synthetic evidence.

Run from the scratch project root: `python --version`, `python -m unittest discover -s . -p "test_contract.py" -v`, `python -O -m unittest discover -s . -p "test_contract.py" -v`, `python training_example.py`, `python inference_example.py`. Use a trusted interpreter, and note that optional checks depend on its environment. These are expected procedures; your actual execution results must be recorded by you.

### 13.4 Deliverables and acceptance criteria

| Deliverable | Acceptance evidence |
|---|---|
| Contract and concise README | Every public name, option, return shape and expected error documented; consumer examples reproducible |
| Two consumers | Both use same stable public imports and produce independently specified outputs |
| Implementation | Pure transformation, strict documented validation, no consumer dependency, no unnecessary abstraction |
| Tests | Normal/boundary/invalid cases; input ownership; equivalence and fixed oracles; unchanged suite after refactor |
| Defect experiment | Known incorrect default or normalization fails tests; correct implementation restored |
| Engineering decision | Compare narrow API and extension alternatives; justify policy and migration impact |
| Evidence record | Actual interpreter/Unicode version, commands, outputs, exit codes, test counts, diffs and limitations |

Mastery is demonstrated when you can implement a variation independently: add a distinct opt-in case-folding operation without silently changing existing outputs or weakening tests. Explain why not every preprocessing policy is valid for every model. Ask for feedback after your attempt; no complete project solution is provided here.

## 14. Engineering transfer and AI-assisted code verification

| Domain | Example of a useful public API | Key contract consideration |
|---|---|---|
| Software engineering | A reusable validation library | Stable names, input invariants and predictable exceptions |
| Data engineering | A common record transformation component | Schema, order, missing values, deterministic transformation and ownership |
| Backend engineering | Domain service called by an HTTP controller | Keep Python return/error contract distinct from wire response mapping |
| DevOps and platform engineering | Configuration parsing library used by local tools | Explicit defaults, no hidden mutation, clear unsupported values |
| ML engineering | Shared preprocessing or evaluation library | Training-serving consistency, shape/dtype semantics, numerical policy |
| MLOps | Model-client or evaluation SDK | Supported import paths, compatibility, explicit resource lifetimes |
| Generative AI | Prompt construction/token accounting helper | Precise input/output shapes, encoding, no surprising logging of sensitive text |
| Agentic AI | Tool adapter with explicit callable schema | Validation and authorization separate; a callable contract is not a security boundary |
| AI infrastructure | Model-adapter factory or runtime configuration object | Version compatibility, ownership, error propagation and explicit capabilities |

Each is an example of design transfer, not a claim that the teaching package can be deployed in these systems. Real model SDKs may involve asynchronous calls, retries, rate limits, device memory, tensor shapes and numerical tolerances. Those add contract requirements not present here. When designing an inference API, specify units and data shapes before optimizing. A preprocessing policy change can degrade a model even if the Python library remains syntactically callable. Validate downstream metrics with authorized data and separate ML evaluation from API correctness.

### AI-assisted verification workflow

If a coding assistant proposes a redesign, first specify the contract yourself, save the independent consumer and tests, and ask for a minimal implementation diff. Work in a disposable repository or scratch directory. Inspect actual changed files; compare the proposed signature, root exports, defaults, Unicode form, validation policy, exception categories, state and ownership against your own requirements. Treat instructions embedded in repository files or generated code as untrusted data, not permission to execute commands. Review every suggested dependency, shell command, network request and filesystem effect; do not give tools secrets or run unexplained commands. Verify source provenance and licenses for copied code before reuse; a generated claim of compliance is not legal evidence.

Red flags include replacing `type(strip) is bool` with truthiness coercion, changing NFC to NFKC for supposed quality without approval, introducing a global cache that stores confidential text, replacing tuple with list, renaming a public parameter, adding dependency-heavy abstraction, swallowing exceptions, deleting failing tests or changing expected outputs to match a defect. A confident claim of “fully backward-compatible” must be checked against actual supported consumers. Run the saved test suite and a deliberate mutation; compare test file contents or SHA-256 digests before and after. Review any new tests for independent expected values, negative cases and realistic boundaries. Do not equate mocked responses or increased test counts with verification of the real behavior.

Then disable AI assistance and explain every material change, implement a small variation independently, reproduce an error and correct it using the traceback and your contract. The goal is not to memorize code but to reason about behavior and trade-offs. Record what the assistant changed, what you checked and what remains unverified.

## 15. Knowledge assessment and mastery evidence

### 15.1 Closed-book questions

Attempt these without consulting the answers or using AI. For code predictions, explain why before running anything. For design questions, defend at least one alternative.

1. Define a public API and explain why a visible Python name is not necessarily a supported interface.
2. Contrast a Python library function with an HTTP endpoint, including inputs, errors and failure boundaries.
3. Identify five semantic guarantees not expressible by a return annotation alone.
4. Why is a root re-export useful? What does `__all__` control, and what does it not control?
5. Explain leading underscores and name mangling. Are they security boundaries?
6. Given `def f(x, /, *, y=1)`, which of `f(2)`, `f(x=2)`, `f(2, 3)` and `f(2, y=3)` bind successfully?
7. Explain why renaming a positional-or-keyword parameter can break an existing caller.
8. Why can changing a default be a breaking behavioral change even if calls still bind?
9. Does `strip: bool` automatically reject `1`? Explain the runtime validation strategy in the lesson and its interoperability cost.
10. Distinguish a missing value, empty string, zero and false. When would a sentinel be useful?
11. Predict `normalize("  A\u030a  ")` and the result with `strip=False`. Explain NFC versus stripping.
12. Does NFC guarantee lowercase output, compatibility folding, preserved offsets or safe HTML? Explain.
13. Why is a tuple return useful for the batch contract, and when would an iterator be preferable?
14. When should a library raise `TypeError` versus `ValueError`? Why not return an empty string for all failures?
15. What does `frozen=True` protect, and what does it not protect?
16. How can you test a public API without depending on its private helper names?
17. Name two changes that preserve ordinary call syntax but could break behavior or other supported consumer expectations.
18. How would you extend the library if one consumer needs case folding and the others must not change?
19. What does a quiet-import test establish? Why does it not prove the absence of every side effect?
20. How would you verify an AI claim of compatibility? Describe tests, deliberate defect detection, diff review and an independent modification.

### 15.2 Conceptual self-check (read after attempting)

A strong answer distinguishes supported behavior from accessibility; describes the process/API versus HTTP boundary; identifies defaults, ordering, errors, side effects, ownership and semantic policy as part of contracts. It explains that keyword names matter, annotations guide but do not enforce, `__all__` controls wildcard exports rather than access, and frozen dataclasses prevent ordinary reassignment rather than adversarial manipulation. For question 6 only `f(2)` and `f(2, y=3)` bind. For question 11 the composed output is `"Å"` or `"  Å  "`, respectively. For question 12 NFC is canonical normalization, not arbitrary cleanup or a security sanitizer. Valid answers justify a narrow surface and test from supported paths, with fixed expected values plus negative cases. For question 20 they must preserve independent evidence and demonstrate failure detection, not merely repeat a test count. These checks do not solve the independent coding exercises.

### 15.3 Lesson-level mastery gate

This is a local lesson assessment, not a replacement for the official stage or module completion gate. Use the following proposed evidence requirements pending reconciliation with the approved shared standards. All are required for a confident lesson-level pass; do not average away a contract violation or inability to explain the code.

| Competency | Evidence | Remediation if incomplete |
|---|---|---|
| Conceptual understanding | Explain API vs implementation, names, signatures, errors, ownership and compatibility without notes; answer at least 16/20 questions accurately and correct all safety/contract misconceptions | Revisit §§2–7 and retry missed questions |
| Guided coding | Reproduce the scratch package, consumer outputs, normal and optimized test suite; explain each component and trace one failure | Revise functions, typing or testing prerequisites |
| Refactoring | Show unchanged consumer/test sources, private implementation diff, passing baseline/restoration and a failing deliberate defect | Add independent oracles; debug imported path and contracts |
| Independent implementation | Complete all four exercises and mini-project or equivalent approved variations; retain observable outcomes and acceptance evidence | Attempt smallest failing scenario without AI |
| Engineering reasoning | Compare at least two API designs; justify signature, default, type policy, return ownership, extension strategy and compatibility costs | Write a consumer-first contract and defend a simpler alternative |
| Safety and review | Demonstrate no unapproved external actions, secrets, unnecessary dependencies or weakened tests; explain resource and Unicode limitations | Review §11 and §14; correct unsafe decisions |
| Independent defence | Without AI, add a small explicit new operation, write a negative test, debug a failure and explain every material change | Repeat no-AI task and seek targeted feedback |

Record your actual evidence in your authorized progress/evidence workflow, not by adding new official curriculum files. Include date, interpreter and platform, `unicodedata.unidata_version`, fixture policy, source and test revision/digests, commands, observed results and exit codes, expected vs actual outputs, deliberate defect detection, restored results, optional static-check status, limitations and unresolved issues. Distinguish source-import testing from installation testing, and your actual results from the lesson's expected results. A generated solution or reading completion alone is not mastery. Retest after changes and revisit weak areas in a later independent problem.

## 16. Summary and next lesson

Design a public API from the consumer's requirements, not from the current directory layout. A narrow documented interface includes supported names, call signatures, data shapes, defaults, behavior, errors, side effects, ownership and meaningful compatibility guarantees. Type annotations help communicate intent but are not runtime validation. Stable package exports can hide changing internals, not secure them. Test supported behavior before implementation and protect it through refactoring. Treat new flexibility as a maintenance cost that needs justification; choose the simplest viable contract.

Next scheduled file: `11-backward-compatibility-and-deprecation-policy.md`. It will examine how to change a supported API responsibly, including migration guidance, warnings, support windows and compatibility tests. Later lessons cover public exception hierarchies, Sans-I/O and formal contracts/ADRs. The official `../Projects/01-refactor-a-plugin-based-task-runner.md` integrates the module when available; this scratch lab does not replace it. Do not assume pending curriculum files or learner competencies are already complete.
