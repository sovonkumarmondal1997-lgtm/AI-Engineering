# 14 — GIL, Free-Threaded Python and Version-Dependent Behaviour

**Discipline:** 02-Python Programming & DSA  
**Stage:** 01-Programming & Computational Thinking  
**Category:** C06-Concurrency, Parallelism and Performance Engineering  
**Module:** 19-Concurrency-Parallelism-and-Asynchronous-Python  
**Subcategory:** SC01-Concurrency-Models-and-Runtime-Constraints  
**Scheduled position:** 03/37 (category), 03/21 (module)  
**Baseline:** CPython 3.13; comparison target CPython 3.14; standard library only for required labs  
**Suggested learning time:** 4–6 hours, excluding installation and prerequisite remediation.

## 1. Purpose and learning outcomes

Suppose an ML engineer has eight independent CPU-heavy preprocessing jobs and four usable CPU cores. Adding four Python threads barely changes total elapsed time. Yet another engineer uses threads to hash large buffers and gets a substantial improvement on the same interpreter. A third engineer installs free-threaded Python and sees the interpreter revert to GIL-enabled operation when importing a library. These observations are not contradictions. They concern different execution mechanisms, interpreter configurations and workloads.

This lesson supplies the mental model needed to explain these outcomes. You will inspect the interpreter, distinguish runtime facts from Python language guarantees, measure three equivalent workloads, reproduce a lost update, and plan a controlled migration. You will not implement a Python interpreter or a C extension here.

By the end, you should be able to:

- Explain the role and history of CPython's Global Interpreter Lock (GIL) and why it matters for ordinary threads running Python code.
- Trace a thread through Python execution, a blocking operation or GIL-releasing native computation, and return to Python execution.
- Explain why GIL-enabled threads can overlap I/O and sometimes compute in parallel, without promising speedup.
- Distinguish Python language semantics, CPython implementation behavior, build ABI, actual GIL status and library-specific safety.
- Explain the free-threaded option in 3.13 and its supported-but-optional status in 3.14; recognize PEP 703 and PEP 779.
- Identify an interpreter and audit dependencies before and after imports.
- Demonstrate why a shared-state invariant needs synchronization regardless of GIL state.
- Compare wall time, process CPU time, throughput, speedup and resource trade-offs; document untested configurations without guessing.
- Defend a concurrency choice and a compatibility/rollback plan for an AI engineering workload.

Learning sequence: **revise → draw → predict → inspect → implement → test → measure → compare → modify independently → defend**.

## 2. Prerequisites and readiness

| Prior material | Required understanding | Remediation |
|---|---|---|
| [19.01 — Concurrency Vocabulary](01-concurrency-vocabulary.md) | Thread vs process; simultaneous execution vs overlapping lifetimes | Draw two runnable threads on one core. |
| [19.02 — Workload Classification](02-io-bound-vs-cpu-bound-work-and-choosing-a-concurrency-model.md) | CPU-bound vs waiting; speedup; overhead; worker limits | Classify a file-download/parse pipeline and compute its batch throughput. |
| Computer Fundamentals | CPU cores, logical CPUs, OS scheduling, address space and memory | Explain why separate processes may have different values for the same global name. |
| C01 Modules 03–05; C03 Modules 10 and 13 | Functions, loops, names, mutability, shared references, object lifetime | Trace `a = []; b = a; b.append(1)` and explain the alias. |
| C02 Modules 06 and 14; C04 Module 08; C05 Module 09 | Exceptions, duration measurement, main guard, test execution | Run a local Python script and a unit test; explain `try/finally`. |
| C07 runtime bridge (awareness only) | Interpreter vs language, object lifetime and compiled code | Read the introductory explanation below; detailed CPython internals belong to Module 27, not a prerequisite to complete in advance. |

Readiness questions: Does having four CPU cores mean four Python threads always run Python instructions simultaneously? Can two threads in one process refer to the same object? What is the difference between elapsed time and CPU time? Why should tests assert results rather than the order of incidental print statements? If uncertain, revisit the listed owners before attempting the labs.

## 3. Python, CPython and the GIL from first principles

### 3.1 Language versus implementation

Python is a language: its syntax and semantics describe programs. CPython is one implementation of that language, written largely in C. Other implementations can use different execution techniques and synchronization rules. A claim about CPython's GIL is not automatically a claim about every implementation of Python.

A simplified execution path for a Python function:

```text
.py source → parsed/compiled code object → interpreter evaluates instructions
                                                │
                                                ├─ Python object operations
                                                ├─ calls to built-in/native code
                                                └─ OS operations through libraries
```

Bytecode is an instruction representation used by CPython; its exact instruction set, specialization and scheduling checkpoints are implementation details. A source-level expression is not necessarily one bytecode instruction, one CPU instruction or one indivisible transaction. The physical CPU executes machine instructions in the interpreter or native library, not Python source text directly. Detailed bytecode and object layout are deferred to C07.

### 3.2 What is the Global Interpreter Lock?

In the ordinary GIL-enabled CPython configuration used in this module, a thread must hold the interpreter's GIL to execute Python bytecode. In the usual single-interpreter process this means that, at a given moment, at most one of its threads executes Python bytecode under that GIL. The lock also coordinates access to many CPython runtime operations involving Python objects. It is not an OS-wide lock or a CPU resource limit.

Historically, a broad interpreter lock simplified coordinating shared runtime data, including object reference management and the C extension ecosystem, and avoided imposing fine-grained locking on many common operations. This made single-thread execution relatively efficient but restricted scaling of threaded pure-Python computation. It was a runtime engineering trade-off, not a guarantee that application code is safe.

A thread's local variable slots are distinct, but the objects referenced by those variables may be shared. For example, two worker functions may both point to one dictionary. CPython's conventional runtime must protect its own internal bookkeeping; the application must separately protect its business rules.

**Scope caveat:** independent processes have separate interpreter runtimes; CPython also supports configurations involving subinterpreters and separate interpreter locks. Those are not the same as multiple threads in the ordinary single-interpreter application used in this lesson. Subinterpreter architecture is out of scope here.

### 3.3 Relationship to operating-system scheduling

The OS schedules runnable native threads. A runnable CPython thread may still need the GIL before it can execute Python instructions. A thread that waits for the GIL or an OS resource may be descheduled. The OS can preempt a thread even while it holds the GIL; that does not immediately let another thread execute Python bytecode. CPython manages lock handoff at implementation-dependent opportunities. Neither fairness nor exact execution order follows from the existence of the GIL.

