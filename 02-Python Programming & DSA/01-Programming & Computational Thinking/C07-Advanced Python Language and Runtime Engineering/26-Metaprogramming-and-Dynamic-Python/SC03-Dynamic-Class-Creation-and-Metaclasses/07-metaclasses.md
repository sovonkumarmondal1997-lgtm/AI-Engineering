# 07 — Metaclasses

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C07-Advanced Python Language and Runtime Engineering/`  
**Module:** `26-Metaprogramming-and-Dynamic-Python/`  
**Subcategory:** `SC03-Dynamic-Class-Creation-and-Metaclasses/`  
**Lesson:** 26.07 — Specialist  
**Schedule:** Category 18/44; module 07/16  
**Teaching runtime:** CPython 3.13, standard library only  
**Suggested study time:** 4–6 hours plus independent practice and remediation.

## 1. Purpose and learning outcomes

A metaclass is a mechanism for controlling the construction and behavior of class objects. A normal class describes its instances; a metaclass describes the class objects that are its instances. This additional level of abstraction is useful for certain framework-wide policies, but it introduces an additional inheritance hierarchy and a less obvious execution lifecycle.

Imagine maintaining a framework with dozens of data-processing handlers. Each handler class must declare an operation identifier and provide a method. Should a missing identifier be rejected as soon as the class is defined, at application startup when the handler is registered, or when the handler is invoked? These are different requirements. A metaclass can enforce the first, but a cooperative base-class hook may do so just as effectively; an explicit registry often makes the second much easier to reason about. Neither automatically enforces the third. This lesson teaches how to choose the appropriate enforcement boundary rather than how to maximize abstraction.

By the end, you should be able to:

- Distinguish an object's type relationship from inheritance, and explain `type` as the ordinary metaclass.
- Trace class-header processing, metaclass selection, namespace preparation, body execution, class construction, descriptor initialization, subclass hooks, decorators and name binding.
- Implement and explain metaclass `__prepare__`, `__new__`, `__init__` and `__call__`, with correct argument forwarding.
- Explain class creation versus instance creation, including the two different call levels.
- Preserve `__classcell__`, recognize keyword forwarding failures and diagnose metaclass conflicts independently of ordinary MRO or layout conflicts.
- Use ABCs appropriately and distinguish abstractness, nominal inheritance, virtual subclassing, static typing and runtime validation.
- Build and test a deliberately narrow class declaration policy; compare it with a base-class hook and explicit registration.
- Defend a simpler architecture through an ADR and explain security, compatibility, performance and maintenance limits.

**Scope boundary:** Module 13 owns the full data model and MRO; 26.04–06 own class decorators, factories, subclass registration and dynamic construction. This lesson extends their mechanisms, not their entire curricula. AST transformation and dynamic execution belong to 26.08–09; declarative design and registry architecture to 26.10–11; interpreter internals to Module 27. Do not implement a general ORM, model framework, sandbox or production plugin discovery system here.

## 2. Prerequisites and entry diagnostic

Attempt these without AI or the answer guide. Remediate each gap before the corresponding demonstration.

| Owner | Capability | Diagnostic |
|---|---|---|
| 02, 10 | Identity and class attributes | Explain why `type(C()) is C` need not mean `C` inherits from itself. |
| 04, 11 | Scope, arguments, typing | Forward positional and keyword arguments through a wrapper; distinguish `type[T]` from `T`. |
| 13 | `__new__`, descriptors, MRO | Draw a diamond MRO, describe zero-argument `super()`, predict `__set_name__`. |
| 26.01–02 | Inspection | Compare `vars(C)` and ordinary attribute lookup on a trusted class. |
| 26.03–04 | Decorators and factories | Distinguish evaluating a decorator expression from applying it; distinguish returning a class from returning an instance. |
| 26.05 | Subclass hooks | Implement two cooperative hooks that each consume their own keyword. |
| 26.06 | Dynamic class construction | Explain what `types.new_class()` adds to a direct `type(name, bases, ns)` call. |
| 09, 16, 17, 20, 21, 23, 24 | Tests, design, safety, performance, review, compatibility | Write a negative test and a short ADR; explain why a single benchmark is not portable evidence. |

Record your result in the stage progress tracker. A successful reading is not mastery. The preceding lesson's formal freeze status and your own prerequisite mastery are separate questions.

## 3. Setup and learning workflow

Use a trusted CPython 3.13 installation in a disposable local directory. No network, GPU, privileged access, third-party packages or personal data are needed. Avoid names such as `types.py`, `abc.py`, `inspect.py`, `typing.py` and `unittest.py` that shadow standard-library modules.

```bash
python --version
python -c "import sys, platform, sysconfig; print(sys.implementation.name, platform.python_version(), platform.system(), platform.machine(), sysconfig.get_config_var('Py_GIL_DISABLED'))"
```

On Windows use `py -3.13` if that is your selected interpreter. Save each demonstration as a separate script. Save the lab implementation and tests together. Run without `-O` so demonstration assertions remain enabled; use explicit exceptions for operational validation.

```bash
python -W error demo01.py
python -W error -m unittest -v test_meta_lab
```

For each example: predict the event sequence and error type; type the code; execute in a fresh process; explain the differences; modify a single feature; write a negative test. Record actual results separately from expected results. Use only fixed trusted classes and synthetic records. Limit timed batches to 100 class creations and use a 15-second process timeout where your runner supports it. Stop on unexpected failures, excessive output or memory use; clean up the scratch workspace. A timeout does not provide a security sandbox.

## 4. Objects, classes and metaclasses from first principles

### 4.1 Two different relationships

A type relationship answers “what kind of object is this?” Inheritance answers “which base class contributes behavior to this class?” The two relationships are not interchangeable.

```text
INSTANCE-OF (type relationship)       INHERITS-FROM (base relationship)
handler ----------------> Handler    Handler -------> Base -------> object
Handler ----------------> Policy     Policy --------> type -------> object
Policy -----------------> type
 type ------------------> type
```

`type` is itself a class and an instance of itself. It inherits from `object`, and `object` is an instance of `type`. This is a bootstrapped object model, not an infinite recursive construction performed whenever a class is defined. A custom metaclass normally inherits from `type`; it does not become a base of the ordinary class merely because it constructs that class.

**D01 — inspect the relationships.** Predict the seven checks before running.

```python
class Policy(type):
    pass

class Base:
    pass

class Handler(Base, metaclass=Policy):
    pass

h = Handler()
assert type(h) is Handler
assert type(Handler) is Policy
assert type(Policy) is type
assert type(type) is type
assert type(object) is type
assert issubclass(Handler, Base)
assert not issubclass(Handler, Policy)
print([c.__name__ for c in Handler.__mro__])
print([c.__name__ for c in Policy.__mro__])
```

Expected: `['Handler', 'Base', 'object']` and `['Policy', 'type', 'object']`. The first MRO controls ordinary instance-method inheritance; the second controls how the class object participates in metaclass behavior. `isinstance(Handler, Policy)` is true in this ordinary hierarchy; `issubclass(Handler, Policy)` is false. Review Module 13 if that distinction is surprising.

### 4.2 `type()` has two roles

`type(obj)` inspects the object's concrete type. `type(name, bases, namespace, **keywords)` participates in dynamic class construction. Custom subclasses of `type` generally accept the class construction arguments, not the single-object inspection form. `Meta(C)` should not be used as a synonym for `type(C)`.

```python
class Meta(type):
    pass

C = Meta("C", (object,), {"kind": "parse"})
assert type(C) is Meta
assert C.kind == "parse"
assert type(C()) is C
try:
    Meta(C)
except TypeError:
    print("Meta expects construction arguments")
else:
    raise AssertionError("unexpected single-argument construction")
```

Direct construction receives an already populated dictionary; it does not automatically call `__prepare__` or execute a class body. Use the class statement for normal classes and `types.new_class` for programmatic creation when preparation and base resolution are required (26.06).

## 5. The class creation lifecycle

### 5.1 The normal path through `type`

```text
class Derived(Base, metaclass=Meta, policy="strict"):
    field = Descriptor()
    ...

Evaluate decorator expressions (if present), class header expressions
    -> resolve non-type bases using __mro_entries__ when applicable
    -> select the compatible metaclass
    -> Meta.__prepare__(name, bases, **keywords)
    -> execute class body into prepared namespace
    -> call Meta(name, bases, namespace, **keywords)
          [normally type(Meta).__call__ == type.__call__]
          -> Meta.__new__(Meta, name, bases, namespace, **keywords)
                -> super().__new__(...) / type.__new__
                     -> construct class, initialize names using __set_name__
                     -> next parent __init_subclass__ (cooperative chain)
                <- return class object
          -> Meta.__init__(new_class, name, bases, namespace, **keywords)
    -> apply class decorators, innermost first
    -> bind the returned object to Derived
