# Multiprocessing start methods: fork, spawn and forkserver

**Discipline:** 02-Python Programming & DSA/  
**Stage:** 01-Programming & Computational Thinking/  
**Category:** C06-Concurrency, Parallelism and Performance Engineering/  
**Module:** 19-Concurrency-Parallelism-and-Asynchronous-Python/  
**Subcategory:** SC02-Threads-Processes-Executors-and-Start-Methods/  
**File:** `16-multiprocessing-start-methods-fork-spawn-and-forkserver.md`  
**Scheduled position:** 06/37 category; 06/21 module (File 16 is deliberately studied before File 05).  
**Baseline:** conventional CPython 3.13; compare 3.14, including relevant maintenance-release changes.  
**Study time:** approximately 4–6 hours plus platform-specific investigation.  
**Required packages:** standard library only. No paid API or external service.

## 1. Purpose and learning outcomes

You already know how to submit jobs to a process pool, retrieve results through futures, and write import-safe worker functions. This lesson answers a deeper question: **how did those worker processes come into existence, and what state do they start with?** Two programs can submit exactly the same function and arguments but observe different globals, imported modules, file handles, startup delays or initialization failures because of their start methods.

Imagine an ML preprocessing service that loads a large vocabulary, opens a database connection, initializes a numerical library and then creates four workers. Does each worker see the vocabulary? Does it own the connection? What if the library already created native threads? These are questions about initialization and ownership, not simply about whether the machine has four cores.

By the end, you should be able to:

- Explain `fork`, `spawn` and `forkserver` with original process-tree and memory diagrams.
- Predict which state comes from the application parent, a fresh interpreter, or a fork server, and distinguish inherited state from explicitly transferred inputs.
- Explain copy-on-write (COW), descriptor inheritance and why inherited state does not automatically mean shared mutable Python objects or safe resources.
- Explain the risk of forking a multithreaded process, including threads created outside the Python `threading` module.
- Identify supported methods and current defaults at runtime, distinguish Python version/platform/build, and choose a context deliberately.
- Write import-safe processes and executors, with explicit worker initialization and a caller-supplied context.
- Measure cold and subsequent process start-to-exit costs, identify experimental limitations, and choose a method with a defensible correctness, portability and resource budget.
- Investigate initialization errors, unsupported methods, serialization failures and hangs without weakening safety controls.

Progression: revise → predict → trace → implement → measure → test → independently redesign → defend. Do not confuse completing the lesson with demonstrating mastery. Module 19's final project will combine this knowledge with synchronization and bounded queues.

## 2. Prerequisites and readiness check

| Prerequisite | Why it matters | Revision owner |
|---|---|---|
| OS processes, virtual address spaces, page mappings, threads, file descriptors | Understand process creation and COW | Computer Fundamentals: OS/process and memory modules |
| Python functions, module scope, imports, main guard | Understand how new interpreters find worker code | Modules 04 and 08 |
| Exceptions, `try/finally`, context managers | Release resources when startup fails | Modules 06 and 12 |
| Serialization and trust boundaries | Transfer small trusted task descriptions | Module 15 |
| Concurrency, I/O vs CPU, GIL/build identification | Choose processes rather than assuming parallelism | SC01, Files 01, 02, 14 |
| Worker pools, futures, process isolation and pickling | Understand process-pool initialization and result retrieval | SC02, Files 03, 04 |
| Monotonic duration measurement and tests | Record useful evidence, not exact scheduling assumptions | Modules 14 and 09 |

Before reading further, answer these without AI: Does a process have its own address space? Can two threads in one process access the same list? Why does a top-level worker need to be importable? What is the difference between a future timing out and a worker exiting? Which clock is appropriate for an elapsed interval? If you cannot explain one, revise its owner and retry. Learner prerequisites are not assumed passed merely because earlier files were generated.

Scope boundary: this lesson teaches start methods and initialization contracts, not all process APIs again. Lock correctness belongs to File 05, queues and backpressure to File 06, shutdown and leak testing to File 15, comprehensive profiling and memory measurement to Module 21, and CPython allocator internals to Module 27. Distributed worker scheduling and GPU-runtime internals are later disciplines.

## 3. Mental model: what happens before a worker runs?

A **program** is stored code; a **process** is a running instance with an OS identity, memory mappings and resources. A **thread** is an execution unit within a process. A **worker** is a process or thread assigned a role by your application, not a separate OS primitive. A **start method** is the mechanism Python's multiprocessing implementation uses to establish the child's runtime and transfer the instructions needed to begin work.

```text
Application chooses context
        |
        v
construct Process(target=worker, args=...)
        |                   (no child has started yet)
        v
start() -> platform/method-specific creation -> bootstrap
        |                                      |
        |                                      v
parent may continue                       invoke target
        |                                      |
        v                                      v
join(timeout) / observe future            result, error, exit
```

The OS schedules runnable threads in the resulting processes. Creating processes does not guarantee simultaneous CPU execution: available cores, CPU quotas, affinity, scheduler decisions and workload shape matter. Conventional CPython interpreters in separate processes have separate GILs; this is not an assertion that every process can run on a separate core. A free-threaded build changes the thread-based alternative, not the need to reason about process creation and external-library safety.

Distinguish three questions:

1. **Launch:** how did the new process obtain its runtime?
2. **Transfer:** what function, arguments, resources or initialization data does it receive?
3. **Execution:** when can it run, produce a result and release its resources?

The same `Process` and `ProcessPoolExecutor` surface APIs can have different answers to the first two questions. Never select a start method merely because its name sounds faster.

## 4. Fork: a child starts from a snapshot of the caller

### 4.1 Mechanism

On supported POSIX platforms, the operating-system fork primitive creates a child from the calling process. The low-level `os.fork()` returns a distinct value in each process: the child's PID in the parent and zero in the child. Multiprocessing uses its own bootstrap around this operation; your application normally calls `ctx.Process(...).start()`, not `os.fork()` directly.

At creation, the child's private address space represents the parent's existing state. The child continues through the multiprocessing bootstrap instead of starting the ordinary script again from the beginning. It obtains the target already present in inherited memory. Its PID is distinct and only the calling thread survives in the child, although memory representing state of other threads can survive. Not every OS attribute is copied (pending signals, CPU-accounting counters and some locks are examples of exceptions). Python itself adjusts some internal state during bootstrap; do not infer exact OS-level duplication of every interpreter field.

```text
Application parent: PID P
  imported code | global list [10, 20] | file descriptor table
                      |
                 OS fork (snapshot)
                      |
       +--------------+----------------+
       |                               |
Parent: continues                 Child: PID C
list [10, 20]                     list [10, 20]
                                  target appends 99
                                  list [10, 20, 99]
```

The parent does not observe the append in a normal private list. If both process-local lists happen to print the same `id()` value, that is not proof of shared memory: object addresses are interpreted within each process. Explicit shared memory and IPC require a separate contract. Similarly, a process boundary is not a security sandbox; children may execute under the same user identity and have access to many of the same filesystem resources.

### 4.2 Copy-on-write and the physical memory trade-off

On Linux, fork typically initially maps private pages in parent and child to the same underlying physical pages. The kernel uses page protection and handles writes to make a private copy as needed. Virtual address ranges are separate even where the physical backing is initially shared.

```text
Before a write:                    After child writes page B:
parent A ----+                     parent A -----+--> original A
child  A ----+--> physical A       child  A -----+
parent B ----+                     parent B --------> original B
child  B ----+--> physical B       child  B --------> private B'
```

