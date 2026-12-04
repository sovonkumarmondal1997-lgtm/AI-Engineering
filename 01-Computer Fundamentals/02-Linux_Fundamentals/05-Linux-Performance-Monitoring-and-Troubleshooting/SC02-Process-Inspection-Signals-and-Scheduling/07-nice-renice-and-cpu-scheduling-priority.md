# nice, renice, and CPU Scheduling Priority

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `05-Linux-Performance-Monitoring-and-Troubleshooting/`  
**Subcategory:** `SC02-Process-Inspection-Signals-and-Scheduling/`  
**Lesson:** 07 — CPU scheduling priority  
**Level:** Beginner to advanced foundational Linux operations

## 1. Purpose, prerequisites and learning outcomes

A data preparation job and an interactive application may both need CPU time. Linux can arbitrate between their runnable threads. Niceness is one input to that arbitration, not a command that makes a processor faster. In this lesson you will learn to lower the CPU scheduling urgency of an authorized background job, verify the actual change, and determine whether it is an appropriate response to measured contention.

### 1.1 Prerequisite check

| Knowledge | Reuse |
|---|---|
| Stage 0 CPU architecture and OS process management | Logical CPUs, context switching, runnable threads and execution states |
| Module 01 command line and job control | Quoting, child PID (`$!`), `wait`, exit status |
| Module 02 system administration | Ownership, least privilege, limits, cgroup awareness |
| [Lesson 02](../SC01-Performance-Fundamentals-and-System-Baselines/02-measurement-baselines-units-sampling-and-observer-overhead.md) | Matched baselines, units and sampling |
| [Lesson 03](../SC01-Performance-Fundamentals-and-System-Baselines/03-uptime-w-load-average-and-linux-pressure.md) | Load and pressure, not CPU percentages |
| [Lesson 04](04-ps-process-tree-pstree-and-process-states.md) | PID, PPID, thread, state and ownership |
| [Lesson 05](05-pgrep-pkill-kill-signals-and-graceful-termination.md) | Identity verification and finite child cleanup |
| [Lesson 06](06-top-htop-and-per-process-resource-observation.md) | CPU normalization, NI and PR fields, sampling |

Before continuing, explain why a sleeping thread needs no CPU until it wakes, how to identify your own child process, and why `ps %CPU` is not a current interval average. If any answer is unclear, revisit the corresponding lesson. Having read a lesson does not establish practical mastery.

### 1.2 Outcomes

By the end you should be able to distinguish nice values, scheduler policy, relative weights and CPU bandwidth limits; predict inherited niceness; read and verify `NI` and `CLS`; choose `nice` for a new command and `renice` for an authorized existing task; explain permissions, PID reuse and restoration limits; calculate illustrative CPU shares; distinguish CPU contention from I/O wait, memory pressure and quotas; and produce a reproducible, safe change record. Advanced here means foundational diagnostic judgment, not kernel scheduler tuning, real-time engineering or production change authority.

Study in order: theory → worked examples → guided observation → simulated competition → independent exercises → mastery gate.

## 2. CPU scheduling: what happens inside Linux?

### 2.1 Runnable does not mean currently executing

A program can create a process containing one or more threads. A thread is a schedulable execution entity. When it is runnable, it can be selected to run on an eligible logical CPU. A runnable thread may be executing now or waiting for its turn. A thread waiting for a timer, input or synchronization may be sleeping instead. The scheduler cannot make a sleeping thread complete its external dependency simply by giving it higher priority.

```text
 Application A              Application B
   thread A1                  thread B1
       |                          |
       +------- runnable ---------+
                   |
        eligible CPU / run queue
                   |
       scheduler chooses next task
                   |
            logical CPU executes
                   |
        preemption / blocking / exit
                   |
        ready again or waiting elsewhere
```

The figure is conceptual. Actual Linux scheduling includes per-CPU queues, balancing, policy classes, task groups, timers, wake-ups and architecture-dependent behavior. A context switch saves one task's execution context and restores another. Switches, migrations and cache disruption can cost time. Scheduler decisions balance responsiveness, fairness, throughput and policy constraints.

### 2.2 Capacity, demand, contention and saturation

One logical CPU supplies at most about one CPU-second of execution per elapsed second; computational output per CPU-second can vary with frequency, SMT, memory access and instruction mix. Two continuously runnable threads eligible only for the same logical CPU compete for that CPU. If each has a separate unconstrained CPU, they may both execute concurrently. A blocked thread is not necessarily competing for CPU time. A four-CPU host may expose only one eligible CPU to a workload or limit its aggregate CPU time through cgroups.

| Concept | Meaning | Example |
|---|---|---|
| Demand | CPU execution requested by runnable work | Two threads both want a full CPU |
| Utilization | Consumed CPU time divided by a stated time/capacity | 0.8 CPU-s in 1 elapsed s = 80% of one CPU |
| Contention | Runnable tasks competing for limited eligible capacity | Two tasks assigned to one CPU |
| Saturation | Demand cannot be served immediately | Runnable work queues or is throttled |
| Weight | Relative preference for distributing CPU service | A normal thread competes with a niced thread |
| Reservation | Explicit resource guarantee under an applicable mechanism | Not provided by nice values |
| Quota | CPU bandwidth ceiling over a period | `cpu.max` in cgroup v2 |

