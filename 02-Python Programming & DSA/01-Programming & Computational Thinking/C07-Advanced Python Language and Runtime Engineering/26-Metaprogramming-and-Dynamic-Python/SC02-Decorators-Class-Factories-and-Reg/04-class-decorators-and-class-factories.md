# 04 — Class Decorators and Class Factories

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C07-Advanced Python Language and Runtime Engineering/`  
**Module:** `26-Metaprogramming-and-Dynamic-Python/`  
**Subcategory:** `SC02-Decorators-Class-Factories-and-Registries/`  
**Lesson:** 26.04 — Specialist extension  
**Teaching runtime:** CPython 3.13; standard library only  
**Suggested study time:** 3–5 hours, excluding remediation. Progress on demonstrated competence rather than time spent.

## 1. Purpose and learning outcomes

Suppose a data-quality library needs validators with different upper bounds. An engineer could create one class per bound, generate those classes programmatically, or create multiple instances of one configurable class. All three can reject invalid records. They do not have the same effects on the type system, imports, serialization, memory, or debugging. This lesson teaches you to recognize those differences and choose a design based on requirements rather than novelty.

In [26.03](03-parametrized-and-class-based-decorators.md), you decorated functions with configurable wrappers, including callable objects as decorators. Here the object being decorated is a **class**, not a function. You will also construct class objects inside functions, configure their behavior, inspect the resulting identities and compare them with ordinary instance configuration.

After this lesson you should independently be able to:

- Explain classes as runtime values and distinguish a class decorator from a class-based function decorator.
- Trace decorator-expression evaluation, class-body execution, class construction, decorator application, name binding and instance construction.
- Implement class decorators that validate or add metadata and behavior without accidentally changing the class identity or public contract.
- Explain what can break when a decorator returns a replacement class, including inheritance and serialization.
- Construct a factory that returns a class, with validated configuration, isolated closures and predictable method behavior.
- Distinguish factories that return types from factories that return instances; compare both with ordinary constructors and composition.
- Explain class namespaces, descriptor initialization, method binding and inherited versus locally defined attributes when transforming classes.
- Inspect generated types using identity, MRO, qualified names, signatures and static attribute lookup; distinguish introspection from behavioral verification.
- Use `types.new_class()` in a narrow trusted example when bases must be selected at runtime, without writing a custom metaclass.
- Explain the limitations of static typing, pickling and distributed execution for dynamically defined classes.
- Implement and test bounded integer validators through both dynamic type creation and ordinary configuration, then justify the simpler design.

**Scope:** Module 10 owns OOP and dataclasses; 11 owns typing; 13 owns descriptors, MRO and object lifecycle; 16 owns general design patterns; 23 owns review. This lesson combines them for controlled class transformation. Lesson 26.05 owns subclass hooks and registration; 26.06 owns comprehensive `type()` and `types.new_class()` mechanics; 26.07 owns metaclasses. Do not write a registry, custom metaclass or general source generator to solve this lesson's problem.

## 2. Prerequisites and entry diagnostic

Complete these tasks without AI before continuing. If you cannot explain a prediction, revisit its owner module.

| Owner | Required concept | Entry task |
|---|---|---|
| 04 | First-class values, scope, closures | Return a function that captures an integer. Produce two different configurations. |
| 10 | Classes, instances, alternative constructors | Explain why calling `Widget(3)` differs from returning `Widget`. |
| 11 | Protocols, type annotations and runtime validation | Explain why annotating an argument `int` does not reject a string. |
| 12 and 26.03 | Decorator evaluation and application | Desugar `@outer @inner` on a function; explain when each runs. |
| 13 | Class attributes, descriptors, MRO, `super()` | Explain why `obj.method` binds a receiver but `Class.method` is accessed differently. |
| 16 | Factory, composition, explicit design | Compare a configured instance with a specialized subclass. |
| 09, 17 and 20 | Tests, boundary validation and trusted code | Design negative tests for an invalid bound and Boolean input. |
| 26.01–02 | Static inspection and attribute access | Inspect a property without calling its getter; distinguish `vars(cls)` and `vars(obj)`. |

**Diagnostic check:** a class is callable in the ordinary case, but calling it usually creates an instance; returning it does not. A closure captures bindings, so separate factory calls can capture different configuration. Decorators apply from the innermost to outermost. Functions in a class participate in descriptor binding. Type hints do not enforce values. `bool` is a subclass of `int`, so `isinstance(True, int)` is true; exact-type rejection may be needed when a contract specifically excludes booleans. A mapping returned by `vars(cls)` is not a writable class dictionary. Remediate any weak area before attempting the lab.

## 3. Environment and learning workflow

Use a trusted CPython 3.13 installation in a local disposable directory. No packages, remote services, GPU, native builds or paid APIs are necessary. Select the actual interpreter on your system (for example `python` in your activated environment or `py -3.13` on Windows). Do not name files `types.py`, `inspect.py`, `pickle.py`, `dataclasses.py` or `typing.py`.

```bash
python --version
python -c "import sys, platform, sysconfig; print(sys.implementation.name, platform.python_version(), platform.system(), platform.machine(), sysconfig.get_config_var('Py_GIL_DISABLED'))"
```

Record implementation, version, platform and build. Save each Python block as a separate script under its suggested name unless the block explicitly names a shared lab file. Run in fresh processes with `python -W error filename.py`. Use ordinary non-optimized mode (no `-O`); demonstration assertions are not input validation. Expected results are predictions to compare with your own actual results. Lab input checks use explicit exceptions. For tests use `python -W error -m unittest -v test_validators` in the directory containing both lab files.

All class mutations below target classes defined in the same scratch process. Do not monkey-patch builtins, imported production classes, or live service objects. Use trusted fixed code, small synthetic values, at most 100 generated classes per exercise or timing repetition, and a process timeout of 15 seconds where your test runner supports one. Stop on an unexpected exception, timeout or resource spike; inspect the cause before repeating. Never load external pickles, arbitrary imports or supplied Python source. Delete the scratch directory and any generated evidence containing local paths when no longer needed. No privilege escalation is required.

Study sequence: read the concept, predict identity and output, type the example, execute, explain the trace, add one negative test, then solve the independent exercises without AI. Keep a separate learning log rather than marking mastery just because a demonstration runs.

## 4. Classes are objects — from first principles

### 4.1 Vocabulary and mental model

| Term | Meaning |
|---|---|
| Class object | Runtime object that represents a type; normally created by executing a class statement. |
| Instance | Object constructed from a class, normally holding its own state. |
| Metaclass | Type responsible for creating a class object; for ordinary classes this is `type`. |
| Class decorator | Callable receiving the constructed class and returning the object bound to the class name. Usually it returns the same or another class. |
| Class factory | Function or callable whose result is a class object. |
| Instance factory | Function or callable whose result is an instance; it may select or configure an existing class. |
| Namespace | Mapping of names to objects, e.g. attributes defined in a class body. |
| Class transformation | Deliberately adding, modifying or replacing class-level behavior. |
| Contract | Promised constructor shape, methods, return values, error behavior and relevant type/identity guarantees. |

A class statement is executable. The resulting class can be assigned to several names, passed to a function and returned. A class name is a binding, not the object's identity. Class metadata such as `__name__` is useful for humans but not a globally unique identifier.

```text
name A ───┐
          ├──> class object (type: type) ──> base classes / methods
name B ───┘              │
                         ├── A() ──> instance 1
                         └── B() ──> instance 2
```

### 4.2 Demonstration A — class and instance factories (`a_class_values.py`)

```python
import inspect

class Validator:
    def __init__(self, limit: int):
        self.limit = limit

    def accepts(self, n: int) -> bool:
        return 0 <= n <= self.limit


def choose_class():
    return Validator


def make_instance(limit):
    return Validator(limit)

Alias = choose_class()
a = Alias(3)
b = make_instance(8)
assert Alias is Validator
assert type(a) is type(b) is Validator
assert a is not b
assert not a.accepts(5) and b.accepts(5)
assert inspect.isclass(Alias) and not inspect.isclass(a)
print("one type, two configurations")
```

Expected: `one type, two configurations`. No new class is constructed by `choose_class`; the original class is returned. The instance factory calls that class and returns the new instance. Contrast this with a function that executes a new `class` statement every time it runs (Section 7). The simplified method above assumes valid integer inputs; the lab defines a stricter contract. Changing the limit changes behavior, not the instance's class. Passing a class as an argument does not construct an instance until you call it.

### 4.3 Class-based decorator versus class decorator

A callable class instance may decorate a function (`@Prefix("job:")` from 26.03). A class decorator can be an ordinary function (`@tagged` on a class statement). These are independent dimensions: what implements the decorator, and what object is decorated. Do not conflate them with metaclasses, which participate in creating classes before decoration is applied.

## 5. Class decorators — execution and transformation

### 5.1 Syntax and class creation order

An ordinary class definition with decorators follows this conceptual sequence (normal `type` construction path; exotic metaclasses may customize it):

```text
Evaluate decorator expressions in source order
       ↓
Evaluate class header; resolve bases and choose metaclass
       ↓
Prepare namespace; execute class body in it
       ↓
Construct class object through metaclass
       ├── initialize names of descriptors in the namespace
       └── run immediate-parent __init_subclass__ hook (normal type.__new__ path)
       ↓