COW avoids eagerly duplicating every private physical page. It does not eliminate process metadata, page tables, interpreter bootstrap, scheduling or later copying. Python object reference updates, allocation, garbage collection and native code can dirty pages even when application code describes a dataset as read-only. Explicit shared mappings can instead remain shared; do not apply the private-page diagram to all memory mappings.

Worked model (illustrative, not measured): assume 100 MiB of initially shared private pages, a 4 KiB page size, and two workers each modifying 25 MiB of distinct private pages relative to the parent. Initially the common pages occupy about 100 MiB of physical memory. After both writes, the idealized additional private backing is 2 × 25 = 50 MiB, giving 150 MiB for these pages, ignoring all other allocations and metadata. 25 MiB / 4 KiB = 6,400 pages per worker. This is a simplified accounting exercise, not a prediction of a Python heap. Real systems can use other page sizes, huge pages or different allocator behavior.

**RSS** (resident set size) counts resident pages mapped into a process, including shared pages; summing RSS across workers may double-count shared pages. **PSS** (proportional set size, where available) apportions shared residency; **USS** is a commonly used concept for private resident memory. Container-wide memory accounting follows its own rules. None of these is identical to Python-level allocation tracing. Record the exact metric and platform. Do not claim that `fork` is free or guarantees low RAM usage. Module 21 teaches how to measure actual allocation and retention.

### 4.3 Resource inheritance is different from Python object sharing

A file descriptor is a process-local integer referring to an OS resource. In a POSIX fork, a child can inherit copies of descriptor entries that refer to the same underlying open file description. For regular files this may share the current file offset and status flags. Closing one copy does not necessarily close the underlying resource while other references remain. A copied user-space buffered file object may also have copied buffers; flushing them in both processes can duplicate output.

A non-inheritable (close-on-exec) descriptor is normally closed across `exec`, not automatically across `fork` alone. Multiprocessing may explicitly manage its internal descriptors. Never conclude from a matching descriptor number alone that the same file was inherited; that number can be reused for another resource. In the Linux lab we compare device and inode for one still-open temporary file, without reading or writing through the child's descriptor. This is a narrow check, not a complete descriptor-leak audit.

Database connections, sockets, TLS sessions, locks, logging handlers and accelerators often have runtime state that cannot safely be reused after a fork. Re-open or initialize such resources in the correct worker according to their documented ownership requirements. A copied credential or file descriptor may be an unintended access path; give each worker only the data and authority it needs.

### 4.4 Why fork and multithreading conflict

```text
Parent:
Thread A owns native lock L        Thread B calls fork
                     |                        |
                     +----- snapshot ---------+
Child:
Thread B survives; lock L may still appear locked
Thread A does not exist here -> cannot release L
Child calls a routine needing L -> potential permanent wait
```

The danger is not limited to `threading.Lock`. Allocators, logging, network stacks, BLAS/OpenMP, GPU runtimes and system libraries may hold locks or create native background threads. Even a single-thread-looking Python script can have multiple OS threads. Python 3.12+ can emit a `DeprecationWarning` when it detects multiple threads at `os.fork()`; a missing warning does not establish safety. The operating-system restrictions on executing code after a multithreaded fork before an exec are stronger than ordinary Python lock guidance. At-fork handlers cannot magically make every imported library safe.

Do not reproduce this by intentionally deadlocking a multithreaded process. Use the diagram and safe inspection. For real applications select `spawn` or a compatible `forkserver` configuration, unless a carefully reviewed environment and all relevant dependencies explicitly permit fork. On macOS, direct fork is especially problematic because system libraries can start threads. The optional lab below refuses direct fork outside a fresh Linux terminal process and checks both Python and OS thread counts; passing those checks is necessary for this exercise, not sufficient certification of general fork safety. Never bypass the guard to get a timing sample.

## 5. Spawn: initialize a fresh interpreter

### 5.1 Bootstrap and imports

Spawn launches a new interpreter. Python sends preparation information and the serialized process description; the child initializes its runtime and loads the main module as needed, reconstructs the process target and arguments, and invokes the worker. Unlike fork, it does not receive the parent's entire live Python heap. The child may receive selected configuration (e.g., environment inherited by the launched process, import path, working directory or explicitly transferred resources). Do not confuse a fresh interpreter with an empty environment or a security boundary.

```text
Parent: import module; STATE = [10]; append 20
   |
   +-- preparation data + serialized target/args ---> fresh interpreter
                                                      imports module
                                                      STATE = [10]
                                                      executes target
```

The main guard protects the entry point from recursively creating more workers during import. Top-level definitions belong outside the guard. Parent-only execution, CLI parsing, process start, database connection establishment and server startup belong in the guarded entry point or an explicitly called lifecycle function. In CPython multiprocessing's ordinary script bootstrap, the main module can execute under the internal name `__mp_main__`; don't build application logic around that implementation detail. The supported contract is to use the normal `__main__` guard and importable functions.

Example trace: the module sets `STATE = [10]`. The parent changes it to `[10, 20]` inside the guard. A spawned worker sees `[10]` when it imports the module, unless the parent explicitly sends configuration or the worker initializes its own state. The child appends 99: its list is `[10, 99]`; parent's remains `[10, 20]`.

A function normally needs a reconstructible qualified name in an importable module; serializing it does not ship arbitrary executable source or captured local state. Lambdas, nested functions, live generators and arbitrary resource handles generally fail standard transfer. Some specific multiprocessing resources support specialized handle transfer; use those documented contracts instead of trying to pickle arbitrary handles. Never unpickle data from unknown users or remote untrusted services.

### 5.2 Why use spawn?

Fresh initialization makes dependencies more explicit and avoids inheriting most irrelevant descriptors and in-memory parent state. It is supported on Windows and POSIX and is the ordinary default on Windows and macOS. Costs include interpreter startup, imports, dependency initialization, and serialization. A heavy model or large lookup table may be loaded separately in every worker, producing a large memory footprint. Measure startup separately from steady-state requests and initialize immutable configuration once per worker if feasible.

Spawn is not automatically deadlock-proof; imported modules may still contain poor synchronization, recursive initialization or other side effects. It is not automatically compatible with interactive notebooks, frozen executables, embedded runtimes or unusual packaging. Use a terminal `.py` script for the labs. The `freeze_support()` helper is relevant for supported frozen Windows programs, but not a universal fix for POSIX frozen applications; verify your packaging tool and deployment environment.

## 6. Forkserver: fork from a controlled intermediary

When first needed, the forkserver strategy launches a separate server process. The application requests child creation through a local communication mechanism; the server forks a worker and transfers the necessary resources/bootstrap information. The worker's private memory starts from the server's image, not the application parent's live heap. Task arguments still must meet serialization requirements. The server is generally single-threaded unless imports or system components introduce threads as side effects.

```text
Application parent P (may have background threads)
         |
         | request worker + preparation/handle transfer
         v
Fork server S (intended controlled, thread-free bootstrap)
         |                              |
        fork                           fork
         v                              v
       Child A                        Child B
    bootstrap target               bootstrap target
```

The OS parent PID of a forkserver child can be the server's PID, not the application's PID. The application still owns the multiprocessing process object and can observe its exit via the multiprocessing abstraction. Application module globals do not become synchronized with the server just because the application requested a child. The server may preload modules; the child's import behavior therefore depends on preloaded state and the bootstrap. It is not accurate to say every forkserver child imports every module from scratch or shares all parent imports.

`multiprocessing.set_forkserver_preload(module_names)` is an advanced option to preload importable modules into the server before it starts. It must be configured before the server is launched to affect its image. Do not preload modules that start threads, own sockets or initialize unsafe runtimes. A module can fail to import; do not treat configuration as proof that preloading succeeded. Preloading can trade server initialization cost and memory retention for faster worker creation. We do not enable custom preload or benchmark it in this lesson. Establish the baseline first, and separately verify import and memory behavior if you later change it.

