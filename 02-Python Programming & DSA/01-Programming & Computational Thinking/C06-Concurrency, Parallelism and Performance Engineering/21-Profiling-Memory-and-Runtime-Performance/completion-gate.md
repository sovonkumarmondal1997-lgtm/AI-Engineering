# Completion Gate — Profiling, Memory and Runtime Performance

**Discipline:** 02-Python Programming & DSA  
**Stage:** 01-Programming & Computational Thinking  
**Category:** C06-Concurrency, Parallelism and Performance Engineering  
**Module:** 21-Profiling-Memory-and-Runtime-Performance  
**Scheduled position:** 36/37 (category), 15/16 (module)

## 1. Purpose and conditions of completion

This gate checks whether you can establish a correct baseline, diagnose CPU and memory behavior, conduct a fair experiment, make a defensible optimization decision and independently implement a bounded parser. It is a competency check, not a reading checklist or a requirement to obtain a particular speedup. A lower-memory implementation with lower throughput can be appropriate if the predeclared constraints hold. Rejecting an unjustified change is sound engineering; claiming that a mandatory target was achieved without evidence is not.

Start with the [module orientation](README.md), complete the eleven lessons in their recommended order, and use the [project guide](Projects/README.md) and [project specification](Projects/01-profile-and-optimize-a-streaming-parser.md) for the exact implementation and test contracts. The [practice questions](practice-questions.md) are the independent question bank scheduled separately; attempt the relevant questions when available and record the results before final module assessment. This document is not that question bank and does not supply answers or a completed parser.

Keep four statuses separate: curriculum document development/freeze; prerequisite completion; learner demonstration of competence; project acceptance and module progression. A reviewed document or reviewer-only implementation is not learner evidence. Only your own evidence and an authorized mentor's assessment can establish readiness.

### 1.1 Entry checks (R01–R05)

| ID | Entry requirement | Evidence to present |
|---|---|---|
| R01 | Prerequisite curriculum: Python functions, complexity/collections, generators, exceptions, binary/text I/O, object lifetime, testing, packaging and clocks | Independently explain a bounded loop, an invariant, context-manager cleanup and a repeatable test; map gaps to C01–C05. |
| R02 | Module 19 prerequisite gate and project evidence | Recorded approval and evidence paths; do not infer prior freeze from a file existing. Use sequential labs while remediating missing prerequisites. |
| R03 | Environment and authorized tool readiness | CPython 3.13 patch/build, actual GIL state, OS/architecture/CPU visibility/quota, RAM and disk, dependency versions, isolated workspace; standard library core works. |
| R04 | Lesson and project readiness | Independent exercises attempted in 21.01–03, 21.10, 21.04–06, 21.11, 21.07–09; own project revision and test plan available. |
| R05 | Assessment independence and safe plan | Declare assistance used, input/compute/storage limits, observation scopes and reviewer availability; question bank attempt record before final sign-off. |

If entry evidence is incomplete, continue bounded preparation and remediation without claiming formal progression. A blocked dependency is not a reason to bypass the gate. The assessment does not require a GPU, cloud deployment, a paid API, or production-system access.

## 2. Assessment protocol and mandatory versus conditional work

Use three sessions: (A) unaided explanation and interpretation; (B) independent coding/debugging with actual local execution and reproducibility checks; (C) evidence review and project defense. Sessions may be split across days. Use your own code and a fixed synthetic fixture. Reference documentation and your own notes may be used in B unless the reviewer designates an unaided task; no AI-generated implementation, explanations or answers during designated independent tasks. In A and defense, close AI and answer in your own words; the reviewer may request a new variant. A time limit is a safety boundary, not proof of competence. Allow breaks and accessibility accommodations without reducing required evidence.

Before B, preserve your baseline revision, tests, independent oracle and declared budgets. Reviewer selects a previously unseen legal or invalid record and one controlled mutation; record expected behavior before executing. Do not disclose private holdout answers in advance. Use test assertions that check exact aggregates, errors, exit status and cleanup, not merely program termination. If you fail, preserve the original result, remediate and attempt a fresh equivalent challenge; do not overwrite the first evidence.

Mandatory: all eleven G competencies in §3, all eight P acceptance criteria in §4, all five entry checks, the six independent checks in §5, safety/evidence requirements in §6 and completed question-bank attempt with reviewer-confirmed resolution of mandatory gaps. G10/G11 are awareness-level design reviews, not compulsory native implementation. Conditional executions O01–O04 are tracked separately. The same artifact may support several criteria, but each criterion must be assessed individually.

