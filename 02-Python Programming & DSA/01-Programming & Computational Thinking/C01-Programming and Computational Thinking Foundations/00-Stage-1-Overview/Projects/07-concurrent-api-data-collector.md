# Project 07 — Concurrent API Data Collector

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C01-Programming and Computational Thinking Foundations/`  
**Module:** `00-Stage-1-Overview/`  
**Repository:** [`07-concurrent-api-data-collector/`](07-concurrent-api-data-collector/)  
**Level:** Integrated Python engineering — concurrency, HTTP, reliability and resource lifecycle  
**Project type:** Local CLI and controlled concurrency experiment  
**Learning status:** Preview now; independent implementation only after prerequisite admission.  
**Specification revision:** 1.0 — proposed implementation contract; reconcile with approved governance before freeze.

## 1. Project overview

### Problem statement

A data ingestion program needs to fetch records from multiple API endpoints. A sequential program waits for each request to finish before starting the next. This is easy to reason about but can waste time while waiting for I/O. Concurrent execution can overlap those waits, but an unbounded collector may overwhelm a service, create too many sockets or tasks, duplicate requests through uncontrolled retries, or incorrectly report incomplete work as successful.

Build a small collector that fetches synthetic records, validates each response, retries only designated temporary failures, and returns exactly one terminal result per admitted job. Compare sequential, threaded and asynchronous HTTP collection using identical workloads. Separately compare sequential and process-based computation on the same bounded CPU workload. Explain why a process pool is not the default HTTP solution.

An API is a contract for interacting with a service; here it returns a JSON representation of a fictional item. Concurrency means multiple tasks are in progress during overlapping periods; parallelism means work actually executes simultaneously. An I/O-bound task spends much of its time waiting on external operations, whereas a CPU-bound task primarily consumes processor time. A deadline limits when useful work may be admitted or accepted; a timeout limits a particular wait or cooperative operation. Cancellation requests termination; it is not proof that a worker or remote operation has stopped.

**Safety and scope:** No real credentials, internet API traffic, cloud resources or paid services. Offline mock transport is the default. Actual sockets are used only against an explicitly authorized, disposable IPv4 loopback test service under the learner's control. The specification is not an implemented collector, distributed ingestion platform or evidence of learner mastery. All collector commands and result examples below are expected behavior after implementation unless explicitly described as self-contained exercises.

## 2. Learning objectives and industry relevance

By completing and defending this project you should be able to:

- Trace the lifecycle of one HTTP job from admission to terminal result and distinguish the job, its attempts and its connection.
- Implement one synchronous HTTP client and an equivalent asynchronous client with matching schema/error semantics.
- Choose between sequential execution, threads, asynchronous coroutines and processes based on workload characteristics and constraints.
- Apply explicit worker limits, bounded admission, connection limits, finite body sizes and finite request budgets.
- Implement predictable backoff using a monotonic deadline and injected clock; distinguish retryable transport failures from permanent schema or policy errors.
- Explain the difference between socket inactivity timeouts and elapsed-time deadlines; demonstrate cancellation and cleanup without falsely claiming preemption.
- Prevent races in result bookkeeping and shared fixture state; propagate unexpected exceptions rather than silently losing jobs.
- Use `ThreadPoolExecutor`, `asyncio.TaskGroup`, async context managers and `ProcessPoolExecutor` with portable spawn-safe entry points.
- Write independent outcome oracles, fault injection, synchronization-based tests and a reproducible performance comparison.
- Record evidence of clean shutdown, no unauthorized network activity, and accurate job/attempt accounting.

| Engineering domain | Transferable application | Boundary of this project |
|---|---|---|
| Data engineering | API ingestion, pagination awareness, rejection accounting | No warehouse, distributed stream or pagination implementation |
| Backend engineering | Outbound client pools, deadlines and error classification | No public service, authentication or distributed rate limiter |
| ML engineering | Batch feature fetch and inference-client I/O | No training, GPU or inference service |
| AI engineering | Bounded model/tool calls, failure budgets | No LLM calls, paid tokens or agent autonomy |
| DevOps/SRE | Failure drills, resource lifecycle, measurements | No production SLO claim or cloud deployment |

Reuse Projects 02–04's parsing, reconciliation and deterministic reporting concepts and Project 06's validation-contract pattern if independently verified. Do not force a dependency on those unfinished repositories. Later streaming and plugin projects can reuse bounded processing and cancellation reasoning, not assume this HTTP client fits their interfaces.

## 3. Prerequisites and learning sequence

Required roadmap modules: **01–09, 11–12, 14, 17–21**. Module **19 — Concurrency, Parallelism and Asynchronous Python is mandatory before implementation**. File position in Module 00 is not learning order. Confirm completion evidence or remediate missing knowledge before implementation. Module 10 and advanced OOP patterns are not additional mandatory prerequisites; plain dictionaries, tuples and functions suffice for the internal value records, with optional dataclasses only if already understood.

| Module | Required competency | Admission demonstration |
|---|---|---|
| 01 — Computational Thinking and Program Design | Decomposition, state, correctness | Trace a job through two attempts and one terminal result. |
| 02 — Python Core Language and Data Types | Types, strings, collections | Reject a Boolean in an integer field. |
| 03 — Control Flow and Iteration | Loops, guards, termination | Trace a loop with a three-attempt maximum. |
| 04 — Functions, Scope and Functional Programming | Pure functions, argument contracts | Write a pure retry-delay calculation. |
| 05 — Problem-Solving, Collections and Algorithmic Habits | Mapping, grouping, complexity | Reconcile results by unique job ID. |
| 06 — Exceptions, Validation and Resource Management | Context managers, specific exceptions | Close a resource after an injected failure. |
| 07 — Text Files, Structured Data and CLI Programs | JSON, CLI, stdout/stderr | Validate a JSON record and distinguish output streams. |
| 08 — Modules, Packages, Dependencies and Code Quality | Imports, environments | Install and import a local src-layout package. |
| 09 — Testing and Systematic Debugging | Assertions and regressions | Write a failing then passing independent boundary test. |
| 11 — Python Typing and Interface Contracts | Typed callables, runtime validation | Distinguish annotations from input checks. |
| 12 — Iterators, Generators, Decorators and Context Managers | Streaming and lifecycle | Explain why a response context must close on error. |
| 14 — Standard Library Toolkit | JSON, time, argparse, pathlib | Measure elapsed time without wall-clock arithmetic. |
| 17 — Secure Python Coding | Input boundaries, secrets, dependencies | Deny arbitrary destination input before any request. |
| 18 — Production Habits for Python Programs | Configuration, reproducibility | Reproduce a synthetic run and record versions. |
| 19 — Concurrency, Parallelism and Asynchronous Python | Threads, processes, task groups, cancellation, bounded HTTP | Demonstrate Module 19's bounded concurrent job runner and cleanup tests. |
| 20 — Advanced Testing and Test Architecture | Fakes, fault injection, contract tests | Use an event or barrier instead of arbitrary sleeps to establish ordering. |
| 21 — Profiling, Memory and Runtime Performance | Matched workloads, measurement overhead | Compare two runs with equal work and record median plus variation. |

Module 19 lesson anchors: `03-threading-threadpoolexecutor-futures-and-exception-propagation.md`, `04-multiprocessing-processpoolexecutor-pickling-and-main-guard.md`, `05-race-conditions-locks-deadlocks-and-thread-safety.md`, `06-queues-producer-consumer-patterns-and-backpressure.md`, `09-taskgroups-cancellation-timeouts-and-structured-concurrency.md`, `11-async-queues-semaphores-and-bounded-concurrency.md`, `13-async-http-client-timeouts-retries-and-resource-cleanup-with-mock-server.md`, `15-concurrency-shutdown-cancellation-and-resource-leak-tests.md`, `16-multiprocessing-start-methods-fork-spawn-and-forkserver.md`, and its project `01-bounded-concurrent-job-runner.md`. Review actual approved versions before admission. Reuse Stage 0 OS process/thread, socket, terminal, virtual-memory and file-descriptor knowledge; do not reteach those modules here.

### Diagnostic before building

Without AI assistance: draw a two-worker schedule for three jobs; calculate the retry count for a permanent failure and an eventual success; explain why `future.result(timeout=...)` cannot kill a running thread; identify where a response body must be closed. Record answers and correct gaps before beginning the concurrent runners. Do not mark these competencies complete merely by reading this brief.

## 4. Requirements and scope

### Functional requirements

| ID | Requirement | Acceptance observation |
|---|---|---|
| FR01 | Validate complete configuration and job set before creating clients or executors | Invalid flags/IDs make zero attempts. |
| FR02 | Sequential HTTP baseline | One active job, same client and policy as concurrent modes. |
| FR03 | Bounded threaded HTTP runner | At most C outstanding futures and C active attempts. |
| FR04 | Bounded asynchronous HTTP runner | At most C worker tasks, cooperative cancellation, no untracked tasks. |
| FR05 | CPU comparison runner | Same pure integer workload sequentially and with a spawn process pool; no HTTP in child. |
| FR06 | Strict response contract | 200 with valid JSON accepted; wrong ID/type, malformed or oversized body rejected. |
| FR07 | Explicit finite retry policy | Only approved temporary failures retry, no more than A attempts. |
| FR08 | Timeout/deadline enforcement | No attempt authorized after deadline is observed at the dispatch boundary; no late success accepted. |
| FR09 | Cancellation and cleanup | Stop admission, reconcile unstarted/in-flight jobs, join or await owned workers. |
| FR10 | Deterministic report | Exactly one terminal result per job in original order; sum of counts equals admitted jobs. |
| FR11 | Safe offline and local test modes | Mock is default; loopback requires explicit opt-in; no redirect/proxy/external access. |
| FR12 | Reproducible failure and performance experiments | Independent oracle, controlled faults, comparable workloads, measured rather than invented timings. |

### Non-functional requirements

| ID | Requirement | Measurable criterion |
|---|---|---|
| NFR01 | Bounded workload | N <= 32, C <= 8, A <= 3; maximum 96 request starts per run. |
| NFR02 | Bounded response | 4096 bytes of identity-encoded body maximum; reject larger payloads without unbounded buffering. |
| NFR03 | Deterministic core result | Same scripted outcomes and no deadline races produce byte-identical JSON across modes. |
| NFR04 | Safe diagnostics | No raw response body, URL credentials, headers, secrets or traceback on expected failures. |
| NFR05 | Lifecycle | All owned tasks/futures/clients and process workers settled or joined before normal completion. |
| NFR06 | Maintainability | Shared classification/retry logic, thin CLI, no duplicated business rules in runners. |
| NFR07 | Test isolation | Offline tests make no HTTP network connections; socket test binds only owned loopback ephemeral port. |
| NFR08 | Compatibility | Validate proposed Python 3.12/3.13 environments; portable spawn/main guard; record exact dependencies. |
| NFR09 | Honest performance | Equal workload, equal results, recorded environment and no fixed speedup guarantee. |

Non-goals: TLS certificate administration, public endpoints, OAuth, crawling, pagination, distributed queues, hard real-time execution, automatic failover, circuit-breaker framework, production rate-limiting, arbitrary remote-code execution or machine learning. No new tracked source files outside the original tree are required. Generated reports and evidence may be kept in an authorized external scratch directory or existing learning notes.

## 5. Technology stack and environment

| Tool | Role |
|---|---|
| CPython 3.12 and 3.13 (proposed) | Conventional GIL-enabled baseline; 3.12 is the minimum for the chosen curriculum baseline. |
| `httpx` 0.28.1 (candidate pin) | One library with sync/async clients, timeout categories, pooling, mock transport. |
| `concurrent.futures` | Thread and process executors and exception propagation. |
| `asyncio` | Event loop, fixed worker tasks, task group and timeout contexts. |
| `threading`, `multiprocessing` | Stop events, fixture locks and explicit spawn context. |
| `time`, `json`, `argparse`, `re` | Elapsed measurement, report serialization, CLI and bounded input parsing. |
| pytest | Parametrized tests, monkeypatch, fixtures and subprocess checks. |
| setuptools, pip, venv | Local installation; no public publishing. |
| `http.server` (test only) | Minimal owned loopback integration fixture, not a production server. |

Use a normal laptop, local filesystem and no GPU. Start with two workers; increase to four only after verifying capacity. Keep total workload within caps even in benchmarks. Dependency installation may require an approved package index or vetted local wheelhouse; runtime and tests use no internet API traffic. Verify package origin and exact resolved versions; do not blindly run installer commands suggested by an agent. Use `.venv` in an isolated project directory. Example POSIX setup after implementing the repository:

```bash
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install -e '.[test]'
python -m pip check
python -m pytest -q
```

On Windows use `py -3.12 -m venv .venv`, then `.venv\Scripts\python.exe -m pip install -e ".[test]"` and use that interpreter for subsequent commands. No change to execution policy, administrator permissions or firewall rules is required. Record Python, HTTPX, pytest, setuptools and transitive package versions. Use exact approved wheels for reproduction; metadata alone is not a lockfile.

## 6. Architecture and original repository structure

```text
07-concurrent-api-data-collector/
├── .env.example
├── .gitignore
├── README.md
├── acceptance-criteria.md
├── architecture-and-decisions.md
├── learning-notes.md
├── pyproject.toml
├── src/
│   └── collector/
│       ├── __init__.py
│       ├── async_runner.py
│       ├── cli.py
│       ├── client.py
│       ├── config.py
│       ├── process_runner.py
│       ├── retry.py
│       └── thread_runner.py
└── tests/
    ├── fixtures/
    │   └── README.md
    ├── test_client.py
    ├── test_concurrency.py
    ├── test_retry.py
    └── test_timeout_and_cancellation.py
