# 30 — nvidia-smi: Processes, Structured Queries and Sampling

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `05-Linux-Performance-Monitoring-and-Troubleshooting/`  
**Subcategory:** `SC08-GPU-Monitoring-and-Accelerator-Compatibility/`  
**Study sequence:** Filename 30; scheduled file 30 of 66.  
**Level:** Beginner to advanced foundational GPU observation.

## 1. Purpose, prerequisites and outcomes

A training job reports slow steps although device memory is half occupied. A GPU process table lists a PID and 4,096 MiB, while successive activity readings fluctuate between 10%, 90% and 20%. Do those observations prove that this job is using 40% of the GPU's processing capacity? No. We need a defined measurement window, a device identity, a process identity, comparable observations and independent evidence of useful work. This lesson moves from the single-device inventory in lesson 29 to bounded structured collection and defensible process attribution.

| Prerequisite | Knowledge reused |
|---|---|
| [02 — Measurement baselines](../SC01-Performance-Fundamentals-and-System-Baselines/02-measurement-baselines-units-sampling-and-observer-overhead.md) | Measurement units, scope, cadence, baseline and observer effect |
| [29 — GPU inventory](29-nvidia-smi-gpu-inventory-utilization-memory-and-temperature.md) | NVML, driver/runtime, occupancy and activity distinctions |
| [09 — Process status](../SC03-CPU-Memory-and-System-Activity-Monitoring/09-proc-cpuinfo-meminfo-and-process-status.md) | PID, process status, host memory units |
| [12 — pidstat](../SC03-CPU-Memory-and-System-Activity-Monitoring/12-pidstat-per-process-cpu-memory-and-io.md) | Owned-process CPU and I/O measurement |
| [21 — Timing](../SC06-System-Call-Tracing-Profiling-and-NUMA/21-time-real-user-system-and-repeatable-measurements.md) | Repeatable time measurement and correctness |
| [24 — Cgroups](../SC07-Resource-Limits-and-Pressure-Monitoring/24-cgroup-resource-limits-cpu-memory-and-oom-events.md) | Resource boundaries and quotas |

Reuse the Stage 0 accelerator architecture and Module 03 structured-data processing concepts; do not relearn GPU execution or shell syntax here. If you cannot distinguish VRAM occupancy from device memory activity, review lesson 29 first. Outcomes: choose supported fields, interpret process entries and their limitations, collect at most five aligned device rows or analyze the exact synthetic fixture, calculate valid-sample means and coverage, reconcile timestamp and identity boundaries, and write a privacy-safe diagnostic report. No GPU purchase, configuration change or workload creation is required.

## 2. Why device reports and process reports differ

The GPU is a resource shared by contexts, which are runtime/driver-managed execution and memory state associated with work. A host process may create multiple contexts, use multiple GPUs or have no active GPU context at the time of a query. Multiple host processes may contribute to one workload. A job identifier from a scheduler is not a PID, and the integer CUDA device ordinal inside an application need not equal the management index. The operating system accounts for process execution and host memory, while the driver accounts for GPU resources. Joining these data sources is a scoped correlation problem rather than an equality of metric names.

```text
Owned job -> host process(es) -> runtime/driver -> GPU context(s)
                |                                  |
          procfs / pidstat                    management API
                |                                  |
                +------ identity + time join ------+
                                  |
                       correct work / progress
```

A device-level query is not a per-process query. Device activity may reflect another authorized job, initialization or communication. A process-level memory number indicates context-related device memory accounting, not the process's host RSS, its compute rate or the exact amount of memory required by its model. On coherent/integrated designs the accounting scope can differ. There can be driver overhead, allocations not attributed to a listed context, allocator caching, rounding, partitioned resources and changing contexts between queries. Do not treat a sum of process rows as a reconciliation invariant against device memory.used.

| Concept | Meaning | Not equivalent to |
|---|---|---|
| Device index | Management enumeration for this run | Permanent hardware ID or CUDA ordinal |
| UUID | Management device identity, kept private | Process identity or proof of physical ownership |
| PID | Process number within a particular PID namespace and lifetime | Job ID or global permanent identifier |
| GPU instance / compute instance | MIG partition identity, where applicable | Entire physical GPU |
| GPU memory attributed to context | Reported memory accounting for that scope | Host RSS, live tensor bytes or guaranteed reclaimable memory |
| GPU utilization | Recent sampled activity, as defined in lesson 29 | Per-job activity or achieved FLOPS |

## 3. GPU process inspection and attribution

