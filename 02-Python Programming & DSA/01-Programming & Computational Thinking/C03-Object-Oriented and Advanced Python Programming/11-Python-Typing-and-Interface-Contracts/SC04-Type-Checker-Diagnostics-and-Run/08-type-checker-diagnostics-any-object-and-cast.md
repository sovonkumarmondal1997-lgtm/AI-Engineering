# 11.08 — Type-Checker Diagnostics, Any, object and cast

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C03-Object-Oriented and Advanced Python Programming/`  
**Module:** `11-Python-Typing-and-Interface-Contracts/`  
**Subcategory:** `SC04-Type-Checker-Diagnostics-and-Runtime-Validation/`  
**File:** `08-type-checker-diagnostics-any-object-and-cast.md`  
**Scheduled design position:** C03 28/69 · M11 10/17  
**Python baseline:** 3.13  
**Suggested study time:** 4–6 hours including the lab; allow additional time for tool setup and remediation.

## 1. Purpose, prerequisites and learning outcomes

Imagine a model-serving application that asks a quota provider how many requests are allowed for a particular job. The provider can return an integer, `None`, or an incorrectly formatted value. A developer writes `quota: int = provider.read(key)` and assumes the annotation makes the data safe. Another developer sees a checker diagnostic and changes the annotation to `Any`. A third inserts `cast(int, provider.read(key))`. All three may have produced the same defective program: none of those actions actually examines the received value.

This lesson teaches how to investigate a type-checker diagnostic as an engineering finding rather than as an obstacle to remove. You will identify the intended contract, locate where incompatible static information originated, reproduce the problem, select a repair, and independently verify static compatibility and runtime behavior. You will also learn why dependency typing information affects the quality of diagnostics.

| Prerequisite | Owning topic | Admission task |
|---|---|---|
| Basic types, truthiness and `None` | M02 | Distinguish `0`, `False`, `None` and `'0'` |
| Functions, returns and arguments | M04 | Trace a function that returns an integer in one branch and falls through in another |
| Exceptions and validation | M06 | Raise `ValueError` for negative input; explain why `assert` is unsuitable for untrusted input |
| Modules, imports and environment | M08 | Identify the active interpreter and installed package versions |
| Unit testing and debugging | M09 | Write a test with an independently specified result |
| Annotations and generics | M11.01–02 | Explain `list[int]` and `int \| None` |
| Advanced typing | M11.04 | Recall the difference between `Any` and `object` |
| Narrowing, variance and protocols | M11.03, 11.11, 11.06–07 | Narrow a union and identify a mismatched method signature |
| Callable interfaces | M11.10 | Explain how loss of parameter information makes calls harder to check |

**Admission check:** without AI or running code, predict whether Python executes `x: int = '4'`, whether `x + 1` then succeeds, and whether `cast(int, x)` changes the value. Explain why a `None` check must not reject a legitimate zero. If any answer is uncertain, return to the corresponding lesson.

By the end, you should independently read file/line/error-category diagnostics; distinguish inference and declared types; repair assignment, argument, return, attribute and union errors; choose `object` rather than unnecessary `Any`; use narrowing and evaluate the evidence for a cast; configure and run a checker in a reproducible environment; review stubs and limited suppressions; and defend a corrected dependency boundary with independent tests.

Study sequence: predict → hand-write → run → inspect → modify → test → explain. The standalone D-numbered demonstrations below have **expected** outputs. Some deliberately show runtime behavior that a static checker should reject. Run them individually, not as one strict-checked program. The guided lab separates passing targets, checker-negative fixtures, and runtime counterexamples. Actual author-side verification belongs to the separate review report. Complete runtime schema validation, coercion libraries and nested payload handling belong to M11.09, not this lesson.

## 2. Three independent kinds of evidence

A **static type checker** analyzes source code and type information without ordinarily running the application's business logic. It reasons about possible types at assignments, operations, calls and returns. A **diagnostic** is a reported problem or informational finding at a source location. A diagnostic may indicate a genuine incompatibility, an imprecise annotation, a missing dependency declaration, a checker limitation, or a configuration mismatch. A passing check is evidence about the analyzed code under a particular tool and configuration, not a guarantee about every future runtime value.

A **runtime error** happens when an executed operation fails. A **behavioral defect** occurs when a program violates its requirements, even if it returns normally. The third category matters particularly in AI systems: an integer quota of `-1` is an integer, but may be illegal under the service's policy.

```text
                 Source code + type information + checker configuration
                                      |
                                      v
                             Static type checker
                                      |
                                      v
                           Diagnostics / type evidence

 Actual data + Python code ------> Python execution ------> result or exception
                                                                |
                                                                v
                                               Compare with intended behavior
                                               using tests / explicit checks
```

Static checking and runtime tests complement one another. A checker explores possible call shapes that tests may never execute, whereas tests examine real outcomes that a checker cannot derive from an annotation. Neither replaces security review, integration tests, resource limits or application validation. A linting tool may also flag style or likely bugs, but its job is not identical to type checking. A formatter changes layout, not the program's contract. A syntax compiler can reject malformed grammar but accepts many statically incompatible assignments.

### D01 — An annotation does not coerce

```python
count: int = '12'
print(type(count).__name__, count)  # Expected: str 12
try:
    print(count + 1)
except TypeError:
    print('runtime type error')  # Expected: runtime type error
```

Prediction: a checker should reject the assignment, but the interpreter binds the name to the string. Addition then attempts an unsupported operation. Changing the annotation cannot change the existing object. If the requirement actually accepts numeric text, parsing it is a behavior decision; if the requirement accepts only integers, reject the text at the boundary. Do not silently choose conversion because it makes a test pass.

### D02 — A valid type can still violate a requirement

```python
def remaining(limit: int, used: int) -> int:
    return limit - used

print(remaining(5, 8))  # Expected: -3
```

The function signature permits these arguments and returns an integer. Suppose the requirement is a nonnegative remaining count: the implementation is wrong under that requirement. A checker need not know this mathematical invariant. A test specifying `0` for the case catches the problem. The correct policy must come from requirements, not from the diagnostic engine.

| Evidence | Can reveal | Does not establish |
|---|---|---|
| Syntax compilation | Invalid Python syntax | Type correctness or behavior |
| Static check | Incompatible declared or inferred operations | Actual external data, numeric bounds, authorization |
| Unit tests | Observed behavior for tested cases | All possible call paths |
| Integration tests | Actual dependency behavior in tested conditions | Universal correctness or future dependency behavior |
| Explicit validation | Whether a received value meets checked rules at that point | Whether later mutation or use preserves those rules |

A mature workflow keeps all of these evidence sources separate. Avoid saying “the code compiles” when you mean a static check passed, or “all types are valid” when you have only run unit tests.

## 3. Type inference and reading diagnostics

**Type inference** is a checker's derivation of a static type from expressions and context. An annotation supplies a declared expectation, while assignments and control flow can refine what is known at particular points. Inference is not a second interpreter executing all input values. Two checkers may represent the same expression with different precision, especially literals, unions and generic containers. In a local function, a first assignment may establish a type for later assignments; it does not mean all assignments that Python accepts are valid under that checker's rules.

### D03 — An inferred type and a declared container type

```python
from typing import assert_type

count = 4
items: list[int] = []
items.append(count)
print(items, assert_type(len(items), int))  # Expected: [4] 1
```

The initializer gives the checker evidence for `count`. The explicit annotation specifies the intended element type of a collection before it has elements. `assert_type` asks a checker to confirm a type equivalence; at runtime it returns its first argument unchanged. A successful runtime call to `assert_type` is not static verification. A checker may infer a more precise literal type in some contexts; for stable fixtures assert the type of a function's declared result or a reliably inferred expression rather than insist on a particular literal display.

### D04 — Reveal the type, not the value

```python
from typing import reveal_type

def choose(flag: bool) -> int | str:
    return 10 if flag else 'ten'

