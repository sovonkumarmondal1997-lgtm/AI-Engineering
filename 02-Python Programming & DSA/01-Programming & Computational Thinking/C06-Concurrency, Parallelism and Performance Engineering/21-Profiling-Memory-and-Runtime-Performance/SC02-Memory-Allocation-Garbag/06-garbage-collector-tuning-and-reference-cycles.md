# Garbage Collector Tuning and Reference Cycles

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C06-Concurrency, Parallelism and Performance Engineering/`  
**Module:** `21-Profiling-Memory-and-Runtime-Performance/`  
**Subcategory:** `SC02-Memory-Allocation-Garbage-Collection-and-Streaming/`  
**File:** `06-garbage-collector-tuning-and-reference-cycles.md`  
**Study position:** category 28/37; module 07/16.  
**Teaching baseline:** conventional, GIL-enabled CPython 3.13; worked experiments use 3.13.5.  
**Estimated study effort:** 4–6 hours including guided labs, plus independent practice.

## 1. Purpose, prerequisites and learning path

A document-ingestion worker creates a graph of document objects, pages and intermediate results. Each page points back to its document. When processing ends, the worker drops the document variable. Some objects may still remain until the cyclic garbage collector runs. Meanwhile, a separate cache may intentionally hold documents alive, and native libraries may reserve memory independently. You observe periodic latency spikes and increasing RSS. Should you force a collection, disable GC, redesign the object graph, or investigate the cache first?

The correct decision requires understanding **ownership, reachability, reference counting, cyclic collection, and measurements**. Garbage collection is a mechanism for reclaiming unreachable objects, not a general memory-budget enforcement system. This lesson builds on the object lifecycle in Module 13 and the memory diagnosis tools in Files 04 and 05. It prepares you for streaming throughput and memory trade-offs in File 11 and evidence-based CPython optimization in SC03. Full interpreter collector implementation and allocator internals remain Module 27's responsibility.

| Prerequisite | Self-check | Remediation |
|---|---|---|
| Computer Fundamentals: process memory, virtual memory, scheduling | Why may a process retain resident pages after freeing objects? | Revisit OS memory management |
| Modules 02, 04, 10, 13: objects, references, mutability, scope, classes | Can two variables refer to the same instance? What happens after one is deleted? | Draw an ownership graph and trace a method call |
| Modules 06 and 12: exceptions, context managers | What happens to an open file when a `with` body raises? | Write a normal and exceptional cleanup test |
| Modules 08 and 09: environments and tests | Can you execute an isolated script and a unittest suite? | Revisit virtual environments and test assertions |
| Module 19: concurrency and lifecycle | Why should a library not silently change an interpreter-wide policy used by other threads? | Revisit worker ownership and resource cleanup |
| 21.01–03, 21.10: profiling and baseline measurement | Why should timing and allocation tracing be run separately? | Repeat a small benchmark with and without instrumentation |
| 21.04–05: allocation tracing and native memory | What is the difference between traced peak and RSS? | Compare snapshot, peak and process memory definitions |

Do not advance to the tuning lab if you cannot distinguish an object from a reference to that object. Work through the examples in order: predict → draw the graph → execute → compare expected and actual behavior → measure a baseline → modify one factor → verify output → interpret the trade-off → defend the result independently.

### Learning outcomes

After this file, you should be able to explain CPython's reference counting and cyclic GC without confusing them with the Python language specification; construct and diagnose reachable and unreachable cycles; use weak references appropriately; interpret collection thresholds, counters, statistics and callback timings; distinguish allocation sites from retaining owners; restore GC settings after failure; compare automatic collection policies with separate time and memory measurements; and justify why a proposed change should be accepted, rejected or investigated further.

## 2. Object lifetime and reachability from first principles

### 2.1 Vocabulary and ownership

An **object** is a value with identity and type. A **reference** is a connection that lets code access an object. Names are bindings; they are not containers that copy an object on assignment. A **strong reference** keeps its target alive while that reference belongs to a live owner. A **weak reference** allows optional access without imposing that ownership. A **root**, in our simplified graph model, is a starting point for reachability: examples include active execution frames, module globals, or references held by the interpreter or native code. A **reachable** object has a path of strong references from a root. An **unreachable** object has no such path. The distinction is logical; this diagram is not a literal description of the collector's root-scanning implementation.

```text
active function frame
  a ────┐
        ├──> Node A ───> bytearray payload
  b ────┘
```

If `a` and `b` refer to the same object, deleting `a` removes one binding, not the object itself. If `b` still exists, the node is reachable. If `b` is the last owner and no cycles or hidden owners exist, conventional CPython generally disposes of the node promptly. Removing a name, clearing a list, leaving a scope and replacing an attribute all remove references; none is a command to free arbitrary memory.

### 2.2 What reference counting does

Conventional CPython maintains accounting for strong references. Conceptually, new references add to an object's count and removed references reduce it. When ordinary reference-counted objects reach zero, deallocation becomes possible; releasing their outgoing references can make further objects reclaimable. Consider a simplified accounting trace (not an exact `sys.getrefcount` result):

| Action | Strong owners of A in the model | Count |
|---|---|---:|
| `a = Node()` | a | 1 |
| `b = a` | a, b | 2 |
| `cache = [a]` | a, b, cache element | 3 |
| `del a` | b, cache element | 2 |
| `del b` | cache element | 1 |
| `cache.clear()` | none | 0 |

Actual counts can include interpreter temporaries, debugger references, interned objects and implementation optimizations. `sys.getrefcount(obj)` itself creates an argument reference; do not treat its result as an exact inventory of application owners. Immortal objects can exhibit large non-ordinary counts. Free-threaded builds use different reference-accounting strategies. Never use an exact reference count to decide whether an object may be safely mutated, or infer that object lifetime is identical across Python implementations.

Python's language semantics permit delayed reclamation. Prompt destruction of many acyclic objects is a conventional CPython characteristic, not a portable guarantee. Releasing a Python object also does not imply that an allocator returned all pages to the operating system. File 04 showed this distinction with traced allocations versus RSS.

### 2.3 The failure case for pure reference counting

Consider two objects that refer to each other.

```text
Before removing names:
   a ──> A ──peer──> B <── b
         ^           |
         └──peer─────┘

After removing both names:
         A ──peer──> B
         ^           |
         └──peer─────┘
         no strong path from a live root
```

In the simple count model, each node initially has two incoming references (one name and one peer). After deleting the names, each still has one incoming reference from the other. Reference counting alone cannot distinguish this pair from a legitimately reachable graph. A cycle may also consist of a single self-reference, a list containing itself, a closure capturing its owner, or a graph with many nodes. An unreachable component need not consist solely of cyclic nodes; objects reachable only from that component, such as payloads, also become candidates for reclamation when its references are released.

Contrast with a reachable cycle:

```text
module global cache ──> A ──peer──> B
                       ^           |
                       └──peer─────┘
