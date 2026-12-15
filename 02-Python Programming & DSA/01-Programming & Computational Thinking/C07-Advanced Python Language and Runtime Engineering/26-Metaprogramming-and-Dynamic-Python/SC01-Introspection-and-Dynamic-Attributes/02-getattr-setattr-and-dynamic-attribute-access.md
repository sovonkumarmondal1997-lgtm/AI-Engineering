# 02 — `getattr`, `setattr` and Dynamic Attribute Access

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C07-Advanced Python Language and Runtime Engineering/`  
**Module:** `26-Metaprogramming-and-Dynamic-Python/`  
**Subcategory:** `SC01-Introspection-and-Dynamic-Attributes/`  
**Lesson:** 26.02 — Core  
**Teaching runtime:** CPython 3.13; standard library only  
**Suggested study time:** 3–4 hours excluding prerequisite revision; progress depends on demonstrated understanding.

## 1. Purpose and learning outcomes

In [Lesson 26.01](01-introspection-with-inspect-and-dir.md), you learned to discover the shape of an object and to distinguish ordinary inspection from static inspection. This lesson moves from discovery to controlled runtime access and modification. Instead of knowing every attribute name when you write the program, you may receive a name while the program is running. A configuration adapter might receive `batch_size`, or a framework might select a known method from a trusted interface.

Dynamic attribute access is not inherently a better design. It makes code adaptable but can conceal dependencies, call unexpected code, bypass business rules or complicate debugging. The engineering goal is to know when it is justified, how Python resolves the request, and how to constrain it.

After completing this lesson, you should be able to:

- Explain the difference between a namespace entry and an attribute resolved at runtime, including class and instance attributes.
- Read, assign, check and delete attributes using the four built-in functions and predict their return values and errors.
- Trace ordinary instance lookup through the class MRO, data descriptors, instance storage, non-data descriptors and fallback hooks.
- Explain why a bound method receives an instance, why a read-only property cannot normally be shadowed, and why deletion can reveal an inherited value.
- Implement narrow, recursion-safe `__getattr__`, `__getattribute__`, `__setattr__` and `__delattr__` hooks, and decide when they should not exist.
- Distinguish absent attributes, attributes containing `None`, descriptor failures and other operational errors.
- Build and test an allowlisted training-configuration adapter that rejects invalid names and values before mutation.
- Prefer explicit properties, methods, mappings and typed interfaces where they express the requirements more clearly.
- Independently debug, review and defend a dynamic design without relying on AI-generated answers.

**Scope:** Reuse Module 13's data model and MRO rather than reconstructing it in full. Lesson 26.03 owns advanced decorators, 26.04–07 own class construction and metaclasses, and 26.08–11 own ASTs, dynamic execution, declarative APIs and registries. Module 27 owns detailed interpreter execution, specialization and runtime diagnostics.

## 2. Prerequisites and entry diagnostic

| Earlier owner | Required understanding | Independent check |
|---|---|---|
| 02, 04, 05 | Object references, strings, dictionaries, functions, scope | Explain `obj.name` versus a local variable called `name`. |
| 06 | Exception handling and chaining | Catch only the expected exception from a narrow operation. |
| 10 | Instance and class attributes, inheritance, `self` | Predict what happens if an instance shadows an inherited class value. |
| 11 | Type annotations and runtime validation | Explain why `isinstance(True, int)` is true but a batch size of `True` is invalid. |
| 12–13 | Methods, descriptors, properties, MRO, slots | Trace a property getter and a bound method; distinguish a data descriptor from a non-data descriptor. |
| 09, 16, 17, 20, 23 | Tests, explicit interfaces, security, code review | Write a test showing a rejected input leaves state unchanged. |
| 24, 26.01 | Version awareness, `inspect.getattr_static`, `dir`, signatures | Explain why a static inspection result need not equal an ordinary lookup result. |

Try the checks without AI. If you cannot explain the descriptor case or the difference between a missing value and an operational failure, revisit the relevant lessons before implementing a hook. Completion of earlier material is not inferred from its presence in the curriculum.

## 3. Environment and study workflow

Use a trusted local CPython 3.13 interpreter, terminal and editor in a disposable scratch directory outside the curriculum tree. No installation of third-party dependencies, network access, accelerator, credentials or elevated permission is required. The demonstrations are small and intended for ordinary Linux, Windows or macOS environments; verify any supported environment independently.

```bash
python --version
python -c "import sys,platform,sysconfig; print(sys.implementation.name, platform.python_version(), platform.system(), platform.machine(), sysconfig.get_config_var('Py_GIL_DISABLED'))"
```

Use `python3` or `py -3.13` consistently if appropriate to your system. Record the actual version and implementation. Use a maintained patch release when practising. Do not use `-O` for demonstrations containing assertions; assertions are learning checks, not production validation.

For each named demonstration, save the complete Python block as its suggested filename and run `python filename.py` in a fresh process. Predict the outcome before running, record actual output, explain each step, change one condition, and add a negative test. The outputs and assertions in this lesson describe expected behavior, not your own observed evidence. Use only the synthetic objects provided. Do not apply these mechanisms to arbitrary objects from third-party plugins, real services or production model instances.

The guided exercise includes two cooperating files; run its tests as directed. For each experiment use a small workload, stop on unexpected failure, and do not increase recursion limits. For a process that does not finish promptly, interrupt it and investigate rather than repeating it indefinitely. Optional benchmark: five repeats of 50,000 operations, no production workloads. Keep a record of commands and results, then remove scratch files when no longer needed.

## 4. First principles: a name is not the value

### 4.1 Fixed and runtime-selected names

A name in source code, such as `settings.batch_size`, is fixed in the source. A variable holding a name can instead select an attribute when the program runs. Consider `field = "batch_size"`. The expression `settings.field` requests an attribute literally called `field`; it does not substitute the variable's contents. The expression `getattr(settings, field)` requests `batch_size`.

| Term | Meaning |
|---|---|
| Attribute | A name resolved on an object. It may refer to stored state, an inherited value, a computed property or a dynamically supplied value. |
| Namespace | A mapping associating names with objects; not every object stores its attributes in a regular dictionary. |
| Instance attribute | State associated with one instance, often in its instance dictionary or slots. |
| Class attribute | A name defined on a class; instances may inherit access to it. |
| Shadowing | A nearer binding wins over another binding of the same name, subject to descriptor precedence. |
| Descriptor | An object whose type implements one or more of `__get__`, `__set__`, `__delete__`, participating in managed attribute access. |
| Dynamic access | Reading, assigning or deleting an attribute selected at runtime, or implementing runtime lookup behavior. |
| Delegation | Forwarding a selected request to another object rather than duplicating implementation. |
| Invariant | A condition that must remain true whenever an object is in a valid externally observable state. |
| Trust boundary | The point where data or code enters from a less trusted source and must be constrained. |

### 4.2 Namespaces and object references

```text
                 class Settings
                 namespace: batch_size -> 8
                      ^              ^
                      | type         | type
                 instance a      instance b
                 storage:        storage:
                 batch_size->16  (empty)

Read a.batch_size: 16 (instance binding wins for this ordinary class value)
Read b.batch_size: 8  (class fallback)
```

The class value is not copied into each instance when the instance is created. Assigning an ordinary attribute on `a` usually introduces or replaces an instance binding, not the class binding. Deleting that instance binding can reveal the class binding again. Mutable class attributes can still be shared between instances when accessed and mutated rather than rebound, so do not use them for independent configuration state.

**Demonstration A — `demo_a_namespaces.py`**

```python
class Settings:
    batch_size = 8


