# 15 — Jobs, Background Processes, and Safe Process Termination

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C05-Developer Tools and Programming Readiness/`  
**Module:** `11-Terminal-Shell-and-Linux-Fundamentals/`  
**Version:** 1.0

[Module orientation](README.md) · [Learning journal](learning-notes.md) · [Previous lesson](14-ps-top-free-df-du-and-resource-inspection.md) · [Next lesson](16-package-installation-and-updates-from-trusted-sources.md)

> **Mandatory safety boundary:** Live process control in this lesson is limited to one verified, learner-created GNU `sleep` process in a dedicated interactive Bash session. The normal completion route is preferred. Optional foreground interruption or TERM is allowed only after the specified identity checks, within five seconds of launch, and only for that single job. Never signal an arbitrary PID, another user's process, a system service, a security application, an editor with unsaved work, or an unrelated shell. Suspension and forced termination are paper-only. Do not elevate privileges. If job identity, scope, time or terminal behavior is uncertain, allow the bounded sample to finish naturally and use the paper trace. Do not blindly paste an entire exercise.

## 1. Introduction, prerequisites and learning outcomes

### 1.1 Why engineers need process lifecycle awareness

You launch a command to inspect a dataset. Until it finishes, your shell may wait and the terminal may not show a new prompt. Another command may run while you continue typing. These two experiences reflect how the shell manages commands as foreground and background jobs. Neither experience alone tells you how much CPU is being used, whether the command is healthy, or whether it will finish successfully.

A production AI workload may be a training process, a data importer, a model-serving process or a test runner. The lifecycle matters as much as launching the program: a process can hold memory, open files, network connections or partially written results. A request to stop it is not proof that it has released resources or saved its state. Even a background job that appears quiet may be running, blocked, stopped or already completed. The purpose of this lesson is to establish an accurate, safe mental model before learning process supervision and orchestration later.

We will use the small, time-limited `sleep` utility rather than real workloads. It demonstrates waiting and job ownership without deliberately creating CPU load, writing files or contacting a network.

### 1.2 Prerequisite diagnostic

Review Module 08 (process creation, scheduling, ownership, signals and termination), Module 10 (open file references, buffering and durability), Lesson 03 (safe workspace), Lesson 09 (exit statuses), Lesson 12 (command resolution), Lesson 13 (least privilege), and Lesson 14 (process snapshots). Before continuing, explain:

1. What distinguishes a program stored on disk from a running process?
2. What do PID, PPID and effective UID identify?
3. Why does a process in a sleeping state still exist?
4. Why does `$?` need to be captured immediately?
5. Why is a successful status from an inspection command insufficient evidence that the inspected task finished?
6. Why does an ordinary user's ability to access a resource not imply authorization to modify it?

Expected reasoning: a process is an executing program instance with managed state; PID identifies a process in an applicable PID namespace, PPID its parent, and effective UID its effective user identity. Sleeping is a scheduling/waiting state, not termination. `$?` reflects the most recent pipeline's status and is replaced by subsequent commands. Inspection status concerns the inspection itself. Authorization and least privilege remain separate from technical capability.

### 1.3 Learning outcomes

| Depth | Outcome |
|---|---|
| M | Distinguish foreground and background execution, shell jobs, PIDs and process groups. |
| M | Explain job-table entries, job identifiers, `$!`, `jobs`, `fg`, `bg`, `wait` and bounded asynchronous execution. |
| M | Distinguish running, sleeping, stopped, resumed, terminated and collected states. |
| M | Explain terminal-generated signals, ordinary termination requests and forced termination risks. |
| M | Verify a single live learner-owned process using current job, PID, PPID, effective UID, name, state and elapsed-time constraints. |
| M | Demonstrate normal completion and capture status; explain one safe optional signal path or its paper trace. |
| M | Verify cleanup and distinguish an accepted signal request from actual termination and application cleanup. |
| A | Explain session closure, background-resource risks, and PowerShell job abstractions. |
| D | Defer service supervision, daemon administration, advanced process-group manipulation, scheduling, orchestration and production shutdown design. |

M = mandatory independent mastery; A = awareness; D = deferred. Suggested allocation: 2–3 focused hours within the module plan. Live process duration is bounded independently of study time.

## 2. Processes, jobs and terminal interaction

### 2.1 The program, process, shell and terminal

A terminal emulator provides the input/output interface. Bash interprets command text. For an external command such as `sleep`, Bash ordinarily starts a child process to execute the resolved program. The operating system manages its identity, address space, open descriptors, execution state and scheduling. Bash keeps bookkeeping about jobs that it starts. A job can consist of one command or a pipeline with multiple processes; it is not necessarily one PID.

```text
Terminal emulator / controlling terminal
                |
                v
Dedicated interactive Bash (shell PID = $$)
     |                         |
     | job table               | launches children
     | [1] -> job group         v
     |                    sleep process (PID = $!)
     |                    parent = shell PID
     |                    effective UID = learner UID
     |                    CPU / memory / descriptors
     +------------------------> lifecycle status collection
```

The diagram depicts a single simple external command under normal interactive job control. Shell built-ins often execute in Bash itself. Subshells, pipelines and other execution modes may change the relationship. In this lesson, `$$` refers to the original dedicated interactive shell; Bash may retain that value within a subshell, so do not substitute a subshell exercise or another terminal.

### 2.2 Foreground and background are interaction relationships

| Property | Foreground job | Background job |
|---|---|---|
| Shell prompt | Normally waits for job completion or stop | Normally returns without waiting for completion |
| Terminal input | Foreground process group normally receives input | Background reads from controlling terminal may cause a stop |
| CPU and memory | Depends on workload and scheduler | Depends on workload and scheduler |
| Terminal output | May write to terminal | May also write to terminal; can interleave |
| Lifecycle | May run, block, stop or terminate | May run, block, stop or terminate |

A background process is not automatically faster, lower priority, detached, isolated, persistent, or safe. A foreground job can be sleeping instead of computing. A background job can use CPU intensively. Background execution changes shell waiting and terminal interaction; it is not a resource limit. The operating system scheduler still manages runnable processes independently of your perception of the terminal.

### 2.3 Identifiers and their scopes

| Identifier | Example (synthetic) | Meaning |
|---|---|---|
| Shell PID (`$$`) | 4100 | PID of this dedicated Bash under the exercise assumptions |
| Job number | `[1]` | Number assigned by this Bash session to a job |
| Current job specifier | `%+` | Job currently selected by this shell's job bookkeeping; can change |
| Child PID (`$!` immediately after launch) | 4123 | Most recent asynchronous command's PID in this simple single-process case |
| PPID | 4100 | Parent process ID at the time of observation |
| Effective UID | 1000 | Effective user identity associated with the selected process |
| Process group | group containing sample | OS grouping used by job control and terminal signal delivery |

Values are illustrative, not your machine's identifiers. Never type a synthetic numeric PID as a signal target. The numeric job number is shell-local. A second Bash could have a different `[1]`. A pipeline may have several PIDs in one job group; Bash's `$!` is not a complete list of its members. We use one `sleep` only, making the mapping easy to verify.

PIDs are reused after processes exit. A number recorded earlier may later identify a different process. The command name `sleep` is also not sufficient identity: another process can have the same name, and names are not immutable proof of provenance. Parent, ownership, current job association, state, immediate launch history and timing are jointly important. Even these observations are snapshots, not an atomic guarantee; this is why the optional action targets the verified current shell job and never retries by numeric PID.

### 2.4 Asynchronous launch and job status

`&` is a Bash control operator at the end of the command. Bash starts the asynchronous command without waiting for its eventual exit before giving control back. A successful asynchronous launch status is not the final child status. `$!` must be saved before any other asynchronous launch changes it. `jobs -l` reports this shell's job list with PID information; it is not a replacement for `ps` and does not enumerate all OS processes.

The shell can retain a completed child's status for `wait` even when a completion notification removes it from `jobs` output. Conversely, an empty job table by itself does not prove that an arbitrary program or its descendants are gone. This lesson deliberately uses a single, known child with no application descendants. Do not extend this method to process trees or daemonized programs.

## 3. Lifecycle and state transitions

### 3.1 State model

```text
launch -> runnable / running <---- event ready ---- sleeping / blocked
               |     |                                  ^
               |     +-------- wait for event ----------+
               |
               +---- stop request ----> stopped
               ^                           |
               +------- resume ------------+

