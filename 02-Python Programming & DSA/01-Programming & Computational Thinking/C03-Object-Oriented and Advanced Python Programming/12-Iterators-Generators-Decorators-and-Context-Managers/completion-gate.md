# Module 12 — Completion Gate: Iterators, Generators, Decorators and Context Managers

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C03-Object-Oriented and Advanced Python Programming/`  
**Module:** `12-Iterators-Generators-Decorators-and-Context-Managers/`  
**File:** `completion-gate.md` (module root)  
**Scheduled position:** 47/69 (category), 12/14 (module)  
**Revision:** 1.0  
**Reference baseline:** Python 3.13; local synchronous execution; one compatible static type checker.

> This is an evidence-based assessment, not a checklist of material you have read. Every required competency and every original project acceptance criterion must be demonstrated. All learner results begin as **Pending**. Neither authoring a lesson nor passing its illustrative examples establishes your mastery.

## 1. Purpose and exit standard

The module exit condition is to independently demonstrate **lazy first-record production, exception behavior, early termination, reverse-order cleanup and metadata preservation**. In addition, implement the complete Lazy Log Stream and Timing Decorator project and pass LOG-01 through LOG-08 with reproducible evidence. Show that the code is yours to understand, maintain and defend, regardless of whether you used an assistant during formative practice.

A passing learner can:

- Distinguish an iterable, an iterator, a generator function and a generator object; reason about identity, state, exhaustion and repeatability.
- Select eager or lazy processing for explicit requirements; compose pull-based stages and account for retained references, buffering and materialization.
- Trace generator delegation and lifecycle control; preserve unexpected errors and implement deterministic cleanup.
- Design composable synchronous decorators, preserve metadata and callable types, and independently verify actual calls and results.
- Implement class-based and generator-based resource scopes, distinguish entry failure from exit failure, and manage dynamic ownership with `ExitStack`.
- Design a small typed, validated, testable pipeline; measure the consuming computation, not merely generator construction.
- Diagnose defects, write independent tests, repair code without altering its contract, document design choices and reproduce results safely.

This gate checks the relevant M12 object protocols (`__iter__`, `__next__`, `__enter__`, `__exit__`) and state/ownership models. It does not assess full M13 descriptors, MRO, custom hashing, GC internals or numerical protocols. It does not certify concurrency, production observability, security auditing or distributed streaming competence.

## 2. Entry requirements and controlling documents

Use the [module README](README.md) for admission diagnostics, prerequisite map and study sequence. Resolve gaps in M03–M05 control flow/functions/collections, M06–M07 exceptions and file I/O, M08/M09 environment and tests, M10 class state and M11 typing (especially 11.10). Computer Fundamentals supplies the memory, resource and process concepts. Record prerequisite evidence rather than presuming completion.

| Controlling learning document | Role in the gate |
|---|---|
| [Module README](README.md) | Admission, navigation, curriculum boundaries and study plan. |
| [Module roadmap](roadmap-Iterators-Generators-Decorators-and-Context-Managers.md) | Scheduled study plan; use once available and reconcile with category roadmap. |
| [Practice questions](practice-questions.md) | Scheduled formative practice bank; complete once available. |
| [Project README](Projects/README.md) | Project orientation, setup and navigation. |
| [Project specification](Projects/01-lazy-log-stream-and-timing-decorator.md) | Binding lab contracts, fixtures, test scenarios, benchmark procedure and deliverables. |

Follow approved shared standards and stage policies when available; this gate defines module-specific minimum evidence, not a substitute for them. If a required supporting document is unavailable, record that dependency as Blocked. You can gather other evidence but cannot declare the complete gate passed while a mandatory dependency remains unresolved.

## 3. Assessment conditions and decision rules

### 3.1 Assessment phases

| Phase | Conditions | Evidence |
|---|---|---|
| Admission and lesson review | Study the references, hand-write demonstrations, attempt independent tasks, fix prerequisite gaps. | Diagnostic outcomes; lesson code, traces and tests. |
| A — conceptual and trace assessment | No AI, no running code, no answer keys on first attempt. Write predictions and reasoning before opening notes. | Dated original answers; subsequent experimental observations and corrections kept separately. |
| B — fresh implementation | No AI or copied solutions; standard Python documentation and personal API notes permitted after recording your own design. | Source, test plan written before implementation, actual test output and design defense. |
| C — integrated project | Apply the project's independent-implementation rules; AI review only after required independent work, with provenance. | All project deliverables and acceptance rows. |
| D — debugging and engineering review | Reproduce a fresh defect and repair without AI; run unchanged tests against deliberate mutants in disposable copies. | Failing run, root cause, diff, restoration and full passing run. |
| E — reproduction and defense | Recreate environment, run project, defend selected code and decisions without AI. | Runbook, version records, actual results, assessor or honest self-assessment notes. |

Suggested planning allocation for the **final assessment only** (not lesson study or project implementation): A 40–60 min, B 90–150 min, D 30–60 min, E 30–45 min plus reproduction. These are flexible planning estimates, not a speed test; the project and remediation take additional time. Time spent does not earn a pass. Take breaks between phases if needed, preserving original work and revisions.

### 3.2 Status vocabulary

| Status | Meaning |
|---|---|
| Pending | Required activity not yet attempted or results not submitted. |
| Pass | Every stated condition for that requirement is met with inspectable evidence. |
| Fail | A required behavior, explanation or independent task is demonstrably incorrect. |
| Blocked | Required evidence, tools, approval or environment is missing or unavailable; cannot finish verification. |
| N/A | Only for a genuinely optional or out-of-scope check, with a documented reason. Never for a mandatory M12 requirement or a LOG ID. |

No weighted score or completion percentage overrides a failed critical requirement. A failing test, unsafe resource path, missing evidence, unresolved type or behavioral contract, unverified reproduction or inability to defend independently blocks the final pass. Correct after an unsuccessful attempt and reassess using a fresh variation; do not retroactively edit initial predictions or mark expected results as observed.

## 4. Lesson-to-competency evidence map

Complete all required independent activities and lesson exit checks in the linked files. Each row is a required evidence group; the fresh tasks in §5–6 check transfer rather than just repetition of the lesson examples. Follow the roadmap's study sequence 01 → 02 → 03 → 06 → 07 → 08 → 04 → 05 (not the authoring order).

| ID | Lesson | Required independent evidence and pass conditions |
|---|---|---|
| M12-L01 | [Iterables, iterators and generators](SC01-Iteration-Generators-and-Lazy-Pipelines/01-iterables-iterators-and-generators.md) | Implement an iterable returning independent cursors and a correct one-pass iterator; verify identity, independent cursors, empty input, repeated exhaustion, equivalent manual loop and generator. Explain `StopIteration` rather than returning a sentinel. |
| M12-L02 | [Generator expressions and memory trade-offs](SC01-Iteration-Generators-and-Lazy-Pipelines/02-generator-expressions-and-memory-tradeoffs.md) | Trace construction versus demand, leftmost iterable evaluation, exhaustion and short circuiting; compare equal eager/lazy results at increasing N, record traced peaks and time separately; show a counterexample to automatic bounded memory. |
| M12-L03 | [Delegation, lifecycle and composition](SC01-Iteration-Generators-and-Lazy-Pipelines/03-yield-from-generator-lifecycle-and-lazy-pipeline-composition.md) | Trace states and `yield from` return values, demonstrate `send`, `throw`, `close` with safe bounded inputs; build and test a multistage lazy pipeline with exact demand and deferred errors. Distinguish Python 3.13 closure behavior from earlier versions. |
| M12-L06 | [Context managers](SC03-Context-Managers-and-Resource-Composition/06-context-managers.md) | Implement a simple class with an explicit lifecycle and ownership contract; compare manual `finally` with `with`; test `as` value, normal/early exit, exception propagation, deliberate suppression and entry/release failures. Distinguish cleanup attempted from cleanup succeeded. |
| M12-L07 | [Entry, exit, contextmanager and ExitStack](SC03-Context-Managers-and-Resource-Composition/07-enter-exit-contextlib-contextmanager-and-exitstack.md) | Implement a generator manager yielding once and a dynamic resource group; test partial acquisition, LIFO release, callbacks versus exception-aware exits, safe transfer with `pop_all`, and release failure. Show actual resource state. |
| M12-L08 | [Generator cleanup and exception propagation](SC01-Iteration-Generators-and-Lazy-Pipelines/08-generator-cleanup-and-exception-propagation.md) | Retain generator/handle references to prove deterministic cleanup after exhaustion, early stop, producer and consumer failure; show never-started behavior, `GeneratorExit`, PEP 479 conversion and owned/borrowed distinction. |
| M12-L04 | [Decorators](SC02-Decorators-and-Signature-Preservation/04-decorators.md) | Implement a closure-based factory and stack two wrappers; trace expression evaluation, application and calls; preserve arguments, return values and exceptions including process-control exceptions; distinguish creation timing from consumption timing. |
| M12-L05 | [wraps and signature preservation](SC02-Decorators-and-Signature-Preservation/05-decorator-functools-wraps-and-preserving-function-signatures.md) | Compare naïve wrapper, `wraps` and `update_wrapper`; inspect metadata and signatures, use typed forwarding with `ParamSpec` and `TypeVar`, obtain actual positive and intended negative checker results; detect wrong runtime forwarding despite plausible introspection. |

For every row retain your independent code, expected and observed outcomes, at least one counterexample, and an explanation of what changed and why. If a lesson requires multiple exercises, completing only a selected demonstration is not sufficient. Do not count author-side results as your own.

## 5. Phase A — independent conceptual and execution-trace assessment

Record each answer and trace first, then execute a small independent experiment. These prompts intentionally omit solutions. For each row, a pass requires a correct prediction or independently successful fresh reassessment, a mechanism-level explanation, and evidence that the prediction was tested. Reason about errors as well as successful output. For a non-runnable conceptual prompt, defend the relevant choice using a concrete example you construct.

| ID | Assessment prompt | Required evidence |
|---|---|---|
| A01 | Given a list `[3, 5, 7]`, create two iterators; consume one value from each, then the remainder of the first and finally the second. Predict all returned values and behavior on a further `next`. Compare with two names bound to the same cursor. | Draw object references, cursor state and exhaustion; verify in a script. |
| A02 | For `(x * 2 for x in make_source() if x > 0)`, let `make_source` be an ordinary function recording a creation event and returning `[-1, 2, 0, 3]`. Predict events at assignment, first `next`, exhaustion and another `next`. Contrast a list comprehension and a prebuilt source list. | Exact demand/event trace and explanation of source retention. |
| A03 | Trace a subgenerator that yields `4` then returns `9`; its parent assigns `result = yield from child()` and yields `result + 1`. What does the caller observe? How does the answer differ if the parent only loops over the child and yields its items? | Values, termination and returned-value handling. |
| A04 | Draw CREATED, RUNNING, SUSPENDED and CLOSED for a generator with `try/finally`. Predict a non-None `send` before first suspension, `throw(ValueError(...))` after suspension without a handler, and `close` after suspension. Use a fresh generator for each scenario; consider an unstarted `close` separately. | State transitions, events, exception types and actual cleanup. Explain the 3.13 change to a generator returning a value while handling closure. |
| A05 | Predict what happens to a generator with a retained reference when a loop breaks after one item, and when the consumer raises outside it. Compare with an exception raised inside the generator and with explicit `closing`. What if its cleanup raises? | Retained reference and resource-state trace, error propagation and no reliance on GC. |
| A06 | Predict the outcome when an uncaught `StopIteration` is raised inside a generator body instead of returning. Explain why `next` on a legitimately exhausted iterator is different. | Type and cause of the escaping error, valid termination comparison. |
| A07 | Let a factory record `evaluate X`, then its decorator record `apply X`, and its wrapper record `enter X`/`exit X`. Trace `@factory('A')` above `@factory('B')` for one call returning normally and one raising an error. | Exact ordering at definition and call time, with correct `finally` behavior. |
| A08 | A function has `def target(n: int, /, *, suffix: str) -> str`. A wrapper uses `@wraps(target)` but invokes only `target(*args)`. Compare displayed signature, actual wrapper signature, expected static type relationship and real call behavior. | Inspect both signature modes, exercise valid and invalid calls; explain why metadata is insufficient. |
| A09 | Trace a context manager whose `__enter__` returns an object distinct from itself, and whose `__exit__` returns `False` on a body error. Contrast `True`, failed entry and failed exit; compare `return` and `break` inside `with`. | Resource lifecycle diagram, exit argument observations, exception behavior. |
| A10 | Trace an `ExitStack` entering A, B, then C, with B's entry failing in one run; in another run all enter successfully and body raises. How must B protect its own partial acquisition? Contrast `callback` and `push`, then explain `pop_all`. | Correct acquisition/release order and ownership-transfer sketch; verify with events and retained resources. |
| A11 | Explain how a decorator around a generator function differs from one around a consuming function. Explain monotonic elapsed time, peak traced allocation versus RSS, and why less retained data need not mean faster processing. | Define a fair measurement boundary and propose a controlled comparison. |
| A12 | Design boundaries for a pure parser, borrowed iterator, owning source and timing recorder. Explain why a frozen model or type annotation alone cannot validate input, and why the owner should release resources. | Interface and state sketch; identify one defect a runtime test catches and one a checker should catch. |

Do not memorize only the twelve scenarios. The reviewer may substitute comparable finite inputs, change the point of failure or ask you to defend an equivalent implementation. All A01–A12 must be supported by evidence.

## 6. Phase B — fresh independent implementation assessment

These tasks are additional small transfer exercises, separate from the core project and its independent extension. Work in your own disposable local workspace. Define test expectations first. Use ordinary Python, standard-library testing and explicit runtime validation. Do not reuse the complete lesson or project implementation verbatim. Interfaces below define what to build, not the algorithm.

### B01 — independent cursors and finite lazy traversal

Create a repeatable iterable `Steps(start, stop, step)` with integer parameters (exclude `bool`), `step > 0`, exclusive upper bound and no stored list of values. Use a separate iterator class with `__iter__` returning itself and `__next__` maintaining cursor state. Invalid argument types raise `TypeError`; nonpositive step raises `ValueError`. Permit `start >= stop` as empty. Add a generator-based alternative with equivalent valid behavior; specify when its input validation occurs (a validating ordinary factory may return a generator).

Test `Steps(2, 9, 3)`, `Steps(4, 4, 1)`, negative starting values, large finite ranges consumed only twice, wrong types and zero/negative step. Two independent iterators from one instance must not affect one another; an exhausted iterator must remain exhausted. Assert exact values and state transitions, not merely number of loop iterations. Describe why cursor memory is bounded in fields but integer sizes may vary. No materialization in the implementation; tiny test oracles may use lists.

### B02 — typed wrapper with an independent clock

Implement a decorator factory around an ordinary function using `Callable[P, R]`, `ParamSpec`, `TypeVar`, `wraps`, a supplied clock and a bounded last-sample recorder. The fake clock is a deterministic sequence of finite nondecreasing numbers; the trusted recorder is nonthrowing for the core task. The wrapper records elapsed seconds and success on both return and raise, preserves exact return identity and original exception identity, and forwards positional-only, default and keyword-only arguments. Do not catch/suppress `KeyboardInterrupt`. Use a real `perf_counter` for a separate demonstration, with no exact duration assertion.

For a clock returning `10.0` and `10.25`, expect a `0.25`-second sample for a single call. Construct one returning target with a mutable object, one raising a preconstructed `ValueError`, one process-control exception case and a target with a required keyword-only parameter. Assert metadata and both signature views with `inspect.signature` where applicable. Write a positive checker fixture and negative fixture (wrong argument type, missing required keyword, incorrect result type), excluded from ordinary runtime discovery. The checker must inspect the actual decorator, not a stand-in. Explain why invocation timing is not generator-consumption timing; verify on a tiny finite stream. This narrow task does not relax the full project's recorder-failure policy.

### B03 — resource group and early-stop orchestration

Use a generator-based context manager to manage an opened local text file; compose two managers inside an explicit `ExitStack` scope, acquiring both before processing any records. Use a trusted opener that transfers ownership or raises without retaining resources. Process the two files in order inside the scope, and stop after the first nonempty line, returning its content without one trailing LF, or `None` if no such line exists. Use UTF-8 text mode with normalized newlines. Create both fixtures yourself, with a small temporary directory. Include a borrowed-file helper that never closes the caller's handle. Use explicit scope exit, not deletion or garbage collection. For class-based practice implement a small tracking context manager that records entry and exit; use it as a test double for ordering, not a replacement for real file tests.

Required cases:

- A contains `\nalpha\n`, B contains `beta\n`: first nonempty value is `alpha`; both handles close even though B is not logically consumed.
- A empty, B contains `beta\n`: first nonempty value is `beta`; both handles close.
- Both empty or contain only empty LF lines: return `None`, both close. Define nonempty as any decoded line with content after removing one LF; spaces alone count as content. Use only bounded synthetic fixture lines.
- B missing: propagate `FileNotFoundError`; A closes; no line delivered.
- Consumer raises a preconstructed exception after the first selected line: same exception propagates if cleanup succeeds; both close.
- An injected release failure is not reported as success; other registered releases still get attempted. Use a safe controlled test double and fallback cleanup in the fixture; assert actual error and order. Do not claim successful release for a failing exit.
- Borrowed mode: retain reference and prove handle remains open until caller closes it.

Keep strong references to acquired handles and test `.closed` before test teardown. In ordering tests expect A then B on entry, B then A on successful acquisition followed by exit. Avoid reading the entire file; no real logs. A text layer may buffer beyond a logical read; do not assert physical byte-read counts. Explain the distinction between B failing before entry completes and a later body failure.

### B04 — small integration variation

Implement a typed consuming function accepting `Iterable[int]` that counts positive values and computes their sum; demonstrate it using your B01 lazy source and independently using the mixed and failing sources below. Wrap only the consumer using B02. Add a second variant that stops after two positives, leaving a sentinel record or synthetic failure unread. Use a source that counts calls/yields and can raise at a later demand. For `[-2, 3, 0, 5]`, full expected result is `(2, 8)`; for a source producing `-1, 2, 4` then raising, the two-positive variant returns `(2, 6)` and the later error must not be triggered. An owning generator must be scoped by its owner; borrowed mode must not assume closure responsibility. Verify timing includes consumption, not merely constructing the pipeline. Use an independently calculated oracle, empty/only-nonpositive and failure cases, and bounded state.

### B assessment rubric

For each B01–B04, submit annotated code, exact run/test command, passing normal and edge/failure cases, proof of ownership where relevant, and a short design defense. Pass only if every required observable behavior is demonstrated and you can explain a fresh change. Test counts are not a proxy for coverage. A correct program copied from a solution without independent competence is not a pass.

## 7. Phase C — project acceptance gate

Complete [the full project specification](Projects/01-lazy-log-stream-and-timing-decorator.md) and use [the project README](Projects/README.md) for setup. Its §11.1 is the controlling scenario matrix, §12 the checker contract, §13 the measurement procedure, §16 the independent extension/mutations and §17 the deliverables. The table below is a gate crosswalk, not a replacement or reduction of any project scenario.

| ID | Required pass evidence (all applicable scenarios in project spec) |
|---|---|
| LOG-01 | Exact selected records for small fixture and mixed fixture `(3,14)`; duplicate and Unicode records, preservation of order and parser contract. |
| LOG-02 | Counting source produces zero at pipeline construction, two records at first ERROR from INFO/ERROR/ERROR; direct parser first item consumes one; next required record remains unread. |
| LOG-03 | Empty and nonmatching inputs produce `(0,0)`; exhausted iterator does not restart. |
| LOG-04 | Deferred malformed-row error at consumption; valid first record, fixed diagnostic without raw content, no later row; invalid filter level before upstream consumption; physical-length, grammar, decoding and other invalid-input cases as specified. |
| LOG-05 | Real owned handle closed on exhaustion, early exit, parser or consumer failure; unstarted close acquires nothing; borrowed handle stays open until caller exit. Retain references to defeat finalization-based false passes. |
| LOG-06 | Missing second file raises without yielding; first handle closed. Successful pair processed in order and released B,A after normal, early or exceptional exit. Real files plus event tracking. |
| LOG-07 | Exact returned/raised object identity, `wraps`, introspected signature, argument forwarding, success/failure samples, deterministic clock, recorder policy, correct consumer timing boundary and actual static results. |
| LOG-08 | Three N values, matched independent aggregate formula and both memory and untraced timing experiments, raw rows and interpretation, source/consumer buffering disclosed. |

All eight must Pass. In particular, retain the project's original grammar and limits: allowed levels `DEBUG`, `INFO`, `WARNING`, `ERROR`, `CRITICAL`; maximum decoded payload 256 characters, normalized file newline handling and bounded `readline(258)`; strict UTF-8, fixed error reasons; preserve validated message spaces. Do not replace the spec's timing success/failure rules with B02's narrower trusted-recorder task. Keep the two-file contract and failure policy. Revisit the spec for complete edge cases, including invalid type, malformed record, 257-character payload, blank line versus EOF and decode failure with possible read-ahead.

### 7.1 Static and runtime evidence are separate

Run the project's configured checker (one of mypy or Pyright) with Python 3.13 strict settings. For mypy, from the implementation workspace after creating the source and fixture files:

```bash
python -m mypy --strict --python-version 3.13 logstream.py timing.py typing_checks/positive.py
python -m mypy --strict --python-version 3.13 typing_checks/negative.py
```

The first command must succeed; the second must produce the intended argument/result/record-type diagnostics. A missing import, syntax error or other unrelated failure is not a successful negative check. Record version, config, exit codes and diagnostic locations. Use the equivalent configured Pyright procedure if chosen. If unavailable, mark Blocked; never substitute a runtime `assert` for static checking. Keep negative fixtures out of the passing suite. Independently exercise malformed data and actual runtime argument binding. No unjustified `Any`, casts or blanket ignores.

### 7.2 Measurement evidence

Use the project's generated-source workload and independent count `(N + 3) // 4`, message length total `4 * count`. These expected values are mathematical oracles, not benchmark results.

