# 06 — `type()` and Dynamic Class Creation

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C07-Advanced Python Language and Runtime Engineering/`  
**Module:** `26-Metaprogramming-and-Dynamic-Python/`  
**Subcategory:** `SC03-Dynamic-Class-Creation-and-Metaclasses/`  
**Lesson:** 26.06 — Specialist  
**Schedule:** Category 17/44; module 06/16  
**Teaching runtime:** CPython 3.13, standard library only  
**Suggested study time:** 3–5 hours plus independent practice and prerequisite remediation.

## 1. Purpose and learning outcomes

A class definition is not merely a template printed in source code. When Python executes a class definition, it constructs a class object. The object can be assigned to a variable, passed to a function, stored in a dictionary, inherited from, or called to construct instances. This makes it possible to create classes in response to trusted configuration without writing a separate class statement for every variation.

Consider a data-processing library supporting two synthetic record schemas: one with a record identifier and score, and another with an identifier and label. A framework might require a separate class object per schema because it associates metadata or handlers with type identity. In that case dynamic class creation may help. But if all the program needs is to select the required fields from a record, one configured dataclass is usually enough. This lesson teaches both the mechanism and the engineering decision.

After completion, you should independently be able to:

- Explain the relationship between an instance, its class, the class's bases, and its metaclass.
- Use one-argument `type()` to inspect a concrete runtime type and distinguish it from `isinstance()` and `issubclass()`.
- Construct classes with the three-argument form of `type()` using names, base tuples and explicit namespaces.
- Generate trusted class attributes and methods, explain descriptor binding, and predict the MRO.
- Trace class construction separately from instance construction, including descriptor and subclass hooks.
- Explain why `type()` does not reproduce every operation of a class statement, and use `types.new_class()` when namespace preparation or special base resolution matters.
- Inspect generated classes, identify metadata and identity problems, diagnose incompatible bases, and understand importability and serialization limitations.
- Implement a constant schema descriptor and a dataclass alternative, test both with the same behavioral expectations, and justify the simpler design when distinct class identity is unnecessary.
- Evaluate type creation costs, retention, security boundaries, static typing limitations and reproducibility.

**Scope boundary:** Module 13 owns the full data model, descriptors and MRO. Lessons 26.04 and 26.05 own class decorators, class factories and subclass registration. Here we apply those prerequisites to programmatic type construction. Lesson 26.07 owns detailed custom metaclass implementation and conflict resolution. Lessons 26.08–11 own AST, code generation, dynamic execution security, DSLs and explicit registries. Module 27 owns interpreter internals and allocation mechanisms. We will not build a general-purpose dynamic model library or execute generated source strings.

## 2. Prerequisites and entry diagnostic

Complete these tasks without AI before reading the corresponding answers in the final assessment.

| Owner | Required capability | Diagnostic task |
|---|---|---|
| 02, 10 | Object identity and class/instance attributes | Explain why two instances of one class are not the same object. Explain why two separately defined classes with the same name are not the same class. |
| 04 | First-class functions and closures | Write a function that returns another function capturing a number. Explain late binding in a loop. |
| 11 | Type annotations and interface contracts | Explain why `type[Base]` does not validate an object at runtime. |
| 13 | Construction, descriptors, MRO | Predict how an ordinary function becomes a bound method. Draw a diamond hierarchy and identify lookup order. |
| 26.01–02 | Introspection and dynamic attributes | Use `vars(C)` and `inspect.getattr_static()` on a trusted class; explain why they differ from ordinary attribute access. |
| 26.04–05 | Factories, class decorators, hooks | Explain why a factory may return a class instead of an instance; predict when `__set_name__` and `__init_subclass__` execute. |
| 09, 17, 20, 24 | Testing, security and compatibility | Write a negative test, distinguish expected versus observed evidence, and record the interpreter version. |
| 16, 21, 23 | Architectural decisions, benchmarking, review | Explain why a dictionary of ordinary functions may be simpler than a generated class per operation. |

Remediate any failed diagnostic in its owner module. In particular, if `super()` is unclear, revisit Module 13 before the MRO experiments. If a namespace seems like an object rather than a mapping of names to references, revisit Module 04. The intended starting point is completion of the prior curriculum, not prior metaclass knowledge.

## 3. Environment and reproducible learning workflow

Use an isolated local workspace and a trusted Python 3.13 installation. No GPU, cloud service, package installation, credentials, privileged access, or third-party dependency is required. The examples are designed for Linux, Windows and macOS, but execution on one operating system does not establish compatibility on another.

```bash
python --version
python -c "import sys, platform, sysconfig; print(sys.implementation.name, platform.python_version(), platform.system(), platform.machine(), sysconfig.get_config_var('Py_GIL_DISABLED'))"
```

Use `py -3.13` instead of `python` if that is the selected interpreter on Windows. Avoid filenames such as `types.py`, `inspect.py`, `pickle.py`, `dataclasses.py`, `typing.py` or `unittest.py`, which could shadow standard-library modules. Each demo is a separate script. Save the two guided lab files together in a scratch folder. Run with assertions enabled (no `-O`) and warnings as errors, for example:

```bash
python -W error a_identity.py
python -W error schema_lab.py
python -W error -m unittest -v test_schema_lab
```

Assertions in demos check predictions; production validation in the lab uses explicit exceptions. Predict → type the code yourself → execute → explain → change one variable → add a negative test → record results. Do not treat the printed examples or answer guide as evidence that you completed a task.

Use synthetic inputs, no more than 100 dynamically created classes in a single timed sample, 16 permitted record keys, 8 schema fields, and a 15-second timeout per script where supported by your runner. Stop if unexpected exceptions, runaway output or excessive resource consumption occur. Do not run dynamically supplied code, import modules chosen by a caller, inspect confidential object state, or deserialize outside pickle data. The only pickle demo uses bytes produced locally in the same process; a process timeout is not a sandbox. Clean up scratch files and release retained class references when finished.

## 4. Classes as objects: the mental model

### 4.1 Four distinct relationships

A **class** is a runtime object representing a type. An **instance** is an object created according to that type's construction protocol. A **base class** participates in inheritance and method resolution. A **metaclass** is the class of a class object. For a normal user-defined class the metaclass is `type`. These are distinct relationships, not levels of inheritance in one chain.

```text
r ── type(r) ──────────> Record
                         │  ├─ __bases__ ──> (object,)
                         │  └─ __mro__ ────> (Record, object)
                         └─ type(Record) ──> type
                                               └─ type(type) ──> type
```

The arrow from `r` to `Record` expresses an instance-of relationship. The base-class arrow is an inheritance relationship. `type` is itself a class object; its own type is `type`. This does not mean `Record` inherits from `type`. In the ordinary hierarchy `object` is the ultimate base and `type` is a subclass of `object`.

A class object also contains or references metadata, a namespace, bases and methods. Do not interpret the diagram as a physical CPython memory layout. That is a later runtime topic.

### 4.2 The single-argument form

`type(obj)` returns the concrete type object of `obj`, not a string and not a new class. `isinstance(obj, T)` checks an instance relationship that generally includes inheritance, while `issubclass(C, T)` checks a class relationship. ABCs and custom metaclasses can customize the latter two checks, so they are not equivalent to exact type identity. For the ordinary classes below no custom instance checks are involved.

**Demo A — `a_identity.py` (standalone).** Predict each assertion and the type of each name before running.

```python
class Record:
    pass

class Event(Record):
    pass

r = Event()
assert type(r) is Event
assert type(r) is not Record
assert isinstance(r, Record)
assert issubclass(Event, Record)
assert type(Event) is type
assert type(type) is type
assert type(object) is type
assert issubclass(type, object)
assert Event.__bases__ == (Record,)
assert Event.__mro__ == (Event, Record, object)
print(" -> ".join(cls.__name__ for cls in Event.__mro__))
print(type(r).__name__, isinstance(r, Record))
```

Expected: `Event -> Record -> object`, followed by `Event True`. `type(r) is Event` compares type object identity. `type(r).__name__` is useful for human-readable diagnostics but it is not a globally unique identifier, a security classification or a versioned schema key. If you intentionally require an exact built-in type (such as rejecting `bool` where an exact `int` is required), `type(value) is int` is a valid narrow boundary policy. In ordinary polymorphic code prefer the documented interface or `isinstance()`.

### 4.3 The three-argument form

Conceptual signature: `type(name, bases, namespace, /, **kwargs)`. It returns a newly constructed class in ordinary use. The first three arguments are positional; additional keywords go into the class-creation mechanism. A class object is returned, not an instance. Compare it with a statement:

```text
class Doubler:             type("Doubler", (), {"double": double})
    def double(self, x):               |            |              |
        return x * 2                  name         bases       namespace
```

The analogy is behavioral, not a promise of complete equivalence. A function placed in the namespace is an already created object, with its own lexical context and metadata. The ordinary class statement also performs base resolution, metaclass namespace preparation, class-body execution and compiler-generated bookkeeping. We will demonstrate the differences.

| Argument | Meaning | Typical failure / caveat |
|---|---|---|
| `name` | Display name of the new class | Use a trusted string; names need not be valid Python identifiers in general, but your design can restrict them. A name is not an import binding. |
| `bases` | Tuple of base classes, in precedence order | Empty tuple supplies `object`; invalid bases, incompatible MRO or layouts can fail. |
| `namespace` | Dictionary of initial class attributes | `type()` expects a dictionary, not an arbitrary mapping. Values are references to objects, not executable source text. |
| `**kwargs` | Class creation keywords | Ordinary `type` can forward subclass configuration; an unconsumed keyword may raise `TypeError`. Do not pass arbitrary external options. |

**Demo B — `b_construction.py`.** Build the two ordinary implementations and compare behavior and identity.

```python
class Ordinary:
    kind = "numeric"

    def double(self, x):
        return x * 2


def double(self, x):
    return x * 2


