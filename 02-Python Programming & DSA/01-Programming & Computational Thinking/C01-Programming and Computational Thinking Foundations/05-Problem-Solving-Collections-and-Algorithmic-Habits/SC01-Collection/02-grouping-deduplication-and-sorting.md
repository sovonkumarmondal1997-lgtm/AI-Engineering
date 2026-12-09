# 02 — Grouping, Deduplication, and Sorting

**Discipline:** 02-Python Programming & DSA  
**Stage:** 01-Programming & Computational Thinking  
**Category:** C01-Programming and Computational Thinking Foundations  
**Module:** 05-Problem-Solving-Collections-and-Algorithmic-Habits  
**Subcategory:** SC01-Collection-Processing-Grouping-and-Deduplication  
**Level:** Core — foundational to intermediate Python  
**Suggested study budget:** 4–6 hours, including independent implementation  
**Environment:** Python 3.12 language baseline; standard library; local synthetic data only.

## 1. Purpose and learning outcomes

Imagine receiving orders from a shop's application. Some customers have multiple orders. Some orders appear twice because an application retried sending a message. A few repeated order IDs have different amounts. Your task is to produce a customer summary that does not inflate revenue, lose legitimate orders, or silently select the wrong amount. It should also be presented in an agreed order.

The previous lesson taught search, count, filter, map and aggregate. This lesson builds on those patterns: **grouping partitions records by a chosen key, deduplication decides which occurrences represent the same entity or event, aggregation summarizes accepted records, and sorting controls presentation order.** These operations are separate decisions, not interchangeable shortcuts.

After studying and practising, you should be able to:

- Define record identity, grouping keys, payload equality, duplicate and conflict policies before coding.
- Group nonadjacent records with dictionaries, independent lists and `defaultdict`.
- Implement stable first-occurrence deduplication using a set or dictionary; explain when each is appropriate.
- Distinguish exact retransmissions from conflicting versions of an entity.
- Preserve first-seen order when required, or deliberately sort results using a key.
- Aggregate counts and integer money amounts without double counting.
- Trace intermediate states, explain invariants and test normal, empty, invalid and conflicting input.
- Choose data structures with basic time and memory reasoning; independently review AI-generated solutions.

This prepares you for the module's `01-group-and-deduplicate-order-records.md` project. Formal asymptotic analysis, broad data structure selection, advanced sorting techniques, parsing and distributed deduplication belong to their later lessons or disciplines. The examples here are educational contracts, not the existing stage projects' interfaces.

## 2. Prerequisites and study method

| Knowledge | Earlier curriculum | Readiness question |
|---|---|---|
| Lists, tuples, dictionaries, sets and hashability | Module 02 | Can a tuple of two strings be a dictionary key? Can a list? |
| Equality, identity, references and mutation | Module 02 | Can two separately created dictionaries be equal without being the same object? |
| Loops, conditionals, membership and invariants | Module 03 | How would you append an item to a list only on its first occurrence? |
| Functions, return values and key callables | Module 04 | What does a function returning `row["customer_id"]` provide to a caller? |
| Search, count, filter, map and aggregate | Module 05, File 01 | Why does counting rows not necessarily count distinct orders? |

Readiness answers: a tuple of strings is hashable, a list is not; equal dictionaries need not share identity; remember previously seen values and check membership; the function extracts a field; retries can produce multiple rows for the same order. Revise any topic you cannot explain without help.

Study sequence: understand the policies, predict the examples, trace the integrated algorithm, type the guided code yourself, write independent tests, implement your own variation and defend it without AI. Expected outputs in this lesson are predictions for comparison, not records of your own execution.

## 3. Mental model and terminology

A **record** is a collection of fields describing one item, commonly represented here as a dictionary. A **key** is a value selected to identify, group or order a record. A **business identity** identifies the real-world entity or event under a stated contract; Python object identity (`is`) answers a completely different question. A **payload** is the meaningful data associated with that identity. A **duplicate** is an occurrence that the policy considers equivalent to an earlier occurrence. A **conflict** is a repeated identity with incompatible payload. **Stable first-seen order** retains the relative order of the first occurrences. **Stable sorting** retains the relative order of equal sort keys, which is a different property. **Aggregation** reduces a collection to summary values. **Deterministic output** means identical valid input and policy produce identical output under the defined comparison rules.

Consider these synthetic orders:

| Arrival | Order ID | Customer ID | Amount (paise) |
|---:|---|---|---:|
| 0 | O2 | C2 | 5000 |
| 1 | O1 | C1 | 12000 |
| 2 | O3 | C2 | 7000 |
| 3 | O1 | C1 | 12000 |
| 4 | O4 | C1 | 0 |

The grouping key is customer ID, the identity key is order ID, and the report's sort key is customer ID. C2 has two different orders; those are not duplicates. O1 occurs twice with identical payload; it is a retransmission under our contract. O4 is valid even though its amount is zero. The same customer ID is useful for grouping but wrong for identifying unique orders.

| Operation | Question answered | Example result |
|---|---|---|
| Group | Which orders belong to each customer? | C2 → O2, O3 |
| Deduplicate | Which arrivals are repeated occurrences? | Remove second O1 |
| Aggregate | How much did each customer spend? | C1: 12000; C2: 12000 |
| Sort | In what order should customers appear? | C1, C2 |

A processing pipeline is a sequence of transformations, each with a defined input and output:

```text
Raw arrivals → validate → identify duplicates/conflicts → accepted records
                                                         ↓
                                        group or accumulate by customer
                                                         ↓
                                          sort the report → return it
```

Do not aggregate first and hope to repair duplicates after the fact. A total alone may no longer contain enough information to identify an inflated contribution. Likewise, sorting does not determine which conflicting payload is correct.

## 4. Grouping records with a dictionary

### 4.1 Why a dictionary of lists?

A list preserves arrival order but requires searching to find a particular customer. A dictionary maps customer IDs to their associated values. The value may be a list of order IDs, a list of full records, a count or a structured summary. A set alone cannot associate keys with lists of records. A dictionary of lists lets us retain all members, including repeated occurrences if the input has not been deduplicated.

