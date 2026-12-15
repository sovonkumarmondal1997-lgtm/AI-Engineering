# tracemalloc and Memory Leak Hunting

**Discipline:** 02-Python Programming & DSA / 01-Programming & Computational Thinking  
**Category:** C06-Concurrency, Parallelism and Performance Engineering  
**Module:** 21-Profiling-Memory-and-Runtime-Performance  
**Subcategory:** SC02-Memory-Allocation-Garbage-Collection-and-Streaming  
**File:** `04-tracemalloc-and-memory-leak-hunting.md`  
**Study position:** 26/37 category; 05/16 module.  
**Baseline:** conventional CPython 3.13; standard library only.  
**Suggested learning time:** 3–5 hours, plus independent remediation and practice.

## 1. Purpose, prerequisites and outcomes

A service that starts at 200 MiB and eventually consumes 2 GiB may be leaking objects, holding a legitimate cache, retaining allocator pages, or allocating native buffers. Restarting the service might temporarily relieve the symptom but does not explain the cause. Your job as an engineer is to establish which memory is growing, where the allocation originated, what owns the allocation, whether that ownership is intentional, and whether a corrective change preserves the contract.

Previously in SC01 you learned how to identify execution hotspots and compare equivalent workloads. Apply that same discipline to memory. Time profiling is not allocation profiling; never infer memory ownership from a slow function. This file establishes the Python allocation investigation workflow. File 05 takes it further with Memray; File 06 owns detailed cyclic-GC behavior and tuning; File 11 owns streaming/batch throughput trade-offs. Module 27 owns deeper interpreter implementation internals. GPU memory and distributed memory diagnosis belong to the later AI infrastructure and systems disciplines.

| Prerequisite | Check yourself | Revisit if needed |
|---|---|---|
| OS address space, RAM, process isolation | Why can two processes report some of the same resident pages? | Computer Fundamentals memory/OS topics |
| References, mutability, collections | What happens if two names refer to the same list and one is deleted? | Modules 02, 05, 13 |
| Functions, scope, exceptions | When does a local reference disappear, and how does `finally` help? | Modules 04, 06 |
| Iteration and resource ownership | Why can a generator retain state across a yield? | Module 12 |
| Testing and bounded execution | Can you prove a cache contains at most 32 entries after many requests? | Modules 09, 18, 19, 20 |
| Profiling and benchmarking | Why separate instrumentation from timing? | 21.01–03, 21.10 |

If the first three checks are unclear, revise before coding. The standard-library exercise does not require external profiler installation; it does not replace the earlier py-spy mastery requirement. Follow: theory → predict → run → inspect → explain → change one variable → verify → independently reproduce.

After completing this lesson you should be able to distinguish six memory measures, capture and compare snapshots correctly, explain what a trace can and cannot prove, isolate retained state from transient peaks, trace an ownership path, compare a bounded cache against an unbounded history, measure process RSS separately, preserve functional behavior, and defend a memory diagnosis using raw evidence. Completing the document is not the same as demonstrating those abilities.

## 2. Memory from first principles

### 2.1 Objects, references and storage

When Python evaluates `data = bytearray(4096)`, it creates a mutable object and obtains storage for its contents. The name `data` refers to the object. A second name `alias = data` does not create another 4096-byte buffer. A separate call to `bytearray(4096)` does. Object overhead, allocated capacity, bookkeeping, and alignment mean the total allocation is not necessarily equal to the requested payload. The Python interpreter and OS cooperate but measure different layers:

```text
application roots (module state, live frames, caches, tasks)
         | strong references
         v
Python objects and owned buffers ---> extension-owned/native buffers (sometimes)
         | allocator requests / releases
         v
interpreter + native allocator (reuse, pools, fragmentation)
         | maps / reserves / commits pages
         v
virtual address space ---> resident pages in RAM, shared pages, swapped pages
```

The arrows are conceptual, not a one-to-one mapping. A block may be smaller than a page; many blocks can share a page. Freeing one block does not necessarily empty its page. A virtual address reservation need not be resident; touching pages can increase resident usage even if virtual size stays constant. Conventional CPython manages object lifetimes largely via reference counting with cyclic-GC support. When an object becomes reclaimable, its allocator may make storage reusable without immediately returning pages to the operating system. Other interpreters and builds can behave differently; do not rely on immediate reclamation as a language contract.

### 2.2 Ownership and retention

Consider a request handler that appends every processed document buffer to a module-level history. When the handler returns, its local variable may vanish, yet the buffer remains reachable from the history. GC has no way to infer that the business no longer needs that buffer. This is logical retention, not necessarily an unreachable C allocation. A leak diagnosis requires evidence that retained resources exceed their intended lifetime or policy; merely observing an increase is insufficient.

```text
Before processing:  worker -> history []
After three calls:  worker -> history [ A, B, C ] -> three buffers
After a fourth:     worker -> history [ A, B, C, D ] -> four buffers
After clear:        worker -> history []   (if no other owners, buffers releasable)
```

Common roots: unbounded dictionaries indexed by request IDs; histories, logging buffers and metrics labels; callbacks/closures capturing large arguments; futures retaining results or exceptions; exception tracebacks retaining frame locals; long-lived generators retaining local variables; queues with no effective capacity; caches with no eviction or invalidation. A cycle can retain unreachable objects until cyclic collection, but not all retained objects are in cycles. `del name` removes one binding, not all references. An explicit `gc.collect()` cannot reclaim still-reachable data. Never use GC as a deterministic file/socket cleanup mechanism.

### 2.3 Distinguish growth patterns

| Pattern | Possible interpretation | Confirmation needed |
|---|---|---|
| One-time increase then plateau | Imports, lazy initialization, intentional cache warm-up | Repeat comparable post-warm-up phases and verify capacity |
| Peaks during each request then low checkpoints | Temporary allocations or buffering | Measure peak within the operation; snapshots may miss temporary blocks |
| Checkpoints increase with completed requests | Retained results, cache cardinality, logical leak | Check allocation deltas, owners and contract |
| Traced checkpoints flat, RSS increases | Native allocations, allocator retention, mapped pages, or trace coverage gaps | Separate OS/native measurements |
| RSS remains high after traced allocations fall | Reuse/fragmentation or other live/native memory | Repeat workload, inspect mapping/accounting; not proof of a specific allocator cause |
| Both stable, but container OOM | Other workers, cgroup total, or missed spikes | Inspect whole resource budget and peak frequency |

