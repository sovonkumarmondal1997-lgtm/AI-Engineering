# 15 — iostat: Device Latency, Utilization and Throughput

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `05-Linux-Performance-Monitoring-and-Troubleshooting/`  
**Subcategory:** `SC04-Storage-IO-Open-Files-and-File-Descriptors/`  
**Study sequence:** Lesson 15 of 46; scheduled file 15 of 66.  
**Level:** Beginner to advanced within foundational Linux performance engineering.  
**Version:** Reviewed candidate; unconditional freeze pending separate review.

## 1. Purpose, prerequisites and learning outcomes

A training job processes fewer records per second. CPU usage drops, but the system is not out of memory. Is the dataset reader waiting for storage? Is a checkpoint competing with reads? Is the disk actually slow, or is a serial decoder limiting progress? `iostat` supplies device-level evidence for investigating these questions; it does not identify an application's root cause by itself.

Reuse [01 — resource model](../SC01-Performance-Fundamentals-and-System-Baselines/01-resource-model-cpu-memory-storage-network-and-accelerators.md), [02 — sampling and units](../SC01-Performance-Fundamentals-and-System-Baselines/02-measurement-baselines-units-sampling-and-observer-overhead.md), [03 — load and pressure](../SC01-Performance-Fundamentals-and-System-Baselines/03-uptime-w-load-average-and-linux-pressure.md), [09 — procfs](../SC03-CPU-Memory-and-System-Activity-Monitoring/09-proc-cpuinfo-meminfo-and-process-status.md), [10 — cache and swap](../SC03-CPU-Memory-and-System-Activity-Monitoring/10-free-available-memory-page-cache-and-swap.md), [11 — vmstat](../SC03-CPU-Memory-and-System-Activity-Monitoring/11-vmstat-memory-paging-run-queue-and-io-wait.md), [12 — pidstat](../SC03-CPU-Memory-and-System-Activity-Monitoring/12-pidstat-per-process-cpu-memory-and-io.md) and [14 — sar](../SC03-CPU-Memory-and-System-Activity-Monitoring/14-sar-system-activity-and-historical-metrics.md). Reuse Stage 0 storage architecture, and Module 02's filesystem, mount and block-inventory knowledge. Module 03 owns general record parsing. Before live work explain a counter versus gauge, a sector versus a filesystem block, a mount versus a device, and the difference between CPU wait and wall-clock response time. Revise upstream topics if necessary; no mastery is presumed.

After this lesson, independently:

- Describe the application-to-device path and why each layer may have different request counts and byte totals.
- Read basic and extended `iostat` reports with correct time windows, operation classes and units.
- Compute IOPS, throughput, average request size, completion latency, mean outstanding requests and accounted busy fraction from two snapshots.
- Map an authorized workspace to a visible block device, or explicitly report why this mapping is unavailable.
- Interpret `%util`, `await`, `aqu-sz` and CPU `%iowait` without treating any as a universal threshold.
- Use a bounded collector or the authorized fallback; reconcile against workload progress and competing CPU/memory hypotheses.
- Separate verified observations, synthetic inputs, calculated results, hypotheses and pending live competencies.

Scope: observational block-device diagnosis, not destructive testing, hardware tuning, capacity provisioning or production remediation. Per-process I/O attribution is Lesson 16; storage health and errors are Lessons 26 and 28; advanced benchmarking belongs to Lesson 44. No raw-device reads/writes, deliberate load, cache dropping, mounting, service changes or privileged access are required.

## 2. Storage I/O fundamentals and accounting boundaries

I/O means transferring data or issuing storage-related requests. A read retrieves data; a write changes data; a flush requests persistence at an applicable layer; discard communicates that ranges are no longer needed. The application may measure a file operation, while the kernel measures a block request. They are not interchangeable.

```text
ILLUSTRATIVE — possible buffered local-file path

Application: read / write / fsync / data-loader progress
                         |
                   VFS + filesystem
                         |
              page cache / dirty pages
               |                 |
          cache hit        miss or writeback
               |                 v
         return data       logical block requests
                                 |
                 partition / device mapper / RAID
                                 |
                 block queues and virtual controller
                                 |
                     local or remote backing media

Observation points: task counters, filesystem counters,
                     each block-device layer, provider telemetry.
```

A cached read can complete without a new block request. Buffered writes may return before background writeback takes place. Requests can merge or split; metadata, journals, readahead and swap can add traffic. RAID mirroring may write more bytes at member devices than at the array. Compression or thin provisioning can change backing traffic. Network filesystems, object storage and remote volumes introduce additional queues or may bypass the visible local block-device path entirely. A successful write syscall does not establish durable persistence; that is a separate application/filesystem contract.

| Concept | Meaning | Unit or example |
|---|---|---|
| Operation count | Completed requests at the chosen device layer | 1,000 reads |
| IOPS | Completed operations divided by elapsed seconds | requests/s |
| Throughput | Data amount transferred per unit time | B/s, KiB/s, MiB/s |
| Request size | Data amount divided by matching completed operations | KiB/request |
| Response latency | Time spent by a request in the measured layer | ms/request |
| Queue occupancy | Number of outstanding requests, including service when counted by that interface | requests |
| Busy-time fraction | Accounted device-active time divided by elapsed wall time | % |
| Capacity | Storage space, or separately, performance envelope under a specified workload | bytes, or IOPS/throughput at a latency target |

Do not confuse disk space (`df`) with performance capacity. A disk can have ample free space while requests wait, and a nearly full filesystem can have little current I/O. Later lessons cover capacity and inode incidents.

### 2.1 Latency, throughput and concurrency

