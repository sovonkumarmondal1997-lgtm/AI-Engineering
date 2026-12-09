# 20 — Mutability and Immutability

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C01-Programming and Computational Thinking Foundations/`  
**Module:** `02-Python-Core-Language-and-Data-Types/`  
**Subcategory:** `SC06-Type-Conversion-Object-Semantics-and-Builtins/`

## 1. Purpose, learning objectives and prerequisites

Imagine that an inference service has a default configuration. You assign it to a second name, add a model label to the second configuration, and discover that the original configuration changed too. The program did not create a backup; it created another reference to the same object. This lesson explains why that happens and how to design a predictable ownership boundary.

By the end, you should independently be able to:

- Describe objects, names, bindings, references, aliases, mutable and immutable values, and object graphs.
- Distinguish changing an object's state from rebinding a name, including assignment to collection items and augmented assignment.
- Trace lists versus integers, chained assignment, nested containers and a tuple containing a mutable list.
- Explain shallow copying, deep copying, targeted reconstruction, shared children, and the limits of immutable outer containers.
- Rewrite a mutation-based operation as a value-producing operation, then verify that its input remains unchanged.
- Choose an ownership and mutation policy, specify the interface, test normal, boundary and negative cases, and explain trade-offs.
- Investigate unintended changes without relying on AI or implementation-specific memory addresses.

### 1.1 Prerequisites

Review Module 01 input–process–output (IPO), state traces, preconditions, postconditions and counterexamples. Reuse the computer fundamentals lessons on memory, process address spaces and references at a conceptual level; Python names are not physical RAM addresses. Review the Module 02 lessons on numbers, strings, lists, tuples, dictionaries and sets. The immediate predecessor is [File 19 — Type Conversion and Truthiness](19-type-conversion-and-truthiness.md). In particular, recall that converting a collection does not necessarily copy its nested elements.

Diagnostic: on paper, predict what happens to both names in `a = [1]; b = a; b.append(2)` and in `x = 1; y = x; y += 1`. Explain why the results differ. If you cannot yet trace an append, a name assignment or a list index, revisit the earlier collection lessons before the labs.

Suggested allocation: 5–8 hours, including independent practice. Duration is advisory; evidence of mastery matters more than time spent.

### 1.2 Practice environment and safety

Use Python 3.12 as the instructional baseline. Record `python --version` (or `python3 --version`) and your OS. Save each `python` fence as a separate script and run it normally, without `-O`, so the learning assertions execute. Each block is standalone. `EXPECT_ERROR` identifies an intentional uncaught exception; run such a block separately and record its exception class. `text` fences are diagrams or pseudocode. Assertions test predictions, not untrusted input validation; optimized Python can omit them.

Use only synthetic data, local execution, and the standard library. No API calls, secrets, real model weights, files from other people, or deployment changes are needed. Limit practice collections to 1,000 elements and nested data to a few levels, except for the explicitly shown tiny cyclic example. Do not deep-copy unknown custom objects or live resource handles. Short previews of `def`, `return`, `if`, `for`, `try/except` and `raise` are used for complete demonstrations; their formal design belongs to later modules.

## 2. Objects, names and references

Think of a name as a label attached to an object, not a box that contains an independent copy of every assigned value. An object has a type, a value (or state), and an identity that distinguishes it from other objects. The full identity and equality contract is File 21; this lesson uses `is` only as a diagnostic when two references may point to the same object.

A **binding** associates a name with an object in a namespace. A **reference** is a relationship to that object. A container can also hold references. An **alias** is another reference to the same object. A **mutable** object supports changes to its state; an **immutable** object does not support replacement of its own state after creation. A name can be rebound regardless of whether its previous object was mutable.

```python
numbers = [10, 20]
alias = numbers
assert alias is numbers
alias.append(30)
assert numbers == [10, 20, 30]
assert alias is numbers
```

Execution model (symbolic object labels, not addresses):

```text
Before append:               After append:
numbers ----+                numbers ----+
            v                            v
          L1 [10,20]                   L1 [10,20,30]
            ^                            ^
