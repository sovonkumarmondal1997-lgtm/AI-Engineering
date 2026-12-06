# 29 — nvidia-smi: GPU Inventory, Utilization, Memory and Temperature

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `05-Linux-Performance-Monitoring-and-Troubleshooting/`  
**Subcategory:** `SC08-GPU-Monitoring-and-Accelerator-Compatibility/`  
**Study sequence:** Filename 29; scheduled file 29 of 66.  
**Level:** Beginner to advanced foundational GPU resource observation.

## 1. Purpose, prerequisites and learning outcomes

Imagine that a machine-learning training job reports a GPU with 8 GiB of device memory, of which 4 GiB is used. GPU activity is 20%, memory activity is 8%, and a batch arrives slowly. Which of these numbers tells you how much memory is occupied? Which tells you whether computation is happening? Which tells you how many correct training steps the job completes every second? They answer different questions. The purpose of this lesson is to learn to inventory and interpret the GPU using supported NVIDIA management interfaces, not to infer application throughput from a dashboard percentage.

Reuse the earlier Computer and Digital Foundation module `16-GPU-and-AI-Accelerator-Architecture/`, particularly its lessons on streaming multiprocessors (SMs), warps, VRAM and memory hierarchy, host/device transfer, GPU kernels, CUDA/ROCm runtime layers, training/inference profiles and utilization/VRAM diagnosis. Review the earlier lesson if you cannot explain a kernel or a GPU memory allocation in your own words. This lesson does not redesign those topics.

| Prerequisite | Reused knowledge |
|---|---|
| [01 — Resource model](../SC01-Performance-Fundamentals-and-System-Baselines/01-resource-model-cpu-memory-storage-network-and-accelerators.md) | Resource and workload boundaries |
| [02 — Measurement baselines](../SC01-Performance-Fundamentals-and-System-Baselines/02-measurement-baselines-units-sampling-and-observer-overhead.md) | Units, sampling, evidence types |
| [17 — Hardware inventory](../SC05-Hardware-Inventory-Kernel-Errors-and-Device-Health/17-lsblk-lspci-lsusb-and-hardware-inventory.md) | Device identity, enumeration and driver association |
| [27 — Thermal awareness](../SC05-Hardware-Inventory-Kernel-Errors-and-Device-Health/27-sensors-temperature-and-thermal-throttling-awareness.md) | Sensor location and model-specific limits |
| [28 — Drive health](../SC05-Hardware-Inventory-Kernel-Errors-and-Device-Health/28-smartctl-nvme-smart-log-and-drive-health-awareness.md) | Health telemetry versus performance, unsupported metrics |
| [24 — Cgroups](../SC07-Resource-Limits-and-Pressure-Monitoring/24-cgroup-resource-limits-cpu-memory-and-oom-events.md) | Host CPU and RAM restrictions |

By the end, identify the presented GPU and driver, explain NVML, distinguish device memory capacity/occupancy, kernel activity and memory activity, interpret temperature/power/clock/P-state measurements, compute comparable occupancy and sample means, record visibility limitations, and formulate a testable bottleneck hypothesis. No accelerator purchase, installation, configuration or workload creation is required. Completion of an offline exercise establishes analytical competency, not live-GPU competency.

## 2. GPU architecture and workload observation

A GPU executes many threads using groups of processing units. A kernel is a function executed on the device. Launches, memory operations and transfers are coordinated by application/runtime/driver components. VRAM (video or device memory) holds data such as weights, activations, optimizer state, temporary buffers and caches on a discrete accelerator. Integrated or coherent-memory designs may have different accounting semantics. Use the prior architecture lessons for thread/block scheduling and memory-hierarchy details.

A training step might involve reading data from storage, CPU decoding and preprocessing, assembling a batch, transferring data, launching GPU kernels, communicating gradients and recording results. Some stages can overlap. During CPU waiting, the GPU can hold large tensors while doing little computation. During a small kernel, at least one execution unit may be busy while most remain unused. Conversely, continuous kernel execution can be memory-bound or dominated by inefficient work. These possibilities explain why a single utilization percentage is not a measure of computational efficiency.

```text
Storage -> CPU loader -> Host memory -> Host/device transfer -> GPU kernels
                             |                  |                  |
                         CPU/RAM metrics      bus activity       GPU activity
                                                                  |
                                               GPU memory <-------+
                                             weights/buffers/cache
```

Every observation needs a scope: physical device, visible virtual device, partition, process, whole host, or application. A device-level number includes activity in the measured device scope, not automatically one selected training job. The application provides independent useful progress: examples/s, tokens/s, correct steps/s, latency, completed requests and error rate.

