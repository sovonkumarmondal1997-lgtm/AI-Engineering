# Practice questions — Profiling, Memory and Runtime Performance

**Module 21 · C06 — Concurrency, Parallelism and Performance Engineering**  
**Scheduled position:** 37/37 category; 16/16 module.  
**Baseline:** conventional CPython 3.13; record exact patch, platform, build and actual GIL state when executing.  
**Purpose:** independent retrieval practice, code reasoning, quantitative analysis, investigation, implementation and technical defense. This is an assessment bank, not an additional technical lesson or completed project.

## 1. How to use this bank

Read [module orientation](README.md) and the eleven linked lessons before attempting their corresponding questions. Use [the project guide](Projects/README.md), [the project specification](Projects/01-profile-and-optimize-a-streaming-parser.md) and [completion gate](completion-gate.md) for the authoritative project constraints and progression rules. All mandatory gate statuses remain pending until evidence is assessed. This file is the scheduled D06 question bank; D06 also requires independent defense of fresh variants from each subcategory and resolution of mandatory gaps.

Attempt questions in the three stages below. The 100 prompts are grouped by difficulty, then by competency in recommended study order. Start with the foundational questions without AI or a solution key. For code reading, write your prediction and reasoning before running the snippet, then compare actual output. Intermediate questions use the supplied figures, not measured production data. For advanced practical questions, use your own small synthetic fixtures and independently implement/test the requested work. Documentation may be used after the first attempt; declare the exact assistance and changes. No complete solutions appear here. Do not consult the separate reviewer report's answer rubric until you have recorded your independent attempt. Ask your reviewer for a new variant after reviewing feedback.

**Important distinction:** All numeric profiler extracts, benchmark timings, allocation values and cost models in the prompts are synthetic exercise inputs unless the question explicitly asks you to gather your own actual results. They are not measurements from your project, nor proof of a performance improvement. Exact deterministic outputs may be predicted, but time, memory size and scheduling outcomes must be observed rather than invented.

For each response use the following evidence ledger (copy the row for each question):

| Question | Date / revision | First independent answer or prediction | Evidence reference (actual result or not run) | Confidence / gap | Feedback and reassessment |
|---|---|---|---|---|---|
| Q___ | Pending | Pending | Pending | Pending | Pending |

For calculation questions show units, formula, denominator, substitution and result; round only at the end (two decimal places is generally enough). For conceptual questions state mechanism, scope, assumptions, counterexample and engineering consequence. For design and debugging questions write a hypothesis, a falsifying test, expected and actual evidence, and a decision. For practical tasks keep your source, test commands, raw results, dataset digest, environment, bounds and known limitations; distinguish failed, not-run, inconclusive and passed observations. Record actual attempts even if results disagree with your hypothesis.

### 1.1 Safe practical conditions

Use a private, disposable local workspace, trusted interpreter and dependencies, only synthetic data and processes you own and are authorized to profile. For project work obey the existing specification: maximum 256 physical bytes per line including terminator, read at most 257 bytes at a time, 64 MiB logical input or 1,000,000 records, batch size 1–4,096, 8 KiB default/64 KiB experimental buffer, one parser/one measurement child at a time. Stop one child after 120 s and a session after 15 minutes; keep scratch/captures under 100 MiB and stop before resource exhaustion. Use smaller bounded test fixtures for fault injection. Do not alter shared machine security settings, collect unrelated process data, upload sensitive profiles, intentionally dereference bad native pointers, or run unknown binaries. The code-reading snippets below are short and finite; run independently in fresh processes after prediction. The flawed snippets are explicitly marked and are not production implementations. Restore GC/tracing configuration after diagnostics and separate profiling/tracing runs from primary timing. Actual py-spy/Memray captures and native builds are conditional; record unavailable capabilities honestly using O01–O04 rather than fabricate evidence. Paper review is sufficient for mandatory G10/G11 awareness, subject to the gate's exact requirements.

## 2. Competency and lesson navigation

The following table links each lesson to its matching gate ID. Within each difficulty tier the groups retain the sequence 01, 02, 03, 10, 04, 05, 06, 11, 07, 08, 09. Every competency has 3 foundational, 3 intermediate and 2 advanced questions. Integrated questions add five intermediate and seven advanced prompts. Reuse project evidence where appropriate; it does not exempt you from independent defense.

