# Project 01 — Bounded Concurrent Job Runner

**Discipline:** 02-Python Programming & DSA  
**Stage:** 01-Programming & Computational Thinking  
**Category:** C06-Concurrency, Parallelism and Performance Engineering  
**Module:** 19-Concurrency-Parallelism-and-Asynchronous-Python  
**Directory:** Projects/  
**Position:** 17/37 category; 17/21 module  
**Baseline:** CPython 3.13, conventional build; local Linux, Windows or macOS where supported  
**Project type:** Independent integrated engineering implementation  
**Estimated effort:** 12–18 focused hours (planning estimate, excluding prerequisite remediation and later Module 20 integration).

## 1. Mission, scope and outcomes

Build a small local job-processing application that consumes a finite sequence of synthetic work, selects an appropriate execution model, limits queued and active work, returns correct results, handles failure and cancellation, releases owned resources, and provides inspectable correctness and performance evidence. A service ingesting documents or fetching metadata may become unreliable if it starts one task per record or retries indefinitely. This project replaces accidental concurrency with explicit resource ownership and admission policy.

Your customer is a developer operating a local ingestion tool. They require predictable outcomes, reasonable responsiveness, a reproducible experiment, and a clear explanation of what happened when work cannot finish. They do not require maximum speed at any cost.

**Learning outcomes:** independently define a contract and test oracle; compare sequential, thread, process and async execution; implement bounded admission, queues and fixed workers; justify synchronization choices; apply structured cancellation and timeout policies; manage a local HTTP client's lifecycle; verify teardown and resource bounds; reason about latency, throughput and memory; preserve independent tests; explain and defend all design decisions without AI.

This is a project specification, not a completed runner, certification or production service. The starter code is limited to deterministic test data and independent oracles. All implementation milestones, application tests, performance measurements, ADRs and mastery demonstrations remain learner work. Build independently before looking at the reference specimen in the category roadmap. No hidden completed solution is required to pass; several correct designs are possible.

**In scope:** four execution models with equivalent synthetic outputs, plus a local HTTP adaptation; finite batch result mode; incremental sink design and a small implemented streaming demonstration; explicit recoverable failure policy as a second version; bounded tests and documented restart decisions.

**Out of scope:** distributed queues, Kubernetes, cloud services, persistent scheduling, arbitrary URLs, production credentials, GPUs, custom native extensions and universal performance claims. Do not introduce infrastructure merely to imitate a production system. No forced process termination test is mandatory: safe start-method and failure coverage is sufficient for the local prototype. This is not a durable broker or an exactly-once processing guarantee.

## 2. Prerequisite readiness and reuse map

Before implementing, perform the checks in this table. A generated lesson is not proof of readiness. Remediate a failed check using its owning lesson; do not copy code as a substitute for understanding.

| Owner / lesson | Reused competency | Readiness evidence |
|---|---|---|
| Module 08 | Modules, imports, packaging | Import a module without starting work |
| Module 09 | Unit tests and independent assertions | Reject an intentionally incorrect square |
| Module 12 | Iterators, generators, resource scopes | Close a resource after early exit |
| Module 17 | Safe HTTP and input validation | Explain why arbitrary destinations are unsafe |
| Module 18 | Retry and operational measurement foundations | Distinguish total attempts from retries |
| 19.01, 19.02, 19.14 | Workload, concurrency, GIL/build | Explain which workload benefits and why |
| 19.03, 19.04, 19.16 | Executors, futures, spawn | Run an import-safe child and retrieve failure |
| 19.05, 19.06 | Synchronization, queue bounds | Reproduce/repair a race and explain task accounting |
| 19.07–19.10 | Async loop, offloading, TaskGroup, errors | Explain pending await and sibling cancellation |
| 19.11, 19.12 | Async resource limits, streaming | Demonstrate a fixed worker and explicit generator close |
| 19.13, 19.15 | HTTP timeouts, shutdown, leak tests | Run a loopback test and a repeatable cleanup check |
| Module 20 (later bridge) | Advanced testing | Revisit project with stronger fault and regression tests after initial implementation |
| Module 21 (downstream) | Profiling and memory optimization | Deferred: do not require native profiling here |

Read the sixteen numbered lessons in the scheduled order, especially `../SC03-Synchronization-Queues-and-Backpressure/06-queues-producer-consumer-patterns-and-backpressure.md`, `../SC04-Asyncio-Coroutines-and-Structured-Concurrency/09-taskgroups-cancellation-timeouts-and-structured-concurrency.md`, `../SC05-Bounded-Async-IO-and-Resource-Lifecycle/11-async-queues-semaphores-and-bounded-concurrency.md` and `../SC05-Bounded-Async-IO-and-Resource-Lifecycle/15-concurrency-shutdown-cancellation-and-resource-leak-tests.md`. These paths are relative to this project file.

Readiness interview: Explain why a thread future cannot forcibly stop a running function; why `async def` is not sufficient to prevent blocking; why `Queue.join()` is not proof of business success; and how the main guard prevents recursive initialization. Write a one-page answer from memory before consulting previous files. Record gaps and rerun a small prerequisite example if necessary.

## 3. Requirements and scope of the first release

### 3.1 Functional requirements

| ID | Requirement | Observable behaviour |
|---|---|---|
| F01 | Validate configuration and finite input | Reject invalid mode, type, count, bounds and duplicated job IDs before starting workers |
| F02 | Sequential reference | Correct ordered result list for empty, single, repeated-value and multi-job input |
| F03 | Thread execution | Bounded submission; cooperative stop; observe all submitted futures |
| F04 | Process execution | Explicit spawn context, importable pure worker; bounded submissions and owned cleanup |
| F05 | Async execution | One producer plus W workers in TaskGroup; bounded queue, one sentinel per worker on normal end |
| F06 | Exact identity and order | Preserve IDs, input order in finite output, detect missing/duplicate outcomes |
| F07 | Resource limits | Independent queue, workers, futures, semaphore, connection, payload and deadline limits |
| F08 | Fail-fast | Close admission on unexpected failure; join/cancel owned work; expose failure, no partial success list |
| F09 | Partial mode, second version | Catch only explicitly recoverable domain failures; return typed per-item outcomes; unexpected errors remain fatal |
| F10 | Shutdown | Drain on normal completion; abort and reconcile on failure or cancellation; no hanging test |
| F11 | Local HTTP adaptation | Fixed routes, reusable client, bounded body and retries, phase timeouts, overall deadline |
| F12 | Metrics and logs | Bounded, sanitized records; measure high water, active count, task creation, per-job latency and throughput |
| F13 | Verification | Unit/integration tests, gated failures, repeatable cleanup and independent negative control |
| F14 | Streaming extension | Lazy nonblocking input, bounded result buffer or incremental sink, explicit output ordering policy |

### 3.2 Non-functional requirements and controlled lab defaults

These are proposed educational constraints, not universal production settings. Preserve them initially; justify any change in an ADR and update tests. Strict integer checks must reject booleans; floating durations must be finite and positive for deadline parameters (where zero is meaningful, specify it).

| Parameter | Initial default | Hard lab limit / rule |
|---|---:|---|
| W (workers) | 3 | 1–4; sequential uses one execution unit |
| Q (queue entries) | 4 | 1–8; zero is not permitted |
| K (executor outstanding futures) | W+Q | At most W+Q, counting submitted but not yet observed futures |
| P (operation permits) | min(2,W) | 1–W; used in HTTP mode, not a required extra semaphore for pure square mode |
| N (jobs per run) | 8 | 0–128; finite output list only within this cap |
| Payload value | integer | 0–100,000 inclusive; no bool, floats, arbitrary objects or user pickles |
| Job ID | ordinal integer | 0–N−1, exactly once each in input order |
| HTTP connections | min(2,W) | 1–4 and <= W; independent of P |
| HTTP response | JSON object | at most 4,096 accumulated raw body bytes; reject compression, validate schema |
| HTTP attempts | 3 total | 1–3; retries = attempts−1 |
| Synthetic wait | 20 ms | 0–50 ms per job; no actual external wait |
| Job/HTTP budget | 2 s | HTTP retries share it; capped by remaining batch time |
| Overall batch budget | 5 s | 0 < budget <= 10 s, cooperative; reject expired admission |
| Test fixture gates | 2 s | Timeouts are failure guards, not synchronization mechanisms |
| External watchdog | 30 s per isolated scenario | 60 s suite watchdog; stop and inspect on expiry |
| Repeated benchmark trials | 5 paired repeats | One batch at a time, warm-up separately |
| Cleanup observation | 5 cycles | Stop on unexpected retained owned resources |

