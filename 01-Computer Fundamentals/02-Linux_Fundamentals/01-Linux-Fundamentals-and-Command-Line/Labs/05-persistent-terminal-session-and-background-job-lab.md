# Lab 05 — Persistent Terminal Sessions and Background Jobs

> Computer Fundamentals · Linux Fundamentals · Linux Fundamentals and Command Line  
> Lab ID: L05 · Guided practice → controlled failure → independent practice → evidence review  
> Suggested active study: 75–110 minutes guided, 40–65 minutes independent, 20–30 minutes review. Durations are estimates, not deadlines.

## 1. Mission and measurable learning objectives

Imagine you launch a machine-learning experiment in a remote development terminal. The network disconnects. A colleague tells you to run it again in another terminal, but you do not yet know whether the first job is still running. Re-launching blindly can duplicate work, overwrite results, and consume paid compute. Conversely, a surviving terminal window does not prove that its workload succeeded. In this laboratory you replace a costly workload with a short, bounded `sleep` command, practice observing its state, and gather evidence before making a decision.

By the end of the lab, you should be able to:

- distinguish a process ID, a shell job number, a foreground process group, a terminal client, and a multiplexer session;
- start one bounded background job, capture its identity, inspect it, and collect its completion status in the launching shell;
- suspend and resume a verified lab job using Ctrl-Z, `jobs`, `bg`, and `fg`, then prove it has finished;
- explain the different effects of `nohup` and `disown -h`, demonstrate each on finite work, and distinguish them from a terminal multiplexer;
- create a uniquely named, private tmux or Screen session, detach without ending its shell, reattach to the same session, verify continuity, and close it cleanly;
- record UTC timestamps, inspect terminal attributes without changing them, and use one installed terminal editor to save a new synthetic note;
- recognize missing TTY, absent optional utilities, expired jobs, incorrect job/session references and terminal presentation issues; choose a safe recovery rather than a broad termination command;
- independently verify result bytes, job completion, session closure, and input preservation; explain why none of these mechanisms guarantees survival of a host failure.

The engineering cycle is **identify → predict → execute → inspect → collect status → recover or close → verify**. These skills support local development, SSH-based development, batch preprocessing and interactive experimentation. They are not a production scheduler, remote server management curriculum or a model checkpointing implementation.

## 2. Prerequisites and owning lessons

Complete the Stage 1 admission requirements and demonstrate safe navigation and workspace creation. Reuse Lab 03 immediate status capture and Lab 04's clean child-shell launch. The owning lessons are listed below; do not substitute memorizing job numbers or key sequences for understanding their effects.

| Lesson | Practical competency applied |
|---|---|
| [25 — jobs, bg, fg, nohup, disown](../SC06-Job-Control-Terminal-Sessions-and-Interactive-Utilities/25-jobs-bg-fg-nohup-disown-and-terminal-sessions.md) | Identify and manage a short job; wait for completion |
| [26 — Screen and tmux](../SC06-Job-Control-Terminal-Sessions-and-Interactive-Utilities/26-screen-and-tmux-session-management.md) | Verify client/session separation and session closure |
| [27 — date and timestamps](../SC06-Job-Control-Terminal-Sessions-and-Interactive-Utilities/27-date-cal-timezones-and-timestamps.md) | Associate events with UTC rather than ambiguous local time |
| [28 — printf, echo, read](../SC06-Job-Control-Terminal-Sessions-and-Interactive-Utilities/28-printf-echo-read-and-terminal-input.md) | Record synthetic event labels and preserve input boundaries |
| [29 — terminal inspection and recovery](../SC06-Job-Control-Terminal-Sessions-and-Interactive-Utilities/29-clear-reset-stty-and-terminal-recovery.md) | Inspect a TTY safely; select proportionate recovery |
| [43 — Nano and Vim](../SC06-Job-Control-Terminal-Sessions-and-Interactive-Utilities/43-terminal-text-editing-with-nano-and-vim.md) | Save and verify a fresh note with an admitted editor |

Supporting practice: [Lab 01](01-terminal-navigation-and-help-scavenger-hunt.md), [Lab 02](02-safe-file-operations-in-a-sandbox.md), [Lab 03](03-stream-redirection-and-exit-status-experiments.md), [Lab 04](04-environment-path-and-shell-startup-diagnosis.md). The Stage 0 process and terminal concepts remain prerequisites. Later lessons 38–39 deepen explicit failure handling and trap-based cleanup; Project 03 applies completion-status and logging contracts. The supplied shell recipes are for controlled exercises, not a requirement to write complex scripts at this point.

## 3. Environment admission and safety contract

Use a normal user on an authorized native Linux machine, Ubuntu LTS VM, WSL 2 Linux home, or approved disposable Linux container with a controlling terminal. Do not use a Windows-mounted drive, shared host directory, administrator session, existing remote production shell, or notebook that cannot provide interactive job control. The workspace needs only a few kilobytes of files and a handful of processes; budget 1 MiB for artifacts and no network/GPU/cloud resources. No installations, reboot, shutdown, real SSH disconnection, sleep inhibitors or system settings changes are required.

| Tools | Requirement and purpose |
|---|---|
| Bash 5.x with job control | Required: `jobs`, `bg`, `fg`, `wait -f`, `disown -h`, `read`, `printf` |
| GNU Coreutils `sleep`, `nohup`, `tty`, `stty`, `date`, `env`, `mktemp`, `mkdir`, `cat`, `stat`, `sha256sum`, `rm`, `rmdir`, `ls`, `id` | Required for the supplied recipes |
| GNU Diffutils `cmp` | Required for exact-byte comparisons |
| `ps` (procps-ng), `grep` | Required for selected, owned PID inspection; not a permission grant |
| tmux or GNU Screen | At least one for live detach/reattach mastery; optional for partial learning |
| Vim or GNU Nano | At least one for live editor mastery; optional for partial learning |
| Suitable terminal and terminfo | Required for interactive signals, editor and multiplexer operation |

Use trusted installed versions. Check `help jobs`, `help bg`, `help fg`, `help wait`, `help disown`, `nohup --help`, `stty --help`, and the installed multiplexer/editor manual where available. Record versions in sanitized evidence. If a required tool is missing, stop the affected live activity; do not silently substitute a different implementation with different flags. For `tmux` and Screen, the recipes assume modern installed Linux versions with the listed options; use local help and instructor approval if different. Do not download or install software within this lab. A documented comparison or paper exercise is not live competency.

