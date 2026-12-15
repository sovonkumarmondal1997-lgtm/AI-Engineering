# Module 27 — Completion Gate: CPython Internals and Runtime Behaviour

> **Purpose:** Verify independent runtime-engineering competence, not lesson consumption or author-side file verification.  
> **Scope:** All twelve numbered lessons, the integrated Bytecode and Runtime Profiling Lab, practice questions, and independent technical defense.  
> **Instructional baseline:** Conventional CPython 3.13; record your exact patch version, implementation, build, OS, architecture and flags.  
> **Initial learner status:** Not assessed. The rubric and working record formats below are proposed operationalizations of the category roadmap; actual approved stage and shared standards take precedence.

## 1. Start here: what completion means

The [module orientation](README.md) describes the learning sequence and prerequisites. The [project guide](Projects/README.md) and [project specification](Projects/01-bytecode-and-runtime-profiling-lab.md) establish the implementation contract, 24 investigation steps, 24 test scenarios (T01–T24), evidence inventory and eight acceptance gates (M27-A1–A8). This file joins those obligations into one assessment decision. It does not replace their individual requirements.

You must demonstrate that you can explain how Python source becomes executing code, inspect actual runtime behavior, diagnose failure, choose appropriate observation mechanisms, control their side effects, distinguish guarantees from implementation-specific observations, and make a defensible runtime decision. The required integrated experiment is versioned, reproducible and based on synthetic data. Reading a lesson, running an author's demonstration, copying an implementation, producing a plausible listing, or passing a small subset of tests does not satisfy this gate. Neither file-generation progress nor a document review constitutes learner achievement.

### 1.1 Assessment sequence

1. Verify prior knowledge and the actual baseline environment. Identify the governing stage standards and any missing mandatory requirements.
2. Complete the numbered lessons in the roadmap's numerical learning sequence (01–12), including each lesson's own completion criteria, normal/negative cases and independent exercises. The generation order in the module README is a separate inventory, not a prerequisite order.
3. Complete [practice questions](practice-questions.md) closed-notes, predict before execution, compare against the answer guide after attempting, and independently correct errors. This link is a required curriculum destination; if the file is not yet available, mark this assessment pending, not waived. Project practice may begin earlier but final acceptance requires the questions and all mandatory evidence.
4. Independently implement the integrated project; complete the 24-step workflow and applicable tests. Keep optional unexecuted paths explicitly classified.
5. Assemble the evidence packet, perform safety and correctness reviews, reproduce a second fresh process run, and conduct an independent no-AI defense including a defect correction.
6. Evaluate all lesson gates, all eight project criteria, the six-dimension module rubric and vetoes; obtain reviewer acceptance and reconcile actual stage-level standards before progression.

## 2. Readiness and prerequisite verification

Use the existing prerequisite checks in the module README, not a self-declaration of completion. The category roadmap identifies computer/OS foundations and Modules 08, 09, 13, 19, 21, 24 and 26; targeted prior dependencies also include Modules 03, 04, 06, 16, 17 and 18. Module 24's compatibility matrix and Module 19's free-threading/concurrency knowledge are essential project prerequisites. Complete 27.05–11 and the other numbered lessons before final integrated assessment.

| Prior competence | Independent readiness task | Evidence / status |
|---|---|---|
| Computer systems and OS | Explain process, thread, address space, CPU instructions, memory hierarchy and resident memory; identify a disposable owned process. | Not assessed |
| Modules 03, 04, 06, 09 | Predict a loop/branch result, trace calls and lexical scope, reproduce a controlled exception, write an independent negative test and inspect the failure locally. | Not assessed |
| Module 08 | Identify the selected interpreter, virtual environment and trusted package origin. | Not assessed |
| Module 13 | Explain identity/equality, reference lifetime, cycles, explicit cleanup and a shared-state invariant. | Not assessed |
| Modules 16, 17, 18 | Explain explicit registries, trusted input/import boundaries, secret protection and structured configuration/logging. | Not assessed |
| Module 19 | Distinguish concurrency/parallelism, GIL-enabled and free-threaded execution, locks and separate processes. | Not assessed |
| Module 21 | Choose timing, call profiling or allocation measurement; identify warm-up, independent oracles, observer effects and native boundaries. | Not assessed |
| Module 24 | Use the support matrix; distinguish syntax, runtime API, ABI, dependency metadata and actually verified execution. | Not assessed |
| Module 26 | Inspect a fixed AST safely; explain explicit registry choices and why arbitrary code generation/execution is unnecessary here. | Not assessed |

Record actual prerequisite evidence and remediate in the owning module; do not re-teach it here. If an approved prior gate is required but unavailable, its status is blocked or pending verification. A diagnostic can demonstrate a skill without certifying the entire earlier module.

## 3. Assessment conditions and required environment

Use a separate scratch repository with trusted, fixed source, synthetic inputs, local temporary directories, bounded iterations, and owned processes only. Follow the project resource limits and command contract. Standard-library tools suffice for the baseline; use unittest or the project-approved pytest environment. No external service, model, GPU, production dataset, new native extension or custom interpreter build is required. Select a conventional CPython 3.13 interpreter for required baseline observations; if your environment cannot support a required check, obtain an appropriate environment or record a blocker. Never relax platform protections to pass a gate.

