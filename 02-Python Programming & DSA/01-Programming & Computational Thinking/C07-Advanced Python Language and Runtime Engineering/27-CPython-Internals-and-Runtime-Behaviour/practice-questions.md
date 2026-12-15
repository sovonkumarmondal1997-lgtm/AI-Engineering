# Practice Questions — CPython Internals and Runtime Behaviour

> **Module:** 27 — CPython Internals and Runtime Behaviour  
> **Scope:** All twelve numbered technical lessons, the integrated runtime profiling lab and independent technical defense.  
> **Baseline:** CPython 3.13 (use the exact patch version of your installed interpreter in every observation).  
> **Assessment status:** Not assessed. This file is an exercise bank, not proof of mastery.

## 1. Assessment instructions

Start with the [module guide](README.md), complete the prerequisites and lesson activities, and use the [completion gate](completion-gate.md) as the authoritative module assessment procedure, subject to approved stage requirements. The [project guide](Projects/README.md) and [project specification](Projects/01-bytecode-and-runtime-profiling-lab.md) govern the integrated practical investigation. This practice file supplements rather than replaces their tests, acceptance criteria, evidence and changed-workload defense.

### 1.1 Study and assessment sequence

1. **Foundations:** Answer the eight original roadmap questions and the F questions in each lesson group closed-notes. Draw diagrams on paper if helpful. Write what you believe before consulting documentation.
2. **Intermediate:** Attempt the I questions, including each P specimen. Predict exact language-level results or error types; for implementation observations, predict only the qualitative relationship and state uncertainty. Record your predictions before running the code.
3. **Advanced:** Complete each A exercise independently. Design tests and expected results before writing the implementation. Work in a disposable local scratch directory, not inside this curriculum. Keep a first attempt even if incorrect.
4. **Integrated:** Complete the X cases. Use your own implementation and observations, not the author pilot results. Complete the integrated project separately, including its 24 steps, T01–T24 test scenarios (with conditional T24), M27-A1–A8 and changed-workload defense.
5. **Review:** After committing the attempt, consult the separate review report's limited conceptual answer guide for the original eight questions. Use the linked lessons and version-specific authoritative documentation to verify the remainder. Request additional feedback only after attempting the relevant task. Correct misconceptions in a new revision; do not overwrite the first prediction. Complete coding solutions are not supplied here.
6. **Reassess:** Have the reviewer select fresh variants, holdouts and an independent defense. Mark results Not assessed, Guided, Independent, Needs remediation, or Blocked; an optional experiment may be Not run. The module gate, not the question count, controls progression.

F = foundational reasoning; I = applied analysis; P = executable prediction within each group (intermediate); A = independent implementation or design. R = original roadmap questions; X = integrated problems. Do not equate reading or running provided specimens with independent work. Suggested pacing is to split this bank across several study sessions; the module's roadmap estimate is 30–48 hours including its project, not a promise that every extension or remediation fits that window.

### 1.2 Runtime, safety and evidence

Use an installed, trusted interpreter and standard library. Run each numbered P specimen as a separate script from a fresh scratch directory; `python -I -S -B specimen.py` is the baseline command (the same code may also be run with `-I -B` as a separate configuration). `-I` and `-S` do not constitute a security sandbox. Use only the fixed source and synthetic values provided, and no network, production data, untrusted packages, arbitrary code, or unrelated processes. Do not install or compile an optional interpreter solely to complete a core exercise. Do not disable OS protections, alter global import paths permanently, inspect arbitrary locals or environment values, or expose debugger interfaces. Only explicitly authorized self-owned disposable targets may be considered for optional attachment; no attachment is required by this question bank. Retain no live frames or traceback objects in reports. Restore hooks, release owned tool IDs, close generators, join workers, stop owned tracers, and remove temporary fixtures even after exceptions. Avoid global tracing changes in a host with other tools active; use separate processes. Bound experiments (at most 10,000 workload iterations per invocation, at most 10 measured repetitions per mode, two workers, synthetic allocation payload at most 2 MiB per experiment, and 15-second external timeout per ordinary noninteractive script). Use smaller bounds where specified. Stop on timeout or unexpected behavior and investigate; do not bypass safeguards. Interactive local debugger sessions must have a supervised exit and an explicit cleanup check. Do not run snippets under `-O` when using assertions as checks.

Check capability presence, build metadata, live state and actual execution separately. Use `sys.version_info`, `sys.implementation.name`, relevant `sysconfig` values, OS/architecture and startup flags, with sanitized records. For optional JIT, free threading, alternative interpreters, debug builds and public subinterpreters, record documented support separately from observed execution. For legacy opcode tracing, the earlier lesson records an unresolved result on the baseline build; absence of callback delivery must be investigated, not scored as successful opcode tracing. No exact timing, memory size, address, opcode sequence or thread scheduling behavior is guaranteed across interpreters. A claim about CPython internals requires the exact tagged source or an honestly scoped documentary/installed-source observation.

For each question use this record (copy into your own notes):

| Field | Learner record |
|---|---|
| Question ID / attempt / date | |
| Initial answer or prediction (before execution) | |
| Claim type: language / documented API / implementation / build / OS / measurement / hypothesis | |
| Runtime, flags, source revision, fixture and command (if relevant) | |
| Independent expected result and boundary cases | |
| Actual result or not-run reason, evidence location | |
| Explanation, confidence and limitations | |
| Cleanup / privacy / verification outcome | |
| Correction and fresh holdout result | |
| Reviewer and status | Not assessed |

For benchmark cases preserve raw measurements, units, repetition count, warm-up, mode order, median and setup/cleanup inclusion. For source claims record document release, source tag or commit, relevant symbol, authority and access limitation. Keep private raw evidence on your owned machine; share only a reviewed sanitized copy. For AI-assisted review, save your initial independent attempt first, inspect each diff, independently predict and test the behavior, retain three fresh holdouts, reject invented measurements or weakened tests, and defend the final implementation without AI.

## 2. Original roadmap questions (closed-notes)

These eight questions are preserved from the roadmap. Attempt all before reading the separate conceptual guide. Each response should include a mechanism, a limitation and an example or evidence pointer.

