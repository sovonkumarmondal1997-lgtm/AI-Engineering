# Process Discovery, Signals and Graceful Termination

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `05-Linux-Performance-Monitoring-and-Troubleshooting/`  
**Subcategory:** `SC02-Process-Inspection-Signals-and-Scheduling/`  
**Lesson:** 05 — `pgrep`, `pkill`, `kill`, signals and graceful termination  
**Level:** Beginner to advanced foundational Linux operations

## 1. Purpose, prerequisites and learning outcomes

A training-like batch job is no longer needed. Stopping it may release CPU, memory, descriptors and accelerator allocations, but stopping the wrong process could interrupt another workload or corrupt its output. This lesson teaches a controlled sequence: identify the intended process, confirm authorization, select a signal, verify the result, and preserve evidence. The purpose is safe lifecycle management, not terminating anything that appears slow.

### Prerequisites

| Curriculum reference | Knowledge to reuse | Admission question |
|---|---|---|
| Stage 0 `08-Operating-Systems-and-Process-Management/` | Process lifecycle, scheduling, parent and child, signals | What is the difference between a stopped and an exited process? |
| Stage 0 `14-Computer-Security-Privacy-and-Reliability/` | Least privilege and recovery | Does permission imply authorization? |
| Stage 1 `00-Stage-1-Overview/` | Safe-command policy and lab admission | Can you establish a private authorized non-root lab? |
| Stage 1 `01-Linux-Fundamentals-and-Command-Line/` | Bash jobs, quoting, `$!`, `$$`, `wait`, exit status, traps | Can you capture a direct child's PID and nonzero exit status? |
| Stage 1 `02-Linux-Filesystem-and-System-Administration/` | Credentials, service management, namespace boundaries | Why might an apparently visible process be inaccessible? |
| [Lesson 04](04-ps-process-tree-pstree-and-process-states.md) | Exact PID inspection, PPID, states, thread groups, reuse and reaping | Can you establish a parent-child edge without a broad process dump? |
| SC01 lessons 01–03 | Baselines, scope, sampling and pressure | Why does one unusual observation not justify terminating a process? |

If any safety or prerequisite check fails, revise the relevant topic before executing commands. Study the diagrams and simulated examples if live work is unavailable. Do not assume a completed curriculum document proves learner mastery.

### Outcomes

By completion you should be able to:

- Explain signal generation, pending state, delivery, default actions, handlers and masking at foundational level.
- Select exact candidates with `pgrep`, interpret its status and explain why `pkill` is riskier than a verified individual PID.
- Distinguish TERM, INT, HUP, STOP, CONT and KILL and select an appropriate action from documented application behavior.
- Explain signal permissions, PID reuse, process groups and why delivery is not termination.
- Stop only an owned finite child using TERM, capture its wait status and independently inspect cleanup.
- Distinguish an ordinary signal termination from application-managed shutdown and verify a tiny synthetic output artifact.
- Develop a bounded escalation and verification plan without executing forced termination or disrupting a service.

Study sequence: understand → predict → inspect → authorize → act on a verified child → wait → verify → independent exercise → review.

## 2. What is a signal?

A signal is a kernel-mediated notification to a process or thread. Signals can originate from another process, a terminal, a timer, an exception or the kernel. They are not arbitrary messages containing a complete command or a guaranteed request-response protocol. The recipient's current disposition determines what happens when a signal is delivered.

An analogy is an emergency notification to a worker: the notice may request a safe shutdown, but it is the worker's implementation that determines whether it saves work before stopping. Unlike a human worker, the kernel can enforce particular actions for certain signals.

```text
Sender: shell / terminal / application / kernel
              |
              v
   kernel identifies target + checks permissions
              |
              v
      signal generated / pending if blocked
              |
              v
        delivery to eligible execution context
              |
       +------+------+----------------+
       |             |                |
  default action   handler          ignore
       |             |                |
 stop/exit/etc.   app logic      no app action
       +-------------+----------------+
                     |
        independent observation of outcome
```

Generation and delivery are distinct. A permitted request can succeed even while the signal is pending or the recipient has not finished handling it. The kernel manages pending signals; the application does not need to continuously poll a file to receive ordinary asynchronous signals.

### 2.1 Disposition, mask and pending state

| Term | Meaning | Implication |
|---|---|---|
| Disposition | Default action, ignoring, or registered handler | TERM may terminate one program immediately but trigger cleanup in another. |
| Signal mask | Per-thread set of blocked signals | A catchable signal may remain pending until unblocked. |
| Pending | Generated but not yet delivered | A successful send does not tell you when the handler runs. |
| Handler | Application-defined reaction to delivery | Handler behavior and safety depend on program implementation. |
| Default action | Kernel-defined disposition when unchanged | Some signals terminate; others stop, continue, ignore or can produce a core dump. |

Dispositions are shared across threads in a process; masks are per thread. Process-directed signals can be delivered to an eligible thread. Thread-directed signals are a distinct interface and are outside the practical scope of this lesson. Standard signals generally coalesce while pending; repeated TERM sends are not a reliable counted event queue. Real-time signals have different queuing semantics, deferred here.

STOP and KILL cannot be caught, blocked or ignored. Other signals may be handled, ignored or blocked subject to their semantics. In native code, asynchronous handlers have restrictions on safe functions; a production application commonly sets a shutdown flag and performs complex cleanup in normal execution context. Bash `trap` follows shell-specific rules and can defer a trap while waiting on an external command. Do not transfer its behavior directly to C, Python or a machine learning framework.

