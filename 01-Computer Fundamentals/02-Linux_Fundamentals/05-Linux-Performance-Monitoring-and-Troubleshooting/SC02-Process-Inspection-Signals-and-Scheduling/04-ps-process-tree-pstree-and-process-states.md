# Process Inspection: ps, Process Trees, pstree, and Process States

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `05-Linux-Performance-Monitoring-and-Troubleshooting/`  
**Subcategory:** `SC02-Process-Inspection-Signals-and-Scheduling/`  
**Lesson:** 04 — Process inspection  
**Level:** Beginner to advanced foundational understanding

## 1. Purpose and learning outcomes

A monitoring dashboard reports that a data-processing job is slow. Its parent process appears asleep. Is the job stuck? Is a child worker doing the actual work? Has a worker exited but not been reaped? Aggregate host metrics cannot answer these questions alone. You need to identify the relevant process, understand its relationships and examine its state without disrupting it.

This lesson moves from host-level measurement to process-level evidence. It teaches observation, not process termination, scheduler tuning or tracing. Those actions belong to later lessons.

By the end you should independently be able to:

- Distinguish programs, processes, threads, jobs, process groups and sessions.
- Explain PIDs, PPIDs, TIDs, process credentials, lifetime and PID reuse.
- Select an exact authorized process with `ps`, choose safe fields and interpret its output.
- Draw a process tree from parent identifiers and inspect an owned subtree with `pstree`.
- Interpret R, S, D, T, t, Z and other relevant state codes without treating them as health verdicts.
- Explain why a zombie differs from a living orphan and why reaping matters.
- Interpret CPU time, elapsed time, lifetime CPU percentage, RSS and VSZ with correct units and limitations.
- Collect two timestamped observations, verify child identity and show that an owned finite child has been waited for.
- Recognize namespace, permission, tool-version and sampling limitations; preserve evidence privacy.

### 1.1 Prerequisites and learning progression

| Prior knowledge | What to reuse | Readiness check |
|---|---|---|
| Stage 0 `08-Operating-Systems-and-Process-Management/` | Process lifecycle, thread, scheduling, system call, waiting | Explain program versus process and why a scheduler can suspend execution. |
| Stage 0 `09-Operating-System-Memory-Management/` | Virtual and resident memory | Explain why an address-space reservation need not occupy RAM. |
| Stage 0 `12-Programs-Languages-and-Runtime-Foundations/` | Program execution and runtime | Explain why executing a new program need not create a new PID. |
| Stage 1 `00-Stage-1-Overview/` | Authorization, private lab, evidence and mastery gates | Identify the approved environment and stopping conditions. |
| Stage 1 `01-Linux-Fundamentals-and-Command-Line/` | Bash background jobs, `$!`, `$$`, quoting, `wait`, status | Explain how to capture the PID of a newly launched child. |
| Stage 1 `02-Linux-Filesystem-and-System-Administration/` | UIDs, permissions, namespaces, cgroups | Explain why visibility is not permission to act. |
| Lessons [01](../SC01-Performance-Fundamentals-and-System-Baselines/01-resource-model-cpu-memory-storage-network-and-accelerators.md), [02](../SC01-Performance-Fundamentals-and-System-Baselines/02-measurement-baselines-units-sampling-and-observer-overhead.md), [03](../SC01-Performance-Fundamentals-and-System-Baselines/03-uptime-w-load-average-and-linux-pressure.md) | Resource model, sample scope, load and pressure | Explain why high load is not a CPU percentage and why a snapshot can be misleading. |

If you cannot answer a readiness check, revise that topic before attempting live work. The previous lesson bodies being available does not establish your mastery. Use the sequence concept → prediction → command → interpretation → repeated observation → independent exercise → mastery check.

## 2. Programs, processes and threads

A **program** is executable instructions and associated data. A **process** is an executing instance with an address space, credentials, open resources and execution context. Running the same executable twice normally creates separate process instances. A process can exist while it is not currently executing on a CPU.

A **thread** is an independently schedulable execution context within a process. Threads in a typical Linux user-space process share address space and open-file resources but have their own execution stacks, register state, scheduling state and thread IDs. Linux represents execution contexts as tasks. A thread group has a leader; the conventional process ID is the thread-group ID (TGID). The leader's TID equals its TGID, while other threads have distinct TIDs. A single process can have many simultaneously runnable threads.

```text
Program file                 Running process P
+----------------+          +----------------------------------+
| instructions   | -------> | shared address space and data    |
+----------------+          | file descriptors / resources     |
                            |                                  |
                            | thread leader  worker thread     |
                            | TID=P          TID=Q             |
                            | own stack      own stack         |
                            | registers      registers         |
                            +---------+-------------+----------+
                                      |             |
                                      +--> scheduler <+
                                               |
                                         logical CPUs
```

This diagram is a conceptual model, not a complete kernel data structure. Some Linux tasks are kernel threads; not every task has an ordinary user-space address space. Threads need not run simultaneously, and the number of threads is not the number of CPU cores being used. Shared resources and synchronization can constrain useful parallelism.

### 2.1 Creation, execution and exit

At awareness level, a parent can create a child using mechanisms such as `fork` or `clone`; `fork` creates a distinct process with a logically separate address space (commonly copy-on-write initially). A child can use `execve` to replace its program image while retaining its process identity in the usual single-threaded case. The exact APIs used depend on the runtime and shell. Creation and replacement are distinct operations. A shell normally starts an external command as a child; some shell optimizations can execute a command without the expected extra shell process.

When a process exits, most execution resources are released. Under ordinary wait semantics a child may retain minimal termination information until a parent or designated reaper collects it. A shell generally collects child statuses automatically and can retain them for `wait`.

