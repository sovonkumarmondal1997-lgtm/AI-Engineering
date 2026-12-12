# 02 — Counter, defaultdict and deque

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C02-Practical Python and Data Processing/`  
**Module:** `14-Standard-Library-Toolkit/`  
**Subcategory:** `SC02-Collections-Iteration-and-Functional-Utilities/`  
**Filename:** `02-counter-defaultdict-and-deque.md`  
**Design sequence:** Category 37/88 · Module 05/26 (not a learning-completion claim)  
**Teaching baseline:** Python 3.13; standard library only.  
**Suggested study budget:** 4–6 focused hours plus remediation; an estimate, not a deadline.

## 1. Purpose, prerequisites and learning outcomes

Imagine an inference API receives requests from three services. You need to count outcomes, group request identifiers by service, and retain the last three events for debugging. A general-purpose dictionary or list can implement all three tasks, but the standard library has containers whose semantics directly express each task. Selecting a container is an engineering decision about required behavior, not a contest to use the most sophisticated data structure.

This lesson opens SC02, applying the collection and loop fundamentals from C01 to practical data processing. It builds on Module 06's explicit validation and Module 07's structured record processing. The preceding numerical lessons supply the distinction between totals, sample summaries, and elapsed durations. Later [functools](03-functools-cache-and-partial.md), [bisect and heapq](06-bisect-heapq-and-sorted-collection-utilities.md), [itertools](07-itertools-and-iteration-recipes.md) and [operator](08-operator-and-functional-composition.md) lessons extend this toolkit. The [module project](../Projects/01-standard-library-file-and-time-toolkit.md) can count file types and group metadata. Formal hash-table implementation, amortized proofs, monotonic queues, graph traversal, distributed stream processing and concurrency internals are deferred to their designated modules and DSA stage.

### 1.1 Entry diagnostic (without AI)

| Prerequisite | Try this first | Remediation if blocked |
|---|---|---|
| Lists, tuples, dictionaries and sets | Make a dictionary from service name to a list of IDs; add another ID. | C01 Module 02 SC04–05 |
| Mutation, identity, hashability | Explain why `[]` cannot be a dict key and why two names may refer to one list. | C01 Module 02 SC06 |
| Loops and conditions | Count occurrences of `"ok"` in a list without using a specialized library. | C01 Module 03 |
| Functions and callables | Explain `list` versus `list()`; return a new empty list from a function. | C01 Module 04 |
| Grouping and Big-O intuition | Group four records by service and distinguish one pass from nested scans. | C01 Module 05 |
| Boundary validation | Reject an invalid record explicitly, not with `assert`. | Module 06 |
| JSON and testing | Serialize a simple dictionary and write a test for an expected exception. | Modules 07–09 bridge |

Revise only the missing prerequisite. A minimal understanding of subclasses is sufficient: a specialized dictionary inherits much of the behavior of a normal dictionary. You do not need to implement inheritance or custom protocols here. The test lab uses `unittest.TestCase`, a base class offering assertion methods; full OOP and testing architecture come later.

### 1.2 Outcomes

By the end you should be able to:

- Distinguish frequency maps, groups of values, sequences, queues and bounded histories.
- Construct and update a `Counter`; explain absent, zero and negative counts, `most_common`, `total`, `elements` and multiset operations.
- Use `defaultdict(list)`, `defaultdict(set)` and `defaultdict(int)` correctly; distinguish factory invocation, missing-key insertion, membership and non-mutating reads.
- Use `deque` as a stack, FIFO queue and bounded recent-history buffer; predict left/right operations, eviction, rotation and empty-container failures.
- Select a container by its operation mix and memory contract; distinguish an item-count limit from a byte limit.
- Implement, test and independently defend a bounded single-pass event aggregation utility with explicit recovery and invariants.
- Identify unsafe or misleading AI-generated collection code, including hidden state growth and silent eviction of required work.

## 2. Learning setup and workflow

Use a supported Python 3.13 patch release in a private scratch directory. Run `python --version` and `python -c "import sys; print(sys.executable); print(sys.implementation.name)"`. On Windows use the appropriate launcher if `python` is unavailable. No package installation, network, credentials, production files, admin privileges or cloud resources are needed. Avoid naming scripts `collections.py`, `queue.py`, `json.py` or `unittest.py`; this can shadow the standard library. Each numbered demonstration is a separate runnable script. Copy it, predict the output, run it, compare the result, change one input, and explain the change.

For the lab, save two temporary scripts as described in §9; these are learner-created scratch files, not additions to the curriculum tree. Limit inputs to 1,000 records, IDs to 32 ASCII characters, history to 100 events, and the service vocabulary to four names. Use synthetic data only. These are chosen lesson budgets, not universal safe limits. Stop a run if it unexpectedly takes more than ten seconds; inspect loop bounds and data sizes. If you create scratch files, do not overwrite existing files; close handles and remove only files you created after preserving redacted evidence. Expected outputs below are teaching fixtures, not execution claims about your machine.

Study sequence: first principles → Counter → defaultdict → deque → container selection → guided lab → independent exercises → mini-project → assessment and mastery. Do not read an independent solution from an AI before attempting the problem.

## 3. First principles: select the representation before writing the loop

### 3.1 What is a collection?

A collection stores references to objects and exposes operations for retrieving or changing them. A mapping associates a key with a value; a sequence preserves positional order. A set represents membership without repeated equal elements. A frequency map associates an element with a count. A multiset (also called a bag) permits multiple occurrences without needing to store a separate item for each occurrence. A group map associates a category with several values. A queue represents work in arrival order; a stack represents work in reverse arrival order. A deque (pronounced "deck") supports both ends.

Consider these four records in arrival order:

| Event ID | Service | Level |
|---|---|---|
| r1 | search | INFO |
| r2 | chat | ERROR |
| r3 | search | INFO |
| r4 | chat | WARNING |

Three questions have different answers:

```text
Counts by level:    INFO → 2, ERROR → 1, WARNING → 1
IDs by service:     search → [r1, r3], chat → [r2, r4]
Last 3 IDs:         [r2, r3, r4]
```

The counts deliberately lose event order and IDs. The groups preserve per-service order but not enough information to reconstruct global order without extra metadata. The last-three buffer deliberately loses older IDs. No one representation satisfies every requirement. Decide what information may be discarded and what must survive before choosing it.

### 3.2 Keys and values

Mappings use key equality and hashing to locate entries. Strings, integers and tuples whose contents are hashable are typical keys. Lists, dicts and sets are not hashable. A hash is an integer used to help locate entries; different keys can collide and still be distinct if they compare unequal. Equal keys must have equal hashes. `True`, `1` and `1.0` compare equal, so using them together as dictionary keys merges them; validate a schema rather than assuming types remain distinct. Do not hash mutable application state into a key that can change its equality/hash behavior. Values need not be hashable. A deque stores values in sequence and does not require hashable items.

A dictionary normally uses a hash-table-like representation. For common built-in keys under ordinary collision behavior, lookup and insertion have expected constant cost, though collisions, resizing and expensive hash/equality operations can make individual operations slower. This is a cost model, not a guaranteed latency bound. Full dictionary implementation belongs in later DSA/runtime lessons.

### 3.3 Baseline: do it manually first (E01)

```python
levels = ["INFO", "ERROR", "INFO", "WARNING"]
counts = {}
for level in levels:
    counts[level] = counts.get(level, 0) + 1

records = [("search", "r1"), ("chat", "r2"), ("search", "r3")]
groups = {}
for service, event_id in records:
    if service not in groups:
        groups[service] = []
    groups[service].append(event_id)

recent = []
for event_id in ["r1", "r2", "r3", "r4"]:
    recent.append(event_id)
    if len(recent) > 3:
        recent.pop(0)

print(counts)
print(groups)
print(recent)
```

Expected output:

```text
{'INFO': 2, 'ERROR': 1, 'WARNING': 1}
{'search': ['r1', 'r3'], 'chat': ['r2']}
['r2', 'r3', 'r4']
```

Trace the first iteration: `get` supplies zero without inserting anything; addition produces 1; assignment creates the key. For grouping, creation occurs only if the service is absent. For history, the fourth append temporarily grows the list to four and then removes the first item, shifting the remaining references left. All three answers are correct for this small input. The specialized alternatives remove repetitive bookkeeping and expose intent. They do not eliminate the need for requirements or validation.

## 4. Counter — frequency analysis and multiset semantics

### 4.1 Construction, lookup and increment (E02)

`Counter` is a dictionary subclass specialized for storing counts. Import it with `from collections import Counter`. It accepts an iterable of hashable elements, a mapping of keys to counts, or keyword counts. With no argument it starts empty. A string is an iterable of characters, not a single word or record; use a list of tokens to count words. A mapping is interpreted as existing counts, not as a stream of its keys. A list of `(key, value)` pairs is interpreted as elements (tuples), not key/count pairs. Be explicit about the input contract.

```python
from collections import Counter

counts = Counter(["ok", "fail", "ok"])
print(counts["ok"])
print(counts["missing"], "missing" in counts, counts.get("missing"))
counts["timeout"] += 1
print(dict(counts))
print(dict(Counter("aba")))
print(dict(Counter({"ok": 8, "fail": 2})))
print(dict(Counter([("ok", 8), ("ok", 8)])))
```

Expected output:

```text
2
0 False None
{'ok': 2, 'fail': 1, 'timeout': 1}
{'a': 2, 'b': 1}
{'ok': 8, 'fail': 2}
{('ok', 8): 2}
```

An absent subscription returns zero without creating an entry. In contrast, `get` follows normal dictionary semantics and defaults to `None`. `counts[key] += 1` reads the count, adds one and stores the resulting value. `len(counts)` is the number of stored keys, not the number of observations. Iteration yields keys in insertion order on the teaching baseline, not sorted counts or expanded observations.

Mental model for `Counter` subscription:

```text
key supplied → hash/equality lookup
                   ├─ found → stored count
                   └─ absent → return 0 (no insertion)