In your evidence record distinguish the interpreter's exact implementation and version, compiled configuration, startup flags, discovered API, live enablement, actual operation, correctness and measured performance. A version number or an import alone does not establish compatibility. Use the project's commands from the implementation directory after you have implemented the required files; use fresh run IDs, not existing evidence folders:

```sh
python --version
python -B -m unittest discover -s tests -v
python -B observe.py --run-id run-a --experiment all --count 1000
python -B observe.py --run-id run-b --experiment all --count 1000
```

If selecting pytest, follow the existing project guide (`python -B -m pytest -q`). Use new run IDs on reassessment. The commands using `observe.py` are implementation targets, not commands guaranteed to succeed merely because this curriculum exists. Never run interactive debugging as part of `all`. Run the local debugger exercise separately under the specified supervisor. Use the actual local executable; `python` is shorthand for the selected interpreter, not a requirement that the command alias exist on every OS.

**Assessment conditions:** first independent implementation and first three holdout predictions without AI; closed-notes practice and defense; retain prediction before execution; no inspecting answer guides until after the attempt; normal, invalid, boundary, exception and cleanup cases; independent expected results rather than the system under test as its own oracle; code review and mutation testing; separate measured and theoretical evidence. Documentation may be consulted during ordinary implementation and source verification, not used to outsource the final explanation. Review any AI-suggested changes as described in §9.

## 4. Mandatory lesson-level theory and practical competencies

The following matrix is a module-level evidence index. It summarizes each numbered lesson's completion section; it does **not** reduce the underlying exercises or required checks. For each row, open the lesson's completion gate, attach its individual evidence and verify each required item independently. Optional environments remain explicit, scoped exceptions only. The row may be marked passed only when the lesson's entire applicable gate is met. Use the lesson-local 0–2 rubric where present: 0 absent/incorrect, 1 guided or incomplete, 2 independent and verified; require 2 for every applicable mandatory criterion. For Lesson 01 use its complete checklist. All twelve rows begin Not assessed.

| Lesson / source | Required theory and reasoning | Minimum evidence index (consult full local gate) |
|---|---|---|
| [27.01 — Source-to-bytecode pipeline](SC01-Compilation-Bytecode-and-Interpreter-Execution/01-source-to-bytecode-pipeline.md) | Encoding/tokenization, AST, symbol table, compiler, code object, evaluation, compile modes and failure stages; cache validity and portability. | Annotated actual tokens/AST/symbol table/code/disassembly; normal and negative examples; compile modes/options; static checker and triage exercise, holdout and mutation; independent correction; environment/source/cleanup record. |
| [27.02 — Reading bytecode with dis](SC01-Compilation-Bytecode-and-Interpreter-Execution/02-reading-bytecode-with-dis.md) | Opcode/argument/offset, stack effects, source mapping, branch/loop/exception paths, caches, specialized instructions and version variability. | Three input types and primary APIs; annotated D01/D03, D05 stack trace, D06/D07 flow and Exercise B graph; D04/D08 failure explanation; cold/warm/mixed actual listings; Exercises A–D, negative/holdout tests, mutant and independent explanation. |
| [27.03 — Frames, call stack and evaluation loop](SC01-Compilation-Bytecode-and-Interpreter-Execution/03-frames-call-stack-and-the-evaluation-loop.md) | Code vs frame, internal vs Python-visible state, namespaces, call/evaluation/native stacks, exception unwinding, generators/coroutines, retention. | D01–D11 actual observations and explanations; release-specific source note and frame diagram; guided tests and restored mutation; Exercises A–D, failure and cleanup; independent holdout/debugging defense, no raw frame retention. |
| [27.04 — Import system](SC02-Import-System-and-Runtime-Introspection/04-import-system-finders-loaders-and-sys-modules.md) | Cache → discovery → spec → creation → execution → binding; finder and loader roles, partial initialization, circular imports, invalidation, reload/stale references and trust. | D02/D03/D08 annotated; D04/D06 failure/cache evidence; Exercises 2–4 plus all required practice; fixture origin/identity, controlled failure, negative cases, fresh-process comparison, guided tests/mutation/holdout and safe explicit registry reasoning. |
| [27.05 — Memory allocator](SC03-Memory-Allocation-GIL-and-Subinterpreters/05-memory-allocator-and-small-object-optimizations.md) | Allocator domains, size classes/pools/arenas, reference/cycle lifetime, reuse, interning, free lists, immortality and measurement scopes. | Allocation diagram and rounding calculation; D05 modified independently; weakref/alias/identity observations; shallow, traced current/peak and RSS distinctions; bounded lab, seven test methods, independent boundary case, mutation/restore and exercises; allocator status scoped to build. |
| [27.06 — GIL and subinterpreters](SC03-Memory-Allocation-GIL-and-Subinterpreters/06-gil-internals-and-subinterpreters.md) | Thread/interpreter state, synchronization, scheduling and native extension boundaries; optional free threading vs per-interpreter GIL vs processes; sharing/serialization and isolation. | D01 build/live GIL record, D02–D10 actual or explicit optional skip; deterministic race and lock invariant; Exercise A and remaining independent deliverables; bounded protocol, version/extension compatibility matrix, workload/overhead evidence and selection ADR; mutation/holdout and independent defense. |
| [27.07 — Specializing interpreter and JIT](SC01-Compilation-Bytecode-and-Interpreter-Execution/07-specializing-interpreter-and-jit.md) | Adaptive dispatch, guards, cache invalidation/fallback; bytecode specialization vs native JIT; build/enablement/activation states. | Actual cold/warm/type-changing listings; D04/D05 semantic and D06 mutation/cache reasoning; JIT capability report; independent timing oracle/raw samples; four guided tests, mutation/restore, E01–E04 and closed-notes defense. |
| [27.08 — Runtime introspection](SC02-Import-System-and-Runtime-Introspection/08-sys-os-and-runtime-introspection.md) | `sys`, `os`, `platform`, `sysconfig`, prefixes, search paths, flags, configuration, resources, ABI and runtime capabilities. | D01–D10 predictions/results; G1–G8 guided tests, schema/secret-marker evidence and mutation; E01–E04 independent contracts and tests; compatibility matrix distinguishes actual/documented/simulated/unavailable; independent negative retest. |
| [27.09 — Post-mortem and remote attach](SC04-Runtime-Debugging-Monitoring-and-Tracing/09-post-mortem-and-remote-attach-debugging.md) | Failure taxonomy, traceback/frame chain, local debugger, async/worker failures, attachment permission/version boundaries, privacy and observer effects. | D01–D08 plus D02B/D08B bounded commands/transcripts; D02 original cause, D03 release, D04–D06 cleanup, D07 capability; original failure/regression, mutation/restore, independent holdout/exercises; optional attach status and no unsupported action. |
| [27.10 — Monitoring and tracing hooks](SC04-Runtime-Debugging-Monitoring-and-Tracing/10-sys-monitoring-and-tracing-hooks.md) | Trace vs profile vs monitoring; event contracts, thread scope, code filters, generator/branch semantics, callback registration/ownership, cleanup and overhead. | D02–D05 and D03B legacy opcode probe with honest result; D06–D09 local monitoring, D10 timing, 3.13/3.14 differences; nine lab tests, mutation/restore, E1–E4 and independent defense; no post-exit events or foreign ownership changes. |
| [27.11 — Language guarantees and implementations](SC05-Implementation-Guarantees-and-Version-Specific-Builds/11-cpython-vs-language-guarantees-and-other-implementations.md) | Authority classification, CPython/PyPy differences, value vs identity, deterministic cleanup, language contracts vs allocator/bytecode, synchronization and ABI portability. | Ten classified claims; Exercise A identity/value tests, B cleanup, C capability policy and actual runtime, D independent oracle/samples/ADR; race/lock evidence; alternative interpreter rows honest; independent explanation and safety. |
| [27.12 — Version-specific runtime features and builds](SC05-Implementation-Guarantees-and-Version-Specific-Builds/12-version-specific-runtime-features-and-optional-builds.md) | Release maturity vs compiled support vs live state, debug vs development mode, allocators, GIL/JIT, ABI, optional tools, release decisions. | Build/profile report and actual mode comparison; supported demonstrations and explicit skips; guided tests and mutation; Exercise A capability fallback, B/C/D ABI/benchmark/ADR, missing/conflict handling, raw samples, cleanup/privacy, 18-question defense. |

