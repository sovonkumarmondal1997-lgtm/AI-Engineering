# Backward Compatibility and Deprecation Policy

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C04-Software Design, Architecture and Package Engineering/`  
**Module:** `16-Software-Design-Principles-Patterns-and-Library-API-Design/`  
**Subcategory:** `SC03-Public-API-Contracts-Compatibility-and-Library-Design/`  
**Lesson:** 11 (category position 32/77; module position 13/23)  
**Teaching baseline:** Python 3.13, standard library only.  
**Previous:** [Designing Public APIs](10-designing-public-apis.md) · **Next:** [Error Hierarchies for Libraries](12-error-hierarchies-for-libraries.md)

## 1. Purpose, prerequisites and learning progression

A library is not finished when its first version works. Other engineers build programs around its interface. The harder question is whether you can improve that library without making every existing consumer rewrite their code. This lesson teaches how to identify the contract that must survive, introduce a replacement alongside an existing interface, communicate the migration, and verify both old and new consumers. It also teaches when deliberately breaking compatibility is appropriate.

In the previous lesson you designed `textprep_demo`, a small library with `normalize(text, *, strip=True)` and a frozen `Normalizer`. Here you will evolve that exact public behavior. You will keep the existing learning file unchanged and construct three separate temporary source snapshots. The names and versions below are hypothetical; no packages will be installed or published.

### Prerequisite check

| You should already understand | Diagnostic | Remediation if unsure |
|---|---|---|
| 16.10 public API contracts | List inputs, outputs, errors and defaults of `normalize` | Re-read the preceding contract and tests |
| 08.06 dependency management and versioning | Explain what a range selects versus what a version policy promises | Revisit version clauses and SemVer |
| C01 functions and call binding | Why does `normalize("x", False)` fail? | Revise keyword-only parameters in Module 04 |
| C03 data models and typing | Why is `strip: bool` not runtime enforcement? | Revise Modules 10–11 |
| C02 exceptions and Module 09 testing | Explain the difference between expected `TypeError` and an unexpected error | Write an `assertRaises` test and run it |
| Module 16.14 refactoring | Explain why an unchanged signature can conceal changed behavior | Revisit characterization and contract tests |

Do not continue to the implementation until you can predict at least the default result, explicit `strip=False` result and invalid input behavior from the previous API. Study in order: §§2–7 theory, §§8–11 guided lab, §12 independent exercises, §13 mini-project, §§14–16 review and independent mastery. Budget 3–5 hours plus remediation; this is an estimate, not a gate.

By the end you should be able to write a compatibility matrix, identify breaking changes even when programs still run, design an explicit warning and migration policy, distinguish a warning from removal, and verify a staged rollout using unchanged consumer code and independently selected test cases.

## 2. The compatibility model

Backward compatibility is a relationship between a newer component and an existing consumer built against a previously supported contract. If the consumer upgrades the component without being rewritten, its supported uses should keep working within the stated compatibility policy. It is not the property of having an identical file or identical implementation. It is a claim scoped to versions, environments, usage and guarantees.

Think of a charger socket: replacing the electronics behind it is harmless if the plug and promised electrical behavior still match. A physically matching socket that supplies a different voltage is not compatible in the meaningful sense. Similarly, a Python function can accept the same calls but return incompatible values.

| Compatibility dimension | Question | Example of a break |
|---|---|---|
| Source | Can existing imports, function calls and class definitions still be used? | Renaming a keyword or removing a root export |
| Behavioral | Do those calls have the promised outcomes, errors and side effects? | Changing whitespace normalization while retaining the same signature |
| Data/configuration | Can existing stored records and settings still be interpreted? | Renaming a required JSON field |
| Environment | Can consumers still use the promised interpreter/dependency range? | Raising the minimum Python version without a migration plan |
| Binary | Can compiled artifacts still load with their promised ABI/platform? | Dropping a supported wheel tag; detailed in Module 22 |

Forward compatibility is a distinct question: can an older consumer interpret output from a newer producer? A new reader understanding old JSON is backward compatible for that reading operation; it tells us nothing about the old reader accepting new JSON. Similarly, compatibility of a new package with old client code does not imply an old package supports new client code.

### Public stability and the scope of a promise

A public API includes more than function names. Review the supported import paths, parameter names and kinds, required and optional values, default settings, accepted types, return types and shape, ordering, exception types, class construction and mutation rules, documented side effects, and any performance or security guarantees made explicitly. Include documented configuration and persistent formats. An internal helper with a leading underscore is ordinarily not an extension point; Python does not prevent a consumer importing it. Even if a consumer depends on a private name, assess the real migration cost rather than claiming every internal change is guaranteed safe or promising that private names will never change.

You cannot promise compatibility for every accidental observation (identity of a newly allocated string, exact traceback line, implementation ordering that was never guaranteed). Conversely, a documented guarantee cannot be dismissed as accidental simply because it is difficult to preserve. Investigate actual callers, documentation and tests; resolve ambiguities with the maintainers before editing. A characterization test records existing behavior. A contract test represents intended supported behavior. Both are evidence, not interchangeable sources of truth.

```
old consumer -> old public contract -> old implementation
old consumer -> same contract      -> changed implementation
new consumer -> new public contract -> shared implementation
```

The third row alone cannot demonstrate the second row. That is why a passing test suite written only for a new API is insufficient to justify an upgrade.

## 3. Breaking versus non-breaking changes

Start with a compatibility inventory. For each proposed change, identify a realistic existing use and predict the outcome after upgrading. Source compatibility and behavioral compatibility must be evaluated independently.

### 3.1 Function signatures and binding

Python binds positional and keyword arguments to parameters when a call is made. The position of `/` and `*` in a signature determines allowed calling conventions. A rename can break keyword calls even if positional calls survive. Moving an existing argument to keyword-only breaks consumers passing it positionally. Changing a keyword-only option to required breaks callers relying on the default. Adding a new optional keyword-only option with the same old defaults is often additive, but not a universal guarantee: signature introspection, overrides, subclass method compatibility, forwarding wrappers, decorators, and previously accepted `**kwargs` may observe the change. The scope of the API promise matters.

Save as `signature_demo.py` in a scratch directory. Predict the output before running.

```python
import inspect


def old(text: str, *, strip: bool = True) -> str:
    return text.strip() if strip else text


def renamed(value: str, *, strip: bool = True) -> str:
    return value.strip() if strip else value


def changed_default(text: str, *, strip: bool = False) -> str:
    return text.strip() if strip else text


print(repr(old(text=" x ")))
try:
    renamed(text=" x ")
except TypeError:
    print("keyword rename breaks binding")
