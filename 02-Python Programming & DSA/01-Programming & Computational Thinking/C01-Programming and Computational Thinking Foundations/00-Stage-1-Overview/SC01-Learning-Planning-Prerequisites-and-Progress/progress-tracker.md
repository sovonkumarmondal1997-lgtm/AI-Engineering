# Stage 1 Progress Tracker

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C01-Programming and Computational Thinking Foundations/`  
**Module:** `00-Stage-1-Overview/`  
**Subcategory:** `SC01-Learning-Planning-Prerequisites-and-Progress/`  
**Tracker schema:** 1.0 (initial editable snapshot)  
**Learner:** __________ · **Last learner review:** __________ · **Evidence workspace:** __________

## 1. Purpose and operating instructions

This is your working record of what you can actually demonstrate, not a list of files you downloaded. Keep it open beside [learning-plan.md](learning-plan.md), [prerequisite-and-learning-sequence.md](prerequisite-and-learning-sequence.md) and [core-vs-specialist-topic-map.md](core-vs-specialist-topic-map.md). Use the topic map to decide depth, the prerequisite guide to decide admission, the learning plan to schedule practice, and this tracker to record outcomes. The owning lesson, project specification and completion gate determine acceptance. This tracker does not replace them.

Start with a single row and its evidence record. Do not fill every row at once. Before a session, select an admitted topic and state what you expect to demonstrate. During it, preserve your prediction, attempt and actual observations. After it, update the status, link the evidence and set the next action. Review the current module at least weekly and at every gate. The tracker is plain Markdown; a text editor is sufficient. No Python, spreadsheet, database, network account or paid tool is required to maintain it.

Learning outcomes: distinguish exposure from independent competence; maintain traceable evidence; calculate progress without inflating it; recognize prerequisite and safety blockers; revisit a stale or failed competency; defend module and project completion honestly. Use the example now to understand the record format, but defer its coding portion until M02-11 is admitted.

### 1.1 Four separate records

| Record | Unit | Authority | Never inferred from |
|---|---|---|---|
| Curriculum production | Scheduled file | Author's review and freeze record | Reading or learner scores |
| Learner mastery | Named lesson or competency | Independent evidence and applicable criteria | Generated files, hours or copied answers |
| Project admission/acceptance | Named project and defined scope | Prerequisites, actual project acceptance contract and test evidence | Folder existence, admission alone or a reference implementation |
| Gate decisions | Module/category/stage | Applicable owning gate and evidence review | Average percentage or number of files generated |

The original file-generation order remains unchanged. The teaching order in Section 5 follows File 003, including non-consecutive lesson numbers. The ten stage repositories are stored under M00 but are not M00 learning prerequisites. Later Stage 1 topics are deferred in time, not automatically optional; extra specialist depth requires a concrete reason. The legacy `00-Stage-3-Overview/` name belongs to the actual `02-Data Structures & Algorithms/` tree; use the next boundary file for that handoff. Do not introduce an invented separate stage.

## 2. Status, evidence and transition rules

A dash (`—`) in an editable register means unassessed/no recorded evidence, not failure or confirmed nonparticipation. Once you know your actual situation, select one of these statuses. Use the same vocabulary throughout; no percentage is assigned to a status.

| Code | Meaning | Required evidence or action |
|---|---|---|
| NS | Not started / not attempted | Confirm no attempt; identify entry conditions |
| L | Learning | Record the current explanation, prediction or guided activity |
| P | Practiced | Record actual attempt and result; may be guided; independence not yet established |
| AE | Awaiting evidence | Identify which required result, review or artifact is missing |
| V | Verified | Independent explanation and task, applicable tests/cases passed, valid evidence reviewed against criteria |
| NR | Needs remediation | Record demonstrated failure, cause or investigation, and fresh reassessment |
| B | Blocked | Identify unmet prerequisite, unavailable required material, unsafe environment or other blocking condition |
| D | Deferred | State a justified later activation point; does not remove a mandatory row |
| R | Revisit | Prior evidence needs refreshing or a later depth is due; record the reason and scope |

These codes are tracker-local. Topic-map F/P/E/A/S/R and depth D1–D4 are separate classification fields: in particular, status P means practiced, whereas class P means mandatory professional foundation. A revisit reminder alone does not invalidate current valid evidence: use R as current status only if the required evidence is stale or needs reassessment. Otherwise retain V and record a future revisit action separately. A newly required higher-depth outcome gets its own evidence record; do not erase an earlier valid foundational demonstration.

```text
NS -> L -> P -> AE -> V
             |    |
             +----+-> NR -> L/P -> AE -> V (fresh evidence)
