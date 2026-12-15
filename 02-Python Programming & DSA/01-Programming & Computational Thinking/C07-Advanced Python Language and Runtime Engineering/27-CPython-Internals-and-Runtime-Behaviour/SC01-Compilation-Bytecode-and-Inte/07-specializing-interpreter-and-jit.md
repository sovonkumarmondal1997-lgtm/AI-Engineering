# Specializing Interpreter and JIT

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C07-Advanced Python Language and Runtime Engineering/`  
**Module:** `27-CPython-Internals-and-Runtime-Behaviour/`  
**Subcategory:** `SC01-Compilation-Bytecode-and-Interpreter-Execution/`  
**Lesson:** 27.07 · Specialist awareness · Category position 31/44 · Module position 04/17  
**Instructional runtime:** CPython 3.13; actual demonstrations on CPython 3.13.5, Linux x86-64.  
**Suggested study time:** 4–6 hours; optional build experiments separately scheduled. Standard library only.

## 1. Purpose, prerequisites and learning outcomes

A model-serving process may execute the same preprocessing function millions of times. Python allows that function to accept integers on one request, strings on another, and objects with custom behavior on a third. The interpreter must preserve the language semantics in all these cases. However, if a particular operation repeatedly receives ordinary integers, the runtime may use a cheaper implementation for that operation and fall back when its assumptions stop holding. This is the motivation for adaptive specialization. A JIT can go further by generating native instructions for selected execution paths, when the installed runtime supports it.

In [27.01](01-source-to-bytecode-pipeline.md), you traced source to a code object. In [27.02](02-reading-bytecode-with-dis.md), you inspected its instruction stream. In [27.03](03-frames-call-stack-and-the-evaluation-loop.md), you learned how invocation state and interpreter dispatch fit together. This lesson explains how that dispatch can adapt to the actual workload. It does not require compiler construction or C programming.

### Prerequisite diagnostic — without AI

| Owner | Entry task |
|---|---|
| Computer Fundamentals | Distinguish a CPU instruction, a Python opcode and a process's memory. |
| Modules 04, 13 | Explain dynamic types, `__add__`, attribute lookup, and why annotations do not enforce runtime types. |
| Module 09 | Write a positive test and a negative test for a small arithmetic function. |
| Module 21 | Explain wall-clock time, profiling versus benchmarking, variability, and equivalent workloads. |
| Module 24 | Distinguish a release version from an optional build feature. |
| 27.01–03 | Inspect a trusted function using `dis`, identify its code object, and draw a call frame with an evaluation stack. |

Remediate any failed task using its owning module before interpreting the experiments. Learning order is not the same as file-generation order. Allocation internals belong to 27.05, GIL and parallelism to 27.06, runtime reports to 27.08, monitoring to 27.10 and portable implementation/build policy to 27.11–12. Here we use only the necessary bridges.

### Learning outcomes

After working through this file, you should be able to:

1. Explain dynamic language dispatch and distinguish algorithmic work from interpreter overhead.
2. Describe PEP 659's adaptive execution model, local specialization, guards, counters and fallback.
3. Capture and explain actual cold, warmed and type-changing bytecode using `dis` without relying on unstable opcode names for correctness.
4. Explain the benefit and limitations of inline caches, attribute lookup and global lookup optimization.
5. Distinguish compile-time optimization, Tier 1 specialization, Tier 2 execution and JIT-generated machine code.
6. Identify version-dependent JIT build requirements and distinguish executable support, process enablement and actual activation.
7. Compare workloads with reproducible benchmarks, correctness tests, warm-up and separate profiling runs.
8. Report uncertainty and memory/cost trade-offs; select a maintainable approach for a data or AI application.
9. Independently build a bounded observation tool and defend the evidence without AI.

Study sequence: predict → inspect → trace → execute → modify → test → measure → defend.

## 2. Mental model: why dynamic execution costs time

### 2.1 Terminology

| Term | Meaning |
|---|---|
| Dispatch | Selecting the implementation of an instruction or operation and transferring control to it. |
| Dynamic type | The type of the actual object at runtime, rather than the annotation of a variable. |
| Generic operation | An implementation that handles the range of object behaviors permitted by the operation. |
| Hot code | An execution location frequently encountered under a particular workload. It need not be a whole function. |
| Specialization | Selecting a more specific implementation based on observed conditions. |
| Guard | A check that the assumptions of a fast path still hold. |
| Inline cache | Runtime metadata associated with an instruction site, used to assist adaptive execution or lookup. |
| Cache hit/miss | A condition permitting reuse of the fast path versus one requiring other handling. |
| De-specialization | Retreat from a particular specialized instruction to a less specific path when appropriate. |
| Warm-up | Execution before a measured steady phase; runtime state may change during it. |
| IR | Intermediate representation, used internally to express operations for optimization or execution. |
| JIT | Just-in-time compilation: translating selected code to machine instructions while a program runs. |

Consider `return x + y`. For an arbitrary pair of Python objects, the runtime cannot assume that `+` means machine integer addition. It may mean string concatenation, arbitrary-precision integer addition, an overloaded method, or an unsupported operand combination. It must account for the types, the numeric protocol, reflected operations, exception handling and object lifetimes. In CPython the general implementation handles these possibilities, often by calling native C helpers.

If the same instruction site mostly receives exact built-in integers, a dedicated path may bypass some general dispatch work after verifying its assumptions. It must still handle Python integer semantics, including values larger than a machine word, and allocate or manage references to the result appropriately. A machine CPU instruction such as an integer add does not by itself implement Python `+`.

### 2.2 Separate work from overhead

A useful conceptual decomposition for a request is:

```text
end-to-end latency
  = queueing + input parsing + useful computation
    + language/runtime overhead + I/O + output processing
```

The components can overlap; this is not an exact additive model for asynchronous systems. Useful computation can itself include native kernels. Interpreter dispatch, object protocol checks and reference handling occur in Python code even when useful work is small. Conversely, a function waiting on a remote API may spend most of its time outside active Python execution. Faster dispatch may scarcely affect its latency.

Suppose a Python loop visits n integers once. Changing from generic to specialized addition does not eliminate iterations: the number of visits is still n, so the operation count remains O(n). A constant-factor improvement is different from an algorithmic improvement such as eliminating a redundant nested loop. Big integers complicate arithmetic cost: addition scales with operand representation size rather than a universal constant. Do not confuse an opcode count with CPU cycles.

### 2.3 Execution diagram

```text
source → parse / compile → code object (bytecode + metadata)
                                |
                                v
                 Tier 1 interpreter executes operations
                      |                  ^
                      | observe          | fallback
                      v                  |
                 guarded specialized bytecode
                      |
                      | eligible hot paths (optional pipeline)
                      v
                  Tier 2 internal IR → optimize
                       |                   |
                 Tier 2 interpreter   JIT translation
                  (specific build)         |
                                            v
                                     native machine code
                                            |
                          guard/exit → interpreter continuation
