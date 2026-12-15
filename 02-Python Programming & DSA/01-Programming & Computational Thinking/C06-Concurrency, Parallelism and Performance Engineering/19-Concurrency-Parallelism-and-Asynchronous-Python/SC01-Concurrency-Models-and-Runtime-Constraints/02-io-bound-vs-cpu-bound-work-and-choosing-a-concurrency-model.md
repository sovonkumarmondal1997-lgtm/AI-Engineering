# 02 — I/O-Bound vs CPU-Bound Work and Choosing a Concurrency Model

**Discipline:** 02-Python Programming & DSA  
**Stage:** 01-Programming & Computational Thinking  
**Category:** C06-Concurrency, Parallelism and Performance Engineering  
**Module:** 19-Concurrency-Parallelism-and-Asynchronous-Python  
**Subcategory:** SC01-Concurrency-Models-and-Runtime-Constraints  
**Level:** Beginner → intermediate → production-oriented engineering judgment  
**Baseline:** CPython 3.13, conventional GIL-enabled build; standard library only  
**Estimated study time:** 4–6 hours, excluding prerequisite remediation and optional exploration.

## 1. Purpose and learning outcomes

Imagine an AI service receives eight documents. It downloads each document, transforms its text and sends a request to a model. Should you use threads, processes, asyncio or a plain loop? You cannot answer from the word "AI" or the number of CPU cores alone. You must find where time goes, understand what can overlap, preserve correctness and measure the cost of your choices.

The previous lesson introduced execution vocabulary. This lesson turns that vocabulary into a repeatable engineering decision process. You will establish a sequential reference, compare equivalent implementations and defend a model under explicit constraints. Later files teach the detailed mechanisms and production safeguards; this lesson introduces only the APIs needed to compare models safely on a tiny, finite workload.

After completing the lesson, you should independently be able to:

- Distinguish I/O-bound, CPU-bound and mixed work using observations rather than labels.
- Explain why blocking I/O can overlap and why pure Python computation behaves differently in a conventional CPython interpreter.
- Identify the critical path, dependencies, task granularity, resource limits and potential overheads.
- Build equivalent sequential, thread-pool, process-pool and async examples; explain where each runs and waits.
- Separate elapsed duration, parent CPU time, worker CPU time, job latency, throughput and resource usage.
- Calculate speedup, parallel efficiency, overhead break-even and Amdahl's Law under stated assumptions.
- Make and revise a workload-selection architecture decision record (ADR) using actual results, negative tests and resource budgets.

**Learning sequence:** revise → classify → draw → calculate → predict → implement → test → measure → interpret → modify independently → defend.

## 2. Prerequisites and readiness check

| Prior knowledge | What to recall | Remediation |
|---|---|---|
| [19.01 — Concurrency Vocabulary](01-concurrency-vocabulary.md) | Overlap vs simultaneous execution; blocking vs async; threads, processes, coroutine tasks | Draw two waiting jobs overlapping on one core. |
| Computer Fundamentals | OS scheduling, CPU cores, address spaces, RAM, disk and network I/O | Review runnable vs waiting states and logical CPU vs physical core. |
| C01 Modules 03–05 | Functions, loops, integer arithmetic, basic time/space complexity | Trace a loop summing squares and explain why doubling n increases work. |
| C02 Modules 06, 07, 14, 15 | Exceptions, files, clocks, networking and serialization | Run a safe file read; contrast a Python object and its serialized representation. |
| C03 Modules 10, 12 | Dataclasses, mutability, context managers | Explain immutable input and why a `with` scope owns cleanup. |
| C04 Module 08; C05 Module 09 | Main guard, script execution, assertions and tests | Run a local module and a unit test from a terminal. |

Before continuing, answer: Can a synchronous caller wait while another thread progresses? What happens if two jobs require the same mutable state? Which clock measures elapsed time including waiting? Why might two separate processes have independent values for the same global name? If uncertain, revisit the listed owners. Do not assume completion merely because a prior file exists.

## 3. Workload classification from first principles

### 3.1 What is a workload?

A workload describes the operations performed, inputs, dependencies, frequency, resource demand and success criteria. A job may spend time doing CPU work, waiting on I/O, waiting for another job or waiting for a resource permit. An application can be CPU-bound at one stage and I/O-bound at another. A **bottleneck** is the resource or dependency limiting the metric you care about under the current conditions.

Consider a single job with 5 ms of computing, 80 ms awaiting a remote reply and 5 ms computing again. Its ideal service duration is 90 ms. Only 10 ms is active CPU demand in this simplified model. An independent job can make progress during the first job's wait. But if a later operation requires the first reply, it cannot start early just because a worker is free.

```text
Time →      0   5                       85  90 ms
Job A       [CPU][------ wait -----------][CPU]
CPU         [ A ][available for other work][ A ]
```

The CPU can execute other runnable work while a job is waiting. A stalled lock, scheduler delay or downstream rate limiter may also create waiting; those are not automatically I/O bottlenecks.

### 3.2 I/O-bound work

I/O means input/output: obtaining or sending data through files, devices, sockets or external services. A job is I/O-bound when progress is primarily limited by such operations rather than by computation. Typical examples:

| Operation | Potential source of wait | Important caveat |
|---|---|---|
| File read/write | Device latency or bandwidth | OS page cache can turn a repeated read into memory/CPU work; parsing may dominate. |
| Network request | DNS, connection, TLS, remote execution, transfer | A saturated remote service or rate limit will not become faster with more clients. |
| Database query | Pool acquisition, server execution, disk or network | Client may wait while database server is CPU-bound; improve query/index before fan-out. |
| Object storage upload | Bandwidth and remote acknowledgment | Serialization, compression and encryption may dominate local CPU. |

With a synchronous library a call can block the calling thread until the operation completes. On conventional CPython many blocking I/O operations release the GIL while waiting, enabling other Python threads to execute. With a compatible nonblocking API, an async task can suspend while its event loop services other tasks. Neither method reduces the fundamental external service time by itself.

### 3.3 CPU-bound work

A CPU-bound workload spends most relevant time computing. Examples include pure Python loops for feature extraction, text transformation, mathematical search or expensive parsing. A single sequential CPU-heavy job might occupy one logical execution resource for much of its duration. Multiple independent CPU jobs can benefit from simultaneous execution if their implementation and hardware permit it.

```text
CPU-heavy job: [ compute ][ compute ][ compute ] → result
Waiting job:   [compute][------ wait ------][compute] → result
```

The lesson's workload uses `sum(i * i for i in range(n))`. It consumes each generated square and adds it to the result. For fixed-size arithmetic, the loop performs O(n) operations and holds O(1) auxiliary objects rather than storing n squares. Python integers are arbitrary precision, so operation cost and the result's bit length are not universally constant; the lab bounds n and uses this simplified complexity model. This is deliberately a loop for measuring Python computation, not an efficient way to evaluate the mathematical sum in production. In a real implementation an equivalent closed-form formula would be a better algorithmic candidate, subject to correctness requirements.

