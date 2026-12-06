# Lab 02 — Identify CPU-bound vs. I/O-bound synthetic workloads

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `05-Linux-Performance-Monitoring-and-Troubleshooting/`  
**Scheduled file:** 48/66 · Laboratory 02/08  
**Status:** Reviewed design candidate; live admission, verification and freeze gates remain separate.  
**Estimated active study time:** 2–3 hours (planning estimate, excluding prerequisite remediation).

## 1. Purpose, outcomes and learning path

In Lab 01 you established a baseline. In this lab you ask a more useful engineering question: what limits the rate at which a particular task produces correct results? You will compare a tiny checksum task with a paced version that waits between the same units of work. You will also inspect a small regular-file read and analyze a fictional storage-limited workload. These activities are deliberately different: the first two teach CPU time versus elapsed time, the third teaches the distinction between file access and physical I/O, and the fictional data teaches storage bottleneck reasoning without creating a real storage incident.

By completion, you should be able to define a workload and its correctness contract; predict its CPU and waiting signature; collect bounded measurements from the same resource scope; distinguish wall, user and system time; calculate progress rates and approximate storage queue depth; identify competing hypotheses; vary one workload parameter while preserving output; explain why cache, scheduling, memory pressure and resource limits can change results; and independently validate, document and clean up the experiment.

**Learning route:** prerequisite check → safety admission → predict → baseline → warm-up → three short trials → compare → fixture analysis → one-variable test → independent replay → verification and cleanup. Do not treat completing the commands as mastery. If live work is not admitted, follow the offline route; record live skills as pending.

### 1.1 Prerequisites and curriculum connections

Reuse Stage 0 CPU execution, memory hierarchy, storage, OS processes, scheduling and system-performance foundations. Reuse Module 01 Bash quoting, functions, exit status, process ownership, `wait`, job control and shell timing; Module 02 filesystem and cgroup inspection; Module 03 structured reports, hashes and safe staging; Module 04 measurement scope and network awareness. Review the original lessons 01–16, 21 and 34 rather than reteaching them. Lesson numbers are identifiers, not a replacement for the roadmap's displayed subcategory order.

| Reference | What to recall before starting |
|---|---|
| [Lab 01](01-collect-cpu-memory-disk-and-network-baseline.md) | Baseline, evidence schema, counter resets, privacy and overhead |
| [01 — Resource model](../SC01-Performance-Fundamentals-and-System-Baselines/01-resource-model-cpu-memory-storage-network-and-accelerators.md) | Capacity, utilization, saturation and errors |
| [02 — Measurement](../SC01-Performance-Fundamentals-and-System-Baselines/02-measurement-baselines-units-sampling-and-observer-overhead.md) | Intervals, warm-up, units and repeatability |
| [03 — Load](../SC01-Performance-Fundamentals-and-System-Baselines/03-uptime-w-load-average-and-linux-pressure.md) | Runnable and uninterruptible tasks |
| [11 — vmstat](../SC03-CPU-Memory-and-System-Activity-Monitoring/11-vmstat-memory-paging-run-queue-and-io-wait.md) | Initial versus interval samples |
| [12 — pidstat](../SC03-CPU-Memory-and-System-Activity-Monitoring/12-pidstat-per-process-cpu-memory-and-io.md) | Per-task accounting and scope |
| [13 — mpstat](../SC03-CPU-Memory-and-System-Activity-Monitoring/13-mpstat-per-core-utilization-and-cpu-imbalance.md) | Aggregate versus per-core CPU activity |
| [15 — iostat](../SC04-Storage-IO-Open-Files-and-File-Descriptors/15-iostat-device-latency-utilization-and-throughput.md) | Request rate, await and queue size |
| [21 — time](../SC06-System-Call-Tracing-Profiling-and-NUMA/21-time-real-user-system-and-repeatable-measurements.md) | CPU-seconds versus elapsed time |
| [24 — cgroups](../SC07-Resource-Limits-and-Pressure-Monitoring/24-cgroup-resource-limits-cpu-memory-and-oom-events.md) | CPU entitlement and throttling |
| [25 — PSI](../SC07-Resource-Limits-and-Pressure-Monitoring/25-proc-pressure-cpu-memory-io-and-pressure-stall-information.md) | Stall-time accounting |
| [34 — Workload classification](../SC09-Resource-Bottlenecks-and-Process-Failure-Diagnosis/34-cpu-bound-memory-bound-io-bound-and-network-bound-workloads.md) | Candidate resource bottlenecks and discriminating tests |

**Entry check (answer without AI or notes):** Why can one busy logical CPU be only 25% of a four-CPU allocation? Why can a read succeed with no new physical disk read? What distinguishes an elapsed second from a CPU-second? What would a D-state sample mean, and why would it not prove disk failure? How will you stop only your own finite workload? If you cannot explain these, revise the relevant lesson and Lab 01 before execution. Prior file generation is not evidence of prerequisite mastery.

## 2. Environment, tools and mandatory admission

Use the roadmap's Tier B authorization (owned synthetic processes and files) in a disposable local Linux VM with an ordinary user, console recovery and private Linux-side workspace. Tier D is required for actual storage benchmarking and belongs to lesson 44, not this lab. Do not perform a load experiment on your primary system, shared server, customer host or production service. No GPU, cloud account, paid API, privileged utility or hardware purchase is required. WSL/container observations may be useful for read-only work but do not automatically authorize live synthetic load; use the offline route when admission is incomplete.

| Tool | Purpose | Availability and failure treatment |
|---|---|---|
| Bash, `time -p`, `sha256sum`, `sleep`, `cmp`, `dd`, `wc` | Workload, timing and output checks | Required for live guided route; trusted local utilities only |
| `timeout`, `mktemp`, `date`, `ps`, `id`, `df`, `free`, `vmstat`, `awk` | Bounds, evidence and baseline | Required; check installed help and version |
| `pidstat`, `iostat`, `mpstat` (sysstat) | Optional task/device/per-core interval views | Missing or denied = pending, not zero; do not install automatically |
| `/proc/pressure/*`, `/proc/PID/io`, `/proc/PID/status`, cgroup v2 | Optional scope and stall evidence | Read only; permission and kernel dependent |
| `findmnt`, `lsblk` | Map private file to filesystem/device | May show virtual or stacked storage; no raw-device access |

### 2.1 Safety envelope and stop criteria

