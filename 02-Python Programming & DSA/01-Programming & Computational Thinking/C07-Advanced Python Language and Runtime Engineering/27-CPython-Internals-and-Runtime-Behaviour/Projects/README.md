# Module 27 — Projects: Bytecode and Runtime Profiling Lab

| Curriculum identity | Value |
|---|---|
| Discipline | `02-Python Programming & DSA/` |
| Stage | `01-Programming & Computational Thinking/` |
| Category | `C07-Advanced Python Language and Runtime Engineering/` |
| Module | `27-CPython-Internals-and-Runtime-Behaviour/` |
| Location | `Projects/README.md` |
| Scheduled position | Category 41/44; module 14/17 |
| Reference runtime | CPython 3.13; prior lesson and pilot observations on 3.13.5, Linux x86-64 |
| Suggested project effort | 12–18 hours, including tests, evidence and defense |

## 1. Start here

This directory contains one integrated practical project: [Project 01 — Bytecode and Runtime Profiling Lab](01-bytecode-and-runtime-profiling-lab.md). Read its specification before creating any implementation. This README is the orientation and navigation guide; the specification defines the detailed behavioral contracts, experiment requirements, 24-step workflow, 24 test scenarios and eight mandatory acceptance conditions. Do not treat this guide as runnable source code, a finished application, or evidence that you have completed the project.

The project is a reproducible investigation of how a small Python program executes, not an exercise in building a Python interpreter. A synthetic model-serving preprocessing workload provides a consistent subject for compilation, bytecode, call-stack, import, memory, synchronization, debugging and profiling experiments. Your job is to establish what happens, test the behavior independently, collect actual observations and explain what conclusions are justified on the exact runtime. A negative or inconclusive performance result is valid; no speedup is required.

**Roadmap reference:** `C07-Advanced Python Language and Runtime Engineering.md`, Section 5.3, “Module 27 — `Projects/01-bytecode-and-runtime-profiling-lab.md`.” Use the supplied category roadmap and the linked specification together. The roadmap is a separate supplied document, not an assumed local file in this project directory. The specification operationalizes its acceptance conditions; if a conflict is found, record it and obtain clarification rather than silently altering either file.

## 2. Learning objectives and readiness

By completing and defending the project, you should be able to:

- Explain source → AST → code object → bytecode → execution, and interpret actual cold and warmed listings without confusing bytecode with native instructions.
- Reconstruct a failure from execution frames and exception metadata, investigate module discovery and caching, and release retained runtime state.
- Distinguish shallow object size, traced allocations and process resident memory; explain what an allocator observation does and does not show.
- Distinguish ordinary threads, the GIL, optional free threading, subinterpreters and processes; defend an application-level synchronization invariant.
- Choose tracing, monitoring, profiling or debugging for a specific question, bound the observation and release every owned resource on success and failure.
- Measure controlled workload overhead, classify evidence by authority, document version/build restrictions, reproduce a fresh run and defend the result independently.

### Prerequisite checks

These are study-readiness checks, not declarations of completed prerequisites. If a check fails, revisit the indicated material before the dependent experiment.

| Prerequisite | What you must be able to do before starting |
|---|---|
| Module 24 compatibility matrix and migration | Distinguish version, implementation, build and live capability; label unavailable variants accurately. |
| Module 26 AST and introspection | Parse fixed trusted source, inspect code metadata without evaluating arbitrary text. |
| Module 13 object lifetime and thread-safe state | Explain strong references, cycles, deterministic cleanup and a protected invariant. |
| Module 19 threading, GIL and free-threading | Explain concurrency versus parallelism, locks and the limits of the GIL. |
| Module 21 profiling and native boundaries | Distinguish instrumented call counts from uninstrumented timing and Python from native execution. |
| Modules 09, 17 and 18 | Reproduce an error, write regression tests, handle secrets and configuration responsibly. |
| Earlier OS, memory and command-line foundations | Identify an owned process, use a trusted executable and temporary directory, distinguish RSS and allocation size. |
| Module 27 topics | Complete the lesson map below, especially 27.05–27.11 and the final build compatibility lesson 27.12. |

