# Memory Allocator and Small-Object Optimizations

> **Discipline:** `02-Python Programming & DSA/`  
> **Stage:** `01-Programming & Computational Thinking/`  
> **Category:** `C07-Advanced Python Language and Runtime Engineering/`  
> **Module:** `27-CPython-Internals-and-Runtime-Behaviour/`  
> **Subcategory:** `SC03-Memory-Allocation-GIL-and-Subinterpreters/`  
> **File:** `05-memory-allocator-and-small-object-optimizations.md`  
> **Schedule:** 34/44 in C07; 07/17 in Module 27.  
> **Depth:** Core measurement distinctions; specialist allocator internals.  
> **Instructional baseline:** conventional CPython 3.13; observations from CPython 3.13.5, Linux x86-64.  
> **Suggested study time:** 4–6 hours, excluding prerequisite remediation and independent extensions. Standard library only.

## 1. Purpose, prerequisites and learning outcomes

Imagine an inference service that temporarily constructs 20,000 Python records for each batch. At the end of the batch it removes the records, but the process still appears to consume nearly the same amount of memory. Is this a leak? Is the garbage collector broken? Should you replace the allocator? Without distinguishing the ownership of objects from the ownership of storage, none of these conclusions is justified.

The objective of this lesson is to understand the layers that lie between a Python expression creating an object and the operating system providing storage to a process. You will learn to gather evidence at the correct layer, reason about allocation overhead and reuse, and choose a proportionate intervention. This knowledge supports memory-sensitive data processing, model-serving workers and runtime diagnostics. It is not a course in writing allocators or developing native extensions.

### Prerequisite diagnostic (without AI)

| Earlier owner | Demonstrate before continuing | Remediation if uncertain |
|---|---|---|
| Computer fundamentals / OS memory | Sketch virtual addresses, pages, physical memory and a process address space; distinguish CPU cache and RAM | Revisit memory hierarchy and OS memory management |
| Module 13 — object model and lifecycle | Draw two names referencing one mutable list; explain identity and reference reachability | Revisit object lifecycle, slots and garbage collection |
| Module 21 — profiling and memory analysis | Describe how to compare a baseline and peak using the same workload; distinguish a measurement from a conclusion | Revisit profiling and memory experiments |
| Modules 06, 09, 17, 20 | Use `try/finally` to clean up instrumentation, write a negative test and bound an allocation input | Revisit cleanup, testing and input validation |
| Module 27.08 | Identify implementation, version, pointer size, and build flags without dumping the environment | Revisit runtime introspection |

The previous lesson established how to identify a runtime; this lesson uses that information to interpret memory observations. The next lesson extends the runtime model to the GIL and subinterpreters. The Module 27 bytecode and runtime profiling lab will reuse your measurement evidence. The streaming log processing toolkit and production Python application at stage level can use these distinctions in memory regression checks. DSA later owns data structure choices and formal complexity analysis; this lesson concentrates on CPython storage costs.

### Outcomes

By the end, independently explain the three allocator domains; trace a request through a size class, pool and arena; calculate illustrative alignment waste; distinguish live references, collectible cycles, free lists and allocator-reserved storage; investigate small integers and interning without relying on identity; select measurement tools; identify build-specific allocator choices; reproduce and diagnose bounded synthetic memory retention; and defend a memory-budget decision with actual evidence and limitations.

## 2. First principles: objects, references, blocks and pages

A **reference** lets the runtime access an object. It is not a separate copy of its entire contents. A **Python object** has identity, type and value. In conventional CPython, the internal object representation includes bookkeeping for reference management and type information. The representation of a particular type may require extra storage for variable-length data or references to other objects. Exact layout and overhead depend on the build and type.

An **allocation request** asks an allocator for a region of memory of a requested size. The allocator supplies a usable block, often rounded to a convenient size or accompanied by metadata. An object may need more than one block: for instance, a list has its own object storage and a separate array of references to elements. The elements are not stored inline as full Python objects in that array. A list of a thousand references to one object and a list of a thousand distinct objects have different ownership graphs even if the lists have equal shallow sizes.

A **heap** is a general term for dynamic storage. Here it means memory managed for runtime allocations, not the binary heap priority-queue data structure. A **page** is a unit used by the OS virtual memory system. An allocator can group memory differently from OS pages. A pymalloc pool is not necessarily one OS page, and a pymalloc arena is not the process's entire heap. CPU caches are separate hardware structures; allocator caches discussed here do not mean L1/L2/L3 CPU caches.

```text
Logical ownership layer                     Storage layer
-----------------------                     -------------
name, list element, closure  ----ref---->  live Python object
                                                |
                                      type-specific allocation
                                     (header, payload, buffers)
                                                |
                          Raw / Mem / Object allocator domains
                                                |
                             allocator backend (e.g. pymalloc)
                               /                       \
                       small blocks                  fallback
                      pools / arenas             lower allocator
                               \                       /
                              process virtual address space
                                        |
                             OS mapping / page residency
                                        |
                         physical memory (where resident)
```

This is a conceptual map, not a fixed call sequence for every type. Native extension buffers, memory maps, thread stacks, dynamic libraries and GPU allocations may have independent paths. The object lifetime decision and the storage reclamation decision are different:

1. A name is removed or replaced. Other references may still keep the object alive.
2. The runtime determines whether the object can be destroyed. Cycles may require additional collection.
3. The type may retain unused object storage in a free list, or pass the storage back to its allocator.
4. The allocator may retain free blocks for future allocations. The underlying OS mapping may remain resident, be released, or change residency later.

A reliable memory investigation identifies which of these transitions happened. `del` only removes a binding or item; it is not a command to immediately return physical memory to the OS.

### D01 — Shallow size and sharing

Save each demonstration as its own file in a disposable learning directory. Use `python -I -S -B d01.py` for ordinary examples, after checking the intended interpreter. The captured observations in this file come from the stated baseline, not from your machine.

```python
# D01
import sys

shared = bytearray(128)
a = [shared, shared]
b = [bytearray(128), bytearray(128)]
assert a[0] is a[1]
assert b[0] is not b[1]
assert a == b
print("list shallow bytes:", sys.getsizeof(a), sys.getsizeof(b))
print("one payload object shallow bytes:", sys.getsizeof(shared))
print("distinct payload objects:", len({id(x) for x in a}), len({id(x) for x in b}))
a[0][0] = 7
assert a[1][0] == 7 and b[0][0] == 0
```

**Observed baseline output:**

```text
list shallow bytes: 72 72
one payload object shallow bytes: 185
distinct payload objects: 1 2
```

Both lists hold two references. Mutation exposes aliasing. `sys.getsizeof` reports a type's shallow size via its size implementation, including GC overhead where applicable; it does not recursively traverse references. It is not the allocator's rounded block size, and a third-party object's implementation may omit native backing storage. A naïve sum of element sizes double-counts shared objects. A recursive graph traversal with identity tracking requires its own definition of what counts as owned memory, a traversal limit, and care not to retain inspected objects. Do not build a general-purpose heap walker in this lesson.

## 3. Laboratory setup and reproducibility

Use a current maintained CPython patch for actual production deployments. The instructional baseline here is 3.13 and the observed specimen is 3.13.5. Run small scripts in separate processes, not in a long-lived notebook whose hidden history may retain variables. No package installation, administrator access, native-memory manipulation, production process inspection or real customer data is needed.

```bash
python --version
python -I -S -B -c "import sys, struct, sysconfig; print(sys.implementation.name, struct.calcsize('P') * 8, sysconfig.get_config_var('WITH_PYMALLOC'), sysconfig.get_config_var('Py_GIL_DISABLED'))"
```

`-I` ignores `PYTHON*` environment settings and removes several untrusted import-path influences; `-S` skips site initialization; `-B` prevents bytecode-cache writes. These are not security sandboxes. The allocator-selection experiment deliberately does **not** use `-I` or `-E`, because either would ignore the very `PYTHONMALLOC` setting being tested. It uses a fixed child command, a small allowlisted environment, `-P -S -B`, and a timeout instead.

