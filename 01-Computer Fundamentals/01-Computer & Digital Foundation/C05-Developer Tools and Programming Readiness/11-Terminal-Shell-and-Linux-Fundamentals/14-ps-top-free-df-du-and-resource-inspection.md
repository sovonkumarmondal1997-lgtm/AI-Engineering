# 14 — Process and Resource Inspection with ps, top, free, df and du

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C05-Developer Tools and Programming Readiness/`  
**Module:** `11-Terminal-Shell-and-Linux-Fundamentals/`  
**Version:** 1.0

[Module orientation](README.md) · [Learning journal](learning-notes.md) · [Previous lesson](13-users-groups-permissions-chmod-and-least-privilege.md) · [Next lesson](15-jobs-background-processes-and-safe-process-termination.md)

> **Mandatory safety boundary:** Inspect only the current dedicated learning shell's process row, the approved tiny Case G directory, and permitted aggregate resource counters. All permitted live resource exercises are observational; they must create no new sample files or configuration directories, generate no artificial load, start no background jobs, change no priorities, send no process-control signals except an interrupt to your own unexpected foreground observation, and require no administrative privileges. Do not inspect unrelated processes, full command lines, environment values or other users' data. A workspace folder is not a security isolation boundary. Use a labeled synthetic trace when a tool or authorized observation is unavailable.

## 1. Introduction, prerequisites and learning outcomes

### 1.1 Why resource inspection matters

A program that takes longer than expected is not necessarily short of CPU. It could be waiting for storage, waiting for a network response, allocating memory, blocked on another process, or simply doing more work. A filesystem that reports high utilization is not necessarily occupied by the dataset you are examining. A system with little unused memory may still have substantial memory that can be reclaimed for new work.

Before diagnosing a problem, an engineer needs a reliable observation. Resource inspection is the disciplined process of asking a narrowly defined question, selecting a measurement with the appropriate scope and units, interpreting the result, and recording what additional evidence would be needed to make a conclusion. A monitoring tool reports aspects of the current operating environment, not the root cause of an application's behavior.

This lesson introduces five utilities commonly used in a Linux shell. `ps` identifies selected processes and reports a snapshot. `top` repeatedly updates process and system statistics. `free` summarizes usable memory and swap. `df` reports filesystem capacity. `du` estimates storage used by a file or directory hierarchy. They are complementary, not interchangeable.

### 1.2 Prerequisite recall

Review Modules 04–06 (CPU, memory and storage), 08–09 (process lifecycle, scheduling, virtual memory and memory pressure), 10 (filesystems, metadata, open file references and allocation), and Lessons 02–04, 08–09, 12–13 (environment selection, safety, paths, counts, status, command resolution and least privilege).

Answer these questions before the practical work:

1. What is a process? How does a process ID differ from a user ID?
2. What does the operating system scheduler allocate to runnable tasks?
3. Why can a process possess a virtual address range larger than its resident memory?
4. Why might the OS cache file contents in RAM rather than leave RAM unused?
5. What is the difference between a file's logical byte length and its allocated filesystem blocks?
6. How can a removed directory entry leave storage allocated while another reference remains?
7. Why must an engineer record command implementation and the intended working directory?

Expected reasoning: a process is an executing program instance with OS-managed state and resources; PID identifies a process within an applicable namespace, UID identifies a user identity. Scheduling assigns CPU execution time. Virtual space includes mappings that may not reside in RAM. File caching can improve access latency and some cache may be reclaimed. Logical bytes and actual allocation depend on allocation units and file representation. An open reference or remaining hard link can keep data alive after name removal. Implementations and working directories influence option semantics, target selection and scope.

### 1.3 Learning outcomes and depth

| Depth | Outcome |
|---|---|
| M | Select `ps`, `top`, `free`, `df` or `du` according to the question and explain the relevant scope. |
| M | Identify PID, PPID, process state, command name, lifetime CPU ratio, RSS and VSZ without revealing unrelated process information. |
| M | Distinguish a snapshot from repeated observations and calculate interval CPU utilization against one logical CPU and whole accessible capacity. |
| M | Interpret memory total, unused, estimated available, used, cached/shared and swap without treating low free memory as proof of harmful pressure. |
| M | Interpret filesystem total, used, available and reported percentage; distinguish allocated directory usage, apparent bytes and exact file length. |
| M | Derive G-R calculations independently and record a scoped live observation or an explicitly labeled fallback. |
| M | Apply resource bounds, interpret command status, verify unchanged original sample contents, and refuse unsupported diagnoses. |
| A | Recognize configuration-dependent CPU normalization, process visibility, guest/host boundaries and filesystem accounting differences. |
| A | Compare Windows and macOS read-only monitoring alternatives without claiming exact equivalence. |
| D | Defer advanced profiling, cgroups administration, performance tuning, service supervision, observability platforms and incident response. |

M = independent mastery; A = awareness and explanation; D = implementation deferred. Suggested study allocation: 2–3 focused hours within the module's overall learning plan. Safety is not conditional on study time.

## 2. Observation model: what exactly is measured?

### 2.1 Resource relationships

```text
 Workload (process / thread)
          |
          +---- scheduler ---- logical CPU time -------- ps / top
          |
          +---- address space -- resident memory -------- ps / top
          |                         |
          |                    OS memory counters ------- free / top
          |
          +---- file descriptors -- filesystem objects -- du (selected tree)
                                     |
                                filesystem allocator ---- df (one filesystem)
```

Each arrow describes a relationship, not a requirement that the utility directly reads the hardware. These tools read OS accounting and metadata through supported interfaces. On Linux, process and memory interfaces include the kernel-provided `/proc` filesystem; the learner does not need to inspect it directly. Filesystem reports come from filesystem information and file metadata. Kernel counters, sampling, rounding and visibility can change the result.

| Scope | Example question | Suitable starting observation |
|---|---|---|
| One process | Which process state is my learning shell currently in? | selected `ps` row |
| A process over time | How does the selected process's CPU display change across updates? | bounded `top` frames |
| Operating environment memory | What is the estimated available RAM? | `free -m` |
| Mounted filesystem | Is there adequate available space in the filesystem containing ROOT? | `df -Pk .` |
| Known directory tree | How much allocated space is attributed to `data/`? | `du -sk -- data` |
| One regular file | How many content bytes are in the sample label file? | `wc -c < data/labels.txt` |

### 2.2 Snapshot, cumulative counter and interval

A snapshot gives values at an observation time. A cumulative counter accumulates an amount since a defined starting point, such as process launch. An interval measurement compares counter values at two times. A rate divides the change by elapsed time. A percentage additionally requires a clear reference capacity or denominator.

```text
 t0                 t1
 |------------------|
 counter C0         counter C1

 change = C1 - C0
 elapsed = t1 - t0
 interval rate = change / elapsed
