# Import System, Finders, Loaders and `sys.modules`

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C07-Advanced Python Language and Runtime Engineering/`  
**Module:** `27-CPython-Internals-and-Runtime-Behaviour/`  
**Subcategory:** `SC02-Import-System-and-Runtime-Introspection/`  
**Lesson:** 27.04 · Core conceptual; internals extension · Category position 32/44 · Module position 05/17  
**Instructional runtime:** CPython 3.13; captured experiments on 3.13.5, Linux x86-64.  
**Suggested study:** 4–6 hours including the guided laboratory and independent exercises; adapt to prerequisite gaps.

## 1. Purpose, prerequisites and learning outcomes

An inference service fails at startup with `ModuleNotFoundError`. A data pipeline imports a different version of a transformation module than the engineer expected. A plugin registers twice after a notebook reload. These symptoms can look unrelated, but all involve the import system and the lifetime of module objects. You need a model of the mechanism, not a collection of tricks such as blindly installing packages, deleting caches or appending directories to `sys.path`.

The preceding [compilation lesson](../SC01-Compilation-Bytecode-and-Interpreter-Execution/01-source-to-bytecode-pipeline.md) taught how source becomes a code object, the bytecode lesson how to inspect that object, and the frames lesson how the interpreter evaluates it in an execution context. This lesson connects those mechanisms to module discovery and initialization. The specialization lesson addresses optimization after code runs; importing is not itself specialization. Module 08 established ordinary imports and package structure. Here we investigate the underlying machinery rather than repeat basic import syntax or packaging procedures.

### 1.1 Entry diagnostics

| Prior owner | Required knowledge | Check without AI assistance |
|---|---|---|
| Computer Fundamentals, 04 | Process, filesystem, namespaces, object references | Explain why restarting a process clears its in-memory state but not its files. |
| 06, 07, 15 | Exceptions, UTF-8, safe paths, bytes | Catch an expected missing-file exception and write a fixture in a temporary directory. |
| 08 | Module names, absolute/relative imports, environments, script vs module execution | Explain `python -m pkg.mod` versus executing `pkg/mod.py` directly. |
| 09, 20, 23 | Tests, regressions, source investigation | Create a test with a negative case; find the version of the Python executable used. |
| 16, 22 | Plugins, dependency boundaries, packaging and entry points | Distinguish a distribution from an import package and design a registry with two explicit handlers. |
| 17, 26.09–11 | Trust boundaries and safe declarative dispatch | Explain why arbitrary user-provided import names are not safe configuration. |
| 27.01–03 | Code objects, execution and namespaces | Explain when a module's top-level function definition creates a function object and when its body runs. |

If a diagnostic fails, revisit the owning lesson and demonstrate it before independent work. You do not need to implement a compiler, build a native extension, or know C to complete this lesson.

### 1.2 Outcomes

After completing the lesson, independently:

- Distinguish discovery, specification, module creation, cache insertion, execution and binding.
- Explain modules, regular and namespace packages, fully qualified names, `__spec__` and `__path__`.
- Inspect `sys.modules`, `sys.meta_path`, `sys.path`, `sys.path_hooks` and `sys.path_importer_cache` without modifying a live service.
- Explain `ModuleSpec`, finder and loader responsibilities, and the two levels of finder protocol.
- Use `importlib.import_module`, `find_spec`, `invalidate_caches` and `reload` within their proper contracts.
- Investigate first import, repeated import, partial initialization, circular dependencies, failed imports and stale references using evidence.
- Distinguish loaded-object, discovery and compiled-bytecode caches.
- Explain why import and even discovery may execute code; design explicit trusted plugin selection and diagnose shadowing.
- Build and test a bounded diagnostic for a known local plugin, report limitations, and defend it without AI.

Study order: predict → draw → run → inspect → change one variable → test → debug → defend.

## 2. Mental model: a name is not a module object

A **module** is a runtime object containing a namespace (normally a dictionary accessible as `module.__dict__`). Its functions and classes are objects stored under names in that namespace. A `.py` file is one possible representation of a module's implementation, but modules may come from native extensions, frozen code, built-in runtime components or customized loaders. An import name is not necessarily a filename.

A **package** is a module capable of containing submodules; its `__path__` gives locations the machinery can search for children. A **regular package** often has an `__init__.py` whose code runs on first import. A native **namespace package** (PEP 420) can combine several directory portions without an `__init__.py`; it need not have a single file origin. A **distribution** is an installable artifact with metadata; its installed import names may differ from its distribution name. Multiple distributions may contribute to a namespace package. A successful install is not proof that import, native loading, or application execution works.

| Term | Meaning |
|---|---|
| Fully qualified name | Dotted absolute module identity such as `analytics.transforms.normalize`. |
| Namespace | Mapping from names to objects; the module and caller usually have distinct namespaces. |
| Finder | Component that locates a loading description for a name, or declines responsibility. |
| Loader | Component responsible for creating (or requesting default creation of) and initializing a module. |
| Module specification | `ModuleSpec`: information coordinating lookup and initialization, not the loaded module. |
| Origin | Loader-supplied description of a module's source; not necessarily a filesystem path or trusted proof. |
| Search path | Ordered locations used by path-based discovery, either top-level `sys.path` or a parent's `__path__`. |
| Module cache | `sys.modules`, mapping names to already loaded or initializing module objects (or sometimes `None`). |
| Import-time effect | An effect of module initialization, such as a registration, file read, or exception. |
| Circular dependency | Two or more modules whose import graph contains a cycle. |
| Shadowing | Resolution of one name to an unintended module instead of the intended one. |

An analogy: a library catalog tells you which shelf holds a book (finder/spec); retrieving and preparing it is the loader's task; a checkout record corresponds roughly to the module cache; your own note pointing to the book is a binding. Unlike a book, a module can actively execute code while being prepared. The analogy stops there.

### 2.1 The end-to-end import pipeline

```text
Caller executes: import pkg.worker
       |
       v
Resolve requested absolute name (and relative anchor, if needed)
       |
       v
sys.modules lookup for requested name
       | fully initialized entry     | absent / needs initialization
       |-------------------+          v
       |                   |   ensure parent pkg is imported for child lookup
       |                   |          |
       |                   |   consult sys.meta_path in order
       |                   |          |
       |                   |   finder returns ModuleSpec (or None; try next)
       |                   |          |
       |                   |   loader.create_module(spec) or default module
       |                   |          |
       |                   |   initialize module import attributes
       |                   |          |
       |                   |   insert module into sys.modules BEFORE exec_module
       |                   |          |
       |                   |   loader.exec_module(module)
       |                   |       /            \\
       |                   | success             exception
       |                   |   |                 remove failing initial-load entry;
       |                   |   |                 propagate exception (no global rollback)
       |                   |   v
       |                   | attach child to parent where applicable
       |                   |   |
       +-------------------+---+
                           v
                return resolved module to caller
                           |
                 import statement binds appropriate name(s)
```

The diagram describes an ordinary modern import with a conventional loader. Namespace packages have special initialization with no package body. A custom loader may have additional behavior; the machinery can return a replacement object from the cache. A cached `None` blocks that name with `ModuleNotFoundError`. A cached partially initialized module is not equivalent to a fully initialized one; CPython uses import locking and additional initialization checks. Imports of parent packages and dependencies may recursively execute this pipeline. The default statement also uses the built-in `__import__`, whereas `importlib.import_module` directly provides a convenient programmatic API. Do not treat the diagram as a replacement for the actual import implementation.

## 3. Laboratory environment, trust boundary and evidence

Use a standard-library-only CPython 3.13 installation; no network, third-party packages, credentials, native compilation or administrator rights are needed. Use a current trusted patch in your normal environment. The examples use synthetic module names starting with `c07_` and create files only in `tempfile.TemporaryDirectory`. Save each complete Python demonstration as its own scratch script **outside the curriculum tree**. Use a fresh interpreter process each time:

```sh
python -VV
python -I -B demo.py
```

On Windows substitute an appropriate explicit interpreter, such as `py -3.13 -I -B demo.py`, if installed. `-I` isolates certain environment and path influences (including excluding the script/current directory and user site-packages from the normal startup search path); it does not provide a security sandbox. `-B` prevents automatic bytecode-cache writes; it does not prohibit reading an existing valid cache. The demos start with new directories, so edited files cannot be confused with existing caches. They deliberately insert only their own controlled temporary directory into `sys.path` when necessary. That is a laboratory technique, not a recommendation to patch production import paths. Each process terminates after a small experiment; no threads or background jobs are started.

For a second baseline that also skips automatic `site` initialization, use `python -I -S -B demo.py`. This may remove site-installed import hooks and packages from the environment, which is useful for these standard-library-only experiments; it is not a production launch policy or sandbox. Record the flags actually used. Use trusted locally written fixture text only. Importing code is execution with the process's permissions. Even a finder, a path hook, or `find_spec` may execute Python code. Never use these experiments to investigate a malicious or unknown installed package by executing it. Do not print entire `sys.modules`, the complete environment, secret module globals or arbitrary object representations. For the commands below record interpreter version, implementation, OS and architecture; use redacted paths when sharing evidence. Set a 10-second per-script timeout in a trusted test runner, stop on unexpected behavior, and inspect the traceback rather than repeatedly rerunning unknown code. Temporary fixtures are small (under 20 files per demonstration). The observed examples use assertions as learning checks, not as security enforcement.

Every section marked D01–D10 has a complete runnable script and a recorded output from the stated environment. Do not assume your loader names, paths, order of customized hooks or timings must match all outputs. Predict semantic invariants before running.

## 4. Import statements, binding and module namespaces

### 4.1 Binding is separate from importing

| Operation | What becomes available in the caller | Return or behavior |
|---|---|---|
| `import pkg.sub` | `pkg` | The child is normally attached as `pkg.sub`. |
| `import pkg.sub as child` | `child` | Alias refers to the imported child module. |
| `from pkg.sub import f` | `f` | Binds the object resolved at that time; not a live alias to the attribute. |
| `from . import helper` | `helper` | Requires package context; uses relative resolution. |
| `importlib.import_module('pkg.sub')` | Nothing automatically | Returns the child module object; assignment is explicit. |
| `__import__('pkg.sub')` | Nothing automatically | Normally returns the top-level package without a `fromlist`; use `import_module` for ordinary programmatic imports. |

The caller binding and the module cache are different dictionaries. If `import pkg as alias` succeeds, removing `alias` does not unload `pkg`. Changing a variable in the caller does not usually change a module attribute. Functions defined in the module refer to its global namespace, not the importing caller's globals. `from ... import ...` may also resolve a submodule for packages; do not infer that every imported attribute is a module. Avoid wildcard imports because they obscure ownership and public contracts.

### D01 — Observe binding, cache identity and spec metadata

```python
import importlib
import sys
import tempfile
from pathlib import Path

