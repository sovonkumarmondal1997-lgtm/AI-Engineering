# Module 03 — Projects

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C01-Programming and Computational Thinking Foundations/`  
**Module:** `03-Control-Flow-and-Iteration/`  
**Directory:** `Projects/`  
**Level:** Core · Beginner integration · Local-only

## 1. Purpose and project index

Use this directory after studying the nine control-flow lessons. Its purpose is to turn theoretical knowledge into independently demonstrable programming ability: specify a finite task, implement conditions and bounded loops, trace state, test edge cases, reconcile results and explain why the program works.

| Project | Purpose | Prerequisites | Learner status (initial) |
|---|---|---|---|
| [01 — Transaction Classifier and Summary](01-transaction-classifier-and-summary.md) | Validate synthetic transactions, assign mutually exclusive labels, aggregate counts and amounts, verify a reconciled report | Module 01 design/correctness work, Module 02 values and operators, all nine Module 03 lessons | Not assessed |

There is one integrated project in this directory. The linked brief is the authoritative working specification for the lab's schema, rules, examples, tests and tasks. This index is a navigation and execution guide; it does not replace that brief or introduce another project.

```text
03-Control-Flow-and-Iteration/
└── Projects/
    ├── 01-transaction-classifier-and-summary.md
    └── README.md