Apply the more restrictive owner or roadmap limits. Before running anything, confirm available VM/cgroup headroom, eligible CPUs, device thermal safety under ordinary small tasks, filesystem type, over 64 MiB writable free space, sufficient inodes and private local storage. If unknown, skip load. A single worker at a time; checksum commands execute serially. One bounded collector group at a time. Use at most one 1 MiB read fixture plus the tiny text fixture, and keep total active workload data under 8 MiB, private evidence under 8 MiB. Proposed per-file output cap 64 KiB using the dedicated child shell's Bash file-size limit (verify local units and filesystem); inspect cumulative sizes between runs. No external network traffic, cold-cache manipulation, `sudo`, arbitrary cgroup writes, raw device reads/writes, swap forcing, stress tools or intentional D-state induction. No large input generation, `yes` loops, unbounded sampling or concurrent workload workers. Nominal target under three seconds per run; 5-second external TERM request for the worker. A TERM deadline does not guarantee termination of uninterruptible tasks. Stop for unexpected pressure, thermal warning, permission failure, unexplained scope, timeout, loss of responsiveness, evidence-budget breach, checksum mismatch or lost ownership. Do not repeat a failed or stopped experiment blindly.

Keep a private record of owner authorization, console/recovery access, date, resource budget, environment, known-safe state, commands, stop conditions and how to return to the baseline. If a process persists after its expected completion or watchdog, stop the lab, preserve relevant evidence and escalate to the lab owner; do not use broad process matches, negative PIDs, force-kill, reboot or security-policy changes. Finish or reap each owned child before proceeding. A natural finite completion is the preferred cleanup.

### 2.2 Evidence contract

- OBSERVED: actual executed observation with command, timestamps, status, version and scope; synthetic input can have observed timing, but that is not production performance.
- DOCUMENTED: tool semantics; ILLUSTRATIVE: explanatory invented values; SIMULATED: fictional resource or wait mechanism; RECORDED: genuine supplied recording with provenance (none supplied here); CALCULATED: arithmetic from explicitly stated inputs; ESTIMATED: planning estimates.
- HYPOTHESIS: testable explanation; VERIFIED FINDING: corroborated within stated scope by an independent discriminating test; PENDING/BLOCKED: not measured or not supported.

Never turn missing measurements into zeros. Preserve raw data privately, publish only sanitized data. The guided sleep proxy is a simulated wait mechanism even if timing is genuinely OBSERVED. A hash of evidence proves file integrity against a saved manifest, not authenticity or causal correctness.

## 3. Experimental design: fixed work, variable waiting

A CPU-bound phase is limited by available computational service. A storage-bound phase is limited by storage service or access latency under the specified workload. A task that spends time sleeping is waiting but does not request storage I/O during that sleep. Use the same eight deterministic record IDs and digests for the principal comparison; the only planned difference is delay per record.

```text
fixed input -> serial checksum -> record ID + digest -> repeat eight times
                    |                  |
                    |                  +-- verify exact count and bytes
                    +-- optional fixed sleep before next record
                         (waiting proxy, not disk access)

         baseline ----> A: no pacing ----> B: 0.25 s pacing
                                     \---> C: 0.10 s pacing (one change)
         separately: tiny regular-file read -> possible cache hit
```

| Condition | Work contract | Predicted signature, not guaranteed |
|---|---|---|
| A compute candidate | Eight hashes of same private small text file | Less elapsed waiting; startup overhead may dominate; CPU time small |
| B waiting proxy | Same eight hashes, each preceded by 0.25 s sleep | Roughly 2 s of nominal sleep plus execution overhead, low CPU/elapsed ratio |
| C revised proxy | Same hashes, each preceded by 0.10 s sleep | Nominal sleep 0.8 s; lower elapsed time if other conditions remain stable |
| R optional read | Same eight hashes of 1 MiB regular file, no pacing | Reads may be cached; higher logical bytes than A, physical bytes unknown |

The main comparison is A vs B and B vs C. R is a different workload and must not be used as a same-input speedup comparison. With such small data, there is no guarantee that A is detectably CPU-bound, and no guarantee that any interval collector catches it. Report inconclusive rather than growing the load or making a false claim. Timing measures the workload wrapper, including hash subprocesses and sleeps; monitor overhead and scheduling are possible confounders.

**Prediction worksheet (complete before commands):** For A, B, C, R, predict wall time, CPU time direction, CPU ratio, expected progress, likely run/blocked state, expected read accounting, and what evidence would disprove the prediction. Write down the intended filesystem, cgroup, clock, cache state (unknown/warm observation), data hash, eligible CPU count, collector, and acceptable output contract.

## 4. Guided activity A — prepare workspace and fixed input

Run the following only after manually satisfying §2, in a new ordinary-user Bash shell at an approved writable local lab root. The `exit` guards close this dedicated shell on failure. No arbitrary cleanup paths are accepted. Do not reuse a directory with old outputs. Keep a written admission note; the code does not prove isolation or thermal safety.

```bash
set +e
if [ "$(id -u)" -eq 0 ]; then printf 'BLOCKED: root shell\n' >&2; exit 1; fi
umask 077
export LC_ALL=C
for cmd in bash timeout mktemp date sha256sum sleep cmp dd wc awk ps df free vmstat cat; do
    command -v "$cmd" >/dev/null || { printf 'BLOCKED: %s missing\n' "$cmd" >&2; exit 1; }
done
pwd -P; df -Pk .; df -Pi .; free -b
# STOP here if manual admission or headroom is not satisfied.
read -r -p 'Admission checked; type ADMITTED: ' answer
[ "$answer" = ADMITTED ] || exit 1
LAB=$(mktemp -d "$PWD/linux05-lab02.XXXXXXXX") || exit 1
cd -- "$LAB" || exit 1
printf 'synthetic performance fixture\n' > small-fixture.txt || exit 1
sha256sum small-fixture.txt > input.sha256 || exit 1
sha256sum -c input.sha256 || exit 1
printf 'Private workspace: %s\n' "$PWD"
printf 'scenario\ttrial\tstarted_utc\tended_utc\tworker_status\tcollector_status\n' > status.tsv
printf 'scenario\ttrial\treal_s\tuser_s\tsys_s\trecords\n' > timing.tsv
```

Record the exact version of Bash (`bash --version`), Coreutils (`sha256sum --version`, `timeout --version`), procps (`vmstat -V`, `ps --version`), and sysstat (`pidstat -V`, `iostat -V`, if present). Check local manuals and capture failures separately. Use Lab 01's inventory and evidence schema; do not collect broad process listings, environmental secrets, user names or hardware serials. Record new scope/entitlement if the environment has changed. Use the same VM/namespace throughout. Inspect the local filesystem mapping with `findmnt -T .` if supported. Do not assume a virtual device maps one-to-one to physical disks.

The input line is 30 bytes including newline (verify using `wc -c < small-fixture.txt`); this tiny file intentionally emphasizes safe measurement and can be dominated by program startup. The digest must remain the same across the principal comparison. Establish an independent expected output from the input's digest once, using the record IDs 01–08; compare exact bytes, not merely exit status. No actual model or dataset is required.

