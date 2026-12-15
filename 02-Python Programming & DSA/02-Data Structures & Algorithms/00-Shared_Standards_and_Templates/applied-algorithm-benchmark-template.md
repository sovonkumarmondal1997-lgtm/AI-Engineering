# Applied Algorithm Benchmark Template

| Curriculum metadata | Value |
|---|---|
| Discipline | `02-Python Programming & DSA/` |
| Stage | `02-Data Structures & Algorithms/` |
| Module | `00-Shared_Standards_and_Templates/` |
| File | `applied-algorithm-benchmark-template.md` — F03 (03/15) |
| Audience | DSA beginner with foundational Python knowledge |
| Level | Initial orientation → foundational experiment → applied engineering revisit |
| Schema | F03 v1.0 review candidate |

## 1. Purpose, outcomes and curriculum boundaries

A benchmark is a controlled experiment that measures how an implementation behaves on a specified workload in a specified environment. The purpose is to support an engineering decision, not simply to identify which function finishes first. A benchmark record documents the question, inputs, correctness checks, measurement procedure, raw observations, interpretation, and decision so another engineer can repeat or challenge the experiment.

Imagine two ways of finding whether a list contains a duplicate: compare every pair, or remember previously encountered values in a set. The first can save auxiliary storage; the second can save computation. Which is suitable depends on how many items arrive, where duplicates appear, the memory budget, and the environment. An experiment helps evaluate the trade-off; it cannot remove the need for a correctness argument or mathematical cost analysis.

After the foundational pass, you should be able to:

- Define a fair baseline, a candidate, a shared input/output contract and a decision question.
- Distinguish theoretical operation counts, observed elapsed time, auxiliary space and observed memory allocation.
- Construct deterministic workloads with different sizes and shapes, verify expected outputs, and measure comparable work.
- Use standard-library timing and allocation tools separately, retain every measured batch and summarize results with correct units.
- Identify the limits of evidence and choose an algorithm conditionally rather than claim universal superiority.
- Complete the reusable F03 record, reproduce its experiment and independently defend the conclusion.

Later, apply the same record to stateful data structures, indexing, streaming, similarity search and agent scheduling. Measure quality, throughput, tail latency and process/device memory when appropriate. These extensions are previews, not entry requirements.

### 1.1 Prerequisites and learning sequence

Stage 1 owners: `05-Problem-Solving-Collections-and-Algorithmic-Habits/` (basic costs and collection selection), `09-Testing-and-Systematic-Debugging/` (known-answer tests), `14-Standard-Library-Toolkit/` (timers, random generators, statistics), `21-Profiling-Memory-and-Runtime-Performance/` (measurement and profiling), and `24-Modern-Python-Language-Features-and-Version-Compatibility/` (runtime compatibility). Reuse rather than relearn these lessons.

Before executing this file, explain a list scan, set membership, the difference between seconds and milliseconds, and why tests should check expected answers. Run `python --version` and identify the interpreter. If a readiness check fails, revise its owner first. Advanced discrete mathematics is not required for this initial experiment.

Although F03 is the third file in the tree, its foundational study follows F02, F05, F12, F04 and F10. During initial orientation, read its purpose and inspect the worked example; return for full application after DSA 01 (Complexity and Big-O) and 03 (Python Interview Coding Toolkit). Use F03 when measurement changes a decision, not for every trivial exercise.

| Companion | Responsibility |
|---|---|
| [README.md](README.md) — F01 | Workflow and evidence conventions |
| [algorithm-template-and-correctness-proof-template.md](algorithm-template-and-correctness-proof-template.md) — F02 | Contract, algorithm and correctness obligations |
| [complexity-and-constraint-analysis-template.md](complexity-and-constraint-analysis-template.md) — F05 | Growth model, input bounds and budgets |
| [python-reference-implementation-and-test-template.md](python-reference-implementation-and-test-template.md) — F12 | Actual code revision and test evidence |
| [brute-force-oracle-and-differential-testing-template.md](brute-force-oracle-and-differential-testing-template.md) — F04 | Independent comparison and regression checks |
| [pattern-recognition-and-counterexample-template.md](pattern-recognition-and-counterexample-template.md) — F10 | Candidate selection and rejected assumptions |
| [problem-record-and-source-attribution-template.md](problem-record-and-source-attribution-template.md) — F11 | Stable problem ID and provenance |
| [readiness-rubric-and-remediation-template.md](readiness-rubric-and-remediation-template.md) — F13 | Competency and progression |
| [spaced-repetition-and-error-log-template.md](spaced-repetition-and-error-log-template.md) — F15 | Mistakes, remediation and delayed recall |

Links to scheduled files identify their intended locations, not proof that the files already exist. Use provisional record fields where a companion has not yet been authored; mark unresolved references Pending.

| DSA revisit | Application |
|---|---|
| 01, 03 | Complexity predictions, measurement harnesses and interpreter behavior |
| 10, 17 | Sorting, heaps and operation distributions |
| 25 | Range-query build/query/update trade-offs |
| 29, 30 | Streaming error, memory, index construction and storage I/O |
| 31 | Exact versus approximate retrieval; recall and latency |
| 32 | Scheduling overhead, workload fairness and resource budgets |
| 38 | Integrated capstone evidence, repeatability and independent defense |

F03 owns the benchmark protocol. Algorithm-specific theory, proof methods, production profiling, distributed load testing and specialized model/GPU optimization remain with their curriculum owners.

## 2. Fundamental concepts and measurement language

### 2.1 Theory, tests, benchmark and profiling are different

| Method | Question | Evidence | Limitation |
|---|---|---|---|
| Correctness proof | Why does the procedure satisfy its contract? | Logical argument under assumptions | Does not tell us how fast an implementation runs |
| Testing | Does this implementation produce acceptable results on these inputs? | Observed expected/actual checks | Finite tests do not establish universal correctness |
| Complexity analysis | How does cost grow with input size? | Operation counts, recurrences and bounds | Does not directly predict wall-clock time |
| Benchmark | How much time, memory or other resource is observed? | Controlled measurements | Depends on workloads and environment |
| Profiling | Where is time or memory being spent? | Attributed call or allocation observations | Instrumentation can change behavior |

A faster wrong answer is not an improvement. Prove and test first; measure second; investigate bottlenecks with a profiler in a separate run if necessary. A benchmark of a candidate that violates the contract must not be treated as a successful comparison.

### 2.2 Workloads, baselines and scope

