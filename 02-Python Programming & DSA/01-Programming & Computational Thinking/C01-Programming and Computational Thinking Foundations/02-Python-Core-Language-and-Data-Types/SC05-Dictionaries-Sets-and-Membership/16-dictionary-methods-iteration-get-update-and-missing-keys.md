# 16 — Dictionary Methods, Iteration, `get()`, `update()` and Missing Keys

**Module:** 02-Python-Core-Language-and-Data-Types  
**Subcategory:** SC05-Dictionaries-Sets-and-Membership  
**Level:** Beginner → intermediate foundation  
**Reference language:** Python 3.12; built-ins only  
**Suggested study time:** 4–6 hours, including independent practice; progress according to mastery.

## 1. Purpose and learning objectives

In File 15 you learned to store and retrieve information using meaningful keys. A real program must also process multiple entries, respond to missing information, combine records and modify collections without losing data. This lesson develops those capabilities using the methods of Python's built-in `dict` type.

Imagine a monitoring program receiving the labels `INFO`, `ERROR`, `INFO`. It must calculate how many times each label occurred. Imagine another program combining default model settings with approved overrides. Both are dictionary-processing problems, but their requirements differ: the first adds counts, while the second deliberately replaces selected values. Choosing a method is an engineering decision, not simply a syntax preference.

By the end, you should be able to:

- Explain method calls, return values, side effects, and the difference between a read and a write.
- Select `get()`, indexing, membership or `setdefault()` according to a missing-key policy.
- Distinguish an absent key from a stored zero, empty value, `False` or `None`.
- Use `keys()`, `values()` and `items()` and explain how live dictionary views differ from snapshots.
- Iterate over keys, values and key-value pairs in insertion order.
- Use `update()`, `pop()`, `popitem()`, `clear()`, `copy()` and `fromkeys()` with predictable consequences.
- Explain shallow copying, shared references, and the risks of changing keys during iteration.
- Design, trace and independently test label counting and configuration merge algorithms.
- Justify basic performance, memory and safety trade-offs without relying on AI-generated code.

### 1.1 Prerequisites and diagnostic

Review File 15, `15-dictionaries-and-lookups.md`, Module 01's input–process–output, state modelling, expressions and correctness reasoning, and Files 11–14 on lists, references, tuples and unpacking.

Before running any code, answer these questions:

1. Given `stock = {"A": 0, "B": 4}`, is `"A" in stock` true? Is `4 in stock` true?
2. What happens when you evaluate `stock["C"]`?
3. If `other = stock` and you change `other["B"]`, what does `stock` observe?
4. If `key, value = ("A", 0)`, what are the two bindings?

Diagnostic answers: yes, no; a `KeyError`; the change because both names refer to the same dictionary; `key` refers to `"A"` and `value` to `0`. If you cannot explain why, revisit File 15 and the sequence lessons before beginning.

### 1.2 How to study and run the examples

Use a local Python interpreter in a disposable learning directory. Check the interpreter with `python --version` (or `python3 --version`; on Windows, `py -3.12 --version` if that version is installed). Save one complete example at a time as `lesson16_demo.py` and run it with the matching interpreter, for example `python lesson16_demo.py`. No installations beyond Python, accounts, credentials, network requests or paid services are required.

Every Python block is standalone. Blocks marked **Expected exception** intentionally fail; run them separately so they do not interrupt other examples. Output blocks are predictions to compare with your execution, not records of your own observed output. Use the plain interpreter, not optimized mode, for exercises containing `assert`.

Study each section in this order: understand the contract → predict the result → trace the state → run → compare → modify independently. This lesson uses only a small preview of `for` and `if` to demonstrate dictionary methods. Module 03 owns detailed control flow; Module 04 owns functions; Module 05 owns broader aggregation algorithms and formal complexity analysis.

## 2. Methods and operation contracts

A method is an operation associated with an object. In `stock.get("A", 0)`, `stock` identifies the dictionary, `.get` selects its method, and the parentheses supply arguments. The method returns a value to the caller; depending on the method, it may also change the dictionary.

| Term | Meaning in this lesson |
|---|---|
| Entry | One key and its associated value |
| Lookup | Retrieving a value by key |
| Default | A fallback chosen for an absent key |
| Mutation | Changing an existing object's contents |
| Side effect | An observable change beyond the returned value |
| View | A live object exposing part of a dictionary's current contents |
| Snapshot | A separate representation of contents at a particular moment; it may still share nested objects |
| Iteration | Visiting entries one at a time |
| Collision policy | Rule for handling a key that already exists when combining records (not a hash collision) |

A method has an input contract, a return contract and a state-change contract. Do not assume that the return value is the same as the object being changed.

```python
settings = {"batch_size": 4}
result = settings.update({"batch_size": 8})
print(result)
print(settings)
```

Expected output:

```text
None
{'batch_size': 8}
```

`update()` modifies `settings`; assigning its return value to another name does not produce a new dictionary. This mirrors the in-place list methods from File 12.

### 2.1 Core method reference

The following contracts apply to ordinary built-in dictionaries, not arbitrary custom mapping classes.

| Operation | Result | Changes original dictionary? | Missing/empty behavior |
|---|---|---|---|
| `d[key]` | Stored value | No | Missing key: `KeyError` |
| `key in d` | Boolean | No | Missing key: `False` |
| `d.get(key, default)` | Stored value or fallback | No | Omitted default: `None` |
| `d.setdefault(key, default)` | Existing or newly inserted value | Only if absent | Inserts default (`None` if omitted) |
| `d.keys()` | Live key view | No | Empty view when empty |
| `d.values()` | Live value view | No | Empty view when empty |
| `d.items()` | Live pair view | No | Empty view when empty |
| `d.update(other)` | `None` | Yes, if entries change | New keys added; overlaps replaced |
| `d.pop(key, default)` | Removed value or fallback | Only if present | Without default: `KeyError` if absent |
| `d.popitem()` | Removed `(key, value)` pair | Yes on success | Empty dictionary: `KeyError` |
| `d.clear()` | `None` | Removes all entries | Safe if already empty |
| `d.copy()` | New shallow dictionary | No | Empty dictionary copied normally |
| `dict.fromkeys(keys, value)` | New dictionary | No existing dictionary changed | Empty input gives `{}`; omitted value is `None` |

Key-based methods still require a hashable key. A default handles absence, not invalid key types, damaged data, or arbitrary errors.

## 3. Missing-key behavior and `get()`

### 3.1 Required versus optional information

If a key is required by a data contract, discovering that it is absent may be an important defect. Indexing is appropriate when the key must exist and the caller has verified the requirement or intends to let the missing-key error surface.

```python
record = {"model": "demo-v1"}
print(record["batch_size"])
```

**Expected exception:** `KeyError`. The required key was not supplied. The error message includes the missing key; traceback formatting depends on the environment.

If missing information is acceptable and a meaningful fallback exists, use `get()`.

```python
record = {"model": "demo-v1", "retries": 0}
print(record.get("model"))
print(record.get("batch_size", 8))
print(record.get("retries", 3))
print(record.get("region"))
print(record)
```

Expected output:

```text
demo-v1
8
0
None
{'model': 'demo-v1', 'retries': 0}
```