value = choose(True)
reveal_type(value)  # Expected runtime stderr: Runtime type is 'int'
print(value)  # Expected stdout: 10
```

A static analyzer normally reports the declared result union here. At runtime the imported helper prints the actual runtime type to standard error and returns the value. It cannot report what a static checker inferred. Some checker examples omit the import and use a checker-recognized name; those snippets must remain checker-only or they can raise `NameError` in Python. Prefer the standard import for this baseline. Avoid revealing sensitive values in debug logs; these samples use synthetic data.

### Read a diagnostic systematically

Here is an **illustrative, predicted** mypy-style diagnostic, not an observed command result:

```text
example.py:3: error: Incompatible types in assignment (expression has type "str", variable has type "int")  [assignment]
```

Read it in this order: source file → line (and column if present) → severity → actual expression type → required type → error category. An earlier bad annotation can cause many downstream errors; locate the first incorrect assumption rather than treating each later symptom as a separate problem. “Actual type” in the diagnostic means the inferred **static** type of the expression, not necessarily the dynamic class of the runtime object. Error messages and codes are tool/version dependent; compare the rule and source location rather than demanding exact English wording.

| Typical issue | mypy category (expected) | Pyright rule commonly associated |
|---|---|---|
| Assignment to an incompatible variable | `assignment` | `reportAssignmentType` |
| Argument mismatch | `arg-type` | `reportArgumentType` |
| Wrong call arity or name | `call-arg` | `reportCallIssue` |
| Incompatible result | `return-value` | `reportReturnType` |
| Missing return | `return` | `reportReturnType` |
| Missing member | `attr-defined` | `reportAttributeAccessIssue` |
| Member missing on a union alternative | `union-attr` | `reportOptionalMemberAccess` or member-access rule |
| Incompatible operation | `operator` | `reportOperatorIssue` or optional-operand rule |
| Incompatible override | `override` | `reportIncompatibleMethodOverride` |
| Returning dynamic `Any` under stricter settings | `no-any-return` | unknown-type/return-related rules, depending on context |

This table is a navigation aid, not a one-to-one code translator. For example, Pyright distinguishes explicit `Any` from `Unknown` in many diagnostics, and configuration defaults differ. A protocol incompatibility may appear as an argument or assignment diagnostic with notes detailing the mismatched member. Inspect the notes too.

## 4. Assignment and collection incompatibilities

An **assignment contract** constrains the static type of the value assigned to a name, attribute or collection position. A checker needs to determine that the supplied value is assignable to the destination. Recall the invariance lesson: accepting `list[int]` where `list[object]` can be modified is unsafe. The problem is not that integers are not objects; the problem is that the wider list contract authorizes writes of other object types.

### D05 — Wrong collection element is not automatically rejected

```python
values: list[int] = [1, 2]
values.append('3')
print(values)  # Expected: [1, 2, '3']
try:
    print(sum(values))
except TypeError:
    print('sum failed')  # Expected: sum failed
```

The expected checker complaint is at `append`, not necessarily at `sum`: the annotation still tells the checker that the list contains integers. This shows why repairing the cause matters. A bad `Any` or cast can make the same inconsistency invisible to subsequent checking.

### D06 — Repair by choosing the correct representation

```python
raw = '3'
quantity = int(raw)
values: list[int] = [1, 2, quantity]
print(sum(values))  # Expected: 6
```

Here the conversion is intentional for a controlled numeric string. For real inputs, define permitted text grammar, range and failure behavior. `int('invalid')` raises `ValueError`; an integer conversion can also accept values a specific business domain should reject. Do not generalize this demonstration into automatic normalization of every provider response. If you merely want to store both numbers and text, an honest `list[int | str]` with narrowed consumption may be better. A design decision changes the API and tests; a typing change alone does not.

### D07 — Fix invariance with an appropriately narrow surface

```python
from collections.abc import Sequence

def count_items(items: Sequence[object]) -> int:
    return len(items)

numbers: list[int] = [1, 2, 3]
print(count_items(numbers))  # Expected: 3
```

The consumer requires only length. A covariant read-only interface is suitable and does not authorize appending arbitrary objects. This is not a claim that the underlying list is immutable. Its owner can still mutate it. If the consumer needs stable contents over time, establish snapshot ownership and synchronization separately. Revisit M11.11 if the assignment rule seems surprising.

When repairing collection diagnostics, ask whether the intended elements really are homogeneous, whether the caller is allowed to mutate them, and whether the consumer needs an actual list or only an interface. Do not widen element types simply to accept one accidental value. An empty collection often requires explicit type context; record the intended type at the boundary rather than infer intent from the first accidental append.

## 5. Argument, return and callable incompatibilities

An **argument contract** specifies the types and call shapes a function accepts; a **return contract** specifies the result types it promises. Check compatibility in the correct direction: the callee must accept everything the caller's interface permits, and the actual result must be assignable to the promised result type. Positional-only and keyword-only requirements also matter.

### D08 — Incorrect argument type may appear to work

```python
def repeat(value: str, count: int) -> str:
    return value * count

print(repeat('x', 3))  # Expected: xxx
print(repeat(2, 3))  # Expected: 6 (int, violates contract)
```

The second call is statically incompatible even though multiplication works. It produces an integer instead of the promised string. A real caller might then call `.upper()` on the result and fail elsewhere. The fix is to supply a string or redesign the function for a genuine numeric multiplication use case, not to force the result to look like `str` to the checker.

### D09 — Missing branch return

```python
def lookup(flag: bool) -> int:
    if flag:
        return 10

print(lookup(True), lookup(False))  # Expected: 10 None
```

A function reaching its end implicitly returns `None`. A checker can report a missing return even though Python executes the function normally. There are several different repairs: return a valid fallback if specified; declare `int | None` and handle missing data; or raise a documented exception. These are not interchangeable. A fallback of zero may be false business information.

### D10 — Make missing data explicit

```python
def lookup(flag: bool) -> int | None:
    return 10 if flag else None

def display(value: int | None) -> str:
    if value is None:
        return 'not configured'
    return str(value)

print(display(lookup(False)), display(0))  # Expected: not configured 0
```

`None` represents a missing configuration, not zero. The caller handles both alternatives. This repair propagates the change to callers deliberately. The checker finding may reveal a design ambiguity rather than a line to edit.

### D11 — Keyword-only contract

```python
def format_label(name: str, *, uppercase: bool = False) -> str:
    return name.upper() if uppercase else name

print(format_label('job', uppercase=True))  # Expected: JOB
try:
    format_label('job', True)
except TypeError:
    print('invalid call shape')  # Expected: invalid call shape
```

This diagnostic is not about the value type: `True` is a boolean. The function requires the second argument by keyword. Preserve the call contract through wrappers using the knowledge from M11.10. Do not make the wrapper `Callable[..., Any]` just to hide a forwarding defect.

A return annotation may be overly broad (`object`) or overly specific (`int` when absence is normal). Prefer the narrowest truthful public contract. Before making it narrower, examine all normal and exceptional return paths. Exceptions are not result values; document them separately. Do not return exceptions in place of values unless the API explicitly models result variants.

## 6. Missing attributes, incompatible members and union diagnostics

A **member** is an attribute or method accessible through an object. Static checking uses the available declared or inferred interface, rather than attempting arbitrary runtime attribute resolution. Dynamic attributes, plugin hooks and reflection can make the static view incomplete. A missing member could be a spelling error, wrong receiver, overly weak interface, or missing stub information.

### D12 — A misspelled member

```python
class Job:
    def __init__(self, name: str) -> None:
        self.name = name

job = Job('daily')
try:
    print(job.nmae)
except AttributeError:
    print('attribute not found')  # Expected: attribute not found
print(job.name)  # Expected: daily
```

A diagnostic such as `attr-defined` can reveal a bug before that code path executes. Do not repair this by adding a second misspelled attribute or casting the job to `Any`. Confirm the intended public name, fix the use, and search for other affected call sites.

### D13 — An attribute name is not a full interface

```python
from typing import Protocol

class Reader(Protocol):
    def read(self) -> str: ...

class BadReader:
    def read(self) -> int:
        return 42

def consume(reader: Reader) -> str:
    return reader.read().upper()

try:
    consume(BadReader())
except AttributeError:
    print('incompatible return behavior')  # Expected: incompatible return behavior
```

The class has the required name but violates the method result contract. A checker can report structural incompatibility at the call. Revisit M11.06–07: a runtime-checkable protocol would not generally establish the full signature or behavior. Repair the implementation if it is meant to produce text; otherwise use a different interface and explicit conversion where required.

### D14 — A union operation must account for alternatives

```python
def normalize(value: str | None) -> str:
    if value is None:
        return 'unknown'
    return value.strip().upper()

