# Module 19 — Projects

**Project orientation and navigation | CPython 3.13 | Stage 1 — Programming & Computational Thinking**

This directory contains the independent integrated practice project for Module 19, Concurrency, Parallelism and Asynchronous Python. Start here to plan the work, then use the project brief as the implementation contract. The project is a finite local job runner, not a deployed service or an already implemented repository. Reading these documents, running starter tests or reproducing a reference specimen does not establish project acceptance or learner mastery.

## 1. Project index and scope

| Project | Purpose | Entry point |
|---|---|---|
| 01 — Bounded Concurrent Job Runner | Build and independently verify bounded sequential, threaded, process and asynchronous execution, then adapt it to local HTTP. | [Project specification](01-bounded-concurrent-job-runner.md) |

Use the specification for functional requirements F01–F14, configuration contracts, starter fixtures, M0–M6, test cases T01–T24, J01–J08 and submission requirements. If a summary here seems ambiguous, consult the exact contract in that document before implementing. Do not substitute this index for the application README you will write in your own workspace.

**Learning outcomes.** You should be able to justify execution-model choices from measured workloads; implement independently bounded admission and resource ownership; preserve exact results and job identity; propagate failures, deadlines and cancellation; demonstrate safe shutdown and repeatable resource observations; and defend performance claims using comparable raw measurements. These are transferable foundations for ingestion, inference preprocessing, retrieval and local API orchestration, not evidence of distributed or production AI infrastructure competence.

**Estimated implementation effort:** 12–18 hours, as proposed in the project brief; prerequisite remediation and debugging can extend this. Complete one milestone before starting the next.

## 2. Prerequisites and reading sequence

Follow the scheduled order, not numeric filename order. The links assume the original directory tree; if you downloaded flat Markdown files, place them in the listed subdirectories first. These are already assigned lessons, not additional projects.

| Order | Lesson | Readiness check |
|---:|---|---|
| 01 | [Vocabulary and execution models](../SC01-Concurrency-Models-and-Runtime-Constraints/01-concurrency-vocabulary.md) | Distinguish concurrency from parallelism. |
| 02 | [I/O vs CPU workload selection](../SC01-Concurrency-Models-and-Runtime-Constraints/02-io-bound-vs-cpu-bound-work-and-choosing-a-concurrency-model.md) | Choose a model for each fixture. |
| 03 | [GIL and interpreter builds](../SC01-Concurrency-Models-and-Runtime-Constraints/14-gil-free-threaded-python-and-version-dependent-behaviour.md) | Record build and actual GIL status. |
| 04 | [Threads, executors and futures](../SC02-Threads-Processes-Executors-and-Start-Methods/03-threading-threadpoolexecutor-futures-and-exception-propagation.md) | Retrieve a failed future and explain cancellation. |
| 05 | [Processes, pickling and main guard](../SC02-Threads-Processes-Executors-and-Start-Methods/04-multiprocessing-processpoolexecutor-pickling-and-main-guard.md) | Import an entry point without starting work. |
| 06 | [Multiprocessing start methods](../SC02-Threads-Processes-Executors-and-Start-Methods/16-multiprocessing-start-methods-fork-spawn-and-forkserver.md) | Run a spawn child from a script. |
| 07 | [Race conditions and synchronization](../SC03-Synchronization-Queues-and-Backpressure/05-race-conditions-locks-deadlocks-and-thread-safety.md) | Explain the invariant protected by a lock. |
| 08 | [Queues and backpressure](../SC03-Synchronization-Queues-and-Backpressure/06-queues-producer-consumer-patterns-and-backpressure.md) | Prove a full queue blocks admission. |
| 09 | [Asyncio objects and event loop](../SC04-Asyncio-Coroutines-and-Structured-Concurrency/07-asyncio-event-loop-coroutines-tasks-and-futures.md) | Trace a pending and completed awaitable. |
| 10 | [Avoiding event-loop blocking](../SC04-Asyncio-Coroutines-and-Structured-Concurrency/08-async-await-and-avoiding-blocking-the-event-loop.md) | Identify a synchronous call that blocks the loop. |
| 11 | [TaskGroup, deadlines and cancellation](../SC04-Asyncio-Coroutines-and-Structured-Concurrency/09-taskgroups-cancellation-timeouts-and-structured-concurrency.md) | Show sibling cleanup and deadline propagation. |
| 12 | [Exception groups and except*](../SC04-Asyncio-Coroutines-and-Structured-Concurrency/10-exception-groups-and-except-star.md) | Explain selective matching and residual errors. |
| 13 | [Async queues and semaphores](../SC05-Bounded-Async-IO-and-Resource-Lifecycle/11-async-queues-semaphores-and-bounded-concurrency.md) | Explain W, Q and P as independent limits. |
| 14 | [Async iteration and resource scopes](../SC05-Bounded-Async-IO-and-Resource-Lifecycle/12-async-iterators-generators-and-context-managers.md) | Close a partially consumed generator. |
| 15 | [Async HTTP and local mock server](../SC05-Bounded-Async-IO-and-Resource-Lifecycle/13-async-http-client-timeouts-retries-and-resource-cleanup-with-mock-server.md) | Distinguish mock failures from socket timeouts. |
| 16 | [Shutdown and resource-leak tests](../SC05-Bounded-Async-IO-and-Resource-Lifecycle/15-concurrency-shutdown-cancellation-and-resource-leak-tests.md) | Account for abandoned work and check owned resources. |