Trace: `model` exists, so the stored string is returned. `batch_size` is absent, so the fallback `8` is returned but not inserted. `retries` exists with value `0`, so `0` is returned, not `3`. `region` is absent with no explicit fallback, so the result is `None`. The original record has not changed.

### 3.2 How the lookup works

Recall the conceptual hash-based lookup mechanism from File 15. The dictionary uses the key's hash and equality checks to locate a matching entry. The distinction between indexing, `get()` and `setdefault()` is what happens after the lookup succeeds or fails. The diagram describes ordinary built-in dictionary behavior, not a literal interpreter instruction sequence.

```text
          key + fallback
                 |
         locate matching key
           /             \
        found          not found
          |                |
    return stored       return fallback
        value           (do not insert)
```

With indexing, the right branch raises `KeyError` instead. With `setdefault()`, the right branch inserts the fallback and then returns it.

### 3.3 Missing is not the same as a false-looking value

In this table, `D` stands for a supplied fallback value.

| Stored state | `key in d` | `d.get(key, D)` | `d[key]` |
|---|---|---|---|
| Absent | `False` | `D` | `KeyError` |
| Present, `None` | `True` | `None` | `None` |
| Present, `0` | `True` | `0` | `0` |
| Present, `False` | `True` | `False` | `False` |
| Present, `""` | `True` | `""` | `""` |
| Present, `[]` | `True` | `[]` | `[]` |

```python
telemetry = {"latency_ms": 0, "healthy": False, "note": "", "region": None}
print(telemetry.get("latency_ms", 100))
print(telemetry.get("healthy", True))
print(repr(telemetry.get("note", "unknown")))
print(telemetry.get("region", "default"))
print("region" in telemetry, "owner" in telemetry)
```

Expected output:

```text
0
False
''
None
True False
```

`repr()` here makes the empty string visible. A stored value can be invalid according to the application contract, but it is still present. `get()` performs a lookup, not schema validation.

A common defect is writing `d.get(key) or fallback` when zero or empty text is valid. The `or` operator chooses the right operand when the left operand is false in a Boolean context; it is not a missing-key operator. The full rules are deferred to File 19 and Module 03.

```python
config = {"retries": 0}
print(config.get("retries") or 3)
print(config.get("retries", 3))
```

Expected output:

```text
3
0
```

The first expression violates a contract that permits zero retries. The second preserves the explicit setting.

### 3.4 Distinguishing absent from present `None`

Without a fallback, `get()` returns `None` for both an absent key and a present key storing `None`. If the difference matters, check membership first. In the following preview, `if` runs its indented block when the condition is true; `else` handles the other case.

```python
metadata = {"owner": None}
print(metadata.get("owner"), metadata.get("reviewer"))
for key in ["owner", "reviewer"]:
    if key in metadata:
        print(key, "present", metadata[key])
    else:
        print(key, "absent")
```

Expected output:

```text
None None
owner present None
reviewer absent
```

Here the loop assigns each key in the list to the name `key` in turn. A unique sentinel object is another strategy for distinguishing missing information in one lookup; the dedicated treatment is in File 23. Do not invent a string sentinel such as `"MISSING"` if a genuine input could contain that string.

### 3.5 Defaults are ordinary expressions, not lazy actions

Python evaluates arguments before calling the method. Consequently, an expensive or failing fallback expression can run even if the key exists. This is not a way to defer work until a missing key is discovered.

```python
settings = {"limit": 4}
print(settings.get("limit", 1 / 0))
```

**Expected exception:** `ZeroDivisionError`. The division happens before `get()` can return the existing value. If a fallback requires expensive work or an external action, use an explicit presence check and compute it only in the absent branch. Never put an unintended write or external API call in a fallback expression.

```python
settings = {"limit": 4}
print(settings.get(["limit"], 0))
```

**Expected exception:** `TypeError`, because the list is not hashable. The fallback does not make invalid key types acceptable.

## 4. `setdefault()` — lookup with optional insertion

`setdefault(key, default)` is useful when an absent key should become an entry immediately. It does not replace an existing value, even if that value is `None` or zero. If the default is omitted, it inserts `None` on absence.

```python
counts = {"INFO": 2}
print(counts.setdefault("INFO", 0))
print(counts.setdefault("ERROR", 0))
print(counts)
print(counts.setdefault("UNKNOWN"))
print(counts)
```

Expected output:

```text
2
0
{'INFO': 2, 'ERROR': 0}
None
{'INFO': 2, 'ERROR': 0, 'UNKNOWN': None}
```

| Call | Existing entry? | Return | Final state for that key |
|---|---|---|---|
| `get(k, x)` | No | `x` | Absent |
| `setdefault(k, x)` | No | `x` | Present with `x` |
| Either | Yes | Stored value | Unchanged |

### 4.1 Mutable defaults and returned references

A method returning a stored mutable object returns a reference to that object, not an independent copy. This permits a useful grouping pattern.

```python
buckets = {}
errors = buckets.setdefault("ERROR", [])
errors.append("E01")
buckets.setdefault("INFO", []).append("I01")
buckets.setdefault("ERROR", []).append("E02")
print(buckets)
```

Expected output:

```text
{'ERROR': ['E01', 'E02'], 'INFO': ['I01']}
```

```text
buckets ──► dictionary
              ERROR ─────► list ['E01', 'E02'] ◄──── errors
              INFO  ─────► list ['I01']
```

The last call for `ERROR` evaluates a new empty list argument, but the method returns the existing list. The unused fallback is not inserted. If the existing value is not a list, `.append()` could fail; the grouping contract requires list-valued entries.

Contrast this incorrect initialization:

```python
buckets = {}
buckets.get("ERROR", []).append("E01")
print(buckets)
```

Expected output:

```text
{}
```

The temporary list changes, but it was never stored in `buckets`. Use `setdefault()` or explicitly insert a new list before appending. Conversely, do not use `setdefault()` in a read-only lookup where an accidental insertion would be a defect.

### 4.2 Choosing a lookup strategy

| Requirement | Appropriate operation |
|---|---|
| Key must exist, and absence is an error | `d[key]` |
| Key is optional; return a fallback without changing state | `d.get(key, default)` |
| Need to know whether the key actually exists | `key in d` |
| Initialize an absent bucket or entry | `d.setdefault(key, default)` |
| Different handling for stored `None` and absence | Membership plus lookup; sentinel later |
| Need lazy fallback computation | Explicit conditional branch |
| Retrieve and remove an entry | `d.pop(key)` or `d.pop(key, default)` |

None of these replaces validation of value types, ranges or authorization. Multi-step checks also do not establish concurrency safety; concurrent updates belong to later engineering modules.

## 5. Dictionary views: `keys()`, `values()` and `items()`

A dictionary view exposes a particular perspective of the same dictionary. It is neither a list nor a detached copy. `keys()` exposes identifiers, `values()` exposes stored values, and `items()` exposes pairs as two-element tuples when iterated.

```python
stock = {"A": 4, "B": 0, "C": 4}
print(list(stock.keys()))
print(list(stock.values()))
print(list(stock.items()))
print(len(stock.items()))
print("B" in stock.keys())
print(4 in stock.values())
print(("B", 0) in stock.items())
print(("B", 4) in stock.items())
```

Expected output:

```text
['A', 'B', 'C']
[4, 0, 4]
[('A', 4), ('B', 0), ('C', 4)]
3
True
True
True
False
```