```

This is a conceptual picture of the 3.13 architecture, not a public interface or a fixed ordering for every version. All paths must preserve the observable semantics of the program. Even the ordinary interpreter is already native machine code compiled from C; what changes in JIT execution is that the runtime generates native code for selected Python execution paths.

## 3. Laboratory environment and safe investigation

Work in a fresh terminal in a disposable directory, not a stateful notebook. Save each demonstration as a separate temporary `.py` script outside the curriculum tree; use only the fixed synthetic data supplied. No third-party library, GPU, network, production service, debugger attachment, custom interpreter build or runtime patching is needed for the core work.

```text
python --version
python -c "import sys; print(sys.implementation.name, sys.version_info[:3])"
python demo.py
```

Use your selected executable rather than assuming `python` points to the same runtime everywhere. On Windows the launcher can select an installed series, e.g. `py -3.13 demo.py`; on Linux use the explicit interpreter or active environment. Do not install an old patch solely to match the output; use a maintained patch approved for your environment. The example output below is an observation from 3.13.5 and not a release-support recommendation.

Bound the supplied runs to 20 seconds each, terminate a hung local process, avoid production data, and remove temporary artifacts when finished. Run without `-O` so educational `assert` checks are active. Never use assertions as untrusted-input validation. Record runtime, OS, architecture, build indicators, workload sizes, warm-up count, repetitions, tracing/profiling state and actual outputs. Do not dump environment variables or live credentials. A missing diagnostic API must yield unknown/unavailable, not a claim about actual JIT behavior.

### D01 — Identify the environment

```python
import platform
import sys
import sysconfig

print("implementation:", sys.implementation.name)
print("version:", platform.python_version())
print("platform:", platform.system(), platform.machine())
print("free-threaded build indicator:", sysconfig.get_config_var("Py_GIL_DISABLED"))
print("JIT namespace exposed:", hasattr(sys, "_jit"))
print("tracing:", sys.gettrace() is not None)
print("profiling:", sys.getprofile() is not None)
```

Observed output (CPython 3.13.5, Linux x86-64; counters, instruction names and measurements are specific to this run):

```text
implementation: cpython
version: 3.13.5
platform: Linux x86_64
free-threaded build indicator: 0
JIT namespace exposed: False
tracing: False
profiling: False
```

The build indicator is CPython-specific and may be absent. It is not a complete runtime GIL-state query. A missing `_jit` namespace on 3.13 is expected for the documented API, even on a hypothetical 3.13 JIT-capable executable; it does not independently establish the absence of a JIT. Section 9 explains how to record that distinction. Run the core `dis` experiments on CPython 3.13 or later with the relevant options supported. Do not treat a failure on another implementation as proof that the program's addition is wrong.

## 4. Adaptive specialization and PEP 659

PEP 659 describes the specializing adaptive interpreter work introduced in CPython 3.11. It is an informational design document, not a portable Python-language requirement or a promise that the original 3.11 algorithm is unchanged today. The basic strategy is to collect information locally, replace eligible operations with more precise implementations, and retreat or adapt when the observed pattern changes.

### 4.1 A simple state model

```text
   generic execution at a particular instruction site
                       |
             adaptive opportunity
                       v
           specialize if conditions allow
                       |
      +----------------+------------------+
      | guard succeeds                   | guard fails
      v                                  v
  run fast path                   preserve semantics via fallback
      |                                  |
      +---- future visits ---------------+
                        |
          repeated misses / changed pattern
                        v
            possibly de-specialize or re-specialize
```

The arrows are conceptual. A single miss need not remove a specialized opcode. A counter may delay attempts, suppress repeated unsuccessful specialization or reflect confidence/backoff. Exact counter encoding and thresholds are private details; they vary with instruction family and build. A counter in a disassembly is not a count of how many times the function has run.

Quickening is the runtime process of preparing/adapting executable instructions for more efficient interpretation. Some transformations combine common operations into superinstructions; a fused load is not evidence of JIT compilation. The interpreter's working instruction representation can differ from the bytecode displayed with default disassembly. A Python function's documented behavior is not allowed to depend on which representation is used.

### 4.2 What CPython 3.13.5 does for integer addition

For source-level investigation, open the tagged `Python/bytecodes.c` for CPython v3.13.5 and locate the `BINARY_OP` family, `_SPECIALIZE_BINARY_OP`, `_GUARD_BOTH_INT` and `BINARY_OP_ADD_INT`. You are reading an instruction-definition input to the generated interpreter, not ordinary standalone C. A generic binary operation can trigger an adaptive specialization attempt; the integer fast path checks both operand types and calls a dedicated integer operation. Error handling and reference management still occur. The exact-type check is important: an `int` subclass can override behavior. The compiler and interpreter cannot discard that behavior just because `isinstance(x, int)` is true.

No universal numeric speedup follows from this source reading. The generic path might already be cheap; branch prediction, allocation and large operand sizes can dominate. Learn to match the release-specific source to the runtime rather than memorizing a counter or patching private instruction memory.

## 5. Observe cold and warmed instructions

`dis.dis(fn, adaptive=True, show_caches=True)` displays the adaptive instruction representation and cache information for the selected CPython version. `dis.dis(fn)` is the default view. `dis.get_instructions(fn, adaptive=True)` provides structured instruction records suitable for reports; use `.opname`, `.offset` and `.argrepr`, not a hardcoded text parser. In 3.13 cache information in the structured API is exposed through instruction metadata rather than separate yielded CACHE instructions; `show_caches` in that API is deprecated/has no effect. This differs from earlier releases. See File 02 for detailed API contracts.

Predict whether ordinary integer addition will have the same semantics before and after warm-up. Do not call the function before the cold snapshot. Reading the disassembly itself is not a benchmark.

### D02 — Compare cold, warm and default views

```python
import dis

def add(x, y):
    return x + y

print("cold adaptive:")
dis.dis(add, adaptive=True, show_caches=True)
for _ in range(10_000):
    assert add(1, 2) == 3
print("warm adaptive:")
dis.dis(add, adaptive=True, show_caches=True)
print("default view:")
dis.dis(add)
print("semantic check:", add(100, 23))
```

Observed output (CPython 3.13.5, Linux x86-64; counters, instruction names and measurements are specific to this run):

```text
cold adaptive:
  3           RESUME                   0

  4           LOAD_FAST_LOAD_FAST      1 (x, y)
              BINARY_OP                0 (+)
              CACHE                    0 (counter: 17)
              RETURN_VALUE
warm adaptive:
  3           RESUME_CHECK             0

  4           LOAD_FAST_LOAD_FAST      1 (x, y)
              BINARY_OP_ADD_INT        0 (+)
              CACHE                    0 (counter: 832)
              RETURN_VALUE
default view:
  3           RESUME                   0

  4           LOAD_FAST_LOAD_FAST      1 (x, y)
              BINARY_OP                0 (+)
              RETURN_VALUE
semantic check: 123
```

Read the output in three steps. The cold view contains a generic binary-operation instruction. In this observed run, the warmed view has `BINARY_OP_ADD_INT` and `RESUME_CHECK`; the combined load `LOAD_FAST_LOAD_FAST` is already present in the cold view. Do not attribute that combined load to the measured warm-up. Cache rows are associated with particular operations and are hidden in the default view. The return value remains 123 for the final check. Compare instruction sites, not line counts: a cache row is not a normal independent operation to execute, and a fused instruction may replace multiple operations without changing their logical effects.

Use the observed names only to annotate this run. Do not write a portable test such as `assert "BINARY_OP_ADD_INT" in listing`. A debug build, instrumented execution, optional interpreter configuration, or different version may behave differently. Test the observable arithmetic and use the adaptive view for evidence. A default listing does not establish that the interpreter used only generic operations.

### 5.1 Where specialization lives

The specialization history is associated with a code execution site, not with the variable name, the result value, the whole class, or each call's frame independently. Multiple function objects can share code. Distinct functions containing identical source may have distinct code objects. For a genuinely cold sample use a fresh process or a deliberately distinct code object; a new variable referencing the same function is not a reset.

### D03 — Function instances share a code object

```python
import dis

