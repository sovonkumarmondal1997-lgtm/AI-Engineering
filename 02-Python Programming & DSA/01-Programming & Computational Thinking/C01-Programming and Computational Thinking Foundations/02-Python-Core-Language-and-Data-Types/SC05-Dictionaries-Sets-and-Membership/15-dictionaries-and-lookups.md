# 15 — Dictionaries and Lookups

**Module:** 02-Python-Core-Language-and-Data-Types  
**Subcategory:** SC05-Dictionaries-Sets-and-Membership  
**Level:** Beginner → intermediate foundation  
**Reference language:** Python 3.12 semantics; standard library only  
**Suggested study time:** 3–5 hours, including independent practice (adjust to mastery).

## 1. Purpose and learning objectives

A program often needs to find information by a meaningful identifier rather than by its position: a product by SKU (stock keeping unit), a user by ID, a setting by name, or a model by version. Python's dictionary (`dict`) is the fundamental built-in mapping for this task.

This lesson builds on expressions, input–process–output (IPO), strings, lists, tuples, unpacking and references. It establishes the representation and basic operations needed for dictionary methods, sets, collection processing, data pipelines and AI engineering. It does not require classes, external packages, a database or a network.

By the end, you should independently be able to:

- Explain mappings, keys, values, entries, lookup and hashability.
- Create empty and populated dictionaries using literals and `dict()`.
- Read, insert, update and delete entries with predictable outcomes.
- Distinguish missing entries from entries containing zero, empty text or `None`.
- Explain key uniqueness, insertion order and the effect of equal keys.
- Choose a valid key type and model simple records and indexed records.
- Trace mutations and shared references; distinguish expected failures from logic defects.
- Choose between positional sequences and keyed dictionaries, explaining basic time and memory trade-offs.
- Write and verify a small in-memory record-processing program without relying on AI-generated code.

### 1.1 Prerequisites and diagnostic

Recall the previous lesson, `14-tuple-methods-starred-unpacking-and-swap.md`, and Module 01's problem decomposition and expressions. Before continuing, predict: What is `["A", "B"][0]`? What type is `("A", 1)`? If two names refer to the same list and one name is used to append an item, what does the other name observe? Explain what `==` means for two ordinary integers.

Expected diagnostic answers: `"A"`; `tuple`; both names observe the changed list; comparison of numeric values. Revisit the earlier sequence and aliasing lessons if necessary.

### 1.2 Study method and safe setup

1. Read each model and predict the output on paper.
2. Run each example separately in a fresh interpreter session or a local scratch script.
3. Compare actual and predicted results, trace changes, and explain any difference.
4. Complete the guided exercise, then attempt the independent tasks without AI.
5. Record evidence and check the mastery criteria.

Use a normal unprivileged local account, synthetic records, and a scratch directory. Check the interpreter with `python --version` (Windows may use `py -3 --version`; macOS/Linux may use `python3 --version`). Use the launcher that selects your intended Python 3 interpreter. For a script saved locally as `dict_practice.py`, run `python dict_practice.py` or the corresponding launcher. These scratch scripts are not additions to the curriculum repository. No installation, API keys, network access or paid compute is necessary. Code blocks marked as intentional failures are meant to be run independently. Output blocks show expected results, not claims about your own execution.

## 2. From sequences to mappings

Consider stock counts for three products.

| SKU | Quantity |
|---|---:|
| sku1 | 5 |
| sku2 | 0 |
| sku3 | 12 |

A list could store the quantities `[5, 0, 12]`. But index `1` means the second position, not inherently `sku2`. You would need a separate agreement about order or a separate search.

A mapping represents the association directly:

```python
stock = {"sku1": 5, "sku2": 0, "sku3": 12}
print(stock["sku2"])
```

Expected output:

```text
0
```

Here, `"sku2"` identifies the desired entry. It is not a position.

### 2.1 Terminology

| Term | Meaning | Example |
|---|---|---|
| Mapping | Association from keys to values | SKU → stock quantity |
| Dictionary | Python's mutable built-in mapping | `{"sku1": 5}` |
| Key | Identifier used to select an entry | `"sku1"` |
| Value | Object associated with a key | `5` |
| Entry / item | One key–value association | `"sku1": 5` |
| Lookup | Retrieval by key | `stock["sku1"]` |
| Hashable | Object meeting the stable-hash and equality contract | A string or integer |
| Mutation | Change to an existing object | Adding a key to `stock` |

