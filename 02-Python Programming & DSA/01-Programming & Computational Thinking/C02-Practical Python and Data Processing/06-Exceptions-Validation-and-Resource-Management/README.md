# Module 06 — Exceptions, Validation, and Resource Management

**Discipline:** 02-Python Programming & DSA  
**Stage:** 01-Programming & Computational Thinking  
**Category:** C02-Practical Python and Data Processing  
**Module:** `06-Exceptions-Validation-and-Resource-Management/`  
**Location:** Module root `README.md` · Scheduled position 11/88 category; 11/14 module  
**Baseline:** CPython 3.13 · Standard library only · **Suggested total study time:** 20–30 focused hours, including the project

## 1. Start here — reliable control flow under failure

This is the entry module of C02. In C01 you learned how to express computations using values, branches, loops, functions and collections. Now learn to make those computations reliable when data is invalid or an operation fails. A program that runs without a crash can still be wrong; a program that catches every exception can hide serious defects. Reliable code has an explicit contract, an intentional failure policy and observable evidence that it releases acquired resources.

Use this README as a landing page, navigation map and progress checkpoint, not as a replacement for any lesson. Follow the eight topic files in the prescribed learning sequence, integrate them in the independent project, and complete the module-level assessment. Read the [project index](Projects/README.md) before implementing the lab. Authoring status and learner progress are different: an available lesson or frozen project specification is not proof that you have mastered it.

### Learning outcomes

By the end, independently demonstrate the ability to:

- Classify syntax, runtime and logic failures, reproduce a minimal failing case, interpret a traceback and verify a repair.
- Enforce input types, formats and domain ranges using explicit checks and meaningful exceptions.
- Predict `try`, `except`, `else`, `finally` and `raise` control flow; handle only expected errors at the responsible boundary.
- Preserve an original cause when translating an exception; select stable domain types and use safe notes.
- Explain who owns a file handle, identify its lifetime and observe actual cleanup on ordinary successful and exceptional exits.
- Choose fail-fast or bounded record-level recovery based on an explicit contract; distinguish an unreadable source from a rejected record and reconcile completed results.
- Explain why mandatory checks and required side effects cannot depend on `assert`; verify the contract under optimized execution.
- Independently implement, test, debug and defend a small reliable Python utility, with redacted evidence and reproducible setup.

## 2. Prerequisites and entry diagnostic

C01 modules 02–05 supply core types, branches, loops, functions and collections. Reuse computational-thinking habits from C01 (inputs, outputs, constraints and expected cases). Computer Fundamentals supplies terminal, working-directory and basic process knowledge. Basic imports and local script execution are enough for entry; full packaging, formal test architecture and OOP are not required yet.

| Entry skill | Independent check before beginning | Remediation if blocked |
|---|---|---|
| Types and Boolean expressions | Explain why a Boolean value and integer quantity can require different domain treatment. | C01 core values/types and conditions |
| Branching and loops | Traverse a small list and count values satisfying a predicate. | C01 control flow |
| Functions | Write a pure function with a documented input and return value. | C01 functions and decomposition |
| Strings and collections | Convert a numeric string; use a dictionary and a list to represent a small record batch. | C01 strings and collections |
| Problem formulation | State valid, invalid and boundary examples before writing code. | C01 computational thinking |
| Local execution | Save and run a scratch script; identify working directory and distinguish a process from its source file. | Computer Fundamentals terminal and process topics |

Complete these checks without AI and record a small executable example or explanation for each. Remediate the missing prerequisite, then retry. Do not skip the module's first lesson because the diagnostic mentions exceptions later taught here. Prior knowledge of advanced file APIs is not required. File 05 gives the minimum `open()` preview; File 06 gives only the minimal exception subclass syntax needed here.

## 3. Original module project tree

The canonical documentation inventory is exactly 14 Markdown files, organized into three technical subcategories, one project directory and four module-root documents. Preserve names, numbers and hierarchy; the numbering is not a reason to change the learning order.

