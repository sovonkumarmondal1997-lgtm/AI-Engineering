# Descriptors and attribute lookup order

**Lesson:** 13.11 · Category position 58/69 · Module position 09/20  
**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C03-Object-Oriented and Advanced Python Programming/`  
**Module:** `13-Advanced-Python-Data-Model-and-Object-Design/`  
**Subcategory:** `SC03-Properties-Descriptors-and-Attribute-Lookup/`  
**File:** `11-descriptors-and-attribute-lookup-order.md`  
**Baseline:** Python 3.13, standard library, synchronous single-threaded examples  
**Suggested study time:** 4–7 hours plus independent implementation and remediation.

## 1. Purpose, prerequisites and learning outcomes

Suppose a local model-evaluation tool has three configuration classes. Each class contains several integer settings that must stay within a known range. In the preceding property lesson, you learned to create a getter and setter for every managed attribute. That approach is excellent when each attribute has different rules. But if ten attributes need exactly the same validation, duplicating ten setters invites inconsistencies. A descriptor allows the reusable policy to be expressed once and installed under several attribute names.

Descriptors are not just a library-design technique. They are part of the mechanism Python uses when resolving an attribute such as `job.run`, `config.batch_size` or `Record.from_text`. Ordinary methods, properties, static methods, class methods and slot attributes all use descriptor behavior. Understanding this mechanism helps you diagnose surprising framework behavior instead of treating it as unexplained magic.

The objective is to predict how ordinary Python attribute access is resolved, design a small reusable field abstraction, and know when *not* to introduce such an abstraction. The examples are standalone educational programs, not an implementation of an ORM, schema framework, tensor runtime or production AI service.

After completing this lesson you should independently be able to:

- Distinguish a descriptor object from the instance that owns the managed state, and explain `__get__`, `__set__`, `__delete__` and `__set_name__`.
- Trace ordinary reads, writes and deletions, distinguishing data descriptors, non-data descriptors, plain class attributes and instance fields.
- Explain how the method resolution order (MRO) selects a class entry, and contrast instance, class and `super()` access.
- Explain function binding, properties, class methods and static methods in terms of descriptors.
- Build reusable validating fields with explicit type and value checks, independent per-instance storage and predictable missing/deletion behavior.
- Debug unexpected shadowing, recursion, misleading `AttributeError` handling, storage collisions and inheritance conflicts.
- Select a plain field, property, descriptor or explicit method based on correctness, readability, cost and interface requirements; defend the choice with tests.

### 1.1 Admission diagnostic and prerequisite bridge

| Earlier topic | Do this without AI before beginning | If you cannot |
|---|---|---|
| M02 object identity, dictionaries and mutability | Draw two instances and a shared class object; predict the effect of changing one dictionary. | Review object references and mutability. |
| M10.02–04 class and instance attributes, method binding | Explain `obj.f()` versus `Class.f(obj)` and `cls` versus `self`. | Revisit the class examples. |
| M10.05–07 composition, inheritance and `super()` | Explain why a child may inherit a field without storing its own copy. | Review ordinary single inheritance. |
| M06 errors and M09 tests | Write a failing test for an invalid integer and distinguish `TypeError`, `ValueError`, `AttributeError`. | Review explicit validation and exception tests. |
| M11.01, M11.09 typing | Explain why `x: int` is not a runtime validator. | Review typing and validation boundaries. |
| M12.04 decorators; M13.06 properties | Explain what `@property` replaces in a class namespace and why a setter stores a differently named field. | Reproduce a simple property. |
| M13.09 MRO | Read `Child.__mro__`; identify the first class defining a named attribute. | Use the bridge in §2.3; return after 13.09. |

The roadmap's learning order places 13.09 and 13.10 before 13.11, while the generation sequence places this file before them. These are distinct schedules. Do not infer mastery from the existence of files. You may complete the ordinary single-inheritance and lookup exercises now; defer the full mastery gate until you can explain MRO and cooperative inheritance from their designated lessons. This file introduces only the MRO facts needed for descriptor resolution. C3 calculations, complex diamonds and cooperative initialization belong to 13.09–10. Full metaclass customization, runtime layout and adaptive optimization belong to C07, not this lesson.

### 1.2 How to study and execute

Use a supported Python 3.13 patch release; verify `python --version` or the appropriate command on your operating system. Work in a disposable directory, outside the curriculum tree. Optionally use `python -m venv .venv` and activate using the instructions from M08. No third-party library, GPU, account, credential, network connection or real dataset is needed. Each fenced `python` block is independently runnable; save it as a temporary `.py` file and run `python filename.py` with the actual filename. The two guided lab blocks include their own `unittest` tests. Do not use `-O` for the demonstrations: some use assertions as test oracles, not as validation. The expected output below each demonstration is a prediction to compare with your run.

Study in this order: define terms → predict lookup → trace the code → run it → change one rule → write a test that detects the defect → restore the code → implement a fresh problem → explain the mechanism without AI. Use small synthetic inputs and never execute untrusted classes merely to inspect them. Stop an unexpectedly recursive script rather than increasing the recursion limit. Retain evidence in your learning workspace and remove temporary files when no longer needed.

## 2. The object and its namespaces

### 2.1 Vocabulary

| Term | Meaning |
|---|---|
| Attribute | A named value obtainable from an object, possibly computed rather than stored. |
| Namespace | A collection mapping names to objects. A normal instance has a dictionary of local fields; a class has its own namespace. |
| Owner class | The class through which a descriptor is accessed; distinguish this from the class that originally declared it. |
| Descriptor | An object whose type provides one or more of the attribute management hooks `__get__`, `__set__`, `__delete__`. |
| Managed instance | The object receiving the attribute behavior, passed separately to a descriptor. |
| Backing storage | Where the actual value is kept, such as a separately named instance field. |
| Binding | Associating a function with a receiver, producing a method that already knows its first argument. |
| Shadowing | Making one name resolve to an entry instead of another same-named entry. |
| MRO | The ordered tuple of classes used when searching the class hierarchy. |

Do not confuse `self` in a descriptor method with `self` in the managed class. If `class Job: batch_size = Field()`, `Field.__get__` receives the Field object as its first argument, and the Job instance (or `None` for ordinary class access) as its second. The class has a reference to the Field; that reference is shared by ordinary instances, not duplicated for each job.

### 2.2 Ordinary class and instance entries

**Block 1 — trace namespace ownership.** Predict the three printed tuples before execution.

```python
class Settings:
    mode = "offline"

    def __init__(self, name: str) -> None:
        self.name = name


a = Settings("A")
b = Settings("B")
a.mode = "test"
print((a.name, a.mode), (b.name, b.mode))
print(vars(a), vars(b))
del a.mode
print(a.mode, Settings.mode)
```

Expected:

```text
('A', 'test') ('B', 'offline')
{'name': 'A', 'mode': 'test'} {'name': 'B'}
offline offline
```

The class name `Settings` refers to a class object. `a` and `b` refer to independent instances. The class dictionary still maps `mode` to `offline`. The assignment to `a.mode` adds a local entry; deletion removes only that local entry, revealing the class default again. `vars(Settings)` returns a read-only mapping proxy over the class namespace; use class assignment to change it deliberately, not direct writes to that proxy. Not every instance has a dictionary: the slot lesson will explain the alternatives. For now assume ordinary instances that have a normal `__dict__`.

```text
Settings (class)
  namespace: mode -> "offline", __init__ -> function
       ^                   ^
       | type              | type
       a                   b
  local: name -> "A"    local: name -> "B"
         mode -> "test"
```

An attribute lookup is a search plus possible execution. A dictionary lookup by itself just retrieves a reference. If the result is a descriptor, Python may call its hook to obtain the public value. For this reason, `obj.name` is not always equivalent to `vars(obj)["name"]`.

### 2.3 The minimum MRO you need today

Each class has a precomputed search order, visible through `__mro__`. For `class Child(Base): ...`, without other bases or unusual metaclass behavior, it is `Child, Base, object`. Python finds the **first matching class entry** on that path. It then decides whether that entry is a descriptor and how it competes with the instance dictionary. It does not search every base for a data descriptor after finding a nearer ordinary entry. This distinction will matter in §4.

For a simple hierarchy:

```text
Child -> Base -> object
  |       |
  flag    flag
  "new"   descriptor
```

If the child defines `flag`, its entry wins the class search. The inherited descriptor is no longer the candidate for ordinary `child.flag` resolution. An explicit `super()` lookup can reach it by searching beyond the appropriate starting class; this is not a second ordinary instance lookup. Avoid memorizing an invented rule such as "Python always prefers every data descriptor anywhere in the hierarchy." Read the actual MRO instead. The full algorithm that constructs a multiple-inheritance MRO is taught in 13.09.

## 3. The descriptor protocol from first principles

### 3.1 A descriptor that computes a value

Suppose a job stores the requested record count and you want a public `estimated_bytes` value. Each record is assumed to occupy exactly 16 bytes in this *synthetic estimate*, not in Python memory. The estimate should change when the count changes.

**Block 2 — `__get__` and the two receivers.**

```python
class ByteEstimate:
    def __get__(self, instance, owner=None):
        if instance is None:
            return self
        return instance.records * 16


class Job:
    estimated_bytes = ByteEstimate()

    def __init__(self, records):
        self.records = records


