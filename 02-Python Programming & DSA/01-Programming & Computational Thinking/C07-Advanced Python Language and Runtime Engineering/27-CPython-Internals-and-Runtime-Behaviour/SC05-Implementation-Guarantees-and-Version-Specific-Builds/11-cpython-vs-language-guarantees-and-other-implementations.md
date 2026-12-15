# CPython vs Language Guarantees and Other Implementations

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C07-Advanced Python Language and Runtime Engineering/`  
**Module:** `27-CPython-Internals-and-Runtime-Behaviour/`  
**Subcategory:** `SC05-Implementation-Guarantees-and-Version-Specific-Builds/`  
**Lesson:** 27.11 · Category position 38/44 · Module position 11/17  
**Baseline:** CPython 3.13.5; portable specimens target Python 3.12+ and use standard-library interfaces.  
**Depth:** Core portability engineering, with implementation-specific extensions.  
**Study plan:** 4–6 hours plus independent exercises. No third-party dependencies.

## 1. Purpose, prerequisites and learning outcomes

An inference metadata service works perfectly on a developer's laptop. In another runtime its cache returns incorrect results, a file stays open longer than expected, and a diagnostic tool cannot interpret a bytecode instruction. None of those failures necessarily means that Python has changed its language rules. The program may have relied on accidental properties of its original interpreter. The engineering task is to separate the behavior the application can require from the behavior it merely observed.

This lesson consolidates the preceding ten runtime lessons. It does not re-teach their individual mechanisms or attempt to build an alternative interpreter. It teaches how to make defensible portability decisions using those mechanisms.

| Prerequisite | Entry diagnostic | Remediation owner |
|---|---|---|
| Object protocols and scope | Distinguish `is`, `==`, aliasing, and `__eq__` | Module 13 |
| Compatibility and feature detection | Explain why an unsupported syntax cannot be hidden in an `if` statement | Module 24 |
| Compilation and bytecode | Distinguish a code object from source and CPU instructions | 27.01–03 |
| Specialization and imports | Explain warm-up and module caching without assuming identical implementations | 27.07, 27.04 |
| Runtime introspection | Identify interpreter and build without revealing credentials | 27.08 |
| Allocation, lifetime, concurrency | Explain reference retention, cyclic GC and locks | 27.05–06 |
| Debugging and monitoring | Explain why internal event support can differ by runtime | 27.09–10 |

Remediate any failed prerequisite before the independent laboratory. Generating a lesson does not establish that you have completed it.

By the end, you can:

1. Distinguish language semantics, library contracts, implementation promises, configuration, and local observations.
2. Explain how CPython and PyPy differ without assuming that one is universally faster or more compatible.
3. Write tests that enforce equality, ordered mappings, deterministic cleanup and synchronization without depending on caching, refcounts or opcodes.
4. Diagnose lifetime, bytecode, memory, native-extension and concurrency portability failures.
5. Identify an implementation, probe an optional capability, and distinguish absence from a malfunction.
6. Design a portable baseline with an explicitly justified optional implementation-specific diagnostic or optimization.
7. Produce a compatibility matrix and an evidence-backed architecture decision record (ADR).

## 2. The language is not the interpreter

A language defines how a valid program is interpreted: its grammar, name binding, expression evaluation, object protocols and observable semantics. An implementation supplies the machinery that makes those rules work. CPython is an implementation, not a synonym for the language. The standard library defines many additional interfaces; those contracts have their own availability and version conditions.

```text
application requirement (e.g. stable record order)
       |
       v
language semantics + documented library contract
       |
       +------------+----------------+
       v            v                v
   CPython        PyPy          other runtime
       |            |                |
   VM/GC/etc.   VM/JIT/GC       runtime-specific
       +------------+----------------+
                    v
          platform / build / OS
```

The implementation may change its private representations while retaining the observable behavior. A dictionary could change its internal hash table, memory layout or growth strategy and still preserve the documented insertion order. Conversely, an interpreter may provide a documented extension beyond the language specification; that extension is useful, but it becomes a dependency when your application requires it.

### Authority classification

| Class | Meaning | Example | What to test |
|---|---|---|---|
| L — language | Semantics of the targeted Python release | `with` invokes the context-manager protocol | Observable resource cleanup |
| S — standard library | Documented public API with availability conditions | `json.loads` parses valid JSON | Data and error contracts |
| I — implementation | Particular runtime's documented mechanisms | CPython refcounting | Only implementation-specific diagnostics |
| B — build/platform | Optional build, OS, architecture or dependency property | Free-threaded build; POSIX-only API | Feature and platform-specific tests |
| O — observation | Measured property of one run | Exact instruction list, object size, timing | Record context; do not assert universally |

These categories are not a ranking of quality. They describe the scope of authority. A public API may be implementation-specific (for example, `sys.getrefcount`), and a language guarantee may be release-scoped (dictionary order for Python 3.7 onward). Record the narrowest applicable contract rather than forcing every claim into an exclusive category.

A test that passes once demonstrates behavior in that run, not language conformance for all possible inputs. A language reference can establish the intended contract even before you run a test. Tests and documentation serve different purposes; use both.

## 3. Safe laboratory and evidence policy

Use a disposable directory, a known local interpreter, and fixed synthetic inputs. The demonstrations are independent scripts. Save each labeled demo to its own `.py` file; run it in a new process. On a machine with a trusted Python 3.12+ executable:

```bash
python --version
python -I -B demo01.py
python -I -S -B demo01.py
```

`-I` isolates the interpreter from user site directories, Python-specific environment variables and unsafe initial search-path entries; `-S` suppresses normal site initialization; `-B` avoids writing bytecode caches. These flags are not a security sandbox. Site-enabled isolated mode can still load system site packages. The flags need not have identical semantics in every alternative implementation; verify the target before using them. Never change system Python, install an unapproved runtime, execute arbitrary wheel contents or interpret serialized code from another machine. No live system process inspection is required. Keep all runs bounded (30-second outer process timeout is appropriate for these small specimens). For optional comparisons, use an already provisioned and approved alternative interpreter, not an automatic download.

Evidence vocabulary: **documented** means supported by the relevant contract; **observed** means actually recorded in a run; **illustrative** means a conceptual example; **not run** means no execution evidence. An unavailable capability is not an automatic test failure unless it is required by the support policy. Conversely, a broken required feature must not be converted to an innocent skip.

For your record include the implementation name, Python language version, implementation version where available, OS and architecture, startup flags, code revision, test outcome, and specific limitations. Do not publish raw paths, environment variables, object addresses, credentials, or full runtime memory dumps.

## 4. Implementation identification and capability detection

`sys.version_info` describes the Python version implemented; `sys.implementation.version` identifies the implementation's own version. On CPython they normally correspond, whereas PyPy has a separate project release series. `platform.python_implementation()` is a human-readable name. `sysconfig` describes build configuration, not a live state guarantee. A matching version tuple does not imply matching internal capabilities.

### Demo 01 — Minimal implementation report

```python
import json
import platform
import sys
import sysconfig


def numeric_version(value):
    return [value.major, value.minor, value.micro]


