# 02 — Sampling profilers with py-spy

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C06-Concurrency, Parallelism and Performance Engineering/`  
**Module:** `21-Profiling-Memory-and-Runtime-Performance/`  
**Subcategory:** `SC01-CPU-Profiling-Benchmarks-and-Regression-Measurement/`  
**Position:** category 23/37; module 02/16. **Baseline:** conventional CPython 3.13; py-spy 0.4.1 as a reproducible teaching pin (not a claim about the newest release). **Suggested study:** 3–4 hours, excluding prerequisite remediation.

## 1. Purpose, prerequisites and outcomes

In File 01 you instrumented function calls with `cProfile` and interpreted `pstats`. This lesson teaches a different way to observe an execution: periodically look at its call stacks. This is particularly useful when a worker is already running, the slow path is not yet known, or instrumentation would distort behavior. You will learn to use py-spy, judge the evidence it produces, and confirm a change with a separate benchmark. The aim is diagnosis, not merely generating an attractive SVG.

Prerequisite revision:

| Required knowledge | Self-check and remediation |
|---|---|
| Module 21 File 01 | Explain self time, cumulative time and why a `.prof` file is not a collection of sampled stacks. Recreate the `bench_target.py` parser and tests from that lesson. |
| Computer Fundamentals: OS process management | Identify a process, PID, thread, address space, OS scheduler and permission boundary. Explain why processes cannot freely read each other's memory. |
| Module 19 Files 01, 02, 14 and worker topics | Explain CPU vs I/O waiting; distinguish concurrent threads and simultaneous computation; explain GIL and process isolation. |
| Modules 07, 08, 09, 14 and 20 | Run a CLI in a virtual environment; verify outputs and error cases; distinguish monotonic elapsed time from process CPU time. |

If you cannot answer a check, revisit the owning lesson before running the exercises. Formal prior-file approval and learner completion are separate; do not assume either from the existence of a file.

By the end you should be able to choose between deterministic and sampled observation; explain how an external stack sampler interacts with CPython and the OS; install a compatible profiler safely; record and interpret a flame graph and raw stack weights; identify mode, denominator and uncertainty; diagnose permission and sample-quality failures; compare a CPU and mixed workload; verify a hypothesis with correctness tests and repeated unprofiled measurements; and defend the result independently.

Study order: read §§2–5, predict results, perform setup and guided labs (§§6–10), then complete independent tasks and mastery verification (§§11–12). No paid service or GPU is required.

## 2. From call events to sampled stacks

Imagine a warehouse supervisor who wants to know where work is delayed. Recording every entry and exit of every worker resembles instrumentation; checking which station each worker occupies at intervals resembles sampling. Neither alone proves what would improve total delivery time.

| Term | Meaning |
|---|---|
| Stack frame | Execution context for a function invocation, containing information needed to execute or resume it. |
| Call stack | Active chain of nested function invocations for an execution thread, not a list of all past invocations. |
| Sampling profiler | A profiler that observes execution at selected instants rather than recording every call event. |
| Sample | An observation of a stack, usually associated with a thread and a capture interval. A sampling tick can yield zero, one or several retained thread stacks. |
| Frequency | Requested observation ticks per second, in Hz. Actual capture cadence may differ. |
| Hot path | A frequently observed stack prefix or a path with substantial selected weight; a candidate for investigation. |
| Inclusive weight | Observations containing a particular frame in its particular call-tree context, including deeper frames. |
| Leaf/self weight | Observations ending at that frame in the recorded stack. It is not exact exclusive CPU time, particularly when native frames are missing. |
| Flame graph | Hierarchical aggregation of stack weights; width expresses the selected weight, not chronology. |

### 2.1 Deterministic versus statistical observation

A deterministic profiler hooks relevant call and return events and accumulates counts and durations. It can show a small function called 100,000 times even if each call is too short for a sampling profiler to observe reliably. It is not a complete instruction trace; clocks, native boundaries, profiling scope and instrumentation overhead matter.

A sampling profiler observes a stack at a point in time. Longer-lived paths are more likely to appear than fleeting ones under representative sampling. A small function may be absent because it was missed, not because it was never called. A repeated stack is not evidence of repeated invocation: one long invocation can generate many samples.

```text
Illustrative timeline: one thread, three observations
elapsed time --->
main       [=============================================]
parse      [==========]             [============]
validate              [===]
wait                     [==========]
observed       ^                ^           ^
stack          main/parse       main/wait   main/parse
```

If waiting stacks are filtered, only two observations survive. In this example parse occupies two of three all-stack samples or both retained active samples. Neither fraction establishes exact CPU usage. The timeline explains how observations are taken; an aggregated flame graph is a different view.

| Question | Prefer | Reason and limitation |
|---|---|---|
| How many calls to a Python function? | cProfile | Counts within the profiled scope; instrumentation can distort time. |
| Where does an existing worker usually execute? | py-spy, if authorized | No in-process instrumentation required, but compatible runtime and process access needed. |
| Is a thread currently blocked? | A stack snapshot and repeated observations | A single snapshot is not a diagnosis of deadlock. |
| How much faster is a changed program? | Unprofiled benchmark | Compare identical behavior and workload; separate from either profiler. |
| Which line or native kernel is slow? | Targeted line/native/system profiler when justified | Python stacks alone cannot answer every question. |

### 2.2 Sampling arithmetic and uncertainty

For a requested rate `r` Hz and duration `T` seconds, idealized ticks = `r * T`. At 100 Hz over 10 seconds, the nominal tick interval is 10 ms and the target is 1,000 ticks. With one eligible thread and no missed observations, 600 stacks containing a path correspond to 60% of the selected sample population. With multiple eligible threads the stack count can exceed tick count, and with filtering or missed reads it may be smaller. Do not multiply the percentage by wall time for a multi-thread or filtered profile as if it were exact CPU time.

For an ideal independent random sample, estimated proportion `p = k/N`; approximate standard error `sqrt(p * (1-p) / N)`. With k=60 of N=100, p=0.60 and standard error ≈0.049 (4.9 percentage points). With k=600 of N=1,000, standard error ≈0.0155. These are teaching calculations under assumptions, not confidence claims about actual py-spy runs. Samples from adjacent ticks may be correlated, load may change, a periodic workload may align with sampling, and filters may select an unrepresentative population. Increasing rate cannot repair systematic bias. Prefer repeated captures over different representative windows and inspect sample counts, dropped/error observations, and workload state.

A short function lasting 1 ms can run entirely between 10 ms ticks. A frequent short function can still accumulate many observations across repeated calls. Never derive invocation counts from sample counts. A function may be expensive because it runs often, runs long, invokes expensive children, or waits; distinguish these hypotheses.

## 3. How py-spy works internally

py-spy is a separate executable written in Rust. It examines a compatible target process through OS-authorized cross-process memory access rather than injecting a Python callback into every function call. It reconstructs interpreter stacks from runtime state. Conceptually:

```text
 target Python process                  profiler process
 +-----------------------+              +-----------------------+
 | interpreter state     |<-- OS read --| request sample        |
 | thread state(s)       |              | identify runtime      |
 | frame chain(s)        |              | reconstruct stacks   |
 +-----------------------+              | filter and aggregate  |
                                        +-----------+-----------+
                                                    |
                                          SVG / raw / live view