For every experiment: predict the relationship before running; log implementation, exact version, build, OS, pointer width, commands, selected allocator policy, workload and measurement units. Capture measured values even when they contradict expectations. Never compare numbers taken from different workloads as if they were controlled experiments. Use only bounded synthetic inputs. If a feature is missing, record unavailable rather than substituting zero. If memory pressure or timeouts occur, stop the child, lower the workload and document why. Do not attempt to trigger an OOM, force memory corruption or disable operating-system protections.

## 4. CPython allocator domains and responsibilities

The Python/C API separates storage allocation by purpose. You can reason about these interfaces without writing C. A domain is a contract about which allocation and deallocation functions belong together, not necessarily a physically isolated heap.

| Domain | Typical role | Matching allocation and release |
|---|---|---|
| `PYMEM_DOMAIN_RAW` | Low-level storage, including situations with no attached Python thread state | `PyMem_RawMalloc` / `PyMem_RawFree` |
| `PYMEM_DOMAIN_MEM` | Interpreter-managed general buffers and data structures | `PyMem_Malloc` / `PyMem_Free` |
| `PYMEM_DOMAIN_OBJ` | Python object storage, not an already constructed object | `PyObject_Malloc` / `PyObject_Free` |

Each family also offers calloc/realloc operations. The raw interface is designed to work without an attached Python thread state; the memory and object interfaces require the appropriate thread state. Native extensions must follow the API rules for their target release, including the requirement that allocator hooks be thread-safe. Allocation of storage and initialization of a valid object are separate operations. Never use a generic free function on an object managed by Python, or manually release storage for a still-live object. The matching family must own both ends of a raw block's lifecycle; mixing APIs can corrupt memory even when defaults happen to delegate to the same backend.

Conceptual native code review (not runnable C and not a task to implement): a temporary general buffer acquired through `PyMem_Malloc` must be released through `PyMem_Free`, on success and every failure path. A failed allocation must be checked; a failed resize leaves the previous allocation valid. Use proper high-level object creation APIs and reference ownership rules for actual Python objects. Calling a raw allocator directly with a pointer obtained from a Python object is never an exercise here.

On conventional 3.13.5 with pymalloc built in and default startup, the raw domain uses the C allocation family, while the Mem and Obj domains use pymalloc. Pymalloc can delegate requests it cannot satisfy to the raw domain. This means a single application may involve multiple allocator backends simultaneously. Native libraries that call their own allocator are not necessarily represented in Python-level tracing. Custom C allocator hooks, embedding and arena allocation hooks are advanced mechanisms; changing them in a running interpreter is not an ordinary application optimization. Use documented embedding contracts and specialized native tooling if that work is actually required.

## 5. Pymalloc: size classes, pools, arenas and allocation path

### 5.1 Why group small requests?

A dynamic Python program may create large numbers of short-lived objects. Asking an OS for a dedicated memory mapping for every small object would introduce substantial bookkeeping and resource costs. A general C allocator already batches allocations; pymalloc adds a CPython-specific strategy optimized for small requests. It reuses regions of its existing storage and keeps free slots organized by size.

For the observed conventional 64-bit CPython 3.13.5 default configuration, the important geometry is:

| Parameter | Observed setting | Boundary |
|---|---:|---|
| Small-request limit | 512 bytes inclusive | Request to pymalloc, not user payload length |
| Size-class spacing | 16 bytes | 32 classes, 16 through 512 |
| Pool size | 16 KiB (16,384 bytes) | Pools group slots of one size class while assigned |
| Arena size | 1 MiB (1,048,576 bytes) | Large regions holding pools |

The 3.13 memory API describes 256 KiB arenas on 32-bit platforms; the 64-bit geometry above is **not** a statement about all 32-bit builds, alternative allocators, debug hooks or Python releases. Older CPython descriptions often mention smaller pools or a different spacing; always check the target release and its actual observations. The observed values are supported by runtime statistics below, not by assuming a historical allocator header. Allocation debug hooks can enlarge requests before passing them to the backend.

```text
arena (example: 1 MiB)
+-------------------------------------------------------+
| pool A | pool B | pool C | unused pools ...           |
+-------------------------------------------------------+
    |
    +-- pool A (example: 16 KiB, assigned 64-byte class)
         +------------------------------------------------+
         | metadata | block | block | block | ... | tail |
         +------------------------------------------------+
                        ^ allocated   ^ available
```

An arena is obtained from an underlying region provider (such as memory mapping on supported systems). A pool contains metadata and block slots. A pool's class determines how large those slots are. Different pools can serve different sizes at the same time. An empty pool may be reused for another size class. Some storage is lost to alignment, headers and leftover bytes. The runtime maintains structures that track available blocks and pools; it need not search the entire process heap for each allocation.

### 5.2 Allocation path, step by step

For a nonzero request small enough for the backend:

- Map the requested byte count to a size-class index. A 49-byte request in the observed geometry fits a 64-byte slot.
- Find a pool assigned to that class with available slots. A previously freed block can be reused; a pool may also expose previously unused slots.
- If necessary, acquire a new or empty pool from an available arena; obtain another arena when existing resources cannot serve the request.
- Return the block; the type-specific code initializes it as appropriate. A request exceeding the threshold, or otherwise not satisfied by pymalloc, follows the applicable fallback path.

When a block is freed, it can be linked into the pool's available-block structure. A pool that was full can become usable again; one with no outstanding blocks can be returned to the arena's available pool set. CPython 3.13.5 arranges usable arenas so that fuller candidates are preferred, improving the chance of entirely empty arenas. Eligible empty arenas can be released; the policy can retain some capacity to avoid repeated allocate/free churn. It does not compact live Python objects into new locations just to make all arenas empty. Do not infer the exact release policy solely from the fact that RSS dropped once.

### 5.3 Worked numerical model

For positive request `r` no greater than 512 and spacing `a=16`, the illustrative rounded slot size is `s = ((r + a - 1) // a) * a`. The zero-based class index is `s // a - 1`. Alignment waste per block is `s - r`. Use integer arithmetic to avoid floating-point rounding.

| Requested bytes | Slot bytes | Class index | Difference |
|---:|---:|---:|---:|
| 1 | 16 | 0 | 15 |
| 16 | 16 | 0 | 0 |
| 17 | 32 | 1 | 15 |
| 49 | 64 | 3 | 15 |
| 511 | 512 | 31 | 1 |
| 512 | 512 | 31 | 0 |
| 513 | outside model | — | — |

For 10,000 requests of 49 bytes, total requested storage is 490,000 bytes and slots total 640,000 bytes, giving 150,000 bytes of rounding overhead. This is about 30.61% of requested bytes, or 23.44% of slot bytes. Neither figure includes headers, unused slots, arena alignment or native allocations. Clarify the denominator when reporting percentages.

`1,048,576 / 16,384 = 64` is the nominal number of pools in an arena, not the number guaranteed available after alignment. Suppose a hypothetical pool reserves 48 bytes for metadata and is otherwise usable: `(16,384 - 48) // 64 = 255` slots, with 16 bytes left over. This example is an arithmetic model, not a verified C struct size guarantee. If a single surviving block prevents one pool from becoming empty, and that pool prevents release of its arena, a relatively small live footprint can keep a large region reserved. In the tagged 3.13.5 source, the empty-arena path also deliberately keeps the last available arena candidate rather than necessarily releasing every empty arena. The actual placement of objects cannot be inferred from `id()` or shallow sizes alone.

### D02 — Observe geometry without parsing a private ABI

```python
# D02
import subprocess
import sys

if (sys.implementation.name != "cpython" or not sys.executable
        or not hasattr(sys, "_debugmallocstats")):
    print("allocator stats unavailable")
else:
    result = subprocess.run(
        [sys.executable, "-I", "-S", "-B", "-c", "import sys; sys._debugmallocstats()"],
        capture_output=True, text=True, check=True, timeout=15,
    )
    for line in result.stderr.splitlines():
        if (line.startswith("Small block threshold") or "bytes/arena" in line
                or "unused pools *" in line or line.startswith("    0 ")):
            print(line.strip())
    if "bytes/arena" not in result.stderr or "unused pools *" not in result.stderr:
        print("pymalloc geometry not reported")
```

**Observed baseline output (selected diagnostic lines):**