### 3.4 Mixed workloads

A real pipeline often combines waiting and computation:

```text
Fetch record → decode/parse → transform → write result
  network       CPU/memory      CPU        file/network
```

The limiting stage can shift when data size, caching, worker count or service health changes. E.g. small documents may be network-limited; large compressed documents may be decompression-limited. Classification can also depend on the perspective: the local Python caller waiting for a GPU kernel is not necessarily CPU-bound, while GPU compute may limit the whole system. Separate host work from accelerator work; accelerator scheduling belongs to later disciplines.

Start by measuring stages separately, then measure the full workflow. Do not choose a separate executor for each function merely because it has an I/O or CPU label. A simple implementation may satisfy the end-to-end objective without added coordination.

## 4. How to diagnose the limiting resource

### 4.1 Wall time and CPU time

- `time.perf_counter()` returns a high-resolution elapsed-time clock; subtract two readings. It includes sleeping and other elapsed waiting time. It is not a date/time stamp.
- `time.process_time()` measures user + system CPU time of the current process; it excludes sleep and does not aggregate child process CPU time.
- `time.thread_time()` measures CPU time of the current thread, excluding waiting. Do not use a thread-clock interval spanning an `await` as the CPU time of one coroutine: other tasks can execute on the same thread.

For a single process over a measured interval, a rough average consumption in logical-CPU equivalents is `process CPU seconds / wall seconds`. For example 0.8 CPU seconds / 2 elapsed seconds = 0.4 CPU equivalents (40% of one logical CPU). 3 CPU seconds / 1 elapsed second = 3 CPU equivalents, possible with parallel native threads or a free-threaded build. This is not the percentage of the entire machine. If a monitoring tool normalizes by four available CPUs, 3 equivalents is 75% of that four-CPU capacity. State the denominator. A ratio alone cannot establish why a job waited, prove GIL contention, or exclude simultaneous native computation. Across processes, use scope-consistent process-tree or worker CPU metrics.

### 4.2 Practical investigation

1. Establish the exact request/batch boundary and what counts as success.
2. Measure wall duration for each stage and the complete job; repeat with the same input.
3. Compare CPU demand, file/network latency, external service metrics, queue depth and memory budget. Record CPU affinity/quota and native library settings. Observe local symptoms, not guessed causes.
4. Form a hypothesis: CPU, I/O, contention, memory bandwidth, downstream capacity or a mixture.
5. Change one variable at a time (worker count, task size, model or algorithm); preserve outputs and verify errors.
6. Confirm improvement for the metric and resource budget that matter. If the results overlap within variation, report inconclusive instead of picking a winner.

Low CPU usage does not prove I/O-bound: it may mean lock contention, idle workers or a throttled dependency. High CPU usage does not prove there is parallelizable CPU work: it may be overhead, polling, serialization or contention. OS-reported I/O wait is a system-level observation, not a precise per-job measurement. Use multiple signals. Full profiling and regression methodology are Module 21's responsibility.

## 5. Execution-model mechanics and runtime constraints

### 5.1 Sequential execution: the reference design

One control flow executes A then B then C. It has minimal coordination, predictable order and straightforward exception propagation. It may be the best choice for small, dependent or infrequent tasks, or where the downstream operation must be serialized. Always establish a correct sequential reference before adding concurrency.

### 5.2 Threads and thread pools

Threads execute within one process and can access its address space. The OS schedules runnable native threads. A thread waiting on suitable I/O can stop consuming CPU while another runs. A pool reuses a limited number of workers rather than creating a thread per job. Results are collected by the owning caller.

```text
Caller → work submissions → thread A (wait / resume) ┐
                         → thread B (wait / resume) ├→ results → caller
            Same process, shared address space       ┘
```

`ThreadPoolExecutor(max_workers=k)` caps worker count, not all submitted/queued work. `map(fn, items)` returns results in input order; workers can finish in a different order. In CPython 3.13 it can submit the finite iterable eagerly. The lab caps items separately at eight. Do not use this example unchanged for unbounded streams. The context manager waits for shutdown when exiting, including after exceptions; failure does not necessarily abort all other jobs immediately. Future-level handling, bounded submission and worker cancellation are File 03's responsibility.

Threads often fit synchronous I/O libraries or coarse native computations releasing the GIL. Shared memory avoids some IPC costs but creates ownership and synchronization risks. Do not concurrently mutate a shared list, dictionary or multi-step invariant without a justified design.

### 5.3 CPython and the GIL (operational awareness)

The Global Interpreter Lock in a conventional CPython 3.13 interpreter restricts simultaneous execution of Python bytecode by threads sharing that interpreter. Threads can still overlap waiting. Native extensions can release the GIL during work; a suitable library may use native parallelism. Threads are therefore not categorically useless for CPU-heavy applications. Check the particular implementation, library behavior, actual build and workload.

CPython 3.13 also has an optional experimental free-threaded build. Version, build capability and actual runtime GIL status are different; extensions may affect runtime behavior. Do not infer thread safety from the GIL or from its absence. File 14 owns version-specific free-threading and runtime compatibility. This lab runs conventional CPython 3.13; other interpreter/build combinations require separate verification.

### 5.4 Processes and process pools

Separate OS processes normally have independent virtual address spaces and interpreter state. In conventional CPython each worker interpreter has its own GIL, so independent Python computation can run simultaneously when CPU resources are available.

```text
Parent: input → serialize → transport ─┬→ Process A: decode → compute ┐
                                      └→ Process B: decode → compute ┤
Parent: results ← deserialize ← transport ←─────────────────────────┘
```

`ProcessPoolExecutor(max_workers=k, mp_context=mp.get_context("spawn"))` starts/reuses a fixed maximum of workers, sends eligible callables and arguments across process boundaries, and returns results. Worker functions and classes are defined at module scope so the new interpreter can import them. The `if __name__ == "__main__":` guard prevents the top-level entry point from recursively starting more processes. The lab selects `spawn` explicitly rather than relying on platform defaults. Do not use untrusted pickle data. File 04 covers process pools and pickling in depth; File 16 covers start methods and platform defaults.

Costs include interpreter startup/imports, serialization/deserialization, transport, scheduling, copies and extra memory. An isolated address space does not make side effects on shared files/databases safe. If work is too small or depends on huge data transfers, process overhead can overwhelm any parallel benefit.

### 5.5 Async I/O

`asyncio` allows coroutine tasks to cooperate on an event loop. A task executes until it suspends at an appropriate awaitable or completes. Other ready tasks can then progress. A normal loop in one thread does not execute multiple Python computations simultaneously.

```text
One loop thread:
  A: start → suspend on I/O ─────────────→ resume → done
  B:          start → suspend on I/O → resume → done
  CPU: [A][B]     ... other ready work ... [B][A]
```

