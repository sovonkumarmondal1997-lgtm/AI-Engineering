# Lab 06 — Sample GPU utilization and memory or use recorded metrics

**Discipline:** Computer Fundamentals · **Stage:** Linux Fundamentals · **Module:** 05 — Linux Performance Monitoring and Troubleshooting  
**Position:** Scheduled file 52/66; laboratory 06/08.  
**Level:** Beginner to advanced foundational diagnostic practice.  
**Mode:** Read-only, authorized accelerator monitoring OR offline evidence analysis.  
**Expected study time:** 90–150 minutes including independent work; actual monitoring consists only of short bounded queries.  
**Completion condition:** Demonstrate evidence interpretation independently; separately record whether hands-on GPU observation was performed. A GPU is not a purchase prerequisite.

## 1. Purpose and prerequisite check

The engineering problem is deceptively simple: a training job progresses slowly while a GPU dashboard shows an apparently underutilized device. Which measurement tells you whether the device is waiting, executing, holding memory or constrained by a host-side resource? A GPU monitoring command alone cannot tell you. This laboratory turns multiple measurements into a defensible, scoped finding. You will build a small telemetry worksheet, document its definitions and scope, compute statistics without silently filling missing values, correlate the host and accelerator observations, and explain alternative mechanisms.

This lab reuses, rather than replaces, the following lessons:

| Prerequisite | Reuse in this lab |
|---|---|
| [Hardware inventory](../SC05-Hardware-Inventory-Kernel-Errors-and-Device-Health/17-lsblk-lspci-lsusb-and-hardware-inventory.md) | Device identification versus functional capability |
| [Temperature and thermal throttling](../SC05-Hardware-Inventory-Kernel-Errors-and-Device-Health/27-sensors-temperature-and-thermal-throttling-awareness.md) | Device-specific thermal limits and sensor meaning |
| [Cgroup limits](../SC07-Resource-Limits-and-Pressure-Monitoring/24-cgroup-resource-limits-cpu-memory-and-oom-events.md) | Host versus container entitlement |
| [PSI](../SC07-Resource-Limits-and-Pressure-Monitoring/25-proc-pressure-cpu-memory-io-and-pressure-stall-information.md) | Stall-time observations, not occupancy |
| [NVIDIA inventory](../SC08-GPU-Monitoring-and-Accelerator-Compatibility/29-nvidia-smi-gpu-inventory-utilization-memory-and-temperature.md) | Field semantics |
| [GPU processes and sampling](../SC08-GPU-Monitoring-and-Accelerator-Compatibility/30-nvidia-smi-processes-query-gpu-and-sampling.md) | Process scope and intervals |
| [GPU topology](../SC08-GPU-Monitoring-and-Accelerator-Compatibility/31-nvidia-smi-topology-and-gpu-interconnect-awareness.md) | Topological paths versus actual transfer rates |
| [AMD vendor tools](../SC08-GPU-Monitoring-and-Accelerator-Compatibility/32-rocm-smi-amd-smi-and-vendor-specific-gpu-tool-awareness.md) | Tool and metric portability |
| [Driver and runtime compatibility](../SC08-GPU-Monitoring-and-Accelerator-Compatibility/33-gpu-driver-runtime-compatibility-and-device-visibility.md) | Independent software layers |
| [Training slowdown](../SC11-ML-Training-and-AI-Inference-Performance/42-training-job-slowdown-gpu-starvation-and-data-loading-bottlenecks.md) | Fixed-work progress and loader hypotheses |
| [Inference performance](../SC11-ML-Training-and-AI-Inference-Performance/43-inference-latency-throughput-and-resource-saturation-basics.md) | Correct response throughput rather than device activity |
| [Lab 01](01-collect-cpu-memory-disk-and-network-baseline.md) and [Lab 02](02-identify-cpu-bound-vs-io-bound-synthetic-workloads.md) | Scope, timestamp, counter rate, correctness and synthetic versus physical I/O |
| [Incident investigation](../SC12-Controlled-Benchmarking-Incident-Response-and-Recovery/45-incident-triage-hypothesis-evidence-and-root-cause-analysis.md) | Hypothesis, evidence, disconfirming test and escalation |

Before proceeding, explain: (a) the difference between CPU utilization and a waiting process; (b) why an application may retain allocated VRAM while idle; (c) what a measurement interval means; (d) the difference between a GPU driver and a runtime library; (e) why a read-only permission failure does not authorize sudo. If you cannot answer, revisit the associated lesson. Familiarity with TSV, `awk`, `date`, shell quoting and the Lab 01 evidence convention is required. No Python, CUDA programming, ML framework or real training job is required.

### 1.1 Observable learning objectives

At completion you should be able to select the correct vendor utility, establish a single device's identity and authorized scope, capture up to three comparable observations without starting a workload, interpret capacity, activity, power and temperature independently, identify missing fields, reconcile process evidence with device telemetry, perform scoped unit conversions and valid-count means, sketch the software and interconnect layers, document compatibility against exact versions or mark it unresolved, identify at least two plausible alternate causes of low utilization, and independently reproduce calculations. Live practical competency requires actual authorized tool execution, not merely knowing the command.

## 2. Choose an admitted route; safety is a mandatory gate

| Route | Requirements | Evidence you may claim |
|---|---|---|
| A1 NVIDIA | Owned/explicitly approved private GPU lab, existing supported driver and NVIDIA SMI | Actual authorized device observations after execution |
| A2 AMD | Same scope, existing supported AMD SMI or legacy ROCm SMI | Actual AMD-specific observations after execution |
| B1 recorded | Approved export with real source, device, date, versions, scope, field definitions and redaction | Analysis of another recorded environment only |
| B2 simulated | Supplied Fixture D; no accelerator or vendor tool required | Analytical reasoning using synthetic measurements only |

These are two learning paths (live A, offline B) with vendor/provenance variants. Choose exactly one primary source set for the worksheet. Do not mix different devices or provenance in a group mean. If hardware, permissions, compatible utility or field definitions cannot be confirmed, choose B. A GPU device visible to a container may not be allocated to you; visibility is not authorization. A GPU-free VM is suitable for B. WSL, MIG, virtual GPUs, containers and integrated/shared-memory devices can have different counters and scope. No access to a remote or paid resource is needed.

### 2.1 Admission checklist

Use a dedicated ordinary-user Bash shell in an authorized disposable Linux lab VM, or an owner-approved private dedicated accelerator lab with equivalent recovery and isolation for read-only queries. Record the owner, approval, one selected device, exclusive monitoring scope, permissible telemetry, approved local workspace and resource envelope. For any live route verify all visible devices/processes in a query's scope are approved; otherwise avoid enumeration and process tables, request a sanitized export or choose B. No workload may be launched, stopped, reconfigured or moved for this lab; observe an otherwise quiescent authorized lab, or analyze an existing approved recording of a changing workload. No observation of other users' jobs. No purchases, cloud provisioning, driver/tool installations, permission adjustments, clock/power/fan/partition changes, resets, profilers or real ML tests. No sudo. Do not set visibility variables to get around isolation. Do not use an unknown vendor binary or download a script. Query startup can itself affect timing/power and wake a device; read-only is not zero overhead.