```text
Small block threshold = 512, in 32 size classes.
0     16           1              24           997
2 arenas * 1048576 bytes/arena     =            2,097,152
47 unused pools * 16384 bytes      =              770,048
```

`sys._debugmallocstats()` emits implementation-specific diagnostic text to stderr. The output is not a stable machine-readable API and may differ or omit the pymalloc table when another allocator is active. This example filters a few human-readable lines; it is not a parser for production monitoring. Preserve the raw stderr locally for deeper investigation and label unavailable formats rather than inventing values. With custom allocators or different builds, the table cannot be treated as complete process accounting.

## 6. Fragmentation, retention and object reuse

Three memory problems can look similar at the OS level:

- **Live retention:** reachable objects continue accumulating because of application ownership, such as a global history, a cache with no eviction or captured closure state. A collector must not free objects still needed by the program.
- **Internal fragmentation:** slots are larger than the current request. Rounding, metadata and tails consume storage that cannot all hold user payload.
- **External fragmentation / stranded capacity:** free slots or pools exist but cannot satisfy the relevant sizes or cannot be returned as a whole because some storage remains live. Allocators can reuse them later; the reserved capacity need not equal currently allocated block bytes.

Consider two workloads with the same final live object count. One allocates and releases all records of a batch at once; the other keeps a sparse sample of records from each of many batches. The second may keep more arenas partially occupied. It is a hypothesis to test, not a guaranteed ordering of physical addresses. Separating long-lived metadata from short-lived work can make ownership easier to understand, but you cannot direct arbitrary Python objects into particular arenas using normal Python APIs.

Allocation overhead includes type construction, initialization, reference bookkeeping, slot rounding, allocator metadata, and occasionally acquiring pages. Deallocation may do additional work (element reference decrements, finalizers, weak-reference callbacks). A fast allocator may avoid frequent underlying calls but retain more capacity. Smaller batches may lower peak memory at the cost of more iteration and scheduling overhead. Memory reuse improves the chance that a later request can use existing capacity; it does not promise identical addresses, constant latency, or immediate RSS reduction.

**Key distinction:** returning storage to the allocator makes it available for reuse; returning pages to the OS reduces a different accounting layer. An allocator may retain unused memory in order to avoid repeated system work. A plateau after warm-up may be entirely acceptable if it is bounded and within the worker budget. A growing plateau across repeated identical workload cycles is worth investigating. Neither pattern alone establishes a leak.

## 7. Small integers, interning, free lists and identity

### 7.1 Small integer reuse and immortal objects

CPython's documented integer implementation keeps commonly used integers from -5 to 256 inclusive available for reuse. Arithmetic and conversion can therefore return a reference to an existing object for these values. The exact range is a CPython implementation property. Large integer literals can also share a code object's constants, which is a distinct compilation mechanism. To avoid confusing the two, construct integer values from text at runtime and keep both objects alive while comparing.

```python
# D03
for value in ("-6", "-5", "0", "256", "257", "10000"):
    left, right = int(value), int(value)
    assert left == right
    print(value, "equal:", left == right, "same object:", left is right)
```

**Observed baseline output:**

```text
-6 equal: True same object: False
-5 equal: True same object: True
0 equal: True same object: True
256 equal: True same object: True
257 equal: True same object: False
10000 equal: True same object: False
```

Do not turn the observed identity outcomes into application tests. Use `==` for numeric equality, and `is` for actual identity (for example `value is None` or a unique sentinel you created). Object identity is meaningful while an object is alive. After destruction, the runtime may reuse the former identity of an object for a different object. Holding integer identifiers after dropping all references does not establish ongoing object ownership.

CPython 3.12 introduced immortal objects (PEP 683). Selected shared objects are treated specially so their lifetime does not depend on ordinary reference-count updates. This can avoid some writes to frequently used shared metadata. Do not infer the actual number of owners from an immortal object's large reference count. Immortality, caching, constant deduplication and a reusable block are four distinct concepts. Not every cached object or interned string is immortal.

### 7.2 String interning

Interning canonicalizes equal strings to a shared representative under the interpreter's interning rules. This can help repeated lookup of a bounded vocabulary, e.g. field names that appear in a schema. It differs from ordinary string equality and from storing strings in your own cache. Python source identifiers are often interned by CPython; not every runtime-produced string is interned.

```python
# D04
import sys

left = "".join(["feature_", "score", "_v1"])
right = "".join(["feature_", "score", "_v1"])
assert left == right
print("before:", left is right)
a = sys.intern(left)
b = sys.intern(right)
assert a == b
print("after explicit intern:", a is b)
probe = getattr(sys, "_is_interned", None)
print("private intern-state probe:", probe(a) if callable(probe) else "unavailable")
```

**Observed baseline output:**

```text
before: False
after explicit intern: True
private intern-state probe: True
```

Use the returned representative, and keep a reference when the application needs the interned value. General interning does not make arbitrary strings immortal. The private probe in this example is CPython-specific (introduced in 3.13); absence does not mean the string is not interned. Do not intern every user identifier, full prompt, JSON payload or token string as a default memory optimization. An unbounded distinct vocabulary still creates objects and can increase memory costs; benchmark a fixed known vocabulary before deciding. Equality must remain correct whether interning occurs or not.

### 7.3 Type-specific free lists

An object free list is a small implementation-managed collection of storage left after objects of a particular kind have been destroyed, ready to be initialized for another object. It can avoid some general allocation overhead. The slot in a free list is not the same as a live object that the application can access; ordinary object lifetime has ended. Type-specific free lists and pymalloc's free blocks are different layers. For example, a list object can release its element-array storage while retaining its object header for reuse in a build with list free lists.

The tagged 3.13.5 list implementation has free-list paths conditional on build support. Full cyclic GC in 3.13 also clears a number of built-in free lists, with exceptions and implementation-dependent effects. You cannot assume that all free-list storage is drained or that the underlying allocator immediately releases arenas. Do not assert historical maximum free-list lengths as a portable tuning interface. Nor should you force `gc.collect()` on every allocation as a substitute for a proper workload design.

Compare the four mechanisms:

| Mechanism | What persists | Example use |
|---|---|---|
| Value cache | A live shared object | Small integer table |
| Intern table | Canonical equal string representation | Repeated bounded schema keys |
| Type free list | Reusable type-specific storage | Reinitialize a new object of an eligible type |
| Allocator free blocks | Raw available slots / pools | Serve a future allocation of a fitting size |

## 8. Reference management and cyclic garbage collection

CPython's conventional reference-counting mechanism normally destroys many ordinary objects when their last strong reference is gone. A strong reference participates in keeping the object alive. A weak reference observes an object's lifetime without serving as an ordinary strong owner. A cycle occurs when a group of objects refers to itself directly or indirectly. Removing an external name can leave that group internally connected, so reference counting alone is insufficient. The cyclic collector detects unreachable tracked cycles. Other Python implementations may use different lifetime strategies; do not rely on immediate finalization for application correctness. Explicit context managers remain appropriate for resources such as file handles.

### D05 — Observe reachability and cycles separately

```python
# D05
import gc
import weakref

class Node:
    pass

was_enabled = gc.isenabled()
gc.disable()  # local disposable process only
try:
    node = Node()
    alias = node
    ref = weakref.ref(node)
    del node
    assert ref() is alias
    del alias
    print("ordinary object gone:", ref() is None)

    cycle = Node()
    cycle.link = cycle
    cycle_ref = weakref.ref(cycle)
    del cycle
    print("cycle before explicit collection:", cycle_ref() is not None)
    gc.collect()
    print("cycle after explicit collection:", cycle_ref() is None)
    assert cycle_ref() is None
finally:
    gc.collect()
    if was_enabled:
        gc.enable()
    else:
        gc.disable()
```

**Observed baseline output:**

```text
ordinary object gone: True
cycle before explicit collection: True
cycle after explicit collection: True
```

