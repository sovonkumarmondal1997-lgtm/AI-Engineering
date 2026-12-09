# 01 — Transaction Classifier and Summary

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C01-Programming and Computational Thinking Foundations/`  
**Module:** `03-Control-Flow-and-Iteration/`  
**Location:** `Projects/01-transaction-classifier-and-summary.md`  
**Level:** Beginner integration project · Core · Local-only  
**Study estimate:** 4–7 focused hours, including independent work and remediation; mastery, not elapsed time, determines completion.

## 1. Project overview and engineering problem

Imagine a small internal reporting tool receives a batch of synthetic transaction records. Before an analyst can inspect the batch, the software needs to answer four questions:

1. Which records contain the required data in the correct format?
2. Which valid records fall into each of three mutually exclusive amount categories?
3. How many records and how much valid monetary value belong to each category?
4. Can we reconcile the report with the original input and explain why the algorithm terminates?

Your task is to design, implement, trace and test a deterministic program that answers these questions. A deterministic program produces the same observable result for the same input and rules. The program is a **local educational rule engine**, not a fraud model, a ledger, a risk approval service or a real payment system. The category `ACCEPT` refers only to the lowest synthetic amount band. A record classified as `REVIEW` or `HIGH_REVIEW` is still structurally accepted for reporting; none of these labels authorizes a payment.

### 1.1 Why this problem matters

Business software must distinguish bad records from meaningful records before calculating totals. An incorrect comparison at a threshold, a missing-field error or an accidental skipped iteration can alter a report even when the program runs without crashing. This project develops the habits used in real systems: define a contract, reason about state, implement narrow rules, verify edge cases and retain evidence. It also prepares you for data quality checks in data engineering and machine learning: a training pipeline must know whether records were rejected, how many survived, and what preprocessing did before relying on downstream results.

### 1.2 Learning outcomes

By the end, independently demonstrate that you can:

- derive input and output contracts and a decision table from a problem statement;
- use guarded conditions and an `if`/`elif` chain so an admitted row receives exactly one result;
- safely traverse a finite collection, update counters and accumulate exact integer amounts;
- distinguish a rejected batch from rejected records inside an admitted batch;
- calculate and reconcile counts, amount totals and row positions;
- prove a processed-prefix loop invariant and explain a decreasing termination measure;
- predict execution traces and boundary outputs before running code;
- detect deliberate defects with unchanged tests and restore the correct version;
- make an independent rule change, document it and explain trade-offs without AI assistance.

## 2. Prerequisites and curriculum integration

Complete Module 02 (Python core types, operators, lists, dictionaries, strings, truthiness, identity and type conversion), Module 01's design/correctness work, and the nine Module 03 lessons. The following are the lesson dependencies; follow them in the established order before undertaking the project.

| Lesson | Reuse in this project |
|---|---|
| [01 — Conditionals and guards](../SC01-Conditionals-Boolean-Logic-and-Expressions/01-conditionals-guards-and-boolean-logic.md) | Validate before comparison; reuse the 5,000 and 10,000 thresholds. |
| [02 — Short-circuiting](../SC01-Conditionals-Boolean-Logic-and-Expressions/02-short-circuiting-chained-comparisons-and-conditional-expressions.md) | Prevent unsafe lookups and numeric operations; distinguish zero from missing. |
| [03 — For and while loops](../SC02-Loops-Iteration-Tools-and-Collection-Predicates/03-for-while-loops-and-loop-control.md) | Traverse input and accumulate results. |
| [04 — Iteration tools](../SC02-Loops-Iteration-Tools-and-Collection-Predicates/04-range-enumerate-zip-and-reversed.md) | Track original one-based row positions. |
| [05 — Nested loops and loop control](../SC02-Loops-Iteration-Tools-and-Collection-Predicates/05-nested-loops-break-continue-pass-and-loop-else.md) | Explain why an invalid row must not terminate the whole batch. |
| [06 — Collection predicates](../SC02-Loops-Iteration-Tools-and-Collection-Predicates/06-any-all-and-sorted-in-control-flow.md) | Check keys and reconcile collection-wide properties; understand ordering. |
| [07 — Structural pattern matching](../SC03-Pattern-Matching-and-Assignment-Expressions/07-structural-pattern-matching.md) | Compare shape matching with explicit validation; optional alternative design. |
| [08 — Assignment expressions](../SC03-Pattern-Matching-and-Assignment-Expressions/08-assignment-expressions-and-walrus-operator.md) | Explain why ordinary assignment is clearer in the main algorithm. |
| [09 — Loop correctness](../SC04-Loop-Correctness-and-Trace-Testing/09-loop-termination-invariants-and-basic-trace-tests.md) | Prove conservation, progress and prefix correctness. |

**Diagnostic (before coding):** Predict the label for 4,999, 5,000, 9,999 and 10,000. Explain why `True` must not be admitted as a monetary amount, why `0` is valid, why `all([])` is true, and why `break` is wrong after a rejected row in this contract. Dry-run a three-element list containing a valid row, an invalid row and another valid row. If you cannot do this, revisit the owning lesson. Record the attempt and remediation before advancing.

A small `def`/`return` wrapper is supplied to make repeated verification convenient. This is a bridge to Module 04: think of it as a named operation that receives `transactions` and gives back `report`. You are assessed on the loop and its contract, not advanced function semantics, annotations, fixtures or package design. You may first write the algorithm as a script operating on a local variable, then place it in the supplied wrapper. Formal function design is deferred to Module 04; deep exception recovery, persistence, deployment and data deduplication remain in their owning later lessons and projects.

## 3. Tools, environment and original deliverable

Use an existing trusted Python installation, a text editor, a terminal and a writable personal scratch directory. Python 3.12 is the learning baseline, with Python 3.13 also suitable for the constructs used. Record the interpreter you actually use. No package installation is needed; the implementation and tests use only language built-ins. There is no network or paid compute requirement. A normal laptop with enough memory to run Python and hold a small batch suffices; there is no GPU requirement. The examples assume a conventional local CPython environment.

Run `python --version` (or `python3 --version` on Linux/macOS or `py -3 --version` on Windows if appropriate). Use the same interpreter consistently. Create a new empty scratch directory with your editor or file manager; do not overwrite any existing curriculum or project files. In the commands below, replace `python` with your chosen interpreter command if necessary.

The **original curriculum directory** contains the project brief and its directory index:

```text
03-Control-Flow-and-Iteration/
└── Projects/
    ├── 01-transaction-classifier-and-summary.md
    └── README.md