a, b = Job(3), Job(5)
print(a.estimated_bytes, b.estimated_bytes)
print(Job.estimated_bytes is vars(Job)["estimated_bytes"])
a.records = 7
print(a.estimated_bytes, b.estimated_bytes)
print(vars(a))
```

Expected:

```text
48 80
True
112 80
{'records': 7}
```

The class dictionary stores one descriptor, not an integer for every job. On reading `a.estimated_bytes`, ordinary lookup finds the descriptor, passes `a` and `Job`, and receives 48. The descriptor can use the object's other fields. Reading through `Job` passes `None` in place of an instance. Returning the descriptor itself in that branch is a useful convention for inspection and class-level configuration; it is not obligatory. A descriptor may instead return a different class-level value.

The following conceptual call describes this example: `vars(Job)["estimated_bytes"].__get__(a, Job)`. It is not an exact universal rewrite for all attribute expressions. A custom `__getattribute__`, a different owner, or an instance field can alter the outcome. Direct invocation of a hook is also different from asking Python to select and invoke it.

This example has deliberately minimal input assumptions. A real estimated-byte API needs validated counts and a correct measurement model. Multiplication here is ordinary integer arithmetic, not a memory benchmark.

### 3.2 Hook responsibilities and signatures

| Hook on descriptor type | Called for | Arguments after descriptor `self` | Design contract |
|---|---|---|---|
| `__get__(self, instance, owner=None)` | Read | Managed instance or `None`; relevant class | Return the public value or raise a meaningful exception. |
| `__set__(self, instance, value)` | Assignment to managed instance name | Instance and proposed value | Validate then commit; return value is not assigned by Python. Conventionally returns `None`. |
| `__delete__(self, instance)` | Deletion of managed instance name | Instance | Remove/reset state if supported; otherwise raise `AttributeError`. Conventionally returns `None`. |
| `__set_name__(self, owner, name)` | Class creation notification | Declaring class and attribute name | Record binding metadata; conventionally returns `None`. |

The first three define descriptor behavior. `__set_name__` is a related class creation hook, not itself sufficient to turn an object into a descriptor. It can be used by objects that have none of the three access hooks. The access hooks are recognized through the type of the candidate descriptor. Simply placing a callable named `__get__` in an individual object's dictionary does not generally establish implicit descriptor behavior.

Use `TypeError` for an invalid input type, `ValueError` for an unacceptable value of an allowed type, and `AttributeError` for a missing/unavailable attribute or unsupported assignment/deletion. The exact contract depends on the abstraction; do not catch every exception and convert it to `AttributeError`, because doing so can hide defects in ordinary lookup.

### 3.3 Reusable validation and automatic name notification

Consider two nonnegative settings: retry count and record limit. They need the same field policy but separate storage. A reusable descriptor needs to learn which field it manages. Since Python calls `__set_name__` when the class is created, the descriptor can derive a private-by-convention storage name from the public name.

**Block 3 — the roadmap's nonnegative validation example, expanded to two fields and two instances.**

```python
class Nonnegative:
    def __set_name__(self, owner, name):
        self.storage = "_" + name

    def __get__(self, instance, owner=None):
        if instance is None:
            return self
        return getattr(instance, self.storage)

    def __set__(self, instance, value):
        if type(value) is not int:
            raise TypeError("expected an integer")
        if value < 0:
            raise ValueError("expected a nonnegative integer")
        setattr(instance, self.storage, value)


class Limits:
    retries = Nonnegative()
    records = Nonnegative()


a, b = Limits(), Limits()
a.retries, a.records = 2, 30
b.retries, b.records = 1, 90
try:
    a.retries = -1
except ValueError:
    print("invalid update rejected")
print(a.retries, a.records, b.retries, b.records)
print(vars(a), vars(b))
```

Expected:

```text
invalid update rejected
2 30 1 90
{'_retries': 2, '_records': 30} {'_retries': 1, '_records': 90}
```

Here `type(value) is int` is a deliberate contract: only built-in integers, excluding Boolean values and integer subclasses. If your application intends to accept subclasses, document and test that alternative. There is no implicit string-to-integer conversion. The example permits uninitialized instances until callers assign both fields; the guided lab improves this by explicitly initializing required state. Never publish an incompletely initialized domain object as if it satisfied its invariant.

```text
Limits.__dict__
  retries -> Nonnegative(storage="_retries")
  records -> Nonnegative(storage="_records")
                  | shared behavior (one descriptor per field)
                  v
    a.__dict__                          b.__dict__
    _retries: 2                         _retries: 1
    _records: 30                        _records: 90
```

A descriptor instance holds **policy metadata**, not the business value of every managed instance. Each field should normally be declared using its own descriptor object. Sharing a single descriptor across two names overwrites its stored name unless it is specifically designed to support that use. Sharing one across unrelated classes has the same risk. Inherited use of a field by a subclass is different: the declaration is still the original class entry, and the inherited field can manage the subclass instances. Store runtime values in their owning instances rather than retaining a global dictionary of strong references to them. Otherwise object lifetime and memory growth become difficult to reason about.

### 3.4 Class creation, late installation and declaration identity

`__set_name__` (introduced in Python 3.6) runs during creation of the declaring class, for entries in the new class namespace. Inheritance alone does not repeat the notification. If a descriptor is installed later through class assignment, ordinary assignment does not automatically notify it; a framework choosing late installation must explicitly handle notification and failure. Prefer class-body declarations in ordinary application code. A descriptor intended only for one name can reject accidental reuse during class creation.

**Block 4 — observe notification timing.**

```python
calls = []


class Marker:
    def __set_name__(self, owner, name):
        calls.append((owner.__name__, name))

    def __get__(self, instance, owner=None):
        return self


class Base:
    mark = Marker()


class Child(Base):
    pass


print(calls)
late = Marker()
Child.extra = late
print(calls)
late.__set_name__(Child, "extra")
print(calls)
print(Child.mark is Base.mark)
```

Expected:

```text
[('Base', 'mark')]
[('Base', 'mark')]
[('Base', 'mark'), ('Child', 'extra')]
True
```

The descriptor's declaration class is Base, but on `Child().mark` the owner supplied to the hook is ordinarily Child. The hook may use that distinction for subclass-aware behavior; don't assume the owner is always the original declaration class. Class-level reassignment such as `Base.mark = something_else` normally replaces the class entry rather than calling `Marker.__set__` (unless class assignment is itself controlled by a metaclass). Therefore a data descriptor is not protection against code with permission to modify the class. Keep dynamic class modification out of ordinary domain modeling.

## 4. Attribute lookup, precedence and mutation

### 4.1 Data and non-data descriptors

A descriptor that defines `__set__` or `__delete__` is classified as a **data descriptor**. A descriptor providing only `__get__` is non-data. A property is a data descriptor even if no setter was supplied: the property type still provides an assignment hook that raises when writing is unsupported. A Python function is a non-data descriptor. These categories govern conflicts with instance-level fields; the mere presence of a descriptor does not tell you which one it is.

The usual lookup diagram assumes the selected data descriptor also supplies a getter. The rare write-only or delete-only case is considered in §4.4. Class namespaces may also contain non-descriptor objects, such as a literal number.

### 4.2 Ordinary instance read, step by step

For `obj.x` with ordinary instance attribute access and an ordinary instance dictionary:

1. Determine `type(obj)` and find the first class namespace entry named `x` in its MRO. Remember the candidate; do not keep scanning for a more powerful descriptor.
2. If that candidate has a getter and a set/delete hook, invoke its getter. A data descriptor with a getter takes priority over a same-named instance entry.
3. Otherwise, check the instance dictionary for `x`. Return the stored value if present (even if it is `None`).
4. If the candidate has a getter, invoke it as a non-data descriptor. Otherwise return the candidate itself if found.
5. If no value is found, ordinary `__getattribute__` raises `AttributeError`. The dot access mechanism can then call `__getattr__` if defined. An `AttributeError` raised within a getter can also activate the fallback. Other exception types are not ordinary missing-attribute signals.

```text
obj.x
  |
  +--> first named class entry along type(obj).__mro__
          |
          +--> data descriptor with getter? -- yes --> invoke getter
          |                                              |
          |                                       returns or raises
          +--> otherwise look in instance dictionary
                     |
                     +--> found? --> return instance value
                     +--> missing --> class getter? --> invoke
                                     plain class entry? --> return
                                     no entry? --> AttributeError

Dot lookup receiving AttributeError -> __getattr__ if defined.
```

This is a semantic model for ordinary access, not a transcription of interpreter C code. `__getattribute__` can override it; interpreter caches may accelerate it without changing the documented observable contract. Step 5 is not an extra search of later bases when a selected descriptor raises. The selected getter's exception is the result of that lookup path.

**Block 5 — precedence experiment.**

```python
class Default:
    def __get__(self, instance, owner=None):
        if instance is None:
            return self
        return "default"


class Managed:
    def __get__(self, instance, owner=None):
        if instance is None:
            return self
        return instance._managed

    def __set__(self, instance, value):
        instance._managed = value


class Demo:
    plain = "class"
    default = Default()
    managed = Managed()


d = Demo()
d.managed = "validated storage"
vars(d).update(plain="local plain", default="local default", managed="decoy")
print(d.plain, d.default, d.managed)
del d.default
print(d.default)
print(Demo.default is vars(Demo)["default"])
print(Demo.managed is vars(Demo)["managed"])
```

Expected:

```text
local plain local default validated storage
default
True
True
```

| Read | First class entry | Same-name instance entry? | Result |
|---|---|---|---|
| `d.plain` | Plain string | Yes | Instance string. |
| `d.default` | Non-data descriptor | Yes | Instance string. |
| `d.managed` | Data descriptor with getter | Yes | Descriptor reads `_managed`. |
| `d.default` after deletion | Non-data descriptor | No | Descriptor computes default. |

Direct dictionary mutation in this experiment intentionally creates a conflicting name for demonstration. It is not a recommended application update path. It also proves only that the data descriptor wins against a public-name decoy; a caller who modifies `_managed` directly can still violate a field policy. Internal naming conventions are not a security barrier.

### 4.3 Writes and deletions are separate operations

For normal `obj.x = value`, Python's default assignment mechanism checks for a managing data descriptor on the class hierarchy. If the selected candidate implements assignment, it delegates the write; a data descriptor without a setter can reject the operation instead of silently creating a local field. Otherwise a normal instance with a dictionary stores the entry locally. Similarly `del obj.x` delegates to a managing deletion hook when appropriate, or removes the local entry. It does not normally delete an inherited class attribute. An unsupported operation or missing local attribute can raise `AttributeError`. Custom `__setattr__` and `__delattr__` may alter these rules.

A non-data descriptor can be masked by assigning an instance attribute. Deleting the local override restores its computed or default behavior. For a data descriptor, `del obj.x` may remove the backing field and leave the class declaration intact. Decide whether a required field is deletable; preventing deletion is often necessary to preserve invariants. `__delete__` is attribute deletion, not object destruction or garbage collection.

**Block 6 — read-only property and managed deletion.**

```python
class OptionalLabel:
    def __get__(self, instance, owner=None):
        if instance is None:
            return self
        return instance._label

    def __set__(self, instance, value):
        instance._label = value

    def __delete__(self, instance):
        del instance._label


class Record:
    label = OptionalLabel()

    @property
    def kind(self):
        return "record"