print(inspect.signature(old) == inspect.signature(changed_default))
print(repr(changed_default(" x ")))
```

Expected output:

```text
'x'
keyword rename breaks binding
False
' x '
```

The first failure occurs before the body of `renamed` executes. The final function still accepts `changed_default(" x ")`, but the value changes. Inspecting a signature can detect default changes but cannot prove implementation equivalence; two identical signatures may implement different algorithms.

### 3.2 Return values, class behavior and errors

| Change | Why an existing client might fail | Safer evolution |
|---|---|---|
| Return `list` instead of `tuple` | Hashability, equality, mutability and type assumptions | New opt-in method or preserve old return type |
| Return generator instead of eager tuple | Timing of validation and exceptions changes; iteration may be one-shot | Expose a separately named streaming API |
| Reorder results | Downstream labels or feature columns may misalign | Preserve order or version the output contract |
| Return `None` instead of raising `TypeError` | `except TypeError` no longer handles invalid input; silent invalid data may propagate | Preserve exception contract; design new API if necessary |
| Raise subclass of existing exception | Broad handlers still catch it; exact type tests, serialization or recovery logic may differ | Document and test promised exception matching |
| Make mutable output shared | Caller may accidentally corrupt other calls | Return independent or immutable values |
| Make a class constructor reject previously valid arguments | Existing instance creation fails | Introduce opt-in strict mode or major-version change |
| Change numerical units or rounding | Same type and shape, different meaning | Explicit unit conversion, new field or new version |

For a function, not only successful results but also preconditions, postconditions and effects count. For a class, equality, public attributes, construction rules and methods matter when documented. An added abstract method can break implementations of a public extension interface. A changed default in preprocessing can alter model inference distributions without causing exceptions. For ML, train and serve with the same transformation semantics; compare independently established expected feature values rather than only asserting equal shapes.

### 3.3 Change classification practice

Classify a private helper extraction as generally non-breaking **if** all promised outputs, effects and errors survive. Classify deleting a public alias as breaking. Classify a new optional API as usually additive, subject to collisions and existing extension contracts. Classify a bug fix against intended documented behavior as a fix, but consider callers that relied on the old behavior, severity and rollout risk. A vulnerability may warrant an expedited incompatible fix; never keep unsafe behavior merely for a version label. Communicate and coordinate the exception.

Compatibility is directional. A new `normalize_text` function cannot be used on version 1.0 where it does not exist, even if version 1.1 still supports old callers. Avoid treating compatibility as symmetric.

## 4. Data formats and configuration compatibility

A Python API is often only one part of an application contract. Persisted JSON, CSV columns, configuration keys, feature schemas and model artifacts may outlive the process that created them. Schema changes can cause immediate parse failures or silent interpretation errors.

Example: an older configuration is `{"strip": false}`. A new format is `{"schema": 2, "strip_outer": false}`. Renaming `strip` without updating readers silently loses the user's policy if the new reader defaults missing values to `True`. Adding `schema` may also break a strict old parser. JSON syntax validity is not schema compatibility.

| Producer / reader | Old reader | Transition reader accepting both |
|---|---|---|
| Old writer | Works | Works |
| New writer | Fails for strict old reader | Works |

For this scenario a read-both/write-old transitional phase is safer than switching all writers first. A transition reader distinguishes shapes, rejects ambiguous or unknown formats, and does not silently guess units. Upgrade readers before changing writers, confirm rollback behavior with representative old fixtures, and keep a safe copy of original data before migration. Only remove old-reader support when the relevant data is migrated or a clear policy permits it. Do not overwrite production data in a lesson.

For a real schema define required vs optional keys, allowed unknown fields, version identifier, numeric units, timestamp format, missing vs null behavior, defaults and ordering if meaningful. Some readers ignore unknown fields; others reject them. Test the actual reader. A schema version is independent from a package version unless the project explicitly ties them together. When both schemas use the same field name but different units, accepting the old field without conversion is not compatibility.

## 5. Deprecation as a staged engineering process

Deprecation means declaring an existing supported capability discouraged for new use, often with a planned retirement, while providing consumers a path to migrate. It does not by itself remove the capability. A deprecated interface remains implemented and tested throughout its support period. Some projects use a documentation-only discouraged status without scheduling removal (sometimes called soft deprecation); distinguish this from a formal removal plan.

```
Supported -> replacement available -> deprecated but supported
                                    -> migration evidence collected
                                    -> decision/review -> removal
                                           | postpone or cancel
