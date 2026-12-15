# Module 27 — CPython Internals and Runtime Behaviour

| Curriculum identity | Value |
|---|---|
| Discipline | `02-Python Programming & DSA/` |
| Stage | `01-Programming & Computational Thinking/` |
| Category | `C07-Advanced Python Language and Runtime Engineering/` |
| Module | `27-CPython-Internals-and-Runtime-Behaviour/` |
| Location | `README.md` (module root, not `Projects/README.md`) |
| Scheduled position | Category 42/44; module 15/17 |
| Instructional baseline | Conventional CPython 3.13; prior examples and pilot executed on 3.13.5, Linux x86-64 |
| Roadmap workload | 30–48 hours including the project (planning estimate, not a completion deadline) |
| Module outcome | Reproducible versioned bytecode, traceback and instrumentation investigation, with a clear separation of guarantees from observations |

## 1. Start here — purpose and learning outcomes

This module develops interpreter and runtime investigation skills after the modern language compatibility and metaprogramming modules. You already need to know how to write, test and organize ordinary Python programs. Here the question changes: **how does the selected implementation actually execute a correct or failing program, and what evidence justifies a change to it?** The answer may involve compilation, bytecode, the evaluation loop, an import, allocator behavior, thread synchronization, or the observer itself.

For example, suppose a synthetic model preprocessing service is slow at startup and retains objects after failed batches. Do not conclude that a different interpreter, JIT or allocator is required. First establish the interpreter and dependency environment, inspect the failing program, reproduce the error, test a small hypothesis and record what the selected tool measured. The module's integrated project uses this approach. It is a local reproducible engineering exercise, not a custom interpreter, production debugging authorization or model-serving deployment.

After completing the lessons, project and independent assessment, you should be able to:

- Trace trusted Python source through parsing, AST, symbol/scope analysis, compiler output, code objects and runtime execution; distinguish bytecode from native CPU instructions.
- Interpret actual disassembly, instruction operands and stack effects; relate function calls, frames, exception propagation and suspension to runtime state.
- Explain specialization and optional JIT compilation without treating an opcode observation as a performance measurement.
- Investigate import discovery, loaders, module specs and caching, and diagnose the actual runtime/environment rather than modifying search paths blindly.
- Explain allocator reuse and object lifetime; distinguish shallow size, traced allocations, resident process memory and measurement overhead.
- Distinguish threads, the GIL, optional free threading, per-interpreter GIL, subinterpreters and OS processes; protect application invariants independently of interpreter synchronization.
- Select and safely operate local debugging, tracing, monitoring and profiling mechanisms with bounded observation and explicit cleanup.
- Distinguish language guarantees, implementation observations, build configuration and live capability; validate a proposed runtime and dependency choice with evidence.
- Reproduce a controlled experiment, independently correct a failure, explain limitations and defend the result without relying on AI-generated claims.

### Scope boundaries

Core literacy includes the source-to-execution model, disassembly interpretation, safe environment inspection, import diagnosis, memory measurement distinctions, portable semantics and local failure investigation. Specialist depth includes the compiler and evaluation-loop internals, adaptive instruction mechanisms, allocator geometry, free-threaded synchronization, subinterpreters, optional JIT and debug builds, low-level instrumentation and attach architecture. Study all numbered lessons to their stated depth. Optional binaries or platform capabilities are not prerequisites for ordinary baseline experiments; unavailable optional execution is not a passed test. Core conceptual knowledge and mandatory project evidence cannot be waived by calling them specialist.

Use earlier modules for general concurrency, memory profiling, packaging, AST transformation and secure design; this module studies their runtime mechanisms and investigation. It does not replace operating-systems study, native compiler engineering, production SRE, ML training, or DSA correctness and complexity.

## 2. Prerequisites and readiness

The category roadmap §4.3 names Modules 08, 09, 13, 19, 21, 24, 26 and computer/OS foundations. The individual lesson entries add targeted dependencies. Before beginning, attempt the following readiness checks without consulting a solution. If a check fails, revisit its owning curriculum material; do not mark the prerequisite complete merely because it appears in a roadmap.

