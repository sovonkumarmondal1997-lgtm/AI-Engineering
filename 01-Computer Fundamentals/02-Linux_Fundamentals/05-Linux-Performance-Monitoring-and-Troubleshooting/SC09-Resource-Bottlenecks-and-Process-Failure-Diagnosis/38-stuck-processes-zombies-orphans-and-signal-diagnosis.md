# 38 — Stuck Processes, Zombies, Orphans and Signal Diagnosis

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `05-Linux-Performance-Monitoring-and-Troubleshooting/`  
**Subcategory:** `SC09-Resource-Bottlenecks-and-Process-Failure-Diagnosis/`  
**Scheduled file:** 38/66  
**Level:** Beginner → intermediate → advanced foundational Linux operations  
**Suggested study time (ESTIMATED):** 2–3 hours, excluding prerequisite remediation and live admission.

## 1. Purpose and measurable learning outcomes

A process can remain visible in Linux while making no useful progress. It might be correctly sleeping, waiting for a resource, stopped by job control, competing for CPU time, or already finished but awaiting collection of its exit status. These conditions have different mechanisms. A generic instruction to terminate the process is therefore not an engineering diagnosis. It can destroy work, leave partial output, interrupt unrelated children, and hide evidence without fixing the underlying failure.

This lesson integrates the process inspection, signal handling and blocked-I/O lessons to teach **lifecycle-aware diagnosis**. You will learn to determine whether a process is still executing, what it is waiting for, who owns its lifecycle, and what action can be justified by the evidence. Your goal is not to memorize a list of state letters: it is to distinguish legitimate waiting from a failure to progress and select a safe way to confirm recovery.

After completing the conceptual and applicable practical activities, you should independently be able to:

- Distinguish an unresponsive application from a runnable, sleeping, stopped, uninterruptible or terminated task.
- Trace the relationship between parent, child, thread, process group and supervising service without confusing those identities.
- Explain exit-status collection, `SIGCHLD`, zombie retention, orphan reparenting, namespace init and subreapers.
- Interpret `ps`, `pstree`, selected procfs fields, scoped resource measurements and authorized logs.
- Explain signal generation, pending signals, delivery, handling, process exit and reaping as separate events.
- Explain why signaling a zombie is not a reaping operation and why a fatal signal may not immediately remove a task from an uninterruptible wait.
- Form at least two competing hypotheses for an apparently stuck workload and select a discriminating test.
- Supervise a finite owned child, verify its identity, request termination only when appropriate, collect status and document cleanup.
- Propose scoped escalation and recovery verification without blindly killing processes or restarting a production host.

### 1.1 Prerequisites and entry gate

Reuse the following curriculum material rather than relearning it in full:

| Upstream reference | Required knowledge |
|---|---|
| Stage 0 `08-Operating-Systems-and-Process-Management/` | Process, thread, system call, scheduling, process exit and parent-child lifecycle. |
| Stage 0 `09-Operating-System-Memory-Management/` and `14-Computer-Security-Privacy-and-Reliability/` | Memory/resource failure awareness, authorization and evidence protection. |
| Stage 1 `01-Linux-Fundamentals-and-Command-Line/` | Bash quoting, `$!`, `$?`, job control, foreground/background, `wait`, command status. |
| Stage 1 `02-Linux-Filesystem-and-System-Administration/` | Ownership, service supervision, logs, cgroups and process limits. |
| Stage 1 `03-Linux-Text-and-Data-Processing/` | Safe filtering, timestamps, evidence records and validation. |
| Stage 1 `04-Linux-Networking-and-Remote-Server-Management/` | Network and remote service dependency awareness. |
| [04 — Process inspection](../SC02-Process-Inspection-Signals-and-Scheduling/04-ps-process-tree-pstree-and-process-states.md) and [05 — Signals](../SC02-Process-Inspection-Signals-and-Scheduling/05-pgrep-pkill-kill-signals-and-graceful-termination.md) | Exact process selection, states, TERM, signal permission and reaping. |
| [37 — High load, low CPU and blocked I/O](37-high-load-low-cpu-and-blocked-io-diagnosis.md) | Runnable versus blocked tasks, `wchan`, load, I/O, PSI and safe escalation. |

Use lessons 06, 09, 12, 20, 24–26 and 34–36 for monitoring, procfs, tracing, resource limits, logs and earlier incident classes. Prior file generation is not proof of mastery.

**Entry check (without notes):** What does `$!` identify? What does `wait` collect? How does a PID differ from a process group? What is the difference between `S` and `D`? Is ownership equivalent to permission to disrupt a business workload? Why can a PID number be reused? If you cannot answer these, review 04–05 and 37 before attempting live work. If a mandatory safety or live-lab admission gate remains unresolved, use the conceptual route only.

### 1.2 Scope and evidence contract

This file teaches foundational incident investigation. It does not teach writing signal handlers in C/Python, advanced concurrency/deadlock debugging, kernel driver repair, systemd unit authoring, container orchestration, PID-namespace creation, production incident command or forceful recovery. Those topics belong to later lessons and disciplines. Systemd failure diagnosis is lesson 41; full incident response and rollback are 45–46.

All fictional process identifiers, times, trace fragments and metrics below are **ILLUSTRATIVE** or **SIMULATED**. Never copy a fictional PID into a signal command. Learner-executed results qualify as **OBSERVED** only when a permitted command, timestamp, scope, tool version, exit status and actual evidence are recorded. **DOCUMENTED** describes an interface, **CALCULATED** describes arithmetic from stated inputs, **HYPOTHESIS** is a testable explanation, and **VERIFIED FINDING** requires corroboration and a discriminating test. Use **PENDING / BLOCKED** for missing data, permissions or live admission. A recording is **RECORDED** only if its source, time and environment are known. No live execution or learner mastery is assumed.

## 2. What does “stuck” mean?

### 2.1 A symptom, not a Linux state

Imagine an engineer has submitted a data-processing job. Its terminal has printed nothing for 30 seconds. Is it stuck? It could be working silently, sleeping between batches, waiting for storage, waiting for a remote dependency, unable to obtain CPU time, stopped by a terminal action, or waiting for another worker that has failed. The word *stuck* expresses the observer's expectation that progress should occur but has not been seen. It is not a kernel task state.

Start with a **progress contract**: define the task, valid output, expected update interval, deadline, normal variation and scope. A backup that reports every minute should not be judged by a one-second pause. An API worker normally sleeping while idle is healthy if requests are processed when they arrive. A process may consume substantial CPU and still make no useful progress, such as a busy retry loop. Conversely, a process using no CPU may be working normally through asynchronous dependencies.

```text
Input / request / batch
       |
       v
  application process ----> useful progress (records, batches, response)
       |
       +--> runnable: scheduler / CPU entitlement
       +--> waiting: timer, event, lock, child, socket, storage, device
       +--> stopped: job control / tracing
       +--> exited: termination status awaiting collection

A PID being visible does not establish that useful progress is occurring.
```

| Observation | Question to ask next |
|---|---|
| No new stdout | Is output buffered, or is the output interval exceeded? |
| No new completed units | What stage is incomplete? Is the denominator unchanged? |
| High CPU and no progress | Is this useful computation, contention, a spin loop or retries? |
| Low CPU and no progress | Is the task waiting normally, blocked, stopped or already exited? |
| Parent alive, worker absent | Was the worker reaped, restarted, moved to another namespace or never started? |
| PID remains after signal | Is this the same process? Is it still live, stopped, blocked or a zombie? |

### 2.2 Linux process-state interpretation

