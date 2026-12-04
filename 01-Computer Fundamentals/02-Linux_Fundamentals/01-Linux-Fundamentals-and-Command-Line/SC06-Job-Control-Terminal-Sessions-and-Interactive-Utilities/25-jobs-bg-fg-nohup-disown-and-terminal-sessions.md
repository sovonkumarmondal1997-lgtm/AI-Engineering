# 25 — Jobs, bg, fg, nohup, disown, and Terminal Sessions

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `01-Linux-Fundamentals-and-Command-Line/`  
**Subcategory:** `SC06-Job-Control-Terminal-Sessions-and-Interactive-Utilities/`

## 1. Purpose and learning objectives

Imagine running a small dataset-validation task from a Linux terminal. You need your prompt back while it works, may need to interrupt it, and must know whether the output is complete. Starting a process, controlling its terminal access and establishing its eventual success are separate problems.

By the end of this lesson, you should be able to:

- Distinguish a process, shell job, process group, session and controlling terminal.
- Predict foreground and background execution, including `&`, terminal input and keyboard-generated signals.
- Inspect and select only verified jobs using `jobs`, job numbers and process IDs.
- Suspend a short owned process, resume it with `bg`, return it to the foreground with `fg`, and collect its status with `wait`.
- Explain `nohup`, its stream behavior and the need for a separate background operator.
- Distinguish `disown -h` from `disown` and explain why neither is a supervisor.
- Verify completion, manage synthetic logs, handle failure and clean up without affecting other workloads.
- Choose appropriate mechanisms for interactive work, connection loss and durable production execution.

This lesson teaches foundational local Bash job control. It does not configure SSH, services, scheduling, signal handlers, containers, multiplexer servers or cluster workloads.

## 2. Prerequisites and study method

| Earlier lesson | Knowledge reused |
|---|---|
| [02 — Lab admission](../SC01-Linux-Architecture-Environment-and-Command-Basics/02-linux-lab-setup-ubuntu-vm-wsl-and-safe-sandbox.md) | Approved Linux lab and safety boundaries. |
| [03 — Terminal, shell and TTY](../SC01-Linux-Architecture-Environment-and-Command-Basics/03-terminal-shell-console-and-tty.md) | Terminal and shell relationship. |
| [04 — Command syntax and status](../SC01-Linux-Architecture-Environment-and-Command-Basics/04-command-syntax-options-arguments-and-exit-status.md) | Immediate status capture. |
| [09 — Private workspace](../SC02-Filesystem-Navigation-and-Safe-File-Operations/09-mkdir-rmdir-touch-and-mktemp.md) | Fresh fixture and cleanup. |
| [16 — Streams and descriptors](../SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/16-stdin-stdout-stderr-and-file-descriptors.md) | Inherited input and output. |
| [17 — Redirection](../SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/17-redirection-append-here-documents-and-here-strings.md) | File destinations and left-to-right ordering. |
| [18 — Pipes](../SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/18-pipes-tee-and-command-composition.md) | One pipeline, multiple processes. |
| [19 — Exit status and chaining](../SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/19-exit-status-and-command-chaining-and-or-semicolon.md) | Status-based decisions. |
| [20 — Environment](../SC05-Shell-Environment-Configuration-and-Productivity/20-shell-variables-export-env-printenv-and-unset.md) | Child process inheritance. |
| [22 — Startup files](../SC05-Shell-Environment-Configuration-and-Productivity/22-bash-startup-files-profile-bashrc-and-login-shells.md) | Clean interactive Bash. |

Reuse Stage 0 process and scheduling concepts. Consult the Stage 1 overview admission, reference and safe-command policies. Predict each job's state, terminal ownership, output destination and status before acting. The results here are **documented expected** or explicitly illustrative, not observations from your own lab. Record actual local evidence separately.

## 3. Mental model: shell jobs and terminal ownership

### 3.1 What is a job?