Do not diagnose from shape alone. A bounded cache can grow slowly to its limit. A plateau at an unacceptable high memory level is still a resource problem. A finite synthetic test cannot prove that a real service will never leak.

## 3. Memory measurements and reasoning

| Measure | What it answers | What it does not answer |
|---|---|---|
| Current traced bytes | How many bytes in currently tracked allocations exist now? | Total resident process memory |
| Peak traced bytes | Highest simultaneous tracked bytes since start/reset | Total bytes allocated over the interval |
| Snapshot live bytes | Which tracked blocks existed at this checkpoint and their allocation sites | Short-lived allocations freed before snapshot or owner graph |
| Native allocation bytes | How much memory a specified native allocator/tool sees | All GPU/driver/device memory unless instrumented |
| RSS | How much of process mapped memory is resident at observation time | Unique process ownership, live Python objects or true continuous peak |
| Virtual memory size | Size of address-space mappings/reservations | Physical RAM consumption |
| Peak RSS (high-water mark) | Maximum observed by OS accounting over its defined scope | Present RSS; reset by Python `reset_peak()` |
| Retained memory | Storage still held beyond a chosen logical boundary | Necessarily a leak or a single universal metric |
| Profiler metadata | Storage used by the tracing mechanism | Entire overhead of collecting, formatting and retaining snapshots |

On Linux `/proc/self/status` exposes VmRSS, VmSize and VmHWM. VmRSS is an approximate observation; the `smaps_rollup` interface, where supported and authorized, can provide more detailed accounting including proportional sharing. RSS can count shared pages in multiple processes. Do not sum it across workers and label the total unique physical RAM. On other systems use a supported OS-specific tool, recording units and definition; do not substitute Unix `ru_maxrss` (a high-water metric whose units depend on OS) for current RSS. A missing metric is unknown, not zero. GPU allocated/reserved memory, native thread stacks, memory maps, and libraries may require different tools. No one number completely describes memory use.

### 3.1 Units and arithmetic

Use B for bytes, KiB = 1024 B, MiB = 1024² B, GiB = 1024³ B. Decimal kB/MB use 1000/1,000,000; Linux proc status labels its 1024-byte units `kB`. Write explicit units in reports.

Illustrative calculation (not a measurement): a batch retains 128 buffers of 4096 B each. Payload growth = 128 × 4096 = 524,288 B = 512 KiB. Four batches retain 512 additional buffers = 2,097,152 B = 2 MiB. A 32-entry bounded history needs 131,072 B = 128 KiB of payload, plus container and object costs. A single buffer used transiently adds 4 KiB of payload while being processed. The next allocation may overlap the previous one during replacement, so peak can exceed the final history size.

Given snapshot baseline S0 = 300 KiB, S1 = 480 KiB, S2 = 660 KiB after two equal batches of 100 records:

- Net growth at S2 = 660 − 300 = 360 KiB.
- Average retained growth per measured record = 360 × 1024 / 200 = 1843.2 B/record.
- If baseline/candidate peak is 660/330 KiB, reduction = (660 − 330)/660 × 100 = 50%.
- If the candidate baseline delta is negative, report the signed delta; do not use a percentage reduction against a zero or negative reference.

Extrapolating 1843.2 B/record to production is a conditional hypothesis, not proof: cache caps, workload mix and allocation behavior can change. Repeated same-size batches enable comparison. For a memory budget, use a defensible workload maximum, expected concurrency and per-item sizes, not only the average. In the bounded-history contract, storage is O(K × S) for capacity K and bounded payload S, whereas all-record history is O(N × S). Count alone is insufficient if S is unbounded. Total bytes allocated over time can still be O(N × S) for all variants; retention and allocation churn are different concerns.

## 4. How tracemalloc works

`tracemalloc` is a standard-library debugging instrument that records allocation metadata through the interpreter's allocation tracking facilities. It associates a tracked live memory block with its size, allocation traceback, and domain. When the block is released, its live trace disappears. Tracking begins only after activation (including startup activation if selected). It does not reconstruct all earlier allocations or every native allocation in the process. Some extensions explicitly track their native allocations, including distinct domains; other native buffers are invisible. Domain 0 is Python's standard trace domain, not a guarantee of an exclusively Python-language allocation.

```text
start tracking -> allocate A -> store trace (site, size, stack, domain)
               -> allocate B -> store trace
snapshot S1: A and B
               -> release A -> remove its live trace
               -> allocate C -> store trace
snapshot S2: B and C
compare S2 - S1: negative A, unchanged B, positive C (grouped by selected key)
```

This is not a log of every alloc/free event. A snapshot records currently traced blocks. It cannot tell you the full history of allocation churn between snapshots, an object's business importance, or which reference still owns it. A stack at the allocation site answers how it was created, not how it is retained. The same line can allocate thousands of buffers from unrelated callers; deeper traceback grouping can distinguish paths. The snapshot may include allocations from unrelated parts of the interpreter, background threads, and measurement code itself. Use a disposable process and a clearly defined workload.

### 4.1 Lifecycle and main APIs

| API | Meaning and important boundary |
|---|---|
| `start(nframe=1)` | Enable tracking, recording up to nframe frames; choose depth before capture; no backfill |
| `is_tracing()` | Check whether a tracer already exists; avoid stopping someone else's instrumentation |
| `get_traceback_limit()` | Configured traceback depth while active |
| `get_traced_memory()` | Pair `(current, peak)` in bytes for tracked blocks |
| `reset_peak()` | Set peak to current; preserve current traces and comparability |
| `get_tracemalloc_memory()` | Internal trace storage in bytes, not all measurement overhead |
| `take_snapshot()` | Capture live traces; requires tracing active |
| `clear_traces()` | Discard recorded allocation traces without stopping; destroys continuity of comparisons |
| `stop()` | End tracking and discard live trace records; previously captured snapshot objects still exist |
| `get_object_traceback(obj)` | Allocation traceback if available, otherwise `None`; not all buffers of an object |