```text
Two cores, two CPU-heavy Python workers, one conventional interpreter
Time →       t0             t1             t2
Thread A     [Python / GIL] [waiting.....] [Python / GIL]
Thread B     [waiting.....] [Python / GIL] [waiting.....]
Core 2       may run other native or OS work; not B's Python while A owns GIL
```

This is an illustrative schedule, not a trace of a particular machine. `sys.getswitchinterval()` reports the interpreter's ideal thread-switch interval in seconds; it is not a deadline, quantum guaranteed by the OS, or safe synchronization mechanism. Do not change it to make a race disappear. Longer native calls or scheduling conditions can change observed handoff timing.

### 3.4 CPU-bound threads

A loop performing millions of Python integer operations typically spends much of its time executing interpreter-managed work. Threads can share that work and remain concurrent, yet ordinary GIL-enabled threads cannot execute those Python bytecode streams simultaneously in one interpreter. Thread scheduling, contention and dispatch may increase elapsed duration. A small observed improvement can arise from variability or workload details; do not claim that every threaded CPU workload must be slower.

For independent sufficiently large pure-Python CPU jobs, consider processes (separate runtimes, but startup and serialization costs), an appropriate native/vectorized library, or a validated free-threaded interpreter. For tiny work, sequential execution may win. Reuse File 02's measurement-first process.

## 4. When GIL-enabled threads can still make progress

### 4.1 Waiting for I/O

Many CPython library operations release the GIL around appropriate blocking system calls. The worker waits for the OS or another device; another thread can execute Python while it is waiting. This does not transform the caller's synchronous operation into an async API. It also does not make the external resource faster.

```text
Thread A: [Python] [---- blocking wait; GIL released ----] [Python]
Thread B:          [Python] [---- wait ----] [Python]
```

`time.sleep()` simulates waiting in the lab. It is not a measurement of network, disk, DNS or database performance. Real I/O may also spend time in Python decoding, validation or compression. A third-party library can retain the GIL in operations you expected to release it; consult its documentation and measure the actual workload.

### 4.2 Native computation

Compiled library code can carry out work without executing Python bytecode. When it has an appropriate contract with the CPython runtime, it can detach its thread state and release the GIL while performing computation that does not require unsafe access to Python objects. Other threads may execute Python or independent native computation during that interval. The native code must follow the runtime's API and ownership rules before accessing Python objects again.

```text
Thread A: [Python] [native computation without GIL] [Python]
Thread B:          [Python] [native computation without GIL] [Python]
Core 1:             native A ──────────────────────
Core 2:                       native B ────────────
```

Examples: large-buffer `hashlib` hashing and appropriate `zlib` compression operations. In CPython's documented `hashlib` interface, supplying at least 2048 bytes in one constructor or `update()` call allows the GIL to be released during the hashing operation. This does not mean every operation on a hash object is GIL-free or that it is safe to update the same hash object concurrently. Give each job its own hash object; share only immutable input. Some ML libraries release the GIL in numerical kernels or create their own native worker pools. Python callbacks can require the GIL again. Verify the specific library, operation, version and dtype rather than assuming all operations are equivalent.

Extension-level awareness: the conventional C API has mechanisms such as `Py_BEGIN_ALLOW_THREADS` / `Py_END_ALLOW_THREADS` to delimit appropriate work without the GIL. These are C API macros, not Python syntax. Detachment is also relevant in free-threaded builds. Do not attempt to call them through arbitrary FFI. C extensions and their lifetime and ABI rules belong to Modules 21 and 27.

### 4.3 Why async is a different axis

Asyncio typically schedules tasks cooperatively in one event-loop thread. A free-threaded interpreter does not make several coroutine bodies in that single loop execute simultaneously. A blocking call or CPU-heavy loop can still stall that loop. The GIL and async scheduling solve different problems; offloading, bounded execution and explicit task ownership remain necessary. Files 07–09 cover those mechanisms.

## 5. The GIL does not guarantee thread safety

### 5.1 Invariants and compound operations

An invariant is a rule that must remain true at a defined boundary. If a service has an accepted-job counter, two accepted jobs must increase it by two. Consider this conceptual sequence:

```text
Initial counter = 0
Worker A reads 0
Worker B reads 0
Worker A writes 0 + 1
Worker B writes 0 + 1
Final counter = 1 (incorrect; expected 2)
```

Both threads could have held the GIL while executing their own individual Python operations. The complete read/compute/write transaction was not exclusive. Do not assume that a single-line `counter += 1` always loses updates or is always atomic. CPython behavior can depend on version, type, callbacks and scheduling. The correct argument is that there is no applicable transaction guarantee from the GIL alone.

A second example is checking whether a job ID exists in a dictionary and then inserting it and starting work. Another thread can pass the check before the first inserts; even if the dictionary's internal operations are individually protected, the check-and-act application contract is violated. A lock should cover the whole invariant-changing region, not only the final assignment. For external side effects, a local lock alone does not supply cross-process or distributed idempotency.

### 5.2 Synchronization choices

| Strategy | What it provides | Limit |
|---|---|---|
| Immutable input, per-worker results | Reduces shared mutable state | Cannot make external side effects independent |
| `threading.Lock` | Mutual exclusion for cooperating threads | Wrong lock scope/order can stall work |
| Message passing / bounded queue | Explicit transfer of ownership | Queue and result retention must be bounded |
| Process isolation | Separate ordinary Python heaps | IPC and shared resources still require contracts |

Use `with lock:` to release the lock even when an exception unwinds the block. Keep critical sections small; do not hold locks during unnecessary I/O, waits or calls into unknown code. In the controlled demonstration later, a barrier forces a known interleaving. It must never be placed inside the critical section where a second participant would need the same lock. File 05 owns comprehensive races, deadlocks, conditions and thread-safety testing.

## 6. Free-threaded CPython

### 6.1 What changes and what does not

A free-threaded CPython build is designed to allow Python threads to execute Python code simultaneously when the GIL is disabled, subject to available hardware, scheduling, dependency compatibility and workload independence. Removing one global serialization mechanism does not remove all synchronization. CPython uses different internal coordination mechanisms for runtime data, such as object-level synchronization and changes to reference management, to preserve interpreter correctness. The implementation details belong to Module 27.

```text
GIL enabled, same interpreter:       GIL disabled, sufficient resources:
Thread A ── Python ───┐             Core 1: Thread A ── Python ──
Thread B waits ───────┘             Core 2: Thread B ── Python ──
                                     Shared application state → still needs coordination
```