A process is a running program instance with a PID. Bash organizes the processes of a command or pipeline into a job, identified in its own job table. With job control enabled, the kernel groups the processes under a process group ID (PGID). A session contains process groups and may have a controlling terminal. These are distinct from a graphical terminal window, a login shell and an SSH connection.

```text
Terminal emulator / PTY client
             |
      controlling terminal
             |
      session (SID)
      +------------------------------+
      | Bash group (PGID A)          |
      | job 1: sleep (PGID B)        |
      | job 2: producer | consumer   |
      |        (both PGID C)          |
      +------------------------------+
       terminal foreground PGID = A
       while Bash is reading commands
```

During foreground execution, Bash normally gives the terminal to the selected job's group and waits. When the job finishes or stops, Bash regains the terminal. Background groups can run concurrently with the shell, but do not own terminal input. The kernel's scheduler decides CPU time; backgrounding does not inherently change process priority, CPU quota or memory usage. A stopped process retains resources but is not executing ordinary instructions until continued.

| Identifier | Meaning | Important limitation |
|---|---|---|
| `%1` | Job number 1 in this Bash instance | Can be reused; not a system-wide PID. |
| `$$` | Bash PID in the ordinary interactive shell | Not necessarily the current subshell PID. |
| `$!` | PID associated with the most recently backgrounded job (last process of an asynchronous pipeline) | Save immediately; subsequent backgrounding can replace it. |
| PID | Individual process identifier | Can be recycled after termination. |
| PGID | Process group identifier | A pipeline can share a group across several PIDs. |
| SID | Session identifier | A session is not necessarily a live network connection. |
| TPGID | Foreground process group of the process's controlling terminal | Changes as terminal control is transferred. |

A job number is local to the shell that launched it. A newly opened shell does not reconstruct another shell's job table. `jobs` is not a full process inventory. Use `ps` only to inspect the exact owned process in these exercises; system-wide process management belongs to later modules.

### 3.2 State transitions and terminal signals

```text
start normally -> running foreground -> completion -> status
                       | Ctrl-Z (SIGTSTP)
                       v
                    stopped ---- bg ----> running background
                       |                         |
                       +------ fg ---------------+
                                  |
                            running foreground
                                  | Ctrl-C (SIGINT), or natural finish
                                  v
                                completion
```

| Action / event | Normal effect in interactive Bash with job control |
|---|---|
| `command &` | Start asynchronous execution; shell can accept another command. |
| Ctrl-Z | Terminal driver typically sends SIGTSTP to foreground process group; default action stops it. |
| `bg %N` | Continue a stopped verified job in the background. |
| `fg %N` | Put selected job in foreground; continue it if stopped and wait for its state change. |
| Ctrl-C | Terminal driver typically sends SIGINT to foreground process group. Default action terminates; programs can handle or ignore it. |
| SIGTTIN | A background group attempting terminal input normally stops. |
| SIGTTOU | Background terminal output may stop the group if terminal `TOSTOP` is enabled; ordinary output is usually allowed. |
| SIGTERM | Request termination; a program may handle or ignore it. |
| SIGHUP | Hangup signal; default action generally terminates, but programs can ignore or handle it. |

Ctrl-Z is not Ctrl-C. Suspension does not finish a job, free all memory or produce a successful result. A stopped `sleep` can remain stopped indefinitely even after its requested duration has elapsed; always resume or finish the exact owned job. Do not leave stopped tasks behind. Ctrl-C at a shell prompt is not a mechanism to terminate arbitrary background jobs. Terminal settings and signal dispositions can change the behavior above.

## 4. Core job-control operations