## 3. NVIDIA management architecture

`nvidia-smi` is the NVIDIA System Management Interface, a command-line tool for supported NVIDIA devices. Much of its functionality comes from NVIDIA Management Library (NVML). On supported systems, NVML communicates through driver-managed interfaces to obtain device identity, state, counters and sensor readings. The utility formats data; it does not measure the internal execution of every application instruction. The exact metric support depends on the GPU, driver, firmware, operating system, partitioning and visibility.

```text
Physical or presented NVIDIA accelerator
        | hardware telemetry / firmware
        v
NVIDIA driver and management interfaces
        |                  |
        v                  v
      NVML             CUDA driver/runtime -> application kernels
        |
        v
  nvidia-smi -> selected report -> engineering interpretation
```

Management and computation are different paths. A working management query provides evidence that some management interface is usable. It is not proof that the correct CUDA runtime library, framework build, device architecture, permissions or application dependencies are available. Conversely, certain management fields can be missing while computation remains supported. The correct framework and compatibility tests are downstream in lesson 33; no installation or compute test in this lesson.

| Layer | Evidence | What remains unknown |
|---|---|---|
| PCI/device inventory | Device appears in permitted topology | Driver and compute readiness |
| Driver | Expected association/version | Application/library compatibility |
| Management utility | Selected query returns supported data | Actual correct compute execution |
| CUDA toolkit | Compiler/toolkit version if present | Framework runtime compatibility |
| Application | Verified results and completed useful work | Scaling and performance under other workloads |

The utility's text/CSV formatting and field set may change across releases. For durable automation, review the installed help, use a version-aware schema and prefer the supported programmatic management API where appropriate. Building a monitoring agent is outside this lesson.

## 4. Device identity, visibility and driver information

Use the model name for documentation and capability lookup, not as a unique identifier. An index is the current driver enumeration number (starting at zero), not a permanent device name. Driver ordering may change after reboot, replacement or configuration change. UUIDs and PCI bus addresses can provide stronger local correlation when the scope is appropriate; partition and virtual device identifiers must be interpreted using their respective rules. Retain identifiers only in authorized local evidence; publish aliases such as GPU-A, and redact raw UUIDs, bus addresses, host identifiers, serials and unrelated process details.

| Identifier | Meaning | Limitation |
|---|---|---|
| `index` | Current management-device index | May change across enumerations |
| `name` | Reported model/product name | Many devices share model name |
| `uuid` | Device or relevant partition identifier | Sensitive; not a workload identifier |
| `pci.bus_id` | PCI address in visible topology | Virtual or shared relationships may complicate mapping |
| `driver_version` | Driver version where supported | Not toolkit or framework version |

Older summary displays often label a driver-supported CUDA version as `CUDA Version`; newer documentation introduces `CUDA UMD Version` and `KMD Version` labels in place of older labels. Preserve the installed tool's actual header and meaning. The displayed CUDA capability is driver-reported; it is not proof that `nvcc`, CUDA toolkit, PyTorch or TensorFlow is installed, nor that every application for that version will run. CUDA minor-version and forward-compatibility rules have specific conditions. Do not attempt to repair a mismatch by installing a driver blindly, especially inside WSL or a container.

| Environment | Visibility limitation |
|---|---|
| Native Linux | Device and driver support, permissions and hardware generation matter |
| VM | Passthrough or virtual GPUs may expose only a subset of devices/metrics |
| Container | Device selection and driver capabilities determine access; utility/NVML and compute support are distinct; visible indices may differ from host view |
| WSL 2 | Management features can be limited; host Windows driver provides CUDA integration |
| MIG | Supported hardware can be divided into instances with distinct compute/memory resources; standard GPU/memory activity queries can be unsupported in MIG mode; not every parent metric is supported per instance |
| MPS | Multiprocess sharing and process-local views may complicate attribution; consult installed version |
| CPU-only lab | Missing tool or no visible GPU is a valid outcome; physical host inventory remains unknown |

CUDA application enumeration and management-tool enumeration are distinct. Application visibility controls such as `CUDA_VISIBLE_DEVICES` are not a substitute for verifying the management scope, and must not be used as a security boundary. Do not change them for this practical. Device-level data from a shared server may contain activity of other users; refrain from collection unless the whole observed scope is authorized.

## 5. Command syntax and read-only report selection

