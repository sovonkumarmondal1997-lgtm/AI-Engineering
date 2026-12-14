# 13.14 — Python Object Model and Garbage Collection

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C03-Object-Oriented and Advanced Python Programming/`  
**Module:** `13-Advanced-Python-Data-Model-and-Object-Design/`  
**Subcategory:** `SC05-Memory-Layout-Copying-and-Object-Lifecycle/`  
**File:** `14-python-object-model-and-garbage-collection.md`  
**Scheduled position:** 63/69 (category), 14/20 (module)  
**Baseline:** Python 3.13, standard library only  
**Status:** Review candidate; formal freeze and learner mastery remain separate and pending.

**Original path:** `02-Python Programming & DSA/01-Programming & Computational Thinking/C03-Object-Oriented and Advanced Python Programming/13-Advanced-Python-Data-Model-and-Object-Design/SC05-Memory-Layout-Copying-and-Object-Lifecycle/14-python-object-model-and-garbage-collection.md`

## 1. Purpose, prerequisites and outcomes

Imagine a long-running evaluation worker. It reads a batch of predictions, computes a summary and moves on to the next batch. After several hours its memory usage rises. An engineer adds `del batch` and calls `gc.collect()` after every request. Memory still rises and response latency worsens. What went wrong? Perhaps a global history list still owns every batch, a callback retains the worker, or the operating system reports allocator-reserved memory rather than live Python data. These possibilities require different fixes.

This lesson teaches you to reason about which references keep objects alive, when memory can be reclaimed, and who must release resources. It completes the theoretical topics of Module 13. Lessons 13.12 and 13.13 established storage and object graphs; now we examine the lifetime of those graphs. The upcoming custom collection project uses ownership reasoning to avoid unintended aliases and retained input data. It does not require building a garbage collector or adding finalizers to its collection.

### 1.1 Admission diagnostic

| Prerequisite | Explain before starting | Remediation |
|---|---|---|
| Computer Fundamentals — memory and OS | Distinguish virtual memory, a process and an open file handle. | Review the memory and process-management lessons. |
| M02 — identity, mutability | Draw two names pointing to one list; explain `is` versus `==`. | Revisit aliasing and object identity. |
| M04 — scope and closures | Explain how a closure may preserve an object after a function returns. | Revisit captured variables and lifetime. |
| M06/M09 — cleanup and testing | Write a `try/finally` that cleans up even after an exception. | Review resource management and unit tests. |
| M10/M11 — classes and typing | Distinguish an owning attribute from a nullable interface result. | Review composition and optional types. |
| M12 — resource scopes | Explain when `__exit__` is called and what happens when entry fails. | Revisit context managers and partial acquisition. |
| 13.01, 13.12, 13.13 | Explain creation vs initialization, weakref slots, and a shared cyclic object graph. | Repeat the relevant construction, slot and copy exercises. |

If you cannot explain any row, revisit that topic before undertaking the associated lab. File existence is not evidence of mastery. Toolkit M14 introduces further weakref utilities; M21 owns formal profiling and M27 owns interpreter internals, allocator behavior and free-threading depth. Do not assume these later modules are complete.

### 1.2 Outcomes

After this lesson you should be able to:

- Trace strong and weak references, identify roots and decide whether a graph is reachable.
- Explain why deleting a binding is different from destroying an object, and why a retained reachable object is not reclaimed merely by requesting collection.
- Distinguish language-level lifecycle rules from observations on conventional CPython 3.13 builds.
- Reproduce a bounded reference cycle, observe it using a weak reference and explicitly collect it in a disposable process.
- Interpret `gc` statistics and basic allocation measurements without assuming that a GC count represents bytes or that RSS represents live Python objects.
- Design a non-owning registry and a resource owner with clear, tested lifetime contracts.
- Explain the risks of `__del__`, resurrection and finalizer callback captures; choose explicit cleanup over timing-dependent finalization.
- Diagnose a simple retention defect, repair the ownership policy and defend the repair with tests and measurements.

### 1.3 Environment, safety and learning method

Use a local disposable workspace, a supported Python 3.13 patch release and no third-party dependencies. Run `python --version`, `python -VV`, and `python -c "import platform, sysconfig; print(platform.python_implementation(), sysconfig.get_config_var('Py_GIL_DISABLED'))"`. The latter is a build flag, not a portable Python language feature; `1` means a free-threaded CPython build is supported. Record the actual platform and build. The timing-sensitive observations marked CPython below are intended for the conventional GIL-enabled build, not all Python implementations. Use normal execution (no `-O`), outside a debugger or interactive notebook that might retain objects. Save each fenced Python block in a separate script. Run it with `python script.py`; run the two guided suites with `python lab_a.py -v` and `python lab_b.py -v`.

Predict → draw the reference graph → hand-write → execute → verify → introduce a bounded defect → repair → independently implement a variation. Assertions in demonstrations express test expectations; use explicit exceptions for real input validation. Do not disable collection in a server, change thresholds to optimize an application based on one lesson, inspect unrelated live processes or dump real objects containing secrets. All data are synthetic and in memory. The GC experiments temporarily change settings only inside an isolated process and restore settings with `finally`. Stop experiments if resource usage exceeds the stated bounds. No GPU, remote service, network request or package install is needed.

## 2. Objects, references and reachability from first principles

### 2.1 Vocabulary

| Term | Meaning |
|---|---|
| Object | A runtime entity with identity, type and value. |
| Binding | A name associated with an object. |
| Strong reference | A reference that participates in keeping an object alive. |
| Weak reference | A handle that can observe an object without itself keeping the referent alive. |
| Root | A starting point for reasoning about currently reachable objects, such as an active local, global or runtime-held reference. |
| Reachable | Accessible through a chain of strong references from a live root. |
| Object graph | Objects as vertices and references as directed edges. |
| Cycle | A path of references returning to its starting vertex. |
| Ownership | An engineering agreement about responsibility for retention and release; not a Python keyword or automatic unique-owner rule. |
| Garbage | Objects no longer reachable by the running program through ordinary strong references. |
| Collection | Runtime reclamation of eligible unreachable objects. |
| Finalization | Lifecycle actions associated with an object's impending destruction; not equivalent to releasing all resources at a guaranteed time. |
| Retention defect | An object remains reachable beyond its intended useful lifetime because of unwanted references. |

An object is not a variable. The variable is one route to it. Two names may point to one object, an attribute may point to another object, and a container may hold thousands of references. Assignment usually changes a reference rather than duplicating the referent. `id(x)` is an identity token unique among simultaneously living objects, not a durable database identifier. CPython uses an address as this token; an address may be reused after an object dies. `type(x)` identifies the runtime class; `x == y` tests a value comparison contract whereas `x is y` asks whether there is one object. Mutable objects can change their contents while preserving identity. Normally an object keeps its type, although Python permits certain compatible `__class__` assignments; that is not a lifecycle strategy.

### 2.2 Trace names and container edges

```python
class Record:
    def __init__(self, name: str) -> None:
        self.name = name

first = Record('R1')
alias = first
history = [first]
print(first is alias, history[0] is alias)
del first
print(alias.name)
del alias
print(history[0].name)
history.clear()
print(len(history))
```

Expected output:

```text
True True
R1
R1
0
```

Draw the initial state:

```text
first ──────────┐
alias ──────────┼──> Record R1 ──> 'R1'
history ──> list┘ (element 0)
```

After `del first`, the binding called `first` no longer exists. After `del alias`, the list still contains the record. Only when `history.clear()` removes the last illustrated strong edge is the record eligible for collection (assuming no hidden roots). No line above manually frees a memory address. The lifetime of the string is separate; it may be referenced elsewhere. A `del obj.attr` operation invokes attribute deletion behavior; `del mapping[key]` invokes item deletion behavior. They need not have the same effects as `del name`. Custom hooks may reject deletion or perform other work.

### 2.3 Reachability, cycles and ownership

Consider a parent that holds a child and a child that holds its parent. If a live root points at either, both may remain reachable. A cycle is not intrinsically a defect. If the last outside root disappears, the cycle may become unreachable even though its members still refer to each other.

```text
Live root ──> A ──> B
              ^     |
              └─────┘

Remove outside root:
              A ──> B
              ^     |
              └─────┘   (no strong path from live roots)
```

The ownership question is distinct: should a child keep a parent alive, or only observe it? For a tree with authoritative ownership from parent to child, a weak parent link can express non-owning navigation. For a graph where either object must keep the other usable, strong links may be appropriate. You do not need to eliminate every cycle; you must document how the graph is released and avoid unintended roots.

A conceptual root traversal starts from a set R of roots and marks every vertex reached by following strong edges. In an explicit graph with V vertices and E edges, a depth-first or breadth-first traversal can be O(V + E) time and O(V) auxiliary storage with a visited set. This is a reasoning model, not a claim that CPython's collector runs this exact algorithm or has that cost for every collection. Native references, interpreter stacks, generators, tasks, module globals and debugging tools may be invisible in your source-level sketch. A Python graph can also be reachable from a native extension even when no user-defined variable points at it directly.

### 2.4 Ownership is a contract, not a reference count

For each component ask: Who creates the object? Who may retain it? When is its useful lifetime over? Which operation releases the owning reference? What happens if someone still borrows it? A borrowed Python object can become strongly held by the borrower; documentation does not enforce unique ownership. An API returning an object lets the caller keep it. An API returning a small immutable summary instead avoids extending the lifetime of the entire object graph. Returning a weak reference makes absence part of the interface. A weak reference cannot enforce that nobody else is retaining the object.

Example: a request owns a prediction buffer; an observer receives a score and request ID. If the observer stores the entire buffer in an unbounded diagnostics list, ownership has accidentally expanded. A bounded history of scores is a better contract if only scores are needed. If the history must preserve complete predictions for audit, make that an explicit storage policy, not an accidental in-memory side effect.

## 3. CPython reference counting and cyclic collection

### 3.1 What the language guarantees versus what an implementation does

Python permits reclamation of unreachable objects, not arbitrary destruction of still-reachable objects. There is no portable promise of prompt reclamation when a name goes out of scope. Conventional CPython uses reference counts to release many objects promptly and a separate cyclic collector to find unreachable reference cycles. Some objects are immortal or otherwise handled specially; a free-threaded build may use different reference-counting strategies. Do not use reference-count values for application correctness. Other interpreters may use other collection strategies and delays. The 3.13 standard library documents three collector generations (0, 1 and 2); later version families and builds can change the implementation and thresholds.

| Action | Portable interpretation | Common conventional CPython observation |
|---|---|---|
| `b = a` | Both names refer to the same object. | Reference count of a normal object may increase. |
| `del a` | Remove a binding. | Reference count may decrease. |
| Last ordinary reference disappears | Object may become eligible for reclamation. | A simple noncyclic object is often reclaimed promptly. |
| Last external reference to a cycle disappears | Cycle may be unreachable. | Internal references may keep counts above zero until cyclic collection. |
| `gc.disable()` | Disable automatic cyclic collection in the supported runtime. | Ordinary reference-count deallocation continues. |
| `gc.collect()` | Request a collection using the runtime API. | Eligible tracked cycles may be reclaimed; still-reachable objects remain. |

### 3.2 A relative reference-count experiment

```python
import sys

