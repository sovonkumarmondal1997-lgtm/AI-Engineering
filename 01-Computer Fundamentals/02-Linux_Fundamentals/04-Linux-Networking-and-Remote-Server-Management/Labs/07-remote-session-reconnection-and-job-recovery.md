# Lab 07 — Remote Session Reconnection and Job Recovery

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `04-Linux-Networking-and-Remote-Server-Management/`  
**Location:** `Labs/07-remote-session-reconnection-and-job-recovery.md`  
**Scheduled file:** 44/57  
**Level:** beginner to independent foundational remote workload operations  
**Suggested duration:** 90–150 minutes, excluding VM preparation.

## 1. Purpose and learning outcomes

Imagine an AI engineer launches a training job on an authorized remote Linux workstation. The engineer's laptop disconnects. On reconnection, there are three separate questions: is the terminal session still present, is the training process still running, and has the job produced a valid result? Answering only one of these questions is not enough to decide whether to restart the job.

This lab uses a five-step synthetic training loop. No model, framework, dataset, GPU, external API, real credentials beyond the approved lab SSH identity, or paid compute is needed. You will first create a uniquely identified tmux session on the server. You will run a finite job, detach from tmux, close the SSH connection normally, reconnect, and reattach to the same session. You will independently check progress, job exit status and process identity. You will then run a deliberately failing job in a separate pane and a bounded interruption example. You will preserve the original evidence and clean up only your own session and tasks.

By the end, independently demonstrate that you can:

- Explain the relationships between SSH transport, remote terminal, tmux client/server, pane, shell, process and workload.
- Use a verified private SSH profile and ordinary test account without modifying authentication or network policy.
- Establish a unique named tmux session, record its identity, and reconnect to that same session rather than accidentally creating another.
- Start exactly one primary synthetic workload and record numbered progress, UTC timestamps and its actual exit status.
- Distinguish active, successful, failed, interrupted and unknown workloads even when the terminal pane remains open.
- Recognize incomplete or inconsistent evidence and avoid launching a second training job merely because a connection disappeared.
- Explain the limits of tmux across host failure, OOM, session cleanup and storage loss; design an evidence-led checkpoint restart plan.
- Stop only owned bounded jobs and sessions, preserve useful evidence and verify cleanup.

Completing an illustrative fallback is not equivalent to demonstrating remote reconnection. This is an operations exercise, not a lesson in ML training algorithms.

## 2. Prerequisites and associated lessons

Reuse Stage 02 module 01 terminal job control, signals, process ownership, shell exit statuses, `screen`/`tmux` session management, private files and shell quoting. Reuse module 02 system administration concepts concerning process state, filesystem persistence, service/session policies and safe recovery. Do not change login policy for this exercise.

| Material | Required reuse |
|---|---|
| [17 — SSH client, server, host keys and known hosts](../SC04-SSH-Authentication-Configuration-and-Remote-Execution/17-ssh-client-server-host-keys-and-known-hosts.md) | Independently verify host identity |
| [19 — SSH configuration](../SC04-SSH-Authentication-Configuration-and-Remote-Execution/19-ssh-config-host-aliases-identities-and-jump-hosts.md) | Private explicit client configuration |
| [21 — Remote command execution and quoting](../SC04-SSH-Authentication-Configuration-and-Remote-Execution/21-remote-command-execution-and-quoting.md) | Distinguish local and remote execution |
| [27 — SSH connectivity and debugging](../SC04-SSH-Authentication-Configuration-and-Remote-Execution/27-ssh-connectivity-authentication-and-verbose-debugging.md) | Diagnose a failed reconnection |
| [26 — Remote tmux and long-running training jobs](../SC05-Secure-Transfers-Tunneling-and-Remote-Sessions/26-remote-tmux-and-long-running-training-jobs.md) | Core session/workload concepts |
| [36 — Secure server access hardening](../SC06-Firewalls-and-Remote-Access-Hardening/36-secure-server-access-hardening-and-key-rotation-awareness.md) | Preserve approved access and recovery |
| [35 — Remote service health checks and log collection](../SC08-API-and-Remote-Service-Health-Diagnostics/35-remote-service-health-checks-and-log-collection.md) | Scoped logs and correlation |
| [Lab 04 — SSH verification](04-ssh-key-and-host-verification-in-local-vms.md) | Verified host, baseline identity and recovery console |
| [Lab 05 — Transfers](05-scp-sftp-and-rsync-transfer-with-checksum-verification.md) | Trusted manifest and optional authorized evidence transfer |
| [Lab 06 — Private SSH tunnel](06-ssh-tunnel-to-private-local-demo-service.md) | Separate SSH channels and application state; no tunnel needed here |

**Entry check:** demonstrate an approved fresh SSH login from Lab 04; explain `Ctrl-b d`, the difference between `$?` and a PID, what `sleep` does, what a private directory protects, and how to interpret an empty or missing log. If the temporary Lab 04 credential was revoked, use the approved baseline identity. Do not restore a revoked key just to complete this lab. If the required knowledge is missing, review the prerequisite before the live path.

## 3. Environment, tools and admission

**Path R (remote):** Tier B, two disposable local Linux VMs on an isolated virtual switch, authorized ordinary accounts, verified consoles, known-good SSH access and tmux installed on the server. Example addresses are client `192.168.56.10/24` and server `192.168.56.20/24`; verify actual addresses independently. No public ingress, bridged production LAN, public routing or port mapping. Use an already configured SSH service. No SSH daemon, firewall, resolver, network interface, route or systemd-logind configuration changes.

**Path L (local):** one authorized disposable Linux environment, ordinary user and tmux. Perform the same session detach and reattach on two local terminals, omitting SSH. This exercises multiplexer behavior but leaves remote disconnect/reconnect pending.

**Path O (offline):** if tmux is missing, run the supplied finite scripts directly in a private ordinary-user workspace. Use the conceptual cases in section 14 for session reasoning. All live tmux and remote gates remain pending. Never install a daemon or escalate privileges in a shared environment to force a pass.

Typical VM starting allocations are 1–2 vCPUs, 1–2 GiB RAM, 10–20 GiB disk per lightweight guest, subject to actual distribution and host capacity. The workload uses `sleep` and short text writes, not training compute. Check available resources before provisioning; no new cloud resources required.

| Utility | Location | Role |
|---|---|---|
| `ssh` | Client, Path R | Verified interactive connection |
| `sshd` | Server, already configured | Remote login |
| `tmux` | Server or local guest | Independent terminal server and sessions |
| Bash, `timeout`, `sleep`, `date` | Workload host | Finite execution and status capture |
| `ps`, `id`, `stat`, `df`, `mktemp` | Workload host | Identity, resource and ownership checks |
| `python3` | Workload host | Supplied verification helper, not a Python lesson |
| `sha256sum`, `cmp`, `wc`, `tail` | Workload host | Independent evidence checks |