```

This brief is not one of the ten stage-level repositories. It has no prescribed Python source-file tree of its own. For executing your work, use a separate learner-owned workspace, e.g.:

```text
transaction-classifier-lab/             (scratch workspace only)
├── transaction_classifier.py          (your implementation)
├── test_transaction_classifier.py     (your executable checks)
└── evidence.md                        (your notes and observed results)
```

These scratch filenames are suggested working artifacts, not additions to the curriculum tree. No `.env`, secrets, external dataset, dependencies, service configuration, CI pipeline, installation commands or publishing workflow are needed. All inputs are embedded synthetic objects. Constants in this exercise form the rule configuration; changes require a documented contract revision and new expected results. Do not turn them into command-line parameters until the appropriate later lessons.

## 4. Requirements, assumptions and data contract

### 4.1 Batch admission (FR-01)

The input is an exact built-in Python `list` of at most 1,000 candidate records. An empty list is valid and yields an empty successful report. A tuple, string, dictionary, `None` or other non-list value is not an admitted batch. A list with 1,001 or more entries is not admitted. For either failure, return only `{"status": "BATCH_REJECTED", "reason": ...}` with reason `BATCH_TYPE` or `BATCH_SIZE` respectively. Do not inspect rows or emit a partial report when admission fails. A rejected batch is not the same as an admitted batch containing rejected rows.

This is a narrow contract for synthetic in-memory, ordinary built-in objects. Inputs containing custom Python objects with user-defined methods, concurrent mutation, hostile code, external serialized data, malformed encodings or unbounded streams are outside the project scope. Do not run untrusted Python to create a fixture. External parsing and resource admission before allocation belong to later projects.

### 4.2 Row schema (FR-02)

Every candidate occupies a single physical row position in the list. A valid candidate is an exact built-in `dict` with exactly these two keys, both ordinary strings:

| Field | Type | Valid domain | Example |
|---|---|---|---|
| `transaction_id` | exact `str` | 1–16 ASCII alphanumeric characters, case-sensitive | `"T001"` |
| `amount_minor` | exact `int` | 0–100,000 inclusive | `5000` |

One minor unit represents one hundredth of a fictional reporting currency unit. All amounts must use the same scale. For example, 5,000 minor units = 50.00 units, and 10,000 = 100.00 units. Store and sum the integer minor units directly: do not divide to floating point before summation. No taxes, exchange rates, negative refunds, rounding policy or real currency conversion are in scope. The project uses the earlier lesson's amount bands but introduces a new row schema and batch contract.

`bool` is rejected even though it is a subclass of `int`. The value `0` is a valid amount, not a missing value. Strings such as `"5000"`, floating values such as `5000.0`, and `None` are invalid amounts; do not silently coerce them. IDs must not be trimmed, normalized or converted. A whitespace-only ID, a hyphen, or a non-ASCII letter is invalid. Missing and extra keys are both rejected under this exact-schema contract. IDs are not treated as unique keys for deduplication: repeated IDs represent separate input occurrences for this exercise. Row positions distinguish occurrences. Do not build a dictionary keyed by transaction ID to store row results; that would discard records. Production deduplication and idempotency require a separate explicit policy.

### 4.3 Error precedence (FR-03)

Evaluate row rules in the exact sequence below. The first failed check selects the single rejection reason; subsequent checks for the row are skipped. All rejected rows use label `REJECTED`, with reported amount `None` (never an invented zero or an unvalidated amount).

| Priority | Rule | Rejection reason |
|---:|---|---|
| 1 | Row is not an exact dictionary | `ROW_TYPE` |
| 2 | Row does not have exactly the two required string keys | `ROW_SCHEMA` |
| 3 | ID is not an exact string, has invalid length, or contains characters outside ASCII alphanumerics | `ID_INVALID` |
| 4 | Amount is not an exact integer | `AMOUNT_TYPE` |
| 5 | Amount lies outside the inclusive range | `AMOUNT_RANGE` |

Example: `{"transaction_id": "", "amount_minor": -1}` is rejected with `ID_INVALID`, not `AMOUNT_RANGE`, because ID validation comes first. An invalid row does not stop processing subsequent rows. Do not print raw malformed records in the report.

### 4.4 Classification policy (FR-04)

Only after successful row validation, apply the following exhaustive, mutually exclusive bands:

| Label | Amount in minor units | Illustrative meaning |
|---|---|---|
| `ACCEPT` | 0–4,999 | Low amount band |
| `REVIEW` | 5,000–9,999 | Middle amount band |
| `HIGH_REVIEW` | 10,000–100,000 | High amount band |
| `REJECTED` | Invalid row or fields | No monetary value included in aggregates |

Check the highest threshold first after validation. If you check `>= 5000` first, every amount of 10,000 or more also meets it; an `elif >= 10000` would then be unreachable for those values. The code uses mutually exclusive branch selection, not three separate overlapping `if` statements. The output of classification is a label, not a business authorization.

### 4.5 Report specification (FR-05–FR-07)

For an admitted batch return a dictionary containing:

| Key | Meaning |
|---|---|
| `status` | `"PROCESSED"` (even if every row was rejected) |
| `input_count` | Length of the admitted list |
| `accepted_count` | Number of valid rows in **all three** bands, not just `ACCEPT` |
| `rejected_count` | Number of rejected rows |
| `total_minor` | Sum of all accepted amounts only |
| `categories` | Dictionary in fixed insertion order `ACCEPT`, `REVIEW`, `HIGH_REVIEW`; each maps to `{"count": int, "total_minor": int}` |
| `rows` | List of row result tuples in original order: `(position, label, reason, amount_minor)` |

For valid rows `reason` is `None` and the amount is the original validated integer. For rejected rows `reason` is one of the five error codes, and amount is `None`. Every admitted input occurrence produces exactly one row result with position from 1 to `input_count`. Rejected identifiers and rejected amounts are not emitted. All three categories exist even when their counts are zero; do not omit an empty category. Reports are ordinary Python dictionaries for this lab; JSON serialization or external API schemas are deferred. The deterministic display can simply print the returned dictionary; no formatting library is required.

**Reconciliation requirements (FR-08):**

- `accepted_count + rejected_count == input_count == len(rows)`.
- Category counts sum to `accepted_count`.
- Category amount totals sum to `total_minor`.
- Every row position occurs exactly once in ascending input order.
- Each category's count and total correspond to precisely the accepted rows of that label.
- Each rejected row has a reason and `None` amount; each valid row has `None` reason and a valid integer amount.

The report is not allowed to contain a total built by adding invalid amounts, even if the invalid amount is numeric. It is also not enough to reconcile counts alone: the category counts and amount totals can be incorrect while the grand totals still agree.

### 4.6 Non-functional requirements

| ID | Requirement and measurable outcome |
|---|---|
| NFR-01 | Determinism: two runs with the same ordinary input and rules produce equal reports and the same row/category ordering. |
| NFR-02 | Non-mutation: the original batch and its rows are unchanged after processing. |
| NFR-03 | Termination: at most 1,000 row iterations for an admitted batch, and no row processing for rejected envelopes. |
| NFR-04 | Resource awareness: linear traversal and output storage proportional to admitted rows; no unbounded input, repeated full-batch scan per row, or network calls. |
| NFR-05 | Safety: only synthetic records, no credentials or live financial data, no external actions, no destructive commands. |
| NFR-06 | Maintainability: explicit guard order, named rule constants, straightforward branches, fixed report schema and independently verifiable tests. |
| NFR-07 | Evidence integrity: expected results are recorded before execution; failed tests remain recorded; no AI-produced explanation is counted as learner mastery. |

## 5. Architecture and design before coding

Use a single local operation with the following logical responsibilities. These are steps in one small program, not microservices or classes. Separation of responsibilities is a design idea here; extracting many functions or layers before Module 04 would add unnecessary complexity.

```text
Synthetic list
      |
      v