| Syntax | Meaning | Use and guardrail |
|---|---|---|
| `sleep 2 &` | Launch a short background job | Observe launch separately from completion. |
| `jobs` / `jobs -l` | List jobs / include PIDs | Check command, state and identity before selecting. |
| `jobs -r` / `jobs -s` | Show running / stopped jobs | A blank list is not proof that no other process exists. |
| `bg %1` / `fg %1` | Resume or foreground job 1 | Only if just verified in this shell. Numbers vary. |
| `wait "$pid"` | Wait for known child PID and obtain status | Use a saved `$!` from the same shell. |
| `wait -f %1` | Bash: wait for termination rather than an intermediate state change | Resume stopped jobs first; do not wait indefinitely. |
| `kill -TERM %1` | Bash builtin: request termination of selected job group | Only verified short owned test job; no broad selectors. |
| `help jobs` / `help wait` | Inspect installed Bash semantics | Also inspect `help bg`, `help fg`, `help disown`. |

`%+` and `%-` identify current and previous jobs; they can change as tasks start and stop. Prefer explicit inspected job numbers. Never copy a PID from example output or use `kill` on an unverified PID. Do not use `killall`, `pkill`, negative PID targets, `kill 0`, force signals or wildcard cleanup in this lesson.

### 4.1 Completion and status

A successful asynchronous launch (`&` list status normally 0) does not establish success of the program. Save the PID and wait in the launching shell. `wait` without operands normally returns zero after waiting for running background jobs; it does not provide each individual result. A job specification waits for the whole pipeline; waiting on an individual PID is not an all-stage success check. A pipeline's status can mask earlier failures (lesson 18).

With job control enabled, ordinary `wait` may return when a job stops. `wait -f` waits for termination; it cannot make a stopped job resume. Capture `$?` before printing anything. A status of 127 from `wait` can indicate an unknown or unavailable child, not proof of completion. Bash uses `128 + signal_number` for signal termination; on typical Linux SIGINT=2 and SIGTERM=15, giving 130 and 143. Other values and signal handling may differ. A program can also explicitly return those numeric codes; a number alone does not prove the cause.

## 5. Hangup handling and durable execution

### 5.1 `nohup`

`nohup` invokes a command with SIGHUP ignored. The ignored disposition normally survives execution of the program, unless the program changes it. It does not background the command, change the process group/session, restart a crashed job, checkpoint training or guarantee survival of terminal closure, logout, service limits or shutdown.

GNU `nohup` may redirect terminal-connected input to an unreadable file and append terminal-connected output to `nohup.out` (then `$HOME/nohup.out` if needed); terminal-connected stderr is redirected appropriately. These defaults can be surprising and can fail. Choose explicit destinations instead: `< /dev/null > logs/result.txt 2>&1` when no input is needed and combined logs are appropriate. Separate result data and diagnostics when machine consumption requires it. Use only new lab paths, and guard against overwrite. `nohup` itself may return 125 on internal failure (GNU default), 126 for a found but non-invokable command, 127 for a missing command, or the command's status otherwise; POSIX-related modes may differ. Verify installed help.

### 5.2 `disown`

| Form | Bash job table | Hangup implication |
|---|---|---|
| `disown -h "$pid"` | Retains selected job | Marks job so Bash will not forward SIGHUP to it under its hangup handling. |
| `disown "$pid"` | Removes selected job | No longer a tracked job to which Bash forwards SIGHUP. |

Neither operation sets the process's own SIGHUP disposition, closes inherited descriptors, moves it to a new session or ensures continued execution. After plain `disown`, job-number control is lost; availability of a saved status through `wait` is not a durable contract. Use a bounded task and explicit completion evidence. Prefer retaining the job when you need its status. Never disown a stopped job in this lesson.

### 5.3 What happens on disconnection?

A connection loss may close a PTY, affect its controlling session, and lead to a hangup signal. An interactive Bash receiving SIGHUP normally exits and forwards the signal to its jobs; stopped jobs may be continued so they can receive it. Normal `exit` is not identical to a hangup; `huponexit` affects interactive login-shell exit. Terminal-dependent reads/writes may fail even if a process ignores SIGHUP. Session managers or resource policies may terminate remaining processes independently.

