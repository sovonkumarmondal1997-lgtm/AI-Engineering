# Memray and Allocation Analysis

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C06-Concurrency, Parallelism and Performance Engineering/`  
**Module:** `21-Profiling-Memory-and-Runtime-Performance/`  
**Subcategory:** `SC02-Memory-Allocation-Garbage-Collection-and-Streaming/`  
**File:** `05-memray-and-allocation-analysis.md`  
**Study position:** category 27/37; module 06/16.  
**Teaching baseline:** conventional CPython 3.13; Memray 1.21.0 pinned for the optional installation lab; Linux preferred.  
**Suggested effort:** 3–5 hours including guided practice, plus independent investigations.

## 1. Purpose, prerequisites and learning outcomes

Imagine a Python document-processing worker whose memory rises sharply while decoding a batch. Its `tracemalloc` report shows only a modest increase, but the operating system shows hundreds of megabytes of extra resident memory. You suspect the decoder's compiled library. How would you establish whether it allocated a native buffer, whether that buffer was temporary, and which Python call triggered it? How would you prove that changing the batch representation helps without corrupting the output?

This is why we study **allocation profiling**. A timing profiler tells you where execution time is attributed. A memory profiler tells you something different: which allocation operations occurred, which call paths caused them, and which allocated blocks were outstanding at a selected point. Memray is a third-party profiler designed to observe allocation events in CPython programs and supported native code. This lesson expands the Python-only investigation workflow from File 04. It does not replace OS memory metrics, the correctness tests from earlier modules, or the CPU profiling and benchmarking methodology already established in SC01.

| Prerequisite | Self-check | Revisit if needed |
|---|---|---|
| OS virtual memory and physical pages | Why does reserving address space not necessarily consume equal RAM? | Computer Fundamentals: memory management and processes |
| Object references and resource ownership | Why might a list retain an object after a function returns? | Modules 02, 04, 13 |
| Iterators and context managers | What does `with` guarantee when its body raises? | Modules 06, 12 |
| Reproducible experiments | Why measure runtime without an allocation profiler enabled? | 21.01–03 and 21.10 |
| Python allocation tracing | What is a snapshot? Why is traced peak different from RSS? | 21.04 |
| Environments and testing | Can you create a virtual environment and run `unittest`? | Modules 08, 09 |

If you cannot explain snapshot scope or the difference between an owned object and a mapped page, revise File 04 before starting the lab. A profiler is not a substitute for reasoning about resource ownership.

By the end, independently demonstrate the following competencies:

- Select the correct metric for allocation churn, peak pressure, end-of-window retention, or operating-system memory pressure.
- Explain allocator layering and what Memray records in default, Python-allocator and native-stack modes.
- Install and verify a compatible build in an isolated environment, or document precisely why it is unavailable.
- Capture an authorized workload and interpret peak, summary, cumulative allocation, temporal and end-of-window views.
- Compare two semantically equivalent implementations with the same configuration and interpret both memory and uninstrumented execution time.
- Identify native-memory visibility gaps without mistaking a profiler's partial view for a full memory inventory.
- Propose a bounded corrective change, verify correctness and record reproducible evidence.

**Study method:** read the theory → predict the memory events → run a small workload → inspect reports → identify a hypothesis → change one variable → rerun correctness and measurements → explain your findings without AI. Full GC tuning belongs to File 06; streaming/batch throughput trade-offs belong to File 11; FFI ownership and extension building belong to Files 08–09. GPU/device profiling belongs to later AI infrastructure studies. Do not advance solely because you generated an HTML report.

## 2. Fundamentals: from objects to allocation events

### 2.1 The layers you are observing

An allocation is a request for storage. A deallocation makes a particular block available to its allocator again. A native allocator may reuse memory rather than returning it immediately to the OS. Python's interpreter also maintains allocation machinery optimized for common object sizes. These layers make a single measurement insufficient for diagnosing every kind of memory pressure.

```text
Python application: parse(document) / transform(batch)
    |                    |
    | Python objects     | native extension operation
    v                    v
Python allocator       compiled library allocator
    | reuse / refill     | malloc / mmap / other mechanism
    +--------------------+
               |
               v
        system allocator / virtual mappings
               |
               v
      OS page accounting, physical residence, swap

tracemalloc: Python-tracked blocks (plus participating native domains)
Memray: supported allocation events and call paths, depending on mode
RSS: resident pages of the process, not a call-path attribution
```

The diagram is a conceptual model, not a guaranteed route taken by every byte. For example, a compiled library may manage an arena of its own, a device driver may manage memory outside the process heap, and a mapped file can share pages with other processes. Avoid adding profiler totals together as if they were disjoint sets. A Python object wrapper and the backing memory it owns can be observed differently by two profilers.

**Allocation stack versus ownership path.** Suppose `handle_request()` calls `decode()`, which allocates a 2 MiB buffer. The allocation stack describes where that allocation came from. If `handle_request()` later stores the buffer in a long-lived dictionary, the owner is that dictionary. The same decoder could also be used by a caller that drops its result immediately. Allocation attribution does not identify the current retaining reference. Trace ownership separately: inspect the data flow, scope, cache entries, task results and cleanup contract. Use File 04's snapshot comparisons as supporting evidence when Python objects are involved.

### 2.2 A precise vocabulary for memory measurements

| Metric | Meaning | Question it answers | What it does not establish |
|---|---|---|---|
| Allocation count | Number of recorded allocation operations | Is a site producing many allocations? | Number of live objects or Python function calls |
| Cumulative allocated bytes | Total allocated sizes over the chosen event interval, according to tool accounting | How much allocation activity occurred? | Simultaneously required memory |
| Outstanding tracked bytes | Recorded allocations that have not been freed at the observation point | How much recorded storage is still outstanding? | Which object owns it, whether it is an unintended leak |
| Peak outstanding tracked bytes | Maximum outstanding total in the selected interval | How large was the observed simultaneous allocation demand? | Process RSS or peak GPU memory |
| End-of-window outstanding bytes | Allocations during the capture still outstanding when tracking stops | What survived this recording window? | Permanent leaks, or allocations made before tracking started |
| Python traced current/peak | Current or maximum blocks in `tracemalloc`'s tracing scope | What did Python tracing see? | Every system or device allocation |
| RSS | Resident mapped pages attributed to this process | Is this process contributing to physical memory pressure? | Exact heap size, ownership or unique memory |
| Virtual memory | Process virtual address mappings | How much address space is mapped? | How many bytes are resident |

An allocation-size unit in a report may be decimal or binary. Store raw integer bytes in your evidence. One KiB is 1,024 bytes, one MiB is 1,048,576 bytes. One MB is 1,000,000 bytes. Record exact units instead of comparing displayed labels without conversion.

### 2.3 Worked example: reconstruct a lifetime timeline

The following is a **hand-calculated teaching example**, not a Memray capture. Assume the tracker sees every event in this example, with no unobserved allocator overhead. There are no reallocations and no previously outstanding blocks.

| Event | Operation | Cumulative allocated MiB | Outstanding MiB |
|---:|---|---:|---:|
| 0 | Start | 0 | 0 |
| 1 | Allocate A: 4 MiB | 4 | 4 |
| 2 | Allocate B: 3 MiB | 7 | 7 |
| 3 | Free A | 7 | 3 |
| 4 | Allocate C: 5 MiB | 12 | 8 |
| 5 | Free C | 12 | 3 |
| 6 | Stop tracking (B still live) | 12 | 3 |

Peak is 8 MiB at event 4; cumulative allocation is 12 MiB; end-of-window outstanding is 3 MiB. The largest simultaneous demand is B plus C, not A plus B plus C. Allocation A will be absent from a default peak-attribution view even though it consumed memory earlier. It will contribute to a cumulative allocation report. An end-of-window view will instead attribute B.

```text
outstanding MiB
8 |                C+B
7 |       A+B       *
6 |        *        |
5 |        |        |
4 |    *   |        |
3 |    |   |   *    |    *----* B remains
0 |*---+---+---+----+----+----+
   0   1   2   3    4    5    6   event (ordered, not equal durations)
