# 13.13 — Copying, Pickling and Object Lifecycle Hooks

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C03-Object-Oriented and Advanced Python Programming/`  
**Module:** `13-Advanced-Python-Data-Model-and-Object-Design/`  
**Subcategory:** `SC05-Memory-Layout-Copying-and-Object-Lifecycle/`  
**File:** `13-copying-pickling-and-object-lifecycle-hooks.md`  
**Scheduled position:** 62/69 (category), 13/20 (module)  
**Baseline:** Python 3.13, standard library only  
**Status:** Review candidate; formal freeze and learner completion are separate and remain pending.

**Original path:** `02-Python Programming & DSA/01-Programming & Computational Thinking/C03-Object-Oriented and Advanced Python Programming/13-Advanced-Python-Data-Model-and-Object-Design/SC05-Memory-Layout-Copying-and-Object-Lifecycle/13-copying-pickling-and-object-lifecycle-hooks.md`

## 1. Purpose, prerequisites and learning outcomes

Suppose a data engineer wants to change a dataset configuration for a new experiment without altering the original. An ML engineer wants to save evaluation metadata and restore it tomorrow. Both need to understand the relationships between objects, not merely the values printed by them. A shallow copy may leave two experiments sharing the same mutable list; a naive deep copy may clone an enormous graph; an unsafe deserializer may run arbitrary code. These are distinct engineering problems.

This lesson builds on 13.12 (storage and slots) and 13.01 (construction), consolidates reference semantics from foundational Python, and establishes the ownership and reconstruction reasoning required by 13.14. It does not teach an entire distributed checkpointing platform, framework-specific tensor serialization or the internals of the garbage collector. Module 14 owns general standard-library toolkit depth; Module 15 owns broader binary serialization and archive safety; M21 owns formal performance profiling; M27 owns interpreter internals. The knowledge transfers to the module's custom collection project through explicit copy policies and contract tests, not through a requirement to pickle every collection.

### 1.1 Admission diagnostic

| Previous learning | Explain or demonstrate before starting | Remediation if uncertain |
|---|---|---|
| M02 — identity, mutability, aliasing | Draw `a = []; b = a`; predict what `b.append(1)` changes. | Revisit names and references, list copying and `is`. |
| M04 — arguments and scope | Explain why a function mutating an argument can affect the caller. | Revisit object sharing and mutable defaults. |
| M06/M09 — exceptions and testing | Write a test proving rejected input leaves an object unchanged. | Review specific exceptions, cleanup and assertions. |
| M10 — data modelling | Distinguish a mutable domain object and a frozen dataclass with a list field. | Repeat invariant and dataclass exercises. |
| M11 — typing | Explain why `score: int` does not reject `True` or a string at runtime. | Review static versus runtime validation. |
| 13.01, 13.02 | Explain allocation vs initialization, identity vs equality. | Repeat construction and equality traces. |
| 13.11, 13.12 | Identify where an attribute is stored; explain why a slotted instance may lack `__dict__`. | Review descriptors and slots. |
| M07/M12 — data and resource boundaries | Close an owned resource using `with`; parse a data record without executing it. | Review file I/O and context managers. |

Do not assume these prerequisites were completed merely because their lesson files exist. Where the toolkit and binary serialization modules are scheduled later, the minimum API knowledge is introduced here; return to those owners for the broader material.

### 1.2 Outcomes

You should be able to draw an object graph and distinguish aliasing from reconstruction; predict which references are shared after a shallow or deep copy; implement and test custom copy hooks with correct memo handling; identify objects that must be shared, recreated, omitted or refused; serialize and restore a trusted local object with a versioned state contract; explain when `__init__` is bypassed; distinguish pickle protocol compatibility from application schema compatibility; choose an explicit data-only boundary for external inputs; and defend your choices with independent tests and a written resource-ownership decision.

### 1.3 Environment and study workflow

Use a disposable directory and a supported Python 3.13 patch release. Check `python --version` and `python -c "import platform; print(platform.python_implementation())"`. Save each fenced Python block in its own temporary script and execute it with `python script.py` in normal mode (not `-O`). The guided suites are standalone scripts, run with `python lab_a.py -v` and `python lab_b.py -v`. No external dependency, remote service, GPU, credentials or real dataset is necessary. All pickle payloads in this lesson are constructed locally in the same trusted demonstration. Do not substitute a downloaded artifact, user upload, cached external file or unknown model checkpoint. Do not pass untrusted objects to copy hooks either; hooks are executable Python methods.

Predict the output → draw the graph → hand-write and run → compare identity and values → introduce one controlled bug → demonstrate a failing test → repair → implement an unseen variant without AI. Assertions in demonstrations check observations, not external-input contracts. Use explicit validation and ordinary exceptions in implementations. Static checking is a separate activity using the approved checker from M11. Run positive typed modules and intentionally negative fixtures separately; record the actual tool/version and diagnostics. Do not suppress errors to manufacture a pass.

## 2. References, identity and object graphs

### 2.1 Vocabulary

| Term | Meaning |
|---|---|
| Binding | Association of a name, attribute or collection entry with an object. |
| Alias | Two or more references to the same object. |
| Object graph | Objects as vertices and references between them as directed edges. |
| Root | A reference from which we begin examining a graph, such as a variable. |
| Shared reference | Multiple edges reaching the same vertex. |
| Cycle | A path of references leading back to an already visited object. |
| Shallow copy | A new compound object whose immediate contents normally refer to the original contents. |
| Deep copy | A recursive reconstruction according to the participating objects' copy policies. |
| Memo | Per-copy-pass tracking of objects already encountered or reconstructed. |
| Serialization | Encoding selected data or object structure into a representation that can be stored or transmitted. |
| Deserialization | Interpreting that representation to reconstruct data or objects. |
| Persistent state | The information deliberately preserved across reconstruction. |
| Transient state | Runtime-only information such as a cache or an open resource. |
| Invariant | A condition that must hold whenever an object is available for ordinary use. |

Identity (`is`) answers whether two references reach the same object. Equality (`==`) invokes a value/behavior contract, which a class can customize. A copy can be equal but not identical. It can also be identical when an immutable object needs no replacement or a hook returns the original. Do not infer sharing from printed values, `repr`, or equality. `id` is useful while objects remain alive, not a durable key for storage. Identifiers can be reused after objects cease to exist.

### 2.2 Assignment is not copying

```text
before assignment:              after b = a:
 a ──> dict D                    a ──┐
       tags ──> list L                ├──> dict D ──tags──> list L
                                 b ──┘
```

No new dictionary is created by `b = a`. The names are separate; the object is shared. Mutating the shared dictionary or list can be observed from either name. Rebinding one name does not rebind the other. The same reasoning applies when passing an object to a function, storing it in a class field, or attaching it to an experiment configuration.

### 2.3 Block 1 — Roadmap example, expanded into an identity trace

```python
from copy import copy, deepcopy

a = {'tags': ['x']}
alias = a
b, c = copy(a), deepcopy(a)
assert alias is a
assert b is not a and c is not a
assert b['tags'] is a['tags']
assert c['tags'] is not a['tags']
a['tags'].append('y')
assert b['tags'] == ['x', 'y'] and c['tags'] == ['x']
b['tags'] = ['z']
print(a['tags'], b['tags'], c['tags'])
```

Expected output: `['x', 'y'] ['z'] ['x']`.

Trace: first create D and L; alias points to D. `copy` creates D2 pointing to L. `deepcopy` creates D3 pointing to a new list L3. Appending changes L, which D and D2 observe. Assigning a different list to `b['tags']` changes an edge in D2 only. This is why tests must check references as well as values.

```text
                 original      shallow      deep
root             D             D2           D3
root['tags']     L             L            L3
L after append   ['x','y']     same L       ['x'] in L3
```

### 2.4 Object graphs can have shared paths

A tree has one parent path for each child (except the root). A general object graph can have more than one edge reaching a child. Two fields may point at the same mutable list because they represent two views of the same underlying notes. A good deep copy should preserve this intended internal relationship, not independently copy each field and accidentally split the shared state.

```text
before                            after one deepcopy(root)
 root                              root'
  ├── primary ──┐                   ├── primary ──┐
  └── backup ───┴─> notes           └── backup ───┴─> notes'
```

The new `notes'` should not refer to old mutable `notes`, but both new edges should agree. This is different from two separate calls to `deepcopy(notes)`: each call normally begins an independent pass.

## 3. Shallow copy, deep copy and memoization

### 3.1 API and selection

The standard-library `copy` module implements the public operations `copy.copy(obj)`, `copy.deepcopy(obj, memo=None)`, and (Python 3.13+) `copy.replace(obj, /, **changes)`. In ordinary use, leave the optional memo to the copying machinery; custom deep-copy methods receive it and must propagate it. `copy.Error` is module-specific, but arbitrary exceptions from hooks, allocation, recursion and reconstruction can propagate. Do not catch only one error type and claim all failures are handled.

| Operation | Typical result | Appropriate when |
|---|---|---|
| `b = a` | Another reference to the same object | Intentional shared ownership or a read-only borrowed reference |
| `list.copy()`, `dict.copy()`, `a[:]` | Shallow built-in container copy | Only the top-level structure needs independence |
| `copy.copy(a)` | Usually same-type shallow copy | A class supplies or supports that contract |
| `copy.deepcopy(a)` | Recursive copy according to policies | A bounded mutable graph requires independent state |
| `copy.replace(a, field=value)` | New record with selected fields replaced | A supported value model needs an updated field |
| Explicit constructor / clone method | Domain-defined semantics | Ownership or resources require precise control |

Container methods and slices can lose subclass type or metadata; generic copying normally preserves the type, but hooks may customize it. Neither copy operation promises a different identity for every object. Immutable leaves, functions and classes can be reused. Files, sockets, locks and similar handles may not support copying. Do not use a copy operation as an input validator, synchronization mechanism or security boundary.

