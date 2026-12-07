# Linux Performance Monitoring and Troubleshooting — Command Cheat Sheet

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `05-Linux-Performance-Monitoring-and-Troubleshooting/`  
**Scheduled file:** 62/66 · Module root  
**Version:** 1.0 — reviewed candidate; freeze withheld.

## 1. How to use this reference

Use this sheet after studying the associated lessons, during the eight labs, three projects and independent troubleshooting drills. Start with the symptom and scope, select a metric, predict the output, collect bounded evidence, then test an alternative explanation. Do not run the entire sheet as a script. These are GNU/Linux-oriented examples; commands and option sets are not universally portable. The examples describe intended behavior, not observations from your machine.

Read [module orientation](README.md), [lab admission](Labs/README.md), [project navigation](Projects/README.md) and [project acceptance](Projects/project-acceptance-criteria.md). For missing prerequisite knowledge revisit the original lessons indexed in §17. Do not assume that successful command execution demonstrates mastery.

### Safety legend and default limits

| Tag | Operation | Admission |
|---|---|---|
| A | Read-only inventory/measurement | Approved private Linux environment, ordinary user; selected fields only. |
| B | Active local diagnostic or owned fixture/process control | Explicit ownership, bounded lifetime, no external network, cleanup plan. |
| C | Restricted read, tracing or profiling | Already-authorized device/process/log access; never bypass security policy. |
| D | State change or benchmark | Disposable VM, approved change and resource envelope, snapshot/console, rollback. |

Use 1-second sampling, up to three interval observations per collection, one collector group at a time, at most three trials. Where the first report is cumulative, request four rows to get three interval rows (or use a documented skip-first option). Synthetic workload: one worker, at most three seconds nominal, external watchdog at most five seconds where applicable. Active data ≤8 MiB and private logs ≤8 MiB; >64 MiB free plus sufficient inodes and approved memory headroom. Five sequential loopback requests/run maximum; no concurrent load tests. Apply stricter limits from the owner or individual project. These are caps, not proof of safe headroom. Stop on permission failure, unknown identity, thermal warning, unexpected pressure or lost responsiveness. GPU polling ≤8 seconds. No raw-device writes, actual OOM/disk exhaustion, cgroup/sysctl changes, elevated diagnostic access, production service mutation or unrestricted tracing.

`p` denotes a verified owned child PID (not an arbitrary process), `cg` an independently mapped authorized cgroup directory, `dev` an explicitly authorized device, `unit` a private approved synthetic unit, `port` an assigned owned loopback listener port. None of these placeholders has a default. Examples referring to them are not runnable until you verify the variable, path, ownership and environment. Use a fresh private workspace for any file-writing example. Never execute as root for routine labs. Prefer a disposable Ubuntu LTS VM; WSL, containers and shared/cloud systems differ in topology, namespaces and permissions. No GPU or paid cloud is required.

### Preflight and evidence contract

| Command | Purpose, output and caveat |
|---|---|
| `id -u`, `pwd -P`, `umask 077` | Verify ordinary user and approved path; umask changes only this shell's creation policy. |
| `df -Pk .`, `df -Pi .`, `free -b` | Capacity, inodes, memory headroom; also inspect effective cgroup limits. |
| `command -v vmstat`, `type -a fio` | Discover executable; presence is not identity or compatibility. |
| `vmstat -V`, `uname -r`, `man vmstat` | Record installed version/kernel and local semantics; use supported version options per tool. |
| `date -u +%FT%TZ` | UTC correlation, not elapsed-time measurement; wall clock can jump. |
| B `timeout -k 1s 4s sleep 0.2` | GNU timeout example for an owned command; TERM then KILL after grace if required. Not a guarantee against D-state hangs. |
| `rc=$?` | Save status immediately after a command. In Bash record `PIPESTATUS` immediately after a pipeline if needed. |
| `sha256sum small-fixture.txt` | Verify a known private input/output against an independent expected digest. Hash does not establish correctness by itself. |

For every result record UTC, environment/scope, command/version, requested and actual interval, metric/unit, exit status, evidence ID and availability. Preserve stdout/stderr separately and record failures. Use OBSERVED, DOCUMENTED, ILLUSTRATIVE, SIMULATED, RECORDED, CALCULATED, ESTIMATED, HYPOTHESIS, VERIFIED FINDING or PENDING/BLOCKED as appropriate. Never replace an unavailable value with zero. Exit 0 usually means the tool ran, not that the service or device is healthy. GNU timeout commonly returns 124 for timeout, 125 for its own failure, 126/127 for invocation failures, 137 for KILL; otherwise command status (without `--preserve-status`). Record actual behavior. Keep raw records private; remove real usernames, hostnames, serials, UUIDs, credentials, full process arguments and unrelated logs from reports.

## 2. SC01 — Performance fundamentals and system baselines (01–03)

| Tool / example | Options / interpretation | Limits, status and verification |
|---|---|---|
| A `uptime` | Uptime, users, 1/5/15-minute smoothed load; not CPU %. | Snapshot of load history; runnable and uninterruptible tasks contribute. Compare CPU entitlement, vmstat and PSI. |
| A `w` | User sessions and load; `-h` suppresses heading. | Private VM only, no disclosure of session/user/command details; optional if login data absent. |
| A `cat /proc/loadavg` | Three load averages, runnable/total scheduling entities, last PID. | Dynamic kernel view, scope may differ from cgroup. Do not treat last PID as diagnosis. |
| A `free -b`, `df -Pk .`, `ip -s link show lo` | RAM bytes, filesystem KiB blocks, loopback byte/packet counters. | Different resource scopes. No bandwidth or CPU rate from one snapshot. |
| B `time -p sleep 0.2` | Bash reserved word: elapsed, user and system seconds. | Sleep represents waiting, not compute; timing overhead and scheduling variability. |

Baseline checklist: inventory → idle and active workload contexts → matching scope and time windows → repeat → compare median/range → verify correctness. Load 4 on four logical CPUs is not automatically saturation; blocked I/O, quota and affinity matter. Use §14 formulas. Keep collection cadence modest; a polling loop can consume the resource it measures.