class Payload:
    pass

x = Payload()
base = sys.getrefcount(x)
y = x
with_alias = sys.getrefcount(x)
del y
end = sys.getrefcount(x)
print(with_alias - base, end - base)
```

Expected on the conventional CPython baseline: `1 0`. `getrefcount` itself temporarily takes a reference, so even for an ordinary object the printed absolute count is not a direct count of your variable names. The experiment compares like-for-like calls for a newly allocated custom object. Interning, immortality, interpreter internals, tracing and free-threading may change counts. No universal count or exact collection timing is asserted. Do not write `if sys.getrefcount(x) == 2: ...` to decide whether it is safe to mutate or release an object.

### 3.3 Why counting alone is insufficient

Imagine two objects A and B and a root pointing to A. A references B; B references A. With the root removed, each still has at least one internal incoming reference. A simple count-only algorithm would fail to free them. CPython's cyclic collector supplements reference counting by identifying unreachable groups among tracked objects. Conceptually it distinguishes references inside a candidate group from references coming from outside it, preserves reachable candidates and can break internal links of an unreachable group. This high-level description avoids relying on exact collector fields or implementation order. Module 27 will address those details.

Run the roadmap experiment in a fresh script with automatic collection disabled only temporarily to make the intermediate state observable:

```python
import gc
import weakref

class Node:
    pass

was_enabled = gc.isenabled()
gc.disable()
try:
    a = Node()
    a.link = a
    ref = weakref.ref(a)
    del a
    print('before explicit collect:', ref() is not None)
    gc.collect()
    print('after explicit collect:', ref() is None)
finally:
    if was_enabled:
        gc.enable()
```

Expected on conventional CPython: both printed Boolean values are `True`. The first condition observes that the self-cycle still exists; it does not save the referent. The second checks that the referent was reclaimed. The weak handle itself stays alive. Automatic collection is restored even if execution fails. This is a controlled observation, not a portable rule that every unreachable cycle survives until an explicit call, or that every `gc.collect()` immediately frees all possible garbage.

Now replace `a.link = a` with `a.link = None`. The object is no longer cyclic, so the first observation typically becomes `False` on the conventional build despite `gc.disable()`. This isolates the difference between reference-count-driven release and automatic cyclic collection. Next create `keep = a` before deleting `a`; even explicit collection should not invalidate a strongly held record. Remove `keep` before rerunning the experiment to observe the now-unreachable cycle. Do not use a global list to store test objects for later inspection.

### 3.4 Generations, scheduling and performance

The documented CPython 3.13 generation model groups tracked objects by survival history. New tracked objects begin in the youngest generation. Surviving objects may move to older generations. Collection frequency is related to allocation/deallocation counts and thresholds rather than directly to available RAM or an exact timer. Many temporary objects die quickly, which motivates looking at younger groups more frequently. `gc.get_stats()` provides cumulative statistics by generation, `gc.get_count()` provides the current counters, and `gc.get_threshold()` reads configured thresholds. None tells you total live bytes or predicts the next collection pause exactly. Do not change thresholds just because the counter is large. Reference-count release can have costs independent of cyclic collection, and a graph may cause a cascade of releases when a root disappears. More frequent collection can add CPU time or latency; less frequent collection may retain unreachable cyclic data longer. The correct decision requires measurement and a workload, not a universal tuning rule.

## 4. Using the `gc` module responsibly

### 4.1 API reference and limitations

| API | Meaning and engineering use |
|---|---|
| `gc.isenabled()` / `enable()` / `disable()` | Query or control automatic cyclic collection. Process/interpreter-wide effects matter. Disabling does not disable all memory reclamation. |
| `gc.collect(generation=2)` | Request collection; in the 3.13 model, 0–2 are supported. Invalid generation raises `ValueError`. Return value counts collected plus uncollectable objects, not bytes. Do not call recursively during collection. |
| `gc.get_stats()` | Cumulative per-generation dictionaries containing collection, collected and uncollectable counts. |
| `gc.get_count()` / `get_threshold()` | Read collector counters and configured thresholds. These are not memory measurements. |
| `gc.set_threshold(...)` | Modify collection scheduling; threshold0 of zero disables automatic collection. Avoid global changes in shared services; restore exact original values in any controlled test that changes them. |
| `gc.is_tracked(obj)` | Whether the object is currently tracked by cyclic GC; not a predicate for whether it is alive or reclaimable. |
| `gc.is_finalized(obj)` | Whether a tracked lifecycle finalization has occurred according to the runtime; useful in resurrection demonstration, not a business status. |
| `gc.get_objects()` | A list of tracked objects (not every live object); the result itself holds strong references. Optional generation selection. |
| `gc.get_referrers(*objs)` | Partial view of GC-aware containers referring to arguments; can include temporary, unreachable or partially constructed objects. Not a complete root enumeration. |
| `gc.get_referents(*objs)` | Objects visited through GC traversal hooks; not necessarily all logical references. |
| `gc.garbage` / `get_debug()` / `set_debug(flags)` | Diagnostics for uncollectable objects and debugging. `DEBUG_SAVEALL` deliberately retains unreachable objects; `DEBUG_LEAK` includes this behavior. |
| `gc.callbacks` | Optional collection-phase hooks; keep them lightweight, do not retain referents or reenter collection, remove callbacks after use. |
| `gc.freeze()` / `unfreeze()` | Runtime GC scheduling tools involving a permanent generation; unrelated to curriculum freeze or immutable objects. Advanced process/runtime tuning is outside this lesson. |

The APIs are useful in a disposable reproduction, not as a default application request path. `gc.is_tracked(1)` can be false while the integer is fully alive. Container tracking may depend on contents and optimizations. `gc.get_objects()` excludes untracked objects; `get_referrers` can omit native references that are not traversed. Printing a full object representation may expose confidential contents, execute arbitrary user-defined `__repr__`, or retain data in logs. Inspect types and bounded synthetic IDs instead of dumping process memory. Avoid keeping diagnostic lists in the same process whose retention you are measuring.

### 4.2 Collection statistics without inventing exact counts

```python
import gc

before = gc.get_stats()
thresholds = gc.get_threshold()
gc.collect()
after = gc.get_stats()
print(len(after), len(thresholds))
print(all(after[i]['collections'] >= before[i]['collections']
          for i in range(len(before))))
print('tracked list:', gc.is_tracked([]))
```

Expected on the selected 3.13 build: `3 3`, `True`, `tracked list: True`. The absolute number collected may differ across runs, because the interpreter and libraries create unrelated objects. Use differences for a controlled workload. Even an increasing collection counter does not prove your retention problem is fixed. A positive collection count may include unrelated garbage and objects not actually reclaimed. The meaningful acceptance condition in a cycle test is the weak handle becoming empty after the controlled graph is no longer strongly reachable, not a hard-coded `gc.collect() == 1`.

### 4.3 Inspecting references without preserving the graph

```python
import gc
import weakref

class Node:
    pass

n = Node()
owner = [n]
observer = weakref.ref(n)
refs = gc.get_referrers(n)
print(any(candidate is owner for candidate in refs))
del refs
# A new diagnostic list would be an additional temporary owner of n.
children = gc.get_referents(owner)
print(any(candidate is n for candidate in children))
del n
owner.clear()
gc.collect()
print(observer() is not None)  # children still holds the object
children.clear()
gc.collect()
print(observer() is None)
```

Expected on the tested conventional build: four `True` lines. The diagnosis itself creates an extra reference. If you retain `children`, the record remains reachable; dropping the original owner is insufficient. Never use diagnostic output as a comprehensive graph of every reference. If a debugger or shell retains the last result, repeat in a fresh standalone script. For realistic incidents, use bounded snapshot data rather than live objects. The next section provides non-owning tools that make this easier.

## 5. Weak references and non-owning relationships

### 5.1 What a weak handle guarantees

A weak reference does not create an ordinary strong ownership edge to its referent. It may still return the referent while the object is alive. After reclamation it returns `None`. The weakness belongs to the handle, not to the object: every other reference still has its ordinary semantics. A weak handle is not a promise that the object will remain alive until your next use. When you need to use it, dereference once and keep that returned reference locally for the duration of the operation.

```text
owner ────────> Record
observer ──> weakref - - -> Record (non-owning edge)
```

```python
import gc
import weakref

class Record:
    def __init__(self, score: int) -> None:
        self.score = score

item = Record(80)
handle = weakref.ref(item)
local = handle()
if local is not None:
    print(local.score)
del item
gc.collect()
print(handle() is not None)  # local now keeps it alive
local = None
gc.collect()
print(handle() is None)
```

Expected on conventional CPython: `80`, `True`, `True`. A separate check and access (`if handle() is not None: handle().score`) has a lifetime gap; a local reference avoids that gap. This is not a synchronization mechanism: the record's mutable fields might still change concurrently. Returning a strong reference also transfers the ability to retain it. A weak reference is suitable for observation, not authoritative storage.

### 5.2 Which objects support weak references?

Most ordinary user-defined class instances support them. Built-in list and dict objects do not directly support weakrefs; certain subclasses can. For a slotted class with no inherited weakref support, include `__weakref__` in the slots if required. For a slotted dataclass, `weakref_slot=True` (with `slots=True`, Python 3.11+) provides that capability. See 13.12 for layout and inheritance restrictions. Do not blindly add slots or assume all types can be weakly referenced. `weakref.ref` raises `TypeError` for unsupported objects.

```python
from dataclasses import dataclass
import weakref