alias ------+                alias ------+
```

Both arrows still target L1. No second list was created by `alias = numbers`. Changing L1 through either reference is visible through the other. A useful analogy is two shortcuts to the same editable document, not two downloaded copies of the document.

| Statement | Binding of numbers | Binding of alias | L1 state |
|---|---|---|---|
| `numbers = [10, 20]` | L1 | unbound | `[10, 20]` |
| `alias = numbers` | L1 | L1 | `[10, 20]` |
| `alias.append(30)` | L1 | L1 | `[10, 20, 30]` |

### 2.1 Assignment evaluates a right-hand expression

When you assign to a simple name, Python evaluates the right-hand expression and binds the resulting object. A list display such as `[1, 2]` constructs a list; using an existing name retrieves its referenced object. Assignment does not independently perform copying.

```python
a = [1, 2]
b = [1, 2]
assert a == b
assert a is not b
b.append(3)
assert a == [1, 2]
```

Equal content alone does not mean shared state. The two list displays are separate constructions. Do not use `is` to compare numeric or text values. Use `==` for value comparisons; avoid guessing about reused immutable objects.

```python
left = right = []
left.append("ready")
assert right == ["ready"]
assert left is right
```

Chained assignment evaluates the right-hand side once. If independent empty lists are required, write independent list displays:

```python
left = []
right = []
left.append("ready")
assert right == []
```

### 2.2 Names do not determine lifetime alone

Rebinding one name does not destroy an object that another name or container still refers to. Python manages object lifetime; do not assume when garbage collection or resource finalization occurs. CPython's memory management is an implementation detail, not a reason to rely on immediate cleanup.

```python
items = [1]
backup = items
items = [2]
assert items == [2]
assert backup == [1]
del items
assert backup == [1]
```

`del items` removes that name binding; it does not clear the list. `backup.clear()` would mutate the still-referenced list. Actual resource management (files, sockets and context managers) will be learned in later modules; deleting a name is not a portable resource-closing strategy.

## 3. Classifying built-in objects

| Type | Outer object mutable? | Example of supported change or alternative |
|---|---|---|
| `int`, `float`, `complex`, `bool` | No | calculate a result and bind a name |
| `str` | No | concatenate or replace to obtain a string result |
| `bytes` | No | construct another bytes value |
| `tuple` | No | construct another tuple; referenced children may be mutable |
| `frozenset` | No | compute a set-operation result |
| `list` | Yes | append, replace an item, remove, sort |
| `dict` | Yes | insert, overwrite, remove a key-value pair |
| `set` | Yes | add or discard members |
| `bytearray` | Yes | replace a byte or extend |
| `None` (NoneType) | No | rebind the name to another object |

This table describes ordinary built-in objects, not arbitrary subclasses or objects implementing custom protocols. Immutability is not a restriction on what a variable name can refer to. It is a property of the object. Hashability and its relationship to immutability are separate; full treatment belongs to File 21.

### 3.1 Immutable values: trace integers and strings

```python
x = 7
y = x
y = y + 1
assert x == 7
assert y == 8
```

| Statement | x value | y value | Interpretation |
|---|---:|---:|---|
| `x = 7` | 7 | — | bind x |
| `y = x` | 7 | 7 | bind y to current object |
| `y = y + 1` | 7 | 8 | bind y to result; 7 is unchanged |

A conceptual arrow moves from y to the value 8. Python may reuse an existing immutable object; do not assert that every arithmetic or string operation necessarily allocates a fresh object.

```python
name = "model"
old_name = name
name = name.upper()
assert name == "MODEL"
assert old_name == "model"
```

The string operation returns a value; it does not replace characters inside the original string.

```python
# EXPECT_ERROR: TypeError
word = "model"
word[0] = "M"
```

A correct value-producing alternative:

```python
word = "model"
changed = "M" + word[1:]
assert word == "model"
assert changed == "Model"
```

### 3.2 Mutable values: lists, mappings, sets and bytearrays

```python
scores = [4, 5]
observer = scores
scores[0] = 9
assert observer == [9, 5]
scores.append(6)
assert observer == [9, 5, 6]
```

```python
config = {"batch": 8}
reader = config
config["batch"] = 16
config.update({"retries": 0})
assert reader == {"batch": 16, "retries": 0}
```

```python
labels = {"train"}
other = labels
labels.add("eval")
labels.discard("train")
assert other == {"eval"}
```

```python
packet = bytearray(b"AB")
alias = packet
packet[0] = 90  # ASCII Z, one byte
assert alias == b"ZB"
```

```python
# EXPECT_ERROR: TypeError
packet = b"AB"
packet[0] = 90
```

Notice that not all mutable object operations succeed: indices must exist, values must meet type constraints, and dictionaries and sets have membership/key requirements. Mutability means some state changes are supported, not that all assignments are valid.

## 4. Mutation versus reassignment

Differentiate the operation's target. A name assignment changes a binding; item assignment asks an object to replace an element. A method call may mutate, return a result, do both, or neither. Read the operation's contract rather than inferring behavior from its syntax alone.

```python
values = [1, 2]
view = values
values = values + [3]
assert values == [1, 2, 3]
assert view == [1, 2]
assert values is not view
```

Compare to:

```python
values = [1, 2]
view = values
values.append(3)
assert view == [1, 2, 3]
assert values is view
```

| Operation on ordinary built-in list `a` | Changes existing list? | Rebinds simple name a? |
|---|---|---|
| `a.append(x)` | Yes | No |
| `a[0] = x` | Yes, valid index required | No |
| `a[:] = [x]` | Yes | No |
| `a = [x]` | No | Yes |
| `a = a + [x]` | No | Yes |
| `a += [x]` | Yes | Assignment stores result back to a |
| `a = a.copy()` | No | Yes |

For a list, slice assignment changes the existing object even when the entire contents are replaced.

```python
queue = [1, 2, 3]
consumer = queue
queue[:] = [9]
assert consumer == [9]
assert consumer is queue
queue = []
assert consumer == [9]
assert queue == []
```

### 4.1 Augmented assignment: `+=` is not universally equivalent to `a = a + b`

Augmented assignment evaluates its target once, attempts the relevant in-place operation where supported, and assigns the result to the target. With ordinary lists `+=` extends the same list; with integers it binds the computed result. Custom types can implement other behavior.

```python
a = [1]
b = a
a += [2]
assert b == [1, 2]
assert a is b
```

```python
a = 1
b = a
a += 2
assert a == 3
assert b == 1
```

```python
a = (1,)
b = a
a += (2,)
assert a == (1, 2)
assert b == (1,)
```

A tuple is constructed by the operation, not extended in place. Similarly, `*=` on an ordinary list can mutate it, whereas tuple repetition gives a tuple result. Repetition duplicates references, not child objects.

```python
items = [1]
alias = items
items *= 2
assert alias == [1, 1]
```

### 4.2 Return value does not indicate whether an object changed

```python
scores = [3, 1, 2]
alias = scores
result = scores.sort()
assert result is None
assert alias == [1, 2, 3]
```

`list.sort()` changes the list and returns `None`; `sorted()` creates a list. Many mutators return `None` to signal no useful return value, but some (such as `pop()`) mutate and also return an element.

```python
scores = [3, 1, 2]
ordered = sorted(scores)
assert scores == [3, 1, 2]
assert ordered == [1, 2, 3]
removed = ordered.pop()
assert removed == 3
assert ordered == [1, 2]
```

Avoid `items = items.append(x)`: the list changes, then the name is rebound to `None`. Fix by calling `append` separately or by selecting a non-mutating expression if ownership requires it.

## 5. Nested references and shallow immutability

A container stores references to its members. For nested structures, draw arrows at each level, not just to the outer list or dictionary.

```python
row = [10, 20]
matrix = [row, row]
matrix[0][1] = 99
assert matrix == [[10, 99], [10, 99]]
assert matrix[0] is matrix[1]
```

```text
matrix -> M1 [ slot0, slot1 ]
                 |      |
                 +--+---+
                    v
                 R1 [10,99] <- row
```

The outer list has two slots but only one underlying row object. This is not a bug if deliberate sharing is desired; it is a bug when independent rows are required.

### 5.1 Tuple containing a list: mandatory trace

```python
payload = ["raw"]
record = ("request-01", payload)
payload.append("validated")
assert record == ("request-01", ["raw", "validated"])
assert record[1] is payload
```

```text
record -> T1 ( slot0, slot1 )  fixed slots
               |      |
               v      v
          "request-01" L1 ["raw", "validated"]
                       ^
payload ---------------+
```

The tuple's immediately contained object references have not changed. Its observable nested content has changed because L1 is mutable. An immutable container is therefore not necessarily a recursively immutable object graph. This matters when you freeze a configuration by calling `tuple()` on a list of lists: the new outer container still exposes mutable children.

```python
# EXPECT_ERROR: TypeError
record = ("request-01", ["raw"])
record[1] = ["validated"]
```

There is an important edge case involving augmented assignment into a tuple slot:

```python
record = ([1],)
try:
    record[0] += [2]
except TypeError:
    pass
else:
    raise AssertionError("Expected tuple item assignment to fail")
assert record == ([1, 2],)
```

Trace: obtain the list from slot 0; extend it in place; attempt to store the result back into the tuple slot; tuple assignment fails. The earlier list mutation remains. Exceptions do not automatically roll back changes. Prefer `record[0].extend([2])` if that mutation is intentionally permitted, or reconstruct the entire desired immutable representation. Do not treat an exception as evidence of an unchanged state.

### 5.2 Repetition and shared defaults

```python
rows = [[0] * 2] * 3
rows[0][0] = 7
assert rows == [[7, 0], [7, 0], [7, 0]]
```

The inner list is constructed once, then repeated as references in the outer list. Construct a new row each iteration (loop preview):

```python
rows = []
for _ in range(3):
    rows.append([0, 0])
