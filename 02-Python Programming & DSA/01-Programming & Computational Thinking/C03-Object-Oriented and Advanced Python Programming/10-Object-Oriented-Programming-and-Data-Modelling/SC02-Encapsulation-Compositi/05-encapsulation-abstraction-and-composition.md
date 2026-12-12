# Encapsulation, Abstraction and Composition

| Curriculum field | Value |
|---|---|
| Discipline | `02-Python Programming & DSA/` |
| Stage | `01-Programming & Computational Thinking/` |
| Category | `C03-Object-Oriented and Advanced Python Programming/` |
| Module | `10-Object-Oriented-Programming-and-Data-Modelling/` |
| Subcategory | `SC02-Encapsulation-Composition-Inheritance-and-Polymorphism/` |
| Lesson | 10.05 — category 05/69; module 05/18 |
| Baseline | Python 3.13; standard library only |
| Suggested study time | 3–4 hours, including practice; remediate as needed |

## 1. Purpose and learning outcomes

Suppose you are developing a warehouse service. A client reports that an item has five units in stock. Another client requests seven units. If the application simply subtracts seven from five, the result is negative two. Python has executed correctly, but the software has violated the business rule. Now imagine several modules each implementing their own stock check. One uses `>=`, another uses `>`, a third does not check anything. The same rule begins to behave differently depending on which module the user calls. This is a design problem, not primarily a syntax problem.

The preceding four lessons taught you how to create objects, associate state with instances, distinguish shared state and choose appropriate method receivers. This lesson teaches how to design the **boundaries** around that state and the relationships between objects. The goal is that a caller can use a well-defined operation without knowing every detail of its implementation, and that responsibility for maintaining correct state is assigned to the object that owns it.

By the end, you should independently be able to:

- Distinguish encapsulation, abstraction and information hiding using concrete code, rather than memorizing three slogans.
- Specify a public behavioral contract, choose non-public implementation attributes and explain ordinary attribute access, underscore conventions and name mangling.
- Define an invariant and derive checks from preconditions and postconditions; preserve state when rejecting invalid operations.
- Use a read-only property as a small interface mechanism and explain why it is neither deep immutability nor an authorization mechanism.
- Identify reference leakage and distinguish sharing a collaborator from owning an internally created object.
- Design a small composition-based system, trace delegation, and assign validation and orchestration to the right components.
- Compare a plain function, a single class, composition and inheritance at a design level; justify avoiding unnecessary abstraction.
- Verify behavior with independent tests, investigate failures, and defend a small refactoring without AI assistance.

Scope: ordinary classes and methods, a getter-only `property` preview, basic collaboration and behavioral contracts. Full inheritance, overriding, duck typing and substitutability belong to 10.06; `super()` to 10.07; dataclasses and enums to 10.08–11; comprehensive refactoring to 10.12; formal interface typing to M11; decorator design to M12; properties/descriptors and advanced object layout to M13; broader architectural patterns to M16. This is a local, synchronous, in-memory lesson, not a complete inventory system, transaction engine or security framework.

## 2. Prerequisites and admission diagnostic

Review the preceding [classes and objects](../SC01-Classes-Objects-Attributes-and-Methods/01-classes-and-objects-from-first-principles.md), [self and initialization](../SC01-Classes-Objects-Attributes-and-Methods/02-self-instance-methods-and-init-from-first-principles.md), [class and instance attributes](../SC01-Classes-Objects-Attributes-and-Methods/03-class-and-instance-attributes.md), and [method types](../SC01-Classes-Objects-Attributes-and-Methods/04-classmethod-staticmethod-and-alternative-constructors.md). The roadmap also assumes variables and collections (M02), functions (M04), explicit validation and exceptions (M06), basic environment skills (M08) and test/debugging foundations (M09). These are prerequisites, not evidence of completed mastery.

| Diagnostic to perform without AI | Minimum evidence | Remediation |
|---|---|---|
| Make two `Stock`-like objects with a quantity initialized to zero | Changing A does not change B; draw references | 10.01–02 |
| Explain `a.add(2)` and `Stock.add(a, 2)` | Identify the receiver and argument binding | 10.02 |
| Show how a shared class-level dictionary can leak state | Identify both names pointing to one dictionary; fix using initialization | 10.03 |
| Decide whether input normalization needs `self`, `cls`, or neither | Justify a plain helper or static method | 10.04 |
| Reject negative integers and Boolean inputs | Use an explicit condition and exception, not an assertion | M02, M06 |
| Write a failing test for an invalid update and then repair it | Compare independently expected before/after states | M09 |

If a diagnostic fails, revisit its owner, write a new minimal example and repeat. Do not use this lesson's worked solution as your admission evidence.

## 3. How to study and run this lesson

Use a disposable local workspace outside the curriculum tree and a supported Python 3.13 patch release. Check `python --version` and `python -c "import platform; print(platform.python_implementation()); print(platform.platform())"`. Use `python3` or `py -3.13` if that is the correct local invocation. The examples require no external packages, network, paid APIs, GPU, real inventory, customer information or credentials. Use your M08 virtual environment if one is already prepared. No files need to be installed into the curriculum repository.

Each D01–D10 Python fence is a standalone script. Save only its code in a separate temporary file (for example `demo05.py`), run `python demo05.py`, compare the expected observation, then modify the script. For D10 run `python demo05.py -v`. Do not name scripts `unittest.py`. Use normal mode, not `-O`, because some illustrative checks use `assert`. Intentional invalid operations are caught with specific exception classes in examples; unexpected exceptions should propagate. Expected outputs are predictions, not your own execution records. Remove only the temporary files you created when finished.

