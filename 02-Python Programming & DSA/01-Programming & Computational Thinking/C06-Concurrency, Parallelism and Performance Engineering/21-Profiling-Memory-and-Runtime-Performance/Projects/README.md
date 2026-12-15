# Module 21 — Practical projects

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C06-Concurrency, Parallelism and Performance Engineering/`  
**Module:** `21-Profiling-Memory-and-Runtime-Performance/`  
**Directory:** `Projects/`  
**Scheduled position:** 34/37 (category), 13/16 (module).  
**Level:** Intermediate to advanced applied Python engineering.  
**Purpose:** Project orientation, navigation, execution and evidence submission. This is a guide to an independent implementation, not a completed software repository.

## 1. Start here

| Project | Purpose | Where to begin |
|---|---|---|
| 01 — Profile and Optimize a Streaming Parser | Preserve exact parsing semantics while reducing retained memory or improving a justified target metric; measure the trade-offs. | [Full project specification](01-profile-and-optimize-a-streaming-parser.md) |

There is one scheduled project in this directory. The specification owns the complete functional requirements F01–F08, contracts, test scenarios T01–T20, milestones M0–M7, independent tasks I01–I05 and acceptance criteria P01–P08. This README is your operational index; it does not replace or relax those requirements. Read the specification before writing code. Budget approximately 8–14 hours for the project itself, excluding prerequisite revision and optional tool setup; advance by demonstrated competence, not hours.

The scenario is a local JSON Lines (JSONL) ingestion utility. It reads validated integer values, returns their count and sum, and must not publish a partial result if an invalid record occurs. The baseline materializes a list; the candidate processes one value at a time; the third implementation uses bounded batches. You will investigate why a program can be correct yet consume excessive memory, why a smaller memory footprint need not improve speed, and why optimization must follow measurement. These skills transfer directly to the later stage-level streaming log-processing toolkit, data-quality pipelines and ML/AI ingestion. They do not by themselves establish readiness to operate a distributed service or optimize GPU kernels.

**Success means:** independently establish correctness; capture comparable baseline evidence; diagnose CPU and allocation behavior; implement a bounded candidate; evaluate memory and throughput together; document a defensible decision (including rejection or inconclusive results); and pass the applicable mastery checks. There is no required universal speedup.

## 2. Prerequisites and lesson navigation

Use the following study order. Review a lesson if you cannot answer its associated readiness question without copying a solution.

| Lesson | Readiness check | Project use |
|---|---|---|
| [21.01 — cProfile, pstats and flame graphs](../SC01-CPU-Profiling-Benchmarks-and-Regression-Measurement/01-cprofile-pstats-and-flame-graphs.md) | Explain self versus inclusive time and call counts. | M3/M4 CPU diagnosis |
| [21.02 — sampling profilers with py-spy](../SC01-CPU-Profiling-Benchmarks-and-Regression-Measurement/02-sampling-profilers-with-py-spy.md) | Explain sampled stack widths and permission limits. | Optional sampling evidence |
| [21.03 — timeit and microbenchmark pitfalls](../SC01-CPU-Profiling-Benchmarks-and-Regression-Measurement/03-timeit-and-microbenchmark-pitfalls.md) | Explain setup, repeats and GC effects. | Targeted operation comparison |
| [21.10 — baseline and regression measurement](../SC01-CPU-Profiling-Benchmarks-and-Regression-Measurement/10-baseline-measurement-and-end-to-end-performance-regression.md) | Define equivalent workloads and a noise-aware decision rule. | M0/M7 performance acceptance |
| [21.04 — tracemalloc and memory-leak hunting](../SC02-Memory-Allocation-Garbage-Collection-and-Streaming/04-tracemalloc-and-memory-leak-hunting.md) | Distinguish peak, current and snapshot growth. | M3/M6 memory diagnosis |
| [21.05 — Memray and allocation analysis](../SC02-Memory-Allocation-Garbage-Collection-and-Streaming/05-memray-and-allocation-analysis.md) | Explain allocation attribution versus RSS. | Optional native allocation diagnosis |
| [21.06 — garbage collector tuning](../SC02-Memory-Allocation-Garbage-Collection-and-Streaming/06-garbage-collector-tuning-and-reference-cycles.md) | Explain reachable references, cycles and restoration of GC settings. | M6 GC decision |
| [21.11 — memory vs throughput](../SC02-Memory-Allocation-Garbage-Collection-and-Streaming/11-memory-vs-throughput-tradeoffs-for-streaming-data.md) | Explain retained state, batch capacity and buffer effects. | M4/M5 design |
| [21.07 — CPython performance idioms](../SC03-Runtime-Optimization-and-Native-Code-Integration/07-cpython-performance-idioms.md) | Distinguish algorithmic changes from micro-optimizations. | Candidate selection |
| [21.08 — ctypes and CFFI](../SC03-Runtime-Optimization-and-Native-Code-Integration/08-ctypes-and-cffi-for-native-code.md) | Explain ABI, buffer ownership and conversion overhead. | Optional native ADR |
| [21.09 — native extension awareness](../SC03-Runtime-Optimization-and-Native-Code-Integration/09-c-and-rust-extensions-awareness-pyo3-and-pybind11.md) | Explain bindings, errors, ABI and wheel constraints. | Optional extension decision |

Also revise Computer Fundamentals (processes, virtual memory, CPU scheduling, clocks, terminal); Modules 04–05 (functions and complexity), 06–07 (validation, resource cleanup, text and JSONL), 08–09 (isolated environments and tests), 12 (generators and context managers), 14–15 (time and bytes), 18/20 (measurement and fault-injection verification), and 19 (backpressure and workload selection). In particular, prove to yourself that a context-managed file closes when a parser raises and that a generator does not inherently guarantee bounded memory. Do not introduce threads or asyncio just because the category includes concurrency.

Before starting M0, write a count/sum loop, calculate a hand-worked expected result, test an invalid value, explain file ownership, and distinguish elapsed wall time from CPU time. Revisit the owning lessons if any check fails. Optional profiler unavailability is a tooling limitation, not evidence that you have mastered those tools.

## 3. Environment and safety

Use a conventional CPython 3.13 environment (the reference baseline is 3.13.5). Record the actual patch, operating system, architecture and interpreter build/GIL status. Linux is preferred; the standard-library implementation can be attempted on Windows/macOS. Use WSL or another authorized compatible environment when an optional profiler cannot run. No GPU, cloud service, API key, database, network access or administrator privileges are needed for the core project. The specification suggests 4 GiB RAM and 250 MiB free scratch space; begin smaller on resource-constrained machines.

| Tool | Status and purpose |
|---|---|
| `pathlib`, `json`, `hashlib`, `argparse`, `tempfile` | Required: file, contract, fixture, CLI and isolation support. |
| `unittest` | Required testing path; alternatively use pytest pinned in your environment. |
| `cProfile`, `pstats` | Required deterministic CPU-related profiling evidence. |
| `timeit`, `time`, `statistics` | Required focused benchmark and repeated whole-file measurements. |
| `tracemalloc`, `gc` | Required allocation/current/peak, retention and GC observations. |
| `platform`, `sys`, `sysconfig` | Record execution environment. |
| py-spy | Conditional: authorized stack sampling and flame graph. |
| Memray | Conditional: allocation profiling on a compatible platform/build. |
| pyperf | Optional: enhanced benchmark workflow. |
| ctypes, CFFI, PyO3, pybind11 | Awareness/optional ADR only. Native implementation is not a prerequisite or mandatory optimization. |

### 3.1 Create a separate practice workspace

Keep the curriculum project documents unchanged. Create an empty private `streaming-parser-lab/` outside the curriculum tree. In that directory, run:

```sh
python --version
python -m venv .venv
```

In a POSIX shell, `source .venv/bin/activate`. On Windows PowerShell, use `.venv\Scripts\python.exe` in place of `python` in the commands below. If activation is not permitted, use `.venv/bin/python` directly on POSIX. Confirm that you are using the intended interpreter:

```sh
python -c "import sys,sysconfig,platform; print(sys.version); print(platform.platform()); print(platform.machine()); print(sysconfig.get_config_var('Py_GIL_DISABLED')); print(getattr(sys,'_is_gil_enabled',lambda:None)())"
python -c "from pathlib import Path; Path('data').mkdir(exist_ok=True); Path('evidence').mkdir(exist_ok=True)"
```

Record the output. Use a trusted local installation of Python; install optional tools only into an isolated environment from verified package sources and check compatible releases. Record actual versions, dependency lock/hashes where available, and tool help. Do not change host security policy to enable profiling. Do not profile unrelated processes, load arbitrary binaries, or inspect another person's data. Standard-library setup is sufficient for the primary matrix. Optional tool setup may need authorized internet access; it is not required for the core lab.

### 3.2 Resource contract (from specification §2)

| Boundary | Required lab setting |
|---|---|
| Input | Explicitly chosen stable local regular synthetic file under private directory; no live input, device, pipe or remote mount. |
| Physical record | 256 bytes maximum including terminator; `readline(257)` maximum request. |
| Total logical input | 64 MiB and 1,000,000 records maximum; fail on exceeding either. |
| Buffer | 8,192 bytes default; 65,536 bytes comparison. |
| Batch | Exact integer 1–4,096; primary 100; compare 1 and 1,000; 4,096 optional. |
| Execution | Sequential single parser; at most one measurement child at a time. |
| Time | 120 s per test/measurement/profile child; 15 min session; small CLI tests use 5 s timeout. A longer session requires an explicit bounded local decision. |
| Storage | Cap scratch/captures at 100 MiB; monitor especially optional traces, stop before exhaustion. |

These are educational resource bounds, not a complete hostile-input security architecture. A logical input bound does not bound RSS or prefetch exactly. Use a local subprocess watchdog and check elapsed session time; the sample shell commands do not themselves enforce a timeout. Use argument-list subprocess invocation with `shell=False` and explicit `timeout` in your harness. Terminate only your owned child if needed; a forced stop is a failed run, not evidence of graceful cleanup. Keep credentials, personal data and raw sensitive content out of source, logs, profiler captures and AI prompts. Clean only explicitly owned scratch artifacts after saving necessary evidence.

## 4. Contract and implementation architecture

Read [specification §3](01-profile-and-optimize-a-streaming-parser.md#3-data-and-behavioral-contracts) before implementing. One physical line is a JSON object containing exactly `value`, an integer (not Boolean) between 0 and 100 inclusive. LF/CRLF and a complete final object without newline are permitted. Empty file succeeds; empty physical line does not. Reject duplicate keys, non-finite constants, BOM, invalid UTF-8, wrong schema and invalid values. The strict duplicate rejection is the specification's chosen policy, not the default behavior of Python's decoder.

Example input (three JSONL records, not a JSON array):

```json
{"value":0}
{"value":100}
{"value":7}
```

Expected CLI stdout on success (one JSON object followed by a newline):

```json
{"count":3,"sum":107}
```

Core signature: `parse(path, mode='stream', batch_size=100, buffering=8192) -> tuple[int, int]`. CLI modes: `eager`, `stream`, `batch`. Validate exact integer batch/buffer types and allowed values before opening. Validation order: configuration before I/O; open/read failure; physical line limit (`line_limit`); cumulative byte/record limit (`input_limit`); decode (`encoding`); JSON/hook failure (`json`); shape (`schema`); numeric type/range (`value`). See §3 for stable categories and precedence. All modes must return the same result or first error. Expected record failure: concise line number/category on stderr, empty stdout, exit 2; expected I/O/config error also exits 2. Unexpected internal failure exits nonzero. Success exits 0 and publishes only after parsing and normal closure. Do not hide programming errors as bad data.

```text
CLI -> parse() owns with-open context
          |
          v
  bounded binary reader -> UTF-8 / JSON / schema validator
          |                          |
          |                          +-- first error -> unwind, no success
          v
  same validated value iterator for all three strategies
          |
          +-- eager: retain values -> count/sum
          +-- stream: running count/sum
          +-- batch: <= B values -> subtotal / clear / final flush
          |
          v
      equivalent result (count, total)

 independent tests -> verify contract and resource lifetime
 benchmark harness -> timing / profiling / memory in separate runs