```text
parent starts child -> child runs or waits -> child exits
                                                |
                                      exit information retained
                                                |
                                      parent/reaper waits
                                                |
                                      process-table entry freed
```

An exited child is no longer performing application computation. A shell's `wait` can retrieve an already collected child status; it need not mean the shell deferred kernel reaping until that command.

## 3. Process identity, ownership and relationships

| Term | Definition | Why it matters |
|---|---|---|
| PID | Process identifier in a given PID namespace (conventional TGID for a process) | Selects an instance, not a permanent identity. |
| PPID | Identifier of the current parent, as visible in the namespace | Reconstructs parent-child edges. Can change on reparenting. |
| TID / LWP | Identifier of a schedulable thread | Distinguishes execution contexts within one process. |
| PGID | Process group identifier | Groups processes, e.g. a shell pipeline for job control. |
| SID | Session identifier | Groups process groups; may be associated with a controlling terminal. |
| Shell job | A shell-maintained job-control entry, such as `%1` | Shell-local label, not a kernel PID. A job can include multiple processes. |
| UID / EUID | Real / effective user identifiers | Identity and permission context; Linux also maintains saved and filesystem UIDs. |

### 3.1 Parent-child relationships versus job-control groups

ILLUSTRATIVE example, all identifiers fictitious:

```text
Parent tree                    Job-control organization
shell (PID 100)                session 100
├── producer (PID 101)         ├── process group 100: shell
└── consumer (PID 102)         └── process group 101: producer, consumer
```

The producer and consumer can be siblings and members of the same process group. A pipe connects their input/output streams; it is not a parent-child relationship. This example assumes a job-control shell; a noninteractive shell may organize groups differently. Shell job `%1` refers to the shell's own record. Never substitute a job number, PGID or TID for a verified process PID in a control command.

### 3.2 Credentials and scope

`ps` can display effective user name (`user` or `euser`), effective UID (`euid`) and real UID (`ruid`). The name shown for a user may depend on identity resolution, display width and namespace mapping. Compare numeric IDs for the specific authorized environment. Linux authorization depends on the operation, credentials, capabilities, namespaces and security policy. A matching UID alone is not permission from the owner of the system or service to inspect or modify it. Do not change process credentials or permissions for this lesson.

### 3.3 PID reuse and identity verification

The kernel may reuse a PID after the earlier process has exited and been reaped. The same executable name can also identify many different processes, and a process can change its displayed name. A PID copied from an old log may refer to a different process now.

For a newly created owned child, capture `$!` immediately and keep the supervising shell. Verify the parent relation, expected process name, credentials and start information while the child is alive. `lstart` is a human-readable wall-clock start time, usually with second resolution; it is supporting context, not a race-free identity token. `/proc/PID/stat` contains a start-time value in clock ticks since boot (field 22); use a suitable parser and boot/namespace context in later automation. Do not naïvely split that file on whitespace because the parenthesized command name can contain spaces and parentheses. PID file descriptors offer stronger identity handling in supported production code; this is awareness only. Even PID plus start time checks do not make separate inspection and control operations atomic.

If a child disappears or any identity evidence changes, stop the observation and record the gap. Do not act on a reused numeric PID. This lesson sends no signals.

## 4. Linux process states and internal behavior

The kernel scheduler selects runnable tasks to execute. A task can be waiting for an event, competing for a CPU, stopped or exiting. Different threads within one process may be in different states. `ps` provides a point-in-time observation; a process-level row is not a complete history or a summary of every thread's state.

```text
             selected by scheduler
runnable R ------------------------> executing R
    ^                                  |    |
    | preemption / rescheduling       |    +--> exit --> Z* --> reaped
    +----------------------------------+    |
    |                                       +--> stopped T / t
    |                                               |
    |               resumed when appropriate <------+
    |
    +--------- event completes / wakeup --------+
                                                |
                       executing --> S or D ---+
```

`*` A zombie is possible under ordinary wait semantics; not every exit leaves an observable zombie. The diagram simplifies transitions and omits internal kernel flags. The letter `R` covers both executing and ready-to-run tasks in ordinary procps output; it does not tell you which is currently scheduled.

| Primary state | Meaning | Possible ordinary example | What it does NOT prove |
|---|---|---|---|
| R | Running or ready to run | A worker hashing data or waiting on a CPU run queue | Continuous CPU saturation, good throughput or a fault. |
| S | Interruptible sleep, waiting for an event | `sleep`, idle listener, condition wait | A frozen application or an error. |
| D | Uninterruptible sleep | Waiting in a storage, filesystem or another kernel path | Physical disk failure, or that all such waits are permanently unresponsive. |
| T | Stopped by job-control signal | A suspended job | Exit, data loss or deadlock. |
| t | Tracing stop | A task paused by a debugger | Ordinary job-control stop or permanent failure. |
| Z | Exited child, not yet reaped | Parent has not collected termination status | A running process consuming computation or its previous full resident memory. |
| I | Idle kernel thread on implementations/kernels exposing this code | A kernel worker waiting for work | User-space application idle percentage. |
| X | Dead, normally not observed | Transient kernel state | A reliable diagnostic category for routine work. |
| W | Historical paging state, obsolete in modern Linux | Older kernel terminology | A modern paging measurement. |

S is generally interruptible by eligible signals; D generally waits in a kernel path and handling of signals can be deferred. Some kernel waits have killable variants, and tool state letters compress internal distinctions. Do not attempt to induce D or test signal behavior here. A persistent D-state deserves correlation with workload progress, blocked-task counts, pressure and authorized kernel/device evidence. Lesson 37 develops this investigation.