The ordinary summary may report compute (`C`), graphics (`G`), combined contexts and other types depending on release. MPS-related entries (`M` on supported releases) and other context categories (such as `O`) exist on supported versions. Treat the local report legend as authoritative rather than hard-coding a universal list. A compute application query selects active compute-process records, not graphics-only applications, every device user or the history of completed jobs. An empty successful query establishes no returned rows in that scope, not that the GPU is idle. A denied query is not an empty successful query. A returned PID with unavailable memory is evidence of an entry, not evidence of zero memory.

**SIMULATED process table** (invented aliases and numbers, not real PIDs):

| Device alias | Process alias | Context category | Reported memory |
|---|---|---|---:|
| GPU-A | job-A/worker-1 | compute | 3,072 MiB |
| GPU-A | job-A/worker-2 | compute | N/A |
| GPU-A | job-A/display | graphics | 512 MiB |

A compute query may return the first two only. The sum of known compute entries is 3,072 MiB, with coverage 1/2 (50%); it is not total compute memory, and adding the graphics entry does not establish the device's total use. If a worker exits before the host process check, record `identity_unresolved`, not an invented ownership relationship.

To correlate safely, begin from a known owned existing process launched and recorded by the learner or assigned by the private lab supervisor. Record the PID, boot identity privately, namespace and lifetime (e.g., start time in `/proc/PID/stat` field 22 in clock ticks since boot); establish that the GPU-report PID uses the same namespace or obtain an authorized mapping. Confirm UID and identity against the original launch record before reading selected `/proc/PID/status` fields or applying the earlier owned-process `pidstat` workflow. Recheck identity after collection; PID reuse and exit can race these checks. A process name, PID equality or same UID alone does not prove authorization. Do not enumerate unrelated processes to find a match, dump command lines/environment, use `ps aux`, or resolve other users' PIDs. If namespace mapping or lifetime is uncertain, stop attribution and report the gap. In public evidence replace identifiers with stable session-local aliases. A process's `VmRSS` uses the procfs kB convention (1024 bytes), not GPU MiB. A host CPU percentage and GPU device percentage are different denominators and cannot be added.

## 4. Query syntax, selection and output contracts

A structured query requests a fixed ordered set of fields instead of parsing the human-oriented full screen. On an authorized private GPU lab only, inspect local help and verify the field spellings, availability and units. The following commands are examples to use only after admission in section 8. `--help-query-gpu` and `--help-query-compute-apps` are discovery, not proof a particular GPU supports every field.

```bash
timeout -k 1s 5s nvidia-smi --help-query-gpu
timeout -k 1s 5s nvidia-smi --help-query-compute-apps
timeout -k 1s 5s nvidia-smi --query-gpu=timestamp,index,utilization.gpu,utilization.memory,memory.used,memory.total --format=csv
```

The last command covers all visible GPUs: run only if all are admitted. Prefer a selected device for a narrow collector. The following is **syntax only** until the operator verifies the device index is the intended admitted device; 0 is an example, not an assumed correct identifier.

```bash
timeout -k 1s 5s nvidia-smi -i 0 --query-gpu=timestamp,index,utilization.gpu,utilization.memory,memory.used,memory.total --format=csv
```

| Field | Expected semantic type | Interpretation |
|---|---|---|
| `timestamp` | Vendor-rendered date/time | Query timestamp; timezone must be established separately |
| `index` | Nonnegative device index | Scope within the current enumeration |
| `utilization.gpu` | Percentage | Recent device activity |
| `utilization.memory` | Percentage | Recent memory activity, not used capacity |
| `memory.used` | MiB when local report confirms | Reported occupied device memory |
| `memory.total` | MiB when local report confirms | Reported capacity for the selected device scope |
| `uuid` | Identifier string | Private continuity check, never publish raw |

`--format=csv` retains column headings and unit labels for human checking. `--format=csv,noheader,nounits` suppresses these, so machine parsing requires a separately verified schema and units. Use a CSV parser rather than splitting lines on arbitrary whitespace or commas; quoted strings can contain delimiters. Do not treat raw reports as stable across all releases. A field listed in help may return N/A, a command may fail, or a line may contain unexpected data. Keep explicit field status, reject malformed structure and avoid reinterpreting a diagnostic line as a sample. Use a fixed locale when appropriate; validate numeric domains, units and device scope independently. Never evaluate CSV data as shell commands, and avoid spreadsheet formula injection when exporting arbitrary text. This lesson's collector emits only validated numeric values, fixed status strings and parsed timestamps.

**Optional process query — syntax and operator-guided exercise only:** In a dedicated private GPU environment where **every** potentially returned compute entry is within the authorized scope, first confirm `pid` and `used_memory` in local help and the selected GPU. Then use the following bounded example (select the verified index instead of the illustrative 0). The output contains raw process identifiers: keep it private; do not paste or publish it. If the GPU is shared, skip the command entirely, not merely filter after collecting unrelated PIDs.

