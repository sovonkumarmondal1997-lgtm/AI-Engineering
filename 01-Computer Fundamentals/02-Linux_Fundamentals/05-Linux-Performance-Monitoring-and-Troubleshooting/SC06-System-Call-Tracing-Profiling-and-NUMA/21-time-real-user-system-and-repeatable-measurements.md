# 21 — time: Real, User, System and Repeatable Measurements

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `05-Linux-Performance-Monitoring-and-Troubleshooting/`  
**Subcategory:** `SC06-System-Call-Tracing-Profiling-and-NUMA/`  
**Study sequence:** 24/66; original filename 21.  
**Level:** Beginner to advanced foundational Linux engineering.

## 1. Purpose, prerequisites and outcomes

A data-preparation command completes in two seconds. Another implementation takes three seconds. Is the first faster for the same correct work? How much CPU does each use? Was one run served from a warm page cache, executed under a different CPU quota, or simply lucky because the machine was quiet? Timing a program is easy; obtaining a comparison that survives engineering review is harder. This lesson teaches timing as a controlled experiment rather than a race between two commands.

Required prerequisites: [02 — measurement baselines](../SC01-Performance-Fundamentals-and-System-Baselines/02-measurement-baselines-units-sampling-and-observer-overhead.md) and [06 — process resource observation](../SC02-Process-Inspection-Signals-and-Scheduling/06-top-htop-and-per-process-resource-observation.md). Reuse [08 — CPU topology](../SC03-CPU-Memory-and-System-Activity-Monitoring/08-lscpu-nproc-and-cpu-topology.md), [12 — process accounting](../SC03-CPU-Memory-and-System-Activity-Monitoring/12-pidstat-per-process-cpu-memory-and-io.md), [13 — CPU imbalance](../SC03-CPU-Memory-and-System-Activity-Monitoring/13-mpstat-per-core-utilization-and-cpu-imbalance.md) and [20 — tracing](20-strace-system-call-tracing-on-owned-processes.md) for interpretation. Reuse Stage 0 user/kernel mode, CPU scheduling, page cache and arithmetic, and Stage 1 Bash syntax, process exit status, private directories, checksums and text processing. Do not restart those courses here.

Entry check: distinguish a second of elapsed time from a CPU-second, describe how to check an exit status, explain stdout versus stderr, and calculate a median of three values. Explain why a low average CPU percentage does not rule out a single busy thread. Revisit prerequisites if necessary before practical execution.

After this lesson you can select Bash's reserved word or GNU Time deliberately; interpret real, user and system seconds; reason about concurrent threads and waited-for children; compute CPU equivalents, normalized utilization, mean, median, range, speedup and percentage reduction; check output correctness; distinguish warm-up and measured trials; identify cache and scheduling confounders; interpret supported resource reports; and submit reproducible raw evidence with limitations. This is not a high-load benchmark, application microbenchmark framework or advanced hardware profiler.

## 2. Three clocks, three questions

| Metric | Unit | Question answered |
|---|---|---|
| `real` | elapsed seconds | How long did the selected operation take from the timer's start to completion? |
| `user` | CPU-seconds | How much accounted execution occurred in user mode? |
| `sys` | CPU-seconds | How much accounted execution occurred in kernel mode on behalf of the measured tasks? |

Elapsed time includes time executing and time spent not executing, including sleeping, blocked I/O, runnable-but-not-scheduled time, lock waits and other delays. It is not a direct measurement of any one cause. User CPU time includes ordinary application and library instructions executed in user mode. System CPU time includes kernel execution charged to the measured tasks, e.g. work for system calls, faults and scheduling-related activity when charged by the kernel. It is not the entire machine's kernel activity or the duration of all syscalls: a blocking syscall can take a long elapsed time while consuming little CPU. A process may initiate asynchronous work that completes elsewhere, outside its measured CPU accounting.

A CPU-second means one second of accounted CPU execution. A four-thread workload that executes on four logical CPUs for one second can accumulate approximately four CPU-seconds in that second. It has not completed four seconds of wall-clock time. SMT siblings need not provide four independent physical-core equivalents of performance; the accounting unit is logical-CPU time, not throughput or instructions.

```text
ILLUSTRATIVE — one selected workload, 2 s elapsed
                      0 s             1 s             2 s
 logical CPU A        | user  | sys   | user  | user  |
 logical CPU B        | user  | user  | sys   | user  |
                          four CPU-seconds in two seconds
 user = 3 CPU-s; sys = 1 CPU-s; real = 2 s
```

The CPU lanes are invented equal half-second segments. Actual tasks may migrate, be preempted, or use more or fewer CPUs during an interval. The total tells you average occupancy, not the number of threads or exact timeline.

A sleeping process may have real near 0.2 s and user/sys displayed as 0.00 s. That means no CPU time resolved at the displayed precision, not that the process used literally no CPU. Use the original report precision; do not append digits and imply accuracy.

## 3. How Linux and the timer cooperate

```text
ILLUSTRATIVE — external timing boundary
 shell starts timing program
         | start elapsed observation
         v
 launch specified command (possibly with threads / children)
         | scheduler accounts execution to tasks
         | child finishes; timer waits and retrieves usage
         v
 end elapsed observation -> format times and available resources
         | return status -> caller checks workload result
```

