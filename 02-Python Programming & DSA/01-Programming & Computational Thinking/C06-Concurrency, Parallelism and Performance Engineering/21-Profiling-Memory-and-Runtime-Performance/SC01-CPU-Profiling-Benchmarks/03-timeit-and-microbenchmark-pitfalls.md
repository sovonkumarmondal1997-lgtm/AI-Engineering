# 03 — timeit and microbenchmark pitfalls

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C06-Concurrency, Parallelism and Performance Engineering/`  
**Module:** `21-Profiling-Memory-and-Runtime-Performance/`  
**Subcategory:** `SC01-CPU-Profiling-Benchmarks-and-Regression-Measurement/`  
**Schedule:** 24/37 category; 03/16 module. **Teaching baseline:** conventional CPython 3.13, standard library only. **Suggested study:** 3–4 hours plus independent practice; no GPU, cloud services or paid dependencies.

## 1. Purpose, prerequisites and learning outcomes

In File 01 you learned to locate expensive functions with `cProfile` and `pstats`. In File 02 you learned to examine sampled stacks. A profiler answers where work appears to concentrate; it does not provide a fair stopwatch for competing implementations. Here you will learn how to measure an isolated operation reliably, check its contract and decide whether a difference merits further investigation. File 10 will extend this methodology to end-to-end workloads, regression budgets and performance CI. The eventual streaming-parser project uses both diagnosis and independent measurement.

Consider an ML feature pipeline whose preprocessing step is slow. Replacing a Python loop with a built-in might make that loop faster, but the overall pipeline may still be dominated by JSON decoding, file I/O, database waiting or inference. A competent engineer must know exactly what was measured, which costs were excluded, and whether that boundary corresponds to the actual problem.

| Prerequisite | Self-check and remediation |
|---|---|
| Modules 02–05: numeric types, collections, loops, functions, complexity | Implement an integer reduction; explain why traversing n list items is linear. Revisit functions and data structures if needed. |
| Module 09: tests and debugging | Write a test for empty input, negative values and mutation; distinguish a functional assertion from a time threshold. |
| Module 14: duration measurement and statistics | Explain monotonic clocks and convert 0.002 s to milliseconds and microseconds. |
| Computer Fundamentals: CPU, memory, OS | Explain a CPU cache, scheduling and why a waiting process may have low CPU time. |
| Module 19 and 21.01–02 | Distinguish CPU-bound and I/O-bound work and explain why profiled durations are unsuitable as standalone benchmarks. Actual py-spy is not a dependency of this lesson. |

If any self-check is weak, revise the corresponding owning lesson. Prior file availability does not establish that you have completed it.

On completion, independently define a microbenchmark contract; select elapsed or CPU time; use statements, callables, setup, `Timer`, `repeat` and `autorange`; explain timing boundaries, warm-up and cyclic GC; calculate per-operation time and variability; recognize misleading comparisons; implement a bounded experiment with equivalent inputs and a correctness oracle; retain raw data and defend a qualified decision. Study in order: theory → predict → run → trace → test → modify independently → measure → review. Do not proceed solely because a command ran.

## 2. Benchmarking from first principles

Imagine comparing two machines that package 1,000 products. If one worker must fetch materials before the stopwatch starts but the other fetches materials after it starts, the measured difference is not a fair comparison of packaging. If one machine skips inspection, the faster machine may not even be doing the same work. A benchmark is a controlled experiment, not a contest to produce the smallest number.

| Term | Meaning |
|---|---|
| Performance objective | A defined metric for a defined workload, e.g. reduce elapsed time for 1,000 validated integer records. |
| Benchmark | A specified experiment measuring a workload under recorded conditions. |
| Microbenchmark | Measurement of a small operation or component in isolation. |
| End-to-end benchmark | Measurement across a specified complete workflow including relevant overheads. |
| Baseline / candidate | Existing reference implementation / proposed change with the same contract. |
| Iteration (`number`) | One execution of the measured statement or callable; may contain many application operations. |
| Repetition (`repeat`) | One independent timing batch in the sense of a separate timer invocation, not necessarily an independent process or statistically independent observation. |
| Warm-up | Preliminary executions not used as the final observations, intended to approximate the selected warm state. |
| Measurement noise | Variation not attributable solely to the intended change, such as scheduling or temperature. |
| Confounder | A variable changing along with the implementation that makes causal interpretation difficult. |

### 2.1 Diagnose before measuring a candidate

```
correct implementation + defined objective
                  |
                  v
       profile representative workload
                  |
                  v
       hypothesis about one expensive operation
                  |
                  v
     equivalent baseline / candidate + correctness tests
                  |
                  v
   unprofiled, controlled, repeated microbenchmark
                  |
                  v
       interpret magnitude + uncertainty + costs
                  |
                  v
    validate end-to-end in File 10; accept or reject
