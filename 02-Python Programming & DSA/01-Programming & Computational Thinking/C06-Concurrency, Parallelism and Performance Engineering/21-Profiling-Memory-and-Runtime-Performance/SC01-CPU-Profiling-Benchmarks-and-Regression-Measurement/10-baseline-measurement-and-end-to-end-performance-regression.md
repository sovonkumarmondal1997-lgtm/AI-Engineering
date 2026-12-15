# Performance baselines, end-to-end measurement and regression prevention

**File:** `10-baseline-measurement-and-end-to-end-performance-regression.md`  
**Discipline:** 02-Python Programming & DSA → 01-Programming & Computational Thinking  
**Category:** C06-Concurrency, Parallelism and Performance Engineering  
**Module:** 21-Profiling-Memory-and-Runtime-Performance  
**Subcategory:** SC01-CPU-Profiling-Benchmarks-and-Regression-Measurement  
**Study position:** 04/16 in Module 21 (filename 10 is intentional); 25/37 in the supplied category schedule.  
**Runtime:** CPython 3.13 conventional build; all required exercises use only the standard library.  
**Estimated learning time:** 3–5 hours including independent work; additional time for remediation.

## 1. Purpose, prerequisites and learning outcomes

A customer does not care that a single line of Python became faster if a complete request still takes the same time, consumes too much memory, returns wrong results, or fails under load. In this lesson you will move from measuring individual operations to measuring a complete, precisely defined workflow. You will build an experiment that can support an engineering decision, and learn how to protect that decision against future regressions.

Previously, File 01 taught deterministic function-level profiling, File 02 taught statistical stack observations, and File 03 taught small repeated timings. Use these methods as diagnostic instruments; do not confuse any of them with proof that the application meets its performance requirements. This file completes SC01 and prepares you to reason about memory evidence in SC02. It does not require prior execution of Memray or knowledge of garbage-collector tuning, nor does it resolve prior profiling-tool prerequisites.

### Prerequisite self-check

| Knowledge to retrieve | Self-check | Remediation if unsure |
|---|---|---|
| Functions, loops, collection choices and complexity | Explain why a list of n items may use more memory than a running sum | Modules 04–05 |
| Binary/text file I/O, JSONL and exceptions | Explain why `with` closes a file on an exception; distinguish bytes and decoded text | Modules 06–07, 15 |
| Iteration and generators | Explain when a `yield` suspends an iterator | Module 12 |
| Duration measurement | Explain why a monotonic clock is appropriate for elapsed duration | Module 14, time utilities; File 03 |
| Functional tests and regression checks | Write a test that detects a wrong aggregate and a malformed input | Modules 09, 20 |
| Operational constraints | Distinguish process CPU time, available cores and wall time | Computer Fundamentals, Modules 18–19 |
| Profilers | Explain self vs cumulative time and why sampling misses short calls | Files 01–02 |

If you cannot explain the first five checks or reproduce a basic timing experiment, revise those topics before the guided lab. You need not install an external profiler to complete the required standard-library experiment, but must separately remediate any outstanding File 02 hands-on competency.

By the end, you should be able to define a measurable performance requirement, choose a workload and measurement boundary, construct a reproducible baseline, profile a bottleneck, compare equivalent implementations, distinguish latency/throughput/memory/CPU demand, interpret variability, implement an automated decision policy, and defend an optimization or a decision to reject it. You will also explain why the same benchmark result may not transfer to another machine or business workload.

**Study sequence:** theory → worked calculations → predict results → guided coding → run tests → collect evidence → interpret → independent modifications → assessment → mastery review. Do not skip the correctness step.

## 2. Performance engineering from first principles

Imagine an ingestion application receives a file, reads records, parses JSON, checks its schema, aggregates a number, and returns a summary. A report that measures only `json.loads()` does not include file access, validation, aggregation or cleanup. Even a dramatic improvement to one function may contribute little to total latency. The question is not simply whether code is fast, but whether the agreed workload meets its requirements at an acceptable resource cost.

| Term | Meaning | Example question |
|---|---|---|
| Performance objective | Desired measurable behavior under specified conditions | Can a 100,000-record local file be processed in at most one second? |
| Performance requirement | Agreed acceptance rule with measurement boundary, workload, conditions and threshold | On a designated runner, every one of seven post-warm-up batch runs must take ≤1 s |
| Baseline | Versioned reference implementation, fixture, environment, method and measurements | Commit A, fixture digest X, seven raw durations, CPython 3.13.x |
| Candidate | Proposed change evaluated against that reference | Commit B replaces list accumulation with a running aggregate |
| Benchmark | Repeatable workload and method for measuring an outcome | Time open → parse → validate → reduce → close |
| Regression | Worsening of a required behavior relative to a comparable reference or budget | Candidate takes materially longer on the same workload |
| Performance budget | Explicit resource or time ceiling, or throughput floor | ≤128 KiB peak traced allocations within a specified lab measurement scope |
| Bottleneck | Resource or stage that limits the objective in the measured workload | Parser consumes most observed execution time |
| Measurement noise | Variation that is not reliably attributable to the proposed change | Scheduling interruptions cause different durations for identical code |

A baseline is not just a number. A number without its input, environment, implementation version, scope and measurement procedure cannot establish a defensible comparison. A historical baseline is a versioned artifact; a same-session A/B reference is a fresh control. Use both where feasible.

### 2.1 The evidence-driven loop

```text
Agree contract, workload and budgets
             |
             v
Functional tests + representative fixture + environment record
             |
             v
Measure reference without profilers ----> retain raw observations
             |
             v
Profile separately ----> identify evidence + formulate hypothesis
             |
             v
Change one factor ----> rerun unchanged correctness tests
             |                      |
             |                  failure -> reject/fix
             v
Re-measure A/B and resources in comparable conditions
             |
             v
Check budget, relative regression, noise and trade-offs
     |                |                    |
   accept          reject             inconclusive
     |                |                    |
 record ADR       revert/fix         improve experiment
     |
 version baseline; automate regression checks; monitor in use
```

The order is a logical engineering process rather than a claim that a profiler must always be the very first instrument. If an optimization hypothesis arises from code inspection (e.g. a list retains every record), use an appropriate resource measurement to check it. Never infer a memory improvement solely from a CPU profile, or infer a latency improvement solely from fewer allocations. The lab contains a prepared candidate to make the experiment reproducible; in independent work establish your own baseline and investigate before changing it.

## 3. Measurement boundaries and representative workload design

### 3.1 Four scopes, four different conclusions

| Scope | Included | Excluded | Use |
|---|---|---|---|
| Microbenchmark | Small operation, controlled inputs | Most application overhead | Compare local operations |
| Component benchmark | One complete component call | Other components and external service layers | Find scaling or resource bottlenecks |
| End-to-end batch benchmark | Complete agreed local batch transaction | Unspecified external work | Validate application workflow |
| Service load test | Client-observed requests at a defined load | Anything outside declared measurement scope | Tail latency, errors, saturation and throughput |

Our end-to-end workflow is **open file → read bounded physical lines → decode UTF-8 → parse JSON → validate → aggregate → close file → return `(count, sum)`**. Interpreter startup, imports, fixture generation, hashing, correctness comparison by harness, report formatting and disk writes of the report are excluded. This is an end-to-end benchmark of that *defined parser workflow*, not of the complete operating system, a production data platform, or a remote service. A CLI-startup experiment would instead time the process launch through exit, including imports, argument handling and output. A durability experiment would include its specified output persistence policy; a successful `write()` alone is not a proof of persistence to storage.

```text
outside timed region                 timed region                   outside
fixture + hash + warm-up   | open -> read -> parse -> validate       | verify
                           | -> reduce -> close -> return            | report
                           ^ clock starts                            ^ clock stops
```

Always identify whether latency is client-side or server-side, whether queue time is included, whether file caches are warm, and whether initialization belongs to the operation. Moving work outside the boundary to improve a score is invalid unless the actual application contract permits that move and its cost is separately reported. A candidate that skips validation is not an equivalent optimization.

### 3.2 Build a workload matrix, not a single convenient input

Use small, typical, large and adverse workloads based on observed or explicitly assumed input characteristics. For a data pipeline, relevant axes include number of records, bytes per record, schema mix, invalid-record rate, cardinality, compression, encoding, disk/cache state and output size. For a service, include arrivals, concurrency, request size, connection reuse, dependency latency and error rate. For ML inference, include batch size, input sequence length, precision, warm-up and model/device configuration. Do not use actual private production data in a local exercise. Generate synthetic data that preserves the features relevant to the hypothesis.

This lesson uses the following bounded synthetic fixtures:

| Fixture | Count | Distribution | Reason |
|---|---:|---|---|
| `1000-cycle` | 1,000 | Integers 0–100 cyclically | Fixed overhead and small input |
| `100000-cycle` | 100,000 | Same distribution | Scaling and reference-list retention |
| `100000-skew` | 100,000 | 100 at every tenth index; otherwise 0 | Same record count, different values and byte lengths |