Think of a dictionary as an index of named associations, not an alphabetical book: Python dictionaries retain insertion order, not alphabetical order.

```text
name stock
    |
    v
dictionary object
    +-- "sku1" --> integer object 5
    +-- "sku2" --> integer object 0
    +-- "sku3" --> integer object 12
```

This is a conceptual reference diagram, not a literal memory layout. A dictionary stores references to objects; it does not necessarily create a new copy of every value.

### 2.2 Choosing a collection

| Requirement | Suitable starting point |
|---|---|
| Retrieve the third ordered observation | List or tuple |
| Maintain an ordered, mutable series with repeats | List |
| Represent a fixed sequence of fields | Tuple |
| Find a quantity using a SKU | Dictionary |
| Keep only distinct identifiers | Set (next lessons) |

Lists and tuples can contain repeated elements. A dictionary has one entry for each distinct key under its key-matching rules; multiple different keys may refer to equal values.

## 3. Creating dictionaries

### 3.1 Dictionary literals

Curly braces enclose the entries. A colon separates a key from its value; commas separate entries.

```python
empty_stock = {}
stock = {"sku1": 5, "sku2": 0}
print(type(empty_stock).__name__)
print(stock)
```

Expected output:

```text
dict
{'sku1': 5, 'sku2': 0}
```

`{}` is an empty dictionary, not an empty set. The dictionary's keys in this example are strings and its values are integers.

### 3.2 The `dict()` constructor

Use `dict()` for an empty dictionary or to construct from key–value pairs. Keyword argument syntax is also possible for string keys that can be expressed as keyword names.

```python
empty = dict()
from_pairs = dict([("sku1", 5), ("sku2", 0)])
from_keywords = dict(sku1=5, sku2=0)
print(empty)
print(from_pairs == from_keywords)
```

Expected output:

```text
{}
True
```

The outer list contains two tuples, each containing exactly two elements. The first becomes a key and the second a value. `dict(sku1=5)` creates the string key `"sku1"`; a literal or pair sequence can represent keys such as `"sku-1"` that cannot be written as ordinary keyword names.

Intentional failure: a pair has the wrong length.

```python
dict([("sku1", 5, 10)])
```

Expected failure: `ValueError`. The constructor expects a key and a value in each pair.

### 3.3 Key uniqueness and repeated values

```python
stock = {"sku1": 5, "sku1": 8, "sku2": 8}
print(stock)
print(len(stock))
```

Expected output:

```text
{'sku1': 8, 'sku2': 8}
2
```

The later occurrence of `"sku1"` replaces the earlier association. This is not an exception, and Python does not preserve both entries. Both products may have the same quantity. The number of entries is the number of distinct stored keys.

For real data, silent replacement can lose information. If duplicate identifiers are forbidden, validate them before constructing or modifying the mapping; a dictionary cannot later tell you how many duplicate input records were overwritten.

## 4. Core operations: create, read, update, delete

Use the following syntax with an ordinary dictionary.

| Intent | Syntax | Condition and effect |
|---|---|---|
| Read | `d[key]` | Key must exist; returns associated object |
| Insert | `d[key] = value` | Adds association if key absent |
| Update | `d[key] = value` | Replaces associated value if key exists |
| Delete | `del d[key]` | Removes existing entry; absent key raises `KeyError` |
| Membership | `key in d` | Tests presence of the key |
| Non-membership | `key not in d` | Tests absence |
| Count | `len(d)` | Number of entries |

### 4.1 Read, insert and update

```python
stock = {"sku1": 5}
quantity = stock["sku1"]
stock["sku2"] = 0
stock["sku1"] = stock["sku1"] + 3
print(quantity)
print(stock)
```

Expected output:

```text
5
{'sku1': 8, 'sku2': 0}
```

The right-hand side of the last assignment reads the current integer, computes `5 + 3`, and then replaces the association with the resulting integer `8`. The earlier name `quantity` still refers to the integer `5`.

| Step | `stock` after step | `quantity` |
|---|---|---|
| Create | `{"sku1": 5}` | Not bound |
| Read | `{"sku1": 5}` | `5` |
| Insert | `{"sku1": 5, "sku2": 0}` | `5` |
| Update | `{"sku1": 8, "sku2": 0}` | `5` |

The shorter form `stock["sku1"] += 3` also performs this numeric read-modify-write operation. It requires an existing key; it does not automatically initialize a missing count.

### 4.2 Delete an entry