| N | Expected summary | Peak trials per mode | Untraced timed trials per mode |
|---:|---|---:|---:|
| 1,000 | (250, 1000) | 3 | 5 |
| 5,000 | (1250, 5000) | 3 | 5 |
| 20,000 | (5000, 20000) | 3 | 5 |

Eager and lazy modes each do the same computation with fresh sources and equivalent boundaries. There are 18 peak and 30 timed raw rows, 48 total excluding warmups. Alternate order; stop tracing in `finally`; verify aggregates outside the measurement boundary; use untraced warmups and timed trials. Report raw values, medians, time ranges and limitations; verify a real-file fixture separately for correctness. No machine-independent speed or peak-allocation threshold. Explain observed patterns even if the lazy path is slower or its peak grows; investigate hidden retention. Traced allocations are not RSS. Separate file buffers, source retention, record payload and arbitrary-precision counters from claims of constant total memory.

### 7.3 Required project artifacts

Submit the exact deliverables specified in §17: source modules (`logstream.py`, `timing.py`, `fixtures.py`, `benchmark.py`, `demo.py`), independent tests, positive/negative checker fixtures, implementation README and environment/dependency configuration, acceptance records, raw `measurements.csv` and summary, resource-lifetime ADR and `independent-review.md`. The curriculum project documents do not substitute for your own runbook. Complete the project's one required independent extension (A or B) with at least three new tests; optional count-and-skip is not required and cannot replace any core criterion.