Any status -> B (blocking condition) -> reassess -> appropriate status
NS/L -> D (activation trigger recorded) -> reassess
V -> R (evidence no longer sufficient) -> fresh assessment -> V or NR/B
```

This is a normal flow, not a requirement to spend time in every state. A diagnostic can directly verify a competency if all required evidence and owning criteria are met. Record every transition with date, old/new status, reason and evidence ID. If evidence is missing use AE; if evaluation cannot proceed use B; if an assessed requirement fails use NR. Reopening a verified row invalidates dependent gate decisions that rely on it until the reviewer establishes whether the gap matters. Never discard the historical result. Resolve conflicts in favor of the actual owning gate; if it is unavailable, a practice result may be recorded but formal acceptance remains blocked.

### 2.1 Verification checklist (per competency)

- [ ] I named the exact lesson/requirement and the applicable acceptance criteria, version and depth.
- [ ] I wrote expected results before implementation (or before checking the result of an independent task).
- [ ] I completed a new task without AI, copying or the reference solution; permitted ordinary documentation was declared.
- [ ] I can explain the reasoning, observed output and relevant trade-off, including a counterexample or boundary case.
- [ ] I checked normal, boundary and relevant failure/invalid cases; for paper-first work, use hand traces and expected-case comparisons rather than demanding executable tests.
- [ ] I reviewed at least one failure or unresolved item; I retained original attempts and retested after correction, or explained why the item remains open.
- [ ] I recorded the actual environment and result, assistance, evidence location and review decision; critical safety and correctness criteria are met.

All applicable checks and owning requirements must pass for V. A checkmark without evidence is not a pass. For M00 orientation, use written planning and dependency evidence, not Python coding. For M01 use paper reasoning. Later executable work requires actual runs; later project gates require integration, recovery and other evidence where specified. Do not run unbounded loops, use real customer records, upload credentials or install unknown packages to obtain evidence.

## 3. Snapshot and calculation rules

**Initial learner snapshot (unassessed, not a diagnostic result):** no learner evidence has been supplied for this tracker. All learner rows below are blank. No verified learner competency, module gate, or accepted project is being claimed. Actual time is unknown. The counts of verified *recorded* entries start at zero, but that does not mean you know nothing.

| Register | Fixed inventory | Verified/accepted records at initialization | Unassessed | Actual mastery rate |
|---|---:|---:|---:|---|
| C01 numbered technical lessons (M01–05) | 70 | 0 | 70 | Unknown |
| C01 module gates (M00–05) | 6 | 0 | 6 | Unknown |
| Later Stage 1 module gates (M06–27) | 22 | 0 | 22 | Unknown |
| C01 module projects | 5 | 0 | 5 | Unknown |
| Stage-level repository projects | 10 | 0 | 10 | Unknown |
| Upstream capability checks | 19 | 0 | 19 | Unknown |

Use these calculations at weekly review. Count only distinct current rows, not the number of attempts, not historical V states, not the number of files or tests. Round only for display.

- Recorded lesson verification coverage = current V lesson rows / 70 × 100. Include all mandatory F and P rows; D/B/AE/R remain in the denominator. At initialization this is 0/70 = 0% recorded coverage, not measured ability. Report the unknown/unassessed count beside it.
- Module lesson coverage = current V rows in that module / its numbered lesson count × 100. M00 has no numbered technical lesson denominator; report its orientation gate separately. A module with all numbered lessons verified can still have an open project, review, or gate.
- C01 module gate coverage = passed current gates / 6 × 100. Later gate coverage = passed current gates / 22 × 100. Full Stage 1 module gate coverage = passed current gates / 28 × 100. Stage completion is a separate decision.
- Project acceptance coverage = accepted current project records / 5 (module projects) or / 10 (stage repositories) × 100. Never combine these counts with lesson or gate coverage; they overlap in competencies but measure different outcomes.
- Review due count = number of unique rows with a due review date at or before the chosen review date and not yet reviewed. Include current V rows with future review requirements when due; do not count the same row twice.
- Workload variance = actual focused hours − planned focused hours for a matching period; if either is missing, report unknown. Sum nonoverlapping session durations once even if several topics share a session. Separate C01 practice, later modules and stage repository builds.
- For any inventory, status counts including unassessed must sum to the denominator. Do not change a denominator to make progress look better. Optional extra S-depth lives in a separate register; exemptions require explicit approval and a recorded denominator change, not a silent deletion.

**Illustration only:** in a hypothetical week, 14 of 70 lessons are V, 5 are P, 2 are NR and 49 are unassessed. Coverage is 14/70 = 20%; 49 remain unassessed. If one V row is reopened, coverage becomes 13/70 ≈ 18.57%. If planned study was 10 hours and actual was 8.5, variance is −1.5 hours. None of these numbers describes your actual progress. A 100% recorded lesson coverage value still cannot replace the module or stage gate.

### 3.1 Curriculum file-design ledger (separate snapshot)

The authoring workflow has provisionally reviewed Files 001–003, and File 004 is the current reviewed candidate delivered with its own report. Verify the review report before recording it as accepted for your use. The prior authorization permits sequential generation despite freeze blockers; it does not grant learner gate passes.

| Scheduled file | Position (category/module) | Design state | Formal freeze |
|---|---|---|---|
| `core-vs-specialist-topic-map.md` | 001/309 · 001/206 | Reviewed candidate | Pending |
| `learning-plan.md` | 002/309 · 002/206 | Reviewed candidate | Pending |
| `prerequisite-and-learning-sequence.md` | 003/309 · 003/206 | Reviewed candidate | Pending |
| `progress-tracker.md` | 004/309 · 004/206 | Reviewed candidate | Pending |
| `stage-2-and-stage-3-boundary-map.md` | 005/309 · 005/206 | Next scheduled | Not started |

Snapshot upon delivery of File 004: 4/309 = 1.29% category files, 4/206 = 1.94% M00 files, 4/5 = 80% SC01 files generated and reviewed. Zero formally frozen files are recorded. Review reports are ancillary and do not increase the original inventory. Maintain separate authored, reviewed, approved and frozen counts as the sequence advances. For the detailed design inventory refer to the original tree and the File 001 review report; do not duplicate it into learner percentages.

## 4. Entry readiness and orientation register

Record capability evidence from the preceding Computer Fundamentals discipline, not whether its documentation exists. Use the diagnostics and activation points in File 003. Background topics do not become C01 admission blockers merely because listed. The upstream register is a reuse index, not a requirement to repeat all 19 modules now.

| ID / upstream module | Activate when / capability | Current status | Evidence ID / next action |
|---|---|---|---|

| U01 · `01-Computer-Systems-and-Digital-Literacy/` | M00/M01: distinguish input, processing, output, storage and hardware/software | — | — |
| U02 · `02-Number-Systems-and-Digital-Data-Representation/` | M00/M02: distinguish numbers, text and stored representations; revisit precision and encoding later | — | — |
| U03 · `03-Digital-Logic-and-Computer-Building-Blocks/` | M01/M03: basic truth tables and Boolean reasoning | — | — |
| U04 · `04-CPU-Organization-and-Instruction-Execution/` | M02 intuition: execution is a sequence of operations; later profiling depth | — | — |
| U05 · `05-Memory-Architecture-and-Hierarchy/` | M02/M04: RAM vs storage; later object/runtime measurements | — | — |
| U06 · `06-Storage-Devices-and-Data-Persistence/` | M07/P01: persistence and failures | — | — |
| U07 · `07-Motherboard-Buses-Devices-and-System-Boot/` | Background only for initial programming; revisit workstation/device diagnosis when needed | — | — |
| U08 · `08-Operating-Systems-and-Process-Management/` | M02: process and exit; M07/M19: I/O and process lifecycle | — | — |
| U09 · `09-Operating-System-Memory-Management/` | M02 intuition; M19/M21/M27 deeper memory context | — | — |
| U10 · `10-Filesystems-Files-and-Data-Formats/` | M00/M02: paths and text files; M07 structured files | — | — |
| U11 · `11-Terminal-Shell-and-Linux-Fundamentals/` | M00/M02: navigate and run a known command; M07/M18 operational practice | — | — |
| U12 · `12-Programs-Languages-and-Runtime-Foundations/` | M02: interpreter/runtime distinction | — | — |
| U13 · `13-Computer-Networks-and-Internet-Fundamentals/` | P07/M19: network client/server, timeouts and failure awareness, not initial M01 | — | — |
| U14 · `14-Computer-Security-Privacy-and-Reliability/` | M00 safe workspace; deepen M17 and before any external input | — | — |
| U15 · `15-Virtualization-Containers-and-Cloud-Compute-Foundations/` | Later environment/deployment work, not a C01 entry barrier | — | — |
| U16 · `16-GPU-and-AI-Accelerator-Architecture/` | Later AI infrastructure only; not a Python foundation dependency | — | — |
| U17 · `17-System-Performance-Measurement-and-Troubleshooting/` | M21/P08: baseline and resource-measurement awareness | — | — |
| U18 · `18-Developer-Workstation-and-Programming-Readiness/` | M00/M02: editor, environment and workstation readiness | — | — |
| U19 · `19-Integrated-Capstone-and-Programming-Readiness/` | Reuse existing readiness evidence; remediate only the relevant missing skills | — | — |
### 4.1 Initial readiness checkpoints

| ID | Check | Decision / evidence |
|---|---|---|
| ENTRY-00 | Safe local workspace; create/edit/reopen text file; arithmetic and basic computation | — |
| ENTRY-01 | Orientation learning plan, dependency decision and evidence understanding; basic logical reasoning | — |
| ENTRY-02 | M01 paper reasoning; actual interpreter identified and harmless script run after M02-01 | — |
| ENTRY-NET | Networking and safe mock target before P07/M19 network task | — |
| ENTRY-PERF | Matched workload and measurement awareness before M21/P08 | — |

Record admitted, blocked, or not yet evaluated, with an evidence ID. If Python is not installed, paper-first M01 can still proceed when admitted; do not misclassify it as an executable readiness pass.

### 4.2 Orientation reading and application

| ID | Original topic file | Practical record | Status / evidence |
|---|---|---|---|
| O01 | `core-vs-specialist-topic-map.md` | Classify a core outcome and a specialist extension | — |
| O02 | `learning-plan.md` | Feasible session and revision plan | — |
| O03 | `prerequisite-and-learning-sequence.md` | Explain one direct, inherited and revisit dependency | — |
| O04 | `progress-tracker.md` | Complete a real orientation evidence entry and decide status | — |
| O05 | `stage-2-and-stage-3-boundary-map.md` | Distinguish C01 from formal DSA and resolve labels using owning file | — |
| O06 | `ai-assisted-coding-verification-rules.md` | State assistance boundary and independent verification rule | — |
| O07 | `project-acceptance-and-evidence-standard.md` | Distinguish admission, implementation and acceptance | — |
| O08 | `source-and-version-register.md` | Locate environment/version evidence and source policy | — |
| O09 | `stage-completion-gates.md` | Explain gate criteria and critical veto | — |
| O10 | M00 `README.md` and project overview | Navigate the planned tree; preview projects without implementing | — |

These are orientation records, not part of the 70 numbered lessons. Some files may not yet exist; record B for an actual unavailable required item and use a provisional activity only within its known scope. M00 gate stays open until its actual requirements can be reviewed.

## 5. C01 technical lesson register (70 rows)

Use the exact module directory in each heading and the original SC prefix to find the lesson; the full subcategory name is in the original tree. ID Mxx-yy is stable, order is the teaching sequence (not file-generation sequence). Class F/P and the expected independent demonstration are carried from Files 001 and 003. The check is a planning target, not a substitute for the actual lesson's mastery criteria. Update the last two columns with a current status and latest evidence ID plus next action/date. Keep detailed attempts in Section 8. All rows inherit module admission and any additional dependencies in File 003.

### 5.1 M01 — `01-Computational-Thinking-and-Program-Design/` (11 lessons)

| ID / order | Original SC / filename | Class | Independent readiness check | Status | Evidence / next action |
|---|---|---|---|---|---|

| M01-01 / 1 | SC01 / `01-algorithms-programs-and-data.md` | F | Distinguish an algorithm, program and data using a written example. | — | — |
| M01-02 / 2 | SC01 / `02-values-expressions-statements-and-variables.md` | F | Label values, expressions and statements in a hand trace. | — | — |
| M01-03 / 3 | SC01 / `03-input-process-output.md` | F | Identify inputs, processing and outputs of a calculation. | — | — |
| M01-04 / 4 | SC01 / `04-sequence-selection-iteration-and-abstraction.md` | F | Trace sequential, branching and repeated steps without Python. | — | — |
| M01-05 / 5 | SC02 / `05-problem-decomposition.md` | F | Split a requirement into bounded subtasks with named responsibilities. | — | — |
| M01-07 / 6 | SC02 / `07-pseudocode-flowcharts-and-dry-runs.md` | F | Write pseudocode and dry-run normal and edge examples. | — | — |
| M01-08 / 7 | SC02 / `08-state-and-state-modelling.md` | F | Record state before and after every change. | — | — |
| M01-06 / 8 | SC03 / `06-preconditions-postconditions-and-edge-cases.md` | P | State valid inputs, promised outputs and boundary cases. | — | — |
| M01-09 / 9 | SC03 / `09-requirements-constraints-and-test-cases-before-coding.md` | P | Derive expected cases from requirements before implementation. | — | — |
| M01-10 / 10 | SC03 / `10-loop-invariants-and-basic-correctness-reasoning.md` | P | Explain what remains true and why a bounded paper loop stops. | — | — |
| M01-11 / 11 | SC03 / `11-debugging-by-tracing-and-checking-assumptions.md` | P | Locate the first divergent state and correct the assumption. | — | — |

### 5.2 M02 — `02-Python-Core-Language-and-Data-Types/` (23 lessons)

| ID / order | Original SC / filename | Class | Independent readiness check | Status | Evidence / next action |
|---|---|---|---|---|---|

| M02-01 / 1 | SC01 / `01-python-files-interpreter-repl-and-indentation.md` | F | Open the correct interpreter and run a harmless script. | — | — |
| M02-02 / 2 | SC01 / `02-comments-naming-keywords-and-reading-syntax-errors.md` | F | Identify and fix an indentation or syntax mistake. | — | — |
| M02-03 / 3 | SC01 / `03-variables-basic-types-and-none.md` | F | Explain names, values and None without memory-address assumptions. | — | — |
| M02-04 / 4 | SC01 / `04-input-print-and-console-formatting.md` | F | Distinguish text input from a calculated value; predict output. | — | — |
| M02-05 / 5 | SC02 / `05-integer-float-complex-bool-and-numeric-representations.md` | F | Choose an appropriate numeric type and explain bool awareness. | — | — |
| M02-06 / 6 | SC02 / `06-operators-and-precedence.md` | F | Predict arithmetic and comparison results with parentheses. | — | — |
| M02-07 / 7 | SC02 / `07-floating-point-precision-rounding-and-isclose.md` | P | Explain approximate floating-point comparison and rounding limits. | — | — |
| M02-08 / 8 | SC02 / `08-decimal-fractions-and-choosing-numeric-types.md` | P | Choose an intentional money or measurement representation. | — | — |
| M02-09 / 9 | SC03 / `09-strings-indexing-slicing-and-formatting.md` | F | Trace string indexing, slicing and formatting. | — | — |
| M02-10 / 10 | SC03 / `10-string-methods-split-join-strip-and-search.md` | F | Split, clean and join a synthetic string. | — | — |
| M02-11 / 11 | SC04 / `11-lists-mutation-copying-and-aliasing.md` | P | Predict mutation and aliasing for a list. | — | — |
| M02-12 / 12 | SC04 / `12-list-methods-nested-lists-and-shallow-vs-deep-copy-basics.md` | P | Distinguish shared inner lists from independent copies. | — | — |
| M02-13 / 13 | SC04 / `13-tuples-and-unpacking.md` | F | Unpack a tuple and explain its structural immutability. | — | — |
| M02-14 / 14 | SC04 / `14-tuple-methods-starred-unpacking-and-swap.md` | F | Trace starred unpacking and a swap. | — | — |
| M02-15 / 15 | SC05 / `15-dictionaries-and-lookups.md` | F | Retrieve a value by its key. | — | — |
| M02-16 / 16 | SC05 / `16-dictionary-methods-iteration-get-update-and-missing-keys.md` | P | Distinguish a missing key and a present value; observe iteration. | — | — |
| M02-17 / 17 | SC05 / `17-sets-and-unique-values.md` | F | Use set membership to reason about uniqueness. | — | — |
| M02-18 / 18 | SC05 / `18-set-operations-frozenset-and-membership.md` | F | Compare set operations and frozenset use. | — | — |
| M02-19 / 19 | SC06 / `19-type-conversion-and-truthiness.md` | F | Predict conversions and truth values; use controlled valid inputs. | — | — |
| M02-20 / 20 | SC06 / `20-mutability-and-immutability.md` | P | Trace mutable versus immutable values and nested contents. | — | — |
| M02-21 / 21 | SC06 / `21-object-identity-is-equality-and-hashability.md` | P | Distinguish identity, equality and suitability as a key. | — | — |
| M02-22 / 22 | SC06 / `22-builtins-len-sum-min-max-abs-round-and-type.md` | F | Choose built-ins and predict results for defined domains. | — | — |
| M02-23 / 23 | SC06 / `23-none-sentinels-and-missing-vs-empty-values.md` | P | Distinguish missing, None, empty and zero. | — | — |

### 5.3 M03 — `03-Control-Flow-and-Iteration/` (9 lessons)

| ID / order | Original SC / filename | Class | Independent readiness check | Status | Evidence / next action |
|---|---|---|---|---|---|

| M03-01 / 1 | SC01 / `01-conditionals-guards-and-boolean-logic.md` | F | Trace a guard at a threshold, including equality. | — | — |
| M03-02 / 2 | SC01 / `02-short-circuiting-chained-comparisons-and-conditional-expressions.md` | F | Predict short-circuit behavior and comparison outcomes. | — | — |
| M03-03 / 3 | SC02 / `03-for-while-loops-and-loop-control.md` | F | Trace for/while and identify progress toward termination. | — | — |
| M03-04 / 4 | SC02 / `04-range-enumerate-zip-and-reversed.md` | F | Trace range, enumerate, zip and reversed on small inputs. | — | — |
| M03-05 / 5 | SC02 / `05-nested-loops-break-continue-pass-and-loop-else.md` | F | Explain nested loops, break/continue and loop else. | — | — |
| M03-06 / 6 | SC02 / `06-any-all-and-sorted-in-control-flow.md` | F | Explain any/all on empty inputs and choose sorted when appropriate. | — | — |
| M03-07 / 7 | SC03 / `07-structural-pattern-matching.md` | F | Trace a simple match with a fallback and compare with if. | — | — |
| M03-08 / 8 | SC03 / `08-assignment-expressions-and-walrus-operator.md` | F | Explain assignment-expression behavior and prefer clarity. | — | — |
| M03-09 / 9 | SC04 / `09-loop-termination-invariants-and-basic-trace-tests.md` | P | Write a trace, invariant and bounded termination argument. | — | — |

### 5.4 M04 — `04-Functions-Scope-and-Functional-Programming/` (17 lessons)

| ID / order | Original SC / filename | Class | Independent readiness check | Status | Evidence / next action |
|---|---|---|---|---|---|

| M04-01 / 1 | SC01 / `01-functions-parameters-and-return-values.md` | F | Specify a function contract and distinguish return from printing. | — | — |
| M04-02 / 2 | SC01 / `02-function-arguments-defaults-and-docstrings.md` | F | Call functions with arguments and explain defaults and docstrings. | — | — |
| M04-03 / 3 | SC01 / `03-argument-binding-object-sharing-and-mutable-defaults.md` | P | Predict binding and mutable default behavior across calls. | — | — |
| M04-04 / 4 | SC01 / `04-args-kwargs-and-call-site-unpacking.md` | F | Trace unpacked positional and keyword arguments. | — | — |
| M04-05 / 5 | SC01 / `05-positional-only-keyword-only-and-star-argument-design.md` | P | Design explicit positional-only and keyword-only interfaces. | — | — |
| M04-06 / 6 | SC02 / `06-scope-lifetime-and-global-state.md` | P | Trace local and global names and explain state ownership. | — | — |
| M04-07 / 7 | SC02 / `07-legb-namespaces-and-name-resolution.md` | F | Resolve names using the relevant scope rules. | — | — |
| M04-08 / 8 | SC03 / `08-first-class-functions-and-callables.md` | F | Pass a function as a value and call it. | — | — |
| M04-11 / 9 | SC02 / `11-closures-and-captured-variables.md` | F | Trace a returned closure and captured names. | — | — |
| M04-12 / 10 | SC02 / `12-nonlocal-and-late-binding-pitfalls.md` | P | Explain nonlocal and diagnose late binding. | — | — |
| M04-09 / 11 | SC03 / `09-lambda-expressions-and-when-not-to-use-them.md` | F | Choose a named function or a simple lambda for readability. | — | — |
| M04-10 / 12 | SC03 / `10-map-filter-reduce-and-sorting-with-key-functions.md` | F | Predict map/filter and key-based sorting on small inputs. | — | — |
| M04-13 / 13 | SC04 / `13-pure-functions-and-side-effects.md` | P | Separate calculation from I/O and mutation. | — | — |
| M04-14 / 14 | SC04 / `14-pure-functions-immutability-and-higher-order-functions.md` | P | Use a higher-order function without unwanted mutation. | — | — |
| M04-15 / 15 | SC04 / `15-function-composition-and-small-testable-interfaces.md` | P | Compose small functions with clear contracts. | — | — |
| M04-16 / 16 | SC04 / `16-assertions-table-driven-examples-and-edge-case-checks.md` | P | Derive a table of independent expected values and edge cases. | — | — |
| M04-17 / 17 | SC04 / `17-function-design-review-and-refactoring-checklist.md` | P | Refactor while preserving independently verified behavior. | — | — |

### 5.5 M05 — `05-Problem-Solving-Collections-and-Algorithmic-Habits/` (10 lessons)

| ID / order | Original SC / filename | Class | Independent readiness check | Status | Evidence / next action |
|---|---|---|---|---|---|

| M05-01 / 1 | SC01 / `01-search-count-filter-map-and-aggregate.md` | F | Trace search/count/filter/map/aggregate using ordinary loops. | — | — |
| M05-02 / 2 | SC01 / `02-grouping-deduplication-and-sorting.md` | F | Define grouping and duplicate policy; preserve required order. | — | — |
| M05-03 / 3 | SC02 / `03-big-o-time-and-space-complexity.md` | P | Count operations and distinguish input size and auxiliary space. | — | — |
| M05-04 / 4 | SC02 / `04-choosing-lists-dictionaries-sets-stacks-and-queues.md` | P | Justify a collection based on operations and constraints. | — | — |
| M05-06 / 5 | SC02 / `06-recursion-basics.md` | F | Trace a bounded recursive call and identify a base case. | — | — |
| M05-05 / 6 | SC03 / `05-comprehensions-and-readable-code.md` | F | Rewrite a clear loop as a simple comprehension. | — | — |
| M05-08 / 7 | SC03 / `08-sorting-stability-key-functions-and-multiple-keys.md` | P | Trace key-based stable sorting and tie order. | — | — |
| M05-09 / 8 | SC03 / `09-nested-comprehensions-and-when-to-prefer-loops.md` | F | Choose loops over obscure nested comprehensions when appropriate. | — | — |
| M05-10 / 9 | SC03 / `10-common-collection-bugs-and-readability-review.md` | P | Find and correct a mutation, ordering or readability defect. | — | — |
| M05-07 / 10 | SC04 / `07-basic-parsing-and-regular-expressions.md` | P | Specify a bounded text format, valid and malformed records. | — | — |

**Revisit links:** M01-10 paper invariant → M03-09 executable invariant; M02-11/12 mutation and copying → M02-20/21 object semantics → M04-03 argument binding; M04-08 first-class callables precedes M04-11/12 closures; M05 collection cost intuition → M21 measured performance and formal DSA later. Follow the precise sequence and additional dependencies in File 003. No extra count is created by revisiting an existing ID.

## 6. Module, category and stage gate registers

A module status can be L or P while its gate is not yet assessed. Gate decisions use `—` (unassessed), open, blocked, passed or reopened. Passed requires evidence of every applicable required outcome, the independent assessment and the owning gate; a critical failure vetoes it. A previously passed gate may be reopened following a material change or failed reassessment. Record the dated decision, exact gate criteria/version, reviewer, evidence and unresolved items in Section 8. M00 is orientation, not an executable implementation gate.

| Module | Planned hours | Numbered lessons | Learner status | Current gate / decision ID |
|---|---:|---:|---|---|
| M00 · `00-Stage-1-Overview/` | 3–5 | N/A | — | — |

| M01 · `01-Computational-Thinking-and-Program-Design/` | 10–16 | 11 | — | — |
| M02 · `02-Python-Core-Language-and-Data-Types/` | 25–40 | 23 | — | — |
| M03 · `03-Control-Flow-and-Iteration/` | 12–18 | 9 | — | — |
| M04 · `04-Functions-Scope-and-Functional-Programming/` | 20–32 | 17 | — | — |
| M05 · `05-Problem-Solving-Collections-and-Algorithmic-Habits/` | 18–28 | 10 | — | — |
Total C01 estimate: 88–139 hours including local exercises, excluding later Stage 1 modules and ten full stage builds. Time is not a gate. For M01–05 record the module project, practice questions, required roadmap/review materials and `completion-gate.md` in the evidence index. For M04 additionally account for `functions-and-oop-gap-review.md`, `functions-and-oop-gap-practice-review.md` and `roadmap-Functions-and-OOP-Gap-Lessons.md`; these prepare for M10 and do not replace OOP mastery.

### 6.1 Later Stage 1 modules (22, aggregate gate tracking)

All inherit C01 exit. Listed immediate dependencies are the conservative planning edges from File 003; conditional adjustments in that file still apply. Use owning criteria when available. Maintain lesson-level detail for these modules when their own materials become available rather than pretending this aggregate row proves every lesson.

| Module / original category | Immediate recommended prerequisites | Independent demonstration | Status / gate decision ID |
|---|---|---|---|

| M06 · C02 · `06-Exceptions-Validation-and-Resource-Management/` | M05 | Explain the failure path and verify cleanup. | — |
| M07 · C02 · `07-Text-Files-Structured-Data-and-CLI-Programs/` | M06 | Reject malformed records; distinguish output and errors. | — |
| M08 · C04 · `08-Modules-Packages-Dependencies-and-Code-Quality/` | M07 | Reproduce a clean local import and environment. | — |
| M09 · C05 · `09-Testing-and-Systematic-Debugging/` | M08 | Reproduce a failure, repair it and run regression checks. | — |
| M10 · C03 · `10-Object-Oriented-Programming-and-Data-Modelling/` | M09 | Test a legal and illegal state transition. | — |
| M11 · C03 · `11-Python-Typing-and-Interface-Contracts/` | M10 | Check a typed interface and independently validate input. | — |
| M12 · C03 · `12-Iterators-Generators-Decorators-and-Context-Managers/` | M06, M11 | Demonstrate lazy consumption and cleanup on early exit. | — |
| M13 · C03 · `13-Advanced-Python-Data-Model-and-Object-Design/` | M10, M12 | Explain and test an object protocol. | — |
| M14 · C02 · `14-Standard-Library-Toolkit/` | M07 | Demonstrate a deterministic local operation and edge case. | — |
| M15 · C02 · `15-Bytes-Binary-Data-and-Advanced-Text-Processing/` | M14 | Verify encoding and malformed-input behavior. | — |
| M16 · C04 · `16-Software-Design-Principles-Patterns-and-Library-API-Design/` | M09, M10, M11 | Defend a simpler design and demonstrate a contract test. | — |
| M17 · C05 · `17-Secure-Python-Coding/` | M09 | Reject unauthorized or malformed input in a bounded lab. | — |
| M18 · C05 · `18-Production-Habits-for-Python-Programs/` | M08, M09, M17 | Reproduce a local run and a failure/recovery record. | — |
| M19 · C06 · `19-Concurrency-Parallelism-and-Asynchronous-Python/` | M12, M14, M17, M18 | Verify timeout, cancellation and task accounting. | — |
| M20 · C05 · `20-Advanced-Testing-and-Test-Architecture/` | M09, M16, M17, M18 | Demonstrate that an intentional defect is detected. | — |
| M21 · C06 · `21-Profiling-Memory-and-Runtime-Performance/` | M09, M12 | Record environment, baseline, outputs and resource measurements. | — |
| M22 · C04 · `22-Packaging-Distribution-and-Publishing/` | M08, M09, M16, M17, M18 | Clean install and import; no public publishing required. | — |
| M23 · C04 · `23-Code-Reading-Refactoring-and-Code-Review/` | M09, M16 | Explain a diff and reproduce regression tests. | — |
| M24 · C07 · `24-Modern-Python-Language-Features-and-Version-Compatibility/` | M13 | Verify supported syntax and behavior with a version matrix. | — |
| M25 · C02 · `25-Data-Visualization-and-Notebook-Workflows/` | M07, M08 | Restart and reproduce a small synthetic analysis. | — |
| M26 · C07 · `26-Metaprogramming-and-Dynamic-Python/` | M13, M16, M24 | Explain why ordinary interfaces may be preferable. | — |
| M27 · C07 · `27-CPython-Internals-and-Runtime-Behaviour/` | M13, M21, M24 | Separate language guarantees from measured interpreter observations. | — |
### 6.2 Category and integrated decisions

| Gate | Required scope | Decision / evidence ID |
|---|---|---|
| C01 exit | M00–05 owning gates, 70 lesson outcomes, five module projects, unseen integrated problem and evidence review | — |
| C02 exit | M06/07/14/15/25 applicable owning gates | — |
| C03 exit | M10–13 applicable owning gates | — |
| C04 exit | M08/16/22/23 applicable owning gates | — |
| C05 exit | M09/17/18/20 applicable owning gates | — |
| C06 exit | M19/21 applicable owning gates | — |
| C07 exit | M24/26/27 applicable owning gates | — |
| Stage 1 exit | All applicable required module/category gates, ten stage projects including P10, independent defense, actual stage criteria and review | — |
| DSA handoff | Stage boundary and required prerequisite evidence; no automatic DSA mastery claim | — |

The roadmap proposes a scoring rubric (correctness 40, independent reasoning 25, testing 20, readability/safety 15; suggested 80/100 and all critical checks passed). Treat it only as a candidate where a gate explicitly adopts it. The tracker does not establish a universal passing score; use the actual owning criteria, and do not average away critical failures, missing tests, unsafe behavior, fabricated evidence or inability to explain core work. Where a gate is unavailable, record its dependency rather than declaring completion. C01 exit does not require all ten stage-level repositories; Stage 1 exit does require the applicable project evidence.

## 7. Project tracking and admission

Use two decision columns: admission (`—`, admitted for stated scope, blocked, deferred), and acceptance (`—`, open, passed, blocked, reopened). Track actual progress separately using Section 2 status codes. A project can be admitted before later hardening, but only an accepted scope with all required checks may be marked passed. Any later hardening requirement remains explicit and blocks full acceptance until satisfied. The project’s actual brief and gate own the acceptance contract; the following are minimum planning evidence prompts, not implemented systems.

### 7.1 Five instructional module projects

| ID / original project brief under module `Projects/` | Admission evidence | Review evidence | Admission / status / acceptance / evidence ID |
|---|---|---|---|

| MP01 · M01 · `01-trace-and-test-a-small-business-rule-algorithm.md` | Contract, trace and expected outputs on paper | Independent threshold/guard variation and corrected trace | — / — / — / — |
| MP02 · M02 · `01-interactive-expense-and-temperature-calculator.md` | Working interpreter; numeric and text handling | Controlled valid input, boundary calculation and stated unsupported inputs | — / — / — / — |
| MP03 · M03 · `01-transaction-classifier-and-summary.md` | Conditions, loops and termination | Classify and account for synthetic records, including empty input | — / — / — / — |
| MP04 · M04 · `01-reusable-business-rule-function-library.md` | Call contracts, scopes and composition | Independent function and refactor with expected cases | — / — / — / — |
| MP05 · M05 · `01-group-and-deduplicate-order-records.md` | Collections, ordering, basic complexity and parsing | Reconcile accepted/rejected/duplicate records under a defined policy | — / — / — / — |
### 7.2 Ten stage repositories (stored under M00 `Projects/`)

Each ID refers to the exact directory and its same-name companion `.md` specification. See File 003 for inherited dependencies, hardening and scope rules. No repository implementation is required for M00 entry or C01 exit. Preview, then build after the applicable prerequisites pass.

| Project | Explicit admission prerequisites | Evidence required for scoped readiness | Admission / status / acceptance / evidence ID |
|---|---|---|---|

| P01 · `01-personal-expense-ledger-cli/` | M01–09; revisit M17–18 for hardening | Local functions, numeric representation, file/CLI behavior and regression tests | — / — / — / — |
| P02 · `02-log-investigation-and-reliability-cli/` | M01–09, M14, M17–18 | Bounded parser, filter/report and malformed-record handling | — / — / — / — |
| P03 · `03-data-quality-and-transformation-pipeline/` | M01–09, M14, M17–18 | Validation contract, deterministic transform, accepted/rejected reconciliation | — / — / — / — |
| P04 · `04-rule-based-risk-review-engine/` | M01–11, M16–18, M20 | Rule precedence, typed contracts and independent golden cases | — / — / — / — |
| P05 · `05-inventory-management-system/` | M01–11, M16–18, M20 | State model, repository boundary, integration and rejection tests | — / — / — / — |
| P06 · `06-reusable-python-validation-library/` | M01–13, M16–17, M20, M22–23; M18 CI concepts | Reusable callable contract, clean installation, regression and CI evidence | — / — / — / — |
| P07 · `07-concurrent-api-data-collector/` | M01–09, M11–12, M14, M17–21 | Sequential baseline, bounded concurrency, timeouts, cancellation, retries and accounting | — / — / — / — |
| P08 · `08-streaming-log-processing-toolkit/` | M01–09, M12, M14–15, M17–18, M20–21 | Generator lifecycle, bounded aggregation, baseline comparison and profiling | — / — / — / — |
| P09 · `09-plugin-based-task-execution-engine/` | M01–13, M16–18, M20, M22–23; extra M26 depth only if justified | Explicit allowlisted registry, interface, failure handling and packaging | — / — / — / — |
| P10 · `10-production-python-application/` | All applicable core Stage 1 modules; stage gate after C02–C07; extra S-depth as justified | Integrated local vertical slice, release/recovery, independent tests and defense | — / — / — / — |
**Conditional rules:** P07 requires M19 concurrency, bounded execution and cancellation. P08 requires M21 profiling and M19 only if concurrent processing/profiling is in scope. M12/M13 become relevant for specific advanced protocol-dependent designs, not blanket extra requirements for all P04/P05 work. Extra M26 depth for P09 needs justification; explicit allowlisted registration is preferable to unsafe dynamic loading. All named Stage 1 outcomes remain required at their owning scope.

### 7.3 Project milestones (copy into evidence record for each project)

| Milestone | Expected record | Status / evidence ID |
|---|---|---|
| Scope and admission | Requirements, non-goals, resolved dependencies, safe inputs/workspace | — |
| Design | Input/output contract, state and error behavior; ADR when material | — |
| Independent implementation | Own attempt, bounded implementation, code/diff revision and assistance declaration | — |
| Verification | Actual normal, boundary, invalid/failure results; protected independent cases where applicable | — |
| Reproduction | Exact environment, command, fixture, configuration and observed result; clean run where required | — |
| Review and recovery | Explain defect, correction, regression, safety and residual limitations; applicable recovery | — |
| Acceptance | Owning criteria mapped to evidence, independent defense and dated decision | — |

Do not claim real customers, production SLAs, deployment or measured improvements from local educational work. No live endpoints, real credentials, paid APIs or production data are required. Reuse artifacts by linking their version and checking suitability for the new scope; do not count one artifact twice as distinct independent attempts.

## 8. Copyable operating records

Keep a small local evidence directory or existing project learning notes under your control. The following are record formats, not new scheduled curriculum files. Use stable IDs (`EV-0001`, `G-0001`, `BL-0001`, `SESSION-0001`) and avoid overwriting old attempts. Link relative paths from this tracker or record a repository revision and path. If a link is unavailable, mark AE/B as appropriate. A placeholder is not evidence. If sharing a report, remove private paths, secrets and personal data; preserve sanitized reproduction details. Protected cases must remain with the reviewer, not in an answer file visible to the learner.

### 8.1 Session log

| Session ID / date | Topic IDs / target | Planned min | Actual focused min | Mode (paper/guided/independent/review) | Evidence IDs | Next action |
|---|---|---:|---:|---|---|---|
| — | — | — | — | — | — | — |

Record time once per session. If interrupted, record actual focused minutes; breaks are excluded. Distinguish actual from estimated. Sum C01, later modules and stage builds separately. The learning-plan 120-minute session and illustrative 12-week calendar are planning aids, not attendance or mastery records.

### 8.1a Per-competency activity checklist (copy for each active lesson)

| Activity | Evidence ID / result | Remaining requirement |
|---|---|---|
| Theory, prediction and explanation | — | — |
| Guided trace or coding | — | — |
| Fresh independent trace or coding | — | — |
| Test/expected-case comparison | — | — |
| Defect analysis and regression | — | — |
| Assessment / reviewer decision | — | — |
| Revisit / transfer to new context | — | — |

Mark an activity not applicable only with a reason and within the owning lesson's rules (e.g., executable coding in paper-first M01). These are evidence dimensions for a single lesson, not seven additional lessons or a second percentage denominator. Record completed activities individually even if the overall status remains P, AE, NR or B. Do not confuse an outstanding competency with a completed guided activity.

### 8.2 Evidence index and detailed attempt record

| Evidence ID | Requirement IDs | Attempt/date | Class (paper / observed execution / guided / independent / review) | Artifact path + revision | Result / review status |
|---|---|---|---|---|---|
| — | — | — | — | — | — |

Copy this record for each significant attempt. Evidence type (paper or execution) and independence (guided or independent) are different dimensions; record both in the detail even if the index is abbreviated.

```text
Evidence ID:
Requirement ID(s), exact owning lesson/project/gate:
Criteria and version/revision (or provisional practice target):
Date, attempt number, previous evidence ID:
Evidence type: paper / observed local execution / simulated / review
Independence: guided / independent; allowed aids:
AI assistance: none / hint / review / generated content; describe attribution:
Inputs/fixture origin and permission (synthetic preferred):
Contract, expected cases and rationale written before attempt:
Artifact path, code/fixture/test revision or content hash:
OS, interpreter/version, dependencies, shell, working directory (or N/A):
Exact command and exit status (or paper method / N/A):
Actual result, stdout/stderr or trace; failed/skipped cases:
Independent explanation and reviewer feedback:
Failure or unresolved item, impact and correction:
Regression and fresh variation evidence IDs:
Safety check; sensitive data removed before sharing:
Decision, status reason, reviewer/date:
Next action and reassessment date:
```

Use a real path only after saving the artifact. For paper, a dated note or photograph of your own work can be evidence; no runtime required. An author-executed reference example is not learner execution. A screenshot of a green test summary without the input, command, scope and revision is insufficient for a reproducible gate. A simulation is not a live deployment. If no qualified reviewer is available, record self-check as such and leave any required independent review open.

### 8.3 Status history, blockers and remediation

| Event/date | Requirement ID | Old -> new status | Reason / linked evidence | Reviewer | Next action |
|---|---|---|---|---|---|
| — | — | — | — | — | — |

| Blocker ID | Affected requirement/gates | Missing prerequisite or defect | Owner / remedy | Reassessment trigger/date | State / evidence |
|---|---|---|---|---|---|
| — | — | — | — | — | — |

When failing: reproduce the issue safely, locate its owning lesson, identify the earliest divergent state, explain the cause, repair it, rerun original checks unchanged, then attempt a fresh independent variation. Keep the original failure. Do not hide it by deleting tests, adjusting the expected value to match incorrect behavior, weakening assertions, mocking away the behavior under test or claiming a skipped test passed. Check the change in implementation and tests. If the missing dependency affects several requirements, link the single blocker to all affected gates; do not duplicate its evidence as new mastery. A blocker cannot be cleared merely by scheduling more time.

### 8.4 Revisit and specialist-extension record

| Requirement ID / depth | Why revisit or extend | Trigger / due date | Existing evidence and validity | New independent task / decision |
|---|---|---|---|---|
| — | — | — | — | — |

Use learning-plan revision intervals as suggestions. If a code/environment/criteria revision changes the behavior being claimed, review applicability of earlier results. Keep historical evidence and mark only affected current rows R/B/NR as appropriate. For extra specialist depth, state the requirement, why ordinary approaches are insufficient, safety/resource limits, and evidence target. Never silently skip core named outcomes.

### 8.5 Gate decision record

```text
Decision ID / date / reviewer:
Scope (module / category / project / stage) and owning gate revision:
Admission status and applicable prerequisite evidence IDs:
Mandatory requirement IDs and evidence mapping:
Independent task and defense evidence:
Passed / failed / skipped / not evaluated checks:
Critical safety, correctness and integrity vetoes (clear/open):
Open defects, blockers, conditional obligations and residual limitations:
Score only if owning rubric requires it (record weights and results):
Decision: open / blocked / passed / reopened
Reason and scope of decision:
Next review / reassessment trigger:
```

A gate passes only when all applicable mandatory conditions are met. A later change or new failure may reopen it. An exemption needs explicit authority, reason, scope and revalidation; it cannot override critical safety or integrity. The separate SC02 documents own detailed AI verification, project acceptance, source/version tracking and stage completion rules. Apply their actual content when available.

## 9. Worked example — M02-11 list aliasing evidence lifecycle

**Illustrative reference exercise, not your assessment.** Read the tracking workflow now; execute only after M02-11 admission. Assume a synthetic expense list of integer amounts. Requirement: adding a draft entry must not alter the original flat list. A list assignment binds another name to the same object; a shallow copy creates a new outer list. Because the example contains only integers, the shallow copy is sufficient for this requirement. Nested mutable objects require a separate analysis (M02-12). This example is intentionally not a financial system.

Predict the original and draft values before running each version. For a beginner, save each code block as a separate plain-text script in a disposable folder. Run using the actual interpreter command for your environment (`python aliasing_bad.py` or `python3 aliasing_bad.py`, then `python aliasing_fixed.py` or `python3 aliasing_fixed.py`). Do not run with `-O` or `PYTHONOPTIMIZE` enabled: these educational `assert` checks can be disabled by optimization. No third-party packages are needed. The filenames here are exercise scratch artifacts, not new curriculum-tree entries.

### 9.1 Guided attempt: reproduce a defect

```python
original = [100, 200]
draft = original
draft.append(50)
print(original, draft)
assert original == [100, 200], "original must not change"
assert draft == [100, 200, 50]
```

Expected contract: original `[100, 200]`, draft `[100, 200, 50]`. Predicted defective behavior: both names refer to the same list, so the first assertion fails; the second is not reached. Example output before traceback:

```text
[100, 200, 50] [100, 200, 50]
```

Record an actual result only after running your own script. The example demonstrates a failure, not a successful test. If this were your guided attempt, use P for exposure and NR for the failed requirement, retaining both history entries.

### 9.2 Repair and rerun unchanged checks

```python
original = [100, 200]
draft = original.copy()
draft.append(50)
print(original, draft)
assert original == [100, 200], "original must not change"
assert draft == [100, 200, 50]
assert draft is not original
```

Expected output: `[100, 200] [100, 200, 50]` with all three assertions satisfied in ordinary non-optimized execution. The first two checks retain the original expected behavior; the identity check is an additional verification. Identity (`is`) and value equality (`==`) are different; use the former here to check two list objects are distinct, not to compare numeric values. Do not interpret identity as a physical memory address. The guided repair may move a record to P, not V by itself.

### 9.3 Independent variation and verification decision

After closing the reference, have the reviewer choose a fresh flat-list task, including an empty list case and a different mutation (replace or remove rather than append). Write the expected results first. Explain why shared assignment violates the contract and why the chosen fix suffices for the given contents. Run independent tests; compare expected/actual and preserve failure logs. Do not look at an answer or use AI; declare permitted ordinary docs. The reviewer checks the actual artifact and unchanged expectations, and may supply a protected variation. If M02-11 owning criteria require more, meet those too. Mark V only after the required independent explanation and tests pass. Otherwise use AE, NR or B with a reason.

| Event (hypothetical) | Status | Evidence link placeholder | Reason |
|---|---|---|---|
| Read and predict | L | EV-DEMO-01 — own trace to be saved | Theory only |
| Guided defective run | NR | EV-DEMO-02 — actual stdout/traceback to be saved | Expected original list violated |
| Guided corrected run | P | EV-DEMO-03 — corrected script and run to be saved | Guided tests, no independence |
| New independent exercise submitted | AE | EV-DEMO-04 — independent artifact awaiting review | Need explanation and review |
| Independent explanation and tests meet all applicable criteria | V (conditional example) | EV-DEMO-05 — reviewer decision and test record required | Only if observed and reviewed |

These placeholders are deliberately not live links and are not learner evidence. In your tracker, replace them with actual evidence IDs and saved file links. For example, if you create `evidence/EV-0001.md` next to the tracker, link `[EV-0001](evidence/EV-0001.md)` after verifying the file exists. If the reviewer rejects the independent case, the last row becomes NR, not V. Revisit nested mutation at M02-12 and argument sharing at M04-03, without counting those as completed by this flat-list exercise.

## 10. Weekly review and independent orientation exercise

### 10.1 Weekly review template

| Field | Your entry |
|---|---|
| Week/date range and review date | — |
| Planned / actual C01 hours; variance | — |
| Later Stage 1 hours / repository hours | — |
| C01 lessons V / 70; unassessed count | — |
| M00–05 passed gates / 6; M06–27 / 22 | — |
| Module projects accepted / 5; repositories / 10 | — |
| Due revisits / completed reviews | — |
| One independently demonstrated result and evidence ID | — |
| One failure or unresolved item and blocker/evidence ID | — |
| Next admitted lesson / realistic plan | — |
| Gates affected by changes; review decision | — |

Process: reconcile register counts, inspect the quality of one independent result and one failure, recheck blockers and prerequisites, adjust the plan, and choose the next admitted activity. If a required item is missing, keep the gate open or blocked. Do not advance because a calendar week ended. Use no AI for the independent attempt; after that use hints for remediation if needed. Preserve protected tests and do not publish private records.

### 10.2 Independent orientation task (paper-first, approximately 20–30 minutes)

Without opening a model answer, do the following in your own notes: select an actual entry capability from Section 4; write its expected outcome, perform a safe check (for instance calculate 7 items × 5 units, or create and reopen a local plain-text file), record observed outcome, declare assistance and decide whether the evidence is sufficient. Add one real evidence-index row and status-history event. Identify one unresolved dependency; if there is no demonstrated failure, record an actual unresolved item rather than invent one. Then classify these hypothetical scenarios separately from the real entry task:

1. A file is generated and reviewed, but never studied.
2. A guided script passes all shown tests, but the learner cannot explain its output.
3. An independent paper trace matches its contract, but the owning gate also requires an unseen variation that has not happened.
4. A previously verified implementation is modified; its critical regression check now fails.
5. A project has passed admission, but its integration checks have not run.

For each, state which register changes, what status is justified, what remains unknown and what action would be required. Calculate recorded coverage for a hypothetical 12 V, 4 P, 1 NR and 53 unassessed technical lessons; then reopen two of the V rows. Keep the original denominator. Check the arithmetic after making your own attempt (a reviewer can check it against the formula in Section 3). This exercise does not require Python and cannot establish M02 competence. Do not generate false evidence to complete it.

### 10.3 Orientation mastery check

- [ ] I can distinguish file generation, mastery, project admission and gate acceptance.
- [ ] I can explain all status codes and choose between AE, NR and B.
- [ ] I can locate the owning lesson, record a real evidence link and preserve the first attempt.
- [ ] I can calculate a fixed-denominator progress count and explain why it is not a mastery score.
- [ ] I can explain why guided tests are insufficient, and how a fresh no-AI attempt changes the evidence.
- [ ] I can identify a blocker, propose remediation, and explain when to reopen a gate.
- [ ] I can maintain the learner record without inferring completion from the author's reviewed files.

Complete this checklist with your actual evidence, not the illustrative examples. If the formal M00 gate or shared completion-evidence template is unavailable, keep the formal decision open/blocked; retain the provisional learning work.

## 11. Navigation and maintenance

Next read [stage-2-and-stage-3-boundary-map.md](stage-2-and-stage-3-boundary-map.md). The sibling `SC02-Engineering-Verification-Sources-and-Completion/` owns AI verification, project evidence, source/version records and stage gates. When those files are available, reconcile their actual policies with this tracker. The stage's `00-Shared_Standards_and_Templates/completion-evidence-template.md`, `test-plan-and-edge-case-template.md`, `code-review-checklist.md`, and other shared standards take precedence where approved. Planned internal links may not resolve before scheduled generation. No new mandatory curriculum files or folders are introduced by this tracker; local evidence examples are your private working artifacts.

At each learning review update the snapshot, current rows and append-only history; retain the previous version or revision. If the curriculum changes, record the old/new inventory, authority and migration of evidence before changing a denominator. Keep formal curriculum freeze status separate from changing learner entries: a frozen tracker schema can still contain evolving learner records. Continue only to the next admitted learning activity; file authoring follows the separate scheduled sequence.

