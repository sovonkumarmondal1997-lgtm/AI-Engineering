# Frames, Call Stack and the Evaluation Loop

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C07-Advanced Python Language and Runtime Engineering/`  
**Module:** `27-CPython-Internals-and-Runtime-Behaviour/`  
**Subcategory:** `SC01-Compilation-Bytecode-and-Interpreter-Execution/`  
**Lesson:** 27.03 · Core conceptual; specialist implementation awareness · Category position 30/44 · Module position 03/17  
**Instructional runtime:** CPython 3.13; demonstrations captured on CPython 3.13.5, Linux x86-64.  
**Suggested study time:** 4–6 hours including independent exercises; standard library only.

## 1. Purpose, prerequisites and learning outcomes

In [27.01 — Source-to-Bytecode Pipeline](01-source-to-bytecode-pipeline.md), you learned how source becomes code objects. In [27.02 — Reading Bytecode with `dis`](02-reading-bytecode-with-dis.md), you learned how to inspect instructions and reason about their stack effects. This lesson answers the next question: **where does an executing function keep its state, and how does the interpreter move between functions?**

Imagine an inference service calls a preprocessing function, which calls a validator, which raises an exception. To locate the defect you need to distinguish the instruction that failed, the invocation that was executing it, the callers that led there, and the runtime data those invocations referenced. The same understanding explains how a suspended streaming generator resumes without restarting and why saving exceptions in a global diagnostic cache can retain large model-related objects.

### 1.1 Prerequisite diagnostic (without AI)

| Owner | Independent entry task |
|---|---|
| Computer Fundamentals — CPU, memory, operating systems | Draw the difference between a process address space, a thread's native call stack and Python's logical function calls. |
| Module 04 — Functions, Scope and Functional Programming | Explain argument binding, object sharing, LEGB scope and closure cells; predict the result of two calls to the same function. |
| Module 06 — Exceptions, Validation and Resource Management | Trace `try`, `except`, `finally`, and propagation through two functions. |
| Modules 12–13 — Iterators and Advanced Data Model | Explain `yield`, generator cleanup, object references and cycles. |
| Modules 19 and 21 — Concurrency and Performance | Explain why `await` need not block an OS thread, and distinguish profiling from benchmarking. |
| Module 09 — Testing and Systematic Debugging | Reproduce an error with a negative test; read a traceback from caller to failing function. |
| 26.01, 27.01–02 | Inspect a trusted function's `__code__`, `co_varnames` and actual disassembly; distinguish code from execution. |

Revisit the owner of any failed task. The following explanations assume familiarity with ordinary functions, errors and generators, not prior C programming or interpreter implementation.

### 1.2 Outcomes

After completing the demonstrations and independent tasks, you can:

1. Distinguish source, code object, function object, execution frame, Python-visible frame object and native stack frame.
2. Explain argument binding, local/global/builtin/free-variable access, frame creation, calls, return and exception unwinding.
3. Read `f_code`, `f_back`, `f_lineno`, `f_lasti`, `f_locals`, `f_globals` and `f_builtins` in a controlled program without leaking or changing live data.
4. Use `inspect.currentframe()`, `sys._getframe()` and bounded stack inspection with capability checks and cleanup.
5. Relate traceback nodes to the failing instruction and distinguish exception history from the active call chain.
6. Explain generator and coroutine creation, suspension, resumption, completion and cleanup.
7. Describe the CPython 3.13.5 evaluation loop and internal frame representation at a conceptual level, with explicit version boundaries.
8. Explain recursion, stack and heap resource implications, and why diagnostic references can prolong object lifetimes.
9. Build and test a minimal metadata-only error-path report, defend it independently and transfer the evidence to the module lab.

**Study sequence:** predict → draw → execute → compare → modify → test → explain without AI. Specialization/JIT implementation belongs to 27.07; debugger attachment to 27.09; tracing/monitoring implementation to 27.10; allocator mechanics to 27.05; portability and build matrices to 27.11–12. Do not implement a compiler, general-purpose interpreter or production debugger here.

## 2. The execution model: from reusable code to invocation state

### 2.1 Terminology

| Term | Meaning |
|---|---|
| Code block | An executable unit, such as a module body or function body. |
| Code object | Compiled instructions and associated static metadata; not a complete running function. |
| Function object | Callable that associates code with its defining environment, defaults and optional closure cells. |
| Invocation | One particular call to a callable with particular arguments. |
| Execution context | The state needed to execute a block and continue afterward, including bindings and control information. |
| Interpreter frame | Internal CPython state supporting execution of a block. |
| Python-visible frame object | Introspectable object exposing selected execution state through attributes. |
| Namespace | Association of names with objects; optimized local storage need not be an ordinary dictionary. |
| Evaluation stack | Temporary operand storage used by bytecode execution within a frame. |
| Call stack | Logical chain of active calls and their continuation points. |
| Native stack | Machine-level stack used by native code in an OS thread, not identical to the Python call chain. |
| Instruction location | Current or recorded bytecode position; maps to source through version-specific metadata. |
| Unwinding | Leaving execution contexts as control propagates, especially after an exception. |
| Suspension | Preserving resumable execution state while yielding control. |

### 2.2 One definition, several invocations

```text
                 source: def scale(x): return x * 2
                               |
                            compiler
                               v
                     reusable code object
                  instructions + static metadata
                               ^
                               |
                       function object
               globals / defaults / closure cells
                         /            \
                   scale(3)         scale(7)
                       |               |
                 invocation A     invocation B
                  local x -> 3     local x -> 7
                  operands ...     operands ...
                   return 6         return 14
```

The two calls can execute the same instructions while using different bindings. Calling a recursive function re-enters the same code with separate invocation state. Two different function objects can also share a code object (for example, closures produced from the same nested definition); the captured environment can differ. Neither function identity nor a code-object name uniquely identifies a particular invocation. Avoid using `id(frame)` as a durable request identifier: object identities can be reused after lifetime ends.

The conceptual distinction is broader than the implementation: Python defines how a block executes, not the memory layout CPython must choose. A native function may perform work without a corresponding new inspectable Python frame. Optimizations and other runtimes can represent control differently while preserving required behavior.

### 2.3 Environment and evidence workflow

Use a fresh, owned local scratch directory outside the curriculum tree. Save each complete demonstration as `d01.py`, `d02.py`, and so forth, and run it in a new Python process. Select a trusted CPython 3.13 executable, not a random downloaded binary. `python` below denotes your selected executable; on Windows use `py -3.13` if appropriate. No installation or network access is needed for the standard-library exercises.

```bash
python --version
python -c "import platform,sys,sysconfig; print(sys.implementation.name, platform.python_version(), platform.system(), platform.machine(), sysconfig.get_config_var('Py_GIL_DISABLED'))"
python d01.py
```

Record version, implementation, OS, architecture and build indicator; a different build may change observations. Do not dump environment variables, executable paths or full frame namespaces into a shared report. Run only the fixed synthetic examples. Keep call depth at most 16 for these exercises, traceback traversal at most 16 nodes, sample object allocation below 1 MiB, no real requests, no network or debugger attachment. Stop a demo that fails to finish within ten seconds (interrupt and terminate only your own scratch process). This is an operational time bound, not a security sandbox. Leave recursion and GC settings unchanged. Use context managers and `finally` cleanup. If frame support is missing, record the skipped observation and still reason from source and documented behavior; do not fabricate a result.

Use three evidence labels: **observed** (actually run in your named environment), **documented** (API or semantic contract), and **conceptual** (diagram/expected explanation). Outputs marked captured below are observations from one CPython build, not exact expectations for every build. Test stable semantics independently of offsets, addresses and timings.

## 3. Function invocation, arguments and return values

When the caller evaluates a call, Python evaluates the callable and argument expressions, checks the calling contract, and binds parameters for a Python function. Defaults belong to the function and are used when needed; argument objects are not automatically deep-copied. The callee runs its body with these bindings. Returning delivers an object to the caller; completion removes the active invocation from the normal call chain, not necessarily every reference to its execution state.

### Demonstration D01 — Code identity and call binding

```python
import inspect