| Limit | Requirement |
|---|---|
| Target | One preapproved device, one scope (physical or specified logical partition) |
| Samples | Three one-shot observations, maximum five if explicitly preapproved; never unbounded polling |
| Cadence | Nominal one second between one-shot observations if possible; measure actual brackets and gaps, do not pretend regular spacing |
| Collection deadline | Each vendor invocation has a 5 s TERM watchdog; any looped vendor query must end within configured 8 s watchdog; this lab does not require loop mode |
| Host observations | One collector group at a time; `vmstat 1 4` gives three interval reports after the initial report |
| Files | No workload allocation; maximum 8 MiB of evidence; >64 MiB available and at least 64 free inodes in the private local filesystem |
| Thermal and power | Use existing approved device-specific sensor/limit context. If unknown, do not attempt workload generation; stop observation on warning, unexpected power state, permission/error, responsiveness loss or budget breach |
| Process inspection | One approved device table, only if the entire returned scope is authorized; retain anonymized authorized rows only |
| Recovery | End observer, check it returned; if stalled, stop further work and notify owner. Do not reset GPU or kill workloads |

`timeout` sends a termination request to its launched command at the deadline. It is not a guarantee of termination for a stuck driver call. Never retry repeatedly or use broad signals to force cleanup. If the query does not return, request owner assistance via the lab's console; mark cleanup unverified. If there is no admitted shell, do the paper calculations only and do not run setup.

### 2.2 Tools and availability

`nvidia-smi` (NVML-based), `amd-smi` (AMD management interface), and legacy `rocm-smi` (older interface) are alternative vendor tools, not interchangeable. Use the approved installed binary and local help for exact release. `date`, `timeout`, `free`, `vmstat`, `awk`, `sha256sum`, `df`, `du`, `mktemp`, `stat` and `uname` support the evidence workflow. `lscpu` and authorized hardware inventory from SC05 may be reused. `nvcc --version` is optional if already installed; compiler version is not proof of runtime library loaded by a framework. No device discovery with all-device commands unless all returned scope is approved. Check only paths before choosing route, not bare vendor commands that may list processes.

## 3. Metric dictionary and architecture

```text
Application / framework (actual work, completed steps or successful requests)
          | runtime API + loaded user-space libraries
          | device visibility and permission boundary
          v
Kernel driver <----> vendor management interface <----> read-only CLI
          |                                    (sampled device telemetry)
CPU + host RAM --- root complex / PCIe / fabric --- GPU compute + device memory
          |                                                |
    storage / network                                 other engines
    input preparation                                  copy, encode, decode
```

A device query is not a compute kernel launch, and querying successfully is not evidence that an arbitrary application binary can execute. A driver manages device access; the runtime and application determine which compute API/features are required; interconnect topology determines possible paths but does not measure bandwidth. Logical devices or partitions can expose a different memory capacity or set of metrics from the physical card. A management query's index can differ from the framework's device index; preserve a private identity mapping and publish a pseudonym such as `GPU-A`. Index alone is unstable across enumeration changes.

| Field | What it means | What it does NOT establish |
|---|---|---|
| NVIDIA GPU activity (%) | Share of the device's supported internal measurement window with GPU kernels active | FLOPS, tensor-core utilization, completed training work or fraction of all SMs busy |
| NVIDIA memory activity (%) | Share of supported window with device-memory reads/writes | VRAM occupied or achieved bandwidth as % of peak |
| AMD engine busy (%) | Specific reported engine and vendor-defined window | Equivalence to NVIDIA GPU utilization |
| Used/total VRAM | Capacity counters in documented matching units and scope | Live tensor size, leak, or exact allocatable memory |
| Occupancy (%) in this lab | `100 * used / total`, memory-capacity ratio only | Compute-unit occupancy or memory activity |
| Temperature (°C) | Reading from named sensor (edge/hotspot/memory/etc.) | Universal safety or throttling threshold |
| Power (W) | Reported power for named scope/averaging method | Energy by itself or per-request cost |
| Process GPU memory | Resource attributed to visible process in supported accounting | All allocations, ownership proof or full per-process GPU use |
| Host CPU | Interval activity from Lab 01, system or process/cgroup scope | Device busy time |
| Host MemAvailable | Kernel estimate of available host RAM | GPU memory or guaranteed allocation headroom |
| Progress | Successful correct work per defined time boundary | GPU activity when no work is counted |

GPU busy windows can be shorter than polling intervals; repeated samples can miss bursts, and back-to-back values can overlap. Distinguish the vendor's window from the collector's cadence and capture duration. Activity percent is bounded 0–100 by its definition; legitimate zero is different from unsupported `N/A`, denied, missing, invalid or stale. Use reason fields. A valid numerator of 0 and positive denominator gives real zero occupancy. Do not divide by missing or zero total. Device reserved memory, driver accounting, allocator caching, partitioning and shared memory complicate attribution; `total - used` is arithmetic headroom, not a safe allocation promise. Decimal MB and binary MiB are different; convert only from documented units. 1 MiB = 1,048,576 bytes; 1 GiB = 1,024 MiB. Temperature and power across GPUs must have comparable sensor/board scope. Distinguish watts (rate) from joules (energy). Do not estimate energy without aligned power/time semantics.

## 4. Guided setup and host baseline (live route only; offline paper alternative in §7)

Perform manual admission first. Commands below are designed for a fresh dedicated Bash shell under an approved local directory; never execute as root. If any gate fails, stop before collection. Preserve exact command/status and raw output privately; do not publish raw IDs. `LC_ALL=C` stabilizes numeric formatting; `TZ=UTC` applies to shell time utilities, not necessarily the vendor's own clock.

```bash
# First verify the owner-approved lab, limits, permissions and scope manually.
if [ "$(id -u)" -eq 0 ]; then printf 'Root refused\n' >&2; exit 1; fi
export LC_ALL=C TZ=UTC
set -o pipefail
pwd -P; df -Pk .; df -Pi .; free -h
# Stop manually if memory/cgroup headroom or local filesystem is unknown.
df -Pk . | awk 'NR==2 && $4 ~ /^[0-9]+$/ && $4>65536 {ok=1} END{exit !(ok && NR==2)}' || exit 1
df -Pi . | awk 'NR==2 && $4 ~ /^[0-9]+$/ && $4>=64 {ok=1} END{exit !(ok && NR==2)}' || exit 1
umask 077
LAB=$(mktemp -d "$PWD/linux05.gpu.XXXXXXXX") || exit 1
cd -- "$LAB" || exit 1
mkdir raw || exit 1
printf 'tag\tstart_utc\tend_utc\tstatus\n' > command-status.tsv
printf '%s\n' 'Complete admission.txt before continuing.'
for tool in nvidia-smi amd-smi rocm-smi; do command -v "$tool" || :; done
```

