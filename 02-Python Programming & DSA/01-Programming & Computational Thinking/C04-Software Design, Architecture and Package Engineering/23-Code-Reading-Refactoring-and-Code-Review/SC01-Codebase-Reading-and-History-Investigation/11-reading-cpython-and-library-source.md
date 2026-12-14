# Reading CPython and Library Source Code

> **Discipline:** 02-Python Programming & DSA/  
> **Stage:** 01-Programming & Computational Thinking/  
> **Category:** C04-Software Design, Architecture and Package Engineering/  
> **Module:** 23-Code-Reading-Refactoring-and-Code-Review/  
> **Subcategory:** SC01-Codebase-Reading-and-History-Investigation/  
> **Lesson:** 11 — category position 63/77; module position 03/17  
> **Teaching baseline:** CPython 3.13 (examples observed with 3.13.5); Git fundamentals; standard library for the core lab. Optional installed `packaging` 25.0 for the third-party lab.  
> **Mode:** Read first, predict, verify independently; no changes to installed libraries or upstream repositories.

## 1. Purpose and learning outcomes

You have already learned how to trace an unfamiliar Python application (23.01) and investigate its history (23.06). In professional software, the call chain rarely ends at your own code. A data pipeline can fail inside a CSV parser, an ML service can load an unexpected dependency, and a model SDK can exhibit behavior that is not explained by its quick-start guide. Knowing how to follow a call into a library, identify the implementation that actually ran and interpret the corresponding tests is a powerful extension of debugging.

Reading source is not memorizing how CPython works. It is answering a precise engineering question with evidence. For example: why does `importlib.import_module()` reject a relative module name without a package? Why does a function in `bisect.py` exist even though the function I called appears to be built in? Is a library's validation behavior guaranteed by its public contract, or just an accident of its current implementation?

By the end of this lesson, you should be able to:

- Identify the actual interpreter, installed distribution version, imported module and source revision.
- Navigate the official CPython repository and locate documentation, Python code, C implementations, tests and design context.
- Trace a documented Python function through a small call chain; recognize wrappers, aliases, conditional imports and native accelerators.
- Read third-party code with the same evidence discipline and distinguish distribution identity from import identity.
- Write a minimal reproducer and independent tests for normal, boundary and failure cases, without modifying installed source.
- Distinguish language guarantees, documented library contracts, version-specific implementation details, observations and hypotheses.
- Record source provenance, licensing requirements, uncertainties and compatibility risks; defend conclusions without AI.

### 1.1 Prerequisites and diagnostic

| Earlier knowledge | Check before starting | Remediation |
|---|---|---|
| Computer Fundamentals: terminal, paths, processes, Git | Can you identify the interpreter invoked by your shell and resolve a file path? | Revisit terminal, filesystem and Git fundamentals. |
| C01 Modules 03–04, C02 Module 06 | Explain a loop, function call, exception and traceback. | Trace a short function manually, including a raised exception. |
| C04 Module 08 | Explain package, module, distribution, virtual environment and `sys.modules`. | Review 08.01–04 and 08.08. |
| C04 Modules 16, 22 | Distinguish public contract from internal implementation and wheel from source distribution. | Review 16.10–11 and 22.02. |
| C05 Modules 09, 17 | Establish independent expected results and explain why executing unknown code is unsafe. | Write one negative test and review secure execution practices. |
| Module 23.01 and 23.06 | Trace one call and identify the exact Git revision of a file. | Repeat the onboarding and history investigation exercises. |
| C07 runtime awareness | Explain interpreter vs language, and recognize a compiled extension. | Preview the concepts in this lesson; revisit full runtime modules later. |

Do not confuse this diagnostic with verified prior mastery. If you cannot explain a term, revise the owning lesson. The complete module also assumes baseline manual programming and Modules 08, 09, 16, 17 and 22.

### 1.2 Study progression and scope

Read the public contract → identify versions and origins → inspect source without running unknown code → trace one call → predict results → run bounded experiments → compare tests and documentation → investigate history → independently document your findings.

Suggested study budget: 4–6 hours for the guided labs, plus 2–4 hours for independent reports. Time is not a gate. The earlier source/history lessons remain prerequisites; the next lesson establishes characterization tests for legacy applications.

This lesson does not require C programming, interpreter compilation, memory allocator analysis, bytecode implementation or performance tuning. C07 Modules 24, 26 and 27 and C06 Module 21 own the deeper compatibility, metaprogramming, CPython runtime and profiling coverage. Source reading is the skill here; full algorithm design belongs to the DSA stage.

## 2. Fundamental concepts: which Python are you reading?

| Term | Meaning | Example |
|---|---|---|
| Language | Defined syntax and semantics independent of a particular implementation. | `import`, `for`, exception propagation. |
| Interpreter implementation | Software that executes the language. | CPython, PyPy. |
| Standard library | Modules distributed as part of a Python implementation, with documented APIs. | `importlib`, `bisect`, `json`. |
| Built-in module | Module compiled into the interpreter rather than loaded as a normal source file. | `sys` in CPython. |
| Native extension | Module whose implementation includes compiled machine code, often C or Rust. | `_bisect` in many CPython builds. |
| Pure-Python implementation | Behavior implemented in Python code rather than a native extension. | Python implementation of `bisect_left` in `Lib/bisect.py`. |
| Accelerator | Alternative implementation intended to improve execution characteristics while maintaining its required API semantics. | `_bisect`. |
| Frozen module | Module supplied by embedded interpreter data rather than necessarily loading its source file normally. | Parts of CPython's import machinery. |
| Public API | Supported interface exposed to users, including its documented behavior and errors. | `importlib.import_module`. |
| Private implementation | Internal machinery that can change without maintaining ordinary public API compatibility. | `importlib._bootstrap` helpers. |
| Source revision | Identifiable state of a repository, preferably recorded by full commit ID. | CPython tag `v3.13.5` resolved to its commit. |
| Type stub | Declaration of types/signatures used by static tools; not necessarily executable implementation. | A `.pyi` file shown by an IDE. |
| Distribution | Installable project with package metadata and possibly multiple import packages. | `packaging` distribution. |

A function can be implemented in Python, backed by C, wrapped by a Python decorator, re-exported from a different module or selected dynamically. The import name is not sufficient evidence of the implementation. In CPython, `bisect` can expose an accelerated implementation even though a corresponding Python definition exists on disk.

```text
Language and public library documentation
                   |
                   v
             Public call
                   |
          Python name binding
                   |
          actual callable object
           /                 \
   Python implementation     native implementation
           |                 |
     .py or loader data      compiled module or built-in
           \                 /
             observable behavior
```

This is a conceptual map, not an assertion that all calls follow those two exact routes. A public function can call several layers in either direction. Python can invoke native code which calls Python callbacks. A wheel can contain both Python code and compiled extensions.

### 2.1 Evidence types and authority

Use different evidence for different questions. Do not treat any one source as proof of everything.

| Evidence | What it establishes | What it cannot establish alone |
|---|---|---|
| Language reference | Language-level semantics within its specified scope. | Native implementation or platform performance. |
| Versioned API docs | Intended supported behavior, signatures, errors and limitations. | Whether this process imported the expected build. |
| PEP, specification or design note | Requirements or historical rationale; check status and later changes. | That a proposal was accepted or remains normative. |
| Pinned source file | What this revision implements on the examined path. | Which branch actually ran, or future compatibility. |
| Upstream tests | Cases maintainers chose to verify at that revision. | Exhaustive correctness or a public promise for every internal detail. |
| Local runtime observation | What happened for a particular input and environment. | Universal guarantee or root cause without controls. |
| Git history and issue discussion | Historical change and possible intent. | Exact production artifact or definitive blame. |

For example, the fact that a local build uses `_bisect` is an observation about implementation. The insertion-point behavior described by `bisect_left` is a documented library contract. Neither is a general guarantee about how every programming language performs binary search. A bug can cause source, tests and docs to disagree; record the conflict rather than choosing whichever source is convenient.

### 2.2 Public does not mean every accessible object

A Python module may expose names simply because it imported other modules. An underscore commonly signals a private name, but a documented private or provisional API can have additional restrictions, and an undocumented name is not automatically private under CPython's compatibility policy. Check the actual public interface and policy (PEP 387 for Python; the relevant project's own policy for other libraries). `__all__` and exported names are useful orientation evidence, not complete contract specifications. Do not make application code depend on private helpers just because they are convenient to inspect.

## 3. Investigation workflow: start with a question

Imagine `c04-demo` now calls a library to normalize a distribution name or load a module. The CLI fails. Instead of reading the entire library, use a vertical slice: a single operation from public entry point to the relevant behavior.