Resource caps are logical and do not guarantee a hard RSS cap. Start in a disposable local directory, use small inputs, never run multiple benchmark suites concurrently, use a known memory allowance (proposed 512 MiB available allowance for initial lab; lower W if constrained), and stop if measured usage threatens your environment. No forced host-wide changes or system cache flushing. Use an OS/container supervisor if hard resource limits are required; document actual configuration rather than claiming enforcement by Python.

## 4. Explicit contracts and independent oracles

### 4.1 Input, result and configuration

Use immutable, picklable top-level data contracts (e.g., frozen dataclasses), not shared live client objects. All modes expose the same logical contract, even though the synchronous and asynchronous entry points differ.

| Contract | Field | Semantics |
|---|---|---|
| Job | job_id, value | Ordinal identifier and integer payload; duplicate values allowed |
| Result | job_id, input, status, value, error_category | status `completed`, `failed` or `abandoned`; value present only when completed; stable error category when applicable |
| Batch report | mode, accepted IDs, terminal outcomes, metrics, reason | Diagnostic accounting; not a success response after fatal failure |
| Configuration | mode, workload, W, Q, P, deadline, policy | Validate before resource creation; immutable snapshot |
| Expected error | RecoverableJobError (domain class you design) | Only this kind may become an ordinary failed item in partial mode |
| Fatal error | unexpected exceptions / batch error | Propagate original exception or causal wrapper / group; attach sanitized diagnostic report |

Use exactly the same input validation in every model. For v1 finite mode read at most N-max+1 candidates to detect oversized input, reject invalid input before any worker starts and retain a validated immutable tuple of at most 128 jobs. Input source must itself be trusted, finite or promptly yielding; the validation loop is not a hard timeout for an arbitrary blocking iterator. For streaming extension, validate lazily before each admission, generate IDs without retaining an unbounded set, bound source length separately, and specify what happens when a later item is invalid. Do not advertise the finite prevalidated implementation as a fully streaming memory-bounded pipeline.

Output order in finite mode is input order even when completion order differs. Return `[Result(...)]` only on normal successful fail-fast execution or normal completion of explicitly selected partial mode; no ambiguous partial success return on fatal error. A report can preserve completed outcomes on fatal failure without treating the batch as successful. A cancellation must remain cancellation, not an empty result or a fabricated `failed` result. A timeout raised by a deadline is reported as timeout, not an ordinary retry candidate. Use causal exceptions / a caller-owned diagnostic ledger for cancellation instead of swallowing `CancelledError` to return a report.

### 4.2 Workloads and independent expected results

- Square: return `n*n` for deterministic basic equivalence. All four modes must support this. For the repeated-value fixture, IDs still remain unique.
- Waiting: add a simulated 20 ms wait to the same square result. Sequential and thread use a bounded synchronous wait; async uses `asyncio.sleep`. The wait is synthetic, not network throughput. Choose cooperative event waits for stoppable threads.
- CPU: compute `sum(i*i for i in range(n))` using a deliberate bounded Python loop (do not substitute the oracle formula into the measured implementation). Compare sequential, thread and spawn process modes with identical input and kernel. Async direct CPU execution is a diagnostic only, not recommended long computation on the loop.
- HTTP: fixed loopback GET `/data` with a validated integer `value` parameter; server returns `{"value": n*n}`. Fixed fixture routes `/retry`, `/slow`, `/bad`, `/large` support failure tests, not arbitrary user-controlled URLs. A stable request/job ID may be passed as a bounded query parameter for fixture attempt counters. Use a fixed route table, validate numeric fields, and define fault script in tests.

For example `(0,2),(1,3),(2,2)` yields `(0,4),(1,9),(2,4)`. Completion order is allowed to differ; exact finite output order is not. For CPU value 10, the sum of squares 0 through 9 equals 285. Use a closed-form oracle distinct from the measured loop.

### 4.3 Starter fixture (not the application)

Save this as `project_fixture.py` in your independent workspace. It provides an oracle, not scheduling, task ownership or validation code for the runner. Its partition assertion verifies identity accounting only; independently assert actual values, failure types and state transitions. Assertions are test utilities; do not rely on them for application validation (optimized Python can disable them).

```python
"""Independent test data/oracles, not a runner implementation."""
import hashlib
import json

MAX_JOBS = 128
MAX_VALUE = 100_000


def fixture(count: int) -> tuple[tuple[int, int], ...]:
    if type(count) is not int or not 0 <= count <= MAX_JOBS:
        raise ValueError('invalid fixture size')
    # Repeated payloads deliberately test that IDs are distinct from values.
    return tuple((i, (i * 17) % 11) for i in range(count))


def expected_squares(jobs):
    return [(job_id, value ** 2) for job_id, value in jobs]


def expected_cpu(value: int) -> int:
    if type(value) is not int or not 0 <= value <= MAX_VALUE:
        raise ValueError('invalid CPU input')
    # Oracle for sum(i*i for i in range(value)), not the workload itself.
    return value * (value - 1) * (2 * value - 1) // 6


def digest(jobs) -> str:
    encoded = json.dumps(jobs, separators=(',', ':'), ensure_ascii=True).encode('ascii')
    return hashlib.sha256(encoded).hexdigest()


def assert_partition(accepted, completed, failed, abandoned):
    # Inputs must preserve occurrences, so duplicated IDs cannot hide in sets.
    sequences = tuple(tuple(x) for x in (accepted, completed, failed, abandoned))
    sets = tuple(set(x) for x in sequences)
    assert all(len(s) == len(seq) for s, seq in zip(sets, sequences))
    a, c, f, b = sets
    assert not (c & f or c & b or f & b)
    assert a == c | f | b


if __name__ == '__main__':
    jobs = fixture(8)
    print('fixture:', jobs)
    print('expected:', expected_squares(jobs))
    print('sha256:', digest(jobs))
```

The following test file exercises the starter utility only. Save as `test_project_fixture.py`; write your own application tests separately before implementing the runner. Do not import the oracle as the measured CPU worker.

```python
import pytest
from project_fixture import fixture, expected_squares, expected_cpu, digest, assert_partition


def test_literal_fixture():
    assert fixture(3) == ((0, 0), (1, 6), (2, 1))
    assert expected_squares(fixture(3)) == [(0, 0), (1, 36), (2, 1)]
    assert fixture(0) == ()
    assert len(fixture(128)) == 128


@pytest.mark.parametrize('n', [-1, 129, True, 1.0, '8'])
def test_bad_size(n):
    with pytest.raises(ValueError):
        fixture(n)


@pytest.mark.parametrize('n', [0, 1, 2, 10, 100_000])
def test_cpu_oracle(n):
    assert expected_cpu(n) == sum(i*i for i in range(n))


def test_digest_stability():
    assert digest(fixture(8)) == digest(fixture(8))
    assert digest(fixture(8)) != digest(fixture(9))


def test_partition():
    assert_partition([0, 1, 2], [0], [1], [2])
    assert_partition([], [], [], [])


@pytest.mark.parametrize('a,c,f,b', [([0,1],[0],[],[]), ([0],[0],[0],[]), ([0],[0,0],[],[]), ([0],[1],[],[]), ([0,0],[0],[],[])])
def test_bad_partition(a,c,f,b):
    with pytest.raises(AssertionError):
        assert_partition(a,c,f,b)
```

Run `python project_fixture.py` and `python -m pytest -q test_project_fixture.py`. Expected first eight values are 0,6,1,7,2,8,3,9, and the ordered square results are 0,36,1,49,4,64,9,81. The canonical fixture digest for eight jobs is `6063956412dc07c407e72d421e629c1155719f2a6ac819103951b69ad0193b59`. An environment with no pytest can verify the script first, then install the pinned test dependency in an isolated environment. Do not claim that passing these tests establishes application correctness.

## 5. Architecture, ownership and model selection

### 5.1 Logical architecture