The grouping algorithm creates a new bucket (list) on the first encounter of a key and appends every matching record to that bucket. Records need not be adjacent. This is sometimes called hash-based grouping, because Python dictionaries use hashes and equality to locate keys. A hash is not a globally unique identity: distinct keys can have the same hash; dictionary lookup also resolves equality. Equal keys must have equal hashes. Use immutable, hashable field values whose equality semantics match the contract. Avoid relying on literal hash values or physical memory addresses.

### 4.2 Explicit loop

Each example below is self-contained unless explicitly marked dependent. Type it in a fresh scratch script and predict its output before executing.

```python
orders = [("C2", "O2"), ("C1", "O1"), ("C2", "O3")]
groups = {}
for customer, order_id in orders:
    if customer not in groups:
        groups[customer] = []
    groups[customer].append(order_id)
print(groups)
print(list(groups))
```

Expected output:

```text
{'C2': ['O2', 'O3'], 'C1': ['O1']}
['C2', 'C1']
```

`for customer, order_id in orders` unpacks each pair. The membership condition tests keys, not values. On a new customer, `[]` creates a fresh list; on an existing customer, the existing list is retrieved. `append` modifies that list. The dictionary preserves the insertion order of its keys; within each bucket the order IDs retain arrival order.

| Step | Key | Action | State after step |
|---:|---|---|---|
| 0 | — | Initialize | `{}` |
| 1 | C2 | Create bucket, append O2 | `{'C2': ['O2']}` |
| 2 | C1 | Create bucket, append O1 | `{'C2': ['O2'], 'C1': ['O1']}` |
| 3 | C2 | Append O3 to existing bucket | `{'C2': ['O2', 'O3'], 'C1': ['O1']}` |

The loop invariant: after processing the first k pairs, each bucket contains exactly the order IDs from that prefix whose customer matches its key, in arrival order. Initialization holds for zero pairs. Each iteration adds exactly one member to the appropriate bucket and preserves previous members. Finite input ensures termination; at the end the invariant describes the complete input. This reasoning does not claim the input has unique IDs.

### 4.3 `setdefault` and `defaultdict`

`dict.setdefault(key, default)` returns an existing value or inserts and returns the default on a missing key. `collections.defaultdict(list)` uses the callable `list` to create a fresh list when a missing key is accessed by subscription. It does not call the factory for `get()` or membership checks. Use the explicit loop until you can explain it, then choose the shorter idiom if readable.

```python
from collections import defaultdict

pairs = [("C2", "O2"), ("C1", "O1"), ("C2", "O3")]
a = {}
b = defaultdict(list)
for customer, order_id in pairs:
    a.setdefault(customer, []).append(order_id)
    b[customer].append(order_id)
print(a == dict(b))
print(b.get("missing"))
print("missing" in b)
print(b["missing"])
print("missing" in b)
```

Expected output:

```text
True
None
False
[]
True
```

`setdefault` evaluates `[]` at every call even if the key exists; `defaultdict` invokes its factory when a missing subscription requires a value. Avoid creating groups merely to inspect whether they exist. `dict(b)` copies the outer dictionary, not its lists. Equality between dictionaries does not check their key iteration order; test order separately when it is a requirement.

### 4.4 Object references and shared mutable buckets

A frequent bug creates one shared list for every key. In this demonstration the first result is intentionally wrong; the second is corrected.

```python
bad = dict.fromkeys(["C1", "C2"], [])
bad["C1"].append("O1")
print(bad)
print(bad["C1"] is bad["C2"])
good = {}
for key in ["C1", "C2"]:
    good[key] = []
good["C1"].append("O1")
print(good)
print(good["C1"] is good["C2"])
```

Expected output:

```text
{'C1': ['O1'], 'C2': ['O1']}
True
{'C1': ['O1'], 'C2': []}
False
```

```text
Wrong: C1 ─┐                    Correct: C1 ──→ [O1]
            ├──→ [O1]
       C2 ─┘                             C2 ──→ []
```

Grouping full dictionaries into newly allocated lists still shares the original record objects unless you deliberately copy them. A shallow `row.copy()` suffices for flat records with immutable values in this lesson, but does not recursively copy nested lists. State your ownership policy before returning grouped objects.

## 5. Aggregation by key

If the only required output is total and count, you do not need to store every record in a bucket. Instead, keep an accumulator per customer. The distinction is between retaining the members and reducing them to a summary. Here assume records are already validated and deduplicated.

```python
pairs = [("C2", 5000), ("C1", 12000), ("C2", 7000), ("C1", 0)]
summary = {}
for customer, amount in pairs:
    if customer not in summary:
        summary[customer] = {"count": 0, "total_paise": 0}
    summary[customer]["count"] += 1
    summary[customer]["total_paise"] += amount
print(summary)
print(sum(item["total_paise"] for item in summary.values()))
```

Expected output:

```text
{'C2': {'count': 2, 'total_paise': 12000}, 'C1': {'count': 2, 'total_paise': 12000}}
24000
```

The total of all groups should equal the sum of accepted order amounts, provided each order contributes to exactly one group. The total count should equal the number of accepted records. This is a conservation check. It is necessary, not sufficient: records could still be allocated to the wrong customers while preserving grand totals. Verify individual groups against an independent expected result as well.

In this exercise, amounts are integer paise. C2's 5000 + 7000 = 12000 paise = 120 rupees. The grand total is 240 rupees. No floating-point arithmetic is necessary. In real systems the currency must also be defined; never add different currencies without a conversion policy. Zero is a valid amount under this contract; use explicit validation, not `if not amount`.

## 6. Deduplication: identity before implementation

### 6.1 Define equivalence

Two rows can be distinct objects while containing the same fields. Two rows can share an order ID while disagreeing on amount. Two customers can have different orders for exactly the same amount. The choice of key and equivalence determines which of these are duplicates.

