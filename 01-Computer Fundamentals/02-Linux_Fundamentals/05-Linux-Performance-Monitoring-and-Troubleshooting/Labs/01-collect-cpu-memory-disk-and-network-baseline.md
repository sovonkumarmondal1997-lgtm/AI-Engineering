# Lab 01 — Collect CPU, Memory, Disk, and Network Baseline

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `05-Linux-Performance-Monitoring-and-Troubleshooting/`  
**Directory:** `Labs/`  
**Scheduled file:** 47/66 · Laboratory 01/08  
**Level:** Linux fundamentals, applied system observation  
**Estimated active study:** 90–150 minutes, excluding environment preparation (ESTIMATED).

## 1. Mission and expected deliverables

You are preparing a Linux environment for a future data-processing or AI workload. Before running it, establish a reference that a second engineer could reproduce and interpret. Your task is not to make every metric low, declare a host healthy or find a fault that may not exist. Your task is to collect trustworthy, scoped evidence of the system **without your target workload running**. Other kernel, guest and background activity can still occur.

A baseline is a documented reference under specified conditions, not a universal ideal. It is useful only if you can compare later observations against equivalent conditions or explain differences. This laboratory produces evidence reused in Lab 02, Project 01 and the integrated Linux capstone. It does not implement the full monitoring toolkit or diagnose a real production incident.

At completion you should be able to:

- Identify the environment, logical CPUs, affinity and known CPU entitlement, visible storage, memory and loopback interface; distinguish inventory from performance.
- Collect load, process, memory, swap, filesystem byte/inode capacity, CPU, storage and network activity with explicit scope.
- Distinguish instantaneous gauges, cumulative counters and interval rates; discard or separately label boot-average rows.
- Recalculate at least one valid rate from independent raw counter observations and actual elapsed time.
- Repeat three comparable short reference measurements, summarize variability and measure a small observer overhead example.
- Construct and independently validate a sanitized TSV report, an evidence manifest, replay instructions and a cleanup record.
- Report unsupported or blocked metrics honestly and propose a next discriminating observation rather than infer root cause from a percentage.

### 1.1 Prerequisite gate and associated lessons

Reuse, do not repeat, Stage 0 resource models, binary units, process states, virtual memory, filesystems, networking, virtualization and system-performance measurement. From Linux modules 00–04 reuse authorized lab admission and safe commands, Bash quoting/statuses, filesystem and cgroup inspection, TSV validation, hashes, network counters and interface scope. The Stage 1 overview's G3 safety and G4 live-lab veto gates remain binding. Their completion is not implied by having read this lab.

| Reference lesson | Skill to demonstrate before executing |
|---|---|
| [01 — resource model](../SC01-Performance-Fundamentals-and-System-Baselines/01-resource-model-cpu-memory-storage-network-and-accelerators.md) | Identify capacity, demand, utilization, saturation and errors |
| [02 — baselines](../SC01-Performance-Fundamentals-and-System-Baselines/02-measurement-baselines-units-sampling-and-observer-overhead.md) | Calculate counter deltas and rates; explain observer effect |
| [03 — load](../SC01-Performance-Fundamentals-and-System-Baselines/03-uptime-w-load-average-and-linux-pressure.md) | Load average is not percent CPU |
| [04 — process states](../SC02-Process-Inspection-Signals-and-Scheduling/04-ps-process-tree-pstree-and-process-states.md) | Select own PID and interpret a snapshot |
| [08 — CPU topology](../SC03-CPU-Memory-and-System-Activity-Monitoring/08-lscpu-nproc-and-cpu-topology.md) | Explain logical CPU versus entitled capacity |
| [09 — procfs](../SC03-CPU-Memory-and-System-Activity-Monitoring/09-proc-cpuinfo-meminfo-and-process-status.md) | Identify scopes and units |
| [10 — free and swap](../SC03-CPU-Memory-and-System-Activity-Monitoring/10-free-available-memory-page-cache-and-swap.md) | Distinguish available memory from free memory |
| [11 — vmstat](../SC03-CPU-Memory-and-System-Activity-Monitoring/11-vmstat-memory-paging-run-queue-and-io-wait.md) | Separate first report from interval reports |
| [13 — mpstat](../SC03-CPU-Memory-and-System-Activity-Monitoring/13-mpstat-per-core-utilization-and-cpu-imbalance.md) | Explain aggregate versus per-CPU busy fraction |
| [15 — iostat](../SC04-Storage-IO-Open-Files-and-File-Descriptors/15-iostat-device-latency-utilization-and-throughput.md) | Distinguish capacity from I/O activity |
| [17 — inventory](../SC05-Hardware-Inventory-Kernel-Errors-and-Device-Health/17-lsblk-lspci-lsusb-and-hardware-inventory.md) | Map a filesystem to its visible device if possible |
| [21 — timing](../SC06-System-Call-Tracing-Profiling-and-NUMA/21-time-real-user-system-and-repeatable-measurements.md) | Compare elapsed and CPU time |
| [24 — cgroups](../SC07-Resource-Limits-and-Pressure-Monitoring/24-cgroup-resource-limits-cpu-memory-and-oom-events.md), [25 — PSI](../SC07-Resource-Limits-and-Pressure-Monitoring/25-proc-pressure-cpu-memory-io-and-pressure-stall-information.md) | Explain quota and pressure; missing fields are not zero |

Entry check: without copying a definition, explain why load 4 is not 400% CPU, why free RAM 500 MiB does not prove exhaustion, why `df` cannot report disk latency, and why 0.5 CPU quota may coexist with four visible CPUs. Calculate 1 MiB in bytes. Show how to check the immediately preceding command's status. If you cannot, revisit the appropriate lesson. Conceptual work is allowed when live gates fail; live mastery is not awarded.

## 2. Environment, equipment, authorization and safety

Preferred environment is an owner-approved, disposable local Ubuntu LTS Linux VM, ordinary non-root user, private Linux filesystem, console recovery and documented resource envelope. No GPU, cloud account, paid API or additional hardware is required. An admitted private native Linux or WSL 2 environment can support the read-only Tier A portion if scope and safety are established; containers and WSL can report host-like procfs, virtual topology, restricted interfaces or no sysstat. A shared server, production host or public network is not a teaching environment. Use the offline path if there is any ambiguity. Do not switch to root or grant capabilities to resolve missing data.