RATE = 2

def calculate(units, *, rate=RATE):
    frame = inspect.currentframe()
    if frame is None:
        raise RuntimeError("frame inspection unavailable")
    try:
        return (units * rate, frame.f_code is calculate.__code__,
                frame.f_globals is calculate.__globals__,
                frame.f_locals["units"], frame.f_locals["rate"])
    finally:
        del frame

first = calculate(3)
second = calculate(7, rate=4)
assert first == (6, True, True, 3, 2)
assert second == (28, True, True, 7, 4)
print(first)
print(second)
try:
    calculate(3, 4)
except TypeError:
    print("invalid call: TypeError")
else:
    raise AssertionError("keyword-only contract was not enforced")
```

Captured output (CPython 3.13.5):

```text
(6, True, True, 3, 2)
(28, True, True, 7, 4)
invalid call: TypeError
```

The code identity and defining globals are shared; local `units` and `rate` are bound per invocation. The bad call violates the keyword-only signature before the ordinary function body runs. This is not evidence that every failed call allocates no internal frame: internal setup and failure cleanup are implementation details.

Object sharing matters: if a caller passes a list and the callee appends to it, both can observe the mutation. Rebinding the callee's local name does not rebind the caller's name. If you need isolation, design an explicit copy or immutable interface; do not assume a new frame copies all input objects.

## 4. Namespaces, local storage and closure cells

The compiler classifies names by the rules learned in 27.01 and Module 04. At runtime an ordinary function can read a parameter from optimized local storage, a captured variable through a closure cell, or a module global/builtin through the corresponding namespace. Local access does not mean searching the callers' dictionaries. A caller with a local named `factor` does not dynamically redefine the callee's global `factor`.

### Demonstration D02 — Static scope versus dynamic callers

```python
import inspect

factor = 10

def make_multiplier(factor):
    def multiply(value):
        frame = inspect.currentframe()
        if frame is None:
            raise RuntimeError("frame inspection unavailable")
        try:
            print("free vars:", frame.f_code.co_freevars)
            print("captured factor:", frame.f_locals["factor"])
            return factor * value
        finally:
            del frame
    return multiply

def use(fn):
    factor = 999
    return fn(4)

fn = make_multiplier(3)
assert use(fn) == 12
assert fn.__closure__[0].cell_contents == 3
assert fn.__globals__["factor"] == 10
print("module factor:", fn.__globals__["factor"])
```

Captured output (CPython 3.13.5):

```text
free vars: ('factor',)
captured factor: 3
module factor: 10
```

The inner function resolves its free variable through a cell that survives the outer call. The caller's local `factor` is irrelevant to lexical resolution. The saved closure is not the same as preserving the complete outer frame. An object reachable through a closure can still remain alive, so review closure retention separately from frame retention.

In CPython's optimized frames, ordinary local and cell bindings are implemented using indexed storage, allowing access without a general dictionary lookup for each local. Names in `co_varnames`, `co_cellvars` and `co_freevars` describe compiler decisions, not the current contents of every slot. Unassigned locals may not have a value at a particular instruction. A missing local binding can raise `UnboundLocalError`; the existence of a name in `co_varnames` does not prove it is initialized. Use normal parameters and explicit dependency injection for application behavior instead of reading other frames' namespaces.

## 5. Logical call stack, native stack and evaluation stack

### 5.1 Call stack trace

```text
                   current executing call
                  +---------------------+
                  | inner(value=3)      | -- returns 6
                  +---------------------+
                             | f_back (visible caller)
                  +---------------------+
                  | outer(value=3)      | -- awaiting inner result
                  +---------------------+
                             |
                  +---------------------+
                  | module execution    |
                  +---------------------+
```

Calls conceptually push a new execution context; returns resume the caller at the appropriate continuation. A call stack is LIFO for ordinary synchronous nested calls. The OS thread's native stack serves native machine code; CPython may run many Python frames within one native interpreter invocation. A Python frame is not a new thread or a process. A frame chain is also not a distributed request trace: remote calls, queues, and suspended tasks require separate context propagation.

### Demonstration D03 — Inspect active callers with a bounded walk

```python
import inspect
import sys

def inner():
    frame = inspect.currentframe()
    if frame is None:
        raise RuntimeError("frame inspection unavailable")
    try:
        names = []
        while frame is not None and len(names) < 3:
            names.append(frame.f_code.co_name)
            frame = frame.f_back
        return names
    finally:
        del frame

def outer():
    return inner()

assert outer()[:2] == ["inner", "outer"]
print(outer())

def probe():
    getframe = getattr(sys, "_getframe", None)
    if getframe is None:
        return "unavailable"
    caller = getframe(1)
    try:
        return caller.f_code.co_name
    finally:
        del caller

def invoke():
    return probe()

assert invoke() == "invoke"
print("depth 1:", invoke())
```

Captured output (CPython 3.13.5):

```text
['inner', 'outer', '<module>']
depth 1: invoke
```

The list contains only names, not frame objects. `f_back` points outward from the current frame; it is not a list of previously completed calls. Each reassignment during traversal releases the previous local reference. The `finally` block also removes the last reference even if inspection fails. The exact outermost name depends on execution context (script, test runner, REPL).

### 5.2 Evaluation-stack trace

For `return (a + b) * c`, a conceptual operand stack might evolve as follows (bottom at left; values rather than actual memory addresses):

| Semantic step | Operand stack | Height |
|---|---|---:|
| Entry | `[]` | 0 |
| Load a=2 | `[2]` | 1 |
| Load b=3 | `[2, 3]` | 2 |
| Add | `[5]` | 1 |
| Load c=4 | `[5, 4]` | 2 |
| Multiply | `[20]` | 1 |
| Return | `[]` (result to caller) | 0 |

Maximum modeled height = 2. This is not a literal instruction listing. A compiler can combine loads or use internal sentinels and specialized instructions. The actual evaluation stack is an interpreter-private structure; public frame attributes do not expose a live operand-stack list.

### Demonstration D04 — Correlate instructions with code metadata

```python
import dis

def compute(a, b, c):
    return (a + b) * c

assert compute(2, 3, 4) == 20
print("co_stacksize:", compute.__code__.co_stacksize)
for op in dis.get_instructions(compute):
    effect = dis.stack_effect(op.opcode) if op.arg is None else dis.stack_effect(op.opcode, op.arg)
    print(op.offset, op.opname, op.argrepr, "effect", effect)
