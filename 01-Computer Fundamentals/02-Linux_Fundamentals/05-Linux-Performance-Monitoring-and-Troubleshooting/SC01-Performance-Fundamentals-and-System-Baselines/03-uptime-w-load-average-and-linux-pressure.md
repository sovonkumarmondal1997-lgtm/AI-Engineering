# Uptime, w, Load Average, and Linux Pressure

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `05-Linux-Performance-Monitoring-and-Troubleshooting/`  
**Subcategory:** `SC01-Performance-Fundamentals-and-System-Baselines/`  
**Lesson:** 03 — Initial system-state investigation  
**Level:** Beginner to advanced foundational understanding

## 1. Purpose and learning outcomes

Imagine that a training job slows down, yet a dashboard reports only 10% CPU activity. The Linux load average is 8.0. Has the CPU become overloaded? Not necessarily. Linux load includes certain waiting tasks as well as runnable tasks. You need to distinguish execution demand, time spent executing, and time lost waiting for resources.

This lesson combines the resource model and measurement discipline from the preceding two lessons into a safe first-pass investigation. It introduces Pressure Stall Information (PSI) only at awareness level; detailed stall accounting and cgroup-level interpretation belong to lessons 24 and 25.

After completing the lesson, you should be able to:

- Explain system uptime, boot context and the limitations of uptime as a health indicator.
- Use `uptime` and interpret the header of `w` and the fields of an authorized session row.
- Explain runnable and uninterruptible task states and why Linux load is not a CPU percentage.
- Interpret the one-, five- and fifteen-minute load averages as differently smoothed histories.
- Read `/proc/loadavg` and distinguish its historical estimates from current task counts.
- Compare demand with available logical CPU capacity, explicitly stating scope and assumptions.
- Recognize possible CPU contention, blocked execution and CPU, memory or I/O pressure.
- Correlate timestamped `uptime`, `vmstat` and optional PSI observations with workload progress.
- Form competing hypotheses, identify missing evidence and avoid unsafe corrective actions.

### 1.1 Prerequisite check

| Required knowledge | Revision reference | Check yourself |
|---|---|---|
| Processes and threads, state transitions | Stage 0 `08-Operating-Systems-and-Process-Management/` | Can a task exist without using CPU time? |
| Logical versus physical CPU, memory and storage | Stage 0 CPU, memory and storage modules | Can one serial thread limit a multicore workload? |
| Commands, permissions and shell execution | Stage 1 modules 00–02 | Can you read a file and capture a command exit status safely? |
| Resource demand, capacity and saturation | [Lesson 01](01-resource-model-cpu-memory-storage-network-and-accelerators.md) | Is high utilization proof of a bottleneck? |
| Gauges, sampling and scope | [Lesson 02](02-measurement-baselines-units-sampling-and-observer-overhead.md) | Why can two measurements of the same system disagree? |

If any answer is uncertain, revise the relevant prerequisite before live practice. Completion of a designed lesson is not evidence of learner mastery. Work through concepts, predict the observations, perform the admitted exercise, interpret evidence and then attempt the independent tasks.

## 2. Uptime: how long has the system been running?

**System uptime** is elapsed time since the relevant operating-system boot reference. It describes duration, not performance quality. On ordinary Linux, `/proc/uptime` includes suspend time. A service may have restarted many times during one host boot; its own uptime is a separate measurement.

Think of the operating system as a factory building and a service as one machine inside it. The building may have been open for a week while the machine was restarted five minutes ago. Neither duration tells you whether the machine currently produces correct outputs.

### 2.1 Worked duration example (ILLUSTRATIVE / CALCULATED)

A machine reports uptime of 2 days, 3 hours and 15 minutes.

- Days: 2 × 86,400 = 172,800 s.
- Hours: 3 × 3,600 = 10,800 s.
- Minutes: 15 × 60 = 900 s.
- Total: 184,500 s (51.25 hours).

A high uptime does not demonstrate security patch currency, availability throughout the period or absence of errors. A low uptime may reflect planned maintenance, a new VM, an unexpected reboot or a changed time namespace. Investigate the reason using authorized records rather than assuming a failure.

### 2.2 System time versus elapsed time

Wall-clock timestamps help correlate events. They may change after clock synchronization or administrative adjustments. Elapsed time should use a suitable monotonic clock when measuring intervals. A boot-date display is useful context, not an independent audit of the reboot event.

A VM has a guest kernel and may report a different boot age from its physical host. Containers can expose the host boot reference or a virtualized time view; time namespaces can affect `/proc/uptime`. Some procps releases offer a container-specific uptime display. Check what the installed utility reports. Never infer container creation or service start time solely from the ordinary system uptime.

## 3. Using the `uptime` command

### 3.1 Syntax and first output

Typical procps-ng syntax: `uptime [OPTION]...`. Usually no privilege escalation is necessary for a normal procfs view. The utility obtains system-duration, load and session information from OS interfaces; it does not benchmark the system.

In an admitted environment, type `uptime`. The following is **ILLUSTRATIVE**, not a recorded observation:

```text
 14:30:00 up 2 days,  3:15,  1 user,  load average: 1.20, 0.80, 0.40
```