| Requirement | Typical Linux utility/package family | Check |
|---|---|---|
| Shell and text processing | Bash, awk, grep, coreutils | `bash --version`, `command -v awk`, local manuals |
| Environment and CPU | `uname`, `lscpu` (util-linux), `nproc` (coreutils) | versions, supported topology fields |
| Process/memory | `ps`, `uptime`, `free`, `vmstat` (procps/procps-ng) | `ps --version`, `free --version`, `vmstat --version` |
| Filesystem | `df`, `lsblk`, `findmnt`, `stat` | version/help, admitted filesystem |
| Network | `ip` (iproute2) | `ip -V`; use only `lo` |
| Optional interval collectors | `iostat`, `mpstat` (sysstat) | `-V`, help; do not enable historical service |
| Evidence | `date`, `timeout`, `mktemp`, `sha256sum`, `cmp`, `wc` | local implementation, trusted packages |

Package names vary by distribution. Check executable path with `command -v` and `type -a` privately, package provenance and local help. Only use already approved installations. No installation commands, raw-device access, tracing, GPU queries, service mutations, resource-control writes or external traffic in this lab. `df` on an unresponsive mount can block; use only a verified local, healthy lab filesystem. Never probe arbitrary mounts. `timeout` requests termination; it cannot guarantee immediate exit from uninterruptible kernel wait.

**Admission record (manual, mandatory before commands):** VM/lab owner, authorization scope, environment type, Linux distro/kernel, private local writable root, known CPU/memory/cgroup headroom, hardware/temperature constraints from owner, console recovery, permitted collectors, time window, current workload and privacy restrictions. Record alias identifiers, not personal names in shared evidence. Check `id -u`, `pwd -P`, `df -Pk .`, `df -Pi .`, `free -h` in the approved directory. Non-root only. If available free space is not greater than 64 MiB, inode headroom is insufficient, memory/CPU headroom is unknown, the filesystem is remote, or owner approval is absent, stop live work. Existing owner limits override every teaching cap.

### 2.1 Workload specification and stopping conditions

- One collector group at a time. Ordinary interval collection: one second and three interval reports; `vmstat 1 4` includes a first boot-average report. Optional `iostat -xz 1 3` includes an initial boot-average report (two later intervals); use `-y` only if verified locally and deliberately recording the altered count. `mpstat -P ALL 1 3` provides three interval reports on typical sysstat. Do not run multiple collectors simultaneously.
- Three core reference trials maximum per guided experiment; optional collectors once, only if approved. No intended external traffic; observe loopback only. No synthetic CPU or memory stress. The overhead experiment uses a few bytes of synthetic text and a checksum, not a benchmark. No sustained compute, storage writes or network load.
- Maximum active synthetic input 8 MiB (this lab uses much less); total private evidence at most 8 MiB. Use the provided per-file cap and verify actual bytes; no unbounded logs, recursive scans of other directories, or persistent agents. At most 80 captured command records with at most 32 KiB per stdout/stderr file, leaving headroom for metadata and report. Prefer stricter limits.
- Stop on unexpected errors, permission denial, unexpected device/path, loss of responsiveness, elevated resource pressure, insufficient free blocks/inodes, thermal warning, data exposure, or any budget violation. Do not diagnose by forcing failures. If a collector hangs, use the admitted console/recovery procedure and escalate; do not issue broad signals, restart services or change kernel policies.

### 2.2 Evidence rules

| Label | Meaning in this lab |
|---|---|
| OBSERVED | Actually collected in an admitted lab, with command, time, scope, status and retained evidence |
| DOCUMENTED | Behavior of a tool, not an execution claim |
| ILLUSTRATIVE | Invented output/example explaining a concept |
| SIMULATED | Supplied fictional resource/progress fixture |
| RECORDED | Genuine prior evidence with known provenance, environment and timestamp; otherwise unverified |
| CALCULATED | Arithmetic from identified inputs; record whether inputs observed or simulated |
| ESTIMATED | Planning figure, not a measurement |
| HYPOTHESIS / VERIFIED FINDING | A testable explanation / one supported by independent scoped evidence and discriminating test |
| PENDING / BLOCKED | Absent, restricted or unperformed capability; state reason and next step |

A zero counter delta is an observed zero over that interval, not missing data and not proof of a healthy NIC. Never fabricate a historical measurement. All example outputs in this document are illustrative or simulated. Your actual outputs will differ.

## 3. Measurement design and baseline worksheet

Define the target before looking at values. In this lab it is the approved VM or Linux scope with no target workload running, at a documented time. Do not stop unrelated services to make it idle. Record whether the VM is cold or warmed, other allowed workloads, AC/power state if relevant, visible CPU topology and effective CPU constraints, memory limits, filesystem and interface mapping. Repeat without changing any setting; if the host changes, record a new reference rather than averaging across it.

```text
Reference scope (VM / namespace / cgroup)
    workload condition: no target job
    +--> CPU: entitlement, time accounting, runnable tasks
    +--> memory: available bytes, swap activity, stalls
    +--> filesystem: blocks and inodes
    |    +--> mapped block layer: IOPS, latency, queue
    +--> loopback: cumulative RX/TX bytes and errors
          | timestamps, status, versions, actual intervals
          v
    raw private observations -> validation -> sanitized baseline -> replay
```

| Metric | Unit and type | Source/scope | Interpretation |
|---|---|---|---|
| Load average | dimensionless smoothed task count | `uptime`, visible kernel | Runnable and some uninterruptible work; not percent CPU |
| CPU busy | % of accounted interval | `/proc/stat`, `vmstat`, `mpstat` visible CPUs | Define excluded time categories; not application throughput |
| `r`, `b` | tasks, snapshots | `vmstat` | Runnable/blocked demand; not a full timeline |
| Available RAM | bytes, gauge | `free -b` / meminfo | Estimate of usable memory without swapping; not cgroup entitlement |
| Swap used | bytes, gauge | `free -b` | Occupancy; does not show current traffic |
| `si`, `so` | rate; confirm local unit (normally KiB/s) | `vmstat` | Swap in/out activity, not proof of thrashing |
| `bi`, `bo` | block I/O rate; verify local units | `vmstat` | Aggregated activity, not per-device latency |
| Available filesystem blocks | 1 KiB blocks in GNU `df -Pk` | containing filesystem | Available to unprivileged use; reservations matter |
| Inodes used/free | counts | GNU `df -Pi` | Independent of byte capacity; dynamic inode filesystems vary |
| `r/s`, `w/s` | operations/s | `iostat` selected visible block device | Completed requests at block layer, not app records |
| `r_await`, `w_await` | ms, interval mean | `iostat` | Queue plus service time, not CPU iowait |
| `aqu-sz`, `%util` | mean outstanding requests; device busy time % | `iostat` | Parallel storage may be busy without saturation |
| RX/TX bytes, errors, drops | cumulative counters | `ip -s link show lo`, sysfs | Interface/namespace scope; not payload goodput |
| PSI some/full | averaged stall time %, total μs | procfs or mapped cgroup | Stall time, not resource utilization; system CPU full not meaningful |