```

Captured output (CPython 3.13.5):

```text
co_stacksize: 2
0 RESUME  effect 0
2 LOAD_FAST_LOAD_FAST a, b effect 2
4 BINARY_OP + effect -1
8 LOAD_FAST c effect 1
10 BINARY_OP * effect -1
14 RETURN_VALUE  effect -1
```

`co_stacksize` is the compiler's stack-space requirement for the code, not total bytes of frame memory. The `dis` effects describe net operand changes; they do not reveal concrete runtime values. For branches the jump path matters, and exception handling has additional restoration rules. Never use a straight-line accumulation as a verifier of arbitrary bytecode. See 27.02 for branch analysis.

## 6. Inside CPython 3.13.5: internal and visible frames

### 6.1 Why the distinction exists

Creating a full Python-visible object for every execution context would impose costs even when nobody inspects it. CPython's modern design separates the execution data needed by the interpreter from the object that exposes parts of it to Python. The visible object can be created as needed. This is one reason the logical frame count does not directly tell you the number of visible heap frame objects allocated. The public object may outlive the active call when retained by another object.

For the **v3.13.5** source tag, examine `Include/internal/pycore_frame.h`. At the appropriate conceptual level:

```text
internal interpreter frame (_PyInterpreterFrame)
  + execution reference / function reference
  + previous interpreter-frame relationship
  + global and builtin namespace references
  + local namespace support
  + instruction pointer and stack position
  + return continuation information / ownership
  + localsplus storage (bindings/cells and temporary operands)
  + optional associated visible frame object
                 ^
                 | f_frame relationship (internal)
  visible frame object (PyFrameObject)
  + Python-level f_back, f_code, f_locals, f_lineno, ...
  + tracing-related state
```

The diagram combines internal concepts and public attributes; it is **not** a binary layout, memory-offset diagram, C ABI contract or complete list of fields. Public attributes can be derived from underlying data rather than stored as named C members. The internal `previous` chain may include implementation bookkeeping that is not a separate Python-level caller. Some frame state can be owned by a thread, a generator/coroutine, or an escaped frame object; internal entry frames also exist. Ownership and references must be managed so that a visible frame remains valid even when a call has finished.

CPython 3.11 introduced substantial frame and call-path changes: reduced overhead for ordinary calls, lazy frame-object creation and interpreter-loop handling of many Python-to-Python calls without recursive native evaluator calls. Do not extrapolate the exact 3.13 structure to 3.10, 3.11, 3.14 or free-threaded builds. C extensions can still consume native stack and may re-enter Python. Not every call is a Python function: `len` on a built-in list normally does its work natively on CPython and does not imply a new Python body frame for `len`.

### 6.2 Execution context beyond the frame

The running thread has interpreter-related state, such as which frame is current and error/recursion bookkeeping. Interpreter-wide configuration and objects, thread state and per-invocation state are different layers. Frames do not own all process resources; multiple calls in one interpreter can share objects and namespaces. Concurrency, thread state and GIL variants are owned by 27.06; don't infer thread safety from the frame diagram.

## 7. The evaluation loop: fetching, dispatching and continuing

The evaluator runs instructions, acts on object references and maintains the execution state required for the next operation. A useful engineering model is:

```text
enter or resume a frame
       |
 establish current frame, instruction and operand positions
       |
       v
 fetch/decode instruction --> dispatch appropriate implementation
       ^                              |
       |                  +-----------+--------------+
       |                  |           |              |
       |               ordinary      call          error
       |               operation      |              |
       |                  |           v              v
       |              advance/      callee       handler lookup
       |              branch          |              |
       |                  |        return       handle or unwind
       +------------------+-----------+--------------+
                                      |
                           yield / await / final return
                                      |
                           suspend or leave frame
```

This flow is conceptual: the loop can use generated instruction handlers, computed-goto dispatch or another dispatch path depending on build. Calls, returns, exceptions and suspension transfer control differently. Native machine instructions implement the virtual-machine behavior; CPython bytecode is not a CPU instruction set.

### 7.1 Guided source investigation (read-only)

Use the tag `v3.13.5`, not the evolving main branch. In a browser, open the CPython source at `https://github.com/python/cpython/tree/v3.13.5` and follow these paths. If unavailable, do not install an unknown source mirror; record a missing source-reading activity.

| Path / search term | Investigation question |
|---|---|
| `Python/ceval.c` — `_PyEval_EvalFrameDefault` | Where is the current frame established? Where are the next instruction and stack pointer obtained? |
| `Python/ceval.c` — `resume_frame`, `DISPATCH`, `generated_cases.c.h` | How does the evaluator continue after resumption? Where are handlers selected? |
| `Include/internal/pycore_frame.h` — `_PyInterpreterFrame`, `_PyFrame_Stackbase` | Where do execution state and operand storage meet? |
| `Python/bytecodes.c` — `RETURN_VALUE`, `YIELD_VALUE` | How does the instruction definition distinguish a return from suspension? |

Do not compile CPython or edit these files. Write a five-sentence explanation connecting the source terms to the conceptual diagram. C pointer arithmetic and instruction generator details are specialist follow-up, not mandatory implementation work.

The tagged evaluator saves current frame relationships in thread state, obtains instruction/stack positions and dispatches generated handlers. A normal operation updates state and proceeds; a jump changes the instruction position. A Python-call handler can switch to callee execution; return restores a continuation and delivers a result. Error paths check for handlers and can unwind. Instrumented events may require synchronizing cached execution information with frame state. This explains why simply reading `f_lasti` is not equivalent to observing every instruction in real time. In the tagged source, the return handler (`_POP_FRAME`, used by `RETURN_VALUE`) detaches the completed frame before clearing it, then places the returned value onto the caller’s operand stack. `YIELD_VALUE` instead records a suspended state and switches back to the resumer without discarding the resumable data. On errors, `ceval.c` uses exception-handler metadata to restore the operand depth and either resume at a handler or leave the frame. These are implementation details for this tag, not portable bytecode recipes.

### 7.2 Illustration: what the evaluator is not

```text
conceptual pseudocode, NOT the CPython C implementation
while a frame is runnable:
    select its next operation
    execute that operation using its operands and namespace
    if a Python call transfers control: continue in callee
    if an error occurs: find handler or unwind
    if execution suspends: save resumable state and return control
    if it completes: return result or propagate error
```

Actual CPython has specialization, refcount operations, exception bookkeeping, interpreter hooks, native calls and other mechanisms omitted above. Do not write a simulator that treats each source line as one instruction. File 27.07 expands adaptive execution and optional JIT mechanisms; here the essential point is how a frame relates to evaluation.

## 8. Frame inspection APIs and version-aware namespaces

### 8.1 Public inspection surface

| API / attribute | Use | Limitation or risk |
|---|---|---|
| `inspect.currentframe()` | Obtain the caller's visible frame, or `None` when not supported. | Materialization and retention; not universally supported. |
| `sys._getframe([depth])` (optional positional depth) | Get current frame or an outer frame by depth. | CPython-specific, missing on some implementations; excessive depth raises `ValueError`; auditing may reject access. |
| `frame.f_code` | Code identity and metadata (`co_name`, `co_qualname`, `co_filename`). | Paths and names can be sensitive; code does not contain live arguments. |
| `frame.f_back` | Immediate outer visible frame or `None`. | Not a historical log or complete async task ancestry. |
| `frame.f_lineno`, `frame.f_lasti` | Source-line and instruction-location information. | Not a wall-clock time, instruction counter or stable cross-version position. |
| `frame.f_locals` | View of local bindings. | Sensitive data, references and (3.13 optimized scopes) write-through behavior. |
| `frame.f_globals`, `frame.f_builtins` | Global and builtin namespace mappings. | Do not modify or serialize. |
| `inspect.getframeinfo(frame, context=0)` | Source position and function metadata. | Can consult source information; full paths may be sensitive. |
| `inspect.stack(context=0)` / `getouterframes` | Convenience list of `FrameInfo` records. | Walks the stack and retains actual frame references; avoid in hot paths. |
| `frame.clear()` | Clear references in a finished frame when specifically justified. | Destructive; executing/suspended frames cannot be cleared on 3.13; not a substitute for normal resource cleanup. |