Create `admission.txt` with: approved owner/role (use alias), local path, privacy scope, device alias and private selector, route, known temperature policy and expected quiescence, filesystem and cgroup headroom, time zone and stop plan. Record the route and known host OS/kernel from `uname -sr` (private), CPU entitlement, visible environment and VM/container boundary in `context.md`. Do not inspect unrelated environment variables or host identifiers. If thermal policy or hardware identity unknown, prefer B. No automatic admission claim follows from `df` or `free` alone.

### 4.1 Bounded evidence collector

This helper records one synchronous query at a time. Tags are fixed safe identifiers; output paths are new. `timeout` wraps the selected command only; no arbitrary shell evaluation. The child-local file limit uses Bash non-POSIX 1024-byte units and never raises an inherited finite limit. If the existing limit is lower than 128 KiB, retain it, and treat truncated evidence as invalid. Guard per file is not an aggregate guarantee: keep the number of calls below the budget and measure total size after each. Stop at any nonzero command status; retain it, never turn it into a metric value.

```bash
# Use the same admitted shell and private directory from §4.
collect() (
    set -o pipefail
    tag=$1; shift
    [[ $tag =~ ^[a-z][a-z0-9-]{0,30}$ ]] || exit 1
    [[ $(pwd -P) == "$LAB" && $(id -u) != 0 ]] || exit 1
    [[ -d raw && ! -L raw && -f command-status.tsv && ! -L command-status.tsv ]] || exit 1
    [[ ! -e raw/$tag.out && ! -L raw/$tag.out && ! -e raw/$tag.err && ! -L raw/$tag.err && ! -e raw/$tag.cmd && ! -L raw/$tag.cmd ]] || exit 1
    # Check total evidence apparent bytes, leave >= 384 KiB margin.
    bytes=$(du -sb . | awk 'NR==1 {print $1}') || exit 1
    [[ $bytes =~ ^[0-9]+$ ]] && (( bytes <= 8388608-393216 )) || exit 1
    set +o posix
    lim=$(ulimit -Sf) || exit 1
    if [[ $lim == unlimited ]]; then ulimit -Sf 128 || exit 1
    elif [[ $lim =~ ^[0-9]+$ ]]; then
        if (( lim > 128 )); then ulimit -Sf 128 || exit 1; fi
    else exit 1; fi
    printf '%q ' "$@" > "raw/$tag.cmd" || exit 1
    printf '\n' >> "raw/$tag.cmd" || exit 1
    start=$(date -u +%Y-%m-%dT%H:%M:%S.%NZ) || exit 1
    if timeout 5s "$@" > "raw/$tag.out" 2> "raw/$tag.err"; then rc=0; else rc=$?; fi
    end=$(date -u +%Y-%m-%dT%H:%M:%S.%NZ) || exit 1
    printf '%s\t%s\t%s\t%s\n' "$tag" "$start" "$end" "$rc" >> command-status.tsv || exit 1
    printf '%s: status=%s; inspect private evidence before next query\n' "$tag" "$rc"
    exit "$rc"
)
collect host-before free -m || printf 'STOP: use offline route\n' >&2
```

Read `raw/host-before.out` and the status before continuing. The helper's 5-second watchdog covers each invocation, not the total manual exercise. Record an explicit start/end and duration of the entire sampling sequence; if delayed, label irregular timing. No repeat if deadline, permission or identity failure. A `%N` timestamp is formatting resolution, not measured clock precision. Use an owner-approved UTC clock and record clock shifts/unknown offsets. For each sample, store start/end bracket; use `/proc/uptime` as optional monotonic-relative check, not exact vendor sample time. Do not silently mix clocks.

### 4.2 Host interval baseline

```bash
collect host-cpu-before vmstat 1 4
```

Inspect status and stop on unexpected failure. The first report's CPU and I/O averages are since boot, while memory/process columns are instantaneous. Keep it raw but exclude its CPU interval average from your three-interval summary. Note `r`, `b`, `us`, `sy`, `id`, `wa`, `st`, `si`, `so` and available memory using the definitions from Lab 01. The CPU scope may be host/guest rather than the GPU application's cgroup; record entitlement separately using the prior approved cgroup path. Host samples before and after GPU sampling bracket the device series; they are not simultaneous per-row observations. If an approved prior baseline exists, compare only equivalent scope and workload state. Do not claim host-to-device causal timing when windows do not overlap.

## 5. Guided live path A — select only one vendor

**Do not run both paths.** The code assumes all necessary authorization, fresh collector tags, ordinary-user shell, private workspace, known single selected device and supported installed syntax. For every command, review its return status and actual output before proceeding. Do not blindly paste a sequence if one command fails. Do not pass user-supplied arbitrary arguments to `collect`.

### 5.1 A1 — NVIDIA inventory and selection

Record approved installed binary location and release via local help. Use `nvidia-smi -L` only when the full returned device scope is authorized; output includes UUIDs, so retain privately and redact. Otherwise use approved owner-provided identity for the selected card, and skip global inventory. Read `--help-query-gpu` (field list) and `--help-query-compute-apps` (compute process fields). Use `-i` with approved private device UUID where supported; never assume 0 is your card. For this example a numeric index is entered only after the owner confirms mapping; recheck identity after collection. If index changes or partition/device scope ambiguous, do not use this example.

```bash
# A1 only. Check exact flags against installed release before collecting.
read -r -p 'Approved NVIDIA GPU index: ' GPU || exit 1
[[ $GPU =~ ^[0-9]+$ ]] || exit 1
collect nv-help nvidia-smi --help-query-gpu
# Inspect help and proceed only if all requested fields supported by CLI.
```

```bash
collect nv-inventory nvidia-smi -i "$GPU" --query-gpu=index,name,uuid,pci.bus_id,driver_version,memory.total --format=csv
```

Store model/driver version, scope and stable identity privately. Record utility version from supported installed `--version` or approved release inventory; if not available mark unknown. `uuid` and bus ID remain private, not included in shareable worksheet. A failed query due to field name/driver/device support is not permission to change the driver. Use only fields supported by local help. If temperature, power or memory activity is unsupported at the device level, a supported CLI field may still return N/A; if the field is not recognized at all, remove it from the reviewed query before the trial and record omission. Do not convert absent power to 0 W.

### 5.2 Three one-shot NVIDIA samples

Use this block once per sample, changing only the tag (`nv-s1`, `nv-s2`, `nv-s3`). Pause about one second between observations where feasible; inspect each result and thermal policy before proceeding. The real gap includes command startup and operator review, and may be longer; record it, do not fabricate 1 s intervals. No loop flag, no background observer, no more than three for this guided exercise. `timestamp` from the device utility is kept as reported; determine its time-zone mapping or mark unknown. The surrounding UTC start/end in the ledger are always retained. Units in the header remain explicit. This is a display sample, not necessarily an independent observation of the entire gap.

```bash
# First observation. Repeat manually with nv-s2 then nv-s3, only after checks.
collect nv-s1 nvidia-smi -i "$GPU" --query-gpu=timestamp,index,utilization.gpu,utilization.memory,memory.used,memory.total,temperature.gpu,power.draw --format=csv
```