Use the first character of `STAT` (procps `ps`) to classify the task. Additional characters are attributes, not different lifecycle states. For example `Sl` represents a sleeping multithreaded process in a typical procps display. `+` may denote membership in the foreground process group. Verify definitions for your installed version.

| State | Meaning and mechanism | CPU/progress implications | Diagnostic caution |
|---|---|---|---|
| `R` | Executing or eligible to execute on a CPU. | May be running useful work or waiting for scheduler time. | One snapshot is not CPU utilization or a proof of contention. |
| `S` | Interruptible sleep, commonly waiting for an event or timer. | Typically not executing while asleep; resumes on an appropriate wakeup. | Expected for idle services, timers, socket waits and many synchronization operations. A signal can interrupt some waits, depending on disposition and syscall behavior. |
| `D` | Uninterruptible sleep as displayed by Linux; may include killable variants of waits. | Task awaits a kernel condition; CPU use may be low. | Not synonymous with physical disk failure. A fatal signal may take effect only when the task reaches a point at which it can exit. |
| `T` | Stopped, for example by job-control stop signals. | No normal user-space progress while stopped. | Verify intended stop, owner and safe resume policy. |
| `t` | Tracing stop in typical procps output. | May be controlled by a debugger/tracer. | Coordinate with owner; do not interfere. |
| `Z` | Exited task with retained termination information. | No ordinary application execution. | Reaping is required, not another termination request. |
| `I` | Idle kernel thread on supporting versions. | Kernel bookkeeping, not an ordinary user process. | Outside practical scope. |

A multithreaded process can contain simultaneously runnable and sleeping threads. A process-level state may represent the thread-group leader, not the states of every worker. If an authorized application appears stalled, inspect its own relevant threads; do not equate one leader's state with the entire program. Threads have individual TIDs and a shared process/thread-group identity (TGID). A process group supports job control and can contain several processes; a parent-child relationship is a different relationship. A process tree is not a list of every process that can receive the same signal.

The `D` case extends lesson 37: qualifying uninterruptible tasks can raise Linux load while busy CPU stays low. Some kernel waits are interruptible by fatal signals (`TASK_KILLABLE` awareness); a displayed `D` is not a guarantee that every signal is ineffective forever. A transient `D` can be entirely normal. Repeated snapshots, progress and related resource evidence determine whether it warrants escalation.

## 3. Lifecycle: creation, execution, exit and collection

### 3.1 Parent-child relationship

The kernel associates a task with identity and lifecycle metadata. A typical program creates a child via a process-creation interface. The child may replace its program image using `execve`; a successful exec does not create a new PID. The parent can continue independently, wait for its child, or exit first. The child can finish successfully, return an error, or terminate due to a signal. A program's exit is not the same as its exit status having been collected.

```text
Parent (P)
  | creates child (C)
  +-------------------------------------+
  |                                     v
  |                              C running / waiting
  |                                     |
  |                              C terminates
  |                                     |
  |                       execution resources released
  |                       termination record retained
  |                                     v
  |                                  C = Z
  | receives notification (when applicable)
  | wait / waitpid / waitid (consuming wait)
  +------------------------------------> reaped
                                         |
                                 PID record can be freed
```

Most resources used by the exiting process are released as it exits; shared objects may continue to exist if other references remain. A normal zombie retains limited kernel bookkeeping including status and accounting data, rather than its original user-space address space and open file set. The kernel needs that information so the parent can learn whether the operation succeeded or failed. A zombie may therefore be a short, normal intermediate state. It is the prolonged or growing retention, in context, that merits investigation.

### 3.2 Process reaping and status collection

A parent normally receives `SIGCHLD` when a child terminates, subject to signal configuration. It may also receive child stop/continue notifications. A parent can obtain child state changes through `wait()`, `waitpid()` and `waitid()`; a consuming wait on a terminated child reaps it. Not every invocation necessarily reaps: for instance a nonblocking wait may find no changed child, a stop report is not termination, and `waitid()` with `WNOWAIT` can leave status available for a later consuming wait.

| Interface | Conceptual role (no programming prerequisite) |
|---|---|
| `wait()` | Waits for an eligible child state change (normally termination). |
| `waitpid()` | Allows more specific child selection and options such as nonblocking `WNOHANG`. |
| `waitid()` | Supports explicit event selection and structured status information; optional nonconsuming observation. |
| Bash `wait "$p"` | Collects the shell-managed status of its child identified by the saved PID; shell job management may already have performed the kernel wait. |

The parent must handle all relevant children, not assume one notification means exactly one terminated child. Ordinary signals can coalesce. A supervisor typically drains available child statuses after notification, then continues supervision. Do not implement such a handler in this lesson. Explicitly setting `SIGCHLD` to `SIG_IGN`, or requesting `SA_NOCLDWAIT`, can change whether terminated children become zombies. The default disposition being described as ignore is not the same as explicitly setting `SIG_IGN` for this purpose. These behaviors are implementation- and configuration-sensitive; status retention is not always required by design.

**Important:** `wait` does not enable an arbitrary shell to reap another process's child. Your Bash shell can manage its own jobs, not a stranger's zombie. If you open a second terminal and type a PID into `wait`, it generally is not a child of that shell. Bash can also cache a child's exit status after it has already reaped the process, so invoking `wait` later can return a status even though no zombie was observed. Do not infer a long-lived zombie from the fact that you have not yet typed `wait` in an interactive shell.

For Bash, a normally terminated child can report exit status 0 or a nonzero application-defined value. A signal termination is commonly represented as `128 + signal_number`; Linux SIGTERM is signal 15, so Bash commonly reports 143. A program can deliberately exit 143, however, and shell-level status alone cannot distinguish all cases. The lower-level wait status distinguishes normal exit and signal termination. With job control enabled, Bash `wait` without `-f` can return on a status change such as a stop rather than termination. Supported Bash versions provide `wait -f` to wait specifically for termination; this lesson retains ordinary `wait` and requires an independent job-table check. If `wait` is interrupted, returns 127 for an unknown child, or reports another unexpected condition, preserve the result rather than claiming cleanup. A successful `kill` command and a successful or nonzero `wait` status answer different questions.

### 3.3 Zombie: exited child awaiting collection

A persistent zombie often means the process responsible for collecting child termination status has not done so. It is not necessarily an application bug: the parent might be temporarily busy, blocked, stopped, or configured to observe status without consuming it. The number of zombies, retention duration and the parent identity are more meaningful than the existence of one `Z` sample.

```text
supervisor PID 100
  +-- worker PID 101 [Z]  finished, status not consumed
  +-- worker PID 104 [S]  waiting normally
  +-- worker PID 105 [R]  running or runnable
```

A zombie occupies a PID/task-table record until reaped. Enough retained entries may impair creation of new tasks; investigate effective PID limits, cgroup task limits and ordinary live-task growth separately. Do not assume a single zombie exhausts memory or that increasing a PID limit cures a reaping defect. A zombie is not executing the code responsible for its former resource consumption. Its continued visibility may make a zero-signal probe succeed in some circumstances, but it cannot be made to exit a second time. Repeated TERM or KILL against the zombie is not a reaping operation.

**What should you investigate?** The parent's state and progress, whether it owns and supervises the relevant workers, the rate of child creation and exit, the status collection path, relevant failure logs and the workload's functional correctness. A persistent parent fault may require a code fix or an authorized recovery of the supervisor. Such a recovery could affect healthy siblings and descendants. Preserve evidence; do not terminate a parent merely because one child is a zombie.

### 3.4 Orphan: original parent has exited