Do not assume high CPU utilization is bad; productive compute can use all available CPU time. Diagnose whether useful progress or a required latency objective is constrained.

## 3. Niceness and scheduling priority

### 3.1 The scale

Niceness (`NI`) is a signed, dimensionless scheduling attribute. On Linux, the ordinary user-visible range is -20 through +19, with 0 the usual default, not a guaranteed inherited setting. More positive means more willing to yield relative CPU share under ordinary fair scheduling; more negative means stronger relative scheduling weight. The term “nice” refers to being considerate toward competing work, not to the numerical priority displayed by every tool.

```text
 -20                 0                 +19
 higher relative     usual default     lower relative
 fair-class weight                      fair-class weight
 <---------------- numerical NI increases ---------------->
```

| NI | Interpretation in ordinary fair scheduling |
|---:|---|
| -20 | Highest relative weight in the nice range; not real-time |
| -5 | Higher weight than a comparable NI 0 task |
| 0 | Usual starting point |
| +5 | Lower weight than NI 0 |
| +10 | Lower still |
| +19 | Lowest weight in the nice range; still eligible to run |

A lone continuously runnable NI +19 task can still occupy nearly an entire eligible CPU if no competing work or other constraints prevent it. NI +19 is not a 19% CPU limit, and it is not equivalent to SCHED_IDLE.

### 3.2 How nice influences the fair scheduler

Linux fair scheduling converts the nice attribute into a relative weight. The exact algorithms depend on kernel version and configuration. Classic CFS accounts weighted virtual runtime; execution advances virtual runtime faster for lower-weight tasks. In a simplified CFS explanation, virtual-runtime increment is proportional to elapsed CPU execution multiplied by the reference weight and divided by the task weight. This is an intuition about normalized service, not the exact complete implementation.

Modern kernels began transitioning to EEVDF in Linux 6.6. EEVDF uses weighted virtual time to reason about whether a task is owed CPU service (eligibility) and selects eligible work according to virtual deadlines. It still aims for fair weighted service, but does not simply choose the highest priority number or the earliest task in a FIFO queue. Exact wake-up and latency behavior varies across kernel versions. Alternative schedulers can change semantics; verify the environment before treating a model as predictive.

```text
 nice value -> scheduling weight -> relative service accounting
                                  -> choice among eligible tasks
                                  -> observed CPU time and workload progress
```

Nice changes the preference, not the number of CPU cores, clock speed, memory bandwidth, amount of work or correctness. It does not directly control GPU kernel scheduling, storage-device bandwidth, network traffic or memory allocation. Some other policies and components may use related attributes separately; do not assume direct control.

### 3.3 Per-thread scope and inheritance

POSIX describes nice as a process attribute, but Linux permits different nice values for different threads. A `renice` operation targeting the PID of a multithreaded process should not be assumed to update every thread. Inspect thread IDs using `ps -L` for an authorized process, and defer multi-thread or process-group changes to a later managed workflow. This lesson intentionally uses single-threaded fixtures. A forked child inherits niceness; executing another program with `exec` preserves it. Starting a command through `nice` changes the child execution context, not the parent shell.

### 3.4 Distinguish NI, PR and scheduling policy

| Field | Interpretation |
|---|---|
| `NI` / `ni` | Nice value, dimensionless signed integer |
| `PR` (top) / `pri` (ps) | Tool-specific representation of scheduling priority; not necessarily the same scale or direction |
| `CLS` (`ps -o cls`) | Scheduling class/policy abbreviation, e.g. TS for ordinary time-sharing in procps |
| `RTPRIO` (`ps -o rtprio`) | Static real-time priority where applicable; may show a placeholder for ordinary tasks |
| `STAT` | Current process state and flags; `N` can indicate lower priority in procps |
| `%CPU` | Tool-specific CPU-time ratio with a defined window and denominator |

Do not derive a universal formula between `PR` and `NI` from one tool. Consult the installed manual. `ps` and `top` may express priority differently. Increasing a real-time priority number is not the same operation as increasing a nice number.

## 4. Scheduling weights and worked calculations

Use these theoretical examples only under explicitly stated assumptions: continuously runnable single-threaded fair-class tasks, same scheduling group, one shared eligible logical CPU, no tighter quota, no competing external work and sufficient observation time. They model long-run shares, not guaranteed instantaneous results.

Illustrative weight table (representative standard Linux fair-scheduler weights):

| Nice | Weight |
|---:|---:|
| 0 | 1024 |
| +5 | 335 |
| +10 | 110 |
| +19 | 15 |

For the examples, weight is dimensionless; a share is weight divided by the sum of weights of competing tasks. Actual kernels can differ in scheduling implementation and group configuration. The approximate relative step between neighboring nice values is multiplicative, around 1.25; integer weights are rounded. Do not interpret this as 25 percentage points of utilization.