For every sample retain start/end UTC, actual monotonic interval where used, sample count, unit, denominator, source scope, tool/version, workload condition and status. Record exact command and return status even when it fails. Keep time boundaries separate: adjacent sequential collectors are not simultaneous. No assumption that values at identical displayed seconds represent the same interval.

## 4. Guided activity A — Set up and record inventory

Use a dedicated ordinary-user Bash shell in the manually admitted private Linux lab root. Review the whole block before running. It creates only a new private directory and capped output files; no root, network traffic or changes to OS settings. Exit this dedicated shell on failure, not a login shell holding other work. The `capture` helper stores exact shell-quoted arguments, start/end UTC, stdout, stderr and numeric command status separately. `timeout` limits a command to a five-second TERM request. The output cap is a child-only Bash file-size limit, not a host change. A failed capture means stop that activity, review privately, then decide if offline alternative is necessary. Expected failures must be explicitly labeled; no retry loop. The helper does not start background collectors.

```bash
# Run only after manual admission, from approved private local lab root.
if [ "$(id -u)" -eq 0 ]; then printf 'Refusing root lab\n' >&2; exit 1; fi
set +e
umask 077
export LC_ALL=C TZ=UTC
unset POSIXLY_CORRECT
for tool in date timeout mktemp mkdir awk grep sha256sum cmp wc sleep; do
  command -v "$tool" >/dev/null || { printf 'Missing %s\n' "$tool" >&2; exit 1; }
done
LAB=$(mktemp -d "$PWD/linux05-baseline.XXXXXXXX") || exit 1
cd -- "$LAB" || exit 1
mkdir raw || exit 1
printf 'Private evidence directory: %s\n' "$(pwd -P)"
printf 'UTC\tlabel\tstatus\n' > command-status.tsv
CAP_COUNT=0
capture() {
  local label=$1 start end rc
  shift
  [[ $label =~ ^[a-zA-Z0-9_-]+$ && $# -gt 0 ]] || return 2
  [ "$CAP_COUNT" -lt 80 ] || return 2
  [ ! -e "raw/$label.out" ] && [ ! -e "raw/$label.err" ] &&
    [ ! -e "raw/$label.meta" ] || return 2
  CAP_COUNT=$((CAP_COUNT+1))
  start=$(date -u +%FT%TZ) || return 2
  { printf 'start=%s\ncommand=' "$start"; printf '%q ' "$@"; printf '\n'; } > "raw/$label.meta" || return 2
  if (ulimit -f 32 || exit 125; timeout 5s "$@") > "raw/$label.out" 2> "raw/$label.err"; then rc=0; else rc=$?; fi
  end=$(date -u +%FT%TZ) || return 2
  printf 'end=%s\nstatus=%s\n' "$end" "$rc" >> "raw/$label.meta" || return 2
  printf '%s\t%s\t%s\n' "$start" "$label" "$rc" >> command-status.tsv || return 2
  return "$rc"
}
# Inventory one at a time. Stop on failure; do not use sudo.
capture kernel uname -srmo &&
capture topology lscpu &&
capture nproc nproc &&
capture nproc-all nproc --all &&
capture affinity grep '^Cpus_allowed_list:' /proc/$$/status &&
capture own-process ps -p "$$" -o pid,ppid,stat,comm &&
capture block-inventory lsblk -o NAME,TYPE,SIZE,RO &&
capture mount findmnt -n -o SOURCE,FSTYPE -T . || printf 'Inventory incomplete: review and stop live sequence\n' >&2
```

Review status table before continuing, and inspect only the selected private evidence files. The logical CPUs from `lscpu` describe presented topology; `nproc` reflects its version-dependent available processing-unit calculation and may honor OpenMP variables/quotas. Record if those variables affect it without dumping the environment. Affinity and cgroup quota are different constraints. `ps -p "$$"` selects the dedicated shell only; `STAT` is a point-in-time state. `lsblk` is read-only inventory of visible block devices; use selected columns, not serials or UUIDs. `findmnt -T .` identifies the containing mount; overlay/virtual storage can conceal the physical disk. Never assume a visible block device backs the workspace. When mapping is unknown, mark device-specific claims blocked.

For cgroup awareness inspect `cat /proc/self/cgroup` and `findmnt -t cgroup2` in the approved scope, using capture if appropriate; apply lesson 24's namespace-aware mapping to find the exact workload cgroup and readable parent limits. Record `cpu.max`, `memory.max`, `memory.current` only when paths are verified; read-only, no writes. Do not assume `/sys/fs/cgroup` root is the relevant group. On cgroup v1 use previously learned version-specific mapping or mark unknown. If the actual effective capacity is unknown, do not normalize host CPU against guessed quota. The lab still requires manual owner-known headroom for live admission.

Record tool versions in private files using `capture ver-free free --version`, `capture ver-vmstat vmstat --version`, `capture ver-uptime uptime --version`, `capture ver-df df --version`, `capture ver-lscpu lscpu --version`, `capture ver-nproc nproc --version`, `capture ver-lsblk lsblk --version`, `capture ver-findmnt findmnt --version`, `capture ver-ps ps --version`, `capture ver-ip ip -V` one at a time; check local syntax first. For optional sysstat use `iostat -V`, `mpstat -V`; absence is explicit. Record scope alias and versions in report metadata. Version help and unsupported options may return nonzero; do not conceal this. Do not capture all environment variables or full process arguments.

**Checkpoint:** inventory record is complete or explicitly blocked, no background process was started, file count/evidence size within cap, no real identifiers in publishable fields. Predict which readings should fluctuate even without your target job.

## 5. Guided activity B — Three bounded reference trials

Use the same shell, workspace and helper. Check current free capacity and owner limits before each trial. Execute one trial at a time (no automatic repetition). The trial number must be 1, 2 or 3. Inspect statuses and record any background activity before the next trial. The function stops on the first nonzero capture, so failed and later unperformed metrics must receive explicit statuses. A missing `ip` or unsupported interface is a blocked observation, not zero traffic. Continue only separately approved remaining read-only observations after documenting failure. Never relax access controls.

```bash
collect_trial() {
  local k=$1
  [[ $k =~ ^[123]$ ]] || return 2
  capture "t${k}-free" free -b || return
  capture "t${k}-blocks" df -Pk . || return
  capture "t${k}-inodes" df -Pi . || return
  capture "t${k}-lo" ip -s link show lo || return
  capture "t${k}-uptime" uptime || return
  capture "t${k}-vmstat" vmstat 1 4 || return
}
# Guided first trial; later invoke collect_trial 2 and 3 manually
# after checking capacity, status, comparability and responsiveness.
collect_trial 1
```

