# Stage 1 Learning Plan

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C01-Programming and Computational Thinking Foundations/`  
**Module:** `00-Stage-1-Overview/`  
**Subcategory:** `SC01-Learning-Planning-Prerequisites-and-Progress/`

## 1. Purpose and intended outcome

This is your operating plan for learning programming from the beginning and progressing to independently engineered Python applications. It covers the immediate C01 foundation, the remainder of Stage 1, and the ten stage-level projects stored under this overview. It is not an instruction to implement all ten repositories before learning Python.

At C01 exit, you should be able to specify, trace, implement, test, debug and explain small programs using Python's core objects, branches, loops and functions. At Stage 1 exit, you should additionally demonstrate maintainable modules, validated interfaces, reliable input/output, testing, packaging, security, production-oriented habits and the applicable advanced engineering competencies. Production-oriented educational work is not evidence of a live enterprise deployment.

You will use four different kinds of activity:

| Activity | What it demonstrates | What it does not demonstrate |
|---|---|---|
| Theory and tracing | Understanding of a concept and predicted behavior | Independent implementation |
| Guided coding | Ability to follow and explain an example | Ability to solve a new problem unaided |
| Independent coding and debugging | Transfer of knowledge to an unfamiliar requirement | Full system integration or deployment |
| Project and assessment | Integrated skills against explicit acceptance criteria | Universal mastery or professional certification |

Use the classifications in [core-vs-specialist-topic-map.md](core-vs-specialist-topic-map.md): F and P are mandatory C01 foundations; E and A belong to subsequent professional and advanced work; S is additional requirement-driven specialist depth; R means revisit. None of these labels permits silently removing a named curriculum lesson. Target D1 (understand), D2 (apply) and D3 (independently verify/design) in C01. D4 specialist investigations are introduced only when justified later.

**Two sequences must remain separate.** The curriculum author generates files in original tree order. You study in prerequisite order. A generated or reviewed file, a downloaded repository, and a passing reference implementation are not evidence that you personally completed a learning activity. Where a required lesson, policy, or project contract is unavailable, keep the affected learning gate blocked rather than inventing approval.

## 2. Entry diagnostic and safe learning environment

Begin with a short diagnostic in a personal, disposable workspace. Reuse the preceding `01-Computer Fundamentals/` discipline rather than repeating its entire curriculum.

| Check | Independent task | If you cannot complete it |
|---|---|---|
| Files and folders | Create a practice directory and a plain-text file, locate and reopen it | Revisit filesystem, path and editor lessons |
| Terminal | Identify your current directory, list its contents and navigate to the practice folder using the commands for your shell | Revisit terminal and Linux/OS fundamentals |
| Data representation | Explain the difference between a number, text representing a number and bytes stored in a file | Revisit number systems and digital representation |
| Computation | Given quantities 3 and 4 and unit price 5, calculate the total 35; explain inputs and output | Revisit basic arithmetic and input–process–output |
| Logic | Explain whether a rule with a minimum of 10 accepts 9, 10 and 11 when the minimum is inclusive | Revisit Boolean logic and comparisons |
| Runtime awareness | Explain the difference between a source file, a running process, RAM and persistent storage in ordinary language | Revisit computer systems and process/memory lessons |
| Safe operation | Identify a synthetic practice dataset and explain why credentials and customer records should not be included | Review safe lab practices before executing anything |

Record the actual result of each check, not a guessed score. A failure in a required prerequisite calls for focused remediation and a fresh variation. Networking, permissions and deeper resource monitoring are revisited before projects that need them; do not block paper-based M01 on advanced server administration.

### 2.1 Environment progression

- M00–M01: text editor, paper or local notes, and basic terminal literacy. No programming skill or installation success is assumed yet.
- M02–M05: a supported Python interpreter, REPL (interactive read–evaluate–print loop), plain `.py` scripts and local editor. Learn setup in M02; Python 3.12 is the roadmap's illustrative semantic baseline, not a mandatory interpreter or a claim about the latest version. Record actual implementation, version, OS and shell. Verify compatibility of each relevant exercise.
- M06–M09: isolated temporary files, local version control, virtual environments, explicit dependencies and automated tests when introduced. Use the interpreter associated with the selected environment. Follow the owning lessons instead of installing arbitrary packages from an assistant's suggestion.
- Later modules: build tooling, type checking, CI (continuous integration), profiling and concurrency only when the task requires them. Prefer local simulation to live services and record limits before execution.

Use synthetic data, nonprivileged accounts and bounded local workloads. Do not use production databases, real financial or customer records, credentials, paid APIs, cloud GPUs or public endpoints for foundational exercises. Never run unknown shell commands or untrusted plugin code. Do not disable security protections to make an exercise pass. A virtual environment isolates dependencies, not permissions or untrusted code. A failed task should not trigger uncontrolled retries or automatic external actions. Keep any generated files within your authorized practice area, and clean up only the files you created.

## 3. The learning method: one repeatable cycle per lesson

Follow this loop in every applicable lesson. Start with small examples and progressively remove guidance.

```text
Read and identify the requirement
              ↓