```

The project is a local educational rule engine, not an actual fraud model, ledger, payment approval service or machine learning application. The category labels have synthetic meanings only. There is no requirement to implement a stage-level project repository here.

## 2. Prerequisites and readiness

Complete the earlier computational-thinking and core-language work: problem decomposition, decision tables, preconditions and postconditions, basic correctness reasoning, interpreter and terminal usage, variables, Boolean and numeric operators, lists, dictionaries, strings, exact types, mutability and truthiness. The previous modules' individual approval and your demonstrated mastery are separate matters; do not infer either from a filename.

Review the nine lessons in order. The final column describes the application to this project rather than repeating each lesson.

| Lesson | Capability to demonstrate |
|---|---|
| [01 — Conditionals, guards and Boolean logic](../SC01-Conditionals-Boolean-Logic-and-Expressions/01-conditionals-guards-and-boolean-logic.md) | Validate before comparing; classify using mutually exclusive branches. |
| [02 — Short-circuiting and conditional expressions](../SC01-Conditionals-Boolean-Logic-and-Expressions/02-short-circuiting-chained-comparisons-and-conditional-expressions.md) | Prevent invalid operations; distinguish zero from missing. |
| [03 — For and while loops](../SC02-Loops-Iteration-Tools-and-Collection-Predicates/03-for-while-loops-and-loop-control.md) | Traverse a finite list and maintain counters and totals. |
| [04 — Range, enumerate, zip and reversed](../SC02-Loops-Iteration-Tools-and-Collection-Predicates/04-range-enumerate-zip-and-reversed.md) | Preserve one-based positions with `enumerate`. |
| [05 — Nested loops and loop control](../SC02-Loops-Iteration-Tools-and-Collection-Predicates/05-nested-loops-break-continue-pass-and-loop-else.md) | Explain why invalid records must not stop the batch. |
| [06 — Any, all and sorted](../SC02-Loops-Iteration-Tools-and-Collection-Predicates/06-any-all-and-sorted-in-control-flow.md) | Check required fields and reason about collection-wide conditions and report ordering. |
| [07 — Structural pattern matching](../SC03-Pattern-Matching-and-Assignment-Expressions/07-structural-pattern-matching.md) | Explain shape matching versus validation; optional alternate design. |
| [08 — Assignment expressions](../SC03-Pattern-Matching-and-Assignment-Expressions/08-assignment-expressions-and-walrus-operator.md) | Reason about assignment and evaluation; choose ordinary assignment where clearer. |
| [09 — Loop correctness and trace testing](../SC04-Loop-Correctness-and-Trace-Testing/09-loop-termination-invariants-and-basic-trace-tests.md) | Prove prefix invariants and progress; verify a trace. |

Before beginning, complete the diagnostic in Section 2 of the project brief on paper: predict the threshold labels; distinguish `True`, `0` and missing amounts; explain `all([])`; and trace valid–invalid–valid rows. If a prediction is wrong, revisit the owning lesson before proceeding. The small supplied function wrapper and import-based checks are scaffolding for Module 04, not a requirement to know advanced function design. Do not force every construct above into the solution when ordinary branches and a finite `for` loop are clearer.

## 3. Environment and workspace

| Requirement | Setup |
|---|---|
| Interpreter | Existing trusted Python installation; 3.12 learning baseline, 3.13 also suitable for the constructs used. Record actual version. |
| Tools | Text editor, local terminal, writable personal scratch directory. |
| Dependencies | Python built-ins and standard library only; no third-party packages or installation step. |
| Inputs | Embedded synthetic Python objects, no downloads or customer records. |
| Infrastructure | Ordinary local computer; no GPU, cloud, database, API or network service required. |

Open a terminal and check the interpreter:

```sh
python --version
```

Use `python3 --version` or `py -3 --version` if that is your working interpreter command. Substitute that same command for `python` below. Work with your chosen interpreter, not the Python interactive prompt when entering shell commands. Do not run the tests with `-O` or `-OO`, since the acceptance checks rely on assertions; the supplied test script also rejects optimized execution.

Use a new learner-owned directory outside the curriculum tree. The brief suggests this workspace:

```text
transaction-classifier-lab/         (learner workspace only)
├── transaction_classifier.py      (Section 6.3 implementation)
├── test_transaction_classifier.py (Section 8.2 acceptance checks)
├── evidence.md                    (your design and observed evidence)
├── demo.py                        (optional, Section 6.4)
└── measure.py                     (optional, Section 9)
```

The Python files are to be created from your work and the supplied brief; they are not bundled in this index. This is not an expansion of the original curriculum tree. Do not overwrite an existing project, copy secrets, install unnecessary dependencies or create deployment infrastructure. Use your editor or file manager to create the directory and files. Open the terminal in that directory before running commands.

## 4. Project contract at a glance

Refer to Section 4 of the brief for the full functional and non-functional requirements (FR-01–08, NFR-01–07). The following quick reference must be read with that contract.

- Batch: exact built-in list, zero to 1,000 entries. Non-list or oversized input returns a two-key `BATCH_REJECTED` result (`BATCH_TYPE` or `BATCH_SIZE`); no partial row report.
- Record: exact built-in dictionary, exactly `transaction_id` and `amount_minor`. ID is an exact string of 1–16 ASCII alphanumeric characters; amount is an exact integer, 0–100,000 inclusive. Boolean, string and float amounts are rejected; zero is valid. Do not coerce or normalize fields.
- Rejection order: `ROW_TYPE` → `ROW_SCHEMA` → `ID_INVALID` → `AMOUNT_TYPE` → `AMOUNT_RANGE`. The first failure wins. Rejected rows have label `REJECTED` and reported amount `None`; processing continues.
- Repeated IDs represent separate physical occurrences; no deduplication. Original one-based row order is retained.

| Valid amount (minor units) | Label |
|---:|---|
| 0–4,999 | `ACCEPT` |
| 5,000–9,999 | `REVIEW` |
| 10,000–100,000 | `HIGH_REVIEW` |

Use integer minor units throughout. An admitted batch has status `PROCESSED`, including empty and all-rejected batches. `accepted_count` includes all three valid bands, not just the `ACCEPT` label. The report contains `input_count`, `accepted_count`, `rejected_count`, `total_minor`, the three fixed-order `categories` and the original-order `rows`. Each row result is `(position, label, reason, amount_minor)`; valid rows have reason `None`. All three categories exist even when empty.

The logical architecture is **batch admission → row validation → classification → count and amount aggregation → reconciled report**. A failed envelope takes the separate batch-rejection path. The reference operation is `classify_batch(transactions)`; keep the interface unchanged for the original acceptance suite.

Reconciliation requires all of the following, not merely a correct grand total:

- `accepted_count + rejected_count == input_count == len(rows)`.
- Category counts sum to `accepted_count`; category amount totals sum to `total_minor`.
- Each row is represented exactly once in input order; its label, rejection reason and amount satisfy the contract.
- Each category's count and amount agree with exactly its corresponding valid rows. Rejected amounts contribute nothing.

## 5. Recommended execution sequence

The brief estimates 4–7 focused hours including independent work and remediation. Treat that as planning guidance, not a completion condition.

| Step | Work to perform | Checkpoint in the brief |
|---|---|---|
| 1 | Read the requirements and derive decision table, input/output contract and failure priority. | Sections 1–4 |
| 2 | Draw the control flow and trace the worked batch before running anything. | Sections 5–6.1 |
| 3 | Build the smallest correct implementation in stages. Use the reference to review your reasoning, not as a substitute for it. | Sections 6.2–6.3 |
| 4 | Save the implementation and optionally run the demonstration. | Section 6.4 |
| 5 | Explain establishment, preservation, postcondition and the decreasing `n - k` measure. | Section 7 |
| 6 | Write expected results, run the original acceptance checks, and review discrepancies. | Section 8 |
| 7 | Detect a deliberate defect, restore the baseline and rerun; review resources and safety. | Sections 8.3–9 |
| 8 | Independently complete tasks A, B and C, with D optional; retain original tests. | Section 10 |
| 9 | Review, record evidence, defend the design and assess the seven mastery areas. | Section 11 |

### Run the worked example (optional demonstration)

Save the implementation from Section 6.3 as `transaction_classifier.py`. Save the demonstration block in Section 6.4 as `demo.py`. Run in the scratch directory:

```sh
python demo.py
```

Expected summary for the nine-row worked fixture (prediction, not evidence of your own execution):

```text
status PROCESSED
input_count 9
accepted_count 6
rejected_count 3
total_minor 129998
ACCEPT {'count': 2, 'total_minor': 4999}
REVIEW {'count': 2, 'total_minor': 14999}
HIGH_REVIEW {'count': 2, 'total_minor': 110000}
```

Nine ordered row results follow; compare them against the complete expected output in Section 6.4. The reference implementation module defines the operation and does not display a report when invoked directly. The demonstration is not the acceptance suite.

### Run the acceptance checks (mandatory)

Save the Section 8.2 test block as `test_transaction_classifier.py` in the same scratch directory, retaining the original expectations. Run:

```sh
python test_transaction_classifier.py
```

Expected final line:

```text
PASS: 29 row cases, 5 envelope cases, 4 batch scenarios, reconciliation checks
```

A successful run has exit status zero and no failed assertion. The 38 specified scenarios include boundary, malformed, empty, all-rejected, repeated-ID and maximum-batch cases. The eight-row mixed acceptance fixture is distinct from the nine-row worked demonstration. It has six valid and two rejected records and the same total, 129,998 minor units. Do not mistake their different input/rejection counts for an error.

For optional timing observations, create `measure.py` from Section 9 and run `python measure.py`. Expect nine lines (three trials at each of 10, 100 and 1,000 rows); times vary by environment. Timing is not an acceptance SLA. No `pytest` installation is necessary for the supplied script.

## 6. Acceptance, independent work and evidence

Use the brief's Section 11 as the project-level acceptance contract. The module gate will additionally assess the theoretical and independent module competencies. The following is a navigation checklist, not a replacement gate.

| Acceptance area | Required evidence |
|---|---|
| Specification | Explicit input/output contract, decision table, first-failure rules and accepted-versus-`ACCEPT` distinction. |
| Implementation | Independent working solution; exact ordered outcomes and totals; no input mutation. |
| Correctness | One outcome per row; per-band and global reconciliation; finite traversal, prefix invariant and decreasing measure. |
| Testing | Original suite and fresh independently predicted threshold and invalid cases; empty/all-rejected/maximum/oversized inputs. |
| Debugging | Meaningful deliberate defect detected by unchanged expectations; restore and rerun. |
| Adaptation | Task B revised rule contract, separate implementation and independently derived tests. |
| Engineering and evidence | Local synthetic inputs, resource reasoning, review, actual commands/results, limitations and independent defense. |

Complete Task A (rebuild without AI-generated solution), Task B (6,000 and 12,000 thresholds; 80,000 maximum; separate suite), and Task C (fresh mixed trace and defect recovery). Task D (alternate indexed loop or structural matching) is optional. Preserve the baseline and its tests. A correct total does not prove correct category or row results. The brief's suggested rubric requires independent performance in every one of the seven core areas and no hard vetoes. Do not claim module completion just because a reference implementation passes its own tests.

Record evidence in your workspace, using the approved shared coding-exercise, test-plan, code-review and completion-evidence templates when available. If unavailable, use the provisional fields in Section 11.1 of the brief and record the missing compliance dependency. Retain the following deliverables:

| Deliverable | What to retain |
|---|---|
| Design | Requirements, decision table, pseudocode or diagram, and a hand-worked trace. |
| Implementation | Your baseline script and distinct independent variants. |
| Verification | Original acceptance script, fresh case inputs and expected/actual outcomes, command and exit status, interpreter and OS, source version or hash. |
| Correctness and debugging | Invariant and termination argument, complete trace, mutation prediction/failure/restoration and clean rerun. |
| Review and defense | Code review checklist, design trade-off note, answers to defense questions, any reviewer or AI assistance disclosure, unresolved limitations. |

Record expected values before execution and preserve failed results. In the mandatory independent phase, do not use AI to implement, derive answers, debug or supply the defense for you. Mark actual learner evidence `Not assessed`, `Needs remediation` or `Passed`; use the approved stage standard for formal sign-off. Never invent a reviewer approval.

## 7. Troubleshooting, safety and limitations

| Symptom | First verification or remediation |
|---|---|
| Python command not found | Check the trusted installation and interpreter alias; use one consistently. |
| Cannot import `transaction_classifier` | Check that both files have the exact names and are in the same scratch directory; avoid naming them `copy.py` or `time.py`. |
| Direct implementation execution prints nothing | Run the demonstration or tests, which call the function. |
| Assertion failure | Preserve the failing input and actual output; compare the first wrong row with the decision table; fix the code, rerun unchanged tests. |
| Wrong threshold label | Check highest-threshold-first ordering and equality at 5,000 and 10,000. |
| Row after invalid input missing | Inspect accidental `break` or incomplete control paths; use the trace. |
| Correct total, incorrect report | Check row labels, per-category counts/amounts and ordered positions independently. |
| Tests report optimized execution | Run without `-O`/`-OO`; check the environment if optimization persists. |
| Unexpected runtime error or no progress | Stop the run, preserve a small synthetic fixture and inspect state transitions. Do not retry indefinitely or return false success. |

The program assumes ordinary built-in objects, finite lists and no concurrent modification or hostile objects. A 1,000-row limit is not a byte-size limit for untrusted external input. Do not process live financial data, credentials, real account details or untrusted code. Do not silently truncate oversized inputs or replace invalid amounts with invented values. No persistence, deduplication, deployment, external serialization, production security guarantees or performance SLA is provided. Keep scratch files private, avoid disclosing unnecessary local paths, and retain only useful synthetic evidence. Remove temporary instrumentation from the accepted baseline and rerun tests. Work locally and do not delete curriculum files during cleanup.

## 8. Status, navigation and handoff

| Status dimension | Initial state for this index |
|---|---|
| Project specification | Available as a reviewed candidate; formal freeze not established. |
| Learner implementation and execution | Not assessed |
| Independent tasks A–C and defense | Not assessed |
| Project mastery | Not assessed |
| Shared-template approval and module completion | Pending verification |

The project brief and nine lesson files are linked above. The following original paths are **scheduled supporting documents**, not yet available as verified files when this index is prepared; use them once delivered and approved. Paths are relative to `Projects/` and are shown as text rather than working hyperlinks until the files are present.

| Scheduled path | Purpose |
|---|---|
| `../README.md` | Module overview and complete navigation |
| `../completion-gate.md` | Formal module exit requirements, including project evidence |
| `../practice-questions.md` | Independent concept, trace and implementation assessment |
| `../roadmap-Control-Flow-and-Iteration.md` | Original module roadmap and learning sequence |

The original tree locates the shared stage-level templates under `../../../00-Shared_Standards_and_Templates/`; the stage governance file paths are under `../../00-Stage-1-Overview/SC02-Engineering-Verification-Sources-and-Completion/`. Verify their actual approved contents before using them for formal sign-off. The roadmap requires classification once per valid occurrence, accepted-plus-rejected reconciliation, independent threshold cases and termination; those are also required by the project brief. When the actual module gate is available, compare its requirements against this index and the brief, record any discrepancy and seek approval before modifying an approved artifact. The index alone cannot award mastery or supersede the gate.

After successfully completing and defending the project and satisfying the module gate, continue to Module 04 to learn reusable function contracts and separation of responsibilities. Later modules address collection algorithms, deduplication, persistence, configuration, error recovery and production engineering. Do not add those prematurely to this local integration exercise.