print(normalize(None), normalize(' job '))  # Expected: unknown JOB
```

Without the first branch, `.strip()` would be incompatible with the `None` alternative. The early return leaves the later path with only `str` as a possible type. This is control-flow narrowing, not an implicit conversion. With a wider union such as `str | bytes`, a common operation may still have different result types, so inspect both alternatives.

### D15 — Truthiness can erase valid values

```python
def describe(limit: int | None) -> str:
    if not limit:
        return 'not configured'
    return str(limit)

print(describe(None), describe(0))  # Expected: not configured not configured
```

This is an intentional behavioral defect: a legitimate zero is mislabeled. The checker may find no type incompatibility at all. Replace the condition with `limit is None`; test both values independently. Never use truthiness as a general substitute for nullability. In pipelines, an empty string, zero-length list, zero confidence or disabled flag may have legitimate meanings distinct from absence.

## 7. Any versus object: preserving evidence

Python uses gradual typing. `Any` permits an expression to participate in many assignments and operations without ordinary static compatibility restrictions. `object` is the common nominal supertype of ordinary Python objects; a value typed as `object` may hold any of those values, but operations must be justified by the declared interface or narrowing. These concepts both permit holding diverse values, but communicate different obligations to the consumer.

Think of `object` as “there is a value; inspect it before using a specialized operation.” Think of `Any` as “the checker lacks or has been told not to require precise information here.” Neither validates values at runtime. `Any` is not simply the set of every possible value in the ordinary static-subtyping sense; it participates in gradual assignability and can be used where `object` could not. Do not use `isinstance(value, Any)` to test for an unknown value.

| Contract | Assignment into it | Use at call site | Recommended role |
|---|---|---|---|
| `str` | Text-compatible values | Text operations | Known text |
| `str \| None` | Text or absence | Narrow before text-specific operations | Nullable text |
| `object` | Broad range of values | Only supported operations until narrowed | Uncertain external value |
| `Any` | Broad compatibility | Many unchecked operations | Limited deliberate dynamic boundary when unavoidable |

### D16 — Dynamic information spreads

```python
from typing import Any

def legacy() -> Any:
    return 7

result = legacy()
text: str = result
try:
    print(text.upper())
except AttributeError:
    print('dynamic value escaped')  # Expected: dynamic value escaped
```

The declared `str` does not convert the integer. The checker can allow assignment from `Any`, then reason about `text` as a string. Strict configurations catch certain uses of `Any`, but not every use by default. An explicit `Any` declaration can be legitimate during controlled migration; measure and constrain its propagation. A dependency missing type information can introduce similar uncertainty without an explicit `Any` in your source. Check inferred types at the import and call sites, not only at the final failure.

### D17 — Use object and narrow

```python
def legacy() -> object:
    return 7

def text_only(raw: object) -> str:
    if not isinstance(raw, str):
        raise ValueError('expected text')
    return raw.upper()

print(text_only('job'))  # Expected: JOB
try:
    text_only(legacy())
except ValueError as exc:
    print(exc)  # Expected: expected text
```

Before the condition the checker has no basis to approve `.upper()`. After the failed cases raise, only strings reach the operation. The value stays the same type; the developer gains justified information. Notice that an external value can still be rejected at runtime, even when the checker accepts the program.

### D18 — object is not an empty interface

```python
def summarize(raw: object) -> str:
    return type(raw).__name__

print(summarize(3), summarize('3'), summarize(None))  # Expected: int str NoneType
```

Common operations like `type` are available, but arbitrary specialized methods are not justified. Avoid calling potentially expensive or sensitive `repr` on unknown production objects for debugging. Keep diagnostics free of raw payloads and tokens. When a concrete type is known, prefer it to `object`; otherwise callers lose useful information unnecessarily.

Consider `list[Any]` versus `list[object]`: both describe heterogeneous-capable lists but the former relaxes element operations, while the latter requires evidence before specialized operations. Neither guarantees runtime element types. A mutable list remains invariant in its element parameter under ordinary precise typing. Use a read-only interface when only reading; do not use `Any` to circumvent invariance. At a boundary, capture uncertainty once, narrow or validate, then keep precise types inside the domain.

## 8. cast, narrowing, coercion and their proof obligations

The signature conceptually is `cast(target_type, value) -> target_type` for static analysis. At runtime the value is returned unchanged. The cast target is an expression interpreted as a type by the checker; it is not an instruction to call the target constructor. Use a cast only when a concrete invariant is known but cannot conveniently be expressed in the checker's type system. It creates a proof obligation that you, not the interpreter, must satisfy. Prefer restructuring code to make the proof visible.

### D19 — Cast is not conversion

```python
from typing import cast

raw: object = '12'
claimed = cast(int, raw)
print(claimed is raw, type(claimed).__name__)  # Expected: True str
print(int('12') + 1)  # Expected: 13
try:
    print(claimed + 1)
except TypeError:
    print('cast did not convert')  # Expected: cast did not convert
```

A cast does not copy, sanitize, inspect elements, enforce numeric range or establish trust. The actual string remains a string. The constructor call `int('12')` does perform a conversion, and has a different contract and failure mode. In this lesson's lab, numeric strings are forbidden: converting them would violate the stated contract. Never put a cast directly after decoding JSON merely to claim the payload satisfies a `TypedDict`.

### D20 — Make a proof local instead of casting

```python
def first_text(values: list[object]) -> str:
    for value in values:
        if isinstance(value, str):
            return value
    raise ValueError('no text')

print(first_text([3, 'ok', 4]))  # Expected: ok
try:
    first_text([1, 2])
except ValueError as exc:
    print(exc)  # Expected: no text
```

The loop returns the very value it inspected. A common alternative finds an index in one pass and then reads `values[index]` again; the analyzer may not know that the retrieved element is a string. The direct approach is clearer, avoids a cast, and does not depend on re-reading a mutable list. Complexity is O(n) time in the worst case and O(1) extra references, excluding the input and returned value. There is no claim of concurrency safety: the contract assumes no concurrent mutation while scanning.

### D21 — A cast with explicit evidence and a better alternative

```python
from typing import cast

def as_text_tuple(values: tuple[object, ...]) -> tuple[str, ...]:
    if type(values) is not tuple:
        raise ValueError('expected built-in tuple')
    if not all(isinstance(value, str) for value in values):
        raise ValueError('expected only text')
    return cast(tuple[str, ...], values)

original: tuple[object, ...] = ('a', 'b')
print(as_text_tuple(original) is original)  # Expected: True
try:
    as_text_tuple(('a', 2))
except ValueError as exc:
    print(exc)  # Expected: expected only text
```

The cast has a specific justification for an ordinary built-in tuple: each element was examined, the references cannot be replaced by list-style mutation, and the promised type is a tuple of strings. The empty tuple satisfies the element predicate vacuously. This is an educational example of a cast after proof, not a reason to prefer casts. A typed loop accumulating a new tuple or a sound `TypeIs` predicate (M11.11) can communicate the same fact with different trade-offs. Do not use this tuple contract for an unvalidated external object; verify the outer representation at the boundary as well. The exact-type guard excludes tuple subclasses whose custom iteration might violate the proof. A tuple can still contain mutable objects; immutability of slots is not deep immutability. The checked element type here is string.

### D22 — A plausible-looking cast is unsound under alias mutation

```python
from typing import cast

raw: list[object] = ['a']
if all(isinstance(item, str) for item in raw):
    words = cast(list[str], raw)
    raw.append(3)
    try:
        print(' '.join(words))
    except TypeError:
        print('alias invalidated assumption')  # Expected: alias invalidated assumption
