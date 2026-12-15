# 01 — cProfile, pstats, and flame graphs

**Discipline:** Python Programming & DSA · **Stage:** Programming & Computational Thinking · **Category:** C06 — Concurrency, Parallelism and Performance Engineering

**Module:** 21 — Profiling, Memory and Runtime Performance · **Subcategory:** SC01 — CPU Profiling, Benchmarks and Regression Measurement · **Lesson:** 21.01 (01/16 in Module 21)

**Teaching baseline:** conventional GIL-enabled CPython 3.13. **Estimated study time:** 3–5 hours, including practice (not a completion requirement). **Tools:** Python standard library; optional external visualization in §8. No paid services, GPU, or production data required.

## 1. Purpose, prerequisites, and outcomes

A program can be correct and still miss its latency, throughput or cost requirements. Performance engineering means identifying the cause, making a controlled change, and proving that the new implementation behaves correctly and meets a measurable objective. This lesson introduces function-level execution profiling; it supplies the evidence used by the later sampling, benchmarking, memory and optimization lessons and the streaming-parser project.

Before continuing, you should be able to write a function, follow nested calls, use a main guard, handle `ValueError`, parse JSON, run a Python script from a terminal, explain elapsed time, and distinguish a CPU-bound workload from a waiting workload. Revisit Stage 1 Modules 04 (functions), 07 (JSON and files), 08 (script execution), 09 (tests), 14 (duration measurement), 18 (production measurement) and Module 19 (execution models) if needed. A quick self-check: draw the stack when `main()` calls `parse()` which calls `json.loads()`; explain whether sleeping consumes CPU for the entire sleep; calculate records/second for 600 records processed in 0.3 s (2,000). If you cannot explain any item, revise it before the practical exercises.

By the end you should independently be able to:

- Define a performance objective and distinguish profiling, timing, benchmarking and tracing.
- Explain deterministic function-event instrumentation, call counts and its limitations.
- Capture whole-script and function-scoped profiles; save, reload, sort and filter with `pstats`.
- Interpret recursive and ordinary calls, exclusive/inclusive time, and caller/callee edges.
- Interpret a flame graph's stack hierarchy and width without treating it as a timeline.
- Form a falsifiable bottleneck hypothesis, preserve a behavioral contract, and compare unprofiled timings.
- Document reproducible evidence, limitations, privacy and a reasoned engineering decision.

**Study progression:** read → predict → run → inspect → modify → test → remeasure → defend without AI. Do not treat completion of this document as evidence of mastery.

## 2. From a slow program to a measurable question

Suppose a local preprocessing stage reads or receives records, decodes them, validates fields and computes an aggregate. A service owner reports slow processing. The wrong response is immediately rewriting it in Rust or adding threads. The expensive step might be repeated parsing, waiting for a disk, a high-cardinality data structure, or something outside Python.

| Term | Meaning | Example question |
|---|---|---|
| Wall/elapsed time | Real elapsed duration across work and waiting | How long did one batch take? |
| CPU time | Time scheduled executing on CPU, excluding ordinary sleep/wait | How much CPU work did this thread/process consume? |
| Latency | Duration of a defined operation | How long did one request or batch take? |
| Throughput | Completed units per unit time | How many validated records/s? |
| CPU utilization | CPU time per interval relative to a stated capacity | Is a worker saturated or mostly waiting? |
| Profiling | Attribution of a chosen metric to functions or stacks | Which path accounts for the work or elapsed time? |
| Benchmarking | Controlled comparison of measurements on equivalent tasks | Did the candidate improve elapsed time? |
| Tracing | Recording events/spans and their relationships, often with timestamps | Which operation occurred when? |
| Hotspot | A region with substantial attributed metric weight | Which leaf repeatedly executes expensive operations? |
| Bottleneck | A limiting resource or stage for a stated objective | What actually limits throughput or latency? |

A hotspot is a hypothesis source, not automatically a bottleneck. An upstream caller may have a high inclusive total without doing much work itself. A downstream service may dominate latency without consuming local CPU. A CPU-time percentage is not automatically a fraction of elapsed request latency. For one process, 0.6 CPU seconds during 1 wall second is 60% of one logical CPU-equivalent; multiple running threads may accumulate more CPU seconds than elapsed seconds. On a quota-limited system, available processing capacity also depends on the quota; state your denominator.

Example objective (illustrative, not a production SLA): for a fixed set of 20,000 valid small records, preserve the exact count and sum, eliminate redundant parsing, and lower median elapsed time in repeated unprofiled runs. Measure parse-only latency here; end-to-end file/HTTP input is a separate scope. Never change the inputs or skip validation to make a candidate appear faster.

```text
objective -> correctness contract -> unprofiled baseline -> separate profile
           -> hypothesis -> one change -> correctness tests
           -> unprofiled comparison -> decision -> later regression guard
```

## 3. How deterministic profiling works

### 3.1 Stack and call events

A call stack records active nested calls. For a simple sequential path:

```text
main()
  └── baseline()
       └── parse_value()
            └── json.loads()
```

