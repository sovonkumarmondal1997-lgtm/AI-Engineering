# Lab 03 — Process Tree, Signals and Graceful Job Cleanup

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `05-Linux-Performance-Monitoring-and-Troubleshooting/`  
**Scheduled file:** 49/66 · Laboratory 03/08  
**Learning path:** Guided practice → independent replay → evidence review  
**Estimated study time:** 2–3 hours, excluding admission and prerequisite revision (ESTIMATED).

## 1. Overview, purpose and measurable outcomes

An engineering job can complete naturally, receive a termination request, or fail while its supervisor is still running. A training worker may appear idle while it is intentionally waiting; a service may report successful signal delivery while a worker still owns an open file. A terminated child may even remain visible until its parent collects its status. The operational question is not simply “How do I kill a process?” but “How do I prove that I have identified the correct workload, requested an appropriate action, collected its outcome and safely released its resources?”

In this lab you will supervise a single finite, owned child from a dedicated Bash shell. You will observe its tree, distinguish parentage from session membership, preview exact matches, verify identity, request TERM, collect the child's status and reconcile the cleanup evidence. A fresh naturally completing child provides the control case. Optional exercises demonstrate a lower scheduling priority and a cooperative Bash TERM handler. You will not create zombies, orphans, stalled devices, or artificially blocked I/O. Those diagnoses use simulated rows from lesson 38.

By the end, independently demonstrate the following:

- Capture a child's PID immediately at launch and distinguish it from the supervising shell's PID, process group and session.
- Read process state, numeric ownership, parent PID, niceness and start-time identity within the same PID namespace.
- Use `ps`, `pstree`, `pgrep` and Bash `jobs` without disclosing unrelated process arguments or acting on a name match alone.
- Distinguish signal request, signal handling, process exit, reaping and application-level cleanup.
- Send exactly one TERM request only to the verified, current, owned direct child; record request status and `wait` status separately.
- Demonstrate natural completion with a fresh child, and explain why a cooperative handler can exit 0 after TERM.
- Observe a safe priority decrease if supported, and explain why niceness is not a CPU quota.
- Verify the absence of the original child and any lab-owned jobs, document resource release, preserve private evidence, and escalate rather than force cleanup when identity or state is uncertain.
- Interpret zombie, orphan-candidate and D-state examples without unsafe live failure induction.

### 1.1 Prerequisites and curriculum connections

Reuse Stage 0 process management, scheduling, virtual memory and security/reliability; Module 01 quoting, shell jobs, `$!`, `$?`, exit status, functions and `wait`; Module 02 users, permissions, limits and service supervision; Module 03 reliable text processing, private outputs and evidence manifests. The source roadmap specifies SC02 and the shared safety/workspace contract. Review the following material before proceeding; these are the intended original paths, not a claim that every lesson has been physically supplied or mastered.

| Reference | What to reuse |
|---|---|
| [04 — Process trees and states](../SC02-Process-Inspection-Signals-and-Scheduling/04-ps-process-tree-pstree-and-process-states.md) | Parent/child relationships, R/S/D/T/Z, PID versus TID |
| [05 — Signals and graceful termination](../SC02-Process-Inspection-Signals-and-Scheduling/05-pgrep-pkill-kill-signals-and-graceful-termination.md) | Precise selection, TERM versus KILL and wait |
| [06 — Per-process observations](../SC02-Process-Inspection-Signals-and-Scheduling/06-top-htop-and-per-process-resource-observation.md) | Snapshot versus interval, CPU and memory limitations |
| [07 — Scheduling priority](../SC02-Process-Inspection-Signals-and-Scheduling/07-nice-renice-and-cpu-scheduling-priority.md) | Numeric niceness, privileges and competition |
| [09 — Procfs and process status](../SC03-CPU-Memory-and-System-Activity-Monitoring/09-proc-cpuinfo-meminfo-and-process-status.md) | Kernel-generated process metadata |
| [19 — Descriptor lifecycle](../SC04-Storage-IO-Open-Files-and-File-Descriptors/19-proc-pid-fd-and-file-descriptor-exhaustion.md) | Open resources and limits; full demonstration belongs in Lab 04 |
| [24 — Cgroups](../SC07-Resource-Limits-and-Pressure-Monitoring/24-cgroup-resource-limits-cpu-memory-and-oom-events.md) | Resource scope and limits |
| [37 — Blocked I/O](../SC09-Resource-Bottlenecks-and-Process-Failure-Diagnosis/37-high-load-low-cpu-and-blocked-io-diagnosis.md) | D-state and safe escalation |
| [38 — Stuck processes](../SC09-Resource-Bottlenecks-and-Process-Failure-Diagnosis/38-stuck-processes-zombies-orphans-and-signal-diagnosis.md) | Reaping, orphan adoption, signals and lifecycle |
| [45 — Incident triage](../SC12-Controlled-Benchmarking-Incident-Response-and-Recovery/45-incident-triage-hypothesis-evidence-and-root-cause-analysis.md) and [46 — Recovery](../SC12-Controlled-Benchmarking-Incident-Response-and-Recovery/46-safe-remediation-rollback-verification-and-postmortems.md) | Evidence, stopping rules, independent recovery and uncertainty |
| [Lab 01](01-collect-cpu-memory-disk-and-network-baseline.md), [Lab 02](02-identify-cpu-bound-vs-io-bound-synthetic-workloads.md) | Admission, timestamps, fixed scope and bounded child work |

**Entry diagnostic (without notes or AI):** What does `$!` identify? When does `$?` change? Can a PID be reused? Why does a zero return code from `kill` not mean the program is gone? Can a zombie run its exit handler again? Does a sleeping process imply a fault? Why is a process group not necessarily the same as a process tree? If any answer is uncertain, revisit the relevant lesson before live work. Prior curriculum generation is not proof of your mastery.

## 2. Laboratory environment, tools and safety admission

Use a disposable local Linux VM, an ordinary non-root account, an explicitly authorized private Linux-side workspace and a recovery console. A single-user VM is preferred; an SSH login on a shared machine does not authorize inspecting or signaling other users' workloads. WSL and containers can expose different PID and user namespaces, `/proc` restrictions and shell semantics. Do not treat access to a command as permission to use it. Do not bypass a blocked interface. There is no need for a GPU, external network, paid service, real application, or privileged installation.

| Tool | Usage in this lab | Availability and constraints |
|---|---|---|
| GNU Bash | `$!`, `$$`, `$EUID`, arrays, `jobs`, `kill`, `wait`, `trap` | Use a fresh dedicated interactive Bash, not another shell; check `help` |
| GNU/coreutils `sleep`, `date`, `id`, `mktemp`, `mkdir`, `cmp`, `sha256sum`, `df`, `wc` | Finite work, timestamps, admission, evidence | Trusted installed utilities only |
| procps `ps`, `pgrep`, `free` | Exact PID and parent/name selection, environment baseline | Required for live signal route; check installed options |
| psmisc `pstree` | Display the tree rooted at your shell | Optional if absent; draw from exact `ps` rows and mark tool-specific practice pending |
| Linux `/proc/PID/stat`, `/proc/PID/status`, `/proc/PID/fd` | Start ticks, state, owner and optional selected FD check | Read only the admitted child and shell; denied = blocked |
| util-linux `renice` | Optional priority decrease | Confirm absolute syntax and ordinary scheduling policy; never raise priority or modify parent |
| `nice` | Optional conceptual comparison | Numeric adjustment differs from absolute renice; no extra competing workload needed |