```text
validated configuration + finite immutable jobs (v1) / promptly yielding source (streaming)
                        |
          workload & execution policy selector
        /                 |                      \
 sequential         executor owner            async owner (TaskGroup)
 direct loop     window <= W+Q futures      producer -> [Q slots] -> W workers
                       |                      |                 |
                  thread or spawn       backpressure       P permits (HTTP)
                       |                      |                 |
                observed outcomes <-----------+--------- shared client
                       |
             single coordinator / sink
               ID ledger + ordered finite list
                    OR bounded output queue -> incremental sink
                       |
          return success / propagate failure with report
```

Use separate adapters, not one function that starts every concurrency mechanism. Job execution is independent from external side effects; scheduling is independent from pure computation; the CLI is independent from both. The v1 finite async design is the main integrated architecture; thread/process implementations are comparators. Do not compose multiple pools inside each async worker or mix models without a specific need. Avoid teaching distributed infrastructure here.

| Candidate | Appropriate workload | Main trade-off / decision |
|---|---|---|
| Sequential | Small workloads, dependent operations | Lowest coordination overhead; baseline required |
| Thread | Blocking I/O, compatible native code | Shared-memory races, GIL constraints for Python CPU code, cooperative stop |
| Process | Long independent Python CPU work | Startup, serialization, IPC, memory, CPU quota |
| Async | Many independent cooperative waits | Blocking operations stall loop; explicit async resource ownership |
| Local HTTP async | Network waits | Connection/permit caps, status/retry policies, remote outcome uncertainty |

On conventional CPython, one process's GIL constrains parallel Python bytecode execution, not all native work. Multiple processes have separate interpreters and can execute in parallel when CPU resources allow. A free-threaded build is optional (experimental in 3.13, supported in 3.14), and actual GIL status and dependency compatibility require measurement. No required free-threaded run; log actual environment and do not assume thread safety. The system can be concurrent without parallel execution. Timeouts, backpressure and fairness are independent properties.

### 5.2 Owner map

| Resource | Sole lifecycle owner | Borrower / interaction | Release condition |
|---|---|---|---|
| Immutable input | Batch coordinator | Producer / executor adapters | After batch or documented diagnostic retention |
| Thread/process executor | Synchronous adapter | Worker callables | Observe terminal futures; shutdown/join |
| Pending-future registry | Executor coordinator | No mutation by workers | Remove only after outcome observed |
| Async input queue | Async coordinator | Producer and workers | Normal ack + join; abort residual drain after TaskGroup exits |
| TaskGroup | Async coordinator | Producer/workers (+ sink if streaming) | All registered children terminal; retrieve errors |
| Semaphore | Async HTTP scope | Worker handler | `async with`; release only for operation it actually covers |
| HTTP client | Outer async scope | HTTP workers borrow | Close after workers no longer use it |
| Individual response | Request attempt | Decoder | Exit stream scope before retry/return/raise |
| Loopback server | Test fixture | Requests | Stop listening, release fixture gates, close writers, await handlers |
| Result ledger | Coordinator or explicit short synchronized transition | Workers publish outcomes | Freeze diagnostic snapshot after teardown |
| Output sink | Sink owner | Workers publish via bounded queue | Finish/abort explicitly, close handle |

Async ledger mutations may be simple no-await synchronous transitions on a single loop, but do not assume multi-step operations that suspend are atomic. Threads publish immutable outcomes to a coordinator; if shared counters are necessary use a lock around the complete invariant, never hold a lock while waiting on another future, I/O or a barrier. Process workers return values via serialization; do not mutate parent dictionaries. Establish a consistent lock order if multiple locks are introduced. Avoid nested pool waits, recursive submission, and circular ownership. Diagnose starvation (a participant repeatedly denied progress) separately from deadlock (cyclic or otherwise permanent dependency wait) and livelock (ongoing activity without useful progress); no fairness or livelock experiment is required. The GIL is not your lock. No guarantee of universal deadlock freedom or fairness is implied.

### 5.3 Proposed workspace (learner implementation, not curriculum tree)

```text
bounded-job-runner/
  jobs.py                       # contracts + pure CPU and synthetic wait functions
  runner.py                     # sequential/executor/async adapters and ownership
  client.py                     # local HTTP policy; independent from coordinator
  cli.py                        # validated CLI, main guard and nonzero failure status
  project_fixture.py             # provided small independent oracle
  test_project_fixture.py        # provided oracle tests
  tests/
    test_runner.py              # J01–J04, J06
    test_client.py              # J05, fixture closure
    test_metrics.py             # counters, ordering, resource limits
    test_regression.py          # J06–J08, mutation evidence
  benchmark.py                  # controlled comparisons, no production load
  requirements.txt              # pinned lab direct dependencies
  README.md                     # learner implementation launch, test and cleanup
  architecture-and-decisions.md # ADRs and threat/resource boundaries
  benchmark-report.md           # actual samples, environment and limitations
  runbook.md                    # drain/abort, diagnosis and restart
  evidence/                     # bounded sanitized logs, test results, review notes
```

These are suggested implementation files in a disposable workspace, not additional scheduled curriculum documents. The next scheduled `Projects/README.md` is the curriculum project index; do not confuse it with your implementation README. Your submission must preserve the project file path and identify any workspace naming choices.

## 6. Lifecycle, boundedness and failure contract

### 6.1 State model

```text
candidate -> accepted -> queued/submitted -> running -> completed | failed
                   \                 \          \----> abandoned (abort)
                    \----> abandoned (accepted, not started)
candidate not accepted -> not-admitted (never add to accepted ledger)
```

For async admission, record accepted after successful `put()` returns, before the next suspension. A `get()` transfers ownership to exactly one worker; it acknowledges in `finally` even when processing fails or a sentinel is received. At most one outstanding job per worker. For executor admission, `submit()` returning successfully defines acceptance; a submission failure is not accepted unless the implementation can prove work was admitted. A worker starts when the callable enters its tracked work region. In process mode actual active count must be inferred only from verified worker instrumentation (not from pending futures); a reported configured maximum is not an observed peak.

An admitted ID reaches exactly one terminal outcome. On successful execution record value and terminal success as a single commit; for cancellation while awaiting result use actual observed state and document uncertainty. If a thread/process finishes after abort, retrieve its outcome and classify it under a clear policy: if not committed to caller before abort, classify abandoned with diagnostic late completion, never claim that the callable did not execute. Fatal exceptions actually observed are failed; unfinished/cancelled/pending or discarded items are abandoned after ownership reconciliation. Preserve original diagnostics if cleanup also fails. Abandoned means not accepted as a successful business outcome, not necessarily stopped or never executed.

For each finite run, with sets of unique IDs:

- `A = C ∪ F ∪ B`, and `C`, `F`, `B` are pairwise disjoint.
- `input_ids = accepted ∪ not_admitted` for the prevalidated finite input; no duplicates in either set. Use `not_admitted` for all finite input IDs never accepted, including never attempted after closure, and record attempted submission count separately.
- `C`, `F`, `B` must be checked against independently known values and fixture expectations. A correct count alone can hide incorrect ID membership.
- Terminal accounting occurs after all cooperative owned tasks/futures have settled. If the external watchdog kills the process, mark the run incomplete and outcomes unknown; no fake reconciliation.

### 6.2 Normal versus abort

| Normal completion | Fatal failure, owner cancellation or expired deadline |
|---|---|
| Stop producing at source exhaustion | Close admission; stop producer and prevent later submissions |
| Insert one sentinel per worker (async) | Do not attempt to enqueue sentinels into a full failed queue |
| Worker acknowledges each item | Worker acknowledges retrieved item in `finally`; propagate cancellation |
| TaskGroup exits after all workers finish | TaskGroup cancels siblings on ordinary child failure, awaits cleanup |
| Verify queue join and empty pending registry | After all consumers stop, drain residual entries and reconcile abandoned IDs; do not blindly join a failed queue |
| Release client/executors/sink | Release resources after borrowers stop; preserve secondary failure context |
| Return ordered successful list | Raise original error/group or cancellation, record diagnostic report |