```text
06-Exceptions-Validation-and-Resource-Management/
├── SC01-Error-Taxonomy-and-Exception-Handling/
│   ├── 01-exceptions-validation-and-useful-errors.md
│   ├── 02-syntax-runtime-and-logic-errors-and-tracebacks.md
│   ├── 03-try-except-else-finally-and-raise.md
│   ├── 04-exception-hierarchy-specific-catches-and-cleanup.md
│   └── 06-exception-chaining-notes-and-custom-hierarchies.md
├── SC02-Resource-Lifetime-and-Cleanup/
│   └── 05-with-statement-resource-lifetime-and-file-handle-cleanup.md
├── SC03-Boundary-Validation-and-Recovery-Policy/
│   ├── 07-validation-at-boundaries-and-fail-fast-vs-recovery.md
│   └── 08-assertions-are-not-untrusted-input-validation.md
├── Projects/
│   ├── 01-validated-input-and-resource-cleanup-lab.md
│   └── README.md
├── README.md
├── completion-gate.md
├── practice-questions.md
└── roadmap-Exceptions-Validation-and-Resource-Management.md
```

Do not create implementation scripts, fixture files, test logs or review reports within this canonical curriculum tree. Use a separate scratch workspace. Restore individually downloaded files to their original relative locations before using navigation links.

## 4. Technical learning sequence and file navigation

SC01 establishes error taxonomy, exception-control-flow reasoning and translation. SC02 establishes resource ownership and ordinary-exit cleanup. SC03 establishes validation at trust boundaries and caller-selected recovery policy, including assertion safety. Learn SC01 → SC02 → SC03 in that order. The scheduling intentionally places File 06 before File 05.

| Study order | Lesson and purpose | Minimum practice evidence to retain |
|---:|---|---|
| 01 | [01 — Exceptions, validation and useful errors](SC01-Error-Taxonomy-and-Exception-Handling/01-exceptions-validation-and-useful-errors.md) — Explicit contracts; distinguish `TypeError` and `ValueError`, parse quantities and produce safe messages. | Independent parser; valid, malformed, wrong-type and boundary tests. |
| 02 | [02 — Syntax, runtime and logic errors and tracebacks](SC01-Error-Taxonomy-and-Exception-Handling/02-syntax-runtime-and-logic-errors-and-tracebacks.md) — Classify failure modes, read frames and distinguish symptoms from causes. | Reproduce three failure types, explain the traceback, repair and regression-test a logic defect. |
| 03 | [03 — Try, except, else, finally and raise](SC01-Error-Taxonomy-and-Exception-Handling/03-try-except-else-finally-and-raise.md) — Predict normal/exceptional paths, use narrow handlers, re-raise and clean up. | Trace execution order; inject a body failure and verify propagation and cleanup. |
| 04 | [04 — Exception hierarchy, specific catches and cleanup](SC01-Error-Taxonomy-and-Exception-Handling/04-exception-hierarchy-specific-catches-and-cleanup.md) — Select specific handlers before broader ones; keep control exceptions and defects visible. | Distinguish missing files from permission failures; show an unexpected error propagates. |
| 05 | [06 — Exception chaining, notes and custom hierarchies](SC01-Error-Taxonomy-and-Exception-Handling/06-exception-chaining-notes-and-custom-hierarchies.md) — Use domain error classes, causes, contexts and safe diagnostic notes. | Translate a conversion error into `RecordError`; inspect cause and record-position note. |
| 06 | [05 — With statement, resource lifetime and file-handle cleanup](SC02-Resource-Lifetime-and-Cleanup/05-with-statement-resource-lifetime-and-file-handle-cleanup.md) — Understand ownership and context entry/exit; compare manual close, `try/finally` and `with`. | Retain a real file handle and observe closure on success and injected failure. |
| 07 | [07 — Validation at boundaries and fail-fast vs recovery](SC03-Boundary-Validation-and-Recovery-Policy/07-validation-at-boundaries-and-fail-fast-vs-recovery.md) — Separate type/format checks from business rules; decide strict versus bounded quarantine. | Write a decision table, reconcile counts and reject invalid config before processing. |
| 08 | [08 — Assertions are not untrusted-input validation](SC03-Boundary-Validation-and-Recovery-Policy/08-assertions-are-not-untrusted-input-validation.md) — Separate optional internal invariant checks from required validation. | Run the contrast under normal and optimized Python and replace unsafe assertion checks. |