### 4.1 Learner lesson tracker

Record evidence identifiers with revision and date; repeat each row until all required lesson criteria are met. A partial guided success is not independent mastery.

| Lesson | Attempt / status | Evidence ID | Gap / retest date | Reviewer |
|---|---|---|---|---|
| 27.01 | Not assessed | | | |
| 27.02 | Not assessed | | | |
| 27.03 | Not assessed | | | |
| 27.04 | Not assessed | | | |
| 27.05 | Not assessed | | | |
| 27.06 | Not assessed | | | |
| 27.07 | Not assessed | | | |
| 27.08 | Not assessed | | | |
| 27.09 | Not assessed | | | |
| 27.10 | Not assessed | | | |
| 27.11 | Not assessed | | | |
| 27.12 | Not assessed | | | |

## 5. Mandatory vs optional execution and compatibility

Every numbered topic is required at its intended core or specialist depth. Specialist awareness is not permission to ignore a topic. Mandatory baseline experiments and actual required deployment targets cannot be waived by an unavailable API. An optional secondary runtime may remain unexecuted with a reason, documented prerequisites, expected verification procedure and explicit limitations; no invented output, compatibility or speed claim. Record capability absence separately from failed execution.

| Check | Requirement | Evidence / pass boundary |
|---|---|---|
| Conventional baseline | Mandatory | Actual source/AST/code/disassembly, correctness, frames, import, memory, concurrency invariant, local post-mortem, profile, trace and monitoring (including cleanup) on identified suitable interpreter. |
| Runtime and dependency fingerprint | Mandatory | Exact runtime and declared/observed capability; actual dependency versions and trusted origin, minimal shareable fields. |
| Adaptive specialization | Mandatory investigation | Actual cold/warm/mixed inspection on baseline; record whatever instructions appear, not an exact specialized opcode requirement or guaranteed optimization. |
| Legacy opcode tracing | Mandatory investigation of documented/probed behavior | Execute the lesson's probe, record its actual outcome and limits; absence of callbacks is unresolved behavior, not a passed opcode-delivery check. Direct monitoring instruction events are separate evidence. If required delivery cannot be demonstrated, retain blocker for that criterion; do not invent a waiver. |
| Memory/RSS | Mandatory measurement reasoning; platform-dependent RSS | Actual shallow/traced current/peak and snapshot evidence; measure RSS where supported or document specific platform limitation per project; do not infer one from another. |
| Free-threaded CPython, alternative allocators and debug builds | Mandatory capability/architecture reasoning; optional execution where not required target | Actual build report on baseline, documentary comparison and test plan; if present and used, run correctness/cleanup before performance. |
| JIT-capable build | Mandatory concept/capability reasoning; optional actual execution | Build/API/live capability recorded as known/unknown; do not label specialized bytecode native JIT. Actual JIT activation not inferred. |
| Public subinterpreters (3.14+) | Mandatory isolation and compatibility reasoning; optional operation if unavailable | Separate interpreter state vs shared process resources, communication/copying and extension constraints; if supported, bounded trusted activity with cleanup; otherwise explicit not-run row. No security sandbox claim. |
| Cross-process debugger attachment | Mandatory capability, authorization and safety reasoning; optional execution | Local post-mortem required. Attach only in documented, authorized owned disposable process on compatible build; no forced permissions. Otherwise explicit not-run reason; no claim of successful detach. |
| PyPy, other OS/release/ABI combinations | Mandatory portability analysis; optional execution unless part of required support policy | Documentary evidence separately from executed results; actual install/import/functional checks for any runtime claimed supported. |