For all activities use only your own process and trusted fixed code. Prefer capturing a few necessary primitive fields. Frame object inspection is not an access-control boundary; never give a caller an arbitrary frame-inspection endpoint. Do not write to `f_locals`, change `f_lineno`, install trace hooks or attach to other processes in this lesson. Those operations can modify behavior and expose confidential data.

### Demonstration D05 — Snapshot versus live view (Python 3.13)

```python
import inspect
import sys

def observe():
    value = 10
    before = locals()
    frame = inspect.currentframe()
    if frame is None:
        raise RuntimeError("frame inspection unavailable")
    view = after = None
    try:
        view = frame.f_locals
        value = 20
        after = locals()
        print("before / after / view:", before["value"], after["value"], view["value"])
        print("distinct snapshots:", before is not after)
        print("view type:", type(view).__name__)
        assert (before["value"], after["value"], view["value"]) == (10, 20, 20)
        assert before is not after
    finally:
        # The snapshot can itself hold frame and proxy references.
        del after, view, frame

if sys.version_info[:2] == (3, 13) and sys.implementation.name == "cpython":
    observe()
else:
    print("3.13-specific observation skipped")
```

Captured output (CPython 3.13.5):

```text
before / after / view: 10 20 20
distinct snapshots: True
view type: FrameLocalsProxy
```

PEP 667 establishes the Python 3.13 distinction: for optimized scopes such as ordinary functions, separate calls to `locals()` produce shallow snapshots of bindings, while `frame.f_locals` is a live write-through proxy. The experiment only reads the proxy. A snapshot is not a deep copy: mutable referenced objects can still change, and the snapshot can retain them. Module/class scopes have different behavior because their namespace mappings are used directly. Older Python versions had more complicated synchronization behavior; do not rely on writes to `locals()` or frame mappings to implement application functionality. Avoid storing either a snapshot of the complete namespace or a proxy beyond the diagnostic scope.

### 8.2 Inspection design decision

Suppose a request handler needs a correlation ID. Bad design: walk callers to find a local called `request_id`. Good design: pass a validated request context explicitly, or use a documented context propagation mechanism from the earlier concurrency modules. Stack structure changes with decorators, refactoring, native calls and scheduling; diagnostics must not become hidden business dependencies.

Use `sys._getframe` for targeted, specialized local inspection, not generic portable application logic. A capability check only establishes that the attribute exists, not that an operation will succeed or that every environment has the same frame behavior. If a probe is rejected by an audit policy, stop and record the limitation instead of weakening the policy.

## 9. Exceptions, traceback relationships and stack unwinding

### 9.1 Normal return versus exception propagation

```text
normal:     handle -> validate -> return value -> handle continues
exception:  handle -> validate -> raise ValueError
                                      |
                                      v
                              search for handler
                              run necessary cleanup
                                      |
                         unwind validate if unhandled there
                                      |
                         handle catches or propagates further
```

An exception can be handled in the same frame; unwinding across calls occurs when the current context has no applicable handler and propagation proceeds outward. `finally` blocks and context-manager exits execute according to language rules. Cleanup itself can raise or a context manager may suppress an exception, so an exception path is not always the simple reverse of successful calls. A `return` in a `finally` block can hide an error: avoid this pattern.

A traceback describes the recorded exception path, not the currently running chain. For ordinary propagated exceptions caught by a handler, the traceback begins at the outermost recorded frame and `tb_next` moves inward toward the failure. A traceback references a frame (`tb_frame`) and its recorded instruction and source positions (`tb_lasti`, `tb_lineno`). The frame's current `f_lineno` may have advanced, especially in the handler; use the traceback's recorded position for the failure site. Re-raising and chaining exceptions can add history; don't reconstruct a full distributed event timeline from the links.

### Demonstration D06 — Trace a controlled failure

```python
import traceback

cleanup = []

def decode(count):
    try:
        return 12 // count
    finally:
        cleanup.append("decode cleanup")

def prepare(count):
    return decode(count)

def handle(count):
    try:
        return prepare(count)
    except ZeroDivisionError as error:
        tb = error.__traceback__
        names = []
        try:
            while tb is not None and len(names) < 16:
                names.append(tb.tb_frame.f_code.co_name)
                tb = tb.tb_next
            summary = traceback.extract_tb(error.__traceback__, limit=16)
            assert [item.name for item in summary] == names
            print("traceback names:", names)
            return names
        finally:
            del tb

assert handle(3) == 4
assert handle(0) == ["handle", "prepare", "decode"]
assert cleanup == ["decode cleanup", "decode cleanup"]
print("cleanup:", cleanup)
```

Captured output (CPython 3.13.5):

```text
traceback names: ['handle', 'prepare', 'decode']
cleanup: ['decode cleanup', 'decode cleanup']
```

`decode` and `prepare` are no longer active ordinary calls when the handler executes. Their frames remain inspectable via the exception. The traceback names are collected outer-to-inner; in D03 the active stack was walked inner-to-outer. `traceback.extract_tb` produces a summary rather than a list of live frame objects, but it can include file paths and source snippets. The example emits only names. An error message can itself carry secrets; simply converting an exception to `str` is not a privacy policy.

### 9.2 From a failure to a bytecode location

Use `dis.Bytecode.from_traceback(tb)` locally on a synthetic traceback (see 27.02). It identifies the innermost traceback's failing instruction for inspection. Match the traceback's code object and recorded offset rather than guessing from the function name or `f_lineno` of a frame now running cleanup. Instructions and location mappings vary between versions; there may be multiple operations on a line. The disassembly shows an operation, not all actual operands, request data or complete event history. Capture evidence locally, not to a shared log endpoint.

### 9.3 Exception handling workflow

1. Reproduce the failure with a minimal synthetic input. Record the interpreter and test command.
2. Classify the exception and find the last relevant application frame (not merely the deepest library call).
3. Read the source contract, identify the failing operation and expected invariant.
4. Inspect only approved metadata; use a debugger only later and only with authorization.
5. Add a negative regression test, fix the root cause and verify the successful path.
6. Remove temporary diagnostics and retain a redacted summary, not a live exception object.

## 10. Generator frames and suspension

A generator function call produces a generator object. Its body begins when driven, and `yield` transfers a value to the consumer without completing the generator. Local bindings and the continuation survive until the next resume or cleanup. A suspended generator is not a normal active frame at the top of the caller's stack. It retains enough execution state to continue, and can retain referenced data as a consequence.

```text
created -- next/send --> running -- yield --> suspended
                           ^                     |
                           +------ resume -------+
                           |
                           +-- return/error/close --> closed
```

This is a logical state diagram; closing a created or suspended generator also terminates it when appropriate, and errors in cleanup can propagate. Inspect `inspect.getgeneratorstate(g)` for the high-level state and `g.gi_frame` for a CPython frame when available. `gi_code` describes compiled code; `gi_yieldfrom` can identify delegation while active. A generator may not be resumed while already executing. Do not infer an enduring caller link from a suspended frame.

### Demonstration D07 — Observe suspension, resumption and cleanup

```python
import inspect

cleanup = []

def stream():
    index = 1
    try:
        yield index
        index += 1
        yield index
    finally:
        cleanup.append("closed")

g = stream()
try:
    print(inspect.getgeneratorstate(g))
    assert next(g) == 1
    print(inspect.getgeneratorstate(g), g.gi_frame.f_locals["index"])
    assert next(g) == 2
    print(inspect.getgeneratorstate(g), g.gi_frame.f_locals["index"])
finally:
    g.close()
assert inspect.getgeneratorstate(g) == inspect.GEN_CLOSED
assert cleanup == ["closed"]
print(inspect.getgeneratorstate(g), g.gi_frame is None, cleanup)
```

