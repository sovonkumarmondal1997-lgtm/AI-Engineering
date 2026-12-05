# Remote tmux and long-running training jobs

**Module:** `04-Linux-Networking-and-Remote-Server-Management/`  
**Subcategory:** `SC05-Secure-Transfers-Tunneling-and-Remote-Sessions/`  
**File:** `26-remote-tmux-and-long-running-training-jobs.md`  
**Suggested study:** 4–5 hours, including controlled practice and independent review; no real model training required.

## 1. Purpose, prerequisites and learning outcomes

An AI engineer often needs to operate a process on a machine that is not the machine displaying the terminal. A dataset conversion, CPU training demonstration, validation job or build may take longer than a reliable network connection. Closing an SSH window must not be confused with completing a job. This lesson teaches remote terminal-session continuity, workload identity, observable progress, explicit result recording and safe recovery decisions. It does not teach model optimization, distributed training or cluster administration.

Reuse the Linux command-line module's `26-screen-and-tmux-session-management.md`, shell job control, process IDs, signals, permissions, exit statuses, redirection and Bash fundamentals. Review SC04 Lessons 17–21 and 27 for verified SSH host identity, intended user identity, reviewed static client configuration, shell interpretation and layered diagnosis. Review [Lesson 23](23-rsync-over-ssh-incremental-transfer-and-resume.md) for stable artifact identity and verified recovery, and [Lesson 25](25-ssh-remote-and-dynamic-forwarding-awareness.md) for the distinction between transport and workload lifecycle. If you cannot capture `$?` immediately, identify an owned process, or explain an SSH host-key mismatch, revise those prerequisites before remote practice.

By the end, independently draw the SSH/tmux/process relationship, create and identify one owned lab session, run a finite synthetic job, detach and reconnect to the same session, validate five numbered steps without duplicate launch, distinguish a completed job from a live shell, recognize failures and unknown outcomes, recover using evidence rather than retries, and explain why a checkpoint and a scheduler solve problems that tmux does not. Lab 07 later integrates these skills; the remote-workstation project also depends on them. Conceptual understanding and actual remote competency are separate evidence gates.

**Safety and environment:** Use an ordinary dedicated test account on two authorized disposable VMs connected to an isolated network; use an independently verified `lab-server` alias from SC04. No public host, production account, GPU, paid service, real dataset, software installation, privilege escalation or modification of login/session policies is required. The synthetic loop takes about ten seconds, with a 20-second command deadline and one-second termination grace. The failure variant exits after two numbered steps. Limit practice to one active lab job at a time; observe for at most 30 seconds per launch before investigating. Do not artificially disrupt the network, reboot a host, induce OOM, or signal unrelated processes. A missing tool means use the applicable local alternative or stop, not install packages without approval. The local job-only fallback does not establish actual remote tmux competency.

## 2. Why a remote terminal and workload are different things

Imagine a train journey with a driver, vehicle and a radio. Losing the radio does not prove that the train stopped; having a functioning radio does not prove that the train reached its destination. The remote terminal is an interaction path, not a proof of execution outcome. SSH provides a protected connection to an authorized account. An interactive SSH session normally requests a pseudo-terminal (PTY) on the server. The shell interprets commands and creates child processes. In a conventional foreground shell job, closing the connection may lead to PTY hangup and signal delivery, shell exit or account-session cleanup. Some programs continue, but this is conditional and must not be assumed.

A terminal multiplexer such as tmux separates the terminal that the operator uses from the pseudo-terminals used by programs in its panes. The tmux server runs on the remote host; the tmux client attaches the current terminal to a session managed by that server. Detaching normally removes that client, not the session or the pane's PTY. Programs in those panes can continue if the server and processes remain alive and applicable host policy permits them to run.

```text
WORKSTATION C                        VERIFIED SERVER S
+-----------------+                  +------------------------------+
| terminal / ssh  |==== SSH TCP ====>| sshd session + remote PTY    |
+-----------------+                  |  remote shell                |
                                     |    tmux client               |
                                     |         | local IPC socket   |
                                     |    tmux server               |
                                     |      session lab-job         |
                                     |        window 0              |
                                     |          pane %N / own PTY   |
                                     |            pane shell        |
                                     |              job process     |
                                     |                 |            |
                                     |        private log / result  |
                                     +------------------------------+

Detach: remove the tmux client from the terminal; pane PTY stays.
Disconnect: SSH transport and its remote terminal may disappear.
Reattach: a new verified SSH session starts a new tmux client and
          connects to the SAME surviving tmux server and session.
```

The diagram expresses logical relationships, not a fixed Linux parent-process tree. tmux may daemonize or be started by another service. A server-side tmux process and a pane process can have different parents, process groups, session IDs and cgroup membership. Inspect actual relationships rather than deducing process ownership from a diagram. The tmux server and its UNIX-domain socket are on S. A client on C cannot simply attach to S's local socket without a connection to S. Reconnect to the same host, namespace, account and tmux socket selection. Creating a session on your workstation with the same name is not recovery of the remote session.

| Object | What it represents | What it does not prove |
|---|---|---|
| SSH transport | Protected communication between SSH endpoints | Workload still running |
| SSH session / PTY | Terminal interaction on server | Durable background service |
| tmux server | Multiplexer managing sessions and PTYs | Survival after host failure |
| tmux client | Attached operator interface | Exclusive ownership of job |
| tmux session | Named set of linked windows | Any particular command succeeded |
| Window | Collection of panes | All panes contain the same job |
| Pane | Independent PTY and program | Training job is currently active |
| Shell | Command interpreter | Last command completed successfully |
| Workload | Actual program or pipeline | Valid or durable output |
| Log | Observed records emitted by program | Completeness, truth or final result |
| Checkpoint | Application-defined recoverable state | Compatibility or successful future restart |

A tmux client is not a scheduler, and session names are not global job IDs. A single session can contain many panes and commands. Other attached clients may influence the same pane. Use a dedicated, exclusively controlled test session. Never share the lab socket, attach to someone else's session or assume that another attached client has authorized you to type or send signals.

## 3. How terminal persistence works and where it stops

Linux assigns each process an identity and manages its execution, file descriptors, signals and scheduling. A PTY has a master side controlled by a terminal application and a slave side that behaves like a terminal for a shell or program. tmux maintains the master sides of its panes and mediates input, terminal state and displayed output. A new client can render the existing pane without restarting its program. Some scrollback is maintained in memory; it is not an unlimited, durable output archive. Use a separate private log for evidence that must outlive a terminal display.

A shell job is commonly a pipeline of processes with job-control relationships. `jobs` reports jobs known to the current shell, not every process on the machine. `wait` retrieves the status of a child or job known to that shell; an unrelated shell after reconnection cannot use `wait` on any arbitrary PID to recover historical status. When a foreground job returns, the shell may display a new prompt and remain alive even if the command returned nonzero. A tmux pane's main process may be that shell, so an alive pane does not imply that a command inside it is alive. Conversely a detached tmux session can contain a healthy running job.