### Associated theoretical lessons

Study in the established subcategory order, not numerical filename order. Use the relevant owning lesson when an experiment raises a question; do not substitute an explanation generated without evidence.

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

## 3. Computing environment and setup

| Requirement | Baseline and constraints |
|---|---|
| Interpreter | Trusted conventional CPython 3.13 with working `sys.monitoring`; record exact patch release and build. |
| Operating system | Linux, Windows or macOS may be used; process inspection and optional attachment support are platform-specific. Only the prior pilot's Linux x86-64 runtime was exercised. |
| Hardware | Ordinary laptop/desktop with sufficient available memory for bounded synthetic workloads, one usable CPU or more and a writable owned directory. No GPU, cloud, or network service is needed. |
| Dependencies | Standard library; vetted local pytest if available, or standard-library unittest. No mandatory installation, native extension compilation, external profiler or alternative interpreter. |
| Tools | Terminal, text editor, source revision/digest mechanism, local test runner, and the selected interpreter's inspection APIs. |
| Optional variants | A separately available approved CPython build/version or PyPy. Not a baseline requirement; no installation or build just to fill a matrix row. |

Use a new scratch repository under your control. Select the intended CPython executable before running any command. In the commands below `python` is a placeholder for that verified executable, not a promise that a shell alias points to CPython 3.13. On Windows, use the installed executable or appropriate launcher and verify it. A disposable virtual environment is recommended where supported; activate it using the platform's normal procedure or invoke its interpreter directly. Do not place project source inside the environment or change the host installation. Check the runtime before implementation:

```bash
python --version
python -c "import sys, sysconfig; print(sys.implementation.name, sys.version_info[:3], sysconfig.get_config_var('Py_GIL_DISABLED'), hasattr(sys, 'monitoring'))"
```

The second command is a minimal capability preflight, not a complete fingerprint: a present namespace does not establish that a specific callback works or a tool ID is available. A missing flag is unknown, not false. The required environment JSON is described in specification §§5 and 7. If the baseline or required monitoring capability is unavailable, record a blocker before running its experiment. Use the standard library without pip if possible; when using pytest, confirm the actual test-runner version on the chosen interpreter and review its plugin environment. Never install packages from an unreviewed source.

Library map: `ast`, `compile`, `types`, `dis`, `inspect` for source and execution representation; `importlib` and `importlib.metadata` for import and dependency metadata; `sys`, `sysconfig`, `platform`, `os` for runtime fingerprinting; `gc`, `weakref`, `tracemalloc` for memory; `traceback`, `pdb`, `threading`, `subprocess` for controlled failure and execution lifecycle; `cProfile`, `pstats`, `time`, `statistics` for measurements; `json`, `pathlib`, `contextlib` for evidence and cleanup. Revisit the owner lessons for API details.

## 4. What to build, and what not to build

The specification's §§3–5 define eleven functional requirements and a small independent implementation. Keep the workload free of observation code and keep test oracles independent of both. The proposed scratch layout is distinct from the curriculum tree:

```text
runtime-lab/
├── specimen.py
├── fixture.py
├── observe.py
├── tests/
│   ├── test_specimen.py
│   ├── test_observation.py
│   └── test_lifecycle.py
├── evidence/
│   ├── run-a/        # created by first successful or partial run
│   └── run-b/        # created by independent fresh-process run
├── observations.md
├── source-register.md
└── README.md         # YOUR implementation and reproduction guide
```

Do not pre-create the individual run directories; the observer must reject existing run IDs. The scratch README is your deliverable and is not this curriculum `Projects/README.md`. No additional curriculum files are required. Start with pure `add`, bounded `aggregate`, generator and controlled failure; implement the trusted fixture and independent tests. Then introduce observation adapters one at a time. Connect them to a fixed-choice CLI and a bounded output writer only after their isolated behavior and cleanup pass. Do not add a database, web service, custom interpreter, dynamic plugin framework or arbitrary code execution facility. Record the architectural decisions in `observations.md`: separation, capability-based selection, process isolation and evidence privacy, including downsides and conditions for changing each decision.