```

This describes the ordinary type-derived cooperative path. Custom callables can alter the path; a metaclass returning a non-instance of itself can skip its initializer. The metaclass keyword is used for selection, not passed as a regular class keyword. Other keywords are available to the metaclass operations; `type.__new__` forwards remaining ones to the parent subclass hook. `object.__init_subclass__` rejects unexpected keywords. The new class's own subclass hook normally runs for its future subclasses, not for itself. Descriptors assigned after class creation do not automatically receive `__set_name__`.

### 5.2 Observe the order rather than memorizing it

**D03 — full lifecycle trace.** The list is synthetic and local. The descriptor need not implement `__get__` to have a name-initialization hook; this example implements both.

```python
events = []

class Field:
    def __set_name__(self, owner, name):
        events.append(f"set_name:{owner.__name__}.{name}")
        self.name = name

    def __get__(self, instance, owner=None):
        return self.name

class Base:
    def __init_subclass__(cls, *, mode, **kw):
        events.append(f"subclass:{mode}:{cls.field}")
        super().__init_subclass__(**kw)

class Meta(type):
    @classmethod
    def __prepare__(mcls, name, bases, **kw):
        events.append("prepare")
        return super().__prepare__(name, bases, **kw)

    def __new__(mcls, name, bases, ns, **kw):
        events.append("meta_new:before")
        cls = super().__new__(mcls, name, bases, ns, **kw)
        events.append("meta_new:after")
        return cls

    def __init__(cls, name, bases, ns, **kw):
        events.append("meta_init")
        super().__init__(name, bases, ns, **kw)

    def __call__(cls, *args, **kw):
        events.append("meta_call")
        return super().__call__(*args, **kw)

def decorate():
    events.append("decorator_expression")
    def apply(cls):
        events.append("decorator_apply")
        return cls
    return apply

@decorate()
class Handler(Base, metaclass=Meta, mode="strict"):
    events.append("body")
    field = Field()

    def __new__(cls):
        events.append("instance_new")
        return super().__new__(cls)

    def __init__(self):
        events.append("instance_init")

assert events == [
    "decorator_expression", "prepare", "body", "meta_new:before",
    "set_name:Handler.field", "subclass:strict:field", "meta_new:after",
    "meta_init", "decorator_apply",
]
Handler()
assert events[-3:] == ["meta_call", "instance_new", "instance_init"]
print(" -> ".join(events))
```

The descriptor has its assigned name before the base hook reads it. The metaclass's `__new__` resumes after both hooks return. `Meta.__init__` initializes the class object; `Handler.__init__` initializes an ordinary instance. The class decorator is applied after the metaclass initializer. Notice that `Meta.__call__` does **not** appear during definition of `Handler`. It appears when `Handler()` is executed. The type of `Meta` is `type`, so the creation call to `Meta(...)` is normally driven by `type.__call__`.

A class definition is executable code, not a passive schema. Any stage can raise an exception. A failure may prevent binding of the new class name (a pre-existing binding is not automatically erased); it cannot undo arbitrary earlier side effects. Keep framework construction hooks free of network calls and global registration where possible.

## 6. Namespace preparation and body execution

`__prepare__` is normally a class method with parameters `(mcls, name, bases, **kw)`. It returns the mapping used by the class body. It can supply additional temporary symbols or observe assignments that would otherwise be overwritten. The ordinary dictionary already preserves insertion order in modern Python; a custom mapping is unnecessary merely for that purpose. If a custom mapping is not a dictionary, convert it appropriately before passing it to `type.__new__`; preserve special entries and semantics. Normal class creation copies the namespace into class storage; `vars(C)` provides a read-only view, not a deep immutable object.

**D04 — duplicate field declarations.** This is a deliberately restricted rule for names beginning with `field_`, not a general duplicate-name ban (property setters and overload patterns can legitimately reuse names).

```python
class FieldNamespace(dict):
    def __setitem__(self, key, value):
        if key.startswith("field_") and key in self:
            raise TypeError(f"duplicate field: {key}")
        super().__setitem__(key, value)

class FieldMeta(type):
    @classmethod
    def __prepare__(mcls, name, bases, **kw):
        return FieldNamespace(super().__prepare__(name, bases, **kw))

    def __new__(mcls, name, bases, ns, **kw):
        return super().__new__(mcls, name, bases, dict(ns), **kw)

class Good(metaclass=FieldMeta):
    field_id = int
    field_label = str

assert Good.field_id is int
try:
    class Bad(metaclass=FieldMeta):
        field_id = int
        field_id = str
except TypeError as error:
    assert "duplicate field" in str(error)
    print("duplicate rejected during body execution")
else:
    raise AssertionError("duplicate allowed")
```

The second assignment fails before `FieldMeta.__new__` is called. With a plain mapping only the last value would remain, so a post-construction decorator cannot generally recover assignment history. This is a concrete justification for preparation rather than a generic reason to write a metaclass. The example does not police every way a mapping can be mutated (e.g. arbitrary dictionary operations); it is not a hostile-code defense. A fixed declarative field list with explicit duplicate validation is often easier.

**D05 — compare creation paths.** A namespace callback is trusted Python code; it is not source text evaluation.

```python
from types import new_class, prepare_class

class Meta(type):
    @classmethod
    def __prepare__(mcls, name, bases, **kw):
        return {"prepared": True}

class Ordinary(metaclass=Meta):
    pass

Direct = Meta("Direct", (), {})
Generated = new_class("Generated", (), {"metaclass": Meta},
                      lambda ns: ns.update(kind="parse"))
selected, ns, kw = prepare_class("Probe", (), {"metaclass": Meta})
assert selected is Meta and ns == {"prepared": True} and kw == {}
assert Ordinary.prepared and Generated.prepared
assert "prepared" not in vars(Direct)
assert Generated.kind == "parse"
print("preparation: statement/new_class yes, direct call no")
```

A direct metaclass call is suitable only when the caller already owns the namespace. `prepare_class` exposes selection and preparation; it is not the complete class construction pipeline. A method body does not treat the class namespace as an enclosing function scope: use `self.field`, `cls.field` or an explicit class reference as appropriate.

## 7. Metaclass `__new__` and `__init__`

The first parameter of metaclass `__new__` is the metaclass, conventionally `mcls`. The first parameter of its `__init__` is the new class, conventionally `cls`. `__new__` can examine the unconstructed namespace, reject invalid declarations before ordinary class construction or supply attributes that need initialization. `__init__` works with the already created class; do not return a value other than `None`. It receives the original arguments to the creation call, not necessarily a namespace reflecting every transformation made in `__new__`. Validate final class properties separately if required. Use cooperative `super()` rather than jumping straight to `type.__new__`, unless you are deliberately implementing the root operation.

**D06 — the roadmap's required-kind policy.** This variant requires every class using the metaclass to declare its own kind, even if an ancestor already declares one.

```python
class RequireKind(type):
    def __new__(mcls, name, bases, namespace, **kwargs):
        if "kind" not in namespace:
            raise TypeError("class must declare kind")
        return super().__new__(mcls, name, bases, namespace, **kwargs)

class Handler(metaclass=RequireKind):
    kind = "parse"

assert type(Handler) is RequireKind and Handler.kind == "parse"
try:
    class Missing(Handler):
        pass
except TypeError as error:
    assert "declare kind" in str(error)
    print("inherited kind is insufficient")
else:
    raise AssertionError("missing declaration accepted")
```

A class-level check is not instance input validation. This minimal example checks only presence, not type, identifier format, uniqueness, method compatibility or whether a class is abstract. It also does not prevent changing `Handler.kind` later. The lab will explicitly define a narrower contract and verify it. A policy that accepts inherited kinds would be a different specification, not an alternative implementation of the same rule.

### 7.1 Preserve the `__class__` closure

When a class body uses zero-argument `super()` or explicitly references `__class__` in a method, CPython may supply a `__classcell__` entry. Pass that same cell through to `type.__new__`. Do not reconstruct a namespace by retaining only public fields. Along with breaking methods, indiscriminate filtering can lose `__module__`, `__qualname__`, annotations and descriptors. The following negative example demonstrates a controlled definition failure, not a recommended transformation.

```python
class GoodMeta(type):
    def __new__(mcls, name, bases, ns, **kw):
        copied = dict(ns)
        copied["tag"] = "trusted"
        return super().__new__(mcls, name, bases, copied, **kw)

class BadMeta(type):
    def __new__(mcls, name, bases, ns, **kw):
        copied = dict(ns)
        copied.pop("__classcell__", None)
        return super().__new__(mcls, name, bases, copied, **kw)

class Base:
    def run(self):
        return "base"

class Good(Base, metaclass=GoodMeta):
    def run(self):
        return super().run() + ":good"

assert Good().run() == "base:good"
try:
    class Bad(Base, metaclass=BadMeta):
        def run(self):
            return super().run()
except RuntimeError:
    print("lost class cell detected")
else:
    raise AssertionError("missing class cell not detected")
