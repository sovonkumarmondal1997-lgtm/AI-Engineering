# weakref, contextvars and copy

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C02-Practical Python and Data Processing/`  
**Module:** `14-Standard-Library-Toolkit/`  
**Subcategory:** `SC07-Object-Copying-Context-and-Resource-Composition/`  
**File:** `16-weakref-contextvars-and-copy.md`  
**Teaching baseline:** Python 3.13; standard library only.  
**Suggested study time:** 4–6 hours plus independent work and remediation.

## 1. Purpose, prerequisites and learning outcomes

Imagine a dataset-processing service with a reusable configuration, several independently executing jobs and a registry of active dataset objects. Job A changes its list of features. Job B suddenly sees those changes. A diagnostic message from Job B displays Job A's request identifier. A completed dataset stays in memory because an ordinary dictionary still refers to it. These bugs appear to belong to different areas, but all three require you to reason about **who owns an object, who can observe its state, and how long its state is retained**.

Three Python modules address different parts of the problem. `copy` helps create independent state where sharing is undesirable; `weakref` enables non-owning observation of objects; `contextvars` manages bindings associated with the current execution context. None replaces the others. None automatically supplies a secure isolation boundary, reliable resource closure, or a distributed state store.

This lesson follows the roadmap's dependency on Modules 10/13 (object model, mutability and ownership) and Module 12 (iterators, context managers and advanced language features). The curriculum sequence can expose a learner to these utilities before completing those deeper modules; the essential object and context concepts are bridged here. Revisit the asynchronous example in Module 19. Use Module 06 for exception handling and deterministic cleanup, 14.03 for caches, 14.14 for configuration snapshots, and 14.05 for measurement. The next lesson, 14.18, covers composition of multiple resource lifetimes; this lesson does not reimplement an `ExitStack` or teach advanced garbage-collector internals, descriptors, concurrency or distributed caching.

### Prerequisite diagnostic

Before proceeding, predict the results of these seven questions. Record an explanation as well as the answer.

1. After `a = [1]; b = a; b.append(2)`, what is `a`? Why?
2. Does assigning `a = []` now empty `b`? What changed?
3. Can a tuple contain a list that changes? Is the tuple itself mutable?
4. What does `finally` do when a function raises an exception?
5. Why does a dictionary containing an object normally keep that object reachable?
6. Is a context manager the same thing as an asynchronous task's context?
7. Why is `assert` not appropriate for validating data from an untrusted source?

Readiness checks: the first list becomes `[1, 2]`; rebinding `a` does not mutate the previous list; tuple references cannot be replaced but a contained list can mutate; `finally` runs when control leaves the corresponding `try` under ordinary Python exception handling; a dictionary normally holds strong references; context managers and execution contexts solve different problems; assertions may be removed by optimized execution. If you cannot explain any answer, reconstruct it with a tiny example before attempting the guided lab.

### Objectives and evidence

By the end you should independently:

| Objective | Evidence required |
|---|---|
| Distinguish identity, equality, assignment and mutation | Draw an object graph and predict three aliasing operations. |
| Select a shallow copy, deep copy or explicit reconstruction | Verify nested identity and independence, including cyclic/shared references. |
| Explain strong and weak references | Demonstrate a live weak reference, then observe its collection without requiring exact collection timing. |
| Use `WeakValueDictionary` responsibly | Show that an owner keeps a registry entry alive and that a registry lookup is allowed to miss. |
| Use `ContextVar` and tokens | Restore a previous binding on normal and exceptional exit, including nested scopes. |
| Distinguish binding isolation from object isolation | Demonstrate why a copied context can still share a mutable object. |
| Integrate all three utilities into a bounded workflow | Pass real object-lifecycle, data-integrity and context-restoration tests. |
| Defend design trade-offs | Explain why a weak registry cannot guarantee a durable cache or close an OS resource. |

### Environment and safety

Use an authorized private scratch directory, Python 3.13, and synthetic data. Check your interpreter with `python --version` (`py -3.13 --version` is an alternative on Windows where the launcher is installed). The examples need no installation, credentials, database, network, or administrator privileges. Copy each numbered demonstration into its own scratch script. Avoid filenames `copy.py`, `weakref.py`, `contextvars.py`, `gc.py`, `asyncio.py`, `dataclasses.py` and `unittest.py` because they may shadow library imports. Keep all scratch code, generated evidence and project experiments outside the canonical curriculum tree. Use the same interpreter for all commands.

Never experiment on live service state. Do not pass arbitrary object instances obtained from an untrusted plugin into a generic deep-copy operation; their custom hooks can execute Python code. Do not log real tokens, secret configuration, process memory contents or sensitive request payloads. The GC demonstration is small and local; do not disable collection or force repeated collections in production to simulate cleanup. File-handle examples use only a temporary file. If an environment does not support the example, record the limitation rather than changing global permissions or bypassing restrictions.

## 2. Object references and ownership: the mental model

A Python name is a binding to an object, not an isolated storage container holding an automatic clone of a value. A list element or dictionary value can hold a reference too. Think of every object as a node and every ordinary reference as an edge in a graph. An object has a type, identity and value. `is` tests whether two references identify the same object; `==` tests equality as defined by the relevant type. Equality is not proof of independence. Conversely, two separate objects may currently have identical contents.

```text
before copying:
  source ----> outer list ----> inner list [1]
  alias -----/

after a shallow copy:
  source ----> outer list A ---+
                               +--> inner list [1]
  shallow ---> outer list B ---+

after a deep copy of source:
  deep ------> outer list C ------> new inner list [1]
```

Assignment creates an additional binding. Rebinding removes one edge and creates another. Mutation modifies the target node in place, so every alias can observe it. A shallow copy creates a new outer container but reuses its immediate child references. A deep copy recursively copies supported descendants and tracks objects already visited. It is not a promise that every identity changes.

### Demonstration 1 — identity, equality and rebinding

```python
source = [1, 2]
alias = source
separate = [1, 2]
print(source is alias, source is separate, source == separate)
alias.append(3)
print(source, separate)
alias = [99]
print(source, alias)
```

Expected output:

```text
True False True
[1, 2, 3] [1, 2]
[1, 2, 3] [99]
```

**Trace:** `source` and `alias` first identify a single mutable object. Append modifies it, not the name. Rebinding `alias` later does not undo append. Do not compare `id()` values from different lifetimes: an identifier may be reused after the old object is gone. CPython commonly represents identity using an address, but the language-level guarantee is identity for the lifetime of that object.

A *strong reference* is one that contributes to keeping an object reachable, for example a local variable, dictionary entry, instance attribute, closure, or a list slot. A *weak reference* does not provide this ownership. A reference is not a resource-ownership contract by itself: deciding who must close a file or client is still an architectural responsibility. Many Python objects represent external resources with lifetimes that are not identical to the lifetime of the wrapper object.

CPython normally combines reference counting with detection of unreachable reference cycles. Another Python implementation may collect differently. `del name` removes a binding, not necessarily the referenced object. Deleting one of several names cannot force destruction. Even unreachable objects can survive until collection; the memory allocator may keep freed memory for later allocations. RSS need not fall after deletion. Do not use `sys.getrefcount()` as a portable ownership check: the call itself introduces a temporary reference, and implementation details vary.

## 3. Shallow and deep copying

Use copying to establish an explicit state contract. If a function returns a reference to an internal mutable list, its callers can accidentally modify the owner's state. A new list of immutable integers can be sufficient isolation. A dictionary of lists requires a decision about the lists too. A shallow copy is appropriate when child objects should remain shared or are immutable; a deep copy is appropriate for a bounded, supported object graph whose mutable descendants must be independently modifiable. If only a few fields are needed, construct a new data model rather than recursively duplicating everything.

| Operation | Interface | Result and limits |
|---|---|---|
| Assignment | `other = obj` | Same object; no copy. |
| Container copy | `list.copy()`, `dict.copy()`, `set.copy()` | New shallow container of that kind; elements remain references. |
| Slice | `sequence[:]` | Common mutable sequence shallow copy; immutable sequences may be reused; subclass type may not be preserved. |
| Generic shallow copy | `copy.copy(obj)` | Shallow copy according to type protocol; some objects are returned unchanged. |
| Generic deep copy | `copy.deepcopy(obj, memo=None)` | Recursive copying via protocol and memo; may share immutable objects or unsupported/explicitly shared components. |
| Field replacement | `copy.replace(obj, /, **changes)` | New same-type record for supported objects; not a recursive copy. Python 3.13+. |

All `copy` operations return a value; do not assume every result is newly allocated. Depending on the object, errors may include `TypeError`, `copy.Error`, `RecursionError`, or exceptions from user-defined copying hooks. Do not catch all errors and return the original object: that silently changes the isolation contract. Prefer explicit data validation followed by copying known supported structures.

### Demonstration 2 — nested list mutation

```python
import copy

a = [[1], [7]]
b = copy.copy(a)
c = copy.deepcopy(a)
b[0].append(2)
c[1].append(8)
print(a, b, c)
print(a is b, a[0] is b[0], a[0] is c[0])
```

Expected output:

```text
[[1, 2], [7]] [[1, 2], [7]] [[1], [7, 8]]
False True False
```

`b` and `a` share their inner lists. `c` was created before the mutation to `b`. Replacing `b[0]` with a completely new list would modify only the outer copy, while appending to `b[0]` modifies the shared inner object. This distinction is critical for feature engineering: a training pipeline's list of columns might be independent but its nested per-column settings could still be shared with an evaluation pipeline.

### Demonstration 3 — selecting fields instead of copying an entire graph

```python
from copy import deepcopy

source = {"name": "dataset", "options": {"columns": ["a", "b"]}}
selected = {"name": source["name"],
            "columns": list(source["options"]["columns"])}