## 3. SC02 — Process inspection, signals and scheduling (04–07)

| Tool / syntax | Fields and options | Safety / verification |
|---|---|---|
| A `ps -p "$p" -o pid,ppid,stat,ni,pcpu,rss,vsz,comm` | PID/PPID, state, nice, lifetime CPU-time/elapsed %, RSS and VSZ KiB on procps. | Snapshot only, no full args; `ps` %CPU differs from interval tools. Missing process is not zero utilization. |
| A `pstree -p "$$"` | Process hierarchy rooted at current shell; `-p` PIDs. | Do not dump full host tree or use argument display. |
| A `pgrep -P "$$" -u "$(id -u)" -x sleep` | All filters must match; exact short name and parent/UID. | 0 match, 1 none, 2 syntax, 3 fatal for procps. Pattern matching isn't stable identity. |
| B `pkill -TERM -P "$$" -u "$(id -u)" -x sleep` | Sends TERM to every match. | Syntax awareness only; only isolated shell with exactly intended test child, preview and recheck identity. Prefer exact owned PID `kill`. Never `pkill -f` broad matches. |
| B `kill -TERM "$p"`; `wait "$p"` | TERM requests graceful exit; Bash wait reaps child. `kill -0` checks existence/permission, not health or identity. | Confirm exact child, owner, start identity; successful delivery is not exit. Wait status records result; 128+signal common for signal death. |
| A `top -b -d 1 -n 3 -p "$p"` | Batch, delay, iterations, PID; `%CPU`, `%MEM`, RES, VIRT, state, summary. | Three displays, first may have different averaging; inspect later samples. Process CPU can exceed 100% in one-core normalization. |
| A `htop -p "$p"` | Interactive filtered display; use F6 sort, q exit (version-dependent). | Optional TTY tool, manually stop within budget; no interactive kill/renice. |
| B `nice -n 5 sleep 0.2` | Increase numeric niceness of new command; ordinary scheduler weight. | Own finite command only. Not guaranteed CPU reservation. |
| B `renice -n 10 -p "$p"` | util-linux default absolute nice value, verify installed behavior/POSIXLY_CORRECT. | Only increase numeric niceness of owned fixture after checking current value; cannot presume permission to reverse it. End fixture instead. |

State recall: R running/runnable; S interruptible sleep; D uninterruptible sleep; T stopped (t tracing stop); Z zombie awaiting parent reap. Orphan is a parent relationship, not a state. A zombie cannot be fixed by sending it SIGKILL. D-state task may not exit until kernel wait resolves.

Signal recall: INT interrupt, TERM graceful termination request, HUP application-specific (may terminate/reload), STOP pause (uncatchable), CONT resume, KILL forced termination (uncatchable; cleanup may not occur). STOP/CONT/KILL are not routine remediation. Never signal negative PIDs, PID 1, unrelated processes or arbitrary patterns. If identity changed, do not signal. See Lab 03 for admitted lifecycle and cleanup procedures.

## 4. SC03 — CPU, memory and system activity (08–14)

| Tool / example | Key fields, units, intervals | Caution / check |
|---|---|---|
| A `lscpu` | Architecture, CPUs, cores/socket, threads/core, NUMA; `-e` extended columns, `-J` JSON if supported. | VM topology can be virtual; logical CPUs not guaranteed entitlement. |
| A `nproc`; `nproc --all` | Available processing units vs installed count (GNU version-dependent quota/env handling). | Check affinity, cgroup and tool version; neither value proves throughput. |
| A `grep -E '^(MemTotal\|MemAvailable\|MemFree\|Cached\|SwapTotal\|SwapFree):' /proc/meminfo` | Kernel fields labeled kB typically represent KiB. | Not cgroup memory headroom. MemAvailable is an estimate. |
| A `grep -E '^(State\|VmRSS\|VmSize\|Threads\|Cpus_allowed_list\|voluntary_ctxt_switches\|nonvoluntary_ctxt_switches):' "/proc/$p/status"` | Process fields; memory KiB, threads/counts, allowed CPUs. | Dynamic, process may exit; RSS approximate and may double count shared pages across processes. |
| A `grep -E '^(processor\|model name\|Hardware\|flags\|Features)[[:space:]]*:' /proc/cpuinfo` | CPU identifiers/features; field names architecture-specific. | Inspect selected fields only, avoid full public inventory. |
| A `free -b` (`-h` human-readable) | total, used, free, shared, buff/cache, available; bytes with `-b`. | Used calculation varies by procps version; low free ≠ pressure. Swap occupied ≠ active swapping. |
| A `vmstat 1 4` | r runnable, b blocked; swpd/free/buff/cache; si/so swap rates, bi/bo block rates, in/cs rates; us/sy/id/wa/st CPU %. | First rate/CPU line since boot; later interval; memory/process values snapshots. Units consult local `man`, default memory KiB and modern procps block rates KiB/s. `-y` omit first if supported. |
| A `pidstat -u -r -d -p "$p" 1 3` | CPU %, minflt/s, majflt/s, VSZ/RSS KiB, kB_rd/s, kB_wr/s; `-w` context switches/s; `-I` CPU normalization. | Optional sysstat, exact PID; first interval differs from since-boot request (interval 0). I/O permissions and task exit matter. |
| A `mpstat -P ALL 1 3` | CPU-wise and aggregate percentages; usr, sys, iowait, steal, idle, others. | Optional sysstat; aggregate may hide a saturated single core; iowait accounting limited. |
| A `sar -u 1 3`; `sar -r 1 3`; `sar -W 1 3` | CPU %, memory KiB/%, swap pages/s; separately bounded collectors. | Historical `sar -u -f "$history"` requires approved compatible file and known timezone/window. No data ≠ idle; do not enable collection service. |
| A `head -n 1 /proc/stat` | Cumulative CPU accounting ticks (USER_HZ); guest fields already included in user/nice. | Two aligned samples for rate, no double counting. iowait may be unreliable; reject reset/negative deltas. |