Run on the relevant host:

```bash
id -u
for tool in bash timeout sleep date ps stat df mktemp python3 sha256sum cmp wc tail; do
    command -v "$tool" || printf 'Missing: %s\n' "$tool"
done
command -v tmux && tmux -V
command -v ssh && ssh -V
bash --version | head -n 1
timeout --version | head -n 1
python3 --version
```

Record actual versions and applicable terminal capabilities. Use approved distro package procedures only in disposable VMs with authorization; common Ubuntu packages are `openssh-client`, `openssh-server` (server only), `tmux`, `coreutils`, `procps`, `python3`. Do not add repositories or change existing package policy. If a tool is absent, select the relevant fallback. No actual training or workload manager installation is required.

## 4. Architecture and recovery boundaries

```text
CLIENT VM                               SERVER VM (same boot / same account)
Terminal                                sshd -> remote interactive shell
   |                                               |
ssh client  ===== authorized encrypted SSH =====  tmux client
                                                   |
                                         private UNIX-domain socket
                                                   |
                                               tmux server
                                                   |
                                 session -> window -> pane / PTY
                                                   |
                                                Bash shell
                                                   |
                              run-job.sh -> timeout -> worker.sh
                                                   |
                                     progress.log / result.tsv
                                       private server filesystem

Detach: tmux client leaves; server and pane can remain.
SSH logout: remote login ends; tmux may remain if host policy permits.
Reattach: fresh SSH login -> same socket -> same session / pane.
Host reboot: process memory and tmux server do not survive reboot.
```

A tmux client is the interactive viewer; the tmux server maintains sessions and pseudo-terminals. A session can contain several windows and panes. A pane typically contains a shell which can launch many different commands over time. A pane PID identifies its initial process, not necessarily the active worker PID. `tmux ls` shows terminal sessions, not a workload scheduler's authoritative job list. A live shell prompt after a command exits is compatible with either success or failure.

Detaching does not save a model checkpoint, write a durable transaction, restart a failed process or reserve GPU capacity. SSH can disconnect while tmux persists, but logout policy, cgroup cleanup, host failure, OOM, a tmux server crash or application errors can terminate the job. Some logind policies kill session-scoped processes on logout. Ask the instructor to confirm expected policy before the lab; do not change it. A failed reconnection is not a job failure measurement.

## 5. Safety, execution budget and workspace

Before executing, record: lab owner, authorized target and account, path R/L/O, actual tools, host console, expected observations, storage and limits. Stop on unexpected identity or environment. Do not use a shared account, nested tmux, production workstation, real training jobs, real secrets, unrestricted background loops, forced host disconnects, `pkill`, `killall`, global `tmux kill-server`, or machine reboot. Do not expose agent sockets or transfer private keys. Normal SSH logout is the sole connection interruption required. Do not cut cables, disable interfaces, change firewalls or simulate OOM.

| Resource | Limit |
|---|---|
| Primary job | Five steps, 4 seconds of simulated work per step; nominal 20 s |
| Failing variant | Two steps, then exit 7; nominal 8 s |
| Interrupted variant | One attempt, 6 s deadline, then up to 2 s termination grace |
| Normal worker deadline | 25 s, then up to 2 s termination grace |
| Workload count | Three named attempts, sequential only; never duplicate the primary attempt |
| Active SSH login attempts | At most ten per scenario including failures, one at a time for the test; a separately verified recovery console may remain open |
| Session lifetime | Human-controlled, close after assessment; target 15 min for session activities, no indefinite workload |
| Log size | Five progress rows maximum per worker; verifier rejects logs above 4 KiB |
| Evidence | Sanitized synthetic logs only, no raw terminal transcript or unrelated process list |

These are design bounds, not hard real-time guarantees. `timeout` controls the named finite worker and normally its process group; it is not a general resource sandbox or proof all descendants stopped. A blocked kernel operation or forced termination can defeat ordinary cleanup assumptions. Never increase limits to make an unexpected run succeed.

For Path R, complete the verified login in section 6 first, then return to the following workspace setup on the server. For Paths L/O, begin locally. Create a fresh directory on the **workload host**. Use a dedicated Bash shell. Do not reuse the previous lab's workspace or overwrite evidence. If the path is unsuitable, stop and ask the instructor for an approved short private path. The short path limit below is conservative for Linux UNIX socket paths and avoids shell-quoting issues.

```bash
umask 077
LAB_DIR=$(mktemp -d "$HOME/linux-net-lab.XXXXXXXX") && cd "$LAB_DIR" && export LAB_DIR
printf 'workspace=%s\n' "$LAB_DIR"
stat -c 'uid=%u mode=%a type=%F' "$LAB_DIR"
df -h -- "$LAB_DIR"
```

Do not continue unless the directory exists, is owned by your ordinary account, and group/other access is absent. A set-group-ID bit may be inherited; inspect actual permissions. Use at least 1 MiB free space for the tiny fixtures and evidence, with comfortable operating headroom. Check the following conditions before creating any socket or session. A nonzero status is a stop condition, not something to override.

```bash
( [[ $(id -u) != 0 && -d $LAB_DIR && -O $LAB_DIR && ! -L $LAB_DIR ]] &&
  [[ $LAB_DIR =~ ^/[A-Za-z0-9_./-]+$ && ${#LAB_DIR} -le 80 ]] &&
  mode=$(stat -c %a "$LAB_DIR") && [[ $mode =~ ^[0-7]{3,4}$ ]] &&
  (( (8#$mode & 077) == 0 )) && [[ -z ${TMUX:-} ]] )
printf 'workspace_admission_exit=%s\n' "$?"
```

Record the actual `LAB_DIR` path privately outside the SSH session (for example in the client lab notebook). Do not copy the entire home directory. On reconnect, return to this exact directory; never create a replacement just because variables were lost. `LAB_DIR` is a server-side path in Path R, not the client-side `SSH_CONFIG` directory.

## 6. Guided activity A — verified SSH admission

Path R only. From the client, use the private profile and independently verified host pin from Lab 04. The baseline identity is the one still authorized after revocation. Do not use the forwarding profile from Lab 06, because no port forwarding is needed. The client variable must point to the real private profile; set it using the actual path and check ownership/mode before proceeding.

```bash
read -r -p 'Approved absolute SSH configuration path: ' SSH_CONFIG
[[ $SSH_CONFIG = /* && -f $SSH_CONFIG && -O $SSH_CONFIG && ! -L $SSH_CONFIG ]]
printf 'profile_check_exit=%s\n' "$?"
stat -c 'uid=%u mode=%a' "$SSH_CONFIG"
```

Confirm that the file and its containing directory are private, there is only one expected baseline key, the host/port/account match the console inventory and the private known-hosts file contains the independently verified host key. The examples use the Lab 04 `lab-baseline` alias; if the instructor's separately approved profile uses `lab-server`, substitute the verified alias consistently. Check effective settings with `ssh -G` on the client before every new connection if anything changed. Store only allowlisted non-secret fields in evidence.