These patterns are deterministic and intentionally simple, not representative of all JSONL traffic. Each line contains a single small integer. Test invalid records separately for correctness rather than quietly excluding errors from a production-like metric. A later project can add varied lengths, Unicode and error workload scenarios with an explicit failure policy. Compare A and B on each exact same fixture, not A on one distribution and B on another. Keep fixture generator version, byte count and SHA-256 digest; hashing detects accidental differences, not whether data is representative or trustworthy.

### 3.3 Performance contract example

For this educational experiment, assume the service owner wants to reduce transient Python allocation while preserving batch completion. We choose a maximum observed batch duration of 0.1 s at 1,000 records and 1 s at 100,000 records, plus a maximum observed candidate peak traced allocation of 128 KiB. These are **illustrative lab budgets**, not universal targets, not promises for your computer, and not actual business requirements. The reference and candidate must return the same exact count and integer sum or both raise the specified validation error. Later, the engineering owner should justify the budget using workload arrival rates, user needs, memory limits, concurrent requests and headroom, and approve changes to it outside the benchmark execution itself.

## 4. Clocks, metrics and resource utilization

### 4.1 Wall time versus CPU time

Use `time.perf_counter_ns()` for elapsed duration and `time.process_time_ns()` for CPU time attributable to the current process (user + system CPU time, excluding sleeping/waiting time). Subtract the start from the end; an absolute reading is not a timestamp. Nanosecond integer representation does not imply nanosecond accuracy. Query `time.get_clock_info()` to learn properties such as reported resolution and underlying implementation. `time.time()` is a calendar-oriented wall clock and can be adjusted; it is not the best clock for measuring intervals. For threads or processes, remember the measurement scope: process CPU time includes threads in that process but does not automatically include child-process work. `time.thread_time_ns()` can measure the current thread when supported; it is not needed for the sequential lab.

A process might spend 0.2 seconds executing and 0.8 seconds waiting for I/O in a one-second window. Its process CPU-to-wall ratio is 0.2 or about 20% of one logical CPU-equivalent. That is an average over the measured window, not a timeline or an exact breakdown of I/O, locks and scheduler delays. If four threads consume four CPU-seconds in one wall second, process CPU-to-wall can be near 400%. A normalized utilization percentage divides by the defined effective capacity (e.g. a known quota), with the denominator stated. Native threads, child processes and GPUs require the appropriate additional measurement scope. Logical CPU count is not the same as cores, usable capacity or quota. Container throttling and shared-host contention can distort comparisons.

### 4.2 Latency, throughput, errors and saturation

Latency is the time to finish one operation as observed at a specified boundary. Throughput is completed units per unit time (records/s, bytes/s, requests/s). A batch of 100,000 records completed in 0.25 s has throughput 400,000 records/s. That does not mean each individual record had latency 2.5 microseconds; it is a reciprocal average rate for that batch. Two overlapping requests may each have a duration of 1 s while aggregate throughput is 2 requests/s. Never add concurrent request durations to obtain the overall observation window.

For a service, measure successful throughput, errors, rejected work, queue depth, CPU utilization, memory and downstream saturation alongside latency. A service dropping half its requests can appear faster if you count only successful responses. Keep offered load, accepted and completed counts, failure policy and timeouts visible. A service under open-loop arrivals may show queue growth as offered load exceeds capacity; a closed-loop test that sends the next request only after the last completes can hide overload because it reduces offered load as latency increases. This awareness is sufficient here; full distributed load generation is owned by later backend/SRE disciplines.

### 4.3 Percentiles and distributions

If 100 independent representative request durations are sorted ascending, the nearest-rank p95 is the observation at rank `ceil(0.95 × 100) = 95` (one-based). The p99 is rank 99. Other quantile estimators interpolate; specify the method. A percentile of request latencies is not a percentile of throughput or CPU time. With only seven batch timings the nearest-rank p95 and p99 are both the largest observation. Lab results therefore report median and min/max, not fabricated service tail-latency precision. Even 100 samples give weak tail evidence for p99, especially when correlated or unrepresentative; use sufficiently many independent or appropriately analyzed observations for a tail objective and preserve timeouts/errors separately. Do not average p99s from machines to obtain the pooled p99; use compatible histograms or the underlying observations.

Example (illustrative): 99 requests take 100 ms and one takes 10 s. The mean is `(99 × 0.1 + 10)/100 = 0.199 s`, the median is 0.1 s and the nearest-rank p99 is 0.1 s. The maximum is 10 s. One extreme failure may be hidden even by p99; it matters how many requests and which percentile method you use. A budget may need separate timeout, error and maximum-duration policies.

### 4.4 Memory measurements are not interchangeable

| Metric | What it answers | What it cannot prove |
|---|---|---|
| Peak traced Python allocations | Maximum size of currently traced allocation blocks since tracing began (or peak reset) | Total resident RAM, all native/GPU allocations |
| Current traced allocations | Size of traced live blocks at a measurement instant | A leak without repeated evidence and ownership reasoning |
| RSS | Resident process memory pages as reported by OS | Pure Python allocations or unique ownership of all shared pages |
| Virtual memory | Mapped/reserved virtual address space | Physical RAM consumption |
| Peak RSS / high-water mark | Highest reported resident usage for a defined process lifetime | Peak just for the current function in a reused process |

This lab starts `tracemalloc` immediately before the batch and stops after recording peak. Allocations made before tracing are not included; tracing itself adds overhead and its own bookkeeping. It is not a total memory measurement or a memory leak diagnosis. Future File 04 develops snapshots and retained-allocation investigations; File 05 introduces native-aware allocation tracing. In production, collect OS-level or cgroup memory metrics using their documented accounting and separate process/device measurements when required. On Unix-like platforms `resource.getrusage().ru_maxrss` is a process-lifetime high-water measure with platform-specific units, not a portable per-call byte counter. Do not silently convert it as though every OS uses the same unit. For a comparable peak RSS test use fresh processes and record the scope and units. Avoid mixing tracemalloc timings with uninstrumented latency comparisons.

### 4.5 Worked mathematics (illustrative, not lab results)

Suppose a reference needs 0.50 s for a batch and a candidate needs 0.40 s with the same output. Let A = reference duration, B = candidate duration, N = records.

- Absolute duration change: B − A = −0.10 s = −100 ms.
- Relative duration change: (B − A)/A × 100 = −20%. Negative means faster for duration.
- Duration reduction: (A − B)/A × 100 = 20%.
- Speedup: A/B = 1.25×. This is a ratio, not a percentage.
- For N = 100,000, throughput rises from 200,000 to 250,000 records/s. Relative throughput gain is 25%, not 20%, because its denominator is the old rate.
- If traced peak drops from 800 KiB to 200 KiB, reduction = `(800−200)/800 × 100 = 75%`. One KiB is 1,024 bytes; MB and MiB are not interchangeable.

If the reference CPU time is 0.30 s and candidate CPU time is 0.30 s, a wall-time improvement is not proof of CPU savings. If CPU demand decreases but queue time grows, user latency can still worsen. An illustrative cost model using CPU-seconds per successful record can compare compute work under matched conditions, but actual cloud billing depends on allocated capacity, minimum billing increments, utilization, other resources and contract. Do not equate process CPU time directly to billed cost.

A useful bottleneck estimate: if a stage accounts for fraction f of total duration and improves by factor s, with other work unchanged and serial, the predicted speedup is `1 / ((1−f) + f/s)`. If f = 0.2 and s = 2, this gives `1/0.9 = 1.111…×`. Even eliminating that stage entirely gives at most `1/0.8 = 1.25×` under these assumptions. Overlap, contention and changes in other stages invalidate the simple model. It is a hypothesis, not evidence of the new measured speed.

## 5. Repeatability and the baseline lifecycle

### 5.1 Establish a stable protocol

1. Define semantic contract and correctness oracle; test both implementations before performance claims.
2. Pin reference code version, Python executable/version/build, dependencies, configuration, worker counts and operating conditions. Record fixture digest and input size/distribution. Keep benchmark harness version too.
3. Decide cold versus warm. Warm up explicitly when studying steady-state, and label what is warm (process, caches, interpreter, connections). Cold startup is a different objective; use a fresh process and measure cache state separately if necessary. Do not flush system-wide caches or change CPU governor in a shared environment.
4. Measure A/A controls: run the same reference twice in each pair to see variation without an implementation change. Separate this from A/B comparisons. Alternate A/B and B/A order to distribute order bias; seven pairs leave one extra A-first pair, so a different starting order or balanced larger study may be appropriate.
5. Use consistent GC policy, profiler off, same fixture, same worker count and no intentionally competing tasks. Record each raw measurement, not only best or selected runs. Warm-up results are separate and not silently included.
6. Capture CPU profile and memory in separate passes. If you need an OS memory benchmark, use separate scoped processes or tools, not a guessed conversion from traced bytes.
7. Compute robust summaries and uncertainty. A median is less sensitive to extreme observations than the mean, but does not remove bias. Min/max describe this sample only. Do not treat the min as typical user experience or the seven-pair range as a confidence interval.
8. Evaluate budgets and relative changes using a written, predeclared decision policy. If results are inconclusive, improve isolation, increase meaningful workload duration, increase repetitions or redesign the workload; retain earlier runs and explain why the follow-up is justified.
9. Store the candidate result, reference result, raw evidence and decision in a versioned benchmark artifact. Promote a new baseline only after approval; never automatically overwrite it on every run.