For a single request, elapsed response time at a device layer includes time before completion, not just media access. A queue can form when incoming work exceeds service capability, or when a controller delays operations. Multiple requests can overlap. Adding request residence times is therefore different from elapsed wall time. Four requests each taking 5 ms concurrently occupy 20 request-ms across only 5 ms of wall time in an idealized example. A device that remains active throughout this window has 100% busy time even though it may support more concurrency.

A large sequential transfer and a stream of small random accesses can produce the same byte rate with very different request rates and latency. The engineering objective is not maximizing one statistic; it is delivering correct workload results at acceptable latency, throughput, cost and reliability.

## 3. How iostat works internally

`iostat` is distributed with sysstat. Reuse Lesson 14's distinction between live reporters and historical collectors: invoking `iostat` does not require enabling periodic history collection. It queries kernel counters, takes samples and derives reports. Depending on version/options it reads procfs and sysfs; its CPU summary uses system CPU accounting. It does not measure individual application syscalls or directly interrogate all physical backing media.

```text
Kernel cumulative counters + elapsed observation time
             |                 |
             A (start)         B (end)
             |_________________|
                       |
             validate device and counter continuity
                       |
             differences / matching denominator
                       |
             CPU summary and block-device reports
```

The first ordinary report is a boot-history average for applicable metrics (device counters may have started later or reset). Subsequent reports measure the interval between samples. Do not interpret the first as the last second of activity. With `-y` the initial report is omitted in supported interval mode; check the actual number and timestamps of displayed reports. `-z` suppresses inactive device rows; a missing row is not independently verified zero and is not proof a device is absent. Read headers on every run. Layout, names, available columns and rounding differ by version; the first display may be split across sections in recent releases.

## 4. Command syntax and safe selection

Syntax pattern (DOCUMENTED, not a command to paste with literal brackets): `iostat [options] [device ...] [interval [count]]`.

| Option | Purpose | Interpretation or caution |
|---|---|---|
| `-V` | Print version | Capture for reproducibility |
| `-c` | CPU report | System scope, not per-device CPU |
| `-d` | Device report | Avoid unrelated CPU output when not needed |
| `-x` | Extended device metrics | Read actual headers; versions differ |
| `-z` | Hide devices with no sampled activity | Omitted rows require explicit status |
| `-y` | Skip boot-history report with interval | Verify row/window count on installed build |
| `-k`, `-m` | Select KiB or MiB based transfer display | Header may spell kB or MB; check manual |
| `-t` | Show report timestamp | Record timezone separately |
| `-p DEVICE` | Include named device and partitions | Never sum parent and partition as independent traffic |
| `-N` | Device-mapper registered names | Identity may differ from kernel name; keep mapping |
| `-o JSON` | Structured output on supported versions | Parse by key, not field position; check availability |

Roadmap command `iostat -xz 1 3` means extended reports, inactive rows omitted, one-second requested interval, three reports (ordinary first since boot; typically two current windows). This all-device view is only appropriate when the entire lab inventory is authorized. If `-y` is supported, `iostat -xyz 1 3` requests current intervals; verify actual displayed reports instead of hardcoding parser assumptions. The practical script below deliberately uses `-d -x -k -t DEVICE 1 4` without `-z` to keep the selected quiet device visible, and discards report 1. Without a count the collector can run indefinitely: always supply a bound. Do not invoke interactive/stress tooling as a substitute for monitoring.

### 4.1 Units and environment

A byte is 8 bits; 1 KiB = 1,024 B, 1 MiB = 1,048,576 B. Kernel block-stat sector counts use 512-byte accounting sectors regardless of the device's logical/physical sector size. They are not filesystem blocks. Sysstat commonly prints `kB/s` for KiB/s and `MB/s` for MiB/s. Default basic transfer display can change to 512-byte blocks when `POSIXLY_CORRECT` is set. Choose explicit `-k` and unset that variable only in the collector's child environment; verify headers/local manual. A raw sector delta of 8,192 is 4,194,304 B = 4 MiB, not 8,192 filesystem blocks. Over two seconds this is 2 MiB/s. Never report MB/s and MiB/s interchangeably.

## 5. Reading the basic and extended device reports

### 5.1 Basic report

| Field (version dependent) | Interpretation |
|---|---|
| `Device` | Kernel or presented identifier for the reporting layer |
| `tps` | Transfers per second; request count at this layer, not file operations or bytes |
| `kB_read/s`, `kB_wrtn/s` | Read/write throughput in displayed units per second |
| `kB_read`, `kB_wrtn` | Data totals for the relevant reporting window, not device capacity |
| `kB_dscd/s`, `kB_dscd` | Discard extent accounting when present; not payload written to media |

### 5.2 Extended report

| Field | Meaning and unit | Interpretation constraint |
|---|---|---|
| `r/s`, `w/s` | Completed read/write requests/s | Same-layer requests only |
| `d/s`, `f/s` | Discard/flush requests/s when supported | Keep operation classes separate; flush data size not implied |
| `rkB/s`, `wkB/s` | Read/write throughput in KiB/s in common `-k` display | Not necessarily physical media traffic |
| `dkB/s` | Discard range KiB/s | Do not add to read/write payload throughput |
| `rrqm/s`, `wrqm/s`, `drqm/s` | Merged requests/s by class | Merges change count, not simply failed operations |
| `%rrqm`, `%wrqm`, `%drqm` | Merge share for the class | Check tool definition; not device busy percentage |
| `rareq-sz`, `wareq-sz`, `dareq-sz` | Mean request size by class, commonly KiB | Zero displayed for no completions is not a measured request size |
| `areq-sz` | Combined average request size on versions exposing it | Verify included operation classes; older `avgrq-sz` used sectors |
| `r_await`, `w_await`, `d_await`, `f_await` | Mean request response in ms by class | Queue and service combined; no latency distribution |
| `await` | Combined average where available | Weight by matching completed requests, not arithmetic mean of class averages |
| `aqu-sz` | Mean outstanding request count over interval | Older label `avgqu-sz`; not solely waiting-before-service |
| `%util` | Approximate accounted busy-time percentage | Not bandwidth as a fraction of rated maximum, nor universally saturation |

