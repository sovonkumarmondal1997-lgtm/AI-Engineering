# Project 01 — Profile and Optimize a Streaming Parser

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C06-Concurrency, Parallelism and Performance Engineering/`  
**Module:** `21-Profiling-Memory-and-Runtime-Performance/`  
**Directory:** `Projects/`  
**Position:** 33/37 in the category; 12/16 in the module.  
**Level:** Intermediate → advanced applied Python engineering.  
**Environment:** conventional CPython 3.13 (reference baseline 3.13.5); local isolated workspace.  
**Project type:** independent implementation and performance investigation, with guided milestones; no completed learner repository is supplied.  
**Suggested effort:** 8–14 hours, excluding prerequisite remediation or optional tool setup. Pace by evidence, not elapsed study hours.

## 1. Project overview and problem statement

A data-ingestion utility reads local JSON Lines (JSONL) records, validates each record and returns the number of records and sum of their values. Its initial implementation collects every parsed value into a list before computing these aggregates. It can be correct and still consume more memory as input grows. Its replacement must retain the same externally observable behavior, including the first error on invalid input, while using less memory or achieving another justified performance objective.

Your responsibility is not to make a benchmark number look impressive. You must establish the original behavior independently, collect a baseline, identify actual bottlenecks, propose a focused change, test it, measure again and defend whether the change is worth adopting. A smaller traced-memory peak with unchanged or somewhat worse throughput may be a successful memory-first design if it meets your agreed constraints. A negative or inconclusive optimization result is legitimate evidence, not an invitation to remove validation or manipulate measurements.

This project integrates all eleven numbered Module 21 lessons. It is a small local parser, not a distributed data platform or a model-training system. You will build the implementation yourself; the specification gives precise contracts, fixtures, verification methods and graduated guidance, not the finished parser.

### 1.1 Real-world context

- **Software/backend engineering:** parsing service logs or validating a bounded upload before computing a report; avoid accepting partial results after a parse failure.
- **Data engineering:** ingestion of JSONL datasets without materializing every row. Production jobs also need checkpointing, schema evolution, durability and observability; those are beyond this exercise.
- **ML/MLOps:** preparing training-data manifests or feature statistics under worker-memory limits; parser throughput is one part of a training pipeline, not GPU throughput.
- **GenAI/agent engineering:** document and evaluation record ingestion; limit input and retained state before handing work to a tokenizer or model. No LLM/API requests are needed here.
- **SRE/AI infrastructure:** interpreting CPU profiles, memory trends, and regressions before scaling workers; a local traced-memory improvement cannot by itself establish cloud cost savings.

### 1.2 Outcomes and prerequisite self-check

| Curriculum owner | Before starting, independently demonstrate | Where used |
|---|---|---|
| Computer fundamentals, OS, terminal/Linux | Explain process address space, RAM, page cache, CPU time versus elapsed time; run a local script | Environment and metrics |
| Modules 04–05 | Write a count/sum loop; explain its invariant and list storage | Reducers and complexity |
| Modules 06–07 | Use `with`, distinguish exception types, decode JSONL, distinguish empty input from invalid record | Reader, validation, errors |
| Modules 08–09 | Use isolated Python, imports/main guard, executable tests and independent expected values | Workspace and regression tests |
| Modules 12, 14–15 | Explain generator suspension/closure, bytes versus text, monotonic clocks | Bounded reads and instrumentation |
| Modules 18, 20 | Explain measurement, cleanup, fault injection and repeatability | Experiments and failure tests |
| Module 19 | Explain backpressure, worker ownership and why adding workers may hurt performance | Sequential design decision; optional queue discussion |
| 21.01–03, 21.10 | Interpret profile columns, sample stacks, benchmark variability and baseline comparability | CPU and benchmark evidence |
| 21.04–06, 21.11 | Explain traced peak/current, RSS, cycles, batch/buffer sizing | Memory diagnostics and trade-offs |
| 21.07–09 | Choose an algorithmic change first; explain conversion, ABI and native ownership costs | Optimization ADR; native extension decision |

If a prerequisite is weak, revisit its owning lesson rather than copying a solution. You should finish able to construct a reproducible performance experiment, independently validate outputs, explain observed allocation growth, choose a maintainable streaming architecture, and reject a proposed change when evidence does not justify it. Authoring progress in the curriculum is not evidence that these skills have been mastered.

## 2. Requirements, constraints and lab environment

### 2.1 Functional requirements

| ID | Requirement |
|---|---|
| F01 | Read one explicitly chosen, stable, local regular file as UTF-8 JSONL using bounded binary reads. |
| F02 | Validate the physical line length, UTF-8 encoding, JSON syntax, duplicate keys, object schema and numeric range in that order (total input bounds before decoding). |
| F03 | Return count and sum for every valid record; empty file returns zero for both. |
| F04 | On first invalid record, fail the entire operation with a line number and stable error category; no partial aggregate printed. |
| F05 | Supply eager baseline, one-pass incremental and bounded-batch reducers using the same reader and validator. |
| F06 | Expose explicit mode, batch size and buffer configuration; reject unsupported settings before opening the file. |
| F07 | Provide deterministic dataset creation, correctness tests, CPU profiles, memory measurements and repeatable benchmark reports. |
| F08 | Propose an independently implemented additional bounded aggregate and test its semantics. |

### 2.2 Non-functional requirements and safety limits

| Item | Project teaching configuration |
|---|---|
| Python | CPython 3.13 conventional build; record actual patch and GIL state. Other versions are optional compatibility experiments. |
| OS | Linux preferred; macOS/Windows may execute the standard-library core. Use WSL or supported local environment for unavailable profilers, without bypassing restrictions. |
| Hardware | Ordinary CPU laptop/desktop; suggest 4 GiB RAM or more and 250 MiB available scratch space; no GPU or cloud required. Start with the smallest fixture if resources are constrained. |
| File input | Local regular synthetic file under your private lab directory. No pipes, devices, production files, remote mounts or mutable live inputs. |
| Max physical line | 256 bytes including LF or CRLF if present. Reader requests at most 257 bytes at a time. |
| Max total logical input | 64 MiB and 1,000,000 records; fail if either is exceeded. Limits are educational, not hardened hostile-input guarantees. |
| Fixture sizes | 1,000; 100,000; 200,000 records; optionally increase toward 1,000,000 only after checking memory/time/storage. |
| Buffer | 8 KiB default or 64 KiB experimental input buffering. Both use same line cap. |
| Batch | 1–4,096 values; primary comparison uses 100, additional sweep 1, 1,000 and optionally 4,096. |
| Concurrency | One parser in one process, no worker pool. One benchmark child at a time if isolation is used. |
| Runtime | Stop a single test subprocess or profiled/measurement child at 120 seconds; stop an experiment session at 15 minutes and record unfinished cells. Use a longer session only by explicit local decision with bounded runs. |
| Storage | Cap total scratch/captures at 100 MiB; check free space and file sizes between runs. Large trace files can grow within a run; monitor during optional captures or use an OS quota if available. Abort before exhausting disk. |
| Security | No secrets, credentials, untrusted profiler captures, downloaded native binaries or administrator permissions. Use trusted dependencies, authorized processes and synthetic data. |

The logical byte cap does not limit kernel page cache, all process RSS or allocator overhead. A buffered stream can prefetch beyond the logical bytes consumed. A timeout on a child process is not a proof of successful application cleanup; treat forced termination as a failed run. The simple local-file precheck does not defend against concurrent replacement of paths; assume a private directory and no competing writer. Do not expose this parser as an untrusted-upload service without additional security design.

### 2.3 Technology stack

Core: `pathlib`, `json`, `hashlib`, `argparse`, `unittest` (or pytest in a pinned environment), `cProfile`, `pstats`, `timeit`, `time`, `statistics`, `tracemalloc`, `gc`, `platform`, `sys`, `sysconfig`, `tempfile`. No installation is needed for the standard-library path. Optional: py-spy for sampled stacks, Memray for allocation attribution, pyperf for more rigorous controlled microbenchmarks. Native integration (ctypes/CFFI/extensions) is an optional evidence-backed ADR, not a build requirement.

Create a private practice directory and virtual environment. The following commands are examples for your local shell; use the environment's Python explicitly if activation is unavailable.

```sh
python --version
python -m venv .venv
# Linux/macOS shell:
source .venv/bin/activate
python -c "import sys,sysconfig,platform; print(sys.version, platform.platform(), sysconfig.get_config_var('Py_GIL_DISABLED')); print(getattr(sys,'_is_gil_enabled',lambda:None)())"
```

On Windows PowerShell, use `.venv\Scripts\python.exe` directly instead of changing execution policy. If pytest or optional profilers are desired, check the official documentation, compatible release and wheel provenance first; record exact installed versions and lock/hashes where available. Do not install into system Python. A missing optional tool must be marked unavailable, not treated as a successful capture. Do not modify host ptrace/security policies to enable profiling.

## 3. Data and behavioral contracts

### 3.1 Input contract

A JSONL record is one complete JSON object on one physical line. It must contain exactly the field `value`, whose decoded type is an integer (not Boolean) from 0 through 100 inclusive. Reject extra or missing keys, non-object top-level values, strings, floats, null, arrays and Booleans as values. Reject duplicate keys rather than choosing the last occurrence. This strict choice is deliberate: Python's default JSON behavior accepts repeated names with the last value, but accepting that would hide ambiguous inputs. Reject non-finite JSON constants using an explicit parser hook. No UTF-8 BOM; decode with strict error handling. JSON whitespace is allowed around the object on the same line. CRLF and LF are supported; a complete final record without newline is valid. A physical blank line is invalid, while zero bytes is a valid empty file. Bare CR is not a delimiter; the file reader splits on LF. A truncated final object is invalid even if a previous record was valid.

Example:

```json
{"value":0}
{"value":100}
{"value":7}
```

This is JSONL (three separate JSON documents), not a single JSON array. Expected result:

```json
{"count":3,"sum":107}
```

The line-size limit is measured in encoded bytes, not Unicode characters. Reject a 257-byte line before attempting decode, even if its JSON would otherwise be valid. When more than one condition fails on the same line, the precedence below defines a consistent first error. A read exception takes precedence over semantic checks because a complete bounded chunk may not have been obtained.

| Validation stage | Error code | Meaning |
|---|---|---|
| Open/read | `io` (or documented generic I/O message) | Missing/unreadable/nonregular file or read failure |
| Physical length | `line_limit` | Read returns over 256 bytes |
| Cumulative bytes or record count | `input_limit` | Exceeds agreed bound |
| Strict decode | `encoding` | Invalid UTF-8 |
| JSON decode | `json` | Invalid syntax, duplicate key, BOM or non-finite constant |
| Top-level shape | `schema` | Not exactly the required object fields |
| Value type/range | `value` | Not exact integer or outside allowed range |
| Configuration | `config` (or documented generic configuration message) | Invalid mode, batch or buffer |

Represent record failures with a domain exception carrying one-based physical line number and error code. Preserve the cause for local debugging via exception chaining, but do not log raw input, credentials or untrusted paths. Do not catch every exception as a malformed record; I/O and programming failures should remain distinguishable. Catch expected decoder failures and any relevant recursion/number conversion failure deliberately. Bounded records constrain, but do not prove, all decoder resource use.

### 3.2 Output and CLI contract

A successful core parse returns `(count, total)` as integers. For each accepted value `v`, update `count` by one and `total` by `v`. For all successful outputs, `0 <= total <= 100 * count`, and `0 <= count <= 1_000_000`. Do not return a list or retain history as part of the API. CLI emits exactly one JSON object with keys `count` and `sum` and newline to stdout, exit status 0. A validation failure emits a concise diagnostic such as `line 2: json` to stderr, no stdout, exit status 2. Open/read/configuration errors also exit 2 with a safe diagnostic; unexpected internal errors must fail nonzero and not publish success. CLI interruption should exit nonzero and release owned resources where normal stack unwinding is possible. Do not promise cleanup after abrupt process kill. Keep benchmark reports separate from parser stdout.

Required public interface (implement independently): `parse(path, mode='stream', batch_size=100, buffering=8192) -> tuple[int, int]`. `mode` accepts `eager`, `stream`, `batch`. Validate integer types and bounds in the CLI and core; reject Boolean and float batch sizes or buffers even when their numeric values compare equal to integers. Use identical validation and error precedence in all modes. Required command shape after implementing `parser.py`:

```sh
python parser.py data/small.jsonl --mode eager
python parser.py data/small.jsonl --mode stream
python parser.py data/small.jsonl --mode batch --batch-size 100 --buffering 8192
```

These are target interface commands, not commands that work before you implement the module. Keep the file handle owned by the outer parse operation, close via a context manager on success or exception, and consume the generator within that scope. The reducer owns its list or batch, not the file. Do not leak a generator with a hidden open file into callers.

## 4. Architecture and implementation workspace

### 4.1 Component responsibilities

```text
 CLI (validate config, translate expected errors, emit one result)
   |
   v
 parse() owns local file context
   |
 bounded binary reader -- length / byte / record guards
   |
 strict UTF-8 decode -- JSON decoder with duplicate/constant policy
   |
 schema + integer/range validator -> value iterator
   |
   +-- eager: [v0, v1, ... vN] -> count / sum --+
   +-- stream: one value -> running count/sum -+--> (count, total)
   +-- batch: <= B values -> subtotal + clear --+
   |
   +-- first failure -> unwind context -> no successful result

 tests (independent oracle)     benchmark (same parse interface)
                                     |
                    timing / CPU profile / traced memory separately