### 2.2 Relation to process states

Recall lesson 04. `R` means running/runnable, `S` interruptible sleep, `D` uninterruptible wait, `T` stopped, `t` traced stop, and `Z` exited but not yet reaped. Signal delivery may change state. A stopped process has not released all its resources. A zombie has already exited and cannot be made to exit a second time. Some D-state waits may delay even forced termination; a single D observation does not diagnose a disk failure.

## 3. Essential signals and appropriate use

Use symbolic names rather than assuming numeric mappings. The following numbers are illustrative for common Linux x86-64/ARM systems; inspect `kill -l` for the local mapping. STOP/CONT numbers differ on some architectures.

| Signal | Common number | Default action | Appropriate interpretation and caution |
|---|---:|---|---|
| `SIGTERM` | 15 | Terminate | Conventional shutdown request. May be handled or ignored; does not guarantee saved output. Primary live signal here. |
| `SIGINT` | 2 | Terminate | Interactive interruption, often generated by Ctrl+C for the foreground process group when terminal settings enable it. Application may implement a handler. |
| `SIGHUP` | 1 | Terminate | Terminal/session-related notification; some daemons implement configuration reload. Never presume reload support. |
| `SIGSTOP` | 19 | Stop | Uncatchable suspension; retains memory, descriptors and possibly locks. Not cleanup. |
| `SIGCONT` | 18 | Continue | Resumes stopped execution; may also invoke a handler if configured. Not a health check. |
| `SIGKILL` | 9 | Terminate | Uncatchable forced termination; no application handler or graceful checkpoint. Last-resort authorized escalation, not a lab action. |

`SIGTSTP` (often Ctrl+Z in a configured terminal) is a catchable job-control stop; it is not identical to STOP. `SIGCHLD` helps notify a parent of child state changes. Its delivery alone is not the same as reaping a child. Signal 0 is a special probe, not a normal signal notification.

### Worked comparison (ILLUSTRATIVE)

A batch task has written 3 out of 5 output chunks. If the application handles TERM, it could finish its current chunk, publish a checkpoint and close resources. If it has no handler, TERM's default action terminates it and the partial output may remain. KILL prevents an application-level handler from running. The kernel normally releases process-owned resources on exit, but does not complete the business transaction, repair partially written data or guarantee termination of all descendants. Neither TERM nor KILL is a substitute for application correctness checks.

## 4. Process identity, ownership and permission

`pgrep` identifies candidates; `ps` provides a snapshot; neither proves the process will still be the same when the next command executes. A numeric PID is meaningful in its PID namespace and can be reused after exit. A common executable name is not an identity.

Before any mutation, establish the scope: environment, PID namespace, exact PID, expected parent, real/effective UID, name and start context, workload ownership and explicit authorization. For the exercises, use a newly created direct child, capture `$!` immediately and never use a PID copied from unrelated output. Verify fresh identity immediately before sending. `ps -p "$p" -o pid,ppid,ruid,euid,stat,lstart,comm` prints selected fields, not all command arguments. `lstart` is human-readable and coarse; it is not a race-free unique identifier. Later procfs lessons extend identity checks. A pidfd is a Linux process reference that can avoid the classic PID-reuse problem when correctly obtained and used; production supervisors should use appropriate stable lifecycle APIs. A preview and a later numeric-PID signal are still two operations with a race window.

Linux's `kill(2)` permission check generally allows a sender whose real or effective UID matches the recipient's real or saved set-user-ID, or a sender with the appropriate `CAP_KILL` capability in the target's user namespace. CONT also has a same-session permission rule. Security policy and namespace boundaries can further constrain access. Ownership checks in this lesson deliberately require matching real and effective UIDs of a normal child; they are stricter than the kernel's complete rule. Never elevate to bypass a failed check. Technical permission is not operational permission.

### PID versus process group

```text
private shell (PID P, job table)
   |-- owned child (PID A)        <- exact target
   |-- other child (PID B)        <- not a target

process groups and sessions can span multiple related processes;
parent-child ancestry and process-group membership are different.
```

A positive PID addresses one process (not a recursive subtree). At syscall level, PID 0, -1 and other negative values have broad group or system-wide meanings. Do not use any of those values, PID 1, job-group signaling, shell-wide patterns or arbitrary PIDs in these labs. A job specification such as `%1` is shell-local and may represent a pipeline, not a single child. The exercises use only the positive PID of a deliberately launched child and never signal a group. Stopping a parent does not guarantee its children stop.

## 5. `pgrep`: discover candidates safely

The procps-ng utility reads visible process information and applies selection criteria. It is a discovery operation, not a signal operation. The pattern is an extended regular expression (ERE), not a shell filename glob. Quote it so the shell does not expand it. Normally matching uses the process name, which on Linux is limited to the first 15 characters in the relevant procfs name field. `-f` selects the full command line instead, potentially matching wrappers, arguments and sensitive data.

| Option | Purpose | Caveat |
|---|---|---|
| `-P parent-pid` | Restrict to listed parent PID(s) | Direct children, not recursive descendants. |
| `-x pattern` | Require entire name to match ERE | Regex metacharacters still apply. `sleep` is literal in this exercise. |
| `-u uid` | Effective UID selector | Does not establish authorization or exact process identity. |
| `-U uid` | Real UID selector | Distinct from effective UID. |
| `-l` | Show PID and name | More data than needed for numeric comparison. |
| `-c` | Count candidates | Zero matches still yields status 1. |
| `-f` | Match full command line | Can match unintended processes; not used live here. |
| `-n`, `-o` | Newest/oldest candidate | Age alone is not identity; equal start ticks can be ambiguous. |

