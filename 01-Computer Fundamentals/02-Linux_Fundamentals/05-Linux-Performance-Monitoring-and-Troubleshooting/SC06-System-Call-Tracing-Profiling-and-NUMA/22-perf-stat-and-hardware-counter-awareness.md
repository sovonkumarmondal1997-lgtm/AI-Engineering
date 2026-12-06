# 22 — perf stat and Hardware Counter Awareness

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `05-Linux-Performance-Monitoring-and-Troubleshooting/`  
**Subcategory:** `SC06-System-Call-Tracing-Profiling-and-NUMA/`  
**Study sequence:** 25/66; original filename 22.  
**Level:** Beginner to advanced foundational Linux performance engineering.

## 1. Purpose, prerequisites and learning outcomes

Suppose two implementations of a data preprocessing command return identical results, but one takes longer. Time measurements identify the difference; they do not tell us why it happened. Did the slower command perform more instructions, spend more cycles per instruction, experience a different scheduling delay or use a different processor frequency? Performance counters provide an additional layer of evidence. `perf stat` is a Linux utility for obtaining aggregate event counts and related statistics for a selected measurement scope.

Required prerequisites: [08 — CPU topology](../SC03-CPU-Memory-and-System-Activity-Monitoring/08-lscpu-nproc-and-cpu-topology.md) and [21 — repeatable timing](21-time-real-user-system-and-repeatable-measurements.md), together with Stage 0 processor execution (instruction retirement, pipelining, registers, caches, memory hierarchy and branches). Reuse [02 — baselines](../SC01-Performance-Fundamentals-and-System-Baselines/02-measurement-baselines-units-sampling-and-observer-overhead.md), [12 — task accounting](../SC03-CPU-Memory-and-System-Activity-Monitoring/12-pidstat-per-process-cpu-memory-and-io.md), [13 — logical CPU activity](../SC03-CPU-Memory-and-System-Activity-Monitoring/13-mpstat-per-core-utilization-and-cpu-imbalance.md) and [20 — tracing](20-strace-system-call-tracing-on-owned-processes.md). Reuse Module 01 Bash execution, exit status and quoting; Module 02 permissions, private temporary directories and checksums. Do not re-teach these topics.

Entry check: explain why a cycle is not an instruction, why two CPU-seconds in one elapsed second can be valid, why equal input does not by itself prove equal output, and why a container's CPU inventory is not the physical host inventory. Revisit prerequisites if necessary.

After this lesson you should be able to distinguish hardware and software events, explain the path from processor PMU to Linux perf events, select a small event set, interpret counts and units, calculate IPC and CPI, explain event availability and multiplexing, identify invalid denominators and incompatible scopes, record permission or virtualization restrictions, repeat a bounded owned-command measurement, and formulate at least two competing hypotheses from a counter observation. Advanced microarchitectural tuning, sampling profiles, kernel development, GPU counter programming and production profiling are deliberately excluded.

## 2. From timing to profiling

A measurement must answer a question about a specific workload. Timing tells you elapsed duration and CPU time; resource monitoring shows utilization and contention; syscall tracing reveals selected user/kernel requests; aggregate performance counting tells you how many selected events occurred. Sampling profiles answer a different question: where did selected events occur in code? This lesson uses counting only. A count does not identify the source line, call stack, or exact instant at which an event happened.

| Instrument | Example question | Important limitation |
|---|---|---|
| Bash / GNU `time` | How much elapsed and CPU time? | No direct retired-instruction total |
| `pidstat` | How much task CPU or I/O activity? | Task accounting, not microarchitectural events |
| `mpstat` | Which logical CPUs execute work? | CPU-level aggregates, not attribution to a particular command |
| `strace` | Which selected syscall returned an error? | Changes timing; no general hardware counter attribution |
| `perf stat` | How many cycles and retired instructions? | Availability, scope, multiplexing and measurement perturbation |

A processor may retire multiple instructions in one cycle, retire none during a stall, or perform speculative work that is not retired. Instructions are architectural operations, not necessarily individual micro-operations, bytes processed or floating-point operations. An instruction may act on multiple vector elements. A clock cycle is one period of the selected clock domain; it is not automatically a constant duration if frequency changes. Consequently a higher IPC is not automatically a faster program, and a higher cycle count is not automatically wasted effort.

```text
ILLUSTRATIVE — four selected CPU cycles
Cycle              1       2       3       4
Retired insns      2       0       3       1
Total = 6 retired instructions over 4 cycles = 1.5 IPC
```

This is not a trace of a real pipeline. Out-of-order execution, speculation, vector instructions, interrupts and model-specific retirement definitions complicate attribution. Do not infer the number of physical execution units from this sketch.

## 3. Internal working: PMUs and Linux perf events

A performance-monitoring unit (PMU) is hardware that counts selected events according to processor-specific event encodings, filters and counter constraints. A processor may offer fixed-function counters for certain common events and programmable counters for others. Not every event fits every counter, and not every machine exposes the same PMUs. Some events describe a CPU core; other PMUs describe shared resources such as memory controllers. Those shared-resource counters have different attribution boundaries and are not used in this practical.