On supporting POSIX systems, forkserver can avoid forking the application parent directly and amortize server startup across subsequent workers. It depends on platform support for descriptor transfer and a usable temporary directory. A server plus resource tracker can mean extra processes beyond the worker count. These helper processes have a different lifecycle from direct children and may survive an individual pool's shutdown until the Python program exits. `active_children()` is not a complete OS process inventory.

## 7. Version, platform and build matrix

Use the following as documentation-level expectations for ordinary conventional CPython desktop/server builds. Explicit choices, process embedding, configuration and maintenance releases can change behavior. Query the executable you actually run.

| Platform | 3.13 typical default | 3.14 typical default | Availability notes |
|---|---|---|---|
| Windows | spawn | spawn | No POSIX fork/forkserver |
| macOS | spawn (since 3.8) | spawn | POSIX methods may be listed if supported; direct fork discouraged; check forkserver availability |
| Linux | fork | forkserver where supported | Typically all three; environment must support server startup |
| Other POSIX | commonly fork where supported | forkserver on supporting platforms, otherwise spawn | Inspect actual build; do not generalize Linux |

3.4 added spawn on POSIX and forkserver on supporting POSIX systems. 3.8 changed macOS default to spawn. 3.12 added detection-dependent warnings for multithreaded fork. 3.14 changed the default away from fork; fork is not the ordinary default on any supported platform in 3.14. In 3.14.9 and later in that series, the documented default selection falls back to spawn when forkserver would require an unavailable writable temporary directory; earlier 3.14 patches could attempt forkserver and fail. Selecting forkserver explicitly does not guarantee the environment supports starting it. This is a maintenance-release distinction, not a claim about every 3.14 executable.

Record the interpreter version, `sys.implementation.name`, interpreter build and actual GIL status where available, OS and architecture, supported methods, global default and explicit context. File 14 explains how to inspect the build and GIL status. A process creation policy should not rely on implementation details of alternative Python interpreters. Free-threaded builds require their own extension and start-method safety checks.

### API reference within this lesson

| API | Contract and caution |
|---|---|
| `mp.get_all_start_methods()` | List supported method names; default first by documented contract. Listing does not prove a launch is safe or successful. |
| `mp.get_start_method(allow_none=True)` | Global selected method or `None` if not yet established. Avoids forcing default selection. |
| `mp.get_start_method()` | Get global method, selecting default if necessary. Calling it may establish global state. |
| `mp.get_context(method)` | Get a specific context; unsupported names raise `ValueError`. With no method, obtains the global context. |
| `mp.set_start_method(method)` | Application-wide choice, normally once in guarded main before multiprocessing resources are created. A repeated non-forced call raises `RuntimeError`. |
| `ctx.Process(...)` | Create process object using that context; `start()` creates child, `join(timeout)` waits, check `is_alive()`/`exitcode`. |
| `ctx.Pipe(duplex=False)` | Return receiving and sending endpoints; close unused/owned ends. Trust data transferred via `recv()`. |
| `ctx.Lock()`, `ctx.Queue()`, `ctx.Event()` | Construct synchronization/IPC objects belonging to that context. Detailed semantics follow in Files 05–06. |
| `ProcessPoolExecutor(mp_context=ctx, max_workers=n, initializer=..., initargs=...)` | Launch workers with selected context and initialize each worker before executing jobs. A failing initializer breaks the pool. |

Objects created by one context are not guaranteed compatible with processes started by another. In particular, a lock from a fork context cannot generally be passed to spawn or forkserver children. Choose the context first, then construct compatible primitives. Do not force-reset the global method as a library workaround. Some implementation paths can initialize a previously unset default while launching workers even when the caller supplied an explicit context; the important API design contract is that the library does not impose or overwrite a global choice. An explicit context does not promise that global state remains `None` throughout execution.

The executor's default usually follows the multiprocessing default, but options can affect it. `max_tasks_per_child` (3.11+) is incompatible with fork and uses spawn by default if no context is supplied. This is distinct from ordinary pool reuse; maintenance-release bug fixes can affect recycling behavior (e.g. 3.13.15 fixes a documented recycling deadlock). Do not exercise recycling on the 3.13.5 baseline or assume it is safe on all patches. Verify compatibility and use tested maintenance releases. The 3.14 executor changes and forced worker termination APIs are covered in File 04 and later shutdown lessons.

## 8. Controlled laboratory setup and safety contract

Create an empty local practice folder separate from the curriculum and save each complete Python code block from Sections 9–11 under its indicated name. Run as a script from the terminal using the chosen interpreter. Do not run in a long-lived web server, notebook kernel, IDE process with embedded threads, or after importing a numerical/GPU stack. Use only synthetic integers and a private temporary file; no sensitive data, untrusted pickles, production connections or system configuration changes.

```sh
python --version
python -c "import sys, platform, multiprocessing as m; print(sys.executable, platform.platform()); print(m.get_all_start_methods(), m.get_start_method())"
```

On Linux with GNU coreutils, use `timeout --kill-after=3s 45s python start_probe.py spawn` (and corresponding method commands). The test suite has a larger 120-second outer budget. On Windows/macOS, GNU `timeout` is not a portable command: use a supervised disposable terminal/test subprocess with an enforced wall-clock budget, or skip the lab if such supervision cannot be established. The Python child has finite observation and escalation waits, but no general API guarantees immediate termination of an arbitrary blocked operation. The outer watchdog is a lab safeguard, not a production process-tree manager. Never terminate unrelated PIDs. Confirm all your lab-owned resources are closed; if the lab is force-stopped, inspect its isolated environment before rerunning.

Resource envelope: at most one explicit raw child per observation; four observations per method in a fresh program. Pool lab at most two workers, eight outstanding submitted jobs total, finite small integers, no persistent outputs. Helper processes may be created separately. No concurrent runs of multiple labs. On a supported Linux host the fork test checks `/proc/self/task` and Python thread count; if detection is unavailable or reports multiple threads, stop and record pending. Do not try to make an unsafe environment pass by disabling startup instrumentation or changing runtime security settings. Forkserver compatibility depends on the actual server imports; successful execution does not prove its server was thread-free. If you know any server-side import starts threads, do not run that configuration.

### Prediction before execution

| Observation | fork (conditional) | spawn | forkserver (ordinary lab) |
|---|---|---|---|
| Child sees parent's changed global `[10, 20]` | Yes | No | No |
| Child's list append changes parent's private list | No | No | No |
| Import PID equals original application PID | Expected yes | No | No (may be server or child depending on bootstrap) |
| Private temporary file inherited accidentally | Expected yes on Linux | No | No |
| Child computes 7 squared | 49 | 49 | 49 |
| Child reports requested context | Yes | Yes | Yes |

These are expected outcomes for the particular code, not universal guarantees for all globals, handles or preload configurations. The laboratory raises an assertion on a mismatch instead of silently accepting it. Record actual differences and diagnose them. On Windows the file identity probe is not evaluated; report `null` rather than inventing POSIX semantics.

## 9. Guided lab A — inspect context, inheritance and startup

**Level:** beginner → intermediate. **File:** `start_probe.py`. **Problem:** compare fresh process creation using one method at a time. The parent mutates a small list; the child sends a fixed, tiny diagnostic record through a one-way pipe. No arbitrary input or shared mutable object crosses the trust boundary. Each child must terminate with exit code zero, return 49, report the selected method and leave the parent list unchanged. The optional fork case must refuse unsafe conditions rather than proceeding for completeness.