@dataclass(slots=True, weakref_slot=True)
class Meta:
    name: str

m = Meta('synthetic')
print(weakref.ref(m)() is m)
try:
    weakref.ref([])
except TypeError:
    print('list cannot be weakly referenced directly')
```

Expected: `True`, then `list cannot be weakly referenced directly`. The annotation and generated slots do not validate runtime field values or freeze the object. Only design this model if non-owning observation is a requirement.

### 5.3 Weak mappings, callbacks and bound methods

| Mechanism | Appropriate use | Limitation |
|---|---|---|
| `weakref.ref(obj, callback=None)` | Explicit optional observation; useful for lifetime probes. | Callback is not a deterministic release mechanism; keep the handle alive if using its callback. |
| `WeakValueDictionary` | Index objects by stable keys without keeping values alive. | Entries may disappear; keys are still strongly held; not a durable cache. |
| `WeakKeyDictionary` | Associate metadata with externally owned hashable objects. | Values are strongly held; a value referring to its key defeats the weak-key intent. Equal keys may have surprising identity behavior. |
| `WeakSet` | Track live hashable objects without ownership. | Equality/hash requirements apply; membership can disappear with reclamation. |
| `WeakMethod` | Observe a bound method without owning its instance through the method. | May produce `None`; callback callers must tolerate absence. |
| `weakref.proxy` | Attribute access through a non-owning proxy. | Access after collection raises `ReferenceError`; prefer explicit optional handles when absence matters. |

A bound method normally contains a reference to its receiver. A global event bus retaining `subscriber.on_event` can therefore retain the subscriber. A weak reference to a temporary bound-method object is not the same as a weak reference to the subscriber: the method object can disappear even if the subscriber is alive. `WeakMethod` provides a handle that recreates the bound method while its receiver and original function are available. If a callback is required to live as long as the event bus, use explicit registration/unregistration instead. Weak subscriptions trade persistence for non-ownership; they can drop a listener when nobody else owns it.

```python
import gc
import weakref

class Listener:
    def on_event(self) -> str:
        return 'observed'

listener = Listener()
listeners = weakref.WeakValueDictionary()
listeners['a'] = listener
method_ref = weakref.WeakMethod(listener.on_event)
method = method_ref()
assert method is not None
print(method())
del method
# Record only a marker; never close over listener in the callback.
events = []
handle = weakref.ref(listener, lambda _: events.append('gone'))
del listener
gc.collect()
print('a' not in listeners, method_ref() is None)
print(events)
```

Expected on conventional CPython: `observed`, `True True`, `['gone']`. Weakref callbacks receive the weak handle, not a usable referent. Keep callbacks tiny; their exceptions during collection are not propagated normally. A lambda capturing the referent can keep it alive through the callback registration. A weak mapping is not a complete eviction policy: if owners retain thousands of live values, it may grow. Add a bounded key count, a clear miss contract or explicit eviction where required. Hashable weakrefs follow referent equality while live, with special equality behavior after death; they are not a substitute for stable logical IDs. Use exact string keys for the lab, avoiding dependence on referent hashes.

## 6. Finalization, resurrection and resource lifetime

### 6.1 Memory reclamation and resource release are different

`__new__` creates an object; `__init__` establishes its initial state; operations use that state; when appropriate, an explicit operation releases owned resources; eventual runtime reclamation is separate. A closed file object can remain reachable; an unreachable object may not have been reclaimed yet. An OS file descriptor, socket, lock, database transaction, GPU allocation or external service lease has its own ownership and release rules. A Python wrapper can disappear without necessarily releasing a separately owned resource immediately. Do not equate `del model` or `gc.collect()` with a guarantee that GPU memory is returned to the driver. Framework allocators, outstanding operations and other references can retain it. Their details belong to subsequent AI infrastructure and performance modules.

```text
Object lifecycle: create → initialize → usable → unreachable → possible reclamation
Resource contract: acquire → use → close/release (normal or exceptional path)
                                        └── object may remain reachable
```

The preferred resource contract is deterministic under normal Python control flow: explicit `close()`, `try/finally`, `with` or a resource-specific manager. This is not a guarantee against process kill, interpreter crash, power failure or a failed cleanup operation. Recovery of external persistent state requires domain-specific protocols, not GC. Context managers only promise to invoke exit after successful entry in ordinary control flow; if acquisition fails during entry, the entry implementation must clean up what it already acquired.

### 6.2 `__del__` is a finalizer, not a general destructor API

`__del__(self)` may run when the runtime finalizes an instance. Do not use it to perform essential commits, release a lock at an exact time, join a worker, make a network call or update business state. It may run during unrelated execution or shutdown; dependencies may already be unavailable. It may encounter an object whose `__init__` failed partway. Exceptions raised during implicit finalization are reported rather than propagated to the original caller. If a subclass overrides a base finalizer, the base behavior is not automatically chained. Avoid complicated finalizer inheritance altogether. Calling `obj.__del__()` manually is just a method invocation and does not destroy the object or prevent the runtime from later calling it. A safer lifecycle state machine is explicitly owned and tested.

Modern CPython can collect many unreachable cycles containing Python-level `__del__` methods, following the safe-finalization changes in Python 3.4. The outdated blanket rule that any cycle with a finalizer necessarily leaks is incorrect. Special native types, debug flags, resurrection and runtime constraints can complicate collection. Do not infer the order in which different objects' finalizers run.

```python
import gc
import weakref

class Marker:
    def __init__(self, events: list[str]) -> None:
        self.events = events
        self.link = self

    def __del__(self) -> None:
        self.events.append('finalized')

events = []
obj = Marker(events)
ref = weakref.ref(obj)
del obj
gc.collect()
print(ref() is None, events == ['finalized'])
```

Expected on the baseline: `True True`. The event list is a synthetic observation, not a resource-release mechanism. It is external to the finalizer but contains only a string, so it does not revive the object. The demonstration tests one simple graph; it does not promise when finalization happens on another interpreter.

### 6.3 Resurrection awareness

An object may become reachable again if a finalizer publishes a new strong reference to itself. This is called resurrection. It complicates assumptions about initialized state, weak handles, lifecycle transitions and cleanup. Do not design normal systems to resurrect objects. Current CPython calls an implicitly invoked `__del__` only once for a resurrected object; other implementations may differ. A weak reference may already have been cleared during cyclic finalization even if an object is subsequently resurrected; do not assume it becomes valid again. The following experiment intentionally creates one acyclic resurrected object, then removes the rescue reference. It uses no resources or external data.

```python
import gc

rescued = []
class Marker:
    def __del__(self) -> None:
        rescued.append(self)

m = Marker()
del m
gc.collect()
print(len(rescued), gc.is_finalized(rescued[0]))
rescued.clear()
gc.collect()
print(len(rescued))
```

Expected on conventional CPython 3.13: `1 True`, then `0`. A free-threaded or alternative interpreter may differ in timing. Do not use this pattern for object pools, resource renewal or retry mechanisms. Explicit creation of a new object with a valid initial state is clearer. If you see a finalizer appending `self` to a global collection, investigate accidental ownership and retention before tuning the collector.

### 6.4 `weakref.finalize` and avoiding callback captures

`weakref.finalize(obj, func, *args, **kwargs)` registers a function to run when the referent is collected. The returned finalizer has an `alive` flag, can be called explicitly (at most once), can be detached, and normally has an exit-time fallback when `atexit` is true. These semantics are useful for best-effort fallback, not as the main reliable release path. Normal interpreter exit is different from forced termination. A callback must not strongly reference `obj`, directly or through a bound method, closure, argument or another object graph. Otherwise the registration can prevent collection. A common bug is `weakref.finalize(self, self.close)`: the bound method retains `self`. Prefer explicit close and pass only independent cleanup state to any optional fallback. Do not mark failed cleanup as successful merely because a finalizer is no longer alive: its callback may have raised.

```python
import gc
import weakref

class Marker:
    pass

events = []
obj = Marker()
finalizer = weakref.finalize(obj, events.append, 'released marker')
print(finalizer.alive)
finalizer()  # explicit call, not dependent on collection timing
print(finalizer.alive, events)
finalizer()  # no second callback
print(len(events))
del obj
gc.collect()
print(len(events))
```

Expected: `True`, `False ['released marker']`, `1`, `1`. The callback's receiver is the independent event list, not the referent. `finalizer.detach()` cancels a live registration and returns the referent, callback and arguments; holding that tuple can itself retain the object. `peek()` similarly exposes live data without cancelling, so do not keep the result unintentionally. If you need a cleanup protocol that can report errors and retry, build an explicit owner rather than delegating reliability to an at-most-once fallback. Finalizers and weakref callbacks are distinct mechanisms with different lifetime contracts.

## 7. Guided lab A — Bounded non-owning evaluation registry

**Difficulty:** Intermediate. **Estimated study time:** 45–75 minutes. **Prerequisites:** object identity, dictionaries, weak references, validation, optional return types and unit tests. **Tools:** Python 3.13, `weakref`, `gc`, `unittest`, `dataclasses`. No external input or package installation.

### 7.1 Problem and design requirements

An offline evaluation worker owns live evaluation records. A monitoring component needs to look up an existing record by a stable synthetic ID, but must not keep records alive after their owners release them. Design a bounded registry with explicit weak-reference storage. This is not an authoritative database or a durable cache. A lookup may return `None` when the record is absent or reclaimed. A lookup that returns a record makes the caller a temporary strong owner; callers may choose to retain it longer.

Record IDs are exact strings of 1–16 ASCII alphanumeric characters, case-sensitive, without implicit normalization. Scores are exact integers from 0 through 100, excluding bool. Records are frozen dataclasses with weakref support; their immutable scalar fields provide stable lookup identity by ID, not a requirement to hash the weak handle. Frozen fields reject normal assignment, not adversarial low-level mutation. This contract assumes ordinary public-interface use, not a security boundary. Registry capacity is an exact integer 1–64, default 4. Reject a duplicate ID while its record is live, even if it is the identical instance. Before admitting a new unique ID, prune expired entries; if capacity is still full, raise `OverflowError`. `get` removes an expired entry and returns `None`, and returns `None` for a missing valid ID. `remove` deletes the registration and returns whether a registration existed, including an expired entry if it has not yet been pruned. `prune` removes entries whose handles currently return `None`, returning the number removed. Invalid input raises `TypeError` for wrong type or `ValueError` for invalid content/range. The implementation is single-threaded, non-reentrant, trusts its own class implementations and assumes no concurrent changes. Weak-reference death is not a deterministic timer; explicit removal provides predictable registry management. No `gc.collect()` inside registry methods.

```text
Worker ──strong──> Record('R1', 80)
Registry ──> dict['R1'] ──> weakref - - -> Record
Caller = registry.get('R1') ──strong──> Record (while caller keeps it)
```

State contract: `_entries` contains at most capacity keys and stores only weak handles to accepted records. Key equality uses the validated ID, independent of record equality. Invalid operations must not admit a record or replace a live entry; pruning expired entries is intentional maintenance. A full registry with all live entries is unchanged after rejection. Count stored entries rather than promising an exact simultaneous live count. The capacity limits metadata entries, not the referents' memory or the number of objects retained by callers.

### 7.2 Implement and verify

First write the ID validator. Then define the record. Next implement weak storage and lookup; test missing and duplicate IDs while owners remain alive. Add pruning and capacity. Only then test reclamation in the conventional baseline. Predict each expected result before reading the test implementation.

```python
import gc
import unittest
import weakref
from dataclasses import dataclass
from typing import final