The `list()` conversion collects the elements into a new list so they can be inspected or accessed by index. The underlying values are not recursively copied. The three views preserve the dictionary's insertion order; duplicate values remain visible. Keys are unique; values need not be.

### 5.1 A live view versus a snapshot

```python
stock = {"A": 4, "B": 0}
key_view = stock.keys()
value_view = stock.values()
pair_view = stock.items()
snapshot = list(stock.items())
stock["A"] = 5
stock["C"] = 9
del stock["B"]
print(list(key_view))
print(list(value_view))
print(list(pair_view))
print(snapshot)
```

Expected output:

```text
['A', 'C']
[5, 9]
[('A', 5), ('C', 9)]
[('A', 4), ('B', 0)]
```

| Step | Dictionary state | What the key view exposes |
|---|---|---|
| Initial | `A:4, B:0` | A, B |
| Replace A | `A:5, B:0` | A, B |
| Insert C | `A:5, B:0, C:9` | A, B, C |
| Delete B | `A:5, C:9` | A, C |

The views remain attached to the original dictionary. They observe the current entries when traversed again. The snapshot's top-level list is independent. In this example values are immutable integers, so it also retains the old numeric values.

```text
key_view  ──┐
value_view ─┼──► original dictionary ──► current entries
pair_view ──┘
snapshot ──────► separate list of captured pairs
```

A view is not a historical record, an atomic concurrent snapshot or a deep copy. Merely holding a view does not prohibit later dictionary changes; changing the key set while an iteration is active is the problem covered in Section 7.

### 5.2 Views are not indexable sequences

```python
stock = {"A": 4}
print(stock.keys()[0])
```

**Expected exception:** `TypeError`. To index a collected sequence, use `list(stock.keys())[0]` when the dictionary is known to be nonempty. If you only need to process all keys, iterate directly without allocating a list.

Views can be iterated repeatedly, unlike a single iterator that advances through data. The detailed iterator protocol is deferred to a later lesson. Keys and items support set-like comparisons and operations, subject to hashability requirements; values views are not sets. Do not use equality between separately created values views to compare contents. Compare the dictionaries if key-value associations matter, or compare explicitly collected value lists when order matters. Set algebra belongs to Files 17–18.

### 5.3 Rebinding a dictionary name does not redirect an old view

```python
stock = {"A": 4}
view = stock.keys()
stock = {"B": 7}
print(list(view))
print(list(stock.keys()))
```

Expected output:

```text
['A']
['B']
```

The view remains connected to the old object. The name `stock` now refers to a different object. This distinction between mutation and reassignment is essential when passing mappings between components.

## 6. Iterating over a dictionary

Iteration is repeated processing of the available elements. For the following examples, understand this minimal syntax:

```text
for name in collection:
    perform one operation using name
```

Python obtains the next element, binds it to the loop target, and executes the indented body. The loop finishes when no further elements are available. Module 03 develops the full control-flow syntax, iteration tools and loop correctness.

### 6.1 Keys, values and pairs

```python
stock = {"A": 4, "B": 0, "C": 9}
for sku in stock:
    print(sku)
print("---")
for quantity in stock.values():
    print(quantity)
print("---")
for sku, quantity in stock.items():
    print(sku, quantity)
```

Expected output:

```text
A
B
C
---
4
0
9
---
A 4
B 0
C 9
```

- `for sku in stock:` and `for sku in stock.keys():` traverse keys.
- `for quantity in stock.values():` traverses values only; there is no accompanying identifier.
- `for sku, quantity in stock.items():` unpacks each pair into two names, using the tuple-unpacking knowledge from Files 13–14.

If the output needs both identifier and quantity, prefer `items()` over looping through the keys and performing a separate keyed lookup on every iteration. If the identifier is irrelevant, use `values()`. Do not unpack `for k, v in d` expecting pairs: it iterates keys and might unpack two-character string keys without raising an error, creating a silent logic bug.

```python
codes = {"AB": 10, "CD": 20}
for key, value in codes:
    print(key, value)
```

Expected output:

```text
A B
C D
```

The code succeeds syntactically but processes characters, not the integers `10` and `20`. Correct the loop header to use `.items()`.

### 6.2 Accumulating values

Suppose a warehouse needs the total number of units across three products. The inputs are nonnegative integer quantities, and each product contributes exactly once. Begin with zero and add each value.

```python
stock = {"A": 4, "B": 0, "C": 9}
total = 0
for quantity in stock.values():
    total = total + quantity
print(total)
```

Expected output:

```text
13
```

| Iteration | Quantity | Total before | Total after |
|---:|---:|---:|---:|
| 0 | — | 0 | 0 |
| 1 | 4 | 0 | 4 |
| 2 | 0 | 4 | 4 |
| 3 | 9 | 4 | 13 |

The invariant is that after processing any number of entries, `total` equals the sum of those processed quantities. It holds before the first iteration (zero entries, total zero), remains true after each addition, and gives the required total when the loop ends. For an empty dictionary the loop body does not run and the result stays zero. This is the same accumulator pattern you will revisit in Module 05.

### 6.3 Insertion order is not sorting

```python
stock = {"B": 2, "A": 5}
stock["B"] = 9
stock["C"] = 1
print(list(stock))
print(list(reversed(stock)))
del stock["B"]
stock["B"] = 9
print(list(stock))
```

Expected output:

```text
['B', 'A', 'C']
['C', 'A', 'B']
['A', 'C', 'B']
```

Replacing an existing entry does not move it; deleting and reinserting a key places it at the end. Insertion order is a Python language guarantee from 3.7, and reverse iteration of dictionaries and views is available from 3.8. It does not establish alphabetical order or priority. If a business requirement needs a sorted report, use explicit sorting (studied later), not incidental insertion history.

## 7. Mutating a dictionary during iteration

While you can mutate a dictionary, adding or deleting keys during an active traversal of that dictionary or one of its views is unsafe. The iterator may raise a `RuntimeError` or may fail to visit all entries. Even replacing one key with another while keeping the same length is not safe. Do not rely on a particular exception or a length check as your protection.

```python
stock = {"A": 0, "B": 5}
for sku in stock:
    if stock[sku] == 0:
        del stock[sku]
```

**Expected exception on CPython:** `RuntimeError` for this size-changing example. The deletion can already have taken effect before the exception. The language documentation does not promise this specific failure for every key-set mutation pattern.

### 7.1 Safe strategy A — iterate over a snapshot of keys

```python
stock = {"A": 0, "B": 5, "C": 0}
for sku in list(stock):
    if stock[sku] == 0:
        del stock[sku]
print(stock)
```

Expected output:

```text
{'B': 5}
```

`list(stock)` creates a new list of keys before the loop. The loop visits that separate list; deleting an entry from `stock` does not alter the list. This specific algorithm deletes only the current key and assumes no other code changes `stock` concurrently. If the body can delete future keys or another component can change the dictionary, a subsequent `stock[sku]` may still fail. A snapshot of keys is not a concurrency lock.

### 7.2 Safe strategy B — build a new dictionary

```python
stock = {"A": 0, "B": 5, "C": 0}
remaining = {}
for sku, quantity in stock.items():
    if quantity != 0:
        remaining[sku] = quantity
print(stock)
print(remaining)
```

Expected output:

```text
{'A': 0, 'B': 5, 'C': 0}
{'B': 5}
```

This solution preserves the input mapping and makes the output explicit. It is often easier to test, review and reason about. It does not deep-copy mutable values. If downstream code requires independent nested records, choose a suitable explicit copying strategy.

### 7.3 Safe strategy C — replace values without changing keys

```python
stock = {"A": 1, "B": 2}
for sku, quantity in stock.items():
    stock[sku] = quantity + 1
print(stock)
```

Expected output:

```text
{'A': 2, 'B': 3}
```

In this ordinary single-threaded example, no key is inserted or deleted. The key set remains stable, so replacing existing values is valid. It is still a state change: aliases observe the new values, and downstream computation must not depend on unintended old/new mixtures. Avoid callbacks or other operations that could change the key set behind the loop's back.

| Strategy | Original mapping | Extra storage | Suitable when |
|---|---|---|---|
| Direct replacement of existing values | Mutated | Typically constant auxiliary space | Stable keys; intentional in-place change |
| Snapshot keys then delete | Mutated | Linear in number of keys | Intentional removal from original |
| Build a new mapping | Preserved at top level | Linear in retained entries | Need original for comparison or rollback |

## 8. `update()` — merging and overwriting entries

`update()` applies incoming key-value associations to an existing dictionary. For a new key, it inserts the entry; for an existing key, it replaces the value. It does not add numeric values, concatenate lists, recursively merge nested mappings, or validate that the override is allowed.

### 8.1 Mapping input, pair input and keyword input

```python
config = {"batch_size": 4, "retries": 2}
config.update({"batch_size": 8, "region": "local"})
print(config)
config.update([("retries", 0), ("timeout_s", 30)])
print(config)
config.update(timeout_s=20, mode="test")
print(config)
```

Expected output:

```text
{'batch_size': 8, 'retries': 2, 'region': 'local'}
{'batch_size': 8, 'retries': 0, 'region': 'local', 'timeout_s': 30}
{'batch_size': 8, 'retries': 0, 'region': 'local', 'timeout_s': 20, 'mode': 'test'}
```

A call can accept at most one positional update source, and optional keyword arguments. The source can be a mapping or an iterable of two-element pairs; keywords are applied afterward. Keyword syntax is convenient for simple named fields, but cannot express arbitrary key types directly.

```python
config = {"limit": 4}
config.update([("limit", 8), ("limit", 12)], limit=16)
print(config)
```

Expected output:

```text
{'limit': 16}
```

The successive values are 4 → 8 → 12 → 16. The last supplied value wins. The key's original insertion position is preserved.

### 8.2 `update()` does not return a merged dictionary

```python
base = {"timeout_s": 30}
alias = base
base = base.update({"timeout_s": 10})
print(base)
print(alias)
```

Expected output:

```text
None
{'timeout_s': 10}
```

First the method mutates the object. Then assignment binds `base` to its return value (`None`). The old dictionary is still reachable through `alias`. To retain the mapping name, call `base.update(...)` as a statement rather than assigning its result.

### 8.3 Collision policies are business rules

Two mappings may contain the same key but different values. The application must decide which behavior is correct before implementation.

| Policy | Example | Implementation direction |
|---|---|---|
| Incoming wins | Approved configuration override | `update()` |
| Existing wins | Retain established default per key | `setdefault()` per incoming pair |
| Reject overlap | Registry identifiers must be unique | Check for overlaps before applying |
| Combine values | Count events across two batches | Add counts explicitly |
| Domain-specific resolution | Choose approved configuration source | Validate rules before mutation |

```python
first = {"ERROR": 2, "INFO": 3}
second = {"ERROR": 4}
first.update(second)
print(first)
```

Expected output:

```text
{'ERROR': 4, 'INFO': 3}
```

If the requirement is total errors across disjoint batches, the correct result for `ERROR` is `2 + 4 = 6`, not `4`. Replacing and aggregating are different operations.

### 8.4 Nested dictionaries are replaced, not merged recursively

```python
base = {"limits": {"batch": 4, "timeout": 30}, "mode": "test"}
base.update({"limits": {"batch": 8}})
print(base)
```

Expected output:

```text
{'limits': {'batch': 8}, 'mode': 'test'}
```

The incoming `limits` value replaces the entire previous value. `timeout` disappears from the new nested mapping. If only `batch` should change, target the nested dictionary explicitly (after verifying its existence and type), or design a documented merge policy. Recursive merge is not introduced here.

### 8.5 Malformed update input can leave partial changes

A sequence of pairs must contain exactly two elements in each pair. `update()` is not a transaction; do not rely on failure to undo earlier writes.

```python
config = {"mode": "test"}
config.update([("limit", 8), ("broken",)])
```

**Expected exception:** `ValueError` because the second pair has only one element. CPython applies the earlier valid pair before raising in this example. The failed update is not a safe validation mechanism. A reliable workflow validates all incoming records against the contract before applying them to important state, and can construct a separate candidate mapping first. Exception handling and transaction design are later subjects.

### 8.6 Shallow copies and non-mutating merge options

```python
base = {"batch_size": 4, "retries": 2}
overrides = {"retries": 0}
effective = base.copy()
effective.update(overrides)
print(base)
print(effective)
```

Expected output:

```text
{'batch_size': 4, 'retries': 2}
{'batch_size': 4, 'retries': 0}
```

The outer dictionaries are distinct. In Python 3.9+, `base | overrides` constructs a new dictionary with right-hand values winning, while `base |= overrides` modifies `base` for ordinary built-in dictionaries. `|` requires two dictionary operands for the ordinary built-in operation; `|=` accepts a mapping or iterable of pairs. These operators are a concise alternative, not a different collision policy. Use the explicit copy-and-update pattern until the contract is clear.

```python
base = {"batch_size": 4}
overrides = {"batch_size": 8, "retries": 0}
merged = base | overrides
print(base, merged)
base |= overrides
print(base)
```

Expected output:

```text
{'batch_size': 4} {'batch_size': 8, 'retries': 0}
{'batch_size': 8, 'retries': 0}
```

Shallow copies share nested objects:

```python
base = {"limits": {"batch": 4}}
effective = base.copy()
effective["limits"]["batch"] = 8
print(base)
print(effective)
```

Expected output:

```text
{'limits': {'batch': 8}}
{'limits': {'batch': 8}}
```

```text
base      ──► outer dictionary A ── limits ──┐
                                             ├──► shared nested dictionary
 effective ─► outer dictionary B ── limits ──┘
```

For this known two-level structure, explicitly copy the inner mapping too if you intend to modify it independently: `effective["limits"] = base["limits"].copy()` before changing the inner value. Deep-copy techniques from File 12 can also be relevant when the object graph and ownership requirements justify them. Copying every nested object is not automatically the best choice.

## 9. Removal, reset and initialization methods

### 9.1 `pop()` — retrieve and remove

`pop(key)` differs from `del d[key]` because it returns the removed value. With an explicit fallback, absence is accepted without changing the mapping. An omitted fallback is not the same as `None`.

```python
pending = {"job1": "ready", "job2": None}
print(pending.pop("job1"))
print(pending.pop("job2", "missing"))
print(pending.pop("job3", "missing"))
print(pending.pop("job4", None))
print(pending)
```

Expected output:

```text
ready
None
missing
None
{}
```

```python
pending = {}
pending.pop("job1")
```

**Expected exception:** `KeyError`. Use `pop()` only if removal is an intended state transition. Removing a task from an in-memory mapping is not a durable acknowledgement or proof that a real job was successfully processed.

### 9.2 `popitem()` — remove the most recently inserted remaining entry

```python
pending = {"A": 1, "B": 2}
pending["A"] = 9
print(pending.popitem())
print(pending.popitem())
print(pending)
```

Expected output:

```text
('B', 2)
('A', 9)
{}
```

Since Python 3.7, `popitem()` follows last-in, first-out (LIFO) insertion order. Updating `A` did not make it the most recent insertion. It takes no key argument and is not a random selection or a FIFO queue.

```python
pending = {}
pending.popitem()
```

**Expected exception:** `KeyError`.

### 9.3 `clear()` — empty the existing dictionary

```python
cache = {"v1": "ready"}
alias = cache
view = cache.keys()
print(cache.clear())
print(alias, list(view))
cache.clear()
print(cache)
```

Expected output:

```text
None
{} []
{}
```

Unlike `cache = {}`, `clear()` empties the object that aliases and views already refer to. Calling it twice on an empty dictionary is safe. This method destroys the entries in that mapping; it is not secure deletion of every copy of data or a command to purge a real production cache.

### 9.4 `fromkeys()` — initialize keys with a common value

```python
counts = dict.fromkeys(["INFO", "ERROR", "INFO"], 0)
empty = dict.fromkeys([])
print(counts)
print(empty)
print(dict.fromkeys(["owner"]))
```

Expected output:

```text
{'INFO': 0, 'ERROR': 0}
{}
{'owner': None}
```

`dict.fromkeys(iterable, value)` creates a new dictionary. Each distinct key receives a reference to the same supplied object. It is convenient with immutable initial values like zero. It does not produce a separate copy of a mutable initial value for each key.

```python
buckets = dict.fromkeys(["INFO", "ERROR"], [])
buckets["INFO"].append("I01")
print(buckets)
```

Expected output:

```text
{'INFO': ['I01'], 'ERROR': ['I01']}
```

Both keys reference the same list, which is incorrect if the groups should be independent.

```python
buckets = {}
for label in ["INFO", "ERROR"]:
    buckets[label] = []
buckets["INFO"].append("I01")
print(buckets)
```

Expected output:

```text
{'INFO': ['I01'], 'ERROR': []}
```

Each loop iteration evaluates `[]` separately, creating an independent list. Dictionary comprehensions offer another concise approach but are deferred to Module 05.

## 10. Guided practical exercise — Count event labels

**Difficulty:** Beginner → intermediate. **Objective:** Translate a frequency-counting requirement into a deterministic dictionary algorithm. **Prerequisites:** File 15, `get()`, assignment, basic loop preview, and integer addition. **Scope:** In-memory synthetic data; no files, production logs or external services.

### 10.1 Requirements and data contract

A local monitoring simulation produces a finite list of already validated labels. Each occurrence contributes one count. The input may be empty. Labels are nonempty, case-sensitive strings from the vocabulary `INFO`, `WARN`, `ERROR`; the caller is responsible for satisfying this precondition. The output is a new dictionary from observed label to positive integer count. Do not add labels that never occurred; retain first-appearance order. Preserve the input list.

Example input: `["INFO", "ERROR", "INFO", "WARN", "ERROR"]`. Expected output: `{"INFO": 2, "ERROR": 2, "WARN": 1}`. The sum is five, matching the number of observations.

An invalid label is outside the core algorithm's precondition; the independent extension will explicitly reject invalid input before aggregation. Do not claim the guided algorithm validates arbitrary objects.

### 10.2 Problem decomposition and algorithm

1. Initialize an empty dictionary.
2. Visit each label exactly once.
3. Retrieve the existing count, using zero only for an absent label.
4. Add one and store the new count at the same key.
5. Return the final mapping conceptually (in this script, print it).

Pseudocode:

```text
counts ← empty mapping
FOR EACH label IN validated labels
    previous ← lookup label in counts, fallback 0
    counts[label] ← previous + 1
END FOR
OUTPUT counts
```

Control-flow diagram:

```text
  Start → counts = {}
              |
      More input labels? ── no ──► Output counts → End
              |
             yes
              ↓
       Read next label
              ↓
     Look up count (default 0)
              ↓
     Store count + 1
              |
              └─────────────► More input labels?
```

Trace the exact input before executing:

| Step | Label | Previous count | New count | Dictionary state |
|---:|---|---:|---:|---|
| 0 | — | — | — | `{}` |
| 1 | INFO | 0 | 1 | `INFO:1` |
| 2 | ERROR | 0 | 1 | `INFO:1, ERROR:1` |
| 3 | INFO | 1 | 2 | `INFO:2, ERROR:1` |
| 4 | WARN | 0 | 1 | `INFO:2, ERROR:1, WARN:1` |
| 5 | ERROR | 1 | 2 | `INFO:2, ERROR:2, WARN:1` |

### 10.3 Guided implementation

```python
labels = ["INFO", "ERROR", "INFO", "WARN", "ERROR"]
original = labels.copy()
counts = {}
for label in labels:
    counts[label] = counts.get(label, 0) + 1
print(counts)
assert counts == {"INFO": 2, "ERROR": 2, "WARN": 1}
assert list(counts) == ["INFO", "ERROR", "WARN"]
assert sum(counts.values()) == len(labels)
assert labels == original
```

Expected output:

```text
{'INFO': 2, 'ERROR': 2, 'WARN': 1}
```

The right-hand side `counts.get(label, 0) + 1` is evaluated before assigning the result to `counts[label]`. The method itself does not insert the missing key; the assignment does. The loop is over `labels`, not `counts`, so inserting into `counts` does not change the input collection being traversed. The input copy supports a preservation check; it is appropriate here because labels are immutable strings.

`sum()` adds the counts and `len()` measures the input size. `assert` checks an expected condition and raises `AssertionError` when false in normal execution. Assertions are useful in local tests, but they may be disabled in optimized Python and must not be the only protection for untrusted input. These built-ins and full test design receive more detailed treatment in later lessons.

### 10.4 Correctness reasoning

Precondition: finite list of validated labels. Invariant: after processing the first `i` labels, the mapping contains precisely the labels encountered in that prefix, each associated with its frequency in that prefix. Initially `i = 0` and the mapping is empty. Each iteration changes only the count for the next label, incrementing an existing count or initializing it to one. When all labels have been processed, the invariant gives the required full frequency map. Termination follows because the finite input list is not extended during traversal. The order check is separate from dictionary equality because equality does not depend on insertion order.

### 10.5 Verification and failure drills

For each case, replace the `labels` input and independently derive the expected dictionary, key order and total **before** running. Update the expected assertions to match the new test contract; retain the general preservation and conservation checks. Restore the original case afterward.

| Input | Expected mapping | Purpose |
|---|---|---|
| `[]` | `{}` | Empty boundary |
| `["WARN"]` | `{"WARN": 1}` | Single observation |
| `["ERROR", "ERROR", "ERROR"]` | `{"ERROR": 3}` | Repeated key |
| `["WARN", "INFO", "ERROR"]` | `{"WARN": 1, "INFO": 1, "ERROR": 1}` | Distinct keys/order |
| `["INFO", "DEBUG"]` | Reject in validation extension; core precondition violated | Invalid vocabulary |
| `["INFO", []]` | Reject in validation extension; raw lookup would fail | Invalid type |