```

Both variables refer to the same list. The initial scan did not enforce future contents. This counterexample connects directly to invariance and the earlier TypeGuard lesson. Repair by controlling ownership or returning an independently built validated snapshot, not by applying a stronger cast. Do not use assertions as security checks; `python -O` can remove assert statements.

| Technique | Runtime action | Appropriate use |
|---|---|---|
| Annotation | Usually no automatic enforcement | Declare a truthful contract |
| `isinstance`/`is None` | Examines current value | Narrow and branch |
| Explicit parsing | Examines or transforms received data | Boundary contracts |
| `cast` | Returns same object | Communicate a proven invariant not represented by inference |
| `assert_type` | Returns same object | Verify static inference with checker |
| `assert` | Can raise when enabled | Internal tests/debugging, not untrusted-input validation |

## 9. Checker environment, configuration and reproducibility

Mypy and Pyright are external development tools; neither is included simply because Python includes `typing`. Choose one primary checker for consistent gates. This course retains the historical pin `mypy==1.15.0` from preceding lessons to make intended results comparable. It is a reproducibility choice, not a current-version or security recommendation. If your authorized package index does not offer a compatible wheel or policy forbids this version, document the blocker; use a separately approved replacement pin only after re-running positive and negative fixtures. Do not substitute an online checker and claim identical configuration or tool version.

In a new local exercise directory, run the following setup only if installing packages is authorized. Use a supported Python 3.13 patch release; identify the actual interpreter first. On Linux/macOS use `python3` if `python` is unavailable. On Windows select the correct installed Python 3.13 interpreter (for example `py -3.13`).

```bash
python --version
python -m venv .venv
```

Activate on your operating system, using the environment instructions from M08:

```bash
# Linux/macOS shell
source .venv/bin/activate
```

```powershell
# Windows PowerShell (or call .venv\Scripts\python.exe directly)
.\.venv\Scripts\Activate.ps1
```

If activation is restricted, do not change system execution policy just for this exercise; directly invoke the virtual environment interpreter. After activation, confirm `python -m pip --version` points into the exercise environment. Install from your authorized index, not a random mirror or command suggested by a generated diagnostic.

```bash
python -m pip install 'mypy==1.15.0'
python -m mypy --version
python -m pip show mypy
python -m pip freeze
```

Save the selected interpreter version, checker version, platform, dependency resolution, working directory, config file, exact command, exit status, and diagnostics. Pin the resolved transitive dependencies with your project's approved workflow for a repeatable environment. A target Python version option controls analysis assumptions; it does not start that interpreter or prove compatibility with it. Use actual interpreter runs for runtime claims.

### First checker exercise

Create `example.py` containing exactly the following intentionally static-invalid sample:

```python
count: int = '12'
```

Run `python -m mypy --strict --python-version 3.13 --show-error-codes example.py`. Expect an assignment diagnostic and nonzero exit; record the actual line and category if the checker is available. If it fails because the tool is missing, that is an environment blocker, not a successful negative fixture. Replace the line with `count: int = 12` and rerun; expect no errors. Execute `python example.py` separately to observe that both versions may run without output. Static failures and runtime success can coexist. If a checker differs, inspect its version and config before changing the expectation.

### Reproducible mypy configuration

The lab uses this exercise-local `mypy.ini` (save as named):

```ini
[mypy]
python_version = 3.13
strict = True
show_error_codes = True
warn_unused_ignores = True
warn_return_any = True
warn_redundant_casts = True
```

`strict` enables a version-dependent group of additional checks; it is not a universal proof of absence of `Any`. The explicit warnings express local policy and may overlap strict mode. For a migration, inspect flags such as `disallow_untyped_defs`, `check_untyped_defs`, `disallow_any_generics` and `disallow_any_expr` against the installed version. The last is stronger and may reject legitimate interactions with currently untyped libraries. Don't enable it and then silence every finding. `check_untyped_defs` checks bodies even when signatures are unannotated, but parameters may still lack useful types. `warn_unused_ignores` identifies stale suppressions; `warn_redundant_casts` identifies casts a checker regards as unnecessary, not all unjustified casts.

Mypy configuration files and CLI flags can interact. Pass `--config-file mypy.ini` explicitly in the exercise directory; avoid unintentionally selecting a parent project's configuration. A project's `pyproject.toml` could express equivalent tool settings under `[tool.mypy]`, but keep one authoritative configuration per check. Avoid `--ignore-missing-imports` as a global shortcut. Run targeted files so the deliberately invalid examples and legacy demonstration code do not contaminate the positive suite. A directory-exclusion flag is not necessarily an import-resolution exclusion: imports can still lead the checker to excluded modules. Use the explicit target commands in the lab.

### Pyright alternative

If your project already uses an approved installed Pyright version, record `pyright --version` (or the approved invocation for your installation). Use `pyrightconfig.json` with `pythonVersion: "3.13"` and `typeCheckingMode: "strict"`, and an interpreter selection appropriate to your environment; specify the positive target files rather than scan the entire workspace. A minimal illustrative config:

```json
{
  "pythonVersion": "3.13",
  "typeCheckingMode": "strict",
  "include": ["quota.py", "typing_positive.py"]
}
```

Run `pyright --project pyrightconfig.json quota.py typing_positive.py`; verify the actual selected files and environment from the output. Use a separate explicit negative-target invocation with `typing_negative.py` and record rule names, not mypy codes. For the installed version, consult its CLI help to configure interpreter and project paths correctly. Editor diagnostics may be generated by a different tool or version than CI; confirm before concluding that one checker is wrong. The provided fixture oracle is based on mypy-style categories, not an exact Pyright result promise. Run one tool consistently as the gate and treat a second tool as complementary evidence.

## 10. Typing stubs and missing dependency information

Third-party modules may distribute inline annotations, separate stub files (`.pyi`), both, or neither. A **stub** describes a module's static API; it is not the runtime implementation. A sibling `.pyi` can supply types for imports of a `.py` module. Python's ordinary import machinery loads the implementation, not the stub. A typed distribution can signal its bundled typing support with `py.typed`; separately distributed stub packages follow the typing-distribution conventions. Typeshed supplies maintained stubs for many APIs. Some distributions use names such as `types-...`, but the exact package name and supported runtime-library versions must be verified rather than guessed.

A missing import diagnostic and a missing type-information diagnostic are different. The first may indicate a wrong environment or path, the latter a runtime module with absent typing data. Check that the intended package is installed in the environment, inspect its official typing guidance and the actual package version, confirm the checker is using that interpreter and import path, and choose maintained inline types or compatible stubs. Don't globally ignore missing imports: it may cause imprecise dynamic types to escape into application code. Similarly, don't blindly run an automated stub installer: review exact packages, versions, licenses and source before installation.

```text
                    application.py
                          |
                    import legacy_source
                      /             \
               static analysis       runtime Python
                      |                    |
              legacy_source.pyi      legacy_source.py
                      |                    |
                declared result        actual result
                  object                    ?
```

In the lab you will create a synthetic local module and its stub. That is an example of the boundary typing technique, not a requirement to write a stub for every library. For genuine third-party integrations, inspect the documented return shapes and failure behavior, then verify against the actual installed implementation using contract tests. Stub generators can produce a starting point but cannot infer every behavior. A stub that claims `int` when the runtime can return arbitrary objects hides uncertainty. Prefer a truthful `object` boundary plus explicit narrowing. Do not put `...` in a runtime module expecting it to implement the documented behavior.

A stub test tool may detect differences in runtime names and signatures, but it does not prove every return-type, semantic or error contract. A local stub can shadow improved upstream types after a dependency update; record ownership, intended scope, source version and review date. If a package has a dynamic interface that cannot be typed faithfully, limit the shim to the actual application-facing operations rather than pretend the full library is statically known. Avoid stubs that declare every member `Any` to obtain a green check.

### Diagnostic repair priority

1. Verify the import and environment.
2. Repair genuinely incorrect call shapes and data-model contracts.
3. Use maintained compatible annotations/stubs, if available.
4. Narrow or validate unknown data at a small adapter boundary.
5. Use a documented and tested cast only if the invariant is proven and cannot be communicated more simply.
6. Suppress a specific verified false positive only as an exception with an owner, rationale, test and removal condition.

A missing stub never proves that all results have the type you wish they had. Changing the stub to match your assumptions rather than the actual API is just as risky as a cast.

## 11. Error suppression and systematic diagnosis

An error suppression changes what the tool reports, not what Python executes. `# type: ignore` is broad at its annotated line. Mypy supports targeted error codes such as `# type: ignore[arg-type]`; Pyright has its own rule-specific `# pyright: ignore[...]` mechanism. Support and interpretation differ. File-level and global suppressions can hide many unrelated findings. Keep the scope minimal and never suppress a genuine contract violation solely to reach a zero-error count.