### Example A — equal weights

Two NI 0 tasks share one CPU. Total weight = 1024 + 1024 = 2048. A's share = 1024 / 2048 = 0.5 = 50%; B's share is also 50%. Across a theoretical 2-second measurement window, each receives 1 CPU-s. Each still needs enough work to use that share.

### Example B — normal versus background task

A at NI 0 and B at NI +5: total weight = 1359. A's share = 1024 / 1359 × 100 ≈ 75.35%; B's = 335 / 1359 × 100 ≈ 24.65%. Over 2 seconds the theoretical service is approximately 1.507 and 0.493 CPU-s. This is not a measured performance result or a throughput guarantee.

```text
 Equal NI:        A [==========] B [==========]
 A=0, B=+5:       A [===============] B [=====]
                conceptual proportions, not live CPU samples
```

### Example C — NI +10

A at NI 0 and B at +10: total weight = 1134. A ≈ 90.30%; B ≈ 9.70%. The ratio 1024/110 ≈ 9.31:1. If A blocks and B remains runnable, B can use otherwise available capacity. A lower preference need not waste CPU capacity.

### Example D — multicore denominator

During 2 elapsed seconds a task obtains 1.5 CPU-s. One-CPU-normalized usage = 1.5 / 2 × 100 = 75%. On a four-CPU allocation with all four fully available, aggregate-capacity usage = 1.5 / (2 × 4) × 100 = 18.75%. This arithmetic does not show why the task got that CPU time. A single runnable thread cannot run on four CPUs simultaneously.

### Example E — quota versus weight

A hypothetical cgroup `cpu.max` value `50000 100000` allows 50,000 μs per 100,000 μs period, or 0.5 CPU equivalent sustained (ignoring burst and tighter ancestor limits). NI 0 cannot override the ceiling. If both tasks share this group and contend in the proportions from Example B, theoretical CPU service over 2 seconds is at most 1 CPU-s in total, distributed approximately 0.753 and 0.247 CPU-s under the simplified assumptions. Quota enforcement is periodic, not a guarantee of constant execution.

### Example F — workload results and trade-offs

ILLUSTRATIVE: a foreground request median falls from 120 ms to 90 ms while a background job finishes in 45 s instead of 30 s. Latency reduction = (120 − 90)/120 × 100 = 25%. Background elapsed-time increase = (45 − 30)/30 × 100 = 50%. Foreground speedup = 120/90 ≈ 1.33×. This is a trade-off, not universal improvement. Require same request population, input, correctness, capacity, repeated windows and error rate. Do not claim causality without a controlled comparison.

## 5. Policy, groups and effective capacity

| Mechanism | Purpose | Boundary |
|---|---|---|
| SCHED_OTHER (normal) | Ordinary fair CPU scheduling | Nice influences relative weight |
| SCHED_BATCH | Noninteractive fair scheduling with batch-oriented wake-up behavior | Nice still relevant; no change in this lesson |
| SCHED_IDLE | Very low CPU scheduling preference | Nice does not govern this policy's priority in the ordinary way |
| SCHED_FIFO / SCHED_RR | Real-time policies with static priorities | Different rules, can starve ordinary tasks; never modify here |
| SCHED_DEADLINE | Runtime, deadline and period based scheduling | Separate admission and scheduling model; awareness only |
| Affinity / cpuset | Eligible CPU set | Not CPU-time reservation; no writes here |
| cgroup `cpu.weight` | Relative group service under contention | Hierarchical; not individual NI |
| cgroup `cpu.max` | Group CPU bandwidth limit | Not increased by lowering NI |
| Autogroup | Session-related grouping where configured | May make nice matter chiefly within a group |

Group scheduling can distribute available CPU time among groups before distributing it among tasks within each group. A process with NI 0 in one group may not receive more total CPU time than NI +10 in another. Autogroup may group tasks by session; a non-root CPU cgroup can override its effect. Group membership, sibling weights, hierarchy, quotas, affinity, other classes and virtualization can all affect measurements. Do not write to `/proc/.../autogroup`, `cpu.weight`, `cpu.max`, cpuset interfaces or scheduler settings. Detailed cgroup mapping and PSI interpretation belong in Lessons 24 and 25.

## 6. Using `nice` to launch a new command

Use a new disposable process when a batch job's intended priority is known before launch. GNU `nice` is commonly part of coreutils; other utilities or shell builtins can differ. `type -a nice` and the installed manual identify the implementation. `nice` without a command displays the inherited nice value of the utility invocation. GNU syntax:

```text
nice -n ADJUSTMENT COMMAND [ARGUMENTS...]
```

`ADJUSTMENT` is added to the inherited value, subject to range and authorization. Default adjustment when a command is supplied without `-n` is +10 for GNU nice. Example: inherited NI 0 plus +5 = NI 5; inherited NI 3 plus +5 = NI 8. Starting from +17 and adding +5 would exceed the scale; Linux can clamp, but the guided lab rejects such cases rather than relying on it. A negative adjustment raises urgency and may require special permission; it is not allowed in this lesson.