| Candidate key | Appropriate when | Risk in the order example |
|---|---|---|
| Full immutable value | Removing repeated scalar values | Full record comparison alone misses conflicting IDs |
| Order ID | Order IDs are globally unique in the input domain | Wrong if IDs are reused across stores |
| `(store_id, order_id)` | IDs are unique only within a store | Missing store ID makes the key incomplete |
| Customer ID | Producing distinct customers | Discards legitimate separate orders |
| Amount | Distinct amount values are the requirement | Same-price orders are not duplicates |

Composite keys are tuples of multiple fields. Hashability of a tuple depends on all its contents. A tuple of strings and integers is suitable here; a tuple containing a list is not hashable. Do not convert records to strings or use a raw hash as identity. A string representation may depend on formatting or insertion order, and hash collisions are possible. Validate keys first. Python also treats `True`, `1` and `1.0` as equal dictionary keys; typed domain validation prevents accidental merging of such values. Case conversion, whitespace trimming and Unicode normalization are domain decisions, not automatic identity fixes.

### 6.2 Distinct scalar values: preserving order

```python
values = [4, 2, 4, 1, 2, 0, 0]
seen = set()
unique = []
for value in values:
    if value not in seen:
        seen.add(value)
        unique.append(value)
print(unique)
print(list(dict.fromkeys(values)))
print(sorted(set(values)))
```

Expected output:

```text
[4, 2, 1, 0]
[4, 2, 1, 0]
[0, 1, 2, 4]
```

The set supports membership checking, while the list preserves the first appearance of each accepted value. `dict.fromkeys` builds a dictionary of distinct hashable keys and its iteration order preserves first appearance. `sorted(set(values))` intentionally changes the order to ascending values. `list(set(values))` does not promise first-seen order. Do not rely on the particular order observed in one run.

| Input value | Previously seen? | Output so far |
|---|---|---|
| 4 | No | `[4]` |
| 2 | No | `[4, 2]` |
| 4 | Yes | `[4, 2]` |
| 1 | No | `[4, 2, 1]` |
| 2 | Yes | `[4, 2, 1]` |
| 0 | No | `[4, 2, 1, 0]` |
| 0 | Yes | `[4, 2, 1, 0]` |

For small unhashable values (such as dictionaries), an explicit equality scan against an output list is possible. That approach compares payloads, not business identities, and repeated scanning becomes expensive. Extract a valid hashable business key when available rather than attempting `set(list_of_dicts)`.

### 6.3 Policy choices for repeated IDs

| Policy | Meaning | Appropriate usage and danger |
|---|---|---|
| First wins | Keep first payload for a key | Contract says arrival precedence; can hide later corrections |
| Last wins | Keep last payload for a key | Contract says input is authoritative ordered updates; arrival order may be wrong |
| Exact retry only | Ignore repeated identity with same relevant payload; reject differences | Strong choice for immutable order events |
| Quarantine conflict | Keep conflict evidence separately; define whether whole batch or affected ID is excluded | Partial reports must explicitly disclose exclusions |
| Merge | Apply field-specific rules to combine records | Only with a defined, tested reconciliation contract |

First/last wins are not necessarily mistakes; they must be authorized by requirements. Last arrival is not necessarily newest by event time. A reliable version-based policy requires a version/timestamp and a tie policy, which the example data lacks. A correction or refund might be a separate event rather than an overwrite. Never guess.

```python
rows = [("O2", 50), ("O1", 120), ("O2", 90)]
first = {}
last = {}
for order_id, amount in rows:
    if order_id not in first:
        first[order_id] = amount
    last[order_id] = amount
print(list(first.items()))
print(list(last.items()))
```

Expected output:

```text
[('O2', 50), ('O1', 120)]
[('O2', 90), ('O1', 120)]
```

Updating an existing dictionary value does not move its key to the end. Last-wins values therefore do not automatically appear in last-occurrence order. If your contract requires that order, one approach is to delete the key before reinserting on each occurrence, then explicitly test the order; do not confuse this with timestamp-based recency. Neither example detects conflicts. The integrated lab will reject them instead.

## 7. Sorting: control order explicitly

Sorting rearranges elements according to a comparison or a derived key. It does not remove duplicates, validate data or fix group assignments. `sorted(iterable, key=..., reverse=...)` creates a new list. `list.sort(key=..., reverse=...)` modifies the original list and returns `None`. Both use ascending order by default. A key function receives an element and returns its comparison key; pass the callable, not its result. Python's sort is stable: records whose sort keys compare equal preserve relative input order. The key is evaluated once per element in a successful sort.

```python
rows = [("O3", 70), ("O1", 120), ("O2", 70)]

def amount_key(row):
    return row[1]

ordered = sorted(rows, key=amount_key)
print(ordered)
print(rows)
result = rows.sort(key=amount_key, reverse=True)
print(result)
print(rows)
```

Expected output:

```text
[('O3', 70), ('O2', 70), ('O1', 120)]
[('O3', 70), ('O1', 120), ('O2', 70)]
None
[('O1', 120), ('O3', 70), ('O2', 70)]
```

O3 remains before O2 because they tie on amount. A stable sort does not guarantee the same ordering for different arrival sequences. If the report must break ties consistently regardless of input order, use an explicit secondary key such as a unique order ID. A tuple key `(amount, order_id)` compares amount first, then ID when amounts tie. `reverse=True` reverses the comparison direction for the entire tuple; it is not a per-field direction control. More advanced multi-key sorting and stability are owned by File 08.

```python
rows = [("O3", 70), ("O1", 120), ("O2", 70)]
print(sorted(rows, key=lambda row: (row[1], row[0])))
print(sorted(rows, key=lambda row: (-row[1], row[0])))
print(sorted(["C2", "C10", "C1"]))
```

Expected output:

```text
[('O2', 70), ('O3', 70), ('O1', 120)]
[('O1', 120), ('O2', 70), ('O3', 70)]
['C1', 'C10', 'C2']
```

The negative numeric key gives descending amount while the second field stays ascending. It is appropriate for these bounded integers, not a universal solution for arbitrary types. Strings compare lexicographically, not by the numeric suffix. If the requirement is C1, C2, C10, explicitly define and validate the suffix rule; parsing is a later lesson. Missing keys and heterogeneous incomparable key types can raise errors. Validate or define a missing-value policy rather than relying on accidental ordering.