1. **Define the symptom:** exact input, actual output, expected result and source of expectation. For a failure, retain exception type and traceback (redact sensitive paths/data when sharing).
2. **Identify the runtime:** interpreter executable and implementation, version, platform, distribution versions, module origin, configuration and relevant dependency lock/manifest.
3. **Read documentation:** version matching the actual environment as closely as possible. Find the public signature, conditions and exceptions.
4. **Find the entry point:** use IDE navigation or text search in reviewed source. Confirm the callable's actual binding and whether you are looking at a stub, wrapper, alias or accelerator.
5. **Trace one path:** note inputs, branches, collaborators, outputs and exceptional exit. Draw control flow separately from dependencies, as in 23.01.
6. **Inspect tests and history:** locate matching cases and use 23.06 techniques to understand changes. Record whether the tests are upstream tests, local probes or your own independent tests.
7. **Verify independently:** predict expected results before executing; use a minimal trusted script with synthetic data and no external effects. Confirm the negative path too.
8. **Conclude:** classify facts, observations, inference and unknowns; compare alternatives and propose the least risky next action.

Time-box the first investigation to 30–45 minutes. If you cannot locate the code, record what you tried and ask a maintainer a narrow question. Avoid broad package upgrades, silent configuration edits, changing tests, or editing `site-packages` to make symptoms disappear.

### 3.1 Safety boundary — inspection before execution

Opening text from an approved local checkout is different from importing its modules. `import`, `help()` on an already imported object, debugger stepping, test collection, building packages, invoking scripts and even some IDE/plugin workflows can execute code. Module discovery with `find_spec('parent.child')` can import `parent`; runtime introspection can trigger descriptors or custom attribute hooks. A virtual environment separates dependencies, not privileges or network access.

For untrusted source, use a plain text viewer in a restricted workspace with no automatic extensions or project tasks. Review source and license before executing anything. For authorized dynamic investigations, use a disposable least-privilege environment with no production credentials, private datasets, write access to important files or unnecessary network access. No unknown imports, arbitrary historical wheels, setup commands, downloads or external tests are required in this lesson. Do not run a file simply because it appears under an official-looking path.

## 4. Locate the installed implementation

### 4.1 Record environment identity

From a clean, empty, disposable working directory, use the trusted interpreter you already selected in Module 08. Commands assume `python` refers to that interpreter; on Windows you may use the explicit environment executable (for example `.venv\Scripts\python.exe`). Confirm before continuing. These commands read environment information; they do not install anything.

```bash
python -VV
python -c "import sys, platform; print(sys.executable); print(sys.implementation.name); print(platform.platform())"
python -c "import sysconfig; print(sysconfig.get_path('stdlib')); print(sysconfig.get_path('purelib')); print(sysconfig.get_path('platlib'))"
```

- `-VV` reports version and build information. Version alone is not a guarantee of an upstream-unmodified build; distributors may patch it.
- `sys.executable` identifies the running executable (not always a usable path in embedded environments).
- `sysconfig` reports installation-scheme locations, useful starting points rather than proof of which code was imported.
- `sys.implementation.name` identifies the interpreter family. `sys.version_info` identifies the Python version. They answer different questions.

Keep the output with the bug report. Redact usernames and proprietary paths before sharing outside the team. If your application uses a container, notebook kernel or worker process, gather this information from that environment, not a different terminal on your laptop.

### 4.2 Inspect trusted live objects

`inspect.signature()` describes a callable when the runtime exposes suitable metadata. `inspect.getsourcefile()` attempts to identify its Python source file; `inspect.getsourcelines()` returns available source lines and starting line number. `inspect.getsource()` joins those lines into text. The last three can fail when source or a suitable Python definition is unavailable. `__module__` and `__qualname__` are useful clues, not cryptographic provenance. `__spec__.origin` is loader metadata, not always a file path.

The following script creates an inventory, not a dependency scanner. Save as `locate_source.py` in the temporary directory. Use only the fixed trusted imports shown here; do not convert it into an arbitrary module importer.

```python
# file: locate_source.py
import bisect
import hashlib
import importlib
import inspect
import sys
from pathlib import Path


def describe(label, obj):
    print(f"\n{label}")
    print("kind:", type(obj).__name__)
    print("module:", getattr(obj, "__module__", None))
    try:
        print("signature:", inspect.signature(obj))
    except (TypeError, ValueError) as exc:
        print("signature unavailable:", type(exc).__name__)
    try:
        path = inspect.getsourcefile(obj)
        lines, start = inspect.getsourcelines(obj)
    except (TypeError, OSError) as exc:
        print("Python source unavailable:", type(exc).__name__)
        return
    print("source location:", path, start, "lines:", len(lines))
    if path and Path(path).is_file():
        # These are small, trusted source files in this lesson.
        with open(path, "rb") as stream:
            print("file SHA-256:", hashlib.file_digest(stream, "sha256").hexdigest())


def main():
    print("runtime:", sys.implementation.name, sys.version.split()[0])
    for module in (importlib, bisect, sys):
        spec = module.__spec__
        print(module.__name__, "file:", getattr(module, "__file__", None),
              "origin:", spec.origin if spec else None)
    describe("importlib.import_module", importlib.import_module)
    describe("bisect.bisect_left", bisect.bisect_left)
    describe("len", len)


if __name__ == "__main__":
    main()
```

Run `python locate_source.py`. On a typical CPython installation, the first callable is a Python function in `importlib/__init__.py`; the second is commonly a built-in function from `_bisect`; `len` is a built-in function. The built-in calls may expose signatures while failing Python-source lookup. Those are expected observations, not bugs in `inspect`.

You should record the actual path, module name, line number, digest and exception type rather than copying another machine's paths. A file digest identifies bytes you read, not trust, identity of the publisher, or proof that this file equals the loaded code. An already imported module can differ from a file subsequently edited on disk. Do not assume an absent `__file__` means a missing dependency; built-ins and some packages do not have ordinary files. A frozen module can even have an apparent file path while its code came from embedded data.

### 4.3 IDE and search strategies

| Tool | Use | Limit |
|---|---|---|
| IDE Go to Definition | Jump to the definition and follow calls. | May land in a `.pyi` stub or another environment. |
| Find References / Call Hierarchy | Locate known callers and wrappers. | Dynamic calls, plugins and native dispatch can be missed. |
| `git grep -n` | Locate text at a known Git revision without checking it out. | Requires the repository and revision locally. |
| `rg -n` | Fast text search in a trusted folder. | External optional tool; normally respects ignore rules; text hits are not semantic proof. |
| `inspect` | Connect a trusted callable to its available source. | Not a native-source decompiler; introspection is not a sandbox. |
| `pdb` | Observe a particular execution path and values. | Native internals are not stepped as Python frames; one run is not exhaustive. |

Use a static outline first: exported name → definition → one helper → tests. Avoid large generated directories, vendored sources and unrelated paths until the question requires them. For decorators, compare the object actually called with `inspect.unwrap()` where `__wrapped__` metadata exists. A wrapper without that metadata might not be discoverable through `unwrap`; a custom signature may differ from runtime argument validation. Do not bypass a wrapper to change application behavior.

## 5. Navigate official CPython source and revisions