## 8. Phase D — correctness, debugging and design review

| ID | Required activity | Pass condition |
|---|---|---|
| D01 | Freeze your independent expected outputs and baseline tests; introduce a filter defect in a disposable copy. | Unchanged tests detect incorrect selected records, not just a crash. Restore and rerun. |
| D02 | Remove explicit owned-generator closure from the early-stop path in a temporary copy. Retain generator and handle references. | Ownership test fails before fallback cleanup; restore and rerun. |
| D03 | Drop keyword arguments or replace target return with `None` in the wrapper. | Existing forwarding/identity tests catch the violation even when metadata is intact. Restore and rerun. |
| D04 | Independently debug a new defect: choose a repeatable iterable returning a shared cursor, or a generator context manager swallowing a body error. | Reproduce, localize via trace, explain violated contract, repair without AI, add a regression and rerun complete affected and project suites. |
| D05 | Review and refactor one actual design weakness (e.g., hidden materialization, conflated ownership, repeated validation logic or unbounded recorder history). | Record alternatives, before/after diff and regression evidence; public contracts unchanged. If no existing weakness found, implement a disposable flawed variant, review and repair it. |
| D06 | AI-code review defense. Inspect all assisted changes if any; otherwise inspect a deliberately flawed local variant as if it were suggested code. | Explain each relevant change; detect missing tests, oversuppression, fake diagnostics, excessive mocks, hidden buffering or privacy leak. Document provenance honestly. |

