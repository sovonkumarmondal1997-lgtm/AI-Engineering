# Core vs Specialist Topic Map

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C01-Programming and Computational Thinking Foundations/`  
**Module:** `00-Stage-1-Overview/`  
**Subcategory:** `SC01-Learning-Planning-Prerequisites-and-Progress/`

## 1. Purpose and how to use this map

Your first objective is to become capable of solving a small, unfamiliar problem independently in Python, not to memorize the entire language or immediately build an AI service. This map tells you what to master now, what to learn later, and what additional depth becomes necessary for a particular project. Return to it whenever you plan a module, choose a project or discover a prerequisite gap.

By the end of this orientation, you should be able to classify a topic, explain why it belongs at that depth, identify the lesson that owns it, and specify evidence that would demonstrate the skill. You are not expected to write Python before its lessons. Complete the classification activity on paper first and revisit the coding illustration after the relevant modules.

### 1.1 Classification and admission rules

| Code | Classification | Expected depth | Decision rule |
|---|---|---|---|
| F | Mandatory programming foundation | Explain, trace, implement and test a small example independently | Required for C01 exit; never skip merely because a topic looks advanced |
| P | Mandatory professional engineering foundation | Apply the practice to a small program, explain a defect or trade-off, and retain evidence | Required at the level taught in C01; deeper practice is revisited later |
| E | Professional engineering competency later in Stage 1 | Implement, integrate and verify at the owning module's gate | Deferred from C01, not removed from the curriculum |
| A | Advanced programming depth later in Stage 1 or DSA | Apply at the relevant module or project scope; justify the design and trade-offs | Deferred until prerequisites; not automatically elective |
| S | Specialist extension | Investigate and demonstrate only the extra depth justified by a requirement | Conditional depth, not permission to delete a named lesson or required project |
| R | Revisit | Reuse an earlier skill in a harder context and reverify | A learning action, not a replacement classification |

These codes are learning labels, not progress statuses or changes to the directory tree. F and P both mean mandatory within C01. The classification of advanced or specialist depth is separate from whether its owning module is mandatory. A named module or lesson remains scheduled; only extra depth beyond its prescribed learning outcomes can be conditional. In the absence of an explicit approved exemption, do not omit it. A project acceptance criterion can make an otherwise conditional extension necessary for that project.

A topic may occur twice at different depths: basic object identity is foundational; inspecting CPython object layout is specialist runtime work. Knowing how to use a list is foundational; implementing and analyzing a dynamic array is later DSA. Repetition with a new outcome is deliberate reinforcement, not duplication.

### 1.2 Depth ladder

| Level | What you can demonstrate | Example |
|---|---|---|
| D1 — Understand | Explain the concept and recognize when it applies | Explain why a dictionary is useful for lookup |
| D2 — Apply | Trace and implement a small bounded example | Count synthetic order IDs |
| D3 — Verify and design | Independently change the solution, test edge cases and justify trade-offs | Reject duplicate orders under a specified policy |
| D4 — Specialist investigation | Measure or verify a concrete constraint on a recorded environment; explain limits | Profile a proven bottleneck and compare alternatives |

For C01, aim for D1–D3 on the named small-program outcomes, not D4 runtime expertise. The orientation itself requires D1–D2 classification and planning evidence, not mastery of the future technical modules.

## 2. Entry prerequisites and learning sequence

Reuse the preceding `01-Computer Fundamentals/` discipline: file and folder navigation, a local editor, terminal commands, input/output, CPU and memory intuition, basic data representation, process and OS basics, and elementary arithmetic. Networking and Linux operational depth become relevant to later projects. Do not redo entire hardware or OS courses. If you cannot create a folder, edit a text file, run a command or explain a basic calculation, revisit the relevant upstream lesson before starting a coding lab. Python installation and script execution are taught in M02. Python 3.12 is the illustrative semantic baseline used by the category roadmap, not a mandatory version or a claim about the newest release. Record the supported interpreter and actual version when you begin executable exercises.

```text
Computer Fundamentals + arithmetic
             |
             v
M00 Plan, boundaries, verification expectations
             |
             v
M01 Specify, decompose, model, trace (paper first)
             |
             v
M02 Represent and manipulate values
             |
             v
M03 Branch and repeat correctly
             |
             v
M04 Compose reusable functions
             |
             v