### 5.2 Common confounders and internal mechanisms

| Confounder | How it changes measurement | Response |
|---|---|---|
| CPU frequency, thermal state, power policy | Same instructions may complete at different rates | Record settings when available; compare in stable conditions |
| OS scheduling and cgroup quotas | Time waiting to run increases elapsed duration | Check CPU-time/wall ratio, quota, host contention; no unsupported causal certainty |
| File cache and storage | First read may differ from subsequent reads | Distinguish cold/warm; alternate order, use the same file |
| Interpreter adaptation and imports | Early calls may behave differently from steady state | Warm both; record runtime; benchmark startup separately |
| GC and allocation | Work may trigger collections at different points | Keep policy identical; record pre-run collection; use separate GC investigation later |
| Native thread pools | Hidden workers change CPU demand and oversubscription | Pin library settings and worker counts; record CPU quota |
| Data shape and skew | Branches, bytes, cache, validation and output retention change | Matrix and identical fixture digest for each pair |
| Instrumentation | Trace/profiler work changes execution and memory | Separate diagnostic measurements |
| Measurement harness | Printing, hashing, generating, setup may contaminate timing | Explicit boundary; same clock overhead; verify outside timed region |
| Environment drift | Different binary, OS or dependency may change semantics or speed | Invalidate or separately label incomparable baseline |

Use a benchmark manifest rather than an informal screenshot: workload spec, exact commands, environment metadata, source commit or script hash, clock type, order, repeats, warm-up, GC, profile mode, raw samples, budgets, failures and known limitations. For this lab, collect process CPU time simultaneously with wall time; the tiny clock-call overhead is shared by both, not assumed to be zero. The wall interval includes two CPU-clock readings; the CPU interval is slightly narrower. For extremely short operations use the microbenchmark methods of File 03.

### 5.3 Regression policies and uncertainty

An absolute budget and a relative regression rule answer different questions. A faster candidate may still fail the service requirement. A candidate may meet the budget but consume more resources than the baseline, creating future capacity risk. Some regressions may be intentionally accepted (e.g. a security fix) only after authorized trade-off review and explicit budget decision.

Here is the **predeclared teaching policy** implemented in the harness:

- For each workload, take seven A/A pairs with identical reference code. Calculate the maximum absolute fractional change `noise = max(abs(A2/A1 − 1))` across those pairs. This deliberately conservative empirical envelope is not a statistical confidence interval or bound on future noise.
- Use `tolerance = max(0.05, noise)` as the relative slowdown tolerance. The 5% minimum meaningful change and 15% maximum tolerable A/A variation are chosen instructional parameters. A real team would derive limits from independent repeated calibration sessions and operational headroom, approve them beforehand, and revisit them only through policy review.
- In the A/B pairs compute each change `B/A − 1`. Do not confuse the median paired relative change with the ratio of separate medians; both are useful but generally not equal. Report both and raw values.
- First reject if any observed candidate duration or traced peak exceeds the lab's absolute budget. If the noise envelope is greater than 15%, mark inconclusive rather than increasing tolerance until a result passes. If all paired changes exceed tolerance, report `FAIL_REGRESSION`; if all are at or below tolerance, report `PASS_OBSERVED`; otherwise report `INCONCLUSIVE_OVERLAP`. This range-based heuristic is intentionally strict and often inconclusive. It does not guarantee any probability of future regressions or detect changes common to both implementations.
- Treat invalid or missing evidence as an error. Gate mode returns nonzero for any outcome other than `PASS_OBSERVED`. Distinguish measured budget failure from insufficient evidence when interpreting the report. Never retry endlessly until green.

Example (illustrative): A/A variation peaks at 3%, so tolerance is 5%. All seven A/B slowdowns of 8–10% yield `FAIL_REGRESSION` if budgets otherwise pass. If slowdowns range from −2% to +8%, the envelope crosses the threshold: inconclusive. A/A variation of 18% is too noisy for this lab even if candidate looks faster. A candidate that exceeds 128 KiB peak fails the memory budget regardless of faster durations. Note that a threshold for regression is directional; this rule does not certify a speedup, only whether observed slowdown exceeds tolerance. The metric direction must be reversed when higher throughput is the comparison target.

Real regression detection may use paired effects, multiple runs on independent runners, robust intervals, appropriate statistical tests and effect-size requirements. A small p-value does not imply operational significance; lack of significance does not prove equivalence. Do not copy this heuristic as a production SLO. In a shared environment start with reporting, not automatic merge blocking, until stability and thresholds are validated.

## 6. Guided lab — complete local parser workflow

**Difficulty:** intermediate to advanced. **Objective:** preserve functionality while measuring an allocation-reduction hypothesis, comparing two input scales and two distributions, and automating a conservative regression decision. **Prerequisites:** §§1–5 plus previous SC01 lessons. **Execution model:** sequential, one process, no threads, network, native dependencies, paid accounts or GPU. A laptop with CPython 3.13 and modest free disk/RAM is sufficient; the actual lab does not guarantee that every device meets the illustrative time budget.

### 6.1 Safety, setup and contract

Use a new local scratch directory (not additional curriculum folders). Copy the three named code blocks below into files there. Use `python --version` and `python -c "import sys, sysconfig; print(sys.version); print(sysconfig.get_config_var('Py_GIL_DISABLED'))"` to check your environment. On Windows use the Python launcher `py -3.13` if `python` resolves elsewhere; on Unix a `python3.13` executable may be available. Use one interpreter consistently. No package installation is needed. Keep the scratch folder private; paths and profiler outputs may contain local metadata. Only use generated files; no network paths, device files or external untrusted input. Do not run benchmarks in an already instrumented notebook/kernel. If your environment differs, label the result rather than pretending it is comparable.

The parser accepts UTF-8 JSONL, one JSON object per physical line, at most 256 bytes including any newline, at most 100,000 records. The only field is `value`, an integer in `[0,100]`; booleans and floats are invalid. Duplicate `value` keys follow Python decoder's last-key-wins policy (chosen for alignment with the roadmap); nonstandard `NaN`/infinities are rejected even if a subsequent key would replace them. Whitespace around the object and CRLF are allowed, blank lines are invalid, final newline optional, empty file valid. Invalid inputs raise `ValueError` at the first invalid record (record cap checked before decoding the excess record); I/O errors propagate. No partial aggregate is returned. Neither function modifies inputs. File access and close are within both functions. Parser errors contain line number or a record-limit explanation rather than raw input. Error causes remain available in a local traceback; do not expose arbitrary tracebacks or sensitive input in production logs.

`readline(257)` bounds the amount returned per read and allows detection of a line over 256 bytes before decoding it. The lab intentionally handles only regular, local, finite files. A read-size bound does not guarantee a deadline on an arbitrary blocking stream. The record cap bounds input work and the reference list. Maximum accepted content is 100,000 × 256 bytes = 25.6 MB (decimal), with at most one additional bounded read before rejection. Actual generated files are much smaller. Limit the benchmark run to 120 seconds; a slower machine may hit that limit, in which case report incomplete evidence rather than increasing it blindly. Do not run several copies in parallel. `TemporaryDirectory` handles ordinary success and exception cleanup; an external forced kill may leave a temporary directory, so inspect and remove only the scratch data you own. Report files in the scratch directory may be overwritten by shell redirection; choose fresh filenames for each run. Stop if disk space or system responsiveness is compromised.

### 6.2 Data path and hypothesis

```text
                     shared validated iterator
local file -> bounded read -> decode -> JSON parse -> schema -> yield value
                                                                |
                         +--------------------------------------+
                         |                                      |
       A: list of n references -> len, sum        B: count += 1; total += value
                         |                                      |
                         +------------ (count, sum) ------------+
```

Reference A materializes all validated integers, then reduces them. Candidate B reduces immediately. Both call the same validation code and must have identical results/errors. For n accepted records of length ≤ L, both traverse O(nL) bytes; JSON parse cost depends on content and is bounded here by the line limit. The reference retains O(n) references (plus any retained integer objects), while the streaming reducer retains a fixed number of state values for this bounded contract, in addition to current record, decoder and file buffers. In a generalized unbounded workload, integer bit lengths can grow with count/sum and retained state may grow; do not claim constant bytes for arbitrary streaming algorithms. CPython may reuse small integers, so list overhead is not necessarily n distinct integer objects. Both have O(n) record-processing operations here; streaming removes the list but adds Python-level increments each iteration. The main hypothesis is lower peak traced allocations, not guaranteed faster execution. CPU profile can tell us if decoding dominates; separate memory evidence must justify the allocation claim.