```

The `RuntimeError` in this CPython experiment happens at class definition, before `Bad()` can be called. Do not pin tests to exact exception messages across releases. For ordinary class construction, preserve namespace entries unless a documented requirement says otherwise. If a custom metaclass returns an unrelated object, the class-cell contract may also fail; avoid such designs for public classes.

## 8. Metaclass `__call__` and instance construction

The class object is callable because its metaclass supplies a call operation. For a normal type-derived metaclass, calling `C(*args, **kw)` typically delegates to `type.__call__`, which invokes the class's `__new__` and then its initializer when the returned object is an instance of the requested class. A custom metaclass can intercept the call, but calling `cls(...)` within its own `__call__` usually re-enters the same hook and recurses. Use `super().__call__(*args, **kw)` for the normal path. Preserve return values and propagate exceptions unless an explicit documented policy demands a change.

```text
Meta(name, bases, ns)  -> ordinarily type.__call__ -> Meta.__new__/__init__ -> C
C(value)              -> Meta.__call__ -> type.__call__ -> C.__new__/__init__ -> instance
instance(value)       -> C.__call__ (if defined) -> application result
```

**D08 — three callable levels.**

```python
class Meta(type):
    def __call__(cls, *args, **kwargs):
        print("construct", cls.__name__)
        return super().__call__(*args, **kwargs)

class Scale(metaclass=Meta):
    def __init__(self, factor):
        if type(factor) is not int or factor < 1:
            raise ValueError("positive integer factor required")
        self.factor = factor

    def __call__(self, value):
        return self.factor * value

scale = Scale(factor=3)
assert scale(4) == 12
try:
    Scale(factor=0)
except ValueError:
    print("constructor rejection propagated")
else:
    raise AssertionError("invalid factor accepted")

class ReturnsOther:
    def __new__(cls):
        return "not an instance"
    def __init__(self):
        raise AssertionError("initializer must not run")

assert ReturnsOther() == "not an instance"
```

The metaclass call hook surrounds instance construction, not arbitrary methods or later calls to the instance. The normal class initializer is skipped for the unrelated return value in `ReturnsOther`. Avoid using this technique for ordinary factories or singleton caches: construction may be surprising, tests may share instances, failures may retain partially initialized state, and concurrent calls require an explicit synchronization and lifetime policy. A regular factory makes those choices visible.

### 8.1 Metaclass attributes versus class attributes

A method on a metaclass can be accessed through its class instances. A class's own methods are inherited through the ordinary class hierarchy; its instances do not automatically inherit metaclass methods. Class attribute lookup can involve metaclass descriptors, so reading class metadata may execute code. Inspect known trusted objects with `vars` or `inspect.getattr_static` when appropriate (26.01); do not treat either as a security boundary.

```python
class Meta(type):
    @property
    def label(cls):
        return "meta:" + cls.__name__

    def describe(cls):
        return cls.label

class Handler(metaclass=Meta):
    label = "instance label"

assert Handler.describe() == "meta:Handler"
assert Handler().label == "instance label"
assert not hasattr(Handler(), "describe")
print(Handler.label, Handler().label)
```

The metaclass property is a data descriptor even without a setter; it takes precedence over the class namespace for `Handler.label`. The ordinary instance sees the class attribute. This distinction can cause very subtle name collisions: use well-documented non-overlapping names.

## 9. Metaclass selection, inheritance and conflicts

### 9.1 Selection is a compatibility rule, not an ordering preference

For normal type-based metaclasses, start with the explicit candidate if supplied, otherwise use the base metaclass (or `type` with no bases). The chosen metaclass must be a nominal subtype of all candidate metaclasses, including those of every resolved base. A candidate that is more derived than the current winner replaces it; incomparable candidates produce a conflict. Python does not synthesize a new combined metaclass automatically.

| Class header situation | Result |
|---|---|
| No bases and no explicit metaclass | `type` |
| One ordinary base with custom metaclass | Usually that base's metaclass |
| Bases have metaclasses `M` and `N(M)` | `N`, if the ordinary base hierarchy is also valid |
| Explicit `M` but a base uses more-derived `N(M)` | `N`, not necessarily the explicit `M` |
| Unrelated type-derived `M` and `N` | `TypeError` unless an appropriate common subtype is supplied |

A special case: an explicitly supplied metaclass that is not an instance of `type` (for example a function) is used directly as the class creation callable. It may return something other than a class. This does not bypass compatibility rules if that callable eventually delegates to ordinary `type` construction with incompatible bases. Prefer normal type-derived metaclasses for class abstractions.

**D10 — select, fail and combine.**

```python
class LeftMeta(type):
    def __new__(mcls, name, bases, ns, **kw):
        ns = dict(ns)
        ns["left_policy"] = True
        return super().__new__(mcls, name, bases, ns, **kw)

class RightMeta(type):
    def __new__(mcls, name, bases, ns, **kw):
        ns = dict(ns)
        ns["right_policy"] = True
        return super().__new__(mcls, name, bases, ns, **kw)

class Left(metaclass=LeftMeta):
    pass

class Right(metaclass=RightMeta):
    pass

try:
    class Conflict(Left, Right):
        pass
except TypeError:
    print("incomparable metaclasses")
else:
    raise AssertionError("conflict not detected")

class CombinedMeta(LeftMeta, RightMeta):
    pass

class Both(Left, Right, metaclass=CombinedMeta):
    pass

class Selected(Both, metaclass=LeftMeta):
    pass

assert type(Both) is CombinedMeta
assert type(Selected) is CombinedMeta
assert vars(Both)["left_policy"] and vars(Both)["right_policy"]
print([c.__name__ for c in CombinedMeta.__mro__])
print([c.__name__ for c in Both.__mro__])
```

Both policies execute because each metaclass forwards through its own MRO. The order of metaclass bases determines which policy runs first. Class MRO and metaclass MRO are separate and may have different ordering. If either policy calls `type.__new__` directly, the second may be skipped. A common subtype alone does not prove semantic compatibility: both policies might use the same class attribute differently, expect incompatible namespace types or require different constructor keywords. Combining metaclasses from third-party frameworks can make upgrades fragile; prefer composition or supported framework extension points.

### 9.2 A separate MRO conflict

A valid metaclass cannot repair contradictory ordinary inheritance ordering by itself. This is a different `TypeError`.

```python
class X:
    pass
class Y:
    pass
class XY(X, Y):
    pass
class YX(Y, X):
    pass
try:
    class Impossible(XY, YX):
        pass
except TypeError:
    print("ordinary MRO conflict, despite all metaclasses being type")
else:
    raise AssertionError("inconsistent MRO accepted")
assert type(XY) is type(YX) is type
```

A third class of problem is incompatible instance layout, e.g. certain combinations of slotted classes or built-in extension types. Diagnose selection, ordinary MRO, layout and hook errors separately. Avoid forcing a custom MRO or patching `__bases__` to suppress an error; those changes may violate existing invariants and runtime constraints.

### 9.3 Keyword ownership and cooperation

The same class-header keyword arguments can be supplied to `__prepare__`, `__new__` and `__init__`. Consuming a keyword in `__new__` does not remove it from the original call to `__init__`. Document which phase owns each option and accept/forward others. Use `super()` in each cooperative implementation, validate values before irreversible actions, and let unknown keywords fail rather than silently dropping them. When forwarding to `type.__new__`, unconsumed arguments reach the parent subclass hook.

```python
class Meta(type):
    def __new__(mcls, name, bases, ns, *, tag, **kw):
        if tag not in ("local", "test"):
            raise ValueError("invalid tag")
        ns = dict(ns)
        ns["tag"] = tag
        return super().__new__(mcls, name, bases, ns, **kw)

    def __init__(cls, name, bases, ns, *, tag, **kw):
        super().__init__(name, bases, ns, **kw)

class Base:
    def __init_subclass__(cls, *, mode, **kw):
        if mode != "strict":
            raise ValueError("invalid mode")
        cls.mode = mode
        super().__init_subclass__(**kw)

class Good(Base, metaclass=Meta, tag="test", mode="strict"):
    pass
assert (Good.tag, Good.mode) == ("test", "strict")
try:
    class Typo(Base, metaclass=Meta, tag="test", mode="strict", typo=True):
        pass
except TypeError:
    print("unknown keyword rejected")
else:
    raise AssertionError("unknown keyword ignored")
```

Here the metaclass owns `tag`, while the base hook owns `mode`. The initializer accepts `tag` separately; `type.__init__` accepts the construction arguments/keywords for the ordinary path. Do not generalize this to arbitrary third-party metaclasses; their keyword contracts must be inspected and tested. A failing base hook can have already altered its new class or external state. Neither class construction nor cooperative `super()` supplies rollback.

## 10. Abstract base classes, typing and contracts

### 10.1 ABCMeta as a practical metaclass

An abstract base class (ABC) provides an explicit nominal interface with optional implementations. `abc.ABCMeta` tracks abstract members; a class still containing abstract methods cannot be instantiated normally. Inherit from `abc.ABC` instead of creating your own metaclass merely to enforce abstract methods. Abstract methods may contain reusable bodies. Overriding the name with a non-abstract member can satisfy the abstractness mechanism without implementing the intended behavior or signature.

**D13 — abstractness is not semantic validation.**

```python
from abc import ABC, ABCMeta, abstractmethod
import inspect