Different selection criteria combine conjunctively; comma-separated values within a selector can represent alternatives. The `pgrep` process does not list itself, but that does not rule out an ancestor or wrapper match. Newer options may be absent in installed versions.

The main exercise uses `pgrep -P "$$" -x sleep` in a dedicated shell containing only its own finite `sleep` child. It confirms exactly one matching PID and compares the entire output with the captured PID. Never pipe discovery output directly into a termination command.

### Exit status (procps-ng)

| Status | `pgrep` | `pkill` |
|---:|---|---|
| 0 | At least one match | At least one match successfully signaled; not necessarily all. |
| 1 | No matches | No match or no successful signal. |
| 2 | Command syntax error | Command syntax error. |
| 3 | Fatal error | Fatal error. |

A no-match result is useful evidence about the visible selection at that instant, not proof the workload never existed. Capture status before executing another command. Avoid suppressing all errors as if they meant no matches.

### Worked example (SIMULATED)

In a private fixture, candidate A has name `sleep`, parent 500 and UID 1000. Candidate B has the same name but parent 600. Candidate C has parent 500 but name `sleep-helper`. Under `-P 500 -x sleep`, only A matches. If another child of 500 is also named `sleep`, both match; the operation is now ambiguous. Do not send a signal until the intended identity is uniquely established. PIDs here are fictional and must never be used as targets.

## 6. `kill`: request an exact process action

In Bash, `kill` is normally a builtin; other Linux environments may also provide an external implementation. Use `type -a kill`, `help kill` and the appropriate local manual to distinguish them. The name is historical: it can request nonterminating actions as well as termination.

| Syntax (explanatory, not standalone commands to run) | Meaning |
|---|---|
| `kill -l` | List local signal names/numbers; no target is changed. |
| `kill -TERM "$p"` | Send TERM to the verified positive child PID. |
| `kill -0 "$p"` | Perform existence/permission checks without delivering a signal. |
| `kill -s TERM "$p"` | Alternate symbolic form for supported implementations. |

`p` must come from the exercise's own `$!` and be freshly verified; an undefined variable, arbitrary PID or group is not an allowed operand. No live STOP, CONT, HUP, INT or KILL demonstration is required. Without a specified signal, `kill` normally defaults to TERM. Prefer explicit symbolic names.

At syscall level, failures can include invalid signal (`EINVAL`), permission denial (`EPERM`) or no corresponding target (`ESRCH`). The shell command reports nonzero on failure; do not assume the numeric shell status equals the kernel errno. A successful `kill -0` can include a zombie and says nothing about responsiveness. A failed probe can reflect permissions or disappearance; it is not a general service-health test.

The expected positive-PID TERM success is a successful request. A separately captured `wait` result and evidence of application output determine what actually happened. A PID-specific signal is not a recursive child-tree cleanup procedure.

## 7. `pkill`: pattern-based signal delivery (paper-only)

`pkill` uses process matching criteria and sends the requested signal to each selected process, with TERM as the usual default. This combines discovery and mutation in one command. The difference from `pgrep` is operationally significant.

```text
DOCUMENTED SYNTAX ONLY — NOT AN EXERCISE TO EXECUTE:
  pkill -TERM -P <verified-private-shell-pid> -x sleep
```

The angle-bracket expression is a placeholder, not shell redirection syntax to paste. In this lesson do not run `pkill` against any actual process, even your fixture. Instead describe its predicted selection, compare with the read-only `pgrep` preview and use an exact child PID for real TERM. A `pgrep` preview is not an atomic guarantee about `pkill`'s later match set. Some modern procps-ng builds attempt pidfd-based delivery, but that does not make pattern selection authorized, correct or immutable.

An unscoped pattern such as a common interpreter name may match multiple unrelated jobs. A full-command-line regex can match a wrapper or any invocation containing the pattern. Broad name-based signaling, signaling from a copied list, selecting the newest process without verifying context, and forcing termination of all matching jobs are prohibited. A success status for `pkill` is not evidence that every match received the signal or that any exited. Even its match count is not necessarily a delivery count.

## 8. Graceful termination and verification workflow

Graceful termination is an application-level shutdown contract, not a property automatically provided by TERM. A well-designed service may stop accepting new work, drain in-flight requests, checkpoint or flush durable output, close connections and exit. A batch task may instead complete a bounded unit and store a restart position. The exact policy must be documented and tested. A shutdown handler may itself fail, be delayed, or encounter blocked I/O.

```text
authorize and identify
        |
preserve baseline, data and restart path
        |
request application-native shutdown or TERM
        |
observe progress during approved grace period
        |
   exit confirmed? ---- no ---> re-check identity/state/logs
        |                         |
       yes                  escalation to owner;
        |                   do not repeatedly signal
  wait/reap if own child           |
        |                   authorized plan only
verify artifacts, descendants, service/function and regressions
```

### 8.1 Before action

1. Confirm workload owner and environment; note expected process identity and any descendants.
2. Inspect state, recent progress, relevant sanitized logs and data-output contract. Is termination actually necessary?
3. Determine application-native stop/checkpoint protocol and permitted grace period. Record recovery requirements and current state. Do not invent a universal timeout.
4. For a real managed service, use its approved lifecycle mechanism and runbook, not ad hoc PID signaling. Supervisors can restart processes or manage a process group/cgroup; service-specific diagnosis belongs to lesson 41.

### 8.2 After request