```bash
# Private terminal only; no public capture. Use only after explicit admission.
timeout -k 1s 5s nvidia-smi -i 0 --query-compute-apps=pid,used_memory --format=csv
```

If identity matches an approved existing process, record only a synthetic alias and supported memory value. If local help uses different field spellings or the selector is unsupported, stop and use the offline process example. Never terminate a GPU process, reset a device, change persistence, compute mode, power, clocks, MIG, MPS, permissions or runtime configuration for this exercise. Stop only the collector. No agent or daemon is needed.

## 5. Visibility, compatibility and attribution limitations

| Environment | What can go wrong | Appropriate response |
|---|---|---|
| Native Linux | Permissions, unsupported fields, driver mismatch | Record versions, selected scope and exit status; no elevation |
| MIG | Physical GPU, GPU instance and compute instance differ; utilization queries may be unsupported | Verify partition scope and local metric support; never infer partition activity from parent |
| MPS | Shared server/context may obscure client attribution; newer modes may expose distinct device views | Record MPS mode and documented visibility; do not assume server PID represents a single client |
| WSL | NVML query subset; process/activity information may be unavailable | Use supported reports; do not infer no active work |
| Container/VM/vGPU | Device and PID namespaces, virtualized management or visibility restrictions | Establish authorized mapping or mark unknown |
| Graphics + compute | Compute-only query can omit graphics work | Do not use it as a general process inventory |

Do not change visibility, namespace privileges or launch an MPS service to obtain more data. Query results are not a complete process census. MIG support and device partitioning depend on model and release. MPS and WSL behavior can evolve; compare local help, exact driver/runtime and vendor documentation. Reuse lesson 29 for driver capability versus toolkit version; detailed compatibility checks are lesson 33. No hardware-specific threshold is asserted here.

## 6. Native sampling, polling cadence and aliasing

A polling interval is how often the observer requests telemetry. A native sample window is the interval over which the device/driver summarizes activity. NVIDIA documents product-dependent windows ranging from roughly 1/6 second to one second for conventional utilization reporting. Do not assume a particular native period on an unidentified GPU. Repeated queries may retrieve overlapping windows, the same underlying sample, or miss short bursts. Requesting a shorter interval cannot force a finer native measurement. The loop sleeps between queries; query cost, scheduler delay and output buffering can change observed spacing.

```text
ILLUSTRATIVE (not measured):
wall time       0          1          2          3 s
poll             ^          ^          ^
activity      ___|###|______|###|______|###|___
             some short bursts may lie between observations
native windows: unknown alignment and duration
```

A timestamp in a device report is not proof of the underlying window boundaries. Capture a wall-clock UTC observation timestamp and monotonic start/end for each query. Wall time is useful for log correlation; monotonic differences avoid wall-clock jumps. Do not silently convert an unzoned vendor time to UTC. Verify its timezone on the actual environment, note any offset, clock correction or unresolved mapping. For same-host elapsed times use monotonic differences; for cross-host events use synchronized clocks and document uncertainty. A query's midpoint is an estimate of when it was observed, not when the driver sampled. Record elapsed and inter-query start differences, missing rows and timeout status. Multi-GPU rows from one iteration are not necessarily simultaneous.

The roadmap provides this bounded loop example. **Syntax demonstration only** in this lesson: in an authorized environment it may produce more than five rows, and Linux asynchronous diagnostic messages can interrupt CSV structure; never run it in the five-sample practical or on shared devices. `124` is expected when GNU timeout reaches its limit; other nonzero statuses can indicate failure, and `137` can indicate a kill. A timeout does not guarantee immediate termination of uninterruptible driver activity. No arbitrary process is signalled.

```bash
timeout 8s nvidia-smi --query-gpu=timestamp,index,utilization.gpu,utilization.memory,memory.used,memory.total --format=csv -l 1
```

The delivered practical uses five bounded one-shot queries instead, allowing independent status and monotonic timing for every attempt. One-shot invocation has process startup overhead and may cost more than a persistent query. It deliberately prioritizes measurement integrity, privacy and a hard count of attempts over low-overhead continuous monitoring. For production, obtain approval and evaluate supported management APIs and bounded retention in later modules; no background collector here.

## 7. Calculations and measurement reasoning

### 7.1 Equal-cadence displayed activity

**SIMULATED original example:** readings 10%, 90%, 20% at equal nominal one-second intervals. Mean = (10 + 90 + 20)/3 = 120/3 = 40%. This is the arithmetic mean of three displayed observations. It estimates a time-representative average only under appropriate equal-time representativeness assumptions; it is not exact GPU duty cycle. For unequal spacing, the simple mean still describes the sample set, but not a time-weighted result. A weighted estimate requires explicit interval weights and an assumption that each observation represents its assigned interval.