Older `svctm` columns should not be treated as reliable independent media service time in concurrent workloads; do not calculate queue delay by subtracting it from `await`. Flush accounting may be absent for partitions. Unsupported metrics remain PENDING / BLOCKED, not fabricated zero. An actual zero IOPS with positive outstanding count may indicate requests are still in flight. Use longer observation or additional evidence when no completions occur; do not assert zero latency.

### 5.3 CPU summary is not device latency

The CPU report typically contains `%user`, `%nice`, `%system`, `%iowait`, `%steal`, `%idle`. Reuse Lessons 11 and 13: these are aggregate CPU-time categories. `%iowait` is an imperfect accounting of idle CPU time associated with outstanding I/O; it is not a request's response time or a fraction of disk capacity. `await` is milliseconds per completed request at a device layer. High `await` with low CPU iowait is possible when other tasks remain runnable; high iowait alone cannot identify a device, a slow medium or an application bottleneck.

## 6. Reconstructing metrics from kernel disk counters

The first three `/proc/diskstats` tokens are major number, minor number and device name. The following fields correspond to the selected device's sysfs block statistics. Count positions from the first statistic, not the start of the line.

| Statistic position | Field | Kind |
|---:|---|---|
| 1 | Read completions | cumulative count |
| 2 | Read merges | cumulative count |
| 3 | Sectors read | cumulative 512 B units |
| 4 | Read request residence time | cumulative ms |
| 5 | Write completions | cumulative count |
| 6 | Write merges | cumulative count |
| 7 | Sectors written | cumulative 512 B units |
| 8 | Write request residence time | cumulative ms |
| 9 | I/Os in progress at observation | gauge, not a cumulative count |
| 10 | Accounted I/O-active time | cumulative ms |
| 11 | Weighted I/O time | cumulative request-ms |
| 12–15 | Discard completions, merges, sectors, residence time | optional cumulative fields |
| 16–17 | Flush completions and residence time | optional cumulative fields |

Kernel versions and device types vary. Some legacy formats differ. Reject ambiguous layouts instead of assuming field positions. The fallback accepts the usual 11, 15 and 17 statistic formats and reports read/write metrics only plus overall queue and busy time. No comparison across device replacement, reboot, reset, counter wrap or an unrecognized field layout. A decrease in field 9 is normal; a decrease in a cumulative field invalidates this simple delta method. A reset may occur without a visible decrease; stable identity and admission still matter. Reads of counters are not a transactional snapshot of the entire I/O stack. Kernel busy accounting is approximate, and since Linux 5.0 documented event-based accounting can miss some active time during concurrent requests. Do not silently clamp surprising percentages.

Let `T` be observed seconds and `Δ` denote B minus A for the same stable device. Request times below are in ms. Define `R = Δread_completions`, `W = Δwrite_completions`, `Sr = Δsectors_read`, `Sw = Δsectors_written`, `Tr = Δread_ms`, `Tw = Δwrite_ms`, `B = Δbusy_ms`, `Q = Δweighted_ms`.

| Calculated metric | Formula |
|---|---|
| Read IOPS | R / T |
| Write IOPS | W / T |
| Read/write IOPS only | (R + W) / T |
| Read bytes/s | 512 × Sr / T |
| Write bytes/s | 512 × Sw / T |
| Read mean size KiB | Sr × 512 / (1024 × R), if R > 0 |
| Write mean size KiB | Sw × 512 / (1024 × W), if W > 0 |
| Read await ms | Tr / R, if R > 0 |
| Write await ms | Tw / W, if W > 0 |
| Combined read/write await ms | (Tr + Tw) / (R + W), if R + W > 0 |
| Mean outstanding requests | Q / (1000 × T) |
| Accounted busy % | 100 × B / (1000 × T) |

Read/write rates are separate from discard and flush counts. Queue and busy counters cover the device's broader activity, so do not reconcile them solely with read/write counts if other classes are active. `await` is based on completion-associated time accounting; requests may span boundaries. A mean over no completions is undefined, not zero. Rates can be measured zero for the selected window without proving future inactivity.

### 6.1 Worked example A — the roadmap's 4 KiB requests

ILLUSTRATIVE: 1,000 completed 4 KiB operations over 2 s, mean response time 4 ms. Assume one observed layer, all requests are reads, all complete in the window for simplicity.

1. IOPS = 1,000 / 2 = 500 requests/s.
2. Total bytes = 1,000 × 4 × 1,024 = 4,096,000 B.
3. Throughput = 4,096,000 / 2 = 2,048,000 B/s = 2,000 KiB/s = 1.953125 MiB/s (decimal 2.048 MB/s).
4. Mean size = 2,000 KiB/s / 500 requests/s = 4 KiB/request.
5. Mean outstanding count under stable, matched boundaries ≈ 500 × (4 / 1,000) = 2 requests.

