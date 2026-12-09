# Module 05 — Problem-Solving, Collections, and Algorithmic Habits

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C01-Programming and Computational Thinking Foundations/`  
**Module:** `05-Problem-Solving-Collections-and-Algorithmic-Habits/`  
**Document:** Module-root `README.md`

## 1. Purpose and learning objectives

This module is the final module of C01. It integrates the values and collections of M02, control flow of M03, and reusable functions of M04 into small, testable collection-processing algorithms. The intended exit outcome is: **Process collections, select data structures and estimate growth.** You will learn to choose an appropriate representation, formulate an input/output contract, derive the expected result, implement the simplest correct algorithm, test boundary and failure behavior, and explain cost and trade-offs independently.

For example, a business order feed may contain repeated deliveries of the same order. Counting every received row as a new order can inflate a report. Removing every repeated amount can lose distinct orders. You must identify the actual business identity and distinguish equivalent retransmissions from incompatible payloads, then aggregate the accepted records and make ordering explicit. The module develops these habits before later data engineering, production Python and DSA work.

By the end, you should be able to:

- Decompose search, counting, filtering, mapping, aggregation, grouping and deduplication into testable operations.
- Choose lists, dictionaries, sets, stacks and queues based on behavior and cost; explain the assumptions behind complexity estimates.
- Trace recursion, establish termination, and prefer an iterative alternative when it is simpler or safer.
- Use comprehensions, stable sorting and multiple-key ordering without obscuring data contracts or mutation.
- Diagnose collection errors using small counterexamples, fix them, preserve input when required, and retain regression evidence.
- Parse bounded text using ordinary string methods or regular expressions, distinguish structural validity from semantic requirements, and avoid unnecessary pattern complexity.
- Independently implement and defend the module project and demonstrate the outcome with reproducible evidence.

This README is a navigation and learning guide. It is not a replacement for the individual lessons, the project specification, practice questions, or the module completion gate. Read it before study and return after the project and review.

## 2. Prerequisites and entry check

Complete the relevant M02–04 lessons (and their preceding prerequisites) before this module. In particular:

| Prior module | Knowledge to demonstrate | If blocked |
|---|---|---|
| `02-Python-Core-Language-and-Data-Types/` | Integers, strings, lists, tuples, dictionaries, sets, equality, indexing and mutability | Revisit values, collections and object relationships. |
| `03-Control-Flow-and-Iteration/` | Conditions, `for`/`while`, range, termination, tracing and accumulators | Trace short loops on paper before executing. |
| `04-Functions-Scope-and-Functional-Programming/` | Arguments, returns, scope, pure transformations and input ownership | Write a small function and test repeated calls. |
| Earlier computational thinking and computer literacy | Pseudocode, expected output, terminal, editor, script execution and basic arithmetic | Revisit M01 or Computer Fundamentals as appropriate. |

Before the first lesson, work without AI: predict the sum and nonnegative values of `[-1, 0, 2, 2]`; trace the positions visited by a loop; explain why `set` changes duplicate occurrence semantics; implement a function that returns a new filtered list without mutating its argument; test empty input. Expected checks for this entry exercise are sum `3` and filtered list `[0, 2, 2]`. Write your reasoning before running Python. If you cannot explain the outputs or independently implement the function, remediate the prerequisite rather than memorizing the later examples. This is a suggested diagnostic, not a new formal prerequisite assessment.

## 3. Complete original module project tree

The following is the full official module structure (16 Markdown files). Preserve filenames, capitalization and subcategory order. In particular, the numeric prefixes are identifiers, not a rule to reorder lessons across subcategories. The two README files have different responsibilities.

```text
05-Problem-Solving-Collections-and-Algorithmic-Habits/
├── SC01-Collection-Processing-Grouping-and-Deduplication/
│   ├── 01-search-count-filter-map-and-aggregate.md
│   └── 02-grouping-deduplication-and-sorting.md
├── SC02-Complexity-Data-Structure-Selection-and-Recursion/
│   ├── 03-big-o-time-and-space-complexity.md
│   ├── 04-choosing-lists-dictionaries-sets-stacks-and-queues.md
│   └── 06-recursion-basics.md
├── SC03-Comprehensions-Sorting-and-Readability/
│   ├── 05-comprehensions-and-readable-code.md
│   ├── 08-sorting-stability-key-functions-and-multiple-keys.md
│   ├── 09-nested-comprehensions-and-when-to-prefer-loops.md
│   └── 10-common-collection-bugs-and-readability-review.md
├── SC04-Parsing-and-Regular-Expressions/
│   └── 07-basic-parsing-and-regular-expressions.md
├── Projects/
│   ├── 01-group-and-deduplicate-order-records.md
│   └── README.md
├── README.md
├── completion-gate.md
├── practice-questions.md
└── roadmap-Problem-Solving-Collections-and-Algorithmic-Habits.md
```

The project directory consists of a brief and a navigation README, not a supplied runnable code repository. Create your own code and evidence in a separate local workspace. No new mandatory curriculum-tree entries are introduced by this README.

## 4. Lesson navigation and file responsibilities

Read the topics in the displayed sequence. For each topic, first study its theory and trace, then complete guided coding, independent exercises, the applicable mini-project and its own review requirements. Do not skip a lesson because a later one appears to contain similar syntax.

### SC01 — Collection Processing, Grouping and Deduplication

Build the vocabulary of collection-processing operations and business-record identity. Start with explicit loops, then compare suitable built-ins and select the required result contract.

**1. [Search, count, filter, map and aggregate](SC01-Collection-Processing-Grouping-and-Deduplication/01-search-count-filter-map-and-aggregate.md)**

Process occurrences, distinguish selection from transformation, and combine results using counters and accumulators. Suggested minimum evidence: Trace `[2, -1, 4, 2]` and compare a loop with built-ins; test empty input and repeated values. Complete the linked lesson’s full practical requirements.

**2. [Grouping, deduplication and sorting](SC01-Collection-Processing-Grouping-and-Deduplication/02-grouping-deduplication-and-sorting.md)**

Separate business identity from payload; group, aggregate and order records without silently losing conflicts. Suggested minimum evidence: Group orders by customer; test identical and conflicting IDs and explain the selected conflict policy. Complete the linked lesson’s full practical requirements.


### SC02 — Complexity, Data Structure Selection and Recursion

Reason about growth, choose suitable collections and understand recursive decomposition. Reuse the explicit loops and contracts already introduced; formal algorithm proofs and specialized data structures belong to DSA.

**3. [Big-O time and space complexity](SC02-Complexity-Data-Structure-Selection-and-Recursion/03-big-o-time-and-space-complexity.md)**

Model input size, operation growth and auxiliary storage; distinguish expected, worst-case and amortized costs. Suggested minimum evidence: Compare linear and all-pairs counts at n and 2n; explain why a timing result alone cannot establish a bound. Complete the linked lesson’s full practical requirements.

**4. [Choosing lists, dictionaries, sets, stacks and queues](SC02-Complexity-Data-Structure-Selection-and-Recursion/04-choosing-lists-dictionaries-sets-stacks-and-queues.md)**

Select collections from ordering, membership, identity and access requirements. Suggested minimum evidence: Compare list-based FIFO and deque-based FIFO, including duplicate and capacity policy. Complete the linked lesson’s full practical requirements.

**5. [Recursion basics](SC02-Complexity-Data-Structure-Selection-and-Recursion/06-recursion-basics.md)**

Understand base cases, progress, call frames, returned results and the cost of recursive decomposition. Suggested minimum evidence: Trace factorial at 0 and 3; compare iteration; reject negative inputs and defend termination. Complete the linked lesson’s full practical requirements.


### SC03 — Comprehensions, Sorting and Readability

Make collection transformations concise without losing correctness. Learn explicit ordering requirements, shape-preserving operations and evidence-based debugging. Review behavior before optimizing syntax.

**6. [Comprehensions and readable code](SC03-Comprehensions-Sorting-and-Readability/05-comprehensions-and-readable-code.md)**

Build list, set and dictionary results with simple transformations and filters; distinguish eager and lazy evaluation. Suggested minimum evidence: Rewrite a positive-square loop as a comprehension and test empty, negative, zero and duplicate cases. Complete the linked lesson’s full practical requirements.

**7. [Sorting stability, key functions and multiple keys](SC03-Comprehensions-Sorting-and-Readability/08-sorting-stability-key-functions-and-multiple-keys.md)**

Distinguish stable sorting, tie handling and deterministic output; select named or tuple keys. Suggested minimum evidence: Sort by `(customer, order_id)`; compare stable passes and test equal keys. Complete the linked lesson’s full practical requirements.

**8. [Nested comprehensions and when to prefer loops](SC03-Comprehensions-Sorting-and-Readability/09-nested-comprehensions-and-when-to-prefer-loops.md)**

Trace nested clause order and output shape; reason about result cardinality and use loops for multi-step validation. Suggested minimum evidence: Flatten `[[1, 2], [3]]` in two ways; test empty rows and explain output size. Complete the linked lesson’s full practical requirements.

**9. [Common collection bugs and readability review](SC03-Comprehensions-Sorting-and-Readability/10-common-collection-bugs-and-readability-review.md)**

Detect indexing, mutation, aliasing, missing-key, deduplication and ordering defects; review and refactor safely. Suggested minimum evidence: Reproduce mutation during iteration, repair with a filtered copy, and verify duplicates, missing keys and ownership. Complete the linked lesson’s full practical requirements.


### SC04 — Parsing and Regular Expressions

Convert bounded text to structured data; distinguish parsing from validation, choose simple string methods when appropriate and understand resource risks.

**10. [Basic parsing and regular expressions](SC04-Parsing-and-Regular-Expressions/07-basic-parsing-and-regular-expressions.md)**

Convert structured text into fields; separate matching, extraction, conversion and validation. Suggested minimum evidence: Validate `SKU-123` with fullmatch and string methods; reject suffixes and non-ASCII digits for this contract. Complete the linked lesson’s full practical requirements.

### Projects — integrated practice

| File | Responsibility |
|---|---|
| [Group and deduplicate order records](Projects/01-group-and-deduplicate-order-records.md) | Complete project specification, dataset, expected report, two algorithms, executable acceptance checker, independent extension and exit criteria. |
| [Projects/README.md](Projects/README.md) | Project entry point, workspace and commands, implementation workflow, evidence and project-level acceptance navigation. |

### Module-root documents — navigation, practice and assessment

| File | Responsibility |
|---|---|
| `README.md` (this file) | Module context, original tree, lesson navigation, environment, progression and evidence overview. |
| [completion-gate.md](completion-gate.md) | Module exit assessment; integrates lesson evidence, project acceptance and independent demonstration. |
| [practice-questions.md](practice-questions.md) | Mechanism explanations, tracing, implementation and debugging variations; derive expected results before execution. |
| [Module-specific roadmap](roadmap-Problem-Solving-Collections-and-Algorithmic-Habits.md) | Detailed dependency-aware study sequence and revision guidance. |

Links target the original tree, even when a partial distribution has not yet supplied a destination. If a target is unavailable, obtain its original file before relying on it. Do not replace the designated gate with this overview or silently rename a target. Place this README in the module root so the relative links work.

## 5. Environment and tools

Use a local terminal, text editor and CPython 3.12 with the standard library. Use synthetic inputs and an isolated scratch workspace. No third-party installation, cloud account, API, GPU, database or deployment is required. The earlier environment and terminal lessons govern platform-specific setup. Verify your interpreter using the following commands (`python` denotes your installed Python 3.12 command; substitute `py -3.12` on Windows or `python3.12` on Linux/macOS when available):

```bash
python --version
python -c "import sys; print(sys.executable); print(sys.flags.optimize)"
```

Confirm the version is 3.12.x and the optimization flag is 0. If not, correct the environment or record the actual compatibility limitation. Do not disable assertions using `-O`, `-OO` or `PYTHONOPTIMIZE` for the supplied project checker. Copy runnable code blocks into scratch Python files, not the Markdown itself; run the script using the verified interpreter. Preserve expected outputs independently of the implementation. Do not run unfamiliar commands or install packages proposed by an AI assistant without inspecting them.

| Tool / feature | Role |
|---|---|
| Python built-in collections and functions | Data representation, loops, filtering, grouping, keys and sorting |
| `collections` | Deque and appropriate grouping helpers introduced in the lessons |
| `re` and ordinary string methods | Bounded text matching and parsing |
| Standard-library testing helpers and assertions | Reproducible correctness checks under the defined local contracts |
| Logical work counters; optional `timeit` | Compare operation growth; optional timings are not complexity proofs |
| Editor and local scratch files | Implementation, controlled debugging and evidence collection |

Use the original shared exercise, test-plan, review, security, project and completion-evidence standards when available. The local examples and evidence suggestions do not supersede those standards.

## 6. Recommended learning sequence and study method

1. Revisit M02–04 and complete the entry check in §2. Read the module roadmap when available.
2. Study SC01, then SC02, SC03 and SC04 in §4 order. In each lesson, follow **predict → trace → run → explain → modify → test → review**. Use paper before the interpreter for the first trace.
3. For each lesson, independently derive at least the required normal, boundary and negative expectations, run the examples, then complete its guided labs and independent assignments. Change one assumption without copying the worked solution. Record the observed result and explain any mismatch. When a lesson references an untaught mechanism, trace it conceptually and revisit its owning lesson later.
4. After all ten lessons, complete the order-records project entry check, implement both algorithms, run the checker and additional tests, perform the logical work experiment, and defend your decisions.
5. Use the practice questions to assess mechanisms, tracing and fresh variations without copying solutions. Submit the project and independent exercise evidence to the module completion gate. Resolve deficiencies and rerun the relevant checks before proceeding.

The category roadmap provides an initial planning estimate of 18–28 hours for M05. The expanded individual lessons provide their own study budgets, and the project brief suggests 6–10 hours of project implementation. These estimates are not additive as an approved module timetable; the expanded work may take substantially longer than the roadmap estimate. Reserve extra time for independent implementation, assessment and remediation. Advancement depends on evidence, not elapsed time. No fixed duration or lesson score alone establishes mastery.

## 7. Theory, coding and correctness expectations

For a collection-processing problem, record the input domain, identity, ordering and duplicate policies, output contract, error behavior and whether mutation is permitted. Choose the most direct data structure that satisfies those requirements. Write pseudocode or a trace, explain loop progress or recursive termination, and derive the expected result without using the program under test. Then implement small functions and compare alternatives. For any performance claim, specify the size parameter, counted operations, input distribution, expected versus worst-case model and auxiliary storage. Avoid equating asymptotic cost with measured wall-clock time.

For debugging, isolate a minimal failing case, retain the original fixture, inspect state and object ownership, identify the root cause, make a focused change and rerun the regression checks. Test that a deliberately defective version fails when the lesson requires it. Do not weaken tests to fit a result. Review error paths as well as success paths: missing keys, zero values, duplicates, conflicting data, invalid text, empty collections and unexpected ordering can all invalidate otherwise plausible results.

Use the lesson-specific assessment instructions. Several lessons propose a 14/16 local self-assessment target with critical practical gates. Such thresholds are instructional targets, not a module-wide numerical pass rule. A correct prediction without a defensible explanation or code that cannot be independently modified is insufficient evidence.

## 8. Module project — Group and Deduplicate Order Records

Start from the [project brief](Projects/01-group-and-deduplicate-order-records.md) and [project index](Projects/README.md). This is a bounded synthetic order-reporting component. The brief is authoritative for its interfaces, constraints, data model, tests and assessment. The project does not require recursive traversal or regex where a flat loop and ordinary string operations suffice. Choosing not to use an unnecessary technique is part of sound design.

Implement the dictionary-based primary function and independent linear-scan reference function specified in the brief. Both must validate the complete batch, distinguish exact retransmissions from conflicting identities, retain distinct genuine orders, group distinct paid orders, preserve input and return a fresh deterministic report. The data consists of `id`, `customer`, `amount_paise` and `status` fields. The limit is 100 input records; amounts are exact integer paise. A conflicting payload for the same ID is rejected, not silently overwritten. Cancelled records must also be validated. The project deliberately excludes persistence, cross-batch deduplication, payment processing and production deployment.

The representative nine-row fixture reconciles to seven unique orders, two exact retransmissions, five paid orders, two cancelled orders and 750 paid paise. Verify the whole nested expected report, not just totals. Compare both implementations with independently derived expectations. The brief's unchanged checker contains 14 valid and 67 invalid fixture entries per implementation. Complete its additional independent fixtures (at least six), defect checks (at least five, including removed conflict checking and early filtering), logical work counts for both distributions, independent paid-order lookup, policy note and defense. Follow the specific command and evidence requirements in the brief rather than creating a new checker here.

The project's proposed 85/100 rubric requires every mandatory project gate as well. It is not a substitute for the official module completion gate. Do not interpret the supplied specification or mentor verification as your own completed implementation.

## 9. Assessment, evidence and completion

Use [practice questions](practice-questions.md) for three kinds of assessment: explain a mechanism, predict a trace and independently implement or repair a fresh variation. Use the [completion gate](completion-gate.md) for module-level decisions. The category roadmap requires the module project, independent exercise, explanation and evidence demonstrating collection processing, data structure selection and growth estimation. This README summarizes those requirements and does not invent an alternative module scoring policy.

| Evidence to retain | Demonstration |
|---|---|
| Lesson traces and predictions | Original expected outputs, actual outputs and explanation of mismatches |
| Practical code | Guided tasks, independent variations, lesson-specific exercises and applicable mini-projects |
| Tests and defect recovery | Boundary and negative cases; independent expected results; failing and repaired runs |
| Project implementation | Both algorithms, complete acceptance evidence, logical counts and independent lookup/defense |
| Complexity and design reasoning | Cost model, ownership, ordering, input distribution and collection-choice justification |
| Review and reproduction | Actual interpreter/OS, commands, exit status, review findings, limitations and AI-use record |

A critical incorrect contract, unresolved conflict loss, incorrect result, untested critical case, missing ownership evidence or inability to explain the implementation requires remediation. Return to the owning lesson, derive a fresh expectation, fix the defect, rerun the relevant tests without changing their expected results to fit a bug, and reassess. Record progress as evidence, not as a claim based on reading. Suggested blank tracking: SC01 ___; SC02 ___; SC03 ___; SC04 ___; project ___; practice ___; module gate ___. Use your approved evidence template when available. Module completion remains a separate decision from curriculum file preparation.

## 10. Safety, independent work and subsequent curriculum

Use only synthetic data in disposable local files. Do not execute text as code, expose private records or credentials, remove validation for speed, or treat a bounded regex or local record limit as a full security boundary. Attempt each independent task without AI first; review any later AI-assisted changes, retain original tests, verify results independently and record the assistance. For the project, follow the specific no-AI independent lookup and defense requirements. A generated solution cannot substitute for your own reasoning.

M05 concludes C01, not the entire Python stage. After the applicable module and category completion requirements are met, the roadmap prioritizes M06 (`06-Exceptions-Validation-and-Resource-Management/`), M07 (`07-Text-Files-Structured-Data-and-CLI-Programs/`), M08 (`08-Modules-Packages-Dependencies-and-Code-Quality/`) and M09 (`09-Testing-and-Systematic-Debugging/`) according to prerequisites. M06 deepens the error and resource policies introduced here; M07 expands parsing and local structured-data workflows; M08 organizes reusable code; M09 deepens regression and debugging practice. Later OOP, typing, iterator, production, security and profiling modules extend these foundations. The separate Data Structures & Algorithms stage owns deeper proofs, data structure internals, sorting algorithms, recursion paradigms and interview techniques; M05 prepares for those rather than replacing them. The source's category and module names are retained; follow its dependency-aware sequence rather than assuming all numeric labels establish chronological order.

For data engineering and AI engineering, these foundations support predictable batch transformation, identity checks, feature preparation, reproducible rankings, evaluation summaries and data-quality checks. Production systems require additional architecture, testing, scale and security work not established by this small in-memory module. Return to this README after completing the module gate to locate evidence and identify remaining prerequisite gaps before the next category.