Apply decorators from bottom to top
       ↓
Bind class name to outermost returned object
       ↓ (later, only when called)
Construct instances of the returned class, if it is a class
```

A decorator expression runs when the definition is reached, not when you later instantiate the class. If a definition occurs in a function, it can run on each call; at module top level it normally runs during module execution (often import). A class decorator does not necessarily return a class; Python binds whatever it returns. A good class-preserving decorator should return a class deliberately, not `None`, a wrapper function, or an unrelated object by accident.

`@outer(config)` above `@inner` means approximately `Final = outer_result(inner(original_class))`, where `outer_result` was obtained before constructing the class. Writing `class Final: ...; Final = outer(config)(inner(Final))` is useful for understanding the transformation but not exactly equivalent: the latter evaluates the decorator expression later and temporarily binds the original name. A decorator receiving a class should use its argument, not rely on the new global name already being bound.

### 5.2 Demonstration B — observe the order (`b_class_lifecycle.py`)

```python
events = []

class Field:
    def __set_name__(self, owner, name):
        events.append(f"set_name:{name}")

class Base:
    def __init_subclass__(cls, **kwargs):
        super().__init_subclass__(**kwargs)
        events.append("subclass hook")


def mark(label):
    events.append(f"evaluate:{label}")
    def decorate(cls):
        events.append(f"apply:{label}")
        cls.kind = label
        return cls
    return decorate

@mark("outer")
@mark("inner")
class Example(Base):
    events.append("body")
    field = Field()
    def __init__(self):
        events.append("instance init")

assert events == ["evaluate:outer", "evaluate:inner", "body",
                  "set_name:field", "subclass hook", "apply:inner", "apply:outer"]
assert Example.kind == "outer"
obj = Example()
assert events[-1] == "instance init"
print(" -> ".join(events))
```

Trace the list one event at a time. The body runs once for this definition. `Field()` exists in the namespace before the class is constructed. The hooks are observed before either decorator applies. The inner decorator assigns `kind` first; the outer one replaces its value. Instance initialization occurs only when `Example()` is called. The hook is a preview, not a registration implementation. If you need a parent hook to see configuration, setting that configuration only in a later class decorator is too late for this original creation event.

A failed decorator may leave side effects already performed by the body, descriptor initialization or earlier decorators. Python does not automatically roll those back. Minimize effects during definition; validate before modifying; do not treat a class declaration as a transaction.

### 5.3 Demonstration C — same-class mutation, metadata and collision policy (`c_tag.py`)

```python
from typing import TypeVar

T = TypeVar("T")


def tagged(cls: type[T]) -> type[T]:
    if not isinstance(cls, type):
        raise TypeError("expected a class")
    if "kind" in vars(cls):
        raise ValueError("class already defines kind")
    cls.kind = "validator"
    return cls

class Plain:
    pass

Original = Plain
Decorated = tagged(Plain)
assert Decorated is Original
assert Original.kind == "validator"
assert "kind" in vars(Plain)
try:
    tagged(Plain)
except ValueError:
    pass
else:
    raise AssertionError("collision was not rejected")

@tagged
class DataValidator:
    pass

class Child(DataValidator):
    pass

assert Child.kind == "validator"  # inherited value, not decorator re-execution
assert "kind" not in vars(Child)
print("same class; explicit local collision policy")
```

`vars(cls)` exposes the class namespace through a read-only proxy for normal classes. Its contents refer to live objects; copying the proxy is not a deep immutable snapshot. Assignment through `cls.kind` changes the class, so all aliases observe the mutation. Existing instances that resolve that class attribute may also observe it unless an instance attribute or other lookup mechanism takes precedence. Our collision policy rejects a **local** declaration; an inherited value may be shadowed. If your API promises never to shadow inherited members, check the relevant base namespaces as well. Avoid `hasattr` as the only collision check; it may invoke dynamic lookup and answers a different question from local membership.

The `type[T] -> type[T]` annotation describes a compatible class return; it cannot tell a type checker that an arbitrary new attribute named `kind` now exists. The assignment above is valid at runtime; a static checker may flag it because `T` does not declare `kind`. Prefer an explicit base class/typed attribute or a documented framework typing integration in production. Do not silence the error with broad `Any` or an unverified cast. See Section 9 for a typed base contract.

**When to use:** stable metadata across several owned classes; controlled class-level validation; a framework whose public contract explicitly supports class transformation. **When not to use:** one fixed class needing one literal attribute; replacing a constructor argument; arbitrary modification of third-party classes.

### 5.4 Demonstration D — generated method and safe name policy (`d_add_method.py`)

```python
import inspect


def add_description(cls):
    if not isinstance(cls, type):
        raise TypeError("expected a class")
    if any("describe" in vars(base) for base in cls.__mro__):
        raise ValueError("describe already exists")

    def describe(self) -> str:
        return f"{type(self).__name__}: synthetic validator"

    cls.describe = describe
    return cls

@add_description
class LocalValidator:
    pass

x = LocalValidator()
assert x.describe() == "LocalValidator: synthetic validator"
assert inspect.ismethod(x.describe)
assert tuple(inspect.signature(LocalValidator.describe).parameters) == ("self",)
assert not inspect.signature(x.describe).parameters

class Existing:
    def describe(self):
        return "existing"

class Child(Existing):
    pass

try:
    add_description(Child)
except ValueError:
    pass
else:
    raise AssertionError("inherited method overwritten")
assert Child().describe() == "existing"
print(x.describe())
```

The function object is attached to the class, not to a single instance. Function descriptor binding gives `x.describe` its receiver. `self` is supplied by the binding; the function is not called during decoration. The generated method has its own source location and qualified name, which may refer to `add_description.<locals>` rather than the class. Do not mistake that metadata for a bug. The chosen fixed name and inherited collision check are important. An arbitrary string from a user should not select a method to overwrite. A normal method or a shared mixin is simpler if this is ordinary reusable behavior.

## 6. Replacement classes, descriptor initialization and contracts

### 6.1 Demonstration E — replacement is not mutation (`e_replacement.py`)

```python
import inspect

class Original:
    def __init__(self, name):
        self.name = name
    def describe(self):
        return self.name


def replacement(cls):
    class Enhanced(cls):
        def describe(self):
            return "enhanced:" + super().describe()
    return Enhanced

before = Original("demo")
New = replacement(Original)
after = New("demo")
assert New is not Original
assert issubclass(New, Original)
assert isinstance(after, Original)
assert not isinstance(before, New)
assert before.describe() == "demo"
assert after.describe() == "enhanced:demo"
assert tuple(inspect.signature(New).parameters) == ("name",)
print([c.__name__ for c in New.__mro__])
```

Expected MRO names: `['Enhanced', 'Original', 'object']`. Here the replacement inherits from the original. Existing instances are not converted. The inherited constructor is usable, but the behavior contract changes intentionally. An unrelated replacement would not even preserve that subtype relation. If `@replacement` were placed above the original definition, the public name would now refer to the returned subclass, not to the original class; aliases or hooks that captured the original retain that reference. Replacing `__name__` or `__qualname__` does not repair identity, inheritance, existing references or pickle importability.

A decorator is applied to the specific class declaration; Python does not automatically reapply it to subclasses. Its attributes and methods may be inherited normally. A replacement which creates a subclass triggers the ordinary class creation lifecycle again, including relevant parent hooks. That can interact with future registry designs. Do not write a decorator that creates a second class simply to add a single flag.

### 6.2 Descriptor initialization happens during class creation

A descriptor is an object whose access methods participate in attribute lookup. Some objects also implement `__set_name__`, receiving the owning class and the declared attribute name. In the ordinary `type.__new__` path, the name-initialization hook runs for attributes present in the new namespace. Adding such an object after creation does not invoke the hook automatically.

Demonstration F (`f_descriptor.py`):

```python
import inspect

class Label:
    def __set_name__(self, owner, name):
        self.name = name

    def __get__(self, instance, owner=None):
        if instance is None:
            return self
        return self.name

class Normal:
    label = Label()

assert Normal().label == "label"

class Later:
    pass

field = Label()
Later.label = field
assert inspect.getattr_static(Later, "label") is field
try:
    Later().label
except AttributeError:
    pass
else:
    raise AssertionError("late assignment unexpectedly initialized descriptor")

field.__set_name__(Later, "label")
assert Later().label == "label"
print("explicit late descriptor initialization")
```

The failed lookup is not evidence of a missing class attribute: the descriptor exists but its internal `name` has not been initialized. This connects directly to 26.02's warning that `hasattr()` can hide an internal `AttributeError`. `inspect.getattr_static` retrieves the descriptor without invoking its getter in this specimen. Static inspection is not a sandbox for hostile objects.

The manual call is safe here because the descriptor and owning class are local and its hook is known to set only a string. A real hook can raise or mutate state; adding then initializing can leave a partially transformed class. Prefer defining descriptors in the body of a class or its prepared namespace. Never reuse a mutable descriptor across independently configured classes unless its design explicitly supports multiple owners/names; the last initialization could overwrite internal state. No general rollback guarantee is implied.

### 6.3 Familiar library example: dataclasses

The standard library's `dataclass` decorator synthesizes methods using annotated fields. In its normal configuration it returns the same class; the `slots=True` option creates a new class. This is a useful real example of why you must read a decorator's documented return contract rather than assume identity preservation. Annotations alone are not runtime validators; `frozen=True` prevents ordinary field assignment but does not make nested mutable objects immutable or create a security boundary.

Demonstration G (`g_dataclass.py`):

```python
from dataclasses import dataclass
import inspect