Reuse earlier curriculum rather than reimplementing its assignments: Module 08 (imports and packaging), Module 09 (unit tests and independent oracles), Module 12 (resource scopes), Module 17 (safe HTTP), Module 18 (retries and measurements). Module 20 is a later advanced-testing bridge; Module 21 owns detailed CPU/memory profiling, not an entry prerequisite. These are competency references; consult their owning curriculum files when available. Do not infer readiness from the fact that a lesson was generated.

Before M0, independently explain why running threads cannot be forcibly cancelled, why `async def` may still block, why `join()` is not proof of successful work, and why process entry points need import safety. Attempt a small prerequisite example without AI; record gaps and revisit the owning lesson. Stop and remediate any critical gap before proceeding.

## 3. Local environment and safe setup

Use a disposable, user-owned application workspace, separate from the curriculum directory. No GPU, cloud account, API key, production dataset or paid service is required. Start with a conventional CPython 3.13 installation, a terminal, a text editor, a known local memory allowance (the brief proposes 512 MiB available for the initial lab), and capacity for at most four workers. Lower W if constrained; actual OS limits must be recorded, not assumed. Ensure you can run ordinary local child processes and bind a loopback socket on an OS-assigned port. Run process-mode experiments from an import-safe file-backed script, never directly in a notebook.

| Tool | Use |
|---|---|
| CPython 3.13, `venv`, pip | Isolated runtime and dependency installation |
| Standard library (`asyncio`, `concurrent.futures`, `multiprocessing`, `threading`, `time`, `logging`) | Execution adapters and instrumentation |
| `pytest==9.0.2` | Baseline test dependency |
| `httpx==0.28.1` | HTTP stage; required eventually for J05 |

The direct version pins reproduce the specification's baseline, not a security audit or recommendation to install the latest version. Inspect package identity, approved source, transitive constraints and advisories; use a reviewed hash-locked dependency set or trusted offline wheel cache where possible. Record actual dependencies. No network is required for the workloads; installation may need an approved package source. Never alter global Python, disable TLS, install an unknown package or change machine-wide policy to make a test pass.

### Setup commands

Run the POSIX commands inside your own new project directory, after confirming Python 3.13 is available. Save the two starter code blocks from the brief's §4.3 under their exact filenames first. The commands are instructions, not recorded output.

```bash
python3.13 -m venv .venv
. .venv/bin/activate
python -VV
python -m pip install pytest==9.0.2 httpx==0.28.1
python -m pip check
python -m pip freeze
python project_fixture.py
python -m pytest -q test_project_fixture.py
```

On Windows PowerShell, use `py -3.13 -m venv .venv` and invoke `.venv\Scripts\python.exe` directly instead of `python` in the subsequent commands. Activation is optional; no execution policy bypass is necessary. If Python, approved packages or required local facilities are missing, document the blocker instead of weakening the gate. A successful `pip check` indicates compatible declared dependencies, not absence of vulnerabilities. Save the installed versions and environment details in your evidence register.

Record OS/architecture, Python patch, build capability (`sysconfig.get_config_var("Py_GIL_DISABLED")`), actual GIL state (`sys._is_gil_enabled()` where available), available multiprocessing start methods, logical CPUs, effective CPU quota and memory allowance. Explicitly choose `spawn` in the process adapter and use the main guard. Record alternate platforms/builds as tested or unavailable; do not force unsafe `fork` in a multithreaded parent. A missing required baseline mode remains blocked.