def make_adder():
    def add(a, b):
        return a + b
    return add

first = make_adder()
second = make_adder()
print("same function object:", first is second)
print("same code object:", first.__code__ is second.__code__)
for _ in range(10_000):
    assert first(2, 4) == 6
print("second adaptive view:")
print([i.opname for i in dis.get_instructions(second, adaptive=True)])
assert second("x", "y") == "xy"
```

Observed output (CPython 3.13.5, Linux x86-64; counters, instruction names and measurements are specific to this run):

```text
same function object: False
same code object: True
second adaptive view:
['RESUME_CHECK', 'LOAD_FAST_LOAD_FAST', 'BINARY_OP_ADD_INT', 'RETURN_VALUE']
```

The result explains why resetting a benchmark by calling a function factory can fail to isolate warm-up. The code object is reusable, even though each invocation has distinct frame state. The result does not imply that every runtime shares adaptive state in exactly this way; it is an observation from the stated interpreter.

## 6. Guards, workload transitions and correct fallback

### 6.1 Stable versus varying types

A monomorphic site sees one relevant type pattern repeatedly, for example exact int + int. A polymorphic site sees several patterns, such as int + int, str + str and float + float. A highly varied site may be difficult to optimize profitably. These are descriptive terms, not rigid CPython classifications with published thresholds. A heterogeneous workload can still contain many separately stable sites.

A guard failure does not mean the application raised an exception. It means the assumptions for a particular optimization did not hold. The runtime can perform the correct generic operation instead. If the general operation itself is invalid, it raises the normal exception. Repeated misses may change future specialization. The following sequence is deliberately long enough to observe adaptation on the selected runtime, but no threshold is guaranteed.

### D04 — Change the operand types at the same site

```python
import dis

def add(x, y):
    return x + y

def snapshot(label):
    print(label, [i.opname for i in dis.get_instructions(add, adaptive=True)])

for _ in range(10_000):
    assert add(1, 2) == 3
snapshot("integer phase")
assert add("a", "b") == "ab"
snapshot("after one string call")
for _ in range(10_000):
    assert add("a", "b") == "ab"
snapshot("string phase")
for _ in range(10_000):
    assert add(1.25, 2.5) == 3.75
snapshot("float phase")
for _ in range(2_000):
    assert add(1, 2) == 3
    assert add("a", "b") == "ab"
snapshot("alternating phase")
try:
    add(1, "a")
except TypeError:
    print("mixed invalid pair: TypeError")
else:
    raise AssertionError("invalid operands accepted")
```

Observed output (CPython 3.13.5, Linux x86-64; counters, instruction names and measurements are specific to this run):

```text
integer phase ['RESUME_CHECK', 'LOAD_FAST_LOAD_FAST', 'BINARY_OP_ADD_INT', 'RETURN_VALUE']
after one string call ['RESUME_CHECK', 'LOAD_FAST_LOAD_FAST', 'BINARY_OP_ADD_INT', 'RETURN_VALUE']
string phase ['RESUME_CHECK', 'LOAD_FAST_LOAD_FAST', 'BINARY_OP_ADD_UNICODE', 'RETURN_VALUE']
float phase ['RESUME_CHECK', 'LOAD_FAST_LOAD_FAST', 'BINARY_OP_ADD_FLOAT', 'RETURN_VALUE']
alternating phase ['RESUME_CHECK', 'LOAD_FAST_LOAD_FAST', 'BINARY_OP_ADD_UNICODE', 'RETURN_VALUE']
mixed invalid pair: TypeError
```

Annotate the integer, string and float phases separately. After a single string call an integer-specific instruction may remain visible, even though the operation returned the correct string. Later snapshots may show different specialization or a remaining fast path that frequently misses. A snapshot reveals current instruction representation; it does not directly count misses, fallback executions or cycles. In particular, neither a single snapshot nor the final adaptive state tells you the distribution of types encountered earlier.

### 6.2 Why guards need exact semantics

Suppose a class extends `int` and defines a different `__add__`. An optimization valid only for exact integers cannot apply blindly to that object. The following negative-style check is a correctness obligation, not an attempt to defeat the runtime. It also demonstrates that type hints do not impose a runtime check.

### D05 — Preserve custom arithmetic and large integers

```python
class TaggedInt(int):
    def __add__(self, other):
        return "custom"

def add(x: int, y: int):
    return x + y

for _ in range(10_000):
    assert add(2, 3) == 5
assert add(TaggedInt(2), 3) == "custom"
assert add(2**100, 2**100) == 2**101
assert add(True, True) == 2
print("custom dispatch:", add(TaggedInt(2), 3))
print("large integer bit length:", add(2**100, 2**100).bit_length())
print("bool arithmetic:", add(True, True))
```

Observed output (CPython 3.13.5, Linux x86-64; counters, instruction names and measurements are specific to this run):

```text
custom dispatch: custom
large integer bit length: 102
bool arithmetic: 2
```

A static type checker could object to the contrived method override; this is a controlled dynamic-semantics demonstration, not a recommended typed domain model. `bool` is a subclass of `int`, but not an exact `int` object. Testing only the common path misses these boundary semantics. If you want a numeric-only application contract, validate the input explicitly at an appropriate boundary, not by inspecting interpreter instructions. Do not change valid user data just to make a guard succeed.

## 7. Inline caches and specialization opportunities

An inline cache associates a small amount of optimization metadata with a bytecode site. Rather than repeatedly deriving the same information, an optimized path may use a cached lookup index, a version marker, a counter or another family-specific field. A guard ensures the metadata is still usable. This is not a Python dictionary of prior function results, not a CPU cache, and not the `.pyc` cache from 27.01.

| Mechanism | Stores or exploits | Example purpose |
|---|---|---|
| Bytecode disk cache | Compiled code artifact | Avoid recompilation on a suitable import. |
| Inline cache | Instruction-local runtime metadata | Reduce repeated dispatch/lookup work. |
| Application memoization | Results keyed by function inputs | Avoid repeating expensive pure computation. |
| Hardware cache | Recently accessed memory in CPU cache hierarchy | Reduce memory access latency. |
| JIT code memory | Generated native code and supporting metadata | Execute optimized hot paths. |

Attribute lookup, global/builtin lookup, comparisons, calls, iteration and arithmetic can all offer opportunities, depending on the release. For attribute access, stable object layout can make lookup cheaper, but descriptors, class mutation and overridden lookup semantics must remain correct. An optimized global load can cache information about where to find a name; it must not permanently freeze a mutable global value. A cache hit does not mean the language operation can be skipped.

### D06 — Attribute and global lookup with changing state

```python
import dis

FACTOR = 2

class Sample:
    def __init__(self, value):
        self.value = value

def transform(record):
    return record.value * FACTOR

record = Sample(3)
for _ in range(10_000):
    assert transform(record) == 6
print("warm lookup:")
dis.dis(transform, adaptive=True, show_caches=True)
record.value = 5
assert transform(record) == 10
FACTOR = 4
assert transform(record) == 20
print("updated result:", transform(record))

class Different:
    @property
    def value(self):
        return 7

