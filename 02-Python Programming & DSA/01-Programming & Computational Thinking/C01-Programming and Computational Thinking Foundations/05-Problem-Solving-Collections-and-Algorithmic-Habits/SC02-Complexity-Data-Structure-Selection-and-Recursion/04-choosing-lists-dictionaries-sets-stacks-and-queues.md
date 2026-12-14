# 04 — Choosing Lists, Dictionaries, Sets, Stacks, and Queues

**Discipline:** 02-Python Programming & DSA  
**Stage:** 01-Programming & Computational Thinking  
**Category:** C01-Programming and Computational Thinking Foundations  
**Module:** 05-Problem-Solving-Collections-and-Algorithmic-Habits  
**Subcategory:** SC02-Complexity-Data-Structure-Selection-and-Recursion  
**Level:** Core — foundational to intermediate  
**Suggested study budget:** 4–6 hours including independent work  
**Environment:** Python 3.12 language baseline; standard library; local, synthetic inputs.

## 1. Purpose and learning outcomes

Imagine an AI application receives document-processing requests. It must preserve request order, look up a document by its identifier, avoid submitting the same request twice, and keep the latest few diagnostic events. These requirements are different: one needs scheduling, another needs lookup, another needs uniqueness and another needs a retention policy. Using one list for everything may work for a few items, but can obscure the rules and create unnecessary searches or copies. Choosing several appropriate collections can make the same application clearer, more reliable and less expensive.

A data structure is not selected simply because it is fast. First decide which information must be preserved and which operations are legal; then compare the costs and failure modes of suitable implementations. A fast implementation that silently removes required work is wrong.

After this lesson you should be able to:

- Distinguish ordered sequences, mappings, sets and the LIFO and FIFO behavioral contracts.
- Select `list`, `dict`, `set`, a list-based stack or `collections.deque` from a problem's requirements, rather than from habit.
- Explain indexing, key lookup, membership, hashing, equality, duplicate policy, mutation and object references.
- Explain the intuition behind dynamic arrays, hash tables and efficient double-ended storage without implementing these structures from scratch.
- Compare operation costs, including average-case, worst-case and amortized distinctions under a stated model.
- Implement and test a small single-threaded FIFO task queue; compare `list.pop(0)` and `deque.popleft()` on the same workload.
- Combine a queue with a membership index and maintain consistency between them.
- Reason about empty collections, capacity, missing keys, conflicting IDs, resource limits, and explicit failure behavior.
- Independently defend, debug and revise a collection choice when requirements change.

Files 01 and 02 introduced processing and identity policies. File 03 supplied time and space analysis. This lesson applies those ideas to data structure selection. Recursion and call-stack behavior are developed next in File 06. Full data-structure implementation, formal amortized proofs, linked lists, heaps, graph traversal and advanced algorithm design belong to the subsequent Data Structures & Algorithms stage. Concurrent and durable work scheduling belong to later engineering modules; they are not implemented here.

## 2. Prerequisites and study method

| Knowledge | Where to revise | Diagnostic question |
|---|---|---|
| RAM, references and storage | Computer Fundamentals; Module 02 | Does storing a Python object in a list persist it across a process restart? |
| Lists, tuples, dicts and sets | Module 02 | Which type requires hashable keys? Which preserves repeated values? |
| Mutation, equality and hashability | Module 02 | Does `b = a` copy a list? Can a tuple containing a list serve as a normal dictionary key? |
| Loops and guards | Module 03 | Why check whether a collection is empty before removing its last item? |
| Functions and assertions | Module 04 | Why is an assertion not a substitute for validating untrusted input? |
| Grouping and deduplication | Module 05, Files 01–02 | Why is a repeated record ID with changed content not necessarily an exact duplicate? |
| Complexity | Module 05, File 03 | How many references must be shifted when removing the first item of a list of length n? |

Readiness feedback: no; dict requires hashable keys and list preserves repeats; assignment shares the object and the tuple in question is unhashable; removing from an empty list or deque raises an exception; assertions may be disabled and are meant for internal checks; an ID collision can represent a conflict; n−1 references must move in the ordinary dynamic-array model. If you cannot explain these answers, revise the earlier topic before starting the labs.

Use this sequence: read the contracts, predict the examples, trace the operations on paper, run the examples, do the guided labs, then solve the independent exercises and mini-project without AI. Record expected outputs *before* running your code. Revisit any earlier topic that prevents you from explaining the result.

Create a disposable local practice folder of your own, outside the canonical curriculum tree. Check your interpreter with `python --version` (or `python3 --version` where appropriate). Save one complete runnable block at a time as a local script and invoke it with that interpreter. No external packages, internet connection, credentials or elevated privileges are necessary. The examples are separate scripts; do not concatenate them and assume their variables share a contract. All shown outputs are expected outputs, not a record of your own execution. Run assertions with optimization disabled (do not use `-O`).

## 3. Mental model: representation follows requirements

### 3.1 Terminology

- **Element:** an object held in a collection. A **record** groups information about one entity or event.
- **Sequence:** elements arranged in positions; position is meaningful. An index identifies a position, not necessarily a stable business identity.
- **Mapping:** associates unique keys with values. Keys identify entries; values can repeat.
- **Set:** a collection of distinct hashable elements, without a positional ordering contract.
- **Membership:** asking whether a value or key belongs to a collection.
- **Abstract data type (ADT):** describes permitted operations and their semantics, independently of the concrete storage representation. Stack and queue are behavioral abstractions.
- **LIFO:** last in, first out. The newest remaining item is retrieved first.
- **FIFO:** first in, first out. The oldest remaining item is retrieved first.
- **Deque:** double-ended queue; supports insertion and removal at either end.
- **Invariant:** a condition that must hold at specified boundaries, such as before and after each accepted operation.
- **Capacity policy:** what happens when a collection cannot accept more logical items under application rules. This is distinct from internal allocation capacity.

### 3.2 The same values, different contracts

Suppose the arrival sequence is `A, B, A, C`.

| Requirement | Appropriate representation | Result or interpretation |
|---|---|---|
| Preserve all arrivals and their positions | List | A, B, A, C |
| Record number of occurrences per ID | Dict | A: 2, B: 1, C: 1 |
| Remember which IDs appeared | Set | A, B, C as an unordered set |
| Process latest remaining item first | Stack | C, A, B, A |
| Process earliest remaining item first | Queue | A, B, A, C |

A list and a queue can contain the same elements yet expose different intended operations. A stack or queue is not required to enforce uniqueness. If uniqueness is required, state a separate admission rule. A dictionary preserves insertion order but that does not turn a dictionary into a general FIFO scheduler; the application would still need explicit removal semantics and a failure policy.

### 3.3 A selection procedure

Before implementing, write answers to the following questions:

1. What is one item? Is the same ID allowed to have multiple records? What makes two records equal for the business problem?
2. Does order mean arrival order, index position, sorted order, recency, or priority? Does a removal have to respect that order?
3. Do repeated values matter? If a key repeats, should it update, be rejected, or retain multiple records?
4. What is the dominant operation: indexed access, key lookup, membership, append, removal from one end, or full scan?
5. How many items and operations are expected? Are keys bounded in length? Is there an explicit maximum backlog?
6. What must happen on missing keys, empty state, invalid input, conflicting IDs and capacity exhaustion?
7. Does state have to survive process failure or be shared by workers? If yes, an in-memory collection alone is insufficient.
8. How will you test the chosen contract independently, including ordering and conservation of records?