```python
stock = {"sku1": 5, "sku2": 0}
del stock["sku1"]
print(stock)
print("sku1" in stock)
```

Expected output:

```text
{'sku2': 0}
False
```

Deletion removes the association from the dictionary, not necessarily the underlying value object from memory. Other references may keep the value alive.

Intentional failure:

```python
stock = {"sku1": 5}
del stock["sku9"]
```

Expected failure: `KeyError`. Deleting a nonexistent entry is not a silent no-op. The next lesson introduces alternative methods.

### 4.3 Insertion order and equality

```python
stock = {"b": 2, "a": 1}
stock["b"] = 9
print(list(stock))
del stock["b"]
stock["b"] = 7
print(list(stock))
print(stock == {"b": 7, "a": 1})
```

Expected output:

```text
['b', 'a']
['a', 'b']
True
```

`list(stock)` constructs a list of keys; detailed iteration is deferred to lesson 16. Updating an existing key does not move it. Removing and then inserting it puts it at the end. Ordinary dictionary equality compares associations, not insertion order. Insertion-order preservation is a Python language guarantee from 3.7 onward; in CPython 3.6 it was an implementation detail.

Do not confuse insertion order with sorting or positional indexing. If a numeric key `0` exists, `d[0]` looks up that key; otherwise it raises `KeyError` even if other entries are present.

## 5. Presence, absence and lookup correctness

### 5.1 Membership checks examine keys

```python
stock = {"sku1": 5, "sku2": 0}
print("sku2" in stock)
print(0 in stock)
print("sku9" not in stock)
print(stock["sku2"])
```

Expected output:

```text
True
False
True
0
```

The integer zero is a value, not a key in this dictionary. Membership does not search the values. Value-oriented lookup and views belong to lesson 16.

### 5.2 Missing is not zero

| Situation | Key membership | Meaning |
|---|---|---|
| `"sku2": 0` | Present | Known product, zero stock |
| No `"sku9"` entry | Absent | Product not registered |
| `"sku3": None` | Present | Registered product, quantity unknown by this example's contract |

`None` is a special Python object often used to represent no value; its deeper semantics belong to lesson 23.

```python
stock = {"sku2": 0, "sku3": None}
print("sku2" in stock, stock["sku2"])
print("sku3" in stock, stock["sku3"])
print("sku9" in stock)
```

Expected output:

```text
True 0
True None
False
```

An empty string can likewise be a deliberately stored value, not proof of absence. A membership check answers whether the mapping contains the key. A check of the value answers a different question.

Intentional failure:

```python
stock = {"sku2": 0}
print(stock["sku9"])
```

Expected failure: `KeyError`. The exception identifies the missing key. Read the last line of the traceback and the line of your program where the lookup occurred.

### 5.3 Safe lookup decision

For an optional identifier, decide what should happen on absence before reading it. The following uses a small preview of `if` and `else` (formal control flow is taught in Module 03): the indented branch runs only when its condition is satisfied.

```text
START
  |
Receive SKU
  |
Is SKU a key in stock?
  | yes                  | no
  v                      v
Read stored quantity     Report UNKNOWN SKU
  |                      |
  +----------+-----------+
             v
            END
```

```python
stock = {"sku1": 5, "sku2": 0}
requested_sku = "sku2"

if requested_sku in stock:
    print("Quantity:", stock[requested_sku])
else:
    print("Unknown SKU")
```

Expected output:

```text
Quantity: 0
```

Change the request to `"sku9"`; expected output is `Unknown SKU`. For this single-threaded scratch program, no other code mutates the dictionary between the check and lookup. In concurrent systems, a separate check and read is not necessarily atomic.

Do not silently treat an unknown SKU as having zero stock unless that is explicitly the business rule. Dictionary default-value methods are the next lesson's topic.

## 6. Which objects can be keys?

### 6.1 Hashability

A key must be hashable: it must have a stable hash value during its lifetime, support equality comparison, and obey the rule that equal hashable objects have equal hashes. A hash is an integer used by the lookup mechanism; it is not a unique identifier or an encryption result.

| Object | Valid key? | Reason |
|---|---|---|
| `"sku1"` | Yes | String is hashable |
| `42` | Yes | Integer is hashable |
| `2.5` | Yes | Float is hashable, though usually a poor business identifier |
| `("store1", "sku1")` | Yes | All tuple elements are hashable |
| `("store1", [1, 2])` | No | Contains an unhashable list |
| `[1, 2]` | No | List is unhashable |
| `{"sku1": 5}` | No | Dictionary is unhashable |
| `None` | Yes | Hashable, but may be inappropriate for a business key |

