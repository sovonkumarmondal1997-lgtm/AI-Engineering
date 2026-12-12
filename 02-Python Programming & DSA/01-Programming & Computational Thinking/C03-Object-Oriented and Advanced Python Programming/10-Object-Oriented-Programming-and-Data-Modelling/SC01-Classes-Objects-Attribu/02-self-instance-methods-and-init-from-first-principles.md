# Self, Instance Methods and Initialization from First Principles

| Curriculum field | Value |
|---|---|
| Discipline | `02-Python Programming & DSA/` |
| Stage | `01-Programming & Computational Thinking/` |
| Category | `C03-Object-Oriented and Advanced Python Programming/` |
| Module | `10-Object-Oriented-Programming-and-Data-Modelling/` |
| Subcategory | `SC01-Classes-Objects-Attributes-and-Methods/` |
| Lesson | 10.02 — category 02/69; module 02/18 |
| Baseline | Python 3.13; standard library only |
| Suggested study time | 2.5–3.5 hours, plus remediation |

## 1. Purpose and learning outcomes

In File 01, you created a class, constructed two objects and assigned attributes to them. That was enough to explore identity and state, but it left callers responsible for remembering every required field. A class that permits objects to start with missing or invalid data can fail far from the line where the defect originated. We now solve that problem through **instance methods and explicit initialization**.

By the end of this lesson, you should independently be able to:

- Explain what `self` represents, why it appears in method definitions and why callers usually omit it.
- Trace ordinary function access through a class versus bound method access through an instance; inspect the receiver and underlying function.
- Define an initializer with required and optional arguments, create valid per-instance attributes, and explain the order of object construction at a conceptual level.
- Distinguish a local name, an instance attribute, an argument, a method's return value and a state change.
- Explain why `__init__` initializes an existing object and must return `None`, while `__new__` participates in creation.
- Implement query methods and state-changing methods, validate inputs before mutation, and test independent instances and aliases.
- Diagnose missing `self`, duplicate receiver arguments, missing state, spelling errors, wrong signatures, invalid initialization and shared mutable input.
- Defend a small class's responsibilities and contracts without AI assistance.

This lesson prepares you for File 03 (class and instance attributes), File 04 (other method types), Files 05–07 (encapsulation, composition and inheritance), the inventory domain model project and later typed interfaces. It does not teach descriptor implementation, metaclasses, customized allocation or full inheritance resolution. Those belong to their respective later files.

## 2. Prerequisites and admission diagnostic

File 01 is the direct prerequisite. Review M02 identity, references, mutability and dictionaries; M04 parameters, argument binding, return values and scope; M03 conditions; M06 exceptions and validation; and M09 basic testing. Use M08 environment guidance if needed. Earlier computer fundamentals explain memory and process boundaries; here we reason in terms of Python objects, not physical RAM addresses.

Before starting, independently complete these checks:

| Task | Expected competence | Revisit if blocked |
|---|---|---|
| Create two empty instances, assign different `sku` attributes, inspect `vars()` | Class, instance and separate state | 10.01 |
| Assign another name to one instance and mutate through that name | Explain identity and aliasing | 10.01; M02.20–21 |
| Write a function with one required argument and one default | Distinguish parameter, argument and return | M04.01–03 |
| Reject a negative quantity and explain a traceback | Explicit exceptions, not silent failure | M06.01–03, 07–08 |
| Write a test with a separately derived expected result | Correctness evidence | M09; M04.16 |

Do not advance merely because you recognize the syntax. If a check fails, make a smaller experiment and repeat it without AI. Prerequisite mastery is established by your evidence, not by the existence of a previous lesson file.

## 3. Study workflow and safe environment

Use a local, disposable practice directory, separate from production code. Check `python --version` (on Windows, use `py -3.13 --version` if `python` does not select your interpreter). Use the supported Python 3.13 patch release available in your approved environment; the examples require no third-party packages, GPU, paid API or network access. Run without `-O` so demonstration assertions are enabled. If you cannot access a suitable interpreter, trace on paper and mark execution competence pending rather than treating a prediction as a test.

Each numbered demonstration is a complete standalone Python script. Copy one block into a new file such as `d01.py`, review it and run `python d01.py` (or the verified equivalent interpreter command). Never paste shell prompts into a Python file. Save the testing block as `d09.py` and run `python d09.py -v`. Keep each script independent; several intentionally reuse the same class name. All errors shown are controlled local failures, not instructions to break a real application. Work with synthetic SKU and job identifiers only. No credentials, real requests or persistent database changes are needed. Stop if unexpected errors or uncontrolled resource use occur; close the process and inspect the traceback. Remove only your own disposable files when finished, or retain them as evidence. All stated outputs are expected results for your run, not claims about your machine.

Study sequence: predict → read and trace → type by hand → execute → compare → change one input → introduce and repair one defect → write tests → defend the design independently.

## 4. From functions to instance methods

Suppose a warehouse keeps a count for each item. With a dictionary, a caller passes the record into each function. This is perfectly reasonable. An object is useful when one participant has a meaningful lifetime and several operations that act on its state.

```python
# D01 — explicit receiver with an ordinary function

def receive(record, units):
    record['quantity'] += units
    return record['quantity']


first = {'sku': 'A', 'quantity': 2}
second = {'sku': 'B', 'quantity': 10}
print(receive(first, 3))
print(second['quantity'])
```

Expected output:

```text
5
10
```

The function's first parameter is the record to change. We can express the same relationship through a class: `first.receive(3)` communicates which participant receives stock. It does not make the computation more correct by itself. Correctness still depends on the method's implementation and contract. The first two demonstrations deliberately use trusted synthetic inputs to isolate binding; production-like validation is introduced in section 9.