Read the `raw/t1-vmstat.out` header. In typical procps `vmstat 1 4`, the first data row gives boot-average rate and CPU fields, while the process and memory gauges reflect a current snapshot; the next three data rows are interval observations. Do not average the first rate row with the three later rates. Use the installed header and manual; do not hard-code positions across versions. `wa` is accounted CPU iowait, not a measure of storage device latency. `st` (if exposed) is steal time. A high load with low CPU busy can reflect blocked work or a scope mismatch. Reuse lesson 37 for diagnosis later, not as proof of an actual incident here.

**ILLUSTRATIVE selected vmstat fields (not actual command output):**

| row | r | b | us % | sy % | id % | wa % | st % |
|---|---:|---:|---:|---:|---:|---:|---:|
| Initial (rate fields since boot) | 1 | 0 | 20 | 5 | 72 | 2 | 1 |
| Interval 1 | 1 | 0 | 5 | 3 | 91 | 1 | 0 |
| Interval 2 | 2 | 0 | 7 | 3 | 89 | 1 | 0 |
| Interval 3 | 1 | 0 | 6 | 3 | 90 | 1 | 0 |

If these local tool columns account for all executing categories through `us` and `sy`, the three executing shares are 8%, 10%, 9%, giving mean 9%. Initial 25% is not a fourth interval. `r` and `b` are snapshots even in the initial row. Your actual version may expose additional fields; do not force this formula on a different header.

`free -b` outputs bytes; compare the `available` column with `MemAvailable` from `/proc/meminfo` (reported `kB` conventionally KiB). `used` semantics vary by procps version. Swap used is not swap rate; compare subsequent `si`/`so`. For filesystem bytes multiply `df -Pk` available blocks by 1024. For inodes read `df -Pi` separately; filesystems with no fixed inode table may expose unavailable or special values. Keep `Use%` and `IUse%` distinct; reserved blocks can alter denominator. No storage filling, cache clearing or deletion.

For each trial record load, available RAM, swap used, available blocks and inodes, loopback counters, three `vmstat` interval values and relevant background activity. Keep the boot-average row as raw evidence but exclude from interval statistics. Do not treat the three trial start times as an exact common cadence. If a trial is incomplete, label it partial and do not mix its results with complete trials without documenting which fields are valid.

### 5.1 Optional disk and per-logical-CPU observations

Only after admission and verifying installed version, run separately, not during the core trial. `iostat -xz 1 3` shows extended active-device statistics; `-z` may hide idle devices, so missing row is not a zero. In the private VM only, map the relevant device to the lab filesystem; if impossible, report device attribution unknown. First report usually boot-average, then two interval reports. Do not add logical and underlying device rows as if independent traffic. `mpstat -P ALL 1 3` reports each visible logical CPU; do not interpret logical CPU count as physical cores or equal throughput. Restrict optional per-CPU collection if topology is large or disclosure is not authorized. Each command has bounded time and output. Do not install sysstat simply to satisfy this optional branch.

```bash
# Execute individual optional lines only when approved and available.
capture disk-interval iostat -xz 1 3
# Review before proceeding to next command.
capture cpu-interval mpstat -P ALL 1 3
```

If iostat is unavailable, use the simulated disk example in §9, or read only the mapped, authorized `/proc/diskstats` entry under lesson 15's accounting rules. Diskstats fields are cumulative, sectors conventionally 512-byte accounting units, not physical sector size; do not attempt a device mapping by guessing names. If no device attribution, the live disk I/O field is blocked. The `df` and `vmstat` readings remain separate. If mpstat is unavailable, aggregate CPU intervals still support the core task; per-core live evidence remains pending. No missing metric becomes zero.

### 5.2 Optional resource pressure and memory accounting

Read only already accessible interfaces, one at a time: `capture psi-cpu cat /proc/pressure/cpu`, `capture psi-memory cat /proc/pressure/memory`, `capture psi-io cat /proc/pressure/io`; `capture meminfo grep -E '^(MemTotal|MemAvailable|MemFree|SwapTotal|SwapFree):' /proc/meminfo`. Unsupported files → blocked, no writes. Record `some` and applicable `full` average windows and totals; system CPU full is undefined and may be reported as zero for compatibility. `some` is a fraction of time when at least one task stalls due to the resource; `full` measures all non-idle tasks simultaneously stalled where meaningful. Host PSI and cgroup PSI are different scopes. A single `avg10` is not the precise arithmetic stall fraction of your custom interval. No pressure is induced.

## 6. Guided activity C — Independent counter-rate measurement

Use two bounded snapshots of the same boot, namespace, interface and CPU set. Do not suspend/reboot or change topology during this measurement. `/proc/uptime` first field is elapsed seconds since boot including suspend, useful as a coarse elapsed clock on this Linux system; not UTC or a high-resolution benchmark timer. Reject changes in identity, namespace, boot, clock discontinuity or excessive read-window uncertainty. For a 2-second nominal delay, take actual elapsed time between observations, not the literal `sleep` argument. The snapshot records a before/after uptime bracket, the loopback interface index, rx/tx bytes and aggregate CPU counters. These reads are sequential, not atomic. Midpoint approximates sampling time; record bracket width, reject if either width exceeds 0.05 s or the elapsed difference is not positive. If permissions or fields are missing, do not force access. Zero traffic is valid. No ping or external request is needed.

```bash
# Same admitted shell, helper and private directory. Inspect each status.
# awk reads only aggregate CPU counters, not other process data.
snapshot() {
  local k=$1
  [[ $k =~ ^[12]$ ]] || return 2
  capture "s${k}-before" cat /proc/uptime || return
  capture "s${k}-index" cat /sys/class/net/lo/ifindex || return
  capture "s${k}-rx" cat /sys/class/net/lo/statistics/rx_bytes || return
  capture "s${k}-tx" cat /sys/class/net/lo/statistics/tx_bytes || return
  capture "s${k}-cpu" awk '$1=="cpu" {print; found=1; exit} END {if(!found) exit 1}' /proc/stat || return
  capture "s${k}-after" cat /proc/uptime || return
}
if snapshot 1 && sleep 2 && snapshot 2; then
  printf 'Raw snapshots collected; validate identity, bracket and counters before calculating\n'
else
  printf 'Counter observations incomplete; mark blocked\n' >&2
fi
```

The exact labels are retained in `raw/` along with their own command metadata. Compare interface indices and check no reset/recreation or scope change occurred; a matching index alone does not prove continuity. Check same boot and admitted namespace using the owner record; if needed compare privately held boot ID / network namespace identity without publishing raw identifiers. Confirm both samples' counters are valid unsigned decimal values and the second is not smaller. If negative delta, wrap/reset or changed scope suspected, reject and explain rather than calculate negative traffic or guess a wrap correction. Do not add RX and TX as unique payload on loopback: a byte may be counted in both directions.