Immutable is not a synonym for hashable: a tuple containing a list is immutable as a tuple but cannot serve as a dictionary key. User-defined object hashing is deferred to later lessons.

Values need not be hashable; they may be lists, dictionaries, or other objects.

```python
locations = {("store1", "sku1"): 5, ("store2", "sku1"): 9}
product = {"sku": "sku1", "tags": ["office", "supplies"]}
print(locations[("store2", "sku1")])
print(product["tags"])
```

Expected output:

```text
9
['office', 'supplies']
```

Intentional failure:

```python
stock = {}
stock[["store1", "sku1"]] = 5
```

Expected failure: `TypeError` (unhashable list). Use a tuple of hashable components for the compound identifier if that matches the data model.

Intentional failure:

```python
stock = {("store1", [1]): 5}
```

Expected failure: `TypeError`, because the tuple contains an unhashable object.

### 6.2 Equal keys versus hash collisions

```python
scores = {1: "integer key", 1.0: "float key", True: "Boolean key"}
print(len(scores))
print(scores[1])
print(scores[1.0])
print(scores[True])
```

Expected output:

```text
1
Boolean key
Boolean key
Boolean key
```

`1`, `1.0` and `True` compare equal and have equal hashes, so these expressions address the same entry. Avoid mixing identifier types: a business ID contract might require nonempty strings only. By contrast, `"1"` and `1` are distinct keys.

```python
ids = {"1": "string identifier", 1: "integer identifier"}
print(len(ids))
print(ids["1"])
print(ids[1])
```

Expected output:

```text
2
string identifier
integer identifier
```

A hash collision happens when unequal keys produce the same hash. A collision does not mean those keys must overwrite one another: matching also accounts for key identity/equality. For an explicit illustration using integer hashes:

```python
print(hash(-1) == hash(-2))
numbers = {-1: "negative one", -2: "negative two"}
print(len(numbers))
print(numbers[-2])
```

Expected output on CPython 3.12/3.13:

```text
True
2
negative two
```

The collision example depends on CPython's numeric hash behavior; do not use particular hash values as persistent identifiers. Python also randomizes the hashes of certain types, such as strings, between processes by default. This does not change the insertion-order guarantee.

### 6.3 How lookup works internally (conceptual)

CPython uses a hash-table-based dictionary. Think of the following as a simplified model, not the exact layout or probing algorithm.

```text
Request key
   |
   v
Compute/use key's hash
   |
   v
Locate candidate table position(s)
   |
   v
Match stored key? -- no --> Continue probing or determine absence
   |
  yes
   v
Return associated value reference
```

During insertion, the table finds a matching entry or space for a new one; it may resize as entries accumulate. Resizing rearranges internal indexing without changing the observable insertion order. The equality contract prevents equal keys from being treated as unrelated entries. Exact memory layouts, probing rules, collision strategies and resizing thresholds are implementation details, not promises of the Python language.

## 7. Mutability and object references

A dictionary is mutable: you can change its associations after creation.

```python
stock = {"sku1": 5}
alias = stock
alias["sku1"] = 8
print(stock["sku1"])
alias = {"sku1": 99}
print(stock["sku1"])
print(alias["sku1"])
```

Expected output:

```text
8
8
99
```

Initially both names refer to one dictionary. Updating through `alias` mutates it. Reassigning `alias` then changes only that name's binding.

```text
Before reassignment:

stock ----+
          +--> dictionary A {"sku1": 8}
alias ----+

After reassignment:

stock ------> dictionary A {"sku1": 8}
alias ------> dictionary B {"sku1": 99}
```

Nested values may themselves be mutable:

```python
tags = ["office"]
product = {"sku": "sku1", "tags": tags}
tags.append("supplies")
print(product["tags"])
```

Expected output:

```text
['office', 'supplies']
```

The dictionary refers to the same list object as `tags`. Copying a dictionary with `dict(original)` creates a new outer mapping, not independent copies of every nested value.

```python
original = {"tags": ["office"]}
duplicate = dict(original)
duplicate["tags"].append("supplies")
duplicate["status"] = "active"
print(original)
print(duplicate)
```

Expected output:

```text
{'tags': ['office', 'supplies']}
{'tags': ['office', 'supplies'], 'status': 'active'}
```