| Gate | Lesson | Question IDs |
|---|---|---|
| G01 | [01-cprofile-pstats-and-flame-graphs.md](SC01-CPU-Profiling-Benchmarks-and-Regression-Measurement/01-cprofile-pstats-and-flame-graphs.md) | Q001, Q002, Q003, Q034, Q035, Q036, Q072, Q073 |
| G02 | [02-sampling-profilers-with-py-spy.md](SC01-CPU-Profiling-Benchmarks-and-Regression-Measurement/02-sampling-profilers-with-py-spy.md) | Q004, Q005, Q006, Q037, Q038, Q039, Q074, Q075 |
| G03 | [03-timeit-and-microbenchmark-pitfalls.md](SC01-CPU-Profiling-Benchmarks-and-Regression-Measurement/03-timeit-and-microbenchmark-pitfalls.md) | Q007, Q008, Q009, Q040, Q041, Q042, Q076, Q077 |
| G04 | [10-baseline-measurement-and-end-to-end-performance-regression.md](SC01-CPU-Profiling-Benchmarks-and-Regression-Measurement/10-baseline-measurement-and-end-to-end-performance-regression.md) | Q010, Q011, Q012, Q043, Q044, Q045, Q078, Q079 |
| G05 | [04-tracemalloc-and-memory-leak-hunting.md](SC02-Memory-Allocation-Garbage-Collection-and-Streaming/04-tracemalloc-and-memory-leak-hunting.md) | Q013, Q014, Q015, Q046, Q047, Q048, Q080, Q081 |
| G06 | [05-memray-and-allocation-analysis.md](SC02-Memory-Allocation-Garbage-Collection-and-Streaming/05-memray-and-allocation-analysis.md) | Q016, Q017, Q018, Q049, Q050, Q051, Q082, Q083 |
| G07 | [06-garbage-collector-tuning-and-reference-cycles.md](SC02-Memory-Allocation-Garbage-Collection-and-Streaming/06-garbage-collector-tuning-and-reference-cycles.md) | Q019, Q020, Q021, Q052, Q053, Q054, Q084, Q085 |
| G08 | [11-memory-vs-throughput-tradeoffs-for-streaming-data.md](SC02-Memory-Allocation-Garbage-Collection-and-Streaming/11-memory-vs-throughput-tradeoffs-for-streaming-data.md) | Q022, Q023, Q024, Q055, Q056, Q057, Q086, Q087 |
| G09 | [07-cpython-performance-idioms.md](SC03-Runtime-Optimization-and-Native-Code-Integration/07-cpython-performance-idioms.md) | Q025, Q026, Q027, Q058, Q059, Q060, Q088, Q089 |
| G10 | [08-ctypes-and-cffi-for-native-code.md](SC03-Runtime-Optimization-and-Native-Code-Integration/08-ctypes-and-cffi-for-native-code.md) | Q028, Q029, Q030, Q061, Q062, Q063, Q090, Q091 |
| G11 | [09-c-and-rust-extensions-awareness-pyo3-and-pybind11.md](SC03-Runtime-Optimization-and-Native-Code-Integration/09-c-and-rust-extensions-awareness-pyo3-and-pybind11.md) | Q031, Q032, Q033, Q064, Q065, Q066, Q092, Q093 |
| P01–P08 / D01–D06 | Integrated project and independent defense | Q067, Q068, Q069, Q070, Q071, Q094, Q095, Q096, Q097, Q098, Q099, Q100 |

## 3. Foundational — concepts and terminology

Explain mechanisms and differences in your own words. Do not treat CPython-specific behavior as a Python language guarantee.

### G01 — CPU profiling, pstats and flame graphs

#### Q001

Define profiling, benchmarking and tracing. For a slow JSONL job, name one question each can answer, and identify which tool should measure the uninstrumented end-to-end elapsed time.

#### Q002

What is the difference between self (internal) time and cumulative time? Explain `ncalls`, `tottime`, `cumtime` and both `percall` columns of a pstats table, including recursive calls.

#### Q003

What does the horizontal axis of an aggregated flame graph mean? Explain parent/child frames, width, height and why neither x-position nor color is necessarily elapsed time or temperature.

### G02 — Sampling profiling and py-spy

#### Q004

Explain how periodic stack sampling differs from deterministic call-event profiling. What information can each miss or distort?

#### Q005

Explain sample rate, capture duration and sample count. Why are 100 samples per second for 3 seconds not a guarantee of exactly 300 usable observations?

#### Q006

Explain why a flame graph of CPU-active stacks, one including idle stacks and one filtered to GIL-holding threads cannot be compared without checking the capture mode.

### G03 — timeit and microbenchmark methodology

#### Q007

What is `timeit` intended to measure? Explain setup, statement, `number`, `repeat`, and why one reported batch duration is not one call duration.