| Prior knowledge | Readiness check |
|---|---|
| Computer and OS foundations | Explain source vs machine instruction, CPU execution, process vs thread, address space, memory hierarchy and resident memory. Identify an owned process and a scratch directory. |
| Modules 03 and 04 | Predict a branch and loop result, trace function arguments/returns and explain lexical scope. |
| Modules 06 and 09 | Reproduce a controlled exception; follow a traceback; write a negative regression test and use a local debugger. |
| Module 08 | Identify the chosen executable, environment, module and package import path. Explain package vs module. |
| Module 13 | Explain identity vs equality, strong references, object cycles, context-manager cleanup and a synchronized invariant. |
| Modules 16, 17 and 18 | Explain explicit plugin registration, trusted input/import boundaries, secret handling and structured configuration/logging. |
| Module 19 | Explain concurrency vs parallelism, GIL limitations, locks and the difference between free threading and process parallelism. |
| Module 21 | Choose timing vs call profiling vs memory tracing; identify warm-up, overhead, independent result oracles and native-code boundaries. |
| Module 24 | Use the supported runtime/library compatibility matrix; distinguish syntax compatibility, build/ABI, dependency resolution and verified execution. |
| Module 26 | Parse fixed trusted source with AST, use safe introspection and explicit registries, and explain why untrusted dynamic execution is excluded. |

The detailed module-specific prerequisites below determine when to remediate. In particular, 27.11 depends on 27.01–10, and 27.12 depends on 27.05–11; they are not early shortcuts. Verify preceding competencies separately from document availability.

## 3. Complete original module tree

```text
27-CPython-Internals-and-Runtime-Behaviour/
├── SC01-Compilation-Bytecode-and-Interpreter-Execution/
│   ├── 01-source-to-bytecode-pipeline.md
│   ├── 02-reading-bytecode-with-dis.md
│   ├── 03-frames-call-stack-and-the-evaluation-loop.md
│   └── 07-specializing-interpreter-and-jit.md
├── SC02-Import-System-and-Runtime-Introspection/
│   ├── 04-import-system-finders-loaders-and-sys-modules.md
│   └── 08-sys-os-and-runtime-introspection.md
├── SC03-Memory-Allocation-GIL-and-Subinterpreters/
│   ├── 05-memory-allocator-and-small-object-optimizations.md
│   └── 06-gil-internals-and-subinterpreters.md
├── SC04-Runtime-Debugging-Monitoring-and-Tracing/
│   ├── 09-post-mortem-and-remote-attach-debugging.md
│   └── 10-sys-monitoring-and-tracing-hooks.md
├── SC05-Implementation-Guarantees-and-Version-Specific-Builds/
│   ├── 11-cpython-vs-language-guarantees-and-other-implementations.md
│   └── 12-version-specific-runtime-features-and-optional-builds.md
├── Projects/
│   ├── 01-bytecode-and-runtime-profiling-lab.md
│   └── README.md
├── README.md
├── completion-gate.md
├── practice-questions.md
└── roadmap-CPython-Internals-and-Runtime-Behaviour.md
```

This is the original tree from `Python_Programming_&_DSA.md`, including the original module-level roadmap filename. The active sequential delivery prompt schedules 17 files; the original tree contains 18 Markdown filenames including that additional roadmap. Do not delete, rename or silently add it to the active schedule. Consult the supplied `C07-Advanced Python Language and Runtime Engineering.md`, §4.3 and §5.3, for the detailed proposed roadmap until the separate module roadmap is supplied/authorized. It is an attached reference, not a presumed local relative file. The module-root README is different from the project README.

## 4. Learning sequence and navigation

**Study order and document-generation order are different.** The category roadmap §4.3 specifies numbered lesson order (01 through 12); the generation prompt §6.2 schedules files by subcategory tree, including 07 before 04 and 08 before 05. Follow the numbered study sequence below for dependency-aware learning. Keep the original folders and filenames unchanged. Use the project once the relevant knowledge is established. The grouping by subcategory is a navigation view, not an additional module or second set of exercises. The existing project README labels its lesson map as subcategory study order; use that map for project navigation and the category roadmap’s numerical order for initial study. The existing project README is not changed here.