- **R01.** How are source, AST, bytecode and machine code different?
- **R02.** Why not assert exact opcode names in a portable unit test?
- **R03.** What is the role of sys.modules?
- **R04.** Does a falling traced allocation total guarantee lower RSS?
- **R05.** Is free-threaded CPython equivalent to using subinterpreters?
- **R06.** How do you investigate a local failure while minimizing exposure?
- **R07.** Does observing BINARY_OP_ADD_INT prove speedup?
- **R08.** How can monitoring affect your observation?

## 3. Lesson 27.01 — Source-to-bytecode pipeline

Review [01-source-to-bytecode-pipeline.md](SC01-Compilation-Bytecode-and-Interpreter-Execution/01-source-to-bytecode-pipeline.md) after the first attempt.

- **Q01-F1.** Draw the CPython pipeline from encoded source through tokens, PEG parser, AST, symbol analysis, compiler intermediate representation/control flow, code object and evaluation. Explain what metadata each layer adds or loses. Which boundaries are public APIs and which are implementation details?
- **Q01-F2.** Distinguish a code object, function object and execution frame. Explain why compilation does not resolve every global name and why Python bytecode is not CPU machine code. Define `co_consts`, `co_names`, `co_varnames` and source positions.
- **Q01-I1.** Compare `compile` modes `exec`, `eval` and `single`, optimization levels 0, 1 and 2, AST-only compilation and parsing. Predict which stage rejects invalid syntax, a `return` at module scope, an undefined name, and division by zero. Identify a case where AST construction succeeds but code-object compilation fails.
- **Q01-I2.** A startup engineer proposes deleting all `.pyc` files every run to make Python functions execute faster. Trace timestamp- and hash-based invalidation (PEP 552), module discovery and execution. Explain when bytecode caching can help and why its presence does not prove faster steady-state execution. Distinguish source trust from cache validity.
- **Q01-P.** Predict the printed node type, constant-folding observation and two error classes below. Identify which output is a language/API result and which is a baseline compiler observation. Explain why the `missing` name is not rejected during compilation.

```python
import ast
import dis

source = "2 + 3"
tree = ast.parse(source, mode="eval")
code = compile(source, "<fixed-expression>", "eval")
print(type(tree.body).__name__)
print([(i.opname, i.argval) for i in dis.get_instructions(code)
       if i.opname in {"LOAD_CONST", "RETURN_CONST", "BINARY_OP"}])
for text in ("1 +", "missing + 1"):
    try:
        compiled = compile(text, "<fixed-error>", "eval")
        eval(compiled, {"__builtins__": {}})  # fixed trusted specimens only
    except (SyntaxError, NameError) as exc:
        print(type(exc).__name__)
```

- **Q01-A1.** Implement a representation inspector for three fixed trusted expressions and a fixed function definition, with AST node categories, nested code-object metadata and actual instruction rows. Do not execute the function body during inspection. Return a structured failure stage for malformed syntax; distinguish a compile-time scope error from runtime name lookup. Test a constant expression, nested function, invalid syntax and undefined runtime name using independent expectations. Add one held-out valid expression. No arbitrary source CLI, no AST-as-sandbox claim.
- **Q01-A2.** Design a deployment diagnostic for a service whose first import is slow. Compare a fresh-process import, a repeated import in one process and an existing `.pyc` using an owned fixture. Isolate timing of compilation from module initialization and OS cache effects; document which hypotheses the experiment cannot settle. Identify a relevant compiler-source symbol at the interpreter's release tag and explain how it relates to your observed pipeline without relying on private APIs.

## 4. Lesson 27.02 — Reading bytecode with `dis`

Review [02-reading-bytecode-with-dis.md](SC01-Compilation-Bytecode-and-Interpreter-Execution/02-reading-bytecode-with-dis.md).

- **Q02-F1.** Define opcode, operand, resolved argument, instruction offset, source position, jump target, inline cache and adaptive listing. Distinguish `dis.dis`, `dis.Bytecode`, and `dis.get_instructions`. Why is raw `co_code` parsing a poor default for portable tooling?
- **Q02-F2.** Draw the evaluation stack for loading two values, adding and returning. Separate operand stack from logical call stack. Explain how `dis.stack_effect` can depend on an operand and on which jump edge is taken; why does summing all instructions not calculate maximum stack depth for arbitrary control flow?
- **Q02-I1.** Inspect a fixed function that reads a global, a local and an object attribute, then calls a helper. Identify their actual instructions and compare the conceptual stack effects with the listing. Explain compiler combinations and caches without claiming the same opcode pattern on other releases.
- **Q02-I2.** Explain how to trace an `if/else`, loop exit/back edge and `try/except` using resolved instruction targets and exception-table metadata. Why are exception paths not simply ordinary branch edges? Describe the changes to jump display and caches in the 3.11–3.14 release families.
- **Q02-P.** Predict the two results, then inspect the actual jump target and return instructions. For every jump in the listing report taken/fall-through stack effects if supported for that opcode; do not assume a textual label is a byte offset. Explain how the branch relates to source.

```python
import dis

def classify(x):
    if x < 0:
        return -1
    return x + 1

print(classify(-2), classify(3))
for ins in dis.get_instructions(classify):
    print(ins.offset, ins.opname, ins.argrepr)
```

- **Q02-A1.** Implement a code-object instruction reporter that emits offset, opcode, argument representation and source position for two fixed functions, one with a loop and one with a handled exception. Use the documented API rather than decoding bytes yourself. Construct a conceptual control-flow graph with labeled normal and exceptional paths, annotate limitations of your graph, test empty loop, both conditional outcomes and exception return. Keep exact listing observations separate from semantic tests.
- **Q02-A2.** Two implementations return identical domain results; A has fewer visible bytecode instructions than B. Design an experiment using a fresh correctness oracle, warmed/uninstrumented timing, repeated raw samples and a scoped profile to determine whether the instruction-count difference actually matters. Explain why cache entries, native calls, allocation, operand types and branch distributions matter. Do not claim a speedup before measurement.

