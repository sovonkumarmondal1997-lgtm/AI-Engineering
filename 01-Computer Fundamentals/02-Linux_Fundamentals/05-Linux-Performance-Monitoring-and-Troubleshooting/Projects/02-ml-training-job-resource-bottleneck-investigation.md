# Project 02 — ML Training Job Resource Bottleneck Investigation

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `05-Linux-Performance-Monitoring-and-Troubleshooting/`  
**Directory:** `Projects/`  
**Scheduled file:** 57/66  
**Version:** 1.0 — reviewed candidate; unconditional freeze withheld.  
**Estimated active learning:** 4–6 hours (excluding prerequisite remediation).  
**Equipment:** admitted ordinary-user Linux lab, Bash and standard utilities; GPU, cloud account and ML framework not required.

## 1. Engineering problem and learning outcomes

A training job completes fewer steps per second than expected. The accelerator appears intermittently idle. Is the job waiting for input, constrained by CPU allocation, stalled by memory pressure, reading from slow storage, waiting on the network, transferring data, synchronizing, or limited by accelerator computation? The engineering task is to identify what the evidence actually supports and design a discriminating experiment, not to raise utilization indiscriminately.

Build and investigate a five-record synthetic pipeline. Collect a matched baseline and revised measurement, preserve output correctness, quantify the change and document an independent verification. The sleep-based proxy demonstrates serial stage waiting; neither stage executes ML computation, reads a real training dataset, nor transfers tensors. An authorized existing training job is an optional separate route, not a requirement.

By completion you should be able to inventory the effective resource allocation, explain the training data path, calculate rates and speedup, correlate step progress with scoped measurements, reject competing hypotheses where supported, and defend a safe next experiment. Do not claim actual training, model quality, or GPU starvation from this proxy.

### Prerequisite admission

Reuse SC01–SC09, SC11 lesson 42 and SC12 lessons 45–46; Labs 01, 02, 05 and 06; Project 01 monitoring toolkit. Module 01 supplies Bash, quoting and exit status; module 02 supplies procfs, filesystem and resource-limit inspection; module 03 supplies data validation and checksum evidence; module 04 supplies interface/network diagnosis. Reuse Stage 0 CPU, memory, GPU, storage and performance concepts. Prior generated files do not establish your mastery.

| Diagnostic question | Required understanding |
|---|---|
| Why is 100% CPU on one core not whole-machine saturation? | Normalization and effective allocation; affinity/quota may differ from inventory. |
| Why is occupied VRAM not GPU activity? | Allocated bytes and sampled execution activity measure different quantities. |
| Why does sleep consume wall time without equivalent CPU time? | The process can wait without actively executing instructions. |
| Why is a dataset hash insufficient by itself? | Need correct output identity/count, scope, timing and reproducible conditions. |
| Can you modify cgroup limits or stop arbitrary jobs? | No; only authorized synthetic configuration; changes to real jobs require owner approval. |

Record pass/remediation/pending. If mandatory safety (G3) or live-lab (G4) admission is unresolved, perform only fixture calculations and planning. Do not award live mastery.

## 2. Safety and project contract

Prefer a disposable local Ubuntu LTS VM, recovery console, ordinary user, explicitly authorized private Linux-side directory. WSL2, native Linux or containers may be used for approved read-only work; do not infer physical host capacities from a guest. No production hosts, paid services, external network, root/sudo, arbitrary PID signals, kernel/cgroup changes, package installation by the script, raw disks, deliberate resource exhaustion, cache dropping, GPU stress or thermal/power changes.

Preflight: verify `id -u` is nonzero, `pwd -P` is the approved root, `df -Pk .` shows >64 MiB available and `df -Pi .` adequate inodes; inspect `free -h`, effective limits and owner-approved headroom. Verify all tools (`bash`, `awk`, `cmp`, `sleep`, `timeout`, `sha256sum`, `mktemp`, `date`, `mv`), versions and `/proc/uptime` readability. If unknown or denied, stop live work. Use GNU-compatible utilities; no dependency installation required. Use the stricter owner limits. For this project: one serial worker, five records per trial, nominal ≤1.5 s stage waiting plus small startup overhead, ≤4 s watchdog with ≤1 s escalation, ≤8 MiB active synthetic data and ≤8 MiB total evidence, up to three matched repetitions per condition, one collector group at a time, one-second sampling, at most three interval observations. Run separate authorized blocks for extra negative/overhead tests. Check actual file sizes and free capacity before each block. Do not suspend VM during sampling. Stop on unexpected pressure, temperature warnings, denied access, resource limit breach, unrelated-data exposure, loss of responsiveness or timeout. A watchdog cannot guarantee exit from uninterruptible kernel waits; escalate to the lab owner rather than signal unknown processes.

All raw evidence stays private; do not collect unrelated process arguments, hostnames, addresses, device serials, UUIDs, environment variables, credentials or personal paths in a published report. Redact before sharing; maintain separate digest for sanitized copies. Use scope labels and aliases. No real workload change without explicit owner agreement and rollback plan.