Read the script before running; trace `require_method`, `probe`, `one_child`, `run`, then the main guard. Copy exactly into a file.

```python
import argparse
import json
import multiprocessing as mp
import os
import platform
import statistics
import sys
import tempfile
import threading
import time

STATE = [10]
IMPORT_PID = os.getpid()


class UnsafeForkLab(RuntimeError):
    pass


def require_method(method):
    if method not in mp.get_all_start_methods():
        raise ValueError(f'unavailable start method: {method}')
    if method == 'fork':
        # Deliberately conservative: this lab permits fork only on Linux.
        if sys.platform != 'linux' or threading.active_count() != 1:
            raise UnsafeForkLab('fork lab requires a clean single-thread Linux script')
        if len(os.listdir('/proc/self/task')) != 1:
            raise UnsafeForkLab(f'native threads detected ({len(os.listdir("/proc/self/task"))}); do not fork')
    return mp.get_context(method)


def probe(send, fd, identity, value):
    try:
        inherited = None
        if identity is not None:
            try:
                stat = os.fstat(fd)
                inherited = (stat.st_dev, stat.st_ino) == identity
            except OSError:
                inherited = False
        before = list(STATE)
        STATE.append(99)
        send.send({'pid': os.getpid(), 'ppid': os.getppid(),
                   'import_pid': IMPORT_PID, 'before': before,
                   'after': STATE, 'fd_same_file': inherited,
                   'method': mp.get_start_method(), 'result': value * value})
    finally:
        send.close()


def one_child(ctx, fd, identity, value):
    recv, send = ctx.Pipe(duplex=False)
    child = ctx.Process(target=probe, args=(send, fd, identity, value))
    started = False
    begin = time.perf_counter()
    try:
        child.start()
        started = True
        send.close()
        # Fixed, tiny reply fits the pipe; never join before draining a large reply.
        child.join(8)
        if child.is_alive():
            raise TimeoutError('child did not exit within observation budget')
        elapsed = (time.perf_counter() - begin) * 1000
        if child.exitcode != 0:
            raise RuntimeError(f'child exit code {child.exitcode}')
        if not recv.poll(1):
            raise RuntimeError('child exited without a reply')
        return recv.recv(), elapsed
    finally:
        send.close()
        recv.close()
        if started:
            if child.is_alive():
                child.terminate()
                child.join(2)
                if child.is_alive():
                    child.kill()
                    child.join(2)
            if child.is_alive():
                raise RuntimeError('owned child failed to stop; abort isolated lab')
            child.close()
        else:
            child.close()


def run(method):
    ctx = require_method(method)
    STATE[:] = [10, 20]
    baseline = {p.pid for p in mp.active_children()}
    with tempfile.TemporaryFile() as file:
        fd = file.fileno()
        os.set_inheritable(fd, False)
        stat = os.fstat(fd)
        identity = (stat.st_dev, stat.st_ino) if os.name == 'posix' else None
        observations = [one_child(ctx, fd, identity, 7) for _ in range(4)]
    for data, _ in observations:
        expected = [10, 20] if method == 'fork' else [10]
        if data['before'] != expected or data['after'] != expected + [99]:
            raise AssertionError(data)
        if data['result'] != 49 or data['method'] != method or data['pid'] == os.getpid():
            raise AssertionError(data)
        if identity is not None and data['fd_same_file'] != (method == 'fork'):
            raise AssertionError(data)
    if STATE != [10, 20] or {p.pid for p in mp.active_children()} != baseline:
        raise AssertionError('parent state or direct child ownership changed')
    samples = [round(ms, 3) for _, ms in observations]
    return {'method': method, 'parent_pid': os.getpid(), 'parent_state': STATE,
            'default': mp.get_start_method(), 'available': mp.get_all_start_methods(),
            'version': platform.python_version(), 'child': observations[0][0],
            'samples_ms': samples, 'warm_median_ms': round(statistics.median(samples[1:]), 3)}


if __name__ == '__main__':
    parser = argparse.ArgumentParser()
    parser.add_argument('method', choices=('fork', 'spawn', 'forkserver'))
    args = parser.parse_args()
    try:
        print(json.dumps(run(args.method), sort_keys=True))
    except UnsafeForkLab as exc:
        print(json.dumps({"method": args.method, "status": "skipped", "reason": str(exc)}))
        sys.exit(77)
```

### Code walkthrough and commands

1. `STATE` and `IMPORT_PID` are initialized during module execution. The guarded parent later changes the list. The import PID records where that initialization occurred, not necessarily the worker PID in all preload configurations.
2. `require_method()` checks availability and guards the conditional direct-fork path. Exit 77 means an intentional safety skip, not success. On a non-Linux platform, skip the direct fork exercise even if supported.
3. The parent opens a private temporary file and marks its descriptor non-inheritable. On POSIX it records device and inode, then passes only the descriptor number and identity tuple. No actual file object is deliberately transferred. The child checks `fstat`; a descriptor with the same number referring to a different file is not treated as inheritance. On Windows the identity check is omitted.
4. `ctx.Pipe(duplex=False)` provides the small trusted result channel. The child gets the sending end explicitly; the parent closes its own sending end after `start()`. Context-specific resource transfer is distinct from accidental descriptor inheritance. A tiny bounded response fits ordinary pipe capacity here; for general payloads, joining before draining can hang. Do not adapt this pattern to large or untrusted messages. `poll()` is not a universal complete-message deadline; here the sender has exited and the reply is tiny.
5. `join(8)` returns `None`; the code checks liveness and exit status instead. On a stalled direct child the parent escalates only against its own disposable child, with bounded waits. It closes pipe and process handles. Escalation can discard partial results and is not a graceful shutdown guarantee. The OS-level watchdog remains necessary if startup or receive blocks unexpectedly.
6. The child reports a squared integer and its own state. `run()` checks every observation, then checks the parent state and the direct-child PID inventory. It does not assert exact PIDs, scheduling, import counts or durations. The global default is printed separately from the explicit method; the method-specific child state is the relevant contract.

```sh
python start_probe.py spawn
python start_probe.py forkserver
# Only if listed and the controlled Linux safety checks permit:
python start_probe.py fork
```

Use the watchdog described in §8. On Linux use the guarded fork case without altering the interpreter. On Windows only run spawn; on macOS prefer spawn and skip fork, and use forkserver only if listed and compatible. If a method is not supported, record unavailable and do not force it.

**Expected output shape:** JSON object with method, parent PID, version, global default, supported methods, child diagnostic and four `samples_ms`. PIDs and timings vary. A safety skip emits a short JSON record with status `skipped` and exit 77. Unsupported method or other error must not be treated as a successful experiment.

### Observed reference execution

In a controlled conventional CPython 3.13.5 Linux environment, spawn and forkserver completed successfully. The global default was `fork`; all three names were advertised. The fork experiment was intentionally skipped because the native OS thread count was 10. No direct fork sample or proof of direct-fork inheritance is claimed for this environment. The spawn child reported the application as its OS parent; the forkserver child reported a different OS parent (the intermediary). The file check was false for both. Parent state `[10, 20]` remained unchanged, child state was `[10, 99]` and result 49.

| Method | First start-to-exit (ms) | Subsequent three samples (ms) | Subsequent median (ms) |
|---|---:|---|---:|
| spawn | 747.099 | 866.024, 791.619, 786.877 | 791.619 |
| forkserver | 577.589 | 12.322, 11.518, 11.437 | 11.518 |
| fork | Not run | Not run | Not measured |