Cancellation is cooperative; do not treat `Task.cancel()` or `Future.cancel()` as termination. A self-cancelled async worker can leave peers/producer stalled because TaskGroup does not treat ordinary child cancellation as a fatal child exception. Contract: workers must not independently cancel themselves or suppress cancellation; handler callbacks may only return, raise an ordinary error, or respond to owner cancellation. Test unsupported callback behaviour or protect with a batch deadline and explicit liveness detection; do not promise success in that case. Repeated external cancellation and noncooperative handlers are escalation boundaries; record whether tested. For synchronous adapters close admission on failure/timeout, cancel pending futures, request thread stop with event, observe results, and join. Pure process jobs are bounded finite computations; running process futures generally cannot be cancelled. Use an external watchdog for noncooperation; on 3.13 no ProcessPoolExecutor terminate_workers API; on 3.14 such APIs exist but abrupt termination may damage IPC and partial writes. Do not forcibly terminate an unrelated process or experiment with unbounded deadlocks. A direct subprocess watchdog does not necessarily contain descendant workers; use an appropriate supervisor or mark containment unverified.

### 6.3 Mathematical resource bounds

Let W=3, Q=4, K=W+Q=7, P=2. With one producer and fixed workers:

- Async job queue <=4 entries, active worker-owned jobs <=3, admitted unfinished <=7 (excluding output queue or additional retained results). The producer may hold one unadmitted candidate. Sentinels occupy queue slots but are not jobs. Direct application child tasks = W+1=4; streaming sink adds one =>5. Internal library tasks are separate.
- Executor submitted-but-unobserved futures <=7; at most 3 callable executions simultaneously by configured pool capacity. A completed but unobserved future still counts against K. Use coordinator to refill only after outcome retrieval. `executor.map` in 3.13 is not the bounded-admission mechanism; do not rely on 3.14 `buffersize` on baseline.
- For HTTP, active guarded operations <=min(W,P)=2. The connection pool separately limits connections; neither number defines requests per second or tokens per minute. Retries count within operation ownership; choose whether permit covers entire retry lifecycle (simpler, lower utilization) or each attempt (more coordination); v1 HTTP holds one permit for the entire job including backoff. Do not release capacity early when an offloaded thread or remote call remains active.
- Finite results are O(N) and input snapshot O(N); bounded pending work is not constant total memory. Streaming uses O(Q+W+R) retained logical entries plus bounded input/current item/sink state, provided payload sizes are bounded and downstream consumer does not accumulate results. Ordered output can cause unbounded reordering buffers if a slow first item blocks later results: streaming extension emits completion order with IDs, or explicitly bounds a reorder buffer and admission. No universal constant-space claim.

For 128 jobs with a hypothetical 1 KiB input and 2 KiB output, the finite materialized payload alone could retain 384 KiB; a Q=4/W=3/R=4 streaming design can retain multiple inputs and outputs per worker. A conservative payload example is `(Q+W+1)*1 + (R+W+1)*2 = 24 KiB` (8 input KiB +16 output KiB), assuming at most one candidate, one input and one result per worker, and one sink-held result. Excludes Python object headers, allocator state, process copies, source buffers, native libraries and transport buffers. Actual RSS and retained memory must be measured and labelled; do not treat this arithmetic as a measured saving.

If arrival is 120 jobs/s and sustainable capacity is 80 jobs/s, backlog grows at 40 jobs/s in an ideal constant-rate model. A four-entry empty queue fills in 0.1 s if no throttling occurs. Real burst behaviour and worker-held jobs change the exact timeline. Backpressure must slow, reject or stop admission instead of growing storage indefinitely.

## 7. Milestones and independent implementation workflow

Use one small change at a time: requirements -> tests -> implementation -> execution trace -> negative test -> review -> evidence. Keep working commits before adding the next adapter. The following steps describe contracts and design prompts rather than full solutions.

### M0 — Requirements and environment (45–90 minutes)

1. Read sections 1–6 and write your own one-page problem statement and execution-model ADR. State workload types, output ordering, bounds and fail-fast/partial policy. Identify what is synchronous versus asynchronous and who owns every resource.
2. Set up disposable workspace and verify baseline runtime and dependencies (section 11). Record hardware quota, GIL/build, OS, Python version and source/fixture digest. Decide what to skip for unsupported platform and explain evidence gaps; skips do not pass a mandatory gate.
3. Define contracts in `jobs.py` and pure input validation. Tests before worker creation: invalid mode, worker zero, capacity zero, bool, floats, oversized N, duplicate/gapped IDs, invalid payload, deadline NaN/Inf, unsupported configuration. Instrument a factory to prove it is not called on invalid input.

**Exit:** contracts and prerequisites reviewed; test data/oracle passes; invalid configuration rejects before starting resources. No concurrency yet.

### M1 — Sequential baseline (60–90 minutes)

Build `run_sequential` using the same input/result contracts; implement a pure square and the bounded loop CPU workload. Define precise job start/accept/terminal state transitions. Test empty and one job; repeated payloads; upper/lower values; exact order and error propagation. For time budgets check before each job and at outcome; a synchronous running callable cannot be preempted by that check. Record timeout as a cooperative boundary. Add independent expected values, not comparison to itself.

Predict `[0,36,1]` for three fixture inputs, then verify. Introduce a wrong value for a single job in a disposable copy and ensure the test fails. Measure preliminary batch durations only after correctness; don't optimize yet.

**Hint:** Separate `compute(job)` from `run(jobs, config)`. The worker needs no global ledger or queue. Keep separate workload functions, not a worker that accepts arbitrary callable from untrusted input.

**Exit:** J01 baseline, all validation tests, independent oracle agreement.

### M2 — Bounded thread and spawn process comparison (2–3 hours)

Implement an executor coordinator that submits a bounded initial window K; waits for any completion using `wait(..., return_when=FIRST_COMPLETED)` or equivalent; observes each outcome; refills only when there is capacity and admission remains open. Use `Future.result()` for failure propagation. Avoid `submit` on every input and avoid relying on private executor queue size. Count actual outstanding futures in the coordinator; update peak after each submission. In failure path observe all remaining futures after requesting cancellation, preserve primary error, and close the executor even if cleanup encounters errors.

For threads use a private ThreadPoolExecutor(W) and bounded `threading.Event.wait` for synthetic waiting; event-controlled test ensures a running callable continues until release. Avoid waiting under locks. For process use ProcessPoolExecutor(W, mp_context=multiprocessing.get_context('spawn')); top-level worker, explicit finite CPU computation, picklable Job/Result, real file-backed CLI `if __name__ == '__main__':` entry. No pool creation at import time. Process task timing or PID-based enter/exit signals must be designed carefully; if measuring active count use supported test fixture instrumentation and avoid unsafe cross-context objects. At minimum record worker cap, distinct child PIDs (not a peak active measurement), future window and terminal child checks. A pool may reuse workers or launch fewer; worker count is not active utilization.

Test equivalence, pending window peak <=K with a controlled gate (thread), separate spawn tests including import safety and exception retrieval. For a process held gate, use a compatible context-created event through initializer if genuinely needed; don't pass ordinary synchronization handles as arbitrary future arguments. Never block a test indefinitely. Compare pure CPU with sequential and threads, fresh vs reused separately if investigating lifecycle costs. Do not demand speedup.

**Hint:** Draw coordinator state `next_index, pending, results` and prove pending size never exceeds K before implementing. The coordinator owns all updates; worker receives immutable input. Keep queue capacity parameter as a window-budget component in executor adapters, not a claim that private executor queue size equals Q.

**Exit:** J01 across baseline/thread/process, bounded future registry, explicit spawn and cleanup evidence. Document non-cooperative work limitation.

### M3 — Fixed asynchronous producer–consumer runner (2–3 hours)

Use a single `asyncio.run` entry and `TaskGroup` with exactly one producer and W workers, no one-task-per-job creation. Producer uses `await queue.put(job)` with Q>0, updates admitted IDs and high water before next suspension; after exhaustion insert W sentinel entries. Workers use `get`, recognize sentinel, process through injected async handler, commit outcome, and `task_done()` in finally. Build a deliberately reversed completion-order test with events; finite ordered output should still match exact IDs. On normal scope exit use `queue.join()` with bounded test supervision and verify empty queue. On abort do not wait for a queue that has no consumers; after group teardown drain residual queue entries and reconcile abandoned IDs. Cancellation propagates. Use `asyncio.timeout_at` with loop monotonic absolute deadline at outer boundary. Validation/initialization time must be included in the recorded batch latency and deadline policy (compute deadline from initial monotonic time, reject if consumed before task creation). For cross-model clocks use consistent clock per run; don't subtract `loop.time()` from unrelated timestamp origin.