r = Record()
r.label = "A"
print(r.label, r.kind)
del r.label
print(hasattr(r, "label"))
try:
    r.kind = "other"
except AttributeError:
    print("kind cannot be assigned")
vars(r)["kind"] = "decoy"
print(r.kind)
```

Expected:

```text
A record
False
kind cannot be assigned
record
```

Here deletion of the label removes `_label`; a later getter raises `AttributeError` because storage is absent. The example's label setter has no validation yet; §8 implements a real contract. The property `kind` rejects writes but does not make the entire record immutable. `hasattr` runs lookup, including descriptor behavior, and reports `False` for an `AttributeError`; it is not a passive inspection operation.

### 4.4 Edge case: a setter without a getter

A class entry can define `__set__` without implementing `__get__`. It remains a data descriptor for assignment classification, but it has no read hook to prioritize. If an ordinary instance has a same-named dictionary entry, reading can return that entry; otherwise normal lookup returns the descriptor object. This is one reason to state the data-descriptor read precedence with its getter assumption. Such write-only behavior is rarely a useful public attribute contract.

**Block 7 — separate read and write dispatch.**

```python
class WriteOnly:
    def __set__(self, instance, value):
        instance.received = value


class Sink:
    target = WriteOnly()


s = Sink()
s.target = 7
print(s.received, s.target is vars(Sink)["target"])
vars(s)["target"] = "local read"
print(s.target)
s.target = 8
print(s.received, s.target)
```

Expected:

```text
7 True
local read
8 local read
```

Write dispatch still reaches the setter after a local read entry appears. Do not build confusing write-only APIs unless their interface contract requires them; an explicit method such as `sink.accept(value)` is clearer in most cases.

## 5. Inheritance, class lookup, binding and introspection

### 5.1 MRO and the first class entry

**Block 8 — override versus inherited descriptor; `super()` lookup bridge.**

```python
class Field:
    def __get__(self, instance, owner=None):
        if instance is None:
            return self
        return owner.__name__ + ":managed"

    def __set__(self, instance, value):
        raise AttributeError("read only")


class Base:
    value = Field()


class Inherited(Base):
    pass


class Override(Base):
    value = "child class entry"

    def base_value(self):
        return super().value


print([c.__name__ for c in Override.__mro__])
print(Inherited().value)
o = Override()
o.value = "local override"
print(o.value, o.base_value())
del o.value
print(o.value)
```

Expected:

```text
['Override', 'Base', 'object']
Inherited:managed
local override Override:managed
child class entry
```

For `Inherited`, the selected class entry is in Base; the owner passed to `__get__` is Inherited. For Override, the class search stops at its plain `value`; the local entry wins over that plain value. `super()` inside `Override.base_value` searches after Override along the receiver's MRO and invokes the Base descriptor, bound to `o`. It does not use `o.__dict__["value"]` first. The owner observed here is Override. For this lesson, read and trace the actual MRO; do not extrapolate this simple hierarchy to every exotic metaclass or custom `super` scenario. In 13.09 you will calculate more complex MROs and learn why direct parent calls can break cooperation.

Design consequence: a subclass that replaces a validated writable field with a plain attribute can silently remove the validation policy. Only override if you can maintain the promised behavioral contract. Test both the base and subclass, including invalid assignments and expected class access. Inheriting a descriptor does not by itself verify substitutability.

### 5.2 Class-level access is not instance-level access

For `C.x`, C is itself an object, typically an instance of the metaclass `type`. Normal `type.__getattribute__` handles this lookup. In the common case, it searches C's class hierarchy and, if the selected entry there has a getter, invokes it with `(None, C)` after the descriptor receiver. It does not use a regular C-instance dictionary as an intermediate step the way `obj.x` does. There is also a metaclass hierarchy: a data descriptor with a getter found there can take precedence over a class entry; if a class-hierarchy entry is absent, an appropriate metaclass entry may be used. A metaclass descriptor invoked for C sees C as its managed instance. A non-data metaclass descriptor can be overridden by a class-hierarchy entry. Custom metaclasses can change the mechanism. This is enough awareness for this module; metaclass creation/dispatch and conflicts are deferred to M26.

| Access | Usual receiver passed to a getter | Owner in the simple examples |
|---|---|---|
| `obj.field` | `obj` | `type(obj)` |
| `C.field` found on C's hierarchy | `None` | C |
| `super().field` inside a normal instance method | Original instance | Receiver class in the demonstrated hierarchy |
| `C.field` found on ordinary metaclass hierarchy | C | `type(C)` |
| `vars(C)["field"]` for own entry | No managed access hook invoked by dictionary retrieval | None |

**Block 9 — class versus metaclass precedence (small orientation experiment).**

```python
class Meta(type):
    @property
    def status(cls):
        return "metaclass:" + cls.__name__


class Config(metaclass=Meta):
    status = "class-level entry"


print(Config.status)
print(Config().status)
print(vars(Config)["status"])
```

Expected:

```text
metaclass:Config
class-level entry
class-level entry
```

The property in Meta has data-descriptor precedence for class-object access. Config's instances use Config's own class hierarchy, not Meta's attribute dictionary. Do not add a custom metaclass simply to solve routine field validation; the example demonstrates the distinction and nothing more.

### 5.3 Why methods automatically receive `self`

A function defined in a class is a function object stored in that class's namespace. Its type supplies a getter that can bind a receiver. On `obj.method`, normal lookup retrieves the function candidate and produces a bound method unless a local entry shadows it. The bound method stores the underlying function and receiver and uses that receiver when called. On ordinary class access the function is available without binding an instance. A staticmethod wrapper yields the wrapped function without injecting a receiver; a classmethod wrapper binds the relevant class. A property wraps accessor functions and performs access through its own data descriptor behavior.

**Block 10 — inspect binding.**

```python
class Parser:
    def parse(self, text):
        return text.upper()

    @classmethod
    def kind(cls):
        return cls.__name__

    @staticmethod
    def clean(text):
        return text.strip()

    @property
    def version(self):
        return 1


class ChildParser(Parser):
    pass


p = ChildParser()
f = vars(Parser)["parse"]
bound = p.parse
print(bound.__self__ is p, bound.__func__ is f)
print(bound("ab"), f(p, "ab"))
print(p.kind(), ChildParser.kind(), p.kind.__self__ is ChildParser)
print(p.clean(" X "), ChildParser.clean(" X "))
print(Parser.version is vars(Parser)["version"], p.version)
p.parse = lambda text: "override:" + text
print(p.parse("ab"))
```

Expected:

```text
True True
AB AB
ChildParser ChildParser True
X X
True 1
override:ab
```

The final assignment replaces the normal instance lookup result, not the class function. A callable placed directly in an ordinary instance dictionary is returned without automatic method binding by this lookup path. The lambda expects one argument and receives one. If you assign a two-argument function intended to accept `self` directly to an instance, it will not acquire `self` merely because it has a method-like name. Real application interfaces should avoid such per-instance monkey patching unless explicitly designed for it.

### 5.4 `__getattribute__` and `__getattr__`

`__getattribute__` mediates ordinary explicit attribute reads. The default implementation handles the lookup rules above. A custom implementation that delegates to `super().__getattribute__(name)` normally preserves inherited behavior; one that returns a value directly can bypass descriptors. Referencing `self.x` inside a custom `__getattribute__` can call it again and cause recursion. Prefer narrow hooks over sweeping overrides.

`__getattr__` is a fallback for an attribute access that raises `AttributeError`, not the initial lookup for every name. Calling `object.__getattribute__(obj, name)` directly executes that implementation without the automatic dot-access fallback. Explicit method calls can still invoke a getter and raise an error. Implicit special-method dispatch such as `len(obj)` generally uses the type-level protocol and is not equivalent to ordinary dot lookup of `obj.__len__`; revisit 13.04 and 13.07 if this is surprising.

**Block 11 — fallback and a misleading missing attribute.**

```python
class Probe:
    @property
    def broken(self):
        raise AttributeError("internal field missing")

    @property
    def unavailable(self):
        raise ValueError("invalid calculation")

    def __getattribute__(self, name):
        if name == "intercepted":
            return "direct"
        return super().__getattribute__(name)

    def __getattr__(self, name):
        if name in ("missing", "broken"):
            return "fallback:" + name
        raise AttributeError(name)


p = Probe()
print(p.intercepted, p.missing, p.broken)
try:
    object.__getattribute__(p, "broken")
except AttributeError as exc:
    print(str(exc))
try:
    print(hasattr(p, "unavailable"))
except ValueError:
    print("calculation error propagated")
print(hasattr(p, "unknown"))
```

Expected:

```text
direct fallback:missing fallback:broken
internal field missing
calculation error propagated
False
```

The deliberate defect is that `broken` appears to have a legitimate fallback value. A broadly implemented `__getattr__` can hide a getter bug, and `getattr(obj, name, default)` or `hasattr` may also hide an `AttributeError` that originated inside a getter. Prefer explicit known virtual names and propagate real failures with the appropriate exception. Do not use `hasattr` as validation when accessing a property may run a costly or stateful computation.

### 5.5 Debug without unnecessarily executing a getter

Use `vars(type(obj))` for the direct class dictionary (it excludes inherited entries) and inspect each class in the MRO. For ordinary instances, `vars(obj)` reveals local backing fields. `inspect.getattr_static(obj, name)` is useful when you want the raw candidate without normal dynamic lookup and without deliberately invoking a descriptor getter or `__getattr__`. It may return a descriptor object, not the public value; some objects with shadowed instance dictionaries, extension types or dynamic attributes have limitations. It is not a security sandbox and is not authorization to inspect or execute untrusted code.

**Block 12 — a small side-effect counter.**

```python
from inspect import getattr_static


class Probe:
    def __init__(self):
        self.reads = 0

    @property
    def result(self):
        self.reads += 1
        return 42