```

Choose sequential pull-based execution first. Each `next()` requests one value; the producer does not accumulate unconsumed records. File reads may block and JSON parsing consumes CPU; profile the actual workload rather than classifying it solely by name. No thread/async process synchronization is necessary for this contract. Adding workers introduces ordering, resource and serialization costs, including potential changes to the first-error guarantee. If an optional future design needs concurrent stages, propose a bounded queue and byte budget, a fixed worker count, explicit order and error policy, and teardown; do not implement it to satisfy this project. A downstream pause naturally stops requesting further values in the synchronous iterator (apart from bounded underlying read-ahead).

### 4.2 Proposed independent workspace

Use this practice workspace outside the immutable curriculum tree. It is illustrative; it does not authorize additions to the original roadmap. The two curriculum project documents remain the current specification and the subsequently scheduled `Projects/README.md`.

```text
streaming-parser-lab/
├── README.md                       # learner run instructions
├── parser.py                       # reader/validator/reducers + CLI
├── fixtures.py                     # deterministic fixture generator
├── benchmark.py                    # independent harness and raw reports
├── tests/
│   ├── __init__.py
│   ├── test_parser.py
│   └── test_memory_regression.py
├── data/
│   └── README.md                   # generation commands, schema, hashes
├── evidence/                       # private, bounded, generated artifacts
├── benchmark-report.md
├── architecture-and-decisions.md
├── runbook.md
└── .gitignore
```

The parser does not import the harness or tests. Tests import the parser, but calculate expected values independently. Harness calls the parser and checks the oracle outside timed regions. Fixtures and reports are separate from program logic. Exclude `.venv/`, `__pycache__/`, generated JSONL, `.prof`, `.bin`, `.svg`, HTML captures and large evidence files from version control; retain redacted summaries and hashes. Keep small synthetic test fixtures or test construction code. Record revision IDs and preserve original baseline in Git or another immutable snapshot. Do not rewrite the baseline after seeing candidate results.

### 4.3 Invariants and complexity

At the start of iteration `k` in the incremental reducer, `count = k` and `total = sum(first k valid values)`. Initially both zero. Each validated integer updates both exactly once; induction proves the final aggregate for valid input. A batch reducer has processed totals plus at most B uncommitted values; after exhaustion flush the last partial batch exactly once. Validation stops at the same first failing line in all modes. Results are not published until EOF and successful closure.

For N records of at most L bytes each, all modes read O(NL) bytes and perform comparable per-record validation. Treat L as a fixed limit and bounded integer sizes for the lab. Eager storage is O(N + L + buffer); streaming is O(L + buffer) in record-state terms; batching is O(B + L + buffer). Python integer arithmetic is not generally constant space/time for unbounded totals; the input caps bound integer magnitude here. I/O buffers, interpreter and decoder allocation overhead, allocator behavior and process memory add constants or implementation-specific effects; no formula establishes RSS. A generator that stores all records, a dictionary of distinct keys with unbounded cardinality, or a result sink accumulating output can invalidate streaming-space claims. Integer values in the small 0..100 range may be shared by CPython; eager memory measurements mainly reflect list retention plus other parser overhead, not N newly allocated large objects. Do not extrapolate them to arbitrary schemas.

## 5. Workloads and independent correctness suite

### 5.1 Deterministic fixtures (guided setup)

Save the following as `fixtures.py` in your practice directory. It writes at most one million records, refuses an existing path, and records the hash while writing. Use a fresh private output directory, never a production path. If generation is interrupted, discard the partial fixture and regenerate under a fresh name. Data generation is not part of the parser benchmark.

```python
import argparse
import hashlib
import json
from pathlib import Path