```

For a simplified event stream, `live(t) = sum(size of blocks allocated and not yet freed at t)` and `peak = max(live(t))`. Cumulative allocation is the sum of allocated sizes. Actual profilers must also handle reallocation, mapping/unmapping, partial ranges and allocator-specific accounting; do not reconstruct real profiles by naively summing every signed row or treating each event as an object.

A program that repeatedly creates and frees a 1 MiB block 100 times can accumulate 100 MiB of requested allocation traffic while having only 1 MiB of simultaneous payload demand. A program that retains all 100 blocks requires approximately 100 MiB of simultaneous payload, excluding overhead. These are different optimization problems: reduce churn in the first, reduce retention or overlapping lifetimes in the second. Neither number is automatically the RSS.

### 2.4 Three memory-growth signatures

- **Transient peak:** memory grows during one expensive stage and falls afterward. Investigate overlapping copies, temporary arrays, batch sizes and conversion buffers. Focus on peak-attribution views and time windows.
- **Retained growth:** outstanding allocations rise after equal units of work, even when all required work and cleanup finish. Investigate ownership and lifetime contracts. A bounded cache can rise during warm-up and then plateau; this may be intentional.
- **Allocation churn:** many allocate/free operations occur despite low checkpoint memory. Investigate allocation count and cumulative size, not just final snapshots. Churn may cause CPU overhead, but demonstrate that separately with an uninstrumented benchmark.

A fourth pattern is elevated RSS with stable profiler observations. Possibilities include untracked allocation paths, allocator retention, shared mappings, lazy page residency and profiler scope. Treat it as an observation that narrows hypotheses, not a diagnosis. Avoid declaring any of these patterns a leak based on a single image or number.

## 3. What Memray is and how it works

Memray observes supported allocation and release operations and records call-path context. A capture represents events occurring during a tracking window. Reports reorganize those events into questions about locations, counts, live bytes and lifetimes. It is an **allocation-event profiler**, not the stack-sampling CPU profiler from File 02. It does not time individual Python functions as `cProfile` does. It does not automatically track every Python object creation in default mode.

```text
start tracker -> workload executes -> allocation/free activity
                       |                 |
                       |       recorded call context + sizes
                       v                 v
                 native/Python paths -> capture file (.bin)
                                             |
                                  report generation (separate)
                                   /       |          \
                               stats    summary    flame graph