| ID | Requirement | Acceptance |
|---|---|---|
| R1 | Fixed workload and configuration | Five ordered IDs, one worker, same output oracle, same compute proxy duration |
| R2 | Inventory and baseline | CPU, RAM, storage, network, limits, GPU availability/status and measurement context |
| R3 | Stage timing and progress | Actual elapsed/CPU times, five stage rows, valid output and recorded status |
| R4 | Evidence-based investigation | At least two competing hypotheses and discriminating evidence; scope and uncertainty |
| R5 | Controlled comparison | Three successful trials per mode, one variable, median/range and throughput; no cherry-picking |
| R6 | Failure and recovery | Fault rejected, missing metrics explicit, rollback mode and cleanup verified |
| R7 | Report and defense | Raw private evidence, sanitized report, manifest, independent calculations and limitations |

## 3. Understand the workload before measuring

```text
Dataset/storage/network -> loader -> CPU preprocess -> RAM / batch queue
                                                    |
                                              host-to-device copy
                                                    v
                                    accelerator computation / synchronization
                                                    |
                                       completed step / progress / checkpoint

This project's serial proxy (no overlap, no actual GPU):
fixed record IDs -> loader sleep -> compute sleep -> deterministic output
                   200 or 50 ms    100 ms           done-01 ... done-05
```

A training step typically obtains a batch, transforms it, makes the data accessible to the compute device, calculates gradients and updates model parameters. Actual pipelines can overlap loading, copies and computation. For a serial pipeline step time is approximately the sum of stage times plus overhead; in a stable overlapped pipeline throughput may be limited by the slowest stage, plus contention, synchronization, fill and drain. Do not sum overlapping durations as if all were serial. CPU preprocessing can cause high single-core use, input reads can be served by page cache, remote reads can wait for latency, and accelerator kernels may be short or synchronization-heavy. Neither an idle device nor an occupied device proves the job is progressing. A host-to-device copy can be asynchronous; host enqueue time is not device completion time. Real diagnosis needs framework/device timeline and semantic validation appropriate to that framework; advanced profiling is downstream.

### Fixed experiment configuration

| Setting | Baseline | Revised |
|---|---:|---:|
| Input IDs / order | 01–05 | 01–05 |
| Worker count | 1 | 1 |
| Loader sleep per step | 0.20 s | 0.05 s |
| Compute sleep per step | 0.10 s | 0.10 s |
| Expected outputs | done-01 through done-05 | identical |
| Environment, script, collector policy | same | same |

Only the loader wait changes. This is an artificial causal intervention in the proxy, not a change to a storage device, GPU, model or training hyperparameter. Record the script hashes, utility versions, input/output digests, filesystem type, CPU affinity/quota, memory allocation, timestamp, run order, warm-up policy and background workload context. If conditions change materially, invalidate and repeat only after admission. Keep startup overhead in whole-trial timings; stage times are separate. No warm-up discard in the six reference trials; note cold-start/caching limits and if you choose a separately admitted warm-up, use the same policy for both modes.

## 4. Inventory and baseline worksheet

Use Project 01's reviewed collector for bounded resource observations, with `--count 1` or `--count 3` as documented in that project. Follow its actual interface, privacy rules and status handling; if it is not approved, use the read-only commands below or fixtures. Record the exact command, exit status, UTC start/end, scope and data source. Do not run every collector simultaneously. Commands below are alternatives to choose from, not a bulk script.

| Question | Read-only method (verify installed version) | Interpretation |
|---|---|---|
| Which CPUs are usable? | `lscpu`; `nproc`; selected `Cpus_allowed_list` from `/proc/self/status` | Guest topology, eligible logical CPUs; not guaranteed CPU time. |
| What is memory capacity? | `free -b`; selected `/proc/meminfo` fields | Host/guest available estimate, not cgroup headroom; RSS not total system memory. |
| How much filesystem space? | `df -Pk .`; `df -Pi .`; approved local `findmnt -T .` | Capacity and inode count, not device throughput. Redact mount/source. |
| What is network context? | `ip -s link show lo` or authorized specific interface | Cumulative counters; delta over actual seconds; loopback not external dataset traffic. |
| Is resource pressure visible? | `cat /proc/pressure/cpu /proc/pressure/memory /proc/pressure/io` (only readable files) | Recent trend plus total stall microseconds; host/guest scope. |
| What is effective allocation? | `cat /proc/self/cgroup`; inspect own controller paths after resolving mount and membership | Check v2 `cpu.max`, `cpu.stat`, `memory.current`, `memory.max`, `memory.events`, `cpuset.cpus.effective`, `io.stat`; v1 differs. |
| Is a supported GPU visible? | `command -v nvidia-smi`; authorized bounded vendor query below | Tool presence ≠ device access ≠ application compatibility. |

For cgroups, use `/proc/self/mountinfo` and `/proc/self/cgroup` privately to identify the matching controller mount/root and current group; do not blindly append a membership path to `/sys/fs/cgroup`. Read only own approved group and applicable authorized ancestor limits; record `max` as unlimited at that level, not proof of no parent cap. CPU quota/period gives nominal CPU-equivalent bandwidth, not physical cores. Compare `nr_throttled`, `nr_periods` and `throttled_usec` deltas on the same group; a throttled period fraction is not CPU utilization. `memory.current` and `memory.events` reflect cgroup accounting; distinguish local and hierarchical counters. A visible host memory total can exceed entitlement. If membership or ancestor visibility is uncertain mark pending.