## 5. Lesson 27.03 — Frames, call stack and evaluation loop

Review [03-frames-call-stack-and-the-evaluation-loop.md](SC01-Compilation-Bytecode-and-Interpreter-Execution/03-frames-call-stack-and-the-evaluation-loop.md).

- **Q03-F1.** Distinguish the internal interpreter frame, Python-visible frame, reusable code object, function, thread state and native stack. Draw a three-function nested call showing argument binding, local storage, instruction position, return and unwind. Explain why optimized internal frames need not all have visible frame objects.
- **Q03-F2.** Contrast local, global, nonlocal, cell and free variables. Describe the evaluation loop conceptually and how an exception changes normal dispatch. Explain how Python 3.13 (PEP 667) changes optimized-scope `locals()` and `frame.f_locals` semantics; why should an observer avoid editing locals?
- **Q03-I1.** Compare `f_back`, `tb_next`, `tb_frame`, `tb_lasti` and generator/coroutine state. Explain why traceback order differs from walking active callers. Identify what references can keep objects alive after a function returns and why traceback snapshots should contain only allowlisted metadata.
- **Q03-I2.** Compare a suspended generator, a suspended coroutine awaiting an event and a blocked OS thread. Describe what state persists, how execution resumes, what closes or cancels it, and how recursion limits differ from native stack size. Do not change the recursion limit as a diagnostic shortcut.
- **Q03-P.** Predict the first and last generator states, the yielded value and final state after `close`. Explain why calling the generator function does not execute the entire body. Record the state before and after first advancement.

```python
import inspect

def sample():
    yield 7
    yield 8

g = sample()
try:
    print(inspect.getgeneratorstate(g))
    print(next(g), inspect.getgeneratorstate(g))
finally:
    g.close()
print(inspect.getgeneratorstate(g))
```

- **Q03-A1.** Implement a metadata-only traceback reporter for a fixed two-level failure translated with `raise ... from ...`. Include an allowlisted function-name sequence and exception type names, not local values, paths, messages or raw frames. Verify the original cause, success path, nested failure and cleanup using a weak-referenceable synthetic marker. Test that the marker is not retained by the returned report; don't assert immediate reclamation on every interpreter.
- **Q03-A2.** Write an independent bounded generator/coroutine lifecycle experiment: normal completion, partial iteration with `close`, and cancellation of a task that awaits a synthetic event. Predict lifecycle events and cleanup flags, run under a supervisor, and test that no owned pending task survives. Explain how retaining a suspended frame affects memory and why native-stack inspection alone would miss the coroutine's logical state.

## 6. Lesson 27.04 — Import system, finders, loaders and `sys.modules`

Review [04-import-system-finders-loaders-and-sys-modules.md](SC02-Import-System-and-Runtime-Introspection/04-import-system-finders-loaders-and-sys-modules.md).

- **Q04-F1.** Draw the import lifecycle from name resolution and `sys.modules` through meta-path finders, path-entry finders, `ModuleSpec`, module creation, execution and binding. Contrast `sys.path`, `sys.path_hooks`, `sys.path_importer_cache`, `sys.meta_path` and the module cache. Define regular and namespace packages.
- **Q04-F2.** Why does normal import insert a module before executing its body? What happens to the failing cache entry if initial execution raises? What may happen to successfully imported dependencies? Explain partial initialization and circular imports using two trusted synthetic modules.
- **Q04-I1.** Compare `import`, `from ... import ...`, `importlib.import_module`, `importlib.util.find_spec`, `importlib.invalidate_caches` and `importlib.reload`. Explain parent-package execution during submodule discovery, stale references, and why a reload does not replace every object or undo side effects.
- **Q04-I2.** A plugin loader adds the current directory first on `sys.path`, imports arbitrary strings from configuration, and then accepts any matching class. Review shadowing, distribution metadata versus import names, namespace portions, trust boundary and explicit registry alternatives. Explain why custom finders/loaders require narrow justification.
- **Q04-P.** Predict whether the two imports return the same module and whether the spec name matches the requested name. Explain the distinct cache/discovery/creation/binding stages, and why an already cached standard-library module is not an import-time execution experiment.

```python
import importlib
import sys

first = importlib.import_module("math")
second = importlib.import_module("math")
print(first is second is sys.modules["math"])
print(first.__spec__.name)
```

- **Q04-A1.** In a fresh child process, create a trusted temporary fixture with initialization count and a separate failing fixture that imports a successful dependency. Predict and verify repeated-import identity, execution count, origin and failure-cache behavior. Add a circular fixture, capture the failure class (not exact message), then refactor to a shared contract. Restore paths/cache entries for only your uniquely named fixtures or let the child exit; do not alter unrelated imports. Include a stale-reference test after an explicitly controlled reload.
- **Q04-A2.** Design a support utility that checks a fixed registry of trusted plugin names and origins before loading and reports a sanitized origin category. Reject unknown names and out-of-root candidates; explain why checking `find_spec` is not a security sandbox and why parent discovery can have side effects. Provide tests for legitimate, absent, shadowed and failure-during-initialization cases. Avoid introducing global import hooks unless an explicitly justified architecture needs them.

## 7. Lesson 27.05 — Memory allocator and small-object optimizations

Review [05-memory-allocator-and-small-object-optimizations.md](SC03-Memory-Allocation-GIL-and-Subinterpreters/05-memory-allocator-and-small-object-optimizations.md).

