# Class Methods, Static Methods and Alternative Constructors

| Curriculum field | Value |
|---|---|
| Discipline | `02-Python Programming & DSA/` |
| Stage | `01-Programming & Computational Thinking/` |
| Category | `C03-Object-Oriented and Advanced Python Programming/` |
| Module | `10-Object-Oriented-Programming-and-Data-Modelling/` |
| Subcategory | `SC01-Classes-Objects-Attributes-and-Methods/` |
| Lesson | 10.04 — category 04/69; module 04/18 |
| Baseline | Python 3.13; standard library only |
| Suggested study time | 3–4 hours including practice; remediation as needed |

## 1. Purpose and learning outcomes

Imagine that an inventory application receives the text ` A-17 , 3 `. It needs to create a stock item with SKU `A-17` and quantity `3`. Sometimes the application already has those two values in their correct Python types. Sometimes it receives a row from a data pipeline. Once an item exists, it may need to receive additional stock. Which operations should belong to an existing object? Which should belong to the class? Which do not require either?

The previous lessons established object identity, initialization, method binding and state ownership. This lesson extends that foundation: you will design methods by deciding **which object, if any, the operation needs as its receiver**. You will also separate the representation of incoming data from the construction of a valid domain object. This is important in software systems that ingest records, reconstruct configuration, or expose several ways to create equivalent objects.

By the end you should be able to:

- Explain and implement instance methods, class methods and static methods, including the conventional names `self` and `cls`.
- Predict which argument is inserted automatically for each access path, inspect the underlying function and bound receiver, and explain class-level behavior.
- Explain what the two built-in decorators do at definition time without requiring advanced decorator or descriptor implementation.
- Design named alternative constructors that parse inputs, call normal initialization and maintain a consistent validation contract.
- Explain why `cls(...)` usually matters when a class method is inherited, and identify the conditions under which subclass construction succeeds.
- Compare class methods, static methods, instance methods, and ordinary module-level functions or factories; justify the smallest useful design.
- Diagnose wrong receiver arguments, accidental sharing, lost subclass identity, invalid representation and bypassed validation.
- Verify behavior through independently specified tests and explain the design without AI assistance.

Scope: ordinary Python classes, standard methods and simple single-inheritance previews. Full inheritance and substitutability belong to 10.06–07; encapsulation/composition to 10.05; dataclasses to 10.08–10; generic return typing and `Self` to Module 11; decorator authoring to Module 12; object construction, descriptor precedence and MRO to Module 13. This lesson does not implement a framework, model server, database, or production data ingestion system.

## 2. Prerequisites and admission diagnostic

Review [10.01](01-classes-and-objects-from-first-principles.md), [10.02](02-self-instance-methods-and-init-from-first-principles.md) and [10.03](03-class-and-instance-attributes.md). The upstream concepts are variables, references, dictionaries, functions and argument binding (M02, M04), explicit errors and validation (M06), structured records (M07), environment use (M08) and basic tests/debugging (M09). These are learning dependencies, not a claim that you have completed them. The roadmap requires 10.02–03 and functions before this lesson.

Try these tasks before opening the examples. Use a notebook or paper, then verify with a short local script.

| Diagnostic | Readiness evidence | Remediate with |
|---|---|---|
| Explain `a.label()` versus `Item.label(a)` for an ordinary instance method | Identify the automatically supplied instance | 10.02 |
| Construct A and B using `__init__`, then change A's quantity | B remains unchanged; explain binding and identity | 10.01–02 |
| Explain why a mutable list placed on a class can leak across requests | Draw two references to the same list | 10.03 |
| Distinguish a `TypeError` for a wrong argument type from a `ValueError` for an invalid value | Write explicit checks without `assert` | M06 |
| Turn `' 7 '` into an integer and explain what could go wrong with `'seven'` | Separate parsing from validation | M02, M06 |
| Write a test for an invalid value without swallowing unrelated errors | Show a failing test and repair | M09 |

If any task fails, revisit the relevant lesson, repeat it with a new example and record the result. Do not use a class method to avoid learning normal initialization.

## 3. How to study and run this lesson

Use an isolated, disposable local workspace outside the curriculum tree; no additional committed lesson or lab files are required. Use a supported patch of Python 3.13 (not necessarily the exact patch used by the roadmap author). Run `python --version` and `python -c "import platform; print(platform.python_implementation()); print(platform.platform())"` in your chosen shell. On a system where the interpreter is named `python3`, use that command consistently; on Windows the `py -3.13` launcher may be available. Use the environment from M08 if you already created one. No external dependencies, network, credentials, paid APIs or special hardware are required.

Each numbered Python block is a complete independent script. Save one block at a time as a new temporary script such as `demo04.py`, run `python demo04.py`, and compare with the expected output. For the test suite D10 use `python demo04.py -v`. Use normal mode, not `-O`, for the demonstrations that contain `assert`. The snippets deliberately catch specified exceptions in failure demonstrations so the next observation can run; unexpected errors should not be swallowed. The expected outputs are predictions to check, not a record of your own execution. Copy only the code inside the fence. Avoid naming a file `unittest.py`, since it can shadow the standard library.