Example with independently assumed durations 1, 2, 1 seconds: (10×1 + 90×2 + 20×1)/(1+2+1) = 210/4 = 52.5%. This is a modeled estimate, not an automatic correction for unknown native windows. Never invent weights based solely on query timestamp gaps. Report the median and range when useful: sorted 10,20,90 gives median 20%, range 80 percentage points. A single 90% sample does not prove saturation.

### 7.2 Valid counts and missing data

Revised memory activity readings 15%, N/A. Known mean = 15/1 = 15%, valid coverage = 1/2 × 100 = 50%. Replacing N/A with zero gives 7.5%, an unsupported result. With zero valid values return `NA`, never divide by zero. Distinguish missing sample rows, missing fields, unsupported fields and malformed outputs; no successful observation is created by imputation. Comparing groups of different sizes, time spans or workload phases is descriptive unless comparability is demonstrated.

### 7.3 Occupancy and throughput

4,096 MiB / 8,192 MiB × 100 = 50%; 4,096 MiB = 4 GiB. Occupancy is computed only from a matched positive capacity and nonnegative used memory, with scope and time verified. A nominal remaining 4 GiB is not guaranteed allocatable. For 100 correct completed steps over 30 seconds, useful throughput = 100/30 ≈ 3.333 steps/s. If 100 equivalent correct steps complete in 15 seconds, rate = 6.667 steps/s, speedup = 30/15 = 2× and duration reduction = 50%. These are hypothetical equal-work examples, not a live benchmark.

### 7.4 Actual polling intervals and observer effect

**SIMULATED:** monotonic query starts at 0.00, 1.12, 2.31, 3.45, 4.60 s; differences 1.12,1.19,1.14,1.15 s. Mean difference = 4.60/4 = 1.15 s; range = 1.19 − 1.12 = 0.07 s. A five-sample set contains four inter-start intervals. The first-to-last span is not five seconds. Query duration is end minus start; it includes invocation and waiting, not only GPU sensor access. If a future approved experiment verifies correct steps at 300 ms baseline median and 315 ms monitored median, relative difference = (315−300)/300 ×100 = 5%. This alone does not isolate the observer effect; repeat equivalent work and account for scheduling, warm-up and variability. No performance overhead test is performed in the current exercise.

## 8. Laboratory admission and safety

Tier C, read-only, private authorized GPU environment, ordinary user, trusted executable, documented GPU ownership and no unrelated visible workload in the selected scope. Obtain the GPU model, driver/tool versions, accepted device index/UUID privately and supported field spellings/units from the lab owner and local help. Confirm timezone, expected observation duration, storage and CPU headroom and ongoing workload health. Do not start a workload just to produce readings. If missing GPU, missing tool, denied access, unsupported fields or unsafe visibility, use Fixture D. If thermal warnings, driver errors, responsiveness loss or operational impact occur, stop collection; do not attempt recovery by modifying hardware. Stop only the owned collector using Ctrl+C or its timeout. A stuck kernel operation requires supervisor escalation. Raw diagnostics may contain private data, so keep output in a private terminal and publish only reviewed sanitized records. No credentials, hostnames, raw UUIDs, unrelated PIDs or paths in the report.

## 9. Guided practical A — bounded structured device collector

Use Python 3 from the private lab. Before creating files, reuse the admitted private workspace setup from the module roadmap: verify ordinary-user identity, `pwd -P`, `df -Pk .`, `df -Pi .`, `free -h`, owner-approved headroom and storage budget; set `umask 077` and create a fresh directory. Keep sanitized evidence within the module’s 8 MiB cap. Save the following as `gpu_sample.py` in a private workspace. The operator must explicitly admit the environment and the selected device after checking local help and units, and must confirm its expected UUID privately. The expected UUID is entered without echo; do not pass it in a shell argument or record it. Run only if the approved UUID maps to the selected index and no unauthorized data can be returned. The missing-tool branch does not prompt. The collector makes at most five requests, spaced at least one second between starts (when a query takes longer it does not catch up by bursting). Each command has a two-second timeout. Use the external 20-second watchdog below, including prompt time, and stop immediately on command failure, unexpected stderr diagnostic or structural/identity mismatch. It streams each verified row, reports a partial result on later failure, and never prints raw stdout/stderr or UUIDs. The trusted tool is expected to return a small single-device CSV record; the post-capture size check is not a hard allocation cap. Do not use this on a hostile executable or unreviewed environment.