- **Q05-F1.** Distinguish references, object headers, object storage, allocator blocks, pools, arenas and OS pages. Describe raw, memory and object allocator domains. Explain why allocator families must be paired correctly at the C API boundary and why this lesson does not require direct C allocation.
- **Q05-F2.** Explain reference management, cyclic GC, small-integer caching, string interning, type-specific free lists and immortal objects. Which are language guarantees and which are version/build-specific implementation choices? Why is `is` wrong for general value comparison?
- **Q05-I1.** For the baseline lesson's observed 16-byte size-class spacing and 512-byte small-request ceiling, calculate rounded class sizes for requests of 17, 127 and 512 bytes and their rounding slack. Classify 513 bytes separately. Do not confuse requested bytes with payload size, complete Python object size, pool metadata or process RSS. For 1 MiB arenas and 16 KiB pools, compute the ideal geometric ratio, then explain why that does not prove every arena contains that many usable pools.
- **Q05-I2.** A service reports falling `tracemalloc` current bytes after a batch but persistent RSS. Compare shallow size, traced peak/current, process memory, native buffers, allocator retention and fragmentation. Describe a controlled differential experiment rather than labeling every retained page a leak. Explain why conventional/free-threaded allocator choices differ and why a diagnostic heading alone cannot identify an allocator.
- **Q05-P.** Predict value equality versus identity, then compare shallow list sizes on your runtime. Explain why two lists of the same shallow size need not retain the same transitive object graph. Do not assume exact byte sizes across builds.

```python
import sys

shared = [1, 2]
a = [shared, shared]
b = [[1, 2], [1, 2]]
print(a == b, a[0] is a[1], b[0] is b[1])
print(sys.getsizeof(a), sys.getsizeof(b))
```

- **Q05-A1.** Implement a bounded streaming versus retention comparison over 100 synthetic payloads of 256 bytes each, with the same checksum and input order. Use a fresh owned `tracemalloc` session for each mode, record current, peak and a snapshot comparison, verify cleanup even on synthetic failure, and report RSS only if an appropriate documented local metric exists. Test zero inputs, exact count, identical results and bounded retention without machine-specific memory thresholds. Derive the checksum independently.
- **Q05-A2.** Produce an allocator investigation plan for a batch inference service. Contrast short-lived uniform objects with sparse long-lived references, free-list reuse and native array buffers. Specify independent evidence that separates retention by application references from allocator-reserved memory; identify one tagged allocator source excerpt, record the build flag, and propose a measured remediation with a regression gate. Never treat an allocator change as a substitute for fixing ownership.

## 8. Lesson 27.06 — GIL internals and subinterpreters

Review [06-gil-internals-and-subinterpreters.md](SC03-Memory-Allocation-GIL-and-Subinterpreters/06-gil-internals-and-subinterpreters.md).

- **Q06-F1.** Draw process, interpreter, thread state and lock relationships in conventional CPython. Explain GIL purpose, acquisition/release, condition/mutex awareness and why the thread-switch interval is not a guaranteed scheduler quantum. Distinguish application locks from interpreter synchronization.
- **Q06-F2.** Compare conventional GIL-enabled, per-interpreter GIL (PEP 684), free-threaded (PEP 703), and multiple-interpreter APIs (PEP 734). Discuss build flags, actual live GIL state, isolated interpreter data, shared OS resources, extension compatibility, and why no subinterpreter is an untrusted-code sandbox.
- **Q06-I1.** A team needs CPU-bound Python preprocessing, blocking I/O and a native tensor operation. Compare threads, processes and subinterpreters using transfer costs, initialization, shared state, native GIL release, isolation and dependency support. Explain how a native extension can affect free-threaded execution and why exact wheel compatibility and correctness must be verified.
- **Q06-I2.** A workload is 75% parallelizable with four ideal workers. Compute Amdahl's theoretical speedup, then discuss serialization, scheduling and native oversubscription. Design a benchmark that records both end-to-end and warmed-pool costs; state why the model is not measured performance.
- **Q06-P.** Predict the final shared counter for the two-thread barrier-controlled interleaving. Explain why this is an application-level race even in a GIL-enabled build. Predict what changes if both increments are protected by a lock (do not wait on the same barrier while holding that lock).

```python
import threading

barrier = threading.Barrier(2, timeout=3)
counter = 0

def worker():
    global counter
    before = counter
    barrier.wait()
    counter = before + 1

threads = [threading.Thread(target=worker) for _ in range(2)]
for t in threads:
    t.start()
for t in threads:
    t.join(timeout=4)
if any(t.is_alive() for t in threads):
    raise RuntimeError("worker did not finish")
print(counter)
```

- **Q06-A1.** Implement a bounded reservation object protecting a shared remaining-capacity invariant. Two workers each request one unit from initial capacity one; only one may succeed. Use a deterministic start barrier outside the lock and collect worker errors. Test repeated independent trials, zero capacity, invalid requests and worker cleanup. Do not rely on a lucky race or GIL atomicity. Compare the same correctness suite on a free-threaded target only if available; otherwise mark Not run.
- **Q06-A2.** Write an ADR for a multi-tenant internal preprocessing service: ordinary threads, spawned processes or an optional `InterpreterPoolExecutor`. Include communication payload constraints, serialization/copy/shared-object boundaries, extension checks, per-worker initialization, failure/cleanup and a security isolation decision. Describe a conditional public 3.14+ local interpreter experiment using fixed trusted work and explicit closure; absence is Not run, not permission to use private APIs or untrusted inputs.

## 9. Lesson 27.07 — Specializing interpreter and JIT

Review [07-specializing-interpreter-and-jit.md](SC01-Compilation-Bytecode-and-Interpreter-Execution/07-specializing-interpreter-and-jit.md).

- **Q07-F1.** Explain adaptive specialization, type guards, inline caches, warm-up, invalidation, fallback and deoptimization. Describe why two functions sharing a code object can share specialization state. Distinguish optimized bytecode execution from native-code generation.
- **Q07-F2.** Explain PEP 659 and the experimental CPython JIT design at an awareness level. Distinguish interpreter dispatch, Tier 2 micro-operations and native machine code. What are JIT build availability, enablement and current activation? Why can a probe's absence or false result be inconclusive about build support?
- **Q07-I1.** A numeric workload warms on integers, then receives strings, floats and objects with custom `__add__`. Predict language semantics for each valid/invalid operand combination and reason about guard failures without promising a fixed number of calls before deoptimization. Explain why warm-up cannot remove required exceptions.
- **Q07-I2.** In a hypothetical JIT, upfront compilation costs 4 ms and each later invocation saves 2 microseconds. Compute the ideal break-even invocation count, state equality versus strictly beneficial conditions, then discuss cache footprint, invalidation, profiling perturbation and mixed workloads. Do not present the arithmetic as an actual JIT measurement.
- **Q07-P.** Predict the three domain results, observe cold and warmed instructions, and classify any changes. Do not assert exact specialized names, cache offsets or warm-up thresholds. Explain why observing specialized integer addition does not prove native JIT activation.