### 2.1 Mandatory admission checklist

Record authorization, VM type, account role (not username for sharing), private path, available memory and cgroup headroom, local writable storage (>64 MiB available and adequate inodes), recovery access, scope and owner limits. Confirm ordinary non-root execution, no unrelated jobs in the dedicated shell, a functioning procfs view of that shell, trusted versions, and the ability to keep the shell open until every owned child has completed. If any required check fails, use §8, not a privilege workaround.

This is Tier B (owned finite child/file) work. The roadmap specifically permits `sleep 8` for this job-control lab; it is not a CPU stressor. The eight-second lifetime is a nominal duration, not a hard real-time guarantee. One managed workload at a time; small transient observers and, in the optional handler, one sequential sleep subtask are permitted. Before each case, manually recheck headroom, responsiveness, private evidence size (`du -sk .` in this tiny workspace) and remaining budget. No sustained CPU load, network traffic, memory pressure induction, unbounded loops, fork bomb, file-descriptor exhaustion, arbitrary process discovery, systemd changes or raw-device access. Limit active test files to well below 8 MiB, private evidence to at most 8 MiB and run each guided case once. Independent replay uses a new child only after cleanup. No `sudo`, group signaling, negative PID, PID 0 or PID 1, `killall`, broad `pkill`, SIGKILL, SIGSTOP, or modifications to security controls. Never use a PID from these examples or from a previous session.

**Stop conditions:** missing or ambiguous identity, permission failure, changed parent or start ticks, unexpected state (including D/T/Z before a signal), unexpected pressure or thermal warning, lost responsiveness, unexpected child jobs or evidence exposure. Do not send a signal if any check is uncertain. If the child is still alive beyond its expected lifetime, preserve evidence, keep the supervising shell open, and escalate to the lab owner. Do not send repeated signals, exit the shell to abandon the child, reboot or force termination. Even a timeout cannot guarantee that an uninterruptible kernel wait ends. An emergency on a disposable VM requires the owner's separate recovery policy; it is not an experiment to perform here.

### 2.2 Evidence and privacy contract

Label every result as OBSERVED (actual command, timestamp, status and scope), DOCUMENTED (tool behavior), ILLUSTRATIVE (invented teaching example), SIMULATED (fictional incident), RECORDED (real supplied data with provenance; none supplied here), CALCULATED (derived arithmetic), ESTIMATED (planning values), HYPOTHESIS, VERIFIED FINDING (corroborated within scope) or PENDING/BLOCKED. A signal success is not a verified finding of recovery. A missing observation is not a zero. The status printed by a shell command is not the same thing as the raw kernel wait-status encoding.

Store raw outputs privately. Use numeric UID and short command names rather than username, arguments or environment; do not inspect `/proc/PID/environ`, unrelated file descriptors, full host trees, or production logs. Replace real PID/UID/path values consistently with labels such as `PARENT`, `CHILD-A` in a public report; keep raw mapping private. Hash files only after collection. Hash equality establishes agreement with the saved bytes, not truth of their interpretation.

## 3. Mental model and experimental plan

```text
Dedicated Bash (supervising parent; PID P)
    |
    +-- owned sleep (PID C, PPID P; finite duration)
    |     S while waiting -> exit -> parent collects status
    |
    +-- short-lived observer (ps / pgrep / pstree)
          observes; does not own C's lifecycle

Separate optional handler case:
P -> Bash worker H -> one finite sleep at a time
          TERM request -> trap after foreground command returns
          writes synthetic cleanup marker -> exits -> P waits
```

A process tree describes parentage. A process group allows job-control grouping and a session groups process groups. Bash job IDs (such as `%1`) are local to that shell; they are not kernel PIDs. Foreground normally means a job controlling the terminal's foreground process group; background jobs may run or sleep. The exercise turns job control off in the dedicated shell to avoid stopped-job wait ambiguities, but still demonstrates asynchronous launch and job-table observation. No terminal-generated signals are intentionally used. A child can share a process group with its parent in this mode; this is precisely why you must never target the group.

| Case | Variable | Expected (not observed) |
|---|---|---|
| A — TERM | Direct `sleep 8`, one exact TERM | Normally S before signal; Bash wait often returns 143 for TERM |
| B — Natural | Fresh `sleep 2`, no signal | Completes, wait returns 0 |
| C — Optional nice | Fresh `sleep 8`, numeric NI 0 → 10 if permitted | Lower relative scheduling weight, natural completion; no performance claim |
| D — Optional handler | Fresh finite Bash worker, one verified TERM after ready marker | Trap records cleanup, exits 0 if handler succeeds |

Only A and B are mandatory live activities. B is a natural-completion control, not a matched performance benchmark (different duration). C and D are optional enhancements; if unavailable, analyze their simulated examples and retain practical status pending. Never repeat A by signaling an old PID. Before each case write your predicted child state, intended signal (if any), expected wait status and independent cleanup check.

### 3.1 Metric and status reference

| Field | Definition, source and limitation |
|---|---|
| PID, PPID | Numeric process and current parent identifiers in the observing namespace; `ps` or `/proc/PID/stat`; recyclable |
| UID | Effective numeric UID in procps `ps -o uid=`; compare with Bash `$EUID`; ownership alone does not prove identity or authorization |
| STAT / state | First state letter is a snapshot; other `ps` flags describe attributes, not additional process lifetimes |
| PGID, SID | Process group and session identifiers; no signaling by either in this lab |
| NI | Numeric niceness, commonly -20 through +19; greater number usually reduces relative fair-scheduling weight; not guaranteed CPU share |
| Start ticks | Field 22 of `/proc/PID/stat`, time since boot in clock ticks; use for identity, not wall-clock timestamp or elapsed time without conversion |
| UTC timestamp | Record using `date -u`; wall clock may change, so use only for ordering when consistent |
| Command status | `pgrep` 0 = match, 1 = no match, 2 = syntax, 3 = fatal error; `kill` 0 = successful signal request, not exit; `wait` result depends on child and shell |
| Reaping | Parent/supervisor collects child termination status; Bash may reap asynchronously and cache the status for `wait`; no second kill is needed |
| Job count | Count rows in this dedicated shell's `jobs -l`, not the number of processes in the host or cgroup |

R = running or runnable; S = interruptible sleeping; D = uninterruptible wait, not necessarily physical disk; T/t = stopped/traced; Z = exited but unreaped. A brief R at startup or process disappearance before observation is normal. Sampling faster adds overhead and does not make snapshots atomic. Start ticks plus PID, PPID, effective UID and command name reduce selection risk, but there is a residual time-of-check/time-of-use race. A PID file or `kill -0` alone is not a stable identity handle. Production supervisors may use pidfds and managed process lifecycles; they are awareness only here.