Captured output (CPython 3.13.5):

```text
GEN_CREATED
GEN_SUSPENDED 1
GEN_SUSPENDED 2
GEN_CLOSED True ['closed']
```

The second iteration resumes after the first `yield`, so `index` advances to 2. `close()` triggers cleanup in this suspended example. A generator that owns an open resource should be managed explicitly; do not rely on prompt garbage collection to release it. In production streaming pipelines, a slow consumer can cause generator-held buffers and other resources to remain live. Use bounded buffers and context-managed resource ownership rather than clearing frames.

## 11. Coroutine frames, await and task scheduling

Calling an `async def` function that is a coroutine function returns a coroutine object. Its body runs when driven by an awaiter or a scheduler. `await` may suspend if the awaited operation is not ready; an already-ready awaitable need not yield control. In `asyncio`, a Task drives a coroutine and arranges resumption. The event loop can run other work while the first coroutine waits. Suspension is not a separate OS thread, and one task's suspended coroutine chain is not identical to the active synchronous call stack of the event-loop thread.

### Demonstration D08 — Deterministic coroutine suspension (no network)

```python
import asyncio
import inspect

async def worker(started, release):
    phase = "waiting"
    started.set()
    await release.wait()
    return phase + ":done"

async def main():
    started = asyncio.Event()
    release = asyncio.Event()
    coro = worker(started, release)
    print(inspect.getcoroutinestate(coro))
    task = asyncio.create_task(coro)
    try:
        await asyncio.wait_for(started.wait(), timeout=2)
        state = inspect.getcoroutinestate(coro)
        print(state, coro.cr_frame.f_locals["phase"])
        assert state == inspect.CORO_SUSPENDED
        release.set()
        result = await asyncio.wait_for(task, timeout=2)
        assert result == "waiting:done"
        print(result, inspect.getcoroutinestate(coro), coro.cr_frame is None)
    finally:
        if not task.done():
            task.cancel()
        await asyncio.gather(task, return_exceptions=True)

asyncio.run(main())
```

Captured output (CPython 3.13.5):

```text
CORO_CREATED
CORO_SUSPENDED waiting
waiting:done CORO_CLOSED True
```

The `started` event signals the worker has reached its waiting region. With the ordinary event-loop scheduling here, it cannot finish until `release` is set. Unlike a timing-based sleep guess, the event handshake makes the desired suspended observation reproducible. `cr_frame` exposes retained execution state on this build. `cr_await` can reveal an awaited object, but following arbitrary chains may expose sensitive state and is not necessary here. On cancellation, code should use `finally` to release resources; the exercise cancels and joins an unfinished task. Do not manually drive a coroutine already owned by a Task. Do not use `asyncio.run()` from a thread with an already-running event loop; save the script and run it as a fresh process.

For an AI streaming response, awaiting a token source may suspend while state stays resident. A request deadline, cancellation propagation and bounded queues belong to service architecture; frame inspection helps explain retention, not implement those policies.

## 12. Recursion and execution limits

Recursive calls reuse the function definition but normally need distinct logical invocation state. A base case and progress toward it are required. For `sum_down(4)`, calls with 4, 3, 2, 1 and 0 coexist before returns unwind: five invocations of that function, plus callers. The function performs O(n) additions and uses O(n) logical call depth for a nonnegative integer n; this is not an exact byte count or an account of arbitrary-precision integer costs for very large n.

### Demonstration D09 — Bounded recursion versus iteration

```python
import sys

entered = []
returned = []

def sum_down(n):
    entered.append(n)
    result = 0 if n == 0 else n + sum_down(n - 1)
    returned.append(n)
    return result

def total(n):
    if type(n) is not int or not 0 <= n <= 8:
        raise ValueError("expected integer 0..8")
    return sum_down(n)

assert total(4) == sum(range(5)) == 10
assert entered == [4, 3, 2, 1, 0]
assert returned == [0, 1, 2, 3, 4]
print("entered:", entered, "returned:", returned)
print("recursion limit:", sys.getrecursionlimit())
for bad in (-1, 9, True):
    try:
        total(bad)
    except ValueError:
        continue
    raise AssertionError("invalid recursion input accepted")
```

Captured output (CPython 3.13.5):

```text
entered: [4, 3, 2, 1, 0] returned: [0, 1, 2, 3, 4]
recursion limit: 1000
```

The small example checks both order and outcome; instrumentation lists add their own O(n) memory, independent of the logical recursion depth. An iterative loop can keep O(1) auxiliary scalar variables in this example. Python does not promise tail-call elimination. `sys.getrecursionlimit()` reports a safeguard, not a maximum safe business input size or available memory measurement; surrounding calls and native code affect the safe execution boundary. Do not raise `sys.setrecursionlimit()` or try to crash the interpreter. `RecursionError` may be raised before the anticipated count; redesign deep traversals using explicit bounded stacks when appropriate. Formal complexity and graph traversal algorithms belong to the DSA stage.

## 13. Frame lifetime, memory retention and safe diagnostics

### 13.1 Active execution is not object lifetime

```text
retained diagnostic object (e.g., exception)
    -> traceback -> frame -> local references -> data objects
                         -> globals / code / possible caller relationship

release the diagnostic reference -> objects may become collectible
                                  if no other references remain
```

A saved frame can keep a large graph reachable, even after its function returns. A local variable holding its own frame can create a cycle. CPython generally combines reference management with cyclic GC, but release of a reference is not a guarantee that RSS falls, and other implementations may collect at different times. A frame object may be small while indirectly retaining a substantial payload. `sys.getsizeof(frame)` does not count its full reachable graph. Never estimate leak size by multiplying a frame's shallow size alone.

### Demonstration D10 — Controlled retention using a weak reference

```python
import gc
import inspect
import weakref

class Payload:
    def __init__(self):
        self.data = bytearray(64 * 1024)

def retain():
    payload = Payload()
    frame = inspect.currentframe()
    if frame is None:
        raise RuntimeError("frame inspection unavailable")
    try:
        return frame, weakref.ref(payload)
    finally:
        del frame

saved, ref = retain()
try:
    gc.collect()
    assert ref() is not None
    print("retained payload alive:", ref() is not None)
finally:
    del saved
# Explicit collection in this small owned process, not a production policy.
gc.collect()
assert ref() is None
print("after releasing frame:", ref() is not None)
```

Captured output (CPython 3.13.5):

```text
retained payload alive: True
after releasing frame: False
```

Here the returned frame retains `payload`. The weak reference does not keep the payload alive; no other intended strong reference remains after releasing `saved`. This verifies reachability in a controlled specimen, not general leak detection or physical memory release. The allocated bytearray has 65,536 data bytes, plus object overhead; no large allocation or GC setting change is necessary. `gc.collect()` can pause execution and is not a recommendation for every request. Never run indiscriminate frame-clearing or collection loops in production.

### 13.2 Cleanup and retention policy

Prefer normal control flow and no retained frames. Delete transient frame references in `finally`, and also release frame lists, proxies, traceback references and exception objects if saved. If keeping an error for later rendering, consider a `TracebackException` with `capture_locals=False` when appropriate; it avoids retaining live traceback objects but can still contain source paths and sensitive exception text. Apply redaction and retention limits before sharing. `traceback.clear_frames(tb)` or `frame.clear()` may be appropriate only for specifically owned, completed diagnostic state; they can change what subsequent inspection reveals and clearing a suspended or executing frame is rejected on CPython 3.13. Do not call them as a blanket leak fix or close generators by destroying frame state. Release resources using the original owner and explicit cleanup.

