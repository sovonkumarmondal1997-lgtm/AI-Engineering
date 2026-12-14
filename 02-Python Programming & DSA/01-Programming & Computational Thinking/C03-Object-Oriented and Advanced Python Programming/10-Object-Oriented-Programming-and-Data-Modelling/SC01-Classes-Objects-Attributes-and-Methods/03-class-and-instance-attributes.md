# Class and Instance Attributes

| Curriculum field | Value |
|---|---|
| Discipline | `02-Python Programming & DSA/` |
| Stage | `01-Programming & Computational Thinking/` |
| Category | `C03-Object-Oriented and Advanced Python Programming/` |
| Module | `10-Object-Oriented-Programming-and-Data-Modelling/` |
| Subcategory | `SC01-Classes-Objects-Attributes-and-Methods/` |
| Lesson | 10.03 — category 03/69; module 03/18 |
| Baseline | Python 3.13; standard library only |
| Suggested study time | 2.5–3.5 hours, plus remediation |

## 1. Purpose and learning outcomes

In File 01 you learned that two instances of a class are different objects. In File 02 you learned to initialize each object with `self` and to use methods to modify its state. Now consider two inventory items. Both belong to a default category named `stock`, but each has a different SKU and its own list of tags. Where should these values live? What happens if the default category changes? Why might adding a tag to one item unexpectedly modify another item?

This lesson teaches you to reason about **state ownership**: who owns an attribute binding, who owns the referenced object, who is allowed to change it, and which other users of the object observe those changes. These decisions are central to building reliable software. In AI systems they prevent one inference request from accidentally inheriting another request's messages, metrics or intermediate results. The same reasoning protects inventory records, ingestion jobs and configuration objects.

After studying and practising, you should be able to:

- Distinguish class attributes, instance attributes, class namespaces and instance namespaces.
- Predict ordinary attribute reads, writes, deletion, fallback and shadowing for multiple instances.
- Inspect state using `vars()`, `type()`, `is`, `getattr()` and direct attribute access without mistaking inspection for validation.
- Distinguish changing a binding from mutating the object to which it refers, including augmented assignment.
- Reproduce, diagnose, repair and independently test a shared mutable-state defect.
- Choose shared configuration, per-instance state, explicit sharing or a simpler module-level function according to the requirements.
- Explain what the `ClassVar` annotation communicates and why it does not enforce a runtime rule.
- Document assumptions, contracts, failure cases and evidence; explain the design without relying on AI-generated code.

Scope: ordinary Python classes, ordinary data attributes and the functions introduced in File 02. We will name important exceptions to the simplified lookup model but not implement descriptors, properties, slots, custom attribute hooks, metaclasses or inheritance hierarchies. Those topics belong to Modules 10.05–07, 11 and 13. The project application is a small in-memory model, not production deployment or an enterprise inventory system.

## 2. Prerequisites and admission diagnostic

Review [File 01](01-classes-and-objects-from-first-principles.md) and [File 02](02-self-instance-methods-and-init-from-first-principles.md). The earlier Python Core Language and Data Types module (M02) owns lists, dictionaries, mutability and object identity (especially M02.11, 12, 15, 20 and 21). M04 owns function arguments and mutable defaults; M06 owns explicit errors and boundary validation; M09 owns testing fundamentals. M08 supplies environment setup. No knowledge of advanced static typing, decorators or inheritance is required.

Before continuing, attempt the following without executing code:

| Diagnostic task | Evidence of readiness | Remediation |
|---|---|---|
| Create two empty lists and another name referring to the first list | Identify two objects and three name bindings | M02.11, 20–21 |
| Explain `a.append(1)` versus `a = [1]` | Distinguish mutation from rebinding | M02.11, 20 |
| Write a class with `__init__(self, sku)` and two separate objects | Explain why each has its own SKU attribute | 10.01–02 |
| Write a method that rejects a nonpositive integer before changing state | Explicit validation and unchanged-state reasoning | M06.03, 07–08 |
| Design a test that compares an unaffected object to an independently chosen expected value | Detect unintended cross-instance mutation | M04.16; M09 |

If any task is difficult, revisit the owning lesson and implement a fresh small example. Earlier files being available does not establish your mastery. Advance only after you can demonstrate the prerequisite skills.

## 3. How to study and execute the examples

Use a disposable local practice folder outside the curriculum source tree. Check `python --version`; on Windows you may use `py -3.13 --version` if that is how your approved Python installation is selected. Use a supported Python 3.13 patch release. No external services, API keys, package installs, GPU or internet access are required for execution. The `typing` and `unittest` modules used below ship with Python. All data are fictional. Run in ordinary, nonoptimized mode, without `-O` or `PYTHONOPTIMIZE`, so the illustrative assertions execute. Real input validation must use explicit checks, not assertions.

Every numbered demonstration is independently runnable. Copy one Python block at a time to a temporary script named, for example, `d01.py`. Read it first; run `python d01.py` (or the equivalent selected interpreter command). Expected stdout is shown separately. D10 is a standard-library unit test script; run `python d10.py -v`. Do not combine the blocks into a single program, as they deliberately redefine classes. Do not copy shell prompts into source code. No files are written by the example programs. Keep your practice files if needed as evidence; remove only your own temporary files when done.

For each demonstration, follow this sequence: predict the output and draw the object references, type the code, execute it, compare results, change one variable, then explain the result. For errors, preserve the smallest failing example and identify the first incorrect state rather than merely suppressing the exception. Record expected and actual results separately. If you cannot execute a script in your environment, mark execution pending.

## 4. Two levels of attribute ownership

### 4.1 Fundamental vocabulary

An attribute is a named member accessed using dot notation, such as `item.sku`. A namespace is a mapping between names and objects. An instance namespace contains bindings belonging to one instance; a class namespace contains bindings belonging to the class object. A binding is a reference from a name to an object. It is not a physical copy of the object. A class attribute may refer to mutable or immutable data, or to behavior such as an ordinary function.