Expected schema (ILLUSTRATIVE, not actual output): timestamp, index, GPU activity %, memory activity %, used MiB, total MiB, temperature °C, power W. Compare actual header to local docs; use exact numeric values and units in private mapping. N/A is legitimate; a malformed row or failed command is not. A selected partition may expose different capacity or unavailable utilization. If query returns multiple rows unexpectedly, stop; do not average them as one device. Recheck `nv-inventory` with new tag `nv-inventory-after` after the series, compare UUID/model/scope and note any discrepancy. No other workload during collection. Do not force a change in GPU utilization for the lab.

### 5.3 Optional compute-process and topology observation

Only if approved for all returned data on the device, use one one-shot process query. `--query-compute-apps` is a snapshot of supported active compute process accounting, not an exhaustive list of all graphics/context/device memory. Use the supported field names from `--help-query-compute-apps`; `used_memory` is an example. Validate the PID against the owner's existing mapping; never signal it or read its environment. Record only approved anonymized rows. If visibility is limited or the tool returns no entries, record exactly that; do not infer zero total allocations or absence of all processes. If the entire process list cannot be authorized, omit the command and analyze the process scenario in §8 instead.

```bash
# Optional, only if supported and the entire returned scope is approved.
collect nv-process nvidia-smi -i "$GPU" --query-compute-apps=pid,used_memory --format=csv
```

For a topology sketch, prefer approved prior inventory. If the entire matrix scope is private and approved and local version supports it, `collect nv-topology nvidia-smi topo -m` is a one-shot option. Read the legend; PCIe path categories, NUMA affinity, NVLink if present and device mapping are topology, not measured transfers. The matrix may include NICs and other GPUs: skip if those are not in scope. Do not publish physical IDs or CPU-affinity details beyond approved aliases. No bandwidth test.

### 5.4 A2 — AMD inventory, selection and samples

AMD SMI is the successor to ROCm SMI; installed releases vary. Bare `amd-smi` may show all GPU/process data; do not use it. `amd-smi version`, `amd-smi metric --help`, `amd-smi static --help`, `amd-smi process --help` are supported in documented modern versions; inspect help first. `amd-smi list` can show all device IDs, so only use when the full scope is approved. Obtain approved device identity and verify selector mapping privately; index can differ from HIP ID. Use owner-provided mapping if listing not permitted. `amd-smi static --gpu` scopes inventory, but fields may include identifiers and firmware information. Only collect permitted fields; omit if scope cannot be guaranteed. Record existing driver and tool version, device model, partition mode and exact release, not a guess. No installations.

```bash
# A2 only, in the admitted shell. Review command help and status individually.
read -r -p 'Approved AMD GPU index: ' GPU || exit 1
[[ $GPU =~ ^[0-9]+$ ]] || exit 1
collect amd-help amd-smi metric --help
```

The following one-shot command uses documented modern AMD SMI options; run only when the installed help confirms all requested flags and the selected scope. For older releases choose the appropriate documented equivalent or skip to B. If version-specific optional fields are not available, omit them explicitly before collection. Repeat with `amd-s2`, `amd-s3` only after inspection, with nominal one-second spacing and actual gaps recorded. AMD may report several engines, sensors and memory pools; select one named engine, one memory pool and one sensor definition consistently. Do not map GTT or total process memory into VRAM without a documented basis.

```bash
collect amd-s1 amd-smi metric --gpu "$GPU" --usage --mem-usage --temperature --power
```

Expected shape: per-device engine activity, memory pool usage, temperature sensors and power fields with units (ILLUSTRATIVE description only). Record missing fields as N/A with reason; preserve actual unit labels (MB may be vendor-defined; verify conversion before using MiB). Do not equate GFX busy with NVIDIA kernel activity without matching definitions/windows. A selected partition may return several subentries: choose only the preapproved unambiguous scope, else stop. Verify approved identity after sampling. Optional process query: `collect amd-process amd-smi process --gpu "$GPU"` only if all returned scope authorized and installed release supports it; redact process names and PID, distinguish CPU/GTT/VRAM fields. Optional topology: use owner-provided sketch or supported `collect amd-topology amd-smi topology --gpu "$GPU"` only if related devices in returned scope are approved. Do not run `set`, `reset` or any management operation that changes state.

**Legacy ROCm SMI alternative:** inspect `rocm-smi --help` only after admission and verify exact installed release, device selector and read-only display flags (GPU use, memory info, temperature/power where supported). Do not copy flags from AMD SMI into it. Write the precise selected read-only command in the worksheet and obtain approval before running one invocation under the same collector. If the exact selector, versioned semantics or bounded behavior cannot be established, use B. This lab intentionally does not supply a universal legacy command because flags and memory-pool output vary. No migration or installation exercise.

### 5.5 Host post-observation and live evidence reconciliation

```bash
# Run only after successful completion of the GPU observation sequence.
collect host-after free -m
```

Optionally use `collect host-cpu-after vmstat 1 4` once after the preceding command has returned, under identical host scope. Inspect status and record three interval rows as in §4.2. Compare MemAvailable, CPU/blocked-task and PSI evidence from Lab 01 only within actual brackets and with matching units. A gap between collectors is not direct correlation. Without actual workload progress logs (none are generated by this lab), label progress N/A and do not diagnose starvation from idle observation. If an approved existing recorded workload provides timestamped progress, preserve it as a distinct source; align identity, time base, workload and metric windows before linking. Do not start a workload to obtain a progress point. Unexpected activity may indicate an unauthorized workload; stop and notify owner rather than inspecting/killing it.

## 6. Topology and compatibility worksheet — both routes

Create a topology sketch for one selected device. For B2 draw a hypothetical architecture, label every unknown. For B1 reuse the actual approved recording's inventory and do not assume the model's physical topology. Include host CPU/NUMA, RAM, PCIe/root complex or other documented fabric, physical GPU versus logical slice, device memory, driver boundary, runtime/toolkit, application and collector. Draw a separate path for telemetry. Indicate uncertain links with `?` and no speed claims. An inventory of a PCIe path is not a measured transfer rate. Integrated GPUs may share memory instead of using separate VRAM; do not force discrete-device assumptions onto them.

| Compatibility record field | Value to establish |
|---|---|
| Date and provenance | Observed, recorded or simulated; UTC/clock details |
| Device alias, model, physical/logical scope | Approved private mapping and published alias |
| OS/kernel and virtualization | Native VM, container, WSL or unknown |
| Vendor CLI and exact release | Actual reported version or unknown |
| Kernel driver version | Reported installed driver; not just toolkit |
| Runtime and toolkit | Existing approved runtime/package inventory; nvcc version if relevant |
| Application requirement | Exact version/platform/GPU support requirement from owner-approved metadata; unknown if no app |
| Vendor release document | Exact versioned compatibility matrix/title, access date and matched row |
| Match and limitations | Documented compatible combination, mismatch or unresolved; no computation certification |