When a function enters, execution moves into its frame; on normal return or exceptional exit, control unwinds. A deterministic profiler observes call/return-style events for supported Python calls and exposed C-call events instead of periodically guessing which stack is active. Conceptually, it records a start timestamp, accounts for time attributed to children, then updates call counts, own time and inclusive time at exit. The resulting records aggregate calls by function and record caller relationships. Actual CPython instrumentation is implemented in the runtime and `_lsprof`; this is a conceptual model, not its literal algorithm.

Example: `parse_value` begins at 10 ms, calls `loads` at 12 ms, returns from `loads` at 20 ms, and exits at 23 ms. Its inclusive interval is 13 ms; its exclusive contribution is 5 ms (2 + 3). The child accounts for 8 ms, assuming no other profiled children. Exclusive time excludes *observed* nested calls; it can contain native work, unobserved detail, waiting or instrumentation effects. It is not necessarily a CPU hardware measurement.

| Deterministic (`cProfile`) | Sampling (e.g., `py-spy`) |
|---|---|
| Records instrumented function events | Periodically observes active stacks |
| Call counts and attributed durations | Statistical stack weights, not exact invocation counts |
| Good for reproducible, scoped call paths and tiny repeated calls | Good for broad hotspot investigation and longer-running workloads |
| Event overhead can distort call-heavy code | Can miss short-lived functions; sample modes and permissions matter |

Neither sees every instruction, all native stack frames, device kernels, or the complete distributed request. An event profiler is deterministic in method, not in measured timings. Scheduling, clock resolution, caching and runtime state vary.

### 3.2 Timing semantics

CPython 3.13 `cProfile.Profile()` normally measures elapsed time with its internal timer. A blocking `sleep()` can therefore look expensive in its report although little CPU is consumed. For a custom timing source, use `cProfile.Profile(time.thread_time)` for CPU time of the current thread, or `cProfile.Profile(time.process_time)` for process-wide CPU time (other threads may contribute, making attribution misleading). `time.perf_counter()` is a monotonic elapsed-duration clock; only differences are meaningful. A custom integer timer such as `time.perf_counter_ns` requires `timeunit=1e-9`. Custom clock calls introduce additional overhead; do not compare profiles made with different clocks as though they measure the same thing.

Conventional CPython's GIL affects Python bytecode execution across threads; native code may release it. A profile enabled in the main thread does not automatically capture all other threads or child processes. Instrument the relevant owned worker separately if needed; don't sum concurrent inclusive times to get request latency. Async suspension and interleaved task execution complicate event attribution; a call profile is not a task-aware trace. Native calls may be shown as aggregate built-ins without internal C/C++ stack detail. Module 27 owns CPython implementation internals; later disciplines own production telemetry, distributed tracing and GPU profiling.

## 4. Reading `pstats` without misleading yourself

`cProfile` collects data; `pstats` reads and organizes it. A `.prof` artifact is not a human-readable report or a flame graph. It is profiler data; use the same Python release/build and compatible profiler for loading. Never load untrusted binary profile artifacts. Preserve raw profiles privately before applying display transformations.

| Column | Interpretation |
|---|---|
| `ncalls` | Number of recorded invocations; `4/1` means 4 total including recursive invocations, 1 primitive (non-recursively induced) invocation |
| `tottime` | Exclusive/internal time accumulated in that function under the configured timer |
| first `percall` | `tottime / total calls` |
| `cumtime` | Inclusive time attributed to the function and nested work; recursion is accounted for rather than naively summing nested instances |
| second `percall` | `cumtime / primitive calls` |
| function identity | Source file, line and function name, or built-in descriptor |

All time columns are in seconds for the standard configuration. Printed values are rounded, so `0.000` is not proof that an operation costs nothing. Use unrounded statistics if necessary. For example, an illustrative row with `40000` calls and `tottime=0.050` implies 1.25 microseconds of average exclusive attributed time; it is not a standalone benchmark. A recursive `4/1` row with `cumtime=0.012` has second `percall=0.012`, not `0.003`. If a root has inclusive 0.120 s and a descendant has inclusive 0.090 s, do not add them to claim 0.210 s. The descendant's interval is already represented in the root.

| Ranking or restriction | Use |
|---|---|
| `SortKey.CUMULATIVE` / `'cumulative'` | Locate expensive inclusive paths, including dispatch and orchestration |
| `SortKey.TIME` / `'time'` | Locate expensive self-time functions |
| `SortKey.CALLS` / `'calls'` | Locate frequent calls that may be avoidable |
| `SortKey.PCALLS` | Rank by primitive calls |
| `print_stats(15)` | Display up to 15 rows after sorting |
| `print_stats('bench_target.py', 5)` | Regex filter then at most five rows |
| `print_stats(0.1)` | Restrict to approximately the first 10% of rows, not 10% of time |
| `print_callers('parse_value')` | Determine which functions invoke this function |
| `print_callees('parse_value')` | Find functions invoked by this function |

Restrictions operate in order; `print_stats(5, 'bench_target.py')` can produce a different result. `strip_dirs()` shortens paths for presentation but mutates the statistics and can merge functions that become indistinguishable. Keep a separate full-path `Stats` instance when identity matters. `Stats.add()` merges aggregates; do not interpret totals from multiple runs or workers as one wall-clock duration. `Stats.get_stats_profile()` provides structured records for simple reporting, but function-name keys and rounding can make it unsuitable as a lossless representation. `Stats` accepts a trusted profile filename or a `Profile` object. Errors such as missing files, incompatible data and permission failures require diagnosis, not silent substitution.