| Study order | Lesson | Depth (roadmap) | Prerequisites (roadmap) |
|---:|---|---|---|
| 01 | [Source-to-bytecode pipeline](SC01-Compilation-Bytecode-and-Interpreter-Execution/01-source-to-bytecode-pipeline.md) | Core conceptual; compiler internals specialist | 26.08 AST; 08 module execution; instruction cycles |
| 02 | [Reading bytecode with dis](SC01-Compilation-Bytecode-and-Interpreter-Execution/02-reading-bytecode-with-dis.md) | Core investigative | 27.01; 03 control flow; 04 functions |
| 03 | [Frames, call stack and evaluation loop](SC01-Compilation-Bytecode-and-Interpreter-Execution/03-frames-call-stack-and-the-evaluation-loop.md) | Core conceptual; evaluation loop specialist | 04 calls; 06 tracebacks; 13 lifecycle; 27.01–02 |
| 04 | [Import system, finders, loaders and sys.modules](SC02-Import-System-and-Runtime-Introspection/04-import-system-finders-loaders-and-sys-modules.md) | Core conceptual; internals extension | 08 import paths; 16 plugins; 17 trust boundaries |
| 05 | [Memory allocator and small-object optimizations](SC03-Memory-Allocation-GIL-and-Subinterpreters/05-memory-allocator-and-small-object-optimizations.md) | Specialist; core measurement distinctions | 13 lifecycle; 21 memory profiling; OS memory hierarchy |
| 06 | [GIL internals and subinterpreters](SC03-Memory-Allocation-GIL-and-Subinterpreters/06-gil-internals-and-subinterpreters.md) | Specialist | 19 workload/GIL; 21 native boundary; 13 thread-safe state |
| 07 | [Specializing interpreter and JIT](SC01-Compilation-Bytecode-and-Interpreter-Execution/07-specializing-interpreter-and-jit.md) | Specialist awareness | 27.01–03; 21 profiling/baselines |
| 08 | [sys, os and runtime introspection](SC02-Import-System-and-Runtime-Introspection/08-sys-os-and-runtime-introspection.md) | Core | 08 environment; 18 config/logging; 24.05 |
| 09 | [Post-mortem and remote-attach debugging](SC04-Runtime-Debugging-Monitoring-and-Tracing/09-post-mortem-and-remote-attach-debugging.md) | Core local debugging; specialist attach awareness | 09 debugging/tracebacks; 17 secret handling; 27.03 |
| 10 | [sys.monitoring and tracing hooks](SC04-Runtime-Debugging-Monitoring-and-Tracing/10-sys-monitoring-and-tracing-hooks.md) | Specialist | 27.02–03; 09 tests; 21 profiling |
| 11 | [CPython vs language guarantees and other implementations](SC05-Implementation-Guarantees-and-Version-Specific-Builds/11-cpython-vs-language-guarantees-and-other-implementations.md) | Core | 13 object protocols; 24 compatibility; 27.01–10 |
| 12 | [Version-specific runtime features and optional builds](SC05-Implementation-Guarantees-and-Version-Specific-Builds/12-version-specific-runtime-features-and-optional-builds.md) | Specialist | 24 matrix; 19 free threading; 27.05–11 |

### Purpose of each original subcategory

| Directory | Investigation focus |
|---|---|
| `SC01-Compilation-Bytecode-and-Interpreter-Execution/` | Representations of source, code objects, bytecode, execution frames and specialization; return to 27.07 after 27.06 in numbered study order. |
| `SC02-Import-System-and-Runtime-Introspection/` | Trusted import resolution and runtime configuration: know what code and runtime actually execute. |
| `SC03-Memory-Allocation-GIL-and-Subinterpreters/` | Object allocation/lifetime, allocator retention, interpreter and thread synchronization, process-level resource boundaries. |
| `SC04-Runtime-Debugging-Monitoring-and-Tracing/` | Select the least intrusive useful diagnostic, record actual events, remove owned observers and protect execution state. |
| `SC05-Implementation-Guarantees-and-Version-Specific-Builds/` | Classify semantics vs implementation, compare documented and tested capabilities, make a justified runtime choice. |
| `Projects/` | Integrated practical investigation; the brief defines contracts and acceptance, the project README provides orientation and reproduction commands. |
| Module root | Orientation, independent practice questions, competency gate and the original roadmap reference. |

### Supporting file navigation and purpose

| File | Role |
|---|---|
| [Projects/README.md](Projects/README.md) | Begin project orientation, review requirements, setup, run/test commands, safety and evidence locations. |
| [Projects/01-bytecode-and-runtime-profiling-lab.md](Projects/01-bytecode-and-runtime-profiling-lab.md) | Complete specification, 24-step investigation workflow, 24 required test scenarios, 11 functional requirements and M27-A1–A8. |
| `README.md` | This module overview and route through all lessons, practical work and assessment. |
| [completion-gate.md](completion-gate.md) **(scheduled, not yet supplied)** | Competency-verification criteria, evidence, remediation and final independent defense; position 43/44. |
| [practice-questions.md](practice-questions.md) **(scheduled, not yet supplied)** | Closed-notes conceptual and practical assessment, predicted vs observed results and correction; position 44/44. |
| `roadmap-CPython-Internals-and-Runtime-Behaviour.md` **(original tree, outside active delivery schedule)** | Detailed module planning and progress/verification reference. Use supplied category roadmap §§4.3, 5.3, 6 until this separate file is available. |

