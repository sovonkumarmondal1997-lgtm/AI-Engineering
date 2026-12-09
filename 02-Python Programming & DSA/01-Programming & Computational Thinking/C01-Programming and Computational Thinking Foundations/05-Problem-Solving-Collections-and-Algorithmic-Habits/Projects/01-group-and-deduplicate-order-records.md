# Project 01 — Group and Deduplicate Order Records

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C01-Programming and Computational Thinking Foundations/`  
**Module:** `05-Problem-Solving-Collections-and-Algorithmic-Habits/`  
**Location:** `Projects/01-group-and-deduplicate-order-records.md`  
**Level:** Foundational integrated project (independent implementation after all ten lessons)  
**Suggested study/build effort:** 6–10 hours; competency, not elapsed time, determines completion.  
**Target:** Python 3.12, standard library only. No paid services, GPU, external dataset or network required.

## 1. Overview and business problem

Imagine an order-reporting service receives a small list of synthetic order records from another application. A request may have been retried after a temporary communication problem, so the same order can appear more than once. Two genuine orders can also happen to have the same customer and monetary value. An engineer cannot simply discard all equal amounts or all orders belonging to the same customer. Doing so would undercount legitimate purchases. Conversely, aggregating every incoming row would double count retransmissions.

A repeated identity with inconsistent information is more serious than a retry: the engineer has insufficient information to decide which version is correct. Silently selecting the first or last payload hides the inconsistency. A report that looks reasonable may be financially wrong. Your job is to implement a small, deterministic, independently testable in-memory reporting component that detects such conflicts instead of guessing.

This project integrates collection processing, computational thinking, function design, searching, filtering, grouping, deduplication, aggregation, sorting, complexity reasoning and code review. The final program is a bounded educational component, not an accounting, payment-processing or distributed order-management system.

### 1.1 Outcomes

By completing the project independently, you should be able to:

- Translate a business requirement into an explicit data and error contract.
- Distinguish a row occurrence, an order identity, its payload, an exact retransmission and an identity conflict.
- Validate every record before using it in a business calculation, including cancelled records.
- Implement a simple linear-search reference algorithm and a dictionary-backed implementation; explain why a set alone cannot compare payloads.
- Group distinct paid orders by customer and compute exact integer totals.
- Use a deterministic ordering rule without modifying input collections.
- Derive expected results by hand, design regression and negative tests, and compare two implementations on identical data.
- Count identity-lookup work, explain time and auxiliary storage under explicit assumptions, and make a defensible data structure choice.
- Review code for correctness, readability, input ownership and resource safety, and defend an independent change without AI assistance.

### 1.2 Project scope and non-goals

The component accepts an already-created Python list of dictionaries. No file parser, database, web service, GUI, queue broker, threads, cloud deployment, machine learning model, framework, or package installation is required. The preceding regex lesson is a prerequisite at module level; regex is not mandatory for validating this intentionally simple identifier grammar. Ordinary string methods suffice. Do not add an unrequested external input format just to exercise regex. In later modules you will learn structured data ingestion, exception handling, persistence, scalable processing and production reliability separately.

Real order systems may have event versions, transaction isolation, refunds, currencies, duplicate delivery across batches, privacy obligations and auditable reconciliation. This project deliberately models none of those. Here, duplicate tracking is scoped to one function call, an order's payload is immutable within the batch, and cancellation is an existing state, not a new update event.

## 2. Prerequisites and curriculum connections

Complete M02–04 (collections, loops, functions and applicable preceding material), then all ten M05 lessons in their scheduled sequence. Completion requires being able to use the concepts, not merely having read the files. The links below are relative to this project brief's original directory.

| Lesson | What to reuse in the project |
|---|---|
| [01 — Search, count, filter, map and aggregate](../SC01-Collection-Processing-Grouping-and-Deduplication/01-search-count-filter-map-and-aggregate.md) | Linear lookup, visits, counters and accumulators. |
| [02 — Grouping, deduplication and sorting](../SC01-Collection-Processing-Grouping-and-Deduplication/02-grouping-deduplication-and-sorting.md) | Explicit identity/payload policy and grouping. |
| [03 — Big-O time and space complexity](../SC02-Complexity-Data-Structure-Selection-and-Recursion/03-big-o-time-and-space-complexity.md) | Work counts, expected vs worst case, storage. |
| [04 — Choosing data structures](../SC02-Complexity-Data-Structure-Selection-and-Recursion/04-choosing-lists-dictionaries-sets-stacks-and-queues.md) | Lists for scans, dictionaries for lookup, sets for uniqueness. |
| [06 — Recursion basics](../SC02-Complexity-Data-Structure-Selection-and-Recursion/06-recursion-basics.md) | Reason about termination; choose iteration for this flat task. |
| [05 — Comprehensions and readable code](../SC03-Comprehensions-Sorting-and-Readability/05-comprehensions-and-readable-code.md) | Pure projection after validation; avoid side effects in expressions. |
| [08 — Sorting stability, key functions and multiple keys](../SC03-Comprehensions-Sorting-and-Readability/08-sorting-stability-key-functions-and-multiple-keys.md) | Customer and order ID ordering, ties, deterministic output. |
| [09 — Nested comprehensions and when to prefer loops](../SC03-Comprehensions-Sorting-and-Readability/09-nested-comprehensions-and-when-to-prefer-loops.md) | Explicit multi-step validation; readable nested structures. |
| [10 — Common collection bugs and readability review](../SC03-Comprehensions-Sorting-and-Readability/10-common-collection-bugs-and-readability-review.md) | Conflict-safe paid-order reporting, snapshots and regression tests. |
| [07 — Basic parsing and regular expressions](../SC04-Parsing-and-Regular-Expressions/07-basic-parsing-and-regular-expressions.md) | Admission checks, ASCII contracts, structural versus semantic validation. |

**Entry check (without AI):** On paper, use two rows sharing an ID and differing by one field. Explain whether an identity set can determine if they are duplicates. Then write a short loop that collects nonnegative integers from `[-1, 0, 2, 2]` without mutating the source. Predict `[0, 2, 2]` before running it. Explain why an ordinary integer zero is different from missing data and why `True` is not an allowed amount here even though `bool` is a subclass of `int`. If these are difficult, revisit the relevant lesson before implementing the project.

## 3. Environment and original file structure

### 3.1 Tooling and reproducibility

Use a terminal, text editor, local CPython 3.12 and the Python standard library. An ordinary laptop or desktop is sufficient; this workload is limited to 100 small records. The learner should record the actual operating system, interpreter version, commands and exit status. On Windows use `py -3.12` if the Python launcher is available, otherwise use the appropriate installed Python command. On Linux/macOS use `python3.12` if installed. Examples below use `python` as a placeholder for the verified interpreter command; substitute yours consistently. Run with assertions enabled (do not use `-O` or `-OO`).

```bash
python --version
python -c "import sys; print(sys.executable); print(sys.flags.optimize)"
```

The final printed optimization flag must be 0 when executing assertion-based checks. No third-party dependencies or virtual environment are required for this standard-library-only task. A disposable local directory is recommended. Do not modify system files, download unknown packages or run commands suggested by untrusted data.

### 3.2 Original curriculum tree

```text
05-Problem-Solving-Collections-and-Algorithmic-Habits/
└── Projects/
    ├── 01-group-and-deduplicate-order-records.md  (this brief)
    └── README.md                               (project index)