### Fixed behavioral reference

Use specification §5 for the complete contracts. As orientation: aggregation accepts exact integers from 0 through 10,000, rejecting bool, subclasses and invalid inputs before work. The independent arithmetic progression oracle is `n*(n+1)//2`; the primary workload at 1,000 must produce 500,500 with exactly 1,000 ordinary calls to `add`. The implementation must actually perform the calls, not use the closed-form oracle as its implementation. Validate alternate types and controlled failures according to the specification. The same-process trusted fixture should initialize once on ordinary repeated imports. These are contract expectations, not measured results from your run. Actual bytecode, time, memory and scheduling observations may vary.

## 5. Recommended implementation sequence

Follow all 24 steps in specification §16. This navigation table groups them for planning, without replacing the required order or outputs. Correctness comes before performance, and privacy/cleanup checks apply throughout.

| Steps | Work package | Read in specification | Exit evidence |
|---|---|---|---|
| 1–5 | Define question, bounded specimens, environment and independent oracle | §§2–6, 7.1 | Hypotheses, fingerprint and initial tests |
| 6–10 | Inspect source, AST, compilation, code objects and disassembly | §7 | Raw listings, metadata and stage annotations |
| 11–13 | Frames, trusted import and warmed specialization | §§7.3, 8–9 | Failure/lifetime record, cache identity, 10,000-call comparison |
| 14–15 | Allocation and concurrency | §§10–11 | Memory layers, invariant, scoped capability matrix |
| 16–18 | Instrumentation, overhead and profiling | §§12–13 | Lifecycle tests, counts, raw samples and method |
| 19–21 | Compare documentation with observations and classify assumptions | §§13–14 | Tagged source register, compatibility matrix, claim classes |
| 22–24 | Reproduce, document and defend | §§15–18 | Second fresh run, ADR, regression/mutation and no-AI defense |

The first implementation and first three holdout predictions must be independent, without AI. The guided compilation fragment in §7 is a permitted starting demonstration, not a full solution. A minimal vertical slice that computes a result and records a trusted AST is more useful than scaffolding an entire observation framework without working tests. Iterate in a disposable copy when a test fails; keep the original prediction and failure evidence rather than rewriting history.

## 6. Running and reproducing the investigation

The following commands target your implementation **after you have built it**. From the trusted scratch root, first execute one of the two test routes, not an unrelated test runner from another environment.

With approved installed pytest:

```bash
python -m pytest --version
python -B -m pytest -q
```

With standard-library unittest-compatible tests:

```bash
python -B -m unittest discover -s tests -v
```

Do not treat zero discovered tests or required skips as a successful test suite. Preserve the test log and exit status. `-B` prevents writing bytecode caches; it does not prevent compilation or necessarily prevent reading existing caches. The selected commands assume a trusted scratch directory; isolated mode `-I` can exclude sibling imports, and `-S` skips site initialization. Do not insert arbitrary paths or disable protection to make a test work. If a deliberate no-site run lacks pytest, use unittest and record that configuration explicitly. A startup flag does not create a different compiled interpreter build.

After the baseline tests pass, run two separate fresh processes using the same revision and inputs. Neither `run-a` nor `run-b` may exist before invocation:

```bash
python -B observe.py --run-id run-a --experiment all --count 1000
python -B observe.py --run-id run-b --experiment all --count 1000
```

These are the specification's proposed CLI commands, not pre-existing executable artifacts. The `all` selection runs noninteractive required experiments; it excludes manual local post-mortem and remote attachment. Select individual fixed experiments to diagnose failures (`compile`, `frames`, `imports`, `memory`, `concurrency`, `instrumentation`, `profile`, `timing`), using a new valid run ID for each. The separately supervised `debug-local` experiment is required for the local post-mortem evidence; use a synthetic exception and quit/cleanup within the specified interactive limit. Consult §12.1 before running it. Do not automate a debugger attachment as part of ordinary tests.

