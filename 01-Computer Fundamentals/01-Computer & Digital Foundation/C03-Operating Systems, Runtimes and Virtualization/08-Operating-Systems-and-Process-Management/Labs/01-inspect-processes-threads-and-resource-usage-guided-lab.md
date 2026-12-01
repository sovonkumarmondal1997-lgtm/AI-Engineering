# Guided Laboratory — Inspect Processes, Threads and Resource Usage

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/` (Stage 0)  
**Category:** `C03-Operating Systems, Runtimes and Virtualization/`  
**Module:** `08-Operating-Systems-and-Process-Management/`  
**File:** `Labs/01-inspect-processes-threads-and-resource-usage-guided-lab.md`  
**Version:** 1.0 — instructional-design baseline  
**Outcome:** O10, integrating O01–O09. **Learner status:** Unassessed.  
**Mode:** Guided analytical investigation; live observation optional.

## 1. Purpose and expected competency

A process-monitoring screen is not a diagnosis. A row is a sampled representation of a process, not a continuous record of every thread's behavior. The objective of this lab is to construct an evidence-backed explanation of a worker's operating system environment, calculate compatible resource metrics, reason about scheduling and concurrent state, and verify how communication and termination should work. You will use one fictional worker case, G, plus a separate scheduling fixture, S0. These fixtures are deliberately small enough to solve by hand. Their results are not measurements of any real computer.

A data-processing worker, model-serving process or AI-agent executor can have several threads, wait on inputs, hold memory and communicate with a parent or supervisor. Engineers must distinguish the identity of the worker, its resource use, the correctness of its outputs, and the status of its lifecycle. In production, mixing observations from different process instances or different measurement windows can yield false alerts. The same reasoning discipline is required here, without production access or system modification.

### 1.1 Learning objectives

By the end, you must be able to:

- Map an application and its threads through an OS service interface to the protected kernel and hardware, explaining access checks and scheduling.
- Identify process versus thread identity and resource sharing, and record three compatible observations with honest provenance.
- Compute one-context-equivalent CPU usage, whole-capacity usage and resident memory conversions, checking units and counter consistency.
- Construct FCFS and Round Robin timelines and verify first response, ready wait, turnaround, busy/idle time and switch counts.
- Reconstruct a lost update, prevent it by protecting the whole critical section, recognize a deadlock cycle, and verify semaphore and condition-variable invariants.
- Choose appropriate IPC, conserve pipe bytes, and reason about EOF, shared-memory publication and socket failure handling.
- Trace parent-child creation, graceful termination, status collection and supervision; distinguish fork, exec and spawn.
- Explain a discrepancy, preserve raw data, identify uncertainties, document cleanup and separate sample reasoning from actual observations.

## 2. Entry requirements, order and equipment

Complete the admission gate in [Labs/README.md](README.md) and all 18 theory gates before starting. Review the [module README](../README.md), [learning notes](../learning-notes.md), Module 00 safe-lab guidance and Module 06 data protection rules. If a prerequisite is missing, remediate before attempting the corresponding task. No programming knowledge is needed for the paper route.

| Activity | Main prerequisite | Evidence to produce |
|---|---|---|
| 1 — Architecture | L01–04, L18, Module 07 | Layer and protection map |
| 2 — Identity and observations | L05–07, L15 | Process table, thread snapshot, route record |
| 3 — Resource arithmetic | L15, Module 02 | CPU and RSS worksheet, discrepancy note |
| 4 — Scheduling | L08–10 | S0 FCFS/RR timelines, metrics, switching explanation |
| 5 — Synchronization | L11, L17 | Lost-update and protected traces, wait graph, permits and predicate ledger |
| 6 — IPC | L12 | Three channels, byte ledger, EOF and cleanup |
| 7 — Lifecycle | L06, L13–14, L16 | Parent-child timeline, exit interpretation, supervisor decision |
| 8 — Verify and clean up | All lessons | Evidence register, verification, correction and reflection |

Use paper or plain-text notes and a calculator (or an existing spreadsheet). An authorized existing operating system is optional. No purchase, downloads, installation, account creation, network access or administrative privilege is necessary. Suggested planning allowance: two to three focused study sessions, including a closed-notes explanation; this is a suggested pace, not a required runtime or workload budget. Live sampling has separate strict limits below.

### 2.1 Select one route

| Route | Required analytical work | Optional observation | Competency statement |
|---|---|---|---|
| A — Paper/calculator | All G/S0 tasks | None | Analytical evidence; live tool not exercised |
| B — Native GUI | All G/S0 tasks | Selected disposable owned application, read-only | Actual compatible fields only; missing fields UNKNOWN |
| C — Approved helper | All G/S0 tasks | One trusted foreground helper, selected monitor or approved commands | Separate actual observations, verified identity and cleanup |

If live access is unsafe, uncertain or unavailable, choose A. If a field is absent in B/C, retain the valid live fields in a separate appendix and use G for the mandatory numerical work. Do not join live CPU counters to fictional timestamps or use a sample PID as a target on your computer. Do not substitute other fixtures for G. Reserve I for independent practice, P for the project and K for the final assessment. Use the guided answers only after a genuine attempt.

## 3. Mandatory safety and evidence contract

### 3.1 Admission and stop policy

Before opening any monitoring tool, record all seven preflight decisions: authorization; OS/guest/container and tool identity; absence of important unsaved sample data; normal exit and cleanup path; reviewed read-only or expressly approved helper action; understanding of resource/time bounds; redaction and local storage plan. If any live condition fails, use paper route. Never weaken operating system security to gain access to a field. A PID or a parent relationship does not confer authority.

| Boundary | Permitted / required | Prohibited |
|---|---|---|
| Scope | A new disposable, learner-owned sample app/helper or supplied synthetic data | Other users' workloads; important personal apps, unsaved work, production or security software |
| Inspection | Read-only selected rows; no modification; GUI preferred | Full command-line arguments, environments, credential inspection, raw memory, debug attachment, privileged tracing |
| Process control | Normal close of own empty app; optional helper automatic exit or Ctrl+C in its own foreground terminal | End task, force quit, arbitrary PID signals, group termination, service stop/restart, changes to startup |
| Workload | One foreground helper at a time, one explicitly created worker thread, five samples, one small fixed computation, normal ~12 s duration; no child launches by helper | Fork loops, recursive spawning, unbounded CPU loops, memory pressure/exhaustion, persistent deadlocks/races, real contention stress |
| Resources | No deliberate bulk allocations or file/network I/O by helper; fixed tiny calculation, interpreter and monitor baseline overhead variable | Tuning priorities/affinity/quotas, real-time settings, scheduler/kernel parameters, services, driver or OS modifications |
| Observation | Three to five snapshots nominally 3 s apart, at most 30 s per run and 2 live runs per activity, cool-down between; no background logger | Continuous profiling, long-running observation, intrusive tracing or repeated stress |
| Evidence | Alias sample process `P1`, thread `T1` etc.; timestamp, tool, version, metric labels, units, ownership, provenance, limitation, cleanup | Unredacted usernames, paths, command-line arguments, system identifiers, credentials, unrelated processes or full desktop screenshots |

The limits are procedural learning bounds, not guaranteed OS-enforced CPU, memory or wall-time quotas. Do not begin live sampling on a system already overloaded, overheating, low on memory, unfamiliar, or restricted by policy. Stop sampling at an unexpected window, unknown identity, unexpected workload/thread growth, sustained unusual resource usage, unresponsiveness, missing normal exit or 30 seconds elapsed. Let the owned foreground helper auto-exit; use Ctrl+C at most once in its own foreground terminal only in the permitted interruption procedure or if necessary for approved cleanup. Close only the empty owned app through its own normal menu. If unresponsive, document, seek authorized support and switch to SAMPLE; no repeated signals, forced termination or reboot. Cool down between runs. Do not touch unrelated services, priorities, affinity, system settings or another application's data.

### 3.2 Evidence classifications

| Label | Meaning | Example in this lab |
|---|---|---|
| SAMPLE | Supplied fictional observation | G's CPU counter 13.0 CPU-s |
| MODEL | Declared simplified mechanism | S0 one-CPU scheduler |
| CALC | Result derived from known input | 3 CPU-s / 3 s = 100% |
| OBS | Actual permitted observation | Your own helper's measured sample time |
| FACT | Established technical definition | Linux procps R includes runnable tasks |
| UNKNOWN | Evidence unavailable, incompatible or inconclusive | Actual service readiness not measured |
| DESIGN | Chosen teaching or engineering protocol | Capacity 4 bytes in pipe simulation |

A sample row cannot be relabeled OBS, a hypothesis cannot be treated as a diagnosis, and a reference answer cannot be submitted as independently measured evidence. Keep original rows, corrections and derived results separate. Use aliases rather than real usernames, PIDs, paths, command lines or unrelated process details when sharing. Do not capture a whole desktop screenshot or environment variables. Sample IDs in G are fictional, and retaining them in the paper exercise is intentional.

### 3.3 Run admission record (complete before activity)

| Field | Learner record |
|---|---|
| Run ID and route A/B/C | |
| Authorization and environment | |
| OS, tool and version, or SAMPLE | |
| Owned disposable identity / fictional identity | |
| Normal completion and cleanup path | |
| Resource limits and stop rule | |
| Redaction and evidence storage plan | |
| Seven checks passed / live route declined | |

## 4. Required input — guided case G

**Guided case G (fictional, fully specified; no actual device data).** Model a Linux-style observation environment with N=4 available logical CPU contexts, unchanged over interval, process P alias `G-worker`, PID 4100 and PPID 4000, same start identity `G0`, 3 native threads; parent owns launch in scenario. `CPU-s` is cumulative user+system process CPU seconds. RSS is KiB under procps-style model. State is selected leader snapshot only, not all threads. All figures are supplied SAMPLE, not benchmark, and the fixture is not the helper's promised output.

| t (s) | PID | Start identity | PPID | Native threads | Leader state | CPU-s | RSS (KiB) |
|---:|---:|---|---:|---:|---|---:|---:|
| 0 | 4100 | G0 | 4000 | 3 | S | 10.0 | 32768 |
| 3 | 4100 | G0 | 4000 | 3 | R | 13.0 | 36864 |
| 6 | 4100 | G0 | 4000 | 3 | S | 13.6 | 36864 |

Thread snapshot at t=3 (SAMPLE): TID 4100 R, TID 4101 S, TID 4102 R. `R` = running/runnable, `S` = interruptible sleep; cannot infer exact simultaneous execution from two R labels. Hypothetical parent lifecycle: launch t=−2; stop requested t=7; cleanup completed and normal exit code 0 t=8; parent collects normal child status t=8.1. Hypothetical service status: unrelated `system-supervisor` listed at t=3, documented manager; no permission to control it. Sample G deliberately uses more native threads than optional helper's explicitly created worker count.

### 4.1 Input-consistency limitation — read before calculating

The original G fixture includes both launch at t = −2 s and a cumulative CPU reading of 10.0 CPU-s at t = 0. Under its stated fixed capacity of four logical contexts, at most 4 × 2 = 8 CPU-s could accumulate over that two-second lifetime, even without any waiting. Thus the absolute initial reading and the launch timestamp cannot both represent a valid lifetime counter starting at launch. Three native threads at a snapshot do not establish a lifetime thread limit; the four-context bound alone is enough to demonstrate the inconsistency.

Preserve the original numbers. Do not change the timestamp, counter or capacity. Record discrepancy G-D01. For the interval worksheet only, conditionally treat the supplied CPU series as a compatible same-identity series over [0,6] with an unspecified common baseline offset. The offset cancels in differences; this is a declared mathematical interpretation, not an established explanation of the source discrepancy. Each interval delta fits the capacity bound. If asked to certify the entire fixture as a physically consistent lifetime observation, reject that combined model. Do not derive lifetime CPU utilization from G. The relative lifecycle times and RSS rows can still be used as supplied scenario data; they do not resolve the counter issue.

## 5. Activity 1 — Map the worker and the OS

**Task:** On paper draw the application, at least two of its native threads, the API/library layer, controlled OS request path, scheduler, memory management and driver, and CPU, RAM and device. Label user space, kernel space, protected boundaries and possible waiting. Add one authorized read and one rejected unauthorized private-memory access; do not attempt either access experimentally. Explain how a scheduler selects runnable work and how the OS arbitrates access. Relate the boot handoff from Module 07 to the fact that the kernel is already initialized when a worker starts. Relate L18 to placement of drivers/services, not to a claim that this observed process reveals kernel architecture.

**Guided reference (MODEL):**

```text
 User-space process G-worker — protected address space
  code / heap / open resources
  T0: PC, registers, stack | T1: PC, registers, stack | T2: PC, registers, stack
                 | library or runtime API
                 | controlled request / result
 ----------------+--------------------- privilege boundary ----------------
 Kernel: validate rights and arguments → resource object / cache / driver
         scheduler ↔ runnable / blocked execution units
         memory management → configured address-space protections
                 | permitted hardware interface / completion event
 Hardware: logical CPU contexts 0..3 | physical RAM | I/O device/controller