with tempfile.TemporaryDirectory() as tmp:
    root = Path(tmp)
    pkg = root / "c07_bind"
    pkg.mkdir()
    (pkg / "__init__.py").write_text("LABEL = 'package'\n", encoding="utf-8")
    (pkg / "worker.py").write_text(
        "VALUE = 7\ndef read():\n    return VALUE\n", encoding="utf-8"
    )
    sys.path.insert(0, str(root))
    import c07_bind.worker
    from c07_bind.worker import VALUE, read
    child = importlib.import_module(".worker", package="c07_bind")
    assert child is c07_bind.worker is sys.modules["c07_bind.worker"]
    assert __import__("c07_bind.worker") is c07_bind
    assert "worker" not in globals()
    child.VALUE = 9
    assert VALUE == 7 and read() == 9
    spec = child.__spec__
    print("binding:", VALUE, child.VALUE, read())
    print("name:", spec.name, "parent:", spec.parent)
    print("loader:", type(spec.loader).__name__)
    print("package:", c07_bind.__spec__.submodule_search_locations is not None)
    print("origin correct:", Path(spec.origin) == pkg / "worker.py")
```

Observed output (CPython 3.13.5; timing values vary):

```text
binding: 7 9 9
name: c07_bind.worker parent: c07_bind
loader: SourceFileLoader
package: True
origin correct: True
```

`VALUE` in the caller is an integer reference copied at binding time; assigning a different integer to the module attribute does not update that caller binding. The function `read` still looks up `VALUE` in its own module globals, so it returns 9. This is not a deep copy of imported objects; if both names point to one mutable object, mutation can be visible through both. Do not confuse a namespace with a physical copy of every value.

### 4.2 Main execution and relative import context

`__name__` gives the name under which a module executes. In ordinary import it is the fully qualified name; the entry-point module typically executes as `__main__`. `python -m pkg.worker` resolves the package and runs the selected module as `__main__` with package/spec context. Executing a filesystem script directly generally has no importable module spec and relative imports may fail. Loading the same file as `__main__` and by its regular import name can create distinct runtime identities; avoid putting shared singleton state in an entry-point module. Keep `if __name__ == '__main__':` for explicit entry-point behavior, not as a claim that other top-level statements are inert. Module 08 owns detailed CLI/package layout decisions.

## 5. Discovering modules: meta path versus path entries

The **meta path** is consulted after the relevant cache/parent checks. It is not a list of directories. Each meta-path finder receives a name, a package search path (or `None` for a top-level request) and an optional reload target. Returning `None` means it cannot handle this request. Raising an exception generally stops the search. CPython commonly installs `BuiltinImporter`, `FrozenImporter` and `PathFinder`, and environments may add others. Built-in and frozen modules need not be found by searching the filesystem.

```text
sys.meta_path (ordered finder objects)
    ├── builtin finder -> built-in spec if available
    ├── frozen finder  -> frozen spec if available
    └── PathFinder     -> path entries from sys.path or parent.__path__
                            |
                            v
                       sys.path_importer_cache[entry]?
                            | absent
                            v
                       try sys.path_hooks(entry) in order
                            | return path-entry finder or raise ImportError to decline
                            v
                       finder.find_spec(fullname, target)
                            |
                 spec (or namespace portion or no match)
```

A **path-entry finder** handles a particular search location; a `FileFinder` may search a directory for source files, bytecode files and native extensions. The built-in zip importer can handle appropriate modules in zip archives. Ordinary native extension files must be loaded by an appropriate extension loader, not interpreted as Python source. Package child lookup uses the parent package's `__path__`, rather than treating each dotted name as a file directly under all `sys.path` entries. `PathFinder` may accumulate namespace portions and continue looking for a regular package or module; when a regular match is found it can take precedence over accumulated namespace candidates. You should not assume every path entry contributes to every package.

`sys.path` includes locations chosen during interpreter startup (installation, environment, site configuration and invocation mode) plus any intentional runtime adjustments. The empty string represents the current directory in relevant invocations, and current-directory lookup receives special handling. `sys.path_hooks` is a list of callables that recognize path entries; a hook returns a finder or raises `ImportError` to decline. `sys.path_importer_cache` maps path entries to their finders, sometimes `None` when no hook handled an entry. These are interpreter-level mutable structures. Their normal inspection does not require mutating them. Their existence does not mean arbitrary path strings are automatically supported; a suitable finder is necessary.

### D02 — Discover without executing the target; observe parent side effects

```python
import importlib.util
import sys
import tempfile
from pathlib import Path

with tempfile.TemporaryDirectory() as tmp:
    root = Path(tmp)
    pkg = root / "c07_probe"
    pkg.mkdir()
    (pkg / "__init__.py").write_text("print('parent body')\n", encoding="utf-8")
    (pkg / "child.py").write_text("print('child body')\nVALUE = 3\n", encoding="utf-8")
    sys.path.insert(0, str(root))
    top = importlib.util.find_spec("c07_probe")
    assert top is not None and "c07_probe" not in sys.modules
    print("top discovered without module object")
    child = importlib.util.find_spec("c07_probe.child")
    assert child is not None
    assert "c07_probe" in sys.modules and "c07_probe.child" not in sys.modules
    print("child origin:", Path(child.origin).name)
    print("finder types:", [getattr(f, "__name__", type(f).__name__) for f in sys.meta_path])
    print("path hook count:", len(sys.path_hooks))
    print("root finder:", type(sys.path_importer_cache[str(root)]).__name__)
    loaded = importlib.import_module("c07_probe.child")
    assert loaded.VALUE == 3
```

Observed output (CPython 3.13.5; timing values vary):

```text
top discovered without module object
parent body
child origin: child.py
finder types: ['DistutilsMetaFinder', 'BuiltinImporter', 'FrozenImporter', 'PathFinder', '_SixMetaPathImporter']
path hook count: 2
root finder: FileFinder
child body
```

For this standard filesystem fixture, locating the top-level spec did not run that package's body. Looking for the dotted child first loaded its parent, so the parent message appears before the actual child import. Notice the observed additional `DistutilsMetaFinder` and `_SixMetaPathImporter`: `-I` does not disable all system/active-environment site initialization. These are observations of this environment, not required default CPython finders. A run with `-S` as well can provide a simpler baseline. The result is not a general no-side-effects guarantee: custom finders may themselves execute code, and a cached module's spec may be returned rather than searched anew. A missing parent can raise rather than returning `None`. A `find_spec` success proves a loading description exists, not that execution will succeed or that the code is safe.

### 5.1 Namespace packages versus regular packages

A namespace package may gather separate portions that contribute children. A regular package has its own initialization and search locations, and the same import name might resolve to different locations depending on environment and order. Do not infer a package's provenance from one `__file__` attribute; it may be absent or `None`. `spec.submodule_search_locations is not None` is a useful spec-level package indicator. Namespace package search locations can change as paths change, subject to finder behavior.

### D03 — Two portions of one namespace package

```python
import importlib
import sys
import tempfile
from pathlib import Path

with tempfile.TemporaryDirectory() as tmp:
    root = Path(tmp)
    portions = []
    for folder, child, value in [("left", "a", 1), ("right", "b", 2)]:
        base = root / folder
        portion = base / "c07_ns"
        portion.mkdir(parents=True)
        (portion / f"{child}.py").write_text(f"VALUE = {value}\n", encoding="utf-8")
        portions.append(base)
    sys.path[:0] = [str(p) for p in portions]
    package = importlib.import_module("c07_ns")
    a = importlib.import_module("c07_ns.a")
    b = importlib.import_module("c07_ns.b")
    assert (a.VALUE, b.VALUE) == (1, 2)
    assert len(list(package.__path__)) == 2
    print("portion roots:", [Path(p).parent.name for p in package.__path__])
    print("origin:", package.__spec__.origin)
    print("namespace loader:", type(package.__spec__.loader).__name__)
    print("values:", a.VALUE, b.VALUE)