A workload is the input and operation sequence supplied to the implementation, including its size, data distribution and usage conditions. A baseline is a legitimate reference implementation; a candidate is the proposed change. The baseline should solve the same problem, not an intentionally broken or artificially slowed version. For an applied comparison, include the current production method if one exists.

Control variables are factors held constant: input values, output contract, interpreter, dependency versions and measurement scope, for example. The independent variables are the factors you intentionally change (algorithm, size or distribution); the dependent variables are what you measure (time, memory or output quality).

A microbenchmark isolates small pieces of computation. An end-to-end benchmark includes the full workflow, possibly parsing, network requests, validation, output creation, queueing and storage. Neither is universally better. A microbenchmark diagnoses an algorithmic choice; an end-to-end experiment checks whether that choice improves the system users actually experience. Clearly state what is included in each.

### 2.3 Time, throughput and units

Elapsed or wall-clock time is the duration between start and finish; it can include waiting and interruptions. CPU time accounts for processor execution and answers a different question. Use a monotonic performance clock for duration measurements rather than subtracting calendar timestamps, which may be adjusted by the system. Python's `timeit` uses a performance counter by default. Do not interpret its result as CPU time.

| Unit | Relationship |
|---|---|
| second (s) | 1 s |
| millisecond (ms) | 1 s = 1,000 ms |
| microsecond (µs) | 1 s = 1,000,000 µs |
| nanosecond (ns) | 1 s = 1,000,000,000 ns |
| byte (B) | Base memory unit |
| KiB / MiB | 1 KiB = 1,024 B; 1 MiB = 1,048,576 B |
| kB / MB | 1 kB = 1,000 B; 1 MB = 1,000,000 B |

A batch of 1,000 calls taking 0.020 seconds has a normalized time of 0.020 / 1,000 = 0.000020 s = 20 µs per call. A single call did not necessarily take exactly 20 µs. The batch includes measurement-loop and invocation overhead. Batch normalization reduces the effect of timer calls but does not eliminate all noise or fixed overhead.

Throughput = completed work units / elapsed seconds. For example, 4,000 records in 2 seconds is 2,000 records/s. Do not confuse records/s, requests/s and algorithm calls/s. In a serial, one-operation-per-request experiment, reciprocal mean latency may approximate throughput; under concurrent load, batching, queueing or failures, measure completed work and elapsed time directly. Record success and failure counts rather than hiding unsuccessful requests.

### 2.4 Repetitions and descriptive statistics

Warm-up executes code before collecting samples, reducing some initial effects from caches and runtime adaptation. Calibration chooses a sufficient number of loops per timing batch. A repetition is a new measured batch. Record both counts: five repetitions of 1,000 calls yield five batch observations, not 5,000 independent latency observations.

For illustrative normalized samples of 18, 21, 20, 40 and 19 µs:

- Sorted values: 18, 19, 20, 21, 40.
- Minimum: 18 µs, the fastest observed batch average; it is not a guaranteed lower bound on every future observation.
- Median: 20 µs, the central sorted value; it describes these batches.
- Arithmetic mean: (18 + 19 + 20 + 21 + 40) / 5 = 23.6 µs.
- Maximum: 40 µs; range = 40 − 18 = 22 µs.

The slow value may indicate host contention, a runtime event or a real workload effect. Keep it and investigate rather than discard it to improve results. The minimum helps characterize a favorable observed execution; the median and spread help characterize variability. None is a service-level guarantee, and five measurements do not support a reliable tail-latency claim. Do not label the median of batch means as request p50 or the maximum as request p99.

For later per-request experiments, p95 or p99 is a percentile of a defined population of request durations over a window, with a documented estimator. For example, the nearest-rank p95 of 100 sorted observations is the value at rank 95. More samples and representative traffic are necessary for useful tail estimates. Report sampling, errors, timeouts and observation window; do not silently exclude the slowest failed requests.

### 2.5 Memory: define exactly what is counted

Auxiliary space is the algorithm's extra working storage in a mathematical model. Input space and materialized output should be reported separately. A set with n distinct keys requires storage for n entries; bytes consumed depend on object sizes, table capacity and runtime representation.

An allocation measurement is not the same as an operating system memory measurement. `tracemalloc` observes tracked Python allocations from the point tracing starts. Its current value represents live traced allocations; its peak represents the high-water mark during the tracing period. A temporary object freed before return can still contribute to peak. Allocations created before tracing are not included; native allocations outside tracked domains, memory retained by the allocator, and GPU memory are not represented by a complete process total.

RSS (resident set size) describes resident process memory as reported by the OS. Peak RSS and peak traced allocations answer different questions. RSS includes more than the algorithm's extra Python objects and may include shared resident pages. When reporting RSS, specify the operating system, tool, sampling rate or high-water-mark method, units and process scope. For GPU workloads, record device, framework, allocated versus reserved memory, device synchronization and measurement scope. These are later topics.

Tracing adds instrumentation work; do not time the algorithm while allocation tracing is enabled. In this lesson the memory observation is a separate call with input allocated beforehand. Neither the algorithm's full input footprint nor a judge's total-process memory limit can be inferred from this number alone.

## 3. Design and run a fair benchmark

### Step 1 — Write the decision and acceptance criteria

State the practical choice and why it matters. Define measurable budgets *before* inspecting results. A teaching question might ask whether a candidate uses at most 100 µs median core time and at most 64 KiB traced peak for selected n=1,000 workloads. These budgets are hypothetical, specific to this experiment, not industry standards. A deployment question would specify target machine, traffic, end-to-end latency percentile, memory and correctness/quality targets instead.

Write the acceptance logic: all mandatory constraints must hold together. Missing measurements yield Pending, not a pass. If the candidate improves time but exceeds a hard memory budget, it is not acceptable for that budget.

### Step 2 — Freeze the contract and check correctness

Use F02 and F11 to identify input types, preconditions, return value, side effects, and whether outputs can differ while remaining correct. For exact algorithms, check equality with independent expected results or an oracle. For multiple valid outputs, validate the required properties. For approximate methods, define accepted quality metrics and thresholds; do not silently weaken exact semantics.

Use known-answer normal and boundary cases and independent comparisons. Check mutation and other observable side effects. If implementations mutate input, provide identical fresh copies for each timed call. Decide whether the copy belongs to the contract's cost, and handle it consistently. Reusing a mutated list may accidentally measure an easier subsequent problem. For stateful operations, recreate the same initial state or deliberately measure steady-state sequences with equal histories.

### Step 3 — Specify representative and adversarial workloads