`sorted` produces a shallow list of references to the same elements; it does not make the records immutable or deeply copy them. `list.sort()` can affect any aliases to that list. Prefer `sorted` for a pure reporting transformation when the original arrival order is needed for audit or replay. Sorting first can change which occurrence first-wins selects, so order the operations deliberately.

### Optional awareness: consecutive grouping is not global grouping

`itertools.groupby` starts a new group whenever the key changes. It is useful with suitably ordered input, not a substitute for dictionary grouping of arbitrary arrivals. Group iterators share the underlying input iterator; consume each group before advancing, or materialize it if needed. Sorting beforehand can cost memory and change arrival order.

```python
from itertools import groupby

pairs = [("C2", "O2"), ("C1", "O1"), ("C2", "O3")]
for key, group in groupby(pairs, key=lambda row: row[0]):
    print(key, list(group))
```

Expected output:

```text
C2 [('C2', 'O2')]
C1 [('C1', 'O1')]
C2 [('C2', 'O3')]
```

This preview does not require advanced iterator mastery. For the main exercise, use dictionaries.

## 8. Guided lab 1 — Build a strict order-processing pipeline

**Difficulty:** Intermediate foundational Python. **Objective:** design an explicit data contract, implement grouping/deduplication/sorting, and verify it independently. **Prerequisites:** Sections 3–7, File 01, functions, dictionaries, sets, loops and assertions. **Associated lesson:** this file.

### 8.1 Requirements and contract

Input is a finite built-in list (maximum 100 records). Every row is a plain dictionary with exactly `order_id`, `customer_id`, `amount_paise`. IDs are nonempty strings of at most 32 characters with no surrounding whitespace; identity is case-sensitive. Amount is a plain integer from 0 through 100,000,000 paise, inclusive. Booleans are not valid integer amounts. This deliberately narrow local contract rejects extra fields and malformed rows; it does not claim to cover real orders, cancellations, taxes or refunds. Invalid data and conflicting identities raise `ValueError`. Exceptions are used only as a simple failure signal; exception-handling depth belongs to later curriculum. Return no partial report on failure and never alter input.

Identity: `order_id` is globally unique within the batch's domain. Payload: `(customer_id, amount_paise)`. Retain the first occurrence of an identity, count later identical retries, and reject a conflicting payload even if the customer or amount alone differs. Do not silently drop malformed rows. Sort the final customer report lexicographically by `customer_id`; accepted records preserve first-seen order. Group records in first-seen customer order, retaining order IDs in each group. Use fresh flat dictionary copies for accepted rows so callers cannot mutate original rows through returned records.

Success result is a dictionary with `accepted`, `duplicate_count`, `groups`, `customers`, `total_paise`. `customers` is a list of dictionaries with `customer_id`, `count`, `total_paise`. `groups` maps customer IDs to lists of order IDs. Empty input returns empty structures and zero counts/totals. The program uses no files, external services, personal data or third-party dependencies.

### 8.2 Decomposition and pseudocode

```text
PROCESS(rows):
    enforce batch type and size
    create empty mapping seen and empty list accepted
    duplicates = 0
    for each row with index:
        validate exact schema and values
        extract identity and payload
        if identity is already seen:
            if payload differs: reject entire batch
            otherwise increment duplicates and continue
        remember payload by identity
        append independent flat copy of row
    create empty groups and summaries
    for each accepted row:
        append order ID to its customer's bucket
        add one to count and amount to total
    produce customer summaries sorted by customer ID
    return accepted records, duplicates, groups, sorted summaries, total
```

```text
Start → batch valid? ── no → fail
              │ yes
              ↓
          next row? ── no → group accepted → summarize → sort → return
              │ yes
              ↓
          row valid? ── no → fail
              │ yes
              ↓
          ID seen? ── no → remember + append ──┐
              │ yes                            │
              ↓                                │
          payload equal? ── no → fail           │
              │ yes                            │
              ↓                                │
          increment retries ────────────────────┘
                       return to next row
```

A two-pass implementation makes responsibilities visible: deduplication determines the accepted set, aggregation consumes only that set. It costs an extra traversal but avoids mixing responsibilities while learning. A future one-pass version can accumulate on acceptance, provided its conflict/failure contract still prevents publishing a partial result.

### 8.3 Reference implementation (guided, not an independent assessment answer)

Type the following block into a scratch `orders_lab.py` file. The next two Python blocks depend on this block; append them to the same scratch script in order. Do not add these files to the official curriculum tree. Predict outputs by hand before running.