| Conditional capability | When applicable | Evidence and outcome rule |
|---|---|---|
| O01 — py-spy | Compatible tool/runtime and authorized local profiling available | Actual version/help, launch capture, sample/mode metadata and interpretation. If unavailable record exact blocker and fallback G02 interpretation. |
| O02 — Memray | Compatible dependency and local resource budget allow | Actual capture and report scope; peak/retention explanation, clean release. If unavailable record blocker and G06 comparison. |
| O03 — ctypes/CFFI execution | Trusted compatible C library/build tools and approved local sandbox, optional chosen native lab | Capture signature/ABI checks, valid and rejected inputs, matching ownership/free and timing boundaries. If not chosen record not applicable with reason. |
| O04 — C/PyO3/pybind11 extension build | Toolchain and pinned compatible dependencies available, optional chosen exercise | Record build/import/test evidence and target platform. Unbuilt paths remain blocked/unverified or not applicable, never pass. |

O01 and O02 are expected where supported by the roadmap; make a reasonable authorized attempt and document any real incompatibility, access restriction or resource limit. If supported but not attempted, mark pending rather than unavailable. Mentor must confirm genuine unavailability before it is non-blocking for core progression. O03/O04 are optional implementation branches; G10/G11 are still required. If an optional path is selected as a project dependency or makes a mandatory claim, its relevant safety/correctness/compatibility tests become required for that claim; revert or remediate if unresolved. Optional tool use never substitutes for required standard-library evidence.

## 3. Competency assessment matrix — eleven technical lessons

Every row is mandatory. To pass, demonstrate its explanation, practical/design task and measurable evidence independently; any missing component prevents a pass for that row. Use the linked lesson to remediate. The G identifiers are local assessment labels, not replacement lesson numbers. The P mapping points to project evidence reuse; it does not change P01–P08.

### G01 — [01-cprofile-pstats-and-flame-graphs.md](SC01-CPU-Profiling-Benchmarks-and-Regression-Measurement/01-cprofile-pstats-and-flame-graphs.md)

- **Required knowledge:** Explain deterministic call-event measurement, call counts, self and inclusive time, and why flame width is not time order.
- **Independent assessment:** Produce your own baseline and candidate profiles on identical fixtures, sort by internal and cumulative time, annotate three hotspots and one caller/callee relationship. Sketch an aggregated stack with metric and units; label it a schematic, not a captured flame graph.
- **Pass evidence:** Show both readable reports and commands; locate three entries in raw output, reconcile at least one hypothesis with a controlled change and unprofiled retest.
- **Project cross-reference:** P03,P04,P05.
- **Remediation:** Revisit the linked lesson, isolate the missing skill, produce a new independent variant and rerun affected project checks.

### G02 — [02-sampling-profilers-with-py-spy.md](SC01-CPU-Profiling-Benchmarks-and-Regression-Measurement/02-sampling-profilers-with-py-spy.md)

- **Required knowledge:** Explain sample frequency, statistical bias, idle/native/GIL filters, permission and target lifetime; distinguish estimated on-stack share from exclusive duration.
- **Independent assessment:** Choose deterministic versus sampling for a stated problem. Interpret a labelled stack representation and explain a missed-short-event risk. If supported, capture two authorized launch-mode profiles with tool version, sample rate, mode and duration; compare broad hotspots with G01.
- **Pass evidence:** Mandatory explanation and interpretation must stand alone; optional actual capture status O01 recorded. Never represent a diagram as a sampled artifact.
- **Project cross-reference:** P04.
- **Remediation:** Revisit the linked lesson, isolate the missing skill, produce a new independent variant and rerun affected project checks.

### G03 — [03-timeit-and-microbenchmark-pitfalls.md](SC01-CPU-Profiling-Benchmarks-and-Regression-Measurement/03-timeit-and-microbenchmark-pitfalls.md)

- **Required knowledge:** Explain setup exclusion, iteration count, per-call duration, GC policy, warm-up and state changes.
- **Independent assessment:** Design an equivalent pair of small operations on fixed inputs; assert correctness before timing, repeat with documented number and repeat, preserve all samples and restore GC state. Independently change one factor and retest.
- **Pass evidence:** Show raw batch durations, per-call units and independently checked arithmetic; distinguish microbenchmark from whole-parser effect and account for variation.
- **Project cross-reference:** P05,P06.
- **Remediation:** Revisit the linked lesson, isolate the missing skill, produce a new independent variant and rerun affected project checks.

### G04 — [10-baseline-measurement-and-end-to-end-performance-regression.md](SC01-CPU-Profiling-Benchmarks-and-Regression-Measurement/10-baseline-measurement-and-end-to-end-performance-regression.md)