[Batch admission] -- rejected --> [Return batch error]
      | admitted
      v
[Initialize counters and report]
      |
      v
[More rows?] -- no --> [Return complete report]
      | yes
      v
[Read next row]
      |
      v
[Validate row] -- invalid --> [Count rejection]
      | valid                       |
      v                             |
[Select one amount band]            |
      |                             |
      v                             |
[Update category and totals]        |
      |                             |
      +--> [Append one result] <----+
                    |
                    +--> back to [More rows?]
```

For an empty admitted list, initialization is followed immediately by returning the zero-count report. For a valid record, select its category and update the relevant counters. For an invalid record, increment only the rejected counter. Append exactly one row result on either path, then move to the next row. The checks in the test harness independently reconcile the returned report; they are not substitutes for the implementation's correct state updates.

### 5.1 Pseudocode

```text
IF input is not an exact list: RETURN batch type error
IF length exceeds limit: RETURN batch size error
INITIALIZE categories, counters, total and empty row report
FOR each position and candidate in input order:
    SET reason = no reason; SET amount = no amount
    IF candidate is not a dictionary: reason = ROW_TYPE
    ELSE IF schema is wrong: reason = ROW_SCHEMA
    ELSE IF identifier is invalid: reason = ID_INVALID
    ELSE IF amount type is wrong: reason = AMOUNT_TYPE
    ELSE IF amount is outside allowed range: reason = AMOUNT_RANGE
    ELSE: amount = validated amount
    IF reason exists:
        label = REJECTED; increment rejected count
    ELSE:
        SELECT highest applicable band
        increment accepted count and selected category count
        add amount to selected category total and grand total
    APPEND (position, label, reason, amount)
RETURN complete report
```

Notice why `reason` and `amount` are reset at the beginning of each iteration. Otherwise the previous row's failure or amount can leak into the next row's result. Validation and aggregation are separate phases. Every numeric comparison is reached only after the relevant type check. No `pass` placeholder is allowed in the final classification logic. A `break` after an invalid row would violate conservation. A `continue` could be made correct, but only if the rejection is fully recorded first; the single append point is easier to audit for this project.

### 5.2 State model

Let `n` be the list length, `k` the number of completed iterations, and `A`, `R`, `T` the accepted count, rejected count and accepted amount total. Maintain three category states `(count, total)` and one result list. The input remains fixed. The state transitions for a valid row of amount `x` in category `c` are `A := A + 1`, `T := T + x`, `count[c] := count[c] + 1`, `total[c] := total[c] + x`. For a rejected row, only `R := R + 1` changes among these counters. Both paths append one result, so `k` increases by one.

| State | Initial value | Meaning after k completed rows |
|---|---|---|
| `accepted_count` | 0 | Count of valid occurrences in input prefix |
| `rejected_count` | 0 | Count of invalid occurrences in input prefix |
| `total_minor` | 0 | Sum of accepted amounts in input prefix |
| `categories` | all zero | Count and amount sum of each band in prefix |
| `rows` | empty | Exact sequence of result tuples for input prefix |

## 6. Guided implementation — predict first

### 6.1 Worked synthetic input and dry run

Before running the reference code, calculate the outcome for these records. Copy the input into your scratch evidence, write your predicted row labels and totals, then compare with the worked table.

| Position | ID | Amount | Expected label | Reason |
|---:|---|---:|---|---|
| 1 | T01 | 0 | ACCEPT | — |
| 2 | T02 | 4,999 | ACCEPT | — |
| 3 | T03 | 5,000 | REVIEW | — |
| 4 | T04 | 9,999 | REVIEW | — |
| 5 | T05 | 10,000 | HIGH_REVIEW | — |
| 6 | T06 | `True` | REJECTED | AMOUNT_TYPE |
| 7 | T07 | missing | REJECTED | ROW_SCHEMA |
| 8 | T08 | 100,000 | HIGH_REVIEW | — |
| 9 | T03 | -1 | REJECTED | AMOUNT_RANGE |

Trace table (after each completed iteration):

| k | A | R | T (minor units) | Category counts: low/middle/high |
|---:|---:|---:|---:|---|
| 0 | 0 | 0 | 0 | 0/0/0 |
| 1 | 1 | 0 | 0 | 1/0/0 |
| 2 | 2 | 0 | 4999 | 2/0/0 |
| 3 | 3 | 0 | 9999 | 2/1/0 |
| 4 | 4 | 0 | 19998 | 2/2/0 |
| 5 | 5 | 0 | 29998 | 2/2/1 |
| 6 | 5 | 1 | 29998 | 2/2/1 |
| 7 | 5 | 2 | 29998 | 2/2/1 |
| 8 | 6 | 2 | 129998 | 2/2/2 |
| 9 | 6 | 3 | 129998 | 2/2/2 |

Expected category amounts: 4,999, 14,999, 110,000; their sum is 129,998 minor units (1,299.98 currency units). There are six accepted and three rejected rows, so 6 + 3 = 9. The repeated ID in row 9 is not a duplicate-policy violation; the negative amount is the reason for rejection. The high-band row following invalid records demonstrates that processing continues after rejection.

### 6.2 Build in checkpoints

1. Start with the batch envelope checks and empty report. Test an empty list and a non-list before adding the loop.
2. Add a loop using `enumerate(transactions, start=1)`. Print positions temporarily to demonstrate traversal; remove the diagnostic after checking it.
3. Add row guards in priority order. Use an invalid row followed by a valid one. Check that each reaches the common append point.
4. Add the three amount bands. Predict adjacent threshold results before running them.
5. Add category and grand totals; validate them against the worked trace, not only against each other.
6. Add the full returned report and run the unchanged acceptance table. Diagnose discrepancies at the earliest wrong state rather than editing the expected output.

### 6.3 Reference implementation

Attempt your own version from the contract before looking at the complete version. Save the following block as `transaction_classifier.py` in your scratch workspace. The constants are the local rule configuration. The function wrapper lets the test script call the same operation repeatedly. It performs no printing or external actions itself.

```python
MAX_ROWS = 1_000
MAX_AMOUNT = 100_000
REVIEW_THRESHOLD = 5_000
HIGH_THRESHOLD = 10_000