Mutation tests are intentional temporary failures, never defects left in the final submission. Keep the original tests, source and mutation outputs; fallback teardown prevents real leaks without hiding failure. A failing mutant test must be relevant to the introduced defect. Do not report a suite that fails from unrelated import errors as mutation detection. Correctness includes program output, order, object identity, exception behavior, resource state, validation, type relationships and measurement integrity.

## 9. Safety, reliability and reproducibility checks

| ID | Mandatory check | Evidence required |
|---|---|---|
| S01 | Synthetic data only; safe local paths and explicit input validation. | Fixture generator, parser boundary tests, path review; no log-driven commands/paths, real secrets or private records. |
| S02 | Explicit finite resource ownership and bounded workloads. | Ownership ADR and tests; retain handles for inspection; no GC dependency, no unbounded buffers, workloads as specified. |
| S03 | Error/telemetry policy. | Test propagation and cleanup failures; diagnostics exclude raw content, arguments, return payloads and secrets; no broad suppression of process-control exceptions. |
| S04 | Dependency and execution safety. | Approved Python patch version, isolated environment, exact checker version, reviewed dependencies and commands; no unsafe deserialization or untrusted code execution. |
| S05 | Reproduce from clean local workspace with documented files only. | Commands, nonzero failure evidence when expected, passing full test run, actual benchmark output, version/platform and code revision. |
| S06 | Evidence privacy and integrity. | Redacted personal paths, raw trial records, expected vs actual columns, provenance; no invented measurements or checker results. |