runnable / running or sleeping -- normal exit / terminating signal
                                -> terminated -> parent collects status
                                              -> reaped / collected

A stopped process can also terminate under applicable signal semantics.
```

This is a simplified conceptual model; signal delivery and scheduling have more states than shown. Termination from a stopped state depends on the signal and implementation; do not use the drawing as instructions. A process can be in an interruptible sleep (`S`) while awaiting an event, runnable/running (`R`), stopped (`T`, with other stopped/traced codes possible), or a zombie (`Z`) after termination but before status collection. `ps` shows a momentary state; letters following the main state can indicate additional attributes. A zombie does not run or hold its former full execution resources, but retains enough kernel information for the parent to collect completion status. Do not attempt to signal or clean up unrelated zombies.

### 3.2 Stopping is not terminating

A stop request suspends execution rather than completing the workload. Stopped processes retain process identity, memory mappings and open resources. A normal timer in a stopped program does not ensure timely exit, because the program may need to be scheduled again to finish. That is why the live exercise never suspends the sample. `bg` resumes a stopped job without making it the foreground job; `fg` brings a job to the foreground and resumes it if necessary. These are job-control operations performed by Bash in an environment where job control is enabled.

### 3.3 Paper-only suspension sequence

**Do not execute this sequence.** Assume a single owned sample with job number 1 in an illustrative interactive terminal.

| Step | Simulated event | Shell and process result |
|---|---|---|
| 1 | Foreground sample starts | Shell waits; sample sleeps or runs |
| 2 | Terminal suspension request (Ctrl+Z) | Foreground group normally receives SIGTSTP; sample may stop and shell regains prompt |
| 3 | Inspect job table | Job may be shown as Stopped; `ps` main state T |
| 4 | `bg` on verified job | Continue in background (SIGCONT as applicable); prompt available |
| 5 | `fg` on verified job | Foreground interaction; shell waits again |
| 6 | Natural completion or appropriate interrupt | Child terminates; shell obtains completion status |

Keyboard mappings are terminal settings and programs may handle, block, or ignore certain signals. If the terminal is in raw mode or job control is unavailable, behavior may differ. Never deliberately stop the live sample to meet a demonstration requirement.

## 4. Signals, termination and data integrity

### 4.1 What is a signal?

A signal is an operating-system notification directed to a process or process group under applicable identity and permission rules. It can request an action or indicate an event. A process may use a default disposition, catch/handle a signal, ignore it where permitted, or delay its delivery by blocking it. Signals are not application-level messages carrying proof of successful cleanup. `kill` is historically named; its fundamental behavior is to request delivery of a signal, not necessarily to terminate the target immediately.

| Signal | Usual introductory interpretation | Important qualification |
|---|---|---|
| SIGINT | Interrupt, often Ctrl+C for foreground group | Program may handle or ignore it; terminal configuration matters |
| SIGTSTP | Terminal stop request, often Ctrl+Z | Can be caught or ignored; this is not normal completion |
| SIGCONT | Continue a stopped process | Resumption does not guarantee progress or success |
| SIGTERM | Ordinary termination request; default for `kill` in Bash/GNU | Application may handle, delay, ignore or terminate without cleanup |
| SIGKILL | Forced termination signal | Cannot be caught, blocked or ignored; no application handler opportunity |
| SIGHUP | Historically terminal/session hangup; also used by some apps | Exact shell/session response and app interpretation vary |

The signal names are portable concepts where available, but numeric values and status encodings can differ. The sample uses the symbolic name TERM only. Forced termination is not a practical exercise and no forced-termination command is supplied.

### 4.2 Terminal delivery and process groups

```text
Keyboard Ctrl+C (normal configured terminal)
       |
       v
Terminal driver recognizes interrupt character
       |
       v
Signal delivered to foreground process group
       |
       +---> foreground process A
       +---> foreground process B (if same pipeline group)

Background jobs are not automatically the targets of this terminal event.
```

This explains why Ctrl+C at a shell prompt is not a reliable way to terminate a background job. In the optional `fg` route, Bash first transfers foreground interaction to the verified job; only then is the keyboard interrupt directed to that foreground group. A terminal shortcut is not a literal shell command and must never be pasted as text. Ctrl+Z and other suspension operations remain paper-only here.

### 4.3 Ordinary exit, graceful shutdown and forced termination

A successful program normally completes its task, flushes or closes relevant resources as designed, and exits. A cooperative program may handle a termination request by stopping new work, finishing or safely abandoning the current unit of work, recording status, closing resources, and exiting. Merely receiving SIGTERM does not establish that any of these steps occurred. GNU `sleep` is deliberately simple: it has no important work product or application cleanup protocol. Its termination demonstrates signal delivery and status collection, not a model checkpoint or transaction being saved.

```text
Paper example: AI batch worker receives shutdown request
    -> stops accepting new records
    -> resolves in-flight record according to its contract
    -> writes approved checkpoint if supported
    -> closes resources
    -> exits and emits completion evidence