Use `try/finally` to stop a tracer you own even when the workload fails. Starting tracemalloc is process-wide, not scoped to a single function by default; a context wrapper defines your ownership, not a thread-local tracer. Do not call `start()` or `stop()` in every request of a shared production application. You can start at interpreter boot via `python -X tracemalloc=5 your_script.py` or the `PYTHONTRACEMALLOC=5` environment variable. Use a different entry point that expects an already-active tracer rather than combining startup activation with the guided scripts below, which reject it. Set startup configuration only for the child process you intend to diagnose. Avoid modifying global machine settings. On Windows shell syntax differs, but the `-X` command is portable on compatible CPython.

### 4.2 Snapshot statistics and filtering

`Snapshot.statistics('filename')` groups by source file; `'lineno'` by allocation file/line; `'traceback'` by recorded stack. Each statistic has `size`, `count` and `traceback`. Counts are memory blocks, not necessarily object counts. Average bytes per block is `size / count` when count is positive. `compare_to(old, key)` returns grouped deltas: `size` and `count` describe the newer snapshot, `size_diff` and `count_diff` compare it with the older one. A negative difference indicates fewer bytes or blocks in that group; it does not prove that specific objects were freed, because blocks may be replaced. Results are sorted primarily by absolute size difference, so large reductions can appear before growth. Filter for positive deltas if searching growth but retain full data for analysis.

Use equivalent scope, depth and capture boundary for both snapshots. `Filter(True, pattern)` selects matching file names; `Filter(False, pattern)` excludes matches. Patterns use filename matching rather than regular expressions. Default matching considers the most recent frame; `all_frames=True` can include allocations called from the selected path. `DomainFilter` selects domains. Include filters passed in one call combine with OR; an exclusion can reject a matching trace. Apply sequential filters if you require intersection. Filtering hides evidence; preserve a full authorized snapshot when feasible and do not mistake filtered net bytes for entire process bytes. `cumulative=True` for file/line grouping attributes a block to multiple stack frames; adding those totals can double-count. Keep non-cumulative totals for additive accounting.

A worked illustrative row: `size=48 KiB (+16 KiB), count=12 (+4)` means current grouped bytes 49,152, previous 32,768; current blocks 12, previous 8. The average current block is 4096 bytes. It does not prove four objects survived. A row with `size=0 B (-8 KiB), count=0 (-2)` shows a site absent now but present before.

### 4.3 Small guided demonstration: snapshot API

**Goal:** learn lifecycle, traceback grouping, filtering and local snapshot storage before investigating a multi-phase workload. Beginner/intermediate; prerequisites §1. Use a fresh CPython 3.13 terminal with no external tracer. Create `snapshot_demo.py` in a disposable practice directory (not a curriculum folder). A single 8192-byte buffer is the fixed synthetic input. The output is a trace, three groupings, delta, round-trip check and peak values. No credentials, external files, or packages are needed. The temporary snapshot is removed by its context manager. Stop on error or if the process runs unexpectedly long; never load someone else's snapshot.

```python
from pathlib import Path
from tempfile import TemporaryDirectory
import tracemalloc as tm


def make_buffer():
    return bytearray(8192)


def main():
    if tm.is_tracing():
        raise RuntimeError('start a fresh interpreter')
    tm.start(5)
    try:
        before = tm.take_snapshot()
        data = make_buffer()
        after = tm.take_snapshot()
        frame = tm.get_object_traceback(data)
        print('object traceback:', list(frame.format()) if frame else 'unavailable')
        scope = (tm.Filter(True, str(Path(__file__).resolve())), tm.DomainFilter(True, 0))
        # Apply domain and filename independently: include filters use OR logic.
        def select(snap):
            return snap.filter_traces(scope[:1]).filter_traces(scope[1:])
        scoped = select(after)
        for key in ('filename', 'lineno', 'traceback'):
            stats = scoped.statistics(key)
            print(key, [(s.size, s.count) for s in stats[:3]])
        for item in scoped.compare_to(select(before), 'lineno')[:5]:
            print('delta', item)
        with TemporaryDirectory() as directory:
            path = Path(directory) / 'own.snap'
            after.dump(str(path))
            restored = tm.Snapshot.load(str(path))
            assert len(restored.traces) == len(after.traces)
            print('trusted snapshot round trip: OK')
        del data
        print('current and peak bytes:', tm.get_traced_memory())
        tm.reset_peak()
        print('reset peak:', tm.get_traced_memory())
        # Clear only in a disposable demonstration; old snapshots still exist.
        tm.clear_traces()
        print('tracing still active:', tm.is_tracing())
    finally:
        tm.stop()


if __name__ == '__main__':
    main()
```

Run `python snapshot_demo.py`. Predict whether the recorded size equals 8192 exactly. In a local CPython 3.13.5 run, the allocation row contained 8249 B across two blocks; this is not a portable exact-size assertion. A traceback identified `make_buffer()` and its caller. The trusted snapshot round-trip passed. `reset_peak()` preserved traces, whereas `clear_traces()` kept tracing active but invalidated continuity. Printing and formatting add allocations, so values read at the end also reflect diagnostic work. The initial `before` snapshot predates the buffer; the filtered comparison sees the buffer despite later formatting. Snapshot serialization is pickle-backed in this implementation; load only files you generated and trust. Snapshot paths and source locations may reveal sensitive information even without raw payload bytes. Keep them local, set access restrictions and delete them according to policy.

**Try independently:** take a snapshot after deleting `data` but before clearing traces; compare with `after` and look for negative deltas. Do not compare across `clear_traces()` as if it were an uninterrupted trace. Run with depth 1 and explain which caller context disappears. Success means you can identify the allocation site, explain the difference in grouping and show clean shutdown on an injected exception. If `None` is returned for the traceback, check whether allocation happened before activation or outside tracked coverage. If the filter returns nothing, check actual path and selection rule; do not force an expected number.

## 5. Engineering methodology: investigate before changing code