class Plain:
    limit: int

Normal = dataclass(Plain)
assert Normal is Plain
assert Normal(3).limit == 3

class SlottedOriginal:
    limit: int

Slotted = dataclass(slots=True)(SlottedOriginal)
assert Slotted is not SlottedOriginal
assert Slotted(3).limit == 3
assert tuple(inspect.signature(Slotted).parameters) == ("limit",)
assert not hasattr(Slotted(3), "__dict__")  # this specific base-free example
print("default identity preserved; slots replacement")
```

`dataclasses` was added in 3.7 and its `slots` option in 3.10. With slots replacement, care is needed with zero-argument `super()` and parent hooks that require class keywords; do not generalize a base-free example to all inheritance layouts. A slotted subclass can still have a dictionary inherited from a base. Use ordinary dataclasses for data modeling; do not reproduce the dataclass implementation as an exercise.

### 6.4 Contract review before choosing a transformation

| Concern | Same class modified | Replacement class |
|---|---|---|
| Identity | Preserved, aliases see changes | Different object; old aliases persist |
| Existing instances | Class-level lookup may change | Old instances keep original type |
| Inheritance | Existing bases unchanged by a simple attribute assignment | New base/MRO relation depends on implementation |
| Signature | May change if constructor or call-related methods change | Must re-evaluate returned class contract |
| Hook timing | Newly attached descriptors may need initialization | New class construction can invoke hooks again |
| Serialization | Stable names may still be importable; behavior can change | Name/identity mismatch or local class may fail |
| Static typing | Added members often invisible | Type checker may not model replacement semantics |

A public interface includes behavior, error semantics and identity expectations, not just the existence of attributes. Review whether consumers use `isinstance`, exact `type`, singledispatch, type-keyed caches, pickling, schema generation or a framework's registration rules. Changing class identity can change those systems even if direct method calls seem equivalent.

## 7. Class factories — configure types rather than instances

### 7.1 Demonstration H — closure-based class construction (`h_factory.py`)

```python
import inspect


def make_validator(limit):
    if type(limit) is not int:
        raise TypeError("limit must be an integer (not bool)")
    if not 0 <= limit <= 1000:
        raise ValueError("limit must be between 0 and 1000")

    class Validator:
        def accepts(self, n):
            return type(n) is int and 0 <= n <= limit

    return Validator

Small = make_validator(3)
Large = make_validator(10)
OtherSmall = make_validator(3)
assert Small is not Large and Small is not OtherSmall
assert Small.__name__ == Large.__name__ == OtherSmall.__name__
assert Small.__qualname__ == OtherSmall.__qualname__
assert not Small().accepts(5) and Large().accepts(5)
assert Small().accepts(3) and not Small().accepts(True)
assert inspect.getclosurevars(Small.accepts).nonlocals["limit"] == 3
assert not isinstance(Small(), OtherSmall)
print(Small.__qualname__, Large.__qualname__)
```

Expected: two copies of `make_validator.<locals>.Validator`. The label is identical, not the object. The factory executes a class statement each time; each created method captures the `limit` binding in that invocation. A call to `Small()` does not re-execute the factory or the class body. Instances of `Small` share the same method and captured configuration. `OtherSmall` has equivalent sample behavior but is a distinct type. The two types have no direct subtype relation simply because their names or implementation are similar.

```text
make_validator(3)                     make_validator(10)
    limit cell: 3                         limit cell: 10
        ↑                                     ↑
   accepts function A                    accepts function B
        ↑                                     ↑
   class Small                            class Large
    ↑       ↑                                 ↑
 instance  instance                        instance
```

Why capture an immutable integer? Capturing a mutable list or dictionary would keep a reference to it, not a snapshot. A later caller mutation could affect the behavior of every instance of that class. Validate and normalize configuration before class construction. If you use a collection, decide whether to convert it to a suitable immutable structure or make an explicit independent copy. A tuple containing a mutable object does not make the object immutable.

### 7.2 Demonstration I — capture pitfalls and lifetime (`i_capture.py`)

```python
def broken_factory():
    classes = []
    for limit in (3, 10):
        class Validator:
            def accepts(self, n):
                return 0 <= n <= limit
        classes.append(Validator)
    return classes

A, B = broken_factory()
assert A().accepts(5) and B().accepts(5)  # both see final binding


def make_one(limit):
    class Validator:
        def accepts(self, n):
            return 0 <= n <= limit
    return Validator

C, D = [make_one(limit) for limit in (3, 10)]
assert not C().accepts(5) and D().accepts(5)
print("late binding corrected with separate calls")
```

There is one enclosing function invocation in `broken_factory`, so its loop repeatedly updates one binding. Class construction does not freeze the method's free variable. Calling `make_one` per bound creates separate binding cells. A default argument trick can capture a value but may expose an additional argument in the public method signature; the separate factory avoids that change. The example intentionally illustrates a defect with trusted fixed inputs, not a recommended implementation.

Generated classes may remain reachable through their instances, subclasses, external caches or registrations. Their method closures may retain configuration and other objects. Releasing a local alias is not a guarantee of immediate destruction or memory return to the OS. Avoid unbounded maps of generated classes. If a type must be stable for repeated equivalent configurations, design a bounded cache with an explicit identity policy, concurrency control and eviction semantics; eviction followed by regeneration can produce a different identity. Do not introduce such a cache unless identity reuse is an actual requirement. A small fixed set of named classes or one configured class is often preferable.

### 7.3 Constructor versus type-level configuration

An ordinary constructor can receive the same validated integer as the class factory. The difference is **where the configuration belongs**:

- A type-level value or closure describes behavior shared by instances of that generated type.
- An instance field describes behavior of that individual object.
- An ordinary function with a bound parameter can implement the validation rule without needing either abstraction if consumers only need a callable.

If one validator instance is all that is needed for each configured bound, generating one class plus one instance for every bound creates more types and methods without satisfying a new requirement. If a trusted framework truly requires separate types (for example, dispatch based on type rather than a value), dynamic construction may be justified. Verify the framework's real contract first. Do not simulate a type-level requirement merely to justify a factory.

## 8. Dynamic base selection — a narrow `types.new_class()` preview

A function containing a class statement is sufficient for most learning examples. Sometimes the base classes must be selected from a fixed set at runtime, or a prepared class namespace must be populated by a callable. `types.new_class(name, bases=(), kwds=None, exec_body=None)` is a standard-library helper. The first argument is the class name; bases are ordered; `kwds` contains class-header keyword arguments (including a metaclass hint where appropriate); `exec_body` is a trusted callback that receives the prepared namespace. The callback's return is not the created class; populate the namespace and let the helper return the class.

Conceptually the helper resolves bases, prepares the namespace and metaclass, invokes the callback, and constructs the type. It does not compile a string of Python code, automatically make the result importable, or turn callback code into a lexical class statement. The callback supplies ordinary objects. A function defined outside a class body does not automatically obtain the compiler-generated `__class__` closure required by zero-argument `super()` in a normal method. Avoid copying methods blindly and use explicit inherited methods or an ordinary class statement when suitable. Full class-construction equivalence, `type(name, bases, namespace)` and metaclass conflicts belong to 26.06–07.

Demonstration J (`j_new_class.py`):

```python
import types
import inspect

class Inclusive:
    def accepts(self, n):
        return type(n) is int and 0 <= n <= self.limit

class Exclusive:
    def accepts(self, n):
        return type(n) is int and 0 <= n < self.limit


def make_boundary_type(mode, limit):
    # A fixed set of trusted classes, never an import path from input.
    if type(mode) is not str or mode not in ("inclusive", "exclusive"):
        raise ValueError("unknown boundary mode")
    if type(limit) is not int or not 0 <= limit <= 1000:
        raise ValueError("invalid limit")
    base = Inclusive if mode == "inclusive" else Exclusive

    def populate(ns):
        ns["__module__"] = __name__
        ns["limit"] = limit

    return types.new_class("BoundaryValidator", (base,), exec_body=populate)

A = make_boundary_type("inclusive", 3)
B = make_boundary_type("exclusive", 3)
assert inspect.isclass(A) and issubclass(A, Inclusive)
assert issubclass(B, Exclusive)
assert A().accepts(3) and not B().accepts(3)
assert vars(A)["limit"] == 3
assert A.__mro__[1] is Inclusive
try:
    make_boundary_type("unknown", 3)
except ValueError:
    pass
else:
    raise AssertionError("unknown mode accepted")