### Collect baseline and correlate

1. Before running the proxy, collect an idle baseline with Project 01; record scope, sample counts, start/end times, CPU/memory/filesystem/network and optional I/O/PSI/GPU status. Retain a baseline evidence ID.
2. Run the primary timing trials without background collectors (section 6). Record actual output and progress; use idle observations only as context, not simultaneous evidence.
3. In a separately admitted diagnostic block, repeat one trial with a single collector group at one-second cadence. Use a second terminal in the same VM. Start the collector immediately before the trial; record exact start/end and actual overlap. A short revised trial may finish before the first interval; mark no aligned sample, do not extrapolate. Do not extend workload solely to fill a monitoring window. Stage timestamps use boot-relative seconds; record paired UTC and boot-relative anchor near collector start/end. If clock changes, scope mismatch or resolution prevent alignment, label inconclusive.
4. Compare like-for-like instrumented and uninstrumented runs only for an overhead check, not the primary causal comparison. Report individual trial differences as noisy; repeat only within admitted budget. A tiny proxy is dominated partly by startup and observer overhead; no production inference.

### Active observation options

| Command or source | What to record | Interpretation |
|---|---|---|
| `vmstat 1 4` | r, b, si/so, us/sy/id/wa/st; units from header/version | First report since boot for activity; next three interval rows. Run queue, blocked tasks, swap rates; wa is not per-job I/O latency. |
| `mpstat -P ALL 1 3` (optional sysstat) | aggregate and per-CPU activity categories | Only on approved lab; cap output for very large CPU count, else choose specific eligible CPU. One hot core may be hidden in mean. |
| `iostat -dxk -y 1 3` (optional, select approved device using installed syntax) | r/s, w/s, read/write KiB/s where version reports kB as 1024 bytes, r_await/w_await, aqu-sz, %util | `-y` omits since-boot initial report with interval; await includes queue+service; parallel device busy time not saturation. No physical I/O conclusion from proxy. |
| `pidstat -u -r -d -p PID 1 3` (optional) | %CPU, RSS, faults, disk read/write rates | `PID` is an explicitly verified owned live task, not literal text; parent shell does not necessarily account for children. Tiny proxy may end; no broad scan, no PID reuse. |
| Project 01 paired counters | actual elapsed, deltas, scope and status | Reject reset or missing data; do not silently convert unavailable to 0. |

Use `timeout` around optional commands only with suitable documented time budget (e.g. 6 s for a 3-interval sampler); no perpetual monitoring. Record unsupported command, permission denial, timeout or invalid field separately. A scoped diagnostic `ps -p PID -o pid,ppid,stat,rss,pcpu` is a snapshot; `%CPU` is lifetime average in common procps `ps`, not the current interval. Do not attach tracing to another task or rely on its lifetime through a short trial. Reuse Lab 05 only if explicitly admitted, separate from primary trials.

### Conditional GPU route (read-only)

No GPU is needed. If no authorized compatible GPU, mark `PENDING / BLOCKED` or `NOT APPLICABLE` to proxy and use Fixture D. If NVIDIA GPU is present and approved, resolve its local index privately, verify `nvidia-smi --help-query-gpu`, driver and application runtime compatibility with exact vendor release. Example for explicitly approved index 0 only:

```bash
timeout --kill-after=1s 3s nvidia-smi -i 0 --query-gpu=utilization.gpu,utilization.memory,memory.used,memory.total,temperature.gpu,driver_version --format=csv,noheader,nounits
```

This is one read-only sample; record UTC, device alias, driver/tool version, units and scope. At most three bounded samples, one second apart, with total GPU observation block ≤8 seconds; if queries are slow, stop earlier. Do not run if index 0 is not authorized. `N/A` is missing, not zero. CUDA compatibility displayed by driver tooling is not proof that a specific toolkit/framework is installed or works. For AMD, use the supported installed AMD SMI/ROCm SMI read-only query after checking exact version, driver and hardware docs; no assumed flags or direct equivalence to NVIDIA activity. On WSL, virtual GPU and container environments visibility and fields may differ. GPU activity describes sampled time with executing work, memory activity describes sampled read/write activity, and VRAM occupancy is used/total bytes. None is FLOPS, efficiency or training throughput. Actual application attribution requires isolated/authorized workload and device-stage evidence. Do not change clocks, power or drivers.

## 5. Build the bounded workload and trial runner

This implementation is deliberately Bash-only; the project does not require Python or framework knowledge. Save the two code blocks below as `proxy.sh` and `trial.sh` in a new approved private directory. These are learner implementation artifacts, not new curriculum-tree entries. Review every line, verify each script separately (`bash -n proxy.sh` and `bash -n trial.sh`), and record script hashes. Use no externally supplied command strings. The scripts assume a trusted private directory, not an adversarial multi-user filesystem; they do not replace manual admission.

```bash
# In an already admitted ordinary-user private lab root:
umask 077
PROJECT=$(mktemp -d "$PWD/training-proxy.XXXXXXXX") || exit 1
cd -- "$PROJECT" || exit 1
# Save the two scripts here before executing.
```