```

The OS mediates reads; separate address spaces do not imply authorization to inspect them. Linux can use `process_vm_readv`; macOS and Windows have their own process-memory facilities. The profiler must locate interpreter state, decode version-specific internal structures and recover frame ancestry. Build layout, architecture, missing symbols and OS policy can make this fail. This is CPython implementation awareness, not a Python language guarantee. Detailed interpreter layouts belong to Module 27.

A typical capture cycle is: choose target, identify interpreter layout, observe thread activity and stack state, collect eligible frames, associate metadata, accumulate equal paths, then render or export. Default sampling may briefly pause the target for consistent reads. External profiling avoids per-call hooks but still consumes resources and can perturb scheduling. Nonblocking mode avoids the usual target pause during sampling but can read inconsistent state and miss or truncate frames. It does not make profiling free or magically accurate.

### 3.1 Operating-system and interpreter compatibility

The upstream v0.4.1 README advertises CPython 2.3–2.7 and 3.3–3.13 on Linux, macOS, Windows and FreeBSD, with platform-dependent feature support. For this lesson only use conventional CPython 3.13; older versions are not recommendations. A wheel that installs on the profiler host does not prove that the target ABI is supported. PyPy, 32-bit Windows, newer runtime layouts, debug builds and optional free-threaded builds must not be presumed supported. Check the pinned release documentation and actual target executable; record unsupported combinations. Native mode also depends on the platform/architecture, build options and symbols (see §5).

The conventional GIL limits simultaneous execution of Python bytecode within the interpreter but does not prevent native extensions from executing outside the GIL. A Python stack can show a caller while a C function is working or waiting. A Python-only sampled stack cannot identify device-side GPU kernels or quantify all native instructions. CPU quota and OS scheduling also influence actual run time. Reuse Module 19's runtime checks; do not generalize to other Python implementations or free-threaded builds.

## 4. Interpreting flame graphs and raw weights

Suppose an invented one-thread capture contains the following *illustrative* complete stack weights:

```text
main;run_workload;baseline;parse_value;loads  55
main;run_workload;baseline;parse_value        20
main;run_workload;baseline                   10
main;run_workload;wait_for_input              15
```

Total = 100 stack observations. With idle inclusion and a simple bottom-up aggregation, root `main` and `run_workload` are both 100%; `baseline` is 85% inclusive, `parse_value` 75% inclusive and 20% leaf, `loads` 55% leaf, `baseline` 10% leaf, wait 15% leaf. These are counts in this invented population, not real py-spy output, not exact function time and not call counts.

```text
                         [ loads 55 ]
                         [ parse_value 75          ]
                         [ baseline 85                   ][ wait 15 ]
                         [ run_workload 100                         ]
                         [ main 100                                 ]
                         root --> deeper callers above