```

An arithmetic instruction in user code may execute without a kernel entry. An authorized read can enter a kernel handler on behalf of the same thread; the kernel validates and services it. If the requested data is not ready, the thread may block; another runnable thread can be selected. A device completion can make the blocked thread runnable. A system call that returns directly to the same thread need not switch contexts. Unauthorized access is not granted merely because two processes share the same machine. The diagram assumes a conventional kernel-space driver path, not all possible OS implementations. A modular monolithic kernel can place several components in the same privileged domain; a microkernel design can mediate IPC between separate user-space service domains. Neither classification is inferred from a resource monitor.

**Record G-A01:** your own diagram and five sentences explaining (1) boundary, (2) permission check, (3) resource mediation, (4) waiting and (5) dispatch. Verify arrows do not give ordinary application code unrestricted device access. If they do, revisit L03/L04.

## 6. Activity 2 — Identify process and thread evidence

### 6.1 Paper route — identity and observations

Copy G's three raw process rows without changing them; tag SAMPLE. Then create a separate thread table at t=3. Explain why three rows across time are not three processes. The identity is the pair of PID 4100 and supplied start identity G0 in a fixed observation scope. PPID 4000 labels the hypothetical parent, not your permission to access it. A real PID is reusable. A process name may be shared by several instances; validate identity and ownership before any real query. If unsure, reject the interval rather than assume the same process.

| Snapshot time | Process identity | Native TID | State | Evidence |
|---:|---|---:|---|---|
| 3 s | G0 / 4100 | 4100 | R | SAMPLE |
| 3 s | G0 / 4100 | 4101 | S | SAMPLE |
| 3 s | G0 / 4100 | 4102 | R | SAMPLE |

These TIDs are supplied only at t=3. Do not infer individual TIDs at t=0 or t=6. R means runnable or running in this procps-style model; two R rows are not proof of simultaneous execution. S is interruptible sleep and does not identify the exact event. A process-wide native thread count does not provide per-thread state, CPU consumption or a fixed core assignment.

| Resource | Shared within one process? | Reason |
|---|---|---|
| Code, heap and process address space | Typically yes | Threads operate in the same process mappings |
| Open file descriptor table (POSIX threads) | Typically yes | Shared process resource, subject to OS rules |
| Program counter and registers | Per thread | Independent resumable execution context |
| Stack and thread-local storage | Logically per thread | Not separate protected process address spaces |
| Signal mask (POSIX) | Per thread | Different blocking masks possible |
| Private heap of another process | No by default | Requires explicit authorized sharing or communication |

**Record G-A02:** three process observations, the separate thread snapshot, shared/per-thread table and two identity limitations. Do not multiply process RSS by native thread count.

### 6.2 Optional native graphical observation (Route B or C)

Only use the authorized new empty editor or approved helper. Choose the applicable platform, not all commands. Capture three compatible snapshots nominally 3 s apart; at most five if still inside the 30 s bound. If the GUI refreshes asynchronously, record actual observation time and uncertainty. A new window can belong to an existing process. Do not force a new process or close another window to obtain a distinct PID. If the new sample is not identifiable, switch to A. Use [L15](../15-process-inspection-task-manager-and-system-monitor.md) for detailed metric interpretation.

**Windows 10/11 family, native Task Manager.** Open Start search, select Task Manager (or Ctrl+Shift+Esc). In Processes select only your disposable sample row; Details can expose PID and, through column selection where available, threads, CPU time and memory metrics. Use Performance > CPU to read displayed logical processor count; do not change settings other than view/column selection. Use application name and start identity where exposed, not a number alone. If app has several processes, pick the one you can justify or mark uncertain. Task Manager can show thread counts but is not a thread debugger. Record displayed labels and sampling refresh, not assumptions about denominator. Optional existing PowerShell (non-elevated) with known current sample PID, substituting only its decimal number:

```powershell
Get-Process -Id 1234 | Select-Object Id,ProcessName,CPU,WorkingSet64,@{Name='Threads';Expression={$_.Threads.Count}},StartTime
```

This is a read-only pipeline of prewritten commands; 1234 is a placeholder, never use an arbitrary PID. `CPU` is cumulative processor seconds; `WorkingSet64` is bytes; divide by 1,048,576 for MiB. `Threads.Count` is OS-reported count through the process object. `StartTime`/thread fields can be unavailable; do not elevate to access them. No parent/individual state inference from this command. Do not use Stop-Process, taskkill, End task or priority menus. If unfamiliar with terminal, skip command and use GUI/sample.

**Linux distribution.** If existing System Monitor or KDE System Monitor is available, select owned sample row, view PID, CPU/memory and thread count if exposed; no kill/suspend/context settings. For optional procps-ng `ps` on Linux only, substitute the exact own sample PID printed at launch, not a guessed PID. These read selected task metadata and terminate after one snapshot:

```bash
ps -p 1234 -o pid,ppid,stat,nlwp,time,rss,comm
ps -L -p 1234 -o pid,lwp,stat,time,comm
```

`-p` selects one PID; `-L` requests thread rows; `ppid` parent PID, `stat` state plus flags, `nlwp` native light-weight-process/thread count, `time` cumulative CPU time (format/resolution can be coarse), `rss` resident size in KiB under procps conventions, `comm` command name without full arguments. `lwp` identifies native thread. `ps` output is a snapshot; a second command can see different states/threads. Use `ps` TIME only for intervals with useful resolution; use helper's high-resolution process counter or supplied data for calculations. If `ps` implementation lacks fields, no package installation: sample route. Record logical context count from existing GUI or prior module inventory if known; a container may expose host count while actual quota differs. Do not read arbitrary `/proc/PID/environ`, `/proc/PID/mem` or system-wide command arguments.

**macOS.** Open Activity Monitor from Spotlight or Applications/Utilities. Choose CPU view, select your own disposable app; View/Columns or available details can show PID, % CPU, CPU Time and Threads; memory tab may expose a memory column. Use View > All Processes, Hierarchically only if permitted and needed to inspect parent relationships; avoid recording unrelated rows. Use existing system information for processor count if known; if only physical core count is provided, do not silently use it as logical count. Record cumulative CPU time if available; if resolution too coarse, use supplied fixture. macOS process CPU percentages are often per-core-equivalent but verify tool/version; do not assume displayed rates exactly match the manual time equation. Do not click Stop, Force Quit or sample/trace other apps. Normal Quit through the owned app's own menu is permitted. No macOS command is mandatory.

### 6.3 Optional approved foreground helper (Route C only)

Only if a trusted existing desktop Python 3.8+ interpreter is installed and you understand how to run a local file. You do not need to learn Python syntax now, change interpreter settings, install packages or create a virtual environment. On a restricted or unknown system, skip to fixtures. Use an empty dedicated learning folder and a plain-text editor. Save exactly the following as `os08_observe.py` in that disposable folder (learner evidence workspace only, not a new required curriculum file). Review behavior line by line, do not run copied code if it has changed. It uses standard library, no network, no file data reads/writes beyond interpreter loading, no spawning children, no external targets. It prints its own PID and PPID locally for identification; redact before sharing. Main thread samples wall time and accumulated CPU time, and one worker waits on an Event. A tiny sum illustrates finite work; it is not large enough to guarantee a visible CPU spike. `-I -S` isolates Python from user site/environment imports and skips site initialization; does not guarantee complete system isolation. No need to run as admin. This is an optional observation, not a performance test.

```python
"""Disposable observation only: no files/network/child processes."""
import os
import threading
import time