The weak-reference test demonstrates logical lifetime, not memory pages. Disabling automatic cyclic GC does not disable reference counting. The explicit collection in the example works even while automatic collection is disabled. The prior GC state is restored. In normal applications avoid changing the global collector policy without measured justification; this example uses a fresh process and a bounded graph. CPython 3.13 exposes three generations and full collection via `gc.collect()`; later releases change collection policies. The lesson does not tune generation thresholds. `gc.get_objects()` lists tracked objects, not all allocated objects, and its returned list can itself retain them. Avoid large unbounded graph inspections or debugging flags that accumulate garbage in production.

## 9. Measurement layers: choose the question before the tool

| Measurement | What it answers | What it cannot establish |
|---|---|---|
| `len`, application counters | Number of logical entries | Byte cost of those entries |
| `sys.getsizeof(obj)` | Shallow size as reported by that type | Transitive ownership, allocated-slot rounding, process footprint |
| `tracemalloc` current / peak | Tracked allocation bytes after tracing starts | Entire process memory or all native/GPU allocations |
| `tracemalloc` snapshots | Allocation-site aggregates and differences | Which current reference is retaining a particular object |
| `sys._debugmallocstats()` | Selected allocator statistics and free-list details | Complete accounting of all process regions; stable output format |
| `sys.getallocatedblocks()` | CPython count of allocated interpreter memory blocks when available | Bytes, logical object count or universally comparable results |
| Current RSS | Resident physical pages attributed to a process at sampling time | Unique/private ownership, live Python object graph, GPU memory |
| Peak RSS | Maximum reported resident footprint over the measurement lifetime | Current residency or later shrinkage |
| VMS / virtual size | Virtual address space mappings | Physical memory currently in use |

RSS can count shared pages in multiple processes, and a reserved virtual mapping need not be fully resident. USS and PSS, where available through suitable system tooling, attempt to describe private and proportionately shared residency. They answer different questions from RSS and may have different permissions and measurement costs. A cgroup or container memory budget is another accounting layer; it is not obtained by summing shallow Python object sizes. Native buffers from numerical libraries and device memory need their own supported instrumentation. Module 21 owns deeper profiling tools and benchmarking.

### Tracing API essentials

Use `tracemalloc.start(nframe=1)` before the workload of interest. More traceback frames may help identify call chains but add overhead. `get_traced_memory()` returns `(current, peak)` in bytes. `reset_peak()` resets the recorded peak to the current tracked size without removing traces. `take_snapshot()` captures tracked allocations; `compare_to(previous, 'lineno')` groups differences at allocation sites. An optional filter can narrow results to trusted local code. A trace captured before startup does not appear retrospectively. `stop()` removes the instrumentation and clears traces, so do not stop a tracer owned by another part of the application. `get_tracemalloc_memory()` reports the tracing machinery's own storage. Snapshot analysis allocates Python objects too, so plan the order of measurement.

A snapshot is not a profiler of all allocation events ever made: a block already freed at snapshot time is generally absent. Peak answers a different question. A negative `size_diff` means fewer bytes attributed to the grouping, not negative memory use. Distinct allocation sites can cancel each other in a total. A site tells where a tracked block was allocated, not necessarily where it is retained.

### D06 — Compare allocation, deletion and snapshots

```python
# D06
import gc
import sys
import tracemalloc

if tracemalloc.is_tracing():
    raise RuntimeError("use a fresh process without pre-existing tracing")
tracemalloc.start(1)
try:
    before = tracemalloc.take_snapshot()
    baseline, _ = tracemalloc.get_traced_memory()
    tracemalloc.reset_peak()
    values = [str(i) for i in range(5000)]
    live, peak = tracemalloc.get_traced_memory()
    shallow = sys.getsizeof(values)
    during = tracemalloc.take_snapshot()
    del values
    gc.collect()
    after = tracemalloc.take_snapshot()
    released, _ = tracemalloc.get_traced_memory()
    local = tracemalloc.Filter(True, __file__)
    changes = during.filter_traces([local]).compare_to(before.filter_traces([local]), "lineno")
    released_changes = after.filter_traces([local]).compare_to(during.filter_traces([local]), "lineno")
    print("shallow list bytes:", shallow)
    print("baseline/live/peak/after bytes:", baseline, live, peak, released)
    print("local snapshot net change bytes:", sum(x.size_diff for x in changes))
    print("local snapshot release net change bytes:", sum(x.size_diff for x in released_changes))
    assert peak >= live >= 0
    print("trace bookkeeping bytes:", tracemalloc.get_tracemalloc_memory())
finally:
    tracemalloc.stop()
```

**Observed baseline output:**

```text
shallow list bytes: 41880
baseline/live/peak/after bytes: 656 266434 266538 2228
local snapshot net change bytes: 265870
local snapshot release net change bytes: -265714
trace bookkeeping bytes: 18128
```

Predict: the list is shallow; constructing strings adds tracked storage; deleting the list releases the references to its elements. Snapshots and printed results may leave their own allocations behind, so the final number is not expected to be exactly zero. The sum of snapshot differences is limited to the selected script and grouping; it is not equivalent to current process memory. The traced peak is measured before taking the later snapshot, so it is the peak through that measurement point, not the entire script's peak. Record your output rather than using these exact numbers as test expectations.

## 10. Compare live allocation and resident memory

Linux exposes a current RSS estimate for the calling process in `/proc/self/status` under `VmRSS` (expressed in KiB despite the `kB` label). This accounting can be approximate and sampling-sensitive. The demonstration uses only the current process, not other users' processes. On hosts without that file or usable permissions, return `None`. Do not treat `resource.getrusage(...).ru_maxrss` as a current RSS substitute: it is a peak, and units vary by platform (Linux reports KiB; check the target OS documentation rather than blindly applying the Linux conversion). On Windows use a supported process-metrics library in a separately verified environment when required, not a guessed conversion.

### D07 — Resident-memory and tracked-memory phases

```python
# D07
import gc
import sys
import tracemalloc
from pathlib import Path

def current_rss_bytes():
    if not sys.platform.startswith("linux"):
        return None
    try:
        with Path("/proc/self/status").open(encoding="ascii", errors="replace") as stream:
            for line in stream:
                if line.startswith("VmRSS:"):
                    fields = line.split()
                    if len(fields) == 3 and fields[2] == "kB":
                        return int(fields[1]) * 1024
    except (OSError, ValueError):
        return None
    return None

def sample(label):
    current, peak = tracemalloc.get_traced_memory()
    print(label, "traced current/peak:", current, peak, "RSS bytes:", current_rss_bytes())

if tracemalloc.is_tracing():
    raise RuntimeError("fresh process required")
tracemalloc.start()
try:
    sample("baseline")
    records = [bytearray(200) for _ in range(20000)]
    sample("allocated")
    survivors = records[::1000]
    del records
    gc.collect()
    print("survivors:", len(survivors))
    sample("sparse survivors")
    del survivors
    gc.collect()
    sample("released")
finally:
    tracemalloc.stop()
```

**Observed baseline output:**

```text
baseline traced current/peak: 0 0 RSS bytes: 8519680
allocated traced current/peak: 5331121 5331193 RSS bytes: 18432000
survivors: 20
sparse survivors traced current/peak: 22948 5341989 RSS bytes: 17903616
released traced current/peak: 17858 5341989 RSS bytes: 13762560
```

There are twenty surviving payload objects after taking every thousandth element. The surviving list owns those objects even after the original list is deleted. The experiment cannot prove that each survivor occupies a different arena. RSS contains the interpreter itself, tracing metadata and allocations not represented by the traced current. It may remain elevated, fall, or fluctuate. A difference `RSS - traced current` is not an exact estimate of allocator fragmentation: the metrics have different scopes and sampling times. A full GC run may influence free lists and memory overhead, but no monotonic RSS reduction is promised. Repeat in fresh processes and compare several runs rather than assuming this observation generalizes. In a second site-enabled run of the same code, the starting RSS was 97,832,960 bytes, rather than 8,519,680 bytes in the no-site run. This is an environment-dependent observation, not proof of a specific site package causing the difference. Startup state matters; do not mix the rows into a single workload comparison.

## 11. Version-aware allocator configuration and free threading

Do not identify the allocator solely from the Python version. The interpreter implementation, build flags, startup choices, and native extension behavior all matter. `sysconfig.get_config_var` reports build information (which may be absent on some installations); it is not an API that universally identifies the currently active allocator. Use a controlled startup configuration and observations together.