class Handler(ABC):
    @abstractmethod
    def run(self, text: str) -> str:
        raise NotImplementedError

class Missing(Handler):
    pass

class Good(Handler):
    def run(self, text: str) -> str:
        return text.strip()

class WrongShape(Handler):
    def run(self):
        return "wrong shape"

assert type(Handler) is ABCMeta
assert inspect.isabstract(Missing)
try:
    Missing()
except TypeError:
    print("abstract construction rejected")
else:
    raise AssertionError("abstract class instantiated")
assert Good().run(" x ") == "x"
assert not inspect.isabstract(WrongShape)
try:
    WrongShape().run("x")
except TypeError:
    print("ABC did not enforce signature")
else:
    raise AssertionError("wrong signature accepted")

class Virtual:
    pass
Handler.register(Virtual)
assert issubclass(Virtual, Handler)
assert Handler not in Virtual.__mro__
assert not hasattr(Virtual(), "run")
```

Virtual subclass registration affects membership checks; it neither injects methods nor ensures behavioral compliance. Use a local ABC in experiments, not global changes to library ABCs. If abstractness is changed after creation, `abc.update_abstractmethods` is the public tool for recomputing it on the affected class (base updates first; descendants are not automatically recomputed). When combining an ABC with another type-derived metaclass, the combined metaclass must be compatible with `ABCMeta`; subclassing `ABCMeta` directly may be appropriate if the custom policy actually requires abstractness. Remember that abstractness is determined by the ABC machinery during construction: a pre-`type.__new__` policy must not assume the new class's final abstract-method set is already computed.

### 10.2 Static typing and runtime contracts

Use annotations and protocols to describe what callers need, not the internal metaclass implementation. `type[Base]` describes class objects representing subclasses of `Base` for static typing, not ordinary `Base` instances. A callable factory may be typed as `Callable[[Config], Handler]` if its construction contract differs from normal classes. A runtime-checkable protocol checks limited structural presence, not full signatures or semantics; it is not a security gate. Do not assume a type checker understands attributes injected by arbitrary metaclasses or a custom `__call__` returning a different type. Publish explicit interfaces, use documented types or stubs for necessary generated APIs, and verify using your approved checker and actual behavior tests. Type annotations by themselves do not perform validation.

```python
from typing import Protocol

class HandlerLike(Protocol):
    def run(self, text: str) -> str: ...

class Normalize:
    def run(self, text: str) -> str:
        return text.strip()

def execute(handler: HandlerLike, text: str) -> str:
    if type(text) is not str:
        raise TypeError("text must be str")
    result = handler.run(text)
    if type(result) is not str:
        raise TypeError("handler must return str")
    return result

assert execute(Normalize(), " hello ") == "hello"
```

The protocol expresses an expected interface; the two explicit checks enforce this example's exact string type policy at runtime. It does not verify every possible handler's behavior. Tests should call the public interface, not merely assert that a metaclass was selected. For trusted functions `inspect.signature(...).bind(...)` checks call shape; it cannot prove return type, side effects or correctness. Do not evaluate arbitrary annotation expressions to make a validation decision. Avoid allowing user input to select classes, attributes or module paths directly.

## 11. Guided engineering lab — handler declaration policy versus explicit registry

### 11.1 Problem, requirements and architecture

You are implementing a small local preprocessing framework. It has two requirements that should not be conflated: a declared handler shape (identifier and method) and an admitted set of handlers that the application can dispatch to. Implement the first with a metaclass, then compare an `__init_subclass__` hook and an explicit registry. The registry validates at startup; it is the recommended approach for this ordinary use case. A metaclass is not justified solely because a policy can be expressed with one.

**Difficulty:** intermediate to advanced. **Prerequisites:** Sections 4–10, Modules 09, 13, 16, 17 and 26.04–06. **Tools:** Python 3.13, `unittest`, `inspect`, `re`, `types`. No dependencies, credentials, network or external plugin loading. Work in one scratch directory on a normal desktop. Use fixed locally defined classes, at most eight registered entries and at most 256 characters per text input or result. Stop scripts after 15 seconds if supported. The size bounds are teaching policies, not a runtime CPU/memory isolation guarantee.

| Contract | Requirement |
|---|---|
| Class declaration | Own `kind`: exact `str`, 1–24 lowercase ASCII letters/digits/underscores, begins with a letter. Own `run`: ordinary Python function with exactly two required positional-or-keyword parameters named `self` and `text`. No annotations required. |
| Timing | `RequireHandler` rejects malformed declarations before calling `type.__new__`; `HookRoot` checks when its subclass hook runs; ordinary classes are checked at explicit registration. |
| Inheritance | Metaclass and hook require redeclaration for each affected class. No abstract-root exemption in the metaclass. HookRoot itself is exempt because its hook only applies to subclasses. |
| Registry | Own local map, no automatic imports, duplicate keys rejected, maximum eight entries; validate shape before publishing. `snapshot()` returns a detached, read-only mapping. |
| Dispatch | Use an explicitly selected registered identifier; reject unknown identifiers; check exact text type and size; construct a new handler, call exactly once, validate exact string result and size; propagate handler exceptions. |
| Trust boundary | Only trusted classes without hostile descriptors, custom construction semantics, runtime mutation or forged signatures. Register only vetted zero-argument constructible implementations; constructor shape not fully validated at registration. Caller-supplied text is data only. |
| Lifecycle | Build registry at startup and publish a snapshot before concurrent reads. No concurrent mutation supported. Mapping immutability does not freeze the classes or make their implementations thread-safe. |

```text
trusted class body -> declaration validation (metaclass OR hook OR registry)
                    -> explicit registration -> bounded immutable mapping snapshot
untrusted data ----> validate key and text -> lookup fixed class -> construct -> run
                                             -> validate result -> return
```

**Invariant:** after a failed registration, prior mapping entries remain unchanged. Duplicate detection and capacity are registration policies, not metaclass concerns. Because a class definition is executable, neither shape validation nor the registry can safely admit arbitrary Python classes from unknown sources. The validation function checks a deliberately restricted form of `run`, not all valid Python callable patterns; rejecting static methods, defaults, extra parameters, async functions and generators is intentional. A trusted function may still lie about its signature using metadata or fail at runtime. Behavior tests and provenance are required.

### 11.2 Implementation — save as `meta_lab.py`

Predict which checks happen at definition time, registration time and invocation time. Use the same policy function for all three mechanisms so their trade-offs are comparable rather than changing requirements silently.

```python
import inspect
import re
from types import MappingProxyType

MAX_HANDLERS = 8
MAX_TEXT = 256
_KIND = re.compile(r"[a-z][a-z0-9_]{0,23}")


def valid_kind(kind):
    return (type(kind) is str and 1 <= len(kind) <= 24
            and _KIND.fullmatch(kind) is not None)


def validate_declaration(namespace):
    kind = namespace.get("kind")
    if not valid_kind(kind):
        raise TypeError("declare a valid kind")
    method = namespace.get("run")
    if (not inspect.isfunction(method)
            or inspect.iscoroutinefunction(method)
            or inspect.isgeneratorfunction(method)
            or inspect.isasyncgenfunction(method)):
        raise TypeError("declare an ordinary synchronous run function")
    parameters = tuple(inspect.signature(method, follow_wrapped=False).parameters.values())
    if (tuple(p.name for p in parameters) != ("self", "text")
            or any(p.kind is not inspect.Parameter.POSITIONAL_OR_KEYWORD
                   or p.default is not inspect.Parameter.empty
                   for p in parameters)):
        raise TypeError("run must have shape run(self, text)")
    return kind


class RequireHandler(type):
    def __new__(mcls, name, bases, ns, **kw):
        validate_declaration(ns)
        return super().__new__(mcls, name, bases, ns, **kw)


class HookRoot:
    def __init_subclass__(cls, **kw):
        validate_declaration(vars(cls))
        super().__init_subclass__(**kw)


class MetaStrip(metaclass=RequireHandler):
    kind = "strip"

    def run(self, text):
        return text.strip()


class HookStrip(HookRoot):
    kind = "strip"

    def run(self, text):
        return text.strip()


class PlainStrip:
    kind = "strip"

    def run(self, text):
        return text.strip()


class Registry:
    def __init__(self):
        self._handlers = {}

    def register(self, cls):
        if not isinstance(cls, type):
            raise TypeError("class required")
        kind = validate_declaration(vars(cls))
        if kind in self._handlers:
            raise ValueError("duplicate handler")
        if len(self._handlers) >= MAX_HANDLERS:
            raise ValueError("registry full")
        self._handlers[kind] = cls

    def snapshot(self):
        return MappingProxyType(dict(self._handlers))


