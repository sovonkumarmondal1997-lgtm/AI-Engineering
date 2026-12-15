# `sys.monitoring` and Tracing Hooks

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C07-Advanced Python Language and Runtime Engineering/`  
**Module:** `27-CPython-Internals-and-Runtime-Behaviour/`  
**Subcategory:** `SC04-Runtime-Debugging-Monitoring-and-Tracing/`  
**Lesson:** 27.10 · Category position 37/44 · Module position 10/17  
**Baseline:** CPython 3.13 (examples verified on 3.13.5); version-specific notes for 3.12 and 3.14.  
**Depth:** Specialist runtime engineering.  
**Study plan:** Approximately 4–6 hours plus independent practice; standard library only.

## 1. Purpose, prerequisites and learning outcomes

Suppose an inference service validates every input before invoking a model. A regression test detects an unexpected number of validation calls. You could add print statements everywhere, stop the service in a debugger, or instrument execution to count only relevant events. Each option observes a different part of the system and changes its behavior to a different degree. This lesson teaches the third option: using interpreter event hooks deliberately, measuring their costs, and removing them when the investigation ends.

An instrumented program is not the same experiment as an uninstrumented program. Event callbacks execute additional code, may allocate memory, change scheduling, interfere with interpreter optimization or raise exceptions. A correct instrumentation design therefore needs a contract for scope, event meanings, lifecycle, data collection and verification. Do not use an execution hook as a security sandbox or a guarantee of application correctness.

### Entry diagnostic

| Prerequisite | Demonstrate independently | Remediation owner |
|---|---|---|
| Functions, scope, callbacks, exceptions | Pass a function as an argument; explain `try/finally` when it raises | Modules 04, 06 |
| Regression testing | Write a negative test that fails when a validation condition is inverted | Modules 09, 20 |
| Frames and bytecode | Explain code object identity, `f_code`, `f_lineno`, `f_lasti` and `dis` offsets | 27.01–03 |
| Interpreter optimization | Explain warm-up, inline caches and why instrumentation can affect timing | 27.07 |
| Runtime introspection | Record version, implementation and a capability probe, without dumping environment variables | 27.08 |
| Concurrency | Explain thread, task, interpreter and process boundaries | Module 19, 27.06 |
| Profiling and benchmarking | Explain median duration versus cumulative function time and tracing overhead | Module 21 |
| Debugging and privacy | Distinguish failure traceback from live execution; identify sensitive frame data | 27.09, Module 17 |

If any check fails, remediate it before using hooks. Previous lesson generation is not evidence that you completed it. Here we build on debugging, not on creating a complete debugger, distributed telemetry service, compiler or production coverage engine.

### Outcomes

By the end, you can:

1. Choose between tracing, monitoring, profiling, debugging and coverage based on the question being investigated.
2. Implement a filtered thread-specific trace function with correct global/local callback behavior; interpret call, line, return, exception and opcode events.
3. Use profiling hooks and explain their C-call events and timing limitations.
4. Explain PEP 669's design and the interpreter-wide versus per-thread distinction.
5. Reserve an owned tool ID, register correctly shaped callbacks, activate global/local events and explicitly remove them.
6. Distinguish Python starts, resumptions, yields, returns, exceptions, branch edges and instruction events; avoid false invocation counts.
7. Demonstrate event cleanup on success and failure, reject conflicting tools, and avoid retaining sensitive runtime objects.
8. Measure instrumentation overhead using equivalent workloads and defend a narrowly scoped engineering decision with reproducible evidence.

Study order: predict → execute → inspect → compare → modify → test → defend independently. The guided lab is a local synthetic investigation, not a production observability product.

## 2. Mental model: instrumentation and observation

| Term | Meaning | Example |
|---|---|---|
| Instrumentation | Additional observation logic inserted or activated in a running program | Count calls to `validate` |
| Event | Runtime occurrence selected for observation | A Python frame starts execution |
| Hook | Mechanism for registering code that the runtime invokes | `sys.settrace` |
| Callback | Your function called by that mechanism | Increment an integer counter |
| Tracing | Recording execution events, often with source locations or order | Line sequence through an invalid-input branch |
| Monitoring | In this lesson, event selection and notification through `sys.monitoring` | Count `PY_START` for one code object |
| Profiling | Measuring frequency or resource/time attribution | Function call counts and cumulative time |
| Debugging | Investigating or controlling execution to explain a defect | Stop at a breakpoint or inspect a traceback |
| Coverage | Comparing observed execution locations/edges with a defined set of eligible locations/edges | Which branches have not been exercised? |
| Observer effect | Change to the observed program caused by the observation | More CPU time or different thread interleaving |

These categories overlap but are not interchangeable. A debugger can implement its stepping using tracing; a profiler can use monitoring callbacks; a coverage tool can collect line events. Monitoring here is not the same as health checks, logs, metrics or distributed traces across services. Those need additional context and infrastructure. A count of Python calls is not an HTTP request count, a GPU utilization measurement or an explanation of remote latency.

```text
source -> compiled code -> interpreter execution -> application result
                              |
                     selected runtime event
                              |
                       dispatch / callback
                              |
                   bounded counters or locations
                              |
                         report after cleanup
```

The observation path executes inside the observed runtime. It can consume CPU, allocate objects and block application progress. Callback return values have protocol-specific meanings: a tracing callback may select another callback; a monitoring callback may return a disable sentinel; a profiling callback's return value is ignored. Do not mix the protocols.

| Question | Smallest useful first approach | What it cannot establish |
|---|---|---|
| Why did an exception occur? | Reproducer and traceback, then post-mortem | All prior execution events |
| How many times is one function entered? | Local `PY_START` for ordinary functions, or filtered call hook | Number of successful returns or distinct requests |
| Which source paths ran? | Line/branch observation with defined coverage denominator | All input combinations or correctness |
| Which function consumes most cumulative time? | A profiler plus separate benchmarks | Uninstrumented latency distribution |
| Is a worker waiting? | Bounded stack/task inspection and resource evidence | Historical causal order |
| Is an AI pipeline slow because of native kernels? | Framework/device profiler with appropriate synchronization | Python hooks alone cannot see native/GPU internals |

## 3. Laboratory environment and safety

Use a fresh local interpreter, preferably a disposable virtual environment or terminal process. All snippets are trusted, fixed source and synthetic data. Save each demonstration as a separate `.py` file; run it independently with a bounded external timeout (for example, a test runner configured to terminate a child after 20 seconds). Run normally with assertions enabled. Do not run inside an IDE debugger, notebook with unknown hooks, coverage runner or shared production worker. No network or dependency installation is needed.

```sh
python -VV
python -I -B demo.py
python -I -S -B demo.py
```

`-I` isolates some startup inputs but does not disable site initialization by itself; `-S` disables normal site initialization. Use explicit interpreter paths when comparing versions. Both modes are not OS security sandboxes. They reduce hidden startup state; they do not make arbitrary code safe. The examples are single-owner, single-investigation designs. The thread demonstration creates only two local workers and joins them before restoring configuration. Do not port the lab unchanged to a free-threaded build or a shared instrumentation service.

Privacy rules:

- Filter by the identity of a known code object, not by function name alone (different functions can have the same name).
- Do not store frames, exception objects, arguments, return objects, paths, raw tracebacks, environment values or arbitrary `repr` output in diagnostics. Some of these can retain entire object graphs or execute user-defined methods.
- Store only synthetic fixed labels, counters, bounded source locations and explicit status. A source line number may still reveal sensitive architecture in a real service; review reports before sharing.
- Do not replace another tool's hook or claim a tool ID already owned. A fresh process and exclusive control of the chosen ID are preconditions, especially on 3.13 where a carelessly released ID may retain previous state.
- Stop events before removing callbacks and releasing the ID. On hook failure, fail the experiment and discard the process if cleanup cannot be established; do not hide the error and continue a live workload.

### D01 — inspect the runtime and baseline hooks

```python
import platform
import sys
import sysconfig
import threading

mon = getattr(sys, 'monitoring', None)
print(platform.python_implementation(), platform.python_version())
print('free_threaded_build', sysconfig.get_config_var('Py_GIL_DISABLED'))
probe = getattr(sys, '_is_gil_enabled', None)
print('gil_enabled', probe() if callable(probe) else 'unknown')
print('trace/profile idle', sys.gettrace() is None, sys.getprofile() is None)
print('thread defaults idle', threading.gettrace() is None,
      threading.getprofile() is None)
print('monitoring', mon is not None)
if mon is not None:
    print('free learning slots', [i for i in (3, 4) if mon.get_tool(i) is None])
    print('clear_tool_id', hasattr(mon, 'clear_tool_id'))
    print('branch features', [n for n in ('BRANCH', 'BRANCH_LEFT', 'BRANCH_RIGHT')
                              if hasattr(mon.events, n)])
