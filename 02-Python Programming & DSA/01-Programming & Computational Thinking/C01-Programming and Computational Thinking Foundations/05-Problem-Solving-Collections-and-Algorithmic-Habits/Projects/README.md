# Module 05 Projects — Group and Deduplicate Order Records

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C01-Programming and Computational Thinking Foundations/`  
**Module:** `05-Problem-Solving-Collections-and-Algorithmic-Habits/`  
**Directory:** `Projects/`

## 1. Purpose and project index

This directory is the practical entry point for Module 05. Its project integrates collection processing, identity resolution, aggregation, deterministic ordering, data structure selection, complexity reasoning and regression testing into one bounded engineering task. You will turn a batch of synthetic order records into a reconciled paid-order report while preventing double counting and silently discarded conflicts.

| Project | What you will build | When to start |
|---|---|---|
| [01 — Group and Deduplicate Order Records](01-group-and-deduplicate-order-records.md) | Two independent identity-resolution algorithms that return the same validated and deterministically ordered report | After M02–04 and all ten M05 lessons; pass the entry check in the brief |

There is exactly **one module-level project** in this directory. This README is its navigation and execution guide, not a second assignment, a complete solution, or a claim that a runnable repository has been supplied. The project brief owns the detailed requirements, fixture, public interfaces, checker, milestones and project acceptance gates. If a summary here appears inconsistent with that brief, investigate and resolve the inconsistency before implementation; do not change a requirement or test merely to make code pass.

## 2. Prerequisites and study navigation

Complete the applicable material in M02 (Python core language and collections), M03 (control flow and iteration) and M04 (functions and scope). In particular, you should be able to use lists, dictionaries, sets, tuples, conditional logic, loops, function parameters and return values, and reason about shared mutable objects. You should also be comfortable creating and running a Python script in a disposable local workspace.

Study the ten M05 lessons in the original subcategory order below. The numbering is intentionally non-consecutive in places. The right column describes the prerequisite capability, not evidence that it has been mastered.

| Order | Topic | Capability needed in the project |
|---:|---|---|
| 1 | [Search, count, filter, map and aggregate](../SC01-Collection-Processing-Grouping-and-Deduplication/01-search-count-filter-map-and-aggregate.md) | Trace a scan and use accumulators. |
| 2 | [Grouping, deduplication and sorting](../SC01-Collection-Processing-Grouping-and-Deduplication/02-grouping-deduplication-and-sorting.md) | Define identity, payload and conflict policy. |
| 3 | [Big-O time and space complexity](../SC02-Complexity-Data-Structure-Selection-and-Recursion/03-big-o-time-and-space-complexity.md) | Count work and distinguish expected from worst-case behavior. |
| 4 | [Choosing lists, dictionaries, sets, stacks and queues](../SC02-Complexity-Data-Structure-Selection-and-Recursion/04-choosing-lists-dictionaries-sets-stacks-and-queues.md) | Select a list for reference scanning and a dictionary for identity lookup. |
| 5 | [Recursion basics](../SC02-Complexity-Data-Structure-Selection-and-Recursion/06-recursion-basics.md) | Explain termination and why iteration fits the flat batch. |
| 6 | [Comprehensions and readable code](../SC03-Comprehensions-Sorting-and-Readability/05-comprehensions-and-readable-code.md) | Use pure, readable projections after validation. |
| 7 | [Sorting stability, key functions and multiple keys](../SC03-Comprehensions-Sorting-and-Readability/08-sorting-stability-key-functions-and-multiple-keys.md) | Define deterministic customer and order-ID ordering. |
| 8 | [Nested comprehensions and when to prefer loops](../SC03-Comprehensions-Sorting-and-Readability/09-nested-comprehensions-and-when-to-prefer-loops.md) | Prefer explicit loops when validation has several steps. |
| 9 | [Common collection bugs and readability review](../SC03-Comprehensions-Sorting-and-Readability/10-common-collection-bugs-and-readability-review.md) | Preserve inputs, distinguish zero from missing data, and test regressions. |
| 10 | [Basic parsing and regular expressions](../SC04-Parsing-and-Regular-Expressions/07-basic-parsing-and-regular-expressions.md) | Enforce ASCII identifier and field-validity contracts. |

Before starting, perform the project brief's §2 entry check without AI: explain why a set of IDs alone cannot detect payload conflicts; predict and implement the non-mutating filter; explain the distinction between zero, missing values and Boolean values. If you cannot do so, revisit the relevant topic, complete a fresh exercise, and repeat the entry check. Reading all files is not sufficient.

## 3. Directory structure and environment

The official curriculum layout is deliberately small:

```text
05-Problem-Solving-Collections-and-Algorithmic-Habits/
└── Projects/
    ├── 01-group-and-deduplicate-order-records.md
    └── README.md