```

This is a conceptual flow, not literal source code. `Counter` does not validate that assigned values are nonnegative integers. Your application must enforce count semantics. For ordinary event counting use nonnegative integers, delete zero entries if membership denotes active categories, and avoid assigning arbitrary objects.

### 4.2 Updating, subtracting and signed counts (E03)

`update(iterable_or_mapping)` adds counts to existing ones rather than replacing matching values as ordinary `dict.update` does. `subtract` subtracts occurrences or supplied counts and retains zero and negative results. Both mutate the original and return `None`. Assignment replaces a value. `Counter.fromkeys()` is not implemented; use a plain dictionary or construct a Counter from explicit key/count mappings. `del` removes a stored key; deleting an absent Counter key does nothing on the teaching baseline, so do not depend on it to validate existence.

```python
from collections import Counter

c = Counter({"ok": 3, "fail": 1})
c.update(["ok", "timeout"])
c.update({"fail": 2})
print(dict(c), c.total())
c.subtract({"ok": 4, "fail": 5})
print(dict(c), c.total())
print("ok" in c, c["ok"])
print(dict(+c))
del c["ok"]
print("ok" in c, c["ok"])
```

Expected output:

```text
{'ok': 4, 'fail': 3, 'timeout': 1} 8
{'ok': 0, 'fail': -2, 'timeout': 1} -1
True 0
{'timeout': 1}
False 0
```

The total is the algebraic sum of stored counts, including negatives. It is a count of observations only if the model guarantees that every input contributes exactly one positive unit and that no signed adjustments occur. Signed counts are useful for reconciliation (expected inventory minus observed inventory). A negative count is not intrinsically a bug, but it is a bug in a frequency histogram whose counts should be nonnegative. Zero does not mean missing: membership is about stored keys. `+c` creates a new Counter containing only positive counts; it is not a validation or repair procedure for a corrupted histogram.

### 4.3 Ranking and expanding observations (E04)

`most_common(n=None)` returns a list of `(element, count)` pairs ordered from highest to lowest. With no limit it returns all stored keys (including zero and negative counts); with `n=0` it returns an empty list. Ties follow first encounter order. If tie-breaking is a business requirement independent of input order, define an explicit secondary ordering, for example `sorted(c.items(), key=lambda pair: (-pair[1], pair[0]))` for homogeneous string keys and integer counts. Avoid comparing heterogeneous keys as a generic fallback.

`elements()` returns an iterator expanding each key according to its positive integer count, in key encounter order. It is not a reconstruction of the original event stream. Zero/negative counts contribute nothing. Noninteger counts are outside its supported contract. Materializing the iterator can require memory proportional to the sum of positive counts, not just the number of keys.

```python
from collections import Counter

c = Counter(["b", "a", "a", "b", "c"])
print(c.most_common(2))
print(sorted(c.items(), key=lambda pair: (-pair[1], pair[0])))
print(c.most_common(0))
c["unused"] = 0
c["debt"] = -2
print(list(c.elements()))
print(len(c), c.total())
```

Expected output:

```text
[('b', 2), ('a', 2)]
[('a', 2), ('b', 2), ('c', 1)]
[]
['b', 'b', 'a', 'a', 'c']
5 3
```

Dry run: `b` and `a` both occur twice, but `b` was inserted first; the explicit lexical sort reverses that tie. `elements` expands five observations even though the total is three after the signed adjustment. Limit expansion to a small validated count budget. A malicious or mistaken count of one billion must not be expanded simply because the histogram itself is small.

### 4.4 Multiset arithmetic, equality and comparisons (E05)

For positive counts, addition combines multiplicities, subtraction removes multiplicities, intersection keeps the smaller multiplicity, and union keeps the larger multiplicity. These operators discard nonpositive output values. This differs from in-place `subtract`, which keeps signed results. Rich comparisons interpret missing counts as zero in Python 3.10 and later. Equality may hold even if explicit zero keys differ.

```python
from collections import Counter

left = Counter(a=3, b=1)
right = Counter(a=1, b=2, c=1)
print(dict(left + right))
print(dict(left - right))
print(dict(left & right))
print(dict(left | right))
print(left <= right)
print(Counter(a=1) == Counter(a=1, b=0))
print(dict(Counter(a=1)) == dict(Counter(a=1, b=0)))
```

Expected output:

```text
{'a': 4, 'b': 3, 'c': 1}
{'a': 2}
{'a': 1, 'b': 1}
{'a': 3, 'b': 2, 'c': 1}
False
True
False
```

Worked arithmetic: `left - right` computes a=2, b=-1, c=-1. The latter two are omitted. To preserve signed differences use a copy of `left` followed by `.subtract(right)`. A test checking only `Counter` equality may fail to detect leaked zero keys; also inspect `dict(counter)`, membership or the number of stored keys when that matters. The `|` symbol means maximum counts for two Counters, not the replacement semantics of ordinary dictionary merging.

### 4.5 When to use or not use Counter

Use it for small-to-moderate vocabularies, HTTP status distributions, token/word occurrence counts, file suffix summaries, duplicate detection, per-label confusion-analysis inputs and resource categories. If only presence matters use a set. If records must remain individually retrievable, retain them or a durable record store separately. If values have special domain rules (money, inventory constraints, mixed categories), enforce those rules rather than assuming Counter does. Counting very many distinct IDs can exhaust memory even if you process one event at a time. A fixed vocabulary, admission limits, external aggregation or an explicitly approximate algorithm may be more suitable.

## 5. defaultdict — grouping, default factories and missing keys

### 5.1 What is a factory?

A factory is a callable that creates or supplies a value. It need not be a class. `list` is a callable that, when called with no arguments, creates an empty list; `list()` is an already-created list and is not callable. `defaultdict` holds a `default_factory` (or `None`). For an absent key accessed by subscription, the factory is called without arguments, its returned value is inserted, and that value is returned. If the factory is `None`, missing subscription raises `KeyError`. Factory exceptions propagate; it is not an automatic fallback for invalid input.

```text
mapping[key]
  ├─ key exists → return existing value
  └─ key absent
       ├─ factory is None → KeyError
       └─ call factory() → store returned object → return that object
```

A read-like expression can create state. `.get`, membership and `.setdefault` do not invoke the factory. `setdefault(key, value)` inserts the supplied value when absent, including `None` if omitted. This difference matters at a validation boundary or in a monitoring endpoint which should not create a bucket simply because someone queried it.

### 5.2 Grouping IDs by category (E06)

```python
from collections import defaultdict

records = [("search", "r1"), ("chat", "r2"), ("search", "r3")]
groups = defaultdict(list)
for service, event_id in records:
    groups[service].append(event_id)

print(dict(groups))
print(groups.get("absent"), "absent" in groups)
print(groups["absent"], "absent" in groups)
print(groups["search"] is groups["chat"])
```

Expected output:

```text
{'search': ['r1', 'r3'], 'chat': ['r2']}
None False
[] True
False
```

Trace: first access to search invokes `list()` and stores a new empty list. `append` mutates that same list. First access to chat creates a different list. Later search access returns the original list, which is extended. The absent subscription creates a new empty group; the preceding `get` did not. If a read should be non-mutating, use `.get` or membership and define how to represent absence. If you return a stored list to another caller, the caller can modify it. For a read-only snapshot, return `list(existing)` or `tuple(existing)` and remember nested objects may still be shared.

### 5.3 Grouping, deduplication and accumulation (E07)

```python
from collections import defaultdict

rows = [("chat", "u1", 4), ("chat", "u1", 6), ("search", "u2", 3)]
unique = defaultdict(set)
totals = defaultdict(int)
for service, user, tokens in rows:
    unique[service].add(user)
    totals[service] += tokens

print({key: sorted(values) for key, values in unique.items()})
print(dict(totals))
print(totals.default_factory is int)
```

Expected output:

```text
{'chat': ['u1'], 'search': ['u2']}
{'chat': 10, 'search': 3}
True
```

Here the input has three rows but only two service/user membership pairs. The grouping with sets removes duplicates. Sorting each set is for deterministic display, not an intrinsic set ordering. `int()` gives 0, so it can support counts or totals. `Counter` is clearer when the task is counting occurrences or finding most-common labels; `defaultdict(int)` is useful for arbitrary additive quantities. Never add monetary floating-point values indiscriminately; use the explicit numerical model from 14.04.

### 5.4 Plain dict, setdefault and custom factories (E08)

```python
from collections import defaultdict

calls = []
def create_bucket():
    calls.append("created")
    return []

groups = defaultdict(create_bucket)
groups.get("a")
groups["a"].append(1)
groups["a"].append(2)
groups.setdefault("b", [9])
print(dict(groups), calls)
groups.default_factory = None
try:
    groups["c"]
except KeyError:
    print("missing key rejected")

plain = {}
for key, value in [("a", 1), ("a", 2)]:
    plain.setdefault(key, []).append(value)
print(plain)
```

Expected output:

```text
{'a': [1, 2], 'b': [9]} ['created']
missing key rejected
{'a': [1, 2]}
```

The custom factory is instrumented with a side effect solely to observe when it runs; prefer a cheap, predictable factory in real data processing. Python evaluates arguments before the method call, so `plain.setdefault(key, expensive_factory())` can do unnecessary work even when the key exists. `defaultdict(expensive_factory)` calls the factory only on missing subscription, but a factory that opens resources creates an ownership problem: mapping membership does not close a file or socket. Use explicit context management for resources. A factory receives no missing key argument; if construction depends on the key, use an explicit branch or a deliberately designed abstraction later. Changing `default_factory` affects future missing keys only. It does not rewrite existing values.

### 5.5 Shared mutable default: a subtle bug (E09)

```python
from collections import defaultdict

shared = []
wrong = defaultdict(lambda: shared)
wrong["chat"].append("r1")
wrong["search"].append("r2")
print(dict(wrong), wrong["chat"] is wrong["search"])

right = defaultdict(list)
right["chat"].append("r1")
right["search"].append("r2")
print(dict(right), right["chat"] is right["search"])

def failing_factory():
    raise ValueError("synthetic failure")

bad = defaultdict(failing_factory)
try:
    bad["chat"]
except ValueError:
    print("factory failure", len(bad))