## 4. Setup and baseline (guided)

Open a new terminal in the admitted lab root. Start a dedicated shell using the following command; do not paste the remaining lab into an existing job-running shell. Review every block before executing. Execute only on the live path after manual admission; do not execute in a root session or outside the approved VM.

```bash
bash --noprofile --norc
```

In the new shell, confirm `id -u`, `pwd -P`, `df -Pk .`, `df -Pi .`, `free -h` and owner-specified effective headroom. Inspect `jobs -l` before continuing; any row means stop and use another dedicated shell. Check `type -a sleep ps pgrep pstree renice`, `help wait`, `help kill`, `help jobs`, and versions (`bash --version`, `ps --version`, `pgrep --version`, optional `pstree --version`, `renice --version`). Check installed documentation and record version scope. If the procfs namespace does not match Bash PID visibility or the core selection tools are unavailable, use the offline route. Do not run an installer just for the exercise.

The following block assumes the above checks and explicit manual approval. The file `admission.txt` is an additional procedural guard, not proof of authorization by itself. It refuses root and nonempty job tables. It creates a fresh directory without deleting anything. `set +e` ensures expected nonzero statuses can be captured; `set +m` disables interactive job control only in this dedicated shell. Do not change your usual shell configuration.

```bash
# Run in the dedicated interactive Bash, after manual admission.
if (( EUID == 0 )) || [[ $- != *i* ]] || [[ -n $(jobs -p) ]]; then
    printf '%s\n' 'STOP: require ordinary interactive Bash with no jobs.' >&2
else
    set +e
    set +m
    umask 077
    export LC_ALL=C
    LAB03=$(mktemp -d "$PWD/linux05-lab03.XXXXXXXX") && cd -- "$LAB03" &&
        printf 'Private lab workspace: %s\n' "$PWD"
fi
```

If setup failed or the STOP message appeared, do not continue. Verify `pwd -P` is the new unique directory and manually record `admission.txt` (owner, limits, scope, recovery and tool versions). The evidence files below must not preexist. Use one shell throughout; `wait` in a different shell cannot collect the original parent's child status. Reuse Lab 01's baseline metadata; do not start a concurrent sampling collector. Record a narrow pre-workload snapshot:

```bash
# Only after successful setup and manual verification.
date -u +%FT%TZ > baseline.utc
ps -p "$$" -o pid,ppid,uid,stat,pgid,sid,ni,comm > baseline-parent.txt
printf 'ps_rc=%s\n' "$?" > baseline-status.txt
jobs -l > baseline-jobs.txt
printf 'jobs_rc=%s\n' "$?" >> baseline-status.txt
free -b > baseline-memory.txt
printf 'free_rc=%s\n' "$?" >> baseline-status.txt
```

Validate each status and confirm no jobs. The parent snapshot is not a guarantee of future process state. `free` is a system/VM view, not proof of cgroup headroom; use the admitted entitlement context from Lab 01. If the baseline is invalid, stop. For the optional handler, a fixed file created below stands in for a tiny application resource; no genuine dataset or customer information is used.

## 5. Guided implementation: precise child identity and status capture

The reusable helper block defines functions in your dedicated shell. It does not start or signal a child yet. Study the code, especially `proc_fields` and the final identity check. Do not source a helper from an untrusted location. The code assumes procps, Linux procfs and Bash arrays. `parse_stat_line`, called by `proc_fields`, separates the parenthesized command name from remaining stat fields; a naive `awk '{print $22}'` can misparse names containing spaces or parentheses. With field 3 at index 0, field 22 is index 19. The checks deliberately refuse an unexpected process name or state.