The two assessment links are exact intended relative locations; they will become navigable when those scheduled files are generated and placed alongside this README. Do not treat an absent assessment document as a completed gate. Keep the file in its original module root for the links to resolve; opening a detached download alone cannot resolve sibling files.

### File-generation inventory (not study order)

| Category position | Module position | Original relative path | Document availability at this delivery |
|---:|---:|---|---|
| 28 | 01/17 | [`SC01-Compilation-Bytecode-and-Interpreter-Execution/01-source-to-bytecode-pipeline.md`](SC01-Compilation-Bytecode-and-Interpreter-Execution/01-source-to-bytecode-pipeline.md) | Available lesson/project candidate |
| 29 | 02/17 | [`SC01-Compilation-Bytecode-and-Interpreter-Execution/02-reading-bytecode-with-dis.md`](SC01-Compilation-Bytecode-and-Interpreter-Execution/02-reading-bytecode-with-dis.md) | Available lesson/project candidate |
| 30 | 03/17 | [`SC01-Compilation-Bytecode-and-Interpreter-Execution/03-frames-call-stack-and-the-evaluation-loop.md`](SC01-Compilation-Bytecode-and-Interpreter-Execution/03-frames-call-stack-and-the-evaluation-loop.md) | Available lesson/project candidate |
| 31 | 04/17 | [`SC01-Compilation-Bytecode-and-Interpreter-Execution/07-specializing-interpreter-and-jit.md`](SC01-Compilation-Bytecode-and-Interpreter-Execution/07-specializing-interpreter-and-jit.md) | Available lesson/project candidate |
| 32 | 05/17 | [`SC02-Import-System-and-Runtime-Introspection/04-import-system-finders-loaders-and-sys-modules.md`](SC02-Import-System-and-Runtime-Introspection/04-import-system-finders-loaders-and-sys-modules.md) | Available lesson/project candidate |
| 33 | 06/17 | [`SC02-Import-System-and-Runtime-Introspection/08-sys-os-and-runtime-introspection.md`](SC02-Import-System-and-Runtime-Introspection/08-sys-os-and-runtime-introspection.md) | Available lesson/project candidate |
| 34 | 07/17 | [`SC03-Memory-Allocation-GIL-and-Subinterpreters/05-memory-allocator-and-small-object-optimizations.md`](SC03-Memory-Allocation-GIL-and-Subinterpreters/05-memory-allocator-and-small-object-optimizations.md) | Available lesson/project candidate |
| 35 | 08/17 | [`SC03-Memory-Allocation-GIL-and-Subinterpreters/06-gil-internals-and-subinterpreters.md`](SC03-Memory-Allocation-GIL-and-Subinterpreters/06-gil-internals-and-subinterpreters.md) | Available lesson/project candidate |
| 36 | 09/17 | [`SC04-Runtime-Debugging-Monitoring-and-Tracing/09-post-mortem-and-remote-attach-debugging.md`](SC04-Runtime-Debugging-Monitoring-and-Tracing/09-post-mortem-and-remote-attach-debugging.md) | Available lesson/project candidate |
| 37 | 10/17 | [`SC04-Runtime-Debugging-Monitoring-and-Tracing/10-sys-monitoring-and-tracing-hooks.md`](SC04-Runtime-Debugging-Monitoring-and-Tracing/10-sys-monitoring-and-tracing-hooks.md) | Available lesson/project candidate |
| 38 | 11/17 | [`SC05-Implementation-Guarantees-and-Version-Specific-Builds/11-cpython-vs-language-guarantees-and-other-implementations.md`](SC05-Implementation-Guarantees-and-Version-Specific-Builds/11-cpython-vs-language-guarantees-and-other-implementations.md) | Available lesson/project candidate |
| 39 | 12/17 | [`SC05-Implementation-Guarantees-and-Version-Specific-Builds/12-version-specific-runtime-features-and-optional-builds.md`](SC05-Implementation-Guarantees-and-Version-Specific-Builds/12-version-specific-runtime-features-and-optional-builds.md) | Available lesson/project candidate |
| 40 | 13/17 | [`Projects/01-bytecode-and-runtime-profiling-lab.md`](Projects/01-bytecode-and-runtime-profiling-lab.md) | Available lesson/project candidate |
| 41 | 14/17 | [`Projects/README.md`](Projects/README.md) | Available lesson/project candidate |
| 42 | 15/17 | `README.md` | This orientation |
| 43 | 16/17 | `completion-gate.md` | Scheduled; not yet supplied |
| 44 | 17/17 | `practice-questions.md` | Scheduled; not yet supplied |


## 5. Environment, tools and dependencies