Generated = type("Generated", (), {
    "__module__": __name__,
    "kind": "numeric",
    "double": double,
})
assert Generated.__bases__ == (object,)
assert type(Generated) is type
assert Generated().double(4) == Ordinary().double(4) == 8
assert Generated is not Ordinary
assert not isinstance(Generated(), Ordinary)
assert Generated.double is double
print(Generated.__name__, Generated.kind, Generated().double(4))
```

Expected: `Generated numeric 8`. Python first evaluates the dictionary and function reference, then constructs the class, then binds the variable `Generated` to the returned object. Only `Generated()` creates an instance. Method access occurs later. Nothing here parses a dynamically supplied Python expression. `type()` constructs a class using objects already available in memory; it is not a substitute for `eval()` or `exec()`.

## 5. Class namespaces, class identity and metadata

### 5.1 Namespace ownership and copying

A namespace is a mapping from names to objects. A class dictionary is not an instance dictionary. Attributes placed in the class namespace may be shared by all instances; instance attributes generally belong to individual instances. `vars(C)` exposes a read-only mapping proxy over the class's dictionary, not an independently mutable dictionary. For ordinary `type` creation the supplied namespace is copied into the class's own dictionary, but contained objects are not deep-copied. Later assignment to the input dictionary is therefore different from mutating a shared value.

**Demo C — `c_namespaces.py`.** Use a local synthetic mutable value and trace aliases.

```python
from types import MappingProxyType

source = {"count": 1, "tags": []}
Generated = type("Generated", (), source)
source["count"] = 2
source["tags"].append("shared")
a, b = Generated(), Generated()
assert Generated.count == 1
assert a.tags is b.tags is source["tags"]
a.count = 9
assert b.count == 1 and a.count == 9
assert isinstance(vars(Generated), MappingProxyType)
proxy = vars(Generated)
Generated.count = 3
assert proxy["count"] == 3
try:
    proxy["count"] = 4
except TypeError:
    print("class namespace proxy rejects direct item assignment")
else:
    raise AssertionError("expected a read-only mapping proxy")
print(Generated.count, a.count, b.count, b.tags)
```

Expected: the rejection message, then `3 9 3 ['shared']`. `source['count']` changed the original mapping, not the class. The list reference stayed shared. `a.count` shadows the class attribute for that instance. The live proxy reflects a later class attribute assignment. Read-only does not mean deeply immutable. In application code, prefer immutable shared configuration (`tuple`, `frozenset`, frozen dataclass where appropriate), and initialize mutable instance state per object.

### 5.2 Name, qualified name, module and variable binding

`__name__` is the class display name; `__qualname__` is its qualified name, which usually describes a nested definition path for normal statements; `__module__` identifies its nominal defining module. Assigning a class to a variable neither rewrites its identity nor necessarily establishes its advertised module/name path. Set meaningful metadata intentionally in trusted factories. Do not fake provenance by assigning a module name you do not own.

**Demo D — `d_identity_metadata.py`.** Same display name, different types.

```python
First = type("Schema", (), {"__module__": __name__, "version": 1})
Second = type("Schema", (), {"__module__": __name__, "version": 1})
Alias = First
assert First.__name__ == Second.__name__ == "Schema"
assert First.__qualname__ == Second.__qualname__ == "Schema"
assert First is not Second
assert Alias is First
assert not isinstance(First(), Second)
lookup = {First: "first", Second: "second"}
assert len(lookup) == 2
print(First.__name__, Second.__name__, First is Second, len(lookup))
```

Expected: `Schema Schema False 2`. A newly constructed ordinary class has a new identity even when its name and attributes match another. Type-keyed caches distinguish those objects; a string-keyed registry might accidentally collide. A custom metaclass can change equality or construction behavior; the example concerns normal `type` classes. Never persist `id(C)` as a stable identifier across processes or object lifetimes. Use a deliberate schema identifier and version instead.

### 5.3 Inheritance versus attribute copying

A generated subclass inherits through its MRO. Copying `vars(Base)` into a namespace is not equivalent to deriving from `Base`. It can copy descriptors bound to the wrong owner, special attributes, and mutable objects. Use `(Base,)` when substitutability is intended. Copy only intentional data fields if constructing a separate namespace. Never copy an arbitrary instance dictionary into a class dictionary.

## 6. Dynamic methods and binding

### 6.1 Functions in namespaces

An ordinary function stored on a class acts as a non-data descriptor. Access through an instance supplies the receiver (`self`); accessing the function on the class does not supply an instance. The bound method exposes `__self__` and `__func__`. There is no magic in the spelling `self`; it is the first parameter by convention. A function placed on an instance directly is different: it is not bound merely because it is an attribute of that instance.

**Demo E — `e_binding.py`.** Compare all three calling conventions.

```python
import inspect


def scale(self, x):
    return self.factor * x


def class_factor(cls):
    return cls.factor


def twice(x):
    return x * 2


Scaler = type("Scaler", (), {
    "factor": 3,
    "scale": scale,
    "class_factor": classmethod(class_factor),
    "twice": staticmethod(twice),
})
s = Scaler()
assert s.scale.__self__ is s
assert s.scale.__func__ is scale
assert Scaler.scale(s, 4) == s.scale(4) == 12
assert Scaler.class_factor() == s.class_factor() == 3
assert Scaler.twice(4) == s.twice(4) == 8
assert str(inspect.signature(Scaler.scale)) == "(self, x)"
assert str(inspect.signature(s.scale)) == "(x)"
s.local = scale
assert s.local is scale
try:
    s.local(4)
except TypeError:
    print("function assigned to an instance is not automatically bound")
else:
    raise AssertionError("missing receiver was not detected")
print(inspect.signature(Scaler.scale), inspect.signature(s.scale))
```

Expected: the receiver warning and `(self, x) (x)`. Do not solve the last failure by adding arbitrary `self` injection at every call site. If a callable is intended to be a method, attach the function to the class at construction, or use ordinary class syntax. Use `staticmethod()` for operations not requiring a receiver, `classmethod()` for operations receiving the class. Preserve expected interfaces and avoid surprising signature changes.

### 6.2 Closures and late binding

A method may capture trusted configuration in a closure, but a loop variable is not frozen at function definition. A function factory creates a separate lexical binding for each result. Prefer reading `self.factor` when that configuration genuinely belongs to the class/instance; prefer a configured instance when no type-level variation is needed.

**Demo F — `f_closures.py`.** Predict why the first two classes behave identically.

```python
def broken():
    classes = []
    for factor in (2, 3):
        classes.append(type("Multiplier", (), {
            "apply": lambda self, x: factor * x,
        }))
    return classes


def make_apply(factor):
    def apply(self, x):
        return factor * x
    return apply


bad_a, bad_b = broken()
assert [bad_a().apply(4), bad_b().apply(4)] == [12, 12]
A, B = [type("Multiplier", (), {"apply": make_apply(n)})
        for n in (2, 3)]
assert [A().apply(4), B().apply(4)] == [8, 12]
print("late binding:", bad_a().apply(4), bad_b().apply(4))
print("independent closures:", A().apply(4), B().apply(4))
```

Expected: `late binding: 12 12` and `independent closures: 8 12`. The error is in lexical binding, not in the dynamic class mechanism. Changing class names cannot fix captured state. Avoid closures that retain large training datasets or clients for the lifetime of a generated type. Inspect small trusted functions if necessary, not arbitrary live closure values or confidential configuration.

## 7. Base classes, MRO and class-construction failures

### 7.1 Dynamic inheritance

The base tuple expresses a real inheritance relationship. Its order matters. Python calculates a method resolution order that preserves local precedence and monotonicity for ordinary classes. Module 13 owns the C3 algorithm; here focus on how a runtime choice changes resolution. The generated class has a consistent MRO or construction fails; Python does not simply choose an arbitrary order.

**Demo G — `g_mro.py`.** Trace cooperative `super()` with normal methods on fixed trusted base classes, then force an incompatible ordering.

```python
class Root:
    def describe(self):
        return ["root"]


class Left(Root):
    def describe(self):
        return ["left"] + super().describe()


class Right(Root):
    def describe(self):
        return ["right"] + super().describe()


LR = type("LR", (Left, Right), {})
RL = type("RL", (Right, Left), {})
assert LR().describe() == ["left", "right", "root"]
assert RL().describe() == ["right", "left", "root"]
assert LR.__mro__ == (LR, Left, Right, Root, object)
assert issubclass(LR, Root)
try:
    type("Impossible", (LR, RL), {})
except TypeError:
    print("inconsistent MRO rejected")
else:
    raise AssertionError("expected inconsistent MRO")
print([cls.__name__ for cls in LR.__mro__], LR().describe())
```

Expected: rejection followed by `['LR', 'Left', 'Right', 'Root', 'object'] ['left', 'right', 'root']`. The `super()` in `Left.describe` starts after `Left` in the actual receiver's MRO, so `Right.describe` runs next for an `LR` instance. In the impossible combination, `LR` requires Left before Right while `RL` requires Right before Left. These constraints conflict. Neither repeated inheritance nor adding `object` manually resolves that contradiction.

Other reasons class creation may fail: duplicated bases, unsuitable non-class objects, incompatible extension layouts, classes not allowed as bases, conflicting metaclasses, a descriptor's failing name hook, or a subclass configuration error. Diagnose the original exception and its traceback; do not catch all exceptions and silently fall back to `object`. Choosing simpler composition instead of incompatible inheritance often preserves clearer contracts.

### 7.2 Why an external function does not acquire zero-argument `super()`

The compiler provides a class-context closure for ordinary methods that refer to `__class__` or zero-argument `super()`. Attaching a previously defined standalone function to a class does not give it that context. In CPython the `__classcell__` entry is passed during class construction when needed; a compatible custom metaclass must preserve it (next lesson).

**Demo H — `h_super_context.py`.** Reproduce a common misconception and use ordinary syntax as the fix.

```python
class Base:
    def label(self):
        return "base"


def external_label(self):
    return super().label() + ":generated"


Broken = type("Broken", (Base,), {"label": external_label})
try:
    Broken().label()
except RuntimeError:
    print("no implicit class context for the external function")
else:
    raise AssertionError("expected missing __class__ cell")


def make_class():
    class Fixed(Base):
        def label(self):
            return super().label() + ":generated"
    return Fixed