```bash
# In the fresh private workspace. Generate the independent expected result.
awk 'NR==1 {for(i=1;i<=8;i++) printf "%02d\t%s\n",i,$1}' input.sha256 > expected.tsv
[ "$(wc -l < expected.tsv)" -eq 8 ] || exit 1
sha256sum expected.tsv > expected.sha256 || exit 1
```

If either manifest fails later, stop; do not regenerate expected output from a faulty worker. File paths and outputs below are fixed, not user-supplied arbitrary filenames. Run each setup block once in a fresh workspace.

## 5. Guided activity B — collect matching baseline

Use Lab 01's three target-absent trials (do not claim the whole VM is idle). Capture `date -u +%FT%TZ`, `uptime`, `free -b`, `df -Pk .`, `df -Pi .`, `vmstat 1 3`, and supported `/proc/pressure/{cpu,memory,io}` snapshots. Run collectors serially, not as an unrestricted monitor. Record actual scope, output, stderr, status, UTC and sample duration for every command; use Lab 01's bounded capture adapter if already independently verified. Otherwise capture one command at a time, e.g.:

```bash
for n in 1 2 3; do
    date -u +%FT%TZ > "baseline-$n.start"
    (ulimit -f 64 || exit 1; timeout --signal=TERM 5s vmstat 1 3) > "baseline-$n.vmstat" 2> "baseline-$n.err"
    rc=$?; printf '%s\n' "$rc" > "baseline-$n.status"
    date -u +%FT%TZ > "baseline-$n.end"
    [ "$rc" -eq 0 ] || { printf 'Baseline incomplete; stop live route\n' >&2; exit 1; }
done
```

`vmstat 1 3` yields an initial report and two interval reports in common implementations; the initial CPU/rate fields reflect boot history while process and memory fields are snapshots. Read labels/units and distinguish those rows. Use only comparable interval rows. If a count or timing differs from prediction, verify installed documentation and retain actual evidence. Record `r` (runnable/running tasks), `b` (blocked), `si`/`so` swap rates, `bi`/`bo` block I/O rates, `us`/`sy`/`id`/`wa`/`st` where present. Keep the first row in raw evidence. A high `wa` is neither a request latency nor proof of device saturation. A gauge `r` is not an interval mean. Capture available memory and PSI before/after each condition using Lab 01's methodology. PSI measures time lost to scarcity, not occupancy; intentional sleep need not register as I/O pressure.

Baseline acceptance: same environment and collector, correct sample semantics, no unresolved safety warning, recorded resource entitlement. If any mandatory admission gate fails, switch to §9. A missing optional PSI/sysstat metric is recorded as pending. Record target-absent median and range of relevant comparable interval observations, not just the most convenient row.

## 6. Guided activity C — create and run the bounded comparison

The worker below is supplied Bash, not a new programming prerequisite. It permits only four modes, fixed input names and eight records. It runs a single sequential stream, no infinite loop. The helper writes its own identity before timing; this is private evidence, never a signal target from an old run. The process tree is a timeout supervisor → Bash worker → sequential `sleep` or checksum command substitution (which may involve an additional transient shell process). The `time -p` reserved word times the function and its waited-for children; wrapper startup and metadata outside it are excluded. Each hash result is parsed from standard `sha256sum` output for our known simple file names; require precisely 64 lowercase hex characters. `time` emits timing on stderr; keep it raw and validate it separately. No external PID is selected.

```bash
cat > worker.sh <<'WORKER'
#!/usr/bin/env bash
set +e
export LC_ALL=C
case "$1" in
    A) delay=0; input=small-fixture.txt ;;
    B) delay=0.25; input=small-fixture.txt ;;
    C) delay=0.10; input=small-fixture.txt ;;
    R) delay=0; input=read-fixture.bin ;;
    *) exit 2 ;;
esac
[ "$(id -u)" -ne 0 ] || exit 1
[ -f "$input" ] && [ ! -L "$input" ] || exit 1
size=$(wc -c < "$input") || exit 1
[[ $size =~ ^[0-9]+$ ]] && [ "$size" -le 1048576 ] || exit 1
# Metadata path comes only from the fixed trial names generated by the runner.
[[ $2 =~ ^(A|B|C|R)-(warm|[123])$ ]] || exit 2
printf '%s\t%s\n' "$$" "$PPID" > "$2.pid" || exit 1
# These optional reads are outside the timed function. They include observer overhead.
cat "/proc/$$/io" > "$2.io.before" 2> "$2.io.before.err"
printf '%s\n' "$?" > "$2.io.before.status"
work() {
    local i result digest
    for i in 1 2 3 4 5 6 7 8; do
        if [ "$delay" != 0 ]; then sleep "$delay" || return 1; fi
        result=$(sha256sum -- "$input") || return 1
        digest=${result%% *}
        [[ $digest =~ ^[0-9a-f]{64}$ ]] || return 1
        printf '%02d\t%s\n' "$i" "$digest" || return 1
    done
}
time -p work
rc=$?
cat "/proc/$$/io" > "$2.io.after" 2> "$2.io.after.err"
printf '%s\n' "$?" > "$2.io.after.status"
exit "$rc"
WORKER
bash -n worker.sh || exit 1
```

**Measurement design:** choose `vmstat` as the default concurrent sampler for every trial, including warm-ups, with one collector group only. It is valid for the target to finish before the first interval; the result is a coverage gap, not zero CPU activity. A short `ps` snapshot is not a time average. Optional sysstat series in §7 are alternatives, not automatically additional load. The first measured interval may overlap worker startup or teardown; record the start/end bounds, do not attribute whole-window aggregate counts to the worker. For fair time comparisons keep collector configuration constant across A/B/C; actual sampler overlap differs with workload length and is a limitation. A one-second collector is too coarse for an extremely short hash; do not increase duration to compensate.

The following runner is a shell function for the dedicated lab shell. A nonzero return indicates rejection even if both underlying commands exited successfully; preserve its raw evidence and record the reason in the interpretation and status ledger. Before every invocation manually recheck responsiveness, headroom and evidence size (`du -sk .` within the tiny private directory); if approaching 8 MiB or if any warning appears, do not continue. It starts a finite collector, then one bounded supervised worker, waits for both and records separate exit statuses. The collector has its own bounded TERM deadline; if any task does not finish naturally or after TERM, stop and escalate per §2, rather than starting another trial. Timing stdout and stderr are distinct. `ulimit -f 64` in a Bash child limits output file size (normally 1 KiB units outside POSIX mode, 512 bytes in POSIX mode; confirm local behavior); applies only to that child and descendants. It is not a total directory cap. Keep the parent shell in its admitted directory.