```python
import csv
import datetime as dt
import getpass
import io
import json
import os
import re
import shutil
import subprocess
import sys
import time
import warnings
from decimal import Decimal

FIELDS = "timestamp,index,uuid,utilization.gpu,utilization.memory,memory.used,memory.total"


def utc():
    return dt.datetime.now(dt.timezone.utc).isoformat(timespec="milliseconds")


def number(text, maximum=None):
    text = text.strip()
    if text in {"N/A", "[N/A]", "[Not Supported]", "[Not Available]"}:
        return {"value": None, "status": "unavailable"}
    if not re.fullmatch(r"[0-9]{1,12}(?:\.[0-9]{1,6})?", text):
        raise ValueError("invalid numeric field")
    value = Decimal(text)
    if maximum is not None and value > maximum:
        raise ValueError("numeric field outside range")
    return {"value": float(value), "status": "ok"}


def parse(text, index, expected_uuid):
    if len(text) > 4096:
        raise ValueError("unexpected output size")
    rows = list(csv.reader(io.StringIO(text), strict=True))
    if len(rows) != 1 or len(rows[0]) != 7:
        raise ValueError("not one complete device row")
    stamp, idx, uuid, gpu, mem, used, total = map(str.strip, rows[0])
    if idx != index or uuid != expected_uuid:
        raise ValueError("identity mismatch")
    # Strict common timestamp form; unsupported formats require manual review.
    if not re.fullmatch(r"\d{4}/\d{2}/\d{2} \d{2}:\d{2}:\d{2}(?:\.\d{1,6})?", stamp):
        raise ValueError("unexpected timestamp")
    dt.datetime.strptime(stamp, "%Y/%m/%d %H:%M:%S" + (".%f" if "." in stamp else ""))
    metrics = {"gpu_pct": number(gpu, 100), "memory_activity_pct": number(mem, 100),
               "used_mib": number(used), "total_mib": number(total)}
    u, t = metrics["used_mib"]["value"], metrics["total_mib"]["value"]
    if t is not None and (t <= 0 or (u is not None and u > t)):
        raise ValueError("incompatible capacity")
    return {"device_alias": "GPU-A", "vendor_timestamp_unzoned": stamp, **metrics}


def main():
    if os.geteuid() == 0 or len(sys.argv) != 3 or sys.argv[1] != "private-gpu-approved":
        print("REFUSED: ordinary user and admitted private GPU required")
        return 2
    index = sys.argv[2]
    if not re.fullmatch(r"0|[1-9][0-9]{0,5}", index):
        print("REFUSED: reviewed numeric index required")
        return 2
    tool = shutil.which("nvidia-smi")
    if not tool:
        print("BLOCKED: nvidia-smi unavailable; use Fixture D")
        return 3
    if not sys.stdin.isatty():
        print("REFUSED: private interactive terminal required")
        return 2
    try:
        with warnings.catch_warnings():
            warnings.simplefilter("error", getpass.GetPassWarning)
            expected = getpass.getpass("Privately enter admitted device UUID: ")
    except (getpass.GetPassWarning, EOFError, OSError, KeyboardInterrupt):
        print("REFUSED: private no-echo input unavailable or cancelled")
        return 2
    if not re.fullmatch(r"(?:GPU|MIG)-[A-Za-z0-9/-]{1,128}", expected):
        print("REFUSED: unrecognized device identifier format")
        return 2
    print(json.dumps({"event": "start", "utc": utc(), "planned_attempts": 5}), flush=True)
    complete = 0
    previous = None
    code = 0
    try:
        for i in range(1, 6):
            if previous is not None:
                time.sleep(max(0, 1 - (time.monotonic() - previous)))
            wall_start, start = utc(), time.monotonic()
            spacing = None if previous is None else start - previous
            previous = start
            try:
                result = subprocess.run([tool, "-i", index, "--query-gpu=" + FIELDS,
                                         "--format=csv,noheader,nounits"],
                                        capture_output=True, text=True, encoding="utf-8",
                                        timeout=2, env={**os.environ, "LC_ALL": "C"})
                end = time.monotonic()
                if result.returncode != 0:
                    print(json.dumps({"attempt": i, "status": "query_failed",
                                      "returncode": result.returncode}), flush=True)
                    code = 4
                    break
                if result.stderr.strip():
                    print(json.dumps({"attempt": i, "status": "unexpected_diagnostic"}), flush=True)
                    code = 4
                    break
                row = parse(result.stdout, index, expected)
            except (subprocess.TimeoutExpired, OSError, ValueError, csv.Error):
                print(json.dumps({"attempt": i, "status": "query_or_validation_failed"}), flush=True)
                code = 4
                break
            row.update(attempt=i, status="ok", collector_start_utc=wall_start,
                       collector_end_utc=utc(), query_seconds=end-start,
                       inter_start_seconds=spacing)
            print(json.dumps(row, allow_nan=False), flush=True)
            complete += 1
    except KeyboardInterrupt:
        code = 130
    finally:
        print(json.dumps({"event": "end", "utc": utc(), "valid_rows": complete,
                          "status": "complete" if complete == 5 else "partial"}), flush=True)
    return code


if __name__ == "__main__":
    sys.exit(main())
```