```

Interpret the booleans separately. A namespace existing does not imply an idle tool ID, active callback or a free-threaded-safe collector. A thread-local idle result does not prove every other thread is idle. The learning slots 3 and 4 are a proposed convention for these isolated labs, not Python-wide reservations. Record the actual output for your interpreter. On unsupported runtimes mark the corresponding exercise blocked instead of silently changing its implementation.

## 4. Traditional execution tracing: `sys.settrace`

`sys.settrace(fn)` installs a trace function for the calling thread; `sys.gettrace()` retrieves it. Passing `None` disables that thread's tracing. In ordinary function execution, the initial callback sees entry into a new scope and can choose whether to observe its subsequent events. A selected frame receives local callbacks. The argument named `arg` is event-dependent and is not automatically a function argument list. Keep it unused unless you have a narrow authorized need.

| Event | Runtime occurrence | `arg` | Protocol |
|---|---|---|---|
| `call` | Enter a scope | `None` | Return local tracer or `None` to decline the frame |
| `line` | About to execute a line or re-evaluate loop condition | `None` | Return local callback |
| `return` | Return or exceptional exit | Return value or `None` on exceptional exit | Callback return ignored |
| `exception` | Exception seen by the frame | `(type, value, traceback)` | Return local callback; may happen at successive frames |
| `opcode` | About to execute VM instruction | `None` | Enable `frame.f_trace_opcodes` explicitly |

An exceptional exit and a legitimate `return None` are not distinguishable by the return payload alone. A caught exception does not necessarily mean the function failed. A generator or coroutine can produce repeated call/return-like transitions as it resumes or suspends. Thus a naive trace-event counter is not an invocation or error metric for arbitrary functions. Trace selection is per frame: returning `None` from the **entry** callback declines a frame; do not rely on a later local callback returning `None` to universally stop it. For special current-frame tracing, `f_trace` and an enabled global trace mechanism may be needed; installing a hook does not retroactively select the current frame. This lesson avoids such frame manipulation.

### D02 — filtered call, line, return and exception tracing

Predict the normal path and caught-exception path before running. The callback retains only event labels and relative line numbers for this fixed function.

```python
import sys

def target(n):
    try:
        return 12 // n
    except ZeroDivisionError:
        return -1

records = []
def local(frame, event, arg):
    if len(records) < 64:
        records.append((event, frame.f_lineno - target.__code__.co_firstlineno))
    return local

def entry(frame, event, arg):
    if event == 'call' and frame.f_code is target.__code__:
        return local(frame, event, arg)
    return None

if sys.gettrace() is not None or sys.getprofile() is not None:
    raise RuntimeError('use an idle local interpreter')
try:
    sys.settrace(entry)
    assert target(3) == 4
    assert target(0) == -1
finally:
    sys.settrace(None)
assert sys.gettrace() is None
before = len(records)
assert target(2) == 6 and len(records) == before
names = [event for event, _ in records]
assert names.count('call') == names.count('return') == 2
assert names.count('exception') == 1
print(names)
```

Walkthrough: the entry hook runs for every new scope in this thread while enabled. Filtering reduces local-event work, not all entry dispatch work. When the frame belongs to `target`, entry records its call and returns `local`. The division by zero generates an exception event but is handled; the application result is `-1`, not a propagated exception. The post-cleanup call demonstrates that observation stopped. The bounded list silently stops collecting at 64 only in this fixed experiment (far below the cap); a general collector must indicate truncation explicitly, as the lab does for line sets. Do not retain the exception tuple or the frame.

## 5. Line and opcode observation

A line event is associated with a source location, not one machine instruction. One line may compile to many bytecode instructions, and a loop can visit the same source line repeatedly. An opcode event gives much finer granularity. `f_trace_lines` controls line callbacks for a selected frame; `f_trace_opcodes` requests instruction callbacks. `f_lasti` supplies an offset that can be correlated with the disassembly of that code object on the tested release.

```text
source: result = a + b
             |
       multiple VM operations
             |
      multiple opcode callbacks
             |
       one source line location
```

The mapping is not a stable cross-version ABI. Some bytecode positions may be artificial, and specialized execution and instrumented bytecode can differ. Do not compute a native CPU instruction count from Python bytecode events. To investigate offset meaning, use the actual runtime's `dis.get_instructions` and record the version.

### D03 — inspect opcode offsets without collecting values

```python
import dis
import sys

def add(a, b):
    return a + b

seen = []
def tracer(frame, event, arg):
    if event == 'call':
        if frame.f_code is not add.__code__:
            return None
        frame.f_trace_lines = False
        frame.f_trace_opcodes = True
        return tracer
    if event == 'opcode' and len(seen) < 32:
        seen.append(frame.f_lasti)
    return tracer

if sys.gettrace() is not None or sys.getprofile() is not None:
    raise RuntimeError('idle interpreter required')
try:
    sys.settrace(tracer)
    assert add(2, 5) == 7
finally:
    sys.settrace(None)
lookup = {i.offset: i.opname for i in dis.get_instructions(add)}
if not seen:
    print('UNVERIFIED: no legacy opcode callbacks delivered')
else:
    assert all(offset in lookup for offset in seen)
    print([(offset, lookup[offset]) for offset in seen])
```

The opcode event is not enabled by default. In this example the callback maps recorded offsets after cleanup instead of doing disassembly inside the callback. The exact observed names/offsets are release-sensitive. Do not assert a universal list of opcodes. The membership assertion is a specimen check for this small ordinary function, not a guarantee about every instrumented instruction stream.

**Actual observation on the baseline:** the documented opt-in setup returned the correct result, but the legacy trace hook did not receive any opcode callbacks on the available CPython 3.13.5 runtime, in either startup configuration. A second probe with line tracing left enabled did not resolve the discrepancy; neither did the pre-install current-frame opcode flag used in a separate controlled test. The underlying cause was not established. Treat legacy opcode delivery as unverified on this build, not as proof that the feature is absent from Python 3.13 generally. Python 3.12's documentation notes a pre-install opcode flag condition; do not generalize that condition to later releases. Verify on the exact deployment runtime. Never fabricate an opcode listing to fill the gap.

### D03B — explicit alternative: local instruction monitoring

This is a different mechanism, not a silent fallback that marks D03 as passed. It uses the `sys.monitoring` API introduced in Section 8. Read that section first if you are unfamiliar with tool IDs. Compare the actual offsets with your local disassembly.

```python
import dis
import sys

mon = sys.monitoring
E = mon.events

def add(a, b):
    return a + b

seen = []
def instruction(code, offset):
    if code is add.__code__ and len(seen) < 32:
        seen.append(offset)

slot = next((i for i in (3, 4) if mon.get_tool(i) is None), None)
if slot is None:
    raise RuntimeError('no learning slot available')
mon.use_tool_id(slot, 'c07-instruction')
try:
    mon.register_callback(slot, E.INSTRUCTION, instruction)
    mon.set_local_events(slot, add.__code__, E.INSTRUCTION)
    assert add(2, 5) == 7
finally:
    mon.set_local_events(slot, add.__code__, 0)
    mon.set_events(slot, 0)
    mon.register_callback(slot, E.INSTRUCTION, None)
    mon.free_tool_id(slot)
lookup = {i.offset: i.opname for i in dis.get_instructions(add)}
assert seen and all(offset in lookup for offset in seen)
print([(offset, lookup[offset]) for offset in seen])
```

Actual output from CPython 3.13.5 for this specimen:

```text
[(2, 'LOAD_FAST_LOAD_FAST'), (4, 'BINARY_OP'), (8, 'RETURN_VALUE')]
```

The experiment demonstrates VM instruction observation via the local monitoring API. It does not establish legacy opcode tracing support. The number of reported instruction events is not necessarily the number of static instructions in the listing; `RESUME`, for example, is absent from this observed sequence. Instruction monitoring is expensive when loops have many instructions; use it only when line or call observation cannot answer the question.

## 6. Profiling hooks: `sys.setprofile`

A profile hook has signature `(frame, event, arg)` but differs from tracing. It reports Python call/return transitions and certain calls to native built-ins or extensions; it does not deliver ordinary line or opcode events. Its callback return value is ignored. `sys.getprofile()` reads the current thread's hook; `sys.setprofile(None)` removes it.

| Event | Payload | Interpretation |
|---|---|---|
| `call` | `None` | Python scope entry |
| `return` | Return object or `None` | Python exit transition, including exception exit |
| `c_call` | Callable object | Selected C-level callable entry |
| `c_return` | Callable object | Its normal return |
| `c_exception` | Callable object | Its exceptional exit |

Not every native instruction, operator implementation, extension kernel or OS transition produces a C-call event. The callable payload is not the returned value. Do not collect it in a real diagnostic report unless required. A deterministic profiler observes events, whereas a sampling profiler periodically observes stacks and estimates where execution time is spent; short calls may be missed by sampling. `cProfile` provides deterministic function statistics; `pstats` summarizes them. `tottime` excludes subcall time; cumulative time includes it. Recursive calls need careful interpretation, and summing inclusive times double-counts descendants. Time around a Python function may include waits, not just computation.

### D04 — profile native call transitions and cross-check with `cProfile`

```python
import cProfile
import pstats
import sys
from collections import Counter

def target():
    n = len((1, 2, 3))
    try:
        [].index(5)
    except ValueError:
        return n

counts = Counter()
def profile(frame, event, arg):
    if frame.f_code is target.__code__:
        counts[event] += 1

if sys.gettrace() is not None or sys.getprofile() is not None:
    raise RuntimeError('idle interpreter required')
try:
    sys.setprofile(profile)
    assert target() == 3
finally:
    sys.setprofile(None)
assert counts['call'] == counts['return'] == 1
assert counts['c_call'] >= 2 and counts['c_exception'] >= 1
assert 'line' not in counts
print(dict(counts))
profiler = cProfile.Profile()
try:
    profiler.enable()
    for _ in range(4):
        assert target() == 3
finally:
    profiler.disable()
rows = pstats.Stats(profiler).stats
row = rows[(target.__code__.co_filename, target.__code__.co_firstlineno,
            target.__code__.co_name)]
