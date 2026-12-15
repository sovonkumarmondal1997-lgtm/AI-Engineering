# Project 01 — Bytecode and Runtime Profiling Lab

| Curriculum identity | Value |
|---|---|
| Discipline | `02-Python Programming & DSA/` |
| Stage | `01-Programming & Computational Thinking/` |
| Category | `C07-Advanced Python Language and Runtime Engineering/` |
| Module | `27-CPython-Internals-and-Runtime-Behaviour/` |
| Location | `Projects/01-bytecode-and-runtime-profiling-lab.md` |
| Execution sequence | Category 40/44; module 13/17 |
| Project level | Integrated advanced Python/runtime investigation |
| Reference environment | Conventional CPython 3.13; example observations from 3.13.5, Linux x86-64 |
| Proposed effort | 12–18 hours including independent implementation, experiments, tests, documentation and defense |
| Required services | None; local disposable processes only |

## 1. Project overview and problem statement

A model-serving application has a small Python preprocessing stage that aggregates synthetic batch metadata. An engineer sees a slow startup, a failure in a worker and unexpectedly high memory use. A colleague suggests changing interpreter builds because a disassembly contains a specialized instruction. Before changing anything, the team needs evidence: what actually executes, what retains memory, which operations are observed by instrumentation, whether results are correct, and what conclusions transfer to another interpreter.

Your assignment is to build a reproducible **local runtime investigation lab**. Investigate a pure arithmetic specimen and several deliberately small companion specimens, using independent correctness oracles, source and bytecode analysis, call-stack and import observations, profiling, allocation measurement and explicit compatibility reporting. You are not building a model-serving system or optimizing a real service. Use no real model, data, network service or production process. The investigation is the product; a negative performance result is acceptable.

The project must answer these questions with evidence:

- What changes between source, AST, code object, baseline bytecode and warmed bytecode? What remains the same at the language-contract level?
- What happens during invocation, generator suspension, exception propagation and module initialization? Which state is retained and which should be released?
- What do allocation observations, GIL/build probes and optional-feature probes actually establish? What do they not establish?
- Can a second engineer repeat the same experiments without guessing the environment, changing security settings or receiving sensitive diagnostics?
- Does the observation layer change execution cost or program correctness? What is the measured cost of the chosen instrumentation?

**Success is reproducibility and sound reasoning, not achieving a predetermined speedup.** The eight mandatory acceptance criteria in §17 are the project contract. This specification is not a completed project or an answer key. The small guided fragment and reference observations demonstrate technique; independently implement the remaining components and tests.

## 2. Learning objectives and prerequisites

At completion, independently trace compilation, read disassembly in context, distinguish interpreter frames from object representations, reason about import identity, diagnose a controlled error, observe specialization, investigate allocation lifetimes, choose instrumentation safely, measure overhead, classify claims by authority and defend a runtime choice. You must be able to change a workload and predict its result without AI assistance.

Before starting, check the following knowledge and evidence rather than assuming that reading a file means mastery.

| Required prior knowledge | Read or revisit | Readiness check |
|---|---|---|
| Version compatibility, feature detection and migration | Module 24 compatibility matrix; lesson 27.12 | Distinguish version, build and live state; explain unsupported vs not run |
| AST and introspection | Module 26; 27.01–02 | Parse a fixed expression, name AST nodes, inspect code without executing untrusted text |
| Object lifetime and synchronization | Modules 13 and 19 | Explain references, cycles, lock-protected invariants and GIL limits |
| Native boundaries and profiling | Module 21 | Distinguish native code, Python-level calls and uninstrumented timings |
| OS processes, memory and command line | Earlier computer systems/Linux stages | Identify an owned child process and distinguish RSS from allocation size |
| Testing, privacy and debugging | Modules 09, 17 and 18 | Produce positive/negative tests and a sanitized diagnostic; use a disposable debugger |

Module 27 lesson map (all links relative to this specification):

| Investigation | Owning lesson |
|---|---|
| Source to code | [27.01](../SC01-Compilation-Bytecode-and-Interpreter-Execution/01-source-to-bytecode-pipeline.md) |
| Disassembly | [27.02](../SC01-Compilation-Bytecode-and-Interpreter-Execution/02-reading-bytecode-with-dis.md) |
| Execution state | [27.03](../SC01-Compilation-Bytecode-and-Interpreter-Execution/03-frames-call-stack-and-the-evaluation-loop.md) |
| Specialization and JIT | [27.07](../SC01-Compilation-Bytecode-and-Interpreter-Execution/07-specializing-interpreter-and-jit.md) |
| Import machinery | [27.04](../SC02-Import-System-and-Runtime-Introspection/04-import-system-finders-loaders-and-sys-modules.md) |
| Environment inspection | [27.08](../SC02-Import-System-and-Runtime-Introspection/08-sys-os-and-runtime-introspection.md) |
| Allocator and object reuse | [27.05](../SC03-Memory-Allocation-GIL-and-Subinterpreters/05-memory-allocator-and-small-object-optimizations.md) |
| GIL and subinterpreters | [27.06](../SC03-Memory-Allocation-GIL-and-Subinterpreters/06-gil-internals-and-subinterpreters.md) |
| Post-mortem and attach | [27.09](../SC04-Runtime-Debugging-Monitoring-and-Tracing/09-post-mortem-and-remote-attach-debugging.md) |
| Monitoring and hooks | [27.10](../SC04-Runtime-Debugging-Monitoring-and-Tracing/10-sys-monitoring-and-tracing-hooks.md) |
| Language vs implementation | [27.11](../SC05-Implementation-Guarantees-and-Version-Specific-Builds/11-cpython-vs-language-guarantees-and-other-implementations.md) |
| Build/version compatibility | [27.12](../SC05-Implementation-Guarantees-and-Version-Specific-Builds/12-version-specific-runtime-features-and-optional-builds.md) |

If a prerequisite is not understood, remediate it before the dependent phase. If a capability is absent, do not silently substitute another mechanism and claim it passed. The baseline core requires an actual CPython runtime, including an available monitoring implementation for M27-A5. If a mandatory check cannot be completed, record it as blocked; optional variants are separately scoped.

## 3. Scope, requirements and environment

### 3.1 Functional requirements

Implement a fixed collection of experiments. Each must have an explicit hypothesis, input, result oracle (or observation contract), evidence artifact, cleanup rule and claim classification.

| ID | Requirement | Minimum output |
|---|---|---|
| F01 | Fingerprint the interpreter and report capability availability | Environment JSON, version, build, nonsecret OS/arch, dependency metadata, execution flags |
| F02 | Inspect trusted source, AST, code objects and baseline disassembly | AST dump, code metadata, actual cold listing, source-to-instruction mapping |
| F03 | Observe warmed instructions after 10,000 consistent calls | Actual warmed listing, type/correctness comparisons, optional JIT status |
| F04 | Investigate invocation, frame chain, generator and exception | Sanitized function/line metadata, traceback, cleanup observation |
| F05 | Observe import discovery, module spec and cache | Trusted fixture, resolved synthetic origin, initialization count, identity test |
| F06 | Investigate object size, identity, allocation/reuse and memory | Shallow size, traced current/peak, post-release measurement, RSS or reason unavailable |
| F07 | Investigate GIL, thread state and isolation capabilities | Build/live-state distinctions, synchronization invariant, optional interpreter matrix |
| F08 | Compare tracing, monitoring and deterministic profiling | Event counts, hook lifecycle tests, actual call-count profile |
| F09 | Perform local post-mortem; evaluate optional attachment | Sanitized session, cleanup and permission checklist; skip unsupported attach |
| F10 | Run repeated controlled performance trials | Raw samples, units, order, oracle results, overhead, limitations |
| F11 | Verify tagged implementation evidence and compare environments | Source register, compatibility matrix, raw reproducibility evidence |

Non-functional requirements: maintainable separation of workload and observer; bounded execution; no external calls; deterministic functional outcomes; actual raw data with a revision identifier; no logging arbitrary values; no untrusted source execution or imports; no mutation of shared interpreter state beyond owned, restored hooks. All ordinary exceptions should be reported with stable synthetic error categories. Unexpected errors must produce a failed experiment, not a fabricated observation or fallback success. Do not swallow `KeyboardInterrupt` or `SystemExit` to make a test appear successful.

### 3.2 Tools and compatibility