Interpret `wa` as accounted CPU idle time with outstanding I/O, not individual request wait. `st` is involuntary wait by virtual CPU for hypervisor service, not necessarily visible everywhere. `%MEM` usually normalizes to visible RAM, not effective cgroup limit. For `vmstat`, inspect local unit switch behavior; `-S` changes selected memory units, not all rate columns. No tool installation is automatic. Sysstat binary/feature availability depends on distribution.

## 5. SC04 — Storage I/O, open files and descriptors (15, 16, 18, 19)

| Tool / example | Key fields, units, window | Limits / verification |
|---|---|---|
| A `iostat -xz 1 4` | Extended stats, suppress inactive devices; r/s,w/s (requests/s), rkB/s,wkB/s, r_await/w_await ms, aqu-sz average queue, %util. | First report since boot unless supported `-y`; compare intervals and device scope. sysstat kB commonly 1024 bytes (check options/env). Parallel SSD %util ≠ saturation. |
| C `iotop -b -n 3 -d 1 -p "$p"` | Version-specific batch, count, delay, PID; read/write rate, I/O wait. | Check `iotop` vs `iotop-c` help; taskstats/kernel accounting and rights may block. No sudo/policy changes. Writeback not same as app writes. |
| A `df -Pk .`; `df -Pi .`; `du -sk .` | Filesystem blocks used/available and inode counts; allocated space for tiny private tree. | Capacity vs throughput; df/du differ for deleted-open files, mount scope, snapshots, quotas, permissions. Never scan shared directories. |
| C `lsof -a -p "$p" +L1` | Owned process and link count <1; FD, TYPE, SIZE/OFF, NAME. | AND selection via `-a`; no full system dump; optional permissions. No match/nonzero can be expected, inspect stderr. Never truncate open descriptors. |
| A `ls -1 -- "/proc/$p/fd"`; `ulimit -Sn`; `ulimit -Hn` | Visible FD numbers, current shell soft/hard descriptor limit. | No dereferencing FD symlinks or reading others' data; limits for target from `/proc/$p/limits`, not shell assumptions. |
| A `grep '^Max open files' "/proc/$p/limits"`; `cat /proc/sys/fs/file-nr` | Target soft/hard counts; global allocated/unused/max file handles (kernel semantics). | System-wide counters not same as process FD count. EMFILE per-process, ENFILE system-wide file table issue. Never write these settings. |

I/O latency includes queueing and service as reported at the block layer; do not infer application latency directly. Prefer a matching read-only workload, timestamped device evidence and a tiny authorized fixture. Do not deliberately fill disk or descriptors.

## 6. SC05 — Hardware inventory, kernel errors and device health (17, 26–28)

| Tool / example | Important output | Safety and limitations |
|---|---|---|
| A `lsblk -o NAME,TYPE,SIZE` | Device hierarchy, type and human-readable size (`-b` bytes, `-J` JSON where supported). | Specify columns; no serial/UUID/public dump. Device visibility ≠ access rights; not proof of filesystem capacity. |
| A `lspci -nn`; `lsusb` | PCI class/vendor/device IDs; USB bus/device/type. | Optional pciutils/usbutils; VM may expose virtual devices only. No raw configuration access. |
| C `journalctl -k -b -p warning -n 20 --no-pager` | Current boot kernel entries, warning and higher, bounded tail. | Authorized private VM only; permissions and retention matter; use `--utc` where supported for correlation. Empty log is not proof of health. |
| C `dmesg --level=err,warn --color=never` (syntax awareness) | Kernel ring-buffer errors/warnings (util-linux version-specific). | Prefer bounded journal query; dmesg filtering may still return many entries, not for shared hosts. Do not clear ring buffer or disable restrictions. Relative boot timestamps vs wall clock; `-T` conversion approximate. |
| C `sensors` | Temperature °C, fan RPM, voltage, alarms if exposed. | lm-sensors read only; no sensor probing/configuration. Device-specific operating limits, missing channels and virtualized sensors. |
| C `smartctl -H -A "$dev"` | Overall SMART status, attributes and raw values. | Syntax only; authorized existing device mapping; may wake sleeping drives. Exit is bitmask, not simple health boolean. Check installed manual and device type. No self-tests, writes or firmware changes. |
| C `nvme smart-log "$dev"` | NVMe composite temperature, critical warning, media errors, percentage used, data units. | Syntax only, device/controller scope and unit conversions per NVMe/installed CLI; no raw identifier disclosure, no admin mutation. |

SMART values and temperature sensors are vendor-specific. Healthy status does not guarantee future reliability. No universal temperature threshold; escalate new thermal/device warnings, stop the experiment and preserve sanitized evidence. Lack of accessible SMART data on WSL/VM/container is not a failed drive.

## 7. SC06 — Tracing, profiling, timing and NUMA (20–23)

| Tool / example | Options, fields and meaning | Limits / verification |
|---|---|---|
| C `timeout -k 1s 4s strace -e trace=openat,close -o trace.txt -- cat ./absent-fixture.txt` | Launch own command; selected syscalls, return values and errno (`ENOENT` expected for absent synthetic file). | Fresh private workspace; trace may include paths; trace changes timing. No attach to unrelated PID or ptrace policy change. Nonzero expected when cat fails; distinguish tool denial. |
| C `timeout -k 1s 4s strace -c -- sleep 0.2` | Syscall count/errors and syscall timing summary (version-specific timing mode). | Bound with same watchdog; not full application CPU profile. |
| B `time -p sleep 0.2` | real elapsed s, user CPU s, sys kernel CPU s. | Bash timing reserved word; GNU `/usr/bin/time` is separate with different options. Parallel CPU totals may exceed wall time. |
| C `timeout -k 1s 4s perf stat -e cycles,instructions -- sha256sum small-fixture.txt` | Count hardware cycles, instructions and elapsed time; IPC ratio. | Only admitted tiny file, supported PMU and permission. `<not supported>`/`<not counted>` ≠ zero. Counter multiplexing/scaling, guest PMU and overhead; never change perf_event_paranoid. |
| C `perf list` | Available event descriptions (not proof that event works). | Inspect only relevant entries; no broad system-wide collection. |
| A `numactl --hardware`; `lstopo --of console` | NUMA node sizes/free memory/distances; hardware topology, cache/cores. | Optional numactl/hwloc. Topology may be virtual, distances relative not measured latency. No binding/placement changes. |