```

Runtime data flow (not an import graph):

```mermaid
flowchart TD
 A[CLI and validated job IDs] --> B[Validated config and deadline]
 B --> C{Workload}
 C -->|HTTP| D[Sequential or thread or async runner]
 D --> E[Shared retry policy and sync or async client]
 E --> F[Offline mock or authorized loopback]
 F --> E
 E --> G[Terminal results]
 C -->|CPU| H[Sequential or spawn process pool]
 H --> G
 G --> I[Reconcile in input order and render JSON]
```

| File | Responsibility and verification |
|---|---|
| `.env.example` | Harmless defaults; no credentials and no implicit dotenv loading. |
| `.gitignore` | Ignore .venv, caches, build products, `.env` and scratch outputs; inspect tracked secrets separately. |
| `README.md` | Setup, modes, expected examples, stop/recovery instructions, limitations. |
| `acceptance-criteria.md` | Map FR/NFR/test IDs to observed evidence and unresolved blockers. |
| `architecture-and-decisions.md` | Record HTTPX, scheduler limits, retry semantics, timeout distinctions and process workload choice. |
| `learning-notes.md` | Independent traces, defects, experiment log, assistance disclosure. |
| `pyproject.toml` | Package metadata and runtime/test dependencies. |
| `__init__.py` | Minimal regular package; no import-time clients, pools, environment reads or requests. |
| `config.py` | Immutable config and job validation; no I/O except reading supplied environment mapping through caller. |
| `retry.py` | Pure classification/delay decisions, terminal reason rules, no actual sleep or network. |
| `client.py` | Sync/async attempt functions, validated response parsing, controlled mock fixture factory, job-level retry loops using shared policy. |
| `thread_runner.py` | Sequential and thread scheduling, stop event, owned executor lifecycle and reconciliation. |
| `async_runner.py` | Fixed worker task group, cooperative deadline and cancellation, reconciliation. |
| `process_runner.py` | Pure CPU function, bounded process comparison and safe spawn/join. No HTTP import required. |
| `cli.py` | Compose config and clients, own run boundaries, dispatch mode, output and exit status. |
| `tests/fixtures/README.md` | Document fixture definitions, synthetic origin, exact oracle, how to reset counters. |
| `tests/test_client.py` | Response/status/schema/transport and CLI/config admission checks, loopback integration. |
| `tests/test_concurrency.py` | Bound and account work, out-of-order completion, spawn equivalence, worker failure and import safety. |
| `tests/test_retry.py` | Retry classification, backoff/deadline and attempt count. |
| `tests/test_timeout_and_cancellation.py` | Slow response, cancellation before/after admission, resource closure, no abandoned work. |

Static import direction: `cli -> config, client, thread_runner, async_runner, process_runner`; `thread_runner/async_runner -> client, config, retry` as needed; `client -> config, retry`; `retry -> config` if needed; config and process runner do not import CLI. Avoid cyclic imports. For typed records use `NamedTuple` or small read-only-by-contract mappings (copy at ownership boundary); no extra models file. Parent coordinator owns the result map; workers return values or exceptions, never write stdout. Protect mutable mock counters using a lock for sync mode and non-awaiting update sections in one event loop for async mode. Do not hold a lock during network I/O or backoff.

### ADR prompts

1. Why one shared HTTP library instead of different sync/async libraries? Equivalent API semantics versus dependency exposure.
2. Why fixed workers with bounded job count instead of one task per arbitrary input? Simpler lifecycle and bounded admission versus possible head-of-line delay.
3. Why use processes only for CPU comparison? Serialization/startup cost and isolation versus parallel execution of conventional CPython bytecode.
4. Why offline default? Repeatable failure scripts, zero external traffic versus no real socket behavior in mocks.
5. Why no hard thread kill? Running futures cannot be preempted safely by the executor; use cooperative cancellation and wait for cleanup.

## 7. Input, response and result contracts

### Job input

A job is a unique item ID matching ASCII `[A-Z][A-Z0-9_-]{0,15}`. No URL, hostname, path traversal, query, fragment, whitespace or Unicode lookalike accepted. Validate N=1–32 and no duplicates before scheduling. Input order is authoritative. The only HTTP method is GET to `/items/{id}` at the constructed origin. Default origin is `http://collector.invalid` handled exclusively by an injected offline transport. Local origin is `http://127.0.0.1:<approved-port>`; do not parse arbitrary user URLs. No arbitrary endpoint list is accepted.