### 4.1 State modifiers

`ps -o stat` may append flags to the first state letter. Typical procps-ng examples:

| Modifier | Meaning |
|---|---|
| `<` | Elevated scheduling priority in this display |
| `N` | Lower scheduling priority (nice) |
| `L` | Pages locked into memory |
| `s` | Session leader |
| `l` | Multithreaded process |
| `+` | In foreground process group of its controlling terminal |

Thus `Ss` describes interruptible sleep plus session-leader status; `Sl` describes interruptible sleep plus a multithreaded process. `R+` is runnable/running with foreground group status, not a separate state. Uppercase T and lowercase t are different codes. Use `state` or `s` for a primary state column where supported. Use the installed manual for version-specific codes. Do not decode state modifiers as process error codes or infer that a process is healthy simply because the letter is S or R.

### 4.2 Zombie versus orphan

A zombie has **already exited**. The kernel retains minimal exit information pending a wait; it does not continue the original work. A large persistent accumulation can consume process-table slots. The relevant question is why the parent or reaper has not collected statuses, not how to terminate an already exited child.

An orphan is a process whose original parent has exited. Linux reparents it to an appropriate namespace init or child subreaper. It may still perform useful work normally. Orphan is a relationship/lifecycle description, not a `ps` state letter. PPID 1 alone does not establish that a process is an orphan, and a reparented task need not have PPID 1. A parent outside the visible PID namespace may result in PPID 0. An orphan can later exit and become a zombie under ordinary wait semantics.

Use supplied fixtures to reason about these states. Do not deliberately create unreaped children, orphan processes or stopped workloads as part of this lesson. Do not signal a zombie or restart its parent based only on a single snapshot. Lesson 38 covers integrated stuck-process diagnosis.

## 5. The `ps` command: selecting and formatting evidence

`ps` (process status) reports a snapshot of selected processes. On procps-ng Linux it reads procfs, a kernel-generated interface, to obtain metadata and resource accounting. The data can change while `ps` gathers it; multiple rows need not represent one atomic instant. Unlike a continuous monitor, `ps` normally prints its report and exits.

### 5.1 Syntax and option styles

General pattern: `ps [selection options] [output options]`. Linux procps supports UNIX-style options with a dash, BSD-style options without a dash, and GNU long options. Mixing styles can affect default selection and output. Prefer explicit PID selection and output fields. Bare `ps` typically selects processes with the caller's effective UID and the same terminal; it is not a complete inventory. Do not assume an unqualified `ps` shows every process.

| Option | Purpose | Boundary |
|---|---|---|
| `-p PID` | Select specified process ID(s), comma-separated list supported | IDs must be fresh, authorized and namespace-correct. |
| `--ppid PID` | Select direct children of a parent ID | Not recursive; transient collector processes can appear. |
| `-o field,field` | Specify output columns | Prefer `comm`, not `args`. |
| `-o field=` | Suppress the heading for that column | Useful for exact scalar validation. |
| `-L` | Display threads, e.g. with `pid,tid,nlwp` | Use only for selected owned process. |
| `--sort=pid` | Sort selected rows by PID | Sorting does not change selection. |
| `-u USER` | Select by effective user | Only for an authorized private environment; may include unrelated processes. |
| `-U USER` | Select by real user | Not equivalent to `-u` in all cases. |
| `-e` / `-A` | Select all visible processes | Documentation awareness only; no broad process listing required. |
| `-f` | Full-format output, often including command arguments | Avoid in this lesson; arguments can contain secrets. |
| `--forest` | Draw ASCII-like process hierarchy in selected report | Ancestors may be absent when not selected. |

Selection options generally add sets rather than intersecting them. For example, combining `-p` and `-u` may include other user-owned processes; do not use it as an ownership filter. Avoid broad `ps aux`, `ps -ef`, `ps -e` or global tree output on shared systems. Learn the syntax on paper; execute only the scoped commands in Section 9. `ps` itself is not a process-control operation. The exit status indicates command success or failure, not application health. A missing selected PID may yield no rows and nonzero status; test local behavior and do not assume a universal status code for all implementations.

### 5.2 Common fields and their meaning

| Field | Unit / meaning | Interpretation and limitations |
|---|---|---|
| `pid`, `ppid` | Integer identifiers | Visible namespace; PID may be reused. |
| `pgid`, `sid` | Integer identifiers | Job-control grouping, not ancestry. |
| `euid`, `ruid`, `user` | Numeric UID or effective user name | Credential context, not operational authorization. |
| `comm` | Short executable/task name | Not command-line arguments; may be truncated or changed; still potentially sensitive. |
| `stat`, `state` | State code plus flags / primary state | Momentary sampled state. |
| `etime` | Elapsed lifetime `[DD-]hh:mm:ss`, with shorter forms | Wall duration since process began, not CPU consumption. |
| `etimes` | Elapsed lifetime in seconds | Integer precision; very young task can show 0. |
| `lstart` | Human-readable start time | Local timezone and clock context matter. |
| `time` | Accumulated CPU time, formatted duration | User plus system CPU time, not wall elapsed. |
| `cputimes` | Accumulated CPU time in seconds | Integer precision; short tasks may round/truncate to zero. |
| `pcpu` | Lifetime CPU time / elapsed lifetime × 100, percent | Not an interval utilization reading; can exceed 100 for multithreaded work. |
| `pmem` | RSS relative to total physical memory reported to the tool, percent | Not necessarily relative to cgroup memory limit. |
| `rss` | Resident set size, KiB | Approximate resident non-swapped physical memory mapped into process; shared pages can be counted in multiple processes. |
| `vsz` | Virtual address-space size, KiB | Includes mappings/reservations not necessarily resident. |
| `nlwp` | Number of threads | Not number executing simultaneously. |
| `tid` / `lwp` | Thread identifier | In thread display; distinguish from PID. |
| `psr` | Processor number on which task last executed | Does not prove affinity or simultaneous execution. |
| `tty` | Controlling terminal | `?` commonly indicates none. Not a fault by itself. |
| `wchan` | Kernel wait location name when exposed | May be absent/restricted or transient; not a root-cause verdict. |