Predict the result and trace the state
              ↓
Run the guided example (when prerequisites allow)
              ↓
Explain why the result occurs
              ↓
Solve a different problem without the solution
              ↓
Test normal, boundary and failure behavior
              ↓
Debug, review and record evidence
              ↓
Verify mastery or remediate and retry
```

| Step | What to do | Evidence to retain |
|---|---|---|
| 1. Understand | Read the objective and define unfamiliar terms. State what the concept does, why it matters and when not to use it. | Short explanation in your own words |
| 2. Specify | Write inputs, outputs, assumptions, constraints and expected results before implementation. | A small problem contract |
| 3. Predict | Trace an example manually; identify changing values and decision points. | Expected output or trace table |
| 4. Apply with guidance | Type the example yourself, run it, compare with the prediction and explain differences. For M01 work on paper. | Actual output and explanation |
| 5. Transfer independently | Close the reference solution and solve a new variation. Use only resources permitted by the assessment. | Your own implementation or pseudocode |
| 6. Verify | Check a representative normal case, relevant boundary and empty cases, invalid input and failure scenarios. Keep expected results independent of implementation. | Case table and actual results |
| 7. Debug and improve | Reproduce a defect, isolate the cause, fix the smallest relevant change, rerun the failing case and regression cases. | Failure, fix and rerun record |
| 8. Review | Explain a trade-off; identify remaining gaps, schedule a revisit and update status. | Evidence links and next action |

Do not force every edge-case type onto an exercise where it has no meaning. For example, a fixed arithmetic expression has no empty collection input; explain why a case is not applicable. Before M06 and M09, use manual case tables and simple checks appropriate to your present knowledge; later convert relevant checks into automated tests. Before M04, do not require a function-based design that has not been taught.

### 3.1 Suggested 120-minute session

| Activity | Minutes |
|---|---:|
| Recall yesterday's concepts without notes | 10 |
| New theory and one worked trace | 25 |
| Guided implementation or paper exercise | 25 |
| Independent variation | 35 |
| Testing, debugging and review | 20 |
| Update plan and evidence | 5 |
| **Total** | **120** |

Adjust the split for a difficult topic or a short study window. On assessment days, replace the guided segment with independent work. If only 30 minutes are available, spend 5 recalling, 10 understanding, 10 applying one small task, and 5 recording the result; continue the same lesson at the next session. Do not abandon the independent step merely to finish a filename faster.

### 3.2 Revision cadence

Use retrieval practice (recalling knowledge without looking at the answer) and spaced revision (returning to it after time has passed).

| Checkpoint | Suggested action |
|---|---|
| End of session | Explain the idea and record one mistake or unresolved question |
| Next study day | Reproduce a short trace or solution from memory |
| About 3 days later | Solve a changed input, requirement or failure case |
| About 7 days later | Mix the topic with previously learned skills |
| At module exit | Attempt practice questions, a project variation and a defect diagnosis independently |
| About 14–28 days later | Revisit weak skills during a later project or cumulative exercise |

These intervals are adjustable planning defaults, not scientific guarantees or hard deadlines. A missed revision goes into the next available review slot; it does not become an automatic pass. Increase revisit frequency for recurring mistakes and reduce routine review for skills that repeatedly transfer to new tasks. Keep at least one weekly checkpoint for mixed recall and remediation.

## 4. C01 workload and study calendar

The following estimates include local module learning, exercises, module projects and reviews as a planning envelope. They exclude the ten full stage-level repositories and subsequent Stage 1 modules. A complete beginner may need additional time for prerequisite repair or assessments.

| Module | Numbered technical lessons | Suggested hours | Required outcome |
|---|---:|---:|---|
| M00 — Stage 1 Overview | 0 | 3–5 | Plan, scope and evidence workflow understood |
| M01 — Computational Thinking and Program Design | 11 | 10–16 | Specify and trace small algorithms |
| M02 — Python Core Language and Data Types | 23 | 25–40 | Manipulate values and objects correctly |
| M03 — Control Flow and Iteration | 9 | 12–18 | Design correct branches and terminating loops |
| M04 — Functions, Scope and Functional Programming | 17 | 20–32 | Build reusable, testable functions |
| M05 — Problem-Solving, Collections and Algorithmic Habits | 10 | 18–28 | Solve collection problems with justified choices |
| **Total C01** | **70** | **88–139** | Independent foundational programming |

The hour ranges are not completion gates. If a module takes longer, update the schedule rather than compressing necessary practice. A module can be revisited in parallel with its dependent work only when the remaining gap is not a blocking prerequisite.

| Available focused study time | Approximate C01 calendar envelope (rounded up) |
|---|---|
| 5 hours/week | 18–28 weeks |
| 10 hours/week | 9–14 weeks |
| 15 hours/week | 6–10 weeks |
| 20 hours/week | 5–7 weeks |

### 4.1 Example schedule at 10 hours per week

Assume five two-hour sessions per week, with review inside these hours. This is a sample 12-week, 120-hour plan, not a personal commitment or required completion date.

| Week | Focus | Hours | Checkpoint |
|---|---|---:|---|
| 1 | M00 (4 h), M01 start (6 h) | 10 | Diagnostic and study record; paper traces |
| 2 | M01 finish (8 h), M02 start (2 h) | 10 | M01 independent algorithm; environment readiness |
| 3 | M02 syntax, numeric and string foundations | 10 | Predict expressions and explain numeric choices |
| 4 | M02 collections and reference behavior | 10 | Collection and aliasing variations |
| 5 | M02 conversion and object semantics (10 h) | 10 | Conversion, identity, missing-value cases |
| 6 | M02 finish (2 h), M03 start (8 h) | 10 | Calculator review; conditional and loop traces |
| 7 | M03 finish (8 h), M04 start (2 h) | 10 | Loop termination and classifier project |
| 8 | M04 parameters, binding and scope | 10 | Independent call-contract exercise |
| 9 | M04 closures, callables and composition | 10 | Detect shared mutable state and explain binding |
| 10 | M04 finish (6 h), M05 start (4 h) | 10 | Rule-library assessment; collection processing |
| 11 | M05 structures, recursion, comprehensions and sorting | 10 | Cost reasoning and readability review |
| 12 | M05 finish (10 h) | 10 | Parsing, integrated collection project and C01 exit review |

Allocation check: M00 4 h; M01 14 h; M02 34 h; M03 16 h; M04 28 h; M05 24 h. Sum = 120 h. Move the next module's start if the preceding gate has not passed. No extra hours for later modules or full repositories are included. This calendar describes study focus; section 5 governs exact lesson sequence.

## 5. C01 module progression: what to study, practice and demonstrate

Lesson identifiers are local to their module. For example, M02-07 is the floating-point lesson, not Module 07. The order below follows the original subcategory grouping, not simple sorting by lesson number. Read the relevant module roadmap and README when available. Use its practice questions, module project and completion gate at the end. Record a reference to the exact lesson filename from the topic map in your evidence.

### 5.1 M00 — `00-Stage-1-Overview/`

**Entry:** computer literacy and basic arithmetic. **Method:** orientation, planning and evidence design, not full Python implementation.

Read the five SC01 planning documents in their scheduled order; then the four SC02 engineering documents. Preview the ten project briefs and their responsibilities, not the full solutions. Read the overview README when available. Record learning time, an unresolved prerequisite, a current project admission status and the evidence needed to progress. Before coding, review the relevant safety and verification rules. Revisit the overview before every major module or project gate.

**Checkpoint:** explain the difference between design completion and mastery, map the five foundational technical modules, identify a blocked full repository and specify how its prerequisites will be demonstrated. No full repository or executable programming assessment is needed for orientation exit.

### 5.2 M01 — `01-Computational-Thinking-and-Program-Design/`

**Entry:** M00 and basic logic. **Goal:** reason about a problem before writing Python.

| Ordered lesson group | Theory | Guided practice → independent variation |
|---|---|---|
| SC01: 01, 02, 03, 04 | Algorithm, data, expressions, input–process–output, sequence/selection/iteration | Trace an order total → design a new calculation with a guard |
| SC02: 05, 07, 08 | Decomposition, pseudocode, flowcharts, dry runs and state | Draw a stock adjustment state table → model a different state transition |
| SC03: 06, 09, 10, 11 | Preconditions, postconditions, edge cases, requirements, invariants and debugging | Trace a threshold rule → independently specify a changed rule and diagnose a bad trace |

Keep examples paper-first. A loop invariant is a condition intended to remain true at a defined point in successive iterations. Introduce its reasoning here and revisit executable loops after M03. Do not require formal proofs or Python syntax mastery yet.

**Module project:** `01-trace-and-test-a-small-business-rule-algorithm.md`. Deliver requirements, pseudocode or flowchart, state trace, independent cases and a documented correction. Demonstrate the ability to explain the rule and boundary without looking at a solution. If you cannot, return to decomposition and correctness lessons before advancing.

### 5.3 M02 — `02-Python-Core-Language-and-Data-Types/`

**Entry:** M01 and a working local interpreter (setup is part of this module). **Goal:** represent data correctly and predict the behavior of small Python expressions and scripts.

| Ordered lesson group | Theory | Guided practice → independent variation |
|---|---|---|
| SC01: 01–04 | Interpreter, indentation, names, basic types, console I/O | Run and explain a small script → modify inputs and formatting independently |
| SC02: 05–08 | Numeric representations, operators, precision and numeric-type choice | Compare calculation results → choose a representation for a new money or measurement task |
| SC03: 09–10 | Strings, indexing, slicing, formatting and methods | Clean a synthetic label → parse a different simple string |
| SC04: 11–14 | Lists, aliasing, copying, nested objects and tuples | Trace shared references → repair an unexpected mutation |
| SC05: 15–18 | Dictionaries, sets, uniqueness, membership and missing keys | Map item IDs to values → reconcile duplicate IDs under a stated rule |
| SC06: 19–23 | Conversion, truthiness, mutability, identity, equality, built-ins and sentinels | Compare empty and missing data → diagnose a mistaken default or identity check |

Observe any necessary iteration examples but defer full loop mastery to M03. Do not confuse Python's object behavior with a specific memory address or CPython layout. Explain why money requires an intentional numeric representation; do not assume rounding a binary float makes every calculation exact.

**Module project:** `01-interactive-expense-and-temperature-calculator.md`. Implement the scoped calculations with appropriate numeric and text handling, demonstrate expected outputs and document unsupported inputs. Use controlled inputs at this point; robust exception handling is revisited in M06. Check conversion and numeric boundary cases independently. Do not require OOP or full CLI argument parsing now.

### 5.4 M03 — `03-Control-Flow-and-Iteration/`

**Entry:** M02 object and expression semantics. **Goal:** implement branching and iteration with correct conditions and termination.

| Ordered lesson group | Theory | Guided practice → independent variation |
|---|---|---|
| SC01: 01–02 | Guards, Boolean expressions, short-circuiting and comparisons | Trace a threshold rule → change inclusive/exclusive boundaries |
| SC02: 03–06 | `for`, `while`, iteration tools, loop control and collection predicates | Count events → aggregate a different bounded list and handle empty input |
| SC03: 07–08 | Pattern matching and assignment expressions | Compare alternative readable forms → select an appropriate form for a new case |
| SC04: 09 | Termination, invariants and trace tests | Trace a bounded counter → diagnose a non-progressing loop on paper |

Revisit M01 invariant reasoning and M02 truthiness. Prefer clarity to using syntax merely because it is advanced. Do not execute an uncontrolled infinite-loop exercise; reason about the failure first and use bounded inputs.

**Module project:** `01-transaction-classifier-and-summary.md`. Classify synthetic records and produce counts or totals with an explicit threshold and invalid-record policy appropriate to the lesson. Independently trace boundary and empty cases, account for every record, and explain termination. A rule-based classifier here is not a trained ML model.

### 5.5 M04 — `04-Functions-Scope-and-Functional-Programming/`

**Entry:** M03. **Goal:** decompose programs into small, reusable and verifiable interfaces.

| Ordered lesson group | Theory | Guided practice → independent variation |
|---|---|---|
| SC01: 01–05 | Definitions, return values, arguments, binding, defaults and unpacking | Write a calculation function → design an interface for a different rule and test invalid calls |
| SC02: 06, 07, 11, 12 | Scope, namespaces, closures, captured variables and binding pitfalls | Trace a closure → correct a late-binding or global-state defect |
| SC03: 08–10 | First-class functions, callables, lambda and functional operations | Transform and sort records → choose a readable callable-based or loop-based solution |
| SC04: 13–17 | Pure functions, side effects, composition, assertions, table-driven checks and refactoring | Separate calculation from I/O → implement and verify a new small rule library |

Use basic callable concepts as necessary before closure examples and deepen first-class functions in SC03. Distinguish tests from validation of external inputs; assertions are not a security boundary. Complete `functions-and-oop-gap-review.md` and `functions-and-oop-gap-practice-review.md` at the appropriate review checkpoint; use `roadmap-Functions-and-OOP-Gap-Lessons.md` for navigation. These files prepare for M10 rather than replacing object-oriented programming.

**Module project:** `01-reusable-business-rule-function-library.md`. Implement small contracts, deliberate side-effect boundaries, table-driven checks and a refactoring review. Demonstrate one new function and one defect correction without AI. A reusable group of functions is enough here; distribution and package publishing belong later.

### 5.6 M05 — `05-Problem-Solving-Collections-and-Algorithmic-Habits/`

**Entry:** M02–M04. **Goal:** choose suitable collections and algorithms for small, specified problems, explain resource costs qualitatively and verify correctness.

| Ordered lesson group | Theory | Guided practice → independent variation |
|---|---|---|
| SC01: 01–02 | Search, count, filter, map, aggregate, group and deduplicate | Summarize records → implement an independent grouping and conflict policy |
| SC02: 03, 04, 06 | Basic time/space growth, structure selection and recursion | Compare repeated scanning with indexed lookup conceptually → explain a different data choice and trace a bounded recursion |
| SC03: 05, 08, 09, 10 | Comprehensions, stable sorting, readability and collection bugs | Rewrite a simple loop → choose a readable version of a nested transformation and test ordering |
| SC04: 07 | Basic parsing and regular expressions | Parse a bounded synthetic format → specify handling of a malformed record |

Use simple loops before nested comprehensions; introduce recursion only after function calls are understood. Distinguish estimated algorithm growth from measured runtime. Do not generalize average-case lookup costs into universal guarantees. Avoid unbounded inputs, recursion or arbitrary patterns. Formal complexity analysis, advanced algorithms and interview patterns are owned by the later DSA stage.

**Module project:** `01-group-and-deduplicate-order-records.md`. Define record format, grouping key, duplicate conflict policy, stable output ordering and invalid-record handling. Verify conservation of accepted/rejected/duplicate records according to the defined policy. Compare two reasonable approaches, test a new variation and explain resource trade-offs. Then perform the C01 exit review.

## 6. Continue through the remainder of Stage 1

C01 exit is an intermediate gate, not the end of Python programming. There are 22 subsequent Stage 1 modules. The following is a dependency-aware suggested study sequence consistent with the topic map. It does not change the original category or file structure. The detailed prerequisite guide will own the complete dependency graph; recheck each module's actual prerequisites before starting it. Where the guide or lesson is not yet available, the proposed order is a planning assumption, not an approved exemption.

| Recommended learning wave | Original category / module identifiers | Goal and evidence |
|---|---|---|
| A — reliable scripts | C02 M06 `Exceptions-Validation-and-Resource-Management`, M07 `Text-Files-Structured-Data-and-CLI-Programs` | Handle invalid data and resource failures; reproduce local file/CLI behavior |
| B — maintainable code and tests | C04 M08 `Modules-Packages-Dependencies-and-Code-Quality`; C05 M09 `Testing-and-Systematic-Debugging` | Separate modules, record environment, run meaningful tests and diagnose regressions; admit P01 initial build |
| C — interfaces and object models | C03 M10 `Object-Oriented-Programming-and-Data-Modelling`, M11 `Python-Typing-and-Interface-Contracts`, M12 `Iterators-Generators-Decorators-and-Context-Managers`, M13 `Advanced-Python-Data-Model-and-Object-Design` | Model state and contracts, explain iteration and resource ownership; test independent extensions |
| D — practical toolkit | C02 M14 `Standard-Library-Toolkit`, M15 `Bytes-Binary-Data-and-Advanced-Text-Processing` | Use appropriate standard-library tools, text encoding and binary boundaries; revisit parsers |
| E — design and safe operation | C04 M16 `Software-Design-Principles-Patterns-and-Library-API-Design`; C05 M17 `Secure-Python-Coding`, M18 `Production-Habits-for-Python-Programs` | Design small interfaces, reject unsafe input, record configuration, failures and recovery; harden P01 and admit P02/P03 when ready |
| F — concurrency and verification | C06 M19 `Concurrency-Parallelism-and-Asynchronous-Python`; C05 M20 `Advanced-Testing-and-Test-Architecture`; C06 M21 `Profiling-Memory-and-Runtime-Performance` | Bound work, measure matched workloads, isolate tests and verify failure behavior; admit P04/P05 after M20, P07/P08 after applicable prerequisites |
| G — packaging and review | C04 M22 `Packaging-Distribution-and-Publishing`, M23 `Code-Reading-Refactoring-and-Code-Review` | Reproduce clean installation, review changes and defend interfaces; admit P06/P09 |
| H — advanced language and application workflow | C07 M24 `Modern-Python-Language-Features-and-Version-Compatibility`; C02 M25 `Data-Visualization-and-Notebook-Workflows`; C07 M26 `Metaprogramming-and-Dynamic-Python`, M27 `CPython-Internals-and-Runtime-Behaviour` | Demonstrate owning module outcomes, version-aware behavior and selected requirement-driven depth; integrate P10 once all applicable core gates pass |

M14 may be studied earlier when prerequisite topics permit; introduce relevant M17 safety practices before handling any external inputs and M18 production habits before CI or operational work. P01's initial local build does not waive later hardening. M20 can be taken before M19 if its prerequisites are met and the work is synchronous. Do not force specialist depth simply to complete a project. No named mandatory learning outcome is waived by this suggested ordering.

### 6.1 Planning work beyond C01

The roadmap provides C01 time ranges but not an authoritative total for all subsequent Stage 1 modules and project builds. Avoid promising a graduation date from the C01 estimate. For each later module, estimate theory, guided and independent practice, review, and repair separately; for each project, estimate specification, implementation, failure testing, documentation and independent defense. Do not count the same project or exercise hours twice if it is also a module activity. Track actual hours for one week and re-estimate remaining work from observed pace.

Suggested allocation after C01: during an active build week, devote roughly 40% of study time to prerequisite lessons and revision, 40% to implementation, and 20% to testing, debugging and documentation. During a gate week, reduce new implementation and prioritize independent assessment. These percentages are planning defaults, not mastery weights. Keep one active full repository at a time unless a specific integration requires another; carry later projects as blocked or planned until their entry conditions pass.

## 7. Ten stage-level projects: admission and build milestones

The ten repositories and companion `.md` specifications are under `00-Stage-1-Overview/Projects/`. Their placement is organizational, not a learning prerequisite. In M00 read only the briefs for planning. In C01 attempt small synthetic exercises that prepare you for these projects, not full implementations with untaught infrastructure.

The following table preserves the prerequisite sets given in the category roadmap. M numbers refer to Stage 1, not DSA. A range includes every module in that range; transitive prerequisites also apply. P01 revisits M17 and M18 for hardening; P06 explicitly includes CI concepts from M18. The order in which projects become eligible need not be their repository-number order. The project-specific acceptance contract controls the actual build; if it is not available or its prerequisites are unresolved, do not claim acceptance.

| Repository | Admission prerequisites | Build milestones and example acceptance evidence |
|---|---|---|
| `01-personal-expense-ledger-cli` | M01–09; revisit M17–18 for hardening | Specify amount representation and ledger contract → validation and totals → file persistence and CLI → restart and malformed-record tests. Two expenses of 125 and 250 minor units total 375; rejected input does not corrupt existing data. |
| `02-log-investigation-and-reliability-cli` | M01–09, M14, M17–18; M05 regex basics | Specify log format → parser/filter/report → safe local CLI → malformed lines and redaction tests. Compare counts to a manually derived fixture. |
| `03-data-quality-and-transformation-pipeline` | M01–09, M14, M17–18; later revisit orchestration in Data Engineering | Define CSV contract/configuration → validate and transform → separate accepted/rejected records → test reruns, malformed input and reconciliation. Keep synthetic fixtures and report counts. |
| `04-rule-based-risk-review-engine` | M01–11, M16–18, M20; M04 pure rules and M05 grouping | Define decision precedence → implement deterministic rules and models → explain decisions → independently derive golden cases and test threshold equality/conflicts. Use synthetic review only, not real risk decisions. |
| `05-inventory-management-system` | M01–11, M16–18, M20; M10 OOP essential | Define legal state transitions → model/service/repository separation → CLI → test rejected operations, persistence and integration. Stock 5 minus 2 becomes 3; reject sale of 4 from stock 3. |
| `06-reusable-python-validation-library` | M01–13, M16–17, M20, M22–23; CI concepts from M18 | Define callable/error contracts → implement validators and relevant decorators → package and clean-install → verify tests and CI. No public package publication necessary. |
| `07-concurrent-api-data-collector` | M01–09, M11–12, M14, M17–21; M19 mandatory | Simulate endpoint → sequential baseline → bounded concurrency and suitable process comparison → timeouts, bounded retries, cancellation and accounting. Compare matched workloads and verify cleanup. No real credentials. |
| `08-streaming-log-processing-toolkit` | M01–09, M12, M14–15, M17–18, M20–21 | Define format and aggregation limits → incremental generator/CLI → whole-file baseline → verify results and resource measurements. Explicitly handle high-cardinality aggregation and distinguish allocation measurements from process memory. |
| `09-plugin-based-task-execution-engine` | M01–13, M16–18, M20, M22–23; M26 extra depth only if justified | Define task contract → allowlisted registry → deterministic dispatch and failure handling → test unknown/duplicate plugins. Importing code is not isolation; never load untrusted plugins. |
| `10-production-python-application` | All applicable core Stage 1 modules; stage gate after C02–C07; S-depth only when justified | Define bounded domain and architecture → local vertical slice → configuration, logging, tests, packaging and CI → clean setup, failure/recovery and matched benchmarks → release review and independent defense. No unsupported live-production claim. |

The above are planning milestones and example evidence, not exhaustive acceptance tests. The five C01 module projects are separate learning activities. Do not replace them with the ten stage repositories or count the same evidence twice as independent work.

### 7.1 Standard project workflow

1. **Admission:** verify each prerequisite with an evidence link; preview design only if blocked. Confirm safe data, local resources and no unauthorized spend or external action.
2. **Specification:** read the companion brief and acceptance criteria. Record requirements, non-goals, examples, error policy, constraints and independently computed expected results before writing code.
3. **Design:** identify responsibilities and data flow; document key alternatives and trade-offs in the designated architecture document. Keep designs as small as requirements allow.
4. **Vertical slice:** implement one complete, minimal local workflow, then add features in small changes. Do not copy the final reference implementation as your independent exercise.
5. **Verification:** run targeted checks and the complete relevant suite; add an independent case that would detect a plausible defect. Verify failure behavior and unchanged state where specified.
6. **Reproduction:** start from a clean workspace or environment; follow the README using recorded versions, inputs and configuration. Compare expected and actual behavior and report defects.
7. **Defense:** explain architecture, walk through an unfamiliar case, implement a small change without AI, and diagnose a separate failing case. Preserve evidence and disclose help used.
8. **Review:** assess acceptance criteria and residual risks. Record blocked or partial results honestly, repair defects and rerun. Use the owning project evidence standard and gate before marking verified.

At minimum, retain the requested specification, implementation, relevant tests, instructions, architectural decisions and evidence in the existing authorized project paths. Use runbooks, data contracts, benchmark reports, security review and release checklist where specified. Do not add mandatory directories or deliverables to the original tree. The underlying templates and contracts may be supplied later; align with them when available.

## 8. Independent practice, assessment and mastery

### 8.1 Reduce assistance progressively

| Point in curriculum | Guided work | Independent work |
|---|---|---|
| M01–M02 | Small demonstrations, trace tables and syntax practice | Paper algorithm and new expression/script cases without copied solutions |
| M03–M04 | Examples of loops, guards, functions and contracts | New classifier/rule, edge cases and independent repair |
| M05 | Example collection transformations and cost reasoning | Unseen collection problem with an explicit conflict policy and comparative design |
| M06–M27 | Tool and engineering demonstrations at owning modules | Modify existing code, reproduce failures, test interfaces and defend design |
| Stage projects | Reference implementations for study after an attempt | Independent feature, protected cases, clean reproduction and technical defense |

A guided solution is useful for understanding but cannot serve as the independent answer. For an independent checkpoint, disable AI assistance, do not open the reference solution, and declare whether ordinary language documentation is allowed. Preserve the original attempt, including failures. After assessment, use assistance to diagnose the gap and retry a fresh variation. Do not reveal protected holdout cases or tune the solution against them before the independent run.

For ordinary learning, AI may help clarify concepts, offer graduated hints after a manual attempt, or review a proposed solution. You must understand each accepted change, verify APIs and imports against relevant documentation, inspect changes to tests as well as production code, and execute relevant checks yourself. A model's statement that tests passed is not a test result. Reject changes that delete tests, weaken assertions, mock away intended behavior or conceal defects. If AI produced the whole answer, mark that activity guided, then demonstrate a fresh independent variation.

### 8.2 Gate checklist and decision rule

These are suggested readiness checks for scheduling; use the owning `completion-gate.md`, project acceptance criteria and `stage-completion-gates.md` as the final detailed requirements when available. Do not invent a passing percentage or override a stricter requirement.

| Dimension | Minimum evidence for planning readiness |
|---|---|
| Conceptual understanding | Explain relevant concepts in your own words and predict behavior of a fresh case |
| Problem design | State requirements, input/output, constraints and expected results before implementation |
| Independent practical ability | Solve a new task appropriate to the module without copying or AI; paper-first for M00/M01 |
| Correctness and testing | Meet stated outcomes and verify normal, boundary and relevant invalid/failure cases independently |
| Debugging | Reproduce and explain a defect, repair it, and rerun the failing case and relevant regressions |
| Engineering judgment | Justify data structure, interface, numeric representation or other relevant trade-off |
| Safety and evidence integrity | Respect execution boundaries; record actual results, versions and assistance; disclose unknowns |
| Reproducibility | Another attempt can follow the instructions on authorized inputs; later projects require clean-environment evidence |

For a module, all required dimensions and applicable owning criteria must be demonstrated; one failed required dimension blocks the corresponding gate. An average score cannot compensate for a critical correctness, safety or integrity failure. M00 does not require Python coding; M01 requires paper reasoning. Assessments become executable as the relevant concepts are learned. C01 exit requires the five technical module outcomes, module projects, an independent integrated task and evidence review. Stage 1 exit additionally requires all applicable subsequent module and project gates, including P10. Reading the ten reference repositories is not equivalent to completing those projects.

### 8.3 Remediation workflow

- Name the gap precisely (e.g., confusing equality and identity rather than "bad at Python").
- Find the owning lesson using the topic map. Return to a simpler example and explain the mechanism aloud or in writing.
- Make a prediction for a new case, perform the task independently and compare results.
- Record the original failure, revised understanding, actual result and remaining uncertainty. Retain earlier evidence instead of overwriting it.
- Reassess with a fresh variation; advance only when the blocking requirement passes. If a gate remains blocked, revise the schedule and keep unrelated safe revision available.

## 9. Worked planning example — one lesson, one variation, one review

This is an illustrative planning record, not a learner result. It uses M03-01 (conditionals, guards and Boolean logic) after M02. You do not need to know Python to understand the plan now.

**Requirement:** a synthetic order is eligible if its amount is at least 100 units. The allowed inputs are nonnegative integers. A negative value is invalid, not merely ineligible; do not treat this example as real lending or risk logic. Input acquisition and robust exception handling are out of scope for this lesson.

**Expected results derived from the requirement:**

| Input | Expected result | Reason |
|---:|---|---|
| 99 | ineligible | Below threshold |
| 100 | eligible | Inclusive boundary |
| 101 | eligible | Above threshold |
| 0 | ineligible | Valid lower bound |
| -1 | invalid | Violates input domain |

Schedule the following session: 10 minutes recall comparisons; 25 minutes study and trace; 25 minutes work through a guided threshold example; 35 minutes solve a different threshold or two-condition rule without looking at a reference solution; 20 minutes verify cases and investigate a defect such as an exclusive instead of inclusive threshold; 5 minutes update evidence. The negative input case can be handled by a guard now; defer general parsing/exception handling to M06. Record the actual output only after the lesson's implementation is run. No independent solution is supplied here.

| Planning field | Example entry |
|---|---|
| Topic | M03-01, F, target D2–D3 |
| Prerequisite | M02 comparison and truthiness checks; evidence pending |
| Planned time | 120 minutes |
| Evidence | Requirement table, predicted trace, independent code, actual cases, defect diagnosis |
| Planned review | Next study day; about 3 and 7 days later |
| Status | Not attempted; no actual execution or learner evidence |
| Unresolved item | Boundary condition and negative-input rejection still to be demonstrated |

When a future run has a mismatch, do not change the expected table to match the output. Investigate whether the implementation or original requirement is wrong; if the requirement genuinely changes, version the contract and update cases transparently.

## 10. Your independent orientation activity

**Difficulty:** beginner; planning only. **Prerequisites:** read the topic map and this document. **Objective:** construct a feasible study plan, not write code.

Without AI or a completed example plan, record your available weekly study time, your results from the entry diagnostic, and your first five study sessions. For one upcoming lesson, specify a guided activity, a different independent activity, an expected result and a review checkpoint. Select one stage-level repository and identify its prerequisites and current admission status. Identify at least one genuinely unknown or failed prerequisite; if none of the diagnostic checks failed, select a future prerequisite not yet demonstrated. Explain what evidence would resolve it.

Use this blank record in your learning notes or the scheduled tracker when available:

| Field | Your entry |
|---|---|
| Weekly available hours and session pattern | |
| Entry diagnostic results / evidence | |
| Current module / lesson ID | |
| First five sessions and time allocation | |
| Guided activity / independent variation | |
| Expected result and verification method | |
| Review dates or relative checkpoints | |
| Selected project and admission prerequisites | |
| Actual status / evidence links | |
| Unresolved requirement and remediation | |

**Acceptance:** the time allocation fits your stated capacity; the learning order respects prerequisites; independent and guided work are distinct; review is scheduled; expected results and actual evidence are not conflated; the selected project has an honest admission decision. Ask the mentor to review the plan after your attempt. No unsupported completion claims are allowed.

## 11. Review, tracking and navigation

Use the existing `progress-tracker.md` once it is available. Until then, record a minimal provisional entry in your own notes: date, lesson/requirement ID, planned and actual time, status, expected and actual results, environment, assistance, evidence location and next action. This is not a new required curriculum file or a substitute for the scheduled tracker. Use the topic map's statuses: not attempted, learning, awaiting evidence, verified, needs remediation, deferred/blocked. The file-design workflow is separate.

Each week compare planned and actual time, review at least one independent result, identify the most consequential gap and adjust next week's plan. At every module exit complete the practice questions, project and gate; revisit applicable earlier failures. Before starting a full repository recheck all entry conditions, project evidence and safety requirements. No new advanced project should begin while its mandatory foundations remain unverified.

Before leaving this orientation document, check that you can:

- [ ] Distinguish a study plan, a learning activity, verified mastery and file-design progress.
- [ ] Explain why the C01 workload estimate excludes later modules and ten full builds.
- [ ] Plan guided, independent, testing and review work for a lesson.
- [ ] Identify the correct learning order, including non-consecutive lesson numbers.
- [ ] Select a project and explain why it is admitted or blocked.
- [ ] Identify a failed or unresolved item, record a remediation action and schedule reassessment.
- [ ] Explain why a passing reference solution or AI-generated test claim is insufficient evidence.
- [ ] Complete the independent orientation activity with a feasible schedule and no invented results.

Next, study [prerequisite-and-learning-sequence.md](prerequisite-and-learning-sequence.md), then [progress-tracker.md](progress-tracker.md) and [stage-2-and-stage-3-boundary-map.md](stage-2-and-stage-3-boundary-map.md). The sibling `SC02-Engineering-Verification-Sources-and-Completion/` owns AI verification, project evidence, versions and formal stage gates. The actual directory named `02-Data Structures & Algorithms/` contains an overview called `00-Stage-3-Overview/`; preserve this legacy label without assuming a separate missing Stage 3 curriculum. Use the boundary file to resolve naming. Later data engineering, backend, DevOps, ML and AI engineering depend on these programming foundations but own their own specialized teaching and assessments.

Internal navigation refers to the original planned tree. A link may not resolve until its scheduled file exists; availability is not evidence of approval. Do not advance through a blocked learning prerequisite merely because curriculum file generation has been provisionally authorized.