1. Define ownership and required lifetime. E.g. a worker returns count/checksum and may retain only 32 recent records for local diagnostics; no full history requirement. If full history is required, moving it to a durable store is a separate design, not silent deletion.
2. Define a bounded representative workload, phase boundaries, record size, maximum concurrency and stop condition. Begin with one sequential worker to isolate memory from interleaving.
3. Create a fresh baseline, record runtime, build and configuration, warm the worker, finish work and measure at a consistent checkpoint. Keep GC policy constant across phases.
4. Record current and peak traced bytes, snapshots and (in a separate uninstrumented run) process RSS. Take enough repeated checkpoints to distinguish warm-up from persistent growth. Take separate timing observations with tracer off; a trace can perturb allocation and scheduling.
5. Compare snapshots under the same filters. Investigate the largest positive differences. Examine allocation line, callers and block counts, then inspect logical ownership in code. Do not assume a top allocation line is the owner.
6. Build a falsifiable hypothesis: if history owns buffers, then clearing it after work should reduce the relevant live bytes; replacing it with bounded history should eliminate payload growth after warm-up.
7. Verify correctness (outputs, ordering, retention, failure and edge cases) before measuring the candidate. Change one thing at a time. Repeat measurements on fresh equivalent processes; retain all observations and scope notes.
8. Decide against a justified budget and workload. If evidence is insufficient, mark inconclusive; if native memory remains a problem, escalate to File 05/OS tools. Do not change allocator or GC settings to hide growth.

### 5.1 Ownership investigation in practice

A snapshot showing a buffer allocation in `payload()` gives the origin. Find callers via traceback grouping, then search for where buffers are appended, returned, cached, put in queues, or captured. In the upcoming lab, a direct path `Worker → history → bytearray` explains retention. A `clear()` experiment is a controlled intervention, not automatically a production fix. Verify that no second container, closure or caller still holds the same buffer.

`gc.get_referrers(obj)` is an optional diagnostic for immediate GC-visible referrers; it can miss non-GC-aware native containers and report temporary diagnostic references. It does not supply a complete path to roots. Restrict usage to a small disposable example and inspect types/known identities, not arbitrary object contents or representations. Keeping its returned list adds references; discard it after inspection. `gc.get_objects()` likewise is not a complete inventory of Python objects and may be expensive. `sys.getsizeof()` is shallow object size, not all referenced storage; blindly summing sizes can double count aliases and omit native memory. A weak reference to an appropriate weak-referenceable wrapper can check whether that wrapper is gone, but not total bytes or external resources; bytearray itself is not generally weak-referenceable. Deep GC tuning and reference-cycle experiments are deferred to File 06.

## 6. Guided lab: bounded history versus retained and transient buffers

### 6.1 Problem specification

A synthetic preprocessing worker processes fixed-size records. The service contract returns a count and integer checksum; a diagnostic feature may inspect the last 32 first-byte values in order. The reference implementation accidentally retains every buffer. The candidate retains only the latest 32; both return the same outputs and history view. A third release-only control has the same aggregate contract but no history feature: it is not a drop-in replacement if diagnostics are required. This is a memory experiment, not a claim about production ingestion throughput.

**Difficulty:** intermediate. **Tools:** standard library, CPython 3.13, terminal, editor; Linux optional for approximate RSS. No concurrency, network or dependencies. Each buffer is 4096 B, initialized with a deterministic repeated value derived from its index. Warm up with 32 records, then four batches of 128. Total cap 544, payload under 2.2 MiB before metadata. Max history 32 in bounded mode; no per-item output retention beyond history. Measurement metadata is finite (four rows and limited top differences). Use sequential fresh processes, no uncontrolled loops, no parallel stress or privileged operations. Allow a few seconds for each run; if a process stalls or memory rises unexpectedly stop it rather than increasing size. Required outputs: JSON result, count, retained length, trace phase metrics and deltas or plain RSS/timing observations, cleanup evidence and environment metadata. Exact count/checksum and recent history must match the oracle; memory measurements need not match the reference numbers exactly.

```text
fixed deterministic record index
          |
          v
payload() -> checksum update -> history policy (retain | bounded | release)
                                     |
            after each batch + GC checkpoint -> traced snapshot OR plain RSS
                                     |
                       after final result -> clear history -> observe again
```

The GC checkpoint standardizes this lab's observation boundary; it is not a production recommendation to collect on every request. The separate untraced timer surrounds `process()` only, excluding warm-up, explicit collection, snapshot capture, result formatting and cleanup. Thus it is an operation-level measurement, not full request latency or end-to-end service benchmarking. The RSS run includes process allocator effects and reporting objects. Use the prior File 10 methodology for application budgets and repeated end-to-end measurements.

### 6.2 Implementation

In the same scratch directory, create `memory_lab.py`. No additional files are required in the curriculum tree.