## 4. Choose execution modes and control resources

| Mode | Workload and purpose | Key engineering requirement |
|---|---|---|
| Sequential | Square oracle comparison; baseline waiting and CPU | Exact ordered outcomes; baseline for same-work comparison |
| Thread | Synchronous waiting or blocking I/O | Bounded submitted-but-unobserved futures; cooperative stop |
| Process | Pure Python bounded CPU loop | Explicit spawn, importable workers, serialization and joined process pool |
| Async | Native asynchronous waiting | Fixed producer and workers in TaskGroup; bounded queue; no blocking loop calls |
| HTTP | Authorized fixed loopback GET routes | Shared AsyncClient; timeout phases, overall deadline, retries and response closure |

All four non-HTTP modes must implement the square workload with the same input and ordered outputs. Compare waiting workloads only with equivalent waits, and CPU workloads only with the same loop/kernel. HTTP uses its own controlled socket fixture, with 1-worker and multi-worker comparisons. Do not claim equivalent work between CPU computation and simulated sleep. See the brief's §§3–6 for exact contracts.

```text
validate input/config -> select mode -> bounded admission -> owned workers
                                     -> result ledger -> finite list / bounded sink
                                    failure -> close admission -> cancel/join/close
```

| Limit | Initial setting | Laboratory constraint |
|---|---|---|
| W, workers | 3 | 1–4 |
| Q, input entries | 4 | 1–8; zero is not bounded |
| K, outstanding futures | W+Q (7 initially) | At most W+Q; count submitted but unobserved |
| P, guarded HTTP operations | min(2,W) | 1–W |
| HTTP connections | min(2,W) | 1–4 and <= W |
| N, jobs | 8 | 0–128, integer payloads 0–100,000; reject bool |
| Response body | JSON object | <= 4,096 accumulated raw bytes; no unexpected compression |
| HTTP attempts | 3 total | 1–3 total, not 3 retries |
| Synthetic wait | 20 ms | 0–50 ms per job |
| HTTP/job budget | 2 s | Capped by remaining batch time |
| Batch budget | 5 s | Positive and <= 10 s; cooperative |
| Gate wait / watchdog | 2 s / 30 s | 60 s suite watchdog; isolate hang-prone scenarios |

Preserve the brief's integer, finite-duration and ID validation rules. Logical entry caps are not actual byte or RSS caps. A semaphore bounds active operations, not tasks, connections, rate or bytes. Keep the streaming sink independently bounded; never grow a result list for an unbounded source. The initial finite list is only permitted within the explicit batch cap. Use one sentinel per worker for normal queue shutdown, acknowledge every retrieved item, and stop admission before teardown. Follow the failure policy in the brief; never wait on an abandoned queue as though every job can complete.

## 5. Implementation route

| Milestone | What to build | Exit evidence |
|---|---|---|
| M0 | Contracts, resource budgets, fixture setup and test plan | Prerequisite checks, independent expected values, validation cases |
| M1 | Sequential reference adapter | Exact empty, one-job, repeated-value and multi-job results |
| M2 | Thread and spawn process adapters | Bounded future window, observed errors, cooperative stop and join |
| M3 | Async fixed-worker adapter | Gated full queue, fixed task count, TaskGroup failure and deadline cleanup |
| M4 | HTTP adaptation, then typed recoverable partial outcomes | Mock and real loopback tests; retries, read timeout, body limits |
| M5 | Drain/abort and incremental output | Exact accepted/terminal identity sets, repeated resource checks |
| M6 | Benchmark and independent review | All raw samples, ADRs, runbook, unchanged regression tests and defense |