p = Probe()
raw = getattr_static(p, "result")
print(isinstance(raw, property), p.reads)
print(getattr(p, "result"), p.reads)
print(hasattr(p, "result"), p.reads)
```

Expected:

```text
True 0
42 1
True 2
```

The counter is deliberately visible instrumentation, not a recommended surprise side effect in a production property. Diagnostic tools should avoid invoking ordinary access just to list fields. A passive candidate is not proof that accessing the name will succeed. Always check the public behavior separately in a controlled test.

## 6. Design reusable attribute policies, not hidden services

### 6.1 Storage choices, invariants and lifecycle

A descriptor has two responsibilities: its policy for a given attribute and the dispatch hooks that enforce the policy. A class still owns the meaning of its fields and any relationship between them. For example, independent checks `0 <= correct <= 100` and `0 <= total <= 100` do not enforce `correct <= total`. Reuse scalar validation for local constraints; validate relational updates in an explicit domain operation. Avoid publishing partial changes when a second value fails validation. Construct an entire validated pair and then replace the state under a documented single-threaded policy; real shared concurrent state requires synchronization beyond this lesson.

| Storage choice | Appropriate use | Risks and limits |
|---|---|---|
| Distinct field in ordinary instance dictionary | Simple reusable validation; labs here | Name collisions, direct internal mutation, requires a usable instance dictionary. |
| Separate backing attribute with `getattr`/`setattr` | Ordinary attributes or explicitly compatible slot storage | Can trigger another hook or custom lookup; recursion if backing name matches public name. |
| Weak-key external map | Special case where modifying the instance is undesirable | Weak-reference and hash/equality requirements, key lifetime/identity subtleties, possible retained values; defer to weakref and lifecycle lessons. |
| Value on descriptor itself | Intentional class-wide policy or shared metadata only | Incorrect if per-instance business state; common data leakage defect. |
| Database/network/resource lookup | An explicit method or service interface is usually preferable | Hidden latency, exceptions, authentication and resource ownership are surprising for attribute syntax. |

The labs require ordinary instances with a writable dictionary, reserve backing names, and forbid rebinding the descriptor in a second declaration. They do not promise support for every slotted type, custom metaclass, malicious subclass or custom `__getattribute__`. The storage key prefix reduces accidental collisions; it does not make them impossible. In a real library document reserved keys and include inherited-field collision tests. Do not invent a general validation framework for a single field. A two-line plain attribute or one property may be the right architecture.

### 6.2 Typed contract versus runtime contract

For a descriptor exposing an `int` on instances and the field object on classes, the return types differ with the second argument. Overloads can express these two access forms to a static checker. `Self` describes the descriptor's own type. The implementation still must handle `instance is None` correctly. Annotations and overloads do not enforce actual input values. In a runtime validation boundary the setter can accept `object` and reject wrong types explicitly. This broad setter annotation deliberately does not promise a static error for assigning a string: the runtime validator is the boundary. A narrower setter annotation may assist trusted typed callers; it is not a replacement for runtime validation.

We will use standard library `typing.overload` and `Self` (available since Python 3.11) in the first lab. A minimal `FieldHost` base class distinguishes host instances from `None` in the overload signatures; it is an explicit typing and storage contract, not an automatic validation mechanism. Review M11.03–04 if overload signatures are unfamiliar. The implementation returns `Self | int` at runtime, and the two overloads describe the intended class/instance access. Checker behavior for descriptor access is tool-dependent; verify with an actual installed compatible checker, rather than asserting that an annotation guarantees inference. Use `object` for unknown boundary inputs and explicit checks; do not add casts or broad ignores just to silence diagnostics.

## 7. Guided lab A — reusable bounded integer field

**Difficulty:** intermediate. **Purpose:** implement a descriptor that validates several fields across a model, preserves valid state after failures, and separates declaration metadata from values. **Prerequisites:** §§2–6, M06 errors, M09 testing, M11 overload basics. **Tools:** Python 3.13 and `unittest`; optional static checker in §14. No dependencies, network or external resources.

### 7.1 Requirements before code

Build a synthetic evaluation configuration containing a batch size and retry limit. Do not estimate GPU capacity from these values; they are only demonstration bounds. Use one `BoundedInt` implementation, one instance per field declaration. No shared value storage. The managed host inherits a small `FieldHost` base class, has a normal writable dictionary and no conflicting reserved backing keys. It is single-threaded. `EvaluationConfig(batch_size, retries)` must either initialize both required public fields or raise; it must not expose partially initialized state to other code. Subclasses may inherit the declarations but must honor the same contract.

| Contract ID | Requirement |
|---|---|
| INT-01 | Batch size is a built-in int in [1, 256]; retries in [0, 5]. Bound checks include both endpoints. |
| INT-02 | Boolean, float, string and `None` inputs raise `TypeError`; out-of-range integers raise `ValueError`. |
| INT-03 | A rejected update leaves both prior values unchanged. |
| INT-04 | Two instances and two fields are isolated. |
| INT-05 | Class access returns the descriptor; instance access returns the integer. An inherited declaration remains usable. |
| INT-06 | A public-name decoy in the instance dictionary does not hide the descriptor's getter. |
| INT-07 | Missing required backing storage raises `AttributeError`; required fields cannot be deleted through the public name. |
| INT-08 | Descriptor bounds are validated at declaration; accidental reuse under another name is rejected. |
| INT-09 | The policy has no per-instance registry or hidden I/O; per-field storage grows with instances, not with reads. |

The public API is `config.batch_size`, `config.retries` and class-level field inspection. For input `(32, 2)`, expected public state `(32, 2)`; changing batch size to 64 yields `(64, 2)`; changing retries to 6 raises and leaves `(64, 2)`. The explicit input contract does not allow implicit conversion. Bound objects are small configuration integers; an exact integer check plus comparisons is sufficient. No custom equality or hashing is added. If a real configuration must be immutable or hashable, use the decisions from 13.02 rather than assuming a descriptor provides those guarantees.

### 7.2 Decomposition and implementation plan

1. Validate the descriptor's own minimum/maximum configuration at creation.
2. Record the reserved backing key during class creation. Reject reuse rather than silently rebinding it. Ordinary subclass inheritance does not repeat this hook.
3. Implement `__get__`: class access returns the field, instance access retrieves a value from local storage; missing storage must raise `AttributeError`, not a raw dictionary `KeyError`.
4. Implement `__set__`: determine the storage key, check type and range, then write once. Avoid `setattr(instance, public_name, value)` because it would call the same descriptor again.
5. Implement `__delete__` to reject deletion of a required field. Initialize both fields in the host constructor.
6. Run independent tests for valid behavior, isolation, failure, metadata, inheritance and reserved-name conflict. Tests should derive expected behavior from the contract, not from implementation internals.

**Block 13 — complete guided implementation and tests.** Save as `bounded_field_lab.py` in your temporary workspace. Read and predict before running.

```python
from typing import Self, overload
import unittest


class FieldHost:
    """Marker base for ordinary dict-backed descriptor hosts."""


class BoundedInt:
    """Single-declaration integer field for FieldHost instances."""

    def __init__(self, minimum: int, maximum: int) -> None:
        if type(minimum) is not int or type(maximum) is not int:
            raise TypeError("bounds must be integers")
        if minimum > maximum:
            raise ValueError("minimum exceeds maximum")
        self._minimum = minimum
        self._maximum = maximum
        self._key: str | None = None

    def __set_name__(self, owner: type[object], name: str) -> None:
        if self._key is not None:
            raise ValueError("field already bound to a declaration")
        self._key = "_bounded_field_" + name

    def _storage_key(self) -> str:
        if self._key is None:
            raise RuntimeError("field must be declared on a class")
        return self._key

    @overload
    def __get__(self, instance: None, owner: type[object] | None = None) -> Self: ...

    @overload
    def __get__(self, instance: FieldHost, owner: type[object] | None = None) -> int: ...

    def __get__(self, instance: FieldHost | None, owner: type[object] | None = None) -> Self | int:
        if instance is None:
            return self
        key = self._storage_key()
        storage = vars(instance)
        if key not in storage:
            raise AttributeError("required field is not initialized")
        value: object = storage[key]
        if type(value) is not int:
            raise TypeError("invalid backing value")
        if not self._minimum <= value <= self._maximum:
            raise ValueError("backing value out of range")
        return value

    def __set__(self, instance: FieldHost, value: object) -> None:
        key = self._storage_key()
        if type(value) is not int:
            raise TypeError("expected built-in int")
        if not self._minimum <= value <= self._maximum:
            raise ValueError("integer outside field bounds")
        vars(instance)[key] = value

    def __delete__(self, instance: FieldHost) -> None:
        raise AttributeError("required field cannot be deleted")


class EvaluationConfig(FieldHost):
    batch_size = BoundedInt(1, 256)
    retries = BoundedInt(0, 5)

    def __init__(self, batch_size: int, retries: int) -> None:
        self.batch_size = batch_size
        self.retries = retries


class ConfigTests(unittest.TestCase):
    def test_initialization(self):
        c = EvaluationConfig(32, 2)
        self.assertEqual((c.batch_size, c.retries), (32, 2))

    def test_inclusive_bounds(self):
        c = EvaluationConfig(1, 0)
        self.assertEqual((c.batch_size, c.retries), (1, 0))
        c.batch_size, c.retries = 256, 5
        self.assertEqual((c.batch_size, c.retries), (256, 5))

    def test_invalid_types(self):
        c = EvaluationConfig(32, 2)
        for bad in (True, False, 1.0, "3", None):
            with self.subTest(bad=bad):
                with self.assertRaises(TypeError):
                    c.batch_size = bad
                self.assertEqual(c.batch_size, 32)

    def test_invalid_values(self):
        c = EvaluationConfig(32, 2)
        for bad in (0, 257, -1):
            with self.assertRaises(ValueError):
                c.batch_size = bad
            self.assertEqual((c.batch_size, c.retries), (32, 2))
        with self.assertRaises(ValueError):
            c.retries = 6
        self.assertEqual(c.retries, 2)

    def test_invalid_constructor(self):
        with self.assertRaises(ValueError):
            EvaluationConfig(0, 2)
        with self.assertRaises(ValueError):
            EvaluationConfig(32, 6)

    def test_instance_and_field_isolation(self):
        a, b = EvaluationConfig(32, 2), EvaluationConfig(64, 3)
        a.batch_size = 8
        self.assertEqual((a.batch_size, a.retries), (8, 2))
        self.assertEqual((b.batch_size, b.retries), (64, 3))

    def test_class_access_and_inheritance(self):
        class Specialized(EvaluationConfig):
            pass

        self.assertIsInstance(EvaluationConfig.batch_size, BoundedInt)
        self.assertIs(Specialized.batch_size, EvaluationConfig.batch_size)
        self.assertEqual(Specialized(8, 1).batch_size, 8)

    def test_data_descriptor_precedence(self):
        c = EvaluationConfig(32, 2)
        vars(c)["batch_size"] = 999
        self.assertEqual(c.batch_size, 32)

    def test_required_deletion_rejected(self):
        c = EvaluationConfig(32, 2)
        with self.assertRaises(AttributeError):
            del c.batch_size
        self.assertEqual(c.batch_size, 32)

    def test_uninitialized(self):
        c = object.__new__(EvaluationConfig)
        with self.assertRaises(AttributeError):
            _ = c.batch_size

    def test_declaration_errors(self):
        with self.assertRaises(TypeError):
            BoundedInt(True, 5)
        with self.assertRaises(ValueError):
            BoundedInt(5, 0)
        field = BoundedInt(0, 5)
        with self.assertRaises(ValueError):
            class Invalid(FieldHost):
                first = field
                second = field