Revisit shallow versus deep copying from lesson 12, and revisit object identity and mutability in lessons 20–21. Avoid accidental shared changes when separate records must be independent.

## 8. Practical record representation

### 8.1 One record: field names as keys

```python
product = {
    "sku": "sku1",
    "name": "Notebook",
    "quantity": 5,
    "price_minor": 1250,
}
print(product["name"])
print(product["quantity"] * product["price_minor"])
```

Expected output:

```text
Notebook
6250
```

`price_minor` is an integer count of minor currency units (for example, paise). With a currency that has 100 minor units per major unit, `6250` minor units is `62.50` major units. Storing integers avoids binary floating-point rounding for this exact multiplication; real financial rules require explicit currency and rounding policies.

A simple record contract might specify:

| Field | Type | Constraint |
|---|---|---|
| `sku` | `str` | Nonempty, consistent identifier format |
| `name` | `str` | Nonempty display name |
| `quantity` | `int` | Nonnegative; Boolean values not permitted |
| `price_minor` | `int` | Nonnegative; one agreed currency |

A dictionary does not enforce this contract automatically. A missing required field, wrong type or invalid quantity must be handled by the application.

### 8.2 Many records: identifier as outer key

```python
catalog = {
    "sku1": {"name": "Notebook", "quantity": 5},
    "sku2": {"name": "Pencil", "quantity": 0},
}
print(catalog["sku1"]["name"])
catalog["sku2"]["quantity"] = 10
print(catalog["sku2"])
```

Expected output:

```text
Notebook
{'name': 'Pencil', 'quantity': 10}
```

`catalog["sku1"]["name"]` performs two lookups: first obtain the inner record, then find the `"name"` field. If either key is absent, a `KeyError` can occur; if the intermediate object is not the expected type, other failures are possible.

### 8.3 From requirements to data model

Suppose a store needs to look up inventory by SKU, register a new product, update stock, and remove discontinued products.

- **Input:** SKU string and, when applicable, a nonnegative integer quantity.
- **State:** dictionary from SKU to quantity.
- **Process:** check the appropriate existence and validity conditions, then apply the operation.
- **Output:** known quantity, clear missing-key message, or the changed mapping.
- **Invariant:** every stored key is a valid identifier, each quantity is a nonnegative integer (not a Boolean), and existing entries are not accidentally replaced by a registration operation.

A dictionary guarantees key matching and uniqueness, but the program must enforce business invariants. For now, use small synthetic inputs with explicit checks; full reusable validation, error handling, functions and persistence appear later. The following pseudocode distinguishes registration from updating.

```text
REGISTER(sku, quantity):
    if input violates the contract: reject
    if sku is already present: reject duplicate
    insert sku with quantity

UPDATE(sku, quantity):
    if input violates the contract: reject
    if sku is absent: reject unknown SKU
    replace quantity
```

## 9. Efficiency and engineering trade-offs

Let `n` be the number of stored entries. Big-O notation describes how cost grows as input size grows; `O(1)` means constant with respect to `n`, and `O(n)` means linear with respect to `n`. These are not measurements in milliseconds.

| Operation | Typical CPython cost | Adverse case / note |
|---|---|---|
| `d[key]` | O(1) average | O(n) with unfavorable collisions |
| `key in d` | O(1) average | O(n) with unfavorable collisions |
| `d[key] = value` | O(1) amortized average | O(n) for individual expensive insertions |
| `del d[key]` | O(1) average | O(n) adverse case |
| `len(d)` | O(1) | Stored entry count |
| Scan an unsorted list of IDs | O(n) worst case | May find first item quickly |

These simplified CPython estimates assume bounded-cost hashing/equality for the selected keys, ordinary hash distributions and typical table utilization. Long strings, expensive comparisons, collisions or resizing change the actual work. Amortized means expensive resize operations are spread across many insertions. A dictionary is not guaranteed constant-time under every condition.

Example: searching an unsorted list of 10,000 identifiers can require up to 10,000 comparisons. A well-behaved dictionary typically avoids a full scan, but this does not imply a fixed number of CPU instructions or a measured speedup. Constructing an index costs roughly O(n) expected work for `n` bounded-cost insertions and uses additional space. If you only need one search of a small list, indexing may not pay off.

For a normally sized dictionary the mapping's structural space is O(n), excluding key/value payload sizes. Allocated capacity can reflect previous peak size even after deletions. Hash-table metadata, unused capacity and references have overhead; nested values consume additional memory. Do not claim a fixed bytes-per-entry figure across Python implementations or versions. Prefer an appropriately bounded dictionary, not an unlimited cache.