report = {
    "implementation": sys.implementation.name,
    "language_version": numeric_version(sys.version_info),
    "implementation_version": numeric_version(sys.implementation.version),
    "system": platform.system(),
    "machine": platform.machine(),
    "free_threaded_build_flag": sysconfig.get_config_var("Py_GIL_DISABLED"),
    "refcount_api_present": callable(getattr(sys, "getrefcount", None)),
    "monitoring_api_present": hasattr(sys, "monitoring"),
}
print(json.dumps(report, sort_keys=True))
assert len(report["language_version"]) == 3
```

The report is intentionally small. A `None` build flag means no value was returned, not necessarily false. An attribute probe establishes presence; exercising its documented contract establishes usability. Some interfaces are explicitly private and unstable even when present. Use implementation detection for a documented implementation-bound operation, not as the universal way to decide whether an ordinary library API is usable.

### Demo 02 — Distinguish missing capability from a broken one

```python
from types import SimpleNamespace


def evaluate_optional(namespace, value):
    operation = getattr(namespace, "transform", None)
    if operation is None:
        return "portable", value * 2
    if not callable(operation):
        raise TypeError("invalid optional capability")
    return "specialized", operation(value)


assert evaluate_optional(SimpleNamespace(), 4) == ("portable", 8)
assert evaluate_optional(SimpleNamespace(transform=lambda x: x + x), 4) == (
    "specialized", 8
)


def broken(value):
    raise RuntimeError("synthetic failure")


try:
    evaluate_optional(SimpleNamespace(transform=broken), 4)
except RuntimeError:
    print("broken capability propagated")
else:
    raise AssertionError("failure was hidden")
```

This synthetic example is not a real performance acceleration. Its purpose is to teach the selection contract. A broad `except Exception: return slow_result()` can conceal broken state, invalid input, permissions or an incompatible native library. Fallback is an explicit decision; it should not hide defects. Sometimes policy requires failing startup rather than continuing without the optional feature.

## 5. CPython, PyPy and other implementations

CPython uses an interpreter for its own bytecode, with runtime specialization in modern releases, and has optional build-dependent JIT and free-threading capabilities. In conventional CPython, reference counting is augmented by cyclic garbage collection. CPython is widely used for native-extension-based workloads, but even within CPython, version, ABI, build and architecture matter.

PyPy implements Python with a different execution engine and a tracing JIT in its usual JIT-enabled builds. Instead of general immediate reference-count reclamation, its memory management uses a tracing collector. This gives it different lifetime and allocation characteristics. Its published differences include distinctive identity behavior for certain primitive values. Ordinary PyPy has a GIL; JIT compilation does not make it a free-threaded implementation. PyPy has a compatibility layer for many CPython C extensions (`cpyext`), but the cost and degree of compatibility vary by package. Do not treat CPython wheels as interchangeable with PyPy wheels.

Python-language compatibility is not the same as the runtime's product version. PyPy's release documentation identifies the Python version implemented by each release. Choose an artifact explicitly matching the intended language version, OS and architecture. The PyPy 8.1.1 release listing (December 2026) identifies a Python 3.12-compatible release as well as a separate legacy 2.7-compatible release. That is a release-specific capability, not an assertion that PyPy supports all 3.13 or later features. No legacy Python version is part of this lesson's support target.

Other implementations illustrate the design space: JVM-oriented and embedded runtimes may target host interoperability or resource-constrained devices rather than complete desktop CPython compatibility. For example, GraalPy integrates Python with the GraalVM ecosystem and documents package/native-extension compatibility separately. Do not infer identical versions, extension ABIs, standard-library availability or thread semantics from the word “Python”. This lesson's concrete alternative-runtime comparison focuses on PyPy; additional runtime support requires a separately verified specification and test matrix.

| Dimension | Conventional CPython 3.13 | PyPy (documented general architecture) | Application implication |
|---|---|---|---|
| Execution | Bytecode evaluation, adaptive specialization | Interpreter with tracing JIT in JIT-enabled configurations | Measure workload-specific startup and warm behavior |
| Lifetime | Refcounts plus cyclic GC | Tracing collection, delayed reclamation possible | Explicit resource ownership |
| Memory layout | CPython objects and configurable allocators | Runtime-specific object strategies and GC | Compare application memory, not internal block counts |
| Threads | GIL ordinarily active; optional free-threaded build | Ordinary PyPy GIL | Locks for shared invariants; benchmark native and CPU paths |
| Native modules | CPython API/ABI compatibility requirements | Compatibility layer and runtime-specific wheels | Verify each exact dependency |
| Diagnostics | CPython-specific hooks and internals | Own capabilities; some API differences | Probe and provide portable alternatives |

This is not a universal speed or support ranking. A CPython optimization may not improve PyPy; a warmed PyPy workload might perform differently from a cold one. Package availability can rule out an otherwise attractive interpreter.

## 6. Identity, equality and the identity of values

`is` tests whether two references designate the same object; `==` invokes value comparison semantics. A custom class can define equality, so equal values need not be identical objects. Identity is appropriate for `None`, deliberately shared sentinels, and ownership relationships. Never use identity to compare ordinary numbers or strings for value equality.

For an object's lifetime, `id` represents identity as an integer; non-overlapping lifetimes can reuse the same identifier. CPython uses an address representation, but that representation is not a language promise. PyPy can compute identities for certain primitive values differently. Do not serialize identity into persistent model metadata, cache keys, distributed messages or authentication tokens.

### Demo 03 — Guaranteed relationships versus observations

```python
import sys

left = [1, 2]
right = [1, 2]
alias = left
assert left == right and left is not right
assert alias is left and id(alias) == id(left)
assert id(left) != id(right)

small_a, small_b = int("42"), int("42")
large_a, large_b = int("1000000"), int("1000000")
text_a = "".join(["batch", "-metadata"])
text_b = "".join(["batch-", "metadata"])
assert small_a == small_b and large_a == large_b and text_a == text_b
print(sys.implementation.name, "identity observations:",
      small_a is small_b, large_a is large_b, text_a is text_b)

MISSING = object()

def find(mapping, key):
    return mapping.get(key, MISSING)

assert find({}, "x") is MISSING
assert find({"x": None}, "x") is None
```

Actual CPython 3.13.5/Linux x86-64 observation in both startup modes:

```text
cpython identity observations: True False False
```

In the observation line, no identity relationship between the independently constructed immutable values is required by the test. Compiler constant reuse, caching and interning may change results. The sentinel test is a legitimate identity contract because the code deliberately shares one object. Do not expose that sentinel as serializable metadata; translate it into an explicit tagged state at an external boundary.

A persistent cache key should represent the domain: `(model_name, revision, preprocessing_version)` or a validated content identifier. The right key is a business decision. Equal keys must mean interchangeable results under the documented cache scope. Using `hash()` as a persistent identifier also fails: collisions exist, and some hashes vary across processes.

## 7. Reference counting, garbage collection and finalization

A reference is a relationship from a root or object to another object. An object that is no longer reachable may become eligible for reclamation. Python does not require every unreachable object to be finalized immediately, or even collected in a particular execution. The interpreter may retain temporary references or defer collection, and cyclic graphs need different treatment from simple reference drops.

```text
reachable root ---> A ---> B
                    ^      |
                    +------+