For an owned direct child, use the parent shell's `wait` to collect its status. Bash normally reports a fatal signal as `128 + signal_number`. A process can also explicitly return that number, so status by itself is not unique proof of a signal cause. In Bash a trapped signal can interrupt a `wait`, so distinguish a wait interruption from a collected child exit when writing real supervisors. These exercises use a fresh noninteractive Bash with no custom parent signal traps and job control disabled.

| Example (CALCULATED/ILLUSTRATIVE) | Expected interpretation |
|---|---|
| TERM is 15: `128 + 15 = 143` | Typical Bash status if the child actually terminates by TERM. |
| INT is 2: `128 + 2 = 130` | Typical status of an INT-terminated command. |
| KILL is 9: `128 + 9 = 137` | Typical status of a KILL-terminated command; not proof of OOM. |
| Handler completes and explicitly exits 0 | Status 0 does not prove checkpoint correctness. |
| `wait` status 127 for unknown child | No valid child status; do not infer exit success. |

Collect the send status immediately, then collect `wait` status separately. Check for remaining owned children, compare output invariants, verify cleanup and record uncertainties. A missing PID in a later snapshot supports absence in that namespace at that time; a re-used PID is a different instance. Never signal that number again after collecting the original child's status.

### 8.3 Escalation and recovery

If the documented grace period expires, do not assume that stronger or repeated signals are the solution. Check state, identity, permission, application logs and supervisor state. A zombie needs reaping by its parent; a D-state process may need an owner investigation of a kernel or I/O dependency. A stopped process retains resources; blindly continuing it could resume unsafe work.

Only an authorized operator following an explicit change plan should consider forced termination after assessing in-flight work, recovery and data integrity. KILL cannot execute a cleanup handler and is not guaranteed to make a task in an uninterruptible wait disappear immediately. There is no live forced-termination command in this lesson. If the fixture does not finish naturally or behave as predicted, stop experimentation, preserve the evidence and escalate to the lab owner. Never reboot, change security policy, or signal another process to compensate.

## 9. Lab admission and practical method

Use a disposable local Linux VM (preferred) or an explicitly admitted isolated non-root environment with Bash and procps-ng, a private writable lab root and no other user's workloads. No cloud spending or GPU is needed. Native Linux/WSL/container support is conditional on authorization and PID visibility. Do not use a shared service host, the main personal shell, a privileged shell, or any production account. Obtain permission from the lab owner first. Use a dedicated lab shell, trusted distribution utilities and the module 00 safe-command contract. Check the local `pgrep --version`, `ps --version`, `bash --version`, `type -a kill` and `help wait`. If utilities are absent, do not install as root or change `/proc` restrictions merely to finish the lesson.

Both exercises use finite sleeping fixtures, sequentially, with no CPU stress, network traffic, hardware change, service mutation or sensitive payload. Exercise A starts one sleep child for 8 seconds; B starts one worker with at most one short sleep subprocess at a time, maximum nominal waiting duration 6 seconds. Run each once initially; a second run is permitted only after cleanup and admission review. Files for B are tiny (< 1 KiB payload, a few KiB of filesystem allocation); use a fresh private directory with at least 64 MiB writable free space and available inodes, adequate memory headroom and owner-approved resource limits. Stop if there is unexpected pressure, access failure, lost responsiveness, unknown PID, ambiguous match, identity change or data disclosure. Durations are nominal, not hard guarantees under scheduling or I/O failure. Never force a cleanup signal after an uncertain identity check.

### Evidence labels

OBSERVED requires actual execution, timestamps, environment, command, status and scoped output; DOCUMENTED is behavior from manuals; ILLUSTRATIVE is explanatory; SIMULATED is constructed evidence; CALCULATED is arithmetic; HYPOTHESIS requires testing; VERIFIED FINDING requires corroboration; PENDING / BLOCKED means unavailable or not executed. Every output below is expected or illustrative until you execute it. Preserve evidence privately, redact real IDs/names/paths from public reports, never collect other users' process arguments or environment variables.

## 10. Guided exercise A — discover, signal and reap a finite child

Save this block as `exercise-a.sh` in the admitted lab root and run `bash exercise-a.sh` in a dedicated ordinary-user shell. Do not source it into your shell. It asks for admission confirmation, but typing the word does not grant authorization. Read the full script and predict outcomes first. The script uses no `set -e` so expected nonzero statuses can be recorded explicitly. It assumes a standard, unmodified Bash execution environment and trusted procps utilities. The parent has no custom signal traps. On an ambiguous selection or failure, it does not send a signal and waits for the finite child to finish.

