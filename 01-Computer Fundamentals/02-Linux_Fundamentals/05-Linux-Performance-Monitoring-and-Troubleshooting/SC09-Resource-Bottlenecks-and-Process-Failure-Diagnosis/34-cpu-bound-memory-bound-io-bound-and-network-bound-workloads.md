# 34 — CPU-Bound, Memory-Bound, I/O-Bound and Network-Bound Workloads

**Parent discipline:** `01-Computer Fundamentals/`  
**Parent stage:** `02-Linux_Fundamentals/`  
**Module:** `05-Linux-Performance-Monitoring-and-Troubleshooting/`  
**Subcategory:** `SC09-Resource-Bottlenecks-and-Process-Failure-Diagnosis/`  
**Scheduled file:** 34/66  
**Learning mode:** Theory → guided evidence interpretation → bounded practical comparison → independent diagnosis → mastery check.

## 1. Purpose and learning outcomes

A slow application does not tell you which resource is responsible. The same symptom — a training job taking twice as long, for example — can arise from excessive CPU computation, memory stalls, disk reads, network transfers, resource quotas, or synchronization. This lesson combines the monitoring skills from earlier lessons into a method for determining what limits useful work.

By the end, you should be able to:

- Define workload, resource demand, capacity, contention, saturation and bottleneck in relation to application progress.
- Distinguish compute-bound CPU work from memory-capacity, memory-bandwidth and memory-latency constraints.
- Distinguish storage and network constraints, including throughput and latency limitations, from ordinary waiting.
- Recognize accelerator, synchronization and entitlement constraints as competing explanations.
- Choose and correlate scoped Linux measurements; calculate rates, CPU time, speedup and cost per successful output.
- Design a controlled test that can disconfirm a hypothesis; preserve correctness, recognize migrating bottlenecks and explain uncertainty.
- Produce a reproducible diagnostic report without deliberately exhausting resources or interfering with other workloads.

### 1.1 Prerequisites and remediation

| Previous material | Knowledge to reuse | Check before continuing |
|---|---|---|
| Stage 0 `04-CPU-Organization-and-Instruction-Execution/`, `05-Memory-Architecture-and-Hierarchy/`, `06-Storage-Devices-and-Data-Persistence/` | CPU execution, cache locality, memory capacity, storage latency | Explain latency versus bandwidth and why caches matter. |
| Stage 0 `08-Operating-Systems-and-Process-Management/`, `09-Operating-System-Memory-Management/`, `13-Computer-Networks-and-Internet-Fundamentals/`, `16-GPU-and-AI-Accelerator-Architecture/`, `17-System-Performance-Measurement-and-Troubleshooting/` | Scheduling, paging, TCP/IP, device transfers, measurement | Distinguish runnable from blocked, virtual memory from RAM and link rate from goodput. |
| Linux modules 01–04 | Bash, safe workspace, files, cgroups, reliable data handling, interface/socket diagnostics | Capture a status and explain the scope of a read-only observation. |
| Module 05 SC01–SC07 (lessons 01–28 in displayed order) | Baseline, load, process, CPU, memory, disk, profiling, NUMA, cgroups and PSI | Calculate a counter delta; reconcile per-core and aggregate CPU; explain PSI and I/O await. |
| Module 05 SC08 (29–33) | Accelerator inventory, utilization, VRAM, topology, runtime visibility | Explain why GPU memory occupancy does not prove compute activity. |

If a check fails, revisit the corresponding original lesson and demonstrate understanding before live practice. Conceptual analysis may continue when a tool or device is missing; mandatory practical competence remains pending. No actual ML programming, GPU or paid cloud service is required.

**Scope:** Linux foundational diagnosis only. OOM, leak, capacity, blocked-I/O and process-failure investigations are developed in lessons 35–38; service/network failures in 39–41; ML and inference in 42–43; benchmarking and incident recovery in 44–46. Advanced PMU tuning, kernel development, NUMA binding, distributed training and model-serving optimization belong downstream.

## 2. From workload to bottleneck

A workload is the work an application must perform, such as parsing 10,000 rows, reading a file, transferring an object or processing an inference request. Specify the input, output, correctness condition, arrival rate, concurrency and resource entitlement. A workload is not merely a process name.

Think of a restaurant with a cook, limited counter space, a pantry and a delivery driver. A long queue of orders might arise because cooking is slow, ingredients arrive slowly or deliveries are delayed. Hiring another cook helps only if cooking limits completed orders.

```text
Input / request
       |
       v
Storage or network ---> kernel buffers / page cache
       |                           |
       +---------------------------v
                         host RAM <----> CPU cache / CPU cores
                               |                |
                               |                v
                               |          transform / compute
                               |                |
                               +--> device transfer --> GPU (if used)
                                                    |
                                                    v
                                   result / disk / network / response

Measurements: queues, errors, stalls, elapsed time, successful outputs
Control layers: scheduler, affinity, cgroups, VM and service quotas
```

This is a conceptual data path, not a literal mandatory sequence for every program. CPU work often accesses RAM and may perform system calls; stages may overlap. A bottleneck is the limiting resource or stage **for a specified workload, metric, time window and environment**.