assert transform(Different()) == 28
print("property result:", transform(Different()))
```

Observed output (CPython 3.13.5, Linux x86-64; counters and instruction names are specific to this run; descriptor metadata value redacted):

```text
warm lookup:
  9           RESUME_CHECK             0

 10           LOAD_FAST                0 (record)
              LOAD_ATTR_INSTANCE_VALUE 0 (value)
              CACHE                    0 (counter: 832)
              CACHE                    0 (version: 341967680)
              CACHE                    0
              CACHE                    0 (keys_version: 341967680)
              CACHE                    0
              CACHE                    0 (descr: [redacted])
              CACHE                    0
              CACHE                    0
              CACHE                    0
              LOAD_GLOBAL_MODULE       2 (FACTOR)
              CACHE                    0 (counter: 832)
              CACHE                    0 (index: 832)
              CACHE                    0 (module_keys_version: 832)
              CACHE                    0 (builtin_keys_version: 832)
              BINARY_OP_MULTIPLY_INT   5 (*)
              CACHE                    0 (counter: 832)
              RETURN_VALUE
updated result: 20
property result: 28
```

Notice the cached metadata shown for the attribute and global instruction families. The descriptor metadata value is omitted; the remaining values are raw disassembler output, not a validated decoding of each cache field. Do not interpret every field as a public contract or infer the exact invalidation algorithm from this output alone. The second object uses a property, which still evaluates normally. Changing `FACTOR` changes the result; an inline cache is not a frozen copy of that value. The instance field also changes without requiring the application to invalidate an interpreter cache manually.

**Engineering decision:** keep the simplest class or data model that satisfies the domain contract. Do not add `__slots__`, duplicate functions, or split data types solely to force an opcode without measuring the benefit and testing compatibility. Object layouts and allocator effects are explored later in 27.05.

## 8. JIT compilation: why it is different

### 8.1 Compile ahead of time versus compile at runtime

A traditional ahead-of-time compiler produces native instructions before the application runs. CPython's source compilation produces code objects with bytecode before evaluation (File 01). Adaptive specialization selects more precise interpreted operations during execution; those operations are implemented by the existing native interpreter. A JIT instead generates native machine instructions for selected execution paths during program execution. These categories can coexist. The Python source language does not require either an adaptive interpreter or a JIT.

| Property | Ordinary bytecode execution | Tier 1 specialization | Optional JIT |
|---|---|---|---|
| Operation selection | General interpreter paths | Guarded, more specific interpreter paths | Optimized selected native paths |
| Runtime native code generation for Python path | Not required | Not required | Yes, where selected and supported |
| Runtime observations | Not required for generic dispatch | Used at instruction sites | Used to select/optimize hot paths |
| Warm-up cost | Initial execution/setup | Adaptive attempts and guards | Additional analysis, code generation and metadata |
| Fallback | General operations | Generic/adaptive handling | Exit or resume suitable interpreter state |
| Portability | Language semantics portable, implementation not | Version/build-specific | Version/build/platform-specific |

An optimized interpreter can be fast without a JIT; a JIT can be slower on some workloads. More native execution is not automatically less work, because calls into runtime helpers, memory management, guards, exceptional cases and transitions still occur. A JIT does not convert every Python function into a standalone C function or automatically generate GPU kernels.

### 8.2 CPython 3.13 conceptual JIT pipeline

CPython 3.13 introduced experimental JIT support. PEP 744 describes its rationale and design; its status is Draft informational in the reviewed snapshot. Do not treat that PEP as a language guarantee. At a high level, the 3.13 pipeline can derive internal micro-operations from hot specialized bytecode, optimize them, and either interpret Tier 2 operations in an appropriate development build or translate them to native code in a JIT build. The exact tracing frontend evolves across releases.

```text
Tier 1 hot region
  [load] [guard] [add] [branch back]
       |
       v
Tier 2 internal operations / optimizer
       |
       +--> Tier 2 interpretation (development configuration)
       |
       +--> native code generation (JIT configuration)
                |
                v
             execute optimized region
                |
        assumption fails / exit / exception
                |
                v
      reconstruct or continue required interpreter state
```

The labels are illustrative operations, not actual opcode or micro-op dumps. Guards protect assumptions about values and types. A side exit is a way to leave an optimized path and resume appropriate execution when its assumptions no longer hold or a different path is needed. Execution state has to remain consistent with Python semantics. This is where the frame model from File 03 becomes useful. The JIT is not permitted to simply ignore a valid exception or a custom method.

### 8.3 Copy-and-patch at the appropriate depth

Imagine a collection of small native-code templates, prepared when the interpreter itself is built. Each template represents a fragment of an internal operation. During program execution, the JIT can copy the required fragments and fill in the information needed to connect them, rather than running a large general-purpose compiler on each hot region. This is the broad idea behind CPython's copy-and-patch approach. In 3.13 LLVM is a build-time dependency for the JIT; ordinary users of a built JIT do not need to install LLVM to execute that binary.

Do not confuse native instruction templates with Python string templates or ASTs. Building and linking native code, executable-memory permissions, relocation, register allocation and optimizing compiler design are specialist subjects beyond this lesson. Do not modify generated machine code, memory permissions or interpreter internals. Use the runtime provided by a trusted vendor or a separately approved experimental build.

## 9. JIT capability and version awareness

### 9.1 Release distinctions

| CPython series | Relevant capability | Evidence boundary |
|---|---|---|
| 3.10 | Precedes the PEP 659 adaptive interpreter introduction | Historical comparison only. |
| 3.11–3.12 | Adaptive specialization introduced in 3.11 and evolved thereafter | Opcode names and layout vary. No 3.13 experimental JIT claim for these releases. |
| 3.13 | Experimental native JIT and optional Tier 2 pipeline | Build/startup dependent; no documented `sys._jit` API in this series. |
| 3.14 | Experimental JIT diagnostics via `sys._jit`; official conventional Windows/macOS binaries include experimental support, off by default | Free-threaded builds in this release do not support JIT compilation according to its release notes. Native stack-unwinding limitations apply. |
| 3.15 | Experimental JIT revised, including a new tracing frontend and improvements to native code generation and supported unwinding | Consult the selected build's documentation; do not extrapolate 3.14 constraints or performance numbers. |

This is a feature matrix, not an upstream maintenance or application support policy. The only executed row in this lesson is 3.13.5 conventional Linux. No JIT-enabled row has been executed here. Do not infer that other versions are tested because the examples are syntax-compatible.

### 9.2 CPython 3.13 source-build settings (awareness only)

| Configuration | Intended effect in 3.13 |
|---|---|
| `--enable-experimental-jit=no` | No Tier 2/JIT pipeline. |
| `--enable-experimental-jit=yes` | Build JIT support and enable it by default. |
| `--enable-experimental-jit=yes-off` | Include JIT support but default to disabled. |
| `--enable-experimental-jit=interpreter` | Enable Tier 2 interpretation, not native JIT. |

These are configuration flags for building CPython, not arguments to `python your_script.py`. Windows uses its own build machinery, including `--experimental-jit` in the 3.13 build script. LLVM/toolchain requirements vary by release. The 3.13 documentation specifies `PYTHON_JIT=0` or `1` at startup where supported (including disabling the Tier 2 interpreter with `0`). Setting an environment variable does not add a missing compiler to an executable. Building CPython is not a mandatory exercise. Read the selected release's official build documentation before attempting any build. Do not replace your system Python or install unvetted compiler packages.

### 9.3 Three distinct questions in 3.14+

- Is the current executable **capable** of JIT compilation? `sys._jit.is_available()` where exposed.
- Is JIT compilation **enabled** in this process? `sys._jit.is_enabled()` where exposed.
- Is the topmost Python frame **currently executing JIT code**? `sys._jit.is_active()` where exposed.

Availability is not enablement; enablement is not activation. `is_active()` is intended to investigate the JIT itself: its invocation and branching on its result can perturb hot paths. Do not use it for application correctness, feature routing or a performance test's acceptance condition. Do not continuously poll it in a timed loop. The following diagnostic intentionally asks only about availability and enablement. Missing API yields `None` rather than `False`.

### D07 — Capability reporting without guessing

```python
import sys