def check_text(value):
    if type(value) is not str:
        raise TypeError("text must be str")
    if len(value) > MAX_TEXT:
        raise ValueError("text too long")
    return value


def dispatch(snapshot, kind, text):
    if not valid_kind(kind):
        raise ValueError("invalid identifier")
    check_text(text)
    if kind not in snapshot:
        raise KeyError("unknown handler")
    cls = snapshot[kind]
    return check_text(cls().run(text))


if __name__ == "__main__":
    for handler in (MetaStrip, HookStrip, PlainStrip):
        registry = Registry()
        registry.register(handler)
        assert dispatch(registry.snapshot(), "strip", " x ") == "x"
    print("three policies, same dispatch result")
```

**Walkthrough:** `validate_declaration` reads raw own namespace entries; no inherited method counts as a declaration. It avoids `getattr` binding when examining the function. `inspect.signature` works on the trusted ordinary function, not the class constructor; `follow_wrapped=False` avoids following `__wrapped__` but does not make forged `__signature__` metadata impossible. An async or generator function can return a coroutine/generator instead of a string, so we deliberately reject those direct function definitions. An ordinary function can still return any object; dispatch validates the actual result. The lab does not claim that introspection of untrusted objects is safe. `Registry.register` validates before mutating, making duplicate and invalid declarations observable without replacing the original entry. A snapshot copies the small dictionary before wrapping it; a live mapping proxy alone would expose later mutations.

The metaclass checks the namespace before descriptor and base hooks; the hook runs after descriptor initialization and may see other effects of construction. They are equivalent for the simple handler shape but not for timing, inheritance composition or side effects. Neither protects against mutation after validation. Explicit registration checks the final declaration including any decorator changes, provided that the registration is actually performed. Runtime dispatch validates text only at the boundary and does not catch or disguise handler failures. A successful shape test is not a proof of handler semantics or constructor compatibility. If your real framework requires multiple constructor signatures, inject explicit factories with tested contracts rather than silently accepting them here.

### 11.3 Automated tests — save as `test_meta_lab.py`

The expected values are fixed independently of implementation logic. Tests cover positive, boundary, failure and lifecycle cases. Run them from the directory containing both files.

```python
import unittest
from meta_lab import (
    RequireHandler, HookRoot, MetaStrip, HookStrip, PlainStrip,
    Registry, dispatch,
)


class Tests(unittest.TestCase):
    def setUp(self):
        self.registry = Registry()
        self.registry.register(PlainStrip)
        self.snapshot = self.registry.snapshot()

    def test_three_variants(self):
        for handler in (MetaStrip, HookStrip, PlainStrip):
            with self.subTest(handler=handler.__name__):
                registry = Registry()
                registry.register(handler)
                self.assertEqual(dispatch(registry.snapshot(), "strip", " a "), "a")

    def test_missing_kind(self):
        with self.assertRaises(TypeError):
            class Bad(metaclass=RequireHandler):
                def run(self, text):
                    return text

    def test_inherited_declaration_rejected(self):
        with self.assertRaises(TypeError):
            class Bad(MetaStrip):
                pass

    def test_hook_rejects_missing_method(self):
        with self.assertRaises(TypeError):
            class Bad(HookRoot):
                kind = "test"

    def test_invalid_kind(self):
        for invalid in (None, True, "", "Upper", "a-b", "a" * 25, "é"):
            with self.subTest(invalid=invalid):
                with self.assertRaises(TypeError):
                    class Bad(metaclass=RequireHandler):
                        kind = invalid
                        def run(self, text):
                            return text

    def test_wrong_shape(self):
        with self.assertRaises(TypeError):
            class Bad(metaclass=RequireHandler):
                kind = "bad"
                def run(self, text="default"):
                    return text

    def test_async_and_generator(self):
        with self.assertRaises(TypeError):
            class Async(metaclass=RequireHandler):
                kind = "async_handler"
                async def run(self, text):
                    return text
        with self.assertRaises(TypeError):
            class Generator(metaclass=RequireHandler):
                kind = "generator"
                def run(self, text):
                    yield text

    def test_explicit_registration_failure(self):
        class Bad:
            kind = "bad"
            run = staticmethod(lambda text: text)
        with self.assertRaises(TypeError):
            self.registry.register(Bad)
        with self.assertRaises(TypeError):
            self.registry.register(PlainStrip())
        self.assertEqual(dict(self.registry.snapshot()), {"strip": PlainStrip})

    def test_duplicate_is_not_replaced(self):
        with self.assertRaises(ValueError):
            self.registry.register(MetaStrip)
        self.assertIs(self.registry.snapshot()["strip"], PlainStrip)

    def test_detached_read_only_snapshot(self):
        class Echo:
            kind = "echo"
            def run(self, text):
                return text
        self.registry.register(Echo)
        self.assertNotIn("echo", self.snapshot)
        self.assertIn("echo", self.registry.snapshot())
        with self.assertRaises(TypeError):
            self.snapshot["echo"] = Echo

    def test_capacity(self):
        def run(self, text):
            return text
        for i in range(7):
            cls = type(f"Handler{i}", (), {"kind": f"h{i}", "run": run})
            self.registry.register(cls)
        self.assertEqual(len(self.registry.snapshot()), 8)
        extra = type("Extra", (), {"kind": "extra", "run": run})
        with self.assertRaises(ValueError):
            self.registry.register(extra)
        self.assertEqual(len(self.registry.snapshot()), 8)

    def test_unknown_and_malformed_identifiers(self):
        with self.assertRaises(KeyError):
            dispatch(self.snapshot, "missing", "x")
        for key in ([], "__dict__", "a" * 25):
            with self.subTest(key=key):
                with self.assertRaises(ValueError):
                    dispatch(self.snapshot, key, "x")

    def test_text_bounds(self):
        self.assertEqual(dispatch(self.snapshot, "strip", ""), "")
        self.assertEqual(dispatch(self.snapshot, "strip", "x" * 256), "x" * 256)
        with self.assertRaises(ValueError):
            dispatch(self.snapshot, "strip", "x" * 257)
        for text in (1, True, None):
            with self.subTest(text=text):
                with self.assertRaises(TypeError):
                    dispatch(self.snapshot, "strip", text)

    def test_result_validation(self):
        class BadResult:
            kind = "bad"
            def run(self, text):
                return 1
        class TooLong:
            kind = "long"
            def run(self, text):
                return "x" * 257
        self.registry.register(BadResult)
        self.registry.register(TooLong)
        with self.assertRaises(TypeError):
            dispatch(self.registry.snapshot(), "bad", "x")
        with self.assertRaises(ValueError):
            dispatch(self.registry.snapshot(), "long", "x")

    def test_single_call_and_propagation(self):
        calls = []
        class Fails:
            kind = "fails"
            def run(self, text):
                calls.append(text)
                raise RuntimeError("handler failure")
        self.registry.register(Fails)
        with self.assertRaisesRegex(RuntimeError, "handler failure"):
            dispatch(self.registry.snapshot(), "fails", "x")
        self.assertEqual(calls, ["x"])

    def test_classcell_forwarding(self):
        class Base:
            def run(self, text):
                return text.upper()
        class Derived(Base, metaclass=RequireHandler):
            kind = "upper"
            def run(self, text):
                return super().run(text)
        self.assertEqual(Derived().run("a"), "A")


if __name__ == "__main__":
    unittest.main()