```python
import dis

def add(a, b):
    return a + b

def names():
    return [i.opname for i in dis.get_instructions(add, adaptive=True)]

print(names())
for _ in range(5000):
    add(1, 2)
print(names())
print(add(3, 4), add("a", "b"), add(1.5, 2.5))
```

- **Q07-A1.** Implement a fresh-code-object observation report for fixed integer, mixed-type and attribute-access workloads. Record actual cold, warm and transition disassembly, semantic checks, exact version, operation counts and optional JIT capability status. Test invalid operands and custom-method behavior. Use separately measured uninstrumented timing; do not derive performance from opcode count.
- **Q07-A2.** Design a production decision experiment for an optional JIT build. Separate build identity, enablement, activation, dependency support, startup and warmed steady state. Plan interleaved repeated workloads, independent correctness tests, memory budget, fallback and rollback. If no JIT-enabled executable exists, produce the capability record and protocol only; never report simulated timings as measured data.

## 10. Lesson 27.08 — `sys`, `os` and runtime introspection

Review [08-sys-os-and-runtime-introspection.md](SC02-Import-System-and-Runtime-Introspection/08-sys-os-and-runtime-introspection.md).

- **Q08-F1.** Classify interpreter version, implementation, executable, startup flags, installation prefixes, OS, architecture, build metadata and live capability. Which of `sys`, `os`, `platform` and `sysconfig` supplies each? Why cannot any one string establish that a feature works?
- **Q08-F2.** Explain `sys.argv` vs `sys.orig_argv`, standard streams, process ID, `sys.path`, `sys.getrecursionlimit`, and `os.environ`. Which information is private, which should be redacted, and which can be absent or replaced in embedded or redirected execution?
- **Q08-I1.** Compare `sys.prefix`/`sys.base_prefix` and an executable-tied dependency inspection (`python -m pip` in the selected environment when installed). Explain why shell activation is not the same as interpreter identity. Compare virtual-environment prefix initialization under `-S` in 3.13 and 3.14; do not assert an untested version result.
- **Q08-I2.** A container reports eight logical CPUs and two process-usable CPUs. Explain affinity, quota, `os.cpu_count`, `os.process_cpu_count`, missing values and the Python 3.13 CPU-count override. Propose a conservative two-worker cap and explain why an observed count alone does not determine optimal concurrency or the container quota.
- **Q08-P.** Predict the fields that are stable for two runs using the same build and those that can change with startup flags or environment. Run in both baseline configurations. Do not record actual paths, arguments, hostnames or environment contents in shared evidence.

```python
import os
import sys
import sysconfig

print(sys.implementation.name, sys.version_info[:3])
print(os.name, sys.prefix != sys.base_prefix)
print(sysconfig.get_config_var("Py_DEBUG"))
print(sysconfig.get_config_var("Py_GIL_DISABLED"))
print(hasattr(sys, "monitoring"), sys.flags.no_site)
```

- **Q08-A1.** Implement a fixed-schema JSON runtime report with implementation, release tuple, OS family, machine architecture, build flags (nullable), presence of selected capabilities and two allowlisted dependency metadata results. No raw executable, arguments, paths, machine name, environment dump or unbounded exception string. Test unknown config variables, missing distributions, absent probes, wrong value types and leakage of a synthetic secret marker. Explain why replacing values with hashes is not sufficient redaction for sensitive low-entropy inputs.
- **Q08-A2.** Investigate a synthetic mismatch: one interpreter reports a dependency present but a second fails to import it. Record the selected executable privately, compare the relevant prefix, distribution and module-origin categories, confirm actual import on trusted fixed packages, and propose a pinned environment correction. Test your diagnostic in a disposable virtual environment without downloading dependencies; if a second interpreter is unavailable, label the comparison as a controlled simulation or Not run.

## 11. Lesson 27.09 — Post-mortem and remote-attach debugging

Review [09-post-mortem-and-remote-attach-debugging.md](SC04-Runtime-Debugging-Monitoring-and-Tracing/09-post-mortem-and-remote-attach-debugging.md).

- **Q09-F1.** Compare controlled reproduction, traceback extraction, post-mortem debugging, live breakpoints, stack snapshots, profiling and remote attachment. Which question does each answer? How can evaluation in a debugger modify state or expose sensitive memory?
- **Q09-F2.** Explain the Python 3.13 post-mortem exception-object API, traceback and exception-chain navigation, and the documented Python 3.14 PID attachment interface (PEP 768). Distinguish permission, platform support, build capability, safe interpreter execution points and authorization. Why are all of these separate requirements?
- **Q09-I1.** A synthetic asynchronous validation task fails while its caller is awaiting another task. Design a plan to retrieve the task exception, distinguish cancellation from failure and identify a bounded metadata-only stack. Compare with a worker-thread failure retrieved via a Future. Explain why no task/worker should be left running after investigation.
- **Q09-I2.** A service operator proposes exposing an unauthenticated debugger port or attaching to a production PID because a local reproduction did not work. Write a refusal and a safer plan: sanitized reproduction, scoped logs or stack snapshots, explicitly authorized isolated target, OS policy, bounded time and supervised cleanup. Contrast `pdb`, `faulthandler` and a third-party debugger such as debugpy at the awareness level; do not open a listener or attach to an actual service.
- **Q09-P.** Predict the exception chain and ordered traceback function names for the original cause. Explain how the translated exception differs from the root cause. Run only with these synthetic inputs. Use the printed names as evidence, not a full traceback dump.

```python
import traceback

def divide():
    return 12 / 0

def load():
    try:
        return divide()
    except ZeroDivisionError as exc:
        raise ValueError("synthetic batch") from exc

try:
    load()
except ValueError as exc:
    cause = exc.__cause__
    print(type(exc).__name__, type(cause).__name__)
    print([row.name for row in traceback.extract_tb(cause.__traceback__)])
    traceback.clear_frames(cause.__traceback__)
    traceback.clear_frames(exc.__traceback__)
    del cause
```