jit = getattr(sys, "_jit", None)

def read_flag(name):
    probe = getattr(jit, name, None)
    return probe() if callable(probe) else None

print("API exposed:", jit is not None)
print("available:", read_flag("is_available"))
print("enabled:", read_flag("is_enabled"))
```

Observed output (CPython 3.13.5, Linux x86-64; counters, instruction names and measurements are specific to this run):

```text
API exposed: False
available: None
enabled: None
```

Interpretation: `None` here means this diagnostic cannot answer the question. If using a 3.13 custom build, consult trustworthy build provenance/configuration and record unknowns. `sysconfig.get_config_var("CONFIG_ARGS")` can help on some source builds, but is not an authoritative runtime capability probe; distributors may customize builds. Record only relevant non-sensitive flags. Do not print the full environment. On 3.14+ with the namespace, `False` from the documented query is meaningful for that executable/process; a `True` still is not proof that a particular workload executed generated code.

### 9.4 Optional controlled on/off comparison (not executed here)

Only use an already installed, approved JIT-capable conventional CPython executable with the relevant API. Save the small script in §10 as `bench.py`; also save D07 as `capability.py`. Record identical executable, dependencies, workload, environment and resource limits. For a normal POSIX shell, run separate processes:

```bash
PYTHON_JIT=0 /path/to/approved/python capability.py
PYTHON_JIT=1 /path/to/approved/python capability.py
PYTHON_JIT=0 /path/to/approved/python bench.py
PYTHON_JIT=1 /path/to/approved/python bench.py
```

Replace the placeholder with the verified interpreter path. PowerShell alternative: set `$env:PYTHON_JIT = '0'` or `'1'` before invoking the explicit executable with `&`, in a disposable shell, then restore the previous value or remove the variable if it was originally absent. Do not use `-I` or `-E` for this environment-controlled comparison: these modes ignore `PYTHON*` environment variables. Confirm enablement independently in each test environment. The commands are an illustrative procedure, not local execution evidence.

Counterbalance order (off/on/on/off) across multiple fresh processes; collect all timing samples. Keep process startup measurements separate. If a flag is ignored, enablement cannot be confirmed or a runtime is missing, record a blocked comparison. Do not benchmark a 3.13 build versus a different 3.14 executable and call the result a pure JIT effect. Do not enable an experimental feature in a live service as a learning activity.

## 10. Measure runtime behavior without confusing it with disassembly

### 10.1 Benchmark protocol

The goal is a defensible comparison, not the largest possible percentage speedup. First define a correctness oracle and the unit of work. Establish comparable inputs, a baseline, a fixed warm-up policy, repetitions and stopping conditions. Capture raw timing samples. Run disassembly/profiling in a separate process from the main timing experiment. For process-level startup, use a parent timer around fresh child processes; for steady computation, time a bounded batch after warm-up. These answer different questions.

Use `time.perf_counter_ns()` for elapsed time, or `timeit` for short repeatable operations. `timeit.Timer(...).repeat(repeat=5, number=...)` returns seconds for each batch; divide each batch result by number to obtain seconds per operation. `timeit` disables cyclic garbage collection during timing by default and restores it, so its default may not represent allocation-heavy production workloads. A `perf_counter` loop does not change GC state. Neither makes the OS scheduler disappear. Use larger but bounded batches to reduce measurement overhead relative to useful work.

### 10.2 Model numeric preprocessing case

Compare a loop to an equivalent standard-library builtin. The fixture uses bounded integers and exact arithmetic, not floating-point values whose accumulation order may matter. Both methods perform the same logical reduction. `sum()` can do work in native runtime code; a different loop implementation is not a controlled test of specialization alone. Input construction is outside timing, and correctness checks are not inside the timed batch. Both functions return an integer.

### D08 — Warmed loop versus builtin reduction

```python
from statistics import median
from time import perf_counter_ns

def python_total(values):
    total = 0
    for value in values:
        total += value
    return total

def builtin_total(values):
    return sum(values)

values = tuple(range(1_000))
expected = 999 * 1_000 // 2
for fn in (python_total, builtin_total):
    assert fn(values) == expected
    assert fn(()) == 0
    assert fn((-4, 2, 2)) == 0
    for _ in range(200):
        fn(values)

repetitions = 7
batch = 300
samples = {"loop": [], "builtin": []}
functions = [("loop", python_total), ("builtin", builtin_total)]
for r in range(repetitions):
    order = functions if r % 2 == 0 else functions[::-1]
    for name, fn in order:
        start = perf_counter_ns()
        for _ in range(batch):
            result = fn(values)
        elapsed = perf_counter_ns() - start
        assert result == expected
        samples[name].append(round(elapsed / batch, 1))
for name, values_ns in samples.items():
    print(name, "ns/call:", values_ns)
    print(name, "median ns/call:", median(values_ns))
print("loop/builtin median ratio:", round(median(samples["loop"]) / median(samples["builtin"]), 3))
```

Observed output (CPython 3.13.5, Linux x86-64; counters, instruction names and measurements are specific to this run):

```text
loop ns/call: [18336.7, 34247.2, 19600.2, 23487.3, 44876.2, 28803.8, 28775.2]
loop median ns/call: 28775.2
builtin ns/call: [4552.1, 3111.0, 3971.0, 3952.1, 4436.2, 6147.6, 3672.5]
builtin median ns/call: 3971.0
loop/builtin median ratio: 7.246
```

Treat the raw numbers as a single local trial, not a promise of speed on your computer. The builtin and explicit loop share O(n) element visits for bounded integers. They can differ substantially in overhead. The experiment changes implementation strategy, not just specialization. Do not claim that the timing ratio measures JIT speedup. For the optional JIT experiment save this exact script as `bench.py` and compare each named operation against itself on the same JIT-capable executable, not loop versus builtin.

### 10.3 Interpreting cold/warm measurements

A cold invocation may include initial dispatch, allocator state, CPU frequency changes or page faults. A warmed invocation may be influenced by more than specialization. Comparing two arbitrary calls is not causal evidence. Record cold startup separately from warm throughput and consider repeated fresh processes. A fixed warm-up count is a reproducibility choice, not proof that every hot region has reached its final state. Increase it in an authorized bounded experiment and inspect sensitivity. If warming changes the input or state, reset or design a realistic stateful experiment.

## 11. Reasoning about performance and overhead

### 11.1 Worked cost model (illustrative, not measured)

Assume a trace incurs 3 ms of compilation/setup cost, then saves 0.6 microseconds per invocation compared with the same operation without that cost. The nominal break-even count is:

```text
C = 3 ms = 3,000 microseconds
saving per call = 0.6 microseconds
break-even N = C / saving = 3,000 / 0.6 = 5,000 calls
```

At 1,000 calls, the total saving is only 0.6 ms, below the 3 ms setup cost. At 10,000 calls, nominal savings are 6 ms minus 3 ms setup, or 3 ms. In reality, guard exits, variable work, startup, memory pressure and changing code paths invalidate a simple linear model. If savings are zero or negative, there is no finite positive break-even. Use measured values rather than this invented scenario for decisions.

### 11.2 Amdahl-style whole-system calculation

If only fraction p of the original elapsed time benefits from an improvement with speedup s, idealized serial speedup is `1 / ((1-p) + p/s)`. Suppose a 100 ms inference request spends 10 ms in eligible Python preprocessing and 90 ms elsewhere. Doubling preprocessing speed changes total time to 95 ms, a latency reduction of 5%, or a speedup of 100/95 ≈ 1.053. Queueing and concurrent work can change the result. This illustrates why reducing interpreter overhead may be irrelevant when GPU computation, data transfer or external LLM requests dominate.

### 11.3 Memory and resource cost

Adaptive metadata increases code-site state. Generated native instructions, trace descriptors and guards can increase process memory and affect instruction-cache behavior. Some work may reduce temporary allocations instead. Longer-lived processes can amortize startup but retain caches and compiled paths. A service with many workers may multiply private per-process overhead. These are trade-offs to measure, not universal memory increases or exact byte counts.

`sys.getsizeof(fn.__code__)` is shallow and does not establish total interpreter or native-code memory. `tracemalloc` measures tracked Python allocations and is not a complete RSS/native executable-memory meter. Use controlled process-level memory measurements from Module 21, same input and lifecycle, and distinguish peak RSS from steady RSS. If a platform lacks a comparable memory meter, mark that metric unverified. Allocation details belong to 27.05. Do not run unbounded memory stress tests to force an effect.

## 12. Profiling and observer effects

Profiling identifies where a workload spends time; benchmarking estimates how much performance changes under a controlled comparison. `cProfile` provides function-level deterministic measurements but adds instrumentation. It can influence execution and costs; tracing, debugging and monitoring may change specialization behavior or fast-path eligibility. Native profiling may also have version-specific limitations in unwinding generated code (notably documented for 3.14; selected support improved in 3.15). Tool support must be checked for your release and build.

A profiler's call count can be useful without serving as a JIT activation detector. Run the profile as a separate diagnostic experiment. Use synthetic functions and avoid retaining a large profile of a service. The next demonstration contrasts a loop's function call counts with observed output; timing values are diagnostic only.

### D09 — Separate function-level profile

```python
import cProfile
import pstats
import io