```

```bash
python -W error meta_lab.py
python -W error -m unittest -v test_meta_lab
```

Expected: three implementations produce the same result and 16 tests pass. Record actual results, including failures; do not edit assertions merely to make tests green. If a subclass definition fails outside the test context, check whether the exception occurred before `type.__new__`, during a base hook or after it.

### 11.4 Independent lab extension and acceptance gate

After running the guided code, close the solution. Implement a fourth class `PlainUpper` with kind `upper`. Register both plain classes in one local registry, then add an invalid class with a valid identifier but an incompatible constructor; demonstrate that declaration shape alone is not sufficient. Document the expected exception and design a better explicit factory interface or startup smoke-test for your own trusted handler system. Do not silently execute constructors for arbitrary third-party classes. Add tests for a successful non-ASCII payload, a subclass of `str` rejected by the exact-type policy, a wrong argument kind (keyword-only `text`), and a successful handler invoked exactly once. Run before and after an intentional defect, restore correct code, and preserve logs. The guide's tests do not prove every one of these extensions; they are learner work.

Deliver `meta_lab.py`, `test_meta_lab.py`, your additional tests, a small event trace, environment record and ADR. Acceptance: all original and new tests pass; rejected registrations leave snapshots unchanged; explain where class declaration checks occur and why explicit registration is preferable for this lab; defend the implementation without AI. Keep class declarations immutable by convention after startup; do not claim the snapshot guarantees immutability of class metadata. Clean up temporary test scripts after recording evidence.

## 12. Independent programming exercises

Use separate local scripts and test modules for each exercise. All use the environment in Section 3, trusted fixed classes, synthetic inputs, standard library only, no dynamic source execution, and no more than eight registered handlers or 100 generated classes per timed batch. Use `python -W error -m unittest -v <test_module>` with the actual module name. Keep code, predictions, actual output, test logs, design decisions and known limitations. The tasks deliberately reduce guidance. Do not consult AI or copy the guided lab before your first independent attempt. The expected behaviors below are acceptance oracles, not completed tests.

### E01 — Separate class creation from instance creation

**Difficulty:** foundation–intermediate. **Prerequisites:** Sections 4–5 and 8. **Goal:** explain the two call levels without relying on print statements in a real library.

Implement a local event-recording metaclass and a class `Counter` accepting an exact nonnegative integer `start`. Record preparation, class allocation, class initialization, construction call, instance allocation and instance initialization. Provide a `read()` method that does not append to the event list. Use explicit errors for negative, Boolean or non-integer input. No global application registry and no constructor caching. Return distinct ordinary instances for two successful calls.

- Hint 1: use one synthetic list and clear it after the definition trace.
- Hint 2: use a class method for preparation and forward `*args, **kwargs` in the call hook.
- Hint 3: compare the event list after an invalid call with the valid trace; instance initialization may begin and then raise.

Test that definition events occur exactly once, two calls yield independent objects with starts 0 and 5, no construction occurs during `read()`, and rejected input propagates an error. Deliver exact expected/observed sequences, code and tests. Pass only if you can explain why defining `Counter` did not execute its metaclass's instance-call hook and why a constructor error does not undo preceding trace entries.

### E02 — Duplicate field preparation and preservation

**Difficulty:** intermediate. **Prerequisites:** Sections 6–7; descriptors and MRO. **Goal:** choose namespace preparation only when assignment history matters.

Create a trusted `FieldMeta` whose namespace detects repeated `column_` declarations and accepts other rebindings. A `Column` descriptor records its owner/name in `__set_name__`. Define a base method and a subclass method using `super()`. Test that the descriptor is initialized, the method works, a repeated column declaration fails before class creation and a normal method name can be rebound. Include a class decorator that adds a descriptor after construction and explain its separate initialization responsibility; do not generalize late attachment to arbitrary descriptors. Use fixed class definitions, not user-provided names or generated code.

- Hint 1: a dictionary subclass can override assignment; use a distinct instance per preparation.
- Hint 2: copy the entire mapping, not just column keys.
- Hint 3: compare with an ordinary list of column specifications validated explicitly for duplicate names.

Deliver both designs, failure trace and comparison ADR. Pass if tests distinguish body-time duplicate detection from post-construction checks, preserve the class cell, and explain why a custom mapping does not make a hostile body safe.

### E03 — Repair a conflict and verify both policies

**Difficulty:** intermediate–advanced. **Prerequisites:** Sections 9–10; cooperative `super()`. **Goal:** reason about two independent MROs.

Implement two metaclasses `RequireVersion` and `TagOrigin` using trusted static declarations; the first rejects missing positive exact integer `version`, the second adds a fixed `origin` value. Use a local class hierarchy and a combined metaclass. Require distinct owned namespace fields, no external mutation, and forwarding of all remaining class keywords. Create a case where the separate metaclasses conflict, then repair it with a common subtype. Demonstrate an ordinary inconsistent-MRO case that remains invalid regardless of successful metaclass selection. Add an ABC-based alternative using composition or a single compatible subclass of `ABCMeta` if necessary.

- Hint 1: inspect `type(Base).__mro__` for each base.
- Hint 2: replacing `super().__new__` by direct `type.__new__` can skip the other policy.
- Hint 3: test the newly defined class's own dictionary, not merely inherited attributes.

Tests: missing, zero and Boolean version rejection; both policies run; incomparable candidates reject; combined metaclass preserves normal instance method behavior; explicit less-derived metaclass does not replace a more-derived one. Deliver both MROs, tests, and a documented decision to combine only controlled policies. Pass if you can defend why metaclass combination cannot guarantee all framework semantics or ordinary layout compatibility.

### E04 — Diagnose abstractness and a misleading callable contract

**Difficulty:** advanced. **Prerequisites:** Section 10 and 26.01/03. **Goal:** distinguish nominal, abstract, shape and behavioral checks.

Define a local ABC `Reader` requiring `read(self, key)`. Implement a correct subclass and a non-abstract wrong-signature subclass. Show that virtual registration does not add methods, using a fresh unrelated local class. Build a trusted startup admission function that rejects classes with incompatible `read` shape and refuses virtual-only subclasses (check actual MRO membership under your trusted-object policy). Keep a registry of at most four classes, no automatic discovery. Do not evaluate annotations or execute arbitrary callables. Add a behavior test where the method raises an expected exception and a case where an implementation returns the wrong type. The registry must not claim shape proves behavior.

- Hint 1: `inspect.isabstract` and `inspect.signature` answer different questions.
- Hint 2: a check of actual inheritance can inspect `__mro__`; it is not a security sandbox.
- Hint 3: choose a public error contract, not exact interpreter-generated messages.

Deliver tests for abstractness, virtual-only exclusion, method shape, exact result type and exception propagation. Pass if the nominally acceptable but behaviorally wrong implementation is rejected by the appropriate boundary and you explain the limitations of static analysis.

### E05 — Architectural decision: retire unnecessary metaprogramming

**Difficulty:** advanced. **Prerequisites:** Sections 7–11 and Module 16. **Goal:** preserve a public contract while removing hidden class creation policy where unnecessary.

Starting from the lab's requirements (not its implementation), design a local transformation service supporting `strip`, `upper` and `identity`. Implement a metaclass declaration variant and an explicit function registry alternative with the same dispatch result/error contract. No automatic imports, no arbitrary attribute selection, no dynamic source execution. Limit keys to the lab's format and text to 256 characters. Validate duplicates and publish a detached read-only snapshot at startup. Test both with identical independent cases; compare class construction, registration and execution failure timing, extensibility, static typing and runtime complexity. Include a small measured benchmark of registration or creation using repeated batches and report raw samples, not a claim of universal speedup.

- Hint 1: use one dispatch contract and separate implementation adapters.
- Hint 2: compare what happens to an invalid definition that is never registered.
- Hint 3: the simpler variant need not reject an invalid unused declaration at definition time; document that difference explicitly rather than claiming exact lifecycle equivalence.

Deliver two implementations, tests, environment and benchmark evidence, and an ADR with context, alternatives, decision, consequences, residual risks and reversal criteria. Pass if all dispatch contracts match, invalid operations cannot reach arbitrary code selection, tests detect an intentionally dropped duplicate check or output guard, and you independently explain why an explicit registry is the default. A metaclass is justified only if a verified requirement cannot be satisfied with a simpler alternative.

## 13. Systematic debugging and code review

A metaclass bug may appear at import time long before the class is instantiated. Investigate the earliest failed stage, not the final exception alone. Use a small local reproducer with fixed classes; avoid importing unverified modules merely to inspect them.

| Symptom | Likely stage | Diagnostic and correction |
|---|---|---|
| `TypeError` mentioning metaclass conflict | Selection | Inspect `type` of each base and explicit candidate. Compare nominal MROs; do not add a combined metaclass blindly. |
| Inconsistent MRO or layout error | Ordinary type construction | Simplify base combinations and inspect class MROs; metaclass compatibility is not enough. |
| Missing or duplicate class field | Body or pre-construction policy | Trace `__prepare__` and namespace keys; check own vs inherited policy. |
| Unknown class keyword | Hook forwarding | Record keyword names at each phase; identify owner and forward remaining kwargs cooperatively. |
| `RuntimeError` involving `__class__` | Class cell forwarding | Inspect trusted namespace keys before and after copy; preserve cell identity and other special entries. |
| Descriptor not initialized | `__set_name__` | Determine whether it was in the original class body or attached later. |
| Missing policy marker | Cooperative MRO or decorator replacement | Inspect actual selected metaclass and class identity before/after decorators; verify `super` chain. |
| Abstract class refuses instantiation | ABC policy | Check `inspect.isabstract`, override names and `__abstractmethods__`; do not remove abstraction to silence test. |
| Infinite recursion on `C()` | Metaclass call | Find `cls(...)` inside `__call__`; delegate normally via `super().__call__`. |
| Wrong handler allowed | Shape vs behavior | Verify actual dispatch result and errors; ensure trusted class contract, independent tests and bounded input. |

A safe diagnostic report for local, trusted classes:

```python
import inspect

class Meta(type):
    pass
class Base:
    pass
class Worker(Base, metaclass=Meta):
    def run(self, text):
        return text