print("controlled bases and namespace")
```

`types.new_class` has existed since Python 3.3. The created type's attributes and methods participate in ordinary lookup. Here `limit` is a mutable class attribute in the sense that it can be reassigned on the class; do not describe it as an enforced constant. The helper has no privilege restriction on the trusted callback; it can execute ordinary Python. Explicit module metadata helps diagnostics but does not bind a type into a module by that name. This example is useful only for illustrating the mechanism; a boolean or strategy argument on an ordinary validator is simpler for these two rules.

## 9. Introspection, typing and design contracts

### 9.1 Inspect the generated interface

For a trusted generated class, examine `inspect.isclass`, `type(cls)`, `cls.__mro__`, `vars(cls)`, `cls.__module__`, `cls.__qualname__`, and `inspect.signature(cls)` or `inspect.signature(cls.accepts)`. These answer different questions:

| Question | Tool | Limit |
|---|---|---|
| Is it a class? | `inspect.isclass` | Does not prove it is suitable for the domain. |
| Is it the same class? | `is` | Different identities can implement equivalent behavior. |
| Does it inherit a base? | `issubclass`, MRO | Virtual subclass behavior can differ from actual MRO. |
| Is an attribute locally defined? | `name in vars(cls)` | Inherited and dynamic attributes are not necessarily present. |
| What is the raw attribute? | `inspect.getattr_static` | May return descriptor rather than a bound value. |
| Can a call shape bind? | `inspect.signature(...).bind(...)` | Does not call the target or validate values. |
| Where is source? | `inspect.getsource` | Local files may be missing or generated classes may have no recoverable class statement; failures vary. |

Signatures are not guaranteed for all callables; `inspect.signature` can raise `TypeError` or `ValueError`. Source retrieval may fail with `OSError` or `TypeError`. A factory-defined class might have retrievable source in a `.py` file even though several class identities were created from it. Source alone cannot tell you the captured value for each identity. Do not dump all closure variables, raw namespaces or arbitrary object representations into logs. Inspect only agreed synthetic fields. Custom descriptors, metaclasses and repr methods can execute code; inspection does not make untrusted Python safe.

### 9.2 Demonstration K — typed factory interface (`k_contract.py`)

```python
from abc import ABC, abstractmethod
from typing import Protocol, TypeVar
import inspect

class ValidatorContract(Protocol):
    def accepts(self, n: int) -> bool: ...

class ValidatorBase(ABC):
    kind: str = "validator"

    @abstractmethod
    def accepts(self, n: int) -> bool:
        raise NotImplementedError

T = TypeVar("T", bound=ValidatorBase)


def mark(cls: type[T]) -> type[T]:
    cls.kind = "bounded"
    return cls


def factory(limit: int) -> type[ValidatorBase]:
    @mark
    class Bounded(ValidatorBase):
        def accepts(self, n: int) -> bool:
            return type(n) is int and 0 <= n <= limit
    return Bounded


def check(validator: ValidatorContract, value: int) -> bool:
    return validator.accepts(value)

C = factory(4)
assert issubclass(C, ValidatorBase)
assert C.kind == "bounded"
inspect.signature(C).bind()
assert check(C(), 4) is True
assert check(C(), 5) is False
print("typed base and behavioral contract")
```

This focused example assumes a previously validated factory argument. The guided lab validates it. `type[ValidatorBase]` describes a class object whose instances conform nominally to `ValidatorBase`; it does not name every runtime-generated subtype or guarantee a particular constructor's behavior. `ValidatorContract` describes the interface used by the caller structurally. The ABC prevents ordinary instantiation of a subclass that leaves an abstract method unimplemented; it does not validate the override's signature or returned value. `mark` can assign a declared class attribute without inventing one unknown to a type checker. `type[T]` preserves the nominal type information rather than advertising an unrelated replacement as the original. Static typing is not an identity guarantee, and runtime assertions in this example do not substitute for an actual static type-checker run. For a deliberately changed public interface, write an accurate new return type and test it.

When downstream code only needs `accepts`, accept an instance satisfying the protocol rather than a concrete dynamic class. A factory may then be typed `Callable[[int], ValidatorContract]` if it returns an instance, not `Callable[[int], type[ValidatorBase]]`. The latter is for a function returning a class. Do not confuse these APIs when wiring a dependency. Keep generated behavior visible through explicit base methods and tests.

## 10. Serialization and distributed execution

A normal Python pickle stores references to classes by import-resolvable qualified name; it does not embed the class implementation as general portable executable source. The class must be resolvable in the restoring environment. A locally defined class such as `make_validator.<locals>.Validator` generally is not reachable by that qualified name as a module attribute, so ordinary pickling fails. Changing only `__name__`, `__module__` or `__qualname__` is not enough to establish a stable import contract. Publishing generated types at module scope requires deterministic reconstruction, stable names, matching identities, explicit collision rules and cross-process compatibility tests. Do not hack global namespaces to force pickling for this lesson.

Demonstration L (`l_serialization.py`) uses only objects constructed locally in the same process. It creates pickle bytes to investigate serialization, but never unpickles anything. For durable application data, use a validated data representation instead.

```python
from dataclasses import dataclass
import json
import pickle

@dataclass(frozen=True)
class Validator:
    limit: int

    def __post_init__(self):
        if type(self.limit) is not int:
            raise TypeError("invalid limit type")
        if not 0 <= self.limit <= 1000:
            raise ValueError("invalid limit range")

    def accepts(self, n):
        return type(n) is int and 0 <= n <= self.limit


def factory(limit):
    class LocalValidator:
        def accepts(self, n):
            return 0 <= n <= limit
    return LocalValidator

try:
    pickle.dumps(factory(3)())
except (AttributeError, pickle.PicklingError, TypeError) as exc:
    print("local class serialization failed:", type(exc).__name__)
else:
    raise AssertionError("expected ordinary pickle failure on teaching runtime")

# A module-level class instance is normally picklable. This does not
# establish that another process can restore this __main__ class.
assert isinstance(pickle.dumps(Validator(3)), bytes)


def from_json(text):
    if type(text) is not str or len(text) > 256:
        raise ValueError("invalid configuration size/type")
    data = json.loads(text)
    if type(data) is not dict or set(data) != {"version", "limit"}:
        raise ValueError("invalid configuration fields")
    if type(data["version"]) is not int or data["version"] != 1:
        raise ValueError("unsupported configuration version")
    return Validator(data["limit"])

encoded = json.dumps({"version": 1, "limit": 3})
restored = from_json(encoded)
assert restored == Validator(3) and not restored.accepts(4)
try:
    from_json('{"version": 1, "limit": true}')
except TypeError:
    pass
else:
    raise AssertionError("invalid value restored")
print("validated configuration round trip")
```

On the teaching runtime, expect a named exception from the local-class pickle attempt followed by `validated configuration round trip`. Exception wording is not portable; the test does not require an exact message. The module-level specimen can be dumped here, but `__main__` is not necessarily importable in another program. Cross-process tests must use a real importable package and an actual independent process. Do not infer distributed-worker compatibility from this same-process experiment.

The JSON representation stores data and a schema version, not executable code. Validation is separate from parsing; JSON decoding alone is not a contract check. This tiny trusted fixture uses a 256-character limit and exact fields. A real untrusted ingestion boundary also needs transport byte limits, duplicate-key policy, nesting/resource controls, error handling and a trusted schema; this is not a complete untrusted parser. Never unpickle untrusted bytes, including model artifacts, cache records or files supplied by a user. Third-party serializers that can serialize more dynamic constructs may still execute code and are outside this lesson. In ML pipelines, distribute a versioned configuration and trusted importable implementation rather than an opaque generated class where possible.

## 11. Guided engineering lab — bounded validator type versus configured instance

### 11.1 Problem, architecture and contract

**Difficulty:** Intermediate to advanced. **Prerequisites:** Sections 4–10; ordinary classes, dataclasses, closures, exception handling, unittest and ABCs. **Environment:** local CPython 3.13, standard library, two scratch files, no network. **Objective:** implement equivalent inclusive integer bounds through a tagged class factory and one ordinary configurable class; decide which design belongs in a small preprocessing library.

A record contains a synthetic integer score. The validator accepts exactly integer scores from zero through its configured limit inclusive. The limit is an integer in `[0, 1000]`. Booleans and subclasses of `int` are deliberately excluded; no implicit conversion. Invalid configuration types raise `TypeError`, and integer limits outside the range raise `ValueError`. An invalid candidate returns `False` rather than raising. This distinction is deliberate: a bad configuration is a construction error; a candidate failing a validation predicate is a normal result.

| Interface | Input | Output / invariant |
|---|---|---|
| `validate_limit(limit)` | exact int, 0–1000 | same integer, or specified exception |
| `tagged(cls)` | trusted `ValidatorBase` subclass with no own `kind` | same class, `kind` becomes `validator`; reject collision |
| `make_validator(limit)` | valid limit | distinct concrete `ValidatorBase` subclass each call; no-arg constructor |
| `ConfiguredValidator(limit)` | valid limit | ordinary frozen dataclass instance; shares class identity with other configurations |
| `accepts(n)` | any candidate | exactly `bool`; inclusive predicate; no candidate mutation or conversion |
| `make_instance(limit)` | valid limit | configured validator through ordinary construction |

The generated type keeps the bound in an immutable captured integer; it is not exposed as a mutable class configuration attribute. The configured instance stores the integer in a field. Neither implementation is a security boundary against arbitrary code with access to the process. No global registry or external dynamic code. A bound can be zero. No type cache is used: distinct factory calls intentionally return distinct types for this educational comparison.

```text
limit ──> validate_limit ──┬─> class factory ──> tagged class ──> instance
                          │
                          └─> ConfiguredValidator(limit) ──────> instance
                                      both use:
                  candidate ──> accepts_integer(candidate, limit) ──> bool