An instance attribute describes a particular object, for example `sku`, `quantity` or `tags`. A class attribute describes something that belongs to the class or is deliberately available as a common default, for example a common unit label or a version of a format. The values of two instance attributes can still refer to the same underlying object; per-instance bindings alone do not guarantee independent mutable values.

```python
# D01 — class-level default and per-item state
class Item:
    category = 'stock'

    def __init__(self, sku, quantity):
        self.sku = sku
        self.quantity = quantity

    def label(self):
        return f'{self.sku}:{self.category}'


a = Item('A', 2)
b = Item('B', 7)
print(Item.category, a.category, b.category)
print(vars(a))
print(vars(b))
print(a.label(), b.label())
print(type(a) is Item, a is b)
print('category' in vars(a), 'category' in vars(Item))
```

Expected stdout:

```text
stock stock stock
{'sku': 'A', 'quantity': 2}
{'sku': 'B', 'quantity': 7}
A:stock B:stock
True False
False True
```

When Python executes the class statement it creates the class namespace and the class object. `category` is assigned during class body execution. When `Item('A', 2)` runs, the initializer assigns the instance's own bindings. Repeating that call for B makes a second instance. Accessing `a.category` succeeds even though `category` is absent from `vars(a)`. Reading through an object does not imply that the object owns the binding.

```text
Class object Item
+----------------------------------+
| category ----> 'stock'           |
| label -------> function object   |
| __init__ ----> function object   |
+----------------------------------+
          ^                    ^
          | instance of        | instance of
 a ----> Item instance A   b ----> Item instance B
         sku --> 'A'               sku --> 'B'
         quantity --> 2           quantity --> 7
```

The arrows are conceptual Python references, not a CPython memory layout. The instances do not receive copies of the class namespace. Both can access the same method definition; the particular receiver determines which instance attributes the method reads. This is the receiver-binding mechanism from File 02. Try changing `a.quantity` and predict whether the labels and B's quantity will change.

### 4.2 Choosing the owner

| Requirement | Appropriate starting owner | Reason |
|---|---|---|
| SKU or on-hand quantity of an inventory item | Instance | One item can differ from another |
| Per-request message list | Instance, newly created or explicitly copied | Prevent cross-request leakage |
| Common format version | Class or module constant by convention | Shared meaning; avoid repeated configuration |
| Default category that callers may override | Class default plus instance override | Fallback behavior is a deliberate contract |
| Count of successfully initialized objects in a teaching example | Class, if explicitly shared | One aggregate count, not one counter per object |
| Configuration that differs across deployments or clients | Explicitly supplied instance configuration or collaborator | Avoid invisible global coupling |
| Pure arithmetic with no persistent state | Ordinary function | No object lifetime or ownership needed |

The uppercase naming convention (for example `SCHEMA_VERSION`) expresses an intention not to change a value; it does not make it read-only. A class-level integer or string can be rebound, even though the referenced integer or string object is immutable. Class state should be intentional, not a shortcut to avoid passing arguments.

## 5. Attribute lookup and namespaces from first principles

For ordinary data attributes of the simple classes used here, reading `a.name` follows this practical mental model:

```text
read a.name
    |
    v
Does a have its own ordinary binding for name? -- yes --> return its value
    | no
    v
Does its class (or relevant base class) supply name? -- yes --> return class value
    | no
    v
AttributeError (assuming no custom fallback)
```

This is a scoped teaching model, not the complete Python attribute algorithm. A data descriptor such as a property can take precedence over the instance namespace; a customized `__getattribute__` or `__getattr__` can change access behavior. Inherited lookup follows the method resolution order. Module 13 explains the full rules; do not generalize this diagram to all Python objects or special method syntax. Ordinary methods stored on the class bind to the instance when accessed through it. A plain data binding on an instance can shadow an ordinary method with the same name, as we will see in debugging.

### 5.1 Inspecting bindings versus accessing values

```python
# D02 — introspection and missing attributes
class Item:
    category = 'stock'

    def __init__(self, sku):
        self.sku = sku


a = Item('A')
print(vars(a) is a.__dict__)
print(vars(Item)['category'])
print('sku' in vars(Item), 'category' in vars(a))
print(getattr(a, 'category'))
print(getattr(a, 'location', 'unknown'))
try:
    print(a.location)
except AttributeError as error:
    print(type(error).__name__)
try:
    vars(Item)['category'] = 'changed'
except TypeError as error:
    print(type(error).__name__)
print(Item.category)
```

Expected stdout:

```text
True
stock
False False
stock
unknown
AttributeError
TypeError
stock
```

`vars(a)` returns the instance's dictionary in this example; `vars(Item)` exposes a read-only mapping view of the class namespace. It is not a snapshot: class changes can subsequently appear in that view. The read-only restriction concerns entries in that mapping, not the mutability of every object reachable through its values. Use `Item.category = ...` for an intentional class update, not a write into the mapping. An ordinary instance dictionary can be directly changed, but that bypasses normal design conventions and should not be the public application interface.

| Tool | What it tells you | Important limitation |
|---|---|---|
| `type(a)` | Actual runtime class | Does not inspect contents or semantic validity |
| `vars(a)` | Instance's own writable attribute dictionary, for these classes | Some objects have no `__dict__`; not a copy |
| `vars(Item)` | Class's own namespace view | Does not enumerate all inherited or dynamically computed attributes |
| `getattr(a, 'category')` | Result of ordinary attribute access | Access may execute user-defined code in more advanced classes |
| `getattr(a, 'missing', default)` | Default when lookup raises `AttributeError` | Not schema or semantic validation; may mask a defect |
| `hasattr(a, 'name')` | Whether access avoids `AttributeError` | Does not prove the binding is instance-owned; may execute code |
| `is` | Whether two references identify the same object | Not a general value comparison |
| `==` | Equality according to object behavior | Equal lists may still be distinct objects |

For debugging, inspect targeted names rather than dumping every attribute into logs. Avoid guessing from `dir()` alone: it is a useful exploratory listing, not a complete ownership audit. Never use `getattr` or `setattr` with arbitrary user-controlled attribute names on sensitive objects. Use explicit permitted fields at external boundaries.

## 6. Attribute assignment, shadowing and deletion