| Event | Possible job effect | Evidence to collect |
|---|---|---|
| Detach one tmux client | Job normally continues | Same session/pane identity; actual progress |
| Normal SSH logout after detach | Job may continue | Session and host policy; log/result after verified reconnect |
| Transport interrupted | Outcome unknown until inspected | New verified connection or approved console |
| Pane shell exits | Pane may close; session may disappear if last pane/window | Owned process and recorded result |
| Child command fails | Shell may stay alive | Immediate status captured by wrapper |
| tmux server exits | PTYs close; jobs may terminate | Process and application state independently |
| Session-scope cleanup | tmux and descendants may be killed | Approved host policy or administrator evidence |
| OOM, quota, disk full | Process or writes may fail | Authorized resource/service evidence |
| Host reboot or loss | In-memory state normally lost | Durable data, checkpoint and restart procedure |
| Scheduler cancellation/preemption | Workload may stop regardless of session | Scheduler job identifier and terminal state |

Some Linux hosts use systemd-logind session scopes and policies such as `KillUserProcesses`. A policy that terminates a login scope can also terminate a tmux server in that scope. A container may stop when its main process exits, a WSL instance may shut down, and a VM or managed notebook can be suspended or reclaimed. Inspect approved documentation or ask the administrator. Do not modify logind, enable linger, change cgroups, create a persistent service or weaken policies for this exercise. A terminal multiplexer cannot override those resource and lifecycle controls. Neither `nohup`, background `&`, `disown` nor a terminal multiplexer guarantees survival through a reboot. Their differences belong to the earlier command-line module; here we apply session continuity only.

## 4. Safe preparation and tool selection

There are three possible practical tiers. Choose the highest tier already available and authorized. Tier A: local job wrapper and evidence only, with Bash, GNU coreutils, diffutils and optionally Python 3. Tier B: the same job inside local tmux on a disposable Linux system; demonstrates local detach/attach only. Tier C: the original verified two-VM SSH and tmux exercise; demonstrates actual remote detach, logout, reconnect and attach. The original learning gate requires Tier C; lower tiers are remediation, not substitutes. Do not claim a higher tier because a command is documented.

Read-only availability check on the selected host:

```bash
for tool in bash tmux ssh timeout mkdir mktemp date stat cmp ps wc tail sha256sum python3; do
    if command -v "$tool" >/dev/null 2>&1; then
        printf '%s: available\n' "$tool"
    else
        printf '%s: unavailable on PATH\n' "$tool"
    fi
done
if command -v tmux >/dev/null 2>&1; then tmux -V; fi
```

This does not enumerate other users' sessions or start a job. Review the installed manual `man tmux` when available and the approved distribution documentation. On a managed host the administrator may already provide a scheduler, account runtime or a custom socket. Confirm that multiplexer use and process persistence are permitted. Only an authorized owner may approve the session/job; do not test persistence policies on production. GNU `stat -c`, `timeout -k`, `mktemp -d` and Bash-specific variables are used in the controlled example; other platforms require compatible tools and separate validation. On Windows use an authorized Linux VM or compatible WSL environment if persistence is understood; do not infer WSL survives Windows shutdown. No external services are needed.

For the remote tier, use the earlier `lab-ssh.conf` with exact authorized destination, independently verified host key, intended account, controlled identity, no agent forwarding, no unexpected ProxyCommand/Match exec, and strict checking. Review `ssh -G` only with the previously reviewed static configuration. Do not use `StrictHostKeyChecking=no`, opportunistically accept unknown keys, copy private keys to the server, or reuse an unreviewed shared connection. Confirm recovery through the VM console and note the authorized host label/account before connecting. The following conditional example is run on C, not inside the pane. Check that `$LAB_DIR` is the previously established private client workspace; it is different from the server job workspace. Open one connection; manually stop on an unexpected prompt or failure; do not retry repeatedly.

```bash
# Conditional Tier C only: after all SC04 admission checks.
ssh -F "$LAB_DIR/lab-ssh.conf" -o StrictHostKeyChecking=yes \
    -o ForwardAgent=no -o ControlPath=none -o ConnectionAttempts=1 \
    -o ConnectTimeout=3 lab-server
```

`ConnectTimeout` covers initial connection/handshake, not the lifetime of an authenticated session. For this interactive practice, limit the session to a short supervised window (e.g. five minutes) and the job itself to the deadline below. Do not enforce an arbitrary timeout on an unrelated SSH session. Verify the intended server and account using the approved console/inventory and `id -un` before any changes. Stop if environment, path or authorization differs. Tier B skips SSH and uses a disposable local account. Tier A uses the job setup and executes the script locally.

## 5. Session commands and target identity

Use tmux commands deliberately. A prefix key is a keyboard sequence interpreted by the attached tmux client; the documented default is Ctrl-b followed by a separate key. Your installed configuration may change it. A typed shell command is not the same as a prefix command. Check `tmux -N -S "$JOB_LAB/tmux.sock" show-options -t '=lab-job' prefix` after establishing the owned session, and consult the matching version manual if output differs. `-L` selects a named socket and `-S` selects a socket path; neither selects a network host. An isolated socket avoids interfering with existing tmux servers. All commands must use the same socket selection to find the same server. The scoped workflow uses the global tmux `-N` option on inspection, attachment and cleanup to forbid implicit server startup; confirm this option and the other syntax in your installed manual before creating the session. If unsupported, mark that workflow pending until an instructor reviews a compatible procedure. Never use the default socket to modify existing personal or shared sessions in this lesson.

| Command or control | Meaning | Safe interpretation |
|---|---|---|
| `tmux new -s lab-job` | New named session (default socket unless selected) | Create once after confirming name and isolation |
| `tmux new-session -d -s NAME` | Create detached session | Does not prove a workload was launched |
| `tmux ls` | List sessions on selected server | Session presence, not job success |
| `tmux has-session -t '=lab-job'` | Test exact session name | Nonzero may mean absent or unavailable server; inspect errors |
| `tmux attach -t '=lab-job'` | Attach to existing session | Reconnect, not start a new workload |
| Ctrl-b then d | Detach (default prefix) | Returns to outside shell; not workload cancellation |
| Ctrl-b then c | Create window | State change; use only in owned session |
| `tmux list-panes -t '=lab-job:'` | Inspect pane metadata in current window | Pane PID is not necessarily worker PID |
| `tmux list-windows -t '=lab-job'` | Inspect windows | Inspect all relevant windows before cleanup |
| `tmux capture-pane -p -t PANE` | Print pane screen/scrollback as selected | May expose secrets, bounded authorized inspection only |
| `tmux kill-session -t '=lab-job'` | Destroy selected session | Potentially disruptive; only after confirming own idle session |

The `=` target syntax requests an exact session name on supporting versions; without it a partial match may select an unintended session. Confirm the version and target semantics; do not proceed if unsupported. Avoid `new -A` in this exercise: it can silently create a new session when you intended to recover an old one. Avoid `attach -d`, which can detach another client. Do not use `kill-server`, broad `pkill`, `killall`, `kill-session -a`, or send arbitrary keys to panes. `remain-on-exit` can preserve dead panes in supporting versions, and `pane_dead_status` can expose the pane program's status; if the pane program is a shell that remains running, this is not the last child command's status. Do not change global configuration to obtain that evidence.

## 6. Build the bounded synthetic job and private run workspace

The roadmap's original demonstration, run only within the approved lab pane, is a five-step loop. Each `sleep 2` represents work between progress records; there is no ML computation. A bare loop is useful for observation, but it does not explicitly preserve every failure or provide a durable completion record. In the guarded version below, each step checks printing and sleeping, the command is time-limited, and the final output is independently checked. One run directory identifies one launch. Create it only once; an existing directory is a stop condition, not permission to delete or restart it.