remove root: A and B can be unreachable despite internal links
```

Conventional CPython often destroys acyclic objects promptly when the last owning reference is released, and uses cyclic GC for otherwise unreachable cycles. Immortal objects, additional references, finalization rules and optional free-threaded mechanisms complicate simple refcount intuition. `sys.getrefcount` is a CPython-oriented diagnostic; its call itself can contribute a temporary reference. It cannot prove unique ownership. PyPy's tracing collector may delay finalization after the last apparent reference disappears. `gc.collect()` requests collection; it is not a portable promise that all memory returns to the OS or every finalizer runs at a particular moment.

### Demo 04 — Weak-reference observations

```python
import gc
import weakref


class Payload:
    pass


def observe(cyclic):
    value = Payload()
    if cyclic:
        value.peer = value
    ref = weakref.ref(value)
    del value
    before = ref() is None
    gc.collect()
    after = ref() is None
    return before, after


print("acyclic: released before/after collection", observe(False))
print("cyclic: released before/after collection", observe(True))
```

Actual output on the conventional CPython 3.13.5 build in both modes:

```text
acyclic: released before/after collection (True, True)
cyclic: released before/after collection (False, True)
```

Both pairs are observations, not required universal values. This synthetic object has no finalizer or external owner. A weak reference does not own its target, but retrieving the target creates a temporary strong reference if still alive. Never use an immediate weak-reference death assertion as a portable resource-close test. In a diagnostic, record collector state and avoid holding frames or exception objects that can accidentally extend lifetimes.

`__del__` is not an appropriate primary mechanism for closing files, database cursors or device resources. Finalizers may execute at inconvenient times, may interact with partially torn-down state and may not execute at process exit for objects still alive. `weakref.finalize` can be a best-effort fallback but is still not a replacement for explicit close. Do not capture the referent itself in a finalizer callback, because doing so can prevent collection.

## 8. Deterministic cleanup: language protocol, not GC timing

A context manager expresses acquisition and release as part of control flow. Once `__enter__` returns successfully, the `with` statement arranges for `__exit__` on normal or exceptional departure. The exit method can choose to suppress an exception; a false return propagates it. If acquisition itself fails, the manager must manage partial acquisition; do not assume the body or exit runs. Abrupt process termination is a different boundary, not a guarantee of executing Python cleanup code.

### Demo 05 — Resource closure on both paths

```python
from contextlib import contextmanager
from io import StringIO

closed = []


@contextmanager
def resource():
    stream = StringIO("synthetic record")
    try:
        yield stream
    finally:
        stream.close()
        closed.append(stream.closed)


with resource() as normal:
    assert normal.read() == "synthetic record"
assert normal.closed

try:
    with resource() as failed:
        raise ValueError("synthetic invalid record")
except ValueError:
    pass
else:
    raise AssertionError("exception unexpectedly suppressed")
assert failed.closed and closed == [True, True]
print("normal and exceptional cleanup verified")
```

The resource is still referenced after the block, yet closed. This demonstrates the essential independence between resource state and object lifetime. The same pattern applies to temporary files, network connections and GPU-resource wrappers that provide explicit lifecycle APIs. If multiple cleanup actions are needed, consider `ExitStack` or `AsyncExitStack` when the contract warrants it. Do not assume `with` closes an arbitrary object: its actual context-manager implementation must supply the correct behavior.

## 9. Collection semantics and observable contracts

Python 3.7+ specifies dictionary insertion order. It does not specify CPython's memory layout, resize schedule, or exact hash probe sequence. Updating an existing key does not move its position; deleting then reinserting it moves it to the end. Set iteration order is not a language ordering contract. Never compare unordered serialized data through an incidental traversal order. Choose ordering explicitly when the external protocol requires it.

### Demo 06 — Ordered mappings and explicit canonicalization

```python
import json

metadata = {"model": "demo", "revision": 1, "schema": "v1"}
metadata["revision"] = 2
assert list(metadata) == ["model", "revision", "schema"]
revision = metadata.pop("revision")
metadata["revision"] = revision
assert list(metadata) == ["model", "schema", "revision"]

first = {"model": "demo", "revision": 2}
second = {"revision": 2, "model": "demo"}
assert first == second
assert json.dumps(first, sort_keys=True) == json.dumps(second, sort_keys=True)
assert sorted({"b", "a", "c"}) == ["a", "b", "c"]
print("order and value contracts verified")
```

Sorting JSON keys here gives a deterministic representation for the restricted string-key and simple-value example. It is not a complete canonical JSON specification for arbitrary numbers, Unicode normalization, duplicate keys or cross-language signing. For a cryptographic protocol, choose an established canonical encoding and explicit schema. Dictionary equality deliberately ignores insertion order, unlike the order of iteration. Choose tests according to the actual contract.

## 10. Bytecode, allocator and memory diagnostics

Source compatibility is not bytecode portability. A code object carries runtime-dependent instruction and metadata representations. CPython's `dis` output is useful for inspecting one release and configuration, not a stable wire protocol. PyPy may implement overlapping tooling APIs without matching instruction names or formats. `.pyc` is a version-sensitive import cache, not a universal executable distribution format. Never use arbitrary `marshal` or pickle payloads as trusted portable code or configuration; compile trusted source on the intended target.

### Demo 07 — Semantic assertion with an optional CPython observation

```python
import dis
import sys


def score(value):
    return value * 2 + 1


assert [score(x) for x in (0, 1, -1)] == [1, 3, -1]
if sys.implementation.name == "cpython":
    print("CPython observation", [i.opname for i in dis.get_instructions(score)])
else:
    print("CPython-specific disassembly not requested")
```

Actual CPython 3.13.5 observation (both startup modes):

```text
CPython observation ['RESUME', 'LOAD_FAST', 'LOAD_CONST', 'BINARY_OP', 'LOAD_CONST', 'BINARY_OP', 'RETURN_VALUE']
```

The required output is the mathematical result. The opcode list is not an acceptance criterion. A faster compiler might fuse or remove instructions while preserving the same result. Exact opcode sequences are legitimate only when testing a tool explicitly designed for the relevant bytecode version, with a versioned adapter and tests.

### Memory and runtime metrics

`sys.getsizeof` measures a shallow object size using runtime-specific accounting; it does not traverse referenced objects. Its usefulness varies by implementation. PyPy explicitly documents reasons why a per-object shallow size may be misleading for its storage strategies. `tracemalloc` tracks traced allocation domains, not every native or device allocation. Process RSS includes resident memory beyond Python objects; allocator retention and OS accounting affect it. Use consistent measurement scopes and report unavailable diagnostics rather than synthesizing a value.

CPython's pymalloc pools, arenas and small-integer cache were explored in 27.05. Those details must not become capacity assumptions for another implementation or even every CPython build. PyPy's tracing collector can move some objects; do not derive an object's address from its `id` or assume the same allocator design. No memory-sizing formula based solely on a particular CPython object header is a portable sizing model.

### Demo 08 — Capability-scoped shallow size

```python
import sys


def shallow_size_observation(value):
    if sys.implementation.name != "cpython":
        return {"status": "not_applicable", "bytes": None}
    size = sys.getsizeof(value)
    return {"status": "observed", "bytes": size}


item = [1, 2, 3]
if sys.implementation.name == "cpython":
    result = shallow_size_observation(item)
    assert result["bytes"] > 0
    print(result)
else:
    print(shallow_size_observation(item))