a = Settings()
b = Settings()
field = "batch_size"
print(getattr(a, field), getattr(b, field))
assert vars(a) == {}
assert vars(Settings)[field] == 8

assert setattr(a, field, 16) is None
assert vars(a) == {"batch_size": 16}
assert Settings.batch_size == 8 and b.batch_size == 8
print(a.batch_size, b.batch_size)

assert delattr(a, field) is None
assert vars(a) == {}
assert a.batch_size == 8
print(a.batch_size, b.batch_size)
```

Expected lines: `8 8`, `16 8`, `8 8`. `vars(Settings)` exposes a read-only mapping view of the class namespace, while `vars(a)` returns the ordinary instance dictionary in this example. Neither enumerates every value reachable through inheritance. Do not directly mutate instance dictionaries to avoid validation hooks; use the supported interface. Slots or extension objects may have no instance dictionary at all.

## 5. The four built-in functions

| API (positional arguments) | Equivalent fixed-name expression | Result | Typical failure behavior |
|---|---|---|---|
| `getattr(obj, name)` | `obj.field` for `name="field"` | Resolved value, possibly a bound method | Propagates `AttributeError` or another exception |
| `getattr(obj, name, default)` | Fixed lookup with an AttributeError fallback | Resolved value or supplied default | Other exceptions still propagate |
| `hasattr(obj, name)` | Attempt ordinary lookup, classify its AttributeError | `True` or `False` | Other exceptions still propagate |
| `setattr(obj, name, value)` | `obj.field = value` | `None` on success | Hook, descriptor or object may reject assignment |
| `delattr(obj, name)` | `del obj.field` | `None` on success | Hook, descriptor or object may reject deletion |

A name must be a string. A string can even contain spaces, dots or other characters not permitted as an ordinary dotted identifier, where the target object allows it. `getattr(obj, "a.b")` asks for **one** name, not a traversal of nested objects. Name mangling of `__private` names is performed for appropriate source identifiers at compilation time, not automatically for runtime strings. Name mangling and underscore conventions are not authorization mechanisms. Avoid generating unusual names in application interfaces.

### 5.1 Defaults, missing values and presence

An attribute containing `None`, `0`, `False` or `""` is not missing. A private sentinel `object()` lets you distinguish absence from any valid value. Compare it with `is`, not equality. The default argument is evaluated before calling `getattr`, even if the attribute exists. Do not place an expensive or side-effecting expression in the default unless you intend it to run. For a deliberately optional field on a trusted simple data object, a sentinel can be appropriate; for a required property it can conceal failure.

**Demonstration B — `demo_b_builtins.py`**

```python
class Record:
    pass


r = Record()
MISSING = object()
for name, value in [("limit", 0), ("enabled", False), ("note", None)]:
    setattr(r, name, value)
    assert hasattr(r, name)
    assert getattr(r, name, MISSING) is value
assert getattr(r, "unknown", MISSING) is MISSING
assert not hasattr(r, "unknown")

# The default is evaluated before the call.
events = []
def default_value():
    events.append("default evaluated")
    return 99

assert getattr(r, "limit", default_value()) == 0
assert events == ["default evaluated"]

# Only a locally controlled demonstration of a non-identifier name.
setattr(r, "display label", "demo")
assert getattr(r, "display label") == "demo"
delattr(r, "display label")
assert not hasattr(r, "display label")
try:
    getattr(r, 5)
except TypeError:
    print("invalid name type")
else:
    raise AssertionError("expected TypeError")

try:
    delattr(r, "unknown")
except AttributeError:
    print("missing deletion")
else:
    raise AssertionError("expected AttributeError")
print("sentinel and falsey values verified")
```

Expected: three lines, `invalid name type`, `missing deletion`, `sentinel and falsey values verified`. Notice that deletion is not automatically idempotent. A second deletion may fail. Deleting an attribute also does not guarantee that its referenced object is destroyed; other references may exist.

### 5.2 A warning about `hasattr`

`hasattr` is not a dictionary membership check. It performs a read, which may call arbitrary code in a property, descriptor or custom hook. A pattern such as `if hasattr(obj, name): value = getattr(obj, name)` can execute that code twice. State may change between the two calls. For a known optional field use one appropriate read, and for a required field prefer direct access and a meaningful error contract. We will examine the important ambiguity in Section 8.

## 6. How ordinary attribute resolution works

### 6.1 Read path for an ordinary instance

The following is a conceptual model for a normal instance that uses the default `object.__getattribute__` implementation. A custom override, class-object lookup, `super()` lookup or special-method lookup can follow a different path. The class's method resolution order (MRO) is the ordered list of classes searched; revisit Module 13 for how that order is constructed.

```text
obj.name / getattr(obj, name)
    |
    v
attribute access mechanism -> __getattribute__(name)
    |
    v    [if using ordinary object lookup]
Find FIRST matching class namespace entry in type(obj)'s MRO
    |
    +-- descriptor with a getter and set/delete capability? -> call getter
    |
    +-- instance storage has name? ------------------------> return stored value
    |
    +-- matching class entry with a getter? ---------------> call getter
    |
    +-- matching plain class entry? ------------------------> return class value
    |
    +-- no result -----------------------------------------> AttributeError

If ordinary access ends with AttributeError and __getattr__ exists:
    invoke fallback hook (even if an existing getter raised AttributeError).
A value returned by fallback is the result; otherwise propagate its error.
```

The MRO search chooses the first class binding before evaluating its descriptor behavior. A subclass's plain value can therefore hide a base class descriptor of the same name. Do not search every base for a data descriptor after a nearer binding has already been chosen. A descriptor that defines `__set__` or `__delete__` is a data descriptor, while a descriptor defining only `__get__` is a non-data descriptor. Read priority requires a getter: a set-only descriptor can handle writes without providing managed reads. For a typical property, getter and descriptor mutation capability are present, even if no setter is supplied; a read-only property still wins over instance storage.

### 6.2 Demonstration of precedence and binding

**Demonstration C — `demo_c_resolution.py`**

```python
class Computed:
    def __get__(self, instance, owner=None):
        if instance is None:
            return self
        return "descriptor result"


class Base:
    label = "base"
    computed = Computed()

    @property
    def status(self):
        return "property result"

    def describe(self, prefix):
        return f"{prefix}:{self.label}"


class Child(Base):
    pass


c = Child()
# Artificial collision fixtures only; never bypass invariants this way in production.
vars(c).update(status="stored status", computed="stored computed", label="child")
assert c.status == "property result"      # data descriptor wins
assert c.computed == "stored computed"    # non-data descriptor shadowed
assert c.label == "child"                 # plain class value shadowed
bound = getattr(c, "describe")
assert bound.__self__ is c
assert bound.__func__ is Base.describe
assert bound("run") == Base.describe(c, "run") == "run:child"

delattr(c, "computed")
assert c.computed == "descriptor result"
delattr(c, "label")
assert c.label == "base"
try:
    setattr(c, "status", "replacement")
except AttributeError:
    print("read-only property rejected assignment")
else:
    raise AssertionError("property was overwritten")

class OtherChild(Base):
    status = "subclass binding"