Linux maintains CPU accounting for tasks. Interfaces such as `times(2)` expose user/system counters in clock ticks; `getrusage(2)` exposes resource usage, including user/system time and selected memory, fault and context-switch counts. `wait4(2)` can return child status and usage. These interfaces explain how a timing utility can obtain accounting without tracing every instruction. The precise implementation and clock source depend on timer version and platform; do not assume both Bash and GNU Time call the same functions or use the same resolution. Elapsed duration is a wall-clock interval, not a UTC timestamp. A monotonic clock is suitable for duration measurement because discontinuous wall-clock corrections cannot move it backwards; verify the chosen tool's implementation when clock corrections matter. UTC start/end stamps aid correlation, not high-resolution duration replacement.

For Linux resource usage, all threads of a process contribute to process CPU time. Child usage is propagated through terminated, waited-for children; descendants that are not waited for through the relevant chain may not be included. A launcher that returns immediately while background workers continue is not equivalent to timing completion of their work. Detached services, remote machines, GPU execution and other out-of-scope activity are not automatically counted as the caller's CPU time. Define whether the workload is one executable, one shell pipeline, a synchronously completed process tree or an end-to-end client request. Even when a request's wall time includes server latency, its client CPU time does not include the server's execution.

`top` and `pidstat` report sampled activity with their own denominator and time scope; `time` reports a completed operation. It is useful for short-lived commands that a periodic monitor may miss. It does not identify which thread was busy or which resource caused a delay. Use matching observations from earlier lessons for a discriminating test.

## 4. Two different timing facilities

On Bash, `time` is a reserved word in the shell grammar, not an ordinary executable or a Bash builtin command. GNU Time is a separate program commonly at `/usr/bin/time`. Other shells and operating systems may have a different facility. Inspect rather than assume:

```bash
type -a time
# In normal Bash mode (not POSIX compatibility mode):
time -p sleep 0.2
# If the executable is present and GNU Time is confirmed:
/usr/bin/time --version
/usr/bin/time -p sleep 0.2
```

| Feature | Bash reserved word | External GNU Time |
|---|---|---|
| Selection | `time` before a pipeline in Bash syntax | Explicit executable path `/usr/bin/time` |
| Scope | Can time builtins, functions, compound commands and entire synchronous pipelines | Launches a program; can include that program's appropriately accounted children |
| Portable-style display | `time -p command` in ordinary Bash mode | `/usr/bin/time -p command` |
| Custom formatting | `TIMEFORMAT` shell variable | `-f` format string; `-v` verbose report |
| Report destination | Normally stderr | Normally stderr; `-o FILE` writes report to file |
| Workload exit status | Status of the timed pipeline | Normally launched command status; invocation/timer failures have distinct possible statuses |

Bash in POSIX mode can parse `time` followed by a leading option differently; the lab explicitly uses non-POSIX Bash. The `-p` option produces labels `real`, `user` and `sys` with seconds; the number of decimal places is implementation-specific. Setting `LC_ALL=C` makes the lab's decimal parser predictable. In ordinary Bash, `TIMEFORMAT='%3R %3U %3S'` requests a three-decimal display for real, user and system seconds without `-p`; more printed digits do not create more measurement accuracy. Apply formatting to a disposable shell rather than a shared interactive configuration. In GNU Time, `%e`, `%U`, `%S` are elapsed, user and system seconds. Do not confuse `%P` with Bash `%P` syntax across implementations: both describe CPU share relative to elapsed time, but formatting and rounding can differ. The GNU percentage is one-CPU normalized, not a percentage of the host's entire capacity.

### 4.1 Pipeline scope and status

Within an admitted private directory with only the synthetic fixture, compare these examples. No pipe reads other users' data.

```bash
# Time the entire pipeline with Bash's reserved word:
( set -o pipefail; time -p printf 'fixture\n' | wc -c )
# External time applies only to the program before the pipe:
/usr/bin/time -p printf 'fixture\n' | wc -c
# External time encloses the entire child Bash pipeline including shell overhead:
/usr/bin/time -p bash -c 'set -o pipefail; printf "fixture\n" | wc -c'
```

The expected output is `8` (plus timing records). The second form measures the external `printf` invocation, not `wc`. The third includes the child Bash startup and its waiting/child accounting. They are three different boundaries; do not compare them as equivalent implementations. Bash can run `printf` as a builtin, while external Time finds the executable. For functional correctness, verify the status and exact output. Without `pipefail`, `false | true` succeeds as a pipeline despite its first component failing. In a disposable shell `(set -o pipefail; time -p false | true; printf 'status=%s\n' "$?")` the expected status is 1. This deliberately failing shell builtin is a safe status demonstration, not a benchmark or host failure. For individual pipeline stages, capture `PIPESTATUS` immediately as an array before another command overwrites it. A timeout wrapper, shell, logging pipeline or extra checksum checker inside the timed boundary changes the question being measured.

### 4.2 Separate measurement from workload output

Timing and application errors normally share stderr. A naïve `2> timing.txt` on only the command can capture the application's stderr while missing Bash's timing report. To separate the two, group the timed command and redirect its own stderr separately:

```bash
{ time -p sha256sum small-fixture.txt >digest.txt 2>command.err; } 2>timing.txt
status=$?
```

The external GNU equivalent uses `-o` to isolate timing:

```bash
/usr/bin/time -p -o timing.txt sha256sum small-fixture.txt >digest.txt 2>command.err
status=$?
```

These snippets assume the private file and tools exist; use the guarded script in Section 8 rather than executing against arbitrary datasets. The two snippets use the same output names for illustration, so a later run would overwrite the prior report. The actual lab uses unique names per trial. A report is not evidence of success unless the command completed successfully and the correctness check passes. If timing or command invocation fails, a nonzero wrapper code is not a substitute for the workload's independently observed result.