selected["columns"].append("c")
full = deepcopy(source)
full["options"]["columns"].append("d")
print(source["options"]["columns"])
print(selected["columns"], full["options"]["columns"])
```

Expected output:

```text
['a', 'b']
['a', 'b', 'c'] ['a', 'b', 'd']
```

Here the list elements are immutable strings. Explicit construction states the schema and avoids carrying unknown fields into the new object. It can also exclude credentials, live resources, giant arrays or unrelated metadata. Copying is not sanitization: if `source` held a secret, `deepcopy(source)` could duplicate it into the new object. Select data with a clear ownership and privacy policy.

## 4. Recursive structures, shared children and the copying protocol

### Why a naive recursive function fails

Suppose an object contains two references to the same inner list. A naive recursive implementation that copies each occurrence independently turns one shared child into two separate children, changing the graph's semantics. Suppose a list references itself. An unrestricted recursive traversal never reaches a leaf. Both problems require bookkeeping.

Conceptual model of a deep-copy operation on ordinary nested containers:

1. Check whether this source object has already been handled in the current pass.
2. If it has, reuse the mapped result.
3. Otherwise allocate the appropriate copy and register it before recursively populating descendants when the type requires it.
4. Recursively copy supported child objects using the same mapping.
5. Return the completed copy.

The memo is a per-operation mapping of source identities to their copied objects. Treat it as an internal mechanism except when implementing a documented copy hook. This model is simplified; immutable tuples, functions, special objects and custom hooks can take different paths. Do not assume that the memo implements arbitrary graph semantics independently of those types. Avoid reusing a memo across unrelated copying operations because stale results and retained references can violate independence.

### Demonstration 4 — preserve internal sharing and cycles

```python
from copy import deepcopy

child = [4]
source = [child, child]
clone = deepcopy(source)
print(clone[0] is clone[1], clone[0] is child)
clone[0].append(9)
print(source, clone)
cycle = []
cycle.append(cycle)
cycle_clone = deepcopy(cycle)
print(cycle_clone is cycle, cycle_clone[0] is cycle_clone)
# Break the two artificial cycles explicitly after observing them.
cycle.clear()
cycle_clone.clear()
```

Expected output:

```text
True False
[[4], [4]] [[4, 9], [4, 9]]
False True
```

Deep copying an ordinary graph preserves its internal aliases in the copy. Two aliases do not turn into independent children just because they were copied. If your goal is one independent child per position, use a different reconstruction policy. The cycle case does not imply unlimited depth support; a very deeply nested but acyclic input can still exceed the recursion limit. Never increase recursion limits blindly to accept hostile inputs.

### Demonstration 5 — a custom copying policy (preview)

```python
from copy import deepcopy

class Node:
    def __init__(self, label):
        self.label = label
        self.links = []

    def __deepcopy__(self, memo):
        # This example class has a fixed constructor and exactly two fields.
        result = Node(self.label)  # label is assumed to be an immutable string
        memo[id(self)] = result
        result.links = deepcopy(self.links, memo)
        return result

node = Node("root")
node.links.append(node)
clone = deepcopy(node)
print(clone.label, clone is node, clone.links[0] is clone)
node.links.clear()
clone.links.clear()
```

Expected output:

```text
root False True
```

A class can define `__copy__(self)` and `__deepcopy__(self, memo)` to control copying. Registering the new object before descending into its children is essential for this recursive example. This is not a general implementation for subclasses or arbitrary attributes. The complete object model and serialization protocols belong to the object-oriented modules. Calling `deepcopy` on arbitrary instances can execute hooks such as `__deepcopy__` or reconstruction logic; therefore it is not a security sandbox and should not be used as a generic untrusted-input validator.

### Demonstration 6 — field replacement and frozen-record caveat

```python
from copy import replace
from dataclasses import dataclass

@dataclass(frozen=True)
class Config:
    limit: int
    columns: list[str]

original = Config(10, ["x"])
changed = replace(original, limit=20)
changed.columns.append("y")
print(original.limit, changed.limit)
print(original.columns, original.columns is changed.columns)
```

Expected output:

```text
10 20
['x', 'y'] True
```

`copy.replace()` supports named tuples, dataclass instances and objects implementing `__replace__`. It was added in Python 3.13; `dataclasses.replace()` is a separate older API for dataclasses. A frozen dataclass blocks ordinary attribute reassignment but does not recursively freeze its members. A tuple of immutable strings is a better `columns` field for an immutable configuration snapshot. Frozen records are not protection against arbitrary code in the same process.

### Demonstration 7 — resources are not data snapshots

```python
import copy
import tempfile

with tempfile.TemporaryFile(mode="w+b") as handle:
    handle.write(b"synthetic")
    for operation in (copy.copy, copy.deepcopy):
        try:
            operation(handle)
        except TypeError:
            print("resource copy rejected")
    print("open inside:", not handle.closed)
print("closed outside:", handle.closed)
```

Expected output on CPython 3.13:

```text
resource copy rejected
resource copy rejected
open inside: True
closed outside: True
```

A file handle is a live resource, not merely a collection of bytes. Sockets, locks, connections, frames and similar objects may not be copyable. Even when a resource type defines a duplication operation, the result can share underlying OS state. Do not use generic copying to duplicate resource ownership. Copy a file's bounded data or its validated path metadata if appropriate; open a separate handle only under an explicit ownership policy. File 14.18 expands deterministic resource composition.

## 5. Weak references and observable lifetime

An ordinary registry `active[id] = object` strongly refers to the value until you remove the entry or the registry itself becomes unreachable. This may be correct: a service sometimes must own all registered objects. But if the registry is only meant to locate objects that another part of the program owns, strong retention may defeat cleanup. Weak references express a different relationship: the target may disappear even while the weak reference still exists.

```text
owner --------strong-------> dataset object
                               ^
                               : weak reference
registry ----strong----> weak-reference entry

owner releases its binding and no other strong edges remain:
  dataset object becomes eligible for collection
  once reclaimed, the weak reference cannot supply it
  registry entry may be removed by weak-container machinery
```

The target object is called the referent. `weakref.ref(obj[, callback])` returns a callable reference object, not the referent itself. Calling `ref()` returns the referent if still available, or `None` after reclamation. The callback, if provided, receives the weak reference, not the original object. Do not capture the referent strongly in that callback or in data held by the reference. The reference/callback must itself survive to be useful. Exceptions from callbacks do not propagate normally to the code that released the referent; treat them as diagnostic failures, not reliable workflow triggers.

### Demonstration 8 — one dereference, one local strong binding

```python
import gc
import weakref

class Dataset:
    pass

owner = Dataset()
observer = weakref.ref(owner)
print(observer() is owner)
borrowed = observer()
del owner
print(borrowed is not None, observer() is borrowed)
del borrowed
gc.collect()  # controlled demonstration, not a production cleanup technique
print("reclaimed in this run:", observer() is None)
```

Expected observations: the first line is `True`; the second is `True True`. The final Boolean is normally `True` in the stated CPython setup; record the actual result on your runtime. No general language guarantee says that `del` or a particular collection call immediately reclaims an arbitrary object. Holding `borrowed` temporarily prevents reclamation. In actual lookup code:

```text
candidate = observer()
if candidate is None: handle a cache miss
else: use the strong local candidate during the operation
```

Do not check `observer() is not None` and then call it again to acquire the object: its lifetime can change between those operations. A strong local binding prevents that object's collection while you retain it, but it does not make its contents thread-safe or keep its external resources open if another owner closes them.

### Demonstration 9 — weak-referenceable and non-weak-referenceable objects

```python
import weakref
from dataclasses import dataclass

class Plain:
    pass

class Slotted:
    __slots__ = ("value",)

@dataclass(slots=True, weakref_slot=True)
class Entry:
    value: int

for obj in ([], {}, 1, Plain(), Slotted(), Entry(5)):
    try:
        ref = weakref.ref(obj)
    except TypeError:
        print(type(obj).__name__, "unsupported")
    else:
        print(type(obj).__name__, ref() is obj)
```

Expected output:

```text
list unsupported
dict unsupported
int unsupported
Plain True
Slotted unsupported
Entry True
```

Support depends on the type. Ordinary Python class instances usually support weak references; plain built-in lists and dictionaries do not, though appropriate subclasses can. Some built-in types, such as `int` and `tuple` in CPython, cannot be made weak-referenceable even by subclassing. A slotted class generally needs inherited weak-reference support or a `__weakref__` slot. `dataclass(slots=True, weakref_slot=True)` adds the necessary slot; `weakref_slot` was introduced in 3.11. Do not add a slot redundantly if inherited support already exists. If you need a weak reference to a list-shaped dataset, use an explicitly designed wrapper class and define who owns it.

### Weak containers and related interfaces

| API | What it holds | Important implications |
|---|---|---|
| `weakref.ref(obj[, callback])` | Weak referent | Call once, handle `None`; object type must support weak references. |
| `weakref.proxy(obj[, callback])` | Proxy that forwards operations | Access can raise `ReferenceError` after collection; not a replacement for explicit miss handling. |
| `WeakValueDictionary([mapping])` | Strong keys, weak values | Values can disappear; keys must be hashable; assigning unsupported values fails. |
| `WeakKeyDictionary([mapping])` | Weak keys, strong values | Key must be hashable and weak-referenceable; a value that retains its key defeats intended eviction. |
| `WeakSet([iterable])` | Weak elements | Elements need weak-reference support and hashability. |
| `WeakMethod(method)` | Weak handling of a bound method | Ordinary bound-method objects can be short-lived; method remains retrievable only while its relevant objects survive. |
| `finalize(obj, func, /, *args, **kwargs)` | Finalization callback registration | Best-effort lifetime notification; arguments must not strongly retain the target. Not a timely cleanup guarantee. |

A weak reference's hash and equality depend on the referent and lifetime. On CPython 3.13, copying a `weakref.ref` with `copy.copy` or `copy.deepcopy` returns that same reference, rather than acquiring a new independently owned referent. Do not assume copying a graph containing weak references clones their targets. A `WeakValueDictionary` only requires its keys to be hashable, not its values. Equal but distinct keys in a `WeakKeyDictionary` can also have surprising lifetime behavior because insertion may retain the original key object. Prefer identity-based keys when object identity defines your use case, and do not assume key equality implies identical lifetime. Iteration over weak containers can observe disappearance, and retaining their values in a temporary list changes lifetime. Use a deliberately scoped strong reference if you need to act on an entry. These collections do not implement capacity limits, TTL expiry, LRU order, persistence, synchronization, or distributed coherence.

### Demonstration 10 — weak-value registry versus owning dictionary

```python
from weakref import WeakValueDictionary
import gc

class Artifact:
    def __init__(self, name):
        self.name = name