### 6.3 Create `bench_target.py`

Predict the output for three lines `0`, `100`, `7` represented as JSON objects: `(3, 107)`. Predict the empty-file result. Explain why `isinstance(True, int)` is not appropriate for this exact schema, and why `readline()` without a size would defeat the record-byte limit.

```python
"""Bounded local JSONL parser: two equivalent reducers."""
import json
from pathlib import Path

MAX_LINE = 256
MAX_RECORDS = 100_000


def reject_constant(token):
    raise ValueError(f"non-JSON constant: {token}")


def values(source):
    number = 0
    while raw := source.readline(MAX_LINE + 1):
        number += 1
        if number > MAX_RECORDS:
            raise ValueError("record limit exceeded")
        if len(raw) > MAX_LINE:
            raise ValueError(f"line {number}: too long")
        try:
            obj = json.loads(raw.decode("utf-8"), parse_constant=reject_constant)
            if (type(obj) is not dict or set(obj) != {"value"}
                    or type(obj["value"]) is not int
                    or not 0 <= obj["value"] <= 100):
                raise ValueError("expected exactly one integer value in 0..100")
        except (ValueError, RecursionError) as exc:
            raise ValueError(f"line {number}: invalid record") from exc
        yield obj["value"]


def baseline(path):
    with Path(path).open("rb") as source:
        data = list(values(source))
    return len(data), sum(data)


def streaming(path):
    count = total = 0
    with Path(path).open("rb") as source:
        for value in values(source):
            count += 1
            total += value
    return count, total


def make_fixture(path, n, pattern="cycle"):
    if type(n) is not int or not 0 <= n <= MAX_RECORDS:
        raise ValueError("invalid fixture size")
    if pattern not in {"cycle", "skew"}:
        raise ValueError("unknown pattern")
    # Exclusive creation: never overwrite an existing fixture.
    with Path(path).open("xb") as out:
        for i in range(n):
            value = i % 101 if pattern == "cycle" else (100 if i % 10 == 0 else 0)
            out.write(f'{{"value":{value}}}\n'.encode("ascii"))
    if pattern == "cycle":
        cycles, remainder = divmod(n, 101)
        total = cycles * 5050 + remainder * (remainder - 1) // 2
    else:
        total = ((n + 9) // 10) * 100
    return n, total
```

**Walkthrough:** `values` is a generator receiving an already-open file. Its caller owns the file with a context manager; this keeps the file lifecycle explicit. A generator yields only validated values. `baseline` constructs a complete list before sum; `streaming` updates two variables for each yielded value. The fixture generator uses exclusive create mode to avoid silently overwriting an existing input. The oracle for the cycle pattern is independent arithmetic: sum 0 through 100 = 5050; for n = 103, one cycle + 0 + 1 = 5051. For the skew pattern, `(n+9)//10` is the count of multiples of 10 among indices 0 through n−1. This checks the generated data without trusting either reducer. Hashing and oracle calculation are outside the measurement scope.

### 6.4 Create `benchmark.py`

This script implements the experiment and emits a machine-readable JSON report. Do not modify budgets after inspecting results. First predict which measurements will change and which will stay similar.

```python
"""Run from a fresh interpreter in an authorized scratch directory."""
import argparse
import cProfile
import gc
import hashlib
import io
import json
import math
import os
from pathlib import Path
import platform
import pstats
import statistics as st
import sys
import sysconfig
import tempfile
import time
import tracemalloc

from bench_target import baseline, streaming, make_fixture

REPEATS = 7
MEM_REPEATS = 3
CASES = ((1_000, "cycle"), (100_000, "cycle"), (100_000, "skew"))
# Illustrative lab policy, not an industry standard.
BUDGETS = {"1000-cycle": (0.1, 128 * 1024),
           "100000-cycle": (1.0, 128 * 1024),
           "100000-skew": (1.0, 128 * 1024)}


def verify(fn, path, expected):
    actual = fn(path)
    if actual != expected:
        raise RuntimeError(f"wrong output: {fn.__name__}: {actual} != {expected}")
    return actual


def timed(fn, path, expected):
    gc.collect()  # outside the boundary; same policy for both
    w0 = time.perf_counter_ns()
    c0 = time.process_time_ns()
    actual = fn(path)
    c1 = time.process_time_ns()
    w1 = time.perf_counter_ns()
    if actual != expected:
        raise RuntimeError("incorrect timed result")
    return {"wall_ns": w1 - w0, "cpu_ns": c1 - c0}


def peak_bytes(fn, path, expected):
    gc.collect()
    tracemalloc.start(1)
    try:
        actual = fn(path)
        _, peak = tracemalloc.get_traced_memory()
    finally:
        tracemalloc.stop()
    if actual != expected:
        raise RuntimeError("incorrect memory-run result")
    return peak


def pairs(left, right, path, expected):
    samples = []
    for i in range(REPEATS):
        order = ("A", "B") if i % 2 == 0 else ("B", "A")
        functions = {"A": left, "B": right}
        row = {"order": "".join(order)}
        for label in order:
            row[label] = timed(functions[label], path, expected)
        samples.append(row)
    return samples


def paired_changes(rows):
    return [row["B"]["wall_ns"] / row["A"]["wall_ns"] - 1 for row in rows]


def summarize(rows, label, records):
    wall = [row[label]["wall_ns"] / 1e9 for row in rows]
    cpu = [row[label]["cpu_ns"] / 1e9 for row in rows]
    middle = st.median(wall)
    return {"wall_median_s": middle, "wall_min_s": min(wall),
            "wall_max_s": max(wall), "cpu_median_s": st.median(cpu),
            "records_per_s_at_median": records / middle}


def decide(control, changes, candidate_wall, candidate_peaks, wall_budget, memory_budget):
    """Conservative teaching gate; not a confidence interval or universal SLO."""
    if (len(control) != REPEATS or len(changes) != REPEATS
            or len(candidate_wall) != REPEATS or len(candidate_peaks) != MEM_REPEATS
            or not all(math.isfinite(x) for x in (*control, *changes, *candidate_wall,
                                                  *candidate_peaks, wall_budget, memory_budget))
            or any(x <= -1 for x in (*control, *changes))
            or any(x <= 0 for x in candidate_wall)
            or any(x < 0 for x in candidate_peaks)
            or wall_budget <= 0 or memory_budget <= 0):
        raise ValueError("incomplete or invalid evidence")
    noise = max(abs(x) for x in control)
    tolerance = max(0.05, noise)  # 5% minimum meaningful slowdown, chosen for this lab
    if max(candidate_wall) > wall_budget or max(candidate_peaks) > memory_budget:
        outcome = "FAIL_BUDGET"
    elif noise > 0.15:  # refuse to normalize away >15% observed A/A variation
        outcome = "INCONCLUSIVE_NOISE"
    elif min(changes) > tolerance:
        outcome = "FAIL_REGRESSION"
    elif max(changes) <= tolerance:
        outcome = "PASS_OBSERVED"
    else:
        outcome = "INCONCLUSIVE_OVERLAP"
    return {"outcome": outcome, "noise_bound": noise, "tolerance": tolerance,
            "paired_median_change": st.median(changes),
            "paired_min_change": min(changes), "paired_max_change": max(changes)}


def read_optional(path):
    try:
        return Path(path).read_text(encoding="utf-8").strip()
    except OSError:
        return None


def environment():
    return {"python": sys.version, "implementation": platform.python_implementation(),
            "platform": platform.platform(), "machine": platform.machine(),
            "gil_build_flag": sysconfig.get_config_var("Py_GIL_DISABLED"),
            "gil_enabled": getattr(sys, "_is_gil_enabled", lambda: None)(),
            "logical_cpus": os.cpu_count(),
            "usable_cpus": getattr(os, "process_cpu_count", os.cpu_count)(),
            "cgroup_cpu_max": read_optional("/sys/fs/cgroup/cpu.max"),
            "cgroup_memory_max": read_optional("/sys/fs/cgroup/memory.max"),
            "gc_enabled": gc.isenabled(), "gc_thresholds": gc.get_threshold(),
            "wall_clock": vars(time.get_clock_info("perf_counter")),
            "cpu_clock": vars(time.get_clock_info("process_time"))}


def run():
    if sys.getprofile() is not None or sys.gettrace() is not None or tracemalloc.is_tracing():
        raise RuntimeError("use an uninstrumented fresh Python process")
    if not gc.isenabled():
        raise RuntimeError("run with normal GC enabled")
    report = {"environment": environment(), "protocol": {"version": 1,
              "warmups_per_function_per_case": 1, "timed_pairs": REPEATS,
              "memory_repeats": MEM_REPEATS, "gc_collect_before_runs": True,
              "cache": "warm-ish, same file, not cold-cache controlled"}, "cases": {}}
    with tempfile.TemporaryDirectory(prefix="perf-2110-") as directory:
        for n, pattern in CASES:
            key = f"{n}-{pattern}"
            path = Path(directory) / f"{key}.jsonl"
            expected = make_fixture(path, n, pattern)
            digest = hashlib.sha256(path.read_bytes()).hexdigest()  # outside timer, bounded fixture
            for fn in (baseline, streaming):
                verify(fn, path, expected)  # warm-up and correctness
            # Diagnose first, outside all timing runs. Candidate supplied as guided hypothesis.
            profile_text = None
            if key == "100000-cycle":
                profiler = cProfile.Profile()
                profiler.runcall(verify, baseline, path, expected)
                buffer = io.StringIO()
                pstats.Stats(profiler, stream=buffer).strip_dirs().sort_stats("cumulative").print_stats(12)
                profile_text = buffer.getvalue()
            control = pairs(baseline, baseline, path, expected)
            comparison = pairs(baseline, streaming, path, expected)
            peaks = {"A": [], "B": []}
            for i in range(MEM_REPEATS):
                order = (("A", baseline), ("B", streaming))
                for label, fn in (order if i % 2 == 0 else order[::-1]):
                    peaks[label].append(peak_bytes(fn, path, expected))
            a, b = (summarize(comparison, label, n) for label in ("A", "B"))
            wall_budget, memory_budget = BUDGETS[key]
            decision = decide(paired_changes(control), paired_changes(comparison),
                              [row["B"]["wall_ns"] / 1e9 for row in comparison],
                              peaks["B"], wall_budget, memory_budget)
            report["cases"][key] = {"records": n, "bytes": path.stat().st_size,
                "sha256": digest, "expected": expected, "control_pairs": control,
                "comparison_pairs": comparison, "baseline": a, "candidate": b,
                "speedup_ratio_of_medians": a["wall_median_s"] / b["wall_median_s"],
                "peak_traced_bytes": peaks, "profile": profile_text,
                "budgets": {"wall_s": wall_budget, "peak_traced_bytes": memory_budget},
                "decision": decision}
    return report


def main():
    parser = argparse.ArgumentParser()
    parser.add_argument("--gate", action="store_true", help="nonzero unless all cases pass")
    args = parser.parse_args()
    report = run()
    print(json.dumps(report, indent=2, allow_nan=False))
    if args.gate and any(c["decision"]["outcome"] != "PASS_OBSERVED"
                         for c in report["cases"].values()):
        return 1
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

**Read the harness in order:**

1. `run()` refuses an already traced/profiled/debugged process and requires the ordinary GC-enabled environment. It records version, build, GIL state when supported, CPU count, optional Linux quota/memory settings and clocks. Missing fields are `null` rather than invented. Linux cgroup files here are a best-effort view of the mounted cgroup root, not a portable effective-resource discovery routine. Record actual hardware, OS, commit, frequency policy and container placement separately if known.
2. Temporary fixtures have a digest, size and independent oracle. Both functions warm up once and verify correctness. On the large cyclic fixture a separate `cProfile` run supplies diagnostic call counts and elapsed statistics. Profiling is not part of the uninstrumented wall/CPU samples. In a real optimization task inspect a reference profile before implementing the candidate; this teaching script already supplies both for reproducibility.
3. `timed` collects garbage outside the interval, records wall and process CPU time, calls the reducer and validates its returned tuple outside the interval. This lab deliberately measures after an explicit collection; production GC schedules may differ. GC remains enabled during the timed workload. Do not generalize the results to a workload with a different GC policy.
4. `pairs` uses A/A control first and then A/B with alternating order. It records each pair's order and both clocks. A/A captures same-code variation in this session; it does not prove the noise distribution is stationary. A/B results share process state, so the seven pairs should not be called statistically independent observations.
5. `peak_bytes` begins tracing before invoking the reducer, gets peak while still tracing and stops in `finally` even when a parser fails. The correctness check follows. It expects exclusive ownership of tracing, which `run()` verifies at entry. There are three memory observations for each function, in a different phase from timing. The output lists raw bytes, not RSS. `tracemalloc` has its own overhead; don't compare memory-run time with the unprofiled timing.
6. `summarize` converts nanoseconds to seconds and derives throughput from the median duration. `decide` compares paired wall-time changes and the separate memory peaks with predeclared limits. It validates evidence and refuses a noisy control. It does not attempt statistical hypothesis testing. For higher assurance, validate more report metadata, retain a fixed external policy and use independent runs on a dedicated runner.
7. The report records all samples and decisions. In report-only mode a valid report returns 0 even if a budget fails; an exception returns nonzero. In gate mode any nonpass decision returns 1. A nonzero exit with no report may instead mean test failure, invalid evidence or timeout; never label it a measured regression without inspecting the evidence.

### 6.5 Create `test_benchmark.py`

Tests must verify behavior before any performance comparison. The parser tests exercise normal, empty, boundary, invalid, resource-cap and cleanup behavior; the gate tests use synthetic numbers to exercise deterministic decision branches. Mocking the clock or substituting test inputs for regression-policy logic is appropriate only to verify policy behavior. Do not claim those numbers are actual timing samples. All timed/peak measurements in the benchmark use real clocks/tracing. `unittest` assertions remain active when the interpreter is run with optimization; benchmark checks use explicit exceptions rather than `assert` that might be disabled.

```python
import io
from pathlib import Path
import tempfile
import unittest
from unittest.mock import patch
from contextlib import redirect_stdout
import tracemalloc