| Requirement | Baseline and limitations |
|---|---|
| Python | CPython 3.13 conventional build; exact patch version matters for implementation observations. Prior author-side examples/pilot were executed on CPython 3.13.5 only. |
| OS | Local Linux, macOS or Windows with a trusted CPython executable, writable owned scratch space and appropriate permissions; only Linux x86-64 has been exercised for this module. Platform-specific APIs/attachment/metrics may differ. |
| Hardware | Ordinary CPU-based computer sufficient for bounded synthetic examples; no GPU, network, cloud or production service required. Use actual workload bounds in lessons and project. Do not increase limits to force an observation. |
| Tools | Terminal, editor, local test runner, trusted source version/digest mechanism and official documentation. Optional debugger or source checkout only if approved and needed. |
| Dependencies | Standard library for the lessons and baseline project mechanisms; use standard-library `unittest` or vetted installed `pytest` for the project as specified. No mandatory package installation or CPython source compilation. |
| Optional variants | Separate trusted Python release, PyPy, free-threaded, debug or JIT-enabled build only if actually available; record unsupported/not run rather than inventing results. Native extension compatibility requires separate checks. |

Use the intended executable, not a guessed shell alias. A fresh disposable environment is preferable; keep the scratch workspace separate from the curriculum repository. For test runner instructions follow the project README; use `python -m pip` only when needed for an approved dependency or environment diagnostic, and verify the selected interpreter first. Never install an unknown package merely to make a probe pass.

Minimal preflight (the `python` command stands for the selected executable):

```bash
python --version
python -I -S -B -c "import sys, sysconfig; print(sys.implementation.name, sys.version_info[:3], sysconfig.get_config_var('Py_GIL_DISABLED'), hasattr(sys, 'monitoring'))"
```

Record implementation, version, flag value (possibly `None`) and namespace presence. This is not a full diagnostic report, and namespace presence does not prove event delivery or tool ownership. `-I` isolates selected startup influences, `-S` omits site initialization and `-B` suppresses automatic bytecode-cache writes. None of them is a security sandbox. Use the intended startup flags for each experiment; do not assume startup configurations are different compiled builds. Record all flags; run from a trusted workspace and use the lesson-specific invocation for experiments that intentionally need fixture imports. The no-site preflight is not a command for loading arbitrary project modules.

| Investigation | Relevant standard-library interfaces |
|---|---|
| Compilation/disassembly | `ast`, `tokenize`, `symtable`, `compile`, `types`, `dis`, `inspect` |
| Frames and failures | `inspect`, `sys`, `traceback`, `weakref`, `gc`, `pdb`, `asyncio` |
| Imports/environment | `importlib`, `importlib.metadata`, `sys`, `os`, `platform`, `sysconfig`, `pathlib`, `venv` |
| Allocation and runtime measurement | `gc`, `weakref`, `tracemalloc`, `sys.getsizeof`, `time`, `timeit`, `statistics`; platform-specific process-memory observations only when supported |
| Concurrency and isolation | `threading`, `multiprocessing`, `concurrent.futures`, `subprocess`; optional `concurrent.interpreters` on compatible Python 3.14+ |
| Runtime observation | `sys.settrace`, `sys.setprofile`, `sys.monitoring`, `cProfile`, `pstats`, `faulthandler` |
| Evidence and tests | `json`, `pathlib`, `contextlib`, `unittest`; optional vetted pytest |

### Feature availability — don't confuse a version with an installed capability

- The baseline uses conventional CPython 3.13. Python 3.13 has experimental optional free-threaded builds; the actual build and live GIL status are separate checks. Do not infer speedup or extension compatibility from either.
- Specialization is observable through version-appropriate `dis` APIs on the baseline; JIT compilation is an optional, build-specific mechanism, not established by warmed bytecode or a missing/present observation API alone.
- Python 3.14 adds the public multiple-interpreter module and PID-attach debugger option; actual operation depends on build, runtime, platform, ownership/permission and dependencies. Earlier per-interpreter GIL support is not the same as the later public API. Subinterpreters are not security sandboxes.
- Monitoring is available on supported CPython versions from 3.12. In the 3.13 baseline, release of a tool ID alone is insufficient: disable owned global/local event masks, unregister callbacks and release the ID. Follow 27.10 for the version-specific lifecycle.
- Baseline demonstrations and the project pilot were conducted on conventional 3.13.5. Other versions, optional builds, alternative interpreters and actual debugger attachment were not independently executed. The legacy opcode callback probe in 27.10 did not receive expected events in the local runtime; do not substitute monitoring instruction events as proof of legacy tracing success. Reproduce and record your own result.