GNU `nice` commonly uses status 125 for its own failures, 126 when command exists but cannot execute, 127 when the command cannot be found, otherwise command status. Check diagnostics and read back the actual NI because some implementations/failure cases can continue with unchanged priority. `nice` is not a Bash pipeline-wide policy operator: a command launched with it inherits the value, but unrelated pipeline commands started by the parent shell do not automatically receive that value. Use an explicitly scoped child wrapper when needed; no shell-wide change.

## 7. Using `renice` for an existing task

`renice` changes the nice attribute of selected existing tasks. The typical Linux util-linux form is:

```text
renice --priority TARGET -p VERIFIED_PID
```

This syntax is documented, not a standalone command to paste with placeholders. The modern util-linux `--priority` option sets an absolute value, whereas `--relative` specifies a delta. Older versions may not implement these long options. Traditional util-linux `renice 10 -p PID` uses an absolute target; `renice -n 10 -p PID` can be relative when `POSIXLY_CORRECT` is set (and POSIX specifies relative `-n`). Verify the installed implementation and exact behavior. The guided script uses explicit `--priority` when documented by local help, otherwise stops; the traditional syntax remains a documented comparison, not a blindly attempted fallback.

| Selector | Scope | Lesson boundary |
|---|---|---|
| `-p` | Individual PID/task ID | Only verified single-threaded child |
| `-g` | Process group | Awareness only; may affect many tasks |
| `-u` | User's processes | Awareness only; never run here |

`renice` is a state-changing operation. A zero exit status does not prove identity or sustained state. Inspect NI before and after, record status, observe workload progress and verify child completion. Do not treat a process name or a successful `kill -0` as identity proof. A PID can be reused; check ownership, parent, process state and start time, and avoid mutation when any check fails. Numeric PID checks have residual time-of-check/time-of-use risk. Production tooling may use stronger supervision and identity mechanisms; this lesson does not claim atomic PID verification.

## 8. Authorization and reversibility

Ordinary users typically may increase numerical nice values for tasks they are allowed to change, thereby lowering urgency. Decreasing a nice value may need `CAP_SYS_NICE` or an applicable soft `RLIMIT_NICE`. Linux computes the lowest permissible nice value under the resource-limit rule as `20 - rlim_cur` for useful finite values 1–40. For example, soft limit 25 corresponds to -5; soft limit 10 corresponds to +10. These calculations are illustrative, not permissions grants. Ownership, namespaces, capabilities and other policy checks still apply. Read-only inspection of `Max nice priority` in `/proc/self/limits` is useful but not enough to prove authority. Do not modify limits, elevate privileges or alter capabilities in the lab.

Common underlying errors include insufficient privilege for increasing urgency, unauthorized ownership and no matching task. Read command diagnostics rather than guessing exact errno from utility text. Stop on failure. Do not repeatedly retry, invoke `sudo`, change permissions, change cgroups or grant capabilities.

**Restoration warning:** an ordinary user who successfully changes NI 0 to +10 may not be able to change it back to 0 on that same live task. Prior approval for the original state does not guarantee kernel permission to restore it. Instead, in a disposable exercise, allow the changed child to finish naturally and verify the unchanged parent baseline; a future newly launched child inherits the parent's value. That is cleanup and replacement, not in-place rollback. For real workloads, a documented recovery plan might include an authorized supervisor restart with checkpoint recovery, but only if service impact and data integrity have been assessed. If a rollback is essential and unavailable, do not make the change.

## 9. Laboratory admission and safeguards

The following demonstrations are Tier A/B per the roadmap: read-only metadata plus lowering urgency of one finite owned child. Use an explicitly admitted ordinary-user private Linux shell, preferably a disposable local VM. Never run as root. Do not use a shared server, real service, training job, interactive desktop task or other user's process. Review installed tool help and versions, ensure stable resource headroom and private working directory, and stop on unexpected output, unsupported flags or identity mismatch. Do not install tools just to complete the exercise without the stage package-review procedure.

All expected outputs below are ILLUSTRATIVE; record your own execution as OBSERVED only if actually run. For this lesson no deliberate load, CPU pinning, policy changes, artificial starvation, signals or cgroup writes are required. The 8-second sleep child uses minimal resources and terminates on its own; it demonstrates state change, not a CPU-share experiment. Use a fresh dedicated Bash process for each script (save code privately; run with `bash scriptname.sh`); do not source scripts into your main shell. Set `LAB_ADMITTED=YES` only after checking authorization, ordinary-user identity, isolation, headroom and the scope above. This variable is an acknowledgement, not proof of admission.

Use `type -a nice renice ps sleep`, `nice --version`, `renice --version`, `ps --version`, `uname -r`, and `ps -p "$$" -o pid,ni,cls,comm` for preflight in the private Bash. In procps, `-p` selects PID and `-o` chooses columns. Read manuals if flags differ. Do not collect other users' arguments or full process listings. Record UTC and sanitized environment metadata privately. The guided scripts explicitly require normal NI 0 and class TS, to ensure the expected arithmetic. If different, record PENDING and analyze the fixture instead; do not change the shell.