if __name__ == "__main__":
    unittest.main(verbosity=2)
```

Expected: 11 tests pass. Actual test output includes the environment-dependent timing. On CPython 3.13 the deliberate duplicate declaration raises the original `ValueError` during class creation, with a diagnostic note identifying the failing `__set_name__` call. The test checks the exception type, not the note or message. Verify class-creation exception diagnostics on other interpreter versions rather than depending on their exact formatting. The production interface should not depend on intentionally bypassing `__init__`; the uninitialized test is a controlled boundary probe only.

### 7.3 Walk through the important paths

For `EvaluationConfig(32, 2)`, the class already contains two field objects. `batch_size = 32` in the initializer invokes the first descriptor's setter, and that setter writes `_bounded_field_batch_size` in the new instance's dictionary. The second field writes a different key. If a constructor argument fails, the constructor does not return the instance to the caller. This example does not register or publish the object during initialization. A later assignment of 257 checks the range before storage, raising `ValueError`; no public field is modified. The returned integer on read is a normal immutable built-in value. The getter also checks backing type/range as a small defensive diagnostic; it is not a security guarantee against arbitrary internal modification.

| Event | Selected field | Local state before | Outcome |
|---|---|---|---|
| `c.batch_size = 32` | batch descriptor | empty on initialization | stores batch 32 |
| `c.retries = 2` | retries descriptor | batch 32 | stores retries 2 |
| `c.batch_size = 257` | batch descriptor | batch 32, retries 2 | ValueError, unchanged |
| `vars(c)["batch_size"] = 999` (test only) | direct dict write, no setter | same backing values | public-name decoy added |
| `c.batch_size` | data getter | decoy present | 32 |
| `del c.batch_size` | deletion hook | batch 32, retries 2 | AttributeError, unchanged |

Type-checking note: the demonstration tests intentionally assign invalid objects; these calls are runtime-negative fixtures. The `FieldHost` marker makes the `None` and host overloads distinct, without a broad `object` signature that would also include `None`. A host still has to meet the storage contract; annotations do not enforce that requirement at runtime. Keep negative fixtures outside a passing application check target. A narrow setter annotation may help typed callers, but this setter explicitly accepts `object` to illustrate runtime validation. The marker base is a teaching choice, not a universal prerequisite for Python descriptors. For a library serving unrelated classes, consider a generic host-aware descriptor only if its type contract warrants the added complexity. Use §14 to verify checker behavior rather than suppressing diagnostics.

### 7.4 Guided modification and evidence

Add an independent third bounded field, `workers`, with values [1, 8]. Keep the two existing descriptors and tests unchanged. Write a new test proving workers does not affect batch size or retries across two objects. Change only the setter's boundary operator to reject a valid endpoint; the old boundary test should fail. Restore it. Then change the setter to store on the descriptor rather than the host: predict which isolation test catches the error. Restore the correct implementation immediately.

Hint ladder: (1) Identify which object owns the data. (2) Inspect `vars(EvaluationConfig)` for descriptor objects and `vars(c)` for backing keys. (3) Trace the setter before checking the result. (4) If a failure is hidden, check the exception class and the exact state snapshot. Do not add a `try/except Exception` around the entire lab.

Deliverables: temporary module, test transcript including one failure and repaired run, two-instance diagram, explanation of the field's class access, and a decision note comparing two properties with a reusable descriptor. Acceptance requires all original tests plus the new independent tests, valid bounds, isolated state and no weakened validation. The `workers` variation is deliberately unsolved. No external resources require cleanup; preserve logs and delete disposable files when done.

## 8. Guided lab B — optional managed label and deletion contract

**Difficulty:** intermediate. **Purpose:** design predictable missing state, normalized values, deletion, and ordinary getter fallback awareness. **Prerequisites:** lab A, M06 and M13.06. **Tools:** Python 3.13, `unittest`. Use two synthetic evaluation records; no real model IDs or confidential labels.

### 8.1 Requirements

A record has an optional display label. Missing is not the same as an empty string or `None`: the public field is absent until assigned. A caller may use `getattr(record, "label", "unlabeled")` for display. A label must be a built-in string; maximum raw length 64 characters before trimming, trimmed length 1–32 inclusive. No automatic coercion, and no permission claim. Unicode strings are permitted by this contract; length counts Python string elements, not bytes or visible grapheme clusters. Reject empty/whitespace-only input. Delete removes the stored label; deleting an already-missing label raises `AttributeError`. Label validation is local; it does not enforce unique labels across records or safe output encoding for a web page.

| Contract ID | Expected behavior |
|---|---|
| LAB-01 | New record has no label, and ordinary access raises `AttributeError`. |
| LAB-02 | Assignment of `"  sample  "` yields `"sample"`; 32 characters accepted. |
| LAB-03 | Wrong type → `TypeError`; empty, raw >64 or normalized >32 → `ValueError`. |
| LAB-04 | Rejected assignment does not change previously valid label. |
| LAB-05 | Public deletion removes backing state; repeated deletion raises `AttributeError`; reassignment works. |
| LAB-06 | Two records and two optional fields remain independent. |
| LAB-07 | Class lookup returns field metadata; data descriptor wins over a public-name decoy. |

Keep no shared registry, no default insertion during reads, and no hidden I/O. Reserve `_optional_text_` keys. In contrast to lab A, this field is intentionally deletable. Decide the deletion policy at the domain-design stage rather than making every descriptor deletable by default.

### 8.2 Implementation and tests

**Block 14 — complete guided implementation.** Save as `optional_label_lab.py`.

```python
import unittest


class OptionalText:
    """One optional, normalized label per host instance and declaration."""

    def __init__(self) -> None:
        self._key: str | None = None

    def __set_name__(self, owner: type[object], name: str) -> None:
        if self._key is not None:
            raise ValueError("field already declared")
        self._key = "_optional_text_" + name

    def _storage_key(self) -> str:
        if self._key is None:
            raise RuntimeError("unbound field")
        return self._key

    def __get__(self, instance, owner=None):
        if instance is None:
            return self
        key = self._storage_key()
        storage = vars(instance)
        if key not in storage:
            raise AttributeError("optional field is absent")
        return storage[key]

    def __set__(self, instance: object, value: object) -> None:
        key = self._storage_key()
        if type(value) is not str:
            raise TypeError("expected built-in str")
        if len(value) > 64:
            raise ValueError("raw label too long")
        cleaned = value.strip()
        if not 1 <= len(cleaned) <= 32:
            raise ValueError("label must contain 1–32 characters after trimming")
        vars(instance)[key] = cleaned

    def __delete__(self, instance: object) -> None:
        key = self._storage_key()
        storage = vars(instance)
        if key not in storage:
            raise AttributeError("optional field is absent")
        del storage[key]


class EvaluationRecord:
    label = OptionalText()
    group = OptionalText()


class LabelTests(unittest.TestCase):
    def test_missing(self):
        r = EvaluationRecord()
        with self.assertRaises(AttributeError):
            _ = r.label
        self.assertEqual(getattr(r, "label", "unlabeled"), "unlabeled")
        self.assertFalse(hasattr(r, "label"))
        self.assertEqual(vars(r), {})

    def test_normalization(self):
        r = EvaluationRecord()
        r.label = "  sample  "
        self.assertEqual(r.label, "sample")

    def test_bounds(self):
        r = EvaluationRecord()
        for text in ("a", "x" * 32, " " * 32 + "x" * 32):
            r.label = text
            self.assertEqual(r.label, text.strip())

    def test_bad_types(self):
        r = EvaluationRecord()
        r.label = "valid"
        for bad in (None, 3, True, b"x"):
            with self.assertRaises(TypeError):
                r.label = bad
            self.assertEqual(r.label, "valid")

    def test_bad_values(self):
        r = EvaluationRecord()
        r.label = "valid"
        for bad in ("", " \t", "x" * 33, " " * 64 + "x"):
            with self.assertRaises(ValueError):
                r.label = bad
            self.assertEqual(r.label, "valid")

    def test_delete_and_reassign(self):
        r = EvaluationRecord()
        r.label = "before"
        del r.label
        self.assertFalse(hasattr(r, "label"))
        self.assertEqual(vars(r), {})
        with self.assertRaises(AttributeError):
            del r.label
        r.label = "after"
        self.assertEqual(r.label, "after")

    def test_isolation(self):
        a, b = EvaluationRecord(), EvaluationRecord()
        a.label, a.group, b.label = "one", "G", "two"
        del a.label
        self.assertEqual(a.group, "G")
        self.assertEqual(b.label, "two")
        self.assertFalse(hasattr(b, "group"))

    def test_class_access_and_precedence(self):
        r = EvaluationRecord()
        r.label = "real"
        vars(r)["label"] = "decoy"
        self.assertEqual(r.label, "real")
        self.assertIsInstance(EvaluationRecord.label, OptionalText)


if __name__ == "__main__":
    unittest.main(verbosity=2)
```

Expected: 8 tests pass. The getter assumes the backing field was maintained through the public setter/deleter; it is deliberately not a full validation boundary for internally tampered dictionaries. Unlike lab A, it does not revalidate on every read. Both are defensible policies under their contracts. In a library that must detect malformed restored state, validate at the restoration boundary (13.13) rather than silently assuming `__init__` always ran. Do not load untrusted pickle data.

### 8.3 Trace and practice

```text
EvaluationRecord.label -> OptionalText(key="_optional_text_label")
EvaluationRecord.group -> OptionalText(key="_optional_text_group")
    a empty dict  -- assign " one " -->  {_optional_text_label: "one"}
    a label read  -- __get__        -->  "one"
    a delete      -- __delete__     -->  {}
    a label read  -- __get__        -->  AttributeError
    b dictionary remains independent