```bash
run_trial() {
    local mode=$1 n=$2 tag started ended worker_rc collector_rc wp cp expected
    case "$mode" in A|B|C) expected=expected.tsv ;; R) expected=read-expected.tsv ;; *) return 2 ;; esac
    case "$n" in warm|1|2|3) ;; *) return 2 ;; esac
    tag="$mode-$n"
    [ ! -e "$tag.out" ] && [ ! -e "$tag.pid" ] || return 1
    started=$(date -u +%FT%TZ) || return 1
    (ulimit -f 64 || exit 1; exec timeout --signal=TERM 5s vmstat 1 3) > "$tag.vmstat" 2> "$tag.vmstat.err" &
    cp=$!
    (ulimit -f 64 || exit 1; exec timeout --signal=TERM 5s bash ./worker.sh "$mode" "$tag") > "$tag.out" 2> "$tag.time" &
    wp=$!
    # The worker and collector are finite; do not add further sampling here.
    # Record exact supervised child PIDs privately, not a process name search.
    printf '%s\t%s\n' "$wp" "$cp" > "$tag.supervisors"
    wait "$wp"; worker_rc=$?
    wait "$cp"; collector_rc=$?
    ended=$(date -u +%FT%TZ) || return 1
    printf '%s\t%s\t%s\t%s\t%s\t%s\n' "$mode" "$n" "$started" "$ended" "$worker_rc" "$collector_rc" >> status.tsv
    [ "$worker_rc" -eq 0 ] && [ "$collector_rc" -eq 0 ] || return 1
    cmp -s -- "$expected" "$tag.out" || return 1
    [ "$(wc -l < "$tag.out")" -eq 8 ] || return 1
    # Time file must contain exactly the three numeric POSIX timing lines; >3 s stops the experiment.
    awk -v m="$mode" -v n="$n" '
       NR==1 && $1=="real" && NF==2 && $2~/^[0-9]+([.][0-9]+)?$/ {r=$2; next}
       NR==2 && $1=="user" && NF==2 && $2~/^[0-9]+([.][0-9]+)?$/ {u=$2; next}
       NR==3 && $1=="sys"  && NF==2 && $2~/^[0-9]+([.][0-9]+)?$/ {s=$2; next}
       {bad=1}
       END {if(bad || NR!=3 || r=="" || u=="" || s=="" || r+0>3) exit 1;
            printf "%s\t%s\t%s\t%s\t%s\t8\n",m,n,r,u,s}' "$tag.time" >> timing.tsv || return 1
    sha256sum -- "$tag.out" > "$tag.out.sha256" || return 1
}
```

Run one warm-up for each A/B before measuring. Use three measured trials per condition, interleaving to limit drift; do not paste a loop that automatically continues after a safety stop. Run these lines one at a time; if any returns nonzero, stop and inspect, without deleting evidence or rerunning the same tag. Before each call check admission and free resources. The timed worker stops at fixed work completion; there is no requirement to keep a CPU busy for the whole collector window. The overall runner can last longer than the workload because it waits for its collector.

```bash
run_trial A warm || exit 1
run_trial B warm || exit 1
# Check admission/resources between each individual invocation.
run_trial A 1 || exit 1
run_trial B 1 || exit 1
run_trial B 2 || exit 1
run_trial A 2 || exit 1
run_trial A 3 || exit 1
run_trial B 3 || exit 1
sha256sum -c input.sha256 && sha256sum -c expected.sha256 || exit 1
```

**Expected output shape (ILLUSTRATIVE, abbreviated):** eight lines `01<TAB>64-character digest` through `08<TAB>64-character digest`, no extra status lines in stdout. The digest must actually match `expected.tsv`; a printed placeholder is not a result. `real 2.08`, `user 0.03`, `sys 0.04` is a possible illustrative timing for B, not a target or reported observation. Zero recorded CPU time can occur due to timer resolution; zero real time makes a derived rate undefined. Reject nonzero status, missing output, invalid time file, partial results, or excessive duration; preserve the raw run and mark it incomplete. If the worker returns before the collector obtains an overlapping interval, note that explicitly. Do not misclassify based on the worker's last PID state after exit.

### 6.1 Interpret time and progress

`real` is elapsed time, `user` CPU time executing in user mode, `sys` kernel CPU time. For a timed compound command the collected child times are included under the shell's accounting rules. Compute `(user + sys) / real` as average CPU-equivalent use in that timing scope, multiplied by 100 for one-CPU normalization. Do not confuse with aggregate host CPU percentage; on four equally accessible logical CPUs the normalized fraction of full capacity is the CPU equivalent divided by four, subject to actual quotas and SMT limitations. A wait-heavy workload may be slow with low CPU use. A multithreaded workload may exceed one CPU-equivalent; this lab is serial.

For a fixed eight-record successful run, `records/s = 8 / real_s`. Digest equality and count are prerequisites for comparing throughput. Use three measured times only, exclude warm-up, calculate median of the three and range (max−min), then calculate 8/median as a representative median-derived throughput. Do not average per-trial rates without stating how weighted. Never compute from an incomplete run or divide by zero. If A is below timer resolution, mark rate and CPU ratio unavailable; no speedup is justified. Compare sample overlap, workload parameters and cache state. No p95 claim from three samples.

| Illustrative case | real s | user s | sys s | CPU s | CPU-equivalent % | records/s |
|---|---:|---:|---:|---:|---:|---:|
| A (small checksum) | 0.08 | 0.03 | 0.04 | 0.07 | 87.5 | 100 |
| B (paced) | 2.08 | 0.03 | 0.04 | 0.07 | 3.37 | 3.85 |
| C (revised pacing) | 0.88 | 0.03 | 0.04 | 0.07 | 7.95 | 9.09 |

All values are invented teaching inputs, not actual measurements. A: 0.07/0.08×100=87.5% of a CPU equivalent, or 21.875% of four fully accessible equivalent CPUs. B: 0.07/2.08×100≈3.37%. B progress 8/2.08≈3.85 records/s. C: 0.07/0.88×100≈7.95%, 8/0.88≈9.09 records/s. Identical nominal CPU seconds with larger real time is consistent with waiting but doesn't tell whether it is storage, network, synchronization or deliberate sleep; here the implementation deliberately sleeps. A high CPU fraction can also be mostly process startup or hashing from cache. It does not establish that buying faster hardware would help.

For three fictional B runs of 2.06, 2.08, 2.12 s, median 2.08 s and range 0.06 s. For C runs of 0.86, 0.88, 0.91 s, median 0.88 s and range 0.05 s. Fixed-work speedup 2.08/0.88≈2.36×; latency reduction (2.08−0.88)/2.08×100≈57.69%; throughput increase (2.08/0.88−1)×100≈136.36%. These are three different expressions, not interchangeable percentages. Actual results must be calculated from your data and described with uncertainty.

## 7. Guided activity D — per-process and storage evidence