```bash
# 0 is illustrative; replace with the privately verified index before running.
# Enter the approved UUID promptly; the watchdog includes the prompt time.
timeout -k 1s 20s python3 gpu_sample.py private-gpu-approved 0
rc=$?
printf 'collector_exit=%s\n' "$rc"
```

Expected outcomes: 0 = five structurally valid rows (individual metrics may be unavailable); 2 = refusal; 3 = no tool; 4 = query/validation failure with partial evidence; 130 = caught interruption during sampling. The outer watchdog can return 124 or 137, and an abrupt termination may omit the end record; retain already emitted rows and mark incomplete. Do not count `start`, `end`, or error records as GPU observations. Python may report negative subprocess return codes for signals; they are not vendor-specific statuses. On failure do not repeat indefinitely. If the selected UUID changes, do not combine samples. The parser accepts one common timestamp form and a conservative set of missing-value strings; unsupported formats require manual review, not permissive coercion. The collector uses JSON lines internally to attach status metadata to validated CSV readings. For the learner report create a sanitized table (below); no requirement to retain raw CSV. No temporary raw files are created; retain sanitized records only for the approved duration. The operator—not the script—validates permissions, unit labels, workload scope and whether the correct physical/partition device is admitted.

| Row | UTC start/end | Vendor time + timezone status | Alias | GPU % + status | Memory activity % + status | Used/total MiB + statuses | Query seconds | Inter-start seconds | Progress + status |
|---|---|---|---|---|---|---|---|---|---|
| 1–5 | Actual or unknown | Unzoned until verified | GPU-A | value or unavailable | value or unavailable | values or unavailable | measured | NA for first | independent or unknown |

Manually reconcile row count, actual cadence, valid counts, occupancy, timezone and process-attribution gaps. The optional private process query is separate in time; do not pretend it sampled every device row. Reuse Lesson 12 only for the known owned existing PID and with verified mapping. Record baseline workload, exact model/driver/tool version, unit confirmation, no changes, timeout status and functional progress (unknown if not available). If fewer than five valid rows, retain partial evidence and complete the offline path. If any metric is unavailable, publish coverage. An exit 0 is not proof of GPU performance or application success.

## 10. Guided practical B — original Fixture D, fully offline

No actual GPU recording was supplied. These five records are **SIMULATED**. Polling intervals are fictional equal one-second intervals; stage values model a nonoverlapped toy pipeline. Preserve the original dataset exactly; do not relabel it as observed.

| sample | GPU activity % | memory activity % | used MiB | total MiB | temp °C | loader ms | compute proxy ms | note |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| 1 | 10 | 5 | 4096 | 8192 | 55 | 200 | 100 | loader-wait case |
| 2 | 90 | 30 | 4096 | 8192 | 56 | 200 | 100 | burst; sampled activity varies |
| 3 | 20 | 8 | 4096 | 8192 | 56 | 200 | 100 | loader-wait case |
| 4 | 55 | 15 | 4096 | 8192 | 57 | 50 | 100 | revised case |
| 5 | 65 | N/A | 4096 | 8192 | 57 | 50 | 100 | memory activity unsupported in sample |

For reproducibility, represent those records in a fixed-schema Python list. Save as `gpu_fixture.py`. This code uses no GPU, network, files or process inspection. The validator requires precisely five ordered samples with the expected schema, finite nonnegative values, bounded percentages, a positive capacity and support for explicitly unavailable memory activity. The two phases are defined by sample index per fixture, not inferred from the utilization values. Real CSV reports require a separate validated ingestion schema; do not feed raw GPU output to this calculator.