Size alone is not enough. For duplicate detection, a list with no repeats requires a full scan; an immediate duplicate can stop both algorithms early. For sorting, consider already sorted, reverse sorted, nearly sorted, repeated and random keys where relevant. For graphs, report vertices and edges plus graph shape; for streaming, distribution, cardinality and arrival rate; for retrieval, corpus size, query set, vector dimension and distance metric.

Include empty and tiny cases in correctness tests; select sufficiently varied sizes for timing. Keep baseline runtime bounded. Generate deterministic data or use a local seeded random generator, record generator version, seed and exact inputs when feasible. A seed is not a substitute for recording the generator and runtime. Choose synthetic or authorized non-sensitive inputs; never use confidential logs or credentials as benchmark fixtures.

### Step 4 — Define measurement boundaries and environment

```text
prepare identical input  -->  check correctness (not timed)
                                  |
                       warm up and calibrate
                                  |
                       time repeated core calls
                                  |
                      stop timing; trace memory separately
                                  |
                     check result and retain raw data
                                  |
                   interpret against model and budget
```

Record interpreter version and implementation, dependency versions, OS, CPU/architecture, available resource constraints, code hash or commit, invocation, workload, background activity and relevant runtime configuration. For networked or hardware experiments, also capture device, topology, concurrency, queueing, load and software drivers when applicable. Do not claim an unmeasured condition was controlled.

For a core-only comparison, construct data outside the timing loop and use the same pre-existing input for both non-mutating algorithms. For a full pipeline, include equivalent setup, validation, copying, I/O and output work for both. A faster algorithm that offloads work to unmeasured setup can look misleadingly fast.

### Step 5 — Collect timing observations

For a small Python function use `timeit.Timer` with a callable. On Python 3.13, `autorange()` increases loop counts until a batch reaches its calibration duration (at least about 0.2 seconds); `repeat()` runs the chosen batch count multiple times. Keep calibration and warm-up outside the reported samples. By default `timeit` disables cyclic garbage collection during timing, then restores its prior enabled state; reference counting still operates in CPython. If GC is important to the workload, enable it explicitly in the timing setup for both candidates and document that choice.

Use a fresh process without profilers or allocation tracing active. Close unnecessary workloads if authorized, avoid changing system-wide settings on shared machines, and record unknowns. Choose a fixed number of repetitions and preserve all observations. Different algorithms may require different loop counts to produce measurable durations; normalize each batch by its own loop count. Repeat with reversed or randomized order and independent processes at later revisits to investigate order effects and runtime noise.

### Step 6 — Measure memory separately and check results again

Start tracing after input preparation; invoke the algorithm once; collect current/peak while tracing is active; stop tracing even if execution raises an exception. Record what was alive when tracing began, whether output was retained, and whether GC behavior differs from the timing run. Repeat memory runs if memory variability matters. Do not interpret one high-water observation as a guaranteed upper bound.

After measurement, verify results and mutation policy again. Preserve code, raw data, commands, environment and any anomalies. A failed check invalidates the performance claim until the underlying issue is corrected and the experiment repeated. Do not use exception suppression or weakened tests to allow a benchmark to continue.

### Step 7 — Interpret, decide and document limits

Compare like with like: same workload, size, units, metric, and equivalent contract. Define speedup = baseline time / candidate time. A ratio above 1 favors the candidate on that metric; a ratio below 1 favors baseline. Percentage time reduction = (baseline − candidate) / baseline × 100, for a positive baseline. Neither number describes memory or accuracy.

A 100 µs baseline and 25 µs candidate give 4× speedup and 75% time reduction, not a 400% reduction. For a doubling experiment, compare T(2n)/T(n) on the same input family: ideally approximately 2 for linear growth and 4 for quadratic growth when leading terms dominate. Finite timing observations can support or contradict a model but do not prove its asymptotic bound. A small input can be dominated by function calls or fixed overhead; a bigger one may encounter cache or allocation changes.

A reproducible procedure is one that can be repeated with the recorded artifacts and settings. Identical measured times are not required. Report a conditional decision, remaining uncertainty, and the next experiment if the data are insufficient.

## 4. Reusable blank benchmark record

Copy the following blank record into your practice workspace; do not edit the shared master for every experiment. Use the same problem ID as your proof, implementation and testing records, plus a distinct benchmark ID for each revision or experiment. R = required; O = optional. Use `N/A — reason` for an inapplicable field and `Pending — owner — next check` for missing evidence. Environment and code hash/commit are required for executed results. Use `draft`, `checked`, `blocked` or `approved` only as supported by evidence. A checked experiment is not automatically approved for deployment.

```markdown
# Applied algorithm benchmark — [benchmark title]

## A. Identity and evidence
- R: Problem ID:
- R: Benchmark ID / experiment revision:
- R: Schema version:
- R: Author / date:
- R: Status (draft / checked / blocked / approved):
- R: Input/output contract and proof record reference:
- R: Code path and commit or hash:
- R: Test/evidence paths and verification method/result:
- O: Reviewer and actual review decision:

## B. Decision and acceptance
- R: Decision question / use case:
- R: Baseline and rationale:
- R: Candidate(s) and rationale:
- R: Contract equivalence / allowed quality differences:
- R: Expected cost model and resource trade-offs (F05 link):
- R: Acceptance budgets, units, scope and pass logic:
- R: Hypotheses before execution:

## C. Workload and environment
- R: Input size parameters, shapes, constraints and distributions:
- R: Typical, boundary and adverse cases:
- R: Generator, dataset version, seed or N/A reason:
- R: Input reuse, fresh copies and mutation/state policy:
- R: Output quality metric or N/A reason:
- R: Interpreter implementation/version, OS, architecture:
- R: CPU/device and relevant resource limits (unknowns marked):
- R: Dependency versions / standard-library-only declaration:
- R: Host load, process conditions and runtime settings:
- O: Additional hardware, cache, driver and topology details:
- R when deployment is claimed: target hardware and workload metadata:

## D. Correctness gate
- R: Independent expected outputs / oracle and test references:
- R: Normal, boundary and relevant adverse cases:
- R: Contract and mutation checks before/after measurement:
- R: Result, failures, limitations and action if gate fails:

## E. Timing procedure
- R: Timed scope (core / end-to-end) and exclusions:
- R: Setup, validation, input/output handling:
- R: Clock, tool, timer units:
- R: Warm-up and calibration procedure:
- R: GC policy and runtime conditions:
- R: Loop count per batch, repetitions, execution order:
- R: Raw timing artifact path and schema:
- R: Normalization, summaries and outlier policy:
- O: Independent processes / randomized order / statistical method:

## F. Memory and additional metrics
- R: Memory tool, unit, scope and repetitions (or N/A reason):
- R: Input/output inclusion, GC and tracing policy:
- R: Separation from timing and measurement limitations:
- R: Raw memory observations:
- O: RSS, peak device memory, I/O, energy, cost, throughput,
     quality, latency percentiles (mandatory if acceptance depends on them):

## G. Results and decision
- R: Raw result location / reproduction command:
- R: Summary table, units, workload and algorithm identifiers:
- R: Speedup, variability and memory/quality comparison:
- R: Acceptance result per requirement (pass / fail / pending):
- R: Interpretation relative to theoretical prediction:
- R: Uncertainty, unmeasured factors and limits of generalization:
- R: Selected approach, rejected alternatives and rationale:
- R: Follow-up action / unresolved owner and next check:
- O: Plots, profiler evidence, target-environment validation plan:
```