registry = WeakValueDictionary()
strong_owner = {"a": Artifact("a")}
registry["a"] = strong_owner["a"]
print(registry.get("a") is strong_owner["a"])
strong_owner.clear()
gc.collect()
print("entry remains:", "a" in registry)
```

Expected first line: `True`. On the stated CPython setup the second line is normally `entry remains: False`. An entry is present while a separate owner retains it. Removing that owner makes the entry eligible to disappear. A temporary assignment such as `obj = registry.get("a")` creates another owner for that duration. A caller must handle both a hit and a miss, including misses for objects that were previously registered. If the application requires the object to exist later, use an owning store or a durable identifier that can be resolved from a stable repository.

### Demonstration 11 — callback ownership and explicit finalizer invocation

```python
import weakref

class ObserverTarget:
    pass

messages = []
target = ObserverTarget()
finalizer = weakref.finalize(target, messages.append, "notified")
print(finalizer.alive)
finalizer()  # explicitly invoke this harmless synthetic callback
print(messages, finalizer.alive)
finalizer()
print(messages)
```

Expected output:

```text
True
['notified'] False
['notified']
```

The callback here holds only a list and a string, not the target. Explicit invocation illustrates the one-shot interface without assuming collection timing. An automatic finalizer may run when the referent is reclaimed, and live finalizers may also be invoked at ordinary interpreter exit according to their `atexit` setting. Abnormal process termination or shutdown conditions can prevent cleanup. Avoid using bound methods of the target or closures capturing it as finalizer callbacks; they retain it. Files, DB transactions, clients, locks and temporary directories need explicit closure/context management, not finalization as the primary mechanism. A weak registry is not resource ownership or a reliable completion signal.

## 6. Context-local state: problem and mechanism

A global variable is shared by code using that module. If two logical operations overlap and each sets a global request identifier, their logs may become mislabeled. Thread-local storage separates some state by OS thread but does not distinguish async tasks sharing a thread. `contextvars` associates variable bindings with the current execution context. It is useful for tracing, diagnostic correlation, locale-like settings, or per-operation context that must follow execution across calls. It is not a substitute for function arguments for core data dependencies, or for authorization decisions.

A `ContextVar` is the key, a `Context` represents the mapping of bindings, and a `Token` records information required to restore the old binding. Creating two variables with the same string name does not make them the same key. Define context variables at module level; contexts strongly retain variables used as keys, so repeatedly creating variables inside closures can cause undesired retention.

| API | Inputs and result |
|---|---|
| `ContextVar(name, *, default=...)` | Name for diagnostics; optional default. Produces a new variable identity. |
| `var.get(default)` | Current binding if set; otherwise supplied method default, then constructor default; otherwise raises `LookupError`. |
| `var.set(value)` | Bind value in current context; returns restoration token. No runtime type enforcement from annotations. |
| `var.reset(token)` | Restore prior state, including previously absent binding; returns `None`. Token must belong to variable and context and be unused. |
| `token.var`, `token.old_value` | Inspect corresponding variable and prior value; `Token.MISSING` represents previous absence. |
| `copy_context()` | Snapshot current bindings as a `Context`; no recursive copying of values. |
| `Context()` | New empty context. |
| `ctx.run(callable, *args, **kwargs)` | Enter context, execute callable, return result or propagate its exception; then restore previous current context. Changes within `ctx` remain in `ctx`. |
| `ctx[var]`, `var in ctx`, `ctx.items()` | Mapping-like inspection of explicitly present bindings; constructor defaults are not entries. Missing indexing raises `KeyError`. |

### Demonstration 12 — default precedence and token restoration

```python
from contextvars import ContextVar, Token, copy_context

request_id = ContextVar("request_id", default="idle")
print(request_id.get(), request_id.get("fallback"))
token = request_id.set("job-A")
try:
    print(request_id.get("fallback"))
    print(token.old_value is Token.MISSING, request_id in copy_context())
finally:
    request_id.reset(token)
print(request_id.get(), request_id in copy_context())
```

Expected output:

```text
idle fallback
job-A
True True
idle False
```

`get("fallback")` does not overwrite anything. The token's old value is `MISSING` because there was no explicit binding, even though the constructor supplied a default. Reset removes the binding in this case, instead of writing the default as a new binding. A token is single-use and must not be reset in a different context or on a different variable. Treat nested scopes as LIFO scopes and always reset their own tokens in `finally`; do not try to reconstruct restoration by guessing an old value.

### Demonstration 13 — nested context restoration after failure

```python
from contextvars import ContextVar

operation = ContextVar("operation", default="idle")
outer = operation.set("outer")
try:
    inner = operation.set("inner")
    try:
        print(operation.get())
        raise ValueError("synthetic failure")
    finally:
        operation.reset(inner)
except ValueError:
    print("recovered:", operation.get())
finally:
    operation.reset(outer)
print(operation.get())
```

Expected output:

```text
inner
recovered: outer
idle
```

Notice that the exception is not suppressed by reset. The `except` handles the deliberately raised error and observes the restored outer binding. The outer `finally` restores the initial state. `set` does not create a lexical scope; without `reset`, the new binding persists within that context. In Python 3.14 a token can be used directly as a context manager (`with var.set(value): ...`); this is not available in Python 3.13. Use the explicit token pattern on our baseline. File 14.18 will teach reusable context managers to encapsulate this pattern.

### Demonstration 14 — copied context, separate bindings, shared object

```python
from contextvars import ContextVar, Context, copy_context

settings = ContextVar("settings")
token = settings.set([1])
try:
    child = copy_context()
    child.run(lambda: settings.get().append(2))
    print(settings.get(), child[settings] is settings.get())
    child.run(settings.set, [99])
    print(settings.get(), child[settings])
    print(Context().run(settings.get, "absent"))
finally:
    settings.reset(token)
```

Expected output:

```text
[1, 2] True
[1, 2] [99]
absent
```

Context copying separates binding maps, not mutable objects stored in those maps. The child first mutates the shared list; only later does it rebind to a different list. This is why a default list or dictionary used in a `ContextVar` can leak changes across contexts. Prefer immutable request IDs, tuples of immutable values, or a separately constructed snapshot. Do not store large payloads or live resource wrappers in long-lived contexts when only a small diagnostic label is needed.

`copy_context()` has documented constant-time complexity with respect to the number of bindings; implementations can share persistent internal mapping structures rather than recursively copying all entries. That does not bound memory retained by the referenced values. Each thread has its own stack of entered contexts; `run()` pushes a context for the call then restores the previous current one. Attempting to enter a context already entered (including on another thread) raises `RuntimeError`. A context is not a mutable dictionary, a lock, or a separate process. A regular generator does not automatically get a separate context merely because it yields. In explicit thread or executor dispatch, check the propagation policy of the API you are using; copying a context and running the target in it is one explicit approach. Do not assume automatic cross-thread, cross-process or HTTP propagation.

### Demonstration 15 — asyncio task isolation preview

```python
import asyncio
from contextvars import ContextVar

job = ContextVar("job", default="idle")

async def worker(name, ready, other_ready):
    token = job.set(name)
    try:
        ready.set()
        await asyncio.wait_for(other_ready.wait(), timeout=2)
        return job.get()
    finally:
        job.reset(token)

async def main():
    a, b = asyncio.Event(), asyncio.Event()
    first, second = await asyncio.gather(
        worker("A", a, b), worker("B", b, a))
    print(first, second, job.get())

if __name__ == "__main__":
    asyncio.run(main())
```

Expected output:

```text
A B idle
```

`gather` schedules the coroutines as tasks; ordinary asyncio task creation copies the current context unless a different context is supplied. Each task binds its own immutable string. The events ensure both operations enter before they report, without relying on a fixed sleep for ordering. `gather` returns results in argument order. The two-second timeout is only a diagnostic bound for this tiny local task; a heavily loaded environment can fail the demo. If you are already in a running event loop, use an appropriate async entry point rather than nesting `asyncio.run()`. Async task creation, cancellation, executor choices and structured concurrency are Module 19 topics. Neither task-local bindings nor a deep copy of an ordinary object grants security isolation across tenants.

## 7. Resource, complexity and abstraction decisions

Choose the smallest abstraction that states the intended contract. All three modules can hide ownership if used indiscriminately. In a data pipeline, prefer passing a validated immutable configuration explicitly to workers. Use context variables only for small ambient metadata that would otherwise have to be threaded through diagnostic functions. Use a weak registry only when owners elsewhere already control object lifetimes. A conventional dictionary, bounded LRU cache or durable store is better if your application's correctness requires retained values.

| Operation or structure | Typical cost for ordinary bounded built-in data | Important qualification |
|---|---|---|
| Assignment / passing object reference | O(1) reference operation | Existing graph is shared. No deep work. |
| List or dict shallow copy of n entries | O(n) time and additional reference slots | Child objects still retained; dict hashing and type hooks can change cost. |
| Deep copy of ordinary graph with V distinct nodes and E edges | Usually O(V+E) traversal and copied graph/memo storage | Assumes ordinary containers, bounded depth and average constant-time mapping; custom hooks, large scalar buffers, hash/equality costs or recursion can change cost. |
| Explicit reconstruction of selected fields | Proportional to selected data and validation work | Often preferable to copying unused state. |
| Weak reference acquisition | Typically constant work for a live/dead check | Holding the returned reference keeps target alive; not atomic access to mutable object state. |
| Weak-value dictionary access | Typical average O(1) mapping operations | Entries can disappear; callbacks, hashing and resizing have costs; no hard memory bound. |
| `copy_context()` | O(1) documented | Shares values; retained objects may be arbitrarily large. |
| Context set/get/reset | Do not assume a specific language-wide constant cost | Implementation-dependent mapping operations and bookkeeping; no recursive value copies. |

Consider a configuration with 100 entries each referencing a mutable list of 1,000 integers. A shallow dictionary copy creates roughly 100 new entry slots while a deep copy may create 100 new lists with 100,000 element reference slots, depending on actual aliasing. It may reuse immutable integer objects. The latter is not 100,000 newly allocated integers simply because the values were copied. If all entries point to one shared list, deep copying typically preserves that shared child and creates just one new list. Actual bytes depend on implementation, allocator, capacities and representation; not a universal memory-size formula.

Resource consumption also includes transitive references: a small object can retain a huge graph. Measuring `sys.getsizeof` on the outer dictionary alone misses that graph. `tracemalloc` measures traced Python allocations, not total process resident memory or all native/GPU allocations. The experiment below compares equivalent copying operations in terms of their distinct contracts, not two equally isolating implementations.

### Demonstration 16 — measure shallow versus deep copying

```python
import copy
import timeit
import tracemalloc