Implement v1 fail-fast first. Gated producer test: W=1, Q=2; block worker after job 0 starts, wait for an explicit signal that producer is attempting a put against full queue (not just a sleep), then verify accepted IDs {0,1,2}, source candidate count <=4, active=1 and queue occupancy 2. Release in finally. Cancel parent while full in a separate test, assert original CancelledError, worker cleanup, zero owned unfinished tasks, accepted three abandoned (if no completed outcomes), fourth not admitted. Use separate normal and abort fixtures. Unexpected failure after sibling starts must cancel sibling and retrieve exception group. When handler catches cancellation for cleanup, re-raise; do not catch BaseException broadly and suppress it. Deadline test should deterministically enter worker before timeout; if scheduling is atypical report the actual admitted IDs rather than assuming a specific count from elapsed time.

**Hint:** Write an explicit ownership trace for `put`, `get`, commit, `task_done`, producer stop, group exit, residual drain. Do not rely on `join` to prove success. Keep job outcome records separate from queue acknowledgements.

**Exit:** J01/J02/J03/J04 evidence for async; test success, failure, cancellation and deadline paths.

### M4 — HTTP adaptation and second-version partial policy (2–3 hours)

Add `client.py`: one owned `httpx.AsyncClient` reused across all HTTP workers, with `trust_env=False`, `follow_redirects=False`, `httpx.Limits(max_connections=..., max_keepalive_connections=...)`, `httpx.Timeout(connect=0.25,read=0.25,write=0.25,pool=0.25)` as initial lab values. Use explicit outer deadline and per-job cap. For real server bind `127.0.0.1` port 0, obtain port from fixture; fixed trusted base and allowlisted routes; no arbitrary host, no proxy, no redirect, no TLS verification disabling. HTTP is plain loopback only; production requires HTTPS and certificate checks. For mock transport use a reserved `.invalid` host with explicitly injected mock transport; never fall back to network on mock failure. Do not accept user-controlled pickle or execute arbitrary data as code.

Use `async with client.stream('GET', route, params=validated_params)`; request identity encoding, reject nonidentity content encoding, check response status, accumulate raw chunks (e.g. 1,024 byte application chunks) only if total <=4096, validate JSON exactly `{"value": integer}` and expected bounded numeric range (0 to 10,000,000,000 for square). Reject invalid content type or schema; a Content-Length check may reject early but never substitute for counting actual bytes. Body cap is not a bound on all transport allocations. Avoid logging raw response bodies or credentials.

**Retry policy v1:** GET only, explicitly read-only and repeat-safe local fixtures. Retry only `httpx.ConnectError`, `ConnectTimeout`, and HTTP 429/503 (after closing response); fail for other status, invalid JSON, invalid body, read/write/pool timeouts by default. Treat retry classification as a design choice, not universal. No hidden transport retries. Cap 3 attempts, full jitter in `[0,min(0.2,0.02*2**i)]` seconds for retry index i=0,1; inject deterministic RNG/sleep in policy tests. For valid Retry-After delta seconds or HTTP-date, parse as nonnegative wait (past date => zero), reject malformed/over-cap delays conservatively and never shorten server's minimum; use max(jitter, instructed delay) if <= policy cap and strictly inside remaining time. HTTP-date needs UTC wall clock for conversion then monotonic for local budget. No sleep after last attempt. Compute remaining time before attempts and backoff; outer cooperative timeout still bounds the sequence plus teardown limitations. Preserve original failure if retry budget exhausted; document whether deadline rejection raises TimeoutError with cause or returns a typed deadline category. Do not retry cancellation. POST and other side-effecting operations are out of scope; even idempotent methods do not imply free retries or known remote effects.

Implement fixed mock fixture and real loopback server separately. Mock verifies status/attempt policy, exact body boundary, close flags and deterministic delay. Real server verifies success, reuse or explicitly documented no reuse, actual slow-body read expiry, pool acquisition with held connection if testing pool timeout, writer/handler closure. For reusable HTTP/1.1 server send valid Content-Length and keepalive responses, implement bounded request parsing and close server resources in finally. Set finite header size, finite number of requests per connection, and max active server handlers; test fixtures never listen on a public interface. Keep server owned by test scope; release gating events before closing writer and awaiting handlers. Real TLS/DNS/connect/write expiry are outside baseline; injected exceptions verify classification only.

Second version: explicitly enable partial results; catch only your `RecoverableJobError` (for example known missing fixture record) inside the worker and record a failed result. Keep unexpected failures fatal; use `except*` at owner boundary only if selective handling is justified, preserving unmatched errors. Do not globally catch everything as a retry candidate. ExceptionGroup retains observed failures, not errors that cancelled tasks would otherwise have raised. Define a recoverable HTTP error category mapping (e.g., fixture 404 only in partial policy); do not silently make nonretryable programming errors recoverable. Test that one recoverable job permits others to complete; default fail-fast must still abort; verify fatal errors in partial mode remain fatal.

**Exit:** J05 and explicit partial policy, no external API usage, actual local socket and mock evidence separated.

### M5 — Shutdown, resource accounting and streaming (2–3 hours)

Add stop/admission closure and diagnostic report paths to every adapter. Normal drain vs abort must be explicitly tested. Thread stop event and context-managed shutdown; process pool join on bounded finite worker completion. Synchronous cancellation means cooperative stop signal, not forcibly interrupting a running Python function. Test parent cancellation while queue full, and timeout during worker execution. Do not let a worker-failure path hide the original error in a secondary timeout. Add one bounded incremental sink mode for async: small lazy promptly yielding source, Q input entries, R<=8 output entries, W fixed workers, sink owns emitted results. Use completion order with ID (or justify bounded reorder). Wrap resource-owning async generators in `contextlib.aclosing` and close the source on early exit; do not assume `async for` break finalizes a retained generator. Slow sink test pauses sink, fills R, blocks workers, then fills input and blocks producer; release and check all expected IDs/values. Keep report counts bounded by N here; general streaming ledger retention would require an explicit durable/incremental reconciliation design and is outside this finite lab.

Repeat resource cycles five times after warm-up. Compare owned task IDs before loop shutdown; retrieve exceptions, verify named tasks done. Track exact owned threads/children before and after executor shutdown. Check HTTP client `.is_closed`, response closure, loopback server writer/task registry, file close if used. On Linux inspect `/proc/self/fd` baseline and after settled teardown; distinguish unrelated runtime descriptors/resource trackers from leaks. An independent negative control may hold a local socket pair briefly, verify count rises by two, close both in finally and confirm restoration. On other platforms use supported handle observation tools or record unavailable. Equal counts can hide replacements, and native resources or memory leaks are not excluded. Do not treat `asyncio.run` automatic cleanup as proof that your own scope closed correctly.

**Exit:** J06, explicit terminal ledger and sink bounds; no orphaned owned tasks or workers within observed scope. A watchdog expiry is a failed scenario, not a cleanup pass.

### M6 — Measurements, engineering review and handoff (2–3 hours)

Implement controlled benchmark harness per section 9. Write `architecture-and-decisions.md`, `benchmark-report.md`, `runbook.md`, implementation README. Perform independent code review and one mutation test in disposable copy; restore, hash and rerun unchanged tests. Make a small no-AI modification, e.g., lower capacity from four to one, add a domain failure case, or change sink aggregation without altering expected order; write tests and explain the impact. Document exact changes and the test results. Complete J01–J08 only after collecting real evidence. After initial implementation, integrate stronger Module 20 test practices and revisit performance with Module 21, without replacing project scope.

**Exit:** review and independent defense, gate decisions with explicit limitations. This is not evidence of a production deployment.

## 8. Acceptance test plan — write tests independently

A successful invocation is not a correctness test. Use exact outputs, identity sets, typed exception matching and resource-state assertions. Test gates must be based on observed behaviour, not configuration values alone. Use `pytest.mark.parametrize` for deterministic cases and `asyncio.run()` inside synchronous test functions (no extra async pytest plugin required). Run spawn tests in importable files. Test-controlled gates must always be released in cleanup even if assertions fail; supervise the whole scenario in a disposable subprocess.