#### Q008

Why does timing separately from profiling matter? Explain how `timeit` default cyclic-GC behavior may make a realistic allocation-heavy workload differ from the microbenchmark.

#### Q009

Distinguish `perf_counter_ns()` and `process_time_ns()`. Which measures elapsed waiting? Explain why one nanosecond unit does not guarantee one-nanosecond clock resolution.

### G04 — Baseline and end-to-end performance regression

#### Q010

Define a reproducible performance baseline and a performance objective. Contrast absolute budget, relative tolerance, correctness constraint and workload equivalence.

#### Q011

Define latency, throughput, speedup and relative time change. Explain why throughput is not the same as latency when concurrency or workload shape changes.

#### Q012

How would you detect an unreliable performance gate? Discuss repeated baseline variability, clock choice, worker count, CPU quota, cache state and mismatched input.

### G05 — tracemalloc and memory-leak investigation

#### Q013

Distinguish allocation, retained allocations, cumulative allocation traffic, current/peak traced bytes, RSS and virtual address space. Which are measured by `tracemalloc.get_traced_memory()`?

#### Q014

Why can RSS remain high while traced allocations drop? Give two possible explanations and an investigation to distinguish them.

#### Q015

Explain `take_snapshot`, `statistics('lineno')`, `compare_to` and traceback depth. Why does an allocation traceback not identify the reference owner?

### G06 — Memray and native allocation analysis

#### Q016

What allocation information does Memray add to a Python-only tracing investigation? Compare allocation call stacks, Python/native visibility and supported platform requirements.

#### Q017

Distinguish total allocated bytes across a run, peak live allocated bytes and bytes outstanding at capture end. Why are temporary allocations relevant even if no leak remains?

#### Q018

Explain what an allocation flame graph represents when its metric is bytes at peak. How would the interpretation differ from a CPU sample flame graph or an end-of-capture leak report?

### G07 — Garbage collection and reference cycles

#### Q019

Describe CPython reference counting, reachability and cyclic collection. What is an unreachable reference cycle? Distinguish Python language guarantees from conventional CPython behavior.

#### Q020

Explain `gc.disable()`, `gc.enable()`, `gc.collect()`, `get_threshold()` and `get_count()` for CPython 3.13. Does disabling automatic GC disable reference counting?

#### Q021

Explain strong vs weak references and why `__del__`/finalizer execution is not a dependable resource-release contract. How could weak ownership alter a program's semantics?

### G08 — Streaming data memory-versus-throughput trade-offs

#### Q022

Explain eager, incremental and batched processing with the parser's count/sum contract. Identify what each implementation retains as input grows.

#### Q023

How can streaming still grow without bound? Include record size, output retention, state cardinality and pending work.

#### Q024

Differentiate input buffer, batch, queue capacity and backpressure. Explain why a bounded number of items is not necessarily a byte bound.

### G09 — CPython performance idioms

#### Q025

Explain why selecting an algorithm/data structure usually precedes micro-optimizing attribute lookups. Distinguish expected hash-set membership cost from list scan and note assumptions.

#### Q026

Explain when built-ins, `join`, `memoryview` or a generator can reduce work or copies. Give a trade-off for each and avoid promising that all are faster.

#### Q027

Explain cache hit/miss, bounded capacity, invalidation and cold/warm behavior. When does caching change correctness or data retention?

### G10 — ctypes and CFFI for native code

#### Q028

Define native shared library, API, ABI, FFI and calling convention. Compare ctypes with CFFI ABI mode and compiled API mode.

#### Q029

Explain `argtypes`, `restype`, fixed-width C integers, pointers, length and structure padding. Why can a mismatched declaration corrupt a process rather than raise a normal Python exception?

#### Q030

When can native integration be slower than pure Python? Include scalar calls, validation, conversion, copies, error translation and native computation.

### G11 — C, C++ and Rust extensions: PyO3 and pybind11

#### Q031

Distinguish a shared-library FFI call from an importable CPython extension. Explain module initialization and the roles of the C API, pybind11 and PyO3.

#### Q032

Explain owned and borrowed Python references in the C API and corresponding lifetime/ownership concepts in C++/Rust bindings. Why must Python exception state and return values agree?

#### Q033

Explain interpreter version/build, OS/architecture, compiler ABI, wheel tags, Limited API and Stable ABI at awareness level. Why is a successful local build not portability evidence?

## 4. Intermediate — code reading, calculations and diagnosis

Predict outputs, compute results, interpret synthetic evidence and propose a focused follow-up. Write predictions before running any code.