```

The cache makes both objects live. Running `gc.collect()` repeatedly cannot solve this ownership problem. If the application no longer needs those records, remove the cache entries, introduce a justified bound or change the ownership contract. If the application does need them, their retention is not necessarily a leak.

### 2.4 Cyclic collection: a conceptual model

CPython's cyclic collector tracks objects that can participate in cycles. In a simplified account of its conventional implementation, it examines a candidate set, accounts for links inside the set, distinguishes objects with evidence of references from outside the set, and propagates reachability through the candidate graph. An isolated component with no external ownership can then be processed for reclamation. Weak references and finalizers need special handling, and finalization can introduce new references. The runtime handles these cases; do not write a replacement collector in application code.

Think of a building with two rooms connected internally but with no entrance from the rest of the building. Internal doorways prove that each room connects to the other, not that anyone outside can enter. If one room is connected to a public corridor, both become accessible again. This analogy explains isolation, not the precise data structures or algorithms of the interpreter.

GC tracking does not include every object: many scalar objects and buffers cannot form Python reference cycles on their own, and some containers can be untracked by implementation optimizations. `gc.is_tracked(obj)` gives a current observation, not a permanent type-level promise. A bytearray may be retained by a tracked node even if the bytearray itself does not participate in cycle detection. Collection cost depends on the number and relationships of tracked candidates, finalization work and runtime conditions, not simply on allocated byte count. For a graph of V objects and E examined references, traversing a graph is conceptually proportional to V + E; that is a reasoning model, not a guaranteed complexity bound for the whole CPython collector.

### 2.5 The memory lifecycle is layered

```text
strong references removed
        |
        v
object can become unreachable
        |
        +-- ordinary acyclic refcount reaches zero --> disposal
        |
        +-- isolated cycle --> cyclic collector --> disposal if safe
        |
        v
allocator may reuse released blocks
        |
        v
OS may or may not reclaim resident pages immediately
```

A **memory leak** in an application often means unintended retention across equivalent work units. Unreachable cycles awaiting a collection are delayed reclamation, not automatically permanent leaks. A continuously growing live cache can exhaust memory even with frequent GC. Native allocations may be unrelated to Python GC. No single metric proves a leak. Distinguish the following:

| Metric | Interpretation | Not equivalent to |
|---|---|---|
| `gc.get_count()` | Collector scheduling counters | Number of live objects or bytes |
| `gc.get_stats()` deltas | Collections, objects collected and uncollectable counts over an interval | Exact allocation count or freed bytes |
| Traced current bytes | Outstanding allocations visible to tracemalloc since start | RSS or all native memory |
| Traced peak bytes | Maximum traced current amount within scope | Cumulative allocation traffic |
| RSS | Resident mapped pages at OS observation | Live Python object size |
| Virtual memory | Address space mappings/reservations | Physical memory in use |
| Callback duration | Wall-clock interval between the measured callback events | CPU cycles or exact application request pause |

## 3. Automatic GC, generations and version boundaries

### 3.1 Generations and thresholds in conventional CPython 3.13

A generational strategy exploits the empirical tendency for many newly created objects to become unreachable quickly. Newly tracked objects begin in generation 0. Survivors of collection may be promoted to an older generation; generation 2 is the oldest in the 3.13 conventional design. Older objects tend to be inspected less frequently. This reduces repeated work on long-lived state, at the possible cost of delaying reclamation of newly unreachable objects in older generations.

```text
new tracked objects --> [generation 0] --> [generation 1] --> [generation 2]
                           |                    |                  |
                           +---- collect candidates and dispose of unreachable components