## 5. Quantitative interpretation

Let R be positive elapsed seconds, U and S be nonnegative user and system CPU-seconds over the same measurement boundary. Define:

- Total CPU time C = U + S.
- Mean occupied logical-CPU equivalents E = C / R.
- One-CPU-relative utilization = 100 × C / R percent; it can exceed 100%.
- If N logical CPUs of unchanged effective availability are the chosen denominator, normalized capacity share = 100 × C / (R × N) percent. State N and what it means. If quotas or other constraints change, a static N is not a verified effective capacity. Never assume `nproc` is the exact bandwidth entitlement in every environment.

**Roadmap example (ILLUSTRATIVE):** R = 2 s, U = 3 CPU-s, S = 1 CPU-s. C = 4 CPU-s; E = 4 / 2 = 2 logical-CPU equivalents; one-CPU-relative utilization = 200%. With four available logical CPUs and no additional entitlement restriction, normalized capacity share = 4 / (2 × 4) × 100 = 50%. User-mode share of accounted CPU time = 3 / 4 × 100 = 75%; system-mode share = 25%. Those two shares describe CPU-time composition, not elapsed-time composition.

**Waiting example (ILLUSTRATIVE):** R = 2 s, total CPU time = 0.1 CPU-s. E = 0.05; one-CPU-relative utilization = 5%. This supports investigating waiting or limited execution, not a confirmed I/O bottleneck. A sleep, network response, lock, throttling or scheduler delay may produce a similar observation. R − C = 1.9 s is not a general measurement of wait time: when multiple tasks run simultaneously, CPU and waiting overlap, and C can exceed R. Even a single task requires more evidence to separate wait categories.

**Quota example (ILLUSTRATIVE):** 4 visible logical CPUs, fixed CPU bandwidth of 0.5 CPU equivalent; R = 8 s and C = 4 CPU-s. E = 0.5, visible-four-CPU share = 12.5%, share of stated quota = 100% on average under this simplified denominator. The last calculation alone does not establish throttling. Quota periods, hierarchy, affinity and observed enforcement events matter. See the later cgroup lesson for direct verification.

If displayed R is 0.00 s, E and ratios using R are **NA at this precision**, not infinite or zero. If displayed C is 0.00 s and R is positive, the displayed quotient is zero but true CPU use may be nonzero. When a denominator is zero, missing, rounded beyond usefulness or incompatible, do not compute a performance claim from it.

## 6. Repetition, baselines and comparison mathematics

Reuse lesson 02's measurement vocabulary. The aim is to measure the same correct work, with the same timer and scope, as far as practical. A first run may initialize the runtime, load shared libraries, warm instruction and data caches, fill the filesystem page cache or compile an execution path. A subsequent command process still has its own startup costs; warming OS caches does not preserve the exited process's private heap. A first run is not necessarily a known cold-cache trial. Record warm-up separately; never deliberately drop host caches, disable protections, force frequency, change scheduler priorities or run stress tests in this lesson.

Background jobs, CPU contention, scheduler migration, memory pressure, filesystem writeback, power management and virtual-machine scheduling can change repeated results. Observe within your authorized scope; do not kill other tasks to improve a result. Three trials are the roadmap's introductory minimum, not sufficient to claim statistical significance or precise tail percentiles. Report raw values, median and range; mean is useful but sensitive to outliers. Do not delete slow trials without a predefined exclusion criterion and record of why the trial was invalid. A failed workload is not merely a slow trial. A warm-up failure invalidates the planned comparison until corrected.

### 6.1 Worked comparison

SIMULATED, equal correct workload, same timing implementation and scope, fixed inputs:

| Implementation | Trial 1 (s) | Trial 2 (s) | Trial 3 (s) | Mean (s) | Median (s) | Min–max (s) | Range (s) |
|---|---:|---:|---:|---:|---:|---|---:|
| A baseline | 2.0 | 2.2 | 2.8 | 2.3333 | 2.2 | 2.0–2.8 | 0.8 |
| B candidate | 1.6 | 1.8 | 2.0 | 1.8000 | 1.8 | 1.6–2.0 | 0.4 |

For A: mean = (2.0 + 2.2 + 2.8) / 3 = 7 / 3 ≈ 2.3333 s; median = 2.2 s; range = 2.8 − 2.0 = 0.8 s. For B: mean = 5.4 / 3 = 1.8 s; median = 1.8 s; range = 0.4 s. Compare the same statistic (median): absolute time saved = 2.2 − 1.8 = 0.4 s; speedup = 2.2 / 1.8 ≈ 1.2222×; percentage elapsed-time reduction = (2.2 − 1.8) / 2.2 × 100 ≈ 18.18%. For identical completed work, reciprocal-time throughput improvement at these representative times is (2.2 / 1.8 − 1) × 100 ≈ 22.22%. This is not the same as 18.18% reduction. Neither is a measured population-level improvement or confidence interval. If B took 2.5 s instead, the elapsed reduction relative to 2.2 s would be negative (−13.64%), a regression at that representative point.

If A and B process 1,000 identical records at those median times, estimated representative throughputs are 454.55 and 555.56 records/s. If B skips 100 records, these throughput estimates no longer compare equivalent work. Check record counts, schema, values and error behavior as appropriate; a faster wrong output is not a successful optimization. For floating-point numerical pipelines, define acceptable tolerances and independent correctness checks beforehand rather than blindly requiring bitwise equality. The checksum lab uses exact deterministic bytes and exact digest comparison.