```

The `.md` brief contains the specification and executable acceptance-checker block, but not the two completed report implementations. Do not try to execute the Markdown file directly. Do not create mandatory new curriculum files or edit the original brief to store your solution.

Use a terminal and editor with local CPython 3.12 and its standard library. No third-party packages, database, cloud service, GPU, API key, deployment or build server is required. Use a new local scratch directory outside the curriculum tree. The brief suggests the following workspace; these are learner-created files, not official roadmap entries:

```text
order-records-workspace/
├── order_report.py    # your implementations and helpers
├── verify_report.py   # supplied checker, plus separately identified learner checks
└── evidence.md        # predictions, commands, results and review evidence
```

Keep optional instrumentation in scratch code or a separate measurement mode, without altering the six-field report contract. You may keep your independent checks in another scratch script if that helps preserve the supplied checker unchanged; no extra mandatory curriculum file is introduced.

### 3.1 Setup and run instructions

1. Create a new scratch folder using your editor or file manager and open a terminal in it. Create `order_report.py`, `verify_report.py` and an evidence document. Do not overwrite existing work.
2. Verify the interpreter. In the following commands `python` means your chosen Python 3.12 command; on Windows it may be `py -3.12`, on Linux/macOS `python3.12` if installed. Substitute consistently.

```bash
python --version
python -c "import sys; print(sys.executable); print(sys.flags.optimize)"
```

Confirm the version is 3.12.x and the final line is `0`. Do not run with `-O`, `-OO`, or an environment configuration that enables optimization: the checker depends on assertions and explicitly rejects optimized execution. If the interpreter is missing or a different version, record that fact and follow your environment setup lessons before claiming target-version verification.

3. Read the contract and hand-compute the main fixture (§§4–5). Write your own two functions in `order_report.py`, following the milestones in §7. Importing this module should not print or execute a demonstration.
4. Copy the **entire** Python block from §8.3 of the brief into `verify_report.py`. Keep the supplied expected results and checks intact. The checker imports your two public functions by their required names.
5. From the scratch directory, execute:

```bash
python verify_report.py
```

A successful run of the supplied, unchanged baseline checker prints:

```text
build_order_report: 14 valid, 67 invalid passed
build_order_report_scan: 14 valid, 67 invalid passed
Baseline acceptance checks passed
```

These are expected lines, not your observed output. Record the actual output and exit status. An import failure before implementing both functions is expected; check the module filename, function names and working directory. For an assertion failure, preserve the failing fixture, locate the first divergent state, repair the implementation and rerun. Do not modify expected results to match a bug. The checker does not establish every requirement, so continue with the independent checks, work-count experiment and review below.

## 4. Architecture and contract at a glance

```text
Bounded batch of order dictionaries
    -> validate each complete row before resolving its identity
    -> dictionary lookup OR explicit linear identity scan
    -> reject conflicting payloads / count exact retransmissions
    -> aggregate distinct paid orders by customer
    -> sort customers and their order IDs
    -> return a new reconciled report