```

The first threshold is a net-allocation trigger, not a time interval, object lifetime limit, or byte cap. Automatic collection becomes eligible when the allocation/deallocation difference exceeds it. Other counters influence how often older generations are considered; the oldest-generation selection includes additional heuristics. A collection of a higher generation also processes younger generations. Do not predict an exact full-collection schedule simply by multiplying three thresholds. `gc.get_count()` is not a count of all live objects. The counts may change while inspecting or printing them.

**Illustrative arithmetic:** If 1,200 relevant allocation events and 900 deallocation events occur since the relevant accounting reset, the net difference is 300. If threshold0 is 200, the simple trigger condition is satisfied; if it is 700, it is not. Real collection can reset counters and apply other conditions, so a batch's total allocated objects alone does not predict how often GC runs. Always inspect the actual runtime's starting thresholds; the observed CPython 3.13.5 environment for this lesson reported `(2000, 10, 10)`, not a hardcoded default assumed for all builds.

`gc.collect(0)` requests a young-generation collection. `gc.collect(1)` requests collection through the middle generation in the 3.13 baseline. `gc.collect(2)` or `gc.collect()` requests a full collection. The returned number combines collected and uncollectable objects; it is not a number of bytes. Full collections can also clear certain internal free lists; they do not promise an RSS reduction. Do not call `gc.collect` recursively from a callback or finalizer running as part of collection: the behavior of collection while already collecting is undefined.

### 3.2 Version and build matrix — do not memorize one implementation

| Runtime | Documented distinction | Lab status |
|---|---|---|
| Conventional CPython 3.13 | Three generations; threshold settings as described above | Executed on 3.13.5 |
| Free-threaded CPython 3.13 | Optional experimental build; different reference accounting and collection implementation; inspect build-specific documentation | Not executed |
| CPython 3.14.0–3.14.4 | Early 3.14 collector change removed generation 1 as a resident generation; `collect(1)` performed an increment, threshold2 ignored | Historical behavior, not executed |
| CPython 3.14.5 onward within 3.14 | Documentation records restoration of middle generation and threshold2 behavior to align with 3.13 | Not executed |
| Free-threaded 3.14 | Supported optional build; documented extra memory-growth condition for automatic collection: if growth is below 10% and net allocations have not exceeded 40 × threshold0, collection does not run | Not executed; do not transfer conventional tuning blindly |
| Other Python implementations | Language-level lifetime rules remain; GC mechanism, timing, API implementation and object tracking may differ | Not executed |

Free-threaded *build capability* is different from runtime GIL status. A free-threaded build may run with the GIL enabled, including due to incompatible extension imports. Inspect `sys.implementation.name`, `sys.version`, `sysconfig.get_config_var('Py_GIL_DISABLED')`, and, where available, `sys._is_gil_enabled()`. Use the docs for your exact patch release; minor-version labels alone can hide significant behavior changes. The laboratory explicitly rejects unsupported builds rather than silently making a comparison.

In free-threaded runtimes, synchronization and collection coordination may affect multiple threads. Do not claim that removing the GIL eliminates collection pauses or that enabling it in a free-threaded build reproduces conventional object lifetime. The callback in this lesson is designed for a single-threaded process, not a general concurrent metrics recorder. Module 19 covers runtime constraints; Module 27 owns biased/deferred reference counting and collector internals in depth.

### 3.3 When to tune, when not to tune

Do not change a threshold because of a blog's recommended value. Start with defaults, identify the actual problem, and verify which objects are retained. More frequent collection may reduce temporarily retained cycles but add traversal frequency. Less frequent collection can reduce some overhead but increase retained bytes and potentially larger collection intervals. Some workloads benefit from neither. Acyclic-heavy workloads may already reclaim most objects promptly, and unnecessarily forcing full collection after each request can add overhead without addressing live references.

Disabling automatic cyclic GC is not disabling all memory management. In conventional CPython, ordinary zero-reference objects can still be disposed of. Manual collection remains available. However, isolated cycles can accumulate indefinitely if there is no collection boundary, especially when the workload changes over time. The only GC-off runs in this lesson are finite, bounded, disposable experiments with explicit cleanup and policy restoration. Never adopt GC-off in a long-lived service from these results.

## 4. `gc` and weak references: diagnostic toolkit

| API | Purpose and practical cautions |
|---|---|
| `gc.isenabled()` | Inspect whether automatic collection is enabled. |
| `gc.enable()` / `gc.disable()` | Change automatic collection policy; no return value of interest. Interpreter-wide side effect, not thread-local. |
| `gc.get_threshold()` / `gc.set_threshold(t0, t1, t2)` | Read/update policy; preserve full tuple. Threshold0 zero prevents automatic GC in the baseline. Use nonnegative, bounded lab settings. |
| `gc.get_count()` | Read scheduling counters; values may change as code allocates. |
| `gc.get_stats()` | Obtain cumulative per-generation dictionaries; subtract a saved baseline rather than interpreting cumulative totals as one request. |
| `gc.collect(generation=2)` | Synchronous collection request, returns count including uncollectable objects; invalid generation raises `ValueError`. |
| `gc.is_tracked(obj)` | Inspect current GC tracking. Untracked is not necessarily immortal or leaked. |
| `gc.get_objects(generation=None)` | Lists currently tracked objects, optionally one generation. Can consume significant memory and retain objects while result exists. |
| `gc.get_referrers(obj)` | Debugging: direct GC-aware referrers, not complete ownership paths or every native reference. Temporary observation references can affect result. |
| `gc.get_referents(obj)` | Objects reported through traversal mechanisms; may omit some actual references. |
| `gc.is_finalized(obj)` | Whether the collector has finalized an object; not a check for closed resources. |
| `gc.get_debug()` / `gc.set_debug(flags)` | Inspect/configure debug flags. Verbose output and retained objects can alter workload. |
| `gc.garbage` | Diagnostic list, normally empty in ordinary modern Python cycles; never clear unrelated application's contents. |
| `gc.callbacks` | Register/remove a callable `(phase, info)`; `start` and `stop` describe collection events. |
| `gc.freeze()` / `gc.unfreeze()` / `gc.get_freeze_count()` | Advanced permanent-generation management relevant to controlled fork/copy-on-write situations; not a general speed or leak fix. Not exercised here. |
| `weakref.ref(obj)` | Non-owning observer; call it to obtain the referent or `None`. Unsupported object types raise `TypeError`. |
| `weakref.WeakValueDictionary` | A cache where values survive only while other owners retain them. Not equivalent to LRU or a byte-bound cache. |
| `weakref.WeakKeyDictionary`, `weakref.WeakSet` | Non-owning key or membership tracking; other references can still keep objects alive. |
| `weakref.finalize(obj, callback, *args, **kwargs)` | Register a finalization callback; avoid capturing the target strongly through callback or arguments. Explicit cleanup still takes priority. |

### 4.1 Investigating retaining references safely

1. Reproduce a bounded growth pattern on synthetic data after warm-up. Record the same work count and inputs each phase.
2. Compare `tracemalloc` snapshots (File 04) and, where available, a Memray profile (File 05). An allocation location is not necessarily the retaining owner.
3. Draw the expected root-to-object path. Check application-managed collections first: module globals, queues, task registries, caches, traceback objects, closures and callbacks.
4. Use weak references to observe selected synthetic objects after dropping known owners. If they disappear after explicit collection, delayed cyclic retention is a plausible explanation. If they survive, identify a strong owner or special finalization state rather than repeatedly forcing collections.
5. Inspect direct referrers only in a small, disposable diagnostic scope. The call's own argument, a debugger frame, or a result list can keep the object alive. Inspect types or identity against a known owner; do not dump full contents. Release inspection lists and temporary strong references promptly. `get_referrers` can miss native references and return objects in transient states; never mutate arbitrary referrers.
6. Change one ownership rule, test the public output and cleanup contract, repeat the same workload, and compare memory/time separately.

A reachable exception traceback can retain an execution frame and that frame's local objects. A registry retaining a bound method retains the method's instance. A closure capturing a large object can keep it alive after the creating function returns. The remedy is usually limiting the owning registry or releasing subscriptions at the right lifecycle boundary, not a collector threshold. Inspect only your own authorized process; graph data and profiling captures may contain credentials, document text or customer identifiers.

### 4.2 Weak references as an ownership decision

A tree's parent may own its children strongly while each child holds a weak reference back to its parent. The child must tolerate a parent that has disappeared. Fetch the referent once (`parent = parent_ref()`) and check it for `None`; use that local strong reference while accessing it, rather than performing two weak-reference calls whose results may differ. Do not weaken an edge if the contract requires that the target remain alive. A weak value cache has no guaranteed hit rate; if an application needs a reliable recent-history window, a bounded strong cache may be the correct choice. Some built-ins, such as plain list and dict instances, do not support weak references directly. Classes with `__slots__` may need explicit weak-reference support.

### 4.3 Finalizers, resurrection and external resources

Finalization is not equivalent to memory release. A `__del__` method can run as an object is being disposed of, including in unpredictable execution contexts. A finalizer might publish a new strong reference and resurrect the object; this changes reachability. Modern CPython can collect many cycles containing Python finalizers (PEP 442, Python 3.4 onward); the old blanket statement that every cycle with `__del__` is uncollectable is incorrect. Legacy native types or unusual finalization behavior still require care. Avoid locks, expensive operations, network calls and exceptions in finalizers. Never assume reliable ordering at interpreter shutdown.

`weakref.finalize` can register a fallback but must not hold a bound method of the target or the target itself through callback arguments, because that would keep it alive. Use explicit `close()` or a context manager for files, sockets, clients, temporary buffers and locks. Use `try/finally` for policy restoration and cleanup. A full collection does not prove a file handle was closed; check the resource's own lifecycle contract.

Debug flags deserve special care. `gc.DEBUG_SAVEALL` retains unreachable objects in `gc.garbage` for inspection rather than freeing them; `gc.DEBUG_LEAK` includes that flag. This deliberately changes retention and can create misleading memory growth. `DEBUG_STATS` emits diagnostic output that alters timings. Use flags only in an isolated bounded run, restore the prior flags in `finally`, and exit the diagnostic process after collecting the evidence. Do not use debug runs as benchmark baselines.

## 5. Guided lab A — prove reference ownership and cycles

**Difficulty:** foundational to intermediate. **Goal:** establish behavior with weak references, not arbitrary sleeps or guessed reference counts. **Environment:** conventional CPython 3.13, terminal, standard library only, no external services; one process and a handful of tiny objects. Use an empty working directory named `gc-lab` (outside the curriculum tree). The programs below are lab files, not new required curriculum files.

Run `python -VV` first; on Windows use the Python 3.13 interpreter selected in your isolated environment, on Linux/macOS use the same executable throughout. The lab guard rejects alternative implementations and free-threaded builds. Do not run code in a shared notebook or production worker: GC settings affect other code in the same interpreter. Stop if any unexpected exception occurs; inspect and restart the disposable process rather than continuing with unknown policy. The scripts finish quickly on ordinary hardware; use a subprocess timeout of 10 seconds per script in automation, or interrupt the local process if it stalls. No elevated permissions or paid dependencies are needed.

Save the following as `gc_lab.py`.

```python
import gc
import weakref
from contextlib import contextmanager