print("class:", Worker.__name__)
print("bases:", [c.__name__ for c in Worker.__bases__])
print("class MRO:", [c.__name__ for c in Worker.__mro__])
print("metaclass MRO:", [c.__name__ for c in type(Worker).__mro__])
raw = inspect.getattr_static(Worker, "run")
assert inspect.isfunction(raw)
print("run parameters:", list(inspect.signature(raw).parameters))
```

Avoid dumping complete namespaces, default values, annotations, reprs or live request contents into production logs. Inspection may itself execute code on custom objects. Use targeted breakpoints in owned local hooks, not remote attachment (Module 27). Preserve the original traceback and reproduce with a test before editing. A review should ask whether the metaclass needs to exist at all, which operation causes side effects, whether composition is possible, and whether public behavior remains stable on subclassing.

## 14. Performance, memory and design trade-offs

### 14.1 Cost model

Distinguish class definition cost, instance construction cost and normal method dispatch. A metaclass `__new__` policy executes at class creation, so it may affect startup or import time more than request-time processing. A metaclass `__call__` wrapper executes for ordinary class calls and may affect every object construction. A class contains references to its namespace members, bases and associated metadata; retaining thousands of generated classes in caches or registries can keep their functions and captured state alive. Do not assume class objects are inexpensive or that garbage collection occurs immediately. No universal memory size or fixed creation complexity follows from the language specification.

For a bounded validation policy that scans n declaration entries and k function parameters, a simple scan uses O(n+k) additional work ignoring arbitrary hook execution, lookup implementation and parser costs. The lab checks a fixed number of names and a two-parameter signature; the registry snapshot copies r entries in O(r) time/space under the usual dictionary model. Dictionary lookups are usually expected constant time for ordinary trusted keys; collision behavior and custom user code can change costs. The lab checks identifier length before running the bounded regex; `strip()` and result creation depend on text length. `inspect.signature` has implementation-dependent work and should be used once at registration rather than per request. Handler execution cost is unconstrained by the declaration shape. Do not describe all metaclass construction as O(1).

### 14.2 Measure a controlled class-creation workload

This local benchmark compares ordinary `type` construction with a minimal extra validation step. It does not measure end-to-end service performance or compare equivalent features (the baseline does not validate). Run several samples; garbage collection is left at its existing setting. The retained list is local to each batch and released when it returns. Do not interpret timing noise as a regression.

```python
from statistics import median
from time import perf_counter_ns

class Checked(type):
    def __new__(mcls, name, bases, ns, **kw):
        if type(ns.get("kind")) is not str:
            raise TypeError("kind must be str")
        return super().__new__(mcls, name, bases, ns, **kw)

def batch(meta):
    start = perf_counter_ns()
    created = [meta(f"Local{i}", (), {"kind": "parse"}) for i in range(100)]
    assert len(created) == 100
    return (perf_counter_ns() - start) / 100

for meta in (type, Checked):
    batch(meta)  # warm-up, not included in reported samples
samples = {type: [], Checked: []}
for i in range(7):
    order = (type, Checked) if i % 2 == 0 else (Checked, type)
    for meta in order:
        samples[meta].append(batch(meta))
for meta, values in samples.items():
    print(meta.__name__, "ns/class samples:", [round(x) for x in values])
    print("median ns/class:", round(median(values)))