```

The drawing is schematic, not to scale. In a real default flame graph, the parent is below its descendants; its full width includes their weights, and remaining width can represent samples terminating at that parent. Different renderers may invert the vertical direction. The horizontal ordering arranges stack groups for aggregation, not time. Colors normally distinguish frames unless a legend specifies a meaningful encoding. A wide parent may be an orchestration function calling an expensive child. The same function can appear in different branches; distinguish per-context inclusive weights from a flat total. Recursive frames can repeat on a single stack, so blindly summing widths can double count.

Workflow: read the title and mode; record denominator and capture window; find broad root-to-leaf paths; inspect the deepest visible frames; identify a plausible cause, check whether waiting or native work is hidden; repeat and cross-check. Hover or zoom locally in a trusted SVG viewer; use raw text output for accessibility or when graphics cannot be displayed. An SVG created by py-spy directly is a sampled visualization, not a conversion of a cProfile `.prof` file. Raw folded text typically uses semicolon-separated frames plus a trailing weight. Preserve thread/process prefixes when needed. Never simply rename a raw file to `.svg`. A chronological flame chart or trace viewer answers ordering questions; an aggregated flame graph does not.

## 5. Choosing capture modes

Use the pinned command help as the contract; avoid mixing modes initially. These options are py-spy behavior, not Python semantics.

| Mode | Question | Interpretation and limitation |
|---|---|---|
| `record` default | Which eligible Python paths dominate? | The tool tries to exclude idle threads; this is a heuristic active-stack distribution, not precise hardware CPU cycles. |
| `record --idle` | What stacks appear when waiting threads are retained? | Includes recognized idle stacks as well; a wide wait path suggests waiting but does not quantify exact off-CPU time. |
| `record --gil` | Which captured paths hold the GIL? | Selects GIL holders; misses active native work without GIL, and may fail to identify the holder on some builds. Not a GIL contention measurement. |
| `record --native` | What native frames are visible below Python? | Platform-dependent unwinding and symbols. v0.4.1 release notes mention Linux ARM support, and upstream native support tables are architecture-specific. Do not assume macOS/FreeBSD or other architectures support it; test exact environment. Not a GPU profiler. |
| `record --threads` | Which thread context contributes? | Retains thread identity in the profile; aggregation denominator may contain several threads. Verify IDs and compare same filter. |
| `record --subprocesses` | What happens across Python workers? | Tracks descendant Python processes, with process identity in recorded stacks. Does not automatically observe unrelated services. Scope authorization must cover all descendants. |
| `record --nonblocking` | Can normal target pausing be avoided? | Potentially inconsistent snapshots; compare error rate. Optional, not the default for this lab. |
| `top` | What appears hot during live observation? | Refreshing statistical view; not a benchmark or exact count. |
| `dump` | Where are threads at one instant? | Point-in-time stack inspection, not a distribution. Do not enable local-variable output in this course. |

`top` commonly presents own and total sample-derived percentages and GIL/activity indicators; read headers for the installed version. These are not pstats `tottime`/`cumtime` seconds. OS idle-state detection is imperfect, and races around state reads can misclassify threads. A thread waiting on a lock or I/O may be omitted by default; choose idle-inclusive observation and corroborate with OS or application metrics when investigating waits. An asyncio coroutine suspended away from the current executing stack may not appear as a distinct sampled stack; py-spy does not enumerate every logical task or measure remote API latency by itself.

Capture cost generally grows with sampling frequency, number of observed threads/processes, stack depth, unwind cost and output size. Conceptually if S stacks with mean depth D are captured, inspecting their frame chains requires work on the order of S×D (not a promise about py-spy's exact implementation); aggregate memory depends on distinct paths and metadata. Higher sample rate increases opportunity and potential overhead, not automatically accuracy. Use one process and a modest 100 Hz initially; repeat rather than scale indefinitely.

## 6. Guided lab A — safe setup and a controlled target

**Objective:** generate reproducible workload results and prepare a compatible sampler. **Difficulty:** foundation/intermediate. **Inputs:** synthetic JSON records only. **Output contract:** same aggregate for both implementations, optional bounded synthetic wait, elapsed and process CPU times labelled separately. **Prerequisites:** §1 and File 01's `bench_target.py`. **Resources:** local disposable terminal environment, CPython 3.13, one target thread, one profiler process at a time, at most 20,000 records and 40 rounds per invocation, no external workload traffic. Reserve roughly 100 MB free disk for environment and artifacts, stop if memory pressure or excessive disk/CPU use occurs. Each run should finish within a 30-second supervision window on ordinary hardware; this is a stop policy, not a hard Python deadline. Reduce input size on a slow computer; never run indefinitely. Do not run elevated or in a live production service.

Create a new private practice directory outside the curriculum tree. Copy File 01's full `bench_target.py` exactly as given (no `.prof` files needed). Use a fresh virtual environment, without changing your global interpreter. On Linux/macOS with an installed Python 3.13:

```shell
python3.13 -m venv .venv
source .venv/bin/activate
python -VV
python -m pip --version
python -m pip install --only-binary=:all: py-spy==0.4.1
py-spy --version
py-spy --help
py-spy record --help
py-spy top --help
py-spy dump --help
```

On Windows PowerShell, use `py -3.13 -m venv .venv` (if the Python launcher is installed) and call `.\.venv\Scripts\python.exe` / `.\.venv\Scripts\py-spy.exe` directly instead of activation if policy prevents activation. Use that interpreter path and executable in every command; do not weaken script execution policy. If you activate an allowed environment, the generic `python` and `py-spy` commands should resolve to it. Check `where.exe python` / `Get-Command py-spy` (or `command -v` on POSIX). A virtual environment does not grant cross-process permissions.

Install only from your organization's approved index or the official [PyPI release](https://pypi.org/project/py-spy/0.4.1/). For reproducible controlled environments verify the platform wheel's published SHA-256 and retain the pin/hash; never accept an untrusted binary or disable TLS. Upstream also provides [release binaries](https://github.com/benfred/py-spy/releases/tag/v0.4.1), source builds via Cargo and OS package managers; these have differing toolchain/version requirements. This lesson chooses wheels to avoid compiler setup and system installs. If no approved compatible wheel is accessible, do not install arbitrary alternatives. Use the fallback in §8 and mark actual sampling pending. A version pin aids reproducibility; it is not security certification.

Record environment:

```shell
python -c "import sys,sysconfig,platform,os; print(sys.executable,sys.version,platform.platform(),sysconfig.get_config_var('Py_GIL_DISABLED'),getattr(sys,'_is_gil_enabled',lambda:'unknown')(),os.cpu_count(),os.process_cpu_count())"
```

Confirm target runtime, available CPUs, CPU quota if applicable, OS and architecture, installed py-spy version, permissions and disk space. Windows/macOS/Linux behavior is not interchangeable. On restricted macOS, Linux containers, hosted notebooks and managed systems, process access may be blocked. Prefer an authorized isolated local Linux environment and launch mode; do not use sudo, modify ptrace policy, disable SIP, add container capabilities, or attach to another user's service to complete a lesson. If launch is blocked as well, stop and use the fallback.

### 6.1 Implement the bounded workload

This wrapper reuses the validated parser contract rather than re-teaching JSON. File 01 baseline decodes each valid record twice, candidate once. The wrapper repeats a fixed number of passes, optionally sleeps before each pass, and checks each result. Total count and sum accumulate across rounds; no output list grows with rounds. With bounded record size, time is O(n × rounds) and input storage O(n); the aggregate is O(1) beyond input and bounded parse temporaries. Sleep adds delay, not meaningful CPU compute. CLI validates bounds and prints a PID belonging to this disposable target. It has no worker concurrency or external I/O except console output.

**Save as `sample_target.py`:**

```python
import argparse
import os
import time
from bench_target import baseline, candidate, make_lines, expected