```

This project is specified as a Markdown brief, not a prescribed software repository. Do not add mandatory Python files to the curriculum tree or alter its numbering. For hands-on work, create your own disposable workspace outside the curriculum hierarchy, for example:

```text
order-records-workspace/
├── order_report.py       # your independent implementations
├── verify_report.py     # your checks and the supplied acceptance script
└── evidence.md          # requirements, predictions, review and results
```

These scratch filenames are suggested local deliverables, not new official roadmap entries. No configuration file is needed. Constants (input limit, ID length and amount maximum) can be named in your implementation; changing them changes the declared contract, so do not tune them just to pass tests. Keep optional instrumentation in scratch code or a clearly separated measurement mode. No secrets or personal information are needed.

## 4. Requirements and data contracts

### 4.1 Input model

The public functions receive `rows`, an ordinary built-in `list` of zero to 100 ordinary built-in `dict` records. The list is finite and is not concurrently modified. Each row has exactly four ordinary string keys, and values obey this table. Reject missing, extra, or non-string keys. Do not coerce or trim values, normalize case, guess missing values or silently drop records.

| Field | Type and allowed domain | Meaning |
|---|---|---|
| `order_id` | Plain `str`, 1–20 ASCII alphanumeric characters (`A–Z`, `a–z`, `0–9`) | Global identity within this batch. |
| `customer` | Same identifier grammar; case-sensitive | Customer/group identity. |
| `amount_paise` | Plain `int`, 0 through 1,000,000 inclusive; Boolean excluded | Monetary amount in integer paise. |
| `status` | Plain `str`, exactly `paid` or `cancelled` | Determines contribution to paid report. |

For example `O01` and `O1` are different IDs, `A` and `a` are different customers, and `O-1`, ` A`, `A_1`, Unicode digits and empty strings are invalid. Leading zeroes are preserved as text. An integer `0` is an acceptable amount. `0.0`, `"0"`, `False`, negative numbers and values above 1,000,000 are not. A cancelled record must satisfy the identical schema and amount constraints. The input domain consists of ordinary local Python values; this is not a hardened parser for executable objects or adversarial Python subclasses.

**Monetary unit:** 100 paise equals one rupee. Sum integer paise without using floating-point currency. Do not format currency within the reporting function. A paid order of zero paise contributes one order and zero to the total. A cancelled order contributes zero to paid counts and amounts, regardless of the amount stored in its payload. No taxes, discounts, exchange rates or refunds are inferred.

### 4.2 Identity and duplicate-conflict policy

The identity key is `order_id` alone, globally scoped to the current batch, not `(customer, order_id)` and not the complete row. The payload is the ordered tuple `(customer, amount_paise, status)`. A previously unseen valid identity establishes its payload. For each later occurrence:

| Situation | Behavior |
|---|---|
| Same ID and equal payload | Count one exact retransmission; do not count another order. |
| Same ID and different customer, amount or status | Reject the entire batch with `ValueError`. |
| Different ID with identical payload | Retain as a different legitimate order. |
| Different key insertion order, same valid fields and values | Same logical record; dictionary display order is not payload identity. |
| Missing field or invalid value, even on a repeated ID or cancelled row | Reject; validation comes before identity resolution for that occurrence. |

Neither first-wins on conflict nor last-wins on conflict is allowed. An exact retransmission may be ignored for aggregation only after the complete row passes validation. You must not filter out cancelled rows before validating them and checking their identities. A status change for the same ID is a conflict, not a legitimate transition under this project contract. A different versioned-event contract would require a different design.

### 4.3 Required public function interfaces

Implement two independent entry points in your local `order_report.py`:

- `build_order_report(rows)` — the primary dictionary-backed implementation.
- `build_order_report_scan(rows)` — a simpler reference implementation whose identity search uses an explicit linear scan of previously accepted IDs. Do not use a dictionary or set for identity lookup in this version; dictionaries for output objects/group totals and sets for schema checks are allowed. It must not call the primary implementation or borrow its identity index. Both versions may share a small validator (or implement validation independently) and a clearly documented pure output builder. Sharing validation/output code can hide shared defects; hand-derived expected outputs and negative fixtures are still mandatory.

Both return the exact same public data contract for the same valid input. On invalid input or a conflict they raise `ValueError`, without a partial result, external writes or input mutation. Error message wording is not graded, but use controlled categories and, where relevant, zero-based row positions. Do not include raw order payloads or arbitrary input text in errors. Do not catch unrelated programming failures and pretend they are expected validation errors. The caller may catch `ValueError`, correct its input in a new batch, and retry. No recovery, partial acceptance or implicit correction takes place inside the function.

### 4.4 Output model

For successful input, return a newly allocated dictionary with exactly these six fields. Every count and monetary field is a plain `int` (not a `bool`). All mutable containers in the result are fresh, with no alias to input containers or to another invocation's output. A result must not expose the internal identity index. Dictionary key insertion order is not a contractual part of the output; list ordering is.

| Field | Meaning |
|---|---|
| `unique_orders` | Number of distinct valid order IDs, including cancelled orders. |
| `duplicate_rows` | Number of valid exact retransmission occurrences beyond the first per ID, including cancelled retransmissions. |
| `paid_orders` | Number of distinct valid paid orders. |
| `cancelled_orders` | Number of distinct valid cancelled orders. |
| `total_paise` | Sum of amounts of distinct paid orders only. |
| `customers` | List of customer group dictionaries, ascending by case-sensitive customer ID. |

Every group dictionary has exactly `customer` (identifier), `paid_orders` (count), `total_paise` (sum) and `order_ids` (list of distinct paid order IDs, sorted ascending lexicographically). Only customers with at least one paid order appear. Zero-total paid groups remain present. Order IDs are not sorted as numbers: `O10` precedes `O2`. The list of customer records is sorted independent of arrival order, and the `order_ids` list in each group is also sorted. This creates a reproducible complete report for any permutation of a valid batch. Preserve input order and dictionaries; the required report order is not the input order.

Empty input must return a fresh result with all five numeric fields 0 and `customers: []`. An all-cancelled valid batch has nonzero unique/cancelled counts but no customer rows and no paid total. A conflict never returns an empty report as a substitute for an error.

### 4.5 Reconciliation invariants

For a successful batch with n input occurrences, u unique identities, d exact retransmissions, p paid identities, c cancelled identities, G groups, and total paid paise T:

```text
n = u + d
u = p + c
p = sum(group.paid_orders for every group)
T = sum(group.total_paise for every group)
for each group: group.paid_orders = len(group.order_ids) >= 1
no paid identity appears in more than one group or twice in a group
```

These are necessary, not sufficient: a wrong group or sum can still satisfy some aggregate identities. Also verify the exact content of the report against an independently derived expected result. With the input bounds, the largest possible total is 100 × 1,000,000 = 100,000,000 paise; do not allocate a list of that length or use amounts as indexes.

## 5. Representative dataset and manual oracle

Predict the output on paper before running a program. Use the following synthetic input for your first complete vertical slice.

| Index | `order_id` | `customer` | `amount_paise` | `status` |
|---:|---|---|---:|---|
| 0 | O2 | B | 500 | paid |
| 1 | O1 | A | 0 | paid |
| 2 | O2 | B | 500 | paid |
| 3 | O3 | A | 200 | cancelled |
| 4 | O4 | B | 100 | paid |
| 5 | O5 | B | 100 | paid |
| 6 | O3 | A | 200 | cancelled |
| 7 | O10 | B | 50 | paid |
| 8 | O6 | C | 900 | cancelled |

An exact executable fixture (not the solution):

```python
rows = [
    {"order_id": "O2", "customer": "B", "amount_paise": 500, "status": "paid"},
    {"order_id": "O1", "customer": "A", "amount_paise": 0, "status": "paid"},
    {"order_id": "O2", "customer": "B", "amount_paise": 500, "status": "paid"},
    {"order_id": "O3", "customer": "A", "amount_paise": 200, "status": "cancelled"},
    {"order_id": "O4", "customer": "B", "amount_paise": 100, "status": "paid"},
    {"order_id": "O5", "customer": "B", "amount_paise": 100, "status": "paid"},
    {"order_id": "O3", "customer": "A", "amount_paise": 200, "status": "cancelled"},
    {"order_id": "O10", "customer": "B", "amount_paise": 50, "status": "paid"},
    {"order_id": "O6", "customer": "C", "amount_paise": 900, "status": "cancelled"},
]
print(len(rows))
```

Expected stdout: `9`.

### 5.1 Trace identity resolution

The table describes the intended state, not a required implementation. Complete a similar trace for your own independent fixture later.

| Row processed | Distinct identities so far | Retransmissions | Decision |
|---:|---:|---:|---|
| Start | 0 | 0 | Empty state |
| 0 | 1 | 0 | New O2 |
| 1 | 2 | 0 | New O1 (zero paid amount) |
| 2 | 2 | 1 | Exact O2 retry |
| 3 | 3 | 1 | New O3 (cancelled) |
| 4 | 4 | 1 | New O4 |
| 5 | 5 | 1 | New O5; same amount as O4 but different ID |
| 6 | 5 | 2 | Exact cancelled O3 retry |
| 7 | 6 | 2 | New O10 |
| 8 | 7 | 2 | New O6 (cancelled) |

The seven distinct orders are O2, O1, O3, O4, O5, O10 and O6 in first-seen order. Five are paid and two cancelled. A has one paid order worth 0 paise. B has four paid orders worth 500 + 100 + 100 + 50 = 750 paise. C has no paid order. The expected report is the following exact Python value (dictionary key display order is not graded):

```text
{
    'unique_orders': 7,
    'duplicate_rows': 2,
    'paid_orders': 5,
    'cancelled_orders': 2,
    'total_paise': 750,
    'customers': [
        {'customer': 'A', 'paid_orders': 1, 'total_paise': 0,
         'order_ids': ['O1']},
        {'customer': 'B', 'paid_orders': 4, 'total_paise': 750,
         'order_ids': ['O10', 'O2', 'O4', 'O5']}
    ]
}
```

Reconcile: 9 = 7 + 2; 7 = 5 + 2; 5 = 1 + 4; 750 = 0 + 750. Customer C is omitted from `customers` but O6 is included in the global unique and cancelled counts. The sorted IDs show the difference between string ordering and numeric ordering.

### 5.2 Failure fixture and trace

Append this row to a fresh copy of the nine-row fixture: `{'order_id': 'O3', 'customer': 'A', 'amount_paise': 200, 'status': 'paid'}`. All fields are individually valid. Its payload differs in status from the earlier O3, so both functions must raise `ValueError`. The original ten input occurrences remain unchanged, and no report is returned. A naïve paid-first filter would discard the earlier cancelled O3 and accept the update; that would violate the contract. Repeat the prediction after changing only customer or amount instead of status.

## 6. Architecture and algorithm design

### 6.1 Logical components

This is a small collection pipeline rather than a collection of services. Functions are the component boundary; do not introduce classes, frameworks, a database or elaborate dependency injection just to represent this diagram.

```text
                     caller: finite list of synthetic rows
                                      |
                         batch admission + row validation
                                      |
                         identity resolution (per batch)
                      /                               \
             primary: dictionary               baseline: linear scan
                      \                               /
                       valid distinct identities + retry count
                                      |
                           partition paid / cancelled
                                      |
                     group paid orders, sum/count, collect IDs
                                      |
                          sort customers + group order IDs
                                      |
                         assemble fresh complete report

        Any malformed row or conflict -> ValueError to caller
        Input remains read-only along every path.