Use three matched trials, median/range, identical correctness, note warm-up and cache effects. Compare collector on/off when appropriate. Avoid tracing a workload used for headline benchmark unless tracing is explicitly part of the measurement boundary.

## 8. SC07 — Cgroups and pressure (24–25)

| Tool / example | Output / unit | Limits / verification |
|---|---|---|
| A `cat /proc/self/cgroup`; `findmnt -t cgroup2` | Membership and visible cgroup2 mounts; map mount root, namespace and relative path. | Do not blindly concatenate path; v1/hybrid differs, verify exact authorized directory. |
| A `cat "$cg/cpu.max"`; `cat "$cg/cpu.stat"` | v2 quota/period µs or max; usage_usec, nr_periods, nr_throttled, throttled_usec. | Parent limits and affinity matter; compare deltas not cumulative values. CPU equivalent quota/period, not dedicated core. |
| A `cat "$cg/memory.current"`; `cat "$cg/memory.max"`; `cat "$cg/memory.events"` | Bytes, max or finite limit, event counts high/max/oom/oom_kill. | Hierarchical events; inspect local events if supported; max does not imply no ancestor cap. OOM counter ≠ universal host OOM. |
| A `cat "$cg/cpuset.cpus.effective"`; `cat "$cg/io.stat"` | Effective CPU list, device counters rbytes/wbytes/rios/wios if exposed. | Missing controller/field explicit; match major/minor safely. No writes. |
| A `cat /proc/pressure/cpu`; `cat /proc/pressure/memory`; `cat /proc/pressure/io` | some (at least one task stalled), full (all non-idle tasks stalled), avg10/60/300 %, total µs. | System CPU full is undefined (may appear zero); cgroup CPU full can be meaningful. Averages smoothed; total cumulative. |
| A `cat "$cg/memory.pressure"` (also supported cpu/io.pressure) | Scoped PSI metrics. | Kernel/config/controller availability varies. Compare matched windows; pressure is not utilization. |

No controller creation or modification. Reject counter reset and mixed boot/cgroup lifetimes. If mount mapping is uncertain use labeled fixture rather than host-path guesswork.

## 9. SC08 — GPU monitoring and accelerator compatibility (29–33)

| Tool / example | Relevant fields / syntax | Compatibility / safety |
|---|---|---|
| C `nvidia-smi -L` | GPU inventory, index/model/UUID (private only). | NVIDIA driver/NVML/device required. Record sanitized index/model; no shared-device inspection without approval. |
| C `nvidia-smi --help-query-gpu` | Supported query fields for installed version. | Check before choosing fields. |
| C `nvidia-smi --query-gpu=index,name,driver_version,utilization.gpu,memory.used,memory.total,temperature.gpu --format=csv` | GPU activity %, used/total MiB, temperature °C. | Device/vendor sample window, N/A on unsupported metrics/MIG. Memory capacity occupancy ≠ memory bandwidth activity. |
| C `nvidia-smi --query-gpu=index,utilization.gpu,memory.used --format=csv` | Repeat at most three bounded one-shot observations, 1 s apart; eight-second total budget. | `-l 1` loops indefinitely unless stopped; syntax awareness only. Use a supervisor and stop on timeout. |
| C `nvidia-smi --help-query-compute-apps`; `nvidia-smi --query-compute-apps=pid,used_gpu_memory --format=csv` (if listed) | Compute process PIDs, used GPU memory if supported. | Only dedicated authorized GPU; process visibility limitations, no unrelated process capture. |
| C `nvidia-smi topo -m` | GPU/CPU topology, interconnect classes, affinities. | Awareness only, not measured throughput. Platform-dependent; no tuning. |
| C `amd-smi list`; `amd-smi metric --help`; `amd-smi metric -g 0` | AMD GPU list and supported metrics (example index only after authorized mapping). | Check installed AMD SMI CLI version and help; fields/units vary. No settings changes. |
| C `rocm-smi --help`; `rocm-smi --showuse --showmeminfo vram` | Legacy ROCm SMI utilization/VRAM on supported versions. | Confirm exact syntax locally; AMD SMI and legacy tool not interchangeable. |
| A/C `command -v nvcc`; `command -v hipcc`; `nvcc --version`; `hipcc --version` | Toolkit/compiler presence/version, if installed. | No framework installation. Driver-reported CUDA support is not installed toolkit or proof an application can use it. |

Device visibility also depends on driver, runtime, container passthrough, permissions, WSL support and hardware. Inspect only approved device nodes; never dump environment variables (even visibility variables) wholesale. Use optional recorded or SIMULATED data if no device; live GPU skill remains pending. GPU activity may indicate kernel execution during vendor sample period, not achieved FLOPS or efficiency. Keep logs private; report no power/clock/thermal changes. Check tool-specific nonzero exit and stderr; parse N/A as unavailable.

## 10. SC09 — Resource bottleneck and process-failure triage (34–38)

| Symptom | First bounded observations | Competing explanation / next verification |
|---|---|---|
| Slow compute | `mpstat -P ALL 1 3`, `pidstat -u -p "$p" 1 3`, CPU quota/stat | One core busy, throttling, synchronization or data starvation; correlate progress and stage time. |
| Memory growth / OOM | `free -b`, `vmstat 1 4`, target RSS, memory.events and memory PSI | Cache growth vs leak, host vs cgroup OOM vs allocator/GPU OOM. Use matched workload and trends, not one RSS point. |
| Disk full / inode full | `df -Pk .`, `df -Pi .`, `du -sk .`, scoped `lsof` | Deleted-open, quota, different mount; verify correct path; no arbitrary deletion/truncation. |
| High load / low CPU | `uptime`, `vmstat 1 4`, target state, `iostat -xz 1 4`, io PSI | D-state wait, other scope, quota; I/O wait not automatically disk root cause. |
| Stuck or zombie process | `ps` selected PID/PPID/stat, `pstree` own shell | Parent reap, blocked I/O, service dependency. Do not signal zombie or escalate blindly. |
| Network-bound | `ip -s link show lo`, filtered `ss`, bounded loopback request | Counters include traffic beyond request; app processing or queueing may dominate. |