Fields and formatting depend on utility implementation/version. Procfs provides related fields, but different tools can compute derived values differently. Never sum RSS across threads as if each thread owns a separate full address space.

### 5.3 Worked output interpretation

ILLUSTRATIVE output, not collected from a real host:

```text
 PID  PPID  STAT  ELAPSED  TIME      %CPU   RSS    VSZ    NLWP COMMAND
 100    80  Ss    00:02:00 00:00:01   0.8  4096  12000      1 bash
 101   100  S     00:00:05 00:00:00   0.0  1024   8000      1 sleep
```

The shell is the direct parent of process 101. Its sampled state is S, and it is a session leader. The child has elapsed five seconds; its displayed CPU time is zero at this resolution. This is consistent with an ordinary sleeping child but does not establish its entire history. The command name alone cannot verify ownership. CPU time shown with second precision need not reproduce a separately rounded `%CPU` exactly. The memory values are not unique memory consumption.

## 6. The `pstree` command: understanding hierarchy

`pstree`, typically distributed by PSmisc, displays parent-child relationships from visible process information. The branch position expresses ancestry, not CPU usage, resource ownership, cgroup membership or communication direction. In a private lab root the tree at the known shell PID. Avoid omitting the PID, because that usually roots output at init and may disclose unrelated processes. Even a scoped invocation may enumerate procfs internally to build the tree; do not use it where that observation is unauthorized.

| Syntax | Meaning |
|---|---|
| `pstree -p "$parent"` | Show a subtree rooted at the selected PID with PID labels. |
| `pstree -A -p "$parent"` | ASCII branch rendering for environments with character-display issues. |
| `pstree -c -p "$parent"` | Disable branch compaction explicitly (showing PIDs also disables compaction for the documented PSmisc implementation). |
| `pstree -s -p PID` | Show ancestor path; syntax awareness only, as ancestors may be outside scope. |
| `pstree -T -p "$parent"` | Hide threads if supported by installed PSmisc. |
| `pstree -a PID` | Show command arguments; avoid to protect secrets. |

ILLUSTRATIVE PSmisc-style output:

```text
bash(100)-+-sleep(101)
          `-pstree(103)