### G01 — CPU profiling, pstats and flame graphs

#### Q034

Read the following synthetic pstats extract (seconds). Rank the rows by self time and cumulative time. Which function is the first candidate for reducing repeated decoding? Explain why adding cumulative times is wrong.

```text
ncalls  tottime  cumtime  function
     1    0.020    0.500  main
   100    0.300    0.340  decode
   100    0.080    0.100  reduce
```

#### Q035

Predict the returned result and call counts for `step` and `work` in this isolated deterministic-profile example. Which pstats operations would you use to locate hot functions and inspect their callers? Do not predict exact timings.

```python
import cProfile
import pstats


def step(x):
    return x + 1


def work():
    return sum(step(i) for i in (0, 1, 2, 3, 4, 2))


profile = cProfile.Profile()
result = profile.runcall(work)
print(result)
stats = pstats.Stats(profile)
for (_, _, name), (primitive, total, *_rest) in stats.stats.items():
    if name in {"step", "work"}:
        print(name, primitive, total)
```

#### Q036

Interpret the synthetic collapsed stacks below. Compute inclusive sample counts for `parse`, `decode`, `reduce`, and `main`; compute the terminal weight for `parse`. Sketch the flame graph with units.

```text
main;parse;decode 55
main;parse        15
main;reduce       30
```

### G02 — Sampling profiling and py-spy

#### Q037

A synthetic capture contains 240 usable equal-weight samples; `decode` appears anywhere in 90 of them and is the terminal frame in 60. Compute both percentages and explain why neither is an exact function-duration measurement.

#### Q038

A child process completes in 2 ms and a sampling interval is 10 ms. Can a missing stack prove the code did not run? Propose a bounded, repeatable target to improve observability without changing the measured function semantics.

#### Q039

Plan an authorized py-spy launch-mode capture using `py-spy record -o parser.svg -- python bench_target.py`. List preflight checks, limits and evidence to preserve. If capture fails with permissions, what should you do?

### G03 — timeit and microbenchmark methodology

#### Q040

Seven synthetic timing batches (seconds), each containing 2,000 calls: 0.024, 0.022, 0.026, 0.023, 0.025, 0.021, 0.040. Calculate per-call median, minimum, maximum and range in microseconds; retain the high sample and discuss it.

#### Q041

Review this flawed benchmark for equivalent semantics, state mutation and setup inclusion. Predict the state of `data` after the shown code runs. Redesign the comparison on fresh equivalent inputs.

```python
import timeit

data = [1, 2, 3]
# Intentionally flawed comparison; safe, finite, not performance evidence.
timeit.Timer(lambda: data.pop()).timeit(number=3)
timeit.Timer(lambda: len(data)).timeit(number=3)
print(data)
```

#### Q042

Two snippets report 12.0 and 11.8 microseconds per call with overlapping repeated ranges. What can and cannot be concluded? Define one additional representative input size and a fair warm-up/order policy.

### G04 — Baseline and end-to-end performance regression

#### Q043

Synthetic seven whole-file times in ms: baseline 480, 500, 510, 490, 520, 495, 505; candidate 540, 550, 545, 560, 535, 555, 550. Each processes 100,000 records. Compute both medians, minimum/maximum and range widths, throughput, candidate speedup and percentage elapsed change. Explain whether seven whole-file runs support service p99.

#### Q044

The synthetic baseline median is 400 ms and candidate median is 500 ms for the same N. Calculate the throughput ratio and time change. If the predeclared floor is 80% of baseline throughput, what does the point estimate say? Why is it insufficient for a final decision?

#### Q045

Classify four synthetic decisions using the project's PASS/REGRESSION/INCONCLUSIVE/INVALID policy: (a) equivalent, adequate evidence and budgets met; (b) equivalent, confirmed budget violation; (c) ranges bracket threshold; (d) candidate uses a different fixture digest. Justify each.

### G05 — tracemalloc and memory-leak investigation

#### Q046

Synthetic warm baseline 200 KiB; after equivalent phases current traced values 230, 260, 290, 320 KiB; peak 500 KiB. Compute net retained growth and mean growth per phase. Does this establish a leak? Specify what happens if cleanup restores 201 KiB.

#### Q047

Synthetic snapshot diff: line A +4096 B/+4 blocks, line B -2048 B/-2 blocks, line C +1024 B/+1 block. Compute net size/count and distinguish the largest growth from the net. What would you investigate next?

#### Q048

Read this bounded retention example. Predict the length of `history` and `bounded` after the calls. Explain which container retains all payloads, why the bounded deque does not free objects still referenced by the list, and how to verify each retention strategy in separate runs.