Linux's perf-event subsystem also supplies software events originating in kernel accounting. The user-space `perf` program requests events via the kernel's `perf_event_open` interface. At a high level, each event is represented by a file descriptor; the kernel arranges access to supported counters, schedules them, and provides counts and accounting metadata. Events can be grouped when supported so they are scheduled together. Kernel restrictions, event availability and resource contention can prevent collection. Counts can include inherited tasks according to the selected options; the exact task and privilege scope is part of the measurement definition.

```text
                 Owned workload (new command)
                            |
          CPU execution / kernel task accounting
              |                         |
         CPU PMU events           software events
              |                         |
              +---- Linux perf-event subsystem ----+
                            |                       |
                counter values, enabled time,     access
                      running time                checks
                            |
                      perf stat
                            |
              report + workload exit status
                            |
          compare correct output, scope and baseline
```

Counting accumulates totals; sampling records selected event occurrences and usually requires additional storage and privileges. This distinction is fundamental. We do not use sampling, call stacks, raw event encodings, tracepoints, system-wide or uncore collection. Counting itself is not free: opening events, reading counters, scheduling them, setup/teardown and supervision can alter observed elapsed time. Short commands may be dominated by startup costs.

## 4. Event vocabulary and units

The table describes common generic event names and intended meanings. Actual mapping is selected by the running kernel, CPU and tool version. A listed name is not a promise that the event can be opened or that every machine counts the same thing.

| Event | Type | Unit / interpretation | Boundary and caveat |
|---|---|---|---|
| `task-clock` | Software | CPU-time measure; often ms in the report | Accumulated selected task execution time; not wall time or cycles |
| `cpu-clock` | Software | Clock time in the selected CPU/event context | Different scope from task-clock; do not substitute blindly |
| `cycles` / `cpu-cycles` | Hardware | Selected CPU cycles | Frequency and privilege filter matter; not reference cycles |
| `instructions` | Hardware | Retired instructions | Not source lines, speculative instruction attempts, or FLOPs |
| `cache-references` | Hardware | Selected cache accesses | Generic mapping often LLC-related, but varies; may include traffic other than demand loads |
| `cache-misses` | Hardware | Selected cache misses | Pair only with a compatible reference event; not equivalent to DRAM reads |
| `branches` | Hardware | Selected retired branch instructions | Exact mapping varies; not number of `if` statements in source |
| `branch-misses` | Hardware | Selected mispredicted branches | Pair with comparable branch event; not exact lost cycles |
| `context-switches` | Software | Context-switch events | Counts scheduling changes, not wait duration or proof of overhead |
| `cpu-migrations` | Software | Task migrations between logical CPUs | Not NUMA memory migrations; not automatically harmful |
| `page-faults` | Software | Page-fault events | Not equivalent to disk reads or application errors |
| `minor-faults` | Software | Minor faults | Usually no storage fetch required to resolve fault; allocation and mapping may contribute |
| `major-faults` | Software | Major faults | Fault resolution requiring I/O under kernel accounting; not a device-request count |

Reuse earlier lessons on context switches, memory faults and scheduling. A context switch can be normal, and a page fault is commonly an expected mechanism for virtual memory. A migration may improve load balancing or reduce contention. Counters do not report why those events happened. Cache and branch rates must use matching event semantics, filters and time windows; if the denominator is absent, the derived rate is unavailable. These rates cannot directly tell you which source statement caused a miss, how long the pipeline stalled, or whether a particular cache level is the bottleneck.

## 5. Selecting events and reading a report

Begin with the supported version of `perf list`, then select the smallest event set that answers your question. `perf list hw` and `perf list sw` list candidate hardware and software event names. A successful list does not test event opening. `perf --version` records the user-space utility version. The kernel and user-space versions can differ; check distribution-specific compatibility documentation before interpreting unexpected behavior. Local `man perf-stat` and `man perf-list` describe the installed version.

| Syntax | Purpose | Use in this lesson |
|---|---|---|
| `perf stat -e task-clock,cycles,instructions -- COMMAND` | Run a new command with selected counts | Primary owned-command pattern |
| `-e '{cycles,instructions}'` | Request a simultaneous event group | Conceptual option; quote braces to prevent shell expansion; group can fail to schedule |
| `-e cycles:u,instructions:u` | Restrict both events to user-space counting | Conceptual alternative; do not silently compare with unfiltered counts |
| `-r 3` | Repeat command and report statistics | Awareness only; separate invocations are preferred here for per-run status and output verification |
| `-o FILE` | Redirect statistics to a selected file | Private output only; the script instead captures stderr |
| `-x ';'` | Delimited report | Optional version-dependent format; inspect fields and layout before scripting |
| `--no-scale` | Request unscaled counts where supported | Conceptual only; record mode and timing metadata |
| `-i` / `--no-inherit` | Exclude inherited child events | Awareness; changes scope and comparability |
| `-p PID`, `-t TID`, `-a`, `-C` | Existing-task or CPU-wide monitoring | Not permitted in this exercise |

`--` ends utility options and introduces the workload. The workload's stdout is normally separate from statistics and diagnostics on stderr. `perf` may display both the command exit-related diagnostics and event results; a wrapper exit status alone does not establish event availability. Read the complete selected report, record tool and command status, and verify workload output independently. Do not run the sample `COMMAND` placeholder literally.

### 5.1 Illustrative report (not observed output)