`async def` creates a coroutine function. Calling it produces a coroutine object, not a running job. `await asyncio.sleep(delay)` suspends the task; `time.sleep(delay)` blocks the thread that calls it. Async is only effective for waiting when the library provides appropriate awaitable/nonblocking behavior, or blocking work is carefully offloaded. A long CPU loop inside `async def` blocks the event loop until it returns or genuinely suspends. Adding `async` or scheduling more tasks is not CPU parallelism.

The lab uses `asyncio.run()` at the script boundary and `asyncio.TaskGroup()` (3.11+) with groups of at most k jobs. Normal scope exit waits for group tasks. An ordinary task failure cancels siblings and raises a grouped exception after cleanup. This fixed-batch model is easy to bound but a slow item can delay admission of the next batch; it is not a work-conserving production queue. Files 07–13 own detailed task, timeout, cancellation, client and backpressure patterns.

### 5.6 Decision matrix

| Model | Candidate when | Main overhead / constraint | Reject or reconsider when |
|---|---|---|---|
| Sequential | Small or dependent work, sufficient latency/throughput | Cannot overlap independent waits | Measured waiting or independent compute dominates and misses objective |
| Thread pool | Independent blocking I/O or verified GIL-releasing work | Thread stacks, scheduling, contention, shared state | Pure Python compute saturates one interpreter; unsafe client sharing; too many blocked threads |
| Process pool | Independent coarse CPU tasks, isolation useful, spare CPU capacity | Startup/imports, pickling, IPC, memory | Small tasks, large transfers, memory limits, limited CPU quota, non-picklable work |
| Async I/O | Many independent waits, compatible async libraries, bounded admission | Loop coordination, task state, cancellation, async integration | Blocking calls/long CPU work on loop, excessive task creation, low concurrency requirements |
| Hybrid | Measured distinct waiting and computing bottlenecks | Multiple ownership domains, queues, transport, failure coordination | Simpler model meets objectives; extra layers not justified |

A synchronous interface may internally use a pool; an async interface may wait on one job at a time. Choose based on execution behavior and contracts, not names. Never assume the model changes the algorithm's complexity or guarantees a speedup.

## 6. Hardware, scheduling, granularity and resource costs

### 6.1 Execution capacity is not worker count

A physical core is a CPU execution resource. Simultaneous multithreading may expose more logical CPUs than physical cores; these share some resources. The OS can restrict runnable threads/processes to certain CPUs (affinity), and a container can have a CPU-time quota smaller than the visible CPU count. In CPython 3.13 `os.cpu_count()` reports logical CPUs, `os.process_cpu_count()` reports logical CPUs usable by the calling thread; these values can be overridden and are not proof of quota or sustained throughput. On Linux cgroup v2, `cpu.max` contains quota and period in microseconds or `max` for no quota at that level; ancestor limits and competing workloads may also matter.

Example: `200000 100000` allows approximately two CPU equivalents on average over quota periods, even if eight logical CPUs are visible. This is a capacity constraint, not a promise of two dedicated physical cores. More workers may lead to context switches, cache disruption, memory bandwidth saturation or CPU throttling. A native numerical library may use several internal threads per worker: four processes × eight native threads can yield 32 runnable native workers before accounting for other threads. Measure and control oversubscription with library-specific settings rather than guessing.

### 6.2 Task granularity and overhead

Granularity is the size of work per scheduling/communication unit. Tiny tasks pay overhead frequently. Larger chunks can amortize overhead but reduce load balancing and increase per-chunk latency, memory or retry cost. Distinguish task count, active workers, queued input and batch size. For a uniform finite workload of N independent jobs, one idealized elapsed-time model is:

`T(k) ≈ ceil(N/k) × t_job + overhead(k)`

Here k is the number of independently effective execution slots, not automatically the configured worker count. For CPU work assume genuinely parallel slots; for waiting work the formula is only an idealized overlap model. Actual scheduling can overlap overhead, waits and computation, and heterogeneous jobs can be imbalanced. If work requires total CPU demand C and effective sustained capacity k, C/k is a lower bound on CPU-limited elapsed time (ignoring overhead); dependencies may impose a longer critical path.

**Worked break-even example (hypothetical):** eight independent CPU jobs of 20 ms each, four effective cores, no other limits. Sequential time ≈ 160 ms. Ideal parallel compute ≈ 40 ms. If process setup and transport on the critical path add 100 ms, total ≈ 140 ms, speedup ≈ 1.14×. If overhead is 180 ms, total ≈ 220 ms, slower than sequential. If overhead can be amortized by reusing workers over many batches, conclusions may change. Do not subtract a guessed startup cost from measured time and call the result observed compute performance.

### 6.3 Memory and communication costs

Threads share process memory but each has execution state and stack overhead. Processes commonly duplicate interpreter state, imports, private heaps and transported objects; some pages may be shared and copy-on-write behavior depends on the OS/start method. Async tasks are not free: they retain coroutine state, input buffers and references; pending tasks may outnumber active requests.

**Illustrative capacity calculation:** parent private working set 120 MiB, four child workers each needing 80 MiB incremental private memory, eight buffered inputs of 2 MiB each, and eight results of 1 MiB each. A simple additive estimate is `120 + 4×80 + 8×2 + 8×1 = 464 MiB`, before IPC/transient copies, allocator effects, shared pages and reserve. 1 MiB = 1,048,576 bytes. This is a planning estimate, not measured RSS. Avoid summing RSS blindly because shared pages may be counted more than once. For real decisions measure the process tree and relevant system/container memory, including peaks. A worker cap does not bound memory if inputs, outputs or pending jobs can grow without bound.

## 7. Performance metrics and mathematical reasoning

### 7.1 Latency and throughput

Latency is elapsed time for a single job from a defined start to end, including queue time if measuring end-to-end response. Batch duration is time for the entire batch. Throughput is successfully completed jobs divided by elapsed duration over a defined interval.

Suppose eight independent waiting jobs each take 20 ms with negligible compute. Sequential batch ≈ 160 ms, throughput ≈ `8/0.160 = 50 jobs/s`. Four concurrent slots ideally complete the batch in two waves ≈ 40 ms, throughput ≈ `8/0.040 = 200 jobs/s`. A job's actual service time remains about 20 ms; a job admitted in the second wave can have about 40 ms end-to-end latency from submission. Do not confuse `batch_duration / jobs` with per-job latency. Report latency percentiles only from actual job-level durations and enough observations. More concurrency can raise tail latency due to queueing or external contention even as throughput increases.

### 7.2 Speedup, reduction and efficiency

For equivalent workload and measurement boundary:

- Speedup `S = T_seq / T_candidate`. Greater than 1 is faster; less than 1 is slower.
- Time reduction `% = (T_seq - T_candidate) / T_seq × 100`.
- Parallel efficiency `E = S/p`, where p is the number of processing resources in a genuine parallel experiment. It is often reported as a percentage. Do not label thread or async waiting overlap as CPU parallel efficiency; p is not the number of coroutine objects.