Use CPython 3.13 (the teaching baseline) and a trusted standard library installation. A second installed CPython version/build or PyPy may be compared if authorized and available. Use `ast`, `compile`, `types`, `dis`, `inspect`, `sys`, `sysconfig`, `platform`, `os`, `importlib`, `importlib.metadata`, `gc`, `weakref`, `tracemalloc`, `traceback`, `pdb`, `cProfile`, `pstats`, `time`, `statistics`, `json`, `pathlib`, `contextlib`, `threading`, and `subprocess` as appropriate. `pytest` is the proposed test runner; `unittest` is a standard-library alternative if a vetted pytest installation is unavailable. Record its actual version or standard-library selection. No required third-party profiler, numerical framework, package registry, C compiler or interpreter build.

A normal laptop/desktop with one CPU, enough available memory to run a small interpreter and a writable temporary directory suffices for the core. Linux, Windows or macOS may be used; platform-specific RSS and attachment procedures require separate verification. Do not infer available CPUs from host specifications alone. On restricted hosts, report missing capabilities; never elevate privileges or disable process protections to meet a gate. No GPU or cloud spend is required. If an optional binary is not already available, do not install/build it just to fill a matrix row without a separate approved plan.

### 3.3 Proposed resource policy

These are lab limits, not CPython limits or production service defaults.

| Resource | Proposed default / hard bound |
|---|---|
| Aggregation count | 1,000 / 10,000 |
| Warm-up calls to fresh `add` | Exactly 10,000 consistent integer pairs for the primary comparison |
| Allocation population | 2,000 small one-element lists / 10,000 |
| Event record | Counter aggregates; if retaining samples, at most 100 event records per run; report truncation |
| Timing | 20 warm-up aggregate invocations and nine measured trials per mode; rotate mode order |
| Processes and threads | One owned child for a bounded experiment; at most two worker threads for the synchronization test |
| Timeout | 30 seconds per noninteractive child; interactive debugger ≤ 120 seconds, supervised separately |
| Evidence storage | Target ≤ 2 MiB of text/JSON per run; stop or explicitly mark truncation; never silently delete evidence |

Use validated bounds before allocating or looping. A bounded number of arbitrary Python objects is not by itself a memory bound: use the fixed synthetic data types and sizes. Keep optional process experiments sequential and avoid unbounded queues, loops, retries or recursive calls. Measure wall time on a quiet host when possible; report noise and thermal/load conditions qualitatively without collecting identifying machine details.

## 4. Architecture and engineering decisions

```text
trusted specimen source + fixed fixture + numeric configuration
                       |
                       v
              validation + experiment dispatch
                       |
          +------------+-------------+
          |                          |
     pure workload             observation adapters
          |                     compile/dis/frame/import
          |                     memory/trace/monitor/profile
          |                          |
          +------------+-------------+
                       v
          independent oracle + lifecycle checks
                       |
                       v
          bounded sanitized evidence + run manifest
                       |
                       v
           classification, analysis, ADR and defense
```

The workload is never aware of the instrumentation. The observer should not import arbitrary module names from input, evaluate arbitrary source, mutate the workload for a benchmark or use global side effects as its API. Tests exercise workload semantics independently from observers, then exercise the observer's lifecycle and reporting contracts. Each stateful experiment uses a fresh process or a dedicated exclusive context. Instrumented profiling, allocation tracing, debugger sessions and timing runs are separated to avoid stacked observer effects.

Suggested implementation tree (create in a **learner-owned scratch repository**, not inside the curriculum tree):

```text
runtime-lab/
├── specimen.py                  # pure add, aggregate, generator, controlled failure
├── fixture.py                   # fixed local import specimen
├── observe.py                   # CLI, validation, capability probes, experiment adapters
├── tests/
│   ├── test_specimen.py
│   ├── test_observation.py
│   └── test_lifecycle.py
├── evidence/
│   ├── run-a/                   # first fresh process run
│   └── run-b/                   # independent fresh process run
├── observations.md              # raw-output locations, annotations and claim classifications
├── source-register.md           # release-specific source and API evidence
└── README.md                    # exact setup, commands, scope, limits, rerun instructions
```

The tests and output directories are proposed implementation artifacts, not additional scheduled curriculum files. Split `observe.py` only if cohesion or review warrants it. Use explicit functions and a fixed choice dispatch table, not metaclasses, dynamic plugins, an interpreter implementation, a database or a web service.

| Component | Responsibility | Dependency boundary |
|---|---|---|
| `specimen.py` | Stable domain behavior and trusted examples | Standard library only; no observer dependencies |
| `fixture.py` | Synthetic import counter | No network, file side effects or arbitrary import paths |
| `observe.py` | CLI selection, probes, bounded output, cleanup | Calls specimen; no reverse dependency |
| `tests/` | Independent expected values and failure cases | May call workload/observer; not used to calculate production output |
| Evidence and docs | Immutable per-run results, limitations, commands | No execution of evidence data |

Record architectural decisions in an ADR section of `observations.md`: (1) observation separation, (2) feature detection with explicit fallback, (3) fresh-process isolation, (4) evidence storage and privacy. For each include context, options considered, chosen option, downside, evidence and reversal condition. E.g., a fresh process improves state isolation but adds startup overhead; exclude startup from warm execution timings, or label it explicitly if measured. Using a local monitoring event reduces scope compared with global tracing but requires a supported runtime and owned tool ID. Reusing a global profiler may interfere with existing tools; prefer refusal over replacing an unknown owner.

## 5. Behavioral contracts and input/output design

### 5.1 Core specimens

Implement the following functions with explicit behavior. Function names form the project interface; you may choose equivalent internal organization if the test and evidence mapping remains clear.

| Function | Contract |
|---|---|
| `add(a, b)` | Ordinary Python `a + b` semantics; integer and float addition, string concatenation; incompatible operands raise `TypeError`. No logging or global mutation. |
| `aggregate(n)` | Accept exact `int` (not `bool` or subclasses) with `0 <= n <= 10000`. Sum `add(i, 1)` for `i` in `range(n)`. Invalid n raises `ValueError` before work. Do not use the formula as the implementation; it is the independent oracle. |
| `generate(n)` | For valid bounded n yield values `1..n` one at a time; validate when generator starts (document timing). No eager full list. |
| `ratio(total, count)` | In the controlled specimen, divide fixed numeric inputs. Zero denominator raises `ZeroDivisionError`. |
| `failure()` | Call ratio with synthetic `12, 0`, translate to `ValueError` with explicit cause; fixed message, no user data. |
| `fixture.py` | Increment a module-level initialization counter on module execution. Normal repeated import within one fresh process must keep object identity and count one. |

Do not pass user-supplied objects to `add`; its general signature is for ordinary Python semantics, not a public untrusted service interface. Only fixed scalar specimens are used by CLI. Expected examples (not measured timings): `aggregate(0)=0`, `aggregate(1)=1`, `aggregate(2)=3`, `aggregate(1000)=500500`, `aggregate(10000)=50005000`; `add('a','b')='ab'`, `add(1.5,2.5)=4.0`; `add(1,'a')` raises `TypeError`. `list(generate(3))` equals `[1,2,3]`.

The independent oracle follows the arithmetic progression: pair first/last terms to obtain `n(n+1)/2`; integer multiplication and floor division give an exact answer for the allowed nonnegative integers. For `n=1000`, `1000*1001//2 = 500500`. This is not a timing assertion. A mutation changing the addend to two changes `aggregate(1)` to two, so even a boundary test can detect it. Do not use `sum(add(...))` as the only test oracle when both implementation and test share the same incorrect function.

Complexity: `aggregate` performs n calls, O(n) iterations and O(1) auxiliary Python references (ignoring integer bit complexity). The generator holds O(1) state at this level, while materializing it uses O(n) references. Keeping all allocation specimens alive requires O(n) live objects and references. Fixed event counters need O(k) space for k event categories; retaining an unbounded event stream would be O(e) in observed events, hence the cap. A benchmark of r repeats at n inputs performs O(rn) work per mode. These asymptotic descriptions are not empirical allocator byte counts.

### 5.2 CLI and run manifest

Expose a minimal interface: `python -B observe.py --run-id run-a --experiment all --count 1000`. Fixed choices: `all`, `compile`, `frames`, `imports`, `memory`, `concurrency`, `instrumentation`, `profile`, `timing`, `debug-local`. The interactive option is never included in `all`; nor is remote attach. Optional runtime comparison uses a separate executable selected locally by the learner, not arbitrary executable paths taken from a record. Reject unknown choices, malformed counts, noncanonical run IDs and existing output folders. Validate run IDs as a small whitelist pattern like `run-[a-z0-9]{1,16}`; ensure the resolved output directory stays within the owned evidence root, reject symlinks and use a new directory. No arbitrary import, source, PID or output path arguments. Do not expose absolute paths in the shareable report.