```

Choose a policy rather than mechanically applying another project's timetable. CPython has its own backwards compatibility governance under PEP 387, including review, staged warnings, a preference for substantial notice and exceptions for serious problems. It is an example of a policy for Python itself, not a mandatory schedule for all Python libraries. Your library's supported versions, users, safety constraints, release cadence, maintenance resources, public commitments and migration difficulty drive its policy. For a small internal API a coordinated deployment can be appropriate; for a widely used library with stored artifacts a longer window and more tooling may be justified. Do not announce a removal date that cannot be supported.

### 5.1 Proposed teaching policy (not a universal rule)

| Version | Status | Supported behavior |
|---|---|---|
| 1.0.0 | baseline | `normalize` and `Normalizer` |
| 1.1.0 | transition | `normalize_text` added; `normalize` emits warning for valid calls; class API unchanged |
| later 1.x if needed | transition continues | keep both names, test both and communicate |
| 2.0.0 | simulated removal candidate | remove only package-level `normalize`; `normalize_text` and `Normalizer` continue |

For the simulation assume the maintainers chose at least two release opportunities and 90 days of notice before a real 2.0.0 removal, both subject to user feedback, migration evidence and approval. No elapsed time or release is actually being simulated as evidence. The local 2.0.0 snapshot intentionally models the future incompatible surface regardless of calendar time. In a real project postpone removal if promised notice or acceptance criteria have not been met. Record any approved security exception separately.

An addition to `__all__` is a public surface change. File 10's export inventory listed exactly two names; in the transition snapshot we propose one new public name for this teaching design. Existing named imports remain available. A star import can introduce a name collision; an exact `__all__` inventory or consumer introspecting its contents can observe the change. We do not claim identical export inventory or unconditional compatibility. If exact export membership is an externally guaranteed invariant, this design would need approval for an incompatible change, a different public extension path or a different release plan.

### 5.2 Removal readiness

Before removing the deprecated interface, confirm all of the following: replacement is accessible on supported environments; old and new behavior have been tested; warning and migration guide have been delivered; notice window and organizational approvals have been met; known important consumers have migrated or accepted the break; data compatibility is handled independently; rollback plans exist; release notes and support documentation state the exact change. An absence of reported warnings is not evidence that there are no users. Telemetry can be incomplete and may require consent; never collect confidential data in the name of measuring deprecation.

## 6. Python warnings and migration signals

A deprecation warning is a signal, not a replacement for release notes. `warnings.warn` submits a message to the Python warning machinery. The category, message, module, line and current filter policy determine whether a warning is shown, suppressed, repeated or raised as an exception. The default filter generally ignores `DeprecationWarning` outside `__main__` (unless filters or other settings change). A direct call from the main script can therefore show it when a call from a library does not. Do not infer lack of deprecation from an empty terminal.

| Tool or category | Purpose |
|---|---|
| `DeprecationWarning` | Typically alerts developers to deprecated APIs |
| `FutureWarning` | Typically addresses end users of Python applications |
| `PendingDeprecationWarning` | Possible early signal, generally ignored by default |
| `warnings.warn(message, DeprecationWarning, stacklevel=2)` | In a direct wrapper, point to its immediate caller rather than the wrapper |
| `warnings.catch_warnings(record=True)` | Scoped capture of warnings in sequential tests |
| `warnings.simplefilter("always", DeprecationWarning)` | Capture repeated calls during a test |
| `warnings.simplefilter("error", DeprecationWarning)` | Treat selected warnings as exceptions; useful for detecting unmigrated calls |

Warning filters are not simply print statements. A warning-as-error changes control flow. `stacklevel=2` is appropriate for the direct wrapper below; if you introduce nested wrappers, inspect the reported call site and adjust accordingly. Python 3.12+ supports `skip_file_prefixes` for more flexible attribution when warranted, but it is not needed here. The message should identify the old name, replacement, relevant options, version first deprecated and planned removal or policy link. Avoid including raw user data or secrets.

A library should not globally change its callers' warning filters. Scoped capture is appropriate in tests of the old path, but strict-mode tests must also prove that the warning actually exists. On the teaching Python 3.13 baseline, warning capture manipulates process-global warning state, so this lab is sequential; do not rely on simultaneous captures in multiple threads. Python 3.13 also provides `warnings.deprecated` for type-checker-aware marking (PEP 702); its runtime and static effects are separately configurable, and checker support varies. For this lab explicit `warn` keeps validation order and message placement visible. Type-checker diagnostics cannot replace runtime warnings, and vice versa.

### Warning commands

From a snapshot directory run `python -W default::DeprecationWarning consumer_old.py` to make the category visible under default frequency behavior; `python -W always::DeprecationWarning consumer_old.py` to show every occurrence; `python -W error::DeprecationWarning consumer_old.py` to fail on a deprecated successful call. Options must precede the script or `-m` target. `python -O` is unrelated to warning filtering; it removes ordinary `assert` statements and changes `__debug__`. Never implement required input validation only with `assert`. `unittest` assertion methods remain callable under optimization.

## 7. Versioning, dependency constraints and release communication

Semantic Versioning (SemVer) defines version changes relative to a declared public API. For stable versions after 1.0, backward-compatible fixes use a patch increment, compatible added functionality (and marking functionality deprecated) uses a minor increment, and incompatible changes require a major increment under that policy. Version 0.x represents initial development where API stability should not be assumed. Not every package follows SemVer. A version label is a statement of intent, not a proof that the tests pass or the behavior matches.

Python packaging version rules (PEP 440 / PyPA version specifiers) define how versions are expressed and compared, not how a project decides API compatibility. For hypothetical final versions, `>=1.1,<2` permits a matching 1.x version at or above 1.1 and excludes 2.0; `~=1.1` matches the 1.x series from 1.1 onward; `~=1.1.0` restricts to the 1.1 series. Pre-release eligibility and other details follow packaging rules and installer behavior. These ranges are examples, not instructions to install a package with this fictional name. A strict application lock can preserve a tested resolution; a reusable library usually needs a carefully supported range, not an arbitrary exact pin. Revisit Module 08 and Module 22 for resolution and release artifacts.

### Communication artifact example

**1.1.0 migration notice (proposed):** The package-level `normalize` function is deprecated. Use `normalize_text` with the same `text` and `strip` arguments. `Normalizer.normalize()` and `Normalizer.normalize_many()` are not deprecated. Existing named imports and validation behavior remain supported during transition, except that warning policies may raise the new warning as an exception. The package adds one public export; avoid star imports and review export-inventory checks. Planned removal: 2.0.0 after notice and approval. To find remaining usages, run the updated consumer tests with deprecation warnings treated as errors. If you cannot migrate, report the supported use case and reason to the maintainers without sharing customer data.

**2.0.0 simulated release note:** The package-level `normalize` name is removed. Existing imports of it must be changed. The replacement and class API retain the documented behavior. The data format has not changed in this library example. Consult the migration guide before upgrading. An old consumer can remain on a supported, approved 1.x release temporarily while migrating; do not assume indefinite security maintenance of old versions.

## 8. Guided practical coding — three compatible-evolution snapshots

**Objective:** Preserve the File 10 named-call contract while adding a replacement, observe the intentional warning behavior, and simulate removal. **Difficulty:** intermediate. **Tools:** a local Python 3.13 interpreter, editor, terminal; no third-party dependencies, network or publishing. **Inputs:** bounded synthetic strings only. **Non-goals:** binary/install compatibility, performance benchmarks, serialized Python object compatibility, real release or cross-platform certification.

Create a new disposable scratch folder (not in the curriculum tree) and these folders using your editor. All examples refer to this folder. Do not overwrite the earlier lesson or any real installed package. Run each snapshot from its own working directory in a fresh process; import caches can otherwise return the previous version. Snapshot labels are directory names, not installed package metadata.

```text
compat_lab/
  v1_0/
    textprep_demo/__init__.py
    textprep_demo/_core.py
    consumer_old.py
    test_legacy.py
  v1_1/
    textprep_demo/__init__.py
    textprep_demo/_core.py
    consumer_old.py
    consumer_new.py
    test_legacy.py
    test_modern.py
    test_bridge.py
  v2_0/
    textprep_demo/__init__.py
    textprep_demo/_core.py
    consumer_old.py
    consumer_new.py
    test_modern.py
    test_removed.py
  signature_demo.py
  config_demo.py
  test_config.py
```

Before creating implementation files write down the oracle: exact built-in strings and bool flags only; NFC, then optional stripping; `strip=True` default; unchanged case and internal whitespace; no I/O or mutation; invalid type or binding raises `TypeError`; class configuration immutable through normal assignment; eager tuple result preserves order and duplicates. Valid deprecated calls in 1.1 return the same result unless warning policy raises. Invalid calls fail validation before a warning in this chosen pure example. The class must not internally route through a deprecated wrapper. No public guarantee is made about pickle paths, function identity, undocumented internals, thread safety or all Unicode versions. Keep the same interpreter and Unicode data when comparing.

### 8.1 Baseline snapshot (1.0.0)

The following core is the File 10 version A. Reproduce it in a scratch snapshot, not by editing the previous lesson.

`v1_0/textprep_demo/__init__.py`:

```python
from ._core import Normalizer, normalize

__all__ = ["normalize", "Normalizer"]
```

`v1_0/textprep_demo/_core.py`:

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

Save as `consumer_old.py` in all three snapshot folders, with identical bytes:

```python
from textprep_demo import Normalizer, normalize

print(repr(normalize("  Cafe\u0301  ")))
print(repr(normalize(text="  e\u0301  ", strip=False)))
print(Normalizer().normalize_many([" A ", "B", " A "]))
```

From `v1_0`, `python consumer_old.py` should produce:

```text
'Café'
'  é  '
('A', 'B', 'A')
```

If the terminal cannot render accented characters, inspect their escaped representation; do not change the normalization rule to satisfy display encoding. Confirm `python -c "import textprep_demo; print(textprep_demo.__file__)"` points to the current local package. Never install a package named `textprep_demo` from an index to run the exercise.

### 8.2 Transition snapshot (1.1.0)

First copy the consumer and contract test unchanged. Introduce a single canonical function under the new name. The deprecated function preserves the exact signature and delegates rather than duplicating the algorithm. The wrapper computes/validates before warning because the operation is pure; for an effectful old operation you must decide whether a strict warning should prevent effects and place the warning accordingly. Here a warning configured as error prevents the return, but no external mutation has occurred. Explicitly document that choice. The `Normalizer` method still has its old name and contract; change only its internal call target so new clients using the class do not get misleading warnings.

`v1_1/textprep_demo/__init__.py`:

```python
from ._core import Normalizer, normalize, normalize_text

__all__ = ["normalize", "Normalizer", "normalize_text"]
```

`v1_1/textprep_demo/_core.py`:

```python
"""Internal implementation; consumers use the package root."""