### 6.1 Worked network arithmetic (ILLUSTRATIVE)

Assume first bracket 120.00–120.02 s and second bracket 122.00–122.02 s. Midpoints 120.01 and 122.01, elapsed 2.00 s; each width 0.02 s. If RX bytes increased from 20,000,000 to 32,500,000, delta = 12,500,000 bytes. Rate = 12,500,000 / 2 = 6,250,000 B/s. Multiply by 8 to get 50,000,000 bit/s = 50 Mbit/s (decimal). With bracket endpoints, feasible elapsed range is 1.98–2.02 s (ignoring clock quantization); corresponding rate roughly 49.50–50.51 Mbit/s. This is a measurement uncertainty example, not observed traffic, link capacity, or application goodput. Actual loopback may be quiet: a valid 0 delta over 2 s gives 0 B/s. Recalculate using your own numbers; record brackets, units and reset check.

### 6.2 Worked CPU arithmetic (ILLUSTRATIVE)

`/proc/stat` aggregate `cpu` fields in order: user, nice, system, idle, iowait, irq, softirq, steal, guest, guest_nice (where available). User and nice already include guest accounting, so do not add guest fields a second time. For this lab define busy = user + nice + system + irq + softirq, excluding idle, iowait and steal. Total = sum of the first eight counters; this is a chosen convention for executing time share, not universally identical to other tools. Kernel iowait can be unreliable and may decrease in some cases. If any relevant delta is negative or fields absent, invalidate this simple comparison and record why.

| Counter | Sample 1 | Sample 2 | Delta |
|---|---:|---:|---:|
| user | 1000 | 1500 | 500 |
| nice | 0 | 0 | 0 |
| system | 200 | 400 | 200 |
| idle | 5000 | 5200 | 200 |
| iowait | 20 | 50 | 30 |
| irq | 10 | 30 | 20 |
| softirq | 20 | 50 | 30 |
| steal | 10 | 30 | 20 |
| guest (already included) | 10 | 20 | excluded |
| guest_nice (already included) | 0 | 0 | excluded |

Busy delta = 500+0+200+20+30 = 750 ticks; total delta = 1,000 ticks. Busy share = 75%. This is an illustrative accounting ratio, not 75% of quota or proof of bottleneck. No assumed tick frequency is required for the ratio; conversion to CPU seconds needs the correct USER_HZ. For `vmstat`, calculate a separate consistent definition using visible columns; if IRQ categories are folded into system or guest display differs, document instead of equating unlike series.

## 7. Guided activity D — Repeatability and observer overhead

Take the other two core trials using `collect_trial 2`, `collect_trial 3` manually, with unchanged scope, no target workload, identical core commands and cadence. Keep optional collectors separate. Calculate one per-trial mean busy share using only valid interval rows and a declared definition, then median and range of the three comparable trial summaries. Report sample count, time windows, interruptions, changes in background demand or power state. Do not call three samples production p95. If only two valid trials exist, record partial completion; do not invent a third.

ILLUSTRATIVE: trial summaries 8%, 11%, 9%; sorted 8,9,11 → median 9%, range 3 percentage points (not 3% relative). Mean = 28/3 ≈ 9.33%. A larger observed spread prompts more careful future sampling, not arbitrary health thresholds.

Observer overhead: use a small checksum task whose output is deterministic. Compare an uninstrumented wrapper with the same checksum plus one synchronous memory collection. Time the whole wrapper (not just checksum). This measures the end-to-end cost of including a collector; it does not isolate concurrent interference or prove monitoring is free. The tiny task's startup and timer resolution may dominate. No background collector, no additional workloads, no stress. Both wrappers produce the same checksum; the extra observation is saved separately. Run once per arm after a warm-up, alternate order in independent exercise, keep workload and cache condition comparable; if either fails, do not compute overhead. Use the same shell, verify file absent before creating it, retain evidence. The `time` reserved word prints timing to stderr; separate command output and diagnostic/timing text. This section uses direct bounded trusted commands, not the helper, to make measurement scope explicit. Record UTC and exit status for each; all files tiny and owned.

```bash
# In new private lab directory, only once, after admission.
if [ -e tiny.txt ] || [ -L tiny.txt ] || [ -e overhead-off.out ] || [ -e overhead-on.out ]; then
  printf 'Unexpected fixture/output exists: stop\n' >&2
else
  printf 'synthetic baseline fixture\n' > tiny.txt || exit 1
  sha256sum tiny.txt > tiny.sha256 || exit 1
  sha256sum -c tiny.sha256 || exit 1
  # One small warm-up; no deliberate cold cache.
  sha256sum tiny.txt >/dev/null || exit 1
  date -u +%FT%TZ > overhead-off.start
  if { time -p timeout 5s sha256sum tiny.txt > overhead-off.out; } 2> overhead-off.time; then a=0; else a=$?; fi
  date -u +%FT%TZ > overhead-off.end
  printf '%s\n' "$a" > overhead-off.status
  date -u +%FT%TZ > overhead-on.start
  if { time -p {
    if timeout 5s free -b > overhead-memory.out; then m=0; else m=$?; fi
    printf '%s\n' "$m" > overhead-memory.status
    [ "$m" -eq 0 ] && timeout 5s sha256sum tiny.txt > overhead-on.out
  }; } 2> overhead-on.time; then b=0; else b=$?; fi
  date -u +%FT%TZ > overhead-on.end
  printf '%s\n' "$b" > overhead-on.status
  if [ "$a" -eq 0 ] && [ "$b" -eq 0 ] &&
     cmp -s overhead-off.out overhead-on.out && cmp -s overhead-off.out tiny.sha256 && sha256sum -c tiny.sha256; then
    printf 'Same checksum output; compare wrapper times only\n'
  else
    printf 'Incomplete or incorrect output: no valid overhead comparison\n' >&2
  fi
fi
```

Record exact command boundaries: the first is `timeout 5s sha256sum tiny.txt`; second includes `timeout 5s free -b` followed by the same checksum. The extra `overhead-memory.status` records the actual `free` status. The second wrapper returns nonzero if collection fails, or the checksum status if it runs. The extra status-write is part of measured wrapper overhead. The off/on wrapper status and checksum validation are mandatory. Do not interpret zero rounded real time as zero overhead; if off elapsed = 0 at display resolution, percentage overhead undefined. Example (ILLUSTRATIVE): off 0.020 s, on 0.030 s → difference 0.010 s, relative overhead 50% for this wrapper only; noise may exceed effect. A negative difference can arise from variability; not proof of beneficial monitoring. Use repeatable larger time windows only within approved caps in future labs, never increase workload to force a visible effect here. Compare user/sys times only for the same measurement scope. If a timeout occurs, stop, verify command exit and no residual process via private shell/owner; no broad kill.