```python
from collections import deque

history = []
bounded = deque(maxlen=3)
for i in range(8):
    payload = bytearray(64)
    history.append(payload)
    bounded.append(payload)
print(len(history), len(bounded))
```

### G06 — Memray and native allocation analysis

#### Q049

Synthetic lifetime sequence: allocate A 4 KiB, allocate B 6 KiB, release A, allocate C 8 KiB, release B, release C. Draw a live-byte timeline; compute total traffic, peak and outstanding bytes.

#### Q050

A synthetic allocation report shows 2 MiB at peak in `parse` and 1 MiB in a descendant `decode`. Can you add them to claim 3 MiB? Describe how to use call-stack relationships and the selected metric.

#### Q051

Plan a bounded Memray session with `memray run`, `memray flamegraph` and `memray summary` using an owned local synthetic target. Explain how to check compatible version, capture mode, native-symbol availability and artifact size before/after execution.

### G07 — Garbage collection and reference cycles

#### Q052

Predict the Boolean output in this controlled reference-cycle demonstration on conventional CPython 3.13, with no other strong references. Trace reachability before and after explicit collection.

```python
import gc
import weakref


class Node:
    pass


was_enabled = gc.isenabled()
gc.disable()
try:
    a, b = Node(), Node()
    a.other, b.other = b, a
    ref = weakref.ref(a)
    del a, b
    print(ref() is not None)
    gc.collect()
    print(ref() is None)
finally:
    if was_enabled:
        gc.enable()
    else:
        gc.disable()
```

#### Q053

A cache keeps a strong reference to one object in a two-object cycle. Draw the object graph, remove external local names and call `gc.collect()`. Is the cycle collectible? What modification could make it unreachable while preserving the intended cache contract?

#### Q054

Synthetic policy A has 4 collections, longest observed callback interval 180 µs, traced peak 1,400 KiB; B has 80, 30 µs, 120 KiB. Compute frequency ratio and peak reduction. Why is longest callback interval not request p99?

### G08 — Streaming data memory-versus-throughput trade-offs

#### Q055

A hypothetical queue holds at most 16 records of at most 256 encoded bytes, and two workers each hold one record; one producer may hold one additional record. Calculate maximum raw payload in these locations and name three excluded memory terms.

#### Q056

Read the following generator and batch consumer. Predict the printed batches, identify the missing final partial batch if the last condition were removed, and explain why `list(values)` would alter retention.

```python
def batches(values, size):
    batch = []
    for value in values:
        batch.append(value)
        if len(batch) == size:
            yield batch
            batch = []
    if batch:
        yield batch


for batch in batches(range(7), 3):
    print(batch)
```

#### Q057

Synthetic 100,000-record variants: batch 1 = 20 KiB/0.50 s, batch 100 = 32 KiB/0.45 s, batch 1000 = 140 KiB/0.42 s. Under predeclared peak <=64 KiB and throughput >=200,000 records/s, compute each throughput and feasible point estimates. State evidence still required.

### G09 — CPython performance idioms

#### Q058

How would you benchmark a list-to-set membership change? Suppose build costs 150 µs, list lookup 3 µs/query, set lookup 0.5 µs/query. Derive break-even Q under this synthetic constant-cost model, and distinguish one-time vs repeated use.

#### Q059

Predict output of this small membership and generator experiment. Explain which transformation would not be equivalent if list order or duplicates were part of the output.

```python
values = [2, 1, 2]
keys = set(values)
print(2 in values, 2 in keys)
stream = (x * 2 for x in range(1, 3))
next(stream)
print(sum(stream))
print(sum(stream))
print(values)
```

#### Q060

Synthetic parser: 70% of baseline time is JSON decode and 30% other work. If the other work becomes 3x faster with decode unchanged, compute the ideal overall speedup and maximum if other work became free. What is excluded by this model?

### G10 — ctypes and CFFI for native code

#### Q061

Review this non-executable interface sketch. The C header declares `int sum_bytes(const uint8_t *p, size_t n, uint64_t *out);` and returns zero on success. The proposed binding declares return `void`, length `int`, and input as a null-terminated string. Identify all mismatches and specify checks before execution.

#### Q062

Synthetic cost per scalar native call 0.8 µs, native compute 0.1 µs/item, conversion 0.2 µs/item; single batch call overhead 0.8 µs. Pure Python 0.6 µs/item. For 1000 items calculate scalar, batch and Python durations. State model assumptions.

#### Q063