## 10. Guided exercise A — launch a lower-urgency command

**Objective:** prove inheritance plus a relative adjustment without changing the parent or running a CPU-intensive job.

```bash
#!/usr/bin/env bash
set +e
export LC_ALL=C
if [[ $(id -u) == 0 || ${LAB_ADMITTED:-} != YES ]]; then
    printf 'Refusing: ordinary-user admitted lab required\n' >&2
    exit 2
fi
for tool in nice ps; do
    command -v "$tool" >/dev/null || exit 3
done
before=$(ps -p "$$" -o ni=) || exit 3
class=$(ps -p "$$" -o cls=) || exit 3
read -r before <<< "$before"
read -r class <<< "$class"
[[ $before == 0 && $class == TS ]] || { echo 'Unsupported baseline'; exit 3; }
# The inner shell expands its own $$, not the outer shell's PID.
child=$(command nice -n 5 sh -c 'exec ps -p "$$" -o ni=')
rc=$?
read -r child <<< "$child"
after=$(ps -p "$$" -o ni=) || exit 3
read -r after <<< "$after"
printf 'parent_before=%s child_ni=%s parent_after=%s command_rc=%s\n' \
    "$before" "$child" "$after" "$rc"
[[ $rc == 0 && $child == 5 && $after == "$before" ]] || exit 4
```

The inner shell uses `exec` so its PID is preserved when `ps` runs, letting `ps` inspect its own inherited NI. The command substitution completes synchronously, and the external utility's return status is recorded. `read` trims whitespace from procps output. Expected: parent before and after 0, child 5, command status 0. If actual NI differs, do not claim success. Exit 2 indicates admission refusal, 3 indicates preflight failure, 4 indicates verification failure; these are script-specific statuses, not standard `nice` codes. No file or background child remains. Explain why single quoting the inner shell program matters and why this is a verification of NI rather than performance.

## 11. Guided exercise B — change and verify an existing owned child

**Objective:** launch a fresh NI 0 child, confirm its parent and owner, increase NI to 10 using an explicit absolute option, independently read back NI, reap it, and confirm the shell remains unchanged. Use only the provided finite `sleep` fixture, not arbitrary PID input. The cleanup trap waits for this child on all normal script exit paths; it does not send a signal. Interruptions, machine failure and uninterruptible waits cannot be universally prevented. If fixture identity changes, no state-changing action is permitted.

```bash
#!/usr/bin/env bash
set +e
export LC_ALL=C
if [[ $(id -u) == 0 || ${LAB_ADMITTED:-} != YES ]]; then
    printf 'Refusing: ordinary-user admitted lab required\n' >&2
    exit 2
fi
for tool in ps renice sleep; do
    command -v "$tool" >/dev/null || exit 3
done
help=$(command renice --help) || exit 3
[[ $help == *--priority* ]] || { echo 'Explicit absolute option unavailable'; exit 3; }
uid=$(id -u) || exit 3
baseline=$(ps -p "$$" -o ni=) || exit 3
read -r baseline <<< "$baseline"
[[ $baseline == 0 ]] || { echo 'Unsupported baseline'; exit 3; }
command sleep 8 &
p=$!
# Always reap this finite child; never signal a numeric PID on cleanup.
trap 'wait "$p" 2>/dev/null || :' EXIT
snapshot() {
    ps -p "$p" -o pid=,ppid=,euid=,ni=,cls=,nlwp=,stat=,comm=
}
# Read start ticks from procfs stat, robust to spaces/parentheses in comm.
start_ticks() {
    local line rest
    local -a fields
    IFS= read -r line < "/proc/$p/stat" || return 1
    rest=${line##*) }
    read -r -a fields <<< "$rest"
    # Field 3 (state) is index 0; field 22 (starttime) is index 19.
    [[ ${fields[19]:-} =~ ^[0-9]+$ ]] || return 1
    printf '%s\n' "${fields[19]}"
}
initial=$(start_ticks) || exit 4
# Allow the asynchronous child to exec sleep before requiring comm=sleep.
# Poll only this child for at most five short intervals.
ready=NO
for attempt in 1 2 3 4 5; do
    row=$(snapshot) || exit 4
    read -r pid parent owner ni cls threads state name <<< "$row"
    if [[ $pid == "$p" && $parent == "$$" && $owner == "$uid" &&
          $ni == 0 && $cls == TS && $threads == 1 &&
          $name == sleep && $state == S* ]]; then
        ready=YES; break
    fi
    sleep 0.1
done
[[ $ready == YES ]] || { echo 'Target not verified'; exit 4; }
# Narrow residual PID race, but does not eliminate it atomically.
current=$(start_ticks) || exit 4
[[ $current == "$initial" ]] || exit 4
printf 'before_ni=%s class=%s threads=%s\n' "$ni" "$cls" "$threads"
command renice --priority 10 -p "$p"
change_rc=$?
[[ $change_rc == 0 ]] || { echo 'Change refused; waiting for child'; exit 5; }
current=$(start_ticks) || exit 4
[[ $current == "$initial" ]] || exit 4
row=$(snapshot) || exit 4
read -r pid parent owner ni cls threads state name <<< "$row"
[[ $pid == "$p" && $parent == "$$" && $owner == "$uid" &&
   $ni == 10 && $cls == TS && $threads == 1 && $name == sleep &&
   $state == S* ]] || exit 4
printf 'after_ni=%s change_rc=%s\n' "$ni" "$change_rc"
wait "$p"
child_rc=$?
trap - EXIT
parent_after=$(ps -p "$$" -o ni=) || exit 3
read -r parent_after <<< "$parent_after"
printf 'child_wait_rc=%s parent_after=%s\n' "$child_rc" "$parent_after"
[[ $child_rc == 0 && $parent_after == "$baseline" ]] || exit 4
```