A justified temporary exception might arise when a pinned library has a documented, independently verified stub defect and a compatible corrected stub is not yet available. Document the library and checker versions, the exact failing diagnostic, why the runtime operation is sound, the test demonstrating it, the issue reference or local ticket, the owner, and the date or upgrade condition for removal. Then use a targeted suppression only on the actual affected line. An unused-ignore warning is a useful signal that the waiver may no longer be necessary. A waiver is not authorization to pass raw untrusted data. No suppressions are required in the passing lab.

### A repeatable diagnostic investigation

| Step | Question | Evidence |
|---|---|---|
| 1. Reproduce | Is this the same checker/configuration/interpreter? | Exact command and full diagnostic |
| 2. Localize | Which expression and required type disagree? | Source line, code, notes |
| 3. Trace | Where did actual and expected types originate? | Definition, call site, union branch, stub |
| 4. Specify | What is the true application behavior? | Requirement and edge cases |
| 5. Repair | Can the actual value or interface be fixed? | Minimal typed change |
| 6. Verify | Does correct code pass and broken code fail? | Passing and negative checker fixtures |
| 7. Test | Does the repair preserve behavior and reject bad input? | Independent runtime tests |
| 8. Review | Did the change weaken an interface, ignore an error or leak dynamic values? | Small diff and documented trade-off |

For example, a returned `object` is incompatible with `int`. Trace it back to the dependency contract. If the provider really can return `None`, encode that fact and narrow. If it can return arbitrary values, validate before promising an integer. If the consumer only needs an object identity, leave it `object`. Do not move the problem by changing `def read() -> int` into `-> Any` and trusting all callers. If the original dependency is truly integer-only and its stub is wrong, demonstrate that behavior with version-specific documentation and tests, then correct the stub. These are distinct diagnoses.

In AI-assisted review, treat a generated green checker result as a claim to reproduce. Inspect the diff for `Any`, `cast`, `type: ignore`, disabled rules, deleted tests, narrowed check targets, and unjustified changes to stubs. Compare the command against the pre-change command. Preserve negative fixtures outside the passing targets; verify their expected diagnostic locations instead of just the exit code. A missing tool, import crash, or syntax failure is not evidence that the intended type error was detected.

## 12. Guided practical lab G01 — Repairing a typed quota-provider boundary

### 12.1 Problem statement and contract

A local legacy dependency supplies a configured request limit for a job. It does not distribute annotations. You must consume its data in a small typed service without changing its implementation. This exercise is not a request scheduler, cost accounting service or API integration. It is a reproducible demonstration of diagnosing and repairing a dependency interface. No network requests, model calls, real user data or credentials are needed.

The correct domain contract is a nonnegative built-in integer or `None` (not configured). Zero is a valid configured limit. Boolean values are rejected even though `bool` is a subclass of `int`. Integer-like strings, floats and integer subclasses are rejected rather than coerced. `used` must be a nonnegative built-in integer. For configured quota, remaining quota is `max(0, limit - used)`; `None` stays `None`. An absent key is a separate condition and must propagate `KeyError`. Unknown data is typed as `object` at the dependency boundary. Values are small synthetic fixtures; general numeric resource limits, authorization and validation of external strings and nested records are not part of this exercise.

```text
                 static interface                    actual call
                       |                                  |
     legacy_source.pyi | object          legacy_source.py | raw value
                       v                                  v
                 LocalQuotaSource ---- reads ----> legacy function
                       |
                       v
                 QuotaSource protocol <---- MemoryQuotaSource (test fake)
                       |
                       v
         remaining(source, key, used) -> int | None
                 |        |
        check used        parse_limit(raw: object)
                 |        |       reject invalid data
                 |        v
                 +---- validated scalar
                           |
                           v
                 format_remaining -> str
```

The service depends on a structural interface, not on the legacy dependency directly. The adapter is the only runtime consumer of that dependency. The fake permits deterministic tests independent of the real adapter; the local adapter itself must also be exercised. The stub communicates uncertainty truthfully rather than declaring a wishful `int` result. This lab reuses M11.06–07 and applies the earlier union, narrowing and `Any`/`object` lessons.

| ID | Input or condition | Required observation |
|---|---|---|
| Q01 | `batch-a`, used 3 | 9 |
| Q02 | `batch-a`, used 15 | 0, not a negative value |
| Q03 | `zero`, used 0 | 0; display is `0` |
| Q04 | `unconfigured`, used 2 | `None`; display is `not configured` |
| Q05 | `bad-text` | `ValueError`, no silent conversion |
| Q06 | `bad-bool` | `ValueError` |
| Q07 | `negative` | `ValueError` |
| Q08 | Unknown key | Propagate `KeyError` |
| Q09 | Negative or boolean `used` | `ValueError` before reading source |
| Q10 | Float or integer subclass as limit | `ValueError` |
| Q11 | Valid fake provider | Same public result as actual local adapter for equivalent data |
| Q12 | Provider raises an exception | Propagate unchanged; no conversion to zero or `None` |
| Q13 | Legacy stub returns `object` | Static fixtures require explicit narrowing before specialized use |
| Q14 | Passing target and intended negative target | Separate checker invocations; check categories and locations, not only exit status |

### 12.2 Setup and initial reproduction

Create a disposable directory called `quota_typing_lab`. All source files below belong in that directory, not in the curriculum's Markdown tree. Use the environment and `mypy.ini` from Section 9. Save the following files exactly; do not add `Any` or an ignore to the working implementation.

```text
quota_typing_lab/
    legacy_source.py
    legacy_source.pyi
    quota.py
    main.py
    typing_positive.py
    typing_negative.py
    test_quota.py
    mypy.ini
```

Before writing the repair, hand-write a function `def bad_read(key: str) -> int: return fetch_quota(key)` using the legacy import and the stub below. Predict why the returned `object` is not assignable to `int`, despite the fact that some keys produce integers. If the checker is available, analyze the temporary file separately and then remove it. Do not run it as part of the ordinary passing target. Next replace its return expression with `cast(int, fetch_quota(key))` in a disposable experiment and predict what happens for `bad-text`. The return becomes statically claimed as an integer but remains a string. Remove the experimental code. The correct repair appears below; explain the design before reading it.

### 12.3 Implementation — legacy module and truthful stub

**File: `legacy_source.py`** (intentionally unannotated teaching dependency; not a strict-check target)

```python
# file: legacy_source.py
_DATA = {
    'batch-a': 12,
    'zero': 0,
    'unconfigured': None,
    'bad-text': '12',
    'bad-bool': True,
    'negative': -1,
}


def fetch_quota(key):
    return _DATA[key]
```

The dictionary represents the actual behavior, not a documented typed guarantee. An unknown key raises `KeyError`. Notice why declaring every return value as an integer would be incorrect. The module is intentionally small and local, so its true behavior can be inspected without executing unknown third-party code. It does not read files, environment variables or service credentials.

**File: `legacy_source.pyi`**

```python
# file: legacy_source.pyi
def fetch_quota(key: str) -> object: ...
```

The stub states the application-facing contract: keys are strings, but return values are uncertain. This is conservative rather than a full enumeration of all fixture types. A real stub should be reviewed against the exact dependency version and public API. The checker should consult this stub for imports; the interpreter executes the `.py` implementation. Do not execute the `.pyi` file or add arbitrary executable setup code to it.

### 12.4 Implementation — narrow typed boundary

**File: `quota.py`**

```python
# file: quota.py
from collections.abc import Mapping
from typing import Protocol

from legacy_source import fetch_quota


class QuotaSource(Protocol):
    def read(self, key: str) -> object: ...


class LocalQuotaSource:
    def read(self, key: str) -> object:
        return fetch_quota(key)


class MemoryQuotaSource:
    def __init__(self, values: Mapping[str, object]) -> None:
        self._values = dict(values)

    def read(self, key: str) -> object:
        return self._values[key]


def parse_limit(raw: object) -> int | None:
    if raw is None:
        return None
    if not isinstance(raw, int) or type(raw) is not int:
        raise ValueError('limit must be a built-in integer or None')
    if raw < 0:
        raise ValueError('limit must be nonnegative')
    return raw


def remaining(source: QuotaSource, key: str, used: int) -> int | None:
    if type(used) is not int or used < 0:
        raise ValueError('used must be a nonnegative built-in integer')
    limit = parse_limit(source.read(key))
    if limit is None:
        return None
    return max(0, limit - used)


def format_remaining(value: int | None) -> str:
    if value is None:
        return 'not configured'
    return str(value)
```