Run only in an admitted local/private GPU environment. The following examples are syntax study elsewhere. Check the installed tool's help and version first. `-L` lists visible GPUs and identifiers; a successful command must still be checked for meaningful content. A plain `nvidia-smi` summary may display process details, so it is not required. A selected GPU query limits columns and avoids the general process table.

| Command or option | Purpose |
|---|---|
| `command -v nvidia-smi` | Find utility in trusted PATH; does not probe hardware |
| `nvidia-smi -L` | List management-visible NVIDIA GPUs, including sensitive identifiers |
| `nvidia-smi --help-query-gpu` | Inspect field names and local definitions |
| `--query-gpu=field1,field2` | Select comma-separated GPU fields |
| `--format=csv` | Tabular output with headers and units by default |
| `-i ID` | Select one approved visible device with verified identity |
| `--format=csv,noheader,nounits` | Optional machine-oriented format; only with separately recorded verified schema and units |
| `-l 1` | Repeat at requested polling interval; bounded sampling is taught in lesson 30 |

The roadmap's primary query is:

```bash
nvidia-smi --query-gpu=index,name,memory.total,memory.used,utilization.gpu,temperature.gpu --format=csv
```

Only after checking installed field definitions, a separately bounded optional query can add driver, memory activity, power, clocks and P-state:

```bash
timeout -k 1s 5s nvidia-smi --query-gpu=index,driver_version,utilization.memory,power.draw,clocks.current.graphics,clocks.current.sm,clocks.current.memory,pstate --format=csv
```

Field aliases and availability differ. If a field name is invalid, the entire query may fail. Select supported fields based on installed help; mark other fields unavailable. A field returning `N/A` is not a numerical zero. Even exit status zero cannot prove that all fields were supported. Preserve header, units, sample timestamp and exact command; do not guess column positions or split arbitrary CSV with a naïve comma split. Optional queries have different measurement instants; do not pretend they are atomic with the primary query. Do not execute setting, reset, persistence, compute-mode, clock or power-limit changes.

## 6. Memory capacity, occupancy and actual GPU activity

### 6.1 What each reported metric means

| Metric | Unit | Meaning | Not equivalent to |
|---|---|---|---|
| `memory.total` | MiB in typical CSV | Reported framebuffer/device memory capacity in scope | Nominal marketed capacity or host RAM |
| `memory.used` | MiB | Reported used device memory | Bytes necessarily required by active kernels |
| `memory.free` | MiB | Reported available device memory | Guaranteed allocatable tensor size |
| `memory.reserved` (if supported) | MiB | Reserved device memory | Application allocations alone |
| `utilization.gpu` | % | Recent sampling fraction with kernel execution | SM occupancy, peak FLOPS, useful throughput |
| `utilization.memory` | % | Recent fraction of device-memory read/write activity | Percent capacity used, bandwidth utilization, GB/s |
| `temperature.gpu` | °C | Reported GPU temperature at defined location | Maximum temperature of all components |
| `power.draw` | W | Device/board power reading according to local definition | Total machine power or energy per job |
| `clocks.current.*` | MHz | Reported current frequency for a named clock domain | Guaranteed frequency, FLOPS or throughput |
| `pstate` | P-number | Current reported performance state | Percentage of computational capacity |

Framebuffer capacity may differ from the marketed number because of reserved memory, ECC and platform accounting. A device can include driver overhead, context allocations and framework caching. `memory.total - memory.used` is an arithmetic remainder, not necessarily the reported free amount; use reported free/reserved fields when supported. Memory fragmentation, allocation policy, competing work, partition size and runtime requirements affect whether a large allocation succeeds. Framework-specific allocated and reserved values are not identical to management totals.

### 6.2 Worked calculations

Use the roadmap's illustrative values: reported total 8,192 MiB, used 4,096 MiB.

$$\text{occupancy}=\frac{4096}{8192}\times100=50\%.$$

1 MiB = 1,048,576 bytes; 8,192 MiB = 8 GiB = 8,589,934,592 bytes. 4,096 MiB = 4 GiB = 4,294,967,296 bytes. The arithmetic remainder is 4,096 MiB, not a guaranteed allocation. A simultaneous display of GPU activity 20% and memory activity 8% does not alter the 50% occupancy. Neither percentage can be added to the other or multiplied by advertised peak FLOPS to obtain actual FLOPS.