```bash
ssh -F "$SSH_CONFIG" -G -t -o ControlMaster=no -o ControlPath=none \
    -o ClearAllForwardings=yes -o ForwardAgent=no -o ForwardX11=no lab-baseline |
    grep -E '^(hostname|user|port|stricthostkeychecking|identitiesonly|controlmaster|controlpath|clearallforwardings|forwardagent|forwardx11|requesttty) '
profile_pipeline=("${PIPESTATUS[@]}")
printf 'ssh_config_exit=%s filter_exit=%s\n' "${profile_pipeline[0]}" "${profile_pipeline[1]}"
```

Require both recorded exit statuses to be zero and inspect the effective settings; check the SSH command's own success as well as the filtered output (in a dedicated Bash shell, `PIPESTATUS` immediately after a pipeline contains both statuses). No unreviewed proxy/jump host, command, local/remote forwarding or connection multiplexing is permitted. Do not change strict host-key checking, fallback authentication or agent settings to evade a failure. Use the approved encrypted key via its authorized interactive unlock or dedicated agent as established in Lab 04. A new terminal is not proof of a fresh connection unless reuse is disabled.

```bash
ssh -F "$SSH_CONFIG" -t -o ControlMaster=no -o ControlPath=none \
    -o ClearAllForwardings=yes -o ForwardAgent=no -o ForwardX11=no \
    -o ConnectTimeout=3 -o ConnectionAttempts=1 lab-baseline
ssh_login_exit=$?
printf 'ssh_login_exit=%s\n' "$ssh_login_exit"
```

The last two lines execute on the **client after the remote shell ends**. While the connection is open, verify on the server with `id -u`, `id -un`, the verified console identity and `tmux -V`. Compare the expected remote account and context, not a hostname alone. Use an actual interactive terminal; `-t` requests a PTY. If identity or key verification fails, stop and use the independent console. Never accept a changed host key without independent verification. The interactive login is human controlled; the workload has its own deadline independent of SSH. Keep the recovery console available.

For Path L, open a normal authorized local terminal. Path O can start at section 7 and use only the standalone worker and verifier; skip every tmux/SSH action. In all paths create the workspace from section 5 on the correct workload host before proceeding.

## 7. Guided activity B — create the finite workload and status recorder

The following two scripts are supplied complete. They teach operational evidence rather than Python or shell programming from scratch. Copy each into the named new file using your editor in the private workspace. Do not use an existing file. `worker.sh` prints one line after each completed four-second simulated step. It deliberately has no background descendants, external I/O, GPU allocation or actual checkpoint. `run-job.sh` uses an exclusive attempt directory as a simple duplicate-launch guard, preserves stdout/stderr, waits for the worker under a deadline, captures the actual result and publishes one small result record only after the worker returns.

**File: `worker.sh`**

```bash
#!/usr/bin/env bash
set -u
export LC_ALL=C
case ${1:-} in
    success|interrupted) limit=5 ;;
    failure) limit=2 ;;
    *) printf 'invalid worker mode\n' >&2; exit 64 ;;
esac
for ((i=1; i<=limit; i++)); do
    sleep 4 || exit 70
    stamp=$(date -u +%Y-%m-%dT%H:%M:%SZ) || exit 70
    printf 'step=%s utc=%s\n' "$i" "$stamp" || exit 74
done
if [[ $1 == failure ]]; then
    printf 'deliberate synthetic failure\n' >&2
    exit 7
fi
exit 0
```

**File: `run-job.sh`**

```bash
#!/usr/bin/env bash
set -u
umask 077
export LC_ALL=C
if [[ $# != 1 || ! ${1:-} =~ ^(success|failure|interrupted)$ ]]; then
    printf 'usage: bash run-job.sh success|failure|interrupted\n' >&2
    exit 64
fi
mode=$1
# Resolve the script's directory, not the caller's current directory.
base=$(cd -- "$(dirname -- "${BASH_SOURCE[0]}")" && pwd -P) || exit 73
if [[ $(id -u) == 0 || ! -O $base || ! -f $base/worker.sh ]]; then
    printf 'workspace admission failed\n' >&2; exit 73
fi
run="$base/$mode"
# mkdir is exclusive; never remove this guard simply to retry an unknown job.
mkdir -m 700 -- "$run" || { printf 'attempt already exists or cannot be created\n' >&2; exit 73; }
start=$(date -u +%Y-%m-%dT%H:%M:%SZ) || exit 74
printf '%s\n' "$$" > "$run/wrapper.pid" || exit 74
printf '%s\n' "$start" > "$run/started.utc" || exit 74
# Linux boot identity is private diagnostic context, not a credential.
cat /proc/sys/kernel/random/boot_id > "$run/boot-id" || exit 74
limit=25s
[[ $mode == interrupted ]] && limit=6s
timeout -k 2s "$limit" bash "$base/worker.sh" "$mode" \
    > "$run/progress.log" 2> "$run/worker.err"
rc=$?
finish=$(date -u +%Y-%m-%dT%H:%M:%SZ) || exit 74
# One complete result record; temporary and final names are on the same filesystem.
printf '%s\t%s\t%s\n' "$mode" "$rc" "$finish" > "$run/result.tmp" || exit 74
mv -- "$run/result.tmp" "$run/result.tsv" || exit 74
printf 'mode=%s worker_exit=%s\n' "$mode" "$rc"
exit "$rc"
```

Check both files and run the syntax check before starting a job.

```bash
chmod 600 -- "$LAB_DIR/worker.sh" "$LAB_DIR/run-job.sh"
bash -n "$LAB_DIR/worker.sh" && bash -n "$LAB_DIR/run-job.sh"
printf 'script_syntax_exit=%s\n' "$?"
```

Why capture `rc=$?` immediately? Any subsequent command (even `date`) can replace the previous shell exit status. The wrapper deliberately does not use an unconditional success message or a pipeline whose final exit status masks the worker. `timeout` normally returns the command's status when no deadline expires; 124 denotes its timeout in this invocation (the worker never intentionally returns 124), 125–127 indicate invocation problems, and 137 may indicate a SIGKILL-related outcome. Interpret the actual command and evidence, not just a number. The `result.tsv` record is emitted for completed waiting, including failure, not only success. A zero record becomes a verified success only after independent log validation. If the wrapper disappears before publishing a result, treat the attempt as unknown; never manufacture exit 0 from the final progress row. Same-filesystem rename prevents an ordinary reader from seeing a partially written final record under this single-writer design; it is not a guarantee of crash durability or authenticity.

## 8. Guided activity C — establish and identify an isolated tmux session