Worked CPU example: T_seq = 12 s; T_parallel = 4 s on 4 effective processing units. Speedup = 3×; time reduction = 66.67%; parallel efficiency = 3/4 = 75%. Throughput improvement on the same completed work is 200%, not a 200% time reduction. If a process pool has four configured workers but not four verified available execution resources, `S/4` may be a worker-normalized scaling indicator, not hardware efficiency.

### 7.3 Amdahl's Law: limits of fixed-workload parallelism

Let fraction f of the single-processor duration be inherently serial and (1−f) be perfectly parallelizable. Assume fixed workload size, identical processing resources, ideal division and no added overhead. Then

`T_p / T_1 = f + (1 - f)/p`

`S(p) = 1 / (f + (1 - f)/p)`

For f = 0.2, T_1 = 10 s, p = 4:

1. Serial portion = 10 × 0.2 = 2 s.
2. Parallel portion = 10 × 0.8 / 4 = 2 s.
3. T_4 = 4 s; S(4) = 2.5×; efficiency = 62.5%.
4. Even with unlimited processing units the ideal limit is 1/0.2 = 5×.

| p | Ideal duration (s) | Ideal speedup |
|---:|---:|---:|
| 1 | 10.0 | 1.000 |
| 2 | 6.0 | 1.667 |
| 4 | 4.0 | 2.500 |
| 8 | 3.0 | 3.333 |

If extra critical-path overhead at p=4 is 0.5 s, the modeled duration is 4.5 s and speedup ≈ 2.22×. This is an extended illustrative model, not part of the ideal law. Do not use Amdahl's Law directly as a formula for network I/O concurrency or infer a serial fraction from a single noisy measurement. For growing workloads, heterogeneous stages and constrained resources, measure and model the actual system.

## 8. Engineering decision workflow

```text
Define result contract + performance objective + resource budget
                  ↓
Correct sequential reference → stage measurements → bottleneck hypothesis
                  ↓
Independent work?  no → respect dependency order / improve algorithm
                  yes
                  ↓
Primarily waits? → blocking library: thread candidate
                 → compatible async library: asyncio candidate
Primarily CPU?   → conventional pure Python: coarse process candidate
                 → native/free-threaded: verify thread candidate
Mixed?          → measure stages; start simple; split only if justified
                  ↓
Bound workers, admitted inputs, memory and downstream usage
                  ↓
Equal outputs? failure behavior acceptable? cleanup correct?
                  ↓
Repeat measurements → choose simplest adequate model → document reversal criteria
```

For example, an endpoint with 100 ms p95 response target and 10 concurrent requests must meet that latency under the specified arrival pattern. An eight-item synthetic batch does not establish p95 for this endpoint. Compare against actual constraints, not just highest benchmark throughput. If the baseline already meets objectives, sequential execution may win on maintenance, debugging and resource cost.

## 9. Guided lab A — Comparative finite workload experiment

**Difficulty:** intermediate. **Objective:** compare identical work using the four models, varying worker/task limits 1, 2, 4 and task granularity. Prerequisites: §§2–8. **Environment:** desktop Linux/macOS/Windows CPython 3.13 standard library, ordinary user terminal, no network, no paid API or GPU; execution was designed for a small local lab. On a constrained machine stop the lab if it interferes with other work. Record exact OS, Python patch/build, CPU resources and quota if applicable; do not assume cross-platform timings.

**Contracts:** eight independent immutable jobs at most; n from 0 through 600,000; wait from 0 through 0.05 seconds; allowed worker counts 1/2/4; sequential exactly 1. Values are ordered by input, each job produces one result. For a failed job, the batch raises rather than returning partial success; other workers may already have run. There are no externally visible job side effects. Parent owns returned results; workers do not mutate shared job state. Async groups have at most k tasks and the next group begins only after current group exits. Pools may queue all eight inputs, not arbitrary streams. The result includes job ID, computed value, measured thread CPU segment and PID.

| Workload | Input | Characteristic |
|---|---|---|
| wait | eight seeded small integers, 20 ms sleep each | Synthetic waiting, not real network/disk latency |
| cpu | eight seeded n around 500,000, no sleep | Bounded pure-Python CPU work |
| tiny | eight seeded n around 20–40, no sleep | Overhead-sensitive computation |
| mixed | same CPU inputs as cpu + 20 ms sleep each | Synthetic mixed work |

**Predict before running:** Which model overlaps waiting? Does the 4-task async CPU case execute computations in parallel? Will cold process startup dominate tiny work? What would change if a pool already existed? Record predictions with reasons, not target speedups.

Create a disposable directory outside the curriculum tree (e.g. `lesson19_02_lab/`). Save the following complete script as `compare_models.py`. Keep the main guard and run from a terminal, not an interactive notebook. The code deliberately includes a CPU loop inside an async task as a negative design comparison; do not copy that model into a responsive service.