```bash
#!/usr/bin/env bash
set +e
set +m
if [[ $EUID -eq 0 ]]; then printf 'Refusing root\n' >&2; exit 1; fi
read -r -p 'Admitted private non-root lab? Type YES: ' admitted
[[ $admitted == YES ]] || { printf 'Admission declined\n' >&2; exit 1; }
for cmd in ps pgrep sleep id date; do
    command -v "$cmd" >/dev/null || { printf 'Missing %s\n' "$cmd" >&2; exit 1; }
done
uid=$(id -u) || exit 1
ruid=$(id -ru) || exit 1
[[ $uid == "$ruid" ]] || exit 1
printf 'Start UTC: '; date -u +%FT%TZ
sleep 8 &
p=$!
# Wait briefly for the newly launched child to exec sleep; bounded attempts.
matches=''; discovery=1
for ((i=0; i<5; i++)); do
    matches=$(pgrep -P "$$" -x sleep); discovery=$?
    [[ $discovery -eq 1 ]] || break
    sleep 0.1
 done
printf 'pgrep_status=%s\n' "$discovery"
# Read exactly one row and compare with our known child, not other matches.
row=$(ps -p "$p" -o pid=,ppid=,ruid=,euid=,stat=,comm=); observed=$?
read -r pid parent real effective state name extra <<< "$row"
printf 'candidate=%s\n' "$row"
if [[ $p =~ ^[1-9][0-9]*$ && $p != 1 && $discovery -eq 0 &&
      $matches == "$p" && $observed -eq 0 && $pid == "$p" &&
      $parent == "$$" && $real == "$uid" && $effective == "$uid" &&
      $name == sleep && -z $extra && $state == [RS]* ]]; then
    ps -p "$p" -o pid,ppid,ruid,euid,stat,lstart,comm
    # Recheck selection immediately before the request (still not atomic).
    fresh=$(ps -p "$p" -o pid=,ppid=,ruid=,euid=,stat=,comm=); fresh_rc=$?
    read -r fpid fparent freal feffective fstate fname fextra <<< "$fresh"
    if [[ $fresh_rc -eq 0 && $fpid == "$p" && $fparent == "$$" &&
          $freal == "$uid" && $feffective == "$uid" && $fname == sleep &&
          -z $fextra && $fstate == [RS]* ]]; then
        kill -0 "$p"; probe=$?
        printf 'probe_status=%s\n' "$probe"
        if [[ $probe -eq 0 ]]; then
            kill -TERM "$p"; sent=$?
        else sent=NOT_SENT; fi
    else sent=NOT_SENT; fi
else
    sent=NOT_SENT
fi
printf 'send_status=%s\n' "$sent"
wait "$p"; child_status=$?
printf 'wait_status=%s\n' "$child_status"
# No further signals to p, even if it appears again.
ps -p "$p" -o pid,ppid,stat,comm; after=$?
printf 'post_ps_status=%s\n' "$after"
printf 'End UTC: '; date -u +%FT%TZ
if [[ $sent == 0 && $child_status -eq 143 && $after -eq 1 ]]; then
    printf 'Expected lifecycle evidence collected\n'; exit 0
fi
printf 'Unexpected result; inspect evidence, do not retry blindly\n' >&2
exit 2
```

### Walkthrough and interpretation

- `$!` is the PID of the just-launched asynchronous command. `$$` is the PID of this dedicated parent Bash. The loop handles initial exec timing without unbounded polling; `pgrep` itself does not signal. A failed or multi-line match is a veto.
- `ps -p` limits selection to that PID and emits identity fields. `read` splits whitespace for this fixed-name fixture. `R`/`S` are the expected states, with optional modifiers. A start-time observation adds context, not a race-free guarantee. Exact-child supervision and immediate rechecks reduce the race; a process can still exit and its PID be reused between checks and delivery. In non-isolated/shared environments this script is not an appropriate general-purpose killer.
- `kill -0` verifies a probe, then TERM requests termination. No other signal or target is used. `wait` collects the child's status even if it already exited; Bash may emit a separate diagnostic on stderr. A status of 143 is expected for this ordinary sleep on the selected Linux platforms. If it exits naturally first or a handler differs, the script reports a nonpassing outcome rather than forcing a new signal.
- The final `ps` is a separate scoped observation. A status of 1 is expected when no matching process is shown in procps-ng. Nonzero is not universally an absence proof: check stderr for errors and inspect context. If a row appears after `wait`, it could represent a reused PID; do not signal it.
- A finite child can finish naturally if an identity check fails. In a genuinely abnormal stall, `wait` may remain blocked. Stop the exercise through the lab owner's approved recovery path, not indiscriminate killing. Do not repeatedly execute the exercise if unexpected behavior occurs.

Expected result (ILLUSTRATIVE, sanitized identifiers):

```text
pgrep_status=0
candidate=<child> <parent> <uid> <uid> S sleep
probe_status=0
send_status=0
wait_status=143
post_ps_status=1
Expected lifecycle evidence collected
```

Record actual values and UTC timestamps in your private evidence table. If you see `send_status=NOT_SENT`, a no-match discovery, or natural exit status 0, explain what was observed rather than marking the intended TERM demonstration passed. `wait_status=143` plus known signal request is strong scoped evidence in this synthetic fixture; it does not prove checkpoint or service recovery.

## 11. Guided exercise B — verify an application-managed shutdown

In exercise A the default TERM action stopped `sleep`. Now a small Bash worker demonstrates a different disposition: its TERM trap publishes a synthetic checkpoint and returns success. This is a teaching proxy, not a real ML checkpoint, transaction protocol or crash-durable storage implementation.

Save as `exercise-b.sh` in the admitted lab root. Run in a fresh ordinary-user Bash only after checking the free-space, inode and resource admission conditions. The worker performs no external I/O beyond tiny private local files and finite sleeps. The parent uses the same captured-child and credential checks as before, plus a readiness marker indicating that the trap has been installed. On failure it does not force termination; the worker has a natural end path.