```

Observed output (CPython 3.13.5; timing values vary):

```text
portion roots: ['left', 'right']
origin: None
namespace loader: NamespaceLoader
values: 1 2
```

The package name is shared; the modules `a` and `b` reside under different physical roots. No `__init__.py` was created. The loader representation is an observed CPython detail, not a promise about every implementation. Real namespace packages require coherent packaging policy; do not combine arbitrary directories to fix a missing dependency.

## 6. `ModuleSpec`, loaders and public inspection APIs

PEP 451 introduced a specification object that coordinates import metadata and responsibilities. A spec is conceptually a loading plan, not a proof of successful execution. It may be constructed by a finder, by `importlib.util.spec_from_loader`, or by `spec_from_file_location` for appropriate trusted local sources. The latter does not make loading an arbitrary file safe. Most applications should use ordinary import APIs, not manually reconstruct the complete machinery.

| Spec field | Meaning | Important caveat |
|---|---|---|
| `name` | Fully qualified name | Cache identity is normally keyed by this string, not a resolved file path. |
| `loader` | Loader responsible for the module | A namespace spec may have no loader at discovery; later machinery may provide a namespace loader. |
| `origin` | Source description | May be `built-in`, `frozen`, a path, or `None`; may be loader-defined. |
| `submodule_search_locations` | Search locations for children | `None` indicates non-package; even an empty sequence can indicate a package. |
| `parent` | Parent context derived from the spec | For a package, the package name itself is the parent context for relative imports. |
| `cached` | Associated bytecode-cache location where applicable | A path does not prove a cache exists or is valid. |
| `has_location` | Whether location metadata is meaningful | Not a filesystem existence or integrity guarantee. |
| `loader_state` | Loader-specific data | Not a portable contract; do not assume a particular structure. |

A module commonly has `__name__`, `__spec__`, `__loader__`, `__package__`, possibly `__file__` and `__cached__`, and `__path__` if it is a package. Attributes on the module and spec are not automatically synchronized if someone mutates them. Prefer `__spec__` metadata for diagnostics and treat missing values explicitly, including `__main__` and manually constructed modules.

### 6.1 APIs and contracts

| API | Inputs and return | Failure/limitation |
|---|---|---|
| `importlib.import_module(name, package=None)` | Absolute name, or relative name plus package anchor; returns requested module | `ModuleNotFoundError`, `ImportError`, or exceptions from loader/module; no automatic caller binding. |
| `importlib.util.find_spec(name, package=None)` | Returns spec or `None` when not found | Can import parents, raise for missing parent or invalid existing spec; custom hooks may have effects. |
| `importlib.util.module_from_spec(spec)` | Creates module using loader creation protocol and default initialization | Does not itself perform ordinary cache insertion or call `exec_module`; custom `create_module` can have effects. |
| `loader.create_module(spec)` | Returns module or `None` requesting default construction | Implementations may fail; ordinary modern loaders with `exec_module` need creation protocol. |
| `loader.exec_module(module)` | Initializes supplied module; return value not used by normal import | Exceptions propagate; manual invocation does not automatically provide normal cache/locking/failure policy. |
| `importlib.machinery.PathFinder.find_spec(fullname, path=None, target=None)` | Searches path-based finder layer | Not equivalent to full import; bypasses other meta-path finders and normal cache/parent handling. |
| `importlib.invalidate_caches()` | Requests finder cache invalidation | Does not reload modules or purge all runtime and disk caches. |
| `importlib.reload(module)` | Re-executes a previously imported module via the relevant loader | Not a fresh process, not transactional, not thread-safe; may fail or leave old references. |

The modern API uses `find_spec`, `create_module`, `exec_module`. PEP 451 replaced older discovery conventions; legacy finder `find_module`/`find_loader` support was removed in 3.12, and legacy loader `load_module` is deprecated in the 3.13 series. Do not use those methods for new designs. Do not rely on undocumented `_bootstrap` internals as application interfaces. For version-specific behavior use the actual interpreter and its documentation; later implementations may change internal paths and locks.

### 6.2 Code execution: from source to module namespace

A typical source-file loader obtains a code object (possibly from a valid `.pyc` cache, otherwise by compiling source) and evaluates it in the module namespace. Assignment creates module globals; function and class definitions create objects during the body execution; the bodies of ordinary functions run only when called. Decorator expressions, defaults, class body statements and other top-level expressions can run during import. If a module imports dependencies, those imports run before the module resumes, subject to caching and loader behavior. Extension loaders and frozen loaders use different mechanisms. This connects File 01's compilation pipeline and File 03's evaluation contexts to the import system; not every loader compiles a `.py` source file.

## 7. `sys.modules`: identity, initial loading and failure

`sys.modules` is an interpreter-level dictionary of module-name entries. It is not the set of names in the caller, an installed-package database, or a list of import paths. Normal repeated imports usually reuse a fully initialized module object, so top-level initialization does not rerun. Different names can load different objects even from the same file; object identity matters. A module's globals and cached objects can remain reachable for the lifetime of the interpreter. Separate processes have separate module caches. Later lessons distinguish subinterpreter state and shared process resources.

### D04 — Cache before execution and partial failure cleanup

```python
import importlib
import sys
import tempfile
from pathlib import Path

with tempfile.TemporaryDirectory() as tmp:
    root = Path(tmp)
    (root / "c07_dep.py").write_text("print('dependency initialized')\nVALUE = 4\n", encoding="utf-8")
    (root / "c07_ok.py").write_text(
        "import sys\nimport c07_dep\n"
        "print('already cached:', __name__ in sys.modules)\n"
        "VALUE = c07_dep.VALUE + 1\n", encoding="utf-8"
    )
    (root / "c07_fail.py").write_text(
        "import c07_dep\nprint('failing body')\nraise RuntimeError('synthetic startup failure')\n",
        encoding="utf-8"
    )
    sys.path.insert(0, str(root))
    # Fail first: its successfully imported dependency must survive.
    try:
        importlib.import_module("c07_fail")
    except RuntimeError as exc:
        print(type(exc).__name__, str(exc))
    else:
        raise AssertionError("expected startup failure")
    assert "c07_fail" not in sys.modules and "c07_dep" in sys.modules
    print("cache after failure:", "c07_fail" in sys.modules, "c07_dep" in sys.modules)
    a = importlib.import_module("c07_ok")
    b = importlib.import_module("c07_ok")
    assert a is b is sys.modules["c07_ok"] and a.VALUE == 5
    print("same module:", a is b, "value:", a.VALUE)
```

Observed output (CPython 3.13.5; timing values vary):

```text
dependency initialized
failing body
RuntimeError synthetic startup failure
cache after failure: False True
already cached: True
same module: True value: 5
```

Trace the failure: dependency loads successfully, failing module raises, only its initial-load cache entry is removed. The dependency object remains initialized. When the healthy module imports it later, its initialization message does not repeat. Importing the healthy module again returns the same object without re-running the healthy body. The experiment does not prove that all side effects can be rolled back; a file write, registry mutation or network request would not be undone automatically. This is a strong reason to keep imports cheap and deterministic.

A missing entry and an entry mapped to `None` are distinct: the former permits search, the latter blocks import for that name. Deleting entries manually can lead to duplicate modules and stale references; even a successful re-import may coexist with old objects held by clients. Never clear all of `sys.modules` or replace it in a running application. For debugging, prefer new interpreter processes rather than destructive cache surgery. The use of import locks in CPython reduces certain concurrent initialization races; it does not make arbitrary module globals thread-safe or circular dependencies harmless. Do not build synchronization around private initialization flags.

### 7.1 Think about state transitions

```text
absent -> spec located -> object created -> initializing (cached)
                                      -> initialized (cached) -> cache-hit reuse
                                      -> execution failure -> absent (failing entry)
```

A cache entry may be visible during initialization; not all expected symbols exist yet. The import machinery also arranges parent-child bindings, usually after successful child loading. The caller receives the object only after its own import operation succeeds, except for circular/concurrent cases where partial state may be exposed. State transitions do not make import a database transaction: previously successful side effects are outside its rollback scope.

## 8. Circular dependencies and partial initialization

A cycle exists when `A` needs `B` and `B` needs `A` (directly or indirectly). Cycles are not universally invalid: a module may refer to another module only after both have finished loading. The fragile case is when a module needs a name that has not yet been initialized. Reordering statements or replacing `from a import X` with `import a` may defer access, but does not resolve the underlying architecture if initialization still depends on an unfinished object.

### D05 — Reproduce a cycle and remove the dependency

```python
import importlib
import sys
import tempfile
from pathlib import Path