**Important:** never run `killall`, `pkill`, `kill -9`, broad process-group signals, `tmux kill-server`, `screen -wipe`, or a command that targets all jobs or sessions. Never send signals to a PID merely because it appeared in `ps`. PIDs and job numbers can be reused. A job number belongs to the shell that created the job, not to your user account or machine. You will use the current-job selector only after confirming the dedicated shell has exactly the expected job. If uncertain, do not issue `bg`, `fg`, `disown` or a signal. Let finite running work finish; obtain help for an unexpectedly stopped job before leaving. A stopped `sleep` does not execute while stopped, so bounded duration alone is not a guarantee of cleanup. Resume a confirmed stopped lab job and wait for it. If another job is present, stop the activity; do not remove it to make the inventory match.

### 3.1 Start a dedicated shell

First check that your real HOME is an authorized private Linux directory, not a symlink or host share. Use approved system binaries `/usr/bin/env`, `/bin/bash` and trusted PATH `/usr/bin:/bin`. Use a new terminal outside any existing multiplexer. The terminal's TERM must be valid for the local terminal (check privately); do not invent a terminal type just to bypass a failure. The following starts a separate shell with a small environment and no normal startup profiles. It does not reset privileges or constitute a security sandbox. A trusted starting environment is required.

```bash
/usr/bin/env -i HOME="$HOME" PATH=/usr/bin:/bin LC_ALL=C TERM="$TERM" HISTFILE=/dev/null /bin/bash --noprofile --norc -i
```

Work one block at a time in that shell. Do not paste Ctrl-Z or Ctrl-C as text or paste commands while another program owns the foreground. Wait for the shell prompt before entering the next command. In an accessibility setup, use the terminal's approved key-input mechanism, not invented key remapping or deliberately altered terminal attributes. If key input is inaccessible, arrange supervised practice and mark affected live tasks pending.

```bash
id -u
printf 'bash=%s flags=%s\n' "$BASH_VERSION" "$-"
tty
jobs -l
set -o | grep '^monitor'
type sleep nohup stty date ps mktemp cmp sha256sum grep
stty -a
```

Inspect the interrupt and suspend characters and `isig` before attempting key-controlled exercises; require the ordinary Ctrl-C and Ctrl-Z mappings or mark those activities pending. Require nonzero UID, an interactive shell (`i` in flags), successful `tty`, `monitor` on, trusted resolutions and an empty job listing. The `tty` path and PID are private. If no controlling TTY or job control disabled, do not attempt suspension, foreground changes or multiplexers; use the paper trace in section 10. Do not turn on job control in a random automation shell to force this lab to work. An empty `jobs` listing only describes this shell, not all processes on the host.

```bash
set +e
set +u
set +C
set +o pipefail
set +o history
unset HISTFILE BASH_ENV ENV CDPATH
umask 077
```

These options are deliberately confined to the lab shell so expected failures can be inspected. They are not recommendations for production scripts. No changes are made to the real `.bashrc`, editor configuration, shell history files or clock. A private shell does not guarantee that terminal scrollback, external recording, system-wide configuration or other programs are absent. Never use secrets as synthetic inputs.

## 4. Fresh workspace and protected baseline

Use the standard workspace procedure. The extra home-path character restriction is for repeatable multiplexer command and socket handling. If the real home is not within this contract, use an approved disposable environment rather than renaming it. Check the resulting path before continuing. Run no later block if setup fails.

```bash
[[ "$HOME" =~ ^/[A-Za-z0-9_./-]+$ && -d "$HOME" && ! -L "$HOME" && -O "$HOME" ]] &&
[[ $(cd -- "$HOME" && pwd -P) == "$HOME" ]] &&
lab=$(mktemp -d -- "$HOME/linux-cli.XXXXXXXX") &&
cd -- "$lab" && pwd -P &&
mkdir -- input output logs sockets
```

The workspace is newly created and owned by the normal user. The canonical path must be exactly `$lab`. The `sockets` directory is initially empty. It is reserved for the optional private multiplexer socket directory; no other process should use it. If the home path is long, socket paths may exceed the operating system's Unix socket limit; stop the optional activity and request a shorter approved disposable home rather than use an untrusted shared socket path.

```bash
printf 'alpha\nbeta\ngamma\n' > input/sample.txt &&
printf 'KEEP\n' > input/sentinel.txt &&
printf '  run\\label  \n' > input/label.txt &&
sha256sum -- input/sample.txt input/sentinel.txt input/label.txt > logs/input.before &&
stat -c '%n %a %s %d:%i %h' -- input/sample.txt input/sentinel.txt input/label.txt > logs/meta.before
```

Expected input sizes: `sample.txt` 17 bytes, `sentinel.txt` 5 bytes, `label.txt` 14 bytes. Modes should be 600 under the supplied umask on a normal Linux filesystem. A hash manifest establishes a baseline; later independent byte comparison is an additional check. Inode/device numbers are observed values, not portable constants. Do not use input files as writable job logs or editor targets. The initial tree is:

```text
linux-cli.<unique>/
  input/
    sample.txt
    sentinel.txt
    label.txt
  output/               # new editor note and expected bytes later
  logs/
    input.before
    meta.before
  sockets/              # reserved for this lab only
```

For all following operations confirm `pwd -P` is `$lab`, or the explicitly described shell inside the multiplexer whose current directory has been set to the same lab root. Different shells do not automatically share the `lab` variable. Do not infer it from a prompt or blindly use a stale value. Before each new experiment check `jobs -l` in the shell that will launch it. Do not run experiments in parallel. Only known empty or newly created output paths may be written. Repeated attempts require a new workspace or a carefully reviewed fresh output name; do not overwrite evidence to hide an error.

## 5. Guided activities A–B — job identity, completion and suspension

### A. Launch and wait for a finite background job

A foreground process group has terminal foreground access. A background job can run concurrently, but it does not own ordinary terminal input; attempting input can stop it. A shell job is the shell's bookkeeping entry for a command or pipeline. PID identifies one process; a job number identifies an entry local to a shell. A simple external `sleep` command has one process in this example. A real pipeline may have multiple processes in one job; do not generalize a single PID into proof that an entire workload finished.

Before running, predict whether the prompt returns immediately, whether status of the launch proves completion, and what `wait` should return. Confirm the job table is empty. This command sleeps for two seconds and consumes negligible CPU; it does not access input or produce application data.

```bash
sleep 2 &
pid=$!
printf 'captured a background PID\n'
jobs -l
```