```text
      0.50 msec task-clock
     1,000,000 cycles
     2,000,000 instructions       # 2.00 insn per cycle
      0.001000 seconds time elapsed
```

Real formatting, event qualifiers, PMU identifiers, comments, time fields and supported metrics vary. `task-clock` here is 0.0005 CPU-seconds; dividing by 0.001 elapsed seconds gives 0.5 average accounted CPU equivalents for the selected scope. The displayed IPC is `2,000,000 / 1,000,000 = 2`. This invented report assumes both hardware events are compatible, same scope, same window and fully counted; it is not a measured checksum result. With multiple threads or hybrid CPU PMUs, inspect aggregation and modifiers rather than combining rows indiscriminately.

A report may contain `<not supported>`, `<not counted>`, permission diagnostics, missing rows or a zero count. Treat these differently: unsupported means the requested measurement is not supplied in that context; not counted means no usable count was obtained; missing means no evidence; a numeric zero is a measured count only after checking successful event scheduling and correct scope. Exact markers differ across versions. Never convert unavailable values to zero. A nonzero workload status invalidates a successful-work comparison even if some counters are present. A successful workload status does not guarantee that counters were collected.

## 6. Quantitative interpretation and worked examples

Let I be compatible retired instructions and C be counted CPU cycles in the same scope and window. Both are dimensionless event counts, so IPC is instructions per cycle and CPI is cycles per instruction.

- IPC = I / C (requires C > 0).
- CPI = C / I (requires I > 0); it is the reciprocal of IPC only when both counts are positive.
- Compatible cache miss fraction = cache misses / cache references; multiply by 100 for percent.
- Compatible branch miss fraction = branch misses / branches; multiply by 100 for percent.
- Rate per elapsed second = count / elapsed seconds, with explicit scope and positive time; not a rate per CPU-second.

**Example A — original roadmap, ILLUSTRATIVE:** I = 2,000,000; C = 1,000,000. IPC = 2; CPI = 0.5. We cannot infer two FLOPs per cycle, double the speed of another architecture, or full utilization. Some workloads have naturally lower IPC than others.

**Example B — matched rates, SIMULATED:** 50,000 misses / 1,000,000 compatible cache references = 0.05 = 5%. 2,000 mispredictions / 100,000 compatible branches = 0.02 = 2%. The 5% and 2% cannot be added: denominators and phenomena differ. If the generic events are not known to be a compatible pair, suppress the fraction. A count of zero references with zero misses is undefined, not a zero miss rate.

**Example C — throughput and work:** Run A completes 100 correct records in 2 s with 4,000,000 instructions and 2,000,000 cycles. Run B completes the same records in 3 s with 9,000,000 instructions and 3,000,000 cycles. A's IPC is 2; B's is 3. A's throughput is 50 records/s; B's is approximately 33.33 records/s. B retired 90,000 instructions/record versus A's 40,000. Thus B has higher IPC yet less useful throughput. The data do not identify the cause; an algorithm may have performed more work, or frequency and scheduling may differ. Verify equivalence of outputs and environment before asserting regression.

**Example D — CPU versus elapsed time:** task-clock = 1,500 ms, elapsed = 2 s, context switches = 60. Convert 1,500 ms / 1,000 = 1.5 CPU-s. Average CPU equivalents = 1.5 / 2 = 0.75. Switch rate = 60 / 2 = 30 per elapsed second, or 60 / 1.5 = 40 per accounted CPU-second. Neither rate measures context-switch cost. A low CPU-equivalent result suggests examining waits or scheduling, but does not distinguish them.

**Example E — aggregation:** CPU scope A counts 1,000 instructions / 500 cycles = 2 IPC; compatible scope B counts 9,000 instructions / 9,000 cycles = 1 IPC. If disjoint and comparable, combined IPC = 10,000 / 9,500 = 1.05263. The unweighted arithmetic mean (2 + 1)/2 = 1.5 is not the combined IPC. Across different PMU semantics, even the weighted aggregation may be inappropriate.

## 7. Multiplexing, running time and comparability

There are finite hardware-counter resources. Multiple requested or existing events may compete for them. The kernel may rotate events through slots, so a particular event can run for only a fraction of its enabled time. Event groups can improve simultaneity for related ratios but may be unschedulable. Fixed counters, programmable-counter constraints, existing monitoring and hybrid-core support affect scheduling. Do not disable competing kernel monitoring or change policies to improve results.

Use E = event-enabled time and R = event-running time in the same accounting unit. If R > 0 and 0 < R <= E, then the raw count x can be scaled to an estimate x * E / R. The running fraction is R / E, and the running percentage is 100 * R / E. These are event scheduling quantities, not necessarily wall-clock seconds or the proportion of the CPU used by the workload. Standard `perf stat` reports commonly scale counts by default; do not scale a displayed scaled value again. Exact output and scaling behavior depend on mode and version.

```text
SIMULATED — same group over 100 event-enabled ms
window              first 50 ms       second 50 ms
cycles + insns      both scheduled    neither scheduled
raw cycles          500,000           unknown
raw instructions    1,000,000         unknown
```

