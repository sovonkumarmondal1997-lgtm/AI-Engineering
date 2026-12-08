# Prerequisite and Learning Sequence

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C01-Programming and Computational Thinking Foundations/`  
**Module:** `00-Stage-1-Overview/`  
**Subcategory:** `SC01-Learning-Planning-Prerequisites-and-Progress/`  
**File:** `prerequisite-and-learning-sequence.md` · File 003/309; Module 003/206

## 1. Purpose and learning outcomes

A prerequisite is knowledge or a practical capability that must be available before another activity can be completed responsibly. For example, you cannot reliably diagnose a program that changes a list until you understand how names refer to objects and how list mutation works. A project tree tells you where a file belongs; a dependency map tells you when to study it.

This guide connects the preceding computer foundations to Python, the five technical C01 modules, later Stage 1 engineering, the ten stage-level repositories and downstream DSA and AI engineering. It is a navigation and admission guide, not a replacement for the actual lessons, learning plan, project contracts or completion gates. Start with no assumed Python experience. Use the earlier [topic map](core-vs-specialist-topic-map.md) to determine depth and the [learning plan](learning-plan.md) to allocate time. Use this file to decide what is ready, what is blocked, what to revise and why.

After studying it, you should be able to:

- Identify the minimum upstream capabilities needed to start paper-based learning and local coding.
- Explain why M01–M05 form a foundation and why some concepts require a later revisit.
- Resolve a direct or indirect dependency, trace a learning route and identify the first unmet requirement.
- Choose the next appropriate lesson, module project or stage repository without prematurely starting advanced work.
- Produce a prerequisite record with evidence and a fresh reassessment task, not a guessed completion claim.
- Distinguish curriculum file-generation order, instructional order, project admission and final stage completion.

## 2. Dependency vocabulary and decision rules

| Term | Meaning | Example |
|---|---|---|
| Direct prerequisite | An immediately required capability | Function definitions before argument binding |
| Transitive prerequisite | A requirement inherited through a dependency | A testable function requires basic expression and control-flow knowledge |
| Co-learning | A small concept previewed only as needed | Observe dictionary iteration before the full iteration module |
| Revisit | Return to an introduced concept at deeper depth | Paper invariants in M01; executable loop verification in M03 |
| Admission | Permission to begin a specified learning activity based on evidence and safety | Begin a local project only after its required modules |
| Completion gate | Evidence-based decision that the activity met its applicable criteria | Independent implementation, correct tests and explanation |
| Blocked | A required capability, approval or resource is missing | No bounded cancellation demonstration before a concurrent collector |

A dependency arrow `A -> B` means A is needed before the indicated B activity, at the stated depth. A revisit is **not** a reverse prerequisite: you can learn the paper concept without completing its later implementation. Do not turn every helpful concept into a hard prerequisite. For example, a learner can reason about an algorithm before knowing classes, package publishing or GPU programming.

The tables below give recommended instructional edges at the level of the supplied roadmap. Treat the owning lesson and project criteria as authoritative when available; if they impose additional dependencies, record and satisfy them. An edge is not a claim that an underlying file or learner competency has been verified. Do not remove mandatory topics because they are not needed for one specific project. The F/P/E/A/S/R classifications and depth ladder from File 001 remain unchanged.

### 2.1 Four different kinds of progress

| Sequence | What it controls | What it does not prove |
|---|---|---|
| File-design order | Which curriculum artifact is authored next, in the original tree | That the learner has studied it |
| Teaching order | When concepts become understandable and practice is appropriate | That a project is complete |
| Project admission order | Which repository can safely be implemented next | That all its acceptance tests have passed |
| Completion order | Verified module, category and stage outcomes | Real-world production certification or customer adoption |

The ten repositories are physically inside M00; they are not ten prerequisite assignments for orientation. Preview their goals now; implement only after the applicable dependencies. A reviewed curriculum candidate can be read under the authorized workflow, but a learner still cannot pass an unverified gate.

## 3. Upstream readiness: Computer Fundamentals to Python

Reuse `01-Computer Fundamentals/`. Do not repeat every upstream module, and do not assume that studying a file establishes mastery. The following checks use ordinary arithmetic, a personal editor and an authorized local workspace. No Python installation is required to pass the paper-first entry checks. Python setup and script execution belong to M02-01.

| Upstream module in `01-Computer & Digital Foundation/` | Required capability and when to activate it | Independent diagnostic / remediation |
|---|---|---|
| `01-Computer-Systems-and-Digital-Literacy` | M00/M01: distinguish input, processing, output, storage and hardware/software | Describe how a calculator receives input and produces an output. Revisit input–processing–output if unclear. |
| `02-Number-Systems-and-Digital-Data-Representation` | M00/M02: distinguish numbers, text and stored representations; revisit precision and encoding later | Explain why text `"12"` is not the same as the number 12 in a calculation. Revisit digital representation, not binary arithmetic drills unless needed. |
| `03-Digital-Logic-and-Computer-Building-Blocks` | M01/M03: basic truth tables and Boolean reasoning | For a rule requiring both A and B, explain all four combinations. Revisit Boolean algebra. |
| `04-CPU-Organization-and-Instruction-Execution` | M02 intuition: execution is a sequence of operations; later profiling depth | Explain why a source file is not itself a running CPU instruction stream. Revisit instruction-execution concepts. |
| `05-Memory-Architecture-and-Hierarchy` | M02/M04: RAM vs storage; later object/runtime measurements | Explain why a value in a running process differs from a saved file. Revisit memory hierarchy. |
| `06-Storage-Devices-and-Data-Persistence` | M07/P01: persistence and failures | Explain what must be saved to survive a restart; revisit storage and data persistence. |
| `07-Motherboard-Buses-Devices-and-System-Boot` | Background only for initial programming; revisit workstation/device diagnosis when needed | Identify whether a machine can start and provide a usable OS; do not require hardware troubleshooting before paper exercises. |
| `08-Operating-Systems-and-Process-Management` | M02: process and exit; M07/M19: I/O and process lifecycle | Distinguish a program file from a running process; revisit process management before concurrency. |
| `09-Operating-System-Memory-Management` | M02 intuition; M19/M21/M27 deeper memory context | Explain that the OS manages process memory; do not equate Python object identity with a physical address. |
| `10-Filesystems-Files-and-Data-Formats` | M00/M02: paths and text files; M07 structured files | Create a disposable folder and text file, locate, edit and reopen it. Revisit relative and absolute paths. |
| `11-Terminal-Shell-and-Linux-Fundamentals` | M00/M02: navigate and run a known command; M07/M18 operational practice | Identify current directory and list contents with the correct shell. Revisit command syntax and safe file operations. |
| `12-Programs-Languages-and-Runtime-Foundations` | M02: interpreter/runtime distinction | Explain source, runtime and program execution in your own words. Revisit the runtime foundations rather than compiler internals. |
| `13-Computer-Networks-and-Internet-Fundamentals` | P07/M19: network client/server, timeouts and failure awareness, not initial M01 | Explain request/response and why a response may never arrive. Revisit networking before using mock network tasks. |
| `14-Computer-Security-Privacy-and-Reliability` | M00 safe workspace; deepen M17 and before any external input | Identify a secret and a synthetic fixture; do not share credentials or customer data. |
| `15-Virtualization-Containers-and-Cloud-Compute-Foundations` | Later environment/deployment work, not a C01 entry barrier | Explain isolation at a basic level before later container labs. |
| `16-GPU-and-AI-Accelerator-Architecture` | Later AI infrastructure only; not a Python foundation dependency | Recognize that CPU-only local practice is sufficient here. |
| `17-System-Performance-Measurement-and-Troubleshooting` | M21/P08: baseline and resource-measurement awareness | Explain why matched inputs are needed when comparing runs. |
| `18-Developer-Workstation-and-Programming-Readiness` | M00/M02: editor, environment and workstation readiness | Open a local workspace and save a plain-text file; revisit workstation setup. |
| `19-Integrated-Capstone-and-Programming-Readiness` | Reuse existing readiness evidence; remediate only the relevant missing skills | Locate the actual artifact or repeat a small equivalent task if evidence is absent. |

Basic arithmetic and comparisons are sufficient initially. Given 3 items plus 4 items at 5 units each, calculate `(3 + 4) × 5 = 35` on paper. Check that an inclusive minimum of 10 accepts 10 and 11 but not 9. If these fail, practise elementary arithmetic and inequalities before coding. Advanced calculus, linear algebra, probability, deep learning, SQL and distributed systems are not prerequisites to M01. The later math roadmap supplies formal mathematical depth.

Use `02-Linux_Fundamentals/` for the corresponding terminal, filesystem, permissions, text processing, networking and troubleshooting practice where a gap is found. A Linux server, administrator privileges, remote account or paid cloud environment is not required for these entry checks. Use PowerShell, a POSIX shell, or another supported local environment as appropriate; do not blindly copy commands between shells. Before M02 coding, identify the actual interpreter and supported version using the owning lesson. A source file must be saved as plain text, not a word-processor document.

### 3.1 Admission at three checkpoints

| Checkpoint | Required evidence | What may remain deferred |
|---|---|---|
| Entry to M00 | Safe workspace, basic paths/editor, arithmetic and ability to describe simple computation | Python installation, advanced system administration |
| Entry to M01 | Orientation plan and dependency/evidence understanding, basic logical reasoning | Executable Python, OOP, formal proofs |
| Entry to executable M02 exercises | M01 paper reasoning, actual interpreter setup and safe local run after M02-01 | Packaging, CI, robust file I/O, concurrency |

A missing interpreter blocks executable exercises, not reading or paper practice. Missing evidence is not failure by itself; mark it awaiting evidence or blocked according to whether an assessment can proceed. A demonstrated failure requires remediation. Review only the affected capability, then solve a fresh example independently.

## 4. C01 dependency graph and module checkpoints

```text
Computer Fundamentals + elementary arithmetic
                     |
                     v