**Shadowing** means a binding with the same name on the instance takes precedence over an ordinary class binding when that instance is read. The class still retains its original binding. A class change affects future fallback reads, including existing instances that have not overridden that name. It does not automatically rewrite existing instance bindings.

```python
# D03 — live class default, local override and deletion
class Item:
    category = 'stock'

    def __init__(self, sku):
        self.sku = sku


a = Item('A')
b = Item('B')
print(a.category, b.category, Item.category)
a.category = 'reserved'
print(a.category, b.category, Item.category)
Item.category = 'warehouse'
print(a.category, b.category, Item.category)
c = Item('C')
print(c.category)
print(vars(a))
del a.category
print(a.category, b.category, Item.category)
print('category' in vars(a))
try:
    del b.category
except AttributeError as error:
    print(type(error).__name__)
print(Item.category)
```

Expected stdout:

```text
stock stock stock
reserved stock stock
reserved warehouse warehouse
warehouse
{'sku': 'A', 'category': 'reserved'}
warehouse warehouse warehouse
False
AttributeError
warehouse
```

Trace the important state changes:

| Step | Class binding | A's own binding | Read A | Read B |
|---|---|---|---|---|
| Initial | `stock` | absent | stock | stock |
| Assign A | `stock` | `reserved` | reserved | stock |
| Assign class | `warehouse` | `reserved` | reserved | warehouse |
| Delete A override | `warehouse` | absent | warehouse | warehouse |

```text
After a.category = 'reserved':

 Item.category ----------> 'stock'
 a.category (own) -------> 'reserved'
 b (no own category) ----> class lookup ----> 'stock'

After del a.category:

 a (no own category) ----> class lookup ----> current class value
 b (no own category) ----> class lookup ----> current class value
```

Notice that deleting `b.category` fails because B does not own it. Reading a fallback is not proof that you can delete an instance binding. In these plain classes, `del Item.category` instead removes the class binding, so subsequent unshadowed reads would fail if there is no other fallback. Do not perform such a class-wide modification in a shared library without an explicit contract.

### 6.1 Live defaults versus initialization-time snapshots

A value copied by reference into an instance during initialization is a separate binding. When that value is immutable, later rebinding of the class default does not change the instance's binding. This is different from using fallback on every read.

```python
# D04 — two policies for defaults
class LiveItem:
    category = 'stock'


class SnapshotItem:
    category = 'stock'

    def __init__(self):
        self.category = type(self).category


live = LiveItem()
snapshot = SnapshotItem()
LiveItem.category = 'archive'
SnapshotItem.category = 'archive'
print(live.category, snapshot.category, SnapshotItem().category)
print('category' in vars(live), 'category' in vars(snapshot))
```

Expected stdout:

```text
archive stock archive
False True
```

Choose live defaults only if existing objects should see later changes. For reproducibility of inference jobs, snapshotting configuration at job creation is often more appropriate. Here the string is immutable; if the class default were a mutable dictionary, `self.config = type(self).config` would still alias the dictionary. A distinct binding is not a deep copy. For this lesson, prefer explicit initialization from trusted immutable values or create new collections. Nested copy policies belong to the earlier copying lesson and Module 13.

### 6.2 Assignment inside a method

`self.quantity = value` assigns on the current receiver in our ordinary classes. `Item.quantity = value` changes the class binding instead. `quantity = value` binds a local name inside the function unless a separate scope rule applies. The class namespace is not an ordinary enclosing lexical scope for method bodies: a bare name does not automatically search class attributes. Use `self.name` when the method's result should respect the object's override, or an explicit class reference when you deliberately require the class binding. `type(self).name` selects the receiver's actual class; the behavior of inherited class state will be developed in the next lessons. Avoid substituting these forms mechanically because they express different ownership policies.

## 7. Shared mutable-state defect: the central lesson

A class-level list is created once per execution of that class statement, not once per instance. If neither instance shadows the list, both read the same object. An append changes that list; it does not assign a new attribute.

```python
# D05 — intentionally defective per-item tag design
class Item:
    tags = []

    def __init__(self, sku):
        self.sku = sku

    def add_tag(self, tag):
        self.tags.append(tag)


a = Item('A')
b = Item('B')
a.add_tag('fragile')
print(a.tags, b.tags, Item.tags)
print(a.tags is b.tags, a.tags is Item.tags)
print('tags' in vars(a), 'tags' in vars(b))
```

Expected stdout (the defect is intentional):

```text
['fragile'] ['fragile'] ['fragile']
True True
False False
```

```text
Before and after append (same list object):

 Item.tags ----------------------------+
 a.tags (fallback) --------------------+---> list L ['fragile']
 b.tags (fallback) --------------------+

 a and b are distinct instance objects, but their reads reach L.
```

The bug is not that Python merged A and B. The bug is that the design gave both objects access to a mutable collection intended to belong to only one object. The `is` expression proves identity while both references exist. Equal content alone would not prove aliasing. Imagine a request object using a shared conversation history; another client could observe data that should never cross a request boundary. This is a correctness and potentially confidentiality defect, even in a sequential program. Concurrency is not required to reproduce it.

### 7.1 Repair by initializing a new collection for each object

```python
# D06 — roadmap example: independent tags and a class default
class Item:
    category = 'stock'

    def __init__(self):
        self.tags = []


a, b = Item(), Item()
a.tags.append('fragile')
a.category = 'reserved'
assert b.tags == [] and b.category == 'stock'
assert a.tags is not b.tags
print(a.tags, b.tags)
print(a.category, b.category, Item.category)
print('tags' in vars(Item), 'tags' in vars(a), 'tags' in vars(b))
```

Expected stdout:

```text
['fragile'] []
reserved stock stock
False True True
```

```text
 Item.category --------------------> 'stock'
 a.category -----------------------> 'reserved'
 a.tags ---------------------------> list LA ['fragile']
 b.tags ---------------------------> list LB []
```

Every `[]` evaluation in the initializer produces a new list. In contrast to D05, A and B have their own `tags` bindings pointing to different lists. Compare the ownership using `vars(a)`, `vars(b)` and `vars(Item)` before and after the operation. `assert` checks demonstrate your predicted results; they are not a runtime validator for external input.