```python
# D02 — migrate a manually populated record to an instance method
class Item:
    def receive(self, units):
        self.quantity += units
        return self.quantity


first = Item()
first.sku = 'A'
first.quantity = 2
second = Item()
second.sku = 'B'
second.quantity = 10

print(first.receive(3))
print(second.quantity)
print(vars(first))
```

Expected output:

```text
5
10
{'sku': 'A', 'quantity': 5}
```

Both versions implement the same operation on these inputs. In D02, `receive` lives on the class, while each instance owns its own quantity attribute. There is no need to repeat the operation's implementation for each instance. However, callers must still manually attach `sku` and `quantity`. Section 7 eliminates that obligation.

## 5. What `self` actually means

### 5.1 Terminology

| Term | Meaning in this lesson |
|---|---|
| Instance method | Behavior defined as an ordinary function on a class and accessed through an instance |
| Receiver | The object to which the method is bound |
| `self` | Conventional name of the first parameter receiving that object |
| Parameter | A name declared in a function signature |
| Argument | An object supplied to a call |
| Binding | Establishing the association of a method with its receiver; also used in M04 for mapping arguments to parameters |
| Bound method | Callable carrying a receiver and underlying function |
| Initializer | `__init__`, the special method preparing an already created instance |
| Invariant | A condition required to hold at defined boundaries, e.g. stock is a nonnegative integer |

`self` is an ordinary parameter name, not a Python keyword, not a global variable, and not a copy of the object. Python's method binding supplies the receiver as the first argument of the underlying ordinary function. The convention is important for clarity and tooling. Use `self` rather than inventing another name even though the interpreter does not require that spelling.

For an ordinary class with a function `receive` and no attribute override affecting it:

```text
first.receive(3)         ordinary instance invocation
        │
        └── conceptually equivalent to Item.receive(first, 3)

function parameters:       self            units
argument objects:           first's object  integer 3
```

Do not pass `first` again in the ordinary instance form. In the explicit class form you must provide the receiver. This equivalence is for the ordinary method defined here, not a universal rewriting rule for descriptors, overridden attributes, class methods or static methods.

### 5.2 Trace the receiver and the local frame

When `first.receive(3)` is invoked, the function's execution has a local binding called `self` referring to the same object as `first`. `units` refers to the supplied integer. `self.quantity += units` reads the current quantity, computes an integer result, and assigns the result to the instance attribute. The integer is immutable; the item changes which integer its attribute references. Returning `self.quantity` gives the caller a result. It does not return or copy the entire item.

| Step | `first.quantity` | `second.quantity` | Local `units` | Explanation |
|---|---:|---:|---:|---|
| Before D02 call | 2 | 10 | — | Two objects |
| Enter receive | 2 | 10 | 3 | Receiver is first object |
| Assign new quantity | 5 | 10 | 3 | Update only receiver |
| Return | 5 | 10 | — | Result is 5; local call ends |

### 5.3 Class access, instance access and a stored bound method

A function defined on a class is available through the class name as a function. Access through an instance normally produces a bound method. The parentheses perform the call; retrieving the attribute alone does not execute the method body. You can store a bound method and invoke it later.

```python
# D03 — inspect binding and invoke the same behavior three ways
class Item:
    def label(self, prefix='SKU:'):
        return prefix + self.sku


a = Item()
b = Item()
a.sku = 'A'
b.sku = 'B'

saved = a.label
print(saved.__self__ is a)
print(saved.__func__ is Item.label)
print(b.label.__self__ is b)
print(a.label('ID:'))
print(Item.label(a, 'ID:'))
print(saved('ID:'))
a.sku = 'C'
print(saved())
assert a.label.__func__ is b.label.__func__
```

Expected output:

```text
True
True
True
ID:A
ID:A
ID:A
SKU:C
```

The two read-only inspection attributes `__self__` and `__func__` identify the bound receiver and original function. These are useful in a debugging experiment, not an interface you should build your inventory business rules around. `Item.label` in this example is a function, not a Python 2-style unbound method object. The saved callable still references `a` after its state changes; it has not cached the label's previous result. Do not rely on repeated lookups returning the same method object's identity or on a particular allocation strategy for immediate calls.

```text
                           class object: Item
                           label -> function F
                                    ▲       ▲
                                    │       │ underlying function
 a ──> object A (sku='C') <── saved bound method
          ▲                          receiver
          │
          └─ self during saved()
 b ──> object B (sku='B') ── instance of the same Item class
```

The class function is reused; each call has its own local parameter bindings. A retained bound method also holds a reference to its receiver, so it can keep that object reachable. This matters later for callbacks in long-lived services. It is not a promise about when memory is reclaimed. Full descriptor lookup and lifecycle analysis belong to M13.

## 6. Local variables, instance attributes and mutation

An assignment such as `quantity = 4` binds a local name inside a method. `self.quantity = 4` updates an attribute of the receiver. Assigning to `self` itself merely changes the local receiver name; it does not redirect the caller's name. A method can read attributes, update attributes, return computed values or combine these according to a documented contract. Prefer a clear distinction between observation and state change.

```python
# D04 — local rebinding is not attribute mutation
class Counter:
    def local_only(self, amount):
        quantity = self.quantity + amount
        return quantity

    def add(self, amount):
        self.quantity += amount

    def rebind_receiver(self):
        self = Counter()
        self.quantity = 99
        return self


counter = Counter()
counter.quantity = 2
alias = counter
print(counter.local_only(3), counter.quantity)
print(counter.add(3), alias.quantity)
other = counter.rebind_receiver()
print(counter.quantity, other.quantity, counter is other)
```