```

The collector itself can appear in the tree because it is launched as another child of the shell. It is not an extra workload worker. Other output forms use square-bracket groups such as `3*[worker]` for identical compacted branches; braces such as `{worker}` denote threads, not separate child processes. With thread IDs shown, do not interpret every labeled branch as a distinct process. Output formatting may vary. If `pstree` is absent, reconstruct just the known authorized edges from `ps` PID and PPID and mark live `pstree` practice pending.

## 7. Resource accounting and numerical reasoning

### 7.1 CPU time and elapsed lifetime

CALCULATED example: a task has spent 3 seconds in user mode and 1 second in kernel mode during 10 seconds of elapsed lifetime.

1. CPU time = 3 + 1 = 4 CPU-seconds.
2. CPU-time-to-wall-time ratio = 4 / 10 = 0.4.
3. Lifetime CPU percentage = 0.4 × 100 = **40% of one CPU's time on average**.

A process with two actively running threads may accumulate 6 CPU-seconds during a 4-second lifetime. 6 / 4 × 100 = **150%**. If exactly four equally weighted logical CPUs are fully available over that time, the aggregate capacity share is 6 / (4 × 4) × 100 = **37.5%**. This assumes fixed full access and comparable accounting; logical CPUs are not equal independent physical compute units in general. A cgroup quota or affinity restriction changes the available denominator. Neither calculation measures instructions per second or proves a bottleneck.

### 7.2 Interval CPU rate versus lifetime percentage

Suppose the same authorized process is observed at two matched times. Its lifetime is 20 seconds at A and 25 seconds at B. Cumulative CPU time is 2 seconds at A and 5 seconds at B (ILLUSTRATIVE exact values).

- Lifetime CPU at A = 2 / 20 × 100 = 10%.
- Lifetime CPU at B = 5 / 25 × 100 = 20%.
- Interval CPU rate between A and B = (5 − 2) / (25 − 20) × 100 = **60% of one CPU**.

Subtracting lifetime percentages (20 − 10 = 10 percentage points) does not calculate interval CPU utilization. A long-running process can have a low lifetime CPU ratio while it is currently very busy. With integer `cputimes` and `etimes` the resolution may be too coarse for short intervals; use a proper interval tool in lessons 06 and 12. For calculations, use a monotonic measured interval when possible, check process identity, reject changed/reset counters and record precision. Do not derive a rate from `etime` display alone if subsecond accuracy matters.

### 7.3 Memory accounting

ILLUSTRATIVE process RSS = 131072 KiB and VSZ = 1048576 KiB.

- RSS = 131072 / 1024 = **128 MiB**.
- VSZ = 1048576 / 1024 = **1024 MiB = 1 GiB**.
- If reported total RAM is 8 GiB = 8192 MiB, the approximate resident proportion is 128 / 8192 × 100 = **1.5625%**.

The RSS-to-VSZ ratio is not a RAM-utilization metric. The difference between VSZ and RSS does not mean leaked memory or disk swap usage. If two processes each have RSS 128 MiB, shared pages may be counted twice; 256 MiB is a sum of RSS measurements, not necessarily the physical union. Thread rows can repeat process-level memory metrics. Proportional set size (PSS) is an awareness-level alternative for shared-page accounting; defer detailed procfs and memory interpretation to lessons 09 and 10. Avoid broad memory map collection.

## 8. Visibility, reliability and environmental compatibility

| Environment | What may differ | Correct response |
|---|---|---|
| Native Linux | Tool versions, `/proc` mount restrictions such as `hidepid`, local security policy | Observe own authorized process only; do not elevate. |
| Disposable Linux VM | Guest kernel, virtual CPU/memory and independent process tree | Report guest scope; do not infer host process state. |
| WSL 2 | Linux VM/process environment, Windows host processes not ordinary Linux procfs entries | Treat Linux and Windows process inventories separately. |
| Containers | PID namespace, procfs mount scope, UID mapping, cgroup limits; minimal image may use BusyBox tools | Record visible namespace and tool semantics; no host PID namespace access or remount. |
| Shared/cloud host | Authorization, process metadata privacy, restricted procfs | No broad tree or process scan; use approved workload or fixtures. |

An example: the same container worker may be PID 42 inside its namespace and PID 32001 in an ancestor namespace. Those numbers are illustrative; no cross-namespace mapping is presumed. `NSpid` and `NStgid` fields in `/proc/PID/status` can describe identifier hierarchies when supported; their visibility depends on procfs mount context. A missing PID or field may reflect exit, permissions, namespace, race or unsupported implementation. Mark the observation PENDING / BLOCKED where it cannot be safely resolved. Do not treat inaccessible data as zero or proof of absence. Never change namespaces, mount options, security policy or capabilities merely to inspect a process.

## 9. Guided laboratory: inspect an owned parent and child

### 9.1 Admission and resources

This is an observation exercise with one intentionally launched finite child. The commands are for Bash with GNU/Linux procps-ng, PSmisc and coreutils. Prefer a disposable local Linux VM, normal user and console recovery. An authorized private Linux-side shell with the same tools may support this bounded exercise. A shared server is not admitted merely because you can log in. Confirm that even scoped procfs enumeration is allowed. If `pstree` is absent, the parent-edge check remains possible using `ps`; mark the tree command as pending.

No package purchase, GPU, cloud or paid service is required. If tools are missing, consult the previously approved package policy. Typical package names are `procps` (Debian/Ubuntu), `procps-ng` (some other distributions), `psmisc`, and coreutils; verify actual package provenance and version with the distribution documentation. Do not install or escalate privileges during the experiment.

| Limit | Requirement |
|---|---|
| Execution | Non-root; manually admitted private shell; exact newly launched child only |
| Workload | One `sleep 8` waiting task, plus sequential short observation commands |
| Sampling | Two primary samples separated by about one second; record actual time and scope |
| Storage | No workload files, redirects or configuration writes required; optional sanitized worksheet only |
| CPU, RAM, network, GPU | No stress, allocation loop, network requests or GPU operations; ordinary command overhead still exists |
| State change | Launch finite child, then allow natural exit and collect status with `wait`; no signals, priority changes, tracing or service changes |
| Stop | Unexpected permission/identity failure, unsupported fields, expired child or resource/authorization breach; stop further observation, allow the finite child to exit, collect its status when possible |
| Recovery | No host configuration changes to roll back; keep supervising shell until child ends. If unexpectedly blocked, escalate to lab owner rather than signal unknown PIDs. |

Do not execute the lab with `sudo`, root or unknown shell startup configuration. The shell must be dedicated to this exercise, not running unrelated jobs. Do not suspend the child, attach a debugger, create zombies or deliberately generate blocked I/O. If you cannot establish prerequisites, use Section 10 instead. Do not copy raw identifiers, usernames, arguments, command histories or unrelated process information into shared reports.

### 9.2 Preflight

The following commands are observational. Run them only in the admitted shell; inspect each result and stop if an expected command is absent. `ps --version` should identify procps-ng for the advanced fields. `pstree -V` identifies PSmisc where installed. Consult `man ps`, `man pstree` locally for field/option support. If the installed implementation differs, do not assume the GNU/Linux options work.

```bash
id -u
command -v bash ps sleep date
ps --version
command -v pstree
pstree -V
```

For the private shell, predict its process state and ID before starting the exercise. `$$` is the invoking Bash's PID in the main shell; it can retain the original shell PID in a subshell, so do not confuse it with `$BASHPID`. The exercise below is intended as a standalone Bash script run from a private shell; it uses its own `$$` and captures the newly created child with `$!`.

### 9.3 Primary exercise

Read the entire script before executing it. Save it in a new file in your approved private workspace only if you need to run it; review `bash -n` before execution. Alternatively use a dedicated Bash shell and keep the entire script together. The script itself creates no files. The authorization variable is a reminder of manual admission, not a security control proving authorization. Use `LAB_ADMITTED=yes bash ./inspect-owned-child.sh` only after the owner and environment checks. Do not run it with `bash -e`.

The script verifies parent and effective UID using selected fields, then obtains two scoped samples. It does not assume every sample will succeed, and it waits for the child even when an observation fails. A normal short-lived fixture can expire before a command completes; report an incomplete observation rather than trying to replace the PID with a guess.

```bash
#!/usr/bin/env bash
# Only in an admitted private non-root Linux lab.
if [[ ${LAB_ADMITTED:-no} != yes || $(id -u) == 0 ]]; then
    printf 'Refusing: private non-root lab admission required.\n' >&2
    exit 2
fi
set +e
export LC_ALL=C
for tool in ps sleep date id; do
    command -v "$tool" >/dev/null 2>&1 || exit 3