rows[0][0] = 7
assert rows == [[7, 0], [0, 0], [0, 0]]
```

Similarly, a single mutable value passed to `dict.fromkeys()` is shared:

```python
queues = dict.fromkeys(["a", "b"], [])
queues["a"].append("job")
assert queues["b"] == ["job"]
```

```python
queues = {}
for key in ["a", "b"]:
    queues[key] = []
queues["a"].append("job")
assert queues["b"] == []
```

The same hazard occurs with default function parameters (preview only; formal argument binding is Module 04). A default object is evaluated when the function is defined, not once per call.

```python
def collect_bad(value, items=[]):
    items.append(value)
    return items

first = collect_bad("a")
second = collect_bad("b")
assert first is second
assert second == ["a", "b"]
```

```python
def collect(value, items=None):
    if items is None:
        items = []
    items.append(value)
    return items

assert collect("a") == ["a"]
assert collect("b") == ["b"]
shared = []
assert collect("c", shared) is shared
assert shared == ["c"]
```

This second function intentionally mutates a supplied list. A default fix does not automatically make a function non-mutating. State the contract. Detailed `None` and sentinel decisions belong to File 23.

## 6. Copying and ownership strategies

### 6.1 Assignment, shallow copy and deep copy

An alias intentionally shares the object. A shallow copy builds a separate outer collection while referring to the original children. A deep copy traverses a compound object graph, reconstructing supported mutable parts and tracking already-visited objects. It can reuse immutable values and does not promise to duplicate every type or resource.

```python
original = [1, 2]
assigned = original
copied = original.copy()
assigned.append(3)
assert original == [1, 2, 3]
assert copied == [1, 2]
```

For a flat list of immutable integers, a shallow copy is enough to isolate future list-level changes. For nested lists it is not:

```python
original = [[1], [2]]
shallow = original.copy()
shallow.append([3])
shallow[0].append(9)
assert len(original) == 2
assert original == [[1, 9], [2]]
assert shallow == [[1, 9], [2], [3]]
```

```text
original -> L1 [ref A, ref B]
                 |      |
                 v      v
                [1,9]  [2]
                 ^      ^
                 |      |
shallow  -> L2 [ref A, ref B, ref C] -> C [3]
```

The outer lists differ, A and B are shared, and the appended C belongs only to L2. This distinction is the core of a shallow copy.

| Syntax for ordinary built-ins | Copy policy |
|---|---|
| `b = a` | same object |
| `a.copy()` for list, dict, set | shallow |
| `a[:]` for list | shallow |
| `list(a)` for list | new outer list; child references retained |
| `dict(a)` for dict | new outer dictionary; keys/values shared |
| `copy.copy(a)` | generic shallow-copy operation, type dependent |
| `copy.deepcopy(a)` | recursive copying policy, type dependent |

```python
from copy import copy
source = {"tags": ["test"]}
clone = copy(source)
clone["mode"] = "dry"
clone["tags"].append("review")
assert "mode" not in source
assert source["tags"] == ["test", "review"]
```

### 6.2 Deep copying and alias preservation

```python
from copy import deepcopy
source = {"tags": ["test"], "runtime": {"batch": 8}}
clone = deepcopy(source)
clone["tags"].append("review")
clone["runtime"]["batch"] = 16
assert source == {"tags": ["test"], "runtime": {"batch": 8}}
assert clone == {"tags": ["test", "review"], "runtime": {"batch": 16}}
```

Deep copying ordinarily separates this simple nested graph from the source. However, if two source references target the same child, copying the graph once generally preserves that relationship in the copy. It does not turn all repeated references into independent objects.

```python
from copy import deepcopy
child = [1]
source = [child, child]
clone = deepcopy(source)
assert clone[0] is clone[1]
assert clone[0] is not child
clone[0].append(2)
assert clone == [[1, 2], [1, 2]]
assert source == [[1], [1]]
```

The `deepcopy` memo records objects already processed in a copying pass. This supports repeated references and cycles, for supported types. Here is a tiny bounded cycle; do not recursively print, traverse or compare arbitrary cyclic graphs by naive recursive code.

```python
from copy import deepcopy
source = []
source.append(source)
clone = deepcopy(source)
assert clone is not source
assert clone[0] is clone
assert source[0] is source
```

Deep copying can be expensive, may hit recursion limits, and can invoke object-specific copy behavior. It does not provide a general security isolation mechanism, consistent concurrent snapshot, or a way to clone a socket, open file, database connection or accelerator resource. Do not invoke copy protocols on arbitrary untrusted custom objects. This lesson only copies bounded, trusted built-in collections with standard immutable leaves.

### 6.3 Targeted reconstruction and immutable representations

For known schemas, reconstruct the mutable branches you intend to own. This is often clearer than copying a large unknown graph. Decide whether sharing untouched branches is allowed; if a new object is promised to own all mutable descendants, merely copying the changed branch is not enough.

```python
base = {"mode": "test", "tags": ["baseline"]}
new = {"mode": base["mode"], "tags": base["tags"] + ["candidate"]}
assert base == {"mode": "test", "tags": ["baseline"]}
new["tags"].append("review")
assert base["tags"] == ["baseline"]
```

When all leaves are immutable strings, a tuple of those strings provides a fixed membership sequence. Use `frozenset` when uniqueness and unordered membership are the semantics instead (File 18).

```python
labels = ["train", "eval"]
snapshot = tuple(labels)
labels.append("audit")
assert snapshot == ("train", "eval")
```

```python
rows = [[1], [2]]
outer_only = tuple(rows)
rows[0].append(3)
assert outer_only == ([1, 3], [2])
```

For this known two-dimensional integer schema, convert each row as well:

```python
rows = [[1], [2]]
snapshot = tuple(tuple(row) for row in rows)
rows[0].append(3)
assert snapshot == ((1,), (2,))
```

The generator expression here produces one converted row at a time; the outer tuple collects the results. Detailed comprehensions and generator behavior are deferred to subsequent lessons. For arbitrary deeper data, this two-level transformation is insufficient. Also, converting a mapping to a tuple or set can discard important data; freezing is a schema-specific representation choice.

## 7. Function boundaries and shared-state contracts

Calling a function binds its parameters to the passed objects. A mutation through a parameter is observable by a caller that still refers to that object. Rebinding the parameter name does not rebind a caller's name. This is a preview of Module 04, not a complete explanation of scope or argument binding.

```python
def add_in_place(items):
    items.append("audit")

original = ["train"]
result = add_in_place(original)
assert original == ["train", "audit"]
assert result is None
```

```python
def add_new(items):
    items = items + ["audit"]
    return items