assert sum(item) == 6
```

The tested CPython run returned `{'status': 'observed', 'bytes': 88}` for this list in both modes. That is an implementation/build-specific shallow-size observation, not a general size formula.

This function deliberately scopes itself to ordinary CPython list observations and is not an estimator for arbitrary user-defined objects. A `__sizeof__` implementation can execute application code or fail. Do not suppress such a failure indiscriminately. A more general adapter would define which types it accepts and how errors are reported. The portable invariant remains the sum, not a byte count.

## 11. Native extension compatibility: source, API, ABI and artifacts

The Python-level interface of a library is only one compatibility surface. A package may import a compiled extension, load a shared library or invoke a driver. A pure Python function can often run unchanged on several implementations, while an extension may need a separate build or a compatibility layer. A package's name and version do not establish that every dependency works on your chosen runtime.

| Layer | Meaning | Typical failure |
|---|---|---|
| Language version | Grammar and behavior required by source | `SyntaxError` on older parser |
| Python API | Callable names and behavior at Python level | Missing attribute or contract change |
| C API | Source-level declarations and behavior for native integration | Build fails; API unavailable |
| ABI | Binary calling and representation contract | Extension cannot load, or unsafe mismatch |
| Wheel/platform | Distribution artifact's interpreter/ABI/platform compatibility | No matching wheel |
| External libraries | Driver, accelerator, OS and shared library dependencies | Import succeeds but native operation fails |

A C extension written against CPython's full C API is not automatically portable across CPython minor releases or to PyPy. CPython's Limited API and Stable ABI (`abi3` on applicable conventional builds) can reduce the number of required binary builds, subject to the selected minimum version, build and platform restrictions. They are not a universal ABI for every Python implementation. Free-threaded builds introduce additional compatibility requirements; do not infer support from an ordinary wheel. The next lesson develops optional-build capability checks in more detail.

The wheel tag triplet expresses Python implementation/version compatibility, ABI and platform. Example tags below are illustrative, not a claim that a particular distribution publishes them:

| Illustrative tag | Interpretation |
|---|---|
| `py3-none-any` | Broad Python 3 tag, no specific binary ABI or platform restriction |
| `cp313-cp313-win_amd64` | CPython 3.13 ABI on 64-bit Windows |
| `cp312-abi3-manylinux_2_28_x86_64` | CPython Stable ABI with a 3.12 baseline on the stated Linux platform |

A pure Python tag does not guarantee that the package's declared dependencies, syntax, external commands or data files work everywhere. A `Requires-Python` declaration constrains language-version eligibility; it is not evidence of testing on every interpreter. Check official package support, dependency resolution, compatible artifact tags, native library versions, and actual import and workload behavior. Do not manually rename a wheel to force installation or copy native modules between environments.

### Deployment investigation procedure

1. Record the implementation and version separately. Determine whether the issue occurs at installation, import, or actual function execution.
2. Inspect package metadata through the selected interpreter (`python -m pip show <approved-package>` when pip is available). Use `python -m pip debug --verbose` locally for compatible tag diagnostics; redact unnecessary paths before sharing.
3. Check the approved package release's declared Python support and published artifacts. An absent compatible wheel may mean source building is possible, not that it is supported or appropriate for deployment.
4. Verify the exact external dependency and platform constraints. Avoid arbitrary source builds and untrusted binary downloads.
5. Reproduce the failure in a disposable environment from a locked dependency set; test a representative native operation, not only `import`.
6. Record the actual error category and tested runtime. A package may import but produce wrong values or crash under a particular build; do not catch native failures and silently switch behavior.

For ML engineering, a deep-learning stack may depend on C++, CUDA, ROCm, BLAS or custom operators. The Python interpreter's speed is not necessarily the limiting factor. A faster pure Python loop cannot compensate for incompatible model libraries or missing hardware support. Prefer the runtime that satisfies the entire dependency and correctness contract first.

## 12. Threading and the GIL: portability of synchronization

The Python language does not prescribe a Global Interpreter Lock. Conventional CPython's GIL restricts simultaneous Python bytecode execution in a particular interpreter, but does not make a multi-step application operation atomic. Native extensions may release it, and a free-threaded build can behave differently. Ordinary PyPy also documents a GIL, but the implementation, scheduling and runtime costs need not match CPython. Other runtimes may use different synchronization models.

Use a documented lock to protect a shared invariant. A lock coordinates cooperating threads using the same lock; it does not automatically protect all aliases, other processes or external storage. A process may share no ordinary Python object with another process unless communication or explicit shared memory is used. Subinterpreters are a distinct model, not a security boundary (27.06).

### Demo 09 — Lost update without relying on timing luck

```python
from threading import Barrier, Lock, Thread


def run_trial(protected):
    value = [0]
    gate = Barrier(2, timeout=3)
    lock = Lock()
    errors = []

    def worker():
        try:
            if protected:
                gate.wait()
                with lock:
                    old = value[0]
                    value[0] = old + 1
            else:
                old = value[0]
                gate.wait()  # both threads read before either writes
                value[0] = old + 1
        except Exception as exc:
            with lock:
                errors.append(type(exc).__name__)

    threads = [Thread(target=worker) for _ in range(2)]
    for thread in threads:
        thread.start()
    for thread in threads:
        thread.join(timeout=5)
    if any(t.is_alive() for t in threads) or errors:
        raise RuntimeError("trial failed")
    return value[0]


assert run_trial(False) == 1
assert run_trial(True) == 2
print("lost update: 1; locked result: 2")
```

The barrier makes the read-before-write sequence intentional. The result is not a claim about the exact scheduling of arbitrary increments. It shows that a GIL-enabled interpreter can still violate a multi-step invariant. All operations on the shared value in the protected case are inside the same lock. Keep the outer process timeout from Section 3: a thread-join timeout is only a wait limit, not a way to forcibly kill a thread.

For a registry or cache, write tests for concurrent insertion, consistent accounting and failure recovery. Avoid assertions such as “this built-in operation is currently atomic, therefore my complete transaction is safe.” Use an explicit concurrency contract, and repeat correctness tests on optional free-threaded builds before timing them.

## 13. Performance and justified specialization

Performance is an observation about a workload on a defined system, not a language guarantee. An interpreter's JIT may make repeated work faster after warm-up, yet incur compilation time and extra memory. A native numeric library may perform most of its computation outside Python. Cold startup, request latency, throughput, peak memory and shutdown are distinct quantities. Compare actual requirements rather than assuming that a particular runtime is always superior.

### Demo 10 — Bounded portable performance specimen

```python
from statistics import median
from time import perf_counter_ns
import sys


def transform(values):
    return sum((value * 3 + 1) % 97 for value in values)