```

Profiling collects diagnostic events or sampled stacks; tracing describes events and their relationships; ordinary timing observes a duration; benchmarking deliberately controls the measurement boundary and experimental conditions. Neither a profiler's self time nor flame-graph width establishes an uninstrumented speedup. Turn profiling and memory tracing off when collecting comparable timing data. Record profiling evidence separately. A microbenchmark can support an optimization hypothesis but cannot establish production latency, throughput, capacity or tail-latency guarantees.

## 3. Clocks and measurement units

| Clock | Appropriate use | Limitation |
|---|---|---|
| `time.perf_counter()` | Default `timeit` elapsed duration, including waiting and preemption | Only differences are meaningful; not a calendar timestamp. |
| `time.perf_counter_ns()` | Integer nanosecond representation for elapsed duration | Integer representation does not guarantee one-nanosecond hardware accuracy. If supplied as timer, raw values are ns, not seconds. |
| `time.monotonic()` | Deadline/duration measurement not affected by calendar time adjustment | Different API purpose; on CPython 3.13 uses the same clock as `perf_counter`. |
| `time.process_time()` | Process CPU demand, excluding ordinary waiting/sleep; summed over its threads | Not user-observed latency; excludes separate child processes. Can exceed elapsed time if threads truly execute in parallel. |
| `time.thread_time()` | CPU demand of the calling thread on supported systems | Does not include work executed by other threads. |
| `time.time()` | Calendar/epoch timestamps for logs | Wall clock can be adjusted; not preferred for benchmarking elapsed durations. |

Inspect clock resolution and monotonicity with `time.get_clock_info('perf_counter')`. Resolution describes the smallest reported time step, not total uncertainty, and timer calls themselves cost time. Scheduling and CPU frequency changes can dwarf clock granularity. Use a high-resolution monotonic timer and a batch long enough to reduce the relative impact of reading the clock. Do not time with a clock that measures a different quantity simply because it produces a smaller value.

### 3.1 Worked example: units and denominators

Illustrative, not measured: 1,000 calls to a function take 0.024 s in one batch. Each function processes 500 records.

- Batch duration = 0.024 s = 24 ms = 24,000 µs.
- Mean duration per function call **within this batch** = 0.024 / 1,000 = 0.000024 s = 24 µs = 24,000 ns.
- Calls/s = 1,000 / 0.024 ≈ 41,667; records/s = 500,000 / 0.024 ≈ 20.83 million within this synthetic boundary.
- Neither is end-to-end service throughput. The 24 µs value is an average of 1,000 calls, not a distribution of individual calls.

Conversion: 1 s = 1,000 ms = 1,000,000 µs = 1,000,000,000 ns. When passing an alternate integer-ns timer, divide raw ns by the iteration count for ns/call and by another 1,000 for µs/call. Do not multiply ns by one million as you would seconds. `timeit` performs subtraction on whatever units the chosen timer supplies. Use seconds-based clocks with the default `autorange` threshold.

## 4. The `timeit` standard-library module

The timer executes a fixed statement repeatedly and returns the elapsed amount for that batch. It avoids putting the clock read inside every measured iteration. It does not automatically remove all measurement overhead, enforce equivalent behavior, reset state every iteration, or make the workload representative.

### 4.1 Command-line interface

From a terminal in a disposable practice directory, run the following on Python 3.13. Single quotes are appropriate in Bash or PowerShell; use double quotes instead around arguments in Windows cmd.exe. Use `python3` or `py -3.13` if that is the intended executable on your system.

```bash
python --version
python -m timeit -h
python -m timeit -s 'data=list(range(1000))' 'sum(data)'
python -m timeit -n 1000 -r 7 -v -s 'data=list(range(1000))' 'sum(data)'
```

`-s` prepares the list outside each timed batch; `-n` fixes iterations; `-r` fixes batch repetitions; `-v` exposes batch measurements; `-p` selects process CPU time; `-u usec` fixes the output unit. Multiple `-s` arguments can form setup code. Without a positive explicit iteration count the CLI calibrates the loop count, then runs its repeated timing batches; the default repeat count in Python 3.13 is five. The best-per-loop result is the minimum batch time divided by loops, not the fastest single call. Save raw results, not just the CLI's summary. Only time trusted snippets: they are executable Python code, not sandboxed data.

### 4.2 Python interface and internal model

| Interface | Parameters and result |
|---|---|
| `timeit.timeit(stmt, setup, timer, number, globals)` | Convenience call creating a timer and returning one batch duration; default number is one million. |
| `timeit.repeat(stmt, setup, timer, repeat, number, globals)` | Convenience call returning a list of batch durations; default repeat is five, default number one million. |
| `timeit.Timer(stmt='pass', setup='pass', timer=..., globals=None)` | Reusable timer; strings or no-argument callable objects for statement and setup; optional namespace for strings. |
| `timer.timeit(number=...)` | Runs setup once then times `number` statements; returns one raw duration. |
| `timer.repeat(repeat=..., number=...)` | Repeats `timeit` calls; setup runs once per batch, not once for all repeats. |
| `timer.autorange(callback=None)` | Tries increasing batch sizes until a trial reaches 0.2 s with a seconds-based timer. Returns `(number, total_duration)`; optional callback receives each trial's count and duration. |
| `timeit.default_timer()` | Alias for `perf_counter`, returns seconds. |

In CPython 3.13, the implementation constructs an internal function containing the setup and repeated body; for string code it compiles the generated code and executes it in the provided globals. For a callable, the generated loop calls that object. The following is a conceptual sketch, not the actual implementation:

```
construct/compile timer (outside measured batch)
  disable cyclic GC temporarily
  run setup once                         [not timed]
  start = clock()
  repeat N times: run statement/callable  [timed]
  end = clock()
  restore ordinary GC policy on exit
  return end - start