MAX_ROUNDS = 40
MAX_RECORDS = 20_000


def run_workload(n: int, rounds: int, mode: str, mixed: bool = False):
    if type(n) is not int or not 0 <= n <= MAX_RECORDS:
        raise ValueError('n must be 0..20000')
    if type(rounds) is not int or not 1 <= rounds <= MAX_ROUNDS:
        raise ValueError('rounds must be 1..40')
    if mode not in ('baseline', 'candidate') or type(mixed) is not bool:
        raise ValueError('invalid mode or mixed flag')
    lines = make_lines(n)
    work = baseline if mode == 'baseline' else candidate
    count = total = 0
    for _ in range(rounds):
        if mixed:
            wait_for_input()
        c, s = work(lines)
        if (c, s) != expected(n):
            raise RuntimeError('incorrect result')
        count += c
        total += s
    return count, total


def wait_for_input():
    time.sleep(0.05)  # synthetic wait, no real network or file access


def main():
    parser = argparse.ArgumentParser()
    parser.add_argument('--n', type=int, default=20_000)
    parser.add_argument('--rounds', type=int, default=40)
    parser.add_argument('--mode', choices=('baseline', 'candidate'), default='baseline')
    parser.add_argument('--mixed', action='store_true')
    args = parser.parse_args()
    if not 0 <= args.n <= MAX_RECORDS or not 1 <= args.rounds <= MAX_ROUNDS:
        parser.error('n must be 0..20000 and rounds 1..40')
    print(f'owned PID: {os.getpid()}', flush=True)
    start, cpu = time.perf_counter(), time.process_time()
    result = run_workload(args.n, args.rounds, args.mode, args.mixed)
    print(f'result={result}; wall={time.perf_counter()-start:.6f}s; '
          f'process_cpu={time.process_time()-cpu:.6f}s')


if __name__ == '__main__':
    main()
```

Walkthrough: `make_lines` generates the input once per invocation; `work` selects the implementation; `wait_for_input` simulates I/O waiting without a real service; every round checks the result, then updates two integers. `perf_counter` measures elapsed duration and `process_time` accumulates process CPU time (not wait duration); the timed scope includes workload generation and checks but not imports or interpreter startup. Under profiling both may be perturbed. At n=3, two rounds should return `(6, 6)`. At 20,000, one pass sums 999,901, hence forty passes return `(800000, 39996040)`. The CLI error path rejects negative or oversized counts before allocating input. An invalid parser record raises `ValueError`; no successful aggregate is emitted from a failing invocation.

### 6.2 Verify correctness before profiling

**Save as `test_sample_target.py`:**

```python
import unittest
from bench_target import baseline, candidate
from sample_target import run_workload


class WorkloadTests(unittest.TestCase):
    def test_exact_results(self):
        for mode in ('baseline', 'candidate'):
            for n, rounds, answer in [(0, 1, (0, 0)), (3, 2, (6, 6)),
                                       (102, 2, (204, 10100))]:
                with self.subTest(mode=mode, n=n):
                    self.assertEqual(run_workload(n, rounds, mode), answer)

    def test_mixed(self):
        self.assertEqual(run_workload(3, 1, 'candidate', True), (3, 3))

    def test_bounds(self):
        for n, rounds, mode in [(-1, 1, 'baseline'), (20001, 1, 'baseline'),
                                (1, 0, 'candidate'), (1, 41, 'candidate'),
                                (True, 1, 'baseline'), (1, 1, 'bad')]:
            with self.subTest(n=n, rounds=rounds, mode=mode):
                with self.assertRaises(ValueError):
                    run_workload(n, rounds, mode)

    def test_parser_contract(self):
        for fn in (baseline, candidate):
            self.assertEqual(fn(('{"value":0}', '{"value":100}')), (2, 100))
            for bad in ('{', '{"value":true}', '{"value":101}', '[]'):
                with self.subTest(fn=fn.__name__, bad=bad):
                    with self.assertRaises(ValueError):
                        fn((bad,))


if __name__ == '__main__':
    unittest.main()