from bench_target import baseline, streaming, make_fixture, values
from benchmark import decide, verify, peak_bytes, paired_changes, summarize, main


class ParserTests(unittest.TestCase):
    def setUp(self):
        self.directory = tempfile.TemporaryDirectory()
        self.addCleanup(self.directory.cleanup)
        self.path = Path(self.directory.name) / "input.jsonl"

    def test_valid(self):
        for raw, expected in ((b"", (0, 0)), (b'{"value":0}\n{"value":100}', (2, 100)),
                              (b'{"value":3,"value":7}\r\n', (1, 7)),
                              (b'{"value":1}' + b" " * 244 + b"\n", (1, 1))):
            with self.subTest(raw=raw):
                self.path.write_bytes(raw)
                for fn in (baseline, streaming):
                    self.assertEqual(fn(self.path), expected)

    def test_invalid(self):
        for raw in (b'{"value":true}', b'{"value":101}', b'{"value":-1}', b'{"value":1.0}',
                    b'{"value":NaN}', b'{"value":0,"other":1}', b'{}', b'[]', b'null',
                    b'{"value":', b'\xff', b'\n', b'{"value":1}' + b" " * 246,
                    b'{"value":3}\n{"value":false}'):
            with self.subTest(raw=raw):
                self.path.write_bytes(raw)
                errors = []
                for fn in (baseline, streaming):
                    with self.assertRaises(ValueError) as ctx:
                        fn(self.path)
                    errors.append(str(ctx.exception))
                self.assertEqual(*errors)

    def test_fixtures(self):
        for n, pattern, expected in ((103, "cycle", (103, 5051)), (11, "skew", (11, 200))):
            with self.subTest(pattern=pattern):
                self.assertEqual(make_fixture(self.path, n, pattern), expected)
                for fn in (baseline, streaming):
                    self.assertEqual(fn(self.path), expected)
                with self.assertRaises(FileExistsError):
                    make_fixture(self.path, n, pattern)
                self.path.unlink()
        for n in (-1, 100_001, True):
            with self.assertRaises(ValueError):
                make_fixture(self.path, n)

    def test_record_cap_and_bounded_read(self):
        with patch("bench_target.MAX_RECORDS", 2):
            with self.assertRaisesRegex(ValueError, "record limit"):
                list(values(io.BytesIO(b'{"value":1}\n' * 3)))
        source = io.BytesIO(b"x" * 2000)
        with self.assertRaisesRegex(ValueError, "too long"):
            list(values(source))
        self.assertEqual(source.tell(), 257)

    def test_file_cleanup_after_failure(self):
        for fn in (baseline, streaming):
            source = io.BytesIO(b'{"value":1}\n{"value":false}')
            with patch("bench_target.Path.open", return_value=source):
                with self.assertRaises(ValueError):
                    fn(self.path)
            self.assertTrue(source.closed)

    def test_wrong_output_rejected(self):
        with self.assertRaisesRegex(RuntimeError, "wrong output"):
            verify(lambda _: (0, 0), self.path, (1, 1))

    def test_tracer_cleanup(self):
        def fail(_):
            raise ValueError("injected")
        self.assertFalse(tracemalloc.is_tracing())
        with self.assertRaisesRegex(ValueError, "injected"):
            peak_bytes(fail, self.path, (0, 0))
        self.assertFalse(tracemalloc.is_tracing())