| Field | Meaning | What it does NOT establish |
|---|---|---|
| `14:30:00` | Displayed current local wall time | An accurate monotonic sampling timestamp |
| `up 2 days, 3:15` | Reported boot-relative duration | Application uptime or service availability |
| `1 user` | Count derived from available login/session records | Exactly one human, process or active workload |
| `1.20` | Short-horizon load estimate | 120% CPU activity |
| `0.80` | Medium-horizon load estimate | Exactly 0.8 tasks at present |
| `0.40` | Long-horizon load estimate | Complete history of the preceding 15 minutes |

The comma-separated load values are discussed in section 5. Counts can be fractional because they are smoothed estimates of task populations.

### 3.2 Useful options and operational behavior

| Example | Purpose | Limitation |
|---|---|---|
| `uptime` | Default overview | Check implementation and reported scope |
| `uptime -p` | Human-readable duration in procps | Not a stable machine-readable format |
| `uptime -s` | Reported boot date/time in procps | Wall-time context; not service start time |
| `uptime --help` | Inspect available options | BusyBox and GNU Coreutils implementations differ |
| `uptime -V` | Version in procps-ng | Other implementations may use different options |

Some newer procps versions support `-c`/`--container` and `-r`/`--raw`; consult the installed documentation before using them. These are optional awareness, not a requirement. Prefer structured kernel fields for scripts rather than parsing localized prose.

A status of 0 normally means the command completed successfully. It does not mean that the machine is healthy. A nonzero status or absent utility requires investigation of tool availability, option compatibility and procfs access. The shell may return 127 when it cannot find a command. Use `command -v uptime` to check resolution; do not install packages or elevate privileges automatically.

## 4. Using the `w` command and understanding sessions

### 4.1 Purpose and output

`w [options] [user]` (procps-ng) adds login/session context to a system overview. It can report terminal information and the current command for a session, depending on implementation and available records. It is not a complete process inventory or an authentication audit.

**Privacy boundary:** run `w` only in a previously admitted, private, single-user VM with no other people's sessions, and only with your own harmless fixture/session. Do not run it on a shared server or copy raw session rows into a report. Even your own command line can contain secrets. In any other environment use the following fixture.

```text
 14:30:00 up 2 days,  3:15,  1 user,  load average: 1.20, 0.80, 0.40
USER     TTY     FROM        LOGIN@   IDLE   JCPU   PCPU WHAT
learner  pts/0   lab-local   14:25    0.00s  0.12s  0.03s bash
```

This is **ILLUSTRATIVE**; `lab-local` and `learner` are fictional identifiers. Layout and field availability vary.

| Column | Interpretation |
|---|---|
| `USER` | Login/session account name, not necessarily a unique person |
| `TTY` | Terminal associated with the session |
| `FROM` | Origin information, when available/enabled; potentially private |
| `LOGIN@` | Reported login time for the session |
| `IDLE` | Terminal/session inactivity estimate, not CPU idleness |
| `JCPU` | CPU time attributed by procps to processes associated with the terminal, including current background jobs but not former background jobs |
| `PCPU` | CPU time attributed to the displayed current process |
| `WHAT` | Command associated with the session; potentially contains secrets |

CPU-time columns are accumulated times, not instantaneous CPU percentages. `IDLE` does not tell you whether background computation is idle. Do not add JCPU and PCPU as independent CPU consumption: the current process may already be included in JCPU.

### 4.2 Useful options and limitations

| Example | Purpose |
|---|---|
| `w` | Display overview and session information |
| `w -h` | Suppress header (does NOT hide session information) |
| `w -s` | Short format; omits login time and CPU-time columns in procps |
| `w --help` | Inspect supported options |
| `w -V` | Show procps version if supported |

The `-f` option toggles origin display; it is not a reliable privacy safeguard because defaults vary. User selection is not authorization. Some versions obtain session information from systemd or utmp records; terminal-based options may count multiple terminals belonging to one account. A container without login records may display zero sessions while running many active tasks. A missing `w` does not prevent conceptual study or aggregate load collection.

**Decision rule:** use `uptime` for aggregate triage; use `w` for authorized private-session context only. Later lesson 04 teaches process selection and ownership in more detail.

## 5. Linux load average: demand including certain waits

### 5.1 From an application to scheduler-visible tasks

A process is a running program instance; it may contain several threads. Linux schedules tasks (schedulable entities), so a multithreaded application can contribute more than one task to load.

```text
             Runnable tasks (R)
       running on CPU OR ready to run
                      |
                      v
           Scheduler and CPU capacity
                      |
          +-----------+-----------+
          |                       |
          v                       v
   Work progresses        Resource wait begins
                           |                 |
                      S: interruptible   D: uninterruptible
                      sleep, usually      qualifying wait can
                      not counted        contribute to load
                           |                 |
                           +--------+--------+
                                    v
                              Task becomes runnable
```

The drawing is a simplified conceptual path, not a complete kernel state machine. A task can repeatedly transition between states; state flags and kernel accounting details matter.

| State | Typical meaning | Ordinary contribution to Linux load |
|---|---|---|
| R | Executing or ready to execute | Yes |
| S | Interruptible sleep, waiting for an event | No |
| D | Uninterruptible sleep, often I/O or another kernel wait | Qualifying tasks contribute |
| T/t | Stopped or traced | Not ordinary runnable demand while stopped |
| Z | Exited but not yet reaped | No running demand |

