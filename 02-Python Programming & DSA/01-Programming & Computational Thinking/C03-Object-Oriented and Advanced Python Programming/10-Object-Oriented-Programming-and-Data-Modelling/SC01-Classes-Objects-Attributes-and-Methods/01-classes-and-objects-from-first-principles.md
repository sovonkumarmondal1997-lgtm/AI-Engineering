# Classes and Objects from First Principles

| Curriculum field | Value |
|---|---|
| Discipline | `02-Python Programming & DSA/` |
| Stage | `01-Programming & Computational Thinking/` |
| Category | `C03-Object-Oriented and Advanced Python Programming/` |
| Module | `10-Object-Oriented-Programming-and-Data-Modelling/` |
| Subcategory | `SC01-Classes-Objects-Attributes-and-Methods/` |
| Lesson | 10.01 — category 01/69; module 01/18 |
| Baseline | Python 3.13, standard library only |
| Suggested study time | 2–3 hours, plus remediation if required |

## 1. Purpose and learning outcomes

Until now, you have written programs with variables, collections and functions. They are sufficient for many problems. This lesson introduces another way of organizing a program: representing a meaningful participant in the problem as an object, with its own state and operations. You will learn to decide when that organization actually helps, not simply replace every function with a class.

After completing this lesson, you should be able to independently:

- Explain object-oriented programming (OOP), the relationship between data, state and behavior, and how classes define types.
- Define an ordinary Python class, instantiate multiple objects, attach and inspect attributes, and call a simple method.
- Distinguish a class object, an instance, a name referring to an object, an attribute, and a method.
- Explain how the class statement executes, how ordinary instantiation works at a conceptual level, and how instances use class-defined behavior.
- Trace references, mutation, identity and value equality, including two names referring to one object.
- Draw class and instance diagrams, model a small inventory or ingestion record, and test independence of state.
- Compare a dictionary-and-function solution with a class solution, identify risks of incomplete initialization, and justify the simpler design where appropriate.

This lesson is the foundation of Module 10's inventory domain model. It prepares you for method binding and initialization (10.02), class/instance attributes (10.03), and the rest of Module 10. Later modules use this understanding for typed interfaces, iterators and the advanced object model. Do not implement inheritance, decorators, dataclasses, custom equality, descriptors or metaclasses here.

## 2. Prerequisites and admission diagnostic

Review M02 Python Core Language and Data Types (variables, dictionaries, mutation, identity and equality), M04 Functions, Scope and Functional Programming (parameters, return values, namespaces), and M01 state modelling. M03 conditions and M05 collections support the exercises. M06 exceptions and validation and basic M09 testing are needed for the error and verification activities; M08 environment basics can be reviewed just in time. The roadmap expects C01 fundamentals and C02 M06/M07 before C03; module numbering is not a substitute for checking mastery.

| Diagnostic task (without AI) | Expected competence | Revisit if blocked |
|---|---|---|
| Create two dictionaries representing stock records; change one | Read/write dictionary keys and distinguish records | M02 lessons 15–16 |
| Bind a second name to a list, mutate through one name, explain both observations | References, aliasing and mutation | M02 lessons 11, 20–21 |
| Implement a function that counts records, returning an integer | Parameters, return values and loop/collection processing | M04 lesson 01; M05 lesson 01 |
| Reject a negative count using an explicit `ValueError`; read a traceback | Distinguish error type and invalid data | M06 lessons 01–03, 07–08 |
| Run a tiny assertion or existing unit test in a local environment | Independent expected value, command execution | M08 environment setup; M09 basic testing |

Complete these tasks before continuing. If one fails, revisit the named owner, reproduce a smaller example and retry without AI. Do not infer prerequisite completion merely from having read prior material.

## 3. How to study and run the examples

Use a new local, disposable workspace, not a production repository. The lesson is self-contained, has no network calls, no packages to install, no credentials and no real customer data. Use a supported Python 3.13 patch release from a trusted installation. The code requires no 3.13-specific syntax, but this is the curriculum baseline. Do not assume another interpreter or version is validated merely because it is expected to work.

Check your interpreter:

```sh
python --version
python -c "import platform, sys; print(platform.python_implementation()); print(sys.executable)"
```

If your established command is `python3` on Linux/macOS or `py -3.13` on Windows, use it consistently. Create a `.venv` using the M08 workflow (`python -m venv .venv`); activate it using the shell-specific command taught there, or use its interpreter directly. On POSIX the path is `.venv/bin/python`, on Windows `.venv\Scripts\python.exe`. No administrator permissions or external packages are needed. Create scripts only in the disposable workspace; do not overwrite existing files. Temporary scripts are practice artifacts, not additional files in this curriculum tree.

Every fenced `python` example below is a standalone script. For each, hand-write it into a fresh temporary file, for example `demo_01.py`, then execute `python demo_01.py` with the intended interpreter. Predict before running; compare the actual output to the labeled expected output. Run without `-O`, which disables ordinary assertions. A script normally completes within a few seconds; if it unexpectedly hangs, interrupt it with Ctrl+C and inspect the code. Keep workloads to at most 100 records. After recording evidence, close the editor/interpreter, deactivate the virtual environment if activated, and remove only your own disposable files when no longer needed. Do not execute downloaded or generated code without reviewing it first.