### 5.1 Compatibility record (fill per target, not per marketing name)

| Target/runtime/build/flags | Required or optional | Documentation and tag | API discovery / operation | Correctness and cleanup | Performance scope | Decision / limitation |
|---|---|---|---|---|---|---|
| Selected conventional baseline | Mandatory | | | | | Not assessed |
| Same executable, second fresh process | Mandatory reproduction | | | | | Not assessed |
| Other selected target (one row each) | Declare and justify | | | | | Not assessed |

Use the project manifest's actual status vocabulary (`passed`, `failed`, `blocked`, `not_run`); in the human-facing matrix distinguish Not assessed, Passed, Needs remediation, Blocked and Optional not run. Optional not run means no execution result. A missing mandatory baseline API or unresolved required source/compatibility claim remains blocked. Where a source file is inaccessible, record access attempts, substitute official documentation if appropriate, and limit claims; the project's specified documented access limitation is not proof of exact implementation behavior. Do not equate the available author-side tests with your execution.

## 6. Integrated project: acceptance and testing

Complete [Project 01](Projects/01-bytecode-and-runtime-profiling-lab.md) as specified. The 11 functional requirements, architecture, CLI, limits, 24-step workflow and all required test scenarios remain authoritative for this project candidate. Do not shrink the specification to the pilot or this gate. Produce independently implemented workload, fixtures, observation adapters, CLI, tests, evidence, decision record and reproduction instructions. The project is a synthetic investigation, not production certification or a requirement to improve performance.

### 6.1 Eight mandatory project criteria (original IDs and conditions preserved)

| ID | Original acceptance condition | Minimum evidence and verification linkage |
|---|---|---|
| M27-A1 | Complete runtime fingerprint and dependency versions; no secrets. | Environment JSON for each run; exact version/build/flags, minimal OS/arch, dependencies, actual capability state, provenance and privacy tests T18–19. |
| M27-A2 | AST, code objects and bytecode interpreted accurately; outputs recorded from actual interpreter. | AST/code metadata; invalid vs unresolved source; actual cold/warm listings with annotations and stack/source explanation; T04. |
| M27-A3 | Known arithmetic and error results correct before/after warm-up. | Independent progression and error oracles, all bounds and alternate operand cases, generator and 10,000 verified warm-up calls, tests T01–05 and mutations/restoration. |
| M27-A4 | Traceback/frame and import investigations use trusted data; references cleaned. | Actual function/line chain, generator lifecycle, completed-frame ownership/weakref evidence, fixture spec/origin/cache identity/count, local debugger, T05–09 and T23. |
| M27-A5 | Monitoring and tracing removed/restored after success and exception; no unsupported remote action. | Event counts, owned local/global masks and callbacks, tool identity and hook restoration, no later delivery, conflict/absence/partial setup and cleanup tests T13–15/T22–24, optional attachment status. |
| M27-A6 | Profile call counts and measurements clearly labeled; no universal speed claims. | Exact target profile count and independent checksum; allocation/RSS evidence or documented platform limitation; repeated baseline/observer samples, units, order, overhead and variability, T10–12/T16–17. |
| M27-A7 | Tag-specific source references and authority classification; optional builds marked not run when unavailable. | Exact runtime and relevant source register, compiler/evaluator/bytecodes/GIL investigation or documented access limit, compatibility matrix, classified claims, T21. |
| M27-A8 | Independently explain bytecode vs native code, GIL vs interpreter isolation, and predict changed workload result. | Closed-notes defense, independent change and correction, fresh reproducible rerun, review and regression evidence, T20. |

Apply the project rubric separately to each gate: 0 not demonstrated or incorrect; 1 partial or assisted; 2 independently demonstrated with reproducible evidence. A blocked status is not a numeric pass. **All eight must reach 2 individually.** A sum of 16 cannot conceal an unresolved blocker or missing required artifact. The module rubric in §10 is additional and cannot replace these checks.