On S (or the disposable local fallback), create a fresh workspace. The workspace is under the ordinary account's private, verified home directory; no preexisting workload is modified. Record the exact absolute path privately for later reconnect. Stop if HOME is not the approved home, if free disk/quota is insufficient for a tiny synthetic run, or if the filesystem is not suitable for exclusive directory creation. A home directory that happens to be owned by your user is not independent authorization.

```bash
# Execute in the selected disposable account, after admission checks.
unset JOB_LAB
if [[ $(id -u) == 0 || ! -d $HOME || -L $HOME || ! -O $HOME ]]; then
    printf 'STOP: unsuitable lab account or home\n' >&2
    false
else
    umask 077
    if JOB_LAB=$(mktemp -d "$HOME/linux-net-job.XXXXXXXX"); then
        printf 'Record this private job path: %s\n' "$JOB_LAB"
        stat -c 'owner=%u mode=%a' -- "$JOB_LAB"
    else
        printf 'STOP: workspace creation failed\n' >&2
        false
    fi
fi
```

Do not continue unless a fresh `0700` directory owned by your account was actually created. Save the following exact script as `job.sh` in that directory with an approved text editor and mode `0600` (use `bash job.sh`, not executable permission). Do not overwrite any existing file. Read the full script first. It runs only with two fixed modes, `success` and `fail`. The root guard and private-path check are defense in depth, not a sandbox. Use a dedicated workspace inaccessible to untrusted processes; the check is not designed to defeat concurrent malicious same-account modification.

```bash
#!/usr/bin/env bash
# job.sh — invoke from the fresh private JOB_LAB directory.
set -u
umask 077
set -o noclobber
if [[ $(id -u) == 0 || $# != 1 ]]; then
    printf 'STOP: ordinary account and one mode required\n' >&2
    exit 64
fi
case $1 in
    success|fail) mode=$1 ;;
    *) printf 'STOP: unsupported mode\n' >&2; exit 64 ;;
esac
root=$(pwd -P) || exit 70
if [[ $root != "$HOME"/linux-net-job.* || ! -O $root ||
      $(stat -c %a -- "$root") != 700 || -L $PWD ]]; then
    printf 'STOP: not an owned private job workspace\n' >&2
    exit 73
fi
# Exclusive claim: existing run directory means no new launch.
run="$root/run-$mode"
mkdir -- "$run" || exit 73
cd -- "$run" || exit 70
printf '%s\n' 'step=1' 'step=2' 'step=3' 'step=4' 'step=5' > expected.log || exit 74
date -u +%Y-%m-%dT%H:%M:%SZ > start.utc || exit 74
printf '%s\n' "$$" > wrapper.pid || exit 74
# Fixed reviewed program text; only the enumerated mode is data.
if timeout -k 1s 20s bash --noprofile --norc -c '
    for i in 1 2 3 4 5; do
        printf "step=%s\n" "$i" || exit 8
        if [[ $1 == fail && $i == 2 ]]; then
            printf "synthetic failure at step 2\n" >&2
            exit 7
        fi
        sleep 2 || exit 9
    done
' bash "$mode" > job.log 2> job.err; then
    rc=0
else
    rc=$?
fi
printf '%s\n' "$rc" > worker.status || exit 74
date -u +%Y-%m-%dT%H:%M:%SZ > end.utc || exit 74
if cmp -s -- expected.log job.log; then
    verified=0
else
    verified=$?
fi
printf '%s\n' "$verified" > compare.status || exit 74
if (( rc == 0 && verified == 0 )); then
    printf '%s\n' 'completed=verified' > completed || exit 74
    exit 0
fi
if (( rc != 0 )); then exit "$rc"; fi
exit 65
```

The deadline belongs to the worker launched by the wrapper, not the SSH transport or the tmux server. `timeout` normally reports 124 if it timed out, but that value can also be returned by a command; its escalation may produce 137. The wrapper records the exact status of the invocation, not a claim about every descendant or every possible external effect. An interrupted wrapper may leave a directory, partial log or incomplete status record and no valid marker. It must be investigated as unknown. The simple marker is written only after the worker returned 0 and `cmp` found the expected output; it is not a transactional database or crash-durability guarantee. No fsync, storage replication or atomic multi-file commit is claimed. Verify all records and output independently after reconnect. The failure variant emits step 1 and step 2 then status 7 before any later step. The wrapper returns 73 for an unclaimable directory, 64 for invalid inputs, 74 for a record-write failure, 65 for output mismatch after nominal worker success. These are local conventions, not universal system meanings. A successful shell prompt is not a substitute for this evidence.

## 7. Conditional remote tmux workflow: launch, detach and reconnect

Use Tier C only after the admission checks in §4; Tier B runs the same tmux operations locally. The following workflow changes only the fresh owned workspace and a dedicated tmux server. Keep the job workspace and socket path in a private note; variables do not automatically survive a new SSH shell. A dedicated socket path inside the new private directory avoids collisions with default tmux sessions. UNIX-domain socket paths have implementation-dependent length limits; choose a suitably short approved lab home path, otherwise stop. Do not fall back to a shared/default socket on error. Verify `$JOB_LAB` again before invoking the following command. The original roadmap command `tmux new -s lab-job` is preserved as the operation; `-S` scopes it to the isolated lab server. `-f /dev/null` selects an empty alternative configuration file for the new isolated server (version-specific behavior; review installed manual and any applicable system startup configuration first). No existing server configuration is modified. Review the dedicated account’s default shell and startup files too; a separate socket does not isolate arbitrary shell startup commands.

```bash
# Conditional Tier B/C: same shell as successful workspace preparation.
# Stop on any failed check; do not reuse an existing socket.
if [[ -n ${JOB_LAB:-} && -d $JOB_LAB && ! -L $JOB_LAB && -O $JOB_LAB &&
      $(stat -c %a -- "$JOB_LAB") == 700 && -f $JOB_LAB/job.sh &&
      ! -L $JOB_LAB/job.sh && -O $JOB_LAB/job.sh &&
      ! -e $JOB_LAB/tmux.sock && ! -L $JOB_LAB/tmux.sock && -z ${TMUX:-} ]]; then
    cd -- "$JOB_LAB" && tmux -S "$JOB_LAB/tmux.sock" -f /dev/null new -s lab-job -c "$JOB_LAB"
else
    printf 'STOP: invalid lab workspace, socket or nested session\n' >&2
fi
```

This deliberately creates one named session after checking the socket path is unused. In the attached pane, confirm `pwd -P` is the exact lab directory and use the same ordinary account. Do not paste terminal input into another pane. Run the following once. The success variant has five lines and takes approximately ten seconds, not a real training job. The status display occurs after the wrapper returns; its persistent result records are written independently of that display. Do not use the status of the subsequent `printf` as the job status.

```bash
# In your owned lab pane, after checking the working directory.
if bash --noprofile --norc ./job.sh success; then
    job_rc=0
else
    job_rc=$?
fi
printf 'wrapper exit=%s\n' "$job_rc"
```