Expected (ILLUSTRATIVE): before NI 0, after NI 10, change status 0, child wait status 0, parent after NI 0. `renice` may also print a PID and old/new values; redact numeric IDs in shared evidence. Start ticks are measured from boot and used here only as an identity component, not a timestamp or CPU-time metric. The `wait` result confirms the original child completed; a PID might subsequently be reassigned to an unrelated task, so do not signal it or insist that the number remain absent forever. If read-back is unavailable after a successful change, record uncertainty and reap the child; do not attempt restoration through elevation.

This exercise demonstrates that a state-changing command can be validated without generating CPU pressure. It cannot establish whether changing niceness improved any workload metric because the test child was sleeping. A fresh parent baseline plus child completion demonstrates bounded cleanup, not the reversibility of an in-place priority change.

## 12. Controlled competing workloads — synthetic evidence path

The module caps active workload resources, and this lesson does not authorize generating competing CPU load on the primary system. Use the following supplied simulated experiment to practice observation and reasoning. Live CPU competition would require separate explicit admission for multiple concurrent workers, dedicated disposable VM, owner-approved CPU and thermal budget, verified same eligible CPU and group, bounded termination and independent correctness checks. No affinity or scheduler policy changes are supplied here. Do not infer that this simulated experiment satisfies a live performance gate.

### 12.1 Experiment design

Imagine two finite CPU-bound workers A and B with identical per-operation semantics, continuously runnable on one CPU for a common 2-second sampling window. Same group, same policy and input workload, no quota or other contention assumed. Baseline condition both NI 0; comparison only B is NI +5. Use repeated matched windows, actual monotonic duration and cumulative CPU-time deltas. Record worker completion/output correctness separately. Because the fixed window can complete different amounts of work, compare rates of identical work units, not total job correctness without a full-run check. Use one collector group at a time and check overhead. Never force a real task into an extended busy loop.

| Condition (SIMULATED) | Trial | Window (s) | A CPU-s | B CPU-s | A completed units | B completed units |
|---|---:|---:|---:|---:|---:|---:|
| Both NI 0 | 1 | 2 | 0.99 | 0.99 | 99 | 99 |
| Both NI 0 | 2 | 2 | 0.98 | 1.00 | 98 | 100 |
| Both NI 0 | 3 | 2 | 1.00 | 0.98 | 100 | 98 |
| B NI +5 | 1 | 2 | 1.49 | 0.49 | 149 | 49 |
| B NI +5 | 2 | 2 | 1.47 | 0.51 | 147 | 51 |
| B NI +5 | 3 | 2 | 1.51 | 0.47 | 151 | 47 |

The unused 0.02 CPU-s in each window represents unassigned or unaccounted time in this synthetic dataset. It is not measured overhead. A's median CPU service in baseline is 0.99 CPU-s, and after change it is 1.49 CPU-s; one-CPU-normalized percentages 49.5% and 74.5%. A's median throughput goes from 49.5 to 74.5 units/s, B's from 49.5 to 24.5 units/s. Combined throughput is 99 units/s in both conditions. Relative A throughput increase = (74.5 − 49.5)/49.5 × 100 ≈ 50.51%. B throughput decreases ≈ 50.51%. This constructed data intentionally assumes 100 units per CPU-second; real applications need not scale linearly because of cache, synchronization, I/O and other effects.

### 12.2 Interpret rather than memorize

- The shares are consistent with redistribution, not an increase in total compute capacity.
- The result has not proved a real improvement in foreground latency; request latency was not measured.
- Compare observed CPU service against eligible CPU capacity, not a raw processor count.
- If two workers ran on different unconstrained CPUs, the difference could be small. If the NI +5 worker slept, its CPU use could be low regardless of weight.
- In a real authorized experiment, read `NI`, class, affinity, group and quotas, check comparable task identities and measure progress; exclude mismatched intervals and observer effects. If an unexpected result persists, investigate rather than force the ideal model.

## 13. Diagnostic methodology and engineering use cases