```

```shell
python -m unittest -v test_sample_target
python sample_target.py --n 3 --rounds 2
python sample_target.py --n 20001
python sample_target.py --n 20000 --rounds 40
python sample_target.py --n 5000 --rounds 10 --mixed
```

Expected: four test methods pass; `(6, 6)` for the small case; invalid CLI exits with code 2; full CPU and mixed cases produce `(800000, 39996040)` and `(50000, 2487250)` respectively. Timing varies. Record actual outputs, exit codes and environment. Do not use `assert` alone as untrusted-input validation; tests use unittest assertions and application checks explicitly raise. Test cases verify behavior rather than wall-clock thresholds.

## 7. Guided lab B — capture and inspect real stacks

**Objective:** generate a flame graph, compare active and idle-inclusive populations, and investigate a suspected parser hotspot. **Difficulty:** intermediate. **Contract:** run the same bounded script and validate aggregates, record a complete capture or a clearly labelled failure. **Safety:** same environment and resource limits as Lab A; one profiler/target pair at a time, no unrelated PID. Use a terminal where Ctrl+C works; stop a run at 30 seconds, with an outer supervised timeout where available. Save reports to your private practice directory. Do not profile if the target contains confidential data or is outside the agreed scope.

### 7.1 Record launch-mode profiles

Run these in the activated environment (or substitute exact executable paths from setup). Check flags in help before execution. The default SVG output renders directly from samples.

```shell
py-spy record --rate 100 -o parser.svg -- python sample_target.py
py-spy record --rate 100 -o parser-repeat.svg -- python sample_target.py
py-spy record --rate 100 --format raw -o parser-stacks.txt -- python sample_target.py
py-spy record --rate 100 -o parser-candidate.svg -- python sample_target.py --mode candidate
```

`record` launches the command after `--` and observes that child; `-o` names the local output; `--rate` requests 100 ticks per second; `--format raw` selects folded text instead of SVG. The target has finite work, so no unbounded capture is required. Do not overwrite a previous artifact before saving evidence. On successful completion expect a report and correct aggregate; do not invent counts. Inspect exit status, output file existence and nonzero size; confirm the capture contains meaningful stacks, not merely a syntactically valid SVG. Record reported sample/error counts and actual wall duration, target exit status, tool/runtime versions, flags and file size. If the default workload gives only a few samples, repeat within bounds; do not assume an absent frame is cheap. Results from the raw and SVG commands are separate invocations and will not have identical counts.

Open your own trusted SVG locally in a browser (no upload). Inspect the root-to-leaf path that includes `run_workload`, `baseline`, `parse_value` and JSON decoder frames when visible. Record three broad paths or fewer if evidence is insufficient; annotate each frame with context, inclusive weight and sample population. A candidate may have the same broad hotspot fraction yet run faster, because both numerator and denominator shrink. Don't compare percentages alone across profiles. For accessibility, inspect text output and report the same paths in a table.

### 7.2 Active versus idle observation

Predict before running: synthetic sleeps should increase wall time much more than process CPU time. Idle-inclusive observation should make `wait_for_input` more visible if capture coverage and heuristics are adequate. Do not promise an exact ratio.

```shell
py-spy record --rate 100 -o mixed-active.svg -- python sample_target.py --mixed
py-spy record --rate 100 --idle -o mixed-all.svg -- python sample_target.py --mixed
```

These use equal `n`, rounds and baseline mode. Inspect both; denominator differs by mode. A discrepancy can be expected, not a regression. Compare with the unprofiled mixed run. `--idle` does not isolate only waiting and is not an off-CPU kernel trace. As an optional GIL experiment on the conventional build, use `py-spy record --rate 100 --gil -o parser-gil.svg -- python sample_target.py` if help confirms support. Explain why it omits work outside the GIL. Native, thread and subprocess flags in §5 are awareness/optional extensions, not requirements to install a compiler or create a worker pool here. If using them in later Module 19 projects, set explicit worker limits and authorize all target processes; do not assume `--subprocesses` observes a remote worker or unrelated process. For native work require a documented supported build, available symbols, and a separate hypothesis; leave untested if absent.

### 7.3 Live inspection and controlled snapshot

For the live view, use a real terminal (not a captured CI log) and a target that ends naturally:

```shell
py-spy top --rate 100 -- python sample_target.py --mixed
```

If the target exits too quickly, record instead. Stop the view at target exit or Ctrl+C within 30 seconds; verify the owned target also exits, since stopping a profiler is not a universal guarantee of target termination. For a one-time `dump` exercise, first use another terminal to launch a single finite synthetic wait:

```shell
python -c "import os,time; print(os.getpid(),flush=True); time.sleep(15)"
```

While that process is still running, in the second terminal use the displayed PID (replace `OWNED_PID` with the actual digits, never an arbitrary number):

```shell
py-spy dump --pid OWNED_PID
```

Verify identity and ownership immediately before attaching (PIDs can be reused). If the process exits, skip the capture; do not attach to the stale PID. A separate-terminal attachment may be forbidden even for your own process. Permission refusal is expected in some environments; no escalation. Do not use `--locals` or inspect environment data. If permitted, predict a sleeping frame and capture a single snapshot; this proves only what was observed at that instant. The target naturally exits after 15 seconds; verify completion. For longer diagnosis use repeated authorized captures, not an indefinitely sleeping lab.

### 7.4 Failure handling and cleanup

| Symptom | Diagnosis and safe response |
|---|---|
| `py-spy` not found / no matching distribution | Check interpreter, virtual environment, architecture, approved package index. Record unavailable if no approved binary. |
| Permission denied | Confirm ownership, choose launch mode; if still blocked, record limitation. Linux ptrace/Yama, container syscall/capability rules, macOS protection or Windows process rights can restrict access. No host policy changes. |
| Unsupported Python / failed interpreter detection | Compare target `-VV`, architecture, build and pinned support; try a supported conventional interpreter in the isolated lab or stop. |
| No samples / blank report | Check exit status and elapsed duration; repeat fixed workload and verify target actually executed. Never treat an empty output as proof of no hotspots. |
| Lag, many sample errors, truncated stacks | Check target and host load, reduce frequency (e.g. 50 Hz), shorten scope, remove optional modes. Mark unreliable capture and repeat. |
| Native symbols missing | Use Python-only view or approved symbolized build later; do not mislabel unresolved frames. |
| Output cannot be saved | Use a private writable directory and check disk quota; don't upload sensitive artifacts. |
| Worker/target still running | Stop via its own terminal Ctrl+C; verify exit of that owned process; use approved process manager for only your verified process if it does not stop. Record failure; no broad kill commands. |

After each capture check all owned processes have exited. Preserve selected redacted evidence only; remove your own generated SVG/raw/profile files and disposable virtual environment when finished using normal file-manager operations. Do not delete arbitrary files or a previous curriculum artifact. SVGs and raw reports can contain source paths, function names, process IDs and in subprocess mode command lines. Keep them private; avoid capturing credentials in command arguments, locals or data. Stopping conditions: permission error, wrong target, unexpected descendants, system resource pressure, tool crash or elapsed supervision window. No production workload is required.

## 8. Guided lab C — no-profiler fallback and manual stack analysis

**Objective:** practise interpretation even without OS access; it does not certify py-spy operation. **Difficulty:** foundation. **Inputs:** the illustrative four folded paths in §4, no actual capture. **Method:** add leaf counts, then sum by prefix. Use a spreadsheet or paper if desired; no extra packages. **Acceptance:** totals conserve 100, parse inclusive 75, leaf 20, wait 15; identify different denominators for a hypothetical filtered profile. If wait is completely excluded, denominator is 85, parse inclusive is 75/85 ≈88.24%, and leaf is 20/85 ≈23.53%. Explain why neither result is exact CPU time. In a real raw report use actual weights and record any prefixes omitted, unresolved frames, or filters. The hypothetical filtered population is derived for teaching, not a py-spy capture.

Optional exercise: with a real raw output, select a single thread or prefix, sum exact terminal weights for all records and then sum stacks whose prefix matches the selected path. Use a prefix match over parsed frame names, not substring matching (e.g., `parse` may also match `parse_value`). Do not count the same sample twice for inclusive weight. Report the denominator as retained stack weights, not ticks. For repeated frame names and recursion, keep complete context. Compare two runs only within matching modes.

## 9. Guided lab D — cross-check with cProfile and unprofiled timing

**Objective:** turn a sample-based hypothesis into evidence of preserved correctness and performance. **Difficulty:** intermediate/advanced. **Requirements:** same parser functions and fixed synthetic inputs, equal output, at least three interleaved paired unprofiled runs for this small teaching experiment, no profiler inside the timing loop. File 03 and 10 extend this into rigorous microbenchmarks and regression budgets; do not treat three pairs as production validation.

Run a deterministic profile of the same parser target:

```shell
python -m cProfile -o sample.prof sample_target.py --n 5000 --rounds 10
python -m pstats sample.prof
```

In the pstats console enter `sort cumulative`, `stats 12`, `callers parse_value`, `callees parse_value`, then `quit`. The observed run in §10 used programmatic `pstats.Stats(...).strip_dirs().sort_stats('cumulative').print_stats(12)`. This is a smaller diagnostic workload than the SVG default. For direct comparison use matching n/rounds/mode on both profilers, recognizing sampling may be sparse on short inputs; do not compare absolute durations across profilers. Hypothesis: duplicate parsing wastes work; deterministic call counts should be `2*n*rounds` for baseline and `n*rounds` for candidate. Use equality tests, including invalid and edge records, to preserve behavior. The candidate reuses already-validated value; no cache or unsafe shortcut. Complexity remains O(n × rounds), with a smaller constant factor possible. No claim about general JSON performance, GPU speed or whole-service cost follows.

**Save as `compare_runs.py`:**

```python
from statistics import median
from time import perf_counter
from sample_target import run_workload