If a stack is d frames deep, collecting all frame names requires O(d) traversal time and O(d) result space (plus text storage); a cap k makes the visit count at most min(d,k). Frame materialization may add overhead. Traversing locals adds work and potentially retains much more data than d alone suggests. `inspect.stack()` may also fetch source context unless disabled; a small manual walk is often simpler for a narrowly scoped diagnostic. For normal application code, explicit structured metadata is preferable to stack inspection.

## 14. Performance and runtime instrumentation relationships

A function call entails argument handling, execution setup and continuation management; some operations are optimized by CPython. `inspect.currentframe()` can cause a visible frame object to be materialized, and accessing locals may allocate additional objects or create a proxy. Capturing a whole stack can require traversing multiple calls. Tracing and monitoring introduce observation work; an instrumented run is not identical to an uninstrumented run.

### Demonstration D11 — Measure a small inspection workload

```python
import inspect
import statistics
import timeit

def plain(value):
    return value + 1

def observed(value):
    frame = inspect.currentframe()
    if frame is None:
        raise RuntimeError("frame inspection unavailable")
    try:
        _ = frame.f_code.co_name
        return value + 1
    finally:
        del frame

assert plain(2) == observed(2) == 3
for _ in range(200):
    plain(2)
    observed(2)
for name, fn in (("plain", plain), ("observed", observed)):
    runs = timeit.repeat(lambda: fn(2), repeat=5, number=2000)
    print(name, "microseconds/call:", [round(s * 1e6 / 2000, 3) for s in runs],
          "median:", round(statistics.median(runs) * 1e6 / 2000, 3))
```

Captured output (CPython 3.13.5):

```text
plain microseconds/call: [0.038, 0.037, 0.285, 0.105, 0.073] median: 0.073
observed microseconds/call: [0.658, 0.208, 0.344, 0.204, 0.414] median: 0.344
```

Each repeat times 2,000 invocations; elapsed seconds × 1,000,000 ÷ 2,000 yields microseconds per call. The measurement includes lambda and function calls, attribute inspection and cleanup; it is not a measurement of isolated frame allocation. `timeit` disables cyclic GC during timed loops by default and restores its earlier state. Short runs, ordering, scheduler noise, warm-up, GC, build and CPU can affect results. Compare distributions with equivalent application outputs, repeat in fresh processes and record configuration. Do not generalize a ratio from this small example into an SLA or claim a universal runtime speedup.

Use regular profiling to identify expensive call paths, `dis` to investigate compiled operations, and bounded stack/traceback metadata to investigate specific failures. `sys.settrace`, profiling hooks and `sys.monitoring` observe selected events rather than turning the operand stack into a public list. Monitoring availability and overhead depend on runtime; trace hooks may affect dispatch and optimization. File 27.10 owns safe hook registration, event selection, restoration and measurements. Do not register hooks here. A profiler call event can be a different observation than a visible Python frame or an OS stack sample; no single tool provides complete causality for asynchronous/distributed workloads.

## 15. Guided practical lab — Metadata-only model loader failure report

**Difficulty:** intermediate. **Objective:** isolate a controlled failing call path without recording model data or retaining frames. **Prerequisites:** D03, D06, D10, earlier exception and unit-test lessons. **Environment:** CPython 3.13, any supported local desktop/server OS with standard library; no GPU, external model files, packages, cloud credentials or paid services. The author-tested platform is Linux x86-64. Use a disposable directory and fresh process.

### 15.1 Contract and architecture

Synthetic model-loader accepts an integer batch size from 1 through 8 (bool excluded). On success return the computed number of items (twice the size). On invalid input raise a specific domain exception from a validator, catch that specific error at the boundary, and return a record with an error category and bounded function names only. Unexpected errors must propagate. Do not log the input or exception text; names are trusted fixed local code identifiers. A returned report is JSON-compatible, contains no frames, tracebacks or exception objects, and is at most eight frame-name entries. Validate the traversal limit before walking. This is a local engineering specimen, not a general-purpose redaction library or public diagnostic service.

```text
report(batch_size) -> load(batch_size) -> validate(batch_size)
     |                     |                    |
     |             compute if valid             raise InvalidBatch
     |<------------- normal return              |
     +-- catch InvalidBatch -> bounded traceback names -> plain JSON record
```

### 15.2 Implementation (save as `frame_report.py`)

```python
import json

class InvalidBatch(ValueError):
    pass

def validate(batch_size):
    if type(batch_size) is not int or not 1 <= batch_size <= 8:
        raise InvalidBatch("batch size must be an integer from 1 to 8")

def load(batch_size):
    validate(batch_size)
    return batch_size * 2

def traceback_names(tb, *, limit=8):
    if type(limit) is not int or not 1 <= limit <= 8:
        raise ValueError("limit must be an integer from 1 to 8")
    names = []
    try:
        while tb is not None and len(names) < limit:
            names.append(tb.tb_frame.f_code.co_name)
            tb = tb.tb_next
        return {"frames": names, "truncated": tb is not None}
    finally:
        del tb

def report(batch_size):
    try:
        items = load(batch_size)
    except InvalidBatch as error:
        metadata = traceback_names(error.__traceback__)
        return {"status": "error", "kind": "InvalidBatch", **metadata}
    return {"status": "ok", "items": items}

if __name__ == "__main__":
    for value in (1, 8, 0, True):
        print(json.dumps(report(value), sort_keys=True))
```

### 15.3 Verification (save as `test_frame_report.py`)

```python
import json
import unittest
from unittest.mock import patch

from frame_report import report, traceback_names

class ReportTests(unittest.TestCase):
    def test_success_boundaries(self):
        for value, expected in ((1, 2), (4, 8), (8, 16)):
            self.assertEqual(report(value), {"status": "ok", "items": expected})

    def test_invalid_inputs(self):
        for value in (0, 9, -1, True, 1.5, "synthetic-token", None):
            with self.subTest(value_type=type(value).__name__):
                result = report(value)
                self.assertEqual(result, {"status": "error", "kind": "InvalidBatch",
                                          "frames": ["report", "load", "validate"],
                                          "truncated": False})
                self.assertNotIn("synthetic-token", json.dumps(result))

    def test_limits(self):
        self.assertEqual(traceback_names(None), {"frames": [], "truncated": False})
        for bad in (0, 9, True, "2"):
            with self.assertRaises(ValueError):
                traceback_names(None, limit=bad)
        def leaf():
            raise ValueError("fixed")
        try:
            leaf()
        except ValueError as error:
            self.assertEqual(traceback_names(error.__traceback__, limit=1),
                             {"frames": ["test_limits"], "truncated": True})
            self.assertEqual(traceback_names(error.__traceback__, limit=2),
                             {"frames": ["test_limits", "leaf"], "truncated": False})

    def test_unexpected_error_propagates(self):
        with patch("frame_report.load", side_effect=RuntimeError("fixed")):
            with self.assertRaises(RuntimeError):
                report(2)

if __name__ == "__main__":
    unittest.main()
```

Run:

```bash
python frame_report.py
python -m unittest -v test_frame_report
```

Captured CLI output:

```text
{"items": 2, "status": "ok"}
{"items": 16, "status": "ok"}
{"frames": ["report", "load", "validate"], "kind": "InvalidBatch", "status": "error", "truncated": false}
{"frames": ["report", "load", "validate"], "kind": "InvalidBatch", "status": "error", "truncated": false}
```

Captured test output:

```text
test_invalid_inputs (test_frame_report.ReportTests.test_invalid_inputs) ... ok
test_limits (test_frame_report.ReportTests.test_limits) ... ok
test_success_boundaries (test_frame_report.ReportTests.test_success_boundaries) ... ok
test_unexpected_error_propagates (test_frame_report.ReportTests.test_unexpected_error_propagates) ... ok

----------------------------------------------------------------------
Ran 4 tests in 0.001s

OK
```