Free threading can expose bugs in programs that accidentally relied on earlier scheduling patterns. Built-in containers in current free-threaded CPython protect internal integrity using synchronization; historical behavior of Python built-ins is not a universal promise for concurrent mutation or compound operations. Sharing an iterator between threads, for instance, is generally unsafe. Avoid inspecting a frame's locals while that frame is executing in another thread. A supported build is not a certification of any application or extension.

### 6.2 Version matrix and PEPs

PEP means Python Enhancement Proposal. PEP 703 describes making CPython's GIL optional, with changes to runtime internals. PEP 779 establishes criteria for advancing free threading to supported status. The distinction between supported and default is important.

| CPython release | Conventional build | Optional free-threaded build | Scope |
|---|---|---|---|
| 3.12 | Ordinary GIL-enabled build | No official 3.13-style free-threaded build | Historical comparison; per-interpreter GIL is a separate feature |
| 3.13 | Default | Experimental | Roadmap baseline and optional lab target |
| 3.14 | Default | Supported, still optional | Comparison target; support is not a guarantee for every package |

These are the release families selected by the roadmap. Do not extrapolate their defaults to later releases or other Python implementations. Consult documentation for the exact patch version and build when deploying.

### 6.3 Five distinct questions

| Question | Evidence to collect |
|---|---|
| Does this version offer free threading? | Version-specific documentation and release family |
| Is this executable built to support it? | `sysconfig.get_config_var('Py_GIL_DISABLED')` equals 1 for a free-threaded CPython build |
| Is the GIL currently enabled? | `sys._is_gil_enabled()` on supported CPython; `True` means enabled |
| Do all dependencies work safely and with correct ABI? | Package version/build artifacts, compatibility documentation, import checks, correctness tests |
| Is this workload faster or more efficient? | Equivalent workloads, actual measurements, resource limits and repeated evidence |

`sys.version` and `python -VV` can include a free-threading build marker; they describe the executable, not necessarily the runtime state after imports. `sys.implementation.name` identifies the implementation. `sysconfig.get_config_var()` may return `None` for an unavailable configuration key; treat unknown information as unknown. A conventional build commonly reports 0 (or an absent key depending on environment). The leading underscore in `sys._is_gil_enabled()` signals an implementation-specific interface; check availability rather than assuming it exists on older Python or other implementations. Never interpret absence as evidence that the GIL is disabled.

For a free-threaded build, the GIL may be enabled at runtime by the user or by importing an extension that has not declared support. The runtime normally warns on such an import. Recheck the state after imports and during representative workload phases. Do not silence the warning or force the GIL off to make a benchmark look better.

### 6.4 ABI and extension compatibility

ABI (Application Binary Interface) concerns how compiled binaries interact, such as symbol contracts, data layout and calling conventions. Two executables with the same language version may require different compiled extensions. For 3.13/3.14 free-threaded builds, compiled wheels and binary ABI identifiers can contain a `t` suffix (e.g. `cp313t` as an ABI tag, `cp314t` for 3.14). A full wheel also includes a Python tag and platform tag. A package version string alone cannot establish that you have the correct binary.

A pure-Python package may install without a distinct native wheel yet still have unsafe shared-state behavior. A native package may have an importable free-threaded wheel but rely on a dependency that re-enables the GIL. Extension authors explicitly declare free-threaded support, for example via the `Py_mod_gil` module slot for appropriate C module initialization; declaring support does not itself prove the absence of races. The 3.13/3.14 free-threaded C API compatibility rules require build-specific extensions; do not assume an existing conventional stable-ABI (`abi3`) wheel works on these free-threaded builds. Inspect the relevant package and interpreter documentation. Never rename a wheel to bypass compatibility checks or load arbitrary native binaries.

### 6.5 Costs and migration risks

Potential benefits: parallel pure-Python work, fewer process boundaries, less serialization for independent local jobs. Potential costs: per-object synchronization, memory differences, contention, thread scheduling, cache traffic and additional single-thread overhead. In 3.13, some objects live for the interpreter lifetime as part of experimental free-threading design; 3.14 narrows that behavior. Actual memory and performance depend on release/build/workload. Do not treat fewer processes as proof of lower RSS. Allocator, reference-counting and GC mechanics are deferred.

Even with multiple cores, a shared lock, memory bandwidth, CPU quota, serial portion or external rate limit can dominate. Native ML libraries may launch internal threads. If four Python workers each invoke an eight-thread kernel, there may be up to 32 kernel threads, depending on library behavior. Oversubscription can degrade throughput and increase latency. Measure and tune outer and inner parallelism together.

## 7. Prepare the controlled lab

Use a disposable directory outside the curriculum tree. Do not name a script `threading.py`, `sysconfig.py`, `hashlib.py` or another standard-library name. Use an existing trusted Python installation. The mandatory lab needs CPython 3.13+ and its standard library only. No network, paid APIs, model downloads, production data, C compiler or administrative access is required. An optional 3.14 comparison requires a separately installed executable. On supported Windows/macOS installers, free-threaded binaries can be selected optionally; on Linux use a trusted supported distribution or official source installation guidance. Do not replace the system Python or build from untrusted scripts. Check `python -VV` and the executable path first.

```bash
python -VV
python -m venv .venv
```

Activate `.venv` with the normal OS-specific mechanism, or invoke `.venv/bin/python` on POSIX or `.venv\Scripts\python.exe` on Windows. Use the same interpreter for the examples and tests. To compare builds, create a distinct environment from each target executable. On Windows check that the launcher or explicit executable path selects the intended build; executable names differ across distributions.

**Safety envelope:** two threads for counter lab, at most four active workers per benchmark pool, three reused pools (up to seven worker threads resident simultaneously; only one pool is used for a sample), eight fixed jobs per batch, five repetitions, immutable 1 MiB native payload plus per-job copies, no external side effects. Use a 30-second outer subprocess deadline for each script on normal hardware; if a slower environment times out, stop and record rather than increase workload. Timeouts on futures or barriers are not hard thread termination. For a portable outer deadline, from this directory run:

```bash
python -c "import subprocess,sys; subprocess.run([sys.executable,'gil_bench.py'],check=True,timeout=30)"
```