original = ["train"]
result = add_new(original)
assert original == ["train"]
assert result == ["train", "audit"]
```

`return` passes a reference to the result back to the caller. It does not automatically copy it. For these string elements, outer separation is sufficient. For nested mutable elements, `+` only separates the outer list.

### 7.1 Choose an explicit ownership contract

| Contract | Meaning | Typical use |
|---|---|---|
| Borrow/read-only by agreement | function reads without modifying or retaining mutable state unexpectedly | validation and reporting |
| Mutate caller-owned input | caller authorizes in-place updates and expects aliases to see them | owned working buffer |
| Return independent mutable result | no mutable descendant is shared where the stated contract requires isolation | configuration candidate |
| Share immutable representation | same value can be read without changing its structure | simple immutable configuration snapshots |
| Deliberate shared mutable state | explicit owner, synchronization and lifecycle are required | later service/state management topics |

Python does not enforce these ownership contracts automatically. Write them in interface documentation and tests. A read-only view is not always a snapshot: for example, a `MappingProxyType` wraps a mapping and observes its updates, and does not freeze its nested values.

```python
from types import MappingProxyType
base = {"tags": ["train"]}
read_view = MappingProxyType(base)
base["tags"].append("eval")
assert read_view["tags"] == ["train", "eval"]
```

```python
# EXPECT_ERROR: TypeError
from types import MappingProxyType
read_view = MappingProxyType({"batch": 8})
read_view["batch"] = 16
```

This view example is awareness-level only. Immutability of data does not automatically make the surrounding program thread-safe, and deep copying is not a substitute for locks, transactions or versioned state. These are downstream engineering topics.

## 8. Guided lab A — Rewrite an in-place adjustment as a new value

### 8.1 Problem and requirements

A monitoring program keeps a list of synthetic measurements. A downstream component wants a corrected list without altering the recorded measurements. You must implement a value-producing transformation. Before running anything, draw the two expected object graphs and predict both the returned result and the state of every input alias.

**Input contract:** `measurements` is an exact built-in list, at most 1,000 elements; each element is an exact `int` between 0 and 100 inclusive. `offset` is an exact `int` from -10 to 10 inclusive. Every adjusted measurement must remain between 0 and 100. An empty list is valid; zero is valid. Reject booleans, floats, strings, invalid types and out-of-range inputs. The length limit is a local exercise policy. No I/O or concurrent mutation is allowed during a call.

**Output contract:** a distinct list of the same length and ordering, with each element equal to the corresponding input plus offset. On invalid input, raise `TypeError` for unsupported types and `ValueError` for bounds violations. The original list must be unchanged on success and on failure. Output mutations after return must not alter the input; input mutations after return must not alter the output. Exact `int` leaves are immutable, so independent outer lists are sufficient.

### 8.2 Understand the existing defect

```python
def adjust_bad(measurements, offset):
    for index in range(len(measurements)):
        measurements[index] += offset
    return measurements

recorded = [10, 20, 30]
observer = recorded
adjusted = adjust_bad(recorded, 2)
assert adjusted == [12, 22, 32]
assert observer == [12, 22, 32]
assert adjusted is recorded
```

The calculation is correct for these inputs but the ownership contract is violated. A test checking only the output values would miss the defect. `measurements[index] += offset` stores a computed integer into the existing list slot. The integers themselves are not mutated.

### 8.3 Decompose the task

1. Validate the container, length and offset type/range.
2. Allocate a separate empty output list.
3. For each input value, check type and range, calculate the adjusted value and validate its bounds.
4. Append the computed integer to the output; never write into the source list.
5. Return the completed list only after all input values have passed validation.

```text
START
  |
Check container/offset types and size/range
  | invalid -> raise; source untouched
  v
Allocate empty output
  |
Read next measurement? -- no --> Return output
  | yes
Check measurement type and bounds
  | invalid -> raise; source untouched
  v
Compute candidate and check candidate bounds
  | invalid -> raise; source untouched
  v
Append candidate to output --> repeat
```

Pseudocode:

```text
ADJUST_NEW(measurements, offset):
    REQUIRE exact list and allowed length
    REQUIRE exact integer offset within range
    result := new empty list
    FOR each measurement in measurements:
        REQUIRE exact integer measurement within range
        candidate := measurement + offset
        REQUIRE candidate within range
        APPEND candidate to result
    RETURN result
```

### 8.4 Implementation and walkthrough

```python
# LAB_A_IMPLEMENTATION

def adjust_new(measurements, offset):
    if type(measurements) is not list or type(offset) is not int:
        raise TypeError("expected a list and an integer offset")
    if len(measurements) > 1000 or not -10 <= offset <= 10:
        raise ValueError("length or offset outside allowed range")
    result = []
    for value in measurements:
        if type(value) is not int:
            raise TypeError("measurement must be an integer")
        if not 0 <= value <= 100:
            raise ValueError("measurement outside allowed range")
        candidate = value + offset
        if not 0 <= candidate <= 100:
            raise ValueError("adjusted measurement outside allowed range")
        result.append(candidate)
    return result