M00 orientation and evidence planning
                     |
                     v
M01 requirements, decomposition, state, paper correctness
                     |
                     v
M02 interpreter, values, objects, expressions and collections
                     |
                     v
M03 conditions, iteration, loop correctness
                     |
                     v
M04 functions, binding, scope and composition
                     |
                     v
M05 collection algorithms, basic growth and parsing
                     |
                     v
C01 exit -> later Stage 1 engineering -> DSA/domain handoff
```

The diagram is a progression spine, not the entire graph. M04 relies directly on M02 object semantics and M03 control flow; M05 relies on both and on M01 contracts. The inherited prerequisites of every module remain active. The table records additional direct capability relationships that are easy to miss.

| Gate | Admission | Exit evidence | Next dependent work |
|---|---|---|---|
| M00 | Section 3 entry | A feasible plan, one honest blocked/unknown requirement, and evidence strategy | M01 |
| M01 | M00 and arithmetic/logic | Requirements, pseudocode, state trace, expected cases and one independent correction | M02; revisit M03 correctness |
| M02 | M01; interpreter setup during M02-01 | Independent small script, correct object/numeric/text reasoning and boundary cases | M03/M04/M05 |
| M03 | M02 expressions and object semantics | Guard/loop trace, terminating independent solution and defect diagnosis | M04/M05/M06 |
| M04 | M02/M03 | Independent function interface, binding explanation, side-effect boundary and regression evidence | M05; M10/M11/M12 later |
| M05 | M01–M04 | Collection choice, basic cost reasoning, grouping/parsing correctness and independent integrated task | M06 and DSA bridge later |

Each technical module has its own project, `practice-questions.md`, roadmap and `completion-gate.md`. Read the module README and roadmap before studying the lessons; complete practice and project evidence before the owning gate. File positions do not replace learning readiness. M00 itself is planning only.

## 5. Lesson-level learning order (all 70 numbered technical lessons)

The table rows are the recommended teaching sequence. The displayed filename is exact; the subcategory prefix identifies its original folder. `Mxx-yy` identifies lesson yy of Stage 1 module xx, not a DSA lesson. In the prerequisite column, the module entry gate is inherited for every row; listed IDs are additional immediate same-module dependencies. Earlier lessons may remain useful even when not explicitly listed. Read the module notes below each table to understand previews and revisits. A check is an example of expected evidence, not a substitute for the lesson's own acceptance criteria.

### 5.1 M01 — `01-Computational-Thinking-and-Program-Design/`

| Order | Original subcategory / lesson filename | Direct lesson prerequisites | Independent readiness check |
|---:|---|---|---|
| 1 | SC01 / `01-algorithms-programs-and-data.md` | Module entry | Distinguish an algorithm, program and data using a written example. |
| 2 | SC01 / `02-values-expressions-statements-and-variables.md` | M01-01 | Label values, expressions and statements in a hand trace. |
| 3 | SC01 / `03-input-process-output.md` | M01-02 | Identify inputs, processing and outputs of a calculation. |
| 4 | SC01 / `04-sequence-selection-iteration-and-abstraction.md` | M01-03 | Trace sequential, branching and repeated steps without Python. |
| 5 | SC02 / `05-problem-decomposition.md` | M01-04 | Split a requirement into bounded subtasks with named responsibilities. |
| 6 | SC02 / `07-pseudocode-flowcharts-and-dry-runs.md` | M01-04, M01-05 | Write pseudocode and dry-run normal and edge examples. |
| 7 | SC02 / `08-state-and-state-modelling.md` | M01-07 | Record state before and after every change. |
| 8 | SC03 / `06-preconditions-postconditions-and-edge-cases.md` | M01-03, M01-08 | State valid inputs, promised outputs and boundary cases. |
| 9 | SC03 / `09-requirements-constraints-and-test-cases-before-coding.md` | M01-05, M01-06 | Derive expected cases from requirements before implementation. |
| 10 | SC03 / `10-loop-invariants-and-basic-correctness-reasoning.md` | M01-04, M01-08, M01-09 | Explain what remains true and why a bounded paper loop stops. |
| 11 | SC03 / `11-debugging-by-tracing-and-checking-assumptions.md` | M01-07, M01-09, M01-10 | Locate the first divergent state and correct the assumption. |

Study SC01 then SC02 then SC03, so lesson 06 follows 07 and 08. Keep reasoning on paper. Introduce loop invariants and correctness in lesson 10 without expecting executable Python; revisit in M03-09. Basic logical guards can be written in words or pseudocode.

### 5.2 M02 — `02-Python-Core-Language-and-Data-Types/`

| Order | Original subcategory / lesson filename | Direct lesson prerequisites | Independent readiness check |
|---:|---|---|---|
| 1 | SC01 / `01-python-files-interpreter-repl-and-indentation.md` | Module entry | Open the correct interpreter and run a harmless script. |
| 2 | SC01 / `02-comments-naming-keywords-and-reading-syntax-errors.md` | M02-01 | Identify and fix an indentation or syntax mistake. |
| 3 | SC01 / `03-variables-basic-types-and-none.md` | M02-02 | Explain names, values and None without memory-address assumptions. |
| 4 | SC01 / `04-input-print-and-console-formatting.md` | M02-03 | Distinguish text input from a calculated value; predict output. |
| 5 | SC02 / `05-integer-float-complex-bool-and-numeric-representations.md` | M02-03 | Choose an appropriate numeric type and explain bool awareness. |
| 6 | SC02 / `06-operators-and-precedence.md` | M02-05 | Predict arithmetic and comparison results with parentheses. |
| 7 | SC02 / `07-floating-point-precision-rounding-and-isclose.md` | M02-06 | Explain approximate floating-point comparison and rounding limits. |
| 8 | SC02 / `08-decimal-fractions-and-choosing-numeric-types.md` | M02-07 | Choose an intentional money or measurement representation. |
| 9 | SC03 / `09-strings-indexing-slicing-and-formatting.md` | M02-04 | Trace string indexing, slicing and formatting. |
| 10 | SC03 / `10-string-methods-split-join-strip-and-search.md` | M02-09 | Split, clean and join a synthetic string. |
| 11 | SC04 / `11-lists-mutation-copying-and-aliasing.md` | M02-03, M02-09 | Predict mutation and aliasing for a list. |
| 12 | SC04 / `12-list-methods-nested-lists-and-shallow-vs-deep-copy-basics.md` | M02-11 | Distinguish shared inner lists from independent copies. |
| 13 | SC04 / `13-tuples-and-unpacking.md` | M02-11 | Unpack a tuple and explain its structural immutability. |
| 14 | SC04 / `14-tuple-methods-starred-unpacking-and-swap.md` | M02-13 | Trace starred unpacking and a swap. |
| 15 | SC05 / `15-dictionaries-and-lookups.md` | M02-03, M02-09 | Retrieve a value by its key. |
| 16 | SC05 / `16-dictionary-methods-iteration-get-update-and-missing-keys.md` | M02-15 | Distinguish a missing key and a present value; observe iteration. |
| 17 | SC05 / `17-sets-and-unique-values.md` | M02-11, M02-15 | Use set membership to reason about uniqueness. |
| 18 | SC05 / `18-set-operations-frozenset-and-membership.md` | M02-17 | Compare set operations and frozenset use. |
| 19 | SC06 / `19-type-conversion-and-truthiness.md` | M02-04, M02-05, M02-10, M02-18 | Predict conversions and truth values; use controlled valid inputs. |
| 20 | SC06 / `20-mutability-and-immutability.md` | M02-12, M02-13, M02-18 | Trace mutable versus immutable values and nested contents. |
| 21 | SC06 / `21-object-identity-is-equality-and-hashability.md` | M02-15, M02-20 | Distinguish identity, equality and suitability as a key. |
| 22 | SC06 / `22-builtins-len-sum-min-max-abs-round-and-type.md` | M02-06, M02-11, M02-19 | Choose built-ins and predict results for defined domains. |
| 23 | SC06 / `23-none-sentinels-and-missing-vs-empty-values.md` | M02-16, M02-19, M02-21 | Distinguish missing, None, empty and zero. |

Observe small iteration examples in M02-16 and collection built-ins without expecting loop mastery. Introduce object/reference intuition as early as list lessons, then deepen it in M02-20/21. Conversion needed for console input can be previewed in M02-04; robust input failure handling is owned by M06. Do not assume that rounding a binary floating-point result guarantees exact arithmetic.

### 5.3 M03 — `03-Control-Flow-and-Iteration/`

| Order | Original subcategory / lesson filename | Direct lesson prerequisites | Independent readiness check |
|---:|---|---|---|
| 1 | SC01 / `01-conditionals-guards-and-boolean-logic.md` | Module entry | Trace a guard at a threshold, including equality. |
| 2 | SC01 / `02-short-circuiting-chained-comparisons-and-conditional-expressions.md` | M03-01 | Predict short-circuit behavior and comparison outcomes. |
| 3 | SC02 / `03-for-while-loops-and-loop-control.md` | M03-01, M03-02 | Trace for/while and identify progress toward termination. |
| 4 | SC02 / `04-range-enumerate-zip-and-reversed.md` | M03-03 | Trace range, enumerate, zip and reversed on small inputs. |
| 5 | SC02 / `05-nested-loops-break-continue-pass-and-loop-else.md` | M03-03, M03-04 | Explain nested loops, break/continue and loop else. |
| 6 | SC02 / `06-any-all-and-sorted-in-control-flow.md` | M03-02, M03-04 | Explain any/all on empty inputs and choose sorted when appropriate. |
| 7 | SC03 / `07-structural-pattern-matching.md` | M03-01, M03-05 | Trace a simple match with a fallback and compare with if. |
| 8 | SC03 / `08-assignment-expressions-and-walrus-operator.md` | M03-02, M03-03 | Explain assignment-expression behavior and prefer clarity. |
| 9 | SC04 / `09-loop-termination-invariants-and-basic-trace-tests.md` | M03-03, M03-05, M03-06 | Write a trace, invariant and bounded termination argument. |

Revisit M01-10 and M02-19 before M03-09. Pattern matching and assignment expressions are mandatory curriculum topics but not mandatory constructs in every solution. Prefer clear code. Trace a non-progressing loop on paper rather than executing an unbounded program.

### 5.4 M04 — `04-Functions-Scope-and-Functional-Programming/`

| Order | Original subcategory / lesson filename | Direct lesson prerequisites | Independent readiness check |
|---:|---|---|---|
| 1 | SC01 / `01-functions-parameters-and-return-values.md` | Module entry | Specify a function contract and distinguish return from printing. |
| 2 | SC01 / `02-function-arguments-defaults-and-docstrings.md` | M04-01 | Call functions with arguments and explain defaults and docstrings. |
| 3 | SC01 / `03-argument-binding-object-sharing-and-mutable-defaults.md` | M04-02 | Predict binding and mutable default behavior across calls. |
| 4 | SC01 / `04-args-kwargs-and-call-site-unpacking.md` | M04-02, M04-03 | Trace unpacked positional and keyword arguments. |
| 5 | SC01 / `05-positional-only-keyword-only-and-star-argument-design.md` | M04-04 | Design explicit positional-only and keyword-only interfaces. |
| 6 | SC02 / `06-scope-lifetime-and-global-state.md` | M04-01, M04-03 | Trace local and global names and explain state ownership. |
| 7 | SC02 / `07-legb-namespaces-and-name-resolution.md` | M04-06 | Resolve names using the relevant scope rules. |
| 8 | SC03 / `08-first-class-functions-and-callables.md` | M04-01, M04-07 | Pass a function as a value and call it. |
| 9 | SC02 / `11-closures-and-captured-variables.md` | M04-07, M04-08 | Trace a returned closure and captured names. |
| 10 | SC02 / `12-nonlocal-and-late-binding-pitfalls.md` | M04-11 | Explain nonlocal and diagnose late binding. |
| 11 | SC03 / `09-lambda-expressions-and-when-not-to-use-them.md` | M04-08 | Choose a named function or a simple lambda for readability. |
| 12 | SC03 / `10-map-filter-reduce-and-sorting-with-key-functions.md` | M04-08, M04-09 | Predict map/filter and key-based sorting on small inputs. |
| 13 | SC04 / `13-pure-functions-and-side-effects.md` | M04-03, M04-06, M04-08 | Separate calculation from I/O and mutation. |
| 14 | SC04 / `14-pure-functions-immutability-and-higher-order-functions.md` | M04-10, M04-12, M04-13 | Use a higher-order function without unwanted mutation. |
| 15 | SC04 / `15-function-composition-and-small-testable-interfaces.md` | M04-13, M04-14 | Compose small functions with clear contracts. |
| 16 | SC04 / `16-assertions-table-driven-examples-and-edge-case-checks.md` | M04-15 | Derive a table of independent expected values and edge cases. |
| 17 | SC04 / `17-function-design-review-and-refactoring-checklist.md` | M04-16 | Refactor while preserving independently verified behavior. |

The original SC02 lists closures before SC03 callable lessons. File 002 allows a callable preview before closures. Here complete M04-08 before M04-11 as an explicit instructional refinement, then return to SC03 for 09–10. Do not move files. Complete both functions-and-OOP gap review files and the associated roadmap review before M10; these do not replace OOP instruction.

### 5.5 M05 — `05-Problem-Solving-Collections-and-Algorithmic-Habits/`

| Order | Original subcategory / lesson filename | Direct lesson prerequisites | Independent readiness check |
|---:|---|---|---|
| 1 | SC01 / `01-search-count-filter-map-and-aggregate.md` | Module entry | Trace search/count/filter/map/aggregate using ordinary loops. |
| 2 | SC01 / `02-grouping-deduplication-and-sorting.md` | M05-01 | Define grouping and duplicate policy; preserve required order. |
| 3 | SC02 / `03-big-o-time-and-space-complexity.md` | M05-01, M05-02 | Count operations and distinguish input size and auxiliary space. |
| 4 | SC02 / `04-choosing-lists-dictionaries-sets-stacks-and-queues.md` | M05-02, M05-03 | Justify a collection based on operations and constraints. |
| 5 | SC02 / `06-recursion-basics.md` | M05-03, M05-04 | Trace a bounded recursive call and identify a base case. |
| 6 | SC03 / `05-comprehensions-and-readable-code.md` | M05-01, M05-02 | Rewrite a clear loop as a simple comprehension. |
| 7 | SC03 / `08-sorting-stability-key-functions-and-multiple-keys.md` | M05-02, M05-05 | Trace key-based stable sorting and tie order. |
| 8 | SC03 / `09-nested-comprehensions-and-when-to-prefer-loops.md` | M05-05, M05-08 | Choose loops over obscure nested comprehensions when appropriate. |
| 9 | SC03 / `10-common-collection-bugs-and-readability-review.md` | M05-04, M05-06, M05-09 | Find and correct a mutation, ordering or readability defect. |
| 10 | SC04 / `07-basic-parsing-and-regular-expressions.md` | M05-01, M05-10 | Specify a bounded text format, valid and malformed records. |

Learn a clear loop before the equivalent comprehension. Trace calls from M04 before recursion; keep recursive tasks bounded. Basic complexity here is growth intuition, not a universal timing guarantee. M05-07 follows the collection group review in the original tree; full structured file parsing and error handling belong later.

### 5.6 Module projects and exit sequencing

| Module | Original module-project file | Minimum readiness evidence before the project | Review before moving on |
|---|---|---|---|
| M01 | `01-trace-and-test-a-small-business-rule-algorithm.md` | Contract, trace and expected outputs on paper | Independent threshold/guard variation and corrected trace |
| M02 | `01-interactive-expense-and-temperature-calculator.md` | Working interpreter; numeric and text handling | Controlled valid input, boundary calculation and stated unsupported inputs |
| M03 | `01-transaction-classifier-and-summary.md` | Conditions, loops and termination | Classify and account for synthetic records, including empty input |
| M04 | `01-reusable-business-rule-function-library.md` | Call contracts, scopes and composition | Independent function and refactor with expected cases |
| M05 | `01-group-and-deduplicate-order-records.md` | Collections, ordering, basic complexity and parsing | Reconcile accepted/rejected/duplicate records under a defined policy |

Module projects are instructional exercises, not substitutes for the ten stage-level repositories. A later module may deepen an early technique without invalidating the early project's bounded scope. Use the actual project brief and module gate when available; otherwise retain the activity as provisional practice, not accepted completion.

## 6. Cross-category Stage 1 dependency graph

The original parent stage contains C01–C07 and M00–M27. The following recommended immediate module dependencies are consistent with File 002's waves and the topic map. All inherit C01 exit. They specify a conservative path for full module learning, not a claim that all individual topics require every predecessor. For example, a safe standard-library preview may be useful during M07 even though full M14 comes later. Never require a learner to complete an entire specialist module just to use an elementary concept introduced earlier.

| Module | Original category | Immediate recommended admission | Purpose | Demonstration before dependent use |
|---|---|---|---|---|
| `06-Exceptions-Validation-and-Resource-Management` | C02 | M05 | Handle invalid values and resource failures deliberately. | Explain the failure path and verify cleanup. |
| `07-Text-Files-Structured-Data-and-CLI-Programs` | C02 | M06 | Read/write local data and build small CLI contracts. | Reject malformed records; distinguish output and errors. |
| `08-Modules-Packages-Dependencies-and-Code-Quality` | C04 | M07 | Organize modules, environments and dependencies. | Reproduce a clean local import and environment. |
| `09-Testing-and-Systematic-Debugging` | C05 | M08 | Use automated tests and systematic debugging. | Reproduce a failure, repair it and run regression checks. |
| `10-Object-Oriented-Programming-and-Data-Modelling` | C03 | M09 | Model state with objects and explicit responsibilities. | Test a legal and illegal state transition. |
| `11-Python-Typing-and-Interface-Contracts` | C03 | M10 | Express interface contracts using typing. | Check a typed interface and independently validate input. |
| `12-Iterators-Generators-Decorators-and-Context-Managers` | C03 | M06, M11 | Reason about iterators, generators, decorators and resource lifecycle. | Demonstrate lazy consumption and cleanup on early exit. |
| `13-Advanced-Python-Data-Model-and-Object-Design` | C03 | M10, M12 | Use advanced object/data model behavior deliberately. | Explain and test an object protocol. |
| `14-Standard-Library-Toolkit` | C02 | M07 | Select relevant standard-library tools for a specified task. | Demonstrate a deterministic local operation and edge case. |
| `15-Bytes-Binary-Data-and-Advanced-Text-Processing` | C02 | M14 | Handle byte/text boundaries and advanced text processing. | Verify encoding and malformed-input behavior. |
| `16-Software-Design-Principles-Patterns-and-Library-API-Design` | C04 | M09, M10, M11 | Design maintainable interfaces and patterns. | Defend a simpler design and demonstrate a contract test. |
| `17-Secure-Python-Coding` | C05 | M09 | Apply secure coding, input and dependency safeguards. | Reject unauthorized or malformed input in a bounded lab. |
| `18-Production-Habits-for-Python-Programs` | C05 | M08, M09, M17 | Apply configuration, logs and release/operational habits. | Reproduce a local run and a failure/recovery record. |
| `19-Concurrency-Parallelism-and-Asynchronous-Python` | C06 | M12, M14, M17, M18 | Learn bounded concurrent and asynchronous work. | Verify timeout, cancellation and task accounting. |
| `20-Advanced-Testing-and-Test-Architecture` | C05 | M09, M16, M17, M18 | Design advanced independent tests and failure cases. | Demonstrate that an intentional defect is detected. |
| `21-Profiling-Memory-and-Runtime-Performance` | C06 | M09, M12 | Profile matched workloads and explain measurement scope. | Record environment, baseline, outputs and resource measurements. |
| `22-Packaging-Distribution-and-Publishing` | C04 | M08, M09, M16, M17, M18 | Build and distribute packages safely in a local environment. | Clean install and import; no public publishing required. |
| `23-Code-Reading-Refactoring-and-Code-Review` | C04 | M09, M16 | Read, review and refactor code with preserved contracts. | Explain a diff and reproduce regression tests. |
| `24-Modern-Python-Language-Features-and-Version-Compatibility` | C07 | M13 | Evaluate language features against a declared version target. | Verify supported syntax and behavior with a version matrix. |
| `25-Data-Visualization-and-Notebook-Workflows` | C02 | M07, M08 | Use data visualization and reproducible notebooks. | Restart and reproduce a small synthetic analysis. |
| `26-Metaprogramming-and-Dynamic-Python` | C07 | M13, M16, M24 | Understand metaprogramming and dynamic behavior. | Explain why ordinary interfaces may be preferable. |
| `27-CPython-Internals-and-Runtime-Behaviour` | C07 | M13, M21, M24 | Understand runtime internals and implementation-dependent behavior. | Separate language guarantees from measured interpreter observations. |

The default route is M06 → M07 → M08 → M09 → M10 → M11 → M12 → M13 → M14 → M15 → M16 → M17 → M18 → M19 → M20 → M21 → M22 → M23 → M24 → M25 → M26 → M27. This is a valid conservative order, not the only possible order. M14 can move earlier after M07. M20 can precede M19 for synchronous work once M16–18 and its other dependencies are met. M21 synchronous profiling can also precede M19 once M09/M12 and applicable measurement prerequisites pass; concurrent profiling requires M19. M16 advanced protocol or iterator-dependent designs require the corresponding M12/M13 knowledge. M22 and M23 may be scheduled earlier once their prerequisites pass. Before concurrency-specific or plugin-specific tests, obtain the matching implementation knowledge even if the generic M20 gate was already passed. Preserve the original category folders, including C02 containing M14, M15 and M25, and C04 containing M08, M16, M22 and M23. The prerequisite records for future modules must be checked when their actual content becomes available.

### 6.1 Cross-category reinforcement and deferred depth

| Early capability | Later owner | Trigger for revisit |
|---|---|---|
| Controlled invalid input (M02/M03) | M06 exceptions/validation, M17 secure coding | Before untrusted or malformed inputs, file failures and robust CLI work |
| Paper state and object semantics (M01/M02) | M10, M13 | Before modelling entities and advanced protocols |
| Function contracts and tests (M04) | M08/M09/M11/M16/M20/M23 | Before package boundaries, typed interfaces, systematic tests and refactors |
| Observed iteration (M02) and loops (M03) | M12, M19 | Before lazy/resource-owning iterators or concurrent execution |
| Text parsing (M05) | M07/M14/M15 | Before persistent files, encodings and structured data |
| Basic resource growth (M05) | M21, M27, formal DSA | Before measured performance work or interpreter-specific conclusions |
| Simple script execution (M02) | M08/M18/M22/M24 | Before dependency management, distribution or compatibility claims |
| Ordinary explicit function dispatch (M04) | M16, M26 | Before dynamic registration; extra metaprogramming only when a requirement justifies it |

Security begins with safe workspace and synthetic inputs, not only after M17. Testing begins with hand-derived cases in M01, not only after M09. Do not interpret deferred teaching depth as permission to bypass safety or correctness. For M21, use the upstream performance-measurement prerequisite before claiming a measurement result; M19 is conditional for concurrent workloads. All mandatory later modules retain their owning learning outcomes; extra specialist depth beyond them is justified by a requirement.

## 7. Stage repository admission: all ten projects

Project IDs P01–P10 below refer to their exact same-number directories and companion `.md` specifications inside `00-Stage-1-Overview/Projects/`. M-numbers always refer to Stage 1. The explicit project prerequisites are preserved from Files 001 and 002; the graph in Section 6 adds inherited dependencies. Project-specific criteria take precedence. Initial admission and full hardening are separate decisions. All statuses in this table describe the rules, not your actual progress.

| Repository | Explicit prerequisites and inherited admission | Evidence that unlocks the project | Block or defer when |
|---|---|---|---|
| `01-personal-expense-ledger-cli` | M01–09; revisit M17–18 for hardening | Local functions, numeric representation, file/CLI behavior and regression tests | No restart/persistence evidence or unsafe input handling; hardening pending |
| `02-log-investigation-and-reliability-cli` | M01–09, M14, M17–18 | Bounded parser, filter/report and malformed-record handling | No safe synthetic logs or parser evidence |
| `03-data-quality-and-transformation-pipeline` | M01–09, M14, M17–18 | Validation contract, deterministic transform, accepted/rejected reconciliation | No independent row accounting or data contract |
| `04-rule-based-risk-review-engine` | M01–11, M16–18, M20 | Rule precedence, typed contracts and independent golden cases | No threshold/conflict policy or reliable oracle |
| `05-inventory-management-system` | M01–11, M16–18, M20 | State model, repository boundary, integration and rejection tests | Invalid state transitions can persist |
| `06-reusable-python-validation-library` | M01–13, M16–17, M20, M22–23; M18 CI concepts | Reusable callable contract, clean installation, regression and CI evidence | No clean import, unverified package or weakened tests |
| `07-concurrent-api-data-collector` | M01–09, M11–12, M14, M17–21 | Sequential baseline, bounded concurrency, timeouts, cancellation, retries and accounting | M19 or its failure cases unverified; no safe mock target |
| `08-streaming-log-processing-toolkit` | M01–09, M12, M14–15, M17–18, M20–21 | Generator lifecycle, bounded aggregation, baseline comparison and profiling | Unbounded memory or no matched-workload measurement |
| `09-plugin-based-task-execution-engine` | M01–13, M16–18, M20, M22–23; extra M26 depth only if justified | Explicit allowlisted registry, interface, failure handling and packaging | Unknown/untrusted plugin execution or no contract tests |
| `10-production-python-application` | All applicable core Stage 1 modules; stage gate after C02–C07; extra S-depth as justified | Integrated local vertical slice, release/recovery, independent tests and defense | Any mandatory gate, safety criterion or release evidence unresolved |

**Important conditional dependency example:** P08 explicitly requires M21, but its supplied entry list does not require M19. For synchronous profiling, use M09/M12 and the relevant M21 evidence; add M19 before profiling concurrent workloads. P04/P05 require M16 and M20; M12/M13 are useful for advanced design patterns when the applicable task requires them, not unconditional extra project gates. Do not waive the mandatory stage outcomes: M19 and M12/M13 are still part of Stage 1. If the owning module later establishes a stronger prerequisite, record it and resolve the gap before admission.

Use the following admission procedure each time:

1. Read the project specification and state its intended scope, including what it must not do.
2. Resolve explicit prerequisites and their inherited dependencies. Check the relevant independent evidence, not just time spent or files read.
3. Verify that the environment, data rights, input bounds and external-action permissions are appropriate. Default to synthetic local data and mock endpoints. No paid service, production account or real customer data is needed.
4. Record a decision: admitted for a scoped learning build, blocked pending evidence, or deferred. If blocked, choose the earliest unmet dependency and plan a reassessment.
5. After implementation, separately run the project's actual acceptance checks. Record results, failures, corrections and remaining risks. Do not call admission a pass.

## 8. Downstream study and reuse boundaries

The parent tree has two top-level stages: `01-Programming & Computational Thinking/` and `02-Data Structures & Algorithms/`. Within the latter is `00-Stage-3-Overview/`. Preserve the legacy label; a separate third top-level stage is not established by this tree. The scheduled boundary-map file owns detailed numbering analysis. After the applicable Stage 1 gates, DSA starts from formal algorithmic reasoning rather than reteaching Python syntax. A small DSA bridge can be used as reinforcement after C01 if it does not substitute for Stage 1 completion or require a skill that is not yet demonstrated.

| DSA category | Stage 1 reuse | Later prerequisite/depth |
|---|---|---|
| C01-Algorithmic Foundations and Problem-Solving | M01 correctness, M02–05 Python, M09 tests | Formal complexity, correctness method, coding toolkit |
| C02-Sequence, Search, Sorting and Range Patterns | M02 sequences/maps, M03 loops, M05 sorting | DSA C01, then search and range patterns |
| C03-Abstract and Advanced Data Structures | M05 data choice, M04 functions, M10 object modelling | DSA C01 and relevant sequences; implement abstract structures |
| C04-Graph Algorithms and Network Optimization | M01 state, M04 functions, M05 recursion | Relevant DSA collections/traversal prerequisites before graph algorithms |
| C05-Algorithm Design Paradigms and Optimization | M01 decomposition, M05 growth/recursion | DSA C01 and relevant structure/pattern modules before DP or search |
| C06-Specialized Mathematical, Bitwise and String Algorithms | M02 representation, M05 text | Relevant mathematical and algorithmic foundations; no advanced math assumed now |
| C07-Applied DSA for Data, Systems and AI Engineering | M05, M12, M19–21 as applicable | DSA foundations plus domain-specific requirements before indexing/retrieval/scheduling |
| C08-Interview Preparation, Practice and Integrated Capstones | Independent problem solving and review across Stage 1 | Applicable DSA patterns, timed practice and integrated evidence |

The full downstream discipline owns its own criteria; this guide does not grant automatic admission based on one row. Practical uses of the same foundations include:

| Discipline | Reuse from this stage | What remains owned downstream |
|---|---|---|
| Data Engineering & Architecture | Parsing, validation, grouping, file contracts, tests | SQL, database and platform pipelines |
| DevOps | Local scripts, process awareness, exceptions and logging | CI/CD, infrastructure, SRE and platform operation |
| Machine Learning Foundation | Numeric reasoning, deterministic functions, datasets and testing | ML mathematics, training, evaluation, MLOps |
| Machine Learning Specialization | Resource measurement, concurrency, interfaces and reproducibility | Specialized model and inference systems, applied AI |
| Backend & Distributed Systems | CLI/domain interfaces, state, validation and failure handling | Network services, protocols, distributed consistency and scaling |
| Full Stack AI Engineering / Cloud AI Services for Enterprise | Python contracts and safe integration | Web/client engineering, model APIs, managed services and identity |
| Solution Engineering and Customer Delivery / AI Product & Business Strategy | Requirements, trade-offs and evidence integrity | Discovery, commercial decisions, customer acceptance and outcomes |
| Shipped Projects Portfolio | Reproducibility, review and test evidence | Release maturity and independently substantiated claims |
| Agentic Workflow Integration Supplement / AI-Assisted Software Engineering & Coding Agent Workflows | Independent coding, deterministic contracts, test oracles and safe review | Bounded autonomy, integration, coding-agent governance and advanced evaluation |

## 9. Worked case: dependency admission for a concurrent API collector

You are a beginner who has finished reading the project brief for P07. The goal is to collect responses from several simulated requests without losing track of successes and failures. The full implementation belongs to later modules, not this orientation. Use the case to learn dependency reasoning without code or network access.

### 9.1 Contract and dependency trace

Assume a local synthetic exercise with exactly four distinct input IDs A, B, C and D. Each must receive exactly one terminal status: success, permanent failure or cancelled. A retry is another attempt for the same ID, not a new input. No external services, live credentials or real data. Example contract: one success for A, one success for B after a retry, permanent failure for C, cancellation for D. Derive the expected outcomes independently of any implementation.

| ID | First attempt | Later attempt (if applicable) | Terminal outcome |
|---|---|---|---|
| A | success | none | success |
| B | transient failure | success | success |
| C | permanent failure | none | permanent failure |
| D | cancelled | none | cancelled |

Expected terminal accounting: 2 successes + 1 permanent failure + 1 cancelled = 4 distinct inputs. In this illustrative trace there are 5 attempts including the cancelled attempt; attempt accounting must be defined by the actual project contract. If cancellation occurred before an attempt started, a different count would be appropriate. This example explicitly marks D's attempt as started and cancelled.

The full P07 gate requires the explicit modules in Section 7. M19 includes bounded concurrency and cancellation; it inherits M12 iteration/lifecycle, M14 library tools and M17–18 safeguards. M20 supplies failure/independent test architecture and M21 supplies matched measurement. M11 covers interfaces. M06–09 supply error, CLI, modularity and testing capabilities. For initial learning, solve the accounting on paper; for a later sequential baseline, use the applicable M01–09 and relevant safe mock/contract knowledge. Do not equate success with full concurrency readiness.

Suppose the learner has independently demonstrated M01–18, but M19 is not yet verified, M20 is awaiting assessment, and M21 has not started. The result is **blocked for the full P07 build**, even though many prerequisites are complete. This is a hypothetical record only. Next actions: learn M19, independently reproduce a bounded cancellation example when taught, then complete applicable M20/M21 gates. A paper exercise is still allowed now.

### 9.2 Negative evidence exercise

A proposed summary claims 3 successes, 1 failure and 1 cancellation for the four IDs because B's retry bookkeeping incorrectly recorded an extra successful terminal result. The total is 5, not 4. The record is inconsistent even before execution. Reject the summary. Restore the independently derived terminal accounting and require a test that distinguishes attempts from inputs. A passing test written to expect 5 would be an incorrect oracle; an oracle is an independent specification of expected behavior.

Why this matters: in engineering, dependencies include conceptual and failure-handling capabilities, not just imports. A system that works on a successful path but loses track of a cancelled request is not ready for its full acceptance review. The actual project tests and resource constraints must still be established later.

## 10. Independent activities and remediation

### Activity A — Entry readiness and study routing (beginner, 20–30 minutes)

**Prerequisites:** read Sections 1–5, have an authorized disposable local workspace if doing the file diagnostic. **Objective:** locate one real readiness gap and decide the next learning activity. Complete the upstream checks in Section 3 at the depth required for your current checkpoint. On paper, choose one lesson from M03 or M04, write its direct prerequisites and trace at least two indirect prerequisites through the table. Mark their evidence status. Explain why a helpful preview is not the same as mastery. Do not run unfamiliar commands or submit sensitive data. Expected deliverable: a short dependency chain, actual evidence references and one targeted remediation plan. Acceptance: exact IDs, no cycles, no invented verification, realistic next step. If a prerequisite is missing, return to its owner and reassess with a fresh example.

### Activity B — Independent project admission decision (beginner-to-intermediate planning, 25–40 minutes)

**Prerequisites:** Sections 6–9; coding not needed. **Objective:** reason about a different project, P08 streaming log processing. Assume M01–18 and M20 have verified evidence, M19 and M21 do not. Use the explicit P08 prerequisites and Section 6's proposed graph to decide admission. Identify the explicit gap and distinguish it from the conditional concurrency requirement. Explain why a synchronous generator is not itself a concurrent collector, and what new evidence would be needed for a concurrent profiling workload. Then derive expected totals for a new four-record synthetic grouping problem with one malformed record. Do not use an AI solution or execute a real streaming workload. Expected deliverable: dependency record, admission decision, expected counts, failure case, and reassessment condition. Acceptance: full build remains blocked while required evidence is missing; the counts reconcile with the learner's written policy; no requirement is silently waived. Ask the mentor to review after your independent attempt.

### Activity C — Revisit after M03/M04 (deferred executable exercise)

When M03-09 is complete, return to M01-10 with a small bounded loop from the owning lesson. Predict a trace before execution, explain the invariant, then verify a fresh boundary case. After M04-16, wrap an analogous calculation in a small function and derive an independent expected-value table. If behavior differs, locate the first mismatch, fix it and rerun the original and new cases. Record interpreter/version, inputs, actual outputs, assistance and evidence. Do not use a live service, unbounded input or arbitrary generated code. This is a reinforcement activity; the actual coding details are owned by the future lessons.

### 10.1 Reusable dependency and revision record

Use this record for one dependency at a time. Transfer to `progress-tracker.md` when available. It is not an additional required curriculum file.

| Field | Your entry |
|---|---|
| Target lesson/module/project and exact path or ID | |
| Required capability and depth (introduction/practice/independent mastery) | |
| Direct prerequisite and owning path | |
| Inherited prerequisite(s) | |
| Status (not attempted / learning / awaiting evidence / verified / needs remediation / deferred or blocked) | |
| Independent evidence link and date | |
| Expected result vs actual result (or not run) | |
| Environment/version if executable | |
| Assistance and verification performed | |
| Gap, remediation and fresh reassessment task | |
| Admission decision and reason | |
| Next review checkpoint | |

A practical decision flow:

```text
Select a target and its required capability
                  |
                  v