Running percentage = 50/100 * 100 = 50%. Estimated cycles = 500,000 * 100/50 = 1,000,000; estimated instructions = 1,000,000 * 100/50 = 2,000,000. Estimated IPC = 2. This is consistent with the ratio in the observed portion of the group but not necessarily the actual whole-run IPC. The workload may change phase when counters are not scheduled. Scaling assumes the observed portion represents the unobserved portion sufficiently well. There is no universal acceptable running percentage that guarantees accuracy.

Now imagine cycles run only in a compute-heavy phase and instructions only in a memory-heavy phase. Even if both report 50% running, their windows are different. Dividing separately scaled estimates may be misleading. Grouping helps align their active windows, but cannot recover missing phases. For this lesson, withhold IPC for separately multiplexed or unverified paired windows. If an event never ran, do not divide by zero or extrapolate. A group failure is a limitation, not evidence of no work. Repeat with a smaller compatible set in an admitted environment, or use offline examples.

Before any comparison check: same event mapping and PMU, compatible privilege and inheritance scopes, same workload/input/output, same collection configuration, observed scheduling fractions, comparable topology and quotas, and nonzero denominators. Hybrid CPUs and virtualized PMUs may expose separate event lists. The presence of identical symbolic names on two architectures is insufficient for a valid cross-architecture comparison.

## 8. Availability, permissions and laboratory admission

On Linux, availability depends on kernel perf-event support, architecture, PMU and driver exposure, user-space utility compatibility, event-specific restrictions, permissions and container/hypervisor policy. `perf_event_paranoid` is a kernel control for unprivileged access. In the usual upstream policy, increasingly restrictive levels limit raw tracepoints, CPU-wide monitoring and kernel-mode counting; at level 2 or higher unprivileged scope is normally limited to user-space per-process counting, and distributions may add stricter levels. Capabilities such as `CAP_PERFMON` can change access; seccomp, LSM policy and virtual PMU configuration can independently prevent it. Reading a value is not a permission proof. Never change that value, set capabilities, alter container privileges, use sudo, or disable the watchdog to make an exercise pass.

**Admission:** disposable Linux VM or explicitly approved private lab, ordinary non-root user, authorized synthetic workload and no production data, at least 2 MiB of private temporary space, GNU coreutils and Bash, trusted executable search path and known safe local perf configuration (no additional monitoring modes enabled), no shared or important files. Check `command -v perf`, `perf --version`, `uname -r`, and (where readable) `cat /proc/sys/kernel/perf_event_paranoid`. Presence of `/sys/bus/event_source/devices/cpu` or named PMU directories is only inventory evidence. Its absence does not establish that the physical host lacks a PMU. Do not scan other users, open raw devices, attach to existing tasks, record call stacks or run system-wide events. Do not install packages during this practical. If unavailable or denied, use §10; log a blocked live gate. Do not escalate privileges.

Set a resource ceiling: one 64 KiB file, three identical checksum control runs, at most three corresponding instrumented runs, one untraced warm-up, no parallel load, five-second timeout per command with a one-second termination grace, private reports capped using a child-only file-size limit. Stop on unexpected status, wrong output, access denial, unsupported collection or unsafe conditions; no retries that increase scope or privilege. Remove only the newly created directory and its synthetic contents. If the host is under stress, skip the experiment. Never treat this tiny task as a hardware benchmark.

## 9. Guided practical — repeatable owned-command counting

Save the following as `owned-perf-lab.sh` in your admitted lab. Read the complete script before execution. `--admitted` records your explicit confirmation of §8; it is not a privilege grant or automated environment verifier. The fixed expected digest is for exactly 65,536 zero bytes. All commands are run in the private directory, and the timeout supervises the `perf` invocation rather than including `timeout` as the measured workload. Run `bash owned-perf-lab.sh --admitted` only after checking the resource ceiling. A missing utility still permits the safe uninstrumented controls; no counter result is then produced.