class GateTests(unittest.TestCase):
    def outcome(self, control, changes, wall=0.1, peak=100):
        return decide(control, changes, [wall]*7, [peak]*3, 1, 200)["outcome"]

    def test_all_decisions(self):
        for control, changes, expected in (([0.01]*7, [-0.02]*7, "PASS_OBSERVED"),
                ([0.02]*7, [0.08]*7, "FAIL_REGRESSION"),
                ([0.01]*7, [0.02]*6+[0.08], "INCONCLUSIVE_OVERLAP"),
                ([0.2]*7, [-0.1]*7, "INCONCLUSIVE_NOISE")):
            with self.subTest(expected=expected):
                self.assertEqual(self.outcome(control, changes), expected)
        self.assertEqual(self.outcome([0]*7, [-0.1]*7, wall=1.1), "FAIL_BUDGET")
        self.assertEqual(self.outcome([0]*7, [-0.1]*7, peak=201), "FAIL_BUDGET")

    def test_cli_exit_policy(self):
        for outcome, gate, expected in (("PASS_OBSERVED", True, 0),
                                        ("INCONCLUSIVE_NOISE", True, 1),
                                        ("FAIL_BUDGET", True, 1),
                                        ("FAIL_REGRESSION", False, 0)):
            report = {"cases": {"fixture": {"decision": {"outcome": outcome}}}}
            args = ["benchmark.py"] + (["--gate"] if gate else [])
            with patch("benchmark.run", return_value=report), patch("sys.argv", args):
                with redirect_stdout(io.StringIO()) as out:
                    self.assertEqual(main(), expected)
                self.assertIn(outcome, out.getvalue())

    def test_invalid_evidence(self):
        for control in ([0]*6, [float("nan")]*7):
            with self.assertRaises(ValueError):
                self.outcome(control, [0]*7)

    def test_calculations(self):
        rows = [{"A": {"wall_ns": 2_000_000_000, "cpu_ns": 1_000_000_000},
                 "B": {"wall_ns": 1_000_000_000, "cpu_ns": 500_000_000}}]*7
        self.assertEqual(paired_changes(rows), [-0.5]*7)
        self.assertEqual(summarize(rows, "B", 100)["records_per_s_at_median"], 100)


if __name__ == "__main__":
    unittest.main()
```

### 6.6 Execute, trace and verify

From the scratch directory run:

```bash
python -m unittest -v test_benchmark
python -c "import subprocess,sys; sys.exit(subprocess.run([sys.executable,'benchmark.py'],timeout=120).returncode)" > report.json
python -m json.tool report.json
```

The `subprocess.run` wrapper limits the child execution to 120 seconds (process creation and cleanup can affect the total elapsed boundary). A timeout raises an exception and must be treated as incomplete evidence. On failure inspect output and temporary data; do not rerun blindly. The test suite should pass all 11 methods. The JSON report should contain three cases, seven control and seven comparison pairs each, and three separate memory readings for each implementation. The two 100,000-record fixtures should return `(100000, 4999545)` for cycle and `(100000, 1000000)` for skew; the 1,000-record fixture should return `(1000, 49545)`. Derive the expected sums yourself from the generator. Do not require exact execution times or memory figures across machines.

To examine the profile and a decision without printing the entire JSON, use these read-only commands in your scratch directory:

```bash
python -c "import json; d=json.load(open('report.json',encoding='utf-8')); print(d['cases']['100000-cycle']['profile'])"
python -c "import json; d=json.load(open('report.json',encoding='utf-8')); print({k:v['decision'] for k,v in d['cases'].items()})"
```

For a gate-mode run with new evidence, rather than rewriting `report.json`:

```bash
python -c "import subprocess,sys; sys.exit(subprocess.run([sys.executable,'benchmark.py','--gate'],timeout=120).returncode)" > gate-report.json
```

The gate might fail for valid data and correct code. Inspect `decision.outcome`; do not disable the gate to pass the exercise. In this controlled lab a report that concludes inconclusive is a legitimate result, and a hard-gate run is optional on a noisy machine. Record the actual exit status (`$?` in POSIX shells or `$LASTEXITCODE` in PowerShell immediately after the command). The report-only command is required. `--gate` policy behavior is also tested without relying on actual fluctuating clocks.

**Debugging checkpoints:** if an import fails, confirm all three files and the working directory. If a JSON report is empty or incomplete, check stderr for an exception/timeout; do not treat missing data as zero. If both versions disagree with the oracle, examine the fixture pattern, field validation and reduction; don't weaken tests. If GC/tracing errors occur, start a fresh process instead of silently stopping someone else's tracer. If the file cap is hit, reduce input or use the specified workload; never increase bounds without an explicit reason. If a wrong-output exception arises before a report is printed, it is not a valid performance measurement.

### 6.7 Read the observed results, not the hoped-for result

The following is one actual local example from the embedded scripts. Your values will differ. The full raw observations and fixture digests belong in your own evidence report. CPython 3.13.5, conventional GIL-enabled Linux x86-64, five usable logical CPUs reported, cgroup quota four CPU-equivalents and memory limit 4 GiB; shared environment, frequency and thermal conditions not controlled. Seven A/A pairs and seven A/B pairs per case, three separate memory runs per implementation. Warm-ish cache, GC enabled with pre-run collection. The benchmark produced a complete JSON record; this is not a production performance certification.

| Fixture | A median ms (min–max) | B median ms (min–max) | A/B CPU median ms | A/B records/s | Speedup A/B |
|---|---:|---:|---:|---:|---:|
| 1000-cycle | 2.431 (2.321–2.876) | 2.360 (2.283–2.788) | 2.426 / 2.356 | 411,281 / 423,680 | 1.030× |
| 100000-cycle | 228.921 (218.213–233.807) | 231.318 (224.590–254.810) | 228.675 / 231.082 | 436,833 / 432,306 | 0.990× |
| 100000-skew | 222.665 (209.803–229.146) | 228.190 (221.527–256.135) | 222.194 / 227.954 | 449,106 / 438,231 | 0.976× |

| Fixture | A median peak bytes | B median peak bytes | Observed peak reduction | A/A maximum change | A/B paired range | Policy outcome |
|---|---:|---:|---:|---:|---:|---|
| 1000-cycle | 26,771 | 17,924 | 33.05% | 42.50% | -17.94% to +18.15% | `INCONCLUSIVE_NOISE` |
| 100000-cycle | 818,866 | 17,891 | 97.82% | 13.92% | -3.73% to +16.77% | `INCONCLUSIVE_OVERLAP` |
| 100000-skew | 818,879 | 17,901 | 97.81% | 19.43% | -0.10% to +22.08% | `INCONCLUSIVE_NOISE` |

The large cyclic reference had 1,500,039 function calls in its separate profile. `values` had approximately 0.590 s cumulative elapsed time in that profiled execution; `json.loads` was called 100,000 times and accounted for approximately 0.411 s cumulative time. The full profile took 0.601 s. These inclusive times overlap: do not sum them. The profile implicates parsing/validation rather than the final summation alone. The exact relative overhead of profiling is not measured by comparing this one instrumented run against a median of another phase; it is enough to see why profiling is not the acceptance timer. Removing the list does not remove JSON parsing. A CPU optimization would need a distinct hypothesis with validation semantics preserved.

On the large cyclic fixture the candidate's median peak is 17,891 bytes versus 818,866 for the reference. Calculation: `(818866−17891)/818866 × 100 ≈ 97.82%`. This is a strong *observed traced-peak reduction in this lab*; it is not a 97.82% reduction in process memory, cost or all native allocations. The result is consistent with removing a retained list of references. Small integers are reused on this CPython implementation, so do not assume the baseline allocated a separate integer for every value. The large skew fixture gives similar memory evidence. Three peak samples are not a distribution of future production peaks.

The candidate's large cyclic median duration is slightly worse: `(0.231317751−0.228920501)/0.228920501 × 100 ≈ 1.05%` longer. Candidate speedup ratio is ~0.990×, not an improvement. The paired changes cross the predeclared tolerance. For small and skew cases the A/A envelope exceeds the noise ceiling. All candidate observations satisfy the illustrative absolute time and traced-memory ceilings, but **none of the three timing decisions establishes a relative pass**. Do not present the small case's observed median speedup as a proven gain. The appropriate decision is to retain the candidate as a promising memory-first change and request more stable timing evidence before approving the combined gate. Do not automatically promote the candidate or lower the test threshold. A memory-first design might be chosen if its performance policy is explicitly reviewed and the new evidence meets that policy.

### 6.8 Evidence review and troubleshooting drill

For each fixture, inspect the raw A/A and A/B pair orders, wall samples, CPU samples, memory samples and independent oracle. Calculate the range and median by hand for one case; reconcile your results with the report. Explain why the candidate may be slower even while using less retained memory. Compare the CPU and wall times only within their declared scopes. Identify at least two confounders and propose an experiment to distinguish them. If your own result differs from the example, retain both observations, verify fixture digests and do not invent a cause. After analysis, modify exactly one factor (e.g. workload pattern, not the comparison boundary) and rerun the tests and experiment; record the change and preserve the original results.

**Lab deliverables:** three scripts, unchanged test results, raw JSON report(s), fixture hashes, environment and command transcript, handwritten calculation, interpretation of the profile and memory scope, decision memo and a small diff from your independent modification. Successful execution is insufficient. Acceptance requires all 11 test methods, exact oracle for every case, complete raw measurement counts, explicit uncertainty classification, no fabricated results and an explanation of any timeout/unsupported platform. A valid inconclusive result is acceptable learning evidence; a production acceptance claim is not.

## 7. Performance regression automation and CI design

### 7.1 A practical architecture

A benchmark suite has two different kinds of verification: deterministic correctness tests (fast, every change) and empirical performance experiments (noisy, environment-sensitive). They should have distinct jobs. A clean test run does not prove a performance requirement; a faster run cannot excuse a failed contract. Use CI to preserve evidence, not as a mechanism to search for favorable numbers.

```text
source revision + pinned harness + fixture recipe + policy
                        |
             correctness and negative tests
                        |
                   if successful
                        v
           scheduled/controlled performance runner
                        |
     reference build -> A/A calibration -> candidate A/B
                        |
         raw JSON + manifest + logs + test result
                        |
     budget failure | relative failure | inconclusive | pass
                        |
       preserve artifact; owner reviews before baseline promotion