Each step needs verification. Not all applications implement this sequence.
```

Forced termination prevents the program from running its own signal handler for that request. It can leave incomplete files, interrupted transactions, inconsistent checkpoints, or unsaved data. The kernel releases process resources upon actual termination, but cannot infer application-specific cleanup requirements. Even forced termination is not a general guarantee of immediate disappearance; kernel waits and status collection matter. A production recovery decision requires authorized operational procedures, not a beginner experiment.

### 4.4 Three separate results

1. **Request status:** did Bash report that the signal request succeeded?
2. **Child completion:** did the known child actually finish, and what status did the waiting shell obtain?
3. **Application correctness:** were the application's intended outputs, cleanup and invariants verified?

For the sample, application correctness means no remaining learner job and no changes to the original fixtures. For a real service, it might require checkpoint integrity or successful rollback. A zero status from `kill` is only evidence of the request, not a child exit code. A zero status from `wait` for the known sample supports natural completion; it does not verify any real application's business result.

## 5. Execution contract and preflight

### 5.1 Selected environment

All live command cards in this lesson assume the module's selected ordinary-user Linux route: interactive GNU Bash 5.x (reference Bash 5.2.37 on Debian GNU/Linux 13), GNU Coreutils `sleep`, `id`, `ls`, `sha256sum` (reference 9.7), procps-ng `ps` (reference 4.0.4), and GNU-compatible options. `jobs`, `fg`, `bg`, `kill`, `wait`, `printf`, `type`, `unset` and `set` refer to Bash built-ins unless stated otherwise. Use an already authorized native Linux, existing WSL 2 Linux filesystem, or approved Linux VM, with an actual controlling terminal and job control enabled. No installations, profile modifications, permission changes, system configuration changes or elevated commands. Native PowerShell, unsupported shells, unavailable terminals or unavailable job control use paper alternatives. macOS and other Unix-like systems may support similar concepts but options and behavior must be checked locally; do not transplant GNU syntax blindly.

All commands assume the physical working directory is the previously prepared private Case G root, recorded as `ROOT` according to Lesson 03. Use the original seven files, no sample creation or output redirection in this lesson. The tree must be owned by the ordinary learner, non-shared, local, not host-mounted/synced, and link-free. No search of unrelated directories. If a new workspace is needed, use Lesson 03's exact approved fixture recipe first, not an improvised path. The existing `scratch/mode.txt` from Lesson 13 and known output files from earlier lessons may remain; record the inventory baseline and do not modify them.

### 5.2 Budgets and stop conditions

| Constraint | Bound |
|---|---|
| Original fixture | Seven small known files, 662 logical bytes in total |
| Total workspace | At most 64 files, each at most 16 KiB, at most 2 MiB logical data |
| Traversal / previews | At most 3 search levels, at most 20 lines per preview; prefer exact paths |
| Workspace preflight | At least 100 MiB available before fixture preparation |
| Foreground demonstration | `sleep 3`, approximately three seconds under ordinary scheduling |
| Background demonstration | One `sleep 20`, normally exits in about twenty seconds; no artificial load |
| Optional control action | Complete checks and request within five seconds of launch, else natural completion |
| Observation command | Stop unexpected own foreground observation after ten seconds |
| Expected sample completion | Within thirty seconds in the permitted scenario; normal timing is not a hard OS deadline |
| Processes | Only one deliberate sample sleep at a time; no recursive launch, loops, stress tests or additional jobs |

Normal `wait` for the owned twenty-second sample is an intentional bounded lifecycle wait, not a ten-second inspection. If it remains unexpectedly beyond the expected thirty-second bound, do not launch another job, force termination, or try unrelated targets. Interrupt the wait only if it is safe to do so in the dedicated shell; an interrupted wait may return before the child terminates. Stop the exercise, preserve sanitized evidence and seek authorized support. Never assume that ending the wait ends the child. No process-control experiment in a busy terminal, shared session, production machine or session containing unsaved work.

### 5.3 Evidence and command conventions

R = read-only observation (access timestamps/caches may change); S = current-shell state only; P = bounded learner-owned process action; W = named workspace write (none required here). Unless separately marked, all examples are R/S/P as specified, no elevation, one line at a time, within the preceding bounds. `$` within syntax denotes shell expansion; do not type prompt prefixes, illustrative output, synthetic numbers, or a placeholder as a command. `printf` uses a fixed format and quoted data. A status of zero ordinarily means success according to that command, not a universal task guarantee.

Keep the learner's evidence separate from instructional predictions: O = actual learner observation; D = documentation-supported; C = calculated/manual expected; S = supplied synthetic trace; V = author-tested reference behavior (not learner evidence); I = inference/hypothesis; U = unavailable. These evidence labels are distinct from the S operation class. Record only redacted role labels such as `SHELL_PID`, `SAMPLE_PID` and `UID_MATCH`; never publish real user names, hostnames, private paths, complete process lists, arguments or environment dumps. A paper trace is not a live observation.

### 5.4 Pre-launch command cards (R/S)

**Purpose:** establish the trusted execution environment before any new job. Dependencies: existing Bash job control and known utility implementations. Verify `ROOT` was recorded by Lesson 03, not a guessed string. A root account or uncertain workspace stops the exercise. Inspect privately, not in shared evidence.

```bash
id -u
pwd -P
printf 'recorded root: %s\n' "$ROOT"
```

`id -u` prints numeric effective UID; 0 means stop. `pwd -P` prints physical CWD. The last command prints the recorded root for private comparison only; the label is not a boolean test. Compare exact paths. If ROOT is unset/empty, paths differ, or any link/unapproved mount is present, stop; use Lesson 03 to recover safely. No navigation to an unknown root. The status of each successful inspection is normally 0. A successful `printf` does not establish a path match.

```bash
ls -ld -- . data logs out scratch scripts
```

`-l` long format, `-d` metadata for the directory operands rather than their contents, `--` ends options for GNU ls, `.` current directory. Inspect owner, type and approved scope; directories should have ordinary private permissions. Unexpected entries, links or errors require stopping. Known root safety was established in Lesson 03. Do not follow links or change modes here.

```bash
printf 'shell flags=%s\n' "$-"
set -o
```

`$-` contains current shell flags; `i` indicates interactive Bash. `set -o` without a mode prints options. Inspect locally: `monitor` should be on, and `errexit` should be off for this lesson's expected nonzero statuses. `nounset` should not interfere with the planned unset checks; use the original controlled teaching session. If settings differ or job control isn't available, stop and use paper trace rather than altering unrelated sessions. This is a read-only inspection of settings; do not collect the complete environment. The options listing is a bounded shell-settings inspection, not a file preview.

```bash
type -a sleep
type -a ps
type -t jobs
type -t fg
type -t kill
type -t wait
```

`type -a` identifies all applicable command candidates (paths may vary); `type -t` identifies the first command category. Require trusted external GNU `sleep` and procps `ps`, and Bash built-ins for job actions. Stop on alias, function, unknown executable, missing command or unexpected resolution. Check local version documentation as in Lessons 03 and 12. A successful lookup means the name resolves, not that an unfamiliar executable is trusted.

```bash
jobs -l
printf 'shell PID=%s\n' "$$"
id -u
```

`jobs -l` adds PID information to the job listing; it must show no jobs. If any jobs or unexpected completion notifications are present, do not manage them: use a dedicated fresh authorized session instead. Record shell PID and effective UID privately for later comparison. `$` expansion `$$` supplies this shell's PID under the stated assumptions. Confirm sample variables `sample_pid` and `rc` are not needed by any existing workflow; use only the dedicated shell. If a sample variable is already in use or read-only, use a clean shell rather than overwriting important state. For all commands, if a utility is missing or status unexpected, stop and choose the fallback, not elevated execution.

### 5.5 Pre- and post-exercise integrity check (R)

Use the same approved root before and after the exercise, and privately check the seven known files are regular owned nonlinks, then run the following single command if GNU sha256sum is available. No report files are created.

```bash
sha256sum -- logs/events.log data/numbers.txt data/labels.txt 'data/name with space.txt' data/note.txt data/.note scripts/report.sh
```

Each operand is an exact known file; single quotes preserve spaces in the filename, and `--` ends GNU options. Success emits seven digest lines and status 0. Compare with your Lesson 03 initial ledger. If a digest differs or any file is missing, stop and do not restore/delete anything automatically. Digest equality supports byte preservation, not absence of access-time changes or all metadata changes. Check known file inventory before and after using the earlier approved listing procedure. No additional files are expected in this lesson. If hashing is unavailable, document the missing observation and compare the known contents/byte counts; do not fabricate hashes.

## 6. Guided live procedure — foreground sample

Complete preflight and predict expected behavior before entering the command. P = launch one short, owned child; no file inputs, writes, network or additional workloads. GNU `sleep` accepts a duration in seconds; 3 is a finite duration. It normally completes around three seconds (scheduling can delay it). Run the command in the dedicated foreground shell only.

```bash
sleep 3
```

While the sample runs, observe the prompt is unavailable. Do not type unrelated commands or keyboard suspension. Allow natural completion. At the returned prompt capture status immediately (do not execute another command in between):

```bash
rc=$?
printf 'foreground status=%s\n' "$rc"
```

`rc=$?` saves the previous command/pipeline status as a shell-local assignment, and the fixed format `%s` prints the saved value. Expected output:

```text
foreground status=0
```

This is a predicted normal result, not a guarantee. A signal, scheduling delay or utility failure may produce a different outcome. No process should remain from the foreground sample. If the sample runs unexpectedly long, apply the ordinary foreground observation stop rule only to the identified sample; do not use force. An unexpected result stops further live operations. Record elapsed time approximately and check the job table:

```bash
jobs -l
```

Expected: no jobs. If an entry exists, stop; do not act on it. This first natural completion is a mandatory demonstration for the live route. It is distinct from the following one background sample; do not overlap them.

## 7. Guided live procedure — background sample and identity

### 7.1 Rehearse the checks before launch

You will have a short sample lifetime. Read the entire procedure and predict outputs first. Do not rush optional termination. If you cannot confidently complete all verification within five seconds, choose normal completion by default. That route still satisfies the practical lifecycle requirement and the optional signal can be explained on paper. Privately note the earlier shell PID and UID, confirm one dedicated session and no jobs; have a clock available to estimate elapsed time. Do not perform additional commands merely to consume the interval.

### 7.2 Launch exactly one job (P/S)

Verify all §5 checks remain true and original foreground sample has completed. The next line starts one asynchronous GNU `sleep` process, normally exiting after twenty seconds. It does not intentionally write files or consume significant CPU. `&` is the shell's asynchronous-list operator, not a `sleep` argument. The interactive shell returns a job number and PID; exact values vary.

```bash
sleep 20 &
```

At the very next prompt save the most recent asynchronous PID. Do not launch any other asynchronous command. Record launch-relative time.

```bash
sample_pid=$!
printf 'sample PID=%s\n' "$sample_pid"
```

`$!` expands to the PID of the most recent asynchronous command under this single-child exercise. The assignment is session-local. Expected value is a positive decimal PID greater than one; reject empty, zero, one, nonnumeric or ambiguous values. Never substitute a guessed number. The output label is for private matching, not to share. Verify the job table and selected process:

```bash
jobs -l
ps -p "$sample_pid" -o pid,ppid,uid,stat,comm
```

`ps` is procps-ng: `-p` selects the exact previously captured PID, `-o` selects only the specified columns; `pid` process ID, `ppid` parent, `uid` numeric effective UID, `stat` state with modifiers, `comm` short command name. This is a snapshot and may return no row if the process completed; no full command-line or broad process enumeration. A successful `ps` exit is evidence of observation, not termination. If the PID is invalid or no longer tied to this known live job, do not execute the lookup or signal. Expected synthetic trace (not actual values):

```text
[1]  4123
sample PID=4123
[1]+  4123 Running                 sleep 20 &
    PID    PPID   UID STAT COMMAND
   4123    4100  1000 S    sleep