## 8. Guided activity E — Build a sanitized baseline report

Reuse Module 03's structured data and reproducibility practices. Raw output can contain machine details, device names or identifiers. Never publish full `lscpu`, hostname, UUID, MAC/IP addresses, usernames, boot ID, cgroup path, process command line or private filesystem path. Use aliases such as `vm-A`, `filesystem-A`, `loopback-A`; retain mapping privately. Do not share raw evidence or put it in the curriculum directory. A sanitized report is not the raw observation; preserve the provenance mapping privately.

### 8.1 Required evidence files (inside your private lab directory)

| Artifact | Required content |
|---|---|
| `admission.txt` | environment, owner authorization, resource limits, local mount and scope (private) |
| `baseline-context.txt` | target workload absent, UTC window, scope aliases, CPU entitlement/unknown, versions, cadence, cache/background conditions |
| `raw/` and `command-status.tsv` | exact command/arguments, stdout, stderr, timestamps and each status |
| `baseline.tsv` | normalized, sanitized metrics as specified below |
| `interpretation.md` | comparison, calculations, independent corroboration, limits and hypotheses |
| `overhead-off.*`, `overhead-on.*`, `overhead-memory.out`, `overhead-memory.status` | paired workflow measurements and correctness evidence or pending note |
| `replay.md` | precise lab admission, order, versions, commands and validation steps |
| `manifest.sha256` | hashes for selected raw observations, metadata and final report |
| `cleanup.txt` | verification/retention plan, no remaining workers, actual cleanup result |

### 8.2 TSV schema (proposed implementation)

One row per metric/sample summary; no tabs/newlines inside fields, no missing column; use UTF-8 text, decimal dot, no thousands separators. Header exactly as below. Use aliases, not raw identifiers. `status` is `OK`, `PENDING` or `BLOCKED`; evidence is `OBSERVED`, `SIMULATED`, `CALCULATED`, or `RECORDED` (only known provenance). For calculated rows `basis` must identify observed/simulated inputs. For unavailable rows evidence label `PENDING` or `BLOCKED`, value `NA`, and reason in basis. `samples` is count of source observations (e.g. 2 for counter-pair; not number of seconds); zero for unavailable. `window_s` is actual positive interval for rates, or `NA` for gauges/load/boot-averages or unknown/unavailable. `denominator` explicitly names bytes/sec, total ticks, total memory, or `none` for gauges. Use `NA` not a numeric zero for missing values. UTC can be a trial start timestamp (time window bounds retained in raw metadata). `tool_version` must be recorded, or `NA` for unavailable/simulated. `raw_ref` is a safe private evidence alias such as `t1-free` or `fixture-A`, not absolute path. Every live required category needs own row or explicit blocked status; do not use one simulated row to cover live metric.

The following is an **ILLUSTRATIVE schema example with SIMULATED values**, not actual output. It shows 5,000 MiB available = 5,242,880,000 bytes; one network sample, one calculated rate, one blocked device reading. A full submission has all core metric families and trial IDs in the metric or basis.

```text
utc\tscope\tmetric\tvalue\tunit\twindow_s\tsamples\tdenominator\ttool_version\tstatus\tevidence\tbasis\traw_ref
```

Use the ASCII header `basis` and actual tab separators. Copy the header with the following printf. Write your own rows using exact numeric values, not these illustrative examples as live observations.

```bash
# Create only if absent; do not overwrite an existing report.
( set -o noclobber
  printf 'utc\tscope\tmetric\tvalue\tunit\twindow_s\tsamples\tdenominator\ttool_version\tstatus\tevidence\tbasis\traw_ref\n' > baseline.tsv
)
# Add rows using printf with 13 tab-separated fields; use actual evidence.
# Example only, append to a separate offline demonstration file, not live baseline.tsv:
# printf '%s\t%s\t%s\t%s\t%s\t%s\t%s\t%s\t%s\t%s\t%s\t%s\t%s\n' \
#   2026-01-01T00:00:00Z vm-A memory_available 5242880000 B NA 1 none NA OK SIMULATED fixture-A fixture-A
```

### 8.3 Validate format independently

The following offline AWK validator checks header, field count, simple UTC shape (not full calendar validity), required nonempty fields, numeric values, sample counts and status/evidence consistency. It also rejects duplicate `(utc,scope,metric)` keys; distinct trials at the same second should use distinct metric identifiers or a more precise supported timestamp policy. This is a teaching schema, not a complete audit: it cannot verify clock validity, scope, tool semantics, real evidence, sample count meaning or honesty. Manual reconciliation with raw evidence is mandatory. If no AWK is available, use the previously learned Module 03 approach and record blocked automated validation.

```awk
BEGIN { FS="\t"; bad=0; rows=0 }
NR==1 {
  if ($0 != "utc\tscope\tmetric\tvalue\tunit\twindow_s\tsamples\tdenominator\ttool_version\tstatus\tevidence\tbasis\traw_ref") bad=1
  next
}
{
  rows++
  if (NF!=13) { bad=1; next }
  for(i=1;i<=NF;i++) if($i=="" || $i ~ /\r/) bad=1
  if ($1 !~ /^[0-9][0-9][0-9][0-9]-[0-9][0-9]-[0-9][0-9]T[0-9][0-9]:[0-9][0-9]:[0-9][0-9]Z$/) bad=1
  if ($7 !~ /^[0-9]+$/) bad=1
  if ($6!="NA" && ($6 !~ /^[0-9]+([.][0-9]+)?$/ || $6+0<=0)) bad=1
  key=$1 SUBSEP $2 SUBSEP $3
  if (seen[key]++) bad=1
  if ($10=="OK") {
    if ($4 !~ /^[0-9]+([.][0-9]+)?$/ || $7+0<1) bad=1
    if ($11 !~ /^(OBSERVED|SIMULATED|CALCULATED|RECORDED)$/) bad=1
    if ($11=="OBSERVED" && $9=="NA") bad=1
  } else if ($10=="PENDING" || $10=="BLOCKED") {
    if ($4!="NA" || $7+0!=0 || $6!="NA" || $11!=$10 || $12=="NA") bad=1
  } else bad=1
}
END {
  if (NR<2 || rows<1 || bad) { print "INVALID"; exit 1 }
  print "FORMAT_OK rows=" rows
}
```