with tempfile.TemporaryDirectory() as tmp:
    root = Path(tmp)
    fixtures = {
        "c07_bad_a": "from c07_bad_b import B\nA = 1\n",
        "c07_bad_b": "from c07_bad_a import A\nB = A + 1\n",
        "c07_contract": "BASE = 1\n",
        "c07_good_b": "from c07_contract import BASE\nB = BASE + 1\n",
        "c07_good_a": "from c07_contract import BASE\nfrom c07_good_b import B\nA = BASE\nTOTAL = A + B\n",
    }
    for name, body in fixtures.items():
        (root / f"{name}.py").write_text(body, encoding="utf-8")
    sys.path.insert(0, str(root))
    try:
        importlib.import_module("c07_bad_a")
    except ImportError as exc:
        print("failure:", type(exc).__name__)
        print("partial initialization mentioned:", "partially initialized" in str(exc))
    else:
        raise AssertionError("cycle should fail")
    assert "c07_bad_a" not in sys.modules and "c07_bad_b" not in sys.modules
    fixed = importlib.import_module("c07_good_a")
    assert fixed.TOTAL == 3
    print("fixed total:", fixed.TOTAL)
```

Observed output (CPython 3.13.5; timing values vary):

```text
failure: ImportError
partial initialization mentioned: True
fixed total: 3
```

Trace: `bad_a` is inserted first. It imports `bad_b`; that object is inserted next. `bad_b` tries to bind `A` from the still-incomplete `bad_a`; the assignment `A = 1` has not happened. The exception propagates out of both initializations, so both failing entries are absent afterward. The exact error message is an observation, not a contract. The corrected design uses a neutral contract module; it is deliberately run under new fixture names, not by editing live modules.

```text
Before:  bad_a -> bad_b -> bad_a   (cycle during initialization)
After:   good_a -> good_b -> contract
            |-------------------> contract
```

Engineering approaches, in order of preference: separate common contracts, invert dependencies through interfaces or constructor injection, move orchestration to a composition root, reduce import-time work, or use a local import if a clear lazy-loading requirement warrants it. `typing.TYPE_CHECKING` may eliminate some type-only import dependencies, but annotations may be inspected at runtime and a type-only import cannot satisfy an actual runtime call. Test runtime annotation access if relevant. Avoid hiding a cycle with broad exception handlers or ad hoc `sys.path` changes.

## 9. Discovery caches, `.pyc` and invalidation

Three different kinds of cache address different costs:

| Cache | What it stores | What invalidation can and cannot do |
|---|---|---|
| `sys.modules` | Module objects by name | A normal cache hit avoids reinitializing the module. Finder invalidation does not remove these objects. |
| `sys.path_importer_cache` and finder-local state | Path-entry finder objects and discovery metadata | `invalidate_caches()` asks participating finders to refresh state; CPython's path finder also handles cached negative/relative entries. It does not execute modules again. |
| `.pyc` on disk | Serialized compiled code and validation metadata | A valid cache can avoid compilation; import still executes module code on a fresh load. It is release-sensitive and not native machine code. |

CPython's filesystem finder caches directory information and may use directory modification times to decide when to refresh. A new file created quickly after a failed search can encounter filesystem timestamp granularity issues. `importlib.invalidate_caches()` is the public method for telling participating finders about newly created or installed modules. Custom finders may implement different cache strategies. Do not deliberately manufacture a filesystem race in production; test eventual discovery after explicit invalidation. A `.pyc` header may use timestamp/size or hash validation (see File 01); editing a same-size source rapidly can leave a timestamp cache appearing valid. In our reload demonstration, `-B` and a new temp directory avoid that confounder. Deleting `__pycache__` cannot remove in-memory references or correct broken import architecture.

### D06 — Refresh discovery, not loaded objects

```python
import importlib
import importlib.util
import sys
import tempfile
from pathlib import Path

with tempfile.TemporaryDirectory() as tmp:
    root = Path(tmp)
    sys.path.insert(0, str(root))
    assert importlib.util.find_spec("c07_new") is None
    finder = sys.path_importer_cache[str(root)]
    print("cached finder:", type(finder).__name__)
    path = root / "c07_new.py"
    path.write_text("VALUE = 1\n", encoding="utf-8")
    importlib.invalidate_caches()
    module = importlib.import_module("c07_new")
    assert module.VALUE == 1
    path.write_text("VALUE = 200\n", encoding="utf-8")
    importlib.invalidate_caches()
    assert importlib.import_module("c07_new") is module
    assert module.VALUE == 1
    print("same loaded value:", module.VALUE)
    # With a fresh process or explicit reload (next section), code can run again.
```

Observed output (CPython 3.13.5; timing values vary):

```text
cached finder: FileFinder
same loaded value: 1
```

The missing-name lookup populated finder state. After creation and invalidation, discovery worked. Updating source and invalidating discovery did not update the loaded module. We do not assert that discovery must fail before invalidation: some filesystems refresh immediately. The guarantee exercised here is the intended explicit workflow rather than a timing-dependent stale-cache bug.

## 10. Reloading and the lifetime of external references

`importlib.reload` is an interactive development tool when its limitations are acceptable. It ordinarily retains the module object/dictionary and re-executes initialization code; functions/classes defined again are new objects. Names not redefined may persist. Other modules holding old references do not automatically acquire new objects. Existing instances may still use their old class and old methods. Native extension initialization has additional constraints; some modules cannot safely be reloaded. Reload is not thread-safe and is not an atomic upgrade or rollback mechanism. Even a failed reload leaves a cache entry and can leave partially updated state. For production upgrades, start a clean process or deploy a replacement worker with tested configuration and explicit state migration.

### D07 — Reload preserves stale bindings and can preserve old names

```python
import importlib
import sys
import tempfile
from pathlib import Path

with tempfile.TemporaryDirectory() as tmp:
    root = Path(tmp)
    path = root / "c07_reload.py"
    path.write_text(
        "OLD = 'retained'\ndef label():\n    return 'v1'\n"
        "class Worker:\n    def version(self):\n        return 'v1'\n", encoding="utf-8"
    )
    sys.path.insert(0, str(root))
    import c07_reload
    from c07_reload import label
    old_instance = c07_reload.Worker()
    path.write_text(
        "def label():\n    return 'version-two'\n"
        "class Worker:\n    def version(self):\n        return 'version-two'\n", encoding="utf-8"
    )
    importlib.invalidate_caches()
    refreshed = importlib.reload(c07_reload)
    assert refreshed is c07_reload
    assert label() == "v1" and refreshed.label() == "version-two"
    assert old_instance.version() == "v1" and not isinstance(old_instance, refreshed.Worker)
    assert refreshed.OLD == "retained"
    print("old/new function:", label(), refreshed.label())
    print("old/new class:", old_instance.version(), refreshed.Worker().version())
    print("old instance matches new class:", isinstance(old_instance, refreshed.Worker))
    print("removed name remains:", refreshed.OLD)
    path.write_text("STAGE = 'modified'\nraise RuntimeError('reload failed')\n", encoding="utf-8")
    try:
        importlib.reload(refreshed)
    except RuntimeError:
        assert sys.modules["c07_reload"] is refreshed
        assert refreshed.STAGE == "modified"
        print("failed reload retained object and partial change")
    else:
        raise AssertionError("expected reload failure")
```

Observed output (CPython 3.13.5; timing values vary):

```text
old/new function: v1 version-two
old/new class: v1 version-two
old instance matches new class: False
removed name remains: retained
failed reload retained object and partial change
```

Run with `-B` as instructed. The old `label` function returns a literal, so its output stays old even though its global dictionary belongs to the retained module. An old function that reads a global may see a new value; do not assume all old functions behave exactly as before. The old instance retains its original class. The retained `OLD` name and failed-reload `STAGE` demonstrate why reload is unsuitable as a generic reset. The new version is not a transaction over references, instances, resources or dependencies. Repeat the experiment in a new process with only the new source to distinguish a clean start from reload.

## 11. Custom finders and loaders — controlled specialist extension

A custom finder can provide modules backed by an alternative representation (e.g., trusted embedded resources in a packaged tool). A custom loader decides initialization. This is a specialized mechanism, not a default plugin design. Ordinary applications should prefer ordinary package installation, explicit registries, dependency injection, and standardized entry-point metadata. A hook modifies the interpreter's import machinery; it may affect dependencies, startup, performance, debugging and security. Only implement one if a documented requirement cannot be met more simply.

### 11.1 Contracts

`importlib.abc.MetaPathFinder.find_spec(fullname, path=None, target=None)` receives the complete requested name; return a `ModuleSpec` or `None`. `target` can refer to the existing module during reload. `importlib.abc.Loader.create_module(spec)` can return `None` for standard construction; `exec_module(module)` populates the supplied namespace. If execution raises, the ordinary machinery manages the initial import failure. A path-entry hook, in contrast, receives a location and constructs a `PathEntryFinder`; that finder is consulted by `PathFinder` for names in the location. For a concrete lesson use a single synthetic name, not a generic network, filesystem or database importer.

### D08 — Observe protocol callbacks for one synthetic module

```python
import importlib
import importlib.abc
import importlib.util
import sys

NAME = "c07_embedded_fixture"
EVENTS = []

class FixtureLoader(importlib.abc.Loader):
    def create_module(self, spec):
        EVENTS.append(("create", spec.name in sys.modules))
        return None

    def exec_module(self, module):
        EVENTS.append(("execute", sys.modules.get(NAME) is module))
        module.VALUE = 42