Run one collector group at a time; collect aligned repeated evidence if time permits. A single high value establishes a symptom only. For each suspected resource write a prediction, a contrary result that would reject it, an admitted test and uncertainty. No synthetic exhaustion for these scenarios.

## 11. SC10 — Application, network and service troubleshooting (39–41)

| Tool / example | Fields and options | Safety / status |
|---|---|---|
| A `stat -- ./small-fixture.txt`; `ls -ld -- .` | File type, permissions, size, parent directory access. | Only private path. Exit nonzero on inaccessible/missing path; not sufficient for all ACL/MAC checks. |
| A `namei -l -- ./small-fixture.txt`; `file -- ./small-fixture.txt` | Path traversal permissions, file type/interpreter clues. | Optional tools; file detection heuristic, not execution proof. No blanket chmod. |
| A `command -v bash`; `test -x ./owned-script.sh` | Resolve executable, check execute access. | File existence/executable bit ≠ valid interpreter/architecture or successful execution. |
| A `ip -br addr`; `ip route`; `ip -s link show lo` | Interface addresses, routes, RX/TX byte/packet/drop/error counters. | Private scope; redact addresses where appropriate. Counter deltas not app goodput. |
| A `ss -ltn "sport = :$port"` | TCP LISTEN, numeric endpoint and queues; `-p` process info only if already authorized. | Verify numeric owned port before use. Empty result may be successful query; namespace visibility and identity matter. |
| A/B `getent hosts localhost` | Local name service lookup; 2 commonly indicates key not found for glibc. | Use only local configured names; remote DNS tests require Module 04 admission. |
| B `curl --noproxy '*' --connect-timeout 1 --max-time 2 -sS -o body.json -w '%{http_code} %{time_total}\n' "http://127.0.0.1:$port/health"` | HTTP code, total seconds; private fresh output file. | Explicit loopback, no redirects, max five sequential requests. Exit 6 DNS, 7 connect, 28 timeout; nonzero always failed transport. HTTP errors do not inherently fail curl without `--fail`. |
| A `jq -e '.status == "ok"' body.json` | True health field check; status 0 for true, 1 for false/null, 4 for no valid result in relevant mode; parse errors nonzero. | Require exactly one valid expected JSON object plus HTTP 200 and successful curl. Use project script's full schema check; a true final stream value alone is insufficient. |
| C `systemctl show "$unit" -p ActiveState -p SubState -p Result -p ExecMainStatus`; `systemctl is-active "$unit"` | Service state, result, process exit status. | Only exact admitted unit; systemd may not be PID1. Nonzero is-active may mean inactive/unknown. Active ≠ ready. |
| C `journalctl -u "$unit" -b -n 30 --no-pager --utc` | Bounded service log and UTC timestamps. | Authorized unit only; retention/permissions, redact sensitive body/args. |
| D `systemctl restart "$unit"` | Syntax awareness only: state-changing service action. | No executable exercise here; only approved private VM synthetic unit after evidence backup, recovery/rollback plan and owner authorization. Never production service or sudo. |

Network diagnosis sequence: known target → name resolution → route/interface → listening socket → TCP transport → HTTP → application-level health and functional response. A refusal isn't a timeout; 200 degraded JSON fails contract. Record curl status before running jq. Do not bypass TLS verification, change firewalls, kill another listener or assume service restart fixes cause.

## 12. SC11 — Training and inference performance (42–43)

| Task | Command / evidence | Interpretation |
|---|---|---|
| Training proxy | `time -p sleep 0.2`; project 02 stage timestamp records | Waiting proxy only; separate loader, preprocessing, transfer and compute stages. |
| CPU and memory | `pidstat -u -r -d -p "$p" 1 3`, cgroup stats, PSI | Align scope and workload progress; low GPU activity may be loader, CPU quota, synchronization or another cause. |
| Accelerator | Approved NVIDIA/AMD queries in §9 | Activity, occupancy and throughput are distinct; no physical GPU claim from mock data. |
| Inference | Project 03 curl + jq, request IDs and elapsed seconds | Count successes only after transport, status, JSON and functional contract pass; count failed attempts separately. |
| Logs | `jq -c . record.jsonl` (known small private valid JSONL) | Parsing is not schema validation; use project 03 validator and duplicate-ID checks. |
| Result integrity | `cmp expected.txt actual.txt`; `sha256sum actual.txt` | Exact fixture count/order/content oracle; cmp 0 identical, 1 different, >1 error. |

Request rate = successful requests / measurement window seconds. Token rate, time to first token and inter-token latency require actual token/stream evidence and are not measured by this mock. Separate client latency from model execution. Report population, warmup, concurrency, timeout policy and failed requests; no production p95 claim from tiny samples.

## 13. SC12 — Controlled benchmarking, incident response and recovery (44–46)

| Tool / action | Meaning / relevant fields | Limits |
|---|---|---|
| A `type -a fio`; `fio --version`; `fio --help` | Verify actual Flexible I/O Tester binary, not unrelated same-name CLI. | Read-only preflight (A); execution benchmark D. Check owner package/source and exact version. |
| D fio read job — syntax example below | `rw`, block size, size, ioengine, depth, runtime; IOPS, bandwidth, latency distribution. | Disposable VM only; existing approved small regular-file target, no device/links, no writes, no cache drop. |
| A `stress-ng --version`; `stress-ng --help` | Identify workload utility; preflight only. | No intentional OOM, memory or I/O stress. CPU-only candidate below requires explicit headroom and thermal admission. |
| A `date -u +%FT%TZ`, `sha256sum`, `cmp` | Timeline, integrity and output oracle. | Preserve evidence privately before change. Hash equality does not establish service readiness. |
| B/D restore approved synthetic fixture/config | Use project-specific rollback procedure; record before/after digests and status. | No generic recursive delete, blanket chmod, controller or service change. Verify same workload and independent health/output after rollback. |