Walk through the implementation:

- `QuotaSource.read` says the consumer can request a value by key without knowing the concrete implementation. Both implementations satisfy the required static interface without explicitly inheriting from it. A consumer cannot infer a specialized type from the declared `object` result.
- `MemoryQuotaSource` takes a `Mapping` and shallow-copies it. Subsequent changes to the input mapping's bindings will not replace the fake's entries. The copy is not deep: nested mutable values would still be shared. This exercise only accepts scalar limits, so no deep-copy promise is needed.
- `parse_limit` treats `None` separately. `isinstance` gives the checker useful type information. The exact-type check additionally excludes booleans and integer subclasses, as required by this domain. The first check and second check overlap at runtime for built-in integers; the first makes the static narrowing explicit. A negative integer is statically compatible but semantically invalid.
- `remaining` checks `used` before any dependency call, reads exactly once, narrows the returned `int | None` and clamps the configured result to zero. It propagates errors rather than hide missing/invalid data. This is not a policy for billing real requests. It is a small calculation with a fixed contract.
- `format_remaining` preserves absence versus zero and returns a string. The type system need not know the display text; independent tests must specify it.

The lab deliberately avoids `cast` in the corrected path. The evidence is sufficiently expressible with ordinary conditions. In a real project, this also helps a code reviewer understand how the integer assumption was established. The signatures do not guarantee that hostile Python objects have no side effects; provider implementations here are trusted and local. A malicious plugin, hostile input stream or arbitrary JSON structure requires a separate security and validation boundary.

### 12.5 Driver and manual trace

**File: `main.py`**

```python
# file: main.py
from quota import LocalQuotaSource, format_remaining, remaining


def main() -> None:
    source = LocalQuotaSource()
    for key, used in [('batch-a', 3), ('zero', 0), ('unconfigured', 2)]:
        print(key, format_remaining(remaining(source, key, used)))


if __name__ == '__main__':
    main()
```

Run `python main.py`. Expected output:

```text
batch-a 9
zero 0
unconfigured not configured
```

Trace before running:

| Call | Value of `used` | Raw result | Branch taken | Remaining result |
|---|---:|---|---|---|
| `batch-a` | 3 | 12 | exact integer, nonnegative | 9 |
| `zero` | 0 | 0 | exact integer, nonnegative | 0 |
| `unconfigured` | 2 | `None` | absence | `None` |
| `bad-text` | 0 | `'12'` | non-integer rejection | `ValueError` |
| `bad-bool` | 0 | `True` | exact-type rejection | `ValueError` |
| unknown key | 0 | no result | dependency raises | `KeyError` |
| valid key | -1 | not read | invalid usage | `ValueError` |

For fixed-size integers and ordinary dictionary lookups, the computation uses constant extra state and expected constant lookup time; constructing a memory provider from n entries costs O(n) time and O(n) stored references. Python integers are arbitrary precision, so arithmetic and string conversion are not universally constant in bit length. The dictionary lookup is an average-case assumption, not a worst-case guarantee for arbitrary key types. No benchmark or production throughput claim is made.

### 12.6 Independent runtime tests

**File: `test_quota.py`**

```python
# file: test_quota.py
import unittest

from quota import (
    LocalQuotaSource,
    MemoryQuotaSource,
    format_remaining,
    parse_limit,
    remaining,
)


class IntSubclass(int):
    pass


class CountingSource:
    def __init__(self) -> None:
        self.calls = 0

    def read(self, key: str) -> object:
        self.calls += 1
        return 12


class FailingSource:
    def __init__(self, error: Exception) -> None:
        self.error = error

    def read(self, key: str) -> object:
        raise self.error


class QuotaTests(unittest.TestCase):
    def test_configured(self) -> None:
        self.assertEqual(remaining(LocalQuotaSource(), 'batch-a', 3), 9)

    def test_clamp(self) -> None:
        self.assertEqual(remaining(LocalQuotaSource(), 'batch-a', 15), 0)

    def test_zero(self) -> None:
        result = remaining(LocalQuotaSource(), 'zero', 0)
        self.assertEqual(result, 0)
        self.assertEqual(format_remaining(result), '0')

    def test_absent_configuration(self) -> None:
        result = remaining(LocalQuotaSource(), 'unconfigured', 2)
        self.assertIsNone(result)
        self.assertEqual(format_remaining(result), 'not configured')

    def test_legacy_text(self) -> None:
        with self.assertRaises(ValueError):
            remaining(LocalQuotaSource(), 'bad-text', 0)

    def test_legacy_boolean(self) -> None:
        with self.assertRaises(ValueError):
            remaining(LocalQuotaSource(), 'bad-bool', 0)

    def test_negative_limit(self) -> None:
        with self.assertRaises(ValueError):
            remaining(LocalQuotaSource(), 'negative', 0)

    def test_unknown_key(self) -> None:
        with self.assertRaises(KeyError):
            remaining(LocalQuotaSource(), 'missing', 0)

    def test_negative_used_before_read(self) -> None:
        source = CountingSource()
        with self.assertRaises(ValueError):
            remaining(source, 'batch-a', -1)
        self.assertEqual(source.calls, 0)

    def test_boolean_used_before_read(self) -> None:
        source = CountingSource()
        with self.assertRaises(ValueError):
            remaining(source, 'batch-a', True)
        self.assertEqual(source.calls, 0)

    def test_invalid_limit_types(self) -> None:
        for value in (1.5, IntSubclass(2), [], '3', False):
            with self.subTest(value=value):
                with self.assertRaises(ValueError):
                    parse_limit(value)

    def test_fake_equivalent(self) -> None:
        source = MemoryQuotaSource({'batch-a': 12})
        self.assertEqual(remaining(source, 'batch-a', 3), 9)

    def test_provider_error_identity(self) -> None:
        error = RuntimeError('synthetic failure')
        with self.assertRaises(RuntimeError) as caught:
            remaining(FailingSource(error), 'batch-a', 0)
        self.assertIs(caught.exception, error)

    def test_single_read(self) -> None:
        source = CountingSource()
        self.assertEqual(remaining(source, 'batch-a', 3), 9)
        self.assertEqual(source.calls, 1)

    def test_mapping_snapshot(self) -> None:
        values: dict[str, object] = {'batch-a': 12}
        source = MemoryQuotaSource(values)
        values['batch-a'] = 100
        self.assertEqual(remaining(source, 'batch-a', 3), 9)


if __name__ == '__main__':
    unittest.main()
```

Run `python -m unittest -v test_quota`. The expected result is 15 passing test methods; subtests exercise additional values. `test_boolean_used_before_read` deliberately passes a boolean to an integer-annotated function because Python's ordinary integer type includes bool for static purposes; the domain policy is stricter. The tests include the real local adapter rather than only a fake. Values and expected outputs are independently specified from the acceptance table, not computed using the implementation under test. If any test fails, reproduce it alone with `python -m unittest -v test_quota.QuotaTests.test_zero` (replace the method name), diagnose the implementation and rerun the complete suite. Do not delete failing tests or adjust expected results merely to obtain a pass.

## 13. Static fixtures, controlled defects and completion evidence

### 13.1 Positive type-checker target

**File: `typing_positive.py`**

```python
# file: typing_positive.py
from typing import assert_type

from legacy_source import fetch_quota
from quota import LocalQuotaSource, QuotaSource, format_remaining, parse_limit, remaining


def checked_format(source: QuotaSource, key: str) -> str:
    raw = source.read(key)
    assert_type(raw, object)
    limit = parse_limit(raw)
    assert_type(limit, int | None)
    if limit is None:
        return 'not configured'
    assert_type(limit, int)
    return format_remaining(limit)


source: QuotaSource = LocalQuotaSource()
assert_type(fetch_quota('batch-a'), object)
assert_type(remaining(source, 'batch-a', 2), int | None)
assert_type(checked_format(source, 'batch-a'), str)
```

The fixture asks the checker to confirm that the stub returns `object`, that the boundary returns a union, and that an explicit `None` branch leaves an integer. It also demonstrates structural compatibility. Runtime execution of this file can find accidental exceptions, but cannot verify any of the static assertions. When a static tool reports a type-equivalence mismatch, inspect inference and the installed version before deciding whether the assertion or the implementation is wrong.

Run from the exercise directory:

```bash
python -m mypy --config-file mypy.ini quota.py main.py typing_positive.py
```

Expected: exit code zero and no error diagnostics. The checker should resolve `legacy_source.pyi` for the imported dependency. Do not include the intentionally unannotated `legacy_source.py` as an explicit strict target; that would test a different goal. For the baseline lab it represents code outside your control. Running the checker on every `.py` file indiscriminately would include the intended failures. An application adopting typing may need a separate migration gate for its legacy modules.

### 13.2 Negative type-checker target

**File: `typing_negative.py`** — compile syntax if desired, but **do not execute**. These are deliberately incompatible calls and definitions; keep them outside the passing check and normal runtime suite.

```python
# file: typing_negative.py
from typing import assert_type

from legacy_source import fetch_quota
from quota import LocalQuotaSource, QuotaSource, remaining


bad_count: int = '12'  # N01 assignment
numbers: list[int] = [1]
numbers.append('2')  # N02 arg-type
remaining(LocalQuotaSource(), 'batch-a', '3')  # N03 arg-type


def bad_result() -> int:
    return '12'  # N04 return-value


def missing_return(flag: bool) -> int:  # N05 return
    if flag:
        return 12


def missing_member(source: QuotaSource) -> object:
    return source.fetch('batch-a')  # N06 attr-defined


def union_member(value: str | None) -> str:
    return value.upper()  # N07 union-attr


def unknown_member(value: object) -> str:
    return value.upper()  # N08 attr-defined


def unsafe_dependency() -> int:
    return fetch_quota('batch-a')  # N09 return-value


class WrongSource:
    def read(self, key: int) -> object:
        return 12


wrong: QuotaSource = WrongSource()  # N10 assignment
assert_type(fetch_quota('batch-a'), int)  # N11 assert-type
remaining(LocalQuotaSource(), 'batch-a')  # N12 call-arg
```

Run independently:

```bash
python -m mypy --config-file mypy.ini typing_negative.py
```

| Case | Expected mypy diagnostic category | Underlying reason |
|---|---|---|
| N01 | `assignment` | Text assigned to integer variable |
| N02 | `arg-type` | List element is not an integer |
| N03 | `arg-type` | Usage argument is a string |
| N04 | `return-value` | Function promises integer but returns string |
| N05 | `return` | False branch can implicitly return `None` |
| N06 | `attr-defined` | Protocol exposes `read`, not `fetch` |
| N07 | `union-attr` | `None` does not have `upper` |
| N08 | `attr-defined` | `object` does not promise `upper` |
| N09 | `return-value` | Stub result is not known to be integer |
| N10 | `assignment` | Parameter type of protocol method is incompatible |
| N11 | `assert-type` | Inferred result from stub is `object` |
| N12 | `call-arg` | Required usage parameter is missing |

Treat these as predicted findings, not a recorded checker output. For each case record the actual file, line, code and diagnostic message. Check both that the expected case was caught and that no unrelated error explains the failure. If a checker emits additional diagnostics (for example an `Any` return following an attribute error), explain them without silently altering the oracle. For N05 the location may be the function definition. A nonzero exit code by itself is insufficient: it might be an import failure or incorrect environment. If using Pyright, record its rule names and map them to the underlying incompatibilities rather than requiring mypy codes. Do not claim a verified static gate if the checker is not installed.

### 13.3 Controlled defect experiments

Create a copy of `quota.py` in a disposable exercise backup. Change one defect at a time, run the indicated test and complete suite, then restore the original before the next experiment. The predicted failures below are independent of the checker; several defective versions can still type-check successfully.

| Mutation | Exact change | Test expected to detect it |
|---|---|---|
| M01 | In `parse_limit`, remove `or type(raw) is not int` | `test_legacy_boolean`, `test_invalid_limit_types` |
| M02 | In `format_remaining`, replace `if value is None:` with `if not value:` | `test_zero` |
| M03 | In `remaining`, replace `return max(0, limit - used)` with `return limit - used` | `test_clamp` |
| M04 | In `remaining`, insert a second `source.read(key)` immediately after `limit = parse_limit(source.read(key))` | `test_single_read` |

For each mutation explain the violated contract. Passing type checks would not prove the absence of these defects. Run the entire restored suite after all four experiments. If a mutation does not fail, improve the tests rather than claim detection. Add one original mutation of your own and write an independent test that detects it.

### 13.4 Verification record to retain

Keep a short record (in your exercise directory, not the curriculum tree): interpreter, platform and tool versions; exact commands and output; expected and observed diagnostics by case; runtime tests; mutation evidence; restored test run; what assumptions are not verified; and a small explanation of each repair. Include only synthetic data, not machine-specific secrets or private paths. A checker exit zero must correspond to the same code and configuration you reviewed. If either runtime or static verification remains blocked, record it as such and resolve it before claiming lesson mastery.

## 14. Independent practice, engineering trade-offs and applications

Attempt the following independently, without copying the guided implementation. Use code assistance only after a first manual solution and test design. For each task, write down the intended input/output contracts before implementing. Submit source, positive and negative checker fixtures, tests, an explanation of repair decisions, and evidence. Use the same isolated environment and naming convention; do not add these files to the curriculum tree.

### E01 — Repair a typed model-label formatter (foundation)

You receive labels from a trusted local function typed as `object`. Implement `normalize_label(raw: object) -> str | None`: accept `None` and exact built-in strings, strip surrounding whitespace, reject an empty string after stripping, and reject non-string objects without coercion. Implement `label_display(value: str | None) -> str` to return `'(missing)'` for absence and the supplied normalized text otherwise. State whether the latter function assumes a validated label. The checker-negative fixture must try a string method on `object`, a string method on `str | None`, and a wrong return type. Repair each using the appropriate check or return contract, not an ignore.

| Input | Expected output or failure |
|---|---|
| `' daily '` | `'daily'` |
| `None` | `None`; display `'(missing)'` |
| `'   '` | `ValueError` |
| `42` or `True` | `ValueError` |
| String subclass | `ValueError` under exact-type policy |

Hints: use an `isinstance` check to establish string operations, and an exact-type check for the declared stricter policy. Do not use a truthiness check to decide type. Verify the returned string's value; the annotation cannot prove it was stripped. Complexity depends on the number of characters. No external logging or library installs beyond the approved checker.

### E02 — Diagnose a typed feature reader (intermediate)

Define `FeatureSource` with `read(feature: str) -> object`, a dictionary-backed fake, and `read_feature(source, feature) -> float | None`. Accept built-in `int` or `float` only (no booleans or subclasses), convert accepted numeric values to float, reject nonfinite or negative results, and preserve `None`. An integer too large to convert to float must become a documented `ValueError`; the domain deliberately permits conversion and possible precision loss, unlike the quota lab. Unknown features propagate `KeyError`. Implement tests for zero, a positive integer, a fractional float, `None`, `True`, negative, nonfinite, text, integer overflow and a missing key. Check a provider with the wrong parameter type and a consumer that uses the raw object without narrowing. Compare a cast to float with actual `float` conversion and explain why they differ. Use `math.isfinite`; no actual model or feature-store dependency is required.

Acceptance examples: `3` → `3.0`, `0.5` → `0.5`, `None` → `None`, `float('inf')` → `ValueError`, `'3'` → `ValueError`. Test the overflow case with a synthetic large integer such as `10**400`, not unbounded input. Propose a different policy for applications requiring exact integer preservation. Do not return zero for an invalid feature. Independently defend one type-checker diagnostic that your repair addresses and one behavioral test that static checking cannot replace.

### E03 — Audit a local stub and repair dynamic leakage (advanced)

Create a synthetic local dependency `legacy_labels.py` whose `read_label(key)` returns `'ok'` for `good`, `None` for `missing`, and `7` for `bad`; unknown keys raise `KeyError`. In a disposable copy, create a misleading stub claiming `-> str`. Demonstrate a caller calling `.upper()` that fails for the missing and bad keys. Then correct the stub to `-> object`, add a typed boundary that accepts text or `None` and rejects all other types, and update callers to handle absence. Build a positive fixture that asserts the static result of the boundary and a negative fixture that assumes the raw result is `str`. Test the runtime module independently of the stub. Do not leave the misleading stub in the final implementation.