```python
"""Finite synthetic retention experiment; standard library only."""
import argparse
from collections import deque
from contextlib import contextmanager
import gc
import json
from pathlib import Path
import platform
import sys
import sysconfig
from time import perf_counter_ns
import tracemalloc as tm

SIZE = 4096
CAPACITY = 32
WARM = 32
BATCH = 128
PHASES = 4
MODES = ("retain", "bounded", "release")
SOURCE = str(Path(__file__).resolve())


def payload(index):
    # Unique mutable buffer; every byte initialized, no shared constant buffer.
    return bytearray([index % 251]) * SIZE


class Worker:
    def __init__(self, mode):
        if mode not in MODES:
            raise ValueError("unknown mode")
        self.mode = mode
        self.history = deque(maxlen=CAPACITY) if mode == "bounded" else []
        self.count = self.checksum = 0

    def process(self, n):
        if type(n) is not int or not 0 <= n <= BATCH:
            raise ValueError("invalid batch size")
        if self.count + n > WARM + PHASES * BATCH:
            raise ValueError("lab record limit exceeded")
        for index in range(self.count, self.count + n):
            buf = payload(index)
            self.checksum += len(buf) + buf[0]
            if self.mode != "release":
                self.history.append(buf)
            self.count += 1

    def result(self):
        return self.count, self.checksum

    def recent(self):
        # Expose only the last CAPACITY values, not the private buffers.
        return tuple(buf[0] for buf in list(self.history)[-CAPACITY:])

    def clear(self):
        self.history.clear()


@contextmanager
def owned_trace(depth=5):
    if tm.is_tracing():
        raise RuntimeError("use a fresh interpreter without active tracing")
    tm.start(depth)
    try:
        yield
    finally:
        tm.stop()


def rss_bytes():
    # Linux-specific, approximate process RSS. Never inspect other processes.
    if not sys.platform.startswith("linux"):
        return None
    try:
        with open("/proc/self/status", encoding="ascii") as stream:
            for line in stream:
                if line.startswith("VmRSS:"):
                    _, number, unit = line.split()
                    return int(number) * 1024 if unit == "kB" else None
    except (OSError, ValueError, UnicodeError):
        return None
    return None


def snapshot():
    # Most recent allocation frame only. Excludes unrelated allocation sites.
    return tm.take_snapshot().filter_traces((tm.Filter(True, SOURCE),))


def difference(new, old):
    stats = new.compare_to(old, "lineno")
    return {
        "net_bytes": sum(item.size_diff for item in stats),
        "net_blocks": sum(item.count_diff for item in stats),
        "top": [dict(site=str(item.traceback[0]), size=item.size,
                     count=item.count, delta=item.size_diff,
                     count_delta=item.count_diff) for item in stats[:5]],
    }


def checkpoint(worker, baseline):
    current, peak = tm.get_traced_memory()
    overhead = tm.get_tracemalloc_memory()
    # Capturing/reporting snapshots itself has costs; not timed.
    return dict(count=worker.count, retained=len(worker.history),
                current=current, peak=peak, tracer_bytes=overhead,
                diff=difference(snapshot(), baseline))


def traced(mode, depth):
    worker = Worker(mode)
    with owned_trace(depth):
        try:
            worker.process(WARM)
            gc.collect()
            baseline = snapshot()
            start_current, _ = tm.get_traced_memory()
            rows = []
            for _ in range(PHASES):
                tm.reset_peak()
                worker.process(BATCH)
                gc.collect()
                rows.append(checkpoint(worker, baseline))
            result, recent = worker.result(), worker.recent()
            before_clear = snapshot()
            worker.clear()
            gc.collect()
            cleanup = difference(snapshot(), before_clear)
            final_current, _ = tm.get_traced_memory()
            return dict(mode=mode, depth=depth, result=result, recent=recent,
                        baseline_current=start_current, phases=rows,
                        cleanup=cleanup, final_current=final_current)
        finally:
            worker.clear()


def untraced(mode):
    if tm.is_tracing():
        raise RuntimeError("untraced run requires tracing off")
    worker = Worker(mode)
    try:
        worker.process(WARM)
        gc.collect()
        rows = []
        initial_rss = rss_bytes()
        for _ in range(PHASES):
            start = perf_counter_ns()
            worker.process(BATCH)
            elapsed = perf_counter_ns() - start
            gc.collect()
            rows.append(dict(count=worker.count, retained=len(worker.history),
                             elapsed_ns=elapsed, rss=rss_bytes()))
        result, recent = worker.result(), worker.recent()
        worker.clear()
        gc.collect()
        return dict(mode=mode, result=result, recent=recent,
                    initial_rss=initial_rss, phases=rows, final_rss=rss_bytes())
    finally:
        worker.clear()


def main():
    parser = argparse.ArgumentParser(description=__doc__)
    parser.add_argument("mode", choices=MODES)
    parser.add_argument("--kind", choices=("trace", "plain"), default="trace")
    parser.add_argument("--depth", type=int, choices=(1, 5, 10), default=5)
    args = parser.parse_args()
    report = traced(args.mode, args.depth) if args.kind == "trace" else untraced(args.mode)
    report["environment"] = dict(python=sys.version, implementation=platform.python_implementation(),
        platform=platform.platform(), machine=platform.machine(),
        gil_build=sysconfig.get_config_var("Py_GIL_DISABLED"),
        gil_enabled=getattr(sys, "_is_gil_enabled", lambda: None)(),
        gc_enabled=gc.isenabled(), gc_threshold=gc.get_threshold())
    print(json.dumps(report, indent=2))


if __name__ == "__main__":
    main()
```

Walk through the code before executing it. `payload` produces distinct mutable buffers rather than reusing one constant, so the allocation experiment is meaningful. `Worker.process` validates the batch and total caps before mutating state. The checksum is cumulative; indexes follow the prior count. The `deque(maxlen=32)` automatically evicts the oldest reference as a new item arrives. The unbounded list is bounded by the experiment's global cap, not safe as a long-running service policy. `recent()` returns the diagnostic values, not raw buffers; in the reference it temporarily copies history, outside the phase metrics, so the recorded peaks are not full-lifecycle peaks. `clear()` removes the worker's references but does not promise RSS will shrink.

`owned_trace` rejects existing instrumentation and stops its own tracer in `finally`. `snapshot` restricts to this script's most recent allocation frame, not the entire program. `difference` reports sums of signed non-cumulative differences and a five-row detail sample; the sums use all matching statistics, not just five rows. `checkpoint` captures global traced current and peak before collecting its own snapshot. The measurement harness still allocates rows and retained summary dictionaries across phases, so small net growth even in release mode is expected. Examine the payload allocation site separately. `reset_peak()` starts each phase with already-live storage; the returned peak is an absolute level, not growth relative to zero. `cleanup` compares the after-clear and immediately-before-clear snapshots. It records what changed, not an exact byte accounting of every buffer. The helper uses the Linux process's own status file and returns `None` if unavailable; it does not claim a cross-platform RSS API. Each mode uses the same input and GC boundary. The primary retention observation is taken before result/history reporting; explicit cleanup afterwards is a separate diagnostic intervention.

### 6.3 Correctness and failure testing

Create `test_memory_lab.py`. Test actual behavior, not a profiler's text formatting or an exact byte total. The retention signal test uses broad bounds derived from payload size; these are lab-specific and could need review on a different interpreter. Do not relax them to hide a real retention regression. The actual business invariant is the bounded history, independent of any measurement tool.