No cloud infrastructure or paid service is required. Do not change execution policies or use administrator privileges merely to finish. Test only in disposable local workspaces. Never remove unrelated files to reproduce a clean setup. Optional performance extensions stay bounded and do not use real user data.

From your implementation workspace, with the intended environment active and actual files created, run:

```bash
python --version
python -m unittest discover -s tests -v
python demo.py
python benchmark.py
```

Record all outputs and exit statuses, not only selected successes. Confirm nonzero tests discovered and relevant test names; an empty discovery run is not a pass. Use ordinary interpreter mode (not `-O`), not assertions for raw-data validation. Install/configure a checker according to approved environment instructions; record actual results separately. Do not run commands against a curriculum folder lacking implementation files.

## 10. Phase E — independent engineering defense

Without AI, explain the following from your actual implementation, referring to lines of code and tests after first sketching the answer. Each defense is required; a rehearsed verbal answer without supporting behavior is insufficient.

| ID | Required defense |
|---|---|
| E01 | Draw demand versus data flow, identify first-match consumption, retained state and termination. Explain alternative eager approach and when repeatability matters. |
| E02 | Show owned, borrowed and multi-file scopes, entry failure, release order and error propagation. Explain why a generator returning/closing is distinct from object finalization and why guaranteed exit invocation does not prove release succeeded. |
| E03 | Explain callable contract dimensions, decorator stacking, actual forwarding and timing boundary. Show independent static and runtime evidence. |
| E04 | Defend small immutable-by-interface models, parser validation boundary and use of composition over unnecessary inheritance. Explain why annotations and `frozen` are not automatic validation. |
| E05 | Explain complexity and measurement assumptions, counterexamples to memory/speed claims, and how you investigated any anomaly. |
| E06 | Demonstrate fresh failure reproduction and repair, justify test oracle, show mutation detection and restored tests. Explain limitations of mocks. |
| E07 | Walk through your own independent extension, show every relevant change, recreate a small variation and predict behavior before executing. |
| E08 | Identify production gaps (untrusted sources, observability sink resilience, concurrent access, distributed ingestion) and the subsequent modules that own them. Do not claim those competencies here. |