Deliver a brief dependency review: exact local implementation revision, what the stub promises, what it cannot guarantee, tests covering all key outcomes, and a change policy for future provider versions. Explain why adding `Any` or `cast(str, ...)` at the consumer does not resolve the runtime mismatch. Discuss what would be different for a real separately distributed stub package: approved install, matching runtime version, import resolution, and monitoring for drift.

### Industry transfer

| Domain | Typical diagnostic risk | Engineering response |
|---|---|---|
| Backend | Nullable database column treated as always present | Model the union, handle missing rows explicitly |
| Data engineering | Connector returns dynamic rows or schema drift | Isolate uncertain types, validate before typed transformations |
| ML engineering | Optional hyperparameter used in arithmetic | Model defaulting and absence separately; validate bounds |
| MLOps | Metrics provider SDK changes its result contract | Versioned adapter, compatible stubs and contract tests |
| Generative AI | Tool results and API payloads treated as typed merely via cast | Validate actual values at the boundary before using them |
| Agent engineering | Callback wrapper loses accepted parameter shapes | Preserve callable contracts; test error and forwarding behavior |
| Platform/DevOps | Runtime config value is text though expected numeric | Explicit parsing and policy, never annotation-only conversion |

Typing should reduce uncertainty where it matters, not make simple code harder to read. Add annotations at public boundaries and important internal relationships first. For a legacy project, prioritize externally supplied data, broadly shared helpers, provider abstractions and areas with frequent failures. Expand strict coverage in reviewable increments. Avoid large speculative refactors solely to satisfy a checker; sometimes the smallest truthful union plus a guard is the right repair. On the other hand, an overloaded or generic abstraction that obscures a straightforward contract can be a source of diagnostics in its own right. Reuse earlier lessons rather than add complex typing constructs prematurely.

The runtime cost of ordinary annotations, casts and checker tools differs: static analysis runs as a development/CI activity; ordinary `cast` is a small runtime call, not a validation algorithm. Explicit checking or conversion consumes time and may allocate values. Design the validation once at the correct trust boundary where possible, and preserve validated invariants inside the domain. Avoid unmeasured performance claims, especially for large or nested external inputs. M11.09 extends this reasoning to complete validation contracts.

## 15. Knowledge assessment — attempt without AI first

Answer these questions in your own words, predict before running examples, then compare to the review prompts. Do not mark yourself correct merely because you recognize the syntax.

1. Why can `count: int = '12'` execute even when a checker reports an incompatible assignment?
2. What is the difference between a syntax error, a type-checker diagnostic and a runtime behavioral defect?
3. Which pieces of information should you read from a diagnostic before editing code?
4. What is the difference between an inferred static type and the runtime type of a value?
5. Why can `reveal_type` give a different observation at runtime than in static analysis?
6. Does calling `assert_type` successfully at runtime establish its static assertion?
7. Why can assigning a `list[int]` to a mutable `list[object]` contract be unsafe?
8. What are three different meaningful repairs for a function that accidentally falls through without a return?
9. Why can passing the wrong argument type produce a normal runtime result yet still violate a return contract?
10. Why is a missing-member error not always just a missing implementation?
11. Why can a method present on one union alternative still be unavailable at a call site?
12. What is lost when you replace a `str | None` annotation with `Any`?
13. How do `Any` and `object` differ when calling `.upper()`?
14. How can dynamic typing information from an imported module affect callers?
15. Does mypy strict mode reject every use of `Any`?
16. Why does `cast(int, '12')` not make arithmetic safe?
17. What is the proof obligation behind a justified cast?
18. Why can a list cast after checking all elements become invalid later?
19. What is the difference between `isinstance(raw, int)` and the lab's exact built-in integer policy?
20. Why does truthiness misrepresent zero in the quota domain?
21. What does a `.pyi` file describe, and what actually executes at runtime?
22. Why must stubs be checked against the installed library version?
23. Why is global missing-import suppression dangerous?
24. When might a narrowly scoped suppression be defensible, and what evidence would you retain?
25. Why must a negative checker fixture be analyzed independently from the passing target?
26. Why does a nonzero checker exit status not prove that the intended diagnostic occurred?
27. Which quota defect mutations could still satisfy the annotated return types?
28. How would you independently verify an AI-generated claim that all typing errors are fixed?

### Self-review reference (open only after attempting)

1–6: The interpreter uses actual objects and normal operation semantics, whereas the checker analyzes declarations and inference. A behavioral invariant is separate from both. Read the location, inferred and expected types and diagnostic category. Runtime introspection observes actual objects; imported `assert_type` returns its argument. A static tool must run to provide static evidence.

7–11: A wider mutable list interface permits writes that violate narrower aliases. Missing returns can be repaired with a specified fallback, explicit absence, or documented exception. Correct runtime arithmetic may happen under an incompatible annotation, but callers depend on the promised type. Missing attributes can arise from wrong names, wrong receiver types or incomplete typing information. Union operations require compatibility with all remaining alternatives.

12–18: `Any` can let unchecked interactions pass; a precise union preserves alternatives and `object` requires narrowing for specialized methods. Dynamic return information can propagate across calls. Strict mode enables selected checks, not a universal ban. `cast` returns the same object. Justify the target using actual evidence and stable invariants; aliases can invalidate mutable container assumptions.

19–24: `bool` is an integer subtype, but exact-type policy rejects it and integer subclasses; range and meaning need separate checks. `None` and zero differ. Stubs inform analysis but do not execute the runtime implementation; verify their accuracy and versions. Broad suppression can hide real findings. A narrow waiver needs a known false positive, actual evidence, a specific scope, owner and removal condition.

25–28: Separate passing and negative targets; inspect actual diagnostic locations and categories. Import failure or missing tool also yields nonzero status. All four guided mutations can produce statically acceptable-looking programs under ordinary integer/union contracts while violating behavior. Review source and config diffs, verify actual tools and targets, run protected negative fixtures and independent runtime tests; preserve evidence.

## 16. Lesson mastery gate and downstream handoff

| Criterion | Required independent evidence |
|---|---|
| G01 | Explain static checking, runtime behavior and behavioral validity separately |
| G02 | Reproduce and interpret an incompatible assignment diagnostic with actual checker output |
| G03 | Repair argument, return, attribute and union incompatibilities without broad suppressions |
| G04 | Explain and demonstrate dynamic leakage from `Any` and safe narrowing from `object` |
| G05 | Demonstrate cast identity and defend a valid cast or avoid it through better structure |
| G06 | Explain stub resolution and verify a local dependency's actual behavior |
| G07 | Run passing checker target and identify every intended negative case by location/category |
| G08 | Pass runtime acceptance tests and detect the four controlled defects, then restore |
| G09 | Complete at least two independent tasks including E03; defend the remaining task's design |
| G10 | Record versions, config, commands, outputs, limitations and one independent counterexample |
| G11 | Independently review a proposed repair, identify unsafe `Any`, cast or suppressions and explain a better approach |

This is a lesson-level learning gate, not a replacement for Module 11's completion gate. If your checker is unavailable, complete the runtime practice and document the blocker, but do not claim G02/G07 achieved until actual static evidence is available. Review failed criteria, correct the smallest underlying problem, and rerun verification. If you cannot explain why the repair works, do not rely on AI-generated code or a passing tool result alone. Record actual learning evidence in your stage tracker; document generation does not establish learner mastery.

**Compatibility:** function annotation syntax dates to Python 3.0, `typing.cast` to 3.5, and variable annotation syntax to 3.6; built-in collection parameterization ordinarily requires 3.9+, union expression syntax 3.10+, and runtime `typing.assert_type`/`typing.reveal_type` 3.11+. Use the roadmap's Python 3.13 baseline. The third-party checker must support the target version; consult installed-version documentation. On earlier interpreters, some helpers can be supplied by compatible `typing_extensions` releases, but that does not backport Python grammar. This lesson uses no backport package. An actual interpreter run, not just a checker version flag, establishes the runtime behavior of that interpreter.

**Next topic:** `09-runtime-validation-vs-static-type-checking.md`, in this same subcategory. It builds on the distinction between declared types and actual data, extending the scalar boundary to application validation, nested data structures, coercion and model validation. The module project `Projects/01-typed-validation-contracts.md` integrates the earlier interface and typing lessons. Preserve the diagnostic workflow, independent tests and evidence record for those tasks. Stop after this lesson until the required mastery and progression conditions are met.