```python
FIELDS = {"order_id", "customer_id", "amount_paise"}
MAX_ROWS = 100
MAX_AMOUNT = 100_000_000


def validate_order(row, index):
    if type(row) is not dict or row.keys() != FIELDS:
        raise ValueError(f"invalid schema at row {index}")
    for field in ("order_id", "customer_id"):
        value = row[field]
        if (type(value) is not str or not 1 <= len(value) <= 32
                or value != value.strip()):
            raise ValueError(f"invalid {field} at row {index}")
    amount = row["amount_paise"]
    if type(amount) is not int or not 0 <= amount <= MAX_AMOUNT:
        raise ValueError(f"invalid amount at row {index}")


def deduplicate_orders(rows):
    if type(rows) is not list or len(rows) > MAX_ROWS:
        raise ValueError("invalid batch type or size")
    seen = {}
    accepted = []
    duplicates = 0
    for index, row in enumerate(rows):
        validate_order(row, index)
        order_id = row["order_id"]
        payload = (row["customer_id"], row["amount_paise"])
        if order_id in seen:
            if seen[order_id] != payload:
                raise ValueError(f"conflicting order at row {index}")
            duplicates += 1
            continue
        seen[order_id] = payload
        accepted.append(row.copy())
    return accepted, duplicates


def summarize_orders(rows):
    # Preconditions: validated, unique accepted records.
    groups = {}
    summaries = {}
    total = 0
    for row in rows:
        customer = row["customer_id"]
        amount = row["amount_paise"]
        if customer not in groups:
            groups[customer] = []
            summaries[customer] = {
                "customer_id": customer, "count": 0, "total_paise": 0
            }
        groups[customer].append(row["order_id"])
        summaries[customer]["count"] += 1
        summaries[customer]["total_paise"] += amount
        total += amount
    customers = sorted(summaries.values(), key=lambda row: row["customer_id"])
    return groups, customers, total


def process_orders(rows):
    accepted, duplicates = deduplicate_orders(rows)
    groups, customers, total = summarize_orders(accepted)
    return {
        "accepted": accepted,
        "duplicate_count": duplicates,
        "groups": groups,
        "customers": customers,
        "total_paise": total,
    }


sample = [
    {"order_id": "O2", "customer_id": "C2", "amount_paise": 5000},
    {"order_id": "O1", "customer_id": "C1", "amount_paise": 12000},
    {"order_id": "O3", "customer_id": "C2", "amount_paise": 7000},
    {"order_id": "O1", "customer_id": "C1", "amount_paise": 12000},
    {"order_id": "O4", "customer_id": "C1", "amount_paise": 0},
]
report = process_orders(sample)
print([row["order_id"] for row in report["accepted"]])
print(report["duplicate_count"])
print(report["groups"])
print(report["customers"])
print(report["total_paise"])
```

Expected output:

```text
['O2', 'O1', 'O3', 'O4']
1
{'C2': ['O2', 'O3'], 'C1': ['O1', 'O4']}
[{'customer_id': 'C1', 'count': 2, 'total_paise': 12000}, {'customer_id': 'C2', 'count': 2, 'total_paise': 12000}]
24000
```

### 8.4 Walkthrough and invariants

| Arrival | Identity | Seen payload | Decision | Accepted IDs | Retry count |
|---:|---|---|---|---|---:|
| 0 | O2 | absent | accept (C2, 5000) | O2 | 0 |
| 1 | O1 | absent | accept (C1, 12000) | O2, O1 | 0 |
| 2 | O3 | absent | accept (C2, 7000) | O2, O1, O3 | 0 |
| 3 | O1 | (C1, 12000) | identical retry | O2, O1, O3 | 1 |
| 4 | O4 | absent | accept (C1, 0) | O2, O1, O3, O4 | 1 |

At each successful prefix, `seen` contains exactly the unique accepted identities and their payloads. `accepted` contains first occurrences, one per ID, in input order. The prefix length equals `len(accepted) + duplicates`. A conflicting identity cannot extend this valid invariant, so the procedure exits with an error. A malformed row is rejected before membership or payload comparison. The exact-schema comparison works because dictionary key views support set-like equality.

For aggregation, after k accepted records, each group's list contains the correct order IDs from that prefix and each group's count and total match its members. The running total equals the sum of all group totals. Each iteration advances the finite input by one. The final sort changes only the order of summaries. Its keys are unique customer strings, so no tie ambiguity exists in the main report. The accepted list and group lists are not sorted; their original order is part of the contract.

Without deduplication the total would be 5000 + 12000 + 7000 + 12000 + 0 = 36000, overcounting by 12000 paise (120 rupees). Correct total = 24000. Counts are four accepted, one retry, five arrivals. Distinct customers = two. Do not confuse order counts with customer counts.

The returned structures are fresh for each call. The flat accepted copies share immutable strings/integers safely. `summarize_orders` is an internal helper with explicit preconditions; call `process_orders` for unvalidated input. Returning a mutable report is allowed; changing a report afterward can invalidate its own consistency. The caller should not treat modifications as certified reports.

### 8.5 Guided tests: normal, boundary, conflict and ownership

First write expected values from the problem statement; avoid generating expectations with the same function under test. This block depends on Section 8.3 and tests explicit outputs, not only counts. Run normally (not with `-O`, which may remove assertions). The test helper catches only the documented failure type; unexpected exceptions should fail the exercise.

```python
from copy import deepcopy


def expect_rejection(rows):
    before = deepcopy(rows)
    try:
        process_orders(rows)
    except ValueError:
        assert rows == before
        return
    raise AssertionError("expected rejection")


before = deepcopy(sample)
actual = process_orders(sample)
assert actual["duplicate_count"] == 1
assert actual["accepted"] == [sample[0], sample[1], sample[2], sample[4]]
assert list(actual["groups"]) == ["C2", "C1"]
assert actual["groups"] == {"C2": ["O2", "O3"], "C1": ["O1", "O4"]}
assert actual["customers"] == [
    {"customer_id": "C1", "count": 2, "total_paise": 12000},
    {"customer_id": "C2", "count": 2, "total_paise": 12000},
]
assert actual["total_paise"] == 24000
assert actual["duplicate_count"] + len(actual["accepted"]) == len(sample)
assert sample == before
actual["accepted"][0]["amount_paise"] = 1
assert sample == before
assert process_orders(sample)["total_paise"] == 24000
assert process_orders([]) == {
    "accepted": [], "duplicate_count": 0, "groups": {},
    "customers": [], "total_paise": 0,
}
assert process_orders([sample[4]])["total_paise"] == 0
assert process_orders([sample[0]] * 100)["duplicate_count"] == 99
expect_rejection([sample[0]] * 101)
expect_rejection(sample + [dict(sample[0], amount_paise=9000)])
expect_rejection(sample + [dict(sample[0], customer_id="C3")])
expect_rejection([dict(sample[0], amount_paise=True)])
expect_rejection([dict(sample[0], amount_paise=-1)])
expect_rejection([dict(sample[0], order_id=" ")])
expect_rejection([{"order_id": "O1"}])
print("Guided checks passed")
```

Expected output:

```text
Guided checks passed
```

### 8.6 Conflict drill and deliberate bug detection

The following block depends on Sections 8.3–8.5. It demonstrates an unsafe shortcut and contrasts it with the strict implementation. Do not replace the strict function with this faulty example. Predict why a test checking only accepted count would fail to detect the error.