### 6.2 Design protocol

1. State the question and output contract: e.g. measure elapsed time and CPU consumption for hashing exactly 65,536 zero bytes.
2. Admit a safe lab, identify timer version, scope, environment, input size/digest, resource availability and relevant configuration. Record unknowns.
3. Freeze command, arguments, locale, input, output method and chosen statistic. Record whether initialization is inside the timed boundary.
4. Warm up outside the measured series; verify output. Do not label it a cold baseline.
5. Run three sequential measured trials; capture all raw time fields, exit statuses and correctness checks. Do not include validation time inside the measured boundary.
6. Summarize each group independently; flag zero/near-resolution measurements, missing trials and interfering events. Do not pool different timers or workloads. For an A/B implementation experiment, balance/interleave order where appropriate and repeat with the same workload and validation. The demonstration below groups timers for clarity, not for speed ranking.
7. Report findings, alternative explanations and limitations. Use more repetitions and appropriate independent measurement if the effect is small or inconsistent; do not escalate to uncontrolled resource use.

## 7. Extended GNU resource reports

Where GNU Time is confirmed, `-v` prints a detailed report and `-f` chooses fields. Use the local `man time` (or explicit package manual) and `man bash` to check support. The following values are not universally implemented or interpreted identically across platforms.

| GNU format | Interpretation and units | Do not infer |
|---|---|---|
| `%e`, `%U`, `%S` | elapsed, user and system seconds | exact task phase or wait cause |
| `%P` | CPU percentage relative to one CPU of elapsed accounting, formatted by utility | machine-wide CPU usage |
| `%M` | maximum resident set size in reported kilobytes (Linux rusage KiB) | sum of simultaneous RSS for entire descendant tree or GPU memory |
| `%F`, `%R` | major and minor page-fault counts | one physical disk operation per major fault |
| `%I`, `%O` | filesystem input/output operation accounting where supported | bytes, device IOPS or durable writes |
| `%w`, `%c` | voluntary and involuntary context-switch counts | exact lock wait, or proof of contention |
| `%x` | exit status field as reported by implementation | verified functional correctness |

On Linux, child maximum RSS accounting is not a peak sum across concurrent processes. Some kernel rusage fields are unmaintained and reported as zero; unsupported resource reporting must not be interpreted as actual zero demand. Resource metrics are lifetime summaries of the measured boundary, not a time series. CPU percentages printed by the utility may use finer internal values than the rounded `-p` seconds; do not require exact recomputation from printed zeros. Independent process-level samples can help identify phases but change measurement overhead and need aligned scopes.

## 8. Guided practical — three trials, two implementations

**Admission:** Use an ordinary user in a disposable, authorized Linux VM with Bash, GNU coreutils, awk and a writable private temporary directory. No production host, privileged account, arbitrary input, sensitive data, remote requests, stress, affinity changes, cache clearing or system settings changes. Use the script as written with only `--admitted` after confirming those conditions and sufficient temporary space (less than 1 MiB expected for the fixed fixture and reports). It creates one private 64 KiB zero-filled fixture, runs fixed finite operations, and cleans only its own directory. If the environment is unhealthy or commands hang, stop via the outer authorized lab supervisor (e.g. a separate `timeout -k 2s 20s bash time-lab.sh --admitted` around the complete script); do not wrap each measured workload in a timeout because it would change the measured boundary. A timeout or interruption invalidates an incomplete series. Do not use `sudo` or install packages merely to pass this exercise. Save the script locally as `time-lab.sh` and check `bash -n time-lab.sh`; then run `bash time-lab.sh --admitted`. Keep the sanitized stdout record; the raw temporary report files are removed on exit. The printed CSV preserves the raw numeric strings, not just aggregates. If a needed dependency is absent, use the analytical fallback in Section 9.

