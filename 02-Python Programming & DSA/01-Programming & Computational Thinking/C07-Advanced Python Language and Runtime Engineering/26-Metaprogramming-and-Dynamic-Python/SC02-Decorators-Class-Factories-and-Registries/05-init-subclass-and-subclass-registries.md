# 05 — `__init_subclass__()` and Subclass Registries

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C07-Advanced Python Language and Runtime Engineering/`  
**Module:** `26-Metaprogramming-and-Dynamic-Python/`  
**Subcategory:** `SC02-Decorators-Class-Factories-and-Registries/`  
**Lesson:** 26.05 — Specialist extension  
**Teaching runtime:** CPython 3.13; standard library only  
**Suggested study time:** 3–5 hours, plus remediation as needed. Advance on evidence of mastery, not time spent.

## 1. Purpose and learning outcomes

Imagine a data-quality application with validators for nonempty text, integer ranges and record schemas. Each validator has a stable identifier. A task runner receives a validated identifier and needs to select the corresponding implementation. A dictionary mapping identifiers to trusted classes is enough to solve this problem. The question is not whether Python can register those classes automatically; it is whether automatic registration improves the design without introducing invisible dependencies.

In [26.04](04-class-decorators-and-class-factories.md), you learned that a class is a runtime object that may be transformed or replaced. This lesson focuses on what the parent class can do when a new subclass is constructed. You will see why this is not the same as creating an instance, importing a distribution, finding an installed extension, or authorizing its execution.

By completing this lesson, you should be able to:

- Trace a normal class-creation lifecycle, including descriptor setup, subclass hooks and class decoration.
- Implement `__init_subclass__()` with subclass-specific configuration and cooperative keyword forwarding.
- Reason about direct and indirect subclasses, multiple inheritance, method resolution order (MRO), and zero-argument `super()`.
- Distinguish class creation, instance initialization, plugin discovery, registration, instantiation and dispatch.
- Design a registry with explicit ownership, bounded identifiers, a duplicate policy and a documented lifecycle.
- Explain import-time side effects, failed imports, reload collisions, strong references and test contamination.
- Compare automatic registration with explicit registration at a composition root.
- Check nominal interfaces, abstract classes, callable shape and behavior without mistaking type hints for enforcement.
- Produce a read-only registry snapshot before sharing it with worker threads; distinguish structural immutability from thread-safe plugin execution.
- Implement and test synthetic validation handlers, including two independent roots and rejection of collisions.
- Defend a design decision that prefers explicit registration when it meets the requirements.

**Scope boundary:** Modules 10, 11, 13 and 16 own inheritance, typing, descriptors, MRO and general plugin patterns. This lesson applies that knowledge to class-definition hooks. Module 22 owns distribution entry points; 27.04 owns import machinery internals; 26.06 owns general dynamic class creation; 26.07 owns custom metaclasses; 26.10–11 own the complete declarative API and explicit-registry comparison. No custom metaclass, untrusted plugin loader, or DSL interpreter is required here.

## 2. Prerequisites and entry diagnostic

Attempt these tasks without AI. Explain the result before running code.

| Owner | Required skill | Entry diagnostic |
|---|---|---|
| 10 | Class and instance attributes, inheritance | Create two instances of one subclass. Explain which attributes they share. |
| 13 | Cooperative `super()`, MRO, descriptors | Draw the MRO of a diamond and explain why a shared ancestor should not be called twice. |
| 11 | Nominal and structural typing | Explain why a `Protocol` annotation does not guarantee correct runtime behavior. |
| 08, 22 | Modules, imports, packaging | Explain the difference between an installed distribution and an imported module. |
| 16 | Registry and dependency injection | Build a dictionary of two trusted operations, inject it into a consumer and reject a duplicate. |
| 09, 17, 20 | Unit tests, negative tests, trust boundaries | Write a test proving a rejected registration leaves the registry unchanged. |
| 19, 21 | Shared state and performance | Explain why checking a key and then inserting it is a multi-step operation. |
| 24, 26.01–04 | Version awareness, introspection, decorators and factories | Explain why a class decorator may replace a type after its parent hook has executed. |

**Diagnostic guide:** class attributes are found through the class/MRO, but instance attributes may shadow them; `super()` follows the current MRO rather than simply selecting the first textual parent. Installing a distribution is not equivalent to executing its modules. A type annotation is not a security check. A dictionary assignment overwrites an existing key unless policy prevents it. If a decorator replaces a class, references already retained by a hook do not automatically update. Remediate failed diagnostics in their owner modules before starting the guided lab.

## 3. Environment and method

Use a trusted local Python 3.13 installation. No GPU, network, credentials, package installation, external plugin or privileged access is needed. Linux, Windows and macOS can run the standard-library lesson in principle; verify your actual environment. Do not name your scripts `abc.py`, `inspect.py`, `types.py`, `typing.py`, `importlib.py` or `unittest.py`.

```bash
python --version
python -c "import sys, platform, sysconfig; print(sys.implementation.name, platform.python_version(), platform.system(), platform.machine(), sysconfig.get_config_var('Py_GIL_DISABLED'))"
```

Use the selected interpreter consistently (`py -3.13` is an alternative on Windows). Save each Python block as the indicated separate file unless explicitly named as part of the lab. Run scripts with `python -W error filename.py` in a fresh process; keep assertions enabled (no `-O`). Demonstration assertions express expected behavior, not production input validation. Lab validation raises explicit exceptions. Run tests from the lab folder using `python -W error -m unittest -v test_registry`.

Only run the locally authored fixed examples. Use at most 32 entries per lab registry, no more than 100 generated classes per timing repetition, four worker threads, and a 15-second process timeout where your runner supports it. Stop on unexpected errors or resource spikes. The import example writes a few fixed files into a disposable temporary directory; it never imports a name supplied by an external caller. Cleanup is built in. Do not install unknown distributions, edit import hooks, or experiment on production objects. A test subprocess with a timeout is for reproducibility and cleanup, not a sandbox for hostile code.

Learning sequence: predict → implement → run → explain state changes → add a negative test → implement independently → record evidence. Record actual outputs separately from the predicted outputs in the lesson.

## 4. The problem: selecting a class by an identifier

### 4.1 Vocabulary

| Term | Meaning |
|---|---|
| Subclass | A class derived from another class. |
| Class lifecycle hook | A method invoked by the language's class construction mechanism at a defined point. |
| Plugin | An extension that satisfies an agreed interface. It may be a class, function, object or package. |
| Registry | An application-owned mapping from stable identifiers to approved implementations. |
| Discovery | Identifying candidate extensions, not necessarily loading them. |
| Registration | Adding a candidate to a registry according to a policy. |
| Composition root | The startup location where the application assembles concrete dependencies. |
| Dispatch | Selecting an implementation to handle an operation. |
| Duplicate policy | A rule governing a second attempt to use the same key. |
| Snapshot | A copy of the mapping at a particular point; it may be exposed read-only. |

An ordinary class statement creates an object. A registry stores references to those objects. It does not have to create instances, and it need not contain every subclass.

```text
                 registry
           "nonempty" ──────> NonEmpty class ──call──> instance
           "positive" ──────> Positive class ──call──> instance

external request -> validate identifier -> authorized registry lookup
                 -> instantiate trusted class -> validate input/output
```

Use stable domain names rather than `__name__`, `id()` or the absolute source path. Two separate classes can share the same `__name__`; renaming a Python class need not change the public plugin identifier. An identifier is not a secret or authorization token.

### 4.2 Demonstration A — explicit registration first (`a_explicit.py`)

```python
class NonEmpty:
    def accepts(self, text: str) -> bool:
        return bool(text.strip())

class Short:
    def accepts(self, text: str) -> bool:
        return len(text) <= 8