- **Q09-A1.** Reproduce and diagnose a fixed parser that divides a synthetic total by a zero count. Capture prediction, local post-mortem session, the relevant frame/function and synthetic count, correct the validation rule, and write regression tests for valid, zero, negative and invalid-type counts. Verify that diagnostics omit all raw record content. Exit the debugger and release references. Use a local controlled terminal; the observer must never run on unrelated processes.
- **Q09-A2.** Design an authorization and lifecycle checklist for a hypothetical Python 3.14+ remote debugging experiment. Include owned disposable child identity, approved runtime, permission check, fixed data, local communication boundary, timeout, interrupt/cleanup and exit verification. Demonstrate the supervisor timeout with a harmless sleeping child you own; actual attachment is optional under the project rules and must be marked Not run if unavailable or unauthorized. Do not implement privilege escalation or protection bypasses.

## 12. Lesson 27.10 — `sys.monitoring` and tracing hooks

Review [10-sys-monitoring-and-tracing-hooks.md](SC04-Runtime-Debugging-Monitoring-and-Tracing/10-sys-monitoring-and-tracing-hooks.md).

- **Q10-F1.** Contrast `sys.settrace`, `sys.setprofile`, thread-specific hooks and `sys.monitoring` (PEP 669). Explain global versus local trace functions, event categories, callback signatures, code-object filtering and the interpreter-wide monitoring namespace. Which mechanisms can observe native-call events and which should not be treated as complete native profiling?
- **Q10-F2.** Explain monitoring tool IDs, global/local event masks, callback registration, `DISABLE`, restart semantics and ownership. Compare 3.13 explicit cleanup with the documented 3.14 `clear_tool_id`/`free_tool_id` behavior. Why are callbacks still a performance and failure risk even for low-impact monitoring?
- **Q10-I1.** Map `PY_START`, `PY_RESUME`, `PY_YIELD`, `PY_RETURN`, `PY_UNWIND`, `RAISE` and `EXCEPTION_HANDLED` to a generator or failing function's lifecycle. Explain the difference between a call and a resume. Compare a `BRANCH` observation with 3.14 left/right events. Do not assume exact event ordering for unobserved paths or releases.
- **Q10-I2.** A trace experiment receives line events but no legacy opcode callbacks, despite setting `f_trace_opcodes`. Design a minimal isolated reproduction, verify flag and target code identity, inspect tagged implementation and distinguish a missing event from a zero event count. Propose a separate instruction-monitoring experiment if supported. The previous baseline finding is unresolved; do not claim one API's success resolves the other.
- **Q10-P.** Predict the result and event names for a single normal function invocation. Exclude unrelated code by identity. Explain why restoring the previous trace matters and why this example is not a concurrent tracing configuration. Compare `sys.gettrace()` before and after.

```python
import sys

def target(x):
    return x + 1

seen = []
def trace(frame, event, arg):
    if frame.f_code is target.__code__:
        seen.append(event)
        return trace
    return None

previous = sys.gettrace()
try:
    sys.settrace(trace)
    result = target(2)
finally:
    sys.settrace(previous)
print(result, seen, sys.gettrace() is previous)
```

- **Q10-A1.** Implement a scoped observer for a fixed validation function with success and error outcomes. Use bounded counters, code-object filtering and no arguments, return values, locals, frame references or arbitrary exception messages in reports. Use `sys.monitoring` when present and a separately scoped wrapper when absent. Test exact selected start/return/unwind counts, capability absence, existing tool ownership, partial setup failure, exception cleanup, reacquisition and absence of callbacks after exit. If the supported monitoring API fails, report the failure rather than silently labeling it unavailable.
- **Q10-A2.** Compare uninstrumented, traditional tracing, local monitoring and profiling configurations for the same synthetic computation. Predict independent output and call counts, choose specific event sets and label differences, measure uninstrumented correctness first, preserve raw balanced-order trials and compute overhead. Explain observer effects, event-volume complexity, callback failures and why equal results do not prove equal observation coverage. Restore owned state under a test harness.

## 13. Lesson 27.11 — CPython vs language guarantees and other implementations

Review [11-cpython-vs-language-guarantees-and-other-implementations.md](SC05-Implementation-Guarantees-and-Version-Specific-Builds/11-cpython-vs-language-guarantees-and-other-implementations.md).

- **Q11-F1.** Classify language guarantees, documented standard-library APIs, interpreter-specific features, release/build-specific implementation details and empirical observations. Give examples involving dictionary ordering, identity of independent integers/strings, object finalization, reference counts, bytecode and memory allocation.
- **Q11-F2.** Compare CPython, PyPy and other implementations at an architectural-awareness level. Contrast reference-management strategies, moving GC, JIT, platform integration and extension compatibility. Why does an alternative implementation's documented behavior not establish its current release or actual behavior in your deployment?
- **Q11-I1.** Review a cache that uses integer `is` comparisons, `sys.getrefcount` as an ownership test, destructor timing to close files, and exact opcodes as a correctness oracle. Identify each portability issue, design a language-level contract and separate diagnostic adapters. Explain why `with` and explicit cleanup differ from relying on finalization.
- **Q11-I2.** Compare Python-language version, implementation version, wheel tag, ABI and architecture. Design a cross-runtime test matrix distinguishing same observable behavior, documented support, installed package availability and actual native import/operation tests. Explain why a compatible wheel tag does not prove all runtime semantics.
- **Q11-P.** Predict the identity and ordering outputs. Identify what is guaranteed (for supported modern Python) and what can vary across runs/builds. No address recording. Explain why updating an existing key differs from deleting and reinserting it.

```python
x = [1]
y = [1]
a = {"a": 1, "b": 2}
a["a"] = 3
print(x == y, x is y)
print(list(a))
del a["a"]
a["a"] = 4
print(list(a))
print(int("42") is int("42"))
```