```

**Illustrative CI command sequence** (local commands, also usable as steps in an approved CI system; no CI infrastructure is required for this lesson):

```bash
python -m unittest -v test_benchmark
# Execute the next step only if tests succeed.
python -c "import subprocess,sys; sys.exit(subprocess.run([sys.executable,'benchmark.py'],timeout=120).returncode)" > ci-report.json
```

Use a report-only job on ordinary shared runners. On a dedicated stable runner with a reviewed policy, replace the second command with the `--gate` version from §6.6. The job must preserve the JSON and logs even if the gate exits 1 (configure your CI artifact upload/finally step accordingly); it should differentiate failure to produce evidence from a budget failure. Run trusted code in a restricted workspace with no unnecessary secrets/network privileges, especially on persistent self-hosted runners. Do not expose those runners to unreviewed external pull requests. Pin runner image or system configuration, interpreter patch and dependencies where possible. Record changes and invalidate comparisons across incompatible versions. Keep timeouts, maximum input sizes, storage retention, access and cleanup policies. Do not grant the benchmarking job permission to silently change policy or reference data.

### 7.2 Same-session control versus historical regression

The supplied script compares two functions from the same source tree. This is useful when selecting a design but can miss a regression in shared code: if both A and B suddenly decode each line twice, the A/B ratio may barely change. Absolute budgets might catch a large enough regression, but smaller changes could pass. A real cross-revision gate needs a versioned reference implementation and an unchanged harness/fixture/contract; do not compare just two code branches that share the newly changed parser.

A defensible release workflow is:

- Store the accepted source commit, build/dependency lock, harness revision, fixture digests, approved thresholds, raw results and measured environment in a reference record. Require review and explicit approval to change these.
- Build the reference and candidate in isolated, matched workspaces using the same runner configuration and dependency policy. For interpreter-upgrade tests, treat interpreter version as the experimental variable and do not conflate with a source-code change. Run the same independent correctness and holdout tests against both artifacts.
- Interleave separate fresh-process or component measurements for the reference and candidate where meaningful. Reproduce the same initialization boundary, cache policy, resources and workload. This cross-revision harness is an independent extension, not implemented by the supplied two-function comparison.
- Use independent calibration sessions and performance-owner-approved thresholds; keep both historical trends and same-session control. If the runner or fixture changes, deliberately rebaseline after an equivalence review, preserving prior versions.
- Fail or hold release on an applicable budget failure or convincing regression. Escalate an inconclusive result for controlled retest, not for automatic green. Keep authorized exception records (e.g. security mitigation with performance cost) and define expiry or follow-up.
- After rollout, monitor relevant production metrics and rollback policy; a local experiment cannot certify live system behavior. No production monitoring platform is required here.

In a large team the CI owner maintains runner reproducibility, the component owner maintains correctness and performance hypotheses, the performance owner approves budgets and calibration policy, and the release owner decides promotion. For a solo developer you must still perform these roles as separate explicit decisions. Optional mature tools such as pyperf can help collect process-level repeated measurements and summarize variation; they do not replace contract, workload selection or reviewed budgets. The required lab does not install or run them.

### 7.3 Regression investigation playbook

| Signal | First check | Next controlled experiment |
|---|---|---|
| Latency increases but CPU stable | Queueing, I/O/cache, scheduler, throttling, dependencies | Match cache/arrival policy and collect relevant OS counters |
| CPU increases and profile call counts increase | Accidental duplicate work, larger inputs, feature/config change | Profile same fixture and compare call counts and self/inclusive time |
| Peak traced memory increases | Larger temporary structure or retained state | Separate allocation snapshots in File 04; check buffer and result cardinality |
| RSS grows but traced peak stable | Native/allocator behavior, process lifetime, sharing | Scoped fresh-process RSS and native-aware diagnosis later |
| Only one input distribution regresses | Data-dependent path or input-size mismatch | Reproduce that distribution; check hashes, sizes and contract |
| Both A and B regress | Shared helper change or environment drift | Compare pinned historical revision using matched runner |
| A/A too noisy | Unstable runner, clock boundary too short, cache/GC differences | Repeat on isolated runner or longer workload; retain previous runs |
| Output differs | Functional regression or broken oracle | Stop performance evaluation and diagnose correctness first |
| Missing report or timeout | Execution failure, permissions, resource limits | Inspect logs and cleanup; do not treat missing metric as fast |

For each incident write: symptom, scope, evidence, alternative hypotheses, one controlled intervention, tests, repeated measurement, remaining uncertainty, decision and rollback plan. Do not infer causation solely from a correlated counter. A profiler may guide you to a function but not establish that changing it improves the user-facing objective.

## 8. Engineering applications and trade-offs

| Discipline | Example measurable workflow | Important constraints |
|---|---|---|
| Software engineering | CLI reads configuration, transforms a file and writes output | Startup vs steady-state, correct error code, maintainability |
| Data engineering | Read, validate and aggregate batches | Throughput, memory, malformed records, data skew, backpressure |
| Backend engineering | Client-observed API request including queue and response | Tail latency, errors, arrival rate, downstream dependencies |
| Distributed systems | Complete job including inter-node exchange and retries | Node resources, coordination, network and failure policy; local CPU time alone inadequate |
| DevOps/SRE | Release regression job on pinned runner | Noise, reproducibility, budget, artifact retention and rollback |
| ML/MLOps | Preprocessing + inference + postprocessing | Accuracy/quality equivalence, batch size, model version, warm-up, device memory |
| GenAI/agentic engineering | Retrieval + tool calls + generation + output validation | Time to first token vs total time, tokens/s, tool failure, token/API cost, quality guardrails |
| AI infrastructure | Model-serving or training-data pipeline under defined load | CPU/GPU/device metrics, throughput at target quality, allocation and utilization, actual billed resource model |

For example, replacing a Python preprocessing loop in an ML service may reduce CPU time while increasing request batching delay. Use a benchmark of the entire specified path and ensure output quality and error handling remain acceptable. For GPU workloads, asynchronous device dispatch can make a host timer measure submission rather than completed work; use device synchronization/appropriate events under a defined method (advanced AI infrastructure subject, not a required exercise here). For LLM applications, fewer tokens or faster completion may change response quality; correctness includes output contracts and evaluation quality, not just successful HTTP responses. This local Python lesson establishes the transferable experimental reasoning, not expertise in distributed load testing, hardware profiling, or AI evaluation.

## 9. Independent coding and engineering exercises (no full solutions)

All exercises use the scratch workspace and synthetic inputs only. Follow the same CPython 3.13, standard-library, single-process, bounded input (≤100,000 records, ≤256 bytes/line), 120-second per benchmark limit and temporary cleanup policy. Do not use real customer data, shared system tuning, or costly infrastructure. Retain tests and raw observations; label unavailable measurements. Use a separate scratch copy before modifying guided code. The exercises progress from interpreting evidence to designing your own experiment. Attempt without AI before asking for review. Hints are not solutions.

### E1 — Reconstruct a benchmark report (beginner)

**Goal:** implement your own report summarizer instead of calling `summarize` or `decide`. Read a trusted local `report.json` from the lab. Produce a human-readable table of fixture sizes, median/min/max wall times, median CPU time, throughput, paired change range and median traced peaks. Validate required fields, units, observation counts and positive durations before calculating. Reject an incomplete or invalid report with a nonzero exit code, not a fake zero value. Use a size cap on input (e.g. 1 MiB) and read only your own report. Add unit tests for a tiny known fixture, missing fields, zero duration and truncated input. **Hints:** separate parsing from computation; sort observations and consider how to calculate even-sized medians; distinguish ratio-of-medians from median-of-ratios. **Acceptance:** reproduce all case summaries within rounding error, explain the metric boundary and preserve the source report. Deliver code, tests and a manual calculation. This is an analysis program, not a new timed experiment.

### E2 — Detect non-equivalent optimizations (intermediate)

**Goal:** discover how a candidate that skips validation or truncates input can appear fast. In a disposable copy introduce one deliberate semantic defect, then write at least two independent tests that expose it, including a valid edge case and a malformed record after a valid one. Verify that the benchmark harness rejects the wrong result or the correctness gate fails. Restore correct code, rerun the original and new tests, then optionally remeasure. **Hints:** compare exact error policy as well as outputs; test with a holdout fixture that differs from the generator; avoid timing known-broken candidates as evidence of valid speed. **Acceptance:** show failure before repair and successful restoration, no deleted or weakened tests, document why a fast but wrong implementation is ineligible. Do not alter the original lesson file.

### E3 — Workload sensitivity and independent control (intermediate)

**Goal:** test a distinct synthetic JSONL distribution that preserves schema, e.g. valid varied whitespace lengths, with two sizes within limits. Generate an independent arithmetic oracle and record digest. Change only workload shape; preserve boundary, validation, repeat counts, warm-up and memory-run separation. Run seven A/A and A/B pairs and three separate peak observations for each reducer per case. Predict what might happen to parsing cost, then inspect profile and raw timing evidence. Include maximum-size valid line and oversized invalid tests. **Hints:** hold logical count constant while varying physical bytes; separate hypotheses about bytes from values; compare exact same generated file per pair. **Acceptance:** complete report with matched fixtures, tests and justified outcomes; identify one limitation and one confounder. Do not promise your timing will improve.

### E4 — Calibrate a regression policy (advanced)

**Goal:** redesign the lab's decision policy to fit an explicitly stated hypothetical performance requirement. Use at least two distinct calibration sessions of seven pairs (each bounded by the execution limit) on the same environment; derive a justified noise/threshold policy before testing a separate candidate session. Keep all sessions. Implement a pure decision function with unit tests covering pass, budget failure, relative failure, overlap, unstable controls and invalid/missing data. Do not derive the acceptance threshold from the candidate results. If calibration is too noisy, report inconclusive and propose controlled remediation. **Hints:** separate meaningful effect from noise; set maximum acceptable tolerance using headroom; distinguish false passes from false alarms. **Acceptance:** predeclared written policy, calibration evidence, deterministic policy tests and unmodified candidate evidence. No claim of statistical confidence unless you justify the estimator and assumptions.

### E5 — Diagnose a shared-code regression and design a historical gate (advanced)

**Goal:** demonstrate why the same-checkout A/B comparison may miss a shared parser regression. Work in isolated reference and candidate scratch copies. Introduce one correctness-preserving additional operation in the shared parser of the candidate copy, bound work and keep all tests. Predict which metric may change. Use the same fixture recipe, test contract and independent oracle, run the identical measurement boundary with a fixed harness against both reference and candidate. Implement a small manifest describing reference and candidate script hashes, same runner, fixture hashes and configuration, and reject incompatible metadata. **Hints:** pin reference before making a change; avoid measuring interpreter startup if it wasn't in the defined boundary; use a subprocess timeout; compare historical reference with the changed version, not merely A versus B in the changed version. **Acceptance:** exact correctness, complete matched observations (or documented inconclusive), reviewable diff, regression decision and rollback instructions. If only design is feasible on your machine, identify the unexecuted portions and do not mark practical mastery passed. This prepares for the later integrated streaming parser project; it does not replace that project.

## 10. Knowledge assessment (attempt independently)

Answer these questions in your own words and include a calculation or diagram where appropriate. No answer key is supplied before an independent attempt.

1. What components must be recorded to turn a single duration into a reproducible baseline?
2. How does a component benchmark differ from a full request or batch benchmark? Draw the lab's timed region.
3. A workflow takes 800 ms and the candidate takes 600 ms. Compute absolute and relative duration changes, speedup and throughput change for 2,000 records.
4. Process CPU time is 1.8 s while elapsed time is 1.0 s. Under what conditions is that possible? Why is this not necessarily 180% of the whole machine?
5. Why does a seven-run median not provide a reliable production p99 estimate? Explain the nearest-rank method.
6. Why is a repeated A/A control useful? Give two reasons it cannot guarantee a future noise bound.
7. What can go wrong if candidate receives cached data but baseline receives cold data?
8. Why are a profiler duration and an unprofiled benchmark duration different types of evidence? Interpret a high cumulative-time function with low self time.
9. How can the streaming reducer improve traced peak allocation yet lose throughput? What does RSS add to the investigation?
10. A candidate is 8% slower while a predeclared tolerance is 5%. Some paired results are below tolerance and some above. Explain what the teaching policy would decide and what additional evidence you need.
11. Why does a fast candidate that fails malformed-input validation have no valid performance improvement claim?
12. Describe how an A/B experiment from one code tree might miss a regression in shared code, and design a cross-revision check.
13. Why should an approved performance baseline not be automatically updated after each CI execution?
14. A service's p99 improves but error rate doubles. What should an engineer measure before accepting that change?
15. Explain why a local traced-memory reduction does not establish total cloud cost savings.

## 11. Evidence, AI-assisted coding verification and mastery

### 11.1 Your evidence template

Create a private scratch note with the following fields. Do not add a new required file to the curriculum tree.

```text
Exercise / implementation / source revision or hash:
Objective, metric directions, workload and measurement boundary:
Approved illustrative or real budgets; rationale and calibration protocol:
Runtime executable/version/build/GIL; OS; CPU model/usable cores/quota; RAM:
Dependencies, worker counts, GC, clocks, cache state, profiler modes:
Fixture generator/version, byte size, count, distribution, SHA-256:
Independent correctness oracle; tests, edge cases, deliberate failure evidence:
Commands, exit status, warmups, order, repetitions, raw report location:
Wall, CPU, throughput, traced peak (scope/units); range and median:
Profile observations and optimization hypothesis (not causal proof):
Control variability; paired changes; budget/regression decision:
Unexecuted checks, uncertainty, confounders and reproducibility limitations:
Trade-offs, decision owner, rollback and baseline promotion policy:
AI assistance used; independently verified claims; unaided modification:
```

### 11.2 Verification of AI-generated performance code

Do not delegate the judgment of speed or correctness to a coding assistant. Read the original contract and explain the benchmark boundary line by line. Check that no operations moved outside the measured region asymmetrically. Compare tests with the original test file; detect removed assertions, skipped failure cases, over-mocking and fabricated report output. Check the fixture and oracle independently; trace a record manually. Recompute the key percentages from raw data and distinguish elapsed and CPU time. Check that no instrumentation is active in timing runs, and verify that the memory tracer stops after failure. Inspect a diff for shared-code changes and for any post-hoc policy modification. Add a holdout case without AI assistance, demonstrate that it detects a deliberately wrong implementation, then restore and rerun. Finally explain your own code changes and interpret your own observations without relying on a generated conclusion. Report unresolved uncertainty rather than asking an assistant to invent a passing result.

### 11.3 Mastery gate

You may treat the file as learned only when you can independently:

- Explain baseline, workload, measurement boundary, CPU/wall time, throughput, percentiles and traced peak memory with original examples.
- Execute the guided tests and produce all required raw observations on a suitable local runtime (or document a blocker and remediate it before claiming practical mastery).
- Recompute at least one case's statistics and percentage changes, justify the predeclared gate, and explain an inconclusive result without converting it to a pass.
- Complete E1–E3 and at least one of E4–E5 unaided, including negative tests and a reviewable modification. Complete the remaining advanced exercise before the integrated module project; do not claim that an unexecuted exercise is mastered.
- Give a short oral/written defense of a performance decision, including correctness, noise, resource limits, security, maintainability and rollback. Explain the difference between a local result and a production guarantee.
- Answer at least 12 of 15 conceptual questions accurately as a suggested learning checkpoint, with all critical distinctions (CPU vs wall, correctness, memory metrics, measurement variability and regression policy) correct. This is a lesson-level recommendation; use the approved module completion gate when available.

If you fail a critical distinction, return to the relevant section, repeat the exercise on an independently chosen fixture and explain the corrected reasoning. A successful benchmark invocation alone is not mastery. A valid regression or inconclusive result is compatible with mastery if the experiment and interpretation are sound; the engineering gate and learning gate are different.

## 12. Curriculum navigation

- Previous topic: `03-timeit-and-microbenchmark-pitfalls.md` in SC01. Reuse it for small experiments, not end-to-end claims.
- Next scheduled topic: `SC02-Memory-Allocation-Garbage-Collection-and-Streaming/04-tracemalloc-and-memory-leak-hunting.md` (Module 21 position 05/16). It develops snapshot comparison, retention and allocation attribution beyond the peak measurement used here.
- Revisit this lesson in File 11 (memory versus throughput) and File 07 (CPython optimization idioms). Files 08–09 introduce native integration only after a measured hypothesis justifies it. The project `Projects/01-profile-and-optimize-a-streaming-parser.md` integrates profiling, memory and regression evidence; this guided lab is not the complete project.
- Stage-level transfer: streaming log processing toolkit and production Python application. Later Data Engineering, backend, SRE, ML/MLOps and AI infrastructure courses extend these local methods to distributed, production and device-specific workloads.