```text
START
  |
  +-- Need positional access and preserved repeats? --> list
  |
  +-- Need to associate an identity with a value? ----> dict
  |
  +-- Need only unique identities / membership? -----> set
  |
  +-- Need retrieval by arrival history?
       |-- newest first --> stack (list append/pop)
       |-- oldest first --> queue (deque append/popleft)
       +-- both ends ----> deque

If several requirements apply, combine suitable structures and
specify a consistency invariant. If none fit, reconsider the contract.
```

The branches are a reasoning aid, not mutually exclusive types. For example, a queue can preserve repeated arrivals while also requiring a dictionary of their associated payloads. A tuple can be preferable to a mutable list for a fixed record; `frozenset` can represent immutable membership. Priority-based retrieval is a different abstraction, not a reason to sort the entire queue on every operation by default.

## 4. Lists: an ordered, mutable sequence

### 4.1 What a list preserves

A list preserves insertion sequence until an operation intentionally changes it; duplicates are allowed. Positions are zero-based, negative indexes count from the end, and out-of-range indexing raises `IndexError`. Slicing creates another list of references, not recursive copies of its objects. A list is useful for a batch of training samples, a sequence of measurements or an ordered report when repeated values are significant.

```python
samples = [12, 7, 12]
samples.append(5)
print(samples)
print(samples[1], samples[-1])
samples[1] = 8
print(samples.count(12))
print(samples.pop())
print(samples)
```

Expected output:

```text
[12, 7, 12, 5]
7 5
2
5
[12, 8, 12]
```

The list grew, an existing slot was reassigned, and `pop()` returned and removed the last value. `append()` modifies the list in place and returns `None`; do not write `samples = samples.append(5)`. `remove(value)` removes the first matching value, not an index, and raises `ValueError` when absent. `pop(index)` returns and removes the element at a position. Use `len(samples)` to get the current number of entries.

### 4.2 How a list works internally (CPython intuition)

A useful model is an array of references with extra capacity reserved for future appends. The elements themselves are Python objects and need not be stored next to each other. A list index identifies a reference slot. This model is about typical CPython implementation, not a requirement for every Python interpreter.

```text
name samples ---> list object (length 3, illustrative capacity 4)
                   slot 0 --> object 12
                   slot 1 --> object  8
                   slot 2 --> object 12
                   slot 3    unused capacity
```

Do not infer object identity from equal integer values in this drawing. Integer reuse and allocation are implementation details. The diagram illustrates references, not exact memory addresses or actual allocation size.

Reading an index is usually O(1) in the bounded-value model. A full search for a value can be O(n); the list may inspect every slot. Adding to the end is amortized O(1): most appends use available capacity; occasional growth may move references, costing O(n). Removing the last element typically avoids shifting later elements (there are none), but resizing can still occur. Inserting or removing at the beginning shifts the remaining references. Middle insertion and deletion also require shifts in proportion to the tail length.

### 4.3 Object sharing and copying

```python
rows = [["A", 10], ["B", 20]]
alias = rows
outer_copy = rows.copy()
outer_copy[0][1] = 99
alias.append(["C", 30])
print(rows)
print(outer_copy)
print(alias is rows, outer_copy is rows)
```

Expected output:

```text
[['A', 99], ['B', 20], ['C', 30]]
[['A', 99], ['B', 20]]
True False
```

`alias` and `rows` refer to one outer list. `outer_copy` refers to another outer list, but both hold the original inner row objects. Modifying the inner row is visible through either list. Appending a new outer element through `alias` changes only the shared original outer list. This matters for queues too: a queue storing a mutable record stores a reference, not a guaranteed snapshot. Use immutable records when the contract requires stable payloads, or make an appropriate explicit copy at the boundary. Copying has a resource cost; deep copying is not automatically the right policy for every object graph.

## 5. Dictionaries: unique keys and associated values

### 5.1 Semantics and methods

Use a dictionary when you can identify a record by a meaningful key, such as a document ID or an inventory SKU. Keys must be hashable. Values may be mutable or immutable, duplicate or distinct. Adding the same key again replaces its value, unless your code checks for a conflict first. Python guarantees insertion order for dictionaries from version 3.7 onward: updating an existing key does not move it; removing it and inserting it again places it at the end. Insertion order is not sorted order or last-access order.

```python
scores = {"doc-B": 82, "doc-A": 95}
scores["doc-B"] = 87
print(list(scores))
print(scores.get("doc-C"))
print("doc-A" in scores, 95 in scores)
print(95 in scores.values())
removed = scores.pop("doc-B")
scores["doc-B"] = removed
print(list(scores.items()))
```

Expected output:

```text
['doc-B', 'doc-A']
None
True False
True
[('doc-A', 95), ('doc-B', 87)]
```

`d[key]` raises `KeyError` for a missing key; `d.get(key, default)` returns a fallback without inserting it. `key in d` tests keys, not values. Searching `d.values()` generally requires scanning. `items()` provides a view of key-value pairs; it is not a frozen snapshot. Avoid adding or deleting keys while iterating over that live view. If you need a snapshot, decide whether copying keys, pairs or nested objects is required.

A legitimate value may be `None`, zero, an empty string or `False`. Do not use truthiness to distinguish missing from present. Use `key in mapping`, or a dedicated sentinel that cannot be confused with a legitimate value. A dictionary mapping task IDs to pending payloads is useful, but it has no inherent expiry or persistence policy.

### 5.2 Hashing and collision intuition

A hash is an integer derived from a hashable object. Python's hash-based collections use it to narrow the search for an entry. Hashable objects have a hash that remains stable during their lifetime and must obey the rule that equal hashable objects have equal hashes. Different objects may share a hash. A hash is not a unique identity, a sorted rank, a durable database key, or necessarily a cryptographic fingerprint.

A conceptual lookup proceeds as follows:

```text
requested key -> hash -> candidate location(s)
                            |
                       compare key equality
                            |
                    match? return its value
                    otherwise continue probing
                    absent? report missing
```

In CPython, dictionaries use a hash-table design with collision handling, and preserve insertion order using implementation machinery. The diagram deliberately omits exact probing, resizing and layout. Sets also use hashing for membership. Hash tables reserve spare storage so collisions can normally be resolved efficiently. Average-case lookup is O(1) under suitable hashing, bounded key costs and ordinary table conditions; collisions can produce O(n) lookup behavior. Inserts may trigger resizing. A very long string, expensive custom comparison, or adversarial hash behavior invalidates a simplistic constant-cost assumption. Never promise unconditional constant time for every dictionary or set operation.

```python
mapping = {1: "integer"}
mapping[True] = "boolean"
mapping[1.0] = "float"
print(len(mapping), mapping[1])
print(hash(1) == hash(True) == hash(1.0))
print(len({1, True, 1.0}))
```

Expected output:

```text
1 float
True
1
```

The numeric objects in this example compare equal and have equal hashes, so the dictionary stores one logical key and the set stores one logical element. Do not mix Boolean, numeric and text identifiers when the domain distinguishes them. Validate the type before insertion rather than trying to recover distinctions after values have collapsed. Lists, dicts and ordinary sets are unhashable. Tuples are hashable only if their contained elements are hashable; `frozenset` can serve as an immutable set key.

### 5.3 Explicit business identity and missing values

```python
records = {"T-1": None, "T-2": 0}
for key in ("T-1", "T-2", "T-3"):
    if key in records:
        print(key, "present", records[key])
    else:
        print(key, "missing")
```

Expected output:

```text
T-1 present None
T-2 present 0
T-3 missing
```

When grouping orders or model predictions by key, overwriting the last record may be right for a current-state map, but wrong for a complete audit history. A dictionary of lists retains multiple observations per key. A dictionary of aggregate counters retains only summarized information. File 02 used explicit conflict detection for repeated order IDs; do not silently replace that rule with last-wins simply because assignment is convenient.

## 6. Sets: uniqueness and membership