```

Think of a call stack at allocation time as an ordered chain from an entry point through callers to the allocation site. Memray can group repeated allocations originating through the same chain; report modes choose which of those allocations contribute to the weight. Capturing native stacks is distinct from tracking native allocations: supported system allocator events can be visible without a native-stack trace, but you may only see Python-level attribution. With native-stack mode, the stack can include compiled frames, which helps distinguish conversion, decompression and extension-level allocation sites. It cannot guarantee perfectly resolved names: symbols may be stripped, unwinding may be incomplete, platform support may vary, and optimizations can affect visible frames.

### 3.1 Choose collection mode intentionally

| Mode or setting | Use when | Costs and constraints |
|---|---|---|
| `run` with default options | First pass at supported system-level allocation sites | May see backing pool growth rather than individual small objects |
| `run --trace-python-allocators` | Need individual allocation operations visible through Python allocators | More events, additional overhead, larger capture |
| `run --native` | Need compiled caller context for captured allocations | More stack information; symbols and platform matter |
| Both flags | Need both views in a short targeted run | Highest diagnostic cost among these four configurations; measure overhead, do not assume a fixed multiplier |
| `Tracker` context | Need a controlled window after imports or warm-up | One tracker active per process; includes other threads during that window |
| `run --aggregate` | Need compact peak/end-of-window summaries on a long controlled workload | No event history for stats, temporaries or temporal reports; unclean exit may lose aggregate evidence |

Do not add default and Python-allocator-mode totals. They represent different observation layers and may include overlapping activity. Do not assume that tracing Python allocator requests counts exactly one allocation per object. One object can need several blocks; allocators can reuse storage. Native stacks can be necessary for seeing useful compiled-library attribution, but no flag guarantees capturing all GPU, driver, shared-memory or custom allocator operations.

### 3.2 Allocation records and stack symbols

A simplified record might include allocation operation kind, allocation address/identity, size and calling context. Actual capture formats are tool-specific and version-dependent. A system allocator may allocate a larger backing chunk that is subdivided by an extension's pool. The profiler may observe the backing chunk, not every logical suballocation. A native unwinder collects program-counter information and maps it to available symbols and source information. A library built with debug information can make the result easier to interpret; an unknown function does not mean zero bytes were allocated.

When native stacks are used, generate the report in the same compatible environment as the capture with the original libraries available. Record package builds, paths and compiler/debug-symbol availability. Never install arbitrary downloaded libraries merely to obtain more symbols, and do not replace system libraries or enable extra privileges for this lab.

### 3.3 What about garbage collection and object lifetimes?

An allocation can outlive the function that produced it. CPython can release blocks when objects are destroyed, but an allocator can retain underlying pools. If Python-level tracking is off, end-of-window native-backed blocks may reflect pools rather than live application objects. A still-live block can also be a legitimate result, cache entry or interpreter structure. Object reachability, allocation lifetime and page residence are three separate concepts. The optional exercise deliberately leaves a history alive at tracker exit, then clears it afterward to illustrate why the observation boundary matters. Do not invoke GC in only one candidate run or tune global collection settings to produce a better-looking graph.

### 3.4 Comparing profilers without overclaiming coverage

| Tool | Good question | Evidence | Boundary |
|---|---|---|---|
| `tracemalloc` | Which Python-tracked lines grew between checkpoints? | Current blocks, snapshots, peak | No comprehensive native or OS accounting; may include participating native domains |
| Memray | Which captured allocation paths contribute to peak, churn or outstanding allocations? | Event-based capture, stack reports | Depends on allocator, mode, native symbols and capture window |
| RSS (`/proc/self/status` on Linux) | Did resident pages increase? | Approximate current process RSS | No stack attribution; shared pages and allocator retention matter |
| `cProfile` / py-spy | Where is execution time attributed? | Timing or sampled stacks | Does not measure allocation sizes |
| Device-specific tools | Is GPU/device allocation or pool pressure changing? | Device-specific telemetry | Separate from Python heap and host RSS |

Start from the symptom, not the most sophisticated tool. For example, stable `tracemalloc` and growing RSS justify investigating native allocations and mappings, but cannot by themselves prove a native leak. If Memray shows growth from a native allocator, correlate that with equivalent work, cleanup and ownership before recommending a fix.

## 4. Environment, installation and capture safety

### 4.1 Version-aware setup

Use conventional CPython 3.13 in a disposable Linux environment, which matches the roadmap. Memray 1.21.0 is a pinned teaching target; its published metadata declares Python >=3.9 and release classifiers/wheels should be checked for your specific interpreter and ABI. The supported-environments page can change with releases. Linux and macOS (11 or later in the documented support policy) are supported; native Windows is not. WSL2 is a Linux alternative for a Windows learner. Do not install the Windows Python distribution of Memray or assume that the same wheel works across x86-64 and arm64, glibc and musl, or conventional and free-threaded builds. Free-threaded support must be checked against the exact wheel and validated locally. Native stack quality can differ on macOS. CPython is the supported interpreter family, not all Python implementations.

For this lab, aim for an ordinary user account, at least 1 GiB free memory and 200 MiB free private disk space before capturing. These are conservative lab preparation guidelines, not guaranteed tool resource ceilings. The application payload is capped at 8 MiB for the eager test; the profiler itself, Python runtime and reports add overhead. No paid APIs, credentials, GPU, compiler or external service are required for the basic lab.

Use a new private working directory on Linux/WSL or macOS (all shell examples use POSIX-style commands):

```bash
umask 077
mkdir memray-learning-lab
cd memray-learning-lab
python3.13 -m venv .venv
source .venv/bin/activate
python -VV
python -c 'import sys, platform, sysconfig; print(sys.executable, platform.platform(), sysconfig.get_config_var("Py_GIL_DISABLED"), getattr(sys, "_is_gil_enabled", lambda: None)())'
python -m pip install --only-binary=:all: memray==1.21.0
python -m pip show memray
python -m pip check
python -m memray --help
python -m memray run --help
python -m memray flamegraph --help
python -m memray summary --help
python -m memray stats --help
python -m pip freeze > requirements-observed.txt
mkdir captures
```

Use the official package index/project or your organization's approved mirror and inspect the package identity at https://pypi.org/project/memray/. A pin selects a version, not a complete lockfile or an independent security audit. Record transitive versions, wheel provenance/hash where required, and platform details. The `--only-binary=:all:` guard deliberately avoids compiling unreviewed source builds; if a wheel or a dependency is unavailable, stop, investigate compatibility or use an approved environment. Do not bypass TLS or install with elevated privileges. Run all commands in a directory you own. If `python3.13` is not found, use the correct existing interpreter rather than renaming another binary.

If installation is unavailable, the standard-library part of Section 6 remains runnable; skip the Memray commands and mark its capture and report generation **not executed**. Hand calculations and a `tracemalloc` fallback do not prove Memray works. Try again in a supported environment before declaring tool mastery. For supported releases/options see the operational documentation at https://bloomberg.github.io/memray/ and confirm the installed `--help` before running.

### 4.2 Files, privacy and resource controls

A `.bin` capture contains profiler data, not a generic memory dump or a Python script. It may contain paths, call names, line numbers, runtime metadata and other sensitive diagnostic information. Generated HTML can include source lines from local files. Use synthetic input only, protect output permissions and keep captures away from public repositories and shared dashboards. Never report a capture from an untrusted third party: report generation may access local source paths embedded in it. `--confidential-files=all` suppresses source text in supported flame-graph versions, but does not remove paths, names or line numbers. Review resulting files before sharing; do not upload them to an external visualizer. Open your own HTML locally, ideally offline.

Use distinct output filenames for each run. Avoid `--force` unless you explicitly intend to overwrite your own disposable artifact. Maintain an experiment ID, exact command, input specification, result checksum, environment, peak/retained interpretation, and capture size. Record failed attempts too. In an authorized lab use finite workload limits, stop if free space falls below 50 MiB or memory pressure becomes significant, and bound each command (e.g. Linux `timeout 30s ...`; on macOS use a supervising process with a subprocess timeout or manually stop your own workload). For initial captures use `n=16` and increase only after inspecting size and overhead. A timeout or truncated capture is not a completed run. Do not deliberately trigger OOM. Clean up only artifacts you created, after preserving required evidence. An interrupt does not guarantee a valid report.

## 5. Reports: understanding the question before the picture

### 5.1 Default recording and report generation

Once you have saved `bench_target.py` from Section 6, use a fresh process for every configuration. Options for `run` come before the target script; target arguments follow it. Example commands (documented workflow; actual execution required on your machine):

```bash
python -m memray run -o captures/eager.bin bench_target.py eager --n 16 --size 65536
python -m memray run -o captures/incremental.bin bench_target.py incremental --n 16 --size 65536
python -m memray summary -r 15 captures/eager.bin
python -m memray stats captures/eager.bin
python -m memray stats --json -o captures/eager-stats.json captures/eager.bin
python -m memray flamegraph --confidential-files=all -o captures/eager-peak.html captures/eager.bin
python -m memray flamegraph --confidential-files=all -o captures/incremental-peak.html captures/incremental.bin
```

Check exit status and verify that both workload checksums equal `7,864,320` (16 × 15 / 2 × 65,536). If not, stop comparison. The terminal summary is useful when a browser is unavailable. The stats report gives allocation frequency and allocation-size distributions; use it to investigate churn. Its cumulative size differs from a default summary's peak-based attribution. A stats JSON schema is version-specific, so inspect its actual keys and units before automating comparisons. A successful report does not certify a leak or imply that any native stack information was captured. If needed, create a table report with `python -m memray table --help` and follow its documented options.

### 5.2 Reading a memory flame graph

A normal allocation flame graph shows call-stack hierarchy. The parent box covers the contributions of its descendants; do not add parent and child values again. The width is proportional to the report's selected memory weight, not elapsed CPU time, not chronological order and not necessarily exclusive allocation by that frame. Default Memray peak graphs attribute the outstanding tracked allocations at the highest observed tracked-memory point. A wide function may be a caller of the actual allocator, just like cumulative time in a CPU profiler can be dominated by callees.

Here is an original **schematic**, not a real screenshot, for the peak event in Section 2.3. Assume B was allocated through `decode()` and C through `transform()`, and both calls originate in `main()`.

```text
+------------------+------------------------------+
| allocate B 3 MiB | allocate C 5 MiB              | leaves: direct sites
+------------------+------------------------------+
| decode 3 MiB     | transform 5 MiB               | callers
+------------------+------------------------------+
|                     main 8 MiB                  | root contribution
+-------------------------------------------------+
```

B contributes 3/8 = 37.5% of the depicted peak; C contributes 5/8 = 62.5%. A's 4 MiB allocation was freed earlier and is absent. The root already includes both contributions, so summing 8+3+5+3+5 would double-count. The horizontal arrangement does not establish whether B or C happened first. Actual HTML provides interaction and may hide internal frames or group across threads. Use text summary and stack inspection if you cannot distinguish graph colors. The same function can appear in multiple paths; use `--inverted` to group by allocation-side frame rather than normal caller direction, and `--split-threads` to examine thread attribution if supported. Neither view proves which owner retains the object or guarantees that the thread doing the allocation is the thread that frees it.

### 5.3 Selecting peak, surviving, temporary and temporal views

| Question | Report choice | Interpretation |
|---|---|---|
| What drives maximum simultaneous recorded memory? | default `flamegraph`, `summary` | Peak outstanding allocation attribution |
| What still exists when capture ends? | `flamegraph --leaks` | Tracked allocations not released by window end, not a verdict of an actual bug |
| Where is allocation churn concentrated? | `stats`; `summary --temporary-allocations` | Total event activity, or the temporary-event criterion |
| Which phase created the peak? | `flamegraph --temporal` | Inspect a selected time interval and its tracked high-water attribution |
| Which allocations survived a selected time window? | `flamegraph --temporal --leaks` | Allocated in selected interval and outstanding at its end |

```bash
python -m memray flamegraph --leaks --confidential-files=all -o captures/eager-survivors.html captures/eager.bin
python -m memray flamegraph --temporal --confidential-files=all -o captures/eager-temporal.html captures/eager.bin
python -m memray summary --temporary-allocations captures/eager.bin
```

A default summary uses a peak-based view: total/inclusive memory is attributed to a frame and its descendants, own/direct memory to its allocation site; allocation count in that view refers to contributing outstanding allocations rather than all historical allocation calls. Temporary-allocation analysis uses an event-distance rule (how many other allocations occurred before release), not a duration in milliseconds. The convenience flag selects a threshold of one other allocation. Temporal views use recorded time slices, not guaranteed instantaneous real-time process measurements. The time-series graph can include OS memory observations and tracked heap estimates; read the legend and do not equate them. Temporal leak mode is a window-survival view and does not prove the surviving memory is unreachable.

Full event captures support these different analyses. If you use `--aggregate`, keep it separate and do not request `stats`, temporal or temporary-allocation reports that require event history. Compare peak reports only with equivalent configurations and observation boundaries. In case of OOM or an interrupted process, full captures may be recoverable, but never assume completeness; aggregated captures depend on successful finalization and can lack usable data after a crash. In this lesson no intentional OOM experiment is allowed.

### 5.4 Native stacks and other execution modes

```bash
python -m memray run --native -o captures/mapping-native.bin bench_target.py mapping
python -m memray flamegraph --confidential-files=all -o captures/mapping-native.html captures/mapping-native.bin
python -m memray run --trace-python-allocators -o captures/eager-python.bin bench_target.py eager --n 16 --size 65536
python -m memray run --native --trace-python-allocators -o captures/eager-both.bin bench_target.py eager --n 16 --size 65536
python -m memray summary captures/eager-python.bin
python -m memray summary captures/eager-both.bin
```

The mapping example uses the standard library to exercise a native-backed anonymous mapping. A native report may show allocation/mapping-related paths if supported. Do not predetermine what the report will show. Inspect what the installed profiler records and document symbol visibility. Never label a missing frame as evidence that the allocation did not happen.

`memray run --live` provides an interactive terminal view; it is appropriate only for an authorized bounded program, not an uncontrolled production process. `--live-remote` involves a listener and another client, so avoid it for this local lesson. Attach/detach features can capture a running supported Python process, but permission, injection, debugger and version constraints make launch mode safer here. Do not attach to unrelated processes, change ptrace/security settings, or run as root. `--follow-fork` can track forked children with separate capture files; it does not make arbitrary exec/spawn children visible, and it is incompatible with live modes. Do not treat the sum of per-child independent peaks as a simultaneous system peak. Study these modes conceptually; use the sequential single-process lab below for verification.

## 6. Guided practical lab: profile a bounded workload

**Difficulty:** intermediate. **Goal:** verify a memory reduction and distinguish native-backed memory visibility. **Tools:** standard library (`argparse`, `mmap`, `tracemalloc`, `unittest`, `time`, `json`); optional pinned Memray. **Input:** integers n in [0,128] and size in [1,65,536]; record i is a mutable buffer of `size` identical bytes, value i mod 256. **Output:** checksum of every byte, no retained records required. **Non-functional objective:** reduce the peak application allocation demand without changing output. This is a synthetic proxy for a preprocessing step, not a production parser or application-wide benchmark. No network, concurrency or user data. A separate native mapping demonstration has fixed 2 MiB capacity. Run each command with a 10–30 s outer deadline; no unbounded work. If the deadline expires, stop and record failure.

### 6.1 Predict the two algorithms

```text
eager:        generate -> [record0, record1, ... record63] -> reduce -> release
incremental:  generate -> reduce -> release -> next record -> reduce -> ...
```

For n records of size S, both implementations read all n×S payload bytes, so time complexity is O(nS) (plus per-record allocation and interpreter overhead). The eager variant retains all payloads concurrently and has O(nS) payload storage plus list references; incremental retains a constant number of records and accumulator and has O(S) auxiliary payload storage. This is a model of the code, not a claim about the entire process or all allocator overhead. If output needed every record simultaneously, the incremental version would violate the contract; define the contract first.

For n=64, size=65,536, the reference checksum is `65,536 × (0+1+...+63) = 132,120,576`. Requested payload size totals 4 MiB in both algorithms; theoretical simultaneous payload is 4 MiB eager versus one record (64 KiB) incremental, ignoring interpreter effects. Total allocation activity may be similar even as peak differs. Record sizes are capped so intentional high-memory behavior is safe on a normal teaching machine. For n=0 the answer must be 0; negative and oversized inputs must fail before allocating. Avoid using `assert` for validation at the CLI boundary.

### 6.2 Save the complete executable as `bench_target.py`


```python
"""Finite synthetic allocation lab; standard library only."""
import argparse
import json
import mmap
import os
import sys
import time
import tracemalloc
from pathlib import Path