An orphan is a child whose original immediate parent terminated while the child remained. Linux reassigns responsibility for the child to an appropriate adopting process. Depending on the ancestry and PID namespace, the adopter can be the nearest living designated child subreaper, or an appropriate namespace init process. A PID namespace makes PID numbers relative to the namespace. A process may have a different PID when inspected from outside its container. PPID can even be reported as 0 when the parent is outside the visible PID namespace. Do not infer the host PID from a container number.

```text
Before parent exit:                  After parent exit:
namespace init / subreaper          namespace init / subreaper
          |                                     |
    parent P (alive)                      child C (alive)
          |                                     |
       child C                          original parent gone
```

An adopted child can be healthy and performing intentional background work. Orphaning is not a task state; an orphan can be running, sleeping, stopped or subsequently become a zombie after exit. Conversely, an ordinary zombie can still have its original parent alive. The concepts describe different lifecycle dimensions. `PPID=1` alone does not establish historical orphaning; the process could have been launched by init directly, and namespace/subreaper adoption is not always PID 1. An original parent exit does not universally kill all its children. Session/job-control rules, parent-death signal settings and supervisor policies may cause additional effects, but do not assume them.

| Question | Zombie | Orphan |
|---|---|---|
| Is the process already exited? | Yes, for the terminated task whose status is retained. | Not implied; the child may still be alive. |
| What is the defining condition? | Status has not been consumed. | Original parent has exited; child is reparented. |
| Is it automatically a fault? | No; transient retention is normal. Persistent accumulation is a concern. | No; supervised or intentional background work can be valid. |
| What is the next investigation? | Parent/reaper lifecycle, retention and progress. | Adoption history, service ownership and desired lifecycle. |
| Is signaling a generic solution? | No. | No; only consider an authorized action for the actual live child. |

Container init awareness: if the namespace's init process terminates, Linux can terminate other processes in that namespace. PID 1 has special signal-handling restrictions. Never signal PID 1 or change namespace setup in this lesson. Later container/platform engineering covers supervisor design, init and termination semantics in detail.

## 4. Signal diagnosis: request, delivery, handling and outcome

### 4.1 The signal path

A signal is an asynchronous notification or a kernel-generated event associated with a process or thread. Signal semantics include which recipient is targeted, what its disposition is, whether a particular thread blocks the signal, when delivery is possible, and what action follows. Sending a signal is not a synchronous call that waits for the application to finish cleanup.

```text
Authorized sender -> identity + permission check -> generated signal
                            |
                     delivery possible?
                     /                 \
                pending                 delivered
                   |                       |
        unblocked/eligible later     default / handler / ignore
                                           |
                            continue / stop / exit / other action
                                           |
                              if exit: parent collects status
                                           |
                              functional and resource verification
```

Ordinary blockable signals may remain pending until delivery is permitted. A handler normally executes in user context when the kernel returns to suitable execution; some interrupted system calls return `EINTR`, others may be restarted depending on signal configuration and the interface. Kernel-generated synchronous signals have different conditions; do not generalize one signal path to every case. For multithreaded programs, a process-directed signal can be delivered to an eligible thread while masks are per-thread. A successful send only confirms the operation met the applicable conditions; it does not prove a handler ran, cleanup finished, output was committed, or the original cause was corrected.

### 4.2 Relevant signals and safe choices

| Signal | Typical default / behavior | Engineering implication |
|---|---|---|
| `SIGTERM` | Requests termination by default; can be caught, blocked or ignored. | Preferred request only when a stop is authorized. Application-specific cleanup is not guaranteed. |
| `SIGINT` | Often generated for foreground terminal interruption; default terminates. | Terminal Ctrl-C can target a process group. Do not press it indiscriminately against a shared job. |
| `SIGHUP` | Default terminates; applications may implement reload or other behavior. | Never assume it reloads configuration. Consult the exact service contract. |
| `SIGSTOP` | Stops; cannot be caught, blocked or ignored. | Not a graceful pause; locks/resources may remain held. Do not use in this lesson. |
| `SIGTSTP` | Terminal stop request, often from Ctrl-Z; can be handled. | Job-control state does not itself indicate malfunction. |
| `SIGCONT` | Resumes a stopped process, with signal-delivery details depending on configuration. | Resume only an intentionally stopped, verified owned job when authorized; no live stop/resume exercise required. |
| `SIGKILL` | Fatal; cannot be caught, blocked or ignored. | No application handler or graceful flush; not a universal fix or a deadline guarantee. Not used in the live exercise. |
| `SIGCHLD` | Child-state notification to parent. | Notification is not reaping; supervisor must implement appropriate status handling. |
| Signal `0` | No actual signal; existence/permission check. | A successful probe cannot establish identity, liveness, progress or exit-status collection. |

Review lesson 05 for full syntax and pattern selection. Positive PID operands select individual processes, while zero and negative operands can select groups or broader sets. Do not use broad patterns, `killall`, negative PIDs, PID 0, PID 1 or `kill -1` as troubleshooting shortcuts. Even a permission-successful operation may violate operational authorization. Use a supervisor-controlled job handle where possible. Numeric PID reuse can happen between inspection and signal delivery; a PID, owner, PPID and start time check reduces risk but is not atomic. A pidfd-aware supervisor can hold a stable reference to the intended process on supported Linux versions, avoiding common numeric-PID reuse races. No pidfd programming is required here.

### 4.3 Why a task can survive an apparent kill

Consider a worker waiting in a device driver for a completion. For a strictly uninterruptible wait, ordinary signals cannot cause the task to abandon the condition immediately. A fatal signal can be pending; after the wait completes or the relevant path reaches an appropriate exit point, termination can proceed. Some `D` waits are killable and may react to a fatal signal sooner. The exact path is kernel/device dependent. A driver fault can make the delay prolonged. Do not promise any signal-based watchdog can always free such a task. `timeout` is not a guaranteed repair for uninterruptible I/O. The `D` state alone cannot tell you which kind of wait applies.

A task still visible after TERM has several explanations:

1. The application is running its shutdown routine, finishing outstanding work or waiting for a deadline.
2. The signal is blocked, ignored, or not handled as anticipated.
3. The task is stopped, waiting in a kernel path or otherwise not yet able to exit.
4. The task exited, but a parent has not collected the termination record (`Z`).
5. A supervisor started a replacement, or a numeric PID was reused; the visible process may not be the original.
6. The send failed, targeted the wrong namespace or lacked permission; exit status or evidence was ignored.

These are hypotheses, not a sequence of escalation commands. Repeated signals are not a substitute for identifying which explanation applies. In a real service, follow the service owner's documented stop and recovery protocol. Avoid killing a worker or parent independently of its supervisor, because restart behavior can duplicate work or create inconsistent state.

## 5. Read-only diagnostic tools and metric semantics

### 5.1 Start with identity and scope

For the command templates in this section, `p` must be set to the **current, verified, authorized PID** of your own test child (obtained directly from `$!` as in §8). Do not paste the templates with fictional values, or substitute a system process. A second, separate observation session may refer only to the verified lab child within the same namespace; it cannot reap that child. Do not inspect other users' arguments or environment. Examples are documented syntax, not executed measurements. Check `command -v`, tool versions and local `man`/`help`. All commands in this table are observation-only except `wait` and `kill` discussed separately.