These are observations, not performance expectations. The first sample is the first child in a fresh application process, so includes initial helper startup if triggered by `start()`. It is not a cold-machine or cold-filesystem benchmark. Later samples start distinct children in the same application; they are not reused pool workers. Timed region: after creation of the pipe and `Process` object, immediately before `start()`, until the parent observes termination via `join()`. The region includes bootstrap, tiny result send and child exit, but excludes pre-start object construction, post-join receive/validation and handle closure. Each method has only one first observation and three subsequent observations; run order and host instrumentation differ from a bare deployment. No claim of isolated interpreter startup, real server thread counts, actual RAM or production speedup follows.

### Reasoning exercise: amortization

A simplified model for `n` separately started jobs of equal computation cost `C` is:

`T_spawn ≈ n(S + C + I)`

`T_forkserver ≈ F + n(R + C + I)`

where `S` is fresh-interpreter launch/exit overhead, `F` is one-time server/helper setup, `R` is subsequent server-based worker launch/exit overhead, and `I` is per-job transfer/coordination overhead. This serial-launch model ignores overlap, shared-cache effects, initialization differences and resource contention. It is not a model of a running executor's per-job dispatch costs.

Illustrative numbers: if S=50 ms, F=80 ms, R=10 ms, C=20 ms and I=5 ms, then five jobs cost about 375 ms with spawn and 255 ms with forkserver. Break-even occurs when `n(S−R)>F`, i.e. `n>2` under these invented assumptions. Do not infer these parameters from the table without further experiments. Real pool reuse amortizes worker initialization over many jobs and can make the comparison entirely different. Throughput is completed jobs / elapsed seconds; speedup is baseline duration / candidate duration. A 791.619/11.518 ≈ 68.73 ratio in the reference subsequent-start medians describes only those measurements; it is not a CPU speedup or a transferable service throughput result.

**Guided modification:** replace 7 with 9, predict 81, update the oracle before running; do not weaken the method, memory or cleanup checks. Then add one additional field to the child's report (e.g., `platform.python_version()`) and test its expected value. Keep message small. Record before/after outputs. If you want a larger experiment, do not increase limits in the reference code blindly; design a new bounded plan with a supervised environment and a justified memory/CPU budget.

## 10. Guided lab B — context injection and explicit worker initialization

**Level:** intermediate. **File:** `context_pool.py`. **Problem:** build a reusable mini-library that accepts a caller's context and applies a multiplier to a finite integer list. The application decides on spawn or forkserver; the library never changes the global start method. It deliberately rejects fork because it cannot know the host's imported libraries or thread state. The worker receives a small scalar through initializer arguments, not by relying on inherited parent globals.

Functional contract: input list/tuple of at most eight exact integers in [-1000,1000], factor exact integer in [-10,10], worker count 1 or 2, context spawn or forkserver. Return rows `(value × factor, worker PID, start method)` in input order. Empty input yields an empty list without creating a pool after validation. Invalid inputs raise `ValueError` before submission. Diagnostic PIDs are not part of the business result. Each submitted future must be observed or a failure surfaced to the caller; the context manager owns executor shutdown. This example aborts on an exception rather than claiming partial success. The futures list is finite; it does not teach a streaming queue or claim unbounded workloads are safe.

```python
import argparse
from concurrent.futures import ProcessPoolExecutor
import multiprocessing as mp
import os

FACTOR = None


def initialize(factor):
    global FACTOR
    FACTOR = factor


def transform(value):
    if FACTOR is None:
        raise RuntimeError('worker was not initialized')
    return (value * FACTOR, os.getpid(), mp.get_start_method())


def batch(values, *, context, factor=3, workers=2):
    # This educational API accepts a finite list/tuple, never an unbounded iterator.
    if not isinstance(values, (list, tuple)) or len(values) > 8:
        raise ValueError('expected at most eight values in a list or tuple')
    if any(type(v) is not int or abs(v) > 1000 for v in values):
        raise ValueError('values must be small integers')
    if type(factor) is not int or abs(factor) > 10:
        raise ValueError('factor must be a small integer')
    if type(workers) is not int or workers not in (1, 2):
        raise ValueError('workers must be 1 or 2')
    # This library deliberately does not support direct fork.
    if context.get_start_method() not in ('spawn', 'forkserver'):
        raise ValueError('use spawn or forkserver for this library')
    if not values:
        return []
    with ProcessPoolExecutor(max_workers=workers, mp_context=context,
                             initializer=initialize, initargs=(factor,)) as pool:
        futures = [pool.submit(transform, v) for v in values]
        return [future.result(timeout=8) for future in futures]


if __name__ == '__main__':
    parser = argparse.ArgumentParser()
    parser.add_argument('method', choices=('spawn', 'forkserver'))
    args = parser.parse_args()
    ctx = mp.get_context(args.method)
    result = batch([1, 2, 3, 4], context=ctx)
    if [r[0] for r in result] != [3, 6, 9, 12]:
        raise AssertionError(result)
    print(result)
```

### Execution and trace

```sh
python context_pool.py spawn
python context_pool.py forkserver
```

Run only supported methods under the laboratory watchdog. Expected business results `[3, 6, 9, 12]`; exact PIDs and distribution across workers are nondeterministic. With two workers, it is valid for a tiny batch to be executed by just one worker. A second worker can start but receive no jobs. The PID count in the returned rows is not a complete count of created processes. The implementation rejects a direct-fork context without launching a child.

`initialize()` runs at each worker's startup and sets a process-local `FACTOR`. A fresh worker cannot accidentally rely on a parent's assignment to `FACTOR`. The parent calls `submit()` at most eight times, then obtains results in the order of submission. `Future.result(timeout=8)` bounds a particular caller wait, not total batch duration or worker runtime. Context-manager shutdown waits for work and is not made hard-bounded by per-future timeouts; the lab's finite work and outer watchdog are important. Do not use the example for blocking external calls without an explicit lifecycle/deadline contract.

A reusable package should accept context (or document supported contexts) because setting the global choice at import time interferes with the embedding application and other libraries. Consider a web server using one context and a preprocessing component requesting another. If both libraries globally force choices, whichever import runs first can change behavior and break resources already created. Context injection localizes the policy and makes it testable. A CLI application can choose its context at the entry point; an application that truly owns the whole process may call `set_start_method()` once there, but most code can pass a context without a global mutation.

The executor accepts a compatible context rather than a plain method string. If you later add an event or queue, create it with the same `ctx`; pass it using a supported initialization/transfer path rather than assuming every synchronization object can be submitted as an ordinary task argument. Module 19's queue lesson will cover these distinctions in depth.

**Guided modification:** add a factor of -2 and inputs [-3, 0, 4]. Predict [6, 0, -8]. Verify both supported contexts return the same business results. Then deliberately pass an invalid factor (11) or unsupported method name; check the error is raised before creating workers. Do not replace an explicit error with a silent fallback.

## 11. Guided lab C — verification and reproducibility

**Level:** intermediate → advanced. **File:** `test_start_methods.py`. Keep this test in the same practice folder as the two scripts. It checks raw probes in separate subprocesses, context injection, finite input validation and global selection semantics. Each test should check a behavior/invariant, not exact timing or PID ordering. Fork can be explicitly skipped and is not counted as passed. The subprocess test of global selection uses a short independent interpreter; it sets spawn once, checks it, then attempts a second non-forced selection to demonstrate the error without changing the test runner's global context.