| Gate | Score (0–2) | Status | Evidence/revision | Deficiency and retest | Reviewer |
|---|---:|---|---|---|---|
| M27-A1 | — | Not assessed | | | |
| M27-A2 | — | Not assessed | | | |
| M27-A3 | — | Not assessed | | | |
| M27-A4 | — | Not assessed | | | |
| M27-A5 | — | Not assessed | | | |
| M27-A6 | — | Not assessed | | | |
| M27-A7 | — | Not assessed | | | |
| M27-A8 | — | Not assessed | | | |

### 6.2 Required test coverage and execution records

Use the exact tests T01–T24 in the project specification §15, including the specified inputs, outputs, boundaries and error conditions. This index provides review grouping, not a substitute for the tests. Track each ID individually in your evidence record; tests may have multiple cases. Passing one representative case is not passing an entire scenario.

| Test IDs | Verification focus | Evidence needed |
|---|---|---|
| T01–T05 | Domain correctness, bounds/types, operand semantics, AST/compiler, generator lifecycle | Independent expected results; exact failure types; normal/boundary/error outputs before/after warming; close and lifecycle proof. |
| T06–T09 | Exception chain, completed-frame ownership, trusted import, failure/origin | Redacted chain and fixed fixture; no raw retained references; actual import identity/cache/spec and controlled refusal. |
| T10–T12 | Object identity, allocation, tracer ownership and synchronization | Equal domain result, peak/current contract, owned tracer cleanup and deterministic race/lock evidence; no stuck workers. |
| T13–T15 | Trace and monitoring success/exception/conflict/absence | Exact selected counts; no foreign ownership changes; restored hooks; zero local/global masks and callback removal for owned tool; no later callbacks. |
| T16–T17 | Profile call counts and timing | Exact target count, positive raw samples, balanced order, correct values and no fragile speed threshold. |
| T18–T19 | CLI validation, path safety, report privacy | Invalid choices/counts/run IDs, no overwrite/traversal/symlink escape, bounded schema and synthetic marker absent from exported data; empty report rejected. |
| T20–T21 | Fresh reproduction and optional capability states | Two separate process runs, same semantics, retained originals; exact unavailable API/build status and no fabricated values. |
| T22–T23 | Partial setup/cleanup failure and local debugger | Appropriate failure, cleanup attempts and owned-child exit; fixed failure regression and separate sanitized manual transcript. |
| T24 | Optional attachment/other builds | Explicit authorization and compatible capability, observed cleanup if run; otherwise an honest not-run record, never automatic attach. |

Keep this per-test record in the learner scratch workspace (duplicate for every applicable case): ID, fixture digest, prediction, exact command, expected result, actual result, exit status, pass/fail/skip/blocked, scope, evidence path, cleanup outcome, revision and reviewer. All required tests must pass; optional checks may be unexecuted only under §5. Run a synthetic timeout and verify the supervisor cleans up its own child; don't leave background workers. Keep at least three holdout cases apart from the first implementation. Preserve an independent test suite across performance optimization; don't replace assertions with mocks of the behavior being evaluated.

Perform both project mutations in disposable copies: the specified aggregate-addend defect, and an independently selected lifecycle/cleanup defect. Record expected failed tests before execution, actual failures, exact diff, restoration and full rerun. A surviving mutant indicates a verification gap, not success. No test weakening or fabricated passing transcript. If the restored suite fails, investigate before accepting any benchmark or release claim.

## 7. Practical evidence packet and reproduction

Use the stage completion-evidence and test-plan templates when available. Until then this working inventory is not an approved replacement. Keep records outside the curriculum tree, in the project scratch repository. Maintain the six deliverables in project §16: source and tests; implementation README; two baseline evidence folders; `observations.md`; `source-register.md`; and code review, mutations and independent defense record. For each run follow the existing artifact inventory, including the required separate local debugger evidence; the per-run `debug-local.txt` filename may be added after that session.

| Evidence group | Required artifacts or contents | Verification rule |
|---|---|---|
| Provenance | Source/test revision or digest, actual runtime/build/flags, exact commands, date, OS/arch, dependency versions, `environment.json` and `manifest.json` | Each observation tied to one run and known specimen, no private path/secret dump. |
| Compilation | `ast.txt`, `code-metadata.json`, `cold-dis.txt`, `warm-dis.txt` | Actual listing and annotations, invalid source distinction; no manufactured opcode sequence. |
| Execution and imports | `frames.json`, `traceback.txt`, `import.json` | Trusted fixture, frame chain, state/identity/origin and cleanup; sanitized metadata only. |
| Allocation and concurrency | `memory.json`, `concurrency.json` | Scope/units, allocation snapshots and platform RSS status, invariant and worker cleanup. |
| Instrumentation | `events.json`, `profile.txt`, `timings.json`, separate `debug-local.txt` | Exact relevant event and function counts, timing scope and repeated raw samples, debugger failure inspection and lifecycle. |
| Verification | Test logs, independent oracles, holdout and mutation logs, failure/retest records | All mandatory test cases accounted for; pass/skip/blocked distinct; revision matches final candidate. |
| Analysis | `observations.md`, `source-register.md`, compatibility matrix, ADR | Actual vs predicted, source authority and release tag, alternatives, overhead and limitations. |
| Independent defense | Closed-notes responses, changed workload prediction and result, corrected defect, reviewer record | Independent reasoning and fresh evidence, no copying author pilot outputs. |