Exit codes: 0 when selected core experiments complete their own contracts (optional `not_run` rows allowed); 2 invalid invocation; 1 core failure or blocked required capability. A partial failure must be retained in the manifest even if other independent experiments run successfully. An optional capability's absence is not a successful execution of that capability.

Each experiment record contains `id`, `status` (`passed`, `failed`, `blocked`, `not_run`), `runtime_id`, `input_summary`, `expected`, `observed`, `evidence_files`, `claim_class`, `limitations`. `observed` is null when not run. Do not substitute a zero measurement for unknown. `passed` refers only to the stated contract, not to every implication of the technology. `expected` may be a schema, e.g. two equal module identities; never fabricate a timestamp or measurement. Include the exact command (use a neutral executable alias for shared copy, keep exact path privately if needed), workload revision/digest, test-run status, sample units and setup options. Use JSON with finite numbers and UTF-8. Distinguish null from false; a missing probe is not proof a feature is disabled.

Example schema illustration (not a run result):

```json
{
  "schema_version": 1,
  "run_id": "run-a",
  "runtime_id": "baseline",
  "experiment": {
    "id": "optional-jit",
    "status": "not_run",
    "expected": "probe availability before interpreting state",
    "observed": null,
    "evidence_files": [],
    "claim_class": "optional-build",
    "limitations": ["example schema only"]
  }
}
```

Required artifact inventory per successful baseline run: `environment.json`, `manifest.json`, `ast.txt`, `code-metadata.json`, `cold-dis.txt`, `warm-dis.txt`, `frames.json`, `traceback.txt`, `import.json`, `memory.json`, `concurrency.json`, `events.json`, `profile.txt`, `timings.json`, and test logs (one or more appropriately named files). `debug-local.txt` may be added after the separate supervised session. Use actual output, not these example values. Keep raw evidence private until reviewed; share sanitized copies with redaction markers and preserve the raw originals in your owned local directory. A hash can identify exact specimen source and nonsecret evidence files but is not proof of correctness or safe content.

## 6. Environment setup and trust boundary

1. In a new scratch folder you control, create the implementation tree. Use the selected trusted interpreter (`python` below means that interpreter; on Windows choose the appropriate executable). Check its version and implementation before executing tests. Do not rely on an unrelated `pip` command. No network or external dependency is required if using unittest. If using an approved local pytest installation, record `python -m pytest --version`; avoid unreviewed auto-loaded plugins. A virtual environment is recommended, not mandatory; do not change the host Python installation.
2. Work from the trusted scratch root. A normal script run imports siblings from its script directory; isolated mode `-I` may exclude it. Do not turn off security protections or blindly append arbitrary directories to `sys.path` to fix imports. A vetted installed package is another approach, but unnecessary for this small lab. `-S` skips site initialization; it does not mean an alternative compiled build. Record site startup mode and dependency availability.
3. Choose run IDs and ensure output is absent. Do not run over evidence from a previous experiment. Save actual commands, local revision/digest, time units and test result. `-B` suppresses writing bytecode caches, not compilation or reading existing caches. Use fresh fixture directories or a new child when a truly cold import is needed.
4. Run the selected tests from the trusted project root. Proposed commands, once the learner has implemented the specified CLI and tests:

```bash
python --version
python -m pytest --version
python -B -m pytest -q
python -B observe.py --run-id run-a --experiment all --count 1000
python -B observe.py --run-id run-b --experiment all --count 1000
```

If pytest is unavailable, implement standard unittest-compatible tests, including discovery in `tests/`, and use `python -B -m unittest discover -s tests -v`. No-site execution may remove third-party packages; use unittest in that configuration rather than claiming pytest passed if it cannot import. The same baseline correctness tests must pass before comparing timing data from another version or build. Document any failure as a compatibility finding.

5. Do not put API tokens, customer records, usernames, hostnames, full paths, arbitrary environment variables, raw locals, whole process listings or system secrets in shareable evidence. Restrict OS/architecture metadata to necessary facts. Never import an untrusted module just to inspect it. Debugging may execute code and expose memory; only the explicitly owned synthetic child is authorized. A debugger and a subinterpreter are not security sandboxes. Do not run any attachment against another process, real service, or externally listening debugger. Follow §12 for the optional boundary.

## 7. Phase A — environment and source-to-bytecode investigation

### 7.1 Establish fingerprint and hypotheses

Before running the workload, capture `sys.implementation.name`, `sys.version_info` (including release level), `platform.python_version()`, OS family, architecture, `sys.flags` selected fields, `sysconfig.get_config_var` for `Py_DEBUG`, `Py_GIL_DISABLED`, `WITH_PYMALLOC`, dependency versions, and available CPU count where documented. Distinguish missing from zero. Probe `sys.monitoring`, `_is_gil_enabled`, `_jit` only if present, and public subinterpreter/attachment support from the relevant version/build. Inspect executable and prefixes locally if necessary; record presence or approved redacted alias rather than raw values. Version alone does not guarantee a build or live feature. `sys._jit` is not the 3.13 JIT probe; missing API leaves JIT availability unknown unless independent build evidence establishes it.

Construct a hypothesis table before observing: stable arithmetic oracle; same module object after repeated import; warmed instructions may differ; memory traced peak may exceed current; target call count equals n; instrumentation changes cost. For each list what would disprove the claim. A no-change warmed listing is not a failed arithmetic test. It is a runtime result to investigate.

### 7.2 Guided starting fragment: inspect a fixed source string

Run this small, complete demonstration in a new interpreter. It is a starting point, not the implementation of your runner. Source text is a literal authored by you; `exec` is permitted here only for that fixed trusted function definition in an isolated experiment. Do not replace it with text from CLI, file uploads, model output or network requests.

```python
import ast
import dis
import types

source = "def add(a, b):\n    return a + b\n"
tree = ast.parse(source, mode="exec")
module_code = compile(tree, "<trusted-specimen>", "exec")
assert isinstance(module_code, types.CodeType)
function_code = next(c for c in module_code.co_consts
                     if isinstance(c, types.CodeType) and c.co_name == "add")
print(ast.dump(tree, indent=2))
print(function_code.co_name, function_code.co_varnames)
print(function_code.co_consts)
dis.dis(function_code)
namespace = {}
exec(module_code, namespace)
assert namespace["add"](2, 3) == 5
assert namespace["add"]("a", "b") == "ab"
try:
    compile("def broken(:", "<invalid-fixture>", "exec")
except SyntaxError:
    print("syntax error before execution")
else:
    raise AssertionError("invalid source unexpectedly compiled")
unknown = compile("missing_name + 1", "<unresolved-fixture>", "eval")
print("unresolved name appears in code:", "missing_name" in unknown.co_names)
# Intentionally do not execute the unresolved expression.
```

Draw the sequence in your own words: source bytes/text → tokenizer and parser → AST → scope and compiler processing → code object with bytecode and metadata → frame evaluation → Python effects. Explain why a valid unresolved name can compile although resolution would fail at runtime. Identify `FunctionDef`, argument nodes, `Return` and `BinOp` in the AST. Code object metadata is not a namespace; `co_varnames`, `co_names`, `co_consts`, `co_flags`, `co_stacksize` and source positions each have a different purpose. A module code object can contain nested function code objects. The function is an object with code and globals; a call supplies execution state.

Implement the actual capture in `observe.py`, using the fixed specimen and appropriate stream capture. Save actual `ast.dump`, selected code metadata and listing. Use `dis.get_instructions` for structured inspection, not a regex on human-formatted offsets. Inspect the binary operator, local loads and return; code instruction names and offsets depend on the exact release. Describe the conceptual evaluation stack rather than reading native stack memory. Compare the fixed invalid source and compiled unresolved expression without evaluating it. Independently explain which failure would arise before execution and which only when executing a name lookup.

### 7.3 Cold vs warm specialization