As soon as the job starts, detach using the configured prefix followed by d (default Ctrl-b, then d). Verify that the prompt returns to the outer server shell. Record the detached session name, server label and run identifier. Close the SSH connection normally with `exit` from that outer shell, not from the pane. Do not disconnect by modifying networking. Because the job is intentionally short, it may complete before reconnection; that is acceptable if evidence shows the same session and run and all steps, but it does not prove the job was still executing at the precise moment of reconnect. If it completes before detach, record that limitation and do not automatically relaunch. For evidence of progress across disconnection, plan the interaction promptly and use a fresh independently authorized run only after resolving the original state. No duplicate job in the same run directory.

Reconnect through the same verified SC04 procedure and the same account. Recover the recorded absolute workspace path from your private notes. Set `JOB_LAB` explicitly to that exact path in the new shell (do not use globbing, guess a directory, or copy a literal placeholder). Revalidate its ownership, mode, path and actual socket. Do not invoke `new` if `ls` fails. Missing socket, failed `has-session`, unexpected user/host, or another client are stop conditions. In local Tier B, detach, leave the terminal normally and use a fresh terminal on the same host; remote SSH recovery remains pending.

```bash
# Conditional Tier B/C: JOB_LAB is the exact revalidated recorded path.
if [[ -n ${JOB_LAB:-} && -d $JOB_LAB && ! -L $JOB_LAB && -O $JOB_LAB &&
      $(stat -c %a -- "$JOB_LAB") == 700 && -S $JOB_LAB/tmux.sock &&
      ! -L $JOB_LAB/tmux.sock && -O $JOB_LAB/tmux.sock && -z ${TMUX:-} ]]; then
    if tmux -N -S "$JOB_LAB/tmux.sock" ls &&
       tmux -N -S "$JOB_LAB/tmux.sock" has-session -t '=lab-job'; then
        tmux -N -S "$JOB_LAB/tmux.sock" list-clients -t '=lab-job'
        tmux -N -S "$JOB_LAB/tmux.sock" list-windows -t '=lab-job'
        tmux -N -S "$JOB_LAB/tmux.sock" list-panes -t '=lab-job:' \
            -F '#{pane_id} #{pane_pid} #{pane_current_command} #{pane_dead}'
        # Only attach after personally reviewing ownership and client state.
    else
        printf 'STOP: session unavailable; reconcile job records\n' >&2
    fi
else
    printf 'STOP: workspace or socket not validated\n' >&2
fi
```

After review, run `tmux -N -S "$JOB_LAB/tmux.sock" attach -t '=lab-job'` to reconnect to that exact session. Confirm it is the same pane and original run, not a new empty shell. If there is no known session, inspect the recorded job state rather than creating another. The following is illustrative, not observed output:

```text
[detached (from session lab-job)]
lab-job: 1 windows (created ...)
%0 12345 bash 0
wrapper exit=0
```

The pane ID, PID and timestamp will differ; a pane PID is the process started in that pane (often the shell), and current-command metadata can be incomplete or stale. Never treat the pane PID as a universal worker PID or use it as a kill target. The last `wrapper exit=0` is only one clue; the evidence files establish the required independent check.

## 8. Progress, process identity and independent result verification

A log is an observation channel, not a process monitor. A stopped log could indicate buffered output, a waiting process, a blocked write, a completed command or failure. A line appearing late may reflect buffering rather than actual slow training. The synthetic loop prints to a file, but real Python programs may buffer output when stdout is redirected. Later Python lessons can teach explicit flushing or `python -u`; neither option proves job health. Use UTC timestamps for correlation, and a monotonic clock for measuring elapsed durations if a measurement is needed. Do not modify the system clock. The wrapper's `start.utc` and `end.utc` are wall-clock observations, not a guarantee of monotonic time or synchronization across hosts.

Inspect only the owned private run, once after launch and once after reconnect. In a second authorized server terminal or after the pane returns, inspect the exact directory. `tail -n 5` is bounded; avoid an indefinite `tail -f` and avoid reading unrelated logs. The run directory and its expected files must be ordinary owned, non-symlink entries. Do not treat arbitrary file contents as shell commands; do not `source` status files. If evidence looks altered or incomplete, stop. The simple demonstration assumes a single trusted writer, no concurrent modifications and small, known synthetic files. Real workloads need bounded structured log rotation, monitoring and a trusted result store.

```bash
# Local or remote: after confirming the exact private JOB_LAB path.
if [[ -n ${JOB_LAB:-} && -d $JOB_LAB && ! -L $JOB_LAB && -O $JOB_LAB &&
      $(stat -c %a -- "$JOB_LAB") == 700 ]]; then
    run="$JOB_LAB/run-success"
    if [[ -d $run && ! -L $run && -O $run ]]; then
        if [[ -f $run/job.log && ! -L $run/job.log && -O $run/job.log ]]; then
            tail -n 5 -- "$run/job.log"
        fi
        if [[ -f $run/wrapper.pid && ! -L $run/wrapper.pid && -O $run/wrapper.pid ]]; then
            IFS= read -r candidate < "$run/wrapper.pid"
            if [[ $candidate =~ ^[1-9][0-9]{0,8}$ ]]; then
                owner=$(ps -p "$candidate" -o uid=)
                if [[ ${owner//[[:space:]]/} == "$(id -u)" ]]; then
                    ps -p "$candidate" -o pid=,ppid=,pgid=,stat=,etime=,comm=
                fi
            fi
        fi
    else
        printf 'No verified run directory; investigate before launch\n'
    fi
fi
```

The stored wrapper PID is only a hint. PIDs are recycled; after a reboot even familiar numbers may refer to entirely different programs. `ps` returning no matching row is not proof that an earlier job failed; it could have completed. A `ps` row alone is not proof of the same instance. The UID check narrows this read-only query; a PID could still be reused between observations. Before any action verify account, host/boot context, process start identity, command, parent/group relationship and the run record. This exercise never signals the PID read from a file. For a real operational workflow use a stable job identity from the scheduler or supervisor. A pane's shell and a worker can be different processes; `jobs` in a newly opened shell will not list another shell's children.

For completion, the following is an independent check rather than reading the wrapper's expected file as the sole authority. Reconstruct expected bytes directly from the fixed lesson specification. Check all three result files, the worker log and mode, then compare exact bytes. This requires Bash, GNU stat and cmp. Run only after the wrapper has returned or an approved observation has established that the writer has finished. A failed check means **not accepted**; investigate whether the job is running, failed, or its state is unknown.

```bash
# Verify run-success only, in an ordinary account and private workspace.
(
    set -u
    [[ -n ${JOB_LAB:-} && -d $JOB_LAB && ! -L $JOB_LAB && -O $JOB_LAB &&
       $(stat -c %a -- "$JOB_LAB") == 700 ]] || exit 73
    run="$JOB_LAB/run-success"
    [[ -d $run && ! -L $run && -O $run && $(stat -c %a -- "$run") == 700 ]] || exit 73
    for f in worker.status compare.status completed job.log job.err; do
        [[ -f $run/$f && ! -L $run/$f && -O $run/$f &&
           $(stat -c %a -- "$run/$f") == 600 ]] || exit 65
    done
    printf '0\n' | cmp -s - "$run/worker.status" || exit 65
    printf '0\n' | cmp -s - "$run/compare.status" || exit 65
    printf 'completed=verified\n' | cmp -s - "$run/completed" || exit 65
    printf '%s\n' step=1 step=2 step=3 step=4 step=5 | cmp -s - "$run/job.log" || exit 65
    [[ ! -s $run/job.err ]] || exit 65
    wc -l -c -- "$run/job.log"
    sha256sum -- "$run/job.log"
    printf 'ACCEPT: all five steps and recorded results match\n'
)
```