Expected output:

```text
5 2
None 5
5 99 False
```

The first method computes a value without modifying the object. The second updates the original object's attribute; both names see the change. Because `add` has no explicit return, it returns `None`. The third constructs a different object and binds its local `self` to that object. The caller's `counter` remains unchanged. The third is a demonstration of semantics, not a recommended design.

A local variable exists for the execution of a call (unless references escape through other mechanisms); an instance attribute can remain accessible after the call as long as the object remains reachable. Do not confuse the lifetime of a name with the lifetime of its referenced object. Two distinct instances can also reference the same mutable list; separate instances do not guarantee deep independence.

## 7. Why initialization is necessary

Imagine that a new caller forgets to set `quantity` after `Item()`. The first stock update will fail with an `AttributeError`. The real defect was the incomplete initialization, not the arithmetic. We want the class's normal construction interface to state what is required and set up a consistent starting state.

### 7.1 Syntax and execution of `__init__`

```python
# D05 — the roadmap's minimal initializer, with explicit type checking
class Item:
    def __init__(self, sku):
        if not isinstance(sku, str):
            raise TypeError('sku must be a string')
        if not sku.strip():
            raise ValueError('sku must not be blank')
        self.sku = sku.strip()

    def label(self):
        return self.sku.upper()


a = Item('a')
print(a.sku)
print(a.label())
print(Item.label(a))
assert a.label() == Item.label(a) == 'A'
assert type(a) is Item
print(vars(a))
```

Expected output:

```text
a
A
A
{'sku': 'a'}
```


`__init__` is pronounced “dunder init” (double underscore on each side). It is a special method recognized by Python. The caller passes `'a'`, not a receiver. The ordinary class call arranges for an instance to exist before invoking the initializer. The parameter `sku` is local; assigning `self.sku` records the normalized string on that particular object. The first check rejects values of the wrong type, and the second rejects a blank string. The method has no explicit return, so it returns `None`. `Item('a')` returns the initialized object, not the initializer's return value.

This small example strengthens the roadmap's original empty-SKU check to reject whitespace-only strings and nonstrings. It does not uppercase stored identifiers; `label()` uppercases the presentation only. Normalization policy must be chosen deliberately when building the final inventory project.

### 7.2 Object creation versus initialization

For an ordinary class call, with no customized construction:

```text
caller evaluates Item('a')
          │
          ▼
 creation mechanism (__new__) supplies a new instance
          │
          ▼
 __init__(instance, 'a') executes
          │
          ├─ rejects invalid input -> exception; no successful result
          │
          └─ initializes attributes, returns None
          ▼
 class call returns the initialized instance
          │
          ▼
 caller binds its name a to that object
```

`__new__` is responsible for supplying the object. `__init__` configures the object after creation. A class call normally performs both stages; advanced custom construction can alter this sequence (for example, when `__new__` returns an object of another type). Do not override `__new__` for ordinary state initialization. M13.01 teaches that mechanism in detail. Calling `a.__init__('new')` directly invokes initialization again on the existing object; it is not normal object creation and may reset existing state. Avoid using it as a reset API. A failed constructor expression does not bind a new result to the assignment target, but any external side effects already performed by the initializer are not automatically undone. Avoid I/O and publishing the partially initialized receiver during construction.

| Expression | Role | Normal result |
|---|---|---|
| `Item` | Reference to the class | Class object |
| `Item('a')` | Call the class | Initialized Item |
| `a.__init__` | Retrieve bound initializer | Callable bound to a |
| `a.label` | Retrieve bound query | Callable bound to a |
| `a.label()` | Invoke query | String `A` |

### 7.3 Required and optional initialization parameters

Required parameters communicate what callers must supply. Defaults are for genuine common behavior, not a way to disguise missing required state. With `def __init__(self, sku, quantity=0):`, `Item('A')` uses the default quantity; `Item('A', 5)` supplies it positionally; `Item(sku='A', quantity=5)` makes the call explicit. Missing or unexpected arguments cause `TypeError` during argument binding. A provided argument of the wrong type is not automatically rejected unless the operation or explicit validation rejects it. Do not use a mutable list as a default to represent per-instance data. That topic builds on M04 and is revisited in File 03.

```python
# D06 — correct initialization, multiple objects and nested-state ownership
class Item:
    def __init__(self, sku, quantity=0):
        self.sku = sku
        self.quantity = quantity
        self.tags = []

    def add_tag(self, tag):
        self.tags.append(tag)


a = Item('A', 2)
b = Item(sku='B')
a.add_tag('fragile')
print(a.sku, a.quantity, a.tags)
print(b.sku, b.quantity, b.tags)
print(a.tags is b.tags)
assert a is not b and b.tags == []
```

Expected output:

```text
A 2 ['fragile']
B 0 []
False
```

Here each evaluation of `[]` produces a new list. This is not a claim that every input passed into an initializer is copied. If a constructor simply assigns an externally provided list, the caller and the instance may share it. D06 uses trusted inputs to isolate per-instance creation; section 9 adds validation. Detailed class-level shared state belongs to File 03.

## 8. Understand errors before fixing them

A traceback tells you the location and error type, not necessarily the original cause. For method calls, first check the receiver, the call form and the method definition; for state errors, check which initializer actually ran and whether every path sets required fields.