assert OtherChild().status == "subclass binding"
print("descriptor precedence and bound method verified")
```

Trace: the property in `Base` overrides the artificial stored `status`; the non-data descriptor `Computed` loses to stored `computed`. The method is a function in the class namespace, and its descriptor binding supplies the instance to the call. A function assigned directly into an instance dictionary does not gain this automatic binding. The `OtherChild` example shows why the first matching class binding matters.

Class lookup (`Child.name`) is mediated by its metaclass (normally `type`), not the instance algorithm above. Class-level descriptor access often passes `None` as the instance for descriptors found in the class's MRO. `super()` starts its class search after a specified class. Special method operations such as `len(obj)` generally look up the implementation on the type rather than consulting an instance attribute of the same name. These differences matter when building wrappers: forwarding attributes is not equivalent to transparently implementing every protocol.

### 6.3 Write and delete paths

For ordinary instance mutation, `__setattr__` and `__delattr__` are the entry points. Default behavior consults the matching class descriptor mutation mechanism if present; otherwise it writes to or removes from supported instance storage. A descriptor can refuse mutation. A missing instance binding is not removed from a base class by `del obj.name`. Deleting `Class.name` instead changes that class if permitted, potentially affecting many instances. Avoid class mutation in shared application code.

```text
setattr(obj, name, value) -> __setattr__ -> descriptor setter / storage / error
 delattr(obj, name)       -> __delattr__ -> descriptor deleter / storage / error
```

Calling `object.__setattr__` directly bypasses a custom instance-level `__setattr__` override but does not bypass data descriptor setters in ordinary lookup. Similarly, `object.__getattribute__` still invokes descriptors. These base methods are delegation tools, not permission checks.

**Demonstration D — `demo_d_property_slots.py`**

```python
class Managed:
    __slots__ = ("_size",)

    def __init__(self):
        self.size = 8

    @property
    def size(self):
        return self._size

    @size.setter
    def size(self, value):
        if type(value) is not int or not 1 <= value <= 64:
            raise ValueError("invalid size")
        self._size = value

    @size.deleter
    def size(self):
        self._size = 8  # explicit reset contract; not removal of the property


m = Managed()
object.__setattr__(m, "size", 64)
assert m.size == 64
try:
    setattr(m, "size", 65)
except ValueError:
    assert m.size == 64
else:
    raise AssertionError("invalid size accepted")
assert delattr(m, "size") is None
assert m.size == 8 and hasattr(m, "size")
try:
    setattr(m, "unknown", 1)
except AttributeError:
    print("slots reject undeclared attribute")
else:
    raise AssertionError("unexpected storage")
assert not hasattr(m, "__dict__")
print("setter and reset contract verified")
```

A deleter can define reset behavior instead of actually removing storage; document what deletion means. In this class slots prevent arbitrary new instance attributes because no inherited dictionary or `__dict__` slot is present. Slots alone are not a security boundary; subclasses may acquire dictionaries, and declared slots can still be mutated through supported mechanisms. A property cannot guarantee that callers using an object's internal storage directly respect its business policy.

## 7. Attribute hooks: precise responsibility and recursion safety

### 7.1 `__getattr__`: fallback only

Implement `__getattr__(self, name)` when the ordinary interface cannot represent a small justified group of runtime-generated or delegated names. It runs after normal read failure, not for every successful read. Return a value for a recognized name and raise `AttributeError` for an unknown name. Returning `None` for every missing name makes `hasattr` report success and hides spelling errors.

**Demonstration E — `demo_e_fallback.py`**

```python
class Metrics:
    def __init__(self, count):
        self.count = count

    def __getattr__(self, name):
        if name == "double_count":
            return self.count * 2
        raise AttributeError(name)


m = Metrics(3)
assert m.count == 3
assert m.double_count == 6
assert not hasattr(m, "typo")
assert "double_count" not in dir(m)  # no custom __dir__ in this fixture
try:
    object.__getattribute__(m, "double_count")
except AttributeError:
    print("direct base lookup does not run fallback")
else:
    raise AssertionError("unexpected fallback")
print(m.double_count)
```

The known `count` is resolved normally. The computed alias is not stored. A direct call to the base read method does not itself call the fallback. Do not promise that `dir()` exhaustively describes dynamic names. In this example a property called `double_count` would be simpler, clearer to type check and easier to document; the hook is intentionally used to illustrate the mechanism.

### 7.2 `__getattribute__`: intercept ordinary reads

`__getattribute__(self, name)` participates in every ordinary instance attribute read. Use it sparingly: a mistake affects nearly the whole object. Inside the override, the expression `self.some_field` will invoke the override again. Delegate using `super().__getattribute__(name)` for cooperative inheritance or `object.__getattribute__(self, name)` for an intentionally direct default lookup. `super()` preserves behavior of intervening cooperative base classes, while the direct base call skips their overrides. Neither automatically makes descriptor execution safe.

**Demonstration F — `demo_f_interception.py`**

```python
class Traced:
    def __init__(self):
        self.events = []
        self.value = 42

    def __getattribute__(self, name):
        if name == "value":
            events = object.__getattribute__(self, "events")
            events.append(name)
        return super().__getattribute__(name)

    def __getattr__(self, name):
        if name == "alias":
            return self.value
        raise AttributeError(name)


t = Traced()
assert t.value == 42
assert t.alias == 42
assert t.events == ["value", "value"]
print(t.events)
```

Trace the alias: the override delegates `alias`, normal lookup raises `AttributeError`, fallback recognizes `alias` and reads `value`, which invokes the override once more. That second read is intentional and terminates. The event log is initialized before any traced lookup; in a complex constructor or deserializer, premature access to uninitialized state is a real hazard. This example traces only one fixed field and never logs its content.

### 7.3 `__setattr__` and `__delattr__`: control mutation

A custom assignment hook can enforce a broad rule on several fields, but often a property or an explicit method is clearer. The hook sees assignments even during initialization. Never implement it by calling `setattr(self, name, value)` or assigning `self.name = value` as the final storage operation; that re-enters the hook. A deletion hook must define which deletions are permitted and delegate the actual deletion to the next appropriate implementation.

**Demonstration G — `demo_g_mutation_hooks.py`**

```python
class Task:
    def __init__(self):
        self.name = "demo"
        self.attempts = 0

    def __setattr__(self, name, value):
        if name == "attempts":
            if type(value) is not int or not 0 <= value <= 3:
                raise ValueError("attempts must be an integer from 0 to 3")
        elif name == "name":
            if type(value) is not str or not 1 <= len(value) <= 32:
                raise ValueError("invalid name")
        else:
            raise AttributeError("unsupported field")
        super().__setattr__(name, value)

    def __delattr__(self, name):
        if name == "name" or name == "attempts":
            raise AttributeError("required field cannot be deleted")
        super().__delattr__(name)


task = Task()
setattr(task, "attempts", 3)
try:
    setattr(task, "attempts", True)
except ValueError:
    assert task.attempts == 3
else:
    raise AssertionError("bool accepted")
try:
    delattr(task, "name")
except AttributeError:
    assert task.name == "demo"
else:
    raise AssertionError("required name deleted")