The pipelines use a small fixed printf and compare exact bytes; the comparison result is the last process status. If modifying to use a potentially failing producer, preserve its status too (e.g. Bash `pipefail` and immediate component-status capture). A digest printed from the observed file is a fingerprint for evidence, not independent proof unless compared with a trusted expected digest or exact reference. The independent `cmp` supplies that reference here. Count alone would accept repeated or out-of-order steps. The expected success log is exactly 35 bytes (each `step=N` is six ASCII bytes plus newline), five lines, no blank lines. Illustrative success output:

```text
5 35 .../run-success/job.log
<digest computed by sha256sum> .../run-success/job.log
ACCEPT: all five steps and recorded results match
```

Do not submit an absolute private path, actual PID or raw unrelated session output in public evidence. Record a stable synthetic run label, the session/pane identity in redacted form, start/end UTC, five exact steps, wrapper/worker/compare statuses, expected/observed size, digest and whether a new client attached to the original session. If reconnect occurs after completion, distinguish session continuity from observed live progress. A screenshot is supplemental, not sufficient. Report any missing evidence honestly. If file size is not bounded by the known fixture, do not use these commands indiscriminately on real multi-gigabyte logs.

## 9. Controlled failure and cleanup

Once the success run is fully resolved and no worker remains, use an independent failure run inside a separate pane or window of your owned tmux session. Create a window only if your instructor approves, using the configured prefix then c, verify its working directory is the exact `JOB_LAB` and confirm the expected ownership. If tmux is unavailable, execute the same failure variant in the local fallback. No unrelated workload is interrupted. The following is a finite state-changing operation in a private directory; no production mutation.

```bash
# In the approved workspace, no other lab job running.
if bash --noprofile --norc ./job.sh fail; then
    job_rc=0
else
    job_rc=$?
fi
printf 'wrapper exit=%s\n' "$job_rc"
printf 'recorded worker status: '
cat -- run-fail/worker.status
printf 'recorded comparison status: '
cat -- run-fail/compare.status
if [[ ! -e run-fail/completed && ! -L run-fail/completed ]]; then
    printf 'No completion marker\n'
fi
```

Expected failure: worker and wrapper return 7, comparison returns 1, log consists of `step=1` and `step=2` (14 bytes), stderr reports a synthetic failure, no completion marker, shell may remain available. This is intentional; do not treat failure as successful training or re-run blindly. A success marker can be stale in an unsafe reused workspace; our exclusive directory claim prevents this particular problem. The exact status recorded for an actual timeout, signal or failed I/O may differ. Missing records imply uncertainty, not automatic failure or retry eligibility.

For a deliberate cancellation demonstration, no extra job is required. Discuss a hypothetical ongoing job and identify its owned pane. A real interactive foreground program normally receives SIGINT from Ctrl-c through its terminal's foreground process group; a wrapper or timeout may use a separate process group, the program may catch/ignore it, and a detached shell may not have the expected foreground process. Do not send Ctrl-c to an unknown pane or assume that killing a wrapper kills every descendant. For real jobs use the application's or scheduler's approved cancellation/checkpoint mechanism and verify its terminal result. Do not deliberately cancel this 10-second demonstration just to create a fault, and do not reboot or cause resource exhaustion. If the bounded job unexpectedly outlives its expected interval, use approved console/administrator evidence; do not launch duplicates.

After both runs finish, retain the minimal synthetic evidence. Inside each owned idle pane, exit its shell normally; this may remove a pane/window/session. If more than one pane exists, inspect each relevant window and verify no useful workload remains. If the isolated session remains and it is your session alone, the roadmap's alternative is `tmux -N -S "$JOB_LAB/tmux.sock" kill-session -t '=lab-job'` after checking exact socket and session identity, attached clients and absence of running work. This destroys session windows/panes where no other sessions keep them; it can affect programs, so normal idle-shell exit is preferred. Do not use `kill-server` even in an apparently dedicated environment, and do not close another client's session. No broad process-name matching or global termination. Verify the session has disappeared (or the isolated server no longer exists), and inspect the exact owned job records and process evidence. If a socket remains but no verified server, do not remove it while the state is unknown. A session disappearing does not prove that all descendant workloads have stopped; escalate if ownership or status is uncertain.

Retain only necessary private evidence in `JOB_LAB` until assessment is complete. After reviewing the exact disposable paths and confirming no live job/socket, remove only the known synthetic files using the earlier filesystem-management procedures, or destroy the disposable VM according to the approved lab policy. Do not use a wildcard or recursive removal on an unverified variable. Do not delete a real checkpoint or other user's data. Backup of actual valuable files is not needed for these new synthetic records; preserve any baseline/recovery access and never replace it. A new attempt requires its own authorized workspace and separate run label after reconciliation.

## 10. Local fallback: executable evidence experiment

When SSH or tmux is unavailable, use the exact §6 `job.sh` and the independent verification block in §8 locally, as an ordinary account. This can establish finite job execution, result recording and duplicate-launch behavior, but it cannot demonstrate SSH disconnect survival, PTY continuity, tmux session persistence or server policy. If local tmux exists, run Tier B first; mark the remote gate pending. The optional verification driver below uses the same actual Bash wrapper twice, on a fresh private temporary workspace under the approved home. It observes the success wrapper while a second local observer exits, then attempts a duplicate launch and waits for the original result. The observer is not a tmux client; no detach, disconnection or remote connection is simulated as if it were real. It then checks the failure case. The two worker runs are sequential; the second wrapper invocation during success immediately refuses the existing run directory. Run the driver only after reviewing it and specifying the exact owned, regular `job.sh` from §6. It requires Python standard library, GNU timeout, cmp and sha256sum. Do not run on a shared account or with root. No packages, network, GPU or paid compute.

Save as `verify_job.py` in the original private workspace. Invoke `python3 verify_job.py "$JOB_LAB/job.sh"` from that workspace. This driver copies only the reviewed script to its own fresh directory; temporary files are removed normally. The actual Bash wrapper has its own bounded worker. The driver waits up to 24 seconds for an already bounded worker, and if unexpected termination or timeout occurs, it reports failure and retains the private test workspace instead of deleting active evidence. A manual operator must reconcile it; never automatically kill an unknown process. A process wrapper deadline is not a proof of all-descendant termination. Read the code before use; its checks are for synthetic data only.