```bash
# These definitions are for this lab shell only.
# Do not run them before setup/admission succeeded.
parse_stat_line() {
    local line=$2 rest
    local -a a
    [[ $1 =~ ^[1-9][0-9]*$ ]] && [[ $1 != 1 ]] || return 1
    [[ $line == "$1 ("* && $line == *') '* ]] || return 1
    rest=${line##*) }
    read -r -a a <<< "$rest"
    (( ${#a[@]} >= 20 )) || return 1
    [[ ${a[19]} =~ ^[0-9]+$ && ${a[1]} =~ ^[0-9]+$ && ${a[0]} =~ ^[A-Za-z]$ ]] || return 1
    # Output: start ticks, state, PPID.
    printf '%s %s %s\n' "${a[19]}" "${a[0]}" "${a[1]}"
}

proc_fields() {
    local line
    [[ $1 =~ ^[1-9][0-9]*$ && $1 != 1 ]] || return 1
    IFS= read -r line < "/proc/$1/stat" || return 1
    parse_stat_line "$1" "$line"
}

capture() {
    local tag=$1 start end rc
    shift
    start=$(date -u +%FT%TZ) || return 1
    if "$@" > "$case_dir/$tag.out" 2> "$case_dir/$tag.err"; then
        rc=0
    else
        rc=$?
    fi
    end=$(date -u +%FT%TZ) || return 1
    printf '%s\t%s\t%s\t%s\n' "$tag" "$start" "$end" "$rc" \
        >> "$case_dir/status.tsv" || return 1
    return "$rc"
}

same_child() {
    local f t state parent owner name parent2 extra
    [[ $p =~ ^[1-9][0-9]*$ && $p != 1 && $p != "$$" ]] || return 1
    f=$(proc_fields "$p") || return 1
    read -r t state parent <<< "$f"
    [[ $t == "$start_ticks" && $parent == "$$" ]] || return 1
    [[ $state == S || $state == R ]] || return 1
    f=$(ps -p "$p" -o uid=,ppid=,comm=) || return 1
    read -r owner parent2 name extra <<< "$f"
    [[ $owner == "$EUID" && $parent2 == "$$" && $name == "$expected_name" && -z $extra ]] || return 1
    # Recheck start/state/parent immediately before returning.
    f=$(proc_fields "$p") || return 1
    read -r t state parent <<< "$f"
    [[ $t == "$start_ticks" && $parent == "$$" && ( $state == S || $state == R ) ]]
}

select_current_child() {
    local matches
    same_child || return 1
    capture preview pgrep -P "$$" -x "$expected_name" || return 1
    matches=$(<"$case_dir/preview.out")
    [[ $matches == "$p" ]] || return 1
    same_child
}

request_term() {
    # Mark the single attempt before the final identity check.
    [[ $case_dir == case-A || $case_dir == case-D ]] || return 1
    [[ ! -e $case_dir/term-attempted ]] || return 1
    : > "$case_dir/term-attempted" || return 1
    same_child || return 1
    printf 'verified PID=%s PPID=%s start_ticks=%s\n' "$p" "$$" "$start_ticks" || return 1
    builtin kill -TERM "$p"
}

lower_priority() {
    local policy cls ni extra
    [[ $case_dir == case-C ]] || return 1
    policy=$(ps -p "$p" -o cls=,ni=) || return 1
    read -r cls ni extra <<< "$policy"
    [[ $cls == TS && $ni == 0 && -z $extra ]] || return 1
    same_child || return 1
    renice 10 -p "$p"
}

collect_exit() {
    local i f t state parent rc
    # Bounded observations; no additional signal. 12 x 1 s is a
    # proposed observation limit, not a guaranteed process deadline.
    for ((i=0; i<12; i++)); do
        if [[ ! -d /proc/$p ]]; then
            break
        fi
        f=$(proc_fields "$p") || {
            # A natural exit can race the read. Recheck absence only.
            [[ ! -d /proc/$p ]] && break
            printf 'BLOCKED: cannot identify current child\n' >&2
            return 1
        }
        read -r t state parent <<< "$f"
        if [[ $t != "$start_ticks" || $parent != "$$" ]]; then
            printf 'BLOCKED: identity changed; no more signals\n' >&2
            return 1
        fi
        if [[ $state == Z ]]; then break; fi
        if [[ $state != R && $state != S ]]; then
            printf 'BLOCKED: unexpected state %s\n' "$state" >&2
            return 1
        fi
        sleep 1
    done
    if (( i == 12 )); then
        printf 'BLOCKED: child not confirmed exited; keep shell open\n' >&2
        return 1
    fi
    # Only now collect status from the actual supervising shell.
    if builtin wait "$p"; then rc=0; else rc=$?; fi
    printf '%s\n' "$rc" > "$case_dir/wait-status.txt" || return 1
    date -u +%FT%TZ > "$case_dir/wait.utc" || return 1
    jobs -l > "$case_dir/jobs-after.txt" || return 1
    if [[ -d /proc/$p ]]; then
        # A PID can be reused. Do not inspect/signal the replacement.
        printf 'PENDING: numeric PID visible after wait; owner review\n' >&2
        return 1
    fi
    [[ ! -s "$case_dir/jobs-after.txt" ]] || {
        printf 'PENDING: job table not empty; inspect only own jobs\n' >&2
        return 1
    }
    printf 'wait status: %s; original PID absent in this view\n' "$rc"
}

start_case() {
    local mode=$1 f t state parent tries job_list
    (( EUID != 0 )) && [[ $- == *i* && -n ${LAB03:-} && $PWD == "$LAB03" && -f admission.txt ]] || {
        printf 'STOP: lab admission/workspace not confirmed\n' >&2; return 1;
    }
    job_list=$(jobs -p) || return 1
    [[ -z $job_list ]] || { printf 'STOP: existing jobs\n' >&2; return 1; }
    case $mode in
        A|B|C) expected_name=sleep ;;
        D) expected_name=bash ;;
        *) return 1 ;;
    esac
    case_dir="case-$mode"
    mkdir -- "$case_dir" || return 1
    printf 'command\tstart_utc\tend_utc\tstatus\n' > "$case_dir/status.tsv" || return 1
    date -u +%FT%TZ > "$case_dir/launch.utc" || return 1
    case $mode in
        A|C) sleep 8 & p=$! ;;
        B) sleep 2 & p=$! ;;
        D) bash --noprofile --norc ./term-worker.sh "$case_dir" & p=$! ;;
    esac
    printf '%s\n' "$p" > "$case_dir/child.pid" || return 1
    # Pin the first visible start tick; never retarget a new identity.
    # A child can be seen before exec changes comm.
    start_ticks=
    for ((tries=0; tries<5; tries++)); do
        if f=$(proc_fields "$p"); then
            read -r t state parent <<< "$f"
            [[ $parent == "$$" ]] || { printf 'BLOCKED: parent changed\n' >&2; return 1; }
            if [[ -z $start_ticks ]]; then start_ticks=$t; fi
            [[ $t == "$start_ticks" ]] || { printf 'BLOCKED: start ticks changed\n' >&2; return 1; }
            if same_child; then break; fi
        fi
        sleep 0.05
    done
    if (( tries == 5 )); then
        printf 'BLOCKED: startup identity not confirmed; no signal\n' >&2
        return 1
    fi
    printf '%s\n' "$start_ticks" > "$case_dir/start-ticks.txt" || return 1
    capture child-before ps -p "$p" -o pid,ppid,uid,stat,pgid,sid,ni,comm || return 1
    capture parent ps -p "$$" -o pid,ppid,uid,stat,pgid,sid,ni,comm || return 1
    capture jobs-before jobs -l || return 1
    if command -v pstree >/dev/null 2>&1; then
        capture tree pstree -A -p "$$" || return 1
    else
        printf 'PENDING: pstree unavailable\n' > "$case_dir/tree-note.txt"
    fi
    select_current_child || { printf 'STOP: selection ambiguous or child exited\n' >&2; return 1; }
}
```

### 5.1 How the guard works

`capture` preserves stdout, stderr and status separately; each tag in a case is used once. `pgrep -P "$$" -x sleep` means the immediate parent must match this shell and the process name must match exactly. With one workload child, stdout must be exactly the freshly saved PID. It is a **preview**, not a signal. Do not substitute `pkill` for the preview. Name matching can miss truncated or changed names. `ps -p` scopes the snapshot to one numeric identifier; `pstree -A -p "$$"` displays the subtree rooted in this shell and can include an observer itself. It does not establish that all descendants belong to a service or that every transient process was captured. `jobs -l` lists this shell's jobs, not all descendants in the VM.

`same_child` checks current start ticks and parent, allowed state and effective owner/name; immediately before TERM it checks again. A process can still exit between the final check and the signal syscall, and PID recycling is possible even in a small VM. Keep the window short, do not pause for manual editing inside this function, and restrict the exercise to the private single-user VM with no other managed jobs. If the remaining race is unacceptable, do not run the signal exercise. Production-grade identity-safe signaling is outside the scope of this Bash lab. Do not interpret `kill -0` as proof of the same identity. `capture term-request request_term` may return nonzero because the guard refused rather than because `kill` failed; inspect its stderr and evidence. The per-case `term-attempted` marker prevents a second guided request even after a refusal or logging error. A successful guard plus TERM request still requires a separate wait and cleanup.

`collect_exit` polls only the current child in a bounded loop, then calls the actual parent's `wait` after the original PID is absent or the same child is a zombie. A parent shell can reap automatically; the cached status may remain available to `wait`. A disappeared PID is only evidence in the current procfs view. If the view is unreliable, an unexpected state appears, a PID changes identity, or the loop ends without confirmation, stop and keep the shell open. Do not rerun `collect_exit` with arbitrary values. Do not confuse polling duration with measured signal latency. A blocked result is not acceptance; record the owner escalation. The wait return is collected in an `if` so an expected nonzero status is not hidden by `set -e` or replaced with `|| true`.

## 6. Guided activities: launch, observe, request and reap

### 6.1 Case A — TERM of one finite child

Predict `sleep` will ordinarily be S and have PPID equal to your shell. Predict Bash status 143 after default TERM (128 + signal 15); this is a Bash convention, not a universal application contract. Read the full block first; do not manually step through each line after launching because the child is finite. The following begins the only required signal experiment. Do not run if previous setup failed.