```

Invalid data or conflicting identities raise `ValueError`; do not return a partial report. Do not mutate inputs, print from the reporting functions or perform external writes. The two entry points are `build_order_report(rows)` and `build_order_report_scan(rows)`. The second must use an explicit linear identity scan independent of the primary lookup, not delegate to the primary function. Small shared validators or a pure output builder are allowed under the brief; independent expected results remain necessary.

| Contract area | Required policy (see brief §4 for exact specification) |
|---|---|
| Input | Ordinary list of 0–100 ordinary dictionaries, exactly four fields: `order_id`, `customer`, `amount_paise`, `status`. |
| Identifiers | Case-sensitive ASCII alphanumeric strings, length 1–20; no coercion, normalization or trimming. |
| Money and status | Plain integer paise in 0–1,000,000, excluding bool; `paid` or `cancelled` only. |
| Identity | Global `order_id`; payload is `(customer, amount_paise, status)`. |
| Exact retransmission | Count duplicate occurrence; retain one logical order. |
| Conflict | Same ID with different payload rejects the entire batch, including cancelled records. |
| Genuine distinct orders | Different IDs remain distinct even with identical payloads. |
| Output | Fresh dictionary with `unique_orders`, `duplicate_rows`, `paid_orders`, `cancelled_orders`, `total_paise`, `customers`. |
| Ordering | Customer groups and their paid `order_ids` sorted ascending by case-sensitive string order; zero-total paid groups retained. |

The representative nine-row fixture in §5 yields seven unique orders, two exact retransmissions, five paid orders, two cancelled orders and 750 paid paise. This is only a quick reconciliation check: compare the entire nested report with the brief's expected output, not just these totals. For successful input, the input count equals unique orders plus duplicates; unique orders equal paid plus cancelled. Paid count and total must equal the sums of their respective group values. Invariants cannot replace exact output checks.

This is a bounded in-memory educational component, not a production financial reporting service, payment system, or distributed event processor. Do not add persistence, concurrency, authentication or versioned status transitions to the baseline.

## 5. Implementation workflow

Use the brief's eight milestones (§7). Progress by demonstrated behavior rather than time spent.

| Milestone | Before moving on |
|---|---|
| M1 — Contract | Write your interpretation and independent expected outputs. |
| M2 — Admission | Verify invalid data is rejected, even for cancelled or repeated rows. |
| M3 — Reference search | Trace the scan and distinguish retries from conflicts. |
| M4 — Reporting | Compare the exact complete report and reconciliation invariants. |
| M5 — Dictionary index | Compare the primary implementation with the independent scan and hand-derived expectations. |
| M6 — Robust verification | Run the unchanged baseline and independent cases; check ownership. |
| M7 — Complexity and review | Measure logical work, detect defects, refactor and rerun. |
| M8 — Independent defense | Complete the paid lookup, policy note and code defense. |

At each milestone, record a prediction, implement a small change, run a relevant test, explain the result and fix discrepancies before moving on. Suggested project work time from the brief: 6–10 hours, a planning estimate rather than a completion rule.

## 6. Testing, resource analysis and review

The baseline checker exercises 14 valid and 67 invalid fixture entries per implementation, including exact output, typed input snapshots, fresh mutable output, and captured printing. It does not inspect the internal search strategy, prove absence of every side effect, or prove correctness for all possible inputs.

- **Independent tests:** derive at least six additional fixtures before running either implementation, covering the categories in §8.4. Include normal, zero, conflict, invalid and ownership/ordering behavior. Keep expected values independent of the code under test.
- **Defect detection:** detect and restore at least five targeted defects, including the required removed-conflict-check and early-filter defects (§10). Preserve evidence that the defective version fails and the restored version passes. Do this only in scratch code.
- **Work-count measurements:** instrument both algorithms for n = 0, 1, 10, 20, 50, 100 on distinct and identical inputs (§9). Compare actual counts with the predicted scan comparisons `n*(n-1)/2` (distinct) and `max(0,n-1)` (identical); a one-probe dictionary strategy predicts n probes. Both algorithms visit n valid occurrences. Count different kinds of operations separately; do not report their ratio as elapsed-time speedup.
- **Complexity defense:** explain expected hash-table work versus worst-case scans, grouping and sorting costs, and storage for distinct identities plus the report. Do not call the full pipeline linear merely because dictionary lookup is expected constant time. Optional timing is not a substitute for logical work measurements.
- **Review and refactor:** inspect requirements, function boundaries, names, error behavior, input/output ownership, algorithm selection, and tests. Review the tests themselves, not just their pass count. Resolve blocking issues and repeat all checks after changes.

## 7. Evidence, acceptance and independent mastery

Use the brief's §§11–14 as the definitive project assessment. Record actual evidence with your implementation; do not report a checker specification or a mentor's reference execution as your own work.

| Required evidence | What to retain |
|---|---|
| Requirements and design | Identity/payload policy, pseudocode, component boundaries, hand-derived main and fresh fixtures. |
| Independent code | Both required report functions, their helpers and reviewable source. |
| Testing | Baseline output and exit status; six independent fixtures; five or more detected/restored defects, including the two mandatory defects. |
| Algorithm analysis | Prefix invariant, aggregation and ordering explanation, measured work counts for both distributions, space reasoning. |
| Review | Findings, before/after changes, failed and repaired tests, unresolved limitations. |
| Reproduction | OS, actual interpreter, commands, results, dependency declaration. |
| Independent mastery | `find_paid_order(rows, target_id)` with required tests, status-update policy note, defense answers and AI-use record. |

The independent lookup extension is not part of the baseline six-field report. It must validate the whole batch and target under the same rules, return a fresh four-field dictionary for a paid match, return `None` for absent/cancelled identities, and raise `ValueError` on invalid input or conflicts. Complete the seven required lookup checks in §11.1 without AI. Write the status-update design note (§11.2) and defend the implementation (§11.3); do not add update semantics to the required baseline.

All ten project gates in §14 are mandatory: contract, functional correctness, negative behavior, ownership, algorithm design, verification, complexity, readability and safety, independent mastery, and reproducibility. The provisional rubric in the brief allocates 35/25/15/15/10 points to correctness, testing, algorithm/complexity, ownership/readability/safety, and independent defense/reproducibility respectively. Suggested threshold: 85/100 **and every mandatory gate satisfied**. Approved shared assessment standards take precedence when available. A numerical score cannot excuse a hidden conflict or input mutation.

Project acceptance is necessary but not sufficient for module completion. The category roadmap additionally requires independent exercise evidence, explanation and demonstration of collection processing, appropriate data-structure selection and growth estimation. Consult the module completion gate (linked in §10) when available; do not treat this index as a replacement. If a critical check fails, return to its owning lesson and rerun the verification with unchanged expectations after repair.

## 8. Safety, privacy and AI-assisted work

Use only synthetic records in a disposable local directory. Do not use customer data, account details, credentials or real transaction logs. The component is designed for ordinary bounded Python values; it is not a hardened parser for arbitrary executable objects. Validate data before business filtering; do not execute record contents as code, log raw payloads, silently accept malformed rows or send data to external services. Local limits are not a complete security boundary for a deployed service.

Attempt design and initial coding independently. AI may help explain a failure or review a proposed change after that attempt, but inspect every change, preserve tests, run independent checks and record assistance accurately. Keep the independent lookup and fresh fixture free of AI-generated solutions. Do not fabricate outputs, measurement counts, or claims of completion. Reference solutions, if requested after the attempt, are for comparison rather than substitution for independent work.

## 9. Status and progression

Record your own status as `Not started`, `In progress`, `Blocked`, `Ready for review` or `Accepted` (suggested tracking labels). This blank tracker does not assert actual learner progress. Mark `Accepted` only with evidence for every project gate.

| Activity | Learner status / evidence |
|---|---|
| Prerequisite and entry check | Not recorded |
| M1–M5: design and implementations | Not recorded |
| M6: baseline and independent checks | Not recorded |
| M7: measurements and review | Not recorded |
| M8: independent variation and defense | Not recorded |
| Project acceptance | Not established |
| Module completion | Not established |

For unresolved issues, record the failing fixture, actual result, expected result, owning lesson and remediation action. Keep the original curriculum paths intact. If a link is unavailable in a partial distribution, obtain the corresponding scheduled file at its original path before relying on it; do not rename or invent a substitute.

## 10. Related module documentation

- [Module README](../README.md) — module overview and lesson navigation.
- [Module roadmap](../roadmap-Problem-Solving-Collections-and-Algorithmic-Habits.md) — prescribed learning sequence.
- [Practice questions](../practice-questions.md) — independent theory, tracing and implementation assessment.
- [Completion gate](../completion-gate.md) — evidence-based module exit requirements.

These module-level documents are separate scheduled entries; availability depends on the curriculum release. Return here after project review to locate the module assessment. Do not advance to subsequent curriculum material merely because a Markdown file has been read or a checker has been supplied.