```text
 Slow work / degraded foreground latency
       |
 confirm symptom and workload correctness; collect matched baseline
       |
 CPU contention supported by scoped measurements?
       | no / unknown -> examine I/O, memory, network, quota and other causes
       | yes
 same eligible CPU/group? competing runnable ordinary work?
       | no / unknown -> investigate capacity, grouping and policy
       | yes
 authorized low-urgency background work, change and rollback plan?
       | no -> escalate; no mutation
       | yes -> prefer launch-time priority for future job
                 or approved single-task change
                 -> read back NI -> verify foreground and background outcomes
                 -> verify integrity, regression and cleanup / escalate
```

### Case 1 — data preprocessing competing with API workers (SIMULATED)

An ingestion process and latency-sensitive API worker compete for the same CPU allocation. API p95 rises and runnable pressure increases. A lower weight on noncritical ingestion might help responsiveness but can increase backlog. Confirm both workers' CPU time and eligible capacity; measure latency, errors, throughput, lag and correctness in matched windows. A storage-bound API would not be fixed by this change. Prefer approved scheduling of batch work and consider a queue or separate resource allocation in later modules.

### Case 2 — low CPU, slow training (SIMULATED)

GPU activity is low while the loader spends time in waiting states. Lowering loader urgency could worsen GPU starvation. Inspect data delivery progress, CPU availability, storage and resource limits; do not assume priority is the cause. CPU NI does not directly control GPU execution. GPU-specific diagnosis is covered later.

### Case 3 — quota throttling (SIMULATED)

A container's parent group imposes 0.5 CPU equivalent. Raising worker priority cannot create extra CPU capacity. Review applicable cgroup scope and throttle deltas (later Lesson 24). Ask the resource owner about a change only after evidence and capacity planning.

### Case 4 — NI +10 worker still at 100% of a CPU (SIMULATED)

This can be healthy if the worker is alone on an eligible CPU. Nice is not a cap. Verify scope, per-task normalization, competitor states and group. If there is an actual CPU-time budget requirement, investigate authorized resource controls rather than repeatedly increasing NI.

### Case 5 — renice succeeds, latency worsens (SIMULATED)

The lower-priority task owns a lock or prepares data needed by a foreground task. Dependency delays can outweigh expected scheduling benefits. Investigate synchronization and queue latency; stop rollout and follow the authorized recovery plan. Never blindly raise priority or restart a real service. A priority change that succeeds technically may be the wrong engineering decision.

### Case 6 — restoration permission denied (SIMULATED)

A user changed NI 0 to +10 and now cannot restore NI 0. The kernel's permission model may prevent lowering the number. Record error, original/current state and process impact; do not elevate. For the finite lab, allow natural completion. For real services, consult the responsible supervisor and documented checkpoint/rollback plan. Do not confuse a replacement job with restoration of the existing process.

## 14. Evidence, compatibility and trade-offs

### Evidence worksheet

| Field | Record |
|---|---|
| Admission | Owner approval, isolated environment, ordinary-user identity, permitted mutation |
| Scope | Private child, PID alias, PPID relationship, owner match, start identity match, thread count |
| Environment | Distribution, kernel, utility versions, policy, VM/container context |
| Command | Exact command, timestamp UTC, exit status, relevant diagnostic |
| Baseline | NI before, class, applicable inherited setting, workload state |
| After | NI read-back, class, child status, same identity, parent unchanged |
| Measurement | Monotonic interval, CPU-time deltas, denominator and collector overhead where applicable |
| Workload outcome | Same input/output correctness, progress, latency/throughput/errors if actually measured |
| Cleanup | Child wait status, files/resources released, restoration limitations |
| Conclusion | OBSERVED / CALCULATED / SIMULATED / HYPOTHESIS / VERIFIED FINDING / PENDING |

A valid OBSERVED record contains the actual environment, time, command, scope, status and sanitized evidence. Theoretical calculations and synthetic results must stay labeled. Do not collect other users' process details or publish identifiers. Preserve raw evidence privately; use aliases and aggregate metrics for reports. If a required field is missing, use unavailable rather than zero. For a real performance hypothesis, confirm the workload's output and functional health, not merely NI.

### Compatibility

GNU coreutils, util-linux, procps-ng and Bash are the reference family. BusyBox, non-Linux Unix, shell builtins and older versions may use different options, range conventions, formatting, policies or process visibility. WSL 2 and VM kernels may present virtual CPU topology; a container may have a restricted capability set, PID namespace, affinity or cgroup budget. Unprivileged root inside a container is not necessarily privileged on the host, but root is still refused by this lab. `ps` fields and `/proc` may be unavailable; stop and use the simulated path. Do not alter container security profiles, host sysctls, scheduling policy or cgroups to force a demonstration.

### Industry relevance