## 5. Guided lab A — build a reproducible parser workload

**Difficulty:** beginner → intermediate. **Objective:** establish an equivalent workload and expose one avoidable operation. **Execution:** single process, single thread; no network, no external file input. The tuple of short JSON records is generated in memory; this isolates parser/validation work rather than disk performance. The later module project handles streamed file input, memory limits and invalid line handling in greater depth.

### 5.1 Safety and setup

Create a new, empty practice directory outside the curriculum repository (e.g., `profile-lab` under your own home folder). Open a terminal there. Use a local CPython 3.13 environment; if your system uses `python3` or `py -3.13`, substitute that consistently. Run:

```shell
python --version
python -c "import sys, platform, os, sysconfig; print(sys.version, sys.implementation.name, platform.platform(), os.cpu_count(), os.process_cpu_count(), sysconfig.get_config_var('Py_GIL_DISABLED'), getattr(sys, '_is_gil_enabled', lambda: 'unknown')())"
python -m cProfile -h
```

Run only your own synthetic program under your own user account. No administrator privileges or permission changes. Cap at 20,000 generated records per invocation, 20 rounds for optional sampling, each record at 128 characters, no child workers (except the optional profiler launching one target), no network calls. Generated strings are small; budget 128 MiB of free RAM for the local lab and 20 MiB for artifacts (planning allowances, not measured hard limits). Use one command at a time. Stop if a command runs longer than 30 seconds, memory/storage grows unexpectedly or your machine becomes unresponsive. Use Ctrl+C; if needed terminate only the owned lab process using your operating-system tooling. Inspect the directory after an interrupted profile; incomplete files are not evidence. Use fresh artifact names or intentionally overwrite only your own files. Do not run this against production data, customer logs, credentials or sensitive paths; profiles may reveal source filenames and function names. Close tools and remove only your own temporary scripts/artifacts when finished, after retaining necessary evidence.

### 5.2 Contract and decomposition

Input is a tuple of text records; each must decode to a JSON object with the sole key `value`, exact integer type (not Boolean), and value 0–100 inclusive. This is a synthetic Python decoder contract, not a full external JSON ingestion security policy: the standard decoder's last-value behavior for duplicate keys is intentionally preserved in this exercise; stricter duplicate-key policy would be a separate requirement. Invalid records raise `ValueError` (including `JSONDecodeError`); no partial aggregate is returned. Empty input returns `(0, 0)`. The functions are pure with respect to caller data; no shared mutation. Only generated input is used at scale; the per-record length check is not a guarantee about arbitrary preallocated input or whole-process memory.

Output is `(record_count, integer_sum)`. Each record is independent. Baseline validates and parses again to obtain the value; candidate reuses the already validated value. Both have O(n) time for bounded-length records and O(1) extra aggregation state beyond the input and bounded temporary decoded objects; the input tuple itself is O(n). More generally parsing cost depends on total input characters. The candidate changes the constant factor, not the asymptotic complexity. Never claim a 2x speedup merely because calls halve.

Predict the output for records 0, 1, 2. For 20,000 records, the generated values repeat 0–100. There are 198 complete cycles and two values (0, 1), so the expected sum is `198 * 5050 + 1 = 999901`.

**Save as `bench_target.py` in your temporary practice directory.**

```python
import argparse
import json

MAX_RECORDS = 20_000
MAX_CHARS = 128
MAX_ROUNDS = 20


def parse_value(line: str) -> int:
    if not isinstance(line, str) or len(line) > MAX_CHARS:
        raise ValueError('record must be text of at most 128 characters')
    record = json.loads(line)
    if type(record) is not dict or set(record) != {'value'}:
        raise ValueError('expected an object with only the value field')
    value = record['value']
    if type(value) is not int or not 0 <= value <= 100:
        raise ValueError('value must be an integer from 0 to 100')
    return value


def baseline(lines: tuple[str, ...]) -> tuple[int, int]:
    total = 0
    for line in lines:
        parse_value(line)  # validation; result needlessly discarded
        total += parse_value(line)
    return len(lines), total


def candidate(lines: tuple[str, ...]) -> tuple[int, int]:
    total = 0
    for line in lines:
        total += parse_value(line)
    return len(lines), total


def make_lines(n: int) -> tuple[str, ...]:
    if type(n) is not int or not 0 <= n <= MAX_RECORDS:
        raise ValueError('invalid record count')
    return tuple(f'{{"value":{i % 101}}}' for i in range(n))


def expected(n: int) -> tuple[int, int]:
    cycles, remainder = divmod(n, 101)
    return n, cycles * 5050 + remainder * (remainder - 1) // 2


def main() -> None:
    parser = argparse.ArgumentParser()
    parser.add_argument('--mode', choices=('baseline', 'candidate'), default='baseline')
    parser.add_argument('--n', type=int, default=MAX_RECORDS)
    parser.add_argument('--rounds', type=int, default=1)
    args = parser.parse_args()
    if not 0 <= args.n <= MAX_RECORDS or not 1 <= args.rounds <= MAX_ROUNDS:
        parser.error('n must be 0..20000 and rounds 1..20')
    lines = make_lines(args.n)
    work = baseline if args.mode == 'baseline' else candidate
    for _ in range(args.rounds):
        result = work(lines)
        if result != expected(args.n):
            raise RuntimeError('incorrect result')
    print(result)


if __name__ == '__main__':
    main()
```