| Tool / syntax | What it provides | Critical limitation |
|---|---|---|
| `ps -p "$p" -o pid,ppid,stat,comm` | Exact PID selection; process snapshot with parent, state and short command name. | A snapshot can race with exit or PID reuse; status can change immediately. |
| `ps -p "$p" -o pid,ppid,stat,etime,time,pcpu,rss,wchan,comm` | Elapsed age, cumulative CPU time, lifetime CPU percentage, resident estimate, wait-channel hint. | `etime` format is not seconds alone; `time` is CPU time; `%CPU` is not interval utilization; `wchan` may be hidden. |
| `ps -L -p "$p" -o pid,lwp,stat,wchan,comm` | Thread/LWP-level states for selected process. | Thread lifecycle and namespace access matter; snapshots not synchronized. |
| `pstree -p "$$"` | Tree rooted at your dedicated Bash shell; `-p` includes PIDs. | In a private shell only; tree is a snapshot, not a record of historical adoption. |
| `grep -E '^(State|Pid|PPid|Tgid|Threads|SigPnd|ShdPnd|SigBlk|SigIgn|SigCgt):' "/proc/$p/status"` | Selected status and signal fields from the owned PID. | Field availability, permissions and thread-vs-process scope vary; masks require interpretation. |
| `pidstat -u -r -d -w -p "$p" 1 3` | Selected task CPU, memory/faults, I/O and context-switch activity, with interval reports. | Requires sysstat; child must live through observation; account for interval and task lifetime. |
| `top -b -d 1 -n 3 -p "$p"` | Three batch observations of selected process plus system header. | Initial sample and CPU normalization vary; not used simultaneously with other collectors here. |
| `vmstat 1 4` | System activity, runnable and blocked counts, paging and CPU categories. | Initial rate/CPU report generally since boot; later 3 intervals; host may differ from container. |
| `cat /proc/pressure/io` | System I/O PSI if supported. | Pressure not storage-device throughput, and missing interface is not zero. |

Collect only selected fields, restrict output size and record the real exit status immediately. An exact-PID `ps` returning no row may mean exit, namespace invisibility or another selection problem. `grep` status 1 means no match, not a measurement of zero; status 2 indicates error. A tool error is distinct from an application exit. Use the local manual for implementation-specific return codes. Do not automatically retry permission failures with sudo.

### 5.2 Interpret fields instead of ranking by one number

| Field | Unit / scope | Correct use |
|---|---|---|
| `PID`, `PPID`, `LWP` | Identifiers in visible namespace | Establish relation; pair with start identity and supervision records. |
| `STAT` | Categorical task status at snapshot | First character is primary state; repeat to understand persistence. |
| `etime` | Wall time since process start, formatted as `[DD-]hh:mm:ss` or shorter form | Age, not time since entering current state. |
| `time` | Cumulative task CPU time, formatted time | Compare appropriate deltas; resolution may be too coarse for a tiny exercise. |
| `pcpu` | Lifetime CPU-time/elapsed ratio (%) in procps `ps` | Historical average, not current utilization. May exceed 100% for concurrent work. |
| `rss` | KiB in typical procps `ps` | Resident estimate, not exclusive memory or proof of a leak. |
| `wchan` | Symbolic kernel wait location, where exposed | Hint about waiting; not a complete stack trace or causal conclusion. |
| `Threads` | Count of threads in the process | Helps scope thread-level inspection; not a measure of throughput. |
| `SigPnd`, `ShdPnd` | Hex masks, respectively task-specific and shared pending signal sets | Check scope and timing. A pending bit does not guarantee eventual immediate exit. |
| `SigBlk`, `SigIgn`, `SigCgt` | Hex masks for blocked, ignored and caught signals | Mask meanings differ; disposition is shared by threads, blocking is per-thread. A caught signal does not prove handler completion. |
| `cswch/s`, `nvcswch/s` in pidstat | Voluntary and involuntary context switches per second | Correlate with progress and wait type; neither alone proves a deadlock. |

Example (ILLUSTRATIVE, CALCULATED): for standard Linux signal 15, the corresponding signal-set bit is `1 << (15-1) = 16384 = 0x4000`. A mask ending in `4000` can contain that bit, but check the whole mask via a bitwise test, not string matching. If the selected thread has that bit in `SigBlk`, TERM is blocked there at that snapshot; it does not establish the mask of every thread or prove the reason for a delayed stop. A zero pending mask is not proof a signal was never sent: it could already have been delivered, ignored or the sampled task could differ. Do not change masks or process state just to observe a field.

### 5.3 Correlate signals and logs with the same task

A process tree does not preserve the original parent after reparenting. A current PPID and matching name cannot reconstruct the history. Use authorized supervisor job IDs, process start time, boot/namespace context, application operation IDs and timestamps. Record UTC for correlation and monotonic elapsed time for durations when available. Verify wall clocks and boot boundaries before comparing logs from hosts. Do not subtract timestamps from different clock bases.

Collect only a narrow authorized time range and relevant service/worker records. In a private admitted service lab, `journalctl -u "$unit" --since "$start" --until "$end" -n 20 --no-pager` is a documented template, where `unit`, `start`, and `end` must be explicitly validated against the intended lab unit and window before use. This lesson does not create or modify a unit. Kernel observations use the already approved procedure in lesson 26; a warning can support but not independently prove a device fault. Journal absence can mean permissions, filtering or retention gaps. Do not dump full system journals. If unavailable use the simulated cases below.

A useful timeline distinguishes the timestamp of request/last successful output, first abnormal observation, signal attempt (with sender and status), actual termination/reaping, any restart and functional recovery. The replacement process's start time and job identity should be recorded separately. Preserve original logs before remediation; do not erase them for a cleaner report.

### 5.4 System-call tracing awareness

Reuse lesson 20, not a new tracing lab. `strace` can reveal a selected system call's entry/return and observed signals, but it changes execution timing, can expose sensitive paths/data, may need permissions and does not reveal all user-space execution. A futex wait often indicates synchronization, not automatically deadlock. A `wait4` call may be expected parent supervision; a socket poll can be legitimate idle work. A syscall duration is not application latency.

ILLUSTRATIVE trace fragments (not live results; names/options/format depend on architecture):

```text
futex(..., FUTEX_WAIT_PRIVATE, ...)       <unfinished ...>
wait4(101, ..., WNOHANG, NULL)           = 0
wait4(101, [...], 0, NULL)                = 101
--- SIGCHLD {...} ---
```

These lines are independent examples, not a single chronological trace. `wait4` returning zero under a nonblocking option means no matching reportable child state at that moment, while a positive result identifies a reported child. A positive result is not necessarily reaping unless termination and consuming options are established. An unfinished syscall display is a partial observation, not proof it will never return. A signal marker does not establish functional recovery. Tracing a genuinely stuck task may also be blocked by the kernel state; don't attach to it here. If an owner-approved tracing experiment is required later, launch a new finite synthetic command as in lesson 20, check access and filter narrowly. Never weaken ptrace restrictions, attach to production or expose raw payloads. If tracing is unavailable, label the diagnostic question pending and use the simulated lines only for analytical practice.

## 6. Evidence-led decision process

```text
Report: workload allegedly stuck
  |
  +-- Establish workload, owner, expected progress, deadline and scope
  |      No identity/permission? -> STOP, ask owner; no process control
  |
  +-- Has the expected progress contract actually failed?
  |      No -> ordinary waiting / work; observe within allowed window
  |      Yes / uncertain -> capture PID, start, PPID, state, logs
  |
  +-- Is it the same live task?  (If absent, check exit/status/replacement)
  |      Z -> investigate parent/reaper; do not signal zombie
  |      T/t -> check job control/tracer and intended policy; coordinate
  |      D -> correlate blocked task, wait channel, I/O/PSI/logs; escalate
  |      R -> correlate CPU entitlement, per-core/task CPU, progress
  |      S -> correlate expected waits, dependencies, child status, logs
  |
  +-- Test at least two plausible explanations using bounded evidence
  +-- Record finding and remaining uncertainty; choose authorized action
  +-- Verify task lifecycle, valid output, progress and regression checks
```