print(task.name, task.attempts)
```

The hook protects the normal interface of this trusted local class. It is not protection against hostile code with arbitrary access to the object or class. Changing base-class behavior or reaching instance storage by another route could violate the invariant. Avoid building a universal validation or authorization system using these hooks alone.

### 7.4 Recognizing accidental recursion

Consider a broken implementation conceptually: `__getattribute__` returns `getattr(self, name)`. The call asks for the same attribute again, so it repeats indefinitely until recursion protection intervenes (or another failure occurs). A broken `__setattr__` calling `setattr(self, name, value)` behaves similarly. A broken `__getattr__` accessing its own missing backing field can repeatedly invoke itself. A broken `__delattr__` calling `delattr(self, name)` re-enters deletion.

```text
normal request -> hook -> same public request -> hook -> ...
correct request -> hook -> base implementation -> return / error
```

Do not deliberately run a recursion storm. To practise diagnosis, trace the first three steps on paper, identify the missing termination/delegation condition, then implement a bounded fixture whose counter stops after three entries. Inspect its traceback locally; do not change interpreter recursion settings. A direct base method call is appropriate only when intentionally skipping other overrides; in multiple inheritance prefer cooperative delegation and test MRO behavior. Property getters and setters can also recurse if they read/write their own public property instead of backing storage.

## 8. Missing attributes versus failures inside attribute access

### 8.1 Why exception type is not a diagnosis

`AttributeError` conventionally means attribute resolution failed. But a getter may itself reference another absent attribute and raise exactly the same exception. Neither `hasattr` nor a `getattr` default can tell whether that exception came from the top-level name being absent or an internal bug. A fallback hook can also mask an existing getter's `AttributeError` by providing a different value. An exception such as `RuntimeError`, `ValueError` or `OSError` is not treated as missing by these built-ins.

**Demonstration H — `demo_h_hidden_failure.py`**

```python
import inspect

class BrokenService:
    @property
    def score(self):
        # Simulated internal configuration bug.
        return self.config.score

    @property
    def offline(self):
        raise RuntimeError("synthetic backend failure")


s = BrokenService()
assert not hasattr(s, "score")
assert getattr(s, "score", "unavailable") == "unavailable"
assert isinstance(inspect.getattr_static(s, "score"), property)
try:
    _ = s.score
except AttributeError as exc:
    print(type(exc).__name__, "from getter")
else:
    raise AssertionError("expected internal failure")

for probe in (lambda: hasattr(s, "offline"),
              lambda: getattr(s, "offline", None)):
    try:
        probe()
    except RuntimeError:
        print("operational error propagated")
    else:
        raise AssertionError("operational failure hidden")

class MaskedService(BrokenService):
    def __getattr__(self, name):
        if name == "score":
            return -1  # bad design: silently masks a broken declared property
        raise AttributeError(name)

assert MaskedService().score == -1
print("fallback masked declared getter failure")
```

The `score` descriptor exists; it cannot supply its intended value. Static lookup proves a property was located, not that it works. A direct read without fallback on `BrokenService` retains the traceback pointing to the underlying missing `config`. In the subclass a fallback changes the observed outcome. An automatically returned default can hide a genuine defect, particularly dangerous for an inference system if a failed metric read becomes a valid-looking score.

### 8.2 Design a meaningful error boundary

For a required field, read it directly. For a known optional field on a trusted data model, represent absence explicitly (sentinel or `None` with a documented contract). For a property that performs computation, raise a domain exception when a recognized internal failure occurs. Chain the original error if translating it. Keep the exception-catching region narrow: do not catch `AttributeError` around both lookup and later business logic. Do not translate every arbitrary plugin exception into `missing`.

**Demonstration I — `demo_i_error_contract.py`**

```python
from dataclasses import dataclass

class ConfigurationError(RuntimeError):
    pass

@dataclass
class Configuration:
    scale: int

class Service:
    def __init__(self, config):
        self.config = config

    @property
    def score(self):
        if self.config is None:
            raise ConfigurationError("configuration required")
        try:
            scale = self.config.scale
        except AttributeError as exc:
            raise ConfigurationError("scale unavailable") from exc
        return scale * 10


assert Service(Configuration(2)).score == 20
for service in (Service(None), Service(object())):
    try:
        getattr(service, "score", -1)
    except ConfigurationError as exc:
        print(str(exc))
    else:
        raise AssertionError("required configuration failure masked")
```

Here a configuration adapter intentionally treats failure of its required field as a configuration error, not as an optional score. The second failure retains its cause. For a real service, validate the configuration at construction, avoid retaining sensitive exceptions in long-lived global logs, and expose only a sanitized error code outside trusted diagnostic boundaries. Do not use exceptions to conceal unknown defects.

## 9. Dynamic delegation and stable interfaces

### 9.1 A deliberately narrow forwarding adapter

Suppose a trusted local preprocessing component implements `transform` and `describe`. A wrapper may forward selected methods without duplicating their body. The wrapper must not automatically expose every attribute on its target. In particular, a user-requested field name must not be handed directly to a broad proxy. The following example accepts only developer-defined names and a known target; it is not a security sandbox.

**Demonstration J — `demo_j_delegation.py`**

```python
import inspect

class Normalizer:
    def transform(self, value: str) -> str:
        return value.strip().lower()

    def describe(self) -> str:
        return "normalizer"

class Adapter:
    def __init__(self, target: Normalizer):
        if type(target) is not Normalizer:
            raise TypeError("expected trusted Normalizer instance")
        self._target = target

    def __getattr__(self, name):
        if name not in ("transform", "describe"):
            raise AttributeError(name)
        target = object.__getattribute__(self, "_target")
        return getattr(target, name)


normalizer = Normalizer()
adapter = Adapter(normalizer)
method = adapter.transform
assert method.__self__ is normalizer
assert method("  HELLO ") == "hello"
assert adapter.describe() == "normalizer"
assert inspect.signature(method).bind(" text ").arguments == {"value": " text "}
assert not hasattr(adapter, "unknown")
print(adapter.describe(), method("  HELLO "))
```

The method is bound to `normalizer`, not to `adapter`. The adapter's own attributes take precedence over fallback. It is not transparent for special protocols (`len`, indexing, arithmetic, context managers) unless it explicitly implements those protocols. The target check is a local contract and does not authenticate code: a class can be modified by trusted code, and accepting an instance does not establish the security of a plugin. `_target` is still reachable through normal Python access; the adapter must not be given to hostile code as an isolation mechanism.

### 9.2 Prefer explicit alternatives when names are stable

For the two known operations above, a normal adapter with explicit methods such as `transform(self, value: str) -> str` and `describe(self) -> str` is generally better. The public interface becomes visible to IDEs, type checkers, documentation and tests. For heterogeneous implementations use a `Protocol` or a suitable abstract base class from earlier Modules 11 and 13, plus explicit behavioral tests. An annotation cannot prove runtime safety, and `callable()` cannot establish a function's contract. Lesson 26.01 showed how `inspect.signature().bind()` can check argument shape but not behavior.

| Requirement | Preferred design | Dynamic option only when justified |
|---|---|---|
| Known configuration fields | Typed dataclass or explicit property/method | Small validated adapter for a legacy dynamic interface |
| Key-value data with runtime keys | Dictionary or mapping with a schema | Avoid adding arbitrary instance attributes |
| Stable service interface | Explicit methods or protocol | Narrow delegation to a trusted target |
| Select among approved operations | Explicit mapping from operation ID to handler | Avoid mapping arbitrary user names to methods |
| Computed field | Property or explicit method | Fallback hook if names genuinely vary at runtime |
| Discover metadata | Static inspection where suitable | Ordinary read only where effects are justified |

When using a mapping, `mapping[key]` addresses a data key rather than a Python object attribute. A schema still needs validation, but the name cannot automatically select an unrelated method. Keep configuration data separate from execution capabilities. A custom `__getattr__` broadens the set of possible names and may weaken static analysis; do not silence warnings by annotating everything as `Any`.

## 10. Security, correctness and production design

### 10.1 Threat model for dynamic names

Consider a request body with two fields: `field` and `value`. A naive API applies `setattr(settings, field, value)` without checking either. The caller may select internal state, a method, a descriptor or a special attribute. The application may accept invalid configuration, expose sensitive metadata, perform unintended mutation or invoke code through a property. Dynamic read can also reveal internal values or execute expensive code. Dynamic deletion can break invariants. Even an apparently benign field can have side effects in a getter or setter.

```text
untrusted data -> parse and size-limit -> exact field allowlist -> value validation
               -> authorized, trusted target -> supported setter -> verify contract
               -> sanitized result / stable error