def valid_id(value: object) -> str:
    if type(value) is not str:
        raise TypeError('record ID must be str')
    if not 1 <= len(value) <= 16 or not value.isascii() or not value.isalnum():
        raise ValueError('record ID must be 1–16 ASCII alphanumerics')
    return value


@final
@dataclass(frozen=True, slots=True, weakref_slot=True)
class Record:
    record_id: str
    score: int

    def __post_init__(self) -> None:
        valid_id(self.record_id)
        if type(self.score) is not int:
            raise TypeError('score must be int')
        if not 0 <= self.score <= 100:
            raise ValueError('score out of range')


class LiveRegistry:
    def __init__(self, capacity: int = 4) -> None:
        if type(capacity) is not int:
            raise TypeError('capacity must be int')
        if not 1 <= capacity <= 64:
            raise ValueError('capacity out of range')
        self._capacity = capacity
        self._entries: dict[str, weakref.ReferenceType[Record]] = {}

    @property
    def stored_count(self) -> int:
        return len(self._entries)

    def get(self, record_id: str) -> Record | None:
        key = valid_id(record_id)
        ref = self._entries.get(key)
        if ref is None:
            return None
        record = ref()
        if record is None:
            del self._entries[key]
        return record

    def prune(self) -> int:
        expired = [key for key, ref in self._entries.items() if ref() is None]
        for key in expired:
            del self._entries[key]
        return len(expired)

    def register(self, record: Record) -> None:
        if type(record) is not Record:
            raise TypeError('expected Record')
        key = record.record_id
        if self.get(key) is not None:
            raise ValueError('live ID already registered')
        self.prune()
        if len(self._entries) >= self._capacity:
            raise OverflowError('registry full')
        self._entries[key] = weakref.ref(record)

    def remove(self, record_id: str) -> bool:
        key = valid_id(record_id)
        return self._entries.pop(key, None) is not None


class RegistryTests(unittest.TestCase):
    def test_live_lookup_and_missing(self):
        registry = LiveRegistry()
        a = Record('A', 0)
        registry.register(a)
        self.assertIs(registry.get('A'), a)
        self.assertIsNone(registry.get('a'))
        self.assertEqual(registry.stored_count, 1)

    def test_expired_lookup(self):
        registry = LiveRegistry()
        a = Record('A', 100)
        registry.register(a)
        probe = weakref.ref(a)
        del a
        gc.collect()
        self.assertIsNone(probe())
        self.assertIsNone(registry.get('A'))
        self.assertEqual(registry.stored_count, 0)

    def test_borrow_keeps_alive(self):
        registry = LiveRegistry()
        a = Record('A', 5)
        registry.register(a)
        borrowed = registry.get('A')
        del a
        gc.collect()
        self.assertIsNotNone(borrowed)
        self.assertIs(registry.get('A'), borrowed)
        del borrowed
        gc.collect()
        self.assertIsNone(registry.get('A'))

    def test_duplicate(self):
        registry = LiveRegistry()
        a, b = Record('A', 1), Record('A', 2)
        registry.register(a)
        with self.assertRaises(ValueError):
            registry.register(b)
        self.assertIs(registry.get('A'), a)
        self.assertEqual(registry.stored_count, 1)

    def test_capacity_and_pruning(self):
        registry = LiveRegistry(1)
        a, b = Record('A', 1), Record('B', 2)
        registry.register(a)
        with self.assertRaises(OverflowError):
            registry.register(b)
        self.assertIs(registry.get('A'), a)
        self.assertIsNone(registry.get('B'))
        del a
        gc.collect()
        registry.register(b)
        self.assertEqual(registry.stored_count, 1)
        self.assertIs(registry.get('B'), b)

    def test_prune_and_reuse_id(self):
        registry = LiveRegistry(2)
        a = Record('A', 10)
        registry.register(a)
        del a
        gc.collect()
        self.assertEqual(registry.prune(), 1)
        self.assertEqual(registry.prune(), 0)
        b = Record('A', 20)
        registry.register(b)
        self.assertIs(registry.get('A'), b)

    def test_remove_does_not_destroy(self):
        registry = LiveRegistry()
        a = Record('A', 10)
        registry.register(a)
        self.assertTrue(registry.remove('A'))
        self.assertFalse(registry.remove('A'))
        self.assertEqual(a.score, 10)
        self.assertIsNone(registry.get('A'))

    def test_validation(self):
        with self.assertRaises(TypeError):
            Record('A', True)
        for value in (-1, 101):
            with self.assertRaises(ValueError):
                Record('A', value)
        for key in ('', 'A B', 'é', 'A' * 17):
            with self.assertRaises(ValueError):
                Record(key, 1)
        with self.assertRaises(TypeError):
            LiveRegistry(True)
        for cap in (0, 65):
            with self.assertRaises(ValueError):
                LiveRegistry(cap)

    def test_invalid_operation_preserves_live_entry(self):
        registry = LiveRegistry()
        a = Record('A', 1)
        registry.register(a)
        with self.assertRaises(TypeError):
            registry.register(object())
        with self.assertRaises(ValueError):
            registry.get('')
        with self.assertRaises(TypeError):
            registry.remove(3)
        self.assertIs(registry.get('A'), a)
        self.assertEqual(registry.stored_count, 1)

    def test_instance_isolation(self):
        a = Record('A', 1)
        left, right = LiveRegistry(), LiveRegistry()
        left.register(a)
        self.assertIsNone(right.get('A'))
        self.assertEqual(right.stored_count, 0)


if __name__ == '__main__':
    unittest.main()
```

Expected: ten passing tests in the conventional CPython test process. Time and unrelated GC counts are intentionally not asserted. Invalid calls in negative tests intentionally violate annotations; keep those separate from the positive static checker target. Static checker exercise: extract `valid_id`, `Record` and `LiveRegistry` into a module, run the approved checker in strict Python 3.13 mode, and demonstrate that a consumer must handle `Record | None` before using `.score`. Do not claim checker success from a passing runtime suite.

### 7.3 Walkthrough and verification matrix

| Operation | Expected observation | Why |
|---|---|---|
| Register `a` | Count 1, lookup `is a` | Dict stores weak handle, not copy. |
| Register same live ID | `ValueError`, original remains | Stable registration contract. |
| Register distinct live ID at capacity | `OverflowError` | Resource limit does not depend on referent reclamation. |
| Delete owner but keep lookup result | Record still alive | Borrower holds strong reference. |
| Drop all strong references, collect | Weak probe returns `None` | Registry is non-owning. |
| Prune expired keys | Count decreases, repeated prune returns 0 | Metadata cleanup is separate from referent reclamation. |
| Remove live registration | No future lookup, original object remains usable | Remove is not object destruction. |

`get` dereferences once, keeps the result in `record`, and returns it. `prune` builds a bounded list of expired keys before changing the dictionary, avoiding mutation during iteration. The test `test_capacity_and_pruning` intentionally holds `b` alive even before admission. If the test instead wrote `registry.register(Record('B', 2))`, no outside owner would necessarily remain after the call. Such an example would test temporary-object lifetime rather than durable registration.

Complexity under ordinary hash-map assumptions: lookup/removal average O(1) with bounded ID length, registration includes O(k) pruning for k stored entries, and pruning uses O(k) temporary key storage. Registry space O(k), k ≤ 64. Actual hash table worst cases and Python runtime overhead are not constant-size guarantees. No per-entry payload copy or explicit collection happens on the hot path. If many operations require large registries, consider a standard weak-value dictionary with a separately designed capacity policy. Keep resource limits and synchronization requirements explicit.

### 7.4 Independent lab variation and evidence

Without copying the solution, implement an additional `lookup_score` method that returns `int | None` rather than a record. Demonstrate that a returned integer does not preserve the record's lifetime. Add tests for ID length exactly 16, score 0 and 100, same-instance duplicate and expired ID removal. Then deliberately replace the stored weakref with a closure `lambda: record` and rerun the original tests: the closure strongly captures the record, so lifetime tests should fail. Revert the defect; do not weaken the tests. Hint 1: draw the closure's retained state. Hint 2: compare `probe()` after dropping the only external owner. Hint 3: the desired handle must not own its target.

Deliver the handwritten implementation, tests, graph, checker evidence or limitation, test failure before repair, passing result after repair and a short ownership decision. The lab is complete only when you can explain the difference between registration removal, reference lifetime and object reclamation without AI assistance. No real model object or real evaluation data is needed.

## 8. Guided lab B — Explicit resource owner and deterministic cleanup

**Difficulty:** Intermediate to advanced. **Study time:** 45–75 minutes. **Prerequisites:** M06, M12, 13.01, 13.13; exceptions, context managers and object ownership. **Tools:** standard-library `io`, `unittest`, `typing`, `copy` for negative tests. This lab uses an in-memory binary stream, not an actual OS descriptor; its lifecycle mimics an explicitly owned resource without risking real files or network connections.

### 8.1 Problem statement and contract

Build a single-use `EvaluationBuffer` that owns a `BytesIO` stream. The owner may remain referenced long after the stream has been closed. A context block must close the resource on normal return or when the body raises. The object must not rely on `__del__`, weakref callbacks or cyclic collection. Do not expose a mutable raw stream through the public interface. A caller may obtain a small immutable `bytes` snapshot before closure. Snapshots are independent of the stream lifecycle, although Python may internally reuse immutable values.

The proposed constraints are deliberately small: capacity is an exact integer from 1 through 4,096 bytes; each append takes an exact bytes object (empty permitted); no overflow, truncation or implicit conversion. The initial stream is open with length zero. `append` returns the number of bytes appended. `snapshot` returns the current full bytes value. Closed-state operations raise `RuntimeError`; wrong payload type raises `TypeError` when open; a capacity overflow raises `OverflowError` without mutation. `close()` is idempotent for this resource; a closed owner cannot reopen. `__enter__()` returns the same owner, rejects closed or already-entered owners, and `__exit__()` closes without suppressing exceptions. Calling `close` while entered is permitted; exit closes again harmlessly. Nested use of the same owner is explicitly unsupported. No copying or pickling: the stream represents an owned lifetime, not a serializable value model.

```text
new/open ─── enter ───> entered/open
    |                         |
  close                    exit or close
    |                         |
    └────────────> closed <───┘
                       |
                   close (no-op)