def classify_batch(transactions):
    if type(transactions) is not list:
        return {"status": "BATCH_REJECTED", "reason": "BATCH_TYPE"}
    if len(transactions) > MAX_ROWS:
        return {"status": "BATCH_REJECTED", "reason": "BATCH_SIZE"}

    categories = {
        "ACCEPT": {"count": 0, "total_minor": 0},
        "REVIEW": {"count": 0, "total_minor": 0},
        "HIGH_REVIEW": {"count": 0, "total_minor": 0},
    }
    accepted_count = 0
    rejected_count = 0
    total_minor = 0
    rows = []

    for position, candidate in enumerate(transactions, start=1):
        reason = None
        amount = None

        if type(candidate) is not dict:
            reason = "ROW_TYPE"
        elif (len(candidate) != 2
              or not all(type(key) is str for key in candidate)
              or "transaction_id" not in candidate
              or "amount_minor" not in candidate):
            reason = "ROW_SCHEMA"
        else:
            transaction_id = candidate["transaction_id"]
            raw_amount = candidate["amount_minor"]
            if (type(transaction_id) is not str
                    or not 1 <= len(transaction_id) <= 16
                    or not transaction_id.isascii()
                    or not transaction_id.isalnum()):
                reason = "ID_INVALID"
            elif type(raw_amount) is not int:
                reason = "AMOUNT_TYPE"
            elif not 0 <= raw_amount <= MAX_AMOUNT:
                reason = "AMOUNT_RANGE"
            else:
                amount = raw_amount

        if reason is not None:
            label = "REJECTED"
            rejected_count += 1
        else:
            if amount >= HIGH_THRESHOLD:
                label = "HIGH_REVIEW"
            elif amount >= REVIEW_THRESHOLD:
                label = "REVIEW"
            else:
                label = "ACCEPT"
            accepted_count += 1
            total_minor += amount
            categories[label]["count"] += 1
            categories[label]["total_minor"] += amount

        rows.append((position, label, reason, amount))

    return {
        "status": "PROCESSED",
        "input_count": len(transactions),
        "accepted_count": accepted_count,
        "rejected_count": rejected_count,
        "total_minor": total_minor,
        "categories": categories,
        "rows": rows,
    }
```

Read the code line by line. `or` short-circuits, so a non-string identifier is rejected before `len` or string methods are called. The length check is before scanning the characters of an ID. The exact key-count check happens before inspecting keys. The `all` test here checks key types, not whether a field is nonzero. Dictionary lookups for required keys happen only after the structural guard succeeds. `amount = None` on every new row ensures invalid amounts are never propagated into reporting. The nested category dictionaries are constructed independently; do not reuse a single mutable dictionary for all three categories.

Why not use structural pattern matching? Mapping patterns allow extra keys unless additional checks are imposed; this exact-schema contract requires explicit key validation anyway. A guarded `match` implementation could work but is not simpler for three ordered numeric bands. Likewise, a walrus assignment would offer little benefit when each field is read only once. Choose the construct that expresses the requirement most directly, rather than forcing all nine lessons into the reference code.

### 6.4 First execution

In the same scratch directory, create a temporary `demo.py` (or run these lines from the Python interpreter in that directory). It is optional and is not a curriculum-tree artifact.

```python
from transaction_classifier import classify_batch

transactions = [
    {"transaction_id": "T01", "amount_minor": 0},
    {"transaction_id": "T02", "amount_minor": 4999},
    {"transaction_id": "T03", "amount_minor": 5000},
    {"transaction_id": "T04", "amount_minor": 9999},
    {"transaction_id": "T05", "amount_minor": 10000},
    {"transaction_id": "T06", "amount_minor": True},
    {"transaction_id": "T07"},
    {"transaction_id": "T08", "amount_minor": 100000},
    {"transaction_id": "T03", "amount_minor": -1},
]
report = classify_batch(transactions)
for key in ("status", "input_count", "accepted_count", "rejected_count", "total_minor"):
    print(key, report[key])
for label in report["categories"]:
    print(label, report["categories"][label])
for row in report["rows"]:
    print(row)