### Response

Successful response: exact status 200, `Content-Type: application/json` (optional charset only UTF-8), `Content-Encoding` absent or `identity`, no `Set-Cookie` (run-fatal policy, see §10), strict UTF-8 and exact JSON object fields `id`, `value`. Example:

```json
{"id":"A","value":10}
```

`id` exactly matches requested ID; `value` must be an exact Python `int` (not bool), 0–1,000,000 inclusive. Reject extra/missing keys, duplicate JSON keys (use `object_pairs_hook`), NaN/Infinity (`parse_constant` rejection), decoding/parse errors and excessively nested malformed inputs (handle parser `RecursionError` as invalid data only at the parser boundary). Do not return raw data for invalid records. Check the cookie prohibition on every status before classification. Validate content type and encoding for 200 before parsing; for non-200 classify status without reading or logging its body. Never execute or deserialize arbitrary objects from responses.

Stream body bytes via `iter_raw()` / `aiter_raw()` with a bounded chunk size (e.g. 1024), counting received bytes before appending; reject if count would exceed 4096. Request `Accept-Encoding: identity`; reject compressed content before reading. If `Content-Length` supplied for 200, require one nonnegative decimal value and reject if greater than cap; actual bytes must still be checked, and mismatch is an invalid response or protocol error, not success. Avoid `response.json()` on unrestricted network responses. Mock fixtures using preloaded content may be already consumed by HTTPX; for streamed-body tests construct custom `SyncByteStream`/`AsyncByteStream` responses, not preloaded bytes; otherwise normalize preloaded mock bytes through the same size check, only for trusted offline fixtures. No claim of exact total process memory bound from body limit alone (transport buffers, JSON objects and overhead remain).

### Result record

| Field | Type and semantics |
|---|---|
| `id` | Original validated ID. |
| `status` | `ok`, `failed`, `deadline`, or `cancelled`. |
| `attempts` | Integer 0–A; increments once immediately before dispatching an actual attempt at client boundary (not when merely scheduled). |
| `value` | Valid integer for `ok`; null otherwise. |
| `reason` | null for `ok`; stable code otherwise. |

Reasons: `HTTP_PERMANENT`, `INVALID_RESPONSE`, `BODY_LIMIT`, `TRANSPORT_PERMANENT`, `RETRY_EXHAUSTED`, `RETRY_AFTER_UNSUPPORTED`, `DEADLINE`, `CANCELLED`. A failed result may have no value; zero is a valid successful value, not a failure sentinel. Unexpected implementation faults are run-level failures (exit 4), not ordinary data rejections; preserve error class internally for debugging, do not fabricate ordinary result rows. `attempts` counts application-level dispatches, not guaranteed server receipt or wire transmissions. Disable hidden HTTP transport retries and redirects. Track attempt-start instrumentation before await/send in the scheduler's owned per-job ledger so cancellation cannot lose the count.

Run result is one JSON object with exact keys `submitted`, `ok`, `failed`, `deadline`, `cancelled`, `total_attempts`, `results`. Counts are nonnegative integers and `submitted = ok + failed + deadline + cancelled = len(results)`. Sum attempts to `total_attempts`. Here submitted means admitted job set, not executor-submitted futures. No timestamps, timings, mode or randomized data in core report; performance measurements go separately to learning notes. Serialize with `json.dumps(report, sort_keys=True, ensure_ascii=True, allow_nan=False, separators=(',', ':'))` plus newline. A completed run can contain failures. Fatal errors produce no success report; partial stdout on output device failure is not a valid report and cannot be retracted.

### Internal interfaces (implementation target)

```python
# Interface sketch: names represent the future modules, not runnable imports.
# Config, Job, Attempt, Result and RetryDecision are internal typed value records.
# Clock is a callable returning seconds from a monotonic clock.
# Stop callbacks/events are owned by the runner; no global cancellation state.
```

| Module | Interface and obligations |
|---|---|
| config | `parse_config(args, environ) -> Config`; `validate_ids(ids) -> tuple[str, ...]`; raise explicit configuration error before I/O. |
| retry | `decide_retry(attempt, failure_kind, retry_after, remaining, config) -> RetryDecision`; pure, finite, no sleep. |
| client | `attempt_sync(client, job_id, remaining, config, stop, clock) -> Attempt`; `async attempt_async(client, job_id, remaining, config, clock) -> Attempt`; no hidden retries. |
| client | `collect_sync(client, job_id, config, deadline, stop, clock, wait, counter) -> Result`; `async collect_async(client, job_id, config, deadline, clock, sleep, counter) -> Result`; shared rules, stop/deadline checks and context closure. |
| thread_runner | `run_sequential(ids, config, client_factory, stop) -> report`; `run_threaded(ids, config, client_factory, stop) -> report`; own sync client and pool, no worker stdout. |
| async_runner | `async run_async(ids, config, client_factory) -> report`; own async client and task group; external cancellation propagates after cleanup. |
| process_runner | `sum_squares(n: int) -> int`; `run_cpu(sizes, workers, mode) -> list[int]`; validate bounded integer inputs; no client or event loop passed to child. |
| cli | `main(argv=None) -> int`; `if __name__ == '__main__': raise SystemExit(main())`; create actual resources only inside run path. |