Fixed = make_class()
assert Fixed().label() == "base:generated"
print(Fixed().label())
```

Expected: the missing-context explanation and `base:generated`. The failing method is attached successfully; the error arises when it executes. Do not invent an artificial `__classcell__` to fix an ordinary application. A regular class statement inside a factory preserves compiler-generated class context and is easier to read. Calling a specific base implementation explicitly is sometimes intentional, but it bypasses cooperative MRO dispatch and is not a universal repair.

## 8. Class-creation hooks and the full construction lifecycle

### 8.1 Compare definition, construction and invocation

For normal class definitions that use standard `type` construction (a custom metaclass may change behavior), the useful conceptual order is:

```text
class statement
  evaluate decorator expressions (if present) and header expressions
  resolve non-type bases when applicable
  select metaclass
  prepare namespace
  execute class body (defines methods, metadata, class-context cells)
  invoke selected metaclass with name, bases, namespace and keywords
    ordinary type.__new__:
      create/initialize class and inheritance information
      notify attributes with __set_name__
      call parent's __init_subclass__ via MRO
    metaclass initialization as applicable
  apply class decorators (inside out)
  bind resulting object to class name

three-argument type()
  caller prepares name, tuple, dict, keywords
  invoke type constructor (ordinary class creation hooks still occur)
  return resulting class object; caller decides how to bind it

later: C(...)
  ordinary metaclass call protocol -> instance creation/initialization
```

This is a semantic lifecycle, not an instruction-level trace. Direct `type()` does select a compatible metaclass in normal class construction; it does not call a class header's namespace-preparation mechanism before receiving your already prepared dictionary. It does not compile a class body or automatically apply decorators. A name hook is not restricted to objects implementing `__get__`; any attribute object with an appropriate `__set_name__` hook participates in normal construction.

**Demo I — `i_hooks.py`.** Observe name notification, subclass initialization, and instance initialization as separate events.

```python
import inspect

events = []

class Constant:
    def __init__(self, value):
        self.value = value

    def __set_name__(self, owner, name):
        self.name = name
        events.append(("set_name", owner.__name__, name))

    def __get__(self, instance, owner=None):
        return self.value


class Base:
    def __init_subclass__(cls, *, tag, **kwargs):
        super().__init_subclass__(**kwargs)
        raw = inspect.getattr_static(cls, "field")
        assert raw.name == "field"
        cls.tag = tag
        events.append(("subclass", cls.__name__, tag))

    def __init__(self):
        events.append(("instance", type(self).__name__))


Generated = type("Generated", (Base,), {"field": Constant(5)}, tag="demo")
assert events == [("set_name", "Generated", "field"),
                  ("subclass", "Generated", "demo")]
assert Generated.tag == "demo"
obj = Generated()
assert obj.field == 5
assert events[-1] == ("instance", "Generated")
late = Constant(9)
Generated.late = late
assert not hasattr(late, "name")
late.__set_name__(Generated, "late")
assert late.name == "late" and obj.late == 9
print(events)
```

Expected event order: `set_name` for `field`, `subclass`, `instance`, then the manually triggered `set_name` for `late`. The class-level descriptor already knows its name when the parent hook runs. The `tag` keyword is consumed by the hook and not passed to instances. Adding an attribute after class construction does not replay class creation or automatically call its name hook. If late attachment is unavoidable, explicitly manage initialization and errors before publication. Prefer building the correct namespace at construction.

### 8.2 Partial failure and publication

Creating a class can execute trusted Python code: descriptors, subclass hooks and metaclass code. A hook might update a registry and a later step might fail. The resulting name may never be bound, yet earlier side effects may remain. The previous lesson showed this risk in automatic registration and imports. Treat construction as a potentially failing operation, not as a transaction. Keep hooks local and simple; build a candidate at startup, verify it, and only then publish an explicit registry entry. Do not retry blindly when creation fails or assume all effects were rolled back.

## 9. `types.new_class()` and class-statement semantics

### 9.1 API and decision rule

`types.new_class(name, bases=(), kwds=None, exec_body=None)` creates a class using the appropriate metaclass and class namespace. `name` is a string; `bases` is an ordered tuple (may contain special base objects supporting MRO-entry resolution); `kwds` contains class header keywords, including `metaclass` if needed. `exec_body` is a trusted callback accepting the prepared namespace and populating it in place. Its return value is not used as the class. It need not return anything. A callback is executable Python, not data. Exceptions in base resolution, preparation, callback execution or class creation propagate.

Use ordinary class statements by default. Use `type()` for a small precomputed dictionary and ordinary fixed bases. Use `types.new_class()` if you specifically need standard metaclass selection, namespace preparation and dynamic base resolution. It still does not compile a class suite, apply class decorators automatically, establish an import binding, or manufacture a function's class-context closure. For that reason its behavior is not identical to executing the text of a class statement.

**Demo J — `j_new_class.py`.** First use the standard namespace; then observe a minimal preparation hook. The metaclass below exists only to demonstrate the difference, not as a recommended application design.

```python
import types


def fill(ns):
    ns["__module__"] = __name__
    ns["kind"] = "fixed"


Other = types.new_class("Other", (), {}, fill)
assert Other.kind == "fixed"


class Prepared(type):
    @classmethod
    def __prepare__(mcls, name, bases, **kwargs):
        return {"prepared": name}


class Parent(metaclass=Prepared):
    pass


class Written(Parent):
    pass


Direct = type("Direct", (Parent,), {})
ViaHelper = types.new_class("ViaHelper", (Parent,), exec_body=fill)
assert type(Direct) is type(ViaHelper) is Prepared
assert Written.prepared == "Written"
assert "prepared" not in vars(Direct)
assert Direct.prepared == "Parent"  # inherited, not prepared for Direct
assert vars(ViaHelper)["prepared"] == "ViaHelper"
assert ViaHelper.kind == "fixed"
print(Written.prepared, Direct.prepared, ViaHelper.prepared)
```

Expected: `Written Parent ViaHelper`. A direct `type()` call can still select the metaclass inherited from `Parent`. However the namespace already existed when it was called, so the preparation hook did not seed it. Checking ordinary attribute access alone could hide the difference because `Direct.prepared` inherits the value from its base. `vars(Direct)` reveals its own namespace. In a real framework, a prepared namespace may have additional semantics; do not assume a plain dictionary is sufficient.

### 9.2 Special base resolution and original bases

A non-type object in the base list may implement `__mro_entries__(bases)` to return replacement base classes. The standard class statement performs this resolution. Direct `type()` does not do so. `types.resolve_bases()` implements the resolution helper, and `types.new_class()` uses it. `types.get_original_bases()` (3.12+) helps recover the originally declared bases when applicable. For ordinary classes it falls back to actual bases when no original bases metadata exists. Parameterized generics provide a useful standard example: `list[int]` is not itself an ordinary concrete subclass of `list`.

**Demo K — `k_original_bases.py`.** No custom executable external base object is needed.

```python
import types

base_alias = list[int]
class Written(list[int]):
    pass


ViaHelper = types.new_class("ViaHelper", (base_alias,))
assert Written.__bases__ == ViaHelper.__bases__ == (list,)
assert types.get_original_bases(ViaHelper) == (base_alias,)
assert types.resolve_bases((base_alias,)) == (list,)
assert ViaHelper([1, 2]) == [1, 2]
ViaHelper(["text"])  # no runtime validation of the type argument
try:
    type("Direct", (base_alias,), {})
except TypeError:
    print("direct type() does not resolve this base alias")
else:
    raise AssertionError("expected MRO entry resolution failure")
print(ViaHelper.__bases__, types.get_original_bases(ViaHelper))
```

Expected: rejection and `(<class 'list'>,) (list[int],)`. Generic metadata does not enforce element types. The helper can run code defined on the base objects; use only trusted bases. This also means that a caller-controlled list of arbitrary base objects is not safe simply because `types.new_class` is a standard-library API. Do not attempt to resolve strings into imports or arbitrary classes. Fixed mappings are more auditable.

### 9.3 Choosing a compatible metaclass

For ordinary class creation, the selected metaclass must be compatible with the metaclasses of all bases (when the candidate is itself a type). Unrelated metaclasses can make a combined class impossible without a compatible derived metaclass and a justified integration design. Inspect `type(Base)` for each trusted base and their relationships first. Merely using `types.new_class()` cannot resolve incompatible framework contracts. The next lesson owns implementation of metaclasses, custom `__call__`, `__new__`, `__init__` and detailed conflict repair. Do not solve a simple data-model configuration problem by creating a new metaclass.

## 10. Introspection, typing, importability and serialization

### 10.1 Diagnostic inventory

For a locally authored class inspect its exact type, name, qualified name, module, bases, MRO and selected keys of `vars(C)`. Use `inspect.signature()` for trusted callables and `inspect.getattr_static()` for raw descriptor inspection. `dir()` is only a discovery aid. Source inspection may fail for a generated class even when its constituent functions have ordinary source definitions. A dynamically generated class might be associated with source only via its factory; document that origin instead of fabricating a source location. Ordinary access can invoke descriptor or metaclass logic. No introspection operation is a general sandbox.

Typing: annotate a factory returning a subclass of a known base as `type[Base]`. This enables tooling to understand common base methods without proving extra dynamically supplied attributes exist. When you need a runtime contract, validate input and behavior explicitly. Avoid casting arbitrary generated attributes to satisfy the type checker. A `Protocol` can express common methods on a configured instance; a nominal base is useful if the downstream consumer requires inheritance. Distinguish type-shaped contracts from runtime validation.

### 10.2 Pickling by import-addressable identity

Standard pickle normally represents classes by module and qualified name, not a complete serialized class definition. The receiver must be able to locate the same logical named type; instance state must also be picklable. A local factory class or class with an unbound display name can fail serialization. A class bound in the current `__main__` module can pass a local round trip without being reconstructible in a spawned worker. A generated class can be made import-addressable by a deliberate deterministic module-level definition/binding; simply setting `__module__` does not do that. Recreating a class under an existing name can break old references.

**Demo L — `l_pickle.py`.** Trusted fixed data only, entirely in memory in a single process. Never use this as a pattern for untrusted pickle deserialization.

```python
import pickle

Stable = type("Stable", (), {"__module__": __name__})
item = Stable()
item.count = 7
restored = pickle.loads(pickle.dumps(item))
assert type(restored) is Stable and restored.count == 7