```

For an interval CPU calculation, use cumulative CPU time from the same process and consistent counter definition, units and observation times. Do not subtract two rounded lifetime CPU percentages to obtain a CPU usage rate. Do not subtract counters from different processes or after a PID has been reused. Do not assume a displayed rounded zero means no CPU execution occurred.

The act of observing can affect the system slightly: an inspection utility consumes some CPU and memory, and file metadata traversal may affect caches. Repeated monitoring has overhead. No workload is created in this lesson to force a visible resource change.

### 2.3 Evidence versus inference

A measurement can establish that a displayed quantity had a certain value under specified assumptions. It cannot independently establish why. For example:

- Observation: a process row reports a CPU field of 0.0% at a particular snapshot.
- Interpretation: the displayed field is rounded and may describe historical or interval accounting, depending on the tool.
- Hypothesis: the process may have been sleeping while waiting for input.
- Unestablished conclusion: the whole machine has no CPU bottleneck.

Record the first two accurately, label the third as a hypothesis, and do not claim the fourth. A reliable conclusion requires consistent scope, multiple measurements and workload context. Even multiple measurements are not automatically causal proof.

### 2.4 Units and denominators

| Unit | Exact definition | Interpretation |
|---|---:|---|
| byte (B) | 8 bits | logical file length unit |
| kB | 1,000 B | decimal kilo |
| KiB | 1,024 B | binary kibi |
| MB | 1,000,000 B | decimal mega |
| MiB | 1,048,576 B | binary mebi |
| GB | 1,000,000,000 B | decimal giga |
| GiB | 1,073,741,824 B | binary gibi |
| CPU-second | one logical CPU's execution for one second | cumulative scheduled CPU time, not necessarily elapsed wall time |
| percent | 100 × numerator / denominator | denominator must be named |

1 MiB = 1,024 KiB; 1 GiB = 1,024 MiB. A utility may label legacy binary units with `K` or `M`; read the version's definition rather than assuming SI. `df -Pk` and `du -sk` select 1,024-byte reporting units in GNU Coreutils; `free -m` selects MiB, not decimal MB. Rounded values can conceal small differences. Avoid claiming exact bytes from a rounded size column.

Example: 4,096 KiB = 4 MiB = 4,194,304 B. A 4 KiB allocation unit is 4,096 bytes. If a 21-byte regular file is allocated one 4 KiB data block, the block has more capacity than the file's content. This is a possible illustrative allocation model, not a universal statement about all filesystems.

## 3. Approved environment and safe observation contract

### 3.1 Selected route

Use the same ordinary-user GNU Bash 5.x Linux route established in Lesson 03. Reference profile: Debian GNU/Linux 13, Bash 5.2.37, procps-ng 4.0.4 (`ps`, `top`, `free`), GNU Coreutils 9.7 (`df`, `du`, `wc`, `id`, `ls`, `sha256sum`, `sleep`). These are version assumptions, not statements of the latest releases. Native Linux, existing WSL 2 on its approved Linux home filesystem, or an authorized existing Linux VM may be used. No installations, package updates, VM changes or host configuration changes are required.

Use the existing prepared Case G root from Lesson 03, or prepare a fresh case only by following that lesson's approved setup before beginning this lesson. Do not re-create the fixtures over existing data. Prior authorized outputs in `out/` and the empty permission sample in `scratch/` may remain; they are outside this lesson's directory-usage scope. Do not delete them or change their modes. Retain the original seven files exactly.

```text
ROOT/
├── data/                       <- only directory measured by du
│   ├── .note                  14 B
│   ├── labels.txt             21 B
│   ├── name with space.txt    12 B
│   ├── note.txt                7 B
│   └── numbers.txt             9 B
├── logs/events.log           185 B
├── scripts/report.sh         414 B
├── out/                      (may contain earlier authorized outputs)
└── scratch/                  (may contain earlier authorized samples)
```

The five known regular files in `data/` total 63 content bytes (including the hidden `.note`). All seven input files total 662 content bytes. These are logical byte sums, not predictions of physical storage allocation. G-R later is a separate supplied synthetic resource scenario, not data extracted from these files or an actual machine.

### 3.2 Safety boundaries and limits

| Boundary | Required practice |
|---|---|
| Identity | Ordinary nonroot user only; never elevate to obtain a reading. |
| Physical location | `pwd -P` equals the recorded, authorized ROOT; no symlink/junction, shared, synced, mounted host or network path. |
| Process scope | Current dedicated learning shell only, selected by its own `$$`; no broad process listings, full command lines or environments. |
| Directory scope | Only the verified five-file `data/` tree; no traversal of home, filesystem root, shared folders, mount trees or other users' directories. |
| Filesystem scope | `df -Pk .` selects the filesystem containing ROOT; no all-filesystem inventory. |
| Memory scope | Aggregate counters only where permitted; no other-user process-memory inspection. |
| Resource limits | Original module budgets: at most 64 files, 16 KiB per file, 2 MiB logical workspace data, search depth at most three, preview at most 20 lines. |
| Time limits | One bounded command at a time, foreground observation stop at 10 seconds, `top` two frames only, no stress, loops or background tasks. |
| Storage preflight | At least 102,400 KiB available before any fixture creation or future workspace mutation. This lesson creates no new files. |
| Privacy | Do not retain raw PIDs, usernames, hostnames, filesystem source names, mount paths, command lines, or environment values. Keep a private observation locally; share only sanitized evidence. |
| Cleanup | No new files or jobs are expected; do not remove originals, terminate arbitrary processes or alter settings. |

`top` may display a USER column and system uptime, clock, and aggregate statistics even when filtered by PID. Do not share raw output or screenshots. The ordinary batch command often shows two frames, each within 20 lines, but custom configurations can increase the number of lines or expose additional fields. Only use an approved configuration showing a short command name and bounded summary, with its configuration directories already present as described below. If a trusted, limited view is not available, use G-R; do not change persistent top settings. A directory summary from `du -s` does not limit traversal depth: the known tiny flat fixture and absence of mounts/links establish the scope, not the flag alone.

### 3.3 Preflight command cards (R unless explicitly S)

All commands in the practical sections inherit the environment above, the verified ROOT, C locale, known inputs, ordinary-user authorization, no persistent changes and a 10-second foreground limit. Enter one command at a time, without a prompt character. A command followed immediately by a status-inspection command is a pair: capture status before running any other command. Do not execute paper-only snippets. Do not proceed after an unexpected result. Use private inspection only.

First confirm your session, physical working directory and exact `data` tree. If ROOT is not defined in the current teaching shell, use the verified Lesson 03 procedure to recover the intended location; do not assign a guessed path or silently accept a new one.

```bash
id -u
pwd -P
ls -ld -- data
ls -la -- data
```

- `id -u` prints effective UID; if zero or identity unclear, stop. Record only “ordinary account verified.”
- `pwd -P` selects physical cwd; compare with the already recorded ROOT privately.
- `ls -ld -- data`: `-l` long metadata, `-d` inspect directory itself, `--` ends GNU options. Verify owned directory and approved location. The tree must not be a link or mount to another scope.
- `ls -la -- data`: `-l` metadata and `-a` includes hidden entries; check exactly the five regular files and `.`/`..` entries. No unexpected links, subdirectories, extra files or size differences. Ownership, timestamps and directory metadata vary. The input content must be the known synthetic fixture, not just names matching it. Stop if any mismatch or doubt.

Resolve tools in the current shell before use (Lesson 12). `type -a` lists matching definitions; check that the intended trusted external implementation is selected. `--version` is valid for these selected GNU/procps implementations, but not universal. The listed versions may differ. Keep local paths private and use the relevant local help, not an installation, if necessary.

```bash
type -a ps top free df du wc sleep sha256sum
ps --version
free --version
df --version
du --version
```

Purpose: verify command identity and reporting assumptions. The `top` version check is intentionally separated below because even a version query can create configuration directories in some procps releases. `type` is a Bash builtin; its `-a` output can include multiple paths and aliases/functions. No privileged access. Status 0 ordinarily signals successful inspection; any unavailable tool, unsupported option or unexpected alias/configuration requires stopping that observation and using the paper trace if unresolved. Do not print entire PATH or environment values. For any unexpectedly long help output, stop and use the documented expected result. No need to perform a live measurement just to prove tool availability.

#### Additional gate for every top invocation, including a version query

Some procps-ng releases (including 4.0.4) may create a configuration directory hierarchy during startup, even when only requesting version information. No new configuration directories are permitted by this lesson. Before invoking `top` at all, establish privately that its applicable configuration location already exists and is approved and trusted. In the reference Linux setup this is the `procps` directory beneath the existing `$XDG_CONFIG_HOME` (when supported and set) or the default `$HOME/.config` location. Configuration lookup may vary by version and legacy configuration. Verify the specific local implementation and configuration using authorized information; do not reveal paths, inspect unrelated settings, create missing directories or modify configuration. If the location is absent, uncertain, untrusted, linked, or on an unapproved filesystem, skip all `top` invocations (including version/help) and record U. Do not install or create configuration files or directories merely to satisfy this gate. Never use an alternate HOME or configuration location to circumvent the learning boundary.

Only after this gate and the ordinary-user preflight, the optional version observation is:

```bash
top -V
```

**Command card:** selected trusted procps-ng `top`, ordinary Bash in approved ROOT, known existing approved configuration location; `-V` requests version output then exit, normally status 0. No input sample file, no intended configuration modification, no elevated privilege, ten-second limit. The result is a version string (not necessarily 4.0.4). The command can perform startup initialization; if the no-write precondition cannot be established, do not execute it. If the configuration location changes or an unexpected prompt/error appears, stop and use G-R. Keep any identifying location private. No cleanup or configuration change is required on the permitted route.

In the existing approved environment verify known configuration and observe only the selected shell row. If the configuration exposes full command arguments, extra processes, unapproved aggregate counters, or too many lines, quit or interrupt your own foreground command. Do not toggle fields, enter task actions or save a configuration. Use the fallback instead.

### 3.4 Fixture verification commands (R)

Use this exact command before and after live practice. The file paths include a hidden entry and one filename with spaces; quoting preserves the latter as a single operand. SHA-256 output includes relative sample names; no file is written. Read-only observations may change access-time metadata or cache state. The integrity objective is unchanged content and no unauthorized object creation, not identical volatile timestamps.

```bash
sha256sum -- logs/events.log data/numbers.txt data/labels.txt 'data/name with space.txt' data/note.txt data/.note scripts/report.sh
```

| Input | Expected bytes | Expected SHA-256 |
|---|---:|---|
| `logs/events.log` | 185 | `dd63d57c7475cc32ccecef221c664f8cf6f91aeba4648e39ef3ecad0ab6c85f7` |
| `data/numbers.txt` | 9 | `2112c7e6341e45956acb05d0bdf7e44a75163461f108662712595016aa3d5bde` |
| `data/labels.txt` | 21 | `35a08ed4da0775183c83b5fe0504189b334e0393280b451f23e4099d4066f78a` |
| `data/name with space.txt` | 12 | `49ace6001426865b7355ce0034dadf685a623b22268efc8464fbcbf741d54321` |
| `data/note.txt` | 7 | `f0715328188f839fbc1c1435e327e1ce4e7d629d11ca5a03f76bba1016c0eddd` |
| `data/.note` | 14 | `d2129bb118639aa6ebfb71e30964f5e156f3415e37ef7e40518caea5d31da94a` |
| `scripts/report.sh` | 414 | `2ccb2ef7ac7581791f57dc64694a27f28a788e3c12a221787bcffe0410948452` |

GNU `sha256sum` computes a digest for each supplied file, `--` ends option parsing. Expected status 0 and seven digest lines; a mismatch is a stop condition. Compare the exact digests, not timestamps. If unavailable, mark this independent verification U and use known fixture comparisons or paper exercise; do not claim cryptographic verification.

## 4. ps — inspect a process snapshot

### 4.1 Purpose and mechanism

`ps` reads process information available to the invoking account. It selects processes according to its option rules, formats requested fields and exits. It does not repeatedly refresh the same screen. A process is a running program instance, which may be sleeping, stopped or waiting rather than continuously executing CPU instructions.

```text
 dedicated Bash shell (PID P)
       |
       +-- invokes ps
              |
              +-- reads permitted process metadata
              +-- selects process P
              +-- formats requested fields and exits