# LAB_A_EXAMPLES
recorded = [10, 20, 30]
observer = recorded
adjusted = adjust_new(recorded, 2)
assert adjusted == [12, 22, 32]
assert recorded == observer == [10, 20, 30]
assert adjusted is not recorded
adjusted[0] = 99
assert recorded == [10, 20, 30]
recorded.append(40)
assert adjusted == [99, 22, 32]
```

The exact-type check intentionally excludes `bool`, even though Boolean values support integer arithmetic. `or`, chained comparisons, and `if`/`raise` are control-flow previews. `raise` exits with an exception rather than returning a partially processed result. `def` groups operations into a reusable callable and `return` ends a successful call. `result.append` mutates a private list, not the caller's list. A non-mutating interface can use mutation internally.

| Iteration | Source (unchanged) | Value | Candidate | Result |
|---:|---|---:|---:|---|
| 0 (before loop) | `[10,20,30]` | — | — | `[]` |
| 1 | `[10,20,30]` | 10 | 12 | `[12]` |
| 2 | `[10,20,30]` | 20 | 22 | `[12,22]` |
| 3 | `[10,20,30]` | 30 | 32 | `[12,22,32]` |

**Invariant:** after processing k valid measurements, result has exactly k entries, in input order, each equal to the input entry plus offset. The source's contents and bindings have not been altered by this function. Before the loop, k = 0 and the property holds. If the next value is valid, appending its adjusted value preserves the property. The finite input has at most 1,000 values; the loop either ends or raises. On success the invariant holds with k equal to the source length. On failure the private partial result is never returned and no source write has occurred. This reasoning assumes ordinary built-in inputs and no competing mutation.

### 8.5 Test before execution

Write expected values and exceptions first. Reuse `adjust_new` from the implementation by saving it in a local script and appending your tests. Do not modify the contract to make a failing test pass.

| ID | Measurements | Offset | Expected |
|---|---|---:|---|
| A01 | `[10,20,30]` | 2 | `[12,22,32]` |
| A02 | `[]` | 0 | `[]`, distinct object |
| A03 | `[0,100]` | 0 | `[0,100]`, distinct object |
| A04 | `[0]` | 10 | `[10]` |
| A05 | `[10]` | -10 | `[0]` |
| A06 | `[1,100]` | 1 | `ValueError`, unchanged input even though first item valid |
| A07 | `[0]` | -1 | `ValueError` |
| A08 | `[101]` | -1 | `ValueError` (input itself invalid) |
| A09 | `[True]` | 0 | `TypeError` |
| A10 | `[1.0]` | 0 | `TypeError` |
| A11 | `[1]` | `True` | `TypeError` |
| A12 | `(1,2)` | 0 | `TypeError` |
| A13 | `[1]` | 11 | `ValueError` |
| A14 | 1,000 zeros | 0 | 1,000 zeros, distinct list |
| A15 | 1,001 zeros | 0 | `ValueError` |

For every success, also compare the original to a pre-call independent value snapshot, then mutate each list in turn and verify the other is unchanged. For failures, verify the source remains intact. Do not use `before = source` as your expected-value snapshot. For this flat schema `source.copy()` suffices.

### 8.6 Fault injection and independent variation

Temporarily replace `result.append(candidate)` with assignment into the input list (using an index loop) and return that list. The A01 numerical output may still pass; the source-preservation and identity checks must fail. A06 must reveal partial mutation if the first value is changed before the second fails. Restore the correct implementation and rerun the original expectations.

Independent variation: change the permitted offset to -5 through 5, leaving the measurement and ownership contracts intact. Predict which existing boundary cases change and add -6, -5, 5, 6 cases. Make the change without copying an AI implementation. Restore the original version after recording evidence.

## 9. Guided lab B — Build an independently owned configuration candidate

### 9.1 Business scenario and data contract

An engineering team experiments with alternative local inference settings. Each candidate should be independent of the baseline, so later changes do not leak between experiments. A shallow dictionary copy alone is not sufficient. This is a small synthetic data-model exercise, not a deployment or production inference configuration recommendation.

Use the exact built-in types in this bounded schema:

```text
baseline: dict with exactly keys model, runtime, features
  model: nonempty str, <= 40 characters
  runtime: dict with exactly keys batch_size, tags
    batch_size: int, 1..128
    tags: list of nonempty str (each <= 40 characters), max 100 entries
  features: list of nonempty str (each <= 40 characters), max 100 entries
new_batch: int, 1..128
new_tag: nonempty str, <= 40 characters
```

Whitespace and repeated labels are permitted; no normalization or deduplication is specified. The tag list must have room for the appended tag (less than 100 entries). The schema permits the two source lists to be aliases; the output explicitly requires distinct lists even in this case. Input does not contain arbitrary custom objects, cycles or additional fields. No concurrent modification of inputs is permitted.

**Success contract:** return a fresh outer dictionary, a fresh runtime dictionary, a fresh tags list containing the original tags followed by `new_tag`, and a fresh features list with the original features. The model string is preserved and the batch size becomes `new_batch`. Sharing immutable leaf values is fine. No mutable object in the result may be shared with the input. The two output lists must be independent of each other. Do not mutate or retain the input for future use.

**Failure contract:** raise `TypeError` for unsupported container/leaf types; `ValueError` for missing/extra keys, empty/oversized strings, collection length limits and numeric bounds. Validate keys as exact strings before comparing their sets. Reject invalid input without mutation, including an invalid baseline batch that would otherwise be overwritten. No partial candidate may escape.

### 9.2 Why a shallow copy fails

```python
base = {"model": "demo", "runtime": {"batch_size": 8, "tags": ["base"]},
        "features": ["text"]}
candidate = base.copy()
candidate["runtime"]["batch_size"] = 16
candidate["features"].append("audit")
assert base["runtime"]["batch_size"] == 16
assert base["features"] == ["text", "audit"]
```

The outer dictionaries differ, but their runtime dictionary and features list are shared. `deepcopy` would separate these ordinary built-ins from the baseline, but it normally preserves shared-child topology inside the copy. Here the contract demands independent output branches even if the source branches alias. Targeted reconstruction expresses that choice directly.

```text
baseline -> B1                      candidate -> B2 (new)
  model -> immutable str               model -> same immutable value allowed
  runtime -> R1                        runtime -> R2 (new)
    batch_size -> 8                      batch_size -> new_batch
    tags -> T1                           tags -> T2 (new + appended tag)
  features -> F1                       features -> F2 (new)

T1 and F1 may be the same object; T2 and F2 must not be.
```

### 9.3 Algorithm design

Separate validation helpers from construction. First validate the exact outer and nested shape, then validate all leaf types, lengths and ranges, including both source lists. Finally build the candidate from immutable values and explicitly constructed mutable branches. Validation never writes to input. There is no need for generic recursion, arbitrary schema traversal or third-party libraries.

```text
BUILD_CANDIDATE(base, new_batch, new_tag):
    validate base shape and runtime shape
    validate model, old batch, tags, features
    validate new batch and new tag
    ensure tags has capacity
    return new mapping:
        model = base model
        runtime = new mapping:
            batch_size = new batch
            tags = original tags concatenated with singleton new tag list
        features = shallow copy of original features
```

### 9.4 Reference implementation

```python
# LAB_B_IMPLEMENTATION

def check_shape(record, keys):
    if type(record) is not dict:
        raise TypeError("expected dictionary")
    if len(record) != len(keys):
        raise ValueError("incorrect field count")
    for key in record:
        if type(key) is not str:
            raise TypeError("field names must be strings")
    if set(record) != keys:
        raise ValueError("incorrect field names")


def check_text(value):
    if type(value) is not str:
        raise TypeError("expected string")
    if not 1 <= len(value) <= 40:
        raise ValueError("string length outside allowed range")


def check_batch(value):
    if type(value) is not int:
        raise TypeError("expected integer batch size")
    if not 1 <= value <= 128:
        raise ValueError("batch size outside allowed range")


def check_labels(values):
    if type(values) is not list:
        raise TypeError("expected list of labels")
    if len(values) > 100:
        raise ValueError("too many labels")
    for value in values:
        check_text(value)


def build_candidate(base, new_batch, new_tag):
    check_shape(base, {"model", "runtime", "features"})
    runtime = base["runtime"]
    check_shape(runtime, {"batch_size", "tags"})
    check_text(base["model"])
    check_batch(runtime["batch_size"])
    check_labels(runtime["tags"])
    check_labels(base["features"])
    check_batch(new_batch)
    check_text(new_tag)
    if len(runtime["tags"]) == 100:
        raise ValueError("no remaining tag capacity")
    return {
        "model": base["model"],
        "runtime": {
            "batch_size": new_batch,
            "tags": runtime["tags"] + [new_tag],
        },
        "features": base["features"].copy(),
    }

