# Profiling and Measuring Before Optimizing

**Discipline:** 02-Python Programming & DSA  
**Stage:** 01-Programming & Computational Thinking  
**Category:** C05-Software Quality, Security and Production Engineering  
**Module:** 18-Production-Habits-for-Python-Programs  
**Subcategory:** SC04-Performance-Dependencies-and-Release-Operations  
**Lesson:** 18.06 — scheduled file 10/18; category position 44/69 in the supplied schedule.  
**Baseline:** Python 3.13; standard library; pytest for verification.  
**Level:** Foundation to intermediate, with production-oriented engineering reasoning.

## 1. Purpose and outcomes

Imagine a local data import program that produces correct results but becomes noticeably slower as daily input grows. A teammate proposes rewriting it using threads. Another proposes caching all intermediate results. A third suggests a faster interpreter. Which solution should you choose? Until you know what consumes the time, none of those proposals is an engineering conclusion. A slow program may spend most of its time waiting for a storage operation, repeating a search, serializing output, retrying requests or using a needlessly expensive algorithm. Optimizing the wrong activity may increase complexity without improving what users experience.

The objective of this lesson is to make a justified performance decision, not to produce the highest possible benchmark score. You will learn to measure a workload, identify an expensive path, formulate a hypothesis, implement a small change, test its behavior and compare equivalent workloads. You will use a bounded synthetic deduplication problem, not a real production database or external AI API. Your evidence must be reproducible and your conclusion must include workloads where the change does not help.

After studying and completing the practical work, you should be able to:

- Explain elapsed duration, CPU time, latency, throughput, memory overhead and bottlenecks with their units and measurement boundaries.
- Choose between ordinary timing, benchmarking and deterministic function profiling; explain why the results are not interchangeable.
- Use `time.perf_counter()`, `time.process_time()`, `timeit.Timer` and `cProfile` with `pstats` to investigate a local workload.
- Design representative synthetic fixtures, a warm-up policy, repeated measurements, independent correctness checks and a comparison protocol.
- Interpret `ncalls`, `tottime`, `cumtime`, and `percall`, including their limitations.
- Calculate medians, ranges, throughput, speedup and percentage reduction; distinguish illustrative calculations from observed results.
- Compare algorithmic and memory costs without claiming that a complexity estimate is a measured runtime or memory result.
- Make and defend an adopt, reject, or defer decision; retain unfavorable results and residual risk.

This is the introductory production-performance lesson. Module 21 owns advanced profiling, allocation tracing, CPU/native analysis and detailed runtime optimization. The release and dependency lessons will use your measured baseline as evidence; neither this lesson nor one passing benchmark certifies a system for enterprise deployment.

## 2. Prerequisites and study procedure

Required curriculum foundations: M04 functions and contracts; M05 collection selection and Big O; M06 exceptions; M07 CLI and standard streams; M08 environments and dependency management; M09 meaningful regression tests; M14 monotonic clocks and time utilities; M16 boundaries between pure computations and side effects. Reuse M17 bounded input and least privilege. Within M18, File 10 established duration metrics, File 04 established that duplicate effects are different from duplicate values, File 09 established monotonic deadlines and File 11 established bounded work and recovery. In this lesson deduplication is a pure computation, not a persistent idempotency protocol. The actual earlier lessons need to be studied and their mastery gates passed independently.

Readiness diagnostic (attempt without AI): explain why `set([2, 1, 2])` is not an ordered first-occurrence contract; calculate 500 items / 0.25 s; explain why `time.time()` can give misleading elapsed durations after a clock correction; write a test for `[3, 1, 3, 0] -> [3, 1, 0]`; name a reason two runs of the same function differ. Expected reasoning: order must be explicitly preserved; 2,000 items/s; wall/calendar adjustments are not elapsed time; equality must include ordering and values; scheduling, caches or other process activity can vary. Revisit the indicated modules if you cannot justify these answers.

Study cycle: predict -> run a small example -> establish a baseline -> profile -> state a hypothesis -> test one candidate -> compare -> document -> implement an independent variation. Work in a private disposable directory. Use Python 3.13 and a reviewed virtual environment from M08 with pytest already installed. The main examples need no third-party runtime dependencies, network or credentials. Verify `python --version`, `python -m pytest --version` and `python -m pip --version`. On Windows use the activated environment's `python` in PowerShell; on POSIX use your activated shell. Do not perform load tests on shared or production systems. Close the lab when not in use; no background workers are needed.

## 3. Performance from first principles

### 3.1 Vocabulary and operational questions

| Term | Definition and unit | Question it answers |
|---|---|---|
| Workload | Input distribution, size, operations and environment | What are we measuring? |
| Baseline | Recorded reference implementation and measurement protocol | Compared to what? |
| Latency | Elapsed duration of one defined operation, seconds or milliseconds | How long did a request or batch take? |
| Throughput | Completed work divided by elapsed time, e.g. records/s | How much work was completed per second? |
| CPU time | Processor time accounted to a process (user + system), seconds | How much CPU execution was accounted? |
| Memory footprint | Memory attributed to a selected scope, usually bytes | What resource cost accompanies the work? |
| Bottleneck | Limiting resource or path under a particular workload | What constrains the chosen objective? |
| Optimization objective | A target metric plus constraints | Which improvement is useful, and what must not regress? |
| Benchmark | Controlled, repeated measurement for comparison | How do alternatives compare under specified conditions? |
| Profile | Attribution of activity to functions or other execution units | Where should I investigate next? |

Latency and throughput are not synonyms. A single job with 100 records and a latency of 0.5 s has an average throughput of 200 input records/s across that interval. Ten concurrent jobs may achieve greater aggregate throughput while each suffers larger latency from contention. A queue can improve device utilization while increasing wait time. Specify whether the latency starts at admission, after dequeue, or at execution, and whether throughput counts attempted, completed, or successful items. Here a successful deduplication function consumes all input records; the output cardinality is recorded separately. Calling the input rate the rate of unique business effects would be wrong.

### 3.2 Define success before optimization

A useful requirement might be: “For 4,000 synthetic records, reduce median transformation latency by at least 20% on the expected workload; preserve first-occurrence order and exact values, do not modify inputs, and do not introduce unacceptable memory growth.” The 20% threshold is an example decision policy, not an observed result or industry standard. If the production workload is a mix of small and repeated batches, the workload mix and each critical subgroup must be specified. An improvement on all-unique inputs alone is not enough.

Start by deciding whether the problem is real. Observe representative durations from the instrumentation introduced in File 10, include failure and timeout counts, and confirm that users actually experience unacceptable behavior. A timeout can hide slow work; counting only fast successful requests misrepresents the service. Avoid reducing validation, logging necessary for incident response, or transaction safety merely to improve a benchmark. Keep the behavior contract separate from the performance goal; a candidate producing incorrect results is rejected regardless of speed.

### 3.3 CPU, waiting and memory

A process executes instructions, requests kernel services and waits. When descheduled, it may be runnable but not receiving CPU, or waiting for an event. For a single-threaded lab, high CPU time relative to elapsed duration suggests computation; low CPU time relative to elapsed duration suggests waiting or scheduling interference. This is a clue, not proof of disk or network I/O. CPU time includes user and system time charged to the process; other processes and child CPU accounting are separate. Multiple executing threads can accumulate more CPU seconds than wall seconds. GPU device execution is not measured by the host's process CPU clock, and asynchronous GPU launch duration is not the completion latency. Detailed device profiling belongs to later AI infrastructure work.

Memory matters because allocations take time, data may exceed cache capacity, and a process can hit an OS/container memory limit. A faster solution that stores a lookup table may use more memory. Distinguish shallow Python object size (`sys.getsizeof()` on an object), allocated Python memory, and OS resident memory. None is automatically equal to the others: references, native buffers, shared pages and allocator retention complicate measurement. We will reason about auxiliary space, not claim to measure memory consumption in this lab. Advanced tooling and OS resource accounting belong to Module 21.

## 4. Measuring time correctly

### 4.1 Choose a clock and boundary