```

**Acceptance rule:** compare equivalent results using a fixed expected-value table and boundary tests, not only by testing that both implementations agree. A shared bug could make agreement meaningless. Include class identity, constructor shape, inheritance, metadata and failure cases in the tests. No automatic retries, arbitrary attribute names or side effects at import besides normal trusted definitions. Keep the entire lab under 100 class creations per run, fewer than 1000 candidate checks, and a 15-second timeout. Clean up scratch files after recording evidence.

### 11.2 Implementation — save as `validators.py`

```python
from abc import ABC, abstractmethod
from dataclasses import dataclass
from typing import TypeVar

MIN_LIMIT = 0
MAX_LIMIT = 1000


class ValidatorBase(ABC):
    kind: str = "base"

    @abstractmethod
    def accepts(self, n: object) -> bool:
        raise NotImplementedError


T = TypeVar("T", bound=ValidatorBase)


def validate_limit(limit: object) -> int:
    if type(limit) is not int:
        raise TypeError("limit must be an exact int")
    if not MIN_LIMIT <= limit <= MAX_LIMIT:
        raise ValueError("limit out of range")
    return limit


def accepts_integer(n: object, limit: int) -> bool:
    return type(n) is int and 0 <= n <= limit


def tagged(cls: type[T]) -> type[T]:
    if not isinstance(cls, type) or not issubclass(cls, ValidatorBase):
        raise TypeError("expected ValidatorBase subclass")
    if "kind" in vars(cls):
        raise ValueError("kind already declared")
    cls.kind = "validator"
    return cls


def make_validator(limit: object) -> type[ValidatorBase]:
    bound = validate_limit(limit)

    @tagged
    class BoundedValidator(ValidatorBase):
        def accepts(self, n: object) -> bool:
            return accepts_integer(n, bound)

    return BoundedValidator


@dataclass(frozen=True)
class ConfiguredValidator(ValidatorBase):
    limit: int
    kind = "validator"

    def __post_init__(self) -> None:
        validate_limit(self.limit)

    def accepts(self, n: object) -> bool:
        return accepts_integer(n, self.limit)


def make_instance(limit: object) -> ConfiguredValidator:
    return ConfiguredValidator(validate_limit(limit))


if __name__ == "__main__":
    Small, Large = make_validator(3), make_validator(10)
    print("dynamic:", Small().accepts(5), Large().accepts(5))
    print("configured:", make_instance(3).accepts(5), make_instance(10).accepts(5))
    print("same configured type:", type(make_instance(3)) is type(make_instance(10)))
```

Expected output:

```text
dynamic: False True
configured: False True
same configured type: True
```

First validate the configuration, then construct the class and apply `tagged`. The closure reads `bound` later when the method is called. The ABC gives both implementations a nominal interface; `tagged` accepts the locally trusted subclass, rejects an own `kind`, adds the marker and returns the class. It deliberately permits shadowing the base marker. It is not a plug-in authentication system: an arbitrary subclass might implement hostile behavior or override metaclass access. Never take one directly from untrusted input. The dataclass alternative already has explicit metadata and needs no decorator beyond the standard data modeling mechanism. `make_instance` validates before construction and `__post_init__` validates direct construction; the repeated cheap check is intentionally redundant at two entry boundaries. An alternative would rely solely on the constructor for validation.

### 11.3 Behavioral verification — save as `test_validators.py`

```python
import inspect
import unittest
from dataclasses import FrozenInstanceError
from validators import (ValidatorBase, ConfiguredValidator, make_validator,
                        make_instance, tagged, validate_limit)


class IntSubclass(int):
    pass


class ValidatorTests(unittest.TestCase):
    def test_explicit_expected_values(self):
        table = [(0, True), (3, True), (4, False), (-1, False),
                 (True, False), ("3", False), (None, False),
                 (3.0, False), (IntSubclass(3), False)]
        for validator in (make_validator(3)(), ConfiguredValidator(3)):
            for value, expected in table:
                with self.subTest(validator=type(validator).__name__, value=value):
                    self.assertIs(validator.accepts(value), expected)

    def test_independent_configuration(self):
        small, large = make_validator(3), make_validator(10)
        self.assertFalse(small().accepts(5))
        self.assertTrue(large().accepts(5))
        self.assertFalse(small().accepts(5))
        a, b = ConfiguredValidator(3), ConfiguredValidator(10)
        self.assertFalse(a.accepts(5))
        self.assertTrue(b.accepts(5))
        self.assertEqual(a.limit, 3)

    def test_type_identity(self):
        a, b = make_validator(3), make_validator(3)
        self.assertIsNot(a, b)
        self.assertEqual(a.__name__, b.__name__)
        self.assertNotIsInstance(a(), b)
        self.assertIs(type(ConfiguredValidator(3)), type(ConfiguredValidator(10)))

    def test_base_contract(self):
        for cls in (make_validator(3), ConfiguredValidator):
            self.assertTrue(issubclass(cls, ValidatorBase))
            self.assertEqual(cls.kind, "validator")
        class Derived(make_validator(3)):
            pass
        self.assertTrue(Derived().accepts(3))
        self.assertFalse(Derived().accepts(4))
        self.assertNotIn("kind", vars(Derived))

    def test_signatures_and_constructor_shape(self):
        cls = make_validator(3)
        inspect.signature(cls).bind()
        with self.assertRaises(TypeError):
            inspect.signature(cls).bind(3)
        with self.assertRaises(TypeError):
            cls(3)
        inspect.signature(ConfiguredValidator).bind(limit=3)
        self.assertEqual(tuple(inspect.signature(cls().accepts).parameters), ("n",))
        self.assertTrue(ConfiguredValidator(limit=3).accepts(3))

    def test_boundaries(self):
        for build in (lambda limit: make_validator(limit)(), ConfiguredValidator):
            self.assertTrue(build(0).accepts(0))
            self.assertFalse(build(0).accepts(1))
            self.assertTrue(build(1000).accepts(1000))
            self.assertFalse(build(1000).accepts(1001))

    def test_bad_limit_types(self):
        for build in (make_validator, ConfiguredValidator, make_instance, validate_limit):
            for value in (True, False, "3", 3.0, None, IntSubclass(3)):
                with self.subTest(build=build.__name__, value=value):
                    with self.assertRaises(TypeError):
                        build(value)

    def test_bad_limit_ranges(self):
        for build in (make_validator, ConfiguredValidator, make_instance, validate_limit):
            for value in (-1, 1001):
                with self.subTest(build=build.__name__, value=value):
                    with self.assertRaises(ValueError):
                        build(value)

    def test_tag_identity_and_collision(self):
        class Local(ValidatorBase):
            def accepts(self, n):
                return False
        self.assertIs(tagged(Local), Local)
        self.assertEqual(Local.kind, "validator")
        with self.assertRaises(ValueError):
            tagged(Local)
        self.assertEqual(Local.kind, "validator")
        class OwnMarker(ValidatorBase):
            kind = "custom"
            def accepts(self, n):
                return False
        with self.assertRaises(ValueError):
            tagged(OwnMarker)
        self.assertEqual(OwnMarker.kind, "custom")

    def test_tag_rejects_wrong_input(self):
        for value in (object, 7, lambda: None):
            with self.assertRaises(TypeError):
                tagged(value)

    def test_configured_frozen_and_factory(self):
        obj = make_instance(3)
        self.assertIs(type(obj), ConfiguredValidator)
        self.assertEqual(obj.limit, 3)
        with self.assertRaises(FrozenInstanceError):
            obj.limit = 10
        self.assertEqual(obj.limit, 3)
        self.assertFalse(obj.accepts(5))

    def test_invalid_config_does_not_change_existing_type(self):
        cls = make_validator(3)
        with self.assertRaises(ValueError):
            make_validator(-1)
        self.assertEqual(cls.kind, "validator")
        self.assertTrue(cls().accepts(3))
        self.assertFalse(cls().accepts(4))

    def test_equivalence_small_grid(self):
        for limit in (0, 3, 10, 1000):
            dynamic, configured = make_validator(limit)(), make_instance(limit)
            for n in (-1, 0, 1, 3, 4, 10, 1000, 1001, True, "0"):
                self.assertIs(dynamic.accepts(n), configured.accepts(n))


if __name__ == "__main__":
    unittest.main(verbosity=2)