- **Required knowledge:** Define objective, constraint, representative workload, wall/CPU time, throughput, median/range, regression threshold and invalid/inconclusive states.
- **Independent assessment:** Declare targets before measuring; generate baseline A/A noise evidence; alternate matched A/B runs; implement local decision-rule tests for pass/regression/inconclusive/invalid, mismatched metadata and invalid measurements.
- **Pass evidence:** P03/P05 complete; recompute median, range, throughput, speedup and relative change from raw data. Distinguish same-checkout A/B from cross-revision regression.
- **Project cross-reference:** P03,P05,P06,P07.
- **Remediation:** Revisit the linked lesson, isolate the missing skill, produce a new independent variant and rerun affected project checks.

### G05 — [04-tracemalloc-and-memory-leak-hunting.md](SC02-Memory-Allocation-Garbage-Collection-and-Streaming/04-tracemalloc-and-memory-leak-hunting.md)

- **Required knowledge:** Differentiate current, peak, retained, cumulative allocation traffic, RSS and native memory; allocation site is not ownership path.
- **Independent assessment:** Start tracing at declared boundary; measure current/peak separately from timing. Warm, take baseline and repeated matched snapshots (e.g. five completed workloads as in the project specification), group/filter by line or traceback; demonstrate a bounded retaining variant, identify owner, repair and repeat.
- **Pass evidence:** Preserve snapshot summaries and actual bytes/count differences, scope and cleanup; explain temporary peak vs persistent growth and why high RSS alone is not proof.
- **Project cross-reference:** P04,P07.
- **Remediation:** Revisit the linked lesson, isolate the missing skill, produce a new independent variant and rerun affected project checks.

### G06 — [05-memray-and-allocation-analysis.md](SC02-Memory-Allocation-Garbage-Collection-and-Streaming/05-memray-and-allocation-analysis.md)

- **Required knowledge:** Explain allocation lifetimes, peak vs cumulative vs outstanding allocations, Python/native stack visibility and Memray versus tracemalloc.
- **Independent assessment:** Select appropriate tool for two allocation hypotheses; interpret a labelled allocation-stack diagram or an actual report with its metric. If supported, capture a bounded workload and inspect peak and retention reports (O02).
- **Pass evidence:** Core interpretation and tool-choice reasoning mandatory; optional native capture explicitly unverified if unavailable. Do not call Python-traced peaks total native memory.
- **Project cross-reference:** P04.
- **Remediation:** Revisit the linked lesson, isolate the missing skill, produce a new independent variant and rerun affected project checks.

### G07 — [06-garbage-collector-tuning-and-reference-cycles.md](SC02-Memory-Allocation-Garbage-Collection-and-Streaming/06-garbage-collector-tuning-and-reference-cycles.md)

- **Required knowledge:** Explain reference counting, reachability, cyclic collection and version-specific thresholds; weak references and finalization limitations.
- **Independent assessment:** Demonstrate reachable versus unreachable cycle and acyclic lifetime with weakrefs in a private process; compare baseline and one GC policy or cycle-removal change. Record collection observations and separate timing/peak, restore settings in finally.
- **Pass evidence:** Show that reachable objects are not collected merely by invoking gc.collect; demonstrate cleanup and before/after policy equality on success and failure. Justify or reject tuning.
- **Project cross-reference:** P04,P06.
- **Remediation:** Revisit the linked lesson, isolate the missing skill, produce a new independent variant and rerun affected project checks.

### G08 — [11-memory-vs-throughput-tradeoffs-for-streaming-data.md](SC02-Memory-Allocation-Garbage-Collection-and-Streaming/11-memory-vs-throughput-tradeoffs-for-streaming-data.md)

- **Required knowledge:** Explain pull-based iteration, bounded line/batch, buffer vs queue capacity, backpressure, complexity and output retention.
- **Independent assessment:** Implement three equivalent modes; test line/record/byte bounds, final short batch and injected read failure. Run scaling and batch/buffer comparisons specified in project; independently add a bounded aggregate.
- **Pass evidence:** Show exact oracle, all modes agree including failures, resource closure, memory scope and trade-off decision. Explain why grouping by unbounded keys changes state requirements.
- **Project cross-reference:** P01,P02,P05,P06,P07,P08.
- **Remediation:** Revisit the linked lesson, isolate the missing skill, produce a new independent variant and rerun affected project checks.

### G09 — [07-cpython-performance-idioms.md](SC03-Runtime-Optimization-and-Native-Code-Integration/07-cpython-performance-idioms.md)