def factory():
    return type("UnboundSchema", (), {"__module__": __name__})


Unbound = factory()
try:
    pickle.dumps(Unbound())
except pickle.PicklingError:
    print("advertised class name is not bound in this module")
else:
    raise AssertionError("expected serialization failure")
print("same-process round trip:", restored.count)
```

Expected: unbound class rejection and `same-process round trip: 7` on the teaching interpreter. This test is not a cross-process, version or package compatibility guarantee. A spawned worker imports a module and needs a valid binding; a forked worker may inherit a snapshot of memory, which is not equivalent to portable serialization. For durable schemas, send validated versioned data (such as JSON) and reconstruct ordinary configuration at the receiver rather than shipping executable object graphs. Do not deserialize untrusted pickle bytes even if a generated class appears harmless. Module 15 owns serialization security, Module 19 owns process start behavior, and Module 22 owns packaging compatibility.

## 11. Guided engineering lab — trusted constant schema descriptor versus dataclass

### 11.1 Problem and constraints

**Difficulty:** Intermediate–advanced within a specialist lesson. **Purpose:** Compare dynamic class construction to a simple configured object with identical record-projection behavior. **Prerequisites:** Sections 4–10 and prior tests, typing, descriptors and dataclasses. **Environment:** same standard-library CPython 3.13 workspace as Section 3; no external input channels. This is a local teaching specimen, not a deployable schema framework.

A hypothetical preprocessing service has two trusted schemas, `score` and `label`. Each has a bounded tuple of field names. A type-oriented framework wants a class with a read-only-on-instances descriptor named `field_names`; an ordinary pipeline only needs an object with a method `project(record)`. Implement both, compare with common tests, and choose the ordinary dataclass for the pipeline. Do not add automatic registration, metaclasses, source generation, arbitrary attribute writes or a new DSL.

**Contract:** Only trusted code constructs schema configurations. `schema_id` is a fixed public selector for the dynamic path (`score`/`label`); `fields` is a tuple of 1–8 distinct lowercase ASCII identifiers matching `[a-z][a-z0-9_]{0,15}`. The fixed schema list uses `record_id`, `score`, `label`. Data-plane input is an exact dictionary with at most 16 exact string keys following the same naming rule. Values must be exact integers in a bounded signed range or strings of at most 64 code points; Boolean values, floats, subclasses and nested structures are rejected. These limits are deliberately chosen for an accessible synthetic exercise, not a universal production schema policy.

`project(record)` returns a **new** dict containing only the required fields in schema order; extra valid fields are allowed and dropped. All input entries are validated before projection. Missing fields, invalid types or invalid sizes raise `SchemaError`; input is unchanged. Empty records fail for these nonempty schemas. The method does not validate semantic meanings of `score` or `label` beyond the primitive value contract; real systems need domain-specific constraints. The descriptor returns an immutable tuple on class and instance access; ordinary instance assignment/deletion raises `AttributeError`. It is not immutable against trusted class mutation or descriptor internals. Treat the class as published read-only by convention. A frozen dataclass similarly prevents ordinary field assignment, not hostile code execution or all possible mutation.

**Architecture:**

```text
trusted startup code                        data-plane input
  fixed schema specifications                      |
             |                                      v
             +--> validate config --> type(...) --> generated instance
             |                       descriptor          |
             +--> configured dataclass ------------------+
                                                         v
                                             shared project_fields()
                                             validate -> select -> new dict
```

The dynamic construction path has a deliberately fixed namespace, fixed base and approved configuration mapping; callers do not choose Python names, descriptors, modules or methods. Call `build_schema_type()` only during startup/lab setup. Even valid repeated calls create distinct classes; no cache is needed here. Production systems should construct at most the bounded known set once, publish explicitly, and reuse. The function alone cannot enforce a global lifetime quota. The dataclass accepts trusted configuration values, not arbitrary executable schema definitions. External user requests must not invoke either factory with unvalidated object graphs.

### 11.2 Decompose before coding

1. Define the shared validation and projection contract independently from dynamic classes.
2. Build the immutable configuration alternative first (`ConfiguredSchema`).
3. Implement the descriptor, record its assigned name, and check raw versus resolved access.
4. Create a generated subclass of a fixed base with the descriptor in its initial namespace; return the class, not its instance.
5. Use both implementations with identical synthetic records. Assert type identity separately from behavioral equivalence.
6. Test valid input, boundary values, malformed config, missing fields, rejected mutation, unexpected schema selector and independence of generated classes.
7. Compare startup complexity, typing, serialization and test burden. Select one design in a short ADR.

**File — `schema_lab.py`.** Complete guided reference implementation. Type it yourself and trace each branch before running. The test file below is separate.

```python
from dataclasses import dataclass
import re
from types import MappingProxyType


class SchemaError(ValueError):
    """Invalid synthetic configuration or record."""


MAX_FIELDS = 8
MAX_RECORD_KEYS = 16
MAX_TEXT = 64
MIN_INT = -1_000_000
MAX_INT = 1_000_000
FIELD = re.compile(r"[a-z][a-z0-9_]{0,15}")
SCHEMAS = MappingProxyType({
    "score": ("ScoreSchema", ("record_id", "score")),
    "label": ("LabelSchema", ("record_id", "label")),
})


def valid_field(value: object) -> bool:
    return (type(value) is str and 1 <= len(value) <= 16
            and FIELD.fullmatch(value) is not None)


def validate_fields(fields: tuple[str, ...]) -> None:
    if type(fields) is not tuple or not 1 <= len(fields) <= MAX_FIELDS:
        raise SchemaError("invalid schema field count or container")
    if any(not valid_field(name) for name in fields):
        raise SchemaError("invalid field name")
    if len(set(fields)) != len(fields):
        raise SchemaError("duplicate schema field")


def valid_value(value: object) -> bool:
    if type(value) is int:
        return MIN_INT <= value <= MAX_INT
    if type(value) is str:
        return len(value) <= MAX_TEXT
    return False


def project_fields(fields: tuple[str, ...],
                   record: dict[str, int | str]) -> dict[str, int | str]:
    if type(record) is not dict or len(record) > MAX_RECORD_KEYS:
        raise SchemaError("invalid record container or size")
    for key, value in record.items():
        if not valid_field(key) or not valid_value(value):
            raise SchemaError("invalid record entry")
    if any(name not in record for name in fields):
        raise SchemaError("missing required field")
    return {name: record[name] for name in fields}


@dataclass(frozen=True)
class ConfiguredSchema:
    field_names: tuple[str, ...]

    def __post_init__(self) -> None:
        validate_fields(self.field_names)

    def project(self, record: dict[str, int | str]) -> dict[str, int | str]:
        return project_fields(self.field_names, record)


class ConstantFields:
    def __init__(self, fields: tuple[str, ...]) -> None:
        validate_fields(fields)
        self._fields = fields
        self._name = None

    def __set_name__(self, owner: type, name: str) -> None:
        if self._name is not None:
            raise SchemaError("descriptor cannot be attached twice")
        self._name = name

    def __get__(self, instance: object, owner: type | None = None) -> tuple[str, ...]:
        if self._name is None:
            raise RuntimeError("descriptor was not initialized")
        return self._fields

    def __set__(self, instance: object, value: object) -> None:
        raise AttributeError("schema fields are read-only on instances")

    def __delete__(self, instance: object) -> None:
        raise AttributeError("schema fields cannot be deleted on instances")


class SchemaBase:
    field_names: tuple[str, ...]

    def project(self, record: dict[str, int | str]) -> dict[str, int | str]:
        return project_fields(self.field_names, record)


def build_schema_type(schema_id: str) -> type[SchemaBase]:
    if type(schema_id) is not str or len(schema_id) > 16 or schema_id not in SCHEMAS:
        raise SchemaError("unknown schema identifier")
    name, fields = SCHEMAS[schema_id]
    return type(name, (SchemaBase,), {
        "__module__": __name__,
        "__doc__": "Generated from an approved local schema specification.",
        "field_names": ConstantFields(fields),
    })


def configured_schema(schema_id: str) -> ConfiguredSchema:
    if type(schema_id) is not str or len(schema_id) > 16 or schema_id not in SCHEMAS:
        raise SchemaError("unknown schema identifier")
    return ConfiguredSchema(SCHEMAS[schema_id][1])


def main() -> None:
    import inspect

    Score = build_schema_type("score")
    dynamic = Score()
    configured = configured_schema("score")
    record = {"score": 85, "record_id": "r1", "label": "demo"}
    print("generated:", Score.__name__, Score.field_names)
    print("descriptor:", type(inspect.getattr_static(Score, "field_names")).__name__)
    print("dynamic:", dynamic.project(record))
    print("configured:", configured.project(record))


if __name__ == "__main__":
    main()
```

### 11.3 Walkthrough, invariants and failure analysis

Start with `configured_schema('score')`: validation selects an approved tuple, and the dataclass runs `__post_init__`. Its instance has the configured tuple. The generated path selects the same tuple, constructs a new `ConstantFields`, and places it in the namespace of a new `SchemaBase` subclass. Normal construction calls `__set_name__`. The returned `Score` is a class; `Score()` creates an ordinary instance. The base `project()` method reads `self.field_names`, so the data descriptor supplies the tuple. The configured object's method reads its own stored tuple instead. Both call exactly the same projection function.

Trace the sample record: check exact dict and bounded number of keys; inspect each key/value against the primitive contract; check `record_id` and `score` both exist; allocate a new dictionary in schema order. No mutation of input. Both paths return `{'record_id': 'r1', 'score': 85}`. The output values are immutable primitive objects. Tests deliberately verify extra valid fields are dropped rather than relying on insertion order of the input. The descriptor metadata is not a record field. Do not access record data through `getattr` or store it in class attributes.

Invariants: the generated class is a subclass of `SchemaBase`; its descriptor is created separately per construction; field names are validated nonempty distinct tuples; instance-level assignment cannot replace the descriptor value through ordinary access; both paths share the same record semantics; rejected input cannot mutate the original dictionary. `project_fields` is an internal helper with the precondition that `fields` was validated and remains unchanged. Trusted code may mutate a class and invalidate that assumption; the design excludes such mutation after publication. This lab is not a defense against malicious Python objects running inside the process. Input is an exact built-in dict and entries are inspected, but a live object graph may already have executed code before reaching this boundary. Real services must validate bytes/size/schema at an earlier transport boundary and prevent concurrent mutation of records (e.g. ownership or immutable snapshots).

The factory does not bind the generated name at module scope. Do not assume `Score` returned by this function is pickle-compatible. The dataclass is an ordinary named module-level class; prefer versioned data for cross-process contracts regardless of local picklability. The `SchemaBase` annotation states the intended contract; it does not enforce that arbitrary subclasses provide a valid `field_names` value. Direct instantiation of `SchemaBase` is not part of the public exercise. Static type checkers may not infer exact generated attributes, and no external type checker is required for this lab.

### 11.4 Automated verification

**File — `test_schema_lab.py`.** Run this separate file from the same folder as `schema_lab.py`. The test suite must remain unchanged while repairing implementation defects. It asserts public behavior and independent failure conditions, not merely that two implementations agree (they share a helper and could both be wrong).

```python
import inspect
import unittest
from dataclasses import FrozenInstanceError

