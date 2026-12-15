# Module 21 — Profiling, Memory and Runtime Performance

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C06-Concurrency, Parallelism and Performance Engineering/`  
**Module:** `21-Profiling-Memory-and-Runtime-Performance/`  
**Document:** Module-root `README.md` (35/37 category; 14/16 module).  
**Level:** foundational performance reasoning → applied engineering → native integration awareness.  
**Teaching runtime:** conventional CPython 3.13; reference labs use 3.13.5.  
**Start here:** read this guide, check prerequisites, then follow the numbered study sequence below. For implementation details use the individual lesson files. For project execution use [Projects/README.md](Projects/README.md).

## 1. Purpose and learning outcomes

A correct program may still be too slow, use too much memory or perform inconsistently under load. Performance engineering is the process of identifying the actual constraint, collecting reproducible evidence and choosing a change that preserves correctness. It is not a collection of tricks, an obligation to make everything faster, or a contest to produce the smallest benchmark number.

Module 19 teaches how to coordinate execution with explicit ownership, bounded concurrency and failure handling. Module 21 teaches how to measure that work (or a simpler sequential workload), locate a bottleneck, compare alternatives and prevent regressions. Begin with the simplest correct implementation. Additional workers, caching, batching or native code are hypotheses, not default requirements.

```text
Performance objectives -> correct baseline -> representative profiling
    -> identify bottleneck -> hypothesis -> controlled change
    -> correctness and failure tests -> independent re-measurement
    -> accept / reject / inconclusive -> regression prevention
                     ^                                  |
                     +--------- evidence-driven retest --+