### 6.1 Semantics and operations

A set stores distinct hashable elements and provides no positional access or insertion-order guarantee. Iteration has some concrete order at runtime, but that order is not a portable output contract. Use a set when all you need to remember is membership or to calculate overlap between collections. If you need counts, associated values, duplicates or arrival sequence, use another structure or combine structures.

```python
seen = set()
seen.add("job-A")
seen.add("job-B")
seen.add("job-A")
print(len(seen), "job-C" in seen)
seen.discard("job-C")
required = {"job-A", "job-C"}
print(sorted(seen & required))
print(sorted(required - seen))
print(sorted(seen | required))
```

Expected output:

```text
2 False
['job-A']
['job-C']
['job-A', 'job-B', 'job-C']
```

`set()` creates an empty set; `{}` creates an empty dictionary. `add(x)` inserts one element; adding an equal element does not increase length. `discard(x)` does nothing if absent; `remove(x)` raises `KeyError` if absent. `pop()` removes an arbitrary element, not necessarily the first inserted or the last inserted. The operators `&`, `-` and `|` compute intersection, difference and union respectively. Here `sorted()` produces a deterministic display for comparable strings; it creates a list and adds sorting cost. Do not claim that sorting makes the underlying set ordered.

### 6.2 Choosing membership without sacrificing order

```python
def unique_in_order(values):
    seen = set()
    result = []
    for value in values:
        if value not in seen:
            seen.add(value)
            result.append(value)
    return result

print(unique_in_order(["B", "A", "B", "C", "A"]))
print(unique_in_order([]))
```

Expected output:

```text
['B', 'A', 'C']
[]
```

Precondition: values are hashable and obey normal equality/hash semantics. The result records the first occurrence of each distinct value. After processing a prefix, `seen` contains exactly the distinct values in that prefix and `result` contains those values in first-occurrence order. The loop consumes the input once. For n input items and u unique items, expected time is O(n) under the stated hash assumptions, and the membership index and output each require O(u) logical entries. A list-only equivalent can require O(n²) comparisons for all-distinct input, but may be entirely adequate for very small workloads. A set alone cannot preserve arrival order; a dictionary's keys can also implement ordered uniqueness when no extra associated values are required.

A repeated ID with a different payload is not necessarily a duplicate. This function processes *values*, not business records with identity conflicts. For the order-record project use the earlier conflict policy rather than discarding rows by ID without inspection.

### 6.3 Construct once, query repeatedly

If a list of n permitted IDs is checked against q requests, repeated linear membership can cost O(nq) in the worst case. Building a set once is expected O(n), and q ordinary set checks are expected O(q), for expected O(n+q) combined work and O(u) additional logical entries. Rebuilding the set inside each check reintroduces repeated construction. A small one-off lookup may not justify a second collection. Consider lookup frequency, memory, update frequency, and whether the original order must also be kept.

## 7. Stacks: last in, first out

### 7.1 Contract and implementation

A stack allows push, pop and peek at one logical end (the top). It models recent work, undo history and nested pending actions. A Python list implements this behavior using `append()` and `pop()` at the right end. The list can technically expose other operations, but an ADT contract limits what your algorithm should use.

```text
bottom                         top
  [ draft-A | draft-B | draft-C ]
                              ^
                         push / pop
```

| Operation | State before | Return value | State after |
|---|---|---|---|
| push A | [] | no value | [A] |
| push B | [A] | no value | [A, B] |
| peek | [A, B] | B | [A, B] |
| pop | [A, B] | B | [A] |
| pop | [A] | A | [] |
| pop | [] | error or explicit empty result | [] |

```python
history = []
history.append("draft-A")
history.append("draft-B")
print(history[-1])
print(history.pop())
print(history.pop())
if not history:
    print("EMPTY")
```

Expected output:

```text
draft-B
draft-B
draft-A
EMPTY
```

Peek requires nonempty state; `history[-1]` and `history.pop()` raise `IndexError` if empty. For an application that uses `None` as a valid stack entry, returning `None` as the empty marker creates ambiguity. Specify an exception, an explicit status/value pair, or a distinct sentinel. `while stack: ... stack.pop()` consumes items until empty when no additional items are added.

### 7.2 Guided trace: undoing actions

Suppose an editor has applied actions A, B and C. Undoing the most recent action requires C first, then B. A stack remembers the reverse application order. In a real editor, an undo entry must contain enough information to reverse the action; a label alone is not sufficient. Redo, external side effects and transactional correctness are beyond this exercise. A call stack is a related LIFO idea, but the interpreter manages execution frames rather than the learner's list. File 06 explains recursive calls and why frames consume resources.

## 8. Queues and deques: first in, first out

### 8.1 Contract, endpoints and operation costs

A FIFO queue admits work at its tail and retrieves the oldest pending work at its head. The ordering concerns retrieval, not necessarily successful completion. With multiple consumers or retries, completion may occur in a different order. Here we use one sequential consumer and perform no real external work.

```text
    retrieve                      admit
       <--- [ job-A | job-B | job-C ] <--- job-D
             head             tail
```

Using a list with `append()` and `pop(0)` is semantically FIFO but front removal shifts references. `collections.deque` (pronounced deck) supports fast operations at both ends. A CPython mental model is linked blocks of reference slots; work at the ends can normally proceed without shifting all remaining entries. The exact block size and memory layout are not a Python language guarantee. Deque supports indexing, but accessing the middle can be linear; prefer a list for frequent arbitrary-position reads. Unlike a list, deque does not support ordinary slice syntax.

```python
from collections import deque

pending = deque(["job-A", "job-B"])
pending.append("job-C")
print(pending[0])
print(pending.popleft())
print(pending.popleft())
print(list(pending))
pending.appendleft("job-D")
print(list(pending))
```

Expected output:

```text
job-A
job-A
job-B
['job-C']
['job-D', 'job-C']
```

`appendleft()` inserts at the head and `pop()` removes at the tail. They are valid deque operations but should not be exposed for an ordinary FIFO contract unless there is an explicit policy authorizing them. Deque's `popleft()` and `pop()` raise `IndexError` when empty. `list(pending)` makes a new shallow list for inspection. It is an O(n) conversion, not free.

### 8.2 Bounded history is not a lossless work queue

```python
from collections import deque

recent = deque(["event-A", "event-B"], maxlen=2)
recent.append("event-C")
print(list(recent), recent.maxlen)
```

Expected output:

```text
['event-B', 'event-C'] 2
```

This is useful for a diagnostic window that explicitly discards older events. When a full bounded deque receives an append on one end, it discards an entry from the other end; `insert()` into a full bounded deque behaves differently and raises `IndexError`. `maxlen=0` retains no entries. A bounded deque is therefore **not** by itself a lossless queue with a reject-on-full policy. Use explicit admission checks in single-threaded code, and appropriate synchronized queue mechanisms in concurrent code. Capacity expressed as number of items is not a byte limit; a large item can still consume significant memory.

### 8.3 Concurrency and persistence boundary

Individual deque end operations have documented thread-safety properties, but a compound sequence such as `if pending: pending.popleft()` is not thereby atomic across threads. Another consumer may remove an item between the check and removal. Nor does updating a deque and a set make their combined state a transaction. For thread-coordinated producers and consumers, `queue.Queue` supplies synchronization and blocking/nonblocking operations with explicit full/empty behavior. Async and multiprocess queues have different contracts. Do not infer fairness, delivery durability, successful completion, or exactly-once effects from a FIFO data structure. A process crash discards in-memory state; durable messaging, acknowledgments, retries, idempotency, leases and recovery are later architectural concerns. This lesson intentionally stays sequential.

## 9. Operation-cost matrix and engineering trade-offs