# LAB_B_EXAMPLES
base = {"model": "demo", "runtime": {"batch_size": 8, "tags": ["base"]},
        "features": ["text"]}
candidate = build_candidate(base, 16, "experiment")
assert candidate == {
    "model": "demo", "runtime": {"batch_size": 16, "tags": ["base", "experiment"]},
    "features": ["text"],
}
assert base == {"model": "demo", "runtime": {"batch_size": 8, "tags": ["base"]},
                "features": ["text"]}
assert candidate is not base
assert candidate["runtime"] is not base["runtime"]
assert candidate["runtime"]["tags"] is not base["runtime"]["tags"]
assert candidate["features"] is not base["features"]
candidate["features"].append("audit")
candidate["runtime"]["tags"].clear()
assert base["features"] == ["text"]
assert base["runtime"]["tags"] == ["base"]
```

Walkthrough: `check_shape` checks container type, field count, key type and set equality. `check_text` and `check_batch` implement the declared leaf contracts. `check_labels` validates each element before it is copied; this matters because a shallow copy would not isolate a nested mutable value if the schema mistakenly accepted one. Both lists are copied separately. The `tags` list uses concatenation, while `features` uses `copy()`. No generic deep-copy traversal is necessary because all leaves are validated immutable values.

The implementation validates source and requested values before construction. If two faults occur simultaneously, the first encountered check determines the exception; the contract does not require collecting every error. The helpers are scoped to this exercise, not a reusable general schema-validation framework.

### 9.5 Reason about correctness

For every accepted input, the new dictionary display produces a distinct outer dictionary and nested runtime dictionary. The concatenation constructs a new list and preserves tag order before appending the new tag. The list copy constructs a separate features list. All shared leaves are exact strings or integers, which cannot be mutated in place. Therefore there is no shared mutable descendant in the defined graph, and the output's two lists are distinct by construction. If the input has two aliases to one list, reading each alias and building separate lists still satisfies the independent-branch requirement.

For each label-validation loop, the invariant is that every element visited so far is an exact string of allowed length, and the source remains unchanged. The list length bound ensures finite validation work. No call performs a mutation of the input mapping or lists. This establishes the stated sequential, bounded-schema ownership property, not arbitrary concurrency or system security.

### 9.6 Test matrix

Start each case with a fresh baseline of `model="demo"`, `runtime={"batch_size":8,"tags":["base"]}`, `features=["text"]`, and default candidate parameters `(16, "experiment")` unless otherwise stated. Test one change at a time. For every accepted case, independently construct expected values, compare the source to a pre-call `deepcopy` snapshot of these trusted built-ins, test identity separation of all four mutable containers, and test mutations in both directions. For rejected cases, check exception type and unchanged source; where source branches initially alias, verify the relationship is unchanged too.

| ID | Change to input or parameters | Expected |
|---|---|---|
| B01 | No change | New candidate with batch 16 and appended tag |
| B02 | Empty tags and features | Tags `["experiment"]`, features `[]` |
| B03 | Source tags and features refer to same `['base']` list | Separate output lists; features `['base']` |
| B04 | `new_batch=1` | Accept boundary |
| B05 | `new_batch=128` | Accept boundary |
| B06 | `new_batch=0` | `ValueError` |
| B07 | `new_batch=True` | `TypeError` |
| B08 | `new_tag=""` | `ValueError` |
| B09 | `new_tag="x"*40` | Accept boundary |
| B10 | `new_tag="x"*41` | `ValueError` |
| B11 | Tags contain 99 valid strings | Accept; output tags length 100 |
| B12 | Tags contain 100 valid strings | `ValueError` (no capacity) |
| B13 | Features contain 100 valid strings | Accept; features length 100 |
| B14 | Features contain 101 valid strings | `ValueError` |
| B15 | Features contain a nested list | `TypeError` |
| B16 | Missing `model` | `ValueError` |
| B17 | Unexpected top-level field | `ValueError` |
| B18 | Replace `model` key with integer 1 | `TypeError` |
| B19 | Baseline batch size 0 | `ValueError` |
| B20 | Baseline runtime is a list | `TypeError` |
| B21 | Duplicate tags, `new_tag="base"` | Preserve duplicates |
| B22 | Model is `""` | `ValueError` |

### 9.7 Failure drill and independent variation

Replace the construction of `features` with a direct reference to `base["features"]`. B01 may still have correct initial values, but the independence test must fail immediately. Restore the copy. Next replace the whole result with `deepcopy(base)` followed by appending the tag and updating the batch. With B03, the copy preserves the shared child, so the added tag appears in the copied features too. This violates the branch-independence policy; restore the explicit reconstruction. Do not remove B03 merely because it fails an attractive shorter implementation.

Independent variation: require candidate tags to contain the original tags plus *two* specified strings, preserving order and duplicates. Decide the new capacity rule, test 98/99/100 initial entries, check malformed second tags and ensure neither input list changes after a failed call. Write a revised contract and implement independently. The original contract and code remain the baseline.

## 10. Independent practice — solve without AI first

For each exercise, prepare an IPO description, an object-reference diagram, a test plan, and a short rationale for the chosen ownership policy. Write at least one successful, boundary and failing case before implementation. The solutions are intentionally not included. Use a fresh synthetic input for each test. Capture both returned values and effects on caller-owned objects.

### Exercise A — Non-mutating queue rotation (beginner)

Input: exact list of up to 100 strings. Output: a separate list in which the first item moves to the end. Empty and one-item lists return independent lists with unchanged ordering. Reject non-list input and non-string elements; preserve the source. Do not sort or remove duplicates. Fixtures: `["a","b","c"]` -> `["b","c","a"]`; `[]` -> `[]`; `["a"]` -> `["a"]`; `["a","a"]` -> `["a","a"]`; `[1]` -> `TypeError`. Add a negative length case and a mutation-after-return test. Explain whether slicing is sufficient under this schema.

### Exercise B — Independent matrix rows (beginner to intermediate)

Create a two-dimensional grid of exact integers, `rows` and `cols` each in 0..20, with distinct row lists even when they are empty. All cells start at zero. Reject non-integer sizes (including booleans) and out-of-range sizes. `(2,3)` -> `[[0,0,0],[0,0,0]]`; `(0,3)` -> `[]`; `(2,0)` -> `[[],[]]`; `(-1,2)` -> `ValueError`. Change a single cell and verify no other row changes. Explain why repeating a list of integers is different from repeating a list containing a list. Demonstrate the defective repetition approach and show the counterexample that defeats it.

### Exercise C — Immutable dataset descriptor (intermediate)

Input: exact list of up to 100 exact lists, each containing up to 20 exact strings. Output: tuple of tuples preserving row order and duplicates. Empty rows and empty input are valid; reject wrong types and size bounds. Example `[["train","v1"],["eval"]]` -> `(("train","v1"),("eval",))`; `[[]]` -> `((),)`; `[[1]]` -> `TypeError`. Test source mutation after return, and explain why `tuple(source)` fails the ownership requirement. Do not claim the algorithm freezes arbitrary object graphs; it handles only this schema.

### Exercise D — Clone records with independent nested fields (intermediate)

Input: exact list of up to 50 dictionaries each with exactly `id` (nonempty string, <=40 characters) and `labels` (list of up to 20 nonempty strings, each <=40 characters). Input records and label lists may alias, and IDs may repeat. Return a fresh list with fresh dictionaries and distinct label lists for **every output occurrence**, preserving order, values and duplicates. Reject wrong types, invalid lengths, missing and extra keys. For `[record, record]` where `record={"id":"r1","labels":["train"]}`, changing one output record's labels must not change the other output record or either original occurrence. Empty input returns a fresh empty list. Include an invalid second record after a valid first record and prove that the original is unchanged. Explain why one `deepcopy` of the entire input may preserve aliases contrary to this contract. Design the algorithm manually and justify resource bounds.

### Acceptance criteria for all exercises

- Expected outputs, exception types and ownership assertions are written before implementation.
- All declared normal, boundary, invalid-input and aliasing cases pass.
- The code performs no unauthorized mutation; no silent coercion or fallback changes the declared contract.
- At least one deliberately wrong aliasing implementation is detected by a specific test, then corrected and retested.
- No hidden dependency, external side effect or unbounded recursion is introduced.
- You can explain each line and complete one changed requirement without AI assistance.

## 11. Complexity, memory and engineering trade-offs

Use n for the number of list entries, m for the total number of labels in Lab B, and V/E for the number of distinct reachable objects and reference edges in a nested graph. These are algorithmic estimates under ordinary built-in operations and bounded leaf sizes, not guaranteed wall-clock durations or exact allocator footprints.

| Operation | Typical time | Additional storage | Ownership consequence |
|---|---|---|---|
| Bind another name to existing list | O(1) | O(1) reference/binding | same object |
| Append one element to list | amortized O(1) | amortized O(1) incremental allocation | aliases observe mutation; resize may cost O(n) |
| Shallow-copy list | O(n) | O(n) references | nested children shared |
| Concatenate two lists of lengths n and k | O(n+k) | O(n+k) references | new outer list |
| Build transformed list (Lab A) | O(n) | O(n) output | independent flat list |
| Validate and reconstruct Lab B | O(m+1) | O(m+1) output references | independent known mutable branches |
| Deep-copy ordinary bounded container graph | traversal roughly proportional to graph size, assuming inexpensive leaves and operations | new graph plus memo; recursion stack depends on depth | preserves supported alias topology |

For Lab A, each element is visited once. With n = 3 and offset 2, the algorithm performs three calculations and three appends; it stores three output elements. Doubling n roughly doubles per-element work under fixed assumptions. These are not instruction counts or timing guarantees. An algorithm that repeatedly builds `result = result + [value]` instead of appending copies 1 + 2 + ... + n reference slots across its intermediate lists. That sum is n(n+1)/2. For n = 4, the copied slot count is 10; for n = 1,000 it is 500,500. Thus repeated concatenation in a loop can require quadratic work rather than linear work. A single concatenation in Lab B is appropriate because it happens once on a bounded list.

```python
n = 1000
assert sum(range(1, n + 1)) == n * (n + 1) // 2 == 500500
```

A shallow copy duplicates references, not necessarily the referenced object storage. `sys.getsizeof` reports the size of a particular object, not the complete transitive graph, and sizes depend on implementation and allocator details. A naive recursive sum double-counts shared children and can loop on cycles. Avoid exact byte claims without measuring the relevant interpreter and memory boundary. Detailed profiling is deferred.

### 11.1 Choosing a strategy

- Use assignment when sharing is intended and the owner is clear.
- Use in-place operations for an authorized private working buffer when reducing allocations matters.
- Use a shallow copy when mutable children are absent or intentionally shared.
- Reconstruct a known schema when the desired ownership topology differs from the source or only a bounded portion is needed.
- Consider deep copying for trusted ordinary compound objects when recursive isolation from source is required and preserving internal sharing is acceptable; verify supported types, memory and latency.
- Use a recursively immutable representation for read-only snapshots where it fits the data contract, rather than assuming a fixed outer type is sufficient.

An extra copy may be worth its memory cost to isolate independently operated experiments. Conversely copying a large model or tensor graph on every request can be prohibitive. Establish ownership, latency and memory budgets and use library-specific contracts when you reach NumPy, PyTorch or accelerator-backed buffers. This lesson does not assert that their views, cloning or device-transfer operations follow built-in list semantics.

## 12. Systematic debugging and common misconceptions

When data changes unexpectedly, reproduce a small case before trying to fix it. First state the intended ownership policy. Draw object labels and arrows at every relevant level. Capture an independent expected-value snapshot using an appropriate method for the known schema; record identities only where they diagnose sharing. Execute one operation, inspect source and result, then introduce a mutation into each intended independent branch. Compare to the prewritten expected values. Correct the earliest incorrect binding or copying decision. Rerun both output and ownership tests.

| Symptom | Likely cause | Corrective direction |
|---|---|---|
| Two lists change together | aliases from assignment | construct independent list if required |
| Nested data changes despite `.copy()` | shallow copy shares children | reconstruct or use suitable deep-copy strategy |
| `None` appears after append/sort | rebinding to mutator's return | separate mutation from assignment |
| All matrix rows change together | repeated references | construct each row independently |
| Subsequent function call sees old data | shared mutable default | use appropriate fresh default pattern |
| Tuple content appears to change | referenced mutable child changes | freeze children according to schema |
| Exception still leaves changed state | side effects before failure | validate first or stage private changes |
| Deep copy still shares children within output | original alias topology preserved | explicitly reconstruct distinct branches |
| Read-only proxy reflects new values | proxy is a live view | construct a snapshot if required |

**Debugging challenge:** explain why the following assertions pass even though the intended independent snapshot was never made.

```python
source = [1]
expected = source
source.append(2)
assert source == expected
assert expected == [1, 2]
```

This is a test-oracle defect. A shared expected value moves when the actual value moves. Fix by capturing `[1]` independently or using a shallow copy under this flat integer schema.

```python
source = [1]
expected = source.copy()
source.append(2)
assert expected == [1]
assert source != expected
```

Do not mistake value equality for independence. Do not interpret an implementation-specific integer identity observation as a Python language guarantee. Do not assume immutable containers are always hashable, or that every read-only API is a snapshot. File 21 develops identity, equality and hashing in detail.

## 13. Real-world engineering applications

| Discipline | Why this matters | Appropriate approach at this stage |
|---|---|---|
| Software Engineering | caller-visible side effects and testability | document mutation, test input preservation |
| Backend Engineering | request data accidentally reused between requests | create request-local mutable records, avoid shared defaults |
| Data Engineering | source rows altered during transformation | separate input records from transformed outputs; preserve provenance |
| DevOps/SRE | default configuration modified by an experiment | construct independent configuration candidates |
| Machine Learning | repeated trials accidentally share preprocessing parameters | define independent trial settings and verify leaf types |
| MLOps | reproducibility of configuration snapshots | explicit schema and immutable snapshot representation; actual versioning later |
| Generative AI | prompt/message lists modified across sessions | independent session-owned state; do not retain user data unnecessarily |
| Agent Engineering | tool arguments and state shared across steps | explicit ownership, validation and authorized action boundaries |
| AI Infrastructure | unnecessary large allocations from indiscriminate copying | choose library-specific view/copy policy and profile under budgets |

These are conceptual mappings. Neither guided lab performs production deployment, concurrent access, actual model inference or authorization. Mutability is one design concern among many, not proof of safety or production readiness. Stage-level projects such as the personal expense ledger and configuration-driven data quality pipeline reuse this reasoning when you reach their prerequisites; you do not need to implement those repositories now.

## 14. Mastery assessment, verification and remediation

### 14.1 Knowledge and execution checks

Answer before using the interpreter:

1. Why does `b = a` fail to create an independent backup of a list?
2. Trace `a=[1]; b=a; a=[2]` and compare it to `a=[1]; b=a; a[0]=2`.
3. Why does incrementing a name bound to an integer leave another name's value unchanged?
4. Explain what changes and what does not change when a list inside a tuple is appended to.
5. Compare `a += [2]` and `a = a + [2]` with an existing alias to a list.
6. Why is `record[0] += [2]` on a tuple of lists a potential partial-effect failure?
7. How do shallow copying and deep copying differ? What topology does a memo preserve?
8. Why is `[[0]*2]*3` incorrect for independent rows?
9. Explain the input-ownership guarantee of Lab A and the mutable-branch topology guarantee of Lab B.
10. Why is checking only a returned value insufficient for a non-mutating function?
11. Why is `expected = actual` not a valid snapshot oracle for a mutable record?
12. Explain when one shallow copy is sufficient and when explicit reconstruction is better.

Self-check answers: (1) assignment binds to the same object; (2) in the first example b retains `[1]`, in the second it observes `[2]`; (3) arithmetic produces a result and rebinding does not mutate the integer; (4) tuple references remain fixed, list contents change; (5) list `+=` extends the original, concatenation rebinds a to another list; (6) the list may extend before tuple item assignment fails; (7) shallow copy retains children, recursive copy handles supported descendants and preserves sharing via memo; (8) repeated row references alias; (9) Lab A creates a new flat list, Lab B builds distinct mutable branches even with shared source children; (10) a correct output may accompany input corruption; (11) the expected value can change with the actual value; (12) when leaf/ownership contracts allow sharing, shallow copy can suffice; reconstruct when independent nested branches or different alias topology are required.

### 14.2 Suggested mastery rubric

| Competency | Points | Evidence |
|---|---:|---|
| Concepts and language semantics | 20 | explain bindings, mutation, immutable objects and augmented assignment |
| Object graph tracing | 20 | lists vs integers, nested tuple, shallow/deep graph traces |
| Guided implementation | 20 | both labs, input validation and correct outputs |
| Independent implementation | 20 | four exercises, changed contract, own explanations |
| Verification and debugging | 20 | normal/boundary/negative tests, source-preservation and mutation isolation, deliberate defect detection |

Suggested readiness threshold: at least 80/100 plus mandatory successful demonstration of the three roadmap traces, both labs' required ownership guarantees, intentional failure diagnosis, and at least one independently changed implementation. A numerical score cannot compensate for failure of these critical checks. This is a proposed lesson-level practice rubric; approved stage governance takes precedence.

### 14.3 Remediation map

If you confuse binding and mutation, redraw Sections 2–4 with named objects rather than just values. If you confuse outer and nested ownership, repeat the tuple, matrix and shallow-copy traces in Sections 5–6. If you cannot write a non-mutating implementation, solve Lab A for three values by hand before translating to Python. If Lab B fails only with aliased input lists, revisit graph topology and the distinction between deep copying and branch reconstruction. If the test cannot detect a deliberate defect, rebuild the expected value independently, add identity separation and mutate both input and output after the call.

### 14.4 AI-assisted verification protocol

First read the contract, predict examples, design diagrams and write an implementation manually. After that, you may ask an assistant to critique edge cases, not to replace your reasoning. Verify each suggested API against the interpreter and reference docs. Inspect all assignments and mutator calls, including nested ones; check whether an apparent optimization changes the ownership contract. Protect the prewritten source-preservation tests. A proposed fix that deletes an aliasing test, changes its expected result without a contract revision, or uses the original object as its own expected snapshot must be rejected. Reproduce the actual code, not a claim that tests were run. Disable AI for your changed-requirement task and teach the solution back from first principles.

### 14.5 Evidence record (copy into your learning notes)

| Field | Learner record |
|---|---|
| Date, OS and Python version | |
| Exact example/exercise and source version | |
| Input and prewritten expected output/exception | |
| Before/after object-reference diagram | |
| Observed source and result values | |
| Ownership/isolation test results | |
| Normal, boundary and negative cases | |
| Deliberate defect, failing test and restoration result | |
| Independent changed requirement and result | |
| AI assistance used (if any) and independent verification | |
| Outstanding gaps and remediation | |

Keep evidence local and synthetic. Do not enter real prompts, configuration secrets, customer records or credentials. A completed file design is not evidence that you have completed this assessment.

## 15. Summary and downstream boundaries

Names refer to objects. Assignment of a name does not copy an object. Mutation changes supported state within an object, while rebinding changes a reference held by a name. Mutable and immutable objects can appear in the same graph; an immutable outer container does not recursively freeze its children. Shallow copying creates a new outer structure but may share children. Deep copying is a type-dependent graph operation, not a universal resource-cloning or transaction mechanism. Targeted reconstruction can express precisely which branches must be independent. A robust test checks both expected values and permitted side effects, including failure cases.

Do not advance until you can trace and explain the three required examples, rewrite an in-place operation into a value-producing implementation, verify the output and the source independently, and solve a changed problem without AI. Formal function design, exception handling, concurrency, object protocols and performance profiling are addressed later. File 21 owns full identity, equality, `id()`, `is`, hashing and implementation-specific interning/caching distinctions. File 22 owns general built-in functions; File 23 owns sentinels and missing-versus-empty semantics.

Next topic: [21 — Object Identity, Equality and Hashability](21-object-identity-is-equality-and-hashability.md).