The last step uses the queueing relationship L = λW (Little's law): mean population equals throughput times mean residence duration for a stable flow observed with compatible boundaries. A short nonstationary sample can violate the approximation; `aqu-sz` is derived from weighted time, not always equal to `IOPS × await`. In-flight requests crossing interval boundaries, other operation classes and kernel accounting approximations cause differences. The example does not establish a physical queue depth limit.

### 6.2 Worked example B — mixed reads and writes

SIMULATED raw counters, same device at times A and B exactly two seconds apart:

| Field | A | B | Delta |
|---|---:|---:|---:|
| Read completions | 1,000 | 1,600 | 600 |
| Sectors read | 8,000 | 12,800 | 4,800 |
| Read ms | 4,000 | 5,800 | 1,800 |
| Write completions | 500 | 900 | 400 |
| Sectors written | 16,000 | 28,800 | 12,800 |
| Write ms | 5,000 | 9,000 | 4,000 |
| In progress | 3 | 1 | not a rate |
| Busy ms | 3,000 | 4,600 | 1,600 |
| Weighted ms | 9,000 | 14,800 | 5,800 |

- Read IOPS = 600 / 2 = 300; write IOPS = 400 / 2 = 200; total read/write IOPS = 500.
- Read data = 4,800 × 512 = 2,457,600 B; rate = 1,228,800 B/s = 1,200 KiB/s. Write data = 12,800 × 512 = 6,553,600 B; rate = 3,276,800 B/s = 3,200 KiB/s.
- Combined data rate = 4,400 KiB/s = 4.296875 MiB/s. Read size = 1,200 / 300 = 4 KiB; write size = 3,200 / 200 = 16 KiB. Combined read/write size = 4,400 / 500 = 8.8 KiB.
- Read await = 1,800 / 600 = 3 ms; write await = 4,000 / 400 = 10 ms. Combined await = 5,800 / 1,000 = 5.8 ms, not (3 + 10)/2 = 6.5 ms.
- Weighted queue estimate = 5,800 / 2,000 = 2.9 requests; Little's-law cross-check 500 × 0.0058 = 2.9 under the invented stable conditions.
- Busy time = 1,600 / 2,000 × 100 = 80%. This does not tell us whether another request can be accepted or how much spare throughput exists. The in-progress gauge fell from 3 to 1; subtracting it and dividing by seconds does not yield an IOPS measure.

### 6.3 Same throughput, different IOPS; same mean, different tails

ILLUSTRATIVE: 256 KiB/s can be delivered by 64 × 4 KiB requests/s or 4 × 64 KiB requests/s. Neither request rate alone establishes superior performance. Likewise, ten completions of 5 ms each have mean 5 ms; nine at 1 ms and one at 41 ms also average 5 ms. An application's worst-case or p99 latency cannot be derived from that mean. Use application latency distributions or approved tracing later; do not invent percentiles.

## 7. Interpreting utilization, queueing and storage technologies

| Presented technology | Typical considerations | Interpretation of high busy time |
|---|---|---|
| HDD | Mechanical seeks/rotation, sequential versus random pattern | More indicative of occupied service time for serial access, still correlate queue, latency and work |
| SATA SSD | Flash parallelism, controller queues, garbage collection, write amplification | May remain active while accepting more requests |
| NVMe SSD | Multiple submission/completion queues and high concurrency | 100% busy time does not mean maximum IOPS or throughput |
| RAID / device mapper | Stripe/mirror/parity transformations, layered devices | One logical operation may fan out; avoid double counting layers |
| Virtual disk / cloud volume | Guest-visible counters, host scheduling, caching, provider IOPS or throughput limits | Busy time is guest-layer evidence; backing capacity or noisy neighbors may be hidden |
| Network filesystem / object store | Network/server/cache/remote service latency | Local block metrics may not represent the data path at all |

These are architecture tendencies, not device-specific benchmark claims. A device's reported rotational flag is not proof of physical media in a VM. Actual hardware and provisioned performance require authorized inventory/provider evidence. No universal latency threshold applies across storage classes, request sizes, queue depths, workload SLAs and cache behavior.

The utilization/saturation/errors approach asks three separate questions: how occupied was the resource, is excess work waiting, and are errors occurring? A rising queue plus worsening latency plus falling fixed-work progress is stronger evidence than busy time alone. Even that is a hypothesis until the affected workload, device and alternative causes are verified. Device error logs and health information are not provided completely by `iostat`; defer controlled checks to later lessons.

## 8. Device mapping and scope reconciliation

For the authorized workspace, first identify the mount and its device number, not an arbitrary disk name. In a private admitted VM the documented commands are `findmnt -T .` and `lsblk`. Prefer restricted output to avoid disclosing paths, mount options, identifiers and unrelated storage. Read only; never mount, open the raw device or change permissions.

```text
ILLUSTRATIVE mapping
workspace -> ext4 mount (major:minor 8:1)
          -> sda1 (partition 8:1)
          -> sda (parent 8:0)
          -> backing medium (possibly virtual/remote)
```

`findmnt -n -T . -o FSTYPE,MAJ:MIN` returns the visible filesystem type and device-number mapping. `lsblk -o NAME,MAJ:MIN,TYPE,ROTA` shows relationships on an authorized inventory; `lsblk` is not itself an I/O rate monitor. Match the major:minor and confirm dependency direction. If known device node exists, restrict `lsblk` to that approved node; do not create nodes to make this work. Inspect only authorized inventory, and do not export serials or sensitive mount paths. `findmnt` may expose overlay, tmpfs, NFS, device mapper, bind mounts or multi-device filesystem ambiguity; the visible mount number may not match a block row. If there is no demonstrated mapping, record WORKSPACE_MAPPING=UNKNOWN, and do not select a random disk and call it the workspace disk. An independently approved visible lab device can be observed separately for accounting practice, with that scope explicit. Device names and major/minor can be reused after detach/attach; recheck identity and any available persistent mapping privately. Do not join parent and child counters as if independent.

## 9. Laboratory admission and safety requirements

Before executing any code, confirm the module's admission checklist: authorized disposable/private Linux VM or equivalent isolated environment, ordinary non-root user, own workspace, no sensitive workloads, approved selected device metadata, and expected bounded runtime. If the environment is shared/production, device identity is unknown, access is denied, a required tool is absent or the system is already distressed, use the simulated path. A container may show shared host device counters even when the workload is isolated; approval is needed for the metric scope too. The admission phrase is a deliberate confirmation, not a security boundary. Use locally trusted executables and run scripts from a private directory. Never use sudo to overcome a failed prerequisite, install a package on a restricted host, run `fio`, `dd` against a raw device, force flush/sync, drop cache, change queues, or intentionally cause saturation. No device data is read or written by these scripts; only metadata and counters are read. Normal script/interpreter execution itself may incur I/O. All output remains private until sanitized.

## 10. Guided practical — bounded live iostat observation

**PENDING where sysstat is unavailable.** Objective: observe one independently authorized device without creating traffic. Create a private ordinary script `observe-iostat.sh` containing the following. Confirm the exact device through §8, or a separately authorized lab inventory; use its simple kernel name (not a path or alias). The script shows the workspace filesystem number separately, not a claim of full mapping. `READ_ONLY_LAB` confirms the admission policy. Use a fresh shell, do not source the script. Invoke `bash observe-iostat.sh READ_ONLY_LAB sda` only if `sda` is actually the approved name; substitute your verified name. The command is read-only but does not itself enforce ownership of device traffic.

```bash
#!/usr/bin/env bash
set -u
if [[ ${1-} != READ_ONLY_LAB || $# -ne 2 || $EUID -eq 0 ]]; then
    printf 'BLOCKED: admission or non-root requirement\n' >&2
    exit 2
fi
device=$2
if [[ ! $device =~ ^[[:alnum:]_][[:alnum:]_.-]*$ || ! -r /sys/class/block/$device/dev ]]; then
    printf 'BLOCKED: expected approved kernel block name\n' >&2
    exit 2
fi
for tool in iostat findmnt lsblk timeout date env; do
    command -v "$tool" >/dev/null 2>&1 || {
        printf 'BLOCKED: missing %s\n' "$tool" >&2; exit 3;
    }
done
read -r number < "/sys/class/block/$device/dev" || exit 3
printf 'SELECTED_DEVICE=%s MAJ_MIN=%s\n' "$device" "$number"
findmnt -n -T . -o FSTYPE,MAJ:MIN || exit 3
# Inventory was confirmed separately; this does not assume the mount matches.
iostat -V || exit 3
printf 'START_UTC='; date -u +%FT%TZ || exit 3
# Set locale and unit-affecting environment only for this child.
timeout 12s env -u POSIXLY_CORRECT LC_ALL=C TZ=UTC S_COLORS=never \
    iostat -d -x -k -t "$device" 1 4
status=$?
printf 'END_UTC='; date -u +%FT%TZ || exit 3
printf 'COLLECTOR_STATUS=%s\n' "$status"
exit "$status"
```

Expect a version line and device header, then four reports on usual supported builds. Exclude the first boot-history report; label the later three by timestamp and requested cadence. If the device is missing, the report count differs or headers are incompatible, mark the intended experiment incomplete. If tool exits nonzero, record it; do not increase privileges. A timeout status means the collector did not finish normally. No background processes or additional workloads are started; the foreground collector exits. Note the shell's timezone for other evidence and the displayed timestamps (UTC requested in the collector). Read `r/s`, `w/s`, throughput, class await, queue and busy time for each of the later reports, with units. Compare across windows. If quiet, report quiet observations instead of generating load. `-z` can be explored only within the same admitted policy; it may hide the selected inactive device. Do not change scheduler settings based on this sample.

## 11. Guided practical — two-snapshot diskstats fallback

This exercise implements transparent delta calculations without sysstat. Python 3 is an optional already-installed interpreter; this is a guided use of a small standard-library script, not a prerequisite in Python programming. If Python is absent, perform §12 with pencil/calculator. It only scans `/proc/diskstats` to select the exact authorized name and reads that device's metadata; unrelated rows are not printed. It does not claim full `iostat` equivalence. Save as `diskstats-observe.py` in the private directory. Call `python3 diskstats-observe.py READ_ONLY_LAB sda` with the verified approved name. The example uses a single approximately one-second window, records measured monotonic elapsed seconds using midpoints of the two reads, and outputs UTC timestamp anchors. Do not assume that the measurement is exact to the printed precision. Confirm environment remains stable throughout.

```python
import os
import re
import sys
import time
from datetime import datetime, timezone
from pathlib import Path


def parse_row(text, device):
    rows = [line.split() for line in text.splitlines()]
    matches = [row for row in rows if len(row) >= 3 and row[2] == device]
    if len(matches) != 1:
        raise ValueError("selected device missing or duplicated")
    row = matches[0]
    if len(row[3:]) not in (11, 15, 17):
        raise ValueError("unsupported statistics layout")
    if any(not re.fullmatch(r"[0-9]+", field) for field in row[:2] + row[3:]):
        raise ValueError("invalid numeric field")
    return (int(row[0]), int(row[1]), row[2]), tuple(map(int, row[3:]))


def calculate(a, b, seconds):
    identity_a, x = a
    identity_b, y = b
    if identity_a != identity_b or len(x) != len(y) or not 0 < seconds <= 5:
        raise ValueError("incompatible identity, layout or elapsed window")
    d = [end - start for start, end in zip(x, y)]
    if any(delta < 0 for i, delta in enumerate(d) if i != 8):
        raise ValueError("counter decrease: possible reset or wrap")
    r, w = d[0], d[4]
    read_bytes, write_bytes = 512 * d[2], 512 * d[6]
    return {
        "read_completions": r, "write_completions": w,
        "read_sectors": d[2], "write_sectors": d[6],
        "read_ms": d[3], "write_ms": d[7],
        "busy_ms": d[9], "weighted_ms": d[10],
        "read_iops": r / seconds, "write_iops": w / seconds,
        "read_KiB_s": read_bytes / 1024 / seconds,
        "write_KiB_s": write_bytes / 1024 / seconds,
        "read_size_KiB": read_bytes / 1024 / r if r else None,
        "write_size_KiB": write_bytes / 1024 / w if w else None,
        "read_await_ms": d[3] / r if r else None,
        "write_await_ms": d[7] / w if w else None,
        "rw_await_ms": (d[3] + d[7]) / (r + w) if r + w else None,
        "mean_outstanding": d[10] / (1000 * seconds),
        "accounted_busy_pct": 100 * d[9] / (1000 * seconds),
        "inflight_A": x[8], "inflight_B": y[8],
        "discard_completions": d[11] if len(d) >= 15 else None,
        "flush_completions": d[15] if len(d) == 17 else None,
    }


def snapshot(device):
    base = Path("/sys/class/block") / device
    number = (base / "dev").read_text().strip()
    seq = base / "diskseq"
    # diskseq is an extra identity check when exposed, not universal.
    generation = seq.read_text().strip() if seq.exists() else None
    boot = Path("/proc/sys/kernel/random/boot_id").read_text().strip()
    before = time.monotonic_ns()
    utc = datetime.now(timezone.utc).isoformat(timespec="milliseconds")
    row = parse_row(Path("/proc/diskstats").read_text(), device)
    after = time.monotonic_ns()
    if number != f"{row[0][0]}:{row[0][1]}":
        raise ValueError("sysfs and procfs device mismatch")
    if after - before > 250_000_000:
        raise ValueError("counter read took too long for this exercise")
    return row, (before + after) / 2, utc, (number, generation, boot)


def main():
    if len(sys.argv) != 3 or sys.argv[1] != "READ_ONLY_LAB" or os.geteuid() == 0:
        print("BLOCKED: admission or non-root requirement", file=sys.stderr)
        return 2
    device = sys.argv[2]
    if not re.fullmatch(r"[A-Za-z0-9_][A-Za-z0-9_.-]*", device):
        print("BLOCKED: invalid device name", file=sys.stderr)
        return 2
    try:
        a, ta, ua, ia = snapshot(device)
        time.sleep(1)
        b, tb, ub, ib = snapshot(device)
        if ia != ib:
            raise ValueError("device generation or boot changed")
        seconds = (tb - ta) / 1e9
        result = calculate(a, b, seconds)
    except (OSError, ValueError) as exc:
        print(f"BLOCKED: {type(exc).__name__}: collection or validation failed", file=sys.stderr)
        return 3
    print(f"DEVICE={device} MAJ_MIN={ia[0]} DISKSEQ_EXPOSED={ia[1] is not None}")
    print(f"UTC_A={ua} UTC_B={ub} ELAPSED_S={seconds:.6f}")
    print("RAW_A=" + " ".join(map(str, a[1])))
    print("RAW_B=" + " ".join(map(str, b[1])))
    for key, value in result.items():
        if value is None:
            rendered = "NA"
        elif isinstance(value, int):
            rendered = str(value)
        else:
            rendered = f"{value:.6f}"
        print(f"{key}={rendered}")
    if result["accounted_busy_pct"] > 100:
        print("WARNING: busy-time result outside nominal range; investigate accounting")
    print("STATUS=OBSERVED_COUNTERS_CALCULATED_METRICS")
    return 0


if __name__ == "__main__":
    sys.exit(main())
```

**Understand the script:** `parse_row` selects the exact name, validates one row and converts counters into integers; `calculate` rejects invalid intervals, changed layouts and cumulative decreases but allows the in-flight gauge to decrease. `snapshot` checks the selected sysfs number against procfs, records boot identity and optionally device generation, and bounds excessive read overhead. The generation/boot identifiers stay internal. It cannot guarantee identity across every possible reattachment or undetected reset; reject known changes and review scope. `main` checks admission, samples twice, calculates and prints only selected metadata and metrics. The 250 ms read cap and five-second interval cap are conservative exercise policies, not Linux performance thresholds. A blocked filesystem read could exceed them before returning; the intended environment must be responsive. For a shell-enforced duration bound run `timeout 10s python3 diskstats-observe.py READ_ONLY_LAB sda` if installed, substituting the approved name. No signals to workloads or device changes are involved.

**Independent verification:** Copy the raw A/B values privately. Compute one operation rate, one byte rate and busy fraction using §6 and the printed elapsed time; compare rounding tolerance. If no read or write completions, report the corresponding await/size as NA. Optional discard and flush fields may show zero or NA; do not mistake either for read/write payload. If mapping is unavailable, explicitly state the selected device is only an independently approved observation target, not the workspace. Check exit status; the script creates no persistent collector or output files other than your saved script. Retain/remove that file only according to your own workspace policy. Do not claim `iostat` live mastery from this fallback. For an actual same-window tool comparison, run only in an admitted sysstat-equipped lab with matching identity, operation classes, elapsed window and units; tolerances must reflect different sample boundaries and rounding.

## 12. Guided analytical fallback — exact roadmap Fixture A

SIMULATED — four independent one-second scenarios for a fictional VM with four entitled logical CPUs, 8 GiB RAM and one approved disk. CPU busy excludes idle and iowait, normalized to four CPUs. Queue and await values are invented averages, not sequential measurements or actual benchmark results. Preserve these original values rather than inventing missing `%util`, throughput or operation sizes.

| scenario | CPU busy % | max single-core busy % | run queue r | blocked b | avail MiB | swap in/out KiB/s | disk IOPS | await ms | disk queue | progress records/s |
|---|---:|---:|---:|---:|---:|---|---:|---:|---:|---:|
| A-baseline | 25 | 40 | 1 | 0 | 5000 | 0/0 | 100 | 2 | 0.2 | 100 |
| A-serial | 26 | 100 | 1 | 0 | 4980 | 0/0 | 100 | 2 | 0.2 | 45 |
| A-io | 12 | 25 | 1 | 5 | 4980 | 0/0 | 200 | 25 | 5.0 | 30 |
| A-memory | 55 | 80 | 3 | 2 | 150 | 4096/2048 | 400 | 8 | 3.2 | 20 |

1. Baseline queue estimate = 100 × 0.002 = 0.2; A-serial has the same device metrics but a fully occupied logical CPU and lower progress. Investigate serial processing and affinity before storage.
2. A-io queue estimate = 200 × 0.025 = 5.0. IOPS doubled, mean await is 12.5 times baseline and mean queue is 25 times baseline. Progress dropped from 100 to 30 records/s, a 70% reduction. This supports an I/O-wait hypothesis, not confirmed disk failure. Check device mapping, task I/O and aligned application progress.
3. A-memory queue estimate = 400 × 0.008 = 3.2. Low available memory and nonzero swapping suggest investigating pressure. The increased storage activity might be an effect of memory pressure, not the original cause.
4. Throughput, individual read/write mix, `%util`, tail latency, device errors and real capacity are missing. Mark them UNKNOWN. Do not infer them from IOPS or fill with zero. These four rows are not a history; no trend across time is claimed.

Deliver a table of calculated queue estimates and at least two alternative hypotheses for A-io. Explain what evidence would distinguish an overloaded storage service from a blocked filesystem or remote dependency. If live monitoring is unavailable, retain this exercise as analytical evidence only.

## 13. Diagnostic workflow and six engineering case studies

Use the same sequence for each investigation: define affected workload and fixed progress metric; confirm scope and time; collect matched baseline and bounded interval evidence; distinguish utilization, saturation and errors; list alternative causes; propose a safe discriminating observation; record outcome and remaining uncertainty. Do not tune first and look for confirmation afterward.

| Case (SIMULATED) | Observations | Defensible interpretation and next check |
|---|---|---|
| 1. Serial preprocessing | A-serial: unchanged device IOPS/await, one logical CPU at 100%, progress 45 records/s | Storage not independently implicated. Correlate `mpstat` and owned task CPU data; inspect decoder/stage timing and entitlement. |
| 2. Dataset read slowdown | A-io: await 25 ms, queue 5, blocked tasks 5, progress 30 records/s | Device-related waiting plausible. Verify data path and task read activity; compare aligned storage and application latency. Alternative: shared workload or remote filesystem. |
| 3. Memory pressure during ETL | A-memory: 150 MiB available, swap rates 4096/2048 KiB/s, progress 20 records/s | Reclaim/swap may create I/O. Check memory pressure and scope; inspect RSS trends and cgroup constraints later. No memory leak proven. |
| 4. Parallel NVMe | Busy 99%, 40,000 IOPS, stable mean await and stable workload throughput relative to baseline | High activity but no demonstrated saturation. Compare capacity contract and latency tails; additional concurrency is not automatically useful. |
| 5. Checkpoint burst | Write await and queue rise during checkpoint, inference request latency worsens | Shared storage contention plausible, but temporal association is not causation. Compare checkpoint duration, same-scope write traffic, application service times and memory reclaim. Plan any scheduling change through owner approval later. |
| 6. Virtual or remote storage | Low visible local I/O, high data-loader wait, remote volume or unknown overlay backing | Local counters may miss the affected path. Establish mount/backing mapping and authorized provider/network telemetry; test serial decode and network/service latency hypotheses. |

### 13.1 Correlation matrix

| Question | Complementary evidence (reuse earlier lessons) |
|---|---|
| Are tasks waiting, and on what scope? | `vmstat` b/r and wa, selected own process state, application stage timings |
| Which process is a candidate? | `pidstat -d` or owned process accounting; Lesson 16 expands this |
| Are CPUs hiding a serial phase? | `mpstat`, selected process CPU observations, affinity |
| Is reclaim or swap causing extra I/O? | `free`, selected meminfo and vmstat swap rates, later memory PSI |
| Is the slowdown historical? | Approved matching `sar -d` archive if collected; no reconstruction from uptime |
| Are resources limited outside the device? | Cgroup I/O/CPU restrictions, VM/provider limits and network scope, where authorized |
| Are hardware errors suspected? | Owner-approved error/health evidence in Lessons 26 and 28; no raw-device tests |

Time-align sample intervals, not just printed timestamps. A task can issue logical reads in one interval and storage traffic can appear later. Do not subtract task I/O from aggregate device traffic to assign other users' activity. Correlation can fail because of page cache, writeback, metadata, logical-to-physical transformation, aggregation or sampling boundaries. A validated improvement requires same work and correctness contract, repeatable comparison and evidence beyond a single percentage.

## 14. Evidence, compatibility and engineering trade-offs

For each run document the observation ID, timestamp/timezone, kernel/tool version, command/exit status, requested cadence and actual elapsed window when available, selected device name and major:minor (sanitized), mapping status, VM/container scope, operation classes, units, raw values and derived values, omitted fields, workload/progress and any background activity known. Use OBSERVED for actual execution, CALCULATED for derived values, SIMULATED for teaching data, DOCUMENTED for specified command behavior, HYPOTHESIS for proposed cause and PENDING / BLOCKED for missing tool/metrics. A verified finding needs independent scoped evidence and a discriminating test. Label any collected data from the author's environment as such; do not treat it as your machine's output.

| Environment | Limit and safe response |
|---|---|
| Native Linux | Device hierarchy usually more visible; mapping still not necessarily one-to-one |
| VM | Guest counters only; do not infer physical disk type or provisioned limits |
| Container / overlay | Host-like metrics or missing sysfs; entitlement and backing may be hidden; record unknown |
| WSL | Virtualized storage path or missing interfaces depending on version; use fixture if unavailable |
| Old sysstat/kernel | Different names, units, optional fields, reset behavior; inspect local manual and reject incompatible parser layout |
| Restricted environment | Do not bypass permissions; use analytical fallback |

Sampling overhead includes CPU and metadata reads, process startup, output and any writes from logging. Do not assume zero overhead. A one-second average hides shorter spikes; higher cadence can increase overhead and still cannot reveal application percentiles. Prefer a bounded, representative observation matched to workload progress; use historic records only if valid retention exists. Data-loader prefetch or larger batch reads can improve throughput but may use more RAM and increase latency or queueing. Checkpoint scheduling may improve isolation but must preserve recovery guarantees. Larger queue depth may improve throughput while worsening response time. Treat these as design trade-offs, not tuning instructions.

## 15. Common mistakes and corrective approaches

| Mistake | Correction |
|---|---|
| Read first report as latest one-second sample | Discard boot-history row or use supported `-y` |
| Use `-z` omitted row as proof of healthy device | Verify identity and report coverage without suppression |
| Multiply sectors by physical block size | Use 512-byte accounting units for diskstats |
| Add parent, child and RAID member bytes | Choose one matching layer; explain transformation |
| Treat 100% util as full NVMe performance capacity | Compare workload throughput, latency, queues and known limits |
| Treat await as pure media service or p99 | Mean block-layer response includes waiting; no tail information |
| Compute (read await + write await)/2 | Weight by matching completion counts |
| Treat zero completed requests as zero latency | Undefined mean; record NA and observe in-flight gauge |
| Equate CPU iowait with device await | Different units, denominators and scope |
| Force `aqu-sz = IOPS × await` in every sample | Stable-flow approximation; investigate boundaries and operation classes |
| Use arbitrary disk as workspace mapping | Confirm device path or record unknown |
| Create heavy load to make a graph interesting | Use bounded observations and explicit synthetic fixtures |

## 16. Independent exercises and self-check

Complete before consulting the expected reasoning. Show calculations and units; document scope and alternatives. No new workload or privilege changes.

1. A device completes 2,400 reads of 8 KiB each in 4 s. Compute read IOPS, bytes/s and MiB/s. **Check:** 600 IOPS, 4,915,200 B/s, 4.6875 MiB/s.
2. Read completions 80, read residence 160 ms; write completions 20, write residence 400 ms. Calculate both await values and combined read/write await. **Check:** 2 ms, 20 ms, 5.6 ms. The unweighted mean 11 ms is wrong.
3. During 2 s the busy counter rises 1,500 ms and weighted time rises 7,000 request-ms. Compute busy fraction and mean outstanding count. **Check:** 75%, 3.5. No saturation verdict follows automatically.
4. 900 IOPS at 6 ms average residence time in a stable matched flow. Estimate mean outstanding count and state assumptions. **Check:** 5.4 requests, not an integer physical queue setting. In-flight boundary effects may break the short-window approximation.
5. Given a 4,096-byte physical block size and a diskstats delta of 4,096 sectors over 2 s, calculate read MiB/s. **Check:** 1 MiB/s using 512 B accounting sectors, not 8 MiB/s.
6. A block device has no completions in a window, in-flight changes from 3 to 4, busy time increases and the read residence counter is unchanged. Explain what can be calculated. **Check:** zero completed IOPS for the applicable class, await undefined, gauge increased, device may have outstanding work. More requests may have arrived without completing; this does not establish the cause or maximum capacity.
7. Reproduce the four Fixture A queue estimates and explain why A-serial and A-io require different hypotheses. **Check:** 0.2, 0.2, 5.0, 3.2; serial execution versus likely storage/wait path investigation, with workload and mapping evidence still needed.
8. In an admitted environment, complete §10 or §11 and reconcile one raw rate; otherwise write a synthetic report from §6.2. Record first/current window handling, mapping status, unit, identity and exit status, two competing explanations for any slowdown, and cleanup. **Check:** a correct report may contain PENDING live `iostat`, missing or quiet data, and no diagnosed bottleneck. Never manufacture load to pass the exercise.

## 17. Mastery gates and downstream dependencies

| Gate | Acceptance evidence |
|---|---|
| Conceptual | Explain request path, cache, layered accounting and CPU iowait versus await |
| Numerical | Independently recalculate exercises 1–5 and one raw-counter example with explicit units |
| Tool interpretation | Identify report 1 versus current windows; explain `-x`, `-z`, `-y`, `-k`, interval/count; state local version caveats |
| Safety | Approved device scope, non-root, read-only and finite collection, no raw-device access or intentional load |
| Practical | Live bounded `iostat` with selected report interpretation, or clearly marked alternative procfs/fixture evidence; live gate remains pending if absent |
| Diagnostic | Exact Fixture A reconciliation, two competing hypotheses, next evidence checks, no unsupported causal claim |
| Evidence | Timestamp/scope/units/status, raw and calculated values, mapping status, limitations, no residual collector |

Stop if a prerequisite or safety gate fails. Revise sections as needed; design completion is not learner mastery. Check local `man iostat`, `iostat -V`, `man findmnt`, `man lsblk` and the available kernel interfaces in the admitted lab; do not install missing tools merely to complete this lesson. Technical research and verification are maintained separately from the learner-facing material.

Next scheduled lesson is `16-iotop-and-per-process-disk-io.md` in the same subcategory. It reuses this device-level accounting and Lesson 12's task-level accounting to investigate candidate I/O consumers. Later lessons cover file descriptors (18–19), inventory (17), device errors/health (26, 28), resource restrictions and pressure (24–25), I/O bottleneck diagnosis (34, 37), training and inference (42–43), and controlled benchmarking (44). Continue only after your own learning and safety gates, and keep outstanding live competencies explicit.