def main():
    n, rounds = 5000, 10
    expected_result = (50000, 2487250)  # 49 full cycles + 51 values, x10
    timings = {'baseline': [], 'candidate': []}
    for mode in timings:
        if run_workload(n, rounds, mode) != expected_result:
            raise RuntimeError('warm-up result mismatch')
    for i in range(3):
        order = ('baseline', 'candidate') if i % 2 == 0 else ('candidate', 'baseline')
        for mode in order:
            start = perf_counter()
            result = run_workload(n, rounds, mode)
            elapsed = perf_counter() - start
            if result != expected_result:
                raise RuntimeError('result mismatch')
            timings[mode].append(elapsed)
    for mode, values in timings.items():
        print(mode, 'seconds:', ', '.join(f'{x:.6f}' for x in values))
        print(f'median={median(values):.6f}; min={min(values):.6f}; max={max(values):.6f}')
    b, c = (median(timings[key]) for key in ('baseline', 'candidate'))
    print(f'speedup={b/c:.3f}x; elapsed reduction={(b-c)/b*100:.2f}%')


if __name__ == '__main__':
    main()
```

```shell
python -m unittest -v test_sample_target
python compare_runs.py
```

Warm both modes, alternate pair order, record all times, compare medians and ranges. `perf_counter` timing includes creation and aggregation, and excludes command startup and printing; no sampling or deterministic hooks enabled. Expected aggregate `(50000, 2487250)` is obtained independently: 5,000 = 49×101+51, sum = 49×5,050 + 1,275 = 248,725 per round, multiplied by ten. Speedup = baseline median / candidate median; elapsed reduction = (baseline − candidate)/baseline ×100%. These are different quantities; a 2× speedup corresponds to a 50% duration reduction. If intervals overlap substantially or results are unstable, conclude inconclusive, investigate noise and repeat. No exact timing assertion in tests. For profiler overhead compare the same target with and without one profiler (include tool startup only if explicitly measuring total command time), same input/host and repeated runs, then report uncertainty. Do not infer overhead from comparing different algorithms or modes.

## 10. Observed reference experiment and engineering interpretation

The following local reference runs were executed on conventional CPython 3.13.5, Linux x86-64, 5 visible logical CPUs, CPU quota 4 equivalents, memory limit 4 GiB, shared container. No exclusive CPU/frequency controls. Four unittest methods passed. The target and deterministic comparison were exercised, but py-spy installation was unavailable in this environment. **No actual sampled SVG, raw profile, top or dump result is supplied.** Section 4 is invented only for learning; your real capture is still required. Times below are observed local examples, not guaranteed learner outputs.

**Actual unprofiled target specimens** (PID omitted; first line full CPU target, second line smaller CPU target, third line smaller mixed target):

```text
result=(800000, 39996040); wall=1.776947s; process_cpu=1.776845s
result=(50000, 2487250); wall=0.118737s; process_cpu=0.118665s
result=(50000, 2487250); wall=0.620247s; process_cpu=0.119386s
```

**Selected actual deterministic report** (baseline, 5,000 records × 10 rounds):

```text
         1307022 function calls (1306987 primitive calls) in 0.364 seconds
   ncalls  tottime  percall  cumtime  percall filename:lineno(function)
        1    0.000    0.000    0.362    0.362 sample_target.py:10(run_workload)
       10    0.016    0.002    0.361    0.036 bench_target.py:21(baseline)
   100000    0.084    0.000    0.344    0.000 bench_target.py:9(parse_value)
   100000    0.046    0.000    0.246    0.000 __init__.py:299(loads)
   100000    0.082    0.000    0.185    0.000 decoder.py:340(decode)
   100000    0.037    0.000    0.037    0.000 decoder.py:351(raw_decode)