| Term | Meaning | Example (illustrative) |
|---|---|---|
| Capacity | Resource supply available under stated conditions | 2 CPU-seconds per second of entitlement |
| Demand | Work offered to that resource | 3 CPU-seconds of computation arriving per second |
| Utilization | Fraction of a defined capacity or accounted time used | One CPU busy 90% of a window |
| Contention | Multiple activities competing for supply | Two tasks wanting one core |
| Saturation | Demand cannot be immediately served, causing queues or stalls | Runnable tasks awaiting CPU |
| Bottleneck | Limitation that constrains the target outcome | CPU queue causing reduced record throughput |
| Error | Failure or abnormal event requiring investigation | I/O errors or dropped packets |

A CPU may be accounted busy while a scheduled thread waits on memory internally; the operating system's CPU-time accounting is not a direct measure of useful retired instructions.

High utilization can be desirable in efficient batch jobs; saturation without application impact does not prove the resource is the relevant bottleneck. Low utilization can coexist with a serial limit, waiting, quota, short bursts or an external dependency.

### 2.1 Identify the target outcome first

Latency = elapsed time per operation. Throughput = successful completions / elapsed seconds. Concurrency = operations in flight. Goodput measures useful successfully delivered work rather than raw bytes or attempts. Define failures, retries, work size and measurement window before comparing.

**Illustrative:** 120 correct records in 4 s = 30 records/s. If the next run completes 120 records in 6 s, throughput is 20 records/s. This is a 33.33% reduction in throughput, not a 50% reduction. Elapsed time increased by 50%. Both statements are consistent.

The USE method asks, for each resource: how busy is it, is demand waiting, and are there errors? Combine that resource checklist with time spent in workload stages and application-level progress. A checklist produces leads, not proof of cause.

## 3. CPU-bound workloads

### 3.1 Mechanism

A compute-bound phase needs more instruction-execution capacity to finish faster. CPU cores execute instructions, access registers/cache/RAM and enter the kernel for system work. Linux schedules runnable threads on eligible logical CPUs. When runnable demand exceeds available execution capacity, some tasks wait. A serial stage can limit a program even on a many-core machine; threads may also be restricted by affinity, cgroup quotas or competing tasks.

Examples: hashing, compression, parsing, numerical computation or tokenization. Each may instead be limited by memory or another stage depending on data and implementation.

### 3.2 Evidence and discrimination

- Measure wall time (`real`) and CPU time (`user + sys`) for a defined process or command tree.
- Examine per-logical-CPU and target-process activity; check `vmstat` runnable counts, CPU PSI and cgroup quota/throttling. Observe frequency/thermal and steal-time context only where relevant and accessible.
- Compare application progress with CPU demand; distinguish productive computation from busy polling, excessive kernel activity or memory stalls.
- Test an equivalent algorithm or removal of redundant work in a disposable synthetic workload, keeping outputs equal. Alternatively analyze approved existing evidence of changed CPU entitlement; do not change host limits in this lesson.

**CALCULATED example:** four equally available logical CPUs; one busy for 1 s during a 1 s window and the other three idle.

```text
Aggregate busy = 1 CPU-s / (4 CPUs × 1 s) × 100 = 25%
Target thread = 1 CPU-s / 1 s × 100 = 100% of one CPU
```

A one-thread computation could be limited despite 75% idle aggregate capacity. SMT threads are not necessarily independent equivalent physical cores. Tool normalization matters. A `real=2 s, user=3 s, sys=1 s` command tree used 4 CPU-s, or two CPUs on average; CPU time can exceed elapsed time.

**Quota example:** `cpu.max = 50000 100000` implies nominal sustained quota of 0.5 CPU equivalent. At 0.5 CPU-s over 1 s, the workload may have consumed its allowance despite substantial host idle time. Confirm affinity, ancestors, counted throttling intervals and progress. Do not confuse a quota with a reservation or a fixed instantaneous speed.

## 4. Memory-bound workloads: three different constraints

The term memory-bound is ambiguous. Always specify which mechanism you suspect.

```text
CPU -> cache hit? -> yes: data served from cache
                |
                no
                v
       memory controller -> DRAM
                |
      capacity shortage? -> reclaim / paging / possible allocation failure
      many transfers?    -> bandwidth limitation
      dependent access?  -> latency limitation
```

This diagram separates potential mechanisms; they can occur simultaneously.

### 4.1 Memory capacity

Capacity limits how much active data can be held. When the working set and other allocations exceed usable memory, reclaim, paging and allocation failures can degrade performance. A cgroup may face pressure while host RAM remains available.

Inspect `MemAvailable`, `vmstat` swap traffic, memory PSI, target RSS/fault trends and scoped cgroup memory events. RSS includes shared resident pages; it is not unique physical usage. Swap occupancy alone does not prove current paging. Major faults can be file-backed; minor faults need not involve storage. Low free RAM can simply reflect useful page cache.

**Illustrative:** host available 4 GiB, cgroup current 448 MiB, limit 512 MiB. The simple accounting difference is 64 MiB, not guaranteed allocatable headroom. A rising `memory.events` high count plus stall time and deteriorating throughput suggests pressure; it does not by itself prove a leak or OOM.