M05 Process collections and reason about growth
             |
             v
C01 mastery evidence -> later Stage 1 engineering -> DSA / domain work
```

Design order and study order differ: the ten repositories are documented under M00, but you implement them only when their prerequisites are satisfied. In M01 revisit executable loop reasoning after M03; in M02 observe iteration before formally studying it in M03. Study callable basics before closures and composition in M04, and simple loops before nested comprehensions in M05. Follow the detailed sequence document for scheduling; do not infer learning order from non-consecutive filename numbers.

## 3. Mandatory C01 topic map

All 70 numbered technical lessons in M01–M05 are included. A professional-foundation label highlights a correctness or engineering emphasis; it does not make other rows less important. Each module's practice, project, review and gate material remains part of its learning workflow. The exact filenames identify the owning lesson; the short identifiers below are for navigation only.


### 3.1 M01 — `01-Computational-Thinking-and-Program-Design/`

**Entry:** M00, basic arithmetic and file literacy. **Exit evidence:** Model a synthetic discount or eligibility rule; produce a contract, state trace and boundary-case table. The module project is `01-trace-and-test-a-small-business-rule-algorithm.md`.

| Owning lesson (subcategory / filename) | Class | Required depth |
|---|---|---|
| `SC01/01-algorithms-programs-and-data.md` | F | Distinguish a procedure, its implementation and the data it consumes. |
| `SC01/02-values-expressions-statements-and-variables.md` | F | Trace an expression, assignment and changing variable binding. |
| `SC01/03-input-process-output.md` | F | Specify inputs, transformation and expected outputs before coding. |
| `SC01/04-sequence-selection-iteration-and-abstraction.md` | F | Trace sequential steps, decisions, repetition and abstraction. |
| `SC02/05-problem-decomposition.md` | F | Split a business rule into small independently checkable tasks. |
| `SC02/07-pseudocode-flowcharts-and-dry-runs.md` | F | Write pseudocode, a simple flowchart and a hand trace. |
| `SC02/08-state-and-state-modelling.md` | F | Represent state and legal changes; trace a transition. |
| `SC03/06-preconditions-postconditions-and-edge-cases.md` | P | Specify valid inputs, required outcomes and boundary cases. |
| `SC03/09-requirements-constraints-and-test-cases-before-coding.md` | P | Write requirements, assumptions and a test table before implementation. |
| `SC03/10-loop-invariants-and-basic-correctness-reasoning.md` | P | Explain what stays true during a loop and why it can terminate; revisit with M03. |
| `SC03/11-debugging-by-tracing-and-checking-assumptions.md` | P | Find the first incorrect step from a trace and correct the assumption. |

### 3.2 M02 — `02-Python-Core-Language-and-Data-Types/`

**Entry:** M01; supported local interpreter. **Exit evidence:** Choose numeric representations and collections, trace aliasing and demonstrate conversion behavior. The module project is `01-interactive-expense-and-temperature-calculator.md`.

| Owning lesson (subcategory / filename) | Class | Required depth |
|---|---|---|
| `SC01/01-python-files-interpreter-repl-and-indentation.md` | F | Run a local script and REPL; recognize meaningful indentation. |
| `SC01/02-comments-naming-keywords-and-reading-syntax-errors.md` | F | Use valid names and comments; locate syntax errors. |
| `SC01/03-variables-basic-types-and-none.md` | F | Choose basic types and distinguish None from an ordinary value. |
| `SC01/04-input-print-and-console-formatting.md` | F | Read text input and display formatted output; know input is text. |
| `SC02/05-integer-float-complex-bool-and-numeric-representations.md` | F | Choose int, float, bool or complex for suitable values; explain representation limits. |
| `SC02/06-operators-and-precedence.md` | F | Predict arithmetic and comparison expressions using precedence. |
| `SC02/07-floating-point-precision-rounding-and-isclose.md` | P | Recognize float approximation; compare with appropriate tolerance and rounding. |
| `SC02/08-decimal-fractions-and-choosing-numeric-types.md` | P | Choose Decimal or Fraction where appropriate; use integer minor units for simple exact money. |
| `SC03/09-strings-indexing-slicing-and-formatting.md` | F | Index, slice and format strings; test empty and boundary cases. |
| `SC03/10-string-methods-split-join-strip-and-search.md` | F | Split, join, trim and search text. |
| `SC04/11-lists-mutation-copying-and-aliasing.md` | P | Trace mutation, aliasing and independent list copies. |
| `SC04/12-list-methods-nested-lists-and-shallow-vs-deep-copy-basics.md` | P | Use list methods and distinguish shallow from deep copies for nested values. |
| `SC04/13-tuples-and-unpacking.md` | F | Pack and unpack tuples; explain fixed container structure. |
| `SC04/14-tuple-methods-starred-unpacking-and-swap.md` | F | Use tuple methods, starred unpacking and swapping. |
| `SC05/15-dictionaries-and-lookups.md` | F | Represent keyed records and retrieve values. |
| `SC05/16-dictionary-methods-iteration-get-update-and-missing-keys.md` | P | Handle missing keys explicitly and iterate dictionary items. |
| `SC05/17-sets-and-unique-values.md` | F | Use sets for uniqueness and membership; do not assume an output order. |
| `SC05/18-set-operations-frozenset-and-membership.md` | F | Perform set operations and distinguish set from frozenset. |
| `SC06/19-type-conversion-and-truthiness.md` | F | Convert values deliberately; predict truthiness and invalid conversion cases. |
| `SC06/20-mutability-and-immutability.md` | P | Distinguish mutability of an object from rebinding its name. |
| `SC06/21-object-identity-is-equality-and-hashability.md` | P | Distinguish identity, equality and hashability; avoid identity for value comparison. |
| `SC06/22-builtins-len-sum-min-max-abs-round-and-type.md` | F | Use common built-ins with suitable input types and empty-input policies. |
| `SC06/23-none-sentinels-and-missing-vs-empty-values.md` | P | Distinguish None, missing, zero and empty values; use an explicit sentinel where needed. |

### 3.3 M03 — `03-Control-Flow-and-Iteration/`

**Entry:** M02; M01 correctness concepts. **Exit evidence:** Trace branches, check zero/one/many loop iterations and classify synthetic transactions. The module project is `01-transaction-classifier-and-summary.md`.

| Owning lesson (subcategory / filename) | Class | Required depth |
|---|---|---|
| `SC01/01-conditionals-guards-and-boolean-logic.md` | F | Implement mutually understandable branches and guards. |
| `SC01/02-short-circuiting-chained-comparisons-and-conditional-expressions.md` | F | Trace short-circuit behavior and comparisons; choose readable conditional expressions. |
| `SC02/03-for-while-loops-and-loop-control.md` | F | Choose for or while; define bounded or terminating behavior. |
| `SC02/04-range-enumerate-zip-and-reversed.md` | F | Use iteration helpers and recognize zip's default truncation behavior. |
| `SC02/05-nested-loops-break-continue-pass-and-loop-else.md` | F | Trace nested loops and control transfers including loop else. |
| `SC02/06-any-all-and-sorted-in-control-flow.md` | F | Apply any/all and sorted with explicit empty-input expectations. |
| `SC03/07-structural-pattern-matching.md` | F | Read and implement simple structural patterns; compare with if/elif. |
| `SC03/08-assignment-expressions-and-walrus-operator.md` | F | Read and use a simple assignment expression only when clearer. |
| `SC04/09-loop-termination-invariants-and-basic-trace-tests.md` | P | State an invariant, demonstrate termination and verify zero/one/many iterations. |

### 3.4 M04 — `04-Functions-Scope-and-Functional-Programming/`

**Entry:** M03; M02 object semantics. **Exit evidence:** Write small rule functions, independently derive test cases, fix a mutable-default or closure defect. The module project is `01-reusable-business-rule-function-library.md`.

| Owning lesson (subcategory / filename) | Class | Required depth |
|---|---|---|
| `SC01/01-functions-parameters-and-return-values.md` | F | Define and call a function; distinguish parameters, arguments and return. |
| `SC01/02-function-arguments-defaults-and-docstrings.md` | F | Use defaults and docstrings to state behavior. |
| `SC01/03-argument-binding-object-sharing-and-mutable-defaults.md` | P | Explain object sharing and avoid accidental shared mutable defaults. |
| `SC01/04-args-kwargs-and-call-site-unpacking.md` | F | Read and apply argument packing/unpacking. |
| `SC01/05-positional-only-keyword-only-and-star-argument-design.md` | P | Design simple positional-only and keyword-only call contracts. |
| `SC02/06-scope-lifetime-and-global-state.md` | P | Trace local binding, lifetime and unwanted global state. |
| `SC02/07-legb-namespaces-and-name-resolution.md` | F | Predict ordinary local/enclosing/global/built-in lookup; recognize limits of mnemonic. |
| `SC02/11-closures-and-captured-variables.md` | F | Trace captured variables in a closure. |
| `SC02/12-nonlocal-and-late-binding-pitfalls.md` | P | Explain nonlocal rebinding and correct a late-binding example. |
| `SC03/08-first-class-functions-and-callables.md` | F | Pass a callable as an argument or return value. |
| `SC03/09-lambda-expressions-and-when-not-to-use-them.md` | F | Use small lambdas where clearer than named functions. |
| `SC03/10-map-filter-reduce-and-sorting-with-key-functions.md` | F | Compare map/filter/reduce and key functions with readable loops. |
| `SC04/13-pure-functions-and-side-effects.md` | P | Separate calculation from observable side effects. |
| `SC04/14-pure-functions-immutability-and-higher-order-functions.md` | P | Choose immutable inputs or non-mutating functions and use higher-order operations. |
| `SC04/15-function-composition-and-small-testable-interfaces.md` | P | Compose small testable functions with explicit interfaces. |
| `SC04/16-assertions-table-driven-examples-and-edge-case-checks.md` | P | Derive table-driven cases; do not use assert as external-input validation. |
| `SC04/17-function-design-review-and-refactoring-checklist.md` | P | Review responsibilities, edge cases and behavior-preserving refactoring. |

### 3.5 M05 — `05-Problem-Solving-Collections-and-Algorithmic-Habits/`

**Entry:** M04; M02 collections; M03 loops. **Exit evidence:** Group and deduplicate orders, justify the chosen data structures and cost assumptions. The module project is `01-group-and-deduplicate-order-records.md`.

| Owning lesson (subcategory / filename) | Class | Required depth |
|---|---|---|
| `SC01/01-search-count-filter-map-and-aggregate.md` | F | Search, count, filter, transform and aggregate a small collection. |
| `SC01/02-grouping-deduplication-and-sorting.md` | F | Group records and deduplicate with an explicit conflict/order policy. |
| `SC02/03-big-o-time-and-space-complexity.md` | P | Estimate growth in time and auxiliary space with stated assumptions. |
| `SC02/04-choosing-lists-dictionaries-sets-stacks-and-queues.md` | P | Choose collections for required operations; recognize stack and queue behavior. |
| `SC02/06-recursion-basics.md` | F | Trace a base case and recursive calls; compare with iterative alternatives. |
| `SC03/05-comprehensions-and-readable-code.md` | F | Write readable comprehensions equivalent to a loop. |
| `SC03/08-sorting-stability-key-functions-and-multiple-keys.md` | P | Sort with stable key-based ordering and explicit tie handling. |
| `SC03/09-nested-comprehensions-and-when-to-prefer-loops.md` | F | Read nested comprehensions; prefer loops if more understandable. |
| `SC03/10-common-collection-bugs-and-readability-review.md` | P | Detect aliasing, dropped records, incorrect keys and misleading compact code. |
| `SC04/07-basic-parsing-and-regular-expressions.md` | P | Parse small bounded text and use basic regex only where appropriate. |

### 3.6 Professional habits that start now

| Practice | Minimum behavior in C01 | Later ownership |
|---|---|---|
| Requirements and correctness | Specify valid inputs, output and boundary behavior; trace independently | M06, M09, M16, M20 |
| Testing | Derive expected values before running code; include a deliberately failing case | M09 and M20 |
| Debugging and review | Reproduce, trace, explain root cause, change minimally, rerun tests | M09 and M23 |
| Readability and architecture | Meaningful names, small functions, separate decisions from input/output; record consequential choices | M08, M16, M23 |
| Security and privacy | Synthetic input only; validate external input at boundaries; never expose secrets or execute unreviewed commands | M06, M17, M18 |
| Reproducibility | Record interpreter, inputs, commands and actual output; version artifacts when tooling is introduced | M08, M18, M22 |
| Independent skill | Attempt first without AI; explain, modify and test generated code yourself | M09, M23 and `14-AI-Assisted Software Engineering & Coding Agent Workflows/` |

The M04 `functions-and-oop-gap-review.md`, `functions-and-oop-gap-practice-review.md` and `roadmap-Functions-and-OOP-Gap-Lessons.md` bridge to M10. They do not replace object-oriented programming. Module README, completion gate, practice questions and project specification files provide the detailed evidence and activities; this map does not supersede them.

## 4. Later Stage 1 competencies and depth boundaries

The table uses the original parent-stage module identifiers. All rows are **deferred from C01**, not automatically optional. Classification denotes their primary depth; prerequisites are practical entry guidance, not a replacement for the full prerequisite document. Read the owning lesson for a formal module gate.

| Owner | Class | Entry and expected capability | Application |
|---|---|---|---|
| `06-Exceptions-Validation-and-Resource-Management` | E | M01–05; handle expected failures, validate and clean up resources | Reject bad records without losing valid data |
| `07-Text-Files-Structured-Data-and-CLI-Programs` | E | M06; read/write structured files and build a local CLI | Expense ledger, log inspector |
| `08-Modules-Packages-Dependencies-and-Code-Quality` | E | M04, M06–07; isolate environments and organize reusable modules | Reproducible project layout |
| `09-Testing-and-Systematic-Debugging` | E | M04, M06–08; automate positive, negative and regression checks | Defect detection |
| `10-Object-Oriented-Programming-and-Data-Modelling` | E | M04, M08–09; model entities and invariants | Inventory service |
| `11-Python-Typing-and-Interface-Contracts` | E | M04, M08–10; express contracts; retain runtime validation | Typed validation library |
| `12-Iterators-Generators-Decorators-and-Context-Managers` | A | M04, M06, M10–11; lazy processing, wrappers and lifecycle control | Streaming log processing |
| `13-Advanced-Python-Data-Model-and-Object-Design` | A | M10–12; reason about object protocols | Reusable library interfaces |
| `14-Standard-Library-Toolkit` | E | M02–08 as applicable; choose established library functions | CLI, dates, data parsing |
| `15-Bytes-Binary-Data-and-Advanced-Text-Processing` | A | M02, M07, M14; encoding and byte/text boundaries | File and protocol ingestion |
| `16-Software-Design-Principles-Patterns-and-Library-API-Design` | E | M04, M08–13 as applicable; choose interfaces and boundaries | Extensible rules and plugins |
| `17-Secure-Python-Coding` | E | M06–09; protect inputs, credentials and dependencies | Safe automation |
| `18-Production-Habits-for-Python-Programs` | E | M08–09, M17; configuration, logs, operational evidence | Local application release |
| `19-Concurrency-Parallelism-and-Asynchronous-Python` | A | M06–09, M11–12, M14, M17–18; bounded tasks and safe failure handling | Concurrent collector |
| `20-Advanced-Testing-and-Test-Architecture` | A | M09, M16–18 as applicable; independent oracles and integration/failure checks | Rules, plugins and application |
| `21-Profiling-Memory-and-Runtime-Performance` | A | M05, M09, M12, M19 as applicable; measure before optimizing | Memory-aware stream processing |
| `22-Packaging-Distribution-and-Publishing` | E | M08–09, M16–18; build and verify a package locally | Validation library; public publishing not needed |
| `23-Code-Reading-Refactoring-and-Code-Review` | E | M04, M08–10, M16; understand and safely change existing code | Maintainable repositories |
| `24-Modern-Python-Language-Features-and-Version-Compatibility` | A | M02–05, M11–13; check semantics against supported versions | Compatible library changes |
| `25-Data-Visualization-and-Notebook-Workflows` | E | M02–05, M07–08; reproducible exploratory workflows | Data analysis and ML preparation |
| `26-Metaprogramming-and-Dynamic-Python` | A; S for extra depth | M10–13, M16; understand dynamic behavior before specialized mechanisms | Dynamic registration if justified |
| `27-CPython-Internals-and-Runtime-Behaviour` | A; S for extra depth | M02 object model, M12–13, M21, M24; separate language guarantees from implementation details | Runtime diagnosis where measured evidence demands it |

### 4.1 Specialist escalation examples

| Ordinary requirement | S-depth trigger | Evidence before escalating |
|---|---|---|
| Store and query local orders | Need to diagnose interpreter allocation or object-layout behavior | Reproduce a measured memory problem; compare simpler approaches; record interpreter/build |
| Execute known task types | A concrete requirement cannot be met by a static registry or ordinary callable interface | Demonstrate the unmet contract; compare explicit registration with dynamic alternatives |
| Process a local file | A measured throughput/memory constraint requires deeper optimization | Baseline and bounded synthetic workload; distinguish allocation measurements from process memory |
| Call a simulated API | Independent requests and explicit deadline/resource requirements justify concurrency | Establish sequential correctness, then learn M19 and verify cancellation and accounting |
| Support multiple Python versions | An explicit compatibility target cannot be met without version-specific work | Record supported versions and test matrix; no claim of compatibility from a single run |

M19 concurrency is mandatory for Project 07, and M12 generators and M21 profiling are required for Project 08. They are not optional merely because they are advanced. Project 09 can use an explicit registry; optional extra M26 depth is not needed solely to call it a plugin system. In-process plugin dispatch is not a security sandbox. M27 internals are not a prerequisite for normal Python application logic; fulfill the owning module's assigned learning outcomes when reached. Do not introduce a paid service, GPU or live external system for the orientation.

## 5. DSA and downstream discipline boundary

The parent tree has two top-level stages: `01-Programming & Computational Thinking/` and `02-Data Structures & Algorithms/`. The DSA overview is named `00-Stage-3-Overview/`; this is a legacy label in the supplied tree, not evidence of a separate third top-level stage. Keep both original names. The dedicated boundary-map file will address numbering in detail.

| DSA owner (category) | Reuse from C01 | Later depth |
|---|---|---|
| C01-Algorithmic Foundations and Problem-Solving | M01 contracts, M05 growth | Formal complexity, interview correctness and toolkit |
| C02-Sequence, Search, Sorting and Range Patterns | M02 collections, M03 loops, M05 sorting | Binary search, prefix sums, sliding windows, selection and range patterns |
| C03-Abstract and Advanced Data Structures | M05 collection choice and recursion | Linked lists, stacks, queues, trees, tries, heaps and range structures |
| C04-Graph Algorithms and Network Optimization | M01 state, M04 functions, M05 recursion | Graph traversals, connectivity, shortest paths and advanced graph work |
| C05-Algorithm Design Paradigms and Optimization | M01 decomposition, M05 growth | Divide and conquer, backtracking, greedy and dynamic programming |
| C06-Specialized Mathematical, Bitwise and String Algorithms | M02 numbers/text, M05 parsing | Bitwise methods, string search, number theory and geometry |
| C07-Applied DSA for Data, Systems and AI Engineering | M05 collections and growth | Streaming sketches, storage indexes, retrieval and scheduling |
| C08-Interview Preparation, Practice and Integrated Capstones | All foundation modules | Constraint-driven selection, timed practice, interviews and capstones |

Domain engineering uses the same core skills without re-teaching them. Examples of later ownership: `03-Data Engineering & Architecture/` teaches SQL, pipelines and data contracts; `04-DevOps/` teaches delivery and operational automation; `05-Machine Learning Foundation/` teaches mathematical foundations and ML workflows; `06-Machine Learning Specialization/` teaches specialized ML systems and applied AI; `07-Backend & Distributed Systems/` teaches service and distributed-system design. Full-stack, cloud, solution engineering and agent workflows add their own domain requirements. None of these is a prerequisite to learn basic Python; C01 alone does not establish readiness to deploy an ML model or autonomous agent.

## 6. Stage-level project activation map

Project numbers below identify the exact same-number repository and companion specification under `00-Stage-1-Overview/Projects/`. M-numbers refer to Stage 1 modules, not DSA modules. The listed prerequisites follow the category roadmap; activate their transitive prerequisites as needed. Early C01-only practice uses synthetic examples on paper or in memory, not a claim that the repository is implemented.

| Project | Prerequisites for full build | C01 contribution / later depth and acceptance example |
|---|---|---|
| `01-personal-expense-ledger-cli` | M01–09; revisit M17–18 | Exact numeric totals and validation; later CLI/persistence and restart test. 125 + 250 minor units = 375. |
| `02-log-investigation-and-reliability-cli` | M01–09, M14, M17–18 | Text parsing, filtering, counting; later safe file ingestion, reporting and malformed records. Two ERROR rows counted as 2. |
| `03-data-quality-and-transformation-pipeline` | M01–09, M14, M17–18 | Grouping and explicit validation rules; later CSV/config/data contract and repeatable runs. Five rows with two invalid yield three accepted and two rejected. |
| `04-rule-based-risk-review-engine` | M01–11, M16–18, M20 | State, guards and pure decision functions; later typed interfaces and independent golden outcomes. Threshold equality follows the written policy. Synthetic review only. |
| `05-inventory-management-system` | M01–11, M16–18, M20 | State invariants and functions; later OOP, repository and tests. Stock 5 minus sale 2 becomes 3; reject sale 4 from stock 3. |
| `06-reusable-python-validation-library` | M01–13, M16–17, M20, M22–23; CI from M18 | Function contracts and error cases; later decorators, package build, clean import and CI. |
| `07-concurrent-api-data-collector` | M01–09, M11–12, M14, M17–21 | Sequential task logic and accounting; later bounded concurrent work, retry budgets and cancellation. Use a simulated API, no credentials. |
| `08-streaming-log-processing-toolkit` | M01–09, M12, M14–15, M17–18, M20–21 | Parsing and aggregation; later generator pipeline, cardinality limits and profiling. Streaming and baseline totals agree. |
| `09-plugin-based-task-execution-engine` | M01–13, M16–18, M20, M22–23; M26 extra depth only if justified | Function dispatch and contracts; later registry, interfaces and failure handling. Unknown plugin rejected. |
| `10-production-python-application` | All applicable core Stage 1 modules; stage gate after C02–C07; S-depth as justified | Integrate previously demonstrated skills; verify clean setup, recovery, tests, resource use and release evidence. Educational application, not certified production software. |

Do not substitute the five module projects for the ten stage-level projects. Treat the full repository specifications, acceptance criteria and stage-completion gates as the detailed authority when available. Use the above outcomes as planning examples rather than evidence that a test has run.

## 7. Worked classification case: an expense ledger

A learner wants to calculate the total of synthetic expenses and later preserve them across restarts. Start with integer minor units (e.g., paise) to avoid introducing floating-point money calculations into the simple example. Assume the list already contains validated positive integers. Invalid external input, persistence and interface design are separate requirements.

| Requirement | Class / owner | Why |
|---|---|---|
| Calculate a total | F / M02, M03, M05 | A small collection and an accumulator are sufficient |
| Define accepted inputs and hand-calculated examples | P / M01, M04 | The behavior must be verifiable independent of the code |
| Write a function for the calculation | F / M04 | Separates reusable calculation from input/output |
| Reject malformed external records and reload after restart | E / M06–09 | Requires validation, storage, exceptions and integration tests |
| Inspect CPython bytecode | S extra depth / M27 | No stated requirement justifies it for this calculation |

**Paper dry run:** with `[125, 250]`, start total at 0, add 125 to get 125, then add 250 to get 375. With an empty list, the specified total is 0. The invariant is that the running total equals the sum of already processed entries.

After M04, type the following in a disposable local script. Before that, read it as an illustration, not an assessment of skills you have not yet learned.

```python
def total_minor_units(amounts):
    total = 0
    for amount in amounts:
        total += amount
    return total