```python
def unsafe_first_wins(rows):
    seen = set()
    accepted = []
    for row in rows:
        if row["order_id"] not in seen:
            seen.add(row["order_id"])
            accepted.append(row.copy())
    return accepted


conflict = [sample[0], dict(sample[0], amount_paise=9000)]
print(len(unsafe_first_wins(conflict)))
try:
    process_orders(conflict)
except ValueError as error:
    print(error)
```

Expected output:

```text
1
conflicting order at row 1
```

A first-wins implementation that ignores all repeated keys may return a plausible report with no visible error. It is wrong for the strict policy because it suppresses a conflicting amount. The correct check requires payload comparison and rejection. An independently written negative test must fail against that unsafe behavior, not merely check that duplicates disappear.

**Lab deliverables:** own scratch code, handwritten trace, expected/observed output, test table, explanation of rejection and copying, one defect diagnosis and an independently implemented variation. **Acceptance:** all stated cases pass, input remains unchanged, conflict is rejected, exact output ordering holds, no AI assistance during the independent variation. No permanent project implementation or official gate is implied.

## 9. Guided lab 2 — Separate grouping and ordering decisions

**Difficulty:** Beginner–intermediate. **Objective:** compare group order, member order and display order. **Prerequisites:** Sections 4 and 7, lists and dictionaries. **Input:** three synthetic `(customer, order_id, amount_paise)` tuples with unique IDs. **Output:** first-seen group map and sorted customer totals. **Constraint:** no mutation, no deduplication (IDs already unique), local finite data.

```python
rows = [("C2", "O2", 500), ("C1", "O1", 500), ("C2", "O3", 0)]
groups = {}
totals = {}
for customer, order_id, amount in rows:
    groups.setdefault(customer, []).append(order_id)
    totals[customer] = totals.get(customer, 0) + amount
print(list(groups.items()))
print(sorted(totals.items(), key=lambda pair: (-pair[1], pair[0])))
```

Expected output:

```text
[('C2', ['O2', 'O3']), ('C1', ['O1'])]
[('C1', 500), ('C2', 500)]
```

The total-based report ties on 500; the second key customer ID breaks the tie. The group order is still C2 then C1, and the C2 member order is O2 then O3. Modify the first amount to 600 and write the new expected outputs before running. Then reverse the input and predict which outputs change and why. Test empty input and one zero amount. Do not infer that the underlying records are sorted because the report is sorted.

**Deliverables:** before/after traces and two expected/observed reports. **Acceptance:** correct groups and deterministic tie rule, exact totals, no input mutation; explain why group insertion order changes with reversed arrivals. **Safety:** only scratch data, no file/network side effects.

## 10. Choosing data structures and understanding cost

The next lessons own formal asymptotic notation and detailed data structure selection. Here use operation counts as a preview. Let n be arrivals, u unique IDs and g distinct customers, so 0 ≤ g ≤ u ≤ n (for valid accepted records). Assume bounded-size fields, ordinary hash behavior and small bounded integer arithmetic. The input is already stored and is excluded from auxiliary storage.

| Task | Structure | Approximate cost under model | Trade-off |
|---|---|---|---|
| Check whether a value was seen | List scan | Up to n comparisons per lookup | Works for equality-comparable unhashable values |
| Deduplicate hashable scalar values | Set + list | Expected linear scan over n; O(u) extra keys/output | Preserves first order in list, not set |
| Strict ID/payload checking | Dictionary + accepted list | Expected O(n) time, O(u) extra records/keys | Detects conflicts, stores payload |
| Keep all group members | Dictionary of lists | Expected O(u) time and O(u + g) output | Supports later inspection |
| Counts and totals only | Dictionary of accumulators | Expected O(u) time and O(g) summary storage | Loses individual records |
| Sort g summaries | `sorted` | O(g log g) worst-case comparison growth in CPython, O(g) new list and possible workspace | Gives explicit order |

Hash tables typically make lookup/insertion fast on ordinary data, but the language does not promise constant time for every operation or every key distribution. Resizing, equality costs and collisions matter; pathological cases can degrade performance. List append is typically amortized constant time in CPython. The cost model also omits actual Python object headers, allocation overhead and variable-length integer/string processing. CPython uses an adaptive stable sorting algorithm; already ordered data can require much less work than the worst case. In-place sorting may still use temporary memory.

If n distinct items are deduplicated by repeatedly searching a growing list, the comparisons are 0 + 1 + ... + (n−1) = n(n−1)/2. At n=100 this is 4,950 equality comparisons; at n=200 it is 19,900. A seen-set loop performs one membership check per item and insertion for each new key, not necessarily one machine operation per lookup. Treat the lab cap as a safety limit, and imagine varying it for cost analysis. For the strict algorithm, the overall expected work is O(n + g log g) and additional retained data O(u + g), including the returned report and temporary key mapping. For empty input, constant initialization and return work still occur. The sort model assumes the selected implementation; do not present these estimates as measured runtime or universal guarantees.

If you only need a count and sum, storing entire buckets is unnecessary. However, detecting arbitrary duplicates across the batch still requires remembering identity/payload state (or using an external store). A streaming iterator alone does not bound the memory needed for exact global deduplication. Real systems may define retention windows, durable uniqueness constraints, partitioning and transactional guarantees. Those are later engineering subjects; silently expiring keys would change the contract.

## 11. Common bugs and systematic debugging

| Symptom | Likely cause | Diagnostic and correction |
|---|---|---|
| Multiple customers share the same orders | Aliased bucket list | Compare object identity; allocate one list per key |
| Legitimate orders missing | Dedup key is customer or amount | Inspect identities against contract; use order ID |
| Conflicting amount silently accepted | First/last wins used without authorization | Add same-ID/different-payload rejection test |
| Unexpected group created | `defaultdict` subscription on missing key | Inspect membership first or use `get` |
| Report order varies | Relied on set iteration or unspecified ties | Assert ordering; use explicit sort key |
| Report becomes `None` | Assigned result of `list.sort()` | Use `sorted` or mutate only a deliberate local list |
| Zero amount rejected | Truthiness check used instead of explicit bounds | Test zero and validate type/range |
| Input reordered or changed | In-place sorting or shared record | Snapshot input; use independent copies where needed |
| Grand total too high | Aggregation before retry removal | Trace accepted IDs and contributions |
| Sort raises `TypeError` | Incompatible key types | Validate schema and type or specify explicit policy |