from schema_lab import (ConfiguredSchema, ConstantFields, SchemaBase, SchemaError,
                        build_schema_type, configured_schema)


class SchemaTests(unittest.TestCase):
    def implementations(self, schema_id="score"):
        return (build_schema_type(schema_id)(), configured_schema(schema_id))

    def test_projection_order_and_extra_fields(self):
        record = {"score": 85, "label": "ignored", "record_id": "r1"}
        for schema in self.implementations():
            with self.subTest(schema=type(schema).__name__):
                out = schema.project(record)
                self.assertEqual(out, {"record_id": "r1", "score": 85})
                self.assertEqual(tuple(out), ("record_id", "score"))
                self.assertIsNot(out, record)
        self.assertEqual(record, {"score": 85, "label": "ignored", "record_id": "r1"})

    def test_label_schema(self):
        for schema in self.implementations("label"):
            self.assertEqual(schema.project({"record_id": 1, "label": "a"}),
                             {"record_id": 1, "label": "a"})

    def test_identity_and_base(self):
        A, B = build_schema_type("score"), build_schema_type("score")
        self.assertEqual(A.__name__, B.__name__)
        self.assertIsNot(A, B)
        self.assertTrue(issubclass(A, SchemaBase))
        self.assertNotIsInstance(A(), B)
        self.assertIsNot(vars(A)["field_names"], vars(B)["field_names"])

    def test_raw_descriptor_and_binding(self):
        C = build_schema_type("score")
        raw = inspect.getattr_static(C, "field_names")
        self.assertIsInstance(raw, ConstantFields)
        self.assertEqual(C.field_names, ("record_id", "score"))
        self.assertEqual(C().field_names, C.field_names)
        self.assertEqual(str(inspect.signature(C().project)),
                         str(inspect.signature(configured_schema("score").project)))

    def test_descriptor_rejects_assignment_and_deletion(self):
        obj = build_schema_type("score")()
        with self.assertRaises(AttributeError):
            obj.field_names = ("wrong",)
        with self.assertRaises(AttributeError):
            del obj.field_names
        self.assertEqual(obj.field_names, ("record_id", "score"))

    def test_configured_rejects_assignment(self):
        obj = configured_schema("score")
        with self.assertRaises(FrozenInstanceError):
            obj.field_names = ("wrong",)

    def test_unknown_and_non_string_selector(self):
        for factory in (build_schema_type, configured_schema):
            for bad in ("unknown", "__class__", "x" * 17, None, 1, []):
                with self.subTest(bad=bad), self.assertRaises(SchemaError):
                    factory(bad)

    def test_bad_field_definitions(self):
        for fields in ((), ("x", "x"), ("bad-name",), ("__private",),
                       ("a" * 17,), ["record_id"], (1,), tuple(f"f{i}" for i in range(9))):
            for factory in (ConfiguredSchema, ConstantFields):
                with self.subTest(fields=fields), self.assertRaises(SchemaError):
                    factory(fields)

    def test_field_count_boundary(self):
        fields = tuple(f"f{i}" for i in range(8))
        self.assertEqual(ConfiguredSchema(fields).field_names, fields)
        self.assertIsInstance(ConstantFields(fields), ConstantFields)

    def test_missing_field_no_mutation(self):
        record = {"record_id": "r1"}
        for schema in self.implementations():
            with self.assertRaises(SchemaError):
                schema.project(record)
        self.assertEqual(record, {"record_id": "r1"})

    def test_value_boundaries(self):
        for schema in self.implementations():
            for value in (-1_000_000, 1_000_000, "x" * 64, ""):
                with self.subTest(value=value):
                    self.assertEqual(schema.project({"record_id": 1, "score": value}),
                                     {"record_id": 1, "score": value})

    def test_invalid_values_and_extra_field_validation(self):
        class IntChild(int):
            pass
        for schema in self.implementations():
            for value in (True, False, IntChild(1), -1_000_001, 1_000_001,
                          "x" * 65, 1.0, [], None):
                with self.subTest(value=value), self.assertRaises(SchemaError):
                    schema.project({"record_id": 1, "score": value})
            with self.assertRaises(SchemaError):
                schema.project({"record_id": 1, "score": 2, "extra": []})

    def test_record_key_count_boundary(self):
        record = {"record_id": 1, "score": 2}
        record.update({f"f{i}": i for i in range(14)})
        for schema in self.implementations():
            self.assertEqual(schema.project(record), {"record_id": 1, "score": 2})
            with self.assertRaises(SchemaError):
                schema.project(record | {"extra": 1})
        self.assertEqual(len(record), 16)

    def test_invalid_record_container_and_keys(self):
        class DictChild(dict):
            pass
        for schema in self.implementations():
            for bad in ([], None, {}, DictChild(record_id=1, score=2),
                        {"record_id": 1, "score": 2, "bad-name": 1},
                        {"record_id": 1, "score": 2, 4: 1}):
                with self.subTest(bad=bad), self.assertRaises(SchemaError):
                    schema.project(bad)

    def test_descriptor_uninitialized_and_reused(self):
        raw = ConstantFields(("record_id",))
        with self.assertRaises(RuntimeError):
            raw.__get__(None)
        A = type("A", (), {"field_names": raw})
        with self.assertRaises(SchemaError):
            raw.__set_name__(A, "other")
        self.assertEqual(A.field_names, ("record_id",))


if __name__ == "__main__":
    unittest.main()