| Need | Suitable mechanism | Failure boundary |
|---|---|---|
| Prompt back during a short local command | `&`, `jobs`, `wait` | Launching shell's tracking and terminal/session lifetime. |
| Pause and resume local interactive work | `bg`, `fg` | Process group and controlling terminal. |
| Bounded unattended command with logs | Explicit streams, `nohup ... &` when appropriate | Hangup resistance only; not durable scheduling. |
| Preserve interactive workspace across client detach | Screen/tmux (next lesson) | Multiplexer server and host must remain alive. |
| Production batch training, inference or scheduled service | Approved job scheduler/service manager with monitoring, retries, resource policy and checkpointing | Explicit operational recovery contract; separate curriculum. |

Do not intentionally drop a real SSH connection, power off a host, or leave processes detached to prove these properties. The exercises verify local behavior, not remote survival.

## 6. Laboratory admission and standard fixture

Use an approved Linux guest or native lab, a real interactive terminal with job control, and an ordinary user. Avoid root, host shares, remote production systems, and IDE consoles without a controlling TTY. Verify `id -u` is not 0 and `$HOME` is the authorized Linux home, not a symlink or shared host directory. Inspect `command -v bash sleep nohup ps cat`; if unavailable, use a documented trace and mark the relevant live gate pending. Never install packages as part of this lesson. Verify installed `bash --version`, `nohup --version`, `ps --version` and `help wait`.

Start a fresh private fixture for **each** experiment. In the admitted parent shell:

```bash
umask 077
lab=$(mktemp -d -- "$HOME/linux-cli.XXXXXXXX") && cd -- "$lab" && pwd -P
```

Only after success, verify the displayed path equals the new authorized directory. Initialize the standard inputs:

```bash
mkdir -- input output logs
printf 'alpha\nbeta\ngamma\n' > input/sample.txt
printf 'one\n' > 'input/with space.txt'
printf 'hidden\n' > input/.hidden
printf 'dash\n' > input/-note.txt
```

Check every result. Launch a disposable interactive Bash from that directory; the minimal environment omits existing user startup hooks and personal history. `PATH` below assumes verified standard Linux directories; do not use it if the tools are elsewhere without adapting and verifying the paths first.

```bash
env -i HOME="$HOME" PATH=/usr/bin:/bin LC_ALL=C TERM="${TERM:-dumb}" HISTFILE=/dev/null INPUTRC=/dev/null PS1='job-lab$ ' /bin/bash --noprofile --norc -i
```

Inside the new shell:

```bash
set +o history
set -m
umask 077
pwd -P
test -t 0 && test -t 1 && printf 'terminal-ready\n'
jobs -l
```

Confirm the path is the fixture, `terminal-ready` appears, job list is empty, and the shell shows no job-control warnings. Stop if any check fails. No personal profiles or history are needed. This is a controlled convention, not a sandbox for hostile code. Run one code line at a time unless explicitly joined; keyboard actions are performed physically, not typed as shell commands. No more than two concurrent synthetic processes per experiment (plus the lab shell and inspection commands). Foreground tasks last at most 20 seconds when running. Allow a fresh attempt if a short task finishes before you inspect it. If interrupted during setup, finish only the verified own job before cleanup. Never proceed while a job is stopped or its ownership is uncertain.

## 7. Guided experiments

### Experiment 1 — Roadmap suspend, resume, foreground and interrupt

Enter the following in a clean lab shell:

```bash
sleep 20
```

While running, press Ctrl-Z promptly. Verify the prompt returns. Run:

```bash
jobs -l
```

Expected (illustrative): `[1]+ 12345 Stopped sleep 20`. PID and job number vary. Only if the listed job is the single owned `sleep 20` and has number 1, run the next line; otherwise substitute the verified number. If it already completed, start a new fixture and retry.

```bash
bg %1
```