```

In the dedicated interactive Bash session, `$$` expands to the shell PID, not the PID of the `ps` child. It is a Bash special parameter. Quotes retain one argument. Do not substitute an arbitrary PID from another user's program or use a stale captured PID. In a Bash subshell `$$` can still refer to the invoking shell rather than the subshell's own PID. These demonstrations assume the dedicated teaching shell itself, not a nested command substitution or subshell experiment.

### 4.2 Command card: identity and state (R)

```bash
ps -p "$$" -o pid,ppid,stat,comm
```

**Task:** identify the current shell's selected process row and state. **Environment:** procps-ng on approved Linux, ordinary Bash, ROOT. No input file; input is the current shell's process metadata. `-p` selects a PID list, here a single known PID; `-o` specifies output columns. The comma-separated string supplies four field names, not a shell pipeline. `pid` is process ID; `ppid` parent process ID; `stat` state plus modifiers; `comm` short command name. No complete command-line arguments are requested. Do not act on the displayed parent PID.

A sanitized illustrative output shape [S] is shown below. `<SELF>` and `<PARENT>` stand for private actual numeric identifiers; never type them as a command.

```text
PID       PPID      STAT  COMMAND
<SELF>    <PARENT>  S     bash
```

Expected behavior: header and one selected shell row, ordinarily exit status 0 when found. The actual state and name may vary. A failure or missing row is not evidence that the shell was killed; it may reflect visibility, an unsupported option or a misidentified context. Stop and review command identity and shell context, not privilege. Do not widen the selection to all processes. Record only `SELF`, `PARENT`, state and sanitized short command.

### 4.3 Introductory state codes

| Primary code | Meaning in procps-ng | What it does not establish |
|---|---|---|
| R | Running or runnable | Not proof that a task ran throughout the interval. |
| S | Interruptible sleep | Not proof of a defect; waiting may be normal. |
| D | Uninterruptible sleep (often I/O-related) | Does not independently identify a particular disk or root cause. |
| T | Stopped, commonly job-control stop | Not the same as terminated. |
| t | Tracing stop, where reported | Does not by itself identify the tracing reason. |
| Z | Zombie: terminated, status not yet collected | Not an executing CPU-bound process. |
| I | Idle kernel thread, on supported versions | Not relevant to the learner's shell row; do not search kernel tasks. |

Additional letters may appear in `STAT` (e.g. `+` for foreground process group, `s` for session leader in applicable situations). They are modifiers, not new mutually exclusive primary states. A process may transition between samples. Seeing S in the shell while a foreground child runs is plausible; it is not a required output. Job control and permitted lifecycle actions are reserved for Lesson 15.

### 4.4 Command card: CPU and virtual/resident memory (R)

```bash
ps -p "$$" -o pid,pcpu,rss,vsz
```

Same prerequisites and selection as the first command; `-o` asks for PID, lifetime CPU utilization, RSS and virtual size. A sanitized synthetic example [S], not a measurement:

```text
PID       %CPU   RSS   VSZ
<SELF>     0.1  2048  8192
```

| Field | Interpretation in reference procps-ng | Limitations |
|---|---|---|
| `pcpu` / `%CPU` | Ratio of accumulated process CPU time to elapsed process lifetime, expressed as percentage | Not a recent interval CPU percentage; rounded and convention-specific. |
| `rss` | Resident set size, conventionally KiB for this field | Approximate resident non-swapped memory associated with the process, may include shared pages; excludes some kernel accounting. |
| `vsz` | Virtual memory size, conventionally KiB | Virtual address-space size, not necessarily allocated physical RAM or actual disk use. |

RSS and VSZ refer to different measures. For the synthetic row, 2048 KiB = 2 MiB resident estimate, 8192 KiB = 8 MiB virtual size. The difference is not automatically swap used. Virtual mappings can be reserved, shared, demand-paged or not resident. Summing RSS for two processes may double-count shared resident pages; do not interpret a sum as unique physical RAM. Avoid process-private memory metrics that require privilege or more expensive collection.

The same PID filter and no elevated access apply. Expected header and one row, normally status 0. Any field variation due to implementation, missing process row or invalid option must be recorded and investigated within the approved scope or replaced with [S/D].

### 4.5 ps option styles and safe usage

The selected procps-ng implementation understands several option conventions: Unix options with a leading dash, BSD-style options without one, and GNU long options with two. Combining styles can alter default selection and formatting. For this lesson, use the exact `-p ... -o ...` commands. Do not assume that similarly named options on macOS, BusyBox or another tool accept the same fields or produce the same units. Do not replace these with an all-process listing to work around a missing field.

## 5. top — bounded repeated observation

### 5.1 Purpose and internal intuition

`top` repeatedly collects process and system counters and updates the display. Rather than being a high-precision profiler, it offers a quick view of selected resources at a sampling interval. The selected task may change state between iterations; system-wide summaries can include other activity. Tool settings can change field selection, normalization and units.

```text
 allowed selected task + permitted aggregate counters
                      |
            collection at frame 1
                      |
             approximately 1 s
                      |
            collection at frame 2
                      |
                    exit