```

A `getattr` call with a default is appropriate for a genuinely optional label in this narrowly specified field. It is dangerous to treat every `AttributeError` from arbitrary properties as optional state. The tests verify `hasattr` only because the field contract and its implementation are known. A broader object-level `__getattr__` could supply a value even when this backing field is absent, so document that this host does not override lookup. This is a meaningful inheritance constraint.

Independent variation: change the contract to make deletion idempotent for an optional display-only field. First write a *new* contract/test suite for that distinct variant; do not weaken the original test to make the original implementation pass. Then build a separate variant and explain why callers might depend on the original exception. Hint: absence is detected before the `del` operation. Add a Unicode test and a raw-length-before-trimming test. Preserve the original tests for the original contract. Deliver both contracts, expected/actual output, and a one-paragraph migration note. Acceptance requires independent failure detection, no state mutation after invalid input, and no accidental cross-instance clearing. The alternative solution is not supplied.

## 9. Complexity, maintainability and industry applications

### 9.1 Reason from the actual work

Define `d` as the number of class entries inspected along a particular MRO in an abstract uncached lookup model. The conceptual search is O(d) class-dictionary probes; a Python implementation may cache lookups or specialize bytecode. Typical dictionary operations with ordinary fixed-size keys are expected O(1) under common hashing assumptions, not a universal language worst-case guarantee. Once a getter runs, its cost dominates if it performs substantial work. Never claim all attribute access is constant-time merely because dot syntax is short.

| Operation | Work model for these examples | Auxiliary state |
|---|---|---|
| Plain field read | Class candidate selection plus normal dictionary access, possible optimizations | No extra per-read state required by the contract. |
| BoundedInt read | Lookup, fixed number of dictionary probes and integer type/range checks | O(1) references for a fixed-size field. |
| BoundedInt write | Fixed number of comparisons then one store | O(1) extra state with bounded integer sizes. |
| OptionalText write | Check raw length, trim, check normalized length, write | O(n) work and at most O(n) temporary string content, for n ≤64 after length gate. |
| Computed getter scanning n records | O(n) per read if the getter scans all records | Depends on aggregation; a sum can use bounded accumulator state under a fixed numeric model. |
| Two fields across m instances | One descriptor per declaration; at most 2m backing entries | O(m) backing references for fixed field count, not exact bytes. |

For arbitrary Python integers arithmetic and comparisons depend on integer magnitude; the constant-work claims here assume the bounded lab values. For arbitrary string inputs `len` is fast in CPython, but do not generalize the implementation's representation to all objects. The string length gate avoids trimming oversized raw values; it does not prevent upstream allocation of those values. Resource limits must be imposed at ingestion as well. These are design-level complexity estimates, not measurements of wall-clock time, heap size or interpreter layout.

Consider a descriptor storing per-instance values in a dictionary keyed by each instance. Even if you delete every caller reference, that registry may still hold strong references and retain instances. Our labs place storage on the host, eliminating that registry. That does not guarantee deterministic cleanup or prevent all reference cycles. Weak reference behavior, slot layout and garbage collection belong to M13.12–14 and the earlier toolkit lessons. Do not use `__delete__` for resource finalization. Context managers own deterministic resource release (M12.06–07).

### 9.2 Select the simplest appropriate interface

| Situation | Prefer | Reason and trade-off |
|---|---|---|
| A simple data field without mutation policy | Plain attribute or appropriate dataclass | No hidden indirection. |
| One calculated value or unique validation rule | Property | Localized, readable accessors. |
| Same stable field policy repeated across many classes or attributes | Descriptor | Reuse, but greater indirect behavior and collision/testing burden. |
| Overrideable local default or intentionally cached computation | Non-data descriptor or `cached_property` where appropriate | Instance shadowing is part of the contract; document invalidation. |
| Expensive computation, network call, model invocation, file access | Explicit method/service | Makes work, latency and errors apparent. |
| Cross-field transaction or workflow | Explicit domain method with validation before commit | Avoid implicit update coupling across setters. |
| Interface must work for arbitrary third-party data | Parser/adapter and explicit validation | Descriptors cannot establish trust in external objects. |

A property is already a descriptor. Replacing every property with a custom class does not make an application more advanced. Introduce a reusable abstraction only after observing a repeated, stable policy. Do not hide changing business rules inside a generic field validator. If a code reviewer cannot infer what a field access does from its declaration and documentation, the abstraction may need a clearer name or a method instead.

### 9.3 Transfer to engineering disciplines

| Domain | Relevant application | Boundary you must preserve |
|---|---|---|
| Software/backend | Reusable field constraints, ORM-like field declarations, controlled metadata access | Actual ORM persistence, transactions and lazy queries require framework-specific semantics; a descriptor alone is not a database. |
| Data engineering | Validated local manifest counts, schema metadata | Validate external rows before relying on typed or managed fields; define missing versus null. |
| DevOps/SRE/platform | Local retry bounds, batch configuration, safe metric metadata | Read properties should not silently query infrastructure or perform resource changes. |
| ML/MLOps | Evaluation record configuration and reusable score constraints | Validate model-facing boundaries, version data contracts and preserve units. |
| Generative AI / agent engineering | Provider configuration, local policy parameters and bounded tool settings | A descriptor does not implement authentication, authorization, tool execution or agent safety. |
| AI infrastructure | Local budget/request policy objects, configuration instrumentation | GPU memory, throughput and cost require actual measurement and service-level controls, not inferred descriptor counts. |

A small architecture may look like this:

```text
Untrusted payload --> explicit boundary parser --> typed domain object
                                                    |
                                            reusable field policy
                                                    |
                                            per-instance state
                                                    |
                                      explicit service operation