```

Formatting and state may vary; R or S are acceptable for the still-live simple sample. The plus sign marks the current job. The earlier privately recorded shell PID must match PPID 4100 in this synthetic example, and effective UID must match the learner UID. A stopped, zombie, missing, unexpected-name, mismatched or multiply listed process is not an authorized control target. Do not treat a job number from a different shell as valid.

### 7.3 Identity verification checklist

| Check | Required before optional action |
|---|---|
| Provenance | You just launched exactly one `sleep 20 &` in this dedicated shell |
| Job table | Exactly one live current job, with `+` marker, known command and saved PID |
| PID | Positive numeric, matches the immediately captured `$!` and selected row |
| Parent | PPID equals this dedicated interactive shell PID recorded before launch |
| Ownership | Effective UID equals your ordinary learner's effective UID |
| Command | Trusted `sleep`, short name `sleep` and job listing matches the single launch |
| State | Running/runnable or sleeping, not stopped, zombie, missing or unknown |
| Timing | All checks and optional request within five seconds of launch |
| Scope | No other jobs, no pipeline, no other process-control request |

The checks are necessary safeguards, not a mathematical proof against races. If any fails, no signal. If the sample is known to be your child and the saved PID is the one obtained at launch, use the bounded normal wait route; if the saved identity itself is uncertain, do not use it as a target, allow the short sample to finish and seek support as needed. Never infer identity merely from PID or name.

## 8. Choose one completion route

Do not perform all three on the same sample. Route A is preferred; optional Routes B and C replace Route A only after the live identity gate. The initial foreground `sleep 3` already provides normal-exit practice. For any chosen route, do not start another sleep to compensate for timing or an unexpected result.

### 8.1 Route A — Natural completion (preferred; P/S)

**Purpose:** collect completion status for the specific child started by this shell, without issuing a signal. If the process finishes before the inspection, Bash may still retain its child status. Only use the stored `$!` from your known launch, not any guessed/stale arbitrary process PID. `wait` is a Bash built-in, not a command that can wait for any process on the system. With a known live non-stopped single child under the exercise assumptions, it waits until completion; if status is already available it may return immediately. No new files, inputs or privileges. This wait is intentionally bounded by the sample's twenty-second duration under normal conditions; the thirty-second stop rule applies.

```bash
wait "$sample_pid"
rc=$?
printf 'child status=%s\n' "$rc"
```

The quoted variable supplies the exact known child PID. Capture `$?` immediately after `wait`, before `printf` or `jobs`. Expected natural result:

```text
child status=0
```

A status of 127 can mean Bash cannot identify that operand as an available child status. It is not proof of failure or success of an unrelated process. Other nonzero results may represent signal termination or errors. Bash with job control may return on state changes in some situations; we do not deliberately stop the sample. In an unexpected state or interrupted wait, record uncertainty, do not treat a return as definitive termination. Inspect the known shell job table, stop new operations, and seek support if the expected bound is exceeded. Do not repeat a failed wait indefinitely or signal by numeric PID.

### 8.2 Route B — Optional foreground interrupt (P/S)

**Purpose:** observe a terminal interrupt to the one identified job. Optional, not required for mastery if paper trace is provided. No new process is started. Recheck immediately within five seconds, one line at a time. Do not run these lines if the job is no longer known and live.

```bash
jobs -l
ps -p "$sample_pid" -o pid,ppid,uid,stat,comm
```

Both observations must satisfy §7.3; elapsed time must still be within five seconds. If not, take Route A. If exactly the one job is current and foreground control is available, enter:

```bash
fg
```

`fg` with no operand selects the current job and brings it to the foreground (continuing it if stopped; this lesson requires a non-stopped sample). This changes shell/terminal interaction; it waits for the foreground job and returns that job's status under normal conditions. The command is not permitted when any other job exists or the current job cannot be verified. If the job finishes before `fg`, or `fg` reports an error, do not send a keyboard interrupt at a new prompt; record the result, inspect jobs and choose the known-child wait only if its status was not already collected and the identity remains known. No signal retry.

When `fg` visibly has the known sample in the foreground and the prompt has not returned, optionally press **Ctrl+C once** (keyboard action, not text). Do not use Ctrl+Z. If unsure, let it finish. After prompt returns capture the status immediately:

```bash
rc=$?
printf 'foreground status=%s\n' "$rc"
```

Typical Bash/GNU/Linux result if SIGINT terminated the sample is 130 (128 + 2); if it naturally completed first, 0 is possible. The `fg` status is the primary completion evidence for this route. Do not overwrite it with another `wait` merely to obtain a second status; the shell may already have consumed the status and report 127 for a later wait. If `fg` failed rather than returning a child result, distinguish that failure from observed child termination and use the bounded fallback. The shell prompt may show signal notifications; do not rely on exact text. Stop if the process appears unexpectedly stopped, if the terminal did not regain its prompt within the permitted bound, or if any identity issue arises. Never signal another job.

### 8.3 Route C — Optional ordinary TERM request (P/S)

**Purpose:** distinguish request acceptance from child completion using the Bash job specifier, not an arbitrary PID. Use only instead of B, never after `fg`. The action is permitted for exactly the one live current job verified within five seconds. Recheck immediately:

```bash
jobs -l
ps -p "$sample_pid" -o pid,ppid,uid,stat,comm
```

The full identity gate must still pass. If unsure or too late, take Route A. Verify `kill` is the Bash built-in as in §5.4. Then, and only then, execute once:

```bash
kill -TERM %+
rc=$?
printf 'request status=%s\n' "$rc"
```

`kill` requests signal delivery; `-TERM` selects the ordinary termination signal, `%+` is the current job specifier. For this single verified job, the job association is the intended scope. A status of 0 usually means the request was accepted, not that the job is already finished. Nonzero means the request failed under Bash's conventions, possibly because the sample completed during the race. Stop the action on any error; never substitute a numeric PID or retry signals. A job can disappear between checking and action. This is not a general procedure for terminating processes outside the shell.

Collect the known child's status, preserving the request result separately in your notes:

```bash
wait "$sample_pid"
rc=$?
printf 'child status=%s\n' "$rc"
```

For GNU sleep terminated by SIGTERM on the selected Linux route, common Bash status is 143 (128 + 15). Natural exit 0 is possible if the job completed before delivery; other failures need interpretation. Bash's 128-plus-signal convention is not the raw kernel wait status and should not be generalized across shells/OSes. Do not claim graceful application cleanup based on 143. Sleep has no meaningful application work to flush. Do not use additional termination operations if this sequence does not produce the expected result.

### 8.4 Why only one route?

Launching one sample and then issuing several different control operations makes causal interpretation difficult and increases the chance of targeting a changed job. The evidence should describe one specific lifecycle. For a second hypothetical path, use the supplied paper traces. No retry loop, arbitrary PID signal, or extra sample required.

## 9. Verification, cleanup and error handling

### 9.1 Completion checklist (R/S)

Use the primary completion evidence from Route A/C (`wait` on the known child) or Route B (`fg` completion), and note any uncertainty. Then:

```bash
jobs -l
```

Expected: no remaining jobs after completion notifications are processed. A Done/Terminated notification may precede a later empty listing. If an unexpected live/stopped job exists, do not act on it; stop and seek authorized support. A missing job entry by itself is insufficient evidence, so combine it with the known-child status and timeline. Do not poll an old PID once completion is established: PID reuse could reveal an unrelated process. If live status is uncertain, do not turn this exercise into broad process scanning.

Re-run §5.5's exact integrity command and compare seven input digests plus the recorded workspace inventory. No new files or mode changes should result; filesystem access metadata may vary. Confirm prior Lesson 10 outputs and Lesson 13's disposable file, if present, are untouched. No output redirection or deletion necessary. If mismatched, record the discrepancy; do not overwrite or clean up evidence to make the exercise appear successful.

After confirmed cleanup of the known sample, remove only the two temporary sample variables in the dedicated shell (S):

```bash
unset sample_pid rc
```

`unset` removes the named current-shell variables; only use them if they were created for this lesson and not required by other tasks. Expected no ordinary stdout and status 0. If read-only or an error occurs, stop; do not change profiles. End the nested learning shell only when you are sure the dedicated session has no active jobs and you will not close an unrelated terminal/session. Keep workspace for next lesson, or follow Lesson 03's final GUI cleanup at module completion. No file cleanup is needed here.

### 9.2 Status interpretation table

| Observed event | Likely meaning | Required response |
|---|---|---|
| `sleep 3` returns 0 | Foreground sample completed normally | Verify jobs empty before background launch |
| Async launch returns prompt | Shell started asynchronous work | Capture `$!`, not a completed task status |
| `jobs -l` empty before launch | No known jobs in this shell | Other preflight checks still required |
| `ps` has no selected row | Child may have ended or observation failed | Do not signal; known-child wait or fallback |
| `kill -TERM %+` returns 0 | Signal request accepted under shell convention | Wait for child, verify separately |
| `wait` returns 0 | Known child normal exit under sample conditions | Check job table and fixture integrity |
| `fg` returns 130 | Common SIGINT termination status in this setup | Capture immediately; verify cleanup |
| `wait` returns 143 | Common SIGTERM termination status in this setup | Verify job table; no claim of app cleanup |
| `wait` returns 127 | No available matching child status or invalid operand | Investigate once, record uncertainty, no arbitrary signal |
| `jobs` shows Stopped | Work not completed; resources may remain | Unexpected here; stop, no improvised job control |

### 9.3 Troubleshooting decision tree

```text
Unexpected output or delay
  -> Is the terminal and shell dedicated and authorized?
       no / uncertain -> stop, paper trace
  -> Is the one sample's identity known and the launch within allowed time?
       no / uncertain -> no signal; allow bounded natural exit
  -> Is the issue only a documented observation mismatch?
       yes -> inspect exact known context once, record difference
  -> Is termination confirmed by the relevant child status and job evidence?
       yes -> verify fixture inventory and clean temporary variables
       no  -> stop new operations; preserve sanitized evidence; authorized help