class Node:
    def __init__(self, value=0, payload_size=0):
        self.value = value
        self.payload = bytearray(payload_size)
        self.peer = None


def require_baseline():
    import sys
    import sysconfig
    if (sys.implementation.name != 'cpython' or sys.version_info[:2] != (3, 13)
            or sysconfig.get_config_var('Py_GIL_DISABLED') == 1
            or not sys._is_gil_enabled()):
        raise RuntimeError('Run this experiment on conventional CPython 3.13')


@contextmanager
def gc_policy(mode='default'):
    if mode not in ('default', 'frequent', 'infrequent', 'off'):
        raise ValueError('unknown mode')
    old_thresholds, old_enabled = gc.get_threshold(), gc.isenabled()
    try:
        if mode == 'off':
            gc.disable()
        else:
            if mode != 'default':
                gc.set_threshold(100 if mode == 'frequent' else 5000,
                                 old_thresholds[1], old_thresholds[2])
            gc.enable()
        yield
    finally:
        gc.set_threshold(*old_thresholds)
        if old_enabled:
            gc.enable()
        else:
            gc.disable()


def cycle(value=0, payload_size=0):
    a, b = Node(value, payload_size), Node(value + 1, payload_size)
    a.peer, b.peer = b, a
    return a, b


def observe_lifecycle():
    require_baseline()
    with gc_policy('off'):
        try:
            a = Node()
            alias = a
            ref = weakref.ref(a)
            del a
            alias_keeps_alive = ref() is alias
            del alias
            acyclic_gone = ref() is None
            a, b = cycle()
            ra, rb = weakref.ref(a), weakref.ref(b)
            del a, b
            cycle_waits = ra() is not None and rb() is not None
            gc.collect()
            cycle_gone = ra() is None and rb() is None
            a, b = cycle()
            cache = [a]
            ra, rb = weakref.ref(a), weakref.ref(b)
            del a, b
            gc.collect()
            cache_keeps_alive = ra() is not None and rb() is not None
            cache.clear()
            gc.collect()
            cache_released = ra() is None and rb() is None
            return dict(alias_keeps_alive=alias_keeps_alive, acyclic_gone=acyclic_gone,
                        cycle_waits=cycle_waits, cycle_gone=cycle_gone,
                        cache_keeps_alive=cache_keeps_alive, cache_released=cache_released)
        finally:
            gc.collect()


def weak_backlink_demo():
    require_baseline()
    with gc_policy('off'):
        a, b = Node(), Node()
        a.peer = b
        b.peer = weakref.ref(a)
        ra, rb = weakref.ref(a), weakref.ref(b)
        del a, b
        return ra() is None and rb() is None


if __name__ == '__main__':
    require_baseline()
    print('thresholds:', gc.get_threshold())
    print('lifecycle:', observe_lifecycle())
    print('weak backlink reclaimed:', weak_backlink_demo())
```

Run:

```bash
python gc_lab.py
```

Expected lifecycle result: all six named Boolean observations are true, and the weak-backlink result is true. Actual verified output on the teaching specimen:

```text
thresholds: (2000, 10, 10)
lifecycle: {'alias_keeps_alive': True, 'acyclic_gone': True, 'cycle_waits': True, 'cycle_gone': True, 'cache_keeps_alive': True, 'cache_released': True}
weak backlink reclaimed: True
```

The threshold tuple is environment-specific. Do not assert its exact value. Predict the result before executing. `weakref.ref` does not strongly own its target; calling it can temporarily yield a strong reference, so the examples only evaluate a Boolean and do not store the returned node. The context manager disables only automatic cyclic collection and restores the prior enabled state and thresholds on every exit. In the cycle experiment, the two peer edges sustain the nodes after both names vanish. An explicit collection clears the isolated pair. In the cache case, a strong list entry keeps both alive even after collection. `cache.clear()` drops the root edge, and the subsequent collection reclaims the now-isolated pair. The finalizer of the policy is not an object destructor; it is a deterministic context-manager `finally` block.

The weak-backlink demonstration changes graph semantics intentionally: the parent strongly owns the child but the child no longer strongly owns its parent. That makes an acyclic ownership model. In the baseline, both objects are reclaimed without cyclic collection when their final strong references disappear. In real applications, check whether that lifetime contract is appropriate before applying this pattern.

**Guided changes:** before touching the original implementation, draw a self-cycle and predict what happens with automatic GC off. Then add a bounded test for a single `Node` whose `peer` is itself. Repeat the cache case with two root references; clear one, then both, and explain why the first collection does not release the cycle. Try changing the policy to `frequent` while preserving tests that need deterministic GC-off behavior. Never rely on collection timing for normal application correctness.

**Acceptance:** independent graph explanations for all six observations, successful execution, saved threshold tuple, and proof that original enabled/threshold settings are restored even on an injected exception. Do not require an exact value from `gc.collect()` because unrelated garbage can be included. These observations are conventional CPython behavior, not a portable destruction-time contract.

## 6. Guided lab B — collect measurements without fooling yourself

### 6.1 Experiment design and contract

**Difficulty:** intermediate to advanced. **Objective:** quantify the trade-off between GC frequency, temporarily retained cycles, callback durations and work latency. The synthetic workload produces two connected nodes per record, each with a fixed-size bytearray. It returns a deterministic checksum and publishes no graph to callers. In the candidate variant, the peer links are explicitly broken once their job is complete. This is semantically equivalent only because the public contract returns the sum, not the graph. In real systems verify every observable behavior, including graph use and finalization semantics.

```text
for each integer i:
    build A(value=i) and B(value=i+1)
    connect A <--> B, allocate two small payloads
    read A.value and B.value into checksum
    baseline: drop local owners as iterations advance / function exits
    candidate: sever both peer links once no longer needed
return checksum
```

For n records, the expected sum is `sum(2*i + 1 for i in range(n)) = n²`. For n=4, values are 1, 3, 5, 7, so total = 16. For n=4,000 total = 16,000,000. Inputs are limited to 12,000 pairs and 1,024 payload bytes per node. Maximum raw payload allocation over one run is 12,000 × 2 × 1,024 = 24,576,000 bytes (23.4375 MiB), plus object, allocator and instrumentation overhead. This is a payload bound, not an RSS limit. The measured matrix uses only 4,000 pairs with 512-byte payloads (3.90625 MiB raw payload created across the workload). No network, files from users, native code or external resources are required. Keep the machine otherwise idle where possible. If resources are constrained, reduce n to 1,000 and record the change; do not compare different input sizes as if equivalent.

The five policies are: baseline current automatic thresholds; threshold0=100; threshold0=5000; automatic collection disabled for the finite workload; baseline thresholds plus severed links. The threshold choices are pedagogical contrast points, not production recommendations. Other thresholds are held constant. For the measured specimen baseline threshold0 was 2000. If your baseline differs, explain it before interpreting results.

Separate measurement modes:

| Mode | Instrumentation | Primary result |
|---|---|---|
| `time` | No tracemalloc or lesson GC callbacks | Wall elapsed for the workload only, plus separately recorded explicit cleanup duration |
| `memory` | `tracemalloc` started after warm-up | Current and peak traced bytes before explicit cleanup |
| `pause` | Bounded GC callback | Per-collection wall-clock duration and oldest generation, dropped-event count |

All modes record statistics deltas and the number returned by a separate final full collection. Timing excludes warm-up, statistics collection, JSON serialization and cleanup; this deliberate scope enables investigation but is **not** a full request or application end-to-end latency. A policy that defers cleanup has not made the cleanup free. Use File 10 for a complete lifecycle benchmark, including time to reclaim required resources, representative request latency, throughput and memory budgets. The recorded cleanup duration here is an exploratory full-collection observation that includes unrelated interpreter overhead and scheduling noise, not an isolated cost of the workload's cycles.

The callback records a clock at `start` and reads the clock at `stop`. It does not collect again, print, acquire application locks, or retain object graphs. A fixed cap prevents unbounded event retention; if events are dropped, the sample series is incomplete. These are wall-clock intervals with instrumentation overhead, not precise stop-the-world time for other threads. In our single-thread lab, callback durations are an approximation of collection intervals. Do not add callback intervals to the independent time measurement to infer an exact total cost; they were captured in separate trials. The `info['generation']` identifies the oldest generation being collected, not the generation of every object reclaimed.

Save as `gc_bench.py` beside `gc_lab.py`.

```python
import argparse
import gc
import json
import platform
import statistics
import sys
import time
import tracemalloc
from gc_lab import cycle, gc_policy, require_baseline