If an assessor is available, request a short unseen variation of B01–B04 or D04; otherwise perform an independently chosen variation with recorded requirements before coding, retain the full trace, and label it self-assessment. Do not claim external review if none occurred.

## 11. Evidence submission and decision record

Use the stage-approved completion evidence template when available. Maintain a module-specific record in your learner workspace (for example `evidence/module12-gate.md`), referring to project `evidence/acceptance.md` rather than copying unverifiable results. The following fields are the minimum module crosswalk, not a replacement for approved stage requirements.

```text
Module: M12
Gate revision:
Attempt ID and actual date:
Learner / assessor (or self-assessment):
Code revision or archive hash:
Actual workspace (redact sensitive path segments):
Python implementation and version / platform:
Checker name, version, configuration:
Dependency versions and commands:
Prerequisite / approved standards evidence:
Assistance disclosure:
Evidence paths:
Outstanding limitations:
```

Create one row per required ID, not only a group summary. Initial status for every row is Pending. For admission, practice bank, project artifacts and progression conditions use the named crosswalk IDs below. Include separate subscenario records whenever an ID has multiple requirements. A pending row cannot be converted to Pass without evidence.

| Requirement | Expected | Actual | Evidence/test path | Status | Follow-up |
|---|---|---|---|---|---|
| LOG-05 (example of blank evidence row) | Actual owned file closes after early exit; borrowed file remains open | Not observed | Not yet recorded | Pending | Implement retained-handle tests and run |