```

Run `python demo.py` in the scratch directory. Expected output (not an observation of your machine):

```text
status PROCESSED
input_count 9
accepted_count 6
rejected_count 3
total_minor 129998
ACCEPT {'count': 2, 'total_minor': 4999}
REVIEW {'count': 2, 'total_minor': 14999}
HIGH_REVIEW {'count': 2, 'total_minor': 110000}
(1, 'ACCEPT', None, 0)
(2, 'ACCEPT', None, 4999)
(3, 'REVIEW', None, 5000)
(4, 'REVIEW', None, 9999)
(5, 'HIGH_REVIEW', None, 10000)
(6, 'REJECTED', 'AMOUNT_TYPE', None)
(7, 'REJECTED', 'ROW_SCHEMA', None)
(8, 'HIGH_REVIEW', None, 100000)
(9, 'REJECTED', 'AMOUNT_RANGE', None)
```

If the output differs, first check the interpreter and saved file path, then compare the first differing row with the decision table. Do not change the contract to match an incorrect program. Record the failing input and actual output before fixing it. Running `transaction_classifier.py` directly produces no report because that file defines the operation; use `demo.py` or the test script to call it.

## 7. Loop correctness and termination

### 7.1 Preconditions and postconditions

The envelope checks admit a finite, fixed list whose length is at most 1,000. Rows may be malformed ordinary built-in values; being a valid transaction is not a precondition on each row. Assume no concurrent modification and ordinary built-in comparisons and arithmetic complete without external interruption or resource exhaustion. The algorithm does not modify the input.

For every admitted input list, the postcondition is the exact report specified in Section 4: every occurrence has one correctly ordered outcome, every valid row has its unique band, every invalid row has the first applicable reason, and aggregates refer only to accepted rows. For a non-admitted envelope, the postcondition is a two-key rejection result with no partial totals.

### 7.2 Establish a useful invariant

Let `P(k)` denote the first `k` input rows, not their IDs. Let `V(k)` and `J(k)` be the sets of valid and rejected **positions** in that prefix. For each band `c`, let `V_c(k)` be the valid positions whose amounts belong to it. The invariant at the beginning of the next iteration (and after completing the previous one) is:

- `0 <= k <= n` and `len(rows) == k`.
- `rows` contains the exact ordered outcomes for positions 1 through `k`, including correct labels, first rejection reasons and amounts.
- `accepted_count == |V(k)|`, `rejected_count == |J(k)|` and `accepted_count + rejected_count == k`.
- `total_minor` equals the sum of the amounts at positions in `V(k)`.
- For each band `c`, its count equals `|V_c(k)|` and its amount total equals the sum over `V_c(k)`.

The second and last statements matter: count conservation alone would allow a program that classifies every valid transaction into the wrong band. The invariant is a mathematical specification, not merely an `assert` statement or a test result.

**Establishment.** Before the first iteration, `k = 0`. The empty prefix contains zero valid and rejected positions and zero total amount. All three categories have zero counts and totals, and `rows` is empty. Therefore every invariant clause holds.

**Preservation.** Assume the invariant holds after `k < n` rows. The next iteration obtains precisely row `k + 1`. The ordered validation either finds its first failing guard or admits its integer amount. In the rejected case only the rejected counter increases, and a rejection tuple with no amount is appended. In the valid case exactly one band is selected; exactly one category and the accepted counter increase by one, and exactly the validated amount is added to that category and the grand total. A valid tuple is appended. Neither path changes prior row results or the input. Thus the invariant holds for `k + 1`.

**Postcondition.** When the finite list traversal finishes normally, `k = n`. Substituting `n` for `k` in every invariant clause proves the required results for the entire input. This also covers `n = 0`: there are no iterations and the initialized report is correct. The envelope rejection paths return before entering the loop and satisfy their own postcondition.

### 7.3 Termination argument

The nonnegative integer `n - k` is the number of remaining rows. Every completed iteration reduces it by exactly one. The loop uses a finite built-in list iterator and the body has no retry, recursion or unbounded nested loop. The only inner key traversal is reached after checking that the dictionary has exactly two keys. For admitted inputs, normal execution therefore completes after `n` iterations, with `n <= 1000`. Together with the invariant and stated execution assumptions, this establishes total correctness of the specified algorithm. It does not establish immunity from process interruption, arbitrary external input objects or exhausted machine resources.

To debug, record the state immediately after each append. Check the invariant on the smallest failing prefix. If an incorrect counter appears at row 6, investigate row 6's update before changing code for row 9. Do not add an unconditional retry loop to conceal an error. The finite batch limit is an admission rule, not a timeout or a license to return a partial success.

## 8. Testing and verification

### 8.1 Prepare expectations independently

The following tests are the minimum visible acceptance suite. Write down the decision table before running them. Keep a separate copy of the expected results; the classifier must never compute its own expected outcomes. A test case is a specific input plus its independently derived expected behavior. A test oracle is a rule or reference that determines the expected result without relying on the implementation under test.

The suite covers all row-rejection reasons, both envelope errors, the threshold-adjacent values, valid zero, repeated ID occurrences, invalid rows followed by valid ones, empty input, all rejected input, non-mutation, deterministic ordering, and the largest permitted batch. Some extra combinations are left for independent testing. Visible tests are not secret holdouts.

### 8.2 Executable acceptance checks

Save this block as `test_transaction_classifier.py` alongside the implementation. `deepcopy` is a standard-library testing aid that makes an independent snapshot of these ordinary built-in inputs; it is not part of the classifier. `assert` checks an expectation and stops on failure in normal Python execution. Run without `-O` or `-OO`; assertions can be removed in optimized mode. The test runner explicitly rejects that mode. Input validation in the classifier uses ordinary conditions, not assertions.

```python
from copy import deepcopy
from transaction_classifier import classify_batch

if not __debug__:
    raise SystemExit("Run tests without Python optimization")

# Expected row results are literal values derived from the contract.
# Each tuple: candidate, expected label, expected reason, expected amount.
row_cases = [
    ({"transaction_id": "A", "amount_minor": 0}, "ACCEPT", None, 0),
    ({"transaction_id": "A", "amount_minor": 1}, "ACCEPT", None, 1),
    ({"transaction_id": "A", "amount_minor": 4999}, "ACCEPT", None, 4999),
    ({"transaction_id": "A", "amount_minor": 5000}, "REVIEW", None, 5000),
    ({"transaction_id": "A", "amount_minor": 5001}, "REVIEW", None, 5001),
    ({"transaction_id": "A", "amount_minor": 9999}, "REVIEW", None, 9999),
    ({"transaction_id": "A", "amount_minor": 10000}, "HIGH_REVIEW", None, 10000),
    ({"transaction_id": "A", "amount_minor": 10001}, "HIGH_REVIEW", None, 10001),
    ({"transaction_id": "A", "amount_minor": 100000}, "HIGH_REVIEW", None, 100000),
    ({"transaction_id": "A", "amount_minor": 100001}, "REJECTED", "AMOUNT_RANGE", None),
    ({"transaction_id": "A", "amount_minor": -1}, "REJECTED", "AMOUNT_RANGE", None),
    ({"transaction_id": "A", "amount_minor": True}, "REJECTED", "AMOUNT_TYPE", None),
    ({"transaction_id": "A", "amount_minor": False}, "REJECTED", "AMOUNT_TYPE", None),
    ({"transaction_id": "A", "amount_minor": "5000"}, "REJECTED", "AMOUNT_TYPE", None),
    ({"transaction_id": "A", "amount_minor": 5000.0}, "REJECTED", "AMOUNT_TYPE", None),
    ({"transaction_id": "A", "amount_minor": None}, "REJECTED", "AMOUNT_TYPE", None),
    ({"transaction_id": "A"}, "REJECTED", "ROW_SCHEMA", None),
    ({"amount_minor": 0}, "REJECTED", "ROW_SCHEMA", None),
    ({"transaction_id": "A", "amount_minor": 1, "extra": 0}, "REJECTED", "ROW_SCHEMA", None),
    ({1: "A", "amount_minor": 0}, "REJECTED", "ROW_SCHEMA", None),
    (None, "REJECTED", "ROW_TYPE", None),
    ([], "REJECTED", "ROW_TYPE", None),
    ({"transaction_id": "", "amount_minor": -1}, "REJECTED", "ID_INVALID", None),
    ({"transaction_id": "A-B", "amount_minor": 1}, "REJECTED", "ID_INVALID", None),
    ({"transaction_id": "é", "amount_minor": 1}, "REJECTED", "ID_INVALID", None),
    ({"transaction_id": "A" * 16, "amount_minor": 1}, "ACCEPT", None, 1),
    ({"transaction_id": "A" * 17, "amount_minor": 1}, "REJECTED", "ID_INVALID", None),
    ({"transaction_id": 123, "amount_minor": 1}, "REJECTED", "ID_INVALID", None),
    ({"transaction_id": " ", "amount_minor": "bad"}, "REJECTED", "ID_INVALID", None),
]