```bash
#!/usr/bin/env bash
set -euo pipefail
set +o posix
export LC_ALL=C
umask 077
if (( EUID == 0 )) || [[ $# != 1 || ${1-} != --admitted ]]; then
    printf 'REFUSED: ordinary user and explicit lab admission required\n' >&2
    exit 2
fi
for cmd in mktemp head sha256sum cmp sleep awk rm date uname; do
    command -v "$cmd" >/dev/null || { printf 'BLOCKED: %s\n' "$cmd" >&2; exit 3; }
done
base=${TMPDIR:-/tmp}
[[ $base == /* && -d $base && -w $base ]] || { printf 'REFUSED: absolute writable temporary base required\n' >&2; exit 2; }
work=$(mktemp -d "$base/time-lab.XXXXXXXX")
cleanup() {
    local rc=$?
    trap - EXIT
    if ! rm -rf -- "$work"; then
        printf 'CLEANUP FAILED\n' >&2
        (( rc != 0 )) || rc=5
    fi
    printf 'end_utc=%s status=%d\n' "$(date -u +%FT%TZ)" "$rc"
    exit "$rc"
}
trap cleanup EXIT
trap 'exit 130' INT
trap 'exit 143' TERM
cd -- "$work"
printf 'start_utc=%s kernel=%s bash=%s\n' "$(date -u +%FT%TZ)" "$(uname -r)" "$BASH_VERSION"
printf 'scope=owned foreground command; locale=C; order=grouped\n'
type -a time
head -c 65536 /dev/zero >small-fixture.txt
expected=de2f256064a0af797747c2b97505dc0b9f3df0de4f489eac731c23ae9ca9cc31
printf '%s  small-fixture.txt\n' "$expected" >expected.txt
check_output() {
    local task=$1 out=$2 err=$3
    [[ ! -s $err ]] || return 1
    if [[ $task == hash ]]; then
        cmp -s -- "$out" expected.txt
    else
        [[ ! -s $out ]]
    fi
}
# Only accept exactly one numeric real/user/sys field in order.
parse_time() {
    awk 'BEGIN {split("real user sys", key, " ")}
      NF != 2 || NR > 3 || $1 != key[NR] || $2 !~ /^[0-9]+([.][0-9]+)?$/ {bad=1}
      {v[NR]=$2}
      END {if (bad || NR!=3) exit 1; printf "%s,%s,%s\n",v[1],v[2],v[3]}' "$1"
}
printf 'group,trial,real_s,user_cpu_s,sys_cpu_s,exit_status,output_check\n' >trials.csv
measure_group() {
    local impl=$1 task=$2 group="${1}_${2}" i t values rc
    local -a command_args
    if [[ $task == sleep ]]; then command_args=(sleep 0.2); else command_args=(sha256sum small-fixture.txt); fi
    # Separate, untimed warm-up; exact same workload arguments.
    if "${command_args[@]}" >warm.out 2>warm.err; then :; else
        rc=$?; printf 'INVALID warm-up %s status=%d\n' "$group" "$rc" >&2; return 4
    fi
    check_output "$task" warm.out warm.err || { printf 'INVALID warm-up %s\n' "$group" >&2; return 4; }
    printf 'warmup=%s status=0 output=PASS excluded_from_summary\n' "$group"
    for i in 1 2 3; do
        t="${group}.${i}"
        rc=0
        if [[ $impl == bash ]]; then
            { time -p "${command_args[@]}" >"$t.out" 2>"$t.err"; } 2>"$t.time" || rc=$?
        else
            /usr/bin/time -p -o "$t.time" "${command_args[@]}" >"$t.out" 2>"$t.err" || rc=$?
        fi
        if (( rc != 0 )) || ! check_output "$task" "$t.out" "$t.err"; then
            printf 'INVALID group=%s trial=%s status=%d output_not_verified\n' "$group" "$i" "$rc" >&2
            return 4
        fi
        values=$(parse_time "$t.time") || { printf 'INVALID timing %s\n' "$t" >&2; return 4; }
        printf '%s,%d,%s,0,PASS\n' "$group" "$i" "$values" >>trials.csv
        printf 'trial_record=%s,%d,%s,0,PASS\n' "$group" "$i" "$values"
    done
}
measure_group bash sleep
measure_group bash hash
if [[ -x /usr/bin/time ]] && version=$(/usr/bin/time --version 2>&1) && [[ $version == *'GNU Time'* ]]; then
    printf 'external_timer=%s\n' "${version%%$'\n'*}"
    measure_group gnu sleep
    measure_group gnu hash
    # Separate extended report, not a fourth measured trial.
    /usr/bin/time -f 'elapsed_s=%e user_s=%U sys_s=%S cpu=%P maxrss_KiB=%M major=%F minor=%R in=%I out=%O voluntary=%w involuntary=%c exit=%x' \
        -o extended.time sha256sum small-fixture.txt >extended.out 2>extended.err
    check_output hash extended.out extended.err || exit 4
    printf 'extended_report (separate run):\n'
    # Read the one report line without touching other files.
    IFS= read -r line <extended.time
    printf '%s\n' "$line"
else
    printf 'PENDING: external GNU Time unavailable or version not confirmed\n'
fi
printf 'fixture_bytes=65536 sha256=%s\n' "$expected"
printf 'raw_trials:\n'
while IFS= read -r line; do printf '%s\n' "$line"; done <trials.csv
# Generated rows only; exactly three successful, validated trials per group.
awk -F, 'NR==1 {next}
  {g=$1; x=$3+0; n[g]++; sum[g]+=x; if(n[g]==1 || x<lo[g]) lo[g]=x;
   if(n[g]==1 || x>hi[g]) hi[g]=x; if(x==0) z[g]++}
  END {for(g in n) if(n[g]!=3) exit 1;
   print "summary: group,n,mean_s,median_s,min_s,max_s,range_s,zero_display_count";
   for(g in n) printf "%s,%d,%.4f,%.4f,%.4f,%.4f,%.4f,%d\n",g,n[g],sum[g]/3,sum[g]-lo[g]-hi[g],lo[g],hi[g],hi[g]-lo[g],z[g]+0}' trials.csv
printf 'NOTE: zero displayed duration => rate and speedup NA; no timer ranking.\n'
```

### 8.1 Walkthrough and expected behavior

The script refuses root and missing admission before creating any files. `mktemp -d` creates an unpredictable private path under the chosen temporary directory; `umask 077` limits exposure. Do not substitute an existing directory for `work`. The `EXIT` trap removes only the directory created by this invocation, reports cleanup failure as failure, and prints the final UTC timestamp. The temporary base must be absolute, writable and authorized. The fixed file contains 65,536 zero bytes, not production data. `head -c` caps the read from `/dev/zero`; it does not read indefinitely. The expected SHA-256 is a precomputed independent fixture value. The checksum command outputs exactly the digest and filename line; `cmp` checks bytes, not just exit status. The sleep control expects empty output and no error; its actual duration can exceed the requested sleep. Warm-ups are untimed and verified. Each invocation has separate stdout, stderr and time files. The Bash grouping captures the timing report separately from the command's stderr. GNU Time's `-o` isolates its report.