Moving a binding into `__init__` is not sufficient when the assigned object is already shared. `self.tags = Item.tags` and `self.tags = tags` (where all callers pass the same list) can both reproduce aliasing. A mutable default argument such as `def __init__(self, tags=[]): ...` is also created at function definition time and can be reused across calls. That distinct mechanism was introduced in M04.03; use a fresh list in the body or an explicit `None` default and a deliberate copy policy. A shallow copy such as `list(tags)` creates a new outer list, not new nested objects. Avoid guessing whether a copy is sufficient: state what should be shared and what should be isolated.

## 8. Rebinding, mutation and augmented assignment

A common debugging mistake is to assume every operation containing `self.name` assigns an attribute. `self.tags.append('x')` performs a method call on the referenced list. `self.tags = ['x']` creates an instance binding to a new list. `self.tags += ['x']` can do both: for ordinary lists, it extends the existing list and assigns the returned list back to the instance attribute. For an integer, `+=` produces an integer result and binds that result instead of modifying an integer object.

```python
# D07 — compare four operations using fresh classes
class Item:
    tags = []
    count = 0


a, b = Item(), Item()
a.count += 1
print(a.count, b.count, Item.count)
a.tags += ['x']
print(a.tags, b.tags, Item.tags)
print('tags' in vars(a), a.tags is Item.tags)
a.tags = a.tags + ['y']
print(a.tags, b.tags, Item.tags)
print(a.tags is Item.tags)
b.tags = ['z']
print(a.tags, b.tags, Item.tags)
```

Expected stdout:

```text
1 0 0
['x'] ['x'] ['x']
True True
['x', 'y'] ['x'] ['x']
False
['x', 'y'] ['z'] ['x']
```

| Operation | Reads | Mutates old list? | Writes binding? |
|---|---|---|---|
| `a.tags.append('x')` | Existing list | Yes | No |
| `a.tags += ['x']` | Existing list | Yes, for built-in list | Yes, to A |
| `a.tags = a.tags + ['x']` | Existing list | No, for built-in list | Yes, to A |
| `a.tags = ['x']` | No prior value needed | No | Yes, to A |
| `a.count += 1` | Integer value | Not an integer mutation | Yes, to A |

The first `+=` on the list in D07 mutates the class list before creating an instance binding that still points to that same list. Finding `tags` in `vars(a)` therefore does not establish independent storage of the referenced list. The addition version creates a new outer list; nested values would still be shared unless copied explicitly. This behavior is specific to the built-in types shown. Other types may implement augmented assignment differently; numeric and in-place protocols belong to M13.05.

Prediction exercise: if you delete `a.tags` after the last line, which list will A read? Draw the references before running the variation; explain why B's override still survives.

## 9. Intentional shared state and ClassVar awareness

Shared state is not inherently incorrect. A class may deliberately store a default format name, a small registry, or an aggregate counter. The engineering obligation is to specify ownership, lifetime, reset behavior and who may mutate it. A registry can keep references to objects longer than expected, and its size may grow without a bound. Prefer a small explicitly owned collaborator when sharing must be controlled between groups of instances. Concurrency and process-wide versus distributed state require separate design, later in M19 and system-design disciplines.

```python
# D08 — explicit class-wide successful-initialization counter
from typing import ClassVar


class Job:
    created: ClassVar[int] = 0

    def __init__(self, job_id):
        if not isinstance(job_id, str):
            raise TypeError('job_id must be text')
        if not job_id.strip():
            raise ValueError('job_id must not be blank')
        self.job_id = job_id.strip()
        Job.created += 1


a = Job('J1')
b = Job('J2')
try:
    Job(' ')
except ValueError as error:
    print(type(error).__name__)
print(Job.created, a.created, b.created)
print('created' in vars(a))
# Deliberate bad practice: runtime still permits a local shadow.
a.created = 99
print(Job.created, a.created, b.created)
```

Expected stdout:

```text
ValueError
2 2 2
False
2 99 2
```

`ClassVar[int]` says to a static-analysis tool that `created` is intended as a class variable of integer type rather than an instance field. The annotation is a preview only. The runtime does not prohibit the final assignment to `a.created`; a compatible type checker can flag it. We do not require a type checker until Module 11. `ClassVar` has been part of the standard library typing module since Python 3.5.3. The example does not demonstrate a checker result. `Job.created += 1` updates the class, unlike `self.created += 1` in these plain classes. The increment occurs after validating the job ID, so the rejected blank ID does not increment it.

This counter counts successful ordinary initializer calls during this class object's lifetime in the example, not live objects, unique jobs, active requests or reliable infrastructure metrics. Calling an initializer again could increment it again; it is not an object-construction hook that guarantees exactly-once counting. A new process has separate state; a restart loses the count. Concurrent increments need an explicit synchronization and aggregation policy. Do not use this pattern to implement billing, quotas, security limits or distributed telemetry. A module constant or explicit metrics component may be simpler and more testable than class state. Never put per-user credentials, message histories or unbounded caches in class attributes merely for convenience.

## 10. A small domain model with explicit ownership and contracts

Requirements for the guided example: an item has a stable nonempty synthetic SKU by convention, a category default of `stock`, and its own tag list. The `add_tag` method accepts nonblank text, strips surrounding whitespace, rejects duplicate normalized tags by returning `False`, and returns `True` for a newly added tag. Case is significant. Only supported calls are considered; external writes can bypass the rules. We intentionally retain public attributes at this stage, because stronger encapsulation is File 05's subject.

| Contract | Rule |
|---|---|
| Input SKU | String, nonblank after stripping; wrong type → `TypeError`, blank → `ValueError` |
| Initial state | Own SKU, fresh empty list; class fallback for category |
| Input tag | String, nonblank after stripping; wrong type → `TypeError`, blank → `ValueError` |
| Success | One new normalized tag, insertion order retained; return `True` |
| Duplicate | No mutation; return `False` |
| Rejection | Error before mutation; existing tags unchanged |
| Isolation | Distinct items have distinct lists under supported operations |
| Category override | Ordinary instance assignment shadows class default; no category validation in this example |