### 6.1 Diagnostic hypothesis worksheet

| Symptom | Leading hypothesis | Alternative | Discriminating evidence |
|---|---|---|---|
| Repeated `Z` children | Parent failed to reap | Parent temporarily stopped or waiting; legitimate transient retention | Same identities/count over time, parent lifecycle, child-exit and consuming-wait evidence |
| `PPID=1`, sleeping worker | Adopted child | Launched directly by init; namespace mapping | Original start/parent history and service job record |
| `D` and no progress | Blocked I/O/dependency | Other kernel wait, memory reclaim | Selected thread state, mapped resource latency, PSI, errors and owner diagnostics (37) |
| `S` and low CPU | Awaiting dependency | Correct idle wait or buffered progress | Request/queue logs, deadline, known test completion, dependency availability |
| `R`, high CPU, no progress | Spin/retry loop | Legitimate computation; CPU quota/imbalance | Work units, error/retry trend, per-task interval CPU and effective entitlement |
| `T` | Intended job-control stop | Unexpected stop or external intervention | Authorized shell job record, supervisor and signal history |
| TERM reported successful; PID remains | Shutdown incomplete | Zombie, replacement, reused PID, delayed wait | Start identity, state, pending signals, consuming status, stop policy and logs |

A finding must distinguish *what happened* from *why it happened*. A persistent zombie count can verify a retention symptom, but only a matched parent status-collection observation or a controlled reproduction can establish a reaping defect. A dependency recovery followed by task progress can support a dependency hypothesis, but simultaneous changes may confound attribution. No unsafe test is required simply to strengthen a conclusion.

## 7. Guided incident cases (SIMULATED unless explicitly marked otherwise)

### Case A — The exact roadmap fixture

```text
PID  PPID  STAT
101  100   Z
102    1   S
103  100   D
```

These values are fictional. Do not execute a signal against them.

**Interpretation:** 101 has already exited and has not been reaped. Its displayed parent 100 is the candidate lifecycle owner. 102 is sleeping with displayed PPID 1; this is consistent with adoption or direct launch by init, so historical orphaning is not yet established. 103 is in a displayed uninterruptible wait; it shares parent 100 with 101 but the snapshot alone does not establish why it waits. Parent 100 might itself be sleeping, runnable, stopped or blocked. Its state is not supplied.

**Next evidence:** observe the relevant parent and verified child identities over a bounded window in an admitted environment; correlate child exit/progress and parent status collection. Inspect the authorized wait/resource evidence for 103 using lesson 37. Determine 102's intended lifecycle from supervisor history rather than acting on PPID. A relationship between 101 and 103 is a hypothesis only. No signal is justified by this fixture alone. A persistent `Z` child can be evidence of a reaping issue; it cannot be killed again. If 103 remains blocked and a fatal signal has already been sent in an actual incident, escalate to the owner of the dependency instead of repeatedly signaling it.

### Case B — Training worker retention and PID headroom

A synthetic training-data job's supervisor creates short workers. During a 60-second interval, its scoped worker records show:

| Time offset (s) | Retained zombies | Reported worker completions (cumulative) | Supervisor state |
|---:|---:|---:|---|
| 0 | 2 | 100 | S |
| 20 | 6 | 104 | R |
| 40 | 10 | 108 | S |
| 60 | 14 | 112 | S |

Assume the same supervisor and PID namespace are verified, the count is complete for this synthetic cohort, and no other worker enters/exits the cohort outside the accounting definition. The retention increase is `14 - 2 = 12` entries in 60 s. Average net growth = `12 / 60 = 0.2 entries/s`, or `12 entries/min`. Completion delta is also 12; that is consistent with every newly completed worker being retained **in this fixture**, not proof from a real system. If four were reaped and four additional uncounted workers exited and became zombies in the measured population, the same count trend could be observed under different population assumptions. Real counts must track the exact cohort.

Hypothetical capacity planning: if the **remaining effective permitted task headroom** were 60 entries and growth persisted with no other changes or reclamation, `60 / 0.2 = 300 seconds = 5 minutes` is a linear scenario, not a guaranteed time-to-failure. Real cgroup PID limits count tasks including threads and obey hierarchy; live children and concurrent allocations change headroom. Do not actually approach exhaustion or change limits in a lab.

Strong hypothesis: the supervisor is not consuming statuses promptly. Alternatives: a delayed cleanup phase, stopped parent during much of the interval, or incomplete measurement. Check parent progress, exact child exit and wait records. A normal parent restart may discard active work, so plan recovery with checkpoint and sibling ownership before any real action. Fix status collection in the application/supervisor at the later programming level. Recovery means repeated bounded batches produce valid outputs and the retained count returns to an expected baseline rather than continuously growing. Do not assert that exit status 0 of a restart command proves that defect is fixed.

### Case C — A sleeping service and an actual dependency wait

A hypothetical local inference-style service usually completes five requests in 2 seconds. During a comparable five-request scenario, only one completes in 2 seconds; a worker is repeatedly `S`, low CPU, and application logs say an upstream response has not arrived. The CPU is not busy and the host does not show significant I/O pressure in the relevant window.

Baseline successful throughput `5 / 2 = 2.5 requests/s`. Incident successful throughput `1 / 2 = 0.5 requests/s`. Reduction `(2.5 - 0.5) / 2.5 × 100 = 80%`. Four outstanding requests are not automatically errors: establish timeout/completion status and the exact observation boundary. Request scope and timing must match. A service might be healthy when idle yet experience a dependency delay when work arrives. The snapshot `S` is not a deadlock diagnosis. Hypothesis: downstream wait; alternatives: thread synchronization, buffered progress or rate limiting. Compare client and server request records and authorized dependency observations, then a bounded known-good local mock response in the intended lab. Do not send traffic to external systems. No real AI model or paid API is required.

### Case D — TERM delivered; process still appears in `ps`

A synthetic shutdown contract allows up to 3 seconds of draining. Event times below share one clock and one verified task identity.

| Offset (s) | Event |
|---:|---|
| 0.0 | Owner requests graceful shutdown; signal-send status indicates success |
| 0.5 | Worker logs draining; state S |
| 2.0 | Final output validation succeeds; process exit recorded |
| 2.1 | Parent collects termination status; no matching original process record remains |

The shutdown took `2.0 - 0.0 = 2.0 s` to exit; status collection occurred `2.1 - 2.0 = 0.1 s` later. Deadline margin `3.0 - 2.1 = 0.9 s` if the contract includes reaping. The task remaining visible at 0.5 seconds is not evidence of failure. A different incident with a worker still `D` beyond the deadline and increasing I/O pressure would require dependency investigation and escalation. A different incident with a newly started worker under the same service name would require separate identity and restart evidence. A real signal-send status alone supplies none of these distinctions.

### Case E — Runnable but not progressing

Synthetic CPU accounting over a matched 2-second interval for a single worker reports a 1.8 CPU-second increase while completed output remains unchanged; earlier same-input work completed normally. CPU share relative to one logical CPU = `1.8 / 2 × 100 = 90%`. On four equally available logical CPUs, its share of aggregate capacity is `1.8 / (2 × 4) × 100 = 22.5%`. The worker could be retrying or spinning, but valid computation with an infrequent progress update, CPU entitlement variation and input differences remain alternatives. Do not classify high CPU as deadlock. Check the progress contract, workload identity, error counters and relevant thread-level interval observations. Compare same input, output contract and observation overhead. If evidence points to a software synchronization problem, defer detailed code-level debugging to the programming curriculum. Do not forcibly stop a production worker to test the hypothesis.