| Test ID | Fixture and stimulus | Required independent assertion | Gate |
|---|---|---|---|
| T01 | 0, 1, 8, 128 jobs; repeated values, all modes | exact ordered IDs and values; empty has no handler calls | J01 |
| T02 | CPU 0, 1, 10, 100000, repeated inputs | exact formula oracle; same kernel across modes | J01/J07 |
| T03 | invalid W/Q/P, N, IDs, bool, negative/oversize payload, mode, budget | reject before creating resources; verify factory not called | J02 |
| T04 | W=1, Q=2; pause first handler, observe full put | 3 admitted, <=4 source candidates, queue=2, active=1; no extra jobs accepted until release | J02 |
| T05 | K=W+Q; gated thread; input larger than K | outstanding futures <=K; pending counter returns to zero; actual concurrency <=W | J02/J06 |
| T06 | reverse completion order by event | exact input-order output; independent value oracle | J01 |
| T07 | one child raises after sibling acknowledges start | expected ExceptionGroup leaf or causal error; sibling finally executes; no success list | J03 |
| T08 | producer blocked on full queue, then worker failure | producer cancelled, IDs reconciled, no join hang, primary cause retained | J03 |
| T09 | owner cancellation at verified full queue | original cancellation, gate release, accepted/abandoned exact IDs, no owned tasks | J04 |
| T10 | expire overall budget during worker wait; already expired budget | timeout propagates, cleanup runs; expired admission rejects | J04 |
| T11 | partial policy with one known domain failure and two successes | exact typed outcomes; fatal error still aborts in partial policy | J03 |
| T12 | mock success, ConnectError once then success, exhaustion, 429/503, 400 | exact attempts and typed terminal error; no unnecessary retry | J05 |
| T13 | Retry-After valid delta/date, malformed and over-cap; fake RNG; no remaining time | never retry early; cap respected; no extra attempt after expiry; final cause visible | J05 |
| T14 | raw body 4096 and 4097 bytes using mock and real loopback, invalid JSON/schema/encoding, redirect | accept valid boundary; reject oversized/invalid; streams closed | J05 |
| T15 | actual loopback body withheld after headers, occupied connection, gate cancellation | actual ReadTimeout; pool timeout if implemented; no extra request reaches server; closure verified | J05 |
| T16 | loopback success and connection reuse; cancellation during stream/backoff | correct data, owned client/stream/handlers closed; no extra retry on cancellation | J05/J06 |
| T17 | running thread and queued future, stop event, deadline | running future not forcibly cancelled; queued cancellation; cooperative worker exits | J06 |
| T18 | explicit spawn worker, ordinary exception, import probe | result and error observed; module import starts no workers; process pool joined | J06 |
| T19 | 5 repeated cycles, baseline/after owned tasks, threads, children, handles | no unexplained retained owned resources within measured scope; detector negative control | J06 |
| T20 | pause streaming output sink | input/output queue bound, worker-held jobs bounded, exact emitted set after release | J02/J06 |
| T21 | mutate bound to zero or remove cleanup in disposable copy | unchanged test fails for intended reason; restored original suite passes | J08 |
| T22 | matched sequential/concurrent workload, 5 paired runs, 1/2/3/4 workers where safe | equivalent output, raw times, scope and variability; no universal speedup target | J07 |
| T23 | import CLI module, invalid CLI, normal and failure invocation | no import side effect, deterministic nonzero failure status, sanitized logs | J06/J08 |
| T24 | unaided capacity or policy modification and test | explain change, predict outcome, verify unchanged regression suite | J08 |

For T04 and T09: explicitly observe the producer attempting a put into a full queue, not merely `qsize()` after a sleep. Add a test hook that sets an event immediately before `await put` when full; wait for worker start and this hook, then assert current state without releasing the gate. A producer may have obtained one unadmitted candidate; count separately. Instrumentation should not change the bounds; do not call an awaiting hook between successful admission and ledger update. Use a separate watchdog and release all gates in `finally`.

T14 exact-size JSON fixture: valid ASCII JSON `{"value":7}` plus trailing spaces to length 4096; 4097 must reject even if the JSON itself would parse. Count actual bytes as well as advertised length. HTTP fixture counters should reset per case, not leak between tests. For T15 use event signal after headers sent, hold body longer than configured read timeout, release when client closes; use bounded teardown. Injected ConnectTimeout/WriteTimeout validates classification only.

T21 negative control: change the queue constructor from `maxsize=capacity` to `maxsize=0` in a separate copy; run T04 unchanged, verify failure for over-admission rather than timeout alone. Alternative: deliberately misclassify a completed job as abandoned, or skip acknowledgement in a bounded subprocess. Restore the code, verify the original hash, repeat full tests; never delete a failing test or weaken assertion to obtain green status. Preserve both the failing and restored logs.

### Roadmap acceptance gates (J01–J08)

The following requirements apply to the project as a whole. Required evidence must be actual, not estimated. No averaging permits a critical failure to disappear.

| Gate | Required evidence | Pass conditions |
|---|---|---|
| J01 — Equivalent output | T01, T02, T06; independent oracle, supported-mode report | All supported required modes return exact correct ordered output for empty, one and multi-job cases. No mode assumed passed without execution. |
| J02 — Bounded execution | T03–T05, T20; actual observed queue/worker/future/task peaks | W/Q/P validated; gated producer waits; active <=W; queue <=Q; pending <=W+Q; task-count and finite output policy documented; no hidden unbounded sink. |
| J03 — Failure ownership | T07/T08/T11; exception types and teardown trace | Inject after sibling starts; error propagates, expected domain outcomes only in selected partial version; sibling cleanup, no owned unfinished tasks or unexplained successes. |
| J04 — Cancellation and deadline | T09/T10, timeout logs and identity ledger | Parent cancel while full and actual timeout propagate; pending/abandoned accounting correct, no hanging test; no claim of guaranteed termination. |
| J05 — HTTP correctness | T12–T16; mock vs socket logs, response bounds, close state | Success, transient retry, exhaustion, permanent status, actual oversized body rejection and actual loopback read timeout; client/server closure. Retry budget and route safety demonstrated. |
| J06 — Resource lifecycle | T17–T20/T23, 5 cycle resource snapshots, platform matrix | Owned threads/processes joined; spawn tested on supported runtime; async task/client/writer cleanup; additional supported safe start-method/platform tests attempted or explicitly unavailable. No unexplained owned leak. |
| J07 — Performance evidence | T22; baseline report, raw samples, matched workload and worker sweep | Correctness preserved, metrics and scope comparable; report slowdowns as well as speedups; explain CPU and memory limitations. No mandatory speedup. |
| J08 — Independent engineering | T21/T24; ADRs, runbook, security checklist, code review, no-AI defense | Original tests unchanged, deliberate defect detected and restored, independent modification passed, explain every owner/invariant and trade-off. |

Gate status vocabulary: not attempted, passed with attached evidence, failed, blocked/unverified, not applicable only with documented rationale. Unsupported platform is not a reason to mark an unexecuted required baseline test passed. J06 platform comparison may document unavailability; do not run unsafe fork merely to obtain evidence. If a core supported mode cannot be exercised, mark J01/J06 blocked. Any failed or blocked mandatory requirement prevents project completion. Later official module completion-gate may add requirements; this specification does not replace it.

## 9. Performance and resource evaluation

### 9.1 Plan before measuring

Hypotheses (not results): synthetic waiting jobs may benefit from overlapping waits; pure-Python CPU work may benefit from processes if task cost amortizes startup/IPC; fixed workers may reduce task creation relative to eager scheduling but need not reduce wall time; larger buffers can increase retention and queue latency without raising sustainable throughput. Write down hypotheses, target metrics and comparison boundaries before running tests.

| Workload | Baseline / candidates | Fixed variables | Report |
|---|---|---|---|
| square, N=0/1/8/32/128 | sequential, thread, process, async | input digest, validation, ordered result semantics | correctness, overhead, task/future peaks |
| waiting, N=8/32 | sequential, thread, async | 20 ms requested wait and identical square output | throughput, admitted-to-completed latency, wall time |
| CPU, N=8/32, payloads e.g. 50000/100000 | sequential, thread, spawn process | same loop and exact oracle, bounded inputs, same validation | startup overhead and reused-pool results as distinct regimes |
| HTTP, N=8/32 | 1 async worker vs 2/3/4 | local fixture, same server delay/status, limits, route, retries (success fixture) | actual local throughput, job latency, connection peak, server handler peak |
| streaming, N=32/128 | finite ordered vs incremental completion-order | same IDs/values; order semantics explicitly different | resource count and payload estimates, bounded sink | 