Path R/L only. The session uses a private socket inside the fresh workspace, so it will not attach to a personal or shared tmux server. The `-f /dev/null` option selects an empty configuration at new-server startup, reducing unintended hooks and preserving the normal default prefix. Check actual key bindings; do not alter global configuration. This is not a substitute for the account isolation boundary.

```bash
SOCKET="$LAB_DIR/tmux.sock"
SESSION="lab-job-${LAB_DIR##*.}"
printf 'session=%s\nsocket=%s\n' "$SESSION" "$SOCKET"
[[ ! -e $SOCKET && ! -L $SOCKET ]]
printf 'fresh_socket_check_exit=%s\n' "$?"
```

Only continue on exit 0 after confirming the directory belongs to this run. Never delete a stale socket simply because it exists; inspect with the console and stop if its ownership or process is uncertain. Do not use `new-session -A`, which could silently attach to an existing session. Start one new detached session with one ordinary shell:

```bash
tmux -S "$SOCKET" -f /dev/null new-session -d -s "$SESSION" \
    -c "$LAB_DIR" 'exec /bin/bash --noprofile --norc'
create_rc=$?
printf 'session_create_exit=%s\n' "$create_rc"
```

If creation failed, do not blindly retry. Confirm actual session state and socket, terminal type, installed version and any error. The following commands identify exactly one session, its ID, creation epoch and tmux server PID. Keep the boot identifier privately; sanitize it out of shared evidence. A session ID is only unique during the lifetime of its tmux server; combine identity fields and boot context.

```bash
( umask 077; set -C
  tmux -S "$SOCKET" list-sessions -F '#{pid}|#{session_id}|#{session_created}|#{session_name}' > "$LAB_DIR/session.before" &&
  cat /proc/sys/kernel/random/boot_id > "$LAB_DIR/boot.before" )
identity_rc=$?
printf 'session_identity_exit=%s\n' "$identity_rc"
cat "$LAB_DIR/session.before"
tmux -S "$SOCKET" list-panes -s -t "=$SESSION" \
    -F '#{pane_id}|#{pane_pid}|#{pane_dead}|#{pane_current_command}'
tmux -S "$SOCKET" show-options -v -t "=$SESSION" prefix
```

Verify exactly one line in `session.before` containing the expected session name and meaningful IDs. Record its pane ID privately, normally `%0` in a new server but never assume. `pane_dead=0` means the pane is not marked dead, not that any particular worker is successful. Prefix may differ in other environments. If an installed tmux does not support the exact format or target syntax, inspect its manual and use the explicit session ID instead; no global/default target.

Attach using the explicit socket and exact session name:

```bash
tmux -S "$SOCKET" attach-session -t "=$SESSION"
```

In the pane, verify `pwd`, `id -u`, and `printf '%s\n' "$TMUX_PANE"`. The new shell was created in the private workspace. The outer shell's variables may not be inherited reliably; use the current directory and set `LAB_DIR=$(pwd -P)` inside the pane only after comparing it to the recorded path. Do not run the job in the outer SSH shell by accident.

## 9. Guided activity D — launch once, detach, and disconnect

Prepare the reconnect command and workspace path in advance; the loop lasts only about 20 seconds. Use a second authorized server-console terminal to observe the log if needed, not a second job. In the correct tmux pane, run:

```bash
bash "$LAB_DIR/run-job.sh" success
job_rc=$?
printf 'primary_shell_observed_exit=%s\n' "$job_rc"
```

The second and third commands execute only after the foreground wrapper returns. Do not type another command into the busy pane. As soon as the job starts, detach using the configured prefix, normally **Ctrl-b**, release, then **d**. This returns you to the outer server shell; it does not signal the worker. On that shell, record the current UTC and a bounded snapshot of the job log if available. If the job has not yet created the directory, record that explicitly. No second launch.

```bash
date -u +%Y-%m-%dT%H:%M:%SZ
tmux -S "$SOCKET" list-sessions -F '#{session_name}|#{session_attached}'
if [[ -f "$LAB_DIR/success/progress.log" ]]; then
    tail -n 5 -- "$LAB_DIR/success/progress.log"
fi
if [[ -f "$LAB_DIR/success/wrapper.pid" ]]; then
    pid=$(cat "$LAB_DIR/success/wrapper.pid")
    [[ $pid =~ ^[1-9][0-9]*$ ]] && ps -p "$pid" -o pid,ppid,uid,stat,etime,args
fi
```

Inspect only this owned wrapper, and only record sanitized identifiers/status. Its PID can be reused after exit; check UID, boot identity and command/path before any interpretation. A process in `Z` state has exited and is awaiting collection, not doing training. Absence of the result during an active verified wrapper is expected. The logs are synthetic; never copy a broad process list or a real notebook transcript.

Path R: once detached, type `exit` in the outer SSH shell to disconnect normally. Confirm the client prompt returns. Record the observed connection exit status from section 6 and client UTC; that status pertains to SSH/remote shell, not necessarily the worker. If connection already failed unexpectedly, don't disrupt the network to reproduce it. Use the recovery console if needed. Path L: exit the outer local shell or open a separate ordinary terminal; record local detach only. Path O: run the primary script once in the private workspace directly, capture its status immediately, and skip to section 11 after it finishes.

**Timing:** a 20-second job may complete before you reconnect. This is acceptable for verifying same-session reconnection and final evidence, but not proof of active progress across the exact disconnect interval. To demonstrate active continuation, capture before and after observations around the disconnect, with progress increasing while the session is detached. If the time evidence cannot establish that interval, mark that claim pending. Do not relaunch the same run merely to obtain a more impressive result. The controlled session disconnect is normal logout, not a simulated host failure.

## 10. Guided activity E — reconnect and reattach without duplication

Path R: from the original client, reuse the exact verified alias and profile in section 6 for a fresh interactive connection. Record client/server UTC separately, verify expected user and host, and check that you are not using a multiplexed connection. Path L: open another local terminal in the same environment. The shell environment is new; restore the recorded workspace explicitly. Enter the exact previously recorded server-side path, not a guessed path or a new directory.

```bash
read -r -p 'Exact recorded workload workspace: ' LAB_DIR
[[ $LAB_DIR = /* && -d $LAB_DIR && -O $LAB_DIR && ! -L $LAB_DIR ]] && cd -- "$LAB_DIR"
printf 'workspace_return_exit=%s\n' "$?"
export LAB_DIR
```

Check the path against the original record, and apply the admission checks in section 5 again. Reconstruct the same socket and name from the confirmed path:

```bash
SOCKET="$LAB_DIR/tmux.sock"
SESSION="lab-job-${LAB_DIR##*.}"
( umask 077; set -C
  cat /proc/sys/kernel/random/boot_id > "$LAB_DIR/boot.after" &&
  tmux -S "$SOCKET" list-sessions -F '#{pid}|#{session_id}|#{session_created}|#{session_name}' > "$LAB_DIR/session.after" )
snapshot_rc=$?
printf 'reconnect_snapshot_exit=%s\n' "$snapshot_rc"
```