done
parent=$$
owner=$(id -u) || exit 3
printf 'Parent before workload: '
ps -p "$parent" -o pid,ppid,stat,comm || exit 3
sleep 8 &
p=$!
result=0
# ps emits one PPID/EUID row for the selected process.
verify_child() {
    local row actual_parent actual_owner extra
    row=$(ps -p "$p" -o ppid=,euid=) || return 1
    read -r actual_parent actual_owner extra <<< "$row"
    [[ -z $extra && $actual_parent == "$parent" && $actual_owner == "$owner" ]]
}
for sample in 1 2; do
    if ! verify_child; then
        printf 'Sample %s: child identity unavailable or changed.\n' "$sample" >&2
        result=4
        break
    fi
    printf 'Sample %s UTC: ' "$sample"
    date -u +%FT%TZ || { result=4; break; }
    ps -p "$parent,$p" -o pid,ppid,euid,stat,etime,time,pcpu,rss,vsz,nlwp,comm --sort=pid || {
        result=4; break;
    }
    if ! verify_child; then
        printf 'Child identity unavailable after sample %s; observation incomplete.\n' "$sample" >&2
        result=4
        break
    fi
    if [[ $sample == 1 ]]; then
        # A tree collector may itself appear as another child.
        if command -v pstree >/dev/null 2>&1; then
            pstree -p "$parent" || result=4
        else
            printf 'PENDING: pstree unavailable; reconstruct known edges from ps.\n'
            result=4
        fi
        # Display only threads belonging to our selected child.
        if verify_child; then
            ps -L -p "$p" -o pid,tid,ppid,nlwp,stat,comm || result=4
        else
            result=4
        fi
        sleep 1
    fi
done
wait "$p"
child_rc=$?
printf 'Waited for owned child; wait status=%s\n' "$child_rc"
if [[ $child_rc != 0 ]]; then result=5; fi
# Do not inspect a replacement process if the PID has already been reused.
if ps -p "$p" -o pid= >/dev/null 2>&1; then
    printf 'PID currently visible; may be reused. Do not act on it.\n'
    [[ $result != 0 ]] || result=6
else
    printf 'PID not reported by final scoped ps check; not a permanent absence claim.\n'
fi
exit "$result"
```

Script status contract: 0 = all intended command checks and natural wait completed; 2 = admission refusal; 3 = preflight failure; 4 = incomplete observation; 5 = nonzero wait status; 6 = PID still visible after an otherwise successful run. A status of 0 is not proof of application health or mastery. The final `ps` check suppresses output to avoid collecting replacement metadata; nonzero could also mean a tool error. Use the successful child wait and identity records as the primary lifecycle evidence, and treat the final check as supplementary. The script checks a newly captured child before and after the primary samples and before the thread inspection; it does not eliminate the general check/use race. The short-lived child is expected to exit naturally. If the parent is interrupted, the remaining fixture is finite; do not launch another until cleanup is confirmed.

### 9.4 Expected observation and interpretation

ILLUSTRATIVE output shape (IDs and values invented):

```text
Sample 1 UTC: 2026-01-01T00:00:00Z
 PID PPID EUID STAT ELAPSED TIME     %CPU RSS  VSZ  NLWP COMMAND
 100   80 1000 S      00:00 00:00:00  0.0 4096 12000 1 bash
 101  100 1000 S      00:00 00:00:00  0.0 1024  8000 1 sleep
bash(100)-+-sleep(101)
          `-pstree(103)
 PID TID PPID NLWP STAT COMMAND
 101 101 100     1 S    sleep
Sample 2 UTC: 2026-01-01T00:00:01Z
 ...
Waited for owned child; wait status=0
PID not reported by final scoped ps check; not a permanent absence claim.
```

Your actual numbers, names, state flags, resource columns and time formats will differ. A child may still be initializing in the first sample; R or another transient state is possible. A post-sample identity check reduces the chance that a parent-only report is mistaken for a complete sample, but cannot eliminate races. Do not assert an S state without observing it. The parent may be waiting for the collector, and the collector itself can appear. Verify PID and PPID equality between the relevant rows; use two samples to show a consistent relationship if present, not to assert the state was constant throughout the interval. `sleep` is a waiting proxy, not a genuine storage I/O workload or CPU benchmark.

### 9.5 Independent verification and cleanup

1. Confirm that the reported PPID equals the script's parent PID while the child was selected. Compare the numeric effective UID and expected name, accounting for a possible startup race.
2. Draw only the owned process relationship from both observations. Explain whether the `pstree` report agrees, and identify the collector if it appears.
3. Interpret each observed state, elapsed lifetime and CPU time with units. Explain why a zero displayed CPU time does not prove no CPU instructions executed.
4. Check the child's recorded wait status and final scoped check. If final PID is visible, do not inspect or signal it; record possible reuse or incomplete evidence.
5. Return to your private workspace; no child from this experiment should remain under its original identity after successful wait. Keep only a sanitized worksheet if needed. No files were created by the script; if you saved a script, retain or remove only that explicitly identified file after inspection. No recursive deletion.

The timer timestamps are UTC wall-clock labels, not a precise monotonic interval measurement. Only a modest cadence is needed here, and `ps`/`pstree` add process creation and procfs-read overhead. Do not use the lab to establish an application performance improvement.

## 10. Offline and diagnostic practice using fixtures

All rows in this section are SIMULATED, not live observations. The process states are deliberately chosen for interpretation. Never look up or act on these example PIDs.

### Case A — A sleeping parent with runnable workers (worked)