Raw outputs should remain in an owned local workspace with appropriately restricted access; never deliberately collect secrets or unnecessary memory, even in private records. Share minimized/redacted copies with explicit redaction markers; preserve truthful semantic content. A hash establishes correspondence of bytes, not correctness, security or independently demonstrated mastery. No personal data or raw absolute paths in shared reports. If accidentally exposed sensitive information, stop sharing, follow the applicable incident procedure and remediate before repeating. For evidence integrity, preserve failed attempts and corrected reruns under distinct IDs.

### 7.1 Quantitative reasoning checks

Use the project arithmetic oracle independently (derive the sum of integers from 1 through n; do not call the function under test as the oracle). Verify the known profile call count for the fixed workload, then predict changed-workload behavior before running. Compare measured times only for correct, equivalent computations, with scope and trial counts clearly stated. Report the median of the project's nine positive samples per mode, absolute difference and relative overhead `(observer_median - baseline_median) / baseline_median * 100` when the baseline is positive. A negative observed overhead can occur through noise; investigate rather than editing results. Report the order, warm-up, units and variability. Do not infer causal improvement solely from a warmed opcode, or compare different event sets as equivalent instrumentation. Record current and peak traced memory as traced bytes, shallow size separately and RSS with platform semantics. Do not subtract unrelated measurement scopes as if they were the same allocation quantity.

### 7.2 Evidence classifications

Label claims with the authority and scope used in the project: Python language guarantee, documented API contract, CPython-specific implementation detail (release/build scoped), OS-dependent behavior, actual observation, or hypothesis/unverified claim. A source register records the exact version/tag, relevant file/function or API, what it supports, access status and runtime applicability. Official documentation for a release family is not necessarily exact evidence for a particular patch implementation. If source cannot be retrieved, record the limitation; do not cite an unread file as verified. Use the observed interpreter's actual output when discussing disassembly and callback delivery. Do not claim production support solely from a teaching experiment.

## 8. Security, correctness and lifecycle vetoes

A failed mandatory veto prevents acceptance regardless of scores. These requirements are not optional extras. Review the project safety section and the shared security/data-handling and code-review standards when available.

| Veto / precondition | Required evidence or resolution | Initial status |
|---|---|---|
| Authorized, controlled execution | Trusted fixed examples, owned scratch process and files, no unrelated PID attachment, no protection bypass, no exposed debugger service. | Not assessed |
| Privacy and minimal diagnostics | No real credentials or raw sensitive variables/frames in shared records; synthetic marker and schema tests; no indiscriminate environment capture. | Not assessed |
| Bounded execution | Input/workload limits, bounded event/log samples, worker/child timeout and cleanup, no arbitrary source/import/output-path execution. | Not assessed |
| Observer ownership | Trace/profile restored or correctly removed; tracing only stopped if owned; monitoring local/global events cleared, callbacks removed, owned ID released; exception/partial setup tested; never steal another tool's state. | Not assessed |
| Correctness and compatibility | Mandatory semantic, error, lifecycle and required-target tests pass; no unsupported mandatory feature represented as successful. | Not assessed |
| Evidence integrity | Real results and explicit not-run statuses; no fabricated code/bytecode/logs/timings; tests and negative evidence preserved. | Not assessed |
| Independent competence | No copied full solution or AI-dependent final explanation; independent changes, holdouts and defect correction reproducible. | Not assessed |

In 3.13, releasing a monitoring tool ID alone does not clear its event settings or callbacks: verify explicit removal before releasing the ID. Preserve prior foreign state and refuse unsupported conflicts. Use the documented version-specific cleanup behavior for other targets and test it rather than assuming equivalence. For a fatal or hanging experiment, the owned supervisor must report failure and clean up; don't pass a run just because some output exists. Use a fresh process after a failed cleanup. A high score never compensates for a missing mandatory test, security violation, fabricated evidence, incompatible required runtime or missing independent defense.

## 9. Independent implementation, AI-assisted verification and defense

Follow project §16 and §18. Complete the first implementation and first three holdout predictions without AI. If using AI later for review/explanation, maintain a change record (task, suggestion, rationale, diff, affected tests, independent verification, accept/reject, unresolved claims). Review source and test diffs before execution; check actual version-specific opcode/API evidence, no new untrusted dependencies or dangerous commands. Do not send secrets, raw local state or confidential code to external tools. Refuse suggestions to weaken tests, hide failed cases, invent results or attach to unrelated processes. Rerun independent holdouts and the full required suite after every relevant change. AI can assist investigation but cannot certify its own output or replace your final defense.

The reviewer should ask you to explain the project specification's 16 closed-notes questions and perform the changed-workload defense. These prompts are a practical assessment of the integrated experiment, not a replacement for the scheduled practice-question file. In particular:

- Draw source → AST → code object → interpreter execution and distinguish bytecode from CPU-native instructions. Annotate an actual unfamiliar listing and identify what is implementation-specific.
- Explain a synthetic failure by following the traceback and relevant frame; distinguish source/compile error from execution failure; diagnose the root cause and predict an appropriate negative test before running it.
- Explain the GIL versus interpreter isolation, why locks may still be needed and why subinterpreters are not security sandboxes. Justify a workload-specific choice of thread/process/optional interpreter.
- Predict the project §18 changed workload (`aggregate(37)` and zero, ordinary `add` call count and wrong-addend effect), write an independent holdout test, run a new evidence folder and explain expected event relationships versus unpredictable timings/opcodes. Do not reuse pilot evidence.
- Independently correct one defect without AI, using a real failure or a deliberately introduced mutation in an owned disposable copy. Retain original prediction, failed test, diagnosis, patch, restored suite and fresh reproduction. Explain why a second learner can reproduce it; a reviewer must inspect actual evidence rather than simply accept a statement.

Use the following defense record; do not fill in expected answers here before assessment.

| Task | Prediction / explanation | Actual evidence / revision | Independent? | Result / gap |
|---|---|---|---|---|
| Project defense questions | | | | Not assessed |
| Changed workload and holdout | | | | Not assessed |
| Root-cause diagnosis and independent correction | | | | Not assessed |
| Fresh reproducible rerun and reviewer explanation | | | | Not assessed |

## 10. Six-dimension module mastery rubric

Apply the category roadmap §6.4 proposed rubric as a learning tool until actual approved governance is confirmed. Its six dimensions and suggested threshold are preserved. Here the evidence examples are mapped to Module 27, as the module README does; earlier module registry, warning and migration evidence remain relevant prerequisite/category evidence and must not be falsely claimed by this module alone.

| Score | Meaning |
|---:|---|
| 0 | No evidence or cannot explain/implement correctly. |
| 1 | Can reproduce a guided example, but needs assistance or has incomplete evidence. |
| 2 | Independently implements the normal case and explains the mechanism with reproducible evidence. |
| 3 | Also handles edge cases, verifies claims and justifies trade-offs independently. |

| Dimension (original category names) | Evidence for 2 in Module 27 | Additional evidence for 3 | Score / evidence |
|---|---|---|---|
| Language and version reasoning | Classify guarantees vs implementation/build/enablement; correct compatibility decision and actual supported runtime checks. | Explain a boundary/unsupported API or ABI case and provide scoped negative test, fallback or deployment rejection. | Not assessed |
| Dynamic design and maintainability | Separate pure workload, observers and independent test oracle; justify explicit design and no arbitrary execution. | Handle capability conflict/failure through bounded adapters; justify alternatives and maintenance/compatibility costs. | Not assessed |
| Security and correctness | Independent oracles, valid/invalid/boundary cases, authorization, privacy and resource cleanup. | Demonstrate robust partial setup, exception, conflict or timeout handling, mutant detection and restored behavior. | Not assessed |
| Runtime comprehension | Accurate source-to-execution and frame diagrams; interpret actual listings, memory and synchronization observations. | Explain guarded specialization, retention or isolation trade-offs using version-tagged evidence and a changed workload. | Not assessed |
| Tool use and lifecycle | Use local debugger, trace/profile and monitoring appropriately; verify correct counts and removal/restoration. | Compare overhead with correct scope, explain observer effects, verify conflict/exception cleanup and version differences. | Not assessed |
| Evidence and independent defence | Actual source/version record, two fresh runs, independently explain and correct failure without AI. | Predict new case, independently implement/regress it, identify limitations and justify a defensible decision with reproducible evidence. | Not assessed |

**Suggested module threshold:** at least 15/18, no dimension below 2, and zero unresolved critical security/correctness issues. This is not an approved replacement for stage governance. All twelve lesson gates, all eight project criteria, all applicable mandatory tests, practice questions, independent defense, and the veto checks must also pass. Optional not-run rows do not become successful execution results and cannot support a claimed required target. Do not average incompatible rubric scales or compensate one failed gate with another's high score.

### 10.1 Decision procedure

| Condition | Decision |
|---|---|
| No actual learner evidence or incomplete assessment | Not assessed / In progress; no pass claimed. |
| Required check unavailable, unresolved mandatory source/capability or missing governing prerequisite | Blocked / pending verification as appropriate; identify owner and resolution. |
| Incorrect required test, failed veto, weak independent explanation, missed threshold or dimension below 2 | Needs remediation; no acceptance. A safety violation requires immediate containment and fresh verified remediation. |
| All applicable module requirements met and proposed rubric satisfied, but governing approval missing | Module candidate meets proposed evidence criteria; formal progression pending verification. |
| All mandatory evidence accepted by reviewer, vetoes clear, proposed rubric satisfied and actual governing requirements confirmed/satisfied | Module completion accepted for its assessed scope; apply category and stage gates separately before further progression. |

Where multiple issues exist, record each, not just the most favorable status. For example a blocked capability cannot hide a failed test. Do not make a final pass decision from a score alone. If the rubric changes under approved governance, retain the old assessment record and explicitly re-evaluate using the approved rules.

## 11. Learning gaps, targeted revision and reassessment

Use the smallest relevant remediation, then repeat the original failing case and a fresh independent transfer case. Preserve failed evidence. A new attempt needs a new run ID and a recorded revision; all affected tests and lifecycle checks must be rerun. Repeat unrelated mandatory tests when a shared component changes. If a blocker is an unavailable environment or missing approval, obtain the correct resource or leave the blocker explicit; don't simulate it and claim actual support.