### 5.3 Walkthrough and functional verification

`make_lines` builds a deterministic tuple; `parse_value` checks size/type, decodes and validates; `baseline` discards the first return, then calls again; `candidate` calls only once. `expected` computes the mathematical reference without JSON parsing. The main guard avoids running the workload when imported by tests or profiling scripts. `argparse` restricts mode and explicit input bounds. For a valid record, the same parser is deterministic; for an invalid record, both fail at the first validation. The optimization does not remove validation.

Before running any profile, create and run the tests. They check both implementations, a separately computed reference, edge cases, invalid data and configuration bounds. Assertions are test checks, not production input validation.

**Save as `test_parser.py` in your temporary practice directory.**

```python
import unittest
from bench_target import baseline, candidate, make_lines, expected


class ParserTests(unittest.TestCase):
    def test_valid(self):
        for work in (baseline, candidate):
            for lines, want in [((), (0, 0)), (('{"value":0}', '{"value":100}', '{"value":4}'), (3, 104)), (('{"value":1,"value":2}',), (1, 2))]:
                with self.subTest(work=work.__name__, lines=lines):
                    self.assertEqual(work(lines), want)

    def test_invalid(self):
        for work in (baseline, candidate):
            for bad in ('{', '{}', '[]', '{"value":true}', '{"value":1.0}', '{"value":-1}', '{"value":101}', '{"value":1,"extra":0}', ' ' * 129, 42):
                with self.subTest(work=work.__name__, bad=bad):
                    with self.assertRaises(ValueError):
                        work(('{"value":3}', bad))

    def test_generated(self):
        for n in (0, 1, 101, 102, 20_000):
            lines = make_lines(n)
            self.assertEqual(expected(n), (n, sum(i % 101 for i in range(n))))
            for work in (baseline, candidate):
                self.assertEqual(work(lines), expected(n))

    def test_bounds(self):
        for n in (-1, 20_001, True):
            with self.assertRaises(ValueError):
                make_lines(n)


if __name__ == '__main__':
    unittest.main()
```

```shell
python -m unittest -v
python bench_target.py --mode baseline
python bench_target.py --mode candidate
```

Expected: four test methods pass (with multiple subtests), each default script prints `(20000, 999901)`. Times vary. Try `python bench_target.py --n 20001` in the local lab; expect a nonzero exit with an argument error. If either result differs, stop and diagnose before measuring. Do not weaken the tests.

## 6. Guided lab B — capture and inspect deterministic profiles

**Difficulty:** intermediate. **Objective:** distinguish CLI startup-inclusive profiling from a selected function and identify the three leading relevant functions. **Inputs:** the same fixed data and semantics as lab A. **Safety/bounds:** §5.1. The profiler writes only local owned artifacts. Run separate profile and timing passes.

### 6.1 Whole program

```shell
python -m cProfile -o parser.prof bench_target.py
python -m cProfile -s cumulative bench_target.py
python -m cProfile -o module.prof -m bench_target
python -m pstats parser.prof
```

At the `pstats` prompt, type `sort cumulative`, `stats 15`, `callers parse_value`, `callees parse_value`, then `quit`. `-o` saves instead of printing the report; `-s` selects printed ordering when no `-o` is supplied. `-m bench_target` profiles module execution in an importable directory. Whole-program capture includes initialization/imports, input creation, argument parsing, workload and printing; some profiler setup is outside the scope. Use this view for script-level questions. Saving a file can overwrite a same-named artifact.

### 6.2 Function-scoped profiling

`Profile.runcall(func, *args, **kwargs)` calls the callable, returns its result, and stops profiling even when the callable raises. `Profile.enable()`/`disable()` allow manual boundaries; use `try/finally` to ensure disable. `Profile` also supports a context manager for a controlled region. `dump_stats(path)` serializes accumulated data; `print_stats(sort=...)` prints a report. Use a fresh object per comparison; reusing a profile can aggregate earlier activity. `subcalls` and `builtins` configuration can change captured call relationships/details; leave defaults in this lab. `cProfile.run` and `runctx` evaluate code strings and are suitable only for trusted fixed statements, never untrusted user input; prefer `runcall` for normal function code.

The following script creates identical inputs once and profiles each implementation separately, excluding input generation and correctness checks from the profiled region.

**Save as `profile_function.py` in your temporary practice directory.**

```python
import cProfile
from bench_target import baseline, candidate, make_lines, expected


def main() -> None:
    lines = make_lines(20_000)
    for work in (baseline, candidate):
        profiler = cProfile.Profile()
        result = profiler.runcall(work, lines)
        if result != expected(len(lines)):
            raise RuntimeError('incorrect result')
        profiler.dump_stats(f'{work.__name__}.prof')
        print(work.__name__, result)


if __name__ == '__main__':
    main()
```