Use n for logical entries, k for the size of a slice or input batch, u for distinct keys, and q for queries. Costs below are typical CPython reasoning with bounded-size values and keys, ordinary allocation behavior and bounded comparison/hash cost. Big-O is an upper-bound notation; where a specific typical or amortized cost is stated, do not interpret it as an unconditional language guarantee. For dictionary/set scans, a more precise implementation analysis can depend on allocated table capacity and deletion history, not just current live entries.

| Operation | `list` | `dict` | `set` | `deque` |
|---|---|---|---|---|
| Length | O(1) | O(1) | O(1) | O(1) |
| Positional index | O(1) | Not positional | Not supported | O(1) at ends; O(n) middle |
| Find by value / membership | O(n) worst | Key expected O(1); values scan | Expected O(1) | O(n) worst |
| Append at end | Amortized O(1) | Not sequence append | Not sequence append | Approx. O(1) |
| Insert key / add element | Not key-based | Expected amortized O(1) | Expected amortized O(1) | Not key-based |
| Remove by key / element | Value removal O(n) worst | Expected O(1) key removal | Expected O(1) discard/remove | Value removal O(n) worst |
| Remove right end | Amortized O(1) | Not positional | Not positional | Approx. O(1) |
| Remove left end | O(n) worst | Not positional | Not positional | Approx. O(1) |
| Ordinary slice of k list elements | O(k) time/space | Not positional | Not supported | No ordinary slicing |
| Full iteration | O(n) | O(n) typical dense table | O(n) typical dense table | O(n) |

Dictionary and set lookup can degrade to linear under collisions; insertion can be linear due to resizing or probing. A deletion can involve implementation housekeeping. Dictionary value scans do not gain key-index speed. Some operations have data-dependent behavior (`list.remove`, `set.update`, dictionary merge, sorting, copies); not every method on a fast lookup structure is fast. A set union must inspect input elements and materialize a result. Do not confuse constant-time lookup with constant-space storage: a collection holding n live items generally needs O(n) logical slots/references plus storage for its retained objects. Allocated capacity and per-entry overhead vary. A hash table may occupy more memory than a list of the same references because it stores additional indexing metadata and spare capacity; a deque uses a different allocation pattern. Exact byte estimates require measurement and a defined ownership model.

### 9.1 Deriving the cost of draining a list queue

For a list of n items, removing the first shifts n−1 references, then n−2, and so forth until no references need shifting. The sum is:

`(n−1) + (n−2) + ... + 1 + 0 = n(n−1)/2`.

For n = 4, this is 3 + 2 + 1 + 0 = 6. For n = 8 it is 7 + 6 + ... + 0 = 28. For n = 100, it is 4,950. This is the abstract number of reference shifts, not CPU instructions, memory bytes moved, or wall-clock measurements. The n removal calls add O(n) work; total draining is Θ(n²) in the ordinary shifting model. For a deque, n end removals require approximately Θ(n) aggregate work under the standard endpoint cost model. Both hold up to n entries if initialized with all items; both have the same FIFO result. If a workload never allows more than a fixed small backlog B, front shifting is bounded by B−1 per removal, which can change the engineering decision.

### 9.2 Decision table by workload

| Workload | First candidate | Rejected alternative and why |
|---|---|---|
| Sequence of per-sample scores; preserve repeats and position | List | Set destroys multiplicity and position |
| Document ID → metadata | Dict | List search repeatedly scans; set lacks payload association |
| IDs already processed, when only membership matters | Set | List membership grows with number of IDs |
| Undo recent local operations | List stack | FIFO removes the wrong action |
| Local pending jobs in arrival order | Deque FIFO | List front shifts; set has no FIFO contract |
| Last 20 diagnostic messages, explicit lossy policy | Bounded deque | Unbounded list retains everything |
| Pending jobs with uniqueness | Deque + set/dict | Queue alone permits duplicates; set alone has no scheduling order |
| Immutable fixed-size record | Tuple | Mutable list can accidentally alter the record |

Do not use a second index without defining how it stays in sync. Extra collections exchange memory and maintenance costs for faster operations. Before optimizing, verify equivalent functional behavior and use the simplest implementation that satisfies the actual workload and resource constraints.

## 10. Guided lab A — Compare two FIFO implementations

**Difficulty:** beginner to intermediate. **Prerequisites:** list operations, loops, functions, deque endpoints and File 03's operation-count model. **Goal:** distinguish identical functional outcomes from different resource costs.

### 10.1 Problem specification

Given a finite list of at most 100 bounded-size integer task labels, retrieve each label exactly once in its original order. Repeated labels must be preserved; no uniqueness policy applies here. Empty input returns an empty output. The original list must remain unchanged. Compare an implementation using `pop(0)` with one using `popleft()`; count logical reference shifts in the list model. Do not actually execute tasks, measure CPU instructions or make network calls. The input limit is a lab constraint, not a Python collection limit. The functions assume the stated input contract; use the supplied fixtures only. Invalid input is outside this lab's interface; Lab B demonstrates explicit validation.

Before implementation, predict the output and shift counts for these cases:

| Input | Expected output (both) | Expected list shift count |
|---|---|---:|
| [] | [] | 0 |
| [8] | [8] | 0 |
| [2, 1, 2] | [2, 1, 2] | 3 |
| [1, 2, 3, 4] | [1, 2, 3, 4] | 6 |
| 100 entries | Same 100 entries in order | 4,950 |

### 10.2 Decomposition and pseudocode

```text
copy the source into the chosen queue representation
initialize an empty output list
while the queue contains an item:
    for list queue only, add (current length - 1) to modeled shifts
    remove the oldest remaining item
    append it to the output
return output (and modeled shifts for list implementation)
```

The invariant is `output + remaining_items == original_items` (where remaining deque items are considered in their current sequence). Each iteration reduces the pending length by one and adds exactly one output. For a finite input and no concurrent arrivals the loop terminates.

### 10.3 Complete reference implementation

```python
from collections import deque


def drain_list(items):
    pending = list(items)
    completed = []
    shifts = 0
    while pending:
        shifts += len(pending) - 1
        completed.append(pending.pop(0))
    return completed, shifts


def drain_deque(items):
    pending = deque(items)
    completed = []
    while pending:
        completed.append(pending.popleft())
    return completed


for n in (0, 1, 4, 8, 100):
    source = list(range(n))
    expected = source.copy()
    result, shifts = drain_list(source)
    assert result == drain_deque(source) == expected
    assert source == expected
    assert shifts == n * (n - 1) // 2
    print(n, shifts)

assert drain_list([2, 1, 2]) == ([2, 1, 2], 3)
assert drain_deque([2, 1, 2]) == [2, 1, 2]
```

Expected output:

```text
0 0
1 0
4 6
8 28
100 4950
```

### 10.4 Trace and explain

For `[2, 1, 2]`, list state evolves as follows:

| Before removal | Removed | Added shifts | Output | Remaining |
|---|---:|---:|---|---|
| [2, 1, 2] | 2 | 2 | [2] | [1, 2] |
| [1, 2] | 1 | 1 | [2, 1] | [2] |
| [2] | 2 | 0 | [2, 1, 2] | [] |

The deque produces the same outputs, but no whole-tail shift is required for each left removal. The list model does not count the cost of allocating its copy or building the output; those are linear under ordinary conditions. Both versions keep O(n) logical additional entries at peak, including the copy/output (and a constant number of counters in the bounded-word model). The deque version does not eliminate the memory used by the input or output.

### 10.5 Independent variation and acceptance