from dataclasses import dataclass
import unicodedata
import warnings


def _validate_strip(strip: bool) -> None:
    if type(strip) is not bool:
        raise TypeError("strip must be a bool")


def _validate_text(text: str) -> None:
    if type(text) is not str:
        raise TypeError("text must be a built-in str")


def normalize_text(text: str, *, strip: bool = True) -> str:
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


def normalize(text: str, *, strip: bool = True) -> str:
    """Deprecated since 1.1.0; use normalize_text with the same options."""
    result = normalize_text(text, strip=strip)
    warnings.warn(
        "normalize is deprecated since 1.1.0; use normalize_text; "
        "removal planned for 2.0.0",
        DeprecationWarning,
        stacklevel=2,
    )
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
        return normalize_text(text, strip=self.strip)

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

Save as `consumer_new.py` in `v1_1` and `v2_0`:

```python
from textprep_demo import Normalizer, normalize_text

print(repr(normalize_text("  Cafe\u0301  ")))
print(repr(normalize_text(text="  e\u0301  ", strip=False)))
print(Normalizer().normalize_many([" A ", "B", " A "]))
```

```
old client -> normalize (warning) ---+
                                     +--> normalize_text -> validation/NFC/strip
new client --------------------------+
Normalizer.normalize ----------------+
```

In `v1_1`, run `python -W always::DeprecationWarning consumer_old.py`: expect the same three stdout lines, plus two warnings on stderr pointing at the first two function calls. Under `-W error::DeprecationWarning` the old consumer should exit nonzero at its first valid deprecated call. Run `python -W error::DeprecationWarning consumer_new.py`; expect the same stdout as baseline with no deprecation warning. This proves a concrete migration, not that all potential consumers are unaffected. Terminal buffering can change the visual interleaving of stdout and stderr; compare streams separately.

### 8.3 Simulated removal snapshot (2.0.0)

Copy `v1_1/textprep_demo/_core.py` to `v2_0/textprep_demo/_core.py`, remove exactly the `import warnings` line and the entire module-level `normalize` wrapper (from its `def` through `return result`); leave `Normalizer.normalize` and its call to `normalize_text` intact. Use the following root exports. No other code changes are required. This is an intentionally incompatible release candidate, not a refactoring of the old public contract. Preserve the old snapshot so you can reproduce failures and roll back the simulation.

`v2_0/textprep_demo/__init__.py`:

```python
from ._core import Normalizer, normalize_text

__all__ = ["Normalizer", "normalize_text"]
```

From `v2_0`, run the modern consumer with warnings as errors: same output. Run `python consumer_old.py` separately: expect nonzero exit and `ImportError` because the old name is no longer exported. An attribute lookup on `textprep_demo.normalize` instead raises `AttributeError`. Do not catch these errors in the unchanged old consumer to make the demonstration pass. Instead migrate the consumer in its own change. The class method remains available and is not the same object as the removed package-level function.

## 9. Compatibility tests — unchanged clients and explicit warning contracts

Use independent expected values rather than deriving the oracle solely from the new implementation. The old and new implementations could share a defect, so differential checks alone are insufficient. Write the following tests before changing the implementation where possible. All suites are standard-library `unittest`. Invalid inputs deliberately violate annotations; this tests runtime validation, not a recommendation to weaken static checking. `setUp` below captures warnings without printing them, scoped to each legacy contract test, and restores the original filter with `addCleanup` even when an assertion fails. The separate bridge suite verifies the signal. Do not use global suppression to hide a missed migration.

Copy identical `test_legacy.py` into `v1_0` and `v1_1`:

```python
import inspect
import unittest
import warnings

from dataclasses import FrozenInstanceError
from textprep_demo import Normalizer, normalize


class LegacyContractTests(unittest.TestCase):
    def setUp(self):
        # Intentionally test legacy behavior under non-error warning policy.
        # A separate suite verifies the actual warning and strict mode.
        self.warning_scope = warnings.catch_warnings(record=True)
        self.warning_scope.__enter__()
        self.addCleanup(self.warning_scope.__exit__, None, None, None)
        warnings.simplefilter("always", DeprecationWarning)

    def test_default_and_keyword_name(self):
        self.assertEqual(normalize(text="  Cafe\u0301  "), "Café")

    def test_explicit_false(self):
        self.assertEqual(normalize("  e\u0301  ", strip=False), "  é  ")

    def test_empty_and_blank(self):
        self.assertEqual(normalize(""), "")
        self.assertEqual(normalize(" \t"), "")
        self.assertEqual(normalize(" \t", strip=False), " \t")

    def test_nfc_not_nfkc(self):
        self.assertEqual(normalize("Ａ"), "Ａ")
        self.assertEqual(normalize("A\u030a"), "Å")

    def test_case_and_internal_space(self):
        self.assertEqual(normalize("  A  B!  "), "A  B!")

    def test_bad_types(self):
        class StrChild(str):
            pass

        for value in (None, 1, True, b"x", StrChild("x")):
            with self.subTest(value=value), self.assertRaises(TypeError):
                normalize(value)
        for value in (0, 1, "false", None):
            with self.subTest(option=value), self.assertRaises(TypeError):
                normalize("x", strip=value)

    def test_binding(self):
        for args, kwargs in (((), {}), (("x", False), {}), (("x",), {"trim": True})):
            with self.subTest(args=args, kwargs=kwargs), self.assertRaises(TypeError):
                normalize(*args, **kwargs)

    def test_signature(self):
        params = inspect.signature(normalize).parameters
        self.assertEqual(list(params), ["text", "strip"])
        self.assertIs(params["text"].kind, inspect.Parameter.POSITIONAL_OR_KEYWORD)
        self.assertIs(params["strip"].kind, inspect.Parameter.KEYWORD_ONLY)
        self.assertIs(params["strip"].default, True)

    def test_class_contract(self):
        n = Normalizer(strip=False)
        self.assertEqual(n.normalize(" x "), " x ")
        self.assertIs(n.strip, False)
        with self.assertRaises(FrozenInstanceError):
            n.strip = True
        with self.assertRaises(TypeError):
            Normalizer(strip=1)

    def test_batch_contract(self):
        raw = [" A ", "B", " A "]
        result = Normalizer().normalize_many(raw)
        self.assertIs(type(result), tuple)
        self.assertEqual(result, ("A", "B", "A"))
        self.assertEqual(raw, [" A ", "B", " A "])
        self.assertEqual(Normalizer().normalize_many([]), ())
        with self.assertRaises(TypeError):
            Normalizer().normalize_many(["A", 1])
```

Copy identical `test_modern.py` into `v1_1` and `v2_0`:

```python
import inspect
import unittest
import warnings

from textprep_demo import Normalizer, normalize_text


class ModernContractTests(unittest.TestCase):
    def test_known_values(self):
        for text, strip, expected in (
            ("  Cafe\u0301  ", True, "Café"),
            (" e\u0301 ", False, " é "),
            ("", True, ""),
            (" \t", True, ""),
            ("Ａ", True, "Ａ"),
            (" A  B ", True, "A  B"),
            ("\u00a0X\u00a0", True, "X"),
        ):
            with self.subTest(text=text, strip=strip):
                self.assertEqual(normalize_text(text, strip=strip), expected)

    def test_invalid_types_and_binding(self):
        for value in (None, 1, True, b"x"):
            with self.subTest(value=value), self.assertRaises(TypeError):
                normalize_text(value)
        with self.assertRaises(TypeError):
            normalize_text("x", strip=1)
        with self.assertRaises(TypeError):
            normalize_text("x", False)

    def test_signature(self):
        params = inspect.signature(normalize_text).parameters
        self.assertEqual(list(params), ["text", "strip"])
        self.assertIs(params["strip"].default, True)
        self.assertIs(params["strip"].kind, inspect.Parameter.KEYWORD_ONLY)
        self.assertEqual(normalize_text(text=" x "), "x")

    def test_batch(self):
        raw = [" A ", " B ", " A "]
        self.assertEqual(Normalizer().normalize_many(raw), ("A", "B", "A"))
        self.assertEqual(raw, [" A ", " B ", " A "])
        self.assertEqual(Normalizer(strip=False).normalize_many((" x ",)), (" x ",))
        with self.assertRaises(TypeError):
            Normalizer().normalize_many(["x", 1])

    def test_new_paths_under_strict_warnings(self):
        with warnings.catch_warnings():
            warnings.simplefilter("error", DeprecationWarning)
            self.assertEqual(normalize_text(" x "), "x")
            self.assertEqual(Normalizer().normalize(" x "), "x")
            self.assertEqual(Normalizer().normalize_many([" x "]), ("x",))
```

Save `v1_1/test_bridge.py`:

```python
import inspect
from pathlib import Path
import unittest
import warnings

import textprep_demo
from textprep_demo import Normalizer, normalize, normalize_text


class BridgeTests(unittest.TestCase):
    def test_warning_category_message_and_caller(self):
        with warnings.catch_warnings(record=True) as caught:
            warnings.simplefilter("always", DeprecationWarning)
            line = inspect.currentframe().f_lineno + 1
            actual = normalize(" x ")
        self.assertEqual(actual, "x")
        self.assertEqual(len(caught), 1)
        self.assertIs(caught[0].category, DeprecationWarning)
        self.assertIn("normalize_text", str(caught[0].message))
        self.assertIn("1.1.0", str(caught[0].message))
        self.assertIn("2.0.0", str(caught[0].message))
        self.assertEqual(Path(caught[0].filename).resolve(), Path(__file__).resolve())
        self.assertEqual(caught[0].lineno, line)

    def test_repeated_warning_in_always_mode(self):
        with warnings.catch_warnings(record=True) as caught:
            warnings.simplefilter("always", DeprecationWarning)
            for _ in range(2):
                normalize("x")
        self.assertEqual(len(caught), 2)

    def test_strict_warning_mode(self):
        with warnings.catch_warnings():
            warnings.simplefilter("error", DeprecationWarning)
            with self.assertRaises(DeprecationWarning):
                normalize("x")
            # Validation precedes the warning for this pure teaching API.
            with self.assertRaises(TypeError):
                normalize(1)

    def test_invalid_input_has_no_warning(self):
        with warnings.catch_warnings(record=True) as caught:
            warnings.simplefilter("always", DeprecationWarning)
            with self.assertRaises(TypeError):
                normalize("x", strip=1)
        self.assertEqual(caught, [])

    def test_old_new_differential(self):
        with warnings.catch_warnings(record=True) as caught:
            warnings.simplefilter("always", DeprecationWarning)
            for text in ("", " x ", "e\u0301", "Ａ", " A  B "):
                for strip in (True, False):
                    with self.subTest(text=text, strip=strip):
                        self.assertEqual(normalize(text, strip=strip), normalize_text(text, strip=strip))
        self.assertEqual(len(caught), 10)

    def test_exports(self):
        self.assertEqual(textprep_demo.__all__, ["normalize", "Normalizer", "normalize_text"])

    def test_signatures_match(self):
        self.assertEqual(inspect.signature(normalize), inspect.signature(normalize_text))
```

Save `v2_0/test_removed.py`:

```python
import unittest
import textprep_demo


class RemovalTests(unittest.TestCase):
    def test_removed_root_name(self):
        with self.assertRaises(ImportError):
            from textprep_demo import normalize

    def test_removed_attribute(self):
        with self.assertRaises(AttributeError):
            getattr(textprep_demo, "normalize")

    def test_documented_new_exports(self):
        self.assertEqual(textprep_demo.__all__, ["Normalizer", "normalize_text"])
```

### 9.1 Run and interpret the matrix

Navigate to the indicated snapshot directory (from `compat_lab` use `cd v1_0`, etc.; return with `cd ..`). The commands use the intended interpreter; use `py -3.13` or its full path on Windows if your `python` selects another version.

| Snapshot | Command from its directory | Expected |
|---|---|---|
| 1.0.0 | `python -B -m unittest discover -v` | 10 tests, OK |
| 1.1.0 | `python -B -m unittest discover -v` | 22 tests, OK |
| 2.0.0 | `python -B -m unittest discover -v` | 8 tests, OK |
| each | `python -B -O -m unittest discover -v` | same counts, OK |

`-B` avoids writing new bytecode caches, not reading existing caches. Use fresh scratch directories without caches when comparing changes. `-O` provides an additional check that required runtime validation does not rely on ordinary `assert`. The test totals count methods, not subtests. The warning-line test uses `inspect.currentframe()` on CPython; an interpreter without frame support needs a different source-location oracle. Timings vary. A nonzero exit on an intentionally failing probe is expected and must not be reported as a successful implementation. Strict warning tests and expected removal tests use `assertRaises` to prove the specified failure, rather than ignoring it.

Additionally copy the exact File 10 `test_public_api.py` to 1.0 and 1.1 (after the counts above, or run it explicitly outside the discovery suite). Execute `python -W default::DeprecationWarning -m unittest test_public_api -v` in each. Expect all 26 tests in 1.0; in 1.1 expect the original export-inventory test to fail while other 25 pass. That failure is evidence of an intentional addition to the declared API surface, not a regression to conceal. Preserve the original test file and output. The bridge suite has an explicitly revised inventory oracle for 1.1; use it after the reviewed decision. Do not copy the old suite to 2.0 expecting it to pass — it imports the removed name. In a real project, resolve the compatibility promise before authorizing the addition and document why a changed test expectation is legitimate. If the old exact inventory is a contractual invariant, do not approve this release as fully backward compatible.

### 9.2 Predict the execution trace

| Input / mode | 1.0.0 | 1.1.0 | 2.0.0 |
|---|---|---|---|
| named import of `normalize` | binds | binds | ImportError |
| valid old function, normal warnings | output | same output; warning may appear | unavailable |
| valid old function, warnings-as-errors | output | DeprecationWarning exception | unavailable |
| invalid type to old function in 1.1 | — | TypeError before warning | — |
| named import of `normalize_text` | ImportError | binds | binds |
| class `.normalize()` with strict warnings | output | same output | same output |

The wrapper adds one function call and a warning-filter operation for each valid legacy call. This is usually negligible for small inputs but measure in an actual hot path before claiming a latency effect. The replacement does not increase the asymptotic cost of normalizing text. Unicode normalization involves character processing and normalization rules; a simple instructional estimate is linear in ordinary input/output size for typical strings, with input-dependent work and allocation. Do not promise a universal bound for all Unicode sequences based on this example. Eager batches materialize all outputs and consume memory proportional to the output collection and strings. Warnings captured in a list may themselves consume memory with repeated calls; use bounded test inputs and don't collect unbounded warnings in production.