Only compare when the snapshot succeeded. `cmp -s` returns 0 for equal bytes, 1 for different bytes and a higher value for trouble; record immediately. Never recreate the socket/session on an unexpected result.

```bash
cmp -s "$LAB_DIR/boot.before" "$LAB_DIR/boot.after"
boot_cmp=$?
cmp -s "$LAB_DIR/session.before" "$LAB_DIR/session.after"
session_cmp=$?
printf 'boot_cmp=%s session_cmp=%s\n' "$boot_cmp" "$session_cmp"
tmux -S "$SOCKET" list-panes -s -t "=$SESSION" \
    -F '#{pane_id}|#{pane_pid}|#{pane_dead}|#{pane_current_command}'
```

Require both comparisons to be 0, the expected session identity and same primary pane, with independently confirmed host/account. If missing or mismatched, stop the live path and investigate from the recovery console; compare evidence but do not start another session/job. A matching boot identifier and identity tuple support continuity under this controlled unique-socket setup; they are not a cryptographic attestation of host or process identity. A reboot changes the boot ID, but a matching boot ID alone doesn't prove a particular job survived.

```bash
tmux -S "$SOCKET" attach-session -t "=$SESSION"
```

Observe the same pane. The primary command may still be running or the shell prompt may have returned. If running, allow the already bounded command to finish; never launch again. Compare progress before and after and inspect the recorded worker status. If the deadline plus grace has passed and state remains uncertain, use the console and stop. For the precise interval claim, distinguish UTC timestamps from elapsed monotonic time; client and server wall clocks can differ. Do not assert exact disconnect-time ordering across unsynchronized clocks. Server-side detach/reconnect snapshots and step timestamps establish a useful bounded chronology, not necessarily the exact instant of SSH loss.

## 11. Guided activity F — independently verify five steps and exit status

Use the following supplied verifier after a job has reached a terminal result. It deliberately treats missing, oversized or malformed records as inconclusive. It checks the requested mode, expected exit status, exact ordered progress sequence and valid UTC timestamp syntax. It never starts a process, kills a process or edits a log. It checks the observed lab contract, not model accuracy, checkpoint durability or log authenticity.

**File: `verify-run.py`**

```python
import datetime as dt
import pathlib
import re
import sys


def require(condition, message):
    if not condition:
        raise ValueError(message)


def read_small(path, cap=4096):
    require(path.is_file() and not path.is_symlink(), "missing or invalid file")
    require(path.stat().st_size <= cap, "record too large")
    with path.open("rb") as stream:
        data = stream.read(cap + 1)
    require(len(data) <= cap, "record too large")
    return data.decode("ascii")


def timestamp(value):
    require(re.fullmatch(r"[0-9]{4}-[0-9]{2}-[0-9]{2}T[0-9]{2}:[0-9]{2}:[0-9]{2}Z", value),
            "invalid UTC timestamp syntax")
    dt.datetime.strptime(value, "%Y-%m-%dT%H:%M:%SZ")


def verify(base, mode):
    expected = {"success": 0, "failure": 7, "interrupted": 124}
    require(mode in expected, "unknown mode")
    run = base / mode
    require(run.is_dir() and not run.is_symlink(), "missing or invalid attempt directory")
    result = read_small(run / "result.tsv", 256)
    require(result.endswith("\n") and result.count("\n") == 1, "invalid result record")
    fields = result[:-1].split("\t")
    require(len(fields) == 3 and fields[0] == mode, "result mode mismatch")
    require(fields[1] == str(expected[mode]), "unexpected worker exit status")
    timestamp(fields[2])
    timestamp(read_small(run / "started.utc", 64).removesuffix("\n"))
    progress = read_small(run / "progress.log")
    require(not progress or progress.endswith("\n"), "incomplete progress line")
    steps = []
    for row in progress.splitlines():
        match = re.fullmatch(r"step=([1-5]) utc=(\S+)", row)
        require(match is not None, "invalid progress line")
        steps.append(int(match.group(1)))
        timestamp(match.group(2))
    require(steps == list(range(1, len(steps) + 1)), "missing, duplicate or unordered step")
    if mode == "success":
        require(steps == [1, 2, 3, 4, 5], "incomplete successful run")
    elif mode == "failure":
        require(steps == [1, 2], "unexpected failure progress")
        require(read_small(run / "worker.err") == "deliberate synthetic failure\n", "failure marker mismatch")
    else:
        # Scheduler delays may mean zero or one complete step before the six-second cap.
        require(len(steps) <= 1, "unexpected interruption progress; investigate timing")
    print(f"VERIFIED mode={mode} worker_exit={fields[1]} steps={len(steps)}")


if __name__ == "__main__":
    try:
        require(len(sys.argv) == 3, "usage: verify-run.py WORKSPACE MODE")
        verify(pathlib.Path(sys.argv[1]), sys.argv[2])
    except (OSError, UnicodeError, ValueError) as exc:
        print(f"NOT VERIFIED: {exc}", file=sys.stderr)
        sys.exit(1)
```

This verifier needs Python 3.9 or later (`removesuffix`); confirm the installed version. In older environments the instructor can supply an equivalent reviewed checker. Run from an outer shell or a separate console, after confirming the wrapper returned. Do not run while the primary pane is still busy. This is an independent verification of the synthetic output using a separately specified oracle (steps 1–5), not simply accepting a reported success string.

```bash
cat "$LAB_DIR/success/result.tsv"
wc -l -- "$LAB_DIR/success/progress.log"
tail -n 5 -- "$LAB_DIR/success/progress.log"
timeout -k 1s 3s python3 "$LAB_DIR/verify-run.py" "$LAB_DIR" success
verify_rc=$?
printf 'primary_verification_exit=%s\n' "$verify_rc"
```

**Expected, not measured here:** the verifier prints `VERIFIED mode=success worker_exit=0 steps=5` and exits 0. The five progress rows have actual UTC values when executed. A different result is a diagnostic observation, not permission to edit evidence. Compare the primary wrapper result to the captured shell-observed status, confirm one `success` attempt directory and no duplicate job, and record the exact session identity comparison results. A five-line file with repeated step numbers is insufficient; a final step alone is insufficient; a matching count with a nonzero worker result is not success.

## 12. Guided activity G — distinguish failure from a live session

Path R/L: after primary verification, within the **same owned session** create one separate pane using the configured prefix then `%` (default horizontal split into left/right panes). Verify the new pane identity differs and its current directory is the recorded workspace. If the new pane starts elsewhere, change to the exact previously recorded workspace, then set `LAB_DIR=$(pwd -P)` and verify it matches that record. Do not use `tmux send-keys` against an unverified target. Path O: use the same private workspace in the ordinary shell, mark pane-related gates pending.