```python
# D09 — guided inventory tag model
class Item:
    category = 'stock'

    def __init__(self, sku):
        if not isinstance(sku, str):
            raise TypeError('sku must be text')
        sku = sku.strip()
        if not sku:
            raise ValueError('sku must not be blank')
        self.sku = sku
        self.tags = []

    def add_tag(self, tag):
        if not isinstance(tag, str):
            raise TypeError('tag must be text')
        tag = tag.strip()
        if not tag:
            raise ValueError('tag must not be blank')
        if tag in self.tags:
            return False
        self.tags.append(tag)
        return True


a, b = Item(' A '), Item('B')
print(a.sku, b.sku)
print(a.add_tag(' fragile '), a.add_tag('fragile'))
try:
    a.add_tag(' ')
except ValueError as error:
    print(type(error).__name__)
a.category = 'reserved'
print(a.tags, b.tags)
print(a.category, b.category, Item.category)
```

Expected stdout:

```text
A B
True False
ValueError
['fragile'] []
reserved stock stock
```

Trace the `add_tag` call as a sequence of precondition checks, normalization, membership test and mutation. On a duplicate, the early return occurs before append. A wrong type is rejected before calling `.strip()`, preventing a confusing `AttributeError`. Blank values are errors, not valid empty tags. The resulting invariant is unique, nonempty, stripped string tags within each item as long as the supported API is used. A public `item.tags.append(...)` can violate it; a class is not a security boundary. No claim of thread safety or arbitrary untrusted-input robustness is made.

### 10.1 Complexity and resource reasoning

Let n be the number of tags already on one item and m the length of the new tag. Stripping a string takes time proportional to the part inspected and the result copied, bounded by O(m) with ordinary strings. Checking membership in a list examines up to n elements; with bounded string lengths this is O(n), and if string comparisons may examine up to L characters, a conservative bound is O(nL) plus normalization. Appending to a CPython list has amortized constant time under the usual dynamic-array model; an individual append can require allocation and copying of references. No blanket language-level timing guarantee is asserted. For N objects with K total tag entries, the intended state requires O(N + K) references and associated object overhead, plus the storage of referenced strings. A class binding for an immutable default does not eliminate instance allocation. Exact bytes, implementation caches and performance measurements are not part of this lesson. A dictionary or set might be better for large membership-heavy workloads, but changes ordering, storage and requirements; use M05/DSA to justify that choice rather than optimize speculatively.

The unsafe shared list might appear to reduce allocation, but it changes the required behavior. Correctness and isolation come first. No benchmark has been performed here. Keep exercises small (at most tens of records/tags, short synthetic strings); a real externally facing service must additionally bound input sizes and state growth, manage authorization and avoid exposing sensitive logs.

## 11. Verify the design with behavioral tests

A test that only checks A's tag list cannot detect leakage into B. A good test states both the intended change and what must remain unchanged. It should not compute the expected result using the very implementation under test. The following standalone script includes the same Item implementation as D09 and a test suite. `unittest.TestCase` is standard-library test scaffolding; you do not need to understand inheritance yet. `assertRaises` verifies an expected exception; it does not validate application input on its own.

```python
# D10 — regression suite for the guided model
import unittest


class Item:
    category = 'stock'

    def __init__(self, sku):
        if not isinstance(sku, str):
            raise TypeError('sku must be text')
        sku = sku.strip()
        if not sku:
            raise ValueError('sku must not be blank')
        self.sku = sku
        self.tags = []

    def add_tag(self, tag):
        if not isinstance(tag, str):
            raise TypeError('tag must be text')
        tag = tag.strip()
        if not tag:
            raise ValueError('tag must not be blank')
        if tag in self.tags:
            return False
        self.tags.append(tag)
        return True


class ItemTests(unittest.TestCase):
    def test_independent_tags(self):
        a, b = Item('A'), Item('B')
        self.assertIsNot(a.tags, b.tags)
        self.assertTrue(a.add_tag('fragile'))
        self.assertEqual(a.tags, ['fragile'])
        self.assertEqual(b.tags, [])

    def test_late_instance_empty(self):
        a = Item('A')
        a.add_tag('fragile')
        self.assertEqual(Item('B').tags, [])

    def test_duplicate_no_mutation(self):
        a = Item('A')
        self.assertTrue(a.add_tag('x'))
        self.assertFalse(a.add_tag(' x '))
        self.assertEqual(a.tags, ['x'])

    def test_invalid_tag_no_mutation(self):
        a, b = Item('A'), Item('B')
        a.add_tag('ok')
        for bad, error in [(' ', ValueError), (None, TypeError), (True, TypeError)]:
            with self.subTest(bad=bad):
                with self.assertRaises(error):
                    a.add_tag(bad)
                self.assertEqual(a.tags, ['ok'])
                self.assertEqual(b.tags, [])

    def test_invalid_sku(self):
        for bad, error in [('', ValueError), ('  ', ValueError), (3, TypeError)]:
            with self.subTest(bad=bad):
                with self.assertRaises(error):
                    Item(bad)
        self.assertEqual(Item(' A ').sku, 'A')

    def test_shadow_and_delete(self):
        a, b = Item('A'), Item('B')
        a.category = 'reserved'
        self.assertEqual((a.category, b.category, Item.category),
                         ('reserved', 'stock', 'stock'))
        del a.category
        self.assertEqual(a.category, 'stock')
        self.assertNotIn('category', vars(a))

    def test_live_default_and_override(self):
        a, b = Item('A'), Item('B')
        a.category = 'reserved'
        old_category = Item.category
        self.addCleanup(setattr, Item, 'category', old_category)
        Item.category = 'archive'
        self.assertEqual((a.category, b.category, Item('C').category),
                         ('reserved', 'archive', 'archive'))

    def test_case_and_order(self):
        a = Item('A')
        a.add_tag('x')
        a.add_tag('X')
        self.assertEqual(a.tags, ['x', 'X'])


if __name__ == '__main__':
    unittest.main()
```