Without AI, modify a copy of the example to count the number of removal calls separately from the modeled shifts. Predict both for n = 10 and n = 20 before executing. Then change the requirement to newest-first and derive the resulting sequence, rather than changing only the printed label. Hints: count one removal for each iteration; choose the endpoint that matches the contract. Test empty, single, repeated and mixed inputs and verify no original mutation. Record the measured logical counts and explain why they are not elapsed time. If the code returns reversed output under a FIFO contract, inspect whether you used `pop()` rather than `popleft()` or `pop(0)`. Acceptance: output equals the independently specified sequence, counts satisfy the formulas, original input is unchanged, and you can explain the time/space trade-off.

## 11. Guided lab B — Bounded FIFO task queue with explicit admission

**Difficulty:** intermediate within this module. **Prerequisites:** lab A, dictionaries, sets, conditions, functions and invariants. **Goal:** design multiple collections that remain consistent, test negative cases, and distinguish pending-only uniqueness from durable deduplication.

### 11.1 Problem and contract

A local mock worker accepts small synthetic document-job IDs and retrieves them later. Each command is a two-element tuple `(operation, task_id)`. Valid submissions use operation `submit` and an ID consisting of 1–16 ASCII alphanumeric characters or hyphens. Retrieval uses `take` and the placeholder `None`. IDs are case-sensitive; no trimming or coercion occurs. The caller supplies an actual list of at most 100 commands, and an integer capacity from 1 to 20 (Boolean values are invalid). Commands are processed sequentially. The whole call rejects malformed outer containers or capacities with `ValueError`; an invalid individual command returns `INVALID` and leaves state unchanged. No task is executed, and no external resource is touched.

| Command condition | Result tuple | State effect |
|---|---|---|
| Submit a valid ID not pending, capacity available | (`ACCEPTED`, ID) | Append ID and add to membership index |
| Submit an ID already pending | (`DUPLICATE`, ID) | None; duplicate check precedes full check |
| Submit new valid ID when full | (`FULL`, ID) | None; do not evict existing work |
| Take when nonempty | (`TAKEN`, ID) | Remove oldest ID from both structures |
| Take when empty | (`EMPTY`, None) | None |
| Malformed/unknown command | (`INVALID`, None) | None |

A taken ID may be submitted again. This is intentional: the identity rule is **pending-only**, not lifetime uniqueness, delivery deduplication or exactly-once processing. The output is a pair `(results, remaining_ids)`; each input command has exactly one result tuple, and remaining IDs are in FIFO order. This is a pure simulation from the caller's perspective: each call starts with fresh internal state and does not modify the input list. It is not a reusable worker service, a persistence layer, or a concurrent API.

### 11.2 State design and pseudocode

Use `deque` for pending order, `set` for membership, `list` for the ordered result log. The set stores references to the same immutable ID strings as the deque. Before and after every command:

- `len(pending) == len(pending_ids)` and `set(pending) == pending_ids`.
- No duplicate pending IDs exist; queue length is at most capacity.
- The queue is the arrival-ordered sequence of accepted submissions not yet taken.
- Rejected commands do not mutate state; taken IDs are the head of the queue before removal.
- The number of accepted submissions minus successful takes equals the number still pending.

```text
validate outer list length and capacity
initialize empty queue, set and result list
for each command:
    if command malformed: record INVALID
    else if submit:
        if ID invalid: record INVALID
        else if ID already pending: record DUPLICATE
        else if queue full: record FULL
        else: append ID; add ID to set; record ACCEPTED
    else if valid take:
        if empty: record EMPTY
        else: remove head; remove its ID from set; record TAKEN
    else: record INVALID
return results and ordered snapshot of queue
```

### 11.3 Implementation

```python
from collections import deque


def valid_id(value):
    if type(value) is not str or not 1 <= len(value) <= 16:
        return False
    for character in value:
        if not (character.isascii() and character.isalnum()
                or character == "-"):
            return False
    return True


def simulate_queue(commands, capacity):
    if type(capacity) is not int or not 1 <= capacity <= 20:
        raise ValueError("capacity must be an integer from 1 to 20")
    if type(commands) is not list or len(commands) > 100:
        raise ValueError("commands must be a list of at most 100 items")

    pending = deque()
    pending_ids = set()
    results = []

    for command in commands:
        if type(command) is not tuple or len(command) != 2:
            results.append(("INVALID", None))
            continue
        operation, task_id = command
        if type(operation) is not str:
            results.append(("INVALID", None))
            continue

        if operation == "submit" and valid_id(task_id):
            if task_id in pending_ids:
                results.append(("DUPLICATE", task_id))
            elif len(pending) == capacity:
                results.append(("FULL", task_id))
            else:
                pending.append(task_id)
                pending_ids.add(task_id)
                results.append(("ACCEPTED", task_id))
        elif operation == "take" and task_id is None:
            if pending:
                oldest = pending.popleft()
                pending_ids.remove(oldest)
                results.append(("TAKEN", oldest))
            else:
                results.append(("EMPTY", None))
        else:
            results.append(("INVALID", None))

    return results, list(pending)


commands = [
    ("take", None), ("submit", "A"), ("submit", "B"),
    ("submit", "A"), ("submit", "C"), ("take", None),
    ("submit", "A"), ("submit", "bad id"), ("take", None),
]
results, remaining = simulate_queue(commands, 2)
for result in results:
    print(result)
print(remaining)
assert results == [
    ("EMPTY", None), ("ACCEPTED", "A"), ("ACCEPTED", "B"),
    ("DUPLICATE", "A"), ("FULL", "C"), ("TAKEN", "A"),
    ("ACCEPTED", "A"), ("INVALID", None), ("TAKEN", "B"),
]
assert remaining == ["A"]
```

Expected output:

```text
('EMPTY', None)
('ACCEPTED', 'A')
('ACCEPTED', 'B')
('DUPLICATE', 'A')
('FULL', 'C')
('TAKEN', 'A')
('ACCEPTED', 'A')
('INVALID', None)
('TAKEN', 'B')
['A']
```

### 11.4 Walk through the state

| Command | Response | Queue after | Membership after (display only, sorted) |
|---|---|---|---|
| take | EMPTY | [] | [] |
| submit A | ACCEPTED A | [A] | [A] |
| submit B | ACCEPTED B | [A, B] | [A, B] |
| submit A | DUPLICATE A | [A, B] | [A, B] |
| submit C | FULL C | [A, B] | [A, B] |
| take | TAKEN A | [B] | [B] |
| submit A | ACCEPTED A | [B, A] | [A, B] |
| submit bad id | INVALID | [B, A] | [A, B] |
| take | TAKEN B | [A] | [A] |

There are three accepted submissions and two successful takes; 3−2 = 1 pending ID. The set does not encode order, even when its sorted display resembles the queue. Removal from the set is essential: forgetting it prevents legitimate resubmission. Using `discard` to hide missing index state can mask a synchronization bug; `remove` here makes broken internal membership visible. `if pending` protects the empty case in this sequential program. The validation condition groups the permitted ASCII alphanumeric characters with the separately permitted hyphen; no regular expression is needed. The type checks reject arbitrary custom objects for IDs and operations. `ValueError` is introduced here only as a clear contract for invalid outer arguments; broader exception handling is taught later.

Correctness reasoning: the invariant holds initially for two empty structures. An accepted submit appends a previously absent ID to both. A taken ID is the head and necessarily belongs to the set, so removing it from both preserves uniqueness and membership equality. Duplicate, full, invalid and empty operations leave both unchanged. The result log receives exactly one entry on each path. A finite list of commands guarantees termination. This reasoning assumes successful internal operations; unexpected resource exceptions such as `MemoryError` abort the simulation rather than promising transactional recovery. No state is published for the caller until the function returns.