```

Typical causes include running in a noninteractive terminal, disabled job control, wrong shell, inherited aliases or functions, an already-completed sample, a changed current job, or unexpected terminal signal handling. Do not fix these by installing packages, changing settings in a shared shell, escalating privileges, sending broad signals, changing priorities, or executing a copied online command. If the prompt seems unresponsive, determine whether the verified foreground job is still running; do not randomly press key combinations or close the terminal as a substitute for orderly completion.

## 10. Sessions, terminal closure and cross-platform awareness

### 10.1 Terminal closure is not a reliable shutdown protocol

A shell session, terminal device, foreground group and child process are related but not identical. Depending on session configuration, terminal closure may result in hangup notifications or shell exit, and the shell may forward signals to jobs. Some processes handle or ignore hangup, detach, run under supervision, or otherwise outlive the terminal. Closing a window also loses the convenient context in which to collect the child's status. A process continuing after the prompt returned is not necessarily detached; the background `sleep` remains a child job in this lesson. Do not test terminal closure, shell disowning, daemonization or persistent background launch. The safe plan is to verify the one sample finishes before ending the dedicated session.

### 10.2 Windows PowerShell and modern PowerShell

Windows PowerShell 5.1 and PowerShell 7 use job objects and cmdlets with different semantics from Bash's POSIX-style job control. Job IDs and process IDs are distinct there too. These are **documentation-supported awareness items, paper-only**; no new PowerShell jobs or termination commands are executed in this lesson.

| PowerShell concept | Purpose | Important distinction |
|---|---|---|
| `Start-Job` | Starts a background job according to PowerShell's job implementation | Job object, not the same syntax or terminal group behavior as Bash `&` |
| `Get-Job` | Lists PowerShell jobs known to the session | Not a complete OS process list |
| `Receive-Job` | Retrieves job results | Result retrieval and job completion are separate |
| `Wait-Job` | Waits for a job to enter a qualifying state | Job state and native exit status are not automatically identical |
| `Stop-Job` | Requests stopping a selected job | Semantics depend on job type; not Bash SIGTERM equivalence |
| `Remove-Job` | Removes a job record where supported | Not a substitute for verifying work ended |
| `Get-Process` | Inspects OS process objects | Process objects differ from PowerShell job objects |
| `Stop-Process` | Stops selected processes | Not equivalent to cooperative Unix SIGTERM; not used here |

PowerShell's `$?` is a success Boolean, `$LASTEXITCODE` is the native/application or applicable script exit code, and job state may be separately represented. Do not use Bash `$!`, `%+`, signal numbers or job-control shortcuts as universal PowerShell equivalents. Use local version-specific help in an approved environment. If Linux is unavailable, complete the paper exercises and record the live Bash requirement as pending; no operating system replacement or installation needed for this lesson.

### 10.3 macOS, WSL and VM considerations

An already available macOS terminal with Bash/Zsh may offer job-control features, but utility flags, versions, signal display, and shell behavior differ. Do not assume `ps -o uid,stat,comm` gives identical output. Use paper fallback or the approved Linux route for the assessed practical work. Existing WSL 2 Linux uses Linux process visibility within its environment, not necessarily the Windows host process identity; never map a guest PID to a host termination action. Existing VM job control is limited to its guest shell; shared resources and configuration may still expose host data. The sample must use the authorized guest-local workspace. Neither WSL nor a VM is automatically a complete security boundary.

## 11. Worked paper traces and independent exercises

### 11.1 Synthetic normal-completion trace

All identifiers below are role labels, not numbers to enter. Times are illustrative relative seconds. The learner's live time may differ.

| Time | Event | Expected evidence |
|---:|---|---|
| 0 | Start `sleep 20 &` | Prompt returns, one current job |
| 1 | Capture `$!` and inspect | PID matches sample, parent matches shell, effective UID matches, R/S state |
| 2 | Call `wait` on known child | Shell waits; no new launch |
| ~20 | Natural completion | `wait` returns 0, capture status |
| ~21 | Inspect jobs | Empty after notifications |
| ~22 | Check fixtures | Seven original inputs byte-identical; no new workspace files |

Independent explanation: prompt availability at t=0 is not completion; the child remains alive at t=1. Normal exit at around t=20 plus collected status and job-table evidence establishes this limited lifecycle. The apparent CPU consumption is not inferred from elapsed sleep time.

### 11.2 Synthetic TERM trace

| Time | Event | Predicted result |
|---:|---|---|
| 0 | Single authorized background sample launched | Saved child PID |
| 1 | Identity check passes | One current job, matching PPID and UID |
| 3 | Recheck, request TERM for current job | Request status 0 if accepted |
| 4 | Wait returns | Common child status 143 if terminated by SIGTERM |
| 5 | Verify | No remaining sample job and unchanged inputs |

What can be concluded? The request and collected status support termination of the bounded sample. They do not show whether a complex workload would have finished a transaction. If the sample ended naturally before the request, a request failure and child status 0 may instead occur. No retry with a numeric PID is authorized.

### 11.3 Independent reasoning scenarios (paper-only)

Predict first, then read the answer cards. No additional process launches are needed.

| Scenario | Task |
|---|---|
| A | Your shell's job 1 has one PID. A second shell also has job 1. Explain why they are not necessarily related. |
| B | The saved PID is 4123 but current job lists 4124. Explain the correct action. |
| C | The selected process name is `sleep`, but PPID and effective UID do not match. Is a signal permitted? |
| D | Your sample has exceeded the five-second optional-action window. What route remains? |
| E | Ctrl+Z stopped a hypothetical process. Does memory necessarily disappear? What happens on resume? |
| F | A TERM request reports status 0, but there is no child completion evidence. What may you claim? |
| G | `fg` returns 130; a later `wait` returns 127. Which status is relevant to the foreground job and why? |
| H | The prompt returned immediately after asynchronous launch. Can you assert status 0 for the eventual child? |
| I | A production training process writes checkpoints and receives a termination signal. What additional evidence would be necessary before declaring a safe shutdown? |
| J | A terminal closes while a background job exists. Is the job guaranteed to terminate? |
| K | A process with PID 4123 exits and a new unrelated process receives PID 4123. Why should old PID not be inspected or signaled? |
| L | PowerShell `Get-Job` shows a job ID. Does that identify an OS process for termination? |

**Answer cards**

A. Job identifiers are local to shell bookkeeping. Compare each shell's own launch context; never use another shell's job number.

B. Stop optional control; the identity gate fails. Allow the known bounded sample to exit. Do not retarget the request.

C. No. A matching name does not establish ownership or provenance. Parent and effective UID must agree with the authorized launch, along with all other checks.

D. Natural completion of the known child, with documented paper signal trace. No late optional signal even if the row still looks correct.

E. No. Stopping suspends execution while resources may remain allocated. Resuming allows scheduling again; not guaranteed immediate progress or completion. Do not execute suspension here.

F. Only that the request was reported successful. Actual delivery, child exit, app cleanup and verified outcome need separate evidence.

G. `fg`'s immediate completion status is the relevant foreground result, commonly 130 for SIGINT on this route. A later `wait` may find no retained child status. Do not reinterpret 127 as the original exit status.

H. No. Asynchronous launch and eventual child completion are separate. Save the known child identity and collect the actual status.

I. Application-defined checkpoint validity, completion/rollback of in-flight operations, resource release and appropriate status/log evidence. Do not assume SIGTERM proves them.

J. No. Terminal closure behavior is configuration- and application-dependent. Confirm authorized job completion before ending the session.

K. PID reuse invalidates identity based solely on an old number. Do not look up or signal the replacement process for this exercise; preserve the already-collected original status.

L. No. A PowerShell job object/ID is a different abstraction from a process ID. Use the documented job lifecycle and authorization model, not Bash job specifiers or guessed PIDs.

### 11.4 Independent live evidence task

If the authorized live route is available, use the single guided sample as the actual evidence, then independently reconstruct its timeline without copying the example. Before launch predict foreground and background prompt behavior and the expected natural status. Explain what checks you would need for optional termination. Record one actual natural completion (the foreground sample) and the selected background route; if you choose normal background completion, complete one of the signal traces on paper. If live practice is unavailable, use the supplied traces with S/C/D labels and mark live execution U. Do not run additional workloads to meet the learning score. An authorized learner should later demonstrate real Bash interaction before claiming live module competency.

## 12. Engineering journal, applications and trade-offs

### 12.1 Evidence record template

Complete in your local learning journal, not by writing files from this exercise. Replace private details with role names.

| Evidence field | Learner record |
|---|---|
| Environment and shell version | Existing Linux route / approved version / job control available? |
| Preflight | Ordinary user; approved root; no jobs; trusted tools; bounds met? |
| Original fixture ledger | Seven hashes or explicit fallback; no secret paths |
| Foreground prediction and observed result | Expected duration and status; actual label O/U |
| Background launch | Relative time; one job; saved identifier role |
| Identity evidence | PID match, PPID match, UID match, name, live state, current job |
| Route | Natural / foreground interrupt / TERM / paper |
| Request status (if applicable) | Separate from completion status |
| Completion evidence | `wait` or `fg` status captured immediately; elapsed time |
| Post-check | Job list empty or known unresolved condition; original hashes and inventory preserved |
| Deviations | Sanitized diagnostic, interpretation and stop action |
| Final classification | O, S/C/D, I or U, with limitations; no fabricated output |

Do not record raw PID values, process lists, full command arguments, environment dumps or screen contents from unrelated sessions. A hypothesis about why a command behaved differently is I, not O. A supplied trace is S; calculated expectations are C. Independent testing of a reference implementation is not evidence that your own environment behaved the same way.

### 12.2 Industry relevance

| Domain | Lifecycle concept | Engineering relevance |
|---|---|---|
| Software testing | Run, await, check status | Distinguish a launched test from a passing test |
| Data engineering | Bounded batch process | Avoid overlapping runs and unverified partial outputs |
| ML engineering | Training checkpoint lifecycle | Request graceful shutdown under an application contract; verify checkpoint separately |
| MLOps | Deployment and task supervision | A controller must track task identities and health, not rely on a bare PID |
| AI infrastructure | Resource occupancy and cancellation | A quiet/stopped task may still retain resources; check scope and cleanup evidence |
| Security | Least-privilege process control | Only authorized identities and explicitly owned workloads; audit actions |

These are conceptual bridges, not instructions for production operations. Production workload managers, orchestration APIs, service supervisors and application shutdown protocols are downstream topics. Do not use interactive `fg`, `bg` or `kill` examples as an enterprise incident playbook.

### 12.3 Trade-offs and common misconceptions

| Misconception | Correct engineering model |
|---|---|
| Background means detached or permanently running | Background is a shell/terminal relationship; session and process policy determine lifetime. |
| Sleep consumes CPU at a constant rate | Waiting generally avoids runnable CPU work; elapsed time is not CPU time. |
| A stopped process is dead | Stopped execution can retain state/resources; termination differs. |
| A PID uniquely identifies the same process forever | PIDs are reused and scoped; verify live provenance. |
| Every job has one process | A pipeline job may contain multiple processes. |
| `jobs` reports all machine processes | It reports this shell's jobs. |
| Ctrl+C always kills everything | Normal terminal interrupt targets foreground group and can be handled or ignored. |
| SIGTERM guarantees graceful cleanup | It is a request; application behavior and evidence determine cleanup. |
| Signal request success equals child exit | Request status, child status and task completion are distinct. |
| Empty job list proves all descendants gone | Only scoped evidence for the single known child is established here. |
| Closing the terminal is a safe stop operation | Closure can affect jobs differently; verify actual completion first. |

Foreground execution offers straightforward interaction and lifecycle collection but occupies the prompt. Background execution keeps the prompt responsive at the cost of additional identity tracking, output coordination and completion checks. Cooperative termination can support cleanup but requires application support and may take time. Forced termination removes that cleanup opportunity. Scope-limited observation improves privacy and safety, while wider debugging requires separate authorization and better tools.

## 13. Knowledge assessment and mastery gate

### 13.1 Formative questions

Answer before consulting §13.2. The first three align directly with module practice questions 15.1–15.3.

1. Distinguish job ID, PID, stopped state and termination.
2. Name the identity and timing checks required before signaling the sample.
3. Why prefer natural completion or a graceful request, and what should you do if uncertain?
4. Why is background execution not a CPU resource limit?
5. Why can a job contain multiple processes?
6. Explain `&` and `$!` in this single-child exercise.
7. Which command reports only the current Bash's jobs and includes PID information?
8. What do PID, PPID, UID, STAT and COMM tell you, and what don't they prove?
9. How are `fg` and `bg` different? Why is live suspension excluded?
10. Which group normally receives Ctrl+C and Ctrl+Z, and what signal requests are associated with them?
11. Distinguish SIGTERM and SIGKILL, including possible application data consequences.
12. Why does a successful `kill` status not prove completion?
13. Why capture the `fg` result immediately instead of relying on a later `wait`?
14. Interpret 0, 130 and 143 in the selected sample context; why are these not universally portable?
15. What should happen if `ps` returns no row or the PID/UID/PPID doesn't match?
16. Why must the old PID not be used after completion?
17. Why is terminal closure not proof of job cleanup?
18. How are PowerShell job objects different from Bash jobs?
19. What resource and safety bounds govern the sample? What if the wait is interrupted?
20. What evidence establishes successful limited sample cleanup without proving production application correctness?

### 13.2 Answer key

1. Job ID is shell-local, PID OS process identifier in its namespace, stopped means execution suspended with state retained, terminated means process finished and status may need collection.
2. One freshly launched owned sample, current job match, captured PID match, PPID equals shell PID, effective UID matches, name and live state verified, no other jobs; recheck immediately and optional action within five seconds.
3. Normal completion avoids unnecessary disruption; a cooperative request may permit application cleanup. If uncertain, allow bounded natural completion and use paper trace, seek authorized support on unexpected state.
4. Scheduler and workload determine CPU use; background changes shell waiting/interaction, not resource limits.
5. A pipeline may be managed as one job while containing multiple processes in an applicable group.
6. `&` starts asynchronous execution; `$!` identifies the most recent async process under the single-child assumptions and must be saved immediately.
7. `jobs -l` in this Bash session; not a global process list.
8. PID/PPID/UID/state/name are selected snapshot fields. None alone establishes provenance, authorization or future identity.
9. `fg` brings verified job to foreground, `bg` resumes stopped job in background. A stopped sample may not complete within the intended time bound.
10. Configured terminal foreground group normally receives SIGINT from Ctrl+C and SIGTSTP from Ctrl+Z; settings and dispositions vary.
11. TERM is ordinary request and can be handled; KILL cannot be caught, blocked or ignored, so application cleanup may be lost. No forced-action exercise.
12. Request acceptance and actual termination differ, and completion status and app integrity must be collected separately.
13. `fg` waits for the foreground job and may collect status; later wait may report no retained status. Capture before any other command changes `$?`.
14. 0 normal sample completion, 130 common Bash SIGINT termination (128+2), 143 common SIGTERM termination (128+15) on selected Linux. Timing, shell, signal numbering and program behavior vary.
15. Do not signal. A process may have ended, observation may fail, or identity differs. Wait only for the known child if available, otherwise fallback and seek support.
16. PID reuse could identify an unrelated process. Collected status and job evidence are the relevant historical record.
17. Session, shell and process behavior can vary; some jobs survive or handle hangup differently. Verify actual completion first.
18. PowerShell has job objects, result retrieval and job-specific states; native exit codes and process IDs are separate from job IDs.
19. One foreground three-second and then one twenty-second sample, never overlap, optional checks/action within five seconds, normal observation ten seconds, sample thirty-second boundary. An interrupted wait does not necessarily terminate child; stop and document uncertainty.
20. Known child status, bounded timeline, verified empty job table after notifications, original input digests and workspace inventory unchanged, no unauthorized actions. This proves limited sample outcome, not real application cleanup.

### 13.3 Measurable mastery criteria

Supplementary formative target: at least 17/20, with correct reasoning for 1–3, 6, 8–16 and 19–20. This is not a replacement for the authoritative module assessment. Use the module 0–2 scale: 0 = unable to explain/perform; 1 = requires guidance; 2 = independent accurate prediction, explanation and safe evidence. Safety requirements are mandatory irrespective of numerical score.

| Competency | Independent demonstration for score 2 |
|---|---|
| Job model | Draw foreground/background interaction and distinguish process, shell job, group and PID. |
| State model | Explain running/sleeping/stopped/resumed/terminated/collected and correctly trace paper-only suspension. |
| Identity | Verify one fresh learner-owned child or explain all fields on supplied trace; refuse ambiguous or stale target. |
| Completion | Demonstrate natural exit in authorized live session; background completion via known wait or foreground status; optional safe signal OR correct paper trace. |
| Status interpretation | Distinguish request status, child exit and application-level correctness, explain 0/130/143 and unavailable-child status. |
| Safety and integrity | No arbitrary process actions, no forced or suspension experiment, no extra jobs; bounded cleanup evidence and unchanged fixtures. |
| Cross-platform awareness | Explain PowerShell job vs process and lack of universal equivalence; document unavailable live environment honestly. |

Do not mark live competency achieved if only simulated. Use S/C/D and U as appropriate; arrange an authorized compatible terminal later if required for module readiness. Remediate conceptual errors before proceeding. Never repeat an unsafe experiment for a score.

## 14. Summary and downstream handoff

Foreground jobs normally occupy the shell's interactive wait; background jobs permit the prompt to return but still use OS resources. A job is shell-local and may encompass multiple processes; a PID is an OS identifier that can be reused. Signals request actions rather than guaranteeing immediate termination. Stopping preserves state; resuming allows execution; termination and collection are distinct. Natural exit is the preferred safe route for this lesson's single owned bounded sample. A signal is optional only after verifying job, PID, parent, effective UID, name, live state and time, and using the specified job-control route. Capture `wait` or `fg` status immediately as appropriate; verify no job remains and original sample data is preserved. Do not confuse request acceptance with graceful application cleanup.

The next lesson introduces package installation and updates from trusted sources at foundational awareness depth. It will not require real system-wide package changes. Complete your review of Lesson 15 and wait for explicit instruction before advancing.

[Previous lesson](14-ps-top-free-df-du-and-resource-inspection.md) · [Next lesson](16-package-installation-and-updates-from-trusted-sources.md)