`$!` is saved immediately, before any other asynchronous launch. The job may complete before inspection, especially if you pause; do not treat an already completed job as a failure or try to signal it. The shell can retain completion status for a saved PID even after its visible job entry disappears. Collect the result in this same shell:

```bash
wait -f "$pid"
rc=$?
printf 'wait status=%s\n' "$rc"
jobs -l
```

Expected `wait status=0` and no remaining active/stopped job. `wait -f` requests termination rather than an intermediate state change when job control is active. A shell command's immediate launch status and a later completion status are different. Record E01: exact launch recipe, pseudonym J1, observed job state and completion code. Do not share actual process IDs. If wait returns an unexpected status, record it and investigate. Never wait on a PID copied from a different shell and treat that as proof of the other process's result.

### B. Suspend, resume and foreground a known job

This is an interactive sequence, not a block to paste all at once. In the admitted shell confirm no jobs. Type:

```bash
sleep 30
```

Within a few seconds, while the terminal is visibly waiting on this exact foreground sleep, press **Ctrl-Z** once. The terminal's suspend character normally causes SIGTSTP to the foreground process group. Bash should regain terminal control and report the stopped job. If the command completes before you suspend it, simply record the timing and restart with a fresh 30-second sleep after checking the inventory. Do not press Ctrl-Z at the shell prompt or while a different program is active. The duration is a finite teaching budget, not a guarantee that a stopped process will disappear by itself.

```bash
jobs -l
jobs -p %+
```

Expected: one stopped job whose command is exactly the `sleep 30` you just started. `jobs -p` prints the process-group leader's PID for that job. In this single-command example it is also the sleep PID. The `+` marker means the shell's current job. Do not assume `%1` always identifies it. Record the actual mapping privately. If the state or identity is not the expected sole job, stop and inspect; no follow-up job-control commands are authorized. If correct, save the job's leader and optionally inspect only that process:

```bash
stopped_pid=$(jobs -p %+)
printf 'state inspection (private)\n'
ps -p "$stopped_pid" -o pid,ppid,pgid,stat,comm
```

A `T` in `STAT` indicates a stopped process on procps-ng; modifiers and numeric fields vary. The identity check is the shell job table and the immediately observed command you launched, not merely a matching process name. The `ps` command is read-only and may fail if the process disappears. Do not use `ps` to pick unrelated targets. If it reports no matching process or unexpected command, recheck `jobs -l` and do not proceed blindly.

After inspecting the same sole stopped job and checking that the current job still denotes it, type:

```bash
bg %+
rc=$?
printf 'bg status=%s\n' "$rc"
jobs -l
```

Expected successful `bg` returns 0 and a running job (or it may have completed by inspection). It resumes the stopped job without giving it the foreground terminal. Record the transition rather than assuming a new process was created. If the job is still present, verify `jobs -p %+` equals the saved PID and the listing still has exactly that one known job. Only then type the next command by itself:

```bash
fg %+
```

While this verified `sleep` is in the foreground you may either let it finish or press Ctrl-C once to interrupt it. Ctrl-C normally generates SIGINT for the terminal foreground process group. It is not a command to signal a specific arbitrary PID. Do not send the key if the prompt has returned or foreground ownership is unclear. When Bash regains control, immediately type:

```bash
rc=$?
printf 'fg completion status=%s\n' "$rc"
jobs -l
```

Expected 0 if the sleep finished normally; typically 130 on Bash/Linux if SIGINT interrupted it. `fg` returns the foreground job's exit status, not simply success for bringing it forward. If the job finished while you were inspecting, skip `fg` and use `wait -f "$stopped_pid"` in the launching shell, capturing the status immediately; record that foreground recovery was not demonstrated and repeat if required. If a stopped job remains, confirm its identity, resume and wait before moving on. Never exit leaving a stopped job. E02: three distinct states (stopped, running in background, foreground), observed same PID mapping, completion status, empty job table. A paper diagram cannot replace this live evidence.

## 6. Guided activities C–D — hangup protection and shell bookkeeping

### C. Bounded nohup with explicit streams

`nohup` starts a command with hangup ignored; it does not itself put the command in the background. `&` requests asynchronous execution. Explicit stdin/stdout/stderr redirection avoids reliance on terminal defaults or `nohup.out` in the current or home directory. A program may handle other signals differently, reset signal dispositions, or be stopped by login/session policies. It may also fail normally. `nohup` neither creates a terminal to reattach to nor checkpoints data. We do not disconnect a real connection or send HUP to a shared process.

Confirm empty job table, private lab root and absence of `logs/nohup.txt`. Run the short example:

```bash
nohup sleep 2 </dev/null > logs/nohup.txt 2>&1 &
npid=$!
wait -f "$npid"
rc=$?
printf 'nohup completion=%s\n' "$rc"
stat -c 'nohup log bytes=%s' -- logs/nohup.txt
jobs -l
```

Expected completion 0, log zero bytes (sleep is silent; explicitly redirected descriptors on the admitted GNU implementation avoid automatic terminal-stream notices). If `nohup` itself fails or a command cannot start, inspect the diagnostic and status, not merely file existence. A file can be created by shell redirection before execution succeeds. GNU `nohup` may return 125, 126 or 127 for launcher errors; otherwise it normally returns the command's status. E03: capture status and log size, explain why the empty log alone is inconclusive. The experiment verifies launching and waiting, not survival of a real logout or shutdown. No `nohup.out` should be created in this lab.

### D. Mark a short job without removing its wait relationship

`disown -h` marks jobs so Bash will not send those jobs SIGHUP when Bash receives SIGHUP. Plain `disown` removes the job from the active jobs table; it does not terminate the process, and after removal you should not assume the usual job-reference/wait workflow will still work. Neither is a general service manager. The `-h` form is used here to retain observability and collect status. Read `help disown` before execution.

Confirm the shell has no jobs, then launch:

```bash
sleep 10 &
dpid=$!
jobs -l
```

Verify the sole current job is this exact sleep, `jobs -p %+` equals `$dpid`, and it has not finished. If the job finished before marking, collect its status with `wait -f "$dpid"`, record timing and repeat on a fresh bounded job only if needed. Do not choose another current job. If confirmed, run:

```bash
if [[ $(jobs -p %+ 2>/dev/null) == "$dpid" ]]; then
    disown -h %+
    mark_rc=$?
    printf 'disown mark status=%s\n' "$mark_rc"
else
    printf 'no matching live lab job; do not mark another\n' >&2
fi
jobs -l
wait -f "$dpid"
rc=$?
printf 'marked job completion=%s\n' "$rc"
jobs -l
```