Use saved worker PID metadata and `/proc/PID/io` snapshots from the worker itself. `rchar` counts bytes delivered through successful read-like calls, including cache reads; `read_bytes` reflects storage-layer bytes attributed to that task and waited-for children under kernel accounting. Neither measures exactly application payload or physical device transfers in all filesystems. The helper reads its own accounting outside the timed work; overhead from those reads, shell activity, subprocess startup and shared libraries affects deltas. Verify `.io.*.status` and units, reject reset/negative values, note missing files. Use the same process and two boundaries; PID reuse is irrelevant to already captured self-reads, but never query a stale PID after exit. A `rchar` delta of 8,400,000 B and `read_bytes` delta 0 B in a fictional R run can be consistent with cached file reads, but not proof of exact cache hits or absence of other host I/O. Compare useful work, task CPU times and scoped device evidence. File system and memory accounting need not correspond one-to-one.

If approved and tools installed, a **separate alternative observation series** can use `pidstat -u -r -d -p PID 1 2` for the verified live owned worker instead of the default vmstat collector, or `iostat -xz 1 3` for approved storage devices instead of vmstat. These are not automatically additional trials; obtain new admission and use a fresh directory/tag series, max three measured trials per approved condition. Do not add a second interval collector at the same time. Reuse the same workload and record changed instrumentation; do not pool timing results from different collectors. For pidstat, the worker may exit before it can be sampled. While a freshly launched worker is still alive, read its private PID and PPID file, verify numeric identity, parent supervisor, current UID and `ps` identity immediately, and record the exact command. For example, inspect `ps -p "$p" -o pid=,ppid=,uid=,stat=,comm=` only after assigning `p` from that fresh owned worker record. Require its PPID to equal the current recorded supervisor and its UID to equal `id -u`. If it already exited or ownership cannot be proven, skip. Avoid querying another task due to PID reuse; in an isolated single-user VM this risk is reduced, not eliminated. Pidstat reports the selected task, which may spend most time waiting for hash subprocesses; it does not automatically include concurrent child CPU in each interval. The Bash time measurement supplies the broader completed-work CPU accounting. Never attach tracing or change permissions to get data. The default exercise already yields process-scoped timing and optional I/O accounting; missing interval data stays pending.

| Metric | Scope and interpretation |
|---|---|
| `pidstat -u` `%CPU` | Interval per-task CPU share; normalization depends on options; wrapper and child scope differ |
| `pidstat -r` `RSS`, `minflt/s`, `majflt/s` | Resident estimate and page-fault rates; minor faults need no disk; major faults do not prove physical-device saturation |
| `pidstat -d` read/write rate | Kernel task I/O accounting, not necessarily device-level traffic |
| `iostat -x` `r/s`, `w/s` | Completed device requests per second; application read calls may be merged or cached |
| `r_await`, `w_await` | Mean queue plus service time for the relevant request class, milliseconds |
| `aqu-sz`, `%util` | Average outstanding I/O and device busy-time indication; parallel devices can remain productive at high busy time |
| `vmstat` `r`, `b`, `wa` | Snapshot runnable/blocked counts and CPU accounting category; not independent storage proof |
| PSI `some`/`full` | Stall fraction for indicated resource and scope; compare cumulative delta divided by elapsed microseconds if using matched samples |

Use `iostat` first report only as boot-history context unless `-y` supported and selected; subsequent intervals apply to the sampling window. Identify the actual device corresponding to the private fixture with `findmnt`/`lsblk`, not simply the busiest device in a table. VM-backed or overlay storage may hide the physical path. If mapping is uncertain mark device attribution unknown. No raw devices or real storage benchmarking. Actual fio/stress-ng awareness is in [lesson 44](../SC12-Controlled-Benchmarking-Incident-Response-and-Recovery/44-controlled-benchmarking-with-fio-and-stress-ng-awareness.md).

### 7.1 Optional tiny regular-file read (separate authorized condition)

The roadmap specifies a regular file at most 1 MiB, not disk stress. Only if separately approved, check the directory is private, local, has headroom and the named file does not exist; create a single 1 MiB synthetic zero-filled file. The creation may itself use page cache or writeback; do not clear caches, issue global sync, change mount options or force physical reads. Use the same runner and collect warm-up plus three trials, one at a time. Treat the result as a **buffered file-read plus hashing** experiment. If the file creation is unexpected or slow, stop and use simulated evidence. In compressing/deduplicating/sparse-aware storage, physical allocation may differ from apparent length. The test file is not representative of a dataset. The fixture remains within the 8 MiB envelope; logical cumulative read bytes are not active data size.

```bash
[ ! -e read-fixture.bin ] && [ ! -L read-fixture.bin ] || exit 1
(ulimit -f 2048 || exit 1; timeout --signal=TERM 5s dd if=/dev/zero of=read-fixture.bin bs=1024 count=1024 status=none) || exit 1
[ -f read-fixture.bin ] && [ ! -L read-fixture.bin ] && [ "$(wc -c < read-fixture.bin)" -eq 1048576 ] || exit 1
sha256sum read-fixture.bin > read-input.sha256 || exit 1
awk 'NR==1 {for(i=1;i<=8;i++) printf "%02d\t%s\n",i,$1}' read-input.sha256 > read-expected.tsv
sha256sum read-expected.tsv > read-expected.sha256 || exit 1
# Recheck admission between individual calls.
run_trial R warm || exit 1
run_trial R 1 || exit 1
run_trial R 2 || exit 1
run_trial R 3 || exit 1
sha256sum -c read-input.sha256 && sha256sum -c read-expected.sha256 || exit 1
```

The `dd` output-file limit is an additional guard, not a requirement to allocate the full limit. If a local implementation uses 512-byte blocks for the limit, 2048 units still permits exactly 1 MiB. Never substitute an actual device path. R performs eight reads of 1 MiB logical data, so 8 MiB logical payload across a completed trial; the total on-disk file is 1 MiB. If elapsed 0.20 s (ILLUSTRATIVE), useful input processing rate 8/0.20=40 MiB/s, **not physical disk throughput**. If device read throughput is low, consider cache hits or a different device mapping, not an impossibility. If storage is quiet and CPU is busy, the task may be compute/cache-memory constrained. If data is insufficient, leave classification unresolved. Physical storage bottleneck competency stays pending unless genuine scoped progress and storage saturation evidence exist.

## 8. Guided activity E — controlled hypothesis test

Hypothesis H1: B is slower than A because the deliberate pacing adds waiting time. H2: CPU work or competing CPU demand changes between runs. H3: actual storage latency or memory pressure is responsible. Predictions: changing only the sleep duration should change elapsed time but leave record count and digests unchanged; total CPU time may be similar within noise. Device/PSI evidence and equivalent baseline help discriminate H2/H3, but lack of data cannot reject either absolutely. If the result is contrary to prediction, investigate measurement resolution, cgroup throttling, competing work, scheduling delays and workload correctness before accepting a conclusion. Do not manipulate system settings.