```python
import hashlib
import os
import pathlib
import shutil
import stat
import subprocess
import sys
import tempfile
import time

if os.geteuid() == 0 or len(sys.argv) != 2:
    raise SystemExit("ordinary account and reviewed job.sh path required")
home = pathlib.Path.home().resolve()
source = pathlib.Path(sys.argv[1])
if (source.is_symlink() or not source.is_file() or
        source.stat().st_uid != os.getuid() or
        source.stat().st_size > 8192 or source.name != "job.sh" or
        source.parent.is_symlink() or source.parent.stat().st_uid != os.getuid() or
        source.parent.resolve().parent != home or
        not source.parent.name.startswith("linux-net-job.") or
        stat.S_IMODE(source.parent.stat().st_mode) != 0o700):
    raise SystemExit("unapproved script source")
os.umask(0o077)
work = pathlib.Path(tempfile.mkdtemp(prefix="linux-net-job.", dir=home))
env = {"PATH": "/usr/bin:/bin", "HOME": str(home), "LC_ALL": "C"}
script = work / "job.sh"
script.write_bytes(source.read_bytes())
checks = 0

def check(condition, label):
    global checks
    if not condition:
        raise AssertionError(label)
    checks += 1
    print("PASS:", label, flush=True)

def command(*args):
    return subprocess.run(args, cwd=work, env=env, capture_output=True,
                          timeout=3, check=False)

def content(path):
    return path.read_bytes()

expected = b"step=1\nstep=2\nstep=3\nstep=4\nstep=5\n"
short = b"step=1\nstep=2\n"
finished = False
try:
    check(stat.S_IMODE(work.stat().st_mode) == 0o700, "private workspace")
    check(work.stat().st_uid == os.getuid(), "workspace owner")
    check(command("bash", "-n", "job.sh").returncode == 0, "wrapper syntax")
    start = time.monotonic()
    original = subprocess.Popen(["bash", "--noprofile", "--norc", "./job.sh", "success"],
                                cwd=work, env=env, stdin=subprocess.DEVNULL,
                                stdout=subprocess.DEVNULL, stderr=subprocess.DEVNULL)
    run = work / "run-success"
    # Wait a short bounded interval for actual progress, not a fixed timing claim.
    until = time.monotonic() + 3
    while time.monotonic() < until:
        if (run / "job.log").is_file() and content(run / "job.log").startswith(b"step=1\n"):
            break
        if original.poll() is not None:
            break
        time.sleep(0.05)
    check(original.poll() is None, "original wrapper still running")
    check(content(run / "job.log").startswith(b"step=1\n"), "first step observed")
    check(content(run / "wrapper.pid") == f"{original.pid}\n".encode(), "actual wrapper PID record")
    observed = command("ps", "-p", str(original.pid), "-o", "pid=")
    check(observed.returncode == 0 and observed.stdout.strip() == str(original.pid).encode(),
          "scoped process observation")
    # The ps observer has exited; this is not SSH/tmux detachment.
    check(original.poll() is None, "original alive after observer exit")
    check(not (run / "completed").exists(), "no early completion marker")
    duplicate = command("bash", "--noprofile", "--norc", "./job.sh", "success")
    check(duplicate.returncode == 73, "duplicate directory claim refused")
    check(content(run / "wrapper.pid") == f"{original.pid}\n".encode(), "original identity record unchanged")
    rc = original.wait(timeout=24)
    elapsed = time.monotonic() - start
    check(rc == 0, "success wrapper exit")
    check(content(run / "worker.status") == b"0\n", "success worker status")
    check(content(run / "compare.status") == b"0\n", "success comparison status")
    check(content(run / "completed") == b"completed=verified\n", "success marker")
    check(content(run / "job.log") == expected, "exact five steps without duplicates")
    check(content(run / "job.err") == b"", "empty success stderr")
    check(stat.S_IMODE((run / "job.log").stat().st_mode) == 0o600, "private log")
    digest = hashlib.sha256(expected).hexdigest()
    sha = command("sha256sum", str(run / "job.log"))
    check(sha.returncode == 0 and sha.stdout.split()[0].decode() == digest,
          "independent expected SHA-256")
    check(command("cmp", "-s", str(run / "expected.log"), str(run / "job.log")).returncode == 0,
          "actual cmp success")
    baseline = {p.name: content(p) for p in run.iterdir() if p.is_file()}
    repeated = command("bash", "--noprofile", "--norc", "./job.sh", "success")
    check(repeated.returncode == 73, "completed run cannot be relaunched")
    check(all(content(run / name) == data for name, data in baseline.items()),
          "completed evidence preserved")
    failed = subprocess.Popen(["bash", "--noprofile", "--norc", "./job.sh", "fail"],
                              cwd=work, env=env, stdin=subprocess.DEVNULL,
                              stdout=subprocess.DEVNULL, stderr=subprocess.DEVNULL)
    fail_rc = failed.wait(timeout=24)
    bad = work / "run-fail"
    check(fail_rc == 7, "intentional failure wrapper status")
    check(content(bad / "worker.status") == b"7\n", "recorded failure status")
    check(content(bad / "compare.status") == b"1\n", "failed log comparison")
    check(content(bad / "job.log") == short, "only two steps emitted")
    check(content(bad / "job.err") == b"synthetic failure at step 2\n", "exact failure diagnostic")
    check(not (bad / "completed").exists(), "no false completion marker")
    check(command("cmp", "-s", str(bad / "expected.log"), str(bad / "job.log")).returncode == 1,
          "actual cmp mismatch")
    check(all(content(run / name) == data for name, data in baseline.items()),
          "failure run did not change success records")
    print(f"success bytes={len(expected)}; sha256={digest}; elapsed={elapsed:.3f}s")
    print(f"duplicate=73; success={rc}; failure={fail_rc}; failure bytes={len(short)}")
    finished = True
finally:
    if finished:
        # Only the fresh directory created by this driver, after both children returned.
        shutil.rmtree(work)
    else:
        print(f"STOP: inspect private workspace {work}; do not retry unknown state", file=sys.stderr)
check(not work.exists(), "normal owned workspace cleanup")
print(f"{checks} checks passed; actual LOCAL Bash jobs only; no SSH or tmux")
```

This driver is intentionally not a generic process manager, authorization parser or monitoring agent. Its expected success and failure bytes are independently specified. The measured elapsed time is a local monotonic observation of one wrapper run including overhead, not remote training throughput. Running a temporary local observer and seeing the original process continue does not establish PTY persistence. If the tool or runtime is absent, review the diagrams and supplied expected records and mark the unavailable practical skill pending. Never fabricate a transcript.

## 11. Recover from interrupted access without duplicating work

A job launch is a mutation: it consumes resources, may create artifacts and may change external state. An SSH failure after submitting a command does not prove that the command never began. An automatic second launch can produce duplicate preprocessing, inconsistent checkpoints, two writers to the same model path, repeated API calls or unnecessary GPU charges. Even in this tiny example a second launch would invalidate the evidence of exactly five steps. The wrapper refuses to reuse an existing run directory, but that protection is local to that directory; it does not prevent a second launch in a new directory or on a second host. A real distributed job needs an authoritative unique run identity and a concurrency/idempotency mechanism appropriate to its storage and scheduler. Do not generalize `mkdir` into a distributed transactional lock.

Use this decision process when the SSH connection disappears. All scenarios below are illustrative; no disconnection or host failure is deliberately induced.

```text
Lost access to session
         |
         v
Independently verify intended server and account
         |  host mismatch/unavailable -> STOP, escalate, preserve uncertainty
         v
Check exact recorded socket, session and job/run identity
         |
         +-- same session exists -> inspect same pane, status and log
         |
         +-- session missing ----> inspect durable records and authorized
                                    process/scheduler evidence independently
         |
         v
Classify job outcome
   | running -> observe original, no duplicate launch
   | success + independently verified output -> accept original, no restart
   | failure with known status -> reconcile partial results, decide recovery
   | unknown -> preserve evidence; seek owner/console/scheduler confirmation
         |
         v
Only after authoritative reconciliation and approval:
choose validated checkpoint restart OR fresh isolated attempt
```