def workload(n, payload_size, break_cycles=False):
    if type(n) is not int or not 0 <= n <= 12000:
        raise ValueError('n must be an integer from 0 to 12000')
    if type(payload_size) is not int or not 0 <= payload_size <= 1024:
        raise ValueError('payload_size must be an integer from 0 to 1024')
    total = 0
    for i in range(n):
        a, b = cycle(i, payload_size)
        total += a.value + b.value
        if break_cycles:
            a.peer = b.peer = None
    return total


def stats_delta(before, after):
    return [{k: a[k] - b[k] for k in ('collections', 'collected', 'uncollectable')}
            for b, a in zip(before, after, strict=True)]


class PauseRecorder:
    def __init__(self, limit=12000):
        self.limit = limit
        self.started = None
        self.samples = []
        self.dropped = 0

    def __call__(self, phase, info):
        if phase == 'start':
            self.started = time.perf_counter_ns()
        elif phase == 'stop' and self.started is not None:
            elapsed = time.perf_counter_ns() - self.started
            self.started = None
            if len(self.samples) < self.limit:
                self.samples.append((info['generation'], elapsed))
            else:
                self.dropped += 1


def run(mode, metric, n=8000, size=512, break_cycles=False):
    require_baseline()
    if metric not in ('time', 'memory', 'pause'):
        raise ValueError('unknown metric')
    if gc.get_debug() or tracemalloc.is_tracing():
        raise RuntimeError('Use a fresh process without debug/tracing flags')
    with gc_policy(mode):
        try:
            # Warm the same code; clear its garbage before measuring.
            workload(100, size, break_cycles)
            gc.collect()
            recorder = PauseRecorder()
            before = gc.get_stats()
            if metric == 'memory':
                tracemalloc.start(1)
            if metric == 'pause':
                gc.callbacks.append(recorder)
            try:
                start = time.perf_counter_ns()
                total = workload(n, size, break_cycles)
                elapsed = time.perf_counter_ns() - start
                if metric == 'memory':
                    current, peak = tracemalloc.get_traced_memory()
            finally:
                if metric == 'pause':
                    gc.callbacks.remove(recorder)
                if metric == 'memory':
                    tracemalloc.stop()
            after = gc.get_stats()
            if total != n*n:
                raise AssertionError('checksum mismatch')
            result = dict(mode=mode, metric=metric, n=n, size=size,
                          break_cycles=break_cycles, checksum=total,
                          thresholds=gc.get_threshold(), automatic=gc.isenabled(),
                          stats=stats_delta(before, after))
            if metric == 'time':
                result['elapsed_ns'] = elapsed
            elif metric == 'memory':
                result.update(current_bytes=current, peak_bytes=peak)
            else:
                result.update(samples=recorder.samples, dropped=recorder.dropped)
            start = time.perf_counter_ns()
            result['cleanup_collected'] = gc.collect()
            result['cleanup_ns'] = time.perf_counter_ns() - start
            return result
        finally:
            gc.collect()


if __name__ == '__main__':
    parser = argparse.ArgumentParser()
    parser.add_argument('--mode', choices=['default','frequent','infrequent','off'], default='default')
    parser.add_argument('--metric', choices=['time','memory','pause'], default='time')
    parser.add_argument('--n', type=int, default=8000)
    parser.add_argument('--size', type=int, default=512)
    parser.add_argument('--break-cycles', action='store_true')
    args = parser.parse_args()
    print(json.dumps(run(args.mode, args.metric, args.n, args.size, args.break_cycles)))
```

First run a small safe workload and inspect the JSON:

```bash
python gc_bench.py --mode default --metric time --n 1000
python gc_bench.py --mode off --metric memory --n 1000
python gc_bench.py --mode frequent --metric pause --n 1000
python gc_bench.py --mode default --metric memory --n 1000 --break-cycles
```

A result contains input parameters, policy, checksum, per-generation statistics deltas and explicit cleanup observations. Depending on mode, it also includes elapsed nanoseconds, traced bytes, or a list of `(generation, elapsed_ns)` events. `stats_delta` subtracts counters rather than assigning lifetime totals to one workload. `PauseRecorder` uses an event cap and records overflow. The `try/finally` scopes remove the registered callback or stop tracing even if the workload raises. The outer `finally` requests collection and `gc_policy` restores original state. Because it changes global settings, this function is a lab entry point, not a general-purpose library API. It rejects existing debug/tracing state; run in a fresh process with no external callbacks or other threads. The code imports no third-party packages.

### 6.2 Execute the repeated measurement matrix

Save the following as `run_matrix.py`. It randomizes configuration order with a fixed seed and repeats each configuration three times. Launch separately for each measurement type. Trials within a measurement process share an interpreter and allocator; warm-up and collection reduce but do not eliminate state carryover. For a stronger experiment, run each trial in its own process, retain raw results, alternate order and check environment compatibility. Do not present this matrix as a statistically conclusive performance CI result.

```python
import argparse, gc, json, platform, random, sys, sysconfig
from gc_bench import run

parser = argparse.ArgumentParser()
parser.add_argument('metric', choices=['time','memory','pause'])
args = parser.parse_args()
jobs = [(mode, broken, rep) for rep in range(3) for mode, broken in
        [('default',False),('frequent',False),('infrequent',False),
         ('off',False),('default',True)]]
random.Random(21).shuffle(jobs)
rows = []
for mode, broken, rep in jobs:
    # Clear residual cycles, not all interpreter/allocator state.
    gc.collect()
    row = run(mode, args.metric, n=4000, size=512, break_cycles=broken)
    row['repeat'] = rep
    rows.append(row)
print(json.dumps({'environment':{'python':sys.version,'platform':platform.platform(),
    'machine':platform.machine(),'gil':sys._is_gil_enabled(),
    'free_threaded_build':sysconfig.get_config_var('Py_GIL_DISABLED'),
    'thresholds':gc.get_threshold()}, 'runs':rows}, indent=2))
