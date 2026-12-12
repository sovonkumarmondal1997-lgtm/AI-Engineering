# 05 — Time, Monotonic Clocks, Performance Counters and Duration Measurement

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C02-Practical Python and Data Processing/`  
**Module:** `14-Standard-Library-Toolkit/`  
**Subcategory:** `SC01-Time-Numeric-and-Statistical-Utilities/`  
**Filename:** `05-time-monotonic-perf-counter-and-duration-measurement.md`  
**Design sequence:** Category 35/88 · Module 03/26 (not a learning-completion claim)  
**Teaching baseline:** Python 3.13; standard library only.  
**Suggested study budget:** 4–6 focused hours, plus independent remediation. This is an estimate, not a deadline.

## 1. Purpose, prerequisites and learning outcomes

A backend receives a request, a data pipeline processes a batch, and an AI inference service responds to a prediction request. Each needs to answer two different questions: **when did this happen?** and **how long did it take?** A third question is **how much CPU time did the process actually consume?** Using the wrong clock may produce negative latency, premature timeouts, excessive retries or misleading performance results. Even mathematically correct subtraction is wrong if the readings describe different clock domains or units.

This lesson extends [datetime and timestamps](01-datetime-timezones-and-timestamps.md) into duration measurement and uses the numerical representation skills from [math, decimal and fractions](04-math-decimal-fractions-and-numerical-utilities.md). It prepares the duration-measurement component of the [module project](../Projects/01-standard-library-file-and-time-toolkit.md), and later subprocess, HTTP, production monitoring, concurrency and profiling lessons. It is not a complete benchmarking or distributed tracing course.

### 1.1 Entry diagnostic — attempt without AI

| Prerequisite | Demonstrate before starting | Revise if blocked |
|---|---|---|
| Integers, floats, subtraction, division | Convert 2,500,000 ns to milliseconds; explain why `0.1 + 0.2` is not necessarily exactly `0.3` as floats. | C01 Module 02 and lesson 14.04 |
| Functions and loops | Pass a function to another function; stop a loop after three iterations. | C01 Modules 03–04 |
| Date/time foundations | Explain an aware UTC instant and a Unix timestamp; distinguish these from a duration. | 14.01 |
| Exceptions and validation | Reject a negative integer and reject a Boolean where an integer is required. | Module 06 |
| Imports, execution and debugging | Save a script, import a standard module and run it. | Module 08 bridge, terminal basics |
| Testing | Explain expected vs observed output; run a `unittest` method. | Module 09 bridge |
| OS and CPU intuition | Describe how a process can be waiting while another process uses the CPU. | Computer Fundamentals: OS/process and CPU basics |

No advanced OOP, asynchronous programming, statistics, HTTP client, GPU programming, or external library is required. A tiny test double (an object that provides a controllable clock) is introduced only at usage level; class design belongs to Module 10. If you cannot complete a prerequisite, revisit it before attempting the guided lab.

### 1.2 Learning outcomes

By the end you should independently be able to:

- Distinguish calendar timestamps, monotonic elapsed time, performance counters and CPU time.
- Select `time.time()`, `time.monotonic()`, `time.perf_counter()`, their `_ns` variants and CPU timers for the appropriate engineering question.
- Explain the OS-to-Python clock path, clock adjustment, monotonicity, resolution, accuracy and numeric precision without conflating them.
- Calculate durations with consistent units and understand why integer nanoseconds avoid particular float precision losses, not clock error itself.
- Simulate wall-clock jumps, design an absolute deadline on a monotonic clock and test exact expiry boundaries without real waits.
- Measure a small correct function repeatedly; report units, input size, warm-up, variability and environment rather than announcing a speedup from one result.
- Explain why cooperative timeout checks are not hard cancellation, why CPU time is not latency, and why sleep is not exact scheduling.
- Independently implement, test, debug and defend a bounded timing utility; document observed evidence and limitations.

### 1.3 Learning sequence

Theory and diagrams → predict outputs → run small examples → modify one parameter → trace a deterministic clock → guided lab → independent tasks → mini-project → assessment → mastery gate. Work in that order. Do not copy the guided solution into independent assessments without first implementing your own variation.

## 2. Safe, reproducible environment

Use a private scratch directory outside the canonical project tree. Create only the temporary scripts named in this lesson in your own workspace. Use the interpreter you intend to study with; `py -3.13` is a Windows alternative where the launcher is available. There are no external dependencies, paid APIs, network calls, cloud services or administrator operations. Do not change the OS clock, NTP configuration, timezone, CPU affinity, governor or process priority. All clock adjustment scenarios are simulated values.

```bash
python --version
python -c "import sys, platform; print(sys.implementation.name); print(sys.executable); print(platform.platform())"
```

Record these values for your own evidence. Every Python block labelled E01–E11 is a standalone runnable script; the G01a/G01b/G01c blocks form a linked guided module, tests and demonstration. Terminal commands are commands, not Python source. Outputs marked expected are deterministic examples or properties, not observations from your computer.

**Lab limits:** use at most 10,000 items in a workload, five to seven timing trials, at most 100 repetitions per trial for the supplied workload, a 0.020-second requested sleep in the comparison example, and a maximum requested sleep budget of five seconds for any real guided polling exercise. The supplied guided tests use only virtual time. Stop the exercise if it unexpectedly exceeds 10 seconds; inspect the code rather than raising the limits. These are teaching constraints, not scheduler guarantees or production SLOs. No infinite polling or busy-wait loops. Use Ctrl+C in your own terminal if a script is stuck, then diagnose; an external operation might not be interruptible immediately. Remove only scratch files you created when finished. Keep raw evidence without private paths if sharing it.

## 3. First principles: a timestamp is not a duration

Imagine a station clock and a stopwatch. The station clock tells you a time on a shared civil-time scale. The stopwatch answers how much time passed while you waited. If someone corrects the station clock while you wait, reading its display twice may not reveal your true waiting duration. Neither device measures how much time your brain spent actively working.

| Term | Meaning | Example |
|---|---|---|
| Instant | A point on a time scale | 2025-01-01T00:00:00+00:00 |
| Timestamp | Representation of an instant under a specified convention | Unix seconds, UTC ISO-formatted text |
| Epoch | Reference origin for a timestamp convention | Unix epoch: 1970-01-01 UTC |
| Wall clock | System estimate of calendar time | A timestamp in an event log |
| Clock reading | A number supplied by a particular clock at observation | 10,000,000 ns from a local counter |
| Clock domain | A clock and its origin, units and progression rules | Monotonic ns on one running system |
| Elapsed duration | Difference between compatible readings | 250 ms between request start and finish |
| Monotonic | A sequence that never decreases | 10, 10, 11, 15 is monotonic |
| CPU time | Accumulated processor execution time attributed to a process or thread | CPU seconds used by a worker |
| Deadline | A cutoff in a specified clock domain | A local monotonic reading of 7,000,000,000 ns |
| Timeout budget | Allowed duration for an operation or group of operations | 2 seconds |
| Latency | Elapsed time for an individual operation under a defined boundary | Time from receiving a request to returning a response |
| Throughput | Completed units of work per elapsed time | 1,000 records / second |

A timer does not start at zero when you call a clock function. It samples a counter that already exists. Subtraction creates your measurement. For a wall timestamp the origin has meaning outside the current program; for the monotonic and performance counters their numeric origin is not a calendar date. For CPU counters, the number is not the elapsed age of the process.

```text
Wall time (calendar):  12:00:00.000     12:00:00.250
                       start            end
Monotonic counter:     91.000 s         91.250 s
                       start            end
Process CPU counter:   3.100 s          3.108 s
                       start            end

Measured elapsed time: 0.250 s = 250 ms
Measured CPU time:     0.008 s =   8 ms
```

The remaining 242 ms in this simplified example might involve waiting or other scheduling effects. Do not label it as network time without more instrumentation. For multithreaded processes the process CPU counter can accumulate work from multiple CPU cores, so CPU seconds can exceed elapsed seconds; simple subtraction is not generally a measure of idle time.

### 3.1 How time reaches your Python program

```text
Hardware oscillator / platform time source
              |
              v
OS kernel / platform timing facility
  maintains timekeeping, counter conversion and accounting
              |
              v
Python time module (CPython calls native clock APIs)
              |
              v
float seconds or integer nanoseconds
              |
              v
application: timestamp, duration, deadline, report
```

The hardware provides a changing signal or counter. The operating system maintains clocks from available sources, calibrates and converts readings, and accounts for scheduled CPU work. Python exposes portable high-level access to selected clocks. Actual implementations differ with OS, interpreter version and hardware. A clock read has overhead; an OS scheduler can interrupt your program between two reads. On Linux a read may use `clock_gettime` via a fast userspace mechanism or the OS; do not assume every read necessarily performs a kernel-mode transition. Windows and macOS use their own timing facilities. We inspect the implementation string rather than pretending that all systems behave identically.

## 4. Clock selection and API reference

### 4.1 Choose by the question, not by the number of decimal digits

```text
Need a calendar instant for another system?
  yes -> aware UTC datetime or time.time_ns() with epoch/unit contract
  no  -> need local elapsed time or timeout?
           timeout/deadline -> monotonic / monotonic_ns
           measured latency or small code timing -> perf_counter / perf_counter_ns
           CPU consumption -> process_time / process_time_ns
           current thread CPU (where supported) -> thread_time / thread_time_ns