- **Required knowledge:** Explain algorithmic complexity, built-ins, unnecessary parsing/copying, bounded caching and interpreter-dependent optimizations.
- **Independent assessment:** Use G01 hypothesis to select one maintainable change or a separate controlled idiom experiment; compare equivalent results, construction/conversion costs and time/memory; test cache bounds/invalidation if applicable.
- **Pass evidence:** Provide a measured before/after plus negative tests; defend rejected alternative. No general speedup claim based on a microbenchmark or implementation folklore.
- **Project cross-reference:** P01,P06,P08.
- **Remediation:** Revisit the linked lesson, isolate the missing skill, produce a new independent variant and rerun affected project checks.

### G10 — [08-ctypes-and-cffi-for-native-code.md](SC03-Runtime-Optimization-and-Native-Code-Integration/08-ctypes-and-cffi-for-native-code.md)

- **Required knowledge:** Distinguish API/ABI, ctypes, CFFI ABI/API, signatures, integer widths, alignment, pointers, buffer length, ownership, matching free, error translation and GIL/thread safety.
- **Independent assessment:** Review a small native interface from the lesson on paper: specify inputs, bounds, lifetime, status handling and tests. Compare scalar vs batch cost including conversion. If supported and chosen, run trusted local example in isolated child (O03).
- **Pass evidence:** Mandatory safety review identifies type/lifetime/ABI mismatches and proposes corrective test plan. Do not intentionally execute invalid pointers. Native build is not a required parser dependency.
- **Project cross-reference:** P06,P08.
- **Remediation:** Revisit the linked lesson, isolate the missing skill, produce a new independent variant and rerun affected project checks.

### G11 — [09-c-and-rust-extensions-awareness-pyo3-and-pybind11.md](SC03-Runtime-Optimization-and-Native-Code-Integration/09-c-and-rust-extensions-awareness-pyo3-and-pybind11.md)

- **Required knowledge:** Compare C API, pybind11 and PyO3, ownership, exception conversion, build and wheel compatibility, thread attachment and free-threaded limitations.
- **Independent assessment:** Write an ADR choosing pure Python, FFI or extension for a measured bottleneck; describe validation, packaging, ABI/runtime matrix, fallback and tests. Optional local C/C++/Rust extension exercise O04.
- **Pass evidence:** Defend whether native rewrite is justified; describe correctness and compatibility test plan and explicitly mark uncompiled implementations. Awareness, not full Rust/C++ mastery.
- **Project cross-reference:** P06,P08.
- **Remediation:** Revisit the linked lesson, isolate the missing skill, produce a new independent variant and rerun affected project checks.

## 4. Integrated project acceptance — P01–P08

The project specification §12 is authoritative for details. This gate does not replace its F01–F08 functional requirements, T01–T20 test scenarios, M0–M7 milestones, I01–I05 tasks or exact data/error contract. Review every case independently, not just a supplied test count. The parser must remain sequential unless a separately approved design changes the contract; adding concurrency is not an optimization requirement.

### 4.1 Contract and resource invariants

- Stable synthetic local regular file, UTF-8 JSONL, exactly `value` with exact integer type 0–100; reject Boolean, float, unknown/missing keys, duplicate keys, non-finite constants, malformed JSON, BOM and invalid UTF-8. Empty file is valid; blank line is not. LF and CRLF or complete final unterminated record accepted; truncated record rejected.
- Physical line at most 256 bytes including terminator; read request at most 257. Maximum logical input 64 MiB and 1,000,000 records. Validate mode and exact integer batch/buffer types before opening. Batch 1–4,096; 8 KiB or 64 KiB buffers. Keep same first-error precedence and one-based record line across modes.
- Success returns `(count, total)` and CLI prints one `{"count": ..., "sum": ...}` object with newline and exit 0. Known validation/config/I/O failure exit 2, diagnostic on stderr, empty stdout; unexpected errors fail nonzero. Do not emit partial success. `0 <= total <= 100 * count` is necessary but insufficient for correctness: use exact independent expected output. Verify normal and exceptional closure; forced kill does not prove cleanup.
- Primary fixtures: 1,000, 100,000 and 200,000 records; modes eager, stream, batch 100. Bounded sweep with batch 1 and 1,000, optional 4,096; compare 8 KiB and 64 KiB buffers. No arbitrary real data or network processing. See the project specification for the exact matrix.

### 4.2 Acceptance matrix