```

Do not conflate parser validation with descriptor validation. A parser handles external shapes and conversion; the descriptor maintains the contract for ordinary updates to one field. The service owns I/O and external effects. In Module 13's custom collection/equality project, reuse only a justified validation mechanism and preserve equality/hash contracts independently. Later C04 library design, C05 security/testing, C06 performance/concurrency and C07 runtime lessons extend these boundaries. DSA rarely requires custom descriptors: a simple node class often suffices.

## 10. Systematic debugging and refactoring

### 10.1 A reproducible investigation sequence

When `obj.value` unexpectedly returns the wrong type or invokes code, first write the expected public contract. Reproduce the smallest case in an isolated script. Record the actual class and MRO. Identify the first declaration by inspecting `vars(cls)` for each class along the path. Identify whether its type has get/set/delete hooks; inspect raw class storage rather than invoking the getter. Compare the instance dictionary (when available) with the selected descriptor's backing names. Trace `__set_name__`, then initialization, then the actual operation. Check whether a custom `__getattribute__`, `__getattr__`, `__setattr__` or `__delattr__` changes the path. Isolate the failure with an expected exception or fixed output. Repair the minimum behavior and rerun all original tests plus the regression test.

| Symptom | Likely cause | Investigation and correction |
|---|---|---|
| Updating object A changes object B | Descriptor holds a shared current value | Compare host dictionaries; store the value on each host. |
| Two fields unexpectedly share values | Same descriptor instance used twice or backing key collision | Compare raw class entries using `is`, check storage keys and reject accidental reuse. |
| `RecursionError` on assignment | Setter writes public managed name again | Change to reserved backing storage or direct instance dictionary write under documented assumptions. |
| Getter never runs | Non-data descriptor shadowed or custom lookup intercepts | Inspect instance entries and first MRO match; decide if masking is allowed. |
| Data descriptor no longer validates in subclass | Subclass replaced class entry | Inspect subclass's raw namespace and regression-test invalid assignments. |
| `AttributeError` from newly added descriptor | `__set_name__` not invoked or uninitialized storage | Prefer class declaration; if late binding is explicitly supported, implement and verify notification. |
| Attribute unexpectedly seems to exist | `__getattr__` returns default for a getter failure | Reproduce without fallback; restrict handled names and propagate appropriate errors. |
| `hasattr` unexpectedly causes state changes | Getter is executed | Inspect statically for debugging; redesign surprising effectful access. |
| Read-only property cannot be assigned even with dict entry | Data descriptor wins | Use documented update API, not a public-name decoy. |
| `vars(instance)` raises `TypeError` | Host lacks usable dictionary | Enforce host contract or design compatible storage; review slots later. |

Do not use broad exception handling to hide a traceback. Do not log actual sensitive field values when debugging production models. Diagnostic outputs in this lesson contain only synthetic data. A traceback, object identity or raw namespace can reveal internals; keep evidence minimal and sanitized.

### 10.2 Defect exercise: diagnose before fixing

A proposed descriptor's setter stores `self.value = value` and its getter returns `self.value` for all hosts. It passes a one-instance happy-path test. The same class then creates two instances and assigns distinct values. Predict the failure without running it. Draw the descriptor and both hosts; locate the stored value. Design a failing test that writes A=1, B=2, asserts A=1 and B=2, and verify it fails. Replace shared value storage with per-instance storage. Keep the original happy-path test and add a two-field isolation test. No full alternative implementation is needed: the mechanism has already been taught, and you must produce your own repair.

A second defect: a setter uses `setattr(instance, self.public_name, value)`. Explain why ordinary assignment re-enters it. You may reproduce with one assignment to a local test object, catch `RecursionError` at the outer test boundary and stop; do not increase recursion limits or add retries. Repair the storage name; test valid assignment and invalid state preservation. An implementation that only avoids the recursion but removes validation is not a valid fix.

### 10.3 Refactoring a repeated property policy

Imagine three properties, `retries`, `workers` and `batch_size`, each implementing an exact-int check, inclusive range and error type. Before rewriting, establish a characterization suite for valid endpoints, invalid types, invalid values, independent objects, class-level inspection and deletion policy. Extract only the stable scalar validation; an alternative is a shared validation function called by each property, which may be simpler. If you move to a descriptor, keep the public attribute names and documented semantics. The instance backing representation and `Class.field` may change, so callers relying on introspection, old private names or serialization need a migration analysis. Never assume replacing a public attribute with a descriptor is automatically backward compatible. Validate restored state in its owning serialization lesson. If the original getters are uniquely computed, do not force them into a shared descriptor with complex configuration options.

Record a short architecture decision: context, alternatives, chosen contract, trade-offs, risk of backing collisions, compatibility boundaries, evidence and rollback. A successful refactor passes the unchanged behavior tests, plus new edge cases, without deleting tests, broadening mocks or altering expected values simply to achieve a green result.

## 11. Independent programming exercises

Complete these without copying the guided implementations. The acceptance criteria and hints are provided, not the solutions. Use the same Python 3.13 standard-library environment and temporary workspace. Each task requires a short plan, implementation, tests, normal/boundary/failure examples, trace and independent explanation. For exercises that expose typed fields, annotate the public API and run a compatible installed checker if available; record limitations otherwise. Negative runtime test inputs remain separate from checker-positive fixtures. No external services or persistent resources are required. Keep synthetic input bounded as specified, and use explicit validation, not `assert`, for external data.

### Exercise 1 — two-field nonnegative duration policy (foundation/intermediate)

**Purpose:** confirm storage ownership and repeatability without copying a complete field class. Create `NonnegativeMilliseconds` and a `TimingConfig` with `timeout_ms` and `backoff_ms` in [0, 10_000]. Only built-in integers are allowed. Both fields are required and cannot be deleted. Class access must expose the field object; initialization must not publish partial state. Host has normal dictionary, reserved keys, no custom lookup. Input `(200, 10)` yields `(200, 10)`; update timeout to 0 succeeds; assign `True` or 10,001 and verify exceptions and unchanged state. Two separate instances must remain independent; a same-name instance-dictionary decoy must not win. Reject accidental descriptor reuse. Test both endpoints, missing storage, repeated updates and inheritance. Do not implement cross-field timeout policies here.

**Hints:** identify declaring name at class creation; separate metadata from backing value; use a different storage key for each field. Inspect the host and class namespaces only after writing the public tests. Expected complexity is fixed scalar work for bounded values; no per-instance global registry. Deliver tests, two-instance reference diagram and a reason for preferring a descriptor over two properties. Mastery: explain the difference between deleting a field and deleting a reference to the host.

### Exercise 2 — non-data overrideable default (intermediate)

**Purpose:** contrast precedence rules. Implement a `DefaultRegion` descriptor that returns `"local"` when an ordinary `WorkerConfig` instance has no local override. Class access returns the descriptor object. Use only a getter; no set or delete hooks. For two instances, initial reads both yield `"local"`; assigning `a.region = "test"` changes only a; deleting `a.region` restores `"local"`. Test a local `None` value (it shadows the descriptor, even though this is not a useful region), a second instance, class access, and deletion before assignment (`AttributeError`). No validation is claimed for local overrides: if the contract must enforce a closed region set, explain why this design is wrong and recommend a property/data descriptor or explicit method. Do not add setter behavior just to make the test pass.

**Hints:** the class entry is non-data; normal instance dictionary assignment is the desired mechanism. Compare raw namespace and public reads. Expected operation costs: ordinary lookup plus constant default work. Deliver implementation, five or more independent tests, precedence table, and written decision on optional validation. Mastery: explain why `None` is not a missing local key.

### Exercise 3 — controlled attribute-resolution debugger (intermediate/advanced)

**Purpose:** independently reason about inheritance and lookup. Build a synthetic hierarchy with one base data descriptor, one non-data descriptor and one ordinary class field. Create two subclasses: one inherits everything, one overrides the data descriptor with an ordinary class attribute. Before running, predict six reads: inherited data with a decoy, inherited non-data with a decoy, overridden data name, ordinary local field, class-level access, missing name. Add a known-name `__getattr__` fallback. Write a helper `explain_candidate(obj, name)` returning the first declaring class name and the raw class entry, or a documented missing result. It must not execute getters. Use `vars(cls)` over `type(obj).__mro__` and `inspect.getattr_static` only where appropriate. Limit to your own ordinary synthetic classes, not arbitrary untrusted objects. It is a diagnostic helper, not a complete simulator or security boundary.

**Hints:** first class match matters; a getter with a side-effect counter should not increment when you inspect the class dictionary; `getattr` performs dynamic access. Test six predictions and a getter that deliberately raises `AttributeError`, showing the fallback difference. Complexity: up to d class dictionary probes in your helper, where d is MRO length. Deliver table of predicted/actual results, helper, tests and a note about custom lookup limitations. Mastery: explain why the raw candidate is not necessarily the returned public value. Complete the MRO lesson before claiming advanced mastery.

### Exercise 4 — descriptor migration review (advanced within scope)

**Purpose:** choose an abstraction responsibly. Design a small `MetricSettings` with two independent integer properties for `sample_limit` [1, 100] and `precision` [0, 4]. Both must reject Boolean values and invalid types/ranges, have independent values, and reject deletion. First implement the plain property version and tests; then evaluate a reusable descriptor or a shared validator function. Choose one, write an ADR and refactor while preserving the public attribute contract. Verify class-level introspection separately: it is allowed to change only if documented. Add a subclass regression test. Do not implement a real metrics engine or persistence system. Input `(20, 2)`, valid update `(20, 4)`, invalid precision 5 unchanged. No external resources.

**Hints:** establish characterization tests before changing code; record which private representations change; do not claim runtime compatibility for arbitrary serialization clients. Compare line count, readability, public behavior, storage model, and test burden rather than assuming performance improvements. Deliver both versions or a justified no-refactor decision with a small alternative prototype, unchanged tests, one deliberate defect detected, and rollback note. Mastery: explain when not to use a descriptor and defend the decision without AI.

## 12. Integrated mini-application — offline evaluation settings and record metadata

This is an unsolved lesson-sized application, not a replacement for the original Module 13 custom collection/equality project. It transfers the current mechanism to realistic boundaries without teaching a new framework. Implement only a local model for evaluation configuration and metadata. No real model execution, file serialization, network, GPU or agent is needed. Estimated effort 60–120 minutes after the guided labs; increase time if prerequisite remediation is needed.

### 12.1 Problem statement and interface

An offline evaluation tool accepts a small mapping of settings and creates a configuration object. It also creates optional labels for synthetic evaluation records. Later a report uses ordinary attribute syntax and a public snapshot function. Invalid input should never produce an accepted configuration with invalid fields. Repeated settings rules should be reusable, while a relationship between two values must be enforced explicitly. Use built-in ints for `batch_size` [1, 64] and `max_records` [1, 256]; require `batch_size <= max_records`. Both required. An optional label is a trimmed built-in string, raw length ≤64 and normalized length 1–32. Unknown input keys must be rejected; missing required keys raise a documented `ValueError` at the mapping parser boundary. Use only a built-in dict with built-in string keys; parser rejects other key types. No implicit numeric conversion.

A cross-field invariant is deliberately included: two individually valid descriptor fields may still form an invalid pair. Choose an interface that does not expose ordinary independently writable fields if those writes could violate the relation. One possible design direction is a private component holding independently validated scalars, and a domain object exposing read-only properties plus an explicit `update_limits(batch_size, max_records)` that validates a candidate component and commits it only if the relation holds. Another acceptable design is a validated immutable pair and explicit replacement. You must choose, document and test your own design; do not blindly put a setter on each public field. Use a reusable descriptor where a local policy truly repeats, not for the relational transaction. This is a synchronous in-memory exercise, not thread-safe atomicity across clients.

### 12.2 Architecture and implementation sequence

```text
Built-in dict (untrusted shape)
       |
       v
parse_settings --> validate keys, types and bounded local fields
       |
       v
candidate domain state --> check pair invariant --> commit / reject
       |
       +--> public snapshot (new dict, no raw backing keys)
       +--> optional display metadata (explicit deletion semantics)