registry = {"nonempty": NonEmpty, "short": Short}
assert registry["nonempty"] is NonEmpty
assert registry["nonempty"]().accepts("hello") is True
assert registry["short"]().accepts("123456789") is False
print(sorted(registry))
```

Expected: `['nonempty', 'short']`. The dictionary contains class objects, not instances. The class selection occurs before the constructor is called. The dictionary literal is an intentionally minimal starting point; duplicate literal keys silently overwrite and no input policy is enforced. A proper registry will reject collisions and unsupported classes.

If the application only has two known operations, explicit assembly is easy to review. A subclass hook becomes interesting when a trusted framework needs definition-time validation or a convention for many class declarations. Do not introduce a hook solely to remove two lines of startup code.

## 5. Class lifecycle and `__init_subclass__()`

### 5.1 How the hook works

For ordinary classes using `type` construction, Python creates the class namespace, executes the body, builds the class object, initializes objects declaring `__set_name__`, and invokes the inherited subclass hook. Class decorators are then applied, and the resulting object is bound to the class name. Custom metaclasses may alter the process; the diagram is not a claim that arbitrary custom metaclasses cooperate.

```text
class Child(Parent, option=value): ...
  |
  +--> resolve bases / choose metaclass / prepare namespace
  +--> execute class body
  +--> construct class object and MRO
         +--> __set_name__ on applicable local attributes
         +--> parent hook chain: __init_subclass__(cls=Child, ...)
  +--> apply class decorators (inner to outer)
  +--> bind name Child to final result

Child(...) later --> normal instance construction (__new__, __init__)
```

The hook runs on creation of a subclass, not on each call to its constructor. Defining the hook as a normal function inside a class implicitly supplies class-method binding for this special method. Its receiver `cls` is the newly created class, not the class declaring the hook. Its return value is not a mechanism to replace the class. Return `None` (implicitly or explicitly); a class decorator is the mechanism for returning a replacement. Unlike an ordinary instance `__init__`, a non-None hook return is not a useful initialization result.

### 5.2 Demonstration B — event order (`b_lifecycle.py`)

```python
events = []

class Named:
    def __set_name__(self, owner, name):
        events.append(("set_name", owner.__name__, name))
        self.name = name

class Parent:
    def __init_subclass__(cls, **kwargs):
        super().__init_subclass__(**kwargs)
        events.append(("hook", cls.__name__, cls.field.name))

    def __init__(self):
        events.append(("instance", type(self).__name__))

def mark(cls):
    events.append(("decorator", cls.__name__))
    cls.decorated = True
    return cls

@mark
class Child(Parent):
    events.append(("body", "Child"))
    field = Named()

assert events == [
    ("body", "Child"),
    ("set_name", "Child", "field"),
    ("hook", "Child", "field"),
    ("decorator", "Child"),
]
Child()
Child()
assert events[-2:] == [("instance", "Child"), ("instance", "Child")]
print(events)
```

The hook can use the already initialized `field.name`. The decorator's `decorated` attribute does not yet exist on this fresh child at hook time. Creating two instances appends two instance events, but no additional hook event. Predict what happens if `Child` is defined a second time in a function called twice: each class definition creates a separate class object and triggers the inherited hook.

A class's own hook is for *its future subclasses*. Defining `Parent` does not invoke the hook just defined on `Parent`. Python starts the hook search after the new class in its MRO. Do not call the hook manually to simulate creation; doing so can repeat side effects without creating a class.

### 5.3 Demonstration C — configuration and indirect subclasses (`c_config.py`)

```python
class Sized:
    def __init_subclass__(cls, /, *, limit=8, **kwargs):
        super().__init_subclass__(**kwargs)
        if type(limit) is not int or not 1 <= limit <= 64:
            raise ValueError("limit must be an integer from 1 to 64")
        cls.limit = limit

class Small(Sized, limit=3):
    pass

class DefaultChild(Small):
    pass

assert Small.limit == 3
assert DefaultChild.limit == 8  # the inherited hook ran again
assert vars(DefaultChild)["limit"] == 8
try:
    class Invalid(Sized, limit=True):
        pass
except ValueError:
    pass
else:
    raise AssertionError("invalid subclass accepted")
assert "Invalid" not in globals()
print(Small.limit, DefaultChild.limit)
```

Expected: `3 8`. The default applies to each definition, not just to direct descendants. If the intended policy is to inherit the previous bound, use an explicit sentinel for omitted configuration and read the inherited value only in that case. If every concrete subclass needs its own identifier, require a keyword rather than silently inheriting a key. Define the behavior of abstract/intermediate classes explicitly.

`cls` is positional-only in the example; the class-header keyword `limit` is keyword-only. Remaining keyword arguments must be forwarded, not swallowed. Invalid configuration raises at class-definition time. A failed statement does not bind its new class name, but previously executed side effects are not automatically reversed. If the name already existed, its earlier binding may remain.

## 6. Cooperative inheritance and keyword forwarding

### 6.1 The contract

In ordinary construction, Python initiates one inherited hook chain. It does not independently invoke each parent's implementation. Each cooperating implementation consumes the keyword arguments it owns and delegates the remaining ones via `super().__init_subclass__(**kwargs)`. The final default hook on `object` takes no extra arguments, so an unconsumed keyword normally causes `TypeError`. The `metaclass=` hint is handled by class construction, not forwarded as an ordinary hook option.

`super()` uses the MRO of the actual new class and the class in whose method it appears. A hard-coded parent call can skip another mixin, invoke an ancestor twice, or bind the wrong receiver. The order of code before and after `super()` matters: code after it runs as the nested calls unwind. Prefer performing registry commits after necessary validation and cooperation, but remember that an outer hook or later decorator may still fail. There is no general transaction across arbitrary hooks.

### 6.2 Demonstration D — a diamond (`d_cooperative.py`)

```python
events = []

class Root:
    def __init_subclass__(cls, **kwargs):
        super().__init_subclass__(**kwargs)
        events.append("root")

class Tagged(Root):
    def __init_subclass__(cls, *, tag="default", **kwargs):
        events.append("tag:before")
        super().__init_subclass__(**kwargs)
        cls.tag = tag
        events.append("tag:after")

class Versioned(Root):
    def __init_subclass__(cls, *, version=1, **kwargs):
        events.append("version:before")
        super().__init_subclass__(**kwargs)
        cls.version = version
        events.append("version:after")

events.clear()
class Validator(Tagged, Versioned, tag="text", version=2):
    pass

assert Validator.__mro__ == (Validator, Tagged, Versioned, Root, object)
assert events == ["tag:before", "version:before", "root", "version:after", "tag:after"]
assert (Validator.tag, Validator.version) == ("text", 2)
try:
    class Bad(Tagged, Versioned, typo=True):
        pass
except TypeError:
    pass
else:
    raise AssertionError("unknown keyword swallowed")
print([c.__name__ for c in Validator.__mro__])
```

Trace the `tag` keyword: consumed by `Tagged`; `version` passes to `Versioned`; `Root` receives no remaining keys; `object` completes the chain. Then the assignments occur in reverse order. The shared root runs once for `Validator`. Defining `Tagged` and `Versioned` themselves already ran the inherited `Root` hook; clearing events isolates the target definition.

```text
Validator -> Tagged -> Versioned -> Root -> object
                tag        version         no extra kwargs
           <-------- return/unwind -----------
```

### 6.3 Demonstration E — missing `super()` (`e_broken.py`)

```python
class StopsChain:
    def __init_subclass__(cls, **kwargs):
        cls.first = True  # defect: discards other options

class NeedsHook:
    def __init_subclass__(cls, **kwargs):
        super().__init_subclass__(**kwargs)
        cls.ready = True

class Broken(StopsChain, NeedsHook):
    pass

assert Broken.first is True
assert "ready" not in vars(Broken)

class Cooperates:
    def __init_subclass__(cls, **kwargs):
        super().__init_subclass__(**kwargs)
        cls.first = True

class Fixed(Cooperates, NeedsHook):
    pass

assert Fixed.first and Fixed.ready
print("cooperative hook restored")
```

Do not solve the defect by assigning `ready` in tests, calling both hooks manually, or reordering bases until the test happens to pass. Repair cooperation and test the intended MRO. Two mixins should not silently consume the same keyword with different meanings. Document option ownership; use distinct names if required.

## 7. Automatic registration and registry ownership

### 7.1 Minimal pattern and collision policy

A registration hook often accepts a stable key and stores `cls` under that key. A dictionary is a natural data structure for selecting the class. The check and insertion are distinct operations; do not assume they constitute an atomic transaction, even on a GIL-enabled build. This example uses serialized startup only.

### 7.2 Demonstration F — a closure-owned root (`f_roots.py`)

```python
def make_root():
    entries = {}

    class Root:
        def __init_subclass__(cls, *, key, **kwargs):
            super().__init_subclass__(**kwargs)
            if type(key) is not str or key not in {"text", "number"}:
                raise ValueError("unknown registration identifier")
            if key in entries:
                raise ValueError("duplicate registration identifier")
            entries[key] = cls

    return Root, entries