For m commands, capacity B, and maximum ID length L (here 16), validation is O(L) per valid-length ID. Expected total time is O(m(L+1)+B) as a loose upper bound including the final snapshot (more tightly O(m(L+1)+r) for r remaining items). Under fixed L and r ≤ m, expected time is O(m). Hash operations can degrade under collision-heavy conditions. Pending state is O(B) logical entries at most; the ordered result log costs O(m), and the returned snapshot costs O(r). An unbounded result log would still be a resource problem even if pending state is bounded. Here the 100-command limit bounds that log. This is not a measured byte estimate.

### 11.5 Negative tests and independent variation

Copy the reference function into your own script. Write expected outputs before running these cases:

| Case | Expected behavior |
|---|---|
| Empty command list, capacity 1 | ([], []) |
| Single take | EMPTY; no remaining IDs |
| Capacity 1, submit A then B | ACCEPTED A; FULL B; remaining A |
| Capacity 1, submit A twice | ACCEPTED A; DUPLICATE A, not FULL |
| Take A then resubmit A | Resubmission accepted |
| ID 16 ASCII characters | Accepted if room |
| Empty ID; 17-character ID; Unicode letter; whitespace; list or Boolean ID | INVALID; no state change |
| Wrong tuple length; unknown operation; `take` with non-None ID | INVALID |
| Capacity 0, 21, True or 1.0 | ValueError |
| Outer tuple; 101-command list | ValueError |

Check FIFO using distinct IDs, not just one ID repeatedly. Test a rejected submission between valid operations, then drain and verify no accepted work disappeared. Compare the original command list against a snapshot after execution. Negative tests must catch the specific expected failure rather than pass when any unrelated exception is raised. In tests, assertions are appropriate; in application validation, retain explicit checks.

Independent variation: change the requirement to lifetime uniqueness during a single simulation, including IDs already taken. Design your own history set and explain its growth relative to B and m. Predict `submit A → take → submit A` before implementation. A history that grows forever would require a retention policy in a real service; do not claim this toy simulation provides durable deduplication. Acceptance: baseline and new policy are explicitly distinguished; the original reference stays unchanged; no rejected command mutates pending work; tests detect wrong FIFO, missing membership removal and silent eviction; you can explain the revised invariant and space cost without AI.

## 12. Independent programming exercises

Work from specifications, not the reference implementation. Use local synthetic data, standard-library-only Python and at most 100 records/commands per exercise. Use fixed small payloads. No exercise requires external accounts, API calls, real user data or deletion of files. Unless stated otherwise, functions receive the documented valid outer type; reject malformed entries explicitly with `ValueError` or a documented status before mutating state. Write a contract, pseudocode, trace table, test inputs and expected outputs, then code. Each submission should include code, tests, observed output, a time/space argument and a short design defense. Hints are progressive; use them only after an independent attempt. Complete solutions are intentionally withheld.

### Exercise 1 — Preserve observation order and multiplicity (beginner)

**Objective:** select a sequence when duplicates are meaningful. Implement a function taking a list of at most 100 bounded integers and returning a new list containing values ≥ 0 in original order. The input must remain unchanged. Reject non-integer entries (including Boolean values). Example: `[3, -1, 3, 0] → [3, 3, 0]`. Empty input returns `[]`; `[-2]` returns `[]`; `[True]` fails validation. Trace the accumulator through each element. Hint 1: choose a structure whose append preserves repeats. Hint 2: each input contributes at most one output. Acceptance: all cases and an all-repeated case pass, a set-based mutant fails, and you explain O(n) time and O(k) output entries for k retained values.

### Exercise 2 — Inventory lookup with conflict detection (beginner/intermediate)

**Objective:** select a mapping and enforce explicit identity. Input: a list of `(sku, stock)` tuples (SKU nonempty ASCII string up to 16 characters, stock exact integer 0–1000), and one valid SKU to query. Build an index accepting identical repeats but rejecting conflicting stock for the same SKU with `ValueError`; return `(found, stock_or_none)`. Example: `[('A', 0), ('B', 4), ('A', 0)]`, query A → `(True, 0)`; query C → `(False, None)`. Empty list returns missing; `[('A', 0), ('A', 3)]` fails even when querying B. Reject Boolean stock and malformed tuples. Hint 1: distinguish key presence from value truthiness. Hint 2: compare the old value before assignment. Acceptance: no silent overwrite, no false missing for zero stock, input unchanged, expected O(n) construction and expected O(1) lookup under bounded hashing assumptions.

### Exercise 3 — Permission membership index (intermediate)

**Objective:** compare repeated membership costs while preserving request order. Input: two lists of at most 100 valid IDs (nonempty ASCII alphanumeric strings up to 16 characters), permitted IDs and requested IDs. Output a list of `(ID, allowed_boolean)` for every request, preserving duplicates. Example: permitted `[A, B, A]`, requested `[C, A, A]` → `[(C, False), (A, True), (A, True)]`. Empty requests return `[]`; empty permitted list makes every valid request denied. Invalid ID or malformed input fails before output. Build the index once; implement a list-only comparison on the same fixtures. Hint: membership results and request ordering are separate concerns. Acceptance: equality of both implementations, no omission of repeated requests, expected O(n+q) index-based work versus O(nq+q) worst-case for repeated list lookup (including per-request output), plus output and index space accounting. This toy membership check is not real authorization; never deploy it as an access-control system.

### Exercise 4 — Debug a LIFO undo buffer (intermediate)

**Objective:** find a semantic bug even when code runs. Review the following deliberately defective fragment; it is a reading/debugging exercise, not a correct reference.

```python
# Deliberately wrong: remove the oldest, not newest, entry.
def undo_last(history):
    if history:
        return history.pop(0)
    return None
```

Contract: history is a list of action labels (nonempty bounded strings), and the function removes and returns the newest action, or `None` when empty; `None` is not a legal label. For `[A, B, C]`, return C and leave `[A, B]`. For `[A]`, return A and leave `[]`; empty returns `None` without mutation. Decide where to validate labels (e.g., admission) and document the trusted-history precondition of the pop operation. Do not scan the entire history on each pop merely to validate a previously validated structure. Hint 1: trace three distinct labels. Hint 2: inspect the endpoint. Write a failing test before the fix; run it against the faulty code, correct the implementation, and rerun. Acceptance: original faulty implementation fails a semantic test; fixed code passes, mutation is documented, and you can explain amortized end-removal cost and why input validation placement matters.

### Exercise 5 — Change a queue admission policy (challenging)

**Objective:** combine ordered storage, identity and a failure policy. Design a sequential task simulation similar in scope to Lab B, but each submission includes a task ID and immutable integer payload in 0–100. Use the command format `('submit', id, payload)` or `('take', None, None)`. IDs obey Lab B's syntax; capacity 1–20 and at most 100 commands. A repeated pending ID with identical payload returns DUPLICATE; a changed payload returns CONFLICT, regardless of capacity. New submissions when full return FULL. A take returns the oldest ID and payload, or EMPTY. A taken ID may be submitted with a new payload. Define exact result tuple shapes in your contract before coding; invalid commands return INVALID and do not change state. For capacity 1, submit A/3, submit A/4, take, submit A/4: expect acceptance, conflict, retrieval of A/3, acceptance of A/4. Hints: queue can contain IDs, mapping can associate IDs with payloads; remove from both when taking; compare equality before deciding full. Acceptance: tests for conflicts, exact duplicates, FIFO, invalid payloads and re-admission, equality of index keys and queued IDs, independent oracle using a simple list of pairs, and expected operation-cost analysis. The code must not discard a pending job to make room.

## 13. Integrated mini-project — Local ML evaluation job scheduler