A safe discriminating test in a later admitted application lab is to process the same input in smaller chunks while maintaining identical correct results; inspect pressure and elapsed time. Here, use supplied simulated evidence instead of forcing reclamation.

### 4.2 Memory bandwidth

Bandwidth is how much data can move per unit time. A large sequential array scan may consume memory bandwidth even when RAM capacity is ample. Many cores compete for shared memory channels; adding threads can stop helping after sustainable bandwidth is reached.

**Illustrative calculation:** a task must read 12 GB from DRAM; suppose achievable bandwidth under its access pattern is 6 GB/s, both decimal units. Transfer alone requires at least `12 / 6 = 2 s` under that simplified bandwidth model. Actual elapsed time includes other work, overlap, writes and cache effects. Do not use file size as measured DRAM traffic.

Evidence: verified hardware-specific memory-controller traffic and sustainable comparison under matched conditions; counters and profiling may be unavailable. Low IPC or many cache misses can support investigation but cannot establish bandwidth saturation alone. Neither `free` nor memory PSI directly measures DRAM bandwidth.

Test idea: reduce unnecessary memory copies or improve locality in an equivalent implementation, then compare bandwidth demand and correct throughput. No live bandwidth stress test here.

### 4.3 Memory latency

Latency is delay for an individual access. A chain of dependent random memory accesses can prevent the CPU from doing the next step until the preceding result arrives. Even with low overall bandwidth, the workload may be slow. NUMA remote accesses and cache misses can increase access cost; hardware can hide some delays by overlapping independent requests.

**Illustrative:** 1,000,000 strictly serial dependent accesses, each taking 100 ns, consume `1,000,000 × 100 ns = 0.1 s` of modeled access time if there is no overlap. The same number of independent accesses may overlap. These are hypothetical numbers, not hardware specifications.

Evidence: access pattern, supported vendor latency/locality counters, suitable profiler and matched comparison. A low IPC or high CPU activity is not a conclusive signal. Improve locality or remove dependencies in an equivalent implementation; verify output and stage time. No affinity or NUMA policy changes in this lesson.

| Capacity constraint | Bandwidth constraint | Latency constraint |
|---|---|---|
| Insufficient usable working memory | Too many bytes demanded per second | Individual access delays on critical path |
| Reclaim, swap, PSI, limit events | Sustained measured traffic near workload-specific capacity | Dependent access, cache/locality evidence |
| Reduce working set or approved sizing | Reduce data movement or improve reuse | Improve access locality or independent work |
| Can coexist with disk waiting | Can occur with abundant RAM | Can occur at low bandwidth |

## 5. Storage I/O-bound workloads

I/O means input/output broadly; in this lesson **storage I/O-bound** specifically means a storage-related constraint. Network I/O is treated separately.

Reads may be served by page cache or travel through the filesystem and block layer to physical or virtual storage. Buffered writes can return before the device completes writeback. Synchronous durable operations may wait for storage completion. Device and process statistics therefore describe different layers.

```text
read/write request -> filesystem / cache -> block queue -> device
                          |                  |              |
                    cache hit may finish     queued         service
                    without device access     requests      completion
```

A storage-bound workload might need many small random requests (IOPS limited), large transfers (bandwidth limited), or serial durable operations (latency limited).

Use `iostat` device rates, await and queue size; `pidstat -d` for target accounting; `vmstat` blocked tasks and I/O PSI; map the workspace with `findmnt -T .`. `await` includes queueing and service time; `%util` is busy time, not a universal saturation measure on parallel devices. High `wa` is not device latency; D-state is not proof of disk failure. Device errors or remote filesystems can complicate interpretation.

**CALCULATED:** 1,000 completed block requests, 4 KiB each, in 2 s:

```text
IOPS = 1,000 / 2 = 500 operations/s
Bytes/s = 1,000 × 4,096 / 2 = 2,048,000 B/s
MiB/s = 2,048,000 / 1,048,576 = 1.953125 MiB/s
```

If mean response time is 4 ms and the system is stable with compatible averages, mean outstanding requests ≈ `500 × 0.004 = 2`. This is Little's law applied to the same queue boundary, not a guaranteed identity for arbitrary snapshots.

A small read after a warm-up may be cached; faster repeat reads are not proof of faster physical storage. A busy disk with healthy application throughput may belong to unrelated work. A suitable controlled test changes a justified storage-path or caching variable while preserving application semantics and durability; analyze fixtures here rather than dropping caches or inducing blocked I/O.

## 6. Network-bound workloads

A request crosses socket buffers, protocol stack, local interface, network path and remote peer. Bandwidth, round-trip time (RTT), loss/retransmissions, flow control, server processing and quotas can each limit an end-to-end operation.

```text
application -> socket send queue -> local NIC -> network path -> peer
      ^                                                      |
      +-------- response / acknowledgment / useful data -----+
```

A bandwidth-bound transfer approaches the sustainable path rate. A serial request/response workload may be latency-bound while using little bandwidth. Waiting on a remote service is not automatically a network bottleneck: the peer may be slow even when the path is healthy.

