# 17 — Sets and Unique Values

**Module:** 02-Python-Core-Language-and-Data-Types  
**Subcategory:** SC05-Dictionaries-Sets-and-Membership  
**Level:** Beginner → intermediate foundation  
**Reference language:** Python 3.12; built-ins only for implementation  
**Suggested study time:** 4–6 hours including independent practice; advance according to demonstrated mastery, not elapsed time.

## 1. Purpose and learning objectives

Suppose a monitoring service receives these event identifiers:

```text
EV-103, EV-101, EV-103, EV-102
```

There are four events in the input, but only three distinct identifiers. If the task is to find which identifiers appeared, a Python set is a natural representation. If the task is to count how many times each appeared, a dictionary of counts is more appropriate. If the task is to preserve the exact sequence, a list is more appropriate.

This distinction is the heart of the lesson: choose a collection according to the information the problem requires, not simply the shortest syntax. File 15 introduced dictionaries and File 16 taught their lookup and mutation methods. File 17 builds on those ideas by representing membership without associated values. File 18 will develop relationships between entire sets.

By the end, you should independently be able to:

- Define a set and explain its uniqueness, unordered nature and mutable container semantics.
- Create empty and nonempty sets from literals and existing collections.
- Predict what happens to repeated values and equal objects of different numeric types.
- Explain why elements must support hashing and why a list cannot be inserted directly.
- Test membership using `in` and `not in`, distinguish membership from positions, and compare sets for equality.
- Use `add`, `update`, `remove`, `discard`, `pop`, `clear` and `copy` with appropriate missing-element and mutation contracts.
- Produce deterministic reports without assuming an iteration order.
- Distinguish unordered deduplication, ordered deduplication, duplicate detection, frequency counting and validation.
- Trace, implement, test and defend small uniqueness and allowlist algorithms.
- Explain elementary runtime, memory, safety and engineering trade-offs.

### 1.1 Prerequisites and diagnostic

Review Module 01's input–process–output (IPO), expressions, problem decomposition and state tracing; Files 09–10 on strings; Files 11–14 on sequences and references; Files 15–16 on dictionaries, membership, hashing and mutation. From Computer Fundamentals, recall that data structures are software representations using memory, not separate physical devices.

Answer these before executing code:

1. What is `len([3, 1, 3])`? What information would disappear if repeated values were removed?
2. Does `"A" in {"A": 0}` test a key or a value?
3. Can `("A", 1)` be a dictionary key? What about `["A", 1]`?
4. If two names reference the same mutable dictionary, can mutation through one affect the other?

Answers: 3; multiplicity and potentially position; key; the tuple can, the list cannot; yes. If any answer is unclear, review the corresponding prerequisite before continuing.

### 1.2 Study and execution method

In a disposable local directory, check your interpreter (`python --version`, `python3 --version`, or on Windows `py -3.12 --version` if installed). Save each Python example separately as `lesson17_demo.py` and run with the corresponding interpreter, such as `python lesson17_demo.py`. Every `python` block is self-contained. Blocks marked **Expected exception** intentionally stop and must be run separately. No downloads, credentials, cloud services, privileged commands or packages are needed. Use synthetic values only. Assertions are learning checks; use normal interpreter mode, not `-O`.

For each example: predict → write a trace → run → compare → explain → change an assumption and repeat. Comments showing results are expected outcomes, not your actual execution evidence. Where a result is unordered, test its contents rather than its printed form. A small preview of `for` and `if` is needed for practical examples: `for item in collection:` visits items; an indented `if condition:` block runs when its condition is true. Module 03 teaches these constructs fully. Functions, comprehensions, formal set algebra and detailed algorithm analysis belong to later files/modules.

## 2. What is a set?

A set represents a collection of distinct members. It answers the question "is this value present?" rather than "what is at position 2?" or "what value belongs to this key?". Its members must be hashable (defined in Section 4). The built-in `set` object can change after creation; it does not maintain a sequence of positions or an insertion-order contract.

| Term | Meaning |
|---|---|
| Element/member | An object contained in a set |
| Duplicate | Another occurrence regarded as the same member under the relevant equality rule |
| Distinct count (cardinality) | Number of different members, obtained with `len(s)` |
| Membership | Whether a candidate is present |
| Deduplication | Reducing multiple equivalent occurrences to one representative |
| Hash | An integer used to help locate candidate matches in a hash-based collection |
| Hash collision | Unequal objects with the same hash; not itself proof of duplication |
| Mutation | Changing the contents of an existing object |
| Allowlist | A collection of explicitly accepted values under a defined policy |
| Business key | Fields chosen to identify a domain entity; not necessarily its entire record |

A mental picture (not a memory layout):

```text
Input sequence:     [3] [1] [3]
                      |   |   |
                      v   v   v
Set membership:       { 1, 3 }
                           ^
                       repeated 3 adds no new member
```

The diagram places 1 before 3 for readability only. It says nothing about traversal order.

### 2.1 Distinguish collection contracts

| Collection | What it represents | Repeated values | Positional access | Mutability |
|---|---|---|---|---|
| `list` | Ordered sequence | Preserved | Yes | Mutable |
| `tuple` | Ordered sequence | Preserved | Yes | Immutable container |
| `dict` | Keys mapped to values, insertion order | Unique keys; values may repeat | Key access, not sequence indexing | Mutable |
| `set` | Membership of distinct hashable objects | Collapsed by equality | No | Mutable |

For a transaction log, preserve the original list for audit. Use a set to answer whether an ID was encountered. Use a dictionary when you need counts or per-ID records. Do not replace one with another until you know what information may be discarded.

```python
labels = ["INFO", "ERROR", "INFO"]
unique_labels = set(labels)
counts = {"INFO": 2, "ERROR": 1}
assert len(labels) == 3
assert len(unique_labels) == 2
assert unique_labels == {"INFO", "ERROR"}
assert counts["INFO"] == 2
print(len(labels), len(unique_labels), counts["INFO"])
# Expected: 3 2 2
```

The input has three occurrences; the set has two members; the dictionary retains the frequency information.

## 3. Creating sets

### 3.1 Nonempty literals

A literal is source syntax for constructing a value. Inside braces, use comma-separated elements without a colon. A dictionary instead has `key: value` pairs.

```python
colors = {"red", "blue", "red"}
single = {"red"}
mapping = {"red": 1}
assert colors == {"red", "blue"}
assert len(colors) == 2
assert len(single) == 1
assert type(mapping) is dict
print(sorted(colors))
# Expected: ['blue', 'red']
```

`sorted` creates a new list in sorted order. Here the elements are comparable strings. It is not changing the set, nor does it imply that the set has an internal alphabetical order.

### 3.2 Empty set versus empty dictionary

```python
seen = set()
empty_mapping = {}
assert type(seen) is set
assert type(empty_mapping) is dict
assert len(seen) == len(empty_mapping) == 0
print(type(seen).__name__, type(empty_mapping).__name__)
# Expected: set dict
```

Use `set()` when you need a fresh empty set. `{}` constructs an empty dictionary. This difference matters when initializing an algorithm's state.

**Expected exception — AttributeError:**

```python
seen = {}
seen.add("ID-1")
```

The dictionary does not offer a set's `add` method. Fix the initializer, not the method name, if the intended state is membership.

### 3.3 Conversion from an iterable