| API | Use | Limitations |
|---|---|---|
| `time.time()` | Calendar timestamp for event correlation | May move due to system-clock changes; avoid for elapsed measurement |
| `time.perf_counter()` | High-resolution elapsed timing in seconds | Only differences are meaningful; includes waiting; measurement itself costs time |
| `time.monotonic()` | Deadline and elapsed-time comparisons | No calendar epoch; use differences, not UTC timestamps |
| `time.process_time()` | CPU time of current process, seconds | Excludes sleep; aggregates CPU across process threads; not device or child CPU time |
| `time.perf_counter_ns()` | Integer nanosecond representation of elapsed-clock readings | Nanosecond units do not imply nanosecond accuracy |

On CPython 3.13 the performance counter and monotonic clock share a clock. Use a consistent clock for each interval; do not subtract a CPU reading from a performance-counter reading. `time.get_clock_info("perf_counter")` describes the clock, including nominal resolution; resolution is not a guarantee about noise or overhead. For a measurement interval, record before work and after work. If you include validation, logging, file reads or initialization, label the scope accurately. If you exclude those, do not call the result end-to-end latency.

```text
calendar time: for timestamping events, not duration subtraction
elapsed clock: w0 ----------------------------------------- w1
                  CPU clock c0 ---------------------- c1
                              operation returns
elapsed = w1 - w0; CPU = c1 - c0
```

The two nested clock intervals in this lab intentionally differ by the CPU clock reads and small orchestration overhead. Do not treat their difference as an exact I/O duration. For a very small operation, clock overhead may dominate. Use a batched microbenchmark for smaller operations and retain the entire measurement vector.

### 4.2 Worked calculations (illustrative, not a measured result)

A batch of 800 records starts at a monotonic reading of 12.2 s and finishes at 12.6 s. The elapsed duration is 0.4 s (400 ms). The input throughput is 800 / 0.4 = 2,000 records/s. If the process CPU delta is 0.1 s, the ratio is 0.1 / 0.4 = 25%; for this single-threaded example investigate waiting or scheduling, but do not conclude that 300 ms is disk I/O. A concurrent workload may have a CPU/wall ratio above 100%.

Suppose baseline repeats in milliseconds are 10, 12, 11, 20, 9; sorted: 9, 10, 11, 12, 20. Median = 11 ms; minimum 9; maximum 20; range 11; mean = 62/5 = 12.4 ms. Candidate: 6, 7, 6, 8, 7; median 7 ms. Speedup = baseline median / candidate median = 11/7 = 1.5714x. Percentage elapsed reduction = (11-7)/11 * 100 = 36.36%. Throughput increase for the same completed workload = (11/7 - 1)*100 = 57.14%, not 36.36%. If candidate median is 15 ms instead, speedup is 0.733x and reduction is -36.36% (slower). For four observations 1, 3, 5, 9 ms the median is (3+5)/2 = 4 ms. Never divide by a zero duration: increase the timing interval or flag an invalid measurement.

Amdahl-style reasoning: suppose a whole job spends 80 ms in storage and 20 ms in a transformation. Making that transformation twice as fast reduces total to 90 ms, only 1.111x overall speedup. Even eliminating the transformation entirely leaves 80 ms: maximum speedup 100/80 = 1.25x under the stated additive model. This is why measuring only the fastest changing function can mislead a product team. In real concurrent systems times can overlap, so additive reasoning requires a justified boundary.

### 4.3 Guided demonstration — clocks and microbenchmarks

Create `clock_demo.py` in the disposable lab. Predict that the compute example returns 49,995,000 and the waiting example returns `None`. Predict which interval includes the 20 ms requested sleep. Sleep can overshoot; CPU readings and exact durations are not expected constants. Run only the bounded built-in workloads below.


```python
import time
import timeit


def timed(operation):
    w0 = time.perf_counter()
    c0 = time.process_time()
    result = operation()
    cpu = time.process_time() - c0
    wall = time.perf_counter() - w0
    return result, wall, cpu


def main():
    for label, operation in (("compute", lambda: sum(range(10000))),
                             ("wait", lambda: time.sleep(0.02))):
        result, wall, cpu = timed(operation)
        print(f"{label}: result={result} wall_s={wall:.9f} cpu_s={cpu:.9f}")
    values = list(range(100))
    lookup = set(values)
    for label, operation in (("list", lambda: 99 in values),
                             ("set", lambda: 99 in lookup)):
        timer = timeit.Timer(operation)
        totals = timer.repeat(repeat=5, number=1000)
        print(f"{label} per_call_s:", [total / 1000 for total in totals])


if __name__ == "__main__":
    main()
```

Run `python clock_demo.py`. Inspect the two `wall_s` and `cpu_s` pairs. Why does the compute case have a much smaller difference? Why is the CPU delta not exactly zero during sleep? The function-call overhead, OS work and scheduling account for variation. The two membership timings exclude construction of the list and set; they are appropriate only for an already-built lookup structure. The candidate batch later includes construction of the set, which is important for a fair comparison.

`timeit.Timer(operation)` receives a zero-argument callable (here a closure). `repeat(repeat=5, number=1000)` returns five total durations of 1,000 calls each; divide each duration by 1,000 before comparing per-call cost. `timeit` normally disables cyclic garbage collection during the timed interval, restoring it afterward if it was originally enabled. This improves comparability for snippets but may omit production GC cost. If cyclic GC is important, enable it deliberately through setup and document the policy. Reference counting in CPython is not disabled by turning off cyclic GC. A callable adds call overhead; compare like with like. A microbenchmark's minimum is useful as a low-noise achievable observation, not a guarantee, while the full vector exposes interference. Our larger batch comparison reports median and range to describe typical behavior and variation, not a statistically proven population estimate.

Equivalent CLI demonstration (run from the lab; shell quoting uses double quotes around the literal Python code; no user input is interpolated):

```bash
python -m timeit -n 1000 -r 5 -s "values=list(range(100))" "99 in values"
python -m timeit -n 1000 -r 5 -s "values=set(range(100))" "99 in values"
```

`-n` sets executions per repeat, `-r` sets repeat count, `-s` runs setup outside the timed statement; `-p` selects process time, `-u` sets display units and `-v` prints additional detail. With no explicit loop count the CLI can select a count automatically; for this lab specify a bounded count. Do not feed untrusted strings to `timeit` because they are executed as code. Use a known callable for application measurements. Compare the outputs only within the same invocation conditions; construction is excluded in both commands, not in the batch benchmark.

Guided exercise G1: change the requested sleep to 0.01 seconds and the computation to `sum(range(1000))`; run and record a fresh result. Explain why exact timing cannot be an automated expected output. If the timer gives zero or a negative sample, investigate clock or scope and increase the measured batch. Revert the change before the next exercise. Acceptance: correct predicted results (499,500 and `None`), correct scope labels, actual measurements preserved, no claims of exact sleep or universal speedup. Time and memory are bounded by these fixed inputs. Keep only sanitized output in your notes and delete the disposable scripts when finished.

## 5. Benchmark methodology and reproducibility

### 5.1 Design an experiment

```text
Operational symptom -> objective and correctness constraints
      -> representative workload + independent oracle
      -> baseline unprofiled timings -> profile an equivalent workload
      -> hypothesis -> candidate implementation -> correctness tests
      -> comparable unprofiled timing rounds -> evaluate all workloads
      -> decision, limitations and reproducible evidence
```

Choose sizes and distributions that resemble the intended use. Here we deliberately include 200 unique records (small input), 4,000 unique records (largest routine fixture), 4,000 cycling through 128 distinct values (mixed) and 4,000 identical records (repeated). These are teaching fixtures, not sampled production data. Fixture generation and expected-result preparation happen outside timing. Both implementations receive the same immutable tuple and must return a fresh list. Their allocation, computation and output-list construction happen inside timing; post-run comparison, printing, process startup and profile generation do not. Use the same Python executable, machine, GC policy, input and iteration count. Keep other CPU-heavy work closed where practical; do not alter system configuration or disable safety controls.