Do not equate D with physical disk failure. A task can be waiting on a remote filesystem, a kernel synchronization mechanism or another device. Certain kernel task flags exclude waits from load accounting; this is not an exact count obtained by searching `ps` output for the letter D. Later lessons teach deeper process and blocked-I/O diagnosis.

### 5.2 How the kernel calculates load

Linux maintains a global active-task estimate derived from runnable and qualifying uninterruptible-task accounting. Per-CPU information is folded into a global estimate. The kernel updates three exponentially smoothed values, nominally about every five seconds; implementation details include fixed-point arithmetic, distributed accounting and handling of tickless CPUs.

The displayed values are commonly called the 1-, 5- and 15-minute load averages. These are exponential smoothing time constants, not three exact rectangular windows. Older observations still have decreasing influence. The same underlying demand can produce different displayed estimates because their histories differ.

```text
Runnable + qualifying uninterruptible task accounting
                         |
                periodic active estimate
                         |
        +----------------+----------------+
        |                |                |
    fast smoothing   medium smoothing  slow smoothing
      ~1 minute        ~5 minutes       ~15 minutes
        |                |                |
        +----------------+----------------+
                         |
              /proc/loadavg -> uptime / w
```

You are not expected to reproduce exact fixed-point kernel calculations, nor tune scheduler parameters. The purpose is to understand why changes persist in the displayed values.

### 5.3 Optional mathematical model (CALCULATED, idealized)

An ideal exponential update is:

```text
L_new = L_old × exp(-dt / tau) + A × (1 - exp(-dt / tau))
```

Here `A` is the active-task estimate, `dt` is the update interval in seconds, `tau` is the smoothing time constant in seconds and `L` is the smoothed load. The exponential term is dimensionless. For one-minute smoothing with a five-second update, the old-load weight is approximately `exp(-5/60) = 0.9200`.

If the previous load is 2 and the current active estimate is 8:

```text
L_new = 2 × 0.9200 + 8 × 0.0800
      ≈ 2.48
```

Notice that load does not instantly jump from 2 to 8. For a constant active estimate of 8 starting from load 0, an idealized continuous model gives `L(t) = 8 × (1 - exp(-t/tau))`. After 60 seconds:

| Horizon | Time constant | Approximate load after 60 s |
|---|---:|---:|
| Short | 60 s | 5.06 |
| Medium | 300 s | 1.45 |
| Long | 900 s | 0.52 |

All values are calculations from an idealized model, not kernel execution output. The real algorithm uses discrete sampling and fixed-point rounding. The exact displayed hundredths may differ. You do not need to study exponentials formally yet; the essential idea is that recent observations receive greater weight and the short estimate responds faster.

### 5.4 Reading patterns, not predicting the future

| Illustrative 1 / 5 / 15 minute values | Possible interpretation | Verification |
|---|---|---|
| `0.20 / 0.30 / 0.40` | Recent demand lower than longer history | Compare workload progress and current task counts |
| `4.00 / 2.00 / 1.00` | Recent demand higher than longer history | Check runnable/blocked counts, CPU activity and PSI |
| `2.00 / 4.00 / 6.00` | Demand may have eased recently | Check current resource state and service recovery |
| `8.00 / 8.00 / 8.00` | Relatively stable smoothed demand or coincident histories | Determine whether tasks are running or waiting |
| `0.05 / 0.10 / 0.20` | Little visible recent load | Verify that expected work is actually arriving and completing |

Ordering is a clue about recent history, not proof of monotonic increase/decrease, exact event timing, or what will happen next. Repeated reads less than the kernel update cadence can return identical load values. Do not mistake repeated identical values for a frozen system.

## 6. Reading `/proc/loadavg` and `/proc/uptime`

Procfs presents kernel-generated information through file-like interfaces. `cat` reads the selected file without changing its state. A later read may differ; the fields are not a transactional snapshot of every resource.

Illustrative `cat /proc/loadavg`:

```text
1.20 0.80 0.40 3/240 8123
```

- First three numbers: smoothed load estimates.
- `3/240`: three currently runnable kernel scheduling entities out of 240 existing entities in the reported view. These include threads; the numerator is not the number of D-state tasks and is not the 1-minute load.
- `8123`: most recently allocated process identifier as presented by this interface (namespace context matters). It is not necessarily a live process, the busiest process, or a process you are authorized to inspect. Omit this identifier from published evidence.

For privacy-preserving aggregate capture use:

```bash
awk '{print $1, $2, $3, $4}' /proc/loadavg
```

This is not a complete parser for all procfs failures. Confirm successful command status, field count, numeric values and actual scope before using the values; otherwise mark them unavailable.

Illustrative `cat /proc/uptime`:

```text
184500.00 553500.00
```

Both numbers are seconds. The first is elapsed uptime; the second is accumulated CPU idle time. On multicore systems idle time is summed across CPUs and can exceed uptime. For a hypothetical four-CPU machine that had four CPUs online throughout the period, cumulative idle fraction would be `553500 / (4 × 184500) = 75%`. This is a simplified lifetime calculation, not current utilization, and not valid across changing CPU capacity or incompatible scope. Do not use it to diagnose a current incident.

`uptime` and `/proc/loadavg` can be compared approximately when read close together from the same view. A mismatch may result from timing, rounding, implementation or a virtualized view. Do not force equality between observations at different times.