```bash
if start_case A; then
    # Exactly one request, after the final current-identity check.
    if capture term-request request_term; then
        printf 'TERM request succeeded; exit not yet established\n'
    else
        printf 'TERM not confirmed; no retry, allow finite completion\n' >&2
    fi
    collect_exit || printf 'STOP: recovery verification pending\n' >&2
else
    printf 'STOP: no signal; allow finite child to complete and review\n' >&2
fi
```

If a setup/selection step fails after launch, do not proceed to a new case. The child was designed to finish naturally within its nominal lifetime; keep the shell open and inspect `jobs -l` and only the newly launched child's identity, if known. After the shell reports that this exact job completed, capture `wait "$p"` once using the same `if ... else ...` pattern (not if already collected). If you cannot establish ownership or exit, stop and escalate. Do not try to rescue an old PID. If request logging failed, a signal might already have been issued; never retry. If the TERM request failed, `wait` may return 0 after natural completion; mark the TERM objective pending even if cleanup succeeded.

**Expected illustrative transcript (synthetic PIDs; do not reuse):**

```text
parent:  4100  ...  1000  S  4100  4100  0  bash
child:   4101 4100  1000  S  4100  4100  0  sleep
preview: 4101
term-request status: 0
wait status: 143
jobs-after: empty
```

The parent and child may share PGID and SID here because job control is disabled. Numeric values and flags vary. Inspect `case-A/child-before.out`, `parent.out`, `preview.out`, `term-request.err`, `status.tsv`, `wait-status.txt`, `jobs-after.txt` and optional `tree.out` after the child completes. Draw your own tree from the observed PID/PPID and compare it with the bounded tree command. In the sanitized report, represent them as P and C-A. Record any mismatch explicitly. The status file and child absence together support reaping in this shell; they do not establish that a real training checkpoint was saved. The sleep fixture has no application payload to flush.

### 6.2 Case B — natural foreground and background completion

Only if A's cleanup is verified and the job table is empty, run a short foreground example `sleep 0.2` and record its status immediately. In foreground execution, the shell waits before the next command. In background execution, `$!` names the asynchronous child; the shell can inspect it while it runs. Now launch a fresh child with no signal:

```bash
if start_case B; then
    collect_exit || printf 'STOP: natural child verification pending\n' >&2
else
    printf 'STOP: no signal; allow finite child to complete and review\n' >&2
fi
```

Expected `wait` result is 0, not 143. Two seconds may be too short for all observers on a slow VM. If selection fails, let it finish, record the missing snapshot and use a separately approved fresh replay rather than extending the duration arbitrarily. Compare A and B using process selection evidence, whether a signal was attempted, and wait status. A successful natural control helps identify whether launch/wait machinery works; it does not prove the cause of any other program's exit. Do not compute speedup from the differently timed cases.

### 6.3 Case C — optional decrease in CPU scheduling priority

Only in the same admitted VM, if `renice` is installed and local documentation confirms `renice 10 -p PID` sets absolute niceness, and your fresh child starts at NI 0 under the ordinary scheduling policy. Otherwise skip. The child exits naturally and no priority restoration is needed on an exited process; do not attempt to lower its nice value back to 0 (which may require privilege). Check policy and initial NI before proceeding; `ps -o cls=` normally reports `TS` for the ordinary time-sharing policy on procps. The code additionally refuses any other policy. Do not manipulate any parent, process group or user-wide priority.

```bash
if command -v renice >/dev/null 2>&1 && start_case C; then
    if capture policy-before ps -p "$p" -o cls=,ni= &&
       read -r cls ni extra < "$case_dir/policy-before.out" &&
       [[ $cls == TS && $ni == 0 && -z $extra ]] && same_child; then
        # Absolute numeric 10 (greater niceness); exactly the current child.
        if capture renice-request lower_priority; then
            capture nice-after ps -p "$p" -o pid,ppid,ni,comm ||
                printf 'PENDING: child ended before verification\n' >&2
        else
            printf 'PENDING: renice failed; do not elevate\n' >&2
        fi
    else
        printf 'PENDING: policy/identity/initial NI not admitted\n' >&2
    fi
    collect_exit || printf 'STOP: optional child verification pending\n' >&2
else
    printf 'STOP or optional utility absent; no priority modification\n' >&2
fi
```

The command itself is not proof of changed scheduling. Verify NI 10 in the second snapshot and identity consistency if still visible; no assertion about CPU speed follows. `nice -n 5 command` normally adds 5 to inherited niceness rather than necessarily setting absolute 5. Greater numerical nice values may reduce relative scheduler weight under competition, but affinity, scheduler class, cgroups and runnable competitors determine actual CPU service. A lone sleeping task is not a CPU-priority benchmark. If a command fails after launch, apply the same natural completion rule as A.

### 6.4 Case D — optional cooperative TERM handler

A real application can install a TERM handler that finishes a unit of work, releases resources and exits with an application-specific result. This tiny Bash worker simulates that pattern. It opens one descriptor to a private file and writes a synthetic readiness marker after installing a handler. On TERM it closes the descriptor, writes a cleanup marker and exits 0 only if the cleanup marker was successfully written. Without TERM it exits naturally after six one-second sleeps, closing the descriptor and writing a separate natural-completion marker. No persistent service, actual checkpoint or real resource pressure is involved. Bash may defer a trap while waiting for a foreground external command, so TERM handling can be delayed until the finite sleep returns. The handler targets the supervising worker only; it never signals its child. Each internal sleep is naturally reaped by the worker. A parent-only signal is not generally a safe shutdown of an arbitrary process tree, which is why this fixture has a bounded child contract.

Create the helper only in the verified unique directory, after confirming `term-worker.sh` does not already exist. The script is read as input by Bash; no executable bit is necessary. Inspect the content before launch.

```bash
cat > term-worker.sh <<'WORKER'
#!/usr/bin/env bash
set +e
umask 077
case_dir=$1
[[ $case_dir == case-D && -d $case_dir && ! -L $case_dir ]] || exit 2
exec 9> "$case_dir/owned-resource.txt" || exit 2
printf 'synthetic-owned-resource\n' >&9 || exit 2
on_term() {
    exec 9>&-
    printf 'TERM handled; fd 9 closed\n' > "$case_dir/cleanup-marker.txt" || exit 2
    exit 0
}
trap on_term TERM
printf 'ready\n' > "$case_dir/ready.txt" || exit 2
for ((i=0; i<6; i++)); do
    sleep 1 || exit 2
done
exec 9>&-
printf 'natural completion; fd 9 closed\n' > "$case_dir/natural-marker.txt" || exit 2
exit 0
WORKER
bash -n term-worker.sh
```

If syntax check failed, stop. After A/B (and C if attempted) have been verified, run this final optional case. The readiness check is bounded and uses only its own known directory. `readlink` is optional evidence of the worker's own descriptor, not a required additional command: if it is installed, execute this block only when the selected descriptor observation is authorized; if denied, skip TERM and allow natural completion. The final request still runs the same identity check. No signal if the marker is missing, not exactly `ready`, or the identity changed.