For detailed release matrices, PEPs, feature probes, ABI requirements and implementation-specific limits, consult 27.06, 27.07, 27.09–12. Do not treat this orientation as a release policy for a production application.

## 6. Study and practical engineering method

For each numbered lesson, use its own theory, guided demonstration, independent exercises, assessment and evidence gate. Do not merely read or copy code.

1. State the problem and predict what should happen before running any demonstration. Draw the relevant mechanism at the abstraction level requested.
2. Execute the trusted example with the selected interpreter; record actual output or the exact blocker. Separate source-level semantics from bytecode or build-specific output.
3. Modify a small input or failure condition and derive an independent expected result. Use tests to verify normal, invalid and boundary cases. Do not assert arbitrary opcode names, exact memory totals or latency as portable correctness conditions.
4. Complete independent exercises without first requesting a full solution. Inspect the test suite; deliberately introduce an appropriate small defect in your own scratch code and verify detection, then restore and rerun. Keep the original learner source and actual outputs intact.
5. Review cleanup and privacy on normal and exceptional paths. Record the exact runtime, source revision, commands, inputs, oracle, output, limitations and correction. Reattempt weak areas before proceeding.

| Lesson | Required theoretical understanding | Practical evidence to retain | Initial learner state |
|---|---|---|---|
| 27.01 | Distinguish source, tokens, AST, symbols, code objects and native instructions; separate compile-time and execution failure. | Trusted source compilation, actual AST/code metadata, independent static-checker exercise. | Not assessed |
| 27.02 | Interpret offsets, operands, caches, jumps, stack effects and source mapping without assuming stable opcodes. | Actual disassembly and control-flow reasoning, semantic tests and a bounded inspection exercise. | Not assessed |
| 27.03 | Separate logical call stack, frame state, evaluation stack, exception unwinding and generator/coroutine suspension. | Frame and traceback observations, cleanup experiment, independent failure diagnosis. | Not assessed |
| 27.04 | Trace discovery, spec, creation, execution, cache and binding; explain partial initialization and stale references. | Trusted import fixture, circular failure and correction, cache and origin evidence. | Not assessed |
| 27.05 | Distinguish references, allocator domains, pools, arenas, caching, tracing and RSS. | Bounded object retention experiment, shallow/traced/process measurements and cleanup tests. | Not assessed |
| 27.06 | Separate thread state, GIL, free threading, per-interpreter GIL, shared process resources and process isolation. | Deterministic lost-update and lock correction; runtime capability matrix and documented optional experiments. | Not assessed |
| 27.07 | Explain adaptive instructions, guards, fallback and optional native-code generation; distinguish observation from speedup. | Actual cold/warm disassembly and bounded correctness-first benchmark. | Not assessed |
| 27.08 | Identify interpreter, version, build, runtime capabilities, OS, CPU and import environment; protect sensitive fields. | Allowlisted diagnostic JSON, dependency metadata and version-aware checks. | Not assessed |
| 27.09 | Select traceback, post-mortem, live debugging or authorized attachment; explain side effects and limits. | Synthetic failure, local debugger session, regression test and traceback cleanup; optional attach only if supported. | Not assessed |
| 27.10 | Compare trace/profile hooks and monitoring events, scope, ownership, cleanup and overhead. | Actual selected events, success/failure cleanup, profile counts and timing; record unresolved legacy opcode delivery. | Not assessed |
| 27.11 | Separate language semantics from implementation-specific caching, GC, bytecode, GIL and native compatibility. | Portable semantic tests, capability-based diagnostics, alternative-runtime rows labeled by evidence. | Not assessed |
| 27.12 | Distinguish version, compiled build, startup flags, live state and dependency compatibility. | Build-aware capability report, supported fallback, correctness tests and runtime-selection ADR. | Not assessed |

The table is a navigation summary, not a replacement for each lesson's exercise and mastery requirements. A guided repetition is not evidence of independent competence.

### Study effort and order

The roadmap proposes 30–48 hours inclusive of the integrated project. The individual lesson time suggestions (and the project estimate of 12–18 hours) are more generous and include independent practice or extra remediation. They are not additive constraints that must fit the roadmap estimate. Plan by competency rather than rushing. A reasonable initial allocation within the roadmap estimate is 5–8 hours for 01–03, 6–9 for 04–08, 5–8 for 09–12, 12–18 for the project, and 2–5 for review and defense (30–48 total). This is a planning suggestion, not an approved per-lesson time limit. Extend it when exercises, remediation, source reading, optional environments or independent reproduction require more time.

## 7. Integrated project — Bytecode and Runtime Profiling Lab