Start with fail-fast mode; implement partial outcomes as a deliberate second version only for known recoverable domain failures. Unexpected errors and cancellation must propagate. No partial successful result list on fatal failure. Treat abandoned jobs and uncertain external effects separately. For implementation details and hints, use [the milestone section](01-bounded-concurrent-job-runner.md#7-milestones-and-independent-implementation-workflow). Keep the application source, tests and reports in the illustrative workspace described in §5.3 of the brief; these are not additional curriculum files.

## 6. Test-only execution and expected outcomes

**Available starter code:** copy the two blocks from the project specification (§4.3) into `project_fixture.py` and `test_project_fixture.py`. They implement fixture generation and independent oracles only. Run the two starter commands in §3. Expect the fixture's deterministic outputs and successful assertions; a failure or missing test must be investigated. Passing these tests is not evidence that your runner exists.

**After you implement the application:** the following are proposed CLI and test commands from the brief. Do not expect them to work until the corresponding files and adapters exist.

```bash
python cli.py --mode sequential --workload square --jobs 8
python cli.py --mode thread --workload wait --jobs 8 --workers 3 --capacity 4
python cli.py --mode process --workload cpu --jobs 8 --workers 2 --capacity 4
python cli.py --mode async --workload wait --jobs 8 --workers 3 --capacity 4
python -m pytest -q
python benchmark.py
```

HTTP mode is a controlled local fixture launcher or separate test-only launch, as defined in your application README. Use the brief's `/data`, `/retry`, `/slow`, `/bad`, `/large` routes and bounded integer inputs on `127.0.0.1`; no arbitrary URLs, proxies, redirects, secrets, externally reachable servers or real provider accounts. Test HTTPX MockTransport and actual loopback separately: injected transport errors are not real timer or connection-pool observations. Validate content encoding and JSON/schema, enforce body caps, close each streamed response and the shared client, then release server handlers and writers.

Expected application exits are part of your contract: successful CLI run returns zero; invalid input and execution failures return nonzero (the brief suggests 2 and 1 respectively, and 124 for application timeout). Document any stable selected codes, and don't assume an OS-specific signal code. For pytest, 0 is a successful test session, 1 denotes test failure, 5 means no tests collected; other nonzero exits indicate unsuccessful execution, not passing evidence. A skip or xfail on a mandatory gate cannot substitute for its required verification. Preserve actual commands, collected tests, results, stderr and exit statuses. A deliberately defective copy must fail for the expected assertion, not for an unrelated import error. Restore and rerun the unchanged original suite.

Use the brief's bounded subprocess test harness for hang-prone scenarios (`subprocess.run` with argument list, `shell=False`, explicit timeout and bounded fixture output). A direct child's timeout is not full descendant containment; inspect owned children and use an authorized disposable supervisor/container when necessary. On timeout, save a bounded diagnostic and stop rather than repeating a hanging command. Avoid blanket process-kill commands.

## 7. Teardown and troubleshooting

| Symptom | Investigation / action |
|---|---|
| Producer never pauses | Gate the consumer, observe full queue and blocked admission; count created tasks and outstanding futures |
| Queue join hangs | Check get/task_done pairing and failed worker; close admission, cancel/await owner scope, classify residual work |
| Spawn repeats initialization | Move worker into an importable module and guard entry point |
| Loop stalls | Inspect task stack/debug diagnostics, find blocking calls and revisit offloading lesson |
| HTTP retries multiply | Count attempts, examine status/Retry-After, shared deadline, idempotency and SDK retry policy |
| Task/thread/child remains active | Inspect owned identities, cooperative stop and completion; escalate only within fixture ownership |
| Benchmark output differs | Stop measuring, repair correctness and rerun baseline tests |

Normal stop: close admission; drain accepted work; join worker scope; retrieve outcomes; close streams, clients, executors and server; record resource state. Abort: close admission; cancel/await owned tasks; stop cooperative threads; cancel eligible pending futures and join workers; classify remaining jobs and reconcile uncertain effects. A cancelled await is not proof of worker or remote termination. Do not forcibly kill shared IPC owners to satisfy a test. On any unsuccessful teardown, mark the relevant gate failed or blocked, preserve diagnostic evidence, and stop until the environment is safe again.

Repeat five resource cycles using owned task/thread/child identities and explicit handle-closure checks. Linux descriptor snapshots can supplement, not replace, ownership checks. Record unsupported observations; equal counts do not prove universal leak freedom. Do not retain complete logs, payloads or metric labels without a bound. Keep fixture outputs synthetic and sanitize failure reports.

## 8. Acceptance gates and raw evidence

Use the full [acceptance test plan](01-bounded-concurrent-job-runner.md#8-acceptance-test-plan--write-tests-independently) and J01–J08 table in §8 of the specification. All gates are mandatory. The test IDs below are navigation pointers; consult the complete project specification for exact assertions.

| Gate | Required evidence | Test IDs |
|---|---|---|
| J01 | Exact ordered outputs and independent oracle across required modes | T01, T02, T06 |
| J02 | Measured worker, queue, task and outstanding future bounds; gated backpressure and bounded sink | T03–T05, T20 |
| J03 | Fail-fast ownership, explicit partial policy and sibling cleanup | T07, T08, T11 |
| J04 | Full-queue cancellation, actual timeout and terminal job accounting | T09, T10 |
| J05 | Mock + socket HTTP success/failure, retries, oversized body and read timeout, closure | T12–T16 |
| J06 | Owned threads/processes joined, spawn, resource cycles and CLI lifecycle | T17–T20, T23 |
| J07 | Matched workloads, worker sweep, raw repeated measurements and interpretation | T22 |
| J08 | Mutation, independent review, security, ADR/runbook and no-AI change | T21, T24 |

Evidence belongs in your application workspace, not in this curriculum directory. Use `evidence/` for test logs, environment records, actual exit statuses, resource snapshots, raw measurement data and negative-control evidence. Suggested evidence names are local implementation choices, not existing files: `evidence/environment.txt`, `evidence/tests.txt`, `evidence/benchmark-raw.csv`, `evidence/resource-cycles.csv`, `evidence/mutation.txt`. Link these actual files from your implementation README and benchmark report after they exist. No placeholder evidence links in the curriculum tree.

| Gate / test | Expected | Actual | Evidence path and source/fixture hash | Status |
|---|---|---|---|---|
| J02 / T04 | Queue bound and exact admission set per fixture | pending | pending | not attempted |
| J07 / T22 | Equivalent outputs, paired timings | pending | pending | not attempted |

A gate passes only when its required evidence is attached, reviewed and successful. Distinguish not attempted, failed, blocked/unverified and passed with evidence; not applicable requires a justified nonmandatory requirement. No required test becomes passed merely because a platform or dependency is missing. Do not mark J01–J08 complete on the strength of the starter fixtures or this README.

### Measurement workflow

Use [performance and resource evaluation](01-bounded-concurrent-job-runner.md#9-performance-and-resource-evaluation), including its raw report skeleton. Define a deterministic workload and independent oracle first; keep input, semantics, timing boundaries and conditions equivalent. Warm up separately and run five paired repetitions, alternate/shuffle order, retain every raw sample including failed attempts and record environment/source/fixture hashes. Sweep W=1,2,3,4 where safe and vary Q separately. Report elapsed wall time, successful throughput, job latency, queue/active/future/task peaks, connection count and owned resource observations. Separate setup-inclusive and steady-state timing. No performance target or mandatory speedup; interpret slowdowns and variability. Five samples do not justify a stable p99. Actual memory is not established by a logical bound. Detailed profiling is deferred to Module 21.

## 9. Deliverables and independent mastery

| Deliverable | Completion evidence |
|---|---|
| Application and tests | Jobs/runner/client/CLI, bounded adapters and streaming sink; test matrix and actual outputs |
| Application README | Reproducible launch, fixture setup, configuration, exits and cleanup |
| Architecture and decisions | Ownership diagram, lifecycle and at least four ADRs with alternatives and consequences |
| Benchmark report | Raw samples, matched workloads, environment, median/range and limitations |
| Runbook | Failure diagnosis, drain/abort, watchdog, restart and reconciliation |
| Evidence register and security checklist | J/T mapping, dependency review, authorized scope, limits and sanitized logs |
| Independent review | Defects, correction diff, original test restoration and verified regressions |
| Independent competence | No-AI change and explanation of all critical invariants, choices and outcomes |

Use [deliverables and independent defense](01-bounded-concurrent-job-runner.md#12-deliverables-review-and-independent-defense) for the full submission bundle, four ADR themes and 15 defense questions. Attempt implementation and tests independently before consulting reference code or AI. If you use AI afterward, verify every proposed change; never let an agent remove tests, loosen bounds, expose credentials or manufacture results. Preserve a test oracle independent of the implementation and holdout assessments. Explain the entire modified code and repeat a small modification and regression run without AI. The brief's suggested 12/15 defense threshold is provisional; critical topics and every J01–J08 gate must pass regardless of score.

## 10. Handoff and next documents

After all milestones and gates have actual evidence, use the module's completion requirements and practice assessment to check readiness. At this point in the scheduled curriculum generation, the following are planned paths, not active links: `../README.md`, `../completion-gate.md`, `../practice-questions.md`. Consult them once generated and approved; the eventual module gate may impose further requirements. No new roadmap or supporting file is created here. Reuse tests in Module 20 and raw performance/resource observations in Module 21. Do not claim formal module completion, learner mastery or production readiness from project documentation alone.

Return to the [project specification](01-bounded-concurrent-job-runner.md) to begin M0.