`Attempt` is a success value or a classified failure with optional raw Retry-After header (never emitted); it is not terminal until retry policy decides. The `counter` is per-job and single-writer except final read after join; for test instrumentation use protected snapshots. `client_factory` constructs the appropriate admitted client inside runner context. A runner's deadline starts after configuration and fixture setup, before opening client and admitting any job. All use the same clock domain; async timeout uses remaining duration, not mixing absolute event-loop and monotonic timestamps.

## 8. Command contract and worked examples

### CLI syntax

```text
collector collect --mode sequential|thread|async --ids A B C D E F [options]
collector cpu --mode sequential|process --sizes 3 5 10 [--workers 2]
```

Default `collect` mode sequential, default fixture `baseline`, default transport mock. `--ids` required; no implicit external service. Options: `--fixture baseline|healthy`, `--transport mock|loopback`, `--port N`, `--authorize-loopback`, `--workers N`, `--max-attempts N`, `--timeout-ms N`, `--deadline-ms N`, `--backoff-ms N`. For loopback the same fixture protocol must be implemented by owned server; fixture flag identifies expected test workload, not arbitrary server behavior. Reject loopback without both port and authorization; reject port/authorization in mock mode. CPU supports only sizes/workers/mode, no HTTP options. Sequential effective workers =1; reject an explicit worker count >1 in sequential mode, ignore worker environment setting for sequential mode (document this rule). CLI syntax mistakes exit 2; `--help` exits 0 without I/O. Run mode selection validated before scheduling.

### Offline baseline fixture (synthetic)

Each run creates fresh per-ID counters, and scripted outcome advances only for actual dispatched attempt. Mock never accesses network, unknown ID under baseline is rejected before admission. Fixture definitions live in `client.py`; independent literal expected results in tests and fixture README. Healthy fixture accepts any valid ID and returns value 1 for each; used for matched benchmarks with controlled delay. Baseline fixture allows an ordered subset of A–F. In the healthy fixture benchmark, inject the 50 ms wait only through an explicit internal test/benchmark factory, not a CLI option.

| ID | Attempt 1 | Attempt 2 | Attempt 3 | Expected terminal |
|---|---|---|---|---|
| A | 200, value 10 | — | — | ok, 1 |
| B | 503 | 200, value 20 | — | ok, 2 |
| C | 404 | — | — | failed, 1, HTTP_PERMANENT |
| D | ReadTimeout | ReadTimeout | ReadTimeout | failed, 3, RETRY_EXHAUSTED |
| E | 200, value true | — | — | failed, 1, INVALID_RESPONSE |
| F | 503, Retry-After: 0 | 503 | 200, value 40 | ok, 3 |

No real waiting is needed for simulated timeout exceptions; the baseline uses default delays and enough deadline headroom. The oracle is conditional on no external cancellation and no scheduling deadline expiry; if real environment exceeds budget, report actual deadline outcomes and investigate, not inflate budget silently. Expected commands after implementation:

```bash
collector collect --mode sequential --ids A B C D E F
collector collect --mode thread --workers 2 --ids A B C D E F
collector collect --mode async --workers 2 --ids A B C D E F
```

Expected output shown pretty-printed for reading; actual stdout is one compact line:

```json
{
  "submitted": 6,
  "ok": 3,
  "failed": 3,
  "deadline": 0,
  "cancelled": 0,
  "total_attempts": 11,
  "results": [
    {"id":"A","status":"ok","attempts":1,"value":10,"reason":null},
    {"id":"B","status":"ok","attempts":2,"value":20,"reason":null},
    {"id":"C","status":"failed","attempts":1,"value":null,"reason":"HTTP_PERMANENT"},
    {"id":"D","status":"failed","attempts":3,"value":null,"reason":"RETRY_EXHAUSTED"},
    {"id":"E","status":"failed","attempts":1,"value":null,"reason":"INVALID_RESPONSE"},
    {"id":"F","status":"ok","attempts":3,"value":40,"reason":null}
  ]
}
```

Expected exit 1 (partial job failures). With `--max-attempts 2`, D and F exhaust retries at 2; A and B succeed. Totals: 6 submitted, 2 ok, 4 failed, 9 attempts. With the default policy, B, D and F each wait 50 ms before their first retry; D and F wait 100 ms before their second retry only when allowed. With `--max-attempts 1`, A alone succeeds; 6 attempts. Validate these manually before implementation.

### CPU experiment

Sum integers squared from 1 through n, inclusive, using a loop in the worker (not closed form). The formula `n(n+1)(2n+1)/6` is an independent oracle. Allow 1–8 sizes, 0–1,000,000 each, sum of sizes <= 4,000,000. Workers 1–4. Duplicate sizes are valid because position identifies CPU job. No HTTP in process runner. `collector cpu --mode sequential --sizes 3 5 10` and `collector cpu --mode process --workers 2 --sizes 3 5 10` both output `{"results":[14,55,385],"submitted":3}` (compact sorted keys) with exit 0. CPU expected failures are configuration errors; unexpected worker faults exit 4. CPU operation has bounded work rather than a guaranteed wall-clock deadline; Ctrl+C stops admission and joins owned running work before exit 130.

### Exit status contract

| Code | Meaning |
|---:|---|
| 0 | All HTTP jobs ok, or CPU comparison completed, or help. |
| 1 | Completed HTTP report contains failed/deadline jobs (without operator interruption). |
| 2 | CLI/configuration/admission failure before I/O. |
| 4 | Unexpected run-level fault or output/cleanup failure; no valid normal report. |
| 130 | Operator interruption; no normal report required; wait for owned cleanup on cooperative single interrupt. |

Cancellation exercise uses internal stop/cancel injection and inspects terminal ledger after cleanup (see §10); not a separate public CLI flag. If stop event intentionally requested by a sync test runner, return reconciled cancellation report (not exposed through the CLI); CLI interrupt is handled separately as exit 130, not normal success. Repeated forceful interruption/OS kill may prevent cleanup; do not claim otherwise.

## 9. Configuration, resource limits and network admission

| Parameter | Default | Allowed range |
|---|---:|---|
| workers (concurrent HTTP) | 2 | 1–8 |
| max_attempts | 3 | 1–3 |
| timeout_ms (each HTTPX phase) | 250 | 10–1000 |
| deadline_ms (whole HTTP run) | 5000 | 100–15000 |
| backoff_ms | 50 | 1–250 |
| backoff cap | 500 | fixed |
| maximum Retry-After accepted | 1000 ms | fixed |
| body bytes | 4096 | fixed |
| admitted HTTP jobs | 32 | fixed max |

For `--fixture healthy`, the default offline handler returns immediately; only the benchmark injects a controlled wait. The maximum attempt count includes the first attempt. Phase timeout may exceed remaining deadline; clamp to positive remaining at dispatch. Config values are canonical ASCII decimal integers, no floats, signs, scientific notation or Boolean strings. Programmatic config validates exact integers, not bool; never trust annotations. Environment precedence explicit CLI > recognized environment > defaults. Validate resolved settings, not ignored overridden values; unknown `COLLECTOR_` names are rejected (catch typos). No environment variables can enable loopback or set destination; explicit flags required. `.env.example` is documentation, not automatically loaded:

```dotenv
COLLECTOR_WORKERS=2
COLLECTOR_MAX_ATTEMPTS=3
COLLECTOR_TIMEOUT_MS=250
COLLECTOR_DEADLINE_MS=5000
COLLECTOR_BACKOFF_MS=50
```

CPU workers default 2 for process, 1 for sequential; CPU ignores collector HTTP environment configuration. Mode validation must be explicit and consistent. Candidate package metadata for `pyproject.toml` (verify actual supported versions before freeze):