print(total_minor_units([125, 250]))
print(total_minor_units([]))
print(total_minor_units([99]))
```

Expected output (not a record of your execution):

```text
375
0
99
```

The function assumes validated input; it is intentionally not the complete ledger. In particular, it does not reject a negative amount or distinguish Boolean values from integer values. Do not use this as external-input validation. Later, implement that contract in the owning validation lesson and add rejection tests before connecting storage. This loop processes each item once; assuming constant-cost addition for the small bounded integers in the example, time grows linearly with item count and the accumulator uses a constant number of additional variables. Arbitrary-size integers and actual memory consumption require a more detailed cost model.

**Guided verification after M04:** manually calculate all three cases, save and run the script using your installed interpreter command, record the exact command and output. Change `total = 0` to `total = 1` in a disposable copy: the empty case should now produce 1 rather than 0. Explain why this violates the contract. Restore the original and rerun all cases. Do not modify the expected outputs to make a defect pass.

## 8. Your classification exercise and evidence record

### 8.1 Complete now, on paper, without AI

Imagine an order-processing program that must count unique order IDs, reject malformed input, and later read a CSV file. The team also suggests inspecting CPython bytecode and running many network calls in parallel.

1. Classify each requirement using F, P, E, A or S; give the owning module and the depth actually needed.
2. Draw a dependency sequence from C01 to the minimum modules needed for file-based implementation.
3. State expected outcomes for IDs `[A, B, A]`, an empty collection and a malformed row. For the malformed row, first specify whether to reject the whole batch or report the row and continue. Either policy is acceptable for this exercise if explicit and consistent.
4. Identify one proposed specialist extension that is unnecessary for the stated requirement. Write the evidence that would make it necessary.
5. Describe what you can verify now and what must remain pending. Do not mark later coding skills complete based on this exercise.

**Self-check after attempting:** unique count 2 and 0 for the first two inputs. M02/M05 own set-based collection work; M01/M04 own contracts and independent cases; M06–09 own validation, CSV/CLI, packaging basics and systematic testing. Parallel network calls are A-depth in M19 and not justified for this local CSV task. Extra bytecode investigation is S-depth in M27, not a prerequisite. The malformed-row outcome depends on the chosen explicit policy.

### 8.2 Fill one record per topic or requirement

Use a local note or the stage progress tracker when it is available. The following rows are examples of planning records, not learner results. Replace placeholder evidence references with actual paths/links only when evidence exists.

| Topic ID | Classification and required depth | Reason / prerequisite | Evidence location | Status / next action |
|---|---|---|---|---|
| M02-17 | F, D2–D3 | Deduplicate IDs after M02 collection basics | Pending: attach manual trace and actual script output | Not attempted |
| M06 validation | E, D3 | Malformed external record; after C01 | Pending: attach rejection test results | Deferred, prerequisite pending |
| M27 extra bytecode | S, D4 if needed | No measured runtime constraint | Pending: attach issue/profile only if justified | Deferred, no trigger |

Record additionally: date, requirement or project ID, expected result, actual result, interpreter/tool version (if relevant), manual/AI-assisted status, defect or unresolved item, remediation owner/lesson and verification link. A design file being complete does not mean your knowledge is verified. A planned evidence link is not proof.

Use statuses consistently: **not attempted**, **learning**, **awaiting evidence**, **verified**, **needs remediation**, or **deferred/blocked**. Mark verified only after demonstrating the required behavior and explaining it independently. A deferred specialist extension is not a failed foundation, but a required prerequisite that has not been met blocks its dependent project. If a classification changes, record the new acceptance requirement and rationale before starting the additional work.

## 9. Review and orientation exit

Before moving through the rest of the overview, confirm:

- [ ] I can distinguish F, P, E, A and S and explain why advanced does not mean optional.
- [ ] I can name the five mandatory technical modules, describe their learning progression and distinguish C01 exit from the entire Stage 1 exit.
- [ ] I independently completed the classification exercise and can justify each decision.
- [ ] I recorded one concrete topic example, its reason, owner, planned evidence and current status.
- [ ] I identified one failure or unresolved item and recorded the next action; if a coding prerequisite is pending, I did not claim that a run occurred.
- [ ] I can explain why full stage-level projects wait for their prerequisites.
- [ ] I can distinguish a Python language behavior from CPython-specific runtime investigation and know where to revisit it.
- [ ] I understand that no AI-generated answer, test count or completed document substitutes for demonstrated skill.

If you cannot explain a classification, reread the relevant row, compare a simple and an advanced scenario and retry with a new requirement without AI. If an earlier prerequisite is missing, revisit its owning lesson. Repeat the worked coding check after M04 and the collection exercise after M05. The full C01 and stage gates remain separate; this checklist does not waive either.

## 10. Navigation and ownership

The next file is [learning-plan.md](learning-plan.md). Use [prerequisite-and-learning-sequence.md](prerequisite-and-learning-sequence.md) for ordering, [progress-tracker.md](progress-tracker.md) for evidence status, and [stage-2-and-stage-3-boundary-map.md](stage-2-and-stage-3-boundary-map.md) for detailed boundaries. Engineering rules, project acceptance, version registration and stage completion are owned by the four documents in the sibling `SC02-Engineering-Verification-Sources-and-Completion/`. These internal links refer to planned curriculum paths; they become usable as the files are created. Do not assume an unavailable policy has been approved.