```

There is loop, dispatch and potentially extra callable overhead; the callable and string forms are not perfectly interchangeable for very tiny operations. Use identical forms on both sides. Compilation of a statement string is excluded, but execution of work inside it is not. String code defaults to `timeit`'s namespace unless a globals dictionary is supplied; a callable closes over objects in its own scope. Setup can bind local names for the measured string. Prefer explicit namespaces or callables rather than importing from `__main__` in reusable tests. Exceptions propagate from `Timer.timeit()`; the CLI reports failures instead of valid performance results. Never silently replace errors with zero-duration values. Avoid negative/zero iteration counts and empty repetition lists; they cannot yield meaningful per-call statistics.

### 4.3 Automatic calibration and overhead

`autorange` tries 1, 2, 5, 10, 20, 50, ... iterations, increasing until the trial duration meets its target. Calibration executes real work and setup many times; it is not suitable for destructive, blocking or unbounded workloads. It can warm up the code and change state. It has no hard runtime limit. Use it only on known bounded snippets in a supervised subprocess or choose fixed conservative counts. A raw 0.2-second threshold assumes seconds; a nanosecond timer makes that threshold meaningless. The ordinary Python convenience function does not auto-select loops. `number=1000, repeat=7` means 7,000 measured calls plus any explicitly executed warm-ups/calibration, not seven calls.

An empty loop with `pass` estimates harness cost under those conditions, not a universal correction term. Subtracting one noisy measurement from another can produce misleading or negative results. Prefer longer batches, compare identical harnesses and report inclusive per-call costs. For expensive operations, fewer iterations with more separate runs may be appropriate. For tiny ones, increase batch length within a safe budget, or use a purpose-built benchmark framework later. A 0.2-second trial is a calibration convenience, not a statistical confidence guarantee.

## 5. State, garbage collection, and warm-up

### 5.1 Setup boundary and mutating workloads

A setup statement runs once per timed batch. If a benchmark times `data.sort()` 1,000 times on one initially unsorted list, only the first call sorts that original data. Subsequent calls receive sorted input. A pop benchmark can exhaust the list. A generator may be consumed on the first call. These are different workloads across iterations, not harmless implementation details.

First define the contract: if callers provide unsorted data and require a sorted copy, measure copying plus sorting on both candidates; if you wish to isolate in-place sorting of fresh inputs, prepare independent inputs outside the timer and ensure each call consumes exactly one fresh item (account for access overhead equally). A single-use operation may be better measured with `number=1` and repeated fresh setups. Do not repeatedly benchmark a cache miss with a cache that is already warm. Reset data/state outside the timer only if excluded preparation is legitimate for both sides. A shared prebuilt set is fair only if it really exists in the target path.

### 5.2 Cyclic garbage collection

CPython's conventional object reclamation includes reference counting and a cyclic collector. Disabling automatic cyclic collection does not stop reference-count-based reclamation. `timeit` temporarily disables automatic cyclic GC by default to reduce variation; this can hide costs in allocation-heavy or cycle-heavy workloads. If the workload needs normal collection behavior, enable it in setup (`setup='import gc; gc.enable()'` for statement code, or `setup=gc.enable` for callable code). Do this symmetrically and record the policy. A normal workload may have no cycles; never assume GC is the bottleneck just because enabling it changes one observation.

In the local CPython 3.13.5 implementation, the timer records the initial GC enabled state and re-enables it in `finally` if initially enabled. If you explicitly enable GC inside setup while it was initially disabled, do not assume this wrapper will disable it again. Restore the outer state yourself using `try/finally` as in the demonstration. GC is an interpreter-wide concern in the ordinary single-interpreter lab; avoid concurrent unrelated work during a controlled GC experiment. Keep the detailed collector generations, thresholds, reference-cycle diagnostics and tuning in File 06. Never disable GC in a production service merely because a microbenchmark uses that default.

### 5.3 Cold versus warm

A cold run may include interpreter startup, imports, page faults, lazy initialization, first lookup, or cache construction. A warm run may reuse existing data, loaded modules, allocator state, CPU cache and specialized instructions. CPython 3.11+ introduced adaptive specialization; repeated execution with stable types can behave differently from initial execution, and implementation details evolve. This is not a language guarantee. PyPy's JIT and free-threaded/experimental builds require their own environment and warm-up study. Do not attribute a measured difference to specialization without evidence. Warm-up is deliberate; ten preliminary calls in our lab are a teaching policy, not proof of steady state. A cold-start test needs fresh processes and a stated measurement boundary; don't pretend repeatedly clearing a Python list resets OS and hardware caches.

## 6. Variability and sound statistics

Illustrative batch totals for 1,000 calls: 0.010, 0.011, 0.010, 0.025, 0.012 seconds. Converted per-call batch averages: 10, 11, 10, 25, 12 µs. Sort to 10, 10, 11, 12, 25. Minimum=10, median=11, mean=(68/5)=13.6, range=25−10=15 µs. Sample standard deviation uses the sum of squared deviations divided by n−1, then square root (about 6.43 µs here). It describes dispersion of batches, not individual request latency.

| Summary | Interpretation |
|---|---|
| Minimum | Optimistic observed batch average; `timeit` documentation favors it for lower-bound-style interpretation when interference mostly increases timing. It is not a proven bound or a guarantee. |
| Median | Middle batch value; resistant to one unusually slow batch. Useful descriptive measure for matched experimental comparisons. |
| Mean | Arithmetic average of batch averages, sensitive to unusual runs; useful only if the sampling process matches the question. |
| Range / sample standard deviation | Descriptive spread; not confidence intervals, not causal evidence. |
| Raw sequence | Reveals drift, alternating effects, or one-off disturbances hidden by summaries. |

Do not delete the 25 µs result just because it is inconvenient. Investigate recorded evidence of interference; if a predefined exclusion rule applies, retain the original data and label both analyses. A slow result can be a genuine GC pause or a production-relevant cost. A minimum is useful for best-case hot-loop comparison, not for SLOs. For multiple operations per batch, you cannot reconstruct per-request p95 or p99 from seven batch averages. Repetitions in one process may be correlated; do not manufacture a significance claim from `repeat=7`. For close outcomes, gather more independent process runs and use appropriate statistical analysis or report inconclusive. No universal percentage threshold.

### 6.1 Relative changes and Amdahl-style boundary reasoning

Illustrative baseline median 20 µs/call; candidate 12 µs/call.

- Absolute reduction: 20−12=8 µs/call.
- Relative time reduction: (20−12)/20 × 100 = 40%.
- Speedup: 20/12 ≈ 1.667×. If comparing operation rates under identical boundary, rate increases by (20/12−1)×100 ≈ 66.7%, not 40%.
- If baseline end-to-end time were 100 ms and this operation accounted for 10 ms, the isolated speedup would hypothetically reduce that 10 ms to 6 ms, giving 96 ms total, about 1.042× overall. This assumes other costs remain unchanged; interactions may invalidate it. Measure File 10's actual pipeline before adopting the change.

### 6.2 Common confounders and isolation

| Factor | Mechanism / corrective action |
|---|---|
| CPU frequency, boost, thermal throttling | Cycles per second vary; compare under similar power/temperature conditions, alternate order, record setting if known. Do not change host settings without permission. |
| OS scheduling, background work, VM contention | Process can lose CPU or contend for cache; record shared environment, close nonessential own applications, repeat independently; CPU time answers a different question. |
| CPU affinity, cgroup quota, containers | Visible cores may not equal available compute. Record limits rather than assuming dedicated cores. |
| Data cache / memory hierarchy | Reusing a small list may fit in cache while production data does not. Use multiple sizes and distributions. CPU and OS file caches are distinct. |
| Input distribution | Membership position, duplicate rate, string lengths, integer magnitude or object type can dominate costs. Preserve deterministic input and test realistic mixtures. |
| Allocation and GC | Fresh objects, retained results and cyclic collection alter cost; choose matching ownership and GC policy. |
| Interpreter/build, compiler, native libraries | Version, specialization, GIL status and library versions change behavior; compare like with like, rerun after upgrades. |
| Instrumentation and logging | Profiler, debugger, tracing and printing change timed behavior; disable unless the objective includes them. |
| Process history and order | Imports, prior allocations, cache warmth and temperature drift can favor one side; alternate AB/BA and counterbalance first order across sessions. |

For trustworthy production benchmarking, prefer dedicated authorized resources with consistent configuration and multiple fresh process runs. Tools such as pyperf provide calibration, warm-up and process-level repetitions; no installation is needed here. Do not use system tuning commands requiring elevated privileges in a shared environment. Document inaccessible metrics as unknown.

## 7. Guided lab A — timing APIs, clocks and GC

**Difficulty:** beginner/intermediate. **Objective:** observe actual setup/statement timing, compare elapsed and CPU clocks, and verify GC policy. **Tools:** standard library; conventional CPython 3.13, any supported desktop OS. **Contract:** sum integers 0–999 to 499500, compare only equivalent forms, print batch values; GC state restored on exit. Synthetic local data, no network, no persistent files. Use a fresh practice directory outside the curriculum tree, not a production process. Run one command at a time. Stop via Ctrl+C if an experiment stalls; do not extend calibration to arbitrary user input. Use an outer 30-second subprocess timeout if your environment supports supervision; the bounded fixed workloads are normally brief, but there is no universal time guarantee.

Create `timer_demo.py` in your practice directory:

```python
import gc
import time
import timeit