Inject a defect by replacing `+ 1` with `+ 2` in the guided program. Predict which checks fail and why. Run, observe the first failure, inspect the trace, then restore `+ 1`. Rerun all cases without weakening tests. A total alone is insufficient: counts can be assigned to the wrong labels while still summing to the correct number.

### 10.6 Independent variation and acceptance

Without copying the worked implementation, change the problem to count approved synthetic model outcomes `PASS`, `FAIL`, `SKIP`. Add a pre-validation pass that identifies the first invalid label and refuses to publish a count mapping when invalid input exists. You may use simple `if` and `for` previews: set a Boolean validity flag, inspect each element, record the first invalid label only while that flag is still true, and perform aggregation only if the complete input satisfies the contract. Use `type(value) is str` if the input contract specifically requires ordinary strings; detailed type checks and identity are taught later. Do not silently convert invalid values into labels. For an empty input, publish an empty count mapping.

Hints, in order: (1) separate checking from counting; (2) check string type before membership in the allowed list; (3) reuse the count invariant with the new label vocabulary. Choose at least one extra test of your own. The task is accepted when the output matches independently prepared expectations, the input is preserved, invalid input produces an explicit diagnostic and no result mapping, and you can explain the algorithm without AI. Submit the script, predictions, observed outputs, test table and defect/recovery evidence.

## 11. Guided practical exercise — Merge configuration with approved overrides

**Difficulty:** Intermediate foundation. **Objective:** Distinguish controlled replacement from aggregation and preserve the defaults. **Prerequisites:** Section 8 and Module 01 requirements analysis. No external configuration files or credentials are used.

### 11.1 Requirements

A synthetic local inference simulation has default settings `batch_size=4`, `retries=2`, `timeout_s=30`. Its override mapping has `batch_size=8`, `retries=0`. Only those two override fields are allowed; `timeout_s` is locked. The inputs are plain dictionaries with string keys and ordinary integer values. Allowed ranges for this exercise are batch size 1–32 inclusive and retries 0–5 inclusive. These are invented laboratory constraints, not recommendations for real systems. The output must preserve defaults and contain approved replacement values. On invalid input, produce a rejection message, not an effective configuration. No secrets or real endpoints are accepted.

Separate responsibilities: (a) validate the override input, (b) create a candidate by copying defaults, (c) apply replacements, (d) verify and publish. Validation and merging are separate because `update()` cannot enforce domain rules. The default dictionary itself is a trusted fixed fixture for this exercise.

### 11.2 Pseudocode and predictions

```text
valid ← true
FOR EACH (key, value) IN overrides
    IF key not allowed OR value not a plain integer
        valid ← false
    ELSE IF value outside the allowed range for this key
        valid ← false
END FOR
IF valid
    effective ← shallow copy of defaults
    apply all overrides to effective
    OUTPUT effective
ELSE
    OUTPUT rejection; do not construct effective
END IF
```

Predicted successful result: `{"batch_size": 8, "retries": 0, "timeout_s": 30}`. The zero is an intentional override and must not be replaced by the default.

### 11.3 Guided implementation

This section previews `if`, `elif`, `else`, `and`/`or` and comparisons solely to express the method's preconditions. `elif` means evaluate the next condition only if preceding ones did not match. `or` joins alternative invalid conditions. The type check is performed first so comparisons never run against unsupported types. Detailed syntax and short-circuit reasoning belong to Module 03.

```python
defaults = {"batch_size": 4, "retries": 2, "timeout_s": 30}
overrides = {"batch_size": 8, "retries": 0}
valid = True
for key, value in overrides.items():
    if type(value) is not int:
        valid = False
    elif key == "batch_size":
        if value < 1 or value > 32:
            valid = False
    elif key == "retries":
        if value < 0 or value > 5:
            valid = False
    else:
        valid = False
if valid:
    effective = defaults.copy()
    effective.update(overrides)
    print(effective)
else:
    print("Rejected overrides")
assert defaults == {"batch_size": 4, "retries": 2, "timeout_s": 30}
```

Expected output:

```text
{'batch_size': 8, 'retries': 0, 'timeout_s': 30}
```

The identity check against `int` deliberately rejects Boolean values (`True` and `False`), which Python otherwise treats as integers in some contexts. It also rejects integer subclasses by design; ordinary integers are the stated contract. The candidate is not created until validation has finished; an earlier valid pair does not erase a later failure, and a later valid pair does not reset `valid` after an earlier invalid pair. The shallow copy suffices here because the input values are immutable integers. This script is a teaching model, not a production configuration validator.

### 11.4 Acceptance test matrix

Run each case from a fresh script state. Check exact output or the rejection message and unchanged defaults. For successful cases, compare the candidate dictionary to the expected values, not merely the printed text.

| Override input | Expected result |
|---|---|
| `{}` | Original default values in a new mapping |
| `{"batch_size": 8, "retries": 0}` | batch 8, retries 0, timeout 30 |
| `{"batch_size": 1, "retries": 5}` | batch 1, retries 5, timeout 30 |
| `{"batch_size": 32}` | batch 32, retries 2, timeout 30 |
| `{"batch_size": 0}` | Rejected overrides |
| `{"batch_size": 33}` | Rejected overrides |
| `{"retries": -1}` or `{"retries": 6}` | Rejected overrides |
| `{"timeout_s": 10}` | Rejected overrides (locked) |
| `{"retries": False}` | Rejected overrides (type) |
| `{"retries": "2"}` or `{"retries": None}` | Rejected overrides (type) |
| `{"batch_size": 8, "timeout_s": 10}` | Reject entire override mapping |
| `{"timeout_s": 10, "batch_size": 8}` | Reject entire override mapping |

Independently add assertions for the successful candidate and an explicit check that the input overrides remain unchanged. For a rejected case verify that no effective mapping is created in the fresh execution namespace. For a deliberate fault, remove the unknown-key rejection branch, predict the test that now fails, and restore it. The evidence must demonstrate that a passing happy path does not authorize every override.

Independent variation: add an approved field `workers`, with default 1 and permitted integer range 1–4. Keep timeout locked. Design the expected outcomes first, including bounds, invalid types, mixed valid and invalid overrides, and empty input. Implement without AI and explain which responsibilities changed. Do not modify the original example's contract without noting the changed requirement.

## 12. Independent coding exercises

These are new exercises, not completed implementations. Apply the same local execution rules and IPO → prediction → algorithm → code → test workflow. No external dependencies, private records or automated external actions. Limit test inputs to 100 entries of simple synthetic data. Produce one script and one evidence table per task. Preserve required checks; use graduated hints only if needed. You may ask for a conceptual hint after your first manual attempt, but do not obtain a complete solution before independently implementing and debugging it.

### Exercise A — Predict view and snapshot behavior (easy)

**Purpose:** distinguish mutation, rebinding, live views and snapshots. **Prerequisite:** Sections 5 and 7. Start with this trace prompt; write your predictions before running.