**Conditional syntax examples, not a runnable lab script.** Read lesson 44 and obtain D admission first. If installed tool supports flags and `fixture` is a checked existing private non-symlink regular file of at least 1 MiB, use an approved read-only file job (not raw device). Validate actual file, free space, permissions, VM headroom and no concurrent jobs before execution. No trial is required for conceptual learning.

```bash
# D only: exact verified fio binary, approved existing fixture; 1 MiB, one job.
timeout -k 1s 4s fio --readonly --name=labread --filename="$fixture" \
  --rw=read --bs=4k --size=1m --ioengine=sync --iodepth=1 \
  --numjobs=1 --runtime=2 --allow_file_create=0
# D only: CPU stress awareness, approved thermal/headroom limits; choose ONE workload.
timeout -k 1s 4s stress-ng --cpu 1 --cpu-load 25 --timeout 2s --metrics-brief
```

Fio may finish before runtime without time_based; this is a tiny read test, not device saturation benchmark. Buffered reads may measure cache. Verify version-specific bandwidth units and completion latency versus total latency. Stress-ng is a synthetic load generator, not a universal benchmark. Verify stop/cleanup and fixture digest; timeout cannot guarantee termination of uninterruptible tasks. If unsupported, use recorded/illustrative results and mark live pending.

Incident sequence: scope/impact → timestamp and baseline → competing hypotheses → discriminating safe test → preserve state → authorized minimal fix → independent functional and performance checks → rollback if regressions → cleanup and blameless report. Follow project 03 for executable mock procedure. Do not change multiple variables at once or claim root cause without evidence.

## 14. Metric and arithmetic quick reference

All numbers below are ILLUSTRATIVE inputs and CALCULATED results, not actual host observations.

| Metric | Formula and example | Unit / caveat |
|---|---|---|
| CPU execution share | 750 busy ticks / 1000 accounted ticks ×100 = 75% | Define busy policy; exclude duplicate guest fields; idle/iowait/steal separate. |
| Process CPU | 3 CPU-s / 2 elapsed s ×100 = 150% | 1.5 CPU equivalents; normalize to entitled capacity only with explicit assumptions. |
| Memory available | 3 GiB / 8 GiB ×100 = 37.5% | Estimate for same scope, not cgroup headroom. |
| Storage IOPS | 1000 completions / 2 s = 500/s | Block requests not app records. |
| Storage throughput | 1000 × 4096 / 2 = 2,048,000 B/s = 1.953125 MiB/s | MiB = 2^20 bytes; MB = 10^6 bytes. |
| Busy-time share | 600 ms / 1000 ms ×100 = 60% | Not universal saturation. |
| Mean latency | (2 + 4 + 6) / 3 = 4 ms | Use defined completion population. |
| Network rate | 12,500,000 B ×8 / 2 s = 50 Mbit/s | Decimal bits/s, cumulative delta, actual elapsed. |
| GPU memory occupancy | 4096 / 8192 ×100 = 50% | MiB/MiB, not compute utilization. |
| CPU quota | 50,000 / 100,000 = 0.5 CPU equivalents | µs/µs; ancestor quota and affinity. |
| PSI custom window | 300,000 µs / 10,000,000 µs ×100 = 3% | Delta total, not avg10. |
| IPC | 2,000,000 instructions / 1,000,000 cycles = 2 | Compatible events and scaling. |
| Throughput/error | 5 successes / 5 s = 1/s; 1 failed / 6 attempts = 16.67% | Distinguish measurement window from sum of request durations. |
| Median/p95 | Sorted [100,110,130,300,500] ms → median 130; nearest-rank ceil(.95×5)=5 → 500 ms | Small sample not representative production tail. |
| Speedup | 300 ms / 150 ms = 2×; (300−150)/300 = 50% reduction | Same work, correctness, conditions; serial proxy only. |
| Cost per success | total attributable cost / successful valid outputs | If no successes undefined; include idle/retries and explicit assumptions. |

Rate protocol: measure two cumulative counters at matched scope, use actual monotonic elapsed time, reject reset/negative differences and missing fields. Do not divide by assumed nominal interval when actual window differs. No throughput optimization claim from utilization alone.

## 15. Tool availability and status map

| Family | Typical package / implementation | Compatibility / status notes |
|---|---|---|
| ps, top, free, uptime, w, vmstat, pgrep/pkill | procps/procps-ng | BusyBox/BSD variants differ; procfs and namespace visibility required. |
| pstree; htop | psmisc; htop | TTY needed for interactive view; no interactive mutation. |
| lscpu, lsblk, renice, findmnt, dmesg, namei | util-linux | Options differ; kernel log restrictions apply. |
| nice, nproc, df, du, timeout, sha256sum, stat, date; cmp | GNU coreutils; GNU diffutils for cmp | GNU switches not universal; shell builtin vs external command distinction. |
| pidstat, mpstat, sar, iostat | sysstat | Installed version and collection history required; JSON options vary. |
| iotop, lsof | iotop/iotop-c, lsof | Access restrictions; taskstats support and process lifetime. |
| lspci, lsusb, sensors, smartctl, nvme | pciutils, usbutils, lm-sensors, smartmontools, nvme-cli | Physical device support and approved permissions; SMART status bitmask. |
| strace, perf, numactl, lstopo | strace, kernel-compatible perf, numactl, hwloc | ptrace/PMU access and topology, no privilege bypass. |
| ip, ss; getent; curl; jq | iproute2; libc tools; curl; jq | Network namespace, approved endpoint, TLS policy and JSON schema. |
| systemctl, journalctl | systemd | PID1/user manager, unit scope, permissions, retention. |
| NVIDIA/AMD tools | Vendor-supported driver/runtime stack | Do not install arbitrary packages or assume metrics interchangeable. |
| fio, stress-ng | Verified distribution packages | Optional D admission for workload; no automatic install. |