- **Q11-A1.** Implement an ordered metadata registry using portable value keys, deterministic cleanup via a context manager, independent snapshot copies and explicit input validation. Add a separately scoped optional CPython diagnostic that never changes business results. Test ordering after update/reinsert, duplicate keys, invalid scores, aliasing, exception cleanup and missing capability. Do not assert exact object sizes or implementation-specific finalization in domain tests.
- **Q11-A2.** Prepare an interpreter-selection ADR for a service using pure Python and one native numerical library. Establish workload, warm-up and memory constraints, ABI/package support, actual smoke/semantic tests and rollback. If PyPy or another runtime is unavailable, record the documentation and planned checks rather than manufacturing a comparison. Define what additional evidence would justify a CPython-specific optimization.

## 14. Lesson 27.12 — Version-specific runtime features and optional builds

Review [12-version-specific-runtime-features-and-optional-builds.md](SC05-Implementation-Guarantees-and-Version-Specific-Builds/12-version-specific-runtime-features-and-optional-builds.md).

- **Q12-F1.** Explain release families, patch versions, feature maturity, build configuration versus startup settings, normal versus debug builds, `-X dev`, `-O`, PGO/LTO awareness and optional allocators. Why do development-mode timings not compare independently compiled debug/release builds?
- **Q12-F2.** Explain standard GIL, optional free-threaded and JIT builds, per-interpreter GIL, monitoring and remote-debugging capabilities. Distinguish compile-time support, runtime enablement, current activation, extension compatibility and observed operation. Describe Stable ABI, Limited API, `abi3`, free-threaded ABI and the documented 3.15 `abi3t` changes without implying that every extension supports them.
- **Q12-I1.** Construct a compatibility matrix for CPython 3.12–3.15 with standard/debug builds, `sys.monitoring`, per-interpreter GIL C API, free threading, JIT, JIT probes, public subinterpreter API, PID-based `pdb` attachment and free-threaded Stable ABI. Record maturity, conditions, sources and test status separately. Check release status at assessment time. Where unavailable, use Not run or Unknown; do not claim universal feature support based on version.
- **Q12-I2.** A deployment reports a free-threaded build flag of one and live GIL enabled; a second reports no `sys._jit`. Interpret both without conflating build support and live state. Plan a trusted dependency smoke test, ABI/platform check, correctness suite, fallback and rollback decision. Explain why feature probes may themselves have observer effects.
- **Q12-P.** Predict the probe states on the baseline, then observe them. Explain the distinction between `None` and `False`, and why no JIT probe does not prove that a compiled JIT is absent. Do not invoke a JIT-active probe in a hot loop.

```python
import sys
import sysconfig

probe = getattr(sys, "_is_gil_enabled", None)
print(sysconfig.get_config_var("Py_GIL_DISABLED"))
print(probe() if callable(probe) else None)
print(hasattr(sys, "monitoring"), hasattr(sys, "_jit"))
```

- **Q12-A1.** Implement a capability adapter that selects a monitored validation observer only when the interface and an owned tool ID are usable; otherwise use an explicit portable wrapper for a documented absence/conflict. Distinguish unknown, unavailable, disabled, active and failed. Test dependency absence, wrong ABI as a synthetic record (not by loading an incompatible extension), capability conflict, partial setup exception, count equality and cleanup. Do not use broad exception handling to convert real failures into successful fallback.
- **Q12-A2.** Design a two-runtime deployment acceptance experiment with same source/input, independent oracle, fixed workload, startup and warmed timings, memory metrics, version/build fingerprints, dependency/ABI matrix and security constraints. Define the release gate and rollback on incorrect behavior, missing mandatory capability or failed cleanup. If optional binaries are not installed, perform same-binary startup-mode comparison only and label it accurately; leave actual build comparison Not run.

## 15. Integrated engineering cases (advanced)

These cases connect the individual lessons without replacing the original project. Answer with diagrams, independent predictions, actual evidence when required, tests and decision justification. Avoid introducing new architecture or requirements into the curriculum repository itself. The reviewer should choose a fresh variant of each assessed case.