Save only the AWK block as `validate-baseline.awk` inside your private directory (do not modify existing files); run `awk -f validate-baseline.awk baseline.tsv` and record exit status. 0 means schema checks passed, not successful measurement; 1 is invalid. AWK runtime errors can have other nonzero statuses. Test a separate copy with one missing field, one negative counter-derived rate and one blocked value incorrectly set to zero. Expect rejection; preserve original. Do not feed unknown large files to this helper. Ensure actual file sizes and total evidence stay within budget. Manual checks: require every mandatory category, compare raw headers/units, reconstruct sample counts, validate scope mapping and counter monotonicity, validate statuses and UTC dates, check exactly three comparable trials or report partial, and ensure no sensitive data. Numeric syntax accepts nonnegative decimal values only; this lab's selected normalized metrics are nonnegative, and negative deltas are invalid.

### 8.4 Manifest and independent review

After finalizing raw observations, review exact filenames in the private directory. Create a manifest using only explicit known paths: e.g. `sha256sum raw/t1-free.out raw/t1-free.err raw/t1-free.meta command-status.tsv baseline.tsv baseline-context.txt > manifest.sha256` (only when all listed files exist, and the manifest is absent). Extend the explicit input list to cover all retained evidence and report, including validator, inventory, other trials, counter snapshots, overhead files and interpretation. Do not include the manifest in itself or change covered files afterward. Check with `sha256sum -c manifest.sha256`, capture status; a hash verifies bytes against the manifest, not provenance or correctness. A peer should recompute one rate from original counters and one capacity calculation without relying on your normalized values, verify exact scope and raw status, compare recomputed values, then rerun validation. Replay can yield different observations; reproducibility means same procedure, interpretation and controls, not identical live counters. Hashes of separately captured live measurements will differ. Keep manifest and evidence private; sanitize a copy for publication and make a separate manifest for it.

## 9. Offline path and guided calculations — no live environment required

Use this path if admission fails or a tool/device cannot be observed. It develops analytical skill, not live operating competency. The following original Fixture A is SIMULATED. Copy it exactly to a private analysis record if needed; no actual GPU or network recording was supplied. Each row represents a 1-second observation of the same fictional VM with 4 entitled logical CPUs, 8 GiB RAM and a single approved disk. Busy CPU excludes idle and iowait, normalized to the four CPUs. Queue and await are illustrative averages; progress is completed synthetic records/s. These are independent teaching scenarios, not a single consecutive incident.

| scenario | CPU busy % | max single-core busy % | run queue r | blocked b | avail MiB | swap in/out KiB/s | disk IOPS | await ms | disk queue | progress records/s |
|---|---:|---:|---:|---:|---:|---|---:|---:|---:|---:|
| A-baseline | 25 | 40 | 1 | 0 | 5000 | 0/0 | 100 | 2 | 0.2 | 100 |
| A-serial | 26 | 100 | 1 | 0 | 4980 | 0/0 | 100 | 2 | 0.2 | 45 |
| A-io | 12 | 25 | 1 | 5 | 4980 | 0/0 | 200 | 25 | 5.0 | 30 |
| A-memory | 55 | 80 | 3 | 2 | 150 | 4096/2048 | 400 | 8 | 3.2 | 20 |

Guided: reference available memory 5000 / 8192 ×100 ≈61.04%. Reference CPU busy 25% of four equally accounted logical CPUs ≈1 CPU equivalent of time, not exactly one physical core. Queue estimate 100 × 0.002 s = 0.2 requests assuming stable compatible averages. A-serial has similar aggregate CPU but one busy core; serial work is a hypothesis. A-io 200 × 0.025=5; blocked tasks and latency justify storage investigation, not a verified disk defect. A-memory has low available memory, active swap and low progress, suggesting pressure; no proof of a leak. `df` capacity is absent in Fixture A, not 0. The roadmap's separate fictional interface delta is 12,500,000 bytes over 2 seconds = 50 Mbit/s. No network bottleneck conclusion without known link capacity, latency/errors and progress.

Additional ILLUSTRATIVE capacity fixture (not part of original A): GNU `df -Pk` total 2,000,000, used 1,200,000, available 700,000 1K blocks. Available = 716,800,000 B = 683.59375 MiB. Used plus available is less than total because of 100,000 reserved/unavailable blocks in this simplified example. User-visible usage denominator used+available = 1,900,000; 1,200,000 /1,900,000 ×100 ≈63.16%, displayed integer may round up. Inodes total 100,000, used 25,000, free 75,000: 25% used. Filesystem bytes and inode ratios are independent. Do not claim capacity is I/O speed.

Additional ILLUSTRATIVE pressure: total memory `some` rises by 300,000 μs in 10 s → 0.3 s /10 s ×100 = 3% interval stall fraction, distinct from `avg10`. Swap 1 GiB occupied with 0/0 KiB/s now is not active swap thrashing. An optional collector missing means its live metric is BLOCKED, while these arithmetic exercises are CALCULATED from SIMULATED/ILLUSTRATIVE inputs. Never merge them into one observed baseline.

## 10. Troubleshooting, engineering trade-offs and stopping

| Symptom | First safe response | Incorrect conclusion/action |
|---|---|---|
| `command not found` | check path, approved package and versions; fallback | install random scripts or sudo |
| `Permission denied` | record status and scope; stop that observation | disable restriction |
| `vmstat` first row much larger | label boot average, compare interval rows | average all rows |
| `df` returns unknown inode values | check filesystem semantics, mark unsupported | assume zero free inodes |
| No `iostat` device row | `-z` may suppress idle, verify mapping | assume disk idle or broken |
| RX/TX counter decreases | reject pair, check reset/interface scope | negative throughput or silent wrap correction |
| Host CPU quiet, cgroup limited | inspect authorized effective quota and scope | conclude workload has spare CPUs |
| Low free RAM, high available | compare pressure and swap rates | clear page cache |
| High CPU or I/O pressure | stop test if unexpected, preserve evidence, escalate | run stress to confirm |
| Monitoring output differs between trials | inspect timestamps, workload, scope and versions | choose most favorable trial |
| Report hash mismatch | investigate which bytes changed, retain original | regenerate manifest to hide mismatch |
| Timing too coarse | record limitation | claim zero overhead |

A data engineer reuses this baseline before ETL; a backend engineer before testing request performance; SRE/platform engineers compare scoped capacity and saturation; an ML engineer distinguishes host data-path constraints before attributing idle GPUs to a model; a cloud engineer avoids paying for unjustified larger instances. More frequent monitoring may improve temporal resolution but costs CPU, file writes and storage retention. Tiny local observations are cheap yet cannot capture long-lived bursts. A short baseline is a reference, not a capacity-planning forecast, SLA, hardware test or verified root cause. A CPU upgrade can be irrelevant when storage or a remote dependency limits progress. Keep unknowns explicit and propose a controlled next test in Lab 02 rather than change production configuration.