A C function returns an owned pointer from `lib_alloc`; documentation requires release with `lib_free`. Draw the ownership states for success, conversion exception and null/error. Explain why a borrowed pointer must not be released as owned.

### G11 — C, C++ and Rust extensions: PyO3 and pybind11

#### Q064

Compare three proposed bindings for a bounded byte-count function: C API, pybind11 and PyO3. Identify toolchains, module boundary, error translation and ownership responsibilities. Which evidence would support choosing one?

#### Q065

Synthetic 65,536-byte workload: one native call 35 µs, 1,024 chunk calls including slices 210 µs, Python reference 1,400 µs. Compute speedups versus reference and one-call vs chunks; explain why the difference is not pure boundary overhead.

#### Q066

A teammate claims that Rust's ownership rules prove a PyO3 extension has no memory-safety or thread-safety problems. Evaluate unsafe Rust, external C code, Python object attachment and version-dependent free-threaded behavior.

### P01–P08 / D01–D06 — Project integration and independent defense

#### Q067

Given the project contract (UTF-8 JSONL, exactly `value` integer 0..100, strict duplicate-key rejection, 256 physical bytes including terminator, final line may omit terminator), classify `{"value":0}`, `{"value":100}`, `{"value":true}`, `{"value":1.0}`, `{"value":1,"value":2}`, `{"value":1,"extra":0}` and an empty physical line. State the valid count/sum if only the first two records are processed.

#### Q068

Construct a valid exactly 256-byte physical line using a fixed ASCII object and spaces; then create a 257-byte version. Calculate byte lengths before testing. Explain first-error precedence if the 257-byte line is also malformed UTF-8.

#### Q069

Compute primary benchmark sample counts for 3 dataset sizes, eager/stream/batch-100, 7 timing and 3 memory samples per cell. Explain why timing counts are not independent per-request latency samples and why all raw rows must be retained.

#### Q070

If memory decreases but time increases, what should you do? Synthetic 100k records: baseline 0.40 s/900 KiB, candidate 0.48 s/90 KiB. Compute elapsed change, speedup, throughput ratio and memory reduction. Under a predeclared example 128 KiB and 80% throughput floor, assess point estimates and remaining conditions.

#### Q071

Read this defective bounded aggregate. Predict output for [100, 0, 2] and explain why a boundary mutation test should fail. Design a repair test for both 100 and invalid 101 without supplying a full parser.

```python
# Intentionally defective: paper review first; no production use.
def aggregate(values):
    count = total = 0
    for value in values:
        if 0 <= value < 100:
            count += 1
            total += value
    return count, total


print(aggregate([100, 0, 2]))
```

## 5. Advanced — independent engineering and defense

Implement or investigate the specified bounded task, preserve actual evidence and explain engineering trade-offs. A justified rejected optimization is useful evidence, not an automatic gate pass.

### G01 — CPU profiling, pstats and flame graphs

#### Q072

Perform a controlled profile interpretation lab: create a finite local workload with a duplicated pure computation, predict call counts, capture two cProfile reports before/after one change, and show three rows plus one caller/callee relationship. Preserve output equality. Time separately, record raw observations, and defend either keeping or rejecting the change.

#### Q073

A service profile reports `request` with 90% cumulative time and a parser with 45% self time, but the request is slow only under load. Design a diagnosis to separate Python CPU cost, I/O waiting and measurement overhead; state what evidence would falsify a parser-bottleneck hypothesis.

### G02 — Sampling profiling and py-spy

#### Q074

Compare a hypothetical sampling flame graph dominated by decode with a deterministic profile dominated by a wrapper's cumulative time. Explain at least three possible causes of disagreement, then design a matched workload and repeat capture plan. Actual py-spy execution is conditional on O01.

#### Q075

An engineer proposes attaching a profiler to an unrelated production process and uploading the raw SVG to an AI service. Review the proposal for authorization, data exposure, resource overhead and safer alternatives. Explain how you would validate a legitimate sampling report before interpreting it.

### G03 — timeit and microbenchmark methodology

#### Q076

Design and execute a microbenchmark comparing a manual integer summation with the built-in operation on two bounded input sizes. Specify setup, independent oracle, warm-up, repetitions, loop count and GC policy before measuring. Preserve every duration; compute per-call values, median/range and report uncertainty.

#### Q077

An AI-generated benchmark creates a fresh list for one candidate but reuses a mutated list for the other; the code also deletes the slowest results. Design red/green tests for the harness, make a no-AI correction and show how the report changes. No actual timings are provided here.

### G04 — Baseline and end-to-end performance regression

#### Q078