```

| API (no arguments) | Return | Meaning / appropriate use | Important limit |
|---|---|---|---|
| `time.time()` | float seconds | System wall timestamp relative to Unix epoch | Can go backwards or jump forward; float representation can lose fine increments. |
| `time.time_ns()` | int ns | Same purpose, integer epoch ns | Not a guarantee of real-world nanosecond accuracy. |
| `time.monotonic()` | float seconds | Nondecreasing counter for local elapsed deadlines | Undefined origin; no calendar conversion. |
| `time.monotonic_ns()` | int ns | Deadline arithmetic without float spacing loss | Does not guarantee suspend-inclusive elapsed time on every platform. |
| `time.perf_counter()` | float seconds | High-resolution elapsed counter for measurement | Includes ordinary sleep; measures elapsed, not only CPU. |
| `time.perf_counter_ns()` | int ns | Same elapsed measurement with integer representation | Underlying clock and call overhead still limit measurement. |
| `time.process_time()` / `process_time_ns()` | float s / int ns | Current process's accumulated user and system CPU time | Excludes sleeping; not child-process or GPU execution time. |
| `time.thread_time()` / `thread_time_ns()` | float s / int ns | CPU time for the calling thread | Availability is platform-dependent; compare only readings of the same thread. |
| `time.get_clock_info(name)` | namespace object | Metadata about a supported clock (`time`, `monotonic`, `perf_counter`, `process_time`, `thread_time`) | Read reported properties; invalid name raises `ValueError`; an unavailable clock cannot be inspected reliably. |
| `time.sleep(secs)` | `None` | Suspend the calling thread for a requested duration in seconds | Can oversleep; not exact timing or cancellation. |

The first six APIs have no parameters. Parentheses call the function; `time.monotonic` without parentheses refers to the function object, useful when injecting a clock into your own function. `time` here is the standard library module, not `datetime.time` (a time-of-day type). Use distinctive scratch script names: avoid `time.py`, `datetime.py` and `unittest.py`. The built-in `time` module normally takes precedence over a local `time.py` in CPython, but other local module names can shadow standard-library modules or confuse tooling.

### 4.2 `monotonic()` versus `perf_counter()`

Both are elapsed-time tools. `monotonic()` communicates that a deadline must not depend on wall-clock adjustments. `perf_counter()` communicates that you want to measure a short duration with the available performance clock. In CPython 3.13 the two use the same underlying clock. That fact does not make wall time interchangeable with either; it does not guarantee identical values from two sequential calls. Continue to use matching start and end API names and their units. Keeping the intended semantic roles separate also makes code review clearer and avoids depending unnecessarily on one implementation's clock choices.

A monotonic clock need not increase on every call. Equal readings are possible. It is not a unique identifier generator. On typical CPython/Linux environments the monotonic clock can be rate-adjusted as the OS disciplines its clock; it is not stepped by changes to the civil time clock. Monotonic does not mean perfectly accurate, immune to every possible OS fault, or necessarily inclusive of machine suspension. Ordinary thread sleep is different from suspending the entire computer.

### 4.3 E01 — Run: inspect your clocks

**Goal:** Read clock metadata before trusting a measurement. Predict which clock is designed to be nondecreasing. Run in the environment from Section 2.

```python
import time

for name in ("time", "monotonic", "perf_counter", "process_time", "thread_time"):
    if not hasattr(time, name):
        print(name, "unavailable")
        continue
    try:
        info = time.get_clock_info(name)
    except (ValueError, OSError) as exc:
        print(name, type(exc).__name__)
        continue
    print(name, info.implementation, info.monotonic,
          info.adjustable, info.resolution, "seconds")

# Read actual clock values, not just metadata.
wall_s = time.time()
wall_ns = time.time_ns()
print("wall reading types:", type(wall_s).__name__, type(wall_ns).__name__)
start_s = time.monotonic()
result = sum(range(100))
elapsed_s = time.monotonic() - start_s
print("monotonic result:", result)
print("monotonic elapsed nonnegative:", elapsed_s >= 0)
```

**Expected properties:** On the target CPython 3.13 environment, `monotonic` and `perf_counter` report monotonic true and positive resolution; wall time is normally adjustable, not monotonic. Exact implementation strings and resolution values depend on platform. The additional lines should show `wall reading types: float int`, `monotonic result: 4950` and `monotonic elapsed nonnegative: True`. The two wall reads are separate observations, not an equality test across conversions. A missing thread timer is a portability finding, not a reason to invent its reading. `adjustable=False` describes resistance to discontinuous clock setting, not the absence of gradual rate corrections. `resolution` is expressed in seconds even when using the corresponding `_ns` API. A reported 1e-9 does not demonstrate that successive Python calls can distinguish every nanosecond.

**Trace:** `get_clock_info` receives a supported name; attributes describe the selected facility. It does not return a clock reading. Repeat using only the two elapsed clocks; record whether implementation strings match. Modify the name to an invalid string inside a separate try/except and observe `ValueError`.

## 5. Wall time: record when something happened

An event created at midnight UTC on January 1, 2025 has a Unix timestamp of 1,735,689,600 seconds. A Unix timestamp normally does not count leap seconds in the ordinary POSIX representation; Python's platform behavior must be considered if dealing with leap-second-sensitive systems. It is not a local timezone. Changing display timezone converts representation, not the underlying instant. Changing the system wall clock can change the timestamps produced for new events.

### 5.1 E02 — Run: use a known wall timestamp

```python
from datetime import datetime, timezone

known_epoch_s = 1_735_689_600
known_epoch_ns = known_epoch_s * 1_000_000_000
print(datetime.fromtimestamp(known_epoch_s, tz=timezone.utc).isoformat())
print(known_epoch_ns)
```

Expected output:

```text
2025-01-01T00:00:00+00:00
1735689600000000000
```

This is a fixed fixture, not today's timestamp. The timestamp originates at a known epoch. To get the current event timestamp use `time.time_ns()` or `datetime.now(timezone.utc)`. The aware datetime supplies calendar formatting; `time_ns()` preserves integer clock readings. A datetime has microsecond fields, so converting arbitrary nanosecond timestamps to datetime requires an explicit rounding or truncation policy if sub-microsecond digits matter. Never silently label a Unix millisecond timestamp as seconds; the format and unit are part of the schema.

### 5.2 Wall-clock corrections

An OS clock can be manually corrected; synchronization software can adjust its estimate gradually or in a step depending on configuration. Timezone and daylight-saving changes affect local calendar presentation; they are not intrinsically changes to the Unix epoch clock. For example, the clock may be corrected backwards while a request is running. A forward step can make a deadline expire prematurely. A backward step can extend it. For clock-step simulations use numbers, not a real clock-setting API.

### 5.3 E03 — Run: simulated backwards and forwards adjustments

```python
# One synthetic 250 ms operation; all values in milliseconds.
wall_start_ms = 100_000
mono_start_ms = 2_000
actual_ms = 250
for adjustment_ms in (-1_000, 1_000, 0):
    wall_end_ms = wall_start_ms + actual_ms + adjustment_ms
    mono_end_ms = mono_start_ms + actual_ms
    print(adjustment_ms, wall_end_ms - wall_start_ms,
          mono_end_ms - mono_start_ms)
```

Expected output (columns: wall adjustment, wall-derived elapsed, monotonic elapsed):

```text
-1000 -750 250
1000 1250 250
0 250 250
```

Dry-run the backward correction: wall end = 100000 + 250 - 1000 = 99250; subtraction produces -750 ms. The monotonic end = 2250; subtraction produces 250 ms. Negative wall-derived latency is possible even when all code executed normally. Replacing it with `abs(...)` would produce 750 ms, still wrong. Clamping a bad result to zero also hides the defect. The fix is choosing the correct clock domain in the first place.

For event-time analytics spanning machines, even UTC timestamps can be skewed due to synchronization uncertainty. Keep event and ingestion timestamps separate, plus correlation IDs, and use locally measured durations for local operations. Do not claim a total distributed ordering or exact end-to-end latency by subtracting arbitrary remote readings. Distributed clock synchronization and tracing belong to later system design and production modules.

## 6. Elapsed measurement and numerical representation

### 6.1 The two-read pattern

```text
capture start (clock A, unit U)
        |
        v
execute exactly the operation of interest
        |
        v
capture end   (clock A, unit U)
        |
        v
elapsed = end - start
        |
        v
validate result, convert units for reporting, retain raw measurement
```

Set the measurement boundary according to what the consumer cares about. Starting before parsing and ending after serialization includes both; measuring only the transformation excludes them. Neither is inherently better. A result of zero is possible for very short code when both reads fall on the same effective tick; it is not proof that the code has zero cost. Negative elapsed from a valid same-domain monotonic measurement is unexpected and should be investigated, not corrected cosmetically.

### 6.2 E04 — Run: seconds with `perf_counter`

```python
import time


def sum_squares(n):
    total = 0
    for i in range(n):
        total += i * i
    return total


start_s = time.perf_counter()
result = sum_squares(1_000)
end_s = time.perf_counter()
elapsed_s = end_s - start_s
print("result:", result)
print("elapsed seconds:", elapsed_s)
print("elapsed milliseconds:", elapsed_s * 1_000)
```

Expected first line: `result: 332833500`. The timing lines vary. Check `elapsed_s >= 0`; the millisecond value is the seconds value multiplied by 1000. The correctness oracle is the sum of the squares of integers 0 through 999: `(n-1)*n*(2*n-1)//6`, or a small independently checked sequence. Printing is outside the measured section. If measuring human-visible CLI latency instead, output serialization and write time may legitimately belong inside the boundary.

Trace for n=4: loop values 0, 1, 2, 3 accumulate totals 0, 1, 5, 14. Only after the function returns is the end reading taken. The clock's origin is irrelevant because subtraction cancels it. A CPU scheduling pause between the reads contributes to the elapsed number. Run once with n=10, then 1000, predict the results, but do not infer complexity from two noisy timing values.

### 6.3 Units and exact conversion

| Duration unit | Seconds per unit | Units per second |
|---|---:|---:|
| second (s) | 1 | 1 |
| millisecond (ms) | 0.001 | 1,000 |
| microsecond (µs or us) | 0.000001 | 1,000,000 |
| nanosecond (ns) | 0.000000001 | 1,000,000,000 |

If start = 8,000,000,000 ns and end = 8,002,500,000 ns, the difference is 2,500,000 ns. Divide by 1,000 for 2,500 µs, by 1,000,000 for 2.5 ms, by 1,000,000,000 for 0.0025 s. Do not multiply when converting nanoseconds to larger units. Subtract before converting large readings to floats; the small difference preserves more information. `_ns` APIs return integer readings directly; `int(time.time()*1e9)` cannot recover low-order information already rounded out of the float.

### 6.4 E05 — Run: integer elapsed and display conversion

```python
start_ns = 8_000_000_000
end_ns = 8_002_500_000
elapsed_ns = end_ns - start_ns
print(elapsed_ns, "ns")
print(f"{elapsed_ns / 1_000:.1f} us")
print(f"{elapsed_ns / 1_000_000:.3f} ms")
print(f"{elapsed_ns / 1_000_000_000:.6f} s")
```

Expected output:

```text
2500000 ns
2500.0 us
2.500 ms
0.002500 s
```

An integer `elapsed_ns` is your measurement representation; formatting the result to three decimals is for human readability and does not improve its accuracy. In machine-readable reports prefer explicit field names such as `elapsed_ns`. For other programming languages check integer range and JSON number handling; JavaScript numbers cannot exactly represent every integer above 2**53 - 1. A decimal-string epoch ns field may be necessary by contract. Small bounded duration ns fields often fit the safe range; document the maximum and unit. Avoid silently interchanging integer milliseconds, seconds and nanoseconds.