```

`entered` tracks whether a context was entered and has not yet exited; after explicit close inside that context the flag is cleared at exit, but the closed stream is never reopened. Single-threaded, cooperative caller scope; no use of private fields, arbitrary method monkey-patching or concurrency. This design intentionally does not support general IO failures or retry semantics beyond `BytesIO`'s normal operations. The constructor validates before acquisition. In a real resource owner whose acquisition spans several operations, use `ExitStack` or try/finally to clean up partial acquisition failures.

### 8.2 Implementation and tests

```python
from io import BytesIO
from typing import Self, Never
from types import TracebackType
import copy
import pickle
import unittest


class EvaluationBuffer:
    def __init__(self, capacity: int) -> None:
        if type(capacity) is not int:
            raise TypeError('capacity must be int')
        if not 1 <= capacity <= 4096:
            raise ValueError('capacity out of range')
        self._capacity = capacity
        self._size = 0
        self._entered = False
        self._stream = BytesIO()

    @property
    def closed(self) -> bool:
        return self._stream.closed

    def _require_open(self) -> None:
        if self.closed:
            raise RuntimeError('buffer is closed')

    def append(self, data: bytes) -> int:
        self._require_open()
        if type(data) is not bytes:
            raise TypeError('expected bytes')
        if len(data) > self._capacity - self._size:
            raise OverflowError('buffer capacity exceeded')
        written = self._stream.write(data)
        self._size += written
        return written

    def snapshot(self) -> bytes:
        self._require_open()
        return self._stream.getvalue()

    def close(self) -> None:
        self._stream.close()

    def __enter__(self) -> Self:
        self._require_open()
        if self._entered:
            raise RuntimeError('nested entry not supported')
        self._entered = True
        return self

    def __exit__(self, exc_type: type[BaseException] | None,
                 exc: BaseException | None,
                 traceback: TracebackType | None) -> None:
        try:
            self.close()
        finally:
            self._entered = False

    def __copy__(self) -> Never:
        raise TypeError('resource owner cannot be copied')

    def __deepcopy__(self, memo: dict[int, object]) -> Never:
        raise TypeError('resource owner cannot be copied')

    def __reduce_ex__(self, protocol: int) -> Never:
        raise TypeError('resource owner cannot be pickled')


class BufferTests(unittest.TestCase):
    def test_normal_exit_with_retained_owner(self):
        owner = EvaluationBuffer(8)
        with owner as active:
            self.assertIs(active, owner)
            self.assertEqual(active.append(b'ab'), 2)
            snapshot = active.snapshot()
        self.assertTrue(owner.closed)
        self.assertEqual(snapshot, b'ab')

    def test_exception_closes_and_propagates(self):
        owner = EvaluationBuffer(8)
        with self.assertRaisesRegex(ValueError, 'body failed'):
            with owner:
                owner.append(b'a')
                raise ValueError('body failed')
        self.assertTrue(owner.closed)

    def test_capacity_and_unchanged_state(self):
        with EvaluationBuffer(3) as owner:
            owner.append(b'ab')
            with self.assertRaises(OverflowError):
                owner.append(b'cd')
            self.assertEqual(owner.snapshot(), b'ab')
            self.assertEqual(owner.append(b'c'), 1)
            self.assertEqual(owner.snapshot(), b'abc')
            self.assertEqual(owner.append(b''), 0)
            with self.assertRaises(OverflowError):
                owner.append(b'd')

    def test_wrong_payload_does_not_mutate(self):
        with EvaluationBuffer(4) as owner:
            owner.append(b'a')
            for invalid in ('b', bytearray(b'b'), 1):
                with self.assertRaises(TypeError):
                    owner.append(invalid)
            self.assertEqual(owner.snapshot(), b'a')

    def test_explicit_close_is_idempotent(self):
        owner = EvaluationBuffer(8)
        owner.close()
        owner.close()
        self.assertTrue(owner.closed)
        with self.assertRaises(RuntimeError):
            owner.append(b'a')
        with self.assertRaises(RuntimeError):
            owner.snapshot()
        with self.assertRaises(RuntimeError):
            with owner:
                self.fail('closed owner must not enter')

    def test_nested_entry_does_not_close_outer(self):
        with EvaluationBuffer(8) as owner:
            with self.assertRaises(RuntimeError):
                with owner:
                    self.fail('nested entry must be rejected')
            self.assertFalse(owner.closed)
            owner.append(b'a')
        self.assertTrue(owner.closed)

    def test_close_inside_context(self):
        with EvaluationBuffer(8) as owner:
            owner.close()
            self.assertTrue(owner.closed)
        self.assertTrue(owner.closed)

    def test_copy_and_pickle_rejected(self):
        with EvaluationBuffer(8) as owner:
            owner.append(b'a')
            for operation in (copy.copy, copy.deepcopy, pickle.dumps):
                with self.assertRaises(TypeError):
                    operation(owner)
            self.assertEqual(owner.snapshot(), b'a')
            self.assertFalse(owner.closed)

    def test_validation(self):
        for value in (True, 1.5, '1'):
            with self.assertRaises(TypeError):
                EvaluationBuffer(value)
        for value in (0, 4097):
            with self.assertRaises(ValueError):
                EvaluationBuffer(value)

    def test_independent_owners(self):
        with EvaluationBuffer(4) as left, EvaluationBuffer(4) as right:
            left.append(b'x')
            self.assertEqual(right.snapshot(), b'')
            right.append(b'y')
            self.assertEqual(left.snapshot(), b'x')
            self.assertEqual(right.snapshot(), b'y')
            left.close()
            self.assertFalse(right.closed)


if __name__ == '__main__':
    unittest.main()
```

Expected: ten passing tests. The suite uses no external pickle data; it only verifies that attempting to serialize the locally created resource owner is rejected. `Never` denotes an operation that cannot return normally; it does not itself prohibit the call at runtime. Positive interface checking belongs in a separate module containing the implementation and legal calls; the negative input tests intentionally violate annotations. `Self` describes the returned owner; `__exit__` returns `None`, so body exceptions are not suppressed.

### 8.3 Execution trace and acceptance criteria

| Action | Owner state | Expected result |
|---|---|---|
| `EvaluationBuffer(3)` | Open, size 0 | No bytes appended. |
| `with owner as active` | Entered/open | `active is owner`. |
| `active.append(b'ab')` | Size 2 | Return 2. |
| `active.append(b'cd')` | Size 2 | Overflow; original contents remain. |
| `active.append(b'c')` | Size 3 | Exactly at capacity, accepted. |
| Body raises | Closed after exit | Same body exception propagates in normal cleanup. |
| `owner.closed` | Closed | Object still reachable, stream no longer usable. |
| Second `close()` | Closed | No-op with `BytesIO`. |

The invariant while open is `0 <= _size <= _capacity` and stream position equals size because the public API only appends. The size counter does not need to be kept current once closed; it is not a public metric. `getvalue()` is logically a snapshot; do not require a specific internal copy implementation. Append of m bytes has work proportional to the bytes processed plus buffer management; worst-case resizing can involve copying existing contents. The cap bounds payload size, not every allocation or snapshot retained by callers. The owner has no control over snapshots after returning them. Explicit cleanup closes only its own stream; a borrower must not close an independently owned shared stream. For general external resources, a failed `close()` may need an explicit retry/failure policy; this lab's `BytesIO` has no exported writable views, so it avoids that specific failure mode.

### 8.4 Guided debugging and independent change

Deliberately change `__exit__` to `return None` without closing the stream. Run the original tests and observe that the owner remains open after both normal and exceptional body exit. Restore `close()` and rerun. Next change the overflow comparison from `>` to `>=` and show that exact capacity is a legal boundary detected by tests. Restore again. Do not change the expected output to accommodate the defect.

Implement a separate higher-level `capture_scores` function that takes an iterable of at most 64 exact integers in 0–100, builds a buffer inside a context, and returns a bounded ASCII bytes snapshot. Select a record delimiter and specify behavior for invalid data; do not silently skip bad data. The caller must not be able to retrieve an open buffer from this interface. Hint 1: validate each number before encoding. Hint 2: a count cap is separate from byte cap. Hint 3: test a deliberately failing iterator and prove that the context exits. Use a fake iterator that raises a known exception and an observation mechanism in a disposable test, not a real service or a finalizer.

Deliver an independent function, normal/invalid/boundary/exception tests, resource state diagram and an explanation of ownership. The two labs have contrasting goals: the registry does not own its referents; the buffer must own and close its resource. Your design must deliberately choose one of those relationships, not accidentally mix them.

## 9. Memory investigation: distinguish retained allocations from leaks

### 9.1 A reproducible investigation sequence

A leak report should state what continues to grow, how measured, and what should have been released. A process's resident set size (RSS) includes many things besides live Python data: native allocations, allocator arenas, shared mappings, caches and runtime overhead. Freed Python objects need not cause a matching immediate fall in RSS. Conversely, a stable RSS can hide churn or a bounded but excessive cache. Do not call `gc.collect()` repeatedly simply to force a graph to vanish. It cannot make an unwanted strong reference disappear.

| Observation | Possible explanation | Next safe check |
|---|---|---|
| Traced live allocations grow with each batch | Retained Python objects, intended cache or history | Compare allocation snapshots at matching workload boundaries. |
| Weak probe remains live after owner release and collection | A remaining strong path, debugger, callback or finalizer resurrection | Audit ownership, simplify a local reproduction. |
| Weak probe dies but RSS remains high | Allocator reuse, native allocation, mappings or other live objects | Compare traced allocations with process metrics; defer allocator profiling. |
| `gc.garbage` grows only with debug save-all | Debug mode itself retains objects | Restore settings and clean experiment-owned references. |
| Handle count grows with stable traced memory | Resource cleanup defect | Verify explicit close/exit and resource-specific metrics. |
| GPU memory stays high | Framework allocator or live tensors/native state | Inspect framework-specific allocated vs reserved metrics in later modules. |

Start with a finite workload and known input sizes. Collect a baseline after imports and setup, repeat a fixed workload, compare the same boundary (for example, after every batch release), identify a growing allocation site, test a hypothesis about ownership, repair that policy, and rerun the same experiment. Use a fresh process for each repetition. Avoid logging full objects or holding diagnostic references after investigation. Snapshot differences reveal allocation locations, not the specific object retaining them. A large allocation site can be intentional; measure the relevant lifecycle boundary before labeling it a leak.

### 9.2 `tracemalloc` experiment — controlled reachable retention

This example compares a retained history with an explicitly released batch. It is an educational measurement, not a general production profiler. Use fresh standalone processes, no tracing environment variables or other profiler, normal Python execution. The payload is synthetic, and there are at most 256 records of 1,024 bytes each per trial. `bytearray(1024)` creates distinct mutable storage, rather than accidentally repeating a single shared literal. A weak probe observes one record. `gc.collect()` is called only at diagnostic boundaries, not in a hot path. The output contains actual numbers for your run; do not memorize them.

```python
import gc
import tracemalloc
import weakref