def main():
    data = list(range(1000))
    print('sum:', sum(data))
    print('statement seconds:', timeit.timeit('sum(data)', globals={'data': data}, number=1000))
    print('callable seconds:', timeit.timeit(lambda: sum(data), number=1000))
    print('repeat seconds:', timeit.repeat(lambda: sum(data), repeat=7, number=1000))
    print('autorange:', timeit.Timer(lambda: sum(data)).autorange())
    print('empty loop seconds:', timeit.timeit('pass', number=10000))
    print('clock:', time.get_clock_info('perf_counter'))
    print('sleep elapsed:', timeit.timeit(lambda: time.sleep(0.01), number=3))
    print('sleep CPU:', timeit.timeit(lambda: time.sleep(0.01), timer=time.process_time, number=3))
    previous = gc.isenabled()
    try:
        gc.enable()
        states = []
        timeit.Timer(lambda: states.append(gc.isenabled())).timeit(2)
        timeit.Timer(lambda: states.append(gc.isenabled()), setup=gc.enable).timeit(2)
        print('GC in measured calls:', states)
        print('GC after timing:', gc.isenabled())
    finally:
        if previous:
            gc.enable()
        else:
            gc.disable()


if __name__ == '__main__':
    main()
```

Run `python timer_demo.py`. Predict the outputs before running. The exact sum must be 499500; times and autorange count vary. The sleep elapsed trial includes three 0.01 s sleeps; the CPU trial measures interpreter/process work rather than the full waiting interval. The clock object describes the local timer. The GC states must be `[False, False, True, True]` in the controlled conventional CPython run, and the outer state must match its original value. State recording in this experiment is an observation of GC configuration, not a performance comparison. The `pass` result is harness observation, not a correction constant. Compare CLI output with raw API batch totals divided by N. For a stateful statement, predict when setup runs and explain why one `Timer` object can be reused across repeats.

Troubleshooting: `NameError` in a string statement means the name is not bound in its namespace; pass globals or setup. Syntax errors in command arguments often indicate shell quoting. `KeyboardInterrupt` means stop and document the aborted trial; do not record its incomplete duration as successful. If the clock resolution or batch length is inadequate, increase count only within a controlled budget. Do not benchmark on an active debugger. Evidence: command, original GC state, printed outputs, calculated µs/call for one repeat, and an explanation of the discrepancy between sleep CPU and elapsed clocks. Acceptance: correct sum and state observations, correct conversion, no speed claim from unmatched forms, and a clear distinction between measurement and configuration inspection.

## 8. Guided lab B — matched microbenchmark with tests

**Difficulty:** intermediate. **Objective:** compare two integer reductions with fixed input, equal harnesses, tests, warm-up and alternating order. **Hypothesis:** built-in `sum` may reduce interpreter-level loop overhead on conventional CPython for this contract. **Baseline:** manual loop. **Candidate:** built-in. **Contract:** input is a list of Python integers; return exact integer sum, do not mutate input; empty list returns 0. Floating-point, custom overloaded numeric types, invalid data validation, arbitrary iterables, I/O and concurrency are explicitly outside this contract. Both algorithms traverse n values (O(n) integer additions under a fixed-size arithmetic model) and retain no extra collection (O(1) auxiliary objects apart from arithmetic temporaries; integer storage/cost varies with magnitude). Built-in implementation can do work in native runtime paths but no assumed speed guarantee.

Use the same interpreter and local process, without profiler or tracer. The data is `list(range(size))`, sizes 1,000 and 10,000. Input preparation is outside measurement for both implementations. Fixed 1,000 calls per batch, seven batches each, ten preliminary calls each, same callable wrappers. AB/BA order alternates; seven pairs leave one extra AB order, so reverse first order in an independent exercise. GC default disabled during timed batches. Return values checked outside time; input verified unchanged. Expected values computed independently by the arithmetic-series formula; not derived from either candidate. No requirement that one implementation must be faster. Keep raw samples. The `--number` argument is bounded; size and repeats are bounded in `compare`; no external files are read and no workers are started. A maximum comparison visits at most 7×1,000×10,000 values per implementation, plus warm-up/checks. Do not run simultaneously with another benchmark.

```
construct integer list once
        |                 |
        v                 v
 manual_sum(data)      builtin_sum(data)
        |                 |
        +---- oracle -----+
        |                 |
     Timer A           Timer B
        +---- warm-up ----+
     AB BA AB BA AB BA AB
        |                 |
     all totals        all totals
        +--- summarize ---+
        +--- recheck -----+