### Case F — Stopped worker versus parent reaping issue

An interactive learner's own job unexpectedly stopped, and `ps` reports `T`. The original job-control log indicates a terminal stop action. A sibling worker is healthy. A second observed scenario shows `t` while an authorized debugger is attached. These are not zombies, nor are they automatically storage incidents. Verify the correct owner, job, process state and reason for the stop. For an intentionally stopped training job, confirm checkpoint and resource/lock state before any approved resume. Do not resume or stop an unknown job. In this lesson, use this case on paper; no live STOP, CONT or debugger attach is necessary.

## 8. Guided practical: supervise a finite owned child safely

This exercise reuses lesson 05's finite `sleep`/TERM/`wait` workflow and lesson 37's benign sleeping observation. It does not create a deliberate zombie, orphan, deadlock, D-state task, high CPU load, memory exhaustion or storage/network incident. It demonstrates state observation and supervised cleanup, not graceful application-specific checkpointing. A real sleeping process is a benign wait, not physical I/O blocking.

### 8.1 Laboratory admission (mandatory before live commands)

Prefer a disposable local Ubuntu LTS Linux VM, ordinary user, verified owner permission and console access. Use the approved non-root lab from Stage 1 overview (G3 safety and G4 live-lab gates are vetoes). Do not use a shared server, primary production system, unapproved container or root session. Use a private dedicated Bash shell and previously approved writable local Linux lab root. Confirm `id -u` is nonzero, `pwd -P`, `df -Pk .`, `df -Pi .`, `free -h`, availability of more than 64 MiB writable free space and sufficient inodes, owner-approved VM/cgroup headroom, and safe responsiveness. If tools/permission/scope are missing or uncertain, choose §7 and §9 instead. No package installation is required; if optional sysstat is missing, record it and refer to approved package policy later.

Use a fresh private interactive Bash (`bash --noprofile --norc -i` in the admitted directory), with no previous jobs, job control enabled and errexit disabled for status handling. Use the trusted local `sleep` and `ps` executables, not shell functions or aliases; check `type -a sleep ps` and the resolved paths. Do not change system settings. Check `set -o` for `monitor on` and `errexit off`, `jobs -l` for an empty list, `bash --version`, `ps --version`, `command -v sleep`, `type kill`, `type wait`; `kill` and `wait` must be Bash builtins. Local help is `help kill`, `help wait`, `help jobs`. GNU/procps-style `ps` is assumed. Use no real data, tracing, hardware query or service mutation. Limit to one finite child at a time, a 3-second sleep (no active stress), three bounded trials at most across the guided demonstrations and optional repetition, and one collector group at a time. Record any stricter owner limit. A new shell per trial is required for the `%1` job assumption. These are proposed teaching limits, not a universal guarantee of safety.

### 8.2 Demonstration A: ordinary completion and wait

Predict state `S` for a sleeping child, and an exit status of zero if the sleep completes normally. Run in the dedicated shell after the manual checks. The guard refuses root or a non-interactive shell. This code uses one bounded sleep, and records snapshot and wait statuses without writing files. The shell may already reap the child internally before `wait` returns its saved result. If job control reports a stopped child rather than termination, mark cleanup unresolved and consult the owner; never interpret the wait result alone as proof of exit. Do not use a fixed example PID.

```bash
if [ "$(id -u)" -eq 0 ] || [[ $- != *i* ]] || [[ $- == *e* ]]; then
    printf '%s\n' 'STOP: admitted non-root interactive Bash required; errexit off' >&2
else
    date -u +%FT%TZ
    sleep 3 &
    p=$!
    printf 'owned child PID=%s\n' "$p"
    ps -p "$p" -o pid,ppid,stat,comm
    snapshot_rc=$?
    printf 'snapshot_rc=%s\n' "$snapshot_rc"
    wait "$p"
    child_rc=$?
    printf 'wait_rc=%s\n' "$child_rc"
    ps -p "$p" -o pid,ppid,stat,comm
    after_rc=$?
    printf 'post_wait_ps_rc=%s\n' "$after_rc"
    jobs -l
    date -u +%FT%TZ
fi
```

**Expected, not observed:** initial state usually `S`, but scheduling can expose another state or the child may finish before inspection. Wait normally returns 0. Post-wait exact-PID lookup usually has no row, and the shell has no active job. If a row is present, compare identity, do not signal it: numeric PIDs can be reused. A normal exit is verified by the parent status plus no remaining original job, not merely an absent row. An unexpected result is evidence to document, not permission to force a match. If the admitted lab is interrupted or a finite child unexpectedly fails to complete, stop and consult the VM owner rather than attempting arbitrary signals. No cleanup files exist in this demonstration.

### 8.3 Demonstration B: scoped TERM request and status collection

The shell must be a **new** admitted private interactive Bash with job control enabled, no existing jobs, ordinary user, and no shell overrides of `sleep`, `ps`, `kill` or `wait`. Verify the checks above again. `%1` refers to the shell's first job, not PID 1. In a fresh shell the only job must be the single `sleep` process. The example checks the recorded `$!`, the current job association and the selected PID/PPID/name/state. It requests TERM through the shell's job handle, not an arbitrary numeric PID. Bash job control can operate on the job's process group, which is why **only one direct child in this isolated job** is allowed. If the shell job no longer exists or any check fails, do not send a signal; allow the finite sleep to finish and collect status. These checks mitigate but do not formally eliminate every race; production supervisors need stable identity mechanisms and explicit policies.

```bash
if [ "$(id -u)" -eq 0 ] || [[ $- != *i* ]] || [[ $- != *m* ]] || [[ $- == *e* ]]; then
    printf '%s\n' 'STOP: fresh non-root interactive Bash, monitor on, errexit off required' >&2
elif [ -n "$(jobs -p)" ]; then
    printf '%s\n' 'STOP: existing jobs; use a fresh private shell' >&2
else
    date -u +%FT%TZ
    sleep 3 &
    p=$!
    # Run jobs in this shell, not a subshell, for human-visible verification.
    jobs -l
    ps -p "$p" -o pid,ppid,stat,comm
    snapshot_rc=$?
    printf 'snapshot_rc=%s\n' "$snapshot_rc"
    # Validate selected process metadata before considering the job handle.
    row=$(ps -p "$p" -o pid=,ppid=,stat=,comm=)
    row_rc=$?
    read -r seen parent state name extra <<< "$row"
    if [ "$row_rc" -eq 0 ] && [ "$seen" = "$p" ] && [ "$parent" = "$$" ] &&
       [ "$name" = sleep ] && [ -z "$extra" ] && [[ $state == S* || $state == R* ]]; then
        # Confirm exactly one currently running job matches the saved PID.
        # Bash jobspec %1 is valid only in this fresh shell with job control.
        running=$(builtin jobs -pr %1)
        jobs_rc=$?
        printf 'job_lookup_rc=%s\n' "$jobs_rc"
        if [ "$jobs_rc" -eq 0 ] && [ "$running" = "$p" ]; then
            builtin kill -TERM %1
            signal_rc=$?
            printf 'term_request_rc=%s\n' "$signal_rc"
        else
            printf '%s\n' 'No TERM: job already changed or ended'
        fi
    else
        printf '%s\n' 'No TERM: identity/state check did not match'
    fi
    builtin wait "$p"
    child_rc=$?
    printf 'wait_rc=%s\n' "$child_rc"
    ps -p "$p" -o pid,ppid,stat,comm
    after_rc=$?
    printf 'post_wait_ps_rc=%s\n' "$after_rc"
    jobs -l
    date -u +%FT%TZ
fi
```