The parser rejects missing, extra, malformed or out-of-order fields; it does not interpret a failure diagnostic as a numeric measurement. The summary operates only on rows generated after verification, groups by implementation and workload, and requires exactly three values per group. For three values the median equals sum minus minimum minus maximum (including ties). The four displayed decimal places of the summary are formatting for calculations, not instrument precision. No rate is computed from an unresolved duration. `awk` group order is not guaranteed; use group labels, not row order. The GNU version line may not provide a version number on every build; record the literal string and package version if independently known rather than inventing a version.

Expected: three `bash_sleep` records near or above the nominal 0.2 s after rounding, three `bash_hash` records possibly 0.00 s, and corresponding `gnu_*` records if GNU Time exists. The script does not enforce a particular duration because background scheduling and display precision vary. If all elapsed checksum values round to zero, correctness has been tested but the time resolution is insufficient for a meaningful speed comparison. Do not make the fixture dangerously large or spin indefinitely to obtain a nonzero duration. A higher-resolution facility or explicitly scoped, bounded repetition of identical work can be a future exercise after a new admission and measurement plan; a batch timing includes its loop and startup policy, not an exact individual operation duration.

Record the start/end UTC, timer versions, raw rows, summaries, scope, correctness and whether the GNU report was available. Independently verify cleanup by inspecting only the created private directory or the sandbox's own test harness; do not scan unrelated directories. An exit 0 with a GNU `PENDING` message means the Bash path completed but external verification remains incomplete. A nonzero status means the current practical attempt is incomplete, not that the intended measured command necessarily failed. Preserve the failure status and rerun only after correction. The script publishes each verified row immediately as `trial_record=...`, and repeats those rows as a CSV table on successful completion; do not count them twice. It does not publish timings for a failed output check. Preserve failure diagnostics separately. If an interrupted run produces partial evidence, label it as incomplete; do not combine trials from unrelated runs silently.

## 9. Offline analytical practical — exact roadmap examples

This fallback requires no live timing or hardware access. Use the simulated Section 5 inputs and Section 6 table. Calculate the result by hand first. The following Python 3 exercise is optional (Python is not a prerequisite for the Linux stage); reuse basic structured data and validation concepts or perform the same calculations on paper. It checks exactly three finite, nonnegative duration values per group. A zero displayed duration is allowed for descriptive summaries, but comparisons involving a nonpositive median or any unresolved zero in the groups are withheld. Run only the fixed, tiny dataset; this is not a general benchmark collector.

```python
from decimal import Decimal
from statistics import median


def summarize(values):
    if len(values) != 3:
        raise ValueError("exactly three trials required")
    if any(not isinstance(v, Decimal) or not v.is_finite() or v < 0 for v in values):
        raise ValueError("finite nonnegative Decimal durations required")
    return {
        "mean": sum(values) / 3,
        "median": median(values),
        "min": min(values),
        "max": max(values),
        "range": max(values) - min(values),
        "zero_count": sum(v == 0 for v in values),
    }


def compare(a, b):
    x, y = summarize(a), summarize(b)
    if x["zero_count"] or y["zero_count"]:
        return None
    return {
        "saved_s": x["median"] - y["median"],
        "speedup": x["median"] / y["median"],
        "reduction_pct": (x["median"] - y["median"]) / x["median"] * 100,
        "throughput_gain_pct": (x["median"] / y["median"] - 1) * 100,
    }


if __name__ == "__main__":
    a = list(map(Decimal, ("2.0", "2.2", "2.8")))
    b = list(map(Decimal, ("1.6", "1.8", "2.0")))
    print("SIMULATED inputs; CALCULATED outputs")
    for label, values in (("A", a), ("B", b)):
        print(label, {k: str(v) for k, v in summarize(values).items()})
    result = compare(a, b)
    print({k: f"{v:.4f}" for k, v in result.items()} if result else "NA")
```

The `Decimal` representation retains decimal input values and avoids binary floating point surprises in these small examples; repeating decimal divisions are rounded by the decimal context. The median and range are computed independently of the Bash summary algorithm. Expected median A 2.2, B 1.8; saved 0.4 s; speedup 1.2222×; reduction 18.1818%; reciprocal throughput gain 22.2222%. For A = [0.00, 0.00, 0.00] and B = [0.00, 0.01, 0.00], the descriptive means can be computed but `compare` returns `None`. This deliberate conservative rule protects comparisons at unresolved precision; a nonzero measured duration is still not automatically sufficient precision. No historical or actual system measurement is invented.

## 10. Six diagnostic case studies

All cases below are **SIMULATED**; they are independent teaching examples, not observations from the lab. For each, predict a discriminating measurement and state an alternative explanation before reading the interpretation.

| Case | Evidence | Interpretation and next safe check |
|---|---|---|
| A — serial preprocessing | 8 visible CPUs; real 10 s, user 9.6 s, sys 0.4 s; unchanged record count | E = 1; 12.5% of the stated eight-CPU denominator. Serial work is a hypothesis, not a proven single-thread process. Check owned task/thread and logical-CPU intervals; consider affinity or quota. |
| B — concurrent workers | real 5 s, user 14 s, sys 1 s; four available CPUs | E = 3, one-CPU share 300%, four-CPU share 75%. CPU time exceeds elapsed legitimately. Check equal completed work and resource entitlement before claiming scaling. |
| C — checkpoint delay | real 20 s, user 0.6 s, sys 0.4 s | E = 0.05. Waiting is plausible. Align application checkpoint timestamps with scoped process and device observations. Network, lock or throttling may be alternatives. |
| D — first-run effect | same validated digest, first run 1.2 s, subsequent runs 0.4, 0.5, 0.4 s | Later median 0.4 s, range 0.1 s. Warm-up, page cache, startup or background activity may explain the difference. Do not assert a controlled cold-cache speedup. |
| E — apparent optimization | baseline median 2.2 s for 1,000 records; candidate 1.8 s for 900 records | Reject comparison until output contract is met. A speedup calculation is numerically possible but invalid as a claim about identical work. Verify missing records and rerun. |
| F — tracing overhead | untraced 40 ms, traced 60 ms, same correct output in a single illustrative pair | Difference +20 ms, relative difference +50%. The traced boundary is not the untraced baseline. Repeat both modes with controlled inputs to characterize observer effect; do not attribute every difference to tracing from one pair. |