Cold starts include first imports, process initialization, filesystem/cache effects and potentially initial specialization. Warm runs represent a process that has already done related work. One untimed warm-up per implementation is the fixed teaching policy, not proof that all caches stabilize. Alternate execution order (A B then B A) to reduce simple order bias; it does not eliminate drift or caching. Repeat at least twice in this lab and use seven rounds for evidence; collect every duration rather than choosing the fastest candidate and slowest baseline. Repeat across fresh processes and time windows if the decision matters. Record raw observations, workload generator and code version/hash, environment, GC, warm-ups, order and clock. CPU frequency, virtualization, scheduling, memory pressure and background services can make runs vary. Do not compare a run under a debugger or profiler against a normal run.

### 5.2 Analyze noise without overclaiming

For a typical batch, median is the middle observation (or average of two middle observations). Minimum, maximum and the full vector reveal spread; none gives a confidence interval. With seven rounds, a high percentile is not a stable tail estimate. If baseline and candidate ranges overlap substantially, or improvements are smaller than common noise, report that the evidence is inconclusive, increase repetitions within a controlled resource budget, and investigate sources of variation. Even non-overlapping ranges do not prove a population effect. A favorable result on one machine does not establish another environment's behavior.

Measure both before and after under the same policy. If you change Python version, input distribution, algorithm, instrumentation and GC all at once, you cannot attribute the result. Retain slower and failed runs, mark any excluded measurements and the exclusion reason, and rerun an invalid comparison rather than silently discard data. A correctness failure invalidates the performance claim. Benchmark data are observations, not a unit-test oracle for absolute time. A deliberate performance gate should use a separately justified stable environment, budget and noise policy, not `assert elapsed < 0.01` on an arbitrary shared CI runner.

## 6. Profiling — find the expensive execution path

### 6.1 Mechanism and interpretation

`cProfile` is a standard-library deterministic profiler: it instruments execution events at function-call/return boundaries and collects call counts and durations. It is useful to locate expensive functions, repeated calls and paths through the program. It changes execution overhead and can distort comparisons between Python and native code. It is not a line profiler, memory profiler, or native stack sampler. Native operations such as list membership may be included in the calling function's own time without an explicit row for each membership comparison. A high cumulative time in a wrapper is not necessarily a problem in the wrapper itself.

The `pstats.Stats` report can sort by internal time (`time`), cumulative time (`cumulative`), or call count (`calls`). The table fields mean:

| Column | Interpretation |
|---|---|
| `ncalls` | Calls, sometimes total/primitive calls for recursion |
| `tottime` | Time charged directly to the function, excluding tracked child calls |
| first `percall` | `tottime / total calls` |
| `cumtime` | Time for the function including tracked callees |
| second `percall` | `cumtime / primitive calls` |
| filename:line(function) | Location or identity of the profiled function |

Illustrative profile trace: a wrapper calls `parse()` twice at 3 ms each and `write()` once at 10 ms; it spends 2 ms in its own work. In this simplified nonrecursive model wrapper cumulative time is 18 ms, internal time is 2 ms. `parse` call count is 2, internal time 6 ms and internal per-call time 3 ms (assuming no child calls). Summing the wrapper's cumulative time and the children's cumulative time double-counts 16 ms. Investigate why `write()` is expensive rather than rewriting the wrapper because it has the largest cumulative time. Rounded small values can display `0.000` even when work is nonzero.

Use the CLI to profile a complete known script, with startup and demonstration output included:

```bash
python -m cProfile -s cumulative clock_demo.py
```

For a targeted workload, `profiler = cProfile.Profile()` followed by `profiler.runcall(operation, records)` profiles only the call, while `pstats.Stats(profiler).strip_dirs().sort_stats("cumulative").print_stats(15)` produces a concise text report. `strip_dirs` removes directory prefixes and may merge identically identified rows; it is not a complete privacy sanitizer. Only profile owned code and synthetic inputs. Never load someone else's untrusted saved profile: profile serialization is not a safe interchange format. We keep plain text for this lesson. Profile timings guide a hypothesis; use a separate unprofiled run for speed measurements.

### 6.2 The algorithmic hypothesis

The batch must keep only the first occurrence of each record ID, retaining original order. For `(2, 1, 2, 0, 1)` the expected result is `[2, 1, 0]`. The baseline loops through the tuple and asks whether each record appears in a growing list. The candidate uses a set for membership but separately appends the first occurrence to a list. Returning `list(set(records))` is not a substitute: set iteration order is not a promised first-occurrence order. Both implementations accept trusted tuples of bounded ordinary integer IDs; external input would require validation at its own boundary. The comparison harness generates valid fixtures and explicitly checks result type and values.

Let n be input count and k distinct values. The baseline does at most O(nk) membership comparisons, worst case O(n²) with n distinct IDs. On the unique fixture it may compare 0+1+...+(n-1) items; for n=4,000 this is 4,000*3,999/2 = 7,998,000 comparisons in the simple linear-search model. On repeated identical values the result list stays length one; work is O(n). The candidate's hash membership and insertion are expected amortized O(1) for this bounded integer workload, so expected total O(n); hash collisions or unusual objects can worsen behavior and the general worst case is not constant per lookup. Both produce O(k) output, but the candidate also retains O(k) set storage. The fixture and oracle use O(n+k) storage and are not part of timed transformation. The harness stores O(repeats) samples. These are structural cost estimates, not memory measurements; cache behavior, object representation and constants determine real timing. Reusing a set across independent batches would change semantics, so build a fresh one in every call.

The hypothesis is that a large, high-cardinality input benefits from avoiding repeated linear search, but a low-cardinality workload may be too cheap to justify hash-table overhead. The experiment must test both cases. Avoid introducing threads, caching, asynchronous processing or a new dependency before measuring this simple alternative.

## 7. Guided coding lab — benchmark a bounded first-occurrence transform

### 7.1 Contract, setup and limits

Create the following temporary learner workspace (not new curriculum tree entries):

```text
private-performance-lab/
    clock_demo.py
    measure_jobs.py
    test_measure_jobs.py
```

Use the isolated Python environment described in Section 2. Only copy the scripts from this lesson. Input to CLI: `--size` integer 1..5,000, `--pattern` one of `unique`, `mixed`, `repeated`, `--repeats` integer 2..15; optional `--profile` baseline/candidate and `--sort` cumulative/time/calls. The default runs seven repeated comparisons on 4,000 unique values. No network, file access, external process or persistent business effect occurs inside the transform. `sample` accepts injected trusted clock callables for tests; do not accept arbitrary external code. The max counts cap the operation count, not the actual wall-clock deadline under an unresponsive host; keep to the specified sizes. If the process runs unexpectedly long, interrupt your own lab with Ctrl+C and investigate before retrying. Do not run many processes in parallel or use real customer records. Use a fresh workspace for any redirected output; follow 18.05 if publishing a persistent report is required.

Functional contract: output list contains exactly the first appearance of each integer, in order, without modifying input; each call returns its own list. Each timed sample records finite positive wall seconds and finite nonnegative CPU seconds. Correctness check is outside timing but before recording a successful sample. Repeats are paired and order alternates. A comparison is valid only if every sample meets the result and clock contract. Output on successful comparison is one JSON document on stdout; profile mode instead emits text. Handled validation and measurement failures exit 2 with a fixed stderr diagnostic and no success JSON. Unexpected programming failures are not concealed; diagnose privately, no secrets in inputs. This narrow teaching CLI is not an arbitrary data-ingestion service. Profile and benchmark modes are mutually separate; the repeat option is validated in both modes but is used only by comparison.

The fixture expected output is derived independently from the generator definition: unique -> all IDs, mixed -> the first min(n, 128) IDs, repeated -> `[7]`. The small handwritten test cases below use independent expected values; merely comparing two algorithms could allow them to share a defect.

### 7.2 Complete implementation — `measure_jobs.py`