Expected result: eight tests pass (`OK`); elapsed time and verbose formatting may vary. The test that changes the class attribute registers a cleanup first so a failure does not leave the class default changed for subsequent tests. This is a bounded single-process example, not safe concurrent mutation. Run the complete suite twice in separate processes. Check that each run remains independent. Distinguish observable behavior tests from the intentionally structural check that `category` is not stored on A after deleting its override.

### 11.1 Deliberate defect checks (guided)

Make a disposable copy of D10. Change only the initializer and class body so `tags = []` is defined at class level and the initializer no longer creates its own list. Predict which tests must fail, then run. Restore the original code; run again. In another copy replace the duplicate check's `return False` with logic that appends the duplicate and returns `True`. Predict the regression and run. Restore it and rerun the whole suite. Do not weaken assertions, remove tests, swallow errors, or adjust the expected results to make a faulty implementation pass. Record the failing test names, observed behavior and recovery. No production code is involved.

## 12. Systematic debugging and design review

When a report says that object B changed after an operation on A, ask: are A and B the same object? Do they have their own binding? Do those bindings reference the same mutable value? Was the operation an attribute write or a mutation? Is a fallback or override involved? These questions narrow the search before editing code.

| Symptom | Likely cause in this lesson | Investigate and repair |
|---|---|---|
| B sees A's new tag | Shared class list or aliased input | Check `a is b`, `a.tags is b.tags`, namespaces; initialize fresh state or copy deliberately |
| Counter on class never increments | `self.count += 1` shadows integer default | Identify intended owner; update explicit class binding only for a shared counter |
| Changing a class default seems ineffective | Instance already has an override or snapshot | Inspect `vars(a)`; document policy; remove override only if intended |
| `del a.category` raises `AttributeError` | Only class fallback exists | Inspect own namespace before deleting; don't delete class state as a workaround |
| `a.quanity` exists but `a.quantity` is stale | Misspelled dynamic attribute assignment | Compare expected field names; correct source; add behavioral tests |
| Calling `a.label()` raises `TypeError` | Ordinary method name shadowed with noncallable instance data | Inspect `vars(a)` and class binding; remove accidental name conflict |
| `NameError` in method for bare class attribute name | Mistaken assumption that class body is lexical enclosing scope | Use `self.name` or explicit class reference according to desired contract |
| Test passes alone but fails after another test | Shared state modified without restoration | Reproduce order; isolate fixtures and restore class state in cleanup |
| Static tooling complains but runtime works | Class variable intent violated, or annotation issue | Read diagnostic; fix contract; revisit M11 rather than suppressing it |

Example of a method-name collision: given D01, assigning `a.label = 'wrong'` hides the class's ordinary method for A; the next `a.label()` attempts to call a string. B is unaffected. Do not treat this as a binding bug or use blanket exception handling. Python permits such writes in our plain classes. Protect important invariants through a narrower interface and appropriate tests; advanced lookup and managed attributes come later. Avoid arbitrary attribute writes from untrusted dictionaries or user input. For example, `for key, value in payload.items(): setattr(item, key, value)` could overwrite methods or internal state. Explicitly parse allowed fields and reject unknowns. `hasattr()` alone is not authorization.

Design review checklist: determine owner for every field, distinguish reference identity from value equality, prefer predictable default policies, check mutable values and nested aliases, define allowed mutation operations, test at least two instances and a new late-created instance, document class-wide side effects, avoid hidden global dependencies, use synthetic diagnostics, and preserve behavioral contracts during refactoring.

## 13. Real engineering applications and architecture trade-offs

The following scenarios are teaching models, not claims about any particular commercial system.

| Domain | Per-instance state | Possible shared state | Key engineering decision |
|---|---|---|---|
| Backend | Request parameters and response buffer | Immutable protocol/version constant | Never reuse a request's mutable data for the next request |
| Data engineering | Batch ID, rejected row IDs | Format identifier | Isolate batches; bound error collection and avoid logging private records |
| DevOps/SRE | Probe attempt, local result | Default timeout policy | Make override and snapshot semantics explicit; avoid class counters as authoritative metrics |
| ML/MLOps | Training run ID, metrics history | Common model format name | Snapshot experiment configuration; do not silently share run metrics |
| Generative AI | Request-specific prompt/messages and token totals | Model-name default or explicitly owned provider client | Do not leak conversation history; verify client lifecycle and thread-safety separately |
| Agent engineering | Task state, tool observations, execution history | Immutable capability labels | Keep independent task state and use explicit permission checks |
| AI infrastructure | Inference request metadata | Shared loaded model managed by a component | Avoid copying model weights per request without reason; sharing heavyweight resources requires lifecycle, synchronization and memory policy |

A shared model client is not automatically unsafe, but it should be supplied through a deliberate dependency and used according to its documented contract. A shared list of request messages is usually wrong because it breaks ownership and isolation. A class attribute is not a process-external store, transaction manager, access-control system or concurrency primitive. Per-instance isolation is not tenant isolation if references are still shared or requests can access other objects. In later modules you will add typed interfaces, composition, resource ownership, concurrency controls and service-level protections.

## 14. Guided practical coding exercises

Common environment and safety for G01–G03 and I01–I03: Python 3.13, ordinary mode, local disposable scripts, standard library only, fictional identifiers, at most 10 objects and 20 short tags/observations per exercise. No external inputs, networking, credentials or persistent writes. Record Python version, commands, predictions, actual outputs, tests and changes. Keep tests independent of implementation and restore class mutations. No type checker is required; `ClassVar` is optional awareness only. Clean up your own scripts or retain them as evidence; never delete curriculum files. Each activity builds on the corresponding demonstration and prerequisites in §2.

### G01 — Live default and local override (beginner, 20 minutes)