MAX_RECORDS = 128
MAX_SIZE = 65536


def validate(n, size):
    if type(n) is not int or type(size) is not int:
        raise ValueError('integer counts and sizes required')
    if not 0 <= n <= MAX_RECORDS or not 1 <= size <= MAX_SIZE:
        raise ValueError('outside lab bounds')


def make_record(index, size):
    # Identical deterministic payload for both algorithms.
    return bytearray([index % 256]) * size


def eager(n, size):
    validate(n, size)
    records = [make_record(i, size) for i in range(n)]
    return sum(sum(record) for record in records)


def incremental(n, size):
    validate(n, size)
    return sum(sum(make_record(i, size)) for i in range(n))


def rss_kib():
    """Approximate current Linux RSS; None elsewhere."""
    if not sys.platform.startswith('linux'):
        return None
    try:
        with Path('/proc/self/status').open(encoding='ascii') as stream:
            for line in stream:
                if line.startswith('VmRSS:'):
                    return int(line.split()[1])
    except OSError:
        return None
    return None


def run(mode, n, size, trace=False):
    validate(n, size)
    functions = {'eager': eager, 'incremental': incremental}
    work = functions[mode]
    if tracemalloc.is_tracing():
        raise RuntimeError('run in a fresh process without an active tracer')
    if trace:
        tracemalloc.start(5)
    try:
        start = time.perf_counter() if not trace else None
        result = work(n, size)
        elapsed = time.perf_counter() - start if start is not None else None
        current, peak = tracemalloc.get_traced_memory() if trace else (None, None)
    finally:
        if trace:
            tracemalloc.stop()
    return {'mode': mode, 'n': n, 'size': size, 'checksum': result,
            'wall_s': elapsed, 'current_bytes': current, 'peak_bytes': peak}