```python
# D07 — controlled negative examples; each failure is expected
class MissingSelf:
    def label():
        return 'A'


class MissingAttribute:
    def __init__(self, sku):
        sku = sku.strip()  # local binding, not an attribute

    def label(self):
        return self.sku


class BadReturn:
    def __init__(self):
        return self


class Item:
    def __init__(self, sku):
        self.sku = sku

    def label(self):
        return self.sku


# Each function delays the failing expression until called.
cases = [
    ('missing self', lambda: MissingSelf().label(), TypeError),
    ('missing attribute', lambda: MissingAttribute('A').label(), AttributeError),
    ('non-None initializer', lambda: BadReturn(), TypeError),
    ('missing constructor argument', lambda: Item(), TypeError),
    ('duplicate receiver', lambda: Item('A').label(Item('B')), TypeError),
    ('class call without receiver', lambda: Item.label(), TypeError),
]
for name, operation, expected in cases:
    try:
        operation()
    except expected as exc:
        print(name, type(exc).__name__)
    else:
        raise AssertionError(f'{name}: expected failure did not occur')
```

Expected output:

```text
missing self TypeError
missing attribute AttributeError
non-None initializer TypeError
missing constructor argument TypeError
duplicate receiver TypeError
class call without receiver TypeError
```

The lambdas are small deferred functions from M04; the loop isolates each expected exception so you can observe subsequent cases. Unexpected errors propagate. Error-message wording can vary with Python versions; reason about the exception class and relevant stack frame, not an exact string.

| Symptom | Typical cause in an ordinary class | Correction |
|---|---|---|
| Takes 0 positional arguments but 1 was given | No first receiver parameter | Define `def label(self):` |
| Too many positional arguments | Passed the receiver twice | Use `a.label()` or `Item.label(a)` |
| Required argument missing | Constructor or method call incomplete | Supply a meaningful required argument |
| Attribute missing | Local assignment or typo, or skipped initialization | Assign correct `self.attribute` on all valid paths |
| Initializer returns non-None | `return self` or another value | No return, or bare return/`return None` |
| Method unexpectedly not callable | Attribute name collides with method name | Rename state field; inspect `vars(a)` |
| Output shows a method instead of value | Forgot parentheses | Call `a.label()` when result is wanted |
| Other item changes | Aliases or shared mutable nested state | Inspect `is`, create independent owned state |

Debug sequence: reproduce with the smallest input; read the final exception and frame; inspect `type(obj)`, `vars(obj)` (only ordinary dictionary-backed instances), expected signature and, if meaningful, `method.__self__`; state one hypothesis; change one cause; rerun failing and passing tests. Do not catch `Exception` to hide a programming error. Never print full object state in production if it may contain secrets. Use synthetic attributes for introspection here.

## 9. Engineering a small, valid inventory object

Now translate requirements into a class instead of simply placing functions inside a class. A stock item needs a nonblank string identifier, a nonnegative integer quantity and a way to receive or issue positive quantities. An issue must not exceed available stock. This simplified model has no reservations, persistence, concurrent writers, network calls or real inventory effects. It is an intermediate learning model, not the full M10 project.

### 9.1 Design the contract before coding

| Operation | Preconditions | Postconditions / result |
|---|---|---|
| `Item(sku, quantity=0)` | string, nonblank after trimming; quantity is exact `int`, nonnegative | stores trimmed SKU and supplied quantity |
| `label()` | valid instance | uppercase display label; no mutation |
| `receive(units)` | exact positive int | quantity increases by units; returns new quantity |
| `issue(units)` | exact positive int, at most current quantity | quantity decreases by units; returns new quantity |
| Invalid operation | wrong type, out-of-range amount or oversell | raises documented exception; no state change for rejected operations |

We choose exact integers (`type(value) is int`) to exclude `bool`, which is a subclass of `int`, and also exclude integer subclasses. That is a policy for this exercise, not a universal rule. Other applications may deliberately accept subclasses or explicitly parse numeric text at a boundary. Wrong type raises `TypeError`; correct type but invalid value raises `ValueError`. This choice is part of the behavioral contract. A quantity of zero is valid at initialization but is not a positive adjustment. Display normalization is separate from stored SKU normalization. The invariant is `type(quantity) is int and quantity >= 0`, assuming clients use the supported operations. Public attributes can still be directly reassigned in this teaching model; File 05 introduces better controlled mutation and M13 teaches managed attributes. Do not represent this model as resistant to arbitrary callers or threads.

### 9.2 Implementation and behavior

```python
# D08 — validated inventory model
class Item:
    def __init__(self, sku, quantity=0):
        if not isinstance(sku, str):
            raise TypeError('sku must be a string')
        clean_sku = sku.strip()
        if not clean_sku:
            raise ValueError('sku must not be blank')
        if type(quantity) is not int:
            raise TypeError('quantity must be an integer')
        if quantity < 0:
            raise ValueError('quantity must be nonnegative')
        self.sku = clean_sku
        self.quantity = quantity

    def label(self):
        return self.sku.upper()

    def receive(self, units):
        if type(units) is not int:
            raise TypeError('units must be an integer')
        if units <= 0:
            raise ValueError('units must be positive')
        self.quantity += units
        return self.quantity

    def issue(self, units):
        if type(units) is not int:
            raise TypeError('units must be an integer')
        if units <= 0:
            raise ValueError('units must be positive')
        if units > self.quantity:
            raise ValueError('insufficient stock')
        self.quantity -= units
        return self.quantity


a = Item(' a ', 5)
b = Item('B', 2)
print(a.sku, a.label(), a.quantity)
print(a.receive(3))
print(a.issue(8))
try:
    a.issue(1)
except ValueError as exc:
    print(type(exc).__name__, a.quantity)
print(b.quantity)
```

Expected output:

```text
a A 5
8
0
ValueError 0
2
```


