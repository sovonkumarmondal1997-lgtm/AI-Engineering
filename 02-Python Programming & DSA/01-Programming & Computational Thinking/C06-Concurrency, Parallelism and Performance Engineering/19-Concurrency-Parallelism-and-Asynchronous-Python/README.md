# Module 19 — Concurrency, Parallelism and Asynchronous Python

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C06-Concurrency, Parallelism and Performance Engineering/`  
**Module:** `19-Concurrency-Parallelism-and-Asynchronous-Python/`  
**Location:** module-root `README.md` · schedule 19/37 category, 19/21 module  
**Baseline:** conventional CPython 3.13; version and platform comparisons are conditional.  
**Level:** beginner in concurrency → advanced practical Python engineering foundations.

## 1. Overview, objectives and curriculum boundaries

A program that handles many jobs needs more than working functions. It must decide what can overlap, what must execute in order, how much work can be admitted, what happens when a job fails, and who releases every owned resource. This module teaches local execution and lifecycle engineering using deterministic synthetic workloads. It prepares you to implement the bounded concurrent job runner rather than merely memorize concurrency APIs.

Sequential execution completes one operation before moving to the next; concurrent execution allows operation lifetimes to overlap; parallel execution performs work simultaneously. Synchronous and asynchronous interfaces describe how control and completion are coordinated, not whether more CPU cores are in use. A coroutine can block its event-loop thread; waiting overlap is not CPU parallelism. Start with a correct sequential baseline and introduce concurrency only when its workload and measured benefit justify the extra failure modes.

By the end you should independently be able to:

- Classify CPU-bound, I/O-bound and mixed workloads; distinguish latency, throughput and responsiveness; justify sequential, thread, process or async execution.
- Explain interpreter, GIL, build and OS constraints; use import-safe process workers and explicit contexts; retrieve futures and close executors.
- Protect shared invariants, reproduce races under controlled interleavings, prevent deadlocks, and implement bounded producer–consumer flow.
- Trace coroutine, task and future lifetimes; avoid event-loop blocking; design TaskGroup ownership, cancellation, deadline and grouped-error policies.
- Bound task creation, input/output queues, active handlers, connection and response sizes; close async generators, context managers and HTTP resources on every supported path.
- Verify correct ordered outputs, graceful drain and abort, exact job accounting, resource release and negative controls; report reproducible measurements without unsupported speedup claims.
- Implement and defend the integrated project, including independent tests, decision records, security review and a no-AI code modification.

Stage 1 develops practical Python engineering; Stage 2 owns formal DSA and algorithmic problem-solving. C06 is split between Module 19 (implement correct bounded execution) and Module 21 (measure and optimize). This module does not teach distributed consensus, GPU scheduling, kernel internals, full backend design, advanced CPU/memory profiling or native extensions. Reuse earlier competencies rather than repeat their curricula. Do not require advanced later Module 20 tests or all of C07 before starting Module 19.

## 2. Original module tree and navigation

The following is the complete 21-file scheduled module tree. Preserve filenames, directories and numbering; file numbers 14 and 16 occur before files 03 and 05 in study order.

```text
19-Concurrency-Parallelism-and-Asynchronous-Python/
├── SC01-Concurrency-Models-and-Runtime-Constraints/
│   ├── 01-concurrency-vocabulary.md
│   ├── 02-io-bound-vs-cpu-bound-work-and-choosing-a-concurrency-model.md
│   └── 14-gil-free-threaded-python-and-version-dependent-behaviour.md
├── SC02-Threads-Processes-Executors-and-Start-Methods/
│   ├── 03-threading-threadpoolexecutor-futures-and-exception-propagation.md
│   ├── 04-multiprocessing-processpoolexecutor-pickling-and-main-guard.md
│   └── 16-multiprocessing-start-methods-fork-spawn-and-forkserver.md
├── SC03-Synchronization-Queues-and-Backpressure/
│   ├── 05-race-conditions-locks-deadlocks-and-thread-safety.md
│   └── 06-queues-producer-consumer-patterns-and-backpressure.md
├── SC04-Asyncio-Coroutines-and-Structured-Concurrency/
│   ├── 07-asyncio-event-loop-coroutines-tasks-and-futures.md
│   ├── 08-async-await-and-avoiding-blocking-the-event-loop.md
│   ├── 09-taskgroups-cancellation-timeouts-and-structured-concurrency.md
│   └── 10-exception-groups-and-except-star.md
├── SC05-Bounded-Async-IO-and-Resource-Lifecycle/
│   ├── 11-async-queues-semaphores-and-bounded-concurrency.md
│   ├── 12-async-iterators-generators-and-context-managers.md
│   ├── 13-async-http-client-timeouts-retries-and-resource-cleanup-with-mock-server.md
│   └── 15-concurrency-shutdown-cancellation-and-resource-leak-tests.md
├── Projects/
│   ├── 01-bounded-concurrent-job-runner.md
│   └── README.md
├── README.md
├── completion-gate.md
└── practice-questions.md
```

Inventory note: the parent discipline and category roadmaps additionally list `roadmap-Concurrency-Parallelism-and-Asynchronous-Python.md` at the module root. It describes the learning roadmap rather than another topic lesson. The supplied sequential generation prompt excludes it from its 21-file Module 19 inventory (22 if counted with the extra roadmap). It is not generated or linked as an existing document here. Retain that original roadmap entry as an unresolved inventory item; do not silently rename, remove or add it to the schedule. Use the supplied category roadmap as the current planning reference until the discrepancy is resolved.

Open this README from the module root after placing each downloaded lesson in its exact SC folder. Some files may have been delivered as flat downloads; move or copy them into the paths above in your own workspace without changing their contents. Links are relative to this README, not to a flat download directory. Pending documents below are named as paths rather than active links until generated.

| Subcategory | Purpose | Exit capability |
|---|---|---|
| SC01 — Concurrency Models and Runtime Constraints | Terminology, workload classification and interpreter constraints | Choose a model using evidence, not API popularity |
| SC02 — Threads, Processes, Executors and Start Methods | Execution unit ownership and safe process creation | Submit bounded work, observe outcomes and join workers |
| SC03 — Synchronization, Queues and Backpressure | Shared-state correctness and bounded admission | Reproduce/fix a race and verify backpressure |
| SC04 — Asyncio, Coroutines and Structured Concurrency | Event-loop cooperation, scope ownership and failure handling | Trace scheduling, failure, cancellation and deadlines |
| SC05 — Bounded Async I/O and Resource Lifecycle | Streaming, HTTP, independent resource limits and teardown | Implement controlled local network work and verify shutdown |
| Projects/ | Integration and independent engineering implementation | Deliver the runner and J01–J08 evidence |

### Individual lesson navigation in recommended order

Read each linked file in order; its own prerequisites, lab commands, constraints and exercises are authoritative for that lesson. The exit checks below summarize rather than replace the individual assessments.

| Position / topic | Required bridge | Purpose and mastery evidence | Guided lab focus |
|---|---|---|---|
| 01 · [Vocabulary and timelines](SC01-Concurrency-Models-and-Runtime-Constraints/01-concurrency-vocabulary.md) | C01 control flow; OS process/thread/scheduling | Draw original sequential, overlapping and parallel timelines; classify three workloads. | Trace waiting vs threads, and coroutine creation vs scheduling. |
| 02 · [Workload classification and model choice](SC01-Concurrency-Models-and-Runtime-Constraints/02-io-bound-vs-cpu-bound-work-and-choosing-a-concurrency-model.md) | 19.01; C01 loops/complexity; C02 timing/networking | Defend a measured model choice, including conditions reversing it. | Compare finite workloads and cold versus reused worker pools. |
| 03 · [GIL and runtime constraints](SC01-Concurrency-Models-and-Runtime-Constraints/14-gil-free-threaded-python-and-version-dependent-behaviour.md) | 19.01–02; C03 object model; runtime bridge | Explain why a GIL is not a lock for application invariants; record build and actual GIL state. | Inspect interpreter, compare waiting/Python/native computation, protect shared invariant. |
| 04 · [Threads, executors and futures](SC02-Threads-Processes-Executors-and-Start-Methods/03-threading-threadpoolexecutor-futures-and-exception-propagation.md) | 19.01–02; functions; exception and test basics | Limit outstanding submissions, observe errors and distinguish waiting from stopping. | Manual lifecycle, future states, bounded batch. |
| 05 · [Processes, serialization and import safety](SC02-Threads-Processes-Executors-and-Start-Methods/04-multiprocessing-processpoolexecutor-pickling-and-main-guard.md) | 19.03; C02 serialization; C04 imports | Build import-safe spawn pool; explain serialization and broken-worker handling. | IPC, pickling failure, CPU comparison. |
| 06 · [Start methods and portability](SC02-Threads-Processes-Executors-and-Start-Methods/16-multiprocessing-start-methods-fork-spawn-and-forkserver.md) | 19.04; OS process creation/virtual memory | Explain spawn/fork/forkserver, safe context choice and unsupported methods. | Inspect available contexts, initialization and startup. |
| 07 · [Races, locks and deadlocks](SC03-Synchronization-Queues-and-Backpressure/05-race-conditions-locks-deadlocks-and-thread-safety.md) | 19.03; C03 mutability; C05 tests | Reproduce a lost update deterministically, repair invariant, use ordered locks. | Controlled interleaving, ledger, bounded circular wait and stack diagnostic. |
| 08 · [Queues and backpressure](SC03-Synchronization-Queues-and-Backpressure/06-queues-producer-consumer-patterns-and-backpressure.md) | 19.05; collections; shutdown basics | Prove blocked admission, balanced acknowledgement and failure accounting. | Queue lifecycle, finite runner, full queue/abort, process handoff. |
| 09 · [Event loop and awaitables](SC04-Asyncio-Coroutines-and-Structured-Concurrency/07-asyncio-event-loop-coroutines-tasks-and-futures.md) | 19.01; functions/generators; exception basics | Trace coroutine/task/future lifecycle and distinguish pending/completed await. | Scheduling trace, future contracts, finite batch. |
| 10 · [Nonblocking execution and offloading](SC04-Asyncio-Coroutines-and-Structured-Concurrency/08-async-await-and-avoiding-blocking-the-event-loop.md) | 19.07; blocking I/O; measurement | Locate event-loop stall; justify native async, threads or processes. | Heartbeat, waiter cancellation, context/file/CPU boundaries. |
| 11 · [Structured concurrency and deadlines](SC04-Asyncio-Coroutines-and-Structured-Concurrency/09-taskgroups-cancellation-timeouts-and-structured-concurrency.md) | 19.07–08; context managers; retry/timeout basics | Demonstrate sibling cleanup and one propagated deadline; select failure policy. | TaskGroup/gather comparison, nested deadlines, finite batch. |
| 12 · [Grouped errors and selective handling](SC04-Asyncio-Coroutines-and-Structured-Concurrency/10-exception-groups-and-except-star.md) | 19.09; C02 exception hierarchy | Handle expected leaves without losing residual errors or cancellation. | Nested trees, split/handlers, structured fan-out. |
| 13 · [Bounded async worker pools](SC05-Bounded-Async-IO-and-Resource-Lifecycle/11-async-queues-semaphores-and-bounded-concurrency.md) | 19.06–09; context patterns | Distinguish task, queue, permit, connection, rate and payload bounds. | Eager versus fixed workers; bounded output and slow sink. |
| 14 · [Async iteration and resource scopes](SC05-Bounded-Async-IO-and-Resource-Lifecycle/12-async-iterators-generators-and-context-managers.md) | 19.07; C03 generators/context managers | Prove deterministic early closure, reverse cleanup and partial acquisition rollback. | Iterator protocol, aclosing, AsyncExitStack, pagination. |
| 15 · [Async HTTP and local server](SC05-Bounded-Async-IO-and-Resource-Lifecycle/13-async-http-client-timeouts-retries-and-resource-cleanup-with-mock-server.md) | 19.09–12; HTTP; safe client/retry/idempotency | Verify bounded client, timeout/retry policy, mock vs socket tests and closure. | Mock transport, actual loopback, pooling and response cap. |
| 16 · [Shutdown and leak tests](SC05-Bounded-Async-IO-and-Resource-Lifecycle/15-concurrency-shutdown-cancellation-and-resource-leak-tests.md) | 19.05–13; C05 recovery/test design | Account for accepted work and verify owned resources across success/failure/timeout. | Drain and abort, thread/child/handle checks, diagnostics and negative control. |

### Project and assessment files

| Position | Document | Purpose |
|---|---|---|
| 17 | [Projects/01-bounded-concurrent-job-runner.md](Projects/01-bounded-concurrent-job-runner.md) | Independent implementation specification, M0–M6, T01–T24, J01–J08, raw evidence and defense. |
| 18 | [Projects/README.md](Projects/README.md) | Project orientation, local setup, dependency pins, safe execution, implementation navigation and teardown. |
| 19 | `README.md` (this document) | Module orientation and whole-module learning navigation. |
| 20 | `completion-gate.md` (scheduled next) | Mandatory evidence and competency gate, including bounded submission, race prevention, failure propagation, cancellation, timeout and cleanup. |
| 21 | `practice-questions.md` (scheduled) | Independent conceptual, trace, implementation, repair and architecture-choice assessment; attempt before viewing guidance. |

The two pending assessment paths will be navigable once those files exist; no placeholder answers or alternative completion criteria are supplied here.

## 3. Prerequisites and readiness

| Owning curriculum | Required capabilities | Independent readiness check |
|---|---|---|
| 01-Computer Fundamentals | CPU cores, process/thread, address space, RAM, scheduling/context switches, terminal and network basics | Explain two waiting tasks on one core; distinguish logical CPUs from available quota and RAM from virtual address space; execute a local file-backed script. |
| C01, Modules 00–05 | Functions, loops, scope, collections, basic complexity and decomposition | Implement a deterministic sequential calculation and independent expected output for zero, one and multiple inputs. |
| C02, Modules 06–07, 14–15 | Exceptions, input validation, file/CLI handling, standard library, networking, bytes and streaming | Write a bounded reader and show file closure on a raised exception; classify invalid versus transient input. |
| C03, Modules 10–13 | Mutable state, typed contracts, object references, iteration, generators, context managers and lifecycle | Explain aliasing and protect an invariant; implement a generator and demonstrate early cleanup. |
| C04, Modules 08, 16 | Imports, virtual environments, packages, dependency injection and API boundaries | Run an import-safe program from a file; isolate a dependency and a mockable I/O boundary. |
| C05, Modules 09, 17–18 | Independent test oracle, edge tests, debugging, security, resource limits, idempotency, retry, measurement, shutdown | Write a failing test before a repair; explain bounded retry and safe authorized endpoint; use monotonic time and inspect a traceback. |
| C07 runtime bridge (selected concepts only) | Interpreter build and extension compatibility | Explain language versus CPython implementation; revisit advanced runtime topics later rather than require all of C07 now. |

Before lesson 01, attempt the foundational OS and C01 readiness checks unaided; verify the other bridge checks before their first dependent lesson. Before entering each SC, revisit its specific bridge in §2 and the linked lesson prerequisite section. Record expected and actual evidence; if a prerequisite fails, return to its owner and reattempt a small independent problem. A missing approval or unsupported platform is a blocker, not mastery. Before the integrated project, finish all sixteen lesson exit activities. The roadmap suggests a 4–8 hour prerequisite bridge, separate from the module's learning estimate; actual time depends on gaps.

## 4. Runtime, tools and safe local setup

Use ordinary file-backed CPython 3.13 on a user-owned Linux, Windows or macOS environment that permits local threads, child processes and loopback sockets. A terminal, editor, local writable disposable workspace and sufficient RAM for the selected worker count are required. The project proposes a starting allowance of 512 MiB available memory and at most four workers; this is not a measured minimum or promise of suitability. Start with the limits specified by each lesson (reduce only within its contract); record available logical CPUs, actual CPU quota/affinity and memory allowance. Do not need a GPU, paid service, cloud account or real dataset. Some sandboxes do not permit process creation or local sockets; mark required tests blocked rather than bypass controls. Notebook sessions can be used to read theory, but run spawn labs (19.04, 19.16, process portions of 19.02/19.06/19.08/19.15 and the project) as import-safe scripts, not notebook-defined process targets.

| Tool or dependency | Used in |
|---|---|
| CPython 3.13, `venv`, pip, terminal | All lessons; isolated local environment |
| `threading`, `concurrent.futures`, `multiprocessing`, `queue` | 19.02–06, 19.14, 19.16 and integration |
| `asyncio`, `contextlib`, `contextvars` | 19.07–13, 19.15 and integration |
| `time`, `statistics`, `logging`, `unittest`, `faulthandler`, `warnings`, `subprocess`, `tempfile`, `socket`, `pathlib` | Timing, assertions, diagnostics and controlled fixture lifecycle as specified in lesson labs |
| `httpx==0.28.1` | 19.13, HTTP closure fixture in 19.15, project |
| `pytest==9.0.2` | Project fixtures and independent project tests; lesson tests use their own stated commands |
| `sys`, `sysconfig`, `platform`, `os` | Version/build, platform and resource inspection |

Pin direct third-party versions for reproducibility, not because they are claimed latest or secure. Review package identity, source, transitive dependencies and advisories; use a reviewed lock and authorized package index or offline cache. A successful dependency check is not a security audit. No change to system Python or security settings is necessary.

### Setup and readiness commands

Use the following POSIX example only inside a fresh local lab directory you own. Use the project README for full fixture setup. Installation may require approved internet access; all workloads are local.

```bash
python3.13 -m venv .venv
. .venv/bin/activate
python -VV
python -m pip install httpx==0.28.1 pytest==9.0.2
python -m pip check
python -m pip freeze
```

On Windows PowerShell use `py -3.13 -m venv .venv` and `.venv\Scripts\python.exe` directly for subsequent Python commands. Do not bypass execution policy. Save the following read-only probe as `environment_probe.py` and run `python environment_probe.py`. It records logical CPU availability, not a CPU quota; inspect OS/container limits separately. It creates no workers.

```python
import multiprocessing as mp
import os
import platform
import sys
import sysconfig