The outer process stops a disposable child if it exceeds the deadline; it is not a general production shutdown strategy. Repeat for the other scripts with the appropriate name. The child has no child processes of its own. Avoid running several benchmark instances in parallel. Record OS, machine, CPU affinity/quota if accessible, power state, and actual interpreter version. Keep output local; redact personal paths before sharing.

## 8. Lab A — identify your interpreter and monitor imports

**Level:** beginner to intermediate. **Problem:** determine what interpreter you are actually running and whether imports alter GIL status. **Inputs:** selected local executable and four fixed trusted standard-library module names. **Outputs:** observed implementation, version, executable, platform, build flag, ABI and GIL snapshots. **Contract:** unknown status is printed as `None`; imports fail visibly rather than silently reporting compatibility. Do not accept untrusted import names. First predict the output for a conventional build, then copy the complete file below.

Save as `gil_probe.py`:

```python
import sys


def gil_state():
    probe = getattr(sys, '_is_gil_enabled', None)
    if sys.implementation.name != 'cpython' or not callable(probe):
        return None
    return probe()


def main():
    print('startup GIL:', gil_state(), flush=True)
    import sysconfig
    import platform
    import importlib

    print('executable:', sys.executable)
    print('implementation:', sys.implementation.name)
    print('version:', sys.version.replace('\n', ' '))
    print('platform:', platform.platform(), platform.machine())
    print('Py_GIL_DISABLED:', sysconfig.get_config_var('Py_GIL_DISABLED'))
    print('SOABI:', sysconfig.get_config_var('SOABI'))
    print('after diagnostics:', gil_state(), flush=True)
    for name in ('hashlib', 'ssl', 'concurrent.futures', 'threading'):
        before = gil_state()
        importlib.import_module(name)  # trusted standard-library modules only
        print(f'{name}: before={before}, after={gil_state()}', flush=True)
    print('final GIL:', gil_state())


if __name__ == '__main__':
    main()
```

Run `python gil_probe.py`. `gil_state()` looks up the supported CPython probe and returns its Boolean result, or `None` if unavailable. Importing the diagnostic modules can itself load dependencies, so capture the earliest practical snapshot before those imports and another afterward. Interpreter startup and site hooks may already have imported modules; the first snapshot is not proof of a completely untouched interpreter. Each subsequent import is checked; an already-imported module may not execute initialization again. Run each critical dependency in a fresh disposable interpreter if attribution matters.

Expected conventional result: `implementation: cpython`, build flag 0 or unavailable, GIL `True` on supported CPython. Expected free-threaded result before compatibility effects: flag 1 and GIL `False` under default free-threaded startup. If a specific free-threaded executable is available, optionally compare its ordinary startup to `python -X gil=1 gil_probe.py` using that executable. This enables the GIL; do not force it off for an unverified extension. `PYTHON_GIL` is the corresponding environment configuration; record existing settings. If the runtime does not support these options, do not use them. An enabled GIL in a free-threaded build is not evidence of a conventional ABI.

**Independent modification:** Add one trusted, already installed project dependency in a new local copy of the script (no installation needed for core labs). Record its exact distribution version (e.g. `python -m pip show <distribution-name>` with the placeholder replaced) and package ABI evidence. Predict, then compare before/after imports and after an actual supported operation. If it is absent, record import failure and stop; do not classify it as tested. A successful import or unchanged GIL state is not a thread-safety test.

**Acceptance:** record actual values, explain the five questions in §6.3 without looking, identify unknowns, and distinguish a build flag of 1 with GIL `True` from the conventional build. Deliver script, command, output and one compatibility decision.

## 9. Lab B — compare pure-Python, waiting and native work

**Level:** intermediate. **Goal:** demonstrate three mechanisms with equal work in sequential and threaded modes. **Inputs:** job IDs 0–7, deterministic loop lengths, fixed sleep duration and synthetic immutable bytes. **Output contract:** an ordered list of exactly eight results identical to the sequential reference; no shared mutable job state. **Non-functional constraints:** bounded finite inputs, pools reused, repeated timings, no speed requirement. **Baseline:** same workload on sequential execution in the same interpreter.

| Workload | Job function | Expected observation on conventional CPython |
|---|---|---|
| Pure Python | Sum squares with a generator expression | Little scalable CPU speedup; overhead/noise possible |
| Simulated waiting | Sleep for 20 ms, return ID squared | Waiting overlaps, process CPU remains small |
| Native hashing | SHA-256 of ~1 MiB twelve times, private hash objects | Native parallelism possible, GIL can remain enabled globally |

Predict the relative behavior of 1, 2 and 4 workers before running. Each native job constructs a local payload including the job ID; the bytes object is immutable, each digest computation owns its hash object, and all modes do the same number of hashes. Repetition is intentional synthetic CPU demand, not a recommendation for a real hashing workflow.

Save as `gil_bench.py` alongside `gil_probe.py`:

```python
import hashlib
import os
import statistics
import time
from concurrent.futures import ThreadPoolExecutor
from gil_probe import gil_state

JOBS = tuple(range(8))
WORKERS = (1, 2, 4)
REPEATS = 5
PAYLOAD = b'x' * (1024 * 1024)


def cpu_job(job):
    return sum(i * i for i in range(150_000 + job))


def wait_job(job):
    time.sleep(0.02)
    return job * job


def native_job(job):
    # Immutable shared input; each call owns its hash object.
    data = PAYLOAD + bytes([job])
    for _ in range(12):
        digest = hashlib.sha256(data).hexdigest()
    return digest


def sample(run, expected):
    before = gil_state()
    start_cpu = time.process_time()
    start_wall = time.perf_counter()
    actual = run()
    wall = time.perf_counter() - start_wall
    cpu = time.process_time() - start_cpu
    if actual != expected:
        raise RuntimeError('result mismatch')
    if gil_state() != before:
        raise RuntimeError('GIL state changed during sample')
    return wall, cpu


def benchmark(job):
    expected = [job(n) for n in JOBS]
    # Pools are created outside measurements; warm each with same workload.
    from contextlib import ExitStack
    with ExitStack() as stack:
        pools = {n: stack.enter_context(ThreadPoolExecutor(max_workers=n))
                 for n in WORKERS}
        runs = {'seq': lambda: [job(n) for n in JOBS]}
        for n, pool in pools.items():
            runs[f't{n}'] = lambda p=pool: list(p.map(job, JOBS))
        for run in runs.values():
            if run() != expected:
                raise RuntimeError('warm-up mismatch')
        observations = {name: [] for name in runs}
        names = list(runs)
        for r in range(REPEATS):
            order = names[r % len(names):] + names[:r % len(names)]
            for name in order:
                observations[name].append(sample(runs[name], expected))
    return observations


def main():
    print('GIL after imports:', gil_state())
    print('logical CPUs:', os.cpu_count(), 'usable logical CPUs:',
          os.process_cpu_count())
    for job in (cpu_job, wait_job, native_job):
        observations = benchmark(job)
        baseline = statistics.median(w for w, _ in observations['seq'])
        for mode, samples in observations.items():
            wall = statistics.median(w for w, _ in samples)
            ratio = statistics.median(c / w for w, c in samples)
            print(f'{job.__name__} {mode}: wall_ms={wall*1000:.3f} '
                  f'speedup={baseline/wall:.3f} cpu/wall={ratio:.3f} '
                  f'raw_ms_pairs={[(round(w*1000, 3), round(c*1000, 3)) for w,c in samples]}')
    print('final GIL:', gil_state())


if __name__ == '__main__':
    main()
```