### 6.5 Resolution, precision, accuracy, overhead and repeatability

These are different concepts:

| Concept | Question | Illustration (not a measurement) |
|---|---|---|
| Unit | In what scale is the value represented? | ns |
| Representation precision | How finely can this numerical type distinguish values at the present magnitude? | Integer steps of 1 ns; binary float spacing varies with magnitude. |
| Clock resolution | How fine a distinction does the clock provide? | A nominal 1 microsecond clock increment. |
| Accuracy | How close is the reading or interval to the physical/reference time? | A measured 100 ms interval could differ from a calibrated reference. |
| Read overhead | How much work does accessing the timer add? | Native clock access, Python call, arithmetic. |
| Repeatability | How similar are repeated measurements under controlled conditions? | Five measurements may still differ. |

A device could report an integer like 1700000000000000000 ns even if its clock updates at microsecond granularity. All reported lower digits are not independently meaningful. Accuracy requires calibration against an appropriate reference, not merely printing more digits. The actual granularity observed by Python depends on hardware, platform APIs, scheduling, read overhead and numeric representation. `get_clock_info().resolution` is reported metadata, not a measured worst-case uncertainty bound.

### 6.6 E06 — Run: floating-point spacing at a large timestamp

```python
import math

# Fixed synthetic readings, separated by exactly one ns.
a_ns = 1_700_000_000_000_000_000
b_ns = a_ns + 1
print("integer delta:", b_ns - a_ns)
a_s = a_ns / 1_000_000_000
b_s = b_ns / 1_000_000_000
print("same float:", a_s == b_s)
print("float delta:", b_s - a_s)
print(f"float spacing: {math.ulp(a_s) * 1_000_000_000:.3f} ns")
```

Expected on ordinary binary64 CPython:

```text
integer delta: 1
same float: True
float delta: 0.0
float spacing: 238.419 ns
```

A binary64 float has 53 bits of significand precision including its implicit leading bit. Around 1.7 billion seconds (between 2**30 and 2**31), spacing is 2**(30-52) seconds = 2**-22 s, approximately 238.419 ns. Therefore a one-nanosecond difference can disappear during conversion. This demonstrates representation loss with exact synthetic integers, not the resolution of the OS clock. The earlier numeric lesson explains `math.ulp()` in detail. Integer nanosecond differences avoid that particular loss, but cannot make an inaccurate clock accurate or eliminate quantization at acquisition.

### 6.7 E07 — Run: observe read-to-read variation without a busy wait

```python
import time

samples_ns = []
for _ in range(100):
    before_ns = time.perf_counter_ns()
    after_ns = time.perf_counter_ns()
    samples_ns.append(after_ns - before_ns)
positive = [value for value in samples_ns if value > 0]
print("samples:", len(samples_ns))
print("nonnegative:", all(value >= 0 for value in samples_ns))
print("minimum positive delta ns:", min(positive) if positive else None)
print("reported resolution s:", time.get_clock_info("perf_counter").resolution)
```

Expected properties: 100 samples; nonnegative true on the intended platform; other values vary. The minimum positive difference includes the clock's granularity, the Python call overhead and effects of the execution environment; it is not an isolated measurement of either clock resolution or overhead. Do not subtract this minimum mechanically from every future measurement. For very short work, batch repeated operations, then divide by the number of operations, keeping the batch boundary explicit.

## 7. Elapsed time versus CPU time and sleep

### 7.1 Why waiting costs latency but not much CPU

While a process waits for disk, network or a timer, the OS can schedule another runnable task. That waiting interval contributes to service latency. Process CPU time accounts for execution attributed to that process in user and kernel modes, not all time on a clock. CPU accounting is itself platform-dependent in granularity. The current process's clock does not automatically count work done by child processes, remote systems, or GPUs. A multithreaded process can accumulate several CPU seconds within one elapsed second if it executes concurrently on different cores.

A sleep request suspends the calling thread. It is not a precise trigger, a guaranteed upper time bound, or a mechanism that prevents all other threads from working. The scheduler may resume the thread late. A signal handler raising an exception can interrupt the sleep. `sleep(0)` is not a portable synonym for a no-op. Use `pass` for no work; use a higher-level wait primitive in the later concurrency module when waiting for synchronization rather than constantly polling.

### 7.2 E08 — Run: CPU-bound work versus ordinary waiting

```python
import time


def work():
    return sum(i * i for i in range(10_000))


for label, action in (("work", work), ("sleep", lambda: time.sleep(0.020))):
    elapsed_start = time.perf_counter_ns()
    cpu_start = time.process_time_ns()
    result = action()
    cpu_end = time.process_time_ns()
    elapsed_end = time.perf_counter_ns()
    print(label, "result:", result)
    print("elapsed ns:", elapsed_end - elapsed_start)
    print("process CPU ns:", cpu_end - cpu_start)
```

Expected: work result `333283335000`; sleep result `None`. Elapsed and CPU measurements should be nonnegative. The sleep usually takes at least about 20 ms on an uninterrupted run and consumes much less process CPU time in a simple single-threaded lab. Do not turn a CPU/elapsed ratio or exact 20 ms value into a portable pass/fail assertion. Note the slightly different sampling boundaries: elapsed surrounds both CPU reads. This is an observation, not precise idle-time accounting or a performance comparison between equivalent workloads.

To distinguish individual thread CPU time, use `time.thread_time_ns()` where supported, taking both readings within the same thread. It is useful when observing one worker in a process with several threads. Avoid treating it as the elapsed time of an asynchronous task; tasks can share a thread. Thread scheduling, asynchronous timing and profiling are later curriculum topics.

## 8. Timeout and deadline design

A timeout budget is a duration, not an absolute date. If a request has two seconds to finish all of its steps, giving each step a new two-second budget is not equivalent to a single two-second deadline. Instead, sample a monotonic clock once at the start and calculate a cutoff:

```text
budget_ns   = allowed duration in nanoseconds
start_ns    = monotonic_ns()
deadline_ns = start_ns + budget_ns
remaining_ns(now) = max(0, deadline_ns - now)
expired(now)      = now >= deadline_ns
```

The cutoff is exclusive in this lesson: success must be observed strictly before the deadline. Equality means expired. A different business rule could accept equality, but must be stated and tested consistently. Use the same clock and unit throughout. Never create a monotonic deadline on one host and compare it to the monotonic clock on a different host. An in-memory monotonic cutoff is not a durable absolute expiry across reboots. For durable expiry, persist a UTC wall instant under an explicit clock-skew policy; when processing locally derive the remaining budget and establish a new local monotonic deadline. Do not assume this projection follows later wall-clock corrections; decide whether the policy needs re-evaluation.

### 8.1 E09 — Run: one budget across multiple steps

```python
start_ns = 5_000_000_000
budget_ns = 2_000_000_000
deadline_ns = start_ns + budget_ns
for now_ns in (5_000_000_000, 5_600_000_000, 6_900_000_000,
               7_000_000_000, 7_100_000_000):
    remaining_ns = max(0, deadline_ns - now_ns)
    print(now_ns, remaining_ns, now_ns >= deadline_ns)
```

Expected output:

```text
5000000000 2000000000 False
5600000000 1400000000 False
6900000000 100000000 False
7000000000 0 True
7100000000 0 True
```

After the first 600 ms, 1.4 seconds remain. After another 1.3 seconds, 100 ms remain. Passing the original budget again would violate the single-budget contract. At the boundary the remaining value is zero; after the boundary it stays zero, rather than becoming a negative sleep duration.

### 8.2 Cooperative deadlines are not hard cancellation

```text
validate budget, attempt cap and interval
   -> observe clock
   -> expired? yes: return deadline
   -> attempt cap reached? yes: return attempt_limit
   -> call a quick readiness check
   -> observe clock again
   -> expired? yes: return deadline (even if check returned ready)
   -> ready? yes: return ready
   -> attempts exhausted? yes: return attempt_limit
   -> sleep for min(interval, remaining)
   -> repeat
```

Notice the second check after the work. A check could finish after the deadline and falsely report success if you only test before it. Also check again after sleeping, since a requested wait can overshoot. A synchronous callback cannot be forcibly interrupted by this loop: it must return or raise before control reaches the next clock read. The same issue exists for a slow sleeper. Even a small gap between the pre-check and the invocation could allow the OS to preempt the process. Thus the contract concerns observed times and cooperative work, not a strict real-time guarantee or prevention of all post-cutoff side effects. The real application must provide bounded I/O, operation-specific timeouts and cancellation facilities as applicable. HTTP clients and subprocesses have their own timeout contracts, which may be per phase rather than end-to-end. Those are covered in later lessons.

Use a second termination condition (attempt cap) to bound iterations when a fake clock is stopped or intervals are short. Avoid tight loops that consume CPU. A failed readiness check here means a normal `False` value, not a network exception, and is safe to repeat only for a read-only or otherwise explicitly repeatable check. Do not blindly retry mutations or exceptions. A general retry architecture is outside this lesson.

### 8.3 E10 — Run: dual-clock event record

```python
import json
import time

started_at_unix_ns = time.time_ns()
start_ns = time.perf_counter_ns()
record_count = len(["a", "b", "c"])
elapsed_ns = time.perf_counter_ns() - start_ns
record = {
    "schema_version": 1,
    "started_at_unix_ns": str(started_at_unix_ns),
    "elapsed_ns": elapsed_ns,
    "record_count": record_count,
}
print(json.dumps(record, sort_keys=True, allow_nan=False))
```

Expected property: JSON object with schema version 1, a decimal string representing the system's Unix timestamp in ns, a nonnegative integer elapsed duration in ns, and count 3. The timestamp is captured immediately before the measured section, not simultaneously with its monotonic start. The fields serve separate consumers: dashboards may group events by the timestamp; performance analysis uses the elapsed duration. Do not reconstruct the end instant by interpreting a performance counter as Unix seconds. The difference between wall and elapsed clock rates and corrections means that adding elapsed to the initial wall instant is only an estimate of end wall time. Capture an independent end timestamp if you need one.

## 9. Foundational benchmarking and measurement methodology

A **benchmark** is a defined experiment that runs work under recorded conditions and reports performance. A **profile** attributes cost to parts of a program; a single elapsed duration tells you how long a boundary took but not which function, allocation, I/O wait or bottleneck caused it. Module 21 owns profiling, memory instrumentation and rigorous optimization workflows. Here we learn how not to misuse the timer.

