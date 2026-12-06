# 32 — ROCm SMI, AMD SMI and Vendor-Specific GPU Tool Awareness

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `05-Linux-Performance-Monitoring-and-Troubleshooting/`  
**Subcategory:** `SC08-GPU-Monitoring-and-Accelerator-Compatibility/`  
**Study sequence:** 32 of 66.  
**Level:** Beginner to advanced foundational monitoring interpretation.

## 1. Purpose, prerequisites and learning outcomes

Suppose an inference service reports NVIDIA GPU utilization of 40%, and a different service reports AMD GPU busy of 40%. Is each accelerator doing the same amount of useful work? No. Even if both counters are perfectly accurate, the quantities, windows, hardware capacities, and workloads may differ. This lesson develops the skills needed to select the correct management interface, inspect approved devices, interpret their metrics and build an evidence-based comparison without assuming portability.

| Prerequisite | Reused knowledge |
|---|---|
| [29 — NVIDIA inventory](29-nvidia-smi-gpu-inventory-utilization-memory-and-temperature.md) | Activity, memory occupancy, sensors |
| [30 — GPU queries and sampling](30-nvidia-smi-processes-query-gpu-and-sampling.md) | Identity, polling, missing samples |
| [31 — GPU topology](31-nvidia-smi-topology-and-gpu-interconnect-awareness.md) | Device paths, locality, peer access |
| [27 — Thermal awareness](../SC05-Hardware-Inventory-Kernel-Errors-and-Device-Health/27-sensors-temperature-and-thermal-throttling-awareness.md) | Sensor identity and hardware-specific limits |
| [17 — Hardware inventory](../SC05-Hardware-Inventory-Kernel-Errors-and-Device-Health/17-lsblk-lspci-lsusb-and-hardware-inventory.md) | Bus inventory versus driver availability |
| [02 — Measurement fundamentals](../SC01-Performance-Fundamentals-and-System-Baselines/02-measurement-baselines-units-sampling-and-observer-overhead.md) | Baselines, units, evidence labels |

By the end you should select a vendor/version-appropriate utility, distinguish the management layer from the compute runtime, explain at least two nonportable metrics, calculate memory occupancy in consistent units, retain missing-data status, and provide a safe comparison report. Reuse upstream GPU architecture, Linux permissions, shell status and device concepts. Do not install or upgrade drivers, buy a GPU, configure partitioning, run a benchmark, compile GPU kernels or redesign the runtime stack for this lesson. Lesson 33 owns detailed compatibility diagnosis; later disciplines own GPU programming, profiling and distributed execution.

## 2. Why vendor-specific management interfaces exist

An accelerator contains execution engines, memory controllers, memory, sensors and firmware. A management interface presents selected information about that hardware to software. Different ASICs (application-specific integrated circuits) implement different counters and sensors. Firmware, drivers and vendor libraries interpret those counters and make them available through specific APIs. A terminal utility renders the API result into a human-readable or structured report. The CLI is not the source of all measurements: it is a consumer of the management API.

AMD's ROCm ecosystem includes compute runtimes, compilers, libraries, monitoring and development tools. HIP is a compute programming/runtime interface in that ecosystem. AMD SMI (System Management Interface) and legacy ROCm SMI are management interfaces, not HIP compilers or AI frameworks. ROCm SMI consists of a Linux user-space management library and CLI. AMD SMI is its successor, intended for new deployments; installed older environments may continue to expose only `rocm-smi`. Do not assume both executables are present, that one is a symbolic link to the other, or that the names of their fields match. The newer project's CLI uses the AMD SMI library through language bindings; the legacy CLI uses the ROCm SMI library. Library and CLI release numbers need not match ROCm or driver release numbers.

**ILLUSTRATIVE — simplified management and compute paths**

```text
AMD device: compute engines / memory / sensors / firmware
                          |
                 Linux amdgpu driver
                 /                 \
       management interfaces        compute device interfaces
        /                \                     |
 ROCm SMI library      AMD SMI library      ROCr/HIP runtime
       |                   |                    |
   rocm-smi             amd-smi            AI application
        \_________________|____________________/
               Correlate telemetry with correct work
```

The actual transport and management data sources vary with device and driver. The kernel's amdgpu interfaces include sysfs and hwmon properties as well as other driver interfaces. A library can select, combine, cache or translate supported values. One CLI line may contain several readings with different native update windows. Do not infer atomic collection merely because the values appear together. A successful management query does not show that the intended framework can create a compute context, allocate memory or execute a kernel. Conversely a working compute application may coexist with an absent management CLI or an unsupported field.