Expected mark status 0 if it was still present, and wait status 0. The check is a defensive local guard, not a general atomic process authorization mechanism; the dedicated shell and one-job-at-a-time contract are essential. The visible jobs table does not display a universal marker for HUP protection. Do not claim to have demonstrated actual hangup survival: this lab tests the mark operation and completion only. E04: status of marking, status of completion, whether the job was still listed, and distinction between removing a record, marking a record, and ending a process.

### Why these mechanisms are not equivalent

| Mechanism | What it changes | What it does not promise |
|---|---|---|
| `&` | Shell schedules a command asynchronously | Survival after logout, successful completion |
| `bg` | Resumes a stopped shell job in background | Independence from shell/session policy |
| `nohup` | Ignores hangup in launched command | A reconnectable TTY, survival of all signals |
| `disown -h` | Marks a shell job against Bash's forwarding of HUP | Protection from other signal sources or host failure |
| Plain `disown` | Removes job from active bookkeeping | Process termination or durable result |
| tmux/Screen | Keeps a multiplexer server and terminal session independent of a client | Survival if server/host ends or policy terminates workload |
| Checkpointing or scheduler | Separate application/infrastructure recovery mechanisms | Automatic correctness without a tested recovery contract |

## 7. Guided activity E — detach and reattach an owned session

Choose **one** installed multiplexer for live work. Study the other as a documented comparison. Both missing means live activity pending, not failed conceptual understanding. Never use an existing server, attach to other users' sessions, force-detach a collaborator, reuse a previous socket, or start nested tmux/Screen for this lab. The parent lab shell has a clean environment, but verify you really started outside any existing multiplexer. A new client attaches to a server which owns sessions/windows/panes and their PTYs. Detaching the client can leave the server and shell alive; exiting the last shell normally closes that window and session. The server must still be running on the same live host. System/session policy, WSL shutdown, VM shutdown, server crashes, quota or OOM events may terminate it. A persistent prompt is not durable application state.

```text
outside terminal → multiplexer client → private socket → server → session → pane PTY → Bash → finite sleep
                                            ^
                         after detach: client absent, server/session may remain
```

### E1. Admission for the optional multiplexer

```bash
command -v tmux
printf 'tmux lookup=%s\n' "$?"
command -v screen
printf 'screen lookup=%s\n' "$?"
printf 'session label=%s\n' "lab05-${lab##*.}"
```

A missing command returns nonzero; the block captures each lookup status immediately. Confirm the available binary is trusted and inspect its version and local documentation. Require an approved clean multiplexer configuration: even when a user configuration is suppressed, system-wide startup configuration can still be read. Ask the lab administrator to confirm that system configuration and terminfo are safe for this exercise. If not confirmed, stop and perform the paper trace. Do not read or modify unrelated personal configuration files. The alternate session uses a unique identifier derived from the freshly created lab name, not an arbitrary user-supplied name. Use only the one branch below.

### E2. tmux branch (if admitted)

The private socket path is under the fresh workspace. For this lab require fewer than 100 bytes in the full socket path (a conservative limit for typical Linux Unix sockets); locale is C. If too long, do not attempt. Require the file not to exist or be a symbolic link. Confirm empty `jobs -l`, correct path, and no other server targeting this socket. Use `-S` on **every** command for this exercise. `-f /dev/null` selects an empty user configuration; it is not proof no system configuration ran. `-s` names a new session, `-c` establishes the starting directory, and the multi-argument command explicitly launches a clean interactive Bash. Check the local installed manual for this modern syntax. Export a null history destination for the pane; no real history should be written.

```bash
session="lab05-${lab##*.}"
sock="$lab/sockets/tmux.sock"
export HISTFILE=/dev/null
[[ ${#sock} -lt 100 && ! -e "$sock" && ! -L "$sock" ]] &&
tmux -S "$sock" -f /dev/null new-session -s "$session" -c "$lab" /bin/bash --noprofile --norc -i
```

This should attach to the new session in the current terminal. If it fails, stop the branch, inspect the exact diagnostic, and do not retry using the default socket. Once inside, verify the directory using `pwd -P`, compare with the private lab path, and check empty `jobs -l`. Check `tty` privately and note its relation to the outside TTY. Disable history in the pane as a precaution. The following marker is ordinary shell state, not a file or a secret. Record a UTC timestamp and start one finite sleep; after the commands, wait at the pane prompt, not inside a foreground program.

```bash
set +o history
unset HISTFILE
umask 077
marker=lab05-session-marker
printf 'pane marker=%s\n' "$marker"
date -u '+%Y-%m-%dT%H:%M:%SZ'
sleep 30 &
mpid=$!
jobs -l
```

Press **Ctrl-B, then d** (release Ctrl before typing d). This is the default tmux prefix followed by the detach binding. If the key binding differs or you do not get back to the outside shell, stop and check the approved documentation rather than improvising with signals. In the outside shell, `lab`, `sock`, and `session` still have their original values. A detached client returning to the outside prompt does not mean the pane's child job has completed. Inspect only the private server, then reattach to the exact name:

```bash
tmux -S "$sock" list-sessions
tmux -S "$sock" has-session -t "=$session"
rc=$?
printf 'session lookup status=%s\n' "$rc"
```

Expected exactly the one session you created, detached, and lookup status 0. If the session differs or multiple sessions appear, stop. Do not pick a similar name or use `-d` to detach someone else. When verified, run:

```bash
tmux -S "$sock" attach-session -t "=$session"
```

Inside the pane, confirm the marker and same shell context; even if sleep has finished while detached, the original shell can still collect its saved status. `jobs -l` can show a running/completed entry or no active entry. Do not relaunch to make the output look like a screenshot. Run:

```bash
printf 'reattached marker=%s\n' "$marker"
date -u '+%Y-%m-%dT%H:%M:%SZ'
jobs -l
wait -f "$mpid"
rc=$?
printf 'pane job completion=%s\n' "$rc"
jobs -l
```

Expected the original marker and 0 completion. If the marker is absent, `mpid` is missing or the shell is not the original, do not wait on a guessed PID. Investigate identity with the instructor. Once completion and empty jobs are verified, type `exit` in the pane (not the outer shell). The last pane/window should close. In the outside shell:

```bash
tmux -S "$sock" has-session -t "=$session"
rc=$?
printf 'post-close lookup status=%s\n' "$rc"
ls -la -- sockets
```