Debugging procedure: reproduce the smallest failing input; write the expected behavior and relevant invariant; print only synthetic keys and intermediate state in the scratch environment; locate the first diverging step; change one cause, not the expected test; rerun the failing test and all prior checks. Verify grouping, deduplication and ordering separately rather than diagnosing only the final total. Avoid mutating a dictionary's key set while iterating over its views; construct a separate output or take a deliberate snapshot if required.

## 12. Independent practice — no complete solutions supplied

Use the following common exercise protocol for all tasks: identify input/output, write a pseudocode plan and one trace, write normal and edge expectations before implementation, run locally with at most 100 synthetic rows, record results and any corrections. No external data, network, credentials or package installation. Use ordinary Python 3.12-compatible constructs, standard library only, and fresh scratch files. Each exercise is associated with this lesson; prerequisites are Sections 3–8 unless specified. Submit your code, expected and observed results, independent test cases and a brief explanation of complexity and trade-offs. Do not view AI-generated implementations until you have submitted your own attempt. Assertions are learning checks, not runtime validation.

### Exercise 1 — Stable distinct values

**Difficulty:** Beginner. **Goal:** implement first-occurrence uniqueness with `set` and list. **Input:** a list of plain integers; **output:** a new list of unique integers in first-seen order. Do not sort or mutate input. For `[0, 3, 0, -2, 3]`, expect `[0, 3, -2]`; empty input gives `[]`. Add all-identical and already-unique cases. **Hint:** store membership separately from output. **Acceptance:** exact order, no duplicates, all distinct input values represented, input unchanged. Explain why set iteration does not satisfy the contract.

### Exercise 2 — Group support tickets

**Difficulty:** Beginner–intermediate. **Goal:** build independent groups of ticket IDs by team, using only prevalidated pairs of strings. **Input:** `[("ops", "T1"), ("data", "T2"), ("ops", "T3")]`; **output:** `{"ops": ["T1", "T3"], "data": ["T2"]}`. Preserve group and member arrival order; do not deduplicate. Compare explicit loop and `defaultdict` approaches. Test empty input, interleaved keys and repeated pair. **Acceptance:** identical results including key order, total membership equals input length, buckets independent. Explain when summary counts would be sufficient instead.

### Exercise 3 — Composite identity and conflicting readings

**Difficulty:** Intermediate. **Goal:** deduplicate synthetic sensor readings using `(device_id, sequence_number)` as identity. **Input:** list of triples `(str, int, int)` representing device, sequence and temperature in tenths of a degree; assume validated fields, nonnegative sequence and finite list. **Output:** first-occurrence list and retry count; reject conflicting readings with `ValueError`. `[("D1", 1, 200), ("D2", 1, 210), ("D1", 1, 200)]` yields the first two triples and retry count 1. Appending `("D1", 1, 201)` must reject. Test empty input, distinct devices with same sequence, late conflict, and input preservation. **Hint:** compare payloads in a mapping keyed by both identity fields. **Acceptance:** no merging across devices; identical retry counted; conflict rejected. Draw the state after each input.

### Exercise 4 — Sorting and tie policy

**Difficulty:** Intermediate. **Goal:** sort prevalidated `(item_id, score)` tuples by descending integer score, then ascending unique ID; return a new list. Input `[('B', 5), ('C', 8), ('A', 5)]` yields `[('C', 8), ('A', 5), ('B', 5)]`. Test zero and negative scores, all ties and empty input. First implement a readable key function, then optionally use a lambda. **Acceptance:** exact order, same records, input unchanged, deterministic output for permuted arrivals because IDs are unique. Explain why reversing a two-field ascending sort is not equivalent.

### Exercise 5 — Debugging and verification challenge

**Difficulty:** Intermediate. **Goal:** detect and fix an incorrect grouping/aggregation implementation without changing the requirements. The following intentionally faulty function accepts prevalidated pairs `(customer, amount_paise)` representing already unique orders. Its required output is a dictionary of separate lists of amounts in arrival order.

```python
def broken_groups(pairs):
    groups = dict.fromkeys([customer for customer, amount in pairs], [])
    for customer, amount in pairs:
        groups[customer].append(amount)
    return groups
```

Input `[('C1', 5), ('C2', 8), ('C1', 0)]` should yield `{'C1': [5, 0], 'C2': [8]}`. Write an assertion against the intended output before fixing the bug. Trace references and propose a minimal correction. Test empty input, one group and independent group mutation. **Acceptance:** original test detects faulty code, corrected code passes unchanged tests; explain the cause rather than merely replacing it with AI code. This block defines the defect only; do not interpret it as a correct reference implementation.

## 13. Integrated independent mini-project — Model-evaluation event summary

This is a lesson-level practice scenario, not the original module project or an actual model evaluation system. **Difficulty:** Intermediate. **Prerequisite:** complete guided labs and Exercises 1–4. An ML team records binary classification outcomes from an evaluation run. Each synthetic tuple is `(run_id, sample_id, predicted_label, actual_label)`. Assume prevalidated tuples, nonempty string IDs and plain integer labels 0/1. Identity is `(run_id, sample_id)`, payload is the pair of labels. Deduplicate exact retries; reject a conflicting prediction or label rather than silently selecting one. Group accepted outcomes by run ID, count examples and correct predictions; return a sorted list of `(run_id, count, correct_count)` plus retry count. Sort by run ID ascending; avoid division for an empty batch. Do not train or run any model.