For NVIDIA, the CUDA compatibility value printed by management tools describes driver support, not necessarily an installed toolkit or runtime loaded by an application. Find the relevant CUDA release compatibility documentation for the exact app requirement and driver; minor-version or forward-compatibility support may have feature/platform restrictions. For AMD, compare exact GPU architecture, operating system/kernel, driver and ROCm release against the corresponding supported matrix. A generic recent matrix is not proof for an older installed release. For either, a tool being available or a device enumerating is not a runtime execution test. If documentation is unavailable, record `UNRESOLVED`; do not invent versions or a matching row. Online verification can use separately available approved documentation; do not create network traffic from the lab VM for this exercise. In B2 no actual model/driver is supplied, so the correct record is unknown compatibility, plus a hypothetical layer sketch. No configuration changes or application launch to verify compatibility.

## 7. Guided offline path B — original data and calculations

### 7.1 Provenance and selection

No actual recording is supplied with this lab. If an approved recorded dataset becomes available, verify its collection owner/source, UTC or time zone, collection brackets and cadence, exact device model/partition/driver/tool release, supported metric definitions/units, workload scope and progress, data transformations and permission to use. Preserve the source hash if provided and compare against the received bytes; a checksum demonstrates byte consistency, not truth or authorization. If these are missing, classify as unverified export and do not use it as verified recording; instead use B2. A screenshot alone often lacks sampling window and provenance. Do not relabel B1 as observations on your own computer. Analyze at most five comparable rows in this exercise; preserve selection rule without cherry-picking. Never assume any recording comes from the current lab environment. Use a worksheet on paper if local execution is not admitted.

### 7.2 Original roadmap Fixture D — preserved verbatim

No actual GPU recording was supplied. Fictional NVIDIA-style samples below use equal 1-second polling intervals; utilization is a displayed activity sample, not exact one-second FLOPS. The memory activity field is read/write activity time, not occupancy. Step times are illustrative stage values for a nonoverlapped toy pipeline, not real model execution.

| sample | GPU activity % | memory activity % | used MiB | total MiB | temp °C | loader ms | compute proxy ms | note |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| 1 | 10 | 5 | 4096 | 8192 | 55 | 200 | 100 | loader-wait case |
| 2 | 90 | 30 | 4096 | 8192 | 56 | 200 | 100 | burst; sampled activity varies |
| 3 | 20 | 8 | 4096 | 8192 | 56 | 200 | 100 | loader-wait case |
| 4 | 55 | 15 | 4096 | 8192 | 57 | 50 | 100 | revised case |
| 5 | 65 | N/A | 4096 | 8192 | 57 | 50 | 100 | memory activity unsupported in sample |

For samples 1–3 mean displayed GPU activity = 40%, occupancy = 50%. For samples 4–5 mean displayed GPU activity = 60%, occupancy unchanged. Exclude unavailable field rather than replacing with zero; report sample count. Serial model expected step time 300 → 150 ms, expected rate 3.33 → 6.67 steps/s; verify fixed work in a real task before claiming improvement. A fictional AMD busy reading of 40% must not be equated with NVIDIA's without matching definition/window. If GPU is available, collect an authorized separate recorded set with actual model, driver, tool version, time, scope, supported metrics and redaction; never relabel this fixture as recorded.

### 7.3 Work through the numbers (CALCULATED from SIMULATED fixture)

Phase A includes samples 1–3, Phase B samples 4–5. Treat these as separate toy workload phases, not one combined trend with a common condition. Calculate occupancy per row: `4096 / 8192 × 100 = 50%`. Used memory is 4 GiB and total 8 GiB; arithmetic remaining capacity is 4096 MiB, not guaranteed allocatable space. GPU activity Phase A: `(10+90+20)/3 = 40%`, range 10–90%, median 20%, n=3. Phase B: `(55+65)/2 = 60%`, range 55–65%, median 60%, n=2. Difference 20 percentage points; relative change 50% from 40, not 20% relative. Neither says achieved throughput rose by 50%.

Memory activity A: `(5+30+8)/3 = 43/3 = 14.33%`, n=3; B: `15/1 = 15%`, n=1 of 2. Treating N/A as zero would yield 7.5%, a false depression. Valid counts and missing reasons belong with each mean. Temperature A range 55–56 °C, B 57–57 °C; no threshold or model is provided, so no thermal safety or throttling verdict. Power is not supplied; write N/A, not 0. Process and host metrics are absent in the original fixture; use the separate synthetic exercise below, not invented rows appended as original observations.

### 7.4 Serial toy pipeline and fixed work

```text
Phase A: [ loader 200 ms ][ compute proxy 100 ms ] = 300 ms
Phase B: [ loader  50 ms ][ compute proxy 100 ms ] = 150 ms
```

The serial idealized rate is `1000 / step_ms`: 3.333... versus 6.666... steps/s, theoretical 2× speedup and 50% latency reduction. Loader fraction drops from `200/300 = 66.67%` to `50/150 = 33.33%`. Compute-proxy time fraction rises from `100/300 = 33.33%` to `100/150 = 66.67%`. These fractions are not the 40% and 60% GPU sample means. With ideal steady-state overlap and no extra overhead, the lower bound on period is `max(loader, compute)` = 200 then 100 ms (5 then 10 steps/s), excluding fill/drain effects; a different model, not an observed pipeline. For six fixed steps, serial predicted durations 1.8 s versus 0.9 s; correctness and same work are required before a real speedup claim. See lesson 42 for actual CPU-only mock design; do not launch that workload in Lab 06. Synthetic delays are not GPU computations or physical storage waits. The original fixture supports a loader-wait hypothesis, not an independently proven cause in a real model.

### 7.5 Worksheet and optional offline validator

Create a sanitized TSV with columns exactly as shown. The following compact fixture is a transcription of the five original rows with phase labels and a device alias; power, timestamps and process evidence are not added as measured facts. It omits temperature only from the arithmetic helper (retain it separately in the full evidence table). `sample` is an ordinal, not a timestamp. For live/recorded rows replace values with verified transcription of the same comparable group; record actual brackets/definitions separately. Do not use this helper to aggregate different devices, vendors, sensors, scopes or provenance. It is a small structural/statistical exercise, not a general vendor CSV parser.

```text
sample	phase	device	provenance	activity_pct	mem_activity_pct	used_MiB	total_MiB
1	A	GPU-A	SIMULATED	10	5	4096	8192
2	A	GPU-A	SIMULATED	90	30	4096	8192
3	A	GPU-A	SIMULATED	20	8	4096	8192
4	B	GPU-A	SIMULATED	55	15	4096	8192
5	B	GPU-A	SIMULATED	65	N/A	4096	8192
```

In an admitted private ordinary-user workspace, save the above as `samples.tsv` using a text editor preserving tabs. Save the AWK block as `summarize-gpu.awk`. It accepts one through five sequential rows, one alias, one provenance, phases A then optional B, explicit N/A, nonnegative numeric fields, valid percentages and paired capacity values. It rejects out-of-range activity, inconsistent row structure, changing device/provenance, missing rows in ordinal sequence, zero total and used > total; intentionally rejects over-accounted cases for this simplified schema (investigate actual definition, do not discard original). A single missing capacity counterpart requires both normalized fields N/A for the worksheet, with exact raw fields/reason retained in mapping. Guard finite ranges: VRAM values <= 1,000,000 MiB for this teaching schema only. The helper prints per-phase counts and means, not a time-weighted average, and not proof of provenance. It rejects data on validation error without printing partial statistics.