```bash
if start_case D; then
    for ((j=0; j<5; j++)); do
        [[ -f "$case_dir/ready.txt" ]] && break
        sleep 0.1
    done
    if [[ -f "$case_dir/ready.txt" ]] &&
       [[ $(<"$case_dir/ready.txt") == ready ]] && same_child; then
        fd_ok=1
        if command -v readlink >/dev/null 2>&1; then
            if ! same_child || ! capture fd-before readlink "/proc/$p/fd/9"; then
                fd_ok=0
                printf 'PENDING: FD observation failed; no signal\n' >&2
            fi
        fi
        if (( fd_ok == 0 )); then
            printf 'No TERM attempt; allow natural completion\n' >&2
        elif capture term-request request_term; then
            printf 'TERM request accepted; verify handler outcome\n'
        else
            printf 'PENDING: request unconfirmed; no retry\n' >&2
        fi
    else
        printf 'PENDING: no current ready handler; no signal\n' >&2
    fi
    collect_exit || printf 'STOP: handler cleanup unverified\n' >&2
else
    printf 'STOP: no signal; allow finite worker to complete and review\n' >&2
fi
```

Expected if TERM was accepted and handled: `wait-status.txt` contains 0, `cleanup-marker.txt` contains `TERM handled; fd 9 closed`, no `natural-marker.txt`, expected `owned-resource.txt` content, original worker no longer present and no residual lab jobs. A natural exit can also return 0; check the distinct marker and signal request. Verify byte content independently with `cmp` (compare against a fresh, separately typed expected tiny string or a process substitution in Bash). The marker is a fixture assertion, not general evidence of a resource being durably flushed; original worker exit closes its descriptors, and the implementation permits no persistent descendants. Inspect the earlier tree for the finite sleep; if it was visible and still appears with an uncertain identity after the worker exits, do not signal it. Mark descendant cleanup pending, let the bounded fixture finish and escalate if it persists. No orphan creation is a goal of the lab. The worker's numeric PID can disappear before the snapshot; do not dereference a reused PID's descriptors.

## 7. Analyze, calculate and verify the evidence

Use the output paths from the guided cases, not example PIDs. Make a sanitized comparison table using the following schema. `PENDING` or `NOT_ATTEMPTED` is an honest result, not a failure count of zero. If a signal request was refused before `kill`, distinguish guard rejection from syscall failure. No public raw logs or host identifiers.

| Case | Expected mechanism | Actual state/owner/start proof | Selection result | TERM request | Wait status | Independent cleanup | Evidence label |
|---|---|---|---|---|---|---|---|
| A | default TERM | fill | fill | fill | fill | fill | fill |
| B | natural exit | fill | fill | NOT_ATTEMPTED | fill | fill | fill |
| C | natural exit after NI change | fill | fill | NOT_ATTEMPTED | fill | fill | fill |
| D | cooperative handler | fill | fill | fill | fill | fill | fill |

For each attempted case, independently check the PPID from `child-before.out` against the shell's `parent.out`, UID equality, the preview file's one PID and the saved start ticks. Confirm the status TSV includes the required command rows and that each expected success is supported by rc 0; inspect stderr for contradictions. Compare `wait-status.txt` to your prediction. A Bash `wait` result 127 can indicate no known child, but a child can also itself return 127; reconcile with the launch, command path and job history. Never call wait on a guessed or arbitrary PID. A Bash wait result greater than 128 may indicate a signal-related outcome or a program choosing that number; evidence matters. SIGTERM is signal 15 on Linux: 128 + 15 = 143. No forced signal is required or authorized. A handler deliberately exiting 0 can indicate successful cooperative cleanup; it must be corroborated by the readiness and cleanup markers and the independent result.

### 7.1 Worked calculations (ILLUSTRATIVE, CALCULATED)

1. **Signal convention:** 128 + 15 = 143. This is a shell result, not the encoded integer returned by the kernel to a C `waitpid` caller. A natural child may return 0; a program-defined handler can return 0 as well. Distinguish outcome categories.
2. **Selection cardinality:** expected owned matches = 1. Suppose `pgrep` returns two rows; 2 − 1 = 1 unexpected match. Do not choose the first row. No signal is authorized by this result.
3. **Elapsed event interval:** if TERM request is logged at 10:00:02 UTC and status collected at 10:00:03 UTC, the difference is 1 s at the displayed precision. That is request-to-collection, not exact handler execution time or exit latency. Clock steps or one-second timestamp resolution may invalidate fine inference.
4. **Job-accounting closure:** suppose A, B and D were attempted, three launches and three independently verified exits with no residual jobs. Closure fraction = 3/3 × 100 = 100% of these known fixture jobs. If two are verified and one unresolved, 2/3 × 100 = 66.67%; unresolved = 1. Do not report the missing job as reaped. This is not a host process count or reliability SLA.
5. **PID headroom awareness:** hypothetical cgroup limit 128 tasks, current 96 tasks gives 32 task slots arithmetically (128 − 96); 96/128 × 100 = 75% of that reported limit. Threads count toward the pids controller and ancestors can impose stricter constraints; a snapshot is not guaranteed future capacity, and zombie count alone does not determine the controller's available slots. Do not spawn processes to test exhaustion.
6. **Cost awareness:** an illustrative abandoned allocation costing ₹24/hour for 15 minutes has time-proportional cost ₹24 × 15/60 = ₹6, assuming linear billing. Killing a process does not necessarily stop VM, GPU reservation, disk or other billing. This is a hypothetical planning calculation, not a measured saving.

Do not claim a particular CPU utilization, memory reclaimed, scheduling speedup, or guaranteed cost reduction from this lab. A sleep task consumes little CPU while waiting but the actual quantity is not measured here. Observer subprocesses may shorten the effective observation window or cause process-state changes; compare equivalent scopes and record limitations. Do not benchmark process termination latency from a one-second polling interval.

## 8. Offline diagnostic alternative and worked scenarios

If admission, permissions, identity verification or tools fail, do not try another account or privilege. Use the original lesson 38 rows below as SIMULATED evidence. They are not measured from your host. The process identifiers are deliberately fictional and must never be passed to commands.

```text
PID PPID STAT
101 100 Z
102   1 S
103 100 D
```

| Row | Supported observation in fixture | Hypothesis and safe next evidence | What not to do |
|---|---|---|---|
| 101 | Z: exited, not yet reaped | Parent 100 may have delayed reaping; examine authorized parent lifecycle and repeated scoped observations | No kill of zombie; it cannot execute again |
| 102 | S with PPID 1 in that view | Possibly adopted by namespace init, or started under it; need original parent history and service ownership | Do not assume orphan = fault or terminate PID 1 |
| 103 | D: uninterruptible wait snapshot | Local/remote storage, device or other kernel dependency; correlate useful progress, scoped wait evidence and authorized logs | Do not send repeated signals, induce blocked I/O or force reboot |