| Observation | Supported conclusion | What to do next |
|---|---|---|
| Existing session and known wrapper still running | Session and observed process exist | Check bounded progress; avoid duplicate launch |
| Session and shell alive, worker status 7 | Recorded worker invocation failed | Inspect synthetic stderr, compare partial log, no success marker |
| Session gone, exact success records valid | Original run has evidence of completion | Verify independent output and run identity; session recovery unnecessary |
| Session gone, two log lines, no final status | Work started, outcome unknown | Reconcile with authorized process evidence; no automatic retry |
| PID file exists but PID now belongs to another process | Numeric identity reused or stale | Do not signal or claim recovery; verify independent job identity |
| Status 0 but missing marker or log mismatch | Worker may report success, verification incomplete | Reject output, preserve state and investigate |
| Successful marker but wrong run ID or stale files | Marker not tied to intended run | Reject until independent provenance established |
| Host key unexpectedly changed on reconnect | Server identity gate failed | Stop and escalate through independent verification, do not weaken checking |
| Disk full or host reclaimed | Resource or infrastructure failure hypothesis | Consult authorized owner/scheduler records; reconcile storage and costs |

A reliable recovery runbook first identifies what is still unknown. It records bounded, redacted evidence with an explicit source (client, server, pane, wrapper, log or scheduler). It does not infer cause from one symptom. Use approved service and process inspection from the previous module, and later SC08 for log correlation. Do not collect unrestricted system journals or other users' process arguments. If there is no trustworthy evidence of the original run's final state, remain blocked. An authorized retry is a distinct operational decision with a defined run ID, stable input and output isolation, not simply pressing the up-arrow.

## 12. Checkpointing and durable training recovery awareness

A terminal multiplexer protects interaction continuity, not algorithm state. A checkpoint is a deliberately saved snapshot of the data needed to restart a workload from an agreed boundary. For a training job the state may include model weights, optimizer state, learning-rate scheduler state, epoch or step, random-number generator state, data-sampler position, configuration, code and dataset versions. The exact required fields depend on the framework and training algorithm. A weights-only artifact may be adequate for inference or a deliberate fine-tuning start, but not for exact training continuation. Restoring an incomplete state may change future results. Distributed recovery, reproducibility and fault tolerance belong to later ML and systems stages; do not implement or assume them here.

The following is a paper model, not a runnable checkpoint format or actual ML state. Suppose a five-step job saves validated state after each second completed step. At step 3 the process is lost. The last confirmed checkpoint is step 2. If the checkpoint is complete, compatible and independently validated, an approved restart begins at the next unfinished step, 3. A progress log of step 3 is not necessarily proof the step committed. If step 3 had an external side effect before the crash, a retry may duplicate it unless that operation is idempotent or its outcome is reconciled. In the synthetic loop the steps are only printed, but actual pipeline writes require explicit recovery semantics.

```text
Step 1 ---- Step 2 ---- Step 3 ---- Step 4 ---- Step 5
               |          X            |
               |       process loss    |
         checkpoint A              planned checkpoint B
         independently valid       not yet produced
               |
               +-- approved restart from boundary after step 2
```

A robust checkpoint workflow chooses a new staging name, writes the required state, checks completeness and metadata, validates an appropriate trusted checksum or manifest, then publishes a new version without replacing the last known-good checkpoint prematurely. Depending on requirements the application may use atomic replacement, fsync for file and directory durability, storage replication and consistent multi-file coordination. Those are separate engineering mechanisms with filesystem and failure-model assumptions; a successful rename or digest match alone does not guarantee survival of storage or host loss. An approved backup or durable storage independent of the lost instance may be needed. Do not deserialize an untrusted checkpoint, because some serialization formats can execute code on loading; use the framework's appropriate safe loading mechanism and trusted provenance. No real model or checkpoint file is downloaded, loaded or generated in this lesson.

| Technique | Main responsibility | Limits |
|---|---|---|
| tmux | Interactive session persistence and operator reattachment | Depends on host, policy and server lifetime |
| Job log | Progress and diagnostic evidence | May be incomplete, buffered or lost |
| Explicit result record | Terminal status and independently verified output | Needs durable, trustworthy storage and run identity |
| Checkpoint | Application-defined restart state | Must validate compatibility and integrity |
| Scheduler / supervisor | Job identity, admission, lifecycle and resource policy | Recovery depends on configured behavior and workload semantics |
| Backup / durable artifact store | Preserve selected data across failure domains | Needs restore verification, access policy and retention |

For small authorized experiments, tmux may be simpler than establishing a scheduler. For long, expensive, shared or distributed workloads, use the organization's approved scheduler or orchestrator, with resource limits, structured logging, persistent outputs and checkpoint policy. A tmux session should not be used to evade queue, accounting, session cleanup or security requirements. A live process in tmux still consumes resources and can still incur cloud charges after the user disconnects. Killing a tmux client or closing a browser does not deallocate an instance. A scheduler can also fail or preempt a job; it is not a substitute for application state management.

## 13. Resource estimates, troubleshooting and engineering use cases

The synthetic job performs five sleeps of two seconds. Nominal sleeping duration is `5 × 2 = 10 s`, excluding setup, scheduling, I/O and verification. The failing variant sleeps once then exits at step 2: approximately two seconds of sleep, not four. The worker deadline is 20 seconds with one-second kill-after grace, so the nominal upper wrapper budget for that worker is 21 seconds excluding overhead; this is not a hard real-time or all-descendant termination guarantee. No GPU or paid API is involved. Only a few hundred bytes of records are required for this exercise; filesystem blocks may consume more than logical size. The log contains five lines of seven bytes = 35 bytes. The failed log contains two lines = 14 bytes, leaving three expected steps or 21 bytes missing. Exact comparison distinguishes the missing lines from same-size corruption or repetition.

For illustration, consider a training job with 100 steps, each averaging 30 seconds. Estimated compute duration is `100 × 30 = 3,000 s = 50 min`. With checkpoints every ten steps and a valid checkpoint after step 40, a failure after step 47 may require redoing seven completed steps (and any interrupted in-progress step). Seven steps cost `7 × 30 = 210 s = 3.5 min` under this simplified constant-duration assumption. Without a usable checkpoint, a full restart could require redoing 47 completed steps (`1,410 s = 23.5 min`), but the actual loss depends on recorded boundaries. More frequent checkpoints reduce potential lost computation but add storage writes and time. If each full checkpoint is 2 GiB and three are retained, logical storage is `2 × 3 = 6 GiB`, before staging/backup overhead. A hypothetical server costing 10 accounting units per hour for two hours consumes 20 units even if an operator disconnects; an accidental duplicate identical job on a second billed server doubles the modeled cost to 40. These are theoretical resource models, not observed performance, price quotations or a billing guarantee.

| Environment / issue | What to inspect | What not to assume |
|---|---|---|
| Native Linux | Actual tmux version, account policy, process/log state | All distributions have the same policy |
| Disposable VM | VM lifecycle, storage, namespace, server identity | Host suspend/reboot preserves state |
| WSL | Instance lifecycle and Windows shutdown behavior | tmux guarantees persistence after WSL stops |
| Container | Main process lifecycle, cgroup, mounted storage | Pane survives container replacement |
| Managed compute | Job allocation, quota, approved scheduler, billing state | Disconnect or session exit releases allocation |
| Shared server | Owner-approved job and socket, policy and resource limits | Other users' sessions can be inspected or killed |
| Large output | Retention, redaction, buffering and disk space | More verbose logs prove correctness |

