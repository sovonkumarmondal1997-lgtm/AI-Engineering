# Module 05 — Completion Gate

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C01-Programming and Computational Thinking Foundations/`  
**Module:** `05-Problem-Solving-Collections-and-Algorithmic-Habits/`  
**Location:** Module root  
**Purpose:** Evidence-based exit assessment of independent competency.

## 1. Exit objective and scope

**Process collections, select data structures and estimate growth.** This is the category roadmap's exit outcome for M05. Demonstrate it by explaining mechanisms, predicting execution, implementing unfamiliar bounded problems, testing against independently derived expectations, reviewing defects, and completing the integrated order-records project. Reading ten lessons or reproducing guided examples is preparation, not completion.

This gate assesses the learner, not the author of the curriculum. A technically reviewed document, an AI-generated solution, a file-design percentage, or a mentor's reference execution is not evidence that you have mastered the material. Formal curriculum approval and freeze remain separate from learner assessment. Do not advance to C02 merely because the final C01 module has been read.

Use the [module README](README.md) for study navigation, the [module roadmap](roadmap-Problem-Solving-Collections-and-Algorithmic-Habits.md) for learning sequence, [practice questions](practice-questions.md) for preparation, and the [project directory guide](Projects/README.md) and [project brief](Projects/01-group-and-deduplicate-order-records.md) for project-specific acceptance. The project brief owns its exact contract and rubric; this document integrates, but does not relax or replace, those requirements.

## 2. Entry requirements and assessment conditions

Before attempting the exit assessment:

- Demonstrate the relevant M02–04 knowledge (collections, control flow, functions, scope, object ownership and elementary testing), with earlier prerequisites where needed. Use the module README entry diagnostic if uncertain.
- Complete the ten lessons in the original sequence and retain their practical evidence: guided demonstrations, independent variations, required exercises, applicable mini-projects, local assessments and remediation. A local suggested 14/16 score is not a substitute for any practical or critical gate; do not average lesson scores into a module pass.
- Complete the module project independently. Revisit its exact scope and acceptance criteria before submission. If unfinished, mark the project gate pending, not passed.
- Use a disposable local workspace, synthetic data and the Python 3.12 target interpreter. Use the standard library; no network, database, GPU or paid API is needed. Record actual interpreter and OS. If only another version is available, record it and rerun target-environment checks before final acceptance; do not claim Python 3.12 execution based on grammar compatibility.

### Assessment phases

| Phase | Conditions | Required output |
|---|---|---|
| Preparation | Notes, documentation and guided activities permitted; record assistance | Completed prerequisite and lesson evidence |
| A — Conceptual defense | No AI, notes, running code or solution references during initial answers | Explanations and assumptions for A01–A10 |
| B — Trace and prediction | No AI or interpreter until predictions are saved | Initial outputs, state trace, reasoning; then actual output and comparison |
| C — Independent implementation | No AI or copied solutions; official language documentation allowed for syntax after planning; record lookups | Source, independent expected results, tests, actual output and complexity reasoning |
| D — Project and review | Follow the existing project brief; independently defend code and variation | Full project acceptance and review evidence |
| E — Remediation and reassessment | Feedback and learning aids allowed during revision, not during fresh independent retest | Original failed evidence, repair, new task and re-evaluation |

Assessment may be divided across sessions. Time is a planning constraint, never a competency substitute. Keep original answers and attempts even if incorrect. Do not inspect assessor verification material before completing the independent tasks; if you have already seen an answer, use a fresh equivalent task approved by the reviewer. A self-review is provisional until the required evidence is independently reviewed. No invented reviewer approval, signatures or test outputs.

Environment check (run in your scratch workspace):

```bash
python --version
python -c "import sys; print(sys.executable); print(__debug__)"
```

Use the command for your installed interpreter if `python` is not the intended executable. `__debug__` must be `True` for assertion-based checks; do not use `-O` or `-OO`. Record the command and result. No destructive shell operations are required.

## 3. Required competency map

The following ten rows establish the coverage of the original lessons, not additional curriculum files. For each row, demonstrate the stated behavior independently and provide evidence. A correct answer without its explanation or practical evidence is not sufficient.

| ID | Owning lesson (original order) | Required theoretical and practical competency | Minimum discriminating evidence |
|---|---|---|---|
| L01 | [Search, count, filter, map, aggregate](SC01-Collection-Processing-Grouping-and-Deduplication/01-search-count-filter-map-and-aggregate.md) | Distinguish five operations; preserve occurrence semantics; reason about first match, no match, empty input and accumulator state | A01, B01, C01; one trace and independent implementation with empty/repeated/zero cases |
| L02 | [Grouping, deduplication and sorting](SC01-Collection-Processing-Grouping-and-Deduplication/02-grouping-deduplication-and-sorting.md) | Distinguish identity from payload, exact retry from conflict; group and aggregate without silent data loss | A02, C01, D; conflict including a filtered-out record, equal payload/different ID, hand-derived totals |
| L03 | [Big-O time and space](SC02-Complexity-Data-Structure-Selection-and-Recursion/03-big-o-time-and-space-complexity.md) | Specify input size, work unit, case/assumptions and auxiliary/output storage; distinguish theoretical growth from timing | A03, B02, C01/C02, D; measured logical counts and justified time/space bounds |
| L04 | [Choosing data structures](SC02-Complexity-Data-Structure-Selection-and-Recursion/04-choosing-lists-dictionaries-sets-stacks-and-queues.md) | Select list, dict, set, stack and queue by behavior, order and cost; explain collisions and overflow policy | A04, C02, D; FIFO/LIFO and membership/ownership reasoning |
| L05 | [Recursion basics](SC02-Complexity-Data-Structure-Selection-and-Recursion/06-recursion-basics.md) | Base case, progress, recursive result combination, termination and stack depth; choose iteration when appropriate | A05, B03, C03; zero, negative and boundary inputs, iterative comparison |
| L06 | [Comprehensions and readable code](SC03-Comprehensions-Sorting-and-Readability/05-comprehensions-and-readable-code.md) | Explain filter-before-expression, eager collection creation and scope; refactor pure transformation without side effects | A06, B01, C01; equivalent loop/comprehension on empty and repeated values |
| L07 | [Stable sorting and multiple keys](SC03-Comprehensions-Sorting-and-Readability/08-sorting-stability-key-functions-and-multiple-keys.md) | Distinguish `sorted`/`sort`, stable ties, tuple keys, mixed directions and deterministic tie-breaking | A07, B04, C01, D; equal keys, reordered inputs, correct pass order |
| L08 | [Nested comprehensions and loops](SC03-Comprehensions-Sorting-and-Readability/09-nested-comprehensions-and-when-to-prefer-loops.md) | Trace clause order, flatten versus preserve shape, compute output cardinality and prefer explicit validation loops | A08, B05, C01; ragged/empty rows, duplicates and bounded output |
| L09 | [Common collection bugs and readability](SC03-Comprehensions-Sorting-and-Readability/10-common-collection-bugs-and-readability-review.md) | Diagnose indexing, mutation, aliasing, missing keys, shared state, duplicate and sorting mistakes; demonstrate repair | A09, B06, C01/C02, D; failing counterexample, ownership test, full regression rerun |
| L10 | [Basic parsing and regex](SC04-Parsing-and-Regular-Expressions/07-basic-parsing-and-regular-expressions.md) | Select simple string methods or regex; distinguish match/search/fullmatch, syntax/type/range validation and bounded inputs | A10, B07, C01; suffix, invalid digit, malformed fields, leading zero and range tests |

Keep the lesson-specific evidence alongside these exit tasks. The gate deliberately tests transfer rather than repeating all ten complete lesson assessments.

## 4. Phase A — Conceptual defense

Answer each prompt in your own words with a concrete example or counterexample. For a pass, all ten domains must be independently demonstrated correctly; a missing or incorrect domain is a targeted revision item, not a compensable numerical deduction. If your answer uses a special assumption, state it explicitly.

| ID | Prompt | What the reviewer must look for |
|---|---|---|
| A01 | For a list containing duplicate numbers and zero, explain search, count, filter, map and aggregate. How does a first-match result differ from all matches? | Output contract, empty behavior, preservation of legitimate repeated values, index 0 not confused with absence |
| A02 | Why is a set of amounts insufficient for deduplicating orders? Distinguish equal payload/different IDs, exact retry and conflicting payload for same ID. | Business identity and payload; validate all rows; explain why conflict rejection precedes filtering |
| A03 | Contrast worst-case, expected and amortized cost using a list append, a dict lookup and a nested traversal. What changes if a filtered list is returned instead of a scalar count? | Clear input size, work model, hashing assumption, no unconditional O(1), output vs working storage |
| A04 | Choose a structure for ordered duplicate-bearing data, key-to-payload lookup, unique membership, undo history and arrival-order processing. Explain when a bounded deque could silently discard work. | List, dict, set, stack, queue; explicit LIFO/FIFO; admission before eviction; correct trade-offs |
| A05 | Describe a recursive call and its return. Explain termination, base case, progress, missing return, depth and why a loop might be preferred. | Correct frame reasoning and safe domain; no claim that CPython eliminates recursive frames |
| A06 | Convert a pure transformation loop to a comprehension. Explain conditional filtering versus conditional expression, evaluation order and eager vs lazy processing. | Same results and order, no side-effect comprehension, single-pass generator awareness |
| A07 | Define sorting stability and deterministic report ordering. Explain `reverse=True`, tuple-key priority and stable multi-pass ordering. | Ties retain arrival order; a unique final tie-breaker is required when full ordering must be permutation-independent; least significant pass first |
| A08 | Compare flattening, shape-preserving transformation and Cartesian product. Explain how to count visited cells for ragged input. | Correct clause order and output shape; total inner occurrences plus outer row overhead, not blindly quadratic |
| A09 | Describe why deleting from a list being traversed is dangerous. Explain shallow copy and shared nested objects, a missing key vs zero, and a suitable regression test. | Mechanism, small counterexample, clear ownership contract, repair and input preservation |
| A10 | Explain `match`, `search`, `fullmatch`, raw strings, capture groups, ASCII `[0-9]` versus Unicode `\d`, and a case where `split` is clearer. | Full validation, explicit input limits, type conversion vs business-range validation, pattern-dependent backtracking risk |

## 5. Phase B — Prediction and tracing

Before execution, record exact results, relevant intermediate states and why they follow. Run each independent block in a new script or clean interpreter only after saving the prediction. Where an exception is expected, record its type. These snippets are intentionally small; one contains a known defect to diagnose, not production code. Do not rewrite the snippet to obtain a preferred result. Then explain any difference and solve a fresh variation.

### B01 — Selection, mapping, aggregation and duplicate occurrences

```python
values = [-2, 0, 3, 3, -1, 2]
kept = []
for value in values:
    if value >= 0:
        kept.append(value)