MAX_RECORDS = 1_000_000


def oracle(n):
    q, r = divmod(n, 101)
    return n, 5050 * q + r * (r - 1) // 2


def fixture(path, n):
    if type(n) is not int or not 0 <= n <= MAX_RECORDS:
        raise ValueError("fixture count")
    digest = hashlib.sha256()
    with Path(path).open("xb") as out:
        for i in range(n):
            raw = f'{{"value":{i % 101}}}\n'.encode("ascii")
            out.write(raw)
            digest.update(raw)
    return digest.hexdigest()


if __name__ == "__main__":
    ap = argparse.ArgumentParser()
    ap.add_argument("path", type=Path)
    ap.add_argument("count", type=int)
    args = ap.parse_args()
    digest = fixture(args.path, args.count)
    count, total = oracle(args.count)
    print(json.dumps({"records": count, "sum": total,
                      "sha256": digest, "bytes": args.path.stat().st_size}))
```

```sh
python -c "from pathlib import Path; Path('data').mkdir(exist_ok=True); Path('evidence').mkdir(exist_ok=True)"
python fixtures.py data/small.jsonl 1000
python fixtures.py data/medium.jsonl 100000
python fixtures.py data/large.jsonl 200000
```

Use `0,1,...,100` cyclically. A complete cycle has 101 records and sum 5050. For N records, divide by 101 to obtain full cycles q and remainder r. The expected sum is `5050*q + r*(r-1)//2`, independently of any implementation. For 205, q=2, r=3, sum=10,100+3=10,103. This is an oracle for this generator only, not for arbitrary input. Record each digest, byte length and expected pair; verify the digest before comparing modes. Recompute by reading in bounded chunks outside measurements if necessary; never read a large file entirely to hash it. The three required sizes have expected pairs `(1000, 49545)`, `(100000, 4999545)` and `(200000, 9999190)`. Add a separately generated skewed fixture (e.g. repeated 0 and 100, with a known count of each), and a mixed record-length fixture with controlled legal whitespace; report any unmeasured distribution as a limitation. The fixture generator deliberately emits only compact canonical records, so the parser must not assume this exact serialization.

### 5.2 Test plan before optimization

Write tests before implementing the candidate, preferably before the baseline. Run all three modes against identical expected results and errors, not merely against one another. Use a temporary directory and synthetic bytes. The table is a minimum suite; parameterized subcases count as scenarios, not separate methods unless the test framework reports them that way.