```

Expected output:

```text
{'chat': ['r1', 'r2'], 'search': ['r1', 'r2']} True
{'chat': ['r1'], 'search': ['r2']} False
factory failure 0
```

The wrong factory always returns the same list, so two dictionary entries reference one object. A factory is not inherently fresh; freshness depends on its implementation. A factory can intentionally return a shared immutable constant, but it must not unintentionally share mutable buckets. Other forms of this error include `dict.fromkeys(keys, [])`. Test identity as well as equality to verify independent buckets. If the factory raises, the failing missing access does not perform its normal insertion; arbitrary factory side effects are not rolled back.

### 5.6 Grouping is not bounded streaming by default

A `defaultdict(list)` that retains every row uses storage proportional to row count, even if the number of services is fixed. `defaultdict(set)` retains distinct membership pairs; it is not bounded by the number of groups alone. `defaultdict(int)` can be much smaller if all you need are totals. If each key gets a recent history, use a factory returning a fresh `deque(maxlen=w)`, but also bound the number of keys. An unbounded service identifier space still grows without limit. Never silently create a bucket for a malformed tenant, authorization role or model name. Validate vocabulary and permissions before subscription, and avoid defaults for required configuration fields.

## 6. deque — stacks, queues and bounded history

### 6.1 Queue semantics and end operations (E10)

A FIFO queue (first in, first out) processes earliest arrivals first. A LIFO stack processes the most recent addition first. `deque` is a double-ended sequence: append and remove from either end without shifting all the remaining items. `deque(iterable, maxlen=None)` initializes left-to-right. `append` adds to the right, `appendleft` to the left; `pop` removes from the right, `popleft` from the left. The append methods mutate and return `None`; pop methods return the removed item. Both pop methods raise `IndexError` when empty. `d[0]` and `d[-1]` inspect ends without removal.

```python
from collections import deque

pending = deque(["r1", "r2"])
pending.append("r3")
pending.appendleft("urgent")
print(list(pending))
print(pending.popleft())
print(pending.pop())
print(pending[0], pending[-1])
print(list(pending))
pending.clear()
try:
    pending.popleft()
except IndexError:
    print("empty queue")
```

Expected output:

```text
['urgent', 'r1', 'r2', 'r3']
urgent
r3
r1 r2
['r1', 'r2']
empty queue
```

A left append can be appropriate for a controlled priority override, but it is not a general priority queue and may starve ordinary work. For simple FIFO, append right and pop left. For stack semantics, append and pop right; a list is often sufficient for a stack. `if pending: pending.popleft()` works in single-owner code but is not an atomic check-and-pop in concurrent code.

### 6.2 Bounded deque and eviction (E11)

`maxlen` is the maximum number of items (or `None` for an unbounded deque). It is read-only once constructed. When a full bounded deque receives an append at one end, the oldest item at the opposite end is discarded; the append does not return the discarded item. Construction from an iterable keeps its last `maxlen` items. `maxlen=0` is legal: items are consumed but none are retained. Negative capacity is invalid. Applications must decide whether zero capacity is meaningful. `insert` into a full bounded deque raises `IndexError` instead of silently evicting.

```python
from collections import deque

history = deque(maxlen=3)
for event_id in ["r1", "r2", "r3", "r4"]:
    history.append(event_id)
    print(list(history))
history.appendleft("r0")
print(list(history), history.maxlen)
print(list(deque([1, 2, 3], maxlen=2)))
print(list(deque([1, 2, 3], maxlen=0)))
try:
    history.insert(1, "extra")
except IndexError:
    print("full insert rejected")
```

Expected output:

```text
['r1']
['r1', 'r2']
['r1', 'r2', 'r3']
['r2', 'r3', 'r4']
['r0', 'r2', 'r3'] 3
[2, 3]
[]
full insert rejected
```

Trace the fourth append:

```text
capacity 3; arrival order from left to right
before: [r1 | r2 | r3]
append r4 at right, discard r1 from left
 after: [r2 | r3 | r4]
```

A later `appendleft("r0")` instead evicts r4. The deque is a last-N-arrivals buffer only if insertion policy is append-right; it is not a last-N-seconds window, a chronological timestamp sort, an acknowledgment queue or a permanent log. It stores references, not independent snapshots. If an event dict is changed elsewhere, the retained object can reflect that change. Freeze data to immutable tuples or copy intentionally.

### 6.3 Batch operations and rotation (E12)

`extend` appends an iterable on the right in its iteration order. `extendleft` repeatedly appends each item on the left, reversing its order relative to the source. `rotate(n)` moves right by n steps; negative values rotate left. It mutates and returns `None`. `reverse` reverses in place. `count` and membership scan values; `remove` removes the first equal value or raises `ValueError`; `index` locates the first matching position or raises `ValueError`. Indexing near the ends is efficient, but middle indexing can be linear. Deques do not support normal slice syntax; convert to a list only if that cost is acceptable.

```python
from collections import deque

d = deque([3, 4])
d.extend([5, 6])
d.extendleft([1, 2])
print(list(d))
d.rotate(1)
print(list(d))
d.rotate(-1)
print(list(d), d.index(4), d.count(2))
d.remove(3)
print(list(d))
```

Expected output:

```text
[2, 1, 3, 4, 5, 6]
[6, 2, 1, 3, 4, 5]
[2, 1, 3, 4, 5, 6] 3 1
[2, 1, 4, 5, 6]
```

To preserve source order when extending left, use `extendleft(reversed(values))` for a reversible finite sequence, accepting the additional constraints. Rotation is useful for illustrative round-robin traversal of a fixed small set of workers, but does not implement distributed scheduling or fairness guarantees.

### 6.4 A rolling count with explicit eviction (E13)

Sometimes a recent window must support queries without rescanning it. Maintain a deque and a Counter together. Before appending to a full deque, explicitly pop the leftmost item and decrement its count. Remove a zero count to keep membership and key cardinality meaningful. Then append and increment the new value. The invariant is `dict(counts) == dict(Counter(window))` and `counts.total() == len(window)` for a positive capacity. This invariant is about a window, not all historical events.

```python
from collections import Counter, deque

window = deque(maxlen=3)
counts = Counter()
for level in ["ok", "fail", "ok", "timeout", "ok"]:
    if len(window) == window.maxlen:
        expired = window.popleft()
        counts[expired] -= 1
        if counts[expired] == 0:
            del counts[expired]
    window.append(level)
    counts[level] += 1
    print(list(window), sorted(counts.items()))
```

Expected output:

```text
['ok'] [('ok', 1)]
['ok', 'fail'] [('fail', 1), ('ok', 1)]
['ok', 'fail', 'ok'] [('fail', 1), ('ok', 2)]
['fail', 'ok', 'timeout'] [('fail', 1), ('ok', 1), ('timeout', 1)]
['ok', 'timeout', 'ok'] [('ok', 2), ('timeout', 1)]
```

The third-to-fourth transition removes one `ok` before adding `timeout`; the fourth-to-fifth removes `fail` entirely. A common defect is appending first and then removing the leftmost element: implicit eviction has already happened, so you remove the wrong item and shorten the window. Another is leaving zero keys behind, which can grow indefinitely for changing categories. Count-window operations should be owned by one processing component; concurrent mutation of the two containers would require synchronization or message ownership. The simple example deliberately has no threads and a fixed nonzero capacity. A time-based window additionally requires timestamp policy, boundary semantics and handling of out-of-order arrivals; do not infer time from capacity.

## 7. Internals, performance and engineering selection

### 7.1 Why list.pop(0) is different from deque.popleft()

A CPython list is conceptually a resizable array of object references. Removing the first reference requires moving the remaining references, so the cost grows with list length. Appending at the end is amortized constant time in the usual cost model, with occasional resizing. Deque's documented end-operation performance is approximately constant in either direction; an implementation can maintain segmented storage and positions at the ends rather than shifting every item. CPython uses a block-based representation, but block sizes, layout and allocator details are implementation choices, not portable APIs. Think of this conceptual representation (not a byte-level layout):

```text
list:   [a][b][c][d][e]   pop(0) → [b][c][d][e] (shift)
deque:  left → [a b] ⇄ [c d] ⇄ [e] ← right
        popleft moves the left boundary; unrelated references need not shift
```

The trade-off is that random access near a deque's middle may traverse storage rather than indexing a contiguous reference array. Counter/defaultdict are mappings, not indexed sequences; their overhead includes keys, values and hash-table storage. Memory allocation may retain capacity after deletion; clearing a container does not guarantee the process RSS immediately falls. The same object may be referenced by several containers. `sys.getsizeof` measures shallow object size, not all recursively referenced objects or allocator overhead; profiling is later in Module 21.

### 7.2 Operation-cost model

Let `n` be number of observations, `k` the number of distinct stored keys, `w` the positive window capacity, `m` the number of entries requested for a ranking, and `s` the total of positive integer counts. Assume bounded key/value sizes, cheap hash/equality, ordinary collision patterns, and fixed-cost integer arithmetic for small counts. Arbitrarily long keys/integers and custom equality/hash can invalidate those simplifying assumptions.

| Operation | Typical / model cost | Extra or retained space |
|---|---|---|
| Plain dict, Counter or defaultdict lookup | expected O(1), not worst-case guarantee | no new key for ordinary read; defaultdict absent subscription may allocate |
| Count n observations | expected O(n) | O(k) stored counts |
| Group n values in lists | expected O(n) amortized | O(k + n) references |
| Group n values in sets | expected O(n) under normal hashing | O(k + distinct membership pairs) |
| `Counter.total()` | O(k) | accumulator |
| `most_common()` all | O(k log k) upper model for sorting | O(k) result and working space |
| `most_common(m)` small positive m | CPython uses a top-k selection path, often O(k log m) for 1 < m < k; m=1 uses a max path | O(m) output and typical selection state |
| Expand `elements()` | O(k + s) full consumption | iterator state; O(s) if materialized |
| list append/pop at right | amortized O(1) append; end pop generally O(1) amortized | O(n) references |
| list insert/pop at left | O(n) movement | O(n) retained references |
| deque append/pop at either end | approximately O(1) per operation | O(w) retained references for bounded history; unbounded otherwise |
| deque membership, middle indexing | O(n) worst for n stored items | no full copy needed |
| list(deque) / report snapshot | O(n) | O(n) new references |

The complexity of small-top-k selection describes CPython's implementation, not a Python language guarantee or an obligation to implement a heap yourself. Full ranking can be simpler for small vocabularies. Repeated full sorts per event are often unnecessary. `most_common` ties use encounter order rather than a sort of the keys. Hashing and object allocation costs are real even when asymptotic labels match. Do not claim that a specialized container is always faster: data size, input representation, interpreter and operation mix matter.

### 7.3 Optional controlled measurement (E14)

Use the timing principles of 14.05. This small experiment measures construction plus repeated removal, not isolated single-operation latency. Compare equal workloads, keep setup clear, use multiple runs, and do not assert that a particular runtime must be faster. The values depend on the environment.

```python
from collections import deque
from timeit import repeat