An iterable supplies elements one after another. `set(iterable)` reads those elements and creates a new set; it does not automatically treat every iterable as a single element.

```python
numbers = [3, 1, 3]
unique = set(numbers)
assert unique == {1, 3}
assert len(unique) == 2
assert numbers == [3, 1, 3]
print(sorted(unique))
# Expected: [1, 3]
```

```python
assert set((2, 2, 5)) == {2, 5}
assert set([]) == set()
assert set("banana") == {"b", "a", "n"}
assert set({"A": 10, "B": 10}) == {"A", "B"}
assert {"banana"} != set("banana")
print(sorted(set("banana")))
# Expected: ['a', 'b', 'n']
```

A string yields individual Unicode code points as one-character strings. A dictionary yields keys. To deduplicate dictionary values, explicitly use `.values()` if those values are hashable. For a whole word, use a one-element literal or a collection containing that word.

**Expected exception — TypeError:**

```python
unique = set(42)
```

The integer is not iterable. Use `{42}` to represent one member.

### 3.4 What information is lost during conversion?

```python
first = ["A", "B", "A"]
second = ["B", "A"]
assert first != second
assert set(first) == set(second)
print(len(first), len(second), len(set(first)))
# Expected: 3 2 2
```

Multiple different sequences can produce the same set. Therefore the original sequence cannot in general be reconstructed from the set. Keep original input when multiplicity, order, timestamps, associated payloads or provenance matter.

## 4. Hashability and equality: how uniqueness works

### 4.1 Equality is not the same as identity

A member is not necessarily a unique object in memory. For ordinary well-behaved hashable objects, equal values are represented by one member even if supplied multiple times. Identity asks whether two names refer to the same object (`is`); equality asks whether values compare equal (`==`). Review File 15; File 21 owns the detailed data model.

```python
assert 1 == 1.0 == True
assert hash(1) == hash(1.0) == hash(True)
values = {1, 1.0, True}
assert len(values) == 1
assert 1.0 in values
assert True in values
print(len(values))
# Expected: 1
```

Python's built-in numeric types can compare equal across type boundaries. Do not use an unqualified set of mixed booleans, integers and floats if your business contract distinguishes those types. Validate the input type or include an explicit type tag in the key.

```python
keys = {("int", 1), ("float", 1.0), ("bool", True)}
assert len(keys) == 3
print(len(keys))
# Expected: 3
```

The tags are explicit data modelling choices, not automatic Python behaviour.

```python
names = {"ALPHA", "alpha", "alpha "}
assert len(names) == 3
assert "Alpha" not in names
print(len(names))
# Expected: 3
```

Case and whitespace affect string equality. Whether they should matter for a domain identifier is a requirements decision.

### 4.2 What can be an element?

A hashable object has a stable hash during its lifetime and supports equality comparisons; equal hashable objects must have equal hashes. Most ordinary immutable scalar values are hashable. A tuple is hashable only when its contents are hashable. Mutable built-in containers such as lists, dictionaries and sets cannot be stored as set members.

| Candidate | Valid member? | Reason |
|---|---|---|
| `42` | Yes | Integer is hashable |
| `"ID-1"` | Yes | String is hashable |
| `None` | Yes | Hashable singleton |
| `( "A", 2 )` | Yes | Tuple of hashable components |
| `( "A", [2] )` | No | Tuple contains a list |
| `["A", 2]` | No | List is unhashable |
| `{"id": "A"}` | No | Dictionary is unhashable |
| `{1, 2}` | No | Mutable set is unhashable |

This rule is about hashability, not a universal equivalence between mutability and hashability. Some user-defined objects have identity-based hashing even if their attributes can change; advanced object design is deferred.

```python
coordinates = {(0, 1), (0, 1), (1, 0)}
assert len(coordinates) == 2
assert (1, 0) in coordinates
assert None in {None, "unknown"}
print(sorted(coordinates))
# Expected: [(0, 1), (1, 0)]
```

**Expected exception — TypeError:**

```python
bad = {[1, 2]}
```

**Expected exception — TypeError:**

```python
bad = {("A", [2])}
```

**Expected exception — TypeError:**

```python
bad = {{"id": "A"}}
```

**Expected exception — TypeError:**

```python
bad = {{1, 2}}
```

A tuple conversion can be useful for a flat sequence of hashable components, but does not recursively make nested lists hashable. Choose a representation only when it preserves the intended meaning.

```python
point = [10, 20]
unique_points = {tuple(point)}
point[0] = 99
assert unique_points == {(10, 20)}
print(sorted(unique_points))
# Expected: [(10, 20)]
```

The tuple created from the flat list is an independent immutable container. Changing the list's binding to its first value does not change the tuple's contents.

### 4.3 Hash table intuition (CPython model)

CPython implements sets using a hash table, an arrangement of storage locations used to find candidate elements without scanning the entire collection in the usual case. The following is a conceptual explanation, not an exact description of the implementation's probing or resizing algorithm.

```text
Candidate object
       |
       v
Compute hash
       |
       v
Find candidate table locations
       |
       v
Identity/equality match? ---- yes ---> member already present
       |
       no
       v
Continue search as needed; if absent, insert on add
```

Hash values are not unique fingerprints. Equal hash values can belong to unequal objects. Python must distinguish them correctly rather than discarding every object with a matching hash.

```python
assert hash(-1) == hash(-2)  # CPython integer collision example
assert -1 != -2
values = {-1, -2}
assert len(values) == 2
assert -1 in values and -2 in values
print(len(values))
# Expected on CPython: 2
```

The exact collision in this example is an implementation observation, not a portable guarantee about every interpreter. Never use `hash(x)` alone as an identifier, a security token or persistent deduplication key. Some hashes, notably strings in default CPython settings, are randomized between interpreter processes. Hash tables can resize as contents change. Equal values have equal hashes, but the reverse does not follow.

### 4.4 Numeric precision and exceptional values

Deduplication is based on exact equality, not closeness. Revisit File 07 for floating-point representations.

```python
assert 0.1 + 0.2 != 0.3  # ordinary CPython binary floats
assert len({0.1 + 0.2, 0.3}) == 2
assert len({0.0, -0.0}) == 1
print(len({0.1 + 0.2, 0.3}))
# Expected on ordinary binary64 Python: 2
```

```python
first_nan = float("nan")
second_nan = float("nan")
assert first_nan != first_nan
assert first_nan is not second_nan
assert len({first_nan, second_nan}) == 2
assert first_nan in {first_nan}
print(len({first_nan, second_nan}))
# Expected on CPython: 2
```

NaN is a non-reflexive value: it does not compare equal to itself. Built-in containers can also recognize the same object by identity, which explains the last membership check. Do not interpret a set as a universal data-cleaning mechanism. Decide how to handle non-finite values, missing data and approximate numeric equivalence before deduplicating. Approximate equality may not be transitive, so it cannot generally replace ordinary set equality without a separately defined grouping policy.

## 5. Membership, length, equality and unordered iteration

### 5.1 Membership queries

`candidate in members` is a Boolean expression. `not in` reverses the presence test. Membership is about complete elements, not substrings or associated values.

```python
allowed = {"train", "validation", "test"}
assert "train" in allowed
assert "production" not in allowed
assert "val" not in allowed
print("validation" in allowed, "production" in allowed)
# Expected: True False
```