### 11.1 Required inventory

| Group | Required IDs / records | Current learner status |
|---|---|---|
| Admission and governing dependencies | G01: prerequisite diagnostics and approval evidence | Pending |
| Lesson competencies | M12-L01, L02, L03, L06, L07, L08, L04, L05 (each prefixed M12-) | Pending |
| Conceptual/trace transfer | A01–A12 | Pending |
| Fresh implementation | B01–B04 | Pending |
| Full project acceptance | LOG-01–LOG-08 | Pending |
| Project artifacts and independent extension | G02: all §7.3 artifacts and extension evidence | Pending |
| Debugging and review | D01–D06 | Pending |
| Safety and reproducibility | S01–S06 | Pending |
| Independent defense | E01–E08 | Pending |
| Formative practice | G03: practice bank completed with corrected reasoning when available | Pending |
| Final decision/progression | G04: all required evidence verified, stage tracker updated and applicable progression policy checked | Pending |

G04 is recorded after verifying all other mandatory groups and the applicable approved progression requirements; it cannot be used to self-approve missing evidence. One passing artifact may support several IDs if it genuinely proves each, but an independent fresh task cannot be replaced by a reused guided example. Required evidence includes original attempts, remedial changes, actual checker outputs and performance measurements, not merely a signed checklist.