Run C warm then three short trials under the same admission and collector as B. Inspect headroom before every line. Compare B's existing matched runs, not a different dataset; if the environment drifted, mark comparison inconclusive rather than exceeding the cap to gather more trials.

```bash
run_trial C warm || exit 1
run_trial C 1 || exit 1
run_trial C 2 || exit 1
run_trial C 3 || exit 1
sha256sum -c input.sha256 && sha256sum -c expected.sha256 || exit 1
cmp -s B-1.out C-1.out || exit 1
cmp -s B-2.out C-2.out || exit 1
cmp -s B-3.out C-3.out || exit 1
```

Nominal wait decrease is eight × (0.25−0.10)=1.20 s. Actual reduction can differ due to overhead and scheduling. This is a one-variable workload test, not a disk upgrade, and the independently verified result concerns pacing in this synthetic program only. A large observed throughput improvement cannot be generalized to training or inference. No system config has changed, so rollback means returning to the original B mode in a future approved fresh run, not modifying a real service. No additional automatic trial is required. If a regression or mismatch occurs, stop and preserve evidence.

### 8.1 Analyze and report your timing table

Open `timing.tsv` and compare each accepted row with `status.tsv`, raw timing file, output and manifest. Use an independent calculation (calculator or AWK) rather than trusting the runner's output. The following offline validator checks exact A/B/C/R row schema, unique trial IDs, three measured rows per included condition and positive measured elapsed time of at most three seconds. Warm-up is excluded from statistics, but its duration must satisfy the same upper bound. It reports median, range, median-derived records/s and per-trial CPU-equivalent percentages for a *complete* condition only. A zero-resolution measured real time makes the report incomplete, not a fake number; preserve raw evidence. Do not use a valid schema as proof of correct timing or file identity. Supply a file containing only accepted rows; do not silently remove failures from the status ledger. Mandatory A/B/C require all three; R optional. If a condition is incomplete, produce a separately labeled partial manual report instead of publishing the complete summary.

```awk
BEGIN { FS="\t"; OFS="\t" }
NR==1 { if ($0!="scenario\ttrial\treal_s\tuser_s\tsys_s\trecords") bad=1; next }
{
    if(NF!=6 || $1 !~ /^(A|B|C|R)$/ || $2 !~ /^(warm|[123])$/ ||
       $3 !~ /^[0-9]+([.][0-9]+)?$/ || $4 !~ /^[0-9]+([.][0-9]+)?$/ ||
       $5 !~ /^[0-9]+([.][0-9]+)?$/ || $6!="8") { bad=1; next }
    k=$1 SUBSEP $2
    if(seen[k]++) {bad=1; next}
    present[$1]=1
    if(length($3)>16 || length($4)>16 || length($5)>16 || $3+0>3 || $4+0>5 || $5+0>5) {bad=1; next}
    if($2=="warm") next
    if($3+0<=0 || $3+0>3) {bad=1; next}
    t[k]=$3+0; cpu[k]=100*($4+$5)/$3; count[$1]++
}
END {
    if(NR<2 || count["A"]!=3 || count["B"]!=3 || count["C"]!=3) bad=1
    for(m in present) if(count[m]!=3 || !seen[m SUBSEP "warm"]) bad=1
    if(bad) exit 1
    print "scenario","median_s","range_s","records_per_s","cpu_pct_trial1","cpu_pct_trial2","cpu_pct_trial3"
    for(i=1;i<=4;i++) {
       m=substr("ABCR",i,1); if(!present[m]) continue
       a=t[m SUBSEP "1"]; b=t[m SUBSEP "2"]; c=t[m SUBSEP "3"]
       if(a>b){x=a;a=b;b=x} if(b>c){x=b;b=c;c=x} if(a>b){x=a;a=b;b=x}
       printf "%s\t%.6f\t%.6f\t%.6f\t%.3f\t%.3f\t%.3f\n",m,b,c-a,8/b,cpu[m SUBSEP "1"],cpu[m SUBSEP "2"],cpu[m SUBSEP "3"]
    }
}
```

Save as `summarize.awk` in your private workspace. Run `awk -f summarize.awk timing.tsv > summary.staged.tsv`, capture status immediately, inspect staged output, and publish only if status zero and independent raw-evidence cross-check passes. Use a fresh output path and same-filesystem rename if needed; do not overwrite a previously accepted report after a failure. The script bounds field lengths and timing values for this tiny experiment; it does not validate authorization, provenance, time alignment, exit status or hashes, and is restricted to locally generated timing strings. Inspect raw file sizes, statuses, counts and numeric plausibility separately. A malformed row must not be repaired by inventing a timing value.

## 9. Offline route — original roadmap evidence

Use this section even if live experiments succeeded. If admission, tools or genuine disk measurements are unavailable, it is the required analytical fallback. It is not proof of operational live competency. The following original Fixture A is simulated; do not relabel it as observed.

### Fixture A — resource and progress samples (SIMULATED)

Each row represents a 1-second observation of the same fictional VM with 4 entitled logical CPUs, 8 GiB RAM and a single approved disk. Busy CPU excludes idle and iowait, normalized to the four CPUs. Queue and await are illustrative averages; progress is completed synthetic records/s. These are independent teaching scenarios, not a single consecutive incident.

| scenario | CPU busy % | max single-core busy % | run queue r | blocked b | avail MiB | swap in/out KiB/s | disk IOPS | await ms | disk queue | progress records/s |
|---|---:|---:|---:|---:|---:|---|---:|---:|---:|---:|
| A-baseline | 25 | 40 | 1 | 0 | 5000 | 0/0 | 100 | 2 | 0.2 | 100 |
| A-serial | 26 | 100 | 1 | 0 | 4980 | 0/0 | 100 | 2 | 0.2 | 45 |
| A-io | 12 | 25 | 1 | 5 | 4980 | 0/0 | 200 | 25 | 5.0 | 30 |
| A-memory | 55 | 80 | 3 | 2 | 150 | 4096/2048 | 400 | 8 | 3.2 | 20 |

Study: serial CPU bottleneck is a hypothesis for A-serial; A-io suggests investigating I/O waits; A-memory suggests pressure but not confirmed leak. Average queue approximates IOPS × await (seconds) under stable assumptions. Compare actual own task and scope before claiming a cause. For a network variant use a separate fictional interface delta of 12,500,000 bytes over 2 seconds = 50 Mbit/s; no network bottleneck conclusion without available link capacity, latency/errors and progress. For historical `sar` practice create timestamped rows with one explicit `MISSING` interval. Never interpolate silently.

### 9.1 Guided interpretation and calculations