TextRoot, text_entries = make_root()
NumberRoot, number_entries = make_root()

class Text(TextRoot, key="text"):
    pass

class OtherText(NumberRoot, key="text"):
    pass

before = dict(text_entries)
try:
    class Duplicate(TextRoot, key="text"):
        pass
except ValueError:
    pass
else:
    raise AssertionError("duplicate accepted")
assert text_entries == before == {"text": Text}
assert number_entries == {"text": OtherText}
print(text_entries["text"].__name__, number_entries["text"].__name__)
```

Each call creates a separate root and captures a separate dictionary. The registry is shared intentionally among the descendants of that root, but not across root families. Returning the dictionary exposes it to mutation; this is a teaching specimen, not an API to publish to callers. Do not put a single mutable dictionary on an unrelated ancestor and assume every subclass receives its own copy. A lookup through `cls.registry` can find inherited state or a shadowing attribute. Design a deliberate owner. The lab below uses a private closure and a registry object rather than returning a mutable dictionary.

Multiple inheritance across unrelated registry roots is deliberately unsupported in the lab. Otherwise one class might join two registries or consume a key before the second hook sees it. A common root plus cooperative mixins is different from combining independently owned registries.

### 7.3 Choosing the duplicate policy

| Policy | Meaning | Trade-off |
|---|---|---|
| Reject all duplicate keys | A second registration is an error, even for the same class | Predictable startup, exposes reload and order mistakes; chosen in lab |
| Idempotent same-object registration | Same key and exact same class is allowed | Useful for repeatable setup; must reject different identities |
| Explicit replacement | Authorized administrative action replaces a mapping | Requires lifecycle, audit, version, concurrency and rollback policy |
| Silent last-wins | Every assignment replaces existing mapping | Easy to implement but configuration errors become import-order dependent |

Avoid silent last-wins for plugin registration. Registration identity may require namespace plus operation and API version in a large application, but this lesson uses a small lowercase ASCII identifier policy. Choose one normalization rule, document it, and test collisions after normalization. This lab rejects rather than normalizes invalid names.

### 7.4 Demonstration G — decorators and failed definitions (`g_partial.py`)

```python
entries = {}

class Root:
    def __init_subclass__(cls, *, key, **kwargs):
        super().__init_subclass__(**kwargs)
        entries[key] = cls

def fail(cls):
    raise RuntimeError("synthetic decorator failure")

try:
    @fail
    class Broken(Root, key="broken"):
        pass
except RuntimeError:
    pass
else:
    raise AssertionError("expected failure")

assert "Broken" not in globals()
assert entries["broken"].__name__ == "Broken"
print("failed definition left a registration")
```

The registry retains a class object even though the name assignment did not finish. If a decorator returns a different class (instead of raising), the registry can similarly retain the pre-decoration class. A hook does not see decoration added after construction. An outer cooperating hook can also raise after an inner registration has committed. Keep automatic registration in disposable, unpublished startup state until the full startup operation succeeds. If startup fails, discard the candidate registry; do not publish it, clear unrelated global registries, or blindly retry imports. Explicit registration after class definitions and decorators have succeeded avoids this particular stale-reference hazard.

## 8. Imports, discovery and plugin lifecycle

### 8.1 Separate the phases

A subclass hook is event-driven: the event is class creation. If no module executes a subclass declaration, no registration follows. Importing a module normally executes its top-level code on first successful import in that interpreter; ordinary subsequent imports typically reuse the cached module. A reload can re-execute code and create new class objects while old references remain. Failed imports may leave side effects in other modules, even if the failing module is removed from the module cache. Registries and imports do not provide rollback automatically.

Discovery is different. An installed distribution may expose an entry point (metadata connecting a group/name to an importable target). `importlib.metadata.entry_points(group=...)` can enumerate candidate metadata; `EntryPoint.load()` resolves a target and may import and execute code. Neither metadata nor a subclass relationship establishes trust. Never load arbitrary entry points or construct import names from user input. Module 22 covers actual package discovery and entry-point installation; here use only fixed trusted local examples.

```text
installed distribution metadata -> discovery -> provenance review
       -> allowlisted loading -> class creation (hooks may run)
       -> interface/behavior checks -> registry validation -> publication
       -> authorized request dispatch -> retirement / process replacement
```

`Base.__subclasses__()` provides immediate live subclasses, not all descendants, and not installed-but-unimported packages. Recursive traversal has duplicate paths in diamonds, may encounter transient classes, and is not a plugin discovery or authorization mechanism. ABC virtual subclasses can affect `issubclass` without normal inheritance or a subclass-creation hook. Use a deliberate registry, not recursive scanning of the interpreter's types.

### 8.2 Demonstration H — controlled imports (`h_imports.py`)

```python
import subprocess
import sys
from pathlib import Path
from tempfile import TemporaryDirectory

base_source = '''entries = {}
class Root:
    def __init_subclass__(cls, *, key, **kwargs):
        super().__init_subclass__(**kwargs)
        if key in entries:
            raise ValueError("duplicate")
        entries[key] = cls
'''
plugin_source = '''from lesson_base import Root
class Text(Root, key="text"):
    pass
'''
failed_source = '''from lesson_base import Root
class Partial(Root, key="partial"):
    pass
raise RuntimeError("synthetic import failure")
'''
check_source = '''import importlib
import sys
import lesson_base
assert lesson_base.entries == {}
import lesson_plugin
original = lesson_plugin.Text
assert lesson_base.entries == {"text": original}
import lesson_plugin
assert lesson_plugin.Text is original
try:
    importlib.reload(lesson_plugin)
except ValueError:
    pass
else:
    raise AssertionError("reload should collide")
assert lesson_base.entries["text"] is original
try:
    import lesson_failed
except RuntimeError:
    pass
else:
    raise AssertionError("expected failed import")
assert "lesson_failed" not in sys.modules
assert "partial" in lesson_base.entries
print("import, cached import, reload collision, partial side effect verified")
'''
with TemporaryDirectory() as folder:
    root = Path(folder)
    for name, source in {
        "lesson_base.py": base_source,
        "lesson_plugin.py": plugin_source,
        "lesson_failed.py": failed_source,
        "check_imports.py": check_source,
    }.items():
        (root / name).write_text(source, encoding="utf-8")
    result = subprocess.run(
        [sys.executable, "-E", "-W", "error", "check_imports.py"],
        cwd=root, capture_output=True, text=True, timeout=10, check=True,
    )
    print(result.stdout.strip())
```

Expected: `import, cached import, reload collision, partial side effect verified`. Four tiny source files are fixed lesson fixtures, not externally provided executable content. The child process runs in the temporary directory; `-E` ignores Python-related environment configuration, but does not isolate hostile code. The parent checks exit status and the temporary directory is cleaned up. No global import-cache edits are necessary.

Trace: before import, the base module has no registered types. After first successful plugin import, the class is registered. Second import does not create a new class. Reload attempts a new class definition and collides; the registry still holds the old class. Failed module import leaves `partial` in the base's registry. Do not assume a failed reload restores every module attribute. In a real service, prefer process replacement or a fully controlled versioned plugin lifecycle instead of manipulating `sys.modules` to force reloads.

### 8.3 Registration lifecycle and state ownership

Use an explicit phase model:

| Phase | Allowed operation | Failure policy |
|---|---|---|
| Build | Register approved candidates on one startup thread | Reject invalid class/key; abandon failed startup |
| Validate | Inspect contracts and run controlled smoke tests | Fail before publishing |
| Seal | Create a read-only copy and close registration | No late writes |
| Serve | Look up classes and construct instances under the application contract | Unknown key fails closed |
| Retire | Stop admitting work, drain users, dispose resources | Replace process or registry generation deliberately |

A registry holds strong references to class objects, which can retain functions and associated module globals. Deleting a class name or removing one registry entry does not necessarily free the class. Weak references can permit entries to disappear when no other strong references remain, which is often undesirable for deterministic dispatch. Do not choose a weak registry just to reduce memory without defining the availability contract.

In tests, build a new registry/root per case rather than clearing shared global state. A public `reset()` can invalidate live consumers; it belongs only in a clearly owned test lifecycle, not a production request handler. A registry is a mapping, not a resource manager for created plugin instances. Close any instance resources through their own documented lifecycle.

## 9. Interface contracts and safe introspection

### 9.1 What a registry can verify

A class-based registry must define more than the type of the dictionary key. Here the contract is a trusted concrete subclass of `Handler`, constructible without arguments, with an ordinary synchronous instance method `accepts(self, text: str) -> bool`. For this narrow lab, `text` is an exact `str` with at most 128 characters, and a result must be an exact `bool`. Handlers must not mutate shared state or perform I/O. The registered classes are authored locally, not user uploads.

Type annotations such as `dict[str, type[Handler]]` describe a mapping of strings to class objects, not handler instances. A static checker can catch an accidental instance registration; it cannot certify all dynamically constructed classes or plugin behavior. ABCs help define required methods and prevent ordinary instantiation of classes that remain abstract, but replacing an abstract method with an incompatible implementation can satisfy the abstractness check. `issubclass()` can also accept virtual subclasses; the lab requires actual inheritance by checking class identity in the MRO. This is an intentional design choice, not a universal plugin policy.

### 9.2 Demonstration I — abstractness versus callable shape (`i_contract.py`)

```python
from abc import ABC, abstractmethod
import inspect