```python
"""Small synthetic workload comparison; run as a script, not a notebook."""
import asyncio
from concurrent.futures import ThreadPoolExecutor, ProcessPoolExecutor
from dataclasses import dataclass
import multiprocessing as mp
import os
import platform
import random
import statistics
import sys
import sysconfig
import time


@dataclass(frozen=True)
class Job:
    job_id: int
    n: int
    delay: float


@dataclass(frozen=True)
class Result:
    job_id: int
    value: int
    cpu_s: float
    pid: int


def validate_job(job):
    if type(job.n) is not int or not 0 <= job.n <= 600_000:
        raise ValueError("n must be an integer from 0 to 600000")
    if not 0 <= job.delay <= 0.05:
        raise ValueError("delay outside lab budget")


def calculate(n):
    return sum(i * i for i in range(n))


def sync_job(job):
    start = time.thread_time()
    validate_job(job)
    if job.delay:
        time.sleep(job.delay)
    value = calculate(job.n)
    return Result(job.job_id, value, time.thread_time() - start, os.getpid())


async def async_job(job):
    validate_job(job)
    if job.delay:
        await asyncio.sleep(job.delay)
    # Measure only the CPU segment: other tasks can run during await.
    start = time.thread_time()
    value = calculate(job.n)  # Deliberately inline, not parallel or offloaded.
    return Result(job.job_id, value, time.thread_time() - start, os.getpid())


async def async_batch(jobs, workers):
    results = []
    for offset in range(0, len(jobs), workers):
        async with asyncio.TaskGroup() as group:
            tasks = [group.create_task(async_job(job))
                     for job in jobs[offset:offset + workers]]
        results.extend(task.result() for task in tasks)
    return results


def run(mode, jobs, workers=1):
    if mode not in {"sequential", "threads", "processes", "async"}:
        raise ValueError("unknown mode")
    if type(workers) is not int or workers not in (1, 2, 4):
        raise ValueError("workers must be 1, 2 or 4")
    if len(jobs) > 8:
        raise ValueError("at most eight jobs in this lab")
    if mode == "sequential":
        if workers != 1:
            raise ValueError("sequential mode requires one worker")
        return [sync_job(job) for job in jobs]
    if mode == "threads":
        with ThreadPoolExecutor(max_workers=workers,
                                thread_name_prefix="lesson02") as pool:
            return list(pool.map(sync_job, jobs))
    if mode == "processes":
        with ProcessPoolExecutor(max_workers=workers,
                                 mp_context=mp.get_context("spawn")) as pool:
            return list(pool.map(sync_job, jobs, chunksize=1))
    return asyncio.run(async_batch(jobs, workers))


def make_jobs(kind, count=8):
    if type(count) is not int or not 0 <= count <= 8:
        raise ValueError("count must be from zero to eight")
    rng = random.Random(42)
    if kind == "wait":
        return [Job(i, rng.randrange(1, 20), 0.02) for i in range(count)]
    if kind == "cpu":
        return [Job(i, rng.randrange(480_000, 520_001), 0.0) for i in range(count)]
    if kind == "tiny":
        return [Job(i, rng.randrange(20, 40), 0.0) for i in range(count)]
    if kind == "mixed":
        return [Job(i, rng.randrange(480_000, 520_001), 0.02) for i in range(count)]
    raise ValueError("unknown workload")


def expected(jobs):
    # Independent arithmetic oracle, not a second call to calculate().
    return [(j.job_id, (j.n - 1) * j.n * (2 * j.n - 1) // 6) for j in jobs]


def check(jobs, results):
    if [(r.job_id, r.value) for r in results] != expected(jobs):
        raise AssertionError("incorrect, missing, duplicate or misordered result")


def benchmark(kind, configurations, repeats=3):
    jobs = make_jobs(kind)
    samples = {config: [] for config in configurations}
    # Rotate configuration order between rounds; each timed call creates and closes
    # its own pool or loop. No steady-state claim and no discarded runs.
    for round_id in range(repeats):
        offset = round_id % len(configurations)
        order = configurations[offset:] + configurations[:offset]
        for mode, workers in order:
            wall_start = time.perf_counter()
            cpu_start = time.process_time()
            results = run(mode, jobs, workers)
            parent_cpu = time.process_time() - cpu_start
            elapsed = time.perf_counter() - wall_start
            check(jobs, results)
            job_cpu = sum(r.cpu_s for r in results)
            pids = len({r.pid for r in results})
            samples[(mode, workers)].append((elapsed, parent_cpu, job_cpu, pids))
    baseline = statistics.median(x[0] for x in samples[("sequential", 1)])
    print(f"WORKLOAD {kind}: n={[j.n for j in jobs]}, repeats={repeats}")
    for (mode, workers), rows in samples.items():
        median = statistics.median(row[0] for row in rows)
        print(f"{mode:10} {workers} wall_ms={[round(r[0]*1000,3) for r in rows]} "
              f"median_ms={median*1000:.3f} jobs_s={len(jobs)/median:.2f} "
              f"ratio={baseline/median:.3f} "
              f"parent_cpu_ms={[round(r[1]*1000,3) for r in rows]} "
              f"job_cpu_ms={[round(r[2]*1000,3) for r in rows]} "
              f"distinct_job_pids={[r[3] for r in rows]}")


def main():
    print("Python:", sys.version.split()[0], platform.python_implementation())
    print("OS:", platform.platform(), "machine:", platform.machine())
    print("GIL:", sys._is_gil_enabled(), "build:", sysconfig.get_config_var("Py_GIL_DISABLED"))
    print("logical CPUs:", os.cpu_count(), "usable:", os.process_cpu_count())
    print("start methods:", mp.get_all_start_methods(), "lab process context: spawn")
    configurations = [("sequential", 1)] + [
        (mode, workers) for mode in ("threads", "processes", "async")
        for workers in (1, 2, 4)
    ]
    for kind in ("wait", "cpu"):
        benchmark(kind, configurations)
    small = [("sequential", 1), ("threads", 2), ("processes", 2), ("async", 2)]
    for kind in ("tiny", "mixed"):
        benchmark(kind, small)


if __name__ == "__main__":
    main()
```

### 9.1 Walkthrough: what executes where?

1. `make_jobs()` uses a local seeded random generator to produce identical inputs for each comparison. A seed supports reproducibility within the environment; record the actual printed n values too. `Job` is frozen and holds small scalar values.
2. `sync_job()` validates bounds, sleeps if requested, then evaluates the sum. It returns a value instead of updating a shared mutable counter. `async_job()` uses a suspending sleep but runs calculation inline; its CPU clock begins after the await, so other coroutines' CPU time during waiting is not attributed to this job.
3. `run()` rejects excessive work and invalid configurations before creating workers. Sequential calls finish one at a time. The thread pool maps work to threads in the parent process. The process pool transfers importable job/function objects to workers in separate processes. Async uses a task group for each finite wave. Empty input returns an empty list; zero n returns zero.
4. `list(pool.map(...))` retrieves values in input order and surfaces exceptions; this ordering is a result-collection guarantee, not evidence of execution order. `TaskGroup` waits for the tasks in its scope, then their results are collected in input order. Failures have different sibling behavior; the batch-level contract is to raise, not guarantee identical cancellation.
5. `expected()` uses the formula `(n−1)n(2n−1)/6`, implemented using integer division, as an independent arithmetic oracle for nonnegative n. Example n=4 gives 0+1+4+9=14, matching 3×4×7/6=14. Validation is outside the formula's intended domain. The timed worker retains the loop intentionally. `check()` verifies exact IDs, order and values, including missing/duplicate results, after timing. It raises explicitly even when Python assertions are disabled.
6. `benchmark()` measures each entire runner call, including setup, scheduling, output collection and shutdown; it excludes generating the inputs and correctness checking. Each call creates a fresh pool or event loop. No explicit warm-up here: this is a per-batch lifecycle-inclusive comparison, not a controlled machine cold boot or a steady-state service test. Three rounds rotate configuration order to reduce one systematic bias, not eliminate all environmental variation. It prints every sample, median, throughput calculated from median, and baseline/candidate duration ratio. Tiny rounded ratios can display 0.000 without being zero; use more precision if needed.
7. Parent CPU and job CPU are separate: parent process CPU includes all its threads and runtime coordination; excludes children. Sum of job CPU readings approximates measured worker segments and excludes pool startup and other worker overhead. The async segment excludes validation and waiting; sync segments include validation and CPU overhead around sleep. These are diagnostic approximations, not directly interchangeable whole-process-tree metrics. Number of distinct job PIDs indicates which processes executed jobs, not proof of simultaneous computation or the full pool size.

### 9.2 Run safely and record results

From the lab directory:

```bash
python --version
python -m py_compile compare_models.py
python compare_models.py
```