print("python:", sys.version.split()[0])
print("implementation:", platform.python_implementation())
print("platform:", platform.system(), platform.machine())
print("free-threaded build flag:", sysconfig.get_config_var("Py_GIL_DISABLED"))
gil_probe = getattr(sys, "_is_gil_enabled", None)
print("actual GIL:", gil_probe() if gil_probe is not None else "unavailable")
print("available start methods:", mp.get_all_start_methods())
print("logical CPUs:", os.cpu_count())
print("usable logical CPUs:", os.process_cpu_count())
```

Confirm the Python major/minor is 3.13 for required labs; record the patch, installed package versions and actual GIL state again after imports when investigating free-threaded execution. Do not interpret an unavailable diagnostic as a disabled GIL or zero CPU capacity.

### Version and platform navigation

| Capability | Baseline and compatibility boundary |
|---|---|
| Conventional CPython | GIL normally prevents simultaneous Python-bytecode execution by threads in one interpreter; blocking I/O and some native work can overlap or run in parallel. GIL is not an application invariant lock. |
| Free-threaded build | Optional experimental in 3.13, optional supported in 3.14; extensions can affect actual GIL state. See 19.14; not a mandatory installation. |
| `spawn`, `fork`, `forkserver` | Use explicit spawn for required comparison. Windows and macOS normally use spawn in 3.13; other POSIX defaults vary by version/platform. In 3.14 fork is no longer the default; forkserver on supporting POSIX platforms has conditions (including writable temp availability in newer maintenance releases). Check actual context and platform; see 19.16. |
| Structured concurrency | TaskGroup, timeout contexts and exception groups require 3.11+; 3.13 refines group cancellation. Use the 3.13-compatible examples. |
| Queue shutdown | Thread and async queue shutdown were added in 3.13; earlier versions need an explicit compatible lifecycle such as sentinels. Never mistake immediate discard for successful processing. |
| Newer executor APIs | Do not rely on later-version APIs in the 3.13 baseline. Verify before adapting examples to another release. |

## 5. Learning sequence and practical workflow

The category roadmap gives a compressed planning estimate: 19A (01,02,14,03,04,16) 12–18 hours; 19B (05,06,07,08,09,10) 12–18 hours; 19C (11,12,13,15 and project) 14–22 hours. That is 38–58 hours for Module 19 in the original overview, excluding remediation. The expanded individual lesson files contain longer suggested study times: their sixteen ranges sum to 71–103 hours, and the project adds 12–18 focused hours (83–121 hours combined, before remediation and module assessment). These are sums of estimates, not measured learning time. Use the expanded estimates when completing every guided lab and independent exercise. Do not treat the compressed estimate as a deadline or substitute for competence. Study the topic files before implementing the project; this README can be read first even though generated at position 19. Revisit GIL/start-method constraints after executing the comparisons.

For each topic, use the same evidence cycle:

1. Read objectives and prerequisite checks; draw your own execution/resource diagram and predict results before running anything.
2. Read the mechanism and API contracts. Explain why the model is useful, when it is inappropriate and where resource ownership changes.
3. Extract complete labeled scripts into the lesson's isolated lab directory with exact filenames; do not run abbreviated snippets as scripts. Compile and run each using its stated commands, dependency requirements, time and resource limits. Record actual output and exit status; example output is not your observation.
4. Attempt independent exercise without AI. Write a correctness oracle before optimizing; test zero/one/multiple jobs, boundaries, invalid input, controlled failure and cancellation where applicable. Use explicit event gates rather than arbitrary timing to establish interleavings.
5. Debug one failure, produce a small original modification and rerun unchanged independent tests. Use a disposable negative control to verify that tests detect a specific defect; restore original and rerun. Explain the code and trade-offs without assistance.
6. Record evidence and close all owned tasks, threads, processes, queues, clients, streams, files and sockets. Do not advance on a hanging or unobserved failure. Mark gaps for review and retest.

| When you reach | Integrating check before proceeding |
|---|---|
| End SC01 | Classify three workloads and support an execution-model choice with equivalent-output measurements. |
| End SC02 | Explicit spawn/import safety, bounded outstanding futures, retrieved exceptions and joined owned workers. |
| End SC03 | Deterministic lost update and repair; queue-full evidence; explicit failure and discard accounting. |
| End SC04 | Demonstrate pending/completed await, diagnose blocking, propagate cancellation/deadline and preserve unmatched errors. |
| End SC05 | Bounded streaming and HTTP client; normal/failure/timeout/cancellation closure and repeated owned resource checks. |

## 6. Engineering decisions and operational safety

| Workload | Candidate model | Trade-off to evaluate |
|---|---|---|
| Tiny finite calculation or dependent operations | Sequential | Avoid overhead and needless synchronization. |
| Independent blocking SDK or file wait | Bounded threads | Thread-safe SDK, shared state, cancellation limits. |
| Substantial pure-Python CPU computation | Spawn process pool | Picklability, startup, copy/IPC, memory and available CPU quota. |
| Native asynchronous I/O | Fixed async workers | Cooperative suspension, event-loop responsiveness and connection limits. |
| Native compute that releases GIL, free-threaded build | Measured thread candidate | Verify build/extensions, thread safety and actual workload; no guaranteed speedup. |
| Mixed CPU and I/O | Separate bounded stages where justified | Ownership, backpressure, transfer and cleanup costs. |

Use independent limits for buffered input, pending futures, created tasks, active operations, output retention, connections, payload size and attempts. A semaphore limits its guarded region, not all task creation or requests per second. A queue bound counts entries, not bytes; finite ordered results may still retain O(N) records. The project uses W workers, Q queue entries, a W+Q outstanding-future window, and separately bounded HTTP operations and streaming sink. Under one-job-per-worker, no-prefetch assumptions, unfinished admitted input is at most W+Q; this is not a total process memory bound.

Security and lifecycle rules:

- Only authorized synthetic local files, processes and HTTP routes. For network labs bind `127.0.0.1` on an OS-assigned port, use a fixed trusted base URL and allowed routes, no arbitrary targets, secrets, paid APIs, automatic redirects or environment proxies. Do not disable TLS verification or apply this loopback fixture as a general SSRF defense. Use separate mock policy and socket tests.
- Set finite workload, payload, worker and queue limits; cap attempts and retry delay, preserve the end-to-end deadline. Do not blindly retry permanent failures or non-idempotent effects. Never treat local cancellation as remote rollback.
- For thread/process labs use cooperative stop, import-safe targets, explicit spawn and bounded waiting. Do not run unguarded process creation, force unsafe fork in a threaded parent, or terminate unrelated processes. Use only disposable owned subprocesses with an external watchdog for hang-prone tests; a direct-child watchdog is not guaranteed descendant containment.
- Normal stop: close admission, drain, join/await, retrieve outcomes and close resources. Abort: stop admission, cancel eligible work, join/await, classify abandoned/failed jobs and reconcile uncertain effects. Timeout and cancellation are requests/observations, not guarantees of instantaneous termination. Queue acknowledgement is not business success.
- Use bounded diagnostics, named owned-resource checks and repeated cleanup cycles; compare descriptors where supported but do not claim universal leak freedom. Memory profiling is deferred to Module 21. If cleanup fails, preserve sanitized diagnostics and stop safely; do not weaken assertions or hide residual work.

## 7. Integrated project and evidence requirements

Start from the [project implementation guide](Projects/README.md) and [project specification](Projects/01-bounded-concurrent-job-runner.md). Keep the application source and test workspace separate from curriculum files. The brief supplies starter fixtures/oracles, not the runner solution. Implement M0–M6 independently: requirements, sequential baseline, bounded threads/processes, async workers, local HTTP and partial failure, shutdown/streaming, and measurement/review. Do not duplicate the application inside this README.

Use all four required non-HTTP modes for equivalent ordered square results; compare wait and CPU workloads only with matched semantics. HTTP mode uses its own local fixture and separate one/two-worker comparisons. Follow the brief's limits, validation rules and exact T01–T24 scenarios. Defaults: W=3 (1–4), Q=4 (1–8), batch=8 (0–128), two HTTP permits/connections constrained by W, maximum three attempts, 4,096-byte accumulated body, five-second batch budget (maximum ten seconds). Do not reinterpret these teaching constraints as production sizing.

| Gate | Mandatory evidence (summary; full contract in project §8) |
|---|---|
| J01 | Exact correct ordered outputs across required modes including empty and one-job cases. |
| J02 | Validated W/Q and independent submission/task/queue bounds; controlled full queue and bounded output. |
| J03 | Failure propagation and sibling cleanup; explicit partial policy. |
| J04 | Parent cancellation/full queue, actual deadline and terminal outcome accounting. |
| J05 | Success, retries/exhaustion, nonretryable failure, oversize, actual read timeout and closure. |
| J06 | Owned thread/process join, spawn and repeated resource checks; record unavailable alternatives. |
| J07 | Matched workload comparisons, raw paired timings and justified trade-offs. |
| J08 | Independent defense, no-AI modification, regression/negative control, security review, ADRs and runbook. |

The implementation README and evidence register must identify test commands, expected and actual results, environment, fixture/source digests, exit statuses, logs and ownership outcomes. Include architecture/decision records (at least four ADRs), benchmark report, runbook, security checklist and independent review, as specified in the project. Never mark a mandatory test passed because it was skipped or not collected. Pytest exit 0 means a successful session; exit 1 means failures and exit 5 means no tests collected. Consult collected-test and skip details rather than trusting exit code alone.

## 8. Measurement, troubleshooting and evidence integrity

Separate correctness, elapsed time, throughput, responsiveness and retained-resource measures. For comparable completed work, compute speedup = baseline time / candidate time; throughput = successful jobs / elapsed seconds; elapsed-time reduction = (baseline − candidate) / baseline × 100%. Do not compute speedup for different workloads or zero/invalid timing. For the project collect five paired samples per configuration after separate warm-up; report all raw values, median and range, matched workloads and environment. Distinguish setup-inclusive versus steady-state duration and service time versus queue wait. Sweep W and vary Q separately within safety limits; no mandatory speedup. A slower implementation can be justified by an explicit resource or correctness requirement. A five-sample range is not a reliable tail percentile. Preserve failed attempts, measurement boundaries and actual resource observations. No sample results are invented here.

| Symptom | First investigation |
|---|---|
| Threads produce wrong result | Reproduce the interleaving, protect the whole invariant or transfer ownership. |
| Process recursively starts or fails | Check importable targets, main guard and serialization/context. |
| Producer never blocks | Count pending futures/tasks; gate consumer and test positive queue capacity. |
| Event loop heartbeat stalls | Inspect stack/debug diagnostics and synchronous operations; choose native async or bounded offload. |
| Failure swallowed or sibling left active | Check task ownership, exception retrieval and explicit partial-result policy. |
| Deadline overrun or retry storm | Trace monotonic deadline, attempts and cleanup; distinguish per-operation from overall time. |
| Queue join hangs | Inspect get/task_done, failed worker and stop/admission ordering; abort under owner control. |
| Resource count changes | Isolate fixture, check owned identities and closure; repeat and use a safe negative control. |
| Performance result seems too good | Recheck exact output, input equivalence, timing boundaries, actual work and environment. |

## 9. Assessment, progression and completion

Complete the conceptual and independent practical exercises in each topic, then attempt the planned `practice-questions.md` before looking at guidance. Required evidence includes original timelines, workload-choice reasoning, deterministic race and backpressure tests, failure propagation, cancellation/timeout and resource-cleanup tests, project J01–J08 and model-selection ADR. Demonstrate one implementation modification without AI, explain the ownership/invariant/failure contracts, and rerun independent tests. Do not substitute reading or copying code for competence. The project's suggested 12/15 defense threshold does not override critical topics or mandatory J gates. The pending `completion-gate.md` will specify the module-level acceptance record; no new threshold is imposed here.

Use an evidence record per lesson and project gate:

| Activity / requirement | Expected | Actual | Evidence path, fixture/source hash | Status |
|---|---|---|---|---|
| 19.05 controlled lost update repair | Exact invariant restored | pending | pending | Not attempted |
| 19.13 actual read timeout | Expected exception and closure | pending | pending | Not attempted |
| Project J02 | Queue/worker/creation bounds | pending | pending | Not attempted |

Mark passed only after successful evidence; otherwise mark failed, blocked/unverified or not attempted. Not applicable requires a justified genuinely nonmandatory item. If AI is used after an independent attempt, inspect proposed changes and dependencies, reject test deletion or weakened checks, maintain independent holdouts, explain the code, run regression tests and record what changed. Never provide secrets or authorize unsafe commands. Mastery is separate from generation/review/freeze of curriculum content; formal module completion requires the approved gate and independent evidence, not this README.

## 10. Downstream relationships and handoff

| Downstream owner | Transfer from Module 19 |
|---|---|
| Module 20 — advanced testing | Reuse deterministic event gates, resource-ownership tests, mutation and failure injection; strengthen concurrency regression coverage. |
| Module 21 — Profiling, Memory and Runtime Performance | Bring correct baseline, raw timings, workload/worker configuration, queue bounds and resource observations. Learn profiling, allocation analysis and evidence-backed optimization there. |
| Modules 22–23, C07 | Carry reproducible tests, version/build constraints and ownership decisions into packaging, compatibility, review and runtime engineering. |
| Stage 2 DSA | Apply formal complexity, algorithm correctness, queue/graph/scheduling and optimization reasoning without conflating it with local runtime overhead. |
| Backend, distributed systems, data engineering | Reuse local admission, stream/backpressure, failure semantics; cross-node coordination and distributed resource ownership are later topics. |
| DevOps/SRE, ML/MLOps, Generative AI, Agentic AI, AI infrastructure | Reuse bounded batch preprocessing, retrieval and API/tool coordination, cancellation/side-effect accounting, evidence and runbooks; model/GPU/distributed training and deployment remain specialist topics. |

Stage-level projects can reuse the same competencies rather than being reimplemented here: 01 expense ledger (prefer correct sequential execution); 02 log investigation (bounded reads); 03 data quality pipeline (bounded batches); 04 risk rules (independent deterministic records); 05 inventory (state invariants); 06 validation library (thread-safety contract); 07 concurrent API collector (direct runner/client reuse); 08 streaming log toolkit (incremental processing and later Module 21 evidence); 09 plugin execution engine (bounded isolation); 10 production Python application (validated config, tests and runbook). These are transfer objectives, not claims that stage projects or specialist disciplines are complete.

After independent mastery and formal module acceptance, advance to the relevant Module 20 testing bridge and Module 21 measurement workflow when their curriculum is available. Begin now with [19.01 — Concurrency vocabulary](SC01-Concurrency-Models-and-Runtime-Constraints/01-concurrency-vocabulary.md), or use the navigation table to revisit a prerequisite gap. Do not advance solely because a script or document has been generated.