Optional enrichment: compare `itertools` recipes, investigate file-backed timing separately, add a bounded count-and-skip policy or repeat on another supported platform. These are not required for M12 completion and may be recorded as N/A with reason; optional success does not compensate for mandatory failure. Do not treat cross-platform optional work as proof of portability.

## 12. Learning-gap identification and reassessment

| Observed failure | Likely learning gap | Targeted revision / new proof |
|---|---|---|
| Iterator restarts unexpectedly or independent cursors interfere | State ownership / iteration contract | L01 and M10; implement a fresh iterable with two cursors and repeated exhaustion. |
| Construction consumes entire input or first item consumes too much | Deferred evaluation / hidden materialization | L02–L03; trace exact counters for a different filter and early stop. |
| Generator error vanishes or cleanup occurs only on deletion | Exception boundaries / generator lifecycle | L08 and M06; retain references and test consumer vs producer failure. |
| Failed second acquisition leaks first handle | Ownership / partial acquisition | L06–L07; force failure at a new acquisition position; verify reverse release. |
| `wraps` present but actual calls fail | Callable forwarding / binding | L04–L05 and M04/M11; use a fresh positional-only and keyword-only signature. |
| Checker passes but invalid input accepted | Static vs runtime distinction | M11.09 and L05; explicit validation and separate positive/negative tests. |
| Timer measures creation or memory results incomparable | Measurement boundary / benchmark design | L02/L04 and project §13; equal workloads, tracing and untraced time separately. |
| Tests pass despite deliberate defect | Weak oracle / test integrity | M09 and §8; reproduce defect, add independent oracle, verify mutation and restored suite. |
| Cannot explain or modify generated code | Independent skill gap | Rebuild smallest component without AI, then repeat transfer task with new constraints. |
| Unsafe diagnostics, paths or unlimited retention | Safety / validation / resource design | M06–M07, L08 and project §14; remediate then rerun safety and full gate. |
| Missing checker, template, input record or approved policy | Verification dependency, not proof of competency | Resolve dependency; preserve Blocked status until actual evidence is available. |

For every unsuccessful attempt, retain the original outcome and identify the smallest violated contract or missing prerequisite. Revisit the owning lesson, state the corrected prediction, write a new independent test or variation, repair the implementation, and verify the affected behavior. Rerun the complete project suite, static checks, measurements required by the project and full gate after remediation; check whether the change invalidated prior evidence. Do not simply turn an old status into Pass without a new dated result. Reassess failed conceptual/independent tasks with fresh inputs or constraints; do not merely reread solutions.

## 13. Final progression decision

Complete the following only after all assessment phases. A failed, blocked or pending mandatory criterion prevents completion; N/A is allowed only for genuine optional or out-of-scope items. A passing module is not a completed stage or a production certification.

- [ ] Admission and required supporting documents/approved standards verified (G01).
- [ ] All eight lesson evidence groups and A01–A12 passed independently.
- [ ] B01–B04 fresh implementations and defense passed.
- [ ] LOG-01–LOG-08, full project deliverables and independent extension passed (G02).
- [ ] D01–D06, S01–S06 and E01–E08 passed, including unchanged mutation tests, actual handle-state checks and actual static diagnostics.
- [ ] Formative practice completed with remediation (G03).
- [ ] Every required row has actual evidence; final reproduction, complete gate rerun where needed and applicable stage policy verified; update approved progress tracker (G04).

**Initial decision:** Pending — no learner evidence has been submitted in this document.

Record `Pass`, `Not complete (Fail/Pending)`, or `Not complete (Blocked)` with a short rationale, remaining items, evidence links and next assessment action. Progress to Module 13 — Advanced Python Data Model and Object Design only when the applicable completion and progression requirements have been met. Reuse verified iterable and context-management contracts there; deeper data-model mechanics remain in M13. Keep formal curriculum-file approval separate from learner competency: completing this Markdown file does not freeze it or certify your skill.