```python
assert "AI" in "AI engineering"
assert "AI" not in {"AI engineering"}
assert "AI" in {"AI engineering", "AI"}
print("AI" in {"AI engineering"})
# Expected: False
```

**Expected exception — TypeError:**

```python
allowed = {("A", 1)}
print(["A", 1] in allowed)
```

A membership candidate normally must be hashable. There is a special built-in convenience for searching a mutable set against a set containing an equivalent immutable `frozenset`; File 18 explains that exception. Do not assume arbitrary unhashable candidates return `False` instead of raising an error.

### 5.2 Cardinality and set equality

```python
left = {"A", "B"}
right = {"B", "A", "A"}
assert left == right
assert len(right) == 2
assert left is not right
assert left != ["A", "B"]
print(left == right, len(right))
# Expected: True 2
```

Two ordinary sets with the same membership compare equal regardless of the textual order in which members were supplied. Equality does not require identity. A list with similar-looking contents is not an equal set. More relational comparisons are deferred to File 18.

### 5.3 No index, no slice, no promised first element

A set is iterable but is not a sequence. It is not valid to request the first or third element by index. No insertion order, sort order or random order is promised. An unchanged set may happen to traverse consistently in an environment; that observation is not an ordering contract.

**Expected exception — TypeError:**

```python
values = {"A", "B", "C"}
print(values[0])
```

**Expected exception — TypeError:**

```python
values = {"A", "B", "C"}
print(values[0:2])
```

```python
values = {"B", "C", "A"}
visited = []
for value in values:
    visited.append(value)
assert len(visited) == 3
assert set(visited) == values
print(sorted(visited))
# Expected: ['A', 'B', 'C']
```

We can assert that every member was visited once without asserting the order. If a report requires a particular order, specify it as an output rule and construct a suitable sequence. `list(values)` alone makes the observed traversal into a list but does not create a reliable ordering rule.

```python
values = {"model-c", "model-a", "model-b"}
report = sorted(values)
assert report == ["model-a", "model-b", "model-c"]
assert type(report) is list
assert values == {"model-a", "model-b", "model-c"}
print(report)
# Expected: ['model-a', 'model-b', 'model-c']
```

**Expected exception — TypeError:**

```python
values = {1, "1"}
print(sorted(values))
```

Sorting arbitrary heterogeneous objects may fail because they have no shared ordering rule. A homogeneous type contract is preferable for ordinary reporting; a domain-specific sort key may be needed later. Do not silently stringify values just to avoid the error, because that can erase distinctions.

## 6. Mutation and method contracts

Mutation changes the existing container; assignment can instead rebind a name to a different object. A method call can return a value, mutate state, do both or fail. Predict all three outcomes (return, state, error) before choosing a method.

| Operation | Purpose | Return on success | Missing element |
|---|---|---|---|
| `s.add(x)` | Include one member | `None` | Inserts it |
| `s.update(iterable)` | Include members supplied by an iterable | `None` | Inserts absent members |
| `s.remove(x)` | Delete a required member | `None` | `KeyError` |
| `s.discard(x)` | Delete a member if present | `None` | No change |
| `s.pop()` | Delete and return an arbitrary member | Removed member | `KeyError` on empty set |
| `s.clear()` | Remove all members | `None` | Empty remains empty |
| `s.copy()` | Create a shallow copy | New set | Not applicable |

This table describes the normal hashable-element cases. Invalid argument types may cause other errors.

### 6.1 Add one member

```python
seen = set()
result = seen.add("A")
assert result is None
assert seen == {"A"}
seen.add("A")
assert seen == {"A"}
seen.add("B")
assert seen == {"A", "B"}
print(sorted(seen))
# Expected: ['A', 'B']
```

| Step | Operation | Membership afterward | Count |
|---|---|---|---:|
| 0 | Initialize | empty | 0 |
| 1 | Add A | A | 1 |
| 2 | Add A again | A | 1 |
| 3 | Add B | A, B | 2 |

Adding an existing ordinary member is idempotent with respect to set membership: repeating the operation produces no new member. This does not imply that a separate business transaction is idempotent or that an entire workflow is safe to replay.

```python
seen = {"A"}
returned = seen.add("B")
assert returned is None
assert seen == {"A", "B"}
print(returned)
# Expected: None
```

Do not write `seen = seen.add("B")`; the assignment would replace the binding with `None`. This is the same method-return trap seen in earlier list and dictionary lessons.

### 6.2 Add multiple members

```python
seen = {"A"}
returned = seen.update(["A", "B", "C", "B"])
assert returned is None
assert seen == {"A", "B", "C"}
seen.update(("D",), ["E", "A"])
assert seen == {"A", "B", "C", "D", "E"}
print(sorted(seen))
# Expected: ['A', 'B', 'C', 'D', 'E']
```

`add` takes one member; `update` consumes one or more iterables. Compare them when the argument is a string or tuple:

```python
whole = set()
whole.add("AB")
parts = set()
parts.update("AB")
assert whole == {"AB"}
assert parts == {"A", "B"}
assert whole != parts
print(sorted(whole), sorted(parts))
# Expected: ['AB'] ['A', 'B']
```

```python
pair_members = set()
pair_members.add(("A", 1))
assert pair_members == {("A", 1)}
individual_members = set()
individual_members.update(("A", 1))
assert individual_members == {"A", 1}
print(len(pair_members), len(individual_members))
# Expected: 1 2
```

**Expected exception — TypeError:**

```python
seen = set()
seen.add(["A", "B"])
```

If the requirement is to add both IDs, use `update` on a valid list of IDs. If a list represents one entity, design an appropriate hashable key instead.

Bulk mutation should not be treated as an all-or-nothing transaction. A failure while processing an iterable may leave earlier valid members inserted. For simple finite inputs that must be validated as a batch, construct a separate candidate set first and only publish a new state after validation. This is a local program-design technique, not a database transaction.

### 6.3 Required versus optional removal

```python
active = {"A", "B"}
result = active.remove("A")
assert result is None
assert active == {"B"}
result = active.discard("missing")
assert result is None
assert active == {"B"}
active.discard("B")
assert active == set()
print(len(active))
# Expected: 0
```

**Expected exception — KeyError:**

```python
active = {"A"}
active.remove("B")
```

Choose `remove` when absence violates the stated contract and should be surfaced. Choose `discard` when absence is an acceptable no-op. Do not suppress unexpected failures merely to make a program continue.

### 6.4 Arbitrary removal with pop

```python
pending = {"job-1", "job-2", "job-3"}
before = pending.copy()
selected = pending.pop()
assert selected in before
assert selected not in pending
assert len(pending) == len(before) - 1
pending.add(selected)
assert pending == before
print(len(pending))
# Expected: 3
```

Do not predict which job was removed. `pop()` is neither a queue (first-in first-out) nor a stack (last-in first-out), nor a fair random sampler. If order or fairness matters, use an appropriate data structure and policy.

**Expected exception — KeyError:**

```python
empty = set()
empty.pop()
```

### 6.5 Clear, aliasing and copying

```python
original = {"A", "B"}
alias = original
snapshot = original.copy()
original.add("C")
assert alias == {"A", "B", "C"}
assert snapshot == {"A", "B"}
assert alias is original
assert snapshot is not original
alias.clear()
assert original == set()
assert snapshot == {"A", "B"}
print(sorted(snapshot))
# Expected: ['A', 'B']
```