### `proxy.sh` — five fixed serial steps

```bash
#!/usr/bin/env bash
# Execute only after manual admission, in the new private trial directory.
set -u
export LC_ALL=C
umask 077
[[ $(id -u) != 0 ]] || { printf 'root refused\n' >&2; exit 2; }
[[ $# == 1 ]] || exit 2
case $1 in baseline) delay=0.20;; revised) delay=0.05;; fault) delay=0.20;; *) exit 2;; esac
# Require fresh directory: do not overwrite existing data or reports.
for f in input.txt expected.txt records.partial stages.partial records.txt stages.csv COMPLETE; do
  [[ ! -e $f && ! -L $f ]] || { printf 'existing path: %s\n' "$f" >&2; exit 2; }
done
# Literal, independent expected-output oracle; do not derive it from observed output.
printf '%s\n' 01 02 03 04 05 > input.txt || exit 1
printf '%s\n' done-01 done-02 done-03 done-04 done-05 > expected.txt || exit 1
printf 'id,start_boot_s,loader_end_boot_s,compute_end_boot_s\n' > stages.partial || exit 1
: > records.partial || exit 1
stamp() { local t rest; read -r t rest < /proc/uptime || return 1; printf '%s' "$t"; }
trap 'printf "interrupted; incomplete trial\n" >&2; exit 130' INT
trap 'printf "terminated; incomplete trial\n" >&2; exit 143' TERM
while IFS= read -r record; do
  t0=$(stamp) || exit 1
  sleep "$delay" || exit 1
  t1=$(stamp) || exit 1
  sleep 0.10 || exit 1
  t2=$(stamp) || exit 1
  if [[ $1 == fault && $record == 03 ]]; then continue; fi
  printf '%s,%s,%s,%s\n' "$record" "$t0" "$t1" "$t2" >> stages.partial || exit 1
  printf 'done-%s\n' "$record" >> records.partial || exit 1
done < input.txt
cmp -s expected.txt records.partial || { printf 'record contract failed\n' >&2; exit 1; }
awk -F, 'NR==1 {if($0!="id,start_boot_s,loader_end_boot_s,compute_end_boot_s") bad=1; next}
  NF!=4 || $1!=sprintf("%02d",NR-1) {bad=1}
  {for(i=2;i<=4;i++) if($i !~ /^[0-9]+([.][0-9]+)?$/) bad=1
   if($2>$3 || $3>$4 || (NR>2 && $2<prev)) bad=1; prev=$4}
  END {exit (bad || NR!=6)}' stages.partial || { printf 'stage contract failed\n' >&2; exit 1; }
mv -- records.partial records.txt && mv -- stages.partial stages.csv || exit 1
printf 'validated fixed records and stage schema\n' > COMPLETE || exit 1
```

The first uptime field is boot-relative seconds (includes suspend); each stage is bracketed by reads, normally displayed at centisecond resolution. No suspend allowed; differences are approximate and include command/shell overhead, not exact `sleep` durations. `sleep` yields execution while waiting; it does not model real preprocessing CPU work or physical disk access. The literal expected output is an oracle independent of observed rows; the fault mode omits record 03 on purpose. `cmp -s` checks byte identity and `awk` validates ordered IDs, numeric monotonic timestamps and row count. A failed or interrupted trial lacks a valid COMPLETE contract. `COMPLETE` only indicates the inner workload validated; the wrapper status and manifest must also pass. Neither a marker nor an exit code alone suffices.

### `trial.sh` — timing, deadline and evidence

```bash
#!/usr/bin/env bash
set -u
export LC_ALL=C
umask 077
[[ $(id -u) != 0 && $# == 1 ]] || exit 2
case $1 in baseline|revised|fault) ;; *) exit 2;; esac
# Run from admitted project root, with reviewed proxy.sh in that root.
[[ -f proxy.sh && ! -L proxy.sh ]] || exit 2
root=$PWD
trial=$(mktemp -d "$root/trial-$1.XXXXXXXX") || exit 1
printf '%s\n' "$trial"
cd -- "$trial" || exit 1
printf '%s\n' "$1" > mode.txt || exit 1
date -u +%FT%TZ > start.utc || exit 1
TIMEFORMAT='%3R,%3U,%3S'
{ time timeout --kill-after=1s 4s bash "$root/proxy.sh" "$1" > stdout.txt 2> stderr.txt; } 2> timing.csv
rc=$?
printf '%s\n' "$rc" > exit-status.txt || exit 1
date -u +%FT%TZ > end.utc || exit 1
[[ $rc == 0 && -f COMPLETE ]] || { printf 'incomplete trial\n' >&2; exit 1; }
cmp -s expected.txt records.txt || exit 1
# Include only known small evidence files; no self-referential hash.
sha256sum mode.txt input.txt expected.txt records.txt stages.csv COMPLETE start.utc end.utc timing.csv stdout.txt stderr.txt exit-status.txt > SHA256SUMS || exit 1
sha256sum -c SHA256SUMS > /dev/null || exit 1
```