```

This boundary is for untrusted **data**, not untrusted Python objects or code. Validate plain data before dispatch. An external API also needs authentication, authorization, request-size limits, concurrency control and audit policy at its boundary; a field allowlist is not a substitute for any of these. Never import, evaluate, traverse arbitrary paths on, or invoke methods selected directly by external strings. Never expose `vars(obj)` or raw `repr` of a live model/service in a public diagnostic endpoint.

Use exact allowed names, not merely `isidentifier()` or denial of leading underscores. A valid public identifier can still denote an unauthorized method; a blacklist cannot reliably enumerate all risky names. Validate type, range, semantics and resource impact separately. Reject `bool` where integers represent a quantity: `isinstance(True, int)` is true. If accepting subclasses or alternative numeric types, define and test a conversion policy; here exact built-in integers simplify the contract. An allowlist of name strings does not make a hostile target or its descriptors trustworthy.

### 10.2 Invariants and mutation order

For a training configuration, define an invariant such as `type(batch_size) is int and 1 <= batch_size <= 64`. The numeric limit is a teaching policy, not a hardware recommendation. Validate before writing. A rejected request must preserve the prior state, and a valid request must change only the intended field. A setter that writes and then raises can leave state partially changed; an exception alone is not rollback. If multiple fields must change together, validate the complete candidate first and publish it under an appropriate synchronization or transaction mechanism. Do not assume the GIL makes a sequence of reads, checks and assignments atomic. See Modules 19 and 21 for concurrency and profiling.

### 10.3 Performance and memory

For an ordinary fixed-length name and a class hierarchy of depth `d`, a simple uncached mental model may search up to `d` class namespaces, plus instance storage. With average constant-time dictionary lookup under typical assumptions, that search is O(d); hashing a name can depend on its length and caching. Actual CPython lookup uses optimized representations and caches, so this is not a universal complexity guarantee. A descriptor or hook may perform arbitrary work, allocate memory, block, recurse, or raise. Its cost dominates any attribute lookup overhead in many applications. Returning a bound method can create an object holding a reference to the instance; retaining methods or bound callables can prolong object lifetimes. Do not cache bound methods from short-lived models without a lifecycle policy.

Compare ordinary access, runtime name selection and a forwarding property in a small measurement. Avoid measuring printing or setup in the timed statement. Report all samples and the environment. This is a microbenchmark, not a production speed guarantee. No fixed ratios are expected.

**Demonstration K — `demo_k_cost.py`**

```python
from statistics import median
from timeit import repeat

class Example:
    def __init__(self):
        self.value = 42

    @property
    def computed(self):
        return self.value

obj = Example()
field = "value"
assert obj.value == getattr(obj, field) == obj.computed
number = 50_000
for expression in ("obj.value", "getattr(obj, field)", "obj.computed"):
    samples = repeat(expression, globals=globals(), number=number, repeat=5)
    ns_per_op = [round(elapsed * 1e9 / number, 1) for elapsed in samples]
    print(expression, ns_per_op, "median ns:", median(ns_per_op))
```

Each reported per-operation value is elapsed seconds multiplied by one billion and divided by 50,000; the median is the middle of five values. The comparison includes expression/call overhead, not an isolated hardware load. `timeit` normally disables garbage collection for timing; the workload here is tiny and does not model a GC-heavy service. Warm-up, interpreter implementation, CPU load and measurement noise matter. Run the same experiment in a fresh process and compare. No timing threshold is required to pass. Optimize only when representative profiling identifies an actual bottleneck.

## 11. Guided engineering exercise — controlled training configuration update

**Level:** Intermediate. **Associated concepts:** Sections 4–10. **Objective:** use dynamic names only inside a narrow, independently testable policy boundary. **Prerequisites:** preceding demos, properties, exceptions and unit testing. **Environment:** same trusted CPython 3.13 scratch directory, standard library only, no external input or real model training.

### 11.1 Problem and contract

An internal adapter receives a plain field name and value after data parsing. Only `batch_size` may be updated, using a property on a known configuration object. The initial value is 8; allowed values are integers 1–64 inclusive, excluding `bool`. Unknown/private/method-like names are rejected before any lookup or write. The request must not modify unrelated state. The setter validates before mutation even when called through ordinary assignment. A read-only `model_label` represents unrelated public metadata. The operation is single-threaded and has no external side effects. An application needing multi-field transactional updates must design a different contract.

| Interface | Input | Output / failure |
|---|---|---|
| `TrainingSettings()` | None | Valid object, `batch_size=8`, `model_label="demo-model"` |
| `settings.batch_size` | Read | Exact integer |
| `settings.batch_size = value` | Exact integer in range | Updated or `ValueError` with no change |
| `update_setting(settings, field, value)` | Exact trusted `TrainingSettings` type, exact `str`, allowed value | `None` on success; `TypeError` for wrong target type; `ValueError` for rejected name or value |

A direct write to the object's internal storage is outside the interface. The exercise assumes the class and its code are trusted and unchanged; it is not a general-purpose plugin isolation or authorization system. Do not extend the allowlist from a user-controlled input or call `setattr` on unknown objects. Limit incoming names to a small fixed policy (32 characters here); an actual parser must bound input size before constructing strings.

### 11.2 Decompose the design

1. Create one configuration class; use a property to enforce the batch-size invariant.
2. Write a validator shared between the adapter and property setter, returning no value on success and raising a stable exception on invalid input.
3. Check target type and field type/length/exact allowlist before any attribute access; then validate the value and call the known setter via `setattr`.
4. Write tests that check actual state before and after each call, not only whether an exception occurred.
5. Compare the dynamic adapter with a direct `settings.batch_size = value` implementation. Explain why the latter is simpler with only one mutable field.

### 11.3 Guided implementation

Save the following as `training_settings.py` in your scratch directory.

```python
ALLOWED_FIELDS = frozenset({"batch_size"})


def validate_batch_size(value: object) -> None:
    if type(value) is not int or not 1 <= value <= 64:
        raise ValueError("batch_size must be an integer from 1 to 64")


class TrainingSettings:
    def __init__(self) -> None:
        self.batch_size = 8

    @property
    def batch_size(self) -> int:
        return self._batch_size

    @batch_size.setter
    def batch_size(self, value: int) -> None:
        validate_batch_size(value)
        self._batch_size = value

    @property
    def model_label(self) -> str:
        return "demo-model"


def update_setting(settings: TrainingSettings, field: str, value: object) -> None:
    if type(settings) is not TrainingSettings:
        raise TypeError("unsupported settings object")
    if type(field) is not str or len(field) > 32 or field not in ALLOWED_FIELDS:
        raise ValueError("unsupported field")
    validate_batch_size(value)
    setattr(settings, field, value)


if __name__ == "__main__":
    settings = TrainingSettings()
    update_setting(settings, "batch_size", 16)
    print(settings.batch_size, settings.model_label)