In a fresh process create a new function/code object from the fixed source. Do not use a specimen already warmed by correctness tests. Capture cold `dis.dis(fn, adaptive=True, show_caches=True)` on CPython with support for those options. Then execute exactly 10,000 consistent integer calls `fn(i, 1)` and verify each returned `i+1` (assertions in a normal, not optimized, test process). Capture the warm listing before testing alternate types. Check `fn(1,2)`, strings, floats and the incompatible pair; record results and whether the listing later changes. Do not assume a guard failure always immediately de-specializes a site. Do not equate `adaptive=True` with JIT native-code execution.

Reference observation from a conventional CPython 3.13.5 Linux x86-64 experiment on this source (actual raw excerpts, not your expected exact listing):

```text
Cold:
  1           RESUME                   0

  2           LOAD_FAST_LOAD_FAST      1 (a, b)
              BINARY_OP                0 (+)
              CACHE                    0 (counter: 17)
              RETURN_VALUE
Warm:
  1           RESUME_CHECK             0

  2           LOAD_FAST_LOAD_FAST      1 (a, b)
              BINARY_OP_ADD_INT        0 (+)
              CACHE                    0 (counter: 832)
              RETURN_VALUE
```

The observed integer-specific operation is consistent with specialization after repeated like-typed operands; it does not establish a speedup. Cache counters are implementation evidence, not stable meanings to hardcode. A specialized opcode is still interpreter-level execution, not necessarily machine-code compilation. If no difference is observed, check version, build, warmed code identity and instrumentation state; report the unchanged output and avoid manufacturing an expected name. Measure performance separately in §13.

## 8. Phase B — frames, exceptions and generators

Implement the fixed failure chain and generator. Predict the traceback order before executing. In an ordinary nested function call inspect `inspect.currentframe()` where supported, walk a bounded number of `f_back` links and collect only the code names and line numbers for known fixture code identities. Use `finally` to delete frame references; do not store frames in an evidence list. `f_back` is a logical frame link, not proof of native C stack depth. Frame materialization and internal interpreter layout can differ. A generator has suspended execution state, so yielding is not final return. Capture `inspect.getgeneratorstate` before first `next`, after one yield and after exhaustion/close; verify the generated values separately. Release generator references and close unfinished generators in `finally`.

Invoke `failure()` and catch the translated `ValueError` in the controlled experiment. Verify original `ZeroDivisionError` as `__cause__`. Capture function names and line numbers from `traceback.extract_tb` for both exceptions; no raw locals or arbitrary message strings. Predict the inner traceback `failure → ratio` and verify it in your own file. A traceback points to frame state associated with the failure, and retaining it can prolong object lifetime. After extracting bounded metadata, clear finished frames with `traceback.clear_frames` where appropriate, release references to the cause, traceback and exception (do not try to clear an executing frame). The caught exception name is cleared on handler exit; other references you retained are your responsibility. Test cleanup using a synthetic weak-referenceable marker in a completed helper, not a process-memory assumption. Compare before/after observations and record if actual collection timing differs.

Local post-mortem in §12 must use the same trusted failure and a separate disposable interactive process. Keep the structured traceback inspection runnable without a debugger, so automated tests never block on an interactive prompt. Do not store the complete exception object in a global list. Explain the distinction between traceback, active call stack, generator frame and error cause in `observations.md`.

## 9. Phase C — import-system investigation

Write a fixed local fixture with a module-level initialization counter (one initialization on first import). The fixture contains no arbitrary input, network, file writes or dynamic imports. In a fresh process rooted in the trusted scratch folder, use `importlib.util.find_spec` on that known module name and inspect the spec loader, name and synthetic relative origin. `find_spec` on a dotted name may import the parent; do not generalize this safe local inspection to arbitrary names. Verify the resolved origin matches the expected file before loading, and do not use path manipulation as a production import strategy.

Predict the order: check module cache, find spec, create module, insert into cache before execution, initialize, bind name. Import twice with `importlib.import_module`; assert both references are the same module and match `sys.modules` for the trusted name. Assert one initialization. A name in the caller namespace is not the cache itself. Inspect selected `__spec__` fields; the loader type is a documented observation, not proof of safety. If a controlled fixture raises during initialization, the failing entry is removed; side-effect imports may remain. Test a distinct intentionally failing local fixture in another disposable process if implementing this extension. Do not routinely delete cache entries or reload modules to simulate cold performance. Reload can leave stale external references. The fresh-process boundary is the preferred reset.

Record module identity comparison as Boolean, not raw `id` addresses; record only relative fixture origin or a safe alias. Evidence should allow the reviewer to confirm the intended fixture was imported, not a shadowed stdlib or unreviewed package. An origin check is useful diagnosis, not a security sandbox.

## 10. Phase D — allocation, object lifetime and memory

Define one fixed population of 2,000 small lists containing integers. Do not allocate until a machine fails. Observe identity by keeping both objects alive at once: two independent lists are distinct, two aliases to the same list are identical, and equality can hold between distinct lists. Compare equal integers built from trusted literal strings, including `42` and `1000000`; record actual `is` results as implementation observations only. Compare two dynamically formed equal strings and explicitly interned strings if supported. If an address or `id` is reused after deallocation, it does not establish identity of objects with disjoint lifetimes. Do not use object identity as an application cache key for numeric values. A specific object-reuse pattern or small integer range is not a language guarantee.

Memory experiment procedure:

1. In a fresh process check that tracing is not already active. If active, refuse rather than stop someone else's tracer. Take a baseline snapshot or baseline traced byte count after preparing the fixed configuration. Record the precise start boundary.
2. Start `tracemalloc` in an owned context. Allocate the 2,000 lists. Record `sys.getsizeof` on the outer list (shallow measurement), `get_traced_memory` current and peak, and a snapshot difference for known source lines. Avoid raw absolute source paths in the shared summary. Separate snapshot collection from timing.
3. Release the population and any extra references, optionally collect cycles, then record current traced bytes. Stop the owned tracer in `finally` on success and exception. Do not assert that post-release bytes must be zero or the exact same across hosts. Test `peak >= current >= 0`, correct population count and explicit lifetime/cleanup conditions instead.
4. Compare a streaming variant that holds only one element at a time with an intentionally retained list of the same fixed values. Verify the same checksum in both cases. Explain allocation churn vs simultaneous live objects. Calculate peak difference and percent only from matching measured units and comparable boundaries.
5. Where supported, obtain a process RSS reading from the owned process, e.g. Linux `/proc/self/status` `VmRSS` (reported in kB, conventionally KiB units), without dumping the entire file. Record unit and sampling time. A high-water reading from `resource.getrusage` is not current RSS; its units vary by platform. If no verified current-RSS method is available, record not run. Never inspect another process's memory. RSS includes native allocations, mapped pages and interpreter state, not just Python-traced blocks.
6. Interpret release of objects vs allocator pool/arena reservation vs pages returned to the OS. A list's shallow size excludes recursively referenced objects. Tracemalloc is not total process memory. One experiment cannot establish allocator geometry, all reuse mechanisms, or a memory leak. Link relevant tagged allocator code or documentation separately.

Reference observation for one synthetic population, from the same CPython 3.13.5 conventional build as §7: outer list shallow size 16,184 bytes; traced current while held 196,964 bytes; traced peak 197,036 bytes; after deletion and collection 92 traced bytes. This was a standalone pilot with tracing started immediately before creation, no RSS/snapshot comparison included. These four measurements are not an expected answer or cross-platform test threshold. You must collect your own measurements and include a snapshot comparison and current RSS reading or reason unavailable.

Suggested negative test: force an exception after allocation, verify the owned tracer is stopped and no object population is retained by an observer. Use a weak-referenceable custom marker for the ownership test; built-in lists do not support weak references directly. Do not depend on exact finalizer timing outside the measured CPython configuration. Restore any garbage-collection settings you deliberately change; avoid changing settings unless necessary for a controlled observation.

## 11. Phase E — GIL, interpreter state and optional runtime capabilities

Use the environment record from Phase A. Interpret the build flag `Py_GIL_DISABLED` independently of the live GIL probe where available. Conventional CPython normally requires the relevant GIL for Python execution; blocking I/O and some native operations can release it. Threads still need application-level synchronization. An optional free-threaded build can run with the GIL enabled, including when an incompatible extension is imported. Treat missing or private APIs as unknown/implementation-specific, not portable promises.