Run the deliberately failing variant once in the second pane. It is a small synthetic workload, not a system service failure. The expected exit is 7 after two progress steps.

```bash
bash "$LAB_DIR/run-job.sh" failure
failed_rc=$?
printf 'failure_shell_observed_exit=%s\n' "$failed_rc"
```

After the command finishes, observe that the shell prompt and session can remain alive. From the outer shell or a separate authorized console (or after return to the new pane), inspect the actual evidence:

```bash
cat "$LAB_DIR/failure/result.tsv"
cat "$LAB_DIR/failure/worker.err"
timeout -k 1s 3s python3 "$LAB_DIR/verify-run.py" "$LAB_DIR" failure
printf 'failure_contract_verification_exit=%s\n' "$?"
```

The expected verifier exit is 0 for the expected failure contract. This **does not mean the worker succeeded**: its expected exit is 7. Record both statuses separately. In Path R/L list the owned session panes from the outer shell using the exact socket as in section 10. Compare pane presence with worker outcome. Do not kill a pane just because a command failed.

## 13. Guided activity H — controlled job interruption and safe recovery reasoning

After all earlier jobs finish, run the separate bounded interruption mode once in the second pane (or ordinary shell for Path O). This intentionally terminates the supplied finite worker at a six-second deadline; it is not a network disconnect and not a server crash. The job's first step nominally completes at four seconds and its second at eight seconds. The time cap is expected to expire before step two; scheduling delays can leave zero complete rows. A partly written row, missing final status, forced termination or unexpected status is inconclusive, not a successful demonstration.

```bash
bash "$LAB_DIR/run-job.sh" interrupted
interrupted_rc=$?
printf 'interrupted_shell_observed_exit=%s\n' "$interrupted_rc"
```

```bash
cat "$LAB_DIR/interrupted/result.tsv"
tail -n 5 -- "$LAB_DIR/interrupted/progress.log"
timeout -k 1s 3s python3 "$LAB_DIR/verify-run.py" "$LAB_DIR" interrupted
printf 'interruption_contract_verification_exit=%s\n' "$?"
```

Expected result: worker exit 124; verifier exit 0 if the complete recorded prefix contains zero or one step and the expected status is present. Do not turn this into a real host reboot, network impairment or memory exhaustion. If termination is abnormal, preserve partial evidence. A timeout may return before an unrelated or detached descendant ends; this fixture has no intentionally detached child and every `sleep` is bounded. Check owned process state and do not close the session while a useful job is running.

**Recovery model:** before restarting a real training job, determine whether the original process still exists, whether an external scheduler owns it, whether a valid checkpoint is committed, whether input/model/config versions match, and whether duplicate output writes would be safe. A new run should use a separately recorded attempt ID and approved resume procedure, not overwrite the previous attempt. Here, the duplicate guard intentionally rejects another launch using the same mode, even if the earlier run finished. Preserve this guard. Do not delete the directory to make a retry possible. The lab does not implement checkpoint restoration.

## 14. Numerical reasoning and fallback

### Worked example 1 — duration and progress

Five steps × 4 s = 20 s nominal sleep time. The 25 s worker deadline leaves nominally 5 s of headroom for shell scheduling and short I/O. It is not a guaranteed completion time. If two valid distinct steps have been recorded, completed-step fraction = 2/5 × 100 = 40%. This is completed synthetic iterations, not elapsed-time percentage or ML accuracy. A three-step remainder corresponds to 12 s of nominal simulated work, not a guaranteed ETA.

A six-second interruption deadline falls between the nominal first and second completion times (4 and 8 s). A timeout result and a one-step prefix support an interrupted synthetic run. Zero steps can occur if the first iteration was delayed. A timeout is not a successful checkpoint. The normal wrapper cap plus kill grace is 25 + 2 = 27 s nominal maximum before forced termination of the monitored group, subject to scheduler and kernel behavior; the interrupted cap is 6 + 2 = 8 s under the same qualification.

### Worked example 2 — durable recovery limits

An illustrative real training job has 100 steps, with a verified committed checkpoint after step 60 and a progress message for step 72. If the host fails and the checkpoint at step 60 is the last usable recovery point, 12 subsequently reported steps may need recomputation, and 40 steps remain from the verified checkpoint. The log does not prove steps 61–72 are recoverable. A restart from 72 without a usable checkpoint can produce invalid model state. A valid checkpoint may need model weights, optimizer state, scheduler state, random state and data position depending on training design; these are awareness-level concepts, not a requirement to implement training.

### Representative observations (simulated, not execution evidence)

| Case | Session observation | Job evidence | What can be concluded |
|---|---|---|---|
| A | Same session and pane | Wrapper observed alive, two distinct progress rows, no result | Active at observation time; final result unknown |
| B | Same pane with shell prompt | Exit 0, five unique ordered steps, independent verifier 0 | Synthetic job completed successfully |
| C | Session present | Exit 7, two steps, expected error marker | Synthetic workload failed despite session persistence |
| D | Session present | Exit 124, valid short prefix | Controlled timeout; not host failure |
| E | SSH cannot connect | No new server evidence | Remote visibility lost; workload state unknown |
| F | New boot identifier | Old log ends at step 3, no final record | Prior job cannot be assumed alive; recovery depends on verified durable artifacts |
| G | Session missing, boot same | Unknown wrapper state | Inspect owned processes and evidence; do not blindly relaunch |

Path O learners execute the three scripts and independently interpret these cases. Path L learners additionally prove local detach/reattach using the same socket and session identity. Neither proves Path R reconnection. Use separate evidence labels: `actual-remote`, `actual-local-tmux`, `actual-local-worker`, `simulated`, `blocked`, `not-run`. A simulated table is not a recorded measurement.

## 15. Troubleshooting and engineering trade-offs

Use the following sequence: confirm verified server/account → check workspace identity and boot context → check explicit socket and session → inspect the intended pane → check owned wrapper identity and status → validate bounded log and result → decide whether to wait, recover or escalate. Do not infer root cause solely from a missing tmux session or an SSH failure.

| Symptom | Possible causes | Safe next check / boundary |
|---|---|---|
| SSH host verification failed | Changed host, incorrect alias/pin | Independent console fingerprint; stop before accepting a changed key |
| SSH authentication rejected | Wrong or revoked identity, expired agent | Lab 04 approved identity and account; no fallback weakening |
| `no server running` / socket unavailable | Wrong path, different user, tmux stopped, logout policy | Confirm recorded path, boot and account; console inspection; no socket deletion |
| Cannot attach or terminal error | No PTY, wrong terminal type, unsupported version | Verify real terminal, `ssh -t`, installed tmux and terminfo |
| Session exists but no worker | Job completed, failed, not launched, or disappeared | Inspect owned attempt directory and result; absence of PID is not success |
| PID is present but differs in UID/arguments | PID reuse or wrong target | Do not signal; confirm identity and console evidence |
| Result absent, log stopped | Active, hung, wrapper killed, write failure | Verify owned process, cap and filesystem; escalate unresolved state |
| Five progress rows but nonzero exit | Finalization failure, timeout or other error | Treat as failed/inconclusive; verify output and exit separately |
| Retry rejected by `mkdir` | Prior attempt exists or workspace error | Preserve evidence, inspect attempt; new attempt only after explicit approval |
| Log and status disagree | Partial write, malformed data, incorrect run | Run independent verifier; do not edit primary evidence |