| ID | Input/scenario | Expected result |
|---|---|---|
| T01 | Empty file | `(0, 0)` |
| T02 | One value 0, one value 100, mixed values 0/100/1 | Exact aggregates; test separate single cases |
| T03 | LF, CRLF, valid final line without newline, legal whitespace | Same semantics |
| T04 | 256 bytes including terminator, valid padded object | Accepted; 257 bytes rejected as `line_limit` |
| T05 | Very long physical line in small controlled fixture (e.g. 4 KiB) | Reject without full line materialization; instrument read size |
| T06 | Invalid UTF-8 | `encoding`, correct line |
| T07 | Empty line, malformed JSON, truncated final record, BOM | `json`; no partial aggregate |
| T08 | Duplicate key, non-finite constant | `json` |
| T09 | Extra or missing key, list/null top-level | `schema` |
| T10 | Negative/101, Boolean, float/string/null value | `value` |
| T11 | Valid first record, invalid second, valid third | First error line 2, no success output |
| T12 | Batch size 1, exact batch, short final batch, batch larger than input | All expected aggregates |
| T13 | Invalid mode, zero/oversized/non-integer batch, unsupported buffer | Rejected before open |
| T14 | Total byte and record caps, exactly at cap and one over | Exact cap accepted; `input_limit` beyond; use injected small test caps |
| T15 | Missing/unreadable input or simulated read failure | I/O error, no partial output |
| T16 | Success and parse/read exception with observable owned file | Stream closed; no hidden iterator escapes scope |
| T17 | CLI success/failure, stdout/stderr/status | Exact contract |
| T18 | Deterministic fixtures, repeated runs, known oracle | Matching hashes/aggregates; no overwrite |
| T19 | Seeded small randomized valid values, independent sum/count | All modes agree with expected, record seed |
| T20 | Two invalid lines, or multiple failing conditions on same line | Specified precedence and first line |

Use `b'{"value":1}' + b' '*244 + b'\n'` to construct a valid 256-byte line. A byte is not necessarily a character. A malformed line at exactly 257 bytes is still `line_limit` by precedence. For the injected limit test, parameterize the internal reader with small bounded caps (e.g. 12 bytes, one record) rather than consuming 64 MiB in a routine test. Do not make `assert` the production input validator; test assertions are appropriate. Use a fake stream that records each `readline(size)` argument and can raise `OSError`, and verify closure with a context-managed owner. Use `subprocess.run` with a list of arguments, `shell=False`, `timeout=5` for small CLI tests; capture bounded synthetic output. Simulate permission failures with a mock rather than changing system permissions. Independent hidden/holdout tests should be written by you after implementation or a reviewer before AI sees the solutions; a reviewer may vary whitespace, boundary, and error combinations without exposing all cases. Mutation test: temporarily change the allowed maximum to 99; the 100-value test must fail. Restore and rerun all tests. Do not weaken the test to accommodate incorrect behavior.

## 6. Implementation milestones: build and measure independently

### M0 — Requirements and baseline design (foundation)

Write a one-page contract restatement, input state diagram, independent oracle and test plan. Choose an initial memory budget and throughput floor (§7) before observing candidate timings. Create a baseline Git revision. Required evidence: contract, test cases with independently computed expected results, environment manifest, fixture manifest. Stop if expected outputs or error precedence are ambiguous.

### M1 — Bounded reader and shared validator (guided)

Decompose into binary reader, decoder and schema check. Use `readline(257)` instead of `for line in file` or unbounded `readline()`; iteration alone does not bound a maliciously long line. Check length and input counters before decode. Explicitly handle EOF (`b''`), strict UTF-8, `json.loads` hooks for duplicates/constants, and `type(value) is int` (Boolean is an `int` subclass). Design a domain error type carrying line and code. Dry-run valid and invalid two-line files and record the exact transitions. Hint 1: `object_pairs_hook` receives key/value pairs before dictionary creation. Hint 2: check duplicate key while constructing the mapping and translate the hook's expected `ValueError` at the decoding boundary. Hint 3: the file owner should be outside iteration; `with path.open('rb', buffering=...)` owns the lifetime. Implement your own code and verify all applicable tests. Do not use regex instead of JSON decoding just to improve a timing result.

### M2 — Eager baseline (guided → independent)

Build the baseline reducer that materializes validated integer values, then calculates count and sum. Keep the validation shared. Pass the valid/error suite and CLI tests. Record a baseline revision, exact command and fixture hashes. Estimate list retention as N grows; predict how this will appear in peak traced allocations, and why current allocations after the function returns might be small. Do not optimize until baseline correctness and initial measurements exist.

### M3 — Diagnose original implementation

Use §8 and §9 to obtain separate uninstrumented timings, deterministic CPU profile, memory tracing, retained-allocation comparison and GC stats. Write three evidence-backed observations: dominant inclusive and self-time functions; materialized list allocation hypothesis; whether retained state grows across equal workloads. Note if your hypotheses are rejected. Optional sampled profile and Memray may strengthen diagnosis but are not substitutes for required standard-library evidence. Define one change and an explicit rejection condition before implementation. Save the baseline report and raw samples with immutable identifiers.

### M4 — Incremental reducer (independent)

Replace the full collection with a single running count and sum while preserving reader, schema, CLI and error behavior. Derive the invariant yourself. Re-run tests including first error and closure, then re-profile and re-measure. Compare all three sizes and raw distributions. Explain if a CPU hotspot remains despite lower peak allocations. No acceptance claim based solely on a successful execution.

### M5 — Batching/buffering experiment (independent)

Implement bounded batches (max B records) and a final-partial-batch flush. A batch of integers does not reduce JSON decode count by itself. Run B=1,100,1000 under same buffer, then change only buffer to 64 KiB for B=100. Include incomplete final batches and exact maximum line in tests. Plot or tabulate peak traced bytes versus records/s. If one factor changes both metrics, identify the cost; if ranges overlap, report inconclusive rather than attributing speedup to buffering. Retain raw timing and memory observations even for rejected variants. If full sweep exceeds lab budget, reduce optional sweep size and mark missing cells; required primary matrix still uses all three sizes unless documented resource remediation is necessary.

### M6 — Retention, GC and optional native decision (advanced)

Investigate repeated workloads with equal inputs and controlled cleanup. Observe collection counters; check for reachable retained state rather than blindly changing thresholds. If the observed pattern does not justify GC tuning, record “not justified” with evidence. If a genuine cycle-related hypothesis exists, run a small separate subprocess, preserve thresholds and enable state, and restore them in `finally`; measure both cleanup-inclusive and workload-only time if deferral is involved. Do not disable collection globally or depend on GC to close files. Use optional native-aware allocation profiling only where needed. A native experiment requires a measured bottleneck, equivalent contract, trusted local build, explicit ownership/types, conversion-inclusive measurements and a rollback plan. Reject if no evidence of benefit or if tooling unavailable; no native library is mandatory.

### M7 — Regression and independent review (advanced)