### Release and platform selection

AMD SMI is recommended over legacy ROCm SMI for new installations; this is a migration direction, not a command to change an existing system. Legacy packaging varies by release. The AMD SMI project documents Linux bare-metal and Linux VM guest support, separate host-virtualization tooling for SR-IOV, and experimental WSL support in applicable releases. Container access depends on the actual host, device exposure, libraries and permissions. A general project-level support statement does not make every GPU/OS combination supported. ROCm compute support and SMI support must each be verified with the exact device and release. Do not assume every Radeon, Instinct, APU or virtual function supports the same metrics. Check the [ROCm compatibility matrix](https://rocm.docs.amd.com/en/latest/compatibility/compatibility-matrix.html) for the installed release, the [AMD SMI CLI reference](https://rocm.docs.amd.com/projects/amdsmi/en/latest/how-to/amdsmi-cli-tool.html) or corresponding [legacy tool help](https://rocm.docs.amd.com/projects/rocm_smi_lib/en/latest/how-to/use-python.html), and installed help before choosing an operation. No specific release is prescribed here.

| Observation | What it establishes | What remains unknown |
|---|---|---|
| AMD PCI vendor is visible | A matching PCI function is presented | Whether it is a GPU or compute-capable |
| GPU enumerated by SMI | Management discovery worked for that visible device | Application runtime compatibility |
| Help text available | CLI accepted the help request | Driver/device support for a metric |
| Runtime reports an agent | Runtime discovery worked at that scope | Successful workload computation |
| Supported field reports N/A | No usable reading was provided | Actual underlying resource state |

## 3. Inventory and identity: select the correct device

A GPU index is an enumeration in a particular tool invocation/environment. A BDF (PCI domain:bus:device.function) identifies a presented PCI function; a UUID is a vendor/device identity where supported. A partition, virtual function or logical device can have a different scope from a physical board. Do not equate an AMD SMI index with a legacy index, DRM card number, HIP ordinal or an NVIDIA index. For example, logical device 0 in a container is not necessarily physical GPU 0 on the host. Build a private mapping of the approved device, tool enumeration, BDF or UUID where supported, partition scope, driver and release. Share aliases, not raw IDs. Recheck the mapping immediately before each query; stop on change or ambiguity. An AMD CPU is not evidence of an AMD GPU.

Inventory is not telemetry, and telemetry is not a capability guarantee. Record PCI identity, device family/model, physical/logical scope, OS/platform, tool and library version, driver and runtime version as separate fields. Use `unknown` if a layer is not established. A report of the ROCm stack version is not proof of the runtime loaded into the process. `rocminfo` is awareness-only here; its agent report belongs to runtime diagnosis, not a substitute for GPU telemetry. Avoid unrestricted agent and process inventories on shared hosts.

## 4. AMD SMI commands: read-only selection

The following are syntax examples for a private authorized AMD lab; not commands to run on an arbitrary host. Execute the admitted procedure in Section 9. Confirm each option in local help; releases differ. Avoid invoking the bare utility because default reports may include other devices/processes. The examples deliberately select an approved index in a session whose entire visible inventory is authorized. A stable identity selector (BDF/UUID) may be preferable where supported; review it privately. Options such as structured output and metric selectors are conditional on installed help and compatibility.

| Command example | Intended inspection | Caveat |
|---|---|---|
| `amd-smi --help` | Available command categories | Help is not device-support proof |
| `amd-smi version` | Release information | Not necessarily loaded application runtime |
| `amd-smi list` | Device inventory | Full visible inventory; private review only |
| `amd-smi metric --help` | Options available for dynamic reporting | Verify selectors and fields |
| `amd-smi static --gpu 0` | Static device properties | 0 must be the privately verified device |
| `amd-smi metric --gpu 0` | Dynamic metrics | Some unavailable or omitted |
| `amd-smi metric --gpu 0 --usage --mem-usage` | Engine activity and memory-block usage | Two distinct metric families |
| `amd-smi metric --gpu 0 --temperature --power` | Sensors and power readings | Check units, sensor and power boundary |
| `amd-smi metric --gpu 0 --json` | Structured report if supported | Do not assume stable schema across releases |
| `amd-smi process --gpu 0 --pid 12345` | Illustrative selected compute PID | Syntax awareness only; 12345 is fictional |

The `metric` subcommand can produce data about multiple engines, memory blocks and temperature channels. Fields can be missing, unsupported, permission-denied, or represented as N/A; some releases suppress unsupported fields in human-readable output. Structured output can help machine parsing but does not guarantee a universal contract. The CLI is useful for interactive inspection; for larger telemetry systems prefer a supported versioned API and validated adapters, rather than scraping an evolving presentation. No watch mode is required here; reuse bounded sampling from Lesson 30. Repeated requests can use cached/native-window readings, and more frequent polling may not mean more independent samples.

## 5. Legacy ROCm SMI and other vendor tools

For a host with only an approved legacy installation, inspect `rocm-smi --help` before selecting a read-only display option. The examples below are documented options in the legacy interface edition, not guaranteed for every release. Device selection `-d 0` must map to the authorized device in that tool, not the index from another utility.

| Legacy syntax example | Purpose |
|---|---|
| `rocm-smi --version` | CLI/library version information |
| `rocm-smi -d 0 --showuse` | Reported GPU use |
| `rocm-smi -d 0 --showmeminfo vram` | VRAM block information, when supported |
| `rocm-smi -d 0 --showtemp` | Temperature readings |
| `rocm-smi -d 0 --showpower` | Reported power |
| `rocm-smi -d 0 --showdriverversion` | Driver information |
| `rocm-smi --showpids` | KFD PID inventory awareness only; do not execute in this lab |

The older `--showmemuse` option may report memory use rather than the activity of a memory engine. Establish the field definition and denominator; a percent sign alone is insufficient. Prefer explicitly identified total and used bytes for occupancy. Short options are especially easy to confuse across tools: in the documented legacy CLI `-p` is performance-level display, whereas AMD SMI `metric -p` is power reporting. Use full read-only option names and local help. A newer AMD SMI release can offer compatibility-format output, but formatting compatibility is not evidence of identical algorithms, scope or runtime support.

NVIDIA hosts use `nvidia-smi`/NVML for supported NVIDIA devices; they do not become AMD monitoring tools on a mixed-vendor host. Other ecosystems have their own management libraries and supported profilers. Do not assume vendor-neutral GPU visibility in `lspci`, hwmon or DRM is equivalent to the manufacturer's monitoring support. These general Linux interfaces are useful supplementary evidence, not a replacement for a verified metric definition. Linux amdgpu's `gpu_busy_percent` and `mem_busy_percent` are firmware-derived load indicators; `mem_info_vram_total` and `mem_info_vram_used` are byte-valued memory accounting. Use only paths associated with the verified authorized device, and only read documented read-only values. Never write to sysfs to test availability.

## 6. Understand each metric before comparing it

| Metric family | AMD examples (release-dependent) | NVIDIA examples | Comparison boundary |
|---|---|---|---|
| Engine activity | GFX/compute activity, GPU busy | `utilization.gpu` | Engine inclusion, aggregation, time window |
| Memory activity | Memory-engine/firmware busy | `utilization.memory` | Not memory occupancy or achieved bandwidth |
| Capacity / charge | VRAM used and total; visible VRAM and GTT separate | Framebuffer memory used and total | Block, physical/partition scope, reservation policy |
| Temperature | Edge, hotspot, memory | GPU or memory temperature | Sensor location, sampling, limits |
| Power | Socket/package or other supported power domain | Reported GPU power | Instantaneous vs average, components included |
| Process memory | VRAM, GTT, host memory fields where supported | Per-context GPU memory | Accounting boundary, PID namespace, shared usage |
| Process activity | Engine-time quantities or usage fields | Supported process activity metrics | Units, intervals, cumulative vs instantaneous |
| Interconnect | PCIe, xGMI topology/metrics | PCIe, NVLink topology/metrics | Topology vs measured data rate |

A GPU engine is a hardware subsystem that performs a class of work, for example graphics/compute or multimedia. AMD GPU busy as defined by the amdgpu kernel interface is a firmware-computed load indicator based on aggregate activity of IP blocks. Other AMD metrics may be more specific to engines or partitions. Do not silently transfer the sysfs definition to every AMD SMI GFX field. NVIDIA GPU utilization describes the fraction of the native sample period with kernel execution, and memory utilization describes the fraction with device-memory reads or writes. NVIDIA's native window depends on product. Neither provides FLOPS, instruction counts, nor the fraction of all arithmetic units operating at maximum performance. An activity sample of 40% cannot be treated as a 40% share of advertised peak throughput. It may reflect bursty computation, concurrency, waits, or a partially occupied engine. Reuse Lesson 30's sampling distinctions rather than assuming a one-second query is a one-second hardware window.

VRAM is video/device memory, typically local memory on a discrete accelerator. GTT (Graphics Translation Table) accounting represents a different memory domain involving GPU-accessible host-backed memory; visible VRAM refers to the reported CPU-visible VRAM range, not an additional independent capacity. Integrated or coherent CPU/GPU devices may share memory and have different reporting semantics. Never add GTT, visible VRAM and total VRAM as though they were independent physical capacities. Device occupancy and per-process allocations do not necessarily reconcile: shared memory, runtime reservations, partitioning, driver allocation, and measurement races can differ. A low nominal remainder does not itself prove OOM; an allocation may fail despite apparently free capacity.

## 7. Sensors, power and process visibility

Temperature is a reading from a defined sensor. Edge, hotspot/junction and memory temperatures are not interchangeable; a hotspot may track a different physical location from an edge sensor. Use the exact device's documented limits and sensor types. A clock reduction can reflect idle power management, a workload transition, a power limit or thermal control. Require supported protection-event evidence and independent progress measurements before concluding thermal throttling. Kernel hwmon temperature inputs are typically millidegrees Celsius for the documented amdgpu interface; power inputs are microwatts. On APUs, the documented SoC power can include CPU power. Do not compare such a value to a discrete board measurement without a matched domain. A single power sample is not energy consumed by an entire training job.

AMD SMI process information describes supported compute-process accounting. Some versions distinguish VRAM, GTT and CPU memory, and report engine usage in time units such as nanoseconds. Do not convert an engine-time field to percent without proving it is an applicable counter/duration and identifying the denominator, reset behavior and concurrency. Legacy KFD PID reporting concerns compute processes and does not establish a complete graphics/process inventory. GPU usage may be attributed to a runtime service, virtual device, partition or multiple contexts. Apply Lesson 30's PID lifetime, namespace and UID checks; process lists may be incomplete, and no visible PID does not prove an idle GPU. The learner does not collect live process reports in this lesson. Any optional future process query needs separate authorization for every potentially returned record; a PID filter is not itself a privacy boundary.

## 8. Calculations and cross-vendor comparison contract

**CALCULATED from ILLUSTRATIVE inputs**

1. Convert 4,294,967,296 bytes to MiB: divide by 1,048,576 = 4,096 MiB. Divide by 1,073,741,824 to obtain 4 GiB.
2. For 8,589,934,592 bytes total, occupancy is `4,294,967,296 / 8,589,934,592 × 100 = 50%`. For 4,096 MiB used and 8,192 MiB total, the same arithmetic yields 50%. The nominal remainder is 4 GiB, not guaranteed allocatable memory.
3. A decimal 4 GB is 4,000,000,000 bytes, approximately 3,814.697 MiB, not 4,096 MiB. Normalize units before comparing; confirm whether a tool's rendered GB really uses decimal units rather than guessing from the label.
4. `65000 m°C / 1000 = 65°C`. `120000000 µW / 1000000 = 120 W`. Converting units does not match sensor location or power domain.
5. If the average power over a verified 10-second interval is 120 W, energy is `120 × 10 = 1,200 J = 0.333333 Wh`. A single instantaneous 120 W observation does not establish that average. Energy per correct completed item is joules divided by verified item count; if count is zero or unknown, withhold the ratio.
6. NVIDIA displayed activity mean of 40% and an AMD displayed busy value of 40% have a numerical difference of zero percentage points. No cross-vendor equivalence claim follows. One is a mean of observations; the other is a single hypothetical observation; even the aggregation differs.

A comparison contract records the metric's semantic identity, unit, native sampling window, aggregation, device scope, denominator or sensor/power domain, source/tool version, time bounds and workload equivalence. Check each independently; do not convert unknowns to assumed matches. Even after matching measurement definitions, hardware capability and correctness must be separately evaluated. A valid business comparison for identical inference requests would report verified correct requests/s, latency distribution, error rate, memory limits and energy per successful request if measured. No measured workload comparison is supplied here. Keep vendor-specific raw fields and a separate normalized field; do not label different engine-busy counters simply `gpu_utilization` in a dashboard without documenting the mapping.

## 9. Guided practical A — admitted read-only inspection

**Safety tier C (hardware/accelerator observation).** Use an existing private lab VM or approved dedicated device where all visible devices and any inventory records are authorized. Ordinary user only. No root, no new packages, no device-permission changes, no driver reload, no firmware changes, no reset, clock/power/fan/partition configuration, no fault injection, no stress or new GPU workload. Stop on permission errors, unexpected identifiers, incompatible flags, timeout, thermal warnings or operator uncertainty. No hardware purchase. If the scope cannot be established, use Section 10 immediately.

First save the following availability helper as `check_amd_tools.sh`. This helper does not run vendor utilities, read device telemetry or enumerate other users' processes. The admission argument is an operator acknowledgement, not automatic proof of permission. Use a trusted local shell/PATH. The helper reports availability only and does not expose executable paths.

```bash
#!/usr/bin/env bash
set -u
if [[ $# -ne 1 || ${1-} != private-amd-lab-approved || $EUID -eq 0 ]]; then
  printf '%s\n' 'REFUSED: ordinary user and private authorized scope required.' >&2
  exit 2
fi
found=0
for tool in amd-smi rocm-smi rocminfo nvidia-smi; do
  if type -P "$tool" >/dev/null 2>&1; then
    printf '%s=present\n' "$tool"
    case "$tool" in amd-smi|rocm-smi) found=1;; esac
  else
    printf '%s=unavailable\n' "$tool"
  fi
done
if (( found == 0 )); then
  printf '%s\n' 'BLOCKED: use simulated Fixture D and AMD row.'
  exit 3
fi
printf '%s\n' 'Candidate executable only; verify device and local help privately.'
```

```bash
bash check_amd_tools.sh private-amd-lab-approved
```

Exit 2 means admission refused, 3 means no candidate AMD management executable, and 0 means at least one candidate exists—not that telemetry is functional. Keep the actual exit status, not just a copied line of output. If absent, no further live query is required. If a candidate exists, verify the executable's trust and the authorized scope. Use GNU `timeout` if available (check local help first). Run commands one at a time, not as a combined batch, inspecting the return status immediately. Use a private terminal; avoid screenshots, raw exports and shared terminal logging. The following are syntax demonstrations, not claims of execution. Stop on any nonzero status or inconsistent/unsupported result. Limit each query to five seconds with a one-second termination grace, and stop manually if the environment cannot enforce the intended limit; timeout cannot guarantee interruption of uninterruptible kernel I/O.

```bash
timeout -k 1s 5s amd-smi --help
```

Only after confirming AMD SMI support and authorization for the entire visible inventory, inspect `list`. Establish the exact approved device privately and confirm selector syntax from `metric --help`. Use `0` only if the tool's current inventory confirms index 0 is the approved GPU; otherwise substitute the verified index or use a supported stable selector. Recheck immediately before the selected metric query.

```bash
timeout -k 1s 5s amd-smi list
timeout -k 1s 5s amd-smi metric --help
timeout -k 1s 5s amd-smi metric --gpu 0 --usage --mem-usage
```

For the legacy-only path, verify `--device` and `--showuse` in help; likewise confirm that 0 refers to the approved legacy device. Use an approved pre-existing device mapping; if you cannot establish it, stop. Additional temperature/power/memory display is optional, only if supported; execute no more than four metric queries per path. Record separate UTC observation boundaries and known native windows. Do not treat a zero exit code as a successful supported metric; inspect each required field.

```bash
timeout -k 1s 5s rocm-smi --help
timeout -k 1s 5s rocm-smi -d 0 --showuse
```

Record `OBSERVED` results only if actually obtained: device alias, physical/logical scope, tool/driver version if available, field labels, unit and value, time/window, success/denial and missing-field reason. If a query fails, report unavailable; never substitute a fixture as an actual GPU result. Raw identifiers and other process information remain private. No background monitors or files are created by the availability helper. The manual examples use terminal output only; do not save raw logs in public locations. End the session after collecting the required bounded information. Success means a documented safe inventory/metric attempt or correctly labeled fallback, not obtaining a particular activity percentage.

## 10. Guided practical B — original Fixture D and an AMD comparison row

**SIMULATED — original roadmap Fixture D.** Fictional NVIDIA-style samples have equal one-second polling intervals. They do not establish the native measurement window. The loader and compute proxy stages represent an idealized serial pipeline, not a GPU execution benchmark.

| sample | GPU activity % | memory activity % | used MiB | total MiB | temp °C | loader ms | compute proxy ms | note |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| 1 | 10 | 5 | 4096 | 8192 | 55 | 200 | 100 | loader-wait case |
| 2 | 90 | 30 | 4096 | 8192 | 56 | 200 | 100 | burst; sampled activity varies |
| 3 | 20 | 8 | 4096 | 8192 | 56 | 200 | 100 | loader-wait case |
| 4 | 55 | 15 | 4096 | 8192 | 57 | 50 | 100 | revised case |
| 5 | 65 | N/A | 4096 | 8192 | 57 | 50 | 100 | memory activity unsupported in sample |

**SIMULATED — added AMD teaching row, not a vendor report.**

| Device alias | Field | Value | Used bytes | Total bytes | Native window | Sensor / power |
|---|---|---:|---:|---:|---|---|
| AMD-A | GPU busy | 40% | 4294967296 | 8589934592 | Unknown | N/A |

AMD-A's memory values are additional synthetic assumptions. Treat both records as reported VRAM/framebuffer arithmetic within their own scope; whether their memory-charge definitions actually match is unknown. The AMD busy reading is exactly the roadmap's fictional 40% example. Compute the NVIDIA initial/revised sample means and occupancy, AMD occupancy, known memory-activity coverage and serial-pipeline model. Do not pool the AMD and NVIDIA percentages. This Python helper uses a fixed teaching schema, not actual CLI output or a production parser. `None` represents N/A. Python is optional; the hand calculations below provide the same learning path. Save as `compare_gpu_fixture.py` and execute with Python 3.

```python
from statistics import mean
from math import isfinite

MIB = 2**20
# sample, gpu activity, memory activity, used MiB, total MiB,
# temperature C, loader ms, compute proxy ms
ROWS = [
    (1, 10, 5, 4096, 8192, 55, 200, 100),
    (2, 90, 30, 4096, 8192, 56, 200, 100),
    (3, 20, 8, 4096, 8192, 56, 200, 100),
    (4, 55, 15, 4096, 8192, 57, 50, 100),
    (5, 65, None, 4096, 8192, 57, 50, 100),
]


def percent(value):
    if value is None:
        return None
    if type(value) not in (int, float) or not isfinite(value) or not 0 <= value <= 100:
        raise ValueError("invalid percentage")
    return value


def occupancy(used, total):
    for v in (used, total):
        if v is not None and (type(v) is not int or not 0 <= v < 2**64):
            raise ValueError("invalid byte count")
    if used is None or total is None:
        return None
    if total == 0 or used > total:
        raise ValueError("invalid capacity pair")
    return 100 * used / total


def known_mean(values):
    if not values:
        raise ValueError("empty sample set")
    known = [v for v in map(percent, values) if v is not None]
    return (mean(known) if known else None, len(known), len(values))


def step_rate(loader, compute):
    if any(type(v) is not int or not 0 <= v <= 10**9 for v in (loader, compute)):
        raise ValueError("invalid stage time")
    if loader + compute == 0:
        raise ValueError("zero duration")
    return 1000 / (loader + compute)


def fmt(value):
    return "N/A" if value is None else f"{value:.4f}%"


def main():
    for label, rows in (("initial", ROWS[:3]), ("revised", ROWS[3:])):
        for metric, column in (("gpu_activity", 1), ("memory_activity", 2)):
            v, n, d = known_mean([row[column] for row in rows])
            print(f"{label} {metric}={fmt(v)} coverage={n}/{d}")
    for sample, _, _, used, total, _, loader, compute in ROWS:
        print(f"sample={sample} occupancy={fmt(occupancy(used*MIB, total*MIB))} "
              f"serial_steps_per_second={step_rate(loader, compute):.4f}")
    print(f"AMD-A busy={fmt(percent(40))} "
          f"occupancy={fmt(occupancy(4294967296, 8589934592))}")
    print("cross_vendor_activity_equivalence=UNVERIFIED")
    print("cross_vendor_memory_definition_equivalence=UNVERIFIED")
    print("actual_workload_speedup=UNKNOWN")


if __name__ == "__main__":
    main()
```

```bash
python3 compare_gpu_fixture.py
```

**EXPECTED — simulated-data calculation, not GPU telemetry.** Initial GPU activity mean `(10+90+20)/3 = 40%`; revised `(55+65)/2 = 60%`, a difference of 20 percentage points, or 50% relative to the initial mean. Initial memory activity `(5+30+8)/3 = 14.3333%`, coverage 3/3; revised `15/1 = 15%`, coverage 1/2. Replacing missing with zero would incorrectly produce 7.5%. Every occupancy is 50%, including the fictional AMD row after normalizing bytes. Neither comparable capacity accounting nor equivalent activity is demonstrated. Serial step duration is 200+100=300 ms initially and 50+100=150 ms after the fictional change. Expected step rate is 1000/300=3.3333 and 1000/150=6.6667 steps/s. Modeled speedup is 2×, not an actual model benchmark. Report these as calculations from simulated inputs, not actual observations.

## 11. Six engineering investigations

All cases below are **SIMULATED**. In each, distinguish observation, competing hypothesis, discriminating evidence and authorized next action.

| Situation | Hypothesis and alternative | Evidence needed / next action |
|---|---|---|
| AMD busy 40%, NVIDIA mean 40% | May be similar activity, or different engines/windows/aggregation | Compare semantic contracts; no equality claim; evaluate equivalent successful work later |
| AMD 50% VRAM occupancy, low GFX activity | Loader starvation, but a burst may be missed | Align host CPU, I/O and application progress with activity samples |
| AMD hotspot 85°C, NVIDIA GPU sensor 70°C | Different sensor domains, not necessarily overheating | Obtain exact sensor identity, model limits, clocks and supported protection events; escalate rather than alter cooling |
| Two reports 120 W each, one is APU SoC power | Different included components | Match domains and time intervals before energy comparison |
| Process GPU memory unavailable | Unsupported accounting or visibility restriction, not zero allocation | Preserve N/A, verify version/scope and obtain authorized application metrics |
| AMD SMI inventory works but model fails at initialization | Runtime/framework mismatch, unsupported device or access restrictions | Preserve error and inventory, use Lesson 33 compatibility workflow; no driver modifications |

For any claimed bottleneck, document a baseline and one competing explanation; record actual output correctness and time bounds before an authorized remediation. If authorized owners later change software, preserve previous configuration, plan rollback, verify function and repeat comparable measurements. Do not perform any remediation as part of this file. On shared infrastructure, stop and escalate if a device-health or privacy concern is suspected.

## 12. Engineering workflow, portability and trade-offs

A multi-vendor monitoring service needs an adapter for each supported API/release. The adapter retains the original vendor field, a normalized unit only when conversion is proven, device scope, version and availability. Each measurement carries collection timestamps and native window where known. Missing fields have explicit status (unsupported, missing, denied, error, unknown); do not claim why a generic N/A occurred without evidence. The service can compare trends within a verified series, and display vendor-specific activity side by side without treating them as the same metric. For service-level comparisons, use equal correct workload, batch/concurrency, input distribution, warm-up and measurement window; record resource limits, precision, and software stack. Use device metrics as diagnostic context rather than scoring hardware by one percentage.

| Approach | Benefit | Limitation |
|---|---|---|
| Interactive vendor CLI | Quick human diagnosis | Format and feature drift; startup overhead |
| Supported library/API | Versioned telemetry integration | Still needs compatibility and schema tests |
| Read-only Linux sysfs/hwmon | Independent supporting observations | Field availability and semantics vary by driver |
| Simulated data | Repeatable reasoning with no GPU cost | Cannot verify real device performance or permissions |
| Application progress metrics | Direct useful-work evidence | Does not by itself locate the hardware bottleneck |

Keep polling bounded; each invocation uses CPU time, driver resources and potentially cached data. Measure overhead only in a later approved experiment. For cost awareness, prioritize successful requests per allocated GPU-hour and verified quality over displayed engine activity; do not derive GPU-hour cost or actual energy savings without duration, allocation/pricing and measured workload data. A high-busy GPU may still be inefficient if the computation is redundant. A low-busy GPU may be meeting a latency target at low traffic. No hardware purchase or live benchmark is necessary for mastery of this lesson.

**Evidence template:** Label (OBSERVED / SIMULATED / CALCULATED / HYPOTHESIS / BLOCKED); device alias; tool/version; driver/runtime if known; source field; unit; physical/logical scope; native window; observation timestamps; availability and valid sample count; baseline/workload correctness; calculation and assumptions; competing explanation; next safe check; unresolved limits. Keep raw private evidence only in authorized storage under local retention policy. Use a sanitized report for teaching. Do not treat the simulator output as an actual CLI report.

### Common mistakes and corrections

- Using `nvidia-smi` for AMD hardware: choose by verified GPU vendor and compatible stack, not CPU brand.
- Treating AMD SMI as a required installation on legacy hosts: inspect existing supported tools; migration is a separate approved change.
- Combining GPU busy, memory busy and occupancy: they are different dimensions. Percentages do not make them interchangeable.
- Treating device index as permanent: verify private identity mapping each session and before collection.
- Treating blank/N/A as zero: preserve the status and report known-sample coverage.
- Comparing APU SoC and board power, or edge and hotspot temperatures: match physical boundaries and definitions.
- Treating version output as proof of framework compatibility: use the next lesson's layer-specific evidence.
- Treating a report as permission to reset, tune or change a device: read-only scope is the boundary; escalate to an authorized operator.

## 13. Independent practice and answer guide

Attempt the exercises without looking at answers. Use only simulated inputs or the admitted read-only procedure.

1. An AMD GPU lab has legacy ROCm SMI but no AMD SMI. Explain your selection and what you would check before a query.
2. Interpret 40% AMD GPU busy and 40% NVIDIA GPU utilization. Identify at least three missing comparison conditions.
3. Given 6,442,450,944 bytes used and 12,884,901,888 bytes total, calculate MiB, GiB and occupancy. Is the remainder guaranteed allocatable?
4. Three memory-activity observations are 10%, N/A and 20%. Compute known mean and reporting coverage. Show the wrong zero-filled mean.
5. Convert 72,500 millidegrees Celsius and 150,000,000 microwatts. If 150 W is a verified average over 20 s, compute joules and Wh. Why cannot a single reading justify the estimate?
6. An AMD process reports 10 ms engine time, but the report does not state the window or counter type. Can you calculate utilization? What other process-identity evidence matters?
7. A GPU report contains VRAM total 16 GiB, visible VRAM total 8 GiB, and GTT total 32 GiB. Can you claim 56 GiB local VRAM? Explain.
8. Produce a sanitized evidence report for Fixture D versus AMD-A. Include both activity results, coverage, occupancy, comparison caveat, a competing hypothesis and a discriminating next check. State whether real performance improvement is established.

### Answer guide

1. Use existing legacy read-only display options only after version/help and private device identity/scope confirmation; absence of the successor is not a reason to install it during this task.
2. Same displayed number does not establish matched engine scope, sampling window, aggregation, device scope or workload. No equivalence claim.
3. Used = 6,144 MiB = 6 GiB; total = 12,288 MiB = 12 GiB; occupancy 50%; nominal remainder 6 GiB. Allocation depends on accounting, reservation, fragmentation and concurrent use.
4. Known mean `(10+20)/2 = 15%`; coverage 2/3 = 66.6667%; erroneous zero fill `(10+0+20)/3 = 10%`.
5. 72.5°C, 150 W; `150 × 20 = 3,000 J`; `3000/3600 = 0.833333 Wh`. Actual interval average must be established independently, with matched power boundary.
6. No. Require interval and meaning (cumulative or window duration, engine aggregation), supported definition, PID namespace, lifetime, ownership and device identity. Do not infer per-process duty cycle from time alone.
7. No. Visible VRAM may be a subset of total VRAM, and GTT is a distinct host-backed GPU-accessible memory domain. The reported local total is 16 GiB, not the sum.
8. SIMULATED, initial NVIDIA 40% (3/3), revised 60% (2/2), AMD busy 40% (one illustrative row); occupancy 50% for each record using matching units but unverified definitions. Native windows unknown. Loader wait versus sampling artifact is a hypothesis; align independent correct-work progress, loader times and matched telemetry under approved conditions. Modeled 2× step-rate ratio is not a real improvement claim.

## 14. Mastery verification and downstream dependencies

The learner should be able to explain the difference between `rocm-smi` and `amd-smi`, select tools by supported platform and version, describe the management path without confusing it with the compute runtime, name two nonportable metrics, identify VRAM/GTT distinctions, interpret sensor and power domains, and calculate the fixture results with units and coverage. Complete all eight exercises and produce the evidence report. Demonstrate a safe admitted read-only path or explicitly blocked path; never require a real GPU or elevated access to pass the offline exercise. A safety violation, fabricated telemetry, missing-as-zero substitution, unsupported equivalence or incorrect denominator is a mandatory correction before mastery. Recalculate incorrect values and explain why the correction matters before continuing. Learner mastery is assessed by actual learner work, not the existence of this file.

Reuse this file in [33 — GPU driver/runtime compatibility](33-gpu-driver-runtime-compatibility-and-device-visibility.md) (scheduled next; not yet required to exist), GPU sampling Lab 06, training-slowdown Lesson 42, inference-performance Lesson 43 and later accelerator infrastructure workflows. Retain the same labels, scope rules and data provenance. Do not re-teach framework installation or detailed accelerator profiling here. End of lesson.