**Save as `inspect_profile.py` in your temporary practice directory.**

```python
import pstats
from pstats import SortKey


def main() -> None:
    for name in ('baseline', 'candidate'):
        print(f'\n--- {name}: cumulative ---')
        pstats.Stats(f'{name}.prof').strip_dirs().sort_stats(SortKey.CUMULATIVE).print_stats(15)
        stats = pstats.Stats(f'{name}.prof').sort_stats(SortKey.TIME)
        stats.print_stats(8)
        stats.sort_stats(SortKey.CALLS).print_stats('bench_target.py', 5)
        stats.print_callers('parse_value')
        stats.print_callees('parse_value')


if __name__ == '__main__':
    main()
```

```shell
python profile_function.py
python inspect_profile.py
```

Read each report in three passes: (1) cumulative path, (2) self-time, (3) call counts and edges. In the baseline, `baseline` is the top inclusive application root; `parse_value` and `loads` are frequent and expensive inclusive paths; `decode` can rank highly in self time. Confirm via `print_callers` that `baseline` calls `parse_value` and `print_callees` that `parse_value` invokes `loads`. In `cProfile` caller/callee output the columns describe calls and time attributed to the particular relationship; follow the arrow and heading rather than treating each row as the entire function total. The expected parse count falls from 40,000 to 20,000. The complete CLI report contains additional startup entries, so do not compare it directly with the function-only profile. Actual ordering/times can differ from this example.

### 6.3 Observed profile specimen

The following selected rows come from an executed function-scoped run on Linux CPython 3.13.5; they are not promised learner outputs. Time is rounded as printed. Full reports may contain additional rows.

**baseline**

```text
         520003 function calls in 0.232 seconds
   ncalls  tottime  percall  cumtime  percall filename:lineno(function)
        1    0.011    0.011    0.232    0.232 bench_target.py:21(baseline)
    40000    0.051    0.000    0.221    0.000 bench_target.py:9(parse_value)
    40000    0.031    0.000    0.161    0.000 __init__.py:299(loads)
    40000    0.058    0.000    0.120    0.000 decoder.py:340(decode)
         520003 function calls in 0.232 seconds
```

**candidate**

```text
         260003 function calls in 0.115 seconds
   ncalls  tottime  percall  cumtime  percall filename:lineno(function)
        1    0.006    0.006    0.115    0.115 bench_target.py:29(candidate)
    20000    0.026    0.000    0.109    0.000 bench_target.py:9(parse_value)
    20000    0.015    0.000    0.078    0.000 __init__.py:299(loads)
    20000    0.027    0.000    0.058    0.000 decoder.py:340(decode)
         260003 function calls in 0.115 seconds
```

This is an example of why we look at paths, not simply the largest number. `baseline` includes its children. The repeated parse path is a changeable cause: one parse is sufficient under the contract. Do not add all cumulative rows or conclude that the profile alone establishes a speedup. Profiling perturbs both programs and the baseline generates more instrumentation events.

### 6.4 Clock and recursion experiment

**Objective:** see elapsed vs CPU timing and recursion counts. **Difficulty:** intermediate. **Limits:** one thread, one 40 ms sleep per configuration, recursion depth four. `thread_time` must be supported; if unavailable, use the default clock and separately compare `perf_counter` and `process_time` around a sleep on an otherwise idle single-threaded process; mark thread-clock experiment untested. Avoid using sleep as a CPU benchmark.

**Save as `clock_demo.py` in your temporary practice directory.**

```python
import cProfile
import pstats
import time


def pause() -> None:
    time.sleep(0.04)


def descend(n: int) -> int:
    return 1 if n == 0 else 1 + descend(n - 1)


def main() -> None:
    for label, profiler in [('default', cProfile.Profile()), ('thread CPU', cProfile.Profile(time.thread_time))]:
        print(label)
        profiler.runcall(pause)
        pstats.Stats(profiler).sort_stats('cumulative').print_stats(5)
    profiler = cProfile.Profile()
    result = profiler.runcall(descend, 3)
    if result != 4:
        raise RuntimeError('wrong result')
    pstats.Stats(profiler).print_stats('descend')


if __name__ == '__main__':
    main()
```

```shell
python clock_demo.py
```

Expected observations: the default-clock profile attributes approximately 0.04 s to sleep (possibly longer due to scheduling); the thread CPU clock shows much less, potentially rounded to 0.000 s. `descend(3)` has four invocations of the same function and one primitive call, so `4/1`. In the executed specimen these exact count and qualitative timing observations occurred. A timer error or unavailable clock is a compatibility issue, not proof that the clocks are equivalent. The recursive call count does not imply four independent top-level invocations.

## 7. Call graphs and stack interpretation

A **call graph** is a directed network of functions and observed caller → callee edges. It can have multiple incoming edges and cycles (recursion). A **call tree** expands paths by calling context. A **call stack** is one active nested path at an instant. A flat report aggregates by function and loses ordering and full path context. Pairwise caller/callee edges do not generally contain enough information to uniquely reconstruct every complete stack or its chronology, particularly with shared callees and recursion.