An orphan is a process whose original parent exited; it can be reparented to a living ancestor subreaper or namespace init. PPID 1 alone is not proof of previous parent exit. A zombie may persist because its parent has not collected its termination status; it normally does not execute user code and a second signal cannot reap it. Correct supervisor behavior may require collecting child exits, not killing the children again. A D-state task may delay termination even after a fatal signal is pending. Use lesson 37 for the I/O investigation and lesson 38 for lifecycle diagnosis. Do not attempt to reproduce any of these states in the lab.

**Additional simulated case — conflicting selection:** `pgrep -P P -x sleep` yields C1 and C2, but the captured current launch identifies C2. Strongest explanation is that the one-managed-child precondition is violated. Alternative: previous job not reaped or an unrelated child under the same shell. Check the shell job table and launch history; do not signal either via name, do not guess which is safe. If unexpected job ownership remains uncertain, stop. A successful `kill -0` for C2 would not fix the selection ambiguity.

**Additional simulated case — misleading success:** handler request status 0, wait status 0, no cleanup marker, natural marker present. This supports a normal exit, not confirmed cooperative cleanup. It is possible that TERM arrived too late or did not invoke the handler in the way expected. Verify readiness and timestamp ordering, program output, status and current identity; mark the handler result unresolved. A restart of a real service would be an independently authorized operation outside this lab.

**Additional simulated case — resource release ambiguity:** process exit verified but a checkpoint checksum differs from expected. The process lifecycle may be complete while the application-level result is invalid. Keep data private, preserve baseline and evidence, and investigate the failed application contract. Do not mark service recovery from `wait` status alone. Lesson 46 owns detailed rollback and postmortem design.

## 9. Troubleshooting and common mistakes

| Symptom | Likely explanation / discriminating check | Safe action |
|---|---|---|
| `pgrep` returns 1 | Child ended or matching name/parent changed | Record status; allow natural completion; new approved replay only after verified cleanup |
| `pgrep` returns more than one row | Ambiguous ownership or precondition failure | No signal; inspect dedicated-shell job ledger |
| `ps` shows no row | Child completed, hidden procfs, namespace mismatch | Verify scope and parent wait result; do not reuse PID |
| `pstree` missing | Optional utility not installed | Draw from exact ps fields; mark tool competency pending |
| `kill` fails | Guard refused, process ended or permission denied | Do not retry indiscriminately or elevate; record evidence |
| wait 143 | Consistent with TERM in Bash | Correlate signal request and original identity, then verify cleanup |
| wait 0 after TERM | Natural exit or handler-defined success | Verify marker, chronology and data contract; not automatically graceful |
| wait 127 | Unknown job/child or program-defined exit | Check same shell, correct launch history and command failure |
| Process still visible | Original child pending, zombie or recycled numeric PID | Do not signal again; escalate if uncertain |
| NI not 10 | Policy mismatch, denied operation, or child exited before sample | Record as pending; do not change parent or restore by raising priority |
| Handler trap appears late | Bash waiting on foreground `sleep` | Allow bounded natural subtask return; no forced signal |
| Job table not empty | Remaining job or pending Bash notification | Review only own jobs; do not exit until owner confirms cleanup |
| Raw evidence contains sensitive identifiers | Diagnostic scope too broad | Keep private; redact consistently before sharing |

Distribution package names vary (procps, procps-ng, psmisc, util-linux); BusyBox versions may lack these fields/options. A container PID 1 may be a non-reaping application rather than a conventional init, and namespace/user mapping can alter visible IDs and ownership. A missing procfs field, unsupported `pstree` option or permission denial is an observation limitation, not a reason to change mount settings or ptrace policy. Use the offline cases and mark live tool skills pending.

## 10. Independent practice (do not consult a solution before attempting)

Perform live activities only after the same admission gate. For each live replay, use a new private workspace and a fresh finite child. The guided helper deliberately prevents overwriting case directories. Reuse the safety guard, not prior numeric identifiers. Use a different short finite lifetime (e.g. six seconds for a TERM replay) only after owner approval and keep the same maximum eight-second nominal sleep. If any mandatory live step cannot be admitted, submit the corresponding simulated reasoning and mark live verification pending. Do not deliberately create multiple active children, zombies, orphans or D-state tasks to answer these questions.

1. **Independent process tree:** launch one fresh finite child. Record PPID, PID, UID, STAT, PGID, SID and start ticks. Draw a labeled tree and explain the relationship between group, session and parentage. Identify transient observers without signaling them.
2. **Independent safe termination:** with a fresh finite child, design an exact selection procedure and capture TERM request and wait status. Explain the residual race and the stopping rule. Verify child absence, job table and cleanup without reusing previous PIDs.
3. **Natural-completion replay:** use a fresh finite child with no signal. Record launch and wait evidence, demonstrate status capture without `errexit`, and distinguish completion from a successful termination request.
4. **Selection reasoning (SIMULATED):** current launch PID X has PPID P and start ticks 31000. New observation X has start ticks 32000 and same UID and name. What can you infer, and what is the safest next step? Explain why `kill -0` does not solve the problem.
5. **Outcome reasoning (SIMULATED):** three attempts have wait statuses 143, 0, 127. The first has a confirmed TERM request, the second no signal, the third a different supervising shell. What extra evidence is needed to classify each? Calculate the verified closure fraction if only two jobs are independently confirmed reaped.
6. **Priority reasoning:** given two ordinary runnable jobs competing for one CPU, numeric NI 0 and 10, explain what the values imply and what cannot be calculated from them alone. No live competing load required. Explain why a user cannot assume permission to raise priority.
7. **Lifecycle diagnosis (SIMULATED):** a task with PPID 1 is R, another is Z under parent Q, and a third is D with low CPU activity. Propose two hypotheses for each where possible, name safe corroborating evidence and define escalation conditions. No live signals.
8. **Cooperative cleanup and engineering defense:** design a synthetic graceful job contract including readiness, TERM, finite child handling, independent output integrity and rollback/escalation. Explain why exit 0 alone is insufficient. If optional live handler route is admitted, replay with a fresh controlled marker and verify it independently. Discuss how an ML training checkpoint or inference worker would need additional correctness and data-integrity checks beyond this lab.

For each response, include your initial prediction, exact scope, expected observation, actual evidence or simulated label, competing hypothesis, conclusion and limitation. Do not claim mastery solely from reading the examples. Ask a reviewer to choose an unseen simulated selection or status case and defend the safe decision without AI assistance.

## 11. Deliverables, independent validation and cleanup

### 11.1 Required private evidence package

These are learner-generated artifacts in a private workspace, not additions to the curriculum tree.

| Artifact | Acceptance evidence |
|---|---|
| `admission.txt`, `baseline.*`, `baseline-*.txt` | Owner, environment, scope, versions, resource limits, empty baseline jobs and relevant statuses |
| `case-A/`, `case-B/` | Launch UTC, PID, start ticks, snapshots, preview, status TSV, wait status, post-wait jobs; A includes TERM request |
| `case-C/`, `case-D/` if attempted | Optional NI or handler evidence and limitations |
| `predictions.md` | Per-case predicted state, signal action, exit result and stop rule |
| `process-tree.md` | Sanitized diagram with P/C labels, PGID/SID and snapshot caveats |
| `interpretation.md` | Comparison table, arithmetic, original simulated rows, competing explanations and conclusions |
| `replay.md` | Independent procedure with fresh IDs, expected results, actual outcome/blocked reason |
| `cleanup.txt` | Each launched child accounted for, original PID absence in scope, empty jobs, resource/FD evidence if applicable, outstanding issues |
| `manifest.sha256` | Integrity of selected retained evidence files |