| ID | Required evidence / pass condition | Evidence to inspect |
|---|---|---|
| P01 | Independent oracle for every declared normal/error contract; all mandatory cases pass for eager, stream, batch; correct stdout/stderr/exit status, no partial success. | Test plan T01–T20, independently derived fixture/holdout expectations, full test logs and CLI negative checks. |
| P02 | Size-bounded reads (observed <=257), UTF-8/schema/duplicate policy, validated byte/record/config caps and observed normal/error closure; no unbounded retained state apart from input-bounded eager baseline. | Read-size spy, exact boundary fixtures, state/ownership explanation, injected failures, resource-cleanup assertions. |
| P03 | Dataset digests, expected values/sizes, recorded environment, revisions and commands; identical primary workload and scopes. | Manifest with three sizes, SHA-256, generator version/config, expected aggregate and actual results, environment and code identifiers. |
| P04 | Actual deterministic profile with self/inclusive interpretation and call counts; separate traced current/peak and snapshot/retention diagnosis; GC observations; third-party and RSS evidence where supported, explicitly unverified otherwise. | cProfile/pstats reports, actual snapshots/statistics, GC observations, optional tool register and interpreted diagnostics. |
| P05 | At least seven comparable unprofiled timing and three separate traced-memory observations per primary mode/size; raw values, median/range, throughput, scope and limitations. | Nine primary cells (3 sizes × 3 modes), at least 63 timing + 27 memory observations, order/warm-up recorded; no dropped runs without recorded invalidation. |
| P06 | Target and constraints predeclared; honest adoption/rejection/inconclusive decision, equivalent behavior; retest unresolved mandatory performance constraints. | Objective record timestamp/revision, budgets and noise policy, baseline A/A, full comparisons, ADR and rollback. A rejected/inconclusive candidate does not prove target met. |
| P07 | Scaling, batch/buffer comparisons, state complexity and output retention; justified historical regression procedure and local decision-rule tests. | Extra configuration runs and trade-off table, raw evidence, complexity, baseline artifact policy, local rule tests; mark optional historical/CI runs unavailable if appropriate. |
| P08 | Full correctness rerun, independent aggregate, detected and restored deliberate mutation, code review, ADR, benchmark report, runbook, security/resource/reproducibility and independent defense. | Own code/diff, red/green logs, AI-use log, complete evidence index and reviewer defense record. |

Every P must be assessed separately. A reference implementation's tests do not establish these conditions for your project. Record accepted/rejected/inconclusive decisions for each candidate separately from the P06 evidence rating. A defensible rejection may satisfy the investigation and ADR requirement; it cannot pass a still-unmet mandatory project performance constraint. If another acceptable implementation meets all declared required constraints, document that selection. If evidence is insufficient to decide a mandatory constraint, P06 remains inconclusive; do not retroactively relax the target to force a pass. A newly justified target requires a new baseline protocol and explicit mentor approval, retaining the original failure.

### 4.3 Measurement acceptance checklist

Record wall duration (`perf_counter_ns`) and process CPU time (`process_time_ns`) in the primary matrix (scope and units), records/s, exact peak traced bytes and scope, current/retained snapshot interpretation, and separate RSS if supported. Use an uninstrumented benchmark for primary timings; run profiles, tracing and callback diagnostics in separate runs. Declare warm-up, GC policy, buffer/cache regime, process isolation, input and environment equality, alternating or seeded order, and workload scope. Preserve failed trials and reasons, replace invalid observations under the same declared method; never select only fast runs. Report median and range and describe overlap/noise; seven repetitions are a teaching minimum, not a statistical significance guarantee. Report latency percentiles only with appropriate independent latency observations, not from batch means.

For the reviewer calculation check, derive `speedup = baseline_elapsed / candidate_elapsed`, `time_reduction_pct = (baseline_elapsed - candidate_elapsed) / baseline_elapsed * 100`, `throughput = count / elapsed_seconds`, and `peak_reduction_pct = (baseline_peak - candidate_peak) / baseline_peak * 100` using like units and positive denominators. If baseline peak is zero, percentage is undefined; report absolute change. Throughput ratio at equal counts is inverse elapsed-time ratio. Require the learner to recompute from the submitted raw values, including a slower candidate. A profile's cumulative time includes descendants and is not a timing benchmark; a wide flame stack depends on its chosen weight. A filtered snapshot difference is not all retained process memory. Do not compare RSS directly with traced allocation bytes as if identical metrics.

Regression acceptance is a different layer from gate assessment. Local decision policy should distinguish `PASS`, `REGRESSION`, `INCONCLUSIVE`, `INVALID`; invalid data includes wrong digest, unequal semantics, unsupported comparison environment or malformed samples. Run actual local tests for each outcome, threshold boundary, zero/negative time, missing sample, invalid memory and changed revision metadata. A same-checkout comparison cannot verify historical regression behavior; store baseline artifacts and design a stable-runner cross-revision check. External performance CI is optional where unavailable; local policy tests and reproducibility remain mandatory. Do not invent a universal noise tolerance or automatically replace historical baselines.