```python
import unittest
from pathlib import Path
import tracemalloc as tm
from memory_lab import (Worker, MODES, SIZE, CAPACITY, WARM, BATCH, PHASES,
                        owned_trace, traced, untraced, payload)


class LabTests(unittest.TestCase):
    def test_payload_independence(self):
        a, b = payload(7), payload(7)
        self.assertEqual(len(a), SIZE)
        a[0] = 99
        self.assertEqual(b[0], 7)

    def test_equal_outputs_and_history(self):
        n = WARM + BATCH * PHASES
        oracle = (n, n * SIZE + sum(i % 251 for i in range(n)))
        tail = tuple(i % 251 for i in range(n - CAPACITY, n))
        for mode in MODES:
            w = Worker(mode)
            w.process(WARM)
            for _ in range(PHASES):
                w.process(BATCH)
            self.assertEqual(w.result(), oracle)
            self.assertEqual(w.recent(), () if mode == "release" else tail)
            self.assertEqual(len(w.history), dict(retain=n, bounded=CAPACITY, release=0)[mode])
            w.clear()
            self.assertEqual(len(w.history), 0)
            self.assertEqual(w.result(), oracle)

    def test_invalid_and_empty(self):
        with self.assertRaises(ValueError):
            Worker("invalid")
        w = Worker("bounded")
        w.process(0)
        self.assertEqual(w.result(), (0, 0))
        for value in (-1, BATCH + 1, True, 1.5):
            with self.assertRaises(ValueError):
                w.process(value)
        self.assertEqual(w.result(), (0, 0))

    def test_total_limit(self):
        w = Worker("retain")
        w.process(WARM)
        for _ in range(PHASES):
            w.process(BATCH)
        old = w.result()
        with self.assertRaises(ValueError):
            w.process(1)
        self.assertEqual(w.result(), old)
        w.clear()

    def test_trace_cleanup_on_failure(self):
        with self.assertRaisesRegex(ValueError, "synthetic"):
            with owned_trace():
                raise ValueError("synthetic")
        self.assertFalse(tm.is_tracing())

    def test_do_not_stop_other_tracer(self):
        tm.start()
        try:
            with self.assertRaises(RuntimeError):
                with owned_trace():
                    self.fail("must not enter")
            self.assertTrue(tm.is_tracing())
            with self.assertRaises(RuntimeError):
                untraced("retain")
        finally:
            tm.stop()

    def test_retention_signal(self):
        a, b, c = (traced(mode, 5) for mode in MODES)
        # Payload lower bound is derived from contract, not an exact byte total.
        self.assertGreaterEqual(a["phases"][-1]["diff"]["net_bytes"], BATCH * PHASES * SIZE)
        self.assertLess(a["cleanup"]["net_bytes"], -BATCH * PHASES * SIZE)
        for row in (b, c):
            self.assertLess(abs(row["phases"][-1]["diff"]["net_bytes"]), BATCH * SIZE)
        self.assertEqual(a["result"], b["result"])
        self.assertEqual(b["result"], c["result"])
        self.assertFalse(tm.is_tracing())

    def test_plain_report(self):
        r = untraced("bounded")
        self.assertEqual(len(r["phases"]), PHASES)
        self.assertTrue(all(p["elapsed_ns"] >= 0 and p["retained"] == CAPACITY for p in r["phases"]))
        self.assertFalse(tm.is_tracing())


if __name__ == "__main__":
    unittest.main()
```

Run `python -m unittest -v test_memory_lab`. The suite tests independent allocation, aggregate oracle and recent history, invalid/empty batches, record cap, tracer cleanup on failure, existing tracer protection, retention signal and untraced reporting. If it fails, inspect the assertion and reproduce with the smallest input; never delete a test to achieve a green status. The aggregate formula is 544 × 4096 + sum of `i % 251` for i=0..543 = 2,291,835. At the last measured checkpoint the history lengths must be 544, 32 and 0. The payload lower bound on retained growth is 512 × 4096 B; a clean bound should leave far less growth. These assertions test a particular bounded lab, not general native memory leaks or a guarantee on all runtimes.

### 6.4 Run the experiment

Execute these in the scratch directory, in a terminal with the same interpreter. Choose fresh artifact filenames if you want to preserve older results; shell redirection overwrites existing files.

```sh
python --version
python -m unittest -v test_memory_lab
python memory_lab.py retain > retain-trace.json
python memory_lab.py bounded > bounded-trace.json
python memory_lab.py release > release-trace.json
python memory_lab.py retain --kind plain > retain-plain.json
python memory_lab.py bounded --kind plain > bounded-plain.json
python memory_lab.py release --kind plain > release-plain.json
```

Repeat three times with independent filenames, reversing variant order on alternating repetitions. On Linux a shell `timeout 15s python ...` wrapper is optional if available; on other systems use your terminal's stop control or a subprocess timeout as covered in Module 14. Do not continue after a timeout without checking for partial JSON and terminating only your own process. If tracing is active at startup, remove the temporary setting for this disposable process and rerun. If you cannot collect RSS, record `null` as unavailable and complete the allocation analysis without claiming an OS memory reduction. Keep all raw data. Repeat depth experiments using `python memory_lab.py retain --depth 1` and `--depth 10`; compare stack detail and `tracer_bytes` but do not treat metadata alone as total overhead. A serious timing overhead study would repeat full comparable traced and untraced boundaries, without differing snapshot work, and retain variability.

### 6.5 Observed reference results

The table below is an executed local specimen on conventional CPython 3.13.5, Linux x86-64, with three fresh-process repetitions per mode for each of traced and plain measurements. Values are medians (bytes) at the last checkpoint, not expected exact results on your machine. All trace repetitions agreed for these fields; RSS is approximate. No profiler-time results are used to claim speedup.

| Mode | Filtered net bytes vs warm-up | Global traced current | Last phase traced peak | Filtered cleanup delta |
|---|---:|---:|---:|---:|
| Retain | 2,136,236 | 2,273,815 | 2,275,551 | −2,264,200 |
| Bounded | 5,780 | 142,685 | 148,638 | −133,128 |
| Release | 5,252 | 8,688 | 18,484 | −352 |

| Measured records after warm-up | Retain net bytes | Bounded net bytes | Release net bytes |
|---:|---:|---:|---:|
| 128 | 532,980 | 804 | 276 |
| 256 | 1,067,388 | 2,484 | 1,956 |
| 384 | 1,601,860 | 4,132 | 3,604 |
| 512 | 2,136,236 | 5,780 | 5,252 |

```text
Retain:  0 -> ~0.51 MiB -> ~1.02 MiB -> ~1.53 MiB -> ~2.04 MiB
Bounded: 0 -> ~0.8 KiB  -> ~2.4 KiB  -> ~4.0 KiB  -> ~5.6 KiB
Release: 0 -> ~0.3 KiB  -> ~1.9 KiB  -> ~3.5 KiB  -> ~5.1 KiB
```