```

| Responsibility | Design requirement |
|---|---|
| Batch admission | Validate outer type and count before iteration. |
| Row validation | Check plain type, exact keys, identifier grammar, amount and status. No coercion. |
| Identity index or scan | Compare validated payloads, count retries, reject any conflict. Maintain local state only. |
| Aggregator | Process each distinct paid identity once, allocate one independent group per customer. |
| Report construction | Explicit ordering, correct global and per-group fields, fresh containers. |
| Caller and tests | Own fixtures, predictions, invocation, display, failure handling and evidence. |

A useful validation output is an immutable tuple containing the identity and the payload scalars. Keeping only validated immutable values avoids accidental input aliasing. A list of previously accepted `(order_id, payload)` pairs is suitable for the simple baseline. A dictionary mapping ID to immutable payload is suitable for the primary implementation. For a given customer, store an independent counter, sum and list of paid order IDs. A set can be used for schema keys, membership verification or checking unique output IDs, but cannot alone store and compare the payload associated with each ID. Since identity is global, grouping before identity resolution is dangerous: the same conflicting identity under two customers might otherwise escape detection.

### 6.2 Design pseudocode (requirements-level, not a complete program)

```text
PROCESS(validity not yet known, chosen identity strategy):
    admit batch; establish fresh local state
    for each occurrence in input order:
        validate all fields
        determine whether its identity is already known
        apply the exact retransmission / conflict policy
    after successful identity resolution:
        derive global counts from unique orders
        aggregate paid orders by customer
        order groups and their order IDs according to the output contract
        assemble the result and return it