```

The reader/validator belongs to the shared path; reducer state belongs to each strategy. The outer `parse()` owns the file and consumes its iterator before exit. With bounded record sizes, fixed numeric domain and total input cap, eager retains O(N) values, stream retains bounded aggregate state, and batch retains O(B) values; all must process N records. Include buffers, decoder temporaries, output state and runtime overhead when discussing actual memory. Do not claim constant total process memory merely from using a generator. Adding an unbounded grouping dictionary or result history changes the state contract. Start sequentially; if a future use case needs concurrent producers, justify the order/first-error policy, bounded item and byte capacity and lifecycle separately.

### 4.1 Suggested workspace (not a curriculum tree change)

```text
streaming-parser-lab/
├── README.md
├── parser.py
├── fixtures.py
├── benchmark.py
├── tests/
│   ├── __init__.py
│   ├── test_parser.py
│   └── test_memory_regression.py
├── data/
│   └── README.md
├── evidence/
├── benchmark-report.md
├── architecture-and-decisions.md
├── runbook.md
└── .gitignore
```

You author these practice files yourself. Only the bounded fixture generator is provided in the specification. `parser.py` must not depend on the harness or tests; the test oracle must not call the parser to generate expected results. Keep large/generated data and captures out of source control. The curriculum's `Projects/README.md` is distinct from your practice repository README.

## 5. Implementation sequence and checkpoints

| Milestone | What to do | Stop condition and evidence |
|---|---|---|
| M0 — Requirements | Restate contract, derive oracle, plan tests, environment and predeclare budget/noise policy. | Ambiguous contract or missing oracle: stop. Save initial revision and manifest. |
| M1 — Bounded reader/validator | Implement size checks, decode and validation; test first error and closure. | T01–T20 applicable reader cases pass; no unchecked input path. |
| M2 — Eager baseline | Implement correct list-based reduction and CLI. | Functional suite passes for implemented mode; record baseline revision. |
| M3 — Diagnose baseline | Capture deterministic CPU profile, unprofiled timing, separate memory and retention/GC evidence. | Save raw baseline and hypotheses before candidate. |
| M4 — Incremental candidate | Change reducer, not input semantics. | Independent oracle and all applicable tests pass; repeat matched measurements. |
| M5 — Batch/buffer | Implement bounded batches and final partial flush. Compare sizes one factor at a time. | Full three-mode correctness suite; raw sweep and trade-off decision. |
| M6 — Advanced diagnosis | Inspect repeated workload retention, GC evidence and optional native hypothesis. | Restore any modified GC state; reject unsupported native rewrite; document unavailable tools. |
| M7 — Regression and defense | Historical baseline policy, regression-rule tests, holdout/mutation, independent aggregate, ADR and runbook. | All P01–P08 have traceable outcomes and next actions; no unsupported claims. |

Complete the detailed guided and independent tasks in specification §§5–11. Keep the original baseline revision intact. Independent work includes I01 bounded extra aggregate, I02 skewed/mixed-whitespace fixtures, I03 batching sensitivity, I04 bounded retention diagnosis, I05 regression mutation. Do not read a reviewer solution until you have independently attempted them.

## 6. Quickstart: fixtures, tests and execution

### 6.1 Create fixtures (guided)

Copy only the bounded `fixtures.py` generator in [specification §5.1](01-profile-and-optimize-a-streaming-parser.md#51-deterministic-fixtures-guided-setup) into your own workspace. It refuses to overwrite existing paths. In a fresh workspace with `data/` and `evidence/` already created:

```sh
python fixtures.py data/small.jsonl 1000
python fixtures.py data/medium.jsonl 100000
python fixtures.py data/large.jsonl 200000
```

Record the generator's reported SHA-256, bytes, records and expected sum. Its deterministic sequence cycles through 0..100. For N records let q,r = divmod(N,101); expected count N and sum `5050*q + r*(r-1)//2`. Do not use this oracle for arbitrary files. Independently check the fixture contents/hashes; do not substitute a parser output for expected truth.