- Use interface byte/packet/error deltas (`ip -s link`) in the correct network namespace, and workload-specific bytes and elapsed time.
- Review `ss` TCP RTT/retransmission/queue indicators for an authorized socket, where available; use bounded endpoint timing from module 04. Distinguish DNS, connection establishment, server wait and transfer time.
- Check both endpoints and relevant direction, baseline path capacity and application goodput. TCP flow control and receiver slowness can build a send queue without a saturated NIC.
- Do not load-test external endpoints or generate traffic to prove saturation.

**CALCULATED:** interface byte counter rises 12,500,000 B in 2 s.

```text
Rate = 12,500,000 × 8 / 2 = 50,000,000 bit/s = 50 Mbit/s
```

If a path offers an illustrative 100 Mbit/s sustained same-direction capacity at the matching accounting layer, that is 50% of that capacity; actual application goodput may differ. If the actual effective capacity is unknown, do not compute a utilization fraction.

**ILLUSTRATIVE:** 10 sequential round trips at 80 ms each require at least 0.8 s of modeled waiting without overlap; sending more bytes per batch or reducing round trips can help if semantics and limits allow. Higher link bandwidth alone might not reduce RTT. Keep request results, security and reliability intact.

## 7. Accelerator and other bottlenecks

A GPU can be constrained by its computation, device memory capacity, memory-access bandwidth/latency, host-device transfers, synchronization or unavailable inputs. CPU-side tokenization, storage and network can starve an accelerator. Driver/runtime incompatibility can prevent execution entirely; that is a failure, not just low throughput.

Observe supported GPU activity and memory occupancy separately, with stage timings, completed samples or requests, CPU/cgroup evidence and data-transfer context. GPU activity is a sampled device metric, not achieved FLOPS. Memory occupancy is not memory bandwidth. NVIDIA and AMD metrics are not interchangeable without exact definitions.

Also consider application locks, serialization, thread-pool limits, API quotas and intentional backoff. A process that uses little CPU and has low storage activity may be waiting for a lock or another service. Do not force every case into the four named classes.

### 7.1 Bottleneck migration

For an illustrative serial three-stage workload:

| Stage | Baseline ms | After CPU change ms | After storage change ms |
|---|---:|---:|---:|
| Read | 40 | 40 | 20 |
| Compute | 100 | 25 | 25 |
| Send | 20 | 20 | 20 |
| Total | 160 | 85 | 65 |

First improvement speedup = `160 / 85 ≈ 1.88×`. Read becomes the longest remaining stage. Second total speedup = `160 / 65 ≈ 2.46×`. In a perfectly overlapped pipeline, steady-state throughput is constrained by the slowest stage's service capacity, not the sum of stage durations. Real dependencies, queues and concurrency can change both models.

Multiple constraints can interact: memory pressure triggers storage I/O, which blocks a loader, which starves a GPU. Treat upstream cause and downstream symptom separately.

## 8. Linux measurement toolkit and selection

Use these commands only in an admitted private Linux environment; the previous lessons define full syntax and safe scope. Tools and output columns vary. Check local `command -v`, manuals and versions. Do not install packages solely to complete a conceptual exercise or use sudo to bypass restrictions.

| Command / interface | What to measure and interpret | Scope / limitations |
|---|---|---|
| `vmstat 1 4` | `r`, `b`, `si`, `so`, `us`, `sy`, `id`, `wa`, `st` if available | First rates/CPU row generally since boot; later three intervals. Process/memory columns are snapshots. Verify units; iowait not reliable as a standalone cause. |
| `mpstat -P ALL 1 3` | Per-logical-CPU activity, imbalance, steal | sysstat; compare eligible CPUs, not all CPUs blindly. |
| `pidstat -u -r -d -p "$p" 1 3` | Target CPU, RSS/faults and storage I/O rates | `$p` must be a verified still-running owned process; sysstat and kernel support required. Never substitute all processes. |
| `free -b` | System memory in bytes, available and swap | procps; may expose host-like accounting in containers. |
| `iostat -xz 1 4` | Extended active-device rates, queue, latency, busy time | sysstat; first report normally boot averages; use later three, match device path; `-z` hides inactive devices. |
| `findmnt -T .` | Filesystem backing private current directory | util-linux; overlay, NFS, virtual device may not expose physical backing. |
| `ip -s link show dev lo` | Loopback interface byte and error counters | iproute2; loopback is not physical link capacity. For actual network diagnosis use only verified authorized interface. |
| `ss -tin` with an exact owned socket filter | TCP internal observations, queues and RTT where supported | iproute2; `-t` TCP, `-i` internal TCP data, `-n` numeric. Never dump shared sockets; use module 04's validated filter. |
| `/proc/pressure/cpu`, `/proc/pressure/memory`, `/proc/pressure/io` | `some`/`full`, avg10/60/300 and cumulative microseconds | PSI may be absent; system CPU full is undefined/reported zero on supporting kernels. Not occupancy. |
| cgroup v2 `cpu.max`, `cpu.stat`, `memory.current`, `memory.events`, `*.pressure` | Entitlement, throttling, charged memory and pressure | Resolve actual workload cgroup and ancestors per lesson 24, not arbitrary root path. v1 differs. |
| `time -p` | Wall, user and system CPU seconds | Bash timing or external utility; identify scope and implementation. |
| `perf stat` (lesson 22) | Supported cycles, instructions and cache-related events | Optional authorized owned-command profiling; event semantics, multiplexing and overhead vary. No unrestricted tracing. |
| Approved GPU vendor query (29–33) | Activity, memory occupancy, supported device metrics | Optional; no device, no live GPU claim. |