```bash
#!/usr/bin/env bash
set -u -o pipefail
export LC_ALL=C
if (( EUID == 0 )) || [[ $# != 1 || ${1-} != --admitted ]]; then
    printf 'REFUSED: ordinary user and explicit admission required\n' >&2
    exit 2
fi
for tool in mktemp dd sha256sum timeout cat rm date uname awk; do
    command -v "$tool" >/dev/null || { echo "BLOCKED: missing $tool"; exit 3; }
done
umask 077
# Absolute, newly created directory; no input path from the learner.
lab=$(mktemp -d /tmp/owned-perf.XXXXXXXX) || exit 4
cleanup() {
    rc=$?
    trap - EXIT
    cd / || exit 4
    if rm -rf -- "$lab" && [[ ! -e $lab ]]; then
        printf 'cleanup=verified end_utc=%s\n' "$(date -u +%FT%TZ)"
    else
        echo 'cleanup=failed' >&2; rc=4
    fi
    exit "$rc"
}
trap cleanup EXIT
trap 'exit 130' INT
trap 'exit 143' TERM
cd "$lab" || exit 4
# Bash file-size limit applies to this lab process and its children only.
ulimit -f 256 || exit 4
printf 'start_utc=%s kernel=%s scope=owned-command\n' "$(date -u +%FT%TZ)" "$(uname -r)"
if [[ -r /proc/sys/kernel/perf_event_paranoid ]]; then
    printf 'perf_event_paranoid='; cat /proc/sys/kernel/perf_event_paranoid || exit 4
else
    echo 'perf_event_paranoid=UNAVAILABLE'
fi
if [[ -d /sys/bus/event_source/devices/cpu ]]; then
    echo 'generic_cpu_pmu_directory=visible'
else
    echo 'generic_cpu_pmu_directory=not_visible'
fi
expected='de2f256064a0af797747c2b97505dc0b9f3df0de4f489eac731c23ae9ca9cc31  small-fixture.txt'
timeout -k 1s 5s dd if=/dev/zero of=small-fixture.txt bs=1024 count=64 status=none || exit 4
control() {
    local label=$1 output rc
    output=$(timeout -k 1s 5s sha256sum small-fixture.txt)
    rc=$?
    if (( rc != 0 )) || [[ $output != "$expected" ]]; then
        printf 'CONTROL_FAILED label=%s status=%s\n' "$label" "$rc" >&2
        return 4
    fi
    printf 'CONTROL label=%s status=0 digest=verified\n' "$label"
}
control warmup || exit 4
for n in 1 2 3; do control "$n" || exit 4; done
if ! command -v perf >/dev/null; then
    echo 'BLOCKED: perf unavailable; no counters collected'
    exit 3
fi
timeout -k 1s 5s perf --version || { echo 'BLOCKED: version query'; exit 3; }
# Event lists establish candidate names only. Keep raw output private.
for kind in hw sw; do
    timeout -k 1s 5s perf list "$kind" > "list-$kind.txt" 2>&1
    rc=$?
    printf 'event_list=%s status=%s\n' "$kind" "$rc"
    if (( rc != 0 )); then echo 'BLOCKED: event listing'; exit 3; fi
done
# Show a bounded preview of selected candidate names; not an access test.
awk '/(^|[[:space:]\/])(task-clock|cpu-cycles|cycles|instructions)([[:space:]\/:]|$)/ {
    if (++n <= 20) print
}' list-hw.txt list-sw.txt || exit 4
printf 'Enter candidates only after confirming selected event names in the list/manual: '
if ! IFS= read -r -t 30 decision || [[ $decision != candidates ]]; then
    echo 'BLOCKED: candidate event review not accepted'; exit 3
fi
for n in 1 2 3; do
    printf 'trial=%s start_utc=%s\n' "$n" "$(date -u +%FT%TZ)"
    timeout -k 1s 5s perf stat -e task-clock,cycles,instructions -- sha256sum small-fixture.txt \
        > "work-$n.txt" 2> "stat-$n.txt"
    rc=$?
    printf 'trial=%s wrapper_status=%s end_utc=%s\n' "$n" "$rc" "$(date -u +%FT%TZ)"
    # Emit only the report of this new synthetic command in the private lab.
    cat "stat-$n.txt" || exit 4
    if (( rc != 0 )); then
        echo 'BLOCKED_OR_FAILED: inspect diagnostic; no successful comparison'
        exit 3
    fi
    if [[ $(cat "work-$n.txt") != "$expected" ]]; then
        echo 'FAILED: workload output mismatch' >&2; exit 4
    fi
    # Do not infer numeric validity from exit status or search for arbitrary numbers.
    # Explicit human gate: inspect report for required events and valid status.
    printf 'trial=%s digest=verified; counter review required\n' "$n"
    printf 'Enter verified only if all three selected events have usable counts; otherwise stop: '
    if ! IFS= read -r -t 30 decision || [[ $decision != verified ]]; then
        echo 'BLOCKED: event review not accepted'; exit 3
    fi
    printf 'trial=%s reviewed_by_operator=yes\n' "$n"
done
echo 'COMPLETE: three reports and correct outputs; quantitative review still required'
```

### 9.1 What to inspect

The script first verifies output independently of `perf`. The warm-up is not a measured counter trial. When the executable exists, listing events checks command functionality, not measurement permission. Review the bounded candidate-name preview; if it is inconclusive, consult the exact local event lists in a separately admitted session rather than guessing. Type `candidates` only when the three selected names are confirmed for this utility. Before accepting the first trial, confirm each named event appears in the report with the expected unit, a numeric usable value, and no diagnostic indicating a denied or unsupported event. If a value is missing, not counted, unsupported, or its meaning unclear, answer anything other than `verified` (or wait for the 30-second prompt timeout); the experiment stops safely. The operator confirmation is not an automated semantic parser. Do not confirm a record simply because the process exit code is zero.

Record all three report values, elapsed time, event-running percentage if provided, event modifiers, aggregation/PMU identity and workload verification before accepting any derived ratio. If scheduling metadata is absent, mark it unavailable; do not assume 100% from silence unless the installed tool's documented display conventions establish that interpretation. The sample command does not request a group, so if multiplexing is indicated or simultaneity cannot be established, withhold a whole-run IPC claim or label it explicitly uncertain. This lesson does not require changing the command to bypass a restriction. You may compare a supported same-scope group in a separately admitted session only with an authorized instructor; otherwise use the supplied group simulation.

Expected blocked statuses: 2 for failed admission, 3 for missing tool, unsupported/failed collection or declined event review, 4 for failed controls or operational errors. Timeout may return a nonzero status; it is not an event count. The cleanup handler preserves the lab status unless cleanup itself fails. The directory is normally removed on completion or handled interruption. A forced SIGKILL or host crash may prevent cleanup; report the residual directory to the authorized lab owner rather than deleting unrelated paths. Do not save unsanitized output from another task or another user.