```toml
[build-system]
requires = ["setuptools>=68"]
build-backend = "setuptools.build_meta"

[project]
name = "local-api-collector-lab"
version = "0.1.0"
requires-python = ">=3.12,<3.14"
dependencies = ["httpx==0.28.1"]

[project.optional-dependencies]
test = ["pytest>=8,<9"]

[project.scripts]
collector = "collector.cli:main"

[tool.setuptools.packages.find]
where = ["src"]

[tool.pytest.ini_options]
testpaths = ["tests"]
addopts = "-ra"
```

Do not publish this illustrative distribution name. Test async functions using synchronous pytest tests invoking `asyncio.run` (not requiring pytest-asyncio); process tests use importable top-level workers and spawned interpreter, not interactive notebooks. Record exact tested dependency resolution separately.

### Network policy

- Default transport is an explicitly injected `MockTransport` for all requests, not a selective mount with network fallback. Verify both sync and async mocks. Never pass user-provided absolute URLs to the transport.
- For owned integration only, construct a server bound to `127.0.0.1` and port 0 (OS selects port); obtain bound port directly from fixture. Run explicit authorization flags only against that fixture; no port scanning or arbitrary localhost probes. No hostname resolution, remote host, TLS bypass, proxy, redirect following or credentials. Loopback is still a network action and is not automatically safe merely because it is local.
- `trust_env=False`, `follow_redirects=False`, `http2=False`, `Accept-Encoding: identity`, explicit timeout and `Limits(max_connections=C, max_keepalive_connections=C)` with C effective worker count. Use default TLS verification even though approved loopback uses plain HTTP. For real transports set `retries=0`; do not add implicit authentication hooks or retries. Server sends no cookies; treat unexpected `Set-Cookie` on any status as a run-fatal policy violation; HTTPX cookie storage can occur automatically, so use only trusted mock/local server, never issue credentials, stop admission on detection, drain/join and discard the client. Do not mutate the shared cookie jar concurrently or claim arbitrary server isolation.
- Do not accept path fragments or arbitrary headers. Mock/local server owns synthetic data and never reads system files. Integration server handler does not implement arbitrary file serving; close and join server resources in fixture teardown. A local server is not a hardened production service.
- Keep a request-start counter and peak in-flight counter in tests. With N jobs and A attempts, at most N*A application attempts; retries consume the same worker slot. No nested executor, speculative duplicate or unbounded retry queue. This is not a requests-per-second limit or exact bound on underlying network packets.

## 10. Algorithms, state and correctness reasoning

### 10.1 Shared retry policy

| Outcome | Retry decision |
|---|---|
| 200 + valid response | Terminal ok if before deadline and not stopped. |
| 408, 429, 502, 503, 504 | Temporary; eligible within budget. |
| `httpx.ConnectTimeout`, `httpx.ReadTimeout`, `httpx.ConnectError`, `httpx.ReadError` | Temporary for this safe GET-only lab. |
| Other HTTP status (including 3xx, 204, 400, 401, 403, 404, 500) | Terminal HTTP_PERMANENT (project policy, not universal protocol rule). |
| Invalid JSON, wrong ID, unsupported encoding/type | Terminal INVALID_RESPONSE. |
| Oversized body | Terminal BODY_LIMIT. |
| Other HTTPX transport/protocol errors including PoolTimeout | Terminal TRANSPORT_PERMANENT; diagnose rather than multiply overload. |
| Unexpected Set-Cookie on any status | Run-level policy violation, stop and join, exit 4. No further attempts after detection/stop is observed; already-started concurrent requests may finish. |
| Unknown implementation error | Propagate as run-level failure; do not catch all exceptions and retry. |

For this project only, retry eligible statuses may carry one `Retry-After` header containing ASCII decimal delay-seconds 0 or 1. Reject duplicate, noncanonical (only the exact strings `0` and `1` after HTTP field whitespace trimming are accepted), HTTP-date or larger value with `RETRY_AFTER_UNSUPPORTED` when another attempt would otherwise be allowed. HTTP permits HTTP-date; this lab deliberately declines that form instead of ignoring it or retrying early. For absent header use calculated backoff. Check status and classify first; Retry-After on noneligible outcomes has no effect. After attempt k (1-based): `base_delay_ms=min(500, backoff_ms * 2**(k-1))`; `delay_ms=max(base_delay_ms, retry_after_seconds*1000)` if header accepted. No random jitter in deterministic core; discuss why randomized jitter and server-side budgets are desirable in production but do not add them here.

Order at decision boundaries: fatal exception propagates; cooperative stop wins over deadline; at `now >= deadline` use `deadline`; otherwise accept valid success or permanent failure; if temporary and `k >= A`, return RETRY_EXHAUSTED; otherwise validate Retry-After and compute delay; if `delay >= remaining` return DEADLINE without sleeping or starting retry. After wait, check stop and deadline again before dispatch. In sync wait use `stop.wait(delay_seconds)` to wake on cancellation; async sleep uses `await asyncio.sleep`. Response/client context must close before waiting. Never sleep while holding locks. For a valid outcome arriving at exactly deadline it is late and discarded.

Self-contained reasoning exercise (run separately; not implementation):

```python
from itertools import product

for base, attempt in product((50, 250), (1, 2, 3)):
    delay = min(500, base * 2 ** (attempt - 1))
    print(base, attempt, delay)
```

Expected delay rows: (50,1,50), (50,2,100), (50,3,200), (250,1,250), (250,2,500), (250,3,500). The third delay is never slept with A=3 because budget is exhausted. With remaining exactly 100 ms and delay 100 ms, do not retry. With Retry-After 1 second and remaining 900 ms, return DEADLINE without retry. With remaining 1500 ms, wait 1000 ms then recheck. A monotonic clock is for elapsed intervals, not wall-clock dates.

### 10.2 Job and runner lifecycle

State machine: admitted -> running attempt -> retry wait -> running attempt (bounded) -> terminal. Admitted jobs may become deadline/cancelled before their first attempt (attempts=0). Each dispatch checks a fresh deadline and stop state immediately before entering the transport boundary; scheduling or OS preemption between the check and actual I/O can still delay dispatch. The invariant is no dispatch authorized after the boundary check observes expiry, not an atomic guarantee about wall-clock socket activity. Exactly one terminal entry per ID. No worker may overwrite an existing terminal entry. Stop/deadline causes remaining unstarted IDs to be filled by coordinator only after started work has settled. Never count an unstarted job as a failed HTTP request. A fatal run-level fault is not a normal reconciliation report; retain diagnostic ledger in test evidence.

Sequential: open one sync client, iterate IDs, check deadline/stop, invoke `collect_sync`, store returned results, fill undispatched IDs, close client, reconcile. Threaded: create bounded executor with C workers, submit at most C futures, maintain future-to-ID mapping, wait for first completion in bounded polling intervals (e.g. 25 ms, not a throughput target), consume `future.result()` and refill only while stop/deadline absent. Check stop before every dispatch even in workers. A cancelled pending future returns zero attempts if never dispatched. On stop/deadline stop refill, cancel not-started futures, set stop event for operator/fatal cancellation (not merely deadline; preserve distinction), drain running futures and shut down with `wait=True, cancel_futures=True`. If fatal, stop immediately upon observation, cancel pending, drain and propagate original fault. Keep shared client open until all workers settle; close afterward. Avoid worker waiting for another future in same pool. Guard any shared instrumentation. Output only in parent.