```awk
BEGIN { FS=OFS="\t"; header="sample\tphase\tdevice\tprovenance\tactivity_pct\tmem_activity_pct\tused_MiB\ttotal_MiB" }
function fail() { bad=1; exit 1 }
function num(x) { return x ~ /^[0-9]+([.][0-9]+)?$/ && length(x)<=16 }
function pct(x) { return x=="N/A" || (num(x) && x+0<=100) }
NR==1 { if ($0!=header) fail(); next }
{
    if (NF!=8 || NR>6 || $1 !~ /^[1-5]$/ || $1+0!=NR-1) fail()
    if ($2!="A" && $2!="B") fail()
    if (NR==2 && $2!="A") fail()
    if (last=="B" && $2=="A") fail()
    if ($3 !~ /^GPU-[A-Z]$/ || $4 !~ /^(OBSERVED|RECORDED|SIMULATED)$/) fail()
    if (NR==2) { dev=$3; prov=$4 }
    if ($3!=dev || $4!=prov || !pct($5) || !pct($6)) fail()
    if ($7=="N/A" || $8=="N/A") { if ($7!="N/A" || $8!="N/A") fail() }
    else if (!num($7) || !num($8) || $8+0<=0 || $8+0>1000000 || $7+0>$8+0) fail()
    ph=$2; last=ph; n[ph]++
    if ($5!="N/A") { ga[ph]+=$5; ng[ph]++ }
    if ($6!="N/A") { ma[ph]+=$6; nm[ph]++ }
    if ($7!="N/A") { oc[ph]+=100*($7+0)/($8+0); no[ph]++ }
}
function mean(sum,count) { return count ? sprintf("%.2f",sum/count) : "N/A" }
END {
    if (bad || NR<2 || NR>6) exit 1
    print "phase","rows","gpu_valid","gpu_mean_pct","mem_valid","mem_mean_pct","occupancy_valid","occupancy_mean_pct"
    for (i=1;i<=2;i++) {
        ph=(i==1 ? "A" : "B")
        if (n[ph]) print ph,n[ph],ng[ph]+0,mean(ga[ph],ng[ph]),nm[ph]+0,mean(ma[ph],nm[ph]),no[ph]+0,mean(oc[ph],no[ph])
    }
}
```

```bash
# Admitted local analysis shell only. Preserve original input.
# In offline route without §4 setup, create an admitted fresh private workspace first.
if [ "$(id -u)" -eq 0 ]; then printf 'Use paper route\n' >&2; exit 1; fi
[[ -f samples.tsv && ! -L samples.tsv && -f summarize-gpu.awk && ! -L summarize-gpu.awk ]] || exit 1
[[ ! -e samples.sha256 && ! -L samples.sha256 && ! -e summary.tsv && ! -L summary.tsv ]] || exit 1
sha256sum samples.tsv > samples.sha256 || exit 1
if LC_ALL=C awk -f summarize-gpu.awk samples.tsv > summary.tsv; then
    sha256sum -c samples.sha256 || exit 1
    cat summary.tsv
else
    printf 'Invalid or unsupported worksheet; preserve and inspect\n' >&2
    exit 1
fi
```

Expected output for supplied fixture only (CALCULATED):

```text
phase	rows	gpu_valid	gpu_mean_pct	mem_valid	mem_mean_pct	occupancy_valid	occupancy_mean_pct
A	3	3	40.00	3	14.33	3	50.00
B	2	2	60.00	1	15.00	2	50.00
```

Independently recompute all six means by hand, compare to 2 decimal places, and verify the original TSV hash. A structurally valid row labeled OBSERVED does not become a real observation unless underlying provenance supports it. Compare each row with original private evidence. For invalid-input tests, save a distinct copy containing N/A in all B memory-activity fields; expected `mem_valid=0`, mean N/A. Another fresh copy with activity 101 or total 0 must fail; don't modify the original. A legitimate zero activity must pass. Additional tests are in independent practice. File budget includes all copies; keep only tiny synthetic data. Do not execute commands on an unadmitted host.

## 8. Guided diagnostic problems — supplemental, all SIMULATED

These cases are new teaching data, not additions to Fixture D or actual measurements. Each demonstrates why hardware observations need workload progress and alternatives. For each, write a symptom, evidence source, scope, hypothesis, alternative, test or escalation and status. Do not perform a real corrective action in this lab.

### Case A: low activity with high VRAM

Three displayed GPU activity samples 4%, 7%, 10%; VRAM 7168/8192 MiB across all; memory activity 2%, 4%, 3%. Mean activity 7%, memory activity 3%, occupancy 87.5%. A retained model/allocator cache while waiting is plausible. Another explanation is CPU preprocessing or synchronization. Need current phase, queue depth and correct completed work, process scope and allocation history. Do not call the high occupancy a leak or recommend dropping caches. A stable footprint alone does not show a leak, and device-memory occupancy is not a compute metric.

### Case B: aligned host pressure and progress

Assume a synthetic private one-device training trace, all rows summarize nonoverlapping 1-second windows on the same clock and workload, and CPU values are from the allowed loader thread rather than the whole host. Memory availability is host scope; CPU PSI is the workload cgroup. These values are intentionally invented for reasoning.

| Window | loader thread CPU % of one logical CPU | host MemAvailable MiB | cgroup CPU some stall % | GPU activity % | correct steps completed |
|---|---:|---:|---:|---:|---:|
| 0–1 s | 96 | 4096 | 18 | 20 | 2 |
| 1–2 s | 99 | 4080 | 24 | 15 | 2 |
| 2–3 s | 98 | 4072 | 20 | 25 | 3 |

Mean loader CPU 97.67% of one logical CPU, GPU activity 20%, 7 correct steps / 3 s = 2.33 steps/s. CPU some pressure and busy loader suggest host-side scheduling/preprocessing constraint, but neither high CPU nor low activity proves causation. Alternate: CPU quota plus a slow storage stage, phase transition or synchronous checkpoint. Compare timestamped queue readiness, cgroup throttling delta, storage waits and per-thread time from prior authorized evidence. Stable host available memory is not proof no memory stall. No change of thread count, quota or workload here. If comparing a second trace, demand identical input sizes, progress denominator, correctness and entitlement. Unlike the live host pre/post brackets, this case defines explicitly aligned intervals, so correlation is possible but causation still not established.

### Case C: vendor comparison and unit conversion