```python
"""Bounded, synthetic deduplication benchmark; Python 3.13."""
import argparse
import cProfile
import gc
import json
import math
import platform
import pstats
import statistics
import sys
import time
from collections.abc import Callable

MAX_RECORDS = 5000
MAX_REPEATS = 15
PATTERNS = ("unique", "mixed", "repeated")


class MeasurementError(RuntimeError):
    """An invalid clock sample or incorrect result invalidates the run."""


def fixture(n: int, pattern: str) -> tuple[tuple[int, ...], tuple[int, ...]]:
    if type(n) is not int or not 1 <= n <= MAX_RECORDS:
        raise ValueError("size must be an integer in 1..5000")
    if pattern == "unique":
        return tuple(range(n)), tuple(range(n))
    if pattern == "mixed":
        return tuple(i % 128 for i in range(n)), tuple(range(min(n, 128)))
    if pattern == "repeated":
        return (7,) * n, (7,)
    raise ValueError("unsupported fixture pattern")


def baseline(records: tuple[int, ...]) -> list[int]:
    result = []
    for record in records:
        if record not in result:
            result.append(record)
    return result


def candidate(records: tuple[int, ...]) -> list[int]:
    seen = set()
    result = []
    for record in records:
        if record not in seen:
            seen.add(record)
            result.append(record)
    return result


def checked(result: list[int], expected: tuple[int, ...]) -> None:
    if type(result) is not list or any(type(x) is not int for x in result):
        raise MeasurementError("result contract violated")
    if tuple(result) != expected:
        raise MeasurementError("result contract violated")


def sample(operation: Callable, records: tuple[int, ...], expected: tuple[int, ...],
           *, wall=time.perf_counter, cpu=time.process_time) -> dict:
    # CPU interval is nested inside wall interval; both include call overhead.
    w0 = wall()
    c0 = cpu()
    result = operation(records)
    c1 = cpu()
    w1 = wall()
    elapsed, cpu_elapsed = w1 - w0, c1 - c0
    checked(result, expected)  # intentionally outside timed interval
    if not (math.isfinite(elapsed) and elapsed > 0 and
            math.isfinite(cpu_elapsed) and cpu_elapsed >= 0):
        raise MeasurementError("invalid clock sample")
    return {"wall_s": elapsed, "cpu_s": cpu_elapsed}


def summarize(samples: list[dict], n: int) -> dict:
    walls = [s["wall_s"] for s in samples]
    cpus = [s["cpu_s"] for s in samples]
    typical = statistics.median(walls)
    return {"wall_median_s": typical, "wall_min_s": min(walls),
            "wall_max_s": max(walls), "cpu_median_s": statistics.median(cpus),
            "records_per_s_at_median": n / typical}


def compare(n: int, pattern: str, repeats: int = 7, *,
            operations=(baseline, candidate), wall=time.perf_counter,
            cpu=time.process_time) -> dict:
    if type(repeats) is not int or not 2 <= repeats <= MAX_REPEATS:
        raise ValueError("repeats must be an integer in 2..15")
    records, expected = fixture(n, pattern)
    names = ("baseline", "candidate")
    funcs = dict(zip(names, operations, strict=True))
    for name in names:  # one untimed warm-up per implementation
        checked(funcs[name](records), expected)
    rounds = []
    for index in range(repeats):
        order = names if index % 2 == 0 else names[::-1]
        pair = {"order": list(order)}
        for name in order:
            pair[name] = sample(funcs[name], records, expected, wall=wall, cpu=cpu)
        rounds.append(pair)
    summaries = {name: summarize([r[name] for r in rounds], n) for name in names}
    b = summaries["baseline"]["wall_median_s"]
    c = summaries["candidate"]["wall_median_s"]
    return {"size": n, "pattern": pattern, "distinct": len(expected),
            "repeats": repeats, "warmups_per_variant": 1, "rounds": rounds,
            "summary": summaries, "speedup_ratio": b / c,
            "wall_reduction_pct": (b - c) / b * 100,
            "environment": {"python": sys.version.split()[0],
                            "implementation": platform.python_implementation(),
                            "os": platform.system(), "machine": platform.machine(),
                            "gc_enabled": gc.isenabled(),
                            "wall_clock_resolution_s": time.get_clock_info("perf_counter").resolution,
                            "cpu_clock_resolution_s": time.get_clock_info("process_time").resolution}}


def profile_one(n: int, pattern: str, variant: str, sort: str = "cumulative") -> None:
    records, expected = fixture(n, pattern)
    operation = {"baseline": baseline, "candidate": candidate}[variant]
    checked(operation(records), expected)
    profiler = cProfile.Profile()
    result = profiler.runcall(operation, records)
    checked(result, expected)
    pstats.Stats(profiler).strip_dirs().sort_stats(sort).print_stats(15)


def main(argv=None) -> int:
    parser = argparse.ArgumentParser(description="Offline synthetic measurement lab")
    parser.add_argument("--size", type=int, default=4000)
    parser.add_argument("--pattern", choices=PATTERNS, default="unique")
    parser.add_argument("--repeats", type=int, default=7)
    parser.add_argument("--profile", choices=("baseline", "candidate"))
    parser.add_argument("--sort", choices=("cumulative", "time", "calls"), default="cumulative")
    args = parser.parse_args(argv)
    try:
        if not 2 <= args.repeats <= MAX_REPEATS:
            raise ValueError("invalid repeat count")
        if args.profile:
            profile_one(args.size, args.pattern, args.profile, args.sort)
        else:
            print(json.dumps(compare(args.size, args.pattern, args.repeats),
                             indent=2, allow_nan=False))
    except (ValueError, MeasurementError):
        print("measurement rejected: invalid configuration, sample or result", file=sys.stderr)
        return 2
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

### 7.3 Walkthrough

1. `fixture` rejects noninteger and out-of-range sizes before allocating tuples. `type(n) is int` excludes Boolean values, which are subclasses of `int`. The pattern determines data cardinality; no random state or external data is used.
2. `baseline` searches the list containing previously emitted values. `candidate` builds a new set and list each call, so lookup accelerates without losing the list's ordering. Trace `(2, 1, 2, 0, 1)`: seen `{2}`, `{1,2}`, unchanged, `{0,1,2}`, unchanged. Output evolves `[2]`, `[2,1]`, unchanged, `[2,1,0]`, unchanged. Set display order here is irrelevant; the list is the contract.
3. `checked` verifies exact list and integer types before comparing with the independent expected tuple. Equality alone would allow `True == 1` or `1.0 == 1`; explicit runtime validation works even under `python -O`.
4. `sample` reads the elapsed clock, then CPU clock, invokes the operation, and reads CPU and elapsed end points in reverse order. It retains only valid results, refuses zero/nonfinite elapsed durations, and permits a zero CPU delta on coarse clocks. It propagates unexpected failures; there is no hidden retry or artificial adjustment.
5. `compare` checks repeat bounds, creates the data and oracle once, runs one untimed correctness-checked warm-up for each variant, then alternates order. `zip(..., strict=True)` rejects an incorrect number of injected operations. `operations`, `wall` and `cpu` are trusted developer dependencies, not CLI-controlled inputs.
6. `summarize` consumes validated nonempty samples and computes the median, min and max, CPU median and input throughput at the wall median. It is an internal helper, not a public validator of arbitrary samples. `compare` computes the ratio and percentage using unrounded medians. Each pair and order is recorded in the JSON, plus metadata. This report includes CPU-clock overhead within elapsed timing; no attempt is made to subtract a noisy empty-loop measurement.
7. `profile_one` separately warms, profiles one call and checks its result. Sorting affects report display, not execution. It does not use profile times as benchmark input. `main` validates CLI options, returns explicit statuses and prints safe fixed diagnostics for expected errors. Shell redirection is optional and not a crash-safe publication strategy.

### 7.4 Execute the experiment in phases

First run tests from Section 8. Then run the unprofiled comparison commands. The script prints the complete raw measurement vector with a summary; the exact elapsed values will differ on your machine.

```bash
python measure_jobs.py --size 200 --pattern unique --repeats 7
python measure_jobs.py --size 4000 --pattern unique --repeats 7
python measure_jobs.py --size 4000 --pattern mixed --repeats 7
python measure_jobs.py --size 4000 --pattern repeated --repeats 7
python measure_jobs.py --size 4000 --pattern unique --profile baseline --sort cumulative
python measure_jobs.py --size 4000 --pattern unique --profile candidate --sort time
python measure_jobs.py --size 5001
```

Expected deterministic facts: sizes and distinct values match fixture rules (200, 4,000, 128, 1 respectively); each success has seven rounds; the final invalid command exits 2, produces a diagnostic, and no JSON. Bash `$?` and PowerShell `$LASTEXITCODE` can inspect the status immediately after the command. Check outputs and compare all four workload summaries. Do not expect any fixed timing or ratio. The sample report structure includes `size`, `pattern`, `distinct`, `repeats`, `warmups_per_variant`, `rounds`, `summary`, `speedup_ratio`, `wall_reduction_pct` and `environment`. Use the actual output rather than manufacturing a plausible JSON result.

Guided exercise G2: profile a small unique and a repeated fixture; compare call counts and own versus cumulative time. In the unique baseline the main function may account for most time; list membership may not appear as separate profile entries. In the candidate the set's `add` and list's `append` may be shown as calls. Call count alone is not cost: a variant with more instrumented calls can be faster in ordinary execution. Predict the effect of changing cardinality, then explain your observed timing. Keep all runs and the exact commands. If the clock produces an invalid sample, record the failure and rerun with a longer valid workload, not an altered test oracle.

## 8. Automated verification and correctness before speed

### 8.1 Design the test plan

| ID | Requirement and independent oracle | Failure detected |
|---|---|---|
| P01 | First-occurrence order and values for manually constructed tuples | Unordered set return, dropping zero, duplicates |
| P02 | Fixture size and distinct values from generator definition | Incorrect workload or oracle |
| P03 | Reject invalid size, repeat count and pattern | Unbounded or unintended allocation |
| P04 | Inject elapsed readings 10,14 and CPU 3,4; expect 4 s and 1 s | Clock confusion and wrong subtraction |
| P05 | Zero/negative/nonfinite elapsed or invalid CPU delta rejected | Misleading throughput or invalid JSON |
| P06 | Reject wrong result even if timed successfully; reject warm-up failure | False performance claim |
| P07 | Two known rounds, A=4s, B=2s; order AB then BA | Biased order and ratio arithmetic |
| P08 | CLI success/rejection under real process invocation, profile text separate | Broken wiring, status, optimized-mode validation |

Use pytest for normal, boundary, invalid and simulated failure cases. A fake clock is a test double with a predetermined sequence, not a real duration observation. `pytest.raises` should wrap only the intended failing operation. The subprocess checks exercise real Python commands with a fixed argument list and 10-second timeout; no shell interpretation is used. Do not mock the transformation in the functional tests. Tests assert deterministic behavior and result shape, not which variant wins. Timing regression tests need a separate performance experiment and explicit thresholds. A fixed timeout on a subprocess limits the test's waiting behavior, not every possible host failure.

### 8.2 Complete test file — `test_measure_jobs.py`


```python
import json
import subprocess
import sys
from pathlib import Path