The strongest retain-mode allocation row is the return expression in `payload()` (line 25 in the specimen): +2,126,336 bytes and +1024 blocks. This equals 4153 additional traced bytes per retained buffer on average, across two blocks per buffer in this run. It is larger than the 4096-byte payload because of allocation overhead. The bounded mode evicted old buffers; its largest positive groups were harness rows/dictionaries, not accumulating payloads. Do not erase those positive deltas to make the graph perfectly flat. Instead distinguish observed payload behavior from report retention. The retain-to-bounded reduction in last-phase peak was (2,275,551 − 148,638)/2,275,551 ≈ 93.47% in this scoped experiment; it does not mean total process memory fell by 93%. A negative cleanup delta and the history-length invariant support the ownership hypothesis.

| Mode | Plain run RSS change vs warm-up at final phase (B) | Plain run RSS change after clear vs warm-up (B) | Median sum of four process-call durations (ms) |
|---|---:|---:|---:|
| Retain | 2,158,592 | 2,162,688 | 1.377 |
| Bounded | 12,288 | 16,384 | 0.253 |
| Release | 4,096 | 4,096 | 0.187 |

The retain case's RSS remained elevated after clearing. The traced run shows removal of live allocations; the separate plain run shows OS residency need not fall in lockstep. This is consistent with allocator/page retention or other resident activity; it does not identify the exact allocator cause. These are separate runs, not two metrics captured simultaneously. The timer excludes explicit GC, warm-up and measurement work; observations are small and from a shared environment. No service latency or statistically established speedup follows. Trace storage at the last retain checkpoint was 82,256 B at depth 1 and 83,120 B at depths 5 and 10 (single depth 1/10 comparisons, not a general overhead result). Deeper stacks may increase instrumentation cost even when a particular shallow workload has identical trace storage.

### 6.6 Acceptance and next decision

Pass the functional tests and independently calculate the oracle. For this lab only, explain whether payload growth after warm-up tracks the number of retained records, show the bounded count at every checkpoint, identify the top positive payload delta, and show a significant negative payload delta after clearing. If fixed history and payload cap are legitimate requirements, choose the bounded mode. If diagnostics are unnecessary, release-only may be appropriate but is a changed feature contract. If evidence is noisy, increase repetitions rather than workload size without limits. Record failures and do not infer production memory safety from eight tests or a single input distribution.

## 7. Advanced engineering judgment and troubleshooting

| Symptom | Investigation | Appropriate response |
|---|---|---|
| No snapshot | Tracing inactive or failed | Confirm state; activate before allocation in owned process |
| All growth attributed to imports | Startup included | Warm imports consistently; compare post-warm-up snapshots |
| Growth in logging/report code | Measurement retains evidence | Bound report rows; run a no-work control; keep full authorized raw data separately |
| Large peak, flat snapshots | Temporary allocation before checkpoint | Capture per-phase peak; inspect workload boundary; do not claim a leak |
| Positive cache delta | Legitimate keys or unbounded retention? | Test size/bytes, eviction and hit behavior at fixed key distribution |
| Negative traced delta but RSS flat | Residency and allocator effects | Repeat untraced workload and inspect process/native metrics |
| RSS grows but tracer flat | Native allocation or coverage gap possible | Check native tools in File 05; inspect mappings and cgroup limits |
| Cannot reproduce | Different workload, time, runtime, dependencies | Record input size, warm-up, concurrency, versions and uncertainty |
| GC does not clear | Reachable object may still be owned | Trace references and contracts; don't repeatedly force GC |
| Snapshot itself causes resource pressure | Large trace cardinality/depth | Reduce workload/depth, use sampled checkpoints, stop at budget |

A real cache requires explicit key identity, freshness, max entries/bytes, expiry or eviction, and concurrency policy. A time-to-live alone does not enforce a memory limit under high insertion rates. A bounded deque works for recent ordered diagnostics, not arbitrary key lookups; a dictionary or LRU implementation may be better when a key must be found quickly. A bound on bytes may require accounting for object overhead, shared buffers and multiple workers. Thread-safe individual operations do not guarantee compound invariants. Reuse Module 19 synchronization and backpressure when adding concurrency; do not blindly share this lab's Worker across threads. Use scoped logging with redaction. In an authorized incident, collect a bounded, representative sample, prioritize service safety and avoid collecting every request or enabling tracing globally without a tested rollback. Never attach to unrelated processes or inspect customer data merely to find a memory hotspot.

### 7.1 Production applications

- Backend/API worker: compare identical post-request checkpoints, separate session caches from request-scoped data, and check per-process budget before scaling. A leak in every worker multiplies across replicas.
- Data engineering: distinguish rows retained in a list from generator state or group-by keys. A stream may still retain all distinct keys. Bounded buffers and output sinks matter; File 11 measures the throughput trade-off.
- ML inference: preprocessing tensors, response histories and exception frames may keep inputs alive. Tracemalloc may see Python wrappers but not all compiled tensor/device allocations. Compare process and framework/device metrics separately.
- RAG and agent workflows: cap conversation/document/tool-result retention by policy and byte/token budgets; a token budget is not directly a byte or memory budget. Do not delete state required for correctness, audit or user consent.
- DevOps/SRE: correlate per-worker memory trends with requests, restarts, queue depth and container limits. An OS kill is a symptom; aggregate resource use can exceed a container limit even when each worker's own trace looks stable.

Use the least invasive tool that answers the question. Memory tracing is useful during a controlled reproduction or a short approved diagnostic window; continuous unrestricted tracing may harm service latency and memory. No paid services or privileged access are required for this lesson.

## 8. Independent exercises (do not read a solution first)

For every exercise use the same standard-library environment and disposable workspace; keep payloads ≤4096 B, at most 544 records per run, fixed worker count one, and at most four measured phases unless a separately justified smaller/safer limit is used. Maintain `try/finally` ownership, no external network, no sensitive data, no unbounded loops. Run tests before measurement, record raw samples and clean up owned artifacts. Stop if resources or time exceed your stated budget. Submit code, commands, expected and observed outcomes, negative tests, an evidence table and a concise decision. No complete independent solutions are provided.

### E1 — Transient allocations versus retention (beginner)