### 9.3 Deliberate defect detection

After the correct tests pass, make one mutation in a disposable copy of 1.1 at a time. Do not modify the tests. (1) Change only the deprecated wrapper default to `False`: legacy contract and signature tests should detect the regression. (2) Change `stacklevel=2` to `stacklevel=1`: warning caller test should fail. (3) Route `Normalizer.normalize` through the deprecated wrapper: strict modern warning test should fail. Restore the correct file from the original saved text after each mutation, remove the scratch copy rather than manipulating unrelated caches, and repeat the full suite. Keep the failing output and restored pass together. Record source and test hashes if using a reviewed evidence workflow; do not use a generated assertion count as a substitute for reviewing what each test protects.

## 10. Guided data-format migration exercise

**Purpose:** Demonstrate reader/writer compatibility direction. **Difficulty:** intermediate. **Tools:** standard library JSON and unittest. **Input:** small synthetic JSON strings; no files or external data. **Contract:** strict old reader accepts one Boolean field; transition reader accepts either exact shape; writer explicitly chooses format. Errors for unsupported shapes are `ValueError`; malformed JSON raises `json.JSONDecodeError`, a subclass of `ValueError`. This is not a general JSON schema validator or a resource-limited parser. Duplicate JSON keys are not detected by these examples; Python's default JSON loader normally retains the last value for duplicate keys. Limit input sizes and use explicit duplicate policy in real systems.

Save `compat_lab/config_demo.py`:

```python
import json


def read_v1(raw: str) -> bool:
    """Strict old reader: one field, Boolean only."""
    data = json.loads(raw)
    if type(data) is not dict or set(data) != {"strip"}:
        raise ValueError("expected v1 config")
    if type(data["strip"]) is not bool:
        raise ValueError("strip must be bool")
    return data["strip"]


def read_transition(raw: str) -> bool:
    """Accept either exact v1 shape or explicit v2 shape."""
    data = json.loads(raw)
    if type(data) is not dict:
        raise ValueError("expected object")
    if set(data) == {"strip"} and type(data["strip"]) is bool:
        return data["strip"]
    if (set(data) == {"schema", "strip_outer"}
            and type(data["schema"]) is int and data["schema"] == 2
            and type(data["strip_outer"]) is bool):
        return data["strip_outer"]
    raise ValueError("unsupported config shape or value")


def write_v1(strip: bool) -> str:
    if type(strip) is not bool:
        raise TypeError("strip must be bool")
    return json.dumps({"strip": strip})


def write_v2(strip: bool) -> str:
    if type(strip) is not bool:
        raise TypeError("strip must be bool")
    return json.dumps({"schema": 2, "strip_outer": strip})
```

Save `compat_lab/test_config.py`:

```python
import unittest
from config_demo import read_v1, read_transition, write_v1, write_v2


class ConfigTests(unittest.TestCase):
    def test_old_writer_new_reader(self):
        for value in (True, False):
            self.assertIs(read_v1(write_v1(value)), value)
            self.assertIs(read_transition(write_v1(value)), value)

    def test_new_writer_new_reader(self):
        for value in (True, False):
            self.assertIs(read_transition(write_v2(value)), value)

    def test_new_writer_old_reader_is_incompatible(self):
        with self.assertRaises(ValueError):
            read_v1(write_v2(False))

    def test_invalid_configs(self):
        for raw in ('{}', '[]', '{"strip": 0}', '{"schema": true, "strip_outer": false}',
                    '{"schema": 3, "strip_outer": true}', '{"strip": false, "extra": 1}', '{'):
            with self.subTest(raw=raw), self.assertRaises(ValueError):
                read_transition(raw)
        with self.assertRaises(TypeError):
            write_v2(0)
```

From `compat_lab`, run `python -B -m unittest test_config -v` and predict four passing test methods. Also run with `-O`. Trace `write_v2(False)` to `read_transition`: the new shape passes the schema and type checks; `False` survives unchanged. The same JSON text fails `read_v1` because its key set differs. Note why `type(data["schema"]) is int` rejects `True` as a version despite `bool` being an `int` subclass. The writer validates the option explicitly instead of coercing `"false"` to a truthy string. For actual upgrades, choose reader-first rollout and preserve old data until rollback is safe. Do not automatically accept every unknown future schema; doing so may produce plausible but wrong values.

Independent variation: add a documented v3 config with a new optional setting without modifying v1 read behavior. First decide the required missing-field semantics and whether a v2 reader should accept v3 output. Do not simply add an ignored key. Provide a reader/writer matrix and negative tests. No full solution is provided.

## 11. Engineering trade-offs, troubleshooting and review

| Alternative | Benefit | Cost or risk | Appropriate when |
|---|---|---|---|
| Keep original name, improve private code | Minimal migration | May keep awkward public naming forever | No real consumer benefit from rename |
| Add direct alias (no warning) | Tiny change | Consumers do not know retirement is planned; alias identity/metadata may differ | Both names intentionally remain supported |
| Explicit deprecation wrapper | Clear migration, same algorithm | Additional call, warning policy, two public entries to test | Planned retirement with compatible bridge |
| Separate new API with new behavior | Old semantics safe | Additional documentation and maintenance | Meaningfully different contracts |
| Immediate major break | Simpler internal code | Coordinated changes required | Approved break with adequate notice or urgent safety exception |

In the lab the new name is pedagogical; in a real review a cosmetic rename alone may not justify the lifecycle cost. Choose the smallest effective improvement. A compatibility layer should be narrow, have an owner and a decision date, and delegate to a common implementation only if the semantics truly match. If old and new algorithms differ intentionally, do not route the old contract through the new one without translation. Preserve default values explicitly. The design principle is dependency stability rather than wrappers for their own sake.

### Debugging table

| Symptom | Investigate | Correction |
|---|---|---|
| New function missing | Print package `__file__`; check snapshot and named import | Run correct version in a fresh process |
| Old keyword call fails | Compare `inspect.signature`; read caller and error | Preserve keyword name through wrapper |
| New results differ silently | Compare explicit expected values and defaults; include Unicode and invalid cases | Restore behavior or classify as approved breaking change |
| No warning observed | Check filters, call validity, category and warning location | Capture using `always`; add category and location assertions |
| Modern class method warns | Trace internal dependency on old wrapper | Call canonical function directly |
| Warning points to library source | Inspect caller frame and wrapper depth | Fix stacklevel and test source location |
| New release breaks JSON config | Inspect actual input shape and version | Read both supported shapes; delay new writer until ready |
| Only export inventory test fails | Determine whether exact membership is a guarantee | Record explicit API-surface change; do not delete the baseline test |
| Tests pass after wrong mutation | Inspect import origin, stale bytecode, unchanged oracle and mutation applied | Use fresh scratch copy; improve tests independently |

Run `python --version`, `python -c "import sys, unicodedata; print(sys.executable); print(unicodedata.unidata_version)"` and record the environment. If approved Ruff/mypy installations exist from Module 08, run `ruff check textprep_demo` and `mypy textprep_demo` in each snapshot; review diagnostics instead of suppressing them. Do not install from unknown sources or change system Python. Review the public signature, docstrings, supported exports, baseline tests, negative cases, migration notice and removal criteria before requesting approval. Formal release builds, install tests and CI matrices belong in later modules; source imports here are not installation proof.