```

For the scan version, make a search over accepted identities, stop at the first matching ID, and compare the complete payload. If no ID matches, it is new. For the primary version, determine whether the key exists in the index and compare its mapped payload when present. Do not compare entire dictionaries to discover business identity. Do not compare only amounts, and do not use a membership set followed by unconditional deletion of repeated IDs.

### 6.3 Correctness reasoning you must supply

Prove or explain the following in your own words, using an induction-style argument over loop prefixes rather than merely repeating test output.

1. Initially no input has been processed and the identity collection is empty. For every successful prefix, it contains exactly one payload per distinct valid ID and the retry count equals processed occurrences minus distinct identities. Explain why each of the three identity decisions preserves the property or rejects immediately.
2. After validation succeeds, every accepted identity has exactly one status. Explain why each paid order enters exactly one group once, each cancelled order contributes to the cancelled count only, and no new identity appears during aggregation.
3. Sorting alters order but not the multiset of IDs or totals; each required list has an explicit ordering. A different arrival permutation of a conflict-free batch therefore produces equal output.
4. Every loop terminates over finite bounded data; the inner reference scan stops at a found identity or the end of the accepted list. No recursion is required.
5. The function does not change the input, even when a late error occurs. Explain the ownership of all mutable intermediate and returned objects and why mutable group buckets cannot be shared accidentally.

Provide the proof for your actual implementation. A correct argument about a different algorithm does not establish correctness of your code.

## 7. Implementation milestones

Keep a record of the first failing test and its repair. Start with predictions and test cases before implementation; avoid copying a full answer from earlier lessons or an AI tool. These milestones guide decomposition without supplying a complete solution.

| Milestone | Build | Verify before moving on |
|---|---|---|
| M1 — Contract | Write exact input/output/error rules, including status conflicts and zero values. | Hand-compute the nine-row fixture and a cancelled-only example. |
| M2 — Admission | Create the batch and row checks in small testable functions. | Empty input, malformed keys, bool/float, ID length/Unicode, extra fields and cancelled rows. |
| M3 — Reference search | Implement the linear-search identity-resolution strategy and count exact retries. | Repeated identical rows, same payload under distinct IDs, three independent conflict fields. |
| M4 — Reporting | Partition unique rows, group by customer, reconcile and sort. | Full exact reference fixture, empty batch, all cancelled, tied amounts, case-sensitive sorting. |
| M5 — Dictionary index | Replace only identity search with a dictionary-backed strategy in the primary entry point. | Compare with scan and hand-derived expected output. |
| M6 — Robust verification | Add negative/boundary cases, permutations, no-mutation and fresh-output checks. | Execute the supplied script and your own extra tests without optimization. |
| M7 — Complexity and review | Measure lookup-work counts, reason about time/space, review and refactor. | Verify exact outputs before and after changes and reject deliberately faulty variants. |
| M8 — Independent defense | Complete the unseen fixture/change exercise and explain the code manually. | Demonstrate acceptance gates and submit evidence. |

### 7.1 Guided micro-activity — search and grouping primitives

Before integrating, use this unrelated synthetic data (not an order-report implementation). Predict the membership checks and ordered pairs. Observe why the lookup must retain a value and why sorting by a tuple can express a primary and secondary key.

```python
labels = {"X1": ("red", 0), "X2": ("blue", 5)}
print("X1" in labels, labels["X1"] == ("red", 0))
print("X3" in labels)
pairs = [("B", "X2"), ("A", "X3"), ("B", "X10")]
print(sorted(pairs, key=lambda pair: (pair[0], pair[1])))
print(pairs)
```

Expected stdout:

```text
True True
False
[('A', 'X3'), ('B', 'X10'), ('B', 'X2')]
[('B', 'X2'), ('A', 'X3'), ('B', 'X10')]
```

**Independent variation:** change the first lookup payload's numeric value from 0 to 1, and add `("A", "X1")` to `pairs`. Predict the output before running. Then put away this demonstration and implement your own validator and report. This exercise rehearses identity comparison and deterministic sorting, not the complete project algorithm.

### 7.2 Hints (read progressively only if stuck)

- First hint: treat the identity and the payload as separate variables. One validation stage can return scalar values rather than a reference to a mutable input row.
- Second hint: a `dict` maps an identity to exactly one payload; a `list` of accepted pairs allows a manual search. For a successful prefix, a repeat increments a counter but never increases the number of stored identities.
- Third hint: group only after identity resolution succeeds. Create a new group object and a new ID list when a customer is first encountered. Avoid `dict.fromkeys(customers, [])` because the list would be shared.
- Fourth hint: sorting a list of keys or IDs is enough here. Separate sorting and numeric summation. Do not call `.sort()` on the original input or assign its `None` return to your result.
- Fifth hint: if tests fail, reduce the fixture to two records and inspect the identity decision before looking at aggregation. Check that the failure is genuinely due to your code rather than incorrect expected data.

## 8. Testing strategy and acceptance fixtures

Test the business contract, not just implementation details. Two implementations agreeing is useful differential evidence, but neither is an independent oracle if they share the same bug. Hand-written expected reports, rejection fixtures and mathematical reconciliation are essential. Write your own test cases before reading the executable checker below. Add the supplied tests to your workspace as a baseline; do not delete or weaken tests to obtain green output. Use only controlled synthetic records.

### 8.1 Normal, boundary and failure matrix

In this table, `R(id, customer, amount, status)` means an ordinary four-field dict; omitted status is `paid`. For success cases, counts are shown as `(unique, duplicates, paid, cancelled, total_paise)`. A group is shown as `(customer, paid_count, total_paise, sorted_ids)`. Where a row is not valid, the entire call must reject. All success and rejection cases must preserve the input. The executable checker in §8.3 covers these cases or representative variants; add additional fixtures of your own.

| Case | Input / variation | Required result |
|---|---|---|
| A01 | Nine-row fixture in §5 | `(7,2,5,2,750)`; A `(1,0,[O1])`, B `(4,750,[O10,O2,O4,O5])`. |
| A02 | `[]` | `(0,0,0,0,0)`; no groups. |
| A03 | `[R("O1","A",0)]` | `(1,0,1,0,0)`; A `(1,0,[O1])`. |
| A04 | One cancelled row worth 9, repeated | `(1,1,0,1,0)`; no groups. |
| A05 | Same paid row repeated three times | `(1,2,1,0,amount)`; one order ID. |
| A06 | Two different IDs, same customer and amount 5 | `(2,0,2,0,10)`; both IDs retained. |
| A07 | Same ID, different amount | `ValueError`. |
| A08 | Same ID, different customer | `ValueError`. |
| A09 | Same ID, different status (both directions) | `ValueError`. |
| A10 | Cancelled row missing `amount_paise` | `ValueError`, even if other rows valid. |
| A11 | Missing `order_id`, customer or status | `ValueError`. |
| A12 | Extra field or non-string key | `ValueError`. |
| A13 | Amount `True`, `False`, `0.0`, `"0"`, `None`, -1, 1,000,001 | `ValueError` for each. |
| A14 | IDs empty, 21 chars, leading whitespace, hyphen, non-ASCII digits/letters, non-string | `ValueError` for each field and value. |
| A15 | Status not exactly `paid` or `cancelled` | `ValueError` (including wrong type/case/space). |
| A16 | Non-list outer value or non-dict row | `ValueError`. |
| A17 | 100 occurrences of one paid record worth 2 | `(1,99,1,0,2)`; one group and ID. |
| A18 | 101 occurrences | `ValueError`, even if all identical. |
| A19 | 20-char IDs, amount exactly 1,000,000 | Accepted boundary; one paid order. |
| A20 | `O2`, `O10` in same group; `A` and `a` | Lexicographic order; case-sensitive groups. |
| A21 | Same valid record with reversed dictionary field insertion order | Count exact retransmission. |
| A22 | Reversed/rotated input of A01 | Entire report equal to A01. |
| A23 | Modify returned `order_ids`, group dict and outer dict | Input unchanged; next report unaffected. |
| A24 | Invalid final row following valid rows | `ValueError`; no partial output, original unchanged. |
| A25 | Duplicate plus invalid retransmission (e.g., bool amount equals 1) | `ValueError`, not an exact retry. |
| A26 | 100 distinct paid orders of maximum amount | `(100,0,100,0,100000000)`; sorted IDs. |

### 8.2 How to use the verification script

Implement both functions in `order_report.py` in your scratch workspace. Copy the complete block in §8.3 to `verify_report.py` in the same directory. It intentionally imports your code; it is not a replacement for implementing it. Run `python verify_report.py` from that directory. The script uses the standard library and ordinary assertions. Expected outputs were derived separately from the algorithm. A failing assertion is a defect signal, not permission to change the contract or expected answer.

The helper checks ordinary types and exact fields, complete expected value (including ordering), input preservation and independent mutable output containers across calls. A typed snapshot of the ordinary fixture also checks nested container identity and iteration order, so equal-valued replacements or a change from integer 1 to True cannot pass merely through equality. Numeric equality alone is insufficient because `True == 1`. Invalid cases require `ValueError`, not a catch-all exception. The checker also captures stdout/stderr to ensure the component itself does not print diagnostics or partial reports. It assumes the implementation does not perform other external writes; inspect the code for that requirement. Importing your module should not run a demo or perform side effects; use a main guard if you add a local example outside the functions. Run the checker without `-O`; the checker explicitly rejects optimized execution.

### 8.3 Executable baseline acceptance checks (no solution)

```python
from contextlib import redirect_stdout, redirect_stderr
from copy import deepcopy
from io import StringIO