Study progression: theory → draw references → predict examples → execute → introduce and repair a defect → independent design → assessment → mastery gate. Read the official Python 3.13 tutorial chapter on [Classes](https://docs.python.org/3.13/tutorial/classes.html) as a functional learning reference if you need a second explanation.

## 4. First principles: data, state and behavior

Imagine a warehouse that tracks two stock-keeping units (SKUs). A SKU is a business identifier for a kind of stock item. The program needs to know each SKU and its available quantity. It also needs to perform actions, such as showing a label or receiving stock.

- **Data** is information represented by values, for example `"A"` or `5`.
- **State** is the relevant information about an entity at a particular moment. For stock A, the state could be `(sku="A", quantity=5)`. After receiving two units, the quantity becomes `7`.
- **Behavior** is what the software can do using or changing that state. A label operation can read state without changing it; receiving stock changes state.
- **Identity** answers whether two references designate the very same runtime object. It is not necessarily a business identifier like a SKU.

A program can represent state with dictionaries and operate on them using functions. OOP organizes some of those operations around objects. An object need not be a real physical thing; a dataset batch, inference request, parser, or training job can be modelled too. In Python, numbers, strings, dictionaries, functions, classes and instances are objects; OOP does not introduce objects for the first time. It introduces a way of designing with them.

### 4.1 Procedural baseline

**D01 — Dictionary and function.**

```python
# D01

def receive(record, amount):
    if type(amount) is not int or amount <= 0:
        raise ValueError("amount must be a positive integer")
    record["quantity"] += amount


stock_a = {"sku": "A", "quantity": 5}
stock_b = {"sku": "B", "quantity": 2}
receive(stock_a, 2)
print(stock_a["quantity"], stock_b["quantity"])
```

Expected output:

```text
7 2
```

`receive` explicitly receives the dictionary to modify. Its precondition is that the record is a trusted dictionary with a valid nonnegative integer quantity. The amount check rejects zero, negative, strings and `True` (a Boolean is not a stock count). The record itself is not validated by this function. The operation updates A, not B, because the dictionaries are distinct. This is a valid and often excellent design. A dictionary is useful for a flexible key/value representation and ordinary functions are straightforward to test and reuse.

As rules grow, you may find callers using inconsistent field names or duplicating related behavior. A dedicated class can provide a named type and a recognizable home for operations associated with a record. Merely adding a class does not automatically enforce rules or reduce complexity.

## 5. Fundamental terminology and mental model

| Term | Meaning | Example |
|---|---|---|
| Class | A type-defining object that describes shared attributes and behavior of its instances | `Item` |
| Instance | A particular object belonging to a class | Result of `Item()` |
| Object | A runtime entity with identity, type and value | An item, a string, or `Item` itself |
| Instantiation | Calling a class to obtain an instance in ordinary construction | `a = Item()` |
| Attribute | A named member accessible using dot notation | `a.sku` |
| Method | Behavior associated with an object or class; an ordinary instance method is obtained from a class-defined function when accessed via an instance | `a.label()` |
| Namespace | A mapping between names and objects | Members defined inside a class body |
| Reference | A relationship by which a name or another object denotes an object | `a` referring to one instance |
| Aliasing | Multiple references to the same object | `alias = a` |
| Contract | The documented requirements and expected behavior of an operation | Receive a positive count, update only target stock |
| Invariant | A condition intended to remain true across valid states | Quantity never negative |

A blueprint and a manufactured item are a useful analogy for class and instance, but a Python class is itself a runtime object. It may be inspected and, in ordinary cases, modified; an instance is not a text copy of the class definition. Attributes can refer to other objects. Each instance normally has its own namespace, but separate instances can still reference the same mutable object. Do not confuse separate instances with automatic deep isolation.

## 6. Define your first class and create objects

**D02 — Empty class, two instances, separate state.**

```python
# D02
class Item:
    pass


a = Item()
b = Item()
a.sku = "A"
b.sku = "B"
a.quantity = 5
b.quantity = 2

print(type(a) is Item)
print(isinstance(b, Item))
print(a is b)
print(a.sku, a.quantity)
print(b.sku, b.quantity)
print(vars(a))
print(vars(b))
assert a is not b and a.sku != b.sku
```

Expected output:

```text
True
True
False
A 5
B 2
{'sku': 'A', 'quantity': 5}
{'sku': 'B', 'quantity': 2}
```

Line-by-line:

1. `class` begins a class definition; `Item` is its name. The colon starts the body, indented with four spaces by convention. `pass` is a statement that does nothing and makes this intentionally empty body valid.
2. Executing the definition creates a class object and binds the name `Item` to it. No inventory instance has yet been created.
3. `Item()` calls that class. For this ordinary class, Python creates an instance and performs the default initialization. The assignment binds the name `a` to it. A second call creates another instance, referred to by `b`.
4. `a.sku = "A"` attaches the named attribute to `a`. `a.sku` retrieves its current value. `b.sku` denotes a different object's attribute.
5. `type(a) is Item` compares the exact type object; `isinstance(b, Item)` checks whether the object is an instance of that class (or a compatible subclass in ordinary cases, discussed later).
6. `vars(a)` exposes the actual instance dictionary of this ordinary class. It is not a copy or a general interface every object supports; treat it as read-only for inspection in this lesson.
7. The assertion verifies distinct identities and differing SKU values. If it fails, Python raises `AssertionError` in ordinary execution. Assertions are test checks, not a substitute for external input validation.

Python style: class names normally use CapWords, such as `InventoryItem`; instance names and methods use `snake_case`. Use nouns for domain entities and meaningful verbs for operations. `Item` is a class name; `item` is usually an instance name. These are conventions, not syntax requirements.

### 6.1 Class and object diagrams

A class-level diagram describes the intended type and operation names; it is not a guarantee that the fields are already initialized.

```text
+------------------------+
| Item (class/type)      |
+------------------------+
| intended instance data |
| sku, quantity          |
+------------------------+
| later: label()         |
| later: receive(amount) |
+------------------------+
```

For D02, the runtime reference diagram is:

```text
Item (name) ------> [Item class object]
                          ^       ^
                          | type  | type
                          |       |
a (name) -------> [instance A]   [instance B] <------- b (name)
                    sku -> "A"     sku -> "B"
                    qty* -> 5      qty* -> 2

* qty represents the actual attribute named quantity.
```

The arrows express logical relationships, not physical addresses or exact interpreter memory layout. The attributes hold references to values. The two object identities are distinct even if their attribute values later match. The class is shared, not recreated for each call.

### 6.2 What happens inside Python when defining a class?

**D03 — Class execution and namespace.**

```python
# D03
print("before definition")


class Item:
    print("inside class body")

    def label(self):
        return "stock item"


print("after definition")
a = Item()
b = Item()
print(type(Item) is type)
print("label" in vars(Item))
print(a.label(), b.label())
```

Expected output:

```text
before definition
inside class body
after definition
True
True
stock item stock item
```

For a simple class, the interpreter establishes a class namespace, executes the indented body in it, then uses the resulting definitions to construct the class object and bind its name. A `def` inside that body creates a function object; it does not execute the function body immediately. The `print` in the class body runs once when the definition is executed, not once per instance. If the definition is executed again, a new class may be created. `vars(Item)` exposes a read-only mapping proxy for the ordinary class namespace, not the same dictionary as `vars(a)`. The class object in this example has type `type`.

Ordinary class calls create and initialize an object before returning it. Object creation is normally handled by `__new__` and initialization by `__init__`; the latter does not allocate the object itself. For this lesson, inherited defaults suffice. Custom construction can behave differently; Module 13.01 owns those details. Metaclasses and interpreter allocation internals belong to M26/M27 and are not necessary here.

## 7. Object identity, equality, names and state

**D04 — Identity versus equality and aliasing.**

```python
# D04
class Item:
    pass


a = Item()
b = Item()
a.sku = b.sku = "A"
a.quantity = b.quantity = 5
alias = a

print(a is b)
print(a == b)
print(a.sku == b.sku)
print(vars(a) == vars(b))
print(alias is a, id(alias) == id(a))
alias.quantity = 7
print(a.quantity, b.quantity)
alias = b
print(alias is a, alias is b)
print(a.quantity, b.quantity)
```

Expected output:

```text
False
False
True
True
True True
7 5
False True
7 5
```

`is` asks whether the references designate the same object. `==` asks whether the objects compare equal according to their type's equality behavior. This empty user-defined class inherits default equality behavior, so the two distinct instances compare unequal. Equal dictionaries or equal SKU strings do not imply equal `Item` instances. Later you will design value-based equality (M13.02) or use dataclasses (10.08).

`id(obj)` returns an integer identity unique among simultaneously live objects and constant for that object's lifetime. It can be reused after the object ceases to exist. CPython uses a memory address for `id` in this implementation; do not depend on that interpretation across Python implementations. It is not a stable database key, SKU, or cross-process identifier. Compare runtime identity with `is`, not with numerical ID guesses. Use `==` for business values and do not rely on small integer or string caching.

Trace D04:

| Step | `a.quantity` | `b.quantity` | What does `alias` reference? |
|---|---:|---:|---|
| Initialize both | 5 | 5 | Not yet assigned |
| `alias = a` | 5 | 5 | Object A |
| `alias.quantity = 7` | 7 | 5 | Object A |
| `alias = b` | 7 | 5 | Object B |

```text
a -------> [A: sku="A", quantity=7] <------ alias (before rebind)
b -------> [B: sku="A", quantity=5]

After alias = b:
a -------> [A: sku="A", quantity=7]
b -------> [B: sku="A", quantity=5] <------ alias
```

Attribute assignment changes the reference stored in the instance. Rebinding `alias` changes only that name's binding. The object A still exists because `a` refers to it. Deleting a name removes that binding, not necessarily the object. Unreachable objects may be collected; timing is not a language guarantee. Files and other resources need explicit cleanup, not assumptions about garbage collection.

### 7.1 Separate objects can share nested state

**D05 — Mutable reference counterexample.**

```python
# D05
class Item:
    pass


a = Item()
b = Item()
shared_tags = []
a.tags = shared_tags
b.tags = shared_tags
a.tags.append("fragile")
print(a is b, a.tags is b.tags)
print(b.tags)
b.tags = []
a.tags.append("heavy")
print(a.tags, b.tags)
```

Expected output:

```text
False True
['fragile']
['fragile', 'heavy'] []
```

A and B are independent instances, but they initially refer to the same list. The list mutation is observable through both. Assigning a new list to `b.tags` separates that attribute reference. The intentional alias is not a deep copy. Per-instance mutable defaults and class-level shared state receive dedicated treatment in 10.03; copying policies belong to M02 and M13.13. When designing a model, decide which state must be private to each instance and which references are intentionally shared.

## 8. Methods: connect state to behavior

A method gives a meaningful name to an operation on a participant. You have already used methods on built-in objects, for example `list.append` and `str.upper`. A method call uses parentheses; reading the method attribute alone does not invoke it.

**D06 — Inventory behavior, with a preview of `self`.**

```python
# D06
class Item:
    def label(self):
        return f"{self.sku}: {self.quantity}"

    def receive(self, amount):
        if type(amount) is not int or amount <= 0:
            raise ValueError("amount must be a positive integer")
        self.quantity += amount


a = Item()
a.sku = "A"
a.quantity = 5
b = Item()
b.sku = "B"
b.quantity = 2

print(a.label())
a.receive(2)
print(a.label())
print(b.label())
print(callable(a.label))
print("label" in vars(a), "label" in vars(Item))
```

Expected output:

```text
A: 5
A: 7
B: 2
True
False True
```

`self` is the conventional first parameter of an ordinary instance method. When you call `a.label()`, Python supplies `a` to the class-defined function as the first argument. The expression `self.sku` therefore reads A's SKU; calling `b.label()` supplies B instead. For these ordinary methods, `a.label()` has the same effect as `Item.label(a)`. The method body is shared class-defined behavior, not a function definition copied into every instance. A bound method associates the function with the receiving object; full binding mechanics are reserved for 10.02 and descriptors for M13.11.

`label()` returns a string without changing the instance. `receive()` validates its explicit input before updating the target quantity and implicitly returns `None`. The condition deliberately excludes bool. This example assumes a trusted, manually prepared instance with a nonnegative integer quantity. It does not enforce the invariant against arbitrary direct assignments, missing attributes, or malformed record state. That limitation is deliberate: the next lesson teaches initialization and 10.05 teaches controlled state changes. Never use this class unchanged at an untrusted production boundary.

```text
Item class: label function, receive function
       ^                         ^
       | type                    | type
       |                         |
  A: sku=A, quantity=7       B: sku=B, quantity=2

  a.label -> bound method (label function + receiver A)
  b.label -> bound method (label function + receiver B)
```

The two receivers use the same definitions. Binding a method does not merge their states. For `a.receive(2)`, Python resolves the ordinary method, supplies A and the explicit argument `2`, validates `2`, reads A's current quantity `5`, computes `7`, and stores the new integer reference in A's attribute. The other instance does not participate.

## 9. Contracts, failure handling and debugging

Before writing a class, state the contract. For the D06 teaching model:

| Operation | Preconditions | Postcondition / failure |
|---|---|---|
| `Item()` | None for this empty initialization | Ordinary fresh instance; application fields not yet set |
| Attach `sku` and `quantity` | Trusted synthetic nonempty string and nonnegative integer | Object has the intended fields |
| `label()` | Both fields present and valid | Formatted string; no mutation |
| `receive(amount)` | Initialized object, positive exact integer amount | Quantity increases by amount; other records unchanged |
| Invalid amount | Initialized object | `ValueError`, no mutation |

An invariant is a design obligation, not a magical effect of `class`. The intended invariant here is `quantity >= 0` with an exact integer type, but the public attributes and empty construction do not enforce it universally. Model the requirement; identify the weakness; fix it at the owning lesson rather than hiding it.

**D07 — Controlled missing-attribute and typo failures.**

```python
# D07
class Item:
    pass


a = Item()
try:
    print(a.sku)
except AttributeError as error:
    print(type(error).__name__)

a.sku = "A"
a.quanity = 5  # Deliberate spelling defect.
print(sorted(vars(a)))
try:
    print(a.quantity)
except AttributeError as error:
    print(type(error).__name__)

a.quantity = a.quanity
del a.quanity
print(a.quantity, sorted(vars(a)))
```

Expected output:

```text
AttributeError
['quanity', 'sku']
AttributeError
5 ['quantity', 'sku']
```

The misspelled assignment is legal for this ordinary class; Python does not automatically know the business schema. Reading the intended absent attribute raises `AttributeError`. In real debugging, read the traceback from its final exception line upward to your code, identify the actual receiver, inspect `type` and (for known simple objects) `vars`, compare against the expected field names, and find the first incorrect state. Fix the source assignment and reconstruct the object, not just the visible symptom. D07 demonstrates a repair locally; do not mutate production state by editing its attribute dictionary. Catch specific expected exceptions only. The diagnostic catches are used to make the exercise deterministic, not to suppress arbitrary failures.

| Symptom | Likely cause | Investigation / correction |
|---|---|---|
| `AttributeError` on `item.sku` | Missing field or spelling | Inspect the intended receiver and its fields; fix initialization (10.02) |
| Both records change together | Aliasing or shared nested object | Test `a is b` and `a.tags is b.tags`; create separate state |
| `TypeError` calling a method | Wrong number of arguments, or attribute is not callable | Check method signature, receiver and `callable`; revisit 10.02 |
| Unexpected false equality | Confusing identity with matching field values | Compare the documented business fields; custom equality is later |
| Syntax/indentation error | Missing colon or bad indentation | Inspect the class header and body; use spaces consistently |
| Wrong value but no exception | Logical error or invalid direct mutation | Trace before/after state; use independent expected values |

## 10. Verification: test the contract, not just the syntax

**D08 — A runnable guided verification example.** The following intentionally duplicates the small class for isolated execution. In a real module, import the implementation and keep the tests separate; M09 owns that structure.

```python
# D08
class Item:
    def label(self):
        return f"{self.sku}: {self.quantity}"

    def receive(self, amount):
        if type(amount) is not int or amount <= 0:
            raise ValueError("amount must be a positive integer")
        self.quantity += amount


def make_item(sku, quantity):
    # Trusted fixture helper; not a public validation boundary.
    item = Item()
    item.sku = sku
    item.quantity = quantity
    return item


a = make_item("A", 5)
b = make_item("B", 0)
assert a is not b
assert a.label() == "A: 5"
a.receive(2)
assert a.quantity == 7
assert b.quantity == 0
assert b.label() == "B: 0"
b.receive(1)
assert b.quantity == 1
assert a.quantity == 7

for invalid in (0, -1, True, "2", 1.5, None):
    before = a.quantity
    try:
        a.receive(invalid)
    except ValueError:
        assert a.quantity == before
        assert b.quantity == 1
    else:
        raise AssertionError("invalid amount was accepted")

print("All guided checks passed")
```

Expected output: `All guided checks passed`.

| Test | Input | Independent expected result |
|---|---|---|
| T01 | Two calls to fixture helper | Distinct instances |
| T02 | A=5; receive 2 | A=7; B=0 |
| T03 | B=0; receive 1 | B=1; A=7 |
| T04 | Zero, negative, bool, text, float, None | ValueError, previous states unchanged |
| T05 | Label A before update and B before update | `A: 5`, `B: 0` |

A successful print is not a sufficient correctness argument by itself. Each assertion should follow from the stated requirements, not be calculated using the very method being tested. The test for invalid input uses a separate `else` branch so accepting invalid input cannot silently pass. Keep tests active and run without optimization. A passing suite gives evidence for covered behaviors, not every conceivable input.

### Guided deliberate defect challenge

1. Copy D08 into a separate disposable file. Run the unchanged version and record its actual output and exit status.
2. Change exactly one line of `receive` to `self.quantity -= amount`. Predict which requirement should fail. Run it: the expected failure is an assertion for A's quantity, not an unrelated syntax error.
3. Restore the original addition and rerun. Record the failing and restored passing results.
4. As a second variation, remove the type/positivity check (including the `raise` line). Predict the failed check for zero. Restore and rerun. Never modify the expected values to accommodate the defect.

These controlled faults prove that the tests detect particular errors. They do not establish exhaustive mutation coverage. A failed check is useful engineering evidence.

## 11. How to decide whether to use a class

Design starts with a problem, not with a language feature. Identify the state that must persist, operations that belong together, and callers that will use them. Ask whether a record and functions already meet the need.

| Situation | Reasonable starting choice | Why |
|---|---|---|
| Convert Celsius to Fahrenheit | Pure function | No identity or persistent state |
| One-off CSV row transformation | Dictionary plus function | Natural key/value representation and easy serialization boundary |
| Many independent inventory records with stock operations | Class or dictionary plus functions; consider a class as rules grow | Explicit domain vocabulary and state-associated behavior |
| Job instance with repeated updates over its lifetime | Class when state ownership helps | Related operations and state are easier to locate |
| Data-only record with a stable schema | Dictionary initially; later dataclass | Avoid manual class boilerplate unless needed |

**D09 — A class is not required for a pure calculation.**

```python
# D09
class TotalCalculator:
    def total(self, unit_cents, quantity):
        return unit_cents * quantity


def total_cents(unit_cents, quantity):
    return unit_cents * quantity


print(TotalCalculator().total(125, 3))
print(total_cents(125, 3))
```

Expected output:

```text
375
375
```

For this trusted-input calculation, both give the same result. The class has no state and no additional contract; the function is simpler. A class might become useful if it owns meaningful configuration or several related operations, but do not speculate about future requirements. Likewise, procedural code may be well structured and OOP code may be poorly structured. Python supports combining both styles.

### 11.1 From requirements to a tiny domain model

Use the following procedure when designing a class:

1. Identify a participant in the problem (inventory item, not the entire application).
2. Identify its minimal state (SKU and quantity), relevant business identifier, and valid values.
3. Identify behaviors that naturally operate on that state (read label, receive stock).
4. Describe normal and error behavior before writing code, including which state must not change.
5. Create two instances and test distinct state and aliasing; avoid global mutable state.
6. Separate external I/O from state operations. A class that reads files, calls APIs and manages every inventory rule at once has too many responsibilities for this exercise.
7. Review whether the class actually improves clarity relative to functions; defer abstractions until justified.

This is introductory domain modelling, not full enterprise domain-driven design. Real inventory services may need immutable identifiers, persistence, transactions, concurrency, audit logging and authorization. A Python object alone guarantees none of those. The project and later modules introduce the relevant boundaries.

### 11.2 Cost and memory reasoning

For the simple fixed-field model, the number of attribute reads/writes per update is constant; for bounded-size numbers and strings, treat the operation count as O(1). Python integer arithmetic depends on operand size, and formatting a label depends on SKU length and digits; do not claim unconditional constant time. Creating `n` distinct records with a fixed number of attributes requires O(n) record/reference storage, excluding variable-sized values and any additional shared or nested data. A loop printing all records requires O(n) visits plus the cost of formatting and output. Aliasing a name does not copy the object. Retaining a list of objects retains references to them; retaining the objects may keep their referenced values alive.

Exact object sizes, attribute lookup optimizations, allocation and garbage collection depend on implementation, version and build. There is no universal claim that a class is faster or smaller than a dictionary. This lesson does not require benchmarks or memory profiling. M21 and M13/M27 own those details.

## 12. Engineering applications across the curriculum

| Engineering domain | Illustrative object | State / behavior | Important boundary |
|---|---|---|---|
| Software/backend | Inventory item | SKU, quantity / receive | Database persistence and concurrent updates are separate |
| Data engineering | Ingestion job | Job ID, processed count / record progress | A single object's count is not a distributed checkpoint |
| DevOps/SRE | Health observation | Service identifier, status / summarize | Monitoring and secure operational access are later |
| ML engineering | Dataset batch or model configuration | Batch identifier, size / describe | No model training or tensor framework is needed |
| MLOps/platform | Training run record | Run ID, local status / report | Lifecycle orchestration is not implemented by this class |
| Generative AI | Request metadata | Synthetic request ID, token limit / describe | API credentials and user prompts are not stored here |
| Agentic AI | Task record | Task identifier, progress / summarize | State transition rules and orchestration need explicit design |
| AI infrastructure | Inference worker descriptor | Worker ID, capacity / summarize | Capacity model is not real GPU scheduling or measured utilization |

These are hypothetical teaching applications, not claims about specific production implementations. The relevant design skill is mapping requirements to state, identity and behavior, independently of frameworks.

## 13. Guided practical exercises

All exercises G01–G03 and I01–I03 use the local environment, bounded synthetic data and execution instructions in Section 3. No third-party libraries or static checker are required. Use explicit input checks where specified; ordinary assertions only verify trusted test fixtures. For manually attached attributes, state setup is a trusted precondition until 10.02. No external resources are opened, so no special cleanup beyond Section 3 applies. For each exercise, record the code, input, prediction, actual output, checks and a short explanation. Do not put credentials, personal data, or actual company records in evidence.

### G01 — Build the dictionary model, then use instances (beginner)

**Objective and prerequisites:** Apply dictionaries, functions and the D02 class syntax to the same inventory requirement (Sections 4–6).

**Problem:** Model two warehouse records on paper and in Python. Use synthetic records A with quantity 5 and B with quantity 2. The observable behavior is reading the SKU and quantity and increasing A by two while leaving B unchanged.

**Guided procedure:** Hand-write D01. Draw the two dictionary references and trace the call. Then hand-write D02 and add `a.quantity += 2` after setting attributes. Print the two quantities. Inspect `vars(a)` and `vars(b)`. Draw separate instance boxes and the shared class arrow. Change B independently to zero; predict A first. No initializer is required.

**Checks and sample:** Before the operation expect 5 and 2; after A increases expect 7 and 2; after B becomes zero expect 7 and 0. Assert distinct identity and the expected values. For a failure scenario, attempt to read `quantity` from a new `Item()` before attaching it, catch only `AttributeError` in the demonstration. Explain why the empty class is not a complete schema.

**Hints:** Start with dictionary keys; then convert key access to dot notation; keep both instances alive while checking identity. Common defect: using `b = a` instead of a second call.

**Acceptance:** All expected values match, failure is diagnosed, the diagram matches the state trace, and you explain one advantage and one drawback of each representation. Deliver the comparison, code and trace. Constant work per fixed-field update, no external resources.

### G02 — Explore identity and aliasing (beginner/intermediate)

**Objective and prerequisites:** Use Section 7 and prior mutability knowledge to distinguish independent objects and shared references.

**Problem:** Model two distinct items with equal SKU and quantity values, then deliberately create an alias to one. The identity tests and changes must show the distinction between state equality and runtime identity.

**Guided procedure:** Reproduce D04 and D05 by hand. Before each mutation fill the trace table; then run. Draw the list-sharing graph. Replace the shared list with a separate list per record and repeat the mutation. Verify both the aliasing and separated cases with `is`, not printed numerical addresses. Predict what happens if `alias = b` is moved before `alias.quantity = 7`.

**Checks:** Distinct records compare unequal under default equality, their equal field dictionaries compare equal, alias identity compares true; shared tags are observable across both until separated. Empty lists are valid. Missing `tags` should produce `AttributeError` when read; initialize the field and retry. Limit the tags to three strings. No new input-validation boundary is required.

**Hints:** Assigning a name never invokes a copy; inspect list identity separately from record identity. Do not assume equality implies identity.

**Acceptance:** Provide an original trace and reference diagram, demonstrate shared-list behavior and repair, and explain why separate object identity does not establish deep independence. Storage depends on distinct records and referenced list contents; no measurements required.

### G03 — Verify and debug an inventory operation (intermediate)

**Objective and prerequisites:** Connect behavior and state using D06–D08, M06 errors and basic M09 assertions.

**Problem:** Accept a positive integer receipt, update only the target record, reject all listed invalid amounts, preserve prior state on rejection.

**Guided procedure:** Hand-write D08. Make the expected-state table before execution. Run the normal and invalid cases. Perform both controlled mutations described in Section 10; inspect the first failed condition; restore and rerun. Add one valid amount of 10 after the original checks, predict and assert the new total. Do not alter original test expectations.

**Expected cases:** A=5 → receive 2 → 7; B remains 0 until receiving 1; amount 0, -1, True, "2", 1.5, None each causes `ValueError` and leaves state unchanged; after all checks, A + 10 = 17. Use only trusted initialized fields. Explain why direct assignment can still bypass the intended invariant.

**Hints:** Capture the old state before a rejected operation. Check the other instance too. A printed success alone is not a test.

**Acceptance:** Original and extended checks pass, both intentionally broken variants fail for their intended reason, and restoration passes. Deliver the predictions, actual logs, defect and repair description. Constant operation count for small integer amounts; no I/O except console output.

## 14. Independent coding exercises (no solutions supplied)

Attempt without AI. You may consult the earlier syntax after writing your first attempt, but do not copy a complete solution. The hints are graduated: reveal one at a time only after attempting the problem. Each class uses ordinary `class`, explicit trusted attribute setup, and simple methods only. No custom initializer, inheritance, dataclasses, typing tools or advanced abstractions are required.

### I01 — Library book record (beginner)

**Purpose:** Independently create instances and read state (Sections 5–7). **Prerequisites:** G01 and G02. **Problem:** Model two physical library copies, not titles, using a `BookCopy` class with `copy_id`, `title` and `available` attributes. Use separate instance creation and attach fields. Set availability on one copy and leave the other unchanged. A helper method is optional; no initializer required.

| Scenario | Expected behavior |
|---|---|
| Copies L1 and L2, same title `Python Basics`, both available | Distinct identities; titles compare equal |
| Set L1 available to False | L1 False, L2 True |
| Alias L1 and set alias available to True | L1 True, L2 True, alias is L1 |
| Read missing `copy_id` from an unprepared copy | AttributeError in a controlled test |

All identifiers/titles/Booleans are trusted synthetic inputs; no constructor-level validation yet. Draw the instance relationships and write independent tests, including missing field. Hints: begin with a class body that does nothing; create two objects before assignment; compare identity separately from title equality. Diagnose accidental aliasing using `is`. Deliver script, four checks, reference diagram and a short account of what each attribute means. Acceptance: all scenarios pass and you explain identity vs business IDs without notes. Fixed-field storage grows linearly with number of records.

### I02 — Ingestion job progress (intermediate)

**Purpose:** Model state and behavior without dependence on the inventory example (Sections 8–10). **Prerequisites:** G03, conditions and exceptions. Define `IngestionJob` with trusted manually attached `job_id` and `processed_count`, plus `record_batch(count)` and `summary()`. `record_batch` accepts an exact positive integer, updates only the receiving job and returns None; reject invalid counts using `ValueError` before mutation. `summary` returns `"<job_id>: <processed_count>"` without modifying state. Initial counts are nonnegative integers. No real data ingestion, external inputs or I/O inside methods.

| Case | Expected result |
|---|---|
| J1=0, J2=4; record 3 on J1 | J1=3, J2=4 |
| Record 2 on J1 again | J1=5 |
| Record 1 on J2 | J2=5, J1=5; still distinct identities |
| J1 receives 0, -1, True, "3", None or 2.5 | ValueError for each; both remain 5 |
| Call summary on J1 | `J1: 5`; no state change |
| Unprepared job calls summary | AttributeError; document the trusted-setup precondition |

Implementation guidance: write requirements first, choose state names, draw two objects, then implement methods, then write tests from the table. Hints: the receiver parameter names the current job; validate before changing any attribute; snapshot both counts. Include a defect injection that changes addition to subtraction or modifies the wrong object. Do not weaken tests. Deliver code, tests, diagram, actual logs and one-minute explanation of state ownership. Acceptance: all cases pass, the injected defect is detected and restored, no global mutable job state. Use small counts; no performance claims.

### I03 — Design decision and mini-refactoring challenge (advanced within this lesson)

**Purpose:** Choose a representation using evidence rather than automatically preferring OOP (Sections 11–12). **Prerequisites:** I01 and I02. Design a tiny model for synthetic inference request metadata. Requirements: each record has a request ID and positive token limit (trusted setup); an operation calculates remaining tokens given an exact integer used count from zero to the limit inclusive, without mutation. Reject an out-of-range or non-integer count using `ValueError`. No API calls, actual prompts, model execution or costs.

Implement (a) a dictionary and function, (b) an ordinary class and method. Use equivalent contracts; no initializer or custom equality. Evaluate requests R1 limit 100 and R2 limit 50. Write tests from these inputs before refactoring either version.

| Input | Expected result |
|---|---|
| R1 used 0 | 100 |
| R1 used 40 | 60 |
| R1 used 100 | 0 |
| R2 used 40 | 10 |
| R1 used -1, 101, True, "40", None | ValueError; limits remain unchanged |
| Two distinct records with same ID and limit | Distinct object identity in the class version |

Hint 1: identify what is state and what is an input to the calculation. Hint 2: validation and subtraction should have the same semantics in both representations. Hint 3: ask whether persistent behavior justifies an object if the only operation is a calculation. Record a brief design decision with context, alternatives, choice, consequences and a review trigger (for example, several stateful operations added later). Defend your choice; either representation is acceptable if justified. Deliver both implementations, shared case table, actual results, decision and a small behavior-preserving refactor. Acceptance: identical documented outputs, independent records, invalid-input tests, unchanged state, and no speculative class hierarchy. Complexity: fixed count of operations for bounded integers, O(n) record storage. No actual inference or network resource use.

## 15. Knowledge assessment and independent defense

Answer these questions before consulting the lesson again. Answers are intentionally withheld; use a small experiment only after writing your reasoning.

1. Why is the class itself an object? What is the difference between `Item` and `Item()`?
2. What happens when a class statement executes? When does the method body run?
3. Distinguish an object, a variable name, an attribute, a namespace and a method.
4. Two instances have the same SKU and quantity. Are their identities or equality necessarily the same? Explain default equality for the plain class in this lesson.
5. Why can a dynamically attached attribute hide a typo? How would you find the defect?
6. Explain why `a.label()` can read a's attributes while `b.label()` reads b's. What is the role of `self` at this introductory level?
7. Why can distinct instances share a mutable list? Draw the references before and after replacing one list.
8. Why does using a class not automatically validate inputs, preserve invariants, make a thread-safe program, or persist its data?
9. Compare a class and a pure function for a temperature conversion. What requirement might justify a class?
10. Why should `id()` not be used as a permanent business identifier? Why should resource cleanup not rely on object collection timing?

**Unseen tracing assessment:** write the following by hand, predict all four printed values, then run. This assessment is deliberately supplied without an output key.

```python
# A01 — independent predict-before-run assessment
class Record:
    pass


first = Record()
second = Record()
first.values = []
second.values = first.values
other = first
other.values.append(4)
second.values = []
second.values.append(9)
print(first is second)
print(other is first)
print(first.values)
print(second.values)
```

Explain each result using a reference diagram. Create a variant with different list assignment order and predict its output. The evaluator should inspect the explanation, not merely the final output.

## 16. AI-assisted coding verification and evidence

Independent skill is the goal. First solve the exercises without AI. If you later ask AI for a review, provide only the synthetic specification and your non-sensitive code. Treat suggestions as untrusted. Read every changed line, compare it against your requirements, run the original test cases plus independently designed cases, and challenge claims about automatic validation or shared state. Do not delete failing tests, use broad exception suppression, accept invented APIs, or change expected values to match faulty code. Avoid installing any suggested package for this lesson. Do not execute commands that modify the system or access files outside the practice workspace. If an AI-generated version passes tests but you cannot explain it or modify it unaided, your mastery remains pending.

Record your own actual evidence (not predicted or copied output):

| Evidence field | What to record |
|---|---|
| Lesson and exercise IDs | 10.01, D/G/I/A/T identifiers |
| Environment | Python exact version, implementation, OS, interpreter command, dependencies (none) |
| Source revision | Your own script version or commit, if using Git |
| Requirement and check | Expected result derived independently; test command |
| Actual execution | stdout/stderr, exit status, pass/fail and relevant error line |
| Defect/recovery | Exact change, failing assertion or exception, restored passing check |
| Design explanation | Object diagram, why class/function, known assumptions |
| Independence | Unaided work vs AI assistance, what was reviewed and retested |
| Remaining limitations | Unrun tests, unresolved issues, prerequisite remediation |

No checker execution is required for this lesson. The examples are runtime illustrations, not a claim of strict-checker conformance. No learner completion is implied by an example being supplied or by reading this file.

## 17. Lesson mastery gate

This is a local lesson-level gate, subordinate to the approved stage/module completion policy. Pass each critical criterion with evidence, not a self-reported percentage. A missing or failing critical check blocks progression.

| Gate ID | Required evidence |
|---|---|
| L01-01 | Explain all terminology and class statement/instantiation in your own words |
| L01-02 | Draw separate instance and shared-reference diagrams consistent with actual executions |
| L01-03 | Independently implement I01 and I02; pass each acceptance case, including nonmutation |
| L01-04 | Complete I03 and defend the chosen simpler representation |
| L01-05 | Reproduce a missing-attribute or aliasing defect, diagnose the cause, and fix it |
| L01-06 | Detect deliberate update and validation defects; restore and rerun original tests |
| L01-07 | Correctly explain identity, default equality, business identifier and name rebinding |
| L01-08 | Complete the unseen trace and explain the results without AI; repeat a variant |
| L01-09 | Record reproducible environment and actual results; use synthetic data and no unsafe commands |

For a failed gate: identify the smallest failed concept, revisit its section or prerequisite, implement a different minimal example unaided, run targeted checks, then rerun the complete gate. If you cannot execute Python locally, perform the trace exercises on paper but mark runtime competencies unverified. Do not progress on theoretical familiarity alone.

## 18. Curriculum handoff and review summary

Classes provide a named type and a place for relevant behavior. Instances have their own identities and can carry distinct state; ordinary methods use the receiving instance. References can be shared. A class is not automatically a schema, security boundary, copy operation, or production architecture. Prefer the simplest representation that meets the actual contract.

The immediate next lesson, [02-self-instance-methods-and-init-from-first-principles.md](02-self-instance-methods-and-init-from-first-principles.md), solves the incomplete-state problem by introducing explicit initialization, receiver binding and method arguments. 10.03 owns attribute shadowing and shared class-state pitfalls; 10.04 owns class/static methods; 10.05–10.07 cover abstraction, composition and inheritance; 10.08–10.11 cover data models and legal state transitions; 10.12 reviews design and refactoring. Later M11, M12 and M13 extend contracts and object mechanisms.

The eventual [inventory domain model project](../Projects/01-inventory-domain-model.md) will build on these stock-item observations, then introduce validated construction and state transitions, value models and collaborators. The stage-level `05-inventory-management-system/` will add service, repository, CLI and persistence in its own scope. Other stage projects can reuse the same identity/state/behavior reasoning. Links to future scheduled files are curriculum navigation; those files must be created and approved before being treated as available learning material.

Stop here after completing the lesson gate. Advance to 10.02 only when the relevant prerequisite and file-freeze requirements have been satisfied.