Read the [project navigator](Projects/README.md), then the [complete specification](Projects/01-bytecode-and-runtime-profiling-lab.md). Use the fixed trusted arithmetic and companion specimens; isolate the pure workload from runtime observers, correctness tests and evidence recording. The project is an investigation rather than an optimization contest. Preserve the original 24-step workflow and all 24 required test scenarios. A correct negative/inconclusive measurement is a valid outcome; a fabricated observation or broken result is not.

The project follows a practical pipeline: fingerprint runtime → establish independent oracle → inspect AST/code/bytecode → examine frames, import and memory → investigate concurrency/build capabilities → run local debugging and observers → profile/timing with independent results → verify tagged sources → reproduce and defend. Use the proposed scratch repository from the specification; do not create its implementation files in the curriculum tree. The author pilot is a representative verification of mechanisms, not a full solution or substitute for learner implementation.

| Original gate | Required evidence (summary; specification is authoritative) | Learner status |
|---|---|---|
| M27-A1 | Complete minimal runtime fingerprint and dependency versions; no secrets. | Not assessed |
| M27-A2 | Actual AST/code objects/bytecode and accurate annotations. | Not assessed |
| M27-A3 | Correct arithmetic/error results before and after warming; independent oracle/tests. | Not assessed |
| M27-A4 | Trusted frame/traceback and import investigation with cleanup. | Not assessed |
| M27-A5 | Monitoring/tracing removed or restored on success and exception; no unsupported remote action. | Not assessed |
| M27-A6 | Actual profile counts and controlled measurements, correctly labeled without universal speed claims. | Not assessed |
| M27-A7 | Tag-specific source register, authority classification and optional-build rows marked not run if unavailable. | Not assessed |
| M27-A8 | Independent explanation of bytecode vs native instructions and GIL vs isolation; changed-workload prediction and reproducible rerun. | Not assessed |

Keep the specified `environment.json`, `manifest.json`, AST/code metadata, cold/warm disassembly, frame/traceback, import, memory, concurrency, event/profile/timing evidence and actual test logs under the appropriate run directories. Keep `observations.md`, `source-register.md`, implementation reproduction README, mutation evidence and independent defense with the project. Refer to specification §5.2 for exact artifact names, and §17 for acceptance. Reproduce in a fresh process and have a second learner follow the documented procedure when available. A reference example passing is not completion of the learner's project.

## 8. Security, resource management and evidence integrity

Use only fixed trusted source, synthetic records and locally owned disposable processes. Never evaluate arbitrary external text, import an unknown plugin to inspect it, overwrite a live application's hooks, change platform protections to enable attachment or connect a debugger to an unauthorized service. Debuggers can evaluate code and expose runtime state; they are not read-only security controls. No unauthenticated debug network interface should be exposed. Use a local traceback or synthetic reproduction first. If optional attachment is unavailable or unauthorized, record it as not run and do not improvise a workaround.

- Scope diagnostics to allowlisted fields; avoid dumping environment variables, raw locals, real records, confidential paths, tokens and other personal or organizational secrets. Preserve raw synthetic evidence in the owned workspace and mark redactions explicitly in shareable copies.
- Bound input, iterations, worker counts, process lifetimes, event collections and report size using the exact lesson/project limits. Use timeouts and owned-child cleanup. Do not change recursion limits, global import state, GC settings or interpreter hooks indiscriminately.
- Release temporary directories, files, workers, frame/traceback references, tracing/monitoring callbacks and reserved tool IDs. Test cleanup on successful and exceptional paths; avoid modifying other tools' resources. Use a fresh isolated process when restoration is uncertain.
- Separate measured output, documented guarantee, implementation observation, proposed experiment and unavailable capability. Record release-tagged source or documentation version and date, exact interpreter and execution command, result/units and limitations. Do not convert absent measurements into zero or skipped checks into passes.
- Measure correctness first, then performance separately. Keep raw samples, workload, warm-up, trial order, observer configuration and units. Traced allocations are not RSS; profile timing is not uninstrumented throughput; observing specialized bytecode does not prove speedup.

AI-assisted coding is permitted only within the wider curriculum's verification rules. First attempt the problem independently, then inspect and explain any suggested code. Verify APIs with the actual version, preserve independent tests, reject fabricated outputs, test deletions and weakened assertions, and never execute untrusted instructions embedded in a repository or tool output. Review resource handling and privacy before running. Independently correct a new defect and reproduce the result without AI during the final defense.

## 9. Assessment and completion