**Walkthrough.** `__init__` checks the entire supplied input before recording the attributes. `label()` has no state-changing assignment. `receive` validates the adjustment before adding it; `issue` validates before subtracting. A valid issuance may leave exactly zero; a subsequent positive issuance is rejected before mutation. `b` retains its initial quantity. The failure guarantee in this lesson concerns rejected domain operations under the stated ordinary single-threaded use, not atomic recovery from all system failures.

```text
Item
  instance data: sku, quantity
  behavior: label(), receive(units), issue(units)

       a ──> Item instance A: sku='a', quantity=5
       b ──> Item instance B: sku='B', quantity=2

       a.receive(3) -> A: 8, B: 2
       a.issue(8)   -> A: 0, B: 2
       a.issue(1)   -> ValueError; A: 0, B: 2
```

### 9.3 Reason about correctness and trade-offs

Let `q` be quantity and `n` a positive adjustment. For a valid receive, `q >= 0` and `n > 0` imply `q + n >= 0`. For a valid issue, `0 < n <= q` implies `q - n >= 0`. The invalid path raises before assignment, so the previous state remains. This reasoning depends on the starting invariant; arbitrary public attribute writes bypass the contract. Python integers do not have a fixed-width overflow limit, but huge values cost memory and processing time. For bounded training inputs and a fixed number of attributes, each stock update is constant in the number of inventory records. This is not an unconditional constant-time bound for arbitrary-precision arithmetic: integer operations depend on operand size. For a SKU of length `k`, trimming or uppercase conversion may traverse the text and require space proportional to its length (for ordinary Unicode strings); do not infer a fixed memory footprint for objects or exact performance from this abstraction. Creating `n` independent small fixed-size items requires state growing with `n` plus referenced values. No measurements or latency guarantees are implied. A pure function can still be better for a simple calculation; keep unrelated I/O, transport and persistence outside the domain model. Repeated validation in the two methods is acceptable at this teaching stage; later extract a helper if it improves clarity and testability.

## 10. Verify behavior independently

A successful run with one valid input is not enough. Use literal expected results from the contract rather than recomputing the expected result with the method under test. Test normal operations, zero boundaries, invalid types, blank SKU, missing required arguments, oversell, failed-operation state preservation and independent receivers. Assertions in the demonstrations are checks, not a substitute for explicit input validation; Python can disable ordinary assertions with `-O`.

The next script is self-contained. `unittest` is included with Python. Its `TestCase` syntax uses a library base class; you need only understand that the runner executes methods named `test_*` for now. Inheritance mechanics belong to File 06. The tested `Item` repeats D08 so the script can run without import paths. In a real codebase the tests should import the actual implementation rather than maintain a second implementation.

```python
# D09 — automated contract tests
import unittest


class Item:
    def __init__(self, sku, quantity=0):
        if not isinstance(sku, str):
            raise TypeError('sku must be a string')
        clean_sku = sku.strip()
        if not clean_sku:
            raise ValueError('sku must not be blank')
        if type(quantity) is not int:
            raise TypeError('quantity must be an integer')
        if quantity < 0:
            raise ValueError('quantity must be nonnegative')
        self.sku = clean_sku
        self.quantity = quantity

    def label(self):
        return self.sku.upper()

    def receive(self, units):
        if type(units) is not int:
            raise TypeError('units must be an integer')
        if units <= 0:
            raise ValueError('units must be positive')
        self.quantity += units
        return self.quantity

    def issue(self, units):
        if type(units) is not int:
            raise TypeError('units must be an integer')
        if units <= 0:
            raise ValueError('units must be positive')
        if units > self.quantity:
            raise ValueError('insufficient stock')
        self.quantity -= units
        return self.quantity


class ItemTests(unittest.TestCase):
    def test_initial_state_and_default(self):
        a = Item(' a ')
        self.assertEqual((a.sku, a.quantity), ('a', 0))
        self.assertEqual(a.label(), 'A')
        self.assertEqual((a.sku, a.quantity), ('a', 0))

    def test_binding(self):
        a = Item('a')
        self.assertIs(a.label.__self__, a)
        self.assertIs(a.label.__func__, Item.label)
        self.assertEqual(a.label(), Item.label(a))
        self.assertEqual(a.label(), 'A')

    def test_independent_state_and_alias(self):
        a, b = Item('A', 2), Item('B', 10)
        alias = a
        self.assertIsNot(a, b)
        self.assertEqual(a.receive(3), 5)
        self.assertEqual(alias.quantity, 5)
        self.assertEqual(b.quantity, 10)

    def test_exact_depletion(self):
        a = Item('A', 4)
        self.assertEqual(a.issue(4), 0)
        self.assertEqual(a.quantity, 0)

    def test_bad_initialization(self):
        for sku in ('', '   '):
            with self.subTest(sku=sku):
                with self.assertRaises(ValueError):
                    Item(sku)
        with self.assertRaises(TypeError):
            Item(None)
        with self.assertRaises(ValueError):
            Item('A', -1)
        for quantity in (True, 1.5, '2', None):
            with self.subTest(quantity=quantity):
                with self.assertRaises(TypeError):
                    Item('A', quantity)
        with self.assertRaises(TypeError):
            Item()

    def test_invalid_adjustments_preserve_state(self):
        a = Item('A', 4)
        for operation in (a.receive, a.issue):
            for value, error in ((0, ValueError), (-1, ValueError),
                                 (True, TypeError), (2.5, TypeError),
                                 ('2', TypeError), (None, TypeError)):
                with self.subTest(method=operation.__name__, value=value):
                    with self.assertRaises(error):
                        operation(value)
                    self.assertEqual((a.sku, a.quantity), ('A', 4))

    def test_oversell_preserves_state(self):
        a = Item('A', 2)
        with self.assertRaises(ValueError):
            a.issue(3)
        self.assertEqual((a.sku, a.quantity), ('A', 2))
        self.assertEqual(a.issue(2), 0)
        with self.assertRaises(ValueError):
            a.issue(1)
        self.assertEqual(a.quantity, 0)


if __name__ == '__main__':
    unittest.main()
```