## 5. Independent practical competence and AI-assisted coding integrity

The mentor selects fresh variants of these checks. Do not use the reviewer-only reference appendix until after your independent attempt. Complete existing I01–I05 in the specification (independent aggregate, alternative distribution, batching sensitivity, bounded retention, regression investigation); retain each task’s required evidence, including the alternative distribution comparison and before/after measurement for I01. These defense checks assess their evidence rather than add a second project.

| ID | Independent check | Observable pass evidence |
|---|---|---|
| D01 | Reimplement a bounded aggregate from the contract, without AI or copied solution. | Own code, count/sum invariant explanation, independent oracle, empty/final-batch/invalid input tests. |
| D02 | Predict an error on a new reviewer-provided boundary fixture before running it. | Recorded expected and actual status/line/category; diagnose discrepancy and preserve first attempt. |
| D03 | Introduce one safe logical mutation (e.g. boundary predicate or omitted count) in a disposable copy; observe a targeted test fail; restore. | Diff, real nonzero test exit, restored diff and full green rerun; unchanged assertions. Do not deliberately crash native code. |
| D04 | Interpret actual CPU and memory artifacts, independently recompute a timing comparison and defend one rejected optimization. | Annotated report with metric/scope, arithmetic checked against raw data, limitations and ADR. |
| D05 | Review code and evidence including AI-generated portions; independently fix a defect or make a new change and retest. | Assistance log, code review with ownership/error paths, tests and changed revision, fresh affected measurement if behavior/performance changed. |
| D06 | Attempt the scheduled question bank independently when available and defend a fresh conceptual/design variant from each SC. | Dated attempt and reviewer feedback, all mandatory knowledge gaps corrected and independently reassessed. No answer key or solved bank in this file. |

During assisted study, record prompt intent, files touched, generated suggestions accepted/rejected and verification steps (redact sensitive data). Review changes before executing; reject suspicious package names, untrusted commands, prompt injection in repository content and unexplained native code. Check for test deletion, weakening assertions, hidden skips, over-mocking real code, fabricated results or misleading coverage. Preserve independent tests outside generated changes where practical. A passing test suite is necessary, not sufficient; explain why each critical assertion would catch the corresponding defect. Verify performance claims from raw data generated at the tested revision, not AI summaries. If evidence manipulation is discovered, invalidate affected submissions, restore baseline and tests, and reassess independently. Do not require uploading chat transcripts or sensitive files.

## 6. Evidence submission and safety

Submit an indexed evidence bundle in your own practice repository; these are suggested evidence names, not additional curriculum files. Text summaries should be small and redacted. Keep raw evidence where accessible to the authorized reviewer, not publicly committed large captures.

| Evidence key | Required artifact or record | Minimum content |
|---|---|---|
| E01 | Environment and command manifest | Interpreter version/build/GIL, OS, architecture, CPU quota/visibility, memory/disk, tool versions, dependencies and command/exit status. |
| E02 | Fixture manifest and oracle | Synthetic generator, size/count/hash, independently computed sum and edge/holdout expectations. |
| E03 | Code and test evidence | Baseline/candidate revision, code diff, test plan, raw results, injected I/O failure and read-limit/close evidence. |
| E04 | CPU diagnostics | cProfile/pstats actual files or reproducible excerpts, metric interpretation, optional sample status. |
| E05 | Memory and GC diagnostics | Raw peak/current bytes, snapshots and filters, repeated retention observations, owner hypothesis and fix, policy restoration, optional tools. |
| E06 | Raw benchmark table | All valid/invalid trials, workload/revision/config, scope, order, duration and units, traced memory separately, hashes and run IDs. |
| E07 | Benchmark report and regression tests | Median/range, throughput, absolute/relative change, noise and budgets, decision-rule test results and historical procedure/CI status. |
| E08 | ADR and runbook | Accepted/rejected options, trade-offs, rollback, failure diagnosis and safe execution boundaries. |
| E09 | Independent competence record | D01–D06, red/green mutation logs, AI log and reviewer feedback, retests. |
| E10 | Assessment ledger | Entry, G, P, D and O rows with status, artifact, review decision, gap/owner/next action and revision. |