```

```bash
python run_matrix.py time > time.json
python run_matrix.py memory > memory.json
python run_matrix.py pause > pause.json
```

Use only a new disposable workspace: shell redirection replaces files with the same name. Run the three commands separately and confirm successful exit, nonempty JSON, 15 trials per file and matching environment metadata. Allow up to 30 seconds per matrix on a typical teaching machine; if it exceeds the budget, stop that process, preserve any completed output and retry with a smaller bounded workload. Avoid increasing size, threshold, or repetitions until the initial run is understood. The `random.Random(21)` order is deterministic for this runtime, not a guarantee of identical scheduling. The raw files contain only synthetic numeric metadata. Keep them with the experiment notes; do not expose raw production captures.

### 6.3 Observed reference results (not expected exact values)

Observed on conventional CPython 3.13.5, Linux x86-64, baseline `(2000, 10, 10)`, 4,000 pairs per trial, two 512-byte buffers per pair, three trials per configuration per metric. The median below is the middle of three observations. Each result column comes from its corresponding separate measurement process.

| Policy | Workload wall median (ms) | Traced current median (KiB) | Traced peak median (KiB) | Callback events median | Median of per-run longest callback (µs) | Cleanup count median (timing runs) |
|---|---:|---:|---:|---:|---:|---:|
| Baseline | 2.580 | 13.80 | 1369.19 | 4 | 182.21 | 20 |
| Frequent (100) | 2.212 | 54.64 | 111.32 | 80 | 27.67 | 80 |
| Infrequent (5000) | 2.985 | 2048.99 | 3382.22 | 1 | 574.67 | 3010 |
| Off during workload | 2.488 | 5429.47 | 5429.55 | 0 | N/A | 8000 |
| Baseline + broken cycles | 1.607 | 0.19 | 2.93 | 0 | N/A | 0 |

A zero callback event count means none were observed during the workload; it is not a zero-duration collection. The cleanup occurs outside callback capture. All 45 trial checksums equaled 16,000,000; all test methods passed. The raw timing observations in milliseconds (rounded) were baseline `[2.940, 2.140, 2.580]`, frequent `[2.215, 2.212, 2.153]`, infrequent `[2.837, 3.444, 2.985]`, off `[3.101, 2.406, 2.488]`, broken links `[1.589, 1.607, 1.619]`. These short runs and shared environment are not sufficient to establish a stable speedup or production latency guarantee. The same data can reveal useful memory patterns even if the time conclusion is uncertain.

**Interpretation:** more frequent GC inspected candidates 80 times versus four in the baseline's callback runs. Traced peak was much lower, but end-of-work current bytes were actually higher than baseline because collection timing differs at that boundary. This is why the final current value alone cannot establish memory efficiency. With automatic GC off, the workload accumulated about 5.3 MiB of traced allocations, and explicit cleanup reclaimed 8,000 objects in each timing run. Disabling GC deferred reclamation; it did not remove the need for it. The broken-link variant avoided persistent cycles under this contract and had the smallest traced peak. That is an ownership change, not evidence that all cycles should be removed.

### 6.4 Worked calculations

Convert bytes to KiB by dividing by 1,024, KiB to MiB by dividing by 1,024 again. Convert nanoseconds to milliseconds by dividing by 1,000,000. For the observed baseline and frequent peaks:

- Absolute peak reduction: `1369.1884765625 - 111.3212890625 = 1257.8671875 KiB`.
- Relative peak reduction: `(1257.8671875 / 1369.1884765625) × 100 ≈ 91.87%`.
- Collection event count multiplier: `80 / 4 = 20` times, but counts alone do not indicate total cost.
- For the explicit broken-link candidate, peak reduction relative to baseline is about `99.79%`, for this small synthetic scope only.
- Conditional throughput illustration: if a 4,000-record workload took exactly 2.580 ms, its scoped throughput would be `4000 / 0.002580 ≈ 1,550,388 records/s`. This excludes setup, cleanup and any I/O; it must not be quoted as service throughput.

For a general timing comparison, `speedup = baseline_seconds / candidate_seconds`; `relative reduction = (baseline - candidate) / baseline × 100%`. A candidate can have lower median time and still be unacceptable if its worst-case memory exceeds budget. With only three runs and no independent request-level sample series, avoid p95/p99 claims. A median of per-trial maxima is not a request percentile. Record the full set, range, observations and environmental limitations. If you need a p99 request latency estimate, define the request boundaries and collect enough representative independent samples (File 10), including cleanup and queue delays.

### 6.5 Optimization decision and limitations

Suppose an illustrative teaching budget sets peak Python-traced allocations below 256 KiB for this bounded workload and requires unchanged checksum. The frequent and broken-link variants satisfy that peak criterion in these trials; baseline, infrequent and off do not. However, this is not a production RSS or memory limit. The broken-link candidate is preferable only if removing the peer links is semantically allowed. If those relationships are part of a required graph result, the optimization is invalid even if the checksum agrees. A more frequent policy can increase collection work in different workloads, and process-wide changes may affect other components. Therefore propose ownership simplification first where valid, then test tuning only if evidence shows a residual cyclic-retention or pause problem. Keep default policy otherwise.

Use a staged A/B trial with identical environment, realistic data distributions, independent correctness tests, separate peak/RSS runs, and application-level latency measurements. Add an A/A baseline to estimate noise. Record GC counters and callback data only on diagnostic replicas or short authorized windows. Include the cleanup interval within lifecycle benchmarks if deferral is part of the proposed policy. Reject comparisons when environment or input differs, the process fails, measurements are missing, or results are too noisy. Never use timing assertions such as `candidate < baseline` in ordinary unit tests.

## 7. Automated correctness and cleanup tests

Save this suite as `test_gc_lab.py`. It tests semantics, not timing thresholds. Tests involving prompt acyclic disposal are deliberately scoped to the conventional CPython baseline. Use explicit test assertions (`unittest`), not ordinary production `assert` for input validation. No test deletes or weakens another test to make an optimization pass.

```python
import gc
import unittest
import weakref
from gc_lab import Node, cycle, gc_policy, observe_lifecycle, weak_backlink_demo
from gc_bench import workload, run, PauseRecorder


class GCTests(unittest.TestCase):
    def test_lifecycle(self):
        self.assertTrue(all(observe_lifecycle().values()))

    def test_weak_backlink(self):
        self.assertTrue(weak_backlink_demo())

    def test_restoration_on_error(self):
        original = gc.get_threshold(), gc.isenabled()
        with self.assertRaises(RuntimeError):
            with gc_policy('frequent'):
                self.assertEqual(gc.get_threshold()[0], 100)
                raise RuntimeError('injected')
        self.assertEqual((gc.get_threshold(), gc.isenabled()), original)

    def test_disabled_state_restored(self):
        old = gc.isenabled()
        try:
            gc.disable()
            with gc_policy('default'):
                self.assertTrue(gc.isenabled())
            self.assertFalse(gc.isenabled())
        finally:
            if old:
                gc.enable()
            else:
                gc.disable()

    def test_checksum(self):
        for n in (0, 1, 17):
            for broken in (False, True):
                self.assertEqual(workload(n, 32, broken), n*n)
        gc.collect()

    def test_invalid(self):
        for n, size in ((-1, 0), (12001, 0), (1, 1025), (True, 1)):
            with self.assertRaises(ValueError):
                workload(n, size)
        with self.assertRaises(ValueError):
            with gc_policy('bad'):
                pass

    def test_callback_limit(self):
        rec = PauseRecorder(1)
        for _ in range(2):
            rec('start', {'generation':0})
            rec('stop', {'generation':0})
        self.assertEqual(len(rec.samples), 1)
        self.assertEqual(rec.dropped, 1)
        self.assertGreaterEqual(rec.samples[0][1], 0)

    def test_memory_and_pause_contract(self):
        callbacks = list(gc.callbacks)
        state = gc.get_threshold(), gc.isenabled()
        m = run('off', 'memory', 100, 64)
        p = run('frequent', 'pause', 1000, 64)
        self.assertGreaterEqual(m['peak_bytes'], m['current_bytes'])
        self.assertEqual(m['checksum'], 10000)
        self.assertTrue(p['samples'])
        self.assertEqual(gc.callbacks, callbacks)
        self.assertEqual((gc.get_threshold(), gc.isenabled()), state)