```

In the selected procps-ng `top`, task CPU usage is typically based on execution over the interval since the preceding update. The first frame may rely on a different initial accounting interval; do not use it as a directly comparable recent-interval measure. CPU normalization depends on mode. A multithreaded process can exceed 100% when 100% represents one logical CPU. Under whole-system normalization, 100% represents total CPU capacity of the chosen scope. Check settings and actual available CPUs; do not change them for the lesson.

### 5.2 Command card: two frames, selected PID (R)

```bash
top -b -n 2 -d 1 -p "$$"
```

**Task:** observe at most two frames for the dedicated learning shell. **Environment and scope:** GNU Bash, procps-ng `top`, approved ROOT and trusted existing configuration directory (Section 3.3 gate applies before every invocation). The process filter applies to the task area; aggregate CPU/memory and possibly task summary fields refer to their own scope, not necessarily just the one process. No files or workloads are created.

- `-b`: batch mode; no interactive command input expected.
- `-n 2`: maximum two iterations; automatic exit after second frame.
- `-d 1`: requested one-second delay between updates, not a guarantee of exact sample interval.
- `-p "$$"`: select the dedicated shell's PID; do not supply another PID.

Expected: two frames, each containing summary information and the one selected process row under the assumed configuration, then exit (normally 0). No exact CPU, memory, task counts or PID values are prescribed. A typical default display might show about eight lines per frame, but layouts and settings differ. Never copy a raw screen to a shared record. If the configuration is not safe, the output is too broad, the second frame does not arrive, an unexpected prompt appears or ten seconds elapse, interrupt only this foreground observation and use the supplied trace. Do not rerun with more tasks or elevation. Do not alter configuration to force a match.

A sanitized illustrative second frame [S], intentionally incomplete (not an actual terminal transcript):

```text
Frame: 2  (requested interval: 1 s)
Tasks displayed: selected shell only
CPU summary: user/system/idle/wait/... (aggregate, scope depends on environment)
Memory summary: total/free/used/cache/available (units displayed by tool)
PID       VIRT   RES   SHR  S  %CPU  %MEM  TIME+     COMMAND
<SELF>    8192  2048  1024  S   0.0   0.0  0:00.01  bash
```

| Display item | Interpretation and caveat |
|---|---|
| Task summary | Counts depend on selected tasks, thread display and configuration; a PID-filtered display may report one task, not the machine's population. |
| Aggregate CPU states | User/system/idle and other categories describe a broader CPU scope. I/O wait is not direct disk utilization. |
| `VIRT`, `RES`, `SHR` | Virtual, resident and shared-associated memory fields; verify display units and definitions. Do not subtract SHR to claim exact private memory. |
| `%CPU` | Recent task CPU display, normalization and first-frame caveats apply. |
| `%MEM` | Task resident share under the tool's memory definition; rounded, scope dependent. |
| `TIME+` | Cumulative CPU time display, not wall-clock duration. |
| `S` | Current state code, may change across frames. |
| `COMMAND` | Short name or command line depending on configuration; only short name permitted here. |

### 5.3 Interactive exit awareness (optional; normally use batch)

If the configuration-directory gate in Section 3.3 is satisfied and an already approved interactive `top` session is necessary and safe, select only the shell PID as in `top -p "$$"` (procps-ng). `-p` limits selected task rows; no iteration limit is set in this optional syntax, so press lowercase `q` promptly after the intended observation and always within ten seconds. The key exits the monitoring program; it does not terminate the selected process. Do not use kill, renice, configuration-write, process-selection or other interactive controls. If the session cannot be reliably bounded, do not start it. This is optional documentation-supported practice; the two-frame batch route is preferred. Do not launch both routes simultaneously.

If a program does not respond to its documented exit action, interrupt only your own foreground monitoring command when safe. Do not assume a signal guarantees immediate termination, and do not force-kill or target an arbitrary PID. Stop and seek authorized help if normal recovery fails.

## 6. CPU utilization — calculate before interpreting

### 6.1 Distinguish CPU time from elapsed time

Wall time is elapsed real time between two observations. Process CPU time accumulates time during which the process's threads are executing on logical CPUs. A thread waiting for input can have a long elapsed lifetime and little CPU time. Multiple threads executing simultaneously can accumulate more CPU-seconds than wall-clock seconds.

For a fixed interval and constant accessible logical CPU capacity N:

```text
Delta CPU time = CPU time at end - CPU time at start
Delta wall time = end time - start time
One-CPU normalized utilization (%) = 100 × Delta CPU time / Delta wall time
Whole-capacity utilization (%) = 100 × Delta CPU time / (N × Delta wall time)
```

The formulas assume consistent counters, nonnegative CPU time change, positive elapsed time, and a stable CPU capacity across the interval. They are idealized calculations. They do not assert how a particular GUI or tool normalizes its values. Virtual CPUs, heterogeneous processors, affinity, quotas and throttling can complicate the available capacity; one CPU-second is time, not a fixed number of instructions or equal processing throughput.

### 6.2 Exact G-R CPU fixture [S]

| Quantity | Given value |
|---|---:|
| Accessible logical CPUs | 4 |
| First timestamp | 0 s |
| Second timestamp | 4 s |
| First cumulative CPU time | 1.2 s |
| Second cumulative CPU time | 2.2 s |

Step 1: difference = 2.2 − 1.2 = 1.0 CPU-second.

Step 2: elapsed = 4 − 0 = 4 seconds.

Step 3: one-CPU reference = 1.0 / 4 × 100 = 25%.

Step 4: total accessible CPU capacity during interval = 4 × 4 = 16 CPU-seconds.

Step 5: whole-capacity reference = 1.0 / 16 × 100 = 6.25%.

```text
 Four logical CPUs × four seconds = sixteen CPU-seconds capacity
 [############] [############] [############] [############]
        4               4              4              4
 Actual process CPU time: 1 CPU-second (distribution not specified)
 1 / 4 = 25% of one-CPU interval capacity
 1 / 16 = 6.25% of four-CPU interval capacity
```

The diagram shows denominator capacity, not an observed schedule or proof that the process used exactly one specific CPU. The same CPU-time delta could be distributed across multiple CPUs. A process may consume 25% of one-CPU capacity and 6.25% of the whole four-CPU capacity simultaneously; the statements use different denominators. Neither determines whether latency meets an application objective.

### 6.3 Lifetime ratio versus interval calculation

Suppose a process has accumulated 2 CPU-seconds during a 100-second lifetime, then executes for 0.5 CPU-seconds over the next one-second interval. Its historical ratio before the interval is 2%; its one-CPU interval utilization is 50%; its lifetime ratio at the end is 2.5/101 × 100 ≈ 2.48%. The 0.48-percentage-point difference of lifetime ratios is not the interval utilization.

This is a paper example [S/C], not an instruction to generate CPU load. To calculate a real rate, obtain suitable cumulative counter observations with sufficient precision and known scope. In the guided exercise, report the two actual snapshots but do not derive rates from their rounded CPU percentages.

## 7. free — usable RAM, reclaimability and swap

### 7.1 Why unused memory is not the same as available memory

The operating system uses RAM for process pages, kernel structures, caches and other purposes. Some cache may be reclaimed when other workloads need memory. Therefore the amount of memory currently unused may be much smaller than the estimated amount that can be used to start new applications without swapping. Not all cached or shared memory is immediately reclaimable, and the estimate is not a guarantee.

```text
              usable RAM in observed Linux scope
 +--------------------------------------------------+
 | process and kernel pages | caches | unused RAM   |
 +--------------------------------------------------+
                              \       /
                      estimated available RAM
               (estimate, not a simple fixed partition)
```

This diagram is conceptual. Memory categories can overlap or have version-specific accounting. Do not draw a pie chart by adding `used`, `free`, `shared`, `buff/cache` and `available` as if they were mutually exclusive categories.

### 7.2 Command card: aggregate memory snapshot (R)

```bash
free -m
```

**Task:** inspect permitted aggregate memory and swap information. **Environment:** approved Linux Bash, procps-ng 4.0.4 reference, ROOT, ordinary account. No file operand or writes. `-m` selects MiB (1,048,576 B), with integer display rounding/truncation depending on tool version. In the selected implementation the utility reads kernel memory information. Expected two rows, `Mem:` and `Swap:`, with headers, status normally 0. Values differ by workload, environment and time. Do not copy private machine details. If columns differ, inspect the installed definition; if missing or inaccessible, use G-R.

| Field | Interpretation in the selected version |
|---|---|
| total | Usable RAM reported by OS, or total configured swap in the swap row; not necessarily physically installed capacity. |
| used | In the reference modern procps-ng memory row, total minus estimated available; not simply sum of application allocations. Older tool definitions may differ. Swap row used has its own accounting. |
| free | Currently unused memory or unused swap in the corresponding row. |
| shared | Memory associated mainly with tmpfs/shared-memory reporting; overlaps with other categories. |
| buff/cache | Combined buffers and cache estimate; not all immediately reclaimable. |
| available | Estimate of memory available for starting new applications without swapping, accounting for reclaimability and reserves. Not a guaranteed allocation limit. |

Use the `Mem:` row for physical-memory interpretation and `Swap:` row for swap interpretation. Do not add them to claim actual physical RAM. If swap is configured and occupied, that does not automatically mean active swap I/O is currently high. Swap occupation can persist after earlier memory pressure. A zero swap total means no swap is reported in the scope; it does not establish absence of risk from memory exhaustion.

### 7.3 Exact G-R memory fixture [S]

| Quantity | Given value |
|---|---:|
| Usable RAM total | 8192 MiB |
| Currently unused RAM (`free`) | 320 MiB |
| Estimated available RAM | 3072 MiB |
| Occupied swap | 256 MiB |
| Swap activity rate | Unknown |

Do not invent a cache total, shared memory or total swap value; they are not supplied.

Step 1: inferred unavailable = 8192 − 3072 = 5120 MiB.

Step 2: inferred unavailable fraction = 5120 / 8192 × 100 = 62.5%.

Step 3: estimated available fraction = 3072 / 8192 × 100 = 37.5%.

Step 4: unused fraction = 320 / 8192 × 100 = 3.90625% (about 3.91%). It has a different meaning from available fraction.

```text
 Synthetic usable RAM: 8192 MiB
 [ estimated unavailable 5120 MiB | available estimate 3072 MiB ]
             62.5%                          37.5%
 Separately reported: unused RAM = 320 MiB
 Separately reported: swap occupied = 256 MiB; activity unknown
```

The unavailable quantity is the complement of an estimate, not a direct sum of all unreclaimable pages and not a memory-pressure threshold. Low free RAM alone is insufficient evidence of harmful pressure; a substantial amount is estimated available. Occupied swap alone cannot prove thrashing, current swap rate, or the cause of any latency. To strengthen a future diagnosis, authorized repeated memory observations, swap activity, allocation failures and application latency would be relevant. Do not run artificial allocations or pressure tests here.

## 8. df — capacity of the filesystem containing the workspace

### 8.1 Purpose and mechanism

A filesystem organizes files and allocates storage within a particular storage scope. A mount connects a filesystem to the directory tree. The filesystem containing the current directory need not be the entire disk, and a physical disk can support multiple filesystems. A guest filesystem, logical volume or virtual storage layer may have its own capacity independently of the underlying physical storage.

`df` asks the operating system for capacity and usage information associated with a filesystem. It does not traverse every directory to compute the reported used space. Giving it the path `.` selects the filesystem containing the current working directory; it does not restrict the capacity report to the files inside that directory.

```text
 ROOT/.  -- path belongs to --> filesystem F
                                   |
                              allocator accounting
                                   |
                        total / used / available / %
```

If the goal is to determine whether sufficient space is reported available before writing a small lab file, `df` is the appropriate starting point. If the goal is to identify storage attributed to a particular known directory, choose `du` instead. Capacity does not establish that a process has write permission, sufficient quota, available inodes, or guaranteed success of its next write.

### 8.2 Command card: filesystem capacity (R)

```bash
df -Pk .
```

**Task:** inspect the capacity of the filesystem containing the approved ROOT. **Environment:** GNU Bash and GNU Coreutils 9.7 reference on authorized Linux, ordinary account, physical ROOT verified. Input is the filesystem identified by `.`; no file content is read or changed by the intended operation. `-P` selects POSIX-style output formatting; `-k` reports in 1,024-byte units; `.` denotes current working directory. Combined `-Pk` is supported by this GNU implementation. These options do not promise the same output on all tools.

Expected behavior: a header and filesystem row, normally status 0. Long source and mount names, sizes, percentage and column labels vary. Never share real device, remote source or mount identifiers. Record the source as `FS-ROOT`, and the mount location only as a sanitized role. If the scope is a host mount, synced/shared or unapproved filesystem, stop, do not make changes, and use the approved route or paper fallback. If the available capacity is below 102,400 KiB, stop new workspace writes; do not delete data to manufacture space. If a command fails or the output scope is uncertain, do not search all mounts or escalate.

| Column | Interpretation |
|---|---|
| Filesystem | Source identifier for the filesystem; may be a volume, virtual filesystem or device rather than one physical disk. |
| 1024-blocks | Total filesystem capacity expressed in reporting units of 1,024 bytes. The allocation block size may be different. |
| Used | Used-space accounting for the filesystem. |
| Available | Space reported available for ordinary use, potentially excluding reserved space. Not an authorization or quota guarantee. |
| Capacity or Use% | Reported utilization percentage under the tool's convention. |
| Mounted on | Mount path of that filesystem, not necessarily ROOT itself. |

A sanitized illustrative row [S] with the G-R values is shown below. It is a teaching representation, not a claim about the learner's system or exact output padding.

```text
Filesystem   1024-blocks   Used   Available   Capacity   Mounted on
FS-ROOT           100000  60000       35000       64%     MOUNT-ROOT
```

### 8.3 Exact G-R filesystem fixture [S]

| Quantity | Given value (KiB) |
|---|---:|
| Total | 100,000 |
| Used | 60,000 |
| Available | 35,000 |
| Reserve / other accounting difference | 5,000 |

Step 1: reconcile the reported quantities. 100,000 − 60,000 − 35,000 = 5,000 KiB. The difference is assigned to reserve/other accounting in this supplied scenario; an actual report alone may not establish the precise cause of the difference.

Step 2: for the conventional `df -P` used-space percentage, take the denominator as used + available = 60,000 + 35,000 = 95,000 KiB in this positive-space example.

Step 3: 60,000 / 95,000 × 100 = 63.1578947...%. With the GNU upward whole-percent reporting convention, this is displayed as 64%.

Step 4: used relative to total filesystem capacity = 60,000 / 100,000 × 100 = 60%. This is a different denominator; it does not measure a physical disk's total usage.

```text
 Synthetic filesystem total = 100,000 KiB
 |--------------- used 60,000 ---------------|-- available 35,000 --|- 5,000 -|
 |<------------ used + available: 95,000 KiB ----------------------->|
 df-style fraction:     60,000 / 95,000  ≈ 63.158% (display 64%)
 total-capacity fraction: 60,000 / 100,000 = 60%
```

The 5,000 KiB is not proof of lost data. In actual filesystem accounting, reserve policies, rounding, metadata and implementation choices can affect relationships. Do not force a general accounting identity on negative available-space reports or zero denominators. Such cases are outside the introductory calculation; record the anomaly and inspect documented semantics.

Important: the illustrative G-R available amount is only 35,000 KiB, below the lab's required 102,400 KiB preflight. This is a paper scenario, not permission to create a real workspace with inadequate capacity. If such a reading is genuinely observed before a live mutation, defer the write and seek an approved alternative location. No deletion or reserve-policy change is permitted.

## 9. du — allocated storage in the selected directory tree

### 9.1 Purpose and mechanism

`du` estimates space attributed to files and directories reachable under the selected path. Unlike `df`, it traverses the chosen hierarchy and uses filesystem-provided metadata. The cost depends on the number of entries, storage/cache behavior, permissions and mount boundaries. A small number of reported lines does not prove low traversal cost. For this lesson, the entire tree is known beforehand: `data/` contains exactly five small regular files and no children that are directories, links or mounted resources.

```text
          data/ (verified tiny tree)
     /       /       |         \         \
  .note   labels   spaced      note     numbers
     \       \       |         /         /
         read allocation or size metadata
                       |
                aggregate estimate
```

The hidden file contributes to the selected directory's content and allocation when it is traversed; `du data` is not the same as a shell glob that excludes leading dots. An allocation estimate is not a count of content bytes. For example, five small files may occupy five separate allocation units plus directory storage even when their contents total only 63 bytes.

### 9.2 Command card: allocated usage (R)

```bash
du -sk -- data
```

**Task:** obtain a summary of allocated file space attributed to the known directory. **Environment:** GNU Bash, GNU Coreutils 9.7 reference, approved ROOT, ordinary account. Verify the directory itself and all five regular files before traversing. No links, nested mount, unexpected files or unapproved paths. `-s` gives a summary for the specified operand; it still traverses the directory. `-k` uses 1,024-byte reporting units; `--` ends option interpretation; `data` is the relative directory operand.

Expected behavior: one summary line with a size and `data`, normally status 0 for a complete traversal. Example [S]: `20    data`. This is not a prescribed live output; filesystem block size, directory allocation and compression may change the result. A real `du` report can include directory blocks. If a warning, permission error, timeout, unexpected path or nonzero status appears, stop. A partial estimate must not be treated as a complete total. Do not make directories accessible by changing permissions or following links. Keep the search confined to this fixture. No cleanup required.

**Independent interpretation:** if the report is 20 KiB, its reported allocation estimate is 20 × 1,024 = 20,480 bytes in reporting units. This does not prove that exactly 20,480 bytes of original physical media are exclusively occupied by these five files. Accounting, rounding and shared blocks can affect the estimate.

### 9.3 Command card: apparent bytes (R)

```bash
du -sb -- data
```

Same prerequisites, scope, privilege and timeout as above. `-s` summarizes; GNU `-b` is equivalent to apparent-size reporting in one-byte units, not allocation blocks; `--` terminates options. For the reference GNU Coreutils 9.7 implementation, apparent-size totals include regular-file and symbolic-link apparent sizes, not directory metadata `st_size`. There are no symbolic links or hard-linked duplicate files in the approved fixture. Therefore the expected exact output value is 63 bytes for this tree, with the relative directory name `data`. Older implementations may account differently; verify the local definition rather than assuming all `du -b` variants have the same behavior.

```text
63    data
```

Spacing can vary. This is the expected logical sum of the five regular sample files under the selected implementation, not allocated usage, metadata overhead, directory size from a long listing, or a count of all files in ROOT. A nonzero status or a different result requires checking the implementation and fixture content, including `.note`. Do not delete or modify objects to force a match. No new file is created.

### 9.4 Command card: exact regular-file content bytes (R)

```bash
wc -c < data/labels.txt
```

**Task:** verify the logical length of one known file independently of `du` estimates. **Environment:** Bash and GNU `wc`, verified ordinary-user ROOT, exact owned nonlink `data/labels.txt`. `-c` counts input bytes; `<` opens the named file read-only and supplies it to standard input. There is no output-file redirection. Expected stdout is `21` followed by LF, normal status 0. The lack of a filename in this output is due to stdin input, not a missing file. A missing/invalid input path can cause redirection failure before `wc` starts; stop and diagnose the path, not permissions escalation.

For an independent complete check, use the five verified paths in one command, after the same input checks:

```bash
wc -c -- data/.note data/labels.txt 'data/name with space.txt' data/note.txt data/numbers.txt
```

The five operands are explicit. `--` terminates GNU options; quotes preserve the filename containing spaces. Expected individual values are 14, 21, 12, 7 and 9 bytes, and a total of 63 bytes. GNU `wc` formats the counts and filenames; field padding is not significant. If the local utility reports a different summary label or unsupported option, verify its documented behavior rather than changing the fixture. Status 0 alone is not sufficient: check the count and all input hashes. No file is written.

### 9.5 Manual cross-check [C]

| Regular file | Logical content bytes |
|---|---:|
| `.note` | 14 |
| `labels.txt` | 21 |
| `name with space.txt` | 12 |
| `note.txt` | 7 |
| `numbers.txt` | 9 |
| Total | 63 |

14 + 21 = 35; 35 + 12 = 47; 47 + 7 = 54; 54 + 9 = 63.

If a local `du -sk` observation reports 24 KiB and `du -sb` reports 63 bytes, both can be correct: the first is a reporting-unit allocation estimate; the second is apparent file-size accounting. The 24 KiB is an illustrative possible value, not a guaranteed live result. Do not compare 24 directly with 63 without converting units and distinguishing measurement definitions. Do not claim the difference is necessarily wasted space or an error.

### 9.6 Apparent and allocated size: conceptual examples only

| Mechanism | How logical size and allocation can differ |
|---|---|
| Allocation granularity | A small file can use a whole block or share space depending on filesystem features. |
| Sparse file | A file may represent a large logical range containing holes that need no corresponding data blocks. A 1 MiB logical file could have much less allocated data space. |
| Compression | Physical storage attributed to a file may be smaller than its logical content. |
| Shared extents / copy-on-write | Distinct files can refer to shared physical blocks; summing their attributed usage does not always represent unique storage. |
| Hard links | Multiple names refer to one file object. GNU du normally avoids double-counting the same hard-linked object within an invocation; path/order and options matter. |
| Directory and filesystem metadata | Directories and allocator structures use storage beyond regular-file content; not all accounting appears in a selected tree summary. |

These are paper explanations. Do not create sparse files, links, compressed volumes, mount points or large samples in this module. The approved fixtures are deliberately ordinary small text files. No disk-filling experiment is required.

## 10. Why df and du disagree — choose scope before comparing

### 10.1 Scope comparison

```text
 Filesystem F (reported by df for ROOT)
 +-----------------------------------------------------------+
 | filesystem metadata | other authorized/unrelated trees    |
 |                                                          |
 |  ROOT/                                                    |
 |   +-- data/  <--- only tree selected by this du command    |
 |   +-- logs/                                               |
 |   +-- scripts/                                            |
 |   +-- out/ and scratch/                                   |
 |                                                          |
 | reserved / available / other accounting                  |
 +-----------------------------------------------------------+
```

The rectangle is conceptual, not a proportional partition or exact on-disk layout. `df` uses filesystem-wide accounting. `du` uses selected reachable names and object metadata. They measure different scopes even when both report KiB. The total used field in `df` is not expected to equal `du -sk -- data`.

### 10.2 Alternative explanations for discrepancies

| Situation | Why the values can differ | Safe introductory response |
|---|---|---|
| Different scopes | Other trees and filesystem metadata are counted by df but not selected du. | Confirm target filesystem and selected directory; do not widen traversal. |
| Deleted-but-open file | A name no longer appears in a tree while an open reference can retain blocks until the last reference is released. | Record this as a hypothesis, not established cause. No inspection of other processes or termination. |
| Reserved space and rounding | Used and available may not sum to total; rounded units conceal precision. | Compare definitions and denominators; no reserve-policy changes. |
| Sparse/compressed/shared data | Allocation attribution differs from logical file lengths and unique physical bytes. | Distinguish apparent and allocated counts. No stress or filesystem experiments. |
| Permission or traversal failure | Some selected objects may not be counted in an incomplete du result. | Check status and sanitized diagnostics, stop and seek authorized support. |
| Mount boundaries | The selected path may contain another mounted filesystem; unbounded traversal could mix scopes. | Work only in the verified flat local sample tree. |
| Changing workload | Values were captured at different times and filesystem usage changed. | Record observation time; compare consistent measurements, not unrelated snapshots. |

At least three such explanations must be identified independently for mastery. None of them justifies deleting unrelated files, changing access permissions, inspecting full process environments, or terminating processes.

### 10.3 Hypothesis discipline

Suppose a sample `df` report shows 95% usage while `du` reports a small directory. It establishes only that the filesystem's reported utilization is high under that definition while the inspected tree's estimated allocation is small. It does not identify the cause, guarantee insufficient space, or prove that some other user's program is responsible. Check the absolute available space, relevant scope and time. A high percentage on a large filesystem can correspond to substantial available capacity; a lower percentage on a small filesystem may still be inadequate for a planned operation. Permissions and quotas can impose further constraints.

A production investigation would use authorized, more precise evidence, not an indiscriminate whole-system scan. Capacity remediation, locating large directories, file-descriptor inspection of other processes and service recovery are deferred. The learner's task is to understand the discrepancy and know what additional evidence would be required, not to remediate a real incident.

## 11. Guided resource inspection — prediction, observation and verification

### 11.1 Pre-execution prediction worksheet

Complete the predictions without inspecting actual output. The G-R numerical calculations are independent paper work; do not substitute actual machine metrics for the specified synthetic inputs.

| Task | Predict before execution |
|---|---|
| `ps` identity | Header + one selected shell row; actual state and PID vary. |
| `ps` resource fields | Lifetime CPU percentage, RSS and VSZ, not interval CPU delta. |
| `top` batch | Two bounded frames of selected task and permitted aggregate summary; second frame relates to update interval. |
| `free -m` | RAM and swap rows, integer MiB display. |
| `df -Pk .` | One filesystem capacity report, units KiB; actual available value varies. |
| `du -sk -- data` | One allocated-usage summary for selected directory; unknown until observed. |
| `du -sb -- data` | 63 apparent bytes for exact fixture and GNU 9.7 assumptions. |
| `wc -c < data/labels.txt` | 21 exact bytes. |
| All original inputs | Identical seven SHA-256 digests; no new file, configuration directory or job. |

### 11.2 Guided sequence A: safe snapshots

Complete Section 3 first. If any tool is missing or the selected environment is restricted, use G-R [S/C] and note the unavailable observation [U]. No installation or privilege elevation. Run commands individually; each expected success is status 0, and any unexpected result stops further operations until understood.

1. Run the identity and state command from Section 4.2. Confirm that the selected row is the learning shell; record only the role `SELF` and the state.
2. Run the resource-field command from Section 4.4. Record the sanitized result as the first snapshot at time t0. Note the tool version, lifetime CPU field definition and RSS/VSZ units. Use a local elapsed-time observation rather than copying the actual system clock or hostname.
3. Take a second snapshot approximately four seconds later, without artificial load. Prefer a simple local clock or timer for the interval; if an exact four-second wait command is appropriate, use the following bounded foreground command once, then repeat the same resource command. Command overhead and human timing make the actual interval approximate; record it honestly.

```bash
sleep 4
```

**Command card:** GNU Coreutils `sleep` in the already verified ordinary Bash ROOT; the numeric operand `4` requests a four-second wait. No input file, background operator or writes; a bounded owned foreground process action (P). No elevation. Expected no output and status 0 after normal completion. It is not an artificial CPU load; the utility waits. Verify the trusted implementation in preflight. Run only this one wait, never in a loop or concurrently with a job. Stop the owned foreground operation with Ctrl+C if the 10-second overall limit is exceeded; do not issue signals to arbitrary PIDs. If interrupted, record that fact instead of claiming an exact interval. The expected natural completion is within the module's 30-second sample-job budget. No cleanup other than natural completion is needed.

```bash
ps -p "$$" -o pid,pcpu,rss,vsz
```

4. Compare the first and second `ps` results. The selected PID role and field definitions should match. Any differences in RSS or lifetime percentage may reflect ordinary activity and rounding; do not calculate interval CPU utilization from two rounded lifetime percentages. An unchanged display is also a valid observation.
5. Run the two-frame `top` command once, if permitted, with the Section 5.2 restrictions. The task row's state and displayed values may differ from `ps`. Do not expect the `top` interval percentage to equal the `ps` lifetime percentage. Treat the first and second frames as their own observation series with requested one-second update interval, not as the four-second `ps` snapshots. Record only sanitized fields; no broad task list. If not safe or unavailable, mark U.
6. Run `free -m` once. Identify `Mem` and `Swap` and record the permitted aggregate observation. Compare free with available; state which is an estimate. If the observed values do not match the G-R fixture, that is expected: G-R is synthetic.

### 11.3 Guided sequence B: storage inspection

After checking the physical ROOT, data inventory and original inputs again, execute the `df`, `du -sk`, `du -sb`, and both `wc` commands in Sections 8–9, one at a time. Record expected and observed outputs separately. `df` must report the filesystem containing ROOT; `du` must report only `data`; `wc` must report the specified file bytes. Convert units as appropriate but do not compare measurements with incompatible scopes as if they were equal.

For the exact GNU 9.7 case, independently sum the five input byte lengths to 63 and compare against `wc` total and `du -sb`. If actual allocation differs from apparent size, explain at least one plausible mechanism without claiming an unverified cause. If space is inadequate, stop future writes, retain the read-only evidence, and use a suitable authorized environment for subsequent lessons. Do not fill storage, delete files or change filesystem settings to test a hypothesis.

### 11.4 Guided sequence C: status and preservation

For each observation, where recording the return status is needed, immediately after the relevant command (before any other command) execute:

```bash
rc=$?
printf 'status=%s\n' "$rc"
```

**Command card:** Bash assignment captures the preceding pipeline status; `printf` is a Bash builtin with a fixed format, `%s` substitutes the captured value, `\n` prints LF. Session-local (S) plus read-only output (R); no file inputs, ordinary-user ROOT, no elevation. Expected `status=0` for a normal successful observation; nonzero is command-specific and must be interpreted with the diagnostic and intended objective. Do not insert this pair into a command's operands or capture after another command. This pair changes the shell's most recent status, so the saved `rc` is the relevant value. Use a unique lesson variable or the already approved `rc` convention from Lesson 09; avoid overwriting any unrelated application variable. No persistent changes.

Repeat the seven-file hash command from Section 3.4. Check that the `data/` inventory still contains the exact five entries, and that original input digests are unchanged. Read-only inspection can update access timestamps and caches; no requirement to restore volatile metadata. There should be no new sample output files or configuration directories, no artificial workload and no lingering sample job. Do not remove prior approved outputs. Record the final status of the evidence checks.

### 11.5 Evidence ledger (complete privately, redact before sharing)

| Observation | Scope | Unit / definition | Time / interval | Prediction | Observed value or fallback label | Status and limitation |
|---|---|---|---|---|---|---|
| ps identity | SELF | state code | t0 | one row | | |
| ps fields | SELF | lifetime CPU %, RSS/VSZ KiB | t0 | one row | | |
| ps fields | SELF | same fields | t1 | same scope | | |
| top frame 1 | selected task / aggregate | tool-specific | first frame | bounded | | |
| top frame 2 | same scope | same mode | ~1 s requested | bounded | | |
| free | permitted OS memory | MiB | snapshot | two rows | | |
| df | FS-ROOT | KiB, capacity convention | snapshot | one filesystem | | |
| du allocation | ROOT/data | KiB estimate | snapshot | one summary | | |
| du apparent | ROOT/data | B, GNU 9.7 | snapshot | 63 | | |
| wc | specified sample files | content B | snapshot | 21 / 63 | | |
| input integrity | seven original files | SHA-256 | before / after | same | | |

Use evidence labels consistently: [O] actual learner observation; [D] documentation-supported; [C] calculated/manual expected; [S] supplied synthetic input or trace; [V] author-tested reference behavior, not a learner observation; [I] inference/hypothesis; [U] unavailable. The synthetic G-R numbers remain [S/C] even if you successfully run all commands. Do not report them as your machine's live output. Do not fabricate a measurement when missing. Record OS/distribution or environment type, selected utility implementation/version, measurement scope, units, relative time, elapsed interval where relevant, status, independent cross-check and any uncertainty. Private details are omitted in evidence delivered to others.

## 12. Cross-platform routes and interpretation boundaries

### 12.1 Windows PowerShell and graphical monitoring

For an authorized Windows learner using Windows PowerShell 5.1 or modern PowerShell 7, the following are documentation-supported read-only alternatives, not verified equivalents of the Linux commands. Use a dedicated ordinary-user PowerShell session; no Linux installation is required solely for a conceptual exercise. Check `Get-Command` and `Get-Help` for the installed version. Do not copy GNU flags into aliases. Use approved aggregate display and current process only; no unrelated process lists or paths in the evidence. As in Lesson 02, these observations are not a substitute for the module's separately required live Bash readiness.

```powershell
Get-Process -Id $PID
```

**Task and card:** inspect the current PowerShell process. `Get-Process` returns process objects; `-Id` selects the supplied ID; `$PID` represents the current PowerShell process ID. No file input, ordinary user, approved PowerShell workspace location, no elevation, 10-second limit. Expected one process object with version-dependent default formatting. `CPU(s)` when displayed describes accumulated processor seconds, not the same measure as Linux `ps %CPU`. Working-set properties are resident-memory-related quantities with their own definitions, not a universal byte-for-byte equivalent of RSS. The displayed result may include private identifiers; redact them. If unavailable or error, stop and use the paper trace; do not use `Get-Process` without a selection. PowerShell `$?` reports success as a Boolean for the preceding operation, not GNU status conventions; inspect errors as appropriate. No cleanup required.

For storage, use a trusted existing local FileSystem provider location and a known approved drive. A narrow example uses the current provider drive only, not all drives:

```powershell
Get-PSDrive -Name (Get-Location).Drive.Name -PSProvider FileSystem
```

**Task and card:** report the current filesystem provider drive if the installed version supports this parameter combination and the current location is on an approved local drive. `Get-Location` returns the current provider location; `.Drive.Name` selects its drive name; parentheses evaluate the nested expression; `-Name` and `-PSProvider FileSystem` constrain selection. No changes; ordinary user, no privilege, 10-second bound. Expected drive object with capacity information where supported; formatting, units, availability of fields and provider behavior vary. PSDrives are not always physical volumes and may represent network or temporary mappings; stop if the drive is unapproved, missing or capacity fields are unavailable. Use the approved graphical alternative or [S/U]; do not query all remote drives. This alternative is documentation-supported and not execution-tested; verify locally before use. No cleanup required.

Task Manager (Performance/Memory/CPU panels) and Resource Monitor provide graphical alternatives where already available and authorized. The exact CPU percentages, memory categories and disk fields depend on Windows version and tool. Observe only permitted aggregate values and your own process if needed; avoid exposing lists of unrelated tasks. Do not end tasks, modify startup behavior or open privileged tools. For known small file sizes use properties of only the sample files; distinguish size from size on disk and do not equate the latter with GNU du output. Use [D/S] if GUI access is restricted.

### 12.2 macOS

On an existing approved Mac, Activity Monitor provides CPU and memory information, including memory pressure as a distinct indicator. It is not necessary to install Linux's `free`. macOS utilities may use BSD-derived option conventions and different fields. A local `ps`, `top`, `df` or `du` command should only be used after confirming the exact supported option and scope via installed help. Do not transplant GNU `du -b`, procps `top -b -n 2 -d 1`, or process field names without checking. Use the approved graphical aggregate views and current-process filter if available. Quit the monitor after the planned short observation; never use quit-process or force-quit actions on unrelated applications. For disk usage, inspect properties of the exact sample directory/files in Finder if approved. File sizes and allocated storage semantics differ. No changes to settings, mount configuration or packages.

### 12.3 WSL, virtual machines and containers

An environment may expose accounting for a Linux guest, a host-backed mount, a process namespace, a virtual filesystem or a broader system view. For example, a container can have a memory limit lower than the memory total displayed by a tool, and CPU affinity or quota can reduce accessible capacity without changing a host's logical CPU count. A WSL-mounted Windows volume can have different filesystem accounting from the Linux home filesystem. An approved existing VM can have an assigned virtual disk smaller than the host's physical drive.

Do not equate these scopes. Record the environment type and known limits, and label any unconfirmed capacity or normalization [U]. Never change VM resources, cgroups, host mounts or system policies for a beginner observation. Do not infer GPU memory from `free`, nor a container's hard memory limit from a host-like memory total. GPU monitoring and quota-aware production observability are later topics.

## 13. Troubleshooting and common misconceptions

| Symptom or statement | Check / correction |
|---|---|
| `ps` returns an unfamiliar process | Stop; verify the current dedicated shell and selected PID semantics. Do not substitute another PID. |
| `ps` reports S rather than R | Sleeping may be normal; state is a snapshot. |
| `ps %CPU` differs from `top %CPU` | Check lifetime vs interval definitions, normalization, first-frame behavior and time scope. |
| `top` shows many tasks or full arguments | Stop the observation and use a safe fallback. Do not collect private data or change saved configuration. |
| `top` is missing | Use G-R and record U. Do not install or run as root. |
| A CPU percentage exceeds 100 | It may use one-CPU normalization for a multithreaded task; determine denominator before judging it invalid. |
| RSS values added across processes equal unique RAM | Shared pages can be counted more than once; do not claim unique residency. |
| VSZ minus RSS equals swap | Virtual mappings and residency are different; the difference is not a swap counter. |
| `free` reports little unused RAM | Check estimated available RAM and relevant trends; caches may be reclaimable. |
| Swap is occupied | No activity rate or root cause follows from occupancy alone. |
| `free` is missing on macOS | Use authorized Activity Monitor and document the distinct metric definitions. |
| `df` total differs from used plus available | Consider reserves, accounting and rounding; do not call it lost space. |
| `df` and `du` values are different | Confirm scope and units before comparing. |
| `du -s` prints one line, so traversal is shallow | It is output summarization, not a traversal bound; use only the verified flat tree. |
| `du -sb` differs from manual byte total | Check implementation/version, exact file inventory and links. GNU 9.7 does not add directory metadata sizes to apparent totals. |
| Nonzero status or partial report | Preserve sanitized error/status, stop, verify exact authorized path and scope. Do not elevate or widen search. |
| High usage implies a particular root cause | A measurement is evidence of a quantity, not causal proof; state hypotheses and needed corroboration. |

### 13.1 Repeatable diagnostic method

```text
 question -> choose tool + scope -> verify identity/version + safety
                  -> predict meaning and units -> bounded observation
                  -> check status + output scope -> cross-check
                  -> label interpretation and remaining uncertainty
             any unexpected result -> stop -> authorized read-only diagnosis
```

Before advancing, be able to explain why a failed or unavailable observation is a legitimate outcome. A smaller, correctly scoped observation is more valuable than a large, unauthorized one. A synthetic calculation demonstrates mathematical interpretation but does not establish live execution experience.

## 14. Independent exercises and answer cards

Complete the predictions without copying the guided results. Independent calculations use paper inputs only; they do not require preparing any additional files or loading the CPU, memory or storage subsystem. The module's Case I lab contains a separate assessed I-R scenario; do not prefill that independent lab with G-R observations or claim these exercises replace it.

### 14.1 Exercise A — choose the appropriate tool

For each situation, name the tool, intended scope and one limitation. Assume the authorized learning environment only.

1. Identify the learning shell's current process state.
2. Compare two bounded updates for the current shell.
3. Determine estimated available memory in the Linux environment.
4. Determine if the filesystem containing ROOT reports at least 100 MiB available.
5. Estimate allocated storage attributed to ROOT/data.
6. Verify that `data/labels.txt` contains exactly 21 bytes.

**Answer card:** (1) `ps` selected PID, snapshot only. (2) `top` two iterations, interval and normalization caveats. (3) `free`, estimate not guarantee and not necessarily process limit. (4) `df -Pk .`, filesystem not directory, 100 MiB = 102,400 KiB. (5) `du -sk -- data`, traversal of tiny known tree, allocation estimate. (6) `wc -c < data/labels.txt`, exact bytes read for known file, not allocated size; check status and integrity.

### 14.2 Exercise B — CPU interval reasoning [S]

A paper scenario (separate from G-R, I-R, P-R and M-R) has four accessible logical CPUs. Cumulative CPU time increases from 8.0 seconds to 10.5 seconds across a 2-second interval. Calculate the delta, one-CPU percentage, whole-capacity percentage, and explain whether one-CPU percentage above 100 is necessarily impossible. What would change if capacity were unknown or variable?

**Answer card [C]:** delta = 2.5 CPU-seconds. One-CPU reference = 2.5/2 × 100 = 125%. Whole capacity = 4 × 2 = 8 CPU-seconds; 2.5/8 × 100 = 31.25%. More than 100% in the first normalization is possible with concurrent execution across logical CPUs. This is a time-capacity ratio, not a count of instructions. If capacity is unknown/variable, do not assert the whole-capacity ratio with a fixed denominator; obtain authorized capacity information or leave it unresolved. Do not run a stress workload to reproduce the example.

### 14.3 Exercise C — memory interpretation [S]

A synthetic memory snapshot reports total 2048 MiB, free 64 MiB, estimated available 768 MiB, occupied swap 128 MiB; no swap activity rate is supplied. Calculate inferred unavailable memory and its percentage; calculate estimated available fraction. Explain why free and occupied swap alone cannot prove thrashing.

**Answer card [C]:** inferred unavailable = 2048 − 768 = 1280 MiB; 1280/2048 × 100 = 62.5%. Available fraction = 768/2048 × 100 = 37.5%. Free is unused memory, not all usable reclaimable capacity. Occupied swap is a quantity, not an activity rate. Need scope, time series and relevant workload/latency evidence before diagnosing harmful pressure.

### 14.4 Exercise D — storage interpretation [S]

A filesystem reports 50,000 KiB total, 30,000 KiB used and 15,000 KiB available. A known directory contains two regular files, 3 bytes and 5 bytes. Its allocation report is 12 KiB. Calculate (a) accounting difference, (b) df-style percentage and displayed upward rounded percent, (c) used/total fraction, (d) total logical bytes, (e) reported allocation in bytes. Can any of these establish exactly which files are responsible for total filesystem usage? Is this filesystem's reported available space sufficient for a new case under the safety contract?

**Answer card [C]:** difference 5,000 KiB. df denominator 45,000 KiB, 30,000/45,000 × 100 ≈ 66.6667%, upward rounded 67%. Used/total = 60%. Logical file bytes = 3 + 5 = 8. Reported allocation units convert as 12 × 1024 = 12,288 bytes. The allocation is an estimate, not unique physical bytes. `df` cannot identify the files responsible for all usage. 15,000 KiB is below 102,400 KiB, so do not create a live case there. This is only paper data.

### 14.5 Exercise E — interpretation and safety review

Explain what is wrong with each proposed conclusion, and give the safer correction:

- “The selected process has a virtual size of 8 GiB, therefore it consumes 8 GiB of physical RAM.”
- “The system has little free RAM, so I must clear caches immediately.”
- “The process list is restricted; I should run the monitoring command as administrator.”
- “A directory summary is small, so I can recursively inspect the whole filesystem.”
- “Two lifetime CPU percentage snapshots differ by 0.2 percentage points, so interval utilization was 0.2%.”
- “The filesystem is almost full, so the smallest safe approach is to delete files until the percentage decreases.”

**Answer card:** virtual and resident memory differ; use appropriate resident and scope-aware measures. Cache reclaimability and available memory matter; do not change cache policy. Use ordinary authorized observations or labeled fallback. Output summarization does not bound traversal; use exact verified tree only. Lifetime-ratio difference is not interval utilization; use appropriate cumulative CPU time deltas and elapsed interval. Diagnose capacity and authorization, not deletion of important or unrelated files; if a write is unsafe, defer it and seek approved support.

### 14.6 Exercise F — independent evidence review

Revisit the guided evidence ledger without rerunning the commands repeatedly. For every row, check whether scope, units, tool/version, observation time, status and meaning are clear. Select one actual discrepancy or an explicitly supplied synthetic discrepancy, explain why it arose or what would need confirmation, and propose a read-only verification or fallback. Do not create an error by removing inputs or changing permissions. Recalculate the G-R CPU, memory and storage results closed-notes. Confirm that any live evidence you recorded was obtained in the permitted scope and that the original hashes match. If blocked, write the exact missing competency and what authorized environment would be needed for later remediation.

## 15. Engineering applications, trade-offs and learning evidence

### 15.1 Practical relevance in AI and software engineering

| Engineering situation | Relevant introductory observation | Important limitation |
|---|---|---|
| A preprocessing script is slow | Compare permitted process state and CPU/memory observations. | Latency can come from I/O, serialization, scheduling or other factors; one snapshot does not isolate cause. |
| A model data-loading step runs out of space | Check filesystem available capacity and exact authorized dataset tree size. | Filesystem capacity does not establish quotas or safe deletion targets. |
| An application appears memory-heavy | Compare resident and virtual process fields and aggregate available memory. | GPU memory, allocator details and container limits need different tools. |
| A batch job seems idle | Interpret process state, lifetime vs interval accounting. | Waiting can be normal; avoid arbitrary process signals. |
| A build or data pipeline needs temporary files | Verify target filesystem available space and planned bytes before writing. | Allow for metadata and temporary expansion; do not assume reported available guarantees success. |

These examples explain the relevance of the foundation; no production deployment or monitoring platform is built here. Later Linux, software engineering, data engineering, MLOps and infrastructure modules will introduce workload-specific measurement, profiling and controlled remediation.

### 15.2 Trade-offs

A one-time process snapshot is cheap and understandable but can miss brief bursts. Repeated monitoring gives more temporal context but consumes resources and may expose unnecessary information. Aggregate memory counters are useful for capacity awareness but cannot by themselves attribute memory to an application or prove pressure. Filesystem reports are efficient for checking headroom; directory traversal helps attribute usage but can be expensive and privacy-sensitive when uncontrolled. Apparent-size accounting is useful for planning content size, while allocation accounting is closer to filesystem storage attribution, subject to implementation and shared storage limitations. Select the smallest observation that answers the current question.

### 15.3 Learning journal and self-review

Record the Lesson 14 evidence in [learning-notes.md](learning-notes.md) using the existing lesson entry. Do not add a separate curriculum file. Include your own resource-relationship diagram, G-R derivations, one live scoped observation or a labeled U fallback, an explanation of any mismatch, sanitized context, independent verification and a specific engineering application. If you performed live inspection, preserve the seven input digests in the local evidence ledger and confirm no new sample file or background job from this lesson. Use M/A/D and O/D/C/S/V/I/U consistently. A learner observation must come from the learner's actual execution, not from a supplied trace.

## 16. Knowledge assessment and mastery requirements

### 16.1 Closed-notes assessment

1. Match the five utilities to process snapshot, repeated monitor, memory, filesystem capacity and directory usage.
2. Explain PID versus PPID, and why `$$` is appropriate only in the defined teaching-shell context.
3. Explain the R, S, T and Z primary process states.
4. Distinguish lifetime CPU ratio from interval CPU measurement and explain why a rounded percentage difference is invalid as a rate.
5. Derive both G-R CPU percentages using the exact original values.
6. Explain how a process can exceed 100% CPU in one normalization, and why this does not prove a fault.
7. Interpret RSS and VSZ, and explain shared-memory double counting.
8. Explain `top -b -n 2 -d 1 -p "$$"`; name the permitted interactive exit key and the time limit.
9. Explain why the first top frame needs care and why selected PID output does not necessarily constrain system summaries.
10. Define total, free, available, buff/cache, shared and used memory under the selected tool definitions.
11. Derive the G-R unavailable memory amount and percentage, and interpret the occupied swap figure.
12. Derive the G-R accounting difference, df-style utilization and rounded value, and used/total percentage.
13. Convert 100 MiB to KiB and explain why `df -Pk .` is used for the storage preflight.
14. Explain `du -sk -- data` and why `-s` is not a traversal-depth limit.
15. Independently derive the GNU 9.7 apparent-byte total for `data/` and the exact `labels.txt` byte count.
16. Name at least three reasons `df` and `du` may differ, including at least one scope explanation and one allocation/lifecycle explanation.
17. Compare Linux `free`, Windows graphical memory inspection and macOS Activity Monitor without claiming their fields identical. Explain a guest/host scope caveat.
18. List the observation evidence fields and identify three mandatory stop conditions.
19. Why does a status-0 command not establish a performance root cause? What additional evidence might strengthen a diagnosis?
20. Explain which original files may be changed in this lesson, what cleanup is expected, and how you demonstrate preservation.

### 16.2 Answer key

1. `ps`, `top`, `free`, `df`, `du` respectively.
2. PID identifies selected process, PPID its parent; use current dedicated Bash PID, not arbitrary or stale PIDs; subshell semantics can differ.
3. R running/runnable, S interruptible sleeping, T stopped, Z terminated awaiting collection; modifiers and transitions possible.
4. Lifetime ratio averages since process start; interval rate needs compatible cumulative time delta divided by elapsed interval. Rounding and differing denominators invalidate simple subtraction.
5. 2.2−1.2 = 1 CPU-second; elapsed 4 seconds; 1/4 = 25%; 1/(4×4) = 6.25%.
6. Multiple threads can run on multiple logical CPUs; 100% may represent one CPU instead of whole capacity. Need measurement convention and workload context.
7. RSS estimates resident memory (may include shared pages), VSZ virtual address space; neither their difference nor sum of RSS proves unique physical use or swap.
8. Batch mode, two iterations, requested one-second delay, own shell PID. Interactive `q` exits monitor; stop at ten seconds, no task-control or configuration actions.
9. Initial interval may differ; aggregate summaries and task display selection may have different scopes.
10. Total usable RAM; free unused; available estimated for new workloads without swapping; buff/cache combined buffers/cache; shared mainly tmpfs-related; modern selected used total minus available. Fields overlap and definitions can change.
11. 8192−3072=5120 MiB, 5120/8192=62.5%; occupied swap 256 MiB with no activity-rate evidence, not proof of pressure.
12. 100000−60000−35000=5000 KiB; used/(used+available)=60000/95000≈63.158%, display 64%; used/total=60%.
13. 100×1024=102400 KiB. Select containing filesystem, explicit 1024-byte reporting units; space estimate not guaranteed write authorization or quota.
14. Summary allocated usage in KiB for exact verified `data`; still traverses the tree, therefore the tiny tree is the actual scope bound.
15. 14+21+12+7+9=63 bytes; `labels.txt` 21 bytes. Apparent-size total excludes directory metadata sizes on reference GNU 9.7. Allocation can differ.
16. Different scope, deleted-but-open objects, reserves/metadata, rounding, sparse/shared/compressed storage, permissions, mounts or time differences; no single explanation automatically applies.
17. Different definitions and normalization conventions; macOS does not normally provide Linux `free`; Windows CPU(s) can be cumulative. Guest/container display may not equal host capacity or process limit.
18. Environment/version, selected scope, units/definition, time/interval, prediction, observation or fallback, status, limitations, verification. Stop for elevated account, unexpected path/link, over-broad/private output, timeout, missing tool or hash mismatch, among others.
19. A status reports completion under command conventions; result may concern wrong scope or insufficient metric. Need workload context and compatible repeated/independent evidence, not unsupported causal claims.
20. None; read-only inspection only, except session-local status bookkeeping and bounded wait. No new sample files, configuration directories or jobs expected. Compare exact original input inventory and SHA-256 digests; access time/cache may vary; do not remove originals or prior outputs.

### 16.3 Mastery gate

The supplementary assessment target is at least 17/20, with correct answers to 1, 4–5, 8–9, 11–16 and 18–20. This is formative, not a replacement for the authoritative module assessment. For the core competencies use the module's 0–2 scale: 0 = cannot explain/perform, 1 = needs guidance, 2 = independent correct prediction, explanation, scoped verification (or an authorized labeled fallback) and safe reasoning. All safety gates are mandatory regardless of score.

| Core competency | Independent demonstration required for score 2 |
|---|---|
| Tool selection | Explain all five utilities and distinguish process, aggregate, filesystem and directory scope. |
| CPU | Calculate 25% and 6.25% from G-R without notes; explain normalization and measurement interval. |
| Memory | Calculate 62.5% inferred unavailable; distinguish free vs available and refuse pressure diagnosis from isolated readings. |
| Storage | Calculate 64% df-style rounded usage and 60% total-capacity fraction; distinguish apparent, allocation and content units. |
| Discrepancy reasoning | Identify three plausible explanations for resource discrepancies and describe appropriate evidence. |
| Safe observation | Record actual scope, versions, units, status, time, bounded selected process/aggregate observation or explicit supplied-data fallback. |
| Integrity and privacy | No unauthorized writes/process actions, private data not exposed, seven original input contents preserved if live practice occurred. |

Do not mark an unavailable live measurement O. Use the G-R trace [S/C] with U for the missing live command and record the reason. Conceptual mastery of resource interpretation is possible with the authorized fallback; it does not establish completion of the module's separate live Bash competency requirements. Remediate errors before proceeding. Do not repeat a risky observation merely to meet a score.

## 17. Summary and downstream handoff

`ps` reports selected process snapshots, `top` provides bounded repeated observations, `free` reports aggregate RAM and swap accounting, `df` reports capacity of the filesystem containing a path, and `du` estimates space attributed to a selected tree. Logical bytes, allocated blocks, estimated availability, lifetime ratios and interval percentages are different quantities. Always identify the scope, unit, denominator, observation interval and tool version. The G-R scenario demonstrates CPU utilization of 25% of one logical CPU or 6.25% of four-CPU capacity, an inferred unavailable memory fraction of 62.5%, and a df-style usage of approximately 63.158% rounded upward to 64%. These are synthetic calculations, not live observations. The Case G data directory contains 63 logical content bytes; allocated usage is filesystem-dependent.

The next lesson introduces shell jobs, foreground/background execution, identity checks and safe termination requests for one bounded learner-owned sample process. This lesson does not perform those process-control exercises or alter priorities or system configuration. Advanced performance analysis and production monitoring remain deferred. Complete your review and wait for explicit instruction before advancing.

[Previous lesson](13-users-groups-permissions-chmod-and-least-privilege.md) · [Next lesson](15-jobs-background-processes-and-safe-process-termination.md)