class FixtureFinder(importlib.abc.MetaPathFinder):
    def find_spec(self, fullname, path=None, target=None):
        if fullname != NAME:
            return None
        EVENTS.append(("find", target is not None))
        return importlib.util.spec_from_loader(fullname, FixtureLoader(), origin="embedded-fixture")

assert NAME not in sys.modules
finder = FixtureFinder()
sys.meta_path.insert(0, finder)
try:
    module = importlib.import_module(NAME)
    assert module.VALUE == 42 and module.__spec__.origin == "embedded-fixture"
    assert importlib.import_module(NAME) is module
    assert EVENTS == [("find", False), ("create", False), ("execute", True)]
    print("events:", EVENTS)
    print("origin:", module.__spec__.origin)
finally:
    sys.meta_path.remove(finder)
    # Remove only the synthetic name owned by this disposable experiment.
    sys.modules.pop(NAME, None)
assert finder not in sys.meta_path and NAME not in sys.modules
print("hook removed")
```

Observed output (CPython 3.13.5; timing values vary):

```text
events: [('find', False), ('create', False), ('execute', True)]
origin: embedded-fixture
hook removed
```

The finder only handles one exact fixture name and declines all others. No arbitrary source compilation, network fetching, dynamic code evaluation or external plugin loading occurs. `create_module` observes no existing entry; `exec_module` observes the already-cached module. The second import does not invoke the hook for this name because of the cache. The hook is restored in `finally`, including on failure. This cleanup is acceptable only for a private throwaway experiment; removing a module entry is not a general unload operation and existing references remain. Never install this hook in a live service or use it to intercept real module names. Notice how the spec can have a non-file origin; a string alone is not a security guarantee.

### 11.2 Reading CPython source without depending on internals

In a trusted source checkout corresponding to your interpreter release, investigate `Lib/importlib/_bootstrap.py` and `Lib/importlib/_bootstrap_external.py`. CPython uses frozen bootstrap machinery during startup; source text describes the implementation, while the running build may use frozen code and distributor changes. Use tagged release sources for investigation, not internal imports for application logic. Inspect the installed stdlib source where available; distinguish it from an upstream tag. For CPython 3.13.5 the useful reading targets are:

| Source symbol | Question to answer |
|---|---|
| `_find_and_load` | When can a fully initialized cache entry avoid normal loading? What happens for `None`? |
| `_find_and_load_unlocked` | Where does parent loading happen and where is the child bound on its parent? |
| `_find_spec` | How is meta-path order followed? How does a declined finder differ from a raised exception? |
| `module_from_spec` / `_load_unlocked` | Where is a module created, cached and executed? What happens if execution raises? |
| `PathFinder` | How are path-entry finder lookup and caching coordinated? |
| `FileFinder` | What directory metadata is cached and how can invalidation trigger refresh? |

Draw your own call graph. Compare D04 and D08 with the relevant source functions. Record which parts you actually inspected and which are assumptions. Private function names, internal flags and locking details may change even when public behavior does not. Avoid directly calling these internal functions or testing exact line numbers. Do not try to patch frozen bootstrap code.

## 12. Import-system security, shadowing and trusted plugins

### 12.1 Why a wrong origin matters

When the interpreter starts with a directory writable by an untrusted party ahead of a trusted package location, a same-named module can be selected. Its top-level code executes with application permissions. Accidental shadowing can also happen when a project file is named like a standard library or dependency module. `sys.path` order matters for path-based matches, but a cached module or an earlier meta-path finder can win without consulting that order. A package may also use multiple search locations. Never assume shadowing can be diagnosed from one filename or fixed by inserting a path at index zero.

### D09 — Safe shadowing demonstration with a made-up module

```python
import importlib
import importlib.util
import sys
import tempfile
from pathlib import Path

with tempfile.TemporaryDirectory() as tmp:
    root = Path(tmp)
    expected = root / "expected"
    other = root / "other"
    for directory, value in [(expected, "approved-fixture"), (other, "other-fixture")]:
        directory.mkdir()
        (directory / "c07_choice.py").write_text(f"LABEL = {value!r}\n", encoding="utf-8")
    sys.path[:0] = [str(other), str(expected)]
    spec = importlib.util.find_spec("c07_choice")
    assert Path(spec.origin).parent == other
    print("first discovered:", Path(spec.origin).parent.name)
    # These are both harmless owned fixtures, not a real dependency.
    selected = importlib.import_module("c07_choice")
    sys.path[:2] = [str(expected), str(other)]
    importlib.invalidate_caches()
    assert importlib.import_module("c07_choice") is selected
    print("cached selection:", selected.LABEL)
    # PathFinder directly examines the controlled search list, unlike normal import.
    candidate = importlib.machinery.PathFinder.find_spec("c07_choice", [str(expected)])
    assert Path(candidate.origin).parent == expected
    print("explicit path candidate:", Path(candidate.origin).parent.name)
```

Observed output (CPython 3.13.5; timing values vary):

```text
first discovered: other
cached selection: other-fixture
explicit path candidate: expected
```

The search order selected the other harmless fixture, and later reordering did not replace the cached object. An explicit path-finder probe identified a possible source under the expected root, not the module normal import would necessarily use. Do not implement a production shadowing check by comparing only `spec.origin`: a malicious finder can lie, files may change between discovery and execution, symlinks and filesystem permissions matter, and dependency code can execute other imports. The laboratory diagnostic is useful only inside a controlled trusted environment.

### 12.2 Production controls

| Risk | Engineering response |
|---|---|
| Untrusted path or current-directory shadowing | Launch from controlled directories, use trusted installation paths and least privilege; evaluate `-P` (safe path) or `-I` in a compatible deployment. Neither is a sandbox. |
| Unexpected environment or `PYTHONPATH` | Record interpreter identity and relevant redacted path entries; use clean environments, tested lockfiles and deployment configuration. Do not dump credentials or entire environment variables. |
| Untrusted distribution or plugin | Vet provenance, dependencies, version and artifact integrity before execution; restrict install sources. Use trusted, reviewed plugins only. |
| Arbitrary module names selected from API/user input | Map validated operation IDs to a small approved registry; do not pass user strings directly to `import_module`. |
| Import-time effects | Move model loads, I/O, migrations and network setup into explicit lifecycle functions. Make resource ownership and errors visible. |
| Hook tampering or dynamic discovery | Inspect trusted configuration, avoid global hooks unless required; do not treat audit hooks or finder checks as isolation. |
| Native extension failures | Verify interpreter, ABI, OS and architecture against the packaging support matrix; successful discovery does not ensure load success. |

Standardized plugin entry points use `importlib.metadata.entry_points(group=...)` to discover metadata advertised by installed distributions. Discovery and loading are separate: `EntryPoint.load()` resolves a target and may import/execute its module. Discovery can have custom finder effects too. Do not load all installed plugins automatically. Use an allowlisted distribution and operation identity, version policy, duplicate-ID rejection and explicit contracts from Modules 16, 22 and 26.11. A `callable` test or signature check is not a security or behavioral proof. Verify semantics with independent tests. If executing untrusted code is a genuine product requirement, the security architecture belongs outside this lesson; simple subprocesses or import hooks are not sufficient isolation.

## 13. Systematic import debugging and performance reasoning

### 13.1 Locate the failing stage before changing anything

| Symptom | Likely stage | Evidence and next action |
|---|---|---|
| `ModuleNotFoundError` naming the requested module | Discovery, missing parent, or halted cache lookup | Confirm exact name, interpreter, package context and trusted search paths. Inspect `exc.name` and traceback; the error may also originate inside custom code. |
| `ModuleNotFoundError` naming another dependency | Often module body or loader | Follow the traceback to the dependency import; distinguish an internal missing dependency from an absent target. |
| `ImportError: cannot import name ...` | Binding/initialization, incompatible public API or cycle | Inspect the actual module origin, version and dependency graph; reproduce in a clean process. |
| `SyntaxError` on import | Source parsing or compilation | Read source location and actual interpreter version; use a trusted compile check. |
| `OSError`, `ImportError` or DLL loading failure | May be native loader or dependency initialization | Inspect the loader, platform and ABI; consult packaging requirements rather than reinstalling randomly. |
| Arbitrary exception, e.g. `ValueError` | Module body or loader execution | Follow the deepest relevant traceback frame and reproduce with a synthetic fixture. |
| Missing new module after file creation | Discovery cache or wrong location | Confirm the correct parent/path and invalidate finder caches; use a fresh process. |
| Stale values after edit | Loaded module cache, external reference or valid stale bytecode | Identify the exact object and interpreter; compare against a clean process. |
| Duplicate registration | Multiple names, reload or import-time registry effects | Compare qualified names and identities; move registration to a composition root. |

Use narrow exception handling. In particular, never interpret every `ModuleNotFoundError` as permission to silently disable an optional dependency: if a required transitive dependency is missing, that is a broken environment. `exc.name` is useful evidence but not an infallible classifier (a module can raise the exception manually). Capture a redacted traceback in the trusted environment and classify using context. Do not catch `BaseException` in application-level plugin handling merely to make startup appear successful. Keyboard interruption and process exit deserve separate treatment.

A reproducible workflow:

1. Record the exact interpreter, launch mode, installed version policy and sanitized failing command; avoid changing the environment yet.
2. Reproduce the failure in an authorized clean environment using the same trusted artifacts. If only one worker fails, compare its runtime and configuration to a healthy worker.
3. Check the requested qualified name and relevant parent packages. Inspect the expected distribution metadata without conflating distributions with module objects.
4. For a trusted target, examine the spec or already loaded module's spec, origin, loader and package paths. A spec check may run parent initialization; do not use it on untrusted packages.
5. Identify discovery, compilation, execution, binding or stale-reference stage. Trace the actual import chain, distinguishing nested errors.
6. Make the smallest correction consistent with the package architecture. Add a negative regression test. Run it in a fresh process, not merely in the notebook where the import previously failed.
7. Record what changed, the verified runtime and residual risks. Re-run startup and application-level tests.

### 13.2 Costs and resource trade-offs

Let M be the number of meta-path finders visited, P the number of path entries visited by the standard path finder, and H the number of hooks tried per uncached path. In a deliberately simplified worst-case traversal model, there can be M meta-finder visits and up to P × H path-hook attempts if all relevant entries are uncached and all hooks decline. For M=3, P=12 and H=2, that gives up to 3 meta-finder visits and 24 hook attempts, plus finder-specific lookup work. It is **not** a bound on elapsed time or the whole import graph: parent/dependency imports, filesystem and native loading, code execution, lock contention and arbitrary custom callbacks add work. Cache hits often require much less discovery work. A dictionary lookup is typically efficient, not a guarantee of constant end-to-end import time.

A conceptual cold-start budget is `T_discovery + T_read/compile + T_create/execute + T_dependencies + other overhead`. Avoid double-counting nested dependencies when timing. If discovery takes 4 ms and own module work takes 8 ms plus 38 ms of distinct dependencies, the illustrative total is 50 ms. Removing a 2 ms discovery cost can improve the whole budget by at most 4% under those assumptions. Moving 30 ms of optional initialization to first request reduces startup but may add 30 ms to first-request latency; it has not made the work free. If 40 workers each retain a private 8 MiB of initialized state, the illustrative sum is 320 MiB; actual physical memory sharing, allocation and RSS/PSS measurements differ. Module-cache entries themselves are not the only cost: reachable module globals, class objects and native resources matter.

`python -X importtime -c "import math"` is a safe standard-library demonstration of import-time profiling on CPython. It prints import timing diagnostics to standard error; the self and cumulative columns are in microseconds. The cumulative value includes nested imports; do not sum cumulative times across rows. Run only a fixed trusted target, e.g. `python -I -B -X importtime -c "import math"`. The profiling output varies and profiling can perturb the workload; concurrent import timing output may be unreliable. `python -I -B -v -c "import math"` can also show initialization details, and `-vv` gives more path-search detail; use these only for trusted targets and redact paths from logs. Do not use a warmed repeated import to estimate fresh startup. For comparable cold-process experiments, repeat the same command in new processes under controlled conditions; OS filesystem caches and process startup are still confounders. Module 21 owns full benchmarking methodology; Module 27.08 owns broader environment reporting.

### D10 — Separate fresh-process initialization from cache-hit timing

```python
import statistics
import subprocess
import sys
import tempfile
from pathlib import Path