import pytest

import measure_jobs as m


@pytest.mark.parametrize("records,expected", [
    ((), []), ((7,), [7]), ((2, 1, 2, 0, 1), [2, 1, 0]),
    ((0, 0, 0), [0]), ((-2, 3, -2), [-2, 3]), ((4, 3, 2, 1), [4, 3, 2, 1]),
])
@pytest.mark.parametrize("operation", [m.baseline, m.candidate])
def test_first_occurrence_contract(operation, records, expected):
    before = tuple(records)
    actual = operation(records)
    assert type(actual) is list
    assert actual == expected
    assert records == before
    assert operation(records) is not actual


@pytest.mark.parametrize("n,pattern,expected", [
    (1, "unique", (0,)), (3, "mixed", (0, 1, 2)),
    (129, "mixed", tuple(range(128))), (3, "repeated", (7,)),
    (5000, "unique", tuple(range(5000))),
])
def test_fixture_oracle(n, pattern, expected):
    records, oracle = m.fixture(n, pattern)
    assert len(records) == n
    assert oracle == expected
    assert m.baseline(records) == list(expected)
    assert m.candidate(records) == list(expected)


@pytest.mark.parametrize("n", [0, -1, 5001, True, 3.0, "3"])
def test_invalid_size(n):
    with pytest.raises(ValueError):
        m.fixture(n, "unique")


def test_unknown_pattern():
    with pytest.raises(ValueError):
        m.fixture(3, "unknown")


@pytest.mark.parametrize("repeats", [0, 1, 16, True, 2.5])
def test_invalid_repeats(repeats):
    with pytest.raises(ValueError):
        m.compare(3, "unique", repeats)


def clock(*values):
    return iter(values).__next__


def test_sample_deterministic_clocks():
    actual = m.sample(m.candidate, (2, 1, 2), (2, 1),
                      wall=clock(10, 14), cpu=clock(3, 4))
    assert actual == {"wall_s": 4, "cpu_s": 1}


@pytest.mark.parametrize("walls,cpus", [
    ((1, 1), (0, 0)), ((2, 1), (0, 1)), ((0, float("inf")), (0, 1)),
    ((0, 1), (2, 1)), ((0, 1), (0, float("nan"))),
])
def test_invalid_clock_sample(walls, cpus):
    with pytest.raises(m.MeasurementError, match="invalid clock"):
        m.sample(m.candidate, (1,), (1,), wall=clock(*walls), cpu=clock(*cpus))


def test_zero_cpu_sample_valid():
    assert m.sample(m.candidate, (1,), (1,), wall=clock(0, 1),
                    cpu=clock(1, 1))["cpu_s"] == 0


@pytest.mark.parametrize("bad", [[True], [1.0], (1,), [], [1, 1]])
def test_wrong_result_never_reported(bad):
    with pytest.raises(m.MeasurementError, match="result contract"):
        m.sample(lambda _: bad, (1,), (1,), wall=clock(0, 1), cpu=clock(0, 1))


def test_operation_error_propagates():
    def broken(_):
        raise RuntimeError("synthetic fault")
    with pytest.raises(RuntimeError, match="synthetic fault"):
        m.sample(broken, (1,), (1,))


def test_round_order_and_calculations():
    calls = []
    def b(records):
        calls.append("baseline")
        return list(records)
    def c(records):
        calls.append("candidate")
        return list(records)
    report = m.compare(3, "unique", 2, operations=(b, c),
                       wall=clock(0, 4, 10, 12, 20, 22, 30, 34),
                       cpu=clock(0, 1, 2, 3, 4, 5, 6, 7))
    assert calls == ["baseline", "candidate", "baseline", "candidate", "candidate", "baseline"]
    assert [r["order"] for r in report["rounds"]] == [["baseline", "candidate"], ["candidate", "baseline"]]
    assert report["summary"]["baseline"]["wall_median_s"] == 4
    assert report["summary"]["candidate"]["wall_median_s"] == 2
    assert report["summary"]["candidate"]["records_per_s_at_median"] == 1.5
    assert report["speedup_ratio"] == 2
    assert report["wall_reduction_pct"] == 50


def test_warmup_failure_stops_before_clock():
    def no_clock():
        pytest.fail("clock must not be read before successful warmup")
    with pytest.raises(m.MeasurementError):
        m.compare(3, "unique", 2, operations=(lambda _: [], m.candidate), wall=no_clock)


def test_timed_failure_after_warmup():
    calls = 0
    def flaky(records):
        nonlocal calls
        calls += 1
        return list(records) if calls == 1 else []
    with pytest.raises(m.MeasurementError):
        m.compare(3, "unique", 2, operations=(flaky, m.candidate),
                  wall=clock(0, 1), cpu=clock(0, 1))


def test_summary_odd_and_even():
    raw = [{"wall_s": 3, "cpu_s": 1}, {"wall_s": 1, "cpu_s": 0}, {"wall_s": 5, "cpu_s": 2}]
    assert m.summarize(raw, 6) == {"wall_median_s": 3, "wall_min_s": 1, "wall_max_s": 5,
                                  "cpu_median_s": 1, "records_per_s_at_median": 2}
    assert m.summarize(raw[:2], 6)["wall_median_s"] == 2


def run_cli(*args, optimized=False):
    script = Path(m.__file__).resolve()
    flags = ["-O"] if optimized else []
    return subprocess.run([sys.executable, *flags, str(script), *args],
                          capture_output=True, text=True, timeout=10, check=False)