```

Create `bench_sum.py`:

```python
import argparse
import gc
import json
import os
import platform
import statistics
import sys
import sysconfig
import time
import timeit


def manual_sum(data):
    total = 0
    for value in data:
        total += value
    return total


def builtin_sum(data):
    return sum(data)


def summarize(seconds, number):
    if number <= 0 or not seconds or any(t <= 0 for t in seconds):
        raise ValueError('positive timings and iterations required')
    us = [t * 1_000_000 / number for t in seconds]
    return {'raw_seconds': seconds, 'us_per_call': us,
            'min_us': min(us), 'median_us': statistics.median(us),
            'mean_us': statistics.mean(us), 'range_us': max(us) - min(us),
            'stdev_us': statistics.stdev(us) if len(us) > 1 else None}


def compare(size, number, repeats=7):
    if not 0 <= size <= 10_000 or not 1 <= number <= 1000 or not 2 <= repeats <= 7:
        raise ValueError('workload outside lab limits')
    data = list(range(size))
    expected = size * (size - 1) // 2
    functions = {'manual': manual_sum, 'builtin': builtin_sum}
    for fn in functions.values():
        if fn(data) != expected:
            raise RuntimeError('incorrect result before measurement')
    timers = {name: timeit.Timer(lambda fn=fn: fn(data)) for name, fn in functions.items()}
    samples = {name: [] for name in functions}
    orders = []
    for timer in timers.values():
        timer.timeit(10)  # warmup, excluded from observations
    for i in range(repeats):
        order = ['manual', 'builtin'] if i % 2 == 0 else ['builtin', 'manual']
        orders.append(order)
        for name in order:
            samples[name].append(timers[name].timeit(number))
    for fn in functions.values():
        if fn(data) != expected:
            raise RuntimeError('incorrect result after measurement')
    if data != list(range(size)):
        raise RuntimeError('input mutated')
    summaries = {name: summarize(values, number) for name, values in samples.items()}
    a, b = (summaries[name]['median_us'] for name in ('manual', 'builtin'))
    return {'size': size, 'number': number, 'repeats': repeats, 'expected': expected,
            'order': orders, 'summary': summaries, 'median_speedup': a / b,
            'median_time_reduction_pct': (a - b) / a * 100}


def main():
    parser = argparse.ArgumentParser()
    parser.add_argument('--number', type=int, default=1000)
    args = parser.parse_args()
    if not 1 <= args.number <= 1000:
        parser.error('--number must be in 1..1000')
    metadata = {'python': sys.version, 'implementation': sys.implementation.name,
                'platform': platform.platform(), 'machine': platform.machine(),
                'cpu_count': os.cpu_count(), 'process_cpu_count': os.process_cpu_count(),
                'free_threaded_build': sysconfig.get_config_var('Py_GIL_DISABLED'),
                'gil_enabled': sys._is_gil_enabled() if hasattr(sys, '_is_gil_enabled') else None,
                'gc_enabled_before': gc.isenabled(),
                'timer': str(time.get_clock_info('perf_counter'))}
    print(json.dumps({'environment': metadata,
                      'comparisons': [compare(size, args.number) for size in (1000, 10000)]}, indent=2))


if __name__ == '__main__':
    main()
```

Create `test_bench_sum.py` alongside it:

```python
import gc
import unittest
import timeit
from bench_sum import builtin_sum, manual_sum, compare, summarize


class BenchmarkTests(unittest.TestCase):
    def test_equivalence(self):
        for data, expected in [([], 0), ([7], 7), ([-2, 2, 0], 0), ([10**30, 1], 10**30 + 1)]:
            with self.subTest(data=data):
                original = data.copy()
                self.assertEqual(manual_sum(data), expected)
                self.assertEqual(builtin_sum(data), expected)
                self.assertEqual(data, original)

    def test_summary(self):
        result = summarize([0.002, 0.004, 0.006], 1000)
        self.assertEqual(result['us_per_call'], [2, 4, 6])
        self.assertEqual(result['median_us'], 4)
        self.assertEqual(result['range_us'], 4)
        self.assertEqual(result['stdev_us'], 2)
        for values, n in [([], 1), ([0], 1), ([1], 0)]:
            with self.assertRaises(ValueError):
                summarize(values, n)

    def test_bounds(self):
        for args in [(-1, 1), (10001, 1), (1, 0), (1, 1001), (1, 1, 8)]:
            with self.assertRaises(ValueError):
                compare(*args)

    def test_small_comparison(self):
        result = compare(10, 100, 2)
        self.assertEqual(result['expected'], 45)
        self.assertEqual(result['order'], [['manual', 'builtin'], ['builtin', 'manual']])
        for summary in result['summary'].values():
            self.assertEqual(len(summary['raw_seconds']), 2)
            self.assertGreater(summary['median_us'], 0)

    def test_gc_exception(self):
        previous = gc.isenabled()
        try:
            gc.enable()
            def fail():
                raise RuntimeError('controlled failure')
            with self.assertRaises(RuntimeError):
                timeit.Timer(fail).timeit(1)
            self.assertTrue(gc.isenabled())
        finally:
            if previous:
                gc.enable()
            else:
                gc.disable()