class Contract(ABC):
    @abstractmethod
    def accepts(self, text: str) -> bool:
        raise NotImplementedError

class Wrong(Contract):
    def accepts(self):
        return True

class Good(Contract):
    def accepts(self, text: str) -> bool:
        return bool(text)

assert inspect.isabstract(Contract)
assert not inspect.isabstract(Wrong)
try:
    inspect.signature(Wrong.accepts).bind(object(), "sample")
except TypeError:
    pass
else:
    raise AssertionError("incorrect shape accepted")
assert inspect.signature(Good.accepts).bind(object(), "sample").arguments["text"] == "sample"

class Foreign:
    pass

Contract.register(Foreign)
assert issubclass(Foreign, Contract)
assert Contract not in Foreign.__mro__
print("abstractness, signature and nominal ancestry differ")
```

`ABC.register()` adds a virtual subclass relationship; it is not our plugin registry. It does not add the parent's methods or invoke a normal class-creation hook. Signature binding checks call shape only; a method may still return the wrong type, throw an exception, or access confidential data. Runtime-checkable protocols primarily check attribute presence, not signature or behavior. See Module 11 and 26.01 for the distinctions.

Class creation is a delicate moment for introspection. With `ABCMeta`, some bookkeeping occurs after normal `type.__new__()` returns. Do not rely on reading the final `__abstractmethods__` set during a parent's hook. For the lab, enrollment checks nominal ancestry at definition time and full abstractness/shape verification is deferred until `seal()` after definitions and decorations complete. A registered abstract class will fail publication rather than silently disappear. A class that should be an intermediate abstract helper belongs outside the automatic root, or needs an explicitly designed non-registering convention in a future implementation.

### 9.3 Demonstration J — read-only view versus snapshot (`j_snapshot.py`)

```python
from types import MappingProxyType

entries = {"one": int}
live_view = MappingProxyType(entries)
snapshot = MappingProxyType(dict(entries))
entries["two"] = str
assert "two" in live_view
assert "two" not in snapshot
try:
    snapshot["three"] = float
except TypeError:
    pass
else:
    raise AssertionError("snapshot writable")
print(sorted(live_view), sorted(snapshot))
```

Expected: `['one', 'two'] ['one']`. A mapping proxy alone is a live view, not a frozen copy. Copy first, then wrap. This protects the mapping's structure, not the referenced classes or their methods. A class remains mutable, and trusted code can still change it. A snapshot is therefore not a security sandbox, an immutable object graph, or proof of thread-safe handler execution.

## 10. Architecture and threat boundaries

### 10.1 Prefer explicit composition by default

Compare two implementations with identical handler contracts:

```text
Explicit assembly                  Automatic class enrollment
-----------------                  --------------------------
Define handler classes             Construct isolated root
Import trusted definitions          Define subclass with key=...
Register each stable key            Parent hook writes candidate map
Validate + seal                    Verify completed definitions + seal
Inject snapshot into dispatcher     Inject snapshot into dispatcher
```

An explicit composition root can verify the final decorated class before registration, decide which implementation is enabled, and build a new mapping per test or tenant. A subclass hook is appropriate when a trusted framework imposes a convention on descendants, needs class-time metadata validation, and can control loading and publication. Do not use inheritance as an authorization mechanism. If the only goal is mapping identifiers to functions, a callable dictionary may be simpler than either class-based approach.

### 10.2 Threat model

| Boundary | Risk | Design control | Residual limitation |
|---|---|---|---|
| External identifier | Unexpected class selection, path/import injection | Exact string policy, bounded keys, lookup in approved mapping | Valid key still requires application authorization |
| Distribution supply chain | Compromised dependency executes at import | Review provenance, lock vetted versions and artifacts; isolate build/runtime | Metadata and hashes alone do not prove code is benign |
| Class creation | Hidden side effects, hook order, stale references | Single startup owner, no I/O in hook, abandon failed candidate | Hooks are ordinary Python code, not transactional |
| Registry publication | Concurrent mutation or inconsistent versions | Seal a copy before workers start; no hot mutation | Referenced classes and their state remain mutable |
| Handler call | Exceptions, invalid outputs, slow work, state leakage | Bounded input, exact output checks, separate instance per call, tests | Cannot bound arbitrary plugin computation merely by checking input length |
| Observability | Secrets exposed in diagnostics | Log safe key, status and generation, avoid object dumps/tracebacks to external users | Internal diagnostics still need access controls |

Do not dynamically import a module based on an identifier in a configuration, API request, model output or tool call. Resolve only previously approved handlers. Authorization for an AI agent tool must be separate from the existence of its registration. If third-party executable code is required, use a separately designed isolation, privilege, review and resource-control architecture; these in-process patterns do not provide it.

## 11. Guided engineering lab — bounded validation handler registry

### 11.1 Problem, requirements and design

**Difficulty:** Intermediate to advanced. **Prerequisites:** Sections 4–10, Module 13 cooperative inheritance, Module 16 registry pattern, Module 09 unit tests. **Tools:** Python 3.13 standard library (`abc`, `inspect`, `re`, `types`, `collections.abc`, `unittest`, `concurrent.futures`). Use the local environment and resource limits in Section 3.

Build a startup-only registry for trusted synthetic text validators. The explicit version and automatic version must agree on observable results. Reject accidental replacement, unknown identifiers, incompatible classes, late registration and invalid input. Use two independent auto roots to demonstrate state isolation; prohibit mixing two independently owned roots within one class (not a restriction on cooperative mixins in general). Keep a separate registry object per startup/test; do not reset a live mapping.

| Requirement | Contract |
|---|---|
| Key | exact `str`; 1–32 characters; first ASCII lowercase letter, remaining lowercase ASCII letters/digits/underscore; no normalization |
| Registry size | 1–32 entries at publication; reject further registration when full |
| Handler | real descendant of `Handler`, nonabstract at seal, no-argument constructor, ordinary synchronous method accepting receiver and one positional string; local trusted code |
| Duplicates | all duplicate keys rejected, including same class again; original preserved |
| Startup | one writer; validation and sealing precede worker startup; any failed definition/startup causes candidate discard |
| Dispatch | only through sealed `Registry`; unknown key raises `KeyError`, malformed key or text raises `ValueError`, wrong output type raises `TypeError` |
| Text | exact `str`, up to 128 Unicode code points; empty string valid as input |
| Output | exact `bool`; domain handlers return acceptance/rejection rather than encoding application errors as false |
| Runtime | no network, dynamic import, arbitrary execution, credentials or resource-bearing constructors |

The `NonEmpty` handler rejects empty or whitespace-only strings; `Short` accepts at most eight code points, including empty text. The returned value is a domain decision, not a success indicator for the whole application. The handler may throw; do not hide an exception by returning `False`. At a real service boundary map internal failures to a safe external error and preserve sanitized diagnostic evidence.

```text
Registry (BUILDING) -- register --> private entries
       |                              |
       +-- seal: validate all --------+-- copy + mapping proxy
                                     |
                                Registry (SEALED)
                                     |
              validate key/text -> lookup -> new instance -> accepts -> bool