Expect nonzero lookup because the named session is gone; the server may no longer exist. Inspect diagnostics: a missing session or absent server is consistent with normal closure, a permission error alone is not proof of closure. Confirm no socket remains or have the administrator verify that any retained socket is stale and belongs only to this lab. Do not unlink an active socket. Do not issue `kill-server`, even on this private server. If an unexpected window survives, reconnect only after exact identity verification, finish its known jobs and close it normally. If the server cannot be verified closed, retain the workspace for authorized recovery.

### E3. GNU Screen alternative (instead of E2)

Use the same scope and marker/sleep/verification recipe. GNU Screen may have a system rc file even with a different personal rc. Require administrator approval of startup configuration and the private socket directory. Screen's socket policy varies by installation, including setuid packaging; stop if `SCREENDIR` is not accepted or reports permissions errors. Never modify permissions of another socket directory or use a global session lookup as authority. Confirm `$lab/sockets` is empty and mode 700. Use `SCREENDIR` on every outside command and a fresh unique name.

```bash
session="lab05-${lab##*.}"
export HISTFILE=/dev/null
SCREENDIR="$lab/sockets" screen -c /dev/null -S "$session" /bin/bash --noprofile --norc -i
```

Inside, confirm path and empty jobs and run the pane marker and bounded sleep block from E2. Detach using **Ctrl-A, then d**, the usual default Screen prefix/binding. Back in the outside shell run:

```bash
SCREENDIR="$lab/sockets" screen -ls
```

Expect only the newly created detached session in this private directory. Screen typically displays a qualified identifier containing a numeric process component and the chosen session name. Match the entire displayed identifier privately to the new session; if ambiguous or an unexpected session appears, stop. The exact identifier varies, so no literal PID is supplied. Type the exact identifier into the prompt below, then verify it equals the single listed entry, ends in `.$session`, and has the expected numeric prefix. Only then run the guarded reattach (one block at a time).

```bash
printf 'Enter the verified exact Screen session identifier: '
IFS= read -r screen_id
read_rc=$?
printf 'identifier read=%s\n' "$read_rc"
```

```bash
[[ "$read_rc" == 0 && "$screen_id" =~ ^[0-9]+\.lab05-[A-Za-z0-9]+$ && "$screen_id" == *."$session" ]] &&
SCREENDIR="$lab/sockets" screen -r "$screen_id"
```

The regex only admits the expected shape; the prior identity and private-directory checks are mandatory. It is not proof of ownership by itself. If `read` reports EOF or the check fails, do not try another identifier automatically. After reattach, repeat E2's marker, UTC, wait and empty-job checks; type `exit` only after completion. Then `SCREENDIR="$lab/sockets" screen -ls` and `ls -la -- sockets` in the outside shell. Interpret the listing/diagnostic, not just its status: no sessions in the expected private directory is the target; permission or wrong-directory errors are not evidence of closure. If a stale entry remains, retain it for authorized inspection rather than wiping sessions. Do not forcibly detach or quit an unverified session.

### E4. Record evidence and compare

| Feature | tmux | Screen |
|---|---|---|
| Typical prefix | Ctrl-B | Ctrl-A |
| Detach key after prefix | d | d |
| Inspect session list | `list-sessions` | `-ls` |
| Reconnect | `attach-session -t` | `-r` |
| Private selection used here | `-S` socket path, exact `=name` target | `SCREENDIR`, qualified identifier |
| Normal closure | Exit last owned pane shell after waiting | Exit last owned window shell after waiting |

E05: record selected tool/version, synthetic session label, detached listing, reattached marker, captured pane job completion, session closure observation and whether the alternative is documented-only. If the sleep finished before detach, session continuity still proves the shell survived; it does not prove a running workload survived the detach interval. To demonstrate a running job across the boundary, repeat with a new private session and promptly detach/reattach within the bounded 30-second duration. Record observed states before and after honestly. Do not lengthen to an indefinite workload.

## 8. Guided activities F–G — timestamps, terminal inspection, saved note

### F. Observe the terminal and format events

Back in the dedicated outside shell, confirm correct lab root and empty job table. Save the device name and mode snapshot privately, without altering settings. Do not compare a pane's terminal snapshot to the outside terminal's snapshot as if they describe one device. `stty -a` describes terminal driver attributes including canonical input, echo, signal handling and flow control. Bash/readline may temporarily use different modes while reading input; the snapshots below are taken at command execution boundaries. Mode equality is meaningful only for the same TTY and comparable conditions.

```bash
saved_tty=$(tty) && saved_modes=$(stty -g) &&
[[ -n "$saved_modes" ]] && stty -a
```

Record whether `icanon`, `echo`, `isig` and `ixon` are enabled, not a fabricated fixed set. If the terminal does not have expected signal characters, don't run key-controlled experiments; seek a suitable admitted terminal. Do not deliberately turn off echo, flow control or canonical mode. Do not use `clear` or `reset` to erase evidence; clearing display does not guarantee scrollback or history removal. If a genuine display/flow problem occurs, consult lesson 29. Ctrl-Q may resume output paused by software flow control if configured; only restore a trusted `stty -g` snapshot on the same verified device if necessary; `stty sane` and `reset` can change settings and are recovery tools, not mandatory experiments. If unsure, obtain help in another authorized terminal. Never reboot to fix a display problem.

Create a private two-event log with a fixed UTC format and a harmless input string. UTC is the representation of the system's wall-clock instant, not a monotonic duration guarantee. The clock can be adjusted by synchronization or host changes; do not subtract arbitrary wall times to prove a precise runtime. Do not change system time or timezone. Use a fixed `printf` format and `IFS= read -r` to preserve the spaces and backslash in the fixture.

```bash
stamp=$(date -u '+%Y-%m-%dT%H:%M:%SZ') &&
printf '%s %s\n' "$stamp" 'inspection' > logs/events.txt &&
IFS= read -r label < input/label.txt &&
printf '<%s>\n' "$label"
```

Expected printed line `<  run\label  >` (one literal backslash, two spaces on either side). If date or read fails, stop; don't invent timestamps or proceed on missing evidence. The event time is variable, and must end in Z for the chosen format. Record E06: actual UTC format, mode flags, same-device check, and label preservation. No timestamp or raw terminal snapshot needs to be published in public evidence.

### G. Edit a fresh note and verify the saved bytes