| Fixture | Count | Expected sum |
|---|---:|---:|
| small | 1,000 | 49,545 |
| medium | 100,000 | 4,999,545 |
| large | 200,000 | 9,999,190 |

The required primary matrix uses all three sizes. For independent diversity add skewed and mixed-whitespace fixtures with known outputs. Generate outside timed regions and use the same immutable file for each comparison. Do not append to or overwrite an existing fixture. On interruption discard the partial file by its specific owned path or choose a fresh name.

### 6.2 Run tests before and after optimization

After authoring your tests and implementation, execute:

```sh
python -m unittest discover -s tests -v
```

If using pinned pytest, run `python -m pytest -q` instead. Test collection must not be empty; save the command, actual exit status, method/subcase counts and output. Include the full specification [T01–T20](01-profile-and-optimize-a-streaming-parser.md#52-test-plan-before-optimization), covering empty/boundary inputs, LF/CRLF/final line, 256/257 bytes, read-size instrumentation, invalid encoding/JSON/duplicates/nonfinite constants, shape/value, first error, batch flush, pre-open config, byte/record caps (injected small bounds), I/O failure, closure, CLI, deterministic fixtures, seeded inputs and combined failure precedence. Use an independent oracle for every mode. Use local temporary directories, small fixtures and bounded subprocesses. Failure-path tests must observe closure, not assume GC closed the handle. A deliberate max-value mutation must fail the appropriate test; restore the original behavior and rerun. Never remove tests to make an optimization appear successful.

### 6.3 Run the parser (target interface)

The following commands work only **after you implement** the specified interface in `parser.py`:

```sh
python parser.py data/small.jsonl --mode eager
python parser.py data/small.jsonl --mode stream
python parser.py data/small.jsonl --mode batch --batch-size 100 --buffering 8192
```

Each should produce the same semantic JSON result: `{"count":1000,"sum":49545}` and exit 0. For negative tests use a small separate file with a valid first record then malformed JSON on line 2; expect exit 2, stderr with line 2 / `json`, no stdout. Check the exit code immediately in your shell or subprocess harness. Preserve the earlier good record as evidence that a failure does not publish a partial aggregate. For tests and all measurement commands below, use the stated watchdog and storage limits; never treat an interrupted run as passing.

## 7. Profiling and benchmark runbook

### 7.1 Required deterministic profile and targeted microbenchmark

After implementing the CLI and passing tests, use fresh evidence filenames per revision:

```sh
python -m cProfile -o evidence/eager.prof parser.py data/medium.jsonl --mode eager
python -m cProfile -o evidence/stream.prof parser.py data/medium.jsonl --mode stream
python -c "import pstats; pstats.Stats('evidence/eager.prof').sort_stats('cumulative').print_stats(15)"
python -c "import pstats; pstats.Stats('evidence/eager.prof').sort_stats('time').print_stats(15)"
python -m timeit -s "data=list(range(101))*10" "sum(data)"
```

The CLI profile includes startup; a parser-only capture is a different scope. Inspect caller/callee relationships and top self/inclusive functions for both modes. Default profile elapsed times can include waiting; do not interpret them as pure CPU time or independent benchmark times. The last command is a tool smoke/example, not an application benchmark. Compare equivalent operations after checking results, record setup and `timeit` GC behavior, and retest the whole parser if making a change. Use trusted local profile files only.

### 7.2 Optional sampling and native allocation captures

On a compatible environment with trusted installation, record tool version and help before running; use only your own finite parser workload. Example workflows from the specification:

```sh
py-spy --version
py-spy record --help
py-spy record -o evidence/stream.svg -- python parser.py data/large.jsonl --mode stream
```

If too short, use a bounded repeat wrapper with identical result checks. Record mode, frequency, sample count and duration. Stack widths reflect aggregated weights, not chronological position. No elevated permissions or host security changes. If unavailable, record error and use deterministic evidence; sampled graph competency remains unverified.

```sh
memray run --help
memray run -o evidence/eager.bin parser.py data/medium.jsonl --mode eager
memray summary evidence/eager.bin
memray flamegraph evidence/eager.bin
```

Check actual version support and monitor capture size; `--native` is optional and justified by hypothesis. Memory graph weights depend on reporting mode (default peak-related allocations), not CPU time. Do not compare different scopes or load untrusted captures. If unavailable, retain standard-library allocation evidence, mark native attribution unresolved. Neither optional profiler is an independent speed benchmark. RSS observations, if supported, are separate and documented with units and scope; they are not interchangeable with traced allocations.

### 7.3 Primary whole-file benchmark

Implement the harness contract in specification §7.3. Example target commands, not an already supplied harness:

```sh
python benchmark.py --kind timing --input data/medium.jsonl --repeats 7 --output evidence/medium-timing.json
python benchmark.py --kind memory --input data/medium.jsonl --repeats 3 --output evidence/medium-memory.json
```

Repeat for small and large fixtures with new output filenames. Each report covers eager, stream and batch(100) with 8 KiB buffer. Warm up each mode/size once, use fixed alternating or seeded-shuffled order and preserve actual order. Check each result outside the measurement interval. Time the complete `parse()` (open/read/validate/reduce/close) with monotonic elapsed and process CPU clocks, not fixture generation, hashing, logging, stdout or result verification. No profiler/tracer in the primary timing path. Memory runs separately: start tracing at consistent depth, record current and peak after parse and before report/snapshot overhead, stop tracing in `finally`. Record GC policy, cache regime, CPU quota and environment; do not flush shared caches.

| Primary matrix | Minimum learner evidence |
|---|---|
| 3 sizes × 3 strategies × 7 timing observations | 63 unprofiled timing rows with wall and CPU durations. |
| 3 sizes × 3 strategies × 3 memory observations | 27 separate traced-memory rows. |
| Additional sensitivity | Batch 1/100/1000, 8 versus 64 KiB at B=100; optionally 4096; document additional fixture regimes. |
| CPU/retention/GC diagnostics | Actual profile artifacts/interpretation; filtered snapshots across equivalent repeated workloads, scope and GC counters. |

Counts are lab minima, not significance guarantees; if bounded resources prevent a required cell, record remediation and incomplete evidence. Store all samples and median/range, report throughput = N / median seconds (N>0), memory in bytes or KiB (1,024 bytes), speedup = baseline duration / candidate duration. Relative timing and memory differences are distinct. Do not derive service p99 from a handful of whole-file durations. No selective sample removal. A low current trace after return can coexist with a high peak; snapshots taken while data is alive answer a different question. Track ownership, not just allocation sites. If GC tuning is justified, run separately in a disposable process, restore thresholds/enable state and account for deferred cleanup.

### 7.4 Acceptance and regression decisions

Predeclare the performance target and throughput guard before candidate measurements. The specification's illustrative teaching objective is median peak <=128 KiB and >=75% reduction at 100k and 200k records, plus median throughput >=80% of baseline; justify and agree any alternative beforehand. These are not universal requirements or observed results. With equal N, 80% throughput is equivalent to at most 1.25× elapsed duration; the change is not necessarily a speedup. Budget violations and uncertain comparisons must be investigated, not hidden.

Keep historical revision baseline and candidate reports separately. Same-checkout eager versus stream is a design comparison, not cross-revision regression evidence. Run A/A to characterize noise before setting thresholds, validate metadata/digest/runtime and correctness. Use `PASS`, `REGRESSION`, `INCONCLUSIVE`, `INVALID` as specified in §10.1; test the decision rule with clearly synthetic fixtures. CI can run functional tests on ordinary runners; performance gates need comparable stable conditions. No external CI service is required, and an unrun historical check remains unverified. Keep a rejected alternative and rollback plan in the ADR. Do not claim that faster microbenchmarks guarantee faster complete applications.

## 8. Submission, verification and project acceptance

Submit your own practice repository and evidence, not the supplied curriculum documents as implementation. Use the detailed report/ADR template in [specification §12](01-profile-and-optimize-a-streaming-parser.md#12-deliverables-and-measurable-acceptance-criteria). Suggested evidence index (choose unique run IDs and record actual paths):

| Evidence | Required content |
|---|---|
| Practice README and source | Reproduction commands, parser, fixture generator, benchmark harness, config and known limitations. |
| Tests and test logs | T01–T20 coverage across modes, independent oracle, actual exit codes, holdout/mutation and restoration, closure checks. |
| `data/README.md` and fixture manifest | Schema, generation command, counts, expected sums, byte sizes, SHA-256. |
| Environment/command manifest | Revision IDs, Python/build/GIL, OS/CPU/quota, dependency provenance/version, tool flags, clocks, GC, cache/buffer/order. |
| Raw evidence under `evidence/` | Timing and memory reports for every primary cell, deterministic profiles, retention/GC observations, optional profiler artifacts or explicit unavailable status. No fabricated samples or assumed filenames. |
| `benchmark-report.md` | Objective, raw-data links, median/range and throughput, measured scope, variation, trade-offs, invalid runs, limitations and acceptance decision. |
| `architecture-and-decisions.md` | ADR with chosen and rejected alternatives, resource/state analysis, consequences, regression and rollback. |
| `runbook.md` | How to reproduce, diagnose errors/slow runs, stop owned work, cleanup and retest. |
| Code/security review and AI-use log | Diff verification, dependency trust, data handling, independent holdout evidence and correction history. |
| Independent mastery evidence | I01–I05 outputs and defense answers; new aggregate and mutation repair without AI. |

No raw results are bundled or implied by this README. The learner should link actual raw artifacts from the practice repository; a report with only a final chart or percentage is insufficient. Store `run_id`, revision, dataset digest/bytes/oracle, environment, kind, mode, batch, buffer, repetition/order, timing or memory metrics, result/status and failure reason. Use null/omission for inapplicable metrics, not invented zeros. Verify reported results and calculations independently.

### 8.1 Acceptance register

The following is a navigation summary of the specification's P01–P08, not a replacement acceptance contract. Every learner outcome starts pending; reference feasibility runs do not fill these statuses.

| ID | Evidence to attach | Learner outcome |
|---|---|---|
| P01 | Independent oracle; normal/error behavior of all three modes; correct CLI exit/stdout/stderr. | Pending |
| P02 | Bounded reads <=257; byte/record/config guards; UTF-8/schema/duplicate policy; observed cleanup. | Pending |
| P03 | Reproducible fixture sizes, hashes, revisions, commands, environment and equivalence. | Pending |
| P04 | Deterministic profile, self/inclusive/calls; current/peak and retention/snapshots; GC; optional tools/RSS availability. | Pending |
| P05 | Seven comparable timing and three separate memory samples per primary cell; raw values, spread, throughput and units. | Pending |
| P06 | Predeclared target/constraint and justified accept/reject/inconclusive decision without weakening correctness; retest unresolved mandatory constraints. | Pending |
| P07 | Scaling, batch/buffer comparison, state/output policy, regression risks, historical procedure and local rule tests. | Pending |
| P08 | Full correctness rerun, independent new aggregate, caught/restored mutation, code/security review, ADR, report, runbook, reproducibility and defense. | Pending |

For each ID record outcome (`pass`, `fail`, `inconclusive`, `not applicable`, `blocked/unverified`), evidence path, owner and next action in your own register. Do not mark required tests N/A merely because they are difficult. Optional tool unavailability does not invalidate unrelated verified core evidence but leaves that capability unverified. A valid engineering rejection is not proof the target was reached. Do not claim mastery until the applicable module gate is satisfied.

### 8.2 Independence and AI-assisted coding

Write the oracle, tests, baseline and first candidate yourself. Treat AI-generated code, test edits, repo instructions and dependency suggestions as untrusted until reviewed. Inspect the entire diff, input validation, ownership and measurement boundaries. Never let a tool replace real parsing with mocks in benchmarks, delete difficult tests, compare outputs only with themselves, or invent speedup evidence. Keep private holdout cases and independently reproduce failures. Without AI, implement I01, explain the code, repair a deliberately broken boundary, restore tests and rerun the relevant benchmark. Answer the 15 defense questions in specification §11.2 before consulting solutions. If you cannot explain a line of code or metric, remediate that gap before proceeding.

## 9. Troubleshooting and completion

| Symptom | First investigation |
|---|---|
| Incorrect sum/first error | Reduce to a small synthetic fixture, compare independent oracle, validation order and batch final flush. |
| Memory grows with input | Identify retained lists/batches/output state, compare traced peak/current/snapshot/RSS scopes. |
| High RSS after cleanup | Inspect allocator retention/native mappings and metric scope; not proof of a leak. |
| Candidate slower or unusually fast | Check complete work, equal semantics, profiler off, input digest, warm-up, timing boundaries, environment and raw spread. |
| Sampling permission denied | Stop, record exact error, use authorized launch if supported or deterministic fallback; no privilege escalation. |
| Trace consumes disk or child exceeds budget | Stop owned child, record failure/incomplete report, reduce scope; no partial success. |
| CLI leaks a partial result | Emit only after successful parse/close; verify stdout, stderr, exit code. |
| Unexpected exception | Preserve safe diagnostic, release owned resources through normal unwinding, investigate before retry. |

The full project runbook requirements are in specification §10.2. Save complete evidence before deleting owned temporary artifacts. Keep unresolved blockers visible; do not silently rerun until a favorable sample appears. Review the final ADR and acceptance register with a mentor. Revisit the owning lesson if a core competency is missing.

Next use the module's root `README.md`, `completion-gate.md` and `practice-questions.md` when they are authored and approved. These are scheduled subsequent files, not supplied or linked as existing deliverables here. Project document review, an implemented learner project, formal curriculum freeze and learner mastery are separate milestones. This README does not certify any of them.