```

A candidate may contain entries before all classes are complete. Do not call `seal()` inside a hook. Build and validate the complete registry at the composition root after declarations and decorators. The automatic path assumes the registered object remains the final intended class; do not apply replacement decorators to auto-enrolled classes. Explicitly register the final decorated class instead. No reload or hot swap is supported.

### 11.2 Implementation (`registry_lab.py`)

Type this implementation into a new file, then explain each validation boundary before running it.

```python
from abc import ABC, abstractmethod
from collections.abc import Mapping
import inspect
import re
from types import MappingProxyType

MAX_ENTRIES = 32
MAX_TEXT = 128
KEY_PATTERN = re.compile(r"[a-z][a-z0-9_]{0,31}")
_AUTO_MARKER = object()


class Handler(ABC):
    @abstractmethod
    def accepts(self, text: str) -> bool:
        raise NotImplementedError


def validate_key(key: str) -> None:
    if type(key) is not str or len(key) > 32 or KEY_PATTERN.fullmatch(key) is None:
        raise ValueError("invalid handler key")


class Registry:
    """Single-writer build phase; read-only mapping after successful seal."""

    def __init__(self) -> None:
        self._entries: dict[str, type[Handler]] = {}
        self._published: Mapping[str, type[Handler]] | None = None

    def register(self, key: str, cls: type[Handler]) -> None:
        if self._published is not None:
            raise RuntimeError("registry already sealed")
        validate_key(key)
        if not isinstance(cls, type) or not any(base is Handler for base in cls.__mro__):
            raise TypeError("expected actual Handler subclass")
        if key in self._entries:
            raise ValueError("duplicate handler key")
        if len(self._entries) >= MAX_ENTRIES:
            raise ValueError("registry capacity exceeded")
        self._entries[key] = cls

    def seal(self) -> Mapping[str, type[Handler]]:
        if self._published is not None:
            return self._published
        if not self._entries:
            raise ValueError("cannot seal an empty registry")
        for cls in self._entries.values():
            if inspect.isabstract(cls):
                raise TypeError("abstract handler")
            method = inspect.getattr_static(cls, "accepts")
            if not inspect.isfunction(method) or inspect.iscoroutinefunction(method) or inspect.isgeneratorfunction(method) or inspect.isasyncgenfunction(method):
                raise TypeError("expected ordinary synchronous method")
            try:
                inspect.signature(cls).bind()
                inspect.signature(method, follow_wrapped=False).bind(object(), "sample")
            except (TypeError, ValueError) as exc:
                raise TypeError("unsupported handler call shape") from exc
        self._published = MappingProxyType(dict(self._entries))
        return self._published

    def run(self, key: str, text: str) -> bool:
        if self._published is None:
            raise RuntimeError("registry not sealed")
        validate_key(key)
        if type(text) is not str or len(text) > MAX_TEXT:
            raise ValueError("invalid text")
        cls = self._published[key]
        outcome = cls().accepts(text)
        if type(outcome) is not bool:
            raise TypeError("handler must return bool")
        return outcome


def make_auto_root(registry: Registry) -> type[Handler]:
    class AutoRoot(Handler):
        _registry_root_marker = _AUTO_MARKER

        def __init_subclass__(cls, *, key: str, **kwargs):
            # Detect distinct registry roots before forwarding the consumed key.
            roots = sum(
                vars(base).get("_registry_root_marker") is _AUTO_MARKER
                for base in cls.__mro__[1:]
            )
            if roots != 1:
                raise TypeError("mixing registry roots is unsupported")
            super().__init_subclass__(**kwargs)
            registry.register(key, cls)

    return AutoRoot


class NonEmpty(Handler):
    def accepts(self, text: str) -> bool:
        return bool(text.strip())


class Short(Handler):
    def accepts(self, text: str) -> bool:
        return len(text) <= 8


def build_explicit() -> Registry:
    registry = Registry()
    registry.register("nonempty", NonEmpty)
    registry.register("short", Short)
    registry.seal()
    return registry


def build_automatic() -> Registry:
    registry = Registry()
    root = make_auto_root(registry)

    class AutoNonEmpty(root, key="nonempty"):
        def accepts(self, text: str) -> bool:
            return bool(text.strip())

    class AutoShort(root, key="short"):
        def accepts(self, text: str) -> bool:
            return len(text) <= 8

    # Check the final named objects match the enrollment before publication.
    # No class replacement decorators are used here.
    snapshot = registry.seal()
    if snapshot["nonempty"] is not AutoNonEmpty or snapshot["short"] is not AutoShort:
        raise RuntimeError("unexpected enrolled class identity")
    return registry


if __name__ == "__main__":
    for build in (build_explicit, build_automatic):
        r = build()
        print(build.__name__, r.run("nonempty", "hello"), r.run("short", "123456789"))
```

Run `python -W error registry_lab.py`. Expected two lines ending in `True False`.

**Walkthrough:** `register` only modifies a building registry after validating key, class ancestry, collision and capacity. It does not instantiate handlers. The auto root captures a registry rather than relying on a global class dictionary. `key` is consumed by its hook; other options go to the cooperative chain. The marker check rejects two separately created roots in the supported cooperative case. This is not protection against malicious classes that override hooks or spoof metadata; those are outside the trusted-code contract. Subclasses of an automatic root must supply a key again, even if derived indirectly. A missing key fails with `TypeError`.

`seal()` verifies the completed classes and creates a proxy of a private copy only after every candidate passes. If validation fails, the registry remains unpublished; discard it under the startup policy. A second successful `seal()` returns the same snapshot, not a new registry generation. `inspect.getattr_static()` obtains the raw method without triggering its descriptor in the normal case. The restricted method form rejects static/class methods and native methods, deliberately trading flexibility for ease of learning. `signature.bind` validates whether the call shape works, not whether exact annotations, signatures or effects are correct; even `follow_wrapped=False` does not prevent custom `__signature__` metadata. Decorated or malicious callables can mislead inspection. The behavior tests and trusted code review remain mandatory.

`build_automatic()` verifies identity before returning the registry to a consumer; although internally sealed just before that check, the registry is not externally published if the check fails. In this lab, all actual handlers are defined without decorators and the composition function retains both final names. A later extension should validate expected identities before sealing if its publication mechanism makes seal visible to other threads. Do not generalize this implementation to an arbitrary plugin manager. Registry type annotations are useful for ordinary static checks, but deriving from a variable returned by `make_auto_root()` may require an explicit static interface, different factory design or checker-specific handling. Do not suppress all checker errors. The explicit form is more straightforward for static analysis.

### 11.3 Independent test oracle (`test_registry.py`)

Write expected outcomes before running the tests. These tests use `unittest` so no dependency installation is necessary. Avoid reading private dictionary state to establish correctness; observe public behavior or sealed snapshots.

```python
from concurrent.futures import ThreadPoolExecutor
import unittest
from registry_lab import (
    Handler, NonEmpty, Short, Registry, make_auto_root,
    build_explicit, build_automatic,
)