Verify CLI status: `0` means selected core contracts completed (optional not-run rows allowed); `2` means invalid invocation; `1` means failure or a blocked required capability. Preserve partial evidence and diagnose the failure before further runs. Compare the two baseline manifests, arithmetic results, call counts, cache and cleanup invariants. Do not demand identical timing samples or specialized opcodes. Capture the exact revision, command, interpreter and startup flags, input, raw observations, limits and failure status. Use another new ID for a corrected or changed workload; never overwrite a prior run. Optional comparisons use the same semantic tests and independent environment records, with documented not-run reasons when unavailable.

## 7. Safety, resource management and compatibility

Use only fixed synthetic inputs and the owned scratch environment. Do not execute source text supplied through external input, import arbitrary discovered modules, log arbitrary locals or expose environment variables, credentials, tokens, customer data, hostnames, usernames or unnecessary absolute paths. No debugger on an unrelated process, live service or externally listening interface. Debuggers can expose memory, execute code and alter execution; a subinterpreter is not a security sandbox. Optional remote attachment is only a separate, explicitly authorized activity on your own disposable local target, with verified version, platform, permission and build support, and supervision/cleanup; otherwise record not run. Never weaken host protections or elevate privileges to satisfy a gate.

| Resource | Project policy (from specification §3.3) |
|---|---|
| Aggregation | Default 1,000; maximum 10,000 |
| Cold/warm comparison | Exactly 10,000 consistent integer calls |
| Allocation population | Default 2,000 small one-element lists; maximum 10,000 |
| Observation records | Counters; at most 100 retained sample records per run with explicit truncation |
| Timing | 20 warm-ups and nine measured trials per mode; rotate order |
| Concurrency | One owned child per bounded experiment, at most two workers in the synchronization test |
| Timeouts | 30 s per noninteractive child; supervised interactive debugger at most 120 s |
| Evidence | Target at most 2 MiB text/JSON per run; stop or label truncation |

These are project bounds, not interpreter defaults. Validate before allocation or execution; use fixed small data, not arbitrary objects. Refuse occupied hooks or tool IDs, never release another owner's state. Restore owned trace hooks, clear local/global masks and unregister owned monitoring callbacks before freeing the tool ID; in 3.13 freeing the ID alone is not cleanup. Verify both normal and failure paths, including partial setup and no subsequent callback delivery. Close generators, release frames and traceback references, stop only owned tracemalloc sessions, and terminate/wait only for your own child when necessary. If cleanup fails, mark the experiment failed and end the disposable process safely.

Do not infer JIT activation from specialization or probe absence from actual feature disablement. GIL-enabled versus free-threaded builds, per-interpreter GIL, debugger attachment and alternative interpreter behavior require separate evidence. The core monitoring contract needs actual delivery; fallback observations cannot be counted as passing the missing mechanism. Required unavailable experiments are `blocked`; optional unavailable experiments are `not_run` (with a reason and null observation). The prior lesson's legacy opcode callback delivery was unresolved on the tested runtime; this project requires ordinary targeted tracing and direct monitoring, not a successful legacy opcode probe. Native dependencies and cross-version measurements require independent testing before adoption.

## 8. Verification and evidence submission

Use the 24 scenarios T01–T24 in specification §15. Keep positive, boundary, invalid, lifecycle, security and repeatability tests distinct from timing experiments. Required conditions include the independent arithmetic oracle, alternate operands, controlled syntax and exception cases, generator and import identity, memory relationships, deterministic lock invariant, profiling counts, privacy and output-path refusal, resource cleanup and optional-capability status. Preserve at least three independent holdout cases. Test the addend mutation and a second independently selected defect in a disposable copy, preserve the failing result, restore the original and rerun the suite. Do not edit or delete assertions merely to make an implementation pass.