```

**Walkthrough:** the property setter checks the value before assigning `_batch_size`, so normal assignment uses the same invariant as the adapter. The adapter has a second validation point: it rejects invalid input before invoking the mutation mechanism. This duplication of validation calls uses one implementation and makes the boundary explicit; with a fixed field and a trusted pure setter the simpler direct assignment may be enough. The `if` guard uses short-circuiting to avoid invoking custom methods on a non-exact-string input or hashing it. The target check is intentionally restrictive for the lab; production polymorphism should be designed using explicit supported contracts, not silently loosened checks. Do not mistake exact type checking for security against arbitrary executable code.

### 11.4 Automated tests

Save as `test_training_settings.py` next to the implementation. These tests check normal, lower/upper boundary, invalid value/type/name, ordinary setter behavior, target rejection, independent instances and deletion behavior. The tests import only the local controlled module.

```python
import unittest
from training_settings import TrainingSettings, update_setting


class UpdateTests(unittest.TestCase):
    def setUp(self):
        self.settings = TrainingSettings()

    def snapshot(self):
        # Known scalar fields and local instance dictionary only; never dump a real service.
        return self.settings.batch_size, self.settings.model_label, vars(self.settings).copy()

    def test_initial_state(self):
        self.assertEqual(self.settings.batch_size, 8)
        self.assertEqual(self.settings.model_label, "demo-model")

    def test_valid_update(self):
        result = update_setting(self.settings, "batch_size", 16)
        self.assertIsNone(result)
        self.assertEqual(self.settings.batch_size, 16)
        self.assertEqual(self.settings.model_label, "demo-model")
        self.assertEqual(vars(self.settings), {"_batch_size": 16})

    def test_boundaries(self):
        for value in (1, 64):
            with self.subTest(value=value):
                update_setting(self.settings, "batch_size", value)
                self.assertEqual(self.settings.batch_size, value)

    def test_invalid_values_preserve_state(self):
        for value in (0, -1, 65, True, False, 2.0, "16", None, [], {}):
            with self.subTest(value=value):
                self.settings = TrainingSettings()
                update_setting(self.settings, "batch_size", 16)
                before = self.snapshot()
                with self.assertRaises(ValueError):
                    update_setting(self.settings, "batch_size", value)
                self.assertEqual(self.snapshot(), before)

    def test_invalid_names_preserve_state(self):
        for name in ("__class__", "__dict__", "_batch_size", "model_label",
                     "unknown", "batch.size", "batch_size ", "", "x" * 33,
                     None, 7, []):
            with self.subTest(name=name):
                self.settings = TrainingSettings()
                before = self.snapshot()
                with self.assertRaises(ValueError):
                    update_setting(self.settings, name, 16)
                self.assertEqual(self.snapshot(), before)

    def test_reject_str_subclass_without_custom_operations(self):
        class StrangeName(str):
            def __hash__(self):
                raise AssertionError("must not hash subclass")
        before = self.snapshot()
        with self.assertRaises(ValueError):
            update_setting(self.settings, StrangeName("batch_size"), 16)
        self.assertEqual(self.snapshot(), before)

    def test_reject_untrusted_target_before_write(self):
        class Other:
            def __setattr__(self, name, value):
                raise AssertionError("unexpected mutation")
        with self.assertRaises(TypeError):
            update_setting(Other(), "batch_size", 16)

    def test_setter_rejects_invalid_direct_assignment(self):
        before = self.snapshot()
        with self.assertRaises(ValueError):
            self.settings.batch_size = False
        self.assertEqual(self.snapshot(), before)
        self.settings.batch_size = 32
        self.assertEqual(self.settings.batch_size, 32)

    def test_no_deletion_or_readonly_write(self):
        before = self.snapshot()
        with self.assertRaises(AttributeError):
            delattr(self.settings, "batch_size")
        with self.assertRaises(AttributeError):
            setattr(self.settings, "model_label", "other")
        self.assertEqual(self.snapshot(), before)

    def test_independent_instances(self):
        other = TrainingSettings()
        update_setting(self.settings, "batch_size", 64)
        self.assertEqual(other.batch_size, 8)
        self.assertEqual(self.settings.batch_size, 64)

    def test_rejected_int_subclass(self):
        class CustomInt(int):
            pass
        before = self.snapshot()
        with self.assertRaises(ValueError):
            update_setting(self.settings, "batch_size", CustomInt(8))
        self.assertEqual(self.snapshot(), before)


if __name__ == "__main__":
    unittest.main()