class RegistryTests(unittest.TestCase):
    def test_both_paths_domain_behavior(self):
        cases = [
            ("nonempty", "", False), ("nonempty", "  ", False),
            ("nonempty", "a", True), ("short", "", True),
            ("short", "a" * 8, True), ("short", "a" * 9, False),
            ("nonempty", "a" * 128, True), ("short", "é" * 8, True),
        ]
        for build in (build_explicit, build_automatic):
            r = build()
            for key, text, expected in cases:
                with self.subTest(build=build.__name__, key=key, text=text):
                    self.assertIs(r.run(key, text), expected)

    def test_duplicate_preserves_original(self):
        r = Registry()
        r.register("text", NonEmpty)
        with self.assertRaises(ValueError):
            r.register("text", Short)
        with self.assertRaises(ValueError):
            r.register("text", NonEmpty)
        self.assertIs(r.seal()["text"], NonEmpty)

    def test_invalid_keys_and_boundary(self):
        r = Registry()
        for key in ("", "A", "a-b", "1a", "a\n", "a" * 33, "é", None, 7):
            with self.subTest(key=key), self.assertRaises(ValueError):
                r.register(key, NonEmpty)
        r.register("a" * 32, NonEmpty)
        self.assertEqual(list(r.seal()), ["a" * 32])

    def test_capacity(self):
        r = Registry()
        for i in range(32):
            r.register(f"k{i}", NonEmpty)
        with self.assertRaises(ValueError):
            r.register("extra", Short)
        self.assertEqual(len(r.seal()), 32)

    def test_wrong_class_and_virtual_class(self):
        class Foreign:
            pass
        Handler.register(Foreign)
        self.assertTrue(issubclass(Foreign, Handler))
        r = Registry()
        for cls in (Foreign, object, NonEmpty()):
            with self.assertRaises(TypeError):
                r.register("bad", cls)
        r.register("ok", NonEmpty)
        self.assertEqual(set(r.seal()), {"ok"})

    def test_abstract_candidate_cannot_publish(self):
        r = Registry()
        root = make_auto_root(r)
        class Abstract(root, key="abstract"):
            pass
        with self.assertRaises(TypeError):
            r.seal()
        with self.assertRaises(RuntimeError):
            r.run("abstract", "a")

    def test_constructor_shape(self):
        class NeedsArg(Handler):
            def __init__(self, value):
                self.value = value
            def accepts(self, text):
                return True
        r = Registry()
        r.register("bad", NeedsArg)
        with self.assertRaises(TypeError):
            r.seal()

    def test_method_shape_and_async(self):
        class Wrong(Handler):
            def accepts(self):
                return True
        class Async(Handler):
            async def accepts(self, text):
                return True
        for cls in (Wrong, Async):
            r = Registry()
            r.register("bad", cls)
            with self.assertRaises(TypeError):
                r.seal()

    def test_seal_and_snapshot(self):
        r = Registry()
        with self.assertRaises(ValueError):
            r.seal()
        r.register("text", NonEmpty)
        with self.assertRaises(RuntimeError):
            r.run("text", "a")
        snapshot = r.seal()
        self.assertIs(r.seal(), snapshot)
        with self.assertRaises(TypeError):
            snapshot["other"] = Short
        with self.assertRaises(RuntimeError):
            r.register("other", Short)
        self.assertEqual(set(snapshot), {"text"})

    def test_invalid_request(self):
        r = build_explicit()
        with self.assertRaises(KeyError):
            r.run("missing", "a")
        for text in (None, 1, b"a", "a" * 129):
            with self.assertRaises(ValueError):
                r.run("short", text)
        with self.assertRaises(ValueError):
            r.run("../x", "a")

    def test_invalid_output_and_exception_propagate(self):
        class WrongResult(Handler):
            def accepts(self, text):
                return 1
        class Raises(Handler):
            def accepts(self, text):
                raise LookupError("synthetic failure")
        r = Registry()
        r.register("wrong", WrongResult)
        r.register("raises", Raises)
        r.seal()
        with self.assertRaises(TypeError):
            r.run("wrong", "a")
        with self.assertRaisesRegex(LookupError, "synthetic failure"):
            r.run("raises", "a")

    def test_auto_root_isolation_and_duplicate(self):
        left, right = Registry(), Registry()
        L, R = make_auto_root(left), make_auto_root(right)
        class A(L, key="same"):
            def accepts(self, text): return True
        class B(R, key="same"):
            def accepts(self, text): return False
        with self.assertRaises(ValueError):
            class Duplicate(L, key="same"):
                def accepts(self, text): return False
        self.assertIs(left.seal()["same"], A)
        self.assertIs(right.seal()["same"], B)
        self.assertIs(left.run("same", "a"), True)
        self.assertIs(right.run("same", "a"), False)

    def test_auto_cooperation_and_missing_key(self):
        r = Registry()
        root = make_auto_root(r)
        class Tagged:
            def __init_subclass__(cls, *, tag, **kwargs):
                super().__init_subclass__(**kwargs)
                cls.tag = tag
        class A(root, Tagged, key="text", tag="v1"):
            def accepts(self, text): return True
        self.assertEqual(A.tag, "v1")
        with self.assertRaises(TypeError):
            class Missing(A, tag="v2"):
                pass
        with self.assertRaises(TypeError):
            class Extra(root, key="extra", typo=True):
                def accepts(self, text): return True
        self.assertEqual(set(r.seal()), {"text"})

    def test_cross_root_rejected(self):
        left, right = Registry(), Registry()
        L, R = make_auto_root(left), make_auto_root(right)
        with self.assertRaises(TypeError):
            class Mixed(L, R, key="mixed"):
                def accepts(self, text): return True
        for r in (left, right):
            with self.assertRaises(ValueError):
                r.seal()

    def test_concurrent_reads(self):
        r = build_automatic()
        values = ["", "a", "a" * 8, "a" * 9] * 8
        with ThreadPoolExecutor(max_workers=4) as pool:
            actual = list(pool.map(lambda text: r.run("short", text), values))
        self.assertEqual(actual, [True, True, True, False] * 8)


if __name__ == "__main__":
    unittest.main()