## 7. Load average versus logical CPU availability and utilization

### 7.1 Distinguish the measures

| Quantity | Unit | Meaning |
|---|---|---|
| Load average | Smoothed task count | Recent runnable and qualifying uninterruptible demand |
| CPU utilization | % of specified CPU time | Fraction of accounted interval spent in defined activity states |
| Runnable count | Tasks | Instantaneous or sampled current execution demand |
| CPU capacity | CPU equivalents or logical CPU count, as defined | Potential scheduling capacity under stated constraints |
| PSI | Stall-time proportion or cumulative microseconds | Time lost to scarcity, not task count |
| Application throughput | Completions per second | Useful work completed under a defined workload |

With four equally available logical CPUs, four continuously runnable tasks can potentially occupy all four. Eight continuously runnable tasks can create competition. However, eight tasks including six waiting tasks need not consume eight CPU equivalents. Logical CPUs may share physical execution resources through SMT; affinity, CPU sets, quotas and virtual-machine scheduling further constrain capacity.

`nproc` reports a tool-version-dependent count available to the current process. It can differ from online or installed CPUs and may be affected by OpenMP settings and, depending on version, cgroup quotas. `nproc --all` reports installed processing units under GNU semantics, not guaranteed entitlement. Treat both as context only. Lesson 08 establishes topology and lesson 24 establishes cgroup entitlement. Do not silently combine host load with container-local CPU availability.

### 7.2 Worked examples (ILLUSTRATIVE / CALCULATED)

Assume the same host scope, four equally available logical CPUs and fixed capacity. A useful dimensionless **load-to-capacity ratio** for context is `load / CPU count`. It is not utilization.

| Load | Logical CPUs | Ratio | Interpretation |
|---:|---:|---:|---|
| 1.0 | 4 | 0.25 | Demand estimate is one quarter of nominal task-slot count; no CPU % implied |
| 4.0 | 4 | 1.00 | Demand estimate equals nominal count; need actual activity and waiting evidence |
| 8.0 | 4 | 2.00 | Demand estimate exceeds nominal count; could be runnable competition, waits or both |

Now compare two hypothetical current steady conditions with identical approximate load 8:

```text
Case A — eight continuously runnable tasks
CPU slots: [R] [R] [R] [R]     Ready queue: R R R R
Likely CPU competition (verify actual CPU time and progress)

Case B — two runnable tasks and six qualifying blocked tasks
CPU slots: [R] [R] [ ] [ ]     Waiting: D D D D D D
Potentially unused CPU slots despite similar load
```

With four full CPU equivalents available, if a workload consumes 6 CPU-seconds in a 2-second measurement interval, its average use is 3 CPU equivalents, or 75% of that stated capacity. This is a CPU-time calculation, independent of the load estimate.

A container may have an affinity mask containing four logical CPUs but a sustained quota of 0.5 CPU equivalent. Even the count four is then not the guaranteed CPU-time budget. Do not compute a host-load-to-container-quota ratio as a diagnostic conclusion. Instead obtain aligned workload and cgroup observations later.

## 8. Resource-pressure fundamentals

Resource pressure describes execution delays caused by scarcity. Consider three possible situations:

- CPU pressure: a runnable task cannot immediately obtain CPU execution capacity.
- Memory pressure: reclaim or other memory-related stalls impede progress; low free RAM alone does not prove pressure.
- I/O pressure: tasks lose progress waiting on I/O-related resources; this does not identify a particular disk or process.

Linux PSI provides a way to observe resource-related stall time. It is a different signal from load, CPU accounting percentages and device utilization. High utilization can coexist with little pressure if useful work progresses without significant competition. Low aggregate CPU usage can coexist with substantial pressure in a restricted scope or with waiting tasks.

### 8.1 Introductory PSI output

Read-only interfaces, when available: `/proc/pressure/cpu`, `/proc/pressure/memory`, `/proc/pressure/io`. The following memory example is **SIMULATED**:

```text
some avg10=12.00 avg60=4.00 avg300=1.00 total=2500000
full avg10=2.00 avg60=0.50 avg300=0.10 total=400000
```

`some` describes time when at least some tasks are stalled on the resource. `full` refers to periods when all non-idle tasks in scope are stalled together, where meaningful. System-wide CPU `full` is undefined; newer kernels may display zero for compatibility, while older kernels may omit it. A zero there is not proof of no CPU waiting.

The averages are recent stall-time percentage trends with approximately 10-, 60- and 300-second horizons, not percentages of memory occupied or ordinary CPU utilization. `total` is cumulative stall time in microseconds. Do not add CPU, memory and I/O percentages: stalls may overlap and the accounting scopes matter.

If `some total` changes from 2,500,000 to 2,800,000 microseconds over a measured comparable 10-second interval, the change is 300,000 µs, or 0.3 s. The custom interval stall proportion is `0.3 / 10 × 100 = 3%` (CALCULATED). This does not have to equal the displayed `avg10` because the averaging method and timing differ. If the counter resets or scope changes, reject the interval instead of reporting a negative rate.

PSI depends on kernel configuration, boot settings and namespace exposure. If the file is absent, permission-denied or malformed, record `PENDING / BLOCKED` with the reason. Do not substitute zeros. Cgroup-specific pressure may differ from host-wide pressure; detailed interpretation and controller interfaces are reserved for lessons 24 and 25. Do not write PSI triggers or change kernel settings in this lesson.