```

**Expected:** 15 named test methods pass; subtests exercise multiple input rows. An observed pass must be recorded from your own run. The lab can be run from the scratch folder without installation. If an error occurs, use the traceback, preserve the failing test and investigate the relevant helper rather than changing the oracle. Run the entire suite after any repair.

### 11.5 Guided changes and acceptance criteria

Without AI, create a temporary faulty copy of the implementation, leaving the tests unchanged. First replace exact integer checking in `valid_value` with `isinstance(value, int)`; predict which tests must fail. Restore it. Then remove duplicate-field rejection; predict which configuration test fails. Restore it. Finally remove the upper bound on text length; confirm the negative value test detects that change. Restore the original and rerun. This is controlled mutation testing, not a requirement to intentionally break production code. Record the commands, failing tests and final clean pass. If a defect survives, add an independent test based on the original contract, not on the modified implementation.

For an additional independent check, write a held-out test before making a change: pass a valid `label` record with reversed input key order and an extra valid key; assert exact output order, values and unchanged input. Add a case where an invalid key is present even though all required keys are valid. Do not delete or mock away the shared projection helper.

Deliver: both files, test log with environment, one before/after mutation result, an independent held-out test, a diagram of reference ownership, and a short architecture decision record. The ADR must state requirement, alternatives, choice, consequences, and the trigger for reconsideration. Accept when both implementations satisfy the stated contract, rejected operations preserve state, the independent test passes, no untrusted execution exists, and you can explain why two equal display names still represent different types. Select the configured dataclass for ordinary record processing unless a documented consumer actually requires a distinct type identity.

## 12. Independent programming exercises

Complete the exercises in order without copying the guided solution. They all use the environment, safety constraints and commands in Section 3; each script must be self-contained, use trusted fixed Python definitions, and run with warnings as errors and assertions enabled. Use the standard library and `unittest`; no external packages or service access. Save scripts and tests in a disposable workspace, not the curriculum directory. Record environment, commands, predictions, observed output, failure reproduction and repair. Stop at the stated resource limits. The tests specified below describe acceptance criteria, not a full solution; design additional tests independently. Use the hints only after attempting a solution.

### E01 — Generate two temperature conversion types

**Difficulty:** Foundation–intermediate. **Related sections:** 4–6. **Purpose:** Construct classes with ordinary methods and prove distinct identities. **Prerequisite:** functions, type identity, class attributes.

**Problem:** A local teaching application expects a class object for each of two fixed temperature conversions (Celsius to Fahrenheit; Fahrenheit to Celsius). Implement a factory `make_converter(mode)` returning a class with a method `convert(self, value)`. Use only two trusted modes, `c_to_f` and `f_to_c`. Choose the base and methods internally; reject other selectors with `ValueError`. For this exercise accept exact finite `int`/`float` inputs with absolute value at most 1000; reject Boolean inputs, non-finite floats and out-of-range values. Do not choose method names from arbitrary input. Return numeric results; compare floating-point values with `math.isclose` and an explicit tolerance. Do not store per-record data on the class.

**Decomposition:** Define the numerical functions first; map approved selectors to them; wrap or attach the selected method in the namespace; inspect the class and then instantiate. Compare with an ordinary `convert(mode, value)` function and explain why the factory adds value only when a consumer needs a class object.

**Acceptance tests:** 0°C → 32°F; 100°C → 212°F; 32°F → 0°C; −40 in either direction → −40; boundary ±1000 accepted; 1001, `True`, NaN, infinity and unknown selector rejected. Two separate calls for the same mode return distinct class objects unless you explicitly design a documented cache (do not add one in this task). Inspect the bound method and demonstrate correct `self` binding. No more than four generated classes per test case.

**Hints:** (1) Separate calculation from construction. (2) Make the method receive `self` even if it does not use it. (3) Use a dictionary containing trusted function objects, not expressions. **Evidence:** independent implementation, tests, identity diagram and one-paragraph design decision. **Mastery:** explain exactly when the conversion happens versus when the type is constructed.

### E02 — Diagnose shared class state and late-bound closures

**Difficulty:** Intermediate. **Related sections:** 5–6. **Purpose:** Separate shared state, instance state and closure state. **Prerequisite:** aliases, mutability and lexical scopes.

**Problem:** A factory creates two synthetic threshold types for thresholds 3 and 7. In a deliberately flawed first implementation, methods defined in a loop capture its final variable, and an `events` list stored in the namespace is shared by all instances of a type. First reproduce both defects with assertions; then fix them. Define `accepts(self, n)` for exact integers within −100 to 100 (reject unsupported inputs with `ValueError`), returning whether `n >= threshold`. Define `record(self, n)` appending only valid values to an instance-owned list of at most 8 entries; reject the ninth with `ValueError` and preserve state. Construct at most two corrected types and two instances of each.

**Acceptance tests:** threshold 3 accepts 5 while threshold 7 rejects 5; equal boundaries accepted; 2 rejected by threshold 3; `True` and 101 rejected; one instance's event does not appear in another; repeated invalid input does not change list length; the ninth valid event is rejected. Show a before/after reference diagram and the original failing assertion. Check that different classes have the intended thresholds and the corrected `record` signature binds normally.

**Hints:** (1) Inspect `vars(C)` versus `vars(instance)`. (2) A separate function-factory call creates a new captured binding. (3) Initialize mutable state in `__init__`, not in the class dictionary. **Evidence:** original reproduction, repaired implementation, regression tests and explanation. **Mastery:** independently distinguish aliasing from late binding and class identity.

### E03 — Select a safe inheritance combination and trace MRO

**Difficulty:** Intermediate–advanced. **Related sections:** 7–9. **Purpose:** Reason about fixed bases, cooperative calls and incompatible order. **Prerequisite:** Module 13 MRO and `super()`.

**Problem:** Define `Root.describe()` returning `['root']`; define two fixed mixins `Normalize` and `Audit`, each prepending its own label and calling `super().describe()`. A trusted factory supports exactly `normalize_first` and `audit_first`, returning a dynamically constructed subclass with the respective order. For an unknown selector raise `ValueError`. Do not import or resolve a name chosen by input. The generated class itself does not override `describe()`. Produce one ordinary class statement for comparison.

**Acceptance tests:** `['normalize', 'audit', 'root']` and `['audit', 'normalize', 'root']` respectively; `Root` is reached once; both generated classes inherit `Root`; unknown selector rejected; combining the two classes as bases causes `TypeError`. Inspect their `__bases__`, `__mro__`, and bound methods. Replace one mixin's cooperative call with a deliberately explicit root call and demonstrate the behavioral regression, then restore it. Never change the expected order simply to make the test pass.

**Hints:** (1) A tuple of fixed base classes is a value. (2) `super()` searches after the class where the method was defined. (3) Conflicting precedence cannot be fixed by increasing recursion depth. **Evidence:** MRO diagrams, tests, original error class, restored regression suite. **Mastery:** explain why composition might avoid the ordering problem when the operations are just sequential pipeline steps.

### E04 — Compare direct construction and `types.new_class()`

**Difficulty:** Advanced. **Related sections:** 8–10. **Purpose:** Investigate namespace preparation, base resolution and metadata without implementing a production metaclass. **Prerequisite:** descriptor lifecycle and generic type awareness.

**Problem:** Use a locally defined preparation hook like Demo J, but make it insert a trusted version marker. Build one class with ordinary syntax, one with direct `type()`, and one using `types.new_class()` and a callback. Set the callback's `__module__` metadata deliberately and insert a name-aware descriptor. Observe where the marker is an own attribute versus inherited. In a separate experiment, construct a subclass of `list[str]` using normal syntax and `types.new_class()`, then attempt the direct `type()` form. Do not use arbitrary external base objects.

**Acceptance tests:** preparation marker present in own namespace for written/helper classes, absent for direct class; descriptor name initialized in helper class; class identity and base metadata correct; `types.get_original_bases()` records the parameterized base; direct `type()` rejects that base; the resulting list subclass still accepts a non-string element (annotation does not enforce data). Use exception type checks, not version-specific message matching. Limit each experiment to three generated classes. Explain why `new_class` does not automatically supply class decorators or a lexical class cell to external functions.

**Hints:** (1) Compare `vars(C)` with `C.attribute`. (2) The callback fills the namespace, rather than returning the type. (3) Separate original bases from actual bases. **Evidence:** two small programs, predicted and actual traces, tests, and a comparison table. **Mastery:** describe the full lifecycle without claiming exact equivalence among the construction mechanisms.

### E05 — Replace generated schema types with explicit configuration

**Difficulty:** Advanced. **Related sections:** 10–11, 13–16. **Purpose:** Evaluate maintainability, runtime validation and portability. **Prerequisite:** complete the guided lab independently and pass its tests.

**Problem:** Implement an additional synthetic schema with fields `record_id`, `status`, `attempt`. First create an ordinary configured schema using the lab contract. Separately construct a new generated type from a trusted fixed schema specification, with a descriptor and the same projection semantics. Keep these as independent scratch implementations rather than changing the supplied reference files. Use versioned JSON containing only schema ID and ordered field names for a portable representation; do not serialize Python class objects for this task. Decode only locally generated text (maximum 512 characters); validate exact allowed keys, schema version (exact int 1), and expected field sequence from a fixed allowlist before constructing configuration. JSON arrays must be converted to a tuple only after validation. Reject malformed JSON, duplicate object keys (use `object_pairs_hook` with rejection), wrong version, unexpected keys, invalid fields and oversized input. No executable strings, arbitrary imports or user-defined methods.

**Acceptance tests:** correct projection including ordered keys; extra valid fields dropped; missing field rejected; Boolean and oversized value rejected; two dynamic class constructions distinct; configured instances of the same class independently configured; JSON round-trip reproduces only the intended configuration; all malformed inputs above rejected without mutating existing state. Add a held-out test before repair, then introduce a faulty decoder that accepts the wrong version, prove the test fails, restore, and rerun. Keep at most four schema configurations and no more than 20 generated types in the full exercise. Report unsupported inputs with a documented error rather than silently falling back.

**Hints:** (1) Make the data contract independent of the class. (2) JSON decoding is not validation. (3) A stable versioned ID is not the same as `__name__`. **Evidence:** tests, local JSON fixture, ADR with comparison of ordinary function, dataclass, class factory, `type()` and `types.new_class()`, and a short reproducibility record. **Mastery:** recommend the simplest design given the actual consumer requirement. Do not add metaclasses, plugin auto-discovery or code generation to an ordinary configuration task.

## 13. Systematic debugging and code review

Dynamic types make it easy to confuse the source of a behavior with the location where it becomes observable. A namespace can be constructed in one module, a class created in another, and a descriptor invoked much later during a request. A useful debugging process reconstructs the exact sequence instead of assuming the final type name is sufficient.

1. Reproduce with a tiny local fixture and capture the interpreter, operating system, build, input category and exception type. Separate class-creation errors from instance-creation and method-call errors.
2. Inspect the trusted base tuple and namespace keys **before** construction; do not print all values. Check that generated names and methods are fixed by trusted configuration. Use a small local construction call in a fresh process.
3. If construction succeeds, inspect `type(C)`, `C.__bases__`, `C.__mro__`, `C.__module__`, `C.__qualname__` and selected own attributes. Compare expected type identity with actual type object references, not just strings.
4. Inspect a problematic attribute statically to distinguish descriptor from resolved value. Check method signature and the receiver of a bound method. Determine whether initialization hooks were called; avoid replaying hooks just to diagnose them.
5. Check closure binding and mutable reference ownership. If a method failed at runtime, reproduce the call with the smallest instance and a fixed input. Do not dump closure contents or full object state from production.
6. Add a regression test for the original contract, fix the smallest issue, run the full suite, and document the architectural consequence. Prefer removing unnecessary dynamic behavior over adding more dynamic patches.

| Symptom | Likely cause | Investigation and repair |
|---|---|---|
| Class names match but `isinstance` is false | Independently generated types or replacement class | Compare identities and bases; construct once at startup if identity matters. |
| `type()` raises `TypeError` during creation | Wrong base container, MRO, metaclass, base alias or keyword | Check the three argument types, actual bases and original traceback; use helper only for documented base/preparation semantics. |
| `RuntimeError` involving `super()` during invocation | External function lacks lexical class context | Use a normal class definition inside a factory. |
| Descriptor field name missing | Descriptor attached after construction, or hook bypassed | Inspect raw object and lifecycle; initialize during construction. |
| Own marker missing but attribute access succeeds | Inherited value masks missing preparation | Compare `vars(C)` and resolved attribute. |
| One instance changes another instance's data | Shared mutable class value | Move per-instance state into constructor; add independence test. |
| Generated functions all return the last loop value | Late-bound closure | Create separate lexical bindings; assert different outputs. |
| Serialization fails or type changes across process | Missing import binding, duplicated types, incompatible worker code | Use stable data contracts and test actual process environments. |
| Memory grows with repeated requests | Unbounded generated class creation or strong references in caches | Measure class count and retained memory; move construction to bounded startup or use ordinary configuration. |
| Type annotation accepted, invalid record still passes | Metadata mistaken for validation | Add explicit validation and independent negative tests. |

A reviewer should require the author to identify which consumer needs a distinct type, explain the lifecycle and trust boundary, preserve regression tests, and compare the simpler solution. Reject a solution that uses metaclasses solely to avoid two lines of ordinary initialization. Review generated code for arbitrary imports, unsafe attribute names, mutable defaults, non-cooperative inheritance, duplicate publication and resource growth. If the dynamic code does not survive an independent explanation, reduce the abstraction until it is understandable.

## 14. Performance, memory and engineering trade-offs

### 14.1 Cost model

A class is a real runtime object. Ordinary type construction must process names, base relationships and namespace contents, create metadata, and run any required hooks. These costs occur at class creation, not necessarily on every method call. They can vary with the number and arrangement of bases, the inheritance graph, number of namespace entries, descriptors, metaclass behavior and interpreter implementation. There is no universal constant-time class-creation guarantee: a single hook can perform arbitrary work. Do not infer the full cost solely from the count of Python statements.

For the lab projection, let `r` be the number of record entries and `f` the number of required fields. With bounded key/value lengths and ordinary expected hash-table behavior, validation and selection are O(r + f) time and O(f) extra output space; schema validation uses a temporary set of at most `f` elements. This is a useful model, not a worst-case dictionary or interpreter guarantee. A dynamic type does not improve that algorithm. Creating one class per request adds work unrelated to the projection. If a service supports `k` distinct trusted schema types, a startup-only construction plan holds up to `k` generated classes (in addition to the ordinary program classes). A per-request strategy could create `n` types for `n` requests, even if there are only two unique configurations. For 1,000 requests across two approved schemas, that's 1,000 creation events versus at most two, or 500 times as many creation events; it does **not** establish a 500× runtime or memory improvement.

A class can remain live through instances, subclass references, registry entries, captured references or ordinary Python name bindings. Some relationships may be weak; do not assume every subclass list retains classes forever. Deleting one name does not establish that a class has been collected. Avoid unbounded class-keyed caches, and document ownership, lifecycle and invalidation. Dynamic classes are not inherently memory leaks. Module 21 owns full profiling and Module 27 owns implementation-specific allocation. `sys.getsizeof()` is shallow, not process RSS or retained graph size.

### 14.2 A bounded local measurement

**Demo M — `m_timing.py`.** Measure only construction costs for three variants. Not a production benchmark. Each repetition creates 100 objects and releases the resulting list immediately after the timed call; class cycles may survive until collection. Perform collection before each sample; keep GC enabled during each sample (use `perf_counter`, not `timeit` default GC behavior). No per-request execution, no native dependencies or OS performance tuning.

```python
from dataclasses import dataclass
import gc
from statistics import median
from time import perf_counter
from types import new_class