def add(x, y):
    return x + y

def workload():
    total = 0
    for i in range(2_000):
        total = add(total, i)
    return total

profile = cProfile.Profile()
result = profile.runcall(workload)
assert result == 1_999_000
stream = io.StringIO()
pstats.Stats(profile, stream=stream).strip_dirs().sort_stats("calls").print_stats(5)
print("result:", result)
print(stream.getvalue().rstrip())
```

Observed output (CPython 3.13.5, Linux x86-64; counters, instruction names and measurements are specific to this run):

```text
result: 1999000
         2002 function calls in 0.001 seconds

   Ordered by: call count

   ncalls  tottime  percall  cumtime  percall filename:lineno(function)
     2000    0.001    0.000    0.001    0.000 demo.py:5(add)
        1    0.000    0.000    0.000    0.000 {method 'disable' of '_lsprof.Profiler' objects}
        1    0.000    0.000    0.001    0.001 demo.py:8(workload)
```

`runcall` profiles the given call and returns its result; `pstats.Stats` summarizes the recorded data. The `calls` sort and five-row display limit are chosen for readability, not completeness. Paths in this controlled script are synthetic and stripped. Production profiling needs authorization and privacy controls. Do not compare the wall time printed by this profiler to the uninstrumented time from D08 as a clean speed ratio: the workloads are different and instrumentation adds overhead. Avoid attaching monitoring hooks in performance acceptance runs unless monitoring itself is the feature under evaluation.

## 13. Guided laboratory — bounded specialization observation report

**Difficulty:** intermediate to advanced. **Prerequisites:** §§2–7, §9, File 02 and Module 09 tests. **Goal:** independently reproduce cold-to-warm and changed-type observations with a correctness-first report. This is a small precursor to the module's bytecode and runtime profiling lab, not a new curriculum project directory.

### 13.1 Contract and design

The report function accepts a bounded integer warm-up count in the inclusive range 0–20,000; booleans are rejected. It uses fixed local source and trusted operands only, no imported plugin or arbitrary callable supplied by a user. It creates a fresh code object for each observation run using a fixed, internally defined source string, not external input. It captures instruction names/offsets from `dis`, records actual Python version and produces three phases: cold, integer, string. Warm-up executes the same site. It checks semantics during the integer and string warm-up phases and after each of their snapshots, including zero warm-up (no warm-up calls, but one correctness call following each of those two snapshots). The cold phase is inspection only. For non-CPython or releases before 3.11 the function reports unsupported by raising a clear `RuntimeError`; the exercise is scoped to CPython 3.13. It does not require any opcode to appear. It returns a dictionary of bounded diagnostic metadata, not arbitrary live objects.

```text
validate count → capability check → compile fixed fixture
        → cold snapshot → integer warm-up → snapshot → check
        → string warm-up → snapshot → check → metadata report
```

Create `observe.py` in a temporary working directory. The fixed `exec` is solely a teaching device to ensure separate code objects; it is not an execution service or a sandbox. In application code prefer separate fresh processes or explicit trusted functions as appropriate. Never replace the constant with user input. The independent project should not generalize this into arbitrary source execution.

```python
import dis
import sys

SOURCE = "def add(a, b):\n    return a + b\n"
MAX_WARMUP = 20_000


def observe(warmup: int) -> dict:
    if type(warmup) is not int:
        raise TypeError("warmup must be an int")
    if not 0 <= warmup <= MAX_WARMUP:
        raise ValueError("warmup outside supported range")
    if sys.implementation.name != "cpython" or sys.version_info < (3, 11):
        raise RuntimeError("adaptive disassembly requires supported CPython")
    namespace = {}
    exec(compile(SOURCE, "<trusted-observation>", "exec"), namespace)
    add = namespace["add"]

    def snapshot():
        return [{"offset": i.offset, "opname": i.opname}
                for i in dis.get_instructions(add, adaptive=True)]

    cold = snapshot()
    for _ in range(warmup):
        if add(2, 3) != 5:
            raise RuntimeError("incorrect integer result")
    integers = snapshot()
    integer_result = add(2, 3)
    for _ in range(warmup):
        if add("a", "b") != "ab":
            raise RuntimeError("incorrect string result")
    strings = snapshot()
    string_result = add("a", "b")
    if integer_result != 5 or string_result != "ab":
        raise RuntimeError("incorrect result")
    return {"implementation": sys.implementation.name,
            "version": list(sys.version_info[:3]),
            "warmup": warmup,
            "phases": {"cold": cold, "integers": integers, "strings": strings},
            "results": {"integers": integer_result, "strings": string_result}}


if __name__ == "__main__":
    import json
    print(json.dumps(observe(10_000), indent=2))
```

### 13.2 Verification suite

Save the following as `test_observe.py`. The tests assert the external contract, phase schema, bounds and correctness. They do not assert a particular cache counter, instruction count or specialized name. These conditions are necessary for portability within supported releases. An independent test of fresh state can use a second run, but don't assume the initial representation of a future interpreter will match this patch.

```python
import unittest
from observe import observe, MAX_WARMUP


class ObserveTests(unittest.TestCase):
    def test_normal(self):
        report = observe(10_000)
        self.assertEqual(report["warmup"], 10_000)
        self.assertEqual(report["results"], {"integers": 5, "strings": "ab"})
        self.assertEqual(set(report["phases"]), {"cold", "integers", "strings"})
        for rows in report["phases"].values():
            self.assertTrue(rows)
            for row in rows:
                self.assertIsInstance(row["offset"], int)
                self.assertIsInstance(row["opname"], str)

    def test_boundaries(self):
        for count in (0, MAX_WARMUP):
            with self.subTest(count=count):
                report = observe(count)
                self.assertEqual(report["warmup"], count)
                self.assertEqual(report["results"]["strings"], "ab")

    def test_wrong_type(self):
        for value in (True, 1.5, "100", None):
            with self.subTest(value=value):
                with self.assertRaises(TypeError):
                    observe(value)

    def test_wrong_range(self):
        for value in (-1, MAX_WARMUP + 1):
            with self.subTest(value=value):
                with self.assertRaises(ValueError):
                    observe(value)