```bash
#!/usr/bin/env bash
set +e
set +m
if [[ $EUID -eq 0 ]]; then printf 'Refusing root\n' >&2; exit 1; fi
read -r -p 'Admitted private non-root lab? Type YES: ' admitted
[[ $admitted == YES ]] || { printf 'Admission declined\n' >&2; exit 1; }
for cmd in ps sleep id date mktemp mv cat; do
    command -v "$cmd" >/dev/null || exit 1
done
uid=$(id -u) || exit 1
ruid=$(id -ru) || exit 1
[[ $uid == "$ruid" ]] || exit 1
umask 077
lab=$(mktemp -d "$PWD/signal05.XXXXXXXX") || exit 1
cd -- "$lab" || exit 1
printf 'Private workspace: %s\n' "$(pwd -P)"
printf 'Start UTC: '; date -u +%FT%TZ
worker() {
    # Install TERM handler before publishing readiness.
    trap 'mv -- partial.txt checkpoint.txt &&
          printf "TERM handled\n" > shutdown.txt && exit 0; exit 2' TERM
    printf 'completed_chunks=3\n' > partial.txt || exit 2
    printf 'ready\n' > ready.txt || exit 2
    for ((j=0; j<30; j++)); do sleep 0.2 || exit 2; done
    # Unexpected for the guided demonstration; finite normal end.
    exit 3
}
worker &
p=$!
for ((i=0; i<10; i++)); do
    [[ -f ready.txt ]] && break
    sleep 0.1
 done
row=$(ps -p "$p" -o pid=,ppid=,ruid=,euid=,stat=,comm=); observed=$?
read -r pid parent real effective state name extra <<< "$row"
if [[ $p =~ ^[1-9][0-9]*$ && $p != 1 && -f ready.txt &&
      $observed -eq 0 && $pid == "$p" && $parent == "$$" &&
      $real == "$uid" && $effective == "$uid" && $name == bash &&
      -z $extra && $state == [RS]* ]]; then
    kill -TERM "$p"; sent=$?
else sent=NOT_SENT; fi
printf 'send_status=%s\n' "$sent"
wait "$p"; child_status=$?
printf 'wait_status=%s\n' "$child_status"
ps -p "$p" -o pid,ppid,stat,comm; after=$?
printf 'post_ps_status=%s\n' "$after"
# Inspect only the known synthetic output; no further signals.
checkpoint=UNAVAILABLE; shutdown=UNAVAILABLE
[[ -f checkpoint.txt ]] && checkpoint=$(cat -- checkpoint.txt)
[[ -f shutdown.txt ]] && shutdown=$(cat -- shutdown.txt)
printf 'checkpoint=%s\nshutdown=%s\n' "$checkpoint" "$shutdown"
printf 'End UTC: '; date -u +%FT%TZ
if [[ $sent == 0 && $child_status -eq 0 && $after -eq 1 &&
      $checkpoint == 'completed_chunks=3' && $shutdown == 'TERM handled' &&
      ! -e partial.txt ]]; then
    printf 'Expected shutdown and output contract verified\n'; exit 0
fi
printf 'Unexpected outcome; retain evidence and inspect\n' >&2
exit 2
```

### What the worker demonstrates

The background function runs in a Bash subshell, so `$!` identifies that worker, not its temporary sleep subprocess. The parent verifies it is a direct child named `bash`. This name check is intentionally tied to the specified Bash environment; if the implementation uses another name, stop rather than remove the check. The trap is installed before `ready.txt` is written. The worker is not performing valuable work, and the initial file contains only synthetic progress. `mv` publishes the checkpoint name within the same private directory; the marker is written afterward. The `&&` chain checks that both operations succeed before exiting 0. A real checkpoint needs additional integrity and durability guarantees, such as application-specific validation, atomic publication and storage synchronization as appropriate; this exercise makes no crash-safety claim.

Bash may defer the trap until its current short external sleep completes. The 30-iteration loop is a bounded fallback, not a hard deadline. After the worker exits, the parent checks both the exit status and artifact content. It does not use `kill` to terminate any subprocess. A worker's `wait` status normally refers to the worker, not arbitrary grandchildren; the sequential short sleeps and handler deferral avoid a persistent descendant in this fixture. Do not generalize this to arbitrary process trees.

Expected output (ILLUSTRATIVE):

```text
send_status=0
wait_status=0
post_ps_status=1
checkpoint=completed_chunks=3
shutdown=TERM handled
Expected shutdown and output contract verified
```

Verify the actual `checkpoint.txt` contains exactly one expected record (including a final newline) using an independent content check, for example compare with `printf 'completed_chunks=3\n'` through `cmp` if available. A shell command substitution removes trailing newlines, so the script's text check alone is not a byte-for-byte comparison. Independently check the marker, absence of `partial.txt` and the worker's completed wait. If any check fails, do not mark recovery verified. A handler returning 0 is necessary for this teaching contract but not sufficient.

### Cleanup, evidence and recovery

Keep the report and synthetic artifacts privately until reviewed. The scripts run in separate shell processes and do not change the caller's working directory. For exercise B, use the printed, newly created absolute workspace path, verify its identity and inspect its contents before cleanup. Remove only the individually known files you created (`ready.txt`, `checkpoint.txt`, `shutdown.txt`, or `partial.txt` if the failed case left it), and only after preserving necessary evidence. Then use `rmdir` on that empty verified directory if desired. Do not use recursive deletion or an unverified environment variable as a deletion operand. If the script was interrupted, do not reuse recorded PIDs to clean up; allow the finite fixtures to finish, consult the lab owner if unexpected activity persists, and mark the experiment incomplete. Never terminate unrelated children or services. There is no real configuration to roll back; recovery consists of terminating the owned synthetic worker, validating outputs and releasing the private fixture resources.

### Compare the two exercises

| Property | Exercise A | Exercise B |
|---|---|---|
| Selected target | Exact owned `sleep` | Exact owned Bash worker |
| Signal | TERM | TERM |
| Disposition | Default termination (expected) | Registered handler |
| Expected child status | 143 | 0 |
| Required evidence | Send result, wait, scoped absence | Same plus checkpoint/marker and no partial file |
| Important limitation | No application cleanup contract | Demonstration only, not durable production recovery |