```

By the end you should independently be able to:

- Define a measurable performance objective with correctness, latency, throughput and resource constraints; distinguish workload scope from implementation detail.
- Explain profiling versus benchmarking, deterministic events versus sampled stacks, self versus cumulative time, and why profiling results are not uninstrumented performance measurements.
- Run and interpret deterministic CPU profiles; interpret sampling flame graphs and use py-spy when the supported environment permits it.
- Design fair microbenchmarks and representative whole-workload comparisons, record all raw observations, distinguish variability from regression and explain a threshold rather than treating exact timing equality as a test.
- Investigate current, peak and retained Python allocations using `tracemalloc`; distinguish traced allocations from process RSS, native allocations and cumulative allocation traffic; use Memray when supported.
- Explain CPython reference ownership, cycles, cyclic collection and why collection-policy tuning must be version-aware and reversible.
- Build a bounded streaming pipeline, compare eager, incremental and batch strategies, and justify buffer and retained-state decisions with measurements.
- Evaluate algorithmic changes, CPython idioms and caching before escalating to native interfaces; explain ABI, data conversion, ownership, error propagation and packaging trade-offs.
- Independently implement the project, validate normal and failure behavior, record a decision including rejected alternatives, and defend the measurements without AI assistance.

Reading a lesson, running a supplied script or observing a large speedup is not mastery. Required evidence must come from your own work; reviewer reference results are examples, not acceptance evidence for your machine.

### Where these skills apply

Backend services: identify a hot request path without confusing CPU demand with I/O wait. Data engineering: bound memory in ingestion, transformation and aggregation. ML/MLOps: profile CPU-side feature preparation, dataset decoding and worker overhead. AI application engineering: measure preprocessing, tokenization boundaries and evaluation-record ingestion without treating parser latency as model latency. AI infrastructure and SRE: reason about resource budgets and compare reproducible baselines before scaling. Production distributed coordination, GPU kernels, training/inference profiling and fleet-level load testing belong to later disciplines; this module provides the local Python engineering foundation.

## 2. Prerequisite readiness and curriculum ownership

Revisit the owning material when a gap appears; do not repeat an entire earlier module unnecessarily.

| Owner | Required knowledge | Independent readiness check |
|---|---|---|
| Computer fundamentals, OS, Linux/terminal | Processes, threads, scheduling, virtual address space, RAM, storage/page cache, CPU cores versus quota, shell execution | Explain why RSS and a Python allocation counter need not match; run a local Python script. |
| C01, Modules 00–05 | Functions, loops, collections, invariants, basic time/space complexity | Implement a count/sum loop and hand-calculate its output; explain list growth and lookup trade-offs. |
| C02, Modules 06–07 | Exceptions, input validation, structured text and file ownership | Write a `with`-managed reader; cause an expected failure and show closure. |
| C04, Module 08; C05, Module 09 | Environment isolation, modules, test design and regression tests | Run a script in a private environment and write an assertion using an independent oracle. |
| C03, Modules 10–13, particularly 12 and 13 | Interfaces, generators, context managers, reference ownership | Explain suspension and retained state; demonstrate generator cleanup and an alias that keeps an object alive. |
| C02, Modules 14–15 | Standard-library clocks, text/bytes, streaming I/O | Distinguish elapsed duration from CPU time and byte length from character count. |
| C04, Module 16; C05, Modules 17–18 | Interface boundaries, resource/security limits, safe writes, retries, production reasoning | Describe a failure policy and a measurable budget without dropping validation. |
| C06, Module 19 | CPU/I/O/mixed workloads, worker ownership, queue capacity, backpressure, GIL/build constraints | Explain why concurrency may increase memory or serialization overhead and why a bounded queue alone is insufficient if other buffers grow. |
| C05, Module 20 selected topics | Controlled failure tests, teardown, reproducibility | Write a bounded failure test with an expected error and cleanup check. |

Module 19 and its project should supply the concurrency prerequisite evidence before formal progression. Use sequential labs here unless the lesson explicitly calls for a controlled concurrency demonstration. Any missing prerequisite must be recorded and remediated; do not interpret a prepared curriculum document as approval to skip a gate. C07's deeper runtime and packaging-compatible implementation detail is a later bridge; learn only the minimum native prerequisites supplied in lessons 21.08–09 here.

## 3. Original inventory and learning sequence

The following is the **16-file scheduled module tree**. Numerical prefixes identify filenames, not the order in which to study them. In particular, study 21.10 before memory investigation, and 21.11 before runtime optimization.

```text
21-Profiling-Memory-and-Runtime-Performance/
├── SC01-CPU-Profiling-Benchmarks-and-Regression-Measurement/
│   ├── 01-cprofile-pstats-and-flame-graphs.md
│   ├── 02-sampling-profilers-with-py-spy.md
│   ├── 03-timeit-and-microbenchmark-pitfalls.md
│   └── 10-baseline-measurement-and-end-to-end-performance-regression.md
├── SC02-Memory-Allocation-Garbage-Collection-and-Streaming/
│   ├── 04-tracemalloc-and-memory-leak-hunting.md
│   ├── 05-memray-and-allocation-analysis.md
│   ├── 06-garbage-collector-tuning-and-reference-cycles.md
│   └── 11-memory-vs-throughput-tradeoffs-for-streaming-data.md
├── SC03-Runtime-Optimization-and-Native-Code-Integration/
│   ├── 07-cpython-performance-idioms.md
│   ├── 08-ctypes-and-cffi-for-native-code.md
│   └── 09-c-and-rust-extensions-awareness-pyo3-and-pybind11.md
├── Projects/
│   ├── 01-profile-and-optimize-a-streaming-parser.md
│   └── README.md
├── README.md
├── completion-gate.md
└── practice-questions.md
```

The broader parent tree also lists `roadmap-Profiling-Memory-and-Runtime-Performance.md` at the module root (a seventeenth entry). It is not in the explicit 16-file generation schedule. Use the supplied C06 category roadmap as the planning reference; do not create or assume the separate roadmap exists unless separately authorized. This guide is not a replacement roadmap file.

### 3.1 SC01 — CPU profiling, benchmarks and regression measurement

Learn diagnosis and measurement before changing algorithms. The roadmap suggests 8–12 study hours for this phase, excluding prerequisite remediation. Exit evidence: interpretable CPU profiles and repeated comparable timings.

### 3.2 SC02 — Memory allocation, garbage collection and streaming

Learn to distinguish retention, transient allocation and process-level memory; then design bounded data flow. Suggested 8–12 study hours. Exit evidence: repeated memory diagnosis, explicit GC/ownership reasoning and a bounded parser experiment.

### 3.3 SC03 — Runtime optimization and native-code integration

Prefer algorithmic and representation improvements; understand native boundary and deployment costs before committing to a rewrite. The roadmap suggests 10–16 hours for this phase including the project. The project specification separately estimates 8–14 hours for its independent work; these estimates overlap, are not additive guarantees, and may require more time for actual mastery. Exit evidence: defensible optimization ADR and native awareness.

### 3.4 Exact sequence and file responsibilities

| Category / module position | File and learning focus | Prerequisite / bridge | Exit evidence |
|---|---|---|---|
| 22/37 · 01/16 | [Deterministic CPU profiling](SC01-CPU-Profiling-Benchmarks-and-Regression-Measurement/01-cprofile-pstats-and-flame-graphs.md) — `01-cprofile-pstats-and-flame-graphs.md` | C05 measurement, C01 functions, Module 19 workload choice | Capture call counts and distinguish self from inclusive time; identify a hypothesis, not a speed claim. |
| 23/37 · 02/16 | [External sampling](SC01-CPU-Profiling-Benchmarks-and-Regression-Measurement/02-sampling-profilers-with-py-spy.md) — `02-sampling-profilers-with-py-spy.md` | 21.01, OS process permissions | Interpret sampled stack widths, capture mode and permissions; record a supported py-spy run or an explicit limitation. |
| 24/37 · 03/16 | [Focused timing](SC01-CPU-Profiling-Benchmarks-and-Regression-Measurement/03-timeit-and-microbenchmark-pitfalls.md) — `03-timeit-and-microbenchmark-pitfalls.md` | C02 clocks, 21.01 | Compare equivalent operations with repeated samples and matched setup/GC policy. |
| 25/37 · 04/16 | [Whole-workload baseline and regression](SC01-CPU-Profiling-Benchmarks-and-Regression-Measurement/10-baseline-measurement-and-end-to-end-performance-regression.md) — `10-baseline-measurement-and-end-to-end-performance-regression.md` | 21.01–03, C05 regression tests | Define baseline, metrics, noise and budget; verify correctness and preserve raw end-to-end samples. |
| 26/37 · 05/16 | [Python allocation investigation](SC02-Memory-Allocation-Garbage-Collection-and-Streaming/04-tracemalloc-and-memory-leak-hunting.md) — `04-tracemalloc-and-memory-leak-hunting.md` | C03 object lifetime, 21.01–03; follow 21.10 first | Compare traced current/peak and snapshots after repeated workloads; explain retention and RSS differences. |
| 27/37 · 06/16 | [Advanced allocation attribution](SC02-Memory-Allocation-Garbage-Collection-and-Streaming/05-memray-and-allocation-analysis.md) — `05-memray-and-allocation-analysis.md` | 21.04, C04 packaging, C07 memory bridge; compatible toolchain | Interpret allocation lifetimes and peak/native reports; capture Memray evidence only where supported. |
| 28/37 · 07/16 | [GC and reference cycles](SC02-Memory-Allocation-Garbage-Collection-and-Streaming/06-garbage-collector-tuning-and-reference-cycles.md) — `06-garbage-collector-tuning-and-reference-cycles.md` | 21.04, Module 13 object lifetimes | Show reachability, isolate cycles, compare collection policies and restore settings. |
| 29/37 · 08/16 | [Bounded streaming](SC02-Memory-Allocation-Garbage-Collection-and-Streaming/11-memory-vs-throughput-tradeoffs-for-streaming-data.md) — `11-memory-vs-throughput-tradeoffs-for-streaming-data.md` | C02 streaming, C03 generators, 21.04 and 21.10; follow 21.05–06 first | Compare eager, incremental and batched reductions; bound state, validate data, measure memory and throughput. |
| 30/37 · 09/16 | [CPython optimization](SC03-Runtime-Optimization-and-Native-Code-Integration/07-cpython-performance-idioms.md) — `07-cpython-performance-idioms.md` | C01 complexity, C02 collections, C03 object model, 21.10; follow 21.11 first | Choose algorithm or data structure first; compare idioms, caching and allocation costs with equivalent semantics. |
| 31/37 · 10/16 | [FFI fundamentals](SC03-Runtime-Optimization-and-Native-Code-Integration/08-ctypes-and-cffi-for-native-code.md) — `08-ctypes-and-cffi-for-native-code.md` | C02 binary data, C04 wheel compatibility, C07 runtime bridge; 21.07 first | Explain ABI, signatures, pointers, ownership and errors; run the local ctypes/CFFI lab if compatible. |
| 32/37 · 11/16 | [Native extension awareness](SC03-Runtime-Optimization-and-Native-Code-Integration/09-c-and-rust-extensions-awareness-pyo3-and-pybind11.md) — `09-c-and-rust-extensions-awareness-pyo3-and-pybind11.md` | 21.08, C04 distribution, C07 runtime bridge | Trace C API, pybind11 and PyO3 bindings; defend compatibility and batch-boundary costs without requiring a native rewrite. |
| 33/37 · 12/16 | [Integrated project specification](Projects/01-profile-and-optimize-a-streaming-parser.md) — `01-profile-and-optimize-a-streaming-parser.md` | All eleven topics; readiness checks below | Implement and defend a streaming parser with P01–P08 evidence. |
| 34/37 · 13/16 | [Project orientation](Projects/README.md) — `README.md` | Project specification | Set up workspace, execute tests and profiling, submit evidence. |
| 35/37 · 14/16 | [Module orientation](README.md) — `README.md` | This document | Navigate requirements, study sequence, tooling and evidence. |
| 36/37 · 15/16 | [Completion gate](completion-gate.md) — `completion-gate.md` | All lessons, project and evidence | Apply competency verification; resolve gaps and retest. Scheduled next; do not assume it exists yet. |
| 37/37 · 16/16 | [Practice questions](practice-questions.md) — `practice-questions.md` | Relevant lessons and project | Attempt independent conceptual, diagnostic, coding and design assessments; solutions separately. Scheduled after gate. |

The completion gate and practice questions are planned navigation destinations until delivered. The module README and project README have identical basenames but different responsibilities: this one provides curriculum orientation; the project one provides the project execution runbook. Do not substitute one for the other. The execution schedule creates documentation after the project brief; as a learner, use both orientation documents first and use practice questions throughout study when available.

## 4. Environment, dependencies and safe setup

### 4.1 Runtime and hardware

Use a conventional CPython 3.13 build for comparable lab work; record the actual patch rather than relying on an assumed version. Linux x86-64 is the reference lab platform; the standard-library path can be attempted on Windows and macOS, with platform-specific tools and shell commands adjusted. The optional free-threaded CPython 3.13 build is experimental and may have different runtime behavior; extensions can affect actual GIL state. Record build configuration and actual state independently. Do not transfer GC thresholds or timings across runtime/build versions; consult the exact patch and tool compatibility documentation before a separate experiment.

For the core project, an ordinary CPU laptop/desktop is sufficient; the specification suggests at least 4 GiB RAM and 250 MiB available scratch space. These are lab planning suggestions, not a universal minimum. Begin with the smallest synthetic dataset and check CPU quota, memory limits, free storage and expected artifact sizes. No GPU, network service, database, paid API, admin permission or cloud compute is needed. Optional tool installation may require authorized network access or a compiler. Keep the curriculum Markdown separate from the executable practice workspace.

### 4.2 Setup and diagnostic commands

Open a new private, empty practice directory outside the curriculum. Use the intended trusted Python installation. In that directory, create a virtual environment (do not overwrite an existing environment):

```sh
python --version
python -m venv .venv
```

On POSIX, use `.venv/bin/python`; on Windows use `.venv\Scripts\python.exe`. In the rest of the guide `python` means this interpreter (activate if permitted or replace the executable explicitly). Record these values before measuring, and again when changing environments:

```sh
python -c "import sys, sysconfig, platform; print(sys.version); print(platform.platform(), platform.machine()); print(sys.executable); print(sysconfig.get_config_var('Py_GIL_DISABLED')); print(getattr(sys, '_is_gil_enabled', lambda: None)())"
python -c "import os; print('visible CPUs:', os.cpu_count()); print('process CPUs:', getattr(os, 'process_cpu_count', lambda: None)())"
python -c "import cProfile, pstats, timeit, tracemalloc, gc, ctypes; print('standard library imports OK')"
```

A CPU count is not a CPU quota. Record container/cgroup limits or equivalent authorized platform information separately when relevant. A `None` build or state result means unavailable information, not proof of a disabled GIL. No package install is necessary for the standard-library path. Use lesson-specific installation instructions and compatible pinned versions for optional dependencies; inspect provenance, license, expected interpreter/ABI, platform wheels or source builds, and hashes/lock metadata where available. Do not install globally, bypass restrictions or load arbitrary binaries. Check actual CLI help after installation rather than relying on an assumed flag from a different release.

### 4.3 Tool selection matrix

| Question | Tool and scope | Required or conditional | Evidence and limitation |
|---|---|---|---|
| Which call paths consume time? | `cProfile`, `pstats` | Core | Profile table with call counts, self/inclusive time and call relationships; instrumentation changes costs. |
| Where are sampled stacks concentrated? | py-spy, flame-graph visualization | Conditional on compatible tool and permission; conceptual interpretation required | Record mode/rate/duration, sample weighting and actual capture; launch an owned target rather than bypass attach restrictions. A flat table is not a flame graph. |
| Which small operation is faster? | `timeit` | Core | Matched setup, repeats, iterations, GC policy, raw normalized durations; not a whole-service benchmark. |
| Does complete workflow meet budget? | `time.perf_counter`, `time.process_time`, `statistics`; pyperf optional | Core standard-library method | Equivalent workload, environment and independent results, raw observations and median/range. |
| Which traced allocations remain or peak? | `tracemalloc` | Core | Current/peak in bytes, snapshot comparisons and traceback attribution; not entire process memory. |
| Which allocation paths and native allocations matter? | Memray | Conditional; report interpretation required | Record selected capture options and reporter/metric; allocation totals, peak outstanding and RSS answer different questions. |
| Are objects reachable or in unreachable cycles? | `gc`, `weakref` | Core | Controlled repeated workloads, collection counts and relevant callback intervals; restore state, no blanket GC disabling. |
| Is bounded I/O and reduction correct? | `pathlib`, `json`, `hashlib`, `argparse`, `tempfile`, iterators | Core | Byte caps, schema, independent oracle and closure checks. |
| Are normal/error paths preserved? | `unittest` or pinned pytest | Core | Independent expected outputs, edge cases, injected failures and mutation checks. |
| Is a compiled-library boundary justified? | `ctypes` (stdlib), CFFI (third-party), local C compiler/headers | Lesson 21.08 practical on compatible setup; optional project rewrite | ABI, declarations, ownership, conversion and failure testing; unsafe signatures can crash or corrupt memory. |
| Does a compiled Python extension make sense? | CPython C API, pybind11/C++, PyO3/Rust with Cargo/maturin | Awareness required; compilation conditional | Trace module initialization, ownership, ABI and error conversion; verify wheel/platform/build compatibility and compare full path. |

The core project is deliberately standard-library based. Sampling and advanced allocation captures are conditional, not waived mandatory conceptual competencies. If a supported execution requirement is blocked, preserve the exact error and mark the capability unverified; arrange an authorized environment and retest where needed. A fallback demonstrates only its own behavior and cannot be claimed as a run of the missing tool. Native extension awareness does not require learning full C/C++/Rust or building production wheels.

## 5. Theory-to-practice operating method

### 5.1 Study each lesson actively

For each numbered lesson, work in the following order: read the concept and identify its assumptions; predict output and failure behavior before running code; execute the guided example within its stated bounds; explain measured results; implement an independent variation; add a negative test; compare expected and observed output; record limitations and revise. Keep complete solutions out of independent assessment attempts. Do not just reproduce a screenshot or copy a benchmark report.

### 5.2 Required distinctions before interpreting any result

| Distinction | How to reason |
|---|---|
| Profile vs benchmark | A profile identifies candidate work; measure uninstrumented comparable executions separately. |
| Elapsed wall vs CPU time | Wall duration includes waiting; process CPU time concerns CPU consumption, not identical to elapsed duration or all child CPU demand. |
| Self vs cumulative time | Inclusive time contains descendants; do not sum overlapping call paths. |
| Flame graph vs timeline | Width is aggregation under the selected sample/weight metric, not chronological time. Read CPU/native/allocation mode before interpreting width. |
| Peak traced vs RSS vs allocation traffic | A traced peak is not RSS; allocation traffic can include short-lived objects; resident memory can remain elevated after release. |
| Retention vs unreachable cycles | A reachable cache can keep objects alive legitimately or accidentally; cyclic GC cannot reclaim reachable objects. |
| Throughput vs latency | Records per second is not individual record/request latency; aggregate averages do not supply p95/p99. |
| Buffer vs batch vs retained state | A reader buffer holds bytes, a batch holds work items, and a reducer may retain additional state. A generator alone is not a memory bound. |
| Native kernel vs complete operation | Data preparation, conversions, allocation, crossing boundaries and cleanup can dominate the kernel. |

### 5.3 Evidence loop and decision rules

1. State the objective and scope before collecting candidate timings: e.g., bounded memory for a given dataset size while meeting a throughput floor. Separate correctness constraints from performance objectives. Use project-specified lab budgets in the project, not new thresholds invented after seeing data.
2. Freeze an independent correctness contract, input manifest and baseline revision. Run empty, malformed, boundary and failure cases. Both variants must implement the same work, including validation and output. A faster implementation that silently drops records is a correctness failure.
3. Profile representative work to formulate a specific hypothesis. Choose a change with plausible benefit and explicit trade-offs. Measure profiling and allocation tracing outside uninstrumented timing trials.
4. Warm up consistently, alternate or randomize order reproducibly, keep setup scope and environment equivalent, repeat and preserve raw measurements. Record version/build, OS, hardware, CPU/memory quota, input hash, buffer/batch configuration, cache conditions and background load. Do not flush shared system caches or alter scheduling policy without authorization.
5. Validate output outside timing and re-run the full functional suite. Preserve baseline and candidate revision identifiers. Report seconds or milliseconds consistently, memory bytes or KiB/MiB explicitly, and sample counts and range. `KiB = 1024 bytes`; `MiB = 1024 KiB`.
6. Interpret only the observed evidence. Throughput = records / elapsed seconds; speedup = baseline time / candidate time; time reduction (%) = 100 × (baseline time − candidate time) / baseline time. Memory reduction uses the same formula with comparable peak bytes instead of time. Denominators must be positive. A negative reduction is an increase. Overlapping or unstable observations warrant caution; use a justified uncertainty/decision policy, not an automatic significance claim.
7. Accept only if correctness and predefined constraints hold; reject if mandatory requirements fail; mark inconclusive when evidence is insufficient. Retain rejected alternatives and repeat controlled measurements. Set regression thresholds using observed baseline variation and operational requirements. A same-checkout A/B comparison is not a cross-revision regression gate. Re-run on comparable environments and isolate dedicated performance CI when practical.

A small illustrative calculation (not measured evidence): 1,000 records in 0.25 s is 4,000 records/s; a reduction from 100 ms to 80 ms is 20% less time and 1.25× speedup. A memory budget may justify accepting a candidate with a modest timing cost if it still meets the agreed floor. No universal speedup or constant-memory claim follows from this calculation.

## 6. Integrated engineering project

Start with the [project specification](Projects/01-profile-and-optimize-a-streaming-parser.md) and use the [project orientation/runbook](Projects/README.md) for commands, fixtures and evidence organization. The project is independent work, not a supplied completed implementation.

```text
Stable synthetic JSONL -> bounded binary reader -> shared strict validator
       -> eager list / incremental reducer / bounded batch -> count + sum
       -> validated result OR explicit first-error failure, never partial success
       -> tests, CPU profiles, separate memory/timing measurements, ADR