if __name__ == "__main__":
    unittest.main()
```

Run:

```text
python observe.py
python -m unittest -v
```

Inspect all three phase arrays. Compare the opcode sequence with D02/D04. The JSON report deliberately omits full raw cache fields; collect disassembly separately if needed. Expected checks: four test methods pass, including subtests for 0, maximum count, invalid types and out-of-range counts. The actual reference lab passed on CPython 3.13.5. Change `0 <= warmup` to `0 < warmup` temporarily, predict the test that will fail, run the suite, restore the original and rerun. This introduces a deliberate boundary defect and demonstrates a test with a meaningful oracle. Do not weaken the test to make the mutant pass.

### 13.3 Walkthrough and troubleshooting

1. Validation rejects invalid input before creating code or doing warm-up work. `True` is not accepted because `type(True)` is not `int`.
2. Compilation uses a fixed known source, which creates a distinct code object per invocation. The local function and its namespace can be released when the report returns; no frame or function object is retained in the report. Ordinary GC may reclaim reference cycles later.
3. Capture cold state before invoking `add`. Then each warm-up phase runs the same function and records its state. Assertions are not used for the production-style validation contract.
4. A correctness failure stops rather than reporting misleading speed evidence. The test suite uses `unittest` assertions, which work with normal test execution.
5. If the specialized names do not change, record that as a legitimate observation, inspect runtime/build and tracing state, and do not invent a transition.
6. If test import fails, verify the selected interpreter and working directory; do not install random packages with similar names. Remove the temporary scripts and caches after capturing your evidence.

**Acceptance criteria:** four test methods pass in a clean process; the boundary mutant fails; restored code passes; JSON includes actual runtime, three nonempty phase lists and both correct results; no opcode-specific assertion or untrusted dynamic input; learner can explain each step and a failed guard. Save commands, outputs, diff and independent explanation in your own evidence record. The reference run does not count as your completion.

## 14. Independent exercises — implement before seeking a solution

All exercises use only synthetic fixtures, standard library and an owned local environment. The core exercises require CPython 3.13 with adaptive `dis`; optional JIT comparison requires a documented capable build. Time-limit each script to 20 seconds, bound iterations as stated, preserve original semantics and do not add curriculum paths. For each exercise record input/output contract, normal and negative tests, actual environment, commands, raw observations, and an independent explanation. No full solution is supplied. If blocked by a missing build, record a blocked optional experiment, not a fake result.

### E01 — Instruction-site transitions (intermediate)

**Problem:** construct a bounded observation of a trusted function `combine(a, b)` performing addition, including integer, string and alternating phases. Use a new process for the cold sample. Capture opcode records with offsets and current version. Input: fixed local phase sequence and an integer count in 0–20,000. Output: JSON-compatible list of phase records with label, count, instruction names and result checks. Never execute supplied text. Keep result checks independent from the display. Include one invalid arithmetic pair and an exact `int` subclass whose behavior differs. Reject a boolean count and values outside the range before loops.

**Hints:** draw the generic/guard/fallback diagram; snapshot the instruction list before first call; make one string call after integer warm-up; avoid treating names as pass conditions. **Tests:** cold, count 0, max, varied types, invalid count, invalid operand and custom addition. **Gate:** report preserves correct outcomes and labels observed changes without inferring hit counts. Explain why a fresh function reference is not necessarily cold.

### E02 — Attribute lookup under state changes (intermediate)

**Problem:** design a function reading a numeric feature from a record and multiplying it by a module-level scale. Warm it using a single class. Then update the instance, the scale, and introduce another trusted class with a property returning a different feature. Use three bounded stages of at most 10,000 calls; never mutate global interpreter settings. Output: before/after results and adaptive views. The class property should increment a small counter so a test detects if its expected side effect is lost.

**Hints:** use the exact same operation site; retain the old scale and restore it in `finally`; use an explicit result oracle. **Tests:** zero feature, negative feature, updated global, property side effect, missing attribute (`AttributeError`) and state restoration. **Gate:** correctness and restoration pass even when disassembly does not specialize. Explain why the inline cache cannot be a permanent result cache.

### E03 — Numeric preprocessing benchmark (advanced)

**Problem:** implement two equivalent reductions over a tuple of bounded signed integers: a Python loop and a builtin reduction. Test empty, one-element, negative and cancellation cases. Separately construct an alternating-type experiment with its own correct oracle; do not compare its elapsed time directly against numeric-only work as an isolated specialization effect. Use sizes 10, 100, 1,000, no more than 300 calls per batch, 5–9 batches and 100–200 warm-up calls. Inputs built outside timing, same operations per method. Record raw nanoseconds per call, median, min/max and ratios; include units and denominator. Reject invalid size configuration; no arbitrary input execution.

**Hints:** use `perf_counter_ns`, reverse method order every other trial, retain all samples, collect `dis` in a separate run. **Tests:** semantic equality across sizes and fixture edge cases; batch calculation with synthetic elapsed time; invalid counts; no division by zero. **Gate:** reproducible report, no speed threshold test, no universal performance claim, explicit distinction between implementation strategy and specialization. Explain why algorithmic complexity is unchanged for bounded integer inputs.

### E04 — Runtime capability decision record (advanced, JIT execution optional)

**Problem:** implement a metadata-only diagnostic returning interpreter, version, optional build indicator and availability/enablement with tri-state (`True`, `False`, `None`). Use a pure function that accepts a small mapping of diagnostic observations to classify a capability as unavailable, disabled, enabled, unknown or inconsistent. Real probing must happen outside the classification. Reject contradictions such as enabled true and available false. Do not depend on `is_active()` for a functional path. No full environment dump.

**Hints:** distinguish a missing query from a negative answer; treat API absence as unknown in the general case; test classification with synthetic rows labeled synthetic. **Tests:** available/enabled combinations, missing queries, inconsistent data, wrong types; no false positive activation. **Gate:** provide an environment report and recommendation on whether an optional experiment is possible. If a JIT-capable build is available, use §9.4, verify equivalent results and record a bounded timing comparison with a rollback decision. Otherwise submit the honest blocked row and a prospective test plan. Do not acquire a custom runtime solely to pass this exercise.

## 15. Systematic troubleshooting and misconceptions

| Symptom or claim | Investigation and correction |
|---|---|
| `adaptive` keyword unsupported | Check implementation/version and `dis` API; use baseline disassembly only if appropriate, or mark blocked. |
| No change after warm-up | Check code object identity, workload type pattern, instrumentation and build; record observation without asserting malfunction. |
| String result correct but integer opcode still displayed | A miss can fall back without immediate de-specialization. Capture later snapshots, do not infer counts. |
| Cache counter seems to decrease or jump | It is internal adaptive state, not a portable iteration counter. Read the tagged implementation. |
| Code works with ints but fails for custom objects | Investigate the application contract and Python dispatch semantics. Do not use opcode detection as validation. |
| `.pyc` removed but hot code still warm | Disk bytecode cache is not the in-process adaptive state. Use fresh processes for cold experiments. |
| Same factory gives warmed function | Verify whether function objects share code. New invocation does not reset code-site state. |
| `sys._jit` absent | Check version/build provenance; absence is not evidence that JIT never exists. |
| Enabled but no measurable speedup | Check workload eligibility, warm-up, measurement noise, exits, native bottlenecks; enabled is not activation. |
| JIT faster in a microbenchmark | Validate actual service workload, memory, dependencies, tail latency and rollback. |
| Fewer visible instructions | Inspect semantics and timings; fused instructions and caches make raw counts misleading. |
| Native library faster | Different execution strategy; not proof that JIT or specialization caused the result. |
| Profiling changes disassembly | Separate diagnostic and timing runs; instrumentation can perturb execution. |
| Faster build breaks deployment | Revert to supported runtime; investigate ABI/wheel/platform support with Module 24/22. |

## 16. Real-world engineering applications and design decisions

| Domain | Practical use | Boundary |
|---|---|---|
| Software/backend engineering | Identify repeated Python object dispatch in request processing | Optimize the measured bottleneck, not arbitrary code. |
| Data engineering | Inspect validation and transformation loops over structured records | Streaming, algorithms and data layout may dominate; keep data correctness. |
| ML engineering | Evaluate CPU preprocessing versus native numerical routines | Python JIT is not a tensor compiler, GPU kernel optimizer or model quantizer. |
| MLOps and platform engineering | Compare runtime images, cold starts, memory, dependencies and repeatability | Experimental builds require explicit support and a rollback path. |
| Generative AI / agent engineering | Distinguish orchestration CPU overhead from remote inference and tool latency | JIT cannot reduce token count or API costs by itself. |
| Distributed systems | Measure per-worker overhead and tail latency in staging | One local timing cannot establish fleet throughput. |

Decision workflow:

```text
Define latency/throughput target and correctness contract
  → profile representative workload
  → is Python CPU overhead material?
       no: optimize actual bottleneck, retain supported runtime
       yes: inspect hot code and benchmark simple alternatives
  → validate semantics, compatibility, resource costs
  → optional JIT evaluation only if supported and authorized
  → staging comparison with rollback → documented decision