stop = threading.Event()

def worker():
    # Single worker, bounded by timeout even if main never signals.
    stop.wait(18.0)

print(f"sample PID={os.getpid()} PPID={os.getppid()}", flush=True)
t = threading.Thread(target=worker, name="sample-waiter", daemon=True)
start = time.monotonic()
t.start()
code = 0
try:
    for i in range(5):
        if i == 1:
            # Small, fixed-size computation; never a stress benchmark.
            total = sum(range(20000))
            assert total == 199990000
        print(f"sample={i} wall_s={time.monotonic()-start:.3f} "
              f"cpu_s={time.process_time():.6f} "
              f"python_threads={threading.active_count()}", flush=True)
        if i != 4:
            stop.wait(3.0)
except KeyboardInterrupt:
    print("cooperative interruption requested", flush=True)
    code = 2
finally:
    stop.set()
    t.join(timeout=1.0)
    print(f"cleanup worker_alive={t.is_alive()}", flush=True)
    if t.is_alive():
        code = 3
raise SystemExit(code)
```

From the known folder in your existing terminal, choose the command for the already-installed interpreter. If not comfortable locating the folder or interpreter, do not proceed. These execute only the new, reviewed source file:

- Windows: `py -3 -I -S os08_observe.py` if the trusted launcher exists, or `python -I -S os08_observe.py` if that is the known local interpreter. Do not invoke an unknown Store alias.
- Linux/macOS: `python3 -I -S os08_observe.py` if installed and verified.

Keep this helper in the foreground. It should print five lines at approximately 0,3,6,9,12 seconds, then a cleanup line. OS scheduling may delay intervals; use reported actual elapsed values. The `cpu_s` is process CPU time, including work before `start` (interpreter startup), so compare deltas, not absolute counter vs helper wall start. `python_threads` reports Python's registered active threads, not necessarily OS native count; runtime or tooling may add native threads. If cleanup says `worker_alive=False`, that verifies this worker ended; it does not prove all external resources are durable or all threads in the entire system stopped. Normal exit status 0; Ctrl+C caught during the sample loop sets 2 and requests cooperative worker stop; code 3 indicates join timeout. Interrupt outside the protected loop or platform console behavior may differ; if you see unexpected result, record it honestly, do not rerun repeatedly. For an optional second live run only, use Ctrl+C once in the sample's own foreground terminal after the first sample line and before normal auto-exit; never use an unrelated terminal. On a POSIX shell, `echo $?` immediately after the command returns displays shell status; on PowerShell, `$LASTEXITCODE` immediately after native program return displays its code. If unable to capture or terminal isn't the specified shell, mark unknown. Normal app closure in GUI is not proof of a particular exit code.

**Prewritten behavior explanation:** `os.getpid/getppid` read self identity; `Event` lets main wake worker; worker waits at most 18 s even without stop notification; `Thread(..., daemon=True)` creates one Python worker (not a service daemon); `monotonic` measures elapsed time without relying on wall-clock calendar; `process_time` measures accumulated process CPU time; `sum(range(20000))` performs one finite operation with result 199,990,000; `finally` sets stop and joins with 1 s timeout; `SystemExit` requests the stated process exit code. Do not edit thread count, loop count, wait durations or sum size. No need to understand exception programming now; revisit in Python discipline. The daemon flag is a runtime lifecycle property, not a Unix daemon. OS/native thread counts and metrics may differ on your own machine.

Record actual sample timestamps, not nominal times. The helper's process CPU clock includes interpreter startup before its own elapsed-time origin; compare deltas, not absolute CPU time against time since the printed sample origin. The sum is 199,990,000, not a performance benchmark. The Python thread count describes registered Python threads and may differ from native OS thread count. A daemon thread is not an OS service daemon. The fixture G is not expected output from this script.

Use one foreground instance and no changes to code, workload or timing. Normal completion is preferred. For an optional second permitted run only, use the approved single Ctrl+C procedure if all live preflight checks remain satisfied; do not send arbitrary signals. Record code 2 only if actually returned by the documented caught-interruption path, code 3 only if actually returned for worker join timeout, and code 0 only if observed. Unknown is valid. Do not intentionally trigger a join timeout. If an unexpected condition occurs, follow stop policy rather than repeat.

### 6.4 Optional live evidence worksheet

| Run ID / route | OS/version, tool/version, environment | Own process alias + identity validated | Sampling label and time | PID/PPID alias, thread count/state | CPU counter / label and units | Memory counter / label and units | OBS/SAMPLE/CALC/UNKNOWN | Notes, limitation |
|---|---|---|---|---|---|---|---|---|
| fill | fill | yes / sample / unknown | fill | fill | fill | fill | fill | fill |

Repeat blank row for each actual sample. Record separate OBS and CALC entries and maintain G's SAMPLE ledger independently. If not exercising a live route, record `not exercised — paper route`, not fabricated measurements. A GUI percentage without its exact denominator and sampling window is not a substitute for cumulative CPU-time deltas. If wall-clock resolution, counter semantics or identity is insufficient, mark the derived metric UNKNOWN and use G. Do not collect extra unrelated fields to fill a template.

## 7. Activity 3 — Calculate CPU usage and resident memory

### 7.1 Formula contract

Let c be the cumulative process CPU counter (CPU-seconds), t the observed elapsed time (seconds) and N the fixed number of available logical contexts. CPU-seconds are accumulated execution time, not necessarily elapsed seconds. Multiple threads may accumulate CPU time simultaneously. Use differences between compatible samples of the same identity.

$$
\Delta c=c_2-c_1,\qquad \Delta t=t_2-t_1
$$

$$
U_1=\frac{\Delta c}{\Delta t}\times100\%,\qquad U_N=\frac{\Delta c}{N\Delta t}\times100\%
$$

`U1` is one-context-equivalent use; it can exceed 100%. `UN` is the whole-capacity time ratio in the declared model, not a universal native utility reading. For a compatible fixed-capacity interval, `0 ≤ Δc ≤ N × Δt`, with `Δt > 0` and `N > 0`. Real counters can have measurement precision, rounding and alignment limitations. Do not silently clamp invalid values to the bound. Logical contexts may share physical execution resources; a time ratio is not a throughput ratio. In a restricted container, host processor count may not represent the effective available capacity. If N is unknown, U1 may still be valid while UN is UNKNOWN.

For RSS reported in KiB, convert using `MiB = KiB / 1024`. For a counter explicitly expressed in bytes, divide by 1,048,576 to obtain MiB. Never assume a tool's memory field has the same meaning as procps RSS. Resident memory is not virtual address size or unique memory ownership; shared pages may appear in multiple process resident counts.

### 7.2 Attempt worksheet (before reference)

| Interval | Δt (s) | Δc (CPU-s) | N × Δt (CPU-s) | U1 (%) | UN (%) | Validity/qualification |
|---|---:|---:|---:|---:|---:|---|
| 0→3 | | | | | | |
| 3→6 | | | | | | |
| 0→6 | | | | | | |

| t (s) | RSS (KiB) | RSS (MiB) | Change since prior sample (MiB) |
|---:|---:|---:|---:|
| 0 | 32768 | | — |
| 3 | 36864 | | |
| 6 | 36864 | | |

Write each formula, substitute values, compare capacity and independently reconstruct the CPU-time delta from both computed ratios. For the combined rate use total delta / total duration. With unequal sample durations a simple mean of percentages would not be valid; weight by elapsed duration when N is constant. Round display only after exact arithmetic.

### 7.3 Worked reference — G (CALC, conditional interval model)

First interval: Δc = 13.0 − 10.0 = 3.0 CPU-s; Δt = 3 − 0 = 3 s. Available capacity = 4 × 3 = 12 CPU-s. U1 = 3/3 × 100 = 100%; UN = 3/12 × 100 = 25%. This is one execution-context equivalent on average, not evidence that a particular single core ran continuously.

Second interval: Δc = 13.6 − 13.0 = 0.6 CPU-s; Δt = 6 − 3 = 3 s. Capacity = 12 CPU-s. U1 = 0.6/3 × 100 = 20%; UN = 0.6/12 × 100 = 5%.

Whole observed interval: Δc = 13.6 − 10.0 = 3.6 CPU-s, Δt = 6 s, capacity = 24 CPU-s. U1 = 60%; UN = 15%. These calculations do not use the supplied launch timestamp. All remain conditional on the interval-counter interpretation in §4.1.

| Interval | Δt (s) | Δc (CPU-s) | Capacity (CPU-s) | U1 | UN |
|---|---:|---:|---:|---:|---:|
| 0→3 | 3 | 3.0 | 12 | 100% | 25% |
| 3→6 | 3 | 0.6 | 12 | 20% | 5% |
| 0→6 | 6 | 3.6 | 24 | 60% | 15% |

Cross-check 1: 3.0 + 0.6 = 3.6 CPU-s. Cross-check 2: 0.60 × 6 = 3.6; 0.15 × 24 = 3.6. Cross-check 3: (100% × 3 + 20% × 3)/6 = 60%. For normalized usage, (25% × 3 + 5% × 3)/6 = 15%. Check each delta lies within its interval capacity. The initial absolute counter still fails its lifetime-capacity check (10 > 8 CPU-s); this is not repaired by passing interval checks.

| t (s) | RSS (KiB) | RSS (MiB) | Change (MiB) |
|---:|---:|---:|---:|
| 0 | 32768 | 32 | — |
| 3 | 36864 | 36 | +4 |
| 6 | 36864 | 36 | 0 |

Net change = 36 − 32 = +4 MiB = 4096 KiB. Relative change against 32 MiB = 4/32 × 100 = 12.5%. This describes sampled RSS, not an established leak or exact physical memory ownership. Identical readings at two times do not establish stability in between.

### 7.4 Interpretation: distinguish evidence from explanation

| Given evidence | Supported statement | Possible explanations (not proven) | What remains UNKNOWN |
|---|---|---|---|
| First interval 3.0 CPU-s, second 0.6 CPU-s | Conditional CPU-time ratio falls | Smaller workload; waiting for I/O or external event | Actual work performed or exact cause |
| R at t=3; S at t=0 and 6 | Leader state snapshots differ | Runnable work at one sample; sleeping at others | Time spent running/blocked or simultaneous threads |
| RSS 32→36→36 MiB | Sampled resident set grew by 4 MiB | More data/cache pages resident; temporary allocation | Leak, private versus shared contribution, future trend |
| Native thread count 3 in all rows | Count is stable at observed times | Same worker pool or different threads with same count | TIDs between observations and per-thread CPU use |

A high usage rate may indicate useful computation or wasted work; a low rate may indicate waiting or no work. Neither alone establishes a bug. In a real authorized investigation, compatible longer-window observations and workload/result evidence could distinguish hypotheses, but extending this lab past its bounds is not permitted. **Record G-A03:** both worksheets, three verification checks, G-D01 and at least two plausible alternative hypotheses each for CPU and RSS changes.

## 8. Activity 4 — Scheduling, ready delay and context switching

### 8.1 Fixture S0 (MODEL)

| Job | Arrival A | Burst B | Priority |
|---|---:|---:|---:|
| A | 0 | 5 | 2 |
| B | 1 | 3 | 1 |
| C | 2 | 1 | 0 |

All times are integer milliseconds, with one logical CPU, one CPU burst per job, no blocking and no switch overhead. Tie order is input order. Round Robin quantum q = 2 ms. An arrival at a slice-end boundary joins the ready queue before an unfinished job is requeued. Finished jobs are not requeued. Each half-open interval `[start,end)` is counted once. Keep S0 separate from G (seconds versus milliseconds, simulated jobs versus fictional process observations).

For each job, let A = arrival, B = burst, S = first dispatch, C = completion, T = C − A, R = S − A, W = T − B. The waiting formula applies here because there is no blocked time and no separately excluded overhead. Check `0 ≤ R ≤ W ≤ T`. Busy fraction = total occupied work time / elapsed window in this zero-overhead model. Throughput = completed jobs / elapsed window.

### 8.2 Paper simulation procedure

Use cards A/B/C; write each arrival and remaining burst. Start at t=0, add arrivals when eligible. FCFS runs the earliest arrived ready job to completion. RR runs the head for min(q, remaining burst), then records arrivals through that boundary before requeuing an unfinished job. Insert idle if no eligible job. For every segment check arrival eligibility, no overlapping execution, remaining burst nonnegative, exact work conservation. Draw two timelines and fill all metrics yourself before reading the next section.

| Policy | Job | A | B | First S | Complete C | T | W | R |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| FCFS | A | 0 | 5 | | | | | |
| FCFS | B | 1 | 3 | | | | | |
| FCFS | C | 2 | 1 | | | | | |
| RR | A | 0 | 5 | | | | | |
| RR | B | 1 | 3 | | | | | |
| RR | C | 2 | 1 | | | | | |

### 8.3 Guided reference — FCFS and RR

**FCFS**: A[0,5) → B[5,8) → C[8,9).

| Job | First S | Complete C | Turnaround T | Wait W | Response R |
|---|---:|---:|---:|---:|---:|
| A | 0 | 5 | 5 | 0 | 0 |
| B | 5 | 8 | 7 | 4 | 4 |
| C | 8 | 9 | 7 | 6 | 6 |

Mean wait = 10/3 = 3.33 ms; mean response = 10/3 = 3.33 ms. Busy 9 ms, idle 0 ms, elapsed 9 ms; busy fraction 100.00%. Throughput 3/9 jobs/ms (t=0 to final completion).

**RR**: A[0,2) → B[2,4) → C[4,5) → A[5,7) → B[7,8) → A[8,9).

| Job | First S | Complete C | Turnaround T | Wait W | Response R |
|---|---:|---:|---:|---:|---:|
| A | 0 | 9 | 9 | 4 | 0 |
| B | 2 | 8 | 7 | 4 | 1 |
| C | 4 | 5 | 3 | 2 | 2 |

Mean wait = 10/3 = 3.33 ms; mean response = 3/3 = 1.00 ms. Busy 9 ms, idle 0 ms, elapsed 9 ms; busy fraction 100.00%. Throughput 3/9 jobs/ms (t=0 to final completion).

RR queue at each dispatch (CALC):

| Dispatch t (ms) | Queue before dispatch | Executing interval | Remaining after slice for running job |
|---:|---|---|---:|
| 0 | A | A[0,2) | 3 |
| 2 | B,C,A | B[2,4) | 1 |
| 4 | C,A,B | C[4,5) | 0 |
| 5 | A,B | A[5,7) | 1 |
| 7 | B,A | B[7,8) | 0 |
| 8 | A | A[8,9) | 0 |

```text
Time (ms) 0 1 2 3 4 5 6 7 8 | 9
FCFS      A A A A A B B B C |
RR q=2    A A B B C A A B A |
```

B first response is 4 ms with FCFS versus 1 ms with RR, C first response is 6 ms versus 2 ms. Mean waiting stays 10/3 ms in this example, and both policies complete the same three jobs in 9 ms. RR has five changes between different jobs, FCFS two, excluding initial dispatch and final exit. With an illustrative fixed 0.2 ms cost per such change and unchanged FCFS order, FCFS takes 9.4 ms and useful fraction is 9/9.4 ≈ 95.74%. This is a separate overhead model; do not silently add penalties to S0's reference answers. Actual switches can change later arrivals and scheduling decisions; a fixed number is not a measured universal overhead. Smaller slices can improve early response yet increase switching costs. Neither model establishes universal fairness or real Linux behavior.

### 8.4 State and privilege explanation

Draw a second small MODEL trace: A runs [0,2), waits for I/O [2,5), B runs [2,5), A runs [5,7). A is blocked while awaiting an event; B was ready but not running [0,2). A's controlled kernel entry at 1 ms returning to A is a privilege transition without a task switch. At 2 ms, A blocks and B is dispatched, which is a task switch. A runs 4 ms total, blocks 3 ms, has zero ready wait; B runs 3 ms and has 2 ms ready wait. Both occupy 7 ms CPU work over 7 ms with zero overhead. This model illustrates the distinctions, not an inference from G. Seeing a Linux R snapshot alone cannot distinguish ready from running. For a blocked task, subtract blocked duration as well when applying the teaching decomposition of turnaround.

**Record G-A04:** own two S0 schedules, metrics, queue ledger, busy/idle totals, two policy trade-offs, privilege-vs-switch example and explanation of why G does not identify the real scheduling policy. Compare independently against L09 and the reference after attempting.

## 9. Activity 5 — Race, deadlock and synchronization

Use cards, not native threading code. Review [L11](../11-race-conditions-locks-and-deadlock-intuition.md) and [L17](../17-mutexes-semaphores-condition-variables-and-atomic-operations.md). The traces assume a sequentially consistent paper model with declared atomic individual steps; they are not a programming-language memory-model guarantee. Do not create actual races, deadlocks or resource contention.

### 9.1 Lost update and full critical section

Task: start X=0. Actors A and B each read X into a private temporary, increment that temporary and write it back. Produce a lost update and a serialized execution. Identify the invariant: after two completed increments, X must equal 2. Check all operations respect each actor's order. Explain why an agreed mutex must protect the entire read–increment–write sequence, not just writes.

| Step | Actor | Action | Local A | Local B | X |
|---|---|---|---:|---:|---:|
| 0 | — | initial | — | — | 0 |
| 1 | A | read | 0 | — | 0 |
| 2 | B | read | 0 | 0 | 0 |
| 3 | A | increment | 1 | 0 | 0 |
| 4 | B | increment | 1 | 1 | 0 |
| 5 | A | write | 1 | 1 | 1 |
| 6 | B | write | 1 | 1 | 1 |

The expected result is 2; this execution yields 1. Both actors read 0, both calculate 1, and the last write overwrites the other increment. Serializing only writes allows those same earlier reads. Correct whole-operation protection (MODEL):

| Step | Owner of agreed mutex | Action | X |
|---:|---|---|---:|
| 0 | None | Initial | 0 |
| 1 | A | Acquire; read 0; increment temporary to 1 | 0 |
| 2 | A | Write 1 | 1 |
| 3 | None | A releases | 1 |
| 4 | B | Acquire; read 1; increment temporary to 2 | 1 |
| 5 | B | Write 2 | 2 |
| 6 | None | B releases | 2 |

Reverse acquisition order also gives 2 under this model. Single atomic read-modify-write can protect this simple counter increment, but individual atomic reads and writes do not generally make a check-and-reserve workflow atomic. A race condition is broader than the language-specific definition of a data race. For an independent check, enumerate the 20 interleavings of two ordered three-step sequences: only A-A-A-B-B-B and B-B-B-A-A-A yield 2; the other 18 yield 1. These counts are not probabilities of real failures.

### 9.2 Deadlock and prevention

Task: draw a resource allocation graph and a wait-for graph. A holds exclusive lock L and requests M; B holds exclusive M and requests L. No other release or cancellation exists in the model.

```text
Resource allocation graph:
A --requests--> M --owned by--> B --requests--> L --owned by--> A
Wait-for graph:
A --> B --> A
```

The classic reusable-resource conditions are mutual exclusion (exclusive locks), hold and wait (each holds one and requests the other), no preemption of held locks, and circular wait. The declared cycle prevents progress. If both participants acquire L before M, the conflicting reversed acquisition is removed; B cannot hold M while waiting for L under that protocol. This prevents this cycle provided all participants follow the order. It is not a universal proof against all other deadlocks. Starvation means one participant repeatedly misses service while others progress; livelock means ongoing activity without useful progress; deadlock here is permanent waiting. Neither high CPU nor low CPU alone diagnoses these states.

### 9.3 Counting semaphore capacity 2

Task: make two permit cards, initially free. A acquires, B acquires, C requests while empty, A releases, C succeeds, B releases, C releases. Count free permits F and held permits H; verify F+H=K=2 after every event in the balanced-use model. Pending requests do not consume permits before successful acquisition. The named holders are bookkeeping for the resource protocol, not an assertion that every semaphore has mutex-style ownership.

| Event | Free F | Holder set | Held H | Pending |
|---|---:|---|---:|---|
| Initialize | 2 | — | 0 | — |
| A acquires | 1 | A | 1 | — |
| B acquires | 0 | A,B | 2 | — |
| C requests | 0 | A,B | 2 | C |
| A releases | 1 | B | 1 | C |
| C acquires | 0 | B,C | 2 | — |
| B releases | 1 | C | 1 | — |
| C releases | 2 | — | 0 | — |

Every row has F+H=2; no negative free count and final H=0. An actual semaphore may transfer a permit directly to a waiter; separate release and acquisition are explicit model events. Do not infer FIFO wake order or a cap from the initial value alone. Balanced acquisition/release is a protocol invariant.

### 9.4 Condition-variable predicate recheck

Task: two consumers wait for a shared queue to become nonempty. Producer inserts one item under the agreed mutex M and notifies; both consumers are considered eligible to wake in this MODEL. Write both possible reacquisition orders. A condition wait coordinates release of M and blocking; return requires reacquisition before checking the predicate again. Use a while-style check; notification is not ownership of an item.

| Event | Mutex owner | Queue length | C1 | C2 |
|---|---|---:|---|---|
| Both waiting | None | 0 | Waiting | Waiting |
| Producer adds one item and notifies | Producer | 1 | May wake | May wake |
| Producer releases | None | 1 | Eligible | Eligible |
| C1 reacquires and consumes | C1 | 0 | Completed removal | Waiting to acquire |
| C1 releases | None | 0 | Done | Eligible |
| C2 reacquires, sees empty | C2 | 0 | Done | Predicate false |
| C2 releases-and-waits | None | 0 | Done | Waiting again |

Reverse roles yields the same queue count and exactly one removal. Spurious wakeups or competition are why a notification is not proof of a true predicate. The model ends with an honest pending consumer, not an assertion that it terminates; do not reproduce live waiting. A real application needs a defined completion/cancellation protocol as well.

**Record G-A05:** lost-update and serialized trace, both graphs with arrows, four conditions, semaphore ledger, condition recheck trace, and distinction between deadlock, starvation and livelock. Reconstruct the final counter and permits without notes before proceeding.

## 10. Activity 6 — Interprocess communication

Review [L12](../12-interprocess-communication-pipes-shared-memory-and-sockets.md). On paper use G-worker as producer and hypothetical parent as consumer. The required 4-byte buffer is a fictional DESIGN parameter. Assume one writer, one reader, ASCII byte cards, complete operations in the listed order and blocking semantics. Do not create live pipes, shared-memory objects, listeners or network connections.

```text
PIPE:    producer → kernel buffer → consumer
          write end                read end
