# 04 — Feature Availability and Version-Specific Syntax Checks

**Discipline:** 02-Python Programming & DSA  
**Stage:** 01-Programming & Computational Thinking  
**Category:** C07-Advanced Python Language and Runtime Engineering  
**Module:** 24-Modern-Python-Language-Features-and-Version-Compatibility  
**Subcategory:** SC02-Version-Feature-and-Runtime-Compatibility  
**Lesson:** 24.04 | Core

## 1. Purpose, prerequisites and learning contract

Imagine maintaining a Python library that formats machine-learning evaluation results. Your customers currently run Python 3.13. Your team discovers template string literals in Python 3.14 and wants to adopt them without breaking existing customers. A colleague suggests putting the new syntax inside an `if sys.version_info >= (3, 14)` block. The code looks reasonable but the application fails before it prints its first message on Python 3.13.

Why? The interpreter must understand the source file before any ordinary statement in that file can run. The version guard is itself a statement in that source file. It cannot rescue an earlier failure to compile the file. On the other hand, a version guard may correctly protect a reference to an API that does not exist on an older runtime, because an ordinary name or attribute reference is valid syntax there.

This distinction is central to compatibility engineering. Lesson 24.03 established a release-support policy and the difference between an eligible environment and a verified environment. This lesson turns those decisions into concrete syntax, API and behavioral checks. You will learn to locate the stage at which incompatibility occurs, design an appropriate feature boundary, and collect evidence from actual interpreters. Lesson 24.05 adds dependencies, ABI, distribution and platform dimensions; Lesson 24.06 applies the techniques to a controlled migration.

### 1.1 Learning outcomes

After completing this lesson, you should independently be able to:

- Classify a feature as new syntax, an API, changed behavior, an implementation capability or a combination of these.
- Identify a feature's documented minimum version and any changed semantics; inspect the actual running interpreter.
- Predict whether a version guard, capability probe, optional import or source isolation can handle a given compatibility problem.
- Use `compile()`, `ast.parse()`, `py_compile` and `compileall` for their distinct purposes, including negative controls.
- Explain the limitations of grammar simulation, import discovery and static analysis; never confuse those checks with actual older-runtime execution.
- Distinguish a missing optional dependency from a broken installed dependency; propagate unexpected failures.
- Select and test a small compatibility wrapper or vetted backport while preserving public contracts.
- Design version-dependent tests without putting incompatible syntax in a file the minimum runtime must collect.
- Create a repeatable per-interpreter compile/import/test pipeline and evidence matrix with explicit missing rows.
- Review AI-generated compatibility fixes, including independent test design and diagnosis.

### 1.2 Prerequisites and entry diagnostic

| Curriculum owner | Required knowledge | Entry task |
|---|---|---|
| Modules 02–04 | Strings, expressions, conditionals, scope, functions | Explain when a function body executes versus when a source file is parsed. |
| Module 06 | Exception hierarchy, syntax vs runtime failures | Explain why a `try` inside a malformed file cannot catch that file's syntax error. |
| Module 08 | Import boundaries, environments, dependency management | Locate the running executable and distinguish a distribution from its import name. |
| Modules 09, 20 | Unit/regression tests, CI | Write a negative assertion and explain what a skip does not establish. |
| Modules 11, 16, 22 (initial) | Type annotations, contracts and packaging constraints | Explain why a type annotation or `Requires-Python` declaration is not a runtime test. |
| 24.01–03 | F-/t-strings, warnings, release policy | State the first versions of PEP 701 syntax and t-strings; identify the proposed 3.13–3.14 policy and 3.15 evaluation row. |

Perform the diagnostic without AI. If an entry task fails, revisit the owning lesson rather than memorizing a workaround. You need neither compiler construction nor native-extension expertise. This lesson introduces only enough compilation and import machinery to reason about compatibility.

### 1.3 Study plan and safe environment

Suggested study allocation: 3–4 hours, plus extra time for acquiring approved runtimes or investigating missing rows. Read Sections 2–11, type the examples, predict outputs before running, complete the guided lab and then attempt independent work. The suggested time is not an assessment criterion.

Use an owned local scratch directory, an editor and a terminal. The core code is standard-library-only and is designed for CPython 3.13 and 3.14; 3.15 is an evaluation target. Prefer a current maintained patch from a trusted distribution for each real environment. Record full versions rather than assuming that a command called `python` launches your intended runtime. Do not modify the system interpreter. Use separate disposable virtual environments when needed. No credentials, GPU, paid API, network requests or external packages are required by the main lab.

Examples marked **standalone** can be saved individually in scratch files and run with `python example.py`; do not concatenate them into one file. Run with normal optimization settings (without `-O` or `PYTHONOPTIMIZE`) so demonstration assertions remain active; production validation uses explicit exceptions rather than assertions. Snippets that contain unsupported syntax are represented as fixed source strings or isolated files. A result described as expected is a teaching oracle, not a record of your own execution. If an interpreter is unavailable, mark that row **blocked**, not passed. Never fetch, compile or execute arbitrary source supplied by a stranger, a model or a user of a production service.

## 2. The compatibility model: five different questions

### 2.1 Vocabulary

A **language feature** is a construct specified by Python (e.g. a type alias statement). A **grammar** defines legal arrangements of tokens. A **parser** converts recognized source structure into a representation the compiler can process. A **syntax floor** is the oldest language version whose grammar accepts all required source files. A **runtime** is the executing interpreter and its available facilities; the runtime can differ by version, implementation and build. An **API** is a callable or other interface exposed by a library or runtime. A **capability** is a specific operation the environment actually provides under the required contract. A **backport** is a separate implementation or distribution that provides functionality associated with a newer version on older supported environments. A **compatibility shim** or wrapper is a narrow adapter that presents one stable interface over differing implementations.

### 2.2 Five questions, not one

| Layer | Engineering question | Example failure | Evidence |
|---|---|---|---|
| Source/grammar | Can this interpreter recognize required source? | `SyntaxError` on `t"..."` in 3.13 | Compile that file on the actual interpreter |
| Compilation | Can the recognized program become executable code? | `return` outside a function | Compile the complete source |
| Runtime/API | Does the actual environment provide the requested operation? | Missing `itertools.batched` or unsupported keyword | Import, inspect, call a bounded specimen |
| Behavior | Does the operation meet the required contract? | Changed result, exception, defaults or encoding | Regression tests against independent expected values |
| Environment/artifact | Can the required distribution work on the selected OS/build/dependencies? | Incompatible native wheel | Install/import/test the exact artifact in that row (24.05) |

A parser can accept `service.new_method()` without knowing whether `service` exists or whether the method works. This makes many APIs adaptable at runtime. It does not make an unknown grammar production adaptable in the same file.

Consider `requires-python = ">=3.13"`. This is installer-facing eligibility metadata; it neither runs the source compiler nor tests behavior. It also has no upper limit, unlike the explicit 3.13–3.14 stable-series policy proposed in 24.03. Keep the declaration, tested matrix, public policy and source floor aligned. A package need not claim every possible interpreter implementation simply because its version range permits installation.

### 2.3 A compatibility decision pipeline

```text
Feature proposed
  |
  +-- New grammar? ---- yes ---> can the minimum interpreter compile the file?
  |                               no -> rewrite, isolate artifact, or raise floor
  |
  +-- New/changed API? --------> check documented capability and actual environment
  |                               absent -> supported fallback or explicit failure
  |
  +-- Behavior contract? ------> independent normal, boundary, error tests
  |
  +-- Required distribution? -> install/compile/import/test in real matrix rows
  |
  +-- Evidence incomplete? ---> blocked/unverified; no support claim
```

These questions are cumulative, not mutually exclusive. A t-string introduces both syntax and a new runtime representation. A library may expose a function with the same name but a changed contract. A version number alone will not distinguish these.

## 3. Version-specific features and how to investigate them

### 3.1 A feature inventory

The following table contains representative introduction versions, not a complete release catalog or an application support promise. Earlier series are included for historical reasoning; you do not need to install them for this lesson.

| Feature | First Python version | Kind | Compatibility implication |
|---|---:|---|---|
| f-string literal | 3.6 | Grammar + expression behavior | Unsupported by older grammar |
| Assignment expression `:=` | 3.8 | Grammar | An ordinary runtime guard cannot hide it |
| Built-in generic annotation `list[int]` | 3.9 | Runtime support in built-in types | Bracket expression itself predates 3.9; evaluation can fail on older runtimes |
| Structural pattern matching `match`/`case` | 3.10 | Grammar | Older grammar may reject the statement |
| `tomllib` | 3.11 | Standard library API | An approved `tomli` backport can be considered for earlier supported versions |
| `type Alias = int`, `def f[T](...)` | 3.12 | Grammar + typing semantics (PEP 695) | Use older compatible syntax or isolate implementation |
| Quote reuse inside f-string expression | 3.12 | Grammar change (PEP 701) | Rewrite quotes for earlier versions |
| `itertools.batched` | 3.12 | Library API | Name availability alone does not establish support for every keyword |
| `itertools.batched(..., strict=True)` | 3.13 | API extension | The function exists on 3.12, but that keyword does not |
| `warnings.deprecated` | 3.13 | Library API (PEP 702) | Consider documented alternatives or an approved backport when needed |
| t-string literal and `string.templatelib` | 3.14 | Grammar + library representation (PEP 750) | Isolate newer syntax; library shim alone cannot teach an older parser |

A common error is to assume all syntax with a newer semantic meaning is syntactically new. `list[int]` is an ordinary subscript expression; on an older implementation where built-in types are not subscriptable this way, eager evaluation can fail. In contrast `type Alias = int` is a statement introduced in 3.12 and requires newer grammar. Postponing annotation evaluation may defer some API problems in annotations but cannot make an unsupported statement legal. `typing.TYPE_CHECKING` is an ordinary runtime constant; its branch is still parsed. Review the actual annotation behavior of the target release (including changes in 3.14) before relying on it.

### 3.2 Research procedure

For each feature in a proposed change:

1. Write down the smallest representative source form and the contract you actually need (e.g. incomplete batch raises `ValueError`).
2. Inspect the version-specific Python language/library documentation, accepted PEP if relevant, and the target release's What's New / removed APIs. A PEP's intended feature version is useful, but shipped documentation and execution take precedence for actual behavior.
3. Record introduction, changes, removal/deprecation status, platform/build caveats and whether the feature is public. Do not infer support for one method from a module introduction date alone.
4. Compare the feature floor with the minimum supported series and actual dependency constraints established in 24.03. Decide whether you need it at all.
5. Create a small trusted probe with a positive and negative oracle; run on actual environments. Separate documented expectation from observed result. An absent or failing capability is not proof of a faulty interpreter: it may be outside its documented contract.
6. Capture the source revision, environment, exact command, status and test evidence. Re-evaluate after dependency changes or runtime upgrades.

Operational reference locations: `https://docs.python.org/3.13/`, `https://docs.python.org/3.14/`, `https://peps.python.org/`, and the official release information used in 24.03. Choose the appropriate release in the documentation selector; do not use an unversioned development page as your minimum-version contract.

## 4. Why a version guard cannot hide unsupported syntax

### 4.1 Source-to-execution awareness

A simplified CPython model is:

```text
source bytes / text
  -> decode/tokenize/parse
  -> abstract syntax tree (AST)
  -> compiler analyses (including scope and context checks)
  -> executable code object(s)
  -> execute module statements, including if/try/import
  -> functions called and runtime operations performed
```