- **X01 — Compilation, runtime and imports.** A trusted synthetic module contains a function referencing a missing global; its top-level code defines the function without calling it. Predict compilation, initial import, cache state and later function invocation. Contrast with syntax-invalid source and a module that imports a successful dependency then raises during initialization. Create a temporary fixture and regression tests. Identify which operations execute code and when the module is cached or removed. Map evidence to M27-A2–A4.
- **X02 — Inference preprocessing correctness before speed.** Use the original project's `aggregate(n)` contract, including exact integer type and bounds `0..10000`, and no formula in the production implementation. Predict results and ordinary `add` call counts for `n=0, 1, 37, 10000`; predict the effect of an addend-two mutation, and test `True`, `-1`, `10001` and a noninteger. Derive the progression independently. Compare cold/warm listing and profile with a changed workload; treat opcode and time as observations. Preserve tests across optimization. Map M27-A2, A3, A6 and A8.
- **X03 — Memory retention investigation.** A hypothetical batch worker's traced current allocation falls from 640 KiB to 80 KiB after completion, but RSS remains 24 MiB. Compute the traced-current decrease in KiB and percent. Explain why the RSS observation does not establish a leak or the amount of native memory. Design a weak-reference and snapshot test to distinguish application ownership from allocator retention. Record units, actual measurements, version/build, bounds and cleanup. Map M27-A4, A6 and A7.
- **X04 — Concurrency, isolation and deployment.** A pure-Python worker uses two threads and a shared counter without locks; a native inference dependency is not verified on free-threaded CPython or public subinterpreters. Propose a race test, invariant-preserving design, compatible concurrency architecture and matrix with separate interpreter/process resources. Estimate theoretical Amdahl speedup for 60% parallelizable work and two workers, then identify measured evidence needed. Do not claim security isolation from subinterpreters or assume extension compatibility. Map M27-A3, A7 and A8.
- **X05 — Monitoring and safe teardown.** Review the hypothetical sequence `use_tool_id -> register_callback -> set_local_events -> target() -> free_tool_id`. Identify missing ownership checks, partial setup handling, exception path, explicit mask and callback cleanup in 3.13, and negative tests. Implement a disposable corrected version for a fixed function and verify callback absence after cleanup and a second tool acquisition. Add a test ensuring foreign ownership is not modified. Map M27-A5 and A8.
- **X06 — Debugging and privacy.** A synthetic parser failure report includes raw locals, absolute paths, full environment, exception text and a retained traceback. Design a minimal export schema with code identity used only in-process, allowlisted function names/type names and no raw values. Demonstrate local post-mortem evidence and cleanup; reject remote attachment where authorization or support is missing. Include synthetic-secret and exception-chain regression tests. Map M27-A1, A4 and A5.
- **X07 — Performance and evidence critique.** The following numbers are **hypothetical**, not measured: five uninstrumented samples 90, 95, 100, 105, 110 µs; five local monitoring samples 110, 115, 120, 125, 130 µs; five tracing samples 195, 200, 205, 210, 215 µs. Calculate medians, ratios and relative overhead using the same baseline. If event masks differ, which comparisons are defensible? Describe ordering, warm-up, noise, setup inclusion and units; design a bounded actual experiment and raw evidence record with equivalent semantics. Map M27-A3, A5 and A6.
- **X08 — Compatibility and evidence audit.** A report asserts `sys._jit` absent means JIT disabled, claims PyPy tested from CPython output, claims a documented subinterpreter API proves support on every host, and cites a branch-tip source as exact 3.13.5 behavior. Classify each error, replace it with scoped evidence and a compatibility matrix, and give a release-tag-specific source plan. Include the original known legacy opcode discrepancy as an unresolved item unless you actually verify it. Map M27-A1, A7 and A8.
- **X09 — AI-generated instrumentation review.** A coding agent deletes the invalid-input test, mocks the counted function, adds a blanket `except Exception` that claims fallback success, and exports a hidden environment variable. Write a code-review rejection, independently restore the original oracle and tests, add at least three held-out cases, and perform a disposable lifecycle or count mutation. Save the diff, actual failed test output, restoration and full rerun. Defend without AI. Map M27-A3, A5 and A8.
- **X10 — Independent investigation and defense.** Given a fresh synthetic failure selected by a reviewer (one changed input, one changed capability or one changed ownership condition), produce a small reproducible analysis spanning source/bytecode, frames, import or allocation state, instrumentation, and runtime compatibility. Start with a closed-notes prediction, decide what observation is necessary, run correctness tests first, record actual results, justify trade-offs and limitations, and independently correct a defect. Use two new evidence directories for reproducibility. Explain what you did not test. Map M27-A1–A8; this case is a practice defense, not a substitute for the project acceptance procedure.

## 16. Coverage map and self-review

Each group contains two foundational questions, two intermediate analytical questions, one executable prediction and two independent advanced questions. The eight original questions remain intact and the ten integrated cases assess transfer and trade-offs. Total: 102 numbered prompts (8 original + 12 × 7 lesson prompts + 10 integrated); the 12 P prompts are included in the total, not extra items. Subparts are not separately counted.

| Topic group | Primary competence | Project evidence relationship |
|---|---|---|
| Q01 | Compilation, AST and code objects | A2, A3, A7 |
| Q02 | Bytecode, stack, control flow | A2, A3, A6 |
| Q03 | Frames, evaluation and lifecycle | A4, A5 |
| Q04 | Import discovery/cache/identity | A1, A4 |
| Q05 | Allocators, identity, memory metrics | A4, A6, A7 |
| Q06 | GIL, synchronization and interpreters | A3, A7, A8 |
| Q07 | Specialization, JIT and measurement | A2, A6, A7 |
| Q08 | Runtime introspection and privacy | A1, A7 |
| Q09 | Local debugging and authorized attachment awareness | A4, A5 |
| Q10 | Trace/profile/monitor and teardown | A5, A6 |
| Q11 | Portability and deterministic resource management | A3, A7 |
| Q12 | Optional builds, feature/ABI compatibility | A1, A7 |
| X01–X10 | Integrated verification and defense | A1–A8 collectively |

A1–A8 abbreviate M27-A1–A8 in this table; the project specification and completion gate retain their full authoritative wording. Use the six module rubric dimensions in the completion gate; do not turn question counts into an alternative passing threshold. For each item, the reviewer checks accuracy, evidence, appropriate boundary/negative cases, safe resource use, version qualification and independent explanation. A wrong qualitative prediction must be corrected even if the script ran. A missing mandatory capability is Blocked, not passed. Optional Not run requires a reason and a capability/knowledge record. A safety or correctness failure cannot be offset by strong performance reasoning. Do not treat the question bank as authorization to proceed to a subsequent stage.

### 16.1 Learner progress ledger

| Group | Initial prediction recorded | Evidence / explanation | Revision / holdout | Reviewer status |
|---|---|---|---|---|
| R01–R08 | | | | Not assessed |
| Q01 | | | | Not assessed |
| Q02 | | | | Not assessed |
| Q03 | | | | Not assessed |
| Q04 | | | | Not assessed |
| Q05 | | | | Not assessed |
| Q06 | | | | Not assessed |
| Q07 | | | | Not assessed |
| Q08 | | | | Not assessed |
| Q09 | | | | Not assessed |
| Q10 | | | | Not assessed |
| Q11 | | | | Not assessed |
| Q12 | | | | Not assessed |
| X01–X10 | | | | Not assessed |

### 16.2 Remediation and progression

Revisit the exact linked lesson for each failed prediction. Reproduce with a new bounded fixture, explain the correction without notes, retain both original and corrected evidence, and ask the reviewer for a fresh holdout. For a claim about bytecode or a private implementation API, identify the correct release-tag source or explicitly mark the unavailable verification; for a failed cleanup or privacy check, contain the issue and retest before proceeding. Where a prerequisite was missing, revisit it before reattempting. Reuse the original project test and defense requirements, not this bank as a replacement. After independently satisfying these activities, the integrated project and all module/stage gates, request review under [completion-gate.md](completion-gate.md). No learning or progression approval is prefilled.