Inspect with `jobs -l` again. Expect Running, not Stopped. Promptly enter:

```bash
fg %1
```

Press Ctrl-C while the task is in the foreground (or let it finish naturally). Immediately enter:

```bash
rc=$?
printf 'foreground-status=%s\n' "$rc"
jobs -l
```

Expected: 130 for SIGINT termination of this sleep, or 0 if it naturally completed. No remaining active job. Observe the state changes; never treat the stopped state as success. If it is still stopped, identify and foreground it, then allow completion or interrupt.

### Experiment 2 — Background launch and wait

```bash
sleep 2 &
pid=$!
jobs -l
wait "$pid"
rc=$?
printf 'background-status=%s\n' "$rc"
jobs -l
```

Expected: launch notification with a PID, possibly Running during inspection (timing-dependent), final status 0. No active jobs remain. The prompt became available while the command ran. `wait` joins the tracked child, not a process launched in a different shell.

### Experiment 3 — Pipeline process groups

```bash
sleep 3 | cat &
pid=$!
jobs -l
ps -o pid,ppid,pgid,sid,tpgid,stat,comm -p "$$,$pid"
wait "$pid"
rc=$?
printf 'pipeline-status=%s\n' "$rc"
jobs -l
```

Expected: a single job with two processes, `$!` identifying `cat`. While active, the shell and `cat` have a common SID but distinct PGIDs; the terminal foreground PGID during `ps` need not be Bash's PGID because `ps` is a foreground command. Job listing may span lines. `sleep` produces no data; `cat` exits after EOF. Status 0 is for the saved PID, not proof all pipeline stages succeeded. If the short-lived process exits before inspection, record the timing and retry once in a new fixture. Never infer the group from PID magnitude.

### Experiment 4 — A successful launch can fail later

```bash
bash --noprofile --norc -c 'exit 7' &
launch=$? pid=$!
wait "$pid"
rc=$?
printf 'launch=%s result=%s\n' "$launch" "$rc"
jobs -l
```

Expected: `launch=0 result=7`. The two assignments capture the prior launch status and PID together. The child intentionally exits 7; no data output is created. A successful launch is not a successful computation.

### Experiment 5 — Roadmap nohup example

Use a new fixture; confirm `logs/nohup.txt` does not exist. This preserves the roadmap's explicit output redirection. GNU nohup may add a message concerning terminal input to the log.

```bash
nohup sleep 2 > logs/nohup.txt 2>&1 &
pid=$!
wait "$pid"
rc=$?
printf 'nohup-status=%s\n' "$rc"
cat -- logs/nohup.txt
jobs -l
```

Expected: status 0 and log file present; no program output from `sleep`. A GNU nohup diagnostic about ignoring input is possible. This verifies launch and completion, not survival of an actual disconnect. For no-input jobs, explicit `< /dev/null` avoids the automatic input redirection behavior.

### Experiment 6 — Nohup does not imply backgrounding

Confirm `logs/foreground.txt` is absent.

```bash
nohup bash --noprofile --norc -c 'printf "start\n"; sleep 1; printf "finish\n"' < /dev/null > logs/foreground.txt 2>&1
rc=$?
printf 'foreground-nohup=%s\n' "$rc"
cat -- logs/foreground.txt
jobs -l
```

Expected: shell returns after about one second; status 0; log contains `start` and `finish` on separate lines. No background job was launched. The elapsed time is illustrative, not a benchmark or timeout guarantee.

### Experiment 7 — Controlled termination of an owned background job

```bash
sleep 20 &
pid=$!
jobs -l
```

Only if the single running job is the exact just-launched `sleep 20`, with job number 1, enter the next block promptly. Use the inspected number if different. If the job has finished, do not signal any PID; retry in a new lab.

```bash
kill -TERM %1
wait "$pid"
rc=$?
printf 'terminated-status=%s\n' "$rc"
jobs -l
```