```text
Before clear:
 original ----+
              +----> Set #1 {A, B, C}
 alias -------+
 snapshot ---------> Set #2 {A, B}
After clear:
 original ----+
              +----> Set #1 empty
 alias -------+
 snapshot ---------> Set #2 {A, B}
```

A shallow copy creates a distinct container but does not recursively duplicate objects. Here all members are immutable strings. The more general rules of sharing and object identity are developed later.

```python
original = {"A"}
alias = original
original = set()
assert original == set()
assert alias == {"A"}
assert original is not alias
print(sorted(alias))
# Expected: ['A']
```

Rebinding the name differs from clearing the original shared set. Decide whether the consumer expects a shared live state or a separate snapshot.

### 6.6 Do not change membership during traversal

Changing the membership while iterating over the same set is unsafe. It may cause runtime errors or unexpected traversal. Do not rely on changes keeping the same size either.

**Expected exception — RuntimeError on CPython:**

```python
values = {1, 2, 3}
for value in values:
    values.remove(value)
```

The example may already have removed a member before failing; it is not a safe all-or-nothing operation. Traverse a separate snapshot if you must remove from the original, or build a new set.

```python
values = {"active", "expired", "disabled"}
for value in values.copy():
    if value != "active":
        values.remove(value)
assert values == {"active"}
print(sorted(values))
# Expected: ['active']
```

```python
source = {"active", "expired", "disabled"}
kept = set()
for value in source:
    if value == "active":
        kept.add(value)
assert kept == {"active"}
assert len(source) == 3
print(sorted(kept))
# Expected: ['active']
```

Snapshot mutation and new-result construction both require additional storage. The new-result approach is particularly useful when the input must remain unchanged. Iteration is deliberately simple here; comprehensions and transformation patterns receive full treatment in Module 05.

## 7. From requirements to uniqueness algorithms

Before writing a solution, establish the definition of "same", what output is required, what happens to invalid input and what must remain unchanged.

| Requirement | Suitable representation |
|---|---|
| Which IDs appeared, order irrelevant | Set |
| Distinct IDs in sorted order | Set plus sorted list |
| Distinct IDs in first-occurrence order | Output list plus seen set |
| IDs that occurred at least twice | Seen set plus duplicate set |
| Number of occurrences per ID | Dictionary of counts (File 16) |
| Every event in exact original order | Original sequence |
| Conflicting payloads for one ID | Dictionary or grouped records with explicit conflict policy |

A set alone cannot determine which member appeared twice after the original sequence has been discarded. Detect duplicates before throwing away multiplicity.

### 7.1 Quantifying duplicates correctly

If `n` is the input count and `u` is its distinct count, `n - u` is the number of occurrences beyond the first per distinct member. It is not necessarily the number of distinct duplicated IDs.

```python
ids = ["A", "A", "A", "B", "C", "C"]
unique_count = len(set(ids))
extra_occurrences = len(ids) - unique_count
assert unique_count == 3
assert extra_occurrences == 3
print(unique_count, extra_occurrences)
# Expected: 3 3
```

Here A occurs three times, contributing two extras; C occurs twice, contributing one extra. There are only two distinct duplicated IDs, A and C. For empty input both counts are zero. Never divide by the input count when computing a duplicate rate without defining the zero-input policy.

### 7.2 Define a business key before deduplicating records

```python
records = [
    {"id": "A", "amount": 100},
    {"id": "A", "amount": 200},
    {"id": "B", "amount": 100},
]
unique_ids = set()
record_keys = set()
for record in records:
    unique_ids.add(record["id"])
    record_keys.add((record["id"], record["amount"]))
assert len(unique_ids) == 2
assert len(record_keys) == 3
print(len(unique_ids), len(record_keys))
# Expected: 2 3
```

The first key identifies the entity. The second distinguishes the ID/amount pairs. Which is correct depends on whether the business rule treats different amounts for the same ID as valid updates, conflicting records or duplicate events. This example intentionally does not choose a financial reconciliation policy. Preserve original records for investigation.

### 7.3 Normalization must be explicit

```python
raw = [" ERROR ", "error", "INFO"]
normalized = set()
for label in raw:
    normalized.add(label.strip().lower())
assert normalized == {"error", "info"}
assert raw == [" ERROR ", "error", "INFO"]
print(sorted(normalized))
# Expected: ['error', 'info']
```

Normalization intentionally changes the equality relation by mapping raw values into a canonical representation. It is appropriate only when the domain specifies case-insensitive, whitespace-tolerant labels. It may be inappropriate for identifiers, access credentials and exact data contracts. Unicode text may require additional explicit normalization rules, which this lesson does not define. Keep the raw value when audit or error reporting requires it.

## 8. Guided lab A — Deduplicate and detect repeated identifiers

### 8.1 Problem statement and contract

A small local monitoring report receives a finite list of synthetic event IDs. It must preserve the input for investigation, report each distinct ID, and separately identify IDs that occurred more than once. The aim is to practice a stateful set algorithm, not build a durable event-processing system.

- Input: a finite list of valid, case-sensitive, nonempty strings; the numeric warm-up uses ordinary integers instead. Assume validation has already occurred for this lab. No real customer data.
- Output: distinct members, repeated members and number of extra occurrences. For the report, sort homogeneous strings lexicographically.
- Empty input: all results empty or zero.
- Repeated input: report a repeated ID once in the repeated-members output, regardless of multiplicity.
- Preserve the original list. Do not infer duplicate counts from a discarded sequence.
- Non-goals: normalization, persistent storage, distributed coordination, exactly-once delivery and counting per-ID frequencies.

### 8.2 Warm-up: the required `[3, 1, 3]` exercise

Before execution, write the input count, distinct count and expected membership of 1, 2 and 3. Draw three steps of the following algorithm.

```text
seen = empty set
FOR each number in the original list:
    add number to seen
REPORT distinct count, membership and sorted representation
```

| Step | Number | Seen (displayed in sorted order) | Count |
|---:|---:|---|---:|
| 0 | — | empty | 0 |
| 1 | 3 | 3 | 1 |
| 2 | 1 | 1, 3 | 2 |
| 3 | 3 | 1, 3 | 2 |

```python
numbers = [3, 1, 3]
seen = set()
for number in numbers:
    seen.add(number)
assert seen == set(numbers) == {1, 3}
assert len(seen) == 2
assert 1 in seen and 3 in seen and 2 not in seen
assert numbers == [3, 1, 3]
print(sorted(seen))
print(1 in seen, 2 in seen, 3 in seen)
# Expected: [1, 3]
# Expected: True False True
```

Now compare with `set(numbers)` and explain why both approaches represent the same membership, although their construction mechanisms are not identical at the source-code level. Try printing the raw set in your own session and record the observed order only as an observation. Do not convert that observation into a test contract.

### 8.3 Extend the algorithm to detect repeated IDs

We maintain two sets:

- `seen`: every ID that has appeared so far.
- `repeated`: IDs for which at least two occurrences have appeared so far.

For each input, test membership **before adding it**. Adding first would make every ID appear to be a duplicate.

```text
START
  |
  v
Initialize seen and repeated as empty sets
  |
  v
Next ID available? ---- no ----> Report results ----> END
  |
 yes
  v
ID already in seen?
  |              |
 yes             no
  |              |
  v              |
Add to repeated  |
  |              |
  +------+-------+
         v
     Add to seen
         |
         +----> Next ID available?
```