### Project and supporting files

| Original file | Purpose and use | Availability at this README revision |
|---|---|---|
| [Projects/01-validated-input-and-resource-cleanup-lab.md](Projects/01-validated-input-and-resource-cleanup-lab.md) | Authoritative project requirements, interfaces, fixtures, implementation milestones, testing and acceptance. | Available |
| [Projects/README.md](Projects/README.md) | Operational project orientation, commands, navigation and evidence guide. Read before starting the lab. | Available |
| `README.md` (this file) | Module landing page and progress checkpoint. Read first and return after practice. | Available |
| `completion-gate.md` | Module-level evidence-based acceptance, critical checks and remediation. Distinct from project-specific acceptance. | Scheduled next; not yet available |
| `practice-questions.md` | Retrieval questions, code modifications and independent assessment with answer cues separated from the attempt. | Scheduled; not yet available |
| `roadmap-Exceptions-Validation-and-Resource-Management.md` | Local study plan, dependencies, workload and progression. | Scheduled; not yet available |

Scheduled paths are deliberately written as code rather than active links until the files exist. For later navigation, locate them at the module root using these exact names. The category roadmap remains the current study-plan authority. Do not treat the delivery order of supporting documents as the learner's study order: once available, read the roadmap alongside this README before studying, use practice questions during and after lessons, and apply the completion gate after the project.

## 5. Tools, environment and safety boundaries

| Requirement | Guidance |
|---|---|
| Interpreter | CPython 3.13.x; use the same interpreter for all examples and tests. |
| Editor and terminal | Any local text editor and shell with Python available. No IDE, GPU or notebook is required. |
| Libraries | Built-ins and the standard library: `pathlib`, `tempfile`, `unittest`, `io`, `traceback` and `sys` as needed; optional `unittest.mock` only for controlled fault injection. Follow each lesson's actual imports. |
| Dependencies | No required third-party package, cloud service, network account or administrator privileges. |
| Data and resources | Small synthetic fixtures, local CPU and a writable scratch directory. No extra paid infrastructure is required. |

From a directory you own, outside the canonical curriculum tree, run:

```text
python --version
python -E -c "import sys; print(sys.version); print(sys.flags.optimize)"
python -E -O -c "import sys; print(sys.flags.optimize)"
python -E -OO -c "import sys; print(sys.flags.optimize)"
```

Expected: a 3.13.x version and optimization levels 0, 1 and 2 respectively. Substitute `python3` or `py -3.13` if appropriate and use that command consistently. The `-E` option ignores Python-specific environment variables; it does not provide a sandbox. Record actual interpreter, OS, command and working directory, redacting private path components in shared evidence. If a command fails or the version is different, resolve the setup problem first rather than recording a fictional pass. The required contract verification is normal plus `-O`; `-OO` is optional for the project unless claiming its support. Follow individual lesson requirements when they request all three modes.

### Safety and resource rules

Use only files you create in an authorized scratch directory. Use bounded synthetic inputs, temporary files and explicit UTF-8 where required. Do not access credentials, real customer records, sensitive model data, system files or paths outside the authorized directory. Do not intentionally change operating-system permissions or induce physical disk failures. Simulate permission, interruption and read failures with controlled local injection, and identify simulated results as such. Use actual retained handles for real closure evidence rather than substituting a mock. Close test-owned leaked handles during test cleanup.