On Linux where GNU `timeout` is available, use `timeout 60s python compare_models.py` as an outer lab guard. On other systems use a supervised terminal and a 60-second lab budget; stop the isolated run if it exceeds the budget and verify owned workers have exited. An outer timeout is not a production cancellation mechanism or a universal descendant-process cleanup guarantee. Do not kill unrelated processes. If stopped, mark the run incomplete; do not silently discard timed-out samples or substitute guessed results. Only the synthetic workload and fixed repetitions are authorized. Run tests and benchmark separately; close resource-heavy apps if practical and note unavoidable background activity.

**Expected observations (not guaranteed timings):** wait jobs should commonly show reduced elapsed batch duration with more thread/async slots; CPU jobs should not obtain Python bytecode parallelism merely from more thread or async tasks on the conventional build. Processes may or may not improve the CPU batch because startup, scheduling and transfers count. Tiny work often favors the loop. Mixed work may overlap waiting while CPU remains serial in one interpreter. Do not turn these hypotheses into timing assertions.

**Measurement table to complete from your run:** use all raw samples (ms), median, range, throughput and ratio for each mode/worker count. Preserve the full output separately.

| Workload | Model | Workers/slots | Samples (ms) | Median (ms) | Jobs/s | Speedup vs seq | Result check |
|---|---|---:|---|---|---|---|---|
| wait | sequential | 1 | | | | | |
| wait | threads | 1 / 2 / 4 (separate rows) | | | | | | |
| wait | processes | 1 / 2 / 4 (separate rows) | | | | | | |
| wait | async | 1 / 2 / 4 (separate rows) | | | | | | |
| cpu | all four | expand as above | | | | | |
| tiny, mixed | all four | seq 1; others 2 | | | | | |

For each workload compute `median_ms / 1000` before dividing eight by seconds. Compare spread as well as medians. Three repeats are educational evidence only, not enough for statistical guarantees or production latency percentiles. No actual runtime measurements are promised in the lesson; the accompanying verification report contains one executed specimen, and your results will vary. Do not use its results as your own.

### 9.3 Guided correctness and failure tests

Save this complete file as `test_compare_models.py` in the same lab directory. It checks all models at supported worker counts, boundaries, invalid configurations, a deliberate job failure and observable owned-worker cleanup. No sleeps are used as correctness synchronization; the small sleep is workload simulation. The failure test checks the expected exception category, not a nondeterministic order of failures. Context-managed cleanup is exercised; the test cannot certify every descriptor, native thread or OS resource.

```python
import multiprocessing as mp
import threading
import unittest

from compare_models import Job, check, make_jobs, run


class ModelTests(unittest.TestCase):
    def test_equivalence(self):
        for kind in ("wait", "cpu", "tiny", "mixed"):
            jobs = make_jobs(kind, count=4)
            for mode in ("sequential", "threads", "processes", "async"):
                for workers in ((1,) if mode == "sequential" else (1, 2, 4)):
                    with self.subTest(kind=kind, mode=mode, workers=workers):
                        check(jobs, run(mode, jobs, workers))

    def test_empty_and_zero(self):
        for mode in ("sequential", "threads", "processes", "async"):
            with self.subTest(mode=mode):
                self.assertEqual(run(mode, []), [])
                check([Job(0, 0, 0)], run(mode, [Job(0, 0, 0)]))

    def test_invalid_configuration(self):
        for mode, jobs, workers in (("bad", [], 1), ("threads", [], 0),
                                    ("threads", [], True), ("sequential", [], 2),
                                    ("async", [Job(i, 0, 0) for i in range(9)], 2)):
            with self.subTest(mode=mode, workers=workers):
                with self.assertRaises(ValueError):
                    run(mode, jobs, workers)
        with self.assertRaises(ValueError):
            make_jobs("cpu", 9)

    def test_failure_and_owned_cleanup(self):
        original_children = {child.pid for child in mp.active_children()}
        bad_jobs = [Job(0, 5, 0.02), Job(1, -1, 0)]
        for mode in ("sequential", "threads", "processes", "async"):
            with self.subTest(mode=mode):
                if mode == "async":
                    with self.assertRaises(ExceptionGroup) as caught:
                        run(mode, bad_jobs, 2)
                    self.assertTrue(all(isinstance(e, ValueError)
                                        for e in caught.exception.exceptions))
                else:
                    with self.assertRaises(ValueError):
                        run(mode, bad_jobs, 1 if mode == "sequential" else 2)
                self.assertFalse(any(t.name.startswith("lesson02")
                                     for t in threading.enumerate()))
                self.assertEqual({c.pid for c in mp.active_children()}, original_children)
                check([Job(0, 5, 0)], run(mode, [Job(0, 5, 0)]))

    def test_oracle_rejects_wrong_result(self):
        with self.assertRaises(AssertionError):
            check([Job(0, 5, 0)], [])
        with self.assertRaises(AssertionError):
            check([Job(0, 5, 0)], run("sequential", [Job(0, 6, 0)]))


if __name__ == "__main__":
    unittest.main(verbosity=2)
```

```bash
python -m unittest -v
```

Expected: five test methods pass (with multiple subtests). In a disposable Linux terminal, `timeout 60s python -m unittest -v` limits the whole test process; follow the same supervision and cleanup policy as the benchmark. A test failure is evidence to investigate, not an instruction to remove assertions. A timeout or unexpected exception invalidates the affected result. Verify that you can explain why the async error is an `ExceptionGroup` rather than the same outward `ValueError`; detailed grouped-error semantics belong to File 10.

### 9.4 Troubleshooting and interpretation

| Symptom | Likely hypothesis, not diagnosis | Next action |
|---|---|---|
| Process pool fails when launched in notebook | Child cannot import main/worker | Save the exact scripts, check main guard and run in terminal. |
| Pickling error | Local function or incompatible input | Keep top-level importable workers and simple trusted immutable data; see File 04. |
| Processes much slower than sequential | Startup, IPC, CPU quota or small tasks | Compare lifecycle-inclusive and reused-pool experiment; examine CPU limits. |
| Async CPU case runs slowly or blocks other tasks | Inline compute occupies loop thread | Avoid this design for services; consider CPU executor after measurement. |
| CPU measurements seem inconsistent | Parent excludes child CPU; async CPU segment differs | Check scope/units; don't add overlapping parent and job CPU metrics. |
| Four workers slower than two | Contention, startup, memory, quota, uneven scheduling | Repeat, inspect environment, reduce workers; no universal optimum. |
| Different completion order | Scheduler variability | Validate IDs and documented collection order, not print order. |
| Test or lab stalls | Environment or unexpected runtime/worker issue | Stop within lab budget; inspect errors, ensure owned processes/threads end; rerun only after correction. |

**Acceptance:** all configured workload comparisons return equivalent values; negative tests catch invalid limits and worker failure; raw samples recorded with environment; no observed owned worker remains after checked failure; explain why waiting overlap, PID counts and timing alone do not establish CPU parallelism. Provide code, test log, measurement log and interpretation. If any requirement fails, mark it pending and investigate.