Use local `man`, `--help`, `-V`/`--version` as documented and upstream package review from Modules 00/02. A missing executable commonly gives shell 127, non-executable 126; tools have their own status conventions. For restricted commands classify permission, missing, unsupported, timeout, parse failure or partial; never interpret only status 0 as validated output. A selected field absent in procfs/sysfs may be normal for this platform.

## 16. Recall and verification workflow

1. Cover the command column and name the best tool, scope, unit and safe count for a symptom.
2. Predict one observation and an alternative explanation; identify whether this is A, B, C or D.
3. Check local syntax and authorization; if unavailable, use a labeled fixture and record blocked live capability.
4. Execute only one admitted group. Check status, output schema, time window and scope. Independently recompute one metric.
5. Compare a matched baseline; verify expected output and avoid new failures. Stop/reap only your child or close only your listener; remove only individually created known fixtures after review. Preserve private evidence and sanitized report.
6. Use [recall drills](command-recall-and-troubleshooting-drills.md), [learning notes](learning-notes.md), [practice questions](practice-questions.md) and [mastery assessment](mastery-assessment.md). These are scheduled curriculum destinations; consult the actual files when available.

Example evidence row (ILLUSTRATIVE): `e01 | UTC timestamp | VM loopback | RX rate | 50 | Mbit/s | 2 s | ip -s link | CALCULATED | two counter samples`. For real measurements include source version, command status, scope/lifetime, workload hash and actual raw private evidence ID. Record limitations and next verification rather than filling missing cells.

## 17. Original lesson navigation index

Lesson identifiers below follow the original displayed subcategory order. The links are curriculum destinations; not all instructional bodies may be available yet. Revisit the corresponding lesson for full mechanisms, exact version-dependent details and guided practice.

### SC01-Performance-Fundamentals-and-System-Baselines

- [01-resource-model-cpu-memory-storage-network-and-accelerators.md](SC01-Performance-Fundamentals-and-System-Baselines/01-resource-model-cpu-memory-storage-network-and-accelerators.md)
- [02-measurement-baselines-units-sampling-and-observer-overhead.md](SC01-Performance-Fundamentals-and-System-Baselines/02-measurement-baselines-units-sampling-and-observer-overhead.md)
- [03-uptime-w-load-average-and-linux-pressure.md](SC01-Performance-Fundamentals-and-System-Baselines/03-uptime-w-load-average-and-linux-pressure.md)

### SC02-Process-Inspection-Signals-and-Scheduling

- [04-ps-process-tree-pstree-and-process-states.md](SC02-Process-Inspection-Signals-and-Scheduling/04-ps-process-tree-pstree-and-process-states.md)
- [05-pgrep-pkill-kill-signals-and-graceful-termination.md](SC02-Process-Inspection-Signals-and-Scheduling/05-pgrep-pkill-kill-signals-and-graceful-termination.md)
- [06-top-htop-and-per-process-resource-observation.md](SC02-Process-Inspection-Signals-and-Scheduling/06-top-htop-and-per-process-resource-observation.md)
- [07-nice-renice-and-cpu-scheduling-priority.md](SC02-Process-Inspection-Signals-and-Scheduling/07-nice-renice-and-cpu-scheduling-priority.md)

### SC03-CPU-Memory-and-System-Activity-Monitoring

- [08-lscpu-nproc-and-cpu-topology.md](SC03-CPU-Memory-and-System-Activity-Monitoring/08-lscpu-nproc-and-cpu-topology.md)
- [09-proc-cpuinfo-meminfo-and-process-status.md](SC03-CPU-Memory-and-System-Activity-Monitoring/09-proc-cpuinfo-meminfo-and-process-status.md)
- [10-free-available-memory-page-cache-and-swap.md](SC03-CPU-Memory-and-System-Activity-Monitoring/10-free-available-memory-page-cache-and-swap.md)
- [11-vmstat-memory-paging-run-queue-and-io-wait.md](SC03-CPU-Memory-and-System-Activity-Monitoring/11-vmstat-memory-paging-run-queue-and-io-wait.md)
- [12-pidstat-per-process-cpu-memory-and-io.md](SC03-CPU-Memory-and-System-Activity-Monitoring/12-pidstat-per-process-cpu-memory-and-io.md)
- [13-mpstat-per-core-utilization-and-cpu-imbalance.md](SC03-CPU-Memory-and-System-Activity-Monitoring/13-mpstat-per-core-utilization-and-cpu-imbalance.md)
- [14-sar-system-activity-and-historical-metrics.md](SC03-CPU-Memory-and-System-Activity-Monitoring/14-sar-system-activity-and-historical-metrics.md)

### SC04-Storage-IO-Open-Files-and-File-Descriptors

- [15-iostat-device-latency-utilization-and-throughput.md](SC04-Storage-IO-Open-Files-and-File-Descriptors/15-iostat-device-latency-utilization-and-throughput.md)
- [16-iotop-and-per-process-disk-io.md](SC04-Storage-IO-Open-Files-and-File-Descriptors/16-iotop-and-per-process-disk-io.md)
- [18-lsof-open-files-deleted-files-and-descriptors.md](SC04-Storage-IO-Open-Files-and-File-Descriptors/18-lsof-open-files-deleted-files-and-descriptors.md)
- [19-proc-pid-fd-and-file-descriptor-exhaustion.md](SC04-Storage-IO-Open-Files-and-File-Descriptors/19-proc-pid-fd-and-file-descriptor-exhaustion.md)

### SC05-Hardware-Inventory-Kernel-Errors-and-Device-Health

- [17-lsblk-lspci-lsusb-and-hardware-inventory.md](SC05-Hardware-Inventory-Kernel-Errors-and-Device-Health/17-lsblk-lspci-lsusb-and-hardware-inventory.md)
- [26-dmesg-journalctl-kernel-and-hardware-errors.md](SC05-Hardware-Inventory-Kernel-Errors-and-Device-Health/26-dmesg-journalctl-kernel-and-hardware-errors.md)
- [27-sensors-temperature-and-thermal-throttling-awareness.md](SC05-Hardware-Inventory-Kernel-Errors-and-Device-Health/27-sensors-temperature-and-thermal-throttling-awareness.md)
- [28-smartctl-nvme-smart-log-and-drive-health-awareness.md](SC05-Hardware-Inventory-Kernel-Errors-and-Device-Health/28-smartctl-nvme-smart-log-and-drive-health-awareness.md)