Expected: successful termination request and `terminated-status=143` under the stated Linux defaults; no running or stopped job. If the request fails, inspect rather than escalating. If it finishes naturally first, status may differ. `kill` success means the request was accepted, not that the job has already stopped; `wait` provides termination evidence for this child.

### Experiment 8 — Mark a job without removing it

```bash
help disown
sleep 3 &
pid=$!
jobs -l
```

Verify the single owned job is running and the PID matches `$pid`. Before it finishes:

```bash
disown -h "$pid"
mark=$?
jobs -l
wait "$pid"
rc=$?
printf 'mark=%s result=%s\n' "$mark" "$rc"
jobs -l
```

Expected: mark=0, job remains listed while running, result=0, no job left after wait. The marking itself is not displayed as a distinct state by `jobs`. This verifies retention and completion, not actual hangup forwarding.

### Experiment 9 — Remove job-table tracking of a bounded job

Confirm `output/disowned.txt` is absent. The child delays briefly and writes only its own marker. Do not close the shell.

```bash
bash --noprofile --norc -c 'sleep 3; printf "finished\n" > output/disowned.txt' < /dev/null &
pid=$!
jobs -l
```

Only while the exact owned running child is listed, enter:

```bash
disown "$pid"
rc=$?
printf 'disown-status=%s\n' "$rc"
jobs -l
sleep 4
cat -- output/disowned.txt
ps -o pid,stat,comm -p "$pid"
ps_rc=$?
printf 'ps-status=%s\n' "$ps_rc"
```

Expected: disown-status=0, empty job list even before the child finishes; marker `finished`; typically `ps` displays only headers and returns 1 after that child has exited and been reaped. The delay is not a general synchronization primitive. If a process still appears, do not signal a potentially recycled PID; inspect in the lab and allow the bounded workload to settle. If completion cannot be verified, stop and use the authorized disposable environment's recovery plan. The marker alone is not an exit-status certificate. Do not infer that disown makes jobs durable.

### Experiment 10 — Integrated engineering workflow with logs and a status gate

Confirm `output/records.txt`, `logs/validate.txt` and `output/accepted.txt` are absent. This is a small synthetic workload, not an actual ML training job.

```bash
bash --noprofile --norc -c 'wc -l < input/sample.txt || exit "$?"; printf "validation-finished\n" >&2' < /dev/null > output/records.txt 2> logs/validate.txt &
pid=$!
wait "$pid"
rc=$?
printf 'validation-status=%s\n' "$rc"
if [ "$rc" -eq 0 ] && count=$(cat -- output/records.txt) && [ "$count" = 3 ]; then
    (set -C; printf 'accepted\n' > output/accepted.txt)
else
    printf 'reject: inspect validation evidence\n' >&2
fi
cat -- output/records.txt logs/validate.txt output/accepted.txt
jobs -l
```

Expected for the admitted fixture: status 0, result 3, diagnostic `validation-finished`, marker `accepted`, no remaining jobs. The worker explicitly propagates a failed `wc` before printing the diagnostic; the independent result check requires both a successful read and the expected record count, but is not a complete data-quality validation. The final inspection commands do not preserve the worker status; use the saved `rc`, not the status of `jobs`. Production code should propagate every required stage failure explicitly. Never publish an acceptance marker merely because a background launch succeeded. Here `set -C` protects a pre-existing regular marker in the fresh trusted workspace; no claim of an atomic publication mechanism or race-proof security boundary is made.

## 8. Troubleshooting, safety and compatibility