## 9. First-pass investigation with `vmstat`

`vmstat [delay [count]]` is usually supplied by procps. The roadmap's `vmstat 1 3` requests three reports with a one-second interval. The first row commonly contains CPU/rate averages since boot; subsequent rows describe successive intervals. Process and memory fields are sampled current observations in all rows. Therefore three reports normally give two fresh CPU interval rows. If three fresh intervals are required use `vmstat 1 4`, within the roadmap's bounded observation policy.

For this lesson focus on:

| Field | Meaning | Caution |
|---|---|---|
| `r` | Runnable tasks (running or ready) | Sample, not load average |
| `b` | Tasks blocked waiting for I/O completion as reported by vmstat | Not a complete count of all D-state waits |
| `us` | User-mode CPU time share (includes nice in typical vmstat) | Aggregate may hide per-core saturation |
| `sy` | System-mode CPU time share | Not inherently wasted time |
| `id` | Idle CPU time share | Low or high alone does not establish health |
| `wa` | I/O wait accounting share | Not disk request latency or a reliable standalone bottleneck metric |
| `st` | Stolen virtual CPU time share where supported | Guest context; not ordinary application CPU demand |

Inspect actual column labels and version. `vmstat 1 3` is finite; omitting count after a delay generally runs indefinitely. Use only bounded invocations; if unexpectedly long, interrupt your own foreground collector with Ctrl-C and record incomplete evidence. Detailed memory, paging, units and I/O statistics are taught in lesson 11.

## 10. Guided practical: authorization, environment and evidence

### 10.1 Admission checklist

- Use a previously authorized ordinary-user Linux lab; preferably a disposable single-user VM. Do not assume access implies authorization.
- Confirm environment and scope, private shell and a private location for notes. Do not run as root. No package installation, sudo, system configuration changes, service restarts, CPU-affinity modifications or deliberate resource saturation.
- `w` is restricted to a private single-user VM; use its fictional output elsewhere. Even in that VM do not copy command lines, usernames, terminal identifiers, remote addresses or PIDs into shared notes.
- Aggregate read-only observations are allowed only within the approved scope. A container might expose host-wide procfs information; if host data are outside your authorized scope, skip those readings and use the fixtures.
- Check available tools and use local help/manuals. Typical procps tools include `uptime`, `w`, `vmstat`; `nproc` and `date` typically come from coreutils, while `awk` has distribution-dependent implementations. BusyBox options/output can differ. Missing or restricted commands are not grounds for elevating privileges.
- Use one collector group at a time, at most three bounded observation rounds. Stop if permission fails, unexpected data appears, scope is uncertain or the system becomes unresponsive. No deliberate high-load or blocked-I/O experiment is necessary.

This lesson does not require GPU hardware, a paid API, remote connectivity or Python. Retain only sanitized aggregate values. Do not publish raw terminal logs.

### 10.2 Preflight (execute only after manual admission)

```bash
id -u
command -v uptime
command -v vmstat
command -v awk
command -v date
command -v nproc
```

Run each command separately and inspect results. If the first prints 0, stop; use a non-root lab. Missing tools mean the relevant live step remains pending. For optional `w`, check `command -v w` and its local documentation only in the admitted private VM. Verify local `man uptime`, `man w`, `man vmstat` where installed; these are functional references to your exact tool environment.

Record environment type, kernel release if allowed (`uname -r`), installed tool version, stated resource scope and UTC time. Avoid unnecessary identifying values. `uptime -V` and `vmstat -V` are procps options, not universal switches.

### 10.3 Guided activity A: one aggregate snapshot

Run these commands one at a time, only where their data are authorized:

```bash
LC_ALL=C date -u +%FT%TZ
LC_ALL=C uptime
LC_ALL=C awk '{print $1, $2, $3, $4}' /proc/loadavg
LC_ALL=C cat /proc/uptime
LC_ALL=C nproc
```

`LC_ALL=C` selects a consistent locale for the invoked command, not for the whole shell. The UTC timestamp helps correlate observations. It is not a monotonic elapsed timer. The `awk` statement omits the last PID. Verify each exit status immediately (in a shell without automatic exit on failure): `printf 'exit=%s\n' "$?"`. On failure record the error privately, redact identifiers, and stop the affected activity rather than interpreting empty output.

Expected result: current aggregate values, which may not match the fictional examples. Explain the first three load fields, the current runnable population and the scope of the CPU count. Compare `uptime` and the `/proc` values only if their reported views match. Do not infer a bottleneck from this snapshot.

### 10.4 Guided activity B: compare with short-interval resource activity

The following Bash block is a bounded, read-only observation procedure. The literal `yes` confirmation is not a substitute for real authorization. The block is intentionally a subshell so `exit` does not close your interactive shell. Run only after verifying the previous checklist. It records start/end timestamps and prints only aggregate information; do not copy raw output containing unexpected sensitive fields.