`TIMEFORMAT` is Bash's timing format; `%3R`, `%3U`, `%3S` emit elapsed, user and system seconds with three decimals. The outer timed command includes the watchdog and its child workload, startup, validation and logging; it does not include the later manifest or overall project setup. Not a pure model CPU measure. The deadline bounds ordinary execution: GNU `timeout` typically returns 124 on timeout, 137 if killed with SIGKILL; distinguish other failures and record raw exit codes. The wrapper returns 1 on incomplete trial. It never launches a detached worker. If interrupted, inspect the lab with the owner and verify no owned trial processes remain; do not kill unrelated processes. `mktemp` creates a unique trial directory; earlier valid bundles remain intact. A checksum is an integrity check against accidental change, not authenticity, access control or proof that a measurement is correct. Keep successful and failed directories; do not silently remove outliers.

## 6. Conduct the controlled experiment

In the admitted project directory, after saving scripts:

```bash
bash -n proxy.sh && bash -n trial.sh
sha256sum proxy.sh trial.sh > scripts.sha256
# Stop if either syntax/hash step fails.
# Run each command separately, inspect status and headroom before continuing:
bash trial.sh baseline
bash trial.sh revised
bash trial.sh baseline
bash trial.sh revised
bash trial.sh baseline
bash trial.sh revised
```

The printed directory is the trial ID. The alternating order reduces (but does not remove) time/order bias. Do not pool successful trials with the diagnostic or fault block. Record failure if any run does not pass; do not report a completed six-run comparison unless three valid trials exist in each condition. Any rerun requires separate admission and a documented reason; keep failed evidence. Use no root or stress tools. Before and after each run check responsiveness and resource headroom.

### Verify each bundle independently

Enter the exact newly printed trial directory after confirming it is inside the private project root. Execute the following only for a successful trial:

```bash
sha256sum -c SHA256SUMS
cmp -s expected.txt records.txt; printf 'cmp status=%s\n' "$?"
printf '%s\n' done-01 done-02 done-03 done-04 done-05 | cmp -s - records.txt
printf 'independent oracle status=%s\n' "$?"
wc -l records.txt stages.csv
cat timing.csv exit-status.txt
awk -F, 'NR>1 {printf "%s loader_ms=%.0f compute_ms=%.0f step_ms=%.0f\n",$1,1000*($3-$2),1000*($4-$3),1000*($4-$2)}' stages.csv
```

Expect 5 record lines, 6 CSV lines including header, zero exit and matching checksums. Use actual elapsed from `timing.csv`; reject empty/nonfinite/nonpositive elapsed and invalid CPU fields. Compare input and record hashes across all six trials, not entire manifests (timestamps differ). Read the independent oracle literally, not from the actual output. Inspect per-stage results; if timestamp precision yields zero or suspicious intervals, flag resolution limitations. Record observer conditions. Verify `scripts.sha256` from root after trials. Do not publish a successful comparison when any required validation fails.

### Worked example (ILLUSTRATIVE / CALCULATED, not measured)

| Metric | Baseline | Revised |
|---|---:|---:|
| Serial ideal stage sum | 200 + 100 = 300 ms | 50 + 100 = 150 ms |
| Five ideal steps | 1.50 s | 0.75 s |
| Ideal throughput | 5 / 1.50 = 3.333 steps/s | 5 / 0.75 = 6.667 steps/s |
| Ideal loader fraction | 200/300 = 66.67% | 50/150 = 33.33% |

Speedup = 1.50/0.75 = 2×; elapsed reduction = (1.50−0.75)/1.50 ×100 = 50%; throughput increase = (6.667−3.333)/3.333 ×100 ≈100% (use unrounded values). Do not call this a 100% time reduction. Illustrative timeline:

```text
baseline [loader....................][compute..........] 300 ms
revised  [loader.....][compute..........]                150 ms
          each dot represents roughly 10 ms of waiting
```

Actual full-trial times include overhead. For example, illustrative baseline 1.55, 1.53, 1.57 s → median 1.55, range 1.53–1.57; revised 0.80, 0.78, 0.82 s → median 0.80, range 0.78–0.82. Median-time speedup = 1.9375×; elapsed reduction ≈48.39%; rates 5/1.55 ≈3.226 and 5/0.80 = 6.25 steps/s. With fixed work the median rate corresponds to rate at median time. Report all three times, median and min/max, not a production p95 from three trials. A range is not a confidence interval. A difference within noise is inconclusive. If user+sys=0.030 s and elapsed=1.55 s, single-CPU-equivalent time share = 1.94%; this is for the timed command tree and is not system-wide utilization, cgroup entitlement or accelerator activity.

| Run | Mode | Wall s | User s | Sys s | Steps valid | Rate steps/s | Input/output hashes match? | Evidence ID |
|---|---|---:|---:|---:|---:|---:|---|---|
| 1–6 (one row each) | | | | | | | | |

Sort each group's three elapsed values numerically, choose middle; retain minimum and maximum. Compute rates from validated fixed work only. Repeat arithmetic independently in a worksheet or shell `awk`; do not silently discard failed runs. For stage durations use `stages.csv`; average the five loader/compute stage durations per run, and explain difference from full wall time. Compare a recorded idle baseline and any genuinely aligned active metrics with their evidence IDs; no aligned interval means pending. A shorter stage proxy is not proof of a faster real data pipeline.