Expected summary: seven tests run successfully; elapsed time and verbose formatting vary. Subtests provide additional cases without increasing the top-level test count. `assertRaises` verifies a particular exception type; subsequent state assertions verify the failure contract. A test that only checks an exception could miss a mutation before the exception.

**Guided fault injection.** In a disposable copy, change `receive` to subtract rather than add; run the complete suite and identify the failing test. Restore the original method. Then change the oversell check from `units > self.quantity` to `units >= self.quantity`; the exact-depletion test must fail. Restore and rerun all tests. Do not weaken assertions, catch failures in the runner, or change the expected result to match a defect. Record each failing case and repair separately.

## 11. Transfer to professional engineering

| Domain | Example instance state | Example instance behavior | Boundary to respect |
|---|---|---|---|
| Software/backend | inventory item, order ID and count | receive, issue, compute summary | database transactions and access control are external |
| Data engineering | ingestion batch ID and processed rows | record successful rows | no actual file or database ingestion in this lesson |
| DevOps/SRE | bounded local health-check statistics | record sample, calculate count | no real service probes or global mutable counters |
| ML/MLOps | experiment identifier and local metrics | record observations | training and model registry integration come later |
| Generative AI | local request budget estimate | record synthetic usage | no provider API calls, tokenization or billing claims |
| Agentic AI | task record and step count | record completed step | legal transitions and orchestration belong later |
| AI infrastructure | model worker configuration and usage count | report capacity | concurrency, isolation and resource scheduling are separate |

A class is justified when state and behavior share a meaningful responsibility. Do not turn a stateless normalization helper into a large class solely to use OOP. Conversely, a stateful component with a clear construction contract is often easier to test and maintain than disconnected fields modified across many functions. Initialization should be predictable and inexpensive; expensive resource acquisition and cleanup need explicit ownership (M06/M12). The examples are local models, not production-ready inventory, monitoring or AI services.

## 12. Guided practical exercises

Common environment and evidence rules apply to every G and I exercise: Python 3.13, standard library, local disposable scripts, synthetic small inputs (at most 20 objects and 100 operations per run), no network or elevated privileges. Use explicit validation rather than `assert` on external input; use assertions or `unittest` to verify expected behavior. Type annotations and checker execution are not required in this lesson; M11 owns static contracts. If you choose to add annotations, they do not replace runtime checks. For failures, save only sanitized tracebacks. No external resources are acquired, so cleanup is limited to stopping the script and handling your own scratch files. All cases below are specifications for your implementation, not verified learner results.

### G01 — Replace incomplete construction (beginner)

**Purpose/prerequisites:** D02 and D05; M04 parameters and M06 exceptions. Build a complete inventory record at construction instead of requiring external attribute assignment.

**Problem and contract:** Implement an `Item` with required nonblank string SKU, trimmed on storage; `label()` returns its uppercase form and does not change stored SKU. Wrong type raises `TypeError`; blank raises `ValueError`. Use two separate instances. No quantity or persistence is needed in this task.

**Guidance:** Draw `a -> Item A` and `b -> Item B`. Type D05 by hand, then construct `Item('x')` and `Item(' y ')`. Predict labels before executing. Print `vars()` only for these synthetic objects. Change `a.sku` locally to demonstrate the teaching model's public-field limitation. Repeat a missing-attribute failure by changing the initializer assignment to a local binding; repair it.

| Input | Expected result |
|---|---|
| `'x'`, `' y '` | labels `X`, `Y`; stored `x`, `y`; distinct instances |
| `''`, `'  '` | `ValueError` |
| `None`, `3` | `TypeError` |
| omitted SKU | `TypeError` |

**Hints:** (1) A local name does not persist as an attribute. (2) Check type before calling `strip`. (3) Store through `self.sku`. **Evidence/acceptance:** submit script, two-object diagram, expected/actual table, one failing traceback and repaired result. All cases must match; explain why the two attributes belong to different instances. Constant work in object count; text operations depend on SKU length. Mastery: implement initialization again from a blank file without copying.

### G02 — Trace bound methods (beginner/intermediate)

**Purpose/prerequisites:** D03, functions as objects from M04. Show why an ordinary method has one implicit receiver.

**Problem and contract:** Define a `Reading` class that accepts an integer value (exact `int`, including zero and negative values; reject others with `TypeError`). Provide `read()` returning the value unchanged and `add(amount)` accepting exact integers and returning the new value. No external I/O. Create a=2 and b=10; store `callback = a.read`. Draw its receiver and function references. Predict and execute `a.add(3)`, `callback()`, `Reading.read(a)`, `b.read()`. Rebind the name `a` to `b`, then call `callback()` again.

| Case | Expected |
|---|---|
| first update | 5 |
| saved callback after update | 5 |
| class function call on original a | 5 |
| b.read() | 10 |
| callback after rebinding a | 5 |
| `add(0)` on b | 10, unchanged |
| `add(True)` on b | `TypeError`, b still 10 |
| missing receiver in class call | `TypeError` |