print(kept)
print([value * 2 for value in kept])
print(sum(kept), kept.count(3))
print(values)
```

Trace accumulator states, identify the first matching position for `3` in the original list, and explain what would change if `set(kept)` replaced `kept`.

### B02 — Work count and input shape

```python
for n in (0, 1, 5, 10):
    comparisons = 0
    for i in range(n):
        for j in range(i):
            comparisons += 1
    print(n, comparisons)
```

Derive the count symbolically, compare growth from 5 to 10, and contrast it with one membership probe per item. Then explain why two nested loops over a ragged list of rows with total N cells and R rows need not be quadratic. Distinguish the counted operation from actual runtime.

### B03 — Recursive calls and returns

```python
def total_to(n):
    if n == 0:
        return 0
    return n + total_to(n - 1)

print(total_to(0))
print(total_to(4))
```

Draw active frames and returns for 4, including the base case; state maximum simultaneous invocations and recurrence under the scalar-cost model. Explain why calling this unvalidated function with a negative integer would not reach the base case; do not execute that invalid call. Write a safe domain policy for C03.

### B04 — Stable sorting versus explicit tie-breaker

```python
rows = [("C", 8), ("A", 5), ("B", 8), ("D", 5)]
print(sorted(rows, key=lambda row: row[1], reverse=True))
print(sorted(rows, key=lambda row: (-row[1], row[0])))
print(rows)
```

Trace equal-score records, describe the result if arrival order is reversed, and identify the rule that gives deterministic order for these distinct IDs. Explain how two stable passes could implement the second ordering.

### B05 — Nested shape and lazy consumption

```python
rows = [[2, 0], [], [2, -1, 3]]
print([x for row in rows for x in row if x > 0])
print([[x for x in row if x > 0] for row in rows])
items = (x for row in rows for x in row)
print(sum(items))
print(list(items))
```

Trace the outer and inner iteration domains, count examined inner values and retained occurrences, and explain the empty row and generator's final state.

### B06 — Mutation and aliasing defect

```python
values = [-1, -2, 0, 4]
for value in values:
    if value < 0:
        values.remove(value)