### 9.1 A measurement protocol

1. Define the question: e.g. time per call to sum 1,000 squares, not "is Python fast?".
2. Define correctness first using an independent expected result. Faster wrong code is not an optimization.
3. Fix the workload and inputs. Record whether setup, allocation, warm-up, garbage collection, I/O and output are included.
4. Use the same timer, environment and measured boundary for every trial. Warm up deliberately if the question concerns warmed execution; record this and do not silently discard a cold-start requirement.
5. Repeat bounded trials. Batch small operations so the measured interval is not dominated by two clock reads; remember the loop and function call overhead remain part of the boundary.
6. Keep raw trial durations. Summarize the minimum, maximum and a simple middle value for a small odd-sized sample. These describe observations, not confidence intervals or production percentiles.
7. Verify outputs and report environment, input size, units, repetitions, variability and limitations. Compare under comparable conditions, with more rigorous experiments before declaring an optimization.

### 9.2 E11 — Run: repeated measurement of a fixed function

```python
import json
import platform
import sys
import time


def sum_squares(n):
    return sum(i * i for i in range(n))


n = 1_000
calls_per_trial = 100
trials = 5
expected = (n - 1) * n * (2 * n - 1) // 6
for _ in range(3):
    if sum_squares(n) != expected:
        raise RuntimeError("warm-up result incorrect")
raw_ns = []
for _ in range(trials):
    checksum = 0
    start_ns = time.perf_counter_ns()
    for _ in range(calls_per_trial):
        checksum += sum_squares(n)
    elapsed_ns = time.perf_counter_ns() - start_ns
    if checksum != expected * calls_per_trial or elapsed_ns < 0:
        raise RuntimeError("invalid measurement")
    raw_ns.append(elapsed_ns)
ordered = sorted(raw_ns)
report = {
    "python": platform.python_version(),
    "implementation": sys.implementation.name,
    "platform": platform.system(),
    "clock": "perf_counter_ns",
    "clock_implementation": time.get_clock_info("perf_counter").implementation,
    "clock_resolution_s": time.get_clock_info("perf_counter").resolution,
    "input_n": n,
    "warmup_calls": 3,
    "calls_per_trial": calls_per_trial,
    "trials": trials,
    "trial_elapsed_ns": raw_ns,
    "min_ns_per_call": ordered[0] / calls_per_trial,
    "middle_ns_per_call": ordered[trials // 2] / calls_per_trial,
    "max_ns_per_call": ordered[-1] / calls_per_trial,
    "boundary": "function calls plus loop and checksum accumulation",
    "expected_result": expected,
}
print(json.dumps(report, indent=2, allow_nan=False))
```

Expected: five nonnegative integer trial durations, input 1000, 100 calls per trial, three warm-up calls and expected result 332833500; `min_ns_per_call <= middle_ns_per_call <= max_ns_per_call`. No fixed performance value is expected. Inspect raw durations rather than hiding outliers. The checksum is a useful but incomplete oracle (offsetting wrong values could cancel); a separate test of individual outputs is necessary. The function is pure and deterministic; three warm-up results are checked individually. The report excludes printing and report construction from the measured boundary but includes the checksum addition and loop. Do not label it as a measurement of just the inner arithmetic.

**Worked synthetic illustration:** five batch durations in ns = 2,900,000; 3,000,000; 4,100,000; 2,800,000; 3,100,000. At 100 calls/trial, sorted per-call average values are 28,000; 29,000; 30,000; 31,000; 41,000 ns. Middle = 30,000 ns = 30 µs; range = 13,000 ns. These are per-batch averages, not five individual-call latency measurements. They do not establish p95 latency for a service. The report from your run is real evidence, whereas this five-value fixture is for arithmetic practice.

**Guided variations:** change n to 100, then 5000, keeping a recorded fixed trial count and correct result. Repeat the original case once. Ask what differences might come from input size vs background load. Do not infer formal asymptotic complexity from this alone; reasoning about the loop gives linear work in n under a bounded-integer cost model, and larger integer arithmetic has its own cost. Compare only equivalent workloads.

### 9.3 `timeit` awareness — a useful alternative for tiny code

The standard library `timeit` automates repeated executions of a small statement or callable. `timeit.timeit(stmt, setup, number=N)` returns a total duration in seconds by default; `timeit.repeat(..., repeat=R, number=N)` returns R totals. It uses `perf_counter` by default; `Timer(..., timer=time.perf_counter_ns)` changes the unit to integer ns, so label results accordingly. Setup runs outside the measured body for each timing run. By default `timeit` temporarily disables the cyclic garbage collector for the timing run (and re-enables it afterwards if it was enabled before the run); ordinary reference counting in CPython still occurs. Do not deliberately alter GC state in the timed code. If allocation and GC pauses are relevant, record that policy and enable GC intentionally in setup rather than presenting the result as end-to-end service latency.

Run a bounded command in your scratch terminal (constant instructor-written code only; do not pass untrusted code strings to `timeit`):

```bash
python -m timeit -n 100 -r 5 "sum(i*i for i in range(1000))"
```

The CLI will report repeated timings and a best-per-loop summary with selected units. Exact timing depends on environment. A best observation can help estimate a less-interfered-with run of a tiny snippet; it is not evidence of typical or worst-case latency. The manual E11 report retains all trials. For fairness, use the same setup and GC policy, compare output correctness, and avoid repeatedly timing an operation whose input is mutated across iterations. Automatic loop calibration may take more work than desired, so specify small `-n` and `-r` here. More sophisticated tools, GC effects, CPU affinity, cache effects, cross-machine comparisons, statistical inference and profilers belong to later modules.

## 10. Guided practical coding — a bounded readiness poller

### 10.1 G01: problem, contract and learning goals

**Associated lesson:** 14.05. **Difficulty:** intermediate. **Prerequisites:** Sections 3–9, functions, loops, explicit validation, simple `unittest` use. **Tools:** Python 3.13, `time` and `unittest`. **Purpose:** Build and verify a reusable local cooperative deadline utility with controlled time, rather than a real network poller. This lab is intentionally not a production retry framework.

A synthetic service reports whether a local operation is ready. Wait until it is ready, the total elapsed budget is exhausted, or the number of allowed checks is exhausted. Use a local monotonic integer ns deadline. Do not wait in real time to test the logic. Use a controllable clock and sleeper so tests can advance virtual time precisely and reproduce edge cases. The real default sleeper receives ns in an adapter and converts to seconds for Python's sleep.

| Input | Contract |
|---|---|
| `check` | Callable with no arguments; returns exactly `True` or `False`; quick, read-only/repeatable; does not block indefinitely. Exceptions propagate. |
| `budget_ns` | Exact Python int (not bool), 0–5,000,000,000 inclusive. |
| `interval_ns` | Exact int, 1–5,000,000,000 inclusive. |
| `max_attempts` | Exact int, 1–100 inclusive. |
| `clock` | Callable returning exact integer ns in one nondecreasing clock domain; any origin, including negative synthetic origin, permitted. |
| `sleep_ns` | Callable accepting a nonnegative integer ns request; real default uses `time.sleep(ns / 1e9)`; fake may advance virtual time. Return value ignored. Exceptions propagate. |

**Output contract:** dict with exactly `status` (one of `ready`, `deadline`, `attempt_limit`), `attempts` (number of completed check invocations on normal return), `elapsed_ns` (last observed reading minus start). `ready` requires observation strictly before deadline, and `deadline` takes priority over a simultaneous ready result or exhausted attempt cap. A zero budget returns deadline with zero checks. `attempt_limit` is returned only if still before the deadline after the final unsuccessful check. No final wait after the cap. `elapsed_ns` can exceed the budget when a check or sleep overruns. Invalid configuration raises `TypeError` for wrong types and `ValueError` for out-of-range values before invoking dependencies. A regressing clock raises `RuntimeError`, and an invalid clock or check result type raises `TypeError`. Unexpected callback exceptions are not converted to success or silently retried. Time reads themselves can fail; those errors propagate too.

**Non-functional constraints:** no I/O beyond a scratch script, no real service, no secrets or system changes; only a maximum of 100 readiness checks; no promise that an arbitrary callback returns before the deadline. If each real sleep advances the measured clock by at least its requested ns, aggregate requested sleep cannot exceed the nominal budget; this is a conditional arithmetic bound, not a platform guarantee. Measured elapsed can exceed the budget, and arbitrary injected callbacks need their own guarantees. With broken injected clocks the attempt cap still bounds the number of calls and requested sleep sum by `(max_attempts-1)*min(interval_ns,budget_ns)`; do not use a fake that does real sleeping without advancing its clock. In this lab only the trusted, bounded default sleep may wait; fake sleeps never wait. Stop if real runs exceed the safety budget.

### 10.2 Design and dry-run before coding

Separate policy from effects: validation and decision flow in `poll_until_ready`; clock and sleeper are passed as dependencies, and readiness logic is supplied by the caller. This makes tests deterministic without replacing global clock functions or changing the system clock. This is a small example of dependency injection: a function receives a collaborator instead of always creating it internally. Default arguments provide real behavior in a normal run; tests override them. There is no need for a framework.

| Observation (virtual ns; origin 100) | Decision |
|---|---|
| Start 100, budget 10, deadline 110, interval 4 | Initial observation before cutoff; call check. |
| Check 1 false, observation 100 | Sleep min(4, 10) = 4. |
| Observation 104, check 2 false, observation 104 | Sleep min(4, 6) = 4. |
| Observation 108, check 3 true, observation 108 | Return ready, attempts 3, elapsed 8. |
| Alternate: check 3 false at 108 | Sleep min(4, 2) = 2; at 110 expire, no check 4. |
| Alternate: check 3 true but completes at 110 | Deadline wins; attempts 3, elapsed 10. |

Predict outcomes for zero budget, a sleeper that overshoots, a stopped clock, a check returning `1` instead of `True`, a callback raising an error and a negative fake-clock origin. Draw the loop state transitions on paper. Notice that you never calculate a calendar date from the clock.

### 10.3 G01a — Run: guided module implementation

Save the following block as `timing_lab.py` in your scratch directory. Do not name it `time.py`. Read each function before copying it. All names ending `_ns` are integer nanoseconds, not float seconds.