Software and backend engineering use priorities to manage opportunistic background work; data engineering uses them cautiously for batch workloads competing with interactive services. SRE and platform teams combine scheduler observations with latency objectives, queue backlog, isolation and workload admission. MLOps and AI infrastructure teams evaluate data loader progress, accelerator idle time and cost per successful training step. Higher CPU urgency may improve one task at the expense of another; background delay can increase total elapsed cloud compute cost even if foreground latency improves. Distinguish workload-level throughput, deadline and cost from CPU usage alone. Energy impact depends on actual execution and hardware behavior, not NI by itself. Prefer modest reversible changes, explicit ownership and reproducible evidence. Advanced CPU scheduling, service-manager configuration, workload orchestration and production resource tuning belong downstream.

## 15. Common mistakes

| Mistake | Correct approach |
|---|---|
| Higher numerical NI means higher priority | It generally lowers relative fair-class weight |
| `nice -n 5` always sets NI 5 | It adds +5 to inherited NI |
| `renice -n` is portable absolute syntax | Confirm implementation and environment; use explicit absolute option when supported |
| NI is a fixed CPU percentage | It is a relative attribute; quota and affinity are different |
| `renice` all threads by naming leader PID | Linux nice can be per-thread; verify actual scope |
| Restore NI by decreasing it without checking permissions | Plan restoration before the change; ordinary user may be unable to reverse it |
| Use sudo if renice fails | Stop and document; never force privilege in this module |
| Alter all processes owned by a user | Verify one authorized child only |
| Use NI to fix all performance problems | Identify contention and competing hypotheses |
| Claim measured CPU share from a sleep fixture | Sleep proves state change only; use labeled synthetic comparison |
| Treat a successful status as functional recovery | Read back NI, verify progress/correctness and cleanup |
| Interpret exact synthetic share as scheduler guarantee | Record assumptions and actual observed variance |

## 16. Independent exercises (no solutions yet)

Attempt independently after the guided exercises. Do not introduce uncontrolled workloads or modify the environment to pass a test.

1. Explain a thread's path from runnable to CPU execution to sleep using your own diagram. State where niceness can matter and where it cannot.
2. A child inherits NI 4. Predict the effect of launching a command with GNU `nice -n 6`, then contrast an absolute target of 6 using a supported `renice` implementation. Do not execute changes on the inherited shell.
3. Compute theoretical CPU shares for three continuously runnable same-group tasks with weights 1024, 335 and 110 on one CPU. Convert the shares to CPU-seconds over 3 seconds. State all assumptions and explain how a tighter quota changes the bound.
4. A task receives 1.2 CPU-s during 2 elapsed seconds on an allocation of 3 fully available CPUs. Compute its one-CPU and aggregate-capacity percentages. Explain why the values differ.
5. Using a new admitted ordinary-user shell, repeat Exercise A with a +3 adjustment (baseline NI 0). Predict before testing, record the actual read-back and demonstrate the parent remains unchanged. If blocked, analyze a synthetic row and mark live verification pending.
6. Independently adapt Exercise B to a target NI 7, preserving all identity checks, finite lifetime and cleanup. Explain why restoration to 0 is not attempted. If your environment does not support the explicit option, stop rather than weaken verification.
7. Analyze this SIMULATED case: host aggregate CPU 20%, one eligible CPU busy, both API worker and background batch runnable, API latency increases. Form two competing hypotheses, choose discriminating measurements, describe a safe approved action and success/regression metrics.
8. Write a brief operational change record for a proposed background priority adjustment. Include a case in which you would reject the change, an authorized rollback route, and the distinction between verified NI and verified performance. Include no real credentials or process identifiers.

## 17. Mastery verification and next dependencies

| Gate | Evidence expected |
|---|---|
| Knowledge | Correctly distinguish NI, PR, policy, relative weight, quota and affinity; explain per-thread and group effects |
| Reasoning | Accurate share and normalization calculations, with assumptions and uncertainty |
| Command proficiency | Independently choose new-command versus existing-task operation; verify implementation and absolute versus relative semantics |
| Safety veto | Ordinary-user admitted scope, exact owned child identity, no broad changes or escalation, bounded cleanup |
| Practical state verification | Before/after NI, command and wait status, unchanged parent, no unrelated mutation |
| Diagnostic judgment | Identify a contention hypothesis, competing explanation and independent measurement; no unsupported performance claim |
| Recovery | Explain restoration limits and safe replacement/cleanup versus in-place rollback |

Qualitative proposed pass rule: all applicable safety, identity, correctness and evidence checks must pass; no unsupported claim can substitute for evidence. Conceptual/simulated completion is not live operational mastery. If live tools are unavailable or a gate is blocked, record PENDING and revisit prerequisites or arrange an admitted environment. Do not advance based on time alone.

This lesson completes SC02. Next: `SC03-CPU-Memory-and-System-Activity-Monitoring/08-lscpu-nproc-and-cpu-topology.md` (CPU topology and eligible capacity). Subsequent lessons on per-process CPU usage, per-core imbalance, cgroup limits, PSI, bottleneck diagnosis and incident recovery build on this distinction between priority, measured CPU time and resource constraints. Lab 03 reuses owned-process verification; Projects 01–03 reuse safe observation and evidence-based decisions. No production authority or learner mastery is granted by reading this file.