For cumulative counters, subtract the earlier reading from the later reading only for the same identity and scope, divide by actual elapsed seconds, and reject resets, wraps or missing samples rather than treating them as zero.

All monitoring examples are documented, not an execution record. A nonzero status or missing field must be recorded; a zero status only establishes command completion under its own semantics. Never replace missing data with zero. Use one bounded collector group at a time; avoid large scans. Host counters and process counters are different scopes even if sampled at the same moment.

### 8.1 Correlation and evidence workflow

1. State the symptom, desired progress and affected workload; check authorization.
2. Specify input hash, output contract, workers, version, environment, effective entitlement and baseline conditions.
3. Collect actual UTC start/end and elapsed window; observe relevant system and process data, then stage timing/logs. Correlate identical scopes or document their relationship. When using separate trials, label them as separate, not simultaneous.
4. Build at least two competing hypotheses. Predict what each implies for progress and resource metrics.
5. Select a discriminating test that changes one safe factor; compare equivalent work. Record confounders (cache, warm-up, noise, limits, instrumentation).
6. Recheck functional correctness, median and range from three bounded trials, resource evidence, errors and unwanted regressions. If evidence conflicts, retain uncertainty and escalate rather than changing the system.

```text
Is useful work slower than comparable baseline?
    no -> no demonstrated incident; observe if authorized
    yes -> check scope / entitlement / errors / workload change
            |
            +-> busy eligible CPU or throttling? inspect CPU + progress
            +-> reclaim / pressure / limit? inspect capacity evidence
            +-> CPU busy but stalled? investigate bandwidth/latency
            +-> device queue / blocked work? correlate storage path
            +-> socket or peer delay? separate network from remote service
            +-> accelerator idle or saturated? inspect stages and transfers
            +-> none or conflicting? investigate locks, quotas, unknowns
                     |
              test one prediction safely
                     |
              verify output + progress + scope + side effects
```

This is a hypothesis selection aid, not a deterministic diagnostic algorithm.

## 9. Guided interpretation of roadmap Fixture A

**SIMULATED:** Each row is an independent one-second case on a fictional VM with four entitled logical CPUs, 8 GiB RAM and one disk. CPU busy excludes idle and iowait as defined in the fixture; progress counts correct synthetic records. Do not read these as measurements from your host.

| Case | CPU busy % | Max core % | r | b | Available MiB | Swap in/out KiB/s | IOPS | await ms | Queue | Records/s |
|---|---:|---:|---:|---:|---:|---:|---|---:|---:|---:|---:|
| A-baseline | 25 | 40 | 1 | 0 | 5000 | 0/0 | 100 | 2 | 0.2 | 100 |
| A-serial | 26 | 100 | 1 | 0 | 4980 | 0/0 | 100 | 2 | 0.2 | 45 |
| A-io | 12 | 25 | 1 | 5 | 4980 | 0/0 | 200 | 25 | 5.0 | 30 |
| A-memory | 55 | 80 | 3 | 2 | 150 | 4096/2048 | 400 | 8 | 3.2 | 20 |

Guided reasoning:

- **A-serial:** one core fully busy with reduced progress and unchanged disk latency. Candidate serial CPU constraint. Check target-thread CPU, quota and stage timing; competing memory-latency or unrelated busy task. Test equivalent removal of redundant compute; observe matched outputs.
- **A-io:** blocked count and disk await rise while progress falls. `200 × 0.025 = 5` approximately reconciles queue in the stable model. Candidate storage-path waiting; competing unrelated device traffic or remote storage. Map file/device, correlate owned process and latency; compare an approved equivalent source path or cache behavior without sacrificing durability.
- **A-memory:** very low available RAM and active swap traffic coincide with worse progress. Candidate memory capacity pressure with secondary I/O; inspect memory PSI/cgroup/faults and compare equivalent chunked work. Not a verified leak.
- **Network variant:** 50 Mbit/s derived from the counter example in §6. Capacity, RTT, errors, per-request timing and progress are missing. Classification remains unknown until evidence distinguishes bandwidth, latency and remote computation.

One second and system-wide values are insufficient for causal claims. All findings above are hypotheses in a teaching scenario.

### 9.1 Additional illustrative discrimination cases

| Case | Evidence | Best next observation |
|---|---|---|
| Large array scan | RAM plentiful, high CPU time, scaling flattens | Supported DRAM traffic plus equivalent reduced-copy test |
| Dependent lookup | RAM plentiful, low measured bandwidth, many dependent cache misses | Supported latency/locality evidence and equivalent layout comparison |
| Container | Host idle, scoped throttling rising, progress slow | Actual quota/ancestors and aligned throttle deltas |
| Training | Low GPU activity, CPU loader busy, storage normal | Time loader/transfer/compute stages, verify equal samples |
| API | Interface rate low, requests slow | Separate connection/RTT/peer service time; inspect request-specific errors |