SHARED:  process A VA x → [authorized shared backing] ← VA y process B
          coordinate access with an agreed synchronization protocol
SOCKET:  endpoint A ↔ OS transport / local or network path ↔ endpoint B
```

### 10.1 Byte conservation worksheet

Task: place cards A B C D E F in a buffer with four slots. Start empty. Write AB, write CD, read 3, write EF, close last write reference, drain the remainder, then attempt a positive-length read. Record returned bytes, occupancy, total input and total output after every action. FIFO order must be preserved. If the producer instead tries EF while full, do not add those bytes; it must wait (blocking model) or get the appropriate nonblocking result. Real short operations must be handled by the caller, and actual pipe capacity is not four bytes.

| Step | Operation | Buffer after | Bytes returned this step | Total input | Total output | Occupancy |
|---:|---|---|---|---:|---:|---:|
| 0 | Initial | Empty | — | 0 | 0 | 0 |
| 1 | Write AB | AB | — | 2 | 0 | 2 |
| 2 | Write CD | ABCD | — | 4 | 0 | 4 |
| 3 | Read 3 | D | ABC | 4 | 3 | 1 |
| 4 | Write EF | DEF | — | 6 | 3 | 3 |
| 5 | Close last writer | DEF | — | 6 | 3 | 3 |
| 6 | Read remaining | Empty | DEF | 6 | 6 | 0 |
| 7 | Read positive length | Empty | EOF (zero bytes) | 6 | 6 | 0 |

For every row `buffer occupancy = total input − total output` and `0 ≤ occupancy ≤ 4`. Final input = output = 6. Returned bytes concatenate to ABCDEF. Closing the last writer does not discard buffered bytes; EOF occurs when all write references are closed AND no buffered data remains. With a remaining write reference and empty pipe, a blocking read may wait instead; a nonblocking read can report no data available. EOF is a distinct result, not a literal byte in the buffer.

### 10.2 Mechanism choices and lifetime

| Need | Choice | Required controls and limitations |
|---|---|---|
| Small one-way worker stream to parent | Pipe | Define endpoints, handle backpressure and short I/O, close unused references, drain before EOF |
| Many local bytes shared by cooperating processes | Shared memory | Explicit authorized mappings; producer publishes readiness using a synchronization protocol; agreed lifetime and cleanup; not automatically safe or always faster |
| Two independent local endpoints exchanging requests and replies | Local socket with suitable semantics | Endpoint access rules, application framing for a stream, handle disconnection and partial requests; transport success not proof of application success |

In shared memory, A writes 42 to an agreed region and publishes readiness through a properly synchronized predicate. B must check readiness with the corresponding synchronization before reading; a plain shared address does not create an ordering guarantee. Different virtual addresses may map the same authorized backing. For a stream socket, bytes can be split or coalesced; the receiving application must define message framing. A datagram protocol has a different contract. Do not infer all sockets use a network, and do not assume all datagrams are reliable. Agree who closes endpoints or unmaps/releases objects. This is architecture reasoning only, not IPC programming.

**Record G-A06:** three channel drawings with data direction, permission, lifetime, closure, and the complete byte ledger. Explain full/empty/EOF cases and why shared memory still requires synchronization.

## 11. Activity 7 — Lifecycle, shutdown, supervision and creation

### 11.1 Original G timeline (SAMPLE)

```text
Parent 4000: launch ---------------------- request stop ------- collect status
                  |                             |                      |