labels = ("ACCEPT", "REVIEW", "HIGH_REVIEW")
for case_number, (candidate, label, reason, amount) in enumerate(row_cases, start=1):
    batch = [candidate]
    before = deepcopy(batch)
    actual = classify_batch(batch)
    valid = label != "REJECTED"
    expected_categories = {}
    for category in labels:
        expected_categories[category] = {
            "count": 1 if category == label else 0,
            "total_minor": amount if category == label else 0,
        }
    expected = {
        "status": "PROCESSED",
        "input_count": 1,
        "accepted_count": 1 if valid else 0,
        "rejected_count": 0 if valid else 1,
        "total_minor": amount if valid else 0,
        "categories": expected_categories,
        "rows": [(1, label, reason, amount)],
    }
    assert actual == expected, (case_number, actual, expected)
    assert tuple(actual["categories"]) == labels, case_number
    assert batch == before, case_number

# Explicit envelope cases. No row report is allowed on these paths.
envelope_cases = [
    (None, "BATCH_TYPE"),
    ((), "BATCH_TYPE"),
    ({}, "BATCH_TYPE"),
    ("not a batch", "BATCH_TYPE"),
    ([None] * 1001, "BATCH_SIZE"),
]
for batch, reason in envelope_cases:
    assert classify_batch(batch) == {"status": "BATCH_REJECTED", "reason": reason}

# Batch-level examples have independently specified results, including all totals.
empty_categories = {
    "ACCEPT": {"count": 0, "total_minor": 0},
    "REVIEW": {"count": 0, "total_minor": 0},
    "HIGH_REVIEW": {"count": 0, "total_minor": 0},
}
empty_expected = {
    "status": "PROCESSED", "input_count": 0,
    "accepted_count": 0, "rejected_count": 0, "total_minor": 0,
    "categories": empty_categories, "rows": [],
}
assert classify_batch([]) == empty_expected

mixed = [
    {"transaction_id": "R1", "amount_minor": 0},
    {"transaction_id": "R1", "amount_minor": 4999},
    {"transaction_id": "R2", "amount_minor": 5000},
    {"transaction_id": "R3", "amount_minor": 9999},
    {"transaction_id": "R4", "amount_minor": 10000},
    None,
    {"transaction_id": "R5", "amount_minor": 100000},
    {"transaction_id": "R6", "amount_minor": -1},
]
mixed_expected = {
    "status": "PROCESSED", "input_count": 8,
    "accepted_count": 6, "rejected_count": 2, "total_minor": 129998,
    "categories": {
        "ACCEPT": {"count": 2, "total_minor": 4999},
        "REVIEW": {"count": 2, "total_minor": 14999},
        "HIGH_REVIEW": {"count": 2, "total_minor": 110000},
    },
    "rows": [
        (1, "ACCEPT", None, 0), (2, "ACCEPT", None, 4999),
        (3, "REVIEW", None, 5000), (4, "REVIEW", None, 9999),
        (5, "HIGH_REVIEW", None, 10000), (6, "REJECTED", "ROW_TYPE", None),
        (7, "HIGH_REVIEW", None, 100000), (8, "REJECTED", "AMOUNT_RANGE", None),
    ],
}
before = deepcopy(mixed)
assert classify_batch(mixed) == mixed_expected
assert classify_batch(mixed) == classify_batch(mixed)
assert mixed == before

all_bad = [None, {"transaction_id": "B", "amount_minor": -1}]
assert classify_batch(all_bad) == {
    "status": "PROCESSED", "input_count": 2,
    "accepted_count": 0, "rejected_count": 2, "total_minor": 0,
    "categories": empty_categories,
    "rows": [(1, "REJECTED", "ROW_TYPE", None), (2, "REJECTED", "AMOUNT_RANGE", None)],
}

maximum = [{"transaction_id": "SAME", "amount_minor": 100000}] * 1000
maximum_report = classify_batch(maximum)
assert maximum_report == {
    "status": "PROCESSED", "input_count": 1000,
    "accepted_count": 1000, "rejected_count": 0, "total_minor": 100000000,
    "categories": {
        "ACCEPT": {"count": 0, "total_minor": 0},
        "REVIEW": {"count": 0, "total_minor": 0},
        "HIGH_REVIEW": {"count": 1000, "total_minor": 100000000},
    },
    "rows": [(i, "HIGH_REVIEW", None, 100000) for i in range(1, 1001)],
}
assert len(maximum) == 1000 and maximum[0] == {"transaction_id": "SAME", "amount_minor": 100000}

# Reconcile the mixed batch independently from its recorded rows.
result = classify_batch(mixed)
assert len(result["rows"]) == result["input_count"] == len(mixed)
assert result["accepted_count"] + result["rejected_count"] == len(mixed)
assert sum(result["categories"][c]["count"] for c in labels) == result["accepted_count"]
assert sum(result["categories"][c]["total_minor"] for c in labels) == result["total_minor"]
assert [row[0] for row in result["rows"]] == list(range(1, len(mixed) + 1))
for category in labels:
    selected = [row for row in result["rows"] if row[1] == category]
    assert result["categories"][category]["count"] == len(selected)
    assert result["categories"][category]["total_minor"] == sum(row[3] for row in selected)