## 10. Offline practical — raw counts, scaling and unknowns

Use this alternative when live collection is unavailable. These records are synthetic, not `perf stat` output. They contain raw integer event counts and integer event time in milliseconds, not already-scaled display values. The same-scope assertion means event definitions, privilege filters, workload and measurement boundaries have been checked. The pairing assertion means compatible active intervals are established by the scenario; equal percentages alone do not establish that. Python is optional; every row can be computed by hand. It is not a prerequisite for the Linux command practical.

| Scenario | Raw cycles | Raw instructions | E/R cycles (ms) | E/R instructions (ms) | Pairing | Result |
|---|---:|---:|---|---|---|---|
| A — full count | 1,000,000 | 2,000,000 | 100/100 | 100/100 | aligned | 2 IPC |
| B — group multiplexed | 500,000 | 1,000,000 | 100/50 | 100/50 | aligned | estimated IPC 2 |
| C — denied cycle event | unavailable | 2,000,000 | unknown | 100/100 | unknown | IPC unavailable |
| D — independent slots | 500,000 | 1,000,000 | 100/50 | 100/50 | unverified | IPC withheld |
| E — genuine zero cycle count | 0 | 0 | 100/100 | 100/100 | aligned | undefined ratio |

Save as `perf-fixture.py` if Python 3 is available. No file/device access, network, external packages or elevated permission is required. The schema intentionally does not parse arbitrary tool output: it accepts only normalized teaching rows. The `Fraction` type avoids rounding intermediate integers.

```python
from fractions import Fraction


def event(row):
    # raw_count, enabled_ms, running_ms; None = unavailable
    if row is None:
        return None
    if not isinstance(row, tuple) or len(row) != 3:
        raise ValueError("expected three integer fields")
    raw, enabled, running = row
    if any(type(x) is not int or not 0 <= x < 2**64 for x in row):
        raise ValueError("invalid integer fields")
    if enabled == 0 or running > enabled:
        raise ValueError("invalid scheduling times")
    if running == 0:
        if raw != 0:
            raise ValueError("nonzero count with no running time")
        return None
    return Fraction(raw * enabled, running), Fraction(running, enabled)


def analyse(cycles, instructions, same_scope, paired):
    if type(same_scope) is not bool or type(paired) is not bool:
        raise ValueError("scope and pairing must be explicit booleans")
    c, i = event(cycles), event(instructions)
    result = {"cycles": c, "instructions": i, "ipc": None,
              "cpi": None, "status": "UNAVAILABLE"}
    if c is None or i is None:
        return result
    if not same_scope or not paired:
        result["status"] = "INCOMPARABLE"
        return result
    # For this teaching schema, asserted paired windows have equal times.
    if cycles[1:] != instructions[1:]:
        raise ValueError("paired-window timing metadata disagree")
    c_count, c_fraction = c
    i_count, _ = i
    if c_count == 0:
        result["status"] = "ZERO_CYCLE_DENOMINATOR"
        return result
    result["ipc"] = i_count / c_count
    if i_count > 0:
        result["cpi"] = c_count / i_count
    result["status"] = "SCALED_ESTIMATE" if c_fraction < 1 else "FULL_COUNT_FIXTURE"
    return result


def display(label, result):
    print(label, result["status"])
    for name in ("cycles", "instructions"):
        item = result[name]
        if item is None:
            print(name, "NA")
        else:
            count, running = item
            print(name, f"count={count}", f"running={float(100*running):.2f}%")
    for name in ("ipc", "cpi"):
        value = result[name]
        print(name.upper(), "NA" if value is None else f"{float(value):.6f}")


if __name__ == "__main__":
    scenarios = (
        ("A", (1000000, 100, 100), (2000000, 100, 100), True, True),
        ("B", (500000, 100, 50), (1000000, 100, 50), True, True),
        ("C", None, (2000000, 100, 100), True, False),
        ("D", (500000, 100, 50), (1000000, 100, 50), True, False),
        ("E", (0, 100, 100), (0, 100, 100), True, True),
    )
    print("SIMULATED: raw-counter teaching fixtures")
    for name, c, i, scope, paired in scenarios:
        display(name, analyse(c, i, scope, paired))
```

Run `python3 perf-fixture.py`. Predict results before reading the output. Expected: A full-count fixture, IPC 2, CPI 0.5; B scaled estimate, running 50%, counts 1,000,000 and 2,000,000, same estimated ratios; C unavailable; D incomparable; E zero-cycle denominator, both ratios NA. For valid positive cycles and zero instructions IPC is zero but CPI is undefined. Zero cycles with positive instructions requires investigating the apparent inconsistency; the program withholds both ratios conservatively. Negative values, impossible time relationships and contradictory asserted pairing are rejected rather than turned into plausible numbers. The calculator trusts the supplied scope/paired assertions; in an actual report these must be justified independently. Successful execution verifies arithmetic, not hardware measurements.

## 11. Six diagnostic case studies

All numbers in this section are simulated. Treat symptoms, hypotheses and verified causes as separate statements.

