# Inheritance and super Constructor Chaining

| Curriculum field | Value |
|---|---|
| Discipline | `02-Python Programming & DSA/` |
| Stage | `01-Programming & Computational Thinking/` |
| Category | `C03-Object-Oriented and Advanced Python Programming/` |
| Module | `10-Object-Oriented-Programming-and-Data-Modelling/` |
| Subcategory | `SC02-Encapsulation-Composition-Inheritance-and-Polymorphism/` |
| Lesson | 10.07 — category 07/69; module 07/18; subcategory 03/03 |
| Baseline | Python 3.13; standard library only |
| Suggested study time | 3–4 hours including exercises; allow further time for remediation |

## 1. Purpose and learning outcomes

In the previous lesson, you learned that a derived class can reuse and override behavior defined by a base class. A new question now arises: if a base `Record` requires a key, and an `Item` adds a quantity, how does a newly created `Item` acquire **both** pieces of state? Can the subclass add its own initialization without losing the validation and setup performed by the base class?

The answer is not to copy the base initializer into every subclass. Instead, a subclass must preserve the inherited contract and deliberately coordinate initialization. Python provides `super()` as a way to delegate attribute and method lookup through a class hierarchy without hard-coding the class that will supply the implementation. A chain of initializer calls is one important application of that mechanism.

This is foundational engineering knowledge: a missing initialization step can create an object whose type is correct but whose state is invalid. Such a defect may appear much later, when a caller accesses a missing attribute, reads incorrect configuration or invokes an inherited operation. Learning to reason about construction, ownership and failure prevents an entire category of delayed runtime errors.

By completing this lesson, you should be able to independently:

- Explain ordinary instance creation versus initialization and the inherited initializer selection rule.
- Trace base and derived initialization, including cases where no subclass initializer is defined.
- Implement `super().__init__(...)` correctly, forwarding required arguments and initializing derived fields.
- Explain constructor chaining as conventional terminology, not a sequence of new objects being created.
- Distinguish `super()` from `self`, a base-class object, a direct base-method call and a fresh base instance.
- Inspect a simple method resolution order (MRO) and identify where a `super()` search begins.
- Extend an ordinary inherited method through delegation, without calling an override recursively.
- Preserve base validation and derived invariants, manage failure before publishing the instance and avoid duplicate setup.
- Diagnose skipped, duplicated and incompatible initialization; test inherited state through public behavior.
- Recognize the requirements of cooperative inheritance without implementing advanced multiple-inheritance hierarchies.

**Scope:** ordinary single inheritance with standard class construction; the relationship of `__new__()` and `__init__()` is a brief review of 10.02, not the full construction model of M13.01. Full descriptors and attribute lookup belong to M13.11; full MRO, C3 linearization and cooperative multiple inheritance belong to M13.09–10. M11 owns formal typing, M12 owns context manager implementation and M16 owns comprehensive architecture and patterns. This lesson does not require dataclasses, which follow in 10.08.

## 2. Prerequisites and admission diagnostic

Review [10.06 — Inheritance and Polymorphism](06-inheritance-and-polymorphism.md), [10.05 — Encapsulation, Abstraction and Composition](05-encapsulation-abstraction-and-composition.md), [10.02 — Self, instance methods and init](../SC01-Classes-Objects-Attributes-and-Methods/02-self-instance-methods-and-init-from-first-principles.md), [10.03 — Class and instance attributes](../SC01-Classes-Objects-Attributes-and-Methods/03-class-and-instance-attributes.md) and [10.04 — Method types](../SC01-Classes-Objects-Attributes-and-Methods/04-classmethod-staticmethod-and-alternative-constructors.md). Foundational functions, argument binding (M04), references and mutability (M02), exceptions and validation (M06), basic environment use (M08) and basic testing (M09) are assumed prerequisites, not claims of completed mastery.

| Diagnostic (perform without AI) | Evidence | Revisit if unsuccessful |
|---|---|---|
| Define a class with a required initializer argument and two independent instances | Explain which attributes belong to each instance; predict both values after updating one | 10.01–03 |
| Write `obj.label()` and the equivalent explicit class function call for an ordinary method | Identify the receiver and argument binding | 10.02 |
| Write a function with one required and one keyword-only argument | Explain an omitted argument and a duplicate argument error | M04 |
| Validate a quantity as an exact nonnegative integer | Reject `True`, `-1`, `"3"`; explain TypeError versus ValueError | M06, 10.05 |
| Define a subclass that overrides an ordinary method | Trace what an inherited method calls through `self` | 10.06 |
| Write and execute a test with an independently chosen expected value | Show a failure, correct the implementation and rerun | M09 |

If any diagnostic fails, revise the owning lesson and implement a different small example without assistance. Do not compensate for an inability to trace `self` by memorizing `super()` syntax.

## 3. Study and execution workflow

Use a disposable local workspace outside the curriculum tree. Check your interpreter using `python --version` and `python -c "import platform; print(platform.python_implementation(), platform.platform())"`. Choose a supported Python 3.13 patch release, with `python3` or `py -3.13` if appropriate. No dependencies need installation. No real stock system, data pipeline, model, credentials, network, database, GPU or paid service is required. A prepared M08 virtual environment is sufficient.