No row by itself establishes the bottleneck.

## 10. Guided practical comparison (optional live route)

### 10.1 Admission and limits

Use only a disposable, owner-authorized local Linux VM with an ordinary user, known memory/CPU entitlement, sufficient responsiveness and recovery access. Check `id -u`, `pwd -P`, `df -Pk .`, `df -Pi .`, `free -h`; require more than 64 MiB writable free space, sufficient inodes and approved memory/thermal headroom. No unknown limits or important data. No cloud cost, GPU, root, sudo, external traffic, raw device, cache dropping, quota changes, stress tests or deliberate paging. Use a private shell, one worker at a time, nominal work ≤3 s and a 5-second watchdog; caps do not guarantee safety. Stop on unexpected pressure, heat, errors, budget breach, unknown ownership, loss of responsiveness or timeout. A watchdog cannot guarantee interruption of blocked kernel I/O. If any admission condition fails, use §9 and §10.4; live competence stays pending.

Before running, check GNU `dd`, `sha256sum`, `timeout`, `sleep`, Bash, `mktemp`, `cmp`, `date`, `df`, `free` and optional monitoring tools. Review local manuals and record versions; no automatic package installation.

### 10.2 Setup, baseline and workload

Run these blocks in a dedicated ordinary-user Bash shell starting in the admitted writable lab root. The commands are proposed learner activities, not measured results.

```bash
if [ "$(id -u)" -eq 0 ]; then
    printf 'Root lab refused\n' >&2; exit 1
fi
umask 077
LAB=$(mktemp -d "$PWD/linux05-34.XXXXXXXX") || exit 1
cd -- "$LAB" || exit 1
printf 'Workspace: %s\n' "$(pwd -P)"
# Fresh regular file only; at most 1 MiB.
dd if=/dev/zero of=fixture.bin bs=1024 count=1024 status=none || exit 1
sha256sum fixture.bin > expected.sha256 || exit 1
sha256sum -c expected.sha256 || exit 1
date -u +%FT%TZ
```

`dd` copies 1,024 blocks of 1,024 bytes from a zero-producing device to a new regular file, not a raw storage target. `sha256sum` calculates or checks the digest; `-c` verifies the named file against the stored digest. This data is synthetic. Retain the input hash.

Collect idle `vmstat 1 4` if available, then `free -b`, scoped disk observation and `ip -s link show dev lo`, one group at a time; record failures explicitly. Use the already approved collector methods in §8. Idle snapshots do not establish workload attribution.

Compare three modes: A reads and hashes the file; B hashes the same file then waits 0.2 s before releasing the result; C changes only the artificial wait to 0.1 s. A is a small **compute/read example**, not guaranteed CPU-bound. B and C are simulated waiting proxies, not physical disk or network delays.

```bash
# Sequential foreground workload, deterministic result. No background child.
run_one() {
    local mode=$1 delay=$2 trial=$3 rc
    printf 'start=%s mode=%s trial=%s\n' "$(date -u +%FT%TZ)" "$mode" "$trial"
    {
        time -p timeout 5s bash -c '
            case "$1" in 0|0.2|0.1) ;; *) exit 2 ;; esac
            # Sleep before publishing the same result.
            digest=$(sha256sum fixture.bin) || exit 1
            if [ "$1" != 0 ]; then sleep "$1" || exit 1; fi
            printf "%s\n" "$digest"
        ' _ "$delay" > "$mode-$trial.out"
    } 2> "$mode-$trial.time"
    rc=$?
    printf 'end=%s status=%s\n' "$(date -u +%FT%TZ)" "$rc"
    [ "$rc" -eq 0 ] || return 1
    cmp -s expected.sha256 "$mode-$trial.out" || return 1
}

# Warm up each mode once, separately from measured trials.
run_one A 0 warmup && run_one B 0.2 warmup && run_one C 0.1 warmup || exit 1
# Three matched sequential trials per mode. Stop on any mismatch.
for trial in 1 2 3; do
    run_one A 0 "$trial" &&
    run_one B 0.2 "$trial" &&
    run_one C 0.1 "$trial" || exit 1
done
sha256sum -c expected.sha256 || exit 1
```

`time -p` is Bash's portable-format timing; it reports elapsed/user/system seconds on stderr, including the wrapper's measured scope. `timeout` normally returns 124 on timeout, 125 for its own failure, 126/127 for invocation errors, and otherwise the command status (other signal outcomes possible). A nonzero outcome ends the run; do not treat a partial output as success. `cmp -s` returns 0 for identical content, 1 for difference, and 2 for trouble (GNU cmp). Exact output comparison is essential, not only status. Do not copy this code to a shared or root shell.

**Expected behavior, not observed:** A may finish faster than timer resolution; B should normally show additional elapsed waiting, C less waiting than B, with the same digest. CPU times may be very small. Filesystem cache, command startup and scheduling can dominate. The fixed A/B/C order may introduce time-order bias; record it and do not claim a controlled causal effect if environmental drift remains. If no reliable difference is measurable, report inconclusive rather than increasing load. `sleep` is a deliberate proxy, not evidence of actual I/O.