Engineering applications: a data engineer runs a bounded preprocessing test and verifies the file count; a DevOps engineer runs a reviewed build and records the result; an SRE uses a dedicated observation session without changing service state; an ML engineer reconnects to a short authorized training trial and inspects known run output; an MLOps engineer correlates an immutable run manifest, checkpoints and a scheduler identifier. GenAI and agent engineering use these same principles for finite evaluation or batch inference jobs, with explicit request caps, idempotent job submission and approved compute. This lesson does not provision such systems. The practical workload is intentionally CPU-light and does not rely on real inference, paid API usage, a GPU or a model framework.

Common mistakes: creating a new same-named session instead of finding the old one; confusing a session with a job; using `jobs` from a new shell to infer remote state; relying on screen output instead of result files; trusting a PID without checking instance identity; using `tee` and reading only the final pipeline command's status; accepting a marker without verifying its run; relaunching an unknown mutation; changing logind to force persistence; or closing an SSH client and assuming charges have stopped. The safe response is to establish the actual boundary, record the evidence and only then choose a corrective action.

## 14. Guided activities and independent mastery assessment

### Guided learning sequence (eight activities)

1. **Map objects.** Draw C and S, outer SSH PTY, tmux client/server, pane PTY, shell and worker. Label which disappears at detach, and why log and checkpoint differ. Use the diagram in §2 to check your reasoning.
2. **Admission and tool check.** Run the read-only §4 check. Select Tier A, B or C and write why. In Tier C review exact host/account, strict trust, authorization, local/private path and approved console. Stop on an unexpected identity.
3. **Create a private workspace.** Follow §6 once. Record the exact path, mode, owner and reviewed script. Ensure no existing socket/run. Predict the worker's two possible outcomes before executing.
4. **Launch and detach.** In Tier B/C create the isolated session and run success once. Record the session/pane/run identity, detach with configured prefix, leave the outer terminal normally (SSH logout in Tier C). In Tier A execute the wrapper or §10 driver and label the result local-only.
5. **Reconnect and observe.** In Tier B/C reconnect to the original server and session. Record whether the job was actually active when disconnected/reconnected; a completed job can still have the same surviving session. Inspect bounded log and scoped process evidence. In Tier A, verify observer exit and duplicate rejection with the driver. Do not claim live SSH/tmux evidence.
6. **Verify completion.** Run the §8 independent success verifier once the writer is finished. Compare expected five distinct ordered steps, statuses and exact bytes; write the digest and result, not raw host or credential details.
7. **Failure and lifecycle.** Once success is resolved, run fail in separate owned pane/window or local fallback. Record status and missing marker, distinguish live shell from failed child, and compare logs. Discuss cancellation and missing-state scenarios without signaling unrelated processes, inducing disconnect, OOM or reboot.
8. **Cleanup and recovery plan.** Resolve all work, exit only owned idle panes/session, verify no owned test workload remains, retain private bounded evidence, then clean known synthetic files when assessment permits. Draw a checkpoint/restart decision and explain when a scheduler is required. Mark every untested skill pending.

### Independent exercises (attempt before requesting review)

Perform paper reasoning where the required tools or approval are absent. Do not execute unapproved network operations or create extra jobs automatically. For any practical variant use a newly authorized private workspace and resolve the earlier run first. Do not use the guided outputs as a substitute for your own evidence.

1. Draw the process/terminal and transport relationships for an SSH-connected tmux session with two panes. Identify which components are on each host.
2. Explain the difference between detached session, absent client, missing session, dead pane and finished worker. Give evidence for each.
3. Given a reconnect with an unexpected host-key warning, construct your stop-and-escalate procedure without weakening verification.
4. Create a private evidence schema for host label, session/pane, job ID, UTC start/end, status, log digest and observed completion. Specify fields that should be redacted.
5. Reason about a `tmux ls` result with a session named `lab-job-other` but no exact `lab-job`. Explain how you avoid selecting or creating the wrong session.
6. Predict the final status of a failed producer followed by a successful `tee`. Design a status-capture technique for both components, then validate it locally with harmless fixed commands.
7. Develop a byte-level independent acceptance check for a four-step synthetic variant (paper or separately approved bounded local variant); account for duplicated and reordered lines.
8. Given a worker log of five lines but missing `worker.status`, classify the outcome and state the additional evidence required.
9. Given a nonzero worker status and live pane shell, identify the evidence needed to distinguish a command failure from a session failure.
10. Given a recorded PID now assigned to a different command, propose safe read-only investigation. Explain why a signal would be unsafe.
11. Propose a recovery plan when a server disappears after step 17, with validated checkpoints after steps 5, 10 and 15. Identify unknown mutations before any restart.
12. Calculate compute loss and logical checkpoint storage for a hypothetical 80-step workload, 45 seconds per step, checkpoints every eight steps and two retained 3 GiB checkpoints; consider failure after step 29. State assumptions.
13. Compare tmux, a scheduler and a durable checkpoint store for a short development experiment versus a multi-hour shared training workload. Identify who owns cleanup and billing verification.
14. Design a safe session-termination checklist for an owned idle session with two windows and one completed failed job. Explain what evidence would cause you to stop.
15. Independently complete the original five-step detach/reconnect exercise in Tier C when available, without duplicate launch, and produce a small private evidence report. If blocked, perform Tier A/B only and mark Tier C pending; explain exactly which capabilities are not established.

### Mastery gate and evidence submission

Score your own work only after independent attempt and review. Suggested rubric (20 points): architecture and prerequisites 5; safe authorized operation and exact session identity 4; actual progress, status and independent output verification 5; recovery, checkpoint and resource reasoning 4; private evidence and cleanup 2. The suggested threshold is 16/20 = 80%, with every safety and evidence gate satisfied. A higher conceptual score cannot override a missing remote practical. A failed safety gate requires remediation, not a pass with deduction. Separate statuses: conceptual reviewed, local job verified, local tmux verified if applicable, remote SSH/tmux pending or demonstrated. Learner mastery requires your own evidence, not a supplied example.

Record an original private `session-evidence.md` for your exercise (not a new module deliverable): approved scope and tool versions; host and session labels; exact run label and initial state; detach/reconnect observation; whether work was active at those points; five-step validation and worker/compare/wrapper evidence; failure test; no duplicate launch; cleanup result; unresolved limitations and checkpoint recovery reasoning. Use only redacted synthetic output, not raw private paths or keys. If a required tool is absent, record that blocker instead of fabricated output. This evidence is preparation for Lab 07, not a claim that Lab 07 has been completed.

## 15. Summary and transition

SSH access, tmux session survival, pane state, actual process execution, explicit exit-status evidence and validated durable output are different layers. Detach removes a terminal attachment; reconnect must find the original verified server/session and workload rather than submit a duplicate. A persistent shell can outlive failed work. A missing session does not prove the job was never executed. Checkpointing and scheduler recovery solve different problems from terminal persistence. Protect credentials, bound workloads, maintain exact run identity and verify completion before publishing or restarting. Review the earlier command-line module if shell/process/permission concepts are unclear, and SC04 if verified access is missing. This completes the instructional sequence of SC05. The next scheduled lesson is `SC06-Firewalls-and-Remote-Access-Hardening/28-firewall-basics-ufw-firewalld-and-nftables-awareness.md`; it introduces host firewall awareness without weakening access controls. Do not proceed until the appropriate prerequisite review and authorization are in place.
