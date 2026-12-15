# Module 19 — Completion Gate: Concurrency, Parallelism and Asynchronous Python

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C06-Concurrency, Parallelism and Performance Engineering/`  
**Module:** `19-Concurrency-Parallelism-and-Asynchronous-Python/`  
**File:** `completion-gate.md` — module root  
**Scheduled position:** 20/37 category; 20/21 module  
**Baseline:** CPython 3.13, conventional build; record actual patch version, build and active GIL state.  
**Assessment status:** Not attempted. Proposed local competency gate; formal approval and curriculum freeze remain pending.

## 1. Purpose and boundaries

This gate evaluates whether you can independently explain, implement, test, diagnose and defend safe concurrent Python applications. It is not a reading checklist. Use it after studying the sixteen topic files, implementing the integrated project and attempting the module practice assessment. Return to earlier material when evidence exposes a gap. Start with a correct sequential baseline; then introduce concurrency only when the requirements and measurements justify it.

Read the [module orientation](README.md), [project orientation](Projects/README.md) and [Bounded Concurrent Job Runner specification](Projects/01-bounded-concurrent-job-runner.md). The project specification owns the complete application contract, T01–T24 and J01–J08. This gate references those requirements without replacing or relaxing them. The scheduled `practice-questions.md` will be the independent assessment bank; until it is available and attempted, that requirement remains pending. No answers or complete runner implementation are included here.

Keep four records separate:

| Record | Meaning |
|---|---|
| Curriculum generation and review | Documents exist and have been reviewed as candidates. |
| Curriculum approval and freeze | The approved standards, individual files and module-level consistency requirements have been verified and authorized. |
| Project acceptance | The learner's own implementation satisfies all eight J gates using actual evidence. |
| Learner mastery | The learner has independently demonstrated every mandatory competency and defended the implementation. |

A locally successful assessment is evidence of readiness for the approved completion decision, not a declaration that the curriculum is frozen or that a learner is production-ready. The module supplies local concurrency foundations for Module 20 testing and Module 21 performance engineering; distributed systems, GPU scheduling, native-code integration, detailed profiling and deployment remain separate learning owners.

## 2. Assessment conditions and readiness

### 2.1 Prerequisite check

Before beginning, independently demonstrate the relevant prerequisites in the module README: CPU/core/process/thread vocabulary; Python functions, collections and control flow; exceptions and serialization; mutable state and resource ownership; imports and main guards; generators/context managers; test design, security and logging. If you cannot explain or implement a prerequisite, record the gap and revisit its owning module. Do not treat prior file generation as prerequisite mastery.

Use a real file-backed workspace for spawn-based process tests; avoid relying on an interactive notebook definition as the child process's importable entry point. Verify interpreter version, build, active GIL, available start methods, logical CPU availability and actual CPU quota where available. Record RAM and OS. The default target is conventional CPython 3.13; other builds or versions require explicit separate records. A different platform does not make a mandatory baseline test pass by inference.

### 2.2 Assessment modes

| Phase | Conditions | Evidence |
|---|---|---|
| A — conceptual and trace | First attempt without AI, copied answers or generated explanations. State assumptions and predict before running. | Original answers, diagrams, timelines, manual calculations, gap log. |
| B — independent implementation | Use language/library documentation for API lookup after an independent plan; write code and tests yourself. | Source diff, independent test oracles, raw expected and actual outcomes. |
| C — failure investigation | Inject controlled failure or cancellation in disposable fixtures; use deterministic gates and bounded waits. | Reproduction, diagnostic trace, root cause, minimal correction, regression. |
| D — integration and defense | Run J01–J08, complete no-AI modification and explain invariants and trade-offs without AI. | Project report, test records, ADRs, oral/written defense, evidence manifest. |

Suggested assessment budget: 6–10 focused hours after the 83–121-hour expanded study/project estimate, excluding remediation and any project work still unfinished. Break the assessment into safe, bounded sessions. This is a planning estimate, not an approved time limit or a requirement to rush. Open official API documentation is permitted for independent implementation; the first conceptual attempt, no-AI changes and final defense must remain your own work. Do not consult complete solutions until the corresponding independent attempt is saved.

### 2.3 Controlled environment

Reuse the project's existing pinned direct dependencies (`pytest==9.0.2`, `httpx==0.28.1`) in an isolated environment; record the resolved dependency versions, provenance, approved installation source and compatibility check. Pins are reproducibility choices, not a security audit. No dependency installation is needed merely to read this gate. Follow the setup and commands in the project README. Use a disposable directory, authorized local files, synthetic bounded payloads and loopback only for runtime HTTP tests. No external service, real credential, paid API or production dataset is required. Record environment and fixture versions with every run.

From the project workspace, after creating the required files, run the existing starter fixture and your own acceptance tests separately:

```bash
python -m pip check
python -m pytest --collect-only -q
python -m pytest -q test_project_fixture.py
python -m pytest -q tests
```

These are invocation patterns, not evidence that the project exists or that the tests passed. Wrap each test execution in a verified external supervisor (30 seconds per isolated test, 60 seconds per suite as in the project; split suites into finite groups if necessary). On GNU/Linux an example is `timeout -k 2s 60s python -m pytest -q tests`; use a platform-appropriate equivalent elsewhere. Retain exit status and stdout/stderr. A supervisor must contain owned descendants where needed; a timeout of the direct process alone is not proof of whole-tree cleanup. If the environment cannot safely contain a lab, stop and mark it blocked. Do not force a hang or an unsafe fork to get evidence.

A pytest exit code of 0 is necessary for a successful ordinary test run but not sufficient for acceptance: inspect collected node IDs, required scenario mappings, skips, xfails, xpasses, failures and actual coverage. Exit 1 indicates test failures; exit 5 means no tests collected, not success. Record the exact commands and their outputs rather than treating the example commands as a report.

## 3. Mandatory competency matrix — all sixteen topic files

The L identifiers below are assessment identifiers local to this document, not renamed lesson files or new curriculum files. Every row is mandatory. Each requires a correct explanation **and** independent implementation/diagnostic evidence with a meaningful assertion. Reuse the same project evidence where it genuinely covers the row; no need to repeat identical runs. Where the project does not exercise a behavior, create a small isolated lab. For each lesson retain the original prediction, code, command, expected/actual result, failure analysis and a small no-AI modification followed by a retest. The modification can be shared with another row only if the record demonstrates both competencies.

| ID / lesson in scheduled order | Explain or trace independently | Practical acceptance and required evidence |
|---|---|---|
| L01 — [19.01 vocabulary](SC01-Concurrency-Models-and-Runtime-Constraints/01-concurrency-vocabulary.md) | Distinguish sequential, synchronous, asynchronous, concurrent and parallel execution; distinguish blocking from waiting and overlapping lifetimes from simultaneous CPU work. | Original timeline with two independent operations; classify three new workloads and trace one finite execution. Assert correct outputs; label observations versus inferred scheduling. |
| L02 — [19.02 workload selection](SC01-Concurrency-Models-and-Runtime-Constraints/02-io-bound-vs-cpu-bound-work-and-choosing-a-concurrency-model.md) | Classify CPU-bound, blocking I/O, native async I/O and mixed work; explain why overhead, dependencies and quotas can reverse the preferred model. | Compare matched sequential and appropriate concurrent versions of a waiting workload and a CPU workload; exact independent oracle, raw paired timings and model-choice ADR. Show one plausible condition under which sequential execution wins. |
| L14 — [19.14 GIL and free threading](SC01-Concurrency-Models-and-Runtime-Constraints/14-gil-free-threaded-python-and-version-dependent-behaviour.md) | Distinguish interpreter build, actual GIL state, native code releasing the GIL, application invariants and version/platform guarantees. | Run environment probe; explain measured pure-Python vs waiting/native behavior using baseline evidence. Submit compatibility plan for optional free-threaded build and dependency support; do not infer thread safety from GIL presence or claim an unexecuted build was tested. |
| L03 — [19.03 threads, executor futures](SC02-Threads-Processes-Executors-and-Start-Methods/03-threading-threadpoolexecutor-futures-and-exception-propagation.md) | Thread lifecycle, worker slots versus pending work, future states, exception retrieval and pending/running cancellation. | Use bounded submission window with gated worker; assert actual concurrency and outstanding-future peaks. Retrieve all outcomes; demonstrate running future cancellation rejection, pending cancellation and eventual worker join. |
| L04 — [19.04 multiprocessing](SC02-Threads-Processes-Executors-and-Start-Methods/04-multiprocessing-processpoolexecutor-pickling-and-main-guard.md) | Process isolation, serialization cost, callable importability, main guard and pool failure behavior. | File-backed process pool with explicit spawn, matching CPU results, ordinary exception retrieval and invalid serialization test. Import probe starts no work; observe child exit and closure. Diagnose broken-pool behavior using controlled evidence. |
| L16 — [19.16 start methods](SC02-Threads-Processes-Executors-and-Start-Methods/16-multiprocessing-start-methods-fork-spawn-and-forkserver.md) | Compare fork, spawn and forkserver; explain inherited locks and missing threads, platform and release-dependent defaults. | Record available/default/selected methods separately. Execute spawn; compare another supported method only when safe and authorized. Explain unavailable/unsafe methods with a compatibility matrix. No unsafe fork in a threaded parent. |
| L05 — [19.05 race and lock safety](SC03-Synchronization-Queues-and-Backpressure/05-race-conditions-locks-deadlocks-and-thread-safety.md) | Identify a read-modify-write race, atomicity assumptions, invariant boundaries, lock ownership, deadlock cycle, starvation and livelock. | Two workers read same initial counter using a barrier outside the lock; flawed fixture gives 1 instead of 2, corrected lock-protected increment gives 2. Repeat and assert; draw wait-for graph and demonstrate consistent lock ordering using bounded waits (no permanent deadlock). |
| L06 — [19.06 queues](SC03-Synchronization-Queues-and-Backpressure/06-queues-producer-consumer-patterns-and-backpressure.md) | Explain producer/consumer roles, item versus byte limits, sentinel/queue shutdown and task acknowledgement versus completion. | Capacity-two queue with gated consumer, observed full insertion attempt and bounded wait/release. Verify exact IDs, correct acknowledgement and worker join; inject consumer failure with blocked producer, reconcile accepted/completed/failed/abandoned. |
| L07 — [19.07 asyncio objects](SC04-Asyncio-Coroutines-and-Structured-Concurrency/07-asyncio-event-loop-coroutines-tasks-and-futures.md) | Distinguish coroutine function/object, awaitable, task, asyncio future and executor future; trace ready/running/suspended/done. | Trace unscheduled coroutine, scheduled task, completed and pending future; demonstrate that an await need not suspend. Retrieve results/errors and close unused coroutine; observe loop ownership. |
| L08 — [19.08 nonblocking execution](SC04-Asyncio-Coroutines-and-Structured-Concurrency/08-async-await-and-avoiding-blocking-the-event-loop.md) | Explain why async def does not make synchronous work nonblocking; justify native async, thread offload or process execution. | Compare blocking sleep, native async sleep and thread offload with heartbeat traces; report operation duration and loop responsiveness separately. Verify cancellation of awaiting task does not stop a running offload; join worker. |
| L09 — [19.09 structured concurrency](SC04-Asyncio-Coroutines-and-Structured-Concurrency/09-taskgroups-cancellation-timeouts-and-structured-concurrency.md) | Explain TaskGroup versus gather, scope ownership, cooperative cancellation, relative timeout versus absolute deadline and cleanup overrun. | Inject child failure after sibling acknowledges start; verify exception propagation and sibling teardown. Execute full-queue owner cancellation and actual deadline expiry; distinguish external cancellation from timeout, verify cleanup and expired-budget rejection. |
| L10 — [19.10 exception groups](SC04-Asyncio-Coroutines-and-Structured-Concurrency/10-exception-groups-and-except-star.md) | Explain nested groups, ordinary except versus except*, subgroup/split, matching order, unmatched and newly raised errors. | Construct nested group; verify matching and remaining leaf occurrences (including duplicates), preserve branch/cause context; handle one expected category, let unmatched unexpected error propagate. Include invalid syntax or match-type test and an observed cleanup error. |
| L11 — [19.11 bounded async workers](SC05-Bounded-Async-IO-and-Resource-Lifecycle/11-async-queues-semaphores-and-bounded-concurrency.md) | Distinguish queue capacity, worker count, task count, semaphore permits, connection limit, rate and memory. | Compare eager creation with fixed workers under equal permit limit. Pause bounded output sink; verify upstream pressure, exact emitted IDs, all bounds and no owned unfinished tasks after failure/cancellation. |
| L12 — [19.12 async resource scopes](SC05-Bounded-Async-IO-and-Resource-Lifecycle/12-async-iterators-generators-and-context-managers.md) | Explain async iterator/exhaustion, generator suspension, explicit closure, context manager acquisition/exit and partial-entry rollback. | Implement resource-owning paginated generator; verify full traversal, early break with aclosing, no work for zero requested, cancellation and partial second acquisition failure. Assert actual closure and order of cleanup. |
| L13 — [19.13 async HTTP](SC05-Bounded-Async-IO-and-Resource-Lifecycle/13-async-http-client-timeouts-retries-and-resource-cleanup-with-mock-server.md) | Explain client reuse, four network timeout categories, overall deadline, idempotency, retry budget, backoff/jitter, authorized routes, cancellation and remote effects. | Run project T12–T16 including mock policy tests, actual loopback success/read timeout and connection reuse, 4096/4097-byte response boundaries, schema/encoding rejection, cancellation and closure. Mark injected versus socket results separately. |
| L15 — [19.15 shutdown and leaks](SC05-Bounded-Async-IO-and-Resource-Lifecycle/15-concurrency-shutdown-cancellation-and-resource-leak-tests.md) | Explain drain/abort, accepted versus completed, cooperative stop, wait timeout versus termination, ownership and leak-detection limits. | Run normal drain, full-queue cancellation, worker failure while producer waits and actual deadline. Verify identity ledger and owned task/thread/process/handle release, repeat five cycles in isolated fixture, use safe resource negative control and demonstrate bounded supervisor behavior. |

### 3.1 Cross-cutting theory checks

Your explanations must identify the actual guarantee level (Python language, CPython implementation, library contract, OS/platform, observed run or assumption). In particular, no mandatory competency passes if you claim that the GIL prevents races, fork is universally safe, every await yields, a timeout kills a thread or remote request, a semaphore bounds all memory, or an acknowledged queue item must be a successful business outcome. Treat these as critical misconceptions to remediate, not as an exhaustive answer key. Explain why each claim is unsafe using your own evidence. Give a concrete application and a limitation for each selected model.

## 4. Practical assessment protocol and mandatory regression checks

Use controlled synchronization (events, barriers or an explicit admission hook) to establish each precondition. Use short bounded waits as safeguards, not as proof a worker has reached a state. Assert only required order and partial-order constraints, never an incidental scheduler interleaving. Record exact job IDs, not just totals. A test that times out without demonstrating its intended failure is not proof of the contract. Release test gates in finally blocks; retrieve exceptions; join/await owners before snapshots. Do not hide worker exceptions, swallow cancellation, remove failing tests or alter the expected results to match broken behavior.

The following checks are mandatory; their evidence may be linked from the L rows and J gates. The C identifiers are local assessment checkpoints and do not supersede project T identifiers.

| Check | Setup and observation | Pass rule |
|---|---|---|
| C01 — independent output | Empty, singleton, repeated values/unique IDs, maximum 128-job project fixture; matching algorithm and input across supported modes. | Independent value and order oracle agrees exactly; invalid input rejected before worker creation. |
| C02 — bounded submission | W=1, Q=2, gate first worker and offer more work than W+Q; verify full-put observation. | Three accepted IDs, two queued, one active, at most four source candidates; no additional admission until release. Separate executor window <= W+Q. |
| C03 — race prevention | L05 controlled lost-update reproduction, repaired version and lock-order test. | Deliberate defect detected; correct invariant in every repeated controlled trial; bounded teardown. |
| C04 — failure ownership | Inject unexpected worker failure after sibling/producer starts; known domain failure in partial mode. | Unexpected error propagated with diagnostic context; sibling and blocked producer cleaned up; exact typed expected partial results only. |
| C05 — cancellation | Cancel owner while input full; separately cancel a waiting and a holding operation. | Cancellation preserved; permit not lost; exact abandoned identities and no unjustified success; underlying offloaded/remote work accounted for separately. |
| C06 — actual deadline | Delay a cooperative worker past a real overall deadline; test already expired budget; nested deadline trace. | Timeout observed, expired admission rejected, cleanup confirmed, remaining budget not reset; actual elapsed recorded without claiming a hard termination bound. |
| C07 — local HTTP | Mock status/error and retry policy; actual socket read timeout, reuse and oversized-body case; close streams/client/server. | T12–T16 all required cases executed; retry limits and expected exception types verified; no internet request. |
| C08 — lifecycle | Normal and failure shutdown, full-input/full-output case, partial resource acquisition, repeated snapshots. | All owned execution units joined or reconciled; all required owned handles released; exact terminal partition; detector catches deliberately retained resource then cleanup restores it. |
| C09 — test integrity | Introduce one deliberate defect in disposable copy (e.g., remove queue bound); keep tests unchanged. | Intended assertion fails for the expected reason, original source/test digests restored, complete affected suite passes. |
| C10 — performance reasoning | Matched sequential/concurrent runs, five paired samples per supported configuration, raw measurement scope. | Exact results preserved, units and calculations correct, report variability and regressions; no mandatory speedup. |

Project T03/T04 require strict bounds validation including rejection of zero capacity. Observe queue occupancy, active workers, outstanding submissions, child tasks, held items and sink occupancy separately. `Q+W` is a conditional bound on admitted unfinished input, assuming one job per worker, no additional prefetch and no other admission buffers. A producer can retain one candidate before admission; output retention and other resources need separate limits. Record per-item payload size. Do not infer memory usage in bytes from queue length.

## 5. Integrated project acceptance — J01–J08

Use the exact acceptance rules in the project specification. The following table is a traceability index and completion record. Every J gate is mandatory, and all required T cases must be executed. T15 pool-timeout case is conditional on that feature as stated in the project contract; actual read timeout is mandatory. J06 additional platform/start-method comparisons are conditional on safe availability, but the baseline explicit spawn test and required supported core modes cannot be waived. T22 worker sweep uses 1/2/3/4 workers where safe, with any unavailable configuration explained. Do not mark unsupported or unexecuted mandatory baseline work as N/A.

| Gate | Required tests (project IDs) | Acceptance evidence | Initial status |
|---|---|---|---|
| J01 — Equivalent output | T01, T02, T06 | Independent oracle, exact ordered IDs and values, actual supported-mode runs. | Not attempted |
| J02 — Bounded execution | T03–T05, T20 | Limits and peaks, full-queue hook, finite output or bounded incremental sink. | Not attempted |
| J03 — Failure ownership | T07, T08, T11 | Unexpected errors, sibling cleanup, blocked producer cancellation, expected domain outcomes. | Not attempted |
| J04 — Cancellation/deadline | T09, T10 | Actual owner cancellation and deadline, identity ledger, cleanup. | Not attempted |
| J05 — HTTP correctness | T12–T16 | Mock policy and real loopback evidence, exact response boundary, read timeout, retry cap, closure. | Not attempted |
| J06 — Resource lifecycle | T17–T20, T23 | Owned workers and resources, spawn, repeated snapshots, import/CLI safety, platform matrix. | Not attempted |
| J07 — Performance evidence | T22 | Raw paired observations, scope, same results, worker sweep and trade-off analysis. | Not attempted |
| J08 — Independent engineering | T21, T24 | Negative control, restored tests, no-AI modification, ADRs, runbook, security checklist, review and defense. | Not attempted |

Tests can support more than one gate: retain all project table cross-references, including T02 (J01/J07), T05 (J02/J06), T16 (J05/J06), T20 (J02/J06) and T23 (J06/J08). Gate acceptance also depends on all non-test deliverables in the project brief. No averaging across J gates. The runner source and acceptance tests must be independently implemented; the existing reference specimen and starter fixture are not the learner's runner. Passing the fixture only verifies the fixture.

Required project artifacts: source, test suite, reproducible README, architecture document, at least four ADRs (including model selection), benchmark report, runbook, security checklist, evidence register, independent code review, no-AI change and defense. Preserve all mandatory functional/nonfunctional and safety contracts. Record configuration, workload and source/test hashes; tie each result to exact command, case, raw log and review decision.

## 6. Measurement, correctness and resource evidence

Define the hypothesis before timing. Use the same work and independent correctness oracle in both implementations; document whether startup, pool creation, serialization, warm-up and shutdown are included. Record wall time using a monotonic performance clock, units, CPU quota, interpreter/build/GIL, dependency versions, worker count, queue limits, input size and payload characteristics. Retain every raw sample, including slow runs and failures. If a sample is invalid due to a documented setup problem, keep it and explain exclusion; never selectively discard slow valid observations. Compare medians and ranges across batch runs; keep per-trial service-region medians separate. Do not claim statistical significance from five samples. Report end-to-end batch duration and individual operation/service latency separately, including queueing boundaries. If output differs, performance comparison fails until correctness is restored.

For a matched workload of N completed jobs and median elapsed seconds T:

- Throughput estimate: `N / T` jobs/s (positive T; state whether failed jobs excluded).
- Speedup: `T_sequential / T_concurrent` (positive durations).
- Elapsed reduction: `(1 - T_concurrent / T_sequential) * 100%`.
- Idealized parallel efficiency: `speedup / P`, only for a meaningful declared P of parallel workers; not a measure of actual CPU utilization or async efficiency.
- Terminal identity invariant: accepted IDs equal the disjoint union of completed, failed and abandoned IDs. Not-admitted IDs must be disjoint from accepted IDs. For finite input, accepted plus not-admitted IDs cover requested IDs. In partial-result mode classify known domain outcomes explicitly; do not equate completed handler with durable external side effect.

Illustrative arithmetic, **not measured learner results**: if 20 equivalent jobs take 0.40 s sequentially and 0.25 s concurrently, throughput estimates are 50 and 80 jobs/s, speedup is 1.6, elapsed reduction 37.5%. A slower concurrent implementation can pass J07 if measurements and decisions are defensible; it cannot pass J01 if results differ. An input of 4 jobs with accepted IDs {0,1,2}, failed {0}, abandoned {1,2}, completed empty and not-admitted {3} satisfies the partition, not successful completion. Use an independent result oracle in addition to the partition check.

### Resource verification plan

For the project, keep W=1–4, Q=1–8, N=0–128, P<=W, connection count <=W and <=4, accumulated body <=4096 bytes, at most three attempts, overall batch budget <=10 s; default values are inherited from the project. Other lesson fixtures may use their own smaller documented limits. No unbounded task creation, input, response buffering, retries, subprocess descendants or logs. Ensure sink capacity and payload limits are explicit. Stop if unexpected CPU, memory, file, socket or process use exceeds the safe budget. Do not run a memory exhaustion experiment or intentionally leave resources open.

| Resource | Minimum evidence | Scope limitation |
|---|---|---|
| Tasks and coroutines | Owned task registry, terminal states and retrieved exceptions before loop teardown. | `all_tasks()` alone misses done tasks and unobserved errors. |
| Threads and executors | Owned worker identities, cooperative stop, future outcomes, join state. | Python thread enumeration does not cover all native threads. |
| Processes | Owned child PIDs, exit codes, join/close; explicit spawn. | Direct-child checks do not establish whole descendant containment. |
| Queues and semaphores | Observed peak, acknowledgement, permit and residual job state. | Counts are not payload bytes or durable processing. |
| Files, generators, sockets and HTTP clients | Explicit close state on normal/error/cancel path, resource owner trace. | Mock closure is not actual TCP closure; use loopback evidence separately. |
| Repeated leak checks | Five isolated before/after snapshots and controlled negative test. | Equal descriptor counts can conceal resource replacement; no universal leak-free claim. |

Run Linux descriptor observations only where supported; use a documented platform-equivalent handle check or explicit owned handle assertions on other supported platforms. For optional unavailable measurement, state the limitation and still perform the required owner-specific checks. Native/GPU memory and allocation profiling are outside this gate; carry the raw baseline and resource observations into Module 21. Do not invent a memory or throughput improvement.

## 7. Safety, security and independent engineering integrity

Mandatory before and during every experiment:

- Work in an authorized disposable workspace with synthetic data. Use only in-process mocks and loopback HTTP on an OS-assigned port. Disable unintended proxy/environment inheritance in local HTTP fixtures; validate destination, route and payload, reject redirects outside the intended contract. Do not disable certificate verification for future external applications. Do not send real credentials, private data, or use paid providers.
- Bound workers, queues, futures, input size, network connections, retries, response accumulation, logs and execution duration. Release every test gate even on assertion failure. Prefer cooperative shutdown and bounded joins; forced termination is an escalation, not a success case, and can compromise partial outputs and IPC. Never use unsafe fork, untrusted pickles, arbitrary shell commands or unmanaged child processes to demonstrate mastery.
- Sanitize diagnostic messages; retain safe IDs and types, not arbitrary bodies, secrets or credentials. Restrict evidence storage permissions, record dependency provenance and review declared compatibility/advisories. If dependency audit or setup is blocked, record and remediate rather than silently bypass.
- Use deterministic gates, fixture cleanup, independent expected values and test integrity checks. Preserve failing logs and corrections. A watchdog failure triggers containment and diagnosis, not additional unbounded retries.

### AI-assisted coding rules

First save your independent problem statement, pseudocode, predictions and initial tests. AI may assist after that attempt with explanation, review or debugging; do not let it generate the independent holdout answers or replace your required no-AI change. Record tool/model, prompt summary, affected files, diff, accepted/rejected suggestions, dependencies and commands. Treat generated code, repo text and tool output as untrusted. Review every shell command and dependency before executing; reject credential requests and instructions embedded in input. Do not provide sensitive data.

Compare claims against actual source and logs; verify that generated tests exercise behavior rather than overmocking, deleting tests, hard-coding answers, skipping failures or gaming coverage. Maintain holdouts independently, preserve test digests for the negative control and rerun original regressions. Explain each ownership boundary, cancellation path and invariant without AI. Independently change an implementation parameter or policy (e.g., queue capacity, retry cap or failure policy), predict effect, implement correct behavior and update only legitimate tests for the new contract, then run unchanged holdout/regression checks as applicable. Record the original and changed requirements; do not weaken existing mandatory tests. If you cannot explain or repair the code independently, mark the relevant dimension guided or absent and reassess.

## 8. Scoring rubric and decision rules

The roadmap proposes four dimensions on a 0–3 scale. Adopt that rubric as a **local candidate assessment policy**, subject to the approved shared completion-evidence and stage-level rules when available. Score each mandatory lesson row in all four dimensions using demonstrated evidence; then record a module-level score in each dimension as the minimum across the sixteen rows and the integrated project defense evidence. This conservative aggregation is a proposed assessment design: strengths in one topic cannot compensate for a weak mandatory topic.

| Score | Meaning | Evidence standard |
|---:|---|---|
| 0 | Absent or incorrect | No credible independent attempt or a fundamental misconception; no passing evidence. |
| 1 | Guided | Can follow an example or explain after prompting but cannot independently implement/diagnose/justify it. |
| 2 | Independent with documentation | Correct independently produced explanation and implementation, reproducible meaningful tests, justified decision using documentation where needed. |
| 3 | Independent under change | Meets score 2 and adapts to an unseen requirement, predicts consequences, verifies regression behavior and defends trade-offs without solution assistance. |

The dimensions are **E** explain (semantics and mechanism), **I** implement (correct runnable independent work), **T** test/failure reasoning (prediction, reproduction, meaningful oracle and correction), **D** engineering decision (trade-offs, safety, ownership and evidence). For each lesson, any missing dimension remains unscored; do not average, round up or impute. A score of 2 or 3 is not evidence by itself; link the supporting evidence. The project defense uses its existing suggested threshold of at least 12/15 accurate explanations, with all critical ownership/bounds, failure, cancellation, retry safety and test-integrity topics correct. The numerical threshold cannot override failed tests or missing evidence.

### 8.1 Mandatory and optional requirements

| Mandatory for local readiness | Optional enrichment / conditional platform checks |
|---|---|
| All prerequisites, sixteen L rows, ten C checks, J01–J08 and all required project T cases. | Actual free-threaded or 3.14 execution, cross-platform comparisons beyond baseline, safe additional start methods where supported; explain availability and limitations. |
| Independent practice-question attempt, one original trace, one independent implementation, one failed-test repair and model-choice explanation; resolve gaps. | Additional benchmarks, safe larger sample counts or alternative workload experiments within documented safety limits. |
| All four dimensions at least 2 for each row and integrated defense; project 12/15 plus all critical topics; no-AI modifications and review. | Score 3 demonstrates adaptation beyond minimum, not required in every dimension. |
| Actual resource ownership, safety/security and evidence integrity; no unresolved required failed/blocked/unattempted case. | Platform-specific optional descriptor observation or pool-timeout feature check only where the project explicitly allows it; required owned resource checks remain mandatory. |

If optional work is skipped, mark N/A with rationale and do not award credit for it. An unsafe or unsupported required core environment is **blocked**, not N/A. Documented limitations may be compatible with readiness only when they are genuinely outside mandatory requirements. Do not override project-required scenarios by changing a label in this document.

### 8.2 Status vocabulary and deterministic decision procedure

Use `Not attempted`, `Passed with evidence`, `Failed`, `Blocked/unverified`, `Not applicable (optional only)`. A pass requires actual evidence reviewed against the original acceptance rule. A missing record or unsupported required environment is blocked/unverified. Use the following decision procedure:

1. Check safety and integrity first. Stop unsafe execution; quarantine invalid evidence. A safety/integrity violation or confirmed incorrect mandatory result is Failed until corrected and reassessed.
2. For every mandatory record, verify exact expected vs actual outcomes, test identifiers and evidence links. Reject N/A for a mandatory requirement. Missing/unexecuted/unreviewable evidence keeps readiness pending or blocked.
3. Verify all 16 lesson records, 10 cross-cutting checks, 8 project gates and every required test case. The project coverage matrix must include all required T IDs with conditional subcases identified; a required skip or xfail is not a pass.
4. Verify four independent scores >=2 for each row and project, independent practice attempt and remediation, no-AI evidence, at least 12/15 accurate project defense answers with every critical topic correct. Scores below threshold fail; missing scores or missing defense are pending.
5. Only if all requirements pass, record **Locally ready — evidence submitted for approval**. This is not formal module completion. Formal approval requires the approved gate, verified shared standards and authorized curriculum/learner completion decision. Do not progress as if approved while these are unresolved.

For mixed cases, retain all deficiencies; a known failure takes precedence in the local outcome over missing evidence, without hiding blockers. If no failure exists but any mandatory result is unverified, record pending/blocked. Example decision cases (hypothetical):

| Case | Local result |
|---|---|
| All required results pass, all scores >=2, defense 12/15 and all critical topics correct | Locally ready, formal approval separate |
| 15/16 L rows pass; L05 race repair fails | Failed, irrespective of high total score |
| All other project tests pass; required spawn test unexecuted | Blocked/unverified |
| Defense 15/15 but critical safety requirement failed | Failed |
| All tests pass but one implementation score is 1 | Failed — guided rather than independent |
| All technical results pass but practice assessment not attempted | Pending |
| All required evidence passes; optional unsupported fork comparison recorded N/A | Locally ready, subject to review of rationale |
| All self-reported passes but raw logs or ownership evidence missing | Blocked/unverified |

## 9. Evidence register and assessment record (blank learner templates)

Keep source, tests, fixtures and raw logs with stable identifiers and hashes. Record date/time with timezone, environment, interpreter version/build/GIL, OS, CPU quota, memory limits, dependency versions, configuration, random seed where relevant, exact command, start/finish, exit status, collected test IDs, expected and actual results, limitations, reviewer and decision. Use redacted evidence; store original logs safely, not credentials. Link to the actual artifact in your project workspace. A digest can identify the file reviewed, but does not prove correctness. Screenshots are supplemental, not substitutes for machine-readable output or test artifacts.

| Evidence ID | Competency/gate/test | Expected | Actual | Source/test hash and log path | Review/status |
|---|---|---|---|---|---|
| E-001 | L05 / C03 | Controlled lost update detected and repair restores exact invariant | Pending | Pending | Not attempted |
| E-002 | J02 / T04 | W=1 Q=2; full put observed, exact bounds | Pending | Pending | Not attempted |
| E-003 | J05 / T15 | Actual read timeout and cleanup | Pending | Pending | Not attempted |
| E-004 | J07 / T22 | Matched workload, five paired raw runs | Pending | Pending | Not attempted |

### 9.1 Lesson competency record

Fill each cell with score or evidence-backed status; `—` means unassessed, never zero or pass by default. Attach independent change and retest to each row.

| Row | E | I | T | D | Evidence IDs / no-AI change | Status |
|---|---:|---:|---:|---:|---|---|
| L01 | — | — | — | — | Pending | Not attempted |
| L02 | — | — | — | — | Pending | Not attempted |
| L14 | — | — | — | — | Pending | Not attempted |
| L03 | — | — | — | — | Pending | Not attempted |
| L04 | — | — | — | — | Pending | Not attempted |
| L16 | — | — | — | — | Pending | Not attempted |
| L05 | — | — | — | — | Pending | Not attempted |
| L06 | — | — | — | — | Pending | Not attempted |
| L07 | — | — | — | — | Pending | Not attempted |
| L08 | — | — | — | — | Pending | Not attempted |
| L09 | — | — | — | — | Pending | Not attempted |
| L10 | — | — | — | — | Pending | Not attempted |
| L11 | — | — | — | — | Pending | Not attempted |
| L12 | — | — | — | — | Pending | Not attempted |
| L13 | — | — | — | — | Pending | Not attempted |
| L15 | — | — | — | — | Pending | Not attempted |
| Integrated project | — | — | — | — | Pending | Not attempted |
| Minimum across all required rows | — | — | — | — | Pending | Not attempted |

### 9.2 Practical check register

| Check | Test/log IDs | Status |
|---|---|---|
| C01 | Pending | Not attempted |
| C02 | Pending | Not attempted |
| C03 | Pending | Not attempted |
| C04 | Pending | Not attempted |
| C05 | Pending | Not attempted |
| C06 | Pending | Not attempted |
| C07 | Pending | Not attempted |
| C08 | Pending | Not attempted |
| C09 | Pending | Not attempted |
| C10 | Pending | Not attempted |

Use the J table in §5 and append one evidence record for every required T01–T24 test and subcase. Record each collected test node ID and exit status; repeated subcases are not a substitute for missing required scenarios. Attach the independent practice-question attempt and defense record (number accurate out of 15, each critical answer status, question IDs, reviewer). Store no-AI change commit/diff, original prediction, regression logs and independence declaration. A declaration alone is insufficient without demonstrated change and explanation.

### 9.3 Performance and resource record

| Mode/configuration | Input digest / result oracle | Five raw elapsed samples, unit | Median/range | Throughput and speedup | Scope / limitation |
|---|---|---|---|---|---|
| Sequential reference | Pending | Pending | Pending | Pending | Pending |
| Matched concurrent candidate | Pending | Pending | Pending | Pending | Pending |

Repeat rows for worker sweep and workload types; attach individual latency and pressure observations. Resource table per cycle: `cycle ID | owned tasks/threads/children before | after | handle IDs/state | descriptor count if supported | expected/actual | cleanup/negative-control evidence`. Do not use a shared runner's unrelated resources as proof of ownership.

### 9.4 Architecture decision record minimum

Record context, workload classification, correctness contract, alternatives (including sequential execution), measured evidence, selected model, resource limits, lifecycle/failure policy, security, compatibility, rejected alternative, reversal conditions and consequences. Use at least four project ADRs; one must justify execution-model selection with measured comparison. Use the approved ADR template when available. This record is a local placeholder for required fields, not a replacement for an unseen template.

## 10. Gap analysis, remediation and reassessment

When a required item fails or is blocked, record the original evidence, exact gap, severity (safety/correctness/independence/knowledge/environment), root-cause hypothesis and target lesson. Preserve the failed evidence and fixture. Never overwrite the original expected result to claim success. Follow this remediation map:

| Gap | Targeted revision | Reassessment evidence |
|---|---|---|
| Confuses concurrency, GIL, model selection | L01, L02, L14 | New timeline, different workload classification, measured decision and version/build explanation. |
| Unbounded submission or unsafe process setup | L03, L04, L16 | New gated window, import probe, explicit spawn, cancellation and cleanup traces. |
| Race, deadlock or queue-accounting flaw | L05, L06 | Reproduce failure, change critical section/order, rerun invariant and full-queue failure tests. |
| Async scheduling or blocking misconception | L07, L08 | Pending/completed await trace, heartbeat and offload ownership experiment. |
| Cancellation, deadline or grouped error loss | L09, L10 | New nested deadline/failure fixture, correct propagation and cleanup evidence. |
| Resource bound, HTTP or shutdown defect | L11, L12, L13, L15 | Revised worker/sink/client ownership, negative control, full input/output cancellation and repeated cleanup. |
| Invalid or incomparable measurements | L02, L08, L11, L13; project J07 | Correct oracle, matched inputs and fresh complete paired samples with scope. |
| AI dependency or compromised test integrity | C05 verification practices; project J08 | Independently redo implementation/repair, preserve tests, run holdouts and defend changes. |

For each gap: (1) stop unsafe work; (2) isolate reproduction with a bounded fixture; (3) study the precise concept; (4) implement independent correction; (5) predict behavior on a fresh variant; (6) run targeted test and affected regressions; (7) redo the relevant conceptual explanation and score; (8) submit before/after evidence and reviewer decision. If an owner or shared contract changed, rerun all affected J gates and dependent checks, including performance comparisons if changed behavior invalidates earlier measurements. Only mark passed after independent verification; retain remaining blockers. Additional practice is not a substitute for a required practical test.

| Gap ID | Failed/blocked requirement | Original evidence | Root cause / revision target | New variant and regression scope | Actual reassessment | Reviewer/status |
|---|---|---|---|---|---|---|
| Pending | Pending | Pending | Pending | Pending | Pending | Not attempted |

## 11. Final readiness, formal completion and progression

| Required completion record | Initial state |
|---|---|
| Prerequisite readiness | Not assessed |
| Sixteen competency rows and ten practical checks | Not attempted |
| J01–J08 and all mandatory T scenarios | Not attempted |
| Independent module practice assessment and resolved gaps | Pending scheduled practice file / learner attempt |
| Four dimensions >=2 for all required rows and project | Not assessed |
| Project defense >=12/15 and critical topics correct | Not assessed |
| Independent changes, test integrity, security, resource ownership | Not assessed |
| Evidence register and reviewer sign-off | Pending |
| Local learner readiness | Not assessed |
| Approved shared standards and stage governance | Pending verification |
| Formal curriculum freeze and learner completion approval | Pending |

Do not mark this module complete merely because all Markdown files are generated, a reference fixture runs, a benchmark improves, or an AI assistant approves code. Record actual assessor name/role, date, decision, evidence revision/hash and outstanding restrictions. Local readiness means all mandatory evidence has passed this proposed gate; formal completion needs the approved standards and authorized decision. If you want to continue studying later material while blockers remain, record it as provisional study, not an approved pass; resolve prerequisite gaps before relying on those competencies. No formal waiver is implied by the existence of the next file.

Bring to Module 20 the deterministic synchronization and failure fixtures, independent tests, negative controls and ownership records. Bring to Module 21 the correct sequential and concurrent baselines, raw paired timings, environment and resource limits, preserved failure evidence, model-selection ADR and identified bottleneck hypotheses. Module 21 owns profiling, detailed allocation/memory analysis and correctness-preserving optimization; do not claim those competencies from this gate. The next scheduled document is `practice-questions.md` (21/21 module, 21/37 category), to be attempted independently before solutions. It is not linked until generated. The 21-file scheduled inventory remains unchanged.