```text
baseline (1)
    │ 40,000 calls
    ▼
parse_value
    ├──► json.loads
    │       └──► JSONDecoder.decode
    └──► len / other observed helpers
```

This is a simplified call-graph view of the guided workload, not a sampled stack visualization. Functions sharing a name may still have distinct source identities. A call-graph viewer can help explore relationships from compatible deterministic profile files, but its node/edge encoding differs from a flame graph. Use `pstats` for this lab; no extra viewer is required.

## 8. Flame graphs — understand the visualization, not just the tool

A conventional flame graph aggregates stack paths and assigns horizontal width according to a selected weight. For CPU sampling, weights are typically counts of collected on-CPU (or selected active) stacks. For an elapsed-time or allocation flame graph, the width can mean a different metric. Always read the legend, collection mode, units, sample count and scope. The vertical hierarchy expresses nested calls, not seconds; bottom is root, upper frames are deeper calls. Wide frames are expensive in the selected inclusive metric; wide *exposed top segments* often indicate substantial exclusive stack weight. Horizontal position groups matching paths, not chronological order. Colors can encode categories or merely distinguish frames; do not infer temperature or urgency without a legend.

**Illustrative synthetic example** (not measured): 100 equal-weight stack observations, with 60 ending in `decode`, 25 ending in `validate`, 15 ending in `emit`.

```text
[        decode        ][validate]
[           parse (85)           ][emit]
[              main (100)              ]
```

Each text row is schematic; the 24/10/6 character segments approximate 60/25/15 samples. The exact widths and hierarchy are defined by the following stack-weight ledger:

```text
main;parse;decode 60
main;parse;validate 25
main;emit 15
```

`parse` appears in 85% of samples, `decode` in 60%, `validate` in 25%, `emit` in 15%; the root has 100%. Adding inclusive frame percentages double-counts paths. A large width does not establish high per-call cost or call count. A flame chart, in contrast, may arrange events in time order; do not apply that interpretation to an ordinary aggregated flame graph. Inverted icicle layouts reverse vertical orientation without changing the underlying stack relationship.

### 8.1 Optional real sampling preview

The `py-spy` tool can generate an actual sampled flame graph (SVG) directly from an owned target process. It does not convert the `.prof` from this lesson. Installation, sample modes, OS permissions and accuracy are covered systematically in File 02. If a compatible, trusted `py-spy` is already installed in an authorized isolated environment, record the installed version and help, then run:

```shell
py-spy --version
py-spy record --help
py-spy record -o parser.svg -- python bench_target.py --rounds 20
```

Use the same interpreter command as your lab. It launches a finite target that repeats the same bounded input. Default sample mode is tool/version dependent; inspect help and record the mode/rate. This longer sampling run is not equivalent to the single function-profile invocation; compare broad paths, not raw durations/counts. If samples are too few, report that limitation rather than increasing the workload beyond limits. Open the locally generated trusted SVG in a browser; inspect root-to-leaf paths and hover labels where supported. Identify the widest relevant inclusive frame and one broad leaf, and compare with the deterministic profile. A default active-stack selection is not a precise hardware CPU-cycle measurement. If installation/permissions/compatibility prevent collection, do not escalate privileges or weaken host protections. Use the illustrative ledger and mark real sampling practice pending until File 02. The preview command is optional here; it is not part of the standard-library execution results.

Another valid visualization route is a stack-folding tool followed by a flame-graph renderer such as Brendan Gregg's FlameGraph. It needs full stack paths and weights in a supported folded format. A `.prof` file is not such input; blindly relabeling it `.svg`, or reconstructing arbitrary call paths from flat totals, is incorrect. A deterministic call graph can be rendered by a compatible viewer instead, but that is not a sampled flame graph. No conversion is required in this lesson.

## 9. Guided lab C — validate the performance hypothesis separately

**Difficulty:** intermediate. **Objective:** test whether one fewer validation/decode operation lowers elapsed time without changing behavior. **Preconditions:** lab A passes for both implementations; lab B profiles captured. **Method:** fixed tuple, one warm-up per implementation, seven paired runs with deterministic shuffled within-pair order, same process/environment, `perf_counter` around only the processing call, equality checks outside the timed region. No profiler or memory tracing enabled. Record all samples, median and range. This is a parser-stage benchmark, not full production load testing or the formal regression methodology of Files 03 and 10.

**Save as `benchmark.py` in your temporary practice directory.**

```python
import random
import statistics
import time
from bench_target import baseline, candidate, make_lines, expected


def main() -> None:
    lines = make_lines(20_000)
    want = expected(len(lines))
    functions = [baseline, candidate]
    samples = {work.__name__: [] for work in functions}
    for work in functions:
        if work(lines) != want:
            raise RuntimeError('warm-up result mismatch')
    rng = random.Random(42)
    for _ in range(7):
        order = functions.copy()
        rng.shuffle(order)
        for work in order:
            start = time.perf_counter()
            result = work(lines)
            elapsed = time.perf_counter() - start
            if result != want:
                raise RuntimeError('incorrect result')
            samples[work.__name__].append(elapsed)
        print('pair order:', ', '.join(work.__name__ for work in order))
    for name, times in samples.items():
        print(name, 'seconds:', ' '.join(f'{t:.9f}' for t in times))
        print('median/min/max:', *(f'{t:.9f}' for t in (statistics.median(times), min(times), max(times))))
    b, c = (statistics.median(samples[name]) for name in ('baseline', 'candidate'))
    print(f'speedup={b/c:.3f}x; elapsed reduction={(b-c)/b*100:.2f}%')


if __name__ == '__main__':
    main()
```