Use only an authorized private lab workspace; inspect data and dependencies; no production secrets, profiling unrelated processes, untrusted captures or binaries. Do not bypass ptrace restrictions, change host security settings, flush shared system caches or run as administrator to satisfy optional tooling. Observe the project caps: single parser process, at most one measurement child at a time, 120-second child timeout, 15-minute session limit, 100 MiB scratch/capture cap and input limits in §4.1. Check disk and memory before/during optional captures, stop if resource risk arises. A watchdog termination invalidates the trial, not evidence of cleanup. Logical input bounds do not cap total RSS; native bugs may corrupt or crash a process. Keep optional native examples in a disposable process, validated safe buffers and signatures, matching allocator ownership and bounded execution. Do not reproduce unsafe pointer calls. Restore GC settings and clean owned files; do not delete broad directories. Revisit unsupported modes only on an authorized compatible environment.

### 6.1 Evidence ledger format (copy for each required item)

| Field | Learner/reviewer entry |
|---|---|
| Criterion ID and attempt | G/P/D/R/O ID, attempt number and date |
| Revision and environment | Commit or source digest, environment ID, fixture digest |
| Expected and actual | Predeclared result, actual observations and units, exit status |
| Evidence reference | Relative path and run/test ID, raw logs and digest where applicable |
| Assessment | Pass / fail / inconclusive / blocked-unverified / pending / not applicable (optional only) |
| Reason and limitation | What evidence supports or prevents pass; scope and remaining uncertainty |
| Gap, owner and next action | Owning lesson, corrective work, retest scope and reviewer |
| Reviewer confirmation | Reviewer, date, accepted evidence revision; never self-fill on reviewer's behalf |

A single file can be referenced by multiple rows, but a row cannot pass without its own explanation and supporting evidence. If files or execution are inaccessible, mark the evidence unverified and rerun in a safe local environment. Record actual outputs distinctly from predicted or illustrative values. Do not publish the reference outputs as your own. Changed code, workload or environment may invalidate previous evidence; invalidate affected rows and retest dependencies, preserving earlier records.

## 7. Decision rules and progression

### 7.1 Status definitions

| Status | Meaning | Mandatory row effect |
|---|---|---|
| Pass | All row requirements independently verified by reviewer with reproducible evidence. | Satisfies row at recorded revision. |
| Fail | An observed requirement is violated, e.g. incorrect output, missing resource bound, unsafe action. | Remediate; no progression. |
| Inconclusive | Valid observations insufficient to decide required behavior or target. | Improve experiment and repeat; no progression. |
| Blocked/unverified | Required evidence/tool/prerequisite/reviewer cannot be verified. | Resolve blocker; no progression. |
| Pending | Not yet attempted/reviewed, or evidence has become stale. | Complete or retest; no progression. |
| Not applicable | Optional branch outside approved scope, with recorded justification. | Not permitted for any mandatory row; does not count as pass. |

Use a non-compensatory gate, not a weighted percentage. No score or faster result compensates for failed correctness, unsafe execution, missing required raw data, independent competence or unverified prerequisites. A mandatory row can never be marked not applicable. Optional status must be reviewed: O01/O02 genuine unavailability accepted only with demonstrated G02/G06 core evidence; O03/O04 not selected recorded with scope reason. Optional failure that invalidates a mandatory requirement is escalated to the relevant G/P row; do not waive it. An optional path with no effect on the core and documented safe isolation can be deferred with mentor approval; it is not certified.

### 7.2 Gate procedure (human assessment)

1. Validate the ledger: exactly R01–R05, G01–G11, P01–P08, D01–D06 and O01–O04, unique IDs, valid statuses, current evidence and reviewer decisions. If missing, duplicate, stale, contradictory or invalid, return incomplete evidence; do not count a malformed pass.
2. Evaluate all mandatory rows and the safety/integrity record. A mandatory failed row or actual safety/integrity violation means **remediation required**. Any unresolved mandatory pending, inconclusive, blocked/unverified, or not-applicable row prevents completion. Preserve all reasons, even if one dominates.
3. Resolve optional paths according to §2. A supported required-where-available tool not attempted or an unresolved optional dependency of a mandatory claim blocks review; genuinely unavailable/deferred optional capabilities with approved reason and core demonstration do not become passes. Confirm no undisclosed unsupported claims.
4. When every mandatory row passes, all applicable optional decisions are documented, and no safety/evidence issue remains, mark **eligible for final mentor review**. This is not automatic approval.
5. Record actual mentor approval, prerequisite and curriculum-governance confirmation, and final assessment revision. Until both approval and applicable formal freeze/progression requirements are satisfied, record **progression pending**. After verification, record **module completed / progression authorized**, with scope and excluded optional capabilities. If the question bank is not yet available or assessed, D06 is pending. Authoring the gate does not complete it.