assert row[0] == row[1] == 4
print('primitive, total calls', row[0], row[1])
```

This example never prints file paths or callable representations. The profile event totals count transitions, not time attribution; the `cProfile` cross-check uses an ordinary nonrecursive target with four calls. The two separate runs must not be compared as a speed benchmark. In production, prefer a suitable established profiler rather than writing a complete timing stack in a hook. Correct timing with threads, recursion, exceptions, generators and tasks is substantially more complicated than incrementing counters.

## 7. Thread-specific hooks and concurrency

`sys.settrace` and `sys.setprofile` affect the calling thread. `threading.settrace` and `threading.setprofile` set hooks for subsequently started threads managed by `threading`; the corresponding getter returns the configured default. Python 3.12 adds `threading.settrace_all_threads` and `threading.setprofile_all_threads` to extend configuration to already executing Python threads as well. Changing all threads is invasive: a single saved default is not a snapshot of every existing thread's distinct hooks. Do not use those functions in this lab or in a shared process without a cooperative lifecycle and a verified restoration plan.

Monitoring configuration, in contrast, belongs to the interpreter, so its enabled code can generate events in multiple threads of that interpreter. It is not a process-wide guarantee across subinterpreters or separate worker processes. With asyncio, tasks interleave on the same thread; thread-specific hooks do not isolate tasks. Use a task-aware application metric or controlled context design when task attribution is necessary. Do not assume event ordering across threads follows wall-clock causality. In a free-threaded build, shared mutable callback state requires a synchronization or per-thread aggregation design; the GIL is not a contract for multi-step updates even in conventional builds.

### D05 — trace a new worker versus a main-thread hook

```python
import sys
import threading
from queue import SimpleQueue

hits = SimpleQueue()
results = SimpleQueue()
def work():
    results.put(21)

def trace(frame, event, arg):
    if event == 'call' and frame.f_code is work.__code__:
        hits.put('worker-start')
    return None

if any(h is not None for h in (sys.gettrace(), sys.getprofile(),
                                threading.gettrace(), threading.getprofile())):
    raise RuntimeError('idle interpreter required')
try:
    sys.settrace(trace)
    first = threading.Thread(target=work)
    first.start()
    first.join(2)
    if first.is_alive():
        raise RuntimeError('worker did not finish')
    assert results.get(timeout=1) == 21 and hits.empty()
    threading.settrace(trace)
    second = threading.Thread(target=work)
    second.start()
    second.join(2)
    if second.is_alive():
        raise RuntimeError('worker did not finish')
    assert results.get(timeout=1) == 21
    assert hits.get(timeout=1) == 'worker-start' and hits.empty()
finally:
    threading.settrace(None)
    sys.settrace(None)
print('main-only: 0; new-thread default: 1')
```

The queue transfers fixed labels safely; no thread IDs or frames are stored. The first worker is not observed just because the main thread has a tracer. The second receives the threading default. Workers are bounded and finish before restoration on the normal path; if a deadline is exceeded, stop the disposable process externally rather than pretending that `join(timeout)` kills a thread. Changing the default alone does not remove a hook already installed in a live worker. This is why lifecycle design is more than a `finally` block.

## 8. `sys.monitoring` and PEP 669

Python 3.12 introduced a CPython execution-monitoring interface designed to reduce the cost of tools such as debuggers and coverage collectors. PEP 669 explains its relationship to adaptive execution (PEP 659): the interpreter can instrument relevant execution locations rather than paying for a broad source-level callback at every possible event. This is a design goal, not a universal guarantee of negligible overhead. The API lives inside `sys`; use `import sys`, then `sys.monitoring`, not `import sys.monitoring`.

A conceptual internal model for CPython 3.13:

```text
interpreter configuration                code object
 tool ID -> registered event callback    local event mask / instrumented locations
             |                                       |
             +--- global event mask -----------------+
                                      |
                         selected instruction/event
                                      |
                   runtime dispatch -> callback(code, ...)
                                      |
                        optional location disable / error
```

The global configuration is associated with the interpreter, not the current OS thread. Code-object settings can narrow normal observations. In the tagged CPython implementation, per-location instrumentation bookkeeping tracks interested tools; callbacks are invoked with a tracing guard on the current thread. These internal mechanisms can change. Do not use private fields or mutate instruction buffers. A code object can be shared by multiple function objects (e.g. closures from the same factory). Local events attach to the code object, not a unique instance, closure or request. A new dynamically compiled code object will need its own local settings.

### 8.1 Tool identifiers and lifecycle

Six public identifiers (0–5) are available. Conventional names are `DEBUGGER_ID` (0), `COVERAGE_ID` (1), `PROFILER_ID` (2), `OPTIMIZER_ID` (5). Names are conventions, not security permissions. This lesson reserves a free ID from 3 or 4 in an isolated interpreter. Checking availability and claiming a slot are separate operations; in a shared process another tool may acquire it first. Never forcibly free someone else's ID. The lab assumes exclusive configuration ownership; an acquisition failure is an error, not an invitation to take over a slot.

| API | Operation / result |
|---|---|
| `get_tool(id)` | Name or `None` |
| `use_tool_id(id, name)` | Reserve a slot; occupied ID raises `ValueError` |
| `register_callback(id, event, fn)` | Set one event callback; returns previous callback or `None` |
| `get_events(id)` / `set_events(id, mask)` | Read / replace interpreter-wide event selection |
| `get_local_events(id, code)` / `set_local_events(id, code, mask)` | Read / replace code-local event selection |
| `register_callback(id, event, None)` | Unregister that callback |
| `free_tool_id(id)` | Release ID; cleanup semantics depend on release |
| `clear_tool_id(id)` | Newer documented helper to clear tool state; absent on tested 3.13.5 |

An event mask is a bit set, not a list: combine event constants with `|`; test membership with `mask & event`. Setting a mask replaces the prior selection for that scope. Local settings supplement global ones: setting local mask to zero does not turn off globally enabled events. Registering a callback does not activate events; an enabled event without a registered callback cannot produce a useful notification for that tool. Use one event constant per `register_callback`, not a combined mask.

### D06 — local start and return events, explicit cleanup

```python
import sys

mon = sys.monitoring
E = mon.events

def target(n):
    return n * 2

def unrelated():
    return 99

seen = []
def start(code, offset):
    seen.append('start')

def returned(code, offset, retval):
    seen.append('return')

if sys.gettrace() is not None or sys.getprofile() is not None:
    raise RuntimeError('idle interpreter required')
slot = next((i for i in (3, 4) if mon.get_tool(i) is None), None)
if slot is None:
    raise RuntimeError('no learning slot available')
mon.use_tool_id(slot, 'c07-local')
try:
    mon.register_callback(slot, E.PY_START, start)
    mon.register_callback(slot, E.PY_RETURN, returned)
    mask = E.PY_START | E.PY_RETURN
    mon.set_local_events(slot, target.__code__, mask)
    assert mon.get_events(slot) == 0
    assert mon.get_local_events(slot, target.__code__) == mask
    assert target(5) == 10 and unrelated() == 99
    assert seen == ['start', 'return']
finally:
    mon.set_local_events(slot, target.__code__, 0)
    mon.set_events(slot, 0)
    mon.register_callback(slot, E.PY_START, None)
    mon.register_callback(slot, E.PY_RETURN, None)
    mon.free_tool_id(slot)
assert mon.get_tool(slot) is None
assert target(6) == 12 and seen == ['start', 'return']
print(seen)
```

Actual observed labels on CPython 3.13.5: `['start', 'return']`. A separate isolated release probe confirmed the risk: after releasing an owned ID without clearing it and immediately reserving it again, the local mask was still nonzero and unregistering the callback returned the same previously registered callback. The experiment explicitly removed the residual configuration before exit. Do not copy that faulty lifecycle.

The two callbacks have different parameter counts. `retval` is intentionally ignored. The unrelated function does not generate this tool's local events. In Python 3.13, `free_tool_id` alone is insufficient: clear all masks you configured and all callbacks you registered first. Python 3.14 documents `clear_tool_id` and automatic clearing by `free_tool_id`; explicit cleanup works with both versions. In the fixed script every registration is known. A reusable tool must also handle partial acquisition/registration failures and keep an inventory of every affected code object. Do not treat release of the ID as proof that no callbacks can run if you failed to perform earlier cleanup. In a disposable process, an unexpected cleanup exception invalidates the result.

## 9. Event categories and callback contracts

In the following table, `code` is the code object, `offset` and `destination` are bytecode offsets, `line` is a source line number, `value` is the return/yield object, `callee` is the callable and `arg0` is the first call argument when available (otherwise `mon.MISSING`). These are callback argument shapes in the CPython 3.13 documentation, not a stable bytecode format. Return `None` for ongoing observation unless deliberately implementing the location-disable protocol. Never format arbitrary payload objects inside the hook.

| Event | Category (3.13) | Callback arguments | Interpretation |
|---|---|---|---|
| `PY_START` | Local | `(code, offset)` | Initial Python execution |
| `PY_RESUME` | Local | `(code, offset)` | Resume a suspended Python function, except throw |
| `PY_RETURN` | Local | `(code, offset, value)` | Normal Python return |
| `PY_YIELD` | Local | `(code, offset, value)` | Suspend with a yielded value |
| `CALL` | Local | `(code, offset, callee, arg0)` | Before a call made from Python code |
| `C_RETURN`, `C_RAISE` | Ancillary | `(code, offset, callee, arg0)` | After non-Python callable return or exceptional exit |
| `LINE` | Local | `(code, line)` | Execution moves to a different source line |
| `INSTRUCTION` | Local | `(code, offset)` | Before VM instruction execution |
| `JUMP` | Local | `(code, offset, destination)` | Unconditional control-flow edge |
| `BRANCH` | Local | `(code, offset, destination)` | Conditional edge, taken or fall-through |
| `STOP_ITERATION` | Local | `(code, offset, exception)` | Synthetic StopIteration event used for generator/coroutine completion where appropriate |
| `RAISE`, `RERAISE` | Global-only | `(code, offset, exception)` | Raise or re-raise |
| `EXCEPTION_HANDLED` | Global-only | `(code, offset, exception)` | Handler receives exception |
| `PY_THROW` | Global-only | `(code, offset, exception)` | Resume through throw |
| `PY_UNWIND` | Global-only | `(code, offset, exception)` | Python exit by exception propagation |

Local-capable events can also be selected globally. Ancillary C events depend on `CALL` being monitored; register their callbacks individually and activate `CALL`, not a separate local C-event mask. `CALL` is an observation of a caller-side operation, whereas `PY_START` is a callee-side event. They need not have equal counts. Global-only exception events require interpreter-wide activation; filter code identity inside their callbacks to avoid retaining unrelated data. You cannot eliminate their interpreter-wide dispatch cost by filtering afterward. `STOP_ITERATION` helps observe iteration completion without requiring every internal completion to create an ordinary raised exception; it is not emitted for every possible use of `StopIteration`. A runtime exception is not necessarily a failed request: a handled exception can be part of normal control flow.

### D07 — global exception events and exceptional exits

```python
import sys
from collections import Counter