## 12. Diagnostic case studies (SIMULATED)

### Case A — multiple matching workers

`pgrep` returns two PIDs with the same name under the same parent. Only one is associated with the failed batch. Hypothesis: two independent tasks share a program name. Next observation: correlate owned job records, exact parent relation, start context and application identifiers. Decision: no pattern-based signal; ambiguous identity is a veto. A correct selection is necessary even when the owner is the same.

### Case B — TERM succeeded but the job remains visible

The send status is 0; two subsequent snapshots still show a living process. Possible explanations: handler is flushing output, signal is blocked or ignored, task is delayed by kernel wait, or supervisor launched a replacement. Compare identity and timestamps, logs, documented grace period and state. If D persists, defer detailed blocked-I/O diagnosis to lesson 37. Do not immediately retry TERM or escalate to KILL. A single observation cannot distinguish these hypotheses.

### Case C — exited child in Z state

A child is shown as Z. The child has already exited; its parent has not collected the termination record. Sending another termination signal is not a reaping strategy. Investigate the parent and its approved wait/supervision behavior; no parent restart or signal without authorization. Lesson 38 extends this diagnosis.

### Case D — terminated training job with status 137

The job ended with status 137. This is consistent with the conventional shell encoding of SIGKILL, but a program can also return that value. OOM, explicit operator action, scheduler action or a wrapper are hypotheses, not proven causes. Use authorized service/job records and cgroup/kernel evidence from later lessons 24 and 35. Before restarting, validate the most recent checkpoint and ensure no duplicate workers own the output path. No GPU operation is required here.

### Case E — service restarts after a successful stop

The old PID exits and a new PID appears. A supervisor may implement restart policy. The observed old-process exit is not proof that the service is stopped or recovered. Examine the authorized service lifecycle and application readiness, not merely PID absence. Follow the runbook and owner change approval; lesson 41 covers systemd correlation.

## 13. Evidence and verification worksheet

Complete one record per attempt. Keep identities private and use consistent aliases when sharing. Use UTC timestamps for correlation, not for precise elapsed duration; use an appropriate monotonic timing source if measuring shutdown latency in later work. No universal grace period is defined here.

| Field | Required entry |
|---|---|
| Evidence classification | OBSERVED, SIMULATED, DOCUMENTED, CALCULATED, or PENDING / BLOCKED |
| Admission | Environment, owner authorization, ordinary UID, private workspace, scope |
| Tool context | Bash and procps version, local signal mapping, namespace limitations |
| Target identity | Captured child PID alias, PPID alias, real/effective UID matching, name, state, timestamp/start context |
| Discovery | Exact selection, candidate count, command and exit status; ambiguous/no-match outcome |
| Action | Explicit signal, authorization, probe (if used), send timestamp and status |
| Lifecycle | `wait` status, later scoped `ps`, child/descendant limitations |
| Artifact contract | Expected content, actual content check, absence of partial output, cleanup |
| Diagnosis | Observations, hypothesis, competing explanations, verified findings, uncertainty |
| Recovery | Remaining fixture resources, safe cleanup and escalation status |

For real remediation, baseline and post-change functional, performance and regression checks must be appropriate to the service. A lab with a sleeping fixture cannot demonstrate service recovery or measurable performance improvement. To calculate an illustrative shutdown duration, suppose a monotonic clock reads 12.250 seconds at request and 12.900 seconds at confirmed exit: difference = 0.650 s = 650 ms. This measures request-to-observed-exit in that defined scope, not handler runtime alone, and is not a measured lab result. A clock wall-time adjustment could distort a similar subtraction of UTC timestamps.

## 14. Compatibility, applications and trade-offs

| Environment | Considerations |
|---|---|
| Native Linux | Normal PID and signal interfaces; actual ownership and local security policies still apply. Use admitted private lab only. |
| Linux VM | Guest PID namespace and guest resources; preferred disposable practice environment. |
| WSL | Linux shell and process semantics depend on environment; Windows processes and terminal integration differ. Do not signal host processes or assume Ctrl+C behaves identically everywhere. |
| Container | PID namespaces, `/proc` visibility and namespace-init special rules affect observations. Never target PID 1 or host workloads; orchestrator lifecycle comes later. |
| BusyBox/minimal image | `pgrep`/`pkill` options or exit behavior can differ; procps-ng syntax is not universal. Use documented fixture analysis if required options are unavailable. |
| Remote/shared/cloud server | SSH loss does not prove process exit. Authorization, correct identity and approved lifecycle mechanisms are mandatory. No shared-host live lab. |

Industry applications: software engineering (cancel an owned test runner); data engineering (stop an authorized ETL attempt without losing committed data); DevOps/SRE and platform engineering (graceful service lifecycle and runbook evidence); MLOps/AI infrastructure (safe cancellation, checkpoint validation and eventual resource release); backend and distributed systems (request draining and supervised worker shutdown); GenAI/agentic services (bounded job cancellation without orphan work). These examples are architectural awareness, not instructions to operate production systems. In distributed workloads, stopping one local PID may leave remote tasks or outstanding work; follow the framework/supervisor's supported cancellation protocol. No paid API or model is required.