n = 2_000

def drain_list():
    items = list(range(n))
    while items:
        items.pop(0)

def drain_deque():
    items = deque(range(n))
    while items:
        items.popleft()

for name, func in [("list", drain_list), ("deque", drain_deque)]:
    seconds = repeat(func, repeat=3, number=5)
    print(name, round(min(seconds) / 5 * 1_000, 3), "ms per drain")
```

Expected output properties: two labeled lines with nonnegative finite elapsed estimates, each derived from the minimum of three five-call runs divided by five and converted to milliseconds. Actual values vary. No correctness test should assert the speed ratio. `timeit` disables garbage collection during timing by default; this is a synthetic microbenchmark, not a production latency distribution. With a fixed small window size, both list and deque may be adequate; the complexity distinction matters more as the window grows. The exercise deliberately avoids large memory or CPU workloads. Record Python version, workload, number of repetitions and actual measurements only if you run it.

### 7.4 Decision table

| Requirement | Start with | Avoid assuming |
|---|---|---|
| Count events by status | Counter | A count is not automatically validated or durable. |
| Preserve per-group input order | defaultdict(list) | Group storage is not bounded merely because it is streamed. |
| Unique IDs by group | defaultdict(set) | Sets do not preserve insertion order as a documented guarantee. |
| Accumulate numeric totals | defaultdict(int) or explicit dict | All numeric values have the same semantics. |
| Required keys with strict absence behavior | dict | Automatic defaults are always appropriate. |
| FIFO single-owner tasks | unbounded deque with explicit admission policy | A bounded history can safely drop required work. |
| Recent diagnostics | deque(maxlen=w) | Item capacity equals a memory or time limit. |
| Random indexing, slicing | list | deque is a drop-in list replacement. |
| Producer/consumer synchronization | queue.Queue or suitable later concurrency abstraction | End-operation safety makes compound logic atomic. |
| Crash recovery and durable work | Durable system with explicit acknowledgment | Any in-memory container persists after process loss. |

## 8. Production boundaries and failure reasoning

### 8.1 Count limits versus byte limits

A window of 100 items can still retain 100 very large payloads. A fixed number of counters may have very large integer values or long keys. The combination `defaultdict(lambda: deque(maxlen=100))` may create unlimited groups even though each group is bounded. Estimate total reachable data: number of active groups × per-group capacity × worst-case admitted record size, plus counters, mapping overhead and snapshots. Set a policy for unknown categories, high-cardinality inputs, expiration and rejection. A time or record count budget does not imply a strict OS memory limit. In this lesson a bounded decoded record contract and finite vocabulary support a meaningful working-space model; upstream byte limits belong in the file/HTTP modules.

### 8.2 Error boundaries and representation conversion

A container is not a schema validator. A missing required service cannot be mapped silently into a default group. A malformed record should be explicitly rejected or cause the batch to fail under a documented policy. Separate invalid input from environmental or programming errors. Do not catch every exception to keep a batch running. Count accepted/rejected records and report the denominator for any percentage. Do not expose raw payloads or identifiers unnecessarily in diagnostics; synthetic IDs below are safe fixtures. A real system may need redaction, minimization and retention limits.

At an API or JSON boundary, use ordinary dicts/lists with string keys and known primitive values. A Counter and defaultdict are dict subclasses, but JSON cannot restore their specialized behavior or factories. A deque is not directly serializable by the default encoder; use `list(d)` after ensuring its contents are permitted. Conversion is shallow; copying nested mutable values needs a deliberate ownership rule. Never deserialize untrusted pickle to restore a factory or deque. The later binary and security lessons own deeper serialization risks.

### 8.3 Ownership and concurrency awareness

Deque supports thread-safe append/pop operations as documented, but a sequence such as check length → remove → decrement counter → append is not a single atomic transaction. Do not infer safety for arbitrary operations, iteration, user-defined equality, or composite state. A thread-safe blocking queue adds waiting, admission limits and task coordination; it still is not durable. In an asynchronous application, use the appropriate concurrency primitives later. The lab's collections live inside one function with one owner and no callbacks modifying their state. No lock, background task, file, database or process lifecycle is needed for the core logic. If used inside a file-reading context, the caller owns closing the file, including on failure.

## 9. Guided practical lab — bounded service-event report

### 9.1 Overview, objectives and prerequisites

**Difficulty:** Intermediate. **Associated lesson:** 14.02. **Tools:** Python 3.13 standard library (`collections`, `re`, `json`, `unittest`). **Environment:** private scratch directory, no external dependencies. **Problem:** a synthetic stream of service records must produce exact whole-batch level counts, per-service recent ID groups and a global recent window. The report must reconcile every observed record, reject malformed rows without storing raw contents, and stop on invalid configuration or batch-limit breach. This resembles a small log-investigation tool, not a production monitoring service.

We choose bounded groups of IDs rather than full lists for the lab to demonstrate both `defaultdict` and bounded `deque`. Section 5 already teaches full `defaultdict(list)` grouping. If the requirement is all IDs, a truncated history is incorrect; the caller must request a different representation. We keep window frequencies as a derived query rather than a second persistent Counter to keep this lab simple; E13 demonstrates incremental maintenance when needed.

### 9.2 Contract before coding

- Input: a finite iterable of decoded record objects. Each record must be exactly a built-in dict with exactly `event_id`, `service`, `level` string keys. Values must be exact strings. IDs must match `[A-Za-z0-9_-]{1,32}`; services are `chat`, `search`, `embed`, `batch`; levels are `INFO`, `WARNING`, `ERROR`. Case-sensitive. Repeated IDs count as separate observations; this is not deduplication or idempotency. Input order is arrival order, not timestamp order.
- Configuration: exact integer `window_size` in 1–100 (booleans not accepted). `max_records` in 1–1000. Reject invalid configuration with `ValueError` before requesting the first row. The iterable must yield promptly; a blocked generator is outside this contract. The function will obtain one extra item to detect a limit breach, then raise `ValueError` without returning a partial report.
- Invalid individual records: classify into exactly one reason in this priority: `schema` (wrong object type/keys/field count), `event_id`, `service`, `level`. Reject without updating accepted state. Unexpected exceptions from iteration or programming errors propagate; do not report a misleading success.
- Output: a new plain dictionary of JSON-compatible fields; `seen`, `accepted`, `rejected`, `level_counts`, `top_levels` (list of two-element lists), `reject_reasons`, `recent_ids` (global last W accepted IDs), `recent_ids_by_service` (per-service last W accepted IDs), `recent_level_counts` (global window frequencies). Use encounter order for `most_common` ties. Empty input yields zero counts, empty mappings and lists. No unobserved service bucket is created.
- All accepted events contribute once to lifetime counts and once to each relevant history. Rejected events do not consume a history slot. Returned values are independent of mutable caller dictionaries because the stored values are immutable strings/tuples and output containers are new. The input iterable is caller-owned and not closed by the utility. The caller must provide a bounded decoded object stream; this does not protect against oversized upstream input allocations or malicious Python objects executing custom methods.

Example arrival sequence (W=2): r1 chat INFO, r2 search ERROR, r3 chat WARNING, r4 chat INFO, r5 invalid service. Result: seen=5, accepted=4, rejected=1; INFO=2, ERROR=1, WARNING=1; global recent IDs r3,r4; chat recent r3,r4; search recent r2; recent level counts WARNING=1, INFO=1; service rejection=1. Manually trace every transition before reading code.

### 9.3 Decomposition and data flow

```text
config → validate before iteration
rows → count seen and enforce limit → validate record
                                   ├─ invalid → reject reason count
                                   └─ valid   → whole-batch level Counter
                                              → service defaultdict(deque)
                                              → global bounded deque
end → snapshot + derive recent counts → report
```

Core function should not print, read files, call the network or mutate the input. The separate script entry point prints synthetic JSON; later a CLI can own file handling and exit codes. Keep the function small so its behavior can be tested without I/O.

### 9.4 Complete guided implementation (G01)

Save as `event_report.py` in your scratch directory. The demo runs only when the script is executed directly. For now type the implementation, explain each expression, and predict the fixture output before running.

```python
from collections import Counter, defaultdict, deque
import json
import re

FIELDS = frozenset({"event_id", "service", "level"})
SERVICES = frozenset({"chat", "search", "embed", "batch"})
LEVELS = frozenset({"INFO", "WARNING", "ERROR"})
ID_PATTERN = re.compile(r"[A-Za-z0-9_-]{1,32}")


def validate_row(row):
    """Return one rejection reason or None for an accepted record."""
    if type(row) is not dict or len(row) != 3:
        return "schema"
    if any(type(key) is not str for key in row) or row.keys() != FIELDS:
        return "schema"
    event_id = row["event_id"]
    if (type(event_id) is not str or not 1 <= len(event_id) <= 32
            or ID_PATTERN.fullmatch(event_id) is None):
        return "event_id"
    service = row["service"]
    if (type(service) is not str or len(service) > 6
            or service not in SERVICES):
        return "service"
    level = row["level"]
    if (type(level) is not str or len(level) > 7
            or level not in LEVELS):
        return "level"
    return None