Design a controlled end-to-end regression experiment using the project contract. Establish A/A variation, predeclare absolute memory and throughput constraints, record revision/digest/environment and use seven unprofiled interleaved samples and three separate memory samples per primary cell. Explain when historical cross-revision comparison differs from A/B in one checkout.

#### Q079

Implement and test a local regression classifier with synthetic numeric fixtures only. Reject missing samples, changed input digest, invalid durations and correctness failures; produce all four decision states. Do not tune thresholds after seeing a candidate. Describe a dedicated CI retest and rollback plan.

### G05 — tracemalloc and memory-leak investigation

#### Q080

Perform memory-retention diagnosis in a private subprocess. Warm a finite synthetic workload, take baseline and five phase snapshots, record current and peak, compare a deliberately retaining list with a bounded cache, identify ownership and verify after cleanup. Record RSS separately only if available. Restore tracing and cap allocations; no actual leak claim from one run.

#### Q081

A worker's traced peak is stable but after each request RSS grows; a teammate proposes calling `gc.collect()` every request. Design a hypothesis-driven investigation distinguishing native allocations, allocator behavior and reachable caches. Define stop rules and justify when to reject the GC change.

### G06 — Memray and native allocation analysis

#### Q082

Design a native-memory investigation where a Python bytearray and a native-backed mapping show similar RSS growth but different Python-traced bytes. Which measurements would you use and why? Explain what a conditional actual Memray report can establish and what it cannot.

#### Q083

A memory flame graph shows the biggest peak under a serialization function, but end-of-run retained allocations point to a cache. Write a prioritization plan for a strict peak budget and a long-lived-service retention objective, including hypotheses, controlled changes and separate acceptance criteria.

### G07 — Garbage collection and reference cycles

#### Q084

Implement a bounded lifecycle lab with weak references, a reachable cycle and an unreachable cycle. Capture initial GC state, change one threshold policy, measure separately and restore all settings on normal and injected-failure exits. Justify or reject the tuning.

#### Q085

An application upgrades to a different CPython minor or free-threaded build. A teammate copies the previous `gc.set_threshold` tuning and assumes identical generations, GIL state and pause behavior. Design an upgrade verification plan including exact patch/build and actual runtime GIL state.

### G08 — Streaming data memory-versus-throughput trade-offs

#### Q086

Implement a bounded count and sum reducer independently, then add min/max with explicit empty-input semantics as a fresh variant. Respect the project line/record/byte limits and exact error policy; test final short batch, malformed UTF-8, 256/257-byte lines and injected I/O failure. Compare all modes with oracle.

#### Q087

Design a buffering/batch sweep under the project's caps: B=1,100,1000 at 8 KiB then B=100 at 64 KiB. Change one factor at a time, measure separate memory and timing, preserve raw samples and assess throughput vs memory with uncertainty. Explain why unbounded grouping changes complexity.

### G09 — CPython performance idioms

#### Q088

Use a measured profile to select one maintainable optimization such as parse-once or prebuilt set. Establish semantic equivalence and include construction/conversion in an end-to-end comparison. Run negative tests, report time/memory and justify one rejected alternative.

#### Q089

An AI suggests hoisting method lookups and replacing all list comprehensions with generators because “CPython always optimizes them.” Design a version-specific verification and code review, including interpreter specialization, cache behavior and realistic consumption.

### G10 — ctypes and CFFI for native code

#### Q090

Conduct an FFI safety review on paper using the byte-summing header above. Propose signatures for both ctypes and CFFI modes, memory and range checks, exact binary-data semantics, status translation, layout verification, cleanup and isolated tests. Only if supported and chosen, run the existing trusted lesson example; never call an intentionally invalid pointer.

#### Q091

A team proposes a native function that releases the GIL, uses a shared mutable static buffer and accepts Python callbacks. Explain why GIL release is not thread safety and design a compatibility/ownership/error policy including callback lifetimes, native locking and fallback. Do not implement concurrent native code for this assessment.

### G11 — C, C++ and Rust extensions: PyO3 and pybind11

#### Q092

Write an architecture decision record for a parser whose profile is dominated by JSON decode. Compare no rewrite, existing supported library, C/C++ extension and Rust extension. Include correctness/duplicate-key semantics, installation/wheels, conversion overhead, security, regression gates and fallback. Actual Rust build is not mandatory.

#### Q093

Design a native-extension release verification matrix for two OS/architecture targets and two interpreter builds. Include trusted source, locked dependency/version, compile/import, normal/boundary/invalid tests, error cleanup, optional sanitizer checks, benchmarks and rollback. Mark unsupported paths honestly.