@dataclass(frozen=True)
class Config:
    fields: tuple[str, ...]


def fill(ns):
    ns["fields"] = ("record_id",)


factories = {
    "configured instance": lambda: Config(("record_id",)),
    "direct class": lambda: type("Generated", (), {"fields": ("record_id",)}),
    "helper class": lambda: new_class("Generated", (), exec_body=fill),
}

# Warm up each construction path with a small fixed workload.
for factory in factories.values():
    for _ in range(10):
        factory()

for label, factory in factories.items():
    samples = []
    for _ in range(5):
        gc.collect()
        start = perf_counter()
        batch = [factory() for _ in range(100)]
        elapsed = perf_counter() - start
        assert len(batch) == 100
        samples.append(elapsed * 1_000_000 / len(batch))
        del batch
    print(label, "us/object samples:", [round(x, 3) for x in samples],
          "median:", round(median(samples), 3))
gc.collect()
```

Expected shape: three rows, each with five measured microseconds-per-construction values and a median. Your actual results depend on environment; no fixed latency is asserted. The operation being measured includes loop/list overhead and construction, and not full cleanup, record projection or end-to-end work. A configured instance and a class object have different capabilities, so the comparison is relevant only when a configured instance actually meets the requirement. To compare equivalent end-to-end designs, separately benchmark startup and repeated projection on already constructed instances, using identical inputs, multiple runs, representative workloads and memory measurements. Do not use the numbers to claim a production SLA or speedup on another platform. Report raw samples, interpreter version, GC policy and workload; do not select only the fastest repetition.

### 14.3 Architecture decision matrix

| Requirement | Default choice | Trade-off / reconsideration trigger |
|---|---|---|
| Same behavior, different field lists | Ordinary dataclass or mapping | Simple, serializable data representation; validate runtime inputs. |
| Select one of several algorithms | Explicit dictionary of trusted callables | No new type needed; clear keys and tests. |
| Create instances with different settings | Ordinary instance factory | One class, many configurations; stable identity. |
| Distinct type required with normal method syntax and `super()` | Factory containing a class statement | Lexical class context preserved; repeated creation still yields distinct classes. |
| Distinct type and runtime namespace assembled from known objects | `type()` | Requires metadata, lifecycle, identity and typing decisions. |
| Distinct type plus special bases or prepared namespace | `types.new_class()` | Additional preparation hooks may execute code; use only documented trusted behavior. |
| Framework-wide class construction policy not expressible otherwise | Consider a metaclass in 26.07 | Higher complexity, conflict and debugging burden; justify with ADR and tests. |

Choose the least complex approach satisfying the actual contract. Use a class factory because a class object is required, not because dynamic programming is considered more advanced. Treat the static API surface, tests, documentation, upgrade policy and ability to inspect a failure as design constraints. Reassess if a new consumer genuinely depends on nominal identity or special class metadata.

## 15. Version compatibility, implementation boundaries and safe execution

### 15.1 Version-aware feature map

| Feature | Availability / scope | Verification requirement |
|---|---|---|
| One-/three-argument `type()` and ordinary function binding | Established Python 3 language behavior | Check documented semantics; run examples on supported targets. |
| `types.new_class`, `types.prepare_class` | Python 3.3+ | Test callback and prepared namespace on actual runtime. |
| `__set_name__`, `__init_subclass__`, keyword support in ordinary `type` construction | Python 3.6+ | Verify hook order and errors on actual interpreter. |
| `types.resolve_bases` and `__mro_entries__` | Python 3.7+ | Test original vs resolved base behavior. |
| Standard `dataclasses` | Python 3.7+ | Test runtime validation and frozen behavior. |
| Built-in generic syntax in expressions, such as `list[int]`, `type[Base]` | Python 3.9+ | Test actual source and library usage. |
| Union type notation in annotations, `int | str` | Python 3.10+ | Test on supported interpreter, not just parser. |
| `types.get_original_bases` | Python 3.12+ | Use actual API; older runtimes need documented alternate path. |
| All supplied demo/lab files | Instructional target 3.13 | Other versions, builds and OS rows need independent execution before support is claimed. |

The lesson assumes the previously established Module 24 runtime policy. The source uses Python 3.13 as its teaching baseline; individual features are older, but minimum feature availability is not a declaration of application support. Use the current maintained patch of your chosen release from a trusted source. Do not infer cross-version correctness from a syntax check alone. Test each supported OS and interpreter configuration with the same contracts. Record optional free-threaded or alternative interpreter builds separately if relevant to an application; this lesson makes no claim that generated classes or concurrent publication are verified on those builds. The lab is startup-only and single-threaded. No JIT or native extension behavior is required.

### 15.2 What is language-level, what is implementation-specific?

- Documented class construction and inheritance, descriptor behavior, normal namespace preparation, and ordinary `type()`/`types.new_class()` APIs are the basis of portable reasoning within supported Python versions.
- CPython 3.13's implementation provides a concrete example: its ordinary type-construction path copies the supplied dictionary, prepares type metadata and dispatch machinery, completes type readiness, then invokes attribute name hooks and the parent subclass hook. These implementation operations are not a specification of object memory layout or a stable C-level calling sequence across releases.
- The installed CPython standard-library `types.new_class` implementation resolves bases, prepares the namespace, runs the supplied callback, records original bases when resolution changed them, and calls the selected metaclass. Other implementations must satisfy the documented public behavior, not necessarily use these exact internal functions.
- The compiler-provided `__classcell__` transport is specifically described for CPython. Do not attempt to manually construct interpreter cells as a general portable solution.
- Local outputs (including exception messages, pickle behavior for a specimen and benchmark results) are evidence for the actual executed runtime, not universal performance, portability or compatibility guarantees.

### 15.3 Security and reliability boundaries

A class namespace is a collection of objects with executable behavior. Class construction may invoke descriptor hooks, metaclasses, subclass hooks and special base resolution. Even inspecting or binding an attribute can execute code. A fixed base allowlist and generated namespace reduce accidental misuse, but do not sandbox hostile code. Do not accept untrusted callables, bases, module paths, classes, descriptors, namespace dictionaries or arbitrary executable expressions. Map validated external data to trusted predefined operations, not to arbitrary Python attributes or imports. Do not use `eval()`/`exec()` to build classes from user-provided strings. Later lessons discuss why dynamic execution is dangerous and how explicit registries and declarative APIs avoid that risk.

Separate trusted startup configuration from data-plane processing; apply size limits before constructing objects; reject invalid schema IDs; bound creation count and class lifetime; publish a fully verified candidate rather than partially registered classes. Keep private data out of `__repr__`, metadata, closure cells and diagnostic dumps. Avoid logging full records or environment variables. The lab's primitive validation is deliberately small and is not an authentication, authorization, isolation or comprehensive input-security system. If an application loads plugins, use provenance checks and explicit policy at the appropriate boundary, not a dynamic class name as proof of trust.

Concurrency: initialize, verify and publish the approved set before starting workers. Shared classes and dictionaries are mutable unless protected by design; immutable field tuples do not make every operation safe. A lock around construction does not automatically make plugin methods safe. If online type creation is genuinely needed, require bounded caching, synchronization, failure/rollback policy, versioned consumers and actual concurrency tests. Do not depend on a particular GIL implementation as a synchronization guarantee. Module 19 owns concurrency design.

## 16. Real-world engineering applications

| Domain | Plausible use of dynamic types | Prefer instead when possible |
|---|---|---|
| Software/backend engineering | Framework that requires a distinct class per trusted interface schema | Explicit request/response dataclass and ordinary service functions |
| Data engineering | Startup generation of schema adapters for a type-oriented integration | Versioned schema definitions and configured validation/projection pipeline |
| ML engineering | Model framework accepting type-specific preprocessing adapters | A configured transformer instance and explicit fit/transform contract |
| MLOps / platform | Trusted registry of adapter classes attached to versioned model packages | Explicit startup registrations and stable artifact metadata |
| Generative AI | A framework that needs a class object for structured-response model definitions | Validated JSON schema or ordinary data model; no executable code from prompts |
| Agentic AI | Fixed trusted class adapter for a tool interface requiring nominal types | Explicit allowlisted tool registry and schema validation; model outputs are data, not Python code |
| AI infrastructure / distributed systems | Framework-specific type metadata per known worker adapter | Ordinary importable worker classes and serialized versioned configuration |
| DevOps / SRE | Local developer diagnostics for generated framework types | Targeted structured logs, stable identifiers, and no inspection of secrets |

These are architectural scenarios, not claims about any particular third-party library implementation or an invitation to use dynamic classes in every project. Evaluate actual library APIs and supported runtime/dependency constraints before adopting. A model name, tool name or schema suggested by an LLM is untrusted data. Do not turn it into a class namespace, base list or import path. The lesson applies to the stage-level plugin task execution engine and production Python application by improving interface reasoning, not by requiring their existing architecture to change. It also supports the data-quality transformation pipeline through the explicit schema alternative. Stage 2 owns algorithms and data structures; it does not require dynamic class generation for routine problem solving.

## 17. Independent knowledge assessment and answer guide

Attempt the questions closed-notes and without AI. For code-related questions, predict before running any experiment. Write a short explanation of why, not only the result. Suggested threshold: at least 15 of 18 correct, with all critical identity, lifecycle, security and architectural questions correct (Q1, Q3, Q8, Q10, Q14, Q16, Q18). Practical gates in Section 18 are mandatory even with a perfect score. The threshold is a proposed lesson-level standard, not a replacement for stage governance.

### Questions

1. Draw the relationship between an instance `x`, a normal class `C`, `object`, and `type`. Which links describe inheritance versus type identity?
2. If `B` inherits `A` and `x = B()`, compare `type(x) is A`, `isinstance(x, A)`, and `issubclass(B, A)`.
3. What does `type('X', (), {})` return? When is the instance created? Does this call interpret source text?
4. If two normal classes are separately constructed with identical names, bases and dictionaries, are they identical? What does aliasing one class object change?
5. If the dictionary used for creation has a list value and an integer value, what happens when its integer binding changes after construction versus when its list is mutated?
6. Why does `obj.method(4)` receive `self` for a function placed on the class, but not for an ordinary function assigned directly to the instance? How do `classmethod` and `staticmethod` differ?
7. Two generated methods capture a loop variable and both return the last value. Explain and propose a correction.
8. In standard `type` class construction, what is the order of `__set_name__`, `__init_subclass__` and a later instance constructor? Does attaching a descriptor afterwards call `__set_name__` automatically?
9. For a cooperative diamond with `Left`, `Right`, and `Root`, why does the base tuple order matter? What if two parents imply conflicting precedence?
10. Why may a direct `type()` call miss data inserted by `__prepare__`? Can `type()` still select a compatible metaclass? How can inherited attributes hide the issue?
11. Why does an external function using zero-argument `super()` fail after attachment to a class? What simple solution preserves lexical class context?
12. What does the callback passed to `types.new_class()` receive? Does it have to return a class?
13. Why can `types.new_class('X', (list[int],))` work while `type('X', (list[int],), {})` fails? Does the result validate elements as integers?
14. Why is `type(name, bases, namespace)` not safe merely because it receives no source string? Name three executable mechanisms and a safer input policy.
15. Does `__module__` plus `__name__` guarantee pickle compatibility? What additional identity and environment requirements exist?
16. Which design should a simple field-projection pipeline use if it does not need distinct class identities? Explain why a data descriptor and metaclass are unnecessary.
17. Why does measuring 100 constructions not establish end-to-end inference or data-pipeline latency? Give an appropriate follow-up experiment.
18. What must be independently verified before claiming generated class behavior on another interpreter version/OS or publishing the class for concurrent use?

### Answer guide — reveal only after independent attempt

1. `type(x) is C`, `type(C) is type`, `type(type) is type`; ordinary `C` ultimately inherits `object`, and `type` also inherits `object`. Instance-of and inheritance are different relationships.
2. False, true, true for ordinary classes. Exact type identity excludes subclasses; the other two checks recognize inheritance (and may be customized in other designs).
3. A class object inheriting `object`, with ordinary type metadata. Calling that object constructs an instance. It consumes existing objects rather than a source string.
4. No, they are separate class objects. An alias is a second reference to one object, not a new class. Names are not unique identities.
5. The copied namespace retains the old integer binding; the list is a shared reference and mutation is visible. The class mapping proxy is not a deep immutable snapshot.
6. The class-stored function is a descriptor and binds a receiver during attribute access. An instance-stored function is just a value in ordinary access. `classmethod` supplies the class; `staticmethod` supplies neither receiver automatically.
7. Closures reference a binding, not a snapshot at function creation. Use a function factory per iteration, or explicit configuration on instances/classes with correct ownership.
8. Name hooks run before the parent subclass hook during normal class creation. Instance initialization happens only later on instance construction. Late attachment needs deliberate initialization; it does not replay construction.
9. MRO preserves precedence; cooperative calls follow the receiver's MRO. Conflicting precedence may make construction fail with `TypeError` instead of an arbitrary choice.
10. The namespace was supplied already, so direct `type` does not run the preceding namespace-preparation step. It can still select a compatible metaclass. `C.marker` may be inherited; `vars(C)` tests own namespace.
11. The standalone function was not compiled with the lexical class context required by zero-argument `super()`. Use an ordinary class statement inside a factory instead of manufacturing cells.
12. It receives the prepared namespace and modifies it in place; its return value is not the class. The helper invokes the selected metaclass afterwards.
13. Base aliases are resolved through `__mro_entries__` by the class statement/helper, not direct `type`. The actual base is `list`; generic arguments do not automatically enforce values at runtime.
14. Descriptor name hooks, subclass hooks, metaclasses and special base-resolution hooks can execute code. Accept validated bounded data and choose only fixed trusted bases and namespace objects. No untrusted executable objects or dynamic source execution.
15. No. A stable, importable qualified binding must identify the class in the appropriate module, and state must be serializable. Test the actual receiver environment; a local `__main__` round trip is insufficient. Never unpickle untrusted data.
16. Use a configured ordinary dataclass or function with explicit field lists. A distinct type adds identity, metadata and lifecycle overhead without improving projection behavior. If a real consumer requires type identity, revisit the decision.
17. The sample measures a specific local construction workload, not request I/O, repeated method execution or memory costs. Compare equivalent configured and preconstructed designs on realistic inputs with startup and steady-state measurements separated.
18. Run actual syntax, API and behavioral tests on each supported runtime, record interpreter/build/OS and dependency evidence, test publication and shared-state contracts under intended concurrency, and report untested rows. Local testing is not universal support or proof of thread safety.

## 18. Mastery verification, evidence and curriculum handoff

### 18.1 Completion checklist

- [ ] Explain class/instance/base/metaclass relationships without AI or notes.
- [ ] Predict and run every standalone demonstration; record discrepancies and correct misunderstandings.
- [ ] Construct a class with `type()`, attach a method, prove correct binding and demonstrate a failing inheritance combination.
- [ ] Explain the differences between a class statement, direct `type()` and `types.new_class()`; show a preparation and base-resolution experiment.
- [ ] Explain the descriptor and subclass hook order; diagnose an external function using `super()`.
- [ ] Implement both guided lab designs independently and pass all baseline tests; add a genuinely independent holdout test.
- [ ] Detect at least one deliberately faulty implementation using unchanged tests; restore and rerun.
- [ ] Complete all five independent exercises with normal, boundary, invalid-input and failure cases.
- [ ] Produce an architecture decision record favoring explicit configuration for ordinary projection; document a realistic type-identity requirement that would justify generated types.
- [ ] Explain pickle limitations and avoid unsafe deserialization, arbitrary imports, unbounded class creation or dynamic source execution.
- [ ] Record timing evidence with workload and limits, not unsupported performance promises.
- [ ] Pass the closed-notes assessment and explain a failed test and its repair without AI.

A mandatory correctness, security or evidence failure blocks mastery even if the assessment score is high. Repeat the relevant exercise after remediation. Do not declare the full module or stage complete from this lesson.

### 18.2 Evidence record

Use the approved shared completion-evidence and ADR templates when available. Until then, record the following minimal fields rather than assuming the exact template content:

| Evidence field | Your recorded value |
|---|---|
| Lesson / source revision | 26.06 / actual revision identifier |
| Date and interpreter | exact version, implementation, executable used privately |
| OS, architecture, build | observed values, optional feature flags if relevant |
| Dependency inventory | standard library, or actual additional dependencies if separately approved |
| Commands | exact script and unittest commands |
| Predictions vs observations | outputs, exceptions and differences |
| Tests | pass/fail counts, named failures, unchanged test integrity |
| Independent evidence | holdout tests, mutation results, no-AI defense |
| Performance | raw samples, units, workload, limits |
| ADR | requirement, alternatives, selected design, consequences |
| Safety / cleanup | synthetic fixtures, bounded workload, scratch cleanup |
| Compatibility | verified target rows and blocked/unverified environments |

Do not fabricate terminal output or count a demonstration's assertion as proof of an unrelated application. A source reading is not an execution observation; an expected output is not an actual test log. A reviewed curriculum file is not evidence of your mastery. For source study, use Python 3.13's built-in `type` documentation, data model class creation, standard-library `types`, descriptor guide, dataclasses and pickle documentation. Record relevant version-specific details in your notes; the separate review record contains the technical source register.

### 18.3 AI-assisted coding verification

Use AI only after you can describe the target contract. Ask it to explain or review a small class factory, not to replace the independent exercises. Check whether it assumes `type()` performs namespace preparation, incorrectly adds arbitrary base resolution, inserts unsafe import/evaluation, repeats class construction per request, drops a descriptor initialization hook or ignores class identity. Independently run every test, review the diff, preserve original acceptance tests, add a holdout with a known oracle, and reproduce one failure without AI. Do not approve generated code just because an AI claims it is tested or typed. Do not allow an agent to change tests to make its implementation pass or introduce unknown packages. Reject unexpected changes to unrelated files.

### 18.4 Next topic

Next scheduled file: [07-metaclasses.md](07-metaclasses.md). It will extend class construction into metaclass selection, hooks, class policy, conflicts and alternatives. Proceed only after you can explain this lesson and meet its evidence requirements. The next lesson is not generated by this file. Continue the existing curriculum without renaming or reorganizing any path.