### How to fill and review the record

| Section | What the reviewer needs to learn | Example of inadequate evidence |
|---|---|---|
| A | Exactly which experiment, contract and executable revision produced the results | A screenshot of a timing value without code |
| B | Whether the comparison could answer the original engineering question | A speedup claim with no budget or baseline |
| C | Whether inputs and environment are comparable | Random data generated differently for each candidate |
| D | Whether both implementations satisfy the required semantics | Only comparing the candidate with itself |
| E | Whether measured time has a defined meaning and repeatable procedure | One elapsed time including setup for only one candidate |
| F | Whether the measured resource corresponds to the stated limit | Traced bytes labeled total RAM |
| G | Whether the decision follows from the evidence | Declaring a production SLA from a local microbenchmark |

A concise record is appropriate for a small learning task, but do not omit the scope, raw observations, contract checks or limitations. Expand the record for expensive, safety-critical, large-scale or deployment-sensitive decisions. Attach raw data once and refer to it rather than duplicating it in every companion template.

## 5. Completed record — DSA-DEMO-001: duplicate detection

This is an original worked teaching experiment, not a learner's independent submission. It uses the same problem as F02. The recorded measurements in Section 7 come from an actual execution of the standalone script in Section 6; they are a new run, not copied timings from the roadmap.

### A. Identity and evidence

- Problem ID: `DSA-DEMO-001`; benchmark ID: `BENCH-DSA-DEMO-001-R01`; schema F03 v1.0 review candidate.
- Author/date: instructional example, 15 December 2026. Status: `checked` for the recorded local experiment only; deployment validation Pending.
- Contract/proof: F02, duplicate-existence example. Code: `dsa_benchmark.py` (Section 6); source digest and environment printed in Section 7.
- Evidence: the embedded script, its known-answer and mutation checks, and raw output in Section 7. Suggested learner artifact: `practice/DSA-DEMO-001/benchmark-run-01.txt`. Reviewer approval: not claimed.

### B. Decision, algorithm and budgets

Given an ordinary finite Python list of exact integers (excluding bool), return a Boolean indicating whether equal values occur at distinct indices. No mutation, no custom list behavior, no concurrent modification, no sorting assumption. Core functions assume valid input; public validation and parsing are outside the measured scope. Compare the following two algorithms:

| Method | Mechanism | Theoretical cost under bounded-size integer operations |
|---|---|---|
| `duplicate_brute` | Compare every pair until a match, otherwise exhaust pairs | Worst-case Θ(n²) time; Θ(1) auxiliary units |
| `duplicate_seen` | Test membership in a set of earlier values; insert new values | All-distinct expected Θ(n) time assuming expected constant-time hashing operations and amortized growth; O(n) extra entries; pathological collisions can yield O(n²) time |

Both can return after constant core work for an immediate duplicate; that does not apply to a validating wrapper that checks the entire list first. These claims assume bounded-size integer hash/equality costs; large integers require a bit-sensitive analysis. The baseline pair count for a distinct list is n(n−1)/2; at n=1,000 it is 499,500, while the set scan makes at most 1,000 membership tests and 1,000 insertions. The cost model is from F02/F05; timing does not establish it.

Decision: which algorithm should be carried forward for further validation of the selected teaching workloads? Hypothesis: set scan substantially improves unique-input core time but requires more traced storage; immediate duplicate timings are small for both.

For the worked teaching decision, use the illustrative budgets in Section 3: for each selected n=1,000 workload, require correct non-mutating output, median core time at most 100 µs and one observed traced peak at most 65,536 B (64 KiB). These criteria refer only to local observations. A production or judge limit would instead include the full required memory/time scope; it remains Pending. No output-quality tolerance is allowed: both return the exact Boolean.

### C. Workload and environment

| Family | Generator | Expected output | Purpose |
|---|---|---|---|
| `unique` | `list(range(n))` | False | Full search, high cardinality, no early return |
| `early` | `[0, 0] + list(range(2, n))` | True | Match at first pair; early exit |

Sizes: 100, 500 and 1,000; both families for each size. All six datasets are deterministic; seed N/A. The benchmark does not model real traffic proportions. Boundary and negative-value cases are checked separately. Late duplicates, randomized mixtures and hash-collision workloads are deferred experiments, not part of this run. In particular, a duplicate at the last position is not necessarily the worst case for pair enumeration: the first equal pair in its nested-loop order determines its exit.

Both implementations receive the same preconstructed input per family/size. Since neither mutates it, reuse is valid. The script uses only the Python standard library. Runtime and CPU metadata are in Section 7. CPU affinity, frequency, cache state, container resource limits and host contention were not measured or controlled. The reported CPU label is visible to the process; it does not establish exclusive physical hardware access.

### D. Correctness gate

Use independent known expected Booleans for `[]`, `[0]`, `[2,4,2]`, `[-1,0,-1]`, and `[1,2,3]`. Also verify all six benchmark inputs against their construction-derived expected result. For each implementation, compare the result using Boolean identity and verify input contents are unchanged. Run these checks before timing, and recheck the workloads after each algorithm's measurement. Reject the experiment on any discrepancy. See F02 for the underlying proof and broader verification exercises; this small benchmark gate is not a replacement for the full F04/F12 test suite. The completed local run passed its gates; it makes no claim about invalid inputs because the core assumes the valid-input contract.

### E. Timing and F. Memory protocol

Use elapsed performance-counter time with `timeit`, one explicit warm-up per measurement configuration, adaptive calibration, five measured batches, and default cyclic GC policy. Normalize each batch to µs per call and retain all five results. Algorithm order is fixed: brute then set, for each workload and size. This makes the procedure simple to reproduce, but it can introduce order bias. Timer loop, lambda invocation and function-call overhead are included; input construction, correctness checks, reporting and public validation are not.