### P01–P08 / D01–D06 — Project integration and independent defense

#### Q094

Project checkpoint P01/P02: independently build an oracle and negative-test plan for all T01–T20. Use small injected logical limits and fake read failure instead of consuming cap-sized files. Prove context-managed closure and no partial CLI output on failure; record expected and actual evidence.

#### Q095

Project checkpoint P03/P04: generate the three deterministic fixtures with the project generator, verify digests and sums independently, capture eager and streaming CPU profiles and five retention phases. Explain three hotspots and one allocation ownership hypothesis. If optional tools unavailable record explicitly.

#### Q096

Project checkpoint P05/P06: execute the full primary matrix with predeclared objective, warm-up, interleaved timing and separate tracing. Report all raw samples and uncertainty, compute median/range/throughput and peak metric, preserve rejected cases. Give an acceptance/rejection decision with a falsification plan.

#### Q097

Project checkpoint P07/P08: carry out the batch/buffer sweep, a historical cross-revision regression experiment and one independent bounded aggregation change. Write an ADR including a rejected optimization; run the mutation test and restore it. Present security and reproducibility review.

#### Q098

Independent defense variant SC01: a colleague produces a profile of a candidate with a faster inner function but no matched baseline, changing CPU quota and fixture distribution. In a fresh oral defense, design a controlled benchmark and gate rule from scratch; explain invalid vs inconclusive.

#### Q099

Independent defense variant SC02: a high-cardinality aggregate streams a file, yet RSS and traced current both increase with distinct keys. Propose a bounded-state alternative with an explicit semantic change or spill strategy, and justify how to test memory and correctness. Do not silently change contract.

#### Q100

Independent defense variant SC03: an AI-generated extension wrapper removes input validation and two failing tests to obtain a 10x claimed improvement. Audit the diff, restore tests, identify boundary and ownership risks, and specify holdout/benchmark evidence before release. Defend your decision without AI assistance.

## 6. Assessment, feedback and targeted remediation

Use the [completion gate](completion-gate.md), not a raw percentage of questions answered, for progression decisions. Every question is an opportunity to identify a gap. A reviewer may use the roadmap's proposed four-dimension 0–3 rubric for formative feedback: explain, implement, test/failure reasoning and engineering decision. 0 = absent; 1 = guided; 2 = independent with documentation; 3 = independent and justified under changed requirements. A formative target of at least 2 in each applicable dimension is a study aid, not a new rule that replaces the gate. Do not give yourself credit for tasks not attempted. A high average cannot compensate for a wrong result, missing mandatory evidence, unsafe action or an unverified required constraint. Native tool availability must be assessed separately from mandatory awareness and core evidence.

1. Mark each question pending, attempted, gap identified, independently corrected or reviewer-confirmed. Record the reason rather than awarding points for a guessed answer. For code reading retain both prediction and observed output; a mismatch is an opportunity to explain the mechanism.
2. For a gap in G01–G11, revisit the matching lesson, write a corrected explanation and solve a fresh variant without AI. For a P criterion, rerun the affected contract tests and evidence-producing experiment. Retain the old evidence and correction, do not overwrite the unsuccessful attempt.
3. For D06, submit the dated independent bank attempt and reviewer feedback, then defend a new conceptual/design variant from each of SC01, SC02 and SC03. Ask for independent variations in counts, fixture distribution, resource constraints or interfaces; do not just memorize the supplied exercises.
4. For P08 and D01–D05, retain independent bounded implementation, predictions, mutation red/green logs, evidence interpretation, code review and assistance log as specified in the gate. The question bank does not replace any of those activities.
5. Record unresolved mandatory knowledge gaps, missing evidence and conditional capabilities honestly. Repeat only the relevant exercise and dependent tests. No completion or progression claim until the gate's conditions and reviewer approval are satisfied.

### 6.1 Submission checklist

- [ ] First-attempt ledger with answers and predictions for all questions; no premature answer-key consultation.
- [ ] Actual code-reading observations and independently checked calculations; corrections recorded.
- [ ] Profile interpretation, controlled benchmark, retention diagnosis and FFI safety review with evidence and limitations.
- [ ] Integrated parser implementation and project evidence as required by P01–P08; no reviewer reference used as own work.
- [ ] Three fresh subcategory defense variants, plus independent tests, code review and AI assistance declaration.
- [ ] Targeted gap remediation, reassessment and reviewer confirmation linked in the completion gate ledger.

**Next:** return to the completion gate to record evidence and review outcomes. All learner statuses are initially pending. This final scheduled question file does not itself authorize module completion or progression.