An AST describes program structure without executing it. A code object represents compiled program code and related data. The diagram deliberately abstracts internal compiler passes and caches. CPython may load an already compiled cache for a valid import; that does not make incompatible source portable or make bytecode a stable cross-release format. Other Python implementations need not use CPython's internal bytecode design. Module 27 owns the detailed compilation pipeline, frames and bytecode.

### 4.2 The failing guard (standalone S01)

The incompatible syntax is a fixed string so the specimen itself remains valid on 3.13. We ask the current compiler to examine it, not to execute it.

```python
import sys

source = '''import sys
if sys.version_info >= (3, 14):
    name = "Ada"
    message = t"Hello {name}"
else:
    message = "Hello Ada"
'''
try:
    result = compile(source, "guard_demo.py", "exec", dont_inherit=True)
except SyntaxError as exc:
    print(type(exc).__name__, exc.lineno)
    assert sys.version_info[:2] < (3, 14)
else:
    assert sys.version_info[:2] >= (3, 14)
    print(type(result).__name__)
```

On CPython 3.13 the expected output is `SyntaxError 4`. On a conventional 3.14 release the expected output is `code`. The line number is useful for this specific specimen, not a cross-version diagnostic contract. A syntax error happens before the import or the comparison. Even `if False`, a function never called, or a `try/except SyntaxError` surrounding the invalid syntax inside the same module cannot help. A *different* already compiled file can catch `SyntaxError` raised when it explicitly compiles or imports a malformed file; that is a diagnostic technique, not a substitute for a clean source boundary.

A version guard around a **valid expression** is different (standalone S02):

```python
import sys
import itertools

if sys.version_info[:2] >= (3, 13):
    batches = list(itertools.batched([1, 2, 3, 4], 2, strict=True))
else:
    # This branch has a deliberately narrower contract: input is a known fixture.
    batches = [(1, 2), (3, 4)]
assert batches == [(1, 2), (3, 4)]
print(batches)
```

All syntax in this specimen is recognizable by the versions being discussed. Attribute resolution and the call happen only if their branch runs. The literal fallback is intentionally a demonstration, not a general batching algorithm; a real wrapper is developed later.

### 4.3 Decision table

| Proposed workaround | Handles grammar? | Handles API absence? |
|---|---|---|
| `if sys.version_info ...` around new syntax in the same file | No | Can guard valid-syntax references |
| `try/except ImportError` in a valid common file | No, not for that file's own unsupported syntax | Can handle a narrowly defined missing dependency |
| `if TYPE_CHECKING:` containing new syntax | No | Can avoid some runtime imports |
| `from __future__ import annotations` | No | Can defer some annotation evaluation, not arbitrary operations |
| A separate new-version module/artifact | Yes, if the old runtime never needs to compile it | Yes, when selected under a verified policy |
| Backport package | Normally no for native grammar | Potentially, for its documented API |
| Raise minimum version | Yes if all required grammar and dependencies fit | Not proof that APIs or behavior work |

When you have a choice, favor the simplest compatible implementation if the new feature adds no necessary capability. Do not add a dynamic compiler to a service simply to avoid writing compatible source.

## 5. Current-interpreter syntax and compilation checks

### 5.1 `compile()` as a controlled diagnostic

`compile(source, filename, mode, flags=0, dont_inherit=False, optimize=-1)` can compile a string, bytes or AST. The `filename` parameter is a diagnostic label; it does not read that file. The mode describes what you are compiling: `exec` for a suite of statements, `eval` for an expression, `single` for interactive-style input. Mode names are not permission to execute. Normally the result is a code object; appropriate AST flags can request an AST instead. `dont_inherit=True` isolates the compilation from inherited future flags in the caller; explicit future imports inside the source still apply. `optimize` controls compilation optimization (`-1` uses interpreter setting); it does not choose a Python grammar version. For reproducible small checks specify `optimize=0` when it matters.

The compiler can report syntax, scope/context or invalid argument errors. Treat `SyntaxError` as a compile rejection, not as the only possible failure. Invalid input arguments can raise other exceptions; resource failures are not evidence of feature absence. Avoid broad `except Exception` that labels every failure as a syntax incompatibility. The examples use a fixed trusted source inventory, not an online syntax-checking service.

### 5.2 Example — independent compile cases (S03)

```python
from types import CodeType

cases = (
    ("expression", "2 + 3", "eval", True),
    ("statements", "x = 2\ny = x + 3\n", "exec", True),
    ("interactive", "2 + 3", "single", True),
    ("broken", "x =", "exec", False),
    ("outside_function", "return 42", "exec", False),
    ("runtime_name", "missing_function()", "exec", True),
)
for label, source, mode, expected in cases:
    try:
        result = compile(source, label, mode, dont_inherit=True, optimize=0)
    except SyntaxError:
        actual = False
    else:
        actual = isinstance(result, CodeType)
    print(label, actual)
    assert actual is expected
```

Expected outcomes in order: True, True, True, False, False, True. The last expression names a function that does not exist in this program, yet compilation succeeds. Name resolution is a different stage. `return` outside a function looks like a grammatical statement but fails compilation because of its context. We never execute any code object here.

Notice that the compiler must also validate code within function definitions and branches even if they will not be executed. That is why invalid syntax in a dead branch still fails. It is not necessary to simulate the branch or install a package to reproduce a compile-time rejection.

### 5.3 Failure taxonomy and debugging

| Observation | Interpretation | Next action |
|---|---|---|
| `SyntaxError` from `compile` | Source rejected by this compiler (grammar or compile-time context) | Locate exact syntax and target grammar; inspect surrounding scope |
| Successful code object | Current compiler accepted source | Proceed to import and behavioral checks |
| Runtime `NameError` | Name lookup failed when an operation executed | Check binding, environment and branch |
| Runtime `AttributeError` | Attribute lookup failed (possibly inside a custom accessor) | Inspect documented API and error origin |
| Runtime `TypeError` | Call/operation violated a type or argument contract, or another internal error | Investigate call signature and full traceback, not just the version |
| Resource error or timeout | Check could not finish reliably | Stop, report blocked/error; reduce controlled workload |

When recording errors, keep type, source label, relevant line and command, not secrets or complete paths from an unrelated machine. Avoid assertions on the exact wording of parser messages, which may improve or change by release.

## 6. AST grammar checks and their limitations

### 6.1 What `ast.parse` provides

The standard-library `ast` module exposes a tree of Python syntax nodes. `ast.parse(source, filename='<unknown>', mode='exec', ..., feature_version=None)` normally returns a tree (`Module` for exec mode, `Expression` for eval mode). On Python 3.13 it also accepts an `optimize` argument. The option `feature_version=(3, minor)` requests a best-effort grammar restriction in that **current** parser. Python 3.13 documents the supported range as 3.7 through the current minor, with major fixed at 3; use only documented in-range settings. Do not attempt to emulate a future parser or rely on undocumented acceptance of arbitrary values. The lower bound and grammar implementation may change in later versions.

The AST tree is not a running program and it does not perform every compile-time validity check. It also reflects the current interpreter's AST node representation, not necessarily that of the simulated release. Code generators and transformations are reserved for Module 26. Here we use the AST only to inspect parse acceptance.

### 6.2 A historical grammar experiment (S04)

```python
import ast

cases = {
    "ordinary": "x = 1",
    "pattern": "match x:\n    case 1: pass\n",
    "alias": "type UserId = int",
}
expected = {
    "ordinary": [True, True, True],
    "pattern": [False, True, True],
    "alias": [False, False, True],
}
for label, source in cases.items():
    observed = []
    for minor in (9, 11, 12):
        try:
            tree = ast.parse(source, filename=label, feature_version=(3, minor))
        except SyntaxError:
            observed.append(False)
        else:
            assert isinstance(tree, ast.Module)
            observed.append(True)
    print(label, observed)
    assert observed == expected[label]
```

Expected on the teaching CPython 3.13 parser:

| Source | Requested 3.9 grammar | Requested 3.11 grammar | Requested 3.12 grammar |
|---|---|---|---|
| ordinary | Accept | Accept | Accept |
| pattern | Reject | Accept | Accept |
| alias | Reject | Reject | Accept |

Interpret carefully: these are results of asking one parser three questions. They are not three interpreter executions. The `match x` specimen is a parse-only example; `x` is not defined here. An older actual interpreter might differ from its approximation. If a best-effort probe gives an unexpected result on a later runtime, retain the observation and investigate rather than forcing the expected table to pass or declaring the historical version supported.

### 6.3 Two concrete counterexamples to overclaiming (S05)

```python
import ast

# Accepted AST, but invalid compilation context.
tree = ast.parse("return 42")
assert isinstance(tree.body[0], ast.Return)
try:
    compile(tree, "return_demo", "exec")
except SyntaxError:
    print("AST accepted; compiler rejected context")
else:
    raise AssertionError("unexpected compilation success")

# Grammar can accept a reference to a library that older versions lack.
source = "import tomllib\nconfig = tomllib.loads('n = 3')"
ast.parse(source, feature_version=(3, 10))
compile(source, "api_demo", "exec")
print("grammar accepted; API not checked")
```

Expected output:

```text
AST accepted; compiler rejected context
grammar accepted; API not checked
```

In the second example the grammar accepts the ordinary import and attribute syntax under a 3.10 grammar request. It cannot prove the module is available on 3.10 (the standard library added `tomllib` in 3.11). It also cannot establish that a third-party module with that name, if present, conforms to the contract. A syntax check must be followed by import and execution evidence.

### 6.4 F-string grammar subtlety (S06)

```python
import ast

portable = '''f"{record['score']}"'''
modern = '''f"{record["score"]}"'''
for name, source in (("portable", portable), ("modern", modern)):
    tree = ast.parse(source, mode="eval")
    assert isinstance(tree.body, ast.JoinedStr)
    print(name, "current parse accepted")
    for minor in (11, 12):
        try:
            ast.parse(source, mode="eval", feature_version=(3, minor))
        except SyntaxError:
            status = "rejected"
        else:
            status = "accepted"
        print("requested", minor, status)
```

The current CPython 3.13 grammar accepts both. The historical expectation is that the quote-reuse specimen needs 3.12, but the modern parser's grammar restriction is only best effort. In one CPython 3.13.5 run, both the 3.11 and 3.12 grammar requests accepted both specimens, including quote reuse. This is a counterexample to treating a historical grammar request as the historical interpreter itself. Compare your observation with an actual 3.11 interpreter only if you have an approved environment and a genuine need for that historical target. No assertion is made about the approximation for the quote-reuse case. The compatible rewrite is usually simpler than adding a version-specific f-string branch. This is a useful reminder that some grammar evolution involves revisions to existing syntax, not a new keyword.

### 6.5 Complexity and trust boundary

For a source of length N, at least reading N characters is required when scanning the entire source. Tree size and compilation costs depend on token structure, nesting, optimizations and implementation; do not promise a general O(N) upper bound. Repeated grammar checks repeat work, and ASTs/code objects allocate memory. A very complex input can exceed parser/AST limits or crash an interpreter. Use small fixed samples, restrict input length and count, and avoid compiling untrusted source in your application. A timeout is not a security sandbox or a memory guarantee. For static analysis of externally supplied repositories use an approved isolated analysis environment and separate organizational security policy. No such service is constructed in this lesson.

## 7. Feature detection versus version detection

### 7.1 Inspect actual identity

Version detection uses a known version boundary. Capability detection checks a specific available operation. Both are needed in real systems. `sys.version_info` is a structured language-version record with major, minor, micro, releaselevel and serial; use tuples or named fields, never lexicographic strings. `sys.implementation.name` identifies the implementation, and `sys.implementation.version` describes that implementation's version. `platform.system()` and `platform.machine()` describe the host. These facts do not imply feature behavior, binary compatibility or optional build flags. Use the release policy from 24.03 for eligibility, separately from feature selection.