## 7. Interpret resource evidence and competing hypotheses

Use the roadmap's simulated Fixture A and D below; do not merge them into a single run or combine their GPU values with observed CPU timings. The rows are fictional independent scenarios; matching timestamp/workload/identity is required for real attribution.

### Fixture A — simulated system measurements

Four entitled logical CPUs, 8 GiB RAM, one fictional disk; each row is a one-second observation. Busy excludes idle and iowait; progress is synthetic records/s.

| Scenario | CPU busy % | hottest core % | r | b | available MiB | swap in/out KiB/s | IOPS | await ms | queue | progress/s |
|---|---:|---:|---:|---:|---:|---|---:|---:|---:|---:|
| baseline | 25 | 40 | 1 | 0 | 5000 | 0/0 | 100 | 2 | 0.2 | 100 |
| serial | 26 | 100 | 1 | 0 | 4980 | 0/0 | 100 | 2 | 0.2 | 45 |
| I/O | 12 | 25 | 1 | 5 | 4980 | 0/0 | 200 | 25 | 5.0 | 30 |
| memory | 55 | 80 | 3 | 2 | 150 | 4096/2048 | 400 | 8 | 3.2 | 20 |

Serial case suggests CPU-bound single-thread or serialization despite low aggregate use. I/O case suggests investigate blocked tasks, storage latency and progress; 200 IOPS × 0.025 s = 5 mean outstanding requests under compatible stable averages. Memory case suggests memory pressure and paging but does not prove leak. Need RSS trend, cgroup events/PSI and workload phase. If 200 IOPS each 4 KiB (extra illustrative assumption), throughput = 800 KiB/s, not automatically high/low; actual throughput requires byte counts. A separate network example: 12,500,000 byte receive delta over 2 s ×8/2 = 50 Mbit/s decimal; cannot infer network bottleneck without entitlement, latency/errors, and progress. For PSI total delta 300,000 μs over 10 seconds =3% stall time; `some` means at least some tasks stalled, not CPU utilization. System-level CPU `full` is undefined and may be zero for compatibility. Negative counter delta requires invalid/reset status, not negative resource use.

### Fixture D — simulated accelerator pipeline

| Sample | GPU activity % | memory activity % | used/total MiB | temp °C | loader ms | compute proxy ms |
|---|---:|---:|---|---:|---:|---:|
| 1 | 10 | 5 | 4096/8192 | 55 | 200 | 100 |
| 2 | 90 | 30 | 4096/8192 | 56 | 200 | 100 |
| 3 | 20 | 8 | 4096/8192 | 56 | 200 | 100 |
| 4 | 55 | 15 | 4096/8192 | 57 | 50 | 100 |
| 5 | 65 | N/A | 4096/8192 | 57 | 50 | 100 |

Equal nominal one-second polls; activity is vendor-style sampling, not precise one-second FLOPS. Baseline mean displayed activity (10+90+20)/3=40%; revised (55+65)/2=60%; occupancy 4096/8192=50% both. Revised mean memory activity =15% over one valid sample, not (15+0)/2. Very few samples, no robust causal inference. Temperature alone not proof of thermal throttle; check device-specific limits and actual throttle reasons, do not induce heating. Loader delay hypothesis is supported by stage values in the fictional serial model, not evidence of a real accelerator.

### Fixture B — simulated cgroup alternative

A 0.5 CPU equivalent quota (`50000 100000` μs), 20 counted enforcement periods with 10 newly throttled → 50% of counted periods throttled; memory 448 MiB of 512 MiB limit, nominal difference 64 MiB, not guaranteed allocatable. Memory `some` stall 3%, `full` 0.2% over a matched 10-second window; no new OOM kill. Could explain sluggish preprocessing despite a mostly idle physical host. Need scoped progress, per-process CPU time, affinity and ancestor limits. Do not change quotas to test this on a real host.

### Hypothesis/evidence matrix

| Hypothesis | Evidence expected if true | Discriminating test or safe next action | Disconfirming or uncertain evidence |
|---|---|---|---|
| Loader wait / preprocessing | loader duration dominates, device waits for batches | change only loader sleep in proxy; for real job measure data-ready timestamps | unchanged step rate, compute still limiting, stage overlap |
| Serial CPU / quota | hottest eligible core busy, runnable worker, throttling increments | compare scoped CPU time and quota counters with slow steps | low CPU time alone ambiguous; no scoped counters |
| Memory pressure | reduced headroom, reclaim/PSI, swap activity, faults | compare scoped memory events and progress; reduce synthetic working-set demand only if admitted | cache use alone not leak; no pressure doesn't prove ample bandwidth |
| Storage I/O | read delay, queue and await, matching task read progress | compare read phase and approved device counters; same data/cache conditions | cached read, unrelated device traffic, no aligned sample |
| Network input | remote input wait, transport latency/errors, throughput limitation | inspect existing authorized dataset endpoint logs/counters, no load test | loopback evidence not remote network evidence |
| H2D transfer / synchronization | long copy or wait span, gaps in device timeline | owner-approved existing trace, match batch and device completion; defer detailed profiling | host enqueue timings not actual completion |
| Accelerator compute | compute dominates, device consistently busy in relevant scope | compare same model/batch and completion timeline, no hardware changes | low activity may be sampling aliasing, shared work, CPU bottleneck |