source = {str(i): list(range(128)) for i in range(64)}
for name, operation in (("shallow", copy.copy), ("deep", copy.deepcopy)):
    tracemalloc.start()
    try:
        result = operation(source)
        _, peak = tracemalloc.get_traced_memory()
    finally:
        tracemalloc.stop()
    if result != source or result is source:
        raise RuntimeError("unexpected copy result")
    shared = result["0"] is source["0"]
    seconds = min(timeit.repeat(lambda: operation(source), repeat=3, number=10))
    print(f"{name}: shared={shared}, peak_bytes={peak}, batch_ms={seconds*1000:.6f}")
    del result
```

Expected properties: both copies are equal in value but distinct outer objects; `shared=True` for the shallow copy and `shared=False` for the deep copy. Peaks and durations are observed values, not exact output expectations. The dataset is constructed before tracing or timing, so its construction is excluded. `tracemalloc` tracing is stopped before timing, which avoids mixing instrumentation overhead with the timing experiment. The timing uses the best of three batches of ten calls on the same input. Do not divide these times into a universal performance claim. The two operations provide different aliasing semantics, and a different graph, runtime or workload may change the measurements.

**Your task:** run the experiment, record the interpreter version, exact workload and actual outputs. Repeat with all dictionary values pointing to one shared list instead of separate lists. Predict the change in deep-copy memory and explain the effect of the memo. Stop after the two small workloads; do not scale to available RAM. No optimization is justified unless the required ownership semantics remain correct.

## 8. Common mistakes, diagnosis and engineering implications

| Symptom | Mechanism | Safe diagnosis and repair |
|---|---|---|
| Job B observes Job A's edited list | Aliased nested container | Check `is` on outer and inner objects; compare snapshots before/after mutation; reconstruct or deep-copy validated data. |
| Two copied positions unexpectedly change together | Deep copy preserved internal sharing | Draw source and destination graphs; decide whether graph preservation or per-position independence is required. |
| Copying a resource raises `TypeError` | Type does not support data copying | Keep the owner explicit; copy only serializable metadata or use a supported independent acquisition. |
| `deepcopy` is slow or raises `RecursionError` | Large/deep graph or custom hooks | Reduce data scope; reject over-deep input; measure actual allocations; do not silently return the original. |
| Weak entry disappears immediately after registration | No separate strong owner | Retain returned object while needed or choose an owning store. |
| Weak entry never disappears | Strong reference retained by closure, list, cache, traceback or callback | Check the owner graph; release unnecessary references; do not demand exact GC timing. |
| `TypeError` creating weakref | Type lacks weak-reference support | Use a suitable wrapper or class with support, not unsafe memory tricks. |
| `ReferenceError` using proxy | Referent gone | Prefer `ref()` plus one strong local and explicit miss policy. |
| Request ID leaks to later operation | Token not reset on failure or incorrect scope | Use `try/finally`; test nested scopes and unbound state. |
| `LookupError` on context read | No binding or default | Decide whether absence is valid; use explicit default or reject missing metadata. |
| Token error on reset | Reused token, wrong variable or wrong context | Reset only the token created in the same logical scope. Avoid transferring restoration tokens across jobs. |
| Copied context unexpectedly shares mutable state | Binding copy, not deep copy | Use immutable values or explicit snapshots. |
| Context-local logging treated as authentication | Confusing diagnostics with authorization | Verify permissions independently; context values are modifiable by code in the process. |
| File still open after deleting object name | Resource ownership independent of GC | Use a context manager and test `.closed` after both normal and exceptional exit. |

Debug systematically: (1) write the expected ownership graph and state contract; (2) shrink the failing input to two objects or two nested scopes; (3) observe `is`, value equality, explicit bindings and resource status, not incidental object IDs or reprs containing addresses; (4) inspect every reference retained by a registry or callback; (5) distinguish application failures from expected weak misses; (6) fix the owner or restoration boundary; (7) rerun tests in normal and optimized modes; (8) retest a different graph and a failure case. Avoid introspecting private live service memory or printing real object payloads when investigating retention.

In AI/ML engineering, immutable model metadata can be shared intentionally; copying entire model tensors with generic `deepcopy` may duplicate expensive memory or fail depending on the framework. Use framework-specific cloning and device semantics only after learning them. A feature configuration snapshot can isolate independent experiments. Weak registries may track active object wrappers without prolonging their lifetimes, but a model-serving cache that promises warm weights must deliberately own models until its eviction policy releases them. Request-local correlation IDs help diagnose pipeline failures; they are not the request's authenticated identity or durable audit record. Preserve important job IDs explicitly in persistent reports. In distributed work, process boundaries require explicit data/metadata transfer; `ContextVar` does not automatically propagate over a message queue or HTTP request.

## 9. Guided practical lab — isolated feature-template jobs

### 9.1 Problem and architecture

Build a small in-process component for synthetic dataset feature processing. An upstream owner creates a template containing two partitions, `train` and `eval`. The template registry is only an index of live templates; it does not own them. A job retrieves a live template, makes an independent copy, appends validated values to the training partition and returns a report. The caller's context may already contain another request label; the job must restore it regardless of success or failure. No network, database, filesystem persistence or real model training is involved.

```text
caller owns Template ----strong----> bounded normalized feature data
        |
        +--> Registry stores weak entry under template ID
                  |
                  +--> lookup once --> strong local during job
                                         |
request label --> set token --> snapshot + append --> report (new data)
                       |                                |
                       +------ finally reset -----------+
```

Use `deepcopy` deliberately on a validated dict-of-lists graph. Rebuilding each list explicitly would also be correct for this schema; we choose deep copying to practice its semantics and compare costs. The input validation step constructs a fresh known structure before generic copying, excluding arbitrary instances and their hooks. The weak registry has an application-level entry cap of eight **live indexed objects**; this does not cap all memory, ownership elsewhere, or the number of report objects the caller retains. A retained template is not an OS resource. The lab is synchronous and single-threaded; check-then-act registration is not safe for arbitrary concurrent callers. A request ID is a diagnostic label, not a security credential or uniqueness promise.

### 9.2 Input, output and failure contract

| Field | Contract |
|---|---|
| `template_id`, `request_id` | Exact `str`, length 1–24, ASCII letters/digits/hyphen/underscore only; case-sensitive. No leading/trailing whitespace normalization. |
| Template data | Exact `dict`, exactly keys `train`, `eval`, each exact `str`; values exact `list`. |
| Feature values | Exact `int` from 0 through 1,000 inclusive; booleans, floats, arbitrary subclasses rejected. |
| Partition length | 0 through 16 values inclusive per partition, including after job additions. |
| Registry | At most 8 live entries; duplicate live ID rejected; entry may disappear when referent is reclaimed. |
| Job additions | Exact list with 0–16 values, validated by the same range rules. Append to training partition only. |
| Successful report | Fresh dict with `request_id`, `template_id`, `features` (`train` and `eval` lists) and integer `total` equal to the sum of both output partitions. |
| Invalid inputs, duplicate live ID, capacity exhaustion, output overflow | Raise `ValueError` with a fixed diagnostic; do not mutate existing templates or registry on rejection. |
| Missing or reclaimed template | Raise `KeyError` with a fixed diagnostic. No implicit creation or reload. |
| Context restoration | On any ordinary return or exception after setting token, restore exactly the previous binding (including absence). |
| External modifications | Input data and output reports may be edited by caller independently; callers must not mutate private implementation attributes. |

All input is already resident Python data from synthetic fixtures. This is an application-validation boundary, not a parser or security sandbox for malicious in-process Python code. Limits do not retroactively limit memory consumed by input objects before the call. Error messages omit the rejected contents. The registry validates exact key types before set membership comparisons, and checks small length limits before copying. The two partitions are normalized separately even if originally aliased, because their semantic independence is required.

Example:

| Input | Value |
|---|---|
| Template ID | `base` |
| Template | `{"train": [2, 3], "eval": [7]}` |
| Request label | `job-A` |
| Additions | `[5]` |
| Expected features | `{"train": [2, 3, 5], "eval": [7]}` |
| Expected total | `2+3+5+7 = 17` |
| Original template | Unchanged |

### 9.3 Implementation — save as `feature_jobs.py`

Create the following module in your private scratch directory. Read the contract first and predict each validation boundary. The global context variable stores only an immutable string (or the default `None`). The registry's dictionary retains strings strongly and template values weakly. The caller keeps a `Template` returned by `register` alive until it no longer needs that object. Do not replace this with a strong cache simply to make weak misses disappear.

```python
from contextvars import ContextVar
from copy import deepcopy
from weakref import WeakValueDictionary
import re

MAX_PARTITION = 16
MAX_VALUE = 1000
MAX_LIVE = 8
LABEL = re.compile(r"[A-Za-z0-9_-]{1,24}")
request_label = ContextVar("request_label", default=None)


def validate_label(value):
    if (type(value) is not str or not 1 <= len(value) <= 24
            or LABEL.fullmatch(value) is None):
        raise ValueError("invalid identifier")
    return value


def normalize_values(values):
    if type(values) is not list or len(values) > MAX_PARTITION:
        raise ValueError("invalid partition")
    result = []
    for value in values:
        if type(value) is not int or not 0 <= value <= MAX_VALUE:
            raise ValueError("invalid feature value")
        result.append(value)
    return result


def normalize_template(data):
    if (type(data) is not dict or len(data) != 2
            or any(type(key) is not str for key in data)
            or set(data) != {"train", "eval"}):
        raise ValueError("invalid template fields")
    return {"train": normalize_values(data["train"]),
            "eval": normalize_values(data["eval"])}


class Template:
    def __init__(self, template_id, data):
        self._template_id = validate_label(template_id)
        self._features = normalize_template(data)

    @property
    def template_id(self):
        return self._template_id

    def snapshot(self):
        return deepcopy(self._features)