```text
PID PPID STAT NLWP %CPU COMMAND
200  180 S       1  0.2 coordinator
201  200 R       1 78.0 worker
202  200 R       1 76.0 worker
203  200 S       1  1.0 logger
```

The parent is sleeping and has three children. Two workers are runnable/running. A plausible hypothesis is that the coordinator waits while workers perform useful work. A competing hypothesis is that workers repeatedly execute unproductive code. The lifetime CPU columns alone cannot distinguish those explanations. Check workload progress and scoped interval CPU measurements in later lessons. Do not conclude the parent is hung.

### Case B — High load, low CPU (worked)

```text
PID PPID STAT ELAPSED COMMAND
310  300 D      00:32 checkpoint
311  300 S      00:32 helper
```

The checkpoint task is observed in D once. Lesson 03 explains how qualifying uninterruptible waits contribute to load. Investigate repeat observations, I/O pressure, storage/network-filesystem path and logs under authorization; do not infer physical disk failure from D. The child could transition out immediately. No signal or device change follows from this evidence alone.

### Case C — Defunct worker (worked)

```text
PID PPID STAT COMMAND
410  400 S    supervisor
411  410 Z    worker
```

The worker has exited; its termination information has not yet been collected by the relevant parent/reaper. A persistent Z count would justify examining supervisor lifecycle and error handling, not killing the zombie. The original worker no longer runs application computation. A momentary Z can be normal. The evidence does not establish why reaping was delayed.

### Case D — Thread and process distinction (worked)

```text
PID TID PPID NLWP STAT COMMAND
500 500  480    3 Sl   server
500 501  480    3 Rl   server
500 502  480    3 Sl   server
```

The repeated PID represents one process with three threads, not three independent child processes. One thread is runnable/running while two are in S. A process-level row alone could obscure this difference. Do not sum repeated per-process RSS or assume three CPUs are in use.

### Case E — Incomplete visibility (worked)

A container-local worker had PID 42 in an earlier observation. A later `ps -p 42` returns no row. Hypotheses include exit, different PID namespace, restricted procfs visibility or tool error. Verify tool status, namespace context and supervised workload lifecycle. Never guess its host PID or label it stopped solely because it is not visible.

If the live laboratory is not admitted, use these cases for analytical competency; the practical PID-selection, `pstree` and child-wait gate remains pending. Revisit the live exercise only in an appropriate environment.

## 11. Evidence worksheet and troubleshooting method

Use the evidence vocabulary established in the module: OBSERVED for actual admitted execution; DOCUMENTED for known tool behavior; ILLUSTRATIVE for invented examples; SIMULATED for fixtures; RECORDED for provenance-known earlier evidence; CALCULATED for arithmetic; ESTIMATED for planning; HYPOTHESIS for testable explanations; VERIFIED FINDING for independently supported scoped findings; PENDING / BLOCKED for unavailable observations.

Record environment and utility version, timestamp, namespace/credential context without personal identifiers, exact command with sanitized identifiers, exit status, field units, workload definition, sampling interval or cadence, relevant output and limitations. Retain raw evidence privately if allowed. Use consistent pseudonyms for parent/child/thread IDs across reports. Avoid collecting full command arguments, environment variables, file descriptors or unrelated process trees.

| Evidence item | Sample 1 | Sample 2 / completion |
|---|---|---|
| UTC and scope | learner fills | learner fills |
| Known parent and child pseudonyms | learner fills | learner fills |
| PPID relation and effective UID match | learner fills | learner fills |
| State and modifiers | learner fills | learner fills |
| Elapsed lifetime / CPU time and units | learner fills | learner fills |
| RSS / VSZ in KiB | learner fills | learner fills |
| Thread count and tree observation | learner fills | learner fills |
| Command status / unavailable fields | learner fills | learner fills |
| Child wait status and cleanup evidence | not yet applicable | learner fills |

A useful diagnosis sequence:

```text
Define workload symptom and scope
  -> identify fresh authorized PID and parent relation
  -> observe state and relevant resource fields
  -> repeat bounded observation and compare useful progress
  -> formulate at least two competing explanations
  -> choose next safe discriminating measurement
  -> report evidence, uncertainty and escalation boundary
```

If selection or identity is uncertain, stop at that step. If a command fails, record its status; verify implementation, options and authorization before retrying. If `pstree` shows no branch, compare known parent edges and account for exit or compaction. If `ps` unexpectedly shows multiple rows, review your selection syntax (including additive selections), not the unrelated entries. If you suspect a workload fault beyond this lesson's read-only scope, escalate with the evidence rather than mutate the system.

## 12. Engineering applications and trade-offs

| Domain | Application | Engineering boundary |
|---|---|---|
| Software engineering | Inspect shell-launched tools and worker lifetimes | Process snapshots are not debugging traces. |
| Data engineering | Identify producer/consumer and transformation workers | A pipeline relationship does not imply parent-child hierarchy. |
| DevOps / SRE / platform | Establish supervisor and service worker context | Actual service recovery requires authorization and later diagnostic gates. |
| ML / MLOps | Understand preprocessing, data-loader and training process relationships | A quiet parent can coexist with busy workers; correlate training steps and GPU evidence later. |
| GenAI / agent systems | Distinguish an API server, local worker and child helper | Remote agent services may not appear in the local tree. |
| Backend / distributed systems | Inspect a local service's thread/worker architecture | Process tree is not a distributed call graph. |
| Cloud / AI infrastructure | Distinguish namespace-visible process identity and resource limits | Do not infer host capacity, GPU ownership or billable resources from a PID list. |