```bash
(
  export LC_ALL=C
  if [ "$(id -u)" -eq 0 ]; then
    printf 'STOP: ordinary user required\n' >&2
    exit 1
  fi
  printf 'Authorized aggregate view and lab admission confirmed? (yes/no) '
  IFS= read -r admitted || exit 1
  [ "$admitted" = yes ] || exit 1
  for tool in date uptime awk vmstat cat; do
    if ! command -v "$tool" >/dev/null 2>&1; then
      printf 'PENDING: missing %s\n' "$tool" >&2
      exit 1
    fi
  done
  date -u +%FT%TZ || exit 1
  uptime || exit 1
  awk '{print $1, $2, $3, $4}' /proc/loadavg || exit 1
  vmstat 1 3 || exit 1
  for resource in cpu memory io; do
    path="/proc/pressure/$resource"
    printf 'PSI %s\n' "$resource"
    if [ -r "$path" ]; then
      if ! cat "$path"; then
        printf 'PENDING: PSI read failed; stop this collection\n' >&2
        exit 1
      fi
    else
      printf 'PENDING: PSI missing or not readable\n'
    fi
  done
  awk '{print $1, $2, $3, $4}' /proc/loadavg || exit 1
  date -u +%FT%TZ || exit 1
)
```

This procedure does not guarantee a common atomic snapshot. The readings are sequential, and load and PSI estimates already reflect earlier time horizons. Annotate the collection start/end time and the two fresh vmstat intervals. If anything fails, check the outer subshell status immediately and preserve only the admitted partial evidence; success still does not establish system health. Missing PSI explicitly remains pending even if the rest of the procedure returns 0. Before drawing conclusions, inspect the field labels and values for malformed data.

Optionally repeat once after at least a few seconds while the **same ordinary existing authorized workload** is progressing (or while no intentional test workload is running). Do not launch a stress test, manufacture D-state or compete with other processes. If workload conditions change, record the difference rather than calling this a controlled comparison. A quiet environment is a valid outcome; use the cases below to study high load.

### 10.5 Guided activity C: session interpretation

Only in the private single-user VM described above: run `w` and interpret its header and your own harmless session. Compare with `uptime`. If you choose `w -s`, explain which fields disappear; do not use `-f` as a redaction mechanism. Record only whether session information was available, whether the header agreed approximately, and how you interpreted the fields. Do not save raw session output. If the environment is not suitable, analyze the fictional row in section 4 and mark live session inspection pending.

### 10.6 Cleanup and recovery

These procedures create no workload files or persistent configuration changes. Close the collector if it has not terminated; interrupt only your own foreground command. Do not kill arbitrary PIDs, clear caches, reboot, adjust limits or restart services to improve a measurement. Retain sanitized notes in the existing private lab workspace if required. No privileged recovery is necessary for this read-only lesson. Escalate real faults to the system owner.

## 11. Guided diagnostic cases (all SIMULATED)

The following fixtures assume comparable host scope, four equally available logical CPUs, no relevant quota change, stable observation windows and valid interval data. `busy` here means `us + sy` for the simplified CPU fixture, which assumes no other active categories. PSI columns show illustrative recent `some avg10` values, not the same interval as the CPU fields. They are clues, not proof. `progress` refers to the same workload and correctness contract relative to baseline.

| Case | Load 1/5/15 | r | b | us | sy | id | wa | st | CPU PSI | Memory PSI | I/O PSI | Progress |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|
| A | 8.0/7.0/5.0 | 8 | 0 | 88 | 10 | 2 | 0 | 0 | 45% | 0% | 0% | Slow |
| B | 8.0/6.0/4.0 | 1 | 6 | 7 | 3 | 65 | 25 | 0 | 0% | 1% | 40% | Slow |
| C | 1.0/1.0/1.0 | 1 | 0 | 24 | 1 | 75 | 0 | 0 | 0% | 0% | 0% | Slow serial phase |
| D | 0.2/2.0/4.0 | 1 | 0 | 2 | 1 | 97 | 0 | 0 | 0% | 0% | 0% | No new input |
| E | 3.0/2.0/1.0 | 2 | 1 | 25 | 10 | 55 | 10 | 0 | 5% | 35% | 12% | Slow |

CPU columns are percentages. Values are made up for reasoning; no real host was subjected to these conditions.

### Case A — possible CPU contention

Observation: runnable count is greater than nominal capacity, CPU time is predominantly active and CPU pressure is elevated. Hypothesis: the workload competes for CPU execution time. Alternative: some of that CPU consumption may be unrelated background work; an effective quota or affinity restriction could also contribute. Next checks: per-logical-CPU activity (lesson 13), owned process activity (lesson 12), and workload scope and entitlement (lesson 24). Verify that throughput actually responds to a separately authorized controlled workload change. Do not change system priority here.

### Case B — high load, low CPU activity

Observation: `us + sy = 7 + 3 = 10%`, while six blocked tasks and elevated I/O stall indicators coexist with load 8.0. Hypothesis: blocked execution contributes to high load and poor progress. Check timestamp-aligned device latency/queue statistics (lesson 15) and owned task states (lesson 04). Alternatives include a remote filesystem or other kernel/device wait, a scope mismatch, or a lagging load estimate. A single I/O-wait percentage does not prove a failing disk. Do not attempt to force a blocked task to exit.

### Case C — low average utilization can hide a serial bottleneck