Worker sweep 1,2,3,4 where allowed by environment; vary Q separately (1,4,8) while holding W fixed. Do not combine both changes when attributing a performance difference. Avoid free-threaded or alternate start methods if unsafe; document platform evidence. When measuring a reused pool, all modes use equivalent steady-state scope; report separate fresh startup+shutdown totals, not a comparison that silently excludes process creation only. HTTP comparisons either both include initial client/server setup or both exclude it; document. No external API service or billing.

For each comparison: prepare deterministic input and expected outputs outside timing; warm up each mode separately; alternate or seed-shuffle paired order; run five independent paired repetitions (more only if justified); use `time.perf_counter_ns()` for elapsed wall time, record raw values and exact timing boundaries; validate result identity after each timed invocation; keep failed trials and reasons, do not cherry-pick. Include common validation and result materialization within equivalent batch timing, report separately if intentionally excluded. Record all configuration, OS, Python/build/GIL, visible CPUs, quota, memory allowance, dependencies, source hash, fixture hash and background load. Do not infer exclusive hardware from CPU count. Stop on unexpected resource growth or invalid results. Benchmark without debug instrumentation where possible, record diagnostic runs separately; do not use profiler time as benchmark time.

### 9.2 Metrics and units

- Batch elapsed time: monotonic wall clock from validated runner invocation start (including validation if it occurs inside call) to return after cleanup for lifecycle-inclusive run. State whether queue construction and worker startup are included. Deadline budget is measured from invocation even if benchmark boundary differs.
- Throughput: successful jobs / elapsed seconds for successful equivalent work. If comparing failure runs also report admitted rate and completed/failed/abandoned separately; no success throughput for dropped work.
- Queue wait: admission to worker start; service-region latency: start to terminal outcome; per-job end-to-end latency: admission to terminal outcome. For process workers report method and clock domain; use parent-observed submission-to-result if cross-process timestamps aren't established as comparable. Include queue delay and retry time separately if measured. Do not call five-trial medians a stable p99.
- High-water queue size, outstanding future peak, actual active handlers, direct child task creation count (not global asyncio tasks), observed server connections/handlers, attempt count and cancellation-to-cleanup duration. Clearly distinguish configured cap from observed maximum. Linux FD snapshots and owned thread/child identities are resource indicators, not memory metrics.
- Record payload counts and sizes; optional OS RSS snapshot/peak only with precise measurement definition (single process vs parent+children, shared pages counted); Python object retention and actual process memory are different. Detailed allocation profiling belongs to Module 21. If no reliable memory observer available, report logical bounds and mark memory measurement unverified, not zero.

### 9.3 Worked example (hypothetical)

Suppose 8 jobs have equivalent successful output; median baseline 160 ms and candidate 85 ms, using two workers. Speedup `160/85 = 1.882`; elapsed reduction `(1-85/160)*100 = 46.875%`; throughput estimates `8/0.160 = 50 jobs/s` and `8/0.085 ≈94.118 jobs/s`; efficiency `1.882/2≈94.1%` is a simple speedup-per-worker ratio only, not CPU utilization or strong-scaling evidence for waiting workloads. If per-job median increases from 20 to 23 ms, total throughput can still improve. These values are illustrative, not measured. For CPU parallelism compare process wall time and CPU quota; extra worker cost may produce speedup below 1. For empty N report throughput zero if elapsed positive, speedup only where denominator valid; don't divide by zero.

### 9.4 Required report skeleton

Fill with actual values, preserving all trial rows. Empty fields mean pending, not 0.

| Workload | Mode | W/Q/P/K | Trial | Wall ms | Success/failed/abandoned | Throughput jobs/s | Median job ms | Queue/future/active peak | Task count | Correctness |
|---|---|---|---:|---:|---|---:|---:|---|---:|---|
| [input digest] | [mode] | [configuration] | 1 | pending | pending | pending | pending | pending | pending | pending |

Summarize median/min/max and sample count, paired ratios if useful, measurement variability, environment, known bottleneck, rejected optimization, regression plan and resource observations. Establish any throughput floor or regression threshold only after baseline data, account for noise and rerun before diagnosing regression. Preserve tests while optimizing; do not weaken semantics to improve numbers.

## 10. Operational logging, security and restart runbook

### 10.1 Log schema and metrics

Emit structured local records with bounded fields: `run_id`, `event`, `mode`, `job_id` (bounded diagnostic log only), monotonic relative elapsed ms, `state`, stable `error_category`, `attempt`, `queue_size`, `active`, `pending`, `duration_ms`. Log admission closure, worker start/terminal, retry scheduled, deadline, shutdown and summary. Bound log retention (proposed maximum 1 MiB per run; drop optional verbose records with explicit count, never silently omit terminal summary). Store logs in disposable directory; never use job ID, exception message or raw URL as unbounded metric label. Use finite categorical labels; avoid secrets, raw payloads, credentials, personal data and full uncontrolled tracebacks. Record exception types and sanitized context; full local debug trace only from synthetic data with bounded retention. Run ID is for correlation, not a durable idempotency key. Test that raw payload or fake secret marker does not appear in logs. Do not let logging errors mask the primary failure.

### 10.2 Failure investigation runbook (write your own with actual evidence)

| Symptom | Investigate | Controlled recovery / verification |
|---|---|---|
| Queue saturated | Producer arrival, sink capacity, queue peak, worker waits | Gate and reproduce; throttle/reject; don't simply grow Q; verify bounds |
| Queue join hangs | Missing `task_done`, sentinel acknowledgement, failed consumer, owner scope | Capture task stack, cancel producer, await workers, drain residuals after teardown |
| Worker count grows with input | Task creation and outstanding futures | Fixed workers / bounded submission, T04/T05/T20 |
| CPU mode slower | Startup, pickling, kernel granularity, CPU quota | Separate fresh vs reused pool benchmark; keep baseline and correctness |
| Spawn recursively starts work | Import-time side effects, local lambdas, main guard | Import probe; top-level functions and explicit spawn |
| Loop unresponsive | Blocking function, long CPU chunk, synchronous source/sink | Heartbeat/debug; replace with async I/O or bounded offload; verify deadline |
| Retry storm | Multiple layers, cap, retry classification, Retry-After, remaining budget | Stop admission, remove hidden retries, verify exact attempt counts |
| Running thread does not exit | Missing stop check, blocking call, owner signal | Request cooperative stop, inspect stack, escalate only disposable supervisor |
| HTTP client leak | Response scope, retry closure, shared-client ownership | Close after workers, fixture release, verify stream/handler/client states |
| Inconsistent counts | Lost update, duplicate ID, cancellation between transitions | Reproduce with gate, assert ID partitions and value oracle, preserve primary error |
| Descriptor growth | Warm-up, unrelated tracker, file/socket owner | Repeat cycle, inspect identities, negative control, no claim of universal leak freedom |

Restart only after closure is verified or the supervisor has quarantined the failed lab. Preserve diagnostic evidence, avoid replaying uncertain external side effects blindly. Local pure computations are safe to recompute, but a real external operation may continue after local cancellation; retries require application-specific idempotency and reconciliation. No exactly-once, durable transaction, forced thread kill or guaranteed remote termination claims.

### 10.3 Security and safety checklist

- Run only trusted local synthetic code, fixed loopback endpoints or injected mock. Explicitly deny arbitrary URL, redirects, proxy env, unexpected encoding and unsafe serialization. Never disable TLS verification for external traffic; none is required here.
- Validate resource limits and all data before spawning. Bound bytes, input counts, attempts, queue entries, active work, retained logs and runtime; document what is not a hard memory/time cap.
- Keep dependency installation isolated; use official package index/project names, exact pins, record transitive versions; check hashes/known advisories according to approved dependency process. No unreviewed install scripts or credentials.
- Restrict file paths to disposable workspace, do not run destructive shell commands or interact with unrelated processes. Use subprocess argument arrays (no shell injection), finite watchdog, inspect descendant containment. Prefer cooperative cleanup.
- Review AI-generated code for hidden network calls, unbounded loops, unsafe commands, swallowed errors, test manipulation and dependency substitutions. Independently explain all code and tests; retain test integrity and evidence. Do not upload private records, secrets or proprietary code for debugging.

## 11. Reproducible local setup and execution