```

Run:

```bash
python -W error validators.py
python -W error -m unittest -v test_validators
```

Expected: thirteen test methods pass. The subtests exercise multiple values but do not count as extra methods. A passing suite gives evidence for this defined contract, not every possible class transformation. `test_explicit_expected_values` is independent of implementation; it would detect a shared off-by-one error. `test_type_identity` verifies the intentional type-generation behavior separately from acceptance behavior. `test_tag_identity_and_collision` proves rejecting a collision does not overwrite the prior marker. `test_signatures_and_constructor_shape` combines inspection with actual constructor calls. The `frozen=True` check only verifies normal assignment, not resistance to arbitrary code.

### 11.4 Guided modifications and deliverables

Before changing code, record the baseline output. Then make one controlled defect in a disposable copy: replace the inclusive `<= limit` by `< limit` in `accepts_integer`; predict which assertions fail. Run the suite, capture the failure, restore the original, and rerun. Repeat with `isinstance(n, int)` instead of the exact-type check and with a removed collision check. Do not change the test expectations to make a defective implementation pass. The tests must remain independent. If a variant survives, add a meaningful new test, then restore the correct implementation and run all tests again.

Deliver: both implementation and test files, raw test logs with exit status, one class identity diagram, a normal/invalid/boundary table, one short architecture decision record (ADR), and the before/after failure evidence. In the ADR state the problem, requirements, alternatives, decision and consequences. Select the configured instance for ordinary preprocessing unless you can demonstrate a genuine consumer requiring distinct class identities. If you propose a factory, specify lifetime, configuration stability, typing, importability, versioning and tests. Acceptance requires all thirteen tests, detection and restoration of the three intended defects, and a no-AI explanation of the difference between the two APIs. No production deployment is involved.

## 12. Independent programming exercises

Attempt these without AI and without copying the lab implementation. All use the local standard-library environment in Section 3, trusted classes, fixed synthetic data and the same 15-second stopping rule. Keep each exercise in separate scratch files and run its tests with `python -W error -m unittest -v <test_module>` (replace the placeholder with your actual test module name). No exercise requires a real model, installed plugin, metaclass or network. Limit each to at most 100 class definitions per run and avoid retaining classes across runs. Do not modify previously approved curriculum files. Record predictions, actual output, exceptions, design decisions and test exit status; delete scratch artifacts after preserving non-sensitive evidence. Hints are progressively more specific; consult only after attempting the exercise.

### E1 — Metadata policy decorator (foundation/intermediate)

**Purpose:** Apply Sections 5–6 and 26.02's attribute safety. **Problem:** Two trusted report classes need a `format_version` marker. Implement `versioned(version)` returning a class decorator, with a clear class return contract. Only exact integers 1 through 3 are valid. Reject non-class inputs with `TypeError`, noninteger versions with `TypeError`, out-of-range versions with `ValueError`, and an existing own marker with `ValueError`. Permit inherited marker shadowing deliberately; document why. The input class should remain unchanged on rejected operations. Do not use dynamic names from the caller, a global registry or arbitrary imports.

**Expected behavior:** a successfully decorated class remains the same object and inherits its original methods; its instances observe the marker via class lookup; a subclass inherits the marker without reapplying the decorator; explicitly decorating a fresh subclass can set its own marker. Stacked decorators trying to write the same local name should reject the second application; explain why this is not transactional rollback of the first application. Test 1, 3, 0, 4, `True`, a string, non-class inputs, collisions and independent classes. Inspect class namespace membership without calling arbitrary getters. Verify class identity and unchanged marker on failure.

**Hints:** (1) Separate configuration validation from application. (2) Ask which mapping contains only local attributes. (3) Return the exact class argument after a successful assignment. **Deliverable:** implementation, independent tests, event trace and a brief justification of direct class attributes as an alternative. **Pass:** every specified case checked, class identity unchanged, no unintended overwrites, no AI-dependent explanation.

### E2 — Repair a late-attached descriptor (intermediate)

**Purpose:** Apply Sections 5.4 and 6.2; investigate a failing generated attribute rather than conceal the error. **Problem:** Write a descriptor that returns its declared name when accessed through a local instance. First demonstrate that a class-body descriptor initializes correctly, then reproduce an `AttributeError` when a fresh descriptor is attached after construction. Show static inspection evidence that the attribute exists. Implement a narrow class decorator that attaches one fixed field to a trusted class and initializes it; reject collisions anywhere in the MRO before modifying the class. Define the hook to only store owner/name metadata and not fail on the provided local inputs. Do not implement a general-purpose arbitrary descriptor injector.

**Tests:** normal class-body initialization; late-attachment failure before repair; correct binding afterward; independent descriptor objects for two classes; inherited and own name collision; no overwrite on failure. Verify that a subclass sees an inherited descriptor without reinitialization and explain why reusing a mutable descriptor across unrelated owners can corrupt metadata. Distinguish `getattr_static` and ordinary access; do not use `hasattr` as proof of absence. **Hints:** inspect raw value; use a fresh descriptor per transformation; call the name hook explicitly only after controlled assignment. **Deliverable:** failing and corrected scripts, tests and a diagnosis. **Pass:** reproduce and repair the actual failure, verify independent ownership and explain why ordinary class-body declarations are simpler.

### E3 — Independently generated types versus configured instances (intermediate/advanced)

**Purpose:** Apply Sections 7 and 11 without duplicating the guided lab. **Problem:** implement two synthetic text-length validators that accept exact strings with length between zero and a configured maximum inclusive (0–32). One factory returns a new class for each invocation; the other returns an instance of a single ordinary class. Both reject bad maximum types with `TypeError`, bad ranges with `ValueError`, and return `False` for non-string candidates. State whether string subclasses are excluded; the exercise's contract requires exact strings. The empty string is valid with maximum zero. Do not normalize or coerce candidate values. Avoid giant input; use at most 64 characters per synthetic fixture.

**Tests:** maximum zero, 32, invalid `True`, -1, 33, fractional and string maxima; empty input, exact bound, bound plus one, nonstrings, subclass of `str`; independently configured classes, same-limit distinct generated types, same configured type, no cross-configuration changes. Compare both with explicit expected values, then check equivalence. Add a controlled late-binding defect by generating two classes in one loop and write a test that detects it. Restore the correct implementation. **Hints:** identify shared predicate; isolate each factory invocation's configuration; do not confuse equality and identity. **Deliverable:** both APIs, tests, reference diagram and ADR. **Pass:** contract met, controlled defect detected, design choice based on consumer requirements rather than metaprogramming novelty.

### E4 — Replace a class without silently breaking the interface (advanced)

**Purpose:** Apply Sections 6 and 9; reason about class identity, constructor shape and inheritance. **Problem:** create a simple trusted `Report(name, *, strict=False)` class with a `render()` method. Implement a class decorator returning a subclass with a fixed prefix added to its render result, preserving constructor argument handling and exception propagation. Capture an original instance and original class before replacement; do not try to make them instances of the replacement. Define one method behavior intentionally different, document it, and compare with a wrapper function or composition alternative. No global monkey-patching or renaming metadata to fake original identity.

**Tests:** positional `name`, explicit keyword-only `strict`, missing `name` and invalid extra argument, preserved inherited state, expected prefix exactly once, original instance unchanged, new subclass relation and exact identity difference. If your base render can raise a controlled exception, confirm the replacement preserves it. Inspect constructor signature but also execute calls. Compare inherited versus direct attributes. **Hints:** choose a subtype rather than copying a namespace; use ordinary `super()` inside the new class body; retain the original class reference. **Deliverable:** implementation, tests, identity and MRO trace, contract change note and alternative design. **Pass:** no accidental constructor or exception changes, identity changes explicit, recommendation justified.

### E5 — Portable configuration artifact and dynamic-type decision (advanced)

**Purpose:** Apply Sections 8–11 and earlier serialization/security knowledge. **Problem:** design a synthetic threshold-rule config with fixed fields `version`, `mode`, `limit`; version 1, mode inclusive/exclusive, exact integer limit 0–100. Validate trusted JSON fixtures limited to 256 characters. Reject invalid JSON, wrong fields, unknown mode/version, boolean or out-of-range limits. Reject duplicate keys (use an explicit JSON object-pairs hook or choose and document an equivalent detection method). Return a configured ordinary validator using a fixed operation decision; separately create a `types.new_class` demonstration from two fixed trusted bases and compare results. Use a fresh process to read the same configuration file and produce identical results. The configuration must not contain imports, code, class names to resolve, or arbitrary attribute names. Do not use pickle restoration.

**Tests:** both modes at the boundary, zero, missing/extra/duplicate fields, malformed JSON, oversized string, invalid type/value and version, rejected arbitrary mode string, fresh-process output equivalence. Use bounded subprocess execution with a fixed command and a 15-second timeout (from Module 14); no shell, arbitrary command string or credentials. Use a temporary directory and explicit UTF-8. If a subprocess is unavailable, mark that acceptance item blocked, do not fabricate the output. **Hints:** separate parsing, schema checks and construction; validate configuration before selecting a trusted base; data should be enough to reconstruct the rule. **Deliverable:** fixture, parser, two implementations, tests and fresh-process evidence. **Pass:** deterministic results and validation, no untrusted code execution, architecture rationale explains why stable data plus importable implementation is preferred for cross-process workloads.

## 13. Systematic debugging and code review

Start with the failing observable requirement, not with the most exotic runtime mechanism. Reproduce using a small trusted script, record the precise exception type and traceback, inspect only needed fields, and add a failing test before correction. Do not catch `Exception` and return a successful-looking default for an unexpected failure.

| Symptom | Likely question | Diagnostic action / correction |
|---|---|---|
| Class name evaluates to `None` | Did decorator forget `return cls`? | Inspect returned object and trace binding; return the correct type. |
| Same named types fail `isinstance` | Was a factory executed twice? | Compare `is`, MRO, qualified name and actual creation sites; use one ordinary class if identity reuse is needed. |
| Both classes use last limit | Is a loop variable captured in one closure? | Inspect the trusted method's selected nonlocal; use separate factory calls. |
| `AttributeError` from a declared property/descriptor | Was `__set_name__` skipped or getter broken? | Use static inspection, then inspect traceback; initialize only trusted descriptor or define it in class body. |
| New method has extra argument or missing receiver | Was a function attached to the instance rather than class, or copied incorrectly? | Inspect bound and unbound signatures; verify descriptor binding and actual calls. |
| Registry appears to see unmarked original class | Was a subclass hook run before decorator? | Trace construction vs application; redesign registration timing in the next lesson. |
| Replacement constructor rejects previous arguments | Did its `__init__` change? | Compare previous and new signatures, actual calls and exceptions; restore public contract or document breaking change. |
| Pickling a factory-produced instance fails | Is class reachable by importable qualified name? | Inspect module and qualified name, verify actual module binding; use versioned data instead. |
| Type checker rejects added attribute | Is the member absent from declared interface? | Declare explicit protocol/base or choose ordinary definition; do not add an unchecked cast. |
| Unexpected memory growth | Are many generated types retained? | Count generation and retained references in a bounded reproduction; avoid unbounded type creation/cache. |
| Import creates unintended external changes | Does definition-time code perform I/O or mutate shared state? | Move effects to explicit initialization; use trusted imports only. |

**Review method:** list input/output contract, class identity guarantees, base requirements, metadata and initialization order. Review all writes and ownership before approving. Check valid/invalid paths, method signatures, actual behavior, import timing and serialization assumptions. Ask what requirement cannot be met with an ordinary class. A more concise dynamic implementation can be less maintainable if its control flow or type creation is hidden.

Common misconceptions:

- `@decorator` on a class does not run for every instance unless the decorator deliberately installs behavior that does so.
- A factory returning `Validator` is not a factory returning `Validator()`.
- Two types sharing a name or equivalent predicates are not necessarily identical or subclasses of each other.
- A new class does not automatically inherit every detail of the original class just because the decorator copies its namespace.
- `__set_name__` is not triggered by ordinary attribute assignment; `getattr_static` can expose raw descriptors rather than their values.
- Passing an ABC or signature check does not establish semantic correctness.
- A class decorator does not magically add statically visible typed fields, nor guarantee pickle compatibility.
- A class attribute called `constant` is not inherently immutable. Avoid claiming security from conventions, frozen dataclasses or names.

## 14. Performance, memory and architecture trade-offs

### 14.1 Qualitative cost model

Class creation includes a namespace, method functions (if defined anew), construction of the type, base/MRO handling and any hooks/decorators. Instance creation involves the selected class's construction path and instance state. Repeated generation creates additional class objects; an ordinary class used by many instances shares that type. For `k` independently generated classes each with `m` separately created methods, a simplified model counts `k` types and up to `k*m` method function objects in addition to instances, compared with one ordinary type and `m` method functions. This is an object-count illustration for this factory shape, not an exact Python memory formula or a guarantee that every factory creates new method objects. Retaining `k` generated classes plus `k` instances grows the number of references with `k`. Actual bytes and runtime depend on interpreter, inheritance, configuration and hooks. No universal complexity for arbitrary class creation: custom hooks can do arbitrary work. Both lab predicates have constant numbers of operations for the bounded exact integer values; large integer comparison costs are not universally constant. See Module 21 for reliable profiling and Module 27 for implementation internals.

### 14.2 Demonstration M — bounded timing comparison (`m_timing.py`)

```python
from statistics import median
from timeit import repeat