`tmux` is useful for interactive maintenance, demonstrations, remote editors and small owned jobs. It is not a job scheduler. A production training environment normally needs tracked job IDs, resource quotas, durable versioned checkpoints, restart policy, monitoring and accountable ownership. An appropriate batch scheduler or service manager can provide supervision and policy, but none guarantees correct checkpoint recovery without workload support. Do not deploy a scheduler in this foundational module. A low-cost synthetic lab is sufficient to demonstrate the operating-system distinction.

## 16. Independent activities — no worked solutions

Complete only on the admitted path and within the original budget. Do not rerun the primary attempt. If another activity needs a fresh live attempt, obtain instructor approval for a new separate workspace and scenario; do not remove attempt guards. Provide reasoning before requesting help.

1. Draw the client SSH process, remote login, tmux server socket, session, pane shell, wrapper, worker and log. Mark what normally disappears on detach and normal SSH logout, and what may survive.
2. Design a fresh session identity check for a reconnect when a similarly named session exists on a different socket. Specify the evidence that prevents accidental attachment to the wrong session.
3. Explain how you would classify a job with five progress rows but a missing `result.tsv`. List additional evidence needed before any restart.
4. Given a session that still exists after a command exits 7, distinguish the wrapper, pane and session states and propose a safe verification sequence.
5. Construct a separate *offline copy* of a synthetic evidence record with an invalid or duplicated progress row; predict the verifier outcome, execute it against only that copy, record the real status, and preserve the original. Do not launch a new job or corrupt primary evidence.
6. A simulated training run has 120 steps and a verified checkpoint after step 80. Logs mention step 93 but the host failed. Calculate the possible recomputation and remaining work from the verified checkpoint, and state the assumptions.
7. An authorized remote job has disappeared from its terminal session while the console still works. Design an investigation that establishes process ownership, scheduler state, checkpoint validity and safe retry conditions without issuing broad termination commands.
8. Create a cleanup and handoff checklist for the three completed lab attempts, including what to retain, how to verify absence of owned tasks, what to do if a PID has been reused and how to mark blocked gates.

Do not provide production job credentials, actual training logs or live endpoint details in your submitted evidence. Instructor review should include explaining your decisions without relying on generated answers.

## 17. Deliverables and independent evidence verification

Required: `session-evidence.md` and the bounded synthetic progress log. Proposed supporting files: sanitized `job-results.tsv`, `cleanup.md`, and a SHA-256 evidence manifest. Keep original private attempt directories until assessment; do not publish the workspace or socket. Copy only the synthetic progress logs and results, never the private SSH profile, keys, boot ID, agent socket, raw debug output or broad process inventory. Use the Lab 05 verified transfer workflow if evidence must move from the server; live transfer is not an additional gate for this lab.

Create a new evidence directory only after the tasks finish, then copy the bounded logs explicitly. If a file is missing, record blocked/incomplete evidence rather than creating fake rows. Do not continue after a failed copy. The following copy block is for the complete expected three-attempt scenario; on incomplete paths, use the instructor-approved subset and record omissions. `mkdir` fails if the directory already exists.

```bash
( umask 077; set -C
  mkdir -m 700 "$LAB_DIR/evidence" || exit 1
  for mode in success failure interrupted; do
      src="$LAB_DIR/$mode/progress.log"
      [[ -f $src && ! -L $src ]] || exit 1
      [[ $(wc -c < "$src") -le 4096 ]] || exit 1
      cat "$src" > "$LAB_DIR/evidence/$mode-progress.log" || exit 1
  done
  printf 'mode\tworker_exit\tfinished_utc\n' > "$LAB_DIR/evidence/job-results.tsv" || exit 1
  for mode in success failure interrupted; do
      src="$LAB_DIR/$mode/result.tsv"
      [[ -f $src && ! -L $src ]] || exit 1
      [[ $(wc -c < "$src") -le 256 ]] || exit 1
      cat "$src" >> "$LAB_DIR/evidence/job-results.tsv" || exit 1
  done )
printf 'evidence_copy_exit=%s\n' "$?"
```

Create `session-evidence.md` yourself; this template has no prefilled measurements:

```text
Path and evidence classification:
Authorized scope and account (sanitized):
Tool versions / date in UTC:
Session alias and unique identity comparison (redacted):
Original pane ID / reattached pane ID:
Detach observed? SSH logout observed? Fresh reconnect observed?
Before/after progress snapshots and time basis:
Worker / shell observed / verifier statuses, by attempt:
Independent verification and discrepancy notes:
Duplicate-launch guard and no-duplicate evidence:
Host-failure and checkpoint reasoning:
Independent exercise conclusions:
Unresolved gates and environment limitations:
Cleanup verification and reviewer outcome:
```

Create `cleanup.md` after section 18. Record each actual command result, expected versus actual, observation time, limitations, and whether local/remote. Do not replace pending observations with fabricated values. Compare each copied log against its original using `cmp -s`; record all statuses. Generate the manifest only after all evidence files are finished. This example assumes all listed files exist and have been independently reviewed as safe to share.

```bash
( umask 077; set -C; cd "$LAB_DIR/evidence" || exit 1
  sha256sum session-evidence.md cleanup.md job-results.tsv \
      success-progress.log failure-progress.log interrupted-progress.log > evidence.sha256 )
manifest_rc=$?
printf 'manifest_creation_exit=%s\n' "$manifest_rc"
```

```bash
( cd "$LAB_DIR/evidence" && sha256sum -c evidence.sha256 )
printf 'manifest_verification_exit=%s\n' "$?"
```

The manifest protects byte consistency relative to a trusted copy; it does not prove the truth of any claim. Keep it separately or transmit its expected digest through the approved trust channel if sharing evidence. Do not include the manifest itself in the manifest. Do not edit evidence after signing off without a new version and re-verification.

## 18. Cleanup, rollback and recovery

A job may finish while its pane remains open. First verify all three attempt statuses, independently validate logs, and inspect only owned PIDs from their recorded files (ensure the current boot matches that run). For each still-present PID inspect UID, start/elapsed time, state and command/path. PID reuse is possible; do not kill a process based on a number alone. In the normal lab all wrappers have returned and no worker or timeout process should remain. Use the following read-only helper to check exact script argument paths among processes owned by the current account. It reports only matching PIDs, not command lines or other people's data. It is a supplementary snapshot, not a full descendant census; compare pane/job state and inspect any inaccessible/uncertain process from the authorized console. A finite `sleep` child may not contain the script path, so inspect children of any verified live wrapper before claiming cleanup. This is not a general process supervisor.