Create two functions with the same checksum contract: one creates a temporary batch of fixed buffers and releases it; the other holds it in a container. Predict current, peak and snapshot difference at each boundary. Use `reset_peak()` before each operation and compare before/after snapshots. Test empty input and maximum batch. Acceptance: checksum equality, clear distinction between peak and final bytes, and correctly signed delta when references are released. Hint 1: capture at the same boundary. Hint 2: the snapshot taken after return cannot see freed temporaries.

### E2 — Bounded key cache (intermediate)

Replace history with a deterministic key cache that preserves a declared lookup contract for the latest 16 keys. Generate repeated keys and then unique keys, test capacity, replacement, hit/miss, empty and invalid input. Do not rely on a TTL alone; use fixed-size synthetic values. Compare after warm-up and repeated batches, then clear. Acceptance: keys obey declared eviction policy, storage count ≤16 at every boundary, measurements separately show retained payload and report overhead. Hint: define whether replacement changes recency before implementing. Consider a second reference to the same buffer as a negative control.

### E3 — Traceback and filtering challenge (intermediate)

Create two callers that allocate from the same helper. Each caller retains a different fixed number of buffers. Identify both paths with depth 5, compare with depth 1, then filter by the caller path and verify the filtered totals. Test a mismatched filename filter and a deliberate exclusion; never modify source lines while comparing snapshots. Acceptance: demonstrate why line grouping merges paths, why cumulative grouping is not additive, and why sequential inclusion filters implement intersection. Hint: allocation origin differs from the retention site.

### E4 — Independent ownership bug investigation (advanced)

Implement a small request-style pipeline whose error-record list accidentally keeps large synthetic buffers. Preserve the successful-result contract and define a safe error summary containing only needed fields. Inject one controlled invalid input per batch, test failure cleanup and error counts, then compare repeated snapshots before and after the fix. Ensure the error policy is unchanged; do not silently discard necessary diagnostics. Acceptance: identify the root-reference path, show valid and invalid outputs match contract, verify bounded diagnostics and measure cleanup. Hint: an exception's traceback can reference frame locals; prefer a bounded summary when full trace retention is not required.

### E5 — Memory evidence and regression decision (advanced)

Build a small reproducible report from the lab without using AI. Use three fresh runs per variant, at two bounded payload sizes (e.g. 1024 and 4096). Compare current, per-phase peak, signed site delta and separate RSS observations; add a no-work control to estimate harness overhead. Define a lab-specific tolerance derived from control data rather than an arbitrary universal number. Test your decision logic on synthetic flat, increasing, unavailable and inconclusive cases. Acceptance: all evidence retained, same workload per comparison, no absolute RSS threshold mislabeled as a Python leak test, and explain what would reverse your decision. Hint: the count invariant is deterministic, traced-byte thresholds are environmental, and unavailable evidence must remain unavailable.

## 9. Knowledge assessment (answer independently)

1. Explain the relationship between a Python object, a reference, allocator storage and a resident page.
2. Why might `del x` not release an object? Give an ownership diagram.
3. What is the difference between a logical leak and an intentional bounded cache?
4. Explain current, peak, snapshot live bytes, RSS and virtual size; why cannot they be substituted?
5. Why does a snapshot miss many temporary allocations? What can a peak reveal instead?
6. Interpret a group whose size is 24 KiB (+8 KiB) and count 6 (+2); calculate prior size, count and current average.
7. What changes when `reset_peak()` is called? How is that different from `clear_traces()`?
8. Why does `get_object_traceback()` not necessarily find an object's owner or every native buffer?
9. How do include/exclude filters interact? Why can cumulative totals double-count?
10. A process grows in RSS while Python-traced bytes stay flat. Propose three hypotheses and a discriminating experiment.
11. Explain why repeated GC cannot remove a reachable history and why clearing it may leave RSS elevated.
12. Derive the retention space complexity for N buffers and a K-entry bounded cache with maximum payload S.
13. How can a reporting harness create apparent growth even in release-only mode? Design a control.
14. Why is release-only not equivalent to bounded history when the contract requires recent diagnostic values?
15. How do you test memory improvement without inventing performance results or masking a functional regression?

## 10. Evidence, AI-assisted verification and completion gate

Create a local learning record (not a new required curriculum file). Record interpreter version/build/GIL status, OS, hardware/available limits, trace depth, startup activation, workload count/size/capacity, warm-up, GC policy, exact code revision, scope/filter, commands, raw observations and any error/timeout. Include units, process boundary, timing boundary, before/after state, all repeats, signed deltas, correctness checks and known limitations. Report missing metrics explicitly. A suggested evidence table is `run_id | mode | checkpoint | count | retained | current_B | peak_B | filtered_delta_B | tracer_metadata_B | RSS_B (separate run) | notes`. Never paste sensitive snapshot contents into an AI tool; redact paths only on a copy and preserve the private original where permitted.

AI-generated optimization must be treated as an unverified proposal. Independently inspect changed ownership paths and test semantics before measuring; check that tests did not disappear or get replaced by mocks, that the candidate did not reduce input size or omit required outputs, and that instrumentation boundaries are unchanged. Recompute the checksum and deltas independently. Run a holdout case (new key distribution or second alias) not suggested by AI. Explain every line of the bounded change without assistance, then modify the capacity and fix a deliberately inserted retention bug without AI. If you cannot explain the difference between allocation origin and ownership, return to §4–5.

Before advancing, verify all applicable checkpoints:

- [ ] Explain traced bytes, peak, RSS, virtual size, native memory and allocator retention without conflation.
- [ ] Predict the guided workload, run both scripts and tests, and capture actual output or document an environment blocker.
- [ ] Compare post-warm-up snapshots and identify positive payload and negative cleanup differences, including report overhead.
- [ ] Show bounded history and output correctness; explain why release-only changes the history contract.
- [ ] Compare separate RSS measurements (or explicitly mark unavailable); do not diagnose from RSS alone.
- [ ] Complete the independent exercises, record normal/edge/failure cases and answer the assessment without copying solutions.
- [ ] Independently defend the change, its resource limits and measurement scope; no production speedup or leak-free guarantee without evidence.

If any required observation is unavailable, keep that mastery item pending. Revisit File 10 for regression thresholds and repeatability. The next scheduled lesson is `05-memray-and-allocation-analysis.md`, which introduces native allocation analysis and allocation-report interpretation. It does not eliminate the need for ownership reasoning. Continue only when the relevant learning and curriculum verification requirements are satisfied.