Study sequence: read the concept, predict results, draw the references, type the example manually, execute it, trace state, deliberately break one contract, write an independent failing test, repair, complete the exercises, and defend your decisions. Keep the original examples and your experiments separate. The [Python built-in functions reference](https://docs.python.org/3.13/library/functions.html#property) is useful for looking up the introductory property syntax. Record actual interpreter, inputs, outputs and failures rather than copying expected results into a progress tracker.

## 4. Encapsulation from first principles

### 4.1 What problem is it solving?

Encapsulation combines state and the operations responsible for managing it within a component and establishes a boundary around how callers are expected to interact with that component. In Python it is primarily a design discipline supported by language mechanisms and conventions. Putting fields in a class is a start, but it does not ensure that the class preserves correct state. A class with public fields that any caller can change, and no documented rules for those changes, may provide little protection from accidental misuse.

Consider these terms:

| Term | Meaning in this lesson | Inventory example |
|---|---|---|
| State | Current information held by an object | Quantity = 5 |
| Behavior | Operations an object provides | Add and remove units |
| Interface | Agreed means of interacting with a component | `add(n)`, `remove(n)`, `quantity` |
| Contract | Semantics of the interface, including inputs, outputs, errors and state changes | Reject an oversell without changing stock |
| Encapsulation | Boundary around state and responsible operations | Stock manages its own quantity |
| Abstraction | A useful view of a component that omits unnecessary detail | Callers use stock operations, not the storage algorithm |
| Information hiding | Keep changeable implementation decisions behind a stable interface | Replace integer storage later without requiring callers to rewrite normal operations |
| Invariant | Condition required of every valid state at defined observation boundaries | Quantity is an integer greater than or equal to zero |

For example, a plain dictionary plus a function can also establish an interface. OOP does not have a monopoly on encapsulation or abstraction. A class is particularly useful when the state is long-lived, has identity, must undergo controlled changes, or naturally belongs with related operations.

### 4.2 D01 — Expose the original problem

Predict the output before executing this deliberately defective design. This is not a recommended stock model.

```python
class Stock:
    def __init__(self):
        self.quantity = 5


stock = Stock()
stock.quantity -= 7
print(stock.quantity)
stock.quantity = "unknown"
print(stock.quantity)
```

Expected output:

```text
-2
unknown
```

The attribute accepts both an invalid quantity and an unrelated type. The language has not promised to enforce the warehouse's rules. Every caller now needs to understand the representation and duplicate the rules. If one client bypasses them, the object can become invalid. Adding more classes would not repair the problem: the missing piece is an explicit behavioral contract and ownership of the update.

A useful design has one authoritative location for the nonnegative-quantity rule. The caller should request a business operation such as removing units. The receiving object checks the request against its own state and rejects it if necessary. Other parts of the system may still validate their own concerns (authorization, representation, request size), but should not be the only source of the domain rule.

### 4.3 Class and object diagrams

The class diagram describes available attributes and operations; the object diagram shows particular live objects. Here `+` denotes the intended public interface and `-` denotes non-public by design convention, not enforced visibility.

```text
             Stock
    +--------------------------+
    | - _quantity: int         |
    +--------------------------+
    | + add(n)                 |
    | + remove(n)              |
    | + quantity (read only)   |
    +--------------------------+
```

```text
caller a ------> Stock object A: _quantity = 5
caller b ------> Stock object B: _quantity = 2
                     both are instances of Stock
```

Calling `a.remove(1)` acts on A, not on B. In a correct design the method changes the receiver's own state, not a common class attribute. A reference alias of A would observe the same change: encapsulation does not create automatic copies.

## 5. Abstraction and information hiding

### 5.1 Separate what from how

Abstraction is about selecting the details relevant to a caller. An inventory API might expose `add('A', 3)` without asking the caller to specify dictionary keys, acquire internal objects, decide how to represent quantity or update it. This reduces the knowledge the caller must carry. An abstraction is successful when the exposed behavior is meaningful and stable enough for its consumers. A vague method named `process_everything` may hide details, but it is not necessarily a useful abstraction: no one knows what it guarantees.

Information hiding focuses on preventing callers from depending on implementation choices that may change. For example, whether a stock object stores a quantity directly or derives it from a local ledger is a representation decision. If the interface guarantees the same quantity and rejection semantics, the caller need not know which representation is used. It does not mean hiding the public error conditions, costs, side effects, or semantics that matter to the caller. Those must be documented.

Encapsulation supplies a boundary; abstraction defines the useful view at that boundary; information hiding keeps unnecessary design choices from becoming dependencies. They overlap in practice, but are not identical. Encapsulation without a good abstraction can yield a giant object with dozens of meaningless getters; abstraction without a sound implementation can advertise an invariant that is not maintained.

### 5.2 D02 — A pure function can be the right abstraction

```python
def available_units(total, reserved):
    if type(total) is not int or type(reserved) is not int:
        raise ValueError("integer counts required")
    if not 0 <= reserved <= total:
        raise ValueError("invalid counts")
    return total - reserved


print(available_units(7, 2))
try:
    available_units(3, 4)
except ValueError:
    print("rejected")
```

Expected output:

```text
5
rejected
```

No new class is required: the computation receives every input explicitly and does not maintain state between calls. The public function name and its contract abstract away the calculation and validation. A class that merely wraps this function in a static method is not automatically more maintainable. If a component must own `total` and `reserved` across multiple requests and preserve their relationship on every update, the class may earn its existence. Distinguish a calculation on supplied values from an object that owns those values over time.

### 5.3 Design at the behavior boundary

Think in verbs and observable results rather than starting with a list of attributes. For a stock item the operations are receive and remove. Their meanings are concrete. A universal `set_quantity(value)` would permit changes with no explanation of why the stock changed; it may be appropriate for an explicitly specified administrative reconciliation workflow, but not as a substitute for ordinary transactions. Choose method names that reflect the business operations. A simple public data attribute is also reasonable when arbitrary assignment is truly part of its contract (for example, a scratch record's display label). Do not add an accessor to every field simply because it is in a class.

## 6. Public and non-public interfaces in Python

### 6.1 Naming conventions

Python code distinguishes supported public names from names reserved for implementation. A non-public attribute can still be accessed by Python code. The contract expresses what callers should depend on; it does not impose an access-control rule on other code running in the same process.

| Name form | Ordinary meaning | Example |
|---|---|---|
| `quantity`, `add` | Public by naming convention when documented as such | `stock.add(2)` |
| `_quantity`, `_check_amount` | Non-public by convention | Implementation detail that may change |
| `__quantity` | Triggers class-specific name mangling in applicable class definitions | `_Stock__quantity` |
| `__init__`, `__repr__` | Special names used by Python's data model | Not mangled; do not invent arbitrary special names |
| `class_` | Trailing underscore to avoid a keyword collision | Ordinary identifier |

Uppercase constant names express convention too; they are not read-only by language enforcement. `_` does not mean an automatically protected member. A documented extension interface might include an underscore name, but only when that usage is explicitly supported. The exact rule for mangling is at least two leading underscores and fewer than two trailing underscores, for relevant identifiers written in a class definition. Python prepends an underscore and the class name with its leading underscores removed. The all-underscore class name case is an exception; very long transformed names may be implementation-dependent. The simple examples below avoid those special cases.

### 6.2 D03 — A single underscore is a contract, not a lock

```python
class Stock:
    def __init__(self):
        self._quantity = 5

    def quantity(self):
        return self._quantity


s = Stock()
print(s.quantity())
print(s._quantity)
s._quantity = -9
print(s.quantity())
```

Expected output:

```text
5
5
-9
```

The method returns the internal value; it does not prevent direct assignment to `_quantity`. The leading underscore communicates that callers should not use the implementation field as part of the interface. This is a deliberate demonstration of contract violation. Do not make direct changes like this in application code or treat them as supported updates. We will add an actual domain operation and a property, but even those will not make an arbitrary Python process a trusted security boundary.

### 6.3 D04 — Double underscores and accidental name collisions

```python
class Base:
    def __init__(self):
        self.__count = 1

    def count(self):
        return self.__count


class Child(Base):
    def set_local(self):
        self.__count = 99


obj = Child()
obj.set_local()
print(obj.count())
print(sorted(vars(obj)))
try:
    print(obj.__count)
except AttributeError:
    print("unmangled name not found")
print(obj._Child__count)
obj._Base__count = 7
print(obj.count())
setattr(obj, "__count", 42)
print(obj.__count, obj.count())
```

Expected output:

```text
1
['_Base__count', '_Child__count']
unmangled name not found
99
7
42 7
```

The one-line subclass declaration previews a later topic. `Child` uses the inherited initializer here; full inheritance and initialization chains are covered in 10.06 and 10.07. While compiling the class bodies and methods, Python transforms the identifiers written in `Base` and `Child` differently. As a result there are two distinct keys in the same instance's ordinary namespace. This helps avoid accidental clashes in classes intended to be extended; it does not encrypt or make those keys inaccessible. The external expression `obj.__count` searches the unmangled name and initially fails. The explicit `_Base__count` assignment works. The string passed to `setattr` is used as written and creates a separate attribute on this ordinary instance. Do not infer that strings given to `getattr`, `setattr`, or `delattr` are automatically transformed.

```text
Child instance
  _Base__count  -> 7     (Base.count reads this)
  _Child__count -> 99    (Child.set_local writes this)
  __count       -> 42    (external dynamic assignment)
```

The final state includes all three attributes. `vars(obj)` returns the live instance dictionary for this ordinary object; modifying it is another possible bypass. Do not assume all Python objects have an instance dictionary (advanced layouts belong to M13). Prefer a single underscore for ordinary non-public fields. Choose double underscores when an accidental subclass name conflict is a real risk, not to signal stronger authorization or for every attribute by default. Debugger inspection of a private-by-convention field may be useful; dependence on it in public integration code is brittle.

### 6.4 Security boundary versus design boundary

Neither `_quantity`, `__quantity`, getter-only properties, nor method naming controls who may execute operations inside a Python process. Do not put a secret into an attribute and assume underscores prevent exfiltration. Security requires controls at an actual trust boundary, such as authenticated and authorized API requests, isolation of untrusted execution, least-privilege credentials and appropriate service permissions. In-memory encapsulation is a correctness and maintainability technique. It is useful for cooperating code, but it is not a sandbox. Do not run user-supplied Python or accept arbitrary `setattr` names from external requests. Map approved inputs to explicit domain operations and validate values. Use synthetic values in learning exercises.

## 7. Class invariants and controlled state transitions

### 7.1 From requirement to mathematical rule

A valid stock quantity `q` satisfies `type(q) is int` and `q >= 0`. We choose exact built-in integer counts for this lesson. Python's `bool` is a subclass of `int`, so checking only `isinstance(n, int)` would accept `True`; that is not an inventory amount in this contract. Integer subclasses are deliberately excluded as well. A `ValueError` is used consistently for invalid amounts in the roadmap example; other APIs may distinguish `TypeError` from `ValueError` if documented. Do not silently change the established contract just for style.

An invariant is a condition intended to hold after successful construction and at public operation boundaries, including after rejected operations in this design. A precondition specifies what must be true before a successful operation. A postcondition specifies the promised outcome. Input validation implements the failure contract when the precondition is not met. An operation may perform several internal steps; at the public boundaries it must restore the invariant. This lesson keeps the operations small enough that no intermediate invalid state is needed.

| Operation | Successful precondition | Postcondition | Invalid input |
|---|---|---|---|
| `Stock()` | None | `q = 0` | Not applicable |
| `add(n)` | Exact integer `n > 0` | `q_after = q_before + n` | Raise `ValueError`; unchanged |
| `remove(n)` | Exact integer `n > 0` and `n <= q_before` | `q_after = q_before - n` | Raise `ValueError`; unchanged |
| `quantity` | Valid instance | Return current integer; no mutation | No setter exposed |

Proof sketch under the stated assumptions (valid previous state, no external tampering, sequential execution and normal successful arithmetic): initialization yields zero. Adding a positive integer to a nonnegative integer yields another positive integer. Removing at most the existing amount yields a nonnegative integer. A rejected request raises before assignment, so the old value remains. By applying these steps repeatedly, all states reached through the supported operations preserve the invariant. This reasoning does not prove that every possible Python operation on an object preserves it; the non-public attribute demonstration explicitly shows a counterexample. It does not prove transaction atomicity under parallel access or resilience to process failure.

### 7.2 D05 — The roadmap's minimal Stock example

This is the original small example, with conventional formatting. Predict both the quantity and the absence of an assertion failure.

```python
class Stock:
    def __init__(self):
        self._quantity = 0

    def add(self, n):
        if type(n) is not int or n <= 0:
            raise ValueError('positive integer required')
        self._quantity += n

    @property
    def quantity(self):
        return self._quantity


s = Stock()
s.add(2)
assert s.quantity == 2
print(s.quantity)
```

Expected output:

```text
2
```

The initializer owns the initial state. The ordinary method `s.add(2)` receives `s` as its first argument. The condition uses short-circuit `or`: a noninteger need not undergo numeric comparison. The addition creates an integer value and rebinds `s._quantity` to it; integers are immutable. The assert is an illustrative check, not external-input validation. Replacing the explicit `if` with an `assert` could make the check disappear in optimized mode. Full construction and data model behavior belongs to M13; the behavior here uses ordinary Python objects.

### 7.3 D06 — Add removal and a getter-only property

A property exposes a method through attribute syntax. `@property` at class definition wraps the getter function in a property object. When the caller evaluates `s.quantity`, Python's ordinary attribute machinery invokes the getter with `s`; the caller does not use parentheses. With no setter, ordinary assignment to that property fails with `AttributeError`. We only need the getter form in this file. Setters, deleters and descriptor precedence are studied later in M13.06 and M13.11.

```python
class Stock:
    def __init__(self):
        self._quantity = 0

    @property
    def quantity(self):
        return self._quantity

    def add(self, n):
        if type(n) is not int or n <= 0:
            raise ValueError("positive integer required")
        self._quantity += n

    def remove(self, n):
        if type(n) is not int or n <= 0:
            raise ValueError("positive integer required")
        if n > self._quantity:
            raise ValueError("insufficient stock")
        self._quantity -= n


s = Stock()
s.add(5)
s.remove(2)
print(s.quantity)
for amount in (4, -1, True):
    try:
        s.remove(amount)
    except ValueError:
        print("rejected", s.quantity)
try:
    s.quantity = 8
except AttributeError:
    print("no setter", s.quantity)
s._quantity = -1  # intentional violation: not a supported operation
print("bypass", s.quantity)
```

Expected output:

```text
3
rejected 3
rejected 3
rejected 3
no setter 3
bypass -1
```

Trace the supported operations (omit the deliberate final bypass):

| Step | Receiver state before | Check | Receiver state after |
|---|---:|---|---:|
| initialize | not established | assign zero | 0 |
| add(5) | 0 | positive exact integer | 5 |
| remove(2) | 5 | positive and at most 5 | 3 |
| remove(4) | 3 | 4 exceeds 3 | 3 |
| remove(-1) | 3 | not positive | 3 |
| remove(True) | 3 | type is bool, not int | 3 |
| quantity = 8 | 3 | property has no setter | 3 |

The property advertises observation, not unrestricted mutation. It returns an immutable integer; the caller cannot mutate that integer in place. A local name can be rebound to a different integer without affecting the stock. In contrast, returning a mutable list would allow callers to mutate the list itself even with no property setter. Always ask what object the getter returns. A getter should normally be cheap and not surprising. Avoid a property that silently performs an expensive network request, writes a file or charges money. Use a clearly named operation for work with such consequences.

### 7.4 Validate before mutation

The wrong order would be to decrement first and then discover that the new quantity is negative. Even raising an exception at that point does not automatically undo the mutation. Reversing the update in an exception handler is unnecessary here and adds failure paths. Check every relevant condition first, then perform the change. If a business operation touches multiple objects, validation may need to cover the complete proposed change before any object is updated. In more complex cases you may need transactions, locks or compensation; those are later responsibilities. Our stock example is deliberately scoped to one update at a time and offers no cross-thread or durable guarantee.

## 8. Mutable state and ownership

### 8.1 D07 — A read-only property can leak a mutable reference

```python
class Tags:
    def __init__(self):
        self._tags = ["fragile"]

    @property
    def tags(self):
        return self._tags  # deliberate reference leak

    def snapshot(self):
        return tuple(self._tags)


record = Tags()
leaked = record.tags
leaked.append("unsafe")
print(record.tags)
view = record.snapshot()
new_view = view + ("external",)
print(record.snapshot())
print(new_view)
```

Expected output:

```text
['fragile', 'unsafe']
('fragile', 'unsafe')
('fragile', 'unsafe', 'external')
```

The returned list is the same list referenced by `_tags`, so the caller mutates internal state without using an intended business operation. A tuple snapshot prevents that form of mutation in this example because every element is an immutable string. It does not remove the tag that was already injected. In a real repair, remove or change the leaking property and expose appropriate controlled update operations plus a snapshot. Returning a shallow tuple or dictionary of nested mutable objects does not make the entire object graph immutable. A shallow snapshot separates the outer container only; nested references can still leak. A full deep copy has costs and semantics of its own; M13 covers copying. Do not blindly copy objects such as handles, large tensors or connection clients.

```text
Before repair:
record._tags ----+----> list ["fragile", "unsafe"]
leaked ----------+

After snapshot:
record._tags ---------> list of strings
view -----------------> tuple of references to those immutable strings
new_view -------------> another tuple, with an additional string
```

Ownership answers who is responsible for protecting a piece of mutable state. A component may create a collaborator and retain it, or receive one from outside and share it. Those choices differ: if another caller keeps an alias, it can update that collaborator independently. Do not confuse assignment of a reference with transfer of exclusive ownership. You may intentionally share a connection, model or policy object, but must then document who may mutate it, who may close it, and how concurrent use is coordinated. No such synchronization or resource lifetime guarantee follows from storing `self.client = client`.

## 9. Composition from first principles

### 9.1 What is composition?

In ordinary Python design, composition means building behavior by holding and using other objects. A component may contain owned parts or use collaborators supplied by another part of the application. We use the term broadly for object collaboration; in strict UML terminology a strong composition relationship implies stronger whole/part ownership, while a shared or borrowed association may have different lifetime semantics. A Python attribute reference does not itself enforce either relationship.

- A stock item owns its own quantity and provides domain operations.
- An inventory owns a collection of stock items and locates the requested item.
- A client communicates with the inventory; it need not fetch a stock instance and manipulate it directly.

```text
                  Client
                     |
                 public calls
                     v
                 Inventory
             _items dictionary
               /            \
       key "A"                key "B"
           |                      |
           v                      v
       Stock A                 Stock B
       _quantity: 5            _quantity: 2
```

An inventory **has** stock items; it is not itself one stock item. Inheritance describes a type relationship and expectations of substitutability; composition describes use/containment of collaborators. The former will be developed in 10.06, but it is already possible to notice that an inventory cannot sensibly substitute for an individual stock item. Do not make it inherit Stock simply to reuse `add`: it would have a single quantity as well as a collection of quantities, with ambiguous meaning. Use a method on the inventory to locate the relevant instance and delegate.

### 9.2 Delegation and dependency relationships

Delegation occurs when one object asks another object to perform work within that object's responsibility. For `inventory.remove('A', 2)`, the inventory handles key validation and lookup, then calls the stock object's `remove(2)`. The inventory depends on the stock interface. It does not repeat the stock arithmetic and cannot accidentally apply a different positive-amount rule unless it bypasses that interface. It is responsible for its own concerns: unique membership, a valid SKU representation, and selection of the correct object. The stock object does not need a reference back to the inventory. Keep the dependency direction simple.

| Component | Owns | Knows about | Must not do in this lesson |
|---|---|---|---|
| `Stock` | Quantity, local invariant | Integer amounts and state | Manage SKU lookup, parse files or authorize clients |
| `Inventory` | Mapping of SKU to Stock | SKU rules and public Stock operations | Reimplement stock arithmetic or expose live mapping |
| Caller | Input and orchestration outside domain | Public Inventory contract | Write `_items` or `_quantity` directly |

Cohesion means related responsibilities stay together. Coupling is the dependency one component has on another's behavior or representation. Some coupling is necessary: composition does not remove dependencies, it makes them explicit. A dependency on a documented operation is usually easier to maintain than dependence on an internal dictionary layout. Do not demand maximum abstraction; two simple cooperating classes are enough for this problem.

## 10. D08 — Build a composed inventory domain model

### 10.1 Requirements and API

Design a small, synchronous in-memory model with no persistence, external calls, reservation workflow or thread safety. Use synthetic SKUs. A SKU is a string of 1–20 characters containing only ASCII uppercase letters, digits or hyphen; we deliberately accept hyphen alone under this simplified rule. Reject whitespace, lowercase and other characters rather than silently normalizing. More sophisticated SKU semantics, stable identifiers and normalization belong to the later inventory project. This local policy is an instructional choice, not a universal standard. Each registered SKU starts with zero units. Duplicate registration raises `ValueError` without replacing existing stock. A valid but unknown SKU raises `KeyError` in lookup operations. An invalid SKU raises `ValueError` first. Invalid amounts and overselling raise `ValueError`. No operation returns a live internal Stock instance or dictionary. `snapshot()` returns a new mapping with immutable string keys and integer values. Successful modifying methods return `None`.

| Method | Responsibility | Expected result |
|---|---|---|
| `register(sku)` | Validate exact key; create owned Stock | New zero-quantity record, or error without change |
| `add(sku, n)` | Look up item, delegate addition | Update exactly one item; return None |
| `remove(sku, n)` | Look up item, delegate removal | Update exactly one item; return None |
| `quantity(sku)` | Look up item, observe quantity | Current integer |
| `snapshot()` | Produce detached summary | New dictionary of primitive immutable values |

### 10.2 Implementation

Hand-write the two classes. Identify each point where a reference is returned or stored. `_stock` is a non-public lookup helper, not a supported way for clients to gain access to the internal parts. `_check_sku` uses a static method because it needs only the supplied value; a module-level helper would also be appropriate. This revisits 10.04 without making method type the focus of the lesson.

```python
class Stock:
    """Own one nonnegative integer quantity."""

    def __init__(self):
        self._quantity = 0

    @property
    def quantity(self):
        return self._quantity

    def add(self, n):
        if type(n) is not int or n <= 0:
            raise ValueError("positive integer required")
        self._quantity += n

    def remove(self, n):
        if type(n) is not int or n <= 0:
            raise ValueError("positive integer required")
        if n > self._quantity:
            raise ValueError("insufficient stock")
        self._quantity -= n


class Inventory:
    """Own a collection of Stock objects keyed by exact SKU."""

    def __init__(self):
        self._items = {}

    @staticmethod
    def _check_sku(sku):
        if type(sku) is not str or not (1 <= len(sku) <= 20):
            raise ValueError("invalid SKU")
        if any(c not in "ABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789-" for c in sku):
            raise ValueError("invalid SKU")

    def register(self, sku):
        self._check_sku(sku)
        if sku in self._items:
            raise ValueError("duplicate SKU")
        self._items[sku] = Stock()

    def _stock(self, sku):
        self._check_sku(sku)
        if sku not in self._items:
            raise KeyError(sku)
        return self._items[sku]

    def add(self, sku, n):
        self._stock(sku).add(n)

    def remove(self, sku, n):
        self._stock(sku).remove(n)

    def quantity(self, sku):
        return self._stock(sku).quantity

    def snapshot(self):
        return {sku: stock.quantity for sku, stock in self._items.items()}

inv = Inventory()
inv.register("A")
inv.register("B")
inv.add("A", 5)
inv.add("B", 2)
inv.remove("A", 3)
print(inv.snapshot())
for action in (lambda: inv.remove("A", 3), lambda: inv.register("B")):
    try:
        action()
    except ValueError:
        print("rejected", inv.snapshot())
try:
    inv.quantity("C")
except KeyError:
    print("unknown SKU")
external = inv.snapshot()
external["A"] = 999
print(inv.quantity("A"), external["A"])
```

Expected output:

```text
{'A': 2, 'B': 2}
rejected {'A': 2, 'B': 2}
rejected {'A': 2, 'B': 2}
unknown SKU
2 999
```

### 10.3 Walk through the delegation

```text
inv.remove("A", 3)
  -> Inventory.remove(inv, "A", 3)
     -> inv._stock("A")
        -> check SKU
        -> get Stock A from inv._items
     -> Stock.remove(stock_A, 3)
        -> check amount and sufficiency
        -> change Stock A from 5 to 2
     <- None from Stock.remove (ignored)
  <- None from Inventory.remove
```

Before the call, A holds five and B holds two. `_stock` returns a reference to A for internal use, not a copy. Calling `remove` binds A as the receiver; no lookup of B occurs. A now holds two, while B still holds two. Attempting to remove three more units raises before mutation. `Inventory.remove` does not catch and conceal the error; the caller can decide how to report or recover from it. The duplicate registration check occurs before constructing or assigning a replacement. The snapshot comprehension creates a fresh dictionary; each value is fetched as an integer property. Modifying `external` changes that new dictionary, not the model. Dictionary display order here follows the order of registration; the domain contract does not require sorting.

| Sequence | A | B | Observation |
|---|---:|---:|---|
| register A, B | 0 | 0 | two independent objects |
| add A 5 | 5 | 0 | A changed |
| add B 2 | 5 | 2 | B changed |
| remove A 3 | 2 | 2 | delegated change |
| remove A 3 again | 2 | 2 | rejected |
| register B again | 2 | 2 | rejected, original B retained |
| mutate snapshot | 2 | 2 | model unchanged |

### 10.4 Correctness reasoning at the composed boundary

In addition to the stock invariant, every supported inventory state has a dictionary with valid unique SKU keys, each mapping to a separately created valid Stock. Initialization gives an empty mapping. Registration checks the key and duplication before insertion. Add and remove preserve the stock invariant and do not change dictionary membership. Observation and snapshot do not update the model. With sequential cooperating callers, each new valid state follows from an earlier valid state. Direct internal mutation, sharing an internal Stock, concurrent interleaving, and crashes are outside this reasoning. The public contract must not claim guarantees that the implementation cannot provide.

### 10.5 Cost model

Let `m` be the number of registered SKUs and `L` the length of a SKU. Checking the length of a built-in string is constant time in usual CPython execution; checking allowed characters scans at most 20 characters in this contract, O(L) as a function of the scan length. A normal dictionary lookup has expected constant-time behavior for fixed-size keys under ordinary hashing assumptions, not a worst-case language guarantee; hashing a previously unhashed key can require work proportional to its length. Insertion is typically amortized constant for bounded-size keys, with resizing costs. Thus a single lookup/update has expected O(1) with respect to `m` for bounded SKU and quantity sizes. Python integers are arbitrary precision; arithmetic on growing values is not unconditionally constant time in bit length. `snapshot()` visits all m entries, so takes O(m) time and O(m) additional mapping storage for bounded-size keys and values; the immutable objects are referenced, not necessarily duplicated. The owned model holds O(m) entries plus their object/value sizes. These are theoretical estimates, not measured timings or exact memory layout claims.

For this local lesson use at most 100 records, SKU length 20 and amounts no more than 10,000 units per test input. The demonstration does not enforce a global inventory-size or arbitrary-integer limit and is not hardened against adversarial resource use. A production boundary would enforce request-size, business maximum, capacity, authorization and time limits; more robust persistence/concurrency policies are later topics. Do not assume an extra method call or class always improves or harms performance. Measure realistic workloads in the relevant environment when performance matters.

## 11. D09 — Collaborators supplied from outside: parser and validator

The inventory creates its Stock objects internally. Sometimes a component should receive collaborators instead: for example, an ingestion component may use a parser configured for a representation and a validator configured for domain rules. The parser should convert representation into values, while the validator decides whether those values are acceptable. A coordinator connects them. This keeps parsing decisions separate from business policy. The following small example accepts a positive decimal quantity from a prefixed line. It is not CSV processing; quoted or nested formats should use their owning parsers. It is not a full data pipeline or a formal typed interface.

```python
class QuantityParser:
    def __init__(self, prefix):
        if type(prefix) is not str or not prefix or len(prefix) > 16:
            raise ValueError("invalid prefix")
        self._prefix = prefix

    def parse(self, text):
        if type(text) is not str or not (1 <= len(text) <= 32):
            raise ValueError("invalid record")
        if not text.startswith(self._prefix):
            raise ValueError("wrong prefix")
        digits = text[len(self._prefix):]
        if not digits or any(c not in "0123456789" for c in digits):
            raise ValueError("invalid decimal count")
        return int(digits)


class QuantityValidator:
    def __init__(self, maximum):
        if type(maximum) is not int or maximum <= 0:
            raise ValueError("invalid maximum")
        self._maximum = maximum

    def validate(self, quantity):
        if type(quantity) is not int or not 0 < quantity <= self._maximum:
            raise ValueError("outside allowed range")
        return quantity


class Ingestion:
    def __init__(self, parser, validator):
        self._parser = parser
        self._validator = validator

    def ingest(self, text):
        quantity = self._parser.parse(text)
        return self._validator.validate(quantity)


parser = QuantityParser("qty=")
validator = QuantityValidator(10)
pipeline = Ingestion(parser, validator)
print(pipeline.ingest("qty=7"))
for text in ("qty=0", "qty=11", "qty=seven", "wrong=7"):
    try:
        pipeline.ingest(text)
    except ValueError as exc:
        print(str(exc))
strict_pipeline = Ingestion(parser, QuantityValidator(3))
try:
    strict_pipeline.ingest("qty=7")
except ValueError:
    print("strict policy rejected")
```

Expected output:

```text
7
outside allowed range
outside allowed range
invalid decimal count
wrong prefix
strict policy rejected
```

A record can be syntactically valid yet semantically invalid: `qty=0` parses into an integer but fails the validator's positive-range rule. Parsing must finish before validation. An error in parsing means validation never runs. `Ingestion` does not manufacture a default value or suppress failure. It holds references to collaborators; the parser is shared with the strict pipeline. The caller must supply objects meeting the described `parse` and `validate` contracts. The initializer does not dynamically certify them; incorrect collaborators may fail when used. Formal structural typing, dependency inversion and test doubles are developed in M11. No class hierarchy, registry, container framework or third-party dependency is required here.

```text
              raw text
                 |
              Ingestion
          /                \
  parser.parse(text)     validator.validate(quantity)
          |                    |
       int or error          valid int or error
```

The execution order is parse, then validate; the two lines from Ingestion indicate reference relationships, not parallel work. The parser and validator each hold a useful independent configuration. If the operation were a one-off calculation with no need for configured objects, two ordinary functions might be simpler. A parser that mutates shared state would require an explicit sharing policy; the example does not demonstrate arbitrary collaborator thread safety. The validator does not enforce authorization; it enforces a numeric domain rule.

## 12. Verification: D10 — Test the composed model

Derive the expected results from the requirements before running any implementation. Testing only `add(2)` would miss an oversell, accidental sharing, a reference leak or duplicate-key replacement. Tests should inspect public behavior, not insist that `_items` remain a dictionary forever. A dictionary is the implementation today; public contracts should survive a reasonable internal refactoring. Tests may deliberately inspect internals while debugging, but a public behavior regression suite should not depend on those details.

| Case | Expected behavior |
|---|---|
| initialize and register | Zero, unique membership |
| add then remove all | Zero boundary is valid |
| invalid positive amount | Rejection with unchanged complete snapshot |
| over-removal | Rejection before change |
| modify A while B exists | B unchanged |
| two Inventory instances | No cross-inventory leakage |
| duplicate | Existing count retained |
| unknown or malformed SKU | Specified exception; no accidental registration |
| external snapshot mutation | Model unaffected |
| getter-only property | Normal assignment rejected; original quantity preserved |

The following independent script repeats exactly the model from D08 so that you can run it without needing any other file. In real repositories, import the implementation under test rather than copying it into the tests: here the duplication only serves the standalone teaching format. `unittest.TestCase` provides assertion methods that fail the test when a specified condition is not met; `assertRaises` is a test context manager, not a production recovery policy. You have already used basic `with` and exceptions; implementation of context managers belongs to M12. `subTest` labels variations of an input. Test fixtures are new objects created for each test so a previous test cannot contaminate another.

```python
import unittest

class Stock:
    """Own one nonnegative integer quantity."""

    def __init__(self):
        self._quantity = 0

    @property
    def quantity(self):
        return self._quantity

    def add(self, n):
        if type(n) is not int or n <= 0:
            raise ValueError("positive integer required")
        self._quantity += n

    def remove(self, n):
        if type(n) is not int or n <= 0:
            raise ValueError("positive integer required")
        if n > self._quantity:
            raise ValueError("insufficient stock")
        self._quantity -= n


class Inventory:
    """Own a collection of Stock objects keyed by exact SKU."""

    def __init__(self):
        self._items = {}

    @staticmethod
    def _check_sku(sku):
        if type(sku) is not str or not (1 <= len(sku) <= 20):
            raise ValueError("invalid SKU")
        if any(c not in "ABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789-" for c in sku):
            raise ValueError("invalid SKU")

    def register(self, sku):
        self._check_sku(sku)
        if sku in self._items:
            raise ValueError("duplicate SKU")
        self._items[sku] = Stock()

    def _stock(self, sku):
        self._check_sku(sku)
        if sku not in self._items:
            raise KeyError(sku)
        return self._items[sku]

    def add(self, sku, n):
        self._stock(sku).add(n)

    def remove(self, sku, n):
        self._stock(sku).remove(n)

    def quantity(self, sku):
        return self._stock(sku).quantity

    def snapshot(self):
        return {sku: stock.quantity for sku, stock in self._items.items()}


class InventoryTests(unittest.TestCase):
    def setUp(self):
        self.inv = Inventory()
        self.inv.register("A")
        self.inv.register("B")
        self.inv.add("A", 5)
        self.inv.add("B", 2)

    def test_initial_and_zero_boundary(self):
        fresh = Inventory()
        self.assertEqual(fresh.snapshot(), {})
        self.assertIsNone(fresh.register("X"))
        self.assertEqual(fresh.quantity("X"), 0)
        self.assertIsNone(fresh.add("X", 1))
        self.assertIsNone(fresh.remove("X", 1))
        self.assertEqual(fresh.quantity("X"), 0)

    def test_independent_items(self):
        self.inv.remove("A", 3)
        self.assertEqual(self.inv.snapshot(), {"A": 2, "B": 2})
        self.inv.add("B", 4)
        self.assertEqual(self.inv.snapshot(), {"A": 2, "B": 6})

    def test_invalid_amounts(self):
        for method in (self.inv.add, self.inv.remove):
            for value in (0, -1, True, False, 1.5, "1", None):
                with self.subTest(method=method.__name__, value=value):
                    with self.assertRaises(ValueError):
                        method("A", value)
                    self.assertEqual(self.inv.snapshot(), {"A": 5, "B": 2})

    def test_oversell_unchanged(self):
        with self.assertRaises(ValueError):
            self.inv.remove("A", 6)
        self.assertEqual(self.inv.snapshot(), {"A": 5, "B": 2})
        self.inv.remove("A", 5)
        with self.assertRaises(ValueError):
            self.inv.remove("A", 1)
        self.assertEqual(self.inv.snapshot(), {"A": 0, "B": 2})

    def test_duplicate_unchanged(self):
        with self.assertRaises(ValueError):
            self.inv.register("A")
        self.assertEqual(self.inv.snapshot(), {"A": 5, "B": 2})

    def test_unknown_sku(self):
        for method, args in ((self.inv.quantity, ("C",)),
                             (self.inv.add, ("C", 1)),
                             (self.inv.remove, ("C", 1))):
            with self.subTest(method=method.__name__):
                with self.assertRaises(KeyError):
                    method(*args)
                self.assertEqual(self.inv.snapshot(), {"A": 5, "B": 2})

    def test_sku_boundary(self):
        for invalid in ("", "a", " A", "A B", "É", "X" * 21, 1, None):
            with self.subTest(sku=invalid):
                with self.assertRaises(ValueError):
                    self.inv.register(invalid)
                with self.assertRaises(ValueError):
                    self.inv.quantity(invalid)
                self.assertEqual(self.inv.snapshot(), {"A": 5, "B": 2})
        self.inv.register("X" * 20)
        self.inv.register("-")
        self.assertEqual(self.inv.quantity("X" * 20), 0)
        self.assertEqual(self.inv.quantity("-"), 0)

    def test_independent_inventories(self):
        other = Inventory()
        other.register("A")
        other.add("A", 1)
        self.assertEqual(other.snapshot(), {"A": 1})
        self.assertEqual(self.inv.snapshot(), {"A": 5, "B": 2})

    def test_snapshot_is_detached(self):
        copied = self.inv.snapshot()
        copied["A"] = -99
        copied["NEW"] = 1
        del copied["B"]
        self.assertEqual(self.inv.snapshot(), {"A": 5, "B": 2})

    def test_stock_property(self):
        s = Stock()
        s.add(3)
        with self.assertRaises(AttributeError):
            s.quantity = 9
        self.assertEqual(s.quantity, 3)


if __name__ == "__main__":
    unittest.main()
```

Expected observation: ten tests pass (`Ran 10 tests`, followed by `OK`); duration and test-runner formatting may vary. The suite verifies behavior of supported operations, not security against deliberate access to non-public attributes. It does not test the ingestion pipeline, which is a separate demonstration. Do not claim that these ten tests cover all production cases.

### 12.1 Verify the tests themselves

In one disposable copy, introduce a defect by deleting the sufficiency check from `Stock.remove`, keeping all tests unchanged. Predict which test will fail. In a fresh copy, introduce a different defect by returning the same Stock object for multiple registrations (for example, add an instance field initialized to one `Stock()` and use that reference for every new key). Predict which tests reveal shared state. Restore the original implementation each time and rerun the entire unchanged suite. A test that fails for an unrelated syntax error is not evidence that it detected the behavioral defect; ensure the changed code still executes. Record the actual failing test names, failure messages and restored results. No test deletion, excessive mocking, broad exception catching or changing expected values to match a broken implementation is acceptable.

## 13. Debugging, design review and engineering applications

### 13.1 Systematic debugging procedure

Start with a specific observable contract violation. Reproduce it with two objects and the smallest input. Trace receiver identity, state before/after, exception class, and the call stack. Determine whether the problem is an incorrect requirement, input validation, wrong ownership, a leaked reference, selection of the wrong collaborator or an incorrect state transition. Fix the smallest responsible component; rerun both the failing case and all regression tests. Do not add a new abstraction merely to hide a bug.

| Symptom | Likely cause | Investigation | Corrective approach |
|---|---|---|---|
| Negative quantity after exception | Mutated before validation | Trace before/after; examine remove sequence | Validate before assignment |
| B changes when A changes | Shared Stock or shared mapping | Compare `is` identities in a disposable debugger | Allocate one owned part per key and mapping per inventory |
| `AttributeError` writing quantity | No property setter | Read contract; test the supported operation | Use `add`/`remove`, not direct assignment |
| `AttributeError` for `__count` | Unmangled external name | Inspect `vars` for the demonstration | Use the public interface; debug mangling if necessary |
| Snapshot edits change model | Leaked mutable reference | Compare identity; mutate a copy in a test | Return safe snapshot or explicit immutable values |
| Duplicate silently resets stock | Assignment before membership check | Reproduce with a nonzero existing record | Reject duplicate before insertion |
| Value error reported as successful | Broad handler swallowed domain failure | Inspect exception path and caller | Propagate or handle specific error at correct boundary |
| Ingestion rejects valid representation | Validator policy differs from parser contract | Run parse and validate separately | Clarify the policy rather than bypass validation |

A failure in the domain object should not be fixed by rewriting every caller. If an exception is correct, the caller must respect it. If the public contract must change, document the change separately and update dependent callers intentionally. Do not call a behavior change a pure refactoring.

### 13.2 Design-review questions and trade-offs

| Option | When useful | Cost or limitation |
|---|---|---|
| Plain function and data | Stateless computation, small transforms | Caller may still own changing state; contract must be explicit |
| Simple public attributes | Transparent data with no controlled update requirement | Arbitrary assignment allowed; inappropriate for invariant-critical state |
| Controlled methods and property | Stateful entity with business rules | More API decisions; not access control |
| Composition | Different responsibilities, independent parts, configurable collaborators | Extra objects and reference relationships; interface must stay clear |
| Inheritance | Genuine specialization with a compatible behavioral contract | Tight relationship to base contract and evolution; detailed treatment next |

Ask whether a new class has a responsibility, whether it owns state or a policy, and whether it makes callers simpler. Avoid a wrapper that merely forwards every call with no added meaning, unless an actual boundary or adaptation is required. Avoid a giant class that handles parsing, I/O, validation, database transactions, model inference and presentation simultaneously. Consider extracting pure transformations first; they can remain plain functions. Keep public methods descriptive; do not use arbitrary underscore names or dozens of getters/setters to imitate other languages. Readability and independent tests are more valuable than maximizing pattern count. Later M16 explains more sophisticated design trade-offs; do not import those patterns prematurely.

### 13.3 Transfer to software, data and AI systems

These are illustrative engineering scenarios, not claims about particular deployed products. Use the same questions: who owns state, what contract is public, where is validation performed, what may be shared, and where is the real trust boundary?

| Discipline | Representative design | Boundary to preserve |
|---|---|---|
| Software/backend | Order entity and order collection | Nonnegative line counts; no direct state bypass from an HTTP payload |
| Data engineering | Configured parser + validator + ingestion coordinator | Parse vs semantic validation; rejected input not silently transformed |
| DevOps/SRE | Deployment status object and monitoring client | Explicit state changes; credential ownership outside the object naming convention |
| ML engineering | Model-serving adapter with a backend and input validator | Model input/output contracts; backend resource ownership; no unvalidated data fed into a model |
| MLOps/platform | Run descriptor and artifact-store collaborator | Clear component responsibilities and documented lifecycle; persistence/transactions separate |
| GenAI | Provider client + request policy + response processor | Token limits, output validation, error propagation; secrets handled at actual security boundaries |
| Agent engineering | Tool runner + policy evaluator + state store | Explicit allowed operations; external tool authorization independent of private-by-convention attributes |
| AI infrastructure | Worker controller + metrics collector + scheduler client | Separate orchestration from resource tracking; correct shared-state and concurrency policy |

For a local model-adapter exercise, imagine an object holds a backend with an `infer(text)` operation and an input checker. The adapter validates text, delegates to the backend, validates the returned result, and increments a successful-call counter only after successful validation. It should not pretend that a naming convention can protect a live API key or enforce a tenant boundary. It may hold a reference to an expensive shared backend without copying it; that is not ownership of the backend's shutdown. Decide which component closes resources and how failures are reported. Actual inference, concurrency, cost metrics, API security and lifecycle management are outside this lesson; use only a deterministic local substitute in exercises.

### 13.4 Compatibility and safety

The demonstrations use Python 3.13 language and standard-library mechanisms. No recent-only syntax or third-party dependency is necessary. Other interpreters and versions may implement attribute storage, allocation and performance differently; rely on documented semantics, not specific addresses or exact object sizes. The usual instance namespace diagram is a conceptual reference model. There are special attribute lookup cases (including descriptors), but you do not need to implement them to understand the observed getter-only property. Do not generalize from ordinary classes to every object type. Type annotations, when introduced, do not replace explicit runtime validation (M11).

Run bounded local examples with synthetic records. Use exact input checks, keep secrets out of exceptions and logs, avoid `eval`, `exec`, unsafe deserialization and dynamic assignment to untrusted names. Do not use arbitrary classes or commands from external input. No resources are acquired in the demonstrations, so there is no file/socket to close. In future code, deterministic cleanup of external resources matters independently of object reachability; garbage collection is not a substitute. The lesson does not claim production readiness of an in-memory model.

## 14. Guided practical coding exercises

For each exercise, work in a new temporary script; first predict an expected result on paper. Write the code yourself, introduce an intentional failure, test it and record the repair. All exercises use standard Python and small synthetic data. Do not upload real inventory or credentials.

### G01 — Establish the stock boundary

Objective: convert D01 into the stock interface used in D05/D06. Start with a single instance, then add a second instance. Write initialization, the getter-only property, positive-amount validation, and removal. Verify no direct public setter is available. Steps: identify valid state, define success conditions, write the negative case before the implementation, check conditions before updates, then run the normal case. Introduce a bug by moving the insufficient-stock check after mutation; demonstrate that an exception does not restore the old state. Repair.

| Operation | Expected result |
|---|---|
| New A and B | A=0, B=0 |
| A.add(4), A.remove(4) | A=0, B=0 |
| A.remove(1) | `ValueError`; both unchanged |
| B.add(True) | `ValueError`; both unchanged |
| A.quantity = 1 | `AttributeError`; both unchanged |

Deliver a script, test output, state table, and brief explanation of why `_quantity` remains accessible to cooperating Python code despite the design convention. Explicitly demonstrate a bypass only in a disposable isolated instance.

### G02 — Inspect namespace conventions

Objective: explain mangling and ordinary non-public names. Recreate D04 with different short class and attribute names. On paper predict the keys that will appear. Add an ordinary name with one leading underscore. Inspect the class namespace for the existing special method `__init__` to observe that it has not been mangled; do not invent new special names. Read `vars` without altering it, and compare external attribute access, string-based `getattr` and the explicit transformed spelling. Try an external `getattr(obj, '__count')` for the equivalent chosen name before creating it. Catch the exact expected exception. Do not confuse the dynamic string with a lexical identifier. Record the class-specific key names, values and why a leading underscore is not an access-control mechanism. Explain which public method callers should use. No security claims based on the experiment.

### G03 — Compose and isolate

Objective: implement D08 in your own words and verify delegation. Begin with A=0 and B=0, add five to A and three to B, then remove one from A. The expected snapshot is `{'A': 4, 'B': 3}`. Attempt a duplicate A and an oversell from B; both should raise `ValueError` and leave the same snapshot. Modify a returned snapshot and show no effect on the inventory. Next, temporarily use a shared Stock instance for all keys and run unchanged tests. Restore one object per key. Draw object references before and after the repair. Deliver the script, behavioral tests, actual output and a short explanation of why `Inventory` is not a kind of `Stock`.

## 15. Independent coding exercises and integrated problem

Complete the following without copying the worked implementations or asking AI to write your first solution. You may use standard library documentation. Write independent expected results from these specifications before coding. Complete solutions are intentionally not provided. The hints identify design directions, not algorithms to copy. These are lesson-scale exercises, not substitutes for the scheduled inventory project. All activities stay local and bounded: at most 100 records, at most 1,000 characters in a synthetic record and small integer counts. If you choose stricter limits, document them and test their boundaries; do not alter the required observable behavior. Provide a runnable script, tests, contract table, diagram and short design decision for each.

### I01 — Ticket counter (beginner)

A ticket pool starts with a fixed positive capacity passed at construction. `remaining` is a read-only integer property. `book(n)` reduces remaining by a positive exact integer no greater than remaining; `cancel(n)` increases remaining by a positive exact integer without exceeding capacity. Invalid capacities, invalid amounts and invalid transitions raise `ValueError`. `capacity` must be readable without normal assignment. Successful updates return None. Preserve `0 <= remaining <= capacity`; no persistence or external booking service. Capacity and remaining are independent for different pools. Hints: define a single owner for capacity and remaining; compare a property and a direct public field; check conditions before mutation. Do not model individual bookings or guarantee cancellation authorization; this is only a count-based exercise.

| Acceptance ID | Scenario | Expected |
|---|---|---|
| T01 | pool capacity 4, book 4 | remaining 0 |
| T02 | book 1 from remaining 0 | `ValueError`; remains 0 |
| T03 | cancel 2 from 0 | remaining 2 |
| T04 | cancel 3 from 2 | `ValueError`; remains 2 |
| T05 | capacity 0, True or '4' | construction rejected |
| T06 | book/cancel 0, -1, True, 1.0, '1' | rejected; unchanged |
| T07 | second pool capacity 4 | unaffected by first; property assignment rejected |

Explain why this design is not an actual ticketing system and what state it lacks. Add a test that would catch incrementing before checking capacity.

### I02 — Bounded ingestion (intermediate)

Compose an object that parses synthetic records of the form `NAME:count` and a configurable validator that enforces a maximum count between 1 and 100. Exactly one colon, ASCII uppercase name of 1–10 letters, nonempty ASCII decimal digit sequence of 1–3 characters (leading zeros accepted), no spaces, integer result positive and no greater than the validator's maximum. Wrong type, wrong syntax or semantic range raises `ValueError`. The parser rejects inputs longer than 14 characters before splitting and returns a pair `(name, count)`; the validator receives it and returns a valid pair. The coordinator delegates in order and adds no state beyond collaborator references. The validator should also reject malformed pairs if called directly: require a two-element tuple, name meeting the same rule and an exact integer count. You may use a shared pure name-validation helper. Do not put the maximum into the parser. Hints: make the parsed representation explicit; create two validators and reuse the same parser. Avoid inheritance and a framework. Use only synthetic data.

| Acceptance ID | Scenario | Expected |
|---|---|---|
| P01 | max 10, `"AB:007"` | `('AB', 7)` |
| P02 | max 3, same input | `ValueError` |
| P03 | `"AB:0"` | syntax parses, semantic rejection |
| P04 | `"AB:1:2"`, `"AB:"`, `"ab:1"`, `"AB: 1"`, `"AB:１２"`, `"AB:1234"` | representation rejected |
| P05 | None or 7 as input | `ValueError` |
| P06 | direct validator: `('AB', True)`, `('ab', 1)`, `('AB',)` | `ValueError` |
| P07 | max 0, True or 101 | construction rejected |

Defend whether the validator should share the name helper or rely solely on a trusted parser. Test that a valid-looking but out-of-range parsed value is rejected. Explain how collaborator references support separate policy configurations without requiring a new subclass. A correct result does not establish full formal interface conformance.

### I03 — Local model-serving adapter (challenge)

Design an `InferenceService` holding an externally supplied `backend` with an `infer(text)` method and a local `TextPolicy` with a `validate(text)` method. The policy accepts only exact strings with length 1–100 after trimming surrounding whitespace; reject input strings longer than 200 before trimming. Reject empty trimmed input with `ValueError`. A valid input is normalized to its trimmed string. A deterministic local backend returns the uppercase version of its input; no real model, external API, network, key or dependency. The service calls policy first, then backend; it rejects a result that is not an exact nonempty string or exceeds 300 characters with `ValueError`. A backend-raised `RuntimeError` must propagate unchanged. The service owns a per-instance nonnegative `successful_calls` counter exposed as a getter-only property, incremented once only after a valid result. A supplied backend may be shared intentionally; the service does not close or mutate it outside its interface. For this exercise the policy must be an appropriately configured cooperating object; do not claim full runtime verification of arbitrary collaborators. The service can assume the policy fulfills its normalization contract. Write a local failing backend and a local invalid-result backend with the same documented operation; no mocks that replace the service's logic.

| Acceptance ID | Scenario | Expected |
|---|---|---|
| A01 | `" hello "` | `"HELLO"`; counter becomes 1 |
| A02 | `" "`, None, 201-character input, trimmed length 101 | `ValueError`; count unchanged, backend not called |
| A03 | backend raises `RuntimeError` | same error propagated; count unchanged |
| A04 | backend returns None, empty string or string length 301 | `ValueError`; count unchanged |
| A05 | two services share one backend | service counters remain independent |
| A06 | assign `successful_calls = -1` normally | `AttributeError`; count unchanged |
| A07 | 100-character ASCII input | valid result within output bound; count incremented once |

Hint: separate input policy, inference and successful-call accounting. Use a simple local recording backend to verify invalid input does not reach it. No external resource ownership is implied. Explain how the service could later use a different provider without changing counter logic, and what must be true of the provider contract. Do not implement a formal Protocol or production model deployment; those belong to later modules. Identify at least one reason a simple function would be sufficient for an entirely stateless operation.

## 16. Knowledge assessment, independent trace and AI-assisted review

Answer before executing code or consulting AI, then verify with a minimal experiment. No complete answer key is provided.

1. Distinguish encapsulation, abstraction and information hiding using the same stock model.
2. Why is moving public mutable fields inside a class not sufficient to guarantee valid state?
3. What is the difference between `_x`, `__x` and `__init__`? Why is none an access-control policy?
4. Explain why `getattr(obj, '__x')` and `self.__x` inside a class can refer to different names.
5. What does a getter-only property enforce through normal assignment? What does it not enforce?
6. Define a precondition, postcondition and invariant for removing stock. Explain rejection nonmutation.
7. Why can an operation that raises an exception still leave invalid state behind?
8. Why does a snapshot of immutable field values avoid one kind of aliasing problem? Give a nested-mutable counterexample.
9. Draw the dependency direction between Inventory and Stock. Which component owns the quantity and which owns membership?
10. Explain why composition does not automatically provide exclusive ownership or thread safety.
11. Give an example of a pure computation for which a plain function is preferable to a class. When would this choice change?
12. How could a test suite detect shared part ownership, an oversell and a leaked reference without depending on private dictionary keys?

Independent execution trace: write from memory a minimal class `Meter` whose initializer sets `_count = 0`, getter-only property `count`, and method `increment(n)` checking positive exact integers before addition. Create objects A and B, bind alias C to A, and put A and B in a dictionary owned by a `Meters` object. The collection exposes `read(key)` by delegation and a snapshot of counts. Predict the state after A.increment(2), C.increment(3), B.increment(1), a rejected B.increment(True), changing the detached snapshot for A to 100, and attempting normal assignment to A.count. Draw the objects, all aliases and expected values. Then create a deliberate bypass by changing A._count in a fresh isolated example; distinguish that from the supported path. Run your trace, investigate any mismatch, and explain which operations preserve the invariant.

AI-assisted coding verification: complete the initial implementation and expected test results independently. Afterward you may ask AI to critique responsibility boundaries or propose edge cases. Treat generated changes as unverified. Inspect whether they expose live collaborators, replace domain checks with assertions, mutate before validation, rely on name mangling for security, create shared class-level dictionaries, introduce unnecessary inheritance, swallow failures or install unnecessary packages. Do not let AI rewrite tests to match defective code or replace the implementation under test with a mock. Compare a small diff against your independently written contract; run normal and negative cases including two known defect injections; record rejected suggestions and your reasoning. Never send secrets, proprietary records or untrusted executable commands to a coding assistant. Be able to modify and debug the solution and explain every state change without AI.

## 17. Mastery gate, evidence and downstream learning

Pass all applicable gates before advancing your own learning. A file being generated or read is not evidence that you have mastered it. This is a lesson-level gate supporting, not replacing, the module's later completion gate.

| Gate | Required evidence |
|---|---|
| GATE-01 — Admission | Independent diagnostic or documented remediation and successful retry |
| GATE-02 — Conceptual understanding | Explain three design concepts with real code, identify appropriate public and non-public interfaces, and justify function vs class |
| GATE-03 — Naming and access | Demonstrate single underscore, mangled keys, dynamic string lookup and property behavior; explain lack of security guarantees |
| GATE-04 — Invariants | Define and prove stock transition rules within scope; test invalid updates and before/after snapshots |
| GATE-05 — Ownership | Draw independent and shared references, demonstrate reference leakage, repair with a suitable interface |
| GATE-06 — Composition | Implement a two-component collaboration and trace delegation; justify responsibility boundaries and ownership |
| GATE-07 — Independent work | Complete I01–I03 and pass all listed acceptance cases using independently derived expected results |
| GATE-08 — Regression verification | Demonstrate that unchanged tests detect oversell and shared-stock defects, repair, and rerun successfully |
| GATE-09 — Defense and evidence | Reproduce independent trace, explain limits and trade-offs, document real evidence and modify design without AI |

Critical blockers include invalid-state creation through the supported API, rejected operations changing state, accidental sharing, relying on underscores as security controls, failing required tests, and inability to independently trace or explain delegation. Remediate the smallest failed concept and rerun the entire gate. Do not use time spent or a percentage of passing gates as a substitute for required evidence. If an item genuinely does not apply to your design, record why without waiving any specified acceptance case.

Minimal completion evidence: lesson ID, actual Python patch and implementation, operating system, workspace path, dependencies (none beyond standard library), commands, expected versus actual outputs, exit codes, diagrams, contract and acceptance tables, passing and failing test output, defect diff and repair, explanation of ownership and trade-offs, AI assistance used, unresolved gaps and remediation. Store only synthetic records. Use the stage progress tracker and shared completion evidence standard when available; this local record is not a replacement for them. Avoid filling evidence with the demonstration's expected output instead of your own observations.

The next scheduled lesson is `06-inheritance-and-polymorphism.md` in this same subcategory. It adds inheritance, overriding, duck typing and substitutability to the design choices introduced here. 10.07 deepens initialization chains; 10.08–11 add data models and state transitions; 10.12 reviews and refactors class designs. The scheduled `Projects/01-inventory-domain-model.md` will require more complete stock and reservation contracts, explicit identifiers, repository and service composition, and acceptance tests. The stage-level inventory management system will later add its own CLI, persistence and validation requirements. The current lesson is deliberately smaller: learn to maintain one object's valid state and compose a clear boundary before moving on.