```python
from math import isfinite
from statistics import mean, median

# SIMULATED original Fixture D (sample, GPU%, memory%, used MiB, total MiB,
# temperature C, loader ms, compute proxy ms, note)
ROWS = [
    (1, 10, 5, 4096, 8192, 55, 200, 100, "loader-wait case"),
    (2, 90, 30, 4096, 8192, 56, 200, 100, "burst; sampled activity varies"),
    (3, 20, 8, 4096, 8192, 56, 200, 100, "loader-wait case"),
    (4, 55, 15, 4096, 8192, 57, 50, 100, "revised case"),
    (5, 65, None, 4096, 8192, 57, 50, 100, "memory activity unsupported in sample"),
]


def numeric(v, maximum=None):
    return (type(v) in (int, float) and 0 <= v <= 10**12 and isfinite(v)
            and (maximum is None or v <= maximum))


def validate(rows):
    if not isinstance(rows, (list, tuple)) or len(rows) != 5:
        raise ValueError("five samples required")
    for i, r in enumerate(rows, 1):
        if not isinstance(r, (list, tuple)) or len(r) != 9:
            raise ValueError("invalid row shape")
        s, g, a, u, t, temp, load, compute, note = r
        if type(s) is not int or s != i or not isinstance(note, str):
            raise ValueError("invalid sample identity")
        if not numeric(g, 100) or (a is not None and not numeric(a, 100)):
            raise ValueError("invalid activity")
        if not numeric(u) or not numeric(t) or t <= 0 or u > t:
            raise ValueError("invalid memory values")
        if not all(numeric(x) for x in (temp, load, compute)) or load+compute <= 0:
            raise ValueError("invalid teaching model value")


def known(values):
    xs = [x for x in values if x is not None]
    return (mean(xs) if xs else None, len(xs), len(values))


def analyze(rows):
    validate(rows)
    out = []
    for phase, subset in (("initial", rows[:3]), ("revised", rows[3:])):
        gpu = [r[1] for r in subset]
        durations = [r[6]+r[7] for r in subset]
        out.append({"phase": phase, "gpu_mean": known(gpu),
                    "gpu_median": median(gpu), "gpu_range_pp": max(gpu)-min(gpu),
                    "memory_mean": known([r[2] for r in subset]),
                    "occupancy_pct": [100*r[3]/r[4] for r in subset],
                    "model_steps_per_s": 1000*len(subset)/sum(durations),
                    "model_mean_step_ms": mean(durations)})
    return out


if __name__ == "__main__":
    import json
    print(json.dumps({"evidence": "SIMULATED", "phases": analyze(ROWS)}, indent=2))
```

Run `python3 gpu_fixture.py`. The actual program performs arithmetic on fictional records; its output is **CALCULATED from SIMULATED inputs**. `None` maps to JSON null, which is unavailable, not 0.

| Calculated result | Initial (samples 1–3) | Revised (samples 4–5) |
|---|---:|---:|
| GPU mean and valid count | 40%, 3/3 | 60%, 2/2 |
| GPU median | 20% | 60% |
| GPU range | 80 pp | 10 pp |
| Memory activity mean and valid count | 43/3 = 14.333…%, 3/3 | 15%, 1/2 |
| Memory occupancy at every sample | 50% | 50% |
| Modeled mean step time | 300 ms | 150 ms |
| Modeled throughput | 3.333… steps/s | 6.666… steps/s |

The modeled loader stage changes from 200 to 50 ms while compute proxy stays 100 ms. The modeled step-rate ratio is 2.0. The sampled GPU activity mean rises 20 percentage points (50% relative), but neither proves the real training speedup or a measured GPU duty cycle. Memory activity coverage drops to 50%. Do not compare the memory means as if equally complete. The stage values are not actual application progress or actual GPU operations. No hardware inference from the temperature values alone.

## 11. Six engineering investigations (all SIMULATED)

| Scenario | Evidence and plausible explanations | Independent next check and decision |
|---|---|---|
| Bursty training | 10,90,20% activity; 50% occupied. CPU loader, storage, scheduling, synchronization or sampling aliasing possible. | Match actual correct steps, loader timings, owned CPU/I/O and PSI. No GPU purchase or batch change based on this alone. |
| Memory retained between requests | Device used 6 GiB of 8 GiB with low activity. Allocator cache, live weights, another context or leak possible. | Compare approved app allocation and reserved metrics over comparable request counts. No cache clearing/reset. |
| Compute process report empty | Successful empty query but device activity 70%. Graphics, MPS, partition/namespace or transient context possible. | Verify query scope, local help and authorized context inventory. Do not conclude other users are running or idle. |
| PID match doubtful | Driver returns PID 2100; container shows a PID 2100 with uncertain start time. | Withhold attribution until namespace/lifetime mapping is established by authorized owner. Never signal this PID. |
| Missing utilization | Memory used valid; GPU activity N/A in a partition/WSL. | Record unknown and use independently verified workload progress; check version-specific support. |
| Inference slowdown | Same displayed 85% activity before/after, latency 100→200 ms. Different batch size, request mix, queues or kernels possible. | Match correct response count, request size, concurrency, latency distribution and error rate. Escalate only with evidence. |

In every case, distinguish a symptom from a suspected contributing factor and from a verified cause. Monitoring is not remediation. If an authorized team proposes a change later, record baseline, one variable, fixed work and correctness, budget, owner, rollback and stop criteria; verify recovery using functional and performance checks. Preserve relevant evidence before any authorized restart. No remediation is executed here. GPU instance costs can continue while activity is low; measure useful output per billed interval and account for allocation, idle periods and service quality before optimizing. Do not infer monetary savings from utilization alone.