print(values)
a = [[1], [2]]
b = a.copy()
b[0].append(9)
print(a, b)
```

Explain the index shift and shared inner list. Design a non-mutating filter and an ownership-safe copy for this particular list-of-lists schema. Do not prescribe deep copying every object regardless of its ownership contract. Preserve a test that fails before repair and passes after.

### B07 — Regex and text validation

```python
import re

pattern = r"SKU-[0-9]{3}"
for text in ("SKU-001", "SKU-123x", "xSKU-123", "SKU-১২৩", "SKU-123\n"):
    print(bool(re.match(pattern, text)),
          bool(re.search(pattern, text)),
          bool(re.fullmatch(pattern, text)))
print("E01|SKU-001|0".split("|"))
```

Predict all three match columns, explain why an identifier code must retain leading zeros and why a quantity may be converted to an integer only after structural validation. Do not silently trim text in a strict contract.

## 6. Phase C — Fresh independent programming tasks

Write requirements, pseudocode, an input/output trace and expected cases before implementation. Use readable functions, explicit loops for multi-step validation, and comprehensions only where they clarify a pure transformation. The assessment deliberately specifies interfaces and acceptance behavior rather than solutions. Implement in your own scratch files; these are not new curriculum-tree entries. Use ordinary built-in values only and no external side effects. All public functions here return values or raise the specified error; do not print inside them.

### C01 — Bounded inventory-event summary (integrated transfer)

**Difficulty:** foundational integrated. **Objective:** transfer parsing, identity resolution, grouping, filtering, ordering, correctness and complexity habits from order dictionaries to a new text-input contract.

Implement `summarize_inventory(lines, minimum)`.

Input contract:

- `lines` is a plain list of 0–100 plain strings. Every string is exactly `Edd|SKU-ddd|q`, where each `d` is one ASCII digit and `q` is a single ASCII digit (0–9). Each line is 13 characters. No whitespace, Unicode digits, extra delimiters, suffix, or implicit normalization. Use either `split` with complete field validation or `re.fullmatch` with explicit `[0-9]`; justify your choice. Check the exact length before parsing. A malformed line raises `ValueError`.
- `minimum` is a plain integer 0–9 inclusive (not a Boolean). Invalid outer type, over-limit batch, invalid threshold or invalid row raises `ValueError`.
- Event identity is the literal `Edd` string, globally unique within the batch. Payload is `(SKU string, integer quantity)`. A repeated identical payload for an event is an exact retransmission; count it as a retry, not a new event. Same ID with a different SKU or quantity rejects the whole batch, even when both quantities would be below the threshold. Different IDs with identical payload remain distinct.
- Validate all records and resolve all identities before applying the `quantity >= minimum` selection. For the distinct qualifying events, group by SKU, count events and sum quantities; include zero totals when a group qualifies. Return fresh plain Python containers with no mutation, partial output or printing. Empty input is valid.

Required output: an ordinary dict with exactly `unique_events`, `duplicate_lines`, `included_events`, `total_quantity`, `groups`. The first four are plain ints. `groups` is a list of ordinary dicts with exactly `sku` (str), `events` (plain int), `quantity` (plain int), `event_ids` (list of str). Sort groups ascending lexicographically by SKU, and event IDs ascending lexicographically within each group. Only groups with at least one included event appear. Input list order remains unchanged; valid input permutations produce equal report values. Repeated calls allocate fresh mutable containers.

Representative fixture (derive the entire output on paper, including group order and every field):

```python
lines = ["E02|SKU-010|5", "E01|SKU-002|0", "E03|SKU-010|5",
         "E02|SKU-010|5", "E04|SKU-002|2", "E05|SKU-999|1"]