## 11. Independent exercises — attempt without solutions

Do not copy the guided answers. Produce your own evidence, calculations and explanations. If live admission is blocked, complete the analytical branches and record practical gaps. Use only a newly admitted private lab workspace for independent live replay, not a continuation that exceeds the three-trial cap. No extra load, no new services and no external traffic.

1. Draw your actual or fictional resource/namespace path from shell to filesystem and loopback. Explain the difference between `nproc`, online CPUs, affinity and a hypothetical `cpu.max` of `150000 100000`. Which denominator is appropriate for each metric? State unknown hierarchy limits.
2. Independent baseline replay: in a fresh authorized scope, perform three identical bounded trials with the core collectors; calculate median/range of a selected interval metric, exclude boot averages, and explain any unmatched condition. Record actual statuses; a blocked environment is not a pass.
3. Counter challenge (SIMULATED): first RX 9,100,000 B, second 10,900,000 B, elapsed 1.8 s. Calculate bytes/s, bit/s and Mbit/s; then explain what to do if a later counter is 100 bytes after interface recreation. Provide numerator, denominator and scope.
4. Capacity challenge (SIMULATED): 1,000,000 blocks of 1 KiB, 500,000 used, 450,000 available; 20,000 total inodes, 19,000 used. Calculate available MiB and inode usage. Explain why byte availability does not remove inode concern; propose read-only checks without generating files.
5. Compare fictional per-logical-CPU busy values 92%, 8%, 6%, 6% with aggregate and task progress unknown. Develop two competing hypotheses and evidence needed to distinguish them. No conclusion from one interval.
6. Repeat the tiny observer-overhead experiment with arm order reversed, warm-up matched and exact output checks. Calculate elapsed difference and explain timer uncertainty. If no admission, compare two fictional wrappers 0.04 s and 0.06 s and specify why they are not measurements.
7. Format and independently validate a sanitized TSV using your own data. Test malformed input, duplicate keys, missing values and unsupported status. Demonstrate preserved original hashes; identify a schema-valid but semantically wrong row and explain how manual review rejects it.
8. Analyze a new fictional 4-CPU VM with load 6, busy 14%, `b=4`, available 2 GiB, no swap traffic, unknown disk mapping and no PSI. Build two hypotheses, identify missing evidence, and outline a safe read-only investigation. Do not induce blocked I/O.

Technical reasoning: Why do sequential collector windows matter? When would a recorded interface byte rate be uninformative about application goodput? How could a cgroup quota hide host-level contention? What exactly does `FORMAT_OK` prove? What evidence would demonstrate that a future workload has improved without reducing correctness? Answer aloud without assistance, then use your notes to remediate gaps.

## 12. Evidence submission, acceptance and cleanup

### 12.1 Deliverable acceptance (proposed lesson-specific rubric)

| Gate | Required evidence and independent check |
|---|---|
| Authorization and safety (veto) | admitted non-root scope, local filesystem, owner limits, no unrelated process/device data, no prohibited activity |
| Inventory and scope | CPU topology and entitlement/unknown, own PID, filesystem and loopback mapping, environment and versions |
| Core observation | timestamped memory, CPU, load, filesystem bytes/inodes, network and process readings or explicit blocked fields; raw stdout/stderr/status |
| Interval discipline | boot-average excluded from interval calculations; three comparable trials or partial; actual elapsed and scope |
| Rate calculation | independently recomputed from valid pair, reset/identity checks, units, uncertainty and denominator |
| Disk/PSI/per-core optional | scoped readings and correct semantics, or labeled simulated/blocked fallback; no fabricated zero |
| Baseline variability and overhead | median/range, matched task output, wrapper times and uncertainty or documented block |
| Structured output | all required categories, valid schema, explicit status, raw provenance, no private identifiers in sanitized copy |
| Reproducibility | manifests pass, replay instructions usable by peer, independent calculations reconcile |
| Diagnostic reasoning | at least two hypotheses with discriminating tests; no unsupported cause or health assertion |
| Recovery and cleanup (veto) | no background collectors remain, owner resources restored, evidence retained or safely disposed |
| Independent mastery | fresh independent calculations and replay, defend metric definitions and limitations without a supplied answer |

Design-level learning content is not a learner pass. For this proposed acceptance mechanism all applicable mandatory gates must be evidenced; optional absent tools are explicitly pending. Safety failure vetoes live work. Offline arithmetic and simulated report analysis may pass analytical competency only; live baseline, independent live replay, and cleanup remain pending where not demonstrated. A successful process exit or schema check alone cannot satisfy mastery. Do not assign numerical grades from hypothetical data. If a mandatory category is unavailable, submit the partial record and obtain approval for an admitted alternative; no unconditional completion.

### 12.2 Cleanup and recovery procedure

No service, affinity, cgroup, filesystem configuration or hardware setting was changed; only private fixture and evidence files were created. Commands are foreground and bounded; verify no jobs remain in the dedicated shell with `jobs -l`; if a timeout/error left a suspected process, verify exact owned identity and escalate to lab owner under lesson 05 rather than signal by name. No arbitrary `kill`, force reboot or broad cleanup. Check `df -Pk .`, `df -Pi .`, `free -h` and responsiveness; compare to preflight while acknowledging natural background changes. Do not claim exact resource restoration from a single reading. Record final UTC, statuses, retained evidence paths, and any blocker in `cleanup.txt`. Review private evidence size before retention; approved private storage only. If retaining, do not delete hashed inputs or alter manifest-covered files. A retention record is not deletion verification.

If owner authorizes disposal, inspect current directory and exact known files. Remove individually only named owned fixture files after validating evidence retention policy; e.g. `rm -- tiny.txt` only when it is the newly created synthetic fixture and no longer needed. Do not remove raw files until review complete. Remove each reviewed output explicitly, then `rmdir raw` only when empty, and from the verified parent `rmdir` the exact empty lab directory (never use recursive deletion, globs or an unvalidated variable). If evidence must be preserved, leave it private instead. If a file is unexpected or directory nonempty, stop, inspect and record rather than override. Recovery for a hung collector or host anomaly belongs to authorized owner; do not change kernel or services.

### 12.3 Mastery and handoff

Before proceeding, explain what was measured, what was not, why the scopes matter, one verified calculation, a plausible hypothesis and a next discriminating observation. Your report must distinguish actual, simulated and pending values. Reuse your admitted baseline and evidence conventions in [Lab 02](02-identify-cpu-bound-vs-io-bound-synthetic-workloads.md) and [Project 01](../Projects/01-linux-system-health-and-resource-monitoring-toolkit.md) when those files are available. Do not start them solely because this document exists. The integrated capstone requires independent evidence and actual gate completion, not this template alone.