| Design | Benefit | Cost / limitation |
|---|---|---|
| List of records | Natural ordered processing, duplicates allowed | Keyed search may scan records |
| Dictionary keyed by ID | Direct access and uniqueness by key | Additional indexing memory, duplicate overwrite risk |
| Persistent database | Durable storage, query and concurrency capabilities | More infrastructure and complexity; outside this lesson |

## 10. Guided practical exercise — Stock lookup and adjustment

**Difficulty:** Beginner. **Prerequisites:** strings, integers, expressions, assignment and the dictionary operations above.

### Problem and requirements

Maintain the stock of `sku1` and `sku2` in a local dictionary. Register `sku3`, add 3 units to `sku1`, and remove `sku3`. Show whether a requested SKU exists, preserving the difference between zero and absence.

Inputs are hardcoded synthetic SKU strings and valid quantities for this exercise; no user input, persistence, concurrency or full validation is required. Do not use real inventory. The intended mutation sequence must preserve valid quantities.

### Plan and predictions

```text
Create stock with sku1=5 and sku2=0
Insert sku3=2
Read sku1, add 3 and replace the value
Remove sku3
Look up requested SKU only if it is present
Verify final associations and membership
```

| Test or step | Expected result |
|---|---|
| Initial known SKU | `sku1` quantity 5 |
| After registration | `sku3` quantity 2 |
| After adjustment | `sku1` quantity 8 |
| After removal | `sku3` absent |
| Request `sku2` | `Quantity: 0` |
| Request `sku9` | `Unknown SKU` |
| Final state | `{"sku1": 8, "sku2": 0}` |

### Guided implementation

```python
stock = {"sku1": 5, "sku2": 0}
stock["sku3"] = 2
assert stock["sku3"] == 2

stock["sku1"] = stock["sku1"] + 3
del stock["sku3"]

requested_sku = "sku2"
if requested_sku in stock:
    print("Quantity:", stock[requested_sku])
else:
    print("Unknown SKU")

assert stock == {"sku1": 8, "sku2": 0}
assert "sku3" not in stock
assert "sku2" in stock
assert stock["sku2"] == 0
print("Final stock:", stock)
```

Expected output:

```text
Quantity: 0
Final stock: {'sku1': 8, 'sku2': 0}
```

`assert` checks a condition and raises `AssertionError` when false in normal, non-optimized execution. These are learning checks, not production input validation: Python can disable assertions under optimization.

### Guided verification and debugging

Run the script with `requested_sku = "sku9"` and confirm the missing-key message and unchanged final state. Next, deliberately change the increment from `3` to `4`. The independently specified final-state assertion should fail. Restore `3` and rerun. Do not weaken the assertion to make a defective implementation pass.

Trace the dictionary after each write. Explain why deletion does not alter the stored zero. Try a separate invalid-key lookup and an unhashable-key example from Section 6. Record the exception type, triggering operation, root cause and correction.

**Complexity:** fixed-size example; for a general `n`-entry dictionary, each of the few keyed operations has the typical costs in Section 9. **Deliverable:** scratch script, prediction table, actual console output and defect/restoration evidence. **Acceptance:** expected normal and missing outcomes, unchanged final state during lookup, meaningful assertion failure for the deliberate defect, and a correct independent explanation.

## 11. Independent exercises — do not read a generated solution first

Attempt all exercises on paper before coding. No complete independent solutions are supplied. Use local scratch files, synthetic data, and at most 100 entries per exercise. For exercises involving checks, use the small membership-branch pattern above; advanced error handling and loops are not required.

### Exercise A — Predict and trace an inventory (easy)

**Objective:** distinguish insertion, replacement, membership and deletion. **Input:** read the following code without executing it.

```python
stock = {"A": 2, "B": 0}
stock["A"] = 7
stock["C"] = 2
del stock["B"]
stock["B"] = 4
print(list(stock))
print(stock["A"])
print(2 in stock)
```

**Requirements:** write the mapping after each change; predict all three output lines. Explain whether an additional `stock["D"]` lookup would succeed. Execute to compare only after recording predictions. If predictions differ, locate the first mistaken transition. **Hints:** value membership is not key membership; reinsertion changes key order. **Acceptance:** correct state after every change and explanation of the missing-key failure. **Evidence:** trace, predicted and observed output, correction if needed.

### Exercise B — Price lookup for a small catalog (easy → intermediate)