Use CPython 3.13, record the actual patch/build, and create an isolated virtual environment. The project baseline direct dependencies are `pytest==9.0.2` and `httpx==0.28.1`; HTTPX only needed for HTTP phase but J05 ultimately requires it. These are reproducibility pins, not claims they are the newest or vulnerability-free. Record lock/hashes under the dependency management practice from Module 08/C04, check transitive packages and advisories before installation. Package installation is the only optional external network step; use an approved local cache if offline. All workloads themselves remain offline or loopback; no paid APIs.

Commands for a POSIX shell from your own disposable workspace (create the directory yourself first):

```bash
python3.13 -m venv .venv
. .venv/bin/activate
python -m pip install pytest==9.0.2 httpx==0.28.1
python -m pip check
python -m pip freeze
python -VV
python project_fixture.py
python -m pytest -q test_project_fixture.py
```

Windows PowerShell: `py -3.13 -m venv .venv`, then use `.venv\Scripts\python.exe` directly for subsequent `-m pip`, `-VV`, script and test commands (no policy changes required). Use real file-backed invocation for spawn, not a notebook/interactive `__main__`. Verify platform `multiprocessing.get_all_start_methods()` and report actual explicit choice; 3.13 Linux commonly defaults to fork, Windows/macOS spawn; 3.14 changes relevant POSIX defaults, so choose explicit spawn. Do not use direct fork in a multithreaded parent. If testing forkserver separately, verify available and safe dependencies; document differences. `Queue.shutdown()` exists in 3.13 but sentinel protocol is the baseline here, not mixed shutdown schemes. `TaskGroup` requires 3.11+; project baseline remains 3.13. Use `sysconfig.get_config_var("Py_GIL_DISABLED")` for build support and `sys._is_gil_enabled()` for actual runtime state where available; extensions can change runtime GIL state. 3.14/free-threaded, Windows and macOS should be recorded as measured or unavailable, not assumed equivalent.

After implementing the workspace, support a CLI with these proposed invocations (they are target commands, not present software):

```bash
python cli.py --mode sequential --workload square --jobs 8
python cli.py --mode thread --workload wait --jobs 8 --workers 3 --capacity 4
python cli.py --mode process --workload cpu --jobs 8 --workers 2 --capacity 4
python cli.py --mode async --workload wait --jobs 8 --workers 3 --capacity 4
python -m pytest -q
python benchmark.py
```

Define `--mode http` as a controlled local fixture launcher or document separate test-only launch; never accept arbitrary URL CLI options. CLI failure should emit a bounded summary and nonzero exit code; decide stable codes, e.g. 2 invalid input, 1 execution failure, 124 timeout (project choice), and document interruption behaviour. Tests must not assume a platform-specific signal code. Provide a bounded subprocess harness using `subprocess.run([sys.executable, ...], timeout=30, check=False, shell=False)` for each hang-prone scenario, with bounded fixture output. `TimeoutExpired` is failure evidence; a direct child is killed/waited by run on timeout but descendants may remain. Use an authorized disposable process group/container/supervisor if needed and inspect owned children; no blanket kill commands. Limit output rather than capturing arbitrary unbounded output. Record fixture environment and actual command exit statuses. If dependency or platform setup fails, stop and record blocker, do not invent successful output.

## 12. Deliverables, review and independent defense

### 12.1 Submission bundle

| Deliverable | Required content |
|---|---|
| Implementation | jobs/runner/client/cli modules, type/validation contracts, bounded adapters, streaming extension and actual tests |
| Implementation README | local setup, commands, mode selection, bounds, expected outcomes, known limitations and cleanup |
| Architecture and decisions | ownership diagram, state machine, ADRs, workload decision, capacity/ordering/failure/security policy |
| Benchmark report | raw samples, equivalent inputs, hash/environment, median/range, latency/throughput and resource scope, limitations |
| Runbook | normal drain, abort, watchdog, leak investigation, restart and reconciliation |
| Evidence register | requirement ID -> test/log/commit/hash, actual vs expected, pass/fail/blocked; mutation and restored retest |
| Security checklist | authorized scope, dependency provenance, safe data handling, resource limits, no external endpoints |
| Independent review | code review findings, correction diff, rerun evidence, no-AI change and defense notes |

Write at least four ADRs: (1) selected execution models vs alternatives; (2) admission/queue/window limits and ordering; (3) failure policy, cancellation/deadline and retry semantics; (4) resource ownership, shutdown and observed limitations. Template: Context / decision / rejected alternatives / consequences / evidence / revisit trigger. A fifth ADR for streaming memory versus output ordering is useful if distinct. A decision is supported by actual data, not by naming a design pattern.

Evidence entry example (blank template): `J02 | T04 | expected Q<=2, A={0,1,2} | actual: pending | source hash: pending | logs: pending | reviewer: pending | decision: not attempted`. Preserve failure outputs rather than retrospectively changing expectations; if requirements change, document revision and test impact before remeasurement.

### 12.2 Independent defense (without AI)

Answer orally or in writing before checking any hints. Demonstrate code while answering; no model assistance for this step.

1. Trace one job in each mode from validation through final outcome; identify who owns it and when capacity is released.
2. Why does W not bound queued or created tasks? Prove the K and Q+W bounds under your assumptions; account for the producer's unadmitted candidate and streaming output.
3. Explain why threads can help blocking I/O but not necessarily pure Python CPU computation; discuss GIL, native code and process overhead.
4. Describe the state transition after a worker fails with a full queue. Why is waiting for `join()` first unsafe?
5. Explain the difference between accepted, failed, abandoned, cancelled, not admitted and completed. Can an abandoned job have executed?
6. How do you ensure exact output order without assuming completion order? How does your streaming mode differ?
7. Why is spawn used? Explain pickling, process isolation, import safety and platform restrictions.
8. Explain the difference between TaskGroup and gather on ordinary child failure, and why cancellation cannot be swallowed.
9. Distinguish a per-operation HTTP timeout from a total deadline, and why timeout may exceed nominal duration during cleanup.
10. Justify which errors can be retried, how Retry-After and jitter work, and why cancellation and ambiguous side effects are different from safe retry.
11. Explain why semaphore permits do not enforce requests per second and why connection limits, response bytes and task count are separate budgets.
12. Show one actual negative-control failure and restored retest; why is a matching aggregate count insufficient?
13. Explain your resource-leak observation, what it detects and what it cannot prove; distinguish process RSS from logical buffered entries.
14. Explain one observed slowdown or unexpected result with evidence rather than speculation; propose one controlled next experiment.
15. Modify one small requirement without AI (e.g., add a recoverable category, lower Q, or emit a bounded aggregate) and explain tests, effects and trade-offs.

Suggested local defense threshold: at least 12/15 accurate explanations with all critical topics (ownership/bounds, failure, cancellation, retry safety and test integrity) correct; all J01–J08 mandatory evidence must still pass. Threshold is a proposed learner readiness check, not an approved stage gate. If a topic fails, revisit relevant lesson, repair implementation and retest. Use AI only after independent attempt for explanation/review, then rerun independently. Do not copy reference code without understanding and adaptation; do not ask AI to generate holdout answers, weaken tests or manufacture results.

## 13. Real-world transfer and completion

The same patterns appear in document ingestion and RAG retrieval (bounded source/sink and connection pool), batch inference (CPU/GPU capacity and cancellation boundaries), feature computation (pure CPU kernels and IPC costs), MLOps pipelines (repeatable measurement and resource accounting), agent tool execution (idempotency and external side effects), backend systems (admission and tail latency), data engineering (lazy streaming) and SRE (drain/abort runbook, observation and failure containment). This local project develops reusable engineering judgment, not those full systems. Distributed durability, persistent orchestration, GPU scheduling and real provider quotas require separate knowledge and evidence.

Before declaring this project complete, confirm all milestones, J01–J08, independent code review, corrections, evidence and defense. Do not claim production readiness or learner mastery based on the brief or reference specimen. Record remaining compatibility and verification limitations; any required unexecuted test stays blocked. Revisit with Module 20 tests, and reuse benchmark and resource records in Module 21 without prematurely introducing profiler/native integration.

Next curriculum document: `Projects/README.md` (project index and execution navigation), then module `README.md`, `completion-gate.md`, `practice-questions.md`. Those documents are separate; this project brief does not create or replace them.