### SC06-System-Call-Tracing-Profiling-and-NUMA

- [20-strace-system-call-tracing-on-owned-processes.md](SC06-System-Call-Tracing-Profiling-and-NUMA/20-strace-system-call-tracing-on-owned-processes.md)
- [21-time-real-user-system-and-repeatable-measurements.md](SC06-System-Call-Tracing-Profiling-and-NUMA/21-time-real-user-system-and-repeatable-measurements.md)
- [22-perf-stat-and-hardware-counter-awareness.md](SC06-System-Call-Tracing-Profiling-and-NUMA/22-perf-stat-and-hardware-counter-awareness.md)
- [23-numactl-lstopo-and-numa-locality-awareness.md](SC06-System-Call-Tracing-Profiling-and-NUMA/23-numactl-lstopo-and-numa-locality-awareness.md)

### SC07-Resource-Limits-and-Pressure-Monitoring

- [24-cgroup-resource-limits-cpu-memory-and-oom-events.md](SC07-Resource-Limits-and-Pressure-Monitoring/24-cgroup-resource-limits-cpu-memory-and-oom-events.md)
- [25-proc-pressure-cpu-memory-io-and-pressure-stall-information.md](SC07-Resource-Limits-and-Pressure-Monitoring/25-proc-pressure-cpu-memory-io-and-pressure-stall-information.md)

### SC08-GPU-Monitoring-and-Accelerator-Compatibility

- [29-nvidia-smi-gpu-inventory-utilization-memory-and-temperature.md](SC08-GPU-Monitoring-and-Accelerator-Compatibility/29-nvidia-smi-gpu-inventory-utilization-memory-and-temperature.md)
- [30-nvidia-smi-processes-query-gpu-and-sampling.md](SC08-GPU-Monitoring-and-Accelerator-Compatibility/30-nvidia-smi-processes-query-gpu-and-sampling.md)
- [31-nvidia-smi-topology-and-gpu-interconnect-awareness.md](SC08-GPU-Monitoring-and-Accelerator-Compatibility/31-nvidia-smi-topology-and-gpu-interconnect-awareness.md)
- [32-rocm-smi-amd-smi-and-vendor-specific-gpu-tool-awareness.md](SC08-GPU-Monitoring-and-Accelerator-Compatibility/32-rocm-smi-amd-smi-and-vendor-specific-gpu-tool-awareness.md)
- [33-gpu-driver-runtime-compatibility-and-device-visibility.md](SC08-GPU-Monitoring-and-Accelerator-Compatibility/33-gpu-driver-runtime-compatibility-and-device-visibility.md)

### SC09-Resource-Bottlenecks-and-Process-Failure-Diagnosis

- [34-cpu-bound-memory-bound-io-bound-and-network-bound-workloads.md](SC09-Resource-Bottlenecks-and-Process-Failure-Diagnosis/34-cpu-bound-memory-bound-io-bound-and-network-bound-workloads.md)
- [35-out-of-memory-swap-thrashing-and-memory-leak-symptoms.md](SC09-Resource-Bottlenecks-and-Process-Failure-Diagnosis/35-out-of-memory-swap-thrashing-and-memory-leak-symptoms.md)
- [36-disk-full-inode-full-and-deleted-open-file-incidents.md](SC09-Resource-Bottlenecks-and-Process-Failure-Diagnosis/36-disk-full-inode-full-and-deleted-open-file-incidents.md)
- [37-high-load-low-cpu-and-blocked-io-diagnosis.md](SC09-Resource-Bottlenecks-and-Process-Failure-Diagnosis/37-high-load-low-cpu-and-blocked-io-diagnosis.md)
- [38-stuck-processes-zombies-orphans-and-signal-diagnosis.md](SC09-Resource-Bottlenecks-and-Process-Failure-Diagnosis/38-stuck-processes-zombies-orphans-and-signal-diagnosis.md)

### SC10-Application-Network-and-Service-Troubleshooting

- [39-permission-denied-path-not-found-and-executable-errors.md](SC10-Application-Network-and-Service-Troubleshooting/39-permission-denied-path-not-found-and-executable-errors.md)
- [40-port-conflicts-dns-failures-and-connection-timeouts.md](SC10-Application-Network-and-Service-Troubleshooting/40-port-conflicts-dns-failures-and-connection-timeouts.md)
- [41-systemd-failed-service-and-log-correlated-troubleshooting.md](SC10-Application-Network-and-Service-Troubleshooting/41-systemd-failed-service-and-log-correlated-troubleshooting.md)

### SC11-ML-Training-and-AI-Inference-Performance

- [42-training-job-slowdown-gpu-starvation-and-data-loading-bottlenecks.md](SC11-ML-Training-and-AI-Inference-Performance/42-training-job-slowdown-gpu-starvation-and-data-loading-bottlenecks.md)
- [43-inference-latency-throughput-and-resource-saturation-basics.md](SC11-ML-Training-and-AI-Inference-Performance/43-inference-latency-throughput-and-resource-saturation-basics.md)

### SC12-Controlled-Benchmarking-Incident-Response-and-Recovery

- [44-controlled-benchmarking-with-fio-and-stress-ng-awareness.md](SC12-Controlled-Benchmarking-Incident-Response-and-Recovery/44-controlled-benchmarking-with-fio-and-stress-ng-awareness.md)
- [45-incident-triage-hypothesis-evidence-and-root-cause-analysis.md](SC12-Controlled-Benchmarking-Incident-Response-and-Recovery/45-incident-triage-hypothesis-evidence-and-root-cause-analysis.md)
- [46-safe-remediation-rollback-verification-and-postmortems.md](SC12-Controlled-Benchmarking-Incident-Response-and-Recovery/46-safe-remediation-rollback-verification-and-postmortems.md)