Required controlled synchronization exercise: two threads each increment a counter once. For the deliberately unsafe variant, have each thread read the original value, wait on a two-party barrier with timeout, then write its local increment. The expected lost update is one under this controlled schedule. For the corrected variant, protect the complete read-modify-write with one lock; do not wait at a two-party barrier while holding that lock. Join both workers with bounded supervision; report any exception or timeout and terminate the owned child if needed. Verify final count two, not merely successful worker completion. Do not use sleeps to assert that a race will happen by chance. Run in an owned disposable process, and restore any state. This experiment demonstrates a compound-operation invariant, not that every single operation races or that free threading caused the defect.

Read the relevant lessons and prepare the following compatibility matrix. Record exact executable version/build and status for every row. The descriptions are a starting capability map, not evidence of execution.

| Capability | Baseline CPython 3.13 | Additional verification if available |
|---|---|---|
| Ordinary GIL-enabled threads | Required: inspect state and verify invariant | Compare same invariant under another build |
| Free-threaded CPython (PEP 703) | Optional experimental build | Same correctness suite; inspect live GIL before and after trusted dependency imports |
| Per-interpreter GIL (PEP 684) | C API from 3.12; no portable 3.13 Python-level creation API required | Explain configuration, state boundaries and extension requirements |
| Public subinterpreter APIs (PEP 734) | Not a baseline requirement; public interfaces introduced in 3.14 | Use 27.06's supported public API on actual 3.14+; fixed callable, small messages, close resources |
| Experimental JIT | Optional in 3.13; public observation interface unavailable in 3.13 | On supported later build inspect availability and enabled state; activation evidence separately; do not probe in the timed loop |
| Alternative implementation (e.g. PyPy) | Not required | Run portable workload/tests unchanged; compare only supported observations |
| Debug build, allocator alternatives | Optional | Compare exact build flags and workload outputs; startup allocator options are not proof of separate builds |
| Remote debugging (PEP 768) | PID attachment through `pdb` introduced in 3.14 | Follow authorized local-only boundary in §12; otherwise not run |

For optional subinterpreter investigation, record module-local state and process identity comparison using a fixed trusted task and a supported communication API. Use explicit cleanup and a supervisor timeout. The same PID does not establish that interpreters share module namespaces. Some data needs copying or serialization and some supported objects can share underlying resources; don't assume arbitrary object sharing. Test only trusted synthetic tasks; pickle-based transport is not an untrusted-message interface. Do not use private 3.13 interpreter modules as a portability substitute. A subinterpreter shares a process and is not a secure sandbox. Per-interpreter GIL and a GIL-disabled build are different architectures. Separate processes offer different isolation and startup/IPC costs; threads are lighter but share state. Choose an architecture based on correctness, library support, isolation and measured workload—not a one-line GIL slogan.

## 12. Phase F — debugging and instrumentation lifecycle

### 12.1 Local post-mortem and optional authorized attachment

Follow the local post-mortem workflow from [27.09](../SC04-Runtime-Debugging-Monitoring-and-Tracing/09-post-mortem-and-remote-attach-debugging.md). In a separate interactive process invoke the fixed `failure()` and enter `pdb.post_mortem` with its traceback (on the baseline release, exception objects are also accepted). Inspect `where`, navigate `up`/`down`, inspect the known synthetic count at the ratio frame, and quit; no arbitrary local dumps or arbitrary evaluation. Record a sanitized session showing the failure site and explanation. Capture and release references in the enclosing handler even on debugger quit. A test must verify the program failure independently of the debugger. Interactive debugging should never be part of a timed or automated run.

Cross-process or remote attachment is optional, not required to pass a baseline unavailable capability. Only consider a separately supervised, explicitly authorized disposable local child containing synthetic values. Use the supported official version/build tooling and the local-only procedure from lesson 27.09; check help and documented detach semantics for that exact interpreter. Python 3.14 introduced the PID option in `pdb`; ordinary 3.13 does not support it. Require proof of owned child identity, compatible debugger and target, permission and OS support, bounded lifetime, no external listening channel and a cleanup plan before any attachment. Record PID only in a private transient session if needed; no arbitrary PID selection in the project CLI. Attachment can execute code or expose memory and can pause the target. A target blocked in native code may not reach a suitable execution point immediately. If authorization, capability or platform restrictions prevent the operation, record `not_run`, do not bypass restrictions, and end the owned child. Verify actual detach and normal process completion if performed; otherwise report no attachment or detach evidence. Never attach to a real service, unrelated process or network-exposed debugger.

### 12.2 Traditional tracing

Implement a context manager around `sys.settrace`. Before installing, capture current trace state in the current thread. If occupied by another tool, refuse and preserve it; run in a fresh process. The global callback selects only the target's exact `__code__` object. It returns a local callback for selected frames, and `None` for unrelated frames. Record call/line/return/exception names and counts, not argument payloads, locals, repr, frames or tracebacks. A trace callback receiving a frame can itself retain memory; store only immutable scalar metadata. For `add`, ordinary call and return counts should equal the number of invocations. Exception events are not a count of unique domain failures across all frames. Generator suspension/resumption can affect call/return interpretation, so use an ordinary function for the primary comparison and a separate generator event record if needed. Restore the previous hook in `finally`, including after injected errors. Test no events are added by a subsequent call after exit. `settrace` is thread-specific; this lab's primary measurement is single-threaded. Do not pretend it captures every process or native instruction.

The previous monitoring lesson observed an unresolved legacy opcode-callback issue on the instructional runtime. Do not make that probe a requirement of this lab; do not infer it is fixed. Use the supported call/line/return subset and direct monitoring events. If investigating opcode delivery independently, report the actual count and status, and do not treat `sys.monitoring.INSTRUCTION` as the same mechanism.

### 12.3 Local monitoring

Implement a separate context manager for `sys.monitoring` (PEP 669; baseline 3.13). Check capability, then select a free permitted non-reserved tool ID (e.g. 3 or 4) in an exclusive fresh-process lab. Do not steal an ID, clear unknown callbacks, or register over another tool's state. Refuse if no allowed free ID exists. A free ID in a shared process is not proof that old callbacks were correctly cleaned by another owner; use a fresh process rather than coexisting with unknown tools. Register `PY_START` for the target code with a callback `(code, instruction_offset)` and an integer counter. No need for broad process-wide masks or arbitrary payloads. Select only the target's local event mask. Observe a fixed number of ordinary calls. If extending to return or exception events, verify each event's distinct signature and meaning against the release documentation; never assume callbacks all receive frames or the same arguments.

Lifecycle pseudocode (not complete solution):

```text
validate capability + exclusive ownership; reserve ID
try:
    register callback for PY_START
    enable target-local event mask
    run workload; check domain result
finally:
    clear target-local event mask
    clear any owned global mask
    unregister owned callback(s)
    release owned tool ID
verify no further callback delivery; verify clean reacquisition
```

Handle partial setup failures: once ownership is acquired, use a `finally` cleanup path; track acquired resources and try all applicable cleanup steps even if one raises. Report cleanup errors, don't overwrite evidence or release unknown ownership. If cleanup cannot be guaranteed, terminate the disposable child and mark failure. Do not rely on `free_tool_id` alone in 3.13; explicit cleanup is essential even if a newer release provides additional cleanup automatically. Validate on normal and deliberately exceptional exit; check local mask zero, free ID, callback absence on re-acquisition and no later events. Preserve prior state by refusing occupied IDs. Do not use global `restart_events` or location `DISABLE` without specific need; they change the observation contract. Keep `PY_START` counting enabled throughout this experiment. The goal is exact selected invocation counts, not a coverage tool or a complete execution trace.

### 12.4 Profiling

Run `cProfile.Profile().runcall(aggregate, 1000)` independently of tracing, monitoring, debugger and tracemalloc. Record result 500500; use `pstats.Stats` to identify the intended `add` code entry by source/name/line, not by name alone in a large profile. The ordinary function is called 1,000 times. Record total vs primitive call count and distinguish internal/self time (`tottime`) from cumulative time including callees (`cumtime`). A rounded zero time is not proof no work occurred. Record the actual raw profile privately, then remove unnecessary paths in shareable report without discarding counts or labels. A deterministic profiler measures calls and elapsed time under instrumentation; do not treat that time as uninstrumented throughput evidence. Avoid interpreting Python-level call statistics as native CPU utilization or GPU profiling. If deeper CPU sampling is needed for a real workload, that is a separate tool and authorization decision.

## 13. Phase G — controlled measurements and engineering reasoning

### 13.1 Benchmark design