## 10. Guided lab B — Cold lifecycle versus reused worker pool

**Difficulty:** intermediate/advanced. **Purpose:** isolate the effect of pool lifecycle on a CPU workload; do not confuse startup-inclusive performance with steady-state batch performance. Use the same eight `cpu` jobs and arithmetic oracle. Limit to four thread and four process workers (both pools coexist but only one mode receives jobs at a time); no external requests. If the machine cannot support this safely, reduce the comparison to two workers in both pools and document the change. Each mode warms up once, then measures three rounds with rotated order. Save as `steady_state.py` next to `compare_models.py`.

```python
"""Optional follow-up: separate pool lifecycle from per-batch duration."""
from concurrent.futures import ThreadPoolExecutor, ProcessPoolExecutor
import multiprocessing as mp
import statistics
import time

from compare_models import check, make_jobs, sync_job


def main():
    jobs = make_jobs("cpu")
    with ThreadPoolExecutor(max_workers=4) as threads, \
         ProcessPoolExecutor(max_workers=4, mp_context=mp.get_context("spawn")) as processes:
        def sequential():
            return [sync_job(job) for job in jobs]

        def threaded():
            return list(threads.map(sync_job, jobs))

        def processed():
            return list(processes.map(sync_job, jobs, chunksize=1))

        modes = [("sequential", sequential), ("threads", threaded),
                 ("processes", processed)]
        for _, fn in modes:
            check(jobs, fn())  # One full untimed warm-up per mode.
        samples = {name: [] for name, _ in modes}
        for i in range(3):
            for name, fn in modes[i:] + modes[:i]:
                start = time.perf_counter()
                results = fn()
                elapsed = time.perf_counter() - start
                check(jobs, results)
                samples[name].append(elapsed)
        baseline = statistics.median(samples["sequential"])
        for name, rows in samples.items():
            median = statistics.median(rows)
            print(name, "wall_ms=", [round(x * 1000, 3) for x in rows],
                  f"median_ms={median*1000:.3f}", f"ratio={baseline/median:.3f}")


if __name__ == "__main__":
    main()
```

Run `python steady_state.py` under the same 60-second supervision rule. The measured region excludes pool startup and final shutdown and includes job submission, execution and result retrieval. One warm-up does not guarantee every worker has been fully exercised; subsequent variation may reflect lazy worker activation, caches or contention. This is a bounded educational reused-pool comparison, not an infinite service benchmark. Compare only equivalent boundaries: compare warm sequential with warm threads/processes, then separately contrast warm and lifecycle-inclusive conclusions. Do not subtract medians to claim an exact startup cost.

**Questions:** What changed in the measurement boundary? Why might a CPU pool improve now while the first experiment did not? What if your results are inconclusive? Could one CPU quota or large data transfers reverse the conclusion?

**Acceptance:** preserve all outputs and correctness checks, keep finite worker counts, record every sample, compare like with like, explain limitations and clean exit. A process pool winning is not an acceptance requirement. An optional next step is to change one workload size within the n cap and repeat, holding input count, seed and measurement boundary fixed. No need to increase worker count without evidence.

## 11. Production-oriented engineering judgment

### 11.1 Dependencies and mixed pipelines

Suppose document A requires download → parse → validate → write. Those four steps are ordered within A, but document B may download while A parses, assuming no cross-document ordering constraint. The critical path is the longest chain of required sequential dependencies. It is a lower bound on completion time, independent of how many workers you add. If records must be emitted in arrival order, concurrency can still happen internally, but the output policy must preserve the contract and bound reorder buffering.

A candidate architecture for a measured mixed workload:

```text
Admission cap → async/thread-based fetch → bounded intermediate buffer
                        ↓                        ↓
                 timeout/failure policy     CPU process workers
                                                 ↓
                                      bounded result handling → sink
```

Only split stages if evidence shows the complexity is worthwhile. Specify what happens if a consumer fails while a producer is waiting, who owns each connection/task/worker and how admitted work is accounted for. Backpressure slows or rejects intake when capacity is reached. A bounded worker count is not a bounded queue, a connection limit or a rate limit. If a service allows 20 requests per second, four workers with 20 ms service times could theoretically generate up to about 200 completions per second absent other limits; a concurrency cap alone does not enforce 20 requests/s. Rate limits, idempotency, timeouts and controlled retry budgets must be separate policies, owned by later lessons.

### 11.2 Correctness, safety and maintainability

- Prefer immutable inputs and owner-managed results; explicitly synchronize shared mutable invariants if needed (File 05).
- Keep external side effects safe: avoid retrying a write merely because a timeout happened. A client timeout does not prove a remote side effect did not occur. Real clients need authorized destinations, timeouts and limits (File 13).
- A Future exception or timeout does not mean all work stopped. Ordinary threads cannot generally be safely killed externally, and cancellation is cooperative for async tasks. Do not promise immediate cleanup. Use bounded work, observe errors and design graceful shutdown (File 15).
- Estimate memory and CPU budgets before scaling. Do not use process pools for arbitrary untrusted callables/pickled data; avoid unbounded task submission, credential-bearing logs and profiling unrelated processes. Use synthetic local workloads in this lesson.
- Choose simplicity where performance objectives are met. Additional scheduling, failure handling, monitoring and testing impose engineering and operational cost. A production decision requires representative data and explicit SLOs, not just a toy benchmark.

### 11.3 Industry examples (illustrative architecture, not company-specific claims)

| Domain | Workload | Plausible starting point and reversal condition |
|---|---|---|
| Software/backend | Read several independent small records from a blocking SDK | Thread pool with limited connections; async if native async client fits, sequential if one request or strict dependency. |
| Data engineering | Fetch files then parse large JSON records | Measure fetch and parse separately; coarse process batches only if parsing is CPU-heavy and transfer costs acceptable. |
| DevOps/SRE | Poll bounded set of authorized service endpoints | Async or bounded thread pool, enforce deadlines/rate limits; never equate fan-out with health of dependency. |
| ML/MLOps | CPU feature extraction or token preparation | Start sequential/vectorized library; measure native thread behavior, process overhead and data transfer before selecting. |
| GenAI | Retrieve independent search results or invoke model APIs | Async with bounded requests; external latency/token/provider limits dominate in many cases, not necessarily local CPU. |
| Agent engineering | Independent tools vs tool results that determine subsequent actions | Overlap only independent calls; respect dependencies and side-effect contracts; avoid racing mutating tools. |
| AI infrastructure | Preprocess requests, dispatch to inference service, stream results | Distinguish host CPU, network and accelerator; measure whole path. GPU scheduling and distributed coordination are outside this lesson. |

## 12. Independent exercises — no complete solutions