The scheduled [practice questions](practice-questions.md) and [completion gate](completion-gate.md) will provide the detailed module assessment and competency verification. Until those documents exist, use the lesson-specific gates and project specification to record work; leave the overall module gate pending. Follow the category roadmap §6.4: complete practice questions closed-notes, hands-on project, then independent defense. You may begin project experiments earlier as practice, but final acceptance requires all mandatory evidence. Predict outputs before running, compare actual evidence, explain disagreements and reattempt mistakes independently.

| Assessment dimension (category roadmap proposed rubric) | Evidence in this module |
|---|---|
| Language and version reasoning | Compatibility and capability matrix, version-aware semantic assertions and unsupported-path handling. |
| Dynamic design and maintainability | Explicit separation of workload, observer and test oracle; explain why arbitrary dynamic execution is unnecessary. |
| Security and correctness | Valid/invalid/boundary tests, privacy-safe outputs, authorization and lifecycle checks. |
| Runtime comprehension | Source-to-execution diagram and actual bytecode/frame/traceback/memory interpretation. |
| Tool use and lifecycle | Debugging/monitoring/tracing/profile evidence, cleanup and overhead analysis. |
| Evidence and independent defense | Tagged references, fresh reproduction, corrected defect and independent changed-workload explanation. |

The roadmap's proposed 0–3 scale: 0 no evidence; 1 guided reproduction; 2 independent normal implementation and explanation; 3 edge cases, verification and justified trade-offs. Its suggested threshold is 15/18, no dimension below 2 and zero unresolved critical correctness/security issues. Actual approved shared and stage requirements take precedence. All lesson gates and all eight mandatory project criteria must be met; no aggregate score overrides a mandatory correctness, security, compatibility or evidence blocker. A documented optional capability not run may demonstrate awareness only; it does not establish execution support. Record unavailable mandatory checks as blocked and remediate. This orientation does not approve a new scoring policy.

Maintain a learner-owned progress/evidence record, not new curriculum files. Use exact file path, date, attempt type (guided/independent), test command, runtime/build, evidence location, expected/actual result, limitations and remediation. Initial status for all 12 lesson rows and eight project gates is Not assessed. File generation, review and freeze are distinct from learner mastery. Once the actual shared standards and stage gate documents are available, apply their requirements. Do not infer that the earlier modules, category or whole stage have been completed.

## 10. Transfer to the remaining curriculum and engineering disciplines

Module 27 is the final technical module within C07; it builds on Modules 24 (compatibility and migration) and 26 (introspection, AST and safe explicit design). Transfer its results back into Stage 1's original projects using the roadmap §6.3 reuse map; do not create duplicate projects. Relevant examples:

| Original stage project | Module 27 contribution |
|---|---|
| `01-personal-expense-ledger-cli/` | 27.08 minimal runtime diagnostics for reproducibility. |
| `02-log-investigation-and-reliability-cli/` | 27.03 and 27.09 traceback and synthetic failure reproduction. |
| `05-inventory-management-system/` | 27.11 portable object semantics and cleanup tests. |
| `07-concurrent-api-data-collector/` | 27.06 and 27.08 workload/runtime selection and fingerprint; correctness before performance. |
| `08-streaming-log-processing-toolkit/` | 27.05, 27.07 and 27.10 allocation vs RSS, justified instrumentation and measurements. |
| `09-plugin-based-task-execution-engine/` | 27.04 import origin, trusted handlers and registration lifecycle. |
| `10-production-python-application/` | Runtime compatibility evidence, local failure investigation and controlled performance reasoning across C07. |

Other stage projects use Module 24/26 concepts where appropriate; do not force CPython internals into them. The full stage-level transfer map remains in category roadmap §6.3. Use the existing original project directories and acceptance criteria.

The next stage in this discipline is `02-Data Structures & Algorithms/`. Runtime understanding helps explain measurement and memory behavior, but asymptotic complexity, algorithm correctness, data structure invariants and interview problem solving belong to that stage. Enter it only when the original stage-level completion requirements are satisfied. In later software engineering, data engineering, DevOps, ML/MLOps and AI engineering, apply these skills to dependency reproducibility, import/startup issues, worker synchronization, CPU preprocessing, memory retention, instrumentation overhead and compatibility evaluation. Never generalize local Python-bytecode results to GPU kernels, model-serving infrastructure or production performance without independent measurements and the appropriate system-level expertise.

## 11. Your next action

Read the prerequisites and start with [27.01](SC01-Compilation-Bytecode-and-Interpreter-Execution/01-source-to-bytecode-pipeline.md). Work through the numbered lesson map, preserving evidence and completing independent exercises. Use the project guide and specification when ready. Return to the assessment links when the scheduled documents are available. If any required reference, environment or evidence is missing, keep that check pending/blocked and document how it will be resolved before declaring mastery.