Example (S07):

```python
import sys
import platform
import itertools
import warnings
from importlib.util import find_spec

print("language", sys.version_info[:3], sys.version_info.releaselevel)
print("implementation", sys.implementation.name)
print("implementation version", sys.implementation.version[:3])
print("platform", platform.system(), platform.machine())
print("batched callable", callable(getattr(itertools, "batched", None)))
print("deprecated callable", callable(getattr(warnings, "deprecated", None)))
print("tomllib discoverable", find_spec("tomllib") is not None)
assert (3, 9) < (3, 13)
```

On a conventional CPython 3.13 environment the three capability/discovery indicators are expected to be True. This snippet does not establish whether the functions accept particular keywords or whether `tomllib` can be imported. `sys.version_info[:2] >= (3, 14)` also includes a 3.14 pre-release, future minors and possibly an unintended major version. It is a feature-floor approximation, not a production admission policy. Check stable-release policy independently; evaluate supported implementation/build explicitly. Never modify `sys.version_info` to pretend that an old parser exists.

### 7.2 Capability probes: strengths and limits

| Mechanism | Useful for | What it cannot guarantee |
|---|---|---|
| `sys.version_info` | Documented grammar/semantic version boundaries | Actual function behavior, backports, policy or platform support |
| `hasattr(obj, name)` | Convenient attribute existence check on trusted objects | It can invoke dynamic access, hide an internal `AttributeError`, or find a non-callable value |
| `getattr(obj, name, None)` + `callable` | Identify a potential callable | Signature, correctness or absence of side effects |
| `inspect.signature(fn)` | Inspect callable shape where supported | Some native callables lack signatures; wrappers can advertise misleading metadata |
| `find_spec(name)` | Candidate module discovery | Import success, actual API, provenance or safe operation |
| Small deterministic behavior probe | Confirm a specific contract in a controlled environment | General correctness, large workloads or other environments |

Do not inspect arbitrary untrusted objects: attribute access, module finders and imports can run code. Use approved modules and ordinary typed interfaces; Module 26 explains dynamic access in detail. Avoid checking private names unless a documented implementation-specific requirement justifies the dependency. Do not rely on string searches in `dir()` as exhaustive capability inventory.

### 7.3 Changed API signature: `batched` (S08)

```python
import itertools
import inspect
import sys

fn = getattr(itertools, "batched", None)
if not callable(fn):
    print("batched absent")
else:
    try:
        parameters = inspect.signature(fn).parameters
    except (TypeError, ValueError):
        print("signature unavailable; no shape claim")
    else:
        print("strict parameter visible:", "strict" in parameters)
    if sys.version_info[:2] >= (3, 13):
        assert list(fn([1, 2], 2, strict=True)) == [(1, 2)]
        try:
            list(fn([1, 2, 3], 2, strict=True))
        except ValueError:
            print("incomplete batch rejected")
        else:
            raise AssertionError("strict contract not met")
    else:
        print("strict test not selected on this series")
```

CPython 3.13 is expected to expose `strict` and reject an incomplete batch when strict mode is enabled. The function is lazy; merely constructing the iterator does not prove that consuming it succeeds. On 3.12 the function exists but the standard-library strict keyword does not. Signature presence is useful evidence for shape, not behavior. In this trusted stdlib example the version check selects a known documented contract; the actual call verifies it. A generic `try: result = fn(...); except TypeError: retry_without_keyword()` is dangerous because the exception may originate inside the function, or the retry may duplicate side effects or consume a one-shot iterator. If an undocumented API behaves differently, fail clearly and investigate.

## 8. Import-time compatibility and optional dependencies

### 8.1 Distinguish discovery, loading and execution

An ordinary import first obtains a module (possibly cached), searches for it if needed, loads and executes initialization as applicable, and binds a name. A module may be discoverable but fail compilation, fail to load a binary, raise an error while importing a dependency, or run faulty top-level code. A symbol imported with `from module import name` can fail even when the module itself imports. The module can also be shadowed by a local file with the same name.

`importlib.util.find_spec()` returns a candidate module specification or `None` when not found; it can raise errors, and discovery of a dotted name may import the parent package. Custom finders can have side effects. Use known trusted names, not arbitrary strings supplied by external users. `importlib.import_module()` actually imports a module and can execute its top-level code. Module 27 covers finders, loaders, `sys.modules` and import caches in depth.

### 8.2 Missing module versus broken module (S09)

A precise optional top-level import fallback checks the name on `ModuleNotFoundError`. The following standalone example uses a temporary directory and owned synthetic module. It creates a fixed module whose own dependency is missing, shows that discovery succeeds, and checks that the exception is not mistaken for the optional module being absent. It does not install dependencies or run arbitrary source.

```python
import importlib
import importlib.util
import sys
from pathlib import Path
from tempfile import TemporaryDirectory

optional = "lesson24_04_optional_demo"
missing = "lesson24_04_missing_dependency_demo"
assert importlib.util.find_spec(optional) is None
assert importlib.util.find_spec(missing) is None
with TemporaryDirectory() as folder:
    Path(folder, optional + ".py").write_text(
        f"import {missing}\n", encoding="utf-8"
    )
    sys.path.insert(0, folder)
    try:
        importlib.invalidate_caches()
        assert importlib.util.find_spec(optional) is not None
        try:
            importlib.import_module(optional)
        except ModuleNotFoundError as exc:
            assert exc.name == missing
            assert exc.name != optional
            print("discoverable but broken dependency:", exc.name)
        else:
            raise AssertionError("unexpected import success")
    finally:
        sys.path.remove(folder)
        sys.modules.pop(optional, None)
        sys.path_importer_cache.pop(folder, None)
        importlib.invalidate_caches()
```

Expected: `discoverable but broken dependency: lesson24_04_missing_dependency_demo`. Run this in a fresh process; the scratch module names must not exist beforehand. The temporary directory is removed automatically. The path modification is local to the process and cleaned up. It is not a recommended production import mechanism.

### 8.3 A backport decision example

`tomllib` is standard on 3.11+. If a separate legacy product supports an earlier version for a justified reason, it may select the approved `tomli` distribution instead, subject to metadata, provenance and contract tests. For this module's proposed 3.13 minimum, a TOML backport is unnecessary. The following is a standalone standard-path demonstration (S10), not a new support policy for this curriculum.

```python
try:
    import tomllib as toml_reader
except ModuleNotFoundError as exc:
    if exc.name != "tomllib":
        raise
    # Only for a legacy environment with a vetted, preinstalled backport.
    import tomli as toml_reader

assert toml_reader.loads("batch_size = 8") == {"batch_size": 8}
try:
    toml_reader.loads("batch_size = ")
except toml_reader.TOMLDecodeError:
    print("invalid TOML rejected")
else:
    raise AssertionError("invalid TOML accepted")
```

The normal branch is expected on 3.13. The fallback is not invoked on that interpreter, and it is not verified merely by running the normal branch. The explicit check prevents an unrelated missing transitive dependency from triggering a silent fallback; it is not an absolute proof of absence in the presence of arbitrary import hooks or a malicious module. For a top-level optional package under a trusted import configuration this is a reasonable narrow guard. If an import fails with `ImportError` for a missing symbol, `SyntaxError`, binary loader failure, or application exception, preserve the error. Do not turn a broken installation into a degraded mode without policy authorization.

A legacy package might express a conditional dependency in its approved `pyproject.toml`, e.g. `dependencies = ["tomli; python_version < '3.11'"]`. This is an illustrative marker; it is not a locked or verified dependency specification. Module 22 owns distribution and Module 24.05 owns the real dependency matrix. Verify the selected backport version's `Requires-Python`, API compatibility, maintenance status, license, security and pins/lock before adoption. Do not install a package merely because an AI suggested its name. Never automatically install a backport at import time. If fallback is necessary but unavailable, fail with a clear setup error. A backport cannot introduce native t-string syntax into an old parser.

## 9. Conditional implementation selection and compatibility wrappers

### 9.1 Decide on an approach before writing code

| Option | Use when | Cost and limitation |
|---|---|---|
| Compatible source only | The feature is syntactic convenience or the required contract is already available | Least maintenance; may forego newer abstractions |
| Capability probe and fallback | A trusted API varies but one stable contract is feasible | Two code paths and two sets of tests; fallback can drift |
| Version selection | A documented version boundary defines a real semantic change | Clear decision but insufficient on its own for variant runtimes |
| Separate feature-specific module or artifact | New grammar is essential or dependencies conflict | Must control what is compiled, installed, discovered and tested in each artifact |
| Raise minimum version | Value justifies ending support and consumers can migrate | Requires approved policy, communication, evidence and migration plan |

Design a stable public contract first: accepted inputs, output, exceptions, side effects, laziness, resource bounds and any guarantees the caller relies on. Select the implementation at a boundary rather than sprinkling checks throughout application logic. Keep fallback behavior observable in diagnostic evidence, not as unannounced failure concealment. When the last supported runtime requiring a fallback is retired, review removal under the deprecation policy from 24.02.

### 9.2 Worked compatibility wrapper: bounded batching (standalone S11)