mon = sys.monitoring
E = mon.events

def handled(n):
    try:
        return 10 // n
    except ZeroDivisionError:
        return -1

def propagated(n):
    return 10 // n

counts = Counter()
def callback(label):
    def record(code, offset, exception):
        if code is handled.__code__:
            counts[('handled', label)] += 1
        elif code is propagated.__code__:
            counts[('propagated', label)] += 1
    return record

events = [(E.RAISE, 'raise'), (E.EXCEPTION_HANDLED, 'handled'),
          (E.PY_UNWIND, 'unwind')]
slot = next((i for i in (3, 4) if mon.get_tool(i) is None), None)
if slot is None:
    raise RuntimeError('no learning slot')
mon.use_tool_id(slot, 'c07-exceptions')
try:
    for event, label in events:
        mon.register_callback(slot, event, callback(label))
    mon.set_events(slot, E.RAISE | E.EXCEPTION_HANDLED | E.PY_UNWIND)
    assert handled(0) == -1
    try:
        propagated(0)
    except ZeroDivisionError:
        pass
    else:
        raise AssertionError('expected propagation')
finally:
    mon.set_events(slot, 0)
    for event, _ in events:
        mon.register_callback(slot, event, None)
    mon.free_tool_id(slot)
assert counts['handled', 'raise'] >= 1
assert counts['handled', 'handled'] >= 1
assert counts['handled', 'unwind'] == 0
assert counts['propagated', 'raise'] >= 1
assert counts['propagated', 'unwind'] >= 1
print(sorted(counts.items()))
```

Notice the distinction between a caught error and an unwinding frame. The code does not assert that the number of exception events equals the number of external failures. The callback ignores exception objects and records only fixed labels. Although only two code objects contribute to the report, other code in the interpreter may generate the selected events. Use this broader instrumentation only for a bounded failure reproducer. A production error metric should usually be defined at the application boundary and use the actual outcome contract.

### D08 — generator lifecycle: start, yield, resume, return

```python
import sys

mon = sys.monitoring
E = mon.events

def stream():
    yield 1
    yield 2
    return 9

seen = []
def start(code, offset):
    seen.append('start')
def resume(code, offset):
    seen.append('resume')
def yielded(code, offset, value):
    seen.append('yield')
def returned(code, offset, value):
    seen.append('return')

pairs = [(E.PY_START, start), (E.PY_RESUME, resume),
         (E.PY_YIELD, yielded), (E.PY_RETURN, returned)]
slot = next((i for i in (3, 4) if mon.get_tool(i) is None), None)
if slot is None:
    raise RuntimeError('no learning slot')
mon.use_tool_id(slot, 'c07-generator')
try:
    mask = 0
    for event, cb in pairs:
        mon.register_callback(slot, event, cb)
        mask |= event
    mon.set_local_events(slot, stream.__code__, mask)
    gen = stream()
    assert seen == []
    try:
        assert next(gen) == 1
        assert next(gen) == 2
        try:
            next(gen)
        except StopIteration as done:
            assert done.value == 9
        else:
            raise AssertionError('expected exhaustion')
    finally:
        gen.close()
finally:
    mon.set_local_events(slot, stream.__code__, 0)
    for event, _ in pairs:
        mon.register_callback(slot, event, None)
    mon.free_tool_id(slot)
assert seen == ['start', 'yield', 'resume', 'yield', 'resume', 'return']
print(seen)
```

Creating the generator does not execute its body. The first `next()` enters it; the next two resume it. A suspension is not completion. A coroutine has similar start/resume/suspend distinctions, but the exact number and order depend on what it awaits and whether suspension is necessary. Closing a suspended generator and throwing an exception can produce different events. Do not generalize this fixed specimen to every async workload. The lifecycle counts demonstrate why a function-call metric for ordinary synchronous code must not be silently reused for generators or coroutines.

## 10. Selective observation, branch coverage and location disabling

Coverage analysis needs a denominator. Suppose a trusted function has one conditional with two possible outgoing edges. If a test sees only one, the observed edge coverage at that decision is 1/2, or 50%. Running the same edge 1,000 times does not improve that fraction. A real branch coverage tool needs a control-flow model, exception edges, source mapping and policy for unreachable or excluded code. A line hit set alone cannot establish branch coverage. Neither kind proves correctness.

`sys.monitoring.DISABLE` is a special callback return value for local-capable events; it suppresses further callbacks at the applicable location for that tool/event, not every execution of the code object. A bit mask can still indicate the event is active. It is useful for discovering whether a line executed at least once, but unsuitable for exact invocation counts or frequency measurement. Do not return it from a global-only event callback. `restart_events()` can re-enable locations disabled by every tool, not just yours. Avoid it in a shared interpreter; the following isolated experiment explicitly requires no other monitoring tools.

### D09 — observe branch edges and one-shot start observation

```python
import sys

mon = sys.monitoring
E = mon.events

def choose(n):
    if n > 0:
        return 1
    return -1

if any(mon.get_tool(i) is not None for i in range(6)):
    raise RuntimeError('isolated monitoring experiment required')
slot = 3
edges = set()
starts = []
def edge(code, offset, destination):
    edges.add((offset, destination))
def start(code, offset):
    starts.append('seen')
    return mon.DISABLE

# Prefer new split branch events when present; use BRANCH on 3.13.
branch_events = ([E.BRANCH_LEFT, E.BRANCH_RIGHT]
                 if hasattr(E, 'BRANCH_LEFT') and hasattr(E, 'BRANCH_RIGHT')
                 else [E.BRANCH])
mon.use_tool_id(slot, 'c07-edges')
try:
    mask = E.PY_START
    mon.register_callback(slot, E.PY_START, start)
    for event in branch_events:
        mon.register_callback(slot, event, edge)
        mask |= event
    mon.set_local_events(slot, choose.__code__, mask)
    assert choose(3) == 1 and choose(-3) == -1
    assert len(edges) == 2 and starts == ['seen']
    assert mon.get_local_events(slot, choose.__code__) == mask
    mon.restart_events()
    assert choose(1) == 1 and starts == ['seen', 'seen']
finally:
    mon.set_local_events(slot, choose.__code__, 0)
    mon.register_callback(slot, E.PY_START, None)
    for event in branch_events:
        mon.register_callback(slot, event, None)
    mon.free_tool_id(slot)