def mapping_probe(kind, trace=False):
    """Compare equally sized Python buffer and anonymous native mapping."""
    size = 2 * 1024 * 1024
    page = mmap.PAGESIZE
    if kind not in ('python', 'mapping'):
        raise ValueError('unknown buffer kind')
    if tracemalloc.is_tracing():
        raise RuntimeError('probe requires an inactive tracer')
    before_rss = rss_kib() if not trace else None
    if trace:
        tracemalloc.start(5)
    try:
        def touch(buf):
            for offset in range(0, size, page):
                buf[offset] = 1
            return sum(buf[offset] for offset in range(0, size, page))

        def checkpoint():
            if trace:
                return tracemalloc.get_traced_memory()[0]
            return rss_kib()

        if kind == 'python':
            data = bytearray(size)
            checksum = touch(data)
            during = checkpoint()
            del data
        else:
            with mmap.mmap(-1, size) as data:
                checksum = touch(data)
                during = checkpoint()
            # The mapping is closed even if touch() raises.
        after = checkpoint()
        return {'kind': kind, 'size': size, 'page': page, 'checksum': checksum,
                'tracing': trace, 'before_rss_kib': before_rss,
                'during': during, 'after': after,
                'unit': 'traced bytes' if trace else 'RSS KiB'}
    finally:
        if trace:
            tracemalloc.stop()


def main():
    parser = argparse.ArgumentParser()
    parser.add_argument('mode', choices=('eager', 'incremental', 'python', 'mapping'))
    parser.add_argument('--n', type=int, default=64)
    parser.add_argument('--size', type=int, default=65536)
    parser.add_argument('--trace', action='store_true')
    args = parser.parse_args()
    if args.mode in ('python', 'mapping'):
        result = mapping_probe(args.mode, args.trace)
    else:
        result = run(args.mode, args.n, args.size, args.trace)
    print(json.dumps(result, sort_keys=True))


if __name__ == '__main__':
    main()
```

### 6.3 Trace the program before executing it

1. `argparse` accepts a fixed mode and integer sizes. `validate()` checks types and bounds before creating a buffer. The Python interface rejects bools even though bool subclasses int. The mapping modes ignore n and size and always use a fixed mapping; do not pass workload-size arguments to those modes.
2. `make_record()` creates a fresh mutable buffer. `eager()` materializes a list of independent records, then computes their sums; all list elements remain reachable while reduction runs. `incremental()` consumes one generated record at a time. The return value is an integer in both cases. No list escapes the function.
3. `run()` starts a tracer only if the caller requests it and no tracer is already active. It stops that tracer in `finally`. The timer runs only in plain mode. The traced current and peak are read while tracing is active, after the function returns, so the high-water value can reflect temporary allocations no longer live. Imports and validation outside the tracing interval are not included. CLI Memray capture uses a different window (script execution); do not compare its absolute peak to these numbers as if the scope were identical.
4. `mapping_probe()` writes to one location in each page of a 2 MiB buffer. It computes the same page-sentinel checksum for Python-managed bytearray storage and a native-backed anonymous mapping. Touching pages makes the experiment about resident memory as well as virtual reservation. `mmap` is a standard-library interface to OS-backed memory; it does not require arbitrary pointers or a separate compiler. `with` closes the mapping even if the body fails; no live memoryview escapes. Closing releases the mapping, not necessarily every page of process memory.
5. RSS is read from the Linux process status file only in a separate untraced run. It is approximate, is not the peak, and may be unavailable. The `during` and `after` fields have units given explicitly by `unit`; do not combine traced bytes and RSS KiB. The mapping probe reports current traced bytes rather than peak, because the question is visibility while the buffer is live. The probe does not isolate native allocations of every other runtime component.

### 6.4 Correctness before measuring

Save this second file as `test_bench_target.py` in the same working directory. Read the tests before running them; predict the checksums, the error cases, and the tracer state after an injected exception. The broad peak-ratio assertion is a teaching sentinel for this particular bounded workload, not a portable performance service-level objective.


```python
import mmap
import unittest
import tracemalloc
from unittest.mock import patch
from bench_target import eager, incremental, run, mapping_probe, validate


class LabTests(unittest.TestCase):
    def test_oracle(self):
        for n, size in [(0, 1), (1, 1), (4, 8), (128, 16), (3, 65536)]:
            expected = size * n * (n - 1) // 2
            self.assertEqual(eager(n, size), expected)
            self.assertEqual(incremental(n, size), expected)

    def test_bounds(self):
        for n, size in [(-1, 1), (129, 1), (1, 0), (1, 65537), (True, 2), (1, 2.5)]:
            with self.subTest(n=n, size=size), self.assertRaises(ValueError):
                validate(n, size)

    def test_plain(self):
        result = run('eager', 4, 8)
        self.assertEqual(result['checksum'], 48)
        self.assertGreaterEqual(result['wall_s'], 0)
        self.assertIsNone(result['peak_bytes'])

    def test_peak_signal(self):
        a = run('eager', 32, 65536, True)
        b = run('incremental', 32, 65536, True)
        self.assertEqual(a['checksum'], b['checksum'])
        self.assertGreater(a['peak_bytes'], 8 * b['peak_bytes'])
        self.assertIsNone(a['wall_s'])
        self.assertFalse(tracemalloc.is_tracing())

    def test_trace_cleanup(self):
        with patch('bench_target.eager', side_effect=RuntimeError('injected')):
            with self.assertRaisesRegex(RuntimeError, 'injected'):
                run('eager', 1, 1, True)
        self.assertFalse(tracemalloc.is_tracing())

    def test_existing_trace_preserved(self):
        tracemalloc.start()
        try:
            with self.assertRaises(RuntimeError):
                run('eager', 1, 1, True)
            self.assertTrue(tracemalloc.is_tracing())
        finally:
            tracemalloc.stop()

    def test_mapping_checksum(self):
        expected = (2 * 1024 * 1024 + mmap.PAGESIZE - 1) // mmap.PAGESIZE
        for kind in ('python', 'mapping'):
            result = mapping_probe(kind, True)
            self.assertEqual(result['checksum'], expected)
            self.assertFalse(tracemalloc.is_tracing())

    def test_mapping_scope(self):
        resource = mmap.mmap(-1, mmap.PAGESIZE)
        with self.assertRaisesRegex(ValueError, 'injected'):
            with resource:
                raise ValueError('injected')
        self.assertTrue(resource.closed)


if __name__ == '__main__':
    unittest.main()