Immediately after each timing measurement, start a fresh `tracemalloc` session for one call on the pre-existing input, capture the peak in bytes, and stop tracing in `finally`. The returned Boolean is not retained and pre-existing input is not counted. Memory measurement uses normal process GC policy, not the timing override. Allocation-tracing machinery and any tracked temporary work within the measurement scope may affect the observed peak. No total RSS, per-request tail latency, GPU memory, power or I/O measurement is claimed. Those metrics are N/A for the teaching core question, Pending for a corresponding deployment claim.

## 6. Practical Python laboratory

Save the following complete code block as `dsa_benchmark.py` in an isolated practice directory. It restates only the two small F02 algorithm cores so that this lab can run on its own. No package installation or external data is required. The syntax is compatible with Python 3.10+; execution evidence here is for the recorded CPython 3.13.5 environment only.

```bash
python --version
python -m py_compile dsa_benchmark.py
python dsa_benchmark.py > benchmark-run-01.txt
```

Use `python3` or your configured Python launcher if `python` is unavailable. The redirect creates or overwrites the named output file; choose a new filename on every run to preserve prior evidence. Inspect the output and verify that the metadata and all twelve data rows are present. Do not run with `-X tracemalloc` or `PYTHONTRACEMALLOC` enabled. Stop the run if it consumes unexpected resources; keep the demonstration sizes bounded and do not blindly scale the quadratic baseline to millions of elements. No elevated permissions or network requests are needed.

```python
import csv
import hashlib
import json
import platform
import statistics
import sys
import time
import timeit
import tracemalloc
from pathlib import Path


def duplicate_brute(values: list[int]) -> bool:
    for i in range(len(values)):
        for j in range(i + 1, len(values)):
            if values[i] == values[j]:
                return True
    return False


def duplicate_seen(values: list[int]) -> bool:
    seen: set[int] = set()
    for value in values:
        if value in seen:
            return True
        seen.add(value)
    return False


ALGORITHMS = (duplicate_brute, duplicate_seen)
SIZES = (100, 500, 1000)
REPEATS = 5


def verify(values, expected):
    for fn in ALGORITHMS:
        before = values.copy()
        actual = fn(values)
        if actual is not expected or values != before:
            raise RuntimeError(f"contract failed: {fn.__name__}, n={len(values)}")


def workloads(n):
    return (
        ("unique", list(range(n)), False),
        ("early", [0, 0] + list(range(2, n)), True),
    )


def measure_time(fn, values):
    if tracemalloc.is_tracing():
        raise RuntimeError("disable allocation tracing before timing")
    fn(values)  # one explicit warm-up
    timer = timeit.Timer(lambda: fn(values))
    loops, _ = timer.autorange()
    samples = [elapsed / loops for elapsed in timer.repeat(
        repeat=REPEATS, number=loops)]
    return loops, samples  # seconds per call


def measure_peak(fn, values):
    if tracemalloc.is_tracing():
        raise RuntimeError("run in a fresh, untraced process")
    tracemalloc.start()
    try:
        fn(values)
        _, peak = tracemalloc.get_traced_memory()
    finally:
        tracemalloc.stop()
    return peak  # bytes of peak traced allocations


def cpu_description():
    if platform.processor():
        return platform.processor()
    try:
        for line in Path("/proc/cpuinfo").read_text().splitlines():
            if line.startswith("model name"):
                return line.partition(":")[2].strip()
    except OSError:
        pass
    return "unknown"


def main():
    metadata = {
        "python": sys.version.split()[0],
        "implementation": platform.python_implementation(),
        "os": platform.platform(),
        "architecture": platform.machine(),
        "cpu": cpu_description(),
        "timer": time.get_clock_info("perf_counter").implementation,
        "source_sha256": hashlib.sha256(Path(__file__).read_bytes()).hexdigest(),
        "repeats": REPEATS,
        "sizes": SIZES,
        "generator": "deterministic; seed not applicable",
        "gc_policy": "timeit default: cyclic GC disabled during timing",
        "host_load": "not measured",
    }
    print(json.dumps(metadata, sort_keys=True))
    for values, expected in [([], False), ([0], False),
                             ([2, 4, 2], True), ([-1, 0, -1], True),
                             ([1, 2, 3], False)]:
        verify(values, expected)
    for n in SIZES:
        for _, values, expected in workloads(n):
            verify(values, expected)
    writer = csv.writer(sys.stdout, lineterminator="\n")
    writer.writerow(["case", "n", "algorithm", "loops", "min_us",
                     "median_us", "max_us", "peak_B", "raw_us_per_call"])
    for n in SIZES:
        for case, values, expected in workloads(n):
            for fn in ALGORITHMS:
                loops, samples = measure_time(fn, values)
                peak = measure_peak(fn, values)
                verify(values, expected)
                us = [sample * 1_000_000 for sample in samples]
                writer.writerow([case, n, fn.__name__, loops,
                                 f"{min(us):.6f}",
                                 f"{statistics.median(us):.6f}",
                                 f"{max(us):.6f}", peak,
                                 ";".join(f"{x:.6f}" for x in us)])


if __name__ == "__main__":
    main()
```

### 6.1 Understand the implementation

| Code element | Reason |
|---|---|
| `duplicate_brute` / `duplicate_seen` | The legitimate baseline and optimized exact candidate |
| `workloads(n)` | Reproducible, construction-labeled inputs with distinct early-exit behavior |
| `verify` | Checks independently known answers and preservation of the list; explicit exception cannot be disabled with Python optimization |
| `Timer(lambda: fn(values))` | Measures repeated calls with an already prepared input, not data generation or printed output |
| `autorange()` | Finds a suitable batch size instead of timing extremely short calls individually |
| `timer.repeat(...)` | Collects five batches using the same calibrated loop count for that configuration |
| `elapsed / loops` | Normalizes seconds per batch into seconds per call |
| `measure_peak` | Starts and stops tracing independently of the timer; `finally` ensures cleanup |
| `statistics.median` | Describes the central normalized batch value |
| JSON metadata and CSV rows | Preserve runtime, script identity, loop counts, summaries and all measured batches |

`hashlib.sha256` records the exact script bytes used. Editing the file, even changing line endings, can change its digest; preserve the new digest with new results. The CPU helper uses a portable runtime query and an optional Linux fallback; unsupported environments record `unknown`. The code emits CSV to standard output after a JSON metadata line; parse the first line as JSON and the remaining lines as CSV. Each semicolon-separated raw value is a batch average in µs rounded to six decimal places. This is sufficient precision for the teaching analysis, not a claim that the timer is accurate to a picosecond.