assert [row for row in result["rows"] if row[1] == "REJECTED"] == [
    (6, "REJECTED", "ROW_TYPE", None), (8, "REJECTED", "AMOUNT_RANGE", None)
]
assert tuple(result["categories"]) == labels
print("PASS: 29 row cases, 5 envelope cases, 4 batch scenarios, reconciliation checks")
```

Run `python test_transaction_classifier.py`. Expected final line:

```text
PASS: 29 row cases, 5 envelope cases, 4 batch scenarios, reconciliation checks
```

A passing line indicates only that these assertions executed successfully against the selected module. Record the interpreter, command, source version and actual exit status. If a test fails, preserve the failure. Read the traceback, identify the earliest wrong decision, correct only the implementation, then rerun the entire suite. Avoid test changes unless a requirement is deliberately revised and the new oracle is independently approved.

### 8.3 Trace tests and mutation exercises

Re-run the mixed batch on prefixes of lengths 0 through 8, compare each result to manually calculated counts, totals and row positions. This checks externally visible prefix behavior; it is not direct instrumentation of the internal loop state. To observe the actual internal state, temporarily add a print immediately after `rows.append`, record the state at that point, compare it with the manual trace, and remove the instrumentation before final acceptance. Re-run the unchanged suite. If you use the worked nine-row batch, compare with the trace in Section 6.1. Use a different batch for your independent attempt.

On a separate scratch copy of the implementation, deliberately introduce **one** defect at a time:

| Mutation | Which test should detect it? |
|---|---|
| Change high-band condition from `>=` to `>` | Amount exactly 10,000 |
| Change the middle-band lower threshold from 5,000 to 5,001 | Amount exactly 5,000 |
| Change exact `int` check to `isinstance(raw_amount, int)` | `True` and `False` |
| Add `break` immediately after incrementing rejected count | Mixed or all-bad batch |
| Replace `total_minor += amount` with `total_minor = amount` | Mixed and maximum batch totals |
| Start enumeration at zero | Any nonempty batch |
| Initialize `amount` only on the first iteration instead of every iteration | Mixed batch after a valid row |
| Remove `MAX_ROWS` check | 1,001-row envelope test |

Do not change tests to accommodate the defect. Record predicted failing case, actual failure and the corrected rerun. If a mutation survives, add a test derived from the contract, preserve the original suite, then rerun. A surviving mutation may expose a weak test suite; a caught mutation is not proof that every conceivable defect has been tested. Do not run deliberately nonterminating code directly: reason on paper or use a bounded simulation as taught in File 09. Restore the original implementation and confirm normal acceptance before continuing.

## 9. Performance, resource and safety considerations

Let `n` be the admitted batch size. Each row is inspected once. The key check iterates at most two keys after the length guard. Valid ID checks scan at most 16 characters. Under ordinary built-in inputs, bounded field lengths and integer sizes in the accepted domain, work is linear in the number of admitted rows; the number of output tuples is `n`. The three category accumulators and counters occupy constant logical auxiliary space; the returned rows require linear space. The caller's input storage is separate and already allocated. If arbitrary huge string keys or huge integer objects are supplied, their representation and hashing/comparison costs must also be accounted for; the row cap is not a byte-level resource admission mechanism. This small educational algorithm makes no wall-clock guarantee. It cannot protect against malicious objects with custom methods, out-of-memory conditions, or external parsing of enormous input. Those are outside the admission assumptions, not solved by this check.

For the stated valid domain, the largest accepted total is 1,000 × 100,000 = 100,000,000 minor units. Counts are bounded by 1,000. Python integers represent those totals exactly. The use of integer minor units avoids binary floating-point rounding in these additions. Report values can be displayed as decimal units later, but never confuse display rounding with the stored amount.

**Optional performance observation:** Record the number of iterations (expected exactly `n`), elapsed time for small batches of 10, 100 and 1,000 synthetic rows, and interpreter and machine context. The timing snippet below is optional; `perf_counter` is a standard-library elapsed-time measurement tool, not a hard deadline. Do not claim a scalability benchmark from one run. Repeat three times and retain the three measurements; compare growth qualitatively, not against a hardware-independent target. The implementation has no additional timing dependency.

```python
from time import perf_counter
from transaction_classifier import classify_batch

for size in (10, 100, 1000):
    batch = [{"transaction_id": "T", "amount_minor": 5000}] * size
    for trial in range(1, 4):
        start = perf_counter()
        report = classify_batch(batch)
        elapsed = perf_counter() - start
        assert len(report["rows"]) == size
        print(size, trial, elapsed)