Pseudocode:

```text
seen = empty set
repeated = empty set
FOR each ID in input:
    IF ID is already in seen:
        add ID to repeated
    add ID to seen
extra = length(input) - length(seen)
REPORT sorted seen, sorted repeated, extra
```

Dry run for `EV-103, EV-101, EV-103, EV-102, EV-103` (abbreviated numbers below):

| Processed ID | Was already seen? | Seen | Repeated | Extra so far |
|---|---|---|---|---:|
| Initial | — | empty | empty | 0 |
| 103 | No | 103 | empty | 0 |
| 101 | No | 101, 103 | empty | 0 |
| 103 | Yes | 101, 103 | 103 | 1 |
| 102 | No | 101, 102, 103 | 103 | 1 |
| 103 | Yes | 101, 102, 103 | 103 | 2 |

### 8.4 Implementation

```python
ids = ["EV-103", "EV-101", "EV-103", "EV-102", "EV-103"]
seen = set()
repeated = set()
for event_id in ids:
    if event_id in seen:
        repeated.add(event_id)
    seen.add(event_id)
extra = len(ids) - len(seen)
assert seen == {"EV-101", "EV-102", "EV-103"}
assert repeated == {"EV-103"}
assert extra == 2
assert ids == ["EV-103", "EV-101", "EV-103", "EV-102", "EV-103"]
print(sorted(seen))
print(sorted(repeated))
print(extra)
# Expected: ['EV-101', 'EV-102', 'EV-103']
# Expected: ['EV-103']
# Expected: 2
```

Line-by-line reasoning:

1. The list is the source; neither algorithm set aliases it.
2. Empty sets represent no previously seen or repeated IDs.
3. Each loop iteration examines exactly one input occurrence.
4. If the ID was already seen, the current occurrence proves repetition. Adding it repeatedly does not create multiple copies in `repeated`.
5. Add the current ID to `seen` whether it was new or repeated.
6. Compute extras from the retained input length and final distinct count. Sorting is a display step only.

### 8.5 Why the algorithm is correct

A loop invariant is a condition that should hold before and after each completed iteration. After processing the first `k` items:

- `seen` equals the distinct IDs in that prefix.
- `repeated` equals the IDs occurring at least twice in that prefix.
- `len(seen)` is at most `k`.

Initially the prefix is empty and both sets are empty. For a new ID, adding it changes only `seen` and establishes its first occurrence. For an existing ID, adding it to `repeated` establishes or preserves repeated membership, and adding it to `seen` is a no-op. No other ID's occurrence count changes. Therefore both invariants remain true. The finite list yields exactly `n` iterations; when complete, the invariants describe the entire input. The arithmetic `n - u` counts occurrences beyond one per distinct ID.

### 8.6 Test plan: write expectations before running

| Case | Input | Expected distinct | Expected repeated | Extra |
|---|---|---|---|---:|
| A1 | `[]` | empty | empty | 0 |
| A2 | `["A"]` | A | empty | 0 |
| A3 | `["A", "B"]` | A, B | empty | 0 |
| A4 | `["A", "A", "A"]` | A | A | 2 |
| A5 | `["B", "A", "B", "A"]` | A, B | A, B | 2 |
| A6 | `["A", "a"]` | A, a | empty | 0 |

Adapt the implementation's input and assertions for each case. The original assertions are specific to the worked example, not universal. For each, record the original input before execution, expected membership and observed membership. A wrong result must fail at least one meaningful check.

### 8.7 Independent variation: preserve first-occurrence order

Change the contract: the distinct output must now be a list in first-occurrence order. For `["B", "A", "B", "C", "A"]`, the result must be `["B", "A", "C"]`, not the sorted list `["A", "B", "C"]`. Keep `seen` for membership and design an output list. Do not use a copied answer or an AI-generated implementation until after your independent attempt. Explain the invariant relating output membership and order to the prefix of input already processed. Test empty, all-equal, all-distinct and nonalphabetical inputs. The full reference implementation is intentionally withheld for this variation.

## 9. Guided lab B — Validate an allowed category list

### 9.1 Problem and input policy

A simulated machine-learning data ingestion step reads dataset split labels. Only `train`, `validation` and `test` are accepted. Case and whitespace are significant in this exercise; no normalization is performed. The label collection is a finite list of synthetic built-in strings and selected malformed values (including lists and integers). The program must identify each rejected occurrence with its zero-based position and a reason code, preserve accepted occurrences and their original order, and separately report unique accepted categories.

This is validation, not authorization. A valid split label does not establish that a requester may access data. No actual data or external service is used.

Type policy: only objects of the exact built-in `str` type are accepted in this exercise, to keep the interface narrow and predictable. `type(label) is str` is a small preview of File 21/22. Other applications may deliberately accept subclasses and use `isinstance`; choose according to the contract.

| Input | Result |
|---|---|
| `"train"` | Accepted |
| `"Test"` | Unknown category |
| `" test "` | Unknown category |
| `""` | Unknown category |
| `None` or `[]` | Invalid type, no membership query attempted |

### 9.2 Design and pseudocode

Use an allowlist set because no associated values or order are needed for validation. Use a list for accepted occurrences because multiplicity and order matter. Use another set for accepted distinct categories and a list of `(index, reason)` tuples for rejected occurrences. Do not put malformed objects into a set simply to deduplicate them: lists are unhashable, and collapsing rejected occurrences would erase positions.

```text
allowed = predefined set of split labels
accepted = empty list
unique_accepted = empty set
rejected = empty list
position = 0
FOR each label in input:
    IF label is not exactly a string:
        append (position, INVALID_TYPE) to rejected
    ELSE IF label is not in allowed:
        append (position, UNKNOWN_CATEGORY) to rejected
    ELSE:
        append label to accepted
        add label to unique_accepted
    increase position by 1
REPORT accepted, sorted unique_accepted, rejected
```

`elif` is a second conditional branch, checked only when the preceding condition was false; `else` is the fallback branch. This ordering protects membership from malformed unhashable inputs.

### 9.3 Implementation

```python
labels = ["train", "Train", "test", "train", None, ["test"], "", "validation"]
allowed = {"train", "validation", "test"}
accepted = []
unique_accepted = set()
rejected = []
position = 0
for label in labels:
    if type(label) is not str:
        rejected.append((position, "INVALID_TYPE"))
    elif label not in allowed:
        rejected.append((position, "UNKNOWN_CATEGORY"))
    else:
        accepted.append(label)
        unique_accepted.add(label)
    position += 1
assert accepted == ["train", "test", "train", "validation"]
assert unique_accepted == {"train", "test", "validation"}
assert rejected == [(1, "UNKNOWN_CATEGORY"), (4, "INVALID_TYPE"), (5, "INVALID_TYPE"), (6, "UNKNOWN_CATEGORY")]
assert len(accepted) + len(rejected) == len(labels)
assert labels == ["train", "Train", "test", "train", None, ["test"], "", "validation"]
assert allowed == {"train", "validation", "test"}
print(accepted)
print(sorted(unique_accepted))
print(rejected)
# Expected: ['train', 'test', 'train', 'validation']
# Expected: ['test', 'train', 'validation']
# Expected: [(1, 'UNKNOWN_CATEGORY'), (4, 'INVALID_TYPE'), (5, 'INVALID_TYPE'), (6, 'UNKNOWN_CATEGORY')]
```