```shell
python -m unittest -v
python benchmark.py
```

**Observed example** (seconds; one environment, not universal performance claims):

```text
pair order: candidate, baseline
pair order: candidate, baseline
pair order: baseline, candidate
pair order: candidate, baseline
pair order: candidate, baseline
pair order: candidate, baseline
pair order: candidate, baseline
baseline seconds: 0.072110908 0.074318629 0.060497840 0.067442947 0.072961172 0.060820523 0.064025737
median/min/max: 0.067442947 0.060497840 0.074318629
candidate seconds: 0.028837407 0.032175146 0.028710591 0.027839145 0.029531707 0.038592018 0.029516373
median/min/max: 0.029516373 0.027839145 0.038592018
speedup=2.285x; elapsed reduction=56.24%
```

For median times B and C: speedup = B/C; elapsed reduction = (B−C)/B × 100%. Throughput for a defined batch is N/elapsed seconds; it is not an independent latency percentile. In this executed specimen the candidate's median was lower and both outputs were equal. The profile supports the mechanism (fewer parse calls); the benchmark supports an observed elapsed improvement for this bounded workload. The size distribution is synthetic and narrow; no inference about file I/O, network latency, tail latency, native libraries, memory savings or production throughput is justified. Seven runs are exploratory, not a statistical guarantee; CPU frequency, contention and cache were not controlled. If your measurements overlap substantially, repeat under comparable conditions and report inconclusive if needed. Keep the raw numbers even if the candidate is slower. The benchmark is not a unit test with hardcoded timing assertions.

**Acceptance for labs A–C:** all tests pass; expected aggregate retained; exact relevant call counts explained; at least three functions interpreted by self/inclusive/calls; before/after profile files saved privately; seven unprofiled samples per mode recorded; reasoning and limitations documented. If a test fails, do not accept the candidate even if faster. If profile or timing results are unexpected, investigate before recording a decision.

## 10. Engineering diagnosis and trade-offs

| Symptom | Possible cause and next action |
|---|---|
| High cumulative time, low self time | Inspect children and call paths; orchestration may not be slow itself. |
| High self time, modest call count | Investigate expensive computation, native work or waiting under the chosen clock. |
| Tiny average time, huge call count | Look for repeated work, unnecessary conversions or batching opportunities; verify semantics. |
| Sleep or socket call dominates elapsed profile | Compare thread CPU time and external dependency latency; CPU optimization may not help. |
| Profile dominated by imports | Decide whether cold startup is the actual target; use function scope for steady-state work. |
| Missing worker activity | Inspect correct owned thread/process separately; don't claim whole service coverage. |
| `.prof` missing/corrupt | Verify successful target exit, working directory, output permissions and compatible runtime; recapture locally. |
| Apparently identical function names | Use unstripped paths and line numbers; do not merge accidentally. |
| Profile faster/slower than benchmark | Different instrumentation overhead and scope; use unprofiled comparisons. |
| Flame graph lacks expected short function | Too few samples, mode excludes waiting, or function is short; deterministic counts may answer better. |

Choose the simplest justified change. Removing pure duplicate work is maintainable; changing algorithms may yield larger gains when complexity dominates. Caching can add memory and invalidation hazards; parallelism can add scheduling/serialization overhead; native code can introduce ABI and lifetime risks. None is an automatic solution. Measure the actual bottleneck and record a rejection decision when the result is inconclusive or complexity is unjustified.

### Industry applications and boundaries

- Software/backend: locate repeated serialization in a local request handler; measure the end-to-end request separately.
- Data engineering: distinguish repeated JSON decoding from input/output waits in ETL; use separate memory profiling for retained records.
- ML/MLOps: investigate CPU preprocessing and feature validation before model inference; GPU kernels and distributed training require specialized tools.
- Generative/agentic AI: inspect local tokenization, request preparation, tool-result transformation and repeated schema validation. A remote model API's wait is not local CPU compute; token billing requires separate usage telemetry.
- SRE/platform/AI infrastructure: profile authorized staging replicas or controlled canaries with overhead and data-handling budgets, not arbitrary live workloads. Combine service metrics, resource limits and representative end-to-end benchmarks before capacity or cost decisions. Lower local CPU cost does not guarantee lower cloud bills or token spend.

## 11. Independent practice (solutions intentionally withheld)

All exercises use the same local safety and cleanup policy (§5.1); no network, no new workers or external data, keep record counts and repetitions within lab bounds. Create temporary scripts only, not new curriculum folders. First predict; use genuine tests, record errors and fix them; do not ask AI to implement the solution before attempting it.

### Exercise 1 — profile interpretation (foundation)