For NVIDIA's conventional NVML utilization definitions, the underlying product-dependent interval can be roughly 1/6 second to 1 second. Kernel activity indicates that one or more kernels executed during the sampling fraction, not how many SMs were occupied or how much arithmetic occurred. Memory activity indicates activity time in global/device memory, not how close bytes/s came to peak bandwidth. A GPU can have high activity with low useful throughput. If you need actual FLOPS, bandwidth or SM efficiency, use appropriate profiling tools and architecture-specific events in a later stage with explicit authorization. Do not infer these from `nvidia-smi` alone.

## 7. Temperature, power, clocks and performance states

Use the thermal principles of lesson 27. A GPU sensor may report core temperature, not memory junction or hotspot temperature. Hardware, model, firmware and sensor labels determine valid thresholds; there is no universal safe GPU temperature. A rising temperature and falling clock are a hypothesis about throttling. Power limits, workload demand, idle policy, current limits, frequency management and sampling phase can also explain frequency changes. Need independent event/reason evidence, exact device documentation and workload progress before asserting throttling. Stop if any real thermal or hardware warning is observed; follow authorized owner procedures rather than changing protections.

Power is energy per unit time. 1 W = 1 J/s. If a hypothetical board consumed a constant 120 W for 10 s, it would use 1,200 J = 0.3333 Wh. A single reported value does not establish that constant power, nor include CPU, fans and networking outside its measurement scope. Depending on the GPU, reported board power may be instantaneous or averaged; use the actual field definition and distinguish board from module or memory-subsystem power. Compare energy per correct step only with appropriate integration, comparable work and power scope. No power measurements are supplied by Fixture D.

Clock frequency is cycles per second: 1,500 MHz = 1.5 GHz = 1.5 billion cycles/s for that clock domain. Graphics, SM and memory clocks may differ. Memory-clock MHz does not by itself state effective memory bandwidth or transfers/s; protocol and bus width matter. Lower clock during a quiet phase is not itself a fault. P-states are discrete device performance states: commonly P0 denotes the highest performance state and higher-numbered states indicate lower performance states, with supported states varying. P0 is not 100% utilization, and P8 is not 8% activity. Application performance must be independently measured.

## 8. Sampling and diagnostic evidence

A query has a collection timestamp; the utilization field summarizes a hardware/driver-defined recent window. Polling once each second does not force the underlying sample boundaries to coincide. Queries can overlap earlier native windows, duplicate values or miss short bursts. Even a single selected CSV query is not guaranteed to obtain all fields at one identical instant. Record start/end UTC, scope, driver/tool version, model, raw units, observed success/failure, field status and workload phase. Missing data is unknown. Equal-cadence descriptive mean of displayed values is not exact GPU duty cycle over the complete elapsed interval.

If a recorded sample is supplied, preserve its provenance, device and timestamp. `OBSERVED` means you ran the command and checked its evidence, `RECORDED` requires known origin, `SIMULATED` means invented teaching data, `CALCULATED` means arithmetic from labeled inputs, and `HYPOTHESIS` needs an independent test. `UNAVAILABLE` is not zero. No actual GPU recording is supplied in this lesson. Never relabel Fixture D.

Useful work example: if a job completes 120 correct records in 4 seconds, throughput is 30 records/s. If a new version produces 100 correct records in 4 seconds, throughput is 25 records/s, a decrease of (25−30)/30 = −16.67%. A higher GPU utilization in the new version would not change that conclusion. Fix work, output correctness and timing boundaries before comparisons. A controlled optimization or pipeline experiment is downstream, not permission to launch GPU work here.

## 9. Laboratory admission and safety

Use an ordinary user, trusted local commands, an owned/authorized disposable Linux environment, and explicit permission for **all visible GPU telemetry** in this practical. If this is a shared GPU server or cloud instance with unknown ownership, use the offline route. No GPU purchase, remote instance provisioning, paid API, stress test, benchmark, artificial heat load, driver installation, GPU reset, clock/power adjustment, process termination or configuration change. Do not access other users' process reports. Stop on hardware warning, timeout, missing device, permission denial or unknown scope. Do not escalate privileges or change visibility settings. Keep raw identifiers private. Review exact command and available fields before collecting. The two script paths are independent.

## 10. Guided practical A — bounded live inventory

**Goal:** inventory existing, authorized GPU resources without launching work. Requires Bash, `date`, `mktemp`, `timeout` (GNU), and installed compatible `nvidia-smi` for the live route. Save the following as `gpu-inventory.sh` in your own private lab directory. Inspect it before running. The admission flag is a declaration of the already-verified scope, not proof of authorization. The first interactive gate prevents querying unapproved visible devices. The second allows private review of the temporary device list and installed field help using another terminal; if unsure, refuse. No process listing is requested. Command timeout and per-file cap are safeguards, not guarantees against a wedged kernel/device. The raw list/help files are removed during normal cleanup. Do not publish the unsanitized query if a model string or diagnostic exposes identifying information.