Use one installed, approved editor. Reuse lesson 43 rather than changing editor configuration. Confirm `output/session-note.txt` is absent and not a symbolic link. Confirm no other process is writing it. The required text is one line `session note saved` followed by one newline. This is a synthetic file, not a log containing actual hostnames or credentials. The editor must actually save the note; copying the expected fixture into the target does not demonstrate editing. Do not open a real configuration file. Use exactly one branch.

**Vim:** start with a clean configuration (no vimrc or viminfo; `-n` disables swap for this disposable note). This is not advice to disable swap for valuable work. At the editor screen press `i`, type `session note saved` without pressing Enter, press Esc, type `:wq`, and press Enter. Verify you returned to the shell. If you need to abandon unsaved synthetic text, use `:q!` only after deciding it is safe to discard; it cannot undo already saved bytes. Never apply discard blindly to real data.

```bash
vim -N -u NONE -i NONE -n output/session-note.txt
```

**Nano:** check installed version supports `-I` (ignore nanorc). Enter `session note saved`; press Ctrl-O, confirm the exact filename with Enter, then Ctrl-X. Use local help for newline behavior; the admitted configuration should save a terminal newline. Do not use alternate filenames or overwrite an existing file. If a version differs, record the difference and correct only the synthetic note in the editor. Do not fabricate an exact-byte pass.

```bash
nano -I output/session-note.txt
```

Now verify using an independently prepared expected file, not a copy of the saved file. Neither this comparison nor a zero editor exit status alone is evidence that a learner edited it independently.

```bash
printf 'session note saved\n' > output/expected-note.txt &&
cmp -- output/expected-note.txt output/session-note.txt &&
stat -c 'saved note bytes=%s mode=%a' -- output/session-note.txt
```

Expected 19 bytes and mode 600 under the supplied environment. If `cmp` returns 1, inspect your editor's newline/encoding behavior and fix the synthetic note interactively; if it returns 2, check paths and read permissions. A missing editor means the live activity is pending; do not create the note with `printf` and label it as edited. The expected file may be prepared for later practice, but skip the note-comparison step until an actual save occurs. Verify terminal modes after the editor exits on the same TTY:

```bash
if [[ $(tty) == "$saved_tty" ]]; then
    after_modes=$(stty -g)
    if [[ -n "$after_modes" && "$after_modes" == "$saved_modes" ]]; then
        printf 'same TTY: mode snapshot unchanged\n'
    else
        printf 'mode difference or inspection failure: investigate\n' >&2
    fi
else
    printf 'different TTY: do not restore another device\n' >&2
fi
stamp=$(date -u '+%Y-%m-%dT%H:%M:%SZ') &&
printf '%s %s\n' "$stamp" 'review' >> logs/events.txt
cat -- logs/events.txt
```

Expected two event lines in order of recording, with UTC timestamps (not necessarily strictly increasing if clock changes). E07: editor/version, exact byte result, actual mode observation, two event records, and explanation of buffer versus saved file. If a legitimate mode difference is observed, investigate with the owning lesson; don't automatically apply an old snapshot just to satisfy a test.

## 9. Representative failures, recovery and operational judgment

### H. Invalid reference: read-only diagnosis, not destructive experimentation

With no jobs in the outside shell, demonstrate a deliberately nonexistent job reference. `jobs` is read-only; it cannot terminate anything. Do not use `fg`, `bg`, `disown`, or `kill` with the deliberately wrong ID. Predict nonzero status, then capture it.

```bash
jobs %999999
rc=$?
printf 'missing job lookup=%s\n' "$rc"
jobs -l
```

Expected nonzero status (commonly 1), diagnostic, and empty jobs list. A different shell's job number is not a transferable identifier. An absent multiplexer is similarly not a reason to try approximate names. In E2/E3, post-close lookup is the controlled missing-session scenario; do not create a wrong-target attach experiment on a shared server. E08: diagnostic, status, no state change. If the job lookup unexpectedly succeeds, admission is invalid; stop and inspect without changing it.

| Symptom | First safe observation | Recovery / stop condition |
|---|---|---|
| `jobs` empty after a short launch | Saved `$!`, `wait` from launching shell | Collect retained status; don't assume PID still belongs to job |
| `fg` says no such job | `jobs -l` and saved local identity | Wait if known child already finished; no guessed job reference |
| Stopped job does not progress | Verify single lab job and stopped state | Resume only that known job and wait; get help if ownership uncertain |
| `nohup` log empty | Wait code, exact log path, expected silent command | Verify outcome; silence is not success |
| `disown` lookup fails | Same shell job table; launch identity | If already completed, collect status; never disown another job |
| No controlling TTY | `tty` and monitor state | Mark live job control pending; use proper terminal |
| Multiplexer missing | `command -v`, local documentation | Use admitted alternative or paper trace, not unsupervised installation |
| Socket error / name collision | Exact private path and listing | Stop; do not fall back to global server or unlink active socket |
| Session absent after detach | Same socket and host, diagnostic | Distinguish closure, server failure, permissions; avoid duplicate workloads |
| Editor mode unfamiliar | Editor help; prompt ownership | Exit or save only the synthetic buffer safely |
| Frozen-looking output | Determine active program and configured flow control | Consult lesson 29; no arbitrary signals or reboot |
| Timestamp looks wrong | Compare UTC display, local clock policy | Record discrepancy; do not set system time |
| Unexpected file appears | Exact local inventory and source manifest | Retain for review; no recursive deletion |

### Engineering case: session recovery versus workload recovery

Consider three events: (1) the client disconnects but a private server and pane survive; (2) the server dies and pane state is lost; (3) the host is shut down. In case 1, reattach to the verified session, inspect the running job and completion status. In cases 2 and 3, reattachment cannot reconstruct terminated processes. Inspect durable logs and application-owned checkpoints from authorized storage, determine whether a job committed a result, and follow the application's recovery procedure. Checkpointing, scheduler retries, idempotent output and reliable job runners are separate engineering designs. This lab simulates reasoning about those cases without deliberately crashing a server or losing power. An abandoned job can also outlive a client and accrue cost; checking before retry avoids duplicates.

## 10. Independent practical assessment — no supplied solutions

Use a new dedicated shell and fresh private workspace under the same admission rules. Do not reuse guided evidence or leave the guided session running. You may consult the owning lessons and installed manuals, but write your own command sequence and reasoning. Create a new workspace using the admission/setup recipe in section 4 with a new `mktemp` name. In its input directory create a new synthetic label containing a space and a backslash, a sentinel containing `KEEP-INDEPENDENT` plus newline, and a new tiny data file with two distinct lines. Use your own manifest of all three files; name the output note `recovery-note.txt`. Choose a different synthetic event label and a unique session name derived from the fresh workspace. Use the same private socket/SCREENDIR precautions. No complete commands for the independent solution are provided here.