A targeted snapshot is low-cost, portable across many Linux environments and easy to reproduce. It can miss short-lived children and brief state transitions. Frequent sampling improves temporal coverage but consumes CPU and adds observer overhead. A tree is a convenient structural visualization but cannot replace metrics, logs or functional tests. Correctly scoped diagnosis avoids unnecessary restarts and infrastructure upgrades. Detailed scheduling, profiling and monitoring are deliberately deferred.

## 13. Common mistakes and corrections

| Mistake | Correction |
|---|---|
| A PID identifies the same process forever. | Record fresh identity and scope; reuse is possible. |
| Same name means same workload. | Names can repeat/change; correlate parent, owner and start context. |
| PPID means group ID or job number. | Ancestry, grouping and shell bookkeeping differ. |
| S means broken; R means healthy. | Both can be normal or pathological; check progress and repeated samples. |
| D proves failed disk. | It is a kernel wait state, not a device-failure verdict. |
| Zombie is a stuck running process. | It has exited; investigate reaping. |
| PPID 1 proves an orphan. | It may be created by init; reparenting can also be to a subreaper. |
| `%CPU` is current utilization. | `ps` lifetime ratio differs from interval tools. |
| RSS + VSZ equals RAM use. | Different overlapping concepts; shared memory and virtual reservations matter. |
| Every `pstree` branch is a process. | Braces can represent threads and compaction can hide repeated branches. |
| No row means process never existed. | Exit, namespace, restrictions and races are possible. |
| Successful `wait` or `ps` establishes system health. | Verify only the scoped lifecycle or observation; health requires functional evidence. |
| Permission to read means permission to kill. | Authorization is operation-specific; no signals here. |

## 14. Independent exercises

Attempt these without copying the worked cases or asking for a complete solution. Use no broad process listing. Submit reasoning, scope and uncertainty along with your answers.

1. **Process identity:** Draw a shell with a two-command pipeline, using fictitious distinct PIDs. Explain PPID, PGID, SID and job ID without assuming identical grouping for every shell.
2. **State reasoning:** A simulated process is R at 10:00:00, S at 10:00:01 and D at 10:00:02. Explain what is observed, what is not known between samples and two potential explanations for D. Choose two corroborating checks for later study.
3. **Thread reasoning:** A report has PID 720, TIDs 720/721/722 and `nlwp=3`. Draw the process/thread relationship and explain how a single process can show more than 100% CPU. Why is summing repeated RSS misleading?
4. **Numerical reasoning:** CPU time increases from 6 to 10 seconds over a measured 2-second interval; total elapsed lifetime at the end is 40 seconds. Calculate the interval and lifetime CPU ratios, plus interval share of four fully available logical CPUs. Explain the difference. Convert 196608 KiB RSS to MiB and compute its proportion of 6 GiB reported RAM.
5. **PID-specific inspection:** Repeat the primary exercise once in a fresh authorized shell, independently choosing a minimal field set that can establish parent relation, credentials, state and name. Collect two timestamped samples, sketch the observed tree and verify the finite child was waited for. Do not increase duration, process count or privileges. If tools are unavailable, submit a clearly labeled simulated interpretation and mark live execution pending.
6. **Reaping and visibility:** A simulated report has worker A in Z with parent P, worker B in S with PPID 1, and worker C absent in a container snapshot. Explain the distinctions and the limits of all three findings. Propose safe observations, not remediation commands.
7. **Engineering reasoning:** A training coordinator is S and GPU activity is low. Give two competing explanations, identify which local worker evidence would be useful, and state why process snapshots cannot prove GPU starvation or a training bottleneck. Do not launch ML training or acquire a GPU.

No complete independent exercise answers are provided here. Ask for review of your attempted evidence and reasoning before advancing.

## 15. Mastery verification and next dependency

| Criterion | Evidence required |
|---|---|
| Process fundamentals | Explain process, thread, PID, PPID, TGID, TID, group, session and job without conflating them. |
| State semantics | Correctly explain R/S/D/T/t/Z and modifiers; distinguish zombie and orphan. |
| Selection and ownership | Explain scoped `ps -p`, formatting, credential and identity verification, PID reuse and privacy. |
| Tree interpretation | Reconstruct an owned parent-child edge; distinguish threads, compaction and collector artifacts. |
| Numerical reasoning | Solve independent CPU and memory examples with denominator, units and limitations. |
| Sampling and diagnosis | Distinguish lifetime ratios from interval measurements; defend a hypothesis with alternative and safe next check. |
| Live practice | Two scoped observations, verified parent relation, tree or explicit limitation, child wait evidence and no unrelated changes. |
| Evidence and safety | Correct labels, authorized environment, bounded activity, sanitized report and cleanup; no fabricated execution. |

These formative gates operationalize the roadmap without inventing a numerical scoring threshold. Safety and authorization are mandatory. If practical commands are unavailable, analytical competency may be assessed separately, but the live practical gate remains PENDING / BLOCKED. Revisit the relevant prerequisite and attempt an independent variation if a gate fails. Reading this file or successfully running its commands is not completion of the integrated module or capstone.

**Key principle:** identify the right process within the right scope, interpret state and resource data as observations rather than verdicts, and verify lifecycle through independent evidence. Do not mutate a process simply because a monitor reports an unusual state.

**Next lesson:** [05-pgrep-pkill-kill-signals-and-graceful-termination.md](05-pgrep-pkill-kill-signals-and-graceful-termination.md) — safe discovery, signal behavior and graceful termination. Later lessons 06 (interactive monitoring), 07 (niceness), 09 (procfs), 12 (pidstat), 19 (FD inspection), 20 (tracing), 37 (blocked I/O) and 38 (stuck processes) extend this foundation. Lab 03 reuses the parent-child and wait evidence. The referenced downstream lessons are scheduled files, not claims that their bodies or learner assessments already exist.