```python
import json
import multiprocessing as mp
from pathlib import Path
import subprocess
import sys
import unittest

from context_pool import batch

HERE = Path(__file__).resolve().parent


class StartMethodsTests(unittest.TestCase):
    def check_raw_probe(self, method):
        if method not in mp.get_all_start_methods():
            self.skipTest(f'{method} unavailable')
        if method == 'fork' and sys.platform != 'linux':
            self.skipTest('direct fork lab limited to Linux')
        result = subprocess.run([sys.executable, str(HERE / 'start_probe.py'), method],
                                capture_output=True, text=True, timeout=45)
        if result.returncode == 77 and method == 'fork':
            self.skipTest(json.loads(result.stdout)['reason'])
        result.check_returncode()
        record = json.loads(result.stdout)
        child = record['child']
        self.assertEqual(child['result'], 49)
        self.assertEqual(child['method'], method)
        self.assertEqual(record['parent_state'], [10, 20])
        self.assertEqual(child['before'], [10, 20] if method == 'fork' else [10])
        if method == 'fork':
            self.assertEqual(child['import_pid'], record['parent_pid'])
        else:
            self.assertNotEqual(child['import_pid'], record['parent_pid'])
        self.assertEqual(len(record['samples_ms']), 4)

    def test_raw_fork(self):
        self.check_raw_probe('fork')

    def test_raw_spawn(self):
        self.check_raw_probe('spawn')

    def test_raw_forkserver(self):
        self.check_raw_probe('forkserver')

    def test_context_pool(self):
        original = mp.get_start_method()
        baseline = {p.pid for p in mp.active_children()}
        for method in ('spawn', 'forkserver'):
            if method not in mp.get_all_start_methods():
                continue
            for workers in (1, 2):
                with self.subTest(method=method, workers=workers):
                    rows = batch([-1, 0, 3], context=mp.get_context(method), workers=workers)
                    self.assertEqual([r[0] for r in rows], [-3, 0, 9])
                    self.assertEqual({r[2] for r in rows}, {method})
                    self.assertLessEqual(len({r[1] for r in rows}), workers)
        self.assertEqual(mp.get_start_method(), original)
        self.assertEqual({p.pid for p in mp.active_children()}, baseline)

    def test_empty(self):
        self.assertEqual(batch([], context=mp.get_context('spawn')), [])

    def test_validation(self):
        ctx = mp.get_context('spawn')
        for values, kw in [(range(3), {}), ([0]*9, {}), ([True], {}), ([1001], {}),
                           ([1], {'workers': 0}), ([1], {'workers': True}),
                           ([1], {'factor': 11})]:
            with self.subTest(values=values, kw=kw):
                with self.assertRaises(ValueError):
                    batch(values, context=ctx, **kw)

    def test_unknown_method(self):
        with self.assertRaises(ValueError):
            mp.get_context('not-a-method')

    def test_global_selection_in_disposable_interpreter(self):
        code = ('import multiprocessing as m; '
                'm.set_start_method("spawn"); '
                'assert m.get_start_method() == "spawn"; '
                'm.set_start_method("spawn")')
        result = subprocess.run([sys.executable, '-c', code], capture_output=True,
                                text=True, timeout=5)
        self.assertNotEqual(result.returncode, 0)
        self.assertIn('RuntimeError', result.stderr)
        self.assertIn('context has already been set', result.stderr)

    @unittest.skipUnless('fork' in mp.get_all_start_methods(), 'fork unavailable')
    def test_library_rejects_fork(self):
        with self.assertRaises(ValueError):
            batch([1], context=mp.get_context('fork'))


if __name__ == '__main__':
    unittest.main(verbosity=2)
```

### Run and interpret

```sh
python -m py_compile start_probe.py context_pool.py test_start_methods.py
python test_start_methods.py
```

Under GNU timeout, use `timeout --kill-after=3s 120s python test_start_methods.py`. Keep the entire suite supervised; a timeout on a subprocess does not automatically guarantee termination of every descendant. The test runner does not fork itself: the direct-fork probe is isolated in a new executable and independently checks safety before starting any child. Do not run from an interactive session. `unittest` reports successful methods, skips and failures separately. In the observed environment nine methods were collected, eight completed successfully, one direct-fork method was skipped, zero failed or errored. Four pool configurations (spawn/forkserver × one/two workers) and seven invalid-input subcases passed. These results support the tested contracts, not all process-start failure paths or leak absence. If your system lacks forkserver, record that raw test as skipped and the missing pool configurations as untested; do not treat them as failures of the concept. A library rejection test can pass without actually running fork.

### Test strategy: correctness before performance

| Test | Expected evidence | Not established |
|---|---|---|
| Fresh spawn and forkserver probes | correct method, result, global/descriptor behavior, direct child exit | all external-library startup safety |
| Conditional direct fork | either all invariants or explicit refusal | all native threads detected in all OSs; fork safety certification |
| Context-pool configurations | business result equivalence, method and worker bound from observed result PIDs | exact number of processes created, no OS-level leaks |
| Empty batch | no output rows; source does not construct a pool | general streaming memory bound |
| Invalid inputs | explicit error before worker creation | arbitrary adversarial workloads |
| Global selection in independent interpreter | repeated call raises RuntimeError | forced reset or every unusual embedding case |
| Direct-child inventory | before/after PID set equal at relevant checks | helper-process lifetime, descriptor or shared-memory audit |

If tests fail, keep the failure log. Make a minimal justified change, rerun the same assertions, then add a regression test. Never delete an inconvenient test, lower a resource limit until the intended path is no longer reached, or replace a failure with a fabricated result. Use actual evidence, not assumed success.

## 12. Systematic troubleshooting and recovery

Start with the smallest reproducible script. Record exact interpreter executable, version/build, OS, method and whether invocation is a script, import, package entry point or interactive kernel. Capture exception type and traceback, worker/parent PID where safe, and the first missing lifecycle event (process start, import, initialization, job entry, result return, exit). Avoid logging secrets or sensitive arguments.

| Symptom | Likely hypothesis | Safe investigation / correction |
|---|---|---|
| `ValueError` for start method | Unsupported platform/name or library policy | inspect `get_all_start_methods()` and context contract; select a documented supported method intentionally |
| `RuntimeError: context has already been set` | Global context selected earlier | trace initial caller, use explicit context injection; do not force reset |
| Bootstrap RuntimeError during spawn | Unsafe top-level process creation | move process creation into guarded main, make imports side-effect controlled |
| Worker cannot locate a callable / pickle failure | Nested function, lambda, interactive target, missing module | move worker to importable module scope and use small serializable arguments |
| Parent global visible only under fork | Accidental dependence on inherited state | explicit configuration or initializer; test spawn |
| Pipe descriptor or synchronization error | Context mismatch, invalid lifetime or invalid transfer | construct primitives from same context; check transfer and close ownership |
| `DeprecationWarning` or fork refusal | Active Python or native threads | stop direct fork; inspect runtime and select compatible spawn/forkserver |
| Forkserver startup `OSError` | socket/temp path, permissions, unsupported transfer, resource limit | inspect environment; use supported writable temporary area per policy or explicit spawn; never weaken sandbox permissions |
| Initializer error / BrokenProcessPool | Worker bootstrap failed or child exited unexpectedly | observe failure, close broken pool, diagnose and create a new pool only if safe; do not blindly retry side effects |
| Startup much slower than expected | imports, native initialization, page tables, quotas, instrumentation | separate first and subsequent startup, then pool reuse; measure rather than assume |
| Memory increases with worker count | separate loads, dirty COW pages, retained results, native allocations | measure process and container metrics; cap workers, inspect ownership; Module 21 for full profiling |
| Join hangs | child waiting on IPC, lock or external I/O | inspect lifecycle, use bounded reproduction; avoid join-before-drain for large IPC; isolate/stop owned lab only |