| Task | Required measurable result | Evidence |
|---|---|---|
| I1 — finite asynchronous work | Launch one bounded sleep (2–5 seconds); capture local identity and collect completion status | Predicted/observed state and status; empty job table |
| I2 — state transitions | Suspend one foreground sleep no longer than 30 seconds, verify the sole stopped job, resume in background, foreground and finish | Same leader mapping, state transitions, completion and no stopped jobs |
| I3 — compare protection mechanisms | Use explicit redirections with a short nohup sleep; demonstrate `disown -h` on a separate finite job no longer than 10 seconds | Two completion statuses, log size, explanation of HUP limits |
| I4 — continuity | Create one isolated session, retain a different shell marker and finite sleep, detach, reattach, collect its status and close | Exact session identification, observed marker, completion, verified closure |
| I5 — note and time | Record two UTC events, inspect terminal settings, use an editor to save `recovery verified` and newline in a new note | Expected 18 bytes, independent comparison, no arbitrary terminal change |
| I6 — invalid reference | Predict and reproduce a safe read-only missing-job lookup | Nonzero status, no changed process state |
| I7 — recovery reasoning | Explain what to do for client loss, server loss and host failure without causing those failures | Three evidence-based decisions, no persistence guarantee |
| I8 — preservation and release | Compare original manifests and expected bytes, account for every created artifact, release only owned resources | Before/after comparison, empty jobs, closed session, exact cleanup inventory |

Do not exceed one active bounded lab job at a time in each selected shell. No real long-running application is authorized. Record failed attempts honestly, including timeouts and missing tools. If a job finishes before you can observe a required transition, do not claim the transition; repeat the specific bounded exercise after verifying cleanup. In I4 use either admitted multiplexer, not both simultaneously. Do not stop any unknown process merely to obtain an empty listing.

### Paper trace when live functionality is missing

For missing TTY or multiplexer, draw the client/server/session/PTY/process relationships, label a hypothetical finite job's three states, predict what a client detach changes, describe a read-only exact session lookup, and reason about the distinction between process termination and missing session. Use an illustrative table with columns `step`, `predicted state`, `reason`, `what would be checked live`. For missing editor, describe save and discard steps for the two editors. Mark each corresponding live competency **pending**, not passed. Do not fabricate PIDs, screenshots, tool output or a real status. Perform the live activity later in a suitable admitted environment. The independent exercise is evaluated on demonstrated reasoning and separate live evidence, not on a theoretical trace disguised as execution.

## 11. Evidence packet and technical reasoning review

Record local observations immediately, then create a sanitized transcript or a small table outside the lab only in an authorized course evidence location. Use pseudonyms J1/J2 and S1 instead of real PIDs, UID, hostnames, paths, timestamps that expose personal schedules, or connection details. A screenshot is optional; a text transcript is equally acceptable if it includes the relevant observations. If using screenshots, crop to synthetic data only, omit other sessions, terminal scrollback, prompts, host names and any unrelated account information. Do not use automatic full-terminal recording, whole `env`, command history dumps or actual credentials. Never share private socket paths or raw `stty` snapshots. A tool-generated transcript is not proof of independent learner work; indicate which actions you actually performed.

| Evidence ID | What to record | Verification method |
|---|---|---|
| E00 | Environment versions, nonroot admission, initial empty jobs, TTY present | Local command statuses, approved tools |
| E01 | Launch and wait | Immediate saved `$!`, wait status, empty inventory |
| E02 | Suspend/background/foreground trace | Same job identity, status after fg/wait, state observations |
| E03 | nohup finite job | Wait code and expected log size |
| E04 | disown marking and completion | Mark code, job listing, wait code |
| E05 | Private session continuity | Detached listing, marker after reattach, wait and closure evidence |
| E06 | Mode inspection and synthetic label | Same device, observed flags, literal input output |
| E07 | UTC event log and editor save | Exact byte comparison, note length, two records |
| E08 | Missing-job diagnosis | Immediate nonzero status, unchanged inventory |
| E09 | Final preservation and release | Manifest comparison, file inventory, no active/stopped jobs, session closed |
| I1–I8 | Independent result packet | Separate fresh fixture and own commands, same safety gates |

For every record use this template (copy as text, not a shell program):

```text
Activity ID:
Owning lesson IDs:
Environment/tool version (sanitized):
Prediction and reasoning:
Command/action (only synthetic data):
Observed state or output:
Immediate status (if applicable):
Independent check:
Disposition: verified / incomplete / blocked / documented only / failed
Correction and retest, if needed:
```

Answer the following after attempting the independent tasks. Explain causes in your own words; do not merely list commands.

1. Why is `$!` captured before starting another background process? Why is it not the same as `$?`?
2. Why does a shell's `%1` not identify a system-wide process? What happens if a job number is reused?
3. What changes when Ctrl-Z suspends a foreground job? How does `bg` differ from starting another sleep?
4. Why does `wait -f` matter when a job may change state without terminating? Why is a zero launch status insufficient?
5. Why might a process finish during inspection? How would you handle a failed `fg` without signaling another process?
6. Why does `nohup sleep` without `&` still occupy the foreground? What does `disown -h` change and what does it leave alone?
7. Which object remains after a multiplexer client detaches? What evidence demonstrates reconnection to the same shell?
8. Why does a surviving shell not prove that an application has saved its result? What is needed after host shutdown?
9. Why may `stty -g` differ between two terminals? Why is it unsafe to restore a snapshot from another device?
10. Why is a UTC timestamp helpful for log correlation but not proof of a precise elapsed runtime?
11. How do you distinguish an editor buffer from saved bytes? Why is `cmp` against an independently generated expectation stronger than reading the saved file alone?
12. Why is a missing socket error insufficient on its own to prove that all jobs ended? What additional evidence is needed?

## 12. Final verification, cleanup and recovery

Before removal, return to the outside lab shell. Verify `pwd -P` equals `$lab`, the directory is owned by you, and the lab job table is empty. All foreground, background, marked and multiplexer-pane jobs must have been individually completed and their statuses collected in their launching shells; all multiplexer sessions created for this lab must have been closed and verified. An empty outside `jobs` is necessary but does not prove the pane's jobs are gone. If you skipped optional tools, record that they were not started rather than claiming session closure was tested. If any identity or state is uncertain, stop and retain the workspace. For a known stopped job, resume and wait only after re-identification. Do not use broad termination or recursive deletion to force cleanup. Do not attempt to erase active sockets. On a lost terminal, recover the verified session if possible or have the authorized administrator identify the owned resources; don't signal a recycled PID.