```

```bash
python -m unittest -v test_bench_target
python bench_target.py eager --n 4 --size 8
python bench_target.py incremental --n 4 --size 8
python bench_target.py eager --n 64 --size 65536 --trace
python bench_target.py incremental --n 64 --size 65536 --trace
python bench_target.py python --trace
python bench_target.py mapping --trace
python bench_target.py python
python bench_target.py mapping
```

Expected invariant for the first two workload commands: checksum 48. The timing and allocation counts will vary. For the two native-mapping commands, the checksum is the number of touched pages, `ceil(2097152 / mmap.PAGESIZE)`; on a 4096-byte-page machine it is 512. Use an outer timeout for the test suite as well as the workload. Check that an invalid count (`--n 129`) fails and a subsequent normal run still works. Tests cover normal, empty, maximum-count and maximum-size inputs, bounds and wrong types, output equality, a strong peak signal, exception cleanup, tracer ownership, mapping checksum and mapping closure on failure. A passing test does not prove all allocation paths are visible to Memray; it verifies the reference workload.

### 6.5 Run reproducible measurements

Execute each implementation in its own fresh process three or more times. Alternate eager → incremental and incremental → eager ordering for plain and traced tests, so an ordering effect is less likely to masquerade as an optimization. Repeat the mapping probe three times per buffer kind per observation mode. Do not change GC policy, allocator configuration, dependency versions or input between variants. Do not compare first-run startup with a warmed function. This example times only the workload function, not imports, script startup, CLI parsing or report generation; full CLI Memray capture includes a broader scope. The timing method is a bounded demonstration of File 10's approach, not a full regression gate.

Here are **actual standard-library measurements** from conventional CPython 3.13.5, Linux x86-64, glibc 2.41, n=64, size=65,536, three fresh-process repeats per configuration. No Memray capture was executed for these values. Each run had a 10-second outer deadline. All checksums matched.

| Variant | Median peak traced bytes | Median peak traced KiB | Median uninstrumented function time |
|---|---:|---:|---:|
| Eager | 4,198,928 | 4,100.52 | 11.669 ms |
| Incremental | 66,131 | 64.58 | 10.096 ms |

Peak reduction = `(4,198,928 - 66,131) / 4,198,928 × 100` ≈ 98.43%. The absolute difference is 4,132,797 bytes. This is a **peak Python-traced allocation** reduction, not a measured Memray heap or RSS reduction. Both implementations allocate payloads totaling 4 MiB; the difference is primarily overlap/retention of buffers during the work. The local medians suggest a timing difference, but three shared-environment runs with no A/A noise calibration are insufficient for a defensible speedup or regression decision. Repeat under representative conditions before claiming improved throughput. Do not derive service latency or fleet capacity from this synthetic loop.

| Buffer kind | Payload | Current traced bytes during | Current traced bytes after | Median RSS increase during (separate run) |
|---|---:|---:|---:|---:|
| `bytearray` | 2 MiB | 2,097,557 | 380 | 2,052 KiB |
| anonymous `mmap` | 2 MiB | 516 | 476 | 2,048 KiB |

These were actual observations in the same environment, not universal expectations. RSS increase is each subprocess's during-minus-before, summarized across the three repeats. Both variants touched every page, both produced checksum 512, and the mapping's backing storage was not represented by a corresponding `tracemalloc` increase. Small traced values include Python wrapper and instrumentation-side allocations, not the entire mapping. The two underlying memory mechanisms are deliberately different; this is a visibility demonstration, not a recommendation to replace bytearray with mmap or an allocation efficiency comparison between them. RSS returned to its measured starting value in these particular untraced runs; it need not do so on other workloads. OS accounting is approximate. If your mapping produces a different pattern, inspect actual page size, read method, platform and tracing mode rather than trying to force these numbers.

### 6.6 Verify with actual Memray capture where available

Run the commands in Section 5 first at n=16. Check exit codes and result checksums. Increase to n=64 only after confirming capture size and memory budget, using distinct names. For each comparison record both peak graphs using the same report mode and the same capture flags, then compare the reported peak bytes (not the widths of separately normalized graphs). Locate the `make_record` allocation paths. Inspect both stats outputs and answer: did total payload allocation activity fall, or did the live overlap fall? You may see other differences from list growth, generator execution or profiler activity; do not assume the theoretical payload totals equal recorded totals.

Repeat default, Python-allocator and native-mode captures only for a specific hypothesis; do not run multiple tracers at once. When inspecting the native-backed mapping, distinguish the stack leading to the mapping from the measured resident pages. The `mapping` workload includes its RSS read checkpoints when `--trace` is not passed; those are application overhead in that capture. Compare only same modes and note capture boundaries. The Memray examples are documented commands, **not previously verified capture results**. If Memray is unavailable, keep a separate pending item for actual native and Python-allocator report evidence. Complete the standard-library lab first.

Use this evidence worksheet for every capture:

| Field | Required entry |
|---|---|
| Identity | workload version/hash, command, n, size, mode, run ID |
| Environment | Python version/build/GIL state, OS, CPU architecture, tool and dependency versions |
| Policy | flags, capture window, timeout, output path and size |
| Correctness | expected and actual checksum, test outcome, error/exit status |
| Allocation | peak bytes, end-of-window bytes where relevant, cumulative bytes/count, top paths, report mode |
| External metric | unprofiled wall time, optional separately measured RSS, units and observation boundary |
| Interpretation | observed effect, competing explanation, limitation, next diagnostic action |

Do not record an empty capture as zero memory. Mark unavailable readings as unavailable; keep the command's stderr and failure reason.

## 7. Guided retention investigation with a scoped tracker

**Difficulty:** intermediate to advanced. **Purpose:** use a specific tracking window to separate persistent memory from a transient peak. **Requirements:** a working Memray installation, prior lab, private directory and 30-second outer deadline. Workload: 64 fixed records of 32 KiB. Output contract: checksum plus latest eight diagnostic byte values; no need to retain older payloads. A baseline history stores everything, while a bounded deque keeps only eight records. The payload upper bound is 2 MiB, candidate steady retained payload at most 256 KiB, and a transient ninth buffer can exist before eviction. The experiment deliberately holds history through the end of tracking. After reporting it clears the history. This is an intentional controlled retention example, not an uncontrolled leak or a production cache policy.

Save `scoped_capture.py`:


```python
"""Optional Memray-specific lab; requires a compatible installed Memray."""
import argparse
import json
from collections import deque
from pathlib import Path
from bench_target import make_record


def main():
    parser = argparse.ArgumentParser()
    parser.add_argument('mode', choices=('retain', 'bounded'))
    parser.add_argument('--native', action='store_true')
    args = parser.parse_args()
    import memray

    # Make a unique private directory; never overwrite a capture.
    import tempfile
    root = Path(tempfile.mkdtemp(prefix='memray-scope-', dir='.'))
    target = root / 'history.bin'
    history = [] if args.mode == 'retain' else deque(maxlen=8)
    total = 0
    try:
        with memray.Tracker(target, native_traces=args.native,
                            trace_python_allocators=True):
            for i in range(64):
                payload = make_record(i, 32768)
                total += sum(payload)
                history.append(payload)
                del payload
        # Deliberately keep history alive until tracking ends.
        expected = 32768 * 64 * 63 // 2
        if total != expected or history[-1][0] != 63:
            raise RuntimeError('unexpected checksum or history')
        print(json.dumps({'capture': str(target), 'checksum': total,
                          'retained_records': len(history),
                          'last_eight': [b[0] for b in list(history)[-8:]]}))
    finally:
        history.clear()


if __name__ == '__main__':
    main()