### 10.3 Sampling, analysis and cleanup

For these short runs, a one-second interval can miss the entire work. Do not extend the worker to force a sample. Collect `vmstat`/disk/network observations before and after the trials (mark interval and scope); any lack of coincident per-process data is a limitation. If an independently approved existing owned workload runs long enough, sample one collector at a time with the verified PID and limits in §8, or use Fixture A for process and device correlation. Never treat idle/other-trial samples as concurrent causal evidence. No new network traffic is necessary.

Record A/B/C `real`, `user`, `sys`, result status and output equality from the three timed files. Calculate median and range; compare equivalent work. Report `CPU equivalents = (user+sys)/real` only when the denominator is measurable and positive. Compare measured results with your prediction. For an overhead check compare the same short trial with and without the approved collector on separate labeled runs if admissible; otherwise mark overhead unmeasured. No workload may be expanded to exceed the budget.

Revert the synthetic wait to the original B value for a separately admitted confirmation if necessary; the script never changes OS state. Confirm all foreground commands exited, the input remains intact and no background workers were started. If execution was interrupted, inspect the dedicated workspace and owned child identity; use lesson 05 cleanup procedure only when a still-running owned child is verified. Escalate uninterruptible waits. Retain evidence in the private directory. When no longer required, inspect and remove only the individually named fixture/output/timing files created by the exercise; remove the empty directory with `rmdir` if desired, from its known parent. Never recursively delete unknown paths.

### 10.4 No-live alternative and worked comparison

If the environment is not admitted, analyze the following **SIMULATED** timing values. They are not predictions for the supplied shell script.

| Mode | Real times (s) | Median (s) | Range (s) | Result |
|---|---|---:|---:|---|
| A | 0.03, 0.04, 0.05 | 0.04 | 0.02 | Same digest |
| B | 0.23, 0.24, 0.25 | 0.24 | 0.02 | Same digest |
| C | 0.13, 0.14, 0.15 | 0.14 | 0.02 | Same digest |

B→C speedup = `0.24/0.14 ≈ 1.71×`; elapsed reduction = `(0.24−0.14)/0.24 × 100 ≈ 41.67%`. The change is simulated pacing only, not a storage or network optimization. The ranges are descriptive, not confidence intervals. The tiny timing sample does not estimate a production percentile.

Use Fixture A for the CPU, physical-storage and memory capacity reasoning. Analyze the network counter variant for missing capacity and latency. GPU-free learners use the illustrative accelerator case and revisit lesson 42. No recorded hardware data is supplied. This demonstrates analytical competency only after your own assessment, not live operating skills.

## 11. Engineering applications and cost trade-offs

| Discipline | Example workload | Candidate diagnostic action |
|---|---|---|
| Software/backend | CPU-heavy serialization, slow request | Compare stage timing, per-thread CPU, dependency wait and correct response |
| Data engineering | ETL read, join or transform | Check cache, worker memory, disk throughput and row counts |
| DevOps/SRE/platform | Container slow on idle host | Inspect scoped limits and throttling rather than buying cores |
| ML/MLOps | Preprocessing and training pipeline | Compare data-loader stage, GPU activity and valid samples/s |
| Generative AI/agent engineering | Local model or remote tool call | Separate inference compute, host-device data, network and remote service waits |
| Cloud/AI infrastructure | Provisioned instance underperforming | Compare entitlement, effective throughput, latency, error and cost per outcome |

**ILLUSTRATIVE cost model:** Instance A costs ₹60/hour and completes 100 correct records/s. Instance B costs ₹90/hour and completes 180 correct records/s under a matched workload. Assume continuous processing for one hour and ignore other charges.

- A: `60 / (100 × 3600) = ₹0.00016667/record`.
- B: `90 / (180 × 3600) = ₹0.00013889/record`.
- B costs 50% more hourly but about 16.67% less per correct record under these assumptions.

This is not a provider quote. Include idle time, storage/network fees, quality, retries, energy, reliability and service latency in a real decision. More cores can worsen memory contention; larger batches can increase RAM and latency; caching increases memory use and may affect freshness; lower durability or omitted security is not an acceptable optimization. Optimize the target outcome, not an isolated utilization number.

## 12. Common mistakes and safety boundaries

| Mistake | Correct approach |
|---|---|
| Low total CPU means no CPU limit | Inspect the critical thread and actual entitlement. |
| High CPU proves compute-bound | Differentiate productive execution, memory stalls and polling. |
| Low free RAM proves shortage | Use available memory, scoped pressure, paging and progress. |
| Low IPC proves memory bandwidth limit | Check latency, dependencies, branches and supported events. |
| 100% disk busy proves maximum throughput | Consider parallel devices, queueing, workload and application impact. |
| Sleep or cached file read proves disk-bound | Label proxy; use real scoped evidence or simulation. |
| High RTT proves the NIC is saturated | Separate path delay, service time, capacity and protocol behavior. |
| GPU memory full means GPU compute busy | Separate occupancy, activity, step timing and correctness. |
| Faster completion is sufficient | Validate results, errors, comparability, costs and regression. |
| Missing metric is zero | Preserve explicit unavailable/blocked status. |