### 9.4 Execution trace and correctness

| Position | Value | Decision | Accepted count | Distinct count | Rejected count |
|---:|---|---|---:|---:|---:|
| 0 | train | Accept | 1 | 1 | 0 |
| 1 | Train | Unknown | 1 | 1 | 1 |
| 2 | test | Accept | 2 | 2 | 1 |
| 3 | train | Accept | 3 | 2 | 1 |
| 4 | None | Invalid type | 3 | 2 | 2 |
| 5 | list containing test | Invalid type | 3 | 2 | 3 |
| 6 | empty string | Unknown | 3 | 2 | 4 |
| 7 | validation | Accept | 4 | 3 | 4 |

After `k` items, `position == k`, each processed occurrence belongs to exactly one of the accepted or rejected outputs, and `unique_accepted == set(accepted)`. The accepted list preserves relative input order. The rejected positions are strictly increasing because each step processes one successive input. All invariants hold initially for empty outputs. Exactly one branch updates the relevant output per item, and the position increments once. Termination follows from a finite input list. The final acceptance/rejection reconciliation is useful, but it cannot alone prove that the decisions are correct; verify exact expected results too.

### 9.5 Test plan

| Case | Input | Accepted | Distinct | Rejected (position, reason) |
|---|---|---|---|---|
| B1 | `[]` | `[]` | empty | `[]` |
| B2 | `["train", "train"]` | both occurrences | train | none |
| B3 | `["Train", " test "]` | none | empty | 0 unknown; 1 unknown |
| B4 | `[[], 1, None, True, {}]` | none | empty | positions 0–4 invalid type |
| B5 | `["", "validation", "test"]` | validation, test | both | 0 unknown |
| B6 | `["test", "x", "test"]` | test, test | test | 1 unknown |

Use the exact codes `UNKNOWN_CATEGORY` and `INVALID_TYPE`. Record the expected and observed result for each case. Confirm that the source list and allowlist remain unchanged. An empty input is valid in this isolated algorithm; a later ingestion contract may require at least one record and impose a different policy.

### 9.6 Independent variation: case-insensitive labels with audit

A new stakeholder requires leading/trailing whitespace removal and case-insensitive matching for these ASCII category labels. Change the policy explicitly; preserve the original position and raw input for each transformation, and report the normalized value for accepted labels. Reject malformed types before string processing. Write your own algorithm, acceptance criteria and examples before implementation. Include `" TRAIN "`, `"Test"`, `""`, `None`, and `[]`. Explain why the old and new policies disagree on some inputs and why silently changing the policy would be a defect. Do not treat these synthetic labels as secrets or expand to real data.

## 10. Independent coding exercises (no AI first attempt)

Complete these after both guided labs. Write a short IPO statement, a data contract, a dry run, test expectations and an implementation. You may use the built-in Python reference or your own notes, but do not outsource the first implementation. These problems deliberately leave implementation choices to you.

### Exercise A — Unique model names and membership

**Difficulty:** Beginner. Input is a finite list of case-sensitive nonempty strings and a query string. Report unique names in sorted order, their count, and whether the query is present. Preserve input. Use a set. No normalization.

| Input, query | Expected sorted names | Count | Present |
|---|---|---:|---|
| `["m2", "m1", "m2"]`, `"m1"` | m1, m2 | 2 | True |
| `[]`, `"m1"` | empty | 0 | False |
| `["M1", "m1"]`, `"M1"` | M1, m1 | 2 | True |
| `["m1"]`, `"m"` | m1 | 1 | False |

Acceptance: exact report, original input unchanged, no indexing into a set, no assertion on raw iteration order. Explain why substring membership would be wrong.

### Exercise B — Reconcile repeated request IDs

**Difficulty:** Beginner → intermediate. Given finite valid string IDs, report distinct repeated IDs in sorted order and extra-occurrence count. Additionally produce a list of positions of every occurrence after its first occurrence, in original order. Positions are zero-based.

| Input | Repeated | Extras | Positions |
|---|---|---:|---|
| `["B", "A", "B", "B", "A"]` | A, B | 3 | 2, 3, 4 |
| `[]` | empty | 0 | empty |
| `["A", "B", "C"]` | empty | 0 | empty |
| `["A", "A", "A"]` | A | 2 | 1, 2 |

Acceptance: `len(positions) == extras`; this is necessary but also compare exact positions. Explain why adding before checking breaks the algorithm. Use an independent manual tally or the File 16 dictionary counting method to verify repeated membership.

### Exercise C — Distinct composite keys

**Difficulty:** Intermediate. Input consists of finite valid `(dataset_id, sample_id)` tuples of strings. Return the number of distinct pairs and sorted distinct pairs; separately report how many distinct `sample_id` values exist. Case-sensitive, no normalization. Preserve input. Pair identity is the required uniqueness rule for samples in different datasets.

| Input | Distinct pairs | Distinct sample IDs |
|---|---:|---:|
| `[("d1", "s1"), ("d2", "s1"), ("d1", "s1")]` | 2 | 1 |
| `[]` | 0 | 0 |
| `[("d1", "s1"), ("d1", "s2")]` | 2 | 2 |

For the first case the sorted result is `[("d1", "s1"), ("d2", "s1")]`. Explain why deduplicating only on `sample_id` is a bug. If future input uses dictionaries, write a separate proposed validation contract rather than assuming they can be inserted into a set.

### Exercise D — Validate event labels and retain errors

**Difficulty:** Intermediate. Allowed labels: `INFO`, `WARN`, `ERROR`. Accept only exact built-in strings in the allowlist; no normalization. Return accepted occurrences in order, sorted unique accepted labels, and ordered rejected position/reason pairs. Do not mutate the original list or allowlist. Use Lab B's reason codes. Test a malformed list element as well as a repeated valid label.

| Input | Accepted | Sorted unique | Rejected |
|---|---|---|---|
| `["WARN", "INFO", "WARN", "error", []]` | WARN, INFO, WARN | INFO, WARN | (3, UNKNOWN_CATEGORY), (4, INVALID_TYPE) |
| `[]` | empty | empty | empty |
| `[1, "", None]` | empty | empty | (0, INVALID_TYPE), (1, UNKNOWN_CATEGORY), (2, INVALID_TYPE) |

Acceptance: no unhandled exception for the stated malformed values, exact reason codes and positions, conservation of occurrences, no lost accepted duplicates. Add one held-back fixture of your own before implementation, and do not adjust its expected result merely to agree with your code.

### Evidence and exercise grading

For each exercise, demonstrate four aspects: correct requirements, independently explained implementation, normal plus boundary/negative test evidence, and one modified requirement implemented independently. Use the rubric in Section 14 for mastery. A program that prints the worked example correctly but fails on empty input or nonalphabetical input is not complete. The exercises are intentionally not accompanied by full solutions.

## 11. Performance, memory and engineering decisions

### 11.1 Complexity intuition

Big-O notation describes how work grows with input size, not an exact elapsed time. Let `n` denote the number of input occurrences and `u` the number of distinct members. Assume ordinary fixed-size or bounded-size values, inexpensive equality and reasonably distributed hashes. Under those assumptions, the common hash-table model gives average-case fast membership. Pathological collisions and expensive hashing or equality change the cost. These are algorithm/implementation models, not Python language guarantees.