```python
import time

MAX_BUDGET_NS = 5_000_000_000
MAX_ATTEMPTS = 100


def _bounded_int(name, value, minimum, maximum):
    if type(value) is not int:
        raise TypeError(f"{name} must be an integer")
    if not minimum <= value <= maximum:
        raise ValueError(f"{name} is outside the allowed range")


def sleep_for_ns(duration_ns):
    _bounded_int("duration_ns", duration_ns, 0, MAX_BUDGET_NS)
    time.sleep(duration_ns / 1_000_000_000)


def _read_clock(clock, previous=None):
    now = clock()
    if type(now) is not int:
        raise TypeError("clock must return integer nanoseconds")
    if previous is not None and now < previous:
        raise RuntimeError("clock moved backwards")
    return now


def poll_until_ready(check, *, budget_ns, interval_ns, max_attempts=10,
                     clock=time.monotonic_ns, sleep_ns=sleep_for_ns):
    """Observe readiness before a local monotonic deadline; no hard cancellation."""
    _bounded_int("budget_ns", budget_ns, 0, MAX_BUDGET_NS)
    _bounded_int("interval_ns", interval_ns, 1, MAX_BUDGET_NS)
    _bounded_int("max_attempts", max_attempts, 1, MAX_ATTEMPTS)
    for name, dependency in (("check", check), ("clock", clock),
                             ("sleep_ns", sleep_ns)):
        if not callable(dependency):
            raise TypeError(f"{name} must be callable")

    start = _read_clock(clock)
    now = start
    deadline = start + budget_ns
    attempts = 0

    def result(status):
        return {"status": status, "attempts": attempts,
                "elapsed_ns": now - start}

    while True:
        if now >= deadline:
            return result("deadline")
        if attempts >= max_attempts:
            return result("attempt_limit")

        ready = check()
        attempts += 1
        if type(ready) is not bool:
            raise TypeError("check must return bool")
        now = _read_clock(clock, now)
        if now >= deadline:
            return result("deadline")
        if ready:
            return result("ready")
        if attempts >= max_attempts:
            return result("attempt_limit")

        remaining_ns = deadline - now
        sleep_ns(min(interval_ns, remaining_ns))
        now = _read_clock(clock, now)
```

**Walkthrough:** `_bounded_int` deliberately rejects Boolean input because `bool` is a subclass of `int`. No assert is used for an external configuration requirement; `python -O` must not change validation. `_read_clock` checks the fake's output contract without assuming its origin. A closure (`result`) reads the current local values at return time; see Module 04 on closures. The `*` in the signature makes the remaining parameters keyword-only; the caller must label units and dependencies. `while True` is safe only under the stated contract: each successful check increments attempts and the number is bounded, or a return/exception occurs. Do not accept an infinite or blocking callback. The extra clock read following sleep ensures overshoot is detected before beginning another check. A clock read and a check are separate operations, not an atomic real-time scheduling primitive. On successful return, raw monotonic readings are not exposed as calendar timestamps.

This function does not acquire or own external resources. The callback is responsible for cleaning up any resources it acquires, using Module 06 patterns. Errors propagate to the owner; there is no general catch-all. The function does not need a `finally` just to release nothing. If a future version records failure latency, ensure instrumentation itself does not mask the original error; define ownership at the call boundary. Never automatically repeat a callback merely because it raised an exception.

### 10.4 G01b — Run: deterministic automated verification

Save the following as `test_timing_lab.py` next to `timing_lab.py` in the scratch workspace. A class below is simply a test fixture with a current reading and a list of requested sleeps; you do not need advanced class design. `unittest.TestCase` methods compare actual results with expected results and verify exceptions; their checks remain active under `python -O`. The test double simulates only time; the real deadline arithmetic and validation execute unchanged. Do not mock `poll_until_ready` itself.

```python
import unittest
from timing_lab import poll_until_ready


class FakeClock:
    def __init__(self, start=100, overshoot=0, frozen=False):
        self.now = start
        self.overshoot = overshoot
        self.frozen = frozen
        self.sleeps = []

    def read(self):
        return self.now

    def sleep(self, ns):
        self.sleeps.append(ns)
        if not self.frozen:
            self.now += ns + self.overshoot


class PollTests(unittest.TestCase):
    def run_poll(self, fake, check, budget=10, interval=4, attempts=10):
        return poll_until_ready(check, budget_ns=budget,
                                interval_ns=interval, max_attempts=attempts,
                                clock=fake.read, sleep_ns=fake.sleep)

    def test_ready_first(self):
        fake = FakeClock()
        self.assertEqual(self.run_poll(fake, lambda: True),
                         {"status": "ready", "attempts": 1, "elapsed_ns": 0})
        self.assertEqual(fake.sleeps, [])

    def test_ready_after_two_waits(self):
        fake = FakeClock()
        values = iter([False, False, True])
        self.assertEqual(self.run_poll(fake, lambda: next(values)),
                         {"status": "ready", "attempts": 3, "elapsed_ns": 8})
        self.assertEqual(fake.sleeps, [4, 4])

    def test_deadline_clamps_last_sleep(self):
        fake = FakeClock()
        self.assertEqual(self.run_poll(fake, lambda: False),
                         {"status": "deadline", "attempts": 3, "elapsed_ns": 10})
        self.assertEqual(fake.sleeps, [4, 4, 2])

    def test_zero_budget_does_not_invoke_check(self):
        fake = FakeClock()
        def forbidden():
            self.fail("check must not run at zero budget")
        self.assertEqual(self.run_poll(fake, forbidden, budget=0),
                         {"status": "deadline", "attempts": 0, "elapsed_ns": 0})
        self.assertEqual(fake.sleeps, [])

    def test_ready_at_deadline_is_not_success(self):
        fake = FakeClock()
        def check():
            fake.now += 10
            return True
        self.assertEqual(self.run_poll(fake, check),
                         {"status": "deadline", "attempts": 1, "elapsed_ns": 10})
        self.assertEqual(fake.sleeps, [])

    def test_late_false_deadline_priority(self):
        fake = FakeClock()
        def check():
            fake.now += 11
            return False
        self.assertEqual(self.run_poll(fake, check, attempts=1),
                         {"status": "deadline", "attempts": 1, "elapsed_ns": 11})
        self.assertEqual(fake.sleeps, [])

    def test_sleep_overshoot_prevents_new_check(self):
        fake = FakeClock(overshoot=7)
        self.assertEqual(self.run_poll(fake, lambda: False),
                         {"status": "deadline", "attempts": 1, "elapsed_ns": 11})
        self.assertEqual(fake.sleeps, [4])

    def test_attempt_limit_even_if_clock_frozen(self):
        fake = FakeClock(frozen=True)
        self.assertEqual(self.run_poll(fake, lambda: False, attempts=3),
                         {"status": "attempt_limit", "attempts": 3, "elapsed_ns": 0})
        self.assertEqual(fake.sleeps, [4, 4])

    def test_negative_clock_origin_is_allowed(self):
        fake = FakeClock(start=-100)
        self.assertEqual(self.run_poll(fake, lambda: False, attempts=2),
                         {"status": "attempt_limit", "attempts": 2, "elapsed_ns": 4})

    def test_invalid_configuration_no_side_effect(self):
        def forbidden(*args):
            self.fail("dependency called before validation")
        for name, value, error in (
            ("budget_ns", True, TypeError), ("budget_ns", -1, ValueError),
            ("budget_ns", 5_000_000_001, ValueError),
            ("interval_ns", 0, ValueError), ("interval_ns", 1.5, TypeError),
            ("max_attempts", False, TypeError), ("max_attempts", 101, ValueError),
            ("max_attempts", 0, ValueError),
        ):
            kwargs = {"budget_ns": 10, "interval_ns": 4, "max_attempts": 3}
            kwargs[name] = value
            with self.subTest(name=name, value=value):
                with self.assertRaises(error):
                    poll_until_ready(forbidden, **kwargs, clock=forbidden,
                                     sleep_ns=forbidden)

    def test_noncallable_and_wrong_result_types(self):
        fake = FakeClock()
        with self.assertRaises(TypeError):
            self.run_poll(fake, None)
        with self.assertRaises(TypeError):
            self.run_poll(fake, lambda: 1)
        with self.assertRaises(TypeError):
            poll_until_ready(lambda: True, budget_ns=10, interval_ns=4,
                             clock=lambda: 0.0, sleep_ns=fake.sleep)
        self.assertEqual(fake.sleeps, [])

    def test_clock_regression(self):
        fake = FakeClock()
        def check():
            fake.now -= 1
            return False
        with self.assertRaisesRegex(RuntimeError, "backwards"):
            self.run_poll(fake, check)
        self.assertEqual(fake.sleeps, [])

    def test_unexpected_check_failure_propagates(self):
        fake = FakeClock()
        def check():
            raise OSError("synthetic failure")
        with self.assertRaisesRegex(OSError, "synthetic failure"):
            self.run_poll(fake, check)
        self.assertEqual(fake.sleeps, [])

    def test_sleeper_failure_propagates(self):
        fake = FakeClock()
        def fail_sleep(ns):
            raise RuntimeError("synthetic sleeper failure")
        with self.assertRaisesRegex(RuntimeError, "sleeper failure"):
            poll_until_ready(lambda: False, budget_ns=10, interval_ns=4,
                             clock=fake.read, sleep_ns=fail_sleep)

    def test_maximum_budget_and_interval(self):
        fake = FakeClock()
        self.assertEqual(self.run_poll(fake, lambda: False,
                                       budget=5_000_000_000, interval=5_000_000_000,
                                       attempts=100),
                         {"status": "deadline", "attempts": 1,
                          "elapsed_ns": 5_000_000_000})
        self.assertEqual(fake.sleeps, [5_000_000_000])


if __name__ == "__main__":
    unittest.main()
```

Execute:

```bash
python -m unittest -v test_timing_lab
python -O -m unittest -v test_timing_lab
```

Expected: 15 test methods pass in each mode, including subcases. Test elapsed runtime is environment-dependent. A pass proves the covered contracts on your interpreter, not that real production operations meet hard deadlines. If your test process hangs, stop it; the fake clock has no real sleep and the intended loop is bounded. Check the attempt increment, early returns, and test double configuration. Do not remove tests to get a green report.

### 10.5 G01c — Run: synthetic integration demonstration

Save this as `demo_timing_lab.py` beside the other scratch files; reuse the real policy and fake clock rather than reimplementing it in the demo.

```python
from timing_lab import poll_until_ready
from test_timing_lab import FakeClock

fake = FakeClock(start=20_000_000)
answers = iter([False, False, True])
print(poll_until_ready(lambda: next(answers), budget_ns=10_000_000,
                       interval_ns=4_000_000, clock=fake.read,
                       sleep_ns=fake.sleep))
print(fake.sleeps)
```

Expected output:

```text
{'status': 'ready', 'attempts': 3, 'elapsed_ns': 8000000}
[4000000, 4000000]
```

Trace each check and wait. At 20 ms the first false result waits 4 ms. At 24 ms the second false waits 4 ms. At 28 ms the ready result is accepted before the 30 ms deadline. Do not infer that the machine actually waited 8 ms: these are virtual clock readings. A minimal optional real-clock smoke check may call `poll_until_ready(lambda: True, budget_ns=100_000_000, interval_ns=1_000_000)` in your scratch environment; because scheduling may be delayed, either ready or deadline is possible, and no network interaction is needed. The deterministic tests, not this optional timing-sensitive check, establish boundary behavior.

### 10.6 Guided modifications, acceptance and evidence

1. Before editing, predict the result of readiness after 9 ns and at 10 ns. Add a test for both; keep old tests.
2. Simulate a backwards movement after sleeping and confirm the code raises `RuntimeError` before another readiness check. Add a malformed clock return case (`True` is not a valid clock reading).
3. Change the interval to 20 ns with a 10 ns budget and false readiness; explain why the requested sleep is 10 ns. Demonstrate an overshoot by one ns. Do not add real waits.
4. In a disposable copy only, change the post-check deadline comparison from `>=` to `>`; verify the exact-deadline test fails, then restore the original and rerun all tests. Never alter approved material or weaken a test to hide a bug.
5. Explain which callbacks can still block indefinitely and why this policy cannot cancel them. Show how caller-owned cleanup from Module 06 would be necessary for a future resource-owning callback.

**Acceptance:** exact expected statuses, attempts, elapsed and requested sleeps; no check at zero budget or after an observed cutoff; no final wait at cap; late ready rejected; type/range validation before effects; exceptions propagate; both test modes pass; demonstrate a test detects at least one intentional defect and restore it. Submit your scratch scripts, actual test transcripts, one state trace, and an explanation of limitations. Do not report fake time as physical elapsed time. The lab uses O(a) calls and O(1) policy-owned state for a attempts, excluding collaborator cost and the fake clock's O(a) sleep log. Runtime is not bounded solely by the number of calls; each callback's own work and scheduling matter. The teaching cap is 100 attempts; it is not a service reliability recommendation.

## 11. Independent practice and integrated mini-project

Do these tasks without AI-generated implementations. Use the shared environment and safety rules in Section 2, and the exercise evidence format in Section 15. Each task has a contract and test oracle; the implementation is yours. Do not treat a printed value or a copied example as proof of independent mastery. Hints are graduated: consult the next hint only after trying the previous one. All calculations are synthetic; do not modify a system clock, use real remote services or install extra libraries.

### I01 — Unit-safe duration formatter (beginner)

**Objectives and prerequisites:** Sections 3–6; integer arithmetic, strings, function parameters, explicit validation. Design a pure function `describe_duration(start_ns, end_ns)` that accepts exact Python integers (including negative origins, but no bool) and rejects an end before start. For this lab restrict both readings to absolute value at most `10**18`, and the resulting duration to at most `10**12` ns. Use no live clock. Return a dict with `elapsed_ns` as an integer and `elapsed_ms_text` as a string with exactly six fractional digits. Since 1 ms is 1,000,000 ns, this is an exact decimal representation of integer ns; use integer quotient/remainder or a clearly justified exact conversion rather than rounding a large float.

| Input `(start_ns, end_ns)` | Expected result |
|---|---|
| `(0, 2_500_001)` | `{"elapsed_ns": 2500001, "elapsed_ms_text": "2.500001"}` |
| `(-100, -100)` | `{"elapsed_ns": 0, "elapsed_ms_text": "0.000000"}` |
| `(9, 10)` | `{"elapsed_ns": 1, "elapsed_ms_text": "0.000001"}` |
| `(1, 0)` | `ValueError` |
| `(True, 10)` | `TypeError` |
| `(0, 10**12 + 1)` | `ValueError` |

Decompose the problem: validate types and ranges, subtract, validate duration, format. Test exact upper and lower boundaries, equal readings, negative origins, large positive origins and invalid types. Hint 1: think about the representation of milliseconds before writing code. Hint 2: `divmod` splits an integer into quotient and remainder. Hint 3: format the remainder to a fixed width with leading zeros. Do not simply print the result and call it tested; compare both fields with a literal oracle. Verify validation with and without optimization. Expected resource cost is a bounded number of arithmetic and formatting operations for bounded integers and strings. There are no acquired resources to close. Submit your independent function, test transcript and a one-paragraph explanation of why it is exact under the contract.

### I02 — Detect incorrect timeout behavior (intermediate)

**Objectives and prerequisites:** Sections 5, 8 and 10; function design, conditional logic, test doubles. Write a pure function `timeout_decision(start_ns, now_ns, budget_ns)` that returns `remaining_ns` and `expired` according to a single exclusive monotonic cutoff. Use exact ints (not bool); restrict absolute readings to `10**18`, budget to `0..5_000_000_000`, and reject `now_ns < start_ns`. Do not call live clocks. Then build a separate simulation that feeds the same actual elapsed intervals into a wall-time sequence that steps backward or forward. Show why a wall-clock-based implementation produces the wrong decision.

| Start | Now | Budget | Remaining | Expired |
|---:|---:|---:|---:|---|
| 100 | 100 | 0 | 0 | True |
| 100 | 109 | 10 | 1 | False |
| 100 | 110 | 10 | 0 | True |
| 100 | 115 | 10 | 0 | True |
| -100 | -95 | 10 | 5 | False |

Use explicit type/range errors and reject backwards readings. Additional scenarios: wrong unit, a boolean, out-of-range input, maximum budget, and an injected clock correction. A wrong unit cannot always be detected from numeric magnitude alone; require caller adherence to the unit contract and show a documentation or field-name mismatch in a negative example. Do not claim your range check detects every unit mismatch. Hint 1: keep the original start fixed. Hint 2: compute elapsed before remaining; clamp only remaining, not an invalid elapsed. Hint 3: test one unit before, at and one after the boundary. Complexity O(1) for these bounded inputs. No system clock change or real waiting. Submit code and tests, a wall-step trace and a written explanation of why equality and zero budget require explicit policy.

### I03 — Independent benchmark record (intermediate)

**Objectives and prerequisites:** Sections 6, 7 and 9; functions, loops, lists, sorting and JSON. Compare two independent correct implementations that count integers divisible by 3 in `range(n)`: one explicit loop and one using a generator expression with `sum`. Use input sizes `0, 1, 10, 1000, 5000` for correctness verification; time only `1000` and `5000`. An independent count oracle for n>0 is `1 + (n-1)//3`; for n=0 it is 0. Both variants must process the same input. Use `perf_counter_ns()` for elapsed, three warm-up calls, five trials and no more than 100 calls per trial. Fix a trial order, alternate which implementation runs first in paired trials, and record that order. Report a separate elapsed time for each batch. Do not time assertions, output or file writes unless the measurement boundary explicitly includes them. If accumulating a checksum, include its overhead equally on both sides and document it. Validate correctness separately on every input size and check the aggregate during each batch outside the measured interval.

**Output:** a JSON-compatible dict per implementation/input pair containing `input_n`, `clock`, `calls_per_trial`, `trial_elapsed_ns` (five values), `min_ns_per_call`, `middle_ns_per_call`, `max_ns_per_call`, interpreter/OS, trial order and measurement boundary. Preserve the raw trial list and state the actual observation, not a preselected winning implementation. Reject unsupported n, bool, invalid repetition counts or a negative elapsed result; require 1–100 repetitions and exactly five trials. A simulated all-zero timing batch is allowed (resolution limitation), but do not compute throughput by dividing by zero. Normal, boundary and negative tests can use a controllable clock: e.g. five batch values 1000, 2000, 3000, 4000, 5000 ns and 10 calls yield per-call minimum 100 ns, middle 300 ns, maximum 500 ns. This is a fixture, not an expected runtime.

Hint 1: implement and test the two counting functions first. Hint 2: separate a single measurement boundary from reporting. Hint 3: retain the order of trials in the raw list and sort a copy for summaries. Work is O(n × trials × calls) for each variant under a bounded integer model; store only O(trials) timing values and O(1) counting state. Run only locally under the limits in Section 2. No artificial CPU load, external processes, network calls or claims about absolute performance. Stop if the script unexpectedly exceeds 10 seconds. Submit both implementations, tests, raw reports from two runs, and an interpretation that discusses observed variability and at least two limitations. An inconclusive comparison is an acceptable finding; a false speedup claim is not.

### I04 — Debug an unsafe polling design (intermediate/advanced)

**Objectives and prerequisites:** Section 10; testable interfaces, loop invariants and failure handling. Review this deliberately defective, non-runnable pseudocode (do not execute it):

```text
start = wall_clock_seconds()
repeat forever:
    if readiness_check() is truthy:
        return success
    if wall_clock_seconds() - start > budget_seconds:
        return timeout
    sleep(full_interval_seconds)
```

Identify at least six distinct problems. Write a corrected independent variant with a different, explicitly documented policy: a check returning true at the exact cutoff is accepted, but one finishing after the cutoff is rejected. A zero budget still starts no check; after an observed cutoff no new check begins. Deadline expiration for false checks and before starting work remains `>=`. Inputs are the same bounded exact-integer ns contract as G01, and output fields are the same. Use only fake time, with no real waits. Define the precedence of deadline, ready and attempt cap; explain the distinction between start permission and result acceptance. Add tests for readiness at exactly 10 ns (accepted if a check was started before the cutoff), readiness at 11 ns (rejected), zero budget, final false at equality, a sleeper overshoot, exhausted cap, malformed readiness, exception propagation and a regressing clock. Test that no callback starts at or after an observed cutoff. Do not modify the original guided file or its policy. Hint 1: separate the pre-invocation decision from post-invocation result acceptance. Hint 2: equality may be legal in one decision and illegal in another. Hint 3: examine every return path and make sure the deadline and attempt-limit precedence are intentional. Complexity is bounded in attempts, not absolute execution time. The test clock/sleeper are trusted local collaborators; no external I/O. Submit defect list, corrected function, tests in both modes, and your explanation of the policy difference. Demonstrate one mutation that changes equality semantics and is rejected by your new tests. There is no full solution supplied.

### M01 — Mini-project: local timing and budget report for a synthetic batch