```

Save to a temporary `measure.py` and run `python measure.py` in the same scratch directory. Expected shape: nine lines with size, trial (1–3), and nonnegative elapsed seconds; the numeric durations depend on the environment. No speedup, latency SLA or throughput guarantee is required for acceptance. The repeated-row input deliberately shares one dictionary; the operation must only read it. Do not alter the implementation to mutate inputs for speed. For a reporting-only use case with very large batches, incremental streaming aggregation could avoid storing every output row but would change the output contract and failure/recovery requirements. That is a later architecture decision.

Safety rules: use synthetic identifiers only, no real account numbers or customer data; use no API keys, live payment endpoints, network or external actions. Keep scratch files outside the curriculum directory. If the program rejects a row, repair the source data in a new fixture rather than silently filling missing amounts or retrying forever. Rejected envelopes require a new valid batch; do not truncate oversized batches silently. An unexpected runtime error is not a valid report: stop, capture the failing synthetic fixture, diagnose locally, and rerun. Avoid catching every exception and returning `PROCESSED` with partial results. Do not publish raw input or private machine paths in portfolio evidence.

## 10. Independent implementation and extension tasks

Complete these without AI-generated code or copying the reference. Close the reference implementation while working. The specification and visible acceptance tests may remain open. Record a prediction and expected output before execution. Use an authorized reviewer for unseen cases if available, but label self-generated cases honestly.

### Task A — Rebuild from requirements (mandatory)

In a fresh scratch script, implement the same contract from the decision table and your own pseudocode. Use simple branches and a finite loop. Run the unchanged visible acceptance suite against your version (keep original tests and reference intact). Explain the validation order, amount reset, category ordering, count reconciliation and termination. Deliver your own code and at least five additional cases: two threshold neighbors, a row with two simultaneous faults, a repeated ID with two valid amounts and an invalid row followed by a valid row. Compute exact outcomes before running. No full solution is supplied for this independent attempt.

### Task B — Change thresholds (mandatory)

Create a new version of the contract with middle threshold 6,000, high threshold 12,000, and maximum amount 80,000. Preserve schema, rejection order, report shape and row limit. Before coding, derive a decision table including -1, 0, 5,999, 6,000, 6,001, 11,999, 12,000, 12,001, 80,000 and 80,001. For a new batch containing 0, 5,999, 6,000, 12,000 and 80,001 with valid identifiers, expect four accepted, one rejected and total 23,999 minor units. Do not change the baseline tests: create a distinct suite for the revised contract and explain why tests for the original thresholds should not pass the new version unchanged. Rerun unchanged baseline tests on the original version to prove that it was preserved.

### Task C — Independent trace and defect recovery (mandatory)

Choose a fresh list of 6–10 mixed rows. Include one zero, one high threshold, one wrong schema, and at least one invalid identifier. Write the exact row outcomes and the before/after state after each row. Introduce a defect that makes the grand total look correct but misclassifies a category (e.g. adjust only the category band threshold). Show why a test checking grand total alone is insufficient. Detect the defect with your independently prepared row and category expectations, restore the implementation and record a full clean rerun.

### Task D — Compare control-flow alternatives (optional depth)

Implement the same admission and output contract using an indexed `while` loop, or use structural pattern matching for the record shape plus explicit guards. Do not introduce advanced classes, external libraries or file parsing. If using `while`, identify the progress update on every path and prove `n - i` decreases; if using `match`, explicitly reject extra keys and Boolean amounts. Compare outputs using unchanged tests. Explain whether the alternate solution is easier to audit. Do not consider a shorter implementation automatically superior.

## 11. Review, deliverables and mastery gate

### 11.1 Requirements traceability

| Requirement | Evidence to submit |
|---|---|
| FR-01 batch admission | Wrong-type and 1,001-entry rejection; valid zero and 1,000-entry boundaries |
| FR-02–03 schema and rejection order | All five row failure codes; a simultaneous-fault case; zero and Boolean differentiation |
| FR-04 bands | Below/at/above both thresholds; maximum and invalid bounds |
| FR-05–07 aggregation and report | Worked batch, fresh batch, all-rejected, repeated IDs, exact ordered output and totals |
| FR-08 reconciliation | Count and amount equations, per-category reconciliation and positional trace |
| NFR-01–03 determinism, non-mutation, termination | Repeated execution, snapshot comparison, proof and bounded iteration evidence |
| NFR-04–06 resource, safety, maintainability | Complexity explanation, local-only setup, manual code review |
| NFR-07 evidence integrity | Pre-execution oracle, failure log, restored test run and no-AI defense |

Submit the scratch implementation, acceptance test script and independent variation scripts/test evidence, your requirements/decision table, one complete trace, proof, observed command results, mutation record and short design decision note. These are learner-owned deliverables, not additional prescribed curriculum files. Keep the reference brief unchanged. Use the applicable approved coding exercise, test plan, code review and completion evidence templates from `00-Shared_Standards_and_Templates/` when available. If they are unavailable, retain the following provisional evidence fields and mark template compliance pending; do not claim formal acceptance without the approved requirements.

| Evidence field | Your record |
|---|---|
| Date, interpreter, OS and source version/hash | |
| Input fixture identifier and synthetic provenance | |
| Requirement and test case IDs | |
| Expected result written before execution | |
| Actual result, command, exit status | |
| First discrepancy, suspected cause, correction | |
| Unchanged-suite rerun and mutation result | |
| Independent variant, reviewer/AI assistance disclosure | |
| Residual limitations and next remediation | |

Do not record secrets, unnecessary local paths or personal financial details. Mark every item `Not assessed`, `Needs remediation` or `Passed` based on observed evidence. Initial status for this brief is **Not assessed**; reading it or copying the implementation does not satisfy the project.

### 11.2 Code review checklist

- [ ] Does the classifier implement the precise decision table and first-failure order rather than an undocumented assumption?
- [ ] Does the envelope guard run before processing rows? Is zero a valid amount? Is `bool` rejected explicitly through the type contract?
- [ ] Is there exactly one result per occurrence, with the original row position, even for repeated IDs?
- [ ] Are category dictionaries independent objects? Are rejected amounts excluded from every amount total?
- [ ] Are validation, classification and aggregation visually distinguishable? Is `if`/`elif` ordering appropriate?
- [ ] Does every execution path through an admitted row reach the append exactly once? Are no unnecessary retries or side effects present?
- [ ] Do tests inspect complete reports, not merely grand totals? Have boundary and failure cases been evaluated without changing the oracle?
- [ ] Are all input data synthetic, local and bounded? Is any performance claim limited to actual measurements?
- [ ] Can you explain every line and change a rule independently?

### 11.3 Mastery verification

Score each area 0 (not demonstrated), 1 (with help or incomplete), or 2 (independent and correct). The suggested project gate requires 2 in every core area; a high total cannot compensate for a failed correctness or safety area. This is a proposed project-level rubric, subordinate to the approved stage completion standard. Mandatory learner tasks A, B and C must be demonstrated, not merely downloaded. If an authorized independent reviewer is unavailable, record self-assessment and any pending independent review rather than inventing sign-off.

| Area | Independent demonstration |
|---|---|
| Specification | Explain input, output, invalid policy, accepted vs. ACCEPT and repeated-ID semantics |
| Implementation | Rebuild working solution and predict threshold behavior |
| Correctness | Prove prefix invariant, normal exit and termination; reproduce a trace |
| Verification | Pass original acceptance cases plus fresh threshold and invalid cases |
| Debugging | Detect at least one meaningful defect with unchanged tests; restore and rerun |
| Adaptation | Implement revised thresholds in separate variant with own expectations |
| Engineering and evidence | Explain resource bounds, safety, limitations and actual execution evidence |

**Hard vetoes:** incorrect classification, incorrect reconciliation, incomplete processing, a crash on an in-contract malformed row, accepting a rejected envelope as success, mutation of input, fabricated evidence, inability to explain the code, or use of live financial data. Any hard veto keeps acceptance pending regardless of other scores. Remediate the owning lesson and perform a fresh independent test. The project does not confer production readiness or establish actual fraud-detection accuracy.

### 11.4 Technical defense questions

1. Why are `accepted_count` and the `ACCEPT` category count different quantities?
2. Why do we not use `if raw_amount:` for validating amounts?
3. If `>= 5000` appears first, what happens at 10,000? Propose the smallest counterexample.
4. Why does an extra key cause rejection here but not automatically in a mapping pattern?
5. Why must `amount` be reset even when the row is malformed?
6. What would change if repeated IDs were instead required to be unique? Who defines the policy?
7. Why does a correct grand total fail to prove correct per-category totals?
8. Explain all clauses of the loop invariant for a rejected row.
9. What proves the loop terminates? Under what assumptions might execution still fail?
10. What is the memory trade-off of returning all row results instead of only aggregate totals?
11. What evidence proves that a deliberately introduced error was detected rather than merely described?
12. Why is a finite list limit not equivalent to a safe external input byte limit?

## 12. Handoff and downstream work

This project establishes the local computational core that later engineering work can reuse. In Module 04, extract a row validator, a classification function and a summarizer with documented contracts; use the same baseline cases to verify behavioral equivalence. In Module 05, revisit collection processing and explicit deduplication semantics. In the later engineering modules, separately introduce persistence, configuration, logging, security, error recovery, packaging and deployment. Do not add those to this exercise solely to make the project appear more advanced.

Use the module project index for navigation and the module completion gate for broader mastery requirements when those scheduled documents are available. The next curriculum artifact is the `Projects/README.md` index, not another implementation task within this brief. Complete the learner project and obtain the applicable acceptance evidence before claiming module mastery.