values = tuple(range(2000))
expected = 20 * (96 * 97 // 2) + 2654  # independently derived below
assert expected == 95774
start = perf_counter_ns()
assert transform(values) == expected
first_ns = perf_counter_ns() - start
for _ in range(20):
    assert transform(values) == expected
samples = []
for _ in range(5):
    start = perf_counter_ns()
    results = [transform(values) for _ in range(30)]
    elapsed = perf_counter_ns() - start
    assert all(result == expected for result in results)
    samples.append(elapsed / 30 / 1000)
print(sys.implementation.name, "checksum", expected,
      "first_us", round(first_ns / 1000, 3),
      "warm_samples_us", [round(sample, 3) for sample in samples],
      "median_us", round(median(samples), 3))
```

The first measurement is a first invocation within this process, not process startup. The warm samples include loop and result-list construction overhead. Twenty warm-up calls are a bounded educational choice, not proof of JIT steady state. The oracle is derived independently: each complete 97-input period visits each residue from 0 to 96 exactly once (3 and 97 are coprime), totaling 4,656. There are 20 complete periods and 60 remaining inputs. In the remainder, x=0..31 yields 1,4,...,94 (sum 1,520); x=32..59 yields 0,3,...,81 (sum 1,134). Thus 20 × 4,656 + 2,654 = 95,774. Re-derive the result and modify the input length with an independently computed oracle as a practice task.

Actual measured specimen (CPython 3.13.5/Linux x86-64; microseconds per invocation, 2,000 input integers):

| Startup configuration | First call | Warm median | Checksum |
|---|---:|---:|---:|
| `-I -B` | 120.843 | 97.891 | 95774 |
| `-I -S -B` | 89.971 | 102.988 | 95774 |

The five samples per configuration are recorded by the script. These two runs do not isolate the effect of site initialization and cannot establish a causal performance difference. No PyPy measurement is available in this specimen.

### Comparison plan

- Use the same trusted source, input sizes, Python language features, correctness oracle and comparable dependencies. If versions differ, document the confounder rather than attributing every result to implementation.
- Measure fresh-process startup independently from warmed work. Run several separate processes; alternate order to reduce systematic bias. Keep warm-up, repetitions and resource bounds explicit.
- Record all samples, median and variability, and avoid making a timing threshold a semantic unit test. Measure peak memory using the same measurement layer in each runtime.
- For a service, include serialization, network, queueing and native-library costs. For a batch job, include worker startup and data movement. A synthetic loop is not a production benchmark.

Illustrative break-even calculation: implementation A needs 15 ms setup and 0.8 ms per batch; B needs 75 ms setup and 0.5 ms per batch. With `T = setup + N * per_batch`, B is faster when `75 + 0.5*N < 15 + 0.8*N`, i.e. `N > 200`. At N=200 both take 175 ms; at N=201 A=175.8 ms and B=175.5 ms. This simplified model ignores variation and warm-up transitions. It teaches why a setup cost can dominate short-lived tasks; these numbers are not measured interpreter timings.

### Architecture for specialization

```text
validated input ---> portable contract ---> output
                           |
                 capability/policy selector
                   /                    \
             portable path        optional fast path
                   \                    /
                     equivalent results
```

Keep a single contract and shared tests. Prefer existing documented optimized APIs (`sum`, `math`, or appropriate libraries) over private internals. If a runtime-specific path is truly necessary, require a documented capability, supported versions, explicit opt-in or policy, independent equivalence tests and measured benefit. Keep its implementation isolated in an adapter and define a removal plan. Avoid changing results or hiding errors merely to hit a performance target. The decision to specialize is a trade-off between measured benefit and ongoing support burden.

## 14. Guided laboratory — Portable inference metadata registry

### Problem and requirements

A synthetic inference service keeps metadata by model name and model revision. A legacy design uses `id(record)` as a key, assumes dict storage layout establishes order, calls `getrefcount` to decide whether it may mutate objects, and relies on a finalizer to release a temporary resource. It also assumes every runtime has CPython disassembly. The defects are architectural, not just missing imports.

You will replace the key with a validated domain value, keep ownership explicit, use documented mapping semantics, isolate an optional CPython diagnostic, and test behavior independently of that diagnostic. This is an in-memory teaching specimen, not a persistent cache, production registry, secure parser or distributed coordination service. A deployment would add eviction, quotas, concurrency and tenancy requirements; here the contract explicitly assumes one caller at a time. Do not share this registry concurrently without designing synchronization.

Contract:

| Requirement | Acceptance evidence |
|---|---|
| Record key | Nonempty name (max 64 ASCII alphanumeric, hyphen or underscore), nonnegative integer revision up to 1,000,000; bool rejected |
| Score | Integer 0–100 inclusive, bool rejected |
| Capacity | At most 16 unique entries; updates allowed at capacity |
| Ownership | Copy in validated fields into immutable tuple; caller mutation cannot change stored record |
| Ordering | First-insertion order, existing update preserves position |
| Cleanup | Stream closed on successful and exceptional exit |
| Optional diagnostic | `disabled`, `unsupported`, or `observed`; no object addresses, raw paths or refcounts in report |
| Failure | Bad input raises explicit exception and leaves registry unchanged; unexpected diagnostic failure propagates |

### Guided implementation and tests

Save the following as `registry_lab.py`. The code contains the implementation and executable `unittest` suite in a single script, so the test runner works under isolated mode without relying on the current working directory being on `sys.path`. `use_diagnostic` is a strict explicit policy argument. `sys.getsizeof` is restricted to the registry's own built-in dict; an actual alternative runtime is not simulated as verified by a mock. The injectable inspector exists only to verify capability-selection behavior and failure propagation.

```python
import io
import re
import sys
import unittest
from contextlib import contextmanager
from types import SimpleNamespace


class Registry:
    CAPACITY = 16

    def __init__(self):
        self._records = {}

    def put(self, record):
        if type(record) is not dict or set(record) != {"name", "revision", "score"}:
            raise ValueError("invalid record schema")
        name, rev, score = record["name"], record["revision"], record["score"]
        if type(name) is not str or not re.fullmatch(r"[A-Za-z0-9_-]{1,64}", name):
            raise ValueError("invalid name")
        if type(rev) is not int or not 0 <= rev <= 1_000_000:
            raise ValueError("invalid revision")
        if type(score) is not int or not 0 <= score <= 100:
            raise ValueError("invalid score")
        key = (name, rev)
        if key not in self._records and len(self._records) >= self.CAPACITY:
            raise OverflowError("registry full")
        self._records[key] = (name, rev, score)

    def snapshot(self):
        return tuple(self._records.values())

    def get(self, name, revision):
        if type(name) is not str or type(revision) is not int:
            raise ValueError("invalid key type")
        return self._records.get((name, revision))

    def diagnostic(self, use_diagnostic=False, inspector=sys):
        if type(use_diagnostic) is not bool:
            raise ValueError("invalid diagnostic policy")
        report = {"entries": len(self._records), "status": "disabled", "shallow_bytes": None}
        if not use_diagnostic:
            return report
        impl = getattr(getattr(inspector, "implementation", None), "name", None)
        if impl != "cpython":
            report["status"] = "unsupported"
            return report
        get_size = getattr(inspector, "getsizeof", None)
        if not callable(get_size):
            report["status"] = "unsupported"
            return report
        size = get_size(self._records)
        if type(size) is not int or size < 0:
            raise ValueError("invalid diagnostic value")
        report.update(status="observed", shallow_bytes=size)
        return report


@contextmanager
def temporary_metadata_stream():
    stream = io.StringIO("synthetic metadata")
    try:
        yield stream
    finally:
        stream.close()


def record(name="demo", revision=1, score=50):
    return {"name": name, "revision": revision, "score": score}


class RegistryTests(unittest.TestCase):
    def test_domain_key_and_input_ownership(self):
        registry = Registry()
        first = record()
        registry.put(first)
        first["score"] = 99
        self.assertEqual(registry.get("demo", 1), ("demo", 1, 50))
        registry.put(record(score=80))
        self.assertEqual(registry.snapshot(), (("demo", 1, 80),))
        registry.put(record(revision=2))
        self.assertEqual(len(registry.snapshot()), 2)

    def test_order_and_snapshot(self):
        registry = Registry()
        registry.put(record("a"))
        registry.put(record("b"))
        old = registry.snapshot()
        registry.put(record("a", score=75))
        self.assertEqual(registry.snapshot(), (("a", 1, 75), ("b", 1, 50)))
        self.assertEqual(old, (("a", 1, 50), ("b", 1, 50)))

    def test_invalid_records_do_not_mutate(self):
        registry = Registry()
        registry.put(record())
        original = registry.snapshot()
        for invalid in (record(""), record("x" * 65), record("a/b"),
                        record(revision=True), record(revision=-1),
                        record(revision=1_000_001), record(score=True),
                        record(score=-1), record(score=101), {},
                        {**record(), "extra": 1}):
            with self.subTest(invalid=invalid):
                with self.assertRaises(ValueError):
                    registry.put(invalid)
                self.assertEqual(registry.snapshot(), original)
        with self.assertRaises(ValueError):
            registry.get("demo", True)

    def test_boundaries_and_capacity(self):
        registry = Registry()
        registry.put(record("x" * 64, 0, 0))
        registry.put(record("max", 1_000_000, 100))
        for rev in range(14):
            registry.put(record("batch", rev))
        self.assertEqual(len(registry.snapshot()), 16)
        before = registry.snapshot()
        with self.assertRaises(OverflowError):
            registry.put(record("extra"))
        self.assertEqual(registry.snapshot(), before)
        registry.put(record("batch", 0, 100))
        self.assertEqual(registry.get("batch", 0), ("batch", 0, 100))
        self.assertEqual(len(registry.snapshot()), 16)

    def test_explicit_cleanup(self):
        with temporary_metadata_stream() as normal:
            self.assertEqual(normal.read(), "synthetic metadata")
        self.assertTrue(normal.closed)
        with self.assertRaisesRegex(RuntimeError, "synthetic"):
            with temporary_metadata_stream() as failed:
                raise RuntimeError("synthetic failure")
        self.assertTrue(failed.closed)

    def test_diagnostic_absence_and_opt_in(self):
        registry = Registry()
        registry.put(record())
        self.assertEqual(registry.diagnostic(),
                         {"entries": 1, "status": "disabled", "shallow_bytes": None})
        absent = SimpleNamespace(implementation=SimpleNamespace(name="synthetic-other"))
        self.assertEqual(registry.diagnostic(True, absent)["status"], "unsupported")
        missing_api = SimpleNamespace(implementation=SimpleNamespace(name="cpython"))
        self.assertEqual(registry.diagnostic(True, missing_api)["status"], "unsupported")
        actual = registry.diagnostic(True)
        self.assertEqual(set(actual), {"entries", "status", "shallow_bytes"})
        if sys.implementation.name == "cpython":
            self.assertEqual(actual["status"], "observed")
            self.assertGreater(actual["shallow_bytes"], 0)
        else:
            self.assertEqual(actual["status"], "unsupported")
        self.assertEqual(registry.get("demo", 1), ("demo", 1, 50))

    def test_diagnostic_failure_not_hidden(self):
        registry = Registry()
        def fail(value):
            raise RuntimeError("synthetic diagnostic failure")
        adapter = SimpleNamespace(implementation=SimpleNamespace(name="cpython"),
                                  getsizeof=fail)
        with self.assertRaisesRegex(RuntimeError, "synthetic diagnostic failure"):
            registry.diagnostic(True, adapter)
        invalid = SimpleNamespace(implementation=SimpleNamespace(name="cpython"),
                                  getsizeof=lambda value: -1)
        with self.assertRaises(ValueError):
            registry.diagnostic(True, invalid)
        with self.assertRaises(ValueError):
            registry.diagnostic("yes")


if __name__ == "__main__":
    unittest.main(verbosity=2)
```

Run `python -I -B registry_lab.py`, then repeat with `-I -S -B` on CPython. The tests should pass on a compatible interpreter implementing these public contracts; they do not establish that every implementation has been tested. Actual result on CPython 3.13.5: seven test methods passed under each startup configuration. A synthetic inspector verifies an explicit dispatch decision, not PyPy's real memory layout. The optional CPython path is deliberately a diagnostic rather than a computation-changing optimization. It is not part of the registry's required result.

### Guided reasoning and negative experiment

Trace `put` by hand for two separate dictionaries with equal domain keys. A correct cache updates one record, not two. Trace `snapshot` before and after the update: immutable tuples preserve prior snapshot values. Explain why the code rejects `True` for revision even though `bool` is a subclass of `int` and `True == 1`.

In the actual score-bound mutation experiment, the suite failed on the invalid score of 101 and subsequently detected the changed registry state; restoration passed all seven methods. In a separate disposable copy, replace `key = (name, rev)` with `key = (name, id(record))` or weaken the score bound to `0 <= score <= 101`. Predict which tests will fail. Run the modified suite; preserve the failing result, restore the original code and retest. Do not weaken tests to accommodate incorrect code. For identity keys, object lifetime and address reuse mean that specific failures may vary; the test's domain-key and retrieval contracts must still expose the design defect.

### Portability matrix template

| Runtime and version | Build/OS | Required semantics | Optional diagnostic | Native dependency smoke test | Status/evidence |
|---|---|---|---|---|---|
| CPython 3.13.5 | Record actual | Run suite | Run if requested | N/A for specimen | Fill actual |
| CPython other supported version | Record actual | Run suite | Probe | N/A | Not run until available |
| PyPy Python 3.12-compatible release | Record actual project release | Run same suite | Unsupported by policy | N/A | Not run until available |
| Free-threaded CPython | Record actual | Run suite; design concurrency tests before shared use | Probe | N/A | Not run until available |

The specimen supports an explicit single-caller contract. Passing it under a free-threaded build would not establish that concurrent registry operations are safe. Record only actual results; if a runtime is not provisioned, preserve `not run`. For a real inference service, add native dependency import and workload tests as separate mandatory rows.

## 15. Independent programming exercises

Complete these without copying the guided implementation or asking an AI agent to produce your complete solution. Use the same safe environment as Section 3, standard library, Python 3.12+ syntax, synthetic data and bounded process execution. No alternate interpreter installation is required to complete the portable parts. Record `not run` for unavailable runtimes. Each exercise requires an implementation, tests, a short contract explanation and actual execution evidence. The hints progressively reveal the approach, not the solution.

### Exercise A — Authority-aware metadata cache (intermediate)

**Purpose:** apply Sections 2, 6 and 9 to a bounded cache. Build `MetadataCache` with `store(model, revision, options, result)`, `lookup(model, revision, options)`, and `keys()` methods. Define a value-based key using the model and revision and a canonical immutable representation of options. Assume `model` is a nonempty ASCII identifier of at most 64 characters, `revision` is an integer in 0–1000 (not bool), `options` is an ordinary dictionary with at most four ASCII string keys and string values of at most 32 characters, `result` is a string of at most 128 characters. Reject unsupported input before mutation; restrict the cache to eight unique keys. Return `None` for absent results and never accept `None` as a stored result. Updates preserve first-insertion order; capacity failure raises `OverflowError`. Single caller only.

Acceptance cases: equivalent options in different insertion orders resolve the same key; changed revision or option value does not collide; changing the caller's dictionary after storing cannot alter an existing key; repeated storage replaces the original value; all eight entries can be stored, ninth new entry rejected, update at capacity succeeds; reject bool, empty name, invalid option types and long strings; failure leaves keys and values unchanged. Use a separate expected-results table and tests before comparing any runtime-specific diagnostics. Do not use `id`, `hash` as a persistent key, `repr` of arbitrary objects, or pickle.

Hints: (1) Define equality of requests before choosing representation. (2) For this restricted domain, sorting option pairs gives an immutable order-independent key. (3) Test a mutation of the caller-owned dictionary after insertion. Deliver your implementation, at least eight distinct test cases (including negatives), and an explanation of why insertion order and key equality have different purposes.

### Exercise B — Explicit cleanup with partial acquisition (intermediate/advanced)

**Purpose:** apply Sections 7–8 and distinguish object lifetime from external-resource lifetime. Design `open_pair(make_first, make_second)` as a context manager that acquires two synthetic closeable resources using trusted callables. The second acquisition can raise a synthetic exception. The body may also raise. Close successfully acquired resources in reverse acquisition order even on failure. For this exercise the synthetic `close()` methods are assumed not to raise; state how a real system would handle cleanup errors. No files, network connections or native resources are needed. Use a fake resource with a name and a close-event log; use exceptions with fixed messages, not sensitive state.

Acceptance cases: normal exit closes second then first exactly once; body failure propagates after cleanup; first acquisition failure does not attempt second acquisition; second acquisition failure closes first; both returned objects may remain referenced yet be closed. Do not call `gc.collect()` to make a test pass. Do not implement cleanup primarily through `__del__` or rely on immediate weak-reference invalidation. Test event order as well as closed state. Use at most two resources per attempt.

Hints: (1) Track successful acquisitions, not attempted acquisitions. (2) Review `contextlib.ExitStack` as an alternative to nested `try/finally`. (3) Test the exception source and ensure it is not accidentally suppressed. Deliver the context manager, at least five tests and a short explanation of cleanup failure policy and abrupt termination limitations.

### Exercise C — Capability-based diagnostic adapter (advanced)

**Purpose:** apply Sections 4, 10 and 11. Implement `inspect_size(value, runtime, enabled=False)` accepting only an ordinary list of at most 100 integers (reject bool), and an injected trusted runtime interface containing an implementation name and optional shallow-size callable. Return a fixed dictionary with keys `status`, `count`, `shallow_bytes`; valid status values are `disabled`, `unsupported`, `observed`. `count` is always the number of list elements. If enabled and the implementation is CPython with callable `getsizeof`, call it exactly once; require a nonnegative integer result excluding bool. Otherwise report `unsupported`. On disabled, no optional callable may execute. Invalid inputs and malformed diagnostic values raise `ValueError`; unexpected callable failures propagate. No raw object IDs, environment values or paths in output. Do not claim this diagnostic measures total memory.

Acceptance cases: disabled mode with a callable that would raise if called; unknown runtime; CPython without callable; simulated valid result including zero; negative and bool result; raising diagnostic; invalid list elements and oversize list; real CPython invocation if available. Use small test doubles for policy paths; label those simulations rather than actual execution of another runtime. Do not monkeypatch global `sys` or install unapproved packages.

Hints: (1) Validate portable input first. (2) Separate availability from permission to use the feature. (3) Keep a stable schema for both absence and success. Deliver implementation, tests, redacted sample report, and table distinguishing actual and simulated observations.

### Exercise D — Implementation selection ADR and compatibility suite (advanced)

**Purpose:** combine Sections 5, 11–13. Your synthetic service has two workload types: repeated pure Python metadata transformations and short-lived tasks calling a native inference package. Write an independent deterministic checksum function and test oracle using a bounded input (at most 10,000 integers, five trials, at most 50 calls each). Use a portable baseline and compare startup, first-call time and median warmed time. Verify output for every measured mode. Do not install a native package merely to fill the matrix; the native dependency is a design requirement, not part of this exercise's executable specimen. If PyPy or a different CPython build is already available and approved, execute the same suite there; otherwise explicitly mark it not run and discuss what evidence is needed.

Deliver: `ADR` with context, required language version, mandatory dependencies, support matrix (actual vs documented vs not run), two implementation options, risk register, selected option, fallback/rollback plan and re-evaluation triggers. Include an independently derived oracle, raw measurements and a one-paragraph limitation statement. Check normal and boundary inputs, and invalid input behavior according to your stated contract. Do not turn a timing threshold into a semantic unit test. A justified decision may keep CPython even if an isolated alternate-runtime benchmark is faster: required native extension compatibility is a gating criterion.

Hints: (1) Separate mandatory requirements from optimization goals. (2) Consider startup and warm execution independently. (3) Require package and workload compatibility evidence before claiming deployment support. Stop on unexpected errors, timeout, unsupported runtime or unavailable approved dependency; record the status without guessing.

## 16. Systematic debugging, engineering applications and decisions

### Investigating a portability failure

| Symptom | First question | Useful evidence | Avoid |
|---|---|---|---|
| Different result for numbers or strings | Did code use `is` for values? | Minimal equality and identity specimen | Forcing interning to make a value test pass |
| Resources exhausted | Is cleanup tied to GC or explicit ownership? | Failure-path resource-close tests | Repeated global GC as routine lifecycle policy |
| Missing diagnostic API | Is it documented for this runtime and version? | Implementation/build report, callable probe | Treating absent metrics as zero |
| Different memory report | Are measurement scopes comparable? | Shallow vs traced vs process memory, same workload | Converting one metric directly into another |
| Package cannot import | Is a compatible artifact and native dependency available? | Exact runtime, wheel tags, original exception | Renaming incompatible binary artifacts |
| Unexpected concurrency result | Is a multi-step invariant protected? | Deterministic barrier and synchronization tests | Assuming GIL makes transactions atomic |
| Different speed | Are results and measurement protocol equivalent? | Cold/warm samples and dependency context | Comparing a warmed JIT with a cold baseline as proof of universal advantage |
| Bytecode tool breaks | Is it bound to a specific implementation/version? | Targeted disassembly and adapter tests | Hard-coding unverified opcodes |

Debug in order: reproduce → classify authority → shrink the failing case → identify environment → distinguish missing from malfunctioning capability → correct the contract or implementation → add regression tests → re-run the supported matrix → document the outcome. A mismatch with the language reference could be an interpreter bug; a mismatch with your undocumented expectation may be an application bug. Do not automatically blame either side.

### Real engineering applications

**Software engineering:** SDKs, command-line utilities and middleware benefit from explicit support statements and stable resource semantics. A portability-friendly library avoids importing implementation-only helpers on the main path unless required. Treat optional diagnostics as separate capabilities; ensure unsupported diagnostics do not disable core functionality.

**Data engineering:** pipeline workers often use different container images and native parsing libraries. Validate package compatibility and deterministic transformations before changing the interpreter. Use explicit stream lifecycle and bounded batch sizes; a GC strategy change can alter memory pressure without changing logical results. Do not compare interpreter memory metrics without a consistent definition.

**ML engineering:** many numerical kernels execute outside Python. Evaluate actual model preprocessing, batching, native operator coverage and deployment constraints rather than just Python microbenchmarks. Pin supported artifacts and record model and preprocessing revisions in cache keys; never persist memory identities as model identifiers.

**AI engineering:** agent runtimes and inference gateways perform significant I/O, serialization and orchestration. Choose a concurrency model with measured end-to-end benefit and explicit synchronization. A specialized introspection path may be useful for one deployed interpreter but should not become a required business invariant. Test behavior when monitoring is unavailable.

**MLOps and AI infrastructure:** a deployment support matrix is a living engineering contract. Record runtime release, build, architecture, dependency artifacts, smoke tests, resource envelope and rollback conditions. A runtime that supports the desired language version but not the required native dependency is not a supported deployment target. Keep per-runtime artifacts separate; never carry `.pyc` or extension binaries between incompatible targets.

### Decision exercise: when to specialize

For a portable library supporting multiple clients, the cost of an implementation-specific dependency includes additional tests, documentation, release verification and long-term maintenance. For a controlled CPython-only service, an implementation-specific optimization may be appropriate if it is documented, tested, measurable and isolated. Restrict the declared support scope honestly rather than claiming universal compatibility. A portability abstraction that merely wraps every call can introduce complexity without benefit; choose adapters at genuine boundaries.

Use a short support decision record:

| Field | Required entry |
|---|---|
| Contract | What behavior must be identical across targets? |
| Target | Implementation/version/build/platform and dependency constraints |
| Evidence | Language/library authority, runtime observations, test result IDs |
| Optional behavior | Feature, policy, fallback or explicit failure |
| Risk | Native ABI, lifetime, scheduling, instrumentation, performance |
| Verification | CI targets, independent oracle, failure-path tests, rollback |
| Non-supported targets | Clearly named exclusions or not-yet-tested configurations |

## 17. Knowledge assessment and AI-assisted coding verification

Answer without looking at the earlier text. For each answer, classify the authority and provide a counterexample or test where applicable. These are questions, not a complete answer key.

1. Why is Python a language while CPython is an implementation? Where does the standard library fit?
2. Distinguish the language version from `sys.implementation.version`; why might they differ?
3. Give an example of a public standard-library API with platform or implementation constraints.
4. Explain how two equal values may have different identities, and why a sentinel is a valid use of `is`.
5. Why can `id` be reused and why should it not be used for a persistent metadata key?
6. What makes dictionary insertion order different from CPython's particular hash-table layout?
7. How do conventional CPython and PyPy differ in their memory-reclamation strategies?
8. Why does `gc.collect()` not establish a universal immediate-finalization or RSS-reduction guarantee?
9. What happens when a context manager's body raises, and what happens if acquisition fails before entering the body?
10. Why is a CPython disassembly not a portable execution format? When is an opcode assertion legitimate?
11. Explain shallow object size, traced allocation and RSS as three different measurement scopes.
12. Distinguish a native extension's source compatibility, API compatibility, ABI compatibility and wheel tags.
13. Why can an extension import successfully but still be unsuitable for a deployment workload?
14. Does a GIL make a read-modify-write operation universally atomic? Design a deterministic experiment.
15. What does a feature probe prove, and what does it not prove? How should a broken available capability be treated?
16. Why might an implementation with a JIT be slower for a short-lived task and faster for another workload?
17. A synthetic runtime adapter passes all mocked tests. What evidence is still missing before you claim real alternative-runtime compatibility?
18. When would you accept an implementation-specific optimization, and what tests, documentation and rollback would you require?

### AI-assisted verification exercise

Ask a coding assistant to review a small copy of your own Exercise A or C, not your entire system. Supply only synthetic code and data. Instruct it to identify assumptions, distinguish documented semantics from observed behavior, and propose a test that fails for each suspected defect. Review every suggestion manually. Do not allow it to install packages, execute unfamiliar commands, inspect system processes or modify the test oracle to fit a defective implementation.

Audit especially for: `id` used as a persistent key; `is` used for numeric equality; blanket `except Exception` returning a fallback; fake PyPy test results; claims that all Python 3 runtimes have the same C ABI; `getsizeof` interpreted as process memory; finalizer-dependent cleanup; tests asserting a particular timing or refcount; deletion of negative tests; private APIs presented as language guarantees.

After review, independently introduce a small contract defect in a disposable copy and demonstrate a failing test. Restore the correct code and run the full suite. Explain the change and test without AI assistance. A polished generated answer, a passing mocked test, or an agent's claimed benchmark is not evidence of a real runtime execution. Preserve raw evidence, including failures and skips.

## 18. Completion evidence and mastery gate

Keep a learner-owned evidence log; do not edit this lesson's initial unassessed status to imply a result. Every mandatory competency below requires independent demonstration. Use the proposed rubric: 0 = cannot explain or implement; 1 = succeeds with guidance; 2 = independently explains, implements and verifies. All core rows must reach 2; do not compensate a failed row with a high score elsewhere. An unavailable optional interpreter experiment remains not run and must not be counted as passing that platform. If a required deployment target cannot be verified, that deployment claim remains blocked.

| Core competency | Required evidence | Initial status |
|---|---|---|
| Authority classification | Ten claims from prior lessons categorized with scope and rationale | Not assessed |
| Implementation comparison | Accurate CPython/PyPy comparison, distinguishing docs from actual tests | Not assessed |
| Identity and value contracts | Exercise A normal, boundary and failure tests | Not assessed |
| Explicit lifecycle | Exercise B cleanup order and failure-path evidence | Not assessed |
| Capability and diagnostic design | Exercise C policy tests and actual runtime result | Not assessed |
| Native compatibility reasoning | Explain artifact, ABI and dependency support requirements | Not assessed |
| Thread synchronization | Reproduce deterministic lost update and lock correction independently | Not assessed |
| Performance judgment | Exercise D oracle, samples, limitations and ADR | Not assessed |
| Evidence integrity and security | No fabricated observations, no unapproved runtime actions, no sensitive data | Not assessed |

### Required submission packet

- Source for each exercise and regression tests with actual results, including deliberate defect detection and restored pass.
- Minimal runtime report, compatibility matrix and clear labels for documented, observed, simulated and unexecuted cases.
- An authority-classification worksheet covering at least ten statements from earlier lessons, including dictionary order, object identity, integer caching, refcounts, immediate finalization, bytecode, allocator geometry, monitoring, GIL and a library API.
- The implementation-selection ADR and an independent oral or written defense of one portability correction and one deliberate specialization decision.

Safety veto: no execution of untrusted code or artifacts, no disclosure of real secrets, no unauthorized environment changes. Evidence-integrity veto: no fabricated results, no tests weakened to hide a defect, no optional runtime claimed as tested based on a mock. A veto requires remediation and a new independent attempt.

If a concept remains weak, revisit its section, construct a new small specimen, verify it independently and repeat the relevant assessment. Continue only after the learner's actual evidence meets the applicable gate. The next scheduled topic is `12-version-specific-runtime-features-and-optional-builds.md`, which deepens build and runtime-feature compatibility; this lesson does not preempt its exercises.