```

**Actual unprofiled comparison** (three interleaved pairs):

```text
baseline seconds: 0.132238, 0.112104, 0.111850
median=0.112104; min=0.111850; max=0.132238
candidate seconds: 0.056031, 0.056640, 0.057825
median=0.056640; min=0.056031; max=0.057825
speedup=1.979x; elapsed reduction=49.48%
```

Interpretation: CPU target's elapsed and process CPU are close on this run; the mixed example's wall time includes half a second of requested sleep, but process CPU time is much smaller. The smaller CPU and mixed specimens have matching input sizes; compare those for waiting effects. The full CPU target is a separate sampling workload, not an equivalent-input comparison with the smaller runs. The deterministic report shows 100,000 calls to `parse_value` at n=5,000 and ten rounds, matching the baseline contract. Inclusive time for `baseline` includes JSON calls; do not add it to child cumulative times. A separate actual candidate deterministic capture of the smaller workload recorded 50,000 calls to `parse_value`, matching the hypothesis. The unprofiled paired comparison supports a local improvement at this workload only. Even with separated ranges, three pairs in a shared environment do not establish statistical significance or a production regression gate. Sampling might support the suspected hotspot but was not executed here; avoid claiming a sampled confirmation.

### Production judgment and applications

| Context | First diagnostic question | Evidence beyond py-spy |
|---|---|---|
| Backend service | Are CPU-bound Python request handlers driving latency? | Request traces, queueing, p95/p99 from sufficient requests, system CPU, dependency timings. |
| Data engineering | Is repetitive JSON/CSV parsing dominating worker compute? | Per-stage throughput, actual I/O wait, record-size distribution, memory measurements. |
| ML inference preprocessing | Are Python transformations starving inference batches? | CPU stage timers, batch correctness, GPU/device profiler, end-to-end throughput. |
| LLM/agent orchestration | Is waiting on remote tools or providers the main delay? | Distributed traces, provider latency, queue depths and cancellation telemetry; sampling cannot reveal remote compute or tokens billed. |
| SRE/platform | Did a deploy introduce more hot CPU work or thread contention? | Compare representative authorized canary and baseline, process/system metrics, saturation, change history. |

Production capture is a scoped operational change. Agree with service owner on target identity, duration, sampling frequency, permissible artifacts, expected impact and abort threshold before capturing. Prefer staging/canary and short approved windows; monitor service latency, errors and resource pressure, stop if thresholds deteriorate. Never profile unrelated tenant processes or use blanket elevated permissions. A sample is a symptom, not a causal proof. Separate native CPU, GPU/device, I/O, lock waiting, memory allocation and Python execution; select the right metric and tool. Do not rewrite a hot path solely because it has a wide frame: validate the caller context, user-facing objective, correctness, maintainability and risk. If an optimized version adds complexity without reliable benefit, keep the baseline.

## 11. Independent practice — do not read generated solutions

Use the Lab A safety/setup bounds and §7 stopping/cleanup rules for each exercise. Keep results and errors, not only successful screenshots. All inputs are synthetic. Do not increase resource limits to obtain a desired result. Solutions intentionally withheld.

### Exercise 1 — sample arithmetic (foundation)

You receive 120 stacks: 45 `main;load;decode`, 25 `main;load`, 30 `main;transform`, 20 `main;wait`. Draw the tree, find inclusive/leaf weights, recompute fractions if all wait observations were excluded, and explain which function you would investigate first. Deliver a table and reasoning. Acceptance: conserved totals, correct denominator, no time/call-count claims. Hint: a parent includes descendant observations. Check arithmetic by summing leaf counts.

### Exercise 2 — capture reliability (intermediate)

Use the same target with n=10,000, rounds=40, baseline mode. Make two authorized captures at 50 Hz and two at 100 Hz, one at a time. Record actual duration, requested rate, retained stack weights, error counts and top paths. Compare broad hotspots across repeats; check target result with your independent formula. Do not assert that 100 Hz doubles retained samples or accuracy. If py-spy unavailable, use manual stacks only and report hands-on capture pending. Hint: distinguish ticks from eligible thread stacks. Deliver raw/graph evidence, observations and a justified choice of rate.

### Exercise 3 — diagnose a mixed workload (intermediate)

Without copying a completed solution, extend the synthetic workload with two bounded wait choices (0 and 0.02 seconds per pass) and one CPU stage. Preserve the input/output aggregate; test zero records, invalid sizes, maximum allowed rounds and both wait modes. Bound total requested wait to 2 seconds, input to 20,000 records, rounds to 40 and wall supervision to 30 seconds. Compare default/idle captures and unprofiled wall/CPU times with matching inputs. Hint: keep waiting separate from computation and retain only scalar aggregate. Acceptance: equal functional results, correct interpretation of different capture modes, no actual external request, cleanup verified.

### Exercise 4 — independent optimization and review (advanced)

Pick a small avoidable operation in your own parser or transformation (not simply copying the guided candidate). Establish a contract and golden edge cases first. Capture a deterministic and two sample profiles if available; propose one change, run holdout tests that were not authored by the generator of the implementation, rerun separate paired timing. Use at most 20,000 synthetic records and 40 passes; one target at a time. If evidence is inconclusive, retain baseline or document uncertainty. Deliver a one-page decision record: objective, hypothesis, evidence, alternative, correctness, measured trade-off, rollback and limitations. Do not alter or delete tests to make the candidate pass. Hint: inspect the deepest hot frame and its caller before changing code.

### Mini-project transfer — parser performance incident

Prepare a reproducible investigation pack (commands, exact workload and runtime, before/after reports, test logs and benchmark observations) for the later streaming parser project. Scenario: an ingestion worker is CPU-saturated and the team proposes increasing workers. Determine what you can and cannot establish with Python stack evidence. Choose the simplest defensible next experiment and justify resource boundaries; reject an unsupported speed claim. No actual production service or cloud resources. This is a small diagnosis task, not the complete module project.

## 12. Knowledge assessment and mastery gate

Answer without assistance first; explain in your own words, then verify using experiments. No independent answers are provided here.

1. How do call-event and stack-sample profilers differ? Why can a function have many calls and few samples?
2. At 100 Hz for 12 seconds, what is the nominal tick count? Why might retained stack count differ?
3. What does inclusive width mean? Explain the difference between a flame graph and a chronological trace.
4. Why might a sleeping thread be absent by default? How would you investigate it without equating idle-inclusive samples with exact waiting time?
5. What is the distinction between `--gil` and native-stack observation? How can GIL filtering conceal CPU work?
6. Why can permission fail for a process you own? What should you do rather than modify security policy?
7. What changes when observing multiple threads or child processes? What denominator should be recorded?
8. Why can nonblocking observation produce inconsistent stacks? What evidence would cause you to reject a capture?
9. Why is an external sampler not automatically safe or zero overhead? How would you scope a canary capture?
10. How do you show that an optimization preserves functionality and improves the target metric? Why not compare percentages in SVGs alone?
11. A frame is wide in two captures but absolute elapsed time falls. Give two possible interpretations and a measurement plan.
12. How would you investigate a GPU-bound inference worker without claiming Python stack weights measure GPU work?

**Mastery evidence checklist** (all applicable items must be met; record blocked rather than passed):

- [ ] Explain the stack sampling mechanism, permission boundary, statistical uncertainty and mode-dependent denominator without notes.
- [ ] Correctly solve the manual stack exercise; distinguish inclusive and leaf weights and nonchronological layout.
- [ ] Run the parser tests and demonstrate invalid-input handling, no unintended processes, and independent expected output.
- [ ] Install a compatible profiler in an isolated authorized environment, record exact version/help and demonstrate a valid sampled SVG or raw graph with two comparable captures. If unavailable, this item remains blocked even if theory is mastered.
- [ ] Interpret three broad paths (or document insufficient sample population), explain mode limitations, compare a mixed/CPU case and deterministic profile.
- [ ] Record a separate unprofiled benchmark and check functional equality; give a defensible optimization decision including uncertainty.
- [ ] Independently modify one bounded workload, predict behavior, add a held-out test and repeat verification without AI-generated code. Explain every change and command.
- [ ] Show safe cleanup and protection of artifacts; demonstrate how you would respond to denied permission without bypassing controls.

**Evidence record to fill in**

| Field | Learner evidence |
|---|---|
| Python version/executable/build/GIL, OS/architecture, CPU count/quota, memory budget | |
| py-spy release, source/hash if recorded, help output, supported mode | |
| Workload version/hash, n/rounds/mode, expected and actual results | |
| Authorization scope, process identity, runtime cap, cleanup | |
| Each capture command, start/end/duration, rate/filter, count/errors, artifact path/size | |
| Top paths, inclusive and leaf weights with denominator, uncertainty and repeated-capture comparison | |
| cProfile call counts and self/cumulative interpretation | |
| Unprofiled benchmark order, all durations, median/range, speedup and reduction | |
| Edge/holdout test results, no-AI change, explanation and decision | |
| Missing evidence, rejected hypothesis, pending remediation | |

If AI assistance was used, record its claims separately, inspect code and command flags yourself, and run tests that validate contracts rather than merely confirm the generated code executes. Do not share profile artifacts with an AI tool if they include private paths or data. A successful AI-produced explanation is not your demonstrated competence. If sampling is blocked, complete the manual and deterministic exercises, then obtain an authorized compatible environment before marking the practical sampling gate passed.

## 13. Curriculum continuation and scope boundary

Next scheduled lesson: `03-timeit-and-microbenchmark-pitfalls.md` in this subcategory (category 24/37, module 03/16). It develops unbiased small measurements; File 10 handles end-to-end baselines and regression policies. Memory allocation tools, GC, streaming trade-offs and native code are later subcategories; detailed CPython internals remain Module 27. Use this lesson's diagnosis evidence in the streaming parser project but keep performance claims tied to equivalent workloads and independent measurements. Do not advance solely because a graph was generated.