**File: `check-owned.py`**

```python
import os
import pathlib
import sys

if len(sys.argv) != 2:
    sys.exit(64)
base = pathlib.Path(sys.argv[1]).resolve()
if not base.is_dir() or base.stat().st_uid != os.getuid() or os.getuid() == 0:
    sys.exit(73)
paths = {os.fsencode(base / name) for name in ("run-job.sh", "worker.sh")}
matches = []
uncertain = 0
for entry in pathlib.Path("/proc").iterdir():
    if not entry.name.isdigit():
        continue
    try:
        if entry.stat().st_uid != os.getuid():
            continue
        args = (entry / "cmdline").read_bytes().split(b"\0")
    except (FileNotFoundError, ProcessLookupError):
        continue
    except OSError:
        uncertain += 1
        continue
    if any(arg in paths for arg in args):
        matches.append(int(entry.name))
print("matching_pids=" + ",".join(map(str, sorted(matches))))
print(f"uncertain_reads={uncertain}")
sys.exit(1 if matches or uncertain else 0)
```

```bash
timeout -k 1s 3s python3 "$LAB_DIR/check-owned.py" "$LAB_DIR"
owned_rc=$?
printf 'owned_process_snapshot_exit=%s\n' "$owned_rc"
```

A zero status means no matching exact script-path arguments in the readable same-UID snapshot; it does not prove absence of all possible descendants or daemonized work. For the supplied scripts with no intentional background descendants, additionally check observed wrapper return, pane prompts, no pending owned process and no unexpected open file or listener. If anything is still running or unclear, stop assessment, wait only within the original deadline, use the console to inspect the exact owned process tree, and escalate to the instructor if needed. Do not launch duplicates or issue global signals. For an approved manual early stop, interrupt only the verified foreground lab command in its own pane with Ctrl-C; the wrapper may fail to publish a result. Record unknown if so. Never interrupt an unrelated job.

Path R/L: once every owned job has terminated, exit the second pane shell normally (`exit`), then the original pane shell normally. With the last pane gone, the dedicated session normally ends and its server exits if no other sessions exist. From the outer shell or console, check the exact socket/session. If a known-owned session still exists with only your idle panes, inspect identity and use a narrowly targeted cleanup only after confirming no useful work remains:

```bash
tmux -S "$SOCKET" list-sessions -F '#{pid}|#{session_id}|#{session_created}|#{session_name}'
tmux -S "$SOCKET" list-panes -s -t "=$SESSION" \
    -F '#{pane_id}|#{pane_pid}|#{pane_dead}|#{pane_current_command}'
```

Only if the same recorded session and ownership are confirmed, use:

```bash
tmux -S "$SOCKET" kill-session -t "=$SESSION"
printf 'targeted_session_cleanup_exit=%s\n' "$?"
```

Do not execute that command if the session already ended. Never use `kill-server` or a default socket. Then verify:

```bash
tmux -S "$SOCKET" has-session -t "=$SESSION"
printf 'post_cleanup_has_session_exit=%s\n' "$?"
if [[ -e $SOCKET || -L $SOCKET ]]; then
    printf 'socket remains: inspect; do not blindly delete\n'
else
    printf 'private socket absent\n'
fi
timeout -k 1s 3s python3 "$LAB_DIR/check-owned.py" "$LAB_DIR"
printf 'post_cleanup_owned_snapshot_exit=%s\n' "$?"
```

A nonzero `has-session` can also mean a connection error; combine expected absence, socket/server and owned-process observations. Confirm cleanup via the recovery console if access fails. If no socket exists and `has-session` says no server, this is compatible with expected teardown. Do not claim verification merely from nonzero status. Preserve useful evidence files and the attempt guards until review. Remove only instructor-approved disposable fixture files from the exact owned workspace after assessment; do not recursively delete a guessed path. Do not remove the private SSH baseline profile or revoke unrelated credentials. Exit the test SSH connection normally and verify an independent baseline login remains available, recording that separate outcome. No firewall/host changes require rollback. If logout policy terminated tmux, document the observed failure and defer to the authorized administrator; do not modify session policy.

## 19. Acceptance criteria and mastery gate

A reviewer evaluates actual evidence, not merely command familiarity or this document. A failed or blocked mandatory live gate remains pending; it cannot be offset by excellent written theory. These are foundational lab gates, not production certification.

| Gate | Required evidence |
|---|---|
| G1 — admission | Authorized isolated environment, ordinary account, verified tools, console and resource limits |
| G2 — remote trust | Actual fresh verified baseline SSH connection and correct account; no weakened controls |
| G3 — session identity | Unique private socket/session, recorded actual identity and primary pane |
| G4 — primary workload | One primary attempt, exact five numbered UTC progress rows, actual exit 0 and independent verifier 0 |
| G5 — detach and reconnect | Detach, normal SSH logout, fresh verified SSH reconnect and actual reattachment to same session/pane; report interval evidence honestly |
| G6 — failure | Separate pane, actual worker exit 7 and two steps; demonstrate session remains alive |
| G7 — controlled interruption | Separate bounded worker, actual timeout outcome and verified prefix; no real host/network disruption |
| G8 — recovery reasoning | Independent checkpoint/restart analysis distinguishing lost connection, dead session and lost workload; no blind retry |
| G9 — evidence | Required report and synthetic log, actual worker/verifier statuses, comparisons and trustworthy manifest |
| G10 — cleanup | All owned jobs stopped, exact session absent, original access preserved, no unrelated changes |
| G11 — independence | Complete independent activities, explain limits and justify decisions without supplied solutions |

Path L can satisfy local session competencies but G2 and the remote part of G5 remain pending. Path O can satisfy worker, log, status and reasoning components only; all session and remote gates remain pending. G6 requires live separate-pane evidence for its complete pass. A timeout or missing utility is not proof of a successful practical gate. Record status per gate (`pass`, `fail`, `pending`, `not applicable` with justification); do not mark the required remote gates not applicable simply because a tool is missing. Full mastery requires actual Path R evidence and successful cleanup. Repeat only with reviewed changes in a fresh approved workspace, never by overwriting the prior evidence.

## 20. Downstream handoff

After independent review, carry forward the distinction between connection state and process/workload state. The next laboratory is [Lab 08 — Controlled network latency and packet capture](08-controlled-network-latency-and-packet-capture-lab.md). Reuse the bounded logging, explicit ownership, independent evidence and cleanup principles there. Later apply the verified SSH, artifact and session evidence to [Project 01 — Secure remote Linux engineering workstation](../Projects/01-secure-remote-linux-engineering-workstation.md), without assuming that tmux provides durable training recovery.