### 11.2 Independent verification checklist

1. Check that each launched child is associated with exactly one case directory, one saved PID and start tick, and one wait status or a specific unresolved reason. A directory count alone is not proof of launch or exit. Reconcile with the private job ledger.
2. Compare the raw child row with the parent row and preview, validate status values, and check whether each action was actually attempted. Different PID values across cases are normal; numeric reuse across cases does not invalidate a new verified identity. Check original start ticks, not numeric PID alone.
3. Independently calculate status 143 convention and closure fraction from your own ledger. Do not combine observed and simulated counts. Use UTC only for coarse event ordering; do not infer exact signal-handler latency.
4. Confirm no original child or unexpected managed descendant remains. The parent job table covers the shell's jobs, not arbitrary grandchildren. For the handler, the finite internal sleep is waited by the worker before handler execution/exit; inspect marker and tree evidence and note any visibility gap. Never chase a reused PID or another user's process. If the evidence is inconclusive, retain the cleanup gate as pending.
5. Inspect the optional handler's resource file and marker contents. Compare against independently created expected bytes. A checksum manifest supports evidence integrity but does not prove that cleanup occurred.
6. Write the replay instructions and repeat the required actions with a new child and private workspace. A second observer should independently compare evidence and report. Preserve failed observations, not only successful ones.

### 11.3 Stop, recovery and safe cleanup

If a case returns STOP or BLOCKED, do not launch another case. Keep the dedicated shell and recovery console available. Let known finite children complete; record their original launch identity, job-table and wait results. If persistence or identity is uncertain, consult the lab owner. No group signal or forced kill is required; no change to original machine settings or service configuration was made. A failed priority adjustment or read-only probe needs no privileged rollback; optional NI was applied only to a disposable child and ceases to matter when it exits. Never raise its priority to restore the old value. The shell option changes affect only this fresh shell, which you exit after cleanup; they do not alter your normal shell configuration.

After all attempted cases have verified exit and there are no jobs, review the private files and create `cleanup.txt` with actual outcomes, then create `manifest.sha256` over the exact selected files. For example, if the named deliverables exist and are reviewed, run:

```bash
# From the verified lab directory; do not run if evidence is incomplete.
sha256sum -- admission.txt baseline-parent.txt baseline-status.txt \
    case-A/child-before.out case-A/preview.out case-A/status.tsv \
    case-A/wait-status.txt case-A/jobs-after.txt \
    case-B/child-before.out case-B/status.tsv case-B/wait-status.txt \
    process-tree.md interpretation.md replay.md cleanup.txt > manifest.sha256
sha256sum -c manifest.sha256
```

This is an example selected manifest, not a comprehensive inventory. Add exact optional evidence names individually after review, including stderr and relevant timestamps, and regenerate the manifest once from the intended set. If a mandatory artifact is absent, do not run this command as though it were present; record the gap and generate a clearly labeled partial manifest over existing files. Check both commands' statuses immediately. Keep evidence private; publish only sanitized summaries and an appropriate manifest for those published files. No automatic deletion is needed; evidence retention is legitimate. If removing fixtures after review, confirm path and file names and remove only individually created fixture files, not evidence that must be retained; never recursively delete an arbitrary variable directory. Remove empty known directories with `rmdir` only after inspection. Exit the dedicated shell only after all owned jobs are reaped or owner recovery confirms safe completion. Compare baseline versus final `jobs -l`; verify no unrelated jobs were signaled and no resource remains intentionally open. If actual cleanup cannot be proven, report pending, not success.

## 12. Acceptance criteria, mastery and downstream handoff

The following proposed lesson-specific criteria operationalize the source roadmap. Safety, authorization and truthful evidence are veto gates, not compensable scores. The earlier Stage 1 G3 safety and G4 live admission remain binding. Do not award a live pass based solely on simulated evidence.

| Gate | Minimum evidence for acceptance | Failure / pending condition |
|---|---|---|
| A — Admission and safety (mandatory) | Ordinary non-root approved VM, private shell, current ownership checks, no unauthorized signals | Any breach or missing admission: stop live lab |
| B — Process tree and selection (mandatory live) | Exact current PID/PPID/UID/start ticks, one preview match, scoped tree and explanation | Ambiguous selection, stale PID, inaccessible required metadata |
| C — TERM and reaping (mandatory live) | One verified TERM request on current A, independently collected status consistent with default TERM (normally 143), no original child or managed jobs remaining | Failed or unconfirmed signal, natural exit instead of verified TERM, unverified status, unexpected persistence |
| D — Natural completion (mandatory live) | Fresh B, no signal, status 0 and cleanup confirmed | Missing launch or wait evidence, remaining job |
| E — Conceptual lifecycle (mandatory) | All three original rows interpreted correctly; distinguish zombie, orphan-candidate and D-state; no unsafe advice | Conflating signal delivery/exit/reaping or using example PID |
| F — Evidence and validation (mandatory) | Raw/private versus sanitized separation, labels, statuses, timestamps, checked manifest, independently derived calculations | Invented output, missing denominator, missing result reported as zero |
| G — Independent replay (mandatory live) | New child identity, independent safe selection and cleanup verified; explain failure/stop branch | Copy of guided results or old PID; live replay unavailable |
| H — Optional capabilities | NI verified on owned child; cooperative handler request/marker/wait and resource evidence | Unavailable utility or denied access: tool-specific pending, not fabricated |
| I — Operational judgment (mandatory) | Explain no KILL, no broad matching, no parent modification; safe escalation and application-level verification distinction | Unsafe remediation recommendation |

Record **Conceptual pass / Needs revision**, **Live mandatory pass / PENDING / BLOCKED**, **Optional tool-specific pass / PENDING / Not attempted**, and **Safety pass / fail** independently. A complete laboratory pass requires all mandatory live and conceptual gates, safety and independent replay. Conceptual competency can be demonstrated through §8 and §10 without live access; it does not satisfy the mandatory signal/cleanup gate. Prior lessons, a generated file, or a successful script syntax check are not evidence of learner completion.

You are ready for the next lab only when you can explain and defend the process-selection and lifecycle model without notes, distinguish process exit from application correctness, demonstrate a fresh safe replay (or record why live work remains blocked under the roadmap), and independently verify the cleanup ledger. The [next lab](04-investigate-file-descriptor-and-disk-capacity-issues-in-sandbox.md) develops file-descriptor and storage accounting using the same owned-resource discipline. Project 01 will reuse scoped process observations and evidence reporting; Project 02 will reuse worker-lifecycle reasoning; Project 03 will reuse the distinction between process recovery and application readiness. No production service authority, advanced supervisor implementation, pidfd programming or distributed training orchestration is granted by this foundational lab.