Use specific handlers, safe reason codes and minimal redacted diagnostics. An internal traceback or chained cause may still reveal input and paths even if the outer message is safe. Do not publish raw tracebacks or records. Keep limits explicit; do not introduce unbounded retries, uncontrolled inputs, or unnecessary external operations. `with` manages ordinary context exit; it is not a guarantee of cleanup after abrupt process termination or of durable storage. Required validation and side effects must not be implemented as assertions.

## 6. How to study and practice

Use the roadmap's 20–30-hour total as an estimate, not a deadline or measure of mastery. The project specification estimates 4–6 hours inside that total. Individual lesson estimates and remediation may extend the plan; do not compress required practice to fit the range. Follow this cycle for each topic:

1. Read the prerequisites and complete the entry diagnostic; state what the concept solves and predict the behavior of the demonstration before running it.
2. Reproduce the guided examples in a scratch script. Compare expected and actual output, exception category and exit status. Inspect meaningful state, not just successful process termination.
3. Make a controlled variation and run a negative test. Explain why the observed result follows from the contract and language mechanism.
4. Complete the independent exercises without a supplied solution. Write code, tests and a short engineering rationale before asking AI for help.
5. Complete the lesson's assessment and mastery gate. Record the actual commands, outputs, defects, corrections and limitations; revisit the prerequisite if an explanation or test fails.

Reuse simple functions, collections and built-ins. Do not require a later framework, advanced architecture or formal proofs to complete these beginner exercises. `unittest` supports local reproducible tests; broader debugging and testing methods belong to later modules. Write meaningful test assertions with framework methods so that tests remain active under optimization. Verify negative paths and unexpected failure propagation rather than merely testing happy paths. A zero exit status with no useful tests is not sufficient.

If AI is used after an independent first attempt, record its role, inspect every proposed change, reject unrequested dependency installations or unsafe commands, and explain the code and verify it independently. Do not accept a patch that deletes tests, removes validation, swallows exceptions, mocks away actual resource closure or manufactures a success result. Demonstrate an unseen variation and debug or modify your implementation without AI before claiming mastery.

## 7. Integrated practical project

Open the [project orientation](Projects/README.md), then the [validated input and resource cleanup lab](Projects/01-validated-input-and-resource-cleanup-lab.md). This is an independent implementation project with guided preparation, not an existing application. Read its exact contract, fixture definitions and exception hierarchy before writing code. The specification is authoritative if a summary here omits a detail.

The application reads bounded synthetic UTF-8 order records, validates IDs and quantities (integer domain 0–1000), and produces an exact in-memory report or propagates a documented failure. A pure text quantity parser is separate from the caller's strict/quarantine decision. Invalid configuration must stop before acquisition; unreadable sources are fatal even when record-level recovery is permitted. Recoverable records require safe rejection accounting; the report must reconcile counts and total accepted quantity. An aborted batch must not be reported as complete. Observe actual resource closure on both paths and preserve unexpected exceptions. The lab uses a minimal delimiter-separated fixture rather than teaching general CSV/JSON/CLI architecture.

Follow the seven implementation milestones M1–M7, all T01–T28 minimum verification scenarios, both mutation checks and all nine A1–A9 acceptance gates in the specification. Do not treat these identifiers as counts of distinct test methods. Run the guided cleanup probe first, then implement your own `lab.py`, `demo.py`, `test_lab.py`, `notes.md` (or documented equivalents), with repeatable synthetic fixtures in the learner workspace. Do not expect these source files to be present in the curriculum directory.

Once your implementation and tests exist, use the commands from the project README, from the directory containing the test module:

```text
python -E -m unittest -v test_lab
python -E -O -m unittest -v test_lab
python -E -OO -m unittest -v test_lab
```