Graceful shutdown trades latency for data preservation and continuity. A longer grace period may permit flushing but delays capacity release; an overly short one can lose work. Forced termination can leave partial output and interrupt users. Monitoring and logging add some overhead, but minimal scoped lifecycle evidence is valuable. Pattern-based signaling is convenient yet riskier than a stable verified identity. Stronger supervision, stable process references and tested restart/checkpoint mechanisms add complexity but reduce race and operational risks. Optimize total recovery and correctness, not just the time until a PID disappears.

## 15. Common mistakes and corrections

| Mistake | Correction |
|---|---|
| `kill` always kills a process. | It sends or probes a signal; STOP/CONT are not termination. |
| `pgrep` returns exactly one PID. | It may return zero, one or many; inspect status and output. |
| `-x` means literal matching for every pattern. | It anchors the ERE to the full selected name; regex metacharacters retain meaning. |
| `pkill` success means every process stopped. | It can report partial signaling success and does not wait for exit. |
| Same UID or same name proves identity. | Establish exact child, parent, credentials, start context and authorization. |
| `kill -0` proves health. | It probes existence/permission, not progress or identity. |
| TERM guarantees saved data. | Only a tested application shutdown contract can support that claim. |
| Use KILL first because it is faster. | No application handler can run; recovery risk may exceed time saved. |
| Signal success proves process exit. | Verify separately with child status and scoped evidence. |
| Status 137 proves OOM. | It may encode SIGKILL, but cause needs corroboration. |
| Stop a zombie with a stronger signal. | It already exited; parent reaping is relevant. |
| Signal the parent to stop all children. | A positive-PID signal does not recursively target a tree. |
| Reuse the old PID after waiting. | Never assume the numeric PID still identifies the original child. |
| Root or sudo is necessary to fix a denied signal. | Stop at the authorization boundary; investigate or escalate. |

## 16. Independent exercises

Attempt independently before requesting feedback. Do not use actual PIDs from these fictional scenarios or broaden the live scope.

1. Explain the sequence from signal generation to delivery and the difference between disposition, mask and pending state. Explain why repeated standard signals need not correspond to repeated handler calls.
2. Construct a fictional process tree containing two same-name workers and one helper with a similar name. Predict `pgrep` results using exact name and parent selectors, including zero and ambiguous results. Describe the risks of `-f` and a regex metacharacter.
3. Compare TERM, INT, HUP, STOP, CONT and KILL for a simulated workload. State their default actions, which cannot be caught, and why documented application behavior matters. Do not execute them.
4. Calculate Bash's conventional status for signal 15 and signal 2; explain why status 137 does not establish OOM. In a simulated shutdown, monotonic observations are 100.125 s and 101.875 s; compute duration in ms and state the measurement boundary.
5. Repeat exercise A once in a fresh admitted lab, independently predicting and recording all outcomes before execution. Explain how you know the child was yours and how you handle a no-match or multi-match situation. Do not change signal, duration, privileges or target scope. If unavailable, use labeled simulated evidence and mark live gate pending.
6. Review exercise B's expected output contract without copying the worked interpretation. Propose an independent byte-level content check and explain why `wait` status 0 alone is insufficient. If admitted, perform the exercise once and verify all artifacts, then clean up exactly the known private files. Do not change the worker to use real application data or a service.
7. A simulated job remains D after TERM while its checkpoint stops progressing. Form two competing hypotheses, select safe corroborating observations and describe a bounded escalation plan. Explain why neither KILL nor a reboot is an automatic next action.
8. Design a cancellation runbook for a fictional training or inference service: define identity, authorization, grace period source, output validation, child/remote task verification, rollback and escalation. No actual service modification is required. Distinguish mitigation from verified resolution.

No complete independent answers are included. Submit your reasoning and scoped evidence for review. Where live checks are blocked, analysis may demonstrate conceptual understanding but must not be reported as practical completion.

## 17. Mastery gates and downstream dependencies

| Gate | Required evidence |
|---|---|
| Signal fundamentals | Explain generation, pending, mask, disposition and essential signals without confusing stop with exit. |
| Discovery | Explain exact name/parent selectors, ERE behavior, output count, statuses and pattern-based mutation risk. |
| Target safety | Show captured owned child, fresh identity checks, explicit authorization and rejection of ambiguous targets. |
| Live request and exit | TERM sent to only the admitted child, separate send/wait statuses, independent scoped post-check, no unrelated changes. |
| Application shutdown | Explain default versus handler behavior; validate the synthetic output contract independently or mark live verification pending. |
| Diagnostic reasoning | Distinguish delivery, exit, reaping, recovery and health; defend safe escalation for a D-state or zombie case. |
| Evidence integrity | Labeled observations, timestamps, tool/environment context, privacy, bounded workload and cleanup. |

These qualitative formative criteria are proposed implementations of the roadmap, not an invented numerical curriculum score. Authorization and safe execution are veto gates. If they fail, stop live practice and revisit the Stage 1 admission policy. Do not advance based only on successful command execution. Learner mastery requires independent performance and explanation, and has not been established by the author creating this lesson.

**Key principle:** discover safely, verify the exact authorized target, request the least disruptive supported action, collect the original child's outcome, and validate the workload contract independently.

**Next lesson:** [06-top-htop-and-per-process-resource-observation.md](06-top-htop-and-per-process-resource-observation.md) — continuous monitoring of processes without unintended interactive actions. Later lessons 07 (scheduling), 19 (descriptors), 24 (cgroup limits), 35 (OOM), 37 (blocked I/O), 38 (stuck processes), 41 (services), and 46 (recovery) extend this foundation. Lab 03 reuses the exact-child signal and wait evidence. These are scheduled references, not claims that their learning files or mastery gates have been completed.