The contract validates both normal boundaries (1 and 8) and rejects 0, 9, bool and other wrong types. The `test_limits` case distinguishes exactly-at-cap from truncation. `report` handles a known domain failure without claiming all failures are invalid inputs; the injected unexpected error tests that boundary. Unit tests are not a security audit, and the mock validates only the exception contract. Keep diagnostic scope local: even function names can disclose proprietary implementation details in real services.

### 15.4 Guided modification and acceptance

1. Draw the active call chain during `validate`, then the traceback chain after the handler catches the error. Explain why their order differs.
2. Temporarily change the allowed upper bound from 8 to 7 in your scratch copy, run tests and record the failing boundary case. Restore the original and require all tests pass. Never weaken the test to match the defect.
3. Add a trusted wrapper function between `load` and `validate` as an independent modification; before running, predict how the traceback path changes. Adjust only the expected path justified by the intentional design change, not the validity tests.
4. Measure the number of visited nodes at limit=1 and limit=8 using the existing fixture; report the complexity bound, not a universal performance claim. Stop after 8 nodes; no recursion or uncontrolled workload.
5. Deliver the two scratch files, environment row, captured outputs, mutation failure and restored test result, path diagram and a paragraph explaining what is deliberately excluded. Do not store real traces or alter curriculum files.

Acceptance requires all four supplied methods pass, both endpoint cases pass, truncated status agrees with the actual remaining nodes, invalid limit is rejected, unexpected failure propagates, output is serializable, no raw input or frame references are returned, and a deliberately introduced boundary defect is detected then removed. Learner must reproduce and explain independently; copying the author output is not evidence.

## 16. Independent exercises (no complete solutions)

Common setup: use the same local CPython 3.13 environment and ten-second per-process stopping policy as §2.3. Use standard library only, fixed synthetic inputs, depth at most 16 and no production diagnostics or external processes. Write your own scratch code and tests; don't add files to the curriculum tree. Save the predicted outputs before execution. Each task is passed only when tests, evidence and independent explanation agree. Hints indicate approaches, not full implementations.

### Exercise A — Bounded caller-path snapshot (foundation → intermediate)

**Problem:** build a helper `caller_path(*, limit=4)` returning caller names from the immediate caller outward, at most `limit` entries, plus `truncated: bool`. The helper's own frame must not appear. If frame introspection is unavailable, return an explicit unavailable status rather than an empty successful path. Reject non-integer (including bool) and outside 1–8 limits using `ValueError` before inspection. Do not catch authorization failures as success. Return primitive values only.

**Decompose:** validate limit → obtain current frame with capability guard → skip helper → walk outward → detect remaining frame → release transient references → return metadata. Use controlled `outer → middle → inner → caller_path` functions. Test limit=1 and 3 against the known prefix; test invalid limit 0, 9, `True`, and a string. For exact exhaustion, a separate small fixture with a walk from a frame whose chain length you know is acceptable; do not assume test runner stack depth. Test missing capability with `unittest.mock` (a local fixture), not by altering system interpreter files. Use `python -m unittest -v` in the scratch directory. **Hints:** first inspect D03; then distinguish count from existence of next frame. **Deliverables:** implementation, tests, predicted/actual order, no-frame-retention argument and complexity bound. **Pass:** correct prefixes and cap, truthful status, validated failure cases, no raw frames or locals in results, cleanup even on errors.

### Exercise B — Exception path and recorded position (intermediate)

**Problem:** implement a toy model-score pipeline `evaluate → normalize → divide` that divides a synthetic count by a denominator. Success returns a number, zero denominator raises `ZeroDivisionError` caught at `evaluate`. Produce a local diagnostic record of ordered function names and the recorded failing instruction offset and source line for the innermost application node. Use the fixed arithmetic operation and bounded traversal (max eight nodes); never stringify input or exceptions for the record. If a path is truncated before the deepest node, report position unavailable rather than claiming the last visited node was the failure. Let unexpected exception types propagate.

**Inputs and tests:** use `(6, 3)` → 2.0, `(0, 3)` → 0.0, `(6, 0)` → recorded expected path, and a wrong-type denominator → `TypeError` (no masked error). Validate offset by comparing with `dis.get_instructions` for the same code and build; use the matching instruction rather than an exact hardcoded offset or opcode. If a build's mapping does not match, record that limitation. **Hints:** compare `tb_next` order with `f_back`; use `tb_lasti` and `tb_lineno`, not current frame line. **Deliverables:** record schema, tests, disassembly annotation, cleanup plan and one-sentence explanation of exception propagation. **Pass:** success results and specific failures correct, no fabricated location, no retained live objects, bounded report and documented error policy.

### Exercise C — Generator and coroutine lifecycle comparison (intermediate → advanced)

**Problem:** model two synthetic work items with a generator and two local tasks using `asyncio.Event`. The generator yields a first item, retains a small index, then yields another. The coroutine waits for a release signal before returning a fixed label. Implement a state-transition observer returning only state strings and approved scalar metadata. Do not modify `f_locals`. Explicitly close or cancel/join work that does not finish. Use bounded waits ≤2 s and at most two tasks. No sleeps used as evidence of suspension.

**Cases:** before first resume, suspended after first yield, generator exhausted, coroutine created, event-confirmed suspension, normal completion, and a separate cancellation-before-release run. Verify cleanup with an application-level `finally` marker; if a coroutine is cancelled before its body starts, do not require a body cleanup marker (use event-confirmed suspension for this test). Compare behavior without observing frames and with metadata observation. **Hints:** use a state API rather than inferring state from `f_back`; separate cancellation of a Task from direct coroutine closure. **Deliverables:** transition diagram, source/tests, raw state sequence and bounded cleanup evidence. **Pass:** all transitions reproduced, output contracts equivalent, no unfinished task or retained frame, no time-based race in the evidence.

### Exercise D — Retention investigation and design review (advanced within scope)

**Problem:** compare two local diagnostic designs for a function that raises a synthetic exception with a 32 KiB weak-referenceable payload in its locals. Variant 1 temporarily keeps an exception/traceback alive; variant 2 returns only a bounded names/category summary. Use weak references to the payload and explicit collection only after the controlled operation ends. Verify that retaining the exception keeps the payload alive in the specimen, then release it and observe collection; verify the summary alone doesn't retain the payload. Never capture real exception messages or dump locals. Keep only one specimen at a time; no repeated accumulation. If observation differs by interpreter, document the runtime and inspect remaining references instead of forcing success.

**Cases:** saved exception present, after release, summary present, empty/no traceback case handled explicitly. Ensure test helpers themselves don't save exception, traceback, proxy or frame references. **Hints:** D10 demonstrates reachability, D06 provides traceback navigation, and exception objects can reference traceback chains. **Deliverables:** tests, reference graph before/after, observed weak-reference results and an architecture decision: why the summary is the default and when temporary raw inspection could be justified. **Pass:** demonstrated reachability under the tested CPython configuration, all references cleaned up, no RSS claim or general GC guarantee, privacy analysis and portable fallback.

## 17. Debugging, engineering applications and assessment

### 17.1 Troubleshooting checklist