class Configured:
    def __init__(self, limit):
        self.limit = limit
    def accepts(self, n):
        return 0 <= n <= self.limit


def make_type(limit):
    class Dynamic:
        def accepts(self, n):
            return 0 <= n <= limit
    return Dynamic


def ordinary_setup():
    return [Configured(i) for i in range(20)]


def dynamic_setup():
    return [make_type(i)() for i in range(20)]

ordinary, dynamic = ordinary_setup(), dynamic_setup()
assert [x.accepts(5) for x in ordinary] == [x.accepts(5) for x in dynamic]
assert len({type(x) for x in ordinary}) == 1
assert len({type(x) for x in dynamic}) == 20
for label, build in (("configured", ordinary_setup), ("generated", dynamic_setup)):
    samples = repeat(build, repeat=5, number=5)  # 100 class creations at most per repeat
    print(label, "raw repetition seconds:", samples)
    print(label, "median seconds per 20-instance batch:", median(samples) / 5)
print("timing is local evidence, not a portable performance contract")
```

Both branches construct 20 instances per batch and keep the same predicate. The dynamic branch constructs 20 types per batch as well. Five calls per repetition means 100 instances per repetition and 100 generated classes in the dynamic branch per repetition, 500 generated classes across the five timing repetitions plus 20 in the precheck. This is a separate bounded timing experiment; the 100-class cap is per timing repetition, not across the entire benchmark. The timing results are machine-dependent; record raw measurements, runtime and environment. `timeit` normally disables garbage collection during the measurement (and restores its prior enabled state), so the experiment does not represent long-running memory pressure or GC behavior. It measures combined setup only, not method dispatch; it omits the richer validation and ABC used in the lab. No speed threshold is required. Do not assert a fixed ratio or infer RSS from these counts. For a realistic decision, benchmark the actual workload and allocation lifetime separately, using Module 21's methodology. Stop on a resource spike or timeout; release scratch objects by terminating the process. Avoid generating types per inference request.

### 14.3 Decision ladder

| Requirement | Prefer | Why / remaining cost |
|---|---|---|
| One fixed behavior | Ordinary function/class | Explicit and easily typed; minimal indirection. |
| Behavior differs by data | Constructor or composition | One type, explicit configuration; per-instance state. |
| Shared reusable behavior | Base class or composition | Stable declared methods; avoid deep inheritance. |
| Repeated owned-class metadata transformation | Same-class decorator | Localized policy; definition-time side effects and typing still need review. |
| Type identities genuinely matter to a trusted consumer | Bounded class factory | Enables distinct types; lifetime, typing, importability and testing become harder. |
| Need controlled runtime base selection | `types.new_class` if ordinary definitions insufficient | Namespace/metaclass handling; additional complexity. |
| Need class-creation policy across a hierarchy | Investigate subclass hooks/metaclasses in later lessons | Not a reason to introduce them by default. |

For the lab, ordinary instance configuration meets all domain requirements. Distinct generated types are an educational experiment, not a production recommendation. In an ADR, specify the requirement, evidence, rejected alternatives and reversal trigger. Only choose a class factory if a real consumer requires type-level distinctions and the identity/lifecycle and portability contracts are explicitly supported.

## 15. Compatibility, safety and production readiness

| Mechanism | Documented availability / scope | Verification action |
|---|---|---|
| Class decorators | Python 3.0 onward | Trace evaluation and application in actual supported interpreter. |
| `types.new_class` | Python 3.3 onward | Test selected bases, namespace callback and resulting class contract. |
| `__set_name__`, `__init_subclass__` | Python 3.6 onward | Verify ordering for ordinary `type` construction; custom paths may differ. |
| `dataclass` | Python 3.7 onward | Verify constructor/identity and generated methods. |
| `dataclass(slots=True)` | Python 3.10 onward | Verify replacement identity, inherited dictionary and hook interactions. |
| `type[T]` annotation form | Python 3.9 onward for standard collection/type subscription | Use static checks and actual target parsers. |
| `Protocol` in `typing` | Python 3.8 onward | Verify declared interface with a configured checker when available; actual call tests remain mandatory. |
| `inspect` / `pickle` | Public APIs; exact source/signature availability or failure detail may vary | Test actual runtime and separate process when needed. |

The target teaching environment is CPython 3.13 with standard library only. The feature-introduction dates are not a support claim for any application or interpreter. No matrix of other runtimes is established by the examples. Test actual supported versions and OSes, including dependency locks and runtime behavior, before claiming compatibility. Alternative implementations may implement the public semantics without CPython's internal structures; do not infer memory layout or speed from this lesson. A free-threaded build or optional JIT is not required. No global class mutation is safe merely because a GIL exists: publish fully configured types before concurrent use; avoid mutating shared classes at runtime, and design synchronization if you have a real concurrent mutation requirement. This lab does not test concurrent publication or free-threading.

Security and reliability checklist:

- Use only trusted class definitions, bases and callbacks. Do not import a module or resolve a class from an arbitrary supplied name. Do not run arbitrary Python from a config, even if a class factory appears to hide the execution.
- Validate configuration types, ranges and supported modes before construction. An allowlist is an operation policy, not a sandbox.
- Restrict class writes to a fixed documented attribute and owned types; check local or inherited collisions according to the contract. Avoid mutating existing framework or built-in classes. Never attach descriptors from untrusted inputs.
- Be explicit about definition-time side effects. A decorator may run on import and a replacement may trigger additional hooks. Avoid I/O, external state changes and nondeterministic registration inside these examples.
- Limit generation count, avoid unbounded caches, clean up temporary files and processes. Do not log raw class namespaces, captured data, tokens or customer objects.
- Do not unpickle untrusted objects, including serialized model weights of unknown provenance. A class name, signature or subclass relationship does not authorize execution.
- Treat static checking, inspection and behavior tests as complementary evidence. Verify invalid inputs, constructor errors, type identity, alias behavior and recovery.
- Keep generated types out of a public API unless consumers truly need them; document how types are recreated, how configuration is versioned and which compatibility checks remain.

## 16. Real-world engineering applications

These are design scenarios, not claims about specific companies or frameworks. Identify the simplest fit before writing a dynamic implementation.

| Domain | Example requirement | Decision and verification |
|---|---|---|
| Software/backend | Standard metadata on several internal response models | Direct fields or a controlled same-class decorator; test collisions and public constructor shape. |
| Data engineering | Per-column numeric thresholds | One validator with instance configuration; test schema versions, bounds and data contracts. |
| DevOps/platform | Different deployment policy values | Immutable configuration and explicit policy objects, not generating classes for each deployment. Verify reproducible config and rollback. |
| Distributed systems | Worker must reconstruct a validation rule | Send versioned validated data and trusted importable implementation; run cross-process tests rather than relying on local class pickling. |
| ML engineering | Preprocessing validators with different feature limits | Configured instance by default; test numeric boundary behavior and consistent training/inference config. |
| MLOps | Version-tag model evaluation adapters | Explicit metadata and contract tests; consider class decorator only for repeated owned-class policy. No unsafe artifact loading. |
| Generative AI / agents | Different synthetic tool parameter constraints | Explicit schema and authorized operation selection; dynamic type only if a trusted interface specifically requires it. Do not turn an LLM-generated name into executable imports. |
| AI infrastructure | Many inference jobs with different batch limits | Reuse stable class types with bounded config; avoid per-request class construction, measure actual latency and memory. |

**Stage project transfer:** Project 03 (data quality and transformation pipeline) can reuse validated predicates; 06 (reusable Python validation library) can use typed interfaces and stable configuration; 09 (plugin-based task execution engine) can distinguish trusted class identity from explicit registration; 10 (production Python application) can record version and compatibility decisions. Do not edit their source trees here. The Module 26 explicit registry/declarative API lab should generally use explicit functions/classes rather than factories unless its real contract requires them. Subsequent DSL design will parse data, validate and dispatch known operations, not create arbitrary types from text.

## 17. Independent knowledge assessment

Close the lesson and answer without AI or running code first. Then verify predictions with small local scripts and consult the answer guide. These questions test this lesson, not comprehensive metaclass or compiler knowledge.

1. What is a class object, and how does its identity differ from its name?
2. Distinguish a class-based function decorator, a class decorator and a class factory.
3. Trace two stacked class decorators, the body, the name-initialization hook, the subclass hook and instance construction.
4. Why is the simple desugaring `C = decorate(C)` only approximate for decorator syntax?
5. A decorator modifies and returns `cls`. What do existing aliases and instances observe?
6. A replacement class subclasses the original. Does an already existing original instance become an instance of the replacement?
7. Does a class decorator automatically run for subclasses? How can a subclass see its added attribute?
8. Why can `hasattr(instance, "label")` be false even when a descriptor is declared?
9. How do you initialize a trusted descriptor attached after class creation? What risk remains?
10. What is different between `dataclass(cls)` and `dataclass(slots=True)(cls)` regarding identity?
11. Two calls to `make_validator(3)` produce classes with identical qualified names. Must their identities or `isinstance` results match?
12. Why do classes created inside a loop sometimes see the final limit? How can you repair it?
13. What does `types.new_class`'s namespace callback do? Why is it not a source-code execution sandbox?
14. Does `type[ValidatorBase]` guarantee the exact constructor or all dynamically added fields? What complementary tests are needed?
15. Why can `pickle.dumps` fail for an instance of a factory-local class? Does a successful dump prove cross-process reconstruction?
16. Compare a class factory with one configured class for `k` independent bounds. What evidence would justify the factory?
17. Why should the lab reject `True` as an integer limit? Distinguish invalid config from an invalid candidate.
18. A benchmark reports setup time lower for one implementation. What can you conclude, and what cannot you conclude?

### Answer guide — read after the first attempt

1. A class is a runtime object representing a type. Names reference it; several names may refer to one object or distinct objects can share displayed names.
2. The first is a callable class instance used to decorate a function; the second receives a class and returns an object bound to its name; the third returns a class object, possibly newly constructed.
3. Decorator expressions first in source order, class construction/body with ordinary name and subclass hooks, then application inner to outer, name binding and later instance creation if called. Within construction the class body precedes the name/subclass hooks, and name hooks precede the subclass hook.
4. Actual decoration evaluates expressions before class construction and does not first bind the original class to the public name.
5. Aliases still refer to the same class; existing instances using the changed class-level member may observe it, subject to ordinary lookup precedence.
6. No. The old instance retains the original type; a new subclass instance normally satisfies the original base's instance check, not the reverse.
7. No automatic reapplication. Ordinary class inheritance can expose the added attribute.
8. Descriptor lookup may raise an internal `AttributeError`; `hasattr` suppresses that exception as a missing result. Static inspection can distinguish raw presence.
9. Call its known `__set_name__` with owner/name explicitly if required. The call may raise or change state, so prefer class-body declaration and do not assume rollback.
10. Default dataclass returns the same class; the slots option returns a new class.
11. No. Distinct calls executing the class statement can produce distinct types; equality of displayed names does not establish subtype or identity relationships.
12. A loop updates one captured binding. Separate factory invocations provide separate configuration cells.
13. It fills the prepared namespace with ordinary objects. It runs trusted Python and does not restrict effects or safely execute untrusted source.
14. No. It expresses nominal class-object type information; check constructor and method calls, signatures, errors, and actual behavior; use a type checker for static claims.
15. The local class is not normally reachable by its module/qualified name. Dumping in one process does not establish the same name and implementation can be resolved elsewhere.
16. Configured instances share one type; generated types can have more class and method objects and identity/lifetime costs. Require a demonstrated consumer needing distinct type identities and a bounded lifecycle, tests and compatibility policy.
17. `bool` is an `int` subclass; the specified exact-type contract excludes it. Bad configuration raises an exception; a candidate not satisfying the predicate returns `False`.
18. It describes the measured workload/environment only. It does not establish universal speed, memory/RSS, steady-state dispatch, free-threaded behavior or end-to-end application impact.

## 18. Mastery, evidence and curriculum handoff

### 18.1 Independent verification of AI-generated work

Before accepting any generated class transformation, reconstruct the mechanism yourself. Record the proposed contract, independently write at least one holdout negative test not derived from the suggested implementation, inspect definition-time effects and return identity, and verify the actual runtime environment. Ask the AI to explain alternatives only after your first independent attempt. Do not accept claims that a signature or `isinstance` test proves behavior, that a local class is portable across processes, or that class decorators create security boundaries. Inspect diffs for deleted tests, reduced input cases, new dependency imports, arbitrary name lookup, hidden state, silent exception catches or changed constructor signatures. For each change, predict failure on the defective version and pass on the corrected version. Preserve raw evidence. Independently explain or modify every important line without AI. Use the shared review/evidence standards when supplied; do not substitute a model's claim for your own run.

### 18.2 Evidence template and completion gate

Save a learning log with date, actual interpreter/version/build, OS/architecture, exact commands, source file identifiers, expected vs observed outputs, test count and exit code, failing test evidence, restored result, configuration limits, decisions and known limitations. Do not record credentials or unneeded private values. Distinguish documentation-based knowledge, observed results, proposed design decisions and unavailable verification. A missing interpreter, static checker or subprocess must be marked unverified or blocked, not passed. Use stage templates when available; this local checklist is a lesson-level learning aid, not a replacement for an approved stage gate.

- [ ] Explain the class-object/instance distinction and draw the creation/application timeline from memory.
- [ ] Predict and reproduce all standalone demonstrations in Sections 4–10 and the timing comparison, recording actual results.
- [ ] Implement the guided lab independently, pass all thirteen tests and preserve evidence that three controlled faulty variants fail, then restore and rerun.
- [ ] Complete E1–E5 without AI; demonstrate failure paths and explicit alternatives. Record the cross-process check or its actual blocker.
- [ ] Explain why a replacement class affects identity, why late descriptors need initialization, and why generated class metadata does not guarantee importability.
- [ ] Demonstrate correct constructor/method behavior and typed contract reasoning; distinguish static checks actually run from runtime verification.
- [ ] Produce the ADR comparing dynamic types with configured instances. Justify a class factory only if a real consumer requirement supports it.
- [ ] Score at least 15 of 18 on the closed-notes assessment, then correct and reattempt all missed questions. This suggested threshold does not override correctness, security or mandatory evidence failures.
- [ ] Independently defend a negative test, a repaired bug and the design choice. Do not advance with unresolved critical safety or correctness failures.

Completion is learner evidence, not the presence of this file. If you cannot explain the difference between type creation and instance creation or cannot detect invalid configuration, return to Sections 4–7 and repeat the lab. If a required environment check is blocked, document it and resolve it according to the applicable stage standards. Avoid marking a module or stage complete on the basis of this lesson alone.

### 18.3 Next scheduled lesson

[05-init-subclass-and-subclass-registries.md](05-init-subclass-and-subclass-registries.md) will focus on cooperative subclass hooks, registration timing, duplicate handling and lifecycle. The central handoff is that subclass creation hooks normally execute before class decorators are applied to the original new class. Automatic registration is not automatic discovery; explicit registration is still the preferred baseline. Keep the class-creation details of `type()` and metaclasses for 26.06–07. Do not start the next lesson before the applicable learning and curriculum gates are satisfied.