```

### 6.1 Contract summary (the specification is authoritative)

- Exactly one UTF-8 JSON object per physical line, with only `value`, an exact integer 0–100 (not Boolean). Allow complete final object without newline and LF/CRLF. Empty file returns `(0, 0)`; blank lines, malformed UTF-8/JSON, duplicate keys, non-finite constants, BOM, wrong schema and invalid values are rejected.
- Same observable behavior across eager, stream and batch; first error has stable category and line number, expected failures exit 2 with empty stdout, success exits 0 after normal closure. Unexpected internal failure is not bad data. Configuration validation precedes I/O.
- Local private stable regular synthetic file only; max physical line 256 bytes including terminator, read request at most 257 bytes, logical total cap 64 MiB and 1,000,000 records. Use 1,000 / 100,000 / 200,000 records for core measurements; no unbounded input. Default buffer 8 KiB, compare 64 KiB; batch 1–4,096 exact integer, primary 100, sweep 1 and 1,000 (4,096 optional). These are project instructional limits, not a hostile-input security boundary.
- One sequential parser, one measurement child at a time; 120 s per child, 15 min session (longer only by explicit bounded local decision), 100 MiB scratch/capture limit. The project README supplies the watchdog guidance; commands alone do not enforce quotas. Treat forced termination as failed evidence, not graceful cleanup.
- Capture at least seven unprofiled timing observations and three separate traced-memory observations for each primary implementation/size; 3 × 3 cells gives at least 63 timing plus 27 memory observations. Report all observations, not just the fastest. Additional buffer/batch and retention experiments follow the specification. These minima are instructional, not a statistical power guarantee.

### 6.2 Milestone map

| Milestone | Deliverable | Reuse |
|---|---|---|
| M0 | Requirements, budgets, oracle and test plan | SC01 / earlier testing |
| M1 | Bounded reader and validator, failure behavior | C02 / SC02 |
| M2 | Correct eager baseline and fixture manifest | SC01 |
| M3 | CPU and memory baseline investigation | SC01 / SC02 |
| M4 | Incremental implementation with equivalent behavior | SC02 |
| M5 | Batch/buffer comparisons | SC02 / SC01 |
| M6 | Retention, GC and optional native design investigation | SC02 / SC03 |
| M7 | Regression procedure, review, ADR and defense | All |

### 6.3 P01–P08 evidence map

The original acceptance identifiers are preserved; see specification §12 for exact criteria, including all mandatory testing and conditions. This summary is a navigation aid, not a substitute gate.

| ID | Evidence you must submit |
|---|---|
| P01 | Independent oracle, all declared normal/error contracts, matching output and errors across implementations. |
| P02 | Bounded read requests and config/input caps, explicit validation policy, closure and retained-state checks. |
| P03 | Dataset hashes, expected values, environment, revision and equivalent workload manifest. |
| P04 | Deterministic CPU profile, self/inclusive interpretation, separate current/peak/snapshot evidence, GC observations; optional sampling/native/RSS status documented. |
| P05 | Repeated comparable unprofiled timings and separate memory samples, raw data, median/range, throughput and scope. |
| P06 | Predeclared target, correctness and constraint checks, honest accept/reject/inconclusive decision. |
| P07 | Scaling and batch/buffer experiments, state complexity, historical regression procedure and decision-rule tests. |
| P08 | Independent aggregate, negative mutation detected and restored, full correctness rerun, code review, ADR, benchmark report, runbook and independent defense. |

Do not require a C/Rust rewrite or concurrency to make the project appear advanced. An evidence-backed decision to stay with Python is legitimate. A lower-memory implementation is acceptable if predefined performance constraints are met; an inconclusive result may demonstrate honest reasoning but cannot certify an unresolved mandatory constraint. Use a P01–P08 register with evidence paths, status, owner and next action. Reviewer-only implementation and benchmarks cannot substitute for your own results.

## 7. Safety, resource management and troubleshooting

Use only your own authorized synthetic inputs and processes. Keep sensitive content, raw production logs, credentials, private paths and proprietary code out of artifacts, prompts and profiler captures. Profilers can disclose stacks, symbols, paths or runtime information; restrict access and review artifacts before sharing. Do not load untrusted `pstats` files or native libraries. Use locally reviewed code and isolated environments. If attach permissions fail, use authorized launch mode or record a blocker; do not weaken ptrace, security policy or permissions. Do not run unbounded loops, allocation stress tests, uncontrolled native pointers or deliberate crashes in the primary interpreter.

Use context managers and clear ownership, timeouts at the test harness boundary, bounded input/queue/batch/storage and explicit cleanup. Restore modified GC settings and callbacks using `finally`; use isolated subprocesses for native tests and potentially hanging reproductions. Preserve evidence before deleting only owned scratch artifacts. A successful cleanup test establishes that tested path, not proof of zero leaks. For real services, hostile input, remote paths, shared processes, side effects, multitenancy and deployment require additional design and authorization.

| Symptom | First diagnostic action | Avoid |
|---|---|---|
| A profile suggests a hotspot but timing does not improve | Compare uninstrumented equivalent workload and call relationships | Claiming profiler time is a speedup |
| Benchmark fluctuates | Verify workload/hash, warm-up, GC policy, CPU quota, cache and background load; retain all samples | Deleting slow observations to pass |
| RSS grows but traced memory is flat | Repeat controlled workload; inspect native allocations/allocator retention with appropriate authorized tools | Declaring Python leak from RSS alone |
| `gc.collect()` does not reduce retention | Inspect reference ownership and bounded cache lifetime | Repeated forced GC as a universal fix |
| Memory grows despite a generator | Inspect retained output, queues, batches, per-key state and references | Equating lazy iteration with constant process memory |
| Parser fails on large/malformed data | Check byte/record bounds and first-error contract; verify closure | Skipping validation for speed |
| Native code crashes or cannot import | Stop isolated child; check trusted binary, signatures, architecture, ABI and lifetime; reproduce with bounded tests | Blindly changing pointer types or loading random libraries |
| Optional tool cannot install or attach | Record tool/version/command/error, use core evidence and schedule compatible retest if required | Calling a fallback an actual native/sampling capture |

## 8. Assessment, evidence and completion preparation

The forthcoming [completion gate](completion-gate.md) is the competency-verification document and the [practice questions](practice-questions.md) are the independent question bank. These links are planned destinations until their scheduled files are available. The present orientation defines what evidence to prepare; it does not replace either file or certify completion.

### 8.1 Evidence checklist

| Competency | Evidence |
|---|---|
| Measurement objectives and baseline | Written budget/contract, representative input manifest, revision, baseline and correctness oracle. |
| CPU profiling and sampling | Actual cProfile/pstats report and explanation of self/inclusive/counts, sampled-stack/graph interpretation; py-spy capture where supported or explicit blocker. |
| Benchmark and regression | Reproducible command, raw timings, setup and GC scope, comparable conditions, calculations and decision policy. |
| Allocation and retention | Separate current/peak/snapshot observations, attribution and RSS distinction; Memray evidence where supported or explicit blocker. |
| GC and cycles | Reachability experiment, cycle investigation, collection policy and restoration, pause/overhead limits. |
| Streaming performance | Correct bounded input and state, eager/incremental/batch comparison, throughput and memory trade-off. |
| CPython and native awareness | Before/after equivalent experiment; FFI and extension safety/compatibility design, practical results where supported. |
| Independent project | P01–P08 register, implementation, tests, fixture digests, raw observations, report, ADR, runbook, security and code review. |

Maintain a ledger outside the curriculum with columns: lesson/criterion, objective, revision, environment, command, expected outcome, actual outcome, evidence path, status, limitations, remediation and retest. Statuses: pass, fail, inconclusive, not applicable, blocked/unverified. Mark not applicable only with reason; do not silently waive a mandatory execution. Preserve failures, tool unavailability and trade-offs, and distinguish theoretical documentation verification from actual execution. Check artifact units, raw evidence, test integrity and reproducibility before submitting.

### 8.2 Independence and AI-assisted coding

Attempt questions and independent exercises before requesting solutions. If AI assists, record what it generated, review every line, explain ownership and error paths, run independent tests, inspect changes for hidden skips/mocks/deleted assertions and verify any claimed measurements against actual raw output. Independently modify an aggregate or a boundary condition; predict a test that must fail, introduce a controlled defect in a disposable branch, run the test, restore the code, rerun the suite and relevant performance checks. Do not consult the reviewer-only reference implementation until after your own attempt. Do not expose private inputs or secrets to tools. A clean test run with narrow coverage is not proof of all behavior.

### 8.3 When to advance

Before formal progression: complete the required lessons and independent exercises; demonstrate conceptual explanations without AI; submit reproducible project evidence for P01–P08; complete the gate and question-bank attempts; identify gaps, revisit owning lessons, rerun affected tests/measurements and record reassessment. A mandatory requirement still blocked, failed or inconclusive must be resolved before claiming it passed. Optional tools can be marked unavailable with an honest limitation under the gate policy; no simulated results count as actual captures. Authoring progress and learner competency are separate. Do not infer readiness from elapsed hours, a completed README or successful reference tests.

## 9. Downstream connections and scope boundaries

| Later owner | Transfer from Module 21 | Boundary |
|---|---|---|
| C04 Modules 22–23, package engineering and review | Reproducible measurements, ABI compatibility and ADR | Full distribution and release governance are owned there. |
| C07 Modules 24, 26, 27, advanced Python/runtime | Version-specific interpreter behavior, native boundaries and optimization evidence | Deeper bytecode/allocator/runtime internals are not re-taught here. |
| C02 Module 25, measurement visualization | Raw observations, units and uncertainty | Chart/report construction belongs there. |
| Stage 1 integrated capstones | Bounded execution, streaming ingestion, tests and reproducible benchmark report | Production application integration is broader than this local project. |
| Stage 2 DSA | Complexity reasoning, data structures and evidence-based optimization | Formal algorithms and proofs belong in DSA; microbenchmarks do not prove complexity. |
| Software, data, ML, MLOps, AI/agent and infrastructure engineering | Local performance diagnosis, resource budgeting, correctness and regression prevention | Distributed systems, observability platforms, GPU/model-specific compute and production service objectives require further specialist study. |

Return to the [first lesson](SC01-CPU-Profiling-Benchmarks-and-Regression-Measurement/01-cprofile-pstats-and-flame-graphs.md) once ready. Continue in the exact study order above, revisit baseline methodology after experiments, and finish with the independent project and completion requirements. Keep this module's evidence separate from the subsequent discipline's evidence until you can defend the transfer assumptions.