For the proxy, the only manipulated variable is wait duration; verify stage timestamps and same output. If revised wall time drops consistently, supported finding is that reducing the configured serial wait reduced elapsed time **of this proxy under tested conditions**. Do not claim storage, data loader, CPU, GPU or model improvement. For actual job, distinguish symptom, hypothesis, contributing factor, verified finding and remaining uncertainties. At least two alternative hypotheses must be discussed even if untestable; state what evidence would distinguish them. Never invent missing data.

## 8. Safe remediation, rollback and independent acceptance

The synthetic remediation is selecting `revised`; it changes no persistent system configuration. Preserve the baseline script, manifest and output. A real remediation needs authorization, exact changed setting, backup, known-good state, rollout/recovery owner, workload-specific error/quality veto, resource budget and rollback trigger. Increasing data-loading workers may increase throughput but consume RAM, process slots, file descriptors, CPU and disk bandwidth. Prefetching and pinned memory trade memory pressure against potential copy overlap. Batch changes alter compute demand and can change optimization semantics; do not change batch size merely to improve utilization. Caching introduces memory/disk cost, data rights, staleness and cold/warm differences. If output correctness regresses, reject speed gains and revert. Do not apply any real tuning prescription from synthetic results.

Run the following in a separate admitted block. The injected fault skips a record; no valid complete report should exist. Earlier valid evidence must remain intact. Record wrapper status and inspect the printed trial directory. Then select baseline again, check five records and compare against the previous baseline range, treating noise honestly.

```bash
bash trial.sh fault
printf 'fault wrapper status=%s\n' "$?"
# Expected nonzero; inspect its exit-status.txt, stderr.txt, and partial files.
# Verify no COMPLETE or SHA256SUMS in the fault directory.
# Verify earlier successful manifests still pass independently.
bash trial.sh baseline
```

Rollback here is restoration of the original selected mode, not restoring a modified OS setting. Expect valid original output and comparable timing, not bit-for-bit identical elapsed time. If resource conditions differ, report rollback functional success but performance verification inconclusive. Check no child from your own trial is still running; do not scan unrelated processes or signal by broad pattern. Keep evidence in private directories. After retention decision, inspect exact generated files, remove only those you own and no longer need, then `rmdir` the empty known trial directory. No recursive deletion. Record what was retained, removed, unresolved and whether resources returned to baseline. The trial runner creates no sockets or persistent service changes.

### Required acceptance tests

| Test | Method | Expected evidence |
|---|---|---|
| A1 Valid baseline and revised modes | 3 paired runs, check exit and manifests | 6 complete bundles, same five ordered outputs |
| A2 Independent oracle | compare against literal five IDs, count lines | exact output, not a self-derived checksum only |
| A3 Timing schema | inspect 5 monotonic stage intervals and timing fields | valid numeric values, explicit scope and units |
| A4 Invalid argument | `bash trial.sh invalid` in root | nonzero, no trial created |
| A5 Missing record fault | run fault mode | nonzero, no complete manifest; earlier valid reports survive |
| A6 Missing GPU or optional tool | document absence or unsupported state | blank value with status, no fabricated zero |
| A7 Comparison arithmetic | calculate medians, ranges, rates independently | correct denominators and labels |
| A8 Alternatives | use fixtures A/B/D and scoped actual observations | ≥2 competing hypotheses, at least one distinguishing test each |
| A9 Rollback | return to baseline, verify output and conditions | original config selected; performance status recorded |
| A10 Timeout and cleanup | inspect owned trial after watchdog failure if safely reproducible; otherwise mark pending | no orphaned owned workers, incomplete bundle, no earlier data overwritten |

For a deliberately bounded watchdog test without modifying the project source, run a separately approved tiny `timeout 0.1s sleep 0.2` and record status (normally 124), then verify it ended. This checks tool behavior, not full wrapper interruption; full end-to-end interrupt handling is a separate gate. Do not force a real workload to time out or introduce indefinite sleeps. If a necessary check cannot be executed, use an explicitly simulated case and keep live gate pending.

## 9. Performance and resource-efficiency report

Use this report template. The findings must reference evidence IDs; retain raw private data and a sanitized public version separately. Evidence labels: OBSERVED (executed), DOCUMENTED (manual), ILLUSTRATIVE (example), SIMULATED (fixture/proxy semantics), RECORDED (provenanced external data), CALCULATED (derived), ESTIMATED (planning), HYPOTHESIS, VERIFIED FINDING, PENDING / BLOCKED. A live execution of the proxy is OBSERVED timing of a SIMULATED training pipeline, not actual ML training.