**Purpose:** Combine wall timestamps, measured durations, correctness checks, resource limits and deadline decisions into a local reproducible artifact. This is a small independent exercise feeding the later module project, not a new curriculum project directory or an existing production system. Estimated 60–90 minutes after the guided lab. Use Python 3.13 standard library only (`time`, `json`, `platform`, `unittest`, optionally `datetime` and `tempfile` for authorized scratch output). Prerequisites: Sections 3–10, Module 06 validation, Module 07 JSON. Avoid external data, real waiting in tests, GPU, APIs and servers.

**Scenario:** A local batch transforms integer values by squaring each, records a checksum and reports whether a cooperative processing budget was exhausted. Inputs are a list of at most 100 exact Python integers in `[-1000,1000]` (bool rejected), `budget_ns` as an exact integer (not bool) in `0..5_000_000_000`, a wall clock returning integer Unix ns, and an injected nondecreasing elapsed clock returning integer ns. The elapsed clock must use one domain for start, per-item pre/post observations and end. Validate all inputs before invoking any clock or work. Copying the list is optional in this synchronous lab; do not allow concurrent mutation or malicious callbacks. A deadline is exclusive: a transformed item may be counted only if its completion is observed before the cutoff. No item starts at an observed cutoff. A zero budget performs zero transformations even for nonempty input. Empty input returns `complete` immediately with zero counts and a single elapsed sample (duration 0) for any valid budget; this explicit policy distinguishes no work from exhausted work. If the last item completes before the deadline, the batch is complete; a later observation must not retroactively remove it. Otherwise return `deadline` with only committed prefix results. A partial result must never be labeled complete. An unexpected exception propagates; do not publish a successful report after failure.

**Output schema:** one dict with `schema_version: 1`, `started_at_unix_ns` (decimal string), `status` (`complete` or `deadline`), `total`, `accepted`, `remaining`, `checksum`, `elapsed_ns` and `budget_ns`. Invariant: `total == accepted + remaining`; checksum is the sum of squared accepted prefix values; `complete` iff all items accepted under this contract. For empty input both counts and checksum are zero. `elapsed_ns` is the last observation minus start, nonnegative, and may exceed the budget on deadline. The wall reading marks the beginning of measurement setup; it is not exactly simultaneous with elapsed start. Raw monotonic readings are never persisted. Document that the elapsed value excludes validation and report serialization, includes processing and clock checks, and reflects observed boundaries rather than hard real-time cancellation.

**Design before coding:** use a pure `square_value` function, a pure budget/remaining decision, a batch orchestrator accepting both clocks, and a report formatter. Decide how to validate every clock return type and regression; do not coerce invalid input. Keep the accepted count and running checksum rather than storing all squared values (you already have a bounded input list). Draw the data flow from validation through processing to reporting. Serialize with strict JSON settings; no file is necessary. If saving to a private scratch directory, choose a new filename and exclusive creation using Module 07's rules, close handles even on failure, and do not overwrite earlier evidence. A publication failure is not a successful report. Use a fake clock that advances on each read for tests; define exact sequence consumption (including start read, any pre-check and post-check), do not assume the learner implementation reads at the same places as G01.

| Fixture (values, budget; start = 100 ns) | Required outcome |
|---|---|
| `[2,-3,0]`, 20 ns; all three completions before 120 | complete, accepted 3, remaining 0, checksum 13 |
| `[2,-3,0]`, 10 ns; first completes at 104, second at 110 | deadline, accepted 1, remaining 2, checksum 4, elapsed 10 |
| `[2]`, 0 ns | deadline, accepted 0, remaining 1, checksum 0 |
| `[]`, 0 ns | complete, accepted 0, remaining 0, checksum 0, elapsed 0 |
| `[True]`, any valid budget | TypeError; no clock calls |
| `[1001]`, any valid budget | ValueError; no clock calls |
| Valid input, regressing elapsed clock | RuntimeError, no successful report |

Also verify maximum size 100, over-limit 101, exact input extrema, invalid budget, wrong clock type, fake wall timestamp negative (allowed by contract if representing pre-epoch), and JSON round trip. For real-clock demonstration use only the short synthetic batch, no sleeping and one recorded run; never assert a specific duration. For independently checked evidence, compare the checksum of every accepted prefix to a hand-calculated or separately written oracle; use literal expected statuses for deterministic timelines. Add a holdout case with a one-nanosecond-before cutoff completion and another exactly at cutoff. Inspect failure paths. Complexity O(n) validation and up to O(n) transformations, O(1) policy-owned working state under bounded integer operations, excluding input/output and testing fixtures. The list size cap makes total memory bounded in the lab; it is not a streaming solution. No external resources acquired by default; clean up only scratch output and preserve redacted test evidence. Stop and investigate a hang or inconsistent result; do not raise the budget to hide a defect.

**Deliverables and acceptance:** independently written functions and test file in your scratch workspace; one architecture/decision note specifying clock selection, unit contract, boundary/empty-batch policy and failure behavior; test transcript under ordinary and optimized Python; one deterministic trace; one real observed report with runtime metadata; evidence of invalid input causing no effects; report field reconciliation; no claims of hard deadline enforcement or production-grade benchmark certainty. All required fixture cases and invariants must pass. Do not add new canonical curriculum files for this mini-project. If a requirement cannot be checked, mark it blocked, not passed. Use the later module project to integrate real file metadata and duration measurement.

## 12. Common mistakes and systematic debugging

| Symptom or mistake | Why it happens | Corrective action / verification |
|---|---|---|
| Negative request duration | Wall clock stepped backwards, mixed clocks, swapped readings or units | Reproduce with simulated values; select one elapsed clock and validate subtraction. Do not take absolute value. |
| A huge date from `datetime.fromtimestamp(monotonic())` | Undefined monotonic origin interpreted as Unix epoch | Keep wall timestamps and local duration fields separate. |
| `time.monotonic` used in arithmetic | Function object was not called | Call it with `()`; when injecting use the function object intentionally. |
| `end_ns - start_s` looks plausible | Mixed units and/or domains | Use explicit suffixes, one API pair and boundary fixtures. |
| Exact nanosecond accuracy assumed | Unit mistaken for precision or resolution | Inspect clock info, explain representation and observed limitations. |
| Very short operation reports zero | Same tick, coarse resolution or float spacing | Use integer ns and bounded batches; don't divide by zero. |
| Different current timestamps for the same instant | Display zone/format or clock skew | Review aware UTC conversion from 14.01 and clock provenance. |
| Deadline reset after each retry | A fresh start is used instead of one total budget | Keep one start/cutoff; simulate several phases. |
| Ready accepted after expiry | Missing post-call clock observation | Test exact and late completions, then fix policy. |
| Final unnecessary sleep | Attempt cap checked too late | Test sleep log after last false check. |
| Frozen fake clock hangs tests | Loop termination depends only on time advancing | Introduce bounded iterations and controlled collaborators. |
| A CPU-heavy operation and a sleeping operation report similar elapsed | CPU time and latency answer different questions | Measure process CPU separately, avoid asserting exact ratios. |
| Timer starts before input allocation in one variant only | Unfair benchmark boundary | Record setup, validate equivalent inputs, measure matching work. |
| Best of one run declared faster | Scheduler, warm-up, cache or background noise | Repeat bounded trials, retain raw results; no universal speedup. |
| `timeit` and manual results differ | Loop structure, GC policy, timing boundary or environment differ | Record all of these; do not present incompatible numbers as a direct comparison. |
| A module import fails or resolves unexpectedly | Name collision (for shadowable modules), wrong interpreter, or environment issue | Inspect traceback, file names, interpreter path, and `module.__spec__.origin` where applicable. |
| A raised callback error reported as timeout or success | Broad catch hides unexpected failure | Propagate unless a documented recovery policy applies; verify error type. |

**Debugging workflow:** reproduce with a small fixed fixture; write the expected state transitions before running; inspect the exact clock API, origin and unit; isolate the arithmetic; use a fake clock to control the boundary; add a failing regression test; make the smallest correction; rerun normal and negative cases; explain the failure and the repair without AI. Do not use real sleep durations as exact test oracles. If a performance observation changes, inspect output correctness and measurement configuration before changing code. If a platform clock is missing, report that specific capability as unavailable rather than replacing it with wall time.

## 13. Engineering applications, trade-offs and scope boundaries

| Domain | Example and appropriate measurement | What not to conclude |
|---|---|---|
| Software/backend engineering | Request receipt time in UTC; local elapsed response duration; one request deadline | A wall timestamp subtraction is not a reliable local latency timer. |
| Data engineering | Batch processing duration, rows completed per elapsed second, UTC event/ingestion timestamps | Throughput does not prove record correctness or completeness. |
| DevOps/SRE | Duration of a local health check; poll deadline and cap; timestamps for log correlation | One fast check does not prove SLO compliance, and a cooperative loop cannot kill hung work. |
| ML engineering | Measure preprocessing and prediction separately; capture input size, batch size, cold/warm state | Timing one prediction cannot establish model-wide performance. |
| MLOps | Track training wall duration and stage-level durations; compare same workload/configuration | CPU time is not accelerator time or cloud cost. |
| Generative AI / LLM engineering | Measure end-to-end client latency, time to first token, and tokens/sec with separately defined boundaries | Time to first token is not total completion time; output length and network delays change the comparison. |
| Agent engineering | Local elapsed budget across tool calls and a bounded attempt count; trace timestamps for audit | Budget checks cannot cancel arbitrary external effects; retries need idempotency and authorization. |
| AI infrastructure | Measure host-side request duration and CPU consumption separately; correlate to device measurements | Host elapsed around asynchronous GPU submission may measure enqueue rather than execution. Proper device synchronization/events belong to accelerator-specific instruction. |

### 13.1 Trade-offs and architecture

- **Float seconds vs integer ns:** float seconds are convenient for APIs that accept seconds, but fine increments may be rounded; integer ns preserve clock output as integers and simplify exact comparisons. Use explicit bounded conversion at interfaces. Neither representation improves the underlying clock's accuracy.
- **Monotonic deadlines vs wall expiry:** a local relative deadline is resilient to wall-clock steps; a durable UTC expiry survives persistence and can be interpreted elsewhere, but requires clock-skew and synchronization policy. They solve different problems. Do not store local deadlines in a distributed queue as portable timestamps.
- **Raw elapsed vs CPU:** latency includes scheduling and waiting, CPU time characterizes process work. Both are useful. Process CPU is not a measure of the CPU capacity provisioned or billed; cost attribution needs other data.
- **Instrument every operation vs sample/aggregate:** more detail increases overhead, memory and possibly log volume. Use privacy-safe aggregate metrics and document boundaries; avoid writing raw sensitive payloads or full environment variables. Do not build unbounded timing lists in a long-running process.
- **Deadline + attempt cap vs unconditional polling:** protects loop control and bounds calls under cooperative assumptions, but may stop early if the cap is exhausted. Specify a status that distinguishes the reasons. A real production solution needs cancellation/timeouts at the I/O or operation layer. Later Module 14 HTTP and subprocess lessons own those interfaces.
- **Manual measurement vs `timeit`:** manual boundaries match application questions; `timeit` helps with controlled tiny code experiments. Neither replaces profiling or robust performance methodology. Module 21 covers more rigorous experiments, CPU/memory profiling and interpretation.