Recovery policy: stop submitting when a worker cannot initialize, capture diagnostics, resolve the underlying incompatibility, and start a fresh context/pool when justified. A timeout is not proof that a process stopped, and killing a process using a queue/lock may damage IPC or leave shared state inconsistent. Do not automatically re-run partially completed external side effects; idempotency and retry contracts belong to Module 18. Application shutdown design and deliberate leak tests follow in File 15.

A diagnosis should distinguish Python guarantees (e.g., module-scope execution and function definitions), multiprocessing API contracts, CPython implementation details (bootstrap/import names, GIL), and OS behavior (fork, descriptors, scheduling). An observation made on one interpreter is not a guarantee on all platforms.

## 13. Engineering selection and real-world applications

| Decision axis | fork | spawn | forkserver |
|---|---|---|---|
| Initialization provenance | application parent's snapshot | new interpreter + transferred setup | server snapshot + transferred setup |
| Parent global mutations | initially visible for private state | not automatically visible | not automatically visible |
| Startup costs | snapshot/page tables + bootstrap | interpreter/import/bootstrap | initial server + subsequent fork/bootstrap |
| Multithreaded parent | direct fork risk; avoid | avoids direct parent fork | avoids direct parent fork; server imports must be safe |
| Parent descriptor inheritance | broad OS inheritance, runtime adjustments | selected resources | selected resources, server state |
| Portability | POSIX only; macOS discouraged | broad desktop/server | supporting POSIX only |
| Serialization | raw target can inherit code, but pool tasks still serialize | target/args transfer | target/args transfer |
| Memory | possible COW savings, may erode | per-worker loads common | possible sharing of safe preloaded pages |

A raw fork `Process` can use an inherited local callable in cases where spawn cannot; this does not make that callable suitable for a process pool. Pools still transfer submitted jobs and results, including with fork. Prefer top-level functions in all methods for portable code. Do not choose fork to bypass serialization contracts.

### Decision procedure

1. Ask whether a process pool is necessary at all. If jobs are small, sequential may be simpler; if mostly waiting, consider bounded threads/async; if a native library already parallelizes, avoid oversubscription. Reuse File 02's workload classification.
2. Define correctness and ownership: import-safe modules, explicit input/result contract, worker-local resources, no accidental dependencies on global mutations, no unnecessary inherited privileges.
3. Identify platform/build/version, background threads and dependency requirements. Check external libraries' own multiprocessing guidance. Choose spawn for a portable baseline if suitable; compare forkserver on supported POSIX if it fits. Treat fork as an exceptional, reviewed choice, not a default recommendation.
4. Establish explicit limits for worker processes, input bytes, output retention, helper processes and CPU demand. A worker can create its own native threads; 4 workers × 8 native threads = up to 32 native execution threads plus coordinator/helper activity, not a guarantee of 32 simultaneously runnable cores. On a 4-CPU quota this may oversubscribe resources.
5. Measure startup latency, steady-state batch/request latency, throughput and peak memory using equivalent correctness contracts. Separate cold-first, warmed worker and full lifecycle measurements. Document samples, environment and uncertainty. Choose the simplest option meeting the operational budget.
6. Build a compatibility test matrix and rollback path. For an external SDK or runtime, verify actual documented start-method support and version. A passing synthetic integer lab does not certify a library, GPU runtime or deployment.

### Scenario A — Cross-platform ML feature-generation CLI

You have pure-Python CPU-heavy transformations and need Windows developer support and Linux deployment. Use importable worker functions, explicit spawn context, a finite input contract and per-worker initialization. Reuse workers across batches and measure steady-state cost. If Linux forkserver improves startup after verification, make it an explicit configuration option rather than silently changing semantics. Compare output hashes or domain-valid values across supported platforms. No model or data asset is required for the teaching lab.

### Scenario B — Service with background threads and native numerical libraries

A service's logging, HTTP or numerical library may have background threads even if application code never calls `Thread`. Direct fork is not a safe general strategy. Start a dedicated worker service or use compatible spawn/forkserver configuration; initialize library objects in each worker according to library documentation. Account for native thread pools and CPU quota. If using a GPU, check the runtime's specific multiprocessing initialization requirements before touching it in the parent; do not infer GPU compatibility from this lesson. Test memory and latency under representative load in a later performance module.

### Scenario C — Large read-mostly vocabulary on Linux

A COW strategy may appear attractive because workers mostly read a large dataset. But native library initialization and Python reference updates can modify pages; inherited resource safety may outweigh theoretical memory savings. Compare explicit worker loads, memory-mapped immutable data and safe server preloading as candidates under a measured budget. Memory mapping and serialization ownership are previous/future module topics; this lesson does not implement a shared-memory cache. If memory constraints cannot be satisfied without unsafe process creation, change the architecture rather than forcing fork.

### Scenario D — Data-engineering and AI orchestration worker pool

A local CPU preprocessing component can use a process pool while network retrieval and model-serving requests remain bounded I/O tasks. Explicitly inject context into the CPU component and separate it from connection owners. The local process start method does not replace distributed worker placement, retries, durable queue semantics or security isolation. These belong to the distributed/data/AI infrastructure disciplines.

### Short architecture decision record (ADR) exercise

Decision title: Start-method policy for a portable preprocessing library. Record platform and dependency assumptions, options and reasons to reject or accept them, initialization and resource ownership contract, expected failure behavior, evidence from the two labs, missing memory/cross-platform evidence, and rollback conditions. A justified decision may be to keep sequential execution or spawn instead of chasing theoretical launch savings. Clearly distinguish facts measured on your host from documentation-level expectations and future test plans.

## 14. Independent exercises (no AI during implementation)

Common environment/constraints: standard library, CPython 3.13 baseline, fresh terminal, same supervision as §8; at most two pool workers, eight small jobs and fixed-size records. Do not add external network access, unsafe fork attempts, untrusted pickles or arbitrary process termination. Each exercise requires a prediction, source code, test results, environment/method record, observed behavior, and one reasoned trade-off. If a platform or method is unavailable, mark it and explain what evidence would close the gap.

### Exercise 1 — Make configuration explicit (easy)

**Problem:** a data transformer uses a module default `OFFSET=0`, but the application wants offset 5. Design a function that returns `input + offset` without relying on parent-side global mutation. Use an initializer or explicit immutable argument. Input [-1, 0, 2] should produce [4, 5, 7]. Test spawn and forkserver if supported, negative/zero offsets, empty list and invalid type (including bool if contract excludes it). Keep identical output order. No new resource types. **Hints:** first write sequential reference; then decide configuration lifetime; test from a saved script. **Acceptance:** all expected output values match, method is recorded, no globals relied upon, bounds checked, child lifecycle closed. Explain why parent changing a global after a pool starts will not update workers automatically.

### Exercise 2 — Reusable library and context ownership (intermediate)

**Problem:** create `compute_batch(values, *, context, workers)` that performs a deterministic local CPU computation with a caller-selected context. Limit values and job count explicitly. The CLI validates a method against actual support, selects a context, and injects it. Reject unsafe/unsupported configurations. Preserve an established global default and document the limitation concerning previously unset defaults. **Hints:** use top-level pure function; use `ProcessPoolExecutor` as a context manager; compare a sequential oracle; avoid passing incompatible primitives. **Acceptance:** supported context tests produce equivalent results, one/two worker limits documented, invalid input errors precede launches, no pool created on import, normal/ordinary job failure path observed, no AI-generated solution relied upon.

### Exercise 3 — Startup evidence report (intermediate)