| Operation or algorithm | Typical/expected time under assumptions | Auxiliary storage or caveat |
|---|---|---|
| Membership in list of length `u` | O(u) worst scan | O(1) extra |
| Membership in set of size `u` | O(1) average; O(u) worst | Existing hash table |
| Single `add` | O(1) expected amortized | Resizing can cost more on one insertion |
| `set(input)` from `n` ordinary list elements | O(n) expected | O(u) for result under ordinary growth |
| Seen/repeated algorithm | O(n) expected | O(u) for both sets combined |
| First-occurrence ordered deduplication | O(n) expected | O(u) for set and output list |
| Sorted unique report | O(u log u) worst comparisons after deduplication | Additional list of u elements; sort workspace may grow with u |
| Lab B | O(n) expected before sorting | O(n) output for occurrence-level results, O(u) distinct output |

Copying or iterating a sparse CPython set can also depend on the allocated table capacity, which may reflect historical growth. These space estimates assume ordinary growth from an empty set and do not assert that a previously large, heavily deleted table occupies exactly O(current member count) memory. String hashing and equality can depend on content length; the table assumes those costs are bounded. Sorting can have cheaper cases than its worst comparison count. Formal complexity, profiling and benchmarking are addressed later.

### 11.2 Worked comparison

Imagine 1,000 unique, bounded-length IDs are processed into a list and every new ID is checked by scanning the already-seen list. If every ID is new, the checks examine 0, 1, 2, ... , 999 previous items. The total is:

`0 + 1 + ... + 999 = 999 × 1000 / 2 = 499,500` element comparisons.

A seen-set algorithm performs about 1,000 membership calls and 1,000 additions. Each hash-table call is not literally one comparison or one CPU instruction; collisions, hashing and resizing affect real work. It would be incorrect to claim a precise speedup from these counts. In worst-case collision scenarios, repeated membership can approach quadratic work. For a tiny collection used once, a list may be simpler and adequate. For repeated lookups in a large, bounded domain, a set is often valuable.

```python
n = 1000
comparisons = 0
for i in range(n):
    comparisons += i
assert comparisons == n * (n - 1) // 2 == 499500
print(comparisons)
# Expected: 499500
```

`range(n)` supplies integers from zero through `n - 1`; the loop performs arithmetic, not a measured list search. This is a calculation verifying the comparison count for the stated idealized worst scan case, not a benchmark.

### 11.3 Memory and practical limits

A set needs storage for members, references, hash-table management and spare capacity. It can consume more container memory than a list holding the same number of references. Exact memory usage depends on implementation, allocation history and referenced objects. Do not estimate total memory by counting only visible elements or assuming a fixed byte cost per member. A shallow size measurement would omit referents and cannot establish end-to-end process memory.

A long-running service that retains every request ID forever can exhaust memory. A set does not automatically expire members. Retention windows, capacity limits, durable storage and failure/retry semantics are architectural requirements, not built-in set features. For this lesson use finite local datasets; keep experimental inputs under 10,000 short synthetic records, a chosen lab limit rather than a production capacity claim. Stop execution if resource use is unexpectedly high and remove temporary learning files when no longer needed.

### 11.4 Choose according to requirements

If consumers need original order and multiplicity, retain a list. If they need fast membership and order is irrelevant, use a set. If they need associated metadata, use a dictionary. Often a program needs more than one representation, each with a documented purpose. More collections mean more memory and consistency responsibilities. Update them together in a clear block of code and assert their relationships in tests.

For deterministic serialization, use an explicitly ordered list of supported values, rather than depending on a set's string representation. A real service needs schema validation, input-size controls, authorization and persistence policies in addition to the collection choice. Those production boundaries are outside this lesson.

## 12. Debugging and common misconceptions

| Symptom or misleading assumption | Likely cause | Correction or diagnostic |
|---|---|---|
| `AttributeError` for `.add` | Initialized with `{}` | Inspect `type(value)`; use `set()` |
| `TypeError: unhashable type` | Mutable built-in container as member or query | Check candidate type and business key; validate first |
| `TypeError` when indexing | Treating set as sequence | Use membership, or explicitly build an ordered output |
| Fewer distinct numbers than expected | Equal numeric values collapsed | Verify cross-type equality; define type policy |
| More float values than expected | Exact floating-point equality | Define numeric representation and rounding/grouping policy |
| Wrong order in report | Used raw set iteration/list conversion | Sort comparable values or preserve first occurrence explicitly |
| Variable unexpectedly becomes `None` | Assigned result of mutating method | Separate mutation from assignment |
| Missing element raises `KeyError` | Used `remove` or empty `pop` | Decide required vs optional removal; test empty state |
| Every ID marked duplicate | Added to `seen` before membership test | Check before adding |
| Unique list loses frequency | Dropped original data | Retain sequence or dictionary counts |
| `RuntimeError` while looping | Mutated set being traversed | Traverse copy or create new result |
| Malformed label crashes validator | Membership tested before type guard | Validate type before lookup |
| Repeated events considered safe transactions | Confusing local membership with business idempotency | Define persistent, concurrent and failure-aware workflow policy later |

### 12.1 Debugging drill — deliberately incorrect algorithm

The following is executable but logically wrong. It contains an assertion designed to expose the defect. Predict what it will do before running.

**Expected exception — AssertionError:**

```python
ids = ["A", "B", "A"]
seen = set()
repeated = set()
for event_id in ids:
    seen.add(event_id)
    if event_id in seen:
        repeated.add(event_id)
assert repeated == {"A"}
```

Why it fails: after the insertion, membership is true for every processed element. The first `A` and first `B` are incorrectly marked repeated. Trace each iteration; then fix the ordering and rerun the unchanged assertion. Do not delete the assertion, hard-code `{ "A" }`, or replace the expected result with the buggy output.

```python
ids = ["A", "B", "A"]
seen = set()
repeated = set()
for event_id in ids:
    if event_id in seen:
        repeated.add(event_id)
    seen.add(event_id)
assert repeated == {"A"}
assert seen == {"A", "B"}
print(sorted(repeated))
# Expected: ['A']
```

Test a list with no repeats as a stronger negative oracle: the repeated set must be empty. Explain the defect in your own words without AI assistance.

### 12.2 Debugging workflow

1. Reproduce with a minimal synthetic input and record interpreter version.
2. Write the expected output based on the requirement, independently of the program.
3. Read the exception type and location, or identify which expected value disagrees.
4. Trace membership before and after mutation. Inspect types, the original sequence and aliases.
5. Check the equality/key contract and the required output order.
6. Correct the smallest underlying defect; keep existing valid tests.
7. Rerun the failing case, boundary cases and unrelated previously passing cases.
8. Record root cause, change and observed results. If still uncertain, classify the issue as unresolved instead of claiming success.

## 13. Real-world applications and scope boundaries