```bash
#!/usr/bin/env bash
set -euo pipefail
export LC_ALL=C TZ=UTC
if (( EUID == 0 )) || [[ $# != 1 || ${1-} != --admitted ]]; then
    echo 'REFUSED: ordinary user and explicit lab admission required' >&2
    exit 2
fi
printf 'start_utc=%s\n' "$(date -u +%FT%TZ)"
trap 'rc=$?; printf "end_utc=%s status=%s\n" "$(date -u +%FT%TZ)" "$rc"' EXIT
if ! command -v nvidia-smi >/dev/null; then
    echo 'UNAVAILABLE: nvidia-smi not found; use Fixture D'
    exit 3
fi
command -v timeout >/dev/null || { echo 'UNAVAILABLE: timeout'; exit 3; }
# No query until the operator has verified that every visible GPU is authorized.
# These checks are intentionally interactive; never answer for the operator.
read -r -t 30 -p 'All visible GPU telemetry is private/authorized? Type yes: ' answer || exit 2
[[ $answer == yes ]] || exit 2
# Limit per-file size; use a private temporary directory for raw identifiers.
umask 077
work=$(mktemp -d)
cleanup() {
    rc=$?
    trap - EXIT
    if ! rm -f -- "$work/list" "$work/help" "$work/query" || ! rmdir -- "$work"; then
        echo 'CLEANUP_FAILED: inspect the exact private directory locally' >&2
        rc=4
    fi
    printf 'end_utc=%s status=%s\n' "$(date -u +%FT%TZ)" "$rc"
    exit "$rc"
}
trap cleanup EXIT
(ulimit -f 256; timeout -k 1s 5s nvidia-smi -L > "$work/list" 2>&1) || { echo 'UNAVAILABLE: list query failed'; exit 3; }
[[ -s $work/list ]] || { echo 'UNAVAILABLE: empty list'; exit 3; }
(ulimit -f 256; timeout -k 1s 5s nvidia-smi --help-query-gpu > "$work/help" 2>&1) || { echo 'UNAVAILABLE: field help failed'; exit 3; }
# Keep UUIDs private. Review these files locally only within the admitted scope.
printf 'Review locally (do not share raw identifiers): %s/list and %s/help\n' "$work" "$work"
read -r -t 60 -p 'Verified list, six field names, units and device scope? Type yes: ' answer || exit 2
[[ $answer == yes ]] || exit 2
fields=index,name,memory.total,memory.used,utilization.gpu,temperature.gpu
if (ulimit -f 256; timeout -k 1s 5s nvidia-smi --query-gpu="$fields" --format=csv > "$work/query" 2>&1); then
    [[ -s $work/query ]] || { echo 'UNAVAILABLE: empty query'; exit 3; }
    echo 'QUERY_RETURNED: inspect header, rows, N/A and scope before accepting evidence'
    cat -- "$work/query"
else
    echo 'UNAVAILABLE: selected query failed; do not interpret partial output'
    exit 3
fi
```

Run `bash gpu-inventory.sh --admitted` only after admission. Exit 2 means refusal (including an unanswered gate); exit 3 means collection blocked/unavailable. Exit 4 means cleanup failed and requires a local check. Exit 0 means the selected command returned and output was nonempty; it is not automatic proof of valid or complete GPU data. A successful result needs manual comparison with the six required columns, device scope, correct units, numeric bounds and explicit unavailable fields. If query fails, retain the sanitized failure classification rather than rerun as root. If an interruption leaves a private directory, remove only the exact owned files and empty directory created by this script. Never apply a recursive delete to an unknown path.

Expected outcomes: if a supported GPU exists, one or more authorized CSV rows with six fields; if tool or device unavailable, explicit status, no invented row. A reported `N/A` temperature cannot be interpreted as 0°C. The optional query in section 5 is not necessary for passing the analytical path; if allowed, record separately with its timestamp and version/units. `nvidia-smi --version` or locally supported equivalent can be recorded in the admitted scope (verify local help). Record driver version from a supported field, or unknown; no requirement to change anything. Stop after a single inventory query and at most one optional query. Detailed periodic collection and process selection follow in lesson 30.

## 11. Guided practical B — original Fixture D (SIMULATED)

No actual GPU recording was supplied. The following exact roadmap rows are fictional NVIDIA-style samples with equal nominal one-second polling intervals. Loader and compute columns are illustrative proxy stage durations in a nonoverlapped toy pipeline; they are not measured training times.