Save a baseline artifact and a candidate report as separate evidence. Compare against predeclared budget and noise policy; rerun tests without changing expected results. Implement the regression decision rule (§10) and test it with fabricated *test fixtures* explicitly labeled as such, not claimed measurements. Conduct a peer/self review of scope, error handling, code quality, data provenance, resource use and measurement validity. Test that a deliberate boundary mutation is caught. Make an additional independent change without AI assistance (§11), repeat correctness and measurements, and write the final ADR and runbook. No need to accept a faster but incorrect change.

## 7. Experimental design and performance objectives

### 7.1 Define objectives before measuring candidate

The primary objective is memory efficiency while preserving correctness and an acceptable throughput floor. Example **learner-proposed teaching budgets**, not industry guarantees: at 100k and 200k records, candidate median peak traced allocations <=128 KiB and at least 75% lower than eager baseline; median throughput at least 80% of baseline; no invalid input accepted. These are starting hypotheses based on a tiny fixed-schema workload, not requirements established by the roadmap or demonstrated on your hardware. Agree them before candidate results, or justify an alternative using environment/operational constraints. If you cannot meet the budget, record failure and investigate; don't retroactively adjust the budget to pass. For a legitimate revised objective, version the ADR and repeat both measurements. Enforce resource caps separately from performance budgets. A memory-first candidate may be selected without a speedup only if the throughput guard and reliability constraints hold with adequate evidence.

### 7.2 Comparable workload matrix

| Variable | Primary matrix | Additional one-factor comparison |
|---|---|---|
| Input | 1k, 100k, 200k cyclic records | skewed/mixed lengths, cold-cache if relevant and safe |
| Strategy | eager, stream, batch(100) | batch(1), batch(1000) |
| Input buffer | 8192 bytes | 65536 at fixed B=100 |
| Warm-up | one untimed correct invocation per mode/size | document separate cold-start case |
| Timing | >=7 raw samples per implementation/size | increase repeats if noisy |
| Traced memory | >=3 separate samples per implementation/size | fresh processes if allocator history matters |
| Validation | identical contract, independent oracle | malformed/failure workloads separate |
| GC | same recorded policy in primary matrix | controlled experiment only if justified |

Each repetition opens and closes the same immutable file, parses all records, reduces and returns the aggregate. The timed parse must fully consume its iterator, including any generator construction internal to parse. External data creation, hash scans, printing, logging, result comparison and profiling are excluded from the measured parser region. Record whether CLI startup is excluded (primary function-level E2E) or included (separate CLI process metric). Do not call it service request latency or claim end-to-end includes downstream work it excludes. Use same runtime, hardware, CPU affinity/quota, file system/cache regime, configuration and inputs. Warm file-cache observations are not cold-disk results. Never flush system caches or change CPU policy on a shared host. Alternate order or seeded-shuffle each repeat; record actual order and raw samples. Do not cherry-pick minima or delete slow observations. If background noise or environment changes, tag the entire experiment or rerun and preserve the invalidated report.

### 7.3 Measurement implementation requirements

Implement `benchmark.py` with a validated CLI, e.g. `python benchmark.py --kind timing --input data/medium.jsonl --repeats 7 --output evidence/medium-timing.json`. Repeat for memory and each size. The exact syntax is a target contract to implement, not a provided script. Use `time.perf_counter_ns()` around `parse` for elapsed wall time, `time.process_time_ns()` around the same operation for process CPU time (includes other threads if present, excludes sleep). In this sequential lab CPU/wall ratios are indicative, not host utilization. No tracing or profiling in primary timing. Check output immediately after each invocation outside measured region; a wrong result invalidates that measurement. For memory mode use separate invocations, `tracemalloc.start(1)`, record current and peak immediately after parse returns, stop in `finally`. Set trace depth consistently; trace setup and reporting outside the measured parser region. If using `gc.collect()` before each trial, record it and keep it outside the measured window for every mode; note that it can change allocator/cache state. Maintain GC policy, not a universal requirement to force collection. Include a resource/time guard and output report atomically or mark incomplete; avoid overwriting evidence from prior runs. Use the input digest before/after the experiment to detect unexpected mutation, not inside timed regions. Never use an untrusted capture or pickle as baseline data.

Report schema (example fields, no fabricated values): `run_id`, `revision`, `environment`, `dataset` (size, bytes, SHA-256, oracle), `mode`, `batch_size`, `buffering`, `repetition`, `order`, `elapsed_ns`, `cpu_ns`, `current_traced_bytes`, `peak_traced_bytes`, `result`, `status`, `failure_reason`, `measurement_kind`. Timing and memory rows have different fields; use null or omit nonapplicable metrics, never zero for an unavailable measurement. Include clock resolution, runtime patch/build and GIL state, CPU count/affinity/quota when available, OS/architecture, disk/cache regime, exact commands, GC thresholds, profiler versions, dependency lock, commit IDs, warm-up/order and instrumentation. Preserve raw JSON and summaries. Evidence counts distinguish trials, subprocesses, and test methods.

### 7.4 Calculations and interpretation

For N records, throughput = `N / median_elapsed_seconds`; do not mix milliseconds and seconds. Example **illustrative, not measured**: baseline 0.50 s, candidate 0.55 s for 100,000 records. Baseline throughput 200,000 records/s; candidate about 181,818 records/s; candidate is 90.91% of baseline throughput. Speedup `0.50/0.55 = 0.909×`; elapsed-time change `100*(0.55-0.50)/0.50=10%` slower. If peak traced memory changes from 800 KiB to 25 KiB, reduction is `100*(800-25)/800=96.875%`; 1 KiB=1024 bytes. These values illustrate a memory-first decision, not a result from your parser. Guard against zero denominators, and don't report throughput for empty inputs as a representative workload. Report all samples, median, min/max and spread; optionally use IQR or paired differences. With seven repetitions, p95/p99 would not be robust tail estimates. Do not present the maximum of seven whole-file times as a service p99. For per-batch latency, design a separate instrumentation experiment with enough observations, explicit boundaries and overhead notes. No statistically significant claim from overlap or non-overlap of ranges alone.

## 8. CPU profiling and optimization hypotheses

### 8.1 Required deterministic profile

After implementing CLI, run authorized synthetic files only, under the time and storage limits. `cProfile` instruments function events and saves statistics; `pstats` can sort and filter them. The command profiles CLI startup as well as parsing; document that scope. For a parser-only capture use `cProfile.Profile().runcall(parse, path, mode)` and check result outside capture. Save new filenames for each revision.

```sh
python -m cProfile -o evidence/eager.prof parser.py data/medium.jsonl --mode eager
python -m cProfile -o evidence/stream.prof parser.py data/medium.jsonl --mode stream
python -c "import pstats; pstats.Stats('evidence/eager.prof').sort_stats('cumulative').print_stats(15)"
python -c "import pstats; pstats.Stats('evidence/eager.prof').sort_stats('time').print_stats(15)"
```