Async: open one `AsyncClient` with `async with`, run C (or min(C,N)) fixed workers in `TaskGroup`. Workers claim next ID by a non-awaiting cursor increment in one event loop, then await the job. No task per unbounded input; bounded job list already validated. Place group inside `asyncio.timeout(remaining_seconds)` for run budget. On timeout, context cancels workers and waits for group cleanup, then map unfinished IDs to DEADLINE; preserve results committed before deadline. At each async attempt rely on the enclosing whole-run timeout plus HTTPX phase timeouts clamped to remaining budget. Do not introduce a separate total-attempt cap. Phase timeouts apply in both runners; async whole-run cancellation is cooperative, unlike the sync runner’s boundary checks. On parent cancellation propagate `CancelledError` after cleanup; tests can inspect a passed attempt ledger and reconcile unfinished IDs as CANCELLED after owned group exit. Do not swallow `CancelledError` or use detached tasks/shield to keep requests alive. Ordinary expected failures return results; unexpected child exception propagates through `TaskGroup` (possibly `ExceptionGroup`), causing sibling cancellation. Do not map arbitrary child bugs to transient HTTP failure. Async client closes only after task group exits.

**Important distinction:** HTTPX phase timeouts bound individual waits, not the complete HTTP request. Sync mode checks clock before/after dispatch and between body chunks, but a blocking read or header parsing may overrun the run deadline, and joining a stuck thread may take arbitrarily longer. No claim of strict upper bound for thread shutdown or hard real-time completion. Owned lab server must provide finite behavior and close sockets in teardown; tests supervise the entire process with a generous outer watchdog (30 s for small isolated exercises), kill only that disposable child if necessary, mark failure and investigate rather than report clean shutdown. Async timeouts are cooperative and may overrun during cleanup or blocking code; no blocking calls in async workers. Remote server work may persist even after client cancellation; no claim of remote rollback.

### 10.3 CPU runner

```python
def sum_squares(n: int) -> int:
    total = 0
    for i in range(1, n + 1):
        total += i * i
    return total

assert [sum_squares(n) for n in (0, 3, 5, 10)] == [0, 14, 55, 385]
```

Validate input at parent admission; worker assumes validated size. Use top-level worker in `process_runner.py`, `multiprocessing.get_context('spawn')`, `ProcessPoolExecutor(max_workers=C, mp_context=ctx)`. Keep at most C outstanding futures; return values by original index. Pass only bounded integers, never client instances, locks or untrusted pickle. Ensure guarded CLI entry point; no process startup on import. On failure stop submission, cancel pending, join running work, propagate error. Python 3.12/3.13 running process futures cannot be assumed cancellable; no newer terminate/kill API required. In conventional GIL-enabled CPython threads generally do not speed pure Python CPU loops; processes may, subject to startup, IPC, scheduling, CPU quota and workload size. Native code that releases GIL and other runtimes differ.

### 10.4 Correctness invariants

| Invariant | Reasoning / verification |
|---|---|
| Unique terminal ID | Validate duplicates before start; parent insert-once result map, final ordered lookup. |
| Attempt bound | Increment only at dispatch; initial k=0; retry guard k<A; no hidden retries. |
| Deadline | Check `now >= D` at admission, attempt start, wait decision and response acceptance; no late success. |
| Worker bound | Fixed pool/group, bounded submitted futures; each worker owns at most one request including wait. |
| Resource lifetime | Response closes before retry; worker scope before client close; executor/group exits before normal report. |
| Accounting | Every admitted ID terminal or explicitly fatal run; report reconciliation checked before output. |
| No unsafe destinations | Construct fixed origin and validated path only; mock default, no redirects/proxies. |
| CPU equivalence | Function deterministic in n, no shared writes; independently use sum formula. |

## 11. Guided implementation and independent tasks

| Milestone | Build sequence | Required evidence before advancing |
|---|---|---|
| M1 | Write requirements, fixture table, manual traces, config validation | Independent expected rows and rejected-input tests before network code. |
| M2 | Build sync/async one-attempt adapters; offline transport factory | Valid and invalid response tests, stream cap and closure evidence. |
| M3 | Implement retry decisions and sequential baseline | Fake-clock exact backoff/deadline tests, baseline and max-attempt override. |
| M4 | Thread runner with bounded outstanding work | Event-gated tests for peak and out-of-order completion, join evidence. |
| M5 | Async runner and cancellation | TaskGroup failure and deadline tests, no detached tasks, client closure. |
| M6 | Spawn process runner and owned loopback integration | CPU formula equivalence and import safety; local socket timeouts and cleanup. |
| M7 | Compare matched workloads, docs, independent assessment | Actual measurements, full tests, fresh unseen defect repair, clean environment reproduction. |

Guided exercise: trace B (503 then success) with virtual clock 0 ms, backoff 50 ms, attempt duration 10 ms each; first failure at 10, retry starts 60, success at 70. With deadline 60, retry denied exactly at boundary (delay >= remaining at first failure). Trace C separately to demonstrate no backoff. Then implement policy using pure functions and test without HTTP. Build sync first, adapt to async without duplicating status rules. Do not copy an agent's entire scheduler; write and explain state ownership yourself.

Independent tasks (no AI): (1) add an independent test for a 429 followed by success and verify attempts, (2) repair a provided off-by-one retry mutation without altering the oracle, (3) make an out-of-order task schedule produce original input order, (4) explain and demonstrate cancellation while awaiting a response versus while waiting in backoff, (5) predict CPU result for n=12 then run both modes. A mentor or learner's own sealed pre-written test should introduce a fresh variation after guided examples. Record assistance separately for each step.

## 12. Testing and independent oracle

Use pytest parametrization, monkeypatch and injected clocks/sleepers. Do not generate expected values by calling the code under test. Freeze literal expected outcomes before implementation; use independent formula for CPU. For fake-clock retry tests isolate one job; a single global fake time advanced concurrently by all workers changes semantics and is not a reliable deadline oracle. Use real monotonic time only for integration with generous bounds; deterministic gates use synchronization, not arbitrary `sleep` assertions. For offline network denial tests intercept real HTTP transports or outbound socket connect calls rather than banning all socket creation (asyncio may use internal wakeup sockets). MockTransport does not prove real socket timeouts, pooling behavior, DNS or cancellation of network I/O: deliberately raise exceptions for unit classification, separately exercise owned local server for actual timeout behavior. Instrument attempts, open/close events and peak worker count. On test failure always release blocked gates in `finally`, then join/await; run potentially hanging exercises in disposable subprocess with watchdog.

### Planned test scenarios