if __name__ == '__main__':
    unittest.main()
```

Run tests before timing:

```bash
python -m unittest -v test_bench_sum
python bench_sum.py --number 100
python bench_sum.py
python bench_sum.py --number 1001
```

The last command is a deliberate invalid configuration, expected to exit with status 2 and a usage message; do not collect benchmark samples from it. The first full benchmark writes JSON to stdout; optionally redirect to a new file you own, e.g. `python bench_sum.py > measurements.json` (this overwrites an existing file of that name, so choose a new name). On a constrained machine use the smaller iteration count and record it. To supervise a full run with a portable wall limit, invoke from a separate terminal with `python -c "import subprocess,sys; subprocess.run([sys.executable,'bench_sum.py'],check=True,timeout=30)"`. A timeout invalidates the run; reduce count rather than treating a partial log as complete. In this lab the target has no child processes; `subprocess.run` kills and waits for its child on timeout. This is not a general cancellation strategy for production worker trees.

### 8.1 Walkthrough and correctness

`manual_sum` adds each integer to an accumulator. `builtin_sum` calls the standard library built-in through the same wrapper. `compare` validates bounds before allocation, calculates the exact expected sum and verifies both results. The dictionary comprehension captures `fn` as a lambda default argument, avoiding late binding of the loop variable (revisit Module 04 closures). The input list is stable and prebuilt. Each `timeit` call measures the same number of wrapper invocations. The timers discard the return value, which is safe for this pure contract; correctness is verified separately. If a candidate were stateful or nondeterministic, checking a single result before/after would be inadequate: define and test the full behavior and use additional verification. `summarize` converts batch seconds to average microseconds per call, calculates descriptive summaries and preserves raw data. The median ratio compares the same summary type for both candidates, not a ratio of arbitrary best and worst samples. `main` records runtime/environment and uses a main guard so tests import functions without launching the benchmark.

The tests use independent expected values, including an arbitrary-precision integer, and verify input preservation. They validate sample units and invalid inputs, reject unbounded configurations and check order and counts. The small timed test tests structure, not performance superiority; a flaky time threshold would be inappropriate. The GC exception test checks the controlled initial-enabled scenario. No mocks or deleted tests are needed. Test inputs are synthetic, trusted integer lists, not an application validator. The helper `summarize` is for internal valid timer values, not a general external telemetry parser; nonfinite or arbitrary untrusted inputs would require a stronger contract.

### 8.2 Actual local example

The following is one observed local run, not expected output for your machine. CPython 3.13.5, conventional GIL-enabled build, Linux x86-64, shared container, 5 visible CPUs, CPU quota 4 cores, 4 GiB memory limit; no exclusive CPU or thermal control. All durations below are batch averages in µs/call, rounded for readability. Raw seconds and other observations are retained in the companion review report.

| Size | Implementation | All seven batch averages (in execution order for this implementation) | Min | Median | Mean | Range |
|---:|---|---|---:|---:|---:|---:|
| 1000 | manual | 17.505, 19.535, 18.970, 19.410, 18.960, 17.628, 17.765 | 17.505 | 18.960 | 18.539 | 2.030 |
| 1000 | builtin | 5.880, 5.864, 5.792, 5.986, 5.665, 5.683, 6.175 | 5.665 | 5.864 | 5.864 | 0.510 |
| 10000 | manual | 175.721, 176.906, 184.247, 181.190, 181.394, 180.554, 177.243 | 175.721 | 180.554 | 179.608 | 8.526 |
| 10000 | builtin | 68.324, 68.629, 74.523, 71.909, 68.612, 68.479, 69.188 | 68.324 | 68.629 | 69.952 | 6.199 |

| Size | Observed median ratio | Observed median time reduction |
|---:|---:|---:|
| 1000 | 3.233× | 69.07% |
| 10000 | 2.631× | 61.99% |

Both exact outputs were checked (499500 and 49995000). In this environment the built-in reduction had a lower median at both sizes, with separated observed batch ranges; the ratio changed with size. This is evidence for the chosen microbenchmark only, not a universal speedup or proof of any particular internal mechanism. The data sizes, call forms, bounded repetitions and shared-host conditions matter. The test suite passed five test methods; independent learning requires your own run. Re-run in a fresh process, compare the first and last batches for drift, record each run separately and report the limits of the evidence. If your result is reversed or ranges overlap, investigate rather than adjusting the experiment until the expected result appears.

**Acceptance:** tests pass; invalid configuration fails before work; both outputs match oracle; all 28 batch totals across two sizes retained; metadata and GC policy recorded; units correct; no profiler active; no timing assertion; decision qualified by the scope. Deliver a small report with all raw values, summary table, rationale and a decision (accept for further evaluation, reject, or inconclusive). Do not overwrite baseline data. Delete only temporary files you own after keeping required evidence.

## 9. Debugging misleading benchmarks

| Pitfall | Why it misleads | Corrective action |
|---|---|---|
| `sum(data)` vs `list(map(...))` computing something different | Different semantics and output work | Establish output and mutation contract, test both. |
| `key in list` vs `key in set(data)` compared with construction excluded on one side | Changes cost boundary | Measure prebuilt lookup and build-plus-lookup separately. |
| Sorting the same list repeatedly | Input changes after first iteration | Use identical fresh inputs or measure copy-and-sort. |
| Comparing lazy generator creation with an eagerly consumed list | One postpones work | Consume equivalent output, include necessary conversion. |
| Timing an async function call without awaiting | Measures coroutine construction, not execution | Benchmark equivalent completed operations in a separately scoped async workload. |
| Running profiler during one candidate | Instrumentation distorts timing | Separate profile and independent benchmark. |
| Only one trial or different loop counts without normalization | Noise or denominator error | Record raw totals, divide by iterations, match setup. |
| Timing imports on one side only | Confounds startup and operation | Decide cold or warm contract; include equivalent preparation. |
| Logging / assertions inside one side | Extra work is measured | Check correctness outside timed region unless part of contract. |
| Comparing GC-off with GC-on | Hidden policy difference | Match policies; report both only as a controlled factor. |
| Declaring smallest batch average to be p99 | Aggregate cannot reconstruct individual latency | Collect actual per-request distribution in File 10. |
| Ignoring memory use of a cache | Faster hot path may consume unbounded resources | Measure memory separately in Files 04–05 and 11. |

Systematic triage: verify correctness first, inspect source and exact commands, check units and workload counts, look at raw order and spread, confirm profiler/GC/warm-up/clock policies, inspect environment and competing tasks, repeat with identical inputs and one changed variable. If failure persists, narrow the hypothesis, do not suppress exceptions or silently discard measurements. A lower time for a wrong answer is a correctness failure, not a performance improvement.

### 9.1 Worked engineering decision: precomputation and amortization

Illustrative costs: list lookup 30 µs; set lookup 2 µs; set construction 400 µs. If the set can be reused for k lookups, total cost is `400 + 2k` µs, versus `30k` µs for the list. Break-even is `400/(30−2) ≈ 14.29` lookups, so at least 15 lookups under these hypothetical assumptions. This does not include memory, invalidation or changed hash/equality semantics. Duplicates, unhashable elements, mutation and ordering can affect the contract. For one lookup construction loses; for a long-lived, stable input the set might be justified. The numbers are not measured; design the actual experiment independently. This is the type of reasoning that bridges microbenchmarks and data-structure selection without prematurely teaching the later CPython idioms lesson.

## 10. Engineering applications and architecture judgment

| Context | Candidate microbenchmark | What must be verified beyond the microbenchmark |
|---|---|---|
| Backend/API service | Validate one request field | Serialization, queueing, concurrency, latency distribution and security validation. |
| Data engineering | Parse or aggregate one synthetic batch | Real file formats, disk/cache behavior, memory bounds, invalid records, throughput. |
| ML engineering/MLOps | Feature normalization or integer reduction | Numerical parity, tensor conversion, batching, model and hardware behavior. |
| Generative AI / agents | Local prompt formatting or response parsing | Network/model latency, token budgets, retries, rate limits, tool behavior; never infer API cost from local time alone. |
| AI infrastructure / SRE | Preprocessing hot path | Capacity, resource utilization, service SLOs and regression checks under representative load. |

Use the simplest correct solution unless a measured objective justifies complexity. A tiny code-path change that saves 2 µs but adds a new dependency, memory cache, or maintenance cost may not be valuable. For a hot path executed billions of times, a small improvement may merit full validation. Keep optimization isolated in a small reviewable change, document an architecture decision (context, alternatives, evidence, trade-offs, rollback), and independently confirm that error behavior and outputs remain intact. GPU and accelerator asynchronous completion require device-aware timing and synchronization; that is a later AI infrastructure topic, not something `timeit` alone proves. Distributed load, memory metrics and profiling modes remain owned by other lessons. Do not claim that any local microbenchmark establishes deployment readiness.

## 11. Independent exercises (no complete solutions)

Complete these without AI-generated solutions first. You may consult the official API documentation for syntax. Use the same local standard-library setup and resource rules as Lab B. Each exercise requires a prediction, a correctness oracle, exact command, raw samples, environmental metadata, analysis and decision. Cap list sizes at 10,000, at most 1,000 calls per batch and seven batches per variant until evidence justifies a different safe budget; expensive variants should use smaller counts. Run serially; supervise at 30 seconds per command. No production data or network. Preserve input/output contract and original tests. An aborted or invalid run is not a successful timing observation.

### E1 — Rebuild the timer report (beginner)

Create a script that times two equivalent integer transformations (one manual loop, one comprehension), accepts a bounded iteration count, verifies the complete output list including empty and negative input, and prints every batch in seconds and µs/call. Use the same wrapper form and warm-up for each. Requirements: at least two input sizes, seven repeats, correct order and preservation of source list, negative/zero iteration rejection. Hint 1: define contract first; hint 2: use `Timer` and keep conversion in a separate testable helper. Evidence: tests and raw outputs; acceptance is accurate comparisons, not speed improvement.

### E2 — Find the mutation trap (intermediate)

Compare sorting a fresh unsorted list with repeated in-place sorting of the same object. Design two legitimate contracts (warm already-sorted input, fresh unsorted input). Show how setup frequency affects results, and compare candidates only within the same contract. Use fixed-seed synthetic lists, empty/single-element/duplicate-heavy cases and verify sorted result against an independent expectation. Hints: distinguish preparation from timed work; if using `number=1`, each repeat can reset input. Acceptance: demonstrate the unfair comparison, repair the methodology, retain both datasets and explain why their numbers answer different questions. Do not treat the broken experiment as a speed claim.

### E3 — GC policy and allocation (intermediate)

Create a finite synthetic workload allocating and releasing ordinary lists or small cyclic objects; bound all objects and repetitions, explicitly collect between policy experiments outside the timed interval when your contract allows it, and restore original GC state even if the workload raises. Compare default `timeit` with GC enabled in setup, one factor changed, same input and correct output. Hints: use `gc.isenabled`, `try/finally`, and avoid retaining results; detailed cycle diagnosis belongs to File 06. Record policy, raw results, error-path test and final cleanup. Acceptance: no universal GC recommendation, no unbounded cycle generation, and distinguish GC state from measured performance; do not claim actual memory savings without measuring memory.

### E4 — Membership with build cost (advanced)

Given a stable list of hashable integers, compare list and set membership for a specified hit/miss mix. Separate (i) prebuilt lookups, (ii) construction plus a fixed number of lookups. Use first/last/missing values and duplicate-heavy data. Vary n and lookup count independently. Verify the entire boolean result sequence, not just count; ensure the set is not reused beyond the declared boundary. Estimate break-even from measurements and verify at neighboring lookup counts, report uncertainty. Hint: a set changes storage and construction costs; do not include construction on only one side unless the explicitly named scenario justifies it. Acceptance: two different legitimate boundaries, no hidden work, clear complexity and memory trade-off, raw samples and evidence-based decision.

### E5 — Integrated diagnosis-to-measurement drill (advanced)

Return to the synthetic parser from Files 01–02. Identify one measured hot path from an authorized local profile, propose one equivalent change and isolate an operation. Retain the reference contract (including invalid record behavior), define expected output independently, test valid/invalid cases and verify inputs are identical. Benchmark unprofiled, alternate order and repeat for two sizes. If you cannot obtain a profile use deterministic `cProfile` from File 01; do not fabricate py-spy output. No solution is supplied. Deliver one-page decision note with source diff, test results, profile excerpt, uninstrumented raw measurements and limits. Acceptance: preserve correctness, report inconclusive if noisy, explain how File 10 would test end-to-end impact. Do not implement the entire streaming-parser project here.

## 12. Knowledge assessment and mastery verification

Answer without reading the lesson, then execute your independent implementation. No answer key is supplied for these assessment questions.

1. What is the difference between profiling and microbenchmarking? Why turn off the profiler during the timed comparison?
2. What exactly is returned by `timeit.repeat(repeat=7, number=1000)`? How many statements are executed, excluding setup?
3. For a batch of 2,000 calls lasting 0.018 s, calculate average µs/call. If a different timer returns integer ns, how does normalization change?
4. Draw the timing boundary for setup, clock calls, measured body, and cleanup. What goes wrong with mutable state reused between iterations?
5. Explain why `process_time` differs from `perf_counter` for a sleeping operation and for a process using parallel native threads.
6. Explain why cyclic GC is disabled by default, how to re-enable it within a timer, and how you would restore an initially disabled outer state.
7. Given batch averages 12, 12, 13, 16, 31 µs, calculate min, median, mean, range. Is 31 necessarily an invalid observation? Can you infer p99?
8. If a candidate takes 75% of baseline time, compute time reduction and speedup. Explain why both cannot be expressed by the same percentage.
9. Explain why automatic calibration is unsafe for a destructive or unbounded workload and why clock units matter.
10. Identify at least five confounders in a benchmark using one run per variant, different versions, and logging in one candidate. Propose a fair protocol.
11. Explain why warmed CPython performance may differ from a cold process and why this isn't a language guarantee.
12. A microbenchmark shows faster lookup but larger memory use; state the follow-up measurements before a production decision.

### 12.1 Evidence template

Record this in your own practice notes (not a new curriculum file):

| Field | Your evidence |
|---|---|
| Objective, unit, contract, non-goals | ... |
| Baseline and candidate code identity, diff | ... |
| Interpreter/version/build/GIL, executable, OS, hardware, CPU quota, memory limit | ... |
| Input generator/seed/size/distribution, output oracle | ... |
| Timer, number/repeat, warm-up, order, GC, profiler off | ... |
| Commands and raw measurements including rejected/aborted runs | ... |
| Tests and expected/actual outputs, failure behavior | ... |
| Min/median/mean/spread, speedup, reduction and units | ... |
| Known interference, unknowns, generalization limitations | ... |
| Decision and end-to-end validation plan | ... |

### 12.2 AI-assisted coding and independent defense

Keep the original requirements and tests unchanged. If an AI proposes an optimization, inspect every line, verify it does the same work, look for removed validation, changed input size, ignored exceptions, excluded setup only for the candidate, or a benchmark that reports only favorable runs. Write independent holdout cases (empty, negative, large integer, duplicate inputs and a mutation check as applicable). Deliberately break the candidate in your local practice copy and verify at least one test fails, then restore it and rerun. Never accept an AI-produced timing claim without actual raw execution evidence. Explain every change without AI, reproduce the experiment from a clean terminal, modify one factor independently and explain the outcome. Do not count tests that were deleted, weakened or changed to match incorrect code. You own the evidence.

### 12.3 Mastery gate

Before moving to File 10, demonstrate: correct answers to the assessment, Lab A's observed clock/GC behavior, Lab B's tests and full raw runs, at least E2 and E4 independently, one original workload from E1 or E5, and a written/oral defense of timing boundary, noise, equivalence and a justified next action. Any correctness failure or fabricated/missing measurement blocks a performance conclusion. If the evidence is inconclusive, reporting that honestly is valid engineering; repeat or narrow the hypothesis. If a prerequisite or environment is unavailable, record the limitation and remediate rather than claiming mastery.

## 13. Curriculum navigation

Previous: `01-cprofile-pstats-and-flame-graphs.md` and `02-sampling-profilers-with-py-spy.md` (diagnostic profiling). Next scheduled: `10-baseline-measurement-and-end-to-end-performance-regression.md` (application-level evidence, budgets and regression methodology). Later SC02 owns memory/GC/streaming measurements; SC03 owns detailed CPython idioms and native integration; Module 27 owns interpreter implementation details. The streaming-parser project integrates these skills. Do not skip the full-workflow validation on the basis of this isolated benchmark.