**Objective:** represent a mapping and handle missing versus zero. **Input:** `P1` costs 1500 minor units, `P2` costs 0, `P3` costs 3200. Use a string request chosen in the script.

**Functional requirements:** show the stored price if the identifier exists; otherwise show `Unknown product`. Insert `P4` at 900, update `P3` to 3000, and remove `P1` before the lookup. Do not interpret zero as absent.

**Design guidance:** identify the input, dictionary state and output; write pseudocode before writing Python. Hint 1: ask membership before reading. Hint 2: updating an existing key uses the same assignment syntax as insertion.

| Input after changes | Required output |
|---|---|
| `P2` | `Price: 0` |
| `P3` | `Price: 3000` |
| `P4` | `Price: 900` |
| `P1` or `P9` | `Unknown product` |
| Empty string | `Unknown product` |

**Verification:** run each case from a fresh initialized state. Include an assertion or explicit comparison that lookup did not change the mapping. In a separate negative test, predict and observe an unguarded lookup of `P9`. **Deliverable:** implementation, tests, trace and rationale. **Acceptance:** all five case categories work, no floating-point monetary arithmetic, and no use of an exception to disguise a wrong result.

### Exercise C — Duplicate-safe registration (intermediate)

**Objective:** maintain a business invariant independent of dictionary uniqueness. Start with `{"A": 5}`. Register one proposed SKU and quantity; test one input per run.

**Contract:** a valid SKU is exactly `"A"`, `"B"` or `"C"` for this bounded synthetic example; quantity must have exact type `int` and be between 0 and 100 inclusive. A valid new SKU may be inserted; a duplicate, invalid SKU or invalid quantity must be rejected without changing state.

| SKU | Quantity | Expected outcome |
|---|---:|---|
| `"B"` | `0` | Added |
| `"C"` | `100` | Added |
| `"A"` | `9` | Duplicate rejected; `A` still 5 |
| `"B"` | `-1` | Invalid quantity |
| `"B"` | `101` | Invalid quantity |
| `"B"` | `True` | Invalid quantity |
| `"B"` | `"5"` | Invalid quantity |
| `""` | `5` | Invalid SKU |

**Design guidance:** draw a decision tree; validate the identifier, then exact type, then range, then presence, then mutate. Use separate nested `if`/`else` checks as necessary; avoid comparing a noninteger to an integer until type is established. A tuple such as `("A", "B", "C")` supports membership checks. `type(quantity) == int` is an exact-type check, used here to exclude Boolean quantities; general type-checking alternatives come later.

**Testing:** reset to the same initial state for every case. Check both outcome and complete mapping for every rejection. **Deliverable:** pseudocode, independently written program, expected/actual matrix and explanation of why plain assignment is insufficient. **Acceptance:** every required case succeeds, rejection is non-mutating, and no unsafe evaluation of input strings is used.

### Exercise D — Model registry and aliasing investigation (intermediate)

**Objective:** model nested metadata and identify shared mutable values. A toy offline registry has keys `"model-a"` and `"model-b"`. Each value is a dictionary with `"version"` and `"tags"` fields. Use only synthetic names; this does not call or deploy a model.

**Requirements:** each record starts with its own tags list. Add `"reviewed"` to model-a's tags without changing model-b's tags. Retrieve a version for a known ID, and report an unknown ID separately. Try a deliberately defective variant where both records share a single list; show how a state comparison detects the unintended change.

**Hints:** use separate list literals when constructing independent records; draw arrows from each record to its list. Avoid using copy techniques not yet understood.

**Test matrix:** known model; unknown model; empty tags list; mutation of model-a only; shared-list defect and repair. **Deliverable:** scratch script, before/after diagrams, failure evidence, repaired output and design rationale. **Acceptance:** state isolation in the corrected program and a correct explanation of the defect.

## 12. Systematic debugging and common misconceptions

| Symptom | Likely cause | Investigation or remedy |
|---|---|---|
| `KeyError: 'sku9'` | Missing or misspelled key | Check exact identifier and membership; decide whether absence is allowed |
| `TypeError: unhashable type: 'list'` | Invalid key type | Use appropriate stable identifier; tuple only if components are hashable |
| Unexpectedly fewer entries | Duplicate or equal keys overwritten | Validate source IDs before inserting; use a consistent key type |
| `0 in stock` returns `False` | Confusing keys with values | Examine key membership semantics |
| Empty or zero value treated as missing | Value mistaken for key presence | Check membership independently |
| Unexpected change in another record | Aliasing of mutable objects | Trace references and inspect ownership |
| Key order differs from sorted order | Expectation of alphabetical ordering | Remember insertion order; use explicit sorting only when required |
| `d[0]` fails | Position mistaken for key | Use the intended identifier |