def build_report(rows, window_size=3, max_records=1000):
    """Aggregate bounded, decoded synthetic records in arrival order."""
    if type(window_size) is not int or not 1 <= window_size <= 100:
        raise ValueError("window_size must be an integer from 1 to 100")
    if type(max_records) is not int or not 1 <= max_records <= 1000:
        raise ValueError("max_records must be an integer from 1 to 1000")

    level_counts = Counter()
    rejects = Counter()
    recent = deque(maxlen=window_size)
    per_service = defaultdict(lambda: deque(maxlen=window_size))
    seen = 0
    for row in rows:
        if seen == max_records:
            raise ValueError("record budget exceeded")
        seen += 1
        reason = validate_row(row)
        if reason is not None:
            rejects[reason] += 1
            continue
        event_id = row["event_id"]
        service = row["service"]
        level = row["level"]
        level_counts[level] += 1
        per_service[service].append(event_id)
        recent.append((event_id, level))

    accepted = level_counts.total()
    return {
        "seen": seen,
        "accepted": accepted,
        "rejected": rejects.total(),
        "level_counts": dict(level_counts),
        "top_levels": [list(pair) for pair in level_counts.most_common()],
        "reject_reasons": dict(rejects),
        "recent_ids": [event_id for event_id, level in recent],
        "recent_ids_by_service": {
            service: list(ids) for service, ids in per_service.items()
        },
        "recent_level_counts": dict(Counter(level for _, level in recent)),
    }


if __name__ == "__main__":
    fixture = [
        {"event_id": "r1", "service": "chat", "level": "INFO"},
        {"event_id": "r2", "service": "search", "level": "ERROR"},
        {"event_id": "r3", "service": "chat", "level": "WARNING"},
        {"event_id": "r4", "service": "chat", "level": "INFO"},
        {"event_id": "r5", "service": "unknown", "level": "INFO"},
    ]
    print(json.dumps(build_report(fixture, window_size=2), sort_keys=True))
```

Expected output:

```text
{"accepted": 4, "level_counts": {"ERROR": 1, "INFO": 2, "WARNING": 1}, "recent_ids": ["r3", "r4"], "recent_ids_by_service": {"chat": ["r3", "r4"], "search": ["r2"]}, "recent_level_counts": {"INFO": 1, "WARNING": 1}, "reject_reasons": {"service": 1}, "rejected": 1, "seen": 5, "top_levels": [["INFO", 2], ["ERROR", 1], ["WARNING", 1]]}
```

### 9.5 Walkthrough and execution trace

The first guard rejects non-dictionaries without evaluating their length because `or` short-circuits. The second guard rejects non-string keys before comparing field names. The pattern is intentionally a small ASCII allowlist with a length check before matching, not a general identifier standard. Service/level membership is checked only after type and length checks. There is no guessing, case normalization or truncation of invalid required values. `frozenset` expresses a fixed vocabulary. A generator expression supplies recent levels to Counter without creating an additional intermediate list. A factory lambda closes over the validated window size and returns a fresh deque for each service.

| Input | seen | Accepted level counts | Global recent IDs | chat group | Reject reason counts |
|---|---:|---|---|---|---|
| initial | 0 | {} | [] | absent | {} |
| r1 | 1 | INFO:1 | r1 | r1 | {} |
| r2 | 2 | INFO:1 ERROR:1 | r1,r2 | r1 | {} |
| r3 | 3 | INFO:1 ERROR:1 WARNING:1 | r2,r3 | r1,r3 | {} |
| r4 | 4 | INFO:2 ERROR:1 WARNING:1 | r3,r4 | r3,r4 | {} |
| r5 | 5 | unchanged | r3,r4 | r3,r4 | service:1 |

The final whole-batch counts describe all four accepted events; the recent counts describe exactly two. Their totals should not be confused. Search still has r2 because the per-service window is independent from the global window. The JSON sorted keys make mapping display deterministic, while lists preserve semantic ordering. No external files are opened by the function. An exception after partial processing does not return a report; it does not rewind an externally supplied iterator or undo side effects that iterator performed.

### 9.6 Tests: expected behavior, not just a successful run (G02)

Save as `test_event_report.py`. The test class provides `assertEqual` and `assertRaises`; these are normal method calls and still work in optimized Python. Execute `python -m unittest -v test_event_report` and `python -O -m unittest -v test_event_report`. The production function uses explicit checks, not assertions, for validation.

```python
import copy
import json
import unittest
from event_report import build_report


def row(event_id, service="chat", level="INFO"):
    return {"event_id": event_id, "service": service, "level": level}


class ReportTests(unittest.TestCase):
    def test_empty(self):
        self.assertEqual(build_report([]), {
            "seen": 0, "accepted": 0, "rejected": 0, "level_counts": {},
            "top_levels": [], "reject_reasons": {}, "recent_ids": [],
            "recent_ids_by_service": {}, "recent_level_counts": {},
        })

    def test_totals_and_ties(self):
        result = build_report([row("a", level="ERROR"), row("b"),
                               row("c", level="ERROR"), row("d")])
        self.assertEqual(result["level_counts"], {"ERROR": 2, "INFO": 2})
        self.assertEqual(result["top_levels"], [["ERROR", 2], ["INFO", 2]])
        self.assertEqual(result["seen"], result["accepted"] + result["rejected"])

    def test_eviction_and_independent_groups(self):
        rows = [row("a"), row("b", "search"), row("c"), row("d"), row("e", "search")]
        result = build_report(rows, window_size=2)
        self.assertEqual(result["recent_ids"], ["d", "e"])
        self.assertEqual(result["recent_ids_by_service"],
                         {"chat": ["c", "d"], "search": ["b", "e"]})
        self.assertEqual(result["recent_level_counts"], {"INFO": 2})
        self.assertEqual(result["level_counts"], {"INFO": 5})

    def test_rejects_do_not_consume_slots(self):
        result = build_report([row("a"), row("b", "bad"), row("c", level="ERROR"),
                               row("d", level="bad")], window_size=2)
        self.assertEqual(result["recent_ids"], ["a", "c"])
        self.assertEqual(result["reject_reasons"], {"service": 1, "level": 1})
        self.assertEqual((result["seen"], result["accepted"], result["rejected"]), (4, 2, 2))
        self.assertEqual(result["recent_level_counts"], {"INFO": 1, "ERROR": 1})

    def test_invalid_and_precedence(self):
        invalid = [None, {}, {**row("a"), "extra": 1},
                   {"event_id": "a", "service": "chat", 1: "INFO"},
                   row("", "bad", "bad"), row("a" * 33), row(True), row("a\n"),
                   row("বাংলা"), row("a", []), row("a", "CHAT"),
                   row("a", level=None)]
        result = build_report(invalid)
        self.assertEqual(result["reject_reasons"],
                         {"schema": 4, "event_id": 5, "service": 2, "level": 1})
        self.assertEqual(result["accepted"], 0)
        self.assertEqual(result["recent_ids_by_service"], {})

    def test_boundaries_and_repeated_id_policy(self):
        result = build_report([row("x" * 32), row("x" * 32)], window_size=1, max_records=2)
        self.assertEqual(result["accepted"], 2)
        self.assertEqual(result["recent_ids"], ["x" * 32])
        self.assertEqual(result["level_counts"], {"INFO": 2})
        self.assertEqual(build_report([row("a")], window_size=100)["recent_ids"], ["a"])

    def test_configuration_before_consumption(self):
        def source():
            raise RuntimeError("must not consume")
            yield None
        for value in (0, 101, True, 1.0, None):
            with self.subTest(window=value):
                with self.assertRaises(ValueError):
                    build_report(source(), window_size=value)
        for value in (0, 1001, False, "1"):
            with self.subTest(limit=value):
                with self.assertRaises(ValueError):
                    build_report(source(), max_records=value)

    def test_record_budget(self):
        consumed = []
        def source():
            for i in range(5):
                consumed.append(i)
                yield row(str(i))
        with self.assertRaisesRegex(ValueError, "record budget exceeded"):
            build_report(source(), max_records=2)
        self.assertEqual(consumed, [0, 1, 2])
        self.assertEqual(build_report([row("a"), row("b")], max_records=2)["seen"], 2)

    def test_unexpected_failure_propagates(self):
        def source():
            yield row("a")
            raise RuntimeError("synthetic iterator failure")
        with self.assertRaisesRegex(RuntimeError, "synthetic iterator failure"):
            build_report(source())

    def test_no_mutation_and_json_round_trip(self):
        rows = [row("a"), row("b", "search", "ERROR")]
        original = copy.deepcopy(rows)
        result = build_report(rows)
        self.assertEqual(rows, original)
        self.assertEqual(json.loads(json.dumps(result)), result)
        result["recent_ids_by_service"]["chat"].append("changed")
        self.assertEqual(build_report(rows)["recent_ids_by_service"]["chat"], ["a"])

    def test_maximum_synthetic_batch(self):
        result = build_report((row(str(i)) for i in range(1000)), window_size=100)
        self.assertEqual(result["seen"], 1000)
        self.assertEqual(result["accepted"], 1000)
        self.assertEqual(result["recent_ids"], [str(i) for i in range(900, 1000)])
        self.assertEqual(result["recent_ids_by_service"], {"chat": result["recent_ids"]})
        self.assertEqual(result["recent_level_counts"], {"INFO": 100})


if __name__ == "__main__":
    unittest.main()