Run `python gil_bench.py` with the outer deadline in §7. The code uses `ThreadPoolExecutor(max_workers=n)` to manage a fixed pool, `map()` to return results in input order, and `ExitStack` to close all pools on scope exit. These are a preview of File 03 and reuse C03 context-manager knowledge. The finite eight-element input is safe here; the same approach is not bounded submission for an unbounded iterable in 3.13. The lambda default captures the correct pool instead of using the loop variable after it changes. Each pool is warmed outside measurement; all runs are synchronous from the main caller's perspective and retrieve every result. No pool worker waits for work in its own pool.

`perf_counter()` measures elapsed duration including waiting. `process_time()` measures user/system CPU time for the entire current process, including its threads and excluding sleep. The latter is not a measure of remote service time, child-process CPU demand, GPU execution or individual cores. Calculate CPU/wall per sample, then summarize with a median. When it exceeds 1 substantially, the process consumed more than one CPU-second per elapsed second on average during that sample; it is evidence of CPU overlap, not proof that Python bytecode streams ran simultaneously or that specific cores were used. Startup/shutdown of pools, construction of the baseline and result equality checks are outside the timed boundary. The timing includes dispatch, worker computation, allocation inside the job and collection. No per-request latency or memory metric is collected. Rotate run order to reduce order bias; five samples are introductory observations, not a statistically definitive production benchmark. Stop on mismatch or GIL-state change. This does not detect a transient GIL-state change that reverses before the next check.

### 9.1 Worked reasoning and interpretation

For a batch of N jobs and duration T seconds, throughput = N / T jobs/s. Speedup S = T_sequential / T_candidate. Parallel efficiency for p equal worker slots = S / p (a simplified scaling metric, not CPU utilization). Relative elapsed-time reduction = (T_sequential − T_candidate) / T_sequential × 100%. For example, 160 ms → 40 ms yields 4× speedup, 75% reduction, 50 → 200 jobs/s and a nominal efficiency of 1.0 for four workers. For sleeping work, the efficiency figure reflects waiting overlap, not four cores doing computation. CPU/wall of 3.5 means an average of 3.5 CPU equivalents for that process, not 350% of an entire four-core host; under a four-CPU quota the corresponding idealized quota-normalized utilization is 87.5% if the process alone is considered. Quotas and affinity are separate from physical core count.

An illustrative parallel model with serial fraction f = 0.2 and p = 4 gives S_ideal = 1 / (0.2 + 0.8/4) = 2.5. This is Amdahl's Law with no added overhead, fixed work and perfectly divisible parallel work. If synchronization adds 10% of the original elapsed duration, the model becomes 1 / (0.2 + 0.8/4 + 0.1) = 2.0. Real free-threaded performance requires measurements rather than substituting a guessed serial fraction as fact.

### 9.2 Actual reference observation

One execution on Linux x86-64, CPython 3.13.5 conventional build, GIL enabled, five usable logical CPUs visible and a container CPU budget of four CPU equivalents. Five measured repetitions per mode; medians below. The full run is not a proof of compatibility on other builds. No third-party packages were needed.

| Workload | Sequential ms | 1 thread ms | 2 threads ms | 4 threads ms | 4-thread speedup | Median 4-thread CPU/wall |
|---|---:|---:|---:|---:|---:|---:|
| Pure Python | 48.079 | 49.499 | 46.707 | 49.742 | 0.967× | 1.008 |
| Simulated wait | 160.939 | 161.573 | 80.877 | 40.649 | 3.959× | 0.021 |
| Native hash | 57.970 | 66.892 | 31.447 | 16.799 | 3.451× | 3.704 |

Interpretation: the pure-Python example did not demonstrate a meaningful four-thread speedup. The two-thread result is slightly lower than the baseline, and sample ranges overlap; avoid declaring a general CPU improvement. Waiting jobs finished in roughly two waves at four workers; CPU consumption stayed low. Native hashing showed both a substantial elapsed-time reduction and substantial process CPU overlap while the GIL status remained `True`. Its result does not prove every operation in `hashlib` or every C extension behaves similarly. Memory peaks, cold-start costs and production tail latency were not measured.

### 9.3 Independent comparative matrix

Use identical code and workload under separate installed interpreters; do not combine results from unrelated machines as if they were controlled A/B tests. Record actual executable, version/patch, OS, architecture, CPU quota/affinity, dependency versions and wheel provenance. Suggested record (P = pending/unavailable, never zero):

| Target | Build flag | GIL before/after imports and workload | CPU 1/2/4 worker medians | Wait and native medians | Correctness and memory evidence |
|---|---|---|---|---|---|
| 3.13 conventional | 0 in reference | True / True / True | 49.499 / 46.707 / 49.742 ms | See §9.2 | Tests pass in reference; memory P |
| 3.13 free-threaded | P | P | P | P | P |
| 3.14 conventional | P | P | P | P | P |
| 3.14 free-threaded | P | P | P | P | P |
| Optional 3.14 free-threaded with GIL enabled | P | P | P | P | P |

Compare sequential across builds as well as threaded scaling within each build. Free-threaded four-worker speedup against its own slower sequential baseline does not guarantee it beats the conventional deployment. Compare absolute throughput, CPU budget, peak process memory (separate optional measurement using appropriate OS metric), stability and operational cost. If a free-threaded runtime is unavailable, finish the conventional labs and record the comparative practical requirement as pending; do not copy reference numbers into missing cells. Module 21 teaches robust baselines and memory measurements.