| Configuration | What to expect | Verification boundary |
|---|---|---|
| Conventional CPython 3.13 with pymalloc, default | Raw C allocation; Mem/Obj pymalloc | Tested baseline below |
| Conventional 3.13 with `PYTHONMALLOC=malloc` | C allocator for all three domains | Tested on baseline in fresh process |
| Conventional 3.13 with mimalloc built in and selected | Mem/Obj mimalloc, Raw C allocator in tagged 3.13.5 | Controlled startup trial below |
| Conventional 3.13 debug allocator setting | Additional integrity checks and metadata around allocation | Trial using `pymalloc_debug` when supported; not a debug interpreter build |
| 3.13 free-threaded build | Mem/Obj require mimalloc, Raw uses C allocation in tagged 3.13.5 defaults | Documentation/source, not run here |
| 3.14 free-threaded build | Different implementation; documented default table uses mimalloc in all domains | Documentation only; no transfer of 3.13 raw-domain assumptions |
| Alternative implementations | May use completely different object representations, GC and allocator strategies | Do not assume pymalloc exists |

Free-threaded CPython 3.13 is an experimental optional build. Its memory management is designed to support execution of Python threads without a single global interpreter lock, using different reference-management and allocation mechanisms. In the tagged 3.13.5 allocator implementation the free-threaded defaults select mimalloc for Mem and Obj; the object allocator uses specialized paths. Thread-local heaps and deferred reclamation mechanisms address concurrency-related costs and safety, so lifetime and retention observations from conventional CPython should not automatically be extrapolated. The next lesson owns thread state and GIL mechanisms in detail. A free-threaded-capable build may have the GIL enabled at runtime; build flags and the live state probe from File 08 answer different questions. Re-enabling the GIL does not transform a free-threaded executable into a conventional one. Native extensions need appropriate object allocation and reference ownership contracts; 3.14 documentation explicitly requires object allocations to use the object domain and non-object buffers not to use it in free-threaded builds.

`PYTHONMALLOC` is interpreted at startup. Do not change it in `os.environ` in a running program and claim the allocator has been replaced. Debug allocator modes are diagnostic options, not a speed optimization; they add overhead and help catch invalid domain use or overwritten allocation boundaries in native code. A debug allocator can be enabled on a release build. A debug build and an allocator debug mode are distinct. Do not trigger corruption intentionally to test these mechanisms. `PYTHONMALLOCSTATS` can emit verbose pymalloc statistics at arena creation and interpreter shutdown; avoid using it routinely in production.

### D08 — Compare controlled allocator startup choices

This experiment uses only a fixed child program and fixed synthetic workload. It runs without `-I` and `-E` so the environment setting takes effect. `-P` avoids prepending potentially unsafe paths; `-S` skips site initialization. Only run with an owned, trusted interpreter. Do not copy the entire parent environment or accept arbitrary allocator names from a request. The small Windows system-directory variables are passed only when present; no values are printed. The experiment checks observed support rather than trying to force unsupported modes on a free-threaded build.

```python
# D08
import json
import os
import subprocess
import sys
import sysconfig

if (sys.implementation.name != "cpython" or sys.version_info[:2] != (3, 13)
        or sysconfig.get_config_var("Py_GIL_DISABLED") != 0 or not sys.executable):
    print("comparison not applicable to this baseline")
else:
    child = '''import json, sys, tracemalloc
tracemalloc.start()
try:
    data = [bytearray(80) for _ in range(2000)]
    current, peak = tracemalloc.get_traced_memory()
    print(json.dumps({"records": len(data), "current": current, "peak": peak}))
finally:
    tracemalloc.stop()
if hasattr(sys, "_debugmallocstats"):
    sys._debugmallocstats()
'''
    modes = ["default", "malloc"]
    if sysconfig.get_config_var("WITH_PYMALLOC") == 1:
        modes.append("pymalloc_debug")
    if sysconfig.get_config_var("WITH_MIMALLOC") == 1:
        modes.append("mimalloc")
    for mode in modes:
        env = {key: os.environ[key] for key in ("SYSTEMROOT", "WINDIR") if key in os.environ}
        env["PYTHONMALLOC"] = mode
        result = subprocess.run([sys.executable, "-P", "-S", "-B", "-c", child],
                                env=env, capture_output=True, text=True, timeout=20)
        if result.returncode:
            print(mode, "startup or workload failed; code:", result.returncode)
            continue
        row = json.loads(result.stdout)
        assert row["records"] == 2000 and row["peak"] >= row["current"] >= 0
        # Both allocators can print a small-block heading in CPython 3.13.5.
        if "Medium block threshold" in result.stderr and "Bytes Committed" in result.stderr:
            format_hint = "mimalloc-format"
        elif "bytes/arena" in result.stderr and "unused pools *" in result.stderr:
            format_hint = "pymalloc-format"
        else:
            format_hint = "not reported"
        print(mode, row, "diagnostic format:", format_hint)
```

**Observed baseline output:**

```text
default {'records': 2000, 'current': 290528, 'peak': 290528} diagnostic format: pymalloc-format
malloc {'records': 2000, 'current': 290528, 'peak': 290528} diagnostic format: not reported
pymalloc_debug {'records': 2000, 'current': 290528, 'peak': 290528} diagnostic format: pymalloc-format
mimalloc {'records': 2000, 'current': 290528, 'peak': 290528} diagnostic format: mimalloc-format
```

Both allocators emit a small-block heading in the tested release; that heading alone cannot distinguish them. The selected markers match the two different formatting paths in the tagged source. A diagnostic format hint is not a stable allocator-identification API; the controlled startup and the observed format support the interpretation together. `not reported` does not mean zero allocated memory. The data count is the same in all successful rows. Trace sizes can be similar even with different reservation behavior and debug overhead, because the tracing layer reports a different quantity. This experiment verifies startup and basic workload behavior only. It does not establish that a mode is faster or safer in production, or that every platform supports it. Do not use an unsupported configuration as a fallback without investigation. For a failed startup, keep a local redacted error report and compare documented build capability and options.

### Source-reading exercise (specialist awareness)