```

1. Write contracts and expected examples before implementation. Define exact exception types and boundary policy. Restrict the input to the specified keys and bounded string values. Reject unknown keys before building objects; avoid logging raw input.
2. Implement local reusable scalar validation and independent optional metadata behavior. Keep descriptor configuration and values separate. Use a simple plain function for validation if it is a better design for a specific field, but demonstrate at least one reusable descriptor used by two declarations.
3. Build a domain object and parser. Ensure public operations preserve the pair relationship, including direct assignment attempts according to your chosen contract. Do not expose a mutable internal component that lets callers bypass the ordinary API.
4. Implement `snapshot()` or a standalone snapshot function returning a fresh dict with only public values. Define missing-label behavior consistently (omit the key or return `None`; choose and document one, not both). Snapshot creation should not call expensive or externally effectful code.
5. Write tests from acceptance requirements before refactoring. Add a subclass or explain why your model does not support subclass extension. Document supported hosts, reserved names and non-security nature of backing fields.
6. Review your code for repeated validation, accidental aliasing, deletion inconsistency, descriptor sharing, broad fallback and inappropriate class mutation. Re-run original tests after one controlled defect and repair.

### 12.3 Acceptance matrix

| ID | Input/condition | Expected outcome |
|---|---|---|
| APP-01 | `{ "batch_size": 8, "max_records": 32 }` | Accepted, snapshot contains those values. |
| APP-02 | 1 and 1; 64 and 256 | Accepted endpoints. |
| APP-03 | 32 and 16 | Rejected relational invariant; no accepted invalid configuration. |
| APP-04 | Missing required key, unknown key, non-string key | Documented parser error; no accepted configuration. |
| APP-05 | True, float, string numeric or None in integer fields | TypeError; no coercion. |
| APP-06 | 0, 65 batch size or 257 record limit | ValueError. |
| APP-07 | Existing valid config, invalid update pair | Previous snapshot unchanged. |
| APP-08 | Two configs, update one | Other config unchanged. |
| APP-09 | Optional label missing, assigned `" A "`, deleted | Snapshot follows chosen missing policy; assigned value A; deletion follows documented contract. |
| APP-10 | Invalid label type, length or empty value | Appropriate exception and previous state unchanged. |
| APP-11 | Mutate returned snapshot | Does not mutate original configuration. |
| APP-12 | Attempt ordinary public field mutation that violates pair invariant | Rejected, or otherwise impossible through documented public operations; state unchanged. |

An example intended public trace: valid `(8, 32)` → attempt `(64, 32)` → error, still `(8, 32)` → update `(16, 64)` → accepted → snapshot `(16, 64)`; modifying the returned dictionary does not affect the domain object. The parser is a boundary, not an authorization layer. Limit the raw mapping to the three known keys and do not normalize unbounded data. Complexity reasoning: fixed number of fields, bounded text, fixed number of scalar checks; no per-read traversal of an unbounded record collection. No timing or memory claims without measurements.

Deliver temporary implementation and tests (not extra curriculum directories), a diagram, an ADR, a README-style usage note, independent test evidence for all APP IDs, and a no-AI explanation of why scalar field policies cannot enforce a pair invariant alone. All critical tests must pass; incomplete or unsafe contracts block acceptance. The implementation is deliberately not supplied.

## 13. Knowledge assessment

Attempt each question without AI or execution. Then use the review cues and a small experiment to check your reasoning. The cues are not complete solutions to the programming exercises. Do not treat a memorized phrase as evidence of mastery.

1. **What is a descriptor and where is it typically stored?** Review cue: an object with attribute hooks on its type, installed in a class namespace.
2. **What does `self` refer to inside `__get__`?** The descriptor object, not the managed host.
3. **Which arguments differ between `obj.field` and `Class.field`?** Instance versus `None` in ordinary class-hierarchy access, and the relevant owner.
4. **Why is `__set_name__` useful?** It provides declaration metadata without repeating the public name manually.
5. **Is `__set_name__` alone a descriptor protocol?** No; it is a class creation notification hook.
6. **Does subclass inheritance repeat `__set_name__`?** Not simply by inheritance. A new declaration is different.
7. **Does late class assignment automatically notify a descriptor?** No under normal class assignment; explicit setup is needed if supported.
8. **What makes a data descriptor?** A set or delete hook; read precedence also requires a getter.
9. **Why is a read-only property still a data descriptor?** The property type has assignment/deletion behavior, even when it raises for an unsupported accessor.
10. **A non-data descriptor and same-name local entry both exist. Which wins?** The local entry in normal instance lookup.
11. **A data descriptor with getter and same-name local entry both exist. Which wins?** The selected descriptor's getter.
12. **Why does an earlier plain class entry mask a later inherited data descriptor?** MRO selects a single first class candidate before precedence is applied.
13. **What happens if a setter-only descriptor is read?** It has no read hook; a local entry may be used, or the class entry returned.
14. **Does `super().field` search the instance dictionary first?** No; it searches the hierarchy after the appropriate class and can bind a descriptor to the receiver.
15. **How is class-object lookup distinct from instance lookup?** Class access has class-hierarchy and metaclass-hierarchy behavior, including metaclass descriptor precedence.
16. **How do ordinary functions become bound methods?** Function descriptor binding supplies a receiver; a bound method holds the function and receiver.
17. **Why is a function stored directly on an instance not automatically bound?** The ordinary dictionary-return path returns the object as stored.
18. **Distinguish `__getattribute__` and `__getattr__`.** Initial read mechanism versus missing/AttributeError fallback.
19. **Why can `hasattr` be misleading?** It performs lookup and can run getters or suppress an `AttributeError` from within one.
20. **Why use `inspect.getattr_static` during debugging?** To inspect a raw candidate without ordinary dynamic lookup; it does not guarantee the public value or secure arbitrary code.
21. **Why should descriptor values usually live on the host?** Isolation and clear ownership; storing on the descriptor shares state, while an external strong registry can retain hosts.
22. **Why does a validating descriptor not make a model immutable or secure?** Backing state, class mutation, custom access and external inputs can bypass normal contracts; separate security and validation boundaries are needed.
23. **When should you choose a property instead of a descriptor?** When unique local behavior is clearer than a reusable indirection layer.
24. **Why is a fixed lookup order not a fixed wall-clock cost?** Getter work, class hierarchy, runtime optimizations and data sizes determine actual cost.

Independent oral drill: select three answers at random, draw the involved objects, write a small counterexample and explain exactly which lookup stage is used. Change a class declaration or a local entry, predict the resulting behavior, and verify it. If your explanation contradicts the output, identify the incorrect assumption and repair your model before proceeding.

## 14. Mastery gate and reproducible completion evidence

### 14.1 Required evidence gates (lesson-level proposal)

| Gate | Evidence to submit | Blocker/remediation |
|---|---|---|
| G1 — Concepts | Explain all four hooks and the distinction between descriptor/host/class; draw two instances. | Revisit §§2–3 if metadata and state are confused. |
| G2 — Lookup | Predict ordinary reads/writes/deletions, data/non-data conflicts, class access and the MRO example before execution. | Revisit §§4–5 and finish 13.09–10 before advanced lookup sign-off. |
| G3 — Implementation | Both guided suites pass; independently implement an additional field and its tests. | Fix validation, collisions, class access and storage ownership. |
| G4 — Independent work | Complete exercises 1–4, defend at least one abstraction decision and demonstrate a new regression test. | Do not copy a worked solution; revisit failed concepts. |
| G5 — Integration | All APP-01–12 criteria supported by test evidence; relational invariant and unchanged failure state demonstrated. | Any invalid accepted state blocks completion. |
| G6 — Engineering verification | Catch deliberately introduced state-leakage and precedence/validation defects; restore and rerun unchanged tests; explain cost and safety limits. | Test deletion, broad ignores or unsupported casts invalidate evidence. |
| G7 — Defense and reproducibility | Without AI, implement a fresh small descriptor, trace lookup, diagnose a defect, record actual environment/results and limitations. | Repeat the smallest failed capability; don't advance based on self-reported confidence. |

All critical requirements must be satisfied; this is not a percentage score. A genuine not-applicable criterion needs a written rationale. Static checking is relevant to a typed descriptor API; a missing tool is a verification limitation, not a pass. Formal curriculum gates and approved shared evidence standards take precedence when available. No completion claim is made merely by reading this file.

### 14.2 Optional typed host-aware exercise and AI-assisted verification

Lab A uses a host base to separate `None` from managed instances. In a separate temporary script, extract the typed implementation (without the tests) and exercise the same design with a new subclass of `FieldHost`. This is a design exercise, not an assertion that all checkers infer the same types. For example, name the new host `Config`, declare `field = BoundedInt(0, 10)`, create `config = Config()` and assign `config.field = 3`. Use `typing.assert_type(config.field, int)` and `typing.assert_type(Config.field, BoundedInt)` in a checker-positive fixture (import `typing` or the function explicitly). `assert_type` is a static assertion, not runtime validation. Runtime-invalid setter calls go in a separate negative test; if the setter accepts `object` intentionally, a bad type is a runtime rejection rather than necessarily a checker diagnostic. If you instead choose a narrower typed setter for trusted callers, write a checker-negative call with a string. Check actual diagnostics and record the checker version. Do not use `cast`, `Any` or ignores to manufacture success. A fully generic descriptor for unrelated host types is optional after M11 review, not mandatory here.

If mypy is already installed and compatible, record `python -m mypy --version` and run `python -m mypy --strict --python-version 3.13 typed_positive.py` on your actual positive fixture. Use `python -m mypy --strict --python-version 3.13 typed_negative.py` separately if you designed a checker-negative case; verify the intended diagnostic rather than expecting this run to pass. Alternatively use the configured Pyright version and record its settings. The two guided lab scripts are runtime examples, not strict-checker-clean fixtures: deliberate invalid assignments, unannotated demonstration functions must be separated in checker work. Do not install arbitrary packages from AI suggestions; follow M08 and M11 environment policy. If no checker exists, record the missing capability and revisit it later.

For AI-assisted coding: first independently write the state diagram, contract and at least three tests. If you later use AI for a review, ask it to identify exact violations, not to rewrite all tests. Verify its claims against actual examples and official Python documentation. Inspect any suggested change for hidden global storage, broad `__getattr__`, incorrect precedence, mutable policies, type-checker suppression and hidden I/O. Keep a holdout test (for example, two objects sharing one class and one name shadow conflict) that the generated implementation has not been optimized against. Reject suggestions to remove validation, delete tests, change expected values without a contract change or use unchecked dynamic execution. Without AI, explain each accepted change and reproduce a failing case and its correction. A green suite does not establish security or production readiness.

### 14.3 Evidence record

Use the approved stage evidence template if available. The following local record is a practical aid, not a replacement for official governance. Record Python version, implementation, OS, interpreter command, dependencies (standard library only for the guided labs), checker version/config if used, exact input constraints, commands and exit results. Keep expected values separate from observed outputs. Include each contract/test ID, original failure and repaired result, and the evidence for independent tasks. Record scope limits, reserved keys, no concurrency guarantee, optional/missing semantics, static checker status and any tests not run. Include one architecture decision and a short independent explanation. Retain logs only with synthetic values, no confidential input or credentials.

```text
Lesson: 13.11
Environment / version:
Files used (temporary workspace):
Predicted lookup results:
Observed lookup results:
Tests run / command / exit code:
Failure deliberately introduced:
Unchanged test that caught it:
Repair and rerun result:
Independent exercises and APP acceptance evidence:
Static checker status and actual diagnostics (if executed):
Architecture decision and assumptions:
Outstanding prerequisite or verification limits:
No-AI defense result:
```

## 15. Summary and handoff

A descriptor is a reusable attribute-management object. Its type determines its access hooks; its declaration metadata is shared, while ordinary field values should be owned by the managed instances. `__set_name__` communicates the declaration name. For ordinary instance reads, first locate the MRO-selected class entry, then apply its data-getter precedence, local storage precedence and non-data/plain fallback. Writes and deletions have their own dispatch. `__getattr__` is a missing-attribute fallback; a custom `__getattribute__` can change the normal mechanism. Class and `super()` access are distinct paths. Functions, properties and related wrappers illustrate why descriptors underpin Python's object model.

The right solution may be a plain field, property, reusable descriptor or explicit operation. Choose based on documented behavior, state ownership, complexity and testing, not on abstraction count. Keep external validation, relational invariants, resources and security in their proper layers.

**Next scheduled generation file:** `../SC04-Inheritance-MRO-and-Mixins/09-mro-super-and-cooperative-inheritance.md` (category 59/69; module 10/20). For learning, complete 13.09 and 13.10 before final mastery of complex lookup, as the roadmap recommends; revisit §§4–5 afterward. Later 13.12 explains how slots use descriptor-backed storage; 13.13 explains restoration and copying; 13.14 separates object lifetime from attribute deletion. Do not claim readiness for the module project until the relevant module gate is satisfied.