| sample | GPU activity % | memory activity % | used MiB | total MiB | temp °C | loader ms | compute proxy ms | note |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| 1 | 10 | 5 | 4096 | 8192 | 55 | 200 | 100 | loader-wait case |
| 2 | 90 | 30 | 4096 | 8192 | 56 | 200 | 100 | burst; sampled activity varies |
| 3 | 20 | 8 | 4096 | 8192 | 56 | 200 | 100 | loader-wait case |
| 4 | 55 | 15 | 4096 | 8192 | 57 | 50 | 100 | revised case |
| 5 | 65 | N/A | 4096 | 8192 | 57 | 50 | 100 | memory activity unsupported in sample |

Work these by hand before the calculator. Samples 1–3: (10+90+20)/3 = 40% mean displayed GPU activity; memory activity (5+30+8)/3 = 14.3333%, 3/3 known. Samples 4–5: (55+65)/2 = 60%; memory activity 15% with only 1/2 known. Do not average the missing field as zero (7.5% would be wrong). Every row has occupancy 50%, so both group means are 50%. GPU activity mean rises 20 percentage points, equivalent to a relative increase of 50% from the 40% base. That is not a measured throughput increase. The original fixture's temperature rises from 55°C to 57°C but no limit or protection evidence is given.

For the nonoverlapped serial teaching model, first group step = 200 + 100 = 300 ms; revised group = 50 + 100 = 150 ms. Assuming one correct completed step per iteration, expected rates 1000/300 = 3.3333 and 1000/150 = 6.6667 steps/s. This is a theoretical 2× rate and 50% duration reduction; actual overlap, pipeline depth, synchronization and communication may change the result. Do not treat the proxy values as observed wall times or prove a loader bottleneck. Detailed pipeline diagnosis is downstream.

The optional Python 3 calculator is a fixed five-row fixture reader, not a general `nvidia-smi` CSV collector. It validates numeric fields, missing markers, denominators, order and record shape. This simple model uses the supplied equal-polling groups. If learning Python is not yet complete, run the script unchanged after review or use the hand-calculation route. No external libraries, files, network or GPU needed.

```python
"""SIMULATED Fixture D only; this is not a live nvidia-smi CSV parser."""
import csv
import io
import math
import statistics

FIXTURE = """sample,gpu_pct,memory_pct,used_mib,total_mib,temp_c,loader_ms,compute_ms,note
1,10,5,4096,8192,55,200,100,loader-wait case
2,90,30,4096,8192,56,200,100,burst; sampled activity varies
3,20,8,4096,8192,56,200,100,loader-wait case
4,55,15,4096,8192,57,50,100,revised case
5,65,N/A,4096,8192,57,50,100,memory activity unsupported in sample
"""
HEADER = FIXTURE.splitlines()[0].split(',')

def numeric(text, *, low=0, high=1e12, optional=False):
    if optional and text == 'N/A':
        return None
    value = float(text)
    if not math.isfinite(value) or not low <= value <= high:
        raise ValueError('invalid range or nonfinite value')
    return value

def analyze(raw):
    reader = csv.reader(io.StringIO(raw), strict=True)
    if next(reader, None) != HEADER:
        raise ValueError('unexpected header')
    rows = []
    for record in reader:
        if len(record) != len(HEADER) or len(rows) >= 5:
            raise ValueError('wrong record shape or count')
        s, g, m, u, t, temp, loader, compute, note = record
        if s != str(len(rows)+1) or not note.strip():
            raise ValueError('sample order or note missing')
        g = numeric(g, high=100, optional=True)
        m = numeric(m, high=100, optional=True)
        t = numeric(t, low=1)
        u = numeric(u, high=t)
        temp = numeric(temp, low=-273.15, high=1000, optional=True)
        loader, compute = numeric(loader), numeric(compute)
        if loader + compute <= 0:
            raise ValueError('zero serial step duration')
        rows.append(dict(gpu=g, memory=m, occupancy=100*u/t,
                         temp=temp, step=loader+compute))
    if len(rows) != 5:
        raise ValueError('five records required')
    def summarize(group):
        result = {}
        for field in ('gpu', 'memory', 'occupancy', 'temp', 'step'):
            values = [r[field] for r in group if r[field] is not None]
            result[field] = (statistics.mean(values) if values else None, len(values))
        # Reciprocal of mean serial step duration; one completed step per iteration.
        result['steps_per_s'] = 1000 / result['step'][0]
        return result
    return rows, summarize(rows[:3]), summarize(rows[3:])

if __name__ == '__main__':
    rows, before, after = analyze(FIXTURE)
    print('SIMULATED — Fixture D; no GPU was queried')
    for name, result, n in [('samples 1–3', before, 3), ('samples 4–5', after, 2)]:
        print(name)
        for field in ('gpu', 'memory', 'occupancy', 'temp', 'step'):
            mean, count = result[field]
            print(f'  {field}: {mean:.4f} ({count}/{n} known)' if mean is not None
                  else f'  {field}: NA (0/{n} known)')
        print(f"  serial model steps/s: {result['steps_per_s']:.4f}")
```