## 12. Evidence report and common mistakes

A defensible report contains environment and authorization, exact query and verified schema/units, device alias and scope, tool/driver/model (if known), UTC start/end and vendor timezone status, five attempted rows with per-field availability, actual spacing, native window limitations, separate process-query status and alias mapping status, calculation denominators, independent correct-work evidence and competing hypotheses. Include terminal status, partial result or cleanup outcome. For the offline route label all source records SIMULATED, all arithmetic CALCULATED, application progress unknown, and actual hardware/tool checks BLOCKED or PENDING. Never promote a synthetic dataset to recorded evidence. Preserve only approved sanitized data. If retaining files, use private workspace permissions and delete only the files you created when retention ends; no blanket cleanup or shared-directory deletion.

| Mistake | Correction |
|---|---|
| PID equality is proof of job identity | Match namespace, lifetime and approved ownership |
| All device memory is explained by process rows | Different scope/accounting and missing entries prevent this assumption |
| One-second polling is a one-second hardware window | Verify native semantics and actual cadence; aliasing remains |
| One mean equals exact duty cycle | Mean describes observed samples, not complete continuous history |
| Missing metric = 0 | Preserve unavailable and valid count |
| Successful command proves correct workload | Verify useful completed work independently |
| Average device activity across unlike devices | Establish comparable scope and definition first |
| Faster polling always improves diagnosis | Evaluate overhead, resolution and information gain |
| Kill the PID with highest memory | No process termination; ownership and operational impact must be established outside this lesson |

## 13. Independent exercises and answer guide

1. Given GPU activity 10,90,20, calculate mean, median and range; state the native window limitation.
2. Given revised memory readings 15 and N/A, compute valid mean and coverage; explain why 7.5% is wrong.
3. Given 4096 MiB used /8192 MiB total, compute occupancy and nominal remainder in GiB; explain why not guaranteed allocatable.
4. Given five monotonic starts 0,1.12,2.31,3.45,4.60 seconds, compute four intervals, mean and range; explain why device timestamp isn't sufficient.
5. A compute query returns no rows, but GPU activity is 90%. Give three hypotheses and a non-invasive check. Explain why killing a process is not justified.
6. Given the synthetic process table in section 3, compute known compute-memory sum and coverage; explain why it cannot be reconciled exactly with device memory.used.
7. Modify a copy of the offline fixture by making both revised memory activity fields None. Predict output and run it. Then set an activity to 101 or capacity to zero; verify rejection. Do not modify the original fixture.
8. Produce a sanitized five-row diagnostic report from Fixture D or the admitted collector. Compare modeled initial/revised step rates, distinguish measurement vs simulation, list two competing hypotheses, and identify missing evidence before declaring a root cause.

**Answer guide:** (1) 40%, 20%, 80 pp; native windows may overlap/miss bursts. (2) 15%, 50%; N/A is not zero. (3) 50%, 4 GiB nominal; reserved/fragmented/concurrent allocations may prevent use. (4) 1.12,1.19,1.14,1.15 s; mean 1.15 s, range 0.07 s; query and native timing differ. (5) graphics-only contexts, MPS attribution, short-lived context, virtualized scope or unsupported query; verify successful status, scope, local support, known job progress. (6) 3072 MiB, 1/2 = 50% coverage; missing values and distinct accounting. (7) null,0,2 for the revised mean tuple; invalid values raise ValueError. (8) 300→150 ms, 3.333→6.667 steps/s, 2× model speedup, no real workload claim; missing actual stage timings, native coverage, verified correctness and independent resource measures. A valid report retains units, status, scope, timing and privacy limits and does not fabricate actual PIDs or GPU measurements.

## 14. Mastery gate and downstream reuse

Before advancing, independently explain device/context/process differences and PID reuse; select supported fields without exposing raw identifiers; compute mean, coverage, occupancy and cadence correctly; explain aliasing and native-window uncertainty; distinguish missing/denied/empty/zero; produce the five-row table or exact offline analysis; justify a diagnostic next step without changing the system. Critical failures: unauthorized process enumeration, reset, scope substitution, replacing N/A with zero, fabricated observed evidence or unbounded polling. Correct and repeat the safe exercise before progressing. Live competence requires a separately authorized supported GPU and verified observations; offline completion establishes only analysis competence. Lesson 31 reuses the device identity and scope for topology; 32 compares vendor-specific tools; 33 establishes compatibility; later AI workload pipeline and bottleneck investigations reuse aligned progress and sample records. No topology measurement, driver installation, training or deployment is introduced here.