### 3.2 Block 2 — Shared children, recursive objects and independent passes

```python
from copy import deepcopy

notes = ['ready']
root = {'primary': notes, 'backup': notes}
root['self'] = root
cloned = deepcopy(root)
print(cloned is root)
print(cloned['primary'] is cloned['backup'])
print(cloned['primary'] is notes)
print(cloned['self'] is cloned)
print(deepcopy(notes) is deepcopy(notes))
cloned['primary'].append('reviewed')
assert notes == ['ready']
assert cloned['backup'] == ['ready', 'reviewed']
```

Expected output (one per line): `False`, `True`, `False`, `True`, `False`.

The graph includes a self-edge. Without memoization a recursive traversal would revisit the root indefinitely until it failed (typically at Python's recursion limit). Conceptually the copying algorithm records a new target before descending to its children. On a later encounter it reuses the recorded target. This solves repeated references as well as cycles for supported types. It does not imply every arbitrarily deep graph can be copied; recursion limits, custom hooks, external state and memory constraints still matter. Avoid raising the recursion limit as a substitute for bounding inputs.

### 3.3 Block 3 — Self-referential list, minimal tracing exercise

```python
from copy import copy, deepcopy

original = []
original.append(original)
shallow = copy(original)
deep = deepcopy(original)
print(shallow[0] is original, shallow[0] is shallow)
print(deep[0] is deep, deep is original)
```

Expected output:

```text
True False
True False
```

The shallow copy points back to the old list, not to itself. The deep copy has a new self-edge. Comparing the two recursive lists by value may fail because the comparison itself can recurse; an identity-based check is the correct oracle for this graph property.

### 3.4 Reasoning about cost

Let V be the number of distinct visited objects, E the number of traversed reference edges, B the amount of leaf payload actually duplicated, and D the recursion depth. Under a simplified model where per-object bookkeeping is constant, custom hooks do no extra work, and repeated references are memoized, deep graph traversal costs O(V + E + B) time and O(V + E + B) new representation in the worst case plus O(V) memo and O(D) stack. The notation treats payload duplication separately; for a flat list of n references the shallow operation needs Θ(n) reference slots and time, but does not duplicate referenced payloads. Assignment of a simple name needs constant work in this model. Hash costs, custom methods, dictionary resizing, allocator behavior and recursion can change the real costs. No universal speed or byte-saving claim follows.

A high-level deep copy of a model wrapper might traverse tensors, indexes, cached batches and log buffers. Sharing immutable parameters or selecting metadata explicitly can be appropriate, but the decision must follow the actual library's ownership and mutation contract. Python's generic copy module is not a model checkpoint format or a guarantee of independent device memory.

## 4. Custom copy policies and object ownership

### 4.1 Hooks and dispatch

An object may implement `__copy__(self)` for shallow operations and `__deepcopy__(self, memo)` for deep operations. Python's copy module handles many built-in types directly and can use registered reduction functions or serialization protocols when custom hooks are absent. Therefore a copy can run a reconstruction hook even when no pickle bytes are written. Do not rely on a universal internal order for arbitrary third-party types. Prefer ordinary copy functions over manually calling dunder methods; the library coordinates tracking and dispatch.

For a user-defined deep-copy method, build the target and register the mapping for `id(self)` before recursing, then pass the **same** memo to each `deepcopy(child, memo)` call. The rest of the memo is internal machinery; do not inspect its unrelated entries, persist it or share it across independent business transactions. Registering early is essential for a cyclic graph; registering after traversing children is too late. If an exception interrupts copying, discard the partial result and memo. A deep copy is not a transaction; custom hooks can have effects that cannot be rolled back.

Design the policy before writing code:

| Field category | Example | Candidate policy |
|---|---|---|
| Immutable value | Tuple of strings, integer limits | Reuse when safe |
| Owned mutable state | Notes, local workflow children | Deep copy with shared memo |
| Intentionally shared dependency | Immutable policy record | Reuse explicitly and document |
| Derived state | Cached summary | Recompute/reset if appropriate |
| External resource | Open file, GPU context, socket | Reject copying or explicitly create a separately owned resource |
| Identity-bearing external entity | Database primary key | Decide whether to keep identity or create a new domain entity; copying is not insert |

A frozen dataclass containing a list is not safe to share merely because it is frozen. Verify the immutability of the reachable fields you intend to share. Inheritance complicates custom hooks: allocating the base type can lose subclass-specific fields, while allocating a subclass without initializing its invariants can be equally wrong. The guided graph model intentionally restricts its supported type; a general reusable hierarchy requires a cooperative copy protocol and subclass tests.

### 4.2 Block 4 — Copy with replacement is not deep copy

```python
from copy import replace
from dataclasses import dataclass, field, replace as dc_replace

@dataclass(frozen=True)
class Config:
    batch: int
    labels: list[str] = field(default_factory=list)

    def __post_init__(self) -> None:
        if type(self.batch) is not int or not 1 <= self.batch <= 64:
            raise ValueError('invalid batch')

base = Config(8, ['test'])
updated = replace(base, batch=16)
other = dc_replace(base, batch=32)
print(base.batch, updated.batch, other.batch)
print(updated.labels is base.labels, other.labels is base.labels)
try:
    replace(base, batch=0)
except ValueError:
    print('invalid replacement rejected')
```

Expected output:

```text
8 16 32
True True
invalid replacement rejected
```

`copy.replace` supports dataclass instances, namedtuple instances and classes implementing `__replace__(self, /, **changes)`. It is not a universal replacement for copying arbitrary objects. Dataclass replacement invokes the initializer, including its generated post-init call when applicable. `init=False` fields are not copied as ordinary constructor inputs and cannot be passed as changes; required `InitVar` arguments may need to be supplied. A custom replacement method defines its own contract, including which fields remain shared. In the example, use an immutable tuple if labels are meant to be shared without mutation. Replacing fields does not automatically clone unchanged nested values.

### 4.3 Block 5 — Refuse unsafe ownership duplication

```python
from copy import copy, deepcopy
from tempfile import TemporaryFile

class Writer:
    def __init__(self, handle):
        self._handle = handle

    def write(self, text: bytes) -> int:
        return self._handle.write(text)

    def __copy__(self):
        raise TypeError('writer cannot be copied')

    def __deepcopy__(self, memo):
        raise TypeError('writer cannot be copied')

with TemporaryFile(mode='w+b') as handle:
    writer = Writer(handle)
    for operation in (copy, deepcopy):
        try:
            operation(writer)
        except TypeError as exc:
            print(str(exc))
    assert writer.write(b'ok') == 2
print(handle.closed)
```

Expected output:

```text
writer cannot be copied
writer cannot be copied
True
```

The context manager, not the writer, owns the file's lifetime. The writer borrows the open handle within that scope. Returning a second writer with shared close authority could produce use-after-close behavior. A separate resource factory would need to specify ownership and rollback if acquisition fails. Do not deep-copy unknown live resources to see if it happens to work. The temporary file above is controlled and automatically closed; no user file is opened or overwritten.

## 5. Serialization, pickle and trust boundaries

### 5.1 Data versus Python object reconstruction

Copying produces another in-memory relationship. Serialization produces a representation, such as a bytes object or text document. Reconstruction may take place in another process or version of a program. Pickle can describe Python-specific object graphs and preserve some sharing and cycles within a serialization pass. It is not a complete snapshot of the interpreter, a portable schema, a safe data-only decoder or a replacement for application transaction logic.

**Security rule: never unpickle data from an untrusted source or data that may have been modified outside a trusted chain.** Loading pickle can call Python functions and import modules during reconstruction, before any application validation. A suffix, checksum, size check, `try/except`, `isinstance` after loading, or `__setstate__` validation is not a defense against code execution. Authentication can provide evidence of origin/integrity only when keys, signer and artifact pipeline are trustworthy; it cannot make malicious or compromised producers safe. Do not construct a restricted unpickler as a beginner security solution. For external input use a data-only format and explicit schema/size validation instead. Even data-only formats can exhaust resources and must be bounded.

The examples use `pickle.dumps` immediately followed by `pickle.loads` of the exact bytes generated in the same local process. No deserialization takes bytes from a command-line argument, uploaded file, network, unknown cache or external checkpoint. The same policy applies to `shelve` and other systems that use pickle internally. Do not pass untrusted Python objects through copy or custom reduction code; the object may already execute hooks.

### 5.2 API reference and compatibility

| API | Result and responsibility |
|---|---|
| `pickle.dumps(obj, protocol=...)` | Encodes a supported object to bytes. May call custom hooks and fail. |
| `pickle.loads(data)` | Reconstructs an object; **trusted bytes only**. Detects stream protocol automatically. |
| `pickle.dump(obj, file, protocol=...)` | Writes to a binary file-like object. Caller owns file lifetime and failure handling. |
| `pickle.load(file)` | Reads from a binary stream; caller establishes provenance and closes it. |
| `pickle.DEFAULT_PROTOCOL` | Default writer protocol; 4 in Python 3.13. |
| `pickle.HIGHEST_PROTOCOL` | Maximum supported by the current interpreter; 5 in Python 3.13. |

Protocol 0 is the original text-oriented encoding; 1 is an older binary format; 2 was introduced in Python 2.3; 3 in Python 3.0 (bytes support); 4 in Python 3.4; 5 in Python 3.8 (including optional out-of-band buffers). Choose a protocol the intended reader supports; a higher number is not a security setting. The protocol specifies the encoding, not your domain fields. Protocol 5 does not automatically guarantee zero-copy transfer or GPU portability. Buffer ownership and external-buffer lifetime require their own contracts and are beyond this exercise.

Pickle references ordinary module-level functions/classes by qualified name rather than storing their implementation source. Their modules and names must still resolve on the reader. Many built-ins and instances with supported state can be serialized. Local functions/classes, lambdas, open file handles and unsupported native objects may fail; some types customize their behavior. Pickling failures may leave a partially written file. Do not overwrite a known-good artifact directly; use a staging file and a separately tested publication policy if persistence is required (later modules own durable atomic writes). `loads` may ignore trailing bytes; it is not an integrity validator. `PicklingError`, `UnpicklingError`, `EOFError`, import errors and other exceptions can occur. Handle the errors relevant to the boundary; never silently replace corrupt state with a successful result.

### 5.3 Block 6 — Trusted round trip, graph sharing and cycles

```python
import pickle

shared = ['tag']
source = {'left': shared, 'right': shared}
source['self'] = source
payload = pickle.dumps(source, protocol=4)
restored = pickle.loads(payload)  # only bytes produced immediately above
print(type(payload).__name__)
print(restored is source, restored['self'] is restored)
print(restored['left'] is restored['right'])
print(restored['left'] is shared)
assert pickle.DEFAULT_PROTOCOL == 4
assert pickle.HIGHEST_PROTOCOL == 5
```

Expected output on the Python 3.13 baseline:

```text
bytes
False True
True
False
```

The encoder tracks references in a memo; reconstruction has corresponding reference relationships. This does not guarantee preserving identity across separate calls or preserving all possible custom objects. An ordinary new list is recreated; functions and classes may resolve to the same existing objects. The protocol assertions are intentionally version-specific. On a later Python version, inspect the constants and record the difference rather than editing away an unexplained failure.

### 5.4 Block 7 — Binary stream ownership

```python
import io
import pickle

with io.BytesIO() as stream:
    pickle.dump({'score': 80}, stream, protocol=4)
    stream.seek(0)
    restored = pickle.load(stream)  # self-generated, same stream
    print(restored)
print(stream.closed)
```

Expected output: `{'score': 80}` then `True` on the next line.

`dump` writes bytes; after writing, the cursor is at the end, so `seek(0)` is necessary to read the same payload. A file-backed variant would use `with open(..., 'wb')` and `with open(..., 'rb')`, but this in-memory lab avoids disk artifacts. Use the actual file API only within a trusted path/provenance policy, not with arbitrary files. Closing the stream is deterministic. Restoring a Python object does not automatically restore the original stream or resource owner.

## 6. Reconstruction hooks and versioned state

### 6.1 Construction is not necessarily initialization

An ordinary class call normally invokes `__new__` and then `__init__` when the returned object is an instance of the class. Typical pickle reconstruction of ordinary instances allocates an instance using a reconstruction mechanism and then applies saved state, without calling the normal initializer. A custom reduction may explicitly choose a constructor callable, so saying `__init__` never runs is also wrong. If validation lives only in `__init__`, state restoration can bypass it. Copy fallback can exhibit the same issue.

```text
ordinary construction:       class call -> __new__ -> __init__ -> usable
common restoration path:     trusted bytes -> resolve type -> allocate -> apply state -> usable
custom reduction:            trusted bytes -> specified callable(args) -> optional state/items -> usable
```

These are conceptual pathways, not exact interpreter call stacks. During reconstruction some attribute hooks can execute before all fields exist. Establish truly necessary early invariants in `__new__` or design attribute access that tolerates incomplete restoration. Do not start I/O, publish the object to a global registry or open a resource from state restoration without an explicit ownership policy.

### 6.2 Block 8 — Default reconstruction and explicit state hooks

```python
import pickle
from copy import copy

trace = []

class Record:
    def __new__(cls):
        trace.append('new')
        return super().__new__(cls)

    def __init__(self):
        trace.append('init')
        self.score = 80
        self.cache = 'derived'

    def __getstate__(self):
        trace.append('getstate')
        return {'score': self.score}

    def __setstate__(self, state):
        trace.append('setstate')
        self.score = state['score']
        self.cache = None

original = Record()
print(trace)
trace.clear()
restored = pickle.loads(pickle.dumps(original, protocol=4))
print(trace, restored.score, restored.cache)
trace.clear()
cloned = copy(original)
print(trace, cloned.score, cloned.cache)
assert original.cache == 'derived'
```

Expected output on the baseline:

```text
['new', 'init']
['getstate', 'new', 'setstate'] 80 None
['getstate', 'new', 'setstate'] 80 None
```

The trace illustrates default reconstruction and fallback for this exact class. It deliberately omits robust domain validation to isolate execution order. Lab B supplies the validated design. Note that shallow copying has invoked serialization-style hooks even though no bytes were created. A newly copied record has its cache cleared; if the contract requires preserving it, implement an explicit copy policy and tests.

### 6.3 State extraction and restoration

`__getstate__(self)` returns the chosen state; the state is itself serialized using the normal protocol. Return a fresh dictionary or immutable snapshot when appropriate; returning or modifying `self.__dict__` carelessly can alter the original object. State need not be a dictionary when `__setstate__` handles it. `__setstate__(self, state)` restores fields and ordinarily returns `None`; it should establish invariants or raise. If a reduction supplies `None` for state, restoration may skip `__setstate__`. Do not rely on it for unconditional initialization. A class without custom hooks has default state rules that depend on its dictionary and slots.

| Layout | Default `object.__getstate__()` (Python 3.11+) |
|---|---|
| No instance dictionary and no slot storage (for example `__slots__ = ()`) | `None` |
| Instance dictionary, no slots | The instance dictionary |
| Slots only | `(None, slot_values_dict)` |
| Dictionary and slots | `(instance_dict, slot_values_dict)` |

Only assigned slots appear in the slot-state mapping. Slot names may be mangled; do not assume private backing names remain stable across a class rename. These are the default extraction rules, not a mandate for every class's wire format. With a custom state hook, restore explicitly, not by blindly updating `__dict__` or assigning every arbitrary key.

### 6.4 Block 9 — Inspect default states without loading unknown data

```python
class Empty:
    __slots__ = ()

class Normal:
    pass

class Fixed:
    __slots__ = ('score', 'optional')

class Hybrid:
    __slots__ = ('score', '__dict__')

normal = Normal()
normal.score = 80
fixed = Fixed()
fixed.score = 80
hybrid = Hybrid()
hybrid.score = 80
hybrid.note = 'local'
for value in (Empty(), normal, fixed, hybrid):
    print(object.__getstate__(value))
```

Expected output:

```text
None
{'score': 80}
(None, {'score': 80})
({'note': 'local'}, {'score': 80})
```

Calling `object.__getstate__` here deliberately inspects the base implementation. It is not necessarily the state returned by a subclass override. Observe that the unassigned slot `optional` does not appear. Changing an ordinary class to a slotted class can affect pickle compatibility even when the public property names are the same. Add migration and round-trip tests before changing layout.

### 6.5 Reconstruction arguments and reduction

`__getnewargs__()` returns a positional argument tuple for `__new__`; `__getnewargs_ex__()` returns `(args, kwargs)` and is useful for keyword-only construction under protocols 2 and newer (including protocols 2 and 3 on modern Python). When both exist, the extended hook takes precedence in that mechanism. This is especially relevant to immutable subclasses, whose underlying value must exist at allocation time. It does not mean arbitrary `__init__` arguments will be replayed automatically.

`__reduce__()` and `__reduce_ex__(protocol)` expose a lower-level reconstruction contract. When supported, pickle prefers the extended variant. A reducer can return a global-name string for certain singleton/global objects, or a tuple containing these positions:

| Position | Purpose |
|---|---|
| 1 | Callable that creates the initial object |
| 2 | Tuple of arguments for that callable |
| 3 (optional) | State to restore |
| 4 (optional) | Iterator of items for append/extend-style reconstruction |
| 5 (optional) | Iterator of key/value pairs for item assignment |
| 6 (optional, since 3.8) | Callable `(obj, state)` taking priority over the object's state setter for that pickle restoration |

Use the high-level state hooks whenever possible. Optional fields have constraints; a pickle reducer is not simply a generic six-position copy-hook contract. Avoid implementing advanced reduction, global `copyreg` registration or custom picklers unless a real interoperability requirement exists. Registration can change behavior for both copy and pickle. Advanced buffer and registry mechanisms are awareness topics, not requirements for the guided implementation.

### 6.6 Block 10 — Immutable construction and deliberate constructor reconstruction

```python
import pickle

class Level(int):
    def __new__(cls, *, value: int):
        if type(value) is not int or not 0 <= value <= 5:
            raise ValueError('level out of range')
        return super().__new__(cls, value)

    def __getnewargs_ex__(self):
        return (), {'value': int(self)}

class Rebuilt:
    calls = 0

    def __init__(self, count):
        type(self).calls += 1
        self.count = count

    def __reduce__(self):
        return type(self), (self.count,)

level = Level(value=3)
for protocol in (2, 3, 4, 5):
    clone = pickle.loads(pickle.dumps(level, protocol=protocol))
    assert type(clone) is Level and clone == 3
print('four Level protocols passed')
item = Rebuilt(2)
result = pickle.loads(pickle.dumps(item, protocol=4))
print(result.count, Rebuilt.calls)
```

Expected output:

```text
four Level protocols passed
2 2
```

`Level` requires a keyword-only argument while creating its immutable integer value. The extended new-arguments hook makes that information available. `Rebuilt` explicitly returns its class as the reconstruction callable, so the initializer runs a second time. The counter is observation-only. Do not let reconstruction trigger billing, training, external registration or resource acquisition by accident. This small example explains why pickle's ability to invoke a callable is fundamental and why validation after loading cannot establish trust.

### 6.7 Compatibility is a layered contract

A supported pickle protocol only establishes that a reader understands the encoding. It does not ensure that the import path still exists, that the class has the same meaning, or that changed fields and invariants are compatible. Consider a score field renamed from `rating` to `score`: old artifacts can be migrated explicitly, or rejected with a useful error. An unknown future version must not be silently interpreted as the current schema.

Define schema version, supported reader versions, exact keys, field types/ranges, default values, migration logic, cache reset policy, and rejection behavior. Test the old and current schemas using independent fixtures. A direct `__setstate__` test simulates the old state, not a real old-version artifact compatibility test; keep those evidence types distinct. For real durable artifacts also test loading trusted files produced by the actual historical writer in an isolated controlled environment. Version fields and migration do not solve untrusted pickle security.

## 7. Guided lab A — Copy-aware snapshot graph

**Difficulty:** intermediate to advanced. **Purpose:** implement a graph-aware copying contract that retains internal aliasing, cycles and an intentionally shared immutable policy. **Prerequisites:** §§2–4, M10 class design and M09 unit tests. **Tools:** Python 3.13, `copy`, `dataclasses`, `unittest`, `typing` only. No serialization or resources in this model.

### 7.1 Requirements and contract

A snapshot node has a `policy` with a nonempty name, an owned mutable notes list, and a list of child nodes. `Policy` is frozen, stores a string only and validates that string. The graph is explicitly mutable during construction. Fields are typed but intentionally public; for this exercise callers must maintain a graph of exact `Snapshot` objects, string notes and valid policies. This is a trusted internal model, not a parser of external inputs. No runtime traversal validating every arbitrary mutation is claimed. The constructor gives each new node separate lists. A shallow copy creates a distinct node but shares both immediate lists and policy. A deep copy clones reachable snapshot nodes and the lists, preserves internal reference topology, shares the immutable policy, and never mutates the source. No copy of a subclass is supported; `@final` signals the static contract and a guard rejects unsupported inherited copy calls at runtime. Use only graphs with at most 32 nodes and modest depth in the exercises (caller-side lab restriction, not an enforced runtime cap).

```text
source                       deep copy
 root -> child               root' -> child'
   |       |                   |        |
   +---- shared notes          +----- cloned notes
   ^       |                   ^        |
   +-------+                   +--------+
             both graphs reference the same immutable Policy
```

Implement allocation first, then verify shallow aliases, then implement memo-aware recursive copying. Do not use recursion without a memo, and do not call `Snapshot.__init__` merely to allocate if that changes copy semantics. The custom hook below allocates a blank instance, records it, then reconstructs fields. If construction grows more complex, revisit invariants and the subclass policy instead of adding unchecked attributes.

### 7.2 Block 11 — Complete guided implementation and tests

Save as `lab_a.py`. The tests are intentionally included in the same temporary script; this does not add a new curriculum file.

```python
from __future__ import annotations
from copy import copy, deepcopy
from dataclasses import dataclass
from typing import final
import unittest

@dataclass(frozen=True)
class Policy:
    name: str

    def __post_init__(self) -> None:
        if type(self.name) is not str or not self.name.strip():
            raise ValueError('nonempty policy name required')

@final
class Snapshot:
    def __init__(self, policy: Policy) -> None:
        if type(policy) is not Policy:
            raise TypeError('Policy required')
        self.policy = policy
        self.notes: list[str] = []
        self.children: list[Snapshot] = []

    def __copy__(self) -> Snapshot:
        if type(self) is not Snapshot:
            raise TypeError('unsupported snapshot subclass')
        clone = object.__new__(Snapshot)
        clone.policy = self.policy
        clone.notes = self.notes
        clone.children = self.children
        return clone

    def __deepcopy__(self, memo: dict[int, object]) -> Snapshot:
        if type(self) is not Snapshot:
            raise TypeError('unsupported snapshot subclass')
        clone = object.__new__(Snapshot)
        memo[id(self)] = clone
        clone.policy = self.policy
        clone.notes = deepcopy(self.notes, memo)
        clone.children = deepcopy(self.children, memo)
        return clone

class SnapshotTests(unittest.TestCase):
    def setUp(self) -> None:
        self.policy = Policy('offline')
        self.root = Snapshot(self.policy)
        self.child = Snapshot(self.policy)
        self.root.notes.append('ready')
        self.root.children.append(self.child)

    def test_constructor_isolation(self):
        self.assertIsNot(self.root.notes, self.child.notes)
        self.assertIsNot(self.root.children, self.child.children)
        self.assertEqual(self.child.notes, [])

    def test_invalid_policy(self):
        with self.assertRaises(ValueError):
            Policy('  ')
        with self.assertRaises(TypeError):
            Snapshot(object())  # intentional runtime-negative call

    def test_shallow_copy_contract(self):
        result = copy(self.root)
        self.assertIsNot(result, self.root)
        self.assertIs(result.policy, self.policy)
        self.assertIs(result.notes, self.root.notes)
        self.assertIs(result.children, self.root.children)
        result.notes.append('shared')
        self.assertEqual(self.root.notes, ['ready', 'shared'])

    def test_deep_owned_fields(self):
        result = deepcopy(self.root)
        self.assertIsNot(result, self.root)
        self.assertIsNot(result.children, self.root.children)
        self.assertIsNot(result.children[0], self.child)
        self.assertIsNot(result.notes, self.root.notes)
        result.notes.append('new')
        self.assertEqual(self.root.notes, ['ready'])

    def test_shared_policy(self):
        result = deepcopy(self.root)
        self.assertIs(result.policy, self.policy)
        self.assertIs(result.children[0].policy, self.policy)

    def test_self_cycle(self):
        self.root.children.append(self.root)
        result = deepcopy(self.root)
        self.assertIs(result.children[1], result)
        self.assertIsNot(result.children[1], self.root)

    def test_two_node_cycle(self):
        self.child.children.append(self.root)
        result = deepcopy(self.root)
        self.assertIs(result.children[0].children[0], result)

    def test_shared_child(self):
        self.root.children.append(self.child)
        result = deepcopy(self.root)
        self.assertIs(result.children[0], result.children[1])
        self.assertIsNot(result.children[0], self.child)

    def test_shared_notes(self):
        self.child.notes = self.root.notes
        result = deepcopy(self.root)
        self.assertIs(result.children[0].notes, result.notes)
        self.assertIsNot(result.notes, self.root.notes)
        result.children[0].notes.append('done')
        self.assertEqual(result.notes, ['ready', 'done'])
        self.assertEqual(self.root.notes, ['ready'])

    def test_independent_passes(self):
        first = deepcopy(self.root)
        second = deepcopy(self.root)
        self.assertIsNot(first, second)
        self.assertIsNot(first.notes, second.notes)
        self.assertIsNot(first.children[0], second.children[0])

if __name__ == '__main__':
    unittest.main()
```

Expected: ten tests pass; timings vary. Run `python lab_a.py -v`. The implementation supports the stated graph domain; it is not a generic graph sanitizer, concurrency-safe snapshot mechanism or deep-freeze system. The `Policy` name is checked rather than normalized; it is the immutable stored value. The type annotations document intended use, while the runtime-negative tests deliberately violate them. For positive checker verification, move just the imports and implementation to a separate temporary file and run your approved strict checker. Do not use `Any` to erase the graph type, or cast the output merely to hide an incorrect hook. A full positive check may require checker-specific support for `object.__new__` inference; resolve any actual diagnostic based on evidence.

### 7.3 Execution walkthrough

Trace `root.children = [child, root]` manually. The root clone R' is allocated and recorded under the original R identity. Its note list is copied and tracked. The children list is traversed with the same memo. The child receives C' and its lists. When the source root is encountered again, the memo resolves the edge to R'. The resulting graph has two new nodes, and the policy is unchanged. If `child.notes` references the root's notes, both new note fields resolve to the same new list. In contrast, `copy(root)` reuses the children list, so a source self-edge still points at the source.

| Case | Independent oracle |
|---|---|
| Two ordinary newly created nodes | Lists have distinct identities |
| Shallow clone | New node, both lists shared |
| Deep clone | New node, owned lists independent of source |
| Two references to one child | One cloned child, not two |
| Cycle | Restored path leads to cloned root |
| Immutable policy | Same policy identity |
| Repeated separate deep-copy passes | No cross-pass mutable aliasing |
| Invalid policy | Explicit error, no usable invalid new node |

### 7.4 Practice, hints and troubleshooting

First hand-write the shallow method; then the deep method. Add a diamond with two children pointing to a shared grandchild and test the actual identity relation. Draw the graph before running. Introduce a defect by changing `deepcopy(self.notes, memo)` to `deepcopy(self.notes)`; the shared-notes test should catch it. Restore the implementation, rerun the unchanged suite. Next omit `memo[id(self)] = clone` in a temporary copy and run the self-cycle test alone; observe failure without increasing recursion limits. Do not keep broken scripts as passing fixtures.

If a source changes when a deep copy is modified, inspect whether a mutable field was assigned directly, or whether the method returned `self`. If repeated children split into independent nodes, check memo propagation. If the graph recurses forever, check the ordering of allocation and memo registration. If subclass fields disappear, honor the declared unsupported subtype boundary rather than silently slicing the class. The copy cost follows graph traversal; test only small graphs. Deliver the script, test transcript, reference diagram, one intentional failure, restored passing suite and a short explanation of ownership. Mastery means you can implement an unseen cyclic graph and justify each shared field without referring to this solution.

## 8. Guided lab B — Versioned evaluation metadata and trusted restoration

**Difficulty:** advanced within this module. **Purpose:** specify an explicit state format, validate reconstruction independently of `__init__`, migrate an old schema, and omit transient cache state. **Prerequisites:** §§5–6, M06 validation, 13.01, 13.06. **Tools:** Python 3.13, `pickle`, `copy`, `unittest`, `typing`. All sample bytes are generated inside the tests; no pickle loader accepting arbitrary files or arguments is part of the implementation.

### 8.1 State and validation specification

Use a `ScoreCard` with a nonempty stripped name (up to 32 characters after stripping, raw input up to 64), exact integer score 0–100 (Boolean excluded), and at most eight tags, each a nonempty trimmed string up to 16 characters (raw up to 32). Preserve tag order and duplicates. Internally store name, score and tags as an immutable tuple with a tuple of tags. The class is mutable only through the supported state-restoration hook; ordinary public properties are read-only. The optional cached summary is derived and reset on restoration. This is not a security or deep-immutability claim for private fields. Use exact built-in containers and primitive types at the state boundary. Define a bounded data shape, not a general nested parser.

| State schema | Exact keys | Migration |
|---|---|---|
| v1 | `version`, `name`, `rating` | Rename `rating` to score; tags become empty |
| v2 | `version`, `name`, `score`, `tags` | Current format; `tags` is a list of strings |
| Other | Unsupported | Reject unknown/missing version or unexpected keys |

Types and ranges are enforced on both ordinary initialization and restoration. Validate all candidate fields before publishing the new `_data` and resetting the cache. A rejected direct restore into an existing object must leave previous data/cache unchanged. A failed unpickle has no usable result returned; that is not a rollback guarantee for arbitrary external side effects. This example has no external side effects. Accept only ordinary dictionary keys of exact string type; check the bounded key count before scanning. Current state output is a fresh mapping and tags list so modification of that output cannot change the source. The transient cache is never emitted.

### 8.2 Block 12 — Complete implementation and unit tests

Save as `lab_b.py`.

```python
from __future__ import annotations
from copy import copy, deepcopy
import pickle
from typing import final
import unittest

Data = tuple[str, int, tuple[str, ...]]

def clean_text(value: object, maximum: int) -> str:
    if type(value) is not str:
        raise TypeError('text required')
    if len(value) > 2 * maximum:
        raise ValueError('raw text too long')
    result = value.strip()
    if not 1 <= len(result) <= maximum:
        raise ValueError('invalid text length')
    return result

def validate(name: object, score: object, tags: object) -> Data:
    normalized = clean_text(name, 32)
    if type(score) is not int:
        raise TypeError('integer score required')
    if not 0 <= score <= 100:
        raise ValueError('score out of range')
    if type(tags) is not list:
        raise TypeError('tags must be a list')
    if len(tags) > 8:
        raise ValueError('too many tags')
    return normalized, score, tuple(clean_text(tag, 16) for tag in tags)

def decode_state(state: object) -> Data:
    if type(state) is not dict:
        raise TypeError('state must be a dictionary')
    if not 3 <= len(state) <= 4:
        raise ValueError('incorrect number of fields')
    if any(type(key) is not str for key in state):
        raise TypeError('state keys must be strings')
    version = state.get('version')
    if type(version) is not int:
        raise TypeError('integer version required')
    if version == 1:
        if set(state) != {'version', 'name', 'rating'}:
            raise ValueError('incorrect v1 fields')
        return validate(state['name'], state['rating'], [])
    if version == 2:
        if set(state) != {'version', 'name', 'score', 'tags'}:
            raise ValueError('incorrect v2 fields')
        return validate(state['name'], state['score'], state['tags'])
    raise ValueError('unsupported state version')

@final
class ScoreCard:
    def __init__(self, name: str, score: int,
                 tags: list[str] | None = None) -> None:
        self._data = validate(name, score, [] if tags is None else tags)
        self._cache: str | None = None

    @property
    def name(self) -> str:
        return self._data[0]

    @property
    def score(self) -> int:
        return self._data[1]

    @property
    def tags(self) -> tuple[str, ...]:
        return self._data[2]

    def summary(self) -> str:
        if self._cache is None:
            self._cache = f'{self.name}: {self.score}'
        return self._cache

    def __getstate__(self) -> dict[str, object]:
        return {'version': 2, 'name': self.name,
                'score': self.score, 'tags': list(self.tags)}

    def __setstate__(self, state: object) -> None:
        candidate = decode_state(state)
        self._data = candidate
        self._cache = None

class ScoreCardTests(unittest.TestCase):
    def setUp(self) -> None:
        self.card = ScoreCard(' sample ', 80, [' test '])

    def test_constructor_ownership(self):
        tags = ['x']
        card = ScoreCard('model', 100, tags)
        tags.append('y')
        self.assertEqual(card.tags, ('x',))
        self.assertEqual((self.card.name, self.card.score, self.card.tags),
                         ('sample', 80, ('test',)))

    def test_state_output_is_independent(self):
        first = self.card.__getstate__()
        self.assertEqual(first, {'version': 2, 'name': 'sample',
                                 'score': 80, 'tags': ['test']})
        tags = first['tags']
        self.assertIsInstance(tags, list)
        tags.append('extra')
        first['score'] = 0
        self.assertEqual(self.card.tags, ('test',))
        self.assertEqual(self.card.score, 80)

    def test_pickle_roundtrip(self):
        self.assertEqual(self.card.summary(), 'sample: 80')
        for protocol in (4, 5):
            with self.subTest(protocol=protocol):
                restored = pickle.loads(pickle.dumps(self.card, protocol=protocol))
                self.assertIs(type(restored), ScoreCard)
                self.assertIsNot(restored, self.card)
                self.assertEqual(restored.__getstate__(), self.card.__getstate__())
                self.assertIsNone(restored._cache)
                self.assertEqual(restored.summary(), 'sample: 80')
        self.assertEqual(self.card._cache, 'sample: 80')

    def test_migrate_v1(self):
        self.card.summary()
        self.card.__setstate__({'version': 1, 'name': ' old ', 'rating': 0})
        self.assertEqual(self.card.__getstate__(),
                         {'version': 2, 'name': 'old', 'score': 0, 'tags': []})
        self.assertIsNone(self.card._cache)
        self.assertEqual(self.card.summary(), 'old: 0')

    def test_restore_blank_instance(self):
        blank = object.__new__(ScoreCard)
        blank.__setstate__({'version': 2, 'name': 'b', 'score': 100, 'tags': []})
        self.assertEqual(blank.summary(), 'b: 100')

    def test_invalid_score_and_atomicity(self):
        self.card.summary()
        before = self.card.__getstate__()
        for value in (-1, 101, True, False, '80', 80.0):
            with self.subTest(value=value):
                state = dict(before, name='changed', score=value)
                with self.assertRaises((TypeError, ValueError)):
                    self.card.__setstate__(state)
                self.assertEqual(self.card.__getstate__(), before)
                self.assertEqual(self.card._cache, 'sample: 80')

    def test_schema_rejections(self):
        for state in (None, {}, {'version': 1, 'name': 'x', 'score': 1},
                      {'version': 3, 'name': 'x', 'rating': 1},
                      {'version': True, 'name': 'x', 'rating': 1},
                      {'version': 2, 'name': 'x', 'score': 1},
                      {'version': 2, 'name': 'x', 'score': 1, 'tags': [], 'extra': 1}):
            with self.subTest(state=state):
                with self.assertRaises((TypeError, ValueError)):
                    self.card.__setstate__(state)
        self.assertEqual(self.card.score, 80)

    def test_tag_limits_and_duplicate_policy(self):
        self.assertEqual(ScoreCard('x', 0, ['x'] * 8).tags, ('x',) * 8)
        for tags in (['x'] * 9, [''], ['x' * 17], [True], 'x', [' ' * 33]):
            with self.subTest(tags=tags):
                state = dict(self.card.__getstate__(), tags=tags)
                with self.assertRaises((TypeError, ValueError)):
                    self.card.__setstate__(state)
        self.assertEqual(self.card.tags, ('test',))

    def test_name_bounds(self):
        self.assertEqual(ScoreCard('x' * 32, 0).name, 'x' * 32)
        for name in ('', ' ' * 65, 'x' * 33):
            with self.assertRaises(ValueError):
                ScoreCard(name, 0)

    def test_copy_fallback_contract(self):
        self.card.summary()
        for operation in (copy, deepcopy):
            result = operation(self.card)
            self.assertIsNot(result, self.card)
            self.assertEqual(result.__getstate__(), self.card.__getstate__())
            self.assertIsNone(result._cache)
            result.__setstate__({'version': 1, 'name': 'other', 'rating': 1})
            self.assertEqual(self.card.summary(), 'sample: 80')

if __name__ == '__main__':
    unittest.main()
```

Expected: ten tests pass. The implementation and the tests intentionally use separate levels of visibility: public properties for ordinary consumers and direct state/cache observation for the explicit serialization contract. Type-check the production implementation separately from negative fixtures and unittest introspection (the latter deliberately include dynamically typed payloads). No production code uses unverified casts or blanket diagnostic suppression. A static checker cannot determine whether a state schema is valid at runtime; the `object` parameters make the boundary explicit. Do not conflate passing these state tests with safe deserialization of attacker-controlled bytes.

### 8.3 Trace and verify restoration

When creating a `ScoreCard`, `validate` returns a tuple after checking every field. The state hook builds a separate mapping with a fresh tags list. Serialization uses that mapping; on restore the ordinary initializer is not required, because `__setstate__` checks the schema, constructs a valid tuple and resets the cache. `summary()` computes a string from valid data on its first use. With v1 state the migration deliberately fills tags with an empty tuple, preserving the old record's semantic meaning. A later v2 round-trip produces v2 state. The direct v1 test proves migration logic but not a real legacy artifact written by a different installed version.

| Scenario | Expected state / failure |
|---|---|
| v2 `name=' sample ', score=80, tags=[' test ']` | `sample`, 80, `('test',)` |
| v1 `name='old', rating=0` | `old`, 0, `()` |
| v2 score 100 | Accepted inclusive boundary |
| v2 score `True` | `TypeError`; no mutation of live object |
| v2 score 101 | `ValueError`; no mutation |
| Extra or missing field | Explicit rejection |
| Unknown integer schema version | Explicit rejection |
| Cached summary during round-trip | Cache not persisted; new instance recomputes |
| Multiple distinct copies | Changes through supported restore do not change the source |

### 8.4 Guided modifications and debugging

Write the state specification on paper before reading the implementation. Build the constructor and direct state tests first; only after these pass add the trusted pickle round-trip. Inspect the expected mapping independent of the encoder; do not compute expected values with the same `decode_state` function you test. Mutate the upper score bound to 99 and verify the boundary test fails. Revert. Remove cache reset in a temporary copy and observe the failing migration test. Revert. Extend test coverage with invalid v1 rating, wrong key type and tag count exactly eight. Do not weaken validation to accept ambiguous coercion. For a missing attribute on restore, inspect the allocation and setter path; for a missing class, check the exact module name and controlled reader environment instead of dynamically importing names from external input. If a cache remains stale, inspect the state commit path.

State restoration is not thread-safe in this class. The data tuple and cache are separate assignments; the documented atomicity concerns rejected validation on a single-threaded existing object, not concurrent readers, transactions or arbitrary failures. Bound the lab to small records and generated bytes. The lab uses no open resources; temporary scripts can be removed after recording evidence. Deliver the tests, actual trace, state diagram, v1/v2 decision record and a negative case leaving state unchanged. Mastery means you can design a new schema and its migration tests independently, and explain why none of this makes untrusted pickle safe.

## 9. Safe interchange and lifecycle boundaries

### 9.1 Block 13 — Explicit data-only input boundary

For exchange between services, prefer a documented schema made from primitive values. JSON does not automatically reconstruct arbitrary Python classes, which is valuable at a trust boundary. It also does not preserve arbitrary reference topology: if two keys point at the same list, encoding them as ordinary arrays loses that shared identity. Cycles cannot be represented as ordinary JSON trees without an explicit reference scheme. JSON object keys are strings and tuples become arrays. A round-trip may change the original Python types. Decide what information must survive; test that contract, not just successful decoding.

This standalone example validates a small score message. It is deliberately simpler than the previous lab, with a different wire contract; it does not claim to implement `ScoreCard`'s complete v2 schema. It rejects duplicate keys (otherwise the default decoder can keep the last value), excessive input size, unexpected keys, invalid score types and ranges. The length cap bounds this small exercise, not the resource budget of a general HTTP server. Keep application-specific limits and transport-level limits in production.

```python
import json

def unique_fields(pairs: list[tuple[str, object]]) -> dict[str, object]:
    result: dict[str, object] = {}
    for key, value in pairs:
        if key in result:
            raise ValueError('duplicate field')
        result[key] = value
    return result

def decode_score(raw: bytes) -> int:
    if type(raw) is not bytes:
        raise TypeError('bytes required')
    if len(raw) > 256:
        raise ValueError('message too large')
    data = json.loads(raw.decode('utf-8'), object_pairs_hook=unique_fields)
    if type(data) is not dict or set(data) != {'score'}:
        raise ValueError('incorrect message fields')
    score = data['score']
    if type(score) is not int or not 0 <= score <= 100:
        raise ValueError('invalid score')
    return score

print(decode_score(b'{"score": 80}'))
for message in (b'{"score": true}', b'{"score": 101}',
                b'{"score": 0, "score": 1}', b'{}', b' ' * 257):
    try:
        decode_score(message)
    except ValueError:
        print('rejected')
```

Expected output: `80` followed by five lines containing `rejected`.

A malformed UTF-8 or JSON message can fail before schema validation; the caller should handle the relevant decoding errors, and reject recursion failures for overly nested input. The accepted exact integer range also excludes non-finite numeric values. The decoder's only explicit hook creates a plain dictionary and checks duplicates. Do not attach hooks that resolve arbitrary class names or execute input strings. Do not convert this example into a general security guarantee: JSON parsing can still consume resources, and the resulting values still need validation. No network service is launched. For trusted local snapshots, keep the pickling and external data-only interfaces separate in code and naming.

### 9.2 Copying, reconstruction and lifecycle

Every new reference can extend an object's reachable lifetime. A shallow copy may retain a large array or file owner that the original root no longer references. A deep copy can create more allocations and cycles. Releasing one name does not remove other roots. Serializing data into bytes can temporarily keep both the original graph and encoded representation alive. Unpickling may allocate a new graph while the bytes remain in memory. Use explicit ownership decisions, clear obsolete caches and discard references when they are no longer needed; never infer immediate reclamation from removing one name.

`__del__` is a finalization hook, not a reliable resource-management protocol. Its timing is not guaranteed by Python; finalizers may run under awkward conditions, and exceptions raised in them cannot be handled like ordinary caller-visible failures. Avoid depending on finalization for closing files, committing writes or freeing external capacity on time. Prefer `with`, `try/finally`, explicit `close` and documented resource owners. A partially initialized object may lack fields a finalizer expects. Do not add a finalizer just to manage object-copying lifecycle. CPython reference counting, cycle detection, weak references and diagnostic tooling receive their dedicated treatment in 13.14. The language does not promise immediate destruction of unreachable objects; even a completed GC cycle does not guarantee reduced process RSS.

### 9.3 Block 14 — Reduction selection and state omission

```python
import pickle

class Count:
    def __init__(self, value: int):
        self.value = value

    def __reduce__(self):
        return type(self), (0,)

    def __reduce_ex__(self, protocol):
        return type(self), (self.value,)

original = Count(7)
clone = pickle.loads(pickle.dumps(original, protocol=4))
print(clone.value)

class NoState:
    def __init__(self):
        self.restored = False

    def __reduce__(self):
        return type(self), (), None

    def __setstate__(self, state):
        self.restored = True

item = pickle.loads(pickle.dumps(NoState(), protocol=4))
print(item.restored)
```

Expected output: `7` and `False` on separate lines.

This deliberately tiny reducer illustrates dispatch and omission, not a recommended domain design. The extended reducer supplies the actual count; the simpler reducer would lose it. `NoState` has an initializer that runs through the specified reconstruction callable, and no state setter call occurs when the state is `None`. A class that depended on `__setstate__` always running would be incorrect under that reduction contract. Prefer clear high-level state hooks with one owner of restoration invariants.

## 10. Engineering analysis, debugging and design review

### 10.1 Choose the smallest correct mechanism

| Requirement | Prefer | Avoid or investigate |
|---|---|---|
| Modify a list of independent immutable values | Shallow container copy | Unnecessary recursive copying |
| Independent mutable experiment configuration | Explicit copy of owned fields or bounded deep copy | Accidental aliases to mutable defaults |
| Adjust an immutable configuration value | Replacement with validated constructor | Treating a frozen wrapper as deeply immutable |
| Snapshot a graph with cycles and shared children | Tested graph policy with memoization | Naive recursive copying of each edge |
| Reuse heavyweight model parameters safely | Explicit documented read-only sharing or framework-provided mechanism | Generic deep copy of unknown device resources |
| Persist small trusted Python-specific metadata | Explicit versioned state; pickle only inside a controlled trust chain | Implicitly persisting private runtime handles |
| Exchange API or externally provided records | Bounded schema-based data-only decoding | Pickle loading, `eval`, arbitrary object factories |
| Durable cross-version model artifacts | Documented framework/schema compatibility and provenance | Assuming protocol number proves portability |

These recommendations are engineering choices, not claims about every library. In software/backend engineering, copy configuration values when request-local mutation must not leak into shared service state. In data engineering, copy only the record fields whose ownership changes; streaming or immutable representations may be preferable to copying a whole dataset. In DevOps and MLOps, use versioned configuration and artifact contracts so deployments can reject incompatible state. In ML, record metadata separately from tensors and device-specific objects. In generative AI and agent engineering, distinguish mutable per-run conversation or tool state from shared prompt policies. Do not deep-copy or pickle active clients, open resources, credentials, entire tool registries or executable model artifacts as a default. AI infrastructure optimizations need framework-specific evidence for copying costs, device allocation and storage formats. This lesson supplies the Python-level reasoning, not those platform guarantees.

### 10.2 Object graph and serialized state are separate design artifacts

Before implementing a snapshot, write two small tables: the in-memory ownership policy (share/clone/recompute/refuse for every field), and the persistence policy (persist/migrate/omit/reconnect for every field). They need not be identical. A copied object can deliberately share an immutable policy object; its persistent representation may contain only the policy's stable name and schema version. If multiple independent processes need to agree on object identity, store a domain identifier with an explicit resolution rule, not `id()`. If an object manages a handle, store enough safe configuration to acquire a new owned resource only at an explicit startup boundary. Never silently restore an open connection from stale state.

### 10.3 Debugging by observation rather than guessing

| Symptom | Diagnostic | Corrective direction |
|---|---|---|
| Original changes after editing a clone | Compare nested `is` relationships; inspect alias edges | Clone owned fields, or document intentional sharing |
| Clone unexpectedly uses extra memory | Identify traversed large graphs and measure controlled workloads | Select metadata; avoid copying giant payloads |
| `RecursionError` on a small cyclic graph | Check whether memo is forwarded and target is registered before recursion | Fix memo policy; do not raise limits |
| Two cloned fields no longer share a child | Compare graph topology before and after; inspect repeated deep-copy calls | Use a common memo for a pass |
| Copy loses subclass data | Examine exact type and extra attributes | Reject unsupported subtypes or design cooperative hooks |
| `AttributeError` after restore | Check state keys, allocation and early attribute hooks | Establish minimal invariants, migrate or reject incomplete state |
| `TypeError` involving `__new__` | Check required allocation arguments | Use appropriate new-arguments hook; test actual protocol |
| Import/name error after trusted restore | Compare historical producer module/class name and reader environment | Use a deliberate migration strategy; never import arbitrary external names |
| Stale cached value | Compare original, saved and restored state | Exclude transient state and reset cache after validation |
| Loading fails partway | Record provenance, encoding version and exception | Treat artifact as invalid; preserve last known-good state |

A useful debugging workflow is reproduce with a tiny graph, write independent identity and value expectations, run the minimal failing test, inspect the hook or state transition, change one responsibility, then rerun the entire relevant suite. Do not replace a failed clone with the original as an exception fallback; that can silently reintroduce shared state. Do not use `vars(clone) == vars(source)` as your only test because state equivalence may mask aliasing, cycles or omitted transient fields. Avoid logging real payloads or secrets while tracing.

### 10.4 Cost and measurement exercise (guided procedure)

For n small independent lists, compare the elapsed time and retained traced memory for shallow copying and deep copying. Create a fresh disposable process for each variant; use the same source construction, n in {100, 500, 1000}, each inner list holding eight small integers. Start `tracemalloc` after the source graph is built, record a baseline, copy once, record current and peak allocation while the result remains reachable, then stop tracing in `finally`. Measure elapsed time separately using `time.perf_counter()` without tracing if the objective is runtime. Repeat each case three times; report median and range, Python implementation/version, workload, and whether the original remains alive. Use the same environment and avoid background tasks when measuring. Compare identity and values before interpreting numbers. Count shared-reference and cycle cases separately; they have different V/E from a flat independent graph. This is an optional guided experiment procedure, not a measured result in this lesson. Reuse the measurement methodology from 13.12; do not copy its slot savings as copying results. `tracemalloc` is not whole-process or device memory; allocator and tracing overhead affect observations. Do not scale past the lab limits for a classroom exercise.

### 10.5 Review and refactor an unsafe design (code-reading exercise)

A developer uses `deepcopy` independently on three fields and then saves `obj.__dict__` as the persisted state. One field is an open resource; two other fields deliberately share a mutable list. The object also stores a cached summary and a token used for external access. Diagnose at least four independent problems before editing code. Separate the ownership table from the persistence schema. Choose a policy for the resource owner (reject copying or explicit independently owned resource), preserve the shared list only within the cloned graph, omit and recompute the cache, exclude credentials from artifacts. Validate before publishing new state. Write tests for the old allowed behavior and the intended contract change. Do not promise backward compatibility if your new state format rejects the old one; either supply a migration or document the break.

When refactoring, evaluate whether a simple immutable value object or explicit clone function can replace custom hooks entirely. Hidden reconstruction behavior is a maintenance cost; ordinary constructors are easier to review when there are no cycles or special identity contracts. Test subclass behavior, migration and resource ownership when a new field is introduced. A failing critical test or unsafe deserialization boundary is a release blocker, not a matter of stylistic preference.

## 11. Independent programming exercises (do not use the guided solutions)

Complete each exercise in a separate temporary script. Baseline Python 3.13; use only standard-library APIs and normal execution mode. Do not create new curriculum directories. Use synthetic bounded data, no credentials, real model weights or downloaded serialized objects. Each exercise has a success oracle and explicit rejection policy. Attempt first without AI, then use graduated hints only if needed. Keep your first attempt and failing test transcript; repair rather than deleting tests. If static checks are part of your approved environment, check the positive implementation separately and report negative fixtures independently. No complete solutions are provided here.

### Exercise 1 — Independent experiment parameters (foundational)

**Objective/prerequisites:** apply §§2–3 and M02 identity semantics to a nested configuration. **Problem:** an experiment template contains a model name and a mutable list of preprocessing dictionaries. One worker may append a preprocessing step and edit another without affecting the original. Implement a typed `clone_for_experiment(template)` function with an explicit copy policy. Accept a trusted in-memory dictionary of the prescribed shape: `name` string, `steps` list (at most 16), each step a dictionary with `op` nonempty string and `enabled` exact Boolean. Reject other shapes with `ValueError` or `TypeError`; do not mutate the input on rejection. Name must be nonempty and at most 32 characters; operation name at most 16. Reject unexpected keys. No cycles are admitted in this shape (only primitive leaves). Use an independent nested copy, preserving step order and duplicate values. If the same step dictionary occurs twice, both new positions must refer to the same cloned dictionary. You may choose selective construction with memo or the generic deep-copy operation after validation.

Example: two positions refer to one step `{'op': 'scale', 'enabled': True}`. The returned configuration has two references to a new step; modifying `enabled` through one new reference affects the other new reference but not the original. Cases: empty step list, 16 steps, 17 steps, missing `enabled`, wrong Boolean type, shared step, independent passes. **Hint 1:** draw the edges first. **Hint 2:** validate exact shape before copying, and distinguish a shared reference from an equal but independent dictionary. **Cost:** linear in bounded number of step entries and field lengths. **Evidence/acceptance:** own function, at least six tests including a sharing and invalid-state test, graph diagram, no source mutation, explanation of the decision not to serialize. Confirm cleanup of temporary scripts after recording results.

### Exercise 2 — Copy-aware linked task graph (intermediate)

**Objective/prerequisites:** §§3–4, lab A, class design and typed lists. **Problem:** implement a `TaskNode` with an immutable string identifier, mutable list of dependency nodes and a mutable list of attempt numbers. Implement shallow/deep hooks. Constructor validates identifier (1–16 non-whitespace characters), and creates independent lists. The caller maintains valid internal graph entries; attempt numbers are nonnegative integers. Graph limits for this exercise: at most 24 nodes, no more than 32 edges, no external resources. Support exact class instances only and document subclass policy. Deep-copy semantics preserve cycles, diamond sharing and shared attempt-list aliases but not any mutable alias to the source; shallow copies share both lists. Expose explicit tests for a self-edge, a two-node cycle, two distinct nodes with the same identifier, a shared grandchild, and two nodes sharing attempts. Distinguish object identity from identifier equality: equal identifiers are not grounds for collapsing nodes.

**Example:** root dependencies A and B both depend on C; after deep copy their C references must be identical to each other, not the source C. **Hints:** allocate a blank object; record original identity before traversal; use the same memo when copying both lists. **Safety/cost:** small graph only, no recursion-limit modifications, no serialization. **Evidence:** independent implementation, at least seven tests, graph diagram and explanation of worst-case costs in V/E/B, one defect-injection test and restored suite. Pass only if a newly introduced duplicate-node or aliasing bug is detected.

### Exercise 3 — Versioned dataset manifest (advanced)

**Objective/prerequisites:** §§5–6, lab B and validation. **Problem:** design `DatasetManifest` storing `dataset_id` (1–24 trimmed characters), `rows` (integer 0–10,000 excluding bool), and `format` (`csv` or `jsonl`). v1 state has `version`, `id`, `count`; migrate to the current v2 keys `version`, `dataset_id`, `rows`, `format` using default `csv`. v2 output is exact keys and fresh primitive values. Reject all unsupported versions, missing/extra fields and invalid types, with an informative error. Keep a runtime-only derived display string, exclude it from persisted state and invalidate it upon successful restore. Constructor and restoration must enforce the same rules. Use only locally constructed trusted bytes for a v2 round-trip. Simulate v1 via direct hook invocation and clearly label that as a state migration test rather than historical pickle compatibility. No external pickle loading API.

**Example:** v1 `id=' demo ', count=42` becomes v2 `dataset_id='demo', rows=42, format='csv'`. **Hints:** define a pure validation function first, then construct/commit only after all fields pass. Test through a blank allocation to prove `__init__` is not required by the restore path. **Boundary cases:** row 0, 10,000, 10,001, `True`, unknown version, missing format, nonempty cache, failed direct restore. **Evidence:** state schema, typed implementation, at least ten tests, expected/actual results, rejection preserving old state and cache, trusted provenance note and one migration limitation. Pass if a valid old state is converted and invalid input does not publish a partial state.

### Exercise 4 — Data-only transport and resource owner (engineering review)

**Objective/prerequisites:** §§4.3, 5.1, 9 and M06 cleanup. **Problem:** an application stores a `FileReport` that writes synthetic result rows to an open stream. The application needs a separate shareable configuration, not a clone of the writer. Implement a `ReportConfig` immutable value model with `title` nonempty trimmed string of at most 32 characters and `max_rows` exact integer 1–64. Create a separate writer that borrows an owned `io.StringIO` within a context manager, rejects both copy hooks, and has a method writing at most `max_rows` short synthetic lines (max 32 characters each, no newline). Define whether rejected writes change state (must not); do not close a borrowed stream yourself. Supply a JSON-only configuration exchange boundary accepting at most 256 UTF-8 bytes, exact keys `title`, `max_rows`, duplicate keys rejected, strict validation and no arbitrary object factories. No persistence or pickle of the writer.

**Example:** config `title='demo', max_rows=2` accepts two rows, rejects third, and stream closes when the context exits even on failure. **Hints:** separate resource ownership from metadata; bound the byte input before decoding; validate full record before incrementing count. **Evidence:** small diagram of config, writer and owning scope; tests for copy rejection, capacity, invalid input and actual close after normal/exceptional exit; JSON schema tests; a short ADR comparing generic copy with explicit composition. This problem integrates design and validation; the source material does not prescribe its exact implementation. Use actual local resource observations rather than a mock claiming close occurred.

## 12. Integrated mini-application — Offline evaluation snapshot manager

**Purpose:** synthesize copying, versioned state, ownership and safe data interchange. This is a lesson-level mini-application, not a replacement for the scheduled module project `Projects/01-custom-collection-and-equality-contract.md`. Do not create an extra repository or add permanent curriculum files. **Difficulty:** advanced; complete §§7–11 independently first. **Environment:** Python 3.13, standard library, single process and thread, synthetic fixtures only. No API calls, actual models, credentials, file-based pickle imports or large data. Keep implementation and tests in disposable local scripts.

### 12.1 Requirements and architecture

Build a manager storing up to 16 evaluation records, each with a stable identifier (1–16 trimmed characters), exact integer score 0–100, at most four tags (nonempty trimmed strings 1–12 characters), and an immutable policy name (1–16 trimmed characters). A batch may contain repeated references to a record in multiple named views. Each view contains at most 16 references. Views refer only to records belonging to the manager; reject unknown identifiers and duplicate new record IDs. A manager snapshot must contain independent mutable records, preserve repeated references inside the clone and leave the original unchanged when edited. The immutable policy string may be shared. The public interface must prevent callers from silently violating identifier uniqueness. Prefer a single owner of record mutation, with explicit checked update methods. Define whether views are read-only tuples or copies; document and test that policy.

```text
trusted local data
       |
validated domain manager -- owns --> ID -> mutable record
       |                                ^
       +-- view name -> reference list -+
       |
       +-- snapshot() -> independent manager graph
       |
       +-- explicit state schema -> local round-trip or data-only JSON
```

Persistence contract (choose and document an exact mapping schema): v1 contains record identifiers and scores and view ID lists; migration supplies empty tags and a policy value `offline`. v2 also includes tags and policy. Rebuild references from IDs, not raw `id()` values. Reject unknown versions, duplicate IDs, dangling references, invalid types and excessive cardinality. Specify a bounded key/length policy for view names (1–16 trimmed characters, at most four views). Validate all records and view references before committing. Output data-only JSON with a maximum encoded size of 16 KiB; reject larger input before parsing and duplicate object keys. An optional trusted pickle demonstration may serialize the validated state mapping or a manager with explicit state hooks, but it must produce and immediately load its own bytes in the same local script. Do not expose a generic pickle importer. No arbitrary class-name resolution or secrets in persisted state.

### 12.2 Implementation milestones

1. Define the schema and ownership table, including error classes and exact mutation policies. Write acceptance expectations independently of implementation.
2. Build the validated record and manager with create/update/view operations. Prove invalid updates preserve previous state and views remain valid.
3. Implement snapshot using explicit graph construction or a bounded `deepcopy` contract. Verify reference topology, not merely equality.
4. Implement v1/v2 schema conversion and reconstruction; build a valid candidate before publishing. Add the bounded JSON data-only boundary. If choosing the optional trusted pickle round-trip, keep its provenance and compatibility test separate.
5. Test the complete contract, inject an aliasing or migration defect, show that the test detects it, restore and rerun. Write a one-page ADR explaining why you chose generic deep copying or explicit reconstruction, and why untrusted pickle is prohibited.

### 12.3 Acceptance cases

| ID | Input or scenario | Required result |
|---|---|---|
| APP-01 | Add A=80, B=0 with one tag each | Correct state and IDs |
| APP-02 | Views X=[A,B], Y=[A,A] | Both repeated A references resolve to the same manager-owned object internally; public view policy is tested |
| APP-03 | Snapshot then update cloned A to 100 | Original A stays 80, both cloned views reflect 100 |
| APP-04 | Invalid score `True`, -1, 101 | Rejected; original manager state unchanged |
| APP-05 | Add duplicate ID or unknown reference in view | Rejected without partial change |
| APP-06 | Empty manager, maximum record/view capacities, one beyond each | Valid boundary accepted, excess rejected |
| APP-07 | v1 state with A=80 and two repeated A references | v2 tags empty, policy `offline`, correct reference topology |
| APP-08 | v2 round trip using data-only JSON | Equivalent logical state and preserved internal sharing after explicit ID resolution |
| APP-09 | Duplicate serialized keys, wrong field types, dangling IDs, future version, >16 KiB | Rejected, no partial state published |
| APP-10 | Optional locally generated trusted pickle of state or manager | Equivalent schema and specified restoration policy; no external bytes used |
| APP-11 | Deliberate clone or migration defect | At least one unchanged test fails; repaired suite passes |

Inputs are synthetic and fixed. Use no external dependencies. Expected complexity: with r records, v view references and bounded field sizes, explicit construction and indexed resolution can use expected O(r+v) time and O(r+v) additional storage under normal dictionary lookup assumptions. State-size constraints bound the exercise; JSON parsing and encoding cost also depends on actual byte count and payload shape. Do not claim linear worst-case dictionary access for all inputs. Do not implement live-resource copying or concurrency as part of this problem. Submit source/tests, schema examples, actual commands and test logs, state/graph diagrams, ADR, mutation evidence and a list of limitations. All nonoptional APP cases are required for independent completion; optional APP-10 may be marked not applicable with a reason. The architecture and acceptance cases are supplied; the implementation is intentionally withheld.

## 13. Knowledge assessment (attempt independently)

Answer without AI and initially without running code. After writing your prediction, verify it with a small synthetic experiment where appropriate. Explain the reason, not just the output. No answer key is supplied before your attempt.

1. Why does `b = a` not create an independent object? Distinguish mutation from rebinding.
2. Draw the graph after shallow-copying a dictionary containing two references to the same list. Which edges change?
3. Explain why checking `a == b` alone cannot verify independent nested ownership.
4. Predict the identities for `s = []; s.append(s); t = copy(s); u = deepcopy(s)`: compare `t[0] is s`, `u[0] is u` and `u is s`.
5. What is the purpose of memoization in deep copying? Describe a case with sharing but no cycle.
6. Why must a custom cyclic copy hook register its target before recursively copying children?
7. Explain the effect of using a new memo for each field of a deep copy. Can equal values hide a defect?
8. Give two reasons why a generic deep copy is not an appropriate solution for a model-service wrapper.
9. What is the expected cost of copying a list of n references shallowly? What extra factors matter for graph copying?
10. When is returning the original object during copying acceptable? Explain the immutable-value assumption and one counterexample.
11. How does `copy.replace` differ from `deepcopy`? Which Python version introduced it, and which classes support it?
12. How can a frozen dataclass still share mutable nested state after replacement?
13. Compare a copied object graph and a serialized representation. What is preserved by each operation?
14. Why can pickle reconstruct shared references within a stream but JSON does not automatically do so?
15. Explain why verifying a file extension or checking the result's type after unpickling cannot make unknown bytes safe.
16. Distinguish pickle protocol version from application schema version and reader class import path.
17. Describe the difference between an object's `__new__` and `__init__` during a typical pickle reconstruction. Give a counterexample to “initializers never run.”
18. What is the purpose of `__getstate__` and `__setstate__`? What happens if the reducer's state is `None`?
19. For an ordinary instance, a slots-only instance and a hybrid instance, describe the default state forms. Why can changing layout affect persistence?
20. When would `__getnewargs_ex__` be needed rather than `__getnewargs__`? Explain keyword-only immutable construction.
21. What is a reduction callable? Why should ordinary classes prefer high-level state hooks?
22. Describe the difference between a direct state migration test and loading a trusted artifact produced by an older installed version.
23. Explain why resource cleanup should not depend on `__del__`, `del` or immediate garbage collection.
24. Design an independent regression test that proves a failed restore leaves the old value and cache unchanged. What should happen when the restore succeeds?

## 14. Mastery verification and reproducible completion evidence

The following lesson gate is a proposed instructional check, not the approved stage completion policy. Do not declare mastery based on reading this file or copying the labs. A critical failure blocks completion even if other criteria pass.

| Gate | Required evidence | Pass condition |
|---|---|---|
| G1 — Concepts | Hand-drawn alias/copy/cycle graph and answers to assessment | Explain identity, graph copying, memo and state restoration independently; correct misunderstandings and reattempt |
| G2 — Copying | Independent exercise 2 and tests | Cycles, sharing, independent mutable fields and subclass policy pass |
| G3 — Restoration | Independent exercise 3 and schema test transcript | Valid v1/v2, blank allocation, invalid type/version and state preservation pass |
| G4 — Security and cleanup | Exercise 4, source/ownership review | No untrusted pickle, bounded data input, resource owner and close behavior tested |
| G5 — Integrated engineering | Mini-application and ADR | All required APP cases pass; chosen policies and limitations justified |
| G6 — Verification integrity | Mutation test, original and repaired suite logs, static checker evidence if available | A real defect is detected without weakening tests; static checking is reported separately and actual diagnostics addressed |
| G7 — Independent defense | Reimplement an unseen small cyclic copy or migration, explain every hook without AI | Correct behavior and independent tests; can reject inappropriate copying/serialization mechanisms |

Record the exact interpreter version and implementation, operating system, normal-mode commands, code revision, standard-library dependency policy, static checker name/version/configuration if used, input schemas and fixture sizes, expected and actual outputs, test names and outcomes, intentional defect and observed failure, restored execution, and unresolved limitations. For resource or memory experiments record workload, units, repetitions, environment and measurement boundaries. Save evidence without sensitive data, raw unknown payloads, secret values or unrelated files. An unavailable checker is an unverified requirement, not a pass; seek the approved setup before claiming it. No percentage-based self-certification substitutes for critical gate evidence.

For AI-assisted work, ask for an explanation only after your own attempt. Review all suggested hooks for hidden callable execution, memo misuse, state mutation, unsafe deserialization, unbounded input and resource leaks. Compare the diff to your independent acceptance oracle. Never install suggested packages or execute shell commands from untrusted code. Do not allow a coding assistant to delete failing tests, alter expected values to match incorrect behavior, suppress type diagnostics or mark incomplete migration cases as successful. If an AI suggestion claims a security guarantee, verify the actual trust boundary and reject unsupported claims. Defend your final implementation without AI assistance, including what remains unverified.

## 15. Summary and next lesson

A name is a reference, not a copy. A shallow operation normally reconstructs an outer object while sharing its referents. A deep operation traverses the graph according to its copy policies; a shared memo preserves internal aliases and cycles, but cannot make arbitrary objects copyable or safe. Explicitly decide which fields are owned, shared, reconstructed or refused. Replacement of selected fields is a separate operation and does not imply deep copying.

Serialization is a representation contract. Pickle can reconstruct Python objects by invoking callables, so only load trusted, provenance-controlled bytes. Define persistent state, version it, validate the restored invariants even if normal initialization is bypassed, omit transient state and test migrations. Data-only external input needs its own bounded validation. Manage critical resources with deterministic ownership rather than finalizers.

**Previous related lesson:** [12 — Slots and memory layout](12-slots-and-memory-layout.md). Revisit [01 — Object construction](../SC01-Object-Construction-Representation-and-Comparison/01-init-new-and-object-construction.md) if allocation and initialization remain unclear. **Next:** [14 — Python object model and garbage collection](14-python-object-model-and-garbage-collection.md), which deepens reachability, reference cycles, weak references, CPython reference counting, cyclic collection and finalization limits. Do not advance until the necessary learning and formal freeze requirements are addressed; generating another file does not establish learner completion.