class Registry:
    def __init__(self):
        self._entries = WeakValueDictionary()

    def register(self, template_id, data):
        candidate = Template(template_id, data)
        # Keep any retrieved referent alive while making the decision.
        existing = self._entries.get(candidate.template_id)
        if existing is not None:
            raise ValueError("template already live")
        if len(self._entries) >= MAX_LIVE:
            raise ValueError("registry capacity reached")
        self._entries[candidate.template_id] = candidate
        return candidate  # caller must retain a strong reference

    def lookup(self, template_id):
        key = validate_label(template_id)
        candidate = self._entries.get(key)
        if candidate is None:
            raise KeyError("template not live")
        return candidate

    def live_count(self):
        return len(self._entries)


def run_job(registry, template_id, request_id, additions):
    label = validate_label(request_id)
    token = request_label.set(label)
    try:
        template = registry.lookup(template_id)
        features = template.snapshot()
        extra = normalize_values(additions)
        if len(features["train"]) + len(extra) > MAX_PARTITION:
            raise ValueError("training partition capacity exceeded")
        features["train"].extend(extra)
        total = sum(features["train"]) + sum(features["eval"])
        return {"request_id": request_label.get(),
                "template_id": template.template_id,
                "features": features, "total": total}
    finally:
        request_label.reset(token)
```

**Design reasoning:** the `Template` is a normal Python class and therefore weak-referenceable. `normalize_values` returns a new list of immutable integers. `normalize_template` checks both keys before extracting lists and builds them independently. Exact-type checks reject Boolean values (which Python otherwise treats as integers) and avoid invoking arbitrary subclass behavior through the accepted data structures. `register` validates the candidate before modifying the registry. A duplicate or full registry leaves existing entries unchanged. `lookup` obtains the weak value once into a local strong reference. The `template` local in `run_job` retains the object through the operation. A report is assembled from a fresh snapshot; the report intentionally remains mutable, but mutating it cannot alter the source template. The token scope begins only after request label validation and surrounds lookup, copying, validation and report construction. Invalid request IDs cannot establish a new binding. Every later ordinary failure passes through `finally`. Core feature data travels through function arguments, not ambient context. There is no dependence on finalizers for correctness.

**Trace the worked example:** at registration, `owner` will identify a `Template` whose features are `train=[2,3]` and `eval=[7]`. During `run_job`, lookup creates another strong reference. The snapshot creates new outer and inner containers. Appending `[5]` changes only the snapshot. The total is 17. On return, the token restores the caller's context; the job frame releases its locals during normal completion. Returned feature data does not refer to the `Template` itself. If the caller later releases all template references, its registry entry can be removed when collection occurs. Neither report validity nor context restoration requires that removal to be instantaneous.

### 9.4 Guided smoke driver — save as `demo_feature_jobs.py`

```python
from feature_jobs import Registry, request_label, run_job

registry = Registry()
source = {"train": [2, 3], "eval": [7]}
owner = registry.register("base", source)
source["train"].append(100)
parent = request_label.set("parent")
try:
    report = run_job(registry, "base", "job-A", [5])
    print(report)
    report["features"]["eval"].append(99)
    print(owner.snapshot())
    try:
        run_job(registry, "base", "job-B", [True])
    except ValueError as exc:
        print(type(exc).__name__, str(exc))
    print(request_label.get(), registry.live_count())
finally:
    request_label.reset(parent)
print(request_label.get())
```

Expected output:

```text
{'request_id': 'job-A', 'template_id': 'base', 'features': {'train': [2, 3, 5], 'eval': [7]}, 'total': 17}
{'train': [2, 3], 'eval': [7]}
ValueError invalid feature value
parent 1
None
```

Run `python demo_feature_jobs.py`. Before looking at output, draw the graph at the end of registration, after source mutation and after report mutation. Verify the output and then change the additions to `[0, 1000]`; independently calculate the total as 1,012. The original template still has total 12. Restore the fixture for the tests.

### 9.5 Automated tests — save as `test_feature_jobs.py`

Tests use `unittest` rather than bare `assert` so checks remain enabled with `python -O`. They test actual object identity, dictionary contents, context state, and weak-reference behavior. A subclass of the registry observes the current request label and deliberately raises a synthetic error for the exceptional restoration test; this is an explicit injected failure, not a simulated successful registry lookup. GC-sensitive tests allow delayed reclamation on other runtimes, but check both outcomes consistently. For CPython's simple acyclic fixture we additionally require reclamation after the controlled collection. Do not skip a failed non-GC test to obtain a passing run.

```python
import gc
import sys
import unittest
import weakref
from contextvars import Context, copy_context

from feature_jobs import Registry, request_label, run_job


class FeatureJobsTests(unittest.TestCase):
    def setUp(self):
        self.registry = Registry()
        self.source = {"train": [2, 3], "eval": [7]}
        self.owner = self.registry.register("base", self.source)

    def test_success_and_total(self):
        self.assertEqual(run_job(self.registry, "base", "job-A", [5]), {
            "request_id": "job-A", "template_id": "base",
            "features": {"train": [2, 3, 5], "eval": [7]}, "total": 17})

    def test_source_and_report_isolation(self):
        self.source["train"].append(10)
        self.source["eval"].clear()
        first = run_job(self.registry, "base", "one", [5])
        first["features"]["train"].append(99)
        first["features"]["eval"].clear()
        second = run_job(self.registry, "base", "two", [])
        self.assertEqual(second["features"], {"train": [2, 3], "eval": [7]})
        self.assertEqual(self.owner.snapshot(), {"train": [2, 3], "eval": [7]})
        self.assertIsNot(first["features"]["train"], second["features"]["train"])

    def test_snapshot_isolation_and_partition_alias(self):
        shared = [1]
        owner = self.registry.register("shared", {"train": shared, "eval": shared})
        one = owner.snapshot()
        two = owner.snapshot()
        self.assertIsNot(one["train"], one["eval"])
        self.assertIsNot(one["train"], two["train"])
        one["train"].append(9)
        self.assertEqual(owner.snapshot(), {"train": [1], "eval": [1]})
        self.assertEqual(shared, [1])

    def test_additions_unchanged(self):
        additions = [0, 1000]
        report = run_job(self.registry, "base", "job", additions)
        report["features"]["train"].clear()
        self.assertEqual(additions, [0, 1000])
        self.assertEqual(report["total"], 1012)

    def test_missing_and_duplicate(self):
        with self.assertRaises(KeyError):
            self.registry.lookup("missing")
        with self.assertRaises(ValueError):
            self.registry.register("base", {"train": [], "eval": []})
        self.assertIs(self.registry.lookup("base"), self.owner)
        self.assertEqual(self.registry.live_count(), 1)

    def test_labels_and_invalid_schema(self):
        for label in ("", "x" * 25, "a b", "a\n", "é", 1, None):
            with self.subTest(label=label):
                with self.assertRaises(ValueError):
                    self.registry.register(label, self.source)
                with self.assertRaises(ValueError):
                    run_job(self.registry, "base", label, [])
        for data in ({}, {"train": []}, {"train": [], "eval": [], "extra": []},
                     {"train": (), "eval": []}, {"train": [1.0], "eval": []},
                     {"train": [], "eval": [True]}, {"train": [], 1: []}):
            with self.subTest(data=data):
                with self.assertRaises(ValueError):
                    self.registry.register("invalid", data)
        self.assertEqual(self.registry.live_count(), 1)
        label = "A" * 24
        owner = self.registry.register(label, {"train": [], "eval": []})
        self.assertIs(self.registry.lookup(label), owner)

    def test_value_validation_and_exact_boundaries(self):
        for value in (-1, 1001, True, False, 1.0, "1", None):
            with self.subTest(value=value):
                with self.assertRaises(ValueError):
                    run_job(self.registry, "base", "job", [value])
        owner = self.registry.register("empty", {"train": [], "eval": [1000] * 16})
        try:
            result = run_job(self.registry, "empty", "job", [1000] * 16)
        except ValueError as exc:
            self.fail(f"maximum valid report rejected: {exc}")
        self.assertEqual(len(result["features"]["train"]), 16)
        self.assertEqual(result["total"], 32000)
        with self.assertRaises(ValueError):
            run_job(self.registry, "empty", "job", [0] * 17)
        self.assertEqual(owner.snapshot()["train"], [])

    def test_combined_limit_and_unchanged_on_failure(self):
        try:
            exact = run_job(self.registry, "base", "job", [0] * 14)
        except ValueError as exc:
            self.fail(f"exact partition limit must be accepted: {exc}")
        self.assertEqual(len(exact["features"]["train"]), 16)
        with self.assertRaises(ValueError):
            run_job(self.registry, "base", "job", [0] * 15)
        self.assertEqual(self.owner.snapshot(), {"train": [2, 3], "eval": [7]})

    def test_capacity(self):
        owners = [self.registry.register(f"item-{i}", self.source) for i in range(7)]
        self.assertEqual(self.registry.live_count(), 8)
        with self.assertRaises(ValueError):
            self.registry.register("overflow", self.source)
        self.assertEqual(self.registry.live_count(), 8)
        self.assertIs(self.registry.lookup("item-6"), owners[6])

    def test_weak_ownership_and_reuse_after_reclamation(self):
        obj = self.registry.register("short", {"train": [], "eval": []})
        observer = weakref.ref(obj)
        strong = self.registry.lookup("short")
        del obj
        self.assertIs(observer(), strong)
        del strong
        gc.collect()
        observed = observer()
        if sys.implementation.name == "cpython":
            self.assertIsNone(observed)  # acyclic synthetic fixture on CPython
        if observed is None:
            with self.assertRaises(KeyError):
                self.registry.lookup("short")
            replacement = self.registry.register("short", self.source)
            self.assertIs(self.registry.lookup("short"), replacement)
        else:
            self.assertIs(self.registry.lookup("short"), observed)
            self.assertEqual(self.registry.live_count(), 2)

    def test_restores_absence(self):
        def exercise():
            self.assertNotIn(request_label, copy_context())
            run_job(self.registry, "base", "inner", [])
            self.assertNotIn(request_label, copy_context())
            self.assertIsNone(request_label.get())
        Context().run(exercise)

    def test_restores_outer_context_on_success_and_validation_failure(self):
        outer = request_label.set("parent")
        try:
            run_job(self.registry, "base", "child", [])
            self.assertEqual(request_label.get(), "parent")
            with self.assertRaises(ValueError):
                run_job(self.registry, "base", "child", [True])
            self.assertEqual(request_label.get(), "parent")
            with self.assertRaises(KeyError):
                run_job(self.registry, "absent", "child", [])
            self.assertEqual(request_label.get(), "parent")
        finally:
            request_label.reset(outer)

    def test_observe_nested_context_and_propagate_failure(self):
        testcase = self
        original = self.registry

        class ObservingRegistry(Registry):
            def lookup(self, template_id):
                testcase.assertEqual(request_label.get(), "outer")
                inner = run_job(original, "base", "inner", [])
                testcase.assertEqual(inner["request_id"], "inner")
                testcase.assertEqual(request_label.get(), "outer")
                raise RuntimeError("synthetic lookup failure")

        outer = request_label.set("parent")
        try:
            with self.assertRaisesRegex(RuntimeError, "synthetic lookup failure"):
                run_job(ObservingRegistry(), "base", "outer", [])
            self.assertEqual(request_label.get(), "parent")
        finally:
            request_label.reset(outer)

    def test_context_snapshot_binding_isolation(self):
        parent = request_label.set("parent")
        try:
            child = copy_context()
            child.run(request_label.set, "child")
            result = child.run(run_job, self.registry, "base", "nested", [])
            self.assertEqual(result["request_id"], "nested")
            self.assertEqual(child[request_label], "child")
            self.assertEqual(request_label.get(), "parent")
        finally:
            request_label.reset(parent)