print('edges', sorted(edges), 'one-shot starts', len(starts))
```

On 3.13 the branch callback sees the actual next offset, including fall-through when the conditional is not taken. Python 3.14 introduces `BRANCH_LEFT` and `BRANCH_RIGHT` and deprecates the combined `BRANCH` event; left/right labels do not universally mean true/false. The fallback is a documented feature-aware example; only the 3.13 branch was executed by the author. If you run a different release, inspect the actual edge set, not a copied numeric offset. Because the fixed function has a single decision, two observed distinct edges are useful evidence for both outcomes, not a general coverage calculation. `DISABLE` affected starts at a location, not the branch callbacks. The global restart was justified only because the process was dedicated and no other public tool IDs were in use.

## 11. Reentrancy, callback failure and compatibility

Traditional trace/profile callbacks normally run with tracing suppressed to avoid recursive self-observation. `sys.call_tracing` is a deliberate API for special recursive tracing use cases; it is not needed here. CPython's monitoring dispatch similarly guards callback execution; do not assume that your tool observes every action it performs inside a callback or that tools can monitor each other's callbacks. Treat the callback as part of the application execution path. Avoid slow I/O, blocking locks, nested instrumentation configuration, logging full objects, imports in hot callbacks or calling the observed operation from inside the callback. Even when reentrancy is suppressed, such work may perturb the program or invoke unwanted side effects.

If a traditional trace/profile callback raises, CPython can unset the hook and the error can affect application execution. Monitoring callback failures can also propagate into the observed execution; do not assume an exception is swallowed or that monitoring state is automatically restored. Use `try/finally` around the **owner's execution scope**. A callback should be small, tested and total over its expected event inputs. A best-effort observer in production needs an explicit failure policy and a bounded degradation path; a blanket `except Exception: pass` hides instrumentation defects and invalidates evidence. Cleanup is not equivalent to suppressing a domain failure. The lab preserves the original exception on the normal cleanup path; if cleanup itself fails, the isolated process is invalid and must be discarded.

### Version/capability decision table

| Feature | Documented scope | Local verification |
|---|---|---|
| `sys.settrace`, `sys.setprofile` | Long-standing interpreter interfaces; not guaranteed on all implementations | CPython 3.13.5 executed |
| `f_trace_opcodes`, `f_trace_lines` | CPython 3.7+ documented | 3.13.5 legacy opcode callback delivery unverified; monitoring instruction events verified separately |
| `threading.settrace_all_threads`, `setprofile_all_threads` | Added in 3.12; invasive all-thread configuration | Documentation only; not used |
| `sys.monitoring` and tool IDs | CPython 3.12+ (PEP 669) | 3.13.5 executed |
| Combined `BRANCH` | 3.12–3.13; deprecated on 3.14 | 3.13.5 executed |
| `BRANCH_LEFT`, `BRANCH_RIGHT` | 3.14+ documented | Unexecuted locally |
| `clear_tool_id` and automatic release cleanup | 3.14 documented; 3.13 requires explicit cleanup | 3.13 absence confirmed; 3.14 not executed |
| Free-threaded, JIT, alternative implementations | Check actual implementation/build and supported tool behavior | Unverified; no compatibility claim |

Version strings do not prove a capability, and existence of an attribute does not prove correct behavior for your workload. Inspect runtime identity and actual API names first; use tests on the target interpreter before making support claims. A different interpreter may not implement `sys.monitoring`, may expose it differently or may implement different optimizations. Do not use private interpreter APIs as an automatic fallback. If monitoring is unavailable, choose a documented supported mechanism only if it answers the same question; otherwise report the capability as unavailable. The guided lab's trace mode is an explicitly selected alternative, not an automatic fallback that hides monitoring failure.

### Specialist source-reading activity (no C programming required)

Open the CPython release tag matching your interpreter in `Python/instrumentation.c` and locate `call_one_instrument`, `add_per_instruction_tools` and `remove_per_instruction_tools`. Identify the distinction between per-code/location state and interpreter callback state, how the tracing guard surrounds callback execution, and what happens when the callback has no result because an exception occurred. Do not infer the whole evaluator from these small functions. Record the exact tag and the source locations you actually inspected; use the public documented API rather than internal names in your code. For a different release, the symbol names or organization may have changed. Connect the conceptual model to 27.07's adaptive specialization, not a claim that all optimizations remain active when hooks are installed.

## 12. Measure overhead instead of assuming it

A simple illustrative cost model is:

```text
T_observed = T_baseline + event_count * average_callback_cost
             + configuration_cost + changed_runtime_cost + noise
```

The last two terms matter: instrumentation can alter specialization, CPU cache behavior, allocation patterns, thread scheduling and the path itself. A measured slowdown does not isolate the cost of a callback. For example, if baseline = 20 ms and observed = 32 ms, overhead = 12 ms, relative overhead = (32 - 20)/20 * 100 = 60%, slowdown = 1.6x. If 12,000 events each cost an assumed 0.5 microseconds, the direct callback component would be 6 ms. The remaining 6 ms is not proof of one particular mechanism; the assumptions may be incomplete. These are worked illustrative values, not measured numbers.

A collector storing every event has O(E) retained records for E events; an event counter has O(1) counters (ignoring integer bit growth), and a set of unique lines has O(min(E, L)) entries for L possible locations. A cap C limits retained line entries to O(C), not dispatch work. Each hook's filtering still costs time; a global trace receives calls for other code too. If a callback does I/O or stores references to frames, its cost can be far greater than a simple counter. Timing inside a callback can also add more observation overhead. For benchmarking, use a repeatable synthetic workload, equivalent results, warm-up, repeated trials, raw samples and explicit scope. Compare medians, not a selected fastest run. Do not compare cProfile's internal durations with wall-clock durations and call it a speedup.

### D10 — paired workload with no hooks, local monitoring, traditional tracing

```python
import statistics
import sys
from time import perf_counter_ns

mon = sys.monitoring
E = mon.events

def target(n):
    total = 0
    for i in range(n):
        total += i
    return total

N = 100
CALLS = 500
EXPECTED = N * (N - 1) // 2 * CALLS

def workload():
    return sum(target(N) for _ in range(CALLS))

hits = 0
def mon_start(code, offset):
    global hits
    hits += 1

def trace_start(frame, event, arg):
    global hits
    if event == 'call' and frame.f_code is target.__code__:
        hits += 1
    return None

if sys.gettrace() is not None or sys.getprofile() is not None:
    raise RuntimeError('idle interpreter required')
if any(mon.get_tool(i) is not None for i in range(6)):
    raise RuntimeError('isolated monitoring experiment required')
slot = 3
samples = {m: [] for m in ('baseline', 'monitor', 'trace')}
for trial in range(5):
    # Rotate order to reduce systematic order effects.
    modes = list(samples)
    modes = modes[trial % 3:] + modes[:trial % 3]
    for mode in modes:
        hits = 0
        if mode == 'monitor':
            mon.use_tool_id(slot, 'c07-benchmark')
        try:
            if mode == 'monitor':
                mon.register_callback(slot, E.PY_START, mon_start)
                mon.set_local_events(slot, target.__code__, E.PY_START)
            elif mode == 'trace':
                sys.settrace(trace_start)
            assert workload() == EXPECTED  # warm this configuration
            hits = 0
            start_ns = perf_counter_ns()
            result = workload()
            elapsed = perf_counter_ns() - start_ns
            assert result == EXPECTED
            assert hits == (0 if mode == 'baseline' else CALLS)
        finally:
            if mode == 'monitor':
                mon.set_local_events(slot, target.__code__, 0)
                mon.register_callback(slot, E.PY_START, None)
                mon.free_tool_id(slot)
            elif mode == 'trace':
                sys.settrace(None)
        samples[mode].append(elapsed / 1_000_000)
for mode, values in samples.items():
    print(mode, [round(v, 3) for v in values],
          'median_ms', round(statistics.median(values), 3))
```

Example actual medians, measured on conventional CPython 3.13.5/Linux x86-64, in milliseconds (five timed repetitions per mode):

| Startup configuration | Baseline | Local start monitor | Filtered call trace |
|---|---:|---:|---:|
| `-I -B` | 0.921 | 1.043 | 2.071 |
| `-I -S -B` | 0.939 | 2.193 | 3.827 |

The site-enabled run gives approximately 13.2% and 124.9% relative overhead for monitoring and tracing, respectively, from the rounded medians. The no-site run is substantially noisier (individual monitor trials ranged from 0.918 to 4.179 ms). Do not infer a causal effect of site initialization, or universal performance ordering from these small experiments. Record your own raw samples; the source of variation was not isolated.

The timed interval excludes hook configuration and warm-up; it includes the workload, interpreter event dispatch and callback cost. All modes produce the same known result and count the same ordinary function starts when instrumented. This is a comparison of two specific observation designs, not proof that monitoring is faster for every event selection. The trace entry hook sees other scopes; that difference is part of the design cost. Baseline following instrumentation may still have different specialization state; rotating order mitigates but does not eliminate carryover. For stronger benchmark isolation use fresh processes, same runtime/build and representative fixtures, report CPU/resource constraints, and record setup/teardown costs separately. Do not set a pass threshold on absolute timings in unit tests. Optional improvements: repeat across several process launches and compare distributions, or compare line events separately without conflating them with start counts.

## 13. Investigation workflow: observe a contract, not everything

Suppose a small data-validation pipeline appears to repeat work. Begin with the requirement: a batch containing N records must invoke the validator once per record and preserve input order in the returned summary. That is a domain contract. A counter on a trusted ordinary validator's code object can help distinguish duplicate computation from slow single-call computation. It cannot show whether the validator returns the correct result; that requires independent assertions. If a different function uses the same code object, the instrument measures that code object rather than an exact function-instance identity. The lab uses one top-level ordinary function to avoid that ambiguity.

Follow this diagnostic sequence:

1. Define the expected result and expected count independently of the implementation. Establish an uninstrumented regression baseline. Use known synthetic data and a maximum number of records.
2. Identify the exact interpreter, build, code object and callback API. Confirm no active hook or tool collision. If a probe is unavailable, report the gap instead of silently enabling a different broad hook.
3. Select only the relevant events. Begin with entry counts; add bounded line locations if branch diagnosis needs them. For an exception question, prefer a traceback or narrowly filtered global exception events, not permanent instruction tracing.
4. Run the bounded reproduction. Never store arguments or frames. A count discrepancy is a hypothesis about control flow, not evidence of wrongdoing or a complete cause.
5. Remove event masks, callbacks and owned IDs, or stop the thread-specific hook. Independently call the target again and verify that counts did not change. Confirm the actual lifecycle state, not only that a `finally` block exists.
6. Fix the duplicate work using a small source change; run normal regression tests and then instrumented tests. Do not patch live frames, disable assertions or remove tests to hide the problem.
7. Measure overhead separately if needed. Record raw samples, runtime version, workload, scope, setup, uncertainty and unavailable capabilities. Keep production deployment decisions separate from a local experiment.

| Symptom | Hypothesis | Discriminating experiment |
|---|---|---|
| 100 records but 200 validator entries | Duplicate validation layer | Independent result test and local `PY_START` counter |
| Valid output but a branch never observed | Test fixture misses an edge | Construct input on the other side of the decision, verify output and edge |
| Exceptions counted although every request succeeded | Caught control-flow exceptions | Compare boundary outcomes to handled/unwind events |
| Counts unexpectedly double for a streaming function | Resumptions counted as starts | Observe `PY_START`, `PY_RESUME`, `PY_YIELD`, `PY_RETURN` separately |
| Events continue after tool release | Masks/callbacks not cleared, stale ID reused | Reacquire own slot in an isolated process and inspect registration and event masks |
| Program is slower only under instrumentation | Observer overhead or changed optimization | Repeated equivalent workloads, independent baseline |

## 14. Guided practical laboratory — bounded validation observer

### 14.1 Problem and architecture

Implement a local test tool for a small synthetic batch validator. The domain operation accepts exact integers in [0, 100] and returns True when a value is at least 50. It raises `ValueError` for a wrong type or range without including the supplied value in the error. A batch is a tuple of at most 64 items. Its successful result is a tuple of booleans, in order; each item must be validated once. The observer can be explicitly configured as `trace` or `monitor`; it must count entries and store at most C distinct relative source-line locations for the same fixed code object. The number of observed lines can differ between backends, so the contract does not require identical line sets or frequency. The report includes `lines_truncated` only when a distinct additional location is encountered beyond the cap. It contains no user input values, function results, code paths, frame or exception references. Do not store an unbounded chronological list.

```text
synthetic tuple -> batch validation -> result tuple (domain data)
                        |
                 target code identity
                        |
              trace OR local monitoring
                        |
           starts counter + bounded line set
                        |
          cleanup -> JSON-safe support report