Observation: aggregate CPU activity is 25%. With four equally available CPUs, one fully occupied logical CPU and three idle CPUs could produce that average. Hypothesis: a serial phase limits progress. Check per-core activity and owned thread/process data. Alternatives include intermittent waiting or an unrelated busy task. Low aggregate load and PSI do not rule out a resource-capacity limit for one serial computation. Do not claim success by increasing thread count without controlled correctness and throughput checks.

### Case D — low load does not prove health

Observation: recent load is low and the 15-minute estimate remains higher. Work has stopped arriving. Hypothesis: an upstream input or scheduling condition is limiting throughput, or no input is expected. Check authorized workload logs and expected input counts or service readiness. Alternative: ordinary idle period. Do not provision more CPU merely because work stopped; nor declare recovery just because the load fell.

### Case E — memory pressure as a candidate

Observation: memory PSI is elevated, with some I/O waiting and slow progress. Hypothesis: memory reclaim-related stalls may contribute. Check available memory, swap rates, cgroup limits and time-correlated progress (lessons 10, 11, 24, 25). Alternative: storage waits or multiple simultaneous constraints. Neither memory occupancy nor a single pressure reading establishes a memory leak or OOM. Use simulated evidence until later admitted labs.

### Decision flow

```text
Slow or failed useful work?
    | no -> record healthy-looking observations, not a health guarantee
    | yes
Confirm scope, workload, baseline and time alignment
    |
Check load pattern + current runnable/blocked counts + CPU activity
    |
    +-- runnable demand + busy cores -> CPU hypothesis
    +-- blocked demand + stall clues -> I/O/other waiting hypothesis
    +-- memory stall clues          -> memory hypothesis
    +-- little visible pressure     -> serial phase, upstream, scope,
                                       historical lag or other explanation
    |
Select independent corroborating observations and competing explanation
    |
State uncertainty; later authorized discriminating test -> verified finding
```

A symptom may have several causes. Record hypotheses separately from findings; stop at an escalation boundary if the required measurement is not authorized or the environment is unsafe.

## 12. Evidence worksheet and independent verification

Use the labels established in the roadmap: OBSERVED (executed in an admitted scope), DOCUMENTED, ILLUSTRATIVE, SIMULATED, RECORDED (known provenance), CALCULATED, ESTIMATED, HYPOTHESIS, VERIFIED FINDING and PENDING / BLOCKED. A successful collector exit is evidence of execution, not proof of cause. A fixture can demonstrate analytical understanding but not live Linux operation.

Complete this template without raw names, PIDs, host identifiers or command arguments:

| Field | Your entry |
|---|---|
| Admission and environment | VM/native/WSL/container; approved scope |
| UTC start and end; actual sampling cadence | |
| Kernel/tool versions; command and exit status | |
| Workload purpose, input and progress metric | |
| Boot-relative duration and scope | |
| Load 1/5/15 at beginning and end | |
| Current runnable/total entities | |
| CPU count context and limits known/unknown | |
| vmstat initial row versus two interval rows | |
| CPU, memory, I/O PSI availability and values | |
| `w` authorized? session interpretation only | |
| Observed symptom and comparable baseline | |
| Competing hypotheses and evidence for/against | |
| Missing metrics and next verification step | |
| Cleanup and sanitized evidence status | |

For independent verification, compare load values from two interfaces in a common scope and close time range, then verify that you can explain discrepancies. Because both interfaces may use the same kernel data, agreement does not provide independent causal proof. Corroborate with different measurements such as current runnable/blocked task counts and workload progress. Distinguish historical smoothing from interval observations. A missing PSI file means stall evidence is unknown, not that pressure is zero.

## 13. Compatibility, engineering applications and trade-offs

| Environment | Important constraint |
|---|---|
| Native Linux | Physical and logical capacity differ; aggregate information may cover other users |
| Disposable VM | Guest load, uptime and virtual CPUs differ from physical-host conditions; steal time can matter |
| WSL | Linux guest lifetime, procfs exposure and session tooling depend on WSL mode/version/configuration |
| Container | Host-like load or memory view can coexist with process-local CPU restrictions; virtualized procfs or time namespaces may change results |
| Minimal distro | BusyBox or alternate utility implementation can have different options; `w` or PSI may not be available |
| Cloud/shared server | Read access is not blanket authorization; scope, privacy and noisy neighbors complicate comparison |

The same diagnostic principles apply to engineering work:

| Area | Example | Trade-off |
|---|---|---|
| Software/backend | Triage delayed local request processing | Fast aggregate observation is cheap, but hides per-worker behavior |
| Data engineering | Investigate an ETL stage that stops progressing | Larger workers may increase demand without improving I/O |
| DevOps/SRE/platform | Begin authorized host triage with load and interval activity | Alert thresholds require workload and capacity context |
| ML/MLOps | Check whether training host demand or stalls coincide with slower steps | CPU load cannot reveal GPU utilization or training correctness |
| GenAI/agents | Investigate slow inference or a queue of tool jobs | Host-level pressure is not token throughput or end-to-end latency |
| AI infrastructure/cloud | Distinguish compute competition from waiting before capacity changes | Scaling can waste money if the actual constraint is elsewhere |

Frequent polling consumes resources and may collect the same smoothed values repeatedly. Long sampling intervals hide bursts. Select cadence according to the diagnostic question (lesson 02). Preserve workload correctness, reliability, authorization and cost constraints instead of optimizing a single number. Never autoscale, terminate or restart based on one load reading in this foundational exercise.