```text
Title / date / author / run IDs:
Problem and success criterion (five ordered records):
Environment and authorization; tool/script versions:
Effective CPU, RAM, storage, interface, GPU and cgroup scope:
Dataset manifest (fixed IDs; input hash; expected-output hash):
Workload configuration and run order; observer and warm-up policy:
Raw/private evidence inventory and sanitized report manifest:
Idle baseline and aligned active observations (units/windows/status):
All six trial rows; stage durations; median/range; rate; speedup:
Output correctness verification and negative test results:
Hypothesis | supporting evidence | contrary evidence | discriminating test:
Verified finding limited to scope; uncertainty and unresolved metrics:
Remediation/rollback and functional/performance regression checks:
Resource/cost assumptions and trade-offs:
Cleanup and retention record:
Next experiment and stop/escalation conditions:
```

For resource records reuse Project 01 schema `timestamp,scope,metric,value,unit,window,source,status,evidence_id`. Record observed coverage and overlap with stage times, not just snapshots. Metric unavailable = empty value and explicit reason. For real-device observations maintain a separate table with device alias and compatibility matrix. An optional actual training route requires a known small authorized job, existing compatible environment, fixed dataset/model/seed/batch/precision/worker settings except the one planned variable, expected output semantics and workload-specific quality tolerance, repeated comparable trials, model owner signoff and no new spending. The same number of completed steps is insufficient for model quality. Floating-point and nondeterminism may require a documented tolerance rather than byte-identical checkpoint; no framework design is taught here. If that route is unavailable, the proxy plus fixtures satisfies the conceptual project scope; do not make live GPU claims.

### Cost reasoning (CALCULATED, illustrative only)

At a hypothetical fixed ₹120/hour allocation billed proportionally to active time, a 1.50 s job costs ₹120 × 1.50/3600 = ₹0.05; 0.75 s costs ₹0.025. These are illustrative, not a provider price or actual bill. In reality minimum billing, idle reservation, retries, startup, storage/network and quality can dominate. Compare cost per valid completed unit = total attributed cost / valid completed units; if failed/retried work increases cost or accuracy falls, apparent speedup can be misleading. Reducing elapsed time does not prove lower energy or cloud cost. For infrastructure decisions measure actual allocation-hours, utilization, data and service charges, and verified successful outcomes. Do not purchase resources for this project.

## 10. Deliverables, mastery and downstream handoff

Submit a private lab artifact set (not a change to the curriculum project tree): reviewed `proxy.sh`, `trial.sh`, script hashes, fixed input/oracle manifest, baseline and resource observations, successful and failed trial bundles, normalized observations and availability statuses, stage-flow diagram, hypothesis/evidence matrix, independent checks, sanitized before/after report and cleanup ledger. Include all tests, including failures and pending cases; the report should allow another learner to reproduce your investigation from a fresh admitted directory. No hidden raw data or unverifiable claims in a public portfolio.

| Assessment | Points | Evidence |
|---|---:|---|
| Admission and reproducibility | 20 | authorization, exact environment, versions, hashes and safety |
| Fixed-work correctness and timing | 25 | independent output oracle, 6 valid trials, stage times |
| Resource and metric interpretation | 20 | scoped CPU/memory/I/O/network/limits; GPU fixture or optional evidence |
| Causal reasoning and arithmetic | 20 | matched conditions, alternatives, median/range, uncertainty |
| Recovery and technical defense | 15 | fault/rollback, cleanup, report and explanation |

Proposed project rubric: ≥80/100 and all safety, correctness, evidence-integrity and recovery gates must pass for full practical acceptance; check against the final `Projects/project-acceptance-criteria.md` when available. This threshold is a design choice, not a verified upstream requirement. Hardware-dependent evidence may be simulated for conceptual learning; no automatic live acceptance. Do not award a pass for a completed guide or self-reported score. Retake failed checks after remediation with independent evidence.

Independent mastery prompts (answer without AI first):

1. Draw the stage flow and explain why a busy GPU need not mean efficient training.
2. Calculate the new step rate if loader=120 ms and compute=80 ms in a serial toy model. Compare to the 300 ms baseline; explain why an overlapped pipeline differs.
3. Given 0.5 CPU entitlement, rising throttled periods and low host CPU, choose an investigation path without changing quotas.
4. Explain how you would distinguish storage queueing from remote data latency and CPU preprocessing.
5. Explain why a GPU field marked N/A and an unavailable aligned sample cannot be treated as zero.
6. Demonstrate independently that a missing record fails the output contract and prior valid evidence survives; explain rollback.
7. Defend your own report: show exact measurements, independent arithmetic, unchanged output, what was not verified, and the next smallest safe experiment.

Self-check for Q2: serial ideal step=200 ms; 5 steps/s; baseline 3.333 steps/s; ideal speedup 1.5×; time reduction 33.33%; no actual training claim. For other questions use the evidence matrix, not memorized universal thresholds. Ask a reviewer to change an illustrative input or present a new scenario; explain your reasoning without repeating the same diagnosis.

Handoff: Project 03 reuses scope, timing discipline, evidence IDs, alternative hypotheses and before/after checks for mock inference request outcomes. Module `06-Integrated-Capstone-and-Linux-Readiness/` reuses the investigation report, independent evidence and cleanup artifacts; no automatic capstone pass. Later ML, MLOps, SRE, data and AI infrastructure courses extend this into framework profiling, distributed training, production telemetry and deployment, outside the present scope.

**Completion state:** learning material candidate only. Learner execution, prerequisite freeze, full compatibility and independent assessment remain subject to verification.