**Expected, not observed:** if the child still exists and TERM is successfully applied to ordinary `sleep`, Bash commonly reports 143 from `wait`; if it naturally completed before the request, status may be 0. Some tools or startup timing may differ; record the actual send status or explicit skip. A shell can auto-reap, so you are not expected to observe `Z`. If the send failed or identity changed, do not retry against the numeric PID. A signal result of zero is not sufficient: verify wait status, original job absence and that no unintended job was present. The finite sleep is the fallback if no signal is sent. If the child's state becomes unexpected or waiting is abnormally long, stop the exercise and escalate through the approved VM console/owner. Do not exit an active unresolved lab by force, add more children, use KILL or use group-wide operations outside the isolated job.

### 8.4 Optional read-only baseline (separate trial, no concurrent workload)

In the admitted private VM, repeat the ordinary completion exercise only if the overall three-trial cap has not been reached (one optional repetition after both guided demonstrations). Record actual UTC start/end, state and statuses; use the existing command timing method from lesson 21 if the owner permits, without claiming a synthetic sleep is a benchmark. If optional resource sampling is needed, use only one short collector such as `vmstat 1 4` before the trial or `pidstat -u -r -d -w -p "$p" 1 3` for a verified still-living owned child, not both together. With such a short sleep the task may end before the final sample, which is a missing observation, not zero utilization. Do not extend workload duration to chase a metric or start a concurrent stress task. Correlate timestamp windows; sequential baseline and workload observations are not simultaneous measurements. Compare with and without collector in matched finite trials if timing accuracy permits; record coarse clock resolution and observer overhead. No requirement to obtain a real D or Z state.

### 8.5 Interpretation, evidence and cleanup

Before declaring practical completion, independently confirm the intended job identity, `wait` outcome, no remaining original child in the shell job table, no unresolved errors, no file/resource modifications and lab scope restored. A `sleep` termination cannot prove real checkpoint correctness; explicitly state that limitation. If the terminal was interrupted, preserve the status and seek authorized assistance if identity or cleanup is uncertain; do not run broad process searches/signals. Keep a private evidence record with redacted identifiers for publication, actual command versions, status and reason for missing output. Exit the dedicated shell only after confirming no active job remains. No system setting, user file, hardware or network service is altered. If execution is not admitted, mark both live demonstrations PENDING / BLOCKED and complete independent fixture analysis; that is conceptual competency only.

## 9. Safe recovery and escalation in an engineering environment

The safest action is the one justified by evidence and authorized by the workload owner. First define expected output and risk. Recovering a parent process may affect every sibling, including jobs with uncommitted output. An active worker may hold a database transaction, file lock, data pipeline offset or accelerator context. Abrupt termination may cause partial writes, lost progress, duplicate retries or unavailable service. Restarting a process does not undo externally committed side effects.

| Confirmed or suspected condition | Preferred response at this level | Evidence required before escalation or mutation |
|---|---|---|
| Normal idle/sleep | Leave it running; verify functional progress when required. | Expected wait contract and successful relevant work. |
| Persistent zombie accumulation | Investigate supervisor's status-collection path; plan correction with owner. | Same parent/child identities, retention trend, lifecycle logs, effective limits and sibling impact. |
| Adopted live process | Determine intended supervision, ownership and dependency before acting. | Start/parent history, job/service policy and current work. |
| Unexpected stopped task | Coordinate with owner/tracer; resume only if authorized and safe. | Verified state, job identity, held resources and intended control. |
| Persistent uninterruptible wait | Investigate mapped dependency, collect permitted evidence, escalate to responsible storage/network/kernel owner. | Repeated state and progress, wait hints, relevant logs and resource measurements. |
| Runnable task making no progress | Investigate workload, quota, retries or synchronization; use controlled reproduction later. | Interval measurements and matched input/output contracts. |
| Actual shutdown overdue | Follow documented deadline and recovery policy; assess impact before any forced escalation. | Original signal result, identity, current state, checkpoint/transaction state and rollback plan. |

An authorized escalation may ultimately involve a stronger termination signal, supervisor restart, storage failover or host recovery, but none is a default response, none is performed in this lesson, and no signal guarantees prompt completion in all kernel waits. Do not restart a parent merely to remove zombie rows or reboot an important host to make load drop. Escalate persistent D-state, unverified target, rapidly shrinking task headroom, unknown resource ownership, hardware warnings, or potential data loss. Preserve logs before recovery. A service owner must establish a maintenance window, backups/checkpoints, correct configuration, rollback/recovery options and affected dependencies before changing a live system.

**Recovery verification:** use the original progress contract with matched inputs and comparable scope. Confirm the expected child lifecycle, valid output count/content, clean status collection, relevant resource trend and no extra failed jobs. A replacement process being visible, the disappearance of a PID, or an active service status does not prove work recovered. Use negative and positive functional checks and check for recurrence over the agreed window. When a change causes new errors, invoke the previously approved rollback plan, not repeated unplanned changes. A terminated task cannot be resurrected by “rollback”; recovery may require replay from verified durable checkpoint, idempotency controls and service-level restoration. Report unresolved uncertainty and follow-up owner. Full incident workflow is deferred to 45–46.

## 10. Industry applications and cost implications

| Discipline | Representative application | Lifecycle-sensitive trade-off |
|---|---|---|
| Software/backend engineering | Worker pools, subprocesses, job queues and service shutdown | Concurrency increases capacity but creates responsibility for status collection and cleanup. |
| Data engineering | ETL child jobs, import workers, batch checkpoints | Restart can duplicate writes; verify offsets, output manifests and idempotent replay. |
| DevOps/SRE/platform | Supervisor and process lifecycle, alert triage, container init | Aggressive restart may obscure evidence and interrupt healthy siblings; explicit deadlines and ownership matter. |
| ML/MLOps/AI infrastructure | Dataset loading workers and training or inference job supervision | Lost checkpoint progress and accelerator idle time can cost money; low GPU activity alone does not diagnose worker state. |
| Generative AI/agentic systems | Tool subprocesses, bounded workflow stages and cancellation | A canceled parent request may leave child work; define cleanup, permissions and side-effect handling. |
| Distributed systems/cloud | Remote dependency stalls and workload replacement | Retry/restart can amplify load and produce duplicate effects; use scoped evidence and recovery contracts. |

ILLUSTRATIVE cost calculation (not a provider quote): if a dedicated worker environment costs ₹120/hour and a blocked job leaves it allocated for 15 minutes, the allocation cost for that window is `120 × (15/60) = ₹30`. If an approved recovery reduces the idle allocated interval to 5 minutes, the equivalent allocation cost is `120 × (5/60) = ₹10`; difference ₹20 for that window, assuming identical pricing and no other changes. This does not imply the bill decreases if capacity remains allocated anyway. Actual billing granularity, utilization, checkpoint loss, new errors and retries matter. Do not buy hardware or use a paid model/API for this lesson. Reliable supervisor behavior and preventing duplicated work may be more important than reducing an isolated metric.

## 11. Compatibility and common mistakes

Linux-specific procfs state and signal fields can vary across kernel and utility versions. Procps `ps`, BusyBox `ps` and other implementations have different format support. `pstree` usually comes from psmisc; sysstat provides pidstat; tracing is optional. Bash job-control behavior differs between interactive and noninteractive contexts, and shell-specific `wait` options vary. Verify the exact environment; never use a missing field as evidence of no event. VM and WSL 2 observations reflect their Linux environment, not necessarily Windows/host processes; container PID namespaces and proc mounts can hide parents or show different PIDs. Permission systems and tracing controls restrict observation. No hardware/vendor-specific feature is required. If a command is missing or a context not admitted, use the fixtures, do not weaken security or install software just to complete an exercise.