**Acceptance:** equivalent results in all modes; preserve all repeats; calculate one speedup and explain CPU/wall; identify timing boundary and at least three confounders; record cleanup and failure evidence in §11. No required timing threshold. Deliver code, raw logs and a short decision note. Challenge: increase loop length by 2× in a copy (maximum 300,000 base iterations, same worker bounds and deadline), rerun and compare scaling without changing correctness expectations or excluding inconvenient observations.

## 10. Lab C — demonstrate and protect a shared invariant

**Level:** intermediate. **Problem:** two accepted jobs must increment a counter exactly twice. **Inputs:** two worker calls and a Boolean selecting controlled unsafe or protected logic. **Output:** final counter. **Contract:** both workers complete, errors reach caller, protected counter = 2, forced unsafe counter = 1. This is a synthetic lost-update schedule, not production code or a claim about the atomicity of a particular bytecode. Two threads, finite operations, barrier timeout of 2 seconds and outer deadline of 30 seconds.

Save as `gil_counter.py`:

```python
from concurrent.futures import ThreadPoolExecutor
from threading import Barrier, Lock


def counter_demo(protected):
    value = 0
    ready = Barrier(2, timeout=2)
    lock = Lock()

    def worker():
        nonlocal value
        if protected:
            ready.wait()  # never wait at this barrier while holding lock
            with lock:
                value = value + 1
        else:
            old = value
            ready.wait()  # force both workers to read before either writes
            value = old + 1

    with ThreadPoolExecutor(max_workers=2) as pool:
        futures = [pool.submit(worker) for _ in range(2)]
        for future in futures:
            future.result(timeout=3)
    return value


def main():
    print('forced lost update:', counter_demo(False))
    print('protected result:', counter_demo(True))


if __name__ == '__main__':
    main()
```

Run `python gil_counter.py`. In the unsafe branch, each worker stores a local snapshot before waiting at a two-party barrier. Both snapshots must contain 0 before either can write. Each then writes 1. The final result is 1 regardless of who writes first. The barrier is a deliberate scheduling control for the lab, not an application fix. In the safe branch, both workers reach the barrier before either acquires the lock. The lock covers the full read/add/write sequence; one worker writes 1, then the other reads 1 and writes 2. The context manager releases the lock. `nonlocal value` binds the enclosing variable, so both workers operate on that same binding. `future.result(timeout=3)` retrieves worker failures and limits this wait; it does not forcibly terminate a worker. Pool exit waits for owned threads. A broken barrier can raise `BrokenBarrierError`; propagate failure, let scope exit, and investigate instead of hiding it.

Expected and observed reference:

```text
forced lost update: 1
protected result: 2
```

Repeat on each available interpreter build. The same result is expected even with the GIL disabled because the barrier forces the dependency order, but it remains unverified for configurations not executed. Do not place `ready.wait()` inside `with lock:`. Doing that would cause one participant to wait while the other cannot acquire the lock, and the barrier would eventually break. Do not execute deliberately unbounded deadlocks. A correct lock-protected counter proves only this tested invariant under these conditions, not blanket thread safety.

**Acceptance:** explain every interleaving, identify the critical section, reproduce both outcomes, run the tests, then design a different check-and-act example independently. Keep the worker count fixed. Deliver actual result and a diagram. If a run fails with a timeout, retain the trace and rerun in a fresh disposable process only after fixing the cause.

## 11. Verification, failure paths and troubleshooting

Save as `test_gil.py` in the same directory:

```python
import hashlib
import threading
import unittest
from concurrent.futures import ThreadPoolExecutor
from gil_bench import JOBS, cpu_job, wait_job, native_job, PAYLOAD, sample
from gil_counter import counter_demo
from gil_probe import gil_state


class TestGILExamples(unittest.TestCase):
    def test_cpu_reference(self):
        for n in JOBS:
            k = 150_000 + n
            self.assertEqual(cpu_job(n), (k-1)*k*(2*k-1)//6)

    def test_equivalent_outputs(self):
        for job in (cpu_job, wait_job, native_job):
            expected = [job(n) for n in JOBS]
            with ThreadPoolExecutor(max_workers=4) as pool:
                self.assertEqual(list(pool.map(job, JOBS)), expected)

    def test_wait_and_digest(self):
        self.assertEqual(wait_job(3), 9)
        self.assertEqual(native_job(0), hashlib.sha256(PAYLOAD+b'\x00').hexdigest())

    def test_counter(self):
        for _ in range(5):
            self.assertEqual(counter_demo(False), 1)
            self.assertEqual(counter_demo(True), 2)

    def test_mismatch_and_worker_failure(self):
        with self.assertRaises(RuntimeError):
            sample(lambda: [0], [1])
        def fail():
            raise ValueError('synthetic worker failure')
        before = set(threading.enumerate())
        with self.assertRaises(ValueError):
            with ThreadPoolExecutor(max_workers=2) as pool:
                pool.submit(fail).result(timeout=2)
        self.assertEqual(set(threading.enumerate()) - before, set())

    def test_probe_type(self):
        self.assertIn(gil_state(), (True, False, None))


if __name__ == '__main__':
    unittest.main()
```

Run:

```bash
python -m unittest -v test_gil
```

Use the same outer deadline as in §7 (`subprocess.run([sys.executable,'-m','unittest','-v','test_gil'],check=True,timeout=30)`). The closed-form sum of squares is an independent oracle for the CPU workload: for k terms from 0 to k−1 the result is (k−1)k(2k−1)/6. Tests also compare sequential and threaded result lists, verify selected waiting and digest outputs, repeat the forced and protected counter, inject a wrong-result failure, and ensure a synthetic worker exception reaches the caller. The isolated failure test compares live thread sets before and after pool exit; it is not a general leak audit and does not prove absence of memory, file descriptor or native-library leaks. The digest check compares against the same underlying library, not an independent cryptographic implementation. The probe-type test does not certify extension compatibility. All six tests passed in the reference conventional environment; results for other builds are pending.