A fictional AMD engine busy 40% and a fictional NVIDIA kernel activity 40% are numerically identical. They may reflect different engines, windows and collection semantics; report them separately, do not pool. Suppose a documented byte-valued AMD VRAM counter is 4,294,967,296 of 8,589,934,592 bytes. Convert by 1,048,576: 4096/8192 MiB, occupancy 50%. That arithmetic is comparable to the original fixture's capacity ratio only if pool and partition accounting match. If output instead labels MB but unit definition is unknown, mark conversion unresolved rather than assume MiB. An APU shared-memory pool is not interchangeable with dedicated VRAM.

### Case D: power and temperature ambiguity

Suppose documented average board power 80 W across a 2-second interval, same device scope, then calculated energy = 160 J = 160/3600 Wh ≈ 0.04444 Wh. A point reading of 80 W does not establish that average. Suppose hotspot 78 °C and edge 60 °C; difference 18 °C is not a defect by itself. Need device-specific sensor/limits and thermal-throttle evidence; do not adjust fans or clocks. With an owner-reported new thermal warning, stop observing and escalate rather than benchmark to confirm. No actual cost is implied. Hypothetical allocated GPU charge ₹120/hour for fixed work of 6 hours vs 4 hours: ₹720 vs ₹480, difference ₹240; valid only if measured equivalent work and billed duration change. Activity percentage itself is not a billing rate, and allocation, idle cost, power and shared capacity are distinct. No remote expense in this lab.

### Case E: process and partition visibility

Device memory reports 4096 MiB used; approved compute-process export lists P-A 2048 MiB and P-B N/A. Known process sum 2048 MiB is a lower-information subtotal, not total memory; the remaining 2048 MiB cannot be confidently assigned to a particular process. Noncompute contexts, driver overhead, scope differences, unsupported fields and accounting timing are possibilities. Do not expose identifiers or inspect an unrelated process. Under WSL, virtualization, MIG or containers, visibility can be narrower than physical resource accounting. If PID namespace differs, same integer PID is not identity proof. Ask owner for a scoped export; do not elevate privileges. A process list empty under a limited view does not prove the physical card is unused.

### Case F: compatibility without workload execution

Owner inventory reports a visible GPU and a working management query; compiler absent, application runtime unknown. You can verify visibility and reported driver only; compiler absence does not prove runtime absent, and management tool success does not prove app compatibility. Record exact required runtime release and exact driver/model from owner metadata, then check versioned support rules. Until known, compatibility is unresolved. Do not install packages, adjust device visibility or run a test kernel in this lab.

## 9. Troubleshooting and common mistakes

| Observation | Appropriate response |
|---|---|
| GPU utility missing or wrong binary | Record absence, use B; no install or arbitrary download |
| No device or insufficient permission | Record error and scope; don't infer hardware failure; no sudo |
| CLI rejects field | Inspect versioned help, mark unsupported, do not silently substitute |
| N/A or missing device activity | Record reason; omit from valid-count mean, never zero-fill |
| Multiple device rows or index changed | Stop, verify private mapping, discard group comparison if ambiguous |
| All activity 0 while no workload | Valid possible idle snapshot; no starvation diagnosis |
| High VRAM, low activity | Separate occupancy from activity; require workload evidence |
| Host aggregate low, one loader thread busy | Inspect per-thread and entitlement from approved prior record |
| High GPU activity but low progress | Consider inefficient kernels, synchronization, memory-bandwidth limit or incorrect work; no claim from utilization alone |
| Power field unavailable | N/A; no energy estimate |
| Host and GPU timestamps don't overlap | Report separate observations, not causal event ordering |
| Unexpected process or sensitive output | Stop, retain privately, redact or exclude before sharing |
| Driver hang or watchdog expiry | Preserve error, stop all further queries, escalate to owner; no reset or kill of workloads |
| Changed cache/window/partition | Treat phases as noncomparable unless scope equivalence is established |

## 10. Independent practice (no complete solutions supplied)

Complete on paper or in a permitted private worksheet. Do not copy the guided numbers. No live accelerator use is necessary; if you choose a fresh live replay, it needs new admission and a separate approved short trial, not extra uncontrolled samples. Do not launch workloads for any exercise.

1. An original synthetic phase has four GPU activity values 12, 84, N/A, 44, and memory activity 8, 22, 0, N/A. Used/total MiB pairs are 3072/6144 for all rows. Calculate valid counts, activity and memory means, range, occupancy and limitations. Explain why one genuine zero stays in its mean.
2. A synthetic loader delay changes from 180 to 60 ms while compute proxy stays 120 ms. Compute serial step times, rates, speedup, loader fractions and ideal overlap lower bounds. Explain why these do not prove accelerator performance.
3. A recorded export lists AMD hotspot temperature, socket power and GFX utilization but omits driver version, clock mapping and partition scope. Design a provenance rejection/quarantine decision and exact metadata request. Identify what, if anything, can be calculated before verification.
4. Construct a fresh valid five-row TSV with one missing capacity pair and one all-missing activity phase. Predict the helper output manually, run if admitted, and reconcile. Separately create duplicate ordinal, mixed provenance and used>total copies; show fail-closed status without altering original input.
5. Synthetic host record: aggregate CPU 18%, one loader thread 99%, cgroup quota 0.5 CPU equivalent, blocked tasks 3, GPU activity 12%, correct progress 4 steps/s. Determine competing hypotheses, detect the possible scope/denominator mismatch, and propose discriminating evidence without changing quota or generating load.
6. Sketch a hypothetical dual-GPU host with one GPU behind another root complex; draw CPU/RAM, PCIe, software and management layers. Explain which topology facts are unknown and why a link label cannot quantify throughput. Identify which actual inventory fields would establish compatibility for a specific runtime, without running it.
7. A simulated service has 75% GPU activity and 90% capacity occupancy, yet successful requests/s falls and errors rise. Draft a hypothesis matrix with three mechanisms, matching windows, correctness criteria, and evidence required before recommending change. Explain why GPU activity is not the success metric.
8. Independently reconstruct a sanitized evidence package from new data (or approved recorded source), including a different device alias, valid-count calculations, clock/units, temperature/power limitations, process visibility and two alternative hypotheses. Recompute with a second method and compare; state precisely which live operation remains pending.

## 11. Evidence, independent verification, stopping and cleanup

### 11.1 Required artifacts

These are learner-generated artifacts in a private workspace, not additions to the curriculum tree. Offline paper submissions may contain equivalent labeled sections. Do not manufacture `raw/` outputs to imitate live execution.

| Artifact | Contents |
|---|---|
| `admission.txt` | Route, permissions, safety limits, scope and recovery plan; B records live not admitted |
| `context.md` | Model/driver/tool versions or unknown, host/VM/partition, cadence, units, source provenance |
| `command-status.tsv`, `raw/` | Live command lines, UTC brackets, exit status and private raw results; B1 approved export metadata; B2 original fixture only |
| `samples.tsv` and `summary.tsv` | Sanitized comparable groups, explicit missing fields and calculated means |
| `mapping.md` | Per-row raw source reference, device alias, exact units/definitions, actual timestamps, temperature/power fields, missing reason and conversion |
| `topology.md` | Actual approved or hypothetical diagram with unknowns |
| `compatibility.md` | Exact release matrix comparison or unresolved status |
| `host-correlation.md` | Host intervals, progress definitions, matched/unmatched scope, competing hypotheses |
| `process-scope.md` | Authorized anonymized process snapshot or simulated/omitted reason |
| `independent.md` | Independent calculations and negative tests, limitations and reasoning |
| `cleanup.txt` | Observer completion, no changes, evidence size, retention and unresolved items |
| `manifest.sha256` | Integrity of reviewed sanitized artifacts (not proof of source authenticity) |