| Symptom | Likely explanation | Safe response |
|---|---|---|
| `fg: no job control` or startup job-control warning | No controlling terminal or monitor mode disabled | Use admitted interactive Bash with a real terminal; do not force arbitrary process groups. |
| `no such job` | Finished job, wrong shell, changed job number or disowned job | Inspect current table; never retry a guessed ID. |
| Stopped (tty input) | Background job tried terminal input | Verify the exact job, foreground it and finish, or design a new noninteractive workload with explicit input. |
| Prompt obscured by messages | Background stdout/stderr still connected to terminal | Separate logs before launch; do not assume background means silent. |
| Status 0 immediately after `&`, no expected artifact | Launch is not completion | Save `$!`, wait, then validate outputs. |
| `wait` returns nonzero before expected end | Child failure, stop, interruption or unavailable child | Inspect job state and status; resume verified stopped jobs before a termination wait. |
| `nohup.out` unexpectedly created | Default terminal-output handling | Inspect only the owned lab path; choose explicit fresh destinations next time. |
| No jobs listed after `disown` | Shell tracking removed | Use independent evidence; do not signal stale identifiers. |
| Connection dropped; workload unknown | Hangup, descriptor failures or service policy | Use approved reconnection and monitoring path; avoid duplicating uncertain work. |

`jobs`, `bg`, `fg`, `wait`, `disown`, `kill` are Bash builtins here. `nohup`, `sleep` and Linux `ps` are external utilities. POSIX-compatible shells have some job-control and wait features; `disown`, `wait -f` and specific `ps` options are not portable assumptions. Noninteractive Bash normally has job control disabled; background stdin may be redirected from `/dev/null` automatically. WSL, containers and remote terminal bridges differ in session lifetime and terminal availability. Never mark a simulated exercise as a live pass. For help use the local `help` builtins, `man bash`, `man nohup`, `man ps`, and `man 7 credentials` if installed.

## 9. Engineering applications and trade-offs

| Application | Appropriate use | What still needs engineering |
|---|---|---|
| ML experiment smoke test | Short local process with separate logs and `wait` | Validate metrics/artifacts; track seed, environment and failure. |
| Data engineering preview | Background bounded record count | Full pipeline failure propagation; resource budgets and data integrity. |
| DevOps troubleshooting | Foreground/stop/resume only owned lab commands | No uncontrolled signals to production processes; monitoring and change control. |
| AI agent tool execution | Separate output, status, and cancellation evidence | Explicit authorization, timeout policy, process-tree cleanup, retries and idempotency. |
| Long remote model run | Multiplexer for interactive work or approved durable runner | Checkpoints, persistent storage, scheduler and recovery after host loss. |

A job may have multiple processes. Cancellation of a single PID does not necessarily stop every descendant; production cancellation needs process-tree or workload ownership. For a sequential workload with three independent 2-second tasks, an illustrative ideal concurrent elapsed time is about 2 seconds rather than 6, ignoring overhead and assuming sufficient resources. That is not a measured speedup, nor permission to start multiple expensive training jobs. Backgrounding alone does not isolate CPU, RAM or GPU use. Use bounded concurrency and explicit workload supervision when scaling.

## 10. Independent practice

Attempt without copying guided solutions; record predictions and actual results. Use fresh fixtures, same admission and cleanup, only short owned jobs. For keyboard exercises work in the disposable shell. Do not disconnect or leave unknown jobs active.

1. Explain the differences between PID, PGID, SID, job number and TPGID; draw a shell plus a two-process pipeline.
2. Launch a different short `sleep` duration (at most 5 seconds), preserve its identifier and prove completion without assuming launch success.
3. Suspend a 15-second sleep, verify stopped state, resume and finish it. Explain why suspension alone is not cleanup.
4. Compare a child that returns status 4 with one that returns 0; capture each status separately without launching both at once.
5. Predict which process group receives Ctrl-C when the terminal foreground is Bash versus an owned running foreground job. Verify only the safe foreground sleep case.
6. Design a bounded nohup task producing two known log lines; make all three stream destinations explicit. Explain why the command does not prove disconnect survival.
7. Compare foreground nohup to background nohup using separate fresh fixtures and document prompt availability.
8. Mark a verified short job with `disown -h`; show that job control is retained and obtain its completion status. Explain what is not proven.
9. Given a hypothetical lost connection and missing output, identify evidence needed before rerunning a costly model task; do not execute a disconnect.
10. Design a small status-gated file-count workflow with a deliberately failing input case. Ensure no success marker is published after failure; demonstrate only on new synthetic paths. Name and remove any additional files explicitly.