| Symptom | Hypothesis | Diagnostic or correction |
|---|---|---|
| GIL probe missing | Older or different interpreter | Record unknown, inspect executable and version; do not infer disabled. |
| Build flag 1, GIL True | Startup override or extension import | Compare fresh process snapshots and trusted package records; do not force off. |
| Import error or incompatible wheel | Wrong ABI, platform, dependency | Use isolated environment and supported binary; do not rename files or bypass checks. |
| CPU threads slow | GIL, locks, overhead, quota or memory bandwidth | Compare equivalent sequential/worker counts and CPU/wall; inspect workload and resource budget. |
| Hashing faster with GIL True | Native GIL-releasing work | Explain per-operation release; verify input size, native CPU/wall and results. |
| Counter loses update | Invariant not covered by same lock | Draw interleaving, protect entire read/modify/write, retest both paths. |
| Test passes only with more sleep | Timing-dependent synchronization | Use explicit barrier/events with timeout; assert contract, not incidental order. |
| Unexpected memory growth | More objects/buffers or allocator retention | Measure relevant memory separately; avoid claiming leak or fixing via forced GC. |
| Timeout/hang | Worker stalled or resources exhausted | Stop disposable subprocess; record error; inspect ownership and bounded waits before rerun. |

Do not change tests to accept an incorrect counter or skip the mismatch case. Do not claim a timed-out worker is stopped merely because the wait returned. Use ordinary process isolation for lab watchdogs, not external termination of arbitrary production threads.

## 12. Production engineering application and migration design

### 12.1 Ingestion and ML preprocessing case study

A pipeline downloads a document, parses tokens, builds a numerical feature vector, and sends a batch to inference. Each stage has a distinct dependency and resource budget:

```text
bounded input → download (I/O) → parse (Python CPU) → native features → inference endpoint
                    ↓                   ↓                    ↓                ↓
                 wait/overlap      process or FT        library pool       I/O / GPU budget
                                     candidate
```

For network collection, async I/O or bounded threads may be sufficient on conventional CPython. For a pure-Python parse stage, compare sequential, processes and validated free-threaded threads. For native feature generation, determine whether the relevant library releases the GIL, uses internal workers, or requires callbacks. GPU inference has separate device execution and memory constraints; removing a CPU interpreter lock does not accelerate a GPU kernel by itself. For agent tools and RAG retrieval, external provider quotas and waiting may dominate; free threading may not improve cost or throughput. For platform/SRE teams, deploy only with version-pinned artifacts and observability, compare actual CPU budgets and memory headroom, and preserve rollback.

### 12.2 A migration decision record (ADR)

An architecture decision record captures the context, alternatives, decision, consequences and evidence. Assume a team considers switching from conventional CPython 3.13 to free-threaded 3.14. Do not combine the version change with the build change in one comparison if attribution matters. First establish the 3.14 conventional baseline, then compare the 3.14 free-threaded build. Also retain the current production baseline. Required decision steps:

1. Define a correctness contract and workload, including slow/invalid items, retries and shared mutable state. State actual latency/throughput/resource budgets; avoid universal percentage targets.
2. Audit interpreter executable, ABI, OS and every direct/transitive dependency. Separate installation support from runtime behavior and actual parallel safety. Pin exact verified package versions and artifacts.
3. Audit shared caches, lazy initialization, iterators, callbacks, native global state and cross-thread context assumptions. CPython 3.14 free-threaded and conventional builds can differ in default thread context inheritance; explicitly pass required context/configuration rather than relying on implicit behavior. Never treat runtime support as a substitute for testing.
4. Run the same correctness, failure and lifecycle tests on both builds; then measure repeated representative workloads, memory, tail latency and CPU use. Keep the same input, thread counts, service limits and native-library pool settings. Investigate differences before attributing them to the GIL.
5. Reject the change if a necessary dependency fails, correct behavior regresses, or resource budgets are violated. If evidence is unavailable, keep status pending. If approved in a real organization, use staged rollout, guardrails and observability; retain an immutable conventional deployment artifact and tested rollback procedure.

Example decision (illustrative, not a production result): a four-CPU service with an existing validated native preprocessing library may keep GIL-enabled CPython if it already meets throughput and memory budgets and the free-threaded wheel has not been qualified. Another pure-Python independent workload may benefit from free threading but needs compatibility evidence first. Choosing not to migrate is a valid engineering outcome.

### 12.3 Complexity and resource trade-offs

For n independent jobs of cost O(k) each, total computational work is O(nk), regardless of execution model. Four ideal parallel workers may reduce elapsed compute time, not the amount of algorithmic work; actual time includes overhead, serial work and resource bottlenecks. Per-worker local state costs memory proportional to worker count and retained data. A finite eight-job batch is small; eager submission of huge inputs can exhaust memory even with four active workers. Native per-job buffer copies in §9 grow with in-flight operations; the benchmark also retains all eight results and all timing samples. These are intentional finite boundaries, not a production memory guarantee. Queues and backpressure in Files 06 and 11 own scalable admission control.

## 13. Independent practice and mastery assessment

### Exercise 1 — runtime inventory (beginner)

**Objective:** explain the five independent compatibility dimensions. **Task:** run Lab A in your current environment and optionally another installed executable. Add a trusted already installed project package in a separate copy. **Inputs:** explicit local executable and documented module; **outputs:** matrix with real version, build flag, actual GIL status at each checkpoint, package version, ABI evidence and unknowns. **Limits:** one fresh local process per check, no installs required, 30-second deadline, no credentials. **Cases:** conventional, free-threaded if present, unsupported probe and import failure (simulate a missing module name in a disposable copy; do not download it). **Hints:** start with `sys.implementation.name`; do not convert None to False; distinguish startup from post-import state. **Acceptance:** all actual observations recorded, unknowns marked, one justified compatibility conclusion; explain why success of import is insufficient.

### Exercise 2 — workload scaling (intermediate)

**Objective:** defend a concurrency choice with actual evidence. **Task:** change only the pure-Python loop length within §9's cap and rerun identical modes. Compute speedup, throughput and CPU/wall for all modes; report raw samples and ranges. **Contract:** eight ordered correct outputs, same amount of work per mode, no timing assertions. **Constraints:** no more than four active workers per pool, five repetitions, outer deadline; keep workload deterministic. **Hints:** update the closed-form oracle if you change k; compare medians within build and absolute durations across builds. **Failure:** if equivalence fails, discard performance conclusion until fixed; if timeout, record and stop. **Acceptance:** correct oracle and unchanged negative tests, complete measurement log, one rejected or accepted model with reasons. Record native and waiting behavior separately; do not label all CPU work as GIL-limited.

### Exercise 3 — invariant protection without AI (intermediate)