Open the exact tag of the interpreter being studied. For 3.13.5, the functional reference is [Objects/obmalloc.c at v3.13.5](https://github.com/python/cpython/blob/v3.13.5/Objects/obmalloc.c). Search for `PYRAW_ALLOC`, `PYMEM_ALLOC`, `PYOBJ_ALLOC`, `pymalloc_alloc`, `_PyObject_Malloc`, `pymalloc_free`, and `insert_to_freepool`. Follow one successful small-block request and one fallback. Draw an arrow from a freed block to the available list; identify the condition permitting arena release and why the last fully free candidate can be retained. The tagged [Objects/listobject.c](https://github.com/python/cpython/blob/v3.13.5/Objects/listobject.c) contains `list_dealloc`; identify where element references are decremented, element storage is released and the exact-list free-list path is selected when compiled in. Do not copy C code or memorize private struct definitions. If a header is inaccessible, use observed geometry and public API documentation; record the source gap. Do not claim to have examined a source file merely because its link exists.

## 12. Allocation cost and performance trade-offs

Distinguish the time for allocation, initialization, application work, deallocation and garbage collection. The fast path in a small-block allocator can often use an already available slot, while a slow path may acquire a pool or larger region. Neither Python nor CPython promises a constant time for every allocation. Creating a `bytearray(n)` also initializes its bytes; that work scales with the payload. A list of `n` distinct fixed-size records consumes O(n) logical storage, plus implementation-dependent overhead. Growing containers can reserve extra capacity to amortize growth costs. Deleting a list containing `n` references can require O(n) element-release work; a finalizer may add arbitrary application behavior. Streaming fixed-size batches can bound live working-set space to O(batch_size) rather than O(total_records) when the algorithm does not keep the earlier results.

For example, suppose an input stage handles 100,000 records, each holding 200 payload bytes (illustrative, not measured). Retaining all payloads requires at least 20,000,000 bytes (about 19.07 MiB) before object headers and references. Processing 2,000 at a time with no retention reduces simultaneous payload to 400,000 bytes (about 0.38 MiB). The 50-fold logical payload reduction does not guarantee a 50-fold RSS reduction. The runtime's baseline and allocator reservation remain; scheduling, I/O, transient copies and model buffers can dominate. Establish a correctness baseline first and measure actual throughput and peak memory under realistic data. A worker using less memory may allow more concurrent work, but increased concurrency may then increase pressure again.

### D09 — A modest churn benchmark

Use a separate process without tracing or debug instrumentation for timing. The two implementations below produce the same integer checksum but allocate different amounts of temporary payload at the same time. This is an algorithmic lifetime comparison, not an isolated measurement of allocator throughput. There is no assertion that either mode must be faster.

```python
# D09
import statistics
import timeit

N = 4000
SIZE = 64

def whole_batch():
    data = [bytearray(SIZE) for _ in range(N)]
    return sum(len(item) for item in data)

def streaming():
    return sum(len(bytearray(SIZE)) for _ in range(N))

assert whole_batch() == streaming() == N * SIZE
for name, fn in (("whole", whole_batch), ("stream", streaming)):
    fn()  # bounded warm-up
    samples = timeit.repeat(fn, repeat=5, number=10)
    ms = [round(t * 1000 / 10, 3) for t in samples]
    print(name, "ms/call:", ms, "median:", round(statistics.median(samples) * 100, 3))
```

**Observed baseline output (one five-repeat run):**

```text
whole ms/call: [0.345, 0.308, 0.316, 0.375, 0.331] median: 0.331
stream ms/call: [0.282, 0.291, 0.281, 0.317, 0.268] median: 0.282
```

`timeit` temporarily disables automatic GC by default; that is a methodology choice that can change results for cyclic workloads. Here no intentional cycles are created. Each sample times ten calls, so seconds multiplied by 1000 then divided by ten gives milliseconds per call. The median is calculated from unrounded observations. Both variants allocate the same number of payload objects but differ in lifetime and iteration overhead. The timed results measure the whole functions, not just the allocator. In the separate site-enabled trial, the medians were 0.363 ms for whole and 0.391 ms for stream, reversing the ordering of the no-site run. This small benchmark does not certify deployment performance; run realistic inputs, alternate run order, isolate workloads in separate processes if comparing allocators, and report dispersion and configuration. Do not mix traced timing with uninstrumented timing or optimize solely on the number of Python bytecode instructions.

## 13. Systematic memory diagnosis and decision procedure

Begin with a concrete symptom: "the worker's RSS rises by 30 MiB after every 100 batches" is testable; "Python leaks memory" is not. Specify the workload, warm-up, duration, concurrency, container budget and what counts as normal. Record baseline and phase observations in a fresh process, including logical object counts, relevant traced bytes and RSS when supported. Compare both end-of-batch and peak measurements; the point at which a sample is taken matters.

| Symptom | Candidate explanations | Next evidence / proportionate action |
|---|---|---|
| Entries and traced current grow together | Retained application history or unbounded cache | Review ownership graph and cache policy; add count/eviction tests |
| Traced current falls but RSS remains elevated | Allocator capacity, native memory, tracer overhead, page residency | Repeat cycles and inspect arena statistics; investigate native metrics if needed |
| No logical growth but allocation peak spikes | Large temporary batches, copies or conversions | Reduce transient lifetime; compare with same output and throughput |
| Cycles survive until collection | Unreachable tracked cycles | Confirm with bounded weak-reference experiment; inspect lifecycle rather than blindly tuning GC |
| RSS grows but traces appear flat | Native buffers, mappings, additional threads or early allocations | Use suitable native/process metrics and start tracing earlier in a controlled reproduction |
| Small int identity tests differ | Constant deduplication, implementation-specific cache, object lifetime | Replace incorrect `is` with `==`; test semantics across versions |
| Pymalloc stats absent | Non-CPython, different allocator, unsupported diagnostic API | Verify runtime and startup; report unavailable rather than zero |

A useful diagnosis is an evidence-backed hypothesis followed by a minimal falsification experiment. Example: if retention of earlier batches is suspected, remove only the unnecessary strong owner while preserving the functional checksum; verify counts fall and output remains identical. If RSS remains high, do not reintroduce the owner solely to make an RSS chart look similar. If retained bytes stay high, inspect allocation sites and find the logical owner. Heap inspection may expose data and create extra references, so use synthetic fixtures, approved scope and minimal reports. If a workload reaches a real memory limit, a production service needs admission control, bounded queues, failure recovery and possibly worker recycling; none of those is a substitute for fixing an identified correctness defect. Module 18 and later platform disciplines own full production policies.

## 14. Guided integrated laboratory — bounded batch memory investigation

### 14.1 Requirements and architecture

You are debugging a synthetic model-preprocessing worker that computes the total number of payload bytes processed. Two policies have the same intended result. The intentionally retaining policy keeps earlier batches until the final sample; the streaming policy should release them between batches. Both must release all temporary references before returning. You will produce a compact structured report, without real model data, process paths, environment dumps or payload contents.

```text
validated small configuration
       -> generate fixed-size synthetic batches
       -> compute deterministic byte checksum
       -> retain or release according to explicit policy
       -> sample logical count and traced current/peak per batch
       -> clear history -> full collection -> sample final state
       -> stop owned tracing -> return bounded report
```

Contract: `rounds` is an exact integer in 1..8; `batch_size` in 1..2,000; `payload_size` in 1..512. `retain` is exactly bool. At maximum, payload alone is 8 × 2,000 × 512 = 8,192,000 bytes (7.8125 MiB), not a complete process-memory bound. No untrusted external allocation sizes are accepted. The lab assumes exclusive ownership of tracing in a single-threaded disposable process and rejects an existing tracer. In real services this global instrumentation requires coordination. Each phase report records only scalar values; no references to the payloads are returned. The postcondition is the intended total, correct logical counts, release of owned references, and restoration of tracer ownership even on failure. No precise RSS or traced-byte value is part of the functional contract.

### 14.2 Implementation

Save the following as `memory_lab.py` in your disposable working directory. The helper generates distinct mutable payloads; avoid replacing it with `[bytearray(size)] * count`, which creates aliases and changes workload semantics. Review the code before running.

```python
# LAB: memory_lab.py
import gc
import json
import sys
import tracemalloc


def _bounded_int(name, value, upper):
    if type(value) is not int or not 1 <= value <= upper:
        raise ValueError(f"{name} must be an integer in 1..{upper}")


def _make_batch(count, size):
    return [bytearray(size) for _ in range(count)]


def _sample(phase, live_records):
    current, peak = tracemalloc.get_traced_memory()
    return {"phase": phase, "live_records": live_records,
            "current_bytes": current, "peak_bytes": peak}


def measure(rounds=4, batch_size=1000, payload_size=128, *, retain=False):
    _bounded_int("rounds", rounds, 8)
    _bounded_int("batch_size", batch_size, 2000)
    _bounded_int("payload_size", payload_size, 512)
    if type(retain) is not bool:
        raise ValueError("retain must be a bool")
    if tracemalloc.is_tracing():
        raise RuntimeError("experiment requires exclusive tracing ownership")

    history = []
    batch = []
    samples = []
    total = 0
    retained_count = 0
    tracemalloc.start(1)
    try:
        samples.append(_sample("baseline", 0))
        for index in range(rounds):
            batch = _make_batch(batch_size, payload_size)
            total += sum(map(len, batch))
            if retain:
                history.append(batch)
                retained_count += len(batch)
            batch = []  # release the current local owner in both policies
            samples.append(_sample(f"batch_{index + 1}", retained_count))
        history.clear()
        retained_count = 0
        gc.collect()
        samples.append(_sample("released", retained_count))
        return {"implementation": sys.implementation.name,
                "version": list(sys.version_info[:3]),
                "retain": retain, "processed_bytes": total, "samples": samples}
    finally:
        batch.clear()
        history.clear()
        tracemalloc.stop()


if __name__ == "__main__":
    print(json.dumps({"streaming": measure(), "retaining": measure(retain=True)}, indent=2))
```

Run `python -I -S -B memory_lab.py`. The script does not require imports from its own directory; isolated mode is appropriate. It returns two reports. `retained_count` is the logical number of entries in history between batches, not a census of all objects. The input checks precede tracer activation. The `finally` block also runs if allocation, collection or report construction raises. A partially constructed local batch is discarded as the stack unwinds; a retained batch in history is explicitly cleared. If you are using external instrumentation, do not call this function; it refuses to stop tracing that it does not own.

**Observed baseline report summary (scalar values extracted from the actual CLI run):**

| Policy | Phase | Logical retained records | Traced current (B) | Traced peak (B) |
|---|---|---:|---:|---:|
| streaming | baseline | 0 | 0 | 0 |
| streaming | batch_1 | 0 | 272 | 194116 |
| streaming | batch_2 | 0 | 504 | 194380 |
| streaming | batch_3 | 0 | 736 | 194612 |
| streaming | batch_4 | 0 | 1032 | 194908 |
| streaming | released | 0 | 1272 | 194908 |
| retaining | baseline | 0 | 0 | 0 |
| retaining | batch_1 | 1000 | 194304 | 194346 |
| retaining | batch_2 | 2000 | 388488 | 388532 |
| retaining | batch_3 | 3000 | 582672 | 582716 |
| retaining | batch_4 | 4000 | 776856 | 776900 |
| retaining | released | 0 | 1592 | 777136 |

Compare counts at each batch boundary. In retaining mode history accumulates 1,000, 2,000, 3,000, 4,000 objects and is cleared at the end. The streaming mode has zero historical records at each boundary. Both processed 512,000 bytes. The peak includes temporary allocations and instrumentation; the final traced bytes may include the report itself. Neither value is guaranteed on another machine. The CLI runs the two scenarios sequentially, so allocator warm-up may affect the second. This is sufficient to demonstrate logical lifetime and collect indicative tracing data, not a controlled allocator speed comparison. For a performance decision run each policy in separate fresh processes with counterbalanced order and untraced timing.

### 14.3 Automated correctness and cleanup tests

Save this next block as `test_memory_lab.py` alongside `memory_lab.py`. Tests are part of the experiment, not an optional afterthought. They use a weak-referenceable synthetic payload for the ownership checks because ordinary `bytearray` objects cannot be weak-referenced; the production specimen still uses real bytearrays. No exact allocation values or addresses are asserted. Avoid changing tests to match incorrect behavior.

```python
# TEST: test_memory_lab.py
import gc
import tracemalloc
import unittest
import weakref
from unittest.mock import patch
import memory_lab as lab


class Payload:
    def __init__(self, size):
        self.size = size
    def __len__(self):
        return self.size


class MemoryLabTests(unittest.TestCase):
    def test_same_checksum(self):
        for retain in (False, True):
            report = lab.measure(3, 7, 11, retain=retain)
            self.assertEqual(report["processed_bytes"], 231)
            self.assertIs(report["retain"], retain)

    def test_phase_counts(self):
        for retain, counts in ((False, [0, 0, 0, 0, 0]),
                               (True, [0, 4, 8, 12, 0])):
            report = lab.measure(3, 4, 8, retain=retain)
            self.assertEqual([r["live_records"] for r in report["samples"]], counts)
            self.assertEqual([r["phase"] for r in report["samples"]],
                             ["baseline", "batch_1", "batch_2", "batch_3", "released"])

    def test_measurement_invariants(self):
        report = lab.measure(2, 2, 4)
        for row in report["samples"]:
            self.assertGreaterEqual(row["current_bytes"], 0)
            self.assertGreaterEqual(row["peak_bytes"], row["current_bytes"])
        peaks = [r["peak_bytes"] for r in report["samples"]]
        self.assertEqual(peaks, sorted(peaks))
        self.assertFalse(tracemalloc.is_tracing())

    def test_invalid_configuration(self):
        for kwargs in ({"rounds": 0}, {"rounds": 9}, {"batch_size": True},
                       {"batch_size": 2001}, {"payload_size": 513},
                       {"payload_size": 1.0}, {"retain": 1}):
            with self.subTest(kwargs=kwargs), self.assertRaises(ValueError):
                lab.measure(**kwargs)
        self.assertFalse(tracemalloc.is_tracing())

    def test_does_not_stop_external_tracer(self):
        tracemalloc.start()
        try:
            with self.assertRaises(RuntimeError):
                lab.measure()
            self.assertTrue(tracemalloc.is_tracing())
        finally:
            tracemalloc.stop()

    def test_owner_lifetime(self):
        for retain in (False, True):
            refs = []
            counts_before_each_batch = []
            def factory(count, size):
                counts_before_each_batch.append(sum(r() is not None for r in refs))
                data = [Payload(size) for _ in range(count)]
                refs.extend(weakref.ref(x) for x in data)
                return data
            with patch.object(lab, "_make_batch", side_effect=factory):
                lab.measure(3, 2, 5, retain=retain)
            gc.collect()
            self.assertEqual(counts_before_each_batch, [0, 2, 4] if retain else [0, 0, 0])
            self.assertTrue(all(r() is None for r in refs))

    def test_cleanup_on_failure(self):
        refs = []
        def factory(count, size):
            if refs:
                raise RuntimeError("synthetic allocation failure")
            data = [Payload(size) for _ in range(count)]
            refs.extend(weakref.ref(x) for x in data)
            return data
        with patch.object(lab, "_make_batch", side_effect=factory):
            with self.assertRaisesRegex(RuntimeError, "synthetic"):
                lab.measure(2, 3, 5, retain=True)
        gc.collect()
        self.assertTrue(all(r() is None for r in refs))
        self.assertFalse(tracemalloc.is_tracing())


if __name__ == "__main__":
    unittest.main()
```

Run from the directory containing both scripts using `python -S -B -m unittest -v test_memory_lab`. Do **not** use `-I` for this command: the test needs to import the trusted local module. Use only your owned directory and a known interpreter. On a shared machine, prefer a controlled child environment and verify the imported origin as in File 04. The seven test methods cover behavior, measurement invariants, validation, ownership and exception cleanup. The weak-reference counts between allocations specifically test conventional CPython behavior; if you explore another implementation with delayed collection, adapt the experimental method (not the original baseline expectations) and report its difference.

### 14.4 Guided defect detection and acceptance

Before looking at a fix, introduce a local mutation in a disposable copy: change `if retain:` in the allocation loop to `if True:`. Predict which tests fail and why the checksum alone cannot detect it. Run the entire suite; restore the exact original code and run again. Do not edit the assertions to let the mutation pass. The instructor baseline mutation was detected; reproduce it yourself. Keep the failing and restored logs separately.

Acceptance: both policies process the same payload count; the samples match the policy's logical ownership; invalid bounds and bool-as-int inputs fail before allocation; another tracer remains untouched; synthetic allocation failure leaves no payload owner or running tracer; no exact RSS claims or secrets appear in the report. Independently explain why the retained-byte and RSS values are diagnostics, not contractual guarantees. Add one additional meaningful test (e.g., boundary `rounds=1` and `payload_size=1`) before completing the lab.

## 15. Independent programming exercises (no complete solutions)

Complete each without AI first. Write requirements and tests before implementation, predict outputs, run in fresh processes, and record actual findings. Full solutions are intentionally withheld.

### E01 — Size-class calculator

Implement a pure function for the observed conventional 3.13.5 model, `classify(request_bytes)`. Return rounded bytes, index and padding for exact integer requests in 1..512, and an explicit `outside_small_model` status for 513..4096. Reject 0, negatives, bool, non-integers and values above 4096. Do not claim you have written a real allocator. Make the geometry a named constant and include an explanation of why the model is not valid for mimalloc or an arbitrary build. Test 1, 16, 17, 49, 511, 512, 513 and all failure classes. For 49 expect 64, index 3, padding 15. Verify by hand and use an integer calculation; do not derive expected values by calling the same implementation.

### E02 — Bounded vocabulary and identity review

Design a normalizer for a trusted fixed vocabulary of four schema field names. Compare ordinary equality-based lookup against a bounded canonicalization scheme using `sys.intern` or an explicit map. Reject unknown labels before canonicalization; do not log the supplied string. Use a bounded synthetic sequence of 1,000 equal-but-separately-constructed labels and compare shallow sizes and traced allocation observations. Test equal content, unknown labels, empty values, and incorrect types. Correctness must not depend on whether the strings share identity. Explain when ordinary dictionary lookup is already sufficient, and report tracing limits and any timing trade-off without claiming universal gains.

### E03 — Sparse-survivor investigation

Extend D07 to perform three fresh-process workloads with equal total input and distinct retention schedules: release all, keep one per batch until end, and keep every tenth record until end. Bound the maximum to 10,000 payloads of 128 bytes. Capture phase counts, tracked current/peak and optional RSS; if no RSS is available report `None` and continue. Preserve workload checksum. Compare two repeats of each scenario. Tests must verify counts, equality of processed bytes, missing metric behavior and cleanup. Explain why a larger RSS with smaller live counts could arise and what additional allocator evidence would help; do not attempt to force specific addresses or allocate until a machine fails.

### E04 — Bounded memory regression for a streaming preprocessing function

Create a synthetic iterator of up to 2,000 records with bounded payload. Implement a streaming reduction and a deliberately history-retaining version, both returning identical results. Write a no-AI regression test that detects the unnecessary historical owner (e.g., via weak-referenceable test objects and count instrumentation). Include an exceptional record and demonstrate cleanup. Record a traced peak from a separate run, not a hardcoded byte budget copied from the instructor. If you propose a memory budget, justify headroom, measurement repeatability and environment restrictions; test the policy logic separately from the noisy metric. Mutate the streaming version to retain earlier records and prove that at least one test fails. Restore and independently defend the fix. Submit a short architecture decision record explaining lifetime, complexity, portability and the reason an allocator swap was not the first intervention.

## 16. Real-world engineering transfer and boundaries

| Domain | Example problem | Evidence-driven response |
|---|---|---|
| Backend / software engineering | Request history grows across requests | Add explicit ownership and bounded caches; compare per-request counts and post-request traces |
| Data engineering | A CSV pipeline builds a list of all decoded rows | Stream chunks or aggregate incrementally, preserve output and measure peak |
| Machine learning | Dataset preprocessing creates many Python metadata objects | Separate logical metadata ownership from native arrays; compare batch sizes with same data and model quality |
| MLOps / platform | Worker RSS grows on warm-up then plateaus | Establish a baseline, steady-state capacity and memory budget; avoid restart loops based solely on initial growth |
| Generative AI and agents | Long conversation traces, tool results and embeddings remain referenced | Cap history according to product requirements; test eviction and preserve relevant state; inspect native/device allocations separately |
| AI infrastructure | Model weights or KV cache consume large device memory | Use framework and accelerator metrics; do not infer device allocation from CPython object size or trace totals |

If a model-serving worker has 500 MiB RSS and a tracing session shows 30 MiB current, the difference is not 470 MiB of pymalloc waste. The worker may include shared libraries, native tensor allocations, stacks, memory maps and reserved capacity, as well as tracing overhead. GPU allocations are not simply process RSS. Inspect the correct subsystem, use permitted synthetic reproductions and measure performance against the actual deployment constraints. An allocator experiment may be worthwhile after evidence implicates allocation patterns and after compatibility and rollback are understood. Choose simpler lifetime improvements first when they satisfy the requirements.

## 17. Assessment, misconceptions and independent AI-code review

Answer closed-notes, then reproduce a small observation. The answer checkpoints are abbreviated, not substitutes for a written defense.

| Question | Answer checkpoint |
|---|---|
| 1. What does a memory allocator provide? | Storage blocks, not application object semantics |
| 2. Why are list elements not inline full objects? | List stores references; elements have their own storage |
| 3. What are the three allocation domains? | Raw, Mem, Obj; matching allocation/free contracts |
| 4. Which layer initializes a Python object? | Type/object construction code; allocator provides storage |
| 5. What does the 512-byte limit apply to? | Request reaching pymalloc, not the user payload length |
| 6. For 65 bytes, what is the baseline model class? | 80 bytes, index 4, padding 15 |
| 7. Distinguish pool and arena. | Pool groups slots; arena provides region for pools |
| 8. Why might a single survivor prevent arena release? | Outstanding blocks prevent pool/arena becoming completely unused |
| 9. Distinguish value cache and free list. | Live shared representative versus reusable storage after object lifetime |
| 10. Why not compare integer values with `is`? | Identity is not equality and reuse is implementation-specific |
| 11. How does interning differ from immortality? | Canonical representative vs special lifetime mechanism |
| 12. Does disabling GC stop reference counting? | Not in conventional CPython |
| 13. Why can a cycle survive removing its name? | Internal references still exist until cycle detection |
| 14. Does shallow size include all reachable values? | No; transitive ownership and native storage differ |
| 15. Does tracemalloc include all RSS? | No; scope, startup, native allocations and overhead differ |
| 16. Why is peak RSS not current RSS? | Peak summarizes maximum observed lifetime residency |
| 17. What differs on a free-threaded build? | Allocation and reference-management mechanisms; verify the specific release/build |
| 18. What would you do if traces fell but RSS did not? | Repeat controlled workload, check logical ownership, allocator/native evidence; no automatic leak conclusion |

Common mistakes: forcing `gc.collect()` to make graphs fall, treating `getrefcount` as exact ownership (a call introduces a temporary reference and immortal values have special counts), summing shared objects repeatedly, assuming `id` can be dereferenced safely, asserting exact RSS thresholds across machines, benchmarking with unequal outputs, interpreting build flags as runtime settings, and changing allocator environment variables after startup. Correct the underlying model rather than memorizing special cases.

**AI-assisted coding verification:** independently reconstruct the lab's cleanup logic. Review any generated patch for hidden retention (global variables, debug logs containing payloads, reference-holding snapshots or fixtures), changed workload semantics, removed negative tests, unbounded allocations, use of private APIs as contractual dependencies, incorrect units and misleading memory claims. Run the original tests plus an independently written holdout ownership test. Verify that the mutation still fails and that tracing is not stopped when another owner started it. Explain every code change without AI; if you cannot, simplify the change and repeat the exercise. Do not run unreviewed native-memory code or paste production memory dumps into an AI tool.

## 18. Completion evidence and mastery gate

Use the existing curriculum completion-evidence and test-plan templates when available. Record the following in your learner-owned notes: exact version/implementation/build flags and OS/architecture; commands and exit status; predicted versus actual observations for D01–D09; selected allocator statistics and source symbols; one diagram explaining ownership versus storage; size-class calculations; the two lab reports and test logs; mutation and restored logs; independent exercises, architecture decisions and limitations. Record unavailable optional features or unsupported metrics explicitly. Sanitize paths and any sensitive metadata before sharing. Do not treat the instructor's recorded output as evidence of your own execution.

Suggested lesson-local rubric (0 = unable, 1 = with guidance, 2 = independent and reproducible):

| Competency | Evidence for score 2 |
|---|---|
| Allocation model | Draw domains, backend, pools/arenas and OS; calculate slot overhead |
| Object lifetime | Explain weak-reference observations, aliasing and cycles; independently modify D05 |
| Small-object optimizations | Distinguish cache, interning, immortality and free lists without using identity for equality |
| Measurement judgment | Interpret shallow size, trace current/peak, reservation and RSS without subtracting incompatible scopes |
| Version/build awareness | Identify actual runtime and record optional allocator status without guessing |
| Practical implementation | Lab, seven tests, additional boundary test, mutation and independent exercise evidence |
| Security / reproducibility | Bounded synthetic workload, owned process, restored instrumentation, no fabricated results |

Require all competencies independently at level 2 before declaring mastery; a high aggregate score cannot compensate for an unsafe or incorrect result. If the baseline environment is unavailable, record the mandatory experiment as blocked, reproduce on a suitable owned environment, and report cross-version differences. Optional builds need documented awareness and explicit availability status; do not fabricate an optional execution. Continue to the next lesson only after remediation of relevant gaps. The subsequent topic is `06-gil-internals-and-subinterpreters.md`, which builds on reference management, allocator domains and free-threaded awareness. The present topic does not establish learner completion of the module or category.