**Purpose:** apply data structure selection to a realistic but bounded AI engineering workflow. This is an in-file practice project, not an additional repository in the curriculum. It does not run models, train networks, use GPUs, call providers, or represent a production scheduler. It prepares you for the module-level order-record project and later service engineering.

**Difficulty:** intermediate. **Prerequisites:** complete both guided labs and the independent conflict-policy exercise. **Problem:** a single-threaded evaluation worker admits synthetic model evaluation jobs, retrieves them in submission order and records recent retrieval events. Jobs have unique pending IDs and immutable small payloads `(model_name, sample_count)`; multiple different IDs may have identical payloads. The scheduler does not calculate scores or perform inference; a retrieval only transfers a simulated job to the caller. Avoid referring to a retrieved job as a completed model evaluation.

### 13.1 Requirements and data model

- Input is a list of at most 100 tuples with four fields `(operation, job_id, model_name, sample_count)`. Use exact built-in types for input fields.
- Submit: operation `submit`; ID as in Lab B; model name one of `baseline` or `candidate`; exact integer sample count 1–20. Take: `('take', None, None, None)` only. Other shapes/values return INVALID with no state effect. Reject outer non-list or over-limit command count with `ValueError`.
- Capacity is 3 pending jobs, and recent retrieval history retains at most 2 events (fixed instructional constants). At capacity, reject new work; never silently evict pending jobs. Recent history may intentionally discard old retrieval events.
- Identical pending ID and payload: DUPLICATE. Same pending ID with changed payload: CONFLICT. Check duplicate/conflict before FULL. A taken ID may be re-admitted. Invalid commands take precedence over identity and capacity checks.
- Output: `(results, remaining_jobs, recent_retrievals)`, each a list. Results are tuples `(status, job_or_none)` where job is `(ID, model_name, sample_count)` for ACCEPTED, DUPLICATE, CONFLICT, FULL and TAKEN; for submit responses the job is the submitted record (even for CONFLICT); EMPTY and INVALID carry `None`. Pending jobs and recent history are lists of job tuples. History contains only the latest successful retrievals in retrieval order. Empty take leaves history unchanged.
- Every input command receives exactly one result. Accepted submissions minus successful retrievals equals remaining pending count; rejected work leaves all operational state intact. The original input list is not mutated. No real job execution or timestamps are needed.

Suggested implementation decomposition: `validate_command`, `simulate_scheduler`, and a test function. A queue of IDs provides FIFO, a dictionary maps pending IDs to payloads, and a bounded deque stores recent retrievals. A result list preserves the command-response order. Do not add a separate set when the dictionary already supplies membership. Alternatively, a list-based reference oracle can hold the whole pending record and scan for IDs. The optimized and oracle versions must implement the same contract.

```text
submit command -> validate -> lookup pending ID
       -> invalid: report INVALID
       -> duplicate or conflict: reject explicitly
       -> full: report FULL
       -> otherwise update index + enqueue ID

take command -> validate -> check pending empty
       -> empty: report EMPTY
       -> otherwise dequeue oldest ID, remove mapping,
          append retrieved record to lossy recent history
return all responses + ordered pending snapshot + recent snapshot
```

### 13.2 Representative fixture and expected result

Use this scenario, with job notation A = `('A', 'baseline', 5)`, B = `('B', 'candidate', 6)`, C = `('C', 'baseline', 7)`, D = `('D', 'candidate', 8)`, A2 = `('A', 'candidate', 9)`. These symbols abbreviate the actual three-field tuples in the result contract.

| Operation | Expected response | Pending IDs | Recent retrieval IDs |
|---|---|---|---|
| submit A | ACCEPTED A | A | — |
| submit B | ACCEPTED B | A, B | — |
| submit C | ACCEPTED C | A, B, C | — |
| submit D | FULL D | A, B, C | — |
| submit A | DUPLICATE A | A, B, C | — |
| submit A2 | CONFLICT A2 | A, B, C | — |
| take | TAKEN A | B, C | A |
| submit A2 | ACCEPTED A2 | B, C, A | A |
| take | TAKEN B | C, A | A, B |
| take | TAKEN C | A | B, C |

Expected remaining jobs: `[('A', 'candidate', 9)]`. Expected recent retrievals: `[('B', 'candidate', 6), ('C', 'baseline', 7)]`. Four accepted submissions, three takes and one pending job reconcile. The oldest retrieval A is intentionally no longer in recent history; the pending A2 was not discarded. Include tests with empty input, take on empty state, invalid ID, invalid model, Boolean count, limit count 20 and out-of-range count 21, malformed command, full state, duplicate and conflict, queue drain, and re-admission after a take. Also test identical payloads with different IDs; both must remain distinct jobs.

### 13.3 Implementation and verification plan

First write the state invariant: queued IDs are unique and equal to the pending dictionary keys; dictionary payloads correspond to queued IDs; FIFO order follows accepted submissions; history equals the last two TAKEN records. Create a paper trace of the fixture and at least one independent unseen command sequence. Then implement without copying Lab B. Use the list-based oracle to compare complete response sequences and final states, not just response counts. On an intentionally faulty copy, replace FIFO removal with LIFO, remove the conflict check, or use `deque(maxlen=3)` with no admission check; demonstrate at least one independent test catches each chosen defect. Keep the correct reference and test expectations unchanged. Do not intentionally run the faulty code against real workloads.

Analyze complexity with m commands and maximum backlog B. Under bounded keys, validation and ordinary hashing, expected processing is O(m), pending logical storage O(B), recent history bounded O(1), output O(m). Snapshot construction adds O(r) for r pending entries. Worst-case hash costs differ. Explain why a bounded history does not bound total returned results. Report no benchmark unless actually measured under comparable workloads. All implementations must remain local and deterministic; no use of model names as commands, file paths or dynamic code.

**Deliverables:** your own local source script, test script or test functions, expected/observed evidence table, state trace, design decision note, complexity analysis, and one independent requirement change. Suggested change: allow only a fixed number of retrieval events or keep lifetime ID history; choose one and specify what happens when the limit is reached. Do not modify the canonical curriculum structure. **Acceptance:** all documented cases pass; exact FIFO and conflict precedence are verified; no input mutation or hidden work loss; at least two deliberate defects detected; independent explanation of why dictionary membership replaces an additional set and why bounded history is not a pending queue. No reference solution is supplied before your attempt.

## 14. Systematic debugging and engineering failure patterns

| Symptom | Likely cause | First diagnostic and correction |
|---|---|---|
| Queue produces newest job first | Wrong endpoint | Trace A, B, C; use `popleft()` for FIFO |
| Queue silently loses first job at capacity | Bounded deque auto-eviction | Fill to limit, submit new ID, inspect original jobs; reject explicitly |
| Re-submission never accepted | Stale membership index | Compare `set(pending)` and index after take; remove ID from both |
| Same pending ID changes payload | Dict assignment overwrites conflict | Check existing value before updating |
| Zero stock treated as missing | Truthiness check | Compare membership with `get()` result; use presence test |
| Repeated values disappear | Used set when multiplicity required | Check length and sequence, use list |
| Results differ in display order | Set iteration assumed ordered | Sort for presentation only, or preserve order during processing |
| TypeError when indexing set or hashing list | Wrong interface or unhashable key | Identify actual type; choose immutable business key |
| Every grouped row shows same state | Shared mutable object | Draw reference relationships; allocate separate nested values |
| Memory rises despite bounded queue | Unbounded result/history/index or retained payloads | Count all live structures and define retention limits |
| New index did not improve performance | Rebuilt repeatedly or expensive keys | Separate index construction from queries; inspect workload |