**Guidance:** use D03 as an analogy, not as the complete solution. Inspect `callback.__self__` and `callback.__func__` before rebinding. **Hints:** (1) Save the callable, not `a.read()`. (2) A name assignment doesn't retarget a saved method. (3) Check the adjustment type before changing state. **Evidence/acceptance:** runnable class, trace table including rebinding, normal/invalid tests and independent explanation of binding. Work is fixed in object count; integer arithmetic depends on operand size. Demonstrate one signature error and its correction.

### G03 — Test and debug a state-changing model (intermediate)

**Purpose/prerequisites:** D08–D09; basic M09 testing. Verify the inventory contract before extending it. **Problem:** copy D09 into a disposable script, predict all contract outcomes from section 9 and run it. Add two tests of your own: invalid whitespace SKU and a positive receive after full depletion (construct quantity 2, issue 2, receive 1; expect 1). The first can strengthen existing cases with a different whitespace input; it must not weaken previous tests.

**Guidance:** perform both fault injections in section 10 separately. Observe nonzero exit status, failing test, and expected/actual values. Restore each mutation before attempting the next. Create a second object and confirm it is unchanged on failure. **Hints:** (1) Test both return value and state. (2) Validate before mutation. (3) Exact depletion is allowed. **Acceptance:** original seven tests and your additional tests pass after restoration, each deliberate defect is detected, and invalid operations preserve state. Supply test code, logs and a short explanation of the invariant and limitations. Complexity is unchanged; no benchmarks required. Mastery: explain why passing tests do not prove arbitrary direct mutation or concurrent use safe.

## 13. Independent coding exercises — no complete solutions

Attempt these without AI, examples open, or a solution generator. You may consult language documentation after making a genuine first attempt. Each exercise uses the common limits, tool requirements, evidence rules and cleanup policy from section 12. Write tests before running the final implementation. Hints progress from conceptual to more concrete; use only as necessary.

### I01 — Dataset record label (beginner)

**Objective:** define required initialization and a nonmutating query; transfer the mechanism from inventory to data engineering. **Prerequisites:** sections 5–7. Design a class `DatasetRecord` with required `record_id` (trimmed nonblank string) and optional `source` (default `'local'`, trimmed nonblank string). `label()` returns `source + ':' + record_id` without mutation. Wrong types raise `TypeError`; blank fields raise `ValueError`. Two constructed records must not share writable state. Do not introduce a class registry or I/O.

| Input / action | Expected |
|---|---|
| `DatasetRecord(' R1 ')` | `label()` → `local:R1` |
| `DatasetRecord('R2', ' csv ')` | `csv:R2` |
| blank source or ID | `ValueError` |
| `record_id=None` | `TypeError` |
| missing ID | `TypeError` |

**Hints:** identify required vs default arguments; validate both before assigning; determine which attributes the query reads. **Deliverables:** standalone script, diagram, tests and a brief account of why no stateless helper alone is needed if a record is retained. **Acceptance:** all cases pass, label leaves both fields unchanged, and you can explain the receiver without executing code. Complexity: linear in relevant string lengths, no data-dependent object count.

### I02 — Ingestion progress object (intermediate)

**Objective:** preserve a bounded counter invariant and validate before mutation. **Prerequisites:** sections 6, 9–10. Design `IngestionJob(job_id, expected_rows)`: job ID is trimmed nonblank string, expected rows exact nonnegative integer, processed starts at zero. `record_rows(count)` requires a positive exact int and rejects updates exceeding expected rows. Return the new processed count. `remaining()` returns expected minus processed without mutation. Wrong type raises `TypeError`, invalid value `ValueError`. One job cannot change another job. No real ingestion.

| Case | Expected |
|---|---|
| target 5, record 2 | processed 2, remaining 3 |
| then record 3 | processed 5, remaining 0 |
| then record 1 | `ValueError`, state unchanged |
| target 0 | remaining 0; positive recording rejected |
| target -1 or blank ID | `ValueError` |
| counts `0`, `-1`, `True`, `'2'`, `None` | `ValueError` for first two, `TypeError` for last three; no mutation |

**Hints:** write the invariant `0 <= processed <= expected_rows`; compute the proposed new count before assignment; compare snapshots after failures. **Deliverables:** class, independently designed test plan and suite, state trace, one counterexample and repair. **Acceptance:** every case passes including two independent jobs and an alias; explain why a failed call must not alter state. Bounded integer arithmetic; no real rows stored or processed. Public-field limitation must be documented.

### I03 — Review and redesign a request usage tracker (advanced within scope)

**Objective:** translate a loose dictionary/function model into a class, then defend whether it is justified. **Prerequisites:** entire lesson and M04 pure functions. Synthetic usage only; counts are abstract integers, not actual provider tokens or costs. A tracker has a required nonblank string request ID and a nonnegative exact integer usage limit. Initial used amount is zero. `record(units)` accepts positive exact integers, rejects amounts that would exceed the limit, and returns updated usage. `remaining()` is a query. Reject wrong types with `TypeError`, invalid values with `ValueError`. No API, tokenization, concurrency or billing. Implement a dictionary-and-function representation first, then a class with the same observable contract. Do not implement any real provider integration or expose secrets.

| Case | Expected |
|---|---|
| limit 4; record 1 | used 1, remaining 3 |
| record 3 | used 4, remaining 0 |
| record 1 at limit | `ValueError`, used stays 4 |
| limit 0 | remaining 0; positive usage rejected |
| blank ID, negative limit | `ValueError` |
| `True`, `'1'`, `None` adjustments | `TypeError`; unchanged |
| independent trackers | updates to one leave the other unchanged |