Save as `fixture-d.py` and run `python3 fixture-d.py`. A valid run emits two group summaries. Check the counts as well as the values. Invalid schema or numeric range must fail rather than silently impute. For a separate valid zero sample, `0` is known and counts toward the mean; `N/A` does not. The parser's numeric bounds are conservative fixture validation, not manufacturer safety thresholds. It rejects zero serial duration and zero capacity. It does not establish live field support or actual device behavior. For each row in a real sanitized inventory, preserve the original units and only compute occupancy if used and total are valid comparable fields with positive total. This fixture assumes comparable identity throughout; real records require independent identity verification.

## 12. Six simulated engineering investigations

| Case | Observed-in-simulation symptom | Hypotheses and next independent evidence | Safe decision |
|---|---|---|---|
| A. Idle but allocated | 7,000/8,192 MiB used, 0% GPU activity | Cached allocator, persistent model, waiting for input; check admitted application progress and framework accounting | Do not kill processes or clear caches on sight |
| B. Busy but slow | 98% GPU activity, 12 correct records/s versus 20 baseline | More operations per record, memory-bound kernels, inefficient batch; verify fixed work, time and correctness | No optimization claim from activity alone |
| C. Low activity and CPU constraints | GPU 20%, host CPU quota 0.5 equivalents and throttling evidence | CPU loader, I/O wait, synchronization; align application stage timing and cgroup/PSI evidence | Escalate owner-approved capacity discussion; no limit changes |
| D. Driver-visible, app unavailable | Management inventory succeeds; framework reports no device | Runtime library mismatch, unsupported architecture, container selection; compare exact versions and framework documentation | No blind driver install; refer lesson 33 |
| E. Temperature rises, clock falls | 55→75°C, 1,500→1,100 MHz | Thermal control, power cap, idle/workload variation; check model limits and supported event reasons | Stop if real warning; no heat or clock adjustment |
| F. Missing partition field | Memory usage present, utilization N/A on partition | Unsupported metric, partition scope, driver restriction; check partition-aware management definitions | Preserve unknown; do not infer idle |

These examples are synthetic and independent, not successive events on a real GPU. A measured symptom supports a candidate hypothesis; only independent evidence matching identity, time and workload can support a verified finding. Recovery requires an authorized owner, explicit baseline, change approval, rollback and functional verification. This lesson makes no changes, so no device rollback is needed.

## 13. Evidence template and engineering trade-offs

For a real authorized inventory fill in: evidence classification, UTC start/end, environment type, source command and exit status, installed tool/driver version, device alias and model, scope (physical, virtual or partition), raw labels/units, measurement window if documented, known count and unavailable values, workload condition, capacity/usage/activity/temperature, optional power/clocks/P-state, calculation and independent progress. If offline, label the entire dataset SIMULATED, and write actual hardware information as unknown. Never share UUID/serial, hostname, full bus address, paths, command line arguments or unrelated user details. The live and offline reports must be separate.

Engineering trade-offs: more frequent polling can consume host/device-management resources without improving native sample resolution; repeated high-volume logging adds retention costs; comparing different hardware models needs matched definitions; a smaller device can be sufficient for a workload if correct results and service-level goals are satisfied. High allocation may reduce headroom but be deliberate caching, while low utilization may reflect bursty demand or waiting. Do not make infrastructure purchase, resizing, power or throughput claims from one sample. Production monitoring requires stable APIs, privacy review, ownership boundaries, failure-aware collection and verification of cost/overhead. That design is beyond this foundational scope.