The fictional allocation is four logical CPUs. Baseline CPU busy 25% means roughly one CPU-equivalent busy if capacity is comparable. A-serial shows 26% aggregate (about 1.04 CPU-equivalents), one logical CPU 100% busy and records/s falling 100→45. This is consistent with a serial execution bottleneck. A maximum single-core busy value alone cannot show that our worker occupied that core. Corroborate with per-task timing, per-core distribution, eligible CPU/quota and stage progress. A-io shows busy CPU 12%, blocked b=5, disk latency increasing from 2 to 25 ms, disk queue 0.2→5.0 and progress 30 records/s. This supports storage-path investigation, not a proven faulty disk. A-memory shows very low available memory (150 MiB of 8192 MiB ≈1.83%), swap-in/out rates, slower progress and extra device I/O; investigate reclaim and memory constraints as potential upstream causes before recommending a disk upgrade. Swap use alone does not establish thrashing; observe rate and progress over time.

For compatible steady-state means, approximate outstanding requests = completion rate × mean response time in seconds. Convert ms to seconds first. This is Little's-law awareness, not a point-in-time identity, and depends on aligned request classes/window and stable flow. Fixture A:

| Scenario | Calculation | Approximate outstanding requests |
|---|---|---:|
| Baseline | 100/s × 2/1000 s | 0.2 |
| Serial | 100/s × 2/1000 s | 0.2 |
| I/O | 200/s × 25/1000 s | 5.0 |
| Memory | 400/s × 8/1000 s | 3.2 |

Compared with baseline, A-io has 2× IOPS, 12.5× average latency, 25× average queue, and 70% lower progress. More completed I/O operations per second can coexist with slower useful work if request count per record, latency, queueing or competing work changes. These independent fictional rows are not a single chronological event or controlled A/B test. Do not infer actual request size, bandwidth or cause not provided by the fixture. A-memory's 400 IOPS is not necessarily a storage-origin bottleneck; page-ins/outs may be a consequence of memory pressure. Compare memory PSI and cgroup limit/usage over aligned windows. For A-serial, 45 records/s vs 100 gives 55% lower progress, but workload equivalence must be established before calling this a true regression. For network awareness, 12,500,000 bytes ×8/2 = 50 Mbit/s, which does not establish network saturation without capacity and timing.

### 9.2 Hypothesis worksheet (guided example)

| Evidence | Candidate explanation | Alternative | Safe discriminating observation |
|---|---|---|---|
| A-serial: one core busy, stable disk queue | Serial compute stage | Other process on core or quota restriction | Own task CPU time and stage progress; affinity/quota |
| A-io: blocked tasks and rising await | Storage path delays | Remote filesystem, another process, memory reclaim | Mapped device/request class, task I/O, PSI, scoped progress |
| A-memory: swap traffic and low available | Memory-capacity/reclaim pressure | Transient allocation or unrelated tenant | Same-scope memory trend, cgroup counters, progress |
| B proxy: low CPU fraction and larger wall | Explicit sleep pacing | Scheduling delay or instrumentation overhead | Same output, only pacing reduced, repeated timing |

For each, record a predicted observation that would weaken the candidate explanation. For example, a decrease in sleep duration without any comparable change in elapsed time weakens the assertion that pacing dominates this run. It does not prove a storage bottleneck. An absent `iostat` result is unknown, not proof of quiet storage. Report at least two hypotheses and one rejected or unresolved alternative. Use VERIFIED FINDING only when a scoped independent test and corroboration support the conclusion; otherwise keep HYPOTHESIS. In the simulated route, conclusions are simulated analytical findings, not verified real incidents.

## 10. Independent activities — no supplied solutions

Complete without copying the guided answer; first predict, then obtain evidence or use explicitly labeled new fictional data. Do not execute live tasks if admission is blocked. Submit your reasoning, not just a final classification. These are separate from the guided exercise and the downstream projects.

1. Fresh tiny fixture replay: in a newly admitted private directory change the input to a different short synthetic line, regenerate independent expected records and manifests, repeat the same bounded comparison. Show why its digest differs from the old fixture but all equivalent conditions match the new expected output. Recompute rates independently and explain sample coverage. If no live admission, design the replay and mark execution pending.
2. New timing dataset: eight valid records, trial elapsed seconds 0.41, 0.38, 0.43; for one trial user 0.14 and sys 0.05. Calculate median/range, CPU-equivalent use for that trial and median-derived progress. Explain which trial duration is needed to calculate CPU ratio and why you must not assume the middle trial corresponds to the CPU values without explicit pairing.
3. New device case: 320 completed reads/s, mean read await 12.5 ms, observed average queue approximately 4.0, falling progress and low aggregate CPU. Calculate the predicted read-class queue; identify what is missing before comparing to total queue, and two alternative causes. Design a safe discriminating observation.
4. A four-CPU VM reports 32% aggregate busy with one core at 99%; own task CPU time 0.12 s over 1.5 s. Identify at least two plausible hypotheses; explain why aggregate and core values cannot be attributed to the owned task without evidence. Specify entitlement and process checks.
5. A buffered file read returns 4 MiB of payload while attributed `read_bytes` is 0. Explain three measurement limitations and a safe way to check cache-related hypotheses without cache dropping. Distinguish application bytes, task accounting and device statistics.
6. A hypothetical B run finishes with only seven output records and exit 0, but it is faster than A. Write an acceptance decision, identify the violated contract and specify evidence retention. Test the offline report checker with a malformed row or duplicate; demonstrate its nonzero status without generating load.
7. A memory-pressure sample shows falling available RAM, major faults and I/O growth. Write a two-hypothesis matrix, specify aligned PSI/cgroup/progress evidence, and explain why adding storage alone may not resolve the symptom.
8. Design a small training-like ingestion pipeline that uses the same classification methodology without GPU or real training. Provide a resource path diagram, proposed fixed work, expected output, one variable, stop criteria, evidence boundaries and potential bottleneck migration. Do not implement later Project 02 here.

## 11. Evidence, acceptance and independent verification

Keep the original Lab 01 evidence schema where available. The following learner-generated files live in the private lab workspace; they do not modify the original curriculum tree. Use sanitized aliases for device and process IDs in the shared report, not raw credentials or system identifiers.

| Deliverable | Required evidence |
|---|---|
| `admission.txt` | Owner, scope, limits, tool versions, safety and stop policy |
| `prediction.md` | Expected signatures and disconfirming observations |
| `input.sha256`, `expected.sha256`, `worker.sh` | Workload contract and fixed input/output identity |
| `baseline-*`, scope notes | Three target-absent trials and baseline resource observations |
| `status.tsv`, `timing.tsv`, raw per-trial outputs | UTC brackets, separate statuses, CPU and elapsed time, count, collector context |
| `*.io.*`, `*.vmstat`, optional sysstat | Raw owned-process and system observations or explicit unavailable status |
| `summary.tsv` or partial report | Accepted median/range, rates, CPU shares and uncertainty |
| `interpretation.md` | Comparisons, hypothesis matrix, original Fixture A calculations, live vs simulated scope |
| `replay.md` | Independent new-fixture plan and result or blocker |
| `manifest.sha256`, `cleanup.txt` | Evidence-integrity and resource-release record |