For each complete baseline run, collect the exact artifact inventory in specification §5.2: `environment.json`, `manifest.json`, `ast.txt`, `code-metadata.json`, `cold-dis.txt`, `warm-dis.txt`, `frames.json`, `traceback.txt`, `import.json`, `memory.json`, `concurrency.json`, `events.json`, `profile.txt`, `timings.json`, and test logs. Add the separately supervised `debug-local.txt` when obtained. Place evidence under `evidence/run-a/`, `evidence/run-b/` or another new valid run directory. Report status, expected and observed values, evidence locations, claim class and limitations; use null for not-run observations, not a fabricated zero. Keep raw originals private in the owned workspace; explicitly mark redactions in shareable copies. Save the local reproduction guide, `observations.md`, `source-register.md`, test and mutation logs, review record and independent defense alongside your source. Use tag-specific implementation source or record inaccessible source and the documented fallback. The source register should distinguish documented API, language guarantee, implementation observation and optional-build evidence.

Measure timing only after correct behavior is established. Use the benchmark method in §13, including scope, ordered raw durations, units, warm-up, median, minimum, maximum and variation. Count events and verify arithmetic outside the timed interval. Do not equate `cProfile` times with uninstrumented throughput or traced bytes with RSS. A difference in event masks, startup state or hardware changes the comparison; report these factors rather than declaring a universal improvement.

## 9. Acceptance gates and independent mastery

The authoritative acceptance rules are specification §17 and roadmap §5.3. This table is a navigation aid and submission checklist, not a replacement gate. Start with every status unassessed.

| Gate | Required evidence | Learner status |
|---|---|---|
| M27-A1 | Complete runtime fingerprint and dependency versions; no secrets | Not assessed |
| M27-A2 | Accurate AST/code object/bytecode explanation with actual outputs | Not assessed |
| M27-A3 | Correct arithmetic and error results before/after warming; independent tests | Not assessed |
| M27-A4 | Trusted frame/traceback and import investigation with cleanup | Not assessed |
| M27-A5 | Monitoring/tracing removed or restored on success and failure; no unsupported attachment | Not assessed |
| M27-A6 | Actual profile counts, measurement scope and limitations; no universal speed claims | Not assessed |
| M27-A7 | Tag-specific sources, authority classification and optional-build not-run records | Not assessed |
| M27-A8 | Independent no-AI explanation, changed-workload prediction and reproducible rerun | Not assessed |

Every gate must independently reach the specification's level 2, not merely an aggregate score. Failed required correctness checks, fabricated evidence, unsafe or unauthorized execution, sensitive disclosure, unbounded/uncleared resources, incompatible required runtime or missing independent defense veto acceptance. Repair and rerun before requesting review. A blocked mandatory step is not a pass; an unavailable genuinely optional variant is not required to be invented or installed. Do not confuse a reviewed project specification with a completed implementation.

For the final defense, use the 16 questions and changed-workload task in §18. Predict the new aggregation result and call count before executing, write the holdout test, reproduce in a fresh directory, and independently fix and explain a defect. If AI is used after the initial independent work, record the suggested change and review, inspect the diff, verify API claims against the actual release and rerun the independent tests. Do not use AI to supply the final defense or fabricate evidence. The reviewer should be able to reproduce the result using your instructions without guessing or accessing confidential state.

## 10. Troubleshooting and next action

| Symptom | First checks |
|---|---|
| Wrong runtime or missing dependency | Exact selected executable, build, startup flags and vetted test-runner availability |
| No events | Target code identity, event scope, callback signature, tool ownership and required capability |
| Incorrect result or surviving mutation | Independent oracle, boundary cases and assertion strength; repair implementation/test honestly |
| Import mismatch | Trusted fixture origin, script directory and fresh process versus same-process cache |
| Memory remains high | Object ownership, traced versus resident memory, allocator reservation and measurement boundary |
| Timing differs | Warm-up, mode order, setup/cleanup scope, raw samples, event set and workload equivalence |
| Unsupported attach/build | Record explicit not-run or blocked reason; do not bypass protections |
| Reproduction fails | Revision, interpreter, exact command, run directory, dependency and evidence completeness |

Start by reading the [project specification](01-bytecode-and-runtime-profiling-lab.md), checking prerequisites and preparing the scratch repository. Proceed through the 24 steps, then submit all eight gates and the independent defense for review. The module-level README, completion gate and practice questions are later scheduled curriculum files; consult them when available rather than assuming that they have been completed. This project navigator does not authorize advancement or certify learner mastery.