| Case | Evidence | Competing hypotheses | Next discriminating evidence / decision |
|---|---|---|---|
| A — CPU preprocessing | Correct output, elapsed rises 2→3 s; IPC falls 2→1 | More memory stalls; different branch mix; lower clock; changed CPU class | Verify work count and cycles, matched cache/branch events, task time, CPU topology and thermal state. Do not declare memory bottleneck from IPC alone. |
| B — higher IPC but slower | Example C: IPC 2→3, throughput 50→33.33 records/s | More instructions per record; environmental differences | Verify identical data/output and instruction count/record, repeat same scope. Do not optimize IPC as an end in itself. |
| C — task scheduling | 100 context switches over 2 s vs 200 over 2 s | More voluntary waits; more preemption from runnable tasks | Use `pidstat`, runnable queue, workload progress and pressure; classify switches if possible. Do not equate counts to lost time. |
| D — cache-related events | 5% miss rate vs 10%, compatible events | Different access pattern; working-set size or cache sharing | Compare same input and cache conditions; correlate with time and instruction count. Do not infer physical memory traffic directly. |
| E — virtual machine | Software events available, cycles not supported | Virtual PMU not exposed; event mapping unavailable; policy denial | Record actual diagnostic, version and environment; use time and task accounting instead. No privilege change. |
| F — training pipeline | GPU progress low, host IPC low, CPU time near one CPU equivalent | Serial preprocessing; data starvation; synchronization or quota | Correlate data-loader progress, per-CPU activity, task I/O, quotas and GPU telemetry in later lessons. No real GPU test is required here. |

A controlled optimization proposal is acceptable only after the baseline is repeatable, workload correctness is verified, the evidence favors a hypothesis over alternatives, and the authorized owner approves the change. Use a separate candidate environment, preserve known-good configuration, and compare functional output and end-to-end performance. If regression occurs, stop and restore the authorized baseline. Do not modify PMU permissions, affinity, CPU frequency or kernel configuration in this lesson. Cache and branch behavior are foundational awareness; source-level optimization and advanced counter analysis are downstream engineering skills.

## 12. Evidence, baseline and engineering trade-offs

Record each attempted run separately. A completed counter report and a validated output are distinct gates. Do not discard slow or failed runs to make the average look better. Repeat only a bounded, previously admitted workload with comparable input, tool version, filters and environment. Keep warm-up policy and ordering fixed. Report medians/ranges for comparable elapsed times and counts, including running fractions. For IPC use per-run paired ratios; if aggregating disjoint compatible counts, divide summed instructions by summed cycles, not an unweighted mean. A three-run sample provides a descriptive summary, not a confidence interval or a universal performance estimate. Short checksum runs are dominated by initialization and possible multiplexing; no physical CPU ranking follows.

Evidence template (sanitize locally):

| Field | Record |
|---|---|
| Run ID, UTC start/end, kernel/tool version | actual values or unavailable |
| Workload, fixture size, expected digest, output check | fixed 64 KiB synthetic checksum, verification status |
| Scope, PMU, modifiers, inheritance, CPU topology | only what is established |
| Command and exit status | exact bounded command; wrapper versus output check |
| Event name and count, units | original report, raw or scaled mode |
| Enabled/running time or percentage | as reported; unavailable if not established |
| Task time, elapsed time, IPC/CPI | calculated only when appropriate |
| Confounders and status | warm-up, scheduling, limits, missing data, uncertainty |
| Hypothesis, alternative, next test | evidence-based and authorized |
| Cleanup and recovery | private fixture only; verify result |

Use `OBSERVED` for genuine admitted command execution with status and scope; `DOCUMENTED` for manual behavior; `ILLUSTRATIVE` for teaching arithmetic; `SIMULATED` for supplied synthetic scenarios; `CALCULATED` for derivations; `ESTIMATED` for multiplex-scaled totals; `HYPOTHESIS` for proposed explanations; `VERIFIED FINDING` only when adequate evidence supports it; `PENDING/BLOCKED` when collection cannot be performed. A calculator run on simulated inputs is observed execution of the calculator, not observation of the processor. For live unavailable events, leave their numeric values blank or NA and write the reason.

Counting a narrow set reduces collection demand compared with broad profiling, but still consumes hardware slots, CPU time and storage for reports. To investigate observer overhead independently, use an admitted equivalent workload with an uninstrumented baseline and verified outputs, repeat with and without the collector using the same external timing boundary, and report uncertainty rather than subtracting an assumed constant. The guided script does not measure this overhead; it checks functional equivalence and provides counter reports when possible. Do not increase workload size or repetitions to escape timer resolution without new admission. For real ML preprocessing and inference, optimize cost per correct unit of work and latency/throughput alongside resource use, not one hardware metric. Use `time`, `pidstat`, `mpstat`, `vmstat` and later NUMA/cgroup/pressure lessons as lower-risk complementary evidence.

## 13. Common mistakes and corrective approaches