### 13.2 Complexity and resource considerations

A single start/end pair requires a constant number of clock reads and arithmetic operations (bounded numeric values assumed). Underlying clock access is not cost-free and platform overhead is not identical. A benchmark with r trials, k calls per trial and a workload of cost W(n) requires O(r × k × W(n)) work plus loop/check/report overhead; retaining r durations uses O(r) additional memory and sorting for summaries O(r log r). This is an algorithmic estimate, not measured runtime. `sum_squares` using a generator or loop needs constant accumulator/iterator state under bounded integer sizes, not a materialized list of n squares. Real memory depends on object sizes and input representation. The deadline poller bounds attempts but does not bound total time of untrusted/blocking callbacks. Sleep reduces busy-waiting but may overshoot; do not present it as hard real-time scheduling. No benchmark here measures peak memory or establishes hardware efficiency.

### 13.3 Version and portability checklist

| Feature | Compatibility consideration |
|---|---|
| `time.monotonic`, `perf_counter`, `process_time`, `get_clock_info` | Introduced in Python 3.3; consult the intended version and platform. |
| `_ns` variants for these and wall time | Added in Python 3.7. `thread_time` and its ns form also appeared in 3.7 with platform availability limits. |
| `monotonic` across processes | Python 3.5 made the function always available and the clock common across processes, with macOS cross-process change in 3.10. Local sharing does not imply cross-host portability or validity across reboot. |
| `perf_counter` across processes | Windows cross-process behavior changed in Python 3.10; CPython 3.13 uses same clock as `monotonic`. Do not assume earlier implementations have identical underlying sources. |
| Wall clock implementation | On Windows Python 3.13 uses a more precise system-time API than earlier versions; exact implementation, precision and resolution still depend on environment. |
| `math.ulp` | Available since 3.9; lesson targets 3.13. |
| Optional platform clocks | `clock_gettime_ns(clock_id)` can access supported OS clocks where available, e.g. Linux offers suspend-inclusive `CLOCK_BOOTTIME` where supported. This is not a portable substitute. Do not change clocks. |
| System suspend / virtual machines | Clock behavior across suspend, migration and clock synchronization can differ. Define whether the timeout includes suspension, verify target platform, and record gaps. |
| Other interpreters / OS | Verify API availability, implementation metadata and numerical assumptions on the actual target. Do not infer Windows/macOS results from a Linux run. |

No installation is required. If a supported clock is unexpectedly unavailable or reports inconsistent properties, keep deterministic arithmetic and fake-clock exercises, but record real-clock competency as blocked until a suitable environment is available. Do not silently choose wall time as a fallback for elapsed deadlines. For cross-system comparisons, record the same workload, clock domain and unit, interpreter/OS/hardware, tool versions, CPU allocation and background-load context. Reproducibility means the protocol can be repeated and correctness checked; identical nanosecond measurements are not promised.

## 14. Independent knowledge and practical assessment

Answer these questions in your own words, without looking at the guided implementation. Use examples, arithmetic, a state trace or a small independent script where required. No full answer key is supplied before your attempt.

1. What is the difference between an instant, timestamp, clock reading and duration?
2. Why is `datetime.now(timezone.utc)` useful for audit records but not a reliable stopwatch?
3. What does the origin of a monotonic reading tell you about today's date?
4. Can two successive monotonic reads be equal? Explain.
5. A wall clock jumps backwards 5 s during a 0.5 s operation. Calculate its apparent duration and the monotonic duration in a synthetic model.
6. Which clock would you use to enforce a local 2-second deadline and why?
7. Which clock would you use to time a short function? How does CPython 3.13 relate it to the deadline clock?
8. Explain why `time.time_ns()` is not equivalent to multiplying an already rounded `time.time()` reading by a billion.
9. Convert 1,234,567 ns to seconds, milliseconds and microseconds. Which representations are exact under your chosen types?
10. Distinguish unit, numerical precision, resolution, accuracy and overhead. Can a reported 1 ns resolution establish accuracy?
11. Explain why a one-nanosecond difference can disappear when large epoch values become binary64 floats.
12. A request sleeps for 100 ms. What do elapsed and process CPU counters measure, and what can you not infer about the actual values?
13. Can CPU time exceed elapsed time? When, and why would that invalidate simple idle-time subtraction?
14. Explain why a local monotonic deadline must not be stored as a cross-machine expiry timestamp.
15. For a start of 100 ns and a budget of 50 ns, calculate remaining and expiry at 149, 150 and 151 ns under the exclusive policy.
16. Why check the clock again after a readiness call and after sleep? What if the callback never returns?
17. Why use an attempt cap and an injected fake clock? Explain which logic should remain unmocked.
18. A colleague claims an optimization because one run was 2 ms instead of 3 ms. What evidence and correctness checks are missing?
19. Five batch durations are 1000, 4000, 3000, 5000 and 2000 ns for 10 calls each. Calculate minimum, middle and maximum per-call averages. Explain why these are not individual latency percentiles.
20. Explain the default `timeit` timer, setup boundary and GC policy, and name one way its result might differ from a full application measurement.
21. In an asynchronous accelerator system, why can a timer around work submission differ from actual device execution duration?
22. Design a dual-clock event schema for a local data batch. Explain units, cross-language integer limits, and what you would record to make its timing reproducible.
23. Read the G01 loop and explain all three normal return states and all meaningful failure cases without relying on the code comments.
24. Implement one independent variation from Section 11, then modify it with no AI assistance and demonstrate a test that detects a deliberately introduced boundary error.

**Proposed assessment threshold:** at least 18 of the 24 checks satisfactory, with all critical checks passed regardless of score. A correct written definition without demonstrated practical ability does not pass the practical checks. Critical checks: correct clock selection and units, expiry at equality under the stated policy, no misleading success after late completion, bounded attempts, no hidden failures, exact interpretation of duration vs CPU, independent tests and evidence honesty. Actual stage governance takes precedence. If you are blocked, record the precise question and revise the corresponding section; retry independently after one day and one week.

## 15. Evidence, AI-assisted coding verification and mastery gate

### 15.1 Learner evidence record

Fill in with observed values, not estimates or outputs copied from this lesson. Retain commands and redacted logs in your own workspace. A test report from the author is not evidence of your mastery.

| Field | Your record |
|---|---|
| Lesson and version identifier (or digest if available) | Pending |
| Interpreter/version and OS | Pending |
| Hardware/CPU allocation (if known), background-load notes | Pending |
| Clock names, implementation strings and reported resolution | Pending |
| Workload description, input fixture, count, units and limits | Pending |
| Timing boundary, setup, warm-up and repetition count | Pending |
| Raw trial durations and derived summaries | Pending |
| Commands, expected outputs and actual outputs | Pending |
| Normal/optimized test output and failure cases | Pending |
| Intentional defect, test failure and restored retest | Pending |
| Independent solution and explanation | Pending |
| Assumptions, known limitations and unresolved checks | Pending |
| Safety and cleanup verification | Pending |
| Learner status (not started / in progress / blocked / passed with evidence) | Not started |

### 15.2 Mandatory mastery checks

- [ ] Explain all five clock categories at usage level; choose the clock for at least three different engineering scenarios and state why the other clocks do not answer that question.
- [ ] Correctly calculate nanosecond, microsecond, millisecond and second conversions; distinguish representation from resolution and accuracy.
- [ ] Reproduce backwards and forwards wall-step simulations and explain why absolute-value or zero-clamping corrections are wrong.
- [ ] Execute the standalone clock examples and record environment-specific observations without treating them as universal values.
- [ ] Run the guided tests normally and with `-O`; preserve all cases and document exact-deadline, overshoot, frozen-clock and failure behavior.
- [ ] Independently implement Section 11 tasks, including at least one timing report and the mini-project, under the resource limits; prove expected/actual results using tests.
- [ ] Provide a timing record with fixed input, measurement boundary, repetitions, raw values and honest variability; do not assert an unsupported optimization or exact timing guarantee.
- [ ] Defend timeout vs cancellation and explain why the clock, readiness and sleeper interfaces are injectable. Show a correction after intentionally breaking a testable policy.
- [ ] Demonstrate no real system clock changes, uncontrolled waits, paid calls or unsafe external work. Remove only scratch artifacts as authorized.
- [ ] Complete the knowledge assessment and independently explain any remediation. A critical failure blocks mastery even if the numerical score is high.

### 15.3 AI-assisted coding verification

First read the contract and write your own oracle. Attempt the independent implementation without AI. If later asking AI to review it, require explanations tied to documented API behavior; inspect every changed line. Treat comments about correctness, exact timing and performance as unverified until you reproduce the evidence. Run tests yourself in ordinary and optimized modes. Do not accept deletion of edge tests, broad exception catches, extra sleeps to make timing tests appear stable, mocks of the policy itself, replacing a real implementation with hardcoded expected outputs, fabricated test logs, or unsupported speedup claims. Use a holdout case with an origin not in the examples and a boundary one ns before/at/after the deadline. Deliberately mutate one comparison, verify the test detects it and restore it. Independently defend the behavior and explain how you would adapt it for a resource-owning callback; you do not need to implement networking or concurrency here. Record what was generated, changed, executed and independently understood. No AI report establishes your completion without your own evidence.

## 16. Curriculum handoff

You now have the tools to represent instants separately from durations, select a monotonic clock for local deadlines, use the performance counter for elapsed measurements, and distinguish CPU usage from response time. Reuse the numeric representation decisions from 14.04 and the date/time contracts from 14.01. Apply the duration/reporting component to the future module project and reuse the deadline reasoning for later subprocess, HTTP and resource-composition lessons. Defer rigorous statistical measurement interpretation to [random and statistics](13-random-and-statistics.md) and deeper profiling to Module 21; do not try to replace those with this lesson's simple five-trial summary. Continue only after the applicable prerequisites and mastery checks are addressed. File-design order is distinct from your learning progress.
