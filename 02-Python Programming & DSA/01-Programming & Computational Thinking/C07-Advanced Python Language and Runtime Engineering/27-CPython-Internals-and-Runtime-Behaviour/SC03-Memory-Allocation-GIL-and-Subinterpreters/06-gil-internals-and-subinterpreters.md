# GIL Internals and Subinterpreters

> **Discipline:** `02-Python Programming & DSA/`  
> **Stage:** `01-Programming & Computational Thinking/`  
> **Category:** `C07-Advanced Python Language and Runtime Engineering/`  
> **Module:** `27-CPython-Internals-and-Runtime-Behaviour/`  
> **Subcategory:** `SC03-Memory-Allocation-GIL-and-Subinterpreters/`  
> **File:** `06-gil-internals-and-subinterpreters.md`  
> **Schedule:** 35/44 in C07; 08/17 in Module 27.  
> **Depth:** Specialist runtime engineering; conceptual C API awareness.  
> **Instructional baseline:** CPython 3.13; optional public multiple-interpreter activities require CPython 3.14+. Standard library only.  
> **Observed environment:** conventional CPython 3.13.5, Linux x86-64.  
> **Suggested study time:** 4–6 hours plus independent practice and optional-runtime acquisition.

## 1. Purpose, prerequisites and learning outcomes

Imagine that a model-serving worker performs two operations: Python code prepares request records, and a native library performs numerical inference. Increasing the number of Python threads makes the preprocessing phase slower, but the inference phase might overlap. Should the service use a process pool, free-threaded Python, separate interpreters, a native kernel, or simply fewer threads? The answer depends on where execution occurs, which state is shared, which synchronization is required and what the workload actually measures.

This lesson explains the runtime mechanisms behind these decisions. It extends the practical concurrency knowledge from Module 19, rather than repeating a threading tutorial. The goal is not to modify CPython, build a new interpreter or write a native extension; it is to investigate an installed runtime and reason about concurrency at the boundary between Python, the OS and native libraries.

### Entry diagnostic (without AI)

| Prerequisite | Demonstrate before continuing | Remediation |
|---|---|---|
| Computer fundamentals and OS process/thread management | Draw two threads in one process and two separate processes; explain virtual address spaces, scheduling and CPU cores | Revisit process management, memory hierarchy and instruction execution |
| Module 19 — concurrency and parallelism | Explain I/O-bound versus CPU-bound work, a race condition, a lock and a deadlock; write a bounded executor example | Revisit thread/process/async selection and synchronization |
| Module 13 — object model | Explain references, aliasing, mutability and object lifetime | Revisit object identity and garbage collection |
| Module 21 — performance/native boundaries | Identify native work versus Python work and construct an equivalent-work benchmark | Revisit profiling, benchmarking and native integration |
| Modules 24 and 27.08 | Identify interpreter family, release, build and live capabilities separately | Revisit compatibility matrix and runtime report |
| Module 27.03, 27.05 | Distinguish frame, evaluation stack, object lifetime and allocator state | Revisit frames and allocator mechanisms |
| Modules 09, 17, 20 | Write a negative test and explain why a test that passes once does not establish thread safety | Revisit testing, security and compatibility matrices |

Complete a small locked counter and a two-worker pool example independently. If you cannot explain their shutdown paths, remediate before attempting the later laboratory. The stage-level concurrent API collector, streaming log processing toolkit, plugin task engine and production Python application can reuse the decision methodology; they do not automatically inherit support for optional runtimes. The subsequent runtime debugging lessons reuse thread and interpreter state awareness. DSA and later infrastructure disciplines own algorithm design, distributed scheduling, GPU execution and production workload isolation.

### Outcomes

By completion you should be able to distinguish interpreter state and thread state; trace the acquisition, waiting and release of the relevant GIL; explain native execution and blocking I/O; reproduce a lost update without relying on random timing; identify a free-threaded build and live GIL state; explain per-interpreter locking, module isolation and shared process resources; design bounded cross-interpreter communication; verify native dependency compatibility; benchmark equivalent workloads; and write a defensible runtime-selection decision record.

## 2. First principles: process, interpreter, thread and execution state

A **process** is an OS-managed execution environment with an address space, resource handles and one or more threads. The OS schedules runnable threads on logical CPUs. A **thread** is an execution context with its own native stack, scheduling state and registers. A **Python interpreter** is a runtime execution context, not simply the `python` executable. CPython can host more than one interpreter inside a process.