| Symptom or misconception | Investigation and correction |
|---|---|
| `inspect.currentframe()` returns `None` | Check actual implementation and frame support; use a documented alternative or skip the probe. |
| `sys._getframe` raises `ValueError` | Requested depth exceeds chain; use a bounded walk and stop at `None`. Do not swallow unrelated errors. |
| Caller locals don't match function's global lookup | Scope is lexical; inspect code metadata and defining globals, not arbitrary outer-frame values. |
| `f_locals` isn't a `dict` on 3.13 | PEP 667 optimized-frame proxy; don't require a particular concrete mapping type. |
| `locals()` snapshot contains old binding | Expected on 3.13 optimized scope; it is not a live proxy. Mutable objects may still be shared. |
| Traceback begins at the handler, not deepest function | Follow `tb_next`; compare recorded location rather than current stack order. |
| Disassembly positions differ | Record version/build and actual instructions; don't compare hardcoded offsets across versions. |
| `gi_frame`/`cr_frame` is `None` after completion | Inspect lifecycle state; don't expect a completed object to retain an inspectable frame. |
| Coroutine never runs | Creating it is not scheduling; drive using an appropriate await/Task and clean up. |
| Attempt to clear a suspended frame fails | Leave state unchanged; use the owner's close/cancel/await lifecycle. |
| Memory remains high after call returns | Check retained exception/frame/closure and allocator behavior; avoid equating collection with RSS. |
| Unexpected timing difference | Compare identical semantics, warmed workload, repeated samples, instrumented vs baseline; report limits. |
| Stack trace misses a native or remote operation | Python frames aren't complete native/distributed traces; use suitable authorized diagnostic layers. |

### 17.2 Real-world transfer and trade-offs

| Domain | Applied decision |
|---|---|
| Backend and distributed systems | Catch domain errors at appropriate boundaries; preserve explicit request correlation independently of the active stack. |
| Data engineering | Identify failing transform and source position from synthetic reproduction; retain only approved record identifiers, not sensitive rows. |
| ML engineering | Investigate loader/preprocessor failures and release diagnostic references to large arrays, batches and model handles. |
| MLOps / SRE | Collect bounded, redacted failure summaries; compare instrumentation overhead before rollout; use a separate controlled incident process for live debugging. |
| GenAI and agent engineering | Understand suspended streaming tasks and retained context; use explicit tool/request tracing metadata, not stack traversal as authorization. |
| AI infrastructure | Explain Python-side call/dispatch overhead versus native inference kernels; profile end-to-end before optimizing interpreter internals. |

Prefer a specific exception type, explicit context and lightweight metadata for normal application design. Full stack capture is useful when provenance is unclear but increases data and time cost. Retaining raw frames enables deeper local diagnosis at the cost of memory and privacy; avoid by default. Runtime-specific probes can provide evidence unavailable through portable APIs, but isolate them and provide a documented unsupported status. Moving computation to native code or a JIT is a separate architectural decision requiring profiling, correctness, ABI and deployment analysis; it does not follow automatically from the number of Python frames.

### 17.3 AI-assisted coding verification

Before requesting suggestions, implement Exercise A yourself. If AI proposes a stack helper, review each branch and exception, especially frame cleanup, `None` capability handling and limits. Reject any generated code that logs `f_locals`, stores `FrameInfo` objects indefinitely, changes recursion/GC settings, installs global hooks, or treats every exception as a known input failure. Write test cases before seeing generated code; run your own holdout cases (e.g., exact cap, bool, unavailable support). Introduce a temporary defect and demonstrate a test detects it. Compare source and actual output; never accept invented offsets or claimed timing without measurement. Record AI usage separately from your independent attempt. Finally, implement the wrapper-path change and explain all changes without AI or notes.

### 17.4 Closed-notes assessment

Answer before reading the verification cues. For questions involving code, draw the states and predict output, then execute a fixed fixture. These cues are conceptual self-checks, not solutions to the independent implementation tasks.

| Question | Verification cue (after attempt) |
|---|---|
| 1. Can two calls share `__code__` yet differ in state? | Static metadata versus per-invocation bindings. |
| 2. Does a closure necessarily preserve the outer frame? | Captured cell versus entire frame lifetime. |
| 3. Why does a caller's local name not redefine a callee's global? | Lexical resolution and defining namespace. |
| 4. What does a call do before the body executes? | Evaluate arguments, check/bind the signature; invalid calls may fail early. |
| 5. Are evaluation stack and call stack identical? | Temporary operands versus logical invocation/continuation chain. |
| 6. Does each Python call require a new native C frame? | CPython version/call path; no one-to-one requirement. |
| 7. What can `co_stacksize` establish? | Compiler operand capacity, not overall memory. |
| 8. Why can the visible frame object be absent before inspection? | Lazy materialization in the CPython implementation. |
| 9. What state does the evaluator need to resume? | Instruction/operand positions, current frame, relevant execution state. |
| 10. How do `locals()` and `f_locals` differ in 3.13? | Optimized-scope snapshot vs live write-through proxy; not deep copy. |
| 11. Which direction do `f_back` and `tb_next` point? | Outward active frame relation versus inward exception path. |
| 12. Why prefer `tb_lineno` to `f_lineno` in a handler? | Recorded location versus current state. |
| 13. What happens on an unmatched exception? | Handler search, cleanup, unwinding/propagation. |
| 14. Why does a generator not start again on the second `next`? | Preserved continuation and state. |
| 15. Does calling a coroutine run its body? Does every `await` suspend? | Must be driven; ready awaitable may not suspend. |
| 16. Why doesn't a recursion limit guarantee a safe input size? | Context, resources and native paths matter. |
| 17. Why can a frame retain a large payload? | References and reachability, even after completion. |
| 18. Why is a shorter stack or fewer bytecode instructions not a performance proof? | Work per operation, native calls, instrumentation and actual measurements. |

## 18. Completion evidence and mastery gate

This lesson is not complete simply because you read it or run the demonstrations. Use the applicable shared exercise/evidence standards when available. Keep a record in your own scratch evidence or stage progress tracker; the following is a local lesson checklist, not a replacement for stage governance.

| Required evidence | Your record (fill after work) |
|---|---|
| Prerequisite diagnostics independently passed or remediated | Not assessed |
| Runtime, implementation, build, OS/architecture, exact commands | Not recorded |
| D01–D11 actual outputs and explanation of differences | Not recorded |
| Source investigation at v3.13.5, frame/evaluator diagram | Not assessed |
| Guided tests, boundary mutation failure and restored pass | Not assessed |
| Exercises A–D: independent code, tests, failure cases and cleanup | Not assessed |
| Version-dependent namespace and frame explanations | Not assessed |
| Privacy, retention, resource limits, and no unauthorized inspection | Not assessed |
| AI-use record and independent holdout/debugging defence | Not assessed |
| Transfer note for module lab and unresolved compatibility cells | Not recorded |

Suggested local rubric: score each of concepts, inspection correctness, exception investigation, suspension lifecycle, testing, source reasoning and evidence/safety as 0 = absent, 1 = guided, 2 = independent. Require 2 for each dimension; no average compensates for an unsafe diagnostic, fabricated result, missing mandatory test or inability to explain the implementation. A blocked required CPython observation remains blocked, not passed from reading alone. Optional alternate runtimes can be recorded separately as unverified. Retest gaps with fresh synthetic examples.

For the eventual [module project](../Projects/01-bytecode-and-runtime-profiling-lab.md), carry forward the environment record, one annotated call/traceback path, the safe metadata-report contract and the measured limitations of observation. Keep this lesson focused on execution state; source/import caching, specialized instruction performance, native allocation and event monitoring are distinct questions addressed by later files. Next in the supplied design schedule: [27.07 — Specializing Interpreter and JIT](07-specializing-interpreter-and-jit.md). Study the earlier prerequisites if needed; the file-generation schedule is not proof of learner readiness.