| Common misconception | Correction |
|---|---|
| GPU activity is achieved percent of peak FLOPS | It is a time-based activity indicator |
| Memory utilization is used VRAM / total VRAM | Memory activity and memory occupancy are distinct |
| `N/A` means zero | It means unavailable or unsupported in that reporting context |
| Driver CUDA version proves toolkit installed | It reports driver capability; check actual toolkit/runtime separately |
| P0 means peak throughput | State does not measure useful application work |
| A hot reading proves thermal throttling | Need model-specific evidence and independent correlation |
| Device index never changes | Verify identity and scope at each comparable capture |
| Equal polls give exact hardware interval mean | Native windows may overlap, repeat or miss bursts |
| GPU-visible cgroup CPU/RAM usage measures VRAM | Host CPU/RAM accounting is a different boundary |
| Low GPU activity justifies more hardware | Investigate application demand, constraints and correctness first |

## 14. Independent exercises and answer guide

Attempt independently before reading the answers. Each case is simulated unless you explicitly use a separate admitted inventory. No GPU launch is required.

1. A GPU reports 12,288 MiB total and 9,216 MiB used. Calculate occupancy and nominal remainder in MiB/GiB. Is the remainder guaranteed allocatable?
2. A display shows activity 90%, memory activity 30% and occupancy 50%. Explain each independently. Can FLOPS or bandwidth be derived?
3. Recalculate both Fixture D group means and known counts. Explain why the unsupported row is not zero and why the GPU mean does not prove the exact duty cycle.
4. Compare 200 ms loader + 100 ms compute to 50 ms loader + 100 ms compute in the serial model. Calculate rates, speedup, duration reduction. State the overlap limitation.
5. Explain why an 80 W board reading for one sample is insufficient to calculate job energy. Under hypothetical constant 80 W over 30 s compute J and Wh.
6. The summary has a CUDA version and a device model but application startup fails. Draw the driver/runtime/toolkit/application distinction and identify two independent checks to request, without changing configuration.
7. GPU temperature moves 55→75°C and SM clock 1,500→1,200 MHz. Calculate temperature and clock change. What additional evidence is required to infer thermal throttling?
8. Two visible devices have identical names; one is a partition, and GPU activity returns N/A. Design a sanitized inventory record, identify the scope and status, and explain what you can/cannot compare. Explain the safe response if only a shared host is available.

### Answer guide

1. 9,216/12,288 × 100 = 75%; nominal remainder = 3,072 MiB = 3 GiB, not a guarantee.
2. Recent kernel activity time 90%, recent memory read/write activity time 30%, reported memory occupancy 50%. No FLOPS or GB/s conversion without further counters and definitions.
3. 40% (3/3), 60% (2/2); memory 14.3333% (3/3), 15% (1/2); occupancy 50% (3/3 and 2/2). The native sampling window may not coincide with polling.
4. 300 and 150 ms; 3.3333 and 6.6667 steps/s; 2× theoretical speedup, 50% time reduction. Real overlap and synchronization alter the model.
5. 2,400 J = 0.6667 Wh under the stated constant-power assumption; real integration and scope needed.
6. The driver reports supported management/device capability, not an installed toolkit or usable framework. Request exact runtime/framework build and device support/visibility checks, in lesson 33 scope.
7. +20°C; clock −300 MHz = −20%. Need model-specific thresholds and protection-event evidence plus comparable load/progress; no universal threshold.
8. Record alias, model, scoped identity privately, partition state, time, version, unit and availability. Do not compare whole-device total to instance used; do not treat N/A as idle. Use offline exercise if shared telemetry is not authorized.

## 15. Mastery verification and downstream dependencies

Pass the conceptual gate by accurately explaining all three concepts (occupancy, GPU activity, memory activity), correctly calculating all quantitative exercises with units, identifying missing fields and incomparable scope, and independently defending one diagnostic hypothesis with a competing explanation and next safe test. A critical failure is mislabeling synthetic data as observed, querying an unauthorized device, interpreting N/A as zero, or proposing a reset or unauthorized settings change. Repeat the relevant prerequisite rather than advancing if you cannot explain your answer. The live gate is separate: produce a sanitized valid inventory, verify identity and scope and interpret installed field definitions. If hardware or authorization is missing, mark that gate pending; no purchase is needed.

Next: `30-nvidia-smi-processes-query-gpu-and-sampling.md` covers process visibility, selected reports and bounded periodic sampling. Lesson 31 addresses topology/interconnects, lesson 32 vendor-specific AMD tools, and lesson 33 driver/runtime compatibility and device visibility. Lab 06 reuses Fixture D and the approved hardware-safety boundary. Later bottleneck and AI workload lessons correlate progress with resource evidence. Preserve your sanitized inventory or offline calculation sheet and the explicit unavailable statuses for reuse. Do not start the next practical until instructed.