## 11. Evidence, cleanup and mastery gate

Keep a sanitized table: experiment, command/keystroke, expected state, observed state, verified job identity (redacted PIDs if shared), stream destinations, status, output integrity, cleanup and limitations. Include environment versions and distinguish documented expectations from live evidence. Never capture personal history, credentials, real hostnames or unrelated processes. No full terminal recording is required.

Before leaving the disposable shell run `jobs -l`. Resolve all verified running/stopped lab jobs first using the preceding safe methods; allow short jobs to finish, and use `wait` where tracking remains. For experiment 9 verify the marker and process absence independently. A blank job list cannot establish that a disowned process ended. If unsure, stop and follow the admitted recovery procedure; do not force exit or remove files while they may be in use. Once complete, type `exit` to return to the parent shell. Verify you are still inside the exact original fixture (`pwd -P`), with `lab` identifying it. Inspect `ls -la -- input output logs` before deleting anything. Only the named files below belong to the guided experiments; skip unexpected targets and investigate rather than deleting them. GNU `rm -f` here suppresses absent-file diagnostics for optional generated files, not permission errors. Do not add recursive options.

```bash
rm -- input/sample.txt 'input/with space.txt' input/.hidden input/-note.txt
rm -f -- logs/nohup.txt logs/foreground.txt logs/validate.txt output/disowned.txt output/records.txt output/accepted.txt
rmdir -- input output logs
cd -- "$HOME" && rmdir -- "$lab"
```

Stop on failure; do not continue cleanup if the verified directory boundary is lost. Use `rmdir` only for empty directories. Retain sanitized evidence outside the disposable fixture if required by the overview policy.

| Gate | Required demonstration |
|---|---|
| Concepts | Explain the group/session/terminal relationship and job-local numbering without notes. |
| Operational | Correctly execute `&`, `jobs`, `bg`, `fg`, keyboard suspension/interrupt and `wait` on owned bounded jobs. |
| Failure | Distinguish launch from completion and interpret intentional nonzero status. |
| Hangup | Explain `nohup` vs both disown forms, stream implications and persistence limits. |
| Safety | Verify identity before control, never target unknown processes, leave no running/stopped/detached lab job, clean explicit files. |
| Transfer | Choose local job control versus a multiplexer versus durable workload orchestration for an engineering scenario. |

All applicable gates must pass. Any untested interactive behavior remains pending; paper reasoning does not substitute for live evidence. Remediate conceptual gaps, repeat only safe failed experiments and review independent work before advancing.

## 12. Key takeaways and next lesson

A shell job is not just a PID. Terminal foreground ownership governs keyboard signals and input, while asynchronous execution gives the shell its prompt back. Suspension is not completion. `wait` is the local completion/status interface; `nohup` changes hangup handling; `disown` changes shell tracking or forwarding. None alone provides durable orchestration. Keep input/output explicit, verify ownership and completion, and never leave test processes behind.

Next: [26 — Screen and tmux session management](26-screen-and-tmux-session-management.md). Later apply this lesson in [Lab 05 — Persistent terminal session and background job lab](../Labs/05-persistent-terminal-session-and-background-job-lab.md) and the reliable CLI job-runner project. Robust signals, cleanup and script status propagation are developed later in [39 — trap and cleanup](../SC08-Reliable-Secure-and-Portable-Shell-Scripting/39-bash-trap-cleanup-and-temporary-files.md) and [38 — error handling](../SC08-Reliable-Secure-and-Portable-Shell-Scripting/38-bash-set-options-pipefail-and-error-handling.md).