Debug in a repeatable sequence: reproduce with minimal synthetic data, write the expected state, inspect the actual mapping and key type, isolate the earliest mismatch, correct the cause, rerun the original and edge cases, and record evidence. Do not catch every error indiscriminately or alter tests to hide defects.

## 13. Applications and scope boundaries

| Domain | Example use | Important boundary |
|---|---|---|
| Software engineering | Configuration and object metadata | Validate schema and avoid unintended overwrites |
| Backend engineering | Request-local ID lookup | Not a durable or shared database |
| Data engineering | Map category codes to descriptions | Define duplicate and missing-record policies |
| DevOps/SRE | Service-to-status mapping | Do not store or print credentials in examples |
| ML/MLOps | Label-to-index or model-version registry | Version mappings with the model and data |
| Generative AI | Model configuration and response metadata | Validate provider data; never execute text as Python |
| Agentic AI | Tool-name to capability metadata | A lookup is not authorization; enforce permissions separately |
| AI infrastructure | Local model/resource inventory or cache index | Bound memory; address staleness, eviction and concurrency later |

Treat external identifiers as untrusted. Validate allowed format and size, avoid logging sensitive values, and never use `eval()` to interpret an external record. A mapping is an in-memory data structure, not a storage engine, access-control boundary or distributed cache.

The stage-level inventory project can use SKU-keyed data, the expense ledger can use named fields, and the data quality pipeline can map field names to values. These are conceptual handoffs, not verified interfaces or instructions to complete those repositories now.

## 14. Evidence, AI-assisted coding and mastery

### 14.1 Independent verification protocol

Before AI assistance, write your own data contract, pseudocode, expected results and initial implementation. If you later request AI review, limit the request to explaining a specific discrepancy or reviewing your code. Verify every suggested change manually against your original expected results. Keep original tests intact; add missing negative cases. Be able to modify the program and explain it without AI.

Use this evidence record for each exercise:

| Field | Your record |
|---|---|
| Exercise and date | |
| Python version, implementation and OS | |
| Scratch script/version | |
| Inputs and assumptions | |
| Predictions recorded before running | |
| Actual output and exception types | |
| Expected vs observed differences | |
| Defect, root cause, correction and rerun | |
| AI assistance used, if any | |
| Remaining uncertainty | |

Do not mark an unexecuted example as passed. Do not store sensitive data in evidence.

### 14.2 Conceptual self-assessment

Answer in your own words, without referring to the lesson:

1. How does a mapping differ from a sequence?
2. What happens if the same key is specified twice?
3. Why can a tuple containing a list not serve as a key?
4. How do you distinguish an unknown SKU from a known SKU with zero stock?
5. How do insertion, update and deletion change dictionary order?
6. Why is `1 in {"A": 1}` false?
7. Why may `True` and `1` address the same entry?
8. What happens when two names refer to the same dictionary?
9. Under what assumptions is dictionary lookup typically constant-time, and why is it not guaranteed?
10. When would a list, dictionary or database be more suitable?

### 14.3 Mastery gate for this lesson

Proceed with learning when you can answer all ten questions correctly in your own words, complete all independent exercises and required negative tests, independently demonstrate an unseen SKU/quantity variation, and reproduce and fix a missing-key or shared-reference defect. If any essential check fails, revisit the relevant section, create a new small example and repeat the assessment. This is a lesson-level learning checkpoint, not a substitute for the module completion gate.

## 15. Summary and next learning boundary

A dictionary maps hashable keys to values. Keys are unique according to matching rules; values may repeat or be mutable. Bracket lookup requires an existing key. Assignment inserts or updates, `del` removes, and `in` checks keys. Insertion order is preserved. Dictionaries make ordinary keyed access efficient, but input contracts, duplicate detection, memory budgets and correctness remain the programmer's responsibility.

Next lesson: `16-dictionary-methods-iteration-get-update-and-missing-keys.md`. It develops `get()`, `update()`, keys/values/items, views, iteration and alternative missing-key policies. Later lessons develop sets, truthiness, object identity, equality, hashing, sentinels and deeper complexity reasoning. Do not skip the current independent practice.