from order_report import build_order_report, build_order_report_scan

if not __debug__:
    raise RuntimeError("Run without -O or -OO")


def R(order_id, customer, amount_paise, status="paid"):
    return {"order_id": order_id, "customer": customer,
            "amount_paise": amount_paise, "status": status}


def G(customer, paid_orders, total_paise, order_ids):
    return {"customer": customer, "paid_orders": paid_orders,
            "total_paise": total_paise, "order_ids": order_ids}


def E(unique, duplicates, paid, cancelled, total, customers):
    return {"unique_orders": unique, "duplicate_rows": duplicates,
            "paid_orders": paid, "cancelled_orders": cancelled,
            "total_paise": total, "customers": customers}


def main_rows():
    return [R("O2", "B", 500), R("O1", "A", 0), R("O2", "B", 500),
            R("O3", "A", 200, "cancelled"), R("O4", "B", 100),
            R("O5", "B", 100), R("O3", "A", 200, "cancelled"),
            R("O10", "B", 50), R("O6", "C", 900, "cancelled")]


def main_expected():
    return E(7, 2, 5, 2, 750, [G("A", 1, 0, ["O1"]),
                                G("B", 4, 750, ["O10", "O2", "O4", "O5"])])


def check_shape(report):
    assert type(report) is dict
    assert set(report) == {"unique_orders", "duplicate_rows", "paid_orders",
                           "cancelled_orders", "total_paise", "customers"}
    for name in ("unique_orders", "duplicate_rows", "paid_orders",
                 "cancelled_orders", "total_paise"):
        assert type(report[name]) is int and report[name] >= 0, name
    assert type(report["customers"]) is list
    for group in report["customers"]:
        assert type(group) is dict
        assert set(group) == {"customer", "paid_orders", "total_paise", "order_ids"}
        assert type(group["customer"]) is str
        assert type(group["paid_orders"]) is int and group["paid_orders"] > 0
        assert type(group["total_paise"]) is int and group["total_paise"] >= 0
        assert type(group["order_ids"]) is list
        assert all(type(value) is str for value in group["order_ids"])
        assert group["paid_orders"] == len(group["order_ids"])


def mutable_ids(value):
    # Traverse only our small, ordinary list/dict fixture or report.
    # Sets returned here contain object identities, not business IDs.
    if type(value) is list:
        result = {id(value)}
        for item in value:
            result.update(mutable_ids(item))
        return result
    if type(value) is dict:
        result = {id(value)}
        for item in value.values():
            result.update(mutable_ids(item))
        return result
    return set()


def input_state(value):
    # Snapshot only ordinary, acyclic synthetic fixtures used in this checker.
    if type(value) is list or type(value) is tuple:
        return (type(value), id(value), tuple(input_state(x) for x in value))
    if type(value) is dict:
        return (dict, id(value), tuple((input_state(k), input_state(v))
                                       for k, v in value.items()))
    return (type(value), value)


def assert_reconciles(rows, report):
    groups = report["customers"]
    assert len(rows) == report["unique_orders"] + report["duplicate_rows"]
    assert report["unique_orders"] == report["paid_orders"] + report["cancelled_orders"]
    assert report["paid_orders"] == sum(g["paid_orders"] for g in groups)
    assert report["total_paise"] == sum(g["total_paise"] for g in groups)
    customer_ids = [g["customer"] for g in groups]
    assert customer_ids == sorted(set(customer_ids))
    all_ids = []
    for g in groups:
        assert g["order_ids"] == sorted(set(g["order_ids"]))
        all_ids.extend(g["order_ids"])
    assert len(all_ids) == len(set(all_ids))


def check_ok(fn, rows, expected):
    rows = deepcopy(rows)
    before = deepcopy(rows)
    state = input_state(rows)
    out, err = StringIO(), StringIO()
    with redirect_stdout(out), redirect_stderr(err):
        result = fn(rows)
        check_shape(result)
        assert result == expected, (fn.__name__, result, expected)
        assert rows == before and input_state(rows) == state, "input mutated"
        assert_reconciles(rows, result)
        assert not (mutable_ids(result) & mutable_ids(rows)), "input alias"
        again = fn(rows)
        check_shape(again)
        assert again == expected and rows == before and input_state(rows) == state
        assert not (mutable_ids(result) & mutable_ids(again)), "cross-call alias"
        # Mutate only the first returned report, not the fixture.
        if result["customers"]:
            group = result["customers"][0]
            group["order_ids"].append("MUTATED")
            group["total_paise"] = -1
            result["customers"].clear()
        result["unique_orders"] = -1
        assert again == expected and rows == before and input_state(rows) == state
        fresh = fn(rows)
        check_shape(fresh)
        assert fresh == expected and rows == before and input_state(rows) == state
        assert not (mutable_ids(fresh) & (mutable_ids(again) | mutable_ids(result))), "cross-call alias"
    assert out.getvalue() == "" and err.getvalue() == "", "unexpected output"


def check_bad(fn, value):
    value = deepcopy(value)
    before = deepcopy(value)
    state = input_state(value)
    out, err = StringIO(), StringIO()
    with redirect_stdout(out), redirect_stderr(err):
        try:
            fn(value)
        except ValueError:
            pass
        else:
            raise AssertionError((fn.__name__, "accepted invalid input", value))
    assert value == before and input_state(value) == state, "rejected input mutated"
    assert out.getvalue() == "" and err.getvalue() == "", "partial output"


def valid_cases():
    main = main_rows()
    big_ids = [f"O{i}" for i in range(100)]
    # Independently specified expected lexicographic order by prefix groups.
    ordered_ids = ["O0"]
    for digit in "123456789":
        ordered_ids.append("O" + digit)
        ordered_ids.extend("O" + digit + tail for tail in "0123456789")
    assert len(ordered_ids) == 100
    return [
        (main, main_expected()),
        ([], E(0, 0, 0, 0, 0, [])),
        ([R("O1", "A", 0)], E(1, 0, 1, 0, 0, [G("A", 1, 0, ["O1"])])),
        ([R("O1", "A", 9, "cancelled")] * 2, E(1, 1, 0, 1, 0, [])),
        ([R("O1", "B", 4)] * 3, E(1, 2, 1, 0, 4, [G("B", 1, 4, ["O1"])])),
        ([R("O2", "A", 5), R("O1", "A", 5)], E(2, 0, 2, 0, 10,
                                                  [G("A", 2, 10, ["O1", "O2"])])),
        ([R("O1", "A", 2)] * 100, E(1, 99, 1, 0, 2, [G("A", 1, 2, ["O1"])])),
        ([R("Z" * 20, "a" * 20, 1_000_000)], E(1, 0, 1, 0, 1_000_000,
                [G("a" * 20, 1, 1_000_000, ["Z" * 20])])),
        ([R("O2", "a", 1), R("O10", "a", 2), R("O1", "A", 0)],
            E(3, 0, 3, 0, 3, [G("A", 1, 0, ["O1"]),
                               G("a", 2, 3, ["O10", "O2"])])),
        ([R("O1", "A", 5), dict(reversed(list(R("O1", "A", 5).items())))],
            E(1, 1, 1, 0, 5, [G("A", 1, 5, ["O1"])])),
        (list(reversed(main)), main_expected()),
        (main[3:] + main[:3], main_expected()),
        ([R(order_id, "A", 1_000_000) for order_id in reversed(big_ids)],
            E(100, 0, 100, 0, 100_000_000,
              [G("A", 100, 100_000_000, ordered_ids)])),
        ([R("O01", "A", 1), R("O1", "A", 1)],
            E(2, 0, 2, 0, 2, [G("A", 2, 2, ["O01", "O1"])])),
    ]