```

Run `python -W error -m unittest -v test_registry`. All 15 tests should pass. The test for virtual subclasses creates a local class and registers it with the lab ABC, not with the application registry. Other tests do not depend on the ABC cache or class identity of that local foreign class. Worker tests run bounded pure functions against an already sealed registry. They do not prove arbitrary plugin thread safety or certify free-threaded CPython. For full test isolation, rerun the suite in a fresh process.

### 11.4 Guided modifications and measurable acceptance

1. Predict which test fails if duplicate checking is removed. In a disposable copy only, remove the guard, run the unchanged tests, save the failing output, then restore and rerun.
2. Introduce a third local handler `AsciiOnly` returning `text.isascii()`. Add it explicitly and automatically in separate fresh registry instances. Specify the empty-string expectation (`False`), normal ASCII, non-ASCII and invalid input cases before coding. Add tests for both construction paths.
3. Demonstrate that creating ten instances of an already enrolled class does not add registry entries. Count mappings, not instance identities. Add a test without exposing the private dictionary.
4. Draw a sequence diagram for both paths; include failed class definition and failed seal. Explain which failures can leave an unpublished candidate partially populated.
5. Write a short architecture decision record (ADR): context, options, selected approach, trade-offs, rollback and test evidence. Prefer explicit assembly unless your documented requirement truly needs class-time enrollment.

Deliver the source/test pair, actual environment, unchanged initial test results, mutation evidence, extended tests, diagram and ADR. Acceptance: every normal/boundary/negative test passes after restoration; duplicate entries are preserved; invalid requests never invoke handlers; each root is independent; dispatch occurs only after validation; no uncontrolled imports or shared mutable registry during serving. To verify invalid requests do not call handlers, add a local probe counting calls and assert zero for invalid input; the provided suite checks the rejected results but this extra probe is your task. No claim of full plugin security or production readiness follows from passing the lab.

## 12. Independent programming exercises

Use the shared environment, safety constraints and test workflow of Section 3. Implement without AI first; write your own tests in separate files. Every exercise requires a short design note, input/output contract, actual command and results, negative cases and a verbal or written defense. Save only synthetic fixtures. Stop on unexpected errors; restore any intentionally faulty code and delete temporary artifacts after evidence is captured.

### E01 — subclass configuration without registry (foundation–intermediate)

**Purpose:** Understand hook timing and inheritance. **Prerequisite:** Section 5. Implement a `Sized` parent accepting `limit` in 1–64; use an omitted-value sentinel so indirect subclasses inherit the parent's limit unless they override it. Use exact integer checks, reject `bool`, consume the option and forward the rest. Return no replacement class. Demonstrate two independent branches and count events before/after constructing instances. Test bounds 1,64, 0,65, True, unknown keyword and omitted option. Hint 1: distinguish omission from `None`. Hint 2: assign only after validation and cooperative delegation. Acceptance: valid subclass attributes match your written table; invalid definitions raise and do not create new named bindings; instance construction does not rerun the hook.

### E02 — cooperative metadata mixins (intermediate)

**Purpose:** Diagnose MRO and option ownership. **Prerequisite:** Section 6. Implement two mixins with distinct `category` and `revision` keywords and a common root. `category` is one of `text`/`number`; `revision` is an exact positive integer <= 10. Record a before/after trace for both base orders. Require invalid configuration to raise an explicit exception, unknown options to fail at the terminal hook, and root execution once per target class. Start with a missing `super()` bug and prove a test detects it. Hint: calculate `__mro__` first; validate own inputs before delegation if possible. Acceptance: fixed chain works in both supported base orders, invalid inputs are rejected, and the recorded trace matches your prediction. Do not claim side effects are transactional.

### E03 — independent registry roots (intermediate–advanced)

**Purpose:** Ownership and duplicate policy. **Prerequisite:** Sections 7 and 11. Implement a factory that creates a root with a private registry of trusted validators. Add a public read-only snapshot and reject duplicate keys. Design either reject-all or same-object-idempotent semantics; state which. Test same key across two roots, duplicate within one, indirect subclass with missing key, and late registration after seal. For cross-root inheritance, explicitly reject or document a fully tested cooperative policy. Hint: capture the owner in a closure; don't mutate an inherited mapping through arbitrary subclasses. Acceptance: one root cannot affect the other using the public API, duplicate failure preserves previous entries, and all negative tests pass. No global reset API.

### E04 — import-time failure and rollback design (advanced)

**Purpose:** Investigate lifecycle effects. **Prerequisite:** Section 8 and Module 08. In a temporary directory create three fixed local modules: base, successful plugin, failing plugin. Run a subprocess that captures the candidate registry before and after each import; reproduce a partial registration after the failing plugin's declaration, then demonstrate a safer explicit composition design where the failing module never gets registered. Do not modify `sys.modules`, import arbitrary names, or install packages. Use a ten-second subprocess timeout and cleanup. Hint: keep registry state in a module separate from the failing plugin, and only register after import succeeds. Acceptance: logs demonstrate the partial side effect, then a second clean process demonstrates the explicit design; explain why neither controls arbitrary module side effects.

### E05 — validator registry composition review (advanced)

**Purpose:** Apply engineering judgment and bounded concurrency. **Prerequisite:** Sections 9–11. Without copying the lab implementation, create a class registry and an ordinary function registry implementing two pure text operations with the same stable keys and result contract. Bound keys/input/count, reject duplicates, build read-only snapshots, and dispatch using four workers over at most 32 requests. Add a missing-key test, type boundary tests, duplicate mutation test and one handler failure test. Compare setup complexity, call shape, typing, state ownership and loading behavior. Hint: write a small explicit interface and inject it into the consumer; no decorator/hook required for the function design. Acceptance: equivalent tested behavior; no shared registry mutation during requests; a justified choice and documented failure/rollback plan. No benchmark target or mandatory dynamic solution.

## 13. Systematic debugging and code review

When a plugin is missing, follow the pipeline, not random attribute mutation:

| Symptom | Diagnostic | Repair strategy |
|---|---|---|
| Key missing | Check intended distribution, module load, class definition, registry owner and snapshot generation | Load only reviewed modules at startup; explicitly register intended final class |
| Unexpected duplicate | Inspect safe key, class `__module__`, `__qualname__`, identity and import history | Reject, resolve startup configuration; avoid reload of active plugins |
| Hook not called | Inspect `cls.__mro__` and each relevant `vars(base)` entry | Restore cooperative `super()`; ensure actual subclass creation, not ABC registration |
| `TypeError` for keyword | Trace consumed versus forwarded options, including terminal `object` hook | Correct spelling/ownership; don't discard unknown kwargs |
| Abstractness or shape failure | Inspect completed class using `inspect.isabstract`, static lookup and `signature.bind` | Fix implementation or choose supported explicit adapter |
| Mapping unexpectedly changes | Compare proxy of original dictionary with proxy of copy | Copy at seal; do not publish mutable backing dictionary |
| Wrong class after decoration | Compare registry identity against final decorated name | Prefer explicit registration after decoration; discard failed candidate |
| Tests depend on execution order | Re-run one test in a fresh process; check global state | Instantiate fresh owner/root per case |
| Worker errors | Check published generation and actual handler state, exception and output contract | Do not blame GIL or bypass validation; reproduce with one worker first |

Use small sanitized diagnostics: safe configured key, module name, class qualified name and approved version. Do not dump `vars()` on arbitrary live plugin instances or leak raw configuration. Introspection can execute code; restrict it to reviewed objects. Preserve the original traceback internally where appropriate. Never catch every exception and convert it to a missing plugin or a false domain result.

Code review questions: Who owns the registry? When does it mutate? Does every hook forward keywords? Can a failed definition leave side effects? Are identifiers validated before lookup? Are duplicates rejected before insertion? Is the final class identity intended? Are classes verified after definition? Are test fixtures independent? Is the map read-only at publication? Are actual handlers bounded, trusted and tested? Can a caller choose an unauthorized operation simply by guessing a key? If a simple dictionary of trusted functions suffices, explain why inheritance was chosen.

## 14. Performance, resource management and engineering trade-offs

For ordinary string-key dictionaries, expected lookup and insertion are approximately constant time under ordinary hashing assumptions, not worst-case guarantees. Validating and hashing a key of length `k` costs O(k) in a conservative model (cached hashes may reduce work). Checking nominal ancestry scans the MRO of length `m`, O(m). Hook chains cost at least the number of cooperating hooks plus their work; arbitrary hook code can perform unbounded work. Sealing an `n`-entry registry copies O(n) references and inspects `n` candidates, with additional cost per signature. It does not copy each class. Memory for the mapping scales with entries plus references to retained classes; exact bytes depend on runtime and implementation. `n` <= 32 and `k` <= 32 in the lab are chosen resource bounds, not universal limits.

Dispatch adds validation, dictionary lookup, constructor and method cost. The handler dominates many real workloads. Here length checks and stripping are bounded by 128 code points. A factory that creates extra roots and subclasses adds class construction and memory costs. Do not benchmark just a dictionary lookup and claim that plugin execution is faster. Compare equal functional workloads, separate startup from steady state, capture all samples, and test correctness before timing.

### Demonstration K — bounded comparison (`k_timing.py`)

```python
from statistics import median
from timeit import repeat

class Handler:
    pass

class Known(Handler):
    pass

explicit = {"sample": Known}

def build_explicit():
    return {"sample": Known}

def build_auto():
    entries = {}
    class Root:
        def __init_subclass__(cls, *, key, **kwargs):
            super().__init_subclass__(**kwargs)
            entries[key] = cls
    class Generated(Root, key="sample"):
        pass
    return entries

assert set(build_explicit()) == set(build_auto()) == {"sample"}
for name, fn in (("explicit setup", build_explicit), ("automatic setup", build_auto)):
    samples = repeat(fn, repeat=3, number=20)
    print(name, "seconds per batch of 20:", samples, "median:", median(samples))