The third command is optional unless support is claimed. Retain test discovery count, actual output and exit status; classify skips, test failures and test errors honestly. Detect the deliberate range-check and cleanup defects in disposable copies, restore the correct implementation and rerun the unchanged suite. Preserve actual handle-state observations and safe diagnostic evidence. Passing the guided probe does not establish project acceptance.

## 8. Assessment, completion and remediation

Use the upcoming `practice-questions.md` for spaced retrieval and code modifications; attempt each independently before reading answer cues. Revisit questions after a day and after a week as suggested by the category roadmap. The upcoming `completion-gate.md` will define the formal module-level acceptance procedure. Until it is available, use the following roadmap-derived readiness checklist, not a substitute gate. All project acceptance gates remain mandatory; no score or elapsed time compensates for a critical failure.

| Required readiness evidence | Status at entry |
|---|---|
| All eight lessons: explained mechanisms, independent examples, observed negative tests and completed lesson mastery checks. | Not assessed |
| Parser: valid 0 and 1000 accepted; negative, 1001, empty, nonnumeric and wrong-type values rejected under the declared contract. | Not assessed |
| Exception handling: custom cause preserved, missing-file failure clearly classified, unexpected exception propagates. | Not assessed |
| Actual acquired file handle closes after both successful processing and injected failure. | Not assessed |
| Explicit recovery policy, exact report, count/quantity reconciliation and no false complete report on abort. | Not assessed |
| Required validation remains active under optimization; independent tests and both mutation checks pass after restoration. | Not assessed |
| Project M1–M7, T01–T28 and A1–A9 completed with evidence; no secrets, external I/O or uncontrolled resources. | Not assessed |
| Practice questions and independent explanation, modification and debugging completed; formal module gate reviewed when available. | Not assessed |

Maintain a learner-owned progress record with columns `Lesson or milestone`, `Status`, `Evidence reference`, `Observed result`, `Defect or limitation`, `Next action`. Use `not started`, `in progress`, `blocked`, or `passed with observed evidence`. Do not edit frozen curriculum documents to track progress. Include actual commands, test results, redacted errors, resource observations, independent defence and AI assistance disclosure. A self-review is not independent human peer approval. If a critical check fails, isolate the failed case, identify the prerequisite or lesson, repair the smallest responsible cause, rerun failed and regression cases and explain the correction without AI. Re-evaluate all affected acceptance criteria.

The module is not complete merely because its project documentation exists, and it is not ready to hand off to Module 07 until the actual learner gate has been satisfied. Curriculum author-side final module review also waits for the remaining three supporting documents. These are separate processes.

## 9. Curriculum handoff and boundaries

| Later curriculum owner | Reuse from Module 06; scope deferred |
|---|---|
| Module 07 — Text Files, Structured Data and CLI Programs | Reuse boundary checks, error contracts and cleanup for real text/path/encoding, CSV/JSON/JSONL, streaming and CLI tasks. Full file and CLI design belongs there. |
| Modules 08 and 09 | Reuse small functions and tests; deeper imports, environments, test execution and debugging are bridge capabilities. |
| Module 10 | Reuse minimal exception subclass syntax; broader class and object design belongs there. |
| Module 12 | Reuse ownership reasoning; custom context managers and iterator lifetime depth belong there. |
| Modules 17 and 18 | Reuse safe boundary checks, controlled error propagation and redacted diagnostics; secure coding and production habits belong there. |
| Later C02 modules 14, 15 and 25 | Transfer safe utility selection, bounded processing and reproducible verification into standard-library tools, binary/text processing and notebook/report workflows. |

The same habits support the later personal-expense-ledger CLI, data-quality-and-transformation pipeline and reusable Python validation library. They also transfer to ML feature validation and AI tool-input handling, but no ML library or agent platform is required here. Follow the parent category roadmap for actual bridge-module sequencing. Do not advance merely because you read the material: complete the independent project, evidence and module assessment first.