if __name__ == '__main__':
    unittest.main()
```

Run:

```bash
python -m unittest -v
```

Expected: eight test methods pass. The tests cover aliases, cycles, reachable caches, weak backlinks, restoration after exception, restoration of an initially disabled state, normal and zero-record checksum behavior, invalid bounds, bounded callback sample recording, and memory/cleanup policy contracts. The memory test checks `peak >= current`, not a platform-specific number. The pause test requests a bounded frequent-collection run and expects an event in this conventional baseline. It does not assert exact counts or durations. The test verifies the callback registry and policy are restored on normal exit; the separate injected-exception test covers GC policy restoration. Do not claim the suite proves all failure paths, free-threaded behavior, production resource release or native memory correctness. Add independent failure tests as part of your practice.

### 7.1 Diagnostic decision table

| Symptom | Possible explanation | Next controlled test | Wrong response |
|---|---|---|---|
| Traced memory increases each phase, weak refs still live after full GC | Reachable owner, special finalization behavior | Inspect known roots and retainers after dropping observation references | Run `collect()` in an infinite loop |
| Weak refs die after explicit GC; memory rises between collections | Unreachable cyclic graph waiting for collection | Measure phase growth and collection counts with unchanged input | Label all delayed reclamation a permanent leak |
| Large RSS after object disposal | Allocator retention, resident mappings or native state | Compare traced and process metrics separately; investigate native allocations if warranted | Assert that RSS equals Python live bytes |
| Frequent short callback intervals | Allocation churn / young-generation activity | Inspect object construction and GC deltas; compare workload latency uninstrumented | Disable GC globally |
| Rare long callback intervals | Older tracked state, finalization work, large candidate set or scheduling | Record oldest generation and per-request timing separately | Assume callback time is pure CPU time |
| `gc.garbage` grows | Debug SAVEALL or actual uncollectable objects | Inspect flags and object types in an isolated process | Clear a production diagnostic list without ownership agreement |
| Weak-reference cache misses unexpectedly | Target no longer strongly owned | Check cache semantics and business contract | Treat weak refs as permanent cache entries |
| Traceback retains large data | Exception or logging registry retains frames | Remove unnecessary retained exception references | Force full GC every request |
| Tests pass but process stalls | Unrelated callbacks, finalizers, external resource waits | Use bounded subprocess timeout, reduce workload, inspect controlled trace | Rely on GC to close sockets or interrupt threads |

### 7.2 Practical safety and cleanup

The experiments are single-process, single-threaded, finite and synthetic. No credentials, production process attachment or third-party installation is necessary. Do not expand them to real customer data or launch many copies simultaneously. If a run fails, preserve the traceback, discard incomplete results and restart the isolated interpreter; do not reuse potentially contaminated state. A process timeout is an outer test safety mechanism, not a guarantee that all application resources were closed. Use normal `finally` and context-managed cleanup first. For an authorized service investigation, get owner approval, use a staging reproduction, define the maximum diagnostic window and memory budget, sanitize paths and metadata and remove instrumentation after capture. Never log `repr()` of arbitrary referrers or finalizer contents.

## 8. Independent coding exercises (do not read a generated solution first)

For all exercises: use the same conventional 3.13 baseline, no paid service or additional dependency, one local process per diagnostic experiment, synthetic inputs, record exact interpreter/build/thresholds, use a 10-second subprocess timeout per small script, and keep memory within the stated payload budget plus overhead. Use `try/finally` to restore GC policy; verify original state after normal and exceptional exits. Work in a separate practice directory. The shared evidence format in Section 10 applies to each exercise. These tasks are scoped practice, not extra required files in the curriculum tree.

### Exercise 1 — Draw and prove three ownership graphs (beginner)

**Problem:** implement a self-cycle, a two-node cycle and a reachable cycle in a cache. For each, produce a weak reference, remove the selected owner, request one full collection at a controlled point and record the state before and after. Use at most ten small nodes, no external resources. Contract: the function returns a dictionary of Boolean observations. Predict all results before running. Include a zero-owner acyclic control and a case with two independent roots; remove the roots one at a time.

**Hints:** a self-link is one internal strong edge; a list entry is another root path. Store only weak observations outside the graph, not the referents themselves.

**Acceptance:** tests distinguish acyclic disposal, isolated cycle reclamation, and reachable cache survival. Explain each graph's ownership path and why exact `collect()` return counts are not asserted. Record code, commands, output and a diagram; demonstrate an independent modification without AI.

### Exercise 2 — Retention in a diagnostic registry (intermediate)

**Problem:** simulate 128 jobs, each owning a 4 KiB payload and a pair of linked metadata nodes. A diagnostics registry accidentally retains all jobs. The intended contract exposes only the newest eight diagnostic IDs and returns a checksum of processed values. Implement a retaining baseline and a bounded candidate. Keep raw payload creation below 1 MiB. Repeat two equal phases after warm-up. Compare current and peak traced bytes, owner cardinality, weak-reference outcomes and checksum. Use explicit cleanup and no external resources.

**Hints:** inspect the registry's ownership rather than increasing GC frequency; `deque(maxlen=8)` may suit a recent-history contract, but test order and eviction behavior. Break cycles only if the relationship is not externally observable.

**Acceptance:** the candidate retains at most eight records and returns the correct recent IDs for empty, fewer than eight and more than eight jobs. A full collection before fixing the registry must not be described as freeing reachable records. Provide the trace evidence and explain what the metric excludes. A lower byte count alone is not sufficient if recent-history behavior changes.

### Exercise 3 — Weak backlink and finalization contract (intermediate)

**Problem:** implement a parent/child model in which the parent owns the child, the child can outlive the parent if a caller retains it, and `child.parent` returns the parent or `None`. Use 10 parents at most; create weak-reference observations and prove that removing the parent owner does not prevent the child from continuing to function. Contrast with an intentionally strong backlink. Add an explicit resource scope using a temporary file with `with` and an injected exception; verify `closed` independently of GC. Do not depend on destructor order. Use an isolated temporary directory and automatic cleanup.

**Hints:** distinguish the weak-reference object from its referent. Fetch the referent once. A strong backlink changes lifetime even if the current output is identical. Test both live and expired cases.

**Acceptance:** independently test parent alive, expired parent, externally held child, unsupported weak-reference type or invalid input as relevant, and normal/exceptional file closure. Explain why the weak-reference design is valid for the stated ownership contract. No finalizer-based file cleanup is accepted as the primary solution.

### Exercise 4 — GC-policy experiment with two workload sizes (advanced)

**Problem:** reproduce Section 6 with n=1,000 and n=4,000, payload size=512, baseline plus two threshold alternatives. Add the GC-off control only with bounded workload and explicit cleanup. Use at least five trials per mode per policy/size, ideally a fresh subprocess per trial, alternate or randomize order, record exit codes and raw values. Keep total payload per trial below 5 MiB plus overhead; run sequentially, never all subprocesses in parallel. A timeout must mark that trial invalid, not substitute a fake time. Report checksum, full latency including cleanup as a separate end-to-end measurement, traced peak/current, callback events and their duration distribution. Do not instrument the primary timing runs with tracemalloc or callbacks.

**Hints:** create an A/A comparison and measure variation before deciding a threshold. Use a fixed clock, byte units and a manifest. A collection event may include younger generations and the callback changes the observation.

**Acceptance:** identical outputs, complete raw runs and environment metadata, correct restoration, a justified resource budget, separate scope definitions, and a decision of accept/reject/inconclusive supported by observations. An inconclusive result is a valid outcome. If you cannot run the complete matrix, state which parts are unverified and do not invent missing data.

### Exercise 5 — Failure injection and AI-generated tuning review (advanced)

**Problem:** review the benchmark's cleanup scopes. Add tests that inject an exception after `tracemalloc.start()` and after callback registration, then verify trace state, callback registry, original thresholds and enabled state. Add invalid parameter tests for mode, metric, negative counts, oversized payloads, and a callback overflow boundary. Make the changes yourself before asking AI to review. A deliberately bad candidate that leaves automatic GC disabled after failure must fail an independent holdout test. Keep the holdout separate; do not change the test to match incorrect behavior. Use small workloads and no permanent settings changes.

**Hints:** use a controlled test double around `workload` that raises only during the measured phase; warm-up also calls `workload`. Preserve original exception and restoration. Beware of measuring with a callback still registered after a failure.

**Acceptance:** baseline and candidate test transcripts, demonstrated failure of the deliberately broken policy, successful correction, no leaked instrumentation, and a written explanation of every changed line. No performance claim is allowed unless correctness passes first. This is independent engineering verification, not an invitation to generate a complete solution with AI.

## 9. Industry applications and production judgment

| Engineering context | Example symptom | Appropriate first action | Trade-off |
|---|---|---|---|
| Software/backend engineering | Request objects retained by callbacks | Trace subscription and owner lifecycle | Weak references may alter availability guarantees |
| Data engineering | Graph-rich ETL transforms build cycles across batches | Compare ownership and batch-scoped cleanup | Retaining entire graphs may be required for joins |
| MLOps / ML serving | Python request preparation exhibits latency spikes | Correlate GC events with request metrics in staging | Native tensor/GPU memory requires other tools |
| Generative AI / RAG | Document/page metadata and tracing closures survive ingestion | Bound registries, clear completed work, verify document contract | Diagnostic retention helps debugging but costs memory |
| Agentic AI | Tool-call histories and callbacks retain large contexts | Define bounded history and explicit task lifecycle | Pruning history may affect application correctness |
| SRE and platform engineering | Worker RSS grows across a shift | Combine memory metrics, trace ownership and workload phases | Restart may temporarily mitigate pressure, not fix cause |
| AI infrastructure | Python scheduler allocates many short-lived objects | Profile object churn and measure service throughput | GPU allocations and distributed state are outside GC scope |

### 9.1 Production change checklist

Define the incident symptom and objective (e.g., memory budget, request p99, throughput). Identify allocation and ownership evidence, not just a memory dashboard. Form one hypothesis and select a bounded staging workload. Measure default policy first. Prefer changes to unnecessary retention and avoid premature threshold tuning. Verify contracts, failure paths and concurrency implications. Compare uninstrumented request timing and separate memory metrics, including RSS where relevant. Record exact interpreter build and version, dependencies, hardware and GC settings. Propose a configurable, reversible change with explicit owner approval and a rollback plan. Monitor regressions under realistic traffic patterns; reject changes that violate any hard correctness or resource constraint. A canary or controlled rollout is a deployment discipline, not something this local lesson executes. A library should not silently change global GC policy; expose the decision to the application owner instead.

## 10. Assessment, evidence and mastery gate

Answer independently before consulting notes. A correct answer should include reasoning, not just an API name.

1. Explain why `del x` need not destroy the object referred to by x.
2. Draw a two-node isolated cycle and account for its strong references before and after external roots are removed.
3. Why can `gc.collect()` not reclaim a cycle reachable from a cache?
4. What continues to happen when automatic GC is disabled on conventional CPython?
5. Distinguish reference counting from cyclic collection and Python language guarantees from implementation characteristics.
6. Explain what threshold0 controls and why it is not a memory limit.
7. Explain why a higher-generation collection does not mean only objects of that generation are processed.
8. What changed in early 3.14, and why should a 3.14.5 user not assume the same policy semantics?
9. How would you distinguish free-threaded build support from current GIL status?
10. When would a weak backlink be wrong even if it reduces peak memory?
11. Why can `gc.get_referrers()` change the behavior of the investigation, and what can it miss?
12. What is the danger of `DEBUG_SAVEALL`, and how does it relate to `DEBUG_LEAK`?
13. Why do callback intervals not directly measure per-request p99 or CPU execution time?
14. Given a 2,048 KiB baseline peak and a 256 KiB candidate peak, compute the reduction. What correctness and memory-scope checks are needed before adoption?
15. Explain why a GC-off workload may appear fast while its full lifecycle is slower, and why files must still be explicitly closed.

### Evidence template for each independent experiment

Record: problem and public contract; prerequisite check; graph before/after; input size and payload bound; exact `python -VV`, build flag, GIL state, OS and machine; original thresholds/enabled state and modified policy; benchmark scope and instrumentation; commands and exit status; expected values and actual outputs; raw trials and calculated summaries; correctness/negative tests and cleanup proof; observations versus hypotheses; limitations and decision; one independently implemented change and its retest. Keep sensitive data out of artifacts. Do not mark an experiment passed based on a generated answer or a successful print statement alone.

### Mastery criteria

- Explain the ownership diagrams and predict weak-reference outcomes without memorizing outputs.
- Implement a new cycle and a root-retention case independently, verify normal and failure paths, and distinguish both with evidence.
- Explain every configuration field and callback metric in the benchmark; identify measurement scope and confounders.
- Produce two comparable workload sizes and an evidence-backed decision, with raw observations and honest uncertainty.
- Demonstrate that configuration, callbacks and tracing are restored after failure. Prove external resource cleanup independently of garbage collection.
- Explain why the actual interpreter build and patch release matter, and do not generalize beyond tested runtime.
- Defend the design and modify the code without AI assistance. Review any AI-generated change against unchanged tests and independent holdouts.

If a mastery criterion is unmet, repeat the relevant section and exercise before advancing. A completed document is not evidence of learner mastery. The next scheduled lesson, `11-memory-vs-throughput-tradeoffs-for-streaming-data.md`, extends this investigation to bounded streaming and chunk-size trade-offs. Use the same baseline discipline and ownership reasoning; do not treat streaming as an automatic guarantee of constant memory.