**Objective:** independently reason about a compound shared operation. **Problem:** two workers attempt to reserve the last available synthetic slot. Capacity must never be negative and at most one worker may succeed. **Input:** initial capacity 1, exactly two worker requests; **output:** Boolean result per worker and final capacity. **Guidance:** implement safe version first; use one lock around check and decrement. Then create a controlled unsafe demonstration with a barrier after both workers read the initial state (not under the lock). **Constraints:** fixed workers, barrier/future timeouts, disposable process, no external side effects. **Tests:** initial 0, initial 1, initial 2, invalid negative capacity, controlled failure before decrement. For initial 0/2 use the same invariant without assuming ordering. **Acceptance:** successful reservations plus final capacity equal initial capacity; final capacity nonnegative; all successful calls recorded; wrong results are detected rather than accepted. Explain why a lock in only the decrement step is not enough. Do not consult an AI solution before writing and testing your own.

### Exercise 4 — architecture decision (advanced foundational)

**Objective:** decide whether free threading is worth evaluating for one service. **Scenario:** a document ingestion system uses a CPU-heavy Python parser, a native tokenizer, a database, and an HTTP model endpoint. Draw dependency and resource boundaries. Specify measurable criteria for correctness, CPU utilization, memory and throughput, and identify what is measured vs assumed. Write a migration and rollback matrix covering dependency support and version-specific behaviors. **Constraints:** synthetic data only; no real external requests; no production migration. **Hints:** distinguish parser from tokenizer and endpoint; use staged comparison within the same minor version; define safe fallback. **Acceptance:** at least three alternatives, one defensible decision, explicit evidence gaps and what would reverse the choice. A pending decision is valid if compatibility or data is missing.

### Knowledge assessment — attempt before checking

1. What exactly is restricted by the GIL in an ordinary GIL-enabled interpreter? What is not restricted?
2. How can two sleeping threads overlap on one core?
3. How can a GIL-enabled process show a CPU/wall ratio of 3.7?
4. Why is a Python thread's local binding not proof that the referenced object is private?
5. A free-threaded CPython build reports flag 1 and GIL True. What does that establish and not establish?
6. Explain the difference between CPython 3.13 and 3.14 support status.
7. Why can a native wheel install successfully yet a dependency alter GIL behavior?
8. Why does a successful import not establish thread safety?
9. Draw the controlled lost update and describe the lock scope that fixes it.
10. Why does removing the GIL not fix a blocked event loop, a deadlock or a provider rate limit?
11. A sequential batch takes 240 ms and the four-thread version 100 ms. Calculate speedup, reduction and nominal efficiency.
12. Which costs are excluded from the warmed-pool timing? What would a full application benchmark include?
13. Why compare absolute durations across builds as well as scaling within each build?
14. Name three conditions where a conventional build is preferable to migration.
15. Which observations are missing if you have tested only conventional CPython 3.13?

<details>
<summary>Self-check explanations — read only after attempting</summary>

1. Only one thread executes Python bytecode at once under that interpreter's GIL; independent native work, external waits and separate processes can proceed under their own contracts. 2. A waiting thread can relinquish execution; another progresses. Waiting overlap is not parallel CPU computation. 3. Aggregate process CPU includes concurrent native work across threads, not just bytecode. 4. Aliases can refer to shared mutable objects. 5. Build supports free threading, but GIL is active at the observation; cause, ABI interoperability and application safety need more evidence. 6. 3.13 experimental option; 3.14 supported option, conventional default remains. 7. An extension without the support declaration may enable the GIL at import; a package has transitive dependencies. 8. An import tests initialization, not all concurrent behavior. 9. Read 0 twice before either write; both write 1; protect the entire read/add/write with one lock and wait outside it. 10. Scheduler, locks and external budgets are separate mechanisms. 11. 2.4×, 58.33% reduction, 60% nominal efficiency. 12. Setup, warmup, shutdown and equality checks are outside timing; a defined end-to-end workflow includes its actual startup, input/output and cleanup as applicable. 13. A larger scaling factor can start from a slower baseline. 14. Existing workload meets budgets, required dependencies unqualified, or measured overhead/correctness risk outweighs gain. 15. Other versions/builds/platforms, disabled-GIL scaling, import-induced transitions and compatibility remain unverified.

</details>

### Mastery gate and evidence template

- Explain GIL, native release, runtime status vs build, and application synchronization using original diagrams without AI assistance.
- Classify three workloads (pure Python, waiting, native computation) and justify model selection with actual measurements or clearly identified theoretical reasoning.
- Reproduce all conventional-build labs and tests; retain command, stdout/stderr, exit status, exact interpreter and code. No skipped negative tests.
- Record separate 3.13/3.14 conventional/free-threaded matrix cells; mark missing runtimes pending. Practical cross-build mastery cannot be claimed until required comparisons have been performed.
- Reimplement Exercise 3 independently; modify one lab and rerun all affected tests without AI. Explain every change, including a deliberately introduced failing case and the correction. An AI explanation is not evidence of your competence.
- Write the ADR and identify when the opposite choice would be correct. Do not proceed with unresolved conceptual gaps.

Copy this record into your own practice notes:

```text
Lesson: 19.14
Date / executable / implementation / exact version:
OS / architecture / CPU affinity and quota / memory limit:
Build flag / ABI / GIL startup, after imports, after workload:
Dependency version and binary compatibility evidence:
Workload / input / worker counts / timer scope / repetitions:
Expected results / actual results / raw logs / exit codes:
Failure case / reproduced error / correction / retest:
Resource ownership and cleanup evidence / unmeasured metrics:
Independent modification / test evidence / AI use disclosure:
Decision / trade-offs / unresolved matrix cells / remediation:
Learner status (not started / in progress / demonstrated / pending):
```

## 14. Summary and curriculum handoff

The GIL is a CPython runtime mechanism, not an application lock or a rule of the Python language. Waiting I/O and GIL-releasing native computation can benefit from threads even with the GIL active. Optional free threading enables more CPU execution opportunities but requires explicit synchronization, compatible dependencies and measured validation. A build flag, runtime Boolean, supported package and speedup are distinct evidence items. Preserve correctness before improving performance.

Next scheduled lesson: [03 — Threading, ThreadPoolExecutor, Futures and Exception Propagation](../SC02-Threads-Processes-Executors-and-Start-Methods/03-threading-threadpoolexecutor-futures-and-exception-propagation.md). The later lessons on process pools, synchronization, bounded queues, async tasks and shutdown deepen the previews here. Module 21 owns rigorous profiling and memory analysis; Module 27 owns detailed CPython object, bytecode and interpreter internals. Do not infer completion of either the module or learner mastery from reading this file.