| ID | Test file (prefix omitted) | Scenario and expected observation |
|---|---|---|
| T01 | client | Invalid config, unknown option, duplicate ID, N=33; no client factory invocation. |
| T02 | client | ID path traversal, slash, percent, Unicode, absolute URL rejected before any send. |
| T03 | client | Mock default; deny real HTTP network connect in offline suite; no fallback. Allow event-loop internal wakeup socketpairs. |
| T04 | client | Loopback missing authorization or port; reject; arbitrary destination unsupported. |
| T05 | client | Environment precedence, unknown variable, bounds, bool programmatic input. |
| T06 | client | 200 valid 0 and 1,000,000 accepted. |
| T07 | client | True, float, string, negative and >1,000,000 rejected. |
| T08 | client | Wrong ID, missing or unknown keys, duplicate keys, JSON non-object rejected. |
| T09 | client | Invalid UTF-8, NaN/Infinity, deep malformed data rejected. |
| T10 | client | Wrong media type, charset or compressed body rejected. |
| T11 | client | Exact cap body (JSON padded with spaces) accepted; cap+1 rejected with context closed. |
| T12 | client | Absent, invalid, repeated, oversized or mismatched Content-Length handled per contract. |
| T13 | client | 302 with external Location never followed; one attempt, permanent failure. |
| T14 | client | Unexpected Set-Cookie triggers fatal policy stop, no normal report. |
| T15 | retry | All enumerated temporary statuses and transport classes retry when allowed. |
| T16 | retry | Permanent statuses/transport classes and invalid schema stop after one. |
| T17 | retry | A=1,2,3 inclusive maximum; no extra attempt on exhaustion. |
| T18 | retry | Backoff values, cap and Retry-After 0/1 seconds with max rule. |
| T19 | retry | Retry-After date, malformed, repeated, >1 second unsupported; exhausted budget takes priority. |
| T20 | retry | Remaining below/equal/above delay; no sleep if insufficient; recheck after wait. |
| T21 | retry | Response arrives at exact deadline; no late success. |
| T22 | concurrency | Six-job baseline across three modes; exact independent JSON oracle. |
| T23 | concurrency | A=2 override and A=1 override; exact counts and rows. |
| T24 | concurrency | C=1 and C=2/8, N below C; instrument maximum outstanding and attempts. |
| T25 | concurrency | Gate two workers; third not admitted until one completes; release in finally. |
| T26 | concurrency | Force later ID to finish first; ordered report unchanged. |
| T27 | concurrency | Per-ID scripted counters reset each run and no duplicate result keys. |
| T28 | concurrency | Unexpected worker error propagates; siblings stopped/drained; no valid report. |
| T29 | concurrency | Spawn CPU results for 0,3,5,10 and random bounded fixed-seed cases match formula. |
| T30 | concurrency | CPU duplicate sizes preserve positions; over-budget/negative sizes denied. |
| T31 | concurrency | Child worker exception reaches parent; process pool joined. |
| T32 | concurrency | Import package/CLI/worker without opening client or pool; guarded subprocess execution. |
| T33 | timeout_and_cancellation | Async parent cancellation while request suspended; `finally` closes response, no owned pending tasks. |
| T34 | timeout_and_cancellation | Async group deadline with pending work; unstarted attempts zero; count reconciles. |
| T35 | timeout_and_cancellation | Cancel during async backoff; no additional dispatch. |
| T36 | timeout_and_cancellation | Thread stop during backoff wakes wait; no retry. |
| T37 | timeout_and_cancellation | Thread stop during in-flight gated request: cannot kill, release gate, join, no late success. |
| T38 | timeout_and_cancellation | Deadline with running sync attempt; result discarded on return, join not falsely instantaneous. |
| T39 | timeout_and_cancellation | Pre-admission cancellation; all terminal cancelled, zero attempts; repeated cleanup. |
| T40 | timeout_and_cancellation | Owned loopback server deliberately delays headers/body to trigger phase timeout; close/join server and clients. |
| T41 | timeout_and_cancellation | Owned loopback sends body chunks with finite delays; show inactivity timeout differs from total run deadline. |
| T42 | client | CLI success/partial/fatal/interrupt output and exit code; stderr has safe diagnostics; no broken report claim. |

For tests T25–T26, use events/barriers (`threading.Event`, `asyncio.Event`) and a finite watchdog; observe start/completion events instead of guessing from elapsed time. Instrument submitted-but-unsettled futures as well as active HTTP attempts. A semaphore alone may limit active requests but still allocate many tasks; test fixed worker count. For T33–T35 keep references to owned task handles or instrument task factory within test; inspect after scope exit, not count unrelated event loop tasks. On fatal exception check original error type/cause or ExceptionGroup contents. For T40–41 use fixture-owned `ThreadingHTTPServer` with non-daemon request threads, explicit `shutdown()` called outside serve thread, `server_close()` and join; ensure handlers have finite waits and release their gates in `finally`. For external interrupt test, use supervised disposable child; signal support differs across OS, document actual platform and do not claim unsupported Windows behavior. Unit-level stop injection remains required on every target.

### Mutation checks

Intentionally change retry guard from `< A` to `<= A`, skip response ID validation, omit client close, convert async worker to blocking `time.sleep`, or append completion-order results. At least one relevant test must fail for each mutation. Restore code and rerun; do not change expected results, skip tests, mock the function being assessed, or claim a pass from test collection alone. Hold out at least one independently written retry/cancellation case unknown to implementation author (or seal self-authored cases before coding; disclose weaker independence).

## 13. Performance, resource management, security and trade-offs

### Complexity and resource reasoning

Let N be admitted jobs, C workers, A maximum attempts, B body limit, and K total CPU loop iterations. HTTP request starts <= N*A; processing work for valid bounded response bytes is O(N*A*B) as a coarse upper bound excluding transport/parser internals and network waits. Result and job storage O(N); active body buffers O(C*B), plus HTTP/parser/client/executor overhead. Sorting keys inside fixed-size result objects does not require sorting job list; reconstruct via original IDs in expected O(N) dict operations (not worst-case hash guarantee). CPU loop performs O(K) iterations and constant number of integer variables per worker; integer arithmetic cost depends on bit length; process startup and serialization are additional. Total process memory can be much larger than parent memory alone. No unbounded file or dataset processing is taught here.

Illustrative scheduling: six equal 100 ms independent I/O waits, no overhead, no retries, two workers: sequential 600 ms; ideal two-worker 300 ms; theoretical 2x speedup. This is a hypothetical lower-overhead schedule, not measured performance. In real networks server capacity, connection reuse, scheduler, retries and queueing dominate. Threads can overlap blocking I/O; async can reduce thread overhead at high concurrency but must not block the event loop; processes consume extra memory and startup cost. Small workloads may favor sequential execution.

### Matched benchmark procedure

1. Use healthy fixture with same N=8 IDs, value 1, one synthetic 50 ms wait per attempt, no failures, C=2 and deadline 5000 ms. Sync mock uses interruptible delay at boundary; async mock awaits delay. This measures scheduler plus mock stack, not actual network throughput. Separately repeat with the same owned loopback workload if authorized; keep server delay and connection policy consistent and restart fixture state.
2. One warm-up per mode, then at least five repetitions each in rotated order; do not overlap benchmark runs. Record actual effective worker count, Python/dependencies, hardware/OS, power mode, workload, exact configuration and whether pool/client creation included (include setup/cleanup in timed interval, consistently). Use `time.perf_counter()` at start and after cleanup. Validate all reports before accepting measurements; failures excluded only with documented reason and rerun, not silently dropped.
3. Record raw elapsed seconds, median, min/max, throughput `N/elapsed` (only fully successful matched runs), peak active attempts, and result equivalence. Report speedup as median sequential / median concurrent; no speed target. Distinguish synthetic/mock from loopback observations.
4. CPU comparison uses e.g. four sizes of 250,000 (sum 1,000,000 <= cap), same function sequential/process, include spawn and cleanup, compare exact results. Do not compare HTTP timing to CPU timing as a speedup. If overhead dominates explain it; no need to increase beyond budget.
5. Observe memory using appropriate local tooling learned in Module 21. `tracemalloc` covers Python allocations in the observed process, not full native/child RSS; record scope. Do not claim a leak merely from one RSS increase. Repeat controlled run/cleanup and inspect owned task/thread/process lifecycle; note OS caching and resource limitations.

| Mode | Raw times (s) | Median | Min/max | Throughput | Peak workers | Oracle match |
|---|---|---|---|---|---|---|
| HTTP sequential | learner records | | | | | |
| HTTP threads | learner records | | | | | |
| HTTP async | learner records | | | | | |
| CPU sequential | learner records | | | n/a | | |
| CPU processes | learner records | | | n/a | | |

### Operational safety

No authorization headers, tokens, personal data or actual service credentials. Do not run against an external API, company system or arbitrary local port. A GET is defined as safe/idempotent at the protocol semantic level but a real endpoint may violate that assumption; only controlled fixture routes are allowed. Retry can amplify load, so count all attempts and never increase budget to mask a defect. Do not disable timeouts, bypass redirect restrictions or use a third-party proxy. HTTPX may persist cookies; contract prohibits them and stops on observed unexpected cookie, but concurrent already-started work cannot be undone. Treat owned endpoint as trusted synthetic service; this is not general SSRF protection for untrusted targets. If a server is compromised or misbehaving, stop, isolate and investigate, do not continue testing it.