Illustrative decision cases (not learner results): a correct lower-memory parser can be accepted despite slower execution if measured required budgets hold; an inconclusive speedup is not a pass for a required speed target; an unavailable Memray installation may be deferred if G06 and all mandatory core evidence pass and mentor accepts the documented limitation; an incorrect faster parser requires remediation regardless of measured savings. A mandatory row labelled not applicable is invalid. A confirmed safety or integrity violation requires remediation even with all rows marked pass.

## 8. Gap identification, targeted revision and reassessment

Use the smallest corrective exercise that demonstrates the missing skill, then rerun any affected dependencies. Do not repeat the whole module mechanically or change the goal to evade a failure. Example routing:

| Gap observed | Revisit | New independent evidence | Retest dependencies |
|---|---|---|---|
| Confusing self/cumulative time or flame widths | G01/G02 | Annotate a new profile or labelled stack, identify caller vs callee cost. | P04, D04 |
| Comparing instrumented timings or invalid ratios | G03/G04 | New matched timing protocol and arithmetic check, test invalid/threshold cases. | P03/P05/P06/P07, D04 |
| Claiming a leak from RSS or a single peak | G05/G06 | Matched repeated snapshots, retention owner and bounded fix; mark tool limits. | P04/P07, D04 |
| Disabling GC without restoring it | G07 | Controlled cyclic/acyclic test with forced failure and settings restoration. | P04/P06, safety |
| Overlong record read, lost final batch or partial output | G08 | Exact boundary and failure tests, read request and closure instrumentation. | P01/P02/P05/P06/P07/P08, D01–D03 |
| Unjustified cache or native rewrite | G09/G10/G11 | Evidence-backed option comparison, type/lifetime/error plan and fallback. | P06/P08, D04/D05 |
| Hidden skips, copied solution or unsupported claim | §5 | Restore test integrity, new holdout/mutation and unaided implementation. | All affected G/P/D, safety/integrity |
| Unsupported platform or absent authorized reviewer | R02/R03/R05, §2 | Obtain prerequisite evidence, compatible local environment or review confirmation; do not fake outputs. | Affected rows, progression |

For each failed or blocked row, record first attempt, defect or gap category (knowledge, implementation, experiment, safety, evidence, dependency), owning lesson, concrete revision task, acceptance condition and affected tests. Retest with a fresh equivalent input or challenge and record the new revision, commands, outputs, reviewer and decision. Repeat until satisfied; do not label a learning gap as resolved on the basis of reading alone. When code changes, rerun entire correctness suite and relevant performance/diagnostic matrix; environment changes require matched new baseline and candidate. Review all P01–P08 again before final acceptance. Use practice questions to target gaps; do not require an arbitrary percentage to offset missing mastery.

## 9. Completion record and next steps

This is a blank assessment instrument; no row has been awarded a pass. Fill the ledger before requesting review. The following register provides the exact mandatory and conditional inventory. Record evidence, not merely check marks.

| ID group | Required status | Current learner status |
|---|---|---|
| R01–R05 (5) | All pass | Pending |
| G01–G11 (11) | All pass | Pending |
| P01–P08 (8) | All pass | Pending |
| D01–D06 (6) | All pass | Pending |
| O01–O04 (4) | Explicit reviewed disposition, required if promoted to mandatory dependency | Pending |
| Safety and evidence integrity | No unresolved violation | Pending |
| Mentor decision and governance | Actual recorded approval and verified progression prerequisites | Pending |

**Mandatory row inventory:** 30 distinct R/G/P/D rows; 4 conditional O rows; safety/integrity, final approval and governance are additional non-compensatory conditions, not scored rows. Do not compute a percentage that suggests completion before these conditions hold.

| Final record | Entry |
|---|---|
| Learner and reviewer | Pending |
| Project revision and evidence index | Pending |
| Required criterion status and gaps | Pending |
| Optional capability dispositions and limitations | Pending |
| Safety and integrity review | Pending |
| Question-bank assessment and remediation | Pending |
| Project P01–P08 acceptance | Pending |
| Prerequisite and curriculum governance verification | Pending |
| Final module decision, date and authorized reviewer | Pending |
| Scope of completion and remaining learning plan | Pending |

After completion is genuinely authorized, transfer the bounded data processing, profiling and evidence-based optimization competencies to subsequent runtime engineering and the Stage 1 streaming-log-processing toolkit or production application projects. Those are distinct future learning deliverables, not completed by this gate. Until then, revise the owning lessons, finish the independent project and complete the [practice questions](practice-questions.md) once delivered. This gate alone certifies neither production readiness nor mastery of unrelated concurrency or native-language engineering.