Resolve direct and inherited prerequisites
                  |
                  v
Are required evidence and safety conditions satisfied?
      | yes                           | no / unknown
      v                               v
Admit scoped activity            Mark blocked / awaiting evidence
      |                               |
      v                               v
Study / build / verify           Find earliest missing capability
      |                               |
      v                               v
Apply owning completion gate     Revise and reassess independently
      |                               |
      +------------ review <----------+
```

At each checkpoint, ask what was learned, what can be independently demonstrated and what remains unknown. Failure in a mandatory correctness, safety or integrity requirement blocks that gate; an average score cannot offset it. You can still revise unrelated safe material. Use an AI tutor only after your own attempt, to explain a concept or suggest a review. Do not treat generated code, an AI assertion of test success or a copied answer as independent evidence. Check both implementation and tests for weakened expectations, removed cases or unexplained changes. Retain actual failed and corrected results.

## 11. Orientation mastery check and navigation

Before leaving this file, confirm that you can do the following without a reference solution:

- [ ] Explain direct, transitive and revisit relationships using one example each.
- [ ] Identify the difference between paper-first admission and executable M02 admission.
- [ ] Locate the correct owner of a gap in terminal use, object semantics, loop termination or function contracts.
- [ ] Explain why M01-10 can precede M03-09 without a circular dependency.
- [ ] Explain why M04-08 is studied before closure lessons without moving any original file.
- [ ] Identify C02–C07 dependencies without treating category order as learning order.
- [ ] Decide admission for one stage repository, including inherited dependencies, and distinguish admission from acceptance.
- [ ] Complete an independent dependency record and explain one unresolved item and a reassessment condition.
- [ ] State the boundary between Stage 1 basic complexity and formal DSA, preserving the original legacy stage label.

Suggested navigation: first the topic map and learning plan, then this guide, then [progress-tracker.md](progress-tracker.md) and [stage-2-and-stage-3-boundary-map.md](stage-2-and-stage-3-boundary-map.md). Next read the four SC02 governance documents: `ai-assisted-coding-verification-rules.md`, `project-acceptance-and-evidence-standard.md`, `source-and-version-register.md` and `stage-completion-gates.md`. Preview the project briefs and return to the module README and relevant completion gate before each exit. Planned files may not exist until their scheduled generation; do not invent their contents. The shared standards own formal lesson, exercise, code-review, architecture-decision, project, security, test-plan and completion-evidence templates. Use their approved versions when available. This guide does not waive them.