Purpose: trace attribute ownership and fallback from D01–D04. Create a `WarehouseItem` class with a shared default category `stock`, and initialize `sku` independently. For this controlled exercise accept only the two supplied valid identifiers A and B; no external validation is needed. Create A and B, record both namespaces and the class default. Set A's category to `reserved`; change the class default to `archive`; create C; delete A's local override. Output tuples of category values after each step. Derive expected values before execution. Draw the object relationships and compare `vars` results. Test an attempted deletion of B's absent local override and verify an `AttributeError` and unchanged class default. Restore the class default in the script after the experiment. Hint 1: read the class binding when the own binding is absent. Hint 2: use a class assignment only for a live default change. Hint 3: check membership in `vars(a)` rather than relying on `hasattr`.

Acceptance: trace shows A/B initially stock, then reserved/stock, then reserved/archive, C archive, and A archive after deletion; B deletion is rejected. Deliver a script, trace table, two assertions covering unaffected B and class state and a short explanation of why class changes are visible through fallback. Complexity: fixed-size state; no measured cost claims.

### G02 — Diagnose tag leakage (beginner–intermediate, 25 minutes)

Purpose: reproduce the D05 defect and repair with D06's ownership policy. Start with a class-level empty list, two SKUs and an `add_tag` method that appends a trusted test string. Capture the initial identity of the lists, add `fragile` to A, inspect A and B, and draw the common list. Write a test that expects B to remain empty; confirm failure. Change the design to create a fresh list in each initializer. Run the same test; confirm success. Create C after changing A to detect inherited stale data. Extend the exercise to an externally supplied list: first demonstrate aliasing by assigning the same list to two objects, then compare a shallow outer-list copy with independent empty-list initialization. Use only flat strings so the copy boundary is clear. Hint 1: two different objects may share one list. Hint 2: examine where `[]` is evaluated. Hint 3: compare `is` and `==` separately.

Acceptance: failing case is reproduced and recorded before repair; after repair A has `['fragile']`, B and C have `[]`, and A's list is not B's. Explain why assigning an external mutable reference is not equivalent to creating a fresh list. Deliver a before/after diff, identity diagram and regression test. Complexity: outer-list copying O(k) references for k flat entries; no nested copy requirement.

### G03 — Intentional counter and regression verification (intermediate, 25 minutes)

Purpose: demonstrate shared state with a clear policy using D08 and D10. Build a local `Job` with a class counter starting at zero; validate ID strings and increment only after valid initialization. Create two valid jobs, reject a blank ID and a non-string, and record the count after each. Deliberately change the implementation to increment an instance attribute, run a test expecting a class count of two, diagnose and repair. Include a test that fresh jobs have independent IDs. Reset the counter between trials using a fresh class/process. Do not claim the counter tracks live jobs or is thread-safe. Hints: distinguish `Job.created` from `self.created`; the initial zero is immutable; `ClassVar` is not a runtime guard.

Acceptance: two successful calls give count 2, invalid calls leave it 2, no instance stores an unintended counter in the repaired implementation. Document lifetime and synchronization limitations and one alternative owner. Deliver tests, a small counter contract and failing/passing evidence. Complexity: fixed number of increments with bounded IDs; arbitrary-size integer cost not measured.

## 15. Independent coding exercises and integrated problem

Attempt these without AI assistance or complete solutions. The common setup, scope and safety rules in §14 apply. Use graduated hints only after making your own prediction and attempt. Solutions are intentionally not supplied. Compare behavior to the acceptance criteria, not to an exact implementation.

### I01 — Ingestion job defaults (intermediate)

**Problem:** Build a class `IngestionJob` with class default `source_format = 'csv'`, a nonblank stripped string `job_id`, and per-job list of error codes. `add_error(code)` accepts nonblank stripped strings, returns no meaningful value and appends even repeated codes. Reject non-string IDs/codes with `TypeError`, blanks with `ValueError`. Allow ordinary instance assignment for source-format overrides in this teaching model; use only `csv`, `json` and `jsonl` in trials. The class default is live for jobs without an override. No file ingestion is performed.

**Tasks and tests:** create J1 and J2; add `MISSING_ID` twice to J1; override J2 to `json`; set class default `jsonl`; create J3; delete J2's override. Expect J1's two codes, J2/J3 empty; J1/J3 read `jsonl`, J2 initially reads `json` and then `jsonl` after deletion. Reject blank/error types without changing existing state. Test identity independence and restore the class default even on failure. Model the references before coding. Complexity: append-only list storage grows with number of observations; keep it bounded in the exercise. Hints: (1) distinguish default owner and error owner, (2) validate before append, (3) include a late-created job test. Deliver script, at least five independent tests, state trace and an explanation of why a class attribute for errors is wrong. Acceptance: all specified outputs, error contracts and isolation checks hold; explain the chosen live default policy.

### I02 — Configuration snapshot versus live fallback (intermediate)

**Problem:** Implement `RunConfig` with class default `batch_size = 8`. A newly created object accepts a positive exact integer override or `None` meaning capture the current class default. Exclude `bool`; reject wrong types with `TypeError` and nonpositive integers with `ValueError`. Keep per-instance `batch_size` and `notes` (initially empty). Expose a method to append a validated nonblank string note; invalid calls must not mutate. Use explicit class updates only in the exercise, with valid positive integers. Class defaults are not automatically validated by Python; construction should validate the effective value too. Capture immutable integers rather than sharing a mutable configuration dictionary.

**Tasks and tests:** R1 at default 8, R2 with override 4; update default to 16, then construct R3. Expect 8, 4, 16 respectively. Add note to R1 only. Test zero, negative, `True`, string, blank note, valid default and deliberately invalid class default (restore it). State why a live fallback would be wrong for reproducible runs. Hints: (1) decide effective value first, (2) validate it before assignment, (3) ensure every valid instance has its own `batch_size` and list. Deliver implementation, contract, at least six tests and a trace. Acceptance: all scenarios pass, invalid inputs reject explicitly and notes do not leak. Complexity: fixed configuration fields and per-run note storage; no model training or external resources.

### I03 — Inventory domain model ownership review (advanced within this lesson)