A response context closes on exception, cancellation or early exit. Client closes after workers drain. Executor shutdown waits for running work; task-group scope waits for children. Use bounded subprocess watchdog only for learner-owned tests, not for arbitrary process termination. Do not use `kill -9` on unrelated processes. Stop local test server and remove only your own temporary evidence artifacts after preserving redacted results; no sudo, open firewall or remote action. Expected direct API cost is zero; dependency installation costs/network require separate approval. No persistent data writes by runtime beyond console output; saving a report is an operator action in scratch workspace.

## 14. Reproducibility, deliverables and acceptance gates

Deliver the exact sibling repository files in §6; this brief remains separate. `README.md` provides setup, CLI reference, expected baseline, how to reproduce CPU and loopback tests, limitations and stop/recovery guidance. `architecture-and-decisions.md` records choices and consequences; `acceptance-criteria.md` maps requirements to actual evidence. Fixture README documents both baseline and healthy fixtures, scripts, reset policy and synthetic origin. `learning-notes.md` stores independent work, test defects and measured results. Do not add CI/CD, cloud or extra mandatory repository files absent from tree.

Related curriculum governance: [AI-assisted verification](../SC02-Engineering-Verification-Sources-and-Completion/ai-assisted-coding-verification-rules.md), [acceptance evidence](../SC02-Engineering-Verification-Sources-and-Completion/project-acceptance-and-evidence-standard.md), [source/version register](../SC02-Engineering-Verification-Sources-and-Completion/source-and-version-register.md), [stage completion](../SC02-Engineering-Verification-Sources-and-Completion/stage-completion-gates.md), [progress tracker](../SC01-Learning-Planning-Prerequisites-and-Progress/progress-tracker.md), and [shared standards](../../../00-Shared_Standards_and_Templates/README.md). These are curriculum paths, not evidence those files have been approved or populated; obtain the actual versions before acceptance.

| Gate | Mandatory pass condition |
|---|---|
| G1 — Admission/design | Prerequisites, Module 19 project, approved governance, exact original tree, manual oracles and authorized environment verified. |
| G2 — Contract correctness | FR01–02, FR06–07, baseline and overrides match; config, retry and body-limit tests pass. |
| G3 — Concurrency correctness | FR03–05, FR08–10; bounded scheduling, independent CPU oracle, cancellation, exception propagation and cleanup evidence. |
| G4 — Safety/failure | FR11, NFR01–07; negative destination tests, zero offline HTTP network connections, owned loopback failure tests and resource teardown. No unresolved critical defect. |
| G5 — Reproduction/measurement | FR12, NFR08–09; clean install, actual test logs, matched benchmark raw data and both supported interpreter results; no invented speedup. |
| G6 — Mastery/evidence | Independently modify, test and explain unfamiliar case without AI; review provenance, holdout and all earlier gates. |

All gates are conjunctive; high benchmark throughput cannot compensate for lost jobs, unsafe requests, unfinished work or failing tests. If environment cannot run a required integration or Python version, mark blocked, not passed. Reproduce from clean workspace; run `python -m pytest -q` with actual test counts and exit status, inspect skips/xfails and ensure required scenarios actually executed. Verify import outside checkout after normal install (not merely editable import). Record actual package versions, platform, commit/hash, command, timestamp, stdout/stderr, expected vs observed, test counts, failure causes, resource closure and whether mock/loopback/CPU. A suggested command is not execution evidence.

Evidence template (populate after doing work):

| Requirement/test | Artifact revision | Expected | Observed | Evidence path/command | Environment | Assistance | Outcome |
|---|---|---|---|---|---|---|---|
| FR07/T17 | | | | | | | not run |
| FR09/T33–39 | | | | | | | not run |
| FR12/benchmark | | | | | | | not run |

AI may explain APIs or propose candidate code after manual design; learner verifies imports, package origin, commands and actual diffs, reviews every changed test, and must reproduce without relying on agent claims. Keep independent oracle and holdout protected. Never let an agent run network tests against unknown endpoints, install packages without approval, or modify acceptance criteria to hide errors. No public portfolio claim of production throughput, guaranteed cancellation or service reliability without actual scope-specific evidence.

## 15. Common mistakes and debugging guide

| Symptom | Likely cause | Investigation/remediation |
|---|---|---|
| More attempts than allowed | Retry count excludes first attempt, hidden transport retry | Trace actual dispatches and configure transport retries=0. |
| Slow run despite concurrency | Blocking call in async worker or serial awaits | Inspect tasks, use true async client/sleep; measure same workload. |
| Hanging shutdown | Running thread/future still blocked, test gate not released | Release only owned fixture gates, inspect timeout class, join; watchdog failure is not success. |
| Success after deadline | Only phase timeout checked | Check monotonic deadline before accepting value. |
| Retry after 404 or bad JSON | Catch-all retry | Separate typed error classification from unexpected defects. |
| Infinite or long Retry-After | Blind header parsing | Apply subset/cap and remaining budget, stop unsupported. |
| Different report order each run | Append results on completion | Store by job ID then reconstruct original order. |
| Incorrect counter under concurrency | Shared unsynchronized state | Single-writer counters, locks for mock instrumentation, no network under lock. |
| Client closed during request | Wrong resource nesting | Keep client outermost, drain inner worker scope first. |
| Test passes with mock but socket fails | Mock bypasses real network stack | Owned loopback integration, explicit phase timeouts and cleanup. |
| Process pool recursively starts | Missing main guard or import side effect | Spawn-safe top-level function, import-only smoke test. |
| CPU process slower | Startup and serialization dominate | Measure equal workload including overhead; no forced speedup. |
| External traffic despite mock | Partial transport mount or proxy/redirect | Default full mock transport, deny real HTTP connects, fixed destination and trust_env false. |
| JSON memory grows | Buffering full body before checking | Stream identity-encoded bytes, cap before append; inspect actual allocation scope. |

Debug one layer at a time: reproduce single job; inspect config and exact fixture; verify parser; test retry pure decision; compare sequential; add thread/async instrumentation; reproduce failure with controlled synchronization; rerun independent oracle. Do not add arbitrary sleep to make a race disappear.

## 16. Mastery review and handoff

Answer independently before consulting earlier explanations:

1. Why does six-job baseline have 11 attempts rather than six? Why is D not retried a fourth time?
2. What happens if remaining budget is exactly equal to requested backoff? What if a success arrives exactly at deadline?
3. Why does a connection limit not automatically bound submitted tasks? Why use fixed workers and bounded admission?
4. Why can `Future.cancel()` fail, and what does `shutdown(wait=True)` establish?
5. What is the difference between a read timeout, a whole-run deadline and an outer watchdog? Which is cooperative?
6. Why must `CancelledError` propagate out of an async worker? How does task-group cleanup differ from detached tasks?
7. Why compare processes using CPU work rather than HTTP? What would change with GIL-releasing native code?
8. What evidence distinguishes offline mocks from real local socket tests? Why does a mock timeout not prove actual network timing?
9. If fixture output contains `true` for value, why is it invalid? How do duplicate JSON keys affect trust?
10. Show how you would detect a leaked resource, a lost job, or a retry budget bypass without relying on timing luck.

Post-attempt rubric: correct independent trace and oracle (25), implementation and explanation (25), fault debugging and protected test (25), lifecycle/safety/reproduction (25). Proposed threshold 80/100 with no gate veto; approved stage standard takes precedence. Gate failures cannot be averaged away. If unable to explain a worker lifecycle or correct independent test, revisit Module 19 and 20, then repeat with a fresh job script. Store actual score and evidence, not assumed mastery.

This project establishes concurrency and reliable client fundamentals for later streaming, plugin and production application projects. It does not replace those projects or advanced backend/distributed, data platform, ML or agent orchestration modules. Mark project completion only after G1–G6 pass and actual approval; update learning tracker independently from specification generation. Stop here until ready for the next scheduled specification.