### 11.2 Independent verification procedure

Reconcile the chosen route before accepting: verify every row against the approved raw source or original Fixture D; record command success, source timestamp and scope, never infer successful output from status alone. Check count and ordinal order, explicit N/A reasons, unit conversion, positive total, valid capacity ratio and per-field valid counts. Independently calculate each mean and any progress rate on paper or a second method; reconcile rounding, phase selection and actual observation gaps. Compare private before/after identity for live, not just index. If sampling intervals are unequal, report sample mean only, not a time-weighted utilization rate. A time-weighted calculation would require known comparable interval coverage; arbitrary weights are not evidence. Do not combine a live host baseline with synthetic GPU rows as if one observation. State what process and compatibility fields are unverified. Document at least one disconfirming observation per hypothesis and what you would collect next, with owner approval. If any metric or source ambiguous, mark unresolved rather than silently dropping a row. Label conclusions as verified within dataset arithmetic, hypothesis, documented mechanism, or pending live work. No claim of GPU compute competency from query success.

### 11.3 Stopping, backup and cleanup

No changes to device settings or real workload data are allowed, so there is no device rollback operation. Preserve the original dataset and record a private checksum before making normalized copies; never overwrite the only copy. Stop after three observations or earlier on permission failure, unrecognized fields, timeout, thermal warning, new unexpected process, identity ambiguity, responsiveness loss, space/inode budget breach or disclosure risk. Verify each synchronous collector returned, no owned observer remains and no background job was started (check `jobs -l` in dedicated shell, record status; job table alone is not a proof against detached descendants). On timeout or suspect persistence, preserve ledger and escalate via owner/console; do not assume cleanup complete or use broad `kill`, GPU reset, power or clock commands. Any actual application remains untouched.

Inspect evidence paths individually before retaining or deleting. Do not publish UUID, PCI IDs, hostnames, PIDs, commands of other users, credentials, raw process names or sensitive workload details. Retain device model/version and pseudonym, units, UTC times and error reasons as permitted. Redaction should not change numerical values. Record substitutions and exclusions privately; don't place raw evidence in a public repository. `du -sb .` measures apparent bytes for cap checking; inspect `df` again for filesystem capacity. If allowed retain private raw originals, else delete only known named files individually after review, not recursive removal. No cleanup script targets arbitrary paths. The following optional manifest step assumes the three named sanitized files exist, are private regular files and reviewed, and no prior manifest exists. Add other reviewed file names explicitly if needed. A verified manifest checks byte consistency only.

```bash
# In admitted private workspace; inspect selected files and confirm no symlinks.
if [ "$(id -u)" -eq 0 ]; then exit 1; fi
for f in samples.tsv summary.tsv mapping.md; do
    [[ -f $f && ! -L $f ]] || exit 1
done
[[ ! -e manifest.sha256 && ! -L manifest.sha256 ]] || exit 1
sha256sum samples.tsv summary.tsv mapping.md > manifest.sha256 || exit 1
sha256sum -c manifest.sha256 || exit 1
```

Do not delete evidence needed for review. If removing a test copy, inspect exact name and ownership first, use an individually named deletion, and `rmdir` only verified empty owned directory if desired. End with recorded before/after observations, no workload modifications, and actual or pending cleanup status. For offline paper route, report no live resources created. For an offline worksheet, record any local artifacts separately. No remote costs, installations or settings changes to roll back.

## 12. Acceptance criteria and mastery verification

### 12.1 Required acceptance gates

| Gate | Pass evidence |
|---|---|
| Safety (mandatory) | Explicit admission or offline selection; no root, no unapproved process queries, no workload or device changes; bounded scope |
| Provenance (mandatory) | Each row traceable to genuine source; original fixture labeled SIMULATED; actual recording not called live |
| Inventory | Vendor, device scope, driver/tool/runtime fields or explicit unknown; correct command selection |
| Sampling | Live: three or fewer on interruption, exact status and brackets, one selected device; offline: documented source selection; irregularity explained |
| Metrics | Distinguish activity, memory activity, capacity ratio, temperature, power and progress; N/A separate from zero |
| Calculations | Independent occupancy and valid-count means, units and rounding; no made-up missing values |
| Topology/compatibility | Scoped sketch, release-specific verification or unresolved with reason; no compute claim |
| Correlation | Host and workload scope/time aligned or explicitly unavailable; at least two competing hypotheses and discriminating evidence |
| Independent exercises | Fresh calculations and reasoning, validator negative tests or manual equivalents |
| Evidence integrity | Original preserved, sanitized report and independent verification, private retention |
| Recovery | Owned observation returned or escalation recorded; no unauthorized actions, actual/pending cleanup |

Every mandatory safety/provenance gate must pass. Incomplete or failed observation is not an operational pass. Analytical completion can be accepted when offline worksheet, calculations, independent reasoning and evidence integrity pass, even if actual GPU operation is pending. Practical GPU-monitoring completion requires live admission, successful actual scoped queries, identity and field verification, host observations, and independently verified termination/cleanup. Process/topology queries can remain separately unsupported or not authorized; annotate rather than fake. Record actual demonstrated and pending competencies independently. A live idle observation does not demonstrate diagnosis of actual training slowdown; real compute, driver installation, profiling, multi-GPU optimization and performance tuning are outside this lab.

### 12.2 Technical reasoning checks (answer independently)

- Why is 100% reported NVIDIA GPU activity not proof of peak throughput? What extra progress data would be needed?
- Why may an allocator retain VRAM after a computation finishes? How would you distinguish stable allocation from a leak without generating resource exhaustion?
- How do poll cadence, internal measurement window and collection brackets differ? Why can one-second polling miss a burst?
- How should a valid zero and an N/A be treated in a mean? When is a capacity ratio invalid?
- Why may AMD and NVIDIA show equal percentages but describe different activity? What would make capacity comparison defensible?
- Why does a management query not establish runtime compatibility? What evidence would establish a supported combination?
- When can host and GPU data be correlated, and when is the causal claim unsupported?
- What should happen if a driver call does not terminate after a timeout? Why is resetting the device not a cleanup procedure in this lab?

Use the following final result form: `Analytical competency: pass / incomplete (evidence references)`; `Live NVIDIA/AMD monitoring: demonstrated / pending / blocked (reason)`; `Process/topology observation: demonstrated / unsupported / pending`; `Real GPU compute: not assessed`; `Safety and cleanup: verified / pending`; `Outstanding compatibility and scope uncertainties: ...`. Do not claim mastery until the learner has submitted independent evidence. The next lab concerns failed services and port conflicts; do not proceed until these acceptance results are recorded.