def invalid_cases():
    good = R("O1", "A", 1)
    cases = [
        [good, R("O1", "A", 2)],
        [good, R("O1", "B", 1)],
        [good, R("O1", "A", 1, "cancelled")],
        [R("O1", "A", 1, "cancelled"), good],
        [R("O1", "A", 1, "cancelled"), R("O1", "A", 2, "cancelled")],
        [good, R("O1", "A", True)],
        [R("O1", "A", 0), R("O1", "A", False)],
        [good] * 101,
        None, (), {}, "rows", 42, [None], ["record"], [[]], [42],
        [good, {"order_id": "X", "customer": "A", "status": "cancelled"}],
        main_rows() + [R("O3", "A", 200, "paid")],
        main_rows() + [R("O7", "B", -1, "cancelled")],
    ]
    for field in good:
        row = dict(good)
        del row[field]
        cases.append([row])
    cases.append([{**good, "extra": 1}])
    cases.append([{**good, 1: 2}])
    for amount in (True, False, 0.0, "0", None, -1, 1_000_001):
        cases.append([R("O1", "A", amount)])
        cases.append([R("O1", "A", amount, "cancelled")])
    for field in ("order_id", "customer"):
        for bad_id in ("", "X" * 21, " A", "A ", "O-1", "A_1", "১২৩", "é", 1, None):
            cases.append([{**good, field: bad_id}])
    for status in ("Paid", "paid ", "pending", "", None, True, 1):
        cases.append([{**good, "status": status}])
    return cases


def main():
    good_cases = valid_cases()
    bad_cases = invalid_cases()
    for fn in (build_order_report, build_order_report_scan):
        for rows, expected in good_cases:
            check_ok(fn, rows, expected)
        for value in bad_cases:
            check_bad(fn, value)
        print(f"{fn.__name__}: {len(good_cases)} valid, {len(bad_cases)} invalid passed")
    print("Baseline acceptance checks passed")


if __name__ == "__main__":
    main()