class Payload:
    def __init__(self) -> None:
        self.data = bytearray(1024)


def measure(n: int) -> tuple[int, int, int, int, bool, bool]:
    if type(n) is not int:
        raise TypeError('n must be int')
    if not 1 <= n <= 256:
        raise ValueError('n out of range')
    if tracemalloc.is_tracing():
        raise RuntimeError('use a fresh process without active tracing')
    history: list[Payload] = []
    gc.collect()
    tracemalloc.start()
    try:
        baseline = tracemalloc.get_traced_memory()[0]
        batch = [Payload() for _ in range(n)]
        probe = weakref.ref(batch[0])
        history.extend(batch)
        del batch
        gc.collect()
        retained = tracemalloc.get_traced_memory()[0]
        alive_with_history = probe() is not None
        history.clear()
        gc.collect()
        released = tracemalloc.get_traced_memory()[0]
        dead_after_release = probe() is None
        peak = tracemalloc.get_traced_memory()[1]
        return (baseline, retained, released, peak,
                alive_with_history, dead_after_release)
    finally:
        history.clear()
        tracemalloc.stop()


if __name__ == '__main__':
    baseline, retained, released, peak, alive, dead = measure(128)
    print('retained delta:', retained - baseline)
    print('released delta:', released - baseline)
    print('peak:', peak)
    print('probe observations:', alive, dead)
    assert alive and dead
    assert retained > released
```

Expected on the conventional baseline: probe observations `True True`, with retained allocation larger than released allocation. Other bytes remain after release (for example, the weak handle, integer measurements and tracing-related allocations); a zero released delta is not required. `get_traced_memory()` returns current and peak traced bytes since tracing began. `tracemalloc` traces allocations in its supported domains; it does not report all native allocation, entire process RSS, GPU memory or ownership. Start it before allocations of interest and stop it when finished. Tracing adds overhead. Record the exact Python patch, build, OS, input size, number of repetitions, tracing configuration, current delta and peak. Negative deltas can occur in other experiments if earlier traced allocations are released. Here the baseline is taken immediately after tracing starts.

Compare n = 32, 128, 256 using the same measurement function in separate processes, three repetitions per size. Report medians and ranges, not an invented constant bytes-per-record. A larger retained delta with larger n supports the predicted allocation scaling; the change when clearing `history` is stronger evidence that this particular list was an owner. The payload alone is n × 1,024 bytes of logical content; Python wrappers, capacity, allocation metadata and diagnostic objects add overhead. The experiment stores O(n) references and payload memory scales with n under the fixed payload-size model. It does not prove the exact complexity of garbage collection. Do not compare the measured peak to steady RSS or extrapolate a reduction to real model-serving infrastructure.

### 9.3 Snapshot comparison exercise

The next short demonstration isolates a known allocation site and shows how to avoid preserving the objects being investigated. A `Snapshot` records allocation metadata, not strong references to all live objects. It still consumes memory and may contain filenames, so keep it bounded and local. Use synthetic data, filter to the current script and avoid dumping other processes.

```python
import gc
import tracemalloc

if tracemalloc.is_tracing():
    raise RuntimeError('use fresh process')
tracemalloc.start()
try:
    before = tracemalloc.take_snapshot()
    data = [bytearray(512) for _ in range(32)]
    during = tracemalloc.take_snapshot()
    del data
    gc.collect()
    after = tracemalloc.take_snapshot()
    # Restrict attention to allocations traced to this script.
    def size(snapshot):
        filtered = snapshot.filter_traces([tracemalloc.Filter(True, __file__)])
        return sum(stat.size for stat in filtered.statistics('filename'))
    print(size(during) > size(before))
    print(size(during) > size(after))
finally:
    tracemalloc.stop()
```

Expected on the tested standalone build: two `True` lines. For further investigation, use `during.compare_to(before, 'lineno')` and `after.compare_to(before, 'lineno')`, but inspect only a few entries from your own script. Distinguish allocated bytes from count and peak from current. Do not draw conclusions from a single arbitrary snapshot during startup. M21 will expand formal profiling, repeatability and measurement uncertainty.

## 10. Engineering design, debugging and applications

### 10.1 Ownership review checklist

| Question | Design response |
|---|---|
| Does the component require authoritative storage? | Strong references or explicit persistent storage; bounded retention and eviction. |
| Does it merely observe externally owned objects? | Weak references with explicit missing-object handling and a metadata bound. |
| Does it own a resource that must be released? | `close()`/context manager and clear failure policy; do not delegate essential correctness to GC. |
| Does it store callbacks? | Explicit subscription tokens and removal, or weak methods if disappearing listeners are acceptable. |
| Does it retain exceptions or tracebacks? | Store a bounded redacted summary; exception tracebacks can reference frames and locals. |
| Does it retain an entire iterable or task result? | Prefer bounded streaming or summary values if requirements allow; review generator closure and cancellation. |
| Does it store object identities persistently? | Use domain-generated identifiers; runtime `id()` may be reused. |
| Does it call collection on every operation? | Remove the automatic tuning assumption; diagnose with a scoped experiment. |

### 10.2 Debugging a callback capture

A typical retention bug looks like this: an object registers a bound method with a process-wide registry, and the registry continues to own that method after the object is no longer needed. Another common example is a closure whose captured variables include a large dataset. Both objects are reachable; cyclic collection will not remove them. Fix the lifecycle contract rather than replacing every reference with a weakref. If the service promises callbacks until explicit unsubscription, the correct design is strong registration and deterministic unregistration. Weak methods would change that contract and might silently drop listeners.

A minimal before/after experiment follows. Here a strong subscription is intentionally retained, then explicitly removed. No automatic unsubscription is implied.

```python
import gc
import weakref

class Listener:
    def notify(self) -> str:
        return 'ready'