If the first verification fails, the program may have emitted metadata but no valid data rows. If it fails mid-run, the output may be partial; retain it as a failed run, not a complete experiment. A completed run has two algorithms × two workload families × three sizes = twelve rows; each has five raw time observations and one peak measurement.

## 7. Completed record — G. Observations, interpretation and decision

### 7.1 Actual local execution metadata and raw data

The following output records a single completed local execution. Repeating it will generally produce different timing observations. All stated inputs passed the correctness gate; no learner achievement or deployment approval follows from this execution.

```text
{"architecture": "x86_64", "cpu": "INTEL(R) XEON(R) PLATINUM 8573C", "gc_policy": "timeit default: cyclic GC disabled during timing", "generator": "deterministic; seed not applicable", "host_load": "not measured", "implementation": "CPython", "os": "Linux-6.18.64-x86_64-with-glibc2.41", "python": "3.13.5", "repeats": 5, "sizes": [100, 500, 1000], "source_sha256": "6686d09de41456a908c1aabe11f8e6dbb954cf69ea5eefbd4b79d5834ce429eb", "timer": "clock_gettime(CLOCK_MONOTONIC)"}
```

```csv
case,n,algorithm,loops,min_us,median_us,max_us,peak_B,raw_us_per_call
unique,100,duplicate_brute,2000,157.974839,162.182863,193.505538,128,193.505538;160.126354;157.974839;164.758111;162.182863
unique,100,duplicate_seen,100000,3.863325,4.588154,5.125124,10504,4.983857;5.125124;3.863325;4.588154;4.106893
early,100,duplicate_brute,2000000,0.143215,0.144337,0.180328,128,0.144125;0.151713;0.180328;0.144337;0.143215
early,100,duplicate_seen,2000000,0.130316,0.135960,0.184989,264,0.143434;0.130316;0.130961;0.184989;0.135960
unique,500,duplicate_brute,100,3826.015920,3911.425530,3922.183840,252,3922.183840;3911.425530;3919.286670;3826.015920;3876.538960
unique,500,duplicate_seen,20000,18.345173,19.091526,24.178822,41224,19.981107;19.091526;24.178822;18.457592;18.345173
early,500,duplicate_brute,2000000,0.164396,0.167455,0.172586,188,0.167455;0.164396;0.172586;0.165980;0.167487
early,500,duplicate_seen,2000000,0.129212,0.131053,0.135457,264,0.130653;0.135457;0.129212;0.131482;0.131053
unique,1000,duplicate_brute,20,15140.784900,15221.013150,16089.143550,284,15140.784900;15221.013150;15147.991750;15740.362250;16089.143550
unique,1000,duplicate_seen,5000,38.551689,39.354566,51.142259,41224,38.551689;41.038102;38.578832;51.142259;39.354566
early,1000,duplicate_brute,2000000,0.167479,0.168799,0.169675,188,0.168962;0.168799;0.167479;0.169675;0.168122
early,1000,duplicate_seen,2000000,0.129968,0.132609,0.135607,264,0.132914;0.129968;0.130207;0.135607;0.132609
```

### 7.2 Summary table

| Workload | n | Algorithm | Min (µs) | Median (µs) | Max (µs) | Traced peak (B) |
|---|---:|---|---:|---:|---:|---:|
| unique | 100 | `duplicate_brute` | 157.975 | 162.183 | 193.506 | 128 |
| unique | 100 | `duplicate_seen` | 3.863 | 4.588 | 5.125 | 10,504 |
| early | 100 | `duplicate_brute` | 0.143 | 0.144 | 0.180 | 128 |
| early | 100 | `duplicate_seen` | 0.130 | 0.136 | 0.185 | 264 |
| unique | 500 | `duplicate_brute` | 3,826.016 | 3,911.426 | 3,922.184 | 252 |
| unique | 500 | `duplicate_seen` | 18.345 | 19.092 | 24.179 | 41,224 |
| early | 500 | `duplicate_brute` | 0.164 | 0.167 | 0.173 | 188 |
| early | 500 | `duplicate_seen` | 0.129 | 0.131 | 0.135 | 264 |
| unique | 1000 | `duplicate_brute` | 15,140.785 | 15,221.013 | 16,089.144 | 284 |
| unique | 1000 | `duplicate_seen` | 38.552 | 39.355 | 51.142 | 41,224 |
| early | 1000 | `duplicate_brute` | 0.167 | 0.169 | 0.170 | 188 |
| early | 1000 | `duplicate_seen` | 0.130 | 0.133 | 0.136 | 264 |

### 7.3 Interpret the observations

For unique inputs at n=1,000, the baseline's median is approximately 15.221 ms and the set scan's is 39.355 µs (0.039355 ms). The baseline-to-candidate ratio is about 386.77, corresponding to a 99.74% reduction in observed median core time in this specific configuration. At n=100 and n=500 the corresponding ratios are approximately 35.35 and 204.88. The ratio is not a universal constant: it changes with input size, duplicate location and environment.

For unique inputs, doubling n from 500 to 1,000 multiplies the baseline median by about 3.89 and the candidate median by about 2.06. This is consistent with the predicted quadratic and expected linear growth on this family. It is not proof of either asymptotic bound. The measurements are finite, and the hash-table cost model remains conditional.

For the early family, both algorithms require little core work. Sub-microsecond observations include Python call and loop overhead. At n=100 the observed timing ranges overlap, so a small apparent difference is not a robust general performance claim. No actual production distribution is known; a workload dominated by immediate duplicates may not benefit meaningfully from the additional set machinery.

The unique-input candidate peak at n=1,000 is 41,224 B (approximately 40.26 KiB), compared with 284 B for the baseline. The set needs memory to retain prior keys, while the baseline needs only a small amount of loop state. The equal candidate peak measurements at n=500 and n=1,000 do not imply constant auxiliary memory: table capacity changes in steps. The early family uses little additional storage. The measurements exclude pre-existing input objects and are not total memory usage.

### 7.4 Apply the decision criteria

| Requirement at n=1,000 | Baseline | Set candidate |
|---|---|---|
| Exact Boolean and no mutation on tested inputs | Pass | Pass |
| Median core time ≤100 µs on both selected families | Fail (unique: 15,221.013 µs) | Pass (unique: 39.355 µs; early: 0.133 µs) |
| Observed traced peak ≤65,536 B on both selected families | Pass | Pass |
| Actual target end-to-end latency and total process memory | Pending | Pending |