# Fixed synthetic source, fixed command, no shell, no user input.
PROGRAM = '''
import importlib, sys, time
sys.path.insert(0, sys.argv[1])
start = time.perf_counter_ns()
first = importlib.import_module("c07_measure")
cold = time.perf_counter_ns() - start
start = time.perf_counter_ns()
for _ in range(1000):
    again = importlib.import_module("c07_measure")
warm = time.perf_counter_ns() - start
assert again is first and first.VALUE == 10
print(cold, warm)
'''
with tempfile.TemporaryDirectory() as tmp:
    Path(tmp, "c07_measure.py").write_text("VALUE = sum(range(5))\n", encoding="utf-8")
    samples = []
    flags = ["-I", "-B"]
    if sys.flags.no_site:
        flags.append("-S")
    for _ in range(5):
        result = subprocess.run(
            [sys.executable, *flags, "-c", PROGRAM, tmp],
            capture_output=True, text=True, check=True, timeout=10
        )
        samples.append(tuple(map(int, result.stdout.split())))
    assert len(samples) == 5 and all(c >= 0 and w >= 0 for c, w in samples)
    print("raw (first ns, 1000 repeated ns):", samples)
    print("median first ns:", statistics.median(c for c, _ in samples))
    print("median repeated ns/call:", statistics.median(w for _, w in samples) / 1000)
```

Observed output (CPython 3.13.5; timing values vary):

```text
raw (first ns, 1000 repeated ns): [(307742, 343476), (429082, 728016), (434199, 315261), (223538, 318205), (306041, 392749)]
median first ns: 307742
median repeated ns/call: 343.476
```

The child process inherits the experiment's choice of whether to skip site initialization via explicit flags. The timer starts inside each child process, after importing the measurement libraries and inserting its fixture path. It excludes process launch from the first-import measurement, but includes the fixture's discovery, compilation and execution. The repeated phase includes loop and call overhead. No bytecode caches were written, but the OS may cache file contents. These raw measurements are a local illustration, not a guaranteed speedup or a performance acceptance threshold. Do not compare a single cold observation with an average warm call without explaining that they represent different work. Test semantic correctness separately, retain all samples and report runtime/build context.

## 14. Guided laboratory — Trusted local plugin startup diagnosis

### 14.1 Problem and contract

A synthetic AI task runner selects one of a few reviewed preprocessing plugins. Its maintainers need to distinguish absent plugins, missing transitive dependencies, wrong resolved origins and successful initialization. Build a small diagnostic for a **closed, trusted, single-threaded local test fixture**. This is not a production plugin sandbox, not an automatic discovery service, and not a recommendation to accept arbitrary filenames or modules. Use only fixed logical operation IDs defined by the developer. No internet, no subprocess inside the lab, no environment secrets, no real model loading. CPython 3.13; standard library; local filesystem; run as a scratch script in a fresh process with `-I -B`. The lab's root is created by its own tests, never supplied by an untrusted caller.

Design:

```text
logical key -> explicit fixed registry -> expected module name
                  | unknown -> reject, no discovery
                  v
             find_spec(name)
                  | absent -> target missing
                  v
             compare resolved origin with owned fixture
                  | unexpected -> reject before importing target
                  v
             import_module(name)
                  | dependency/loader failure -> preserve exception
                  v
             check declared interface + run behavior test
```

Precondition: default trusted import machinery and only owned fixture paths, no concurrent path or file mutation. The origin comparison is a diagnostic assertion about this test environment, not an integrity or security mechanism. Real plugin selection should use vetted installed artifacts and ordinary explicit registration; origin checks alone cannot prevent malicious custom finders or dependency effects. The expected origin is a resolved exact file, not a loose string prefix. Normal import may return a cached module, so the spec may describe an existing object rather than a fresh search. The contract intentionally rejects unknown IDs before lookup, rejects missing specs, rejects unexpected origins, and lets actual initialization errors propagate. It does not retry or swallow errors. The expected interface is a callable `transform` returning the input plus one for the good fixture; behavior is tested separately. A callable attribute may have dynamic behavior, so only trusted fixture objects are inspected.

### 14.2 Implement and verify

Save the following complete program as `import_lab.py` in your scratch workspace. Predict each test result before running. Use `python -I -B import_lab.py`. All fixture files are generated by the tests. They are not new curriculum files.

```python
import importlib
import importlib.util
import sys
import tempfile
import unittest
from pathlib import Path
from unittest.mock import patch

REGISTRY = {
    "normalize": "c07_lab_normalize",
    "broken": "c07_lab_broken",
    "missing": "c07_lab_missing",
    "invalid": "c07_lab_invalid",
    "syntax": "c07_lab_syntax",
}

class OriginMismatch(ImportError):
    pass

def load_fixture(key, root):
    if type(key) is not str or key not in REGISTRY:
        raise ValueError("unknown fixture key")
    name = REGISTRY[key]
    expected = (root / f"{name}.py").resolve()
    spec = importlib.util.find_spec(name)
    if spec is None:
        raise ModuleNotFoundError("fixture not found", name=name)
    if spec.origin is None or Path(spec.origin).resolve() != expected:
        raise OriginMismatch("unexpected fixture origin", name=name)
    module = importlib.import_module(name)
    # A second diagnostic check, not a security boundary or rollback.
    if module.__spec__ is None or module.__spec__.origin is None:
        raise OriginMismatch("missing loaded origin", name=name)
    if Path(module.__spec__.origin).resolve() != expected:
        raise OriginMismatch("unexpected loaded origin", name=name)
    if not callable(getattr(module, "transform", None)):
        raise TypeError("fixture must provide callable transform")
    return module