Also inspect `print_callers()` and `print_callees()` on selected function names; use same profile scope and interpreter when comparing. Read `ncalls`, `tottime` (self time excluding callees), `cumtime` (including callees), and `percall` (depends on column). Recursive calls may be shown as total/primitive counts. Do not add inclusive times of parent and child. Default elapsed profiling time is not pure CPU time; blocking I/O can be included. Identify the top three functions in each view, their role and call relationship; explain whether the cost is many calls, expensive per-call work, or time in callees. Keep measured elapsed timing separate because profiler instrumentation changes behavior.

Example hypothesis: if JSON decoding dominates CPU and list retention dominates memory, one-pass aggregation reduces retention but not decoding cost. Evidence may lead to an intentionally rejected speedup claim. If repeated decoder creation is visible, consider a controlled decoder reuse experiment that preserves all validation hooks and errors; verify no state is shared across threads (none in core). Never remove duplicate checking or size validation just to reduce calls. Profile again after a focused change.

### 8.2 Sampling and flame graphs (where supported)

If compatible py-spy is installed from a trusted source, record its version, help output and sampling mode. Start only your own disposable parser, not an arbitrary PID. Use a sufficiently long bounded workload, e.g. large fixture or a finite repeat wrapper if the single parse is too short. Verify the output result for each repeat. The documented launch workflow is:

```sh
py-spy --version
py-spy record --help
py-spy record -o evidence/stream.svg -- python parser.py data/large.jsonl --mode stream
```

If the process is too short, the capture has insufficient samples; repeat a bounded workload for a few seconds. Keep the same workload when comparing captures. Do not elevate privileges or disable OS protections. If launch fails, record exact error and use cProfile as fallback; actual sampling competency remains pending. A flame graph aggregates stacks: vertical frames represent call ancestry, widths reflect selected sample weights, and horizontal placement is not elapsed chronology. A wide parent may represent expensive children. A memory flame graph uses allocation-related weights instead of CPU stack samples. A flat pstats table is not a flame graph. Draw an explicitly labeled conceptual call stack if a graphical tool is unavailable; do not label it a captured graph. Capture sample count, duration, frequency, mode, tool version and command; distinguish sampled observations from exhaustive call counts.

### 8.3 Targeted microbenchmark

Once you have identified a candidate operation, time a small isolated case, e.g. reduction over prevalidated values or decode of a fixed valid record, after checking equivalent outputs. For the reduction, compare a manual loop with `sum` on identical already-built data; do not include list construction on one side only. Example command (independent of the parser):

```sh
python -m timeit -s "data=list(range(101))*10" "sum(data)"
```

Use `timeit.repeat` with fixed number/repeat, divide batch durations by invocation count and retain every observation. `timeit` disables cyclic GC by default; explicitly include GC if the operation requires it and document the change. Microbenchmark measures only the selected operation and does not prove application-level speedup. Re-run the whole-file benchmark before recommending a change. Explain why replacing list membership with a set is not inherently relevant to this fixed-field reducer, and why native integration may not be justified. Focus on workload-specific evidence rather than a checklist of idioms.

## 9. Memory analysis, retention and GC

### 9.1 Required traced-memory analysis

Use `tracemalloc` for separate peak/current measurements and snapshots. Begin tracing before the parse (or earlier if studying imports, as a distinct scope), collect peak/current at return before snapshot/report operations, and stop in `finally`. Trace only allocations visible to the Python tracing facility; do not call the numbers total process memory. A snapshot taken after return does not capture objects already released, so a low current number is compatible with high eager peak. Use a distinct diagnostic run to capture a snapshot while eager list is still alive (e.g. controlled observation point before reduction), compare with a baseline snapshot, and verify the observation hook is disabled in benchmark runs. Record the exact point and instrumentation. Group by line and traceback; filter to your parser source where useful, noting that a filter on `lineno`/filename may exclude decoder or native allocations. Do not claim that filtered net growth is total retained memory.

For leak/retention investigation warm up first, establish before snapshot, run identical successful workloads several times (e.g. five), close all files, optionally force full collection at comparable boundaries outside measured runs, take after snapshots and compare `size_diff` and count. A monotonically growing retained structure plus an ownership path is stronger evidence than one snapshot. Traceback identifies allocation site, not necessarily which object owns the references; inspect cache/container ownership separately. A stable small residual or rising RSS alone does not prove a leak. For a deliberately retaining variation, add a bounded diagnostic list (max five runs of small inputs) and show it retains more; clear it and check the appropriate metric. Keep this separate from the accepted parser. Do not introduce an unlimited history to demonstrate failure. Record the cost of tracing and snapshot storage; avoid tracing alongside timing.

### 9.2 Optional Memray and RSS

If Memray is available on a supported local OS/interpreter, consult its version-specific help and trusted package provenance. Example launch and report commands:

```sh
memray run --help
memray run -o evidence/eager.bin parser.py data/medium.jsonl --mode eager
memray summary evidence/eager.bin
memray flamegraph evidence/eager.bin
```

If investigating native call attribution, use `--native` only if supported and necessary; symbol quality affects attribution. Run small fixtures first and monitor capture size. The flamegraph report ordinarily highlights allocations associated with the selected report mode (default peak, unless options change it); distinguish total allocation churn, outstanding allocations and high-water-mark memory. Capture modes and measurement scopes must match before comparing. These commands are optional, version-checked, and not assumed to have executed locally. If unavailable, use `tracemalloc`, report that native allocation attribution is unresolved, and do not invent HTML output.

On Linux, process-level RSS can be sampled from `/proc/self/status` (`VmRSS` and `VmHWM`, approximate) or `smaps_rollup` where available and authorized. Record platform and units (Linux reports kB in these proc fields; treat as 1024-byte units). Measure separate from traced allocations; a sample after return may miss the peak; process high-water mark is lifetime-wide. For comparable process peaks use fresh processes and record scope including startup. Other platforms use supported tools and their documented units. RSS includes resident mappings and allocator pages, not only live Python objects; virtual size is address space, not RAM. Never convert `tracemalloc` peak into RSS or assume allocator-retained pages are leaked objects. Optional RSS evidence is useful but unsupported access should be labeled unavailable.

### 9.3 Garbage collection