```

```bash
python scoped_capture.py retain
python scoped_capture.py bounded
```

The script prints the unique capture path in JSON. Substitute the actual path printed for each run in the following commands; the placeholders `PATH_TO_RETAIN` and `PATH_TO_BOUNDED` are not literal file names. Generate the reports using the capture environment, not a public service.

```bash
python -m memray flamegraph --leaks --confidential-files=all -o captures/retain-survivors.html PATH_TO_RETAIN
python -m memray flamegraph --leaks --confidential-files=all -o captures/bounded-survivors.html PATH_TO_BOUNDED
python -m memray summary PATH_TO_RETAIN
python -m memray summary PATH_TO_BOUNDED
```

`Tracker` is a context manager that opens a capture and starts tracking when entered. Its `file_name` argument identifies the destination; `native_traces` enables native stack capture; `trace_python_allocators` enables Python allocator tracing. Other threads may also allocate during the window. Do not nest trackers or re-enter the same instance; start a fresh one for another window. Exceptions propagate and the context exits normally through cleanup, subject to process survival. `history.clear()` in the outer `finally` removes the lab's references even if the profiler or reporting raises. The final report generation in the shell is outside the tracking interval. Avoid combining this script with `memray run` because it activates its own tracker.

Expected output checks: both checksums are 66,060,288; latest eight values are `[56, 57, 58, 59, 60, 61, 62, 63]`. Retain count 64; bounded count 8. A payload-only end-of-window model predicts 2 MiB versus 256 KiB, an 87.5% reduction, not a measured Memray value. The report may include additional allocations. The full history contains more old payloads; if the application requires those older records the two variants are not equivalent. Here that older history is explicitly not a requirement. In a real cache, an item limit may still be inadequate if record sizes vary. Use a byte budget and define eviction, invalidation and ownership policy. Do not return a list of every old buffer simply to prove the history was cleared.

**Guided analysis:** compare the leak-view attribution and peak summaries. Why can a block appear in a leak view when the program frees it afterward? Move `history.clear()` inside the `with` block for a separate experiment, retaining only the checksum and last-eight scalar values before cleanup, and verify unchanged functional output. The end-of-window view should reflect the changed lifetime policy, but other still-outstanding allocations can remain. Do not use `del history` or force GC as a substitute for ownership reasoning. Test an injected error after record 8; verify no orphaned resources and a reported failed run. Never infer the existence or absence of a leak from successful tracker exit alone.

The optional Memray script is provided for execution in a supported environment. The reference `tracemalloc` results in Section 6 are separate; no actual `Tracker` capture or HTML output is claimed here.

## 8. Engineering diagnosis, troubleshooting and trade-offs

### 8.1 A disciplined incident workflow

1. Define the symptom: peak during batch, long-term growth after requests, or RSS near a budget. Define the metric and acceptable functional behavior. Record input size, concurrent workers and the exact observation period. Do not start with “reduce memory by 50%.”
2. Reproduce the smallest representative case with synthetic data and a correct reference. Establish the baseline without instrumentation. Warm up intentionally if the incident concerns steady state. Keep cold-start investigations separate.
3. Use OS/container memory metrics for pressure, then choose the profiler scope. For Python growth, snapshots may be sufficient; for compiled code or churn, choose Memray. If the tool cannot observe the suspected layer, state the visibility gap and choose an appropriate device or library-specific profiler later.
4. Capture one variable at a time. Identify high-weight allocation paths, distinguish inclusive from direct attribution, and check whether the view represents peak, lifetime or cumulative activity. Write a hypothesis such as “all decoded buffers are retained until aggregate computation finishes.”
5. Follow ownership. Inspect callers and containers that keep references, lifetime of outputs, exception cleanup and cache bounds. If the allocation is native, identify the library's documented release/ownership contract without changing the ABI or using unsafe pointers.
6. Make the smallest correctness-preserving change: eliminate unnecessary materialization, shorten buffer lifetime, avoid extra copies, bound retention or reduce batch overlap. Re-run tests including invalid inputs and exceptions. Do not change profiler flags to make the new graph appear smaller.
7. Repeat allocation captures using the same configuration and input. Record uninstrumented timings separately; assess memory savings, performance and maintainability. If reduced peak adds unacceptable CPU work, consider different batch sizes later in File 11. Do not generalize from one synthetic workload.
8. Document the decision and regression evidence. Use File 10 for comparable historical baselines, noise-aware tolerances and dedicated performance CI. A memory sentinel should have clear scope and margin, not exact byte equality across arbitrary builds. Keep raw evidence and define rollback criteria; do not mark failed or missing captures as passed.

### 8.2 Troubleshooting reference

| Symptom | Likely question to ask | Safe corrective action |
|---|---|---|
| `No module named memray` | Is the active interpreter the one used for pip? | Verify `sys.executable` and package metadata; use an approved compatible venv |
| No compatible distribution | Is the release/wheel tag compatible with CPython, ABI, OS, libc and architecture? | Inspect wheel tags/index; use approved Linux/WSL; do not bypass security |
| Existing capture path | Is this an older run? | Choose a new file name; keep raw evidence |
| Unexpected large capture | Is Python-allocator/native/temporal detail necessary? | Stop bounded run; reduce input/window; consider aggregate mode only for supported questions |
| Blank/unknown native frames | Are original libraries and useful symbols available? | Generate in same environment, record limitations; use trusted debug builds only |
| Stats fails on aggregate capture | Does reporter need individual event records? | Re-capture a smaller workload using full recording |
| High stats total, low peak | Are buffers repeatedly allocated then freed? | Inspect churn, test a reusable buffer if semantics permit |
| High peak, low end view | Was demand transient? | Inspect concurrent buffer lifetimes, not just leaks |
| Growing end view | Are those blocks intentionally alive at end? | Compare identical checkpoints; trace ownership and cleanup contract |
| RSS grows but traced bytes stable | Is memory outside Python tracing or retained by an allocator? | Inspect native allocations, mappings and OS metrics separately |
| Summary totals differ from stats | Are report modes and scopes different? | Compare like metrics; avoid adding inclusive parent/child rows |
| Native report crashes or unsupported attach | Is tool/build compatible and access authorized? | Stop, keep logs, return to launch-mode lab; do not increase privileges |

### 8.3 Real-world applications

**Software/backend engineering:** a web request copies a serialized payload several times. Identify peak overlap rather than assuming the largest endpoint duration implies largest memory. Compare input/output contract and retry/error semantics. A long-lived cache must retain only what policy allows.

**Data engineering:** a data cleaning job materializes every row, creates intermediate decoded strings and finally builds an output table. Identify allocation paths and evaluate incremental reduction when output permits. Batches may trade memory for throughput; quantify both. The later streaming-parser project will combine measured peak behavior and file-boundary correctness.

**ML/MLOps:** host-side tensor preprocessing can allocate temporary converted buffers or arrays. Memray may attribute supported native CPU allocations; device memory is a different measurement domain. Model weight pools and reusable serving buffers can be intentional. Distinguish a warm-up plateau from per-inference retention using representative repeated inputs and a documented worker count.

**Generative AI and agents:** retaining raw document text, message histories, embeddings or tool-response objects indefinitely may inflate host memory. Use bounded retention with a clear business contract, not indiscriminate deletion. Token count is not byte count and is not an allocator metric. Profile a synthetic redacted reproduction, never a real private conversation or API key. Cost benefit depends on deployment resource constraints and measured usage, not a direct conversion from a local traced peak.

**SRE and AI infrastructure:** per-process RSS is not the same as a container's cgroup memory consumption. Multiple workers, shared mappings, page cache and device allocations require additional telemetry. Use a short authorized staging capture to localize a problem, then verify in a representative environment. Do not start an unrestricted native profiler on a production fleet. Set a capture duration, disk budget, access scope and cleanup policy. This course provides the local Python foundation, not a full distributed or GPU profiling playbook.

## 9. Independent practical exercises

Use the same environment and safety controls as Sections 4–7. For every exercise, write requirements and prediction first, implement independently, test normal/edge/invalid/failure cases as appropriate, preserve commands and raw evidence, and record whether Memray was executed. No hidden production data, external network activity or unbounded input. Hints are progressive; do not consult them until you have a hypothesis. A notebook may help visualize saved data, but use fresh terminal processes for actual captures.

| Exercise | Difficulty / task | Acceptance and evidence | Hint after attempting |
|---|---|---|---|
| A — Lifetime arithmetic | Beginner: create an event trace with two overlapping blocks and one short-lived block; compute outstanding, cumulative and peak | Independent handwritten table, correct units, peak tree and end view; verify no parent-child double counting | Track a map of live blocks by ID |
| B — Size sensitivity | Intermediate: extend lab with n=16, 32, 64 and two allowed sizes; compare eager and incremental | Same checksums for all; three fresh-process repeats per size, distinct flags and capture paths; describe peak vs churn, do not assert universal ratios | Predict n×S vs S before measuring |
| C — Churn | Intermediate: compare fresh scratch buffers with one safely reused buffer; write each byte required by the contract and compute checksum | Identical outputs incl empty/invalid sizes; compare full-event stats counts/bytes and peaks, then uninstrumented timing; no stale data | A reused buffer must be fully overwritten or reset before use |
| D — Retention scope | Advanced: independently recreate the last-eight history lab with explicit byte budget; inject an exception after a fixed record | Same checksum/last-eight scalars, proved bounds and cleanup; before/after end-of-window report and explanation of legitimate survival; failed run logged | Separate diagnostic scalar history from raw payload ownership |
| E — Native visibility | Advanced: independently implement the Python/mapping probe using two sizes <=2 MiB, explicit context manager, fixed page touches | Equal page-sentinel checksum and mapping closure on injected failure; paired tracemalloc and separate RSS observations; optional native captures; report missing symbols honestly | Compare metrics at the live checkpoint, not only at function exit |

For C, do not reuse a buffer if another component holds a reference beyond the operation; that would change observable data. For D, define a contract for a record exceeding the byte budget (reject or keep only scalar diagnostics) before implementation, and test a zero capacity. For E, do not manipulate arbitrary memory addresses, native allocator APIs or external library signatures. FFI is a later topic. If a profiler cannot be installed, submit the non-Memray evidence and an explicit pending list rather than fabricated graphs. Independent Memray command execution and interpretation are still required for full lesson mastery.

### Mini-project: allocation investigation memo

Create a private scratch workspace outside the curriculum tree. Your task is to diagnose a bounded synthetic document preprocessing stage with an unnecessary list of intermediate buffers, correct it under a checksum contract, and produce an engineering memo. Reuse the lesson methodology, not the finished code. Deliver a small tested implementation, a baseline/candidate experiment manifest, raw `.bin` captures and HTML reports if the tool runs, separate timing and RSS records where supported, and a concise decision. Include one rejected optimization and why it was rejected. Make each file independently understandable. Limit the workload to the exercise caps, no background processes, and store only your synthetic outputs. Acceptance: tests pass; all comparable observations have the same input, scope and tool settings; report mode is correctly interpreted; memory or timing claims follow actual evidence; unresolved issues are visible; capture artifacts are not publicly shared. This is a practice task, not a replacement for the scheduled module-level streaming-parser project.

## 10. Knowledge assessment and mastery verification

Answer without AI or the lesson open first. Then check your reasoning using your own output and the relevant documentation. Do not accept a memorized command in place of a correct explanation.

1. Explain the difference between allocation count, cumulative bytes, current outstanding bytes, peak outstanding bytes and RSS.
2. A loop allocates and frees a 2 MiB buffer 20 times. Under ideal accounting with no overlap, calculate cumulative and peak payload. Why can RSS differ?
3. What is the difference between a Python allocation stack and a retaining reference path?
4. What additional information does native-stack mode request? Why can native allocation events be visible without that flag?
5. Why may default Memray mode omit individual small Python-object allocations? Does enabling Python-allocator tracing count objects exactly?
6. What does a default memory flame graph's width represent? Why is horizontal position not a timeline?
7. Explain why a function absent from a peak view might dominate total allocation activity.
8. Why does `--leaks` not prove a memory leak? Explain the observation boundary in the scoped tracker experiment.
9. What does the temporary allocation threshold measure? Why is it not a timeout?
10. Which views cannot be reconstructed from an aggregated capture, and why?
11. What makes an anonymous mapping visible to RSS but not necessarily to `tracemalloc`? Which part of the mapping probe is approximate?
12. Why should native reports be generated with the original environment and libraries? What do you do when symbols are missing?
13. What privacy risk arises when generating or sharing an HTML flame graph? What remains sensitive even with confidential source lines disabled?
14. A change lowers peak but increases cumulative allocated bytes and unprofiled duration. When might that be acceptable? What else would you measure?
15. Why is profiling the same workload twice with different flags not a valid baseline/candidate comparison? How would you design a valid one?

### AI-assisted coding verification

If an AI assistant generates a profiler command or optimization, inspect the installed help before running it. Require the original functional contract, do not let it silently replace byte metrics with object counts or RSS, and never accept a claimed capture without an actual artifact and successful command. Review generated paths and arguments for overwrites, secrets, unbounded work and privilege changes. Independently write at least one holdout test (e.g. size 1, n 128, or injected exception). Do not permit tests to be removed, mocked to always return success, or thresholds changed merely to make a candidate pass. Modify the program without AI, rerun evidence and explain every changed line. Check licensing if adopting external code; this lesson uses original synthetic examples.

### Completion checklist

- [ ] I can calculate peak, cumulative and remaining bytes from a small allocation event trace without help.
- [ ] I can select default, native or Python-allocator recording based on a specific hypothesis and identify the coverage limitations.
- [ ] I have verified a compatible Memray installation and recorded real captures using both default and native mode; I have interpreted a peak and end-of-window view. If blocked, I have recorded the reason and will complete this requirement later.
- [ ] I can reproduce the standard-library lab, explain the mapping visibility difference and preserve correctness when changing the workload.
- [ ] I have independently completed at least three exercises, including one involving retention or churn, and reviewed the failure/cleanup cases.
- [ ] I can explain why a smaller peak is not necessarily a lower total allocation rate, faster runtime or lower RSS.
- [ ] I have stored raw evidence, exact commands, versions, parameters and limitations in a private workspace and can defend my chosen metric and optimization.
- [ ] I can identify why the capture's end boundary matters and distinguish an intentional cache from unexpected retention.
- [ ] I can explain all code changes and regenerate the evidence independently without AI assistance.

**Gate:** all applicable conceptual and practical requirements must be demonstrated. A missing Memray installation or unavailable native capture leaves tool-specific mastery pending; it does not invalidate separately executed standard-library learning evidence. If you cannot explain a metric or reproduce a result, return to the relevant guided section and repeat. This is evidence of your own progress, not an automatic certification of production readiness.

**Next topic:** `06-garbage-collector-tuning-and-reference-cycles.md`. It develops CPython reference counting, reachability, cyclic collection, version-specific GC behavior and controlled measurement. Do not attempt to fix every memory problem by forcing collection: first establish allocation scope and ownership using the methods in Files 04 and 05.