Normalize the report with columns `scenario`, `trial`, `utc_start`, `utc_end`, `scope`, `metric`, `value`, `unit`, `window`, `source/version`, `status`, `evidence_id`. Keep SIMULATED and OBSERVED rows separate or clearly labeled; missing values must be explicit. A process metric and host metric have different denominators. Preserve raw status on errors, no fabricated values. Build a manifest of specifically reviewed files by exact path, without recursive collection; verify using `sha256sum -c` and note results. Check output paths are private, evidence totals within cap and no confidential command lines or logs appear in published report. Copy only approved sanitized artifacts through upstream safe staging/validation procedure; no external traffic is required here.

**Independent reviewer workflow:** (1) read admission, fixed-work contract and tool versions; (2) check raw statuses and recompute expected digest from original input independently; (3) compare all successful output bytes and row counts; (4) select one trial at random and recalculate CPU-equivalent use, progress and interval scope; (5) recalculate the four Fixture A queue estimates without relying on the summary; (6) check that median/range exclude warm-up and failed trials are disclosed; (7) examine alternative hypotheses and test design; (8) independently replay with new tiny input only if admitted; (9) verify cleanup. If the reviewer cannot reproduce the live findings, record partial or pending; do not approve based on the generated report alone.

### 11.1 Proposed lab acceptance gates

These criteria implement the roadmap's expected verification; no numerical grading threshold is prescribed beyond the stated acceptance gates. All mandatory applicable gates must pass; missing live evidence is not a pass. Safety is a veto regardless of other scores.

| Gate | Acceptance requirement |
|---|---|
| Safety and authorization (veto) | Valid ordinary-user admission, only owned fixtures/processes, budgets observed, no uncontrolled load |
| Baseline | Three comparable target-absent trials, proper scope and interval interpretation |
| Fixed work | Valid independent expected digests, exact eight records per accepted trial, all statuses recorded |
| CPU/waiting comparison | Warm-up excluded, three short trials per measured condition, elapsed and CPU calculations, no unsupported bound claim |
| Storage interpretation | Optional tiny read is explicitly buffered, or fixture used; actual physical bottleneck remains pending unless corroborated |
| Correlation | Task and system observations aligned or limitations explicit; memory/PSI/run/blocked and device metrics explained |
| Hypothesis test | One safe pacing change, identical useful output, before/after values with units, two hypotheses and one rejected/unresolved alternative |
| Offline fixture | Correct A-serial/A-io/A-memory reasoning, queue calculations and limitations |
| Independent work | New fixture/replay or documented blocker, no prewritten answers, independent arithmetic and negative-case check |
| Evidence and recovery | Valid status ledger, hashes, sanitized report, no remaining child or unnecessary large fixture; actual cleanup evidence |

**Status vocabulary:** design material reviewed; learner conceptual competency not assessed until submitted; live practical competency demonstrated only after actual evidence; optional metrics pending when absent; entire live gate blocked if no admitted environment. A valid offline report can demonstrate analytical competency, never actual disk or CPU measurement. Lab 02 is not a benchmark certification, a production incident authorization or a model-training assessment.

## 12. Safe termination, cleanup, troubleshooting and next use

Wait for each exact owned supervisor using the parent shell's `wait`, then inspect the resulting status; absence of a process alone does not prove the output was correct. The supplied runner does not leave an intentional background job, but you must verify this independently in your dedicated lab shell (`jobs -l`, scoped to this shell only). If a watchdog did not return, escalate rather than sending additional signals. Do not query or signal stored PIDs after completion. No kernel/cgroup/mount/device setting has been altered, so no host configuration rollback is required. Check original input hashes before removing fixture data, preserve private evidence and note what you retained. Inspect each exact file individually; do not run recursive deletion. If optional `read-fixture.bin` was created and its identity is confirmed as your synthetic file, remove that exact regular file only after its manifest is checked and evidence preserved (`rm -- read-fixture.bin` from the verified private workspace; do not substitute another path). Keep the tiny input and expected output if needed for replay; otherwise remove them individually after approval. Use `rmdir` only for a verified empty private directory. Check `df -Pk .`/`df -Pi .`, available memory and relevant pressure after work stops; tiny file removal may not visibly change df. Record comparison and unresolved issues rather than claim recovery from command success. If retaining artifacts, check cumulative size and private permissions. No other directory, log, service or device is touched.

| Common mistake | Correction |
|---|---|
| Treat `sleep` as storage I/O | It models waiting, not storage traffic |
| Interpret tiny hash as sustained CPU bottleneck | Startup/resolution/scheduling may dominate; classify cautiously |
| Compare R and A as speedup | Different input sizes, so not fixed work |
| Read first vmstat/iostat rate row as current | Separate boot-average context from intervals |
| Compare task percent to host aggregate directly | Specify CPU-equivalent and entitlement |
| Treat `rchar` as physical device read bytes | Account for cache, child scope and layered I/O |
| Claim zero I/O from unavailable metrics | Record missing/blocked, use simulated fixture |
| Increase load until D-state appears | Prohibited; analyze Fixture A instead |
| Restart or tune system to force a result | Not within Tier B admission |
| Declare improvement from faster failure | Check independent output digest/count and statuses |

Industry transfer: data ingestion, ETL parsing, model preprocessing, remote retrieval, inference service and training host all have distinct stages. A CPU optimization can move the bottleneck to storage; caching can reduce reads but increase memory pressure; more workers may increase context switching and latency. In a fictional fixed job at ₹120/hour, reducing 60 s to 40 s would reduce time-proportional compute charge from ₹2 to ₹1.33 (about ₹0.67 saving per job), assuming identical billable rate, allocation and correctness and no billing rounding or other costs. This is CALCULATED, not observed savings or a purchasing recommendation. Real infrastructure decisions require representative workloads, capacity constraints, reliability and actual pricing. Reuse the evidence and classification method in [lesson 42](../SC11-ML-Training-and-AI-Inference-Performance/42-training-job-slowdown-gpu-starvation-and-data-loading-bottlenecks.md) and [Project 02](../Projects/02-ml-training-job-resource-bottleneck-investigation.md) once scheduled and prerequisites are satisfied. Do not claim that this lab measured GPU behavior.

Next scheduled laboratory: [Lab 03 — Process tree, signals and graceful job cleanup](03-process-tree-signals-and-graceful-job-cleanup.md). Do not advance automatically; complete the required learning and verification gates or explicitly document blockers.