**Hints:** separate state from operation; preserve exact exception behavior across designs; use an explicit initializer and an ordinary instance method; test both implementations against literal expected results. **Deliverables:** two implementations, contract tests for both, before/after diagram and a short decision note explaining the class's benefit or why a simpler representation would be preferable. **Acceptance:** consistent results and failure-state preservation in both representations, no hidden global state, and a justification based on actual needs rather than pattern count. Work is constant in tracker count for one operation, bounded integer arithmetic. Mastery: implement one additional query from memory and test it without altering existing behavior.

## 14. Knowledge assessment and debugging defense

Answer before running code. Do not use AI for the first attempt. Check the corresponding sections only after writing your reasoning.

1. Why does `a.label()` need no explicit receiver even though `def label(self)` has a parameter?
2. What does `Item.label(a)` do? Under what assumptions is it equivalent to instance invocation?
3. Is `self` a keyword, a copy, or a local parameter? What does reassigning it change?
4. Explain the difference between `a.label` and `a.label()`.
5. If you save `a.label` and then mutate `a.sku`, what will the saved method read?
6. Why is `__init__` not the mechanism that creates the object? What must it return?
7. Why is `sku = sku.strip()` insufficient to create a usable instance attribute?
8. How does an initializer declare required versus optional arguments? Are argument types automatically enforced?
9. Explain why an instance can have valid state initially but become invalid later through a public attribute write.
10. Why is checking only that overselling raises an exception insufficient?
11. What is the distinction between two independent instances and two aliases of one object? Can independent instances share a list?
12. When should a module-level function remain a function rather than becoming a method?

**Predict-before-run challenge (assessment, no answer supplied).** Draw the objects, predict every output and explain the receiver and local bindings. Use an ordinary standalone script only after writing your prediction.

```python
# A01 — independent trace assessment
class Meter:
    def __init__(self, value):
        self.value = value

    def update(self, amount):
        self.value += amount
        return self.value


x = Meter(4)
y = Meter(9)
call = x.update
x = y
print(call(2))
print(x.update(1))
print(call.__self__ is x)
print(y.value)
```

Then identify two ways this model can enter an invalid state if it is intended to represent a nonnegative count. Design a repair, specify error types and add independent tests. Do not rewrite the output prediction after seeing results without explaining the discrepancy. Review your first attempt and record remediation. The assessment uses trusted inputs and intentionally omits validation to reveal the design issue.

## 15. AI-assisted coding verification and evidence

When you have completed your own attempt, use AI only as a reviewer or explanation aid. Ask it to identify specific call-binding, initialization and invariant risks. Treat each claim as a hypothesis. Inspect the actual code, run the unchanged tests, and add an independent regression case. Check that generated code does not quietly replace required arguments with defaults, skip a negative-input check, use `assert` instead of explicit validation, accept booleans against the contract, modify tests to hide overselling or introduce hidden class state. Do not execute unreviewed commands or dependencies suggested by an AI assistant. Never provide confidential code, customer records or keys. If generated changes fail your independent checks, reject or repair them and explain why.

Record this evidence in a local learning note (do not create additional curriculum directories):

| Evidence field | Your record |
|---|---|
| Lesson, date, interpreter version, OS and command | Pending learner entry |
| Exercise ID and exact input/contract | Pending |
| Independent predicted result and actual result | Pending |
| Test results, exit status and relevant sanitized traceback | Pending |
| Defect introduced, detected, repaired and rerun result | Pending |
| Diagram and explanation in your own words | Pending |
| AI use, if any, and verified/rejected suggestions | Pending |
| Limitations, remaining questions and remediation | Pending |

Tests must remain independent of the implementation under test. A generated explanation, a passing syntax check or a successful AI review is not evidence that you personally understand the mechanism.

## 16. Lesson mastery gate

All critical criteria below must be demonstrated independently. A single unresolved failure blocks progression in learning, regardless of the percentage of questions answered. These are local lesson criteria, not a substitute for the module or stage completion gate.

| ID | Required evidence | Pass condition |
|---|---|---|
| M10.02-G1 | Admission diagnostic | All prerequisite tasks completed without copying |
| M10.02-G2 | Receiver explanation | Correctly trace explicit/implicit arguments, stored bound method and name rebinding |
| M10.02-G3 | Initialization | Implement class with required/default arguments; distinguish `__new__` and `__init__`; no non-None return |
| M10.02-G4 | State model | Correctly create per-instance attributes, trace two objects and alias behavior |
| M10.02-G5 | Correctness | Validate all specified inputs; invalid operations leave state unchanged within stated contract |
| M10.02-G6 | Testing | D09 and exercise tests pass; both deliberate defects detected and repaired |
| M10.02-G7 | Debugging | Reproduce and fix missing self, missing attribute and initializer return errors independently |
| M10.02-G8 | Independent coding | I01–I03 meet acceptance conditions; no complete solution copied |
| M10.02-G9 | Defense and evidence | Explain design choice, known limits and assessment trace; document actual evidence and AI use |

If any item fails, revisit sections 5–6 for binding, 7–8 for initialization/errors, 9–10 for invariants/testing, or repeat the relevant exercise from a blank file. Do not mark mastery until you can make an unfamiliar variation and explain it without assistance.

## 17. Curriculum handoff

You should now understand that an ordinary method operates on a receiver and that initialization establishes the receiver's starting state. Next, [03-class-and-instance-attributes.md](03-class-and-instance-attributes.md) will explain how state can instead belong to the class, how lookup and shadowing work, and why shared mutable attributes can be dangerous. That scheduled file is the next learning step once this lesson's mastery evidence is ready. The inventory domain model project will later combine validated state, controlled operations, dataclasses, composition and state transitions; do not implement its full architecture yet. Use File 01 for identity and basic modelling revision.