@pytest.mark.parametrize("optimized", [False, True])
def test_cli_success(optimized):
    proc = run_cli("--size", "200", "--pattern", "mixed", "--repeats", "2", optimized=optimized)
    assert proc.returncode == 0 and proc.stderr == ""
    result = json.loads(proc.stdout)
    assert result["distinct"] == 128
    assert len(result["rounds"]) == 2
    assert all(r["baseline"]["wall_s"] > 0 for r in result["rounds"])
    assert result["environment"]["python"]


@pytest.mark.parametrize("args", [("--size", "5001"), ("--repeats", "16"), ("--pattern", "bad")])
def test_cli_rejection(args):
    proc = run_cli(*args)
    assert proc.returncode == 2 and proc.stdout == "" and proc.stderr


@pytest.mark.parametrize("variant", ["baseline", "candidate"])
def test_profile_separate_output(variant):
    proc = run_cli("--size", "200", "--profile", variant)
    assert proc.returncode == 0 and proc.stderr == ""
    assert "ncalls" in proc.stdout and "cumtime" in proc.stdout and variant in proc.stdout
```

### 8.3 Run and investigate

```bash
python -m pytest --collect-only -q
python -m pytest -q
python -m pytest -q -k first_occurrence_contract
```

Inspect collection, verify all expected test groups run, and record count, status and version. Do not interpret no tests collected as success. For the supplied file the target is 53 collected tests with no failures or skips; if environment problems prevent that, retain the actual error. Parametrization yields multiple independent cases. The deterministic round test uses two 4-second baseline samples and two 2-second candidate samples; expected ratio is 2, elapsed reduction 50%, candidate throughput 3/2=1.5 records/s. These are test fixtures and not observed performance. The real subprocess tests check a small bounded workload, including optimized execution; they make no speed promise.

Negative control: in a disposable copy of `measure_jobs.py` replace the final return of `candidate` with `return sorted(result)`. Predict which first-occurrence tests fail. Run the targeted tests, inspect the ordering mismatch, restore the original code and rerun the entire suite. Do not weaken the expected order to get a green suite. Save the failure and restored result. This is one hand-designed defect detection check, not a measured mutation score. Also independently try a tuple with negative and positive IDs in non-sorted order, e.g. `(9, -5, 9, 0, -5)` -> `[9, -5, 0]`; both variants must return that order. A benchmark test that only checks the count could fail to catch this corruption.

Guided exercise G3: break the ratio formula in a disposable copy (swap numerator and denominator) and run `-k round_order_and_calculations`. Trace the expected result before executing. Restore and rerun. The exercise is complete when you have a failing test for the intended cause, a corrected implementation and a full suite record. Do not run the broken candidate as if it were a valid optimization. Keep the raw original benchmark records and label the negative-control run separately.

## 9. Interpret performance evidence and troubleshoot

### 9.1 Decision reasoning

When reviewing your actual results, compare each candidate median to its baseline and retain raw variation. A strong result on the unique fixture supports the proposed algorithmic hypothesis for that fixture; a slower repeated fixture would support the counterhypothesis that list membership is cheap when cardinality is one. If repeated inputs dominate production, do not optimize for a rare synthetic worst case without discussing its risk. Choose one implementation based on the actual expected distribution, memory constraints and review cost; avoid a complicated adaptive threshold without evidence. If the candidate is faster by less than typical variability, report inconclusive. If a 20% target is missed but correctness is preserved, the project may still be an educational success. The decision is about suitability, not winning.

A local transformation rate is not an end-to-end batch rate. An application using a transaction, safe file replacement, structured logging, retry waits and shutdown cleanup includes extra latency. M18.04 through 18.11 established those contracts: never remove them to win a microbenchmark. Measure the broader operation separately, including status and successful effects. If a local optimization cannot meaningfully improve the whole job, redirect effort to its limiting path. A faster pure function does not prove idempotency, transactional correctness or recovery safety.

### 9.2 Troubleshooting guide

| Symptom | Hypothesis | Evidence to collect | Corrective action |
|---|---|---|---|
| Negative elapsed result | Mixed clocks or bad fake clock | Clock API, before/after readings | Use one clock per interval; fix test setup |
| Zero elapsed | Too short for timer or bad source | Resolution, loop count | Increase bounded repetitions; do not divide by zero |
| Large variation | Scheduling, startup or competing work | Raw samples, order, environment | Repeat under comparable conditions; retain outliers |
| CPU delta much smaller than wall | Waiting or scheduler contention | Profile, I/O boundary and environment | Narrow the suspected boundary; do not assume disk |
| Cumulative time high in wrapper | Child activity dominates | Own/cumulative times, call paths | Investigate expensive child operations |
| Candidate changes ordering | Incorrect data-structure substitution | Handwritten fixture and regression test | Preserve list order explicitly |
| Faster timing but fewer results | Wrong workload or skipped work | Oracle, input/output counts | Reject comparison; repair correctness |
| Process exits 2 | Invalid options or clock/result contract | Command, safe diagnostic, targeted tests | Correct configuration or isolate failure |
| Timing differs after enabling profiler | Instrumentation overhead | Separate profiled/unprofiled outputs | Use profile for attribution only |
| Memory rises | More retained structures or allocator behavior | Reason about live objects; later use dedicated tools | Set resource budget; do not infer from duration |

Systematic debugging: capture exact command, Python version and fixture; reproduce on the smallest failing case; distinguish incorrect output from noisy measurement; formulate one falsifiable hypothesis; add a test with independent expected behavior; correct the cause; rerun targeted and full tests; repeat benchmark only after correctness is restored. Do not add sleeps or loosen validation to mask a failing test. A missing profile result may indicate a tool or environment problem rather than zero cost.

### 9.3 Security and operations

Assets: availability of the learner machine, correctness of the result, privacy of application data and integrity of evidence. Entry points: CLI arguments, fixture selection, trusted developer-supplied operations and profile output. Controls: exact accepted options, bounded sizes/repeats, synthetic data, no arbitrary code supplied via CLI, separate process timeout in tests, explicit exception contracts and correctness verification. Residual risks: Python execution can be interrupted or stalled by host activity, a malicious local dependency could alter behavior, a profile can reveal internal file/function names, and local benchmark timings may leak operational details if shared indiscriminately. Do not submit real customer data, credentials, production paths, or private profile files to AI. Use approved tools and sanitized aggregate metrics with access control. No profiling of unauthorized systems or heavy stress tests.

Profile only a sampled or controlled workload in production after authorization, because profiling may change timing and resource use. Always record the scope, duration and workload before instrumenting. For normal applications, sampled metrics from File 10 are a first-line signal; correlation IDs belong in logs, not high-cardinality metric labels. Keep measurements separate from business output and use safe publication when saving reports. No new logs or tracing stack are required in this lab. Clean up lab-only files and stop owned processes; avoid deletion of existing user artifacts. If a run is interrupted, mark it incomplete and start a fresh comparison; never combine an incomplete pair with a complete run.

## 10. Industry applications and trade-offs

| Discipline | Example objective and measurement boundary | Important correctness and trade-off |
|---|---|---|
| Software engineering | Reduce validation or transformation latency for a fixed input | Preserve errors and contracts; maintainability matters |
| Backend engineering | Request latency from admission to response and successful throughput | Include queuing and failed requests; preserve authorization |
| Data engineering | Records/s for parse, transform, and persistence phases | Preserve schema, dedupe and transaction guarantees; test skewed data |
| DevOps / SRE | Startup duration and batch completion latency under controlled conditions | Respect readiness and graceful shutdown; use comparable windows |
| ML engineering | Preprocessing and inference latency per batch shape | Maintain numeric tolerance, model outputs and feature contracts |
| MLOps | Training-data ingestion and model-loading time | Separate cold/warm artifacts, ensure provenance and reproducibility |
| Generative AI | End-to-end request latency, time to first token, output tokens/s | Compare same model, prompt/output constraints and quality; network latency varies |
| AI agents | Tool-call duration and end-to-end task latency | Track retries/failure and side effects; faster is not safer |
| AI infrastructure | Throughput per device or cost per successful operation | Account for queueing, device synchronization, memory and utilization; later specialization |

Example: if a model service produces 200 output tokens in 4 s after the first token, the defined generation interval gives 50 tokens/s; this does not include the initial waiting time. A system reporting tokens/s can improve by producing fewer or lower-quality responses; define useful completed work and evaluate quality. Cost metrics need actual resource pricing and successful completion, not a local Python timing converted into a cloud savings claim. Batching may improve throughput at a cost in per-request latency and memory. A performance change must be evaluated at the level of the user or job contract, not merely the easiest metric to increase.

## 11. Independent programming exercises

All four exercises use the same Python 3.13 environment and private synthetic workspace; no real network, production data, dependencies or unbounded loops. Use separate disposable copies (not additions to the official curriculum tree). Record environment, commands, raw outputs, tests, failure evidence, assumptions and a decision. Tests should use deterministic expected results and fake clocks for arithmetic; no timing-based assertions in the ordinary unit suite. Use reviewed existing lint/type tools if available; otherwise record that those checks are pending. The following are tasks, not solutions. Complete an independent attempt before requesting AI review.

### I1 — Input cardinality and first-occurrence order (foundation)

Purpose: demonstrate that workload distribution, not just size, affects algorithmic cost. Prerequisite: Sections 3–8, M05 collections. Implement a new fixture named `blocks` that generates n IDs in runs of four equal values (`0,0,0,0,1,1,1,1,...`) for n=1..5,000. Its independent oracle must be `0` through the last expected distinct ID, calculated from n. For n=5, expected output `[0,1]`; for n=8 the output is also `[0,1]`. Preserve the existing CLI contract and bounds; add a fixture option. Do not change the two transformations. Use a separate copy of `measure_jobs.py` and test file, run `python -m pytest -q`, then compare 200 and 4,000 records, seven rounds each. Nonfunctional requirements: do not allocate outside bounds; no hidden global cache; no data mutation. Hints: integer division for block index; decide the count using quotient and remainder; test n=1,4,5,5000, invalid sizes. Reproduce an off-by-one failure by using a wrong expected count in a disposable implementation of the fixture (not by weakening assertions), then restore. Deliver a small diff, independent oracle reasoning, raw results and conclusion. Acceptance: old and new tests pass, exact expected values/order, correct input count, repeat counts and explicit uncertainty. Delete only disposable copies after retaining evidence.

### I2 — Median and comparison report (intermediate)

Purpose: separate measurement mathematics from clock noise. Implement `compare_summary(baseline_samples, candidate_samples, records)` as a pure function; input lists contain equal lengths 2..15 of finite positive float/int wall seconds, excluding booleans, and record count integer 1..5,000. Output median, min/max, speedup, percentage reduction and rate for each variant. Reject empty, unequal, negative, zero, nonfinite, nonnumeric and out-of-range inputs with a documented `ValueError`; do not return NaN, infinity, or success for mathematically unrepresentable derived quantities. Choose and document a numeric domain or additional range limit that makes derived values finite. Do not mutate inputs. For baseline `[4, 2]`, candidate `[2, 1]`, n=6, medians 3 and 1.5 seconds, ratio 2, reduction 50%, rates 2 and 4. Test a slower candidate, equal values, odd/even medians and invalid samples, including `True`. Hints: sort a copy or use statistics.median; check finiteness before division; test the output schema. Run `python -m pytest -q` in your exercise directory. Acceptance: all deterministic outputs match hand calculations, invalid inputs produce documented errors, no raw untrusted values in diagnostics. No real timing is needed. Deliver function, tests, sample output and reasoning about rounding and overflow. If a case fails, isolate the arithmetic before changing validation.

### I3 — Warm versus cold measurement (intermediate)

Purpose: investigate measurement boundaries. Write a bounded driver with two modes: warm uses `compare` inside the same process, cold starts a new owned Python process for each of five trials using a fixed argument list and `subprocess.run(..., timeout=10, capture_output=True, text=True)`. Use the small 200-record fixture and two internal rounds per child; outer elapsed includes startup, comparison and JSON parsing only if you explicitly put parsing inside the interval. Output raw outer durations and inner measurements separately, with descriptive units and scopes. Reject nonzero child exit, malformed JSON and absent expected fields; no report on failure. Never subtract inner median from outer time as an exact startup cost: scopes and repetitions differ. Hints: use `sys.executable`, `Path` to the owned script, inject a fake child result for error tests; use one real subprocess integration test. Test failed child, timeout, malformed JSON and correct data; stop owned child processes on failure, do not retry indefinitely. Run `python -m pytest -q` and then the driver in both modes. Acceptance: five bounded trials, clear scope distinction, exact counts, actual output and no false speed claim. Deliver report and limitations. Clean up local artifacts.

### I4 — Profile-driven alternative and failure detection (advanced within scope)

Purpose: independently choose a maintainable alternative to set+list, for example an insertion-ordered dictionary strategy for trusted integers. Implement a third transformation with exactly the established result contract, including negative IDs, zero and repeated IDs. Document expected time and auxiliary space, assumptions and failure modes. Extend the comparison harness without skipping baseline and original candidate; choose an explicit rotation policy and bounded repeats. Use 200 unique, 4,000 unique, mixed and repeated workloads. Profile each variant separately, and compare unprofiled timings. Test exact values/types/order, no input mutation, fresh output, invalid options, a deliberate ordering defect and clock logic. Hints: identify whether ordering is guaranteed by the language for the selected structure, not merely observed; compare output construction cost; don't reuse global state. Run `python -m pytest -q` and the bounded comparison commands you document. Acceptance: all equivalent correctness checks, raw samples for each variant/workload, transparent order policy, a justified adoption/rejection decision including memory uncertainty. Deliver source, diff, tests, profile excerpt and report; no complete implementation is provided. If the new approach does not help, report that honestly.

## 12. Mini-project — Evidence-based optimization report for a local batch preview

**Objective:** produce a reproducible engineering decision for a local, read-only batch component that deduplicates trusted synthetic integer IDs before constructing a summary. This is an independent learning task, not the official module project or a deployed service. Reuse the previous lesson contracts rather than claiming this proves persistent job idempotency.

**Architecture:** fixture generator -> validated input -> pure transformation A or B -> independent oracle -> repeated measurement -> summary -> operator report. Profile a separate run. A benchmark harness must not acquire expensive resources until its options are validated. The report is local, read-only from the perspective of business data. No database or network is required. If you choose to save a report, use a new private filename; if replacing an existing report, use the safe-write pattern from 18.05 and document its limitations.

**Functional requirements:** bounded fixture size 1..5,000, repeats 2..15, at least four specified workload classes; exact same semantic outputs; unprofiled benchmark raw vectors and median/range/CPU/throughput with explicit units; one separate profile per variant on a representative case; fixed failure status and safe diagnostic for invalid options or bad result; no success report for incomplete run. **Nonfunctional requirements:** no unbounded load, no personal data, no external calls, isolated environment, portable source, maintainable implementation, transparent benchmark scope and raw evidence. Use a small known workload first. Avoid absolute time thresholds in normal tests; compare against an explicit project decision target (e.g., at least 20% median elapsed reduction on high-cardinality workload without changing behavior; investigate regression on other workloads). The target is an instructional policy, not a pass-by-speed requirement. A justified rejection of the optimization is acceptable.

Suggested learner-created temporary files: `batch_preview.py`, `test_batch_preview.py`, `benchmark_notes.md` and plain-text profile reports. These are local exercise artifacts, not new official roadmap entries. Implementation order: (1) write contract and handwritten oracle; (2) implement and test baseline; (3) measure baseline, retain evidence; (4) profile and write a hypothesis; (5) implement one candidate; (6) add regression tests and deliberate negative control; (7) compare both variants in the same experiment; (8) document a decision, limitations and rollback plan. Run commands from the activated environment: `python --version`, `python -m pytest --collect-only -q`, `python -m pytest -q`, then your documented CLI commands. Test normal, invalid, zero-valued IDs, repeat boundary, unexpected result, clock failure and interruption of your own lab. Do not force-kill unrelated processes. If interrupted, discard only that incomplete run, retain its status and start a fresh bounded comparison.

| Acceptance ID | Observable evidence |
|---|---|
| A06-01 | Handwritten expected output for each fixture; tests verify exact order and type |
| A06-02 | Bounds enforced, no success JSON on invalid options or invalid result |
| A06-03 | Raw timings for baseline and candidate across at least four workloads, units, repeats and warm-up policy |
| A06-04 | Profile report identifies an investigation target; separate unprofiled timings used for decision |
| A06-05 | Calculations reproducible from raw observations, no selectively removed slower cases |
| A06-06 | One negative control fails the relevant test and intact full suite reruns green |
| A06-07 | Decision and rollback documented, memory/resource limitations and unmeasured end-to-end behavior explicit |
| A06-08 | Learner independently changes workload or metric and defends the result |

Deliver a short architecture decision record: problem, scope, constraints, alternatives, measured evidence, correctness results, decision, risks, rollback trigger and owner. Add a test plan, source and environment versions, raw observations, sanitized profile excerpts and independently calculated metrics. Use approved templates when available; do not invent their contents. If measurement or verification is blocked, record BLOCKED, not PASS. The mini-project is complete only after evidence and independent defense, not merely after copying the lesson.

## 13. Knowledge assessment and answer guidance

Attempt all questions before reading the guidance below. For each provide a definition, example and limitation where relevant. Numerical examples are illustrative, not benchmark observations.

1. Why should optimization begin with a baseline and explicit objective?
2. Distinguish elapsed duration from process CPU time. Can CPU time exceed wall time?
3. Why is calendar time unsuitable for measuring short elapsed intervals?
4. Calculate throughput for 1,200 records completed in 0.6 s. What if only 1,000 succeeded?
5. Calculate median and range of `[12,8,10,20,9]` milliseconds.
6. Baseline 40 ms, candidate 25 ms: calculate speedup, reduction and throughput gain for equal work.
7. Why are profiler results unsuitable as direct benchmark measurements?
8. What do `ncalls`, `tottime` and `cumtime` mean? Why not sum every cumulative row?
9. Why might membership comparisons not appear separately in cProfile output?
10. Explain `timeit` setup, repeat and number. What is excluded from the timing?
11. Why can `timeit`'s default cyclic GC policy affect conclusions?
12. What do warm-up and alternating order control, and what do they not control?
13. Why might a small or all-duplicate workload favor list membership?
14. What is the expected complexity of set-based deduplication and its memory trade-off?
15. Why is `list(set(records))` not a safe first-occurrence implementation?
16. Why verify outputs outside timed scope but before accepting a sample?
17. Why should a normal unit test not assert a fixed wall-clock limit on shared CI?
18. How would you investigate a 2% apparent improvement with wide measurement spread?
19. A stage consumes 10% of total elapsed time and becomes five times faster. What total reduction is possible under an additive model?
20. Why does a local Python speedup not prove faster LLM inference or safe job recovery?

### Answer guidance (review only after attempting)

1. A baseline makes comparison possible; an objective and constraints make improvement meaningful. A fast wrong result is failure.
2. Wall includes waiting and scheduling; CPU accounts execution of the process; multi-threaded parallel execution can accumulate more CPU than elapsed.
3. System clock can be adjusted; use a monotonic elapsed clock and differences.
4. Input rate 2,000/s; successful rate 1,000/0.6 ≈ 1,666.67/s. Define which denominator and population you report.
5. Sorted 8,9,10,12,20; median 10, range 12 ms.
6. 40/25=1.6x; reduction 37.5%; throughput gain 60% for equal completed work.
7. Instrumentation changes timing and may affect variants differently; use attribution separately.
8. Count, own time, inclusive child time; cumulative rows can overlap.
9. Built-in operations can be charged to the caller rather than individually profiled as calls.
10. Setup precedes each timed group; number is iterations per group, repeat is number of groups. Divide each total by number. Setup time excluded.
11. Cyclic collection may be meaningful in allocation-heavy programs; document policy and measure an appropriate broader workload.
12. Warm-up reduces some initialization effects, rotation mitigates simple order bias; neither controls all scheduling, CPU frequency, cache or drift.
13. Few membership candidates mean little search; hash allocation and lookup may cost more.
14. Expected O(n) for ordinary bounded integer data; O(k) extra set space plus output, collisions and constants matter.
15. Set iteration order is not first-occurrence order; maintain ordered output explicitly.
16. Preserve measurement scope while preventing invalid work from counting as a success; check broader end-to-end latency separately if required.
17. Scheduler/host noise can cause false failures; test timing arithmetic deterministically and reserve controlled performance gates for justified environments.
18. Retain all samples, investigate noise, repeat under equivalent conditions, declare inconclusive if evidence is insufficient.
19. Normalized 100 becomes 90+10/5=92; reduction 8%; speedup about 1.087x.
20. Network/device/model behavior, quality, queueing and persistence are separate contracts; verify each at the relevant boundary.

## 14. AI-assisted coding verification and independent engineering

Before requesting AI to optimize, establish baseline and write your own test cases. Give only synthetic examples and explicit constraints; never paste real credentials or profiles with sensitive paths. Treat AI-generated speed claims as hypotheses. Inspect any generated diff for changed workload, removed validations, cached outputs, changed return type/order, modified tests, reduced sample counts, altered timing boundaries and fabricated benchmark data. A model may claim an algorithm is O(n) without stating hash assumptions or may compare profiled time against unprofiled time. Recalculate ratios and inspect raw observations. Run the original tests and an unseen fixture independently. Check dependency changes, license and provenance before adding tooling; do not run arbitrary generated shell code. If the model proposes a new performance dependency, defer installation until reviewed under M08/M17 and the following lesson.

Independent defense: without AI, explain each timed boundary, why set+list preserves first occurrence, what counts as completed work and why an all-repeated workload may regress. Modify one workload, derive the expected output, add a test and predict how the profile might change; then measure. Challenge your candidate with a deliberately wrong ordered output and verify that the oracle catches it. Explain why a passing test suite does not prove speed or security. Do not claim that AI reviewed your output if it did not; document who ran what and what remains unverified.

## 15. Completion evidence and mastery gate

Retain a local evidence packet with: Python/interpreter/OS/tool versions, dependency inventory, workload specification and code revision, execution command and status, test collection and red/green evidence, raw measurements (not just summaries), separate profile excerpts, clock/GC/warm-up/order policy, manual math verification, interpretation, memory and operational limitations, independent exercise results and decision. Record whether this was an illustrative calculation, deterministic test fixture or actual observed measurement. Do not claim hardware utilization, memory measurements, confidence intervals, production service improvements, compatibility on untested systems or cost savings from these local runs. If the environment is busy, note it; do not manufacture a better result. Report excluded invalid samples and why.

You are ready to proceed when you can independently demonstrate the following:

- [ ] Distinguish timing, benchmarking and profiling, wall versus CPU and latency versus throughput.
- [ ] Reproduce a baseline with a specified representative workload and explicit boundary.
- [ ] Interpret at least one actual profile and propose a justified change.
- [ ] Verify exact output and detect a deliberate regression without weakening tests.
- [ ] Compare equivalent unprofiled measurements across all required workload classes, including unfavorable results.
- [ ] Hand-calculate median, speedup, reduction and throughput from raw observations.
- [ ] Explain memory trade-offs and residual risks without inventing measurements.
- [ ] Complete independent work and defend a decision with a documented rollback plan.

If any critical check fails, mark NEEDS REWORK or BLOCKED, revisit the relevant section and rerun. Do not advance solely because the provided code passes tests. A justified “no measurable improvement” is a valid engineering result if evidence is sound. This gate complements rather than replaces formal module/stage gates.

## 16. Key takeaways and downstream dependencies

Measure the behavior you actually want to improve. Choose a monotonic elapsed clock, distinguish CPU and elapsed time, profile to locate work and benchmark separately to compare. Preserve correctness, compare like with like, record variation and resource trade-offs, and retain all results. The next scheduled topic, `07-dependency-upgrades-and-supply-chain-awareness.md`, will use these habits to check compatibility and performance regressions during reviewed upgrades. File 08 will teach runbooks and release documentation; the module project will require safe re-execution, failure evidence and a measured baseline. Module 21 will deepen profiling, memory and runtime performance. Do not jump to those topics until the present scope is mastered.