bus = {}
listener = Listener()
probe = weakref.ref(listener)
bus['subscription-1'] = listener.notify
del listener
gc.collect()
print(probe() is not None)
bus.pop('subscription-1')
gc.collect()
print(probe() is None)
```

Expected on the conventional baseline: two `True` lines. The returned value from `pop` is discarded; storing it would keep the method alive. A debugger may preserve the result, so execute this in a fresh script. For an optional-observer contract, replace the value with `WeakMethod`, resolve once before invoking, and prune dead subscriptions. For an authoritative bus, retain strongly and expose a `Subscription.close()` operation instead. Decide based on semantics before optimizing.

### 10.3 Systematic investigation of common mistakes

| Symptom or misconception | Investigation | Corrective action |
|---|---|---|
| “`del x` frees x immediately.” | Draw aliases and container paths. | Remove the appropriate owning edge; do not predict exact collection timing. |
| “A cycle is always a leak.” | Find outside strong roots; try a bounded weak-probe experiment. | Preserve valid cyclic graphs; eliminate unwanted ownership, not all cycles. |
| “`gc.collect()` frees my reachable cache.” | Check root path from globals or fields. | Apply explicit eviction, capacity or release. |
| “`gc.disable()` disables all deallocation.” | Compare acyclic and cyclic examples. | Separate automatic cyclic GC from reference-count behavior. |
| “Weakref always returns an object.” | Check `None` handling and retained local references. | Dereference once; handle absence. |
| “A weakref callback can call its object.” | Inspect closure/default args and callback receiver. | Avoid strong captures; use independent cleanup state. |
| “Finalizers always execute at shutdown.” | Examine normal and exceptional paths. | Explicit resource cleanup; no business-critical `__del__`. |
| “An unreachable finalizer cycle cannot be collected.” | Check runtime, debug flags and resurrection. | Reproduce simple cases; do not apply outdated rules universally. |
| “The referrer list proves the complete graph.” | Check tracing and native boundaries. | Treat it as partial evidence and discard the list. |
| “RSS did not fall, so objects are still alive.” | Compare weak probes, traced live memory and native metrics. | Avoid conflating allocator reservation with object reachability. |
| “A slotted class can always be weakly referenced.” | Check weakref slot and base layout. | Provide the supported weakref capability or choose another design. |
| “A finalizer's dead flag proves successful cleanup.” | Examine explicit callback outcome. | Track resource state and exceptions independently. |

### 10.4 Industry applications and scope

Software and backend engineering: review request caches, subscription lifetimes and exception histories. Data engineering: keep batch histories bounded; release file/stream ownership explicitly at pipeline boundaries. DevOps/SRE: distinguish live heap growth from OS-level memory or handle pressure; compare consistent workload checkpoints and expose useful counters, not sensitive object graphs. ML/MLOps: avoid retaining full training/evaluation artifacts in metric accumulators, cached closures and callback history. GenAI and agent engineering: retain only required message summaries, enforce context and session budgets, and close streaming clients explicitly even on cancellation; async mechanics belong to M19. AI infrastructure: distinguish Python wrapper lifetime, native buffers, framework-managed memory and device allocation. None of these examples implies that CPython GC can directly manage external resources, GPU memory or remote leases. Production tuning needs actual workload data, ownership analysis, latency/throughput metrics and the relevant runtime or framework documentation.

A design decision record should state the desired lifetime, owning component, chosen reference strength, expected failure behavior, resource-release method, capacity bound, alternatives and verification plan. For a simple pure transformation, no new object lifecycle abstraction may be needed. For a resource-owning class, the extra state and tests are justified by the need for explicit closure. For a collection value model, immutable backing state and clear copying semantics may suffice. Avoid introducing finalizers, weakrefs and collector tuning merely because they are available.

## 11. Independent programming exercises

These tasks deliberately omit solutions. Use Python 3.13, standard library, local synthetic fixtures, normal execution and independent unit tests. For each exercise, first specify the contract, draw the reference graph, predict behavior, implement without AI, test normal/boundary/failure cases, inject one reversible defect, restore and record evidence. Runtime timing-dependent tests are limited to the conventional CPython baseline; do not present them as portable guarantees. Use exact-type validation at external boundaries and separate positive static fixtures from intentionally invalid runtime tests.

### E1 — Parent-child ownership (foundational)

**Objective:** distinguish strong and weak edges. Implement a `Parent` with at most eight owned children and a `Child` with a non-owning parent handle. Names are exact ASCII strings, 1–16 alphanumerics; duplicate names under one parent rejected. Children may outlive their parent if a caller owns them. `parent_name()` returns the current parent's name or `None`; do not make it responsible for deleting anything. Define and document removal semantics (a removed child should no longer report its former parent, even if the parent remains alive). Validate capacity and types without partial mutation. Use weakref support for the parent.

Test one child, max capacity, duplicate and invalid names, removing a child, retaining a child after parent release and a second independent parent. In a standalone test collect after dropping the final parent owner; verify the weak handle becomes empty. No `__del__`. Hint: choose one strong owner for the child and explicitly reset the child's navigation link when removed. Draw both the attached and detached graph. Expected deliverable: two classes, at least six tests, one graph per state, explanation of O(k) or average O(1) chosen lookup and bounded metadata. Pass only if all contracts are met without using collection to perform business operations.

### E2 — Optional observer list (intermediate)

**Objective:** apply weak methods with explicit subscription semantics. Build an observer list with at most 16 stored registrations of bound instance methods; prune expired entries before admitting new ones. A validated string token identifies each subscription; duplicate live tokens raise a documented exception. Reject non-bound callbacks. A dispatch takes one synthetic integer from 0–100 and returns the results of live observers in registration order. Dead observers are skipped and pruned. Document that callbacks must not mutate the registry during dispatch and that exceptions propagate rather than being silently swallowed; support only this controlled non-reentrant scope. Resolve each weak method once per dispatch. Explicit removal works even when the owner is still alive.

Test two live observers, dead observer after collection, full capacity, missing token, invalid callback, repeated dispatch, exception and state preservation. Hint: `WeakMethod` differs from a plain weakref to a temporary method object; a local bound-method result temporarily owns its instance. Define whether pruning occurs before or after dispatch, then test your choice. Keep callbacks deterministic and synthetic; no background work. Deliver implementation, at least eight tests and an explanation of O(k) traversal under bounded k. Defend why weak subscription is correct here and when it would violate a reliable delivery requirement.

### E3 — Explicitly owned stream (intermediate)

**Objective:** separate object lifetime from resource closure. Implement a single-use owner of `io.StringIO` with a maximum of 256 characters. Accept exact strings, reject overflow atomically, expose a read-only `closed` property and a snapshot value; close on success and body failure, do not suppress exceptions, reject reentry, support idempotent close. Reject shallow/deep copying. Keep it local; do not implement a fallback finalizer. Type hints must express returned text and lifecycle method signatures. Test exact capacity, empty input, invalid type, overflow without mutation, body failure, post-close operations and independent owners. Retain the owner after `with` and show it is closed. Hint: a context manager that returns a value from `__exit__` may suppress exceptions; choose an explicit non-suppressing contract. Deliver class, at least eight independent tests and resource diagram; test the intentionally broken exit method without changing original expectations. Explain how the cap differs from total memory use.

### E4 — Bounded retention investigation (advanced within lesson)

**Objective:** connect reference graphs and measured live allocation. Create a fresh synthetic process that repeatedly constructs batches of up to 64 records, each containing a distinct 256-byte buffer. Run four rounds with a deliberately retaining history, then compare a design storing only bounded scalar summaries. Maximum 256 records per run. Measure at matched post-round checkpoints using `tracemalloc`; record weak probes without keeping referents alive. Use three fresh processes per variant. Compare results, medians and ranges. Clear owned data, stop tracing in `finally` and leave GC settings unchanged. Do not assert exact byte values or interpret RSS as object count. Test count limits and verify that the corrected path preserves the required scalar summaries. Hint: eliminate all accidental locals, loop variables and closure captures before attributing retention to one list. Deliver scripts, raw observations, a graph, one supported inference and at least two limitations. If results contradict the hypothesis, debug rather than hiding them.

## 12. Integrated mini-application — Offline evaluation session lifecycle

**Difficulty:** Advanced integration of current concepts. **Estimated study time:** 2–3 hours after the labs. This is an independent practical specification, not the scheduled Module 13 collection project. Build it in a disposable workspace, without external services or real datasets. It teaches ownership and resource boundaries; the subsequent module project focuses on collection/equality contracts.

### 12.1 Requirements and architecture

Implement `EvaluationSession` as an explicit context-managed owner of live synthetic record objects and a bounded in-memory output stream. A separate `ObserverCatalog` is non-owning and can look up live records by validated ID. `ScoreSummary` contains scalar counts and total scores, not a reference to any record. Use standard-library dataclasses, weakref, io and unittest. Use the lab patterns, but write your own implementation from the contract. No pickle loading, `__del__`, automatic GC tuning, background threads, network or real credentials.

```text
Caller ──> Session ──owns──> records (max 32)
              │
              ├──owns──> stream (max 4096 bytes)
              └──> summary values