```

Expected result: all 11 test methods pass in both modes. The test for configuration uses a generator that would fail if advanced; this proves validation order, not just the final exception. The budget test counts consumption including the extra item. The largest fixture is generated incrementally and does not store all 1,000 records in a list. The no-mutation test verifies value equality after processing and output detachment on a second call. This does not prove universal thread safety or immutability of arbitrary external objects.

### 9.7 Guided changes, troubleshooting and acceptance

1. Change capacity to one and manually derive the global and per-service windows. Run the demo again.
2. Add an invalid level and a malformed key set. Verify each rejection category, its priority and unchanged accepted state.
3. Replace the input list with a generator over the same fixture. Ensure the same report. Explain why consuming the generator twice would change behavior.
4. Create a second scratch copy of the implementation; deliberately change the history capacity from `window_size` to `None` in the global deque. Predict which tests fail, run them, restore and rerun. Never weaken the original test to pass a mutation.
5. Add a test for one service's history remaining unchanged when another service receives events. Independently implement a plain-dict/list oracle for small valid fixtures (not another Counter/defaultdict/deque implementation).

If a test fails, compare the first mismatching event, then the accepted totals, then the window. Confirm whether the intended history is global or per-service. If the report includes an unknown key, inspect validation before the defaultdict access. If the output has `deque(...)`, convert it at the output boundary. If the limit test consumes too many records, trace the loop order. Reproduce the smallest failing case before changing code.

**Complexity:** For admitted records with bounded fields, the loop is expected O(n). The level and reject counters have fixed small vocabularies. At most 4W IDs are retained in groups plus W global tuples; snapshot output takes O(W) with four services treated as constant. More generally for K bounded groups, retained collection state and snapshot are O(KW + W + number of count categories); input and output buffers outside the function are excluded. The input generator itself might retain its source. A record-count limit alone cannot ensure a strict byte limit or stop a blocked producer. The caller needs bounded input, timely iteration and appropriate cleanup. No exact RSS or wall-time claim is made.

**Evidence and acceptance:** Provide scripts in your scratch workspace, Python version, fixture, predicted output, actual output, normal/optimized test results, one negative case and its traceback or exception category, a test-failure transcript from the temporary mutation and restoration, plus a short explanation of complexity and loss policy. All mandatory cases must pass; one failed invariant blocks this lab. Explain each of the three collection choices without AI. Delete only scratch files you own when done. No separate permanent Labs directory or repository is required.

## 10. Independent practice — attempt without AI first

Use the same Python baseline and scratch-only environment for all four exercises. The common safety contract is: finite synthetic input, no network or paid services, no changes to real records, no more than 1,000 records per test, and no unbounded expansion or resource allocation. Explicitly reject invalid inputs before mutation. Record your input, predicted output, observed output, tests, code explanation and a revision note. Where a problem has multiple possible policies, the stated contract is the test oracle; do not silently change the contract to suit your implementation. Hints are progressive: attempt the task unaided, then read the first hint only if needed. Solutions are intentionally withheld.

### 10.1 Exercise A — count log severity and rank results

**Difficulty:** Beginner. **Purpose:** distinguish a sequence of observations from a precomputed mapping; practice Counter lookup, `total` and ranking. **Prerequisites:** §3–4 and strings, loops, explicit validation. **Tools:** `collections.Counter`, `unittest` or a small test script. **Problem:** implement a function taking a list of severity strings and returning a plain report with `counts`, `total`, and `top` as a list of two-element lists. Valid levels are exactly `INFO`, `WARNING`, `ERROR`; reject non-list input, an invalid item, more than 1,000 values or a top limit outside 0–3 (exact integer, not bool) with `ValueError`. Ties must follow encounter order. Empty input is valid.

Input `['ERROR', 'INFO', 'ERROR', 'INFO', 'WARNING']`, top limit 2 → counts `{'ERROR': 2, 'INFO': 2, 'WARNING': 1}`, total 5, top `[['ERROR', 2], ['INFO', 2]]`. Do not mutate the input. A missing level must not be added as a zero-count key.

**Approach:** specify the contract and test table, then validate, count and build a detached report. Trace the first three inputs. Hint 1: use one Counter for accepted observations. Hint 2: compare sum of counts with the original length; convert pairs to lists only at the report boundary. Do not copy G01's full report; this exercise is narrower.

| Case | Expected |
|---|---|
| Empty list, limit 0 | Empty counts/top, total 0 |
| One INFO, limit 3 | One ranked pair |
| Same count, different arrival order | Ranking tie follows encounter order |
| `True`, `None`, unknown level or lower-case level | ValueError |
| 1,001 observations | ValueError |
| Top limit `True`, -1 or 4 | ValueError |

**Verification:** use a manual dict loop as an independent oracle for five fixtures; compare exact dict keys as well as totals. Explain O(n) counting and ranking costs under fixed vocabulary. Evidence: source, test transcript, one trace and one sentence explaining why not sort the raw observations. Acceptance: all cases pass without hidden normalization, and you can add another fixture unaided. No external resources to close; remove scratch files afterward.

### 10.2 Exercise B — service membership and grouping

**Difficulty:** Beginner–intermediate. **Purpose:** understand fresh factories, deduplication versus preserving duplicates and non-mutating lookup. **Prerequisites:** §5 and C01 sets/identity. **Tools:** `defaultdict`, ordinary dict/list/set. **Problem:** accept a list of two-element tuples `(service, user_id)`; service belongs to `chat`, `search`, `embed`; ID is an exact string of 1–16 ASCII alphanumeric characters. Reject wrong shape/type/unknown service or over 1,000 records with `ValueError`. Return both `all_ids` (per-service lists preserving order and duplicates) and `unique_ids` (per-service sorted distinct ID lists). Empty input produces two empty dicts. Provide a separate query function for an absent service that returns an empty list without inserting anything; return a copy for a present service so modifying the result does not modify the report.

Input `[('chat','u1'), ('search','u2'), ('chat','u1'), ('chat','u3')]` → all IDs `{'chat':['u1','u1','u3'],'search':['u2']}`, unique IDs `{'chat':['u1','u3'],'search':['u2']}`. Keep group keys in encounter order; sorted unique IDs are a presentation policy.

**Approach:** validate each tuple; separate the two group representations; produce plain snapshots. Trace object identity for two created buckets. Hint 1: use a callable rather than one existing list. Hint 2: compare before/after key sets for a missing query, not just returned value. Hint 3: distinguish sorted set display from insertion order.

| Case | Expected |
|---|---|
| Empty input | Two empty mappings |
| Repeated pair | Duplicate in list; one value in unique list |
| Two services | Buckets independent |
| Absent lookup | Empty result, key set unchanged |
| Wrong tuple length or unhashable/wrong-type value | ValueError |
| Oversize ID or invalid vocabulary | ValueError |

**Verification:** add an aliasing test (`is` and mutation of one bucket), missing-read test, repeated-record test and output ownership test. Compare with an explicit dictionary grouping. Explain why storing every ID takes O(n) memory despite streaming. Evidence: source, expected/actual results, tests and explanation of factory call timing. Acceptance: all groups and memberships match the contract, and no read creates state. Scratch resources only; do not open real identity data.

### 10.3 Exercise C — rolling failure ratio with explicit eviction

**Difficulty:** Intermediate. **Purpose:** maintain a bounded deque and Counter invariant efficiently. **Prerequisites:** §6.4 and previous numerical lesson. **Tools:** `collections`, plain lists for oracle. **Problem:** write a function `rolling_failures(outcomes, width)` accepting a list of exact strings `ok` or `fail`, max 1,000 observations; width is exact integer 1–100. Reject invalid input/config with `ValueError`. Return one tuple `(active_count, failure_count)` per valid input prefix, using at most `width` retained observations. Use integer counts rather than rounding ratios; a caller can divide failures by active count when nonzero. Empty input returns `[]`. Do not use floating-point comparisons to test integer invariants.

Input `['ok','fail','fail','ok','ok']`, width 3 → `[(1,0),(2,1),(3,2),(3,2),(3,1)]`. At every step, the count of failures must equal the number of failures in the most recent at most three observations. Whole-stream total failure count is a separate metric. Returning all prefix reports intentionally takes O(n) output memory; working state alone can be bounded by width.

**Approach:** use a manual trace table for the first capacity overflow; decide when to remove the old item. Hint 1: inspect the old leftmost item before adding to a full deque. Hint 2: delete count keys when they become zero if your internal invariant is exact dictionary equality. Hint 3: use slices on a small input list as an independent slow reference, not as the optimized implementation.

| Case | Expected |
|---|---|
| Width 1 | Each tuple refers only to current outcome |
| Width exceeds number of records | Prefix counts, no eviction |
| Exactly full then overflow | Correct outgoing observation removed |
| All failures followed by enough successes | Failure count eventually zero |
| Empty list | Empty report |
| Invalid width or unknown outcome | ValueError |

**Verification:** enumerate all binary sequences up to length 6 and widths 1–5 (635 combinations, including the empty sequence once per width). Compare each returned prefix to a plain-list slice/count oracle. Test input nonmutation. Explain expected O(n) time, O(w) working state and O(n) output. Make a temporary mutation that appends before evicting; confirm a test fails, restore and retest. Acceptance: no silent eviction miscount, all fixtures and oracle cases pass. Evidence: code, test counts and first mismatch if any, independent dry run and mutation transcript. Limit the enumeration as specified; do not turn this into an exponential stress test.

### 10.4 Exercise D — independent container-selection review and FIFO processor

**Difficulty:** Intermediate–advanced within this topic. **Purpose:** distinguish work queues from lossy diagnostics. **Prerequisites:** §6–8, Module 06, function design. **Tools:** `deque`, `Counter`, built-in dict/list; no threads. **Problem:** model a single-owner in-memory queue with capacity 1–20 (exact int) and a separate recent-history deque of length 1–10. Accept a list of at most 100 commands, each a tuple `('submit', id)` or `('take',)`; IDs are nonempty ASCII alphanumeric strings of length ≤16. Validate commands; reject malformed commands with `ValueError`. For valid submissions, if queue full record a rejection and do not change pending work; otherwise append right. For take, pop left if present or report `empty` if absent. Keep counts of admitted, full, completed and empty operations and a bounded history of completed IDs. The same ID may occur repeatedly. Return pending IDs in FIFO order, completed history and status counts. Use explicit admission policy, never `deque(maxlen=capacity)` to hold required pending work unless overflow is prevented before any append.

For capacity 2, history length 1, input `[('submit','a'),('submit','b'),('submit','c'),('take',),('take',),('take',)]` → pending `[]`, completed history `['b']`, status counts `{'admitted':2,'full':1,'completed':2,'empty':1}`. The rejected `c` must not replace `a`. Counts should omit zero categories. `admitted - completed == len(pending)` and `sum(status_counts.values()) == len(commands)`.

**Approach:** draw two separate state boxes (pending work and recent diagnostics). Define preconditions and postconditions for each command. Hint 1: check capacity before admitting; hint 2: `popleft` removes the first admitted item; hint 3: a bounded completed-history buffer may safely discard records only under the stated diagnostics policy. No concurrency, sleeps or real tasks are necessary.

| Case | Expected |
|---|---|
| Empty input | No pending/history/counts |
| Capacity 1, submit twice | First item retained, second rejected |
| Multiple takes from empty | Empty count increments, no IndexError escapes |
| Complete more tasks than history capacity | Oldest completed history discarded only |
| Duplicate ID | Two admissions if space permits |
| Malformed command, invalid capacity/history | ValueError |

**Verification:** write a list-based reference state machine; compare reports for small command sequences, include full and empty transitions, and test every invariant. Explain why an in-memory queue cannot recover after a process crash, and why a thread-safe primitive alone is not a durable queue. Acceptance: admitted work never disappears without a take, status totals reconcile, malformed commands fail explicitly. Evidence: code, tests, trace of full/empty transitions and design explanation. No real work execution or persistent state; remove scratch artifacts.

## 11. Integrated mini-project — synthetic log-investigation summary

**Difficulty:** Intermediate. **Estimated effort:** 60–90 minutes after the guided lab. This is a lesson-level independent mini-project, not the official Module 14 project, and does not add a curriculum file or folder. It connects the file/JSONL lesson, validation and timestamp/clock distinctions to collection selection. Implement it independently; the guided lab can inform the design, but do not simply paste it with a different name.

### 11.1 Problem and architecture

An operator wants a report of severity counts, unique request IDs by service and the last N valid error IDs from a synthetic JSON Lines file. The operator needs to distinguish total valid errors from the small retained diagnostic window. Design three responsibilities: (1) a context-managed input adapter that enforces bounded raw bytes and line length, (2) a parser/validator that rejects malformed records and classifies reasons, (3) a core aggregator and plain JSON report. Separate data output from diagnostics. No real logs, credentials, network, database, deployment or cloud service is needed.

Use a `tempfile.TemporaryDirectory` context with a synthetic fixture, a path inside it, exclusive write (`'x'`), UTF-8 and explicit newline. Use a binary read adapter with bounded `readline(limit+1)` so a byte limit is enforced before UTF-8 decoding; if a line is oversized or the cumulative raw input exceeds budget, fail the whole batch (no report). Do not skip fragments of an oversized record as though they were separate lines. This reuses Module 07's framing and size limits; streaming is not a guarantee of constant memory. Keep input to 64 KiB total, 512 bytes per physical line including its newline if present, and 100 physical lines. Accept a final line without a newline. Strict UTF-8; invalid decoding is a record rejection if framing remains intact. JSON object-only records with exactly `event_id`, `service`, `level`; use the guided lab's allowed types and vocabularies. Reject JSON syntax errors, blank lines, duplicate JSON keys, nonstandard constants and schema-invalid records with a single reason. Reuse Module 07's `object_pairs_hook` and `parse_constant` techniques; define a narrow validation policy. A structurally malformed decoded record cannot create a group. Avoid deep untrusted JSON; this is a small synthetic lab, not a hardened public parser.

### 11.2 Requirements and fixture

- Use Counter for valid levels and reject reasons; use defaultdict(set) for unique IDs; use a deque bounded by N (1–10) for error IDs only.
- Produce plain JSON-compatible output: `seen`, `accepted`, `rejected`, `level_counts`, `unique_ids_by_service` (sorted ID lists), `recent_error_ids`, `reject_reasons`. Count repeated valid rows separately in levels but once per service for unique IDs. Error history retains repeated IDs if observed repeatedly. `seen` includes every physical record examined, excluding a fatal batch that returns no report.
- Use this seven-line synthetic fixture in a temporary file. Each line is terminated with LF except optionally the last.

```jsonl
{"event_id":"r1","service":"chat","level":"INFO"}
{"event_id":"r2","service":"search","level":"ERROR"}
{"event_id":"r3","service":"chat","level":"ERROR"}
{"event_id":"r3","service":"chat","level":"ERROR"}
{"event_id":"r4","service":"unknown","level":"INFO"}
not-json
{"event_id":"r5","service":"chat","level":"WARNING"}
```

For N=2 the expected report contains seen 7, accepted 5, rejected 2; INFO 1, ERROR 3, WARNING 1; unique chat IDs `[r1,r3,r5]`, search `[r2]`; recent error IDs `[r3,r3]`; one service rejection and one syntax rejection. Name the syntax reason `json` and the service reason `service`. Define other reason names and precedence before coding. This fixture tests a repeated ID, not duplicate JSON object keys.

### 11.3 Implementation plan, safety and acceptance

1. Write a one-page contract and dry-run the fixture. Define the fatal vs record-level recovery policy and choose reason codes. Never count a malformed record as accepted.
2. Build the bounded reader and parser separately from the pure aggregation logic; enforce bytes, record and length budgets and close input on success or exception. A file-level error propagates; do not pretend a partial report is a complete batch. Do not use `read()` on arbitrary files.
3. Add the three collection operations, validate before any update, and return a plain snapshot. Reconcile counters and history; verify the exact expected report. Output to stdout if desired; no output file is required.
4. Test empty file, final non-newline, invalid UTF-8 line, blank line, duplicate keys, NaN constant, invalid service, overlong line, cumulative or record-budget overflow, missing file and a synthetic exception during processing. Use tiny fixtures; never create a resource exhaustion payload. Check that a file opened in a `with` block closes after a deliberately raised exception (use a local handle reference or controlled probe). Ensure the temp directory is released on both success and failure. No file outside your sandbox is accessed.
5. Document observed behavior and compare with a manual dict/list oracle. Test the exact limits and one over each limit; if a limit is unreachable in combination with another, explain which check is active. In particular, 100 lines × 512 bytes is 51,200 bytes, below 64 KiB; the line or record cap may dominate the cumulative cap. To exercise cumulative enforcement in isolation, parameterize a smaller test-only budget (e.g. 100 bytes) rather than generating large files. Do not change a production default merely to make a test pass.

**Complexity:** expected O(B+n) work for B bytes and n bounded decoded records plus sorting the unique ID lists. Retained state grows with distinct service/ID pairs (at most the accepted record count here), plus O(N) error history, fixed vocabulary and bounded per-line decoding. JSON decoding can have additional nesting/allocator overhead; no universal memory guarantee. Retaining all unique IDs is intentional, unlike the bounded histories in G01. If a later production requirement demands bounded memory independent of stream size, choose a different unique-count strategy and document accuracy trade-offs. Do not claim this project implements durable storage, safe arbitrary data ingestion or distributed logging.

**Deliverables and acceptance:** scratch implementation, test suite, redacted fixture and report, exact command/environment, test transcript for success and failure, cleanup verification, and a short architecture/decision note explaining why Counter, defaultdict(set) and deque were each chosen. All mandatory checks pass with no partial success on fatal failures, no uncontrolled file writes, all observed records accounted for, and independently computed totals. Do not provide full solutions before attempting the project. If a prerequisite is missing, revisit 06/07 and keep this project blocked rather than bypassing safe I/O.

## 12. Debugging and common misconceptions

| Symptom | Likely mechanism | Investigation and fix |
|---|---|---|
| `Counter([('a', 1)])` contains tuple keys | Counted pair objects, not key/count mapping | Inspect `type` and first element; choose mapping construction intentionally. |
| A missing count is None | Used `.get` without default | Use subscription for Counter zero semantics or `.get(key, 0)` if explicit. |
| `len(c)` differs from total | Counts stored distinct keys including zero | Compare `.total()`, positive counts and key membership according to contract. |
| Counter equality passes despite extra zero key | Missing counts treated as zero | Compare ordinary dicts or inspect membership too. |
| Signed difference loses negative entries | Used multiset subtraction | Use `subtract` on a copy to retain signed counts. |
| `TypeError` on Counter input | Unhashable elements or incompatible count values | Inspect schema and hashability, do not stringify arbitrary objects as a silent fix. |
| Wrong top-k ties | Implicit encounter order differs from required lexical order | Define deterministic tie policy in contract and tests. |
| `TypeError` constructing defaultdict | Supplied `list()` rather than callable `list` | Inspect factory and callability. |
| New groups appear after lookup | Used subscription for absent key | Use `.get`/membership for queries; test key sets before/after. |
| Two groups change together | Shared mutable bucket returned from factory | Inspect object identity; construct a fresh value on each call. |
| Missing key still raises | Factory is None or factory failed | Read `default_factory`; trace original exception and avoid broad catch. |
| `extendleft` reverses input | Repeated left appends | Reverse a finite reversible source first if contract requires same order. |
| Recent window has wrong length | Implicit eviction followed by explicit pop | Choose one correct eviction policy; remove outgoing element before appending when maintaining extra state. |
| `IndexError` on pop | Empty deque | Handle empty behavior explicitly or allow failure per contract. |
| `IndexError` on bounded insert | Full capacity | Decide explicit admission or append policy. |
| FIFO work disappears | Used bounded deque's silent eviction for required work | Separate work admission from diagnostic history. |
| Memory increases despite maxlen | Number of buckets, input buffers, snapshots or values grow | Measure cardinality and size; profile rather than assuming bounded byte usage. |
| JSON serialization fails | Deque or set passed directly | Convert approved values to plain lists and dicts; sort sets for deterministic display. |

Debugging procedure: reproduce with the smallest sequence; write expected state after each operation; inspect `type`, `len`, `dict(...)`, `list(...)`, membership and object identity where relevant; identify first divergent state; repair only that logic; add a regression test; rerun all tests. Print safe synthetic data only. In real systems do not print entire memory structures containing user payloads or high-cardinality keys. Avoid mutating a container while iterating it unless the API explicitly supports that pattern; take a deliberate bounded snapshot or restructure the loop.

## 13. Version compatibility, trade-offs and real engineering applications

`collections` is a standard-library module; no pip install is needed. Focus on the supported teaching baseline rather than running obsolete interpreters. Deque's `maxlen` attribute is documented since 3.1, `copy` and `insert` since 3.5. Counter's `total` and rich comparison semantics (including treating missing counts as zero for equality) require 3.10+. Counter order semantics reflect dictionary insertion-order guarantees from 3.7; multiset results preserve encounter order from left then right. defaultdict's dict merge operators were added in 3.9. Use documented APIs rather than private CPython fields. Alternate Python implementations may have different internal structures, allocation patterns and performance. Do not extrapolate one benchmark from one environment to Windows, macOS, other runtimes or production workloads.

| Discipline / situation | Example | Boundary / trade-off |
|---|---|---|
| Software/backend engineering | Count API response categories; group error IDs by endpoint | Fixed category vocabulary, sanitized diagnostics; keep durable audit data elsewhere. |
| Data engineering | Count rejected rows and group rows by partition | Full groups retain data; exact high-cardinality aggregation may require database or external engine. |
| DevOps/SRE | Rolling recent errors, deployment event counts | Arrival windows are not time windows; monotonic clocks measure local duration, UTC timestamps describe events. |
| ML engineering | Count class labels and inspect dataset imbalance | Counts do not establish sampling validity, fairness or model quality. |
| MLOps | Count inference statuses per model version | Cardinality limits, reliable metrics, version dimensions and restart semantics matter. |
| Generative AI | Count token IDs in a diagnostic fixture | A word Counter is not a tokenizer or billing meter; use actual model-specific tokenization and provider usage. |
| Agent engineering | Local FIFO task prototype and last-N tool outcomes | Do not drop required tasks on overflow; authorization and idempotency are separate. |
| AI infrastructure | Categorize worker failures and retain bounded local diagnostics | Distributed scheduling, backpressure, durable queues and telemetry are separate architectural systems. |

Use straightforward built-ins when they express the contract clearly. A specialized container is valuable when it removes repeated bookkeeping or makes a required behavior obvious. Trade memory for speed only when necessary; e.g., a rolling Counter avoids re-counting every window but adds coupled state and invariants, whereas recomputing from a small deque can be simpler and less error-prone. Estimate or measure the operation mix before optimizing. Later DSA modules own formal sliding-window patterns, queue algorithms and proof techniques; later concurrency/production modules own synchronized and durable processing.

## 14. AI-assisted coding verification and independent defense

Before asking AI for assistance, implement one small counting, grouping and window variant unaided. Record where you struggled. If AI proposes code, read every import, type assumption, lookup, factory, mutation and failure path. Require the assistant to explain the behavior of missing keys, the exact point of eviction, what memory grows with cardinality and what happens on invalid input. Check claims against the Python version and actual behavior; do not treat fluent explanation as evidence.

Use this review checklist:

- Is a Counter constructed from the intended elements rather than accidental key/count tuples? Are zero/negative counts allowed? Does ranking tie policy match requirements?
- Does a default factory return a fresh mutable bucket? Can an ordinary query create a key? Are unknown services rejected before subscription?
- Is a deque used for loss-tolerant history or required work? Which end is removed on overflow? Is zero capacity explicitly handled?
- Does the algorithm process the iterable only once? Is a hidden `list(...)` or grouping step retaining the full stream? Are record count, key cardinality and payload length bounded independently?
- Are validation and exceptions explicit? Does a broad catch, assert-based validation, or silent correction turn invalid data into valid output?
- Do tests check exact key sets, output order, boundary conditions and failure cases rather than only counts or a successful return? Do they detect shared state and wrong eviction? Are tests unmodified by the proposed fix?
- Is there independent evidence for any performance claim? Are assumptions and scope stated? Are diagnostics safe?

Hold back at least two test cases before asking AI to review (one invalid schema, one capacity boundary). Run them yourself, then reproduce a repair with the assistant closed. A test that is deleted, skipped, mocked to return success or changed to match an incorrect implementation is not valid evidence. Explain why the repair changes actual behavior. A correct AI-generated solution that you cannot trace is not mastery.

## 15. Knowledge and practical assessment

Attempt the following without reading the preceding explanations. For questions asking for output, write the complete state including keys, order and exceptions. For implementation questions, write and run a small independent script. No answers are included for these independent assessment questions.

### Foundational understanding

1. Explain the difference between a mapping, sequence, multiset and queue.
2. Why is a list unsuitable as a Counter key but acceptable as a deque element?
3. What is the difference between `Counter('aba')` and `Counter(['aba'])`?
4. Compare `c['missing']`, `c.get('missing')`, membership and length for an empty Counter.
5. Explain `len(c)` versus `c.total()` when c contains a zero and a negative count.
6. Explain the difference between `Counter.update` and `dict.update`.
7. What does `most_common(0)` return? How are ties handled?
8. Explain `list` versus `list()` when supplying a default factory.
9. What happens if a defaultdict factory is None and an absent key is subscribed?
10. Define FIFO and LIFO and identify the corresponding deque operations.

### Intermediate tracing and debugging

11. Predict the result of `Counter(a=2,b=1) - Counter(a=3,c=2)`; compare with `subtract` on a copy.
12. Predict `Counter(a=1) == Counter(a=1,b=0)` on Python 3.13, then compare their ordinary dictionaries.
13. Predict the values from `elements()` for counts a=2, b=0, c=-1; explain why original order cannot generally be reconstructed.
14. Explain how `defaultdict(lambda: shared_list)` creates an aliasing defect and how to test it.
15. Trace `d.get('x')`, `d['x']`, `d.setdefault('y', [])` for `d = defaultdict(list)`. Which calls invoke the factory?
16. Trace `deque([1,2,3], maxlen=2)` followed by `appendleft(0)` and `append(4)`.
17. Predict `list(deque([3]).copy())` and explain why a shallow copy does not clone nested values.
18. Explain why `extendleft([1,2,3])` does not preserve that ordering at the left.
19. Identify the defect in a rolling-count algorithm that calls `append` before reading the item that must be evicted.
20. Explain why a Counter comparison alone can miss leaked zero keys in a rolling window.

### Engineering and implementation

21. Compare the cost of draining n elements with list.pop(0) versus deque.popleft under the stated cost model. Explain assumptions.
22. Explain why a deque with maxlen=100 is not a strict memory cap and why one bounded deque per arbitrary key is not bounded global state.
23. Design a validation rule for a service name that prevents creation of unbounded groups; distinguish rejection from defaulting.
24. Implement an independent grouping function using plain dictionaries; test its equivalence to your defaultdict version.
25. Explain how to verify that a failed record did not consume a window slot, and how to distinguish total counts from recent counts.
26. Explain why atomic append/pop operations do not establish atomicity of a Counter + deque transaction; choose an owner policy.
27. Explain why a lossy recent diagnostic buffer cannot implement a reliable work queue; propose admission behavior for a full queue.
28. Given a generated script using `Counter`, `defaultdict` and `deque`, identify the smallest mutation test for each and demonstrate that the tests detect the defects.

## 16. Mastery gate, evidence and remediation

The following is a proposed lesson-level self-assessment; the actual stage and module gates take precedence. Reading all sections or running the provided demo does not demonstrate engineering competency. Use the approved shared evidence and test-plan templates when available. Mark each activity `not started`, `in progress`, `blocked`, or `passed with observed evidence`.

| Mandatory competency | Required evidence |
|---|---|
| Choose appropriate representations | Explain three distinct information requirements and choose the appropriate container without AI. |
| Counter semantics | Correct missing/zero/negative handling, signed subtraction and tie behavior; manual oracle agreement. |
| Factory semantics | Demonstrate fresh bucket identity, `.get` nonmutation and factory exception propagation. |
| Deque semantics | Correct left/right operations, bounded eviction, zero capacity awareness and empty failures. |
| Independent coding | Exercises A–D independently implemented with passing normal/invalid/boundary tests; explain every change. |
| Guided report | All 11 supplied test methods pass in both modes; manual fixture, independent oracle, mutation detected/restored; no skipped critical checks. |
| Project integration | Mini-project expected report, fatal/recoverable behavior, explicit bounds and observed cleanup. |
| Complexity and safety | Explain cardinality, reference sharing, output memory, queue loss and concurrency limits without unsupported claims. |
| Knowledge assessment | At least 23/28 independently correct (chosen threshold), plus all critical missing-key, eviction, validation and durability questions correct. |

If any mandatory item fails, do not average it away with a high score. Isolate the gap: revisit §4 for Counter semantics, §5 for factory behavior, §6 for queue/eviction, §7–8 for complexity/safety, Module 06 for error policy or Module 07 for framing. Reproduce the smallest failure, write a regression test, fix, retest and teach back from memory. Reattempt the affected assessment after a day and after a week. If approved prerequisite or tool evidence is unavailable, mark the relevant item blocked. No learner completion is claimed until you supply evidence.

Use this record for each practical activity:

| Evidence field | Your record |
|---|---|
| Lesson / exercise ID and date | |
| Python version, implementation, OS | |
| Exact input fixture and limits | |
| Command and expected result | |
| Actual output / exception / test results | |
| Independent oracle and comparison | |
| Mutation test failure and restoration | |
| Resource cleanup / scope limitation | |
| Design decision, trade-off and explanation | |
| Status, unresolved issue and next remediation | |

## 17. Consolidation and next lesson

Counter is a mapping for frequency analysis; it does not automatically validate counts. defaultdict is a mapping with factory-controlled missing subscription; not all reads are free of side effects. deque is a sequence optimized for end operations; bounded capacity discards at the opposite end and is suitable only where that loss is permitted. A correct design chooses a representation that matches information retention, failure policy, cost and ownership requirements. These containers complement rather than replace built-in lists/dicts/sets.

After demonstrating the required competencies, continue to [03-functools-cache-and-partial.md](03-functools-cache-and-partial.md) according to the module learning plan. That lesson builds on hashable keys, callable objects, pure functions and bounded state. Do not treat a cache, queue or recent-history buffer as interchangeable abstractions.