Define one measurement unit: nanoseconds per complete `aggregate(1000)` call. Use `time.perf_counter_ns` around the same workload; never time imports, output writing or profiler reporting unless explicitly defining an end-to-end metric. The baseline runs without trace, monitor, allocation tracer or profiler. Compare traditional tracing and local monitoring, both counting the same ordinary `add` invocation (use call counts only for this comparison if tracing additionally records line/exception events; state the event scope precisely). There are two useful timing boundaries: setup+work+cleanup, and work-only with already-installed observer. Choose the former as the required metric, and label any work-only extension separately. Setup and teardown may dominate short workloads. Use the same instrumentation contract each repeat; don't quietly change event masks, filters or sample cap between modes.

Warm the workload with 20 ordinary invocations; then run nine measured trials per mode, rotating order (`base, trace, monitor`; `trace, monitor, base`; `monitor, base, trace`) across trials. Keep raw durations, order, exact count and oracle outside the timed section. Verify the result in every trial; verify selected counts for instrumented trials after timing. Avoid disabling GC merely to obtain a smaller number; if GC policy differs, record it. Avoid printing, serializing or storing large event lists in the timed region. Do not instrument timing with the profiler itself. Each fresh process independently warms and measures. Report median, minimum, maximum and units, and raw ordered samples; state variability and potential confounders. Increase repeats within the approved bounds only if needed; never select only favorable runs. No-site and site-enabled are different startup configurations, not independently compiled builds.

Calculate overhead as `(median_instrumented / median_baseline - 1) * 100` percent; ratio as `median_instrumented / median_baseline`; speedup for an actual optimization would be `median_old / median_new`, not the overhead formula. A valid positive baseline is required. Avoid reporting percentage when baseline is zero or unavailable. Use same units and scope. If measured differences are small relative to noise, report inconclusive. An observer can perturb specialization or scheduling; a lower-impact API is not a universal performance promise. Separate profiling results from timing evidence. Do not derive application throughput claims from bytecode count or one timed toy experiment.

### 13.2 Actual pilot observation (illustrative of reporting method)

The following medians are from a small pilot on CPython 3.13.5, with the same aggregation contract, 20 uninstrumented warm-up calls and nine rotations. Pilot tracing counted call, return and exception events; monitoring counted only `PY_START`. Timed boundaries included hook setup and removal. Therefore this is a comparison of these particular observation configurations, **not an equal-event-count API benchmark**. You must collect your own actual data and describe your chosen event scope.

| Configuration | Uninstrumented median ns | Trace median ns | Local monitoring median ns |
|---|---:|---:|---:|
| Site-enabled | 45,707 | 525,512 | 145,607 |
| Site-disabled | 46,777 | 497,860 | 159,514 |

Site-enabled pilot monitoring overhead = `(145607 / 45707 - 1) * 100 ≈ 218.57%`; trace ≈ 1049.74%. These overheads are for a deliberately tiny computation, not a service-level estimate. The scope and setup cost are different from measuring a long-running tool already installed. The correct aggregate result was 500500 and a separate profile observed 1000 calls to `add`. The pilot does not prove a causal site-initialization effect, a universal monitoring advantage, or a JIT benefit. Keep your raw samples and consider timing variation across fresh processes before recommending a change. A negative or inconclusive performance finding is an acceptable project outcome.

### 13.3 Compatibility and reproducibility

Repeat the complete required core on a second fresh process with identical source and numeric inputs. Compare semantic results, artifact fields, cleanup and classification; exact timing and specialized instruction sequence need not match. If another approved binary exists, capture a separate environment record and run the same semantic tests before comparing behavior. For an unavailable version/build, write the intended test, prerequisites and status `not_run`; no invented disassembly, timing or feature state. Cross-version output changes may reflect compiler and instruction representation differences, not a regression. Do not assert a portable opcode name, fixed size, object identity reuse, immediate collection or particular thread scheduling. Keep optional build changes separate from the baseline and never install unsupported native packages just for a test row.

## 14. Phase H — tagged implementation-source investigation

Use the exact release tag for the interpreter under test (e.g. `v3.13.5`, not the moving main branch). For a vendor-patched runtime, record the upstream tag as a reference and any known patch provenance; do not assert that every source byte matches the installed binary. Maintain a learner-created `source-register.md` with fields: claim ID, source type, version/tag, file or documented API, relevant symbol/line, what the excerpt establishes, what it cannot establish, access status, retrieval date and related observation. Read source as text; do not execute downloaded source or build CPython. Official documentation and relevant accepted PEPs are appropriate for interfaces and design rationale. PEP design alone does not prove a particular release implementation.

| Tagged source investigation | Focus question |
|---|---|
| `Python/compile.c`, optionally `Python/flowgraph.c` and `Python/assemble.c` | Where does AST become instructions and code objects? Which stages are implementation-specific? |
| `Python/ceval.c`, relevant internal frame definitions | How does evaluation consume code and frame state? What is the boundary between internal frames and public objects? |
| `Python/bytecodes.c` | What is the generic vs integer-specialized addition path and what type checks precede the fast operation? |
| `Python/ceval_gil.c` | How does a conventional interpreter coordinate lock acquisition, release and scheduling? Why is switch interval not a fixed OS quantum? |
| `Objects/obmalloc.c` | What is allocator domain behavior and why might object release differ from arena release? |
| `Lib/importlib/_bootstrap.py` | When is a module inserted into the cache, and what is removed after initialization failure? |
| `Python/instrumentation.c` | How are events selected and callbacks invoked? Which public lifecycle contracts must still be respected? |

Required: investigate at least the compiler, evaluation, instruction and GIL source entries above; record exact unavailable source honestly and consult authoritative release documentation instead. Record additional source excerpts where needed to justify memory/import/monitoring claims. Do not invent line numbers or pretend an inaccessible excerpt was inspected. Do not reproduce extensive copyrighted or licensed source in your report; use small relevant excerpts with attribution where needed and explain mechanisms in your own words. For optional builds, use their own release-tagged source and distinguish design vs observed evidence. Functional navigation: Python's versioned documentation (`docs.python.org/3.13/` and corresponding release), CPython repository (`github.com/python/cpython`), PEP identifiers 659, 669, 684, 703, 734 and 768. The source register is your evidence artifact, not a requirement to insert research citations throughout this specification.

Classify each conclusion using these four categories (multiple may apply, but explain why):

| Classification | Example | Required support |
|---|---|---|
| Language guarantee | Equal independent lists can be distinct; arithmetic on the fixed integers | Language reference and semantic tests |
| Documented API behavior | Local monitoring mask selected for a code object | Versioned library documentation and API test |
| CPython implementation observation | Warm integer opcode or object allocation size on 3.13.5 | Actual listing/measurement plus relevant tagged implementation context |
| Optional-build or environment result | Live GIL state, JIT probe, unavailable remote attach | Exact build/version/runtime probe, test or explicit not-run reason |

Use a second dimension for evidence status: predicted, documented, observed, independently reproduced, not run, unresolved. A claim can be documented but untested. Reproducibility of one build does not make a behavior a language guarantee. Avoid reasoning from absence of an API to absence of an internal feature. In `observations.md`, include at least one claim from each classification, a contrary observation or limitation, and what evidence would change your interpretation.

## 15. Test plan, failure handling and independent verification

Write tests before implementing the observer where feasible. Keep tests separate from the observer, and keep at least three independent holdout cases that are not used while writing the first implementation. Use independent arithmetic, expected exception classes, identity relationships and bounded lifecycle contracts; avoid comparing your output to a second call to the same implementation. Use pytest or unittest, no external service, no artificial weakening of assertions. Do not hide optional capability skips among passed tests. Test at the actual baseline, then repeat portable tests on any additional available interpreter. Test build-specific assertions only within the scope that justifies them.