For case B, fewer elapsed seconds and more CPU-seconds might be desirable for latency-sensitive processing but undesirable for CPU-cost-constrained workloads. Consider throughput and resource consumption jointly. For case C, kernel errors or SMART health warnings would require safe independent evidence and escalation, not device stress or self-tests. For an inference workload, CPU time of a client does not measure GPU compute or remote-model execution. Use future accelerator-specific metrics rather than dividing CPU seconds by GPU utilization.

## 11. Evidence, engineering decisions and trade-offs

Use the evidence labels from lesson 02: OBSERVED for actual admitted execution with command, time, scope and status; DOCUMENTED for tool semantics; SIMULATED or ILLUSTRATIVE for invented examples; CALCULATED for derived results; ESTIMATED for approximate planning; HYPOTHESIS for testable causes; VERIFIED FINDING for scoped corroboration; and PENDING/BLOCKED for missing evidence. A simulated fixture executed on a real machine can have genuine observed command results without becoming a production benchmark.

Prepare the following private report, then sanitize paths and environment identifiers before sharing:

| Field | Required record |
|---|---|
| Question and scope | Work completed; timer boundary; whether child completion, shell startup, I/O and validation are included |
| Environment | Linux/kernel, Bash and GNU Time version, resource entitlement and known unknowns; no sensitive host identity |
| Input and contract | Fixture size, expected digest, verified output/status, no private dataset |
| Method | Exact commands, warm-up policy, locale, timer format, order, count, UTC window and known clock/resolution limits |
| Raw data | Three individual trials per group, elapsed/user/sys, status, output verification; explicit missing/failure status |
| Summary | Mean, median, min, max, range; CPU equivalents where meaningful; zero-display flags |
| Interpretation | What result is supported and what is not; at least one alternative explanation and next discriminating check |
| Safety/cleanup | Ordinary user, fixed bounded work, private directory removed; any failure or interruption |

In production engineering, representative measurement often involves repeated load shapes and distributions, but this stage covers only safe local measurement fundamentals. For example, a preprocessing pipeline can optimize parsing, serialization or worker count, then compare equivalent validated datasets. A service can measure end-to-end request latency separately from server CPU usage. A training pipeline can compare batch preparation and checkpoint duration, but GPU asynchronous launch may finish before the GPU work; later GPU-specific synchronization-aware measurements are required. A faster implementation may increase resource cost, memory peaks or queueing under contention. A latency reduction must be balanced against correctness, throughput, peak resources, failure behavior and cost under the actual business objective.

`time` is cheap relative to invasive tracing in many workloads, but its overhead is not universally negligible, especially for very short commands. Extra shell creation and file redirection may dominate a tiny workload. Record the measured scope rather than subtracting an assumed fixed overhead. Separate warm-up policy from experimental evidence. Measurements can be repeated in a quieter authorized environment if background interference is suspected; do not modify global system settings to make a chart look cleaner. Actual production observability architecture, performance counters, cgroup quota enforcement and NUMA are owned by downstream lessons.

## 12. Common mistakes and corrective approaches

| Mistake | Correction |
|---|---|
| Calling Bash `time` a normal executable | Use `type -a time` and select Bash reserved word or explicit executable path. |
| Equating `sys` with all I/O waiting | It counts charged kernel execution, not all syscall elapsed time. |
| Assuming user + sys cannot exceed real | Concurrent tasks accumulate CPU time across logical CPUs. |
| Calling `100 × C/R` host utilization | State one-CPU denominator; normalize only with a defensible capacity basis. |
| Computing `real − user − sys` as total blocked time | Concurrent execution overlaps; the difference is not a general wait metric. |
| Treating rounded 0.00 as a zero-duration operation | Mark ratio unavailable and choose an appropriate bounded measurement method. |
| Pooling timings from different implementations/scopes | Group separately; compare matched boundaries and outputs. |
| Treating a checksum warm-up as cold-cache evidence | Record warm-up and cache state as known or unknown; no forced cache clearing. |
| Accepting fastest run alone or discarding inconvenient trials | Keep raw data and planned summary; document invalidation reasons. |
| Treating `%M` as total peak RSS of the process tree | Interpret the Linux reported max RSS accounting boundary. |
| Interpreting `%I` as bytes | These are operation-accounting fields, not byte totals. |
| Losing pipeline failures | Use `pipefail` and immediate status checks; verify all critical outcomes. |
| Timing a launcher while ignoring asynchronous children | Verify completion semantics and record boundaries. |
| Claiming a speedup despite different results | Correctness and equivalent work are mandatory before comparison. |

## 13. Independent practice

Do not run new uncontrolled workloads to solve these questions. Use the admitted lab only, or paper and simulated records when live execution is blocked. Attempt before consulting the answer guide.