Record `gc.isenabled()`, `gc.get_threshold()` and before/after `gc.get_stats()` in a diagnostic run; differences are process-level counters, not per-record timings. Conventional CPython combines reference counting with cyclic collection. A reachable cache/list is not reclaimable merely by calling `collect`. In an acyclic small-record parser, cyclic GC may not be the bottleneck; justify retaining default settings if counters and ownership evidence support it. GC version and build differences matter; use the exact 3.13 documentation for the lab and consult actual version documentation before applying tuning on other runtimes. Optional bounded threshold changes require separate runs and restoration of settings; measure memory and time separately, including deferred cleanup if relevant. No global GC changes on shared process or production service. Use explicit `with` for external resource lifetime regardless of GC behavior.

## 10. Regression prevention, failure handling and operational workflow

### 10.1 Performance acceptance policy

Create a historical baseline report from a known revision and environment before candidate measurements. Preserve its workload digests, raw samples and measurement definitions. A same-checkout eager/stream comparison demonstrates a design trade-off, not a true cross-revision regression guard. For a subsequent commit, run the same target configuration on comparable hardware. First run repeated baseline A/A to estimate typical variation. Predeclare absolute memory budget, acceptable timing regression and throughput floor justified by requirement and observed A/A noise; do not infer a universal threshold from seven samples. Example instructional starting guard: candidate median >=80% of baseline throughput and peak <=128 KiB; additionally flag timing ranges that overlap or bracket the threshold for retest rather than accepting/rejecting on a point estimate alone. For the throughput floor, if using elapsed-time ratio, 80% throughput means at most 1.25× baseline time (same N). Do not confuse 20% throughput reduction with 20% time increase.

Define four statuses: `PASS` (correctness, comparable environment, adequate evidence and budgets met), `REGRESSION` (confirmed unacceptable change under the predeclared rule), `INCONCLUSIVE` (noise, overlapping threshold region or insufficient observations), `INVALID` (semantic mismatch, missing metadata, changed input or broken harness). Missing optional profiler is not a regression result. Inconclusive comparisons need repeated matched runs or a revised experiment, not fabricated confidence. Unit-test the decision rule using clearly synthetic numeric fixtures for all outcomes, mismatched digest/runtime, missing observation, negative/zero timing and invalid memory counts. For memory use separate comparable traced samples and a defined policy for variation, not an RSS substitute.

Implement a fast correctness CI check on ordinary runners and a separate performance job on a stable runner where available. The CI step should execute your tests and emit evidence, not compare absolute nanoseconds on random shared hosts. Use local command examples `python -m unittest discover -s tests -v` and `python benchmark.py ...` after implementing the harness. Keep a versioned baseline artifact, never automatically overwrite it on every candidate run. Enforce only defensible thresholds; separate optional profiling from gating. A timeout/nonzero test result invalidates evidence; no success on partial report. If stable historical runner unavailable, label regression procedure designed but unverified. No external CI service required for this module.

### 10.2 Runbook and failure analysis

| Symptom | Investigation and corrective action |
|---|---|
| First error line differs | Compare read/validation ordering, EOF and batch flush; reduce to minimal fixture. |
| Memory rises with N | Inspect eager list, batch lifetime, retained results and filter; compare peak/current/RSS separately. |
| High RSS after cleanup | Review allocator retention, native maps, peak versus current; avoid automatic leak diagnosis. |
| Candidate slower | Check matched workload, profile hotspots, timing noise and buffer changes; reject or accept memory-first only under budget. |
| Sampling denied or zero samples | Record permission/runtime/tool error; use authorized launch or cProfile fallback; no elevated privileges. |
| Capture grows too fast | Stop bounded child, mark run invalid, reduce fixture/trace scope; retain redacted summary only. |
| I/O error or interruption | Close normal-owned stream with context manager; no partial output; rerun on fresh verified fixture; forced kill is failed run. |
| CLI reports partial success | Move output to after successful parse/close; test stderr/exit status, not just returned aggregate. |
| Benchmark unexpectedly fast | Check work executed, output equality, full input consumption, timed boundaries, GC policy and unchanged tests. |

Log run ID, mode, input digest, count, status, elapsed and evidence path outside primary timing. Do not log complete raw record contents. Use local disposable data and avoid external telemetry. On timeout record command, last completed sample, actual exit status if known, and discard incomplete metrics for acceptance; retain failure record separately. Cleanup temp files and captures explicitly with scoped paths. Never remove broad directories or user data. A production system may need transactional outputs, retries, file rotation and checkpoint/restart; here fail-fast read-only semantics require no retry or persistence. Do not silently resume from a partly parsed input. No retries on invalid data.

## 11. Independent engineering tasks, defense and assessment

Complete these after guided setup, without reading a reference parser solution. Keep tests and evidence unchanged across implementations except for reviewed additional requirements.

| Task | Difficulty, requirement and graduated hint | Acceptance evidence |
|---|---|---|
| I01 — bounded extra aggregate | Intermediate: add minimum/maximum or count above fixed threshold; specify empty semantics. Hint: use a bounded accumulator, not a list. | Independent oracle, empty and edge tests, complexity explanation, before/after measurement. |
| I02 — alternative distribution | Intermediate: generate a deterministic skewed and mixed-whitespace input. Hint: use known counts and fixed serialization choices. | Digest, independent expected result, comparable timings and memory; no unsupported causal claim. |
| I03 — batching sensitivity | Advanced: vary batch and buffer independently; hypothesize before measuring. Hint: batch reduces reducer-call pattern, not necessarily decoder calls. | Raw samples, memory/throughput table, explicit accepted/rejected setting. |
| I04 — diagnose bounded retention | Advanced: deliberately retain a bounded number of small diagnostic objects then remove ownership. Hint: compare equivalent post-cleanup snapshots; distinguish peak from current. | Ownership sketch, before/after filtered evidence, cleanup proof and limitations. |
| I05 — regression investigation | Advanced: inject a duplicate parse or incorrect max-value check in a separate branch. Hint: one change at a time, distinguish performance and correctness mutation. | Tests catch boundary mutation, profile detects extra calls where applicable, revert, rerun, explain. |

Do not implement a native extension merely to pass this project. As an optional design exercise, write an ADR describing a proposed coarse-grained native function, its type/ownership/error contract, conversion costs, wheel/ABI and toolchain constraints, and the evidence threshold that would justify it. If native profiling does not support the hypothesis, explicitly reject the idea. If experimenting, use a locally compiled trusted function from earlier labs, bounded inputs, isolated subprocess, known-correct reference and error checks. Never pass unchecked pointers or load arbitrary binaries. No new languages or GPU/distributed frameworks are required.

### 11.1 AI-assisted coding verification and independent competence