**Problem:** on an authorized local host repeat each permitted probe in two or three fresh terminal processes, alternating the order of methods across runs. Keep code and inputs identical. Record first-start vs subsequent-start samples separately, median and range, method support, interpreter, CPU count/quota and supervision. A direct-fork refusal is an outcome, not a failed assignment. **Hints:** first define time boundaries; preserve raw samples; compare output equality; never infer physical memory from elapsed time. **Acceptance:** raw logs, sample counts, calculations with units, limitations, no universal speed claim, evidence-backed recommendation and one alternative. If measurements vary substantially, mark comparison inconclusive. Do not enable profilers inside the timed region. An optional future memory experiment may be designed but not claimed executed.

### Exercise 4 — Diagnose a startup regression (advanced reasoning)

**Scenario:** a Linux Python 3.13 application worked with a parent-only global and unguarded process creation; after migration to 3.14 the default changes and workers fail. Build a minimal **safe** reproduction of the configuration difference using the spawn probe, then design a corrected guarded program with explicit configuration. Do not execute a recursively spawning script or multithreaded fork. Describe how a compatible explicit context makes startup policy visible, how you would test on actual 3.14/Windows/macOS, and what you would do when a forkserver temporary directory is unavailable. **Acceptance:** failure mechanism identified, corrected version has equivalent output, version matrix distinguishes observed vs pending, recovery path does not weaken permissions or assume retries are safe. Explain whether switching back to fork would be justified (not without a separately verified safety contract).

## 15. Knowledge assessment and mastery gate

Answer before consulting the check key. Draw your own diagrams; use a fresh example, not just terminology.

1. Distinguish process creation from task submission and explain why more processes do not guarantee more parallel CPU work.
2. Draw the three start-method process trees and label which process supplies initial private memory.
3. Predict child and parent lists if the parent changes `[10]` to `[10,20]` and the child appends 99 under each method.
4. Explain COW, why sum-of-RSS can overcount, and why Python code described as read-only can dirty pages.
5. Why does a non-inheritable file descriptor still need attention under direct fork?
6. Explain the missing-thread/held-lock scenario. Why is `threading.active_count()==1` not proof that there are no native threads?
7. State the expected defaults for ordinary Linux, macOS and Windows on 3.13 and 3.14; describe the 3.14.9 exception.
8. What is the difference between listing a method, selecting a global default, obtaining a context, and actually starting a worker?
9. Why does an importable module-level worker matter even if raw fork can inherit a local function?
10. Why do you protect process creation with the main guard, and which code should remain importable outside it?
11. Explain why a library should not call `set_start_method(..., force=True)` and why its locks/queues must use compatible contexts.
12. What does a future result timeout mean? Can context-manager shutdown still wait? Which resources are the application's responsibility?
13. Calculate the idealized break-even n if F=120 ms, S=60 ms, R=20 ms and other costs equal. Why does this not predict a reused pool's throughput?
14. A service with background native threads loads a model and wants low startup latency. Explain your safe selection and missing evidence; do not choose a method solely by benchmark ratio.
15. What does exit 77 in the probe mean? Can a passing spawn test or direct-child inventory establish all-platform safety or absence of resource leaks?

<details>
<summary>Check key (open after independent answers)</summary>

1. Start establishes workers; submit dispatches work; CPU quotas, scheduling and available cores constrain parallelism.
2. Fork: parent snapshot. Spawn: fresh interpreter. Forkserver: intermediary snapshot and explicit bootstrap.
3. Fork starts `[10,20]`, finishes `[10,20,99]`; spawn and ordinary forkserver start `[10]`, finish `[10,99]`; parent remains `[10,20]` in this example.
4. Private pages initially share backing where possible; writes can copy; shared RSS counted repeatedly, and refcounts/allocations can dirty pages. PSS or other explicit metrics may help; measure.
5. Close-on-exec is not close-on-fork; descriptors can refer to the same open file description and share offset. Transfer only needed handles.
6. The owner thread can disappear while locked state remains; native libraries can create threads unseen by Python's enumeration. Missing warning is not proof of safety.
7. Windows/macOS spawn both; typical Linux fork in 3.13, forkserver in 3.14 on supporting platforms; 3.14.9+ fallback to spawn if no writable temp directory for default server; inspect actual runtime.
8. Listing is capability metadata, global default is application policy/state, context is explicit scoped selection, launch still depends on environment/resources/safety.
9. Spawn/forkserver reconstruct callable; pool jobs still serialize even with fork; choose top-level worker for portability.
10. Import should define callable/config defaults but not recursively launch jobs. Put side effects and startup in guarded entry point.
11. Force can disrupt existing application context/resources; use caller-supplied context and compatible primitives; explicit context can still cause unset default initialization internally.
12. Caller stopped waiting, not necessarily worker; context manager can wait. Parent must manage ownership, failure, cancellation limitations, IPC and cleanup.
13. n(60−20)>120 ⇒ n>3 (strict improvement at n=4); pool reuse changes cost model; real timings include other overhead.
14. Avoid direct fork; choose compatible spawn baseline or reviewed forkserver, initialize worker resources locally, measure startup, steady-state, memory and dependency compatibility under representative workload.
15. Safety skip, not pass; only supported tested environment and direct-child ownership observed. Record other configurations and leak checks pending.

</details>

### Completion evidence (learner-owned)

Proposed readiness threshold for this lesson: at least 13/15 correct, with all safety-critical questions (5, 6, 7, 10, 11, 12, 14, 15) correct; this is an instructional gate, not a curriculum-wide approved standard. Correct any misunderstanding and repeat the relevant lab before moving forward. A skipped direct-fork test can be acceptable learning evidence if you correctly explain the blocker, expected semantics and safe verification plan; it is not evidence that direct fork was executed. Complete at least Exercises 1 and 2 independently, one measurement report and Exercise 4's design defense. A mentor can review the evidence later; do not claim approval without review.

| Evidence field | Your entry |
|---|---|
| Exact executable / Python version / build / actual GIL status | |
| OS / architecture / visible CPU / quota / memory budget | |
| Supported methods / selected default / explicit context | |
| Commands / resource bounds / watchdog / dataset | |
| Predicted states, PIDs relationships and descriptor behavior | |
| Actual outputs, raw durations, pass/fail/skip counts | |
| Result equivalence and cleanup evidence / unverified resources | |
| Failure observed / root-cause hypothesis / correction / rerun | |
| ADR and alternative architecture / compatibility risks | |
| Independent modification without AI / test and defense | |

AI-assisted coding verification: write the prediction and your own test oracle first. If you use AI to review, require it to identify precisely which code initializes globals, transfers handles and controls context. Review every suggested command before running; reject forced global resets, unsafe fork probes, disabled safeguards, unbounded worker creation or test deletion. Verify actual subprocess output against claims. Then close the assistant, implement an additional small change (e.g. different factor with input validation), write a test, rerun and explain each changed line from memory. Retain failed logs and evidence of your own reasoning; never mark untested compatibility as passed.

## 16. Summary and next lesson

A start method determines how a worker's runtime is established and which state it begins with. Fork snapshots the caller and may use COW but can inherit unsafe thread/resource state. Spawn constructs a fresh interpreter and requires import-safe, explicit transfer. Forkserver delegates creation to a server and can amortize startup, but server safety and platform support matter. Explicit contexts make initialization policy visible. Treat method availability, default, actual compatibility, safety and measured performance as separate facts. Prefer correctness, explicit resource ownership, reproducible experiments and portability over accidental inheritance or a single timing result.

Next scheduled file: [`05-race-conditions-locks-deadlocks-and-thread-safety.md`](../SC03-Synchronization-Queues-and-Backpressure/05-race-conditions-locks-deadlocks-and-thread-safety.md). It explains what happens when execution units genuinely share state and how to preserve invariants with synchronization. Do not move on merely because all available scripts ran. Revisit the readiness gate and document the missing evidence first.