Each numbered Python block D01–D10 is a standalone script: copy one fence at a time into a temporary file (for example `demo07.py`) and run `python demo07.py`. For D10, run `python demo07.py -v`. Avoid naming the script `unittest.py`. Run without `-O` (D03 uses a teaching assertion). The expected output blocks are predictions for the supplied code, not your own execution evidence. Record observed output, version, any errors and test results separately. Clean up only the temporary files you created. Use the [Python built-in functions documentation for super](https://docs.python.org/3.13/library/functions.html#super) as a functional reference.

Learning sequence: first predict the selected initializer and draw the receiver; then execute the small example; then introduce a defect, observe the error, explain the cause, test and repair. Study the integrated inventory model only after understanding the small examples. Complete independent exercises before asking an assistant for feedback; do not ask it for full solutions or expected-output answers before making your own predictions.

## 4. Initialization in inherited classes

### 4.1 The problem from first principles

A base class defines a contract shared by a family of objects. Imagine these business requirements:

- Every record must have a nonempty identifying key.
- An inventory item is a kind of record: it has the identifying key and a nonnegative stock quantity.
- A caller using the common record operations should not need a different way to access the key merely because the record is an item.

The class diagram expresses a type relationship, not two allocated objects:

```text
          Record
          + key
          + label()
             ^
             | is-a (inheritance)
            Item
          + qty
```

A single `Item` object needs all the relevant instance state. Calling a base initializer as part of constructing that object is a way to establish the base state on that **same** object. This differs from composition, in which an `Item` might hold a reference to a separate `Record` instance. A base class is not a component object embedded by Python automatically.

### 4.2 Vocabulary and the normal construction sequence

| Term | Meaning in this lesson |
|---|---|
| Base class / superclass | A class from which another class derives |
| Derived class / subclass | A class that extends or specializes a base class |
| Instantiation | Evaluating a class call, such as `Item("A", 2)`, to obtain an instance in the ordinary case |
| Initializer | `__init__`, which initializes the instance already created |
| Constructor | Common informal name for the class-call operation; also sometimes used informally for `__init__` |
| Constructor chaining | Coordinating initialization across related class implementations; here, explicit initializer delegation |
| Receiver | The actual instance supplied as the first argument of an ordinary method, usually called `self` |
| Invariant | A condition that must hold for a usable object at the relevant public boundary |
| MRO | The ordered class sequence used during method resolution |

For a regular user-defined class using the usual class-call behavior, the class call invokes creation through `__new__` and, when the returned object is an instance of the requested class, initialization through `__init__`. Initialization must finish successfully before the expression delivers its normal result. `__init__` returns `None`, either explicitly or by reaching the end. It does not return the initialized object. Returning a non-`None` value raises `TypeError` during normal construction. M13.01 examines the exceptions to the normal construction path and customized creation.

Do not equate a class call with a direct call to `__init__`. Directly calling an initializer on an existing instance is an ordinary method invocation; it can reset fields or repeat side effects and does not create a new instance. In this lesson, avoid reinitializing a published object. Provide a clearly named operation if legitimate reset behavior is required.

### 4.3 D01 — Inherit an initializer without defining a new one

Predict whether `Record.__init__` executes for each `Item` and whether the lists belong to separate instances.

```python
class Record:
    def __init__(self, key):
        self.key = key
        self.notes = []

    def label(self):
        return self.key


class Item(Record):
    pass


a = Item("A")
b = Item("B")
a.notes.append("checked")
print(type(a).__name__, a.label())
print(a.notes, b.notes)
print(Item.__init__ is Record.__init__)
print(a is b)
```

Expected output:

```text
Item A
['checked'] []
True
False
```

`Item` does not define its own initializer, so resolution finds `Record.__init__`. Each class call creates its own ordinary instance and passes it as `self`. The inherited initializer creates a new list each time it runs; no class-level list is shared. The inherited `label()` method operates on the same derived instance. The `pass` statement does nothing; it is not a declaration that prevents inheritance.

```text
Item class ----inherits----> Record class
    ^                             | defines __init__, label
    | instance of                 |
 a (Item)                         | methods execute with a or b as self
    key -> 'A'                    |
    notes -> list ['checked']     |
                                  |
 b (Item)                         |
    key -> 'B'                    |
    notes -> list []              |
```

If the only requirement for an `Item` is behavior already supplied by `Record`, a redundant initializer is unnecessary. If you need additional state, however, the inherited initializer does not know how to create it. This leads to the next problem.

### 4.4 D02 — Defining an initializer does not automatically run the inherited one

This example intentionally creates an invalid object. Predict the state of `bad` and the failure of `label()` before executing.

```python
class Record:
    def __init__(self, key):
        self.key = key

    def label(self):
        return self.key


class BrokenItem(Record):
    def __init__(self, key, qty):
        self.qty = qty


bad = BrokenItem("A", 2)
print(vars(bad))
print(isinstance(bad, Record))
try:
    print(bad.label())
except AttributeError as exc:
    print(type(exc).__name__)
```

Expected output:

```text
{'qty': 2}
True
AttributeError
```

The object exists, `qty` was assigned, and `isinstance` reports membership in the base class family. Yet the inherited `label()` contract fails because `key` was never established. For these ordinary dictionary-backed instances, `vars` is useful for inspecting actual state. It is not a universal way to inspect every Python object. Do not fix this defect by hiding the exception or returning an arbitrary fallback value. Repair the missing initialization step. This illustrates why a membership check is not a proof of a behavioral invariant.

There is a distinction between inherited initialization and automatic chaining: when the child defines no initializer, resolution may find the inherited initializer. When the child defines one, that definition is selected instead, and the child must arrange whatever inherited setup its contract requires. The interpreter does not automatically run every ancestor's initializer in addition to the selected initializer.

## 5. Constructor chaining with `super()`

### 5.1 D03 — The original roadmap example

Now write the simplest valid implementation. First predict the two fields and object identity relationships.

```python
class Record:
    def __init__(self, key):
        self.key = key


class Item(Record):
    def __init__(self, key, qty):
        super().__init__(key)
        self.qty = qty


a = Item('A', 2)
assert (a.key, a.qty) == ('A', 2)
print(a.key, a.qty)
```

Expected output:

```text
A 2
```

The assertion is an illustrative expected-behavior check, not validation of untrusted input. The example assumes valid synthetic inputs; validation is added later. `super()` here creates a proxy used to search the class sequence following `Item`. When the selected inherited `__init__` is accessed through that proxy, it is bound to the current instance. `key` is supplied explicitly; the receiver is supplied by binding. `qty` is handled by the derived initializer after the base call returns.

| Execution step | Active implementation | Relevant state of the one Item |
|---|---|---|
| Evaluate `Item('A', 2)` | Normal class-call machinery | New ordinary Item instance created |
| Enter Item initializer | `Item.__init__(self, key, qty)` | No user fields yet |
| Evaluate `super().__init__(key)` | Lookup after Item finds `Record.__init__` | No user fields yet |
| Execute inherited initializer | `Record.__init__(self, key)` | `key = 'A'` |
| Return to derived initializer | Item implementation resumes | `key = 'A'` |
| Execute assignment and return | `self.qty = qty`; implicit `None` | `key = 'A'`, `qty = 2` |
| Class call finishes | Caller receives object | `a` refers to that Item |

```text
caller: Item('A', 2)
   |
   v
Item.__init__(self, key='A', qty=2)
   |   receiver = the new Item
   |   super().__init__('A')
   v
Record.__init__(self, key='A')
   |   receiver = the same Item
   |   self.key = 'A'
   +--- return None ---> Item.__init__ resumes
                          self.qty = 2
                          return None
                              |
                              v
                       caller receives Item
```

The base initializer can run before or after other derived computations, according to the code and the contract. It is conventional to initialize base state before derived operations that depend on it. But Python does not require `super().__init__` to be the first statement. Validating a child-only argument first is reasonable when validation does not depend on inherited state. The integrated example will use that approach. The critical requirement is that no dependent operation runs before its prerequisites are established, and that successful construction establishes all required state.

### 5.2 What `super()` is and is not

For ordinary instance methods defined directly in a class, zero-argument `super()` uses the defining class and the first argument of the current method. For the specific method defined in `Item`, `super().__init__(key)` has the same relevant behavior as `super(Item, self).__init__(key)`. The runtime receiver may be a further subclass of `Item`; the starting class remains `Item`.

| Expression inside Item's initializer | Effect |
|---|---|
| `super().__init__(key)` | Resolve the next initializer after Item in the receiver's MRO; bind to the same receiver |
| `Record.__init__(self, key)` | Explicitly select Record's initializer and pass the receiver; works for this simple class but hard-codes the selection |
| `self.__init__(key)` | Resolve through the receiver normally; may call the derived initializer again, causing argument error or recursion |
| `Record(key)` | Perform a separate class call, normally creating a different Record instance; does not initialize Item's state |
| `super()` | Obtain a proxy; without accessing and invoking a method it performs no base initialization |

Do not add `self` explicitly when calling the ordinary bound initializer through `super`. Its receiver is already bound. Conversely, a function selected as `Record.__init__` in the simple example is not bound to the instance; explicitly pass `self` in that case. Naming the base directly is not inherently an error, but it is less adaptable to changes in a hierarchy and may bypass participating implementations. Choose one delegation strategy; never call both merely for safety.

## 6. Method overriding and delegation beyond initialization

`super()` is not reserved for initializers. When an override should preserve part of an inherited operation and add something, it can delegate to an implementation later in the MRO, then combine results. The caller still invokes the most appropriate method of the actual receiver, as in 10.06.

### D04 — Extend a label without copying the inherited implementation

```python
class Record:
    def __init__(self, key):
        self.key = key

    def label(self):
        return self.key


class Item(Record):
    def __init__(self, key, qty):
        super().__init__(key)
        self.qty = qty

    def label(self):
        base_label = super().label()
        return f"{base_label}: {self.qty}"


a = Item("A", 2)
print(a.label())
print(Record.label(a))
print(super(Item, a).label.__self__ is a)
```

Expected output:

```text
A: 2
A
True
```

The override calls `super().label()` to retrieve the base contribution. This is not a call to a different object, as the bound receiver check demonstrates. The explicit `Record.label(a)` is a diagnostic comparison, not the same lookup mechanism as `super`. If the base label format evolves, the derived method that delegates to it can reuse the new behavior, provided the resulting contract remains compatible.

An override that calls `self.label()` instead would resolve the ordinary most-specific implementation again. It does not mean “the old label implementation.” In this example that call would recurse. Do not execute unbounded recursion as an exercise; trace the first two calls on paper. Delegation via `super` and delegation through a stored collaborator are different mechanisms: one follows a class lookup sequence, the other sends a request to a separate object. Prefer composition when the requirement is interchangeable unrelated collaborators rather than specialization of a shared record contract.

## 7. What method resolution order actually means

### 7.1 The search rule in a simple hierarchy

MRO stands for **method resolution order**. It provides an ordered sequence of classes in which inherited class attributes and methods can be searched. In a conventional single-inheritance chain it is easy to read: the actual class, its base, further bases and eventually `object`. Ordinary attribute access has additional rules involving instance state and descriptors, covered in M13.11; do not mistake this simplified method search for the complete attribute lookup algorithm.

`super(StartingClass, receiver)` uses the receiver's relevant class order and searches after `StartingClass`. It does not mean “make an instance of StartingClass's parent,” or “always call the immediate parent,” or “start searching at the beginning again.” The found ordinary function is bound to the receiver. If the next class in the order has no requested attribute, lookup proceeds further. If no eligible attribute is found, dotted access raises `AttributeError`.

Inspect the actual class order using `Class.__mro__` (a tuple of classes) or `Class.mro()` (the ordinary built-in class method returns a list). Inspect class names rather than printing implementation-dependent addresses or module-qualified representations.

### 7.2 D05 — Three levels, one receiver

```python
class Record:
    def __init__(self, key):
        print("enter Record", type(self).__name__)
        self.key = key
        print("exit Record")


class Item(Record):
    def __init__(self, key, qty):
        print("enter Item", type(self).__name__)
        super().__init__(key)
        self.qty = qty
        print("exit Item")


class TrackedItem(Item):
    def __init__(self, key, qty, batch):
        print("enter TrackedItem")
        super().__init__(key, qty)
        self.batch = batch
        print("exit TrackedItem")


a = TrackedItem("A", 2, "B1")
print([cls.__name__ for cls in type(a).__mro__])
print([cls.__name__ for cls in TrackedItem.mro()])
print(super(Item, a).__init__.__func__ is Record.__init__)
print(super(type(a), a).__init__.__func__ is Item.__init__)
print(a.key, a.qty, a.batch)
```

Expected output:

```text
enter TrackedItem
enter Item TrackedItem
enter Record TrackedItem
exit Record
exit Item
exit TrackedItem
['TrackedItem', 'Item', 'Record', 'object']
['TrackedItem', 'Item', 'Record', 'object']
True
True
A 2 B1
```

The lookup in the `TrackedItem` initializer starts after `TrackedItem`. The lookup in the `Item` initializer starts after `Item`, even though `type(self)` is still `TrackedItem`. All three implementations update the same instance. The output shows nested calls entering from the most-derived initializer and returning in reverse order; assignments occur at the specific locations written in the code. There is no automatic rule that all fields are assigned in base-to-derived order if you move statements before the delegation.

```text
MRO for TrackedItem:
 index     0            1        2        3
        TrackedItem -> Item -> Record -> object
             |            |
             |            +-- anchor Item: search begins at Record
             +--------------- anchor TrackedItem: search begins at Item
```

Why not use `super(type(self), self)` everywhere? Inside `Item.__init__` invoked with a `TrackedItem`, this expression starts after `TrackedItem`, finds `Item.__init__` again, and can recurse or fail with incompatible arguments. The defining-class anchor, not merely the receiver type, is essential. D05 inspects that erroneous selection without executing a recursive initializer.

For a broader hierarchy, MRO can place a class that is not the lexical direct parent immediately after the defining class. As a conceptual preview, imagine a legal order `Final → FeatureA → FeatureB → Base → object`; a lookup anchored at FeatureA starts with FeatureB. This is a schematic ordered sequence, not a request to calculate a multiple-inheritance hierarchy. It explains why “super always means my parent” is not a reliable general rule. You will calculate and verify such orders in M13.09. Zero-argument `super()` is available in Python 3 (introduced in 3.0). The examples target Python 3.13 and do not depend on CPython-specific memory layout or new 3.13 syntax. Zero-argument `super()` also has context requirements: use it directly inside a normal method with its receiver argument, not in an unrelated module function or a nested function. Explicit two-argument forms exist for other use cases; they are not necessary for ordinary initializer chains.

## 8. Forwarding arguments and preserving initialization requirements

Each initializer is a function with a call contract. Its caller must provide the required parameters in the permitted form. `super()` changes where a method is found, not the rules for binding arguments. It does not inspect your local variables and forward them automatically.

Suppose a base initializer requires a key and a keyword-only source. The subclass owns a separate quantity. It should pass the normalized or validated arguments required by the base, and consume its own arguments. If the base's contract changes, verify every subclass call site. Prefer explicit forwarding in a simple hierarchy: readable names communicate intent and prevent positional mistakes.

### D06 — Required, keyword-only and incompatible arguments

```python
class Record:
    def __init__(self, key, *, source):
        self.key = key
        self.source = source


class MissingSource(Record):
    def __init__(self, key, qty):
        super().__init__(key)
        self.qty = qty


class ExtraReceiver(Record):
    def __init__(self, key, qty):
        super().__init__(self, key, source="local")
        self.qty = qty


class Item(Record):
    def __init__(self, key, qty, *, source="local"):
        super().__init__(key, source=source)
        self.qty = qty


for cls in (MissingSource, ExtraReceiver):
    try:
        cls("A", 2)
    except TypeError as exc:
        print(cls.__name__, type(exc).__name__)

a = Item("A", 2, source="import")
b = Item("B", 0)
print(a.key, a.qty, a.source)
print(b.key, b.qty, b.source)
```

Expected output:

```text
MissingSource TypeError
ExtraReceiver TypeError
A 2 import
B 0 local
```

The first deliberately broken subclass omits a required keyword-only argument. The second passes an unnecessary receiver and therefore supplies too many positional arguments to the bound method. In both cases the call raises a binding error before the base function's body runs. The corrected `Item` names `source` when forwarding it and assigns only `qty` itself. The default is part of the derived initializer's documented interface, not an implicit feature of `super`.

Do not assume that because `Item` is a subtype, the class-call signature of `Item` must be identical to `Record` in every design. An item may require additional fields. However, if a caller expects to instantiate arbitrary record classes through a common constructor interface (for example a receiver-aware alternative constructor from 10.04), the participating classes must honor that call contract or provide a compatible alternative. A factory calling `cls(key)` will not work for a derived class requiring a second non-default quantity. Substitutability of already initialized instances and substitutability of class objects as factories are related but distinct obligations.

Avoid forwarding every argument blindly with `*args` or `**kwargs` just to silence errors. Argument unpacking from M04 is useful when a clearly documented flexible interface actually requires it. For this lesson, explicit named forwarding is the default. An unexpected keyword should not be silently dropped; that would disguise a misspelled option or an incompatible contract.

## 9. Object-state consistency and initialization failure

### 9.1 Define invariants before assigning fields

A class invariant is a statement about the usable object's state. In the later integrated model, a Record key is a normalized nonempty string and an Item quantity is an integer in an explicitly bounded range. A derived object must satisfy both its own and inherited requirements after a successful class call. Write the requirements first, then decide which class owns each invariant.

Initialization may temporarily involve incomplete state. That is usually acceptable while the object remains internal to the construction operation and no code tries to use unfinished fields. The risk appears when the initializer calls a method that expects complete state, publishes the object to other code, opens external resources, starts threads, registers itself globally or otherwise performs observable work before all required steps succeed.

If an initializer raises an exception, the class-call expression does not produce a normal result. That does not mean Python rolls back every mutation or external side effect. A reference published before failure may remain reachable. If an existing variable was being reassigned by a failed class-call expression, it normally retains its previous binding because assignment never completes. Do not rely on immediate garbage collection to clean up external resources. M06 and M12 own explicit cleanup and context management. Here the examples remain local, side-effect-light and deliberately avoid acquiring external resources.

### 9.2 D07 — Duplicate initialization can destroy valid state

```python
class Record:
    def __init__(self, key):
        self.key = key
        self.notes = []


class BrokenItem(Record):
    def __init__(self, key):
        super().__init__(key)
        self.notes.append("created")
        Record.__init__(self, key)  # intentional defect: resets notes


class Item(Record):
    def __init__(self, key):
        super().__init__(key)
        self.notes.append("created")


bad = BrokenItem("A")
good = Item("A")
print(bad.notes)
print(good.notes)
```

Expected output:

```text
[]
['created']
```

Both forms of delegation reach the same implementation in this hierarchy. The second call in BrokenItem creates a new list and discards the receiver's reference to the list containing `"created"`. It may look harmless if you check only `key`. A meaningful test should check the promised observable postcondition (the initial note is present). Duplicate initialization can be more expensive or dangerous in a real system where setup allocates resources or registers a handler. Do not assume initializers are idempotent. Calling once is a design rule for these examples, not a universal runtime restriction: Python will let ordinary code call an initializer again.

### 9.3 D08 — Beware of calling overridable methods too early

```python
class Record:
    def __init__(self, key):
        self.key = key
        self.cached_label = self.label()  # intentional design defect

    def label(self):
        return self.key


class BrokenItem(Record):
    def __init__(self, key, qty):
        super().__init__(key)
        self.qty = qty

    def label(self):
        return f"{self.key}: {self.qty}"


try:
    BrokenItem("A", 2)
except AttributeError as exc:
    print(type(exc).__name__)


class SafeRecord:
    def __init__(self, key):
        self.key = key

    def label(self):
        return self.key


class SafeItem(SafeRecord):
    def __init__(self, key, qty):
        super().__init__(key)
        self.qty = qty

    def label(self):
        return f"{super().label()}: {self.qty}"


a = SafeItem("A", 2)
print(a.label())
```

Expected output:

```text
AttributeError
A: 2
```

The call to `self.label()` in Record resolves to the BrokenItem override because the receiver is already a BrokenItem. That method needs `qty`, which is assigned only after inherited initialization returns. The corrected design calculates the label when requested after construction, so the label always reflects current fields. This is not claimed to preserve the intentionally broken class's cached-label interface; it is an alternative design for the stated requirement of labeling a usable item. If caching were a real documented requirement, you would specify its lifetime, invalidation and initialization policy separately and test it.

Do not solve every such issue by moving child assignments before the base initializer. That may fix a particular dependency but couple the base implementation to hidden subclass setup. Prefer an initializer whose required work depends on its own explicit inputs and clearly established state. Calling an overridable method during initialization can be safe if the hook contract is deliberately designed and every participant preserves it; it is not a good default for beginners or for arbitrary framework extensions.

### 9.4 A cooperative inheritance preview

The three-level chain illustrates a basic cooperation principle: each participant performs its own responsibility and delegates required inherited work instead of guessing which class will run next. In a more general multiple-inheritance design, every participating method must honor a compatible calling and delegation convention, consume the intended arguments and pass remaining arguments correctly. The last participant must accept the final call (for ordinary `object.__init__`, no additional initializer arguments may remain in this conventional chain). A class that stops delegation or explicitly jumps to a named base can skip another required participant; calling two paths independently can duplicate shared setup.

These are design requirements, not promises enforced by `super`. A class may intentionally terminate a chain if the documented contract permits it. `super()` is not a broadcast that visits every ancestor automatically. It performs a lookup; the selected method decides what to do next. In the single-inheritance examples, each subclass forwards the arguments appropriate to its immediate inherited contract. In advanced cooperative multiple inheritance, signatures must be designed to be compatible with the entire chain. We will study C3, diamonds, cooperative keyword consumption, mixins and incompatible hierarchies in M13.09–10. Do not attempt to design a complex hierarchy merely to reuse a few lines.

## 10. D09 — Build a validated inventory record family

We now turn the minimal roadmap example into a local model with explicit business rules. This is a teaching component, not the complete inventory domain project. There is no reservation, persistence, synchronization or distributed consistency model. The project in this module later uses composition and validated stock transitions; it does not require inheriting all inventory objects from Record.

### 10.1 Requirements and responsibilities

For this lesson, choose these bounded policies (not universal inventory standards):

| Requirement | Rule |
|---|---|
| Base identity field | Exact string; raw length at most 64 code points; strip surrounding whitespace; reject empty result |
| Base read interface | `key` is a getter-only property; `label()` returns the key |
| Derived quantity | Exact integer, excluding Boolean and integer subclasses; 0–1,000,000 inclusive |
| Derived read interface | `qty` getter-only; `label()` returns `"<key>: <qty>"` |
| Receive operation | Exact positive integer; resulting stock must not exceed 1,000,000; return new stock |
| Failure policy | TypeError for wrong types; ValueError for unacceptable values; invalid receive leaves previous state unchanged |
| Ownership | Each constructed Item owns its state; shared immutable constants are acceptable; no shared mutable stock |
| Safety | Synthetic local values; no external effects during initialization or receive |

A key that is nonempty after trimming may still contain internal spaces or other characters. We do not claim this is a full SKU format validator, database identifier, global uniqueness check, or authorization policy. Key uniqueness across records belongs to the repository/domain service. The upper bound prevents uncontrolled stock growth in this exercise; production limits must come from real requirements. Public properties make ordinary assignments unavailable, but private-by-convention fields can still be modified by trusted Python code. As in 10.05, this is not a security boundary.

### 10.2 Implementation

```python
MAX_QTY = 1_000_000


class Record:
    def __init__(self, key):
        if type(key) is not str:
            raise TypeError("key must be a string")
        if len(key) > 64:
            raise ValueError("key too long")
        normalized = key.strip()
        if not normalized:
            raise ValueError("key must not be blank")
        self._key = normalized

    @property
    def key(self):
        return self._key

    def label(self):
        return self.key


class Item(Record):
    def __init__(self, key, qty):
        if type(qty) is not int:
            raise TypeError("qty must be an integer")
        if not 0 <= qty <= MAX_QTY:
            raise ValueError("qty outside allowed range")
        super().__init__(key)
        self._qty = qty

    @property
    def qty(self):
        return self._qty

    def receive(self, amount):
        if type(amount) is not int:
            raise TypeError("amount must be an integer")
        if not 0 < amount <= MAX_QTY - self._qty:
            raise ValueError("amount outside available capacity")
        self._qty += amount
        return self._qty

    def label(self):
        return f"{super().label()}: {self.qty}"


a = Item(" A ", 2)
b = Item("B", 0)
print(a.key, a.qty, a.label())
print(a.receive(3), a.label())
print(b.label())
try:
    a.receive(-1)
except ValueError as exc:
    print(type(exc).__name__, a.qty)
try:
    Item(" ", 2)
except ValueError as exc:
    print(type(exc).__name__)
```

Expected output:

```text
A 2 A: 2
5 A: 5
B: 0
ValueError 5
ValueError
```

### 10.3 Walkthrough and design reasoning

1. For `Item(" A ", 2)`, the Item initializer validates quantity before invoking the base. This first step depends only on the argument, not inherited fields. It is deliberately placed before delegation so invalid quantity does not trigger even unnecessary base setup.
2. `super().__init__(key)` invokes the Record implementation for that Item. Record checks type and raw length before normalizing. It stores `_key` only after validation succeeds. The same base rules apply whether Record is constructed directly or through the Item initializer.
3. Back in Item, `_qty` is stored. Successful construction now establishes both invariants. No duplicate copy of the normalized key rule exists in the child.
4. `a.label()` resolves to Item's override. The override delegates to Record's `label()`, which reads the key via its property. The object is already fully initialized, so reading derived quantity is valid.
5. `a.receive(3)` checks type, positive amount and remaining capacity before changing quantity. The returned value is the new stock. Rejecting an invalid operation leaves the previous stock untouched; a failed construction never returns an apparently usable Item.
6. `b` has separate instance state. Changing `a` does not change `b`.

| Object boundary | Invariant / condition | Owner |
|---|---|---|
| Record successfully constructed | `key` nonempty, stripped, length at most 64 | Record |
| Item successfully constructed | Record condition AND `0 <= qty <= MAX_QTY` and exact integer | Record + Item |
| Receive entry | Object already valid; argument checked before mutation | Item |
| Receive success | `new_qty = old_qty + amount`, within range | Item |
| Receive failure | `new_qty = old_qty` | Item |

The derived label is a specialization permitted by a broad common label contract of returning a useful text label for a record. A caller requiring the exact key should use `key`, not assume every override of `label` returns exactly the key. This connects to 10.06: preservation of state alone does not prove substitution; expectations about output and errors matter too.

### 10.4 Complexity, memory and practical limits

Let `n` denote the raw key length in code points. For accepted bounded keys, stripping may inspect characters across the string, so a useful worst-case algorithmic model is O(n) time and up to O(n) additional character storage for a normalized value. The exact allocation and whether an existing string can be reused are implementation details. In this lesson `n <= 64` for inputs that reach normalization. Checking length does not bound the cost of receiving or allocating a huge input before the constructor is called; the boundary must enforce transport limits separately in a real service.

Quantity arithmetic is bounded here, so model its cost as constant with respect to inventory size. Python integers have variable precision in general, so comparing and adding arbitrarily large integers must not be called universally constant-time. `receive` rejects excessive amounts before adding. Under our fixed range, formatted quantity contributes a bounded number of digits to the label. Label construction costs scale with the resulting text length; it creates a result rather than mutating the key.

For `h` ordinary initializer calls in a straightforward chain, there are `h` method invocations and at most `h` active initializer frames at the deepest point; total work includes each initializer's own work and lookup overhead. This is an analytical call-count model, not a claim of exact O(1) dispatch or a benchmark of interpreter optimizations. Do not equate a chain of length `h` with `h` separate allocated instances. There is one ordinary Item instance plus its field references and values, and temporary calls/proxy objects as required by the implementation. For `N` separately stored items, model total object state as proportional to `N` plus the sizes of associated values under the fixed per-item contract. CPython allocation overhead, internal caches, exact byte sizes and measured performance belong to later modules.

The implementation uses getter-only properties to reinforce the boundary introduced in 10.05. Comprehensive property and descriptor mechanics belong to M13.06 and M13.11. Direct `type(x) is int` is an explicit exact-type domain policy that rejects `bool`; in other applications `isinstance` or deliberate conversion may be appropriate. Type annotations would not replace these checks. We deliberately do not require static checker configuration or typed fixtures yet; M11 will teach those mechanisms.

## 11. Contracts, safe design and architecture transfer

### 11.1 Separate the roles of inheritance, construction and composition

A base class should own common requirements for usable members of a class family, not every helper that subclasses happen to need. If a parser, database client or model adapter is an independent capability with its own lifetime, composition is often preferable: the object receives a collaborator, rather than becoming a subtype of that collaborator. A helper function may be better still if all that is needed is normalization of a value.

Use inheritance when an existing family contract genuinely applies; define the initializer that establishes that contract; extend with a derived initializer only when additional state is required. If the class has no new setup, consider inheriting the initializer unchanged. If initialization starts needing many flags, environment variables, expensive I/O and distinct ownership rules, reconsider responsibilities. Move parsing or resource acquisition to explicit boundary functions or components. An initializer should not silently download a model, create a remote job or start a worker merely because an object is being instantiated. Explicit lifecycle methods and later context managers can make such resource operations testable and predictable.

### 11.2 Industry applications (illustrative, not deployments)

| Discipline | Example | What to verify |
|---|---|---|
| Software/backend engineering | A record family with validated identifier and specialized state | Every subclass preserves the identifier contract; invalid objects do not reach repositories |
| Data engineering | A source descriptor specialized by file format | Shared source ID initialized; format-specific parameters forwarded correctly; actual file ownership external |
| DevOps/SRE | A local job descriptor with inherited run metadata | Metadata exists before status/label calls; object creation does not launch an actual process |
| ML/MLOps | A training-job configuration extended by a batch-size setting | Model/run identifier survives specialization; settings validated; no allocation of accelerator resources in initializer |
| Generative AI | A provider configuration with a shared request budget and specific model setting | Budget limits and required fields preserved; credentials are not printed or stored in evidence |
| Agent engineering | A workflow-step descriptor extending a common step contract | Common ID and timeout established before execution; actual orchestration separate |
| AI infrastructure | An inference worker description specialized for a backend | Common configuration initialized; resources acquired explicitly at a separate controlled boundary |

These are examples of where the same reasoning transfers, not instructions to implement a full platform or claims about frameworks. Real framework extension points may impose their own initialization conventions. Read the documented contract and supported version rather than assuming every subclass must call the same method with the same parameters. No class hierarchy guarantees correctness, reliability or scalability on its own.

### 11.3 A failure-ordering checklist

For each initializer, ask which fields it owns, which inherited fields it depends on, what data it forwards, and what operations can fail. Determine whether it performs an observable side effect before validation. If failure can leave a partially published object or acquired resource, redesign ownership and cleanup deliberately. In the local model, if both key and qty are invalid, qty validation runs first. The exercise contract does not promise to report both errors at once. Record validation precedence if callers need a stable error policy. Avoid catching broad exceptions in the initializer merely to produce an incomplete object.

## 12. D10 — Automated regression tests

The following independent script contains the exact model from D09 and a standard-library test suite. Its implementation is repeated so the entire example runs without other files. In an actual project, import the implementation from its own module rather than maintaining two copies. Test public behavior, not a private dictionary layout, and derive expected values from the requirements table. Test methods are separate and each uses its own local instances.

```python
import unittest

MAX_QTY = 1_000_000


class Record:
    def __init__(self, key):
        if type(key) is not str:
            raise TypeError("key must be a string")
        if len(key) > 64:
            raise ValueError("key too long")
        normalized = key.strip()
        if not normalized:
            raise ValueError("key must not be blank")
        self._key = normalized

    @property
    def key(self):
        return self._key

    def label(self):
        return self.key


class Item(Record):
    def __init__(self, key, qty):
        if type(qty) is not int:
            raise TypeError("qty must be an integer")
        if not 0 <= qty <= MAX_QTY:
            raise ValueError("qty outside allowed range")
        super().__init__(key)
        self._qty = qty

    @property
    def qty(self):
        return self._qty

    def receive(self, amount):
        if type(amount) is not int:
            raise TypeError("amount must be an integer")
        if not 0 < amount <= MAX_QTY - self._qty:
            raise ValueError("amount outside available capacity")
        self._qty += amount
        return self._qty

    def label(self):
        return f"{super().label()}: {self.qty}"


class ItemTests(unittest.TestCase):
    def test_base_record(self):
        self.assertEqual(Record(" R ").label(), "R")

    def test_inherited_state_and_label(self):
        item = Item(" B ", 2)
        self.assertIsInstance(item, Record)
        self.assertEqual(item.key, "B")
        self.assertEqual(item.qty, 2)
        self.assertEqual(item.label(), "B: 2")

    def test_invalid_key_types(self):
        for key in (None, 1, True, []):
            with self.subTest(key=key):
                with self.assertRaises(TypeError):
                    Item(key, 0)

    def test_invalid_key_values(self):
        for key in ("", "  ", "A" * 65):
            with self.subTest(key=key):
                with self.assertRaises(ValueError):
                    Item(key, 0)

    def test_key_length_boundary(self):
        self.assertEqual(Item("A" * 64, 0).key, "A" * 64)

    def test_invalid_qty_types(self):
        for qty in (True, "2", 2.0, None):
            with self.subTest(qty=qty):
                with self.assertRaises(TypeError):
                    Item("A", qty)

    def test_qty_boundaries(self):
        self.assertEqual(Item("A", 0).qty, 0)
        self.assertEqual(Item("A", 1_000_000).qty, 1_000_000)
        for qty in (-1, 1_000_001):
            with self.subTest(qty=qty):
                with self.assertRaises(ValueError):
                    Item("A", qty)

    def test_receive_and_isolation(self):
        a, b = Item("A", 2), Item("B", 0)
        self.assertEqual(a.receive(3), 5)
        self.assertEqual(a.label(), "A: 5")
        self.assertEqual(b.label(), "B: 0")

    def test_receive_rejection_preserves_state(self):
        item = Item("A", 999_999)
        for amount, error in ((0, ValueError), (-1, ValueError),
                              (2, ValueError), (True, TypeError),
                              ("1", TypeError)):
            with self.subTest(amount=amount):
                before = (item.key, item.qty)
                with self.assertRaises(error):
                    item.receive(amount)
                self.assertEqual((item.key, item.qty), before)
        self.assertEqual(item.receive(1), 1_000_000)
        with self.assertRaises(ValueError):
            item.receive(1)
        self.assertEqual(item.qty, 1_000_000)

    def test_read_only_public_properties(self):
        item = Item("A", 2)
        with self.assertRaises(AttributeError):
            item.key = "B"
        with self.assertRaises(AttributeError):
            item.qty = 0
        self.assertEqual(item.label(), "A: 2")

    def test_further_subclass_inherits_initializer(self):
        class TrackedItem(Item):
            pass

        item = TrackedItem(" T ", 3)
        self.assertEqual(item.label(), "T: 3")
        self.assertIsInstance(item, Item)
        self.assertEqual(item.receive(1), 4)


if __name__ == "__main__":
    unittest.main()
```

Expected observation: eleven tests complete successfully, with `OK` and exit status zero. Execution time and display order can vary. A `subTest` reports separate failing cases within one test method; it does not change the number of test methods. `assertEqual` checks a required result, `assertRaises` checks the declared exception type, and `assertIsInstance` verifies class-family membership (other assertions verify behavior). The tests call the actual local implementations. No mocks, external systems or `assert`-based external-input validation are necessary.

### Regression test effectiveness experiment (guided)

First save the passing output. Copy D10 into a second temporary script or make a reversible version-controlled edit. Change only Item's `super().__init__(key)` to `pass` in the implementation, not in the tests. Predict which tests will detect the missing base state and skipped validation. Run the unchanged tests and record the failing cases. Restore the original, rerun and record the pass. Next change only that call to `super().__init__("A")`. Predict which valid-key and invalid-key cases will fail. Run, record, restore and rerun. These are deliberate local defect injections; never apply them to a real service. A test suite that still passes after a relevant defect may not be checking the inherited contract. Strengthen the test with an independent expected value rather than altering an expected value to fit bad code.

Also consider a duplication test: D07 shows that checking only the key cannot detect the lost note. Write a separate small test that requires `notes` to contain `"created"` for a correct object. Test the broken and repaired classes in isolation. A behavioral test can only detect observable contract violations; repeated calls with no observable change may require an explicitly specified setup-event contract or targeted instrumentation. Do not claim every duplicate call is detectable merely because eleven tests pass.

## 13. Systematic debugging and design review

### 13.1 Diagnose the first failing boundary

Read the traceback from the innermost error location outward. Determine whether the error occurred during class-call argument binding, inside a base initializer, inside a derived initializer, or in a later public method. Reproduce with a minimal local class family and a known input. Identify the actual receiver type, then inspect `Class.__mro__`. For ordinary dictionary-backed examples, inspect `vars(obj)` only if construction completed or you have a controlled local reference; it is not a repair technique and may reveal sensitive values in real programs. Compare state against the documented invariant.

| Symptom | Likely cause | Investigation | Correction |
|---|---|---|---|
| Construction succeeds; inherited method raises AttributeError | Base setup skipped | Compare subclass initializer, inspect instance fields | Delegate correctly and test inherited behavior |
| TypeError about missing argument | Required inherited argument not forwarded | Read the selected initializer signature and original call | Forward required argument explicitly |
| TypeError about too many arguments | Explicit `self` passed to bound method, or child-only parameters forwarded | Trace argument mapping | Remove extra receiver or unneeded arguments |
| TypeError from non-None init result | Initializer returns a value | Inspect return statements | Initialize state and return None |
| Unexpected reset of initialized state | Base called twice or initializer reused as reset | Trace call and assignment order | Delegate once; provide named reset operation if needed |
| Recursion or repeated same method | `self.method()` in override, or wrong super anchor | Predict first two lookups; inspect MRO | Use correct `super()` in ordinary override |
| Error accessing derived field during base init | Base calls overridable method too early | Trace actual receiver and dependent fields | Avoid premature dispatch, or define explicit safe hook contract |
| Invariant violation after success | Copied/omitted validation or later direct mutation | Test base and child boundaries | Centralize validation in owner and use public operations |
| Apparently missing setup in deeper hierarchy | A participant does not continue required chain | Inspect class order and delegation at each level | Respect compatible chain contract; revisit M13 for complex cases |

Do not generalize exact exception messages across versions. Check the exception class and traceback origin; a TypeError raised by validation is different from a TypeError raised by call binding. Do not catch `AttributeError` broadly around a whole initializer to infer a missing parameter: it might conceal an unrelated programming defect.

### 13.2 Review a class design before implementation

Write a two-column ownership table for base and child fields. Mark whether each initializer depends on another field, whether it reads or writes shared mutable state, whether it delegates, and where validation occurs. Predict call order for both direct construction and construction through a further derived class. Identify which operations may raise and what state or external effects could remain. For each public behavior specify a normal test, an invalid-input test and a cross-instance state test when appropriate. Review the design against composition and plain functions before adding another layer.

### 13.3 Refactoring without silently changing contracts

Suppose a subclass manually duplicates the base's normalization rule. Introduce a characterization test for accepted keys, rejected keys and derived behavior, then replace duplicated setup with the appropriate inherited call. Run the same tests before and after; do not silently change accepted values, exception policy, label semantics or field ownership. A deliberate change to the contract requires a separately documented decision. A base initializer modification may affect every derived instance, even ones that do not define their own initializer, so test at least the base and each relevant child path. The broken examples in this lesson are correction exercises, not valid baseline behavior to preserve.

## 14. Guided practical coding exercises

### Shared exercise setup and evidence standard (applies to G01–G03 and I01–I03)

Associated lesson: 10.07; prerequisites are listed in §2. Use Python 3.13 in the local disposable workspace from §3, standard library only, including `unittest`. Use small synthetic strings and integers, no production data, no network, credential access, external packages, real model or resource acquisition. Inputs are function/class arguments supplied by your test; outputs are returned values, public state or declared exceptions. No CLI parser or persistence layer is required. Use ordinary single inheritance, properties only where specified, explicit argument forwarding, and no custom `__new__`, complex descriptors, multiple inheritance, static-checker dependency, dataclasses or frameworks. Formal static checking is not required in these exercises; explicit runtime checks are required where specified. Keep loops bounded and test input sizes small. Remove temporary scripts only after saving evidence; no special cleanup resources are acquired.

For each exercise: write a contract, draw the class relationship and an instance diagram, predict a trace, implement in a temporary script, write tests from the acceptance table, run and record output and exit status, introduce a reversible defect in the implementation without modifying tests, repair and rerun. Explain the operation costs under the specified bounded inputs, the per-instance references and whether each base/child call is necessary. Deliver the implementation, diagrams, tests, results and a brief no-AI explanation. The acceptance tables specify required behavior, not a complete answer key or algorithm. If a test fails, diagnose the first failing boundary using §13. Guided activities can use the earlier examples; independent activities must be written from memory and requirements.

### G01 — Repair missing inherited state (beginner)

**Purpose and problem:** Start from D02, which intentionally lacks the required inherited key. Make a usable Item family, keeping the key supplied by the caller and the quantity supplied by the child. This exercise reinforces initializer selection, receiver identity and missing-state debugging. For this limited exercise use valid inputs only; no additional validation is required. `Record.label()` returns the key; `Item` inherits that method unchanged. Item's quantity belongs to each instance.

**Guided steps:** Draw the base and derived class. Predict `vars` for the broken instance, execute the original example and save the failure. Add the inherited initializer call before assigning child state. Test `Item("K", 3)` and `Item("L", 0)` separately, then update one quantity and verify the other is unchanged. Finally remove the child initializer entirely in a temporary copy and explain which class-call signature is now available. Restore the corrected class.

| ID | Input or condition | Expected |
|---|---|---|
| G1-01 | `Item("K", 3)` | label `"K"`, quantity 3 |
| G1-02 | `Item("L", 0)` | label `"L"`, quantity 0 |
| G1-03 | Change only first item's quantity to 4 | Second remains 0 |
| G1-04 | Remove the inherited call (defect) | Key-dependent test fails |
| G1-05 | Remove entire child initializer and call with two explicit args | TypeError from inherited signature |

Hints: identify the function selected by the class call; identify the missing field; use the same receiver when forwarding. Expected cost is one base and one derived initializer plus constant-count field assignments for small fixed inputs. Mastery: explain why the missing key error may occur later rather than at construction. Deliver actual failure and repair evidence, not a screenshot alone.

### G02 — Trace argument forwarding and three-level initialization (intermediate)

**Purpose and problem:** Combine D05 and D06 ideas using `Record(key, *, source)`, `Item(key, qty, *, source="local")`, and `TrackedItem(key, qty, batch, *, source="local")`. Preserve each field exactly for small valid synthetic values. `TrackedItem` forwards key, qty and source; it alone assigns batch. Every level logs one deterministic entry marker before delegation and one exit marker after its own setup (print to local stdout only). Do not use a shared mutable class-level log. Focus on call binding rather than additional data validation.

**Guided steps:** Predict the MRO and log order; implement one level at a time, executing after each. Use explicit keyword forwarding for `source`. Test a provided source and the default; record actual output. Temporarily remove source forwarding in Item, so the required Record argument is absent; test the resulting failure and repair. Inspect the bound receiver at one inherited method or use the D05 identity check.

| ID | Input or condition | Expected |
|---|---|---|
| G2-01 | `TrackedItem("A", 0, "B1", source="import")` | Fields A, 0, B1, import |
| G2-02 | Omit source | Fields include source `"local"` |
| G2-03 | Trace successful call | Enter TrackedItem, Item, Record; exit Record, Item, TrackedItem |
| G2-04 | MRO names | TrackedItem, Item, Record, object |
| G2-05 | Remove source from Item's base call | TypeError; no successful object result |

Hints: consume only the fields owned by the current class; remember keyword-only parameters; draw the same receiver through all frames. Cost model: three initializer calls with bounded values. Mastery: explain why `super(type(self), self)` would resolve to the wrong implementation inside Item when receiver is TrackedItem; do not actually recurse. Deliver trace, diagrams, tests and repair log.

### G03 — Detect two initialization defects with unchanged tests (intermediate)

**Purpose and problem:** Use the D09 implementation and D10 suite. Preserve the stated inventory contract and verify base validation through derived construction. Include both injected defects described in §12, one at a time, in an isolated temporary copy. Add an independent test based on D07's promised initial note to demonstrate detection of a duplicate initialization effect. The note exercise uses a separate minimal local class, not a new field in the inventory model.

**Guided steps:** Run the passing baseline; predict affected tests for each mutant; make a one-line production edit; rerun without changing tests; capture nonzero exit and evidence; restore immediately and rerun. For the duplicate case, define the required note behavior and independently write a test expecting one initial note. Compare broken and repaired implementations using that test. Never weaken tests to obtain a pass.

| ID | Condition | Expected |
|---|---|---|
| G3-01 | Original D10 | All eleven tests pass |
| G3-02 | Skip inherited initializer | At least one inherited-state or validation test fails/errors |
| G3-03 | Hard-code key `"A"` in forwarding | At least one key propagation or validation test fails |
| G3-04 | Duplicate setup after writing note | Test expecting `['created']` fails for BrokenItem |
| G3-05 | Repair each defect | Original intended behavior and tests pass |

Hints: choose inputs differing from the hard-coded value; check inherited invalid-input handling rather than checking only a happy path; compare public state not exact traceback text. Complexity and safety: bounded local runs, no uncontrolled recursion or external state. Mastery: explain which requirement each test protects and distinguish an observed test failure from proof of complete correctness.

## 15. Independent coding exercises and integrated problem

Follow the shared setup and evidence standard in §14. No complete solutions are provided. Derive independent expectations before coding. The exercises progressively remove implementation guidance while retaining precise behavioral contracts. The numerical and text limits are learning policies, not production standards.

### I01 — Named counter (beginner)

**Problem and objective:** Implement a base `NamedRecord(name)` and a derived `Counter(name, count=0)`. The base validates an exact string of raw length at most 32, strips surrounding whitespace and rejects a blank result; `name` is a getter-only property. The child validates an exact integer between 0 and 100 inclusive and exposes getter-only `count`. `increment()` increases count by one and returns it; at 100 raise ValueError without change. `label()` in the base returns name; the child extends it to `"<name>: <count>"` by delegation. Wrong input types raise TypeError, invalid values raise ValueError. Do not change name during increment. Use one inherited initializer call and no duplicate normalization.

| ID | Input/operation | Expected |
|---|---|---|
| I1-01 | `Counter(" C ")` | name `"C"`, count 0, label `"C: 0"` |
| I1-02 | increment twice | returns 1, 2; label `"C: 2"` |
| I1-03 | count 99; increment then increment again | 100, then ValueError; count remains 100 |
| I1-04 | `Counter(" ")`, name 33 characters | ValueError |
| I1-05 | name None, count True or string | TypeError |
| I1-06 | count -1 or 101 | ValueError |
| I1-07 | two counters, increment one | other count unchanged |
| I1-08 | assign to either public property | AttributeError; previous values intact |

Hints (use in order only if blocked): first assign field ownership; next derive which arguments each initializer consumes; then plan validation and delegation; finally test one base-contract failure through the derived class. Cost: bounded string normalization and bounded integer increments; explain why no extra base instance is needed. Deliver class and object diagrams, trace of one construction, code and tests, mutation evidence, and a defense explaining why a simpler function might be sufficient if no state were needed.

### I02 — Bounded data-ingestion job descriptor (intermediate)

**Problem and objective:** Implement `Job(job_id, *, source)` and `BatchJob(job_id, batch_size, *, source)`. Job owns two normalized identifiers: exact strings, each raw length 1–40 and nonblank after stripping. Its getter-only properties expose those values, and `describe()` returns `"<job_id>@<source>"`. BatchJob adds an exact integer batch size 1–512 inclusive, getter-only property, and extends `describe()` to `"<job_id>@<source> batch=<batch_size>"`. Add a further subclass `TaggedBatchJob` that accepts a required `tag` (exact string raw length 1–20, stripped, nonblank) and forwards the Job and BatchJob requirements explicitly. Its `describe()` appends `" tag=<tag>"` to the inherited description; expose getter-only tag. Use no networking, file reads, real ingestion or job submission. Wrong type is TypeError, invalid value ValueError; missing required parameters produce ordinary binding TypeError. No object publication during construction.

| ID | Input or case | Expected |
|---|---|---|
| I2-01 | `Job(" J1 ", source="local")` | `"J1@local"` |
| I2-02 | `BatchJob("J1", 512, source=" local ")` | `"J1@local batch=512"` |
| I2-03 | `TaggedBatchJob("J2", 1, " T ", source="csv")` | `"J2@csv batch=1 tag=T"` |
| I2-04 | missing source or tag | TypeError |
| I2-05 | job_id/source/tag wrong type | TypeError |
| I2-06 | each identifier blank or above respective raw limit | ValueError |
| I2-07 | batch size 0 or 513 | ValueError |
| I2-08 | batch size True, float, string | TypeError |
| I2-09 | try changing each public property | AttributeError |
| I2-10 | inspect MRO | TaggedBatchJob, BatchJob, Job, object |

Hints: draw a three-level ownership table; make source keyword-only in all relevant signatures; calculate each returned label from its immediate inherited result; test base-invalid inputs through the deepest class, not only directly through Job. Do not call `self.describe()` in an initializer. Complexity: each bounded identifier may require scanning, and description length grows with the combined fields; count the three initializer calls. Deliver tests for every level and both boundaries, predicted/actual MRO trace, a missing-forwarding defect and repair, plus a design note comparing subclassing to composing independent job settings. Explain why the model is merely metadata, not a data pipeline.

### I03 — Local inference-budget configuration family (challenge)

**Problem and objective:** A simulated AI service needs a validated configuration family, not actual inference. Design base `RequestConfig(request_id, *, max_tokens)` with getter-only `request_id` (exact string, raw length at most 48, trimmed nonblank) and `max_tokens` (exact int 1–4096). Define `describe()` returning `"<request_id> limit=<max_tokens>"`. Derived `ModelRequest(request_id, model, *, max_tokens)` adds `model` (exact string, raw length at most 40, trimmed nonblank), getter-only property, and extends `describe()` by appending `" model=<model>"`. A separate composed `UsageTracker(config)` accepts an already valid RequestConfig or subclass instance; other input types raise TypeError. It owns a getter-only count `used` starting at zero and a `record(amount)` operation that accepts exact positive integers up to the remaining configured allowance. It returns the new used count. Wrong types raise TypeError; invalid values or exceeding allowance raise ValueError; rejection leaves count unchanged. Two trackers may deliberately share one config, but must not share usage state. Treat config objects as trusted, stable through their public API; deliberate non-public mutation is outside this exercise contract. No actual tokenizer, API, model inference or cost calculation is involved. A budget counter alone cannot enforce an external provider's token accounting.

Use inheritance for the shared request configuration contract and composition for tracking. Explain why a `UsageTracker` is not a kind of `RequestConfig`. Do not put used count in a class attribute or mutate config to account for usage. Keep constructors side-effect-free beyond their own field assignments. If there is a need to parse external records later, use a separate explicit boundary; do not add speculative flexible keyword forwarding.

| ID | Input/operation | Expected |
|---|---|---|
| I3-01 | `RequestConfig(" R ", max_tokens=1)` | ID R, limit 1, description `"R limit=1"` |
| I3-02 | `ModelRequest("R", " local ", max_tokens=10)` | `"R limit=10 model=local"` |
| I3-03 | invalid base ID or model blank/too long | ValueError; wrong type TypeError |
| I3-04 | limit 0 / 4097; True / string | ValueError; TypeError respectively |
| I3-05 | limit 4096 | accepted |
| I3-06 | tracker receives non-config | TypeError |
| I3-07 | tracker with limit 10 records 4 then 6 | returns 4 then 10 |
| I3-08 | record 1 at limit; record 0 or -1; True or string | ValueError for invalid values, TypeError for wrong types; unchanged state |
| I3-09 | two trackers share limit-10 config; only A records 4 | A used 4, B used 0, config max_tokens unchanged |
| I3-10 | attempt public assignment to ID, model, limit or used | AttributeError; state preserved |
| I3-11 | further subclass of ModelRequest without initializer | valid inherited construction and description |

Hints: specify base/derived contracts first; determine how much of the base validation belongs in the child (ideally none of the duplicated checks); plan a reference diagram where two trackers point to one config; test a wrong key or limit in the derived constructor and an over-budget operation in the tracker. Derive cost in terms of bounded text lengths and independent tracker state. Deliver source, independent tests, acceptance log, one deliberately introduced skip-super or wrong-forwarding defect, repair, and a short design review. Independently add a further subclass that adds one new setting without changing the tracker, and defend its inherited construction and behavior. This exercise is a bridge toward ML/AI engineering, not a production token enforcement mechanism.

## 16. Knowledge assessment, independent trace and AI-assisted verification

Answer without execution or AI, then check your reasoning using small experiments. Explain causes and effects, not just definitions.

1. Distinguish a class call, `__new__` and `__init__` in the ordinary construction sequence. Why must `__init__` return None?
2. What happens if a derived class defines no initializer? What changes when it defines one?
3. Why is a base initializer call not the construction of a separate base instance? Draw the receiver.
4. Explain `super().__init__(key)` versus `Record.__init__(self, key)` versus `Record(key)`.
5. Why does explicitly passing `self` to `super().__init__` usually cause a signature problem in the examples?
6. In the three-level example, where does the search begin inside Item when the receiver is TrackedItem? Why does `super(type(self), self)` differ?
7. Can `super()` skip a class in the order that does not define the requested method? What if no later class supplies the attribute?
8. How can forwarding valid arguments but calling the base initializer twice damage state? Which test would expose the D07 defect?
9. When is validating the child argument before delegation appropriate? What conditions must hold at successful construction?
10. Why can `self.label()` called from a base initializer raise an error in a derived instance even when the base state exists?
11. Explain why class membership does not establish initialization correctness, and why constructor compatibility is separate from instance behavior compatibility.
12. What does cooperative initialization require from participants, and why is `super()` not an automatic traversal of all ancestors? Which module owns detailed C3/multiple-inheritance design?

**Independent execution-tracing challenge:** Write from memory three single-inheritance classes `Entity`, `MeasuredEntity`, and `LabeledEntity`. Entity accepts `key` and stores it, MeasuredEntity requires an additional `count`, and LabeledEntity requires a `prefix` supplied as keyword-only. Each initializer prints its class name on entry and exit and forwards the needed arguments explicitly. Each defines `label()`; the base returns key, the middle appends count and the last prepends prefix. Specify separators before coding. For the call `LabeledEntity("X", 3, prefix="P")`, write the complete expected entry/exit sequence, resulting attributes, label, actual receiver in every initializer, MRO and next lookup anchor before running. Then independently predict the effect of removing delegation from the middle initializer while leaving child fields intact. Write a test of the full label and repair. Explain why a direct call to an existing object's initializer is not the same as constructing a new instance. No full implementation or trace answer is supplied.

**AI-assisted review:** implement your first version and expected cases independently. You may ask AI to review a small diff, propose counterexamples or explain a traceback after your attempt. Inspect the actual changes: did the assistant remove `super`, pass extra `self`, change the base signature without changing subclasses, hard-code a key, duplicate validation, insert a global registry, call overridable methods too early or use class-level mutable state? Did it quietly replace an explicit error with a default? Does an annotation or property get misrepresented as runtime enforcement or a security boundary? Require tests of base invariants through derived construction and reject any edit that weakens or removes tests. Do not install unknown dependencies, execute untrusted commands or expose real identifiers, configuration or secrets. Save the accepted/rejected changes and rerun unchanged tests against a deliberate defect. Finally implement a different two-level initializer chain without AI and justify every argument and state assignment.

## 17. Mastery gate, completion evidence and downstream learning

Complete these lesson-level gates before advancing your learning. They support, not replace, the scheduled module completion gate. Reading, generating a file or copying a passing suite is not evidence of independent mastery.

| Gate | Independent acceptance evidence |
|---|---|
| GATE-01 — Admission | All prerequisite diagnostics completed or remediated and retried |
| GATE-02 — Construction reasoning | Explain class call versus initializer, return requirement, inherited selection and single receiver with diagram |
| GATE-03 — Chaining | Implement a two-level chain, forward positional and keyword-only arguments, show preserved base and child state |
| GATE-04 — MRO and delegation | Inspect and correctly explain simple three-level MRO; contrast defining-class and receiver-type anchor; extend an ordinary method using super |
| GATE-05 — Invariant and failure | Demonstrate invalid base and child inputs rejected, valid independent state, nonmutating invalid operation and why failure is not automatic rollback |
| GATE-06 — Debugging | Diagnose missing and duplicate setup plus premature override call; show correction and independently reason about error origin |
| GATE-07 — Independent implementation | Complete I01–I03 with tests for stated acceptance cases and explain composition decision |
| GATE-08 — Test integrity | Demonstrate detection of both D10 defects with unchanged tests, restore and rerun; demonstrate a duplicate-initialization test |
| GATE-09 — Defense and evidence | Complete knowledge assessment and independent trace, add a further subclass without assistance, document limitations and defend the solution |

Critical blockers: inability to trace the receiver and selected initializer; missing inherited state or validation; failed required tests; unresolved invalid-state mutation; recursive or duplicate unintended initialization; or inability to independently modify and explain the code. Revisit the smallest failed concept, fix the implementation, rerun the applicable regression suite and repeat the failed gate. Do not average a critical failure away with unrelated correct answers.

**Evidence to retain:** lesson ID, actual Python implementation/patch/OS and workspace, dependency list (standard library only), commands, class and object diagrams, contracts, predicted and observed traces, expected versus actual results, test logs and exit codes, defect edits and repairs, assumptions, AI assistance and rejected suggestions, independent explanation and remaining remediation. Keep data synthetic and secrets out of logs. Use approved stage tracking and completion evidence templates where available; this local checklist is not a substitute for those standards.

**Downstream connection:** This lesson completes SC02 topic coverage. Next: [10.08 — Dataclasses and data models](../SC03-Dataclasses-Enums-and-State-Modelling/08-dataclasses-and-data-models.md), where generated initialization and data-oriented object design reduce boilerplate. Do not assume generated dataclass initializers call arbitrary base initializers or validate fields; those rules will be studied in 10.08–10.10. Then 10.11 models legal states and 10.12 reviews class design. The scheduled inventory domain model project combines validated state, composition and tests; choose inheritance only when a genuine family contract justifies it. M11 develops static interfaces; M13.01 and M13.09–11 deepen object creation, MRO and lookup; subsequent architecture, data, ML and AI engineering disciplines reuse these foundations. Advance only after the current learning gate has been independently satisfied.