| Discipline | Application of membership/uniqueness | Important limitation |
|---|---|---|
| Software engineering | Track registered identifiers and reject duplicate names | Local checks do not enforce cross-process uniqueness |
| Data engineering | Identify repeated record keys or allowed data categories | Retain lineage and payload conflicts; database constraints own persistent uniqueness |
| Backend/distributed systems | Recognize previously seen request IDs within a bounded local example | Durable idempotency, race conditions and replay require additional design |
| DevOps/SRE | Enumerate distinct event labels and compare monitoring reports | Sets discard event frequency; preserve counts and timestamps |
| Machine learning | Identify distinct class labels or sample keys | Class indices and splits must be explicitly ordered/versioned; no accidental leakage |
| MLOps | Validate split labels or track distinct model version strings | Registry metadata and authorization are separate responsibilities |
| Generative AI/LLM engineering | Collect distinct retrieved chunk identifiers | Preserve ranking, scores and source provenance; unique IDs do not imply semantic equivalence |
| Agentic AI | Track visited identifiers during a bounded simulated workflow | A local seen set is not a safety policy, audit log or durable workflow state |
| AI infrastructure | Track distinct worker/model labels in a local diagnostic | Real scheduling, quotas and concurrent admission need authoritative state |

For the later stage-level log investigation and data-quality projects, this lesson provides small building blocks: distinct event categories, repeated record IDs and allowed-category validation. The later order-record deduplication project owns broader grouping, conflict resolution and algorithm selection. For the Module 02 calculator project, sets may support optional finite command/category validation, but this is not a new project requirement. No project implementation is required in File 17.

## 14. Independent verification and mastery

### 14.1 Evidence record

Create your own local study note with the following fields. Do not pre-fill observed results before execution.

| Field | Your evidence |
|---|---|
| Lesson and exercise ID | |
| Python version, implementation, OS | |
| Command and file name | |
| Input and declared validation/key/order policy | |
| Expected output before running | |
| Observed output and exception type if applicable | |
| Pass/fail and reason | |
| Independent variation and test cases | |
| Defect, correction and regression result | |
| Remaining gaps | |
| AI assistance (if used after first attempt) and verification | |

Use `python --version` and, when needed, `python -c "import platform; print(platform.python_implementation(), platform.platform())"` to identify your environment. These standard-library inspection commands do not require network access. Do not copy full logs containing local account identifiers or secrets into shared evidence. Record only what is needed to reproduce the result.

### 14.2 AI-assisted coding review

After an independent attempt, AI may suggest corrections or test ideas. It must not become the only source of correctness. Specifically:

- Reject code that claims `{}` is an empty set or assumes insertion order for sets.
- Inspect any use of `set()` to ensure lost order and multiplicity are intentional.
- Check that duplicate detection occurs before insertion and that type guards precede unsafe membership queries.
- Verify the stated hashability, equality and performance assumptions; do not accept a claim that all set operations are constant time.
- Keep a protected test case with its expected output written independently. Never let an assistant remove it merely to achieve a pass.
- Run the code in the authorized local sandbox and compare observed output; do not accept an unverified claim that it ran.
- Independently modify one requirement and explain the resulting changes line by line. Record assistance honestly.

A useful independent fault drill is to change the duplicate check to occur after insertion, verify that a no-duplicate case fails, restore the original order, then rerun all cases. For Lab B, swap the type and membership checks in a disposable copy and test a list value. The erroneous version should fail with an unhashable candidate; restore the guard and verify the rejection code. No unsafe or real external actions are involved.

### 14.3 Knowledge checks (answer without notes first)

1. Why does `set([3, 1, 3])` contain two members? Does it guarantee that 1 is visited before 3?
2. What does `{}` construct? How do you construct an empty set?
3. Why can `(1, 2)` be stored but `(1, [2])` cannot?
4. Does an equal hash guarantee equal objects? Why not?
5. Why do `True`, `1` and `1.0` collapse into one member?
6. How do `add("AB")` and `update("AB")` differ?
7. When should you use `remove` rather than `discard`?
8. Why is `pop` inappropriate for a FIFO queue?
9. What is the difference between `alias = seen` and `alias = seen.copy()`?
10. Why is `list(set(ids))` not a reliable first-occurrence deduplication algorithm?
11. In `["A", "A", "A", "B", "B"]`, what are the distinct count, distinct repeated count and extra count?
12. Why does a valid allowlist membership check not prove authorization?
13. What invariant justifies the duplicate detector?
14. Under which assumptions is set membership expected constant time, and what can make it slower?
15. Why might exact floating-point equality be unsuitable for domain-specific deduplication?

Answer key (consult after attempting):

1. There are two distinct integer values; no traversal order is promised.
2. Empty dictionary; `set()`.
3. A tuple's contents must be hashable; a list is not.
4. No. Collisions are possible; hash equality narrows candidates but does not establish equality.
5. These numeric values compare equal and have equal hashes.
6. The first inserts the whole string, the second inserts individual characters.
7. When absence violates the expected state and should be reported as `KeyError`.
8. It removes an arbitrary member, not the earliest inserted one.
9. The first shares the object; the second constructs a separate shallow container.
10. Set traversal does not guarantee insertion order.
11. 2 distinct, 2 distinct repeated, 3 extras.
12. Validation checks allowed input values, not permission to act.
13. Seen equals all distinct IDs in the processed prefix, and repeated equals IDs occurring at least twice in it.
14. Cheap hashing/equality and suitable hash distribution in the usual hash-table model; collisions, large keys, custom equality or implementation details can increase cost.
15. Representation and rounding can produce numerically close but unequal floats; an explicit business equivalence rule is needed.

### 14.4 Mastery gate (proposed lesson-level self-assessment)

Score yourself on the following criteria. This is a learning rubric, not a replacement for the stage's formal completion gate or approved templates.

| Criterion | Points | Evidence |
|---|---:|---|
| Explain uniqueness, order, hashability and equality | 20 | Knowledge checks and counterexamples |
| Create, query and mutate sets correctly | 20 | Standalone examples including expected failures |
| Trace and implement duplicate detection | 20 | Lab A, invariant, normal/boundary tests |
| Design category validation and preserve occurrences | 20 | Lab B, malformed values, exact rejection output |
| Solve and defend independent exercises | 10 | Four tasks and a modified requirement |
| Debug, protect test evidence, explain limitations | 10 | Fault/restore evidence and short explanation |

Suggested mastery threshold: at least 80/100 and no critical misconception or unresolved failed required test. Critical issues include relying on raw set order, losing required occurrence information, accepting malformed categories, failing to detect duplicates or being unable to explain your own code. If any occur, revisit Sections 3–7, repeat the relevant lab with new inputs and reassess independently. Do not equate reading this file or running provided assertions with mastery.

## 15. Summary and next learning boundary

- A set represents distinct hashable members, not a sequence, counter or mapping.
- Use `set()` for an empty set and `in`/`not in` for membership. Equality and hashing define ordinary member equivalence, including numeric cross-type equality.
- Choose mutation methods by their state-change, return and missing-element contracts. Avoid mutating a traversed set.
- Use explicit reporting order. Preserve the original input when multiplicity, order, payload or audit context matters.
- Detect repetition before insertion. Validate the data contract before querying membership. Test exact outputs and invariants, including empty and malformed inputs.
- Expected hash-table efficiency does not replace resource constraints, durable state, concurrency control or security policy.

Once you can explain these ideas and implement the independent variations, the next topic is `18-set-operations-frozenset-and-membership.md`: combining sets, comparing membership relationships, immutable set values and related problem-solving. File 19 develops conversion/truthiness; Files 20–21 deepen object semantics. Module 03 owns full control flow, Module 04 function interfaces, and Module 05 advanced collection-processing patterns. Do not jump ahead merely because the current examples ran successfully.