```

If your implementation meets the tested requirements, the final line is `Baseline acceptance checks passed`, with a successful exit status. The count printed by each implementation is the number of fixture entries, not the number of assertions, distinct possible inputs, or proof of universal correctness. The checker intentionally repeats successful calls to test ownership. These baseline tests do not inspect your algorithm's internal lookup strategy, check every possible input, or establish performance. Independent review, work-count measurements and additional tests are still required.

### 8.4 Independent test design (mandatory)

Before running either implementation on your own fixture, create and preserve at least six additional test cases not copied from the supplied checker. Include at least one normal group with multiple genuine orders, one retry of a cancelled row, one conflict that would escape a paid-first filter, one valid zero/leading-zero case, one invalid field and one permutation or output-mutation property. Derive exact outputs or rejection expectations manually. Reuse the helpers if useful, but explain why each case is discriminating. Compare the whole report, not only its grand total. Keep the independently authored fixtures separate from any AI-generated suggestions until after your attempt.

For a generated small-domain comparison, optionally construct all sequences of length 0–4 from three valid base rows (including a retry possibility and a conflicting variant). The number of sequences is `1 + 3 + 9 + 27 + 81 = 121`. Classify expected behavior by inspecting identity/payload relationships, and compare the two functions. This is optional additional bounded evidence, not a substitute for independent explicit oracles. Do not run unbounded generators or deliberately huge inputs.

## 9. Work-count experiment, complexity and resource reasoning

### 9.1 Count actual algorithmic work rather than guessing speed

Instrumentation is a separate scratch activity; it must not change the required six-field report. Make instrumented copies of the identity-resolution logic, or add a local measurement mode to your scratch implementation. Count input visits, linear-scan identity equality comparisons and dictionary membership probes (each `id in index` or equivalent single membership test). If your dictionary strategy uses one different lookup operation (e.g. `get` with an explicit sentinel) instead of membership, label that operation clearly and count it once per occurrence; count extra payload retrievals separately. Do not equate the number of probes with the number of internal hash comparisons, CPU instructions or elapsed time. Also record unique identities, retries and group sorting work descriptively.

Use n distinct paid IDs `O0` … `O(n-1)` all belonging to A and amount 1. Compare counts for n = 0, 1, 10, 20, 50, 100. For the specified append-only scan, each new identity compares against all earlier distinct identities. For the standard dictionary strategy with one membership test per occurrence, there are n membership probes. Expected logical counts:

| n | Scan identity comparisons on all distinct rows | Dict membership probes | Visits for each version |
|---:|---:|---:|---:|
| 0 | 0 | 0 | 0 |
| 1 | 0 | 1 | 1 |
| 10 | 45 | 10 | 10 |
| 20 | 190 | 20 | 20 |
| 50 | 1,225 | 50 | 50 |
| 100 | 4,950 | 100 | 100 |

Derive the scan count from the sum `0 + 1 + ... + (n - 1) = n(n - 1)/2`. Doubling n from 10 to 20 increases comparisons from 45 to 190, not exactly four times because of the lower-order term. The membership-probe count doubles from 10 to 20. Both still visit every row. These are counts of **different operations**, not a speedup ratio.

Now use n repetitions of one paid order. The scan makes `max(0, n - 1)` identity comparisons because there is only one accepted identity to check on each later occurrence. The dictionary version still makes n membership probes under the chosen strategy. For n=100, the expected counts are 99 and 100 respectively, with 1 unique order and 99 duplicates. This explains why a scan need not be quadratic for every input.

The table is a prediction, not evidence that you have measured your implementation. Record actual instrumented counts for both distributions in your evidence file and explain any discrepancy. For n=100 distinct orders, also reconcile `total_paise=100`, `paid_orders=100`, `duplicate_rows=0`. For n=100 repeats with amount 1, total is 1. If your instrumentation is separate, compare its reports with the noninstrumented versions so a faster but incorrect path cannot pass. Do not replace an actual count with the formula and label it measured.

### 9.2 Complexity model

Let n be input occurrences, u distinct IDs, p distinct paid identities, g paid customer groups, and k_i the number of paid IDs in group i. Then `sum(k_i) = p <= u <= n`. Although this lab imposes n ≤ 100, discuss growth as the bound is hypothetically relaxed with similarly bounded scalar fields. The following models assume bounded identifier/amount operations and expected ordinary dictionary/set hashing behavior. They are not universal language-level timing guarantees. Distinctness and early failure affect actual work.

- Admission and validation: one visit per processed row, bounded-size field checks, O(1+n) time for a valid complete batch. Reject over-limit batches before scanning. If identifier lengths were unbounded, account for string lengths and hashing/comparison costs.
- Scan identity resolution: O(1+n u) worst-case comparison work for a batch with u accepted identities; O(n²) worst-case growth when all IDs are distinct. On all-identical input the scan is linear.
- Dictionary identity resolution: expected O(1+n) with normal hashing assumptions, including bounded payload checks; adversarial collisions can degrade lookup performance, so this is not guaranteed constant time per key in all circumstances.
- Aggregation: expected O(1+u+p) time with dictionary grouping, independent of retry count after resolution.
- Ordering: O(g log(g+1) + sum(k_i log(k_i+1)) + 1) worst-case time under bounded comparisons for ordinary CPython sorting; bounded by O(1 + g log(g+1) + p log(p+1)). Sorting all paid IDs globally by `(customer, order_id)` first is another valid design if it produces the same report.
- Combined primary: expected O(1 + n + g log(g+1) + p log(p+1)), where expected refers to hash-table work and sorting uses the stated worst-case model. Do not claim linear total time while sorting arbitrary groups and IDs. The scan version adds its O(nu) search term. Adaptive sorting can do less work on ordered input.
- Auxiliary storage including the returned output: O(1+u+g+p), or O(1+n) in the worst case, for both versions under this component design; store one payload per unique ID, one group per paid customer and one ID occurrence per paid identity. Sorting uses temporary memory. Do not claim in-place sorting has zero auxiliary memory. The input list itself is excluded from auxiliary space; the separately held test snapshots and measurement arrays are not part of the reporting function.

For a concrete trade-off, a dictionary index may use more memory overhead than a list of pairs, but avoids repeated linear searches on typical inputs. A set of IDs is not sufficient to compare payloads. Streaming and partial output could reduce certain memory costs but would change fail-whole-batch semantics and would still require identity state across processed records. This project deliberately limits data size and returns a complete report.

### 9.3 Optional local timing observation

The required performance evidence is logical work counting, not wall-clock profiling. If you choose to time both functions, use exactly the same validated synthetic fixture, measure the function call only (not fixture construction or printing), run multiple repeats with `timeit`, and report interpreter, OS, input size and measurement method. Use a small repeat count, do not mutate data between calls, and verify correctness first. Differences at n ≤ 100 can be dominated by constant overhead. Do not claim that a single measurement proves a complexity class or production throughput. No native memory profile, load test, GPU or paid compute is required.

## 10. Debugging, review and refactoring

### 10.1 Systematic debugging routine

When a test fails, preserve its expected result. Reproduce the failing case, reduce it to the smallest discriminating fixture, inspect local state at each stage, identify the violated invariant, change only the necessary logic and rerun both the failure and the entire suite. Record the root cause and how you know the fix is correct. Do not hide exceptions with `except Exception: return {}`. A passing clean sample is not evidence that malformed rows were handled correctly.

| Symptom | Likely cause | Discriminating check |
|---|---|---|
| Paid total too large | Aggregating all occurrences, not unique IDs | Same paid row repeated three times. |
| Count too small | Deduplicating by amount or customer | O4 and O5 have the same payload but different IDs. |
| Conflict accepted | First/last-wins or incomplete payload comparison | Same ID with each field changed separately. |
| Cancelled record hidden | Filtering before validation/identity checks | Missing amount on cancelled row; cancelled-to-paid conflict. |
| Legitimate zero missing | Using truthiness as validation or filter | Paid zero order must count. |
| Incorrectly accepts bool | `isinstance(amount, int)` without excluding bool | Amount True, False and a repeated valid integer amount. |
| Unpredictable report order | Iterating a set or insertion-order dictionary without explicit ordering | Reverse fixture and compare complete list values. |
| Wrong ordering within group | Numeric parsing or no tie-breaker | O10 before O2; customer A versus a. |
| Mutated input | In-place sort, remove during iteration, direct editing of row | Deep snapshot on success and failure. |
| Cross-customer contamination | Shared group list or mutable default | Two groups; mutate first returned list and inspect other group. |
| Output leak between runs | Global accumulator or cached mutable result | Repeated invocation and output-mutation checks. |

### 10.2 Deliberate regression challenge

After the correct baseline is working, create temporary copies of your implementation in the disposable workspace. Introduce one defect at a time, run a targeted test to show the intended failure, then restore the original and rerun all tests. Do not alter the supplied tests to accept defects. At minimum demonstrate five of the following (the conflict and early-filter defects are mandatory):

1. Ignore any repeated ID without comparing payload; test an amount conflict.
2. Filter out cancelled rows before validation; test a malformed cancelled row or cancelled-to-paid conflict.
3. Deduplicate by `(customer, amount_paise)` instead of identity; test two genuine equal-value orders.
4. Treat false-valued amounts as missing; test zero paid value.
5. Remove explicit customer or order-ID sorting; test a reversed arrival order.
6. Return a previously cached mutable result; test mutation and repeat invocation.
7. Return Boolean counts for an empty or one-order result; test exact output types.

Your mutation evidence should say which test failed, what assertion or rejection signaled the defect, and whether the restored implementation passed. A mutation that causes a syntax error rather than the targeted semantic failure is not evidence of a useful regression test. Keep original source intact and never run destructive shell commands.

### 10.3 Readability and engineering review checklist

Review your own code and then conduct a manual second pass (or ask a peer). Use clear responsibility boundaries, descriptive names (`order_id`, `payload`, `duplicate_rows`), ordinary explicit loops for validation and readable comprehensions only for straightforward output projections. Avoid unnecessary abstraction and nested conditionals. Ensure the reference scan is genuinely a scan, not the primary algorithm renamed. Avoid repeated sorting inside a row loop and rebuilding the entire dictionary on every record. Check that local variables are reinitialized on each invocation. Keep I/O outside the pure reporting functions. Use docstrings to state input/output/error contracts and non-goals. Prefer comments about *why* a decision exists (e.g. validation before filtering) rather than restating obvious syntax.

Write a short review record with severity (`blocking` for incorrect behavior/contract or inadequate critical tests; `improvement` for readability and optional refinements), affected function, concrete example, proposed correction and retest evidence. Refactor only after a correctness baseline exists. At least one change should improve readability without changing output behavior; compare both versions on the same fixtures before and after the change.

## 11. Independent implementation and mastery assessment

This is a project brief, not a solved project. The worked fixture, algorithm-design guidance and verification script are supplied; the two reporting implementations and the work-count instrumentation are your responsibility. Do not copy a previous lab wholesale or obtain a complete AI-generated implementation before attempting the project. The reference implementation may be requested separately for comparison after you have completed an independent attempt.

### 11.1 Independent variation — paid order lookup

After the baseline passes, implement a small additional scratch function `find_paid_order(rows, target_id)` independently, without AI. It must validate the complete batch using the same schema and conflict policy, validate `target_id` using the same ID grammar, and return `None` if the ID is absent or belongs to a cancelled order. If the distinct order is paid, return a fresh four-field dictionary for that exact identity. A malformed target or batch raises `ValueError`. No partial result or mutation is allowed. This extension is not part of the six-field report or the baseline checker. You may reuse your identity-resolution helper; explain why searching only paid rows would hide invalid cancelled conflicts.

Write at least these independent checks: successful paid zero lookup; absent ID; cancelled ID; repeated identical paid row; invalid target; conflicting cancelled ID elsewhere in batch while target is valid; and modifying the returned dict without changing input. Derive the expected output before executing. Explain the cost of building an index for one lookup compared with reusing a validated index for many lookups. Do not invent persistent caching for this exercise.

### 11.2 Fresh business-policy reasoning challenge

Without changing the baseline functions, write a one-page design note explaining what would need to change if the business wanted to accept updates to status. Why is last-wins based only on list order unreliable? What additional field (e.g. a sequence/version with a well-defined scope), conflict/tie policy and tests would you need? How would cancellation affect the report and what should happen for out-of-order delivery? Keep this conceptual; distributed event processing and persistence are beyond this project. Do not claim to have implemented those capabilities.

### 11.3 Oral/written defense

Answer in your own words, then demonstrate with code:

1. What is the identity and what is the payload? Give a valid equal-payload/different-ID counterexample.
2. Why is exact retransmission not the same as a conflict? Why does cancellation not bypass validation?
3. Explain the reference scan's inner-loop invariant and why its worst-case search work is quadratic.
4. Why does a set of IDs not meet the entire contract? What does the dictionary store?
5. Why can two implementations agree and still both be wrong?
6. Why is a stable sort not sufficient to guarantee permutation-independent output when keys tie? What are the ordering rules here?
7. How do your tests distinguish missing data, zero and bool?
8. Show that a failed late record leaves no partial report and does not mutate input.
9. Describe the difference between logical work counts and actual timing.
10. Demonstrate a small independent modification or repair and explain every changed line.

## 12. Safety, privacy and AI-assisted engineering

Use only synthetic identifiers and bounded local fixtures. Never put real customer/order/payment information, tokens or credentials in evidence files or AI prompts. Do not execute text from a row as Python, shell or a query. No `eval`, `exec`, dynamic import of data, unsafe serialization or external side effects are needed. Local input bounds are not a complete security boundary for a production system; real systems need transport limits, authentication, authorization, persistence, privacy controls and more. Validate before filtering, avoid logging raw payloads and keep error text controlled. Do not catch unexpected exceptions just to return a plausible empty result.

AI may be used after the independent design/initial coding attempt to discuss a failing counterexample, request a review or explain a concept. Record which sections were authored independently and which were AI-assisted. Do not accept unreviewed code, delete tests, weaken schema or fabricate benchmark evidence. Before accepting an AI suggestion: inspect every diff, derive a counterexample, run the complete baseline and independent checks, and explain the change without assistance. Preserve a test that fails on a deliberately broken version and passes after restoration. Keep one fresh fixture and the paid-order lookup variation independent of AI. This is skill verification, not a competition in generating code quickly.

## 13. Expected deliverables, operations and evidence

The following are the contents of your own local scratch work, not additional mandatory files in the original project tree. You may submit one evidence document with code excerpts or an equivalent local collection. Keep the original project brief unmodified.

| Evidence | What to include |
|---|---|
| Requirements and design | Identity/payload, input/output and failure contracts, component boundaries and pseudocode; hand-derived main and fresh fixtures. |
| Source code | Both complete independent entry points, small named helpers, documented assumptions, no dependency on an external service. |
| Test evidence | Baseline output/exit status, six independent fixtures, at least five defect-detection checks (two mandatory), successful reruns after repairs. |
| Algorithm analysis | Prefix invariant, aggregation and ordering correctness, scan and dictionary work counts for all listed n and both distributions, space reasoning. |
| Review and refactor | Findings, decisions, changed code, before/after evidence; no unresolved blocking defects. |
| Environment and reproducibility | Actual Python version, OS, commands, dependency declaration, no secrets or private records. |
| Independent assessment | Paid lookup variation and tests, conceptual policy note, defense answers, AI-use record and remaining limitations. |

Suggested evidence template (provisional local format; use your approved shared standards when available):

```text
Project / date / interpreter / OS:
Contract and assumptions:
My original predictions and independent fixtures:
Implementation decisions and function boundaries:
Commands and actual outputs / exit statuses:
Failures, root causes, repairs and reruns:
Measured lookup-work table (input distribution, n, visits, comparisons/probes):
Correctness and complexity reasoning:
Review findings and refactoring evidence:
Independent variation and defense:
AI assistance used (or none):
Limitations / unresolved issues / next remediation:
```

Operational steps: verify the interpreter, run the supplied acceptance script from the workspace, run your independent checks, perform bounded instrumentation, restore any intentional defects, rerun all tests and capture the actual output. Do not mark tests as passed merely because they are specified. If a malformed input is rejected, correct the synthetic fixture separately and retry; the reporting function does not modify it for you. Do not run commands that overwrite unrelated files. No build server, deployment, network, API fee or GPU spend is required.

## 14. Project acceptance and exit criteria

All critical gates below are mandatory; a high score cannot compensate for an incorrect identity contract, hidden conflict, input mutation, untested critical case or inability to explain the implementation. This is the project-level acceptance for this brief, not the separate module completion gate. The subsequent [module completion gate](../completion-gate.md) will integrate project evidence with other learning requirements when available.

| Gate | Observable acceptance evidence |
|---|---|
| Contract | Exact required fields/types/ranges, global ID and payload policy, cancelled semantics, error behavior documented and implemented. |
| Functional correctness | Both functions produce complete exact expected reports, including main fixture and empty/all-cancelled/zero/max-bound cases; sorted groups and IDs; all invariants. |
| Negative behavior | Missing/extra/invalid fields, bool, all three conflict dimensions, cancelled errors, over-limit inputs rejected with ValueError. No partial result or printing. |
| Ownership | Deep snapshots on success/rejection; result containers are fresh; repeated calls independent. |
| Algorithm design | Scan uses explicit linear identity search, primary uses dictionary lookup, grouping uses appropriate local structures; independent explanation. |
| Verification | Supplied checker passes; at least six independently derived additional fixtures pass; at least five targeted defects detected and restored, including conflict and early-filter mutations. |
| Complexity | Correct actual logical counts for both distributions under documented counting conventions; correct analysis of grouping/sorting/storage and assumptions; no unsupported speed claims. |
| Readability and safety | Clear functions, no hidden global mutable state, no unnecessary infrastructure, controlled errors and no external writes, unresolved blocking review findings fixed. |
| Independent mastery | Paid lookup variation and checks, conceptual policy note, and defense performed without AI-generated answers. |
| Reproducibility | Environment, commands, outputs and limitations recorded accurately; reproducible local run. |

A provisional rubric for self-review (not a replacement for approved shared assessment standards): contract and correctness 35 points, testing and failure handling 25, algorithm/complexity 15, ownership/readability/safety 15, independent defense and reproducibility 10. Suggested target: at least 85/100 **and** every mandatory gate satisfied. If any gate fails, the project remains incomplete even with an otherwise high score. Repair the relevant owning lesson gap, repeat the failing test, rerun the full suite, and reassess. No claim of learner completion or production readiness follows from reading this file alone.

## 15. Completion and next learning boundary

When you can independently derive the expected grouping, distinguish exact duplicates from conflicts, implement and compare the two algorithms, produce ordered and reconciled totals, reject invalid batches without mutation, explain complexity and supply the required evidence, you have demonstrated the intended module-project competencies within this bounded task. Keep the project evidence for later review. The project index [`README.md`](README.md) and module-level documentation/assessment files are separate scheduled entries; this brief does not replace them or authorize advancing without the applicable completion checks.