| ID | Scenario | Required assertion / evidence |
|---|---|---|
| T01 | `aggregate` on 0, 1, 2, 1000, 10000 | Exact independent progression oracle; correct type |
| T02 | -1, 10001, bool, float, string, None; invalid generator bound | Reject before unbounded work; documented exception/timing |
| T03 | Integers, equal strings, floats and incompatible operands | Correct results and `TypeError`; semantics before/after warm-up |
| T04 | Fixed AST, nested code, invalid source and unresolved expression | Expected structure; compile error classified; unresolved expression never executed |
| T05 | Generator lifecycle | Expected sequence, state transitions and explicit close; invalid input tested |
| T06 | Translated failure | Exact exception chain and fixture frames; no raw sensitive values |
| T07 | Completed-frame ownership | Synthetic weakref marker no longer retained by report; no raw frames in output |
| T08 | Trusted repeated import | Same object, cache entry, spec/relative origin and count one |
| T09 | Incorrect fixture origin or controlled failed import | Refuse unexpected origin; no arbitrary import; failing entry behavior where tested |
| T10 | Identity and allocation experiment | Distinct live lists/aliases; equal semantic checksum; peak ≥ current ≥ 0 |
| T11 | Tracemalloc busy and forced exception | Preserve existing tracing on refusal; stop owned tracing on exception |
| T12 | Deterministic lost update and corrected invariant | One vs two for controlled scenario; no stuck workers; error/timeout surfaced |
| T13 | Trace success, forced exception, existing hook | Correct selected counts; restore state; no post-exit events; refuse busy state |
| T14 | Monitoring success and forced exception | Correct selected counts; local mask zero, callback removed, owned ID free; no later delivery |
| T15 | Monitoring conflict and absent capability | Preserve another tool; refuse or mark blocked; no invented event count |
| T16 | Profile target call count | Exact known target entry and 1000 calls; correct result; independent run |
| T17 | Timing method and raw schema | Each mode has nine positive durations, order balanced, every result correct; no threshold speed assertion |
| T18 | CLI validation and paths | Reject unknown experiment/count/run ID; no overwrites or traversal/symlink output |
| T19 | Privacy and bounded records | Synthetic secret marker/raw path/local never appears; bounded samples; explicit truncation |
| T20 | Repeated fresh process | Reproduce oracle, import and cleanup invariants; preserve both raw runs |
| T21 | Optional capability status | Absent API or unavailable build reports `not_run`/`blocked` as appropriate, null observation; no false success |
| T22 | Forced partial setup/cleanup error | Report failure, attempt applicable cleanup; supervised child exits; no misleading passed manifest |
| T23 | Local debugger | Fixed failure independently tested; separate sanitized manual session; no automated blocking |
| T24 | Optional attach / other builds | Run only with authorization and documented support; record actual detach or explicit not-run reason |

For test T07, arrange a completed helper with a weak-referenceable marker, raise a controlled error, obtain bounded metadata and release exception/frame references. Verify that your diagnostic object contains no references to it; on conventional CPython you may corroborate using a weakref after collection. Do not assert immediate finalization on all interpreters. For privacy T19, inject a synthetic marker into the fixture local variable and an allowlisted test environment under your control. The marker must not appear in exported JSON, trace logs or shared error text; never use real secrets to test redaction. An empty report also must fail completeness checks. For T15, reserve all allowed tool IDs in an owned test context, invoke observer, verify owners unchanged, then release your test reservations. Tests must not steal an ID in a shared process.

Run a mutation check in an independent copy of your scratch code. Change only the aggregate addend from 1 to 2; T01 must fail for a nonzero n. Restore the original and rerun all tests. Choose a second mutation yourself: e.g., omit trace restoration or monitoring callback removal in a disposable child and prove cleanup tests reject it. Never leave mutated code active in your main environment. Record exact diff, expected failing test, actual result and restored pass. If a mutation survives, improve the test before accepting. A failing test is useful evidence, not something to delete.

Use a subprocess supervisor with timeout for every experiment involving threads, optional interpreters or debugger child ownership. Ensure failure paths do not hang the runner; test a short synthetic timeout and verify terminate/kill/wait of the owned child only, with bounded output. Interactive manual debugger supervision is separate. Do not make a test attach to a process automatically. Unsupported features are not errors in a deliberately optional row; missing a required baseline capability is a blocker. Catch expected domain exceptions near the experiment boundary; propagate or record unexpected failure with a stable category, never raw traceback/local data in shareable manifests. Keep private debug information minimal even locally.

## 16. Implementation schedule and required deliverables

Suggested execution order preserves the required investigation workflow. Record the output/evidence at each step, not just a checkbox. You may iterate when an experiment falsifies a hypothesis; do not retroactively erase the initial prediction. Time estimates are adjustable; quality gates are not.

| Step | Activity | Evidence before advancing |
|---:|---|---|
| 1 | Define target runtime behaviors | Hypothesis table and scope |
| 2 | Select bounded representative specimens | Specimen contract, synthetic inputs |
| 3 | Document environment | Reproduction instructions |
| 4 | Identify exact version, implementation and build | Fingerprint and capability JSON |
| 5 | Establish expected behavior | Independent oracles and initial tests |
| 6 | Inspect trusted source | Source revision/digest, pipeline sketch |
| 7 | Analyze AST | Actual dump with annotations |
| 8 | Compile trusted examples | Fixed valid and invalid cases |
| 9 | Inspect code objects | Metadata and nested code relationship |
| 10 | Disassemble and interpret | Cold/warm listings and source mapping |
| 11 | Investigate frames and call stack | Generator, traceback, cleanup records |
| 12 | Verify import behavior | Spec, origin, cache identity/counter |
| 13 | Inspect specialization and optional capability | 10,000 calls, classification, JIT status |
| 14 | Conduct allocation experiments | Shallow/traced/snapshot/RSS distinctions |
| 15 | Investigate GIL and subinterpreters | Invariant and scoped matrix |
| 16 | Configure monitoring/tracing | Selected counts and cleanup tests |
| 17 | Measure overhead | Separate baseline and observer trials |
| 18 | Profile and benchmark | Raw profile counts, raw timing samples |
| 19 | Compare documented and observed behavior | Source/observation claim table |
| 20 | Investigate version/build differences | Actual secondary run or not-run row |
| 21 | Identify non-guaranteed assumptions | Classification and portability risks |
| 22 | Reproduce | Second fresh process and independent test log |
| 23 | Document actual results and limitations | Complete evidence inventory and ADR |
| 24 | Independently defend | No-AI explanation and changed workload rerun |

The learner implementation must be your own work. The guided fragment in §7 is allowed as a starting demonstration; all other components, integration and tests must be built independently. Start with the smallest viable slice (specimen, oracle, compile capture) and add one observation adapter at a time. Verify each adapter in isolation before integrating CLI and evidence. Avoid unnecessary architecture. Use a code review checklist: no accidental unbounded loops; no raw frame references; no unauthorized execution; correct cleanup, version gates, optional statuses, assertions and evidence; tests untouched by any optimization suggestion. Review correctness before profiling. Freeze your own experiment revision before comparisons; a changed workload is a new run, not a replacement for earlier evidence.

Submit these deliverables in your scratch repository (no new curriculum files):

1. `specimen.py`, `fixture.py`, `observe.py` and tests with the exact revision recorded. All required baseline functions and adapters implemented, optional features explicitly scoped.
2. `README.md` with setup, requirements, commands, time/resource limits, trust boundaries, expected semantic results, known unavailable features and troubleshooting. A second learner can follow it without guessing. This is the implementation README, distinct from the curriculum's `Projects/README.md`.
3. Two complete baseline evidence folders and independent test logs, plus optional per-runtime folders if available. Include exact environment, source revision, raw disassembly, traceback, import and cleanup evidence, memory records, raw profile and measured timings. Preserve actual outputs; redact only shareable copies with clear notation.
4. `observations.md` with hypotheses, observations, claim classifications, independent calculations, timing methodology, comparison, ADR, remaining limitations and correction history. Include a source-to-execution diagram and call-stack/traceback diagram.
5. `source-register.md` with tag-specific source references and unavailable-source records. Include documented vs observed distinctions and compatibility matrix.
6. Code review record, mutation results and independent defense record with changed-workload prediction and actual fresh reproduction. Include AI usage if applicable; learner mastery is demonstrated by the learner, not by generated files.

### AI-assisted coding verification

Make the first implementation and first three holdout test predictions without AI. If using AI for explanation or review after that, save the proposed change, rationale and scope; do not paste credentials, local paths, raw process state, unreviewed code or evidence containing personal information. Treat AI-produced code and tool instructions as untrusted until reviewed. Reject suggestions to install unknown packages, run arbitrary shell commands, weaken tests, change host restrictions, attach to arbitrary PIDs, add fabricated output or hide unavailable features. Verify every suggested opcode, callback signature and feature claim against actual versioned evidence. Review diffs before running, inspect all changed tests, and rerun the independent holdout cases. A claim of passing tests without actual logs is not evidence. Do not allow AI to complete the final defense, generate fake observations or replace your own reasoning. Independently fix one defect, explain why it failed and demonstrate a fresh rerun without AI.