Privacy: do not collect other users' process arguments, credentials, packet payloads, GPU UUIDs, full traces or raw logs. Use minimum fields and redact IDs, paths and endpoints before sharing. No process killing, service restarts, hardware tuning or configuration changes are authorized by this lesson.

Platform limitations: native Linux, VM, WSL 2 and containers can expose different topology, host/guest counters, cgroup files and device paths. sysstat, procps and iproute2 packaging and versions differ. VM steal time is not always available. Optional PMU and GPU data require supported hardware and permission; do not weaken controls. For absent tools use scoped available interfaces or fixtures and mark live checks pending.

## 13. Independent exercises (solutions intentionally withheld)

Use no live load beyond the admitted bounds. Explain each conclusion in your own words before consulting later lessons.

1. A host with 8 fully entitled logical CPUs shows 13% aggregate CPU, one core 100%, unchanged disk await, stable memory, and progress down 40%. State two hypotheses, two scoped observations and one disconfirming test. Calculate the aggregate share of a single fully busy logical CPU.
2. Classify three fictional workloads: working set 2 GiB with a 1 GiB cgroup limit and active reclaim; streaming reads near measured sustainable memory bandwidth with abundant RAM; dependent random lookups with low bandwidth. Give distinct evidence and controls.
3. A disk completes 800 requests in 2 seconds, each 8 KiB; average request response is 12 ms. Calculate IOPS, MiB/s and expected average outstanding requests for a stable matched system. Explain why these values do not alone identify a bottleneck.
4. A network interface sends 24,000,000 B over 4 s, but requests remain slow. Calculate Mbit/s and list missing evidence needed to distinguish link capacity from remote service delay.
5. Analyze a fictional training pipeline: CPU worker busy, GPU activity low, GPU memory occupancy high, storage and network indicators unavailable. Formulate competing hypotheses and the minimum next safe tests. Explain what remains unknown.
6. In a simulated serial pipeline, stage times are 60, 120 and 40 ms. An equivalent implementation changes the second stage to 30 ms. Calculate speedup, identify the longest remaining stage and explain why the result differs in an overlapping pipeline.
7. Independently repeat the bounded experiment in §10 with an approved change of pacing only, or use a clearly labeled alternate hypothetical dataset. Write a prediction before analysis, preserve output identity, calculate median/range and record limitations. Do not claim physical storage/network validation.
8. Construct a case with high CPU utilization but healthy throughput, then a case with low CPU utilization and poor throughput. Describe what evidence would distinguish harmless utilization from an actual constraint.

## 14. Evidence and mastery gate

Use the following worksheet for each diagnosis. Keep guided evidence separate from independent evidence.

```text
run/case ID:
evidence class: OBSERVED | DOCUMENTED | ILLUSTRATIVE | SIMULATED | RECORDED |
                CALCULATED | ESTIMATED | HYPOTHESIS | VERIFIED FINDING |
                PENDING / BLOCKED
environment, versions, kernel, authorized scope, entitlement:
UTC timestamps, elapsed interval, clock/boot context:
workload inputs/hash, expected output, concurrency, correctness check:
baseline and trial conditions (warmup/cache/collector):
metric name, value, unit, denominator, scope, status:
symptom and impact:
strongest hypothesis and competing hypothesis:
predicted observations and discriminating test:
actual evidence or supplied scenario, command/status, limitations:
median/range, rate calculations, result verification:
decision, unresolved uncertainties, safe rollback/cleanup:
independent verification and next action:
```

A verified finding requires scoped corroboration and a discriminating test, not merely correlation. In a simulation the result establishes reasoning about that scenario, not the learner's real environment.

**Proposed mastery criteria** (consistent with the roadmap's evidence gates, not a new official score):
- Explain all four workload classes plus the three memory mechanisms and accelerator alternatives without notes.
- Correctly solve the calculations and justify normalization, units, scope and counter differences.
- For four independent cases give a candidate and competing hypothesis, relevant measurements and a controlled test. Do not assert an unsupported verified cause.
- Complete admitted bounded comparisons with three matched trials, correctness checks, limitations and cleanup; or mark live work pending and complete the simulated route.
- Reject unsafe changes and defend the distinction between functional and performance verification.

Safety and evidence integrity are veto requirements; correct answers cannot compensate for unsafe execution or fabricated metrics. Learner mastery and live gates are not awarded by reading the lesson. Revisit earlier lessons for any failed check.

## 15. Summary and next lesson

A resource is a bottleneck only when it limits useful work in context. CPU, memory, disk, network and accelerator evidence must be connected to the workload's critical path. Separate capacity, bandwidth and latency, account for quotas and competing tasks, test a single justified change, and verify correctness and progress. Optimization can move a bottleneck.

Continue to [35 — Out-of-memory, swap thrashing and memory leak symptoms](35-out-of-memory-swap-thrashing-and-memory-leak-symptoms.md) after the mastery check. Later, apply this method in `Labs/02-identify-cpu-bound-vs-io-bound-synthetic-workloads.md`, `Projects/02-ml-training-job-resource-bottleneck-investigation.md` and the integrated Linux capstone. These are planned curriculum paths; do not assume the files or completed artifacts are already present.