A **thread state** (`PyThreadState` in CPython's C API) records the Python-specific execution context associated with one interpreter and a thread. It includes execution and exception-related state. A **frame** holds information for a particular execution of a code block. A thread can have a chain of active frames, and suspended generators or coroutines have their own saved execution state. Neither the OS thread nor the interpreter is the same as a frame. An OS thread may switch between interpreter contexts through supported mechanisms; a particular thread-state object belongs to a particular interpreter.

An **interpreter state** (`PyInterpreterState`) groups data such as module/import state and builtins, execution configuration and references to associated thread states. A process-wide runtime also manages state across interpreters. The exact ownership of internal fields changes between releases; an interpreter is not a separately protected address space.

```text
Operating-system process P (one address space)
  CPython runtime / process-wide resources
    Interpreter A: import state, builtins, module namespaces
      thread state A1 -> active frames -> bytecode evaluation
      thread state A2 -> active frames -> bytecode evaluation
    Interpreter B: separate import state, builtins, namespaces
      thread state B1 -> active frames -> bytecode evaluation
  OS threads, file descriptors, native libraries, process memory
  OS scheduler -> logical CPU(s)
```

This diagram depicts logical relationships, not a memory layout or universal mapping of thread-state objects to OS threads. In the ordinary application you start with one main interpreter and one initial thread state. Creating a `threading.Thread` normally creates another OS thread executing in that interpreter. Creating a subinterpreter by itself does not start a second OS thread. Concurrency means work can overlap in time, even on one core; parallelism means simultaneous execution on different processing units. Neither implies an improvement in throughput or latency.

### Three ownership questions

1. **Who owns the state?** Is it a local frame, shared Python object, interpreter-local module, or C library process-global cache?
2. **Who may execute concurrently?** Does the relevant interpreter use a GIL? Is execution in Python, in native code, or waiting for an external event?
3. **Who enforces the contract?** Is correctness protected by application synchronization, message ownership or a genuinely separate protection boundary?

These questions are useful because a locking mechanism can protect a runtime data structure without protecting a business operation. Two OS threads can both refer to the same list, and one native library can start its own pool without knowing about the Python application's worker budget.

## 3. Laboratory environment and safe investigation

Use a fresh trusted directory and a known interpreter. Save each `Dxx` Python block in its own file (for example `d01.py`). Execute each in a fresh process, not a notebook with imported extensions or a global switch-interval change left behind. Run normal demonstrations using `python -B d01.py`; optionally repeat with `python -S -B d01.py`. Use an external process timeout (e.g. 30 seconds for the short demos and 60 seconds for pool examples), or an IDE's stop control. `-B` prevents writing bytecode cache files; `-S` suppresses automatic site initialization but is not a security boundary. Use trusted files and an environment you own. For an isolated interpreter probe without a script dependency, `python -I -S -c "import sys; print(sys.version_info[:3])"` is useful. A virtual environment may have different prefix behavior with `-S` on 3.13; record the flag.

Do not run arbitrary code in a subinterpreter, deserialize untrusted pickle, change native pointers with `ctypes`, test deliberate interpreter corruption, or use real model weights, customer data, remote services or unbounded workers. All code uses fixed synthetic inputs. A timeout on a future does not forcibly stop a running thread; the outer disposable process is the last-resort boundary for these exercises. Never kill unrelated processes. Keep independent tests and evidence in a learner-owned scratch folder; do not edit the curriculum tree to store artifacts.

### D01 — Identify build capability and live state

```python
import importlib.util
import os
import platform
import sys
import sysconfig

build = sysconfig.get_config_var("Py_GIL_DISABLED")
probe = getattr(sys, "_is_gil_enabled", None)
state = probe() if callable(probe) else None
assert state is None or type(state) is bool
report = {
    "implementation": sys.implementation.name,
    "version": platform.python_version(),
    "os": platform.system(),
    "machine": platform.machine(),
    "free_threading_build_flag": build,
    "gil_enabled": state,
    "switch_interval_seconds": sys.getswitchinterval(),
    "reported_process_cpus": os.process_cpu_count(),
    "public_interpreters_spec": importlib.util.find_spec("concurrent.interpreters") is not None,
}
assert report["switch_interval_seconds"] > 0
print(report)
```

Actual baseline output (CPython 3.13.5, Linux x86-64, `-S -B`):

```text
{'implementation': 'cpython', 'version': '3.13.5', 'os': 'Linux', 'machine': 'x86_64', 'free_threading_build_flag': 0, 'gil_enabled': True, 'switch_interval_seconds': 0.005, 'reported_process_cpus': 5, 'public_interpreters_spec': False}
```

The build flag is not the live lock state. `None` means a missing observation, not a disabled GIL. The `sys._is_gil_enabled` probe is CPython-specific and was introduced in 3.13. A spec is only a discovery result, not an import or execution test; the example looks up a fixed trusted standard-library name (parent package lookup may import the parent). `os.process_cpu_count()` was added in 3.13; it is an observation of usable logical CPUs as reported by Python, not a guarantee of container CPU quota, affinity or capacity. Record the actual result after importing the dependencies required by the application as well as at startup. Do not expose paths, environment-variable values, credentials or raw configuration dumps in a shared diagnostic.

## 4. The GIL: historical purpose and exact boundary

The **Global Interpreter Lock** is an implementation synchronization mechanism. In the conventional CPython model, a thread normally must hold the applicable GIL and have an attached thread state to execute Python code or access most Python objects through the C API. Historically this simplified protection of internal mutable state, especially reference management and object operations. If two threads update an ordinary non-atomic reference count at once, they could lose an increment or decrement; memory might be freed too early or retained indefinitely. Serializing many runtime operations reduces the need for fine-grained synchronization. It also makes it easier for native extensions to rely on historical interpreter assumptions.

The cost is a bottleneck when multiple threads execute Python instructions under the same lock. A thread running Python arithmetic may be runnable while another thread is also runnable, but they cannot both execute ordinary GIL-protected Python instructions simultaneously under that same GIL. The OS can schedule either on any allowed logical CPU. A thread may also execute code that does not require the lock, such as a supported native operation after detaching its thread state. Therefore a Python process can use more than one CPU even with a GIL. The term 'global' should be interpreted relative to the applicable CPython configuration: a lock can be shared across interpreters, or distinct interpreters can have their own lock. Python's language specification does not require the CPython GIL.

### D02 — Two threads, one process and shared objects

```python
import os
import sys
import threading
from concurrent.futures import ThreadPoolExecutor

rendezvous = threading.Barrier(2, timeout=5)

def inspect_worker():
    rendezvous.wait()
    return (os.getpid(), threading.get_native_id(), id(sys.modules))

with ThreadPoolExecutor(max_workers=2) as pool:
    a = pool.submit(inspect_worker)
    b = pool.submit(inspect_worker)
    rows = [a.result(timeout=8), b.result(timeout=8)]
assert all(row[0] == os.getpid() for row in rows)
assert rows[0][1] != rows[1][1]
assert rows[0][2] == rows[1][2] == id(sys.modules)
print("same process:", rows[0][0] == rows[1][0])
print("different native threads:", rows[0][1] != rows[1][1])
print("same module cache object:", rows[0][2] == rows[1][2])
```

Actual baseline output (CPython 3.13.5, Linux x86-64, `-S -B`):

```text
same process: True
different native threads: True
same module cache object: True
```

The barrier ensures two workers are alive at once; a pool may otherwise reuse one worker for short tasks. Native thread IDs and object IDs are not stable across execution lifetimes; the example compares only simultaneously live objects and threads. The result illustrates ordinary threads in the same interpreter. It is not evidence about subinterpreter identity and does not observe actual parallel bytecode execution. It also shows why a module-global dictionary can be shared by multiple requests. Every future is inspected and the executor shuts down even if an assertion fails later.

## 5. GIL acquisition, release and interpreter scheduling

### 5.1 Internal model (CPython 3.13 family)

The implementation keeps lock state and synchronization data, including a mutex, condition variables, a requested switching interval, last-holder information and a switch counter. A mutex protects access to internal state; the condition variable allows a waiter to sleep until notified rather than busy-spin for every cycle. In the CPython 3.13 family implementation, a waiting thread may request that the holder yield after waiting for an interval; the evaluation machinery checks pending work at appropriate points. The request is cooperative with runtime execution, not an unconditional hardware interrupt after each instruction. A long internal operation that neither releases the lock nor reaches a relevant check can delay the handoff. The exact C functions and check points are private and release-sensitive.

```text
Thread T1 attached, holding GIL       Thread T2 wants to attach/execute
             |                                     |
         evaluates Python                    waits on lock state
             |                                     |
      sees pending drop request <----------- timed wait/request
             |                                     |
      detaches / relinquishes --------------> waiter notified
             |                                     |
      may wait or do native work             eligible to acquire
             |                                     |
      eventually reacquires                  executes Python
```

This is a simplified contention path, not a guaranteed sequence. Voluntary release for blocking work can happen without an interval expiring. Lock acquisition need not alternate strictly between T1 and T2; more than two threads can contend and OS scheduling, platform timing and native calls influence who runs next. The GIL is not an OS scheduler, a fairness promise, or an application lock. It is also not the internal mutex itself: the mutex protects the bookkeeping around the lock.

### 5.2 Attach/detach versus hold/release

Most Python/C API calls require an attached thread state. On a GIL-enabled configuration, attaching normally includes acquiring the relevant GIL; detaching releases it. Even without a GIL, the runtime still needs thread states and may need to stop threads temporarily, for example to coordinate collection. In native code, `PyEval_SaveThread()` and `PyEval_RestoreThread()` manage the saved thread state; `Py_BEGIN_ALLOW_THREADS` and `Py_END_ALLOW_THREADS` provide a paired pattern around work that need not touch Python state. At this boundary native code must avoid Python object access or callbacks requiring an attached state until it has properly restored it. Reacquiring can block. Error paths must restore state before raising Python exceptions or releasing Python references.

A conceptual C pseudocode sketch (not a compilable extension or an instruction to call C APIs via `ctypes`):

```text
validate input and retain safe ownership while attached
save thread state / detach (release GIL if enabled)
    perform bounded native-only operation on valid buffers
restore thread state / attach (acquire GIL if enabled)
translate native status into Python result or exception
release temporary resources using the correct ownership rules
```

`PyGILState_Ensure()`/`PyGILState_Release()` are paired APIs historically convenient for native-created threads calling Python, but assume the main interpreter in common usage and are unsuitable as a generic subinterpreter attachment strategy. A native embedding engineer must use the correct interpreter-specific thread state, lifecycle and API for the target release. This lesson teaches the conceptual boundary only. In particular, never call these APIs during interpreter finalization on the assumption they are harmless: failure behavior and shutdown details differ by patch release.

### D03 — Inspect and restore the switch interval

```python
import sys
from concurrent.futures import ThreadPoolExecutor

old = sys.getswitchinterval()

def calculate(n):
    total = 0
    for i in range(n):
        total += i
    return total

try:
    for requested in (0.001, 0.02):
        sys.setswitchinterval(requested)
        observed = sys.getswitchinterval()
        with ThreadPoolExecutor(max_workers=2) as pool:
            values = list(pool.map(calculate, (100_000, 100_000)))
        assert values == [4_999_950_000] * 2
        assert abs(observed - requested) < 0.00001
        print("requested", requested, "observed", observed, "correct", True)
finally:
    sys.setswitchinterval(old)
assert abs(sys.getswitchinterval() - old) < 0.00001
```

Actual baseline output (CPython 3.13.5, Linux x86-64, `-S -B`):

```text
requested 0.001 observed 0.001 correct True
requested 0.02 observed 0.02 correct True
```

`sys.getswitchinterval()` and `sys.setswitchinterval(seconds)` expose the requested interval in seconds, not measured scheduling quanta. The setter requires a positive value; very small values may be quantized internally and are not a recommended performance tuning strategy. The experiment changes only the disposable process, restores in `finally`, and tests result correctness under two settings. A smaller interval can increase switching overhead or change responsiveness; no universal optimum follows. Do not tune a production process merely because one synthetic result appears faster.

### Source-reading activity

Find `Python/ceval_gil.c` and `Include/internal/pycore_gil.h` for the exact CPython release in use; the source is available from the Python project's repository under release tags. Locate the state definition, interval units, condition variable, lock acquisition/release paths and the link to the evaluation breaker. Annotate how each relates to the diagram. Distinguish the installed header from a fully verified tagged source file. Do not build or patch CPython for this task. If retrieval fails, record that limit and use the documented interval contract; do not invent line numbers or treat a source from `main` as the release you run.

## 6. Application-level synchronization: the GIL does not prevent races

An **invariant** is a condition that must hold for a state to be valid. For example, an account's available capacity may never go below zero. The GIL is not aware of this rule. A read-check-update sequence can be interleaved between its steps. Some built-in operations may appear indivisible in a particular CPython implementation; that does not give a portable transaction contract for compound operations, and callbacks or custom objects may introduce other execution points. Even a single bytecode instruction is not a general atomicity guarantee.

Consider two requests reading an inventory count of 1. Both see the item available, both decide to claim it, and both write a new count of 0. The final number looks legal but two reservations were accepted. This is a logical race regardless of whether CPU instructions ran simultaneously. A correct transaction holds a shared application lock around the check and mutation, or gives state to a single owner and sends messages. A lock protects only participants that obey the same locking protocol.

### D04 — Force a lost update, then enforce a lock

```python
from concurrent.futures import ThreadPoolExecutor
from threading import Barrier, Lock

counter = 0
barrier = Barrier(2, timeout=5)
lock = Lock()

def incorrect():
    global counter
    previous = counter
    barrier.wait()  # both read before either writes
    counter = previous + 1

def correct():
    global counter
    with lock:
        counter += 1

def run_twice(fn):
    with ThreadPoolExecutor(max_workers=2) as pool:
        futures = [pool.submit(fn) for _ in range(2)]
        for future in futures:
            future.result(timeout=8)

run_twice(incorrect)
assert counter == 1
print("lost-update result", counter, "expected", 2)
counter = 0
run_twice(correct)
assert counter == 2
print("locked result", counter)
```

Actual baseline output (CPython 3.13.5, Linux x86-64, `-S -B`):

```text
lost-update result 1 expected 2
locked result 2
```

The synchronization in the intentionally incorrect example is used only to make the interleaving deterministic: both threads read the same old value. The lock in the correct example serializes the complete update. This is not a probabilistic test of `counter += 1`. Do not put a two-party barrier inside the same exclusive lock: the first holder would wait for a participant that cannot acquire the lock. The timeout bounds the barrier failure; it does not make every deadlock safe to run. In real services prefer short lock hold times, consistent ordering when acquiring multiple locks, and no blocking I/O or arbitrary user callbacks while holding an unrelated state lock. A separate process or interpreter may have a different copy of `counter`, so this lock is not an inter-process or cross-interpreter transaction protocol.

### Engineering invariants and alternatives

| Requirement | Appropriate reasoning |
|---|---|
| Counter increment or read-check-update | Protect the complete compound operation with a shared lock or single owner |
| Multiple independent immutable tasks | Avoid shared mutation; return independent results and aggregate centrally |
| Bounded queue | Define producer/consumer ownership, capacity, timeout and failure policy |
| Database updates across workers | Use datastore transactions or a documented concurrency control protocol, not a local Python lock |
| Native shared buffers | Follow library-specific ownership and synchronization rules; a Python container lock does not automatically cover the native memory |

A lock has costs: waiting, context switches, contention and potential deadlocks. The goal is not to lock everything; it is to protect the correct invariant with the smallest clear ownership boundary. Keep correctness tests independent of measured throughput.

## 7. Blocking I/O and native extension execution

In a typical I/O-bound workflow, the CPU constructs a request, then waits for an external resource. CPython and well-designed extension modules can release the GIL during blocking operations so another thread can make progress. This is why a thread pool may be useful on GIL-enabled Python even when threads cannot accelerate a tight Python loop. Not every blocking library automatically releases the lock. Native code is not equivalent to GIL-free code: it may hold the GIL, release it for only part of the call, create a native worker pool, or call back into Python and reacquire it. Consult the exact library's documented behavior and measure the real workload.

### D05 — Simulated I/O waiting (no network access)

```python
from concurrent.futures import ThreadPoolExecutor
from statistics import median
from time import perf_counter, sleep

items = tuple(range(4))

def wait_for_item(item):
    sleep(0.04)
    return item * 2

def measure(use_threads):
    start = perf_counter()
    if use_threads:
        with ThreadPoolExecutor(max_workers=2) as pool:
            output = list(pool.map(wait_for_item, items))
    else:
        output = list(map(wait_for_item, items))
    assert output == [0, 2, 4, 6]
    return perf_counter() - start

for threaded in (False, True):
    times = [measure(threaded) for _ in range(3)]
    print("threads" if threaded else "sequential", round(median(times), 4), "seconds")
```

Actual baseline output (CPython 3.13.5, Linux x86-64, `-S -B`):

```text
sequential 0.1605 seconds
threads 0.087 seconds
```

A sleep simulates waiting; it is not a network request, not a CPU benchmark and not proof every I/O API behaves the same. The four waits total 0.16 seconds sequentially in an idealized model. With two workers and no overhead, two waves of 0.04 seconds would total 0.08 seconds. Actual time also includes startup, scheduling and timer resolution. The expected output correctness is deterministic, but timing ordering is not an assertion. Run multiple trials with the same amount of work and record variation.

### D06 — A documented native-work boundary

CPython's `hashlib` documentation specifies that the GIL is released for hashing when a constructor or `update()` receives more than 2047 bytes at once. The boundary is per call, not per total message. This gives a controlled example of the difference between calling a native implementation with a large buffer and issuing many small calls. It does not establish how NumPy, PyTorch, an arbitrary tokenizer or a GPU library behaves.

```python
import hashlib
from concurrent.futures import ThreadPoolExecutor
from statistics import median
from time import perf_counter

payload = b"a" * (256 * 1024)

def digest_many(chunk_size):
    result = None
    for _ in range(12):
        h = hashlib.sha256()
        for offset in range(0, len(payload), chunk_size):
            h.update(payload[offset:offset + chunk_size])
        result = h.hexdigest()
    return result

expected = hashlib.sha256(payload).hexdigest()
for chunk_size in (1024, len(payload)):
    for workers in (1, 2):
        durations = []
        for _ in range(3):
            start = perf_counter()
            with ThreadPoolExecutor(max_workers=workers) as pool:
                out = list(pool.map(digest_many, [chunk_size, chunk_size]))
            assert out == [expected, expected]
            durations.append(perf_counter() - start)
        print(chunk_size, workers, round(median(durations), 6))
```

Actual baseline output (CPython 3.13.5, Linux x86-64, `-S -B`):

```text
1024 1 0.005721
1024 2 0.005988
262144 1 0.005572
262144 2 0.003145
```

Each case computes 24 digests over the same 256 KiB message. Input slicing, number of C calls, GIL transitions, thread creation and memory bandwidth also change, so this is not an isolated GIL microbenchmark. Compare worker count within each chunk size; comparing across chunk sizes changes the amount of Python overhead. A small-buffer call below the documented release threshold does not justify a claim that all work in the process is serialized. A large-buffer call provides an opportunity for overlapping native work but no guarantee of speedup. For native extensions in real systems, inspect internal thread pools and device synchronization as well as Python thread count. Avoid oversubscribing cores by multiplying Python workers by a numerical library's internal worker count.

## 8. Free-threaded CPython: what changes and what does not

Free threading is a CPython build and execution capability that allows Python threads to execute without the traditional GIL when it is disabled. PEP 703 describes the design; Python 3.13 introduced an experimental optional build. Python 3.14 moved free-threaded Python to supported optional status (PEP 779). The standard conventional build remains a separate configuration in those releases. These statements describe the named releases, not a prediction about when the GIL might cease to be the default. The transition plan in a PEP is not a shipped feature schedule.

Removing the global serialization requirement does not remove synchronization. Multiple threads may now access runtime structures concurrently. The design uses changes such as biased and deferred reference counting, immortal objects for selected lifetimes, finer-grained container protection, changes to allocation and reclamation and coordination for garbage collection. Some designs rely on atomic operations and delayed reclamation so an object cannot be freed while another thread might still access it. The exact implementation and eligible object types change across versions. PEP 703 is useful for rationale, not a claim that every proposed detail is identical in every released patch.

### 8.1 Why internal synchronization remains necessary

A reference count update must not lose another thread's update. An internal container resize must not expose inconsistent storage. A thread can still be paused for collection or resource cleanup. Individual built-in operations may use internal locks or documented thread-safe mechanisms; the application must still protect multi-operation invariants. Read the version-specific guarantees, never infer that every operation on `dict` or `list` is a transaction. Sharing mutable objects can create cache contention and require additional copying or coordination. Even a lock-free-looking API may wait or retry internally.

| Dimension | Conventional build | Free-threaded build with GIL disabled |
|---|---|---|
| Ordinary Python execution within one interpreter | Serialized by its GIL | May run simultaneously on multiple available cores |
| Runtime object protection | GIL plus other synchronization where needed | Finer-grained synchronization, atomics and memory-management changes |
| Application invariants | Require suitable synchronization | Still require suitable synchronization |
| Thread state | Required for supported Python API execution | Still required |
| Performance | Often good single-thread cost; CPU-thread contention possible | Potential parallel speedup; added overhead, contention and workload dependence |
| Native dependencies | Conventional ABI and thread-safety requirements | Separate compatible builds and explicit free-threading support for relevant versions |

### 8.2 Build capability versus effective execution mode

A free-threaded build can run with the GIL enabled, including via a startup setting such as `-X gil=1` or `PYTHON_GIL=1` on supported builds. Importing an extension not marked as supporting free threading can cause the runtime to enable the GIL and issue a warning. Do not force it off merely to improve a benchmark; the warning may be evidence that a dependency is unsafe. `Py_GIL_DISABLED` is a build configuration indicator; `sys._is_gil_enabled()` observes live state on CPython 3.13+. In a diagnostic with unknown capability, return an unknown status rather than treating a missing probe as false. Check before and after loading only trusted declared dependencies; report their tested versions and warnings. Do not automatically load arbitrary modules to discover what enables the GIL.

### Optional runtime activity — build comparison (not executed on a free-threaded build in this lesson)

Install a supported optional interpreter only from a trusted distributor, using the compatibility guidance from Module 24. Use the actual executable for each row; names like `python3.13t` are conventions, not guaranteed commands on every system. Example shell commands, only if those executables exist:

```bash
python3.13 -B d01.py
python3.13t -B d01.py
python3.13t -X gil=1 -B d01.py
python3.13t -B d04.py
```

Record interpreter implementation, patch, OS/architecture, ABI/build and observed GIL status. Repeat all application correctness tests on each configuration, including synchronization, error and shutdown tests. Run the same benchmark workload only after correctness passes. If a build is unavailable, label that row blocked. Do not install unverified packages or change production interpreter settings for the sake of completing the table. A passing sample cannot certify native dependency support or general runtime thread safety.

## 9. Subinterpreters: separate runtime contexts, shared OS process

A subinterpreter is another interpreter state inside the same CPython process. It can have its own module cache, builtins and Python module namespaces; ordinary imports in different interpreters produce separate interpreter-local module state. Certain immutable objects, internal runtime data, native library globals and process resources can be shared or specially managed. This is not the same as sharing a mutable list directly between threads in one interpreter. It is also not equivalent to starting a new OS process.

```text
Process P
  Interpreter A: sys.modules A, module globals A, builtins A
      OS thread A -> A's thread state -> execution
  Interpreter B: sys.modules B, module globals B, builtins B
      OS thread B -> B's thread state -> execution
  Shared address space: native code, file descriptors, process identity,
    process-level resources and some CPython runtime state
```

If both interpreters have independent GILs and both are scheduled on different cores, both may execute Python work simultaneously despite each retaining a GIL internally. If they use a shared GIL, the common lock remains a bottleneck. If a single OS thread switches from interpreter A to interpreter B, it executes them sequentially in that thread. Creating ten interpreters and executing each call synchronously from one thread does not create ten parallel workers. An interpreter pool typically associates separate worker threads with separate interpreter contexts.

### 9.1 Per-interpreter GIL (PEP 684)

CPython 3.12 introduced `Py_NewInterpreterFromConfig()` and a configuration mechanism in the C API that permits a subinterpreter with its own GIL. The legacy creation API and other configurations can share the main interpreter's GIL. In the 3.13 C API, `PyInterpreterConfig_OWN_GIL` selects an independent GIL, and `PyInterpreterConfig_SHARED_GIL` selects the main interpreter's GIL. Selecting an independent GIL requires `use_main_obmalloc=0`; relevant configuration constraints also require compatible extension checking. Settings exist for threads, daemon threads, fork/exec and extension compatibility. These are embedding interfaces, not an ordinary Python-level GIL toggle. Do not use `ctypes` to construct arbitrary interpreter state; incorrect lifetime or configuration management can crash the process.

Per-interpreter GIL and free threading solve different problems. Independent GILs maintain serialization within each interpreter while enabling separate interpreters to execute concurrently. Free threading enables concurrent threads within an interpreter without relying on a GIL. Both approaches require correct state ownership and extension behavior. The 3.14 public API makes multiple interpreters accessible from Python; the exact interaction of optional builds with a specific API must be verified on that build, not inferred from these concepts.

### 9.2 Isolation and failure boundaries

| State or resource | Ordinary threads | Subinterpreters | Separate processes |
|---|---|---|---|
| OS process ID | Same | Same | Different while alive |
| Ordinary mutable Python module state | Shared in same interpreter | Normally interpreter-local | Separate address spaces |
| Native C static globals | Process-shared if library uses them | May be process-shared | Normally separate process state |
| File descriptors, current directory, process environment | Process-scoped | Process-scoped resources remain shared; Python wrappers/caches can differ | Separate process tables/state with inheritance and explicit sharing possible |
| Fatal native crash | May terminate whole process | May terminate whole process | Normally confined to crashing process, though shared dependencies and supervisors matter |
| Security isolation | Not a security boundary | Not a security sandbox | OS protection boundary; still needs permissions, resource limits and isolation policy |

A process can have shared memory mappings, inherited descriptors or external storage; separate processes do not automatically give a complete security sandbox. For mutually untrusted tenants, use a deliberately secured isolation architecture, not multiple Python interpreters. For trusted logical components, subinterpreters can reduce accidental shared-state coupling, but their native extension compatibility and shutdown behavior require verification. Do not attempt to demonstrate isolation by reading another interpreter's raw memory or changing process-wide resources.

## 10. Communication and object sharing

Objects in different interpreters do not generally form one freely shared Python object graph. Instead, communicate using explicitly supported transfer mechanisms. Public Python 3.14 multiple-interpreter APIs support message passing using cross-interpreter queues and copying or efficient transfer of supported objects; some immutable objects can be shared or copied efficiently. Most transferable objects can be copied by serialization using pickle. Certain supported types such as `memoryview` can expose shared mutable data; this exception requires careful ownership, lifetime and synchronization. Do not infer zero-copy transport from the API's existence. Check the type and release contract. Copying a mutable object does not synchronize its later modifications.

### D07 — Model copy-based communication using trusted local data

```python
import json
from queue import Queue

original = {"job_id": 7, "values": [2, 3]}
message = json.dumps(original, separators=(",", ":")).encode("utf-8")
assert len(message) < 1024
queue = Queue(maxsize=1)
queue.put(message, timeout=1)
received = json.loads(queue.get(timeout=1))
queue.task_done()
received["values"].append(4)
assert original == {"job_id": 7, "values": [2, 3]}
assert received["values"] == [2, 3, 4]
print("encoded bytes", len(message), "original", original["values"], "copy", received["values"])
```

Actual baseline output (CPython 3.13.5, Linux x86-64, `-S -B`):

```text
encoded bytes 27 original [2, 3] copy [2, 3, 4]
```

This is an analogy for message ownership, not a subinterpreter demonstration. The queue here is the ordinary thread-safe `queue.Queue`; it does not connect different interpreters. The message is an immutable bytes object and the receiver parses a new mutable object. JSON helps make the data contract explicit, but parsing arbitrary data still requires a size limit, schema validation and rejection of unexpected fields. The local example creates its own tiny fixture, not arbitrary user input. Pickle is appropriate only for mutually trusted sources; unpickling may execute code. Public executor APIs that use pickle internally are not appropriate untrusted-job interfaces. Message boundaries should define ownership, size, maximum queue capacity, error policy and shutdown. A queue timeout indicates no completion within a wait window, not cancellation of work that may already have started.

### Worked cost model

Suppose each job transfers a 2 MiB input and a 0.25 MiB result. Four concurrent jobs require 9 MiB of logical payload movement in one wave (4 × 2.25 MiB), before temporary serialized representations, interpreter overhead, buffers and copies. At 100 jobs/s the logical transfer rate would be 225 MiB/s. This is not necessarily physical memory bandwidth or RSS: efficient sharing, compression and extra copies change actual movement. Batching may reduce overhead but increase latency, queue memory and failure blast radius. Use bounded batches and record serialization time separately from compute time. Avoid transferring entire model instances or enormous tensors by default.

## 11. Public subinterpreter APIs and release-aware experiments

| CPython release / configuration | Relevant capability | Evidence required |
|---|---|---|
| 3.11 conventional | Multiple interpreters historically available via C API, no PEP 684 independent-GIL config | C API and actual embedding configuration |
| 3.12 conventional | Per-interpreter GIL configuration via C API | Creation settings, extension isolation and workload tests |
| 3.13 conventional | Per-interpreter GIL C API; public `concurrent.interpreters` not a 3.13 stdlib API | Actual runtime and relevant C API support |
| 3.13 free-threaded | Experimental optional build | Actual build, live GIL state, compatible dependencies |
| 3.14 conventional | Public `concurrent.interpreters` and `InterpreterPoolExecutor` where available | Actual API import, operation, shutdown, dependency support |
| 3.14 free-threaded | Supported optional build; verify combinations of optional capabilities | Test exact build, live state and API behavior |
| 3.15 conventional / free-threaded | Separate runtime configurations; new free-threaded Stable ABI available for eligible extensions | Test exact artifact and runtime; no execution evidence here |

PEP 684 establishes the independent-GIL design; PEP 703 makes the GIL optional; PEP 734 specifies the public multiple-interpreter standard-library API in 3.14. PEP 554 is superseded, not a public 3.13 API specification. PEP 779 establishes the supported-status criteria for free threading. Python 3.15 also retains optional free-threaded builds and adds a new free-threaded Stable ABI (see Section 12). For later versions consult version-specific released docs and actual behavior. Do not use private 3.13 interpreter modules as a portable substitute. Even on a matching version the platform may lack an API (e.g. the public multiple-interpreter module is unavailable on WASI in 3.14 docs). A missing module means the feature is unavailable in the tested environment, not proof the underlying runtime contains no subinterpreter machinery.

### D08 — Optional public interpreter creation, isolation and queue (3.14+)

Save as a separate trusted file. On 3.13 the program reports a skip. The 3.14+ execution branch is an optional experiment, not a locally verified outcome in this lesson. `create()` creates an idle interpreter; `prepare_main()` binds supported objects in its main namespace; `exec()` executes fixed source in that namespace using the current thread. Use only the literal source below; never accept arbitrary Python source. `close()` finalizes the interpreter once idle. The queue `get(timeout=...)` is bounded. No background worker is created by `exec`.

```python
import importlib.util
import os
import sys

if sys.version_info[:2] < (3, 14):
    print("SKIP: public interpreter API requires 3.14+")
elif importlib.util.find_spec("concurrent.interpreters") is None:
    print("SKIP: public interpreter API unavailable in this build")
else:
    from concurrent import interpreters
    import threading
    channel = interpreters.create_queue()
    child = interpreters.create()
    marker = "main-only"
    try:
        child.prepare_main(channel=channel)
        child.exec("""
            import os
            import sys
            import threading
            marker = 'child-only'
            channel.put((os.getpid(), threading.get_native_id(),
                         sys.modules['__main__'].marker))
        """)
        pid, tid, child_marker = channel.get(timeout=5)
        assert pid == os.getpid()
        assert tid == threading.get_native_id()
        assert sys.modules["__main__"].marker == "main-only"
        assert child_marker == "child-only"
        print("same PID, same OS thread, separate main namespace")
    finally:
        child.close()
```

Actual baseline skip (CPython 3.13.5; no public subinterpreter execution):

```text
SKIP: public interpreter API requires 3.14+
```

The parent reads the message only after the synchronous execution returns. The child `marker` belongs to the child's `__main__` namespace. The PID and thread ID comparisons are expected because execution switches interpreter in the same thread; do not label this parallelism. The queue transfers a small tuple of supported immutable values. The child is closed after the call, even if result validation fails. This example uses no untrusted data, no direct shared pointers and no persistent queue across program exits. If the spec exists but importing fails, let that failure propagate rather than treating it as an ordinary skip. If the real 3.14+ environment reports an initialization or transfer error, keep the failure evidence and investigate; do not replace it with invented expected output. API availability and successful import do not prove compatibility with all libraries.

### Interpreter pool awareness

`concurrent.futures.InterpreterPoolExecutor` (3.14+) provides an executor interface, with each worker thread running its own interpreter. Tasks, arguments and return values cross interpreter boundaries, using pickle for relevant transfers. Module imports and initializers may run independently in workers. Exceptions may be preserved when possible with an `ExecutionFailed` cause or represented by a failure summary if they cannot be preserved. A worker that imports a native extension might fail even if the main interpreter can import it. Use fixed trusted functions with picklable arguments/results; define worker functions at importable module scope. A context manager waits for worker shutdown; a timeout on a future does not guarantee immediate worker termination. Public interpreter pool execution is incorporated as an optional explicit mode in the laboratory. No fallback should silently convert a requested interpreter experiment into a thread experiment and mislabel it.

## 12. Native extension compatibility and lifecycle engineering

Native modules may contain process-global C variables, caches, borrowed references, custom allocators, callbacks, thread-local storage and external library state. A module that works with multiple Python threads under one GIL may fail in an independent-GIL interpreter or when free threading removes that implicit protection. Compatibility with multiple interpreters is a distinct axis from free-threaded compatibility. Import success alone does not establish either correctness or performance.

For multiple interpreters, use per-module state and multi-phase initialization where appropriate. PEP 489 describes multi-phase extension initialization; `Py_mod_multiple_interpreters` with an appropriate support declaration (including `Py_MOD_PER_INTERPRETER_GIL_SUPPORTED` when applicable) communicates capability in the relevant releases. Independent-GIL configurations can reject extensions without the required support. A declaration is a promise by extension maintainers, not a proof. Free-threaded extensions use the relevant ABI and a declaration such as the `Py_mod_gil` slot with `Py_MOD_GIL_NOT_USED` for multi-phase initialization in 3.13; single-phase initialization has a version/build-specific unstable API for the same purpose. Do not add these declarations merely to suppress warnings. In the 3.13 optional free-threaded build, native extensions require compatible artifacts (often a `t` ABI tag such as `cp313t`); conventional stable-ABI wheels are not a substitute for a verified free-threaded build. Python 3.15 introduces a distinct Stable ABI for free-threaded builds (`abi3t`, PEP 803). It requires eligible extensions to adopt the relevant APIs and export mechanism; the ordinary `abi3` artifact does not automatically become `abi3t`. Version-specific `cp315t` artifacts remain an alternative. Verify that the actual artifact and vendor support match the target; this new ABI does not retroactively make 3.13 free-threaded builds compatible. Python 3.15 also introduces C API protection against finalization (PEP 788) and soft-deprecates the `PyGILState` family without a removal plan. These are version-specific extension-engineering topics for further investigation, not locally tested C APIs.

Borrowed references are another concern: a container can release its last reference to an object while another thread is reading it. CPython 3.13 offers strong-reference APIs such as `PyList_GetItemRef()` for appropriate cases. An owned reference must still be released according to the API contract. Direct struct access and some macros do not lock concurrent modifications. Native code that previously depended on the GIL to guard a cache must supply appropriate synchronization or change ownership. Thread state remains necessary, including on free-threaded builds. These details are for reading and reviewing dependencies; full C extension implementation is out of scope.

### Compatibility review checklist

| Question | Evidence |
|---|---|
| Can the dependency install on the exact ABI/OS/architecture? | Trusted wheel metadata or controlled build, recorded artifact version |
| Is it documented to support free threading? | Vendor release-specific statement, relevant build and runtime warning check |
| Is it documented to support isolated subinterpreters with own GIL? | Vendor statement or relevant source inspection, actual import and lifecycle tests |
| Does it rely on native process globals or background threads? | Source/vendor documentation and safe startup/shutdown experiments |
| Does concurrent operation preserve application behavior? | Regression tests including contention, failures and resource cleanup |
| Is performance beneficial with the expected batch sizes? | Repeated workload-specific wall/CPU/memory measurements |

Pin supported configurations, maintain separate CI rows, and mark unavailable combinations unverified. Never force a private capability flag to make a test green. Use a separate OS process for a trusted incompatible component if that is a reasonable supported design, or choose an alternative dependency. Crash-prone or untrusted code needs a stronger isolation design and authorization.

## 13. Performance, resource management and choosing a concurrency model

First identify the bottleneck with a profiler and representative inputs. If an algorithm spends most of its time in Python loops, ordinary GIL-enabled threads are unlikely to provide CPU parallelism for those loops. Independent processes, independently locked interpreters or a supported free-threaded build may help. If it spends most time waiting for an API response, ordinary threads or async I/O may improve concurrency without a separate runtime per worker. If it spends time in a native kernel that releases the GIL, ordinary threads may already suffice. A vectorized or compiled algorithm may provide a larger improvement than changing interpreter configuration. Preserve correctness first.

### D09 — Compare pure Python computation with threads and processes

Save as a real file (`d09.py`), not a REPL cell. The explicit spawn context works without relying on the platform's default start method and requires the main guard. Use a fixed workload and bounded workers; allow the outer process 60 seconds. On a platform that cannot start subprocesses, record the process case as blocked rather than switching to threads. The following code prints wall time including pool construction and teardown.

```python
import multiprocessing as mp
from concurrent.futures import ProcessPoolExecutor, ThreadPoolExecutor
from statistics import median
from time import perf_counter


def work(n):
    total = 0
    for i in range(n):
        total += i * i
    return total


def main():
    jobs = (250_000,) * 4
    expected = [n * (n - 1) * (2 * n - 1) // 6 for n in jobs]
    for mode in ("sequential", "threads", "processes"):
        durations = []
        for _ in range(3):
            start = perf_counter()
            if mode == "sequential":
                out = list(map(work, jobs))
            elif mode == "threads":
                with ThreadPoolExecutor(max_workers=2) as pool:
                    out = list(pool.map(work, jobs))
            else:
                with ProcessPoolExecutor(max_workers=2,
                                         mp_context=mp.get_context("spawn")) as pool:
                    out = list(pool.map(work, jobs))
            durations.append(perf_counter() - start)
            assert out == expected
        print(mode, "median", round(median(durations), 6), "seconds")


if __name__ == "__main__":
    main()
```

Actual baseline output (CPython 3.13.5, Linux x86-64, `-S -B`):

```text
sequential median 0.03717 seconds
threads median 0.042064 seconds
processes median 0.095176 seconds
```

`sum(i*i for i in range(n))` is a mathematical description of the task. The closed form for the sum from zero through n−1 supplies an independent oracle rather than testing an implementation against itself. Each mode completes the same million loop iterations per trial, with no I/O inside the work function. The algorithm requires O(n) iterations and a small number of local integer objects; integer size grows with magnitude, so constant-size integer storage is only an approximation for bounded inputs. The sequential path creates no pool. The thread pool shares the interpreter. The process pool must initialize workers and transfer arguments/results; `spawn` creates fresh interpreter processes and does not assume a forked address-space snapshot. Never fork a live multithreaded application just to avoid startup cost; use the start-method contract for the chosen runtime and library.

Record all three trial values if you extend the code, not just the fastest. To separate steady-state processing from startup, build the pool once outside the timed region in a second experiment, warm workers with fixed jobs, and time repeated equivalent jobs. That answers a different question than the end-to-end test. Record both, not an unfair comparison of warmed threads to cold processes. Measure CPU quota and actual observed utilization before interpreting results. A pool of two workers is not evidence that both ran at once on two cores; neither speedup nor lack of speedup identifies exact scheduling events. The task is intentionally small, and process startup may dominate.

### D10 — Distinguish a process from an interpreter context

```python
import multiprocessing as mp
import os
from concurrent.futures import ProcessPoolExecutor

marker = 0


def worker():
    global marker
    marker += 1
    return os.getpid(), marker


if __name__ == "__main__":
    with ProcessPoolExecutor(max_workers=1,
                             mp_context=mp.get_context("spawn")) as pool:
        first = pool.submit(worker).result(timeout=10)
        second = pool.submit(worker).result(timeout=10)
    assert first[0] == second[0] != os.getpid()
    assert (first[1], second[1], marker) == (1, 2, 0)
    print("worker state persists across tasks; parent unchanged", True)
```

Actual baseline output (CPython 3.13.5, Linux x86-64, `-S -B`):

```text
worker state persists across tasks; parent unchanged True
```

The worker reuses its process-local module state; a new process does not necessarily mean a fresh process per task. In a service, stale caches, credentials and model state can persist across tasks in long-lived workers. Define cleanup, recycling policy and initialization. This experiment demonstrates process isolation for the ordinary Python module variable; it is not a security penetration test. A separate process can intentionally share memory or use the same external service. Compare with D02 and the optional D08: process IDs distinguish processes, but a shared PID cannot establish whether interpreter state is shared.

### 13.1 Mathematical reasoning and engineering trade-offs

Suppose an equivalent workload takes 100 ms sequentially; 80 ms is parallelizable, and 20 ms must be serial. With four independent execution resources, idealized Amdahl's law gives `20 + 80/4 = 40 ms`, or speedup `100/40 = 2.5`. Add 12 ms of transfer and coordination overhead and the time becomes 52 ms; effective speedup is about 1.92, and efficiency relative to four workers is about 48%. This is a model, not a measurement of this interpreter. If all 80 ms is Python work serialized by the same GIL, assuming it divides by four would be invalid. If CPU quota allows one core, the independent-resource assumption also fails. A faster core algorithm can change both the serial fraction and the most appropriate concurrency choice.

A simplified break-even model for `N` equivalent jobs of `w` seconds each is:

```text
sequential:           N*w
parallel idealized:  setup + ceil(N/p)*w + transfer + coordination
```

Here `p` is the number of genuinely available parallel resources, not merely requested worker count. When `N=8`, `w=0.025 s`, `p=2`, setup is `0.06 s`, and transfer plus coordination is `0.02 s`, the model gives 0.20 s versus 0.18 s. With setup 0.10 s, the parallel estimate becomes 0.22 s and loses. The model ignores load imbalance, queueing, allocator costs, cache pressure and variability; measure those when important. Compare latency percentiles, throughput and resource ceilings for real service decisions, not only the mean. Keep capacity for failure recovery and avoid unbounded queues.

| Model | Shared state / transfer | Where it can help | Main trade-offs |
|---|---|---|---|
| Sequential | One owner | Small or serial workloads | Simple and low overhead; no parallelism |
| Thread pool, same GIL | Shared Python objects | I/O waits or supported native GIL-releasing work | Synchronization, contention and native oversubscription |
| Async event loop | Cooperative tasks in a thread unless offloaded | Large number of nonblocking I/O operations | Requires compatible async APIs, blocking work stalls the loop |
| Free-threaded threads | Shared mutable data, no GIL when disabled | Parallel Python work with verified dependencies | More concurrency hazards, ABI and runtime support constraints |
| Independent-GIL interpreters | Interpreter-local state, explicit transfer | Trusted CPU work requiring separate runtime contexts | Extension compatibility, copying, process-wide crash boundary |
| Process pool | Separate process state, explicit transfer | CPU workloads, stronger fault boundaries | Startup, serialization, memory, lifecycle supervision |
| Native/vectorized code | Library-specific buffers and threads | Numeric kernels, preprocessing at scale | Library contracts, ABI, device and data-transfer costs |

For a worker pool, account for worker initialization (including imported module memory and any model copy), in-flight input/result storage, communication buffers, internal threads and cleanup. Subinterpreters can duplicate imports and caches, so they are not automatically more memory-efficient than processes; compare actual representative memory using the measurement layers in File 05. A process's RSS is not the sum of all private allocations, and summing RSS across processes can double-count shared pages. A pool may retain memory after task completion. If the task only returns a scalar, avoid transferring the entire object graph. If a worker must own a model, define whether that model is reconstructed per worker, shared under a supported library contract or accessed through a separate service.

## 14. Guided laboratory — bounded runtime-selection investigation

### Scenario and requirements

A synthetic data-preprocessing job receives integer record counts and returns the sum of squared indices in each record. You want to compare execution contexts while preserving result semantics. Build a tiny runner whose execution strategy is explicit and whose report records the real selected mode and runtime capabilities. It is not a production task scheduler and does not run arbitrary user-supplied functions.

The public contract:

- Input is a nonempty list or tuple containing at most 8 exact integers between 0 and 250,000 inclusive. Reject booleans, floats, generators, oversized and empty batches. The bound caps computation, not process memory availability.
- `mode` is one of `sequential`, `threads`, `processes`, `interpreters`; `workers` is an exact integer between 1 and 4. Sequential requires exactly one worker. Invalid inputs fail before any pool starts.
- Return a fixed-schema report with implementation, version, observed build flag and live GIL state (parent only), actual requested mode, worker count, job count, ordered integer results and elapsed wall seconds. No raw PIDs, environment values or file paths. Report parent capability, not assumed worker capability.
- The optional interpreter mode must raise a clear capability exception if the public executor is unavailable. Do not silently fall back. Import or runtime failures from available executors must propagate; do not claim support from mere discovery.
- All modes use the same trusted worker function; use an explicit spawn context for processes. Use executor context managers, and only launch from a main-guarded script. No production services, arbitrary code, external input files or network access.
- Independent expected results use the closed-form sum of squares, not a copy of the worker loop. Test behavior separately from timing. No assertion about which mode is faster.

### Step 1 — Implement `runtime_lab.py`

```python
import concurrent.futures as cf
import multiprocessing as mp
import platform
import sys
import sysconfig
from time import perf_counter


class CapabilityUnavailable(RuntimeError):
    """Requested runtime mechanism is unavailable."""


def validate(jobs, mode, workers):
    if type(jobs) not in (list, tuple) or not 1 <= len(jobs) <= 8:
        raise ValueError("expected 1..8 jobs in a list or tuple")
    batch = tuple(jobs)
    if any(type(n) is not int or not 0 <= n <= 250_000 for n in batch):
        raise ValueError("invalid job size")
    if type(mode) is not str or mode not in (
        "sequential", "threads", "processes", "interpreters"
    ):
        raise ValueError("unknown mode")
    if type(workers) is not int or not 1 <= workers <= 4:
        raise ValueError("invalid worker count")
    if mode == "sequential" and workers != 1:
        raise ValueError("sequential requires one worker")
    return batch


def transform(n):
    total = 0
    for i in range(n):
        total += i * i
    return total


def parent_capabilities():
    build = sysconfig.get_config_var("Py_GIL_DISABLED")
    probe = getattr(sys, "_is_gil_enabled", None)
    state = probe() if callable(probe) else None
    return {
        "implementation": sys.implementation.name,
        "version": platform.python_version(),
        "free_threading_build": True if build == 1 else False if build == 0 else None,
        "gil_enabled": state if type(state) is bool else None,
    }


def executor_for(mode, workers):
    if mode == "threads":
        return cf.ThreadPoolExecutor(max_workers=workers)
    if mode == "processes":
        return cf.ProcessPoolExecutor(max_workers=workers,
                                      mp_context=mp.get_context("spawn"))
    if mode == "interpreters":
        cls = getattr(cf, "InterpreterPoolExecutor", None)
        if cls is None:
            raise CapabilityUnavailable("public interpreter pool unavailable")
        return cls(max_workers=workers)
    raise ValueError("mode does not use an executor")


def run(jobs, mode="sequential", workers=1):
    batch = validate(jobs, mode, workers)
    start = perf_counter()
    if mode == "sequential":
        values = list(map(transform, batch))
    else:
        with executor_for(mode, workers) as pool:
            values = list(pool.map(transform, batch))
    elapsed = perf_counter() - start
    return {
        "schema_version": 1,
        "parent_runtime": parent_capabilities(),
        "mode": mode,
        "workers": workers,
        "jobs": len(batch),
        "results": values,
        "elapsed_seconds": elapsed,
    }


def main():
    import argparse
    import json
    parser = argparse.ArgumentParser(description="Fixed synthetic runtime lab")
    parser.add_argument("mode", choices=("sequential", "threads", "processes", "interpreters"))
    parser.add_argument("--workers", type=int, default=1)
    args = parser.parse_args()
    try:
        report = run([0, 1, 1000, 2000], args.mode, args.workers)
    except (ValueError, CapabilityUnavailable) as exc:
        parser.error(str(exc))
    print(json.dumps(report, sort_keys=True))


if __name__ == "__main__":
    main()
```

### Step 2 — Walk through the design

The `validate()` boundary checks input shape and length before converting the tiny built-in collection to a tuple. This is a snapshot for ordinary trusted inputs; it assumes the caller is not mutating the list concurrently. A production interface must define ownership or receive immutable validated data. Exact type checks deliberately reject booleans (`bool` is a subclass of `int`) and custom objects with user-defined iteration or numeric behavior. A worker bound is a policy, not proof the host has four cores. `transform()` is pure for validated input, creates local state and never touches shared global state. The main guard prevents recursive launch when spawn workers import the script.

`executor_for()` uses explicit branches; an unsupported interpreter executor raises rather than returning a misleading thread pool. It does not check every capability of that class and lets real construction/execution exceptions propagate. `pool.map()` produces results in input order even if tasks complete out of order. With a bounded list of eight jobs this eager submission is acceptable; a streaming production system would need backpressure and a cancellation policy. The `with` statement manages shutdown even if work raises. The timing starts before construction and ends after teardown, so it includes the relevant overhead. The capability report is gathered after work and describes the parent process/interpreter; it does not assert worker GIL state. The CLI exposes only fixed jobs and allowlisted strategy choices; no import by user-supplied name or dynamic execution occurs.

### Step 3 — Write and run independent tests (`test_runtime_lab.py`)

```python
import concurrent.futures as cf
import unittest
from unittest.mock import patch

from runtime_lab import CapabilityUnavailable, run, validate


def oracle(n):
    return n * (n - 1) * (2 * n - 1) // 6


class RuntimeLabTests(unittest.TestCase):
    def test_sequential_contract(self):
        jobs = [0, 1, 2, 3, 250_000]
        result = run(jobs)
        self.assertEqual(result["results"], [oracle(n) for n in jobs])
        self.assertEqual(result["mode"], "sequential")
        self.assertEqual(result["jobs"], len(jobs))
        self.assertEqual(jobs, [0, 1, 2, 3, 250_000])

    def test_thread_order_and_duplicates(self):
        jobs = [4000, 0, 2, 4000, 3]
        result = run(jobs, "threads", 2)
        self.assertEqual(result["results"], [oracle(n) for n in jobs])
        self.assertEqual((result["mode"], result["workers"]), ("threads", 2))

    def test_process_results(self):
        jobs = [0, 9, 1000]
        result = run(jobs, "processes", 2)
        self.assertEqual(result["results"], [oracle(n) for n in jobs])
        self.assertEqual(result["mode"], "processes")

    def test_reject_bad_jobs_before_pool(self):
        cases = ([], [0] * 9, [True], [1.0], [-1], [250_001], iter([2]))
        with patch("runtime_lab.executor_for") as factory:
            for jobs in cases:
                with self.subTest(jobs=type(jobs).__name__), self.assertRaises(ValueError):
                    run(jobs, "threads", 2)
            factory.assert_not_called()

    def test_worker_and_mode_validation(self):
        for mode, workers in (("unknown", 1), ([], 1), ("threads", True),
                              ("threads", 0), ("threads", 5), ("sequential", 2)):
            with self.subTest(mode=mode, workers=workers), self.assertRaises(ValueError):
                validate([1], mode, workers)

    def test_missing_interpreter_no_fallback(self):
        with patch.object(cf, "InterpreterPoolExecutor", None, create=True):
            with self.assertRaises(CapabilityUnavailable):
                run([3], "interpreters", 1)

    def test_report_schema(self):
        result = run([5])
        self.assertEqual(set(result), {"schema_version", "parent_runtime", "mode",
                                       "workers", "jobs", "results", "elapsed_seconds"})
        self.assertEqual(set(result["parent_runtime"]), {"implementation", "version",
                                                           "free_threading_build", "gil_enabled"})
        self.assertGreaterEqual(result["elapsed_seconds"], 0)
        self.assertEqual(result["schema_version"], 1)

    @unittest.skipUnless(hasattr(cf, "InterpreterPoolExecutor"), "public interpreter pool unavailable")
    def test_real_interpreter_pool(self):
        jobs = [2, 8, 0, 2]
        result = run(jobs, "interpreters", 2)
        self.assertEqual(result["results"], [oracle(n) for n in jobs])
        self.assertEqual(result["mode"], "interpreters")


if __name__ == "__main__":
    unittest.main()
```

Run from the trusted lab directory. Use the interpreter executable you identified earlier (do not substitute an unknown executable on PATH).

```bash
python -B runtime_lab.py sequential
python -B runtime_lab.py threads --workers 2
python -B runtime_lab.py processes --workers 2
python -B -m unittest -v test_runtime_lab
```

If the public interpreter executor is available, also run `python -B runtime_lab.py interpreters --workers 2` and observe the real optional test; otherwise the CLI should exit nonzero with a capability error and the real test should be reported as skipped. The mock test of the unavailable capability runs on any interpreter and verifies the error contract only; it is not evidence of interpreter execution. Do not change the skip condition to hide a failure in an available runtime. On a platform without process support, record the process result as blocked; adapt the test matrix deliberately rather than weakening the test.

### Step 4 — Debug and verify

Predict the CLI output for the four fixed jobs. The expected result list is `[0, 0, 332833500, 2664667000]`. Verify it with the independent oracle. The actual CPython 3.13.5 CLI produced this list in all three executable modes. In each of two startup configurations, the test run reported seven passed methods and one skipped real interpreter-pool test; the unavailable-mode CLI returned exit status 2. The controlled mutation failed three oracle tests and the restored suite returned to seven passes and one skip. Your own runs must record actual results. A report's actual elapsed time depends on startup and machine load. Verify rejection of zero workers and malformed modes. Compare a conventional build and, if available, free-threaded/3.14 public executor builds with real runs. Record the exact number of passed, failed and skipped test methods separately; a skipped test is not a pass. Compare the actual report to your runtime policy.

Make a copy of the implementation in a disposable scratch directory and deliberately change `range(n)` to `range(n + 1)`. The oracle tests should detect the off-by-one defect. Revert, rerun and confirm the clean result. This controlled mutation tests the sensitivity of the tests without weakening them. Also implement one new test before modifying the code, for example maximum batch size or invalid worker type. Don't submit an independent exercise by merely modifying an assertion to match a flawed output. Preserve failed logs and the correction record.

### Step 5 — Acceptance and operational limitations

| Acceptance criterion | Required evidence |
|---|---|
| Same results across available modes | Exact oracle comparisons including zero and duplicates |
| Input bounds and explicit strategy | Negative tests; verify no pool constructed for bad input |
| No fake capability | Missing-executor negative test; real optional test when available |
| Cleanup | Main guard, context managers, outer timeout and no persistent workers after exit |
| Minimal report | Exact fields, no raw environment, executable paths or data secrets |
| Equivalent measurement | Same fixture, explicit worker count and timing scope |
| Independent explanation | Trace where state resides and why timing does not establish GIL state |

No production readiness claim follows. There is no retry mechanism, task cancellation protocol, tenant boundary, worker-health supervision or memory quota enforcement. The lab is deliberately bounded and local. A blocked optional runtime stays in the evidence matrix. Do not interpret one test passing as proof of race freedom; later engineering needs representative dependency integration and concurrency stress tests with explicit limits.

## 15. Independent programming exercises (complete without AI first)

These tasks are specifications, not completed solutions. Keep all workloads synthetic, small and under an external process timeout. Write tests independently before asking for review. Use a separate scratch repository, not modifications to the supplied curriculum.

### Exercise A — Reservation invariant under deterministic contention (core)

Implement a `CapacityPool` that accepts an exact nonnegative integer capacity up to 1000. A `reserve(units)` call accepts a positive exact integer and returns a boolean; successful reservations decrease remaining capacity and rejected reservations leave it unchanged. Provide a thread-safe snapshot. Use two workers and a barrier outside the critical section to start attempts at the same time. With capacity 1 and two requests for 1, exactly one succeeds and remaining capacity is 0. With capacity 3 and requests for 2 and 2, exactly one succeeds and remaining capacity is 1. Include invalid inputs (0, negative, bool, non-integer), zero capacity and a mixed batch. Test both result counts and conservation (`initial == remaining + successful_units`). Do not assert which thread wins. Demonstrate a deterministic interleaving of a separate incorrect specimen rather than relying on millions of iterations to trigger a race. Explain the scope of the shared lock and why it would not protect two process-local copies of capacity.

### Exercise B — Runtime capability and dependency matrix (intermediate)

Design a fixed-schema capability reporter with states `available`, `unavailable`, and `unknown`, keeping build and runtime GIL status separate. Record interpreter family/version, OS/arch, declared build flag, runtime probe availability, public interpreter API discovery and an actual optional operation result. Accept only fixed allowlisted trusted standard-library probes, no arbitrary module names or environment dumps. Write tests for a conventional-build fixture, absent probe, false runtime state and import failure; simulated rows must be explicitly labeled synthetic. Run a real baseline row and optional 3.14/free-threaded rows only when available. Explain why installation, import and concurrent correctness are different evidence levels. Expected acceptance: no absent probe represented as GIL disabled; no discovery represented as a passed execution; fixed keys; missing runtime recorded as blocked. Provide a short compatibility decision for a hypothetical native numerical package, using release-specific documentation rather than assuming a wheel exists.

### Exercise C — Interpreter-local worker state and transfer (specialist extension)

Implement a bounded trusted message protocol with `job_id`, operation name from a fixed set and a list of at most 32 integers. Use JSON bytes (limit 2048 bytes) for an explicit transfer contract, reject wrong shape, unexpected keys, out-of-range values and unsupported operations, and return a deterministic response including the job ID. First verify parsing and ownership independently with a local queue. If CPython 3.14 public interpreters are available, create an idle interpreter, prepare its main namespace with a cross-interpreter queue and a fixed trusted operation, transfer a small message, receive one response using a timeout, and close the interpreter in `finally`. Compare interpreter-local marker values and process IDs without exposing raw addresses. Do not execute strings supplied by messages; use a fixed trusted function or fixed literal source. If the feature is unavailable, preserve the tested protocol and mark the real interpreter integration blocked rather than passing it using a regular queue. Test malformed JSON, excessive payload, unknown operation, transfer failure, exact response and cleanup. Explain the shared process boundary and why it is not a secure plugin sandbox.

### Exercise D — Runtime selection ADR and benchmark (advanced)

Build a runner for the same bounded pure-Python computation and a simulated waiting workload (no network). Compare sequential, two-thread and two-process modes; include optional free-threaded or interpreter-pool configurations only when supported. Keep total jobs and expected outputs equal and record five repeated measurements for end-to-end and warm-worker cases separately. Use no more than 4 workers, 8 jobs, 250,000 iterations per job, 0.05-second synthetic waits per job and an outer timeout of 60 seconds per experiment process. Capture version, live GIL, worker count, timing method, median and range; optionally measure peak RSS separately with the caveats from File 05. Calculate speedup `T_seq/T_parallel`, efficiency `speedup/workers` and a break-even estimate with stated assumptions. Do not assert performance ordering. Write a one-page ADR: context, workload, alternatives, data-transfer cost, extension compatibility, isolation requirement, observed results, recommendation, risks, rollback and conditions that would change the choice. Reject a recommendation for untrusted tasks based solely on subinterpreters. Acceptance: identical results, no hidden fallback, evidence for every claimed tested row, no production guarantees from synthetic timing, and an independently defendable decision.

## 16. Systematic debugging and real-world engineering applications

### Troubleshooting workflow

Start with a reproducible failure and a small trusted fixture. Record interpreter/version/build/live state before changing configuration. Trace state ownership, then classify the symptom: correctness, deadlock, import compatibility, startup failure, throughput regression or memory growth. Find a test oracle independent of the implementation. Change one factor at a time and preserve failing evidence. Never disable a runtime safeguard to make a result green. File 09 covers authorized post-mortem debugging and File 10 covers instrumentation; do not attach to unrelated running processes in this lesson.

| Symptom | First investigation | Corrective direction |
|---|---|---|
| Two CPU threads show no speedup | Profile Python/native split; check GIL state and CPU quota; compare equivalent workload | Change algorithm, use suitable parallel model, or retain sequential execution |
| Free-threaded build still reports GIL enabled | Confirm live state after trusted dependency imports; inspect startup settings and warnings | Choose compatible dependency/build or document conventional execution; do not force unsafe mode |
| Lost updates despite GIL | Reconstruct read/check/write interleaving and lock scope | Protect complete invariant or use message ownership |
| Worker hangs during shutdown | Inspect future/queue waits, lock order, missing participant, task length and ownership | Bound tasks, consistent lock order, correct cleanup; use disposable repro |
| Process spawn fails | Check main guard, importable worker, platform, exception and start-method support | Run a real module file in a trusted directory; avoid lambdas or closures as worker entrypoints |
| Interpreter worker import fails | Inspect exact extension, version, API availability and support declaration | Use supported alternative; isolate with process if appropriate; preserve error evidence |
| Interpreter pool runs but state differs | Check interpreter-local imports and serialization rather than assuming globals shared | Explicit data contract, initializer and per-worker state policy |
| Native numerical work slows with more workers | Inspect native thread pool count, CPU/GPU contention and memory bandwidth | Bound total concurrency; benchmark under fixed resource limits |
| Memory grows with many workers | Measure per-worker state, serialized in-flight objects, traced memory and process memory separately | Bound queues, avoid model duplication where supported, test lifecycle |

### Where this matters in industry

**Software/backend engineering:** request handlers share application caches or admission counters. Protect logical invariants; use database transactions for cross-process state. Threads often serve blocking clients, while pure Python CPU transformations may belong in a worker pool. A separate runtime per request is rarely justified without workload evidence.

**Data engineering:** parsing, normalization and aggregation may spend time in Python loops or optimized native libraries. Choose batch sizes to balance transfer and memory costs. Keep ETL transformations pure where practical; avoid sharing mutable intermediate collections. Use bounded queues and preserve ordering or explicitly document reordering.

**ML and inference engineering:** preprocessing, tokenization and postprocessing may have very different GIL behavior from inference kernels. Vendor-specific native libraries may release the GIL or run internal pools; verify exact versions instead of assuming behavior. GPU kernel launch and synchronization are separate concerns. Duplicating model weights across processes or interpreters can dominate memory; never infer lower memory simply from sharing an address space. Benchmark with representative synthetic or authorized inputs and realistic warm-up.

**MLOps/platform engineering:** build a tested matrix for standard/free-threaded interpreters, native wheels, OS, architecture and optional runtime features. A deployment admission check should not claim free threading solely from a build suffix. Monitor resource limits, worker failures and runtime warnings. Keep a rollback path to a known-good conventional runtime.

**Generative AI and agent engineering:** API waiting workloads may benefit from bounded concurrency, but agent tools are not trusted merely because they execute in a subinterpreter. Separate untrusted code with a deliberately secured process/container/VM policy; control secrets, network and filesystem access. Use explicit operation registries and data contracts from Module 26. Model inference throughput decisions require end-to-end evidence including queueing and tokenization, not just a Python arithmetic benchmark.

**AI infrastructure:** workers may be constrained by CPU quota, memory bandwidth or device memory; a worker count multiplied by native thread count can cause oversubscription. Select an execution model that supports the dependency stack and failure boundary, then benchmark before committing to an architectural migration. Distributed scheduling, native ABI engineering, security sandbox design and GPU kernels are downstream topics, not mastered by this lesson.

## 17. Knowledge assessment, misconceptions and AI-assisted verification

Answer these without notes or AI first. Predict experiment output before running. Compare to the explanations only after writing your answers. A correct answer includes a mechanism, an example and a limitation where applicable.

| Question | Answer guide (review after attempting) |
|---|---|
| 1. What is a Python interpreter state versus a thread state? | Interpreter groups runtime context; thread state belongs to one interpreter and carries per-thread execution state. |
| 2. Is a Python frame an OS thread? | No; a frame is a code-block execution context, and an OS thread can execute many frames. |
| 3. Why was the GIL useful historically? | It serialized many internal operations, simplifying reference management and protecting mutable runtime structures. |
| 4. Can a GIL-enabled process use several cores? | Yes, e.g. native work that releases the lock, separate independent-GIL interpreters, or additional native threads. |
| 5. Does a switch interval guarantee fairness or exact scheduling time? | No; it is a requested runtime interval, with execution points and OS scheduling affecting handoff. |
| 6. What is the native attach/detach distinction? | Most Python C API use requires attached thread state; on GIL-enabled builds attaching normally acquires the GIL. |
| 7. Why still need thread state on free-threaded Python? | Execution, exception state and runtime coordination still require it; disabled GIL is not absence of runtime state. |
| 8. Why does D04 lose an update? | Two reads precede two writes of the same computed value; an application lock around the entire operation prevents this interleaving. |
| 9. Does `Py_GIL_DISABLED=1` establish live GIL disabled? | No; it identifies build capability, and startup configuration or extension import may enable the lock. |
| 10. What changes in Python 3.13 versus 3.14 free threading? | 3.13 experimental optional, 3.14 supported optional; actual build and dependencies remain separate decisions. |
| 11. How does PEP 684 differ from PEP 703? | Independent GILs per configured interpreter versus enabling no-GIL thread execution within a free-threaded interpreter. |
| 12. Does `create()` automatically create a concurrent thread? | No; a separate thread or pool is needed for concurrent interpreter execution. |
| 13. Which subinterpreter resources remain shared? | OS process identity and address space, file descriptors, native library state and selected process/runtime resources. |
| 14. Why can separate interpreter imports fail for a native module? | Its support declaration or internal state isolation may not meet the independent-GIL configuration requirements. |
| 15. Can you pass an arbitrary mutable object by shared reference to another interpreter? | No general guarantee; use supported transfer/copy mechanisms, with special shared types requiring explicit synchronization. |
| 16. Is a subinterpreter a security sandbox? | No; the process address space and native crash boundary remain shared. |
| 17. When might a process pool be slower than sequential? | Small tasks, startup, transfer, CPU quotas, memory pressure and coordination overhead can dominate. |
| 18. What evidence would justify choosing a free-threaded build for inference? | Verified build/live state, exact dependency/ABI support, correct results and concurrency tests, representative benchmark, resource/failure trade-offs and rollback. |

Common misconceptions to reject: GIL equals one OS thread; Python is universally single-threaded; every C call releases the GIL; a lock makes every external resource transaction safe; free threading means no locks; subinterpreters are processes or secure sandboxes; every 3.14 build supports every optional API; removing the GIL guarantees speedup; a passed mock proves actual optional runtime support; a faster short run proves production capacity. For each, give a counterexample from the lesson and state its evidence scope.

### Independent AI-code review exercise

Before using AI, implement and test Exercise A. Then, if desired, ask an assistant to review the code for a specific invariant. Treat the generated changes as untrusted suggestions. Identify any claim that a multi-step update is safe because CPython has a GIL, that a free-threaded build is always running without a GIL, or that a queue can transmit arbitrary objects without copying. Reject those claims unless supported by the exact documented contract. Review changes for missing `finally`, skipped optional tests relabeled as passed, unbounded workers, hidden fallbacks, reliance on private subinterpreter APIs, arbitrary dynamic imports, and unsafe deserialization. Independently write a holdout boundary test, inject a small mutation, verify the failure, revert and rerun. Explain every change without the AI response. Save the diff and actual commands, not an assistant's unverified statement that it ran tests.

## 18. Completion evidence and mastery gate

Keep evidence outside the curriculum source tree in your own scratch location. Record the interpreter implementation/version/build, OS/architecture, CPU observation and startup flags. Store the D01 report at startup and after any trusted dependency imports. Record D02–D10 actual output or skip/failure status, elapsed times and limitations. For each optional environment, separate documented support, discovered API, actual import, operation, correctness tests and performance. The optional 3.14 experiment is not mandatory evidence of local execution if the runtime is unavailable, but the conceptual understanding and honest blocked row are mandatory. Do not mark an unrun test as passed. The module's formal completion gate and approved shared standards govern the overall curriculum when available; this is a proposed lesson-level rubric.

| Criterion | Observable learner evidence |
|---|---|
| State and lock model | Draw OS thread / thread state / interpreter / frame relationships and explain GIL handoff |
| Synchronization correctness | D04 trace and independent Exercise A invariant tests |
| Runtime detection | Actual build and GIL observations, unknown/unavailable behavior tested |
| Version awareness | Correct distinctions for 3.12 C API, 3.13 optional free threading, 3.14 public API and supported free threading |
| Isolation and communication | Explicit copy/shared-state model; fixed bounded protocol and optional interpreter result or blocked row |
| Native boundary | Explain attachment, GIL release, extension compatibility and why a declaration is not proof |
| Performance reasoning | Equivalent-work timing, independent oracle, calculations, resource limits and limitations |
| Engineering decision | ADR comparing alternatives and failure boundaries, no unsupported security or speed claims |
| Independent defence | Explain and change one implementation without AI, holdout test and mutation evidence |
| Reproducibility and safety | Commands, results, cleanup, no secrets, no untrusted execution, no fabricated evidence |

Use 0 = cannot explain or demonstrate, 1 = with guidance, 2 = independently demonstrated and verified. Aim for 2 on every core criterion; unresolved correctness, security or evidence-integrity issues block mastery regardless of score. Reattempt failed criteria with a new fixture. Optional target execution unavailable means a blocked compatibility row, not a learner claim of mastery over that runtime's behavior. Record any deviation from the proposed lab and justify why its evidence is equivalent.

### Evidence record (fill after execution)

| Field | Learner entry |
|---|---|
| Date / actual interpreter / OS / architecture | |
| Build flag / live GIL before and after trusted imports | |
| CPU count and relevant resource restrictions | |
| Commands, source versions and output locations | |
| Passed / failed / skipped tests | |
| Available and blocked optional-runtime rows | |
| Benchmark workload, timings, speedup and limitations | |
| Mutation / holdout result and restoration | |
| ADR decision, risk and rollback conditions | |
| Independent explanation, remediation and retest | |

The next scheduled topic is `09-post-mortem-and-remote-attach-debugging.md` in SC04. This lesson prepares you to reason about thread and interpreter state when diagnosing a running or failed program; the next file owns authorized debugging operations. Do not advance to intrusive diagnostics without the appropriate permissions and prerequisite understanding.