```

The elapsed interval includes dictionary creation, name formatting, class allocation and the assertion. It excludes releasing the `created` local after the end timestamp. Interleaving order reduces one simple ordering bias but does not remove all runtime variability. Record interpreter, OS, architecture, load and GC configuration; rerun in a fresh process. If you want to justify an optimization, compare equal feature sets, separate validation from allocation, measure representative workloads and include memory retention observations (Module 21). `tracemalloc` tracks selected allocations, not total process RSS; neither shallow `getsizeof` nor one trace proves a type's full memory footprint. This lesson's timings are not production capacity estimates.

### 14.3 Select the least complex sufficient mechanism

| Requirement | Default approach | When to consider a metaclass |
|---|---|---|
| Select operation by key | Explicit registry or dictionary | Almost never just for lookup |
| Configure individual objects | Constructor, dataclass or composition | Only if distinct type-level policy is essential |
| Add metadata to selected classes | Class decorator | If the policy must apply across a hierarchy or before construction and simpler hooks cannot meet it |
| Validate every subclass | `__init_subclass__` | If validation must run before ordinary construction effects, or namespace preparation is needed |
| Require abstract methods | `ABC` / existing `ABCMeta` | Custom subclass of `ABCMeta` only for an additional justified policy |
| Dynamically choose a class | Factory or `types.new_class` | If the generated classes genuinely require a custom creation policy |
| Observe class-body assignments before overwrite | Explicit field list first | A custom prepared namespace if the class-body syntax itself is a requirement |
| Intercept ordinary construction | Factory or ordinary class initializer | Cross-hierarchy framework contract with documented lifecycle and compatibility constraints |

A short ADR for the lab: choose an explicit registry because admission at startup is sufficient, missing unused declarations need not fail imports, tests can use independent maps, and adding a new handler requires no metaclass inheritance. The consequence is that authors can define invalid unused classes; admission and behavior tests are mandatory for classes used by the service. Revisit only if a concrete framework requirement mandates class-definition-time validation or body-time duplicate tracking that cannot be expressed with simpler hooks. A custom metaclass introduces hidden control flow for subclasses, constraints on multiple inheritance, static tooling uncertainty and potential compatibility costs. A successful demonstration does not justify adoption.

## 15. Compatibility, implementation boundaries and security

### 15.1 Version and implementation awareness

| Mechanism | Availability / scope | What to verify |
|---|---|---|
| `metaclass=` syntax and `__prepare__` | Python 3.0 onward | Normal class construction and forwarding on actual target runtimes |
| Zero-argument `super()` | Python 3.0 onward | Class-cell preservation in custom metaclasses |
| `__init_subclass__`, `__set_name__` | Python 3.6 onward | Cooperative hook order; late attachment behavior |
| Ordered dict behavior | Language guarantee from Python 3.7 | Do not write custom namespace just for order |
| `types.new_class`, `types.prepare_class` | Python 3.3 onward | Callback and namespace behavior; resolution mechanisms depend on version |
| `__mro_entries__` | Python 3.7 onward | Base resolution, not ordinary direct `type()` parity |
| `ABC`, `ABCMeta` | ABCMeta introduced in Python 3.0; ABC helper in 3.4 | Abstractness and virtual subclasses; conflict rules |
| `abc.update_abstractmethods` | Python 3.10 onward | Explicit recomputation when required |
| `type[T]` built-in generic syntax | Python 3.9 onward | Static tooling compatibility; no automatic runtime enforcement |
| CPython `__classcell__` entry | CPython-specific documented mechanism since 3.6 | Forward existing cell; do not assume internal storage on alternative interpreters |

The teaching target is CPython 3.13. Use actual interpreters to verify other releases or platforms. Do not infer compatibility from documentation or a successful parse alone. The examples use standard library only, but successful Linux execution does not certify Windows, macOS, alternative implementations, free-threaded or debug builds. Avoid shared mutable state in creation hooks and `__call__`; the GIL is not a general synchronization guarantee. For concurrent publication use an explicit application synchronization/lifecycle policy. Free-threaded testing belongs to the compatibility matrix when the deployment requires it.

In CPython 3.13.5, `Python/bltinmodule.c` contains the class construction helper `builtin___build_class__`, which participates in base resolution, metaclass selection, preparing the namespace and calling the selected constructor. In `Objects/typeobject.c`, `_PyType_CalculateMetaclass` resolves compatible nominal types; the normal type construction path invokes the descriptor naming hook before the subclass hook; `type_call` implements ordinary type-call initialization including the check of the returned object's type. These are release-specific implementation details; do not rely on symbol names, C struct layout, opcode listings, caches or internal call paths as a stable public API. Module 27 develops runtime internals in greater depth. The public semantics and your observed event traces are the primary application-level contracts.

### 15.2 Security boundaries and recovery

Class bodies, metaclasses, descriptors, decorators, imports and instance calls all execute Python code. A declaration validation hook is not a sandbox, a plugin approval system or a guarantee that a class is immutable. A malicious or compromised dependency can do work before or after a policy runs. Restrict code provenance, review dependencies and explicitly select trusted implementations; never construct/import classes based directly on untrusted identifiers or allow arbitrary source execution. Map user-provided identifiers to an allowlisted registry and validate arguments and outputs separately. The lab assumes trusted code; its shape inspection and input lengths do not isolate execution or bound a handler's CPU usage. For untrusted code execution, use a professionally designed isolation architecture outside this lesson, not a metaclass.

Avoid network calls and resource acquisition during class construction. Prefer pure class-policy checks and explicit startup operations with rollback and logging. If a class decorator fails after registration, the registration may remain. A failed import may leave references or other side effects. Use a temporary registry and publish only after all validation and trusted startup operations succeed; do not assume all side effects are reversible. Do not log raw namespaces, secrets or request values. Keep tests isolated and use local registries rather than altering third-party global state. Clean up temporary artifacts; do not modify the approved curriculum tree to run a practice script.

## 16. Real-world engineering applications

| Domain | Example problem | Appropriate engineering choice |
|---|---|---|
| Software/backend engineering | Ensure service handler classes have a declared interface | ABC or protocol plus explicit startup validation; metaclass only for essential framework lifecycle constraints |
| Data engineering | Define schemas whose fields require body-time duplicate tracking | Explicit schema objects normally; a prepared namespace only when a class-based declarative syntax is a genuine requirement |
| DevOps / platform engineering | Validate deployment adapters and control initialization | Explicit registry, versioned config and deterministic startup; avoid hidden import side effects |
| Distributed systems | Ship task definitions to workers | Stable operation IDs and versioned data contracts, not process-local generated class identity |
| Machine learning / MLOps | Select feature transformers or inference handlers | Constructor injection, typed interfaces, registries, model/config artifacts and runtime tests |
| Generative AI / agent engineering | Select known tools from structured requests | Explicit allowlisted tool dispatch, schema validation and authorization; never resolve arbitrary classes from model output |
| AI infrastructure | Select backend implementation by capability | Capability checks and explicit adapter/factory selection; use existing framework metaclasses only as required by the library |

Frameworks may use class creation for declarative model schemas or abstract contracts. This does not mean every framework uses a custom metaclass, or that a metaclass validates request data or model outputs. Inspect the specific library version and public extension mechanism before integrating. The lab's preprocessor is synthetic and is not an inference framework, production ORM, distributed scheduler or security isolation mechanism.

Stage transfer: Project 09 (`09-plugin-based-task-execution-engine`) can use the explicit registry and trust-boundary decisions; Project 06 (`06-reusable-python-validation-library`) can use a documented interface instead of hidden class policies; Project 10 (`10-production-python-application`) can use startup admission and regression tests. The remaining stage projects are not dependencies of this exercise. Stage 2 owns DSA; other disciplines own production deployment, model frameworks and infrastructure. Apply these principles without inventing requirements for those projects.

## 17. Knowledge assessment and answer guide

Close the code first. Predict results and write short explanations before consulting the answers. Use a fresh interpreter only after recording the prediction. The answers explain concepts; they do not replace independent coding evidence.

1. What are `type(instance)`, `type(Handler)` and `type(type)` when `Handler` uses `Meta(type)`?
2. Why is a class not a subclass of its metaclass merely because it uses it?
3. List the class-statement phases, including decorator expression evaluation and later application.
4. Does a direct call to `Meta(name, bases, ns)` perform `__prepare__`? What does `types.new_class` provide?
5. What are the first parameters of metaclass `__new__`, `__init__` and `__call__`?
6. Which call hook runs when `Meta` creates `Handler`, and which runs when `Handler()` executes?
7. When does the ordinary initializer not run after `__new__` returns?
8. Why must `__classcell__` survive namespace copying?
9. In what order do `__set_name__`, `__init_subclass__`, metaclass initialization and class decorator application occur on the normal path?
10. Can the prepared namespace help detect an overwritten field? Why is this not a general sandbox?
11. If a base has metaclass `N(M)` and the explicit candidate is `M`, which is selected?
12. Why does inheriting from unrelated metaclasses fail? Does a common subtype prove the base hierarchy is otherwise valid?
13. Why might a second metaclass's policy not run even with a compatible combined metaclass?
14. Does `ABCMeta` enforce function signatures or inject methods into virtual subclasses?
15. Why is a declaration validation test different from a dispatch-time input/output test?
16. Is a read-only registry snapshot enough to make its classes immutable and their methods thread-safe?
17. When is `__prepare__` a stronger justification for a metaclass than automatic registration?
18. If a lab benchmark finds a faster class creation path, can you promise faster production inference? What evidence is needed?

### Answer guide

1. `Handler`, `Meta`, and `type` respectively. `Meta` itself is normally an instance of `type`.
2. Instance-of and inheritance are distinct relationships. Inspect the class MRO and the metaclass MRO separately.
3. Evaluate decorator expressions and header expressions; resolve bases; select metaclass; prepare namespace; execute body; call metaclass (usually `__new__` and `__init__` with ordinary hooks inside `type.__new__`); apply decorators from innermost outward; bind returned object.
4. No automatic preparation on direct invocation. `new_class` resolves bases, prepares using the selected metaclass, invokes a trusted namespace callback and calls the metaclass.
5. The metaclass (`mcls`), newly created class (`cls`), and called class (`cls`) respectively. The names are conventions.
6. Normally `type(Meta).__call__`, i.e. `type.__call__`, drives `Meta(...)` construction; `Meta.__call__` drives `Handler()`. Higher-order metaclasses can customize the first; they are not required here.
7. If construction returns an unrelated object that is not an instance of the requested class (or raises), normal initialization of that class does not follow.
8. CPython uses the cell to connect lexical `__class__`/zero-argument `super()` to the actual class. Dropping it can cause definition-time `RuntimeError`.
9. `__set_name__`, then the parent subclass hook, then the metaclass's post-`super().__new__` work and initializer, then decorators. Late-added descriptors need separate initialization.
10. A mapping can observe assignments before overwritten values are lost. Arbitrary code can still run during class creation, and not every mutation path is intercepted.
11. `N`, assuming the other bases and candidates are compatible.
12. No candidate is a nominal subtype of every required candidate. A common subtype may resolve selection but not MRO, layout or semantic incompatibilities.
13. A non-cooperative implementation may call `type.__new__` directly, omit `super`, consume another policy's keyword or return an unexpected object. Test both policies rather than merely checking selected type.
14. No. Abstractness and virtual subclass checks are limited interface mechanisms. Test signatures and actual behavior independently.
15. Declaration checking observes the class structure; dispatch deals with actual inputs, returned values and exceptions. A shape does not prove behavior.
16. No. A detached mapping proxy protects mapping membership only, not referenced classes or handler behavior; concurrency needs its own policy.
17. When body-time assignment history or pre-construction semantics are essential and a simpler data representation cannot meet the requirement. Ordinary registration is clearer at an explicit composition root.
18. No. Compare equivalent feature sets and representative workloads, repeated timing samples, memory and real service metrics on the supported runtime matrix. A microbenchmark is only scoped evidence.

## 18. Mastery verification, AI-assisted coding and curriculum handoff

### Completion evidence

- [ ] Complete prerequisite diagnostic and record remediation.
- [ ] Draw both type and inheritance relationships and trace the full class lifecycle from memory.
- [ ] Predict and execute all demos in fresh processes; explain one deliberate exception in each of selection, construction and invocation phases.
- [ ] Implement and test the guided lab independently, including its additional negative cases.
- [ ] Complete E01–E05 without AI on the first attempt; keep code, tests, failures, corrections and actual commands.
- [ ] Explain the difference between ordinary class MRO, metaclass MRO, abstractness and behavioral correctness.
- [ ] Provide a design ADR justifying explicit registration or a genuinely necessary metaclass.
- [ ] Record actual runtime/version/build, OS, dependency status, test logs and timing sample limits; mark untested environments unverified.
- [ ] Show that a deliberately faulty implementation fails an unchanged meaningful test suite and restore it.
- [ ] Defend the code and modify it without AI; no unsafe import, execution or introspection of untrusted objects.

**Proposed mastery gate:** at least 15/18 correct conceptual answers plus all applicable practical acceptance criteria, a successful independent modification and no unresolved correctness or safety blocker. This is a lesson-level learning threshold, not a substitute for the stage's official completion policy. If the official template or completion policy differs, apply the approved requirement. Do not claim mastery solely because the guided tests pass.

### AI-assisted coding verification

Attempt the class trace, conflict diagnosis and exercise code first without AI. If using AI later, ask for a code-review hypothesis, not an authoritative implementation. Inspect every changed line and classify the phase affected. Check for missing `super`, lost class cell, skipped arguments, overwritten namespace entries, fake compatibility claims and unjustified global registries. Ensure tests remain unchanged when injecting defects; add independently written holdout tests for bad signatures, duplicate registration and incorrect outputs. Do not accept AI-generated claims of test execution, measurements, source verification or version support without local evidence. Review the diff for test deletion, weakened assertions or broad exception swallowing. Use only synthetic data and never paste credentials, proprietary plugin source or private runtime state into external tools. Explain the final code without assistance.

Evidence record template (adapt to the approved shared standard when available): lesson ID; exact interpreter/version/build; OS/architecture; commands; input fixtures; expected vs actual results; test counts and failure reasons; raw timing samples and measurement limits; correction diff; remaining compatibility gaps; ADR; independent defence result. Keep learner-generated evidence separate from any author validation report.

### Next lesson

`../SC04-AST-Code-Generation-and-Safe-Declarative-Design/08-ast-and-code-generation-basics.md`

You now understand how Python class objects can be constructed and customized at runtime. The next lesson moves from live objects to structured representations of source code. It introduces AST inspection and controlled transformation rather than teaching arbitrary code execution. Continue only when you can independently explain this lesson's core lifecycle and engineering trade-offs.