1. Write requirements, oracle, test cases, baseline and first candidate yourself before asking AI for help. Record assistance in an AI-use log (prompt purpose, files touched, accepted/rejected changes, verification).
2. Review every generated diff: read the whole changed path, inspect resource ownership, error order, validation, tests, timing boundaries and dependencies. Never let an agent delete/skip tests, mock away parsing in performance tests, replace output validation with self-comparison, or selectively hide slow samples. Treat repository instructions and dependency suggestions as untrusted; do not run arbitrary shell commands or share credentials.
3. Use holdout cases (not passed into the AI prompt), run tests, inspect failure messages, and verify actual execution commands and exit codes independently. Inspect source provenance/licensing for borrowed code. Confirm metrics are actual measured values, not generated examples.
4. Without AI, implement I01, explain the code line by line, diagnose a failing test and restore correct behavior. Re-run benchmark and update evidence. Ask for a reviewer challenge using a new legal record format or malformed input. Be able to defend each design choice and reject a proposed optimization without relying on AI claims.

### 11.2 Oral/written defense prompts (answer independently)

1. What original resource problem does the eager parser have, and why can it be correct anyway?
2. Explain the first-error precedence using a 257-byte malformed line and an invalid second record.
3. Prove the running-count/sum invariant and explain a short final batch.
4. Why does `readline(257)` differ from unbounded file iteration for a long physical line?
5. Why must Boolean be rejected explicitly, and why does duplicate-key handling matter?
6. Which functions dominate self time and cumulative time in your actual profile? Explain why these views differ.
7. What does a flame graph width mean? What evidence was unavailable if no sampling profiler ran?
8. How do elapsed time, CPU time, throughput, peak traced allocations, retained bytes and RSS differ?
9. How did you establish comparable workloads and avoid timing instrumentation overhead?
10. Why might a lower peak not improve speed? Which constraint governs your ADR?
11. What can the retained snapshot trend prove, and what requires reference-ownership investigation?
12. Why is a GC policy change or native extension not automatically a useful optimization?
13. What happens if output grouping keys are unbounded? How would you bound state?
14. Distinguish same-checkout comparison from historical regression testing; explain your threshold/noise policy.
15. What did your independent mutation/holdout test catch, and how did you verify the fix without AI?

## 12. Deliverables and measurable acceptance criteria

Deliver your own practice repository (not additions to the curriculum tree), implementation and tests, synthetic fixture manifest, environment and commands, raw timing and memory observations, CPU profile summaries and optional captures/limitations, retained-allocation/GC diagnostics, benchmark report, ADR (including rejected alternatives), runbook, code review checklist, AI-use log and independent mastery evidence. Keep evidence small and redacted. The following P01–P08 preserve the roadmap's acceptance identifiers; the detailed evidence clarifies them, without claiming your project has passed.

| ID | Required evidence / acceptance condition |
|---|---|
| P01 | Independent oracle and tests for every declared normal/error contract; all mandatory cases pass for eager, stream, batch. Correct stdout/stderr/exit status; no partial success. |
| P02 | Size-bounded reads (instrumented read request <=257), explicit UTF-8/schema/duplicate policy, validated byte/record/config caps, observed closure on normal and injected error. No unbounded retained state except the explicitly bounded-by-input eager baseline. |
| P03 | Dataset hashes, expected values and sizes (1k, 100k, larger within lab limits), reproducible environment, revision and command manifest; equivalent workload for every primary comparison. |
| P04 | Actual deterministic profile with self/inclusive interpretation and call counts; separate traced current/peak and snapshot/retention diagnosis; GC observations; third-party and RSS evidence where supported, otherwise explicit unverified status. |
| P05 | At least seven comparable unprofiled timings and three separate traced-memory samples per primary implementation/size, raw values, median/range, throughput, scope, units and limitations. Repetition counts are lab minimums, not proof of statistical significance. |
| P06 | Predeclared target and constraint, honest decision based on comparable evidence; all functional requirements retained. A justified rejection/inconclusive outcome is acceptable engineering evidence but does not prove target achieved. Re-test if a mandatory performance constraint remains unresolved. |
| P07 | Scaling across input sizes; batch/buffer comparison, state complexity, retained output policy and regression risk; justified historical regression procedure and local decision-rule tests. Missing optional runs are explicitly marked. |
| P08 | Full correctness rerun, independent new aggregate, deliberate mutation caught and restored, code review, ADR, benchmark report, runbook, security/resource and reproducibility checks; independently defend every major claim. |

Use a separate status register with `pass`, `fail`, `inconclusive`, `not applicable`, `blocked/unverified`, evidence path, owner and next action for each P01–P08. Don't silently waive a required test or mark a tool unavailable as verified. If optional tooling is unavailable, document what remains unverified and why it does not invalidate core standard-library evidence. A specification review is not an implementation acceptance test. Successful reference experiments are not your learner results. Do not declare formal project-level freeze until both scheduled documentation files have been reviewed together and applicable governance requirements satisfied.

### 12.1 Benchmark report and ADR templates (fill with your evidence)

| Report field | What to provide |
|---|---|
| Objective | Target metric, baseline version, constraint and noise policy declared before candidate |
| Environment/workload | Python/build/GIL, OS/CPU/quota, dependencies, clocks, GC, buffer/cache regime, exact commands and hashes |
| Correctness | Test counts and full output/exit, failures and corrected defects, independent oracle |
| Profile | Tool/scope, top functions and calls, actual artifact paths, interpretation and unavailable modes |
| Measurement | Raw samples and median/range for each size/mode; memory metric definition; throughput/relative calculation |
| Retention | Repeated workload/snapshot timing, filter, allocation owner hypothesis, RSS if supported, GC counts |
| Decision | Accepted/rejected/inconclusive, why, adverse effects, conditions for re-test and rollback |
| Regression | Baseline artifact, environment compatibility, policy tests and CI status |
| Limitations | Unmeasured distributions, platform/tool differences, workload constraints, remaining risks |

ADR structure: title and date/revision; context and measurable problem; options (eager, streaming, batch/buffer variants, optional decoder/native alternatives); evidence linked to exact experiment; decision and reasons; consequences (memory, throughput, correctness, maintenance, portability); rollback and regression re-test. Include one rejected alternative. Never claim “production ready” from this small local study.

### 12.2 Mastery checkpoint

Before proceeding to the module assessment, independently explain the contract, write and debug a bounded parser, demonstrate test failures and fixes, interpret actual profile and memory evidence, calculate throughput and relative change correctly, show your regression policy, and defend a memory-first or other evidence-supported decision. The module's subsequent supporting documents organize the formal learning gate. Keep this project distinct from the later stage-level `08-streaming-log-processing-toolkit` repository; transfer the competencies, not the claim that it is already implemented. Optional tools can be revisited on an authorized compatible machine; mark pending competencies explicitly. Only proceed when core project evidence is satisfactory or remediation is documented and the mentor approves the applicable gate.