Decision: carry the set-based algorithm forward for the defined teaching workloads; it meets the local illustrative criteria. Retain the baseline as an independent simple reference and as an alternative to consider under severe auxiliary-memory constraints. Do not claim either algorithm meets a real one-second/64 MiB judge limit without target-scope evidence. Such limits are fundamentally different from the local 100 µs/64 KiB teaching criteria.

If the allowed observed traced peak were only 1 KiB for the unique n=1,000 input, the candidate would fail that criterion and the baseline would meet it in this run, but the baseline would still fail the same timing requirement. Neither candidate would satisfy both criteria. Investigate alternatives or renegotiate constraints; do not silently change exact answers to approximate answers or assume in-place sorting has constant extra space. An in-place sort would also violate the current no-mutation contract unless explicitly changed.

### 7.5 Limitations and next action

This is a single process-local experiment with deterministic artificial inputs. The fixed order, unknown host activity, unmeasured CPU scheduling/frequency and cache conditions, five batch observations per configuration, and single memory observation limit generalization. The local data do not characterize request latency distributions, realistic traffic, worst-case hash behavior, interpreter differences or deployment resource ceilings. There is no production-quality confidence interval or deployment guarantee. For a higher-stakes decision, repeat in the target environment with independent processes, reversed/randomized order, a representative workload mix, actual total-memory measurement and agreed error/latency criteria. Retain all results including regressions.

Suggested next check: learner independently adds a late-duplicate family and a seeded high-cardinality family, reproduces the experiment, and explains any divergence from the hypotheses. Status of those tasks is Pending; no learner results have been fabricated.

## 8. Advanced revisit — applied engineering benchmarks

These are design examples to revisit in the owning modules, not additional experiments claimed to have been run. Use F03 to plan and document them rather than trying to master the specialized techniques now.

| Engineering context | Legitimate comparison | Important measurements and guardrails |
|---|---|---|
| Backend cache or priority queue (17) | Existing operation sequence vs candidate implementation | Latency and throughput over equal hit/miss or operation mixes, correctness of eviction/order, memory and concurrency |
| Data processing and streaming (29) | Exact count/deduplication vs bounded-memory candidate | Input rate, cardinality, peak memory, error probability or estimation error, processing lag; exact/approximate contracts distinguished |
| Range queries (25) | Direct scan vs preprocessing/indexing | Build cost, update/query latency, memory, operation mix and correct range boundaries |
| Storage indexing (30) | Current access method vs proposed index | Build/update overhead, query latency, I/O, index footprint, cold/warm-cache behavior and result correctness |
| Similarity retrieval (31) | Exact nearest neighbors vs approximate index | Recall@k, latency, throughput, build time, index memory, identical query set and distance metric |
| AI agent scheduling (32) | Existing queue/scheduler vs candidate policy | Completion latency, throughput, waiting times/fairness, deadline misses, resource usage and failure rates |

### 8.1 Preprocessing versus query time

Suppose a direct query takes 2 ms and an indexed query takes 0.2 ms after a 100 ms build. These are illustrative numbers, not measured data. Ignoring updates and memory, q queries cost 2q ms directly or 100 + 0.2q ms indexed. The indexed method is faster when 100 + 0.2q < 2q, or q > 100/1.8 ≈ 55.56, so at least 56 queries. At 56 queries the modeled costs are 112 and 111.2 ms. If updates force rebuilding or memory is limited, the decision changes. Measure build, query and update phases separately and report end-to-end costs for the actual operation mix.

### 8.2 Quality-constrained comparison for AI retrieval

An exact nearest-neighbor reference defines a set of k relevant nearest IDs for a query under a fixed distance metric and agreed tie handling. For k > 0, recall@k = number of returned IDs also in that reference set divided by k, assuming k distinct reference IDs are available. Aggregate the per-query values across a representative fixed query set. If k=5 and a method returns four of the five true IDs, recall@5 = 4/5 = 0.8 for that query. Latency alone cannot reveal this quality loss.

Illustrative experiment: exact baseline recall@10 = 1.00 and p95 latency = 20 ms; candidate A recall@10 = 0.96 and p95 = 8 ms; candidate B recall@10 = 0.80 and p95 = 3 ms. If the predefined average recall requirement is ≥0.95 and p95 ≤10 ms, only A satisfies both among those hypothetical results. This example assumes identical corpus, distance metric, queries, tie policy, load and measurement scopes; it is not a claim about any retrieval product. Also evaluate build cost, updates, memory, failure rate and query subsets. If a task demands exact answers, neither approximate method is acceptable solely because its average recall is high.

### 8.3 From microbenchmark to production evidence

A service-level indicator (SLI) measures behavior; a service-level objective (SLO) sets an intended target; a service-level agreement (SLA) is an agreement with consequences or commitments. A local timing budget is none of these by itself. To evaluate a service, define the population of requests, observation window, error treatment, traffic rate, concurrency and measurement point (client/server). Load-test representative traffic in an authorized bounded environment. Measure throughput, latency percentiles, failure rates and saturation together. A higher throughput at the expense of unacceptable tail latency or dropped work is not necessarily an improvement.

For higher rigor, use a dedicated benchmarking harness such as `pyperf` when appropriate, separate independent runs, retain raw measurements, examine variability, and predefine regression thresholds. No installation is required here. Compare equivalent versions and workloads, record host conditions, and repeat a surprising result rather than select the most flattering run. Profiling identifies possible bottlenecks; then test changes with instrumentation disabled. For GPU or asynchronous device work, account for synchronization and transfers so a host-side enqueue duration is not mistaken for finished computation.

For cost optimization, translate measured throughput and resource utilization to a defined unit such as cost per successfully processed record only after obtaining the actual pricing/resource evidence. Do not convert microseconds alone into cloud savings. Batch size, utilization, idle capacity, quality and failure/retry behavior affect cost.

## 9. Common mistakes, troubleshooting and engineering judgment