```

Preconditions: a dedicated CPython 3.13+ conventional build reporting `Py_GIL_DISABLED == 0` (a missing build flag is rejected conservatively); no other running application threads, no existing trace/profile hooks, exclusive control of the selected clean monitoring slot. The thread count check is only a guard, not proof of exclusivity against arbitrary native activity. Only the declared synchronous function is instrumented. A caller must not invoke this tool concurrently or recursively. It is not designed to replace global tracing hooks in another tool. Reject a missing monitoring API and a conflicting ID explicitly; do not silently substitute trace mode. Input-size validation occurs before activation. On a domain exception the context manager restores the hook and propagates the failure. The convenience function returns a report only on success; the context manager allows the test to inspect counts after an exceptional exit.

### 14.2 Implementation and automated verification

Save the following complete script as `validation_observer_lab.py`. The tests are in the same file to make isolated startup reproducible without changing `sys.path`. Read the contract first, predict expected outputs, type the code independently and run it with `python -I -S -B validation_observer_lab.py -v`. You can use `python -I -B validation_observer_lab.py -v` for a site-enabled comparison. Do not run under an IDE's debugger. Each invocation uses only standard-library modules. The lab tests both backends, exercises cleanup after exceptions, tests collisions and validates report privacy. The cap is an educational limit, not a general rate limiter; the batch bound and fixed control flow bound calls.

```python
import json
import sys
import sysconfig
import threading
import unittest
from contextlib import contextmanager
from dataclasses import dataclass, field


def validate(value):
    if type(value) is not int or not 0 <= value <= 100:
        raise ValueError('invalid synthetic score')
    return value >= 50


@dataclass
class Observation:
    backend: str
    cap: int
    starts: int = 0
    lines: set[int] = field(default_factory=set)
    lines_truncated: bool = False

    def record_line(self, number):
        if number in self.lines:
            return
        if len(self.lines) < self.cap:
            self.lines.add(number)
        else:
            self.lines_truncated = True

    def report(self):
        return {
            'backend': self.backend,
            'operation': 'validate',
            'starts': self.starts,
            'relative_lines': sorted(self.lines),
            'lines_truncated': self.lines_truncated,
        }


def check_environment():
    if (sys.implementation.name != 'cpython' or
            sys.version_info[:2] < (3, 13) or
            sysconfig.get_config_var('Py_GIL_DISABLED') != 0):
        raise RuntimeError('use a conventional CPython 3.13+ lab')
    if threading.active_count() != 1:
        raise RuntimeError('single-owner lab requires an idle process')
    if any(h is not None for h in (sys.gettrace(), sys.getprofile(),
                                    threading.gettrace(), threading.getprofile())):
        raise RuntimeError('existing hook; do not replace it')


@contextmanager
def observe(backend, cap=16):
    if type(backend) is not str or backend not in ('trace', 'monitor'):
        raise ValueError('unknown backend')
    if type(cap) is not int or not 1 <= cap <= 32:
        raise ValueError('invalid location cap')
    check_environment()
    result = Observation(backend, cap)
    target_code = validate.__code__

    def record_line(number):
        result.record_line(number - target_code.co_firstlineno)

    if backend == 'trace':
        def local(frame, event, arg):
            if event == 'line':
                record_line(frame.f_lineno)
            return local

        def entry(frame, event, arg):
            if event == 'call' and frame.f_code is target_code:
                result.starts += 1
                return local
            return None

        try:
            sys.settrace(entry)
            yield result
        finally:
            sys.settrace(None)
        return

    mon = getattr(sys, 'monitoring', None)
    if mon is None:
        raise RuntimeError('monitoring unavailable')
    E = mon.events
    slot = next((i for i in (3, 4) if mon.get_tool(i) is None), None)
    if slot is None:
        raise RuntimeError('no free learning tool ID')

    def on_start(code, offset):
        if code is target_code:
            result.starts += 1

    def on_line(code, line_number):
        if code is target_code:
            record_line(line_number)

    # The slot must be clean, owned and not shared. Reservation occurs
    # outside the try: a failed acquisition must not release another owner.
    mon.use_tool_id(slot, 'c07-validation-lab')
    try:
        mon.register_callback(slot, E.PY_START, on_start)
        mon.register_callback(slot, E.LINE, on_line)
        mon.set_local_events(slot, target_code, E.PY_START | E.LINE)
        yield result
    finally:
        mon.set_local_events(slot, target_code, 0)
        mon.set_events(slot, 0)
        mon.register_callback(slot, E.PY_START, None)
        mon.register_callback(slot, E.LINE, None)
        mon.free_tool_id(slot)


def observe_batch(values, backend, cap=16):
    if type(values) is not tuple or len(values) > 64:
        raise ValueError('invalid synthetic batch')
    with observe(backend, cap) as result:
        outcomes = tuple(validate(value) for value in values)
    return outcomes, result.report()


class ObserverTests(unittest.TestCase):
    def test_output_and_exact_entries(self):
        for backend in ('trace', 'monitor'):
            with self.subTest(backend=backend):
                outcomes, report = observe_batch((0, 49, 50, 100), backend)
                self.assertEqual(outcomes, (False, False, True, True))
                self.assertEqual(report['starts'], 4)
                self.assertTrue(report['relative_lines'])
                self.assertFalse(report['lines_truncated'])

    def test_empty_batch(self):
        for backend in ('trace', 'monitor'):
            outcomes, report = observe_batch((), backend)
            self.assertEqual(outcomes, ())
            self.assertEqual(report['starts'], 0)
            self.assertEqual(report['relative_lines'], [])

    def test_line_cap_and_no_secret(self):
        for backend in ('trace', 'monitor'):
            outcomes, report = observe_batch((49, 50), backend, cap=1)
            self.assertEqual(outcomes, (False, True))
            self.assertEqual(len(report['relative_lines']), 1)
            self.assertTrue(report['lines_truncated'])
            secret = 'SYNTHETIC_DO_NOT_RECORD_93'
            with observe(backend) as result:
                with self.assertRaises(ValueError):
                    validate(secret)
            self.assertEqual(result.starts, 1)
            self.assertNotIn(secret, json.dumps(result.report()))
            self.assertEqual(set(result.report()), {
                'backend', 'operation', 'starts', 'relative_lines', 'lines_truncated'})

    def test_success_cleanup_and_unrelated_code(self):
        def unrelated():
            return True
        for backend in ('trace', 'monitor'):
            with observe(backend) as result:
                self.assertTrue(unrelated())
                self.assertEqual(result.starts, 0)
                self.assertTrue(validate(80))
            before = result.report()
            self.assertFalse(validate(20))
            self.assertEqual(result.report(), before)
            self.assertIsNone(sys.gettrace())

    def test_exception_cleanup_and_propagation(self):
        for backend in ('trace', 'monitor'):
            with self.assertRaises(ValueError):
                with observe(backend) as result:
                    validate(-1)
            self.assertEqual(result.starts, 1)
            before = result.report()
            self.assertTrue(validate(50))
            self.assertEqual(result.report(), before)
            self.assertIsNone(sys.gettrace())

    def test_monitoring_masks_and_callbacks_cleared(self):
        mon = sys.monitoring
        slot = next(i for i in (3, 4) if mon.get_tool(i) is None)
        with observe('monitor'):
            validate(50)
        self.assertIsNone(mon.get_tool(slot))
        mon.use_tool_id(slot, 'c07-test-reacquire')
        try:
            self.assertEqual(mon.get_events(slot), 0)
            self.assertEqual(mon.get_local_events(slot, validate.__code__), 0)
            for event in (mon.events.PY_START, mon.events.LINE):
                self.assertIsNone(mon.register_callback(slot, event, None))
        finally:
            mon.set_local_events(slot, validate.__code__, 0)
            mon.set_events(slot, 0)
            mon.register_callback(slot, mon.events.PY_START, None)
            mon.register_callback(slot, mon.events.LINE, None)
            mon.free_tool_id(slot)

    def test_occupied_ids_preserved(self):
        mon = sys.monitoring
        if any(mon.get_tool(i) is not None for i in (3, 4)):
            self.fail('fresh isolated process required')
        acquired = []
        try:
            for i in (3, 4):
                mon.use_tool_id(i, 'c07-other-owner')
                acquired.append(i)
            with self.assertRaisesRegex(RuntimeError, 'no free'):
                with observe('monitor'):
                    self.fail('must not enter')
            for i in acquired:
                self.assertEqual(mon.get_tool(i), 'c07-other-owner')
        finally:
            for i in acquired:
                mon.free_tool_id(i)

    def test_existing_trace_not_replaced(self):
        def other(frame, event, arg):
            return None
        try:
            sys.settrace(other)
            for backend in ('trace', 'monitor'):
                with self.assertRaisesRegex(RuntimeError, 'existing hook'):
                    with observe(backend):
                        self.fail('must not enter')
                self.assertIs(sys.gettrace(), other)
        finally:
            sys.settrace(None)

    def test_invalid_inputs_and_limits(self):
        for backend in ('trace', 'monitor'):
            for value in (True, 101, -1, 1.5):
                with self.assertRaises(ValueError):
                    observe_batch((value,), backend)
            with self.assertRaises(ValueError):
                observe_batch((0,) * 65, backend)
            outcomes, report = observe_batch((0,) * 64, backend)
            self.assertEqual(outcomes, (False,) * 64)
            self.assertEqual(report['starts'], 64)
            for cap in (0, 33, True):
                with self.assertRaises(ValueError):
                    observe_batch((0,), backend, cap)
        with self.assertRaises(ValueError):
            observe_batch((0,), 'unknown')