A data pipeline needs batches of integers of size 1–64, including the ability to reject a final incomplete batch. Suppose a legacy product also supports 3.11/3.12 (this is a hypothetical contract, not a change to the lesson's 3.13 baseline). The standard-library `batched` supports `strict` starting in 3.13. A fallback can implement the small subset required by the product. It need not mimic every aspect of the native implementation.

Our interface accepts a finite iterable, a plain integer size in [1, 64], and a Boolean strict option. The wrapper rejects invalid options immediately, obtains an iterator, and yields tuples lazily. In strict mode an incomplete final batch is consumed and rejected; preceding complete batches may already have been yielded. This is not an atomic transaction. Callers needing all-or-nothing processing must validate before committing effects or use transactional staging. Iterator exceptions propagate; they are not feature-detection signals.

```python
from itertools import islice
import itertools
import sys


def fallback_batches(iterator, size, *, strict):
    while True:
        group = tuple(islice(iterator, size))
        if not group:
            return
        if strict and len(group) != size:
            raise ValueError("incomplete batch")
        yield group


def choose_batches(native, iterable, size, *, strict=False):
    # native is a trusted, preselected strict-capable callable or None.
    if type(size) is not int or not 1 <= size <= 64:
        raise ValueError("size must be an integer from 1 to 64")
    if type(strict) is not bool:
        raise TypeError("strict must be bool")
    iterator = iter(iterable)
    if native is None:
        return fallback_batches(iterator, size, strict=strict)
    return native(iterator, size, strict=strict)


native = None
if sys.implementation.name == "cpython" and sys.version_info[:2] >= (3, 13):
    candidate = getattr(itertools, "batched", None)
    if callable(candidate):
        native = candidate

for implementation in (None, native):
    assert list(choose_batches(implementation, iter([1, 2, 3]), 2)) == [(1, 2), (3,)]
    assert list(choose_batches(implementation, [], 2, strict=True)) == []
    assert list(choose_batches(implementation, [1, 2], 2, strict=True)) == [(1, 2)]
    groups = choose_batches(implementation, [1, 2, 3], 2, strict=True)
    assert next(groups) == (1, 2)
    try:
        next(groups)
    except ValueError:
        pass
    else:
        raise AssertionError("partial strict batch accepted")
    try:
        choose_batches(implementation, [], True)
    except ValueError:
        pass
    else:
        raise AssertionError("bool accepted as size")
print("bounded batch contract verified for selected implementations")
```

The direct `None` injection tests the fallback path without changing `sys.version_info`, uninstalling anything, or modifying a standard-library module. The selected native path is exercised where available. On an interpreter without the native candidate, the loop repeats the fallback rather than testing a native path; report that fact. Even when both paths pass on 3.13, this does not demonstrate actual legacy-runtime compatibility. The native implementation may have different exception messages or internal iterator handling; this wrapper claims only its explicit contract. A non-conforming native candidate should cause a failing contract test, not a broad runtime fallback that masks a defect.

For N input items and size k, the fallback consumes each item once and yields about ceil(N/k) batches, with O(N) iteration work assuming bounded per-item iteration cost. It retains O(k) references for the current tuple (plus iterator state); collecting all outputs in a list changes memory use to O(N). This is a complexity argument, not a benchmark or a claim that native code is always faster. In production, bound workload, avoid infinite iterators unless intentionally streaming, and measure against representative workloads (Module 21).

### 9.3 Separate source and artifact boundaries

A version-specific implementation can live in a separate module that a compatible dispatcher imports only when the runtime is eligible. This addresses ordinary import selection; it does not necessarily address package installation, byte-compilation during installation, recursive source discovery, test collection or static tools.

```text
common source tree (compiled by minimum runtime)
    -> stable API, validation, portable implementation

separately controlled 3.14+ experiment/artifact
    -> may use t-string grammar
    -> selected/tested by approved 3.14+ interpreter
    -> same public contract or explicitly distinct feature contract
```

Do not distribute a 3.14-only `.py` file in an artifact claiming a 3.13-compatible compile-all/install path without examining the actual installer and tools. A lazy import alone does not guarantee those tools will ignore it. Choose separately compatible distribution artifacts with accurate metadata and artifact-specific verification if a new grammar is necessary; that design is beyond this lesson. The guided lab uses an isolated scratch experiment that is deliberately outside the shared source and shared test discovery roots. It is not a packaged distribution.

A common anti-pattern is to construct newer code strings and execute them dynamically only when a version guard passes. This complicates linting, debugging, security review and test coverage; untrusted code introduces arbitrary execution risk. This lesson uses source strings only as compile diagnostics, never as a way to implement production features. Prefer a normal separately scoped source file or portable syntax.

## 10. File-level and tree-level compilation verification

### 10.1 Different tools, different outputs

| Tool | Input | Result | Intended use |
|---|---|---|---|
| `ast.parse` | trusted text/bytes | syntax tree or error | Structural and best-effort grammar diagnosis |
| `compile` | trusted text/bytes/AST | code object (normally) or error | Current compiler validation without execution or cache writes |
| `py_compile.compile` / `python -m py_compile` | source file(s) | bytecode cache file or failure | Actual source-file compilation including decoding |
| `compileall` | explicit directory/files | recursively compiled files, cache files, success/failure | Check the shared source and test tree on a selected actual runtime |
| Import smoke test | approved modules | module execution or import error | Confirm loading and initialization |
| Contract tests | approved application/specimens | behavioral pass/fail/skip | Check intended outputs, exceptions and invariants |

`py_compile.compile(path, doraise=True)` raises `py_compile.PyCompileError` for compilation failures; other filesystem or configuration errors can also occur. It writes `.pyc` unless compilation fails. `compileall.compile_dir()` returns a success Boolean; its command-line interface reports failures via a nonzero exit. `-f` forces recompilation rather than relying on timestamps; `-q` suppresses routine listing but still shows errors (avoid `-qq` during learning). Scope `compileall` to explicitly owned directories, never a home directory, entire disk or implicit default search path. Cache files are interpreter-specific; do not transfer them as cross-version proof. Use a fresh workspace or a separate cache per runtime for experiments; force recompilation where source freshness matters. Detailed cache internals are owned by Module 27.

### 10.2 Controlled scratch file experiment (S12)

```python
from pathlib import Path
from tempfile import TemporaryDirectory
import py_compile
import compileall

with TemporaryDirectory() as scratch:
    root = Path(scratch)
    good = root / "good.py"
    bad = root / "bad.py"
    good.write_text('raise RuntimeError("not executed by compilation")\n', encoding="utf-8")
    cache = py_compile.compile(str(good), doraise=True)
    assert Path(cache).is_file()
    assert compileall.compile_dir(root, force=True, quiet=1)
    bad.write_text("value =\n", encoding="utf-8")
    try:
        py_compile.compile(str(bad), doraise=True)
    except py_compile.PyCompileError:
        print("single-file compile rejected invalid source")
    else:
        raise AssertionError("expected compilation failure")
    assert not compileall.compile_dir(root, force=True, quiet=1)
    print("tree compile rejected invalid source")
```

The good file contains a runtime exception that is never raised because the tools compile it rather than import it. The invalid file is rejected by both tools. The tree compilation displays a diagnostic for `bad.py`; paths and formatting may vary. `TemporaryDirectory` removes the scratch tree and its cache on exit. The negative control proves that this test can distinguish a known invalid input. It does not prove that every intended path in your real repository has been included.

### 10.3 Reproducible per-interpreter commands

In a trusted scratch project with `src/` and `tests/`, use the exact executable selected for each row. For POSIX systems with approved interpreters on PATH, the following example is a template for the shared tree:

```bash
python3.13 -VV
python3.13 -m compileall -f -q src tests
python3.13 -m unittest discover -s tests -v
```

Stop at any unexpected nonzero exit; do not continue and report the row as passed. For Windows use your verified installed launcher or explicit executable, for example `py -3.13 -VV`, followed by the same `-m compileall` and test commands with `py -3.13`. Availability and launcher syntax depend on the installed Python tooling; confirm the interpreter before using it. Some projects require a local installation or explicit import path; the lab below provides those commands. `-m` invokes the module using the chosen interpreter instead of accidentally selecting an unrelated executable such as a different environment's `pytest`.

Run on each actual target (3.13, 3.14, separately 3.15 evaluation). No historical interpreter installation is necessary to complete the grammar-awareness part. If 3.14 is not available, leave its row blocked; do not replace it with a grammar flag or a second 3.13 installation. Do not use stale caches as a substitute for source compilation. A source compile check does not install dependencies, execute imports, evaluate decorators or verify external services.

## 11. Version-dependent tests and CI-based verification

### 11.1 Test selection versus test weakening

Tests for the common public API should run in every supported row. Tests for a feature that only exists in an explicitly version-specific artifact belong to that artifact's test root or a compatible test dispatcher. Test files are themselves Python source: decorators such as `@unittest.skipUnless(...)` and pytest skip markers are applied only after the test module has been parsed and executed. A t-string literal in the body of a skipped test still breaks collection on 3.13. Isolate newer test source as carefully as newer application source.

The following example (S13) uses standard-library `unittest` with two tests; no unsupported syntax occurs in either test body. The strict-specific test is appropriate for the documented CPython target, not for every possible third-party implementation.

```python
import itertools
import sys
import unittest


class FeatureTests(unittest.TestCase):
    def test_common_contract(self):
        self.assertEqual(list(zip([1, 2], [3, 4])), [(1, 3), (2, 4)])

    @unittest.skipUnless(
        sys.implementation.name == "cpython" and sys.version_info[:2] >= (3, 13),
        "strict batched API test needs CPython 3.13+",
    )
    def test_strict_contract(self):
        with self.assertRaises(ValueError):
            list(itertools.batched([1, 2, 3], 2, strict=True))


if __name__ == "__main__":
    unittest.main(verbosity=2)
```

On 3.13 both tests should execute and pass. On an approved earlier CPython the common test should still pass and the strict test should be skipped with a reason. A supported 3.13+ row in which the API unexpectedly fails should fail the test; using a capability skip for a required feature would hide a regression. In pytest, `pytest.mark.skipif(condition, reason=...)` can select a genuinely inapplicable test, while `xfail` documents a known expected failure and `strict=True` makes unexpected success a failure. Neither can bypass invalid source syntax, and neither counts as proof that a required contract works. Use `-rs` for skip reasons or the appropriate reporting options for your runner. Track skips and expected failures explicitly; never count them as passed behavior.

### 11.2 The matrix as a chain of independent gates

A CI system (continuous integration) runs checks whenever code changes. Each row should have a defined interpreter, OS, build/dependency environment, source/artifact scope and acceptance criteria. For this teaching lab:

| Row | Source scope | Shared tests | Optional test | Policy role |
|---|---|---|---|---|
| CPython 3.13 conventional / Linux | `src tests` | Required | Not applicable: t-string experiment excluded | Minimum candidate |
| CPython 3.14 conventional / Linux | `src tests` plus isolated adapter in separate step | Required | Required for claiming adapter support | Migration target candidate |
| CPython 3.15 conventional / Linux | same scopes as 3.14 | Required for evaluation result | Required for adapter evaluation | Evaluation only |
| Windows 3.13 and 3.14 if claimed | same source scopes with approved executables | Required | Depends on feature floor | Separate platform rows |

This is a proposed teaching matrix, not verified product support. The lab's common tests must be identical across the rows. An optional-feature test on 3.13 should be deliberately out of scope, not a failure to fulfill its common contract. By contrast a missing required 3.14 environment is blocked, not a legitimate skip. For each row compile shared sources, perform an import smoke test, run ordinary regression tests with warnings visible (e.g. `-W error::DeprecationWarning` where policy permits), then run the separate optional tests if required. Review expected intentional warnings according to 24.02. Use fresh per-row virtual environments and lock dependencies where appropriate; this lab has none. Record all return codes, test counts, skips, errors and exact runtime versions.

### 11.3 Hosted CI illustration

The following workflow is for a disposable authorized lab repository only, not a new file in the curriculum tree. It assumes you have completed Section 12 and that `src`, `tests`, and `experiments/py314` are at its root. CI jobs may download approved interpreters or actions; review organization security, action provenance, runner cost and quotas before using hosted CI. The lab can be completed locally without hosted infrastructure. The workflow is an illustrative configuration, not a claim it has run; select and pin audited action commit SHAs for production, and record the resolved versions. Major action tags below are readable teaching placeholders, not immutable supply-chain locks.

```yaml
name: lesson-24-04-compatibility
on: [workflow_dispatch]
permissions:
  contents: read
jobs:
  compatibility:
    runs-on: ubuntu-latest
    timeout-minutes: 5
    strategy:
      fail-fast: false
      matrix:
        include:
          - python: '3.13'
            adapter: false
          - python: '3.14'
            adapter: true
          - python: '3.15'
            adapter: true
    env:
      PYTHONPATH: src
    steps:
      - uses: actions/checkout@v6
        with:
          persist-credentials: false
      - uses: actions/setup-python@v5
        with:
          python-version: '${{ matrix.python }}'
      - name: Runtime identity
        run: python -VV
      - name: Compile common source and tests
        run: python -m compileall -f -q src tests
      - name: Import smoke
        run: python -c "import reporting; print(reporting.summary('eval', 0.875))"
      - name: Common tests
        run: python -W error::DeprecationWarning -m unittest discover -s tests -v
      - name: Compile isolated adapter
        if: matrix.adapter
        run: python -m compileall -f -q experiments/py314
      - name: Adapter tests
        if: matrix.adapter
        run: python -W error::DeprecationWarning -m unittest discover -s experiments/py314 -v
```

The workflow deliberately includes no build/publish step, secret access, deployment or arbitrary external script. The 3.15 row is evaluation-only as a *policy* distinction; its result is still reported as a real failure when it fails. Do not make an evaluation row silently pass by changing its tests. If release gates differ, define separate required check policies and retain evaluation failures for triage. `fail-fast: false` allows other rows to finish when one fails; it is not the same as ignoring errors. The conditions apply to separate steps, not to syntax within Python files. A hosted runner image and action tags can change; record the exact execution context and verify availability before claiming reproducibility. Avoid broad `continue-on-error`, unbounded matrix expansion or unauthenticated artifact downloads.

## 12. Guided practical lab — portable model-evaluation reporting with an isolated t-string adapter

### 12.1 Exercise specification

**Difficulty:** Intermediate to advanced within Module 24.  
**Associated lesson:** 24.04, with 24.01 string semantics, 24.02 warnings, 24.03 release policy, Modules 06, 08, 09 and 16.  
**Purpose:** Demonstrate a compatible public API with a separately verifiable modern syntax implementation; establish the difference between grammar, import, and behavioral gates.  
**Tools:** Python standard library, editor, terminal; optional actual CPython 3.14/3.15 runtimes. Conventional Linux or Windows on an owned computer; no special hardware.  
**Time/resources:** Use at most the small file set below, synthetic metrics, no downloads by the program, no network or credentials. A few seconds per local command is typical for these tiny specimens, not a benchmark; stop a hung command, investigate and record it. CI optional with a 5-minute cap per job.

Problem: A model-evaluation report needs a stable plain-text representation for a metric label and score. The common source must compile and work on 3.13; a newer team wants to inspect a t-string's structured data and render the identical report on 3.14+. Keep this feature as an experiment outside shared source and test discovery. Do not claim packaged compatibility: no distributable artifact is built here. Prefer the common renderer for ordinary use; the experiment demonstrates structured interpolation only.

**Contract:** `summary(label: str, score: int | float) -> str`. The label is a plain `str` of 1–32 ASCII characters: first is a letter, remaining are letters, digits, underscores or hyphens. The score is a plain integer or float in [0, 1] inclusive; Boolean, non-finite and out-of-range values are rejected. Negative zero is normalized to positive zero for a consistent display. All invalid types raise `TypeError`; invalid values raise `ValueError`. No side effects, file access, or coercion of arbitrary objects. Return exactly `metric=<label> score=<percentage>` with one digit after the decimal point and `%`. This is a plain-text display contract, not SQL, HTML, shell or JSON encoding. Use normal format rounding, not a monetary rounding policy. The typed data remains available to other callers; do not parse back the display string for numerical analysis.

| Input | Expected result |
|---|---|
| `("accuracy", 0.875)` | `metric=accuracy score=87.5%` |
| `("loss_ok", 0)` | `metric=loss_ok score=0.0%` |
| `("F1-score", 1)` | `metric=F1-score score=100.0%` |
| `("eval", -0.0)` | `metric=eval score=0.0%` |
| `("<unsafe>", 0.5)` | `ValueError` |
| `("eval", True)` | `TypeError` |
| `("eval", float("nan"))` | `ValueError` |
| `("eval", 1.01)` | `ValueError` |

Non-functional requirements: deterministic display, explicit validation, no hidden dynamic execution, compatible source isolation, bounded label size, testable interfaces, transparent exceptions, and reproducible evidence. Exact-type checks intentionally constrain this educational interface to plain built-ins; a production numeric library may choose a broader domain with an explicit normalization policy. Do not catch broad exceptions or change the expected results to satisfy tests.

### 12.2 Architecture and scratch layout

Create a new **temporary workspace outside the curriculum**. These are file-creation instructions within this learning file, not additions to the original project tree. Only the following scratch files are required:

```text
feature-lab/
├── src/
│   └── reporting.py
├── tests/
│   └── test_reporting.py
└── experiments/
    └── py314/
        ├── template_adapter.py
        └── test_template_adapter.py
```

```text
caller -> common validate_metric -> normalized (label, float score)
       -> common f-string renderer -> stable plain text

approved modern experiment -> same validation
                           -> t-string (Template + metadata)
                           -> restricted renderer
                           -> same plain text
```

The shared tests import only `reporting`. They never import the experimental module. The experiment depends on the common contract, not the reverse; selecting the experiment explicitly from a modern interpreter keeps the shared source simpler than adding automatic dispatch. We separately demonstrate conditional import after the lab. The modern artifact is not in `src/` and its tests are not in `tests/`. This separation matters to `compileall`, test discovery and any future packaging configuration.

### 12.3 Step 1 — Implement shared validation and renderer (L01: `src/reporting.py`)

```python
import re

_LABEL = re.compile(r"[A-Za-z][A-Za-z0-9_-]{0,31}")


def validate_metric(label: str, score: int | float) -> tuple[str, float]:
    if type(label) is not str:
        raise TypeError("label must be str")
    if not 1 <= len(label) <= 32 or _LABEL.fullmatch(label) is None:
        raise ValueError("invalid metric label")
    if type(score) not in (int, float):
        raise TypeError("score must be int or float")
    # Comparison rejects NaN, infinities and huge out-of-range integers
    # before converting to float; bool has already been excluded.
    if not 0 <= score <= 1:
        raise ValueError("score must be between zero and one")
    normalized = 0.0 if score == 0 else float(score)
    return label, normalized


def summary(label: str, score: int | float) -> str:
    label, score = validate_metric(label, score)
    return f"metric={label} score={score:.1%}"
```

Walkthrough:

1. Exact label type is checked before `len` or regex processing. Length is bounded before matching, then the regular expression must match the entire label. No normalization of arbitrary input or hidden newlines is allowed.
2. Exact score type excludes `bool` (a subclass of `int`), `str`, `Decimal`, and user-defined objects. The closed interval comparison rejects NaN because it does not compare within the range; infinities and arbitrarily large integers fail without first converting to float. `-0.0` compares equal to zero and is normalized.
3. The common function receives normalized built-ins, interpolates the label and formats the score as a percentage. A score of 0.875 represents a ratio; multiply by 100 for display and format to one decimal digit: 87.5%. The `%` format includes the percent sign itself.
4. The function is parseable on the proposed minimum and has no dependency on `string.templatelib`. It is easy to test, inspect and import. The `int | float` type syntax and built-in generic type evaluation are available on the chosen floor; this is not a claim of pre-3.10 compatibility.

The label is bounded by 32 characters, and the score output has bounded width. Validation and rendering use bounded label/output work for the specified interface. Reading or constructing arbitrary externally supplied huge data occurs outside this small function; ingress resource limits remain necessary. There is no universal safe output context even for a validated value; use structured serialization and sink-specific handling where relevant (24.01).

### 12.4 Step 2 — Characterize the common contract (L02: `tests/test_reporting.py`)

```python
import unittest
from decimal import Decimal
from reporting import summary, validate_metric


class ReportingTests(unittest.TestCase):
    def test_normal(self):
        self.assertEqual(summary("accuracy", 0.875), "metric=accuracy score=87.5%")

    def test_zero(self):
        self.assertEqual(summary("eval", 0), "metric=eval score=0.0%")

    def test_one(self):
        self.assertEqual(summary("F1-score", 1), "metric=F1-score score=100.0%")

    def test_negative_zero(self):
        self.assertEqual(summary("eval", -0.0), "metric=eval score=0.0%")

    def test_shortest_label(self):
        self.assertEqual(summary("a", 0.25), "metric=a score=25.0%")

    def test_longest_label(self):
        label = "a" * 32
        self.assertEqual(summary(label, 0.5), "metric=" + label + " score=50.0%")

    def test_invalid_label_values(self):
        for label in ("", "a" * 33, "9metric", "_metric", "bad label", "<x>",
                      "a\n", "café", "a/b"):
            with self.subTest(label=label), self.assertRaises(ValueError):
                summary(label, 0.5)

    def test_invalid_label_types(self):
        for label in (None, 3, b"metric", ["eval"]):
            with self.subTest(label=label), self.assertRaises(TypeError):
                summary(label, 0.5)

    def test_invalid_score_types(self):
        for score in (True, False, "0.5", None, Decimal("0.5"), []):
            with self.subTest(score=score), self.assertRaises(TypeError):
                summary("eval", score)

    def test_invalid_score_values(self):
        for score in (-0.01, 1.01, float("nan"), float("inf"), -float("inf"), 10**400):
            with self.subTest(score=score), self.assertRaises(ValueError):
                summary("eval", score)

    def test_normalized_data(self):
        label, score = validate_metric("eval", 1)
        self.assertEqual((label, score), ("eval", 1.0))
        self.assertIs(type(score), float)

    def test_no_input_mutation(self):
        record = {"label": "eval", "score": 0.75}
        expected = record.copy()
        self.assertEqual(summary(**record), "metric=eval score=75.0%")
        self.assertEqual(record, expected)


if __name__ == "__main__":
    unittest.main(verbosity=2)
```

The 12 test methods include parameterized subtests for boundaries and invalid values. Subtests are not separately counted as test methods by unittest's summary. The expected strings are independently specified by the contract, not generated using the same renderer. The huge integer case protects against conversion before validation; the Boolean case protects against accidentally accepting `bool` through `isinstance(score, int)`. The invalid newline case protects against prefix matching or regex anchoring assumptions. Before running the tests, predict which cases would fail if the validator were replaced by a broad conversion with `float(score)`.

### 12.5 Step 3 — Run common source on the minimum runtime

From the scratch root, use the actual 3.13 interpreter. On POSIX:

```bash
export PYTHONPATH=src
python3.13 -VV
python3.13 -m compileall -f -q src tests
python3.13 -c "import reporting; print(reporting.summary('eval', 0.875))"
python3.13 -W error::DeprecationWarning -m unittest discover -s tests -v
```

On PowerShell, in a disposable shell with an installed verified launcher:

```powershell
$env:PYTHONPATH = 'src'
py -3.13 -VV
py -3.13 -m compileall -f -q src tests
py -3.13 -c "import reporting; print(reporting.summary('eval', 0.875))"
py -3.13 -W error::DeprecationWarning -m unittest discover -s tests -v
```

Check each return code before proceeding (`$LASTEXITCODE` in PowerShell, `$?` immediately after a POSIX command). The expected smoke output is `metric=eval score=87.5%`; expected test summary is `Ran 12 tests` and `OK` with no skips. A compile step succeeds silently with `-q`. Use an explicit interpreter path if those launcher commands are not available. Do not overwrite an existing environment's import path permanently; use a disposable shell, then exit it (or restore its previous `PYTHONPATH`). Do not put the experimental directory on the common `PYTHONPATH`.

### 12.6 Step 4 — Construct the 3.14+ experiment (L03: `experiments/py314/template_adapter.py`)

**Requires actual Python 3.14+ with `string.templatelib`; do not import or compile this file as part of the shared 3.13 tree.** This is a deliberately isolated newer-syntax specimen. Its expected behavior must be tested in the actual modern interpreter before making an adapter-support claim.

A t-string evaluates its expressions and produces a `Template`, not a `str`. It exposes static pieces and `Interpolation` records. The renderer below accepts only the exact two-hole structure we generate, with expected static strings, expression metadata, conversion and format specifications; it revalidates plain built-in values before formatting. It is not a general template engine, does not evaluate expression text, and must not be used as a general security boundary. Arbitrary t-string expressions execute before the renderer receives a template; restrict creation to trusted code.

```python
from string.templatelib import Template
from reporting import validate_metric


def render_metric(template: Template) -> str:
    if type(template) is not Template:
        raise TypeError("expected Template")
    if template.strings != ("metric=", " score=", ""):
        raise ValueError("unsupported literal structure")
    holes = template.interpolations
    if len(holes) != 2:
        raise ValueError("expected two interpolations")
    label_hole, score_hole = holes
    if (label_hole.expression, label_hole.conversion, label_hole.format_spec) != (
        "label", None, ""
    ):
        raise ValueError("unsupported label interpolation")
    if (score_hole.expression, score_hole.conversion, score_hole.format_spec) != (
        "score", None, ".1%"
    ):
        raise ValueError("unsupported score interpolation")
    label, score = validate_metric(label_hole.value, score_hole.value)
    return "metric=" + label + " score=" + format(score, ".1%")


def summary(label: str, score: int | float) -> str:
    label, score = validate_metric(label, score)
    template = t"metric={label} score={score:.1%}"
    return render_metric(template)
```

Trace the creation with `label="eval"` and `score=0.875`:

| Field | Expected value |
|---|---|
| `strings` | `("metric=", " score=", "")` |
| first interpolation `.expression` | `"label"` |
| first interpolation `.value` | `"eval"` |
| first interpolation `.conversion` / `.format_spec` | `None` / `""` |
| second interpolation `.expression` | `"score"` |
| second interpolation `.value` | `0.875` |
| second interpolation `.conversion` / `.format_spec` | `None` / `".1%"` |
| rendered result | `metric=eval score=87.5%` |

The static parts, expressions and interpolation records are separate. The renderer does not use `eval` or `exec`, arbitrary supplied format specifications or implicit object formatting of unvalidated values. Its strict expression metadata check is a deliberately narrow lesson requirement; an ordinary renderer should not interpret source expression text as a security credential. It trusts the source that constructs the template, not the presence of a particular expression string. For a simple display API the common function is shorter and should remain the default. The experiment shows an architectural boundary, not an automatic improvement or a production template engine.

### 12.7 Step 5 — Test modern parity and rejection (L04: `experiments/py314/test_template_adapter.py`)

```python
import unittest
from reporting import summary as common_summary
from template_adapter import summary, render_metric


class TemplateAdapterTests(unittest.TestCase):
    def test_normal(self):
        self.assertEqual(summary("eval", 0.875), "metric=eval score=87.5%")

    def test_parity(self):
        for label, score in (("eval", 0), ("F1-score", 1), ("a", -0.0),
                             ("a" * 32, 0.25), ("test", 0.875)):
            with self.subTest(label=label, score=score):
                self.assertEqual(summary(label, score), common_summary(label, score))

    def test_bad_label(self):
        with self.assertRaises(ValueError):
            summary("<x>", 0.5)

    def test_bad_score_type(self):
        with self.assertRaises(TypeError):
            summary("eval", True)

    def test_bad_score_value(self):
        with self.assertRaises(ValueError):
            summary("eval", float("nan"))

    def test_wrong_template_type(self):
        with self.assertRaises(TypeError):
            render_metric("metric=eval score=50.0%")

    def test_wrong_literal(self):
        label, score = "eval", 0.5
        with self.assertRaises(ValueError):
            render_metric(t"other={label} score={score:.1%}")

    def test_wrong_conversion(self):
        label, score = "eval", 0.5
        with self.assertRaises(ValueError):
            render_metric(t"metric={label!r} score={score:.1%}")

    def test_wrong_format(self):
        label, score = "eval", 0.5
        with self.assertRaises(ValueError):
            render_metric(t"metric={label} score={score:.2%}")

    def test_wrong_expression_metadata(self):
        alias, score = "eval", 0.5
        with self.assertRaises(ValueError):
            render_metric(t"metric={alias} score={score:.1%}")

    def test_renderer_revalidates_values(self):
        label, score = "<x>", 0.5
        with self.assertRaises(ValueError):
            render_metric(t"metric={label} score={score:.1%}")

    def test_renderer_revalidates_score(self):
        label, score = "eval", True
        with self.assertRaises(TypeError):
            render_metric(t"metric={label} score={score:.1%}")


if __name__ == "__main__":
    unittest.main(verbosity=2)
```

These 12 expected modern test methods are intentionally outside the old test discovery tree. They verify exact output independently and compare parity on several boundaries; they also test renderer-level malformed structures and values. Some structural invariants of genuine `Template` objects (e.g. relationship between strings and interpolation count) are ensured by the library, not by this test suite. Do not claim full general renderer coverage. If modern execution is unavailable, these tests are an unexecuted acceptance plan, not a reported pass.

### 12.8 Step 6 — Verify actual modern runtimes, or record a blocker

In the same scratch root (use a fresh environment per interpreter), assuming `PYTHONPATH=src` in your disposable shell, run the following on actual CPython 3.14:

```bash
python3.14 -VV
python3.14 -m compileall -f -q src tests
python3.14 -W error::DeprecationWarning -m unittest discover -s tests -v
python3.14 -m compileall -f -q experiments/py314
python3.14 -W error::DeprecationWarning -m unittest discover -s experiments/py314 -v
```

On Windows substitute the verified launcher/executable (`py -3.14` if available) and use the PowerShell environment setup from Step 3. The modern suite's discovery start directory becomes an import path for its local adapter; `PYTHONPATH=src` makes the common reporting module available. Do not assume importing the modern adapter succeeds merely because compile succeeded. The expected count is 12 shared and 12 adapter test methods. Any unexpected error blocks the relevant row. Repeat on a real 3.15 interpreter for the evaluation row. Do not promote 3.15 to a supported series because this tiny lab passes.

**Negative syntax control:** In the 3.13 scratch row, run `python3.13 -m py_compile experiments/py314/template_adapter.py` deliberately. The expected result is a nonzero exit due to unsupported syntax, not a successful production compile. Run it as a separately recorded experiment; do not include this expected failure in the normal common CI command chain. Inspect the error location and explain why a version check inside the file would not help. On actual 3.14 the same file is expected to compile; run that check independently. The two results together demonstrate the source boundary. If the modern runtime is unavailable, do not replace the positive result with a mocked interpreter or a reconstructed AST.

### 12.9 Step 7 — Demonstrate conditional selection (L05: optional `select_demo.py` at scratch root)

The scratch experiment is not an installed package. To illustrate import selection without mixing source trees, create this **optional** common-grammar script at the scratch root. Run from the scratch root with `PYTHONPATH=src:experiments/py314` on POSIX or `$env:PYTHONPATH='src;experiments/py314'` on PowerShell. This extra search path is intentional for this experiment only, not the common verification path. Both directories must be owned and trusted. Run in a fresh shell/process. The shared source and tests remain independent of the optional module.

```python
import sys
from reporting import summary as portable_summary


def select_summary(*, prefer_modern: bool):
    if type(prefer_modern) is not bool:
        raise TypeError("prefer_modern must be bool")
    if (prefer_modern and sys.implementation.name == "cpython"
            and sys.version_info.releaselevel == "final"
            and sys.version_info[:2] in {(3, 14), (3, 15)}):
        # Import only a fixed, trusted name; failure on this selected path is visible.
        from template_adapter import summary as modern_summary
        return "modern-experiment", modern_summary
    return "portable", portable_summary


if __name__ == "__main__":
    for prefer in (False, True):
        selected, render = select_summary(prefer_modern=prefer)
        print(selected, render("eval", 0.875))
```

Run `python3.13 select_demo.py` and, in an approved modern environment, `python3.14 select_demo.py` (use the equivalent verified launcher on Windows). On 3.13 both choices are expected to select portable and produce identical text. On final conventional CPython 3.14 and 3.15, False selects portable and True selects the modern experiment, assuming it is accessible and functional. This dispatcher is a narrowly scoped experiment selector, not a complete environment admission function (does not inspect patch, build or dependency policy). It deliberately fails if the selected modern path cannot be imported rather than masking a broken experiment with a silent fallback. The version check in this file works because it guards a valid import statement of a **different file**. If a tool scans that separate file on 3.13, it still fails. After this demo, restore the environment or close the disposable shell. Do not move the experiment into the shared source artifact without revising the distribution design and testing installation behavior.

### 12.10 Step 8 — Evidence, negative controls and acceptance

Before changing code, preserve a clean version of the common implementation and tests. In a scratch copy, make one defect at a time, predict the detecting test, run it, then restore the original and rerun all tests. Examples: omit negative-zero normalization, accept Boolean scores, or remove the length check **and** widen the regex; the length check alone is redundant with the regex and deleting only one may not change behavior. Do not weaken tests to make a broken implementation pass. If a mutation survives, determine whether it is behaviorally equivalent for the chosen contract or exposes a missing test. Record the result; a surviving mutation is not automatically a correctness defect. Repeat negative-control work on the modern renderer only when the required interpreter is available.

Evidence record template (fill with observed results, not expected values):

| Row ID | Exact interpreter/build/OS | Source revision | Command and source scope | Return code | Tests passed/failed/skipped | Status / reason |
|---|---|---|---|---|---|---|
| B1 | actual 3.13 | your revision | compile shared | ... | N/A | pending |
| B2 | same | same | shared import smoke | ... | N/A | pending |
| B3 | same | same | shared tests | ... | ... | pending |
| N1 | same | same | intentional adapter compile rejection | ... | N/A | pending |
| T1 | actual 3.14 or unavailable | same | compile/import/test shared | ... | ... | pending / blocked |
| T2 | same | same | compile/test isolated adapter | ... | ... | pending / blocked |
| E1 | actual 3.15 or unavailable | same | evaluation steps | ... | ... | pending / blocked |

Record each command separately in your raw log even if the compact table groups steps. Capture implementation, full version, OS, architecture, relevant build, dependencies (none for this lab), revision, warning flags, source/artifact boundaries, and exact outcomes. Use sanitized paths, no full environment dumps. For each failed command, note the error class and why it is a negative control or an unexpected failure. Unknown and blocked are not pass; non-applicable must have a documented reason.

**Required acceptance checks:**

- The shared source and test roots are correctly scoped and compile on actual 3.13; import smoke and all 12 shared test methods pass with no required skips.
- The intentional adapter syntax rejection on 3.13 is recorded separately and explained from first principles.
- You can identify which aspects of the common contract are tested and which deployment concerns remain untested.
- Actual 3.14 shared and adapter results (all 12 adapter methods) are required before claiming the adapter works on 3.14; missing environment remains blocked. Evaluation claims for 3.15 likewise require real execution.
- The experiment is not imported by common tests, included in common compilation or implicitly shipped as compatible source. The selector does not swallow unexpected import failures.
- At least two behavior-changing mutations to the shared code are detected by unchanged tests and a clean restored run passes. Record a surviving mutation honestly if it is equivalent or reveals a gap; improve tests only to enforce the original contract.
- You can explain and modify both the portable implementation and the proposed adapter design independently. If modern execution is blocked, do not claim full practical mastery of that path.
- Logs and evidence contain no secrets or personal data. Retain the necessary sanitized evidence, then remove only the explicitly created scratch directory or leave it under your local study workspace; never run recursive deletion against an unverified path.

The lab contributes a source-scope decision, regression tests and an evidence matrix to the Module 24 migration project. It does not authorize a production migration, package publication or a new permanent curriculum folder.

## 13. Independent practice — design, investigate and verify

Complete these tasks without AI-generated solutions first. Each uses the same authorized scratch environment and standard-library tools as Section 12. Use fixed synthetic inputs only, no remote source, no network, no package installations for the sake of a result. Limit each source specimen to 2 KiB and each experiment to at most 12 fixtures; stop a stalled process, retain the evidence, and remove the explicitly created scratch files when done. Do not execute source strings in these exercises. All results must be labelled actual, expected, simulated or blocked. A missing runtime must remain blocked. No complete independent solutions are provided; the tests and outcome requirements below serve as contract oracles, not implementations.

### Exercise A — Classify a syntax incident (foundational)

**Goal/prerequisites:** Apply Sections 2–6; use `compile`, `ast.parse`, exceptions, tuples and loops. The support team reports that a module containing a guarded `type` alias cannot start on Python 3.11. In the teaching environment you have Python 3.13, not necessarily 3.11.

**Task:** Implement `classify(source: str, requested_minor: int) -> tuple[bool, bool]` for trusted, fixed examples: first result is best-effort `ast.parse` acceptance for the requested historical grammar; second is current full compile acceptance. Validate that inputs are plain strings of at most 2048 characters and a plain integer minor in the locally documented range 7–13 (for this 3.13-specific exercise); reject Boolean and out-of-range arguments before attempting compilation. Do not execute code. Catch only the syntax failure you intend to classify; invalid inputs and resource failures must be visible. Record the two results as independent checks even when one fails. State your exception contract for invalid type/value and document that the tool is not an untrusted-source service.

| Source / requested grammar | Expected on teaching 3.13 | What to explain |
|---|---|---|
| `x = 1` / 3.11 | `(True, True)` | Ordinary compatible syntax |
| `type UserId = int` / 3.11 | `(False, True)` | Historical grammar request, current compiler supports it |
| `return 42` / 3.11 | `(True, False)` | Parse acceptance is not full compile acceptance |
| `x =` / 3.11 | `(False, False)` | Invalid on both checks |
| `import tomllib` / 3.10 | `(True, True)` | Neither result tests actual 3.10 API availability |
| invalid argument: minor `True`, `6`, or `14` | Rejected | Validate range/types independently |

**Hints (in order):** (1) Identify the two questions; do not use one result as the input to the other. (2) Use distinct exception-handling blocks. (3) Record result and current interpreter identity.  
**Deliverables:** source, unit tests for each case and invalid source type/size, diagnostic matrix, short explanation of why actual 3.11 execution is still missing.  
**Acceptance:** all declared contract cases pass on 3.13, one deliberate result-inversion defect is caught, no arbitrary code executes, and the simulated grammar cells are not labelled verified runtime rows.

### Exercise B — Optional import without hiding defects (intermediate)

**Goal/prerequisites:** Sections 7–8; imports, precise exception handling and unit tests. A reporting service allows a fixed optional accelerator. If the module is missing, use a portable function; if the installed module is broken, surface the failure.

**Task:** Design `choose_renderer(importer)` where `importer` is a trusted injected callable receiving the fixed name `lesson24_optional_renderer`. Return a callable with contract `render(text: str) -> str` that uppercases a synthetic ASCII string. Use a portable `str.upper`-style implementation only if the expected top-level module itself is absent. Validate the optional module's exported `render` is callable; otherwise fail explicitly (document your exception). A successful import does not authorize untrusted code or prove behavior; only use controlled doubles in the unit tests and a local trusted fixture if you extend the exercise. No arbitrary module name from user input.

| Test case | Required outcome |
|---|---|
| injected `ModuleNotFoundError(name='lesson24_optional_renderer')` | portable fallback selected |
| injected `ModuleNotFoundError(name='missing_transitive')` | original error propagates |
| injected `ImportError`, `SyntaxError` or `RuntimeError` | original error propagates |
| trusted module with valid renderer | selected and `render('eval') == 'EVAL'` |
| module missing renderer or containing non-callable renderer | explicit configuration failure |
| callable renderer raises `TypeError` on invocation | propagate; do not call fallback and hide defect |

**Hints:** Use a function boundary for import; narrow the caught exception and check `.name`; perform selection before invocation.  
**Deliverables:** implementation, tests for all cases (including exception identity or precise type/message where your own contract defines it), explanation of the injection seam and whether this constitutes a real package test.  
**Acceptance:** both paths and unexpected errors covered; a mutation that catches all `ImportError` is detected. No real package downloads or process-wide changes. Double-based tests verify control flow, not installed-library compatibility.

### Exercise C — Backward-compatible batching contract (intermediate to advanced)

**Goal/prerequisites:** Section 9, iterators and generators, functions, resource bounds, tests. Your data loader requires bounded batches and must preserve ordering, strict-mode errors, and one-shot iterator behavior.

**Task:** Independently implement an alternative to the guided batching wrapper with contract `batches(items, size, *, strict=False)` for sizes 1–16. Reject non-int or Boolean sizes and out-of-range values with `ValueError`, reject non-Boolean strict with `TypeError`. Return a lazy iterator of tuples; validate options at call time. An injected native path may be used only if a trusted adapter supports strict semantics. Test the portable path separately even if the native path is available. Do not retry an iterator after a native operation raises. Document partial output semantics and resource bounds.

**Required oracles:** empty input yields nothing; [1,2,3] size 2 non-strict yields `(1,2),(3,)`; size 1 yields singletons in order; strict size 2 yields the first complete tuple then raises `ValueError` for remaining one; exact final full group succeeds; size 0, 17, True rejected immediately; strict `1` rejected immediately; an iterator that raises a predetermined `RuntimeError` partway through must surface it. Use a small counting generator to show no items are consumed by constructing a batch iterator (the operation may obtain an iterator, but must not call `next` until consumption), then check exactly two items consumed for the first group. Use a finite fixture and no more than 64 items per case. Keep exception message comparisons limited to your own documented messages.

**Hints:** Separate option validation from lazy iteration; choose the implementation once; compare observable contracts, not bytecode or implementation identity.  
**Deliverables:** implementation, test results for forced portable and actual native paths where available, one O(N)/O(k) reasoning paragraph, a note explaining why synthetic legacy selection is not legacy execution.  
**Acceptance:** unchanged tests detect a strict-mode removal, a premature full consumption defect and at least one invalid option defect. If a candidate path is unavailable, report it and do not claim parity for that path. No timing threshold or benchmark is needed for this lesson.

### Exercise D — Architecture and real compatibility evidence (advanced)

**Goal/prerequisites:** Sections 10–12, Lesson 24.03 policy, local testing and code review. A team proposes shipping the optional 3.14 renderer as part of an otherwise 3.13-compatible package. Its CI runs only 3.14 and all tests are green.

**Task:** Write a concise ADR (context, alternatives, decision, consequences, evidence, revisit trigger) choosing between portable source, separate artifacts or a policy floor increase. Preserve the proposed 3.13–3.14 policy unless an explicitly hypothetical requirement justifies a change. Use the scratch lab, but add one independently designed negative fixture containing new syntax inside a false branch, and another file with valid grammar and a missing API. Compile both using actual 3.13; for the API fixture use a trusted fixed synthetic module/call and observe the runtime failure in a local process. If 3.14/3.15 are available, run the real matrix; otherwise state blocked rows and closure steps. Show how a version-specific test file would break discovery on 3.13 if placed in the common test tree, using only a temporary copy and a compile check. Do not actually move the curriculum files.

**Inputs/outputs:** fixed trusted files; a matrix with actual interpreter identities, source scopes, compile, import and test return codes; one ADR; a one-paragraph rollback plan (restore the previously verified artifact and policy; do not roll back to an unsupported/insecure patch without approval). Include a hypothetical failed CI row and explain why skip is not pass.  
**Hints:** Draw source boundaries before writing the decision; separate installer constraints from source grammar; treat the minimum interpreter as a required gate; name the acceptance test for each claim.  
**Acceptance:** the ADR identifies packaging/test-discovery hazards, source and API failures are distinguished correctly, no unsupported compatibility claim or fake test evidence, and the alternative decision has measurable verification steps. Cross-platform execution is required only for a platform you actually claim. Modern adapter support cannot be granted on a simulated grammar result. Keep the future 24.05 packaging/dependency questions explicit rather than trying to solve them all here.

## 14. Systematic debugging, performance and industry practice

### 14.1 Compatibility incident runbook

When a release works in development and fails in deployment:

1. Reproduce the failure in an authorized local environment. Record the exact source revision, Python executable and version, implementation/build, OS, dependency inventory and error type. Avoid changing version and dependencies simultaneously during the first reproduction.
2. Identify the first failing stage: parse/compile, import, operation, behavior or resource/environment. Do not infer the stage solely from a line in the traceback: a `SyntaxError` may originate in a dependency imported by an otherwise valid module.
3. Isolate a minimal trusted specimen. Compile the actual failing source with the target interpreter; use AST probes only as additional diagnosis. Verify you're compiling the same path the actual install/test discovers, including tests and generated sources if relevant.
4. If compile passes, inspect known module origin, dependency versions and import traceback. Look for accidental shadowing (`itertools` and `sys` are built-ins on conventional CPython, whereas a local `warnings.py` or `tomllib.py` can cause confusion). Inspect the actual imported module rather than deleting unrelated packages. Avoid printing entire module namespaces or environment data.
5. Inspect the public API and versioned documentation. Verify call shape and expected behavior with a deterministic fixture; reproduce error cases without swallowing them. Do not patch a library globally as a first response.
6. Decide on compatible syntax, a narrowly scoped adapter, a vetted backport, an isolated artifact or an authorized policy change. Keep changes small and document the trade-off. Reuse the public contract and baseline tests.
7. Re-run every required actual interpreter row with exact artifact, dependencies, source scope and common tests. Re-run feature-specific tests only in their explicit target rows. Verify warnings and negative controls; capture raw results. A single green laptop test does not close the incident.
8. Publish the change/limitation through the normal release and migration process (24.06). If a required row remains blocked, do not promote the artifact to verified status; escalate for environment access or an approved support decision.

### 14.2 Common mistakes and corrections

| Mistake | Why it fails | Correction |
|---|---|---|
| Guard `t"..."` with `if version` in shared file | Parser must recognize all source | Keep common syntax, isolate the artifact, or explicitly raise floor |
| Assume `ast.parse(feature_version=...)` proves older runtime | Current grammar approximation only | Actual target compile/import/test |
| Assume `compile()` proves executable behavior | No execution and not all API references resolved | Run trusted smoke and regression tests |
| Use a string version comparison | Lexicographic ordering differs from numeric | Structured `sys.version_info` or packaging version semantics |
| Assume `hasattr` proves functionality | May trigger dynamic behavior; presence is weaker than contract | Known API, callable check, narrow behavior test |
| Catch `ImportError` or `TypeError` indiscriminately | Can mask internal errors or duplicate effects | Narrow expected absence, propagate unexpected failures |
| Install a backport for an unsupported grammar feature | A library cannot ordinarily replace native grammar | Rewrite/isolate, or update support policy |
| Skip all new tests on the minimum runtime | Common regressions hidden; test syntax may still fail collection | Identical shared suite plus isolated feature tests |
| Treat `Requires-Python` or a successful resolver as tested support | Metadata is not execution | Verify actual artifact/environment (24.05) |
| Use `compileall` on every directory blindly | Includes intentionally isolated syntax, potentially large unrelated trees | Explicit scope and per-artifact selection |
| Copy `.pyc` from a newer runtime | Bytecode is implementation/version-specific | Compile actual source on each target |
| Change `sys.version_info` in tests and call it a version matrix | Only branch simulation, actual parser unchanged | Test selection logic separately from real runtime |
| Catch every failure as feature unavailability | Hides correctness/security/resource incidents | Classify specific expected conditions and report errors |
| Declare a row passed because all tests skipped | No verified behavior | Record required test counts and skips, enforce gates |

### 14.3 Production trade-offs and cost reasoning

New syntax can improve readability or enable structured representations; it can also force a runtime floor change that affects consumers, CI capacity, wheel availability and patch management. A compatibility layer costs review and maintenance even when it is only ten lines. Every additional supported runtime row has a cost: for a full Cartesian matrix of 2 Python series × 2 OSes × 2 builds × 3 dependency configurations, there are 24 rows, before architecture or application variants. If only Linux conventional builds are claimed, that is 6 rows for two series and three dependency configurations. These counts are planning arithmetic, not estimates of CI duration or cost. Eliminate unsupported combinations intentionally, not by omitting them without documentation. Reuse proven setup where safe, but keep isolated environments for verification. Full dependency and native-extension strategy is owned by 24.05.

Avoid repeated capability probes in hot loops where a stable implementation can be selected once at startup; don't introduce global mutable state or caching without a lifecycle contract. Use profiling and representative measurement before calling an adapter a performance win. The tiny reporting lab does not measure latency, throughput, memory allocation or CPU improvements. A common f-string is adequate for the simple output; t-strings are worth evaluating when a structured processing pipeline truly benefits from interpolation metadata. Preserve context-specific escaping/encoding and output contracts in either implementation.

### 14.4 Real-world applications

| Discipline | Example | Engineering action |
|---|---|---|
| Software/backend engineering | Shared web-service package across runtimes | Ensure common module/test grammar compiles on minimum; verify endpoint behavior separately |
| Data engineering | Streaming batch loader across worker images | Confirm strict batching contract and lazy iteration; handle incomplete batches explicitly |
| Distributed systems | Workers deployed under different base images | Inventory actual worker runtime identities; test each supported image, do not assume client version equals worker version |
| DevOps/SRE | Updating a container base image | Compile/import/smoke/test the exact candidate image before rollout; retain known-good artifact and patch policy |
| ML/deep learning engineering | Evaluation report and preprocessing pipeline | Keep metric validation and numeric data separate from display; test version-dependent paths and numerical dependencies |
| MLOps/ML platform | Training vs inference environments | Record separate runtime/dependency rows; enforce tested artifact boundaries |
| Generative AI and agent engineering | Tool/plugin framework with dynamic APIs | Use explicit known capability contracts, trusted modules and structured data; don't execute model-produced Python to probe features |
| AI infrastructure engineering | Optional native or free-threaded runtime capability | Inspect actual build/capability, not merely language version; verify compatibility and workload behavior in Module 24.05 and later runtime lessons |

The same reasoning applies across systems: establish what the minimum environment promises, what the current artifact actually requires, and what evidence supports the intersection. This lesson does not qualify you to maintain a compiler, implement a native extension, or approve an enterprise fleet migration without additional disciplines.

## 15. AI-assisted coding verification and independent defence

AI can suggest compatible rewrites, API names, test cases and migration plans. It can also invent introduction versions, produce invalid syntax in a guarded branch, recommend a non-existent backport, catch too many exceptions, alter tests or claim a matrix it never ran. Treat generated code and generated documentation as unverified proposals.

Use this workflow on an owned scratch copy:

1. Define the source scope, minimum runtime and public contract before asking for assistance. Preserve the baseline tests and their independent expected outputs.
2. Request a small diff and a list of claimed feature versions, dependencies and assumptions. Do not send proprietary code, tokens or diagnostic dumps unless your organization authorizes that use.
3. Read each changed file. Locate syntax that requires a newer parser, imports with side effects, broad exception catches, altered warnings, untrusted dynamic execution, resource hazards and hidden dependency additions. Compare proposed APIs against official release docs. Independently type or rewrite the critical compatibility boundary.
4. Compile and test on the actual minimum interpreter, then every required target. Review raw commands and outputs; ensure the invoked interpreter is correct. Check that no test files were removed, test discovery narrowed inappropriately, or required checks turned into skips/xfails. Test the negative path without relying on the model's expected results.
5. Reserve at least two independently designed holdout cases that the AI did not see, e.g. a transitive missing dependency and a boundary value not in the prompt. Introduce one deliberate implementation defect to check test sensitivity, restore the original and rerun. Mutation detection is evidence of specific tests, not a guarantee of complete coverage.
6. Explain the final diff without AI: why a guard cannot change grammar, why the import fallback is narrow, what each test proves, and how a missing runtime changes the support claim. If you cannot repair a simple defect yourself, revisit the prerequisite.
7. Record what AI suggested, what you verified, what you rejected, and which claims remain unverified. Do not equate the assistant's summary with execution evidence.

**No-AI defence challenge:** On a fresh scratch copy of the lab, identify why introducing a t-string into the common `reporting.py` breaks the 3.13 compile gate even when its function is never called. Revert the change, add one new independent invalid-label test and verify the shared contract. Then explain whether moving the function into a different `.py` file alone proves package installation compatibility. Show the actual before/after command evidence. Do not use an AI tool to generate the explanation or modify the code during this challenge.

## 16. Knowledge assessment and mastery verification

### 16.1 Closed-notes conceptual assessment

Attempt the following without looking back. Do not use AI or run the examples until you have written predictions and reasoning. Check your explanations against the lesson afterward; no complete assessment solutions are provided here.

1. Distinguish grammar, compilation context, runtime API and behavioral compatibility using a separate example of each.
2. Why can a runtime version check protect a call to `itertools.batched` but not generally protect an unsupported literal in the same file?
3. Explain what is returned by `ast.parse`, `compile`, and `py_compile.compile` under ordinary successful use. Which writes a cache file?
4. What does a successful grammar probe with `feature_version=(3, 11)` on 3.13 establish? Name three claims it cannot establish.
5. Can an AST be accepted but compilation fail? Explain the role of scope/context checks.
6. Why does `list[int]` illustrate the difference between syntax and runtime meaning? Does a future annotation import enable PEP 695 grammar on 3.11?
7. Compare `sys.version_info`, `sys.implementation.name` and `sys.implementation.version`. Why is a series floor not a complete admission policy?
8. An optional module has a spec but importing raises `ModuleNotFoundError` for a different name. What does this tell you? What should a narrow fallback do?
9. What is wrong with treating a callable's signature as proof that the operation works? How could a retry on `TypeError` be harmful?
10. Why can a backport provide a parser for TOML data but not ordinarily add t-string grammar to an older Python source compiler?
11. Explain why pytest skip markers cannot protect unsupported syntax in a collected test file. How should you organize the test roots?
12. Explain which evidence a common `compileall` pass, smoke test, and regression suite provide individually. Why can none alone certify a package for all environments?
13. Distinguish an actual failed row, a missing interpreter, and a version-inapplicable feature. How should each be reported?
14. What does a t-string return, when do expressions evaluate, and why isn't a structured template automatically safe for arbitrary output contexts?
15. When would you select a compatible rewrite rather than a separate artifact? What triggers removal of a compatibility shim?

### 16.2 Predict, verify and explain

Predict outcomes for these fixed inputs before using the tools (do not run untrusted source):

| Case | Required prediction |
|---|---|
| `compile("missing()", "example", "exec")` | Stage and result, not runtime invocation |
| `ast.parse("return 42")` then full compilation | Compare the two stages |
| `if False: ...` containing `t"x"` on 3.13 | Whether file compiles before condition runs |
| `find_spec` succeeds but module initialization raises an exception | Which gate passed and which failed |
| `batched` present on 3.12, called with `strict=True` | API shape and introduction boundary |
| 3.13 compiles common source, 3.14 interpreter not installed | Which rows can be marked verified and which remain blocked |
| `@skipUnless` around a 3.14-only test body in shared source | Collection behavior on 3.13 |

Use actual observed output where available and documentation-based predictions otherwise. A correct guess without a defensible explanation is insufficient; a contradictory real result is a reason to investigate, not to alter the record.

### 16.3 Provisional lesson-level rubric

| Dimension | Points | Required evidence |
|---|---:|---|
| Conceptual and version reasoning | 20 | Correct stage classification, historical feature boundaries and AST limitations |
| Controlled diagnostics | 20 | Compile/AST/file checks, expected negative controls, actual runtime record |
| Implementation and tests | 25 | Shared reporting tests, narrow import handling, independent exercises, mutation and restored run |
| Compatibility architecture | 15 | Source separation, test selection, real-interpreter matrix and ADR |
| Security and reproducibility | 10 | Fixed trusted inputs, bounded work, exact versions/commands, truthful limitations |
| Independent defence | 10 | Explain and modify critical code without AI; new independent test |
| **Total** | **100** | Evidence, not attendance |

Suggested review threshold: 80/100 plus all mandatory criteria below. This is a proposed local rubric, not a replacement for the actual shared stage completion standard. A high score cannot compensate for a hidden compatibility failure, unsafe execution or false test evidence.

### 16.4 Mastery checklist

- [ ] I can independently distinguish a grammar incompatibility from a valid-syntax API failure.
- [ ] I can demonstrate current compiler rejection and explain why historical AST grammar results are not actual older-runtime tests.
- [ ] I can produce a minimal controlled syntax specimen with an intentional failure and explain its diagnostic evidence.
- [ ] I can select a capability or version check under a documented contract and reject inappropriate broad fallbacks.
- [ ] I can test both a fallback and a native path without misrepresenting branch simulation as environment support.
- [ ] I can implement and test the shared reporting API on the actual minimum runtime, with unchanged regression and negative-control tests.
- [ ] I can explain the t-string boundary and run its actual modern tests where available; if blocked, I retain the open requirement and make no modern mastery claim.
- [ ] I can construct a real interpreter matrix, distinguish missing from failed from not applicable, and defend its CI scope.
- [ ] I can review and repair a compatibility bug without AI, and my evidence contains no fabricated output or secrets.

Record results in the stage progress tracker and applicable completion-evidence standard when available. If you fail a conceptual question, revisit the corresponding section and reproduce a different example. If you fail an implementation task, reduce to one minimal case, fix it and rerun regression tests. If you cannot run a required interpreter, complete the available work, record the exact blocker and resume verification when the authorized environment exists. Do not mark the module complete solely because you have read this lesson.

## 17. Curriculum integration and next learning step

This lesson is a bridge from release-policy selection to compatibility engineering. It relies on the string and deprecation semantics in SC01 and on the release-policy model in 24.03. It provides the following inputs to later work:

| Destination | Transferable evidence or capability |
|---|---|
| 24.05 — supported runtime and library compatibility matrix | Actual interpreter and source scope, syntax/import/test distinctions, documented capability probes |
| 24.06 — migration with deprecation tests and backward compatibility | Baseline and target behavior checks, narrow adapters, warnings-as-errors where appropriate |
| Module 24 project | Proposed support rows, source boundary decision, controlled regression evidence and unresolved target rows |
| Module 26 | AST awareness and trusted dynamic inspection; transformation and dynamic execution security are taught later |
| Module 27 | Conceptual parser/compiler boundary, version-aware runtime experiments; bytecode and internal import details deferred |
| Stage-level projects | Maintain common syntax in reusable validation library and production Python application; apply scoped version checks to the plugin task runner and reporting pipeline |
| Stage 2 and downstream engineering | Reproducible Python execution for algorithms, data pipelines, ML services and AI infrastructure; algorithmic optimization remains separate from interpreter optimization |

Navigation (original filenames; later files may not yet be generated):

- Previous: [03 — Python Version Differences and Supported Release Matrix](03-python-version-differences-and-supported-release-matrix.md)
- Related: [01 — F-string Internals and Template Strings](../SC01-Modern-String-Features-and-Deprecation-Awareness/01-f-string-internals-and-template-strings.md), [02 — The Warnings Module and Deprecations](../SC01-Modern-String-Features-and-Deprecation-Awareness/02-the-warnings-module-and-deprecations.md)
- Next: [05 — Supported Runtime and Library Compatibility Matrix](05-supported-runtime-and-library-compatibility-matrix.md)
- Integration: [Module migration project](../Projects/01-python-version-migration-and-compatibility-check.md), [Module completion gate](../completion-gate.md)

Carry your evidence matrix, the common and experimental source-scope decision, and the independent ADR forward. Do not confuse the next topic with permission to claim unsupported environments. The next lesson extends verification into actual dependency resolution, package metadata, OS/architecture, ABI and interpreter-build compatibility.