```

Run from the scratch directory:

```bash
python training_settings.py
python -m unittest -v test_training_settings
```

Expected example output: `16 demo-model`. All 11 test methods should pass; subtests exercise additional cases. Each invalid-name and invalid-value subtest starts from a fresh fixture so a failed case cannot corrupt the next one. Preserve the tests even if a refactor fails. A successful run demonstrates only the checked behavior of this fixture. For this local scalar-only object, shallow snapshot comparison is sufficient; it is not a general transactional snapshot of nested mutable state.

### 11.5 Trace and extend the exercise

Trace `update_setting(settings, "batch_size", 64)` and then `update_setting(settings, "batch_size", True)`. The first validates the request, enters the property setter, validates again and updates `_batch_size`. The second raises before reaching the setter and preserves 64. Compare with `update_setting(settings, "__class__", 16)`, which must fail at the name policy without attempting any mutation. Never run an unrestricted version of that operation on a live target.

Now independently implement an alternative `update_batch_size(settings, value)` using the explicit property. Keep the original implementation and tests. Add equivalent state and failure tests for the new API, then compare the two designs in a short architecture decision record. For a one-field API, the explicit version should be easier to read; a dynamic adapter may be justified only to integrate an external name-based contract. Do not use an unrestricted arbitrary attribute operation to simulate extensibility.

**Deliverables:** both local files, test output, trace table for success and failure, explicit alternative and its tests, and a short decision note. **Acceptance:** all supplied tests pass without weakening; independently added tests detect a missing validation check; no unrelated changes on rejected requests; learner can explain descriptor dispatch and short-circuit validation without AI. Keep execution under a few seconds for this tiny fixture; stop and investigate if unexpected resource consumption occurs.

## 12. Independent exercises — attempt before requesting solutions

Use the environment, safety rules and evidence method in Section 3 for all exercises. All inputs are synthetic, bounded and local. Write code and independent tests yourself. Hints are progressive, not solutions. Record actual run commands, expected and observed behavior, failures, fixes and a short design decision. Do not execute arbitrary user code or expose real credentials. Each task is complete only with its specified behavior and a no-AI explanation. No network, GPU or extra packages are needed.

### E1 — Attribute-resolution investigator (foundation)

**Objective:** distinguish instance bindings, inherited values, descriptors and absent values. **Prerequisites:** Sections 4–6. Create a small base class with an ordinary default, a read-only property, and a regular method. Create two instances of a subclass. Use a fixed set of at most six names chosen by you, not external input. Observe `vars`, `dir`, `inspect.getattr_static` and ordinary access. Build a trace table with columns: name, defining namespace, static kind, expected ordinary result, observed result, explanation.

**Functional requirements:** shadow the plain default on one instance, delete that binding, confirm the other instance is unchanged, check that the property rejects assignment and demonstrate a bound method. Add a slots-only fixture and a missing name. **Cases:** existing, missing, `None`, inherited, shadowed, property and invalid write. **Hints:** (1) find first class binding through MRO; (2) compare static inspection with a deliberately safe read; (3) inspect `__self__` on the bound method. **Acceptance:** at least six trace rows, at least five meaningful assertions, no raw object dumps beyond fixtures; explain why not every attribute appears in instance storage. Submit script, trace and results.

### E2 — Optional-value reader and failure diagnosis (intermediate)

**Objective:** detect `AttributeError` masking. **Prerequisites:** Sections 5, 7, 8. Create a trusted fixture with a genuine optional stored field, a field containing `None`, a property whose internal required state is absent and a property raising a synthetic `RuntimeError`. Build two different readers: one appropriate for known optional storage and one for the required property with a meaningful domain error. Do not use `hasattr` as a generic fault classifier.

**Contracts:** optional reader returns an explicit sentinel for missing and preserves `None`; required read propagates a domain error with a meaningful cause for its expected internal failure; other operational exceptions remain visible. **Cases:** normal, absent, `None`, broken property, unrelated exception; count getter invocations and show a single intended read. **Hints:** separate the optional and required APIs; inspect the descriptor statically to investigate; retain the traceback before translating an exception. **Acceptance:** at least six tests including a double-read detection, and a written explanation of why static discovery cannot prove successful lookup. Submit code, tests and a sanitized traceback from your fixture.

### E3 — Recursion-safe read/write/delete hooks (intermediate)

**Objective:** implement narrow hooks with termination and a state invariant. **Prerequisites:** Sections 6–8. Model a local job configuration with `priority` (integer 0–5), a required `name` (1–32 characters) and one optional `tag` (1–16 characters). Use the normal read path for stored attributes, a fallback alias for the priority, a mutation hook that validates allowed assignments, and a deletion hook that permits removing only the optional tag. Add a bounded counter for a single traced read using a safe base lookup. Use at most 20 operations in any trace.

**Cases:** initialization, minimum/maximum priority, bool, unknown attribute, empty name, invalid tag, missing tag, repeated deletion, required-field deletion. **Hints:** initialize supporting state before the traced read; delegate mutation to the appropriate base; raise `AttributeError` for a missing fallback name. Sketch the first three steps of a broken hook rather than running an unbounded recursive implementation. **Acceptance:** at least eight tests; no recursion errors in valid cases; rejected operations preserve state; explain when a property would be simpler. Submit code, trace and a short refactor proposal.

### E4 — Strict configuration update extension (advanced)

**Objective:** demonstrate controlled selection among multiple approved fields. **Prerequisites:** guided exercise. Design a separate trusted `InferenceSettings` class with `batch_size` (integer 1–64) and `timeout_ms` (integer 10–5000). Expose a single name-based update operation accepting only these two names. Use separate validators selected by a fixed mapping; define stable rejection behavior. Add a read-only label that cannot be selected for mutation. Do not extend the map using external input. Single-threaded fixture; no actual inference.

**Cases:** valid per-field updates, endpoints, invalid types, bool, out-of-range values, unknown names, private names, strings containing dots, wrong target, state of other fields unchanged. **Hints:** validate target and name first; select only a trusted validator; check before invoking a setter. **Acceptance:** at least 12 meaningful tests with independent expected values, including failure-state snapshots, and a comparison with an explicit method per field. Explain why validating two individual updates does not establish an atomic multi-field update. Submit implementation, tests, test plan and architecture note. Limit name length and keep the test workload small.

### E5 — Refactor an unnecessary dynamic adapter (advanced)

**Objective:** choose maintainable interfaces and preserve behavior. **Prerequisites:** Sections 9–11 and Module 16. Start from a local controlled adapter like Demonstration J, offering two stable methods. First characterize existing behavior with tests, then replace fallback delegation with explicit methods and annotations. Add a third operation only if you justify its requirement. Do not make broad attribute forwarding part of the contract. Preserve public behavior for approved calls and document any intentional change in error semantics.

**Cases:** successful transform, empty string, whitespace, invalid argument behavior, signature shape, unknown method and unchanged target identity. **Hints:** characterize before modifying; make calls explicit; use type hints and independent tests. **Acceptance:** baseline and refactored test runs, at least six behavior checks, a small reviewable diff, a decision note comparing debugging, typing, extensibility and maintenance. If you optionally compare timings, use the bounded method of Section 10 and do not claim application speedup. Submit before/after code, tests, diff and a no-AI defense.

## 13. Systematic debugging and engineering trade-offs

Use this investigation sequence when an attribute request behaves unexpectedly:

1. Reproduce the smallest failing operation using a known local object. Capture the exception type and traceback before defaulting or translating it.
2. Identify the exact name, target type and intended contract. Do not print arbitrary runtime state or sensitive values.
3. Inspect the class MRO and the relevant class namespace entries. For trusted objects, check whether instance storage exists and whether the name is present there. Inspect the raw descriptor with `inspect.getattr_static` where appropriate.
4. Decide whether the operation is ordinary read, write, delete, class lookup or special-method access. Identify any hooks or property methods.
5. Predict the next dispatch step and reproduce it with a small fixture. Look for recursive hook calls, unexpected property execution, missing initialization or a fallback that masks failure.
6. Add a failing behavioral regression test; implement the smallest justified fix; rerun all tests. Do not catch every exception or disable the test to make the run pass.
7. Re-evaluate whether a simpler explicit API eliminates the bug class altogether. Record the decision and compatibility implications.

| Symptom | Likely investigation | Corrective approach |
|---|---|---|
| `getattr(obj, field)` fails despite a similar name | Check literal spelling, MRO and attribute kind | Use a documented field, not name guessing |
| `hasattr` false for a known property | Getter may raise `AttributeError` internally | Inspect static descriptor and underlying traceback |
| `hasattr` unexpectedly raises | Non-AttributeError from lookup | Handle only an expected domain failure at the proper boundary |
| Assignment rejected | Slots, read-only property or validation hook | Respect contract; do not bypass it via `__dict__` |
| Deletion reveals a previous value | Inherited class binding becomes visible | Distinguish removal of override from removal of class name |
| `RecursionError` in hook | Hook re-enters itself or backing state is missing | Delegate to appropriate base and establish initialization order |
| Wrapper's `len()` fails | Implicit protocol lookup differs from forwarding | Implement intended protocol explicitly or simplify wrapper |
| Dynamic method call gets wrong arguments | Binding differs between class and instance storage | Inspect signature and `__self__`; test real invocation |
| Configuration failure changes state | Write occurred before validation or multiple writes were partially applied | Validate first; define transaction or recovery policy |
| Static checker cannot infer fields | Dynamic names obscure contract | Prefer explicit methods, properties, mapping schema or protocol |

**Common misconceptions:** dynamic names are not automatically validated; a property is not just a stored field; a `None` value is not missing; `dir()` is not a complete interface contract; a fallback hook is not invoked after every successful lookup; a base method is not a sandbox; a double-underscore name does not enforce secrecy; a successful setter call is not proof of the desired state; a class dictionary is not an instance dictionary; a proxy is not a transparent security boundary.

## 14. Language, runtime and compatibility considerations

| Item | What you may rely on | What needs specific verification |
|---|---|---|
| Built-in attribute APIs | Documented Python 3.13 semantics and errors | Actual target object's hooks and supported operations |
| Ordinary descriptor precedence | Documented default object model | Custom lookup overrides, metaclass or extension behavior |
| `inspect.getattr_static` | Standard-library passive lookup API, introduced in 3.2 | May miss dynamic values, return descriptors or miss shadowed instance dictionaries |
| Slots and instance dictionaries | Documented storage/interface constraints | Actual inheritance, optional dictionary and extension implementation |
| CPython optimization | CPython can cache/optimize lookup | Exact cache, layout, dispatch cost and optional build behavior |
| Alternative interpreters and newer versions | Portable API intent | Real runtime tests; no claims based on version alone |

For conceptual understanding, CPython represents attribute access through type-level operation slots; ordinary generic lookup consults class bindings and descriptors, then suitable instance storage, then remaining class values. Custom hooks can route through a different dispatcher. This explains the observable behavior, but the internal representation of instance storage, caches and optimized bytecode is implementation-specific. Do not build correctness on a particular dictionary layout, native pointer, cache threshold or bytecode instruction. Study those internals in Module 27.

All examples use ordinary syntax and standard-library APIs available in the instructional Python 3.13 baseline. There is no intentional reliance on optional builds or platform-specific features. That is a design intention, not evidence that every interpreter or operating system has passed the lesson. Re-run the demos and tests using actual supported interpreters and record each result. If you lack another interpreter, mark the row untested. Do not use a single CPython result to infer free-threaded behavior or concurrency safety.

## 15. Applications across engineering disciplines

| Discipline | Appropriate use | Boundary and alternative |
|---|---|---|
| Software/backend engineering | Legacy adapter selects a documented field or stable interface | Typed request model and explicit methods usually preferable |
| Data engineering | Map schema names to a fixed transformation or validated config | Mapping-based rows and schema validation rather than arbitrary object mutation |
| DevOps/SRE/platform engineering | Controlled diagnostic of a known runtime object's metadata | Never expose environment, private values or arbitrary getters to a public endpoint |
| ML/DL engineering | Apply validated batch-size or inference configuration | Validate resource constraints; use explicit setters/config models; do not mutate trained models arbitrarily |
| MLOps/ML platform engineering | Adapt known model-serving interfaces across versions | Versioned contracts, actual compatibility tests, trusted package provenance |
| Generative AI/agent engineering | Map a structured tool request to a predefined operation or setting | Model-produced text is untrusted data; explicit allowed operation registry, not arbitrary `getattr` or execution |
| AI infrastructure/distributed systems | Select a known backend adapter's documented capability | Explicit interface and deployment validation; local introspection cannot establish remote behavior or authorization |

The common principle is controlled flexibility: the dynamic mechanism is inside a trusted component, while external inputs cross a validated data boundary. A name-based interface is useful only when runtime selection is a real requirement. Do not confuse a working dynamic demonstration with a deployable distributed or security-sensitive service.

## 16. Independent knowledge assessment

Answer closed-notes before using the lesson. Predict and justify, not merely name an API. Reproduce any uncertain answer using a trusted bounded fixture. No full answer key is supplied before your attempt.

1. With `field = "batch_size"`, explain the difference between `obj.field` and `getattr(obj, field)`.
2. An instance shadows an inherited ordinary class attribute. What is read after deleting the instance binding, and why?
3. Why can a read-only property win over an instance-dictionary value of the same name?
4. A subclass defines a plain name that hides a property in its base. Which class entry is selected before descriptor precedence is considered?
5. Compare `getattr(obj, name, None)` with an identity sentinel when `None` is a valid value.
6. Can a default expression execute even when the attribute exists? Explain evaluation order.
7. A property raises `AttributeError` because its backing state is missing. What can `hasattr`, `getattr` with a default, and `inspect.getattr_static` report? What cannot they prove?
8. What happens when lookup raises `RuntimeError` rather than `AttributeError`?
9. Explain the difference between `__getattr__` and `__getattribute__`, including a case where a fallback masks an existing property failure.
10. Why does calling `setattr(self, name, value)` inside `__setattr__` lead to recursion? When would `super()` be preferable to a direct `object` base call?
11. Does `object.__setattr__` bypass a property setter? Explain and test.
12. Why does a method returned through an adapter bind to the original target, and why might `len(adapter)` still fail?
13. Why is an identifier check or underscore blacklist insufficient as an authorization policy? Why is an allowlist insufficient against hostile code?
14. Design a test that rejects `True` as a batch size and proves all previous state remains unchanged.
15. When would a dictionary or explicit property be more maintainable than dynamic attributes? Defend the choice for the guided configuration exercise.
16. Why is a benchmark of ordinary access versus `getattr` insufficient to conclude that one design makes an inference service faster?

## 17. AI-assisted coding verification and mastery gate

### 17.1 Independent review challenge

Assume an AI coding tool suggests replacing the guided adapter with a shorter design that checks `field.isidentifier()` and then applies `setattr(settings, field, value)`. Do not run this insecure version on a real object. On paper, identify why a syntactically valid field may still violate the allowed interface and why type/range validation must be preserved. Write your own negative tests for non-allowed public names, private names, bool, incorrect target and state preservation. Use a disposable locally defined fixture for any safe test. Require the secure implementation to pass before accepting the suggestion.

Without AI, implement a new test for a legitimate but unauthorized public name and one for a property raising an unrelated exception. Demonstrate that a faulty implementation would fail a meaningful test by a controlled local mutation of a copy (for example relaxing a boundary from 64 to 65); restore the correct implementation and rerun all tests. Keep the original tests intact. Do not weaken assertions, delete tests, change requirements, hide a failure through mocks or accept invented execution output. Review every generated line, compare the diff and explain the control flow yourself. Record which code was AI-assisted and what independent evidence supports it.

### 17.2 Evidence and measurable mastery

Retain a lesson record with interpreter version/implementation/build, OS/architecture, commands, actual outputs, test case counts, unexpected exceptions, reproduction steps, decisions and limitations. Record benchmark samples and workload if executed. Label untested environments honestly. Use the stage's approved completion evidence template when available; these fields are a minimal lesson-specific supplement, not a replacement for stage policy.

Proposed lesson-level mastery criteria (all required):

- [ ] Entry diagnostic passed or prerequisite gaps remediated.
- [ ] All 11 demonstrations reproduced, with at least one independently explained variation in each of the lookup, hook, failure and delegation groups.
- [ ] Guided fixture and all supplied tests pass without test weakening; additional independent tests detect at least one controlled faulty implementation.
- [ ] E1–E5 completed with their individual acceptance evidence, including the explicit-design refactor and trade-off note.
- [ ] At least 14 of 16 knowledge questions answered correctly without AI, including mandatory questions 7, 9, 10, 13 and 14; remediate all remaining gaps before progression.
- [ ] Explain descriptor precedence, `AttributeError` masking, recursion-safe delegation and validation-before-mutation without reading the solution.
- [ ] Demonstrate rejected mutations preserve state and no examples use real secrets or arbitrary user-controlled attribute access.
- [ ] Record actual runtime and unresolved compatibility cells; distinguish observed behavior from expected output and implementation assumptions.

A score cannot override a correctness, security or independent-learning failure. Passing the lesson is not equivalent to completing Module 26 or demonstrating production readiness. Apply any stricter approved stage or module gate.

## 18. Handoff

This lesson provides the controlled attribute-access reasoning needed for [03 — Parametrized and class-based decorators](../SC02-Decorators-Class-Factories-and-Registries/03-parametrized-and-class-based-decorators.md), where method binding, metadata and wrapper behavior become important. Later class factories and subclass hooks build on class-level behavior. The [explicit registry and declarative API lab](../Projects/01-explicit-registry-and-declarative-api-lab.md) should use validated operation IDs and trusted explicit dispatch, not expose arbitrary attribute selection. Stage-level Project 09 (plugin-based task execution engine) and Project 10 (production Python application) reuse the same interface, validation, testing and evidence discipline. Do not advance until the applicable learning and curriculum gates have been satisfied.