1. An illustrative report has real 3 s, user 4.5 s, sys 1.5 s and four available logical CPUs. Calculate total CPU seconds, CPU equivalents, one-CPU and normalized shares, and explain why elapsed is less than CPU time.
2. A synthetic report gives real 5 s and total CPU 0.25 s. Calculate CPU equivalents and one-CPU share. Give three competing explanations and an appropriate scoped follow-up observation. Explain why a waiting-category total cannot be inferred.
3. Three valid simulated elapsed times are 1.1, 1.7, 1.4 s. Compute mean, median, min, max and range. If the longest trial is a genuine correct run under the chosen policy, should you delete it? Explain.
4. A simulated baseline median is 8 s; candidate median 6 s. Calculate absolute saving, speedup, elapsed reduction and reciprocal throughput improvement for identical work. Explain the difference between the last two metrics.
5. Predict which programs are timed in the three pipeline examples in Section 4.1. In the admitted lab, use the harmless `printf`/`wc` pipeline and verify output 8; use the synthetic `false | true` case to explain why status propagation matters. If the external utility is missing, label its branch pending.
6. Execute the Section 8 script once with admission. Submit all raw trial rows, each group's median/range, correctness and cleanup. State whether any time displayed zero; do not rank timers by those values. If only paper study is possible, use the simulated table in Section 6, mark execution PENDING and calculate the same summaries.
7. A hypothetical external GNU report shows max RSS 65,536 KiB and 500 minor faults, 2 major faults, 12 input operations and 3 voluntary switches. Convert the RSS to MiB; explain what cannot be inferred about the whole tree, physical I/O bytes and wait duration. Explain the significance of fields that are unsupported.
8. Design a fair three-trial A/B experiment for a deterministic preprocessing change (paper only). Specify input and output contract, timer and scope, warm-up, ordering, background interference, resource denominator, raw evidence, invalidation policy and decision criteria. Add a case where observed performance improves but correctness fails; state the decision. No new application code or deployment is required.

### Answer guide

1. C = 6 CPU-s, E = 2, one-CPU share 200%, normalized four-CPU share 50%. Concurrent threads/processes can execute at the same time; neither the precise thread count nor the physical-core throughput follows from this total.
2. E = 0.25 / 5 = 0.05; 5%. Sleep, lock or network response (or resource scheduling) are plausible. Compare application progress and aligned owned process/device/network evidence as applicable; no distinct wait categories are established by the time values.
3. Mean = 4.2/3 = 1.4 s, median 1.4 s, min 1.1 s, max 1.7 s, range 0.6 s. Retain the longest trial unless a predefined invalidation rule applies. A slow valid result is evidence of variability.
4. 2 s saved; 8/6 ≈ 1.3333×; 25% elapsed reduction; 33.33% representative throughput increase. The denominators differ, and the reciprocal relationship assumes equal completed work.
5. Bash times the pipeline; external Time before the pipe times only external `printf`; external Time wrapping Bash times the child shell pipeline scope. Expected `wc` output 8. Without `pipefail`, a failed first stage may be hidden; with it the example reports status 1. Capture status separately from timing.
6. Answers depend on actual measurements. A correct submission has no invented numbers; all measured rows are preserved, correct outputs are verified, and missing trials are marked. An exit status of zero is not sufficient without the digest check. Zero elapsed fields do not support a rate/speedup claim. Paper-only baseline and candidate medians are 2.2 and 1.8 s, ranges 0.8 and 0.4 s respectively.
7. 65,536/1,024 = 64 MiB. Maximum RSS is not a concurrent tree-wide peak; faults are not direct counts of device operations; input operations are not byte counts; switches do not establish blocked duration. Missing/unsupported metrics must remain unknown.
8. Accept a plan only if it uses identical input and correct output, same measurement boundary, independent correctness check, fixed resource policy, separated warm-up and all raw trials; order and interference must be documented. Wrong output fails the comparison regardless of apparent time savings. Three trials establish a learning-scale comparison, not statistical significance.

## 14. Mastery verification and next dependencies

| Gate | Required evidence |
|---|---|
| Knowledge | Explain real/user/sys and two timing implementations without AI assistance. |
| Quantitative | Independently reproduce the original 2 s/3 s/1 s example and the waiting example; calculate median, range, speedup and improvement correctly. |
| Practical | Three valid sleep and checksum trials per available timer; verify expected digest and stdout/stderr isolation, preserve raw data and cleanup. |
| Diagnostic | Explain two competing causes of low CPU consumption and one cause of high aggregate CPU time; propose a discriminating authorized check. |
| Safety | Explain why cache clearing, stress, unrelated process changes and timing production workloads are out of scope. |
| Evidence | Distinguish observed, simulated, calculated and pending data; state resolution, timer scope and missing information. |

Pass knowledge and numerical gates with correct reasoning and all calculations; pass practical only on actual verified execution in the admitted environment. If a timer is unavailable, complete the offline gate but keep the corresponding live gate PENDING. If any output is incorrect, any required status missing, or a safety rule violated, stop and correct the specific gap before claiming mastery. This document's completion does not itself assess your mastery.

Next scheduled lesson: `22-perf-stat-and-hardware-counter-awareness.md`. Reuse this lesson's timing boundary, matched workload, correctness checks and measurement variability when interpreting hardware counter data. Later `23-numactl-lstopo-and-numa-locality-awareness.md`, cgroup resource limits and integrated performance investigations build on the same methods. Do not start those lessons until instructed.