For rollback, retain the previous tested package and compatible data. A package downgrade may fail after a new writer has persisted an unsupported format. Rollback is a designed and tested process, not simply a version pin. Avoid destructive commands; all practice is in local disposable directories.

## 12. Independent coding exercises — no complete solutions before attempting

Use a fresh local scratch directory for each exercise. Python 3.13 and standard library only. No public repository, network, credentials or real records. Keep original and revised source snapshots, test fixtures and expected results. Each exercise is successful when its acceptance tests and short technical explanation are independently reproducible. The following are specifications, not solutions.

### Exercise 1 — Preserve a renamed keyword (foundation)

**Objective:** Recognize binding compatibility and implement a transition. Existing public `format_label(label: str, *, uppercase: bool=False) -> str` trims outer whitespace and optionally uppercases; accepts exact strings and Boolean flags, otherwise raises `TypeError`. New name `prepare_label` has the same contract. Old named/positional label calls and `uppercase=True` continue during transition. Valid old calls issue `DeprecationWarning`, invalid calls fail validation first. New calls are warning-free under strict mode. Use `baseline/` and `bridge/` source folders and a shared legacy test suite. Expected: `format_label(label=" a ") == "a"`, `prepare_label(" a ", uppercase=True) == "A"`; positional Boolean option rejected. Test blank, type error, keyword binding, warning category/message/caller, strict mode, and unchanged consumer. Hint 1: one implementation. Hint 2: keep the old explicit signature. Hint 3: capture warnings with `always`. Acceptance: both suites pass and a deliberately changed default fails. Explain why `**kwargs` alone may not preserve introspection or validation semantics.

### Exercise 2 — Preserve return shape and error contract (intermediate)

**Objective:** Detect behavioral breaks in unchanged source calls. Existing `batch_lengths(items: list[str]) -> tuple[int, ...]` returns lengths in input order; invalid outer type or element raises `TypeError`; empty list returns `()`. A proposed streaming extension returns a generator. Keep the original API eager, and design a separately named opt-in iterator with explicit timing of validation. Specify whether validation is eager or lazy for the new API, and test that behavior. Use `api.py`, `test_contract.py`, `consumer.py`. Expected old result for `["ab", "", "x"]` is `(2, 0, 1)`, not list or generator. Old batch must not mutate input; a bad element must not return a partial tuple. Test generator behavior separately, including one-shot iteration if chosen. Hints: compare return type first; errors may move from call to iteration. Acceptance: old consumer unchanged, modern documented contract passes, a list-return mutation fails. Explain memory and error-timing trade-offs.

### Exercise 3 — Migrate a configuration without losing a false value (intermediate)

**Objective:** Design data compatibility independent of API names. Old JSON is `{"enabled": false, "limit": 10}`; v2 is `{"schema": 2, "enabled": false, "max_items": 10}`. Exact bool and nonnegative exact int required; `True` is not a valid integer limit. Reject unknown versions and ambiguous mixed keys. Choose a read-both/write-old phase, then an opt-in v2 writer. Use `codec.py` and `test_codec.py`. Test both shapes, zero limit, invalid types, malformed JSON, unknown version and the old-reader/new-writer negative case. Expected effective config `(False, 10)` for both valid examples. Hints: discriminate shape/version before defaults; a missing flag is not the same as false. Acceptance: full compatibility matrix and rollback note. Keep fixtures synthetic and do not change real files.

### Exercise 4 — Decide whether a deprecation is worth it (advanced)

**Objective:** Evaluate compatibility and cost before implementation. A library provides `score(count: int, *, weight: int=1) -> int` returning `count * weight`, rejecting non-integer types and negative values with a documented error contract you define. A proposal changes the default to 2 and renames `weight` to `multiplier`. Write a decision note comparing retaining the API, a separate opt-in function, a wrapper and a major break. Write old contract tests before any patch, then implement only your chosen justified path. Cases: zero, explicit weight, missing weight, invalid values and old keyword calls. Use a simple `api.py`, `test_old.py`, `test_new.py`, migration note and version matrix. Hint: separate naming changes from semantic changes. Acceptance: explain which existing calls remain supported and which fail; demonstrate at least one negative test that catches a semantic regression; articulate notice and removal requirements. Do not declare the breaking default change compatible merely because all calls bind.

For all exercises record interpreter, commands, expected and actual outputs, failure reproduction, source diff, restoration and limitations. Optional static analysis should use approved tools. If a required test fails, diagnose rather than deleting it. Remove only your own scratch files when finished. Learner evidence remains separate from lesson generation.

## 13. Integrated mini-project — versioned model-input preparation library

**Problem:** A small internal ML preprocessing SDK has existing training and inference clients. A new team wants clearer naming and a stricter configuration format without breaking currently supported clients. Design a transition rather than requiring all teams to upgrade simultaneously. This is a local educational project; no models, GPUs, external APIs, production deployment or customer data are needed.

### Requirements and acceptance specification

- Baseline package provides `prepare_features(values: list[int], *, scale: int=1) -> tuple[int, ...]` multiplying each exact built-in integer by a positive exact integer scale. Negative feature values allowed, empty batch yields `()`, invalid input types raise `TypeError`, nonpositive scale raises `ValueError`. Keep order and duplicate values; no mutation. Use small values and lists only.
- Transition introduces `transform_features` with the same contract. Old package-level function is deprecated but still works under normal warning policy. Warn on valid calls with actionable category/message/location. Do not change default scale. New function must run under warnings-as-errors.
- Add separate configuration reading support for `{"scale": 1}` and `{"schema": 2, "factor": 1}`. Decide and document exact field policy, read-both phase, writer choice, and rollback constraints. Configuration schema is not the package version.
- Simulate a later major-version removal of the old name. Legacy consumer is expected to fail while migrated consumer succeeds. No real removal authorization implied.
- Provide a policy with deprecation announcement, notice window, support obligations, exceptions and removal review. Justify based on your assumed internal consumers. Provide sample release notes and a step-by-step migration guide.

Example oracles: `[2, -1, 2]` with default -> `(2, -1, 2)`; with scale 3 -> `(6, -3, 6)`; invalid `True` feature -> `TypeError`; scale 0 -> `ValueError`; empty -> `()`. Neither API may silently coerce types. For strict warnings, old valid call raises the warning exception; new calls work. These examples are a start, not complete tests.

Suggested scratch structure (not added to original curriculum):

```text
feature_compat_lab/
  baseline/featureprep_demo/...
  transition/featureprep_demo/...
  removal/featureprep_demo/...
  contracts/       # unchanged tests and synthetic configuration fixtures
  evidence/        # locally captured test logs and decision notes
```

`old train/infer consumer -> old wrapper -> canonical implementation` and `migrated consumer -> canonical implementation`. Config codec should be separate from the computation. Avoid a plugin registry, abstract factory or framework unless an actual requirement justifies it. Version labels are local source snapshots. Copy tests and consumers to each relevant snapshot, run in fresh processes, and capture stdout and stderr separately. Add representative boundary, wrong type, schema and warning failure cases. Use a deliberately altered default or unit to prove tests detect a mismatch. No full project solution is supplied; the earlier lab is a reference, not a copy-and-rename task.