class ImportLabTests(unittest.TestCase):
    def setUp(self):
        temp = tempfile.TemporaryDirectory()
        self.addCleanup(temp.cleanup)
        self.root = Path(temp.name).resolve()
        self.saved_path = sys.path[:]
        self.assertTrue(all(name not in sys.modules for name in REGISTRY.values()))
        self.addCleanup(self.restore_import_state)
        sys.path.insert(0, str(self.root))
        bodies = {
            "c07_lab_normalize": "def transform(x):\n    return x + 1\n",
            "c07_lab_broken": "import c07_lab_absent_dependency\n",
            "c07_lab_invalid": "transform = 7\n",
            "c07_lab_syntax": "def transform(:\n    pass\n",
        }
        for name, text in bodies.items():
            (self.root / f"{name}.py").write_text(text, encoding="utf-8")
        importlib.invalidate_caches()

    def restore_import_state(self):
        sys.path[:] = self.saved_path
        # Only remove names and paths owned by this disposable lab.
        for name in REGISTRY.values():
            sys.modules.pop(name, None)
        for path in (self.root, self.root / "other"):
            sys.path_importer_cache.pop(str(path), None)
        importlib.invalidate_caches()

    def test_good_and_cached(self):
        a = load_fixture("normalize", self.root)
        b = load_fixture("normalize", self.root)
        self.assertIs(a, b)
        for source, expected in [(0, 1), (-1, 0), (7, 8)]:
            with self.subTest(source=source):
                self.assertEqual(a.transform(source), expected)

    def test_unknown_rejected(self):
        with patch("importlib.util.find_spec") as lookup:
            for key in ("not-approved", "os", "", None, []):
                with self.subTest(key=key), self.assertRaises(ValueError):
                    load_fixture(key, self.root)
            lookup.assert_not_called()
        self.assertNotIn("c07_lab_normalize", sys.modules)

    def test_missing_target(self):
        with self.assertRaises(ModuleNotFoundError) as error:
            load_fixture("missing", self.root)
        self.assertEqual(error.exception.name, "c07_lab_missing")

    def test_missing_dependency(self):
        with self.assertRaises(ModuleNotFoundError) as error:
            load_fixture("broken", self.root)
        self.assertEqual(error.exception.name, "c07_lab_absent_dependency")
        self.assertNotIn("c07_lab_broken", sys.modules)

    def test_wrong_origin_before_execution(self):
        other = self.root / "other"
        other.mkdir()
        (other / "c07_lab_normalize.py").write_text(
            "raise AssertionError('wrong fixture executed')\n", encoding="utf-8"
        )
        sys.path.insert(0, str(other))
        importlib.invalidate_caches()
        with self.assertRaises(OriginMismatch):
            load_fixture("normalize", self.root)
        self.assertNotIn("c07_lab_normalize", sys.modules)

    def test_invalid_interface_and_syntax(self):
        with self.assertRaises(TypeError):
            load_fixture("invalid", self.root)
        # Import succeeded; application contract validation subsequently failed.
        self.assertIn("c07_lab_invalid", sys.modules)
        with self.assertRaises(SyntaxError):
            load_fixture("syntax", self.root)
        self.assertNotIn("c07_lab_syntax", sys.modules)

if __name__ == "__main__":
    unittest.main(verbosity=2)
```

Observed output (CPython 3.13.5; timing values vary):

```text
test_good_and_cached (__main__.ImportLabTests.test_good_and_cached) ... ok
test_invalid_interface_and_syntax (__main__.ImportLabTests.test_invalid_interface_and_syntax) ... ok
test_missing_dependency (__main__.ImportLabTests.test_missing_dependency) ... ok
test_missing_target (__main__.ImportLabTests.test_missing_target) ... ok
test_unknown_rejected (__main__.ImportLabTests.test_unknown_rejected) ... ok
test_wrong_origin_before_execution (__main__.ImportLabTests.test_wrong_origin_before_execution) ... ok

----------------------------------------------------------------------
Ran 6 tests in 0.016s