```python
scores = {"M1": 3, "M2": 0}
view = scores.items()
snapshot = list(view)
scores["M1"] = 4
scores["M3"] = 2
scores.pop("M2")
print(list(view))
print(snapshot)
scores = {"M4": 1}
print(list(view))
print(list(scores))
```

**Task:** Record all four output lines independently, draw references before and after rebinding, then repeat with an initially empty dictionary (adapt the removal to `pop("M2", None)` and record why). Add a nested-list value as a separate case and mutate it; explain why a shallow snapshot does not protect nested state. Intentionally attempt to index a view; record the exception and correct it using a collected list where appropriate. **Hints:** track the dictionary object, not just its variable name; a list of pairs stores references. **Acceptance:** all predictions match or mismatches are explained; original trace plus variation and failure evidence are recorded. Extra storage for a list of pairs grows with the number of entries.

### Exercise B — Remove unavailable catalog records (easy → intermediate)

**Purpose:** choose safe deletion and compare in-place versus new-mapping behavior. **Prerequisite:** Sections 6–7 and 9. **Input:** `{"p1": 0, "p2": 4, "p3": 0, "p4": 7}`. Each SKU is a nonempty string; each quantity is an ordinary nonnegative integer; caller provides validated data. **Output:** `{"p2": 4, "p4": 7}` with original relative order. Implement one version that removes zero-quantity keys from the original using a stable key snapshot, then independently implement a version that builds a new dictionary and preserves its input. Record alias observations for both. **Test cases:** empty mapping → empty; all zero → empty; all positive → unchanged content; mixed input above; negative or non-integer quantity → outside the contract, document that limitation (or add an explicit validation pass as an extension). **Hints:** do not alter the key set of the object actively traversed; store only retained records in the non-mutating version. **Acceptance:** output and order match predictions, alias behavior matches the chosen contract, no live key-set mutation, and the learner can compare O(n) snapshot space versus O(r) retained-entry storage.

### Exercise C — Aggregate two monitoring windows (intermediate)

**Purpose:** implement additive conflict resolution rather than last-write-wins. **Prerequisite:** Section 10. **Input:** two finite mappings of case-sensitive labels to positive integer counts, already validated; windows are assumed disjoint in time and observations. **Example:** `{"INFO": 3, "ERROR": 1}` and `{"ERROR": 2, "WARN": 4}`. **Output:** new mapping `{"INFO": 3, "ERROR": 3, "WARN": 4}` with first mapping's order followed by newly encountered keys from the second. Both inputs must remain unchanged. **Tests:** two empty maps → empty; one empty map → other contents in a distinct outer dictionary; fully overlapping keys → added values; disjoint keys → union of entries with unchanged counts; a negative count or string count is outside the stated precondition and must not be claimed valid. Add explicit prevalidation as a stretch task. **Hints:** copy before mutation; retrieve an existing count with a zero fallback; add incoming count; total conservation does not prove correct per-key distribution. **Acceptance:** per-key equality, order, total conservation, input preservation, and a test showing that `update()` alone fails the overlap case. Derive expected outputs by hand before coding. Explain average O(n + m) time for ordinary bounded keys and counts, and output storage proportional to distinct labels.

### Exercise D — Model registry with collision rejection (intermediate)

**Purpose:** design a collision policy and prevent partial changes. **Prerequisite:** Sections 3, 7–8 and 11. A toy model registry has `{"demo-v1": "ready"}`. Proposed registrations are a list of two-element `(version, status)` tuples. Only nonempty string versions and statuses `ready` or `testing` are permitted. Assume tuples of length two as the structural input precondition. **Requirements:** reject any existing version, duplicate version inside the proposal, or invalid version/status; if any rejection occurs, preserve the original registry completely and publish an explicit rejection message instead of a new registry. On success, produce a separate mapping containing original and new entries in order. Input: `[("demo-v2", "testing")]` → `{"demo-v1": "ready", "demo-v2": "testing"}`. Tests: empty list → new copy; collision with `demo-v1` → reject; two identical new version identifiers → reject even if statuses agree; one valid followed by invalid → reject; invalid status or empty version → reject; multiple unique valid entries → success. **Hints:** use a separate candidate or seen-key mapping; membership answers presence, not truthiness; do not publish partial work. **Acceptance:** independent pseudocode, test expectations, implementation, normal and negative results, and explanation of why raw `update()` cannot enforce uniqueness. No real model registry is contacted. Explain the extra storage needed for the candidate.

## 13. Performance, memory and engineering trade-offs

### 13.1 Operation costs

Use `n` for existing entries, `m` for incoming update pairs, and `u` for distinct observed labels in a counting problem. Complexity notation describes growth with input size rather than elapsed milliseconds. Assume ordinary bounded-size keys, inexpensive hashing/equality and modest numeric values; the table describes typical CPython behavior, not a Python-language complexity guarantee.

| Operation | Typical time | Extra storage or effect |
|---|---|---|
| Indexing, `get()`, key membership | O(1) average | No new dictionary |
| `setdefault()`, `pop()`, assignment | O(1) average/amortized under ordinary conditions | May change number of entries |
| Construct a view | O(1) | Small view object; no list of all entries |
| Iterate all entries | O(n) for an ordinary compact dictionary | Typically O(1) auxiliary loop storage |
| Value membership | O(n) worst case over values | No snapshot required |
| `list(d)` or `list(d.items())` | O(n) | O(n) references or pair objects |
| Shallow `copy()` | O(n) | O(n) outer entries; shares nested objects |
| `update()` with m ordinary pairs | O(m) average/amortized | May add up to m entries; resizing can cost more |
| Copy then merge | O(n + m) average | New outer mapping |
| Count N labels | O(N) average | O(u) output mapping |

Hash collisions, expensive key comparisons, variable-length string hashing, arbitrary-size integer arithmetic, resizing and implementation details can alter actual costs. A single keyed lookup can degrade to linear time in adverse hash-table cases. Dictionaries with extensive deletion history can retain larger internal storage; do not infer exact iteration cost or memory from the current number of live entries alone. These are conceptual estimates, not measured performance or promises for every interpreter. Counting consumes O(u) mapping storage excluding input, not O(1) merely because each lookup is usually constant time. The guided script also copies the input for a test, which costs O(N) extra references; that is verification overhead rather than a necessary part of counting.

### 13.2 Worked scaling example

For 10,000 synthetic labels distributed among three categories, a frequency algorithm visits 10,000 input elements. It performs one lookup, addition and assignment per label, ignoring printing and test overhead. It stores only three count entries if all three occur. If every input label is distinct (a different vocabulary), the same algorithm still visits 10,000 input elements but stores 10,000 entries. Time grows approximately with input length under the assumptions; output memory depends on distinct labels. It does not follow that either case takes a specific number of seconds or bytes.

### 13.3 Design choices

- Prefer live views for read-only traversal when a separate collection is unnecessary. Choose a snapshot when the traversal must remain stable despite intentional key deletion.
- Prefer explicit missing-key policy over a fallback that hides required data. Read-only methods are not automatically safe if the returned object is mutable and shared.
- Prefer a candidate mapping plus validation when original state must survive rejected changes. A shallow copy is adequate only for a suitable ownership contract.
- Keep ingestion, validation, aggregation/merge and reporting logically separate. In these scripts the responsibilities are sequential blocks; reusable functions and interfaces come in Module 04.
- For real concurrent or persistent systems, simple dictionary methods alone do not supply transactions, locks, durable storage, distributed consistency, or safe multi-step read-modify-write operations.