if __name__ == '__main__':
    unittest.main()
```

### 14.3 Walkthrough and contract verification

`validate` is the domain code; it knows nothing about the observer. Rejecting bool with `type(value) is not int` is intentional because bool is a subclass of int but the synthetic score contract requires an exact integer. `observe_batch` validates the batch container and size before it configures hooks. It returns a tuple of domain results separately from the report. A normal batch has as many starts as items; no claim is made that starts equal successes if an exception interrupts processing.

`Observation` keeps mutable state for one scope. The `record_line` method checks existing membership before the cap so revisiting an already recorded line does not falsely mark truncation. `report` returns a sorted copy of the line set rather than exposing the live mutable state. Report serialization costs O(C log C) for sorting and O(C) output entries, plus the fixed number of other fields. Within the bounded workload, counters are small. The cap does not constrain what a malicious caller could execute within an arbitrary `observe` context: it bounds location storage, not total work or duration. Only the fixed owned workload is permitted; run it under an external time limit. A broader library should design a hard admission policy and separate process boundaries.

In trace mode the global entry hook checks identity, increments a count, and returns a local callback for line observation. In monitor mode the start/line callbacks have different signatures; only the target code gets local events. The callback's identity check is defense in depth, not a way to avoid global dispatch. The code deliberately avoids `DISABLE`, since exact entry counting requires repeated notifications and truncation has a separate reporting contract. It explicitly removes both callbacks and event masks. The context manager is not reentrant in monitoring mode; use it once in an exclusive dedicated process. Do not introduce overlapping observers (the lab guard detects trace conflicts but does not detect every possible monitor-only nesting). For a reusable library, enforce single-owner state centrally or negotiate a cooperative multiplexer, and handle partial registration failure with an ownership record.

The tests derive expected outcomes directly from the threshold rule. They do not compare the implementation to itself. Both backends count 4 entries for the 4-item fixture and 0 for an empty batch. The source locations may differ; the tests assert only meaningful invariants. The exact location count for cap=1 and the truncation flag are determined by the fixed source executing more than one line. The secret fixture is intentionally rejected; it must never appear in the report. The tests inspect actual lifecycle state by reacquiring the selected tool and checking cleared masks and returned previous callback values. The conflict test never registers callbacks for the temporary competing IDs, so releasing them is sufficient. The cleanup-after-error test verifies that the exception still propagates and subsequent calls do not mutate the report.

### 14.4 Mutation check and independent boundary

Before changing source, save an original copy in a temporary folder. In the monitoring `on_start` callback only, deliberately change `result.starts += 1` to `result.starts += 2`. Predict which assertions should fail. Run the suite and save the failing test names, not a fabricated output. Restore the original line and run again; all tests should pass. Do not modify expectations to accommodate the defect. This is a test-sensitivity check, not proof the suite catches all defects. Try a different mutation: omit the `register_callback(..., None)` for `LINE` in a disposable 3.13 process. The reacquisition test should detect a stale callback; immediately discard the process after the test. On releases that automatically clear callbacks on free this mutation may not fail; a version-specific mutation must test a meaningful defect.

Independent boundary: create a fresh test for `(48, 49, 50, 51)` with cap=2 and verify the expected result and four starts. Also demonstrate an exceptional middle item stops processing subsequent items with `observe` plus a bounded loop. Write the test before executing. Do not include a secret in output on failure; use fixed labels and inspect only the safe report. Record whether each test actually ran and which interpreter was used.

### 14.5 Expected completion evidence

Save the source, actual test log, a JSON-safe report with only the five declared fields, one mutation failure log and one restored pass log. Use a fresh process to demonstrate observation does not leak across runs. Explain why `lines_truncated` is not a coverage percentage, why profile time differs from elapsed time, and what changes if the target becomes a generator. If the API or a clean slot is unavailable, label the monitoring part blocked and do not claim an automatic substitute. For a shared production process, propose a safer approach than installing the lab's hooks directly.

## 15. Independent programming exercises (no AI during implementation)

Do not copy the guided lab wholesale. Write a contract and expected examples first, then implement, test and explain. Solutions are intentionally not supplied. The hints identify mechanisms rather than provide final code. All programs must use synthetic fixed workloads, standard library, explicit cleanup and bounded time/storage. Use separate processes from other instruments.

### E1 — Trace path diagnostic for a classification rule (foundation)

Design a function `classify` that accepts exact nonnegative integers up to 1,000 and returns one of `low` (0–9), `medium` (10–99) or `high` (100–1,000); invalid values raise a generic error. Build a trace collector for this function only. Report counts of call, line, return and exception events plus at most eight distinct relative line numbers. Do not store values or frames. Define what a return event does and does not mean. Use at least two valid cases on each side of the boundaries and four invalid cases (include bool, -1, 1,001 and string). Verify cleanup after exceptions and that an unrelated function with the same name is ignored. Use an identity check, not name matching. Write independent expected outputs. Acceptance: correct boundary classification, exact number of ordinary entries attempted, no leaked state after removal, no raw input in report, evidence of at least one exception event.

### E2 — Local monitoring lifecycle and minimal branch evidence (intermediate)

Create a bounded two-decision function for a synthetic retry policy. Define the four possible input combinations and expected output. Observe local `PY_START`, `PY_RETURN` and branch-edge events, using the appropriate branch feature for the runtime. Store at most 16 unique edge pairs and report truncation. Use a clean tool slot and reject a collision. Derive the expected decision outcomes manually and correlate observed offsets with actual `dis` output rather than hard-code a listing from another release. Compare a single-path fixture to a multi-path fixture. Add a test for removal of masks and callbacks and one for a deliberately thrown exception from the application. Acceptance: all expected results, defensible edge interpretation, no claim of complete coverage without an eligible-edge denominator, normal and exceptional cleanup, documented unsupported version rows. Optional: demonstrate location disabling in an isolated process with a separate once-seen metric, not a call frequency counter.

### E3 — Thread and generator attribution (advanced)

Use a trusted generator that yields exactly three synthetic values and returns a fixed sentinel. Run two bounded worker threads, each consuming its own generator; join workers before teardown. Collect a small fixed set of per-worker or synchronized event counters. Decide whether the experiment uses thread-specific traces or interpreter-wide local monitoring; compare both if supported. Avoid thread IDs or values in exported reports; choose fixed labels from the test harness. Show how generator starts differ from resumes, and distinguish end-of-iteration from failure. Add one early-close or throw case and explain its lifecycle separately. Acceptance: correct yielded values, bounded thread lifetime, no hook replacement, deterministic aggregation of counters rather than asserting a universal interleaving, no frame/exception retention. If using a free-threaded runtime, explicitly design and test shared-state synchronization; do not claim support from the conventional result.

### E4 — Instrumentation decision and benchmark report (industry integration)

Prepare a small synthetic data-preprocessing service function that validates and aggregates 10–1,000 records under a fixed reproducible contract. Compare uninstrumented execution, filtered call tracing and local `PY_START` monitoring. Add line observation only as a separate experimental configuration. Use identical inputs/outputs, bounded workload, warm-up, at least five trials and documented process isolation; include setup/teardown cost separately. Record medians, spread and relative overhead and explain why differences are not necessarily only callback cost. Add a mutation that doubles a domain validation call while leaving output unchanged; your independent count test must detect it. Write a one-page architectural decision record: question, alternatives, measurement, risk, chosen event scope, privacy, stop/rollback criteria and when an established profiler is preferable. Acceptance: actual raw measurements, independently verified results, detected duplicate work, complete lifecycle restoration, no universal speed claim, no unsupported build claims.

## 16. Industry applications and engineering decisions

| Discipline | Practical application | Appropriate boundary |
|---|---|---|
| Software engineering | Identify repeated function calls and incorrect code paths in a regression fixture | Do not replace unit tests with event counts |
| Data engineering | Explain repeated validation, parsing or transformation in a batch | Keep row values and paths out of diagnostics |
| Backend/distributed systems | Investigate local handler invocation or retry behavior | Python events alone do not correlate remote services; use request telemetry |
| DevOps/SRE/platform | Reproduce a startup or latency issue in an owned test worker | Production instrumentation requires authorization, scope, budgets and rollback |
| ML/deep learning | Count preprocessing or evaluation function entries | Python event counts do not measure native kernels, GPU memory or model accuracy |
| MLOps | Investigate a serving regression under a reproducible runtime matrix | Use deployment-specific benchmarks and capability checks |
| GenAI/agentic AI | Identify repeated tool orchestration or validation calls in a synthetic workflow | Events are not token usage, model calls, tool authorization or agent safety metrics |
| AI infrastructure | Compare instrumentation choices for interpreter-heavy workloads | Resource/latency results need representative load, process and native telemetry |

A practical architecture typically places ordinary structured metrics at stable application boundaries and reserves interpreter-level tools for targeted diagnosis. An engineer might measure request success, processing time and resource utilization without tracing every line. When a regression appears, a short local reproduction can use a dedicated event observer. If the question is about function time distribution, use an established profiler; if a question concerns a native library, use that library's measurement tools. If the issue occurs only in production, a sanitized reproduction and controlled staging experiment are preferable to attaching broad hooks to an active worker. In a shared service, lifecycle coordination must account for other tools, worker restarts, version/build variants, threads and rollback. A callback that captures a live frame or exception can retain model inputs, tensors, credentials or large graphs. Reject such collectors in review unless there is a precise authorized requirement, safe retention policy and verified cleanup.

### Common mistakes and corrective actions

| Mistake | Correction |
|---|---|
| Treat all tracing callbacks as identical | Respect each API's signature and return contract |
| Compare `sys.settrace` line count to `PY_START` count | Match events to the same semantic question first |
| Use `None` return from a local trace function to stop every frame | Decline unrelated frames at entry; use documented controls for selected frames |
| Store the `arg` payload or frame for later debugging | Keep only narrowly scoped metadata and discard runtime objects |
| Assume a caught exception is a failed operation | Correlate with boundary outcome and unwind/handler evidence |
| Assume a start event equals a generator object created | Observe body execution and suspension separately |
| Set a local event mask to zero to override global events | Clear owned global selection when no longer required |
| Register callbacks without activating events | Configure both callback and event mask |
| Register a combined mask as one callback event | Register each event separately; combine only event selection masks |
| Free another tool's ID or overwrite its trace hook | Stop and coordinate with owner; do not seize the slot |
| Release ID but leave callbacks or local events in 3.13 | Clear every owned location and callback before release |
| Call `restart_events()` in a shared interpreter | It affects disabled events across tools; use only with explicit ownership/cooperation |
| Treat `DISABLE` as frequency sampling | It disables a location until restarted; use explicit counters for frequencies |
| Assume `join(timeout)` terminates a thread | Use bounded worker logic and external process supervision |
| Claim monitoring is zero overhead | Measure selected events and representative workload |
| Interpret Python offsets as CPU instructions | Correlate `dis` on the exact version and distinguish VM from hardware |
| Assert exact timing or event order across different runtimes | Test documented contracts and actual observed behavior; record version and uncertainty |

## 17. Knowledge assessment and AI-assisted code verification

First answer without tools or AI, then execute small fixtures where useful. Use the short answer guide only after writing your own reasoning. A correct vocabulary definition alone is insufficient: predict an event sequence and defend what the evidence cannot establish.

| # | Question | Answer guide for review |
|---:|---|---|
| 1 | How does monitoring differ from profiling and debugging? | Monitoring delivers selected events; profiling attributes costs/frequency; debugging investigates/controls execution. Tools may share mechanisms. |
| 2 | What are the three arguments to a trace function? | Frame, event label, event-specific payload; not all function arguments. |
| 3 | What decides whether a newly entered scope receives local tracing? | The entry callback's returned local function or `None`. |
| 4 | Why can a return event with `None` be ambiguous? | It can mean a legitimate return or an exceptional exit. |
| 5 | How do opcode events differ from line events? | Opcode observation is finer grained, opt-in per frame, and not native CPU instructions. |
| 6 | What native-call events can a profiling hook receive? | `c_call`, `c_return`, `c_exception` for selected native callables; not all native work. |
| 7 | Why doesn't a main-thread `sys.settrace` automatically trace a new worker? | It is thread-specific; configure the new thread or threading default. |
| 8 | Why is `threading.settrace_all_threads` not simple reversible setup? | Existing threads may have distinct hooks; one default cannot reconstruct them. |
| 9 | What is PEP 669's aim and when was `sys.monitoring` introduced? | Lower-impact CPython execution events using selective instrumentation; 3.12. |
| 10 | What is a tool ID and why must it be reserved? | An interpreter-scoped slot for a tool's configuration; avoid conflict with others. |
| 11 | Why are registering callbacks and setting masks separate? | A tool must select event delivery and provide the function that handles it. |
| 12 | Can local events mask globally enabled events? | No; local settings supplement global ones. |
| 13 | How do `CALL` and `PY_START` differ? | Caller-side operation versus callee-side execution start. |
| 14 | What is the difference between `PY_YIELD` and `PY_RETURN`? | Suspension versus normal completion; resumptions can occur after yields. |
| 15 | When is `DISABLE` useful and what does restart affect? | One-shot location evidence; restart affects disabled events for all tools. |
| 16 | Why must 3.13 cleanup explicitly clear masks and callbacks? | Releasing an ID alone does not clear them; newer 3.14 release semantics differ. |
| 17 | A 20 ms baseline becomes 32 ms with observation. What are overhead and slowdown? | 12 ms, 60% relative overhead, 1.6x; not a causal isolation of callback cost. |
| 18 | How can you prove cleanup and avoid leaking data? | Run a target afterward, verify unchanged counters and hook state, check masks/callbacks upon own slot reacquisition, and test fixed-schema redacted output. |

### AI-assisted verification requirements

Implement the independent exercises without AI-generated solutions first. If you later use an assistant for review, do not provide sensitive source, runtime state, secret values or production tracebacks. Ask it to identify assumptions, event signature errors, conflict behavior, exception paths and cleanup defects. Independently compare any suggestion with the actual versioned documentation and execute a negative test. Reject fabricated event sequences, unsupported version claims, and changes that silence warnings or skip important checks merely to pass. Verify a proposed optimization with equivalent output and raw measurements. Defend every callback and lifecycle decision without AI: what selects the event, what the payload means, which objects are retained, when cleanup occurs, and what happens if the callback raises. Reimplement one small observer from memory and demonstrate cleanup again.

## 18. Completion evidence and mastery gate

Use a learner-owned evidence record rather than altering the initial lesson. The following rubric is a suggested lesson-level standard; stage-wide governance remains in its own files. Do not mark completed merely because a lesson exists or an author ran examples.

| Competence | Required demonstration | Status |
|---|---|---|
| Tool selection and terminology | Explain five observation methods and choose least-invasive option for three cases | Not assessed |
| Trace/profile API | Execute D02–D05 and D03B; explain any unresolved legacy-opcode probe and independently predict call/exception and thread behavior | Not assessed |
| Monitoring API and lifecycle | Execute D06–D09; explain event masks, callback arguments, code identity, generator and branch behavior | Not assessed |
| Compatibility | Identify 3.13 versus 3.14 cleanup/branch differences and record actual runtime | Not assessed |
| Performance | Execute D10, calculate median/relative overhead and state at least three limitations | Not assessed |
| Practical lab | Run all nine test methods; record mutation failure and restored pass | Not assessed |
| Independent practice | Complete E1–E4 and defend tests, decisions and implementation without AI | Not assessed |
| Safety and evidence integrity | No raw secrets/frames in reports; no foreign tool ownership changes; cleanup verified | Not assessed |

For each competence, use 0 = not demonstrated, 1 = demonstrated with help or partial evidence, 2 = independently demonstrated and verified. Every applicable core competence must reach 2; a total score cannot compensate for an unsafe collection or false evidence. If an optional feature is absent, mark that experiment blocked or optional-not-run and explain the alternative; do not report unsupported execution as passed. Repeat failed work with a new test and independent explanation. A mandatory local monitoring capability unavailable on the selected runtime requires a suitable runtime or explicitly unresolved status.

### Evidence record template (fill in actual values)

```text
Lesson: 27.10
Interpreter implementation / version / build:
OS / architecture and execution flags:
Tool availability and ownership checks:
Demonstration files and exact commands:
Actual observations / expected vs observed:
Test results, failed mutation and restored result:
Raw benchmark samples / scope / limitations:
Cleanup verification and privacy review:
Independent exercise evidence and self-assessment:
Unresolved version/build rows and remediation:
```

Final independent defense: draw the global/local trace path and the interpreter/code-object monitoring path; explain a caught exception and generator suspension; select a minimal instrumentation strategy for a hot validation function; demonstrate a clean shutdown and state why the observations do not prove correctness or universal performance. The next lesson, `11-cpython-vs-language-guarantees-and-other-implementations.md`, formalizes the distinction between Python-language contracts, documented implementation behavior and release-specific observations. Carry your compatibility matrix and bounded observation evidence into the module's bytecode/runtime profiling project.