OK
```

### 14.3 Walkthrough, verification and limits

The registry separates a logical ID from an importable name. `type(key) is not str` rejects other input types before dictionary lookup (including unhashable inputs), without attempting to interpret input as code. The expected path and origin comparison operate only on locally owned test sources. `find_spec` returning `None` produces a specific absence report; the actual nested dependency exception is not rewritten into an absent-plugin claim. Interface validation occurs after execution, so a successfully loaded invalid fixture stays cached. The unknown-key test uses a narrow mock to prove discovery is not called; the other tests use real fixture modules, not simulated imports. The tests assert that the wrong-origin module never executes, by putting a deliberate harmless failure in its body and requiring `OriginMismatch` before that failure can occur. The negative case tests actual behavior, not just a mocked finder result.

In the test suite, `addCleanup` executes callbacks in reverse order, restoring paths/cache entries before deleting files. It removes only the names owned by this scratch process, after checking they are initially absent. Do not copy that cleanup approach into a running service that might have other consumers. There is no attempt to roll back arbitrary side effects; a new process is the reliable clean baseline. `invalidate_caches` may affect other finders in the scratch interpreter. The lab assumes ordinary controlled import behavior; a non-file origin, malicious loader or race is outside its trust boundary. A production system should use fixed vetted deployments, explicit resource lifecycles and separate isolation design as needed.

Run a second verification by deliberately changing the comparison `!= expected` in the **first** origin check to `== expected` in a disposable copy. At least the good-origin and/or wrong-origin tests must fail. Restore the original source and re-run all tests. Do not weaken assertions or remove the failure fixture to obtain a passing result. Save the exact command, test names, exit status, raw output, the one-line mutation and restored test evidence. If a failure is unexpected, inspect the actual traceback and check interpreter flags and fixture path first. Keep lab runs bounded to 10 seconds, and use fresh scratch files for each attempt.

Acceptance: six test methods pass; unknown keys do not reach discovery (verified by the narrow spy test; explain why real imports must still be tested); real missing and nested-dependency errors are distinguishable; origin mismatch is detected before target execution in the controlled scenario; cache and interface behavior match the documented contract; mutation fails; restored code passes. Independently explain why this is not a sandbox or a complete plugin framework. Submit your own code, test report and architecture decision explaining why ordinary explicit registration is preferred over a custom import hook for the real task runner.

## 15. Independent programming exercises — no complete solutions provided

Use the same safety and environment rules as Section 3, standard library only, scratch files outside the original tree, explicit UTF-8, no more than 20 fixture files per exercise, bounded subprocesses (10 seconds each), no network, no secrets, and no imports of arbitrary user-controlled names. Complete without AI first. Provide code, predictions, actual outputs, normal and negative tests, a short design decision and an independent explanation. Use explicit cleanup and fresh processes; record blocked platform rows rather than inventing results. These are not additional scheduled curriculum files.

### Exercise 1 — Compare discovery and execution (foundation)

**Objective:** distinguish a spec, an initializing module and a cached object. Construct a temporary package `c07_ex1` with an initialization message in `__init__.py`, and child `unit.py` with an initialization message and `VALUE = 5`. Build a function `observe() -> dict` that records whether the parent and child are loaded before discovery, after discovering the top-level spec, after discovering the child spec and after importing the child twice. Use only these fixed names; do not inspect arbitrary modules. Return Boolean observations, resolved child basename, and a cache-identity Boolean. Do not return live module objects or complete namespaces.

Contract: initially both absent; top-level ordinary filesystem discovery does not load either; child discovery loads the parent but not the child; actual import loads child; second import returns same child. Missing-child lookup in a valid parent yields `None` for the ordinary finder. In a separate fresh-process negative case, replace the child with fixed source raising `ValueError`; verify the failing entry is absent and the successfully initialized parent remains. Test the order of messages rather than exact temp paths. Hint 1: distinguish membership in `sys.modules` from spec existence. Hint 2: use `find_spec` before calling `import_module`. Deliver a table of phases and test output; explain why discovery is not generally side-effect free.

### Exercise 2 — Refactor a circular dependency (intermediate)

**Objective:** diagnose architecture rather than mask a symptom. Create two fixed modules for a synthetic model configuration: `c07_ex2_config` imports `build` from `c07_ex2_builder` before defining `DEFAULT_BATCH = 8`; the builder imports that constant from the config. Construct a reproducible failing initial import. Refactor into a neutral contract module and two one-directional modules under separate fixture names or in a fresh process. Public contract: `build(batch=None)` returns a dictionary with `batch_size` equal to 8 for `None` and the supplied integer for valid `1..64`. Reject bool and non-integer inputs with `TypeError`; reject out-of-range integers with `ValueError`. No module may initialize a model or use I/O at import time beyond the lab fixture messages.

Test default, 1, 64, 0, 65, `True`, string, import order independence and repeat identity. Show the original failure's traceback and cache state, then verify both corrected import orders in separate processes. Hint 1: draw dependency edges and identify where `DEFAULT_BATCH` must exist. Hint 2: move the shared constant and validation contract to a module with no dependency on the builder. Explain why a local import is sometimes useful but not the primary correction for this architecture. Deliver before/after dependency diagrams, test evidence, and an ADR comparing the approaches.

### Exercise 3 — Explain stale reload behavior (intermediate/advanced)

**Objective:** distinguish binding, globals, code/class identity and loaded state. Create a fixed module with `RATE = 2`, a function `multiply(x)` reading `RATE`, a function `label()` returning a literal string, and a class `Worker` with a version-returning method. Import functions by `from ... import ...` and hold one class instance. Edit the source in an owned temp directory to `RATE = 3`, change the literal label and method output, and remove a name. Reload with `-B` and a fresh directory. Compare old functions, current functions, old instance, new class, and the removed name. Predict old `multiply(4)` after reload versus old literal `label()`. Verify the shared module global dictionary explains the difference. Include a controlled failed reload and demonstrate which modified state remains. Run the new source alone in a fresh process to show clean-start behavior. No production reload or `sys.modules` clearing. Hint: inspect function `__globals__` identity without printing its contents. Deliver a comparison table, test evidence, and a recommendation for safe service deployment.

### Exercise 4 — Independent plugin-origin diagnostic (advanced)

**Objective:** transfer the guided lab to a different contract, without copying its solution. Implement `diagnose(key: str, root: Path) -> dict` for two developer-owned operation IDs mapped to fixed synthetic modules in an isolated process. Return a bounded report with `key`, `name`, `status` and optional origin basename; no arbitrary paths or exception message secrets. For an unknown ID, reject without invoking any discovery; for a missing target return `missing_target`; wrong fixture origin return `unexpected_origin` before execution; a nested missing dependency returns `missing_dependency` with its fixed fixture name; a successfully initialized module with missing required callable returns `invalid_interface`; valid module returns `ready`. For unexpected runtime errors, preserve the exception rather than misclassify it. Distinguish absence from a manually raised exception using the context and traceback; document that classification is reliable only for these authored fixtures. No untrusted imports and no automatic plugin execution beyond initialization; use a separate unit test of the trusted handler behavior.

Design tests including a spy to verify unknown keys never call `find_spec` (adapt the guided test to your new report contract; patch only the lookup for this test, not the real behavior tests), a real wrong-origin fixture with an execution sentinel, a cached module, a missing parent/dependency or equivalent top-level nested dependency, a syntax failure, and an invalid callable. Require exact status contracts and at least one mutation test where removing the origin check triggers a failure. Use clean processes and restore temporary resources. Hint 1: classify known lookup absence separately from execution errors. Hint 2: separate registry policy, observation and reporting. Hint 3: compare a simpler explicit registry of callables and explain whether dynamic import is justified. Deliver tests, raw output, risk analysis, and a five-minute closed-notes defense. Do not treat a `ready` report as a security certification.

## 16. Industry applications and engineering decisions

| Discipline | Import-related problem | Appropriate response |
|---|---|---|
| Software/backend engineering | Circular service/repository dependencies | Neutral interfaces, dependency inversion, explicit composition and startup tests. |
| Data engineering | Worker imports different transform package | Record actual import origin and installed artifact version; pin compatible environments, verify real transformations. |
| DevOps/platform/SRE | Cold-start regression or wrong environment | Fresh-process timing, release artifact inventory, sanitized startup logs and tested launch configuration. |
| ML/deep learning engineering | Native numerical dependency fails at import | Check ABI/platform/runtime support, loader traceback, vetted wheels and behavior tests. |
| MLOps | Version mismatch in inference workers | Reproducible dependency lock, explicit startup/model-load phase, health checks and rollback using replacement processes. |
| Generative AI/Agent engineering | Tool plugins selected from input | Validated operation ID mapped to a trusted explicit registry; no arbitrary module strings or import-from-user-code. |
| AI infrastructure | Expensive per-worker initialization and retained state | Measure initialization and memory separately; choose eager/lazy load by startup vs first-request SLO, explicit lifecycle and worker isolation. |

**Decision example:** A model service has ten supported model adapters. A custom finder might load code from nonstandard sources, but the team already ships reviewed packages. Use an ordinary import at the composition root and an explicit registry of approved adapter constructors. Defer optional heavy model allocation to a controlled lifecycle after configuration validation. Measure startup and first-request latency independently, test adapter registration and dependency availability in CI, and use a clean process for upgrades. A custom finder is justified only if a real packaging/embedding requirement cannot be met by those simple mechanisms. An ADR should document the alternatives, trust assumptions, failure model and test obligations, not just the novelty of the technique.

Transfer to the stage-level `09-plugin-based-task-execution-engine/` and `10-production-python-application/` projects: implement deterministic registration, reject unknown/duplicate IDs, validate trusted handler contracts, retain source/runtime evidence and add startup regression tests. The Module 27 [bytecode and runtime profiling lab](../Projects/01-bytecode-and-runtime-profiling-lab.md) can reuse your import origin and cache observations where relevant. Do not expand the module project into a general-purpose importer or duplicate the earlier packaging/registry projects.

## 17. Knowledge assessment and AI-assisted coding verification

Answer the following without running code first, then use the demonstrations and official functional APIs to verify. Write a two- to four-sentence explanation per question, plus diagrams where requested. No complete independent exercise solution is supplied.

1. Draw the import pipeline from requested name to caller binding. Which step makes module code run?
2. Explain why `import pkg.child` binds `pkg` while `importlib.import_module('pkg.child')` returns the child. What other binding is normally established?
3. Distinguish a module, package, namespace package and distribution. Why can `__file__` be missing?
4. Explain what `ModuleSpec` contains and what successful discovery does not prove.
5. Compare a meta-path finder, `PathFinder`, a path hook and a path-entry finder. What is cached at each level?
6. Why does `find_spec('pkg.child')` potentially execute package code? Can custom discovery itself have effects?
7. Why is the module inserted into `sys.modules` before execution? Explain partial initialization and why cached `None` differs from absence.
8. An initial import imports a dependency successfully, then raises. What remains cached? Are filesystem writes rolled back?
9. Draw a failing circular import and explain exactly which binding is unavailable at the time of failure. Propose a dependency-direction correction.
10. Distinguish `sys.modules`, finder caches and bytecode caches. Which one does `invalidate_caches()` address?
11. After changing a source file, why may a repeat import return old data? Give three separate mechanisms that can lead to apparently stale behavior.
12. Explain what happens to old functions, instances and removed names after reload. Can an old function observe new globals?
13. Why does a failed reload differ from a failed initial import? Is reload thread-safe or transactional?
14. What does a custom loader return from `create_module` to request ordinary module creation? When is `exec_module` called?
15. Why is `PathFinder.find_spec(name, explicit_path)` not a complete simulation of normal import? Why is origin not proof of integrity?
16. A plugin raises `ModuleNotFoundError` naming a transitive dependency. How do you investigate without silently disabling it? Why is `exc.name` alone insufficient?
17. Estimate the simple path-hook attempt bound for P=8, H=3. Explain why it is not an execution-time bound. Why can't you sum cumulative import-time columns?
18. Explain why explicit registry selection, verified artifacts and replacement processes are preferable to arbitrary imports and hot reload for most production services.

### 17.1 Independent verification of AI-generated work

Only after your own attempt, optionally ask AI to review a small synthetic example or suggest additional tests. Never give it confidential environment details or execute commands from untrusted repositories. Require each proposed claim to be backed by the actual interpreter, official API contract or release-specific source. Reject generated assertions about exact import order if the environment differs. Check that AI has not deleted negative tests, replaced real import behavior with a mock, suppressed `ModuleNotFoundError`, accepted arbitrary module names, or claimed a spec/allowlist is a sandbox. Compare diffs, reproduce tests without AI, introduce an independent holdout case (e.g., the wrong-origin module is already cached), and explain each change. Keep the holdout distinct from the author tests; if the design cannot handle a case outside its declared trust boundary, document it rather than weakening expectations. Your final defense must be possible without AI or internet access.

## 18. Completion evidence and mastery gate

Create a learner-owned evidence record using approved templates if available. For each experiment record: lesson ID, interpreter and version/build, platform, exact redacted command, fixture source or digest, predicted behavior, observed output, test/exit result, deviation and explanation, source/API version used, resource limits, cleanup outcome, and unverified assumptions. Do not paste secrets, private paths or complete module namespaces. Label unexecuted compatibility checks explicitly. A CPython 3.13.5 Linux observation does not certify Windows, another implementation or a different build. Retest real target environments before making support claims. For optional timing results retain raw samples and units; no universal speedup claim.

| Mastery criterion | Observable evidence |
|---|---|
| Pipeline and binding | Closed-notes diagram with correct cache, discovery, creation, execution and binding order. |
| Finder/loader/spec | Annotate D02, D03 and D08; explain both levels of finder and what metadata cannot prove. |
| Cache and failure | Reproduce D04 and D06, distinguish cache layers, show surviving dependency after failure. |
| Circular import and reload | Complete Exercises 2 and 3, including negative tests and new-process comparison. |
| Security and architecture | Complete Exercise 4, explain why arbitrary names/hook checks are not isolation; propose explicit registry design. |
| Debugging and tests | Guided lab tests, mutation detection, restored pass, independent holdout and accurate exception classification. |
| Evidence and independent defense | Reproducible commands, source/version notes, all deviations disclosed, no AI-dependent explanation. |

Score each row: 0 = not demonstrated, 1 = with guidance or incomplete, 2 = independently demonstrated and explained. Every row must reach 2; a high total does not compensate for a failed mandatory criterion, unsafe execution, fabricated evidence or missing negative test. Revisit the relevant section and repeat with a new fixture if needed. File generation does not establish learner mastery or module completion. Record unresolved compatibility/source issues separately from learning evidence. The next scheduled topic is [27.08 — `sys`, `os` and runtime introspection](08-sys-os-and-runtime-introspection.md), which extends the environment-diagnostic capability without dumping sensitive data. Do not advance in learning until you can explain why discovery, loading, caching and binding are distinct.