A systematic method: reproduce on a minimal fixture; state the required output; trace each mutation; identify the first divergence; test the suspected cause; make the smallest justified fix; rerun both positive and negative cases. A failed assertion should expose a defect, not be deleted to make tests pass. Avoid replacing the entire implementation before you understand the failure. If using `assert set(pending) == pending_ids` for diagnostic checks, note that materializing the set adds O(B) work and O(B) temporary entries per check in the ordinary model. Do not hide that cost in a performance claim about the original algorithm.

## 15. Real-world engineering applications and boundaries

| Discipline | Example | Structure choice and caveat |
|---|---|---|
| Software engineering | Undo history, local worklist | Stack or deque; actual undo requires reversible state |
| Data engineering | Group order records and check duplicate IDs | Dict of groups, membership index; define identity and conflict semantics first |
| DevOps/SRE | Last N diagnostic events | Bounded deque for explicitly lossy local window; not an audit store |
| ML engineering | Batch predictions and ID-to-score lookups | List retains batch order, dict indexes IDs; verify one-to-one identity and duplicate policy |
| AI engineering | Local inference request admission | Deque + mapping; explicit bounds, no inferred remote delivery guarantees |
| AI infrastructure | Local cache key index and scheduling | Dict for lookup, but a cache additionally needs expiry, eviction, size and consistency rules |
| Agentic systems | Ordered pending workflow steps | Queue or stack depending on step contract; real tools need approval, failure handling and persistence |

A Python container represents local program state; a production data store or distributed message broker provides different guarantees. A model-serving system might batch requests, prioritize them, or limit per-tenant load. These are scheduling policies beyond FIFO. A dictionary can index cached values but does not by itself implement LRU, expiration, tenant isolation or durable storage. A set of seen IDs cannot establish exactly-once business effects across process restarts. The lesson's examples are foundations, not production implementations.

The module-level order-record project requires ordered output, explicit duplicate/conflict behavior, grouping and verification. Use a dictionary for record identity and aggregation when appropriate, a list for preserved output rows, and a set only when membership alone is sufficient. File 06 continues the LIFO intuition into the interpreter's call stack. File 05 (studied after File 06 in this tree) covers comprehensions; File 08 owns advanced sorting keys and stability; File 10 owns the broader collection-bug review. Stage 2 develops formal algorithms and data structures, while subsequent Python and backend modules cover stronger error handling, concurrency, storage and production scheduling.

## 16. Safety, reproducibility and independent learning

- Use only small synthetic data; never include real customer IDs, model requests, access tokens, confidential text or production logs in study evidence.
- No paid compute, network calls, package installs, administrator privileges or destructive shell commands are required. Stop if a generated suggestion introduces any of them without a clear authorized need.
- Bound both pending items and command count. For real workloads also bound payload sizes, history and logging; a count limit is not a full memory budget.
- Keep input validation explicit; never use `eval()` or execute incoming task labels. Do not rely on assertions to reject untrusted data.
- Record interpreter version, OS, command, fixture, expected output, observed output, and failures. Do not fabricate measurements or use a guided sample as proof of your independent mastery.
- Work offline in your own local practice folder. Remove only your own temporary practice artifacts if you choose; no recursive deletion command is needed. Preserve evidence and never overwrite an approved curriculum file.
- Before requesting AI help, write your own data structure choice, invariants, pseudocode and tests. AI may help explain a concept or inspect a failed test during guided study, not solve the independent tasks for you. Do not share sensitive files. Review suggested APIs against the interpreter documentation, inspect every changed line, and run independent tests. Reject a suggestion that weakens, deletes, skips or mocks away contract checks to claim success. Verify both positive and negative behavior and retain evidence of any deliberate defect detection.
- During mastery assessment, disable AI assistance and code generation. Explain how each operation changes state; independently implement a changed requirement; locate and correct a defect; defend the cost model. A successful run of copied code does not demonstrate mastery.

## 17. Knowledge assessment and mastery gate

Answer without looking at the preceding examples or using AI. The questions test explanation, prediction, selection and debugging, not memory alone. Full solutions to assessment tasks are withheld until your independent attempt. Score one point per correct, justified answer (including all parts of a question); zero otherwise. Use your own traces as evidence.

1. Distinguish a sequence, mapping and set. Which preserves duplicates and position?
2. Explain the difference between a stack/queue ADT and a Python list/deque implementation.
3. Given an empty stack, push A, push B, peek, pop, push C, pop, pop. Predict all return values and the final state.
4. Given an empty FIFO queue, append A, B, C, remove once, append D, remove twice. Predict the retrieval sequence and remaining state.
5. Why does `list.pop(0)` cost O(n) in the usual model? Derive the shift count for draining 12 entries.
6. Explain amortized O(1) list append and why an individual append can be more expensive.
7. Explain why dict key lookup and set membership are not unconditional O(1), including key cost and collision behavior.
8. Explain why `{1, True, 1.0}` has one element, and design a domain validation policy to preserve distinctions if necessary.
9. Predict dictionary key order after creating keys A, B, updating A, deleting A, and adding A again. Is the result sorted by default?
10. Why is `if not stock.get(sku)` unsuitable for testing whether a zero-stock SKU exists?
11. Choose a structure for repeated membership queries over n IDs. Explain construction, q lookups and the memory trade-off.
12. Explain how to preserve first-occurrence order while deduplicating, including an invariant. Why is this insufficient for conflicting records?
13. A bounded deque of length 2 holds A and B. Predict what appending C does. Explain why that is unsafe for lossless task admission.
14. In Lab B, what happens when a pending ID is taken but not removed from the membership set? Construct a test that detects it.
15. Explain why an empty-state check followed by removal is not automatically thread-safe, and why an in-memory queue does not guarantee exactly-once business effects.
16. Select structures for a document-evaluation scheduler with ordered pending IDs, payload lookup, and latest two retrieval events. Defend the choice, list the invariants and identify one failure mode.

Suggested lesson gate (instructional threshold, not a formal stage policy): at least 14/16 justified answers; both guided labs with an independent variation; all five exercises and mini-project meeting their acceptance criteria; and a no-AI technical defense. Mandatory vetoes regardless of score: cannot explain FIFO versus LIFO; silently discards required work; silently overwrites a conflicting record; cannot distinguish expected/amortized from worst-case cost; weakens or fabricates tests; unsafe real-data use. If blocked, revisit the specific section, use a new fixture, reimplement independently, and rerun the assessment with different inputs. Do not advance based on reading alone.

Evidence record to complete after your work:

| Field | Your evidence |
|---|---|
| Interpreter, OS and command | |
| Predicted and observed outputs for both labs | |
| Independent variations and changed invariants | |
| Exercise test results and unresolved failures | |
| Mini-project requirement-to-test mapping | |
| Deliberate defect detected and corrected | |
| Complexity model and trade-off explanation | |
| AI assistance disclosure (if any) | |
| Assessment score and no-AI defense | |
| Remediation and retest result | |

No field is pre-populated with learner success. Retain this record in your personal evidence notes, not as a new mandatory file in the project tree.

## 18. Summary and next learning step

Choose data structures by required semantics first and operation costs second. A list preserves sequence and repeated values; a dictionary maps keys to associated values; a set tracks distinct hashable elements; a stack retrieves the latest item; a queue retrieves the earliest. A list works well as a stack, while a deque supports efficient FIFO endpoint operations. Hash-based lookup is normally efficient under stated assumptions but can degrade. Combining collections requires explicit synchronization of their logical states, and every retained collection contributes to memory cost. A bounded diagnostic history may discard items by design; a lossless work queue must never silently do so. The next scheduled topic is `06-recursion-basics.md`, which uses LIFO reasoning and extends it to function calls and termination. Continue only after applicable learning and curriculum progression requirements are met.