assert explicit["sample"] is Known
```

This deliberately measures two different *setup* strategies: the explicit version reuses an already defined class and the automatic version creates a root and subclass every call. Both produce a mapping with one key, but their type identity and definition workloads differ. It is not a fair measurement of hook-only overhead or a basis for a universal speed ratio. Each repetition creates at most 40 classes. `timeit` normally disables cyclic GC during the timed interval; discarded local class cycles may survive until later collection, and the experiment is bounded. Compare raw samples and record environment, startup versus steady-state assumptions and timing noise. No target speed is required. For a fairer benchmark, design identical class creation workloads with and without a hook and include realistic startup work; use Module 21 methodology.

Decision ladder: ordinary direct function → explicit callable or class registry → subclass hook only if class-time behavior is essential → custom metaclass only if documented requirements exceed these mechanisms. A simpler implementation is easier to inspect, type-check, test, package, reload safely and explain to another engineer. Framework integration can justify automatic registration; novelty cannot.

## 15. Compatibility and implementation distinctions

| Item | Documented availability/scope | Verification approach |
|---|---|---|
| `__init_subclass__`, `__set_name__` | Introduced in Python 3.6 via PEP 487 | Run lifecycle and cooperative traces on supported interpreters |
| `MappingProxyType` | Python 3.3+; read-only view of underlying mapping | Test live versus copied view |
| `importlib.metadata` | Python 3.8+; selection interface introduced 3.10; current return style from 3.12 | Check exact runtime docs; don't execute arbitrary entry points |
| `dict[str, type[Handler]]` | Built-in generics from Python 3.9; union `|` syntax for these annotations from 3.10 | Common lab targets 3.13; test actual target versions before claiming support |
| ABC/protocol semantics | Abstractness and virtual inheritance differ from nominal ancestry; runtime protocol checks do not enforce signatures | Verify final class after construction, behavior tests |
| Free-threaded/other implementation | Language hooks remain documented; synchronization, performance and native compatibility vary | Actual build tests required; no concurrency guarantee inferred from GIL |

The normal language-level class lifecycle is not a promise about private interpreter functions. In CPython 3.13.5, the internal class construction path invokes the attribute-name setup before the subclass initialization step; the latter effectively looks up the inherited hook through `super(new_class, new_class)`, calls it with class-header keywords and discards its return object. This explains why the new class's own newly defined hook is not the initial target. These are implementation observations for the tagged version, not public C APIs to call. Custom metaclasses, alternative implementations and future versions may use different internal machinery; rely on documented semantics and behavioral tests. Comprehensive metaclass and runtime source exploration belongs in 26.07 and Module 27.

The examples use no third-party dependencies. Their intended baseline is 3.13, not a promise of compatibility with every Python 3.6+ interpreter just because the hook was introduced in 3.6. Record exact version, implementation, OS, architecture and build for each run; use Module 24 policy and real target interpreter tests. Optional builds are not required for this lesson. Use the project-approved maintained patch release in practice rather than assuming the teaching minor version is automatically the latest suitable runtime.

## 16. Real-world engineering applications

| Engineering domain | Application | Architectural constraint |
|---|---|---|
| Backend/API | Strategy selection for known validation operations | Authorization independent of key; explicit startup composition |
| Data engineering | Registry of schema checks and bounded record transformations | Stable operation IDs, data-contract versions and deterministic job manifests |
| ML engineering | Select model-evaluation or preprocessing adapters | Training/inference contract and reproducibility; no class generation per request |
| MLOps/platform | Versioned deployment adapters and metric exporters | Vetted artifacts, startup validation, registry generation tied to deployment |
| Generative AI | Named evaluation components or approved provider adapters | No arbitrary provider import from prompts; clear error and cost boundaries |
| Agentic AI | Approved tool catalog keyed by operation identifiers | Tool identity is not permission; separate policy, validation and execution controls |
| DevOps/SRE | Health-check or diagnostic adapter catalog | Avoid import-time network calls; deterministic startup and sanitized failures |
| AI infrastructure | Trusted backend selection and cost-policy strategies | Build/ABI checks, isolation and rollout handled by platform layer |

In a real AI task runner, the model proposes a structured operation key and arguments. The application validates both, authorizes the action, selects a reviewed handler from a registry and checks the result. The model does not choose a Python module path or run arbitrary source. The present lab demonstrates only a local dispatch mechanism; authorization, external service integration, monitoring and distributed resource management belong in later projects/disciplines.

## 17. Independent knowledge assessment

Answer without notes or AI; predict the examples before running them. Use the answer guide only after your first attempt.

1. What is the difference between `__init__` and `__init_subclass__`? Which object does each receive?
2. Does defining `Base` call the hook that `Base` defines for its own future descendants?
3. Why is the hook treated as a class method even without `@classmethod`?
4. Describe the order of class body, `__set_name__`, inherited hook, class decorator and name binding.
5. Which keywords does a cooperative hook forward? What happens to an unrecognized keyword at `object`?
6. In a diamond, why should `super()` be used rather than manually calling both parents?
7. If a child class uses an inherited hook with a required `key`, must its own descendant supply a key again?
8. Why is a class name a poor universal registry key?
9. Why can a failed class decorator leave a registry entry despite the absence of the final class binding?
10. What distinguishes discovery, import, registration and authorization?
11. Does ordinary repeated import necessarily recreate a subclass? What about reload?
12. Why does `ABC.register()` differ from a subclass registration hook?
13. Does an ABC or `signature.bind()` establish correct return behavior?
14. Why use a proxy of a copy rather than a proxy of the original dictionary?
15. Why is a read-only registry not a guarantee of thread-safe handler execution?
16. Why can holding registry entries retain memory after deleting a class name?
17. Explain why rejecting a duplicate before insertion is preferable to silent replacement. Is this check atomic across threads?
18. When would you choose explicit registration over a subclass hook for an AI task runner?

### Answer guide

1. Instance `__init__` initializes an instance; the subclass hook receives the new class during class creation.
2. No; a parent hook may run for `Base`, but the newly defined hook is for its descendants.
3. Python gives this specially named method class-method binding when it is defined as an ordinary function in the class body.
4. Body execution, class construction, name hooks, inherited subclass hook, decorators, final binding under normal `type` construction.
5. Consume only owned options, forward the rest. The default terminal hook rejects extra arguments.
6. `super()` follows the actual MRO, preserving cooperative mixins and avoiding duplicate shared-ancestor work if each hook cooperates.
7. Yes, for that required keyword under normal inherited-hook behavior; the parent hook runs again.
8. Names can collide or change independently of a stable public contract; class identities can differ even with the same name.
9. The hook mutates state before decoration; Python does not roll back arbitrary earlier side effects.
10. Discovery identifies candidates; import loads/executes module code; registration adds approved implementations; authorization decides if a caller may use one.
11. A cached ordinary import normally reuses the module; reload reexecutes module code and can recreate classes while old references survive.
12. ABC virtual registration changes subclass checks without ordinary inheritance/class construction.
13. No. ABCs constrain abstractness; binding checks argument shape. Behavior and output require independent checks.
14. A proxy of a mutable original reflects later changes; copying isolates the mapping structure before wrapping.
15. Classes, methods, instances and other state may still be mutable, unsynchronized or unsafe.
16. Strong references from the mapping keep classes reachable, potentially retaining other objects too.
17. Preserve the agreed mapping and fail loudly. Checking then inserting is not a synchronization transaction.
18. Explicit startup assembly is deterministic and reviewable, can select final decorated objects, avoids hidden import-time registration and is easier to test. Use hooks only for a specific convention/requirement.

## 18. Mastery, evidence and curriculum handoff

### 18.1 AI-assisted coding verification

Before consulting AI, implement a registry from the requirements in Section 11 without copying. Write negative tests first and save them. After using AI for review, inspect every change: did it remove a guard, weaken a test, catch exceptions broadly, use a mutable global registry, call a hook twice, replace a class silently, or introduce imports selected by input? Reject fabricated execution claims and tests that only mock the registry. Keep the tests independent of the implementation. Reproduce an actual failure, fix the implementation (not the expected result), and defend the MRO and startup sequence without AI. Try at least two deliberate faulty variants such as removing duplicate rejection or accepting integer results as truthy booleans; restore the correct implementation and rerun unchanged tests. Never introduce a dangerous import or execute unknown code as a mutation experiment.

### 18.2 Evidence record and completion gate

Record the following in your learning log (use approved shared templates if available): date, exact lesson path, source/runtime version, OS/architecture/build, commands, actual outputs, assertion/test counts, failure and correction evidence, synthetic inputs, exercise artifacts, code review notes, ADR, remaining unverified compatibility rows and independent defense. Do not copy the predicted output as an observed result. Capture real measurements only if you ran them; report missing interpreters explicitly. Record no secrets, arbitrary environment dumps or unrelated local paths.

Suggested lesson gate (subject to approved stage policy):

- [ ] Prerequisite diagnostic completed and any gaps remediated.
- [ ] All demonstrations reproduced with explained hook and import traces.
- [ ] Guided lab executed, 15 initial tests passed, added probe and handler tests passed.
- [ ] At least two intentional defects caught by unchanged tests; correct version restored.
- [ ] Five independent exercises completed with positive, boundary and failure evidence.
- [ ] At least 15 of 18 assessment answers correct after independent first attempt and corrections; all security, correctness and lifecycle questions understood regardless of score.
- [ ] Explain cooperative MRO, automatic versus explicit registration, failed-definition residue and snapshot semantics without AI.
- [ ] ADR justifies simplest sufficient design and documents trust, publication, rollback and compatibility limitations.

A failing safety, correctness or lifecycle requirement cannot be compensated by a high score. If a mandatory prerequisite or evidence requirement remains unavailable, mark the gate blocked and resolve it with the appropriate curriculum owner. This lesson's completion does not establish mastery of all metaprogramming, plugin packaging or runtime internals.

### 18.3 Downstream handoff

Next: [26.06 — `type` and dynamic class creation](../SC03-Dynamic-Class-Creation-and-Metaclasses/06-type-and-dynamic-class-creation.md). You will examine the one-argument and three-argument forms of `type`, namespace construction and the boundaries of dynamic class creation. Later, 26.07 covers metaclasses; 26.10–11 and the module project apply explicit, validated dispatch. Transfer the registry ownership, duplicate policy, startup publication and negative tests into the stage-level plugin-based task execution engine (Project 09) and production Python application (Project 10). Do not assume those projects are implemented or accepted merely by completing this lesson.