ObserverCatalog ──weak──> Record(s)
Caller may explicitly retain a returned record; that extends its lifetime.
```

- IDs: 1–16 ASCII alphanumeric characters, exact str, case-sensitive, unique during a session. Scores: exact int, 0–100 inclusive; reject bool. No more than 32 accepted records. `add(id, score)` returns the accepted record. Reject invalid and duplicate values before changing summary, record collection or output.
- Output: append ASCII lines of the form `ID,score\n`, no other fields; an empty session has an empty stream. Capacity 4,096 bytes. Return a bytes snapshot while open. The maximum line length is 21 bytes, so 32 records fit the cap; still test that the stream owner's own boundary checks work independently.
- Summary: accepted count and total score, with zero as the empty count/total. Return immutable scalar-valued summary. No unbounded list of history records outside the session. A caller may keep a returned summary after closure.
- The catalog stores at most 32 non-owning registrations, supports lookup with optional result and explicit prune, and must not extend record lifetime. Use one catalog per session; it may remain accessible after closure. Session close clears its owned records, closes the stream and leaves the catalog non-owning. Callers can still observe a record they themselves keep alive; catalog absence is not the sole indicator of session closure. Make this distinction explicit.
- Session close is idempotent; reject add/snapshot after close; summary remains readable as a scalar value after close. Context entry is single-use and non-reentrant. Propagate body exceptions. If a real resource could fail during close, a policy would be needed; this lab uses an in-memory stream only. Treat unexpected internal failures as a failed session, close it and propagate rather than claim cross-component transactional atomicity. No arbitrary subclassing or concurrent use is supported.

### 12.2 Build order and verification

1. Write validation and scalar summary model. Establish the ID/score and capacity contracts.
2. Design record owner and weak observer catalog independently. Test ownership and explicit removal.
3. Implement the resource owner. Test normal, exceptional and repeated closure with retained owner.
4. Integrate `add` with prevalidation before normal state changes. Predict outputs before execution; use independent expected strings and counts.
5. Test close behavior with no external borrowers, then with one deliberately retained record. Confirm that collection does not reclaim that borrower-owned record. After release, use a controlled weak probe, not a hard-coded collection count.
6. Inject a bounded defect (catalog stores records strongly or session omits clearing owned records). Run original tests, repair and rerun. Compare one retention measurement using the same bounded workload. Do not claim a production performance improvement from it.

| Acceptance ID | Scenario | Expected behavior |
|---|---|---|
| LIFE-01 | New session | Count 0, total 0, empty snapshot. |
| LIFE-02 | A/0, B/100 | Count 2, total 100, exact `b'A,0\nB,100\n'`. |
| LIFE-03 | Duplicate A or invalid ID/score | Rejected; existing count, total and snapshot unchanged. |
| LIFE-04 | Exactly 32 records, then another | Full set accepted; overflow rejected with no changes. |
| LIFE-05 | Normal context exit with retained session | Closed; operations requiring open state rejected; summary retained. |
| LIFE-06 | Body raises | Close runs, original body exception propagates in tested normal cleanup. |
| LIFE-07 | No caller retains records after close | Weak probes empty after explicit collection on baseline; prune removes expired catalog entries. |
| LIFE-08 | Caller retains one returned record | That record remains observable after session closes; after caller release and collection its probe is empty. |
| LIFE-09 | Repeated close, second session | Repeated close harmless; separate sessions have independent state. |
| LIFE-10 | Deliberate strong catalog or missing release | At least one unchanged lifetime test fails; restored implementation passes. |

### 12.3 Deliverables and boundaries

Proposed working layout (not additions to the curriculum tree): `session.py`, `tests/test_session.py`, `README.md`, `ownership-decision.md`, `evidence.md`. Provide run/test commands, environment, input constraints, public API, normal and failure tests, independent expected results and limitations. Run `python -m unittest discover -s tests -v` from the working directory. If an approved static checker is available, check the implementation and positive fixtures in strict Python 3.13 mode, and document the expected rejected use of an optional lookup result. Do not introduce casts or broad diagnostic suppression to bypass defects. Complexity: expected O(1) dictionary lookup under bounded key assumptions; pruning O(k); output append proportional to encoded line length plus resizing; retained state bounded by session policy but total process memory can include callers' references and snapshots. Security: synthetic IDs only, no object dumps, no resource access outside local memory, no untrusted serialization. This exercise is accepted only after the student implements and independently verifies all acceptance IDs. No completed implementation is provided or implied.

## 13. Knowledge assessment

Answer without code first. Then run a minimal experiment to verify any uncertain prediction. The answer key is a self-review tool, not a substitute for reasoning.

| # | Question |
|---:|---|
| 1 | Distinguish an object, binding, reference and identity. |
| 2 | Why can an object remain alive after one of two names referring to it is deleted? |
| 3 | What is reachability, and which references matter for it? |
| 4 | How does a cycle differ from a retention defect? |
| 5 | What does the language promise about unreachable object reclamation timing? |
| 6 | Explain reference counting and why simple counting cannot reclaim an isolated cycle. |
| 7 | Why is `sys.getrefcount` unsuitable for determining exclusive ownership? |
| 8 | What does `gc.disable()` disable and what does it not disable? |
| 9 | What does `gc.collect()` return, and why is a positive result not proof of bytes freed? |
| 10 | What are the documented 3.13 generations, and why not treat them as universal? |
| 11 | Why does `gc.is_tracked` not indicate whether an object is alive? |
| 12 | How can `gc.get_objects` and `get_referrers` distort a lifetime experiment? |
| 13 | What does `DEBUG_SAVEALL` do, and why is it unsuitable for routine leak monitoring? |
| 14 | What does a weakref return after reclamation, and why dereference once? |
| 15 | When do slots prevent weak references, and how can support be restored? |
| 16 | When would a weak-value registry be wrong for an application? |
| 17 | Why does retaining a bound method retain its receiver? |
| 18 | Why can `weakref.finalize(self, self.close)` defeat collection? |
| 19 | Can a cycle with a Python `__del__` be collected on modern CPython? |
| 20 | What is object resurrection, and why avoid it? |
| 21 | Why is a still-live resource wrapper not proof that its resource is open? |
| 22 | What is the difference between current traced allocation, peak and RSS? |
| 23 | Why might RSS not decrease when a weak probe becomes empty? |
| 24 | What evidence would support the claim that a particular history list caused retention? |

### 13.1 Review answers

1. An object has runtime identity/type/value; a binding links a name to it; a reference is an edge to it; identity distinguishes it from other simultaneously live objects.
2. Both bindings point at the same object; deleting one does not remove the other reference.
3. Reachability means a strong path from live roots; weak handles alone do not maintain ordinary ownership.
4. A cycle is a graph shape; a defect means objects outlive their intended usefulness. A rooted cycle may be intentional, an unrooted one may be collectible.
5. No guaranteed prompt reclamation; do not depend on implementation timing for correctness.
6. Conventional CPython counts references; an isolated cycle can retain internal counts despite no outside root, so cyclic collection is needed.
7. The measurement creates a temporary reference and counts can differ with runtime details, immortal objects and hidden owners. It cannot prove exclusive ownership.
8. Automatic cyclic collection is disabled; ordinary refcount-driven release may continue, and explicit collection is still possible.
9. Count of collected plus uncollectable objects in the requested collection, not memory bytes or an attribution to one graph.
10. 0, 1, 2 in documented 3.13; future versions, implementations and builds can change scheduling and internal representation.
11. Untracked objects can be fully live; tracking concerns participation in cyclic GC.
12. Their returned lists hold strong references, and referrer/referent inspection is incomplete; tracing tools may themselves hold objects.
13. It deliberately retains otherwise unreachable objects for inspection in `gc.garbage`; it changes the phenomenon under observation.
14. `None`; a single dereference produces a local strong reference for subsequent use.
15. A slotted class without inherited or declared weakref capability cannot generally be weakly referenced; declare `__weakref__` where appropriate or use dataclass `weakref_slot=True` with slots.
16. When lookup must guarantee persistent data or a reliable cache hit regardless of other owners.
17. A bound method stores receiver and function; storing the method can keep the receiver alive.
18. The registered callback is a bound method that strongly owns the very referent supposed to become unreachable.
19. Yes, many ordinary Python-level finalizer cycles are collectible; no universal collection-time or order guarantee follows.
20. A finalizer makes the referent reachable again. It complicates invariants and release behavior; use explicit state and new objects instead.
21. Explicit closure is a separate resource state; the wrapper can remain reachable after its resource has been released.
22. Current traced bytes reflect currently tracked allocations, peak is a high-water mark during tracing, RSS measures resident process pages rather than just traced Python allocations.
23. Allocators may retain memory for reuse, other objects or native allocations may remain, and RSS includes unrelated memory.
24. Show the strong path, prove the probe remains alive while the list owns it and disappears after clearing under a controlled baseline, compare matched measurement checkpoints and rerun after repair.

## 14. Mastery gate and reproducible evidence

The following seven proposed gates apply to this lesson, not the entire stage. Pass them independently before claiming mastery. A failed essential test, incorrect ownership contract, resource leak, unsupported timing assertion or missing independent explanation blocks completion. Revisit the smallest prerequisite, fix the defect and rerun the relevant complete suite. An unexecuted activity is not a pass.

| Gate | Required independent evidence |
|---|---|
| G1 — Graph reasoning | Draw alias, rooted cycle, isolated cycle and weak observer; correctly explain the effect of each removed edge. |
| G2 — Runtime reasoning | Reproduce the self-cycle experiment, relative refcount experiment and collector stats; explicitly separate CPython observations from language guarantees. |
| G3 — Non-owning design | Reimplement a bounded registry or optional observer with live, missing, expired, duplicate and capacity tests; explain absence and retention. |
| G4 — Resource design | Implement a context-managed owner with deterministic normal/exceptional closure and retained-wrapper test; distinguish resource state from object lifetime. |
| G5 — Measurement | Run three fresh processes for at least two sizes in the bounded retention experiment; report actual traced bytes, conditions, probe observations and limitations. |
| G6 — Independent correction | Inject a retention or cleanup defect without modifying original tests, observe failure, repair and rerun; explain every code change without AI. |
| G7 — Integration and defense | Complete mini-application acceptance IDs, identify owner/observer/resource boundaries, explain alternatives, answer all missed knowledge questions and resolve prerequisite gaps. |

### 14.1 Evidence template

Use the approved stage template if available; otherwise record the following locally as a proposed lesson-specific evidence format, not a replacement for stage policy.

```text
Lesson: 13.14
Date and environment: Python -VV, implementation, GIL build flag, OS, command
Input: synthetic values, size, repetitions, resource bounds
Hypothesis and independent expected behavior:
Graph before/after removing roots:
Actual outputs and exceptions:
GC settings before/after (if changed):
Tests executed and result; deliberately broken code and failing test:
Restored result; independent explanation of repair:
Memory baseline/current/peak and interpretation:
Checker name/version/configuration and actual output, or unverified:
Known limitations; no inference of portable timing from one environment:
Files/diff and mastery gate evidence:
```

Use version control for small reviewable changes. Avoid recording sensitive objects, file paths outside the workspace, credentials or real user data. If an AI coding tool suggests replacing strong references with weak ones, first explain the requested ownership behavior; test reliable lookup, expiry, duplicate keys and retained caller results independently. Check that it does not conceal failures by removing assertions, deleting tests, adding arbitrary `gc.collect()` loops, swallowing exceptions or adding type ignores. Require a failing test before repair and an unchanged passing test afterward. Use the stage's approved evidence and review standards where available; the lesson itself does not certify stage completion.

### 14.2 Practical limits

All examples use standard-library APIs on the Python 3.13 baseline. `gc.get_stats` and `weakref.finalize` exist from 3.4, `gc.is_finalized` from 3.9, and dataclass weakref slots from 3.11; annotations here use the Python 3.13 syntax and APIs already covered in M11. The current baseline's generation behavior and exact reference counts are implementation-sensitive. If using a different interpreter, run the portable contract tests separately and label lifetime observations as environment-specific. Do not force them to pass by adding arbitrary sleeps or repeated collection loops. For alternative-interpreter studies, document what was observed rather than assuming a defect. The independent exercises and mini-application require learner execution and review; a provided demonstration is not proof of your implementation.

## 15. Summary and next scheduled file

Python objects remain reachable through strong references; bindings, attributes, containers and callbacks can all extend lifetime. A weak reference observes without providing ordinary ownership, and absence must be part of its contract. Conventional CPython's reference counting handles many releases while cyclic GC handles eligible isolated cycles. Neither mechanism is a portable timing guarantee. A `del` statement removes an edge, not a heap object directly. Explicit resource management is required when closure timing matters. Diagnose retention with an ownership hypothesis, a weak probe and bounded allocation evidence; do not mistake collector counts or RSS for live object memory. Keep design simple: own what must persist, observe what need not persist, close what you acquire, and measure before tuning.

This is the final theoretical topic file of Module 13. The next scheduled file is [`../Projects/01-custom-collection-and-equality-contract.md`](../Projects/01-custom-collection-and-equality-contract.md), category position 64/69 and module position 15/20. It will integrate construction, value contracts, hashing, sequence behavior and ownership. Its existence and freeze are not assumed here; proceed only after the applicable curriculum prerequisites and outstanding freeze requirements are addressed.