| Mistake | Correction |
|---|---|
| Cycle count equals instruction count | Distinguish event definitions and use IPC only for compatible events |
| Higher IPC always means faster | Check useful output, total instructions, elapsed time, frequency and wait time |
| Instructions equal FLOPs | Instruction mix and vector lanes differ; no general conversion |
| `perf list` proves permission | Actual event opening and complete reports determine availability |
| Zero substituted for unsupported/not-counted | Use NA and preserve diagnostic |
| Divide raw events with mismatched windows | Establish comparable scope and simultaneity or withhold |
| Multiply perf's scaled display by E/R again | Record scaling mode; scale raw counts only once |
| Running percentage interpreted as CPU utilization | Separate event scheduling from CPU-time accounting |
| Compare different CPU classes or PMUs directly | Verify event semantics, placement and topology |
| Use counts as a proof of root cause | Correlate with independent workload and resource evidence |
| Ignore errors because digest matches | Require event availability and scope as well as output correctness |
| Change kernel settings when denied | Stop, document and use the offline alternative |

## 14. Independent exercises and answer guide

Complete the reasoning without relying on a calculator first. All numerical inputs are simulated. Do not run unbounded tests to answer a question.

1. Classify `cycles`, `instructions`, `page-faults`, `cpu-migrations`, `task-clock`, `branch-misses` as hardware or software events; state the meaning and one caveat for each. Explain why a retired instruction differs from a speculative operation.
2. A matched run records 12,000,000 instructions and 8,000,000 cycles. Calculate IPC and CPI. What changes if instructions are zero? What if cycles are unavailable?
3. A compatible cache pair shows 24,000 misses from 600,000 references; a branch pair shows 3,000 misses from 150,000 branches. Calculate both percentages. Explain why the two rates cannot be added.
4. A raw group records 600,000 cycles and 900,000 instructions over E=200 ms, R=120 ms. Compute running percentage, scale factor, estimated totals and IPC. Explain why an independent event with 60% running is not automatically comparable.
5. `task-clock`=800 ms, elapsed=2 s, page faults=240. Calculate average CPU equivalents and faults per elapsed second. Does this prove disk waiting?
6. A computes 200 correct records in 4 s at IPC 1.5; B computes 200 in 5 s at IPC 2.5. Compare throughput and elapsed-time reduction relative to A. What independent checks are necessary before making an optimization claim?
7. In an admitted VM, design the evidence record for the exact bounded script in §9. If `perf` is absent or cycles are denied, run the permitted fallback or calculate §10 by hand; explain why neither the output digest nor a zero wrapper status proves counter availability. No AI is needed for the explanation.
8. A training host reports low IPC, high cache misses and reduced GPU progress. Formulate at least two plausible hypotheses, a safe discriminator for each, and a recovery verification plan. Identify which facts are unverified. Do not adjust production settings.

### Answer guide

1. Hardware: cycles, instructions, branch-misses. Software: page-faults, cpu-migrations, task-clock. Use the exact meanings and limitations in §4. Retired work is architecturally completed; speculative work may be discarded.
2. IPC = 12/8 = 1.5; CPI = 8/12 = 2/3 ≈ 0.6667. With valid positive cycles and zero instructions IPC=0, CPI undefined. With cycles unavailable, both ratios are unavailable; do not substitute zero.
3. Cache fraction = 24,000/600,000 = 4%. Branch fraction = 3,000/150,000 = 2%. Their denominators represent different events; the rates are not additive.
4. Running=60%; factor=200/120=5/3. Estimated cycles=1,000,000; estimated instructions=1,500,000; estimated IPC=1.5. These are estimates, not actual full-run totals. Equal fractions do not guarantee aligned active intervals.
5. 800 ms=0.8 CPU-s; CPU equivalents=0.8/2=0.4. Faults per elapsed second=240/2=120. No proof of storage wait: fault types, scheduling and workload behavior require separate evidence.
6. A=50 records/s, B=40 records/s; B throughput change=(40−50)/50=−20%. B elapsed-time reduction=(4−5)/4=−25% (25% longer). Check identical correct outputs, scope, CPU topology, quotas, cache state and repeated timing. Higher IPC did not improve throughput here.
7. Use §12. The output check validates the selected work; permission and PMU availability are separate. Record actual control execution if possible and mark counter collection blocked. Simulated inputs stay simulated.
8. Examples: serial or memory-stalled preprocessing versus data I/O starvation, synchronization or quota. Compare per-task CPU, per-CPU load, storage wait/progress, cgroup pressure and GPU progress in matched windows. Confirm output correctness and recovery under an authorized controlled change; retain rollback and baseline. Low IPC alone is not a verified cause.

## 15. Mastery verification and next dependencies

Demonstrate the internal event path, distinguish software and hardware counts, compute IPC/CPI and rates with valid denominators, explain raw versus scaled counts and event-running fractions, interpret unavailable events without inventing values, and defend a matched-workload evidence record. Explain at least two plausible alternative causes of low IPC and choose a safe discriminating measurement. Demonstrate all three live verified reports if the admitted environment supports them; otherwise complete the analytical fixture and keep the live gate explicitly pending. Passing arithmetic alone does not certify live tool proficiency or establish learner mastery. Stop and revise prerequisites when a gate fails.

Next scheduled lesson: `23-numactl-lstopo-and-numa-locality-awareness.md` — extends CPU and memory topology reasoning to locality without modifying placement. Later cgroup/PSI, bottleneck and AI workload lessons reuse these counter limitations and the evidence method. No advanced microarchitectural optimization or accelerator counter programming is required at this stage.