| Observed gap | Targeted revision | Independent reassessment |
|---|---|---|
| Confuses compilation with source execution or native code | Lessons 01–03 and 07 | Predict three failure stages, compile fixed valid/invalid inputs, annotate a new listing and draw frame/evaluation flow. |
| Cannot trace jump/stack/exception path | Lessons 02–03 | Fresh branch/loop and translated-error specimen; predict result, explain stack/frames, verify actual disassembly. |
| Misunderstands module cache or circular import | Lesson 04 and Module 08 | Disposable fixture with trusted origin, failing initialization and reload/identity case; predict cache outcome then verify. |
| Confuses memory metrics or identity with equality | Lessons 05 and 11 | New bounded allocation/lifetime fixture, explain shallow/traced/RSS differences, independently verify cleanup and value semantics. |
| Treats GIL as application lock or subinterpreters as sandbox | Lesson 06 and Module 19 | Reproduce deterministic lost update, fix invariant with lock; draw process/interpreter/thread boundaries, justify extension/resource trade-offs. |
| Overstates JIT, build or dependency support | Lessons 07, 08, 11, 12 and Module 24 | Fresh capability matrix with unknown and unavailable entries, demonstrate actual fallback and reject unsupported required target. |
| Cannot find local failure or leaks execution state | Lessons 03 and 09 | New trusted failure and bounded redacted report; independently inspect cause and show references/owned child released. |
| Incorrect callback signatures/counts or cleanup | Lesson 10 and 12 | Fresh local event probe, forced callback/setup failure and foreign ownership test; ensure no later delivery; retain unresolved legacy-probe status if applicable. |
| Benchmark claims lack a correctness oracle or fair comparison | Lessons 05, 07, 10, 11, 12 and Module 21 | Re-derive expected result, collect new positive raw samples with labeled scope and compare medians/limitations without universal claims. |
| Depends on generated code or altered tests | Project §15–18, Module 09 | Reconstruct smallest relevant component without AI, write new holdout, detect mutant and defend actual correction. |
| Missing source, prerequisite or stage approval | Source register and actual governing file | Obtain exact source/approved standard, verify scope, re-evaluate affected claims/gates; no invented approval. |

Record: gap ID, observed failure and severity, affected lesson/project/test IDs, root cause, proposed revision, responsible learner/reviewer, new evidence and retest date, actual result, remaining limitations and decision. A failed assessment is useful diagnostic evidence; don't erase it when fixing the code. Retest until independently satisfied or report unresolved status.

## 12. Final acceptance record and progression

Use the actual stage progress tracker and completion-evidence standard when available. The table below starts blank/unassessed, not auto-populated from lesson author verification. Record the learner-owned evidence packet location, revision, reviewer and assessment date. Do not change the curriculum's original requirements merely to achieve a pass.

| Completion requirement | Initial status | Evidence / reviewer decision |
|---|---|---|
| Prior prerequisites and applicable approved governance | Not assessed | |
| All twelve numbered lesson gates | Not assessed | |
| Practice questions and independently corrected mistakes | Not assessed | |
| Integrated project: 24 workflow steps and all applicable test scenarios | Not assessed | |
| M27-A1–A8 each independently demonstrated (2/2 per gate) | Not assessed | |
| Two fresh baseline runs and reproduction instructions | Not assessed | |
| Required runtime compatibility and optional feature statuses | Not assessed | |
| Security, correctness, evidence-integrity and cleanup vetoes clear | Not assessed | |
| Independent no-AI correction, changed-workload defense and reviewer acceptance | Not assessed | |
| Six module dimensions, suggested threshold ≥15/18, each ≥2/3 | Not assessed | |
| Actual approved shared/stage requirements applied | Pending verification | |
| Remaining gaps, retest and explicit final decision | Not assessed | |

Record final decision, date, reviewer, assessment scope, exact tested runtime(s), source/test revision, six scores and total, eight project gate scores, outstanding optional and mandatory items, and next review date. No reviewer signature or evidence is prefilled. An unassessed row, blocked requirement, failed veto or missing required independent evidence prevents a formal pass. A documented optional non-run is not a compatibility certification.

### 12.1 Transfer and progression boundaries

Use the existing stage-level project and evidence structures; do not create additional curriculum directories. Carry forward source/version registration, privacy-safe runtime diagnostics, regression and compatibility tests, explicit workload-observer separation, and reproducible instrumentation into later engineering work. The category roadmap's §6.4 integrated exercise (tiny configurable metric job, deprecation migration, registry and failure investigation, independently finding boundary/duplicate-registration/unsupported-syntax defects) is category-level transfer evidence; it is not replaced by Module 27's project. Apply it together with the other C07 module criteria and the actual stage standards when available.

Use the original `00-Shared_Standards_and_Templates/` completion-evidence, code-review, security, test-plan and ADR templates, and `00-Stage-1-Overview/` prerequisite, progress-tracker, AI-assisted coding, source/version, project acceptance and stage completion gates as governing reuse points. Their actual approved contents must be verified separately; this document is not a rewrite of those standards. Completion of Module 27 does not certify Category C07, the entire Stage 1, DSA readiness or production deployment support. Progress to the next learning stage only after the actual governing gates are satisfied and the learner's independent work is accepted.

**Next learning action:** complete any missing lesson checks, then the practice-question assessment and integrated project/defense in the prescribed learning sequence. Do not confuse the scheduled creation of `practice-questions.md` with passing it.