Study sequence: predict → draw the receiver relationship → hand-write and run → trace → introduce a small defect → write a test with an independent expected result → repair → solve the independent exercises → defend the design. Use the functional reference [Python built-in functions](https://docs.python.org/3.13/library/functions.html) if you need to look up either decorator. Record actual interpreter version, input, output and exit status. Keep only your intended evidence; remove temporary scripts you created when finished, without deleting unrelated files.

## 4. The receiver is the starting point

### 4.1 Terminology

A **receiver** is the object supplied to a method through binding. For an ordinary instance method accessed through an instance, the receiver is that particular instance. For a class method it is the class used for access (or the class of the instance through which it was accessed). A static method does not receive a receiver automatically. It may still accept objects explicitly.

A **bound method** is a callable that carries a receiver and the underlying function. This lets the call site provide only the remaining arguments. A **method signature** describes the parameters expected by a method; the declaration includes the receiver parameter when applicable. The receiver is a reference to an existing Python object, not a copy of the object or its namespace.

| Kind | First parameter convention | Operation naturally belongs to | Representative call |
|---|---|---|---|
| Instance method | `self` | One existing instance, its attributes and behavior | `item.receive(2)` |
| Class method | `cls` | The class identity, class policy or creation of instances | `Item.from_text('A,2')` |
| Static method | No implicit parameter | An operation grouped with a class but needing only explicit inputs | `Item.parse_quantity('2')` |
| Module-level function | No implicit parameter | An independent computation or orchestration function | `parse_quantity('2')` |

`self` and `cls` are ordinary parameter names with strong conventions, not reserved keywords. Renaming a parameter does not change binding. The decorator and the way the attribute is accessed determine binding. Neither decorator enforces a data validation policy, type safety, immutability or security restriction.

### 4.2 Instance method revision

The operation `describe()` needs an individual item's SKU and quantity. `receive()` needs to change that particular item's quantity. These should normally be instance methods. They can read class attributes too, but that is not what makes them instance methods.

```python
# D01 — an instance method works on a particular receiver
class Item:
    def __init__(self, sku, quantity):
        self.sku = sku
        self.quantity = quantity

    def describe(self):
        return f"{self.sku}:{self.quantity}"

    def receive(self, amount):
        self.quantity += amount
        return self.quantity


a = Item("A", 3)
b = Item("B", 1)
print(a.describe(), b.describe())
print(a.receive(2))
print(Item.describe(a), b.describe())
print(a.receive.__self__ is a)
print(a.receive.__func__ is Item.receive)
```

Expected output:

```text
A:3 B:1
5
A:5 B:1
True
True
```

The simple demonstration assumes valid inputs; it is not a stock validation implementation. The class stores the function once. When `a.receive` is looked up in this ordinary example, the resulting callable is associated with `a`. Calling it with `2` has the same effect here as `Item.receive(a, 2)`. The `self` parameter inside the method refers to A, not B. Both objects use the same class behavior and have separate state.

For an ordinary unshadowed user-defined instance method, `Item.receive` yields the function, so `Item.receive(2)` is not a valid substitute for `a.receive(2)`. It lacks the required explicit argument (in this example `amount`). Python does not prohibit calling the function explicitly through the class with a receiver; using instance syntax is clearer for ordinary callers.

```text
name a ──► Item instance A {sku: 'A', quantity: 5}
                 │ type relationship
                 ▼
           Item class ──► function receive(self, amount)
                 ▲
                 │ type relationship
name b ──► Item instance B {sku: 'B', quantity: 1}

Bound method saved from A:
  __self__ ──► A
  __func__ ──► receive function
```

The arrows represent logical references, not fixed memory addresses. A saved bound method keeps a reference to its receiver; do not keep unnecessary bound methods in long-lived caches. Detailed object lifecycle is a later lesson.

## 5. Class methods from first principles

A class in Python is itself an object. If the operation needs the class, rather than an already existing instance, you can request class binding with `@classmethod`.

```python
# D02 — class-level behavior, no pre-existing object needed
class Job:
    category = "ingestion"

    def __init__(self, job_id):
        self.job_id = job_id

    @classmethod
    def category_name(cls):
        return cls.category


print(Job.category_name())
a = Job("J1")
a.category = "local-shadow"
print(a.category, a.category_name())
print(Job.category_name.__self__ is Job)
print(a.category_name.__self__ is Job)
print(a.category_name.__func__ is Job.category_name.__func__)
```

Expected output:

```text
ingestion
local-shadow ingestion
True
True
True
```

`category_name` does not see A's shadowed `category`, because it reads `cls.category`, and `cls` refers to the class, not A. Access through an instance is permitted but can obscure intention; prefer `Job.category_name()` for class-level behavior. No instance needs to exist for that call. `Job.category_name(Job)` would pass an extra explicit argument and raise `TypeError` in this example.

Class methods may read and change class state. Do not confuse this with operating on every instance individually. For example, if a class method assigns `cls.default_timeout = seconds`, future ordinary lookups of that attribute can observe a new class binding. An instance that saved its own timeout at initialization is unaffected by the class assignment. A mutable class attribute is still a shared object: decorating a method does not fix shared-state leakage. Follow the ownership analysis of 10.03; class-level updates are not automatically synchronized or isolated between threads/processes.

### 5.1 A class method and configuration policy

Here is a controlled demonstration of changing a class-level default. The constructor captures the class value at initialization. Inherited class methods use the derived class when called on that class. The syntax `class BatchJob(Job):` simply declares a class based on `Job`; for now treat it as a new class that can reuse the base behavior. Full rules are covered in 10.06.

```python
# D03 — shared default versus per-instance snapshot
class Job:
    default_batch = 8

    def __init__(self, job_id):
        self.job_id = job_id
        self.batch = type(self).default_batch

    @classmethod
    def set_default_batch(cls, value):
        if type(value) is not int:
            raise TypeError("batch must be an integer")
        if value <= 0:
            raise ValueError("batch must be positive")
        cls.default_batch = value


class BatchJob(Job):
    pass


old = Job("J1")
BatchJob.set_default_batch(16)
print(Job.default_batch, BatchJob.default_batch)
Job.set_default_batch(32)
new = Job("J2")
child = BatchJob("J3")
print(old.batch, new.batch, child.batch)
try:
    Job.set_default_batch(True)
except TypeError as error:
    print(type(error).__name__)
print(Job.default_batch)
```

Expected output:

```text
8 16
8 32 16
TypeError
32
```

| Operation | Class binding `Job.default_batch` | Class binding `BatchJob.default_batch` | Existing/new state |
|---|---:|---:|---|
| Create J1 | 8 | Inherits 8 | J1 captures 8 |
| Call `BatchJob.set_default_batch(16)` | 8 | Own binding 16 | J1 unchanged |
| Call `Job.set_default_batch(32)` | 32 | 16 | J1 unchanged |
| Create J2, J3 | 32 | 16 | J2 captures 32; J3 captures 16 |
| Reject `True` | 32 | 16 | No supported state change |

`type(self)` identifies the concrete class here. This example assumes class defaults are modified through the supported method only; Python also permits direct attribute assignment, which can bypass this check. Do not expose mutable process-wide defaults for request-specific parameters. In a reproducible ML experiment, a configuration snapshot or explicitly supplied value is often preferable. The right policy comes from requirements, not the decorator.

## 6. Static methods from first principles

When an operation needs only its arguments, it does not need `self` or `cls`. A static method is one way to organize such a function under a class name. Its callers must provide all required inputs. It can read module globals or call other functions if you program it to do so; the decorator does not guarantee purity or absence of side effects.

```python
# D04 — a static method and a module-level function
class Item:
    @staticmethod
    def valid(sku):
        return isinstance(sku, str) and bool(sku.strip())


def valid_sku(sku):
    return isinstance(sku, str) and bool(sku.strip())


item = Item()
print(Item.valid(" A "), item.valid(" A "))
print(Item.valid(" "), Item.valid(None))
print(Item.valid is item.valid)
print(hasattr(Item.valid, "__self__"))
print(valid_sku(" A "), valid_sku(" "))
```

Expected output:

```text
True True
False False
True
False
True False
```

Here the operation answers a narrow question about a string; it does not inspect `item`, does not initialize any instance and does not enforce the validity of existing objects. `Item.valid` and `item.valid` retrieve the same underlying user-defined function in this example. `valid_sku` is an ordinary function with the same behavior. There is no inherent speed advantage from using `@staticmethod`. The function's work is the same; call overhead, if important, must be measured in a defined interpreter and workload.

Choose the class location if the operation is naturally part of the public class API or intentionally overridable behavior used by that class. Choose a module function when the utility is reused by unrelated components, does not need the class's interface, or makes dependencies clearer. Avoid a class named `Utils` whose only purpose is to group unrelated functions; a module already organizes names. A static method is not a Java/C++-style access-control or static type-checking feature.

## 7. What the decorators change internally

The `@` syntax applies a callable to the function object when the definition executes. For these two built-ins, it produces an object that controls how later attribute access supplies a receiver. It does not run the body of the method while the class is being defined. The body executes when called. You do not need to implement a decorator yourself yet.

In a simple class body, a definition with `@classmethod` above `def name(cls): ...` is equivalent in effect to defining the function and then assigning `name = classmethod(name)`. The analogous assignment for a static method is `name = staticmethod(name)`. The resulting objects are stored in the class namespace. When normal attribute access finds them, their binding behavior is used.

```python
# D05 — explicit decorator application and namespace inspection
class Example:
    def instance(self, value):
        return value

    def class_name(cls):
        return cls.__name__

    class_name = classmethod(class_name)

    def twice(value):
        return value * 2

    twice = staticmethod(twice)


obj = Example()
print(type(vars(Example)["instance"]).__name__)
print(type(vars(Example)["class_name"]).__name__)
print(type(vars(Example)["twice"]).__name__)
print(obj.instance(3), Example.instance(obj, 3))
print(Example.class_name(), obj.class_name())
print(Example.twice(3), obj.twice(3))
print(obj.class_name.__func__ is vars(Example)["class_name"].__func__)
print(Example.twice is vars(Example)["twice"].__func__)
```

Expected output:

```text
function
classmethod
staticmethod
3 3
Example Example
6 6
True
True
```

The class namespace inspection is different from normal dotted lookup. `vars(Example)` shows the stored definitions, not bound results. `obj.class_name` returns a bound method whose `__self__` is `Example`. `obj.instance` returns a bound method whose `__self__` is `obj`. In the static case, normal lookup returns the wrapped function without attaching a receiver.

```text
                          class namespace
                  +-----------------------------+
                  | instance   -> function f    |
                  | class_name -> classmethod(g)|
                  | twice      -> staticmethod(h)|
                  +--------------+--------------+
                                 |
                    ordinary attribute access
                                 |
          +----------------------+-------------------+
          |                      |                   |
   obj.instance            obj.class_name        obj.twice
   f bound to obj          g bound to Example    h unchanged
   call f(obj, x)          call g(Example)        call h(x)
```

The lower-level mechanism uses descriptors: class attributes that participate in attribute access. At this point, know that these wrappers are not merely annotations and that normal lookup can differ from directly reading a namespace. This diagram assumes an ordinary class, unshadowed methods and no custom attribute hooks. A normal instance attribute can shadow these method names; do not name a field `from_text`, `receive` or another method it must still call. Complete descriptor precedence and MRO belong to Module 13.

### 7.1 Binding and invocation table

For a class `C` with ordinary instance method `m(self, x)`, class method `cm(cls, x)` and static method `sm(x)`, and an instance `obj` of exactly `C`:

| Expression | Conceptual underlying call | Is receiver inserted? |
|---|---|---|
| `obj.m(5)` | `m(obj, 5)` | Yes, instance |
| `C.m(obj, 5)` | `m(obj, 5)` | No; caller supplies instance |
| `C.cm(5)` | Underlying `cm(C, 5)` | Yes, class |
| `obj.cm(5)` | Underlying `cm(C, 5)` | Yes, class |
| `C.sm(5)` | `sm(5)` | No |
| `obj.sm(5)` | `sm(5)` | No |

The underlying calls are conceptual, not instructions to call `C.cm(C, 5)` or `C.sm(obj, 5)`. Those insert unnecessary explicit arguments. A method declared `@staticmethod def m(self, x)` treats `self` as an ordinary explicit parameter and will not supply it automatically. An ordinary method called through an instance with no receiver parameter in its definition generally fails because Python supplies an argument the function is not designed to accept.

## 8. Alternative constructors: from representation to instance

Normal construction is the familiar `Item(sku, quantity)` expression. It invokes the class's construction protocol; for a typical class it creates an object and initializes its state via `__init__`. An **alternative constructor** is a named callable that offers another input representation or a convenience policy and returns an instance. It is not a new special method and need not allocate an object directly. `__init__` is still the initializer, not the method that returns a new instance. Do not return a new object from `__init__`.

A well-designed alternative constructor typically performs these steps:

1. Accept the input representation and verify its type and shape.
2. Parse or convert the representation into the arguments needed by the canonical construction path.
3. Invoke `cls(...)`, which for the ordinary class uses the same initialization path as direct construction.
4. Return the resulting object, or report a clear failure if parsing or domain validation fails.

The roadmap's introductory example illustrates the basic mechanism:

```python
# D06 — roadmap worked example (deliberately minimal)
class Item:
    def __init__(self, sku): self.sku = sku
    @classmethod
    def from_text(cls, text): return cls(text.strip())
    @staticmethod
    def valid(sku): return bool(sku.strip())
assert Item.from_text(' A ').sku == 'A' and Item.valid('A')

print(Item.from_text(" A ").sku, Item.valid("A"))
print(Item.from_text(" ").sku == "", Item.valid(" "))
```

Expected output:

```text
A True
True False
```

The assertion from the roadmap checks one valid case. The second output exposes its limitation: the initializer accepts an empty SKU, even though the independent helper returns `False`. Nothing automatically calls `valid`. Wrong types may also cause an exception from `.strip()`. A teaching example demonstrates syntax; it is not a complete domain contract. Do not simply add `assert Item.valid(sku)` to external input handling. An optimized interpreter can omit assertions. The next sections build a properly checked model. First identify why alternative constructors should usually delegate to a common validated initializer rather than independently writing fields.

### 8.1 Single source of domain invariants

Consider three representations of the same data: direct Python arguments `('A', 3)`, text `'A,3'`, and a dictionary `{'sku': 'A', 'quantity': 3}`. The formats differ, but a stock model still has one meaning for an SKU and a quantity. Parsing is format-specific; domain invariants must be enforced consistently. The direct initializer should not depend on the text delimiter. A text parser should not silently repair invalid business values or discard unknown fields unless the contract explicitly permits that.

```text
Direct typed arguments -------------------------------+
                                                      |
Text record --> from_text --> shape + lexical parsing -+--> cls(sku, quantity)
                                                      |           |
Mapping -----> from_mapping (future exercise) ---------+           v
                                                             __init__
                                                        domain validation
                                                                  |
                                                   valid instance or error
```

For the class method route `cls` is the receiving class. The direct route calls the class explicitly. This is a conceptual flow, not a guarantee for classes that override object creation. The initializer should validate all required data before committing observable state. Keep network connections, file reading, and large external operations outside this little model. A caller can handle exceptions at the application boundary and decide whether to reject a single record or the whole batch. Do not hide errors by returning `None` sometimes and an item at other times unless that is the documented API.

## 9. Why `cls(...)` rather than hard-coding the base class?

A class method inherits the receiver selection from the class on which you invoke it. You can observe the difference with a minimal derived class that shares the initializer. A subclass is a new class related to a base class; it can have different class-level defaults and behavior. This preview does not require you to design inheritance hierarchies yet.

```python
# D07 — compare a receiver-aware constructor and an intentionally bad one
class Item:
    kind = "regular"

    def __init__(self, sku):
        self.sku = sku

    @classmethod
    def from_text(cls, text):
        return cls(text.strip())

    @classmethod
    def broken_from_text(cls, text):
        return Item(text.strip())


class SpecialItem(Item):
    kind = "special"


base = Item.from_text(" A ")
child = SpecialItem.from_text(" B ")
bad = SpecialItem.broken_from_text(" B ")
print(type(base).__name__, base.sku, base.kind)
print(type(child).__name__, child.sku, child.kind)
print(type(bad).__name__, bad.sku, bad.kind)
print(SpecialItem.from_text.__self__ is SpecialItem)
print(child.from_text.__self__ is SpecialItem)
print(type(child.from_text(" C ")) is SpecialItem)
```

Expected output:

```text
Item A regular
SpecialItem B special
Item B regular
True
True
True
```

`SpecialItem.from_text` finds the inherited class method and binds `SpecialItem`, so `cls` is `SpecialItem`. The correct implementation calls that class. The broken one ignores its receiver and constructs a base `Item` even when the caller asks for `SpecialItem`. A value-only test that checks `bad.sku == 'B'` would miss the defect. A test of the required concrete type or child-specific behavior detects it. When the contract promises the exact ordinary class, use `type(result) is SpecialItem`; `isinstance(result, Item)` would also accept a derived instance, so it cannot detect this particular mistake.

| Invocation | Bound class | Construction expression | Result type in D07 |
|---|---|---|---|
| `Item.from_text(' A ')` | `Item` | `cls('A')` | `Item` |
| `SpecialItem.from_text(' B ')` | `SpecialItem` | `cls('B')` | `SpecialItem` |
| `SpecialItem.broken_from_text(' B ')` | `SpecialItem` | `Item('B')` | `Item` |

There is a condition: the receiving class must support the arguments passed by the alternative constructor. If a subclass adds a required constructor argument with no default, an inherited `from_text` that supplies only the old arguments can fail with `TypeError`. Calling `cls` is receiver-aware, not a universal compatibility guarantee. The subclass may need its own construction method or a compatible initializer. Do not silence the error by returning a base object. Nor does Python guarantee that arbitrary customized class construction always returns an instance of that class. Module 13 investigates those exceptional cases. In this lesson we test ordinary classes with compatible initializers.

## 10. Factory functions and method selection

A factory is a callable used to produce objects. A class method can be a factory; a plain function can also be a factory. The name describes a responsibility, not a mandatory design pattern. A plain function might transform input into an object of one fixed class, or deliberately choose between different classes. Factories can be useful when the choice of type belongs to a caller-facing workflow rather than to the type itself. You do not need a factory class for every constructor.

```python
# D08 — module-level factory versus a class-bound constructor
class Item:
    def __init__(self, sku):
        if not isinstance(sku, str):
            raise TypeError("sku must be text")
        sku = sku.strip()
        if not sku:
            raise ValueError("sku cannot be blank")
        self.sku = sku

    @classmethod
    def from_text(cls, text):
        return cls(text)


class SampleItem(Item):
    pass


def make_item(text, sample=False):
    if type(sample) is not bool:
        raise TypeError("sample must be bool")
    selected = SampleItem if sample else Item
    return selected.from_text(text)


print(type(make_item(" A ")).__name__)
print(type(make_item(" B ", sample=True)).__name__)
print(make_item(" B ", sample=True).sku)
try:
    make_item(" ")
except ValueError as error:
    print(type(error).__name__)
```

Expected output:

```text
Item
SampleItem
B
ValueError
```

The `make_item` function owns selection. `Item.from_text` owns the type-specific entry point. `Item.__init__` owns the domain check. Because the subclasses are intentionally identical for this demonstration, the selection would be unnecessary in a real system without a genuine difference in behavior. Do not invent a subclass merely to illustrate a pattern in production. Later, 10.05–06 and M16 examine design choices more deeply.

Use this decision procedure when designing an API:

| Requirement | Usually choose | Why / counterexample |
|---|---|---|
| Update a particular object's fields | Instance method | Needs that instance; a class method may accidentally change shared state |
| Compute a value from the current object's fields | Instance method | Read-only operations may still need `self` |
| Build an object from another representation, respecting the receiving class | Class method | No pre-existing instance; `cls` supplies the requested construction target |
| Read or update intentional class-level configuration | Class method | Requires dynamic class identity; verify sharing and side effects |
| Pure function over inputs tied closely to a class API | Static method or module function | No receiver; choose organization based on usage |
| Parse common data for unrelated models | Module function | Avoid unnecessary dependency on one model class |
| Select between implementations from application policy | Module factory function | Keep selection outside the chosen type when that is clearer |
| One calculation with no persistent state | Module function | No class necessary; class methods are not inherently more maintainable |

Design is a trade-off: keeping a helper in the class makes discoverability easier for class consumers but can couple unrelated callers to the class. Moving it out improves reuse when the behavior has independent meaning. A class method can express construction semantics better than an ad hoc global factory, but subclass contracts must be tested. Use clear names (`from_text`, `from_mapping`, `receive`, `parse_quantity`) rather than ambiguous names such as `process` or `create` when the expected representation matters.

## 11. Guided domain model: a validated inventory record

Now combine the three method forms with a common domain contract. This is a small part of the future inventory domain model project, not the complete project. We intentionally constrain the accepted text format so it can be parsed using basic string operations. Real CSV may contain quoted fields, delimiters and embedded newlines; use the standard-library `csv` reader (M07) for that rather than generalizing the simple `split` here. A row reader should deliver bounded records to the domain construction layer.

### 11.1 Requirements and interface contract

| Interface | Accepted input and result | Failure policy |
|---|---|---|
| `Item(sku, quantity)` | SKU string, surrounding whitespace removed; nonempty ASCII alphanumeric/hyphen, 1–20 characters after normalization; stored uppercase. Quantity is an exact `int` from 0 through 999,999 | Wrong type → `TypeError`; invalid value → `ValueError` |
| `Item.normalize_sku(sku)` | Same SKU rules; returns normalized string; no receiver needed | Same SKU errors |
| `Item.parse_quantity(text)` | String, surrounding whitespace ignored; 1–6 ASCII decimal digits (leading zeros permitted); returns integer | Wrong type → `TypeError`; invalid token → `ValueError` |
| `Item.from_text(text)` | String at most 128 characters; no CR or LF, exactly one comma separating SKU and quantity; surrounding field whitespace permitted | Wrong type → `TypeError`; malformed shape/token/domain → `ValueError` |
| `item.receive(amount)` | Exact positive integer; resulting quantity must not exceed 999,999; returns the new quantity | Wrong type → `TypeError`; invalid amount/overflow of domain bound → `ValueError`; rejected update leaves state unchanged |
| `item.describe()` | Returns `SKU:quantity` for the stored state | Assumes supported initialization and updates |
| `SampleItem.from_text(text)` | Same input format and domain rules; returns a new `SampleItem` with the inherited compatible initializer | Same explicit failures |

`bool` is excluded by `type(value) is int`, since `bool` is a subclass of `int`. This exact-type policy is deliberate for this exercise, not a general requirement for every numeric interface. SKU normalization checks ASCII before converting to uppercase, so input such as `'ß'` cannot become `'SS'` and silently pass the ASCII policy. Only the three supported state operations (initialization, factory construction and `receive`) are considered; direct public assignment remains possible, so the class is not tamper-proof. Controlled access and encapsulation are addressed in the next lesson. The examples use only trusted local synthetic records and no secret data.

```text
                         Item class
               +--------------------------------+
               | normalize_sku(sku)     [static]|
               | parse_quantity(text)   [static]|
               | from_text(cls, text)   [class] |
               | __init__(self, sku, q)          |
               | receive(self, amount)          |
               | describe(self)                 |
               +----------------+---------------+
                                |
                +---------------+----------------+
                |                                |
        Item A {A-17, 3}                  Item B {B-2, 0}
        receive(2) -> 5                   remains 0
```

### 11.2 Complete implementation and trace

```python
# D09 — guided inventory record model
class Item:
    @staticmethod
    def normalize_sku(sku):
        if not isinstance(sku, str):
            raise TypeError("sku must be text")
        sku = sku.strip()
        if not 1 <= len(sku) <= 20:
            raise ValueError("sku length must be 1-20")
        if not sku.isascii() or not all(
            ch.isalnum() or ch == "-" for ch in sku
        ):
            raise ValueError("invalid sku characters")
        return sku.upper()

    @staticmethod
    def parse_quantity(text):
        if not isinstance(text, str):
            raise TypeError("quantity token must be text")
        text = text.strip()
        if not 1 <= len(text) <= 6 or not text.isascii() or not text.isdecimal():
            raise ValueError("expected 1-6 ASCII decimal digits")
        return int(text)

    def __init__(self, sku, quantity):
        normalized = self.normalize_sku(sku)
        if type(quantity) is not int:
            raise TypeError("quantity must be an integer")
        if not 0 <= quantity <= 999_999:
            raise ValueError("quantity out of range")
        self.sku = normalized
        self.quantity = quantity

    @classmethod
    def from_text(cls, text):
        if not isinstance(text, str):
            raise TypeError("record must be text")
        if len(text) > 128 or "\r" in text or "\n" in text:
            raise ValueError("record length or newline invalid")
        fields = text.split(",")
        if len(fields) != 2:
            raise ValueError("expected sku,quantity")
        sku, quantity_text = fields
        quantity = cls.parse_quantity(quantity_text)
        return cls(sku, quantity)

    def receive(self, amount):
        if type(amount) is not int:
            raise TypeError("amount must be an integer")
        if not 0 < amount <= 999_999 - self.quantity:
            raise ValueError("invalid stock increase")
        self.quantity += amount
        return self.quantity

    def describe(self):
        return f"{self.sku}:{self.quantity}"


class SampleItem(Item):
    pass


a = Item.from_text(" a-17 , 003 ")
b = Item(" b-2 ", 0)
print(a.describe(), b.describe())
print(a.receive(2), b.quantity)
print(type(SampleItem.from_text("c,1")).__name__)
print(Item.parse_quantity(" 000007 "))
try:
    Item.from_text("A,-1")
except ValueError as error:
    print(type(error).__name__)
try:
    a.receive(True)
except TypeError as error:
    print(type(error).__name__, a.quantity)
```

Expected output:

```text
A-17:3 B-2:0
5 0
SampleItem
7
ValueError
TypeError 5
```

Walk through `Item.from_text(' a-17 , 003 ')`:

| Step | Receiver / arguments | Operation | Result |
|---:|---|---|---|
| 1 | `Item`, text string | Class method binding inserts `Item` | `cls` is `Item` |
| 2 | text string | Type, length, newline and separator checks | Two fields `' a-17 '` and `' 003 '` |
| 3 | quantity field | `cls.parse_quantity` returns function; call with only token | Integer `3` |
| 4 | class, SKU and integer | `cls(sku, quantity)` invokes ordinary construction | New `Item` being initialized |
| 5 | new instance | `self.normalize_sku(sku)` retrieves static function | `'A-17'` |
| 6 | integer `3` | Domain check, then attribute assignment | Valid A instance |
| 7 | A | Return created object from `from_text` | Caller receives A |
| 8 | A, amount `2` | Check before change; update `self.quantity` | A becomes 5; B stays 0 |

Although `self.normalize_sku(sku)` is called through an instance, no `self` argument is supplied to the static function. This access path lets normal method lookup select the helper associated with the concrete instance's class. In this example the helper does not depend on the instance and is inherited unchanged. Calling `Item.normalize_sku(sku)` would make the fixed base class explicit instead; a module function would be reasonable if every subclass must use the same independent normalization policy. A subclass that overrides a helper can change the contract. Only support compatible subclasses under the stated API; do not treat arbitrary untrusted subclass code as validated by the base class.

The canonical initializer validates direct and parsed input identically. The parser checks the representation; for instance `'1.0'` is not a valid token even if some applications could convert that value to an integer. It does not use `int` as an unrestricted schema validator; the lexical check excludes signed, underscore-containing and non-ASCII digits. The maximum length is a learning policy, not a universal inventory limit. Domain quantity range and error behavior are independently tested below. An amount larger than the remaining capacity is rejected before addition, avoiding a needless operation on an arbitrarily large integer. Because every object stores two independent field bindings and the values are immutable strings/integers, updating A does not mutate B. This is not a guarantee against concurrent updates; M19 owns that problem.

### 11.3 Complexity, resources and safety

Let `n` be the text-record length, `s` the SKU input length and `q` the input token length when called directly. A length/format scan, split and normalization take work proportional to the input examined under the ordinary string-processing model. They can allocate temporary strings and a list with total size proportional to the input. D09 rejects text beyond 128 characters before scanning or splitting, so accepted factory inputs have a small fixed upper bound. For a direct call to `normalize_sku` or `parse_quantity`, `strip()` can inspect and allocate based on the full supplied string before the post-trim length checks. These helper functions do not bound the upstream input size; a production reader should enforce limits before allocating huge records. With the exercise's finite accepted fields, stored state is bounded per item. For `k` independently stored records, holding all items requires storage growing with `k`; method decoration does not make a list of objects lazy. In the bounded accepted numeric range, arithmetic and comparisons involve small integers; Python integers in general are not fixed-width. No exact byte sizes or latency claims are implied. Profile measured workloads in the performance module rather than infer speed from a decorator.

Keep parsing and construction synchronous and local. No `eval`, `exec`, pickle deserialization, arbitrary dynamic imports, credential handling, file access or network calls are needed. Do not log full untrusted records; use sanitized record identifiers and error categories at the application boundary. Reject unsupported input explicitly; do not build a factory that chooses any class supplied by an untrusted string. Resource ownership and cleanup for I/O belong to the caller. This example has no external resource to close.

## 12. Verify the implementation with independent tests

Start from the contract table, not from the implementation. A meaningful test must distinguish correct values from the wrong receiver and the wrong type. It must also demonstrate that invalid operations do not leave an already constructed object in an invalid state. Tests below repeat the exact D09 class definitions so the block is independently runnable. In an actual repository you would import the implementation instead of duplicating it in a test file. The `unittest.TestCase` subclass is a small test scaffold from M09; it is not a lesson in advanced inheritance.

```python
# D10 — automated regression suite
import unittest


class Item:
    @staticmethod
    def normalize_sku(sku):
        if not isinstance(sku, str):
            raise TypeError("sku must be text")
        sku = sku.strip()
        if not 1 <= len(sku) <= 20:
            raise ValueError("sku length must be 1-20")
        if not sku.isascii() or not all(
            ch.isalnum() or ch == "-" for ch in sku
        ):
            raise ValueError("invalid sku characters")
        return sku.upper()

    @staticmethod
    def parse_quantity(text):
        if not isinstance(text, str):
            raise TypeError("quantity token must be text")
        text = text.strip()
        if not 1 <= len(text) <= 6 or not text.isascii() or not text.isdecimal():
            raise ValueError("expected 1-6 ASCII decimal digits")
        return int(text)

    def __init__(self, sku, quantity):
        normalized = self.normalize_sku(sku)
        if type(quantity) is not int:
            raise TypeError("quantity must be an integer")
        if not 0 <= quantity <= 999_999:
            raise ValueError("quantity out of range")
        self.sku = normalized
        self.quantity = quantity

    @classmethod
    def from_text(cls, text):
        if not isinstance(text, str):
            raise TypeError("record must be text")
        if len(text) > 128 or "\r" in text or "\n" in text:
            raise ValueError("record length or newline invalid")
        fields = text.split(",")
        if len(fields) != 2:
            raise ValueError("expected sku,quantity")
        sku, quantity_text = fields
        quantity = cls.parse_quantity(quantity_text)
        return cls(sku, quantity)

    def receive(self, amount):
        if type(amount) is not int:
            raise TypeError("amount must be an integer")
        if not 0 < amount <= 999_999 - self.quantity:
            raise ValueError("invalid stock increase")
        self.quantity += amount
        return self.quantity

    def describe(self):
        return f"{self.sku}:{self.quantity}"


class SampleItem(Item):
    pass


class ItemTests(unittest.TestCase):
    def test_construction_routes(self):
        a = Item(" a-17 ", 3)
        b = Item.from_text(" a-17 , 003 ")
        self.assertEqual((a.sku, a.quantity), ("A-17", 3))
        self.assertEqual((b.sku, b.quantity), ("A-17", 3))
        self.assertIsNot(a, b)

    def test_receiver_aware_construction(self):
        a = SampleItem.from_text("B,2")
        b = a.from_text("C,3")
        self.assertIs(type(a), SampleItem)
        self.assertIs(type(b), SampleItem)
        self.assertIsNot(a, b)
        self.assertEqual((a.describe(), b.describe()), ("B:2", "C:3"))

    def test_static_receiver(self):
        item = Item("A", 0)
        self.assertEqual(Item.parse_quantity(" 007 "), 7)
        self.assertEqual(item.parse_quantity(" 007 "), 7)
        self.assertIs(Item.parse_quantity, item.parse_quantity)

    def test_direct_wrong_types(self):
        for sku, qty in [(None, 1), ("A", True), ("A", 1.0), ("A", "1")]:
            with self.subTest(sku=sku, qty=qty):
                with self.assertRaises(TypeError):
                    Item(sku, qty)

    def test_direct_invalid_values(self):
        for sku, qty in [(" ", 0), ("A B", 1), ("ß", 1), ("A" * 21, 1),
                         ("A", -1), ("A", 1_000_000)]:
            with self.subTest(sku=sku, qty=qty):
                with self.assertRaises(ValueError):
                    Item(sku, qty)

    def test_bad_text_records(self):
        for text in ["A", "A,1,2", "A,", ",1", "A,-1", "A,+1", "A,1.0",
                     "A,١", "A,1_0", "A,0000000", "A,1\n", "A,1\r",
                     "ß,1", " " * 129]:
            with self.subTest(text=text):
                with self.assertRaises(ValueError):
                    Item.from_text(text)
        with self.assertRaises(TypeError):
            Item.from_text(None)
        with self.assertRaises(TypeError):
            Item.parse_quantity(3)

    def test_boundaries(self):
        low = Item.from_text("A,0")
        high = Item.from_text("B,999999")
        self.assertEqual((low.quantity, high.quantity), (0, 999_999))
        self.assertEqual(Item.from_text("Z" * 20 + ",1").sku, "Z" * 20)
        self.assertEqual(Item.from_text(" " * 125 + "A,1").quantity, 1)
        with self.assertRaises(ValueError):
            Item.from_text(" " * 126 + "A,1")
        self.assertEqual(low.receive(999_999), 999_999)
        with self.assertRaises(ValueError):
            high.receive(1)
        self.assertEqual(high.quantity, 999_999)

    def test_receive_isolation(self):
        a = Item.from_text("A,3")
        b = Item.from_text("B,1")
        self.assertEqual(a.receive(2), 5)
        self.assertEqual((a.describe(), b.describe()), ("A:5", "B:1"))
        self.assertEqual(Item.from_text("A,3").quantity, 3)

    def test_rejected_update_nonmutation(self):
        item = Item("A", 5)
        for amount, error in [(True, TypeError), ("2", TypeError),
                              (1.0, TypeError), (0, ValueError),
                              (-1, ValueError), (999_995, ValueError)]:
            with self.subTest(amount=amount):
                with self.assertRaises(error):
                    item.receive(amount)
                self.assertEqual((item.sku, item.quantity), ("A", 5))


if __name__ == "__main__":
    unittest.main()
```

Expected result: nine tests, all passing, runner exit status zero, final `OK`. The elapsed time is not a correctness criterion. `subTest` reports multiple boundary cases separately within a test method. The checks are deliberately based on the public contract and exact class type where that is promised; they do not assert memory addresses or the textual layout of the implementation.

### 12.1 Deliberate defect checks (guided)

Make only one of the following changes at a time in a disposable copy of D10. Keep the tests unchanged. Before execution, identify the test that should fail and why.

- Replace `return cls(sku, quantity)` in `from_text` with `return Item(sku, quantity)`. Predict that subclass construction fails its concrete-type test even though values remain correct.
- Replace `normalized = self.normalize_sku(sku)` in `__init__` with `normalized = sku.strip().upper() if isinstance(sku, str) else self.normalize_sku(sku)`. Predict that at least one direct invalid SKU and one parsed invalid SKU are accepted; the rejection tests should detect them. This is an intentionally defective implementation, not a recommended shortcut.

Run the full suite after each change. Record failing method names and the traceback or failure message. Restore the original code and rerun all tests after each experiment. A test suite that passes both incorrect variants is inadequate for the stated contract. If a failure is caused solely by a syntax mistake introduced during the experiment, correct that mistake and rerun; the aim is to detect a semantic defect. Do not skip tests, use broad catches, or modify expected outcomes to make the mutated code pass.

## 13. Systematic debugging, design review and engineering applications

Start with the observed symptom, form a narrow hypothesis, reproduce it with a minimal local example, inspect the receiver and signature, then repair the cause. Rerun both the original reproduction and the full suite. Error messages can vary by interpreter and version; verify exception types and the relevant behavior rather than rely on the precise wording.

| Symptom | Likely mechanism | Investigation and corrective action |
|---|---|---|
| `TypeError` about missing positional argument | Ordinary instance method called as though it were class method, or wrong initializer signature | Inspect declaration and access path; use the correct receiver or compatible construction interface |
| `TypeError` about too many arguments | Explicit `self`/`cls` supplied to a bound method, or missing decorator on a receiver-free helper | Trace conceptual underlying call; fix declaration/call, not arbitrary extra parameters |
| `AttributeError` for `self` state in class method | Class object used where an instance was needed | Decide whether the operation really belongs to an existing object; use instance method if so |
| Static method references undefined `cls` or `self` | No automatic receiver | Pass necessary inputs explicitly or choose the method form that requires the receiver |
| Wrong concrete class returned | Base class name hard-coded in factory | Check `type(result)`, inspect `__self__`; use `cls` when receiver-aware construction is promised |
| Subclass factory raises `TypeError` | Its initializer requires arguments not supplied by inherited factory | Reconcile constructor contract or override that factory deliberately |
| Invalid direct construction succeeds | Validation only in the factory | Move domain checks to the shared initializer; test direct and every alternative path |
| Helper returns `False` but instance is still created | Validation predicate was not invoked or its result ignored | Enforce an explicit check at the canonical boundary; use appropriate exceptions |
| Calling a method produces “object is not callable” | Instance data shadows a method name | Inspect `vars(instance)` and `vars(type(instance))`; avoid collisions, reproduce in a fresh object |
| Requests influence each other | Method writes class attributes or mutates shared containers | Trace object ownership; keep request-specific state on each instance; verify with multiple instances |
| Unexpected parsing results | Input normalization is more permissive than documented | Compare lexical rules, boundary values and domain range; reject unsupported representations |

Use `type(obj)`, `vars(obj)`, `vars(type(obj))`, `callable(...)`, and bound method `__self__`/`__func__` on known ordinary methods for diagnosis. A static function will not normally expose those bound-method attributes; that is not an error in its implementation. Do not assume all callables are methods or that every object has an instance dictionary. In production, inspection can invoke custom lookup behavior and expose sensitive values; keep these experiments local and use only known synthetic objects. Detailed `inspect.signature` behavior, descriptor hooks and callable metadata belong later. Avoid broad exception handlers masking bugs and avoid using `assert` to validate incoming records.

### 13.1 Industry applications

The following are illustrative designs, not claims that every company uses the same API.

| Domain | Instance operation | Alternative constructor or class operation | Receiver-free operation / boundary |
|---|---|---|---|
| Backend engineering | `order.add_line(...)` | `Order.from_payload(...)` | Parse an allowed external field; authentication belongs to request layer |
| Data engineering | `job.record_result(...)` | `IngestionJob.from_row(...)` | CSV reader in caller; normalization helper |
| DevOps/SRE | `incident.add_event(...)` | `AlertRecord.from_event(...)` | Parse a timestamp in a shared module; no secrets in logs |
| ML engineering | `run.record_metric(...)` | `RunConfig.from_mapping(...)` | Validate a bounded integer or enum-like code; no training in the constructor |
| MLOps | `deployment.describe()` | `DeploymentSpec.from_manifest(...)` | Validate structured config; actual resource provisioning outside model |
| Generative AI / agents | `request.add_observation(...)` | `InferenceRequest.from_payload(...)` | Validate allowed limits; never place conversations in class-wide lists |
| AI infrastructure | `worker.record_usage(...)` | `WorkerConfig.from_record(...)` | Convert units with pure functions; actual concurrency and monitoring later |
| DSA | `node.attach(...)` where contract warrants it | `Node.from_value(...)` if needed | Pure search/count transform is often simpler as a function |

A production API must consider validation, versioning, access control, concurrency, resource lifecycle and error reporting. Those concerns are not solved by a decorator. The narrow in-memory examples give you a reliable local mechanism you can later compose with those systems. When evaluating design, ask whether the method needs an existing instance, whether its type selection is part of the contract, and whether every construction route preserves required invariants. Keep I/O and external API calls separate from constructors in these exercises. A factory may coordinate I/O in a larger system, but such a factory requires explicit ownership, timeout and failure policy; it is beyond the current lesson.

### 13.2 Compatibility notes

The lesson targets Python 3.13. Ordinary function binding, `classmethod` and `staticmethod` are longstanding features. The examples use only built-in functions, basic classes, `str` operations and the standard `unittest` module. Python 3.10 introduced metadata and `__wrapped__` for the built-in wrappers and made the raw staticmethod wrapper callable; no example relies on calling raw wrappers. Python 3.13 removed support for classmethod wrapping other descriptors such as `property` (a previous version-specific feature). Do not combine these decorators with properties in this lesson. The supported behavior is the language/API contract for ordinary classes; no specific bound-method allocation strategy, CPython pointer layout or performance guarantee is assumed. If your environment differs, record its implementation and version and rerun the demonstrations. Static typing of constructor results (including `Self`) is deliberately deferred to M11. Runtime validation in this lesson is explicit, not a consequence of annotations.

## 14. Guided practical coding exercises

All six activities in §§14–15 belong to 10.04, use Python 3.13 and the standard library in the temporary workspace from §3, and require the admission skills in §2. They operate only on small synthetic inputs with no external resources. Unless specified otherwise, use explicit `TypeError` for wrong types, `ValueError` for invalid values, and normal nonoptimized execution. Static checker setup and advanced type forms are not required here. Supply a local script, tests, predicted versus actual outputs, a receiver/ownership diagram, a brief design explanation, and the actual environment and execution evidence for each activity. Remove disposable copies after recording evidence. Time estimates are optional planning guidance, not pass criteria.

### G01 — Predict and inspect all three receivers (beginner, 20 minutes)

**Purpose:** Learn binding by predicting and verifying the actual receiver, rather than memorizing the decorators. Start from D05. Use its three ordinary method declarations and apply the two decorators using `@` syntax rather than explicit assignment. Keep the `Example` API otherwise unchanged.

**Guided steps:** Draw the three class namespace entries and a single object E. For each of `E.instance(3)`, `Example.instance(E, 3)`, `E.class_name()`, `Example.class_name()`, `E.twice(3)`, `Example.twice(3)`, write the underlying function and arguments before running. Inspect `__self__` for the two bound methods and compare the static function identity across access paths. Then make the instance call `Example.instance(3)`, the class call `Example.class_name(Example)` and the static call `E.twice(E, 3)` in separate controlled `try` blocks. Verify that each raises `TypeError`, and explain the missing/extra argument. Do not change the declarations just to make these invalid calls work.

**Independent variation:** Add a second ordinary instance and a new static function that takes two numbers. Predict how both calls differ from an instance method. Use small integer inputs, with 0 as a boundary. Check exact values and receiver identities in at least four independent tests. This exercise assumes valid numeric values for the calculation; it is not a schema validation API. Use only the class and function relationships specified. Time and memory costs are small and bounded by the examples.

**Hints:** (1) identify whether the attribute is looked up through a class or an instance, (2) distinguish the stored wrapper from the retrieved callable, (3) only one receiver should be inserted when one is required. Acceptance: all six valid calls and all three rejection cases match your predictions, the new tests pass, and you can explain why `self` and `cls` names alone do not alter binding.

### G02 — Repair the receiver-aware constructor (beginner–intermediate, 25 minutes)

**Purpose:** Observe a subtle construction bug that value-only tests miss. Use D07, and focus on its base class `Item` and derived `SpecialItem`. They intentionally share a simple initializer. Do not introduce a new inheritance hierarchy.

**Guided steps:** Run D07 and draw two class objects, the inherited method and the returned instances. Predict the type and kind of both `SpecialItem.from_text(' B ')` and `SpecialItem.broken_from_text(' B ')`. Make a failing test for the broken constructor that checks exact type and `kind`. Repair it by using the bound class as the call target. Test the base path and child path separately; then call the fixed factory through an already existing child instance and verify it returns a fresh child, not the same object. Add a negative experiment by giving a new derived class an initializer with an extra mandatory argument; verify that an inherited one-argument factory fails with `TypeError`. Restore the compatible class definitions after the experiment. The original D07 SKU initializer is intentionally minimal: use only valid short strings in those class-identity tests. For validation practice, use the complete D09 model rather than claim D07 rejects blank strings.

**Independent variation:** Use D09 to test a blank SKU, a valid zero quantity, and a child with the same initializer contract. Specify the expected result before execution. Hints: (1) compare `type(result)` with the requested class, (2) inspect `SpecialItem.from_text.__self__`, (3) a class method must forward arguments its receiver actually supports. Acceptance: the original defect is detected, the repaired test and regression suite pass, and the incompatible-child experiment fails in the predicted way. Construction/lookup overhead is not a performance claim; the exercise uses a fixed number of tiny objects.

### G03 — Refactor a static utility and verify unchanged behavior (intermediate, 30 minutes)

**Purpose:** Decide whether a receiver-free operation belongs on a class or in a module and preserve the behavior of public entry points. Start with the D09 static `parse_quantity`, whose valid tokens are 1–6 ASCII decimal digits after stripping whitespace. It returns an integer and raises the documented exceptions for unsupported input.

**Guided steps:** Read its contract and execute D10 first. Extract the helper body into a module-level function of the same name in your disposable script. Keep a class static method that delegates to the module-level function so callers of `Item.parse_quantity` still work. Ensure the delegated call resolves the module function, not the static method recursively. Keep `from_text` delegating through `cls.parse_quantity` so the existing class API and receiver-aware behavior remain intact. Compare results for `'0'`, `' 007 '`, `'999999'`, `'0000000'`, `'١'`, `None`, and `'1.0'`. Run the unchanged D10 suite before and after. Do not weaken the static identity check or change the accepted representation.

**Independent variation:** Explain whether a second unrelated model would now call the module function or the inventory-specific static method, and why. Demonstrate that both entry points agree for each test input and do not mutate any item state. Hints: (1) separate a module name from an attribute name, (2) keep the existing public static method as a thin delegator, (3) compare error types as well as successful values. Acceptance: old callers continue working, regression tests and your new comparison tests pass, and you can explain what would change if the class wrapper were removed. The extraction does not change the asymptotic parsing work; there is an additional delegation call, not a measured speed claim. Clean up the disposable copy.

## 15. Independent coding exercises and integrated problem

Do these without AI-generated solutions. Draw the class, receiver and instance relationships first; specify the expected outputs before coding. The requirements and hints are deliberately incomplete as implementation instructions: you must design, implement, debug and test the solution yourself. The tests and evidence are learner deliverables, not a claim that they have already been executed.

### I01 — Ingestion job from a compact text record (intermediate)

**Problem:** Implement `IngestionJob` for a single in-memory job. The direct initializer accepts a job ID and row limit. ID is a string, stripped to 1–12 ASCII alphanumeric or hyphen characters; store uppercase. Limit is an exact integer (exclude bool), 1–10,000 inclusive. `from_text(cls, text)` accepts `id:limit` with exactly one colon, optional surrounding field whitespace, at most 80 characters and no CR/LF. Limit token must have 1–5 ASCII decimal digits; leading zeros permitted. Use a receiver-free `parse_limit` utility, decide if it should be a static method or a module function and document that decision. All construction routes must obey the same domain rules. Each instance begins with `processed = 0`. An instance method `record_rows(n)` accepts a positive exact integer and increases `processed` by `n` only if the new value is no greater than the row limit. Return the new processed count; reject invalid updates without mutating state. Wrong type → `TypeError`; invalid value/format → `ValueError`.

**Acceptance examples:** `IngestionJob.from_text(' j-2 : 004 ')` has ID `J-2`, limit 4 and processed 0. A second direct job with the same fields is a different object. Recording 3 for the first and 1 for the second leaves independent counts. Recording another 1 for the first is valid; recording a further 1 rejects. Reject `True`, zero, negative, limit 10,001, malformed separator, non-ASCII digits, blank ID and overlong record. Test a derived `SampleJob` with compatible initialization and require `type(SampleJob.from_text('x:1')) is SampleJob`. Provide at least seven named tests covering normal, boundary, invalid, wrong-type and isolation cases. Include a negative mutation test that hard-codes the base constructor. Keep all inputs local; use no file reader or external service.

**Hints:** (1) identify format checks versus domain invariants, (2) convert the token then call the receiving class, (3) validate the new count before changing state. Complexity: bounded record scanning and fixed-size logical state per job in this exercise; describe how storing many jobs changes memory usage. Deliver the interface, implementation, tests, actual output, receiver trace and a paragraph justifying your utility placement. Pass only when all listed contracts hold and you can explain each method type independently.

### I02 — Reproducible ML run configuration (intermediate)

**Problem:** Design `RunConfig` with class default `default_batch = 8`, required run ID string (trim nonblank, up to 20 characters after trim) and optional explicit batch size. The direct constructor uses `None` to mean capture the current default for the concrete class; otherwise accept an exact integer between 1 and 256. Explicitly validate the effective value, even if the class default was modified directly. `set_default_batch(cls, size)` must validate before updating the receiving class's binding. Existing instances retain their snapshots. `from_mapping(cls, mapping)` accepts an ordinary exact `dict` with required key `run_id` and optional key `batch_size`; reject missing/unknown keys, and reject unsupported values. Present `None` means default under this exercise's contract. Do not mutate the input dictionary. Store only normalized strings and integers rather than the dictionary itself. Add an instance method `describe()` that returns `'run_id:batch_size'`. Decide whether validation of a batch size should be a static method or a module function. Do not train or call an AI model.

**Acceptance examples:** Direct R1 captures 8; factory R2 from `{'run_id': ' R2 ', 'batch_size': 4}` captures 4. Update base default to 16, construct R3 using only `run_id`, and expect R1/R2/R3 to hold 8/4/16. A child `EvaluationConfig` uses `set_default_batch(32)` and a compatible initializer, so its factory returns an `EvaluationConfig` with batch 32 while base default remains 16. Verify missing ID, unknown key, blank ID, `True`, 0, 257, string batch, non-dictionary input, invalid class default, present `None` and absent batch. Wrong input type → `TypeError`; wrong domain value or mapping shape → `ValueError`. Restore original class defaults after tests (even on failure) or create fresh local classes for each experiment. At least eight named tests, including an input mapping unchanged test and exact derived result type. Create a counterexample in which live class fallback breaks reproducibility; explain the defect, do not use it as the supported design.

**Hints:** (1) specify absent key versus explicit `None` policy, (2) choose the effective batch value before validating, (3) a class method accessed through an existing instance still uses the class. Complexity: mapping shape checks should be bounded to this small schema; reject unexpected large input promptly, and document that caller-side input allocation is separate. Deliver a receiver trace, class/instance snapshots, tests and reasoning about mutable global defaults. Acceptance: correct isolation, normalization, factory behavior and error contracts, no test-order dependence, and ability to explain why the configuration is not a mutable class-wide request object.

### I03 — Inventory record construction and review (advanced within 10.04)

**Problem:** Implement a new small domain model `StockRecord` without copying D09 verbatim. The normal initializer accepts a normalized nonempty SKU (ASCII letters/digits/hyphen, 1–16 after strip and uppercase) and a nonnegative exact integer quantity from 0 through 10,000. Include a class method `from_row(cls, row)` accepting an ordinary dictionary with exactly the keys `sku` and `quantity`. In this representation, quantity is a string token of 1–5 ASCII decimal digits after strip; leading zeros allowed; convert to an integer, then use normal construction. The direct path accepts an integer, not a token. Reject missing/unknown fields; wrong input type raises `TypeError`, invalid values/record shape raise `ValueError`. Preserve the input dictionary. Add an instance method `reserve_preview(amount)` which returns quantity minus a positive exact integer amount if it does not exceed quantity, otherwise raises the appropriate error. It must not mutate stock; actual reservation state transitions are taught later. Implement a receiver-free predicate or parser with clearly documented behavior; justify static method versus module function. Use a minimal derived `DemoStock` that inherits the same initializer only for receiver-aware verification. No dataclasses, properties, external serialization, database, real customer data, concurrency, or frameworks.

**Acceptance examples:** Direct A with `' a-1 '`, 5 and parsed B with `{'sku': ' a-1 ', 'quantity': '005'}` both describe `A-1` with quantity 5 but are different objects. Preview 5 → 0, preview 2 → 3, stock still 5; preview 6, 0, `True`, `'2'` reject without changing fields. Verify zero initial stock, 10,000 as upper bound, invalid SKU, 10,001, negative, missing key, extra key, malformed token, non-ASCII digits, wrong row type, exact `DemoStock` result type and unchanged original input. Direct and row paths must agree on valid domain state and reject equivalent invalid domain inputs. Write at least nine named tests, including value-equivalence, concrete type, malformed row, independent object identity, and nonmutation checks. Introduce one faulty alternative constructor and one validation bypass in disposable copies; verify a specific test catches each and restore the passing suite. Do not alter acceptance tests after seeing the bug.

**Engineering work:** Define the interface contract and object relationships first, then identify the canonical validation path, representation-specific parser and independent operations. Include a short comparison of direct construction, class-bound alternative construction and a plain factory; explain what design you would choose if this were only a one-shot transformation of a row. Think about direct assignment bypass and caller-side input size. Bound synthetic input and use no external resources. Hints: (1) avoid inferring quantity from the wrong representation, (2) compare the requested class with the returned type, (3) verify state before and after every rejected preview. Deliver implementation, test results, defect/repair evidence, a small design review and independent oral explanation. Acceptance requires every contract scenario, not just the number of tests. This is a lesson-scale preparation for `Projects/01-inventory-domain-model.md`, not a replacement for its larger reservation, repository and state modelling requirements.

## 16. Knowledge assessment and AI-assisted coding verification

Answer the following before using AI or running code, then verify predictions using small independent examples. No complete answer key is included for this assessment.

1. Why is an instance method appropriate for changing one stock item's quantity, even if that operation also uses class-level constants?
2. What is supplied automatically by `obj.m(x)`, `C.cm(x)` and `obj.sm(x)` in the three normal method forms?
3. Why does renaming `self` to `cls` not turn an instance method into a class method?
4. What is different between the stored `vars(C)['cm']` and the retrieved `C.cm`?
5. Why can a class method called through an instance ignore a data attribute shadow on that instance?
6. Why might `C.cm(C, x)` fail even though the declaration has a first parameter called `cls`?
7. Why is a static method not necessarily a pure function, nor a guaranteed performance optimization?
8. Explain why a helper returning a Boolean does not automatically make `__init__` reject bad input.
9. Explain why a class-bound factory usually calls `cls(...)` instead of a hard-coded base class and identify a condition under which that still fails.
10. Distinguish parser validation from domain validation; give an input valid in one representation but not another.
11. Compare a static method with a module function and a module factory. Give a reason not to put a calculation inside a class.
12. Which tests detect a wrong returned class and a bypassed invariant even when the normal input test passes?

**Independent execution trace:** Design a class `Record` with class attribute `kind = 'base'`, an initializer storing `name`, an instance method returning `self.name`, a class method `kind_name` returning `cls.kind`, a class method `from_text` returning `cls(text.strip())`, and a static method `clean` returning trimmed text. Create derived class `Child` with `kind = 'child'`. Create A using `Record.from_text(' A ')` and B using `Child.from_text(' B ')`; set B's own `kind = 'local'`. Without running code, record the receiver and result for A's name method, B's name method, `Record.kind_name()`, `B.kind_name()`, `B.kind`, `B.clean(' C ')`, and `B.from_text(' C ')`. For the last result, state the concrete type, its name and whether it is B. Draw the class and instance namespaces. Then implement from memory and check the trace. Explain any incorrect prediction. This minimal trace assumes valid text and is not a general validation model.

### AI-assisted coding verification

Only after your own attempt, use AI to challenge your explanation, suggest edge cases or review a diff. Treat its code and claims as unverified until tested. Check the receiver, arguments, class and instance ownership, accepted input format, exact returned type and canonical validation path in each proposal. Reject suggestions that replace `cls` with the base class without an explicit fixed-type contract, bypass `__init__`, replace validation with assertions, swallow exceptions, install unneeded packages or run unfamiliar commands. Keep expected outcomes separate from the generated implementation. Test both direct and factory paths and deliberately inject a known defect. Do not allow test deletion, mocked construction replacing the class being tested, or blanket exception catches to conceal failures. Never supply credentials or confidential input to a coding assistant. Independently explain and modify the solution, including when a plain function is better, before marking mastery.

## 17. Mastery gate, evidence and downstream learning

Use this lesson-level gate before advancing. It supports the module completion gate but does not replace it or certify the category. Pass all applicable conditions, not a percentage of them.

| Gate | Evidence required |
|---|---|
| GATE-01 — Admission | Complete diagnostic independently or document remediation and successful retry |
| GATE-02 — Method choice | Explain receiver, access paths and when to prefer a module function; justify four method/factory choices |
| GATE-03 — Binding trace | Predict the independent trace, reproduce and inspect `__self__`/`__func__` where applicable, explain raw namespace versus dotted access |
| GATE-04 — Class state | Demonstrate class binding versus an instance shadow and a snapshot; explain the effect of updating a derived class |
| GATE-05 — Alternative construction | Use normal initialization from a named factory; prove concrete derived type and new object identity; explain incompatible initializer failure |
| GATE-06 — Validation | Enforce representation and domain rules, cover direct and alternative construction, explicit errors and rejected-update nonmutation |
| GATE-07 — Independent coding | Complete I01–I03; all specified acceptance cases pass with independently derived expected results |
| GATE-08 — Defect verification | Detect wrong-type factory and validation bypass in disposable copies, repair and rerun unchanged tests |
| GATE-09 — Evidence and defense | Record actual version, commands, inputs, outputs, tests and limitations; explain and modify the design without AI |

A failed required test, unverified required scenario, inappropriate shared state, invalid construction path, or inability to explain binding blocks mastery. Revisit the smallest failed topic, repair the code and repeat the full gate. If a test is not applicable to a specific interface, record the reason without waiving a required acceptance scenario. Suggested study time is not a mastery criterion.

Use the stage progress tracker and completion evidence standard when available. A minimal local record can contain lesson ID, date, Python version and implementation, environment, commands, expected/observed results and exit codes, tests and failures, class/instance diagrams, defect and repair evidence, method selection justification, AI assistance used, unresolved gaps and remediation. Fill it with actual results. Do not use the predicted outputs or the existence of this file as evidence that you have mastered the lesson.

This completes the teaching sequence for SC01 (10.01–04). The next scheduled lesson is `05-encapsulation-abstraction-and-composition.md` in `SC02-Encapsulation-Composition-Inheritance-and-Polymorphism/`. It builds on the ability to design a clear public interface by protecting state invariants and using object collaboration. 10.06–07 deepens inheritance and `super()`; 10.08–11 develops data models and state transitions; 10.12 reviews and refactors designs. Module 11 provides type contracts, Module 12 explains decorator implementation and Module 13 provides the advanced object-model mechanisms behind this lesson. Later, apply the construction/validation separation to the inventory project, configuration records, data-processing pipelines and AI interfaces. Do not create extra classes solely to use a decorator.