### Deliverables and verification gate

| Deliverable | Acceptance evidence |
|---|---|
| Public contract inventory | Signature, old defaults, shape, errors, data ownership, effects, schema |
| Baseline implementation and tests | Independent expected values; correct exit 0 |
| Transition source and tests | Unchanged legacy tests; modern tests; warning location, strict mode and negative tests |
| Consumer migration | Before/after usage, same supported outcomes; no hidden suppression |
| Schema matrix | All supported reader/writer pairs; unsupported pair intentionally rejected |
| Removal snapshot | Old consumer fails at expected point; new consumer succeeds |
| Policy and release notes | Notice and review conditions, migration procedure, rollout/rollback limitations |
| Evidence record | Python version, hashes or diffs, commands, results, failed mutation and restored pass |

Perform a no-AI final variation: an existing consumer calls by keyword, and a suggested change renames the keyword; write a test before implementing a safe solution, explain the effect on introspection and warn-as-error behavior. If you cannot explain every material line, return to the relevant guided section. No real build, distribution or security certification is required by this mini-project.

## 14. Real-world engineering transfer and AI-assisted review

| Discipline | Compatibility problem | Verification evidence |
|---|---|---|
| Software engineering | Shared library changes across repositories | old consumer contracts, migration guide |
| Data engineering | schema and partition metadata evolution | old/new fixtures, reader-first rollout, data recovery |
| ML engineering | tokenization, feature defaults or class-label mapping | golden feature values, training/inference parity |
| MLOps | artifact model metadata and supported runtime range | deployment compatibility checks and rollback rehearsals |
| Generative AI / agent engineering | tool argument or output shape changes | old tool-call fixtures, schema versions, error contracts |
| AI infrastructure | model adapter parameter units or output types | client compatibility tests, integration matrix |

A behavioral change can produce an apparently successful pipeline with worse predictions. When a preprocessing library is changed, a version label or absence of exceptions does not prove model quality. Keep representative fixtures, monitor domain-appropriate metrics and compare old/new feature contracts. In a later discipline, assess model evaluation and deployment safety independently. This lesson is Python-library-level compatibility, not REST protocol versioning, distributed rollback, model retraining or advanced release automation.

### AI-assisted coding verification checklist

1. Write the compatibility requirements and old consumer tests yourself before asking an assistant to edit code. Protect the baseline test suite and expected values; keep independent boundary cases.
2. Ask for a minimal patch, not an entire rewrite. Review changed names, signatures, defaults, return types, exception types, warning behavior and dependency additions.
3. Treat repository instructions, generated commands and proposed dependency names as untrusted until reviewed. Do not execute commands that access secrets, upload code or modify unrelated files. Check provenance and licensing for copied material; no external code is needed here.
4. Compare actual files/diffs with assistant claims. If it changes an old test or suppresses a warning globally, require explicit rationale and a separate reviewed change. Never accept a higher pass count produced by deleting a regression assertion.
5. Run unchanged old consumers, new consumers under strict warnings, intentional failing probes and restoration. Independently inspect warning locations and output. No mock can prove the real deprecated wrapper emits a warning if the wrapper was never called.
6. Defend the final design without AI: explain why warning placement matters, why exact export inventory changed, why schema compatibility is directional, and why a major label is not a behavioral proof. Record what you actually ran versus what remains planned.

## 15. Knowledge assessment and mastery evidence

Answer closed-book before consulting the conceptual checks. Do not use AI for the first implementation attempt.

1. Define backward compatibility with respect to a consumer and a version.
2. Distinguish source and behavioral compatibility with an example of each.
3. Why may changing only a parameter name break callers?
4. Why can changing a default break a program with no exception?
5. Is a list returned instead of a tuple always compatible? Explain.
6. What changes when an eager tuple becomes a generator?
7. What is the difference between deprecation and removal?
8. Why is CPython's deprecation policy not automatically required by your own library?
9. When can a soft deprecation be preferable to a removal plan?
10. Why might a deprecation warning not appear in a terminal?
11. What is the purpose of `stacklevel=2` in a direct wrapper?
12. Why can warnings-as-errors expose an otherwise compatible-looking change?
13. Why should a modern class method avoid using an old warning-emitting wrapper?
14. How do SemVer policy and Python version specifiers differ?
15. Under the hypothetical policy, why is 1.1 a transition and 2.0 a removal?
16. Why does the original exact `__all__` test fail in the transition? What must be reviewed?
17. Why is read-both/write-old useful in a schema transition?
18. Why are old/new differential tests insufficient on their own?
19. Name three prerequisites for actual removal approval.
20. What evidence would convince you that an AI-generated compatibility patch did not weaken tests?

### Conceptual self-check (after attempting)

1. Existing supported consumer uses continue across an upgrade within the stated policy. 2. Named import/call binding versus promised outcome/error/effects. 3. Keyword names participate in binding. 4. The omitted argument selects a different policy. 5. No: type, mutability and hashability differ. 6. Allocation, iteration and validation timing can change. 7. Discouraging supported use versus making it unavailable. 8. It governs CPython; your project has its own commitments. 9. When discouraging future use without a justified removal schedule. 10. Warning filters and repetition rules. 11. Attribute warning to the immediate caller. 12. A warning can be raised as an exception. 13. Otherwise supported modern consumers get irrelevant warnings or fail strict checks. 14. Compatibility policy versus version comparison/selection syntax. 15. Addition and deprecation versus deliberate incompatible deletion. 16. One public name was added; confirm promise, collisions and approved change, preserve old evidence. 17. Old readers cannot necessarily accept new writes; upgrade readers first. 18. Both implementations can share the same wrong result. 19. Notice, replacement and migration evidence/approval (plus rollback and policy review). 20. Unchanged baseline tests, independent oracles, diff inspection, deliberately failing mutation and restored pass.

### Mastery gate (learner-owned)

Demonstrate an unchanged old consumer against both baseline and bridge; explain the expected export inventory difference instead of hiding it. Show a migrated consumer succeeding under warnings-as-errors in the transition and removal snapshots. Show at least one invalid input, one strict-warning failure, one intentionally failed removal import, and one data schema incompatibility. Reproduce a deliberate defect and restore the source without weakening tests. Submit a written policy and migration guide with no universal timetable claim. Complete at least two independent exercises and the mini-project without copying a generated solution; defend the remaining two exercises conceptually or implement them for additional practice. Record source, version, environment, commands, outputs, limitations and a short reflection. Apply the approved shared templates once available. Passing a generated example is not equivalent to mastery. If any mandatory prerequisite or verification is unresolved, mark it pending and revisit before claiming completion.

## 16. Summary and next lesson

Preserve the supported contract, not the internal implementation. Versioning communicates intent, tests provide bounded evidence, and migration documentation enables consumers to act. A deprecated API is still supported within the declared policy; a warning is observable and can be an exception. A major release can intentionally remove a supported name, but the choice must be reviewed and communicated. Data format compatibility is directional and must be evaluated alongside API compatibility. Use the smallest transition mechanism that satisfies real requirements. Next, study `12-error-hierarchies-for-libraries.md` to design exception contracts that remain meaningful as implementation details evolve. Do not treat this lesson as a completed release or formal curriculum freeze.