if __name__ == "__main__":
    unittest.main()
```

Run `python -m unittest -v test_feature_jobs` followed by `python -O -m unittest -v test_feature_jobs`. Expected: 14 test methods pass in each run on CPython 3.13. The report of success must include actual output and exit status from your own environment. A passing test is not proof of universal correctness. If the weak-lifetime test fails on CPython, check whether your debugger or test code retains a reference; do not remove the lifetime assertion just to pass. A retained weak referent on another implementation should be recorded as a delayed observation, not as proof of reclamation.

### 9.6 Guided verification, decomposition and acceptance

Use the following matrix to inspect your implementation beyond merely seeing an `OK` test result.

| Test category | Input or activity | Required result |
|---|---|---|
| Normal | `[2,3]`, `[7]`, additions `[5]` | Features `[2,3,5]`, `[7]`, total 17. |
| Empty | Both partitions empty, no additions | Total 0; valid report. |
| Exact maximum | Both final partitions length 16 with value 1000 | Total 32,000. |
| One above limit | Train length 2 plus 15 additions | Rejected; original data and context unchanged. |
| Invalid type | `True` inside additions | Rejected before any result; no mutation. |
| Alias | Same list provided for `train` and `eval` | Normalized partitions independently owned. |
| Returned result mutation | Clear report's training list | Later snapshot unchanged. Report total is historical and may be inconsistent after caller mutation. |
| Weak ownership | Drop separate owner, observe after collection | Weak registry does not retain referent; if reclaimed, lookup misses. |
| Registry capacity | Retain eight different owners; ninth registration | Reject ninth, preserve eight. |
| Nested failure | Outer lookup performs nested job then raises | Exception propagates and original binding restored. |
| Missing initial binding | Run inside new `Context()` | No binding after return. |
| Copied context | Run child with its own label | Parent and child bindings restored to their previous values. |

For an independent verification, use a plain dictionary of lists as the expected model. For each fixture construct expected training data by ordinary list concatenation and compute the total by a loop. Do not call the implementation's `normalize_template`, `snapshot` or `sum`-based reporting function to derive expected results. Compare output before and after source mutation and run at least one holdout input that you did not use while developing your solution. Check exception types, the absence of unintended state changes and context restoration rather than just exception strings. The implementation stores at most 32 validated feature integers per template; per job copying and validation cost O(n+m) for n template values and m additions, with bounded sizes in this lab. Other owners and callers may retain arbitrarily many reports; no total-memory claim follows from a weak registry capacity.

**Stop and recover:** if a test unexpectedly hangs, abort the scratch interpreter, record its traceback and retry only the minimal case; there should be no background service or external resource to clean up. Avoid persistent global state when rerunning snippets in a notebook. Remove only scratch files you created after saving the evidence. The module does not create files, threads or OS resources on import. Explicitly release owners when you no longer need them; no application operation must depend on a collection deadline.

**Deliverables:** scratch `feature_jobs.py`, `demo_feature_jobs.py`, `test_feature_jobs.py`, your object graph, a table of expected versus actual results, both test transcripts, a description of the independent reference, and a short decision record explaining why weak values are appropriate for a non-owning index and why context variables carry only labels. Acceptance: all tests pass in both modes on the selected environment (or record a specific blocked compatibility case); independently confirm the boundary and non-mutation cases; demonstrate correct context restoration on missing entry and unexpected exception; explain any GC-timing differences without claiming they are failures of ownership semantics. Guided execution alone does not demonstrate mastery.

## 10. Independent exercise 1 — object-graph investigator

**Level:** foundation to intermediate. **Prerequisites:** Sections 2–4, especially identity and copying. **Objective:** distinguish graph preservation from per-position independence; demonstrate aliasing rather than infer it from equality.

Use only the following synthetic fixture in a scratch script: `child = [2, 4]`, `source = {"left": child, "right": child, "extra": [8]}`. Write an investigator that builds an assignment alias, a shallow copy, a deep copy and an explicitly reconstructed dictionary where every partition owns its own list. Do not modify the fixture until all copies exist. Return a small dict of Boolean identity observations for outer identity, source-child identity, and internal left/right identity. Then append `6` to the deep copy's left partition, append `9` to the reconstructed copy's right partition, and record all four states. The assignment and shallow copy should retain the original shared child, the deep copy should preserve sharing internally while isolating the original, and the reconstruction should separate left and right. Expected original contents after those two mutations: `left=[2,4], right=[2,4], extra=[8]`. Deep copy left and right both become `[2,4,6]`; reconstructed right becomes `[2,4,9]` while reconstructed left remains `[2,4]`.

**Implementation requirements:** accept only dictionaries with exactly the three named keys and exact lists of 0–16 exact integers in 0–1000; reject unexpected keys, invalid element types, and excessive lengths before copying. A recursive list or nested list is invalid under this schema. Write a separate demonstration of deep copying a self-referencing list, verify its identity relation, then clear the artificial cycles. Do not stringify a recursive graph as a serialization scheme. Decompose into validator, graph builders, inspector and test functions. The investigator must not mutate caller input except in a clearly named demonstration of deliberately shared mutation on a local fixture. If caller isolation is required, use reconstruction or deep copying rather than an assignment alias. Explain which variants are observational only.

**Hints (progressively reveal):** start by drawing the original child once; draw edges before writing code. Next ask whether copying a dictionary creates new lists. Finally use `is` separately for outer and nested identities; use list reconstruction for per-field independence. Do not copy the guided lab as the solution.

| Case | Expected verification |
|---|---|
| Shared `left`/`right` input | Deep copy internally shares; reconstruction does not. |
| Empty independent lists | Distinct reconstructed lists, even when equal in value. |
| Exactly 16 values | Valid. |
| Seventeen values, Boolean or nested list | Reject with a controlled validation exception. |
| Cyclic structure in separate demo | `clone[0] is clone`, `clone is not original`. |
| Deliberate incorrect shallow implementation | Identity/mutation tests detect it. |

**Cost and safety:** O(n) for reconstruction of the bounded lists; no external resources. Do not benchmark hostile or arbitrarily deep structures. Use unittest checks, run both modes, and clean up scratch files only after evidence preservation. Submit source, graph, before/after states, tests, a holdout case with initially independent equal lists, and an explanation of which operations change the graph. Acceptance requires all identity and value checks, explicit error handling, no hidden mutations in the validator, and the ability to explain the difference between deep copy and deliberately breaking alias relationships without AI.

## 11. Independent exercise 2 — owner-managed weak registry

**Level:** intermediate. **Prerequisites:** Section 5 and cache concepts from 14.03. **Objective:** separate the guarantee of ownership from optional weak lookup.

Design a small registry of active synthetic model descriptors. A descriptor is an ordinary class instance with an identifier and a tuple of immutable feature names. The registry uses weak values. A separate owner dictionary is responsible for retaining objects; the registry must not implicitly add a strong owner. Use fixed identifier grammar `[A-Za-z0-9_-]{1,24}`, at most four live entries, 0–8 distinct ASCII feature names of length 1–16. Reject invalid labels, duplicate names, invalid containers and duplicate live IDs before changing the registry. Decide and document whether registering an existing ID is an error or a request to replace it; for this exercise choose error. `register` returns a descriptor; `lookup` returns the object or raises `KeyError`. If `release` is provided, it removes the object from the owner dictionary, not forcibly from the weak registry while other owners still exist. Do not call `gc.collect()` in the production methods.

Worked fixture (for observation, not a full solution): retain two descriptors `model-A` and `model-B` in the owner dictionary. Acquire a strong temporary reference to A via lookup, remove A from owners, then check the registry still returns that object. Drop the temporary reference and observe its weak reference after a controlled collection; if reclaimed, lookup must fail. B must remain retrievable. Re-register A only if the previous value has disappeared; if not, report delayed collection. The identifier is a local key, not an authorization decision or stable persistence claim.

**Independent steps:** write a descriptor constructor and validation; implement registration and lookup; write a driver that explicitly manages owners; add a separate weak reference used only for diagnostics; test strong-owner retention and optional disappearance; compare with a deliberately owning dict using the same fixture. Do not test weak-reference collection by storing observed referents indefinitely in a diagnostic list. Do not add a finalizer to close a file or model handle. Model descriptors contain metadata only.

**Hints:** use one local result from `.get()`, rather than checking and acquiring separately; keep a list of live owners when testing capacity; make a separate test of the case where the reference dies; compare a registry miss with an empty owner dictionary rather than claiming they are equivalent.

| Case | Expected behavior |
|---|---|
| Strong owner present | Lookup returns the identical descriptor. |
| Strong temporary reference after owner removal | Still available. |
| Reclaimed descriptor | Weak lookup misses; independent live descriptor unaffected. |
| Four live descriptors | Accepted. |
| Fifth live descriptor | Rejected without changing previous entries. |
| Duplicate ID, invalid label, mutable feature names container when tuple required | Rejected. |
| Delayed collection | Report observation; no immediate-reclamation assumption in application logic. |

Submit the module, tests, actual weak-lifetime observations, a comparison of owning vs non-owning mappings, and a capacity calculation. Time is typically proportional to validation and number of feature names; average map access is constant but retention by owners is outside the cap. All synthetic data remains local. Release your owner references on exit; no special OS-resource cleanup is needed. Acceptance: test retention while owners exist, verify misses when observed dead, preserve duplicate/capacity behavior, and explain why `WeakValueDictionary` is not an LRU cache, durable store, or resource manager. If a collection observation remains delayed, do not claim it passed the dead-referent branch; record the pending observation and test missing IDs separately.

## 12. Independent exercise 3 — request-context restoration

**Level:** intermediate. **Prerequisites:** Section 6, `try/finally` and exception propagation. **Objective:** safely attach diagnostic labels to nested operations without global state leakage.

Implement `run_labeled(label, operation, *args)` with a module-level `ContextVar` defaulting to `None`. Validate label using the same ASCII grammar as the guided lab. `operation` must be a trusted callable supplied by your own scratch program; do not load or invoke a callable named by untrusted text. Set a token, invoke the callable, return its result unchanged, and restore the previous binding even when the callable raises. No exception should be converted into a successful return. A label is metadata only; the callable must receive its actual inputs explicitly. The wrapper must not depend on a current label already being set.

Required scenario: enter `outer`; its callable enters `inner`; the inner callable records its label and raises `RuntimeError("fixture failure")`; the outer catches that particular synthetic error and records its own restored label; after the outer returns, the initial binding is absent in a fresh `Context()`. Expected observation list: `['outer', 'inner', 'outer', None]` (record `None` after the outer call). Verify absence using membership in `copy_context`, not only `.get()` which can return a default. Repeat with an existing explicit parent value `parent`; expected final value is `parent`, not absent. Use a second fixture where the callable returns a tuple and ensure the wrapper returns that object unchanged. Add a deliberate mutable default to a separate disposable demonstration and explain why it is a bug, then replace it with an immutable default.

**Hints:** keep the token in the same function that sets the value; reset in `finally`; create fresh contexts to distinguish absent binding from explicitly stored default; test failures raised by your own callback, not only failures before the token is created.

| Case | Expected behavior |
|---|---|
| Success with unbound initial state | Value returned; binding absent afterward. |
| Explicit `None` binding | `None` remains explicitly bound. |
| Nested labels and failure | Inner failure propagates; outer restored. |
| Invalid input label | Operation not called and context unchanged. |
| Wrong token or repeated reset in separate demonstration | Controlled exception, not silently ignored. |
| Child `copy_context` rebinding | Parent binding unaffected; demonstrate shared values separately. |

**Verification and delivery:** write at least six distinct unit-test methods, including an independent nested call trace and failure case. Record actual results in both normal and optimized modes. Check the `finally` removal mutant using an unchanged test. The overhead includes validation and context operations, plus the callable's own cost; no bound on arbitrary callable runtime can be inferred from this wrapper. The exercise is single-threaded and does not execute external commands. Use only known synthetic callbacks; do not store secret values in contexts. Release temporary contexts and test data after recording evidence. Acceptance includes a spoken explanation of why restoring the old value manually can leave an explicitly bound default where there was originally no binding. Async versions are optional revisit work for Module 19, not a prerequisite for completion.

## 13. Independent exercise 4 — controlled snapshot cost and policy comparison

**Level:** intermediate to advanced within this lesson. **Objective:** compare generic copying and schema-specific reconstruction without conflating different semantics.

Generate two small deterministic input graphs: 32 keys each containing 64 integers, and 32 keys all pointing at one shared list of 64 integers. Compare (a) shallow copy, (b) deep copy, and (c) per-key list reconstruction. Implement an identity contract check separately from the timing loop: outer object must differ, input values must remain unchanged, and the deep-copy shared fixture must preserve a single internal list identity; per-key reconstruction must have 32 distinct list identities. For the independent-list fixture both deep-copy and per-key reconstruction isolate all mutable children. Reject graphs that exceed the fixed key/value limits or contain non-list values, cyclic lists, non-integer data or booleans; no arbitrary plugin objects. Measure traced peak allocations per operation after constructing the input; stop tracing before timing. Record the minimum and median of three batches of ten calls. Do not claim that a smaller peak is universally better or that shallow copy implements the same ownership contract.

**Worked expectations:** for the shared fixture, shallow copy still points to the original child; deep copy has one new shared child; per-key reconstruction creates 32 new lists. For the independent fixture, deep copy and reconstruction each create 32 new mutable lists. Mutation of a deep-copied shared child should be observable at all its copied aliases but not the original. Verify before timing on a separate copy. No exact byte/time results are prescribed.

**Hints:** build identity sets with `id(child)` while keeping all children alive, and compare size; `tracemalloc` measures traced allocations rather than total memory; use `timeit.repeat` on an already constructed graph; compare only operations satisfying the chosen contract when making a recommendation.

Test zero keys and empty lists, the fixed maximum graph, a deliberately aliased graph, invalid nested values and non-mutation. Do not remove identity checks to produce attractive performance results. Include the operation costs in terms of graph edges and distinct children and note that timings include interpreter overhead. This is a bounded experiment; do not increase dataset size indiscriminately or change interpreter GC settings. Stop tracing in `finally` even after a failure; run in a standalone scratch process so you do not disrupt someone else's tracing. Deliver code, all actual measurements, identity and value checks, and a justified choice for a given isolation policy. Acceptance requires correct comparisons and an explanation of why the shared fixture can alter deep-copy costs through the memo.

## 14. Integrated mini-project — local experiment-session manager

**Level:** advanced applied practice, after exercises 1–4. This is an independent lesson-level mini-project, not the canonical Module 14 project. Build it in a private scratch workspace. The module project later focuses on file and time utilities; do not change that specification or add a new curriculum directory.

### Problem

An analyst owns several live experiment templates. Each run needs independent train/eval feature values, a scoped diagnostic request label, and an explicit result. A non-owning registry should locate the templates but should never be relied on for persistence. A simulated batch operation can fail for one session without corrupting the source template or the diagnostic context of the next session. No real model, data service or remote endpoint is needed.

### Functional requirements and architecture

Use only Python's standard library. Write a template registry with explicit ownership at the driver, a schema-aware snapshot function, a context-scoped runner, and a batch reporting function. Unlike the guided lab, use a nested experiment structure with two partition records `{"train": {"values": [...], "enabled": true}, "eval": {"values": [...], "enabled": false}}` (this notation describes JSON; Python uses `True` and `False`). Each partition object must have exactly those two keys and exact types, values must be exact integers 0–1000 and lengths at most 16, and enabled must have exact type `bool`. Accept at most four live templates with valid ASCII IDs of length 1–24. The input batch is an exact list of at most eight job dictionaries, each with `template_id`, `request_id`, `additions` only. Additions are a bounded exact list of exact integers; training overflow is a domain error. Only enabled training partitions accept nonempty additions. Each request ID must be unique within a batch; validate complete batch shape and IDs before processing. Preflight does not need to prove a live lookup will succeed later. Document when validation occurs; invalid individual feature values can be reported as job failures after preflight, but invalid batch shape and duplicate request IDs fail the entire batch before execution.

Use an explicit context-local diagnostic label scoped per job. Pass the actual inputs as arguments. Core operations must not authorize based on that label. Return an ordered report with exactly `accepted`, `rejected`, `results`. Each element of `results` is either `{request_id, template_id, status: "ok", total, features}` or `{request_id, template_id, status: "error", reason}`. The total sums values in enabled partitions only; disabled partitions remain in the snapshot but do not contribute to the total. Use fixed public reason codes `not_live`, `invalid_values`, `capacity`, `disabled`; do not serialize traceback strings or secret-bearing arbitrary values. For conflicting job failures, check live lookup first, additions validation second, disabled-training policy third, and combined capacity last; use the first applicable reason. Unknown programming failures propagate rather than being misclassified as malformed data. One expected job failure must not affect the next job. On batch failure the caller's existing binding must remain unchanged, and no template is ever mutated. The batch is an in-memory report, not a transaction that rolls back external effects; there are no external writes.

Expected model fixture:

| Template | Train | Eval |
|---|---|---|
| `A` | values `[2,3]`, enabled | values `[7]`, disabled |
| `B` | values `[8]`, disabled | values `[1]`, enabled |

Batch: A/job1 add `[5]`, B/job2 add `[4]`, A/job3 add `[]`, missing/job4 add `[]`. Expected ordered outcomes: job1 success total 10; job2 rejection `disabled`; job3 success total 5; job4 rejection `not_live`. Accepted = 2, rejected = 2, original A train `[2,3]`, original B train `[8]`. Rejected jobs have no partial successful report. Mutation of any successful result's values must not affect later results or owner templates. The entire source batch should be unchanged.

### Implementation plan and independent work

1. Write input/output contracts and a diagram identifying owners, weak entries, per-job context bindings and copied graphs. Decide which nested alias relationships to normalize away. Write expected-state fixtures before code.
2. Implement small pure validators and normalizers for exact built-in data. Keep types and error codes stable. Reject excessive length before copying. Prefer explicit named functions to clever generic recursion. Use exception types or a dedicated domain exception with stable codes to distinguish expected failures.
3. Implement the non-owning registry. The driver owns every live template in a separate dictionary. Check full capacity and duplicate IDs; handle a weak miss. Avoid arbitrary GC timing in functional correctness.
4. Build the scoped runner with `try/finally` and a known copying policy. Provide explicit output schema and deterministic ordering. Use a bounded loop for batch processing; avoid relying on error suppression or global variables.
5. Write independent expected outcomes using loops and fresh nested dict/list construction, not the implementation's helper functions. Validate count reconciliation (`accepted + rejected == len(results) == len(batch)`), total calculations, output status schemas and ordering.
6. Verify source and result isolation, missing IDs, capacity, exact partition boundaries, disabled partitions, bad feature values, repeated IDs, context absence, existing parent labels, nested calls and unexpected exceptions. Run an unchanged test against an intentionally wrong snapshot policy and an omitted reset in temporary copies. Restore original code and rerun. Record which defects were detected and how.
7. If desired, serialize the bounded report with `json.dumps` and inspect it; no file output is required. Do not serialize the registry, weakrefs, context objects, or live resources. No external side effect is part of this mini-project.

### Acceptance and evidence matrix

| Criterion | Required evidence |
|---|---|
| Exact fixture | All four outcomes, totals, result order and reconciled counts. |
| Empty batch | Zero accepted/rejected, empty result list, no context change. |
| Full batch and full registry | Eight jobs, four owned templates; one-above-limit cases rejected. |
| Type and size boundaries | 0 and 1000 accepted, 16 exact values accepted, Boolean integers and length 17 rejected. |
| Unknown/duplicate IDs | Missing live ID yields controlled job error; duplicate request ID fails batch preflight. |
| Failure atomicity for source objects | Compare snapshot of owners and input before/after every outcome. |
| Object isolation | Mutate a result list and prove later report and source unaffected. |
| Context lifecycle | Check actual prior binding including absence, success and propagated exception. |
| Weak lifecycle | Verify retained owner and observed dead-or-delayed behavior; no application dependency on GC timing. |
| Testing integrity | Both execution modes, at least one holdout fixture, unchanged tests detect intentionally broken code. |
| Independent explanation | Defend the chosen copy policy, weak registry ownership and context scope without AI. |

**Resource and safety requirements:** maximum eight small job results are retained for a report, each with at most 32 feature values; this is a logical bound on the produced data, not a cap on all process memory or caller-retained reports. No concurrent workers, arbitrary third-party objects, persistent secrets, network, subprocess or file handles. If an unexpected exception occurs, the scoped token must still reset; no business exception should conceal it. Clean up scratch data and release owner references after evidence is saved. If you later add actual resources, use deterministic context-managed ownership (next lesson), not weak references.

**Deliverables:** an implementation module, driver, automated tests, short README with run instructions, input/output contracts, object ownership diagram, actual transcripts, holdout results and a small decision log including alternatives. No complete solution is supplied here. Estimate your own effort after the guided lab; stop and remediate a prerequisite rather than asking AI to complete the project for you. A result that merely prints the four expected lines is not sufficient; it must generalize to the documented inputs and pass independent tests.

## 15. Knowledge assessment (attempt before consulting references)

Answer in your own words. For code-reading questions, predict and explain before executing; for engineering scenarios, specify the contract and failure mode. Do not use AI or copy the guided implementation during this initial assessment.

### Foundational

1. Explain identity versus equality using two equal lists. How does assignment change the object graph?
2. Given `a = [[1]]; b = a.copy(); b[0].append(2)`, predict `a` and explain the effect of replacing `b[0]` afterward.
3. Why is a tuple of mutable lists not deeply immutable?
4. Why may `copy.copy` return the original object for some types? Why is `is not` not a universal copy guarantee?
5. What happens to a self-referencing list when copied by `deepcopy`? Describe the memo's role.
6. If two slots point at the same list, should a deep copy produce two lists? Explain.
7. Why can custom copying hooks introduce security and correctness risks?
8. Describe one appropriate use of `copy.replace` and explain why it does not guarantee recursive isolation.
9. Explain the difference between a strong reference and a weak reference.
10. Why is `del owner` not a general guarantee of immediate object destruction?

### Intermediate

11. Compare an owning dictionary with a `WeakValueDictionary` for storing active objects. Which should retain a cache entry until explicit eviction?
12. Why is calling `ref()` once and retaining its result safer than checking and calling again?
13. Explain what can go wrong when a weakref callback captures the referent in a closure.
14. Why can a weak registry fail to locate a previously registered key even if nothing explicitly removed that key?
15. Explain weak reference support in a normal class versus a class with `__slots__` and no inherited weak support.
16. Is a weakref finalizer a dependable mechanism to close a transaction when a request fails? What would you use instead?
17. A variable has default `idle`, no binding and `.get('fallback')` is called. What is returned, and is a binding created?
18. What information does the token returned by `.set()` preserve? Distinguish `Token.MISSING` and an explicit `None` old value.
19. Explain why `.reset(token)` must be in `finally` and why the token cannot be reused or reset in another context.
20. A copied context contains a list that is also in the parent context. Predict what happens on append, then on rebinding in the copied context.
21. Explain why `copy_context()` can be constant-time without copying all values. Does that guarantee bounded memory?
22. Compare module globals, thread-local storage, function arguments and context variables for request correlation metadata.

### Applied and review

23. Draw the strong and weak references at each point in the guided registry's lifetime. Which object is returned by the single acquisition in `lookup`?
24. Suppose `snapshot()` is accidentally changed to shallow copy. Write a test case that catches the exact nested mutation defect.
25. A registry cap is eight entries. Can its owning application retain 100 templates? Can callers retain 100 reports? Defend your answer.
26. Compute the maximum guided report total and justify the range and length boundaries. What happens if `True` is accepted as a feature value?
27. Design a test that distinguishes an absent request binding from an explicitly bound default after a failed job.
28. Why is copying an open file or network client not equivalent to acquiring an independently owned resource?
29. Two asyncio tasks have separate labels but one mutable list value inherited from the parent. Explain what is isolated and what is shared; design a small deterministic test.
30. Review an AI-generated proposal that replaces `WeakValueDictionary` with `dict`, removes token reset, and uses `copy.copy` for speed. Identify the three contract changes and propose independent evidence for each before approving any optimization.

## 16. Mastery verification, AI-assisted coding and remediation

This lesson is complete for study purposes only when you can defend and reproduce its mechanisms. Suggested instructional rubric (not a formal stage approval): conceptual assessment 30 points (one per question, correct explanation required), guided verification 20 points (both execution modes, correct state traces and independent checks), independent exercises 30 points (graph 8, registry 8, context 8, measurement 6), mini-project 20 points (correctness 8, isolation/restoration 6, validation/testing 4, documentation 2). Aim for at least 85/100 **and** all critical gates below. These are locally chosen learning thresholds, not industry certification. No score is assigned until you submit your actual work.

| Critical gate | Pass evidence |
|---|---|
| No unwanted aliasing | Independent graph/identity tests and post-mutation invariants. |
| Weak ownership understood | No implicit strong ownership; correct miss handling and honest collection observation. |
| Context restoration | Verified success, failure, nested scopes and absent binding. |
| Validation | Explicit exceptions, correct exact types and boundary checks under `-O`. |
| Safety | No reliance on finalization for OS-resource cleanup; no secret logging or arbitrary object hooks. |
| Independent competence | Solve a new small graph or scope problem unaided and explain it. |

If a gate fails, use targeted remediation: redraw alias graphs and repeat with two children; track every strong reference and demonstrate a live and a missing weak lookup; isolate context restoration in a fresh `Context()` before rebuilding nested operations; write a boundary-focused test that fails on a known mutant; reduce a benchmark to ten calls and separate tracing from timing. Retest with a different fixture, not merely the one you memorized. A correct conceptual explanation does not replace execution evidence. If a runtime-specific check cannot be performed, mark it blocked and do not claim full compatibility.

AI may help you review code after an independent attempt, but you remain responsible for verifying its claims. Give it only synthetic fixtures and the exact contract. Ask it to propose a minimal defect hypothesis and a test, not to rewrite the entire module or weaken validation. Inspect changes line by line; verify new imports against the standard library; refuse unrequested dependencies, broad exception suppression, removal of tests, hidden shared globals or private state mutation. Preserve original tests and a holdout fixture. Compare code behavior with a separately reasoned expected model, not just another AI answer. If an agent claims a weak reference guarantees resource cleanup or `deepcopy` is safe for every object, require it to correct that claim. If a proposed optimization changes semantics, reject it unless you explicitly redesign and document the contract. Before accepting the work, implement one alteration without AI and explain the effect on object graphs and bindings.

Evidence record template for your scratch README:

| Field | Your actual record |
|---|---|
| Interpreter, OS, command, date | Fill from runtime, not expectation. |
| Input fixture and expected results | Record before execution. |
| Actual output, exit status and failed cases | Preserve real transcript. |
| Object identity and GC observations | Distinguish live, reclaimed, delayed; do not infer exact timing. |
| Test results (normal and optimized) | Include actual counts and skipped/blocked checks. |
| Independent oracle/holdout | Explain how expected values were calculated without implementation helpers. |
| Mutation detected and correction | Preserve original tests, note failed as well as successful experiments. |
| Remaining limitations | OS/runtime differences, timing, deferred concurrency. |
| Decision and remediation | Explain trade-off, unresolved gaps and next verification. |

## 17. Final reference and progression

| Need | Preferred starting point | Do not confuse with |
|---|---|---|
| Reuse immutable data safely | Ordinary reference, explicit contract | Automatic copy on assignment. |
| Independent outer collection | Shallow copy | Independent nested mutation. |
| Independent bounded ordinary graph | Deep copy, or explicit reconstruction | Full process or security isolation. |
| Modify supported record fields | `copy.replace` (3.13+) | Recursive immutability. |
| Locate an object that another component owns | Weak reference / weak-value registry | Durable cache, lifetime guarantee or close operation. |
| Carry a small current-operation label | `ContextVar` with token restoration | Authorization, distributed propagation or deep-copying context values. |
| Manage acquired resources | Context managers and explicit ownership | Garbage collection or weak finalizers. |

Compatibility summary: `contextvars` entered the standard library in 3.7; the token-as-context-manager syntax requires 3.14, not the 3.13 baseline. `copy.replace` requires 3.13; `weakref_slot` on dataclasses requires 3.11. All executable examples here target 3.13. If using earlier versions, use documented equivalents or record the incompatible example; do not silently change the baseline. GC timing and weakref support for individual implementation-specific types may vary. Task behavior is illustrated with standard asyncio; revisit concurrency and propagation in Module 19. The scope here is ordinary in-process data, not tensor/device copying, thread safety, distributed context propagation, resource-finalization guarantees or sandbox design.

You have completed the conceptual scope when you can answer three questions for any relevant component: **Who owns the object? Which copies or aliases can observe a mutation? Which context binding is restored on exit?** The next scheduled lesson, `18-contextlib-resource-composition-and-cleanup-recipes.md`, extends deterministic context-manager cleanup and composition of several acquired resources. Do not proceed until you have recorded your independent mastery evidence or remediated gaps. The main Module 14 project remains the standard-library file and time toolkit; use these utilities only where the project actually needs them.