**Problem:** A warehouse needs an in-memory `StockRecord` with normalized nonempty SKU, nonnegative exact-integer quantity (exclude bool), immutable default unit label `units`, and per-instance history of accepted quantity adjustments. A method `adjust(delta)` accepts a nonzero exact integer and changes quantity by that delta only if the result is nonnegative; append the accepted delta to history and return the new quantity. Wrong type → `TypeError`; zero or oversell → `ValueError`. No database, reservations, inheritance, properties, dataclasses or concurrency. Keep methods small and use explicit validation before mutation. Assume ordinary public attributes remain unmodified outside the supported interface; document that limitation.

**Acceptance scenarios:** A starts at 5, B at 1. Adjust A by -2 → 3, then +4 → 7; A's history `[-2, 4]`, B's quantity 1 and history `[]`. Reject -8, 0, `True`, 1.5 and verify both quantity and history unchanged. Deplete B exactly to zero (valid), reject another -1; create C with zero and empty history. Override A's unit label for a controlled read experiment; ensure B and C use default `units`. Invalid initial quantities and SKUs must reject. Test identity independence. No complete solution or fixture implementation is provided.

**Engineering work:** draw class and object references, specify input/output contracts, implement in a disposable script, write at least eight tests derived from the requirements, introduce an ownership defect deliberately and show a test catches it. Consider how history grows and why a bounded retention policy would be needed in a long-running service. Provide one paragraph comparing an ordinary dictionary plus functions with the class design. Hints: (1) identify per-record fields, (2) compute candidate quantity before mutation, (3) test A, B and C together. Deliver code, tests, test output, a small review note, and an independent verbal defense. Acceptance: every listed contract holds and the deliberate defect is detected; no extra framework or infrastructure. This prepares you for the Module 10 inventory domain model project without replacing that project.

## 16. Knowledge assessment and AI-assisted coding verification

Answer these questions first on paper, then verify with a minimal experiment if needed. Do not use AI to solve them before making your own attempt.

1. Can an instance read a value absent from `vars(instance)`? Explain the ordinary class case.
2. Why does changing `Item.category` affect one existing object but not another with an override?
3. What is the difference between `vars(Item)` and `vars(a)`? What does a read-only view protect and what does it not protect?
4. Why can two distinct instances have `a.tags is b.tags` true?
5. Why is `self.tags = []` different from `self.tags = Item.tags`?
6. Compare `a.tags.append('x')`, `a.tags += ['x']` and `a.tags = a.tags + ['x']` for a class-level list.
7. Why does `self.count += 1` on an integer class default not update the class counter in this lesson's simple class?
8. When does a class-level default make more sense than a required instance argument? Give a counterexample involving job reproducibility.
9. Why is `ClassVar` neither runtime validation nor immutability?
10. Why can `del a.category` fail even when `a.category` can be read?
11. Give two exceptions to the simplified attribute lookup diagram and name the later module that studies them.
12. Explain how to prove that a test detects cross-instance leakage, rather than only verifying A's output.

Independent tracing challenge: without running code, trace a class `Trial` with class attributes `count = 1` and `tags = []`. Create A and B; append `x` through A, increment A's count using `+=`, assign B a new list containing `y`, then change the class count to 9 and delete A's count override. For each operation record A/B/class values, own namespace memberships and identity relationships. Then implement it from memory and compare the trace. If a prediction fails, identify the mistaken binding or mutation rule. Do not use this as production code; the deliberately shared list is a teaching counterexample.

### AI-assisted verification rules

After completing an independent attempt, AI may review your design or suggest a smaller reproduction. Demand an explanation of every proposed change. Reject claims that per-instance assignments necessarily make values independent, that a class-level mutable list saves memory safely, or that a type hint prevents assignment. Review the diff; do not run commands or install packages supplied by untrusted text. Keep expected test values independent of AI's implementation. Introduce a deliberate defect and verify that tests fail; restore and rerun. Do not accept removed tests, broad exception swallowing, or claims of successful execution without evidence. Do not upload confidential records or credentials. Be able to reproduce the solution and explain each field's owner without AI.

## 17. Mastery gate, evidence and next lesson

Use this lesson-level gate before advancing. It supports the Module 10 completion gate; it does not replace it or certify the whole category.

| Gate | Required evidence |
|---|---|
| GATE-01 — Prerequisites | Diagnostic tasks completed independently or remediation documented |
| GATE-02 — Terminology | Explain class/instance bindings, state and identity accurately |
| GATE-03 — Lookup | Correct independent trace with fallback, shadowing, class update and deletion; state scope limits |
| GATE-04 — Mutable state | Demonstrate defect and correction with A/B plus late-created C; use identity and value tests |
| GATE-05 — Augmented assignment | Predict integer and list cases and explain mutation versus rebinding |
| GATE-06 — Design choice | Justify shared counter/default versus per-instance state; explain ClassVar limitation |
| GATE-07 — Independent implementation | All required I01–I03 scenarios pass using your own code and independently derived expectations |
| GATE-08 — Testing and debugging | One or more deliberate defects detected, repaired, and full suite rerun |
| GATE-09 — Evidence and defense | Record actual runtime, tests, limitations and explain without AI |

Pass all applicable gates; an unresolved isolation defect, unverified mandatory test or inability to explain ownership blocks mastery. If blocked, revisit the smallest relevant section, repair the model and retest. Suggested time is not a pass criterion. Use the stage progress tracker and completion evidence standard when available. A possible evidence record (fill with actual values, not assumed successes): lesson ID; date; interpreter/version; commands; synthetic inputs; expected output; observed output and exit code; test count and failures; reference diagram; mutation and repair; design justification; AI assistance used; remaining gaps; next remediation. Do not mark a prediction or a generated file as executed learner evidence.

The next lesson is `04-classmethod-staticmethod-and-alternative-constructors.md`. It extends your understanding of class and instance state by selecting which receiver a method should use. After this, you will learn encapsulation and composition (10.05), inheritance (10.06–07), data models and safe defaults (10.08–10), and legal state transitions (10.11). The advanced rules for descriptor precedence, object layout and lifecycle belong to Module 13. Full typing and static verification, including `ClassVar`, belong to Module 11. Use your ownership reasoning in the later inventory project, AI request models and DSA structures; do not introduce unnecessary classes for pure calculations.