Input: `[('R2','S1',1,1), ('R1','S1',0,1), ('R2','S1',1,1), ('R1','S2',0,0)]`. Expected summary `[('R1', 2, 1), ('R2', 1, 1)]`, retry count 1. If an additional record has a different run with the same sample ID, it must remain independent. If `('R2','S1',0,1)` is appended, reject. An empty batch returns empty summary and zero retries. R1's accuracy would be 1/2 and R2's 1/1; avoid averaging those ratios to obtain overall accuracy, which is 2/3. These illustrative metrics are not claims about a trained model.

**Design deliverables:** written identity/payload contract, trace, pseudocode, flowchart, small functions, independent hand-derived test matrix (at least eight cases including conflict, permutation, empty input, all retries, zero correct, separate run, unchanged input and tie/order), observed outputs and a one-paragraph resource analysis. **Acceptance:** all exact tests pass; every accepted identity appears once; sum of per-run counts equals accepted count; sum of per-run correct counts matches correct outcomes; sorted report and no mutation; no AI-generated implementation. Explain how adding `model_version` would change identity or payload under different requirements. No official project is being completed here.

## 14. Engineering applications and boundaries

- Software/backend: recognize identical request retries separately from incompatible payloads; production idempotency also requires durable state, request binding and atomicity across concurrency.
- Data engineering: group records for analytical summaries, identify duplicate keys, reconcile conflicts before publishing. A Python batch example is not a warehouse uniqueness guarantee.
- DevOps/SRE: group logs by service and count error categories; repeated log messages may be legitimate separate events, so deduplicate only with a defined event identity.
- ML/MLOps: aggregate evaluation outcomes by model run and detect duplicate sample IDs before computing metrics; dataset leakage and split integrity require additional checks.
- Generative AI and agent systems: group evaluation traces by task and inspect repeated tool events. Never infer that duplicate textual content means a duplicate real-world action.
- Infrastructure: group resource usage by tenant, but include correct tenant and billing-period identity; aggregate only consistent units. Distributed event processing, billing reconciliation, exactly-once effects and retention policies belong to later tracks.

## 15. Safety, reproducibility and AI-assisted verification

Use a local scratch folder that you own, a normal unprivileged user and only the small synthetic fixtures in this lesson. No cloud, tokens, packages, shell automation or personal/customer data are needed. Run Python 3.12 or another instructor-approved compatible interpreter and record the actual version. On Linux/macOS use `python3 --version` and `python3 orders_lab.py`; on Windows use `py -3.12 --version` and `py -3.12 orders_lab.py` if that launcher/version is installed. Otherwise use the already configured `python` command after checking its version. Do not install software as part of this exercise. Run scripts in your scratch folder, not the official repository. Cleanup: remove only your own scratch artifacts after saving evidence; no recursive cleanup commands are necessary.

The examples assume ordinary built-in strings, integers, dictionaries and lists, no concurrent mutation and small finite data. The strict lab applies an explicit cap and bounds before processing. It is not a general-purpose secure ingestion system; production input parsing, byte limits, authentication, privacy, persistence, concurrency and recovery require separate designs. Error messages use a synthetic row index, not raw data. Sorting behavior and insertion-order guarantees apply on the stated Python baseline; no assumption about set iteration order or exact memory sizes is made. Dictionary insertion order is a language guarantee from Python 3.7 onward; the code needs no 3.13-specific feature.

Before requesting AI review, write the contract and your manual implementation, then save expected cases separately. Ask the reviewer to explain the chosen keys, detect silent conflict suppression, identify aliasing and inspect exact ordering. Review every proposed change, reject any change that weakens the conflict policy or deletes tests, verify APIs independently and rerun your own tests. Keep additional tests undisclosed until after implementation. An AI claim that all tests pass is not execution evidence. Do not submit private datasets or secrets to an AI tool. Independently implement one variant and explain why it works without AI.

Evidence record for each practical activity:

| Field | What to record |
|---|---|
| Environment | Interpreter version, OS, command, dependency list (standard library only) |
| Contract | Input shape, identity, payload, conflict and ordering rules |
| Test oracle | Expected result written before execution and how you derived it |
| Observed | Actual stdout/exception and test result, including failures |
| Change | Defect cause, minimal correction, regression result |
| Independence | No-AI attempt, assistance used (if any), independent variation |
| Limitation | What was not tested; do not label simulated or expected data as observed |

## 16. Knowledge assessment and mastery gate

Answer without executing Python first, then verify with small experiments.

1. Why does grouping by customer ID not deduplicate orders?
2. Explain the difference between object identity, business identity and payload equality.
3. Why is a set alone insufficient for strict conflict detection?
4. Predict the effect of a repeated ID with a changed customer but unchanged amount under strict policy.
5. Explain why `dict.fromkeys(keys, [])` shares a list and how to avoid it.
6. What does `defaultdict(list).get(missing_key)` return by default, and does it create a bucket?
7. Explain the difference between `sorted` and `list.sort()` and their copying/aliasing implications.
8. What does sort stability guarantee? When is a secondary key needed?
9. Explain why `list(set(values))` is not a first-seen order contract.
10. State a deduplication invariant and two aggregation checks. Why are grand totals alone insufficient?
11. Why does validation precede deduplication? What happens with `True` versus `1` in dictionary keys?
12. Explain the expected time/memory trade-off between storing all group members and keeping only summaries.

Suggested self-assessment (not a replacement for the approved module gate): score 0 = cannot demonstrate, 1 = with help, 2 = independently correct. Score eight dimensions: identity/payload policy; grouping and ownership; deduplication implementation; sorting/ordering; correct aggregation; edge/negative testing; resource reasoning; independent debugging and defense. Target at least 14/16, with full scores on identity/payload, deduplication, ordering and negative tests. Any silent conflict, incorrect total, hidden mutation, fabricated evidence or inability to explain the code blocks mastery regardless of score. Retry a smaller exercise, re-derive the expected outcome, correct the implementation and perform a fresh no-AI variation before reassessment. Record actual evidence, not anticipated success.

**Next scheduled topic:** `03-big-o-time-and-space-complexity.md` in `SC02-Complexity-Data-Structure-Selection-and-Recursion/`. It formalizes the cost reasoning introduced here. Continue only after meeting learning and curriculum progression requirements.