Recompute the exact baseline from the original named inputs. The resulting manifests are new outputs, not rewrites of the baseline.

```bash
sha256sum -- input/sample.txt input/sentinel.txt input/label.txt > logs/input.after &&
stat -c '%n %a %s %d:%i %h' -- input/sample.txt input/sentinel.txt input/label.txt > logs/meta.after &&
cmp -- logs/input.before logs/input.after &&
cmp -- logs/meta.before logs/meta.after &&
printf 'input manifests unchanged\n'
```

Additionally verify content against the known synthetic bytes (not by copying an original and comparing it to itself):

```bash
printf 'alpha\nbeta\ngamma\n' > output/expected-sample.txt &&
printf 'KEEP\n' > output/expected-sentinel.txt &&
printf '  run\\label  \n' > output/expected-label.txt &&
cmp -- output/expected-sample.txt input/sample.txt &&
cmp -- output/expected-sentinel.txt input/sentinel.txt &&
cmp -- output/expected-label.txt input/label.txt &&
printf 'original input bytes verified\n'
```

If any verification fails, record it and retain the directory; do not "repair" the originals to make the baseline match. Expected byte equality plus unchanged mode, size, device/inode and link count. Access timestamps are intentionally not compared because reads may update them. Export only sanitized evidence to the authorized course location before removal. Evidence should not contain raw paths or system details. Do not remove evidence if you still need it for correction.

Inspect exact file inventory (hidden entries included):

```bash
pwd -P
ls -la -- input output logs sockets
jobs -l
```

Expected guided files only: three inputs; expected-note and actual session-note if editor branch attempted; expected-sample, expected-sentinel, expected-label; input.before/meta.before/input.after/meta.after; nohup.txt and events.txt. Some optional files may be absent. Sockets must be empty after verified normal session closure (or never used). If there are unexpected files, retained editor swaps, sockets or directories, stop and inspect with the instructor. Do not automatically remove them. If you accidentally opened a real file, stop, preserve evidence and seek authorized recovery; do not claim rollback occurred. `rm` unlinks names; it is not a backup or secure erasure tool.

For this fresh guided workspace only, once all verification and evidence retention are satisfied, confirm the physical path, exact ownership and identity. Read the explicit removal list and compare it with your inventory. Use the following command only in the original dedicated outer shell. `-i` asks for confirmation for each existing named file; inspect each prompt. `-f` is deliberately not used. Some optional files might be missing; for a partial run remove only the verified existing subset by exact name, not by a wildcard. The full-run recipe assumes all listed files exist; if a removal is declined or fails, stop before directory removal and investigate. Never run the full list in an independent workspace with different names.

```bash
[[ -n "$lab" && "$lab" == "$HOME"/linux-cli.* && -O "$lab" && ! -L "$lab" && $(pwd -P) == "$lab" ]] &&
rm -i -- input/sample.txt input/sentinel.txt input/label.txt \
  output/session-note.txt output/expected-note.txt \
  output/expected-sample.txt output/expected-sentinel.txt output/expected-label.txt \
  logs/input.before logs/meta.before logs/input.after logs/meta.after logs/nohup.txt logs/events.txt
```

After every prompt, confirm only the exact owned synthetic filename. If any listed file remains, `rmdir` will refuse a nonempty directory. Verify each directory's contents before executing:

```bash
rmdir -- input output logs sockets &&
cd -- "$HOME" &&
rmdir -- "$lab" &&
[[ ! -e "$lab" && ! -L "$lab" ]] &&
printf 'guided workspace removed\n'
```

If any operation fails, stop and do not broaden cleanup. A refused deletion or nonempty directory is information, not an invitation to force removal. For independent work, assemble your own explicit list from the separate workspace and apply the same safety/verification contract. Once all work is accounted for and job table is empty, `exit` the dedicated shell to return to the original terminal. The original parent shell's configuration should not have changed; its working directory and selected non-sensitive values can be compared locally to your before-state. No process cleanup may be delegated to shell exit alone.

## 13. Acceptance criteria and mastery gate

| Assessment area | Points | Full-credit evidence |
|---|---:|---|
| Admission, job identity, resource safety | 15 | Authorized environment, empty initial jobs, accurate mapping, no unknown targets |
| Background wait and state transitions | 20 | Finite launch; live stop/resume/fg; actual completion status; no stopped jobs |
| Hangup mechanisms and failure reasoning | 15 | nohup and disown -h live results, correct distinctions, safe invalid reference |
| Session continuity and cleanup | 20 | One live detach/reattach, same marker and shell, verified wait and closure |
| Terminal, timestamps and editor | 10 | Read-only mode inspection, UTC events, verified new note |
| Independent execution and explanations | 15 | Fresh fixture, own commands, observed evidence and justified decisions |
| Input preservation and exact cleanup | 5 | Original bytes and metadata, closed session, no remaining owned job or workspace |
| Total | 100 | Evidence supports each award |

Suggested mastery threshold: at least 85/100 **and** all applicable mandatory gates below. Award partial credit only for demonstrated components; never award live points for a paper trace. A missing TTY, multiplexer or editor means the corresponding live gate is pending. A learner may complete conceptual preparation but the lab remains incomplete until the required live competency is shown. No minimum score overrides a safety violation.

- Authorization and private workspace verified; no actual privileged or production action.
- Job identity checked before manipulation; no unknown job, PID, socket or session targeted.
- Live completion status collected for all launched work; no known active or stopped lab jobs abandoned.
- At least one installed multiplexer used for live detach and reattach; session closure independently verified; correct explanation of shutdown boundary.
- Read-only terminal inspection and at least one editor save with independently verified bytes; no deliberate terminal corruption.
- Independent exercises attempted without a complete reference solution; actual evidence distinct from prediction, simulation and documentation.
- All original synthetic inputs preserved and all lab-owned resources accounted for; cleanup verified or safely retained for recovery with the gate pending.

**Learning outcome:** You can manage a finite workload within an authorized terminal, reason about client loss without confusing it with process or host failure, produce trustworthy completion evidence and return to a clean workspace. If you cannot explain the transition or safely reproduce it without the guide, repeat the relevant owning lesson and bounded experiment before claiming mastery. Completion of this document's activities is your demonstrated competency, not a consequence of the file having been generated.