| Misconception | Correction |
|---|---|
| “S means hung.” | Sleeping commonly indicates correct waiting. Compare expected progress. |
| “R means CPU is being used continuously.” | R includes runnable tasks waiting to be scheduled. Use interval CPU data. |
| “D proves a broken disk.” | Several kernel waits can appear D; local storage is only one candidate. |
| “SIGKILL always removes the PID instantly.” | Exit may be delayed by kernel waits; reaping and PID identity are separate. |
| “Kill a zombie.” | It has already terminated; the relevant parent/reaper must collect status. |
| “An orphan is a zombie.” | Orphaning describes parent history; zombie describes exited status retention. |
| “PPID 1 proves orphaning.” | Direct launch and namespaces can produce that relation. Need history. |
| “A signal exit code proves OOM.” | Signal termination can have multiple causes; correlate OOM evidence from 35. |
| “My shell can wait for any PID.” | Wait applies to eligible children/shell jobs, not arbitrary processes. |
| “The PID still exists, so termination failed.” | Could be zombie, delayed exit, restart, PID reuse or visibility issue. |
| “The process disappeared, so service recovered.” | Verify valid work, dependencies, scope, regression and cleanup. |
| “A futex wait proves deadlock.” | It is a synchronization observation; confirm progress failure and dependencies. |
| “Restart the parent whenever a zombie appears.” | Transient zombies normal; restart risks healthy work and needs authorization. |

## 12. Evidence worksheet and independent practice

### 12.1 Evidence record (complete for each real or simulated case)

| Field | Learner entry |
|---|---|
| Evidence class (OBSERVED / SIMULATED / etc.) | |
| Environment, kernel/tool versions, namespace and authorization | |
| Workload ID, expected progress and valid output definition | |
| Timestamp/boot context, start identity, PID/PPID/TID if appropriate | |
| Process state(s), sample count, actual intervals, metric units | |
| Resource observations, progress, scoped log records, signal/status history | |
| Hypothesis A and competing hypothesis B | |
| Discriminating test, expected result, actual result or pending reason | |
| Verified findings and remaining uncertainty | |
| Authorized action, risk, fallback and rollback/recovery owner | |
| Functional, performance and cleanup verification | |
| Redaction, evidence retention and next review step | |

A claim about progress must use actual completed work with a defined denominator. A claim about a persistent state must include multiple timestamped observations of the same identity. Evidence of a signal delivery attempt must not be relabeled as a confirmed exit. A negative result can rule out only the tested explanation within its scope. Record unsupported fields explicitly, not as zero. Store raw private records in the approved workspace, publish only necessary sanitized excerpts, and reuse the manifest/evidence conventions from module 03. No actual customer logs or secrets.

### 12.2 Independent exercises — attempt before consulting a mentor

These scenarios are **SIMULATED**, not commands to execute against the listed identifiers. Do not reproduce harmful states. Provide your reasoning and evidence requirements without relying on the guided answers.

1. A parent with PID 240 has one `Z`, three `S` and one `R` child in an initial snapshot. Ten seconds later the same exited child's row has vanished, and the job produced its expected output. Explain what is established, what remains unknown and whether a restart is appropriate. Name one alternative explanation for disappearance.
2. In a separate PID namespace an application worker has PPID 7, and the original parent is known to have exited. Identify two possible adopting-process explanations, state why PID 1 is not mandatory and describe the minimum evidence needed before any action.
3. A worker is `D`, host CPU use is 12%, local device latency is unchanged, and remote filesystem operations are delayed. Propose a leading and alternative hypothesis, three authorized observations, and an escalation condition. Explain why neither more TERM requests nor a KILL command is an adequate diagnosis.
4. Over 90 seconds a verified cohort's zombie count changes from 3 to 21. Compute net entries/second and entries/minute; given a hypothetical 120 remaining task slots, estimate the linear headroom duration and list at least three assumptions that make it non-predictive. Propose a safe investigation without creating more workers.
5. A shutdown log records signal-send success, then no exit record, then a replacement PID for the same service. Construct a timeline with explicit unknowns. Explain how you would distinguish delayed signal handling, exit with uncollected status and supervisor replacement without accessing unauthorized processes.
6. A CPU-intensive worker gains 3.2 CPU seconds over 2 wall seconds on a system with four equally available logical CPUs. Calculate the share relative to one CPU and total entitled capacity. Discuss why that cannot distinguish useful parallel work from a retry loop.
7. A synthetic ETL job completes 24 of 30 records before a worker is terminated. Design a recovery verification contract that detects duplicate records, incomplete outputs and unverified child cleanup. Explain what you would preserve before approving a retry.
8. In a permitted lab repeat the bounded ordinary-child demonstration on a new shell with a different shorter sleep duration (at most 3 seconds, one child). Predict status and possible state, then collect actual results. If live admission is blocked, write the exact proposed observation and verification sequence without executing or inventing outputs. Do not add STOP/KILL, create orphans or deliberately retain zombies.

### 12.3 Mastery gate (proposed lesson-specific assessment)

Assess the learner's reasoning, not command memorization. Mandatory conceptual criteria:

- Correctly classify the three original roadmap rows and justify the distinction between `Z`, `S` with PPID 1, and `D`.
- Explain parent status collection, Bash wait caching, orphan adoption and pending/delivered/handled/terminated/reaped distinctions in your own words.
- Solve the independent arithmetic with correct units, denominators and limitations.
- For an unseen incident supply at least two testable hypotheses, bounded authorized observations, a plausible discriminating test and a conclusion that does not exceed evidence.
- Define safe recovery, escalation and verification, including sibling work and data-integrity risk.

Mandatory practical criterion when admitted: demonstrate an owned finite child, scope verification, status collection, signal request or documented safe skip, and independent cleanup checks. Preserve actual evidence; no invented observations. An unavailable tool or unadmitted environment means **practical pending**, not a failure of the conceptual exercise and not a live pass. Any unauthorized action, broad signal, deliberately induced resource exhaustion, unsupported causal claim or fabricated output is a veto; correct the reasoning and reattempt with a new admitted scenario. The proposed gate requires all applicable conceptual criteria and the practical evidence to pass for full lesson mastery. No numerical grade substitutes for these safety and evidence requirements.

### 12.4 Summary and handoff

A process state is a snapshot, not a diagnosis. A zombie has already exited; reaping is a parent/supervisor responsibility. An orphan may still be healthy; adoption can occur through a subreaper or namespace init. Signal send success, actual termination, status collection and functional recovery are separate. Persistent D-state is a reason to investigate the resource/dependency path and escalate safely, not to repeatedly signal the task.

Carry the lifecycle evidence worksheet into [Lab 03](../Labs/03-process-tree-signals-and-graceful-job-cleanup.md), [Lab 05](../Labs/05-trace-owned-process-and-correlate-log-events.md), [Lab 08](../Labs/08-build-incident-timeline-and-validate-remediation.md), and [Project 03](../Projects/03-ai-inference-host-incident-response-and-performance-report.md) when those materials are generated/admitted. Their completion remains independently assessed. The next scheduled lesson is [39 — Permission denied, path not found and executable errors](../SC10-Application-Network-and-Service-Troubleshooting/39-permission-denied-path-not-found-and-executable-errors.md). Do not advance until the current required learning and safety gates are addressed; forward links name scheduled files, not claims that they exist or are approved.