## 14. Common mistakes

| Incorrect assumption | Correct reasoning |
|---|---|
| Load 8 means CPU 800% | Load is a smoothed task-count estimate; CPU % requires CPU-time accounting |
| Load greater than CPUs proves CPU overload | Check runnable/blocked tasks, effective capacity, CPU activity and progress |
| One-minute average is the current runnable count | It is a smoothed history; `/proc/loadavg` also reports current runnable count separately |
| 15-minute load includes only exactly 15 minutes | Exponential smoothing retains decaying older influence |
| All D-state tasks are waiting for a broken disk | Qualifying uninterruptible waits can arise from multiple kernel/resource causes |
| Low CPU activity proves the host is fast | Serial limits, waits, no input and scope mismatch remain possible |
| Zero login sessions means no running workloads | Daemons and container processes may not have login sessions |
| `w -h` hides private session details | It suppresses the header, not session content |
| Uptime proves continuous service health | Boot duration and service readiness are different |
| `vmstat` first row gives the last second | CPU/rate fields commonly summarize since boot; process/memory fields are snapshots |
| PSI zero or absent proves no stall | Missing is unknown; system CPU full is not meaningful even if displayed zero |
| A successful command proves a diagnosis | Confirm workload impact, comparable data and discriminating evidence |

## 15. Independent practice — attempt before requesting solutions

Do not manufacture resource exhaustion or use real unauthorized logs. Label all fixture work SIMULATED or CALCULATED and all live work appropriately.

1. Interpret fictional `uptime` output showing 1 day 4 hours 30 minutes and load `3.20, 1.50, 0.70`. Convert the duration to seconds. Explain what each number can and cannot tell you.
2. Interpret fictional `/proc/loadavg`: `6.40 4.10 2.00 2/310 9999`. Identify current runnable and existing tasks. Explain why the last field is not a target for signal delivery. With eight nominal logical CPUs, calculate the load-to-count ratio and explain why it is not CPU utilization.
3. A four-CPU host reports load `7.00, 5.00, 3.00`, `r=1`, `b=5`, user 8%, system 4%, idle 68%, I/O wait 20%. Propose the leading and an alternative hypothesis, two corroborating observations and the evidence needed to distinguish them. Do not state a verified root cause.
4. A fictional service's throughput halves despite a load estimate of 0.8 on an eight-CPU host. The expected input count is unchanged. Name two possible explanations and identify an observation that could discriminate them.
5. A memory PSI `some total` rises from 900,000 to 1,350,000 µs over a measured 15-second interval. Calculate the custom stall-time fraction. Repeat the reasoning for a counter reset to 100,000 µs: what should be reported instead of a negative fraction?
6. Perform the admitted aggregate exercise or use cases A–E. Fill in the evidence worksheet, explain initial versus interval rows and compare two sources. State the limitation of readings from different windows. If PSI is missing, record the exact missing-data status and propose a safe alternative observation. If `w` is not admitted, interpret the fictional session and mark live verification pending.
7. Explain, without notes, how equal load values can appear on hosts with different CPU activity. Draw the scheduler/resource path and identify why `sleep` is not a way to create a genuine blocked-I/O experiment.

No complete independent exercise solutions are provided here. Ask for feedback after attempting them.

## 16. Mastery gate and next learning dependency

The following is a proposed formative gate implementing the roadmap's objectives; it is not a new numerical pass threshold. Every mandatory criterion must be satisfied before you treat this lesson's corresponding capability as mastered.

| Criterion | Evidence required |
|---|---|
| Uptime and sessions | Explain duration, session count, JCPU/PCPU/IDLE and privacy boundaries |
| Load semantics | Describe runnable and qualifying uninterruptible tasks and all three exponential horizons |
| Numerical reasoning | Correct duration, load-to-capacity and stall-time calculations with explicit units/scope |
| Measurement discipline | Distinguish current task counts, smoothed history, initial vmstat averages and fresh interval rows |
| Pressure awareness | Explain CPU/memory/I/O stalls, system CPU full caveat and missing versus zero |
| Diagnosis | Defend a high-load/low-CPU hypothesis with two corroborating measurements and one competing explanation |
| Practical safety | Non-root authorized environment, finite read-only collection, no session disclosure or unrelated changes |
| Evidence integrity | Complete sanitized worksheet and separate observations, simulations, calculations and hypotheses |

If the analytical tasks are correct but the lab is unavailable, record analytical competency separately and live practice as PENDING / BLOCKED. Do not grant the integrated practical mastery gate merely because the examples are understood. Revisit the precise section that failed and repeat a fresh independent variation before moving forward.

**Key takeaway:** Linux load describes smoothed task demand, including qualifying waits. CPU utilization describes accounted time; PSI describes stall time. None independently establishes workload health. Start with comparable observations, then investigate the tasks and resources involved.

**Next lesson:** `../SC02-Process-Inspection-Signals-and-Scheduling/04-ps-process-tree-pstree-and-process-states.md` — move from aggregate symptoms to selected owned processes, parent-child relationships and task states. Later lessons 11, 13, 24, 25, 34 and 37 expand interval observations, per-core measurements, cgroup controls, PSI and blocked-I/O diagnosis. Lab 01 reuses this lesson's baseline evidence; do not execute later labs before their prerequisites are satisfied.