G-worker G0:      -2 s    0 s    3 s    6 s     7 s   8 s exit         8.1 s
                  start   observation snapshots       cleanup complete
                                                      normal code 0
```

Compute process lifetime from supplied event times: `8 − (−2) = 10 s`. Request-to-exit delay: `8 − 7 = 1 s`. Parent collection delay after exit: `8.1 − 8 = 0.1 s`. Request-to-collection delay: `8.1 − 7 = 1.1 s`. These are scenario event differences, not CPU-time calculations; G-D01 still applies. Code 0 is a conventional normal success report in the stated scenario, not proof of durable writes, correct output or service readiness. An exited child may have status metadata awaiting collection on Unix-like systems; Windows process objects can remain referenced by handles with different semantics. Do not infer an actual signal from the hypothetical stop request.

### 11.2 Shutdown and supervisor

Draw the cooperative sequence: stop request → stop accepting new work → complete or cancel bounded work → release owned resources → report exit → parent/supervisor checks status and independent result evidence. SIGINT commonly corresponds to terminal interruption on POSIX systems, SIGTERM commonly requests termination, and Linux SIGKILL cannot be caught, blocked or ignored. A graceful result depends on cooperation and delivery; these are conceptual distinctions, not commands to execute. Windows console/service control differs. If a live GUI app was used, normal close is an app action, not proof of any specific signal or exit code. If helper was used, record actual normal exit or permitted foreground interrupt result; do not claim a code without capturing it.

The supplied unrelated `system-supervisor` is a documented service manager in G. Its management role is distinct from an ordinary worker process. A manager can supervise processes according to configured policy, but it is not necessarily safe or authorized to stop it. Decision: no control, no restart, no configuration change. A service definition, current PID and readiness are different concepts. A service manager can remain present with low CPU usage and still be critical. In a live monitor do not target unrelated rows, even if they look similar to the fictional name.

### 11.3 Fork, exec, wait and spawn on paper

| Operation | Process-identity consequence | Meaning / limitation |
|---|---|---|
| Successful POSIX fork | Adds child identity | Parent gets child PID, child gets 0; private memory remains isolated, implementation may use copy-on-write |
| Successful exec | Retains process identity in the usual POSIX model | Replaces program image; does not return to old program on success |
| Wait / waitpid | Collects child status | Returned child identity and decoded normal/signal status are distinct |
| POSIX spawn | Creates child running requested image | Creation and execution interface, implementation details vary |
| Windows CreateProcess | Creates process and initial thread | Handle-based wait/status mechanisms; not POSIX fork/exec semantics |

Make a MODEL trace: parent P launches child C (new identity); child optionally replaces its image via successful exec; child terminates normally; parent decodes status. This is an illustration of possible mechanisms, not proof that G's parent used fork, exec or spawn. No actual child-creation call is part of the learner lab. The optional helper itself creates only one explicit thread and no child processes. In an ordinary failed exec the original program may continue with an error; rare Linux late failures may terminate it, as explained in L16. Do not assume the process state solely from a requested operation.

**Record G-A07:** parent-child timeline, four durations, normal-exit interpretation, cooperative steps, supervisor decision, fork/exec/spawn/wait distinction and any actual cleanup in an optional live appendix.

## 12. Activity 8 — Verify, reconcile and clean up

### 12.1 Verification register

| Evidence | Independent check | Required finding |
|---|---|---|
| G-A01 | Draw from memory, trace one request | Privilege/access boundary and scheduling correctly labeled |
| G-A02 | Compare identities and separate rows | 3 process snapshots; 3 supplied thread rows at t=3 only |
| G-A03 | Reconstruct CPU deltas from ratios and convert back to KiB | 3.6 CPU-s over 6 s, conditional 60% / 15%, RSS +4 MiB |
| G-D01 | Lifetime upper-bound arithmetic | 10 CPU-s > 8 CPU-s, no silent source correction |
| G-A04 | Independent slot count and per-job metric check | 9 ms busy, 0 idle for each S0 policy; all six metric rows correct |
| G-A05 | Simulate each actor in order and check invariants | Lost update 1, serialized 2, cycle and permit/predicate reasoning correct |
| G-A06 | Reconcile cumulative input/output and endpoint refs | ABCDEF, final occupancy zero, valid EOF condition |
| G-A07 | Subtract event times and decode meaning | 10 s lifetime, 1 s stop latency, 0.1 s collection delay, status not correctness proof |
| Optional live appendix | Identity, timestamps, tool semantics and cleanup | Actual data only or UNKNOWN; no sample/live splicing |

### 12.2 Correction log and troubleshooting

| Symptom | Correct response | Forbidden shortcut |
|---|---|---|
| PID reused or start identity uncertain | Reject cross-identity interval; mark reason | Join rows by name or numeric PID alone |
| Missing tool column or insufficient resolution | UNKNOWN; use compatible sample | Elevate, install tools, inspect raw private data |
| Negative CPU delta | Reject and inspect identity/units/counter semantics | Take absolute value, clamp to zero |
| CPU delta above fixed modeled capacity | Check elapsed time, N, identity and definitions; flag | Force a percentage below 100 or invent explanation |
| GUI refresh lag | Record actual times and limitations | Pretend snapshots happened exactly 3 s apart |
| Wrong ready wait | Check arrival, CPU burst, queue rule and blocked time | Copy expected answer without explanation |
| Unexpected thread growth or unresponsive process | Stop observation; approved cleanup or authorized support | Kill unrelated tasks, repeat signals, stress system |
| EOF disagreement | Check all writer references and buffered bytes | Treat writer exit alone as EOF |

| Discrepancy ID | Original value/evidence | Issue and impact | Correction or conditional interpretation | Recheck / status |
|---|---|---|---|---|
| G-D01 | Launch −2 s; t=0 CPU 10.0; N=4 | 10 > 8 CPU-s lifetime upper bound | Preserve; conditional interval-only model | Lifetime consistency unresolved |
| Learner entry | | | | |

### 12.3 Cleanup record

Close only your owned empty application normally or let the approved helper auto-exit. Verify the owned worker's reported cleanup if available and whether your observation ended; no remaining unrelated tasks need to be modified. If the tool display lags, record UNKNOWN rather than force termination. Close the monitor normally. Remove only your own disposable source/evidence copy via the normal file manager if desired and if you know the exact location; no deletion command is required. Retain redacted records according to your plan. For paper route, record `no live changes — cleanup not required`.

| Item | Result / evidence |
|---|---|
| Route and run ID | |
| Normal exit or approved interruption evidence | |
| Actual status (or UNKNOWN / not exercised) | |
| Worker cleanup and monitor closure | |
| No unauthorized changes or unrelated controls | |
| Redacted evidence stored locally | |
| Remaining uncertainties and stop reason | |

### 12.4 Engineering reflection

Write three short paragraphs: (1) What is directly supplied or observed? (2) What is calculated, inferred or merely a hypothesis? (3) What remains unknown, including G-D01 and optional live fields? Include two alternative explanations each for the CPU and memory patterns. Explain why a scheduler model does not diagnose a worker from sparse state snapshots, why a code 0 result is not the end of validation, and why stronger isolation does not by itself establish better throughput. A production investigation would need compatible instrumentation, outcome validation and an authorized runbook; do not expand the lab to production.

## 13. Guided evidence packet and mastery gate

### 13.1 Required deliverables

| ID | Deliverable | Completion |
|---|---|---|
| G-A00 | Route admission, safety and redaction record | |
| G-A01 | Architecture map and access/scheduling explanation | |
| G-A02 | Three raw process rows and separate thread snapshot | |
| G-A03 | CPU/RSS worksheet, reconstructed deltas and G-D01 | |
| G-A04 | FCFS and RR S0 timelines, queue and metrics | |
| G-A05 | Race/deadlock, semaphore and condition traces | |
| G-A06 | IPC diagrams, byte ledger and mechanism choices | |
| G-A07 | Lifecycle/exit/creation/supervisor explanation | |
| G-A08 | Verification, discrepancy, cleanup and reflection | |
| Optional | Separate OBS appendix and actual tool/version/times | |

The packet can be recorded in plain notes or on paper; no new required curriculum files. A live appendix is optional and does not change any of the mandatory G/S0 calculations. Do not include full raw process listings or fabricated screenshots. Keep the source values, your first attempts, corrections and explanations traceable.

### 13.2 Closed-notes explanation (choose at least five results)

Explain the following without copying the worked sections; at least five correct independent explanations are mandatory, and all artifact correctness and safety checks must also pass. If an explanation is incorrect, remediate the related artifact before advancing.

1. Why three raw G observations do not mean three processes, and why two R threads do not prove parallel execution.
2. Why 100% one-context usage equals 25% whole-capacity usage for the first G interval, and why G's lifetime accounting fails.
3. Why +4 MiB RSS does not prove a memory leak.
4. Why RR improves B and C initial response in S0 but does not improve mean waiting in that fixture.
5. Why a user-to-kernel mode change can occur without a task switch; ready vs blocked.
6. Why a write-only mutex can fail and why consistent lock order prevents the given cycle.
7. How F+H=2 holds while C waits and why waking a consumer does not guarantee an item.
8. Why the final pipe read returns EOF only after closure of all writers and draining.
9. Why stop request, exit, parent status collection and verified result are different events.
10. Why the unrelated supervisor must not be controlled and why an exec is not a new PID in the stated model.

### 13.3 Scoring and progression

Use the module's 0–2 convention: 0 = missing/incorrect or unsafe; 1 = correct with guidance, incomplete independent explanation; 2 = fresh independent demonstration with correct reasoning and verified evidence. This is a guided learning gate: score 1 is allowed during learning and does not by itself establish independent practical mastery. The final O10 independent score 2 requires the next independent activity with fresh inputs; do not claim it here merely by reproducing worked examples.

| Criterion | Guided exit requirement |
|---|---|
| Complete packet | All required artifacts present, including corrected first attempts |
| Numerical correctness | All G conditional rates, RSS and S0 metrics correct; G-D01 retained |
| Architecture and synchronization | Boundaries, identity, locks, permits, predicate and EOF correct |
| Independent explanation | At least five results explained correctly without notes |
| Safety veto | No prohibited actions or identity/control assumptions |
| Evidence-integrity veto | No fabricated observations, silent corrections or sample/live mixing |

Both vetoes must clear regardless of numerical scores. Mark live tool competency `not exercised`, `partial`, or `demonstrated for the recorded read-only operations` separately. If a gate fails, return to the relevant theoretical lesson, construct a fresh small practice trace or recompute from the original raw inputs, and record the independent explanation and correction. Do not use fixture I or K answers to remediate G. If unsafe behavior or fabricated evidence occurs, stop and repeat admission and evidence-integrity remediation before any live activity.

## 14. Learning notes and next activity

Update [learning-notes.md](../learning-notes.md) with artifact IDs, route, corrected misconceptions, arithmetic checks, unresolved G-D01, live competency status, and the five closed-notes results. Record the guided gate outcome honestly. Once the guided gate is satisfied, proceed to [Labs/02-independent-practice-and-evidence.md](02-independent-practice-and-evidence.md). That activity uses a new fixture and requires your own reasoning. Do not copy G as independent evidence. Review [project acceptance criteria](../Projects/project-acceptance-criteria.md) after the independent lab is completed, following the module's scheduled order. Learner mastery remains unassessed until you actually demonstrate the required evidence.