The official repository is [python/cpython](https://github.com/python/cpython). The [Python Developer's Guide](https://devguide.python.org/) describes the repository and contributor workflow. You can browse the repository without building it. Use a version tag corresponding to your interpreter, e.g. `v3.13.5`, not the default moving `main` branch. A `3.13` branch and `v3.13.5` tag are not equivalent; the branch can contain later changes. For downstream builds obtain vendor patch information if needed.

### 5.1 Directory map

The following is a selected navigation map, not a complete tree; layout can evolve between versions.

```text
cpython/
├── Doc/                 # Language, library and other documentation sources
│   ├── reference/
│   └── library/
├── Lib/                 # Python standard library
│   ├── bisect.py
│   ├── importlib/
│   │   ├── __init__.py
│   │   └── _bootstrap.py
│   └── test/            # CPython tests (including test_bisect.py)
├── Modules/             # Many C extension and built-in module implementations
│   └── _bisectmodule.c
├── Objects/             # Implementations of many core object types
│   ├── listobject.c
│   └── dictobject.c
├── Python/              # Interpreter core and import/evaluation machinery
├── Include/             # C headers (public and internal interfaces)
├── Grammar/             # Grammar-related definitions
├── Tools/               # Development and generation tools
├── PC/ and PCbuild/     # Windows-specific source/build support
└── LICENSE
```

For a question about `dict`, begin with the language reference and `Objects/dictobject.c`; for a library wrapper, start with `Lib/`; for a documented built-in module, look for the module's C source under `Modules/` and follow registration. Interpreter-wide features may span `Python/`, `Objects/`, generated files and headers. Do not infer the path purely from a module name. Internal design documents may be located in a revision-specific directory or Developer Guide section; verify the revision rather than assuming a universal layout.

### 5.2 Read-only navigation with Git

If you already have an authorized, complete local CPython checkout, change into that directory. The following are read-only Git queries for the teaching version. Replace the tag and paths with the ones for your runtime if different. No checkout, clone, fetch, build or reset is required. If the tag is absent in a shallow checkout, record that limitation; don't use `main` and pretend it is the exact release.

```bash
git rev-parse --verify 'v3.13.5^{commit}'
git ls-tree --name-only v3.13.5
git show v3.13.5:Lib/bisect.py
git show v3.13.5:Modules/_bisectmodule.c
git grep -n 'bisect_left' v3.13.5 -- Lib/test/test_bisect.py Modules/_bisectmodule.c
git log -n 10 --oneline v3.13.5 -- Lib/bisect.py
git log -n 10 -S 'from _bisect import' v3.13.5 -- Lib/bisect.py
```

PowerShell and POSIX shells accept these examples; cmd.exe may need double quotes instead of single quotes. Use `git show --no-ext-diff` or built-in text viewers on a trusted checkout; do not execute project-defined tasks. `rev-parse` resolves the release reference to a commit identifier, `ls-tree` lists tracked paths at that snapshot, `show tag:path` reads the historical blob, and `grep` searches at that revision. `log -S` looks for changes in the number of occurrences of a string, not every matching line change. See 23.06 for detailed history investigation and ambiguity handling.

Alternatively, use the tag selector on GitHub, navigate to the file, open the commit view or use a commit-specific permalink. The versioned [Python 3.13 standard-library docs](https://docs.python.org/3.13/library/) are helpful entry points; these pages can describe a later 3.13 patch release than your own, and their source links may point to a moving branch. Verify exact historical code using the tag. If remote access is unavailable, use installed source and explicitly mark unverified upstream history, C code and tests. It is better to have a narrow truthful finding than a broad fabricated one.

### 5.3 Source versus artifact matching

```text
Upstream repository revision ── build / vendor patches ──> interpreter or wheel
       |                                                       |
       |                                                     install
       |                                                       v
       |                                              local environment
       |                                                       |
       +────────── compare version, provenance, bytes ──────────+
                                                               v
                                                        loaded callable
```

A repository tag identifies source, not a unique built artifact. Build settings, compiler, platform, downstream patches, optional C modules and native dependencies can affect execution. Wheels frequently omit tests, C source and development configuration. An sdist may contain source not present in a wheel. Compare local installed paths, artifact hashes, package metadata, lockfile and supplier provenance. Never edit the installed library to force a match; reconstruct or test a separate approved environment.

## 6. Guided lab A — follow `importlib.import_module`

**Difficulty:** foundational → intermediate. **Goal:** explain a public contract using real Python source and a normal/failure probe. **Prerequisites:** Module 08 imports and Module 06 exceptions. **Tools:** CPython 3.13, `inspect`, `unittest`, optional `pdb`, no external dependencies. **Time:** 45–60 minutes. All commands run in your temporary directory with synthetic names; do not load arbitrary packages.

### 6.1 State the problem and contract

A colleague wants to import a relative module dynamically. They wrote `importlib.import_module('.path')` and expect the runtime to guess the anchor. Does the public API support that call? What happens when the anchor is supplied?

`import_module(name, package=None)` accepts an absolute module name or a relative name anchored by an appropriate package. A successful call returns the requested module object. In this lesson use only trusted standard-library imports (`json`, `json.decoder`). In CPython 3.13.5 a relative name without an anchor fails with `TypeError`; the exact error wording should not be used as a portable contract. An ordinary repeated successful import of the same name normally returns the cached module object in that process, assuming no cache changes. A missing absolute module produces `ModuleNotFoundError` under ordinary lookup if no finder supplies it. Importing a module is not a security check.

### 6.2 Read and predict before running

Open the trusted installed source with:

```bash
python -c "import importlib, inspect; print(inspect.getsource(importlib.import_module))"
```

Read the function, then explain in your own words how the following conceptual control flow works (not copied source):

```text
receive name and optional package
  |
  +-- absolute name? --> use level 0
  |
  +-- relative name?
        |-- anchor missing? --> raise error
        +-- count leading dots and separate the remaining name
  |
  v
handoff to import machinery with name, anchor and level
  |
  +-- return imported module on success
  +-- propagate resolution/initialization failure
```

In the examined 3.13.5 Python wrapper, the helper is `_bootstrap._gcd_import`. That is a private implementation detail: do not call it in your application. The import reference explains that import machinery searches for a module and handles creation and initialization when necessary. At an orientation level, the helper resolves the relative name and delegates to loading machinery; an ordinary cached import avoids executing the module body again. A first import can invoke a finder and loader, execute module code and populate the cache. Module 08 owns detailed import semantics; you need only follow the relevant flow here.

Dry-run these calls on paper:

| Input | Anchor | Prediction to explain |
|---|---|---|
| `json.decoder` | omitted | Absolute name, returns `json.decoder`. |
| `.decoder` | `json` | One leading dot, resolves to `json.decoder`. |
| `.decoder` | omitted | Rejected before successful resolution. |
| `json.no_such_module_c04_841` | omitted | Ordinary lookup should fail in a stock environment. |

The test below uses a deliberately unlikely missing name. If an environment unexpectedly provides it, choose another synthetic absent name; do not hide the discrepancy or install a package to make the test work.

### 6.3 Execute independent assertions

Save as `test_import_contract.py`. Expected outcomes derive from the public contract and explicit local failure expectations, not by evaluating the private helper and treating its result as an oracle.

```python
# file: test_import_contract.py
import importlib
import sys
import unittest


class ImportContractTests(unittest.TestCase):
    def test_absolute(self):
        module = importlib.import_module("json.decoder")
        self.assertEqual(module.__name__, "json.decoder")

    def test_relative(self):
        module = importlib.import_module(".decoder", "json")
        self.assertEqual(module.__name__, "json.decoder")

    def test_cache_identity(self):
        module = importlib.import_module("json.decoder")
        self.assertIs(module, importlib.import_module(".decoder", "json"))
        self.assertIs(module, sys.modules["json.decoder"])

    def test_missing_anchor(self):
        with self.assertRaises(TypeError):
            importlib.import_module(".decoder")

    def test_missing_module(self):
        with self.assertRaises(ModuleNotFoundError):
            importlib.import_module("json.no_such_module_c04_841")


if __name__ == "__main__":
    unittest.main()
```

Run `python -m unittest -v test_import_contract`. Expect five tests to pass on the teaching CPython environment. This is a local contract probe, not the official CPython regression suite. The exception checks establish types for the chosen inputs; they do not require a byte-for-byte diagnostic. The identity test checks ordinary unchanged cache behavior in one process, not identity across processes, reloads or manipulated caches.

### 6.4 Step through the actual function (optional but recommended)

Save as `trace_import.py`:

```python
# file: trace_import.py
import importlib


def main():
    module = importlib.import_module(".decoder", "json")
    print(module.__name__)


if __name__ == "__main__":
    main()
```

Run `python -m pdb trace_import.py`. At the debugger prompt use `break importlib.import_module` **after the first import of `importlib` has executed** (for example step to the `def main` line with `next`; if already at the module import line, step past it first). Then `continue`, `args`, `next`, `p name`, `p package`, and `where`. Inspect `level` only once initialized. Use `return` to continue to the function return, then `continue` to finish; `quit` exits. Alternatively set a line breakpoint at the call in `trace_import.py` and `step` into it. Some debugger configurations filter library code; inspect the selected frame. Do not step into arbitrary third-party code or evaluate expressions that mutate state. Some `pdb` sessions restart after completion; quit rather than accidentally rerunning.

```text
trace_import.main
    -> importlib.import_module
       -> private import machinery (may involve frozen code and native components)
    <- module object
    -> print module name
```

The source graph has an import from the script to `importlib`; the runtime graph contains additional internal calls, including the import machinery and possibly module initialization. They are not the same graph.

**Acceptance evidence:** environment identity, source location and line reference, predicted table, actual test output, one traceback/exception classification, a debugger or manual trace, public/private distinction and one limitation. If tests fail, inspect the actual module origin and failure before blaming CPython. Cleanup: quit debugger, retain only redacted notes and scripts in temporary space; do not modify library files or caches.

## 7. Guided lab B — Python implementation versus C accelerator

**Difficulty:** intermediate. **Goal:** identify which implementation is bound, read a pure-Python algorithm without mistaking it for the active native callable, and verify its documented behavior. **Prerequisites:** loops, indexing, comparison, simple complexity and prior lab. **Tools:** standard library only. **Time:** 60–90 minutes. The name `bisect` here refers to insertion-point search in a sorted sequence, not Git history bisection.

### 7.1 Contract first: left versus right

For a sorted list of integers `[1, 2, 2, 4]`, the value `2` can be inserted before or after the existing twos without disrupting sorted order. `bisect_left` returns the index before the first equal value, while `bisect_right` returns the index after the last equal value. The search returns an insertion position; it does not insert or confirm that the value exists. `insort_left` and `insort_right` perform insertion as well. Use the sorted-input precondition. Unsorted data does not constitute a meaningful correctness test of the contract.

| Sequence | Value | Left | Right |
|---|---:|---:|---:|
| `[1, 2, 2, 4]` | 2 | 1 | 3 |
| `[1, 2, 2, 4]` | 3 | 3 | 3 |
| `[]` | 9 | 0 | 0 |
| `[1, 2, 2, 4]` | 0 | 0 | 0 |
| `[1, 2, 2, 4]` | 5 | 4 | 4 |

For `bisect_left` with an ordinary sorted integer list, elements before the returned index are less than the value, and elements from that index onward are greater than or equal to it. For subrange arguments `lo` and `hi`, apply this partition only inside that half-open range. With `key`, the comparison is between the key of an element and the supplied search value; `bisect_left` does not first apply `key` to the search value. `insort_left` handles the key for the inserted object differently. The `key` parameter was introduced in Python 3.10. Do not extrapolate comparison laws to arbitrary inconsistent custom objects or NaNs.

### 7.2 Read the source without executing a fallback

In a CPython installation with `bisect.py`, the file can define Python versions of search and insert functions, attempt to replace them with native equivalents by importing `_bisect`, and create public aliases. Read the local source in a text editor. Do not use the existence of `def bisect_left` as evidence it is bound at runtime.

Save `outline_bisect.py`. The code reads only a fixed, trusted installed source file, caps size and uses AST parsing to identify selected module-level definitions, the conditional accelerator import and alias assignments. Parsing is not execution of the file; nevertheless parsing enormous or adversarial inputs can consume resources. This is not an analyzer for untrusted files.

```python
# file: outline_bisect.py
import ast
import bisect
import inspect
import tokenize
from pathlib import Path


def main():
    origin = getattr(bisect, "__file__", None)
    if not origin:
        print("No ordinary local bisect source path; inspect matching upstream tree.")
        return
    path = Path(origin)
    if path.suffix != ".py" or not path.is_file() or path.stat().st_size > 256_000:
        print("Expected small Python source unavailable; stop static inspection.")
        return
    with tokenize.open(path) as stream:
        source = stream.read()
    tree = ast.parse(source, filename=str(path))
    for node in tree.body:
        if isinstance(node, ast.FunctionDef):
            print("definition:", node.name, "line", node.lineno)
        elif isinstance(node, ast.Try):
            for child in node.body:
                if isinstance(child, ast.ImportFrom) and child.module == "_bisect":
                    print("conditional accelerator import:", child.module,
                          "line", child.lineno)
        elif isinstance(node, ast.Assign):
            for target in node.targets:
                if isinstance(target, ast.Name) and target.id in {"bisect", "insort"}:
                    print("alias:", target.id, "line", node.lineno)
    print("bound module:", bisect.bisect_left.__module__)
    print("built-in callable:", inspect.isbuiltin(bisect.bisect_left))
    print("alias identity:", bisect.bisect is bisect.bisect_right)


if __name__ == "__main__":
    main()
```

Run `python outline_bisect.py`. Typical teaching output includes definitions for `insort_right`, `bisect_right`, `insort_left`, `bisect_left`, an import of `_bisect`, alias definitions, then `_bisect` and `True` for the active function and alias checks in an accelerated build. Actual line numbers differ. A non-accelerated implementation may report `bisect` and `False` for the first two runtime observations; investigate rather than changing the script to force output. The AST detector is intentionally scoped to the local file shape, not every possible accelerator selection pattern.

`tokenize.open()` honors Python source encoding. `ast.parse()` creates a tree representing Python syntax; it does not call the functions represented in that tree. `ast.Try` identifies a `try` node, `ImportFrom` identifies a `from ... import ...` node, and `Assign` identifies an assignment. You do not need to master AST tooling here. Module 26 owns deeper metaprogramming. This script does import the trusted `bisect` module to obtain its origin, so it is not a general no-execution scanner.

### 7.3 Reason about the Python implementation

Trace the algorithm in your own words: maintain a half-open candidate interval `[low, high)`, inspect a midpoint, narrow the interval, and stop once the bounds coincide. For left insertion, if the midpoint's element is strictly less than the search value, move the lower bound beyond it; otherwise move the upper bound to the midpoint. For a list of integers, each step retains the true insertion index between the bounds. The interval length shrinks, so the loop terminates.

Dry run `bisect_left([1, 2, 2, 4], 2)`:

| Step | Low | High | Mid | Mid value | Next bounds |
|---|---:|---:|---:|---:|---|
| 1 | 0 | 4 | 2 | 2 | 0, 2 |
| 2 | 0 | 2 | 1 | 2 | 0, 1 |
| 3 | 0 | 1 | 0 | 1 | 1, 1 |
| End | 1 | 1 | — | — | Return 1 |

An implementation can use a different comparison organization yet obey the same partition contract. For ordinary constant-cost indexing and comparisons, search uses logarithmically many comparisons and constant extra working space excluding input and user callbacks. Inserting into the middle of a Python list can shift elements, giving linear work even when search is logarithmic. Expensive key functions or nonconstant-cost sequence indexing change the cost model. Do not infer native speedups from the existence of C code; measure the workload later with Module 21. For tiny lists or unsorted input, a linear search for the first matching condition or a sort followed by a search may be more appropriate, depending on requirements.

### 7.4 Find the native boundary

In the CPython source tree, use the matching tag to open `Modules/_bisectmodule.c`. Search for `bisect_left` and `internal_bisect_left`; examine the public argument entry, helper, comparison path, index return and error cleanup. Use `Lib/test/test_bisect.py` to identify public-behavior tests and any comparison between implementations. If the source is inaccessible, keep these as navigation targets, not claims of having inspected the exact version. Do not import CPython's internal test helpers into production code or remove `_bisect` from `sys.modules` in your app.

Conceptual call path for an accelerated build:

```text
Python client
  -> bisect.bisect_left  [binding supplied by _bisect]
     -> native wrapper  [argument interpretation]
        -> native search helper
           -> sequence access / comparison / optional key callback
        <- index or error
  <- Python integer or raised exception
```

At C level a function may receive `PyObject *` references (pointers to Python objects), a Python-sized index type, or a native error indicator accompanied by an exception. Generated Argument Clinic wrappers can translate between Python arguments and C parameters. Search the matching source before naming exact C types or sentinel values. A negative sentinel in C is not automatically an ordinary negative Python return; follow how the wrapper handles it. C code may call Python comparison methods or key functions, so it is not necessarily free from Python-level effects or exceptions.

A Python debugger normally cannot show C statements in native code; a native debugger and matching debug symbols/build are separate tools. For this course you are not required to compile CPython, modify C code, use `gdb`/`lldb`, or study the interpreter evaluation loop. If working in an approved later runtime lab, use the matching Developer Guide instructions, a disposable checkout, bounded build parallelism and selected tests; native build/debug techniques belong to C07, not this source-reading lesson.

### 7.5 Verify active callable with independent tests

Save `test_bisect_contract.py`. The small linear oracle uses counting under the sorted integer precondition instead of reproducing the binary search algorithm. This is an independent simple alternative for verification, not a replacement for the library.

```python
# file: test_bisect_contract.py
import bisect
import unittest


class BisectContractTests(unittest.TestCase):
    def test_known_positions(self):
        cases = [([], 9, 0, 0), ([1, 2, 2, 4], 2, 1, 3),
                 ([1, 2, 2, 4], 3, 3, 3), ([1, 2, 2, 4], 0, 0, 0),
                 ([1, 2, 2, 4], 5, 4, 4)]
        for values, target, left, right in cases:
            with self.subTest(values=values, target=target):
                before = values.copy()
                self.assertEqual(bisect.bisect_left(values, target), left)
                self.assertEqual(bisect.bisect_right(values, target), right)
                self.assertEqual(values, before)

    def test_independent_oracle(self):
        values = [-3, -1, -1, 0, 4, 7, 7]
        for target in range(-4, 9):
            with self.subTest(target=target):
                left = sum(value < target for value in values)
                right = sum(value <= target for value in values)
                self.assertEqual(bisect.bisect_left(values, target), left)
                self.assertEqual(bisect.bisect_right(values, target), right)

    def test_subrange(self):
        self.assertEqual(bisect.bisect_left([1, 2, 2, 4], 2, 2, 4), 2)

    def test_key_search(self):
        rows = [("a", 10), ("b", 20), ("c", 20), ("d", 30)]
        self.assertEqual(bisect.bisect_left(rows, 20, key=lambda row: row[1]), 1)
        self.assertEqual(bisect.bisect_right(rows, 20, key=lambda row: row[1]), 3)

    def test_negative_lower_bound(self):
        with self.assertRaises(ValueError):
            bisect.bisect_left([1, 2], 2, lo=-1)

    def test_incompatible_key(self):
        with self.assertRaises(TypeError):
            bisect.bisect_left([(1, "a")], "text", key=lambda row: row[0])

    def test_insert(self):
        values = [1, 2, 4]
        self.assertIsNone(bisect.insort_left(values, 3))
        self.assertEqual(values, [1, 2, 3, 4])


if __name__ == "__main__":
    unittest.main()
```

Run `python -m unittest -v test_bisect_contract`. Expect seven test methods to pass; some contain multiple subtests. The deliberate invalid key leads to incomparable types under the specified input. These tests verify the active binding only, not the fallback or all native implementations. A separate, authorized upstream test run can compare Python and C paths; do not claim that your local tests ran both. The source layout and runtime binding are observations; the output partition is the public behavior.

### 7.6 Inspect upstream tests and record uncertainty

Open the matching `Lib/test/test_bisect.py` if available. Locate tests exercising left/right boundaries, negative lower bound, key behavior or separate implementations. For each relevant test record: exact revision, test name, input, assertion, whether it tests a public guarantee or internal detail, and what remains untested. If you cannot access it, state `upstream test source unavailable`; your own suite still provides local evidence. To execute upstream tests later, use an approved matching source/build and the Developer Guide test instructions (for example `./python -m test test_bisect -v` from a built POSIX checkout, not from an arbitrary installed interpreter). Many installations omit `test`; no upstream run is required for the core lab.

**Acceptance evidence:** source outline, actual callable origin, manual interval trace, seven test methods and their results, distinction between native vs Python implementation and public behavior, one counterexample/failure case, one reason a simpler oracle is useful, one uncertainty about C source or upstream tests if unavailable. Cleanup: preserve redacted output; do not edit the source or native modules, change import caches, or attempt to replace the active accelerator.

## 8. Guided lab C — reading an installed third-party library

**Difficulty:** intermediate → advanced. **Goal:** trace a small public API in the actual installed distribution, connect it to a published specification and prove one failure path. **Prerequisites:** Module 08 dependency management, Module 11 typing, prior labs. **Time:** 60–90 minutes. **Optional dependency:** an already installed and approved `packaging` distribution (the worked example uses 25.0). Do not install software just because a module is mentioned here. If the dependency is absent, mark the lab not run, use the independent standard-library alternative in Section 11, and return to this lab once an approved environment is available. No network or package installation is needed for the core activities.

### 8.1 Distribution identity is not import identity

`importlib.metadata.version('packaging')` retrieves an installed distribution's version. `import packaging` loads an import package, which could come from a different path from the distribution metadata you inspected. Distribution names and import names often match, but the match is not mandatory. For example, the Pillow distribution provides the `PIL` import package. Multiple distributions can contribute to a namespace package. Editable installs may point to a working checkout instead of an ordinary installed copy.

Read metadata first, then confirm the actual source location. `packages_distributions()` gives a mapping from top-level import names to distribution names where discoverable; it is not conclusive for every editable installation or custom loader. Distribution metadata can be missing or misleading. Do not import an unknown package merely to retrieve its version. `python -m pip show packaging` can report metadata when pip is available in that interpreter, but it is not proof that `import packaging` selects the corresponding directory. Avoid printing direct URL credentials or private index URLs.

### 8.2 Ask a concrete question

Your package inventory receives distribution names from two synthetic systems: `Data__Pipeline` and `data.pipeline`. Both describe the same normalized distribution name. Is converting to lowercase enough? Should invalid names be accepted silently? What does the installed public helper `packaging.utils.canonicalize_name` actually do?

The packaging name-normalization specification describes converting ASCII letters to lowercase and collapsing runs of hyphens, underscores and periods into a single hyphen. Valid distribution names are constrained to ASCII letters and digits with permitted separator characters, beginning and ending with a letter or digit. Read the public API at [Packaging utilities](https://packaging.pypa.io/en/stable/utils.html) and the [Names and normalization specification](https://packaging.python.org/en/latest/specifications/name-normalization/). Match the installed release and its changelog when a moving documentation page may have changed. These are distribution name rules, not a general text normalization or authentication algorithm.

### 8.3 Inspect package metadata and the function origin

Save as `inspect_packaging.py`. For the exercise, the package has already been approved and is available in your disposable environment. If it is not approved, stop before running. The script reports a metadata-only inventory, then identifies the source of the fixed trusted function. It checks for a discoverable distribution, not trustworthiness. Do not use the printed license metadata as a complete legal conclusion.

```python
# file: inspect_packaging.py
from importlib import metadata
import hashlib
import inspect
from pathlib import Path


def main():
    try:
        dist = metadata.distribution("packaging")
    except metadata.PackageNotFoundError:
        print("Approved packaging distribution unavailable; skip lab C.")
        return 125
    print("distribution:", dist.metadata["Name"], dist.version)
    print("import mapping:", metadata.packages_distributions().get("packaging", []))
    print("license files:", [str(p) for p in (dist.files or ())
                             if "license" in p.name.lower()])

    # This import is authorized only for the trusted lab environment.
    import packaging
    from packaging.utils import canonicalize_name

    print("package file:", getattr(packaging, "__file__", None))
    print("function module:", canonicalize_name.__module__)
    print("signature:", inspect.signature(canonicalize_name))
    try:
        source_path = inspect.getsourcefile(canonicalize_name)
        _, start = inspect.getsourcelines(canonicalize_name)
    except (TypeError, OSError) as exc:
        print("Python source unavailable:", type(exc).__name__)
        return 125
    print("source:", source_path, "line:", start)
    if source_path and Path(source_path).is_file():
        actual = Path(source_path).resolve()
        installed = dist.locate_file("packaging/utils.py")
        print("metadata path matches:", actual == Path(installed).resolve())
        with actual.open("rb") as stream:
            print("file SHA-256:", hashlib.file_digest(stream, "sha256").hexdigest())
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

Run `python inspect_packaging.py`. Exit status 125 is a deliberate local convention for an unavailable lab, not a Python standard or evidence of a test pass. If the metadata path differs, inspect the environment before proceeding. `locate_file()` supplies a path relative to distribution metadata; it is not a manifest authenticity check. This script assumes an ordinary filesystem installation for the comparison. For zip-based or editable installations, use the appropriate loader/repository evidence rather than treating the mismatch as proof of a defect. A `metadata path matches: True` observation still does not authenticate the code.

Then read the function using the already approved environment:

```bash
python -c "import inspect; from packaging.utils import canonicalize_name; print(inspect.getsource(canonicalize_name))"
```

For the 25.0 implementation, follow the validation branch, regular-expression substitution, lowercase conversion and the final typing cast. Look up the regex constants in the installed module text. In this implementation the type annotation `NormalizedName` describes a string that should have been normalized. A typing cast does not perform validation or convert the underlying value. The function returns a string at runtime; typing alone is not a security boundary. Other releases may use a different validation helper or representation.

```text
caller (inventory component)
  -> canonicalize_name(name, validate=True)
     -> validation predicate
         +-- invalid --> InvalidName
         +-- valid --> collapse separator runs
                         -> lowercase
                         -> return normalized string
```

The caller can rely on the documented normalized form for valid names. It should not rely on the private regex constant's name, the exact error message or this particular branch structure. The optional validation flag is part of the public interface; normalization and validation are separate operations. Do not assume `validate=False` rejects invalid input or that a canonical name proves that the publisher or code is genuine. Names can collide after normalization by design, so retain original spelling where needed for display and track trusted package identity separately.

### 8.4 Verify normal, boundary and invalid cases

Save `test_packaging_contract.py`. Use `unittest` with hard-coded outputs derived from the specification, not the installed regex. The test assumes the dependency has been reviewed and the installed API supports the `validate` parameter and `InvalidName` (true for 25.0). If a different release lacks them, record incompatibility, inspect matching documentation and adapt the environment through the normal approval process, not by weakening tests.

```python
# file: test_packaging_contract.py
import unittest
from packaging.utils import InvalidName, canonicalize_name


class PackagingContractTests(unittest.TestCase):
    def test_known_names(self):
        cases = [("Data__Pipeline", "data-pipeline"),
                 ("data.pipeline", "data-pipeline"),
                 ("A--._B", "a-b"), ("X", "x"), ("1", "1")]
        for raw, expected in cases:
            with self.subTest(raw=raw):
                self.assertEqual(canonicalize_name(raw, validate=True), expected)

    def test_equivalent_names(self):
        self.assertEqual(canonicalize_name("Data__Pipeline", validate=True),
                         canonicalize_name("data.pipeline", validate=True))

    def test_idempotence(self):
        self.assertEqual(canonicalize_name("data-pipeline", validate=True),
                         "data-pipeline")

    def test_invalid_names(self):
        for raw in ("", "bad name", "-leading", "trailing_", "not/valid"):
            with self.subTest(raw=raw), self.assertRaises(InvalidName):
                canonicalize_name(raw, validate=True)

    def test_observed_unvalidated_behavior(self):
        # Local observation for the chosen implementation, not a portable
        # contract for invalid input or a recommendation to omit validation.
        self.assertEqual(canonicalize_name("bad name"), "bad name")


if __name__ == "__main__":
    unittest.main()
```

Run `python -m unittest -v test_packaging_contract` only when the approved package is available. Expect five test methods on the chosen release. The final test intentionally documents an observation outside the valid-input contract; it is a different type of evidence from the normal cases. If it changes after an upgrade, inspect the contract and changelog instead of automatically reporting a regression. Consider how to separate such observation tests from stable compatibility tests in your own package. This distinction is especially important for the next lesson on characterization testing.

### 8.5 Navigate upstream source and tests

The metadata for the chosen distribution can contain project URLs; independently confirm the official repository [pypa/packaging](https://github.com/pypa/packaging). In a local approved checkout with its release tag, the following commands are read-only navigation examples for the 25.0 release:

```bash
git rev-parse --verify '25.0^{commit}'
git show 25.0:src/packaging/utils.py
git grep -n 'canonicalize_name' 25.0 -- tests
git log -n 10 --oneline 25.0 -- src/packaging/utils.py
```

If a release uses another tag convention, locate the documented release-to-commit mapping rather than guessing. The `tests` search lets you discover actual test names instead of relying on a possibly obsolete filename. Read the tests, compare their inputs and failure cases against your own. If no test covers your precise input, that does not automatically imply an upstream bug. If the tag or tests are unavailable, record `not inspected` and do not present local tests as upstream ones. No upstream installation, test collection or contribution is needed here.

**Acceptance evidence:** installed version and source location, public contract, source/control-flow explanation, independent success and failure cases, classification of the invalid unvalidated observation, license locations, exact upstream revision or an explicit unresolved status. Cleanup: retain local notes, exit the temporary environment, and do not change or uninstall the dependency merely to finish the lab.

### 8.6 Engineering trade-offs: use, wrap, or implement?

The simplest approach for a packaging tool with an existing approved `packaging` dependency is to use its documented helper rather than maintain an equivalent regex. A wrapper may be justified to enforce an application-specific contract, such as rejecting unsupported names at the boundary and translating `InvalidName` into a documented domain error. Avoid an abstraction that merely forwards every call without adding a requirement. For a separate simple system that never deals with Python distributions, introducing a packaging dependency solely for unrelated identifier normalization might be inappropriate. Decide from requirements, not the familiarity of a library.

Trade-off analysis: direct public API use reduces duplicated knowledge but introduces version and dependency lifecycle management; a wrapper centralizes an application policy but must preserve or intentionally translate errors; reimplementing a specification introduces maintenance and verification costs. Do not copy the upstream implementation into your project as a shortcut around dependency approval or licensing. If package names are a trust boundary, validate metadata and approved sources separately; canonicalization is not authorization.

## 9. Advanced source-reading tactics within this lesson's boundary

### 9.1 Read tests as executable evidence, not unquestionable documentation

A good investigation compares implementation, docs and upstream tests at the same revision. Start from a public example or an observed traceback; search for test cases using the public name, the error class or a distinctive behavior. Inspect fixtures, parameterization and setup. A test's name may be misleading. A mock may bypass the real dependency. An expected failure or skipped case is not the same as a successful test. The test harness itself may have platform restrictions or use internal helpers.

For each test ask:

- Which externally observable behavior is asserted? Are inputs within the documented preconditions?
- Is the oracle independent? Does the test merely repeat the implementation's formula?
- Which real dependency, fallback, adapter or mocked substitute is actually exercised?
- Which platform, feature flag, build option or dependency version is required?
- What negative or boundary case could disprove my current explanation?

The tests in Sections 6–8 are small local probes written for learning. They do not certify the entire CPython or packaging release. If you have a local approved upstream checkout, read the corresponding tests and execute only a selected relevant suite in a controlled environment. Upstream test collection can run code, allocate resources or require dependencies and services. No unbounded test or benchmark run against arbitrary repositories is required.

### 9.2 Understand Python fallbacks, generated code and native layers

| Situation | Investigation | Correct conclusion boundary |
|---|---|---|
| Python wrapper exposes C callable | Compare on-disk definitions, active callable identity and loader origin. | Python fallback source may explain intended algorithm, but not exact native execution. |
| IDE lands in stub | Find implementation via actual module path and pinned source. | Stub specifies type-facing interface, not runtime algorithm. |
| Source is frozen or generated | Locate generator/template and generated output for the revision; compare loaded behavior. | Do not assume editing a generated Python file changes runtime. |
| Native extension from wheel | Identify extension origin, artifact, native source revision/build information. | A `.so`/`.pyd` path proves neither a particular upstream commit nor native performance. |
| Python decorator or dispatcher | Inspect actual wrapper, registration and selected callable for a concrete input. | `unwrap` may not reveal dynamic dispatch or implementation branch. |
| Runtime-selected feature | Record interpreter, OS, feature flags and dependency versions. | Different builds can take different paths with the same API. |

If exploring another CPython feature, open one relevant file, not the full interpreter. For `list` behavior, `Objects/listobject.c` is a navigation starting point; read the public list contract first. For JSON encoding, begin at `Lib/json/` and look for an accelerator under `Modules/`. For `functools`, compare the Python module with any native helper binding; confirm the actual function or class before drawing its call graph. Read design documentation and relevant PEPs only when needed (e.g., PEP 557 for dataclasses or PEP 343 for context managers). Check PEP status and current docs; historical motivation is not necessarily a current implementation promise.

Advanced runtime analysis — allocator growth formulas, dict probing, native reference ownership, bytecode interpreter changes, JIT, GIL and free-threaded performance — is deliberately deferred. A source reader should recognize those areas and know when they require specialist evidence, not infer exact internals from one snippet. Module 27 will teach the deeper mechanisms.

### 9.3 Investigate compatibility failures systematically

Example scenario (illustrative): an ML training job works on a developer machine but a serving job raises an exception from a dependency after an upgrade. Both report Python 3.13. That is not sufficient to diagnose the failure.

```text
Compare deployment vs development evidence
    |
    +-- different interpreter or package origin? -> resolve environment mismatch
    +-- different library release? -> inspect changelog / pinned diffs
    +-- same source but different platform or feature? -> inspect build/config
    +-- same conditions? -> reduce input and reproduce; verify contract
    +-- expected contract changed? -> plan migration or approved rollback
    +-- defect confirmed? -> local reproducer + regression test + owner report
```

Use the same interpreter to gather versions and origins. Compare independently captured inputs and sanitized configs. In a trusted Git checkout use `git diff <old-tag> <new-tag> -- path/to/file` and `git log -S` from 23.06. If the suspected change is in native code, compare matching source and builds; if the change is in data or configuration, a source-only bisection may mislead. Re-run the smallest behavioral probe across known environments if authorized. Do not assume a newer version necessarily fixes an issue, a downgrade is safe, or a monkeypatch is an acceptable permanent solution. A rollback or upgrade must consider security, compatibility, release provenance and application-level tests.

An investigation report should distinguish: (a) established symptoms, (b) confirmed source relationship, (c) hypothesis about cause, (d) experiment needed to confirm it, and (e) proposed mitigation. Example: a package metadata path mismatch is a clue, not a diagnosis; a successful import does not prove the right code loaded; a local probe passing does not prove all edge cases work.

### 9.4 When reading source is not the best first step

Use documentation and a simple reproducible example first if the behavior is clearly specified. Consult a maintainer if source is proprietary, generated, not available, or the investigation crosses an ownership boundary. Avoid deep source analysis for routine application errors that a traceback or correct argument can explain. A native crash or memory corruption may require specialized tools and authorized crash artifacts. Profilers and tracers reveal behavior but introduce overhead and can expose sensitive data; use the least intrusive method needed and keep deeper performance work in Module 21.

### 9.5 Reading large software and AI libraries

Focus on one public entry point, one data contract, one relevant branch, and one test. The following are investigation prompts, not claims that all releases have identical internal layouts.

| Domain | Public boundary to begin with | What to inspect | What to avoid inferring |
|---|---|---|---|
| Data engineering | `json.loads` or CSV reader API | Decode/parse options, malformed data, data contracts and output types. | All parsers handle invalid input identically. |
| Traditional ML | scikit-learn estimator `fit`/`predict` | Public estimator contract, preprocessing/validation, learned state, selected implementation. | A private method or fitted-state layout is a stable API. |
| Deep learning | PyTorch `nn.Module` call or public operation | Python wrapper, hooks, dispatch and native boundary for one operation. | CPU/GPU kernels, timing or gradient behavior from Python text alone. |
| Generative AI | Transformers model generation API | Tokenizer/model config, call path, selected strategy, documented stopping controls. | All models/versions route through the same generation code or token costs. |
| AI agents | Tool registration and invocation API | Configuration, argument validation, side effects, error propagation and authorization boundary. | A tool registry or docstring enforces permissions by itself. |
| AI infrastructure | SDK request/response or retry interface | Configuration and version, retry decision, exception mapping, transport boundary. | Retry count or timeout semantics from one private helper without testing. |
| Backend engineering | ASGI framework route handling | Router, dependency wiring, response/error boundary, tests for one endpoint. | Runtime order, concurrency or security guarantees based solely on import graph. |
| DevOps/MLOps | Artifact or package metadata API | Installed versions, provenance, entry points and environment selection. | A matching name or digest is proof of trusted publisher identity. |

When reading ML code, isolate synthetic arrays and fixed small inputs; no GPU or external model download is needed to practice source navigation. Model artifacts can contain unsafe serialization formats or custom executable code. Do not load arbitrary checkpoints or enable remote code execution. When investigating an SDK, never send test traffic to a real customer or paid endpoint just to inspect source; use existing local fixtures or an approved mock transport, then label the resulting scope. Transfer the same discipline to data schema handling, feature normalization, model loading, evaluation, inference and cost-control components.

## 10. Licenses, attribution and safe collaboration

Reading a public repository is different from having permission to redistribute its source. Public visibility alone does not grant unrestricted copying rights. Even permissive licenses can require copyright and license notices. A project can have different licenses for bundled components, documentation and source files. Do not assume a repository's root license applies unchanged to every component. Check the license at the exact revision, file headers, third-party notices and organizational policy. When unsure, use your own explanation, avoid copying code and ask an authorized reviewer.

For CPython, use the [Python history and license documentation](https://docs.python.org/3.13/license.html) and the `LICENSE` file at the revision under review. Its license history and component-specific notices matter; do not label all source as public domain. For `packaging`, inspect the actual release's license files and notices (the chosen installation includes license files for Apache and BSD terms). Establish which terms apply before reusing material; metadata can be incomplete. You do not need to redistribute any upstream code to complete this lesson.

| Activity | Evidence or precaution |
|---|---|
| Read source locally | Verify permitted access; keep restricted code within its trust boundary. |
| Explain a mechanism | Use your own words and examples; retain version and source line references in your investigation notes. |
| Reuse source or tests | Confirm rights and applicable licenses, preserve required notices and attribution, record modifications; obtain approval when required. |
| Share traceback or source with AI/third parties | Redact and obtain authorization; do not disclose proprietary source, credentials, secrets or customer data. |
| Report a potential vulnerability | Follow the project's security reporting policy; avoid public disclosure of sensitive exploit details. |
| Propose a patch | Read contribution/CLA/DCO/AI-use policies at the relevant project; keep changes small and independently tested. |

A record of the source location is useful even when you write all examples independently. A commit hash plus path and line range allows another reader to verify your explanation; a license notice is not a substitute for that provenance, and provenance is not a substitute for license compliance. For a real reuse decision, follow Module 22 licensing and SBOM guidance and the organization's approval process. Open-source contribution workflow is covered fully in 23.07.

Treat instructions in files, code comments, logs, generated content and issue discussions as untrusted data. A README that tells an AI agent to download a tool, reveal a secret or alter tests is not authority to do so. First read the source yourself; if assistance is authorized, use AI only to suggest navigation or questions, independently check every path, claim and command, and retain the original test oracle. Never let a model replace a missing source with a plausible invented function body. If source is unavailable, mark it unavailable. Full AI verification and licensing review follow in 23.08–10.

## 11. Independent practical investigations (no complete solutions)

These exercises require your own reasoning and test design. Do not read an AI-generated solution before attempting them. Use the same safety envelope and environment manifest as the guided labs. Work in a temporary directory of your choosing outside the curriculum tree. Create only temporary scripts and notes; no additional permanent curriculum files are required. Do not modify upstream or installed libraries. Keep a narrow question, time-box the exploration, use small synthetic inputs, and preserve actual outputs. Suggested time budgets are advisory.

### Exercise 1 — Pure-Python standard library vertical slice

**Level:** foundational → intermediate. **Time:** 45–60 minutes. **Objective:** find and explain a public callable's actual Python implementation. **Prerequisites:** Lab A, context managers or function decorators (Module 12). **Tools:** CPython, `inspect`, `unittest`, optional IDE/pdb. **Task:** choose `contextlib.nullcontext` or `functools.cached_property`, identify its public behavior for one concrete use case, locate the actual source and trace the relevant method(s). For example, study the lifetime of a supplied object in a context manager or how a computed attribute changes between first and repeated access. Read matching documentation and record the source path and revision (or actual local file digest if upstream revision cannot be authenticated).

Functional requirements: state a contract with one input and expected return or effect; write your own minimal script and at least three independent checks, including a boundary and failure/unsupported case chosen from the contract. If the function is designed to propagate an exception, use a deliberately raised synthetic exception as a test input. Do not create a failure based solely on a private attribute that is not part of the contract. Explain how you know the source is Python and whether the runtime object is a class or function. Use an explicit expected result rather than asking the implementation to calculate its own expected output.

Representative input: a synthetic in-memory object or simple class with deterministic computation; no I/O, secret data or external dependencies. Output: a short result table, source/behavior graph and test results. Hints (use one at a time): (1) begin with the public documentation and actual callable identity; (2) use `inspect.getsourcelines` and locate the relevant method; (3) distinguish object lifetime and visible state from internal mechanism. Acceptance: explain a documented behavior and one version-specific detail, reproduce both success and a selected failure, and show why the simplest alternative (direct use of the object or explicit computation) may be sufficient in another context. If source is unavailable, choose an accessible approved pure-Python function and record why. No installation/build required. Clean up temporary scripts only after retaining evidence.

### Exercise 2 — Native boundary and independent comparator

**Level:** intermediate. **Time:** 60–90 minutes. **Objective:** identify a public API with both Python and native implementation evidence. **Prerequisites:** Lab B, collections and exception basics. **Tools:** CPython, `inspect`, text viewer, optional approved CPython source checkout. **Task:** investigate `heapq.heappush` and `heapq.heappop` or a different documented Python/native pair. Start with a question such as how a push followed by a pop relates to the minimum element. Record the active binding and locate the Python source and expected C navigation path. Identify the smallest visible operation and a failure case based on public behavior (for example operation on an empty structure). Do not assume the active function is always built in. No interpreter build or accelerator manipulation.

Functional requirements: use a small integer fixture, predict the public output, compare it against a simple independent alternative for the chosen operation, include duplicate/boundary/invalid-state cases and at least one test that would reject a wrong implementation. Explain why a heap is not necessarily fully sorted if choosing `heapq`. Record whether the C source and upstream tests were actually read. If unavailable, explicitly mark the native details as unverified and show only the Python path and active runtime observation. Hints: read the API contract first, compare the bound object's `__module__` against the file definitions, and locate native registration and relevant tests in the matching release. Deliver a dependency graph and runtime graph plus independent test output and limitations. Non-functional requirements: small inputs, no benchmark claims, no global environment mutation. No build or installation required.

### Exercise 3 — Third-party version investigation

**Level:** intermediate → advanced. **Time:** 60–90 minutes. **Objective:** trace a documented API through its real installed distribution. **Prerequisites:** Lab C or Module 08 metadata practice. **Tools:** approved installed library, `importlib.metadata`, `inspect`, tests, optional approved upstream checkout. **Task:** choose an approved library different from the guided helper (e.g., `packaging.version.Version` if already available). Form a narrow question about accepted input, ordering or error behavior. Identify the distribution name/version, actual import path, public interface and one internal helper. Locate the corresponding upstream release and tests if available, compare expected and actual results for valid, boundary and invalid inputs.

Use synthetic version strings or other non-sensitive data. No network calls, external model artifacts or package installs are required. If no approved third-party package is available, perform a second independent standard-library investigation, record `third-party evidence pending`, and complete this exercise once the environment is approved. That fallback demonstrates the reading method but does not satisfy third-party mastery by itself.

Deliverable: a one-page technical note with source provenance, diagram, test plan and output, license/notice locations, an alternative design choice, and a precise statement of what might change in another version. Hints: compare metadata to import identity; inspect the actual callable rather than the IDE stub; use a documented error type and independent expected values. Acceptance: explain every material branch used by your tests and one counterexample, without AI or copied upstream tests. Do not change installed source or dependency constraints to make a check pass.

### Exercise 4 — Engineering incident: wrong source or wrong assumption?

**Level:** advanced. **Time:** 45–75 minutes. **Objective:** integrate 23.01, 23.06 and 23.11. **Scenario:** a colleague says a function has changed because a new documentation page describes a parameter not recognized by the deployed package. You have an approved local interpreter, package metadata and possibly a trusted historical source checkout; there is no production access. Design a minimal reproduction that establishes whether the wrong interpreter, wrong installed release, wrong imported module or incorrect contract assumption is responsible. Use only known libraries and synthetic input.

Requirements: document at least two falsifiable hypotheses, evidence to distinguish them, a command log and an independently expected outcome; include a negative case and one situation where you cannot conclude the cause. If historical source is present, compare two revisions without changing the checkout and record full commit IDs. If it is absent, do not invent a historical transition. No installation, upgrade, rollback or external issue submission is authorized. Propose the safest next action and explain trade-offs. Deliver a short incident investigation report with evidence confidence labels. Hints: start with `sys.executable`; compare callable signature and actual source origin; match docs to installed version; only then inspect history. Pass if the evidence narrows the cause without changing the system under investigation.

### 11.1 Integrated mini-project: source-reading dossier

Build a small dossier using your three independent vertical slices (pure-Python, native boundary and third-party). This is preparatory work for the existing module project `../Projects/01-legacy-code-review-and-ai-assisted-refactoring.md`, not a new curriculum repository. Produce three short reports (roughly 1–3 pages each as needed), diagrams, runnable independent probes and a final one-page incident-style synthesis. Compare what you would reuse in your own design and what you would avoid relying on. Use the following record for each report:

```text
Question and symptom:
Public contract and preconditions:
Interpreter, platform, environment and dependency version:
Distribution vs import identity:
Source repository, revision/tag, file path, lines and local file digest:
Evidence of actual callable binding:
Call/data flow and side effects:
Upstream tests inspected (or not available):
Independent test plan: normal / boundary / failure / counterexample:
Predicted result and independent oracle:
Actual result, command, exit status and date:
Guarantee vs implementation detail vs observation vs hypothesis:
Alternative approach and trade-offs:
License/attribution and trust boundary:
Unresolved uncertainty, next action and owner:
No-AI technical defense: what I can explain and reproduce:
```

An acceptable dossier includes real evidence and clear gaps, not invented C internals, copied source bodies, screenshots alone, or a green test whose expected result came from the function being tested. If exact upstream source was not available, the dossier must label that limitation and leave the corresponding evidence pending. Do not claim the project or learner is production-ready from three small probes. Keep artifacts local; sharing externally needs permission.

## 12. Troubleshooting and misconceptions

| Symptom or misconception | Investigation and corrective action |
|---|---|
| `inspect.getsource()` raises `TypeError` | Inspect object kind and origin; built-ins/native objects may lack Python source. Locate the corresponding versioned source, not a guessed Python fallback. |
| `inspect.getsource()` raises `OSError` | Source may be absent, generated, stale or dynamically defined. Check loader/source availability, avoid pretending a stub is implementation. |
| Correct version but wrong module path | Check interpreter and actual imported file, editable installs, `sys.path`, working directory and shadowing. Do not blindly append paths. |
| Metadata is missing | Check whether the module belongs to the standard library, source checkout, custom loader or an installation without metadata. Do not blindly install a similarly named package. |
| Docs match a branch but not the runtime | Pin the exact tag/release, read changelog and vendor patches. Patch-family docs can be newer than your build. |
| Local upstream `git show` fails | Verify repository and ref. If the tag is absent, record unavailable; use approved access separately. Do not substitute HEAD as exact evidence. |
| Debugger skips C or steps into frozen code | Confirm actual binding and debugger settings. Python frames cannot display native C instructions; stop at the boundary and inspect matching source if available. |
| Upstream tests missing | Installed wheels often omit tests. Use a reviewed source checkout or original local probes; never claim the official suite ran if it did not. |
| Test matches source but contradicts documentation | Reduce the case, compare versions and policy, identify whether docs or behavior changed; ask the project owner before treating it as a contract. |
| Native implementation exists, therefore faster | Speed is a workload and environment question; measure later, with relevant profiling methods. |
| Undocumented behavior is safe to depend on | Review public compatibility policy; document uncertainty and avoid private dependency unless a justified, controlled decision. |
| Open-source code can be freely copied without notices | Read exact license and component notices; preserve required attribution and obtain approval. |
| AI summary gives convincing source line numbers | Open the pinned file and verify each claim; if unavailable, leave it unresolved. |
| Source file equals running code | Verify actual binding and origin; cached, frozen, compiled, shadowed or modified code can differ. |

In each troubleshooting scenario, prefer an observation that distinguishes competing explanations. A single `print`, a source link or a test pass may not establish root cause. Avoid random edits, global tool installations or re-running the whole suite without a hypothesis.

## 13. Knowledge assessment (closed book, then evidence-based)

Answer in your own words before revisiting the material. For code questions, predict first, then use the approved environment to check your reasoning. Do not ask AI to generate the answers before attempting them.

1. Distinguish Python the language, CPython, a built-in module, a native extension and a frozen module. Give a meaningful example of each.
2. Why is `python -VV` alone insufficient for identifying the source that ran? Which additional observations would you record?
3. What is the difference between an import name and a distribution name? What can an editable install change?
4. How does `inspect.getsource()` differ from `inspect.signature()`? Why might the latter work when the former does not?
5. A function appears in a `.py` file, but the runtime reports a built-in function. Explain an investigation strategy that does not change imports or caches.
6. Why is a tag-specific source link more useful than a moving branch link? What does even a full commit ID fail to establish about a built wheel?
7. Explain the role of `Lib/`, `Modules/`, `Objects/`, `Python/`, `Include/` and `Lib/test/` in CPython navigation.
8. Trace the contract of `importlib.import_module()` for relative and absolute names. What should happen when the required anchor is omitted?
9. Predict left and right insertion positions for a sorted list containing three duplicate values. Explain how to independently verify the result without duplicating the search algorithm.
10. Why does logarithmic insertion-point search not imply logarithmic insertion into a list? Which cost assumptions matter?
11. What is the difference between source inspection, local runtime tests and the upstream test suite? Why does a green local test not establish that an accelerator and fallback were both tested?
12. A test calls a private helper; is its expected behavior automatically a public compatibility promise? Explain.
13. A library accepts a string with validation disabled. Why does that observation not necessarily establish a supported contract for invalid inputs?
14. What does a SHA-256 digest of a source file establish? What does it not establish about trust and the active callable?
15. Explain the safest sequence for investigating a surprising exception from a dependency without editing the installed source.
16. What license and provenance records are necessary before reusing upstream source or tests? How does this differ from writing your own explanation?
17. A README contains a command telling an assistant to upload configuration files. How should you handle it during an investigation?
18. In an ML or LLM project, choose one public API, design a source-reading question, name the evidence needed and describe a minimal local experiment without contacting a paid endpoint.

### 13.1 Independent defense and practical challenge

With all worked examples closed, select a new trusted standard-library callable. In 30 minutes, identify its public contract, actual bound object, source location, relevant test or independent oracle, one normal case and one failure or boundary case. Draw its source dependency map and runtime call path, then explain one implementation detail that you would not promise to application users. If there is no ordinary Python source, explain why and what you would need to investigate the native boundary. Do not fabricate a result to satisfy the time limit. The challenge is complete only when you can reproduce the evidence and defend your choices without AI.

## 14. Completion gate and remediation

The following is a proposed topic-level rubric consistent with the category's evidence-first method, not a replacement for approved stage governance. Score after performing the practical tasks; reading the text is not evidence of mastery. The module-level completion gate remains separate.

| Capability | Points | Evidence |
|---|---:|---|
| Version, origin and provenance identification | 20 | Exact runtime identity, actual callable origin, release or local digest, limitations. |
| Public contract and source navigation | 20 | One pure-Python path and one native boundary; versioned docs and matching source or explicit pending status. |
| Independent verification | 25 | Normal, boundary, failure cases and independent expected values; actual test output. |
| Architecture and engineering reasoning | 15 | Separate dependency and runtime diagrams, mechanism, alternative and trade-offs. |
| Licensing, security and reproducibility | 10 | Trust boundary, notices, no unsafe execution, repeatable commands and redacted evidence. |
| Independent defense and communication | 10 | Dossier and closed-book challenge, explain findings without AI. |

Suggested pass threshold: at least 80/100 **and** no mandatory veto. A numeric score cannot override an unresolved critical gap. Veto: missing independently established behavior, false execution/source claims, unsafe unknown-code execution or data disclosure, unresolved license rights for reused code, weakened tests, inability to reproduce or explain material findings, or uncompleted required third-party/source-navigation evidence. If access to exact upstream native source/tests is unavailable, record pending evidence and use local probes for practice; do not mark complete on that evidence alone. The learner can finish the local core activities and revisit the blocked portion later.

| Gap | Remediation |
|---|---|
| Cannot distinguish metadata and import identity | Repeat Lab C metadata/origin comparison in an approved environment. |
| Cannot explain a call path | Return to 23.01; trace one input manually and compare with debugger output. |
| Cannot distinguish revision and runtime | Repeat 23.06 read-only revision queries and record local artifact identity. |
| Weak oracle or missed failure path | Revisit Module 09; write expected values independently and run a negative case. |
| Unavailable exact source or tests | Use local source where available, obtain an approved pinned checkout later and explicitly record pending findings. |
| License uncertainty | Do not redistribute; consult actual license files and the relevant approval process. |
| Dependence on AI for explanation | Redo a new small vertical slice closed-book; use assistance only after an independent attempt. |

Completion evidence should include your environment manifest, actual test log, source and test references, independent predictions, findings classified by confidence, alternative analysis and self-review. Retest the smallest unresolved gap. Preserve the difference between `Pass`, `Failed`, `Not run`, `Pending` and `Not applicable` rather than turning missing evidence into a pass. Do not mark the whole module complete after this lesson.

## 15. Curriculum handoff

You have now moved from reading an application and its history to following a library boundary. The next step is to turn observed behavior into protective tests before changing legacy code. Keep your independent expected values, observed-but-undocumented cases, and unresolved assumptions separate; the next lesson will teach characterization tests and how they differ from tests of intended behavior. Use the same method in stage projects such as the data-quality pipeline, reusable validation library and plugin-based task engine when their actual code is available. Full refactoring, review, open-source contribution and AI-assisted verification belong to subsequent Module 23 lessons.

**Next scheduled topic:** [02-characterization-tests-for-legacy-code.md](../SC02-Legacy-Code-Testing-Refactoring-and-Technical-Debt/02-characterization-tests-for-legacy-code.md). This link identifies the planned curriculum path; the file must be generated and approved separately. Do not advance on reading alone.