minimum = 2
```

Derive also the same fixture for minimum 0 and 9. State the invariants `len(lines) == unique_events + duplicate_lines`, `included_events == sum(group events)`, `total_quantity == sum(group quantities)`, and each group's count equals its unique ID count. Explain why reconciliation alone cannot prove correct assignment to groups.

Mandatory test categories (write the exact expected report or `ValueError` before running):

| ID | Fixture or test requirement |
|---|---|
| I01–I03 | Representative fixture with minimum 2, 0 and 9; zero-valued event included only at threshold 0 |
| I04 | Empty list with threshold 0 |
| I05 | Two different IDs with equal payload; `E00|SKU-001|0` and `E01|SKU-001|0`, minimum 0 |
| I06 | Exact retry of a below-threshold event; two occurrences of `E00|SKU-001|1`, minimum 2 |
| I07 | Conflict in below-threshold rows: `E00|SKU-001|1`, `E00|SKU-001|0`, minimum 2 |
| I08 | Same ID with a different SKU: `E00|SKU-001|1`, `E00|SKU-002|1`, minimum 2 |
| I09 | Malformed late record after a valid one, including `E01|SKU-001|0x` |
| I10 | Unicode digit, extra delimiter, missing field, whitespace and final newline (separate cases) |
| I11 | Invalid thresholds `True`, -1, 10, 1.0, `"2"` (separate cases) |
| I12 | Wrong outer type (tuple), non-string row, and 101 input occurrences (separate cases) |
| I13 | 100 distinct events E00–E99, each SKU-001 and quantity 9, minimum 9 |
| I14 | Reversed input permutation for the representative fixture; no change to report |
| I15 | Save input and repeated-call results, mutate returned `event_ids` and a group count, verify input and other result unchanged; also check rejection preserves input |

Design hints (read only after attempting): a dictionary can associate identity with payload; a set alone cannot compare conflicting payload. Separate parsing, identity resolution and report construction. A fixed grammar has bounded per-line size; if the domain were relaxed, account for text length and hashing/comparison costs. Compare this approach with a straightforward linear scan of accepted identities (pseudocode and complexity explanation sufficient here; the project requires both implementations). For a valid batch define n occurrences, u unique events, p included events, g groups; bound working storage and returned result separately, and include sorting in total cost. With identifiers of fixed maximum size, discuss asymptotics as a hypothetical relaxation of the record bound rather than a claim of unbounded real-world performance.

**Acceptance:** all mandatory cases with independent exact oracles, correct field types and ordering, no input mutation, independent result ownership and validation before filtering. Add at least two personally derived fixtures not copied from the list. Show a meaningful regression by temporarily disabling conflict detection or changing `>=` to `>` in a scratch copy, demonstrate the failing test, restore and rerun all checks. Explain the loop invariant: accepted identities have exactly one valid agreed payload, while repeated occurrences increase the retry count only. Do not weaken tests to make a defect pass.

### C02 — FIFO and LIFO task-draining comparison

**Difficulty:** intermediate within this module. **Objective:** choose and defend a collection based on behavioral and cost requirements.

Implement `drain_fifo(tasks)` using `collections.deque` and `drain_lifo(tasks)` using a list stack. Both accept a plain list of 0–100 plain nonempty ASCII alphanumeric strings of 1–20 characters. Reject invalid type, invalid task identifier or over-limit input with `ValueError` before draining. IDs may repeat: these are occurrences, not unique business identities. Neither function modifies its argument or prints; each returns a fresh list in the required order. FIFO must follow arrival order; LIFO follows reverse arrival order. A simple slice reversal is not sufficient for the implementation requirement: demonstrate endpoint removal from a local copy of the chosen structure.

Before coding, trace input `["T1", "T2", "T1", "T3"]` by hand; derive expected lists for both functions. Test empty, singleton, all-identical, mixed order and 100 occurrences, plus `[]` repeated across calls, invalid outer tuple, blank or non-ASCII identifiers, non-string element, invalid final element and 101 tasks. Verify original list preservation and output independence (mutate one result). Add a fixture with equal adjacent IDs to catch deduplication errors.

For n = 0, 1, 5, 10, 100, measure actual logical removals from your local structures using scratch instrumentation and compute theoretical reference shifts if a list were repeatedly drained from the front. Report endpoint removals and reference shifts as different operations; do not label the ratio a measured speedup. Explain why a dictionary or set cannot by itself express the required duplicate occurrence order. Describe what happens if a full bounded `deque(maxlen=...)` silently evicts a task, and propose explicit capacity rejection for a different scheduler contract; do not implement a concurrent queue.

**Acceptance:** exact order and multiplicity, proper data structure/endpoint use, all negative and ownership checks, correct cost model and actual logical counts. Introduce a wrong-end removal in a scratch copy, show the discriminating failure, restore, rerun. Review code, not just output, to verify collection choice.

### C03 — Recursive and iterative numerical accumulation

**Difficulty:** foundational. **Objective:** independently establish termination, trace result combination and choose iteration where it reduces auxiliary space.

Implement `sum_even_recursive(n)` and `sum_even_loop(n)` returning the sum of nonnegative even integers at most n. Accept only plain int 0–100 inclusive; `bool`, negative, float, string, values above 100 raise `ValueError`. Return a plain int. No recursion-limit changes, global mutable state, printing, or reliance on a closed-form expression in the implementation (you may use the formula as a test oracle). The recursive version must perform recursive calls with a base case and progress toward it; the loop version must accumulate iteratively.

Derive expected results for 0, 1, 2, 3, 8, 9, 100; test every valid n from 0–100 using a separately reasoned oracle. Test -1, 101, `True`, 2.0, `"2"`, `None`. Trace n=5 with actual function arguments, returns and maximum active recursive calls. Explain how the number of calls depends on your chosen decrement; verify it by counting in a scratch copy. Explain scalar-cost time and auxiliary space, noting that integer arithmetic costs depend on magnitude outside the bounded domain. The two implementations agreeing does not replace independent expected results.

**Acceptance:** correct result/type and rejection, explicit termination reasoning and domain guard, both algorithms implemented, independent oracle and boundary checks, appropriate space comparison. Create a defect such as an incorrect base case or lost recursive contribution on a bounded input; detect and restore. Do not deliberately cause uncontrolled recursion or raise the interpreter limit. Provide a fresh variant: sum odd integers up to n, deriving the changed base/progress rules and test expectations before implementation.

## 7. Phase D — Integrated module project acceptance

The existing project remains mandatory. Use the [project brief](Projects/01-group-and-deduplicate-order-records.md) as the authoritative specification, not the fresh C01 inventory exercise. In particular the order report must retain its own four-field schema, plain types, 100-record bound, global `order_id`, payload `(customer, amount_paise, status)`, exact retransmission count, strict conflict rejection, paid-only aggregation, six-field result and deterministic customer/order-ID ordering. Its status and currency rules are not the inventory rules.

Mark each of the following only from actual learner evidence. The brief §14 owns the complete project acceptance table; the items below cross-reference it without changing it.

| ID | Required project evidence | Pass condition |
|---|---|---|
| P01 | Requirements and design | Exact brief schema, identity/payload and rejection policy; manual full report and reconciliation; both public interfaces independently implemented |
| P02 | Functional correctness | Both `build_order_report` and `build_order_report_scan` match all expected outputs; fresh result ownership and no input mutation on success/failure |
| P03 | Failure behavior | Malformed/extra/missing fields, invalid bool, all three conflict dimensions, invalid cancelled rows, over-limit and late bad rows rejected with ValueError; no partial result or printing |
| P04 | Supplied checker | Copy the full brief §8.3 to scratch `verify_report.py`; run normally against `order_report.py` with `__debug__` true; retain actual output and exit status; no removed assertions or fixtures |
| P05 | Independent tests | At least six extra independently derived fixtures per brief §8.4, including critical conflict/zero/invalid/ownership and permutation categories; both implementations checked against independent oracles |
| P06 | Regression recovery | At least five targeted defect checks per brief §10.2, including conflict and early-filter mutations; actual targeted failures, restored code, complete suite rerun |
| P07 | Algorithm comparison | Dict-based identity resolution vs explicit linear scan (no identity dict/set in scan); actual work counts for n = 0, 1, 10, 20, 50, 100 for both distinct and identical distributions, with grouping/sorting/storage reasoning |
| P08 | Independent extension | `find_paid_order(rows, target_id)` implemented without AI; all seven named check categories from §11.1, plus design note on versioned status updates from §11.2 |
| P09 | Review and defense | All ten brief §11.3 defense prompts, code-review checklist, blocking findings fixed, reproduce in scratch workspace with version and limitations |
| P10 | Assessment | All mandatory brief §14 gates satisfied; record the brief's provisional 85/100 target as a separate self-review, not a module score or a way to override failures |

The supplied checker has a baseline inventory of 14 valid and 67 invalid fixtures per implementation. Do not count those fixture specifications as your own passing test runs. The 26-row acceptance matrix in the brief summarizes requirements and does not replace the executable fixture inventory. No temporary mentor/reference implementation counts as your work. Report the actual independent run and preserve the source against which it ran.

## 8. Phase E — Review, correctness and evidence

### E01 — Correctness and debugging protocol (mandatory)

For C01–C03 and the project, review the exact code you ran, not an earlier draft. At minimum:

1. State input/output contract, identity or occurrence semantics, assumptions, invalid-input behavior and output ownership.
2. Identify a small counterexample that distinguishes a wrong implementation from a correct one. Save the expected result before running it.
3. Record actual result and trace the first divergence. Explain root cause, not just error message.
4. Make a minimal repair in your scratch file; explain each changed line. Preserve original test and expected output. A legitimate requirement change must be documented and approved separately, never used to rationalize a bug.
5. Run the targeted check, all relevant normal/boundary/negative cases, ownership and regression checks. Restore any deliberately introduced defect. Capture actual commands, interpreter, output, failures and exit status.
6. Review names, function boundaries, hidden shared state, input mutation, repeated work, stable ordering, validation-before-filtering and safety. Distinguish review suggestions from blocking defects. Resolve blocking defects before passing.

Use ordinary synthetic data only, avoid external writes, credential exposure, executing input as code, unbounded regex or workload generation. Input limits here are teaching contracts, not a guarantee against hostile objects, network abuse or production resource failures. Do not claim concurrency, distributed consistency or production readiness from these local tests.

### E02 — Required submission record

Use the approved `completion-evidence-template.md` when available; the following is a provisional local record structure, not a replacement shared template or new required curriculum file. One evidence document with referenced local artifacts is sufficient if all information is accessible to the reviewer.

```text
Module / learner / assessment date / attempt ID:
Interpreter version and executable / OS / actual commands:
Prerequisite evidence and lesson IDs L01–L10:
Phase A original answers and reviewer findings:
Phase B predictions, traces, actual output and corrections:
Phase C task contracts, source paths and actual test results:
Independent expected fixtures (created before running):
Complexity model, assumptions and measured logical work:
Project source, checker output, independent fixtures, defect recovery:
Independent lookup extension, fresh variation and defense:
Review findings, repair diffs and rerun evidence:
AI/tool assistance and official documentation lookups:
Unresolved limitations / remediation / reassessment ID:
Gate decisions (Pass / Needs remediation / Pending / Not applicable):
Reviewer / review date / progression decision (leave blank if not reviewed):
```

Keep raw output or a faithful transcript. Include sufficient code and data to reproduce findings in a clean workspace; no secrets or private business data. If evidence is missing, label it missing rather than reconstructing a fictional run. A screenshot is not required when a reproducible text record is sufficient. Optional generated-case testing, profiling or additional applications can enrich evidence but never replace independent explicit cases.

## 9. Exit decision framework

This is a proposed evidence-based implementation of the source gate; use any approved shared assessment policy once available. No module-wide numeric threshold is introduced. Local lesson recommendations and the project's provisional rubric retain their own scope. A pass in one area cannot compensate for a failed critical competency elsewhere.

| Gate | Mandatory demonstration | Evidence reference | Status (initial) |
|---|---|---|---|
| G01 | Prerequisite competency and all ten lesson domains, including their independent practical requirements | §2–3, L01–L10 | Pending |
| G02 | All A01–A10 conceptual mechanisms independently explained with relevant examples and assumptions | §4 | Pending |
| G03 | All B01–B07 traces/predictions justified; discrepancies resolved and any failed domain independently retested | §5 | Pending |
| G04 | C01 correct fresh parsing/grouping/identity/ordering contract, independent oracles and tests | §6 C01 | Pending |
| G05 | C02 correct data structure choice, FIFO/LIFO, ownership, tests and work counts | §6 C02 | Pending |
| G06 | C03 correct recursion/iteration, termination, tests, complexity and fresh odd-sum variation | §6 C03 | Pending |
| G07 | Entire module project accepted, including independent extension and defense | §7 P01–P10 and project brief §14 | Pending |
| G08 | Correctness, debugging, negative testing, resource safety and regression recovery demonstrated | §8 E01 | Pending |
| G09 | Reproducible evidence, truthful version/commands/results, independent mastery and recorded assistance | §8 E02 | Pending |
| G10 | All blocking review findings resolved; fresh reassessment passes where needed; reviewer confirms exit objectives | §9–11 | Pending |

For each mandatory gate, `Pass` requires independently demonstrated and reviewed evidence; `Needs remediation` means a demonstrated failure or invalid evidence; `Pending` means insufficient evidence or review not yet completed. `Not applicable` is reserved for optional or truly irrelevant checks with a documented rationale; none of G01–G10 may be waived by that label. Mark optional checks separately. The module is **passed only when all ten mandatory gates pass**, including the critical vetoes below, and the applicable approved curriculum requirements have been confirmed. Otherwise it is pending or needs remediation. This rule is conjunctive, not an average.

### Critical vetoes (no progression)

- Incorrect contract, incorrect output, unhandled required rejection, silent conflicting identity loss or partial acceptance where prohibited.
- Unverified critical boundary or negative case, including invalid filtered/cancelled rows, duplicate identity conflict, zero handling, input or returned-result ownership.
- Incorrect or unexplained FIFO/LIFO, sorting tie policy, recursive termination or complexity assumptions; inability to explain actual code or defend a fresh variation.
- Hidden mutation, unsafe execution/data handling, unbounded deliberate workloads, unresolved blocking review findings or misleading performance claims.
- Copied/AI-generated answers used as independent evidence, fabricated test results, disabled assertions, removed discriminating tests or changed expected results to fit a bug.

### Optional enrichment (not pass prerequisites)

Additional generated bounded inputs, local `timeit` comparisons, independent memory observations, additional data domains and alternate implementations after baseline acceptance. Report measurement assumptions and limitations. No pytest installation or cloud deployment is required; use these only if already appropriate to your local learning stage. The project brief's optional timing and generated cases remain optional. Optional work never offsets failed mandatory gates.

## 10. Learning-gap identification and reassessment

| Observed gap | Owning lesson(s) | Required remediation and fresh retest |
|---|---|---|
| Search/count/filter confuses index 0, duplicate occurrences or empty input | L01, L06 | Trace first match and accumulator on new zero/repeat fixture, implement fresh filter and derive output before run |
| Silent duplicate conflict or wrong totals | L02, L09 | Draw identity/payload table, construct conflicting filtered-out row and equal-payload/different-ID pair; rerun independent C01 and project checks |
| Wrong complexity or unsupported speed ratio | L03, L04, L08 | Define variables/work unit, derive counts for new input distribution, instrument and compare; distinguish output and auxiliary memory |
| Wrong stack/queue or accidental eviction | L04 | Trace a new duplicate-bearing FIFO/LIFO input, repair endpoint and capacity explanation, rerun C02 |
| Missing base case/progress/return or unsafe depth | L05 | Draw bounded call trace, repair recursion on fresh numerical rule; compare with loop and negative input checks |
| Hard-to-read or side-effect comprehension | L06, L08 | Translate to explicit loops, preserve shape/order, compare on empty/ragged input; only refactor after tests pass |
| Incorrect stable tie or nonreproducible report | L07 | Use equal primary keys and reversed arrival; choose explicit tie-breaker or stable pass order, verify permutations |
| List mutation, aliasing, missing key or stale state | L09 | Reproduce minimal defect, document ownership, preserve before/after snapshots and test repeated calls and rejection |
| Regex overacceptance, coercion or unbounded scanning | L10 | Derive grammar, test suffix/newline/Unicode and field bounds, validate before conversion and filtering; rerun C01 |
| Project or independent defense incomplete | L01–L10 as implicated, project brief | Complete missing requirement, independently solve a new variation and rerun full project acceptance |
| Evidence incomplete or assistance not disclosed | Relevant task and §8 | Reproduce actual run from current source; document assistance; use fresh independent variant if earlier solution seen |

Reassessment procedure:

1. Record original attempt ID, failed gate and smallest discriminating case. Preserve original expected result, actual result and reviewer explanation.
2. Identify prerequisite or owning lesson. Relearn the precise mechanism, repeat a guided example if necessary and practise without depending on the old answer.
3. Correct the implementation and demonstrate the original failing test passes. Re-run impacted checks, then the full affected acceptance suite. Confirm restored code and original test integrity.
4. Independently solve a **fresh** equivalent variation, with expected result derived before execution. The reviewer should change an input, rule or domain without increasing scope. Examples: a new fixed-format identifier grammar, a strictly-greater-than threshold with explicit updated contract, different equal-key order, a new bounded numerical sum. Do not overwrite original task expectations; label a new version and define the changed contract before coding. If a previously correct critical gate depended on the changed component, reassess it too.
5. Record new attempt ID, fresh task contract, predictions, code, tests, outcomes, explanation and review. A gate is changed to Pass only after evidence demonstrates independent competence. Repeat targeted remediation if needed, without arbitrary time-based advancement.

## 11. Completion, progression and handoff

Final learner decision (initial): **Pending — no learner evidence has yet been submitted.** To record a pass, provide the completed G01–G10 table, reviewer rationale and evidence references, all required project artifacts, any reassessment records and the three exit competencies demonstrated independently. Keep the evidence for subsequent category review. If a reviewer has not yet assessed the work, mark self-assessment provisional; do not record formal approval.

M05 completes the learning pathway of C01 only when its applicable prerequisites and completion requirements are satisfied. Category-level review/approval is separate and may include requirements from earlier modules and shared standards. After those checks, follow the curriculum's dependency-aware progression toward M06 Exceptions, Validation and Resource Management, then later practical Python modules. Do not assume this module alone establishes advanced DSA, production data engineering or AI engineering competence.

Return to the module README, practice questions and module-specific roadmap as needed. No new original files, external systems or automatic progression have been introduced by this gate.