## 14. Systematic debugging and common misconceptions

| Symptom | Likely cause | Diagnostic or correction |
|---|---|---|
| `KeyError` | Required key absent, or `pop()` without fallback | Inspect key representation and membership; confirm intended policy |
| `TypeError: unhashable type` | List or other unhashable key | Inspect the key type; choose a valid representation under the contract |
| Dictionary becomes `None` | Assigned result of `update()` or `clear()` | Separate the mutation call from assignment |
| Optional zero replaced | Used truthiness instead of absence | Compare `get(key, fallback)` and membership |
| Missing lookup adds unexpected entry | Used `setdefault()` for a read-only operation | Choose `get()` or indexing according to contract |
| Group entry not recorded | Appended to temporary list returned by `get()` | Initialize and store bucket intentionally |
| Every bucket changes together | Mutable value shared via `fromkeys()` | Allocate separate lists |
| View unexpectedly changes | View mistaken for detached snapshot | Inspect identity/references; materialize if necessary |
| View indexing fails | View not a sequence | Iterate or convert intentionally |
| Loop gives characters instead of pairs | Unpacked raw dictionary keys | Use `items()` |
| RuntimeError or missing visited entries | Changed key set during active iteration | Traverse stable snapshot or build a new mapping |
| Nested field disappears | `update()` replaced entire value | Define explicit nested merge rules |
| Defaults change despite copy | Nested mutable object shared | Copy relevant nested structures before mutation |
| Count is too small | Used overwriting instead of adding | Trace overlapping labels; test repeated labels |
| Partially applied update after error | Assumed `update()` is atomic | Validate first and build separate candidate |

Debugging workflow: reproduce with the smallest synthetic input; write the expected output and state; print the relevant key, value, mapping before/after and method return; compare each transition; change one cause; rerun the original and negative cases. Avoid printing secrets, personal identifiers or entire real configurations. An exception's absence is not proof of correctness. A silent wrong result can be more serious than an explicit failure.

## 15. Real-world engineering connections and boundaries

| Discipline | Application of this lesson | Important limitation |
|---|---|---|
| Software engineering | Lookup and merge application settings | Validate overrides and avoid accidental shared mutation |
| Backend engineering | Inspect request metadata and count status labels | Required fields and authorization cannot be replaced by defaults |
| Data engineering | Aggregate categorical records and reconcile data fields | Preserve missing versus zero and establish collision semantics |
| DevOps/SRE | Summarize synthetic event labels; compose environment settings | Real log data may be sensitive; avoid unbounded cardinality |
| Machine learning | Count classes, inspect feature metadata | Missing features need an explicit preprocessing contract |
| MLOps | Combine experiment parameters and report model versions | Preserve versioned defaults and evidence; not a full registry |
| Generative AI | Combine approved model-generation settings | Do not override safety settings via untrusted mappings |
| Agentic AI | Inspect tool-result metadata and track state | Do not treat a dictionary update as authorization for tool actions |
| AI infrastructure | Count simulated request outcomes and group resource identifiers | Real telemetry and concurrent serving require dedicated systems |

These examples connect to the stage-level log investigation, data-quality, inventory and reusable validation projects; the lesson does not prescribe unverified interfaces for those repositories. Advanced `Counter`, `defaultdict`, mapping subclasses, recursive merge, custom hashing, iterators, database transactions and concurrency are deferred to their owning modules. Set-like view operations are a bridge to the next two lessons; do not mistake a keys view for a standalone set.

## 16. Evidence, AI-assisted verification and mastery

### 16.1 Reproducibility record

For each exercise record the filename, interpreter/version and OS, exact input, contract and assumptions, prediction made before execution, actual stdout or exception type, test outcomes, changes and reruns, and unresolved limitations. Include whether AI was used, which parts it influenced, and how you independently verified them. Never write expected outputs into the actual-observation column before running. Use a small local workspace and remove only your disposable example files when finished.

### 16.2 Independent AI review protocol

Complete an unaided trace and implementation first. If using AI afterward, ask it to identify assumptions and counterexamples, not to replace your reasoning. Verify the proposed dictionary methods against the documented contracts and run small reproducible cases. Check particularly for `update()` assigned back to the mapping, `get()` confused with `setdefault()`, unsafe mutation, weak absence checks, and hidden aliasing. Do not let an assistant delete negative tests, change expected results to fit its code, claim it ran code without evidence, or introduce invented APIs and unnecessary dependencies. Review the diff, preserve your independently derived test cases, deliberately inject one defect and show that the tests detect it, then restore the correct code. Finally implement a new variation without AI and explain it line by line.

### 16.3 Conceptual self-assessment

Answer these without execution first, then verify uncertain claims using minimal examples:

1. When is indexing more appropriate than `get()`?
2. What does `d.get("x", 0)` do if `x` is absent? What about `setdefault()`?
3. Why is stored `None` not equivalent to an absent key?
4. Why does an existing key not protect against an exception while evaluating a default argument?
5. What does `items()` yield? Why can unpacking raw keys silently produce wrong results?
6. What is the difference between a live view and a list snapshot? What remains shared in a shallow snapshot?
7. Why is a stable length not enough to justify changing keys during iteration?
8. Why is replacing an existing value different from adding a key?
9. What does `update()` return? How does it resolve overlaps? What happens to nested values?
10. Why can a malformed update leave an earlier entry changed?
11. How do `pop()`, `popitem()` and `clear()` differ?
12. Why does `dict.fromkeys(keys, [])` often produce unwanted shared state?
13. Explain the frequency-count invariant and its empty-input behavior.
14. Why are separate per-key expected counts needed even if the total is correct?
15. Why is copy-and-update not necessarily a deep or transactional merge?

### 16.4 Mastery gate

Before studying the next file, demonstrate all of the following (a proposed lesson-level checkpoint, not a replacement for stage governance):

- Correctly explain every core method's input, return and mutation contract, including the missing and empty cases.
- Trace views, aliasing, and dictionary order without using an interpreter first.
- Independently solve Exercises A–D and the two guided variations, with normal, boundary and specified negative tests and no AI-generated solution.
- Detect and correct the counting and configuration defects with test evidence; preserve expected-result integrity.
- Explain why the chosen lookup and merge strategies meet the stated contracts; identify the complexity assumptions and at least one limitation.

If a check fails, revisit its specific section, reduce the failing case to a small example, and retest with new inputs before claiming mastery. Finishing the document or copying examples does not demonstrate competence.

## 17. Summary and next learning boundary

A dictionary provides key-based association; its methods let you retrieve, initialize, inspect, update, remove and copy those associations. Choose the method by its state-change and missing-key contract. `get()` reads without inserting; `setdefault()` may insert; `update()` replaces overlapping values and returns `None`. Views expose live state; snapshots separate top-level traversal but do not automatically copy nested values. Iterate over `items()` when both parts matter, and do not change keys during a live traversal. Validate merge policy before publication, and verify counting per key rather than only by total.

Next topic: `17-sets-and-unique-values.md`, which develops uniqueness, duplicate elimination, hashable elements and membership using sets. Dictionaries remain appropriate when every identifier needs an associated value.