## 17. Acceptance criteria — M27-A1 through M27-A8

All eight original acceptance conditions are mandatory. The detailed pass rules below are proposed operational definitions for this project; they do not replace any higher-level curriculum gate. Evaluate each individually. An unavailable **optional** build does not by itself fail the baseline; an unavailable **required** experiment is blocked, not passed. Never trade security or correctness for a high aggregate score.

| ID | Acceptance condition | Evidence required to pass |
|---|---|---|
| M27-A1 | Complete runtime fingerprint and dependency versions; no secrets | Valid environment JSON for each run; exact version/build/flags, minimal OS/arch, dependencies, capability status, provenance and privacy review; T18–19 |
| M27-A2 | AST, code objects and bytecode interpreted accurately; actual interpreter outputs | AST/code metadata, invalid/unresolved distinction, real cold/warm listings, source/stack explanation; T04 |
| M27-A3 | Known arithmetic/error results correct before/after warm-up | Independent oracle for all bounds, alternate operand cases, generator, 10,000 verified calls, regression and mutation evidence; T01–05 |
| M27-A4 | Traceback/frame and import investigations use trusted data; references cleaned | Function/line chain, generator lifecycle, ownership/weakref evidence, spec/identity/count and local fixture safety; T05–09, T23 |
| M27-A5 | Monitoring and tracing removed/restored after success and exception; no unsupported remote action | Exact event counts, state/owner checks, no post-exit events, conflict/absence test, local-only debugger plan and explicit optional attachment status; T13–15, T22–24 |
| M27-A6 | Profile call counts and measurements clearly labeled; no universal speed claims | Actual profile with exact target call count; allocation/RSS evidence or documented platform limitation; repeated baseline/observer samples, order, scope, units, overhead, oracle and variability; T10–12, T16–17 |
| M27-A7 | Tag-specific source references and authority classification; optional builds marked not run when unavailable | Source register, exact runtime/tag, compiler/ceval/bytecodes/GIL investigation or documented access limitation, compatibility matrix and claim classifications; T21 |
| M27-A8 | Independently explain bytecode vs native code, GIL vs interpreter isolation, and predict changed workload | Closed-notes defense, independent change and fresh reproducible rerun, review and regression logs; T20 and defense below |

Use the following status sheet after collecting actual evidence. It intentionally starts unassessed; file generation or downloading is not completion.

| Gate | Learner status | Evidence path / revision | Deficiency and retest |
|---|---|---|---|
| M27-A1 | Not assessed | | |
| M27-A2 | Not assessed | | |
| M27-A3 | Not assessed | | |
| M27-A4 | Not assessed | | |
| M27-A5 | Not assessed | | |
| M27-A6 | Not assessed | | |
| M27-A7 | Not assessed | | |
| M27-A8 | Not assessed | | |

Proposed diagnostic scoring per gate: 0 = not demonstrated or incorrect, 1 = partial or assisted, 2 = independently demonstrated with reproducible evidence. Record blocked separately; it is not a numerical pass. Every gate must reach 2 individually, not simply 16 points via compensation. Mandatory vetoes: unauthorized execution/attachment, exposed sensitive data, unbounded or uncleared resources, failed required correctness test, fabricated/mislabeled evidence, incompatible required runtime or missing independent defense. A veto prevents acceptance regardless of score. Repair and retest in a fresh controlled environment. Review actual artifacts with a mentor/reviewer; never fill pass status before observing evidence. No project or module mastery is inferred by completion of the specification.

## 18. Troubleshooting, trade-offs and independent defense

| Symptom | Investigate | Do not conclude / do |
|---|---|---|
| Wrong checksum | Bounds, iteration range, addend, independent oracle | Change expected result to match incorrect implementation |
| Syntax error vs missing name | Compilation stage and `co_names` | Execute arbitrary text to diagnose |
| No warm specialization | Exact code object, count, version/build, active hooks, adaptive flag | Fabricate opcode or infer JIT disabled solely from listing |
| Different disassembly | Version, compiler choices and cache display | Hardcode portable opcode offsets |
| Import identity differs | Fresh process vs same process, origin, name and cache entry | Delete arbitrary `sys.modules` entries |
| Traceback retains object | References in report/cause/frame, generator closure, trace callback | Infer leak solely from RSS |
| Traced memory fell but RSS remains | Allocator reservation, native allocations, measurement layer | Replace allocator immediately |
| Monitoring callback absent | Correct tool owner, local mask, code identity and callback signature | Reuse occupied ID or claim count zero means no execution |
| Events after observer exit | Cleanup order, exception path, residual callback/local mask | Call free ID alone and assume cleanup |
| Profile time displays 0 | Rounding, granularity and actual call counts | Claim zero execution cost |
| Slow short benchmark | Setup cost, warm-up, order, noise, scope | Claim universal runtime speedup |
| Lost update | Compound read/write invariant and lock scope | Assume GIL ensures all compound updates atomic |
| Attach unsupported or stalls | Version/build, permission, target execution point, timeout | Disable host protections or attach to another process |
| Missing optional feature | Capability probe, platform and build | Treat missing API as guaranteed disabled state |
| Test skips or mutation survives | Required vs optional status, independent assertions | Count skips as passes or remove failing tests |

**Engineering context.** In a software service, this lab informs startup and import diagnostics; in data engineering it supports retention and preprocessing analysis; in ML engineering it distinguishes Python orchestration from native kernels; in MLOps it supports reproducible interpreter/ABI choices; in AI infrastructure it motivates measuring observer cost and resource ownership before changing a runtime. The small workload does not validate real distributed throughput, GPU memory, model inference latency, native-library behavior or security isolation. A production decision would require representative workloads, dependencies, operational permissions, monitoring budgets, rollback and workload-specific SLOs. This lab is a safe local investigation, not a production rollout.

### Closed-notes defense (answer independently, then substantiate with evidence)

1. Draw and explain how Python source becomes executable code. At what stage is the AST produced, and what information does it omit?
2. What does a code object contain? How does it differ from a function, frame and native machine code?
3. Identify a local load, binary operation and return in your actual listing. Explain the conceptual stack changes, and why offsets/opcodes are version-specific.
4. Explain why an unresolved name can compile but invalid syntax cannot. Use your own recorded examples.
5. Explain how cold and warmed bytecode differ and why that doesn't prove a speedup or JIT activation.
6. Draw the logical call stack and exception chain from your failure. Why can an exception or generator retain state? How did you verify cleanup?
7. Explain module discovery, creation, initialization, caching and binding, and how your import identity test differs from a process restart.
8. Classify two language guarantees and two CPython implementation observations from your experiment. What evidence changes the classification?
9. Explain shallow size, traced current/peak, RSS and allocator reservation. What does your memory experiment actually establish?
10. Distinguish GIL-enabled, free-threaded and per-interpreter GIL execution, ordinary threads, subinterpreters and processes. Why does your invariant require locking?
11. Which capabilities depend on interpreter release, build and current live state? Which could not be executed and why?
12. Contrast tracing, monitoring, profiling and debugging. Explain the callback ownership and cleanup path, including failure during setup.
13. Explain the security boundary for debugger attachment. What must happen when permission or support is unavailable?
14. Explain your benchmark timing boundary, event scope, repetitions, order, raw data, median and overhead formula. What conclusions are unsupported?
15. Which technical source excerpt did you use, what tag was it from, and which interpretation remains uncertain?
16. Defend your architecture and test design. Which mutation did the suite detect? How did you verify AI suggestions without weakening tests?

### Changed-workload defense

Without AI and before executing, predict the result for `aggregate(37)`, the corresponding ordinary `add` call count, the result for zero, and what a wrong addend would do. Predict which event/count relationships are expected to hold and which timings or specialized opcode names cannot be predicted exactly. Write an independent holdout test using the progression oracle, change the CLI run configuration, and run in a new evidence folder. Repeat the relevant profile, trace and monitoring tests for the changed workload. Independently identify and correct one real defect or deliberately introduced mutation in a disposable copy and reproduce the restored behavior. Explain the evidence and limits in a short review with the mentor. Do not reuse the pilot results as your own evidence. If the defense is incomplete, mark M27-A8 pending and remediate.

When all eight gates are independently satisfied and any higher-level prerequisites are verified, submit the project for review. Continue to the next scheduled curriculum file only under the established curriculum workflow; the project specification itself does not certify your implementation or mastery.