```

For an inference preprocessing service, first remove avoidable copies or repeated transformations, consider a tested library operation, and benchmark on realistic batches. If a JIT experiment is warranted, pin the exact runtime image and compare the same application, dependency versions and requests under the two states. Define acceptance before measurement: correctness suite passes, no unacceptable memory increase, p95/p99 latency and throughput meet an agreed target, tools can diagnose failures, and the standard build is a tested rollback. These are proposed engineering criteria, not existing organization policies. A proof of concept does not certify production readiness.

## 17. Knowledge assessment and AI-assisted coding verification

Answer the following closed-notes before consulting the lesson again. For prediction questions write the predicted behavior before running anything; then reconcile actual evidence. The instructor should evaluate explanations, not recognition of an opcode mnemonic. No full independent assessment solutions are supplied.

1. Explain the native CPU versus bytecode interpreter distinction in two diagrams.
2. Why can `x + y` be expensive to dispatch despite being a short expression?
3. What is the role of PEP 659, and why is its design description not a portable language requirement?
4. Describe quickening, specialization and an exact-type guard.
5. Predict the output of a warmed addition site receiving strings. Does a guard miss necessarily raise an error?
6. Why can a specialized instruction remain visible after a type change?
7. Explain how `int` subclasses and big integers constrain a fast path.
8. Compare inline caches, `.pyc`, memoization and CPU caches.
9. Why can different function objects share warmed state?
10. Draw Tier 1, Tier 2 and optional native-code generation for 3.13.
11. Distinguish `is_available`, `is_enabled` and `is_active` and explain the observer effect.
12. What does a missing `sys._jit` mean in 3.13? What evidence would support a stronger build claim?
13. Why does `PYTHON_JIT=1` not necessarily enable JIT? Why should you not use isolated mode for an environment-controlled experiment?
14. Compute break-even if setup is 8 ms and savings are 2 microseconds per call. State assumptions.
15. A 200 ms request contains 20 ms eligible work. If that portion becomes twice as fast, compute idealized latency and speedup.
16. Explain why two disassembly listings cannot establish speedup, and why a profiler is not a benchmark.
17. Design an experiment to separate cold start and steady throughput without changing the workload.
18. Defend a runtime decision for an I/O-dominated agent service with a small preprocessing loop. Include memory, support and rollback.

### Independent defense and AI review

Before using AI, implement E01–E03 and the classification portion of E04 yourself, including tests. Then use AI only to review an owned synthetic code snippet or propose a test case. Verify every claim against your own output and the correct release documentation; treat AI-generated bytecode listings as unverified. Require the assistant to distinguish a source claim from an actual measurement. Review for unsafe `exec`, fake timing samples, arbitrary opcode assertions, removed tests, modified inputs and ignored errors. Preserve a failing test rather than replacing the oracle. Keep independent holdout cases (zero count, custom subclass, large integer, invalid pair and state restoration) separate from any AI-generated patch. Make a small change without assistance, reproduce a failure, explain why it failed and correct it. Do not disclose confidential source, model data or runtime environment secrets.

## 18. Completion evidence and mastery gate

Record the following in your learning evidence (use the approved stage templates when available). This proposed lesson gate does not replace the module/stage governance requirements. File creation is not learner completion.

| Competency | Required evidence | Learner status |
|---|---|---|
| Dynamic dispatch and semantics | Correct prediction and explanation of D04/D05, including exceptions | Not assessed |
| Adaptive state | Actual cold/warm/type-changing disassembly, annotated by runtime | Not assessed |
| Cache reasoning | Explain mutation and property behavior using D06 | Not assessed |
| JIT distinction | Diagram plus capability report distinguishing three states | Not assessed |
| Benchmarking | Raw samples, units, correctness oracle, interpretation and observer-effect limits | Not assessed |
| Guided implementation | Four test methods, detected mutation, restored pass | Not assessed |
| Independent implementation | E01–E04 core deliverables, normal/boundary/failure evidence | Not assessed |
| Safety and reproducibility | Bounded local work, sanitized metadata, no unsafe code or fabricated evidence | Not assessed |
| Defense | Closed-notes assessment and independent correction of a bug | Not assessed |

Use 0 = not demonstrated, 1 = guided/partial, 2 = independently correct with reproducible evidence. All core competencies need 2 individually before marking the lesson mastered; a high average cannot compensate for unsafe execution, fabricated output or correctness failures. Optional JIT execution can be recorded as unavailable with a documented test plan, but capability reasoning is mandatory. For missing prerequisites revisit their owning files and repeat the failing task. Do not claim support for a runtime cell you did not execute.

Evidence record: exact lesson path and runtime; implementation/build/OS/architecture; commands and execution dates; fixture definition and workload count; cold/warm views; raw timing samples and unit conversions; expected versus actual results; exception and mutation evidence; limitations; source version for internal claims; learner's independent explanation and decision. Keep raw data separate from conclusions. Preserve your evidence in learner-owned working storage, not as a new curriculum folder.

Transfer the environment record, annotated warm disassembly and benchmark protocol to [the module project](../Projects/01-bytecode-and-runtime-profiling-lab.md). Later Module 27 lessons investigate imports, environment state, allocation, interpreter concurrency and instrumentation. The next scheduled file is [27.04 — Import System, Finders, Loaders and `sys.modules`](../SC02-Import-System-and-Runtime-Introspection/04-import-system-finders-loaders-and-sys-modules.md). Do not advance in learning until you can defend the difference between specialization, JIT and ordinary semantic correctness.