Complete these without looking at an AI-generated solution. Use the guided lab code only where expressly allowed. Shared safety requirements: local synthetic data only; CPython 3.13 standard library; at most eight admitted jobs per run, workers/async wave ≤4; n ≤600,000, per-job sleep ≤0.05 s; supervise each script for at most 60 s. Do not use real APIs or credentials. Check owned cleanup and preserve failure evidence. If an environment cannot run a model, mark it untested, not successful. Write separate scripts in the practice workspace; do not add curriculum-tree entries.

### Exercise 1 — Classify and draw (beginner)

For each of these scenarios identify local CPU demand, waiting, dependencies and possible bottleneck: (a) fetch eight independent metadata records using a synchronous client; (b) pure Python computation on eight small arrays; (c) read and decompress eight files; (d) send a request requiring the result of a previous request. Draw a sequential and a plausible concurrent timeline for two jobs. State assumptions and one observation that could disprove your classification. No code necessary. **Acceptance:** all four reasoned classifications, timelines, dependence on cache/library/input and a falsification observation for each. Hint: distinguish client waiting from server CPU; ask whether job B needs result A.

### Exercise 2 — Controlled granularity experiment (intermediate)

Implement a new CPU comparison with eight deterministic n values in each of two sets, one small and one larger, within lab caps. Use a reference calculation and one alternative model (thread or process). Define function inputs/outputs, keep values ordered and identical, benchmark workers 1, 2, 4 with three repeats, rotate order and record raw timing. Choose lifecycle-inclusive or reused pool and state why. Test empty inputs, zero n, invalid n, wrong result detection, and failure cleanup. Keep submitted items finite. **Acceptance:** exact results, all test outputs and raw samples; explain overhead vs computation and identify a condition that would reverse your recommendation. Hint 1: isolate a single calculation function; hint 2: compare the same n values across all models; hint 3: compare median and range, not fastest run. Do not implement the closed-form formula in only one competing runner.

### Exercise 3 — Mixed log ingestion ADR (intermediate/advanced)

Problem: eight synthetic log records must be read, parsed and written in input order. Simulate reads with bounded delays and use a small pure Python transform; represent parse failures using a clear error contract. Design a sequential reference and one alternative model. Draw stages, dependencies and worker ownership. Preserve output order, reject inputs beyond the finite budget, test malformed records and failure propagation. No real files required; if using files, use a temporary directory with context-managed handles and bounded record sizes. Define a hypothetical memory budget (e.g. 32 MiB incremental application data), list what it includes, and estimate item/result/worker costs; explicitly distinguish the estimate from measured process memory. Do not claim this budget is met without measurement. Record batch duration, jobs/s, CPU scope, test results and whether the alternative satisfies your stated objective. **Acceptance:** equivalent valid outputs, explicit failure policy, bounded admission, cleanup evidence, a model choice with measured evidence and a documented reversal condition. Hint: input order at the sink is different from worker completion order; simple finite collection is acceptable only under the cap.

### Exercise 4 — No-AI modification and negative test (advanced foundations)

Independently modify the guided lab to use a different deterministic input distribution within the caps. Keep the original correctness oracle or replace it with an independently justified equivalent oracle. Add a test that catches duplicated IDs, and a test that rejects an out-of-range delay. Run old and new tests. Deliberately introduce one wrong value in a temporary copy, confirm the negative test fails, restore the code and retest. Do not alter the acceptance requirements, omit failed measurements or remove test cases. **Acceptance:** small before/after diff, original and new logs, explanation of the execution and failure path, and a one-page defense of what your measurements do and do not establish.

## 13. Knowledge assessment and mastery gate

Answer without notes or AI first; do not use tool names as a substitute for reasoning.

1. Why can two blocking network waits overlap on a single CPU core?
2. Why can CPU-bound pure Python threads fail to scale on conventional CPython? Name two conditions that could change this conclusion.
3. What makes a process pool expensive even when the compute is perfectly divisible?
4. Why does using `async def` not guarantee nonblocking execution? What happens when the task executes a long CPU loop?
5. Four independent jobs each need 100 ms CPU time; assume two effective cores, 60 ms critical-path overhead and no dependencies. Compute sequential duration, modeled parallel duration, speedup and efficiency.
6. A fixed CPU workload has a 30% serial fraction. Compute its ideal speedup at four cores and its upper limit. State assumptions.
7. A batch of eight results finishes in 80 ms. Calculate throughput. Why is this not evidence of individual job p95 latency?
8. Parent wall time is 2 s, parent CPU time 0.1 s in a process-pool program. Can you conclude the entire workload is I/O-bound? Which additional observations would help?
9. Why are four pool workers not a guarantee of four effective CPU cores or a fixed memory footprint?
10. What does `map` input-order result retrieval tell you about completion order? What happens when one job raises?
11. Explain the difference between a concurrency limit, queue capacity and rate limit.
12. What experiment would determine whether process startup is responsible for a slow CPU batch? State the timing boundary and correctness checks.

**Required evidence before progressing:**

- An original timeline and classification of at least three workloads without relying on API names.
- Executed lab A, all test methods/subtests successful or explicitly remediated, raw samples and interpretation. Lab B is a guided follow-up; if unavailable, record why and explain lifecycle differences without inventing results.
- Independent exercise 2 and ADR from exercise 3, with constraints, measurable objective, data/result contract, negative tests and evidence. Exercise 4 completed without AI assistance.
- All assessment questions answered with units, assumptions and explanations; correct errors and repeat assessment on changed examples.
- Explain why chosen model is the simplest adequate one, what evidence would reverse the decision, and which operational risks remain untested.

Use this ADR/evidence template for your own work (not a substitute for the curriculum's approved shared template):

| Field | Your record |
|---|---|
| Workload, input count/size/seed and expected outputs | |
| Correctness and failure contract; dependency graph | |
| Objective (batch/latency/throughput) and resource budget | |
| Python version/build/GIL state, OS, CPU affinity/quota, memory, commands | |
| Baseline and candidate configurations; measurement boundary, warm-up, repeats | |
| Raw samples, median/range, elapsed/CPU scope, throughput, ratio | |
| Tests and cleanup evidence; failures and corrections | |
| Decision, alternatives rejected and reversal criteria | |
| Known limitations, untested platforms and real-service risks | |
| Independent modification and defense | |

A successful toy benchmark is not mastery, nor is it production certification. If you cannot explain a result or failure, revisit the relevant section and rerun a controlled experiment.

## 14. Curriculum handoff

You have learned to choose a model from a workload hypothesis, then verify the choice with correctness and measurements. The next scheduled lesson is [14 — GIL, Free-Threaded Python and Version-Dependent Behaviour](14-gil-free-threaded-python-and-version-dependent-behaviour.md), which will refine the interpreter/build assumptions. File 03 then develops thread/executor mechanics; File 04 and 16 process pools and start methods; File 05–06 synchronization and bounded queues; File 07–13 and 15 async scheduling, lifecycle and safety. Module 21 owns rigorous profiling, repeated benchmark design, memory measurement and optimization. Do not prematurely turn this comparison into a distributed or GPU execution architecture.