Given your own `baseline.prof`, select the three leading application-relevant paths by cumulative time and three by self time, then rank by calls. Explain why the lists differ and identify one caller and one callee. Repeat without `strip_dirs`. **Deliverable:** a table of identity, total/primitive calls, self time, inclusive time, and hypothesis. **Acceptance:** correct units, no nested time addition, correct edge direction, and the original data retained. Hint: sort separately; read the column heading and function identity.

### Exercise 2 — controlled failure and diagnosis (intermediate)

Extend the test suite with a malformed record after several valid records and a valid maximum-length padded JSON record (exactly 128 characters), then a 129-character record. Profile a deliberately invalid invocation using a safely owned profiler; catch the expected error only at the boundary and ensure the profiler is disabled even on failure. **Deliverables:** tests, failure observation, cleanup evidence and explanation of why the partial profile is not comparable to a successful run. **Acceptance:** exact expected error behavior and no partial result; unchanged baseline/candidate valid output. Hint: compare boundary length before decoding; use `try/finally` or `runcall`.

### Exercise 3 — profile-driven alternative (intermediate/advanced)

Implement a fresh equivalent parser aggregate starting from the contract, not from copying the candidate. Introduce one *different* controlled hypothesis, e.g. reduce overhead in the aggregation path without weakening validation. Use workloads of 100, 2,000 and 20,000 records; keep identical tuples and expected results per size. Before measuring, specify which metric should change and why. Capture profiles separately, run seven unprofiled pairs per size and test the same invalid cases. **Deliverable:** code, tests, raw profiles, all timings, median/range, and a short accept/reject decision including memory/readability implications (unmeasured memory effects labelled as hypotheses). **Acceptance:** correctness preserved, no cherry-picking, bounded execution, and reasoned decision even if no improvement. Hints: first inspect the top self-time and call counts; test one change; preserve validation and output ordering/semantics.

### Mini engineering task — preprocessing incident investigation

A synthetic offline ML ingestion stage must validate and sum a batch without duplicate work. Define the metric boundary and a target based on your own measured baseline (not an arbitrary universal threshold). Draw the call path, identify what data should not be retained in an artifact, run an independent optimization and document an ADR with alternatives, evidence, limitations and rollback condition. Supply a test that would catch a candidate that skips validation. **Acceptance:** explicit objective, reproducible workload, unchanged valid and invalid contracts, before/after profiles, independent timings, and defense without AI. This is an integrated lesson exercise, not a replacement for the module's streaming-parser project.

## 12. Knowledge assessment and mastery gate

Answer without consulting the worked example, then compare against the concepts in this lesson:

1. Why can a function with low exclusive time have high inclusive time?
2. What does `8/2` mean in `ncalls`, and which denominator is used for each `percall`?
3. How can a sleeping function dominate a default-clock profile but consume almost no CPU?
4. Why does profiling distort a performance comparison between a call-heavy implementation and a native-backed implementation?
5. Why does sorting by call count identify a different optimization opportunity from sorting by self time?
6. How do call graphs, call stacks and flame graphs differ?
7. What does an inclusive width of 65% mean in a 200-sample CPU flame graph? Does it imply 130 function calls or 65% of request wall time?
8. What does a `0.000` time column establish? What does it not establish?
9. Why can a profile from the main thread miss worker activity?
10. What evidence would make you reject an optimization that reduces call counts?
11. How would you detect an AI-generated candidate that skips validation or changes the workload?
12. Why must a `.prof` file not be treated as an exact stack timeline or an SVG?

### Evidence template (fill with your own observations)

| Field | Learner entry |
|---|---|
| Date, Python version/build, GIL status, OS/architecture | |
| CPU model/logical CPUs/available quota, RAM, environment | |
| Workload size, generation formula, mode, rounds, result | |
| Profile command, timer, scope, raw filename and report | |
| Top three functions and caller/callee interpretation | |
| Baseline/candidate code revision and functional test result | |
| Warm-ups, repeat order, all unprofiled samples, units | |
| Median, range, speedup, objective and decision | |
| Failures, cleanup, limitations, untested platforms | |
| Optional sampling version/mode/rate/artifact or pending reason | |
| Independent modification and explanation | |

**Mastery criteria:** explain the terminology and timing math without assistance; run and interpret both profile scopes; preserve raw evidence; independently implement a change and demonstrate valid/invalid correctness; compare unprofiled results fairly; explain graph width and hierarchy using a stack ledger; identify at least three limitations; document a justified decision and safe cleanup. Actual sampled graph generation can be completed in File 02 if the preview tool is unavailable; mark that competence pending. Do not claim it has been demonstrated from an illustration. Before trusting AI code, independently review every material change, preserve test cases and add a holdout test; reject any altered benchmark input, missing validation or cherry-picked measurement. Re-run from a clean local directory and explain the result without AI.

## 13. Next lesson and scope boundary

Continue only when your prerequisite and mastery checks are satisfied: `02-sampling-profilers-with-py-spy.md` (sampling, tool permissions and real stack visualization). Then File 03 develops microbenchmark methodology and File 10 formalizes end-to-end baselines and performance regression. Memory tracing, GC tuning, streaming trade-offs, CPython idioms and native integration belong to later lessons. The streaming-parser project reuses the profile → hypothesis → correctness → independent benchmark workflow with bounded file processing.