| Symptom or mistake | Likely issue | Corrective action |
|---|---|---|
| Candidate wins but returns different answers | Contract or algorithm error | Stop; reduce the failing case, fix it, re-prove/retest, rerun measurements |
| Both implementations agree on an incorrect result | Shared specification error | Add independently reasoned expected results and review the contract |
| Timing includes random generation for only one method | Unfair measurement boundary | Precompute the same data, or include equivalent setup for both |
| Sorting benchmark becomes faster after first call | Input mutated, subsequent runs see sorted data | Supply fresh equivalent inputs and consistently account for copy cost |
| A single tiny run looks conclusive | Timer/call overhead, insufficient sample diversity | Calibrate batch size, add repetitions and input sizes |
| One observation is much slower | Possible host/runtime event or real workload behavior | Keep raw data, record conditions, repeat and investigate |
| Benchmarks vary between runs | Scheduling, cache, GC, runtime or environment changes | Record conditions; use controlled processes and repeated experiments |
| Timing is unexpectedly high while tracing | Instrumentation overhead | Separate timing and allocation measurements |
| Peak bytes reported below input size | Input allocated before tracing | Label traced scope; measure total process memory if needed |
| Same peak for two different input lengths | Capacity steps or measurement scope | Expand bounded size sweep, explain representation; do not infer O(1) memory |
| p99 reported from five batch averages | Wrong sample population | Collect actual per-request observations and document estimator |
| A graph of three timings is called proof of Big-O | Empirical trend confused with mathematical bound | Derive the model independently in F05 |
| Benchmark has no data rows or ends midway | Contract failure, interrupted process or environment error | Inspect exception, preserve partial run, correct cause and rerun |
| Candidate exceeds a memory limit | Extra data structures, copying or total process overhead | Measure the actual resource budget, compare alternatives and trade-offs |
| An approximate method is faster than exact | Possibly different quality contract | Set quality thresholds before comparison, use exact reference and measure both |

Keep measurement effort proportionate to the decision. A short algorithm exercise may need only a reasoned cost comparison and tests; a deployment-sensitive change requires a stronger measurement protocol. Never exhaust a shared machine to manufacture a worst-case measurement. Limit input sizes, protect data and credentials, and respect resource permissions. Do not alter benchmark code, remove inconvenient samples, weaken correctness tests or choose a deliberately poor baseline to exaggerate improvement.

If AI helped write the harness, record assistance. Inspect the diff, check that the baseline and candidate receive identical inputs, verify all assertions and expected values, rerun independently, and explain every measurement field without AI. A generated speedup claim is not evidence until verified.

## 10. Guided practice, independent exercises and mastery verification

### 10.1 Guided practice — reproduce the experiment

1. Predict which inputs require full scans and which terminate early. Write your predicted time and memory relationship before reading results.
2. Save the script in a clean directory, compile it, execute it and retain the original output with its metadata.
3. Verify 12 configurations, five timing observations for each and one peak per configuration. Inspect min/median/max against the raw values.
4. Recalculate the n=1,000 unique-input speedup and reduction using your own measurements, and the doubling ratios from n=500 to n=1,000. Convert traced bytes to KiB.
5. Explain at least three differences between your execution and the recorded example, or identify conditions that may explain differences if not observed. Do not invent a verified root cause.
6. Fill the blank F03 record with your own artifact paths, exact command and actual results. Use F15 to record a mistake and its corrective action if one occurs.

Expected evidence: the raw file, code version/hash, correct calculations and a short conditional conclusion. Timings do not need to match this example.

### 10.2 Independent tasks — attempt without the worked answers

| Task | Required deliverable |
|---|---|
| Late duplicate | Add `[0, 1, ..., n−2, 0]` for n≥2, state expected output independently, predict both algorithms' work based on their actual traversal order, and measure under the same protocol |
| Seeded high-cardinality workload | Construct a shuffled distinct list with a local random generator and a recorded seed; add a separate controlled-repeat family; record generator, seed, input values or reproducible artifact and distribution |
| Contract negative control | In a separate practice copy deliberately return the wrong Boolean on `[2,4,2]`; show that the pre-timing gate rejects it, restore code and verify a fresh run; do not retain the mutant as the intended solution |
| Strict memory budget | Use a hypothetical hard budget on the measured scope, compare both candidates, identify whether either meets both time and memory criteria, and explain what additional measurement a total process limit requires |
| Scope change | Add an equivalent public validation step to both algorithms; measure core-only and validated calls separately. Explain why early-return asymptotic work changes when validation scans the full input |
| Order effects | Run the same bounded comparison with algorithm order reversed and compare variability; do not erase either run |

For independent tasks do not just copy the provided conclusion. Predict behavior, write the workload and its correctness checks, run it, compare evidence and defend a decision. If you seek hints, label the attempt assisted and complete a fresh variant independently afterwards.

### 10.3 Advanced project practice

After module 25, compare scan-based range queries with a preprocessed data structure for at least two query/update mixes; report build, query and update costs, memory and correctness. After module 31, compare exact and approximate retrieval with a fixed corpus and query set, a quality threshold, latency and throughput, and explicit index-memory/build scope. For module 38, audit one of your prior experiments, reproduce it from a saved revision, and defend both the selected solution and a rejected alternative. These tasks depend on the respective owner lessons and are not prerequisites to complete introductory orientation.

### 10.4 Concept checks

Answer without looking at earlier sections; verify by explaining examples, not memorizing definitions.

- Why can an algorithm have better asymptotic complexity but be slower on small or early-exit inputs?
- What is the difference between a timing loop count and a repetition count? Why are five normalized samples not thousands of independent latency samples?
- What is measured by `tracemalloc`, and what important resources are outside this example's scope?
- Why must correctness and mutation checks occur before comparing speed?
- Why is a minimum observed time not a p99 latency guarantee? How would you design a request-level experiment?
- What changes if the algorithm mutates its input, or if a candidate produces approximate answers?
- When is a benchmark unnecessary, and when is a local benchmark insufficient?

### 10.5 Completion gate

| Competency | Evidence required to pass foundational working use |
|---|---|
| Contract and fairness | Independent expected results and side-effect checks; identical workloads and equivalent scope |
| Experimental design | Clear question, credible baseline, varied bounded inputs, predefined budgets and hypotheses |
| Reproducibility | Executable code, interpreter/environment, code hash or commit, command and raw observations |
| Timing and memory | Correct units and normalization, separate tracing, explicit GC and inclusion/exclusion policy |
| Interpretation | Correct ratios and trade-offs, distinction between model and empirical observation, honest limits |
| Independent transfer | A fresh family or algorithm comparison, retained evidence, and explanation without AI |

Pass all six checks for this introductory working-use gate. If a check fails, classify the cause (concept, contract, measurement, implementation, interpretation or evidence), revisit its prerequisite, correct the artifact without deleting failed attempts, and reassess with a fresh task. Record readiness in F13 and revision in F15. The gate is a curriculum learning check, not an industry certification or a replacement for the stage completion standard.

At initial orientation, awareness of the workflow and ability to interpret the simple example are sufficient; full execution and advanced metrics are revisited at their specified owners. No production-level load test, GPU benchmark or specialist retrieval experiment is required at entry. The final capstone should link the actual accepted evidence, not merely a filled template.

**End of F03 — Applied Algorithm Benchmark Template.**
