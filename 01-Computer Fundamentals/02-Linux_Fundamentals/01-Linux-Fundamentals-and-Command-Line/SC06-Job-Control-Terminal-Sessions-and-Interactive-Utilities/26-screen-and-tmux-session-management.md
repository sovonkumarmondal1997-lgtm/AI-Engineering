# 26 — Screen and tmux Session Management

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `01-Linux-Fundamentals-and-Command-Line/`  
**Subcategory:** `SC06-Job-Control-Terminal-Sessions-and-Interactive-Utilities/`

## 1. Purpose and learning objectives

A remote engineering terminal is a convenient interface, not a durable execution environment. Imagine inspecting a training log over a remote connection while a small dataset check runs in another shell. You want to leave the terminal, return later and continue working without restarting the check. A terminal multiplexer separates access to a terminal from the lifetime of the terminal sessions it manages.

After this lesson, you should be able to:

- Explain how GNU Screen and tmux maintain terminal sessions, and distinguish their servers, clients, windows, panes and underlying processes.
- Create a uniquely identified session, detach without ending it, list owned sessions, and reattach to the exact intended session.
- Organize independent shell workflows into windows and split views without confusing display layout with process state.
- Run a bounded synthetic task and establish its completion using output and status evidence rather than the presence of a session.
- Recover access after a disconnected client when the original server and workload still exist.
- Close only your own test windows and sessions, preserve required evidence and clean up explicitly.
- Distinguish interactive persistence from durable workload orchestration, checkpointing and recovery after host failure.

Use one available multiplexer for live mastery and learn the other through the comparison and documented sequence. If neither is installed, complete the simulation and mark live mastery pending. This lesson does not install software, configure SSH, change system services, run GPU jobs or modify real configuration files.

## 2. Prerequisites and study method

| Prior lesson | Reuse here |
|---|---|
| [02 — Approved Linux lab](../SC01-Linux-Architecture-Environment-and-Command-Basics/02-linux-lab-setup-ubuntu-vm-wsl-and-safe-sandbox.md) | Authorized normal-user sandbox. |
| [03 — Terminal and TTY](../SC01-Linux-Architecture-Environment-and-Command-Basics/03-terminal-shell-console-and-tty.md) | Terminal emulator, terminal device and shell. |
| [09 — Temporary workspace](../SC02-Filesystem-Navigation-and-Safe-File-Operations/09-mkdir-rmdir-touch-and-mktemp.md) | Private directories and explicit cleanup. |
| [13 — Command discovery](../SC03-Command-Resolution-Expansion-and-Quoting/13-which-type-command-whereis-and-path.md) | Installed executable discovery. |
| [16 — File descriptors](../SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/16-stdin-stdout-stderr-and-file-descriptors.md) | Streams and terminal-backed I/O. |
| [17 — Redirection](../SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/17-redirection-append-here-documents-and-here-strings.md) | Output paths and overwrite protection. |
| [19 — Status and chaining](../SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/19-exit-status-and-command-chaining-and-or-semicolon.md) | Failure propagation and evidence. |
| [20 — Environment](../SC05-Shell-Environment-Configuration-and-Productivity/20-shell-variables-export-env-printenv-and-unset.md) | Child environment inheritance. |
| [22 — Bash startup](../SC05-Shell-Environment-Configuration-and-Productivity/22-bash-startup-files-profile-bashrc-and-login-shells.md) | Suppress normal startup in synthetic shells. |
| [25 — Job control](25-jobs-bg-fg-nohup-disown-and-terminal-sessions.md) | Terminal ownership, signals, jobs and failure boundaries. |

Apply Stage 0 process, memory and storage concepts and Stage 1 safe-execution policies. Predict what will happen to the client, server, pane shell and files before each action. Compare predictions with local evidence. All outputs and session layouts below are **documented expectations or illustrations**, not observations from your own machine.

## 3. Mental model — separate the terminal display from the workload

### 3.1 Why an ordinary terminal is not enough

Without a multiplexer, a shell and its jobs normally use the terminal supplied by the local emulator or remote login service. If that terminal disappears, session teardown or hangup handling may affect the jobs. Lesson 25 introduced `nohup` and `disown`, which solve narrower signal and shell-job-table problems. Neither gives you a reconnectable terminal display.

A multiplexer maintains its own virtual terminals. Your outer terminal runs an attached client that relays keystrokes and renders output. The server or persistent Screen session manages the terminal state and the applications behind those virtual terminals. Detaching normally removes the display connection, not the application.

```text
Local terminal or remote login terminal
           |
     attached client/display
           | local IPC (socket)
     multiplexer server/session on execution host
           |
     +-----+-------------------------+
     |                               |
  window A                        window B
  pane / virtual terminal          pane / virtual terminal
     |                               |
   Bash -> bounded worker         Bash -> inspect files
```

After intentional detach:

```text
Outer terminal -> ordinary shell prompt

Multiplexer server still alive on the same host
     |-- window A / shell / worker (if still running)
     `-- window B / shell

New authorized terminal -> attach -> same server and virtual terminals
```

A pseudo-terminal (PTY) is a pair of kernel interfaces. The multiplexer controls the master side; the shell/application uses the slave side like a terminal. Terminal input, output, dimensions and signal-related behavior can be mediated by the multiplexer. The server can keep the PTY master open while the outside display disappears. Each pane/window shell still has its own working directory, variables and shell job table. Readline and terminal programs run against the inner terminal, not directly against the disconnected outer one.

A tmux server can manage several sessions on one socket; each session links one or more windows, and a window contains panes. Screen normally has a persistent process per session, with windows and one or more displays. Screen regions are display subdivisions that show existing windows, not automatically independent new shells. A multiplexer session is not the same concept as a Linux kernel process session (SID).

### 3.2 Vocabulary and scope

| Term | Meaning | Failure boundary |
|---|---|---|
| Outer terminal | Current emulator or authorized remote-login terminal | May close without closing inner virtual terminals. |
| Client / attached display | Interface to the multiplexer | Can detach, reconnect or lose connectivity. |
| Server / Screen session process | Owns terminal-management state | If it stops, its managed interactive environment is lost. |
| Session | Named collection of terminal workflows | Exact identity includes execution host, user and socket namespace. |
| Window | A selectable terminal workspace | Closing it can terminate its associated applications. |
| tmux pane | Independent PTY/application within a window | Splitting creates another terminal; not a CPU or GPU allocation. |
| Screen region | Part of a display showing a Screen window | Removing the region need not terminate the window. |
| Scrollback | Bounded history of displayed output | Not a durable or complete log. |
| Workload | Program/process performing actual computation | Can fail independently of every display component. |

### 3.3 Persistence is conditional

| Event | Expected behavior under ordinary defaults | What to verify |
|---|---|---|
| Intentional detach | Session stays available; running applications may continue | List exact session, reattach, inspect results. |
| Client/network disconnection | Often recoverable if server and applications survive; Screen autodetach is normally enabled | Reconnect to same host/account/socket; do not start duplicates. |
| Application exits with failure | Shell may remain, even though work failed | Status and application-specific evidence. |
| Last shell/window exits | Normally session ends; tmux server normally exits when empty | Session inventory and process completion. |
| Server crash or termination | Virtual terminal state lost; application survival is not guaranteed | Recover from external logs/checkpoints, not scrollback. |
| Host reboot, VM stop, container deletion, scheduler eviction | Multiplexer cannot preserve volatile processes across these events | External storage, orchestrator and recovery policy. |

Screen's `autodetach` option and tmux's session/server options can change defaults. Site login policies may terminate remaining user processes. A disconnect is not a guarantee of either survival or failure. Even a surviving process may be blocked, stopped, out of memory, or producing invalid results.

## 4. Command and keyboard reference

### 4.1 Discover and understand the commands

Read `man tmux` or `man screen` when installed. If unavailable locally, consult the [tmux project guide](https://github.com/tmux/tmux/wiki/Getting-Started) or [GNU Screen manual](https://www.gnu.org/software/screen/manual/) for functional command discovery; select documentation matching the release you intend to use. Ubuntu and Debian packages, WSL distributions and VM images may supply different versions or omit the tools. Containers may lack an interactive PTY or a suitable socket directory; WSL shutdown and VM/container teardown can end sessions. Use installed-version manuals rather than assuming the same options across releases; these are not POSIX shell builtins. The following is normal usage syntax, for recognition only. The guided lab adds private socket selection and controlled startup; do not copy the generic examples into a shared environment.

| Operation | tmux | GNU Screen |
|---|---|---|
| Version | `tmux -V` | `screen --version` |
| Create named session | `tmux new -s NAME` | `screen -S NAME` |
| Detach from inside | Ctrl-B then `d` | Ctrl-A then `d` |
| List sessions | `tmux ls` | `screen -ls` |
| Reattach a known session | `tmux attach -t NAME` | `screen -r FULL_ID` |
| Start detached (reference) | `tmux new-session -d -s NAME` | `screen -dmS NAME` |
| End a shell normally | `exit` at its prompt | `exit` at its prompt |

`NAME` and `FULL_ID` are placeholders, not literal values. Screen normally lists an identifier such as `12345.cli-lab-example`, including a PID component. tmux has session names and IDs (such as `$0`); use an exact name or stable ID, not an ambiguous prefix. Both have additional options to share or forcibly detach clients; those are outside this lab. Do not use bare attach/resume, forced detach, global server shutdown or commands that affect every session.

An outer-shell command launches the multiplexer client. The multiplexer prefix controls the display; commands typed at an inner Bash prompt execute in that shell. Ctrl-B means hold Ctrl and press `b`, then release both keys before the next key. Ctrl-A is analogous. Do not type the words `Ctrl-B d` at a shell prompt. Key bindings can be customized; confirm defaults with the local manual and help screen.

| Default action | tmux prefix Ctrl-B then… | Screen prefix Ctrl-A then… |
|---|---|---|
| Detach | `d` | `d` |
| Create window | `c` | `c` |
| Next / previous window | `n` / `p` | `n` / `p` |
| Choose by number | `0` … `9` | `0` … `9` |
| List windows | `w` (tree) | `w` (list) |
| Split into left/right | `%` | `\|` (regions) |
| Split into top/bottom | `"` | uppercase `S` (regions) |
| Focus another subdivision | `o` or arrow key | Tab |
| Command prompt | `:` | `:` |
| Help | `?` | `?` |

These create-window defaults may start a login or configured shell; use the explicit clean-shell commands in the guided lab instead. In Screen, after splitting, focus the new blank region and select a window to display. In tmux, splitting starts a new pane process. Closing an application with `exit` is different from hiding its view.

### 4.2 Status and identity

A successful creation/attach command establishes that the requested operation succeeded, not that a worker succeeded. Interactive detach returns control to the outer prompt; the client exit status is not the inner shell's last command status. Listing an empty socket namespace can return nonzero; inspect the message and status, not a hard-coded universal value. Screen quiet-list mode even has specialized status codes; it is not used in this lesson.

## 5. Laboratory admission and fixture

Use a normal-user authorized local Linux VM, native Linux or approved WSL environment, with an interactive terminal and a trusted Bash executable at `/bin/bash`. Do not use a production host or a shared terminal session. Do not run as root, install software, change system config, open new network connections, or nest one multiplexer inside another. The outer terminal must be a separate ordinary Bash shell. Start a disposable child Bash from an ordinary authorized terminal using `env -u BASH_ENV -u ENV HISTFILE=/dev/null /bin/bash --noprofile --norc -i`; do not nest multiplexers. Exit this child after cleanup so temporary environment changes cannot affect the original shell. Verify your lab home is an approved real directory, not a symlink or host-mounted share. If the admission checks fail, stop and resolve them through lesson 02.

Run this read-only preflight in the outer Bash:

```bash
id -u
printf 'TERM=%s\n' "${TERM-}"
test -t 0 && test -t 1 && printf '%s\n' 'interactive terminal available'
printf 'TMUX=%s STY=%s\n' "${TMUX:+set}" "${STY:+set}"
if command -v tmux >/dev/null; then tmux -V; else printf '%s\n' 'tmux unavailable'; fi
if command -v screen >/dev/null; then screen --version; else printf '%s\n' 'screen unavailable'; fi
```

Require nonzero UID, a usable `TERM` (not `dumb`), the interactive-terminal marker, and neither nesting variable set/nonempty. Review executable resolution, installed version, terminal capabilities and local policy before use. If both are absent, skip live sequences and use section 8. If only one is present, complete only its branch; compare the other on paper. Do not substitute an unrelated package or assume package installation is authorized.

Use a fresh workspace for each branch. In the same outer shell:

```bash
umask 077
lab=$(mktemp -d -- "$HOME/linux-cli.XXXXXXXX") && cd -- "$lab" && pwd -P
```

Continue only if creation and navigation succeeded and the printed canonical path is your new authorized directory. Preserve the `lab` variable and record its path privately. For the Screen branch, require a non-setuid installation that honors `SCREENDIR`; review system Screen initialization or obtain administrator confirmation that it is safe for this sandbox. If isolation cannot be established, do not launch Screen. For tmux, use a new explicit socket path and empty configuration; review local documentation for any system configuration behavior before launch. Keep the path short enough for a Unix-domain socket (long home paths may fail); do not switch to a shared default socket to work around a failure.

```bash
mkdir -m 700 -- input logs screen-sockets &&
printf 'alpha\nbeta\ngamma\n' > input/sample.txt &&
: > empty.conf &&
session="cli-lab-${lab##*.}" &&
printf 'session=%s\n' "$session"
```

Stop on a nonzero setup status. The generated suffix identifies this lab; it is not an authentication token. For later reconnection record the host/account, exact lab path, private socket path and session name; no passwords or secrets. The expected input is 17 bytes, three newline-terminated lines. `screen-sockets` is mode 700, created inside a private directory. Never delete a socket while a server may still be using it.

## 6. Guided tmux experiments (live only if installed)

All five experiments in this section form one sequential session lifecycle. Use the fresh fixture from section 5. Label your evidence T1–T5. If a step fails, do not proceed with guessed session identity.

### T1 — Create, identify, detach, list, reattach

In the outer shell:

```bash
socket="$lab/tmux.sock"
test ! -e "$socket" && test ! -L "$socket" &&
env -u BASH_ENV -u ENV HISTFILE=/dev/null SHELL=/bin/bash \
  tmux -S "$socket" -f "$lab/empty.conf" new-session -s "$session" -n work -c "$lab" \
  /bin/bash --noprofile --norc -i
```

`-S` uses this private socket only, `-f` selects the synthetic configuration, `-s` names the session, `-n` names the first window, and `-c` selects its directory. The explicit shell arguments avoid normal Bash startup files. `HISTFILE=/dev/null` avoids ordinary history persistence in the clean Bash shells. Do not reuse existing sockets or set global multiplexer options.

Inside the pane at its prompt:

```bash
printf '%s\n' session
marker=tmux-owned
printf 'pid=%s marker=%s\n' "$$" "$marker"
pwd -P
```

Write down the observed PID, marker and canonical path. Press Ctrl-B then `d`. At the outer prompt:

```bash
tmux -S "$socket" list-sessions
tmux -S "$socket" attach-session -t "=$session"
```

Expected: the list includes the one named session; the attach returns to the same shell. Inside it, repeat the PID/marker print. The PID and marker should match unless the shell was replaced; matching evidence is stronger than seeing a familiar prompt. A new client does not mean a new inner shell.

### T2 — Create a second window and inspect the source

Inside the attached session, press Ctrl-B then `:` to open tmux's command prompt (not Bash). Type `new-window -n inspect /bin/bash --noprofile --norc -i` and press Enter. In the new shell:

```bash
pwd -P
printf 'pid=%s marker=%s\n' "$$" "${marker-unset}"
cat -- input/sample.txt
```

Expect a distinct PID, `marker=unset`, and the same source contents. If the new shell starts in a different directory, navigate to the exact recorded lab path (quote it), then verify before reading. Use Ctrl-B then `p` and Ctrl-B then `n` to switch; use the status line/window names to confirm. No global environment was changed by the unexported marker. Window creation does not move a running application from the first window.

### T3 — Split and focus panes

Return to the `inspect` window. Ctrl-B then `:`; enter `split-window -h /bin/bash --noprofile --norc -i`. The expected layout is two side-by-side panes in `inspect` (terminal size permitting). At the new pane prompt, check `pwd -P`, `printf 'pid=%s\n' "$$"`, and `tty`. Compare with the first pane; use Ctrl-B then `o` to change focus. The two terminal devices and shells should differ. Do not type into a pane until you know which shell has focus.

Exit only the newly created idle pane with `exit`; expect the other inspect pane to remain. If the pane is too small or the terminal cannot draw it, stop and record the limitation; do not change unrelated terminal settings. Return to `work` using the window selector.

### T4 — Run a finite task while detached

At the verified `work` Bash prompt, ensure the directory is the exact lab and no job is already running. Use the bounded task in section 7. Detach using Ctrl-B then `d` while the task runs, or immediately after it completes if typing took longer than the task. List the same session and reattach using T1's exact commands. Inspect the output and status as section 7 specifies. Record whether the detach actually overlapped execution; if not, do not label the result as execution during detachment. Repeat with a fresh fixture only if necessary.

### T5 — Close the owned session normally

Ensure the bounded worker is complete, collect evidence, exit the `inspect` shell and the `work` shell individually with `exit` (confirm idle prompts). After the last shell exits, expect the session to disappear under default settings. In the outer prompt, run `tmux -S "$socket" list-sessions`, capture its status immediately using `printf 'list_status=%s\n' "$?"`, and interpret the message. A missing server/socket is expected when the last session ends; a permission or invalid-path error is not evidence of cleanup. Do not use `kill-server` even if the private socket is intended for only one session. Apply section 10 cleanup only after normal termination is confirmed.

## 7. Guided GNU Screen experiments and common bounded task

Use a separate fresh fixture, even if you completed tmux. The following five Screen experiments are sequential; label evidence S1–S5. Use only an approved Screen installation that accepts the private socket directory. Screen can read system initialization independently of the chosen user rc file; `-c` is not by itself an isolation guarantee.

### S1 — Create, identify, detach, list, reattach

In the outer shell, use:

```bash
export SCREENDIR="$lab/screen-sockets"
screen -ls
```

Require the listing to identify the intended private directory with no sessions. An empty listing can be nonzero. If Screen ignores the directory or reports another path, stop without attaching. Then create the named session:

```bash
env -u BASH_ENV -u ENV HISTFILE=/dev/null SHELL=/bin/bash \
  screen -c "$lab/empty.conf" -S "$session" /bin/bash --noprofile --norc -i
```

Inside Screen:

```bash
printf '%s\n' session
marker=screen-owned
printf 'pid=%s marker=%s\n' "$$" "$marker"
pwd -P
```

Detach with Ctrl-A then `d`. List with `screen -ls`. Read the full identifier from the private listing and assign it to `full_id` in the outer shell (e.g. type `full_id='12345.cli-lab-EXAMPLE'` using the actual identifier, never the example). Verify the name exactly matches the lab session and is the only owned match. Reattach with `screen -r "$full_id"`. Repeat the PID and marker print. Expected: same inner shell and marker. If already attached, do not force another client off; verify ownership and connection state first.

### S2 — Multiple windows

At the attached session, Ctrl-A then `:` opens Screen's command line. Enter `screen /bin/bash --noprofile --norc -i` to start a second clean shell. Run `pwd -P`, `printf 'pid=%s marker=%s\n' "$$" "${marker-unset}"`, and inspect `input/sample.txt` only from the correct lab. Use Ctrl-A then `w` to see window numbers; Ctrl-A then `n` or `p` switches windows. Expect different PIDs and independent unexported variables.

### S3 — Regions are not new processes

With two idle windows, press Ctrl-A then uppercase `S`. A second region should appear, initially blank. Ctrl-A then Tab moves focus. Select the other already-created window by its observed number (Ctrl-A then the digit). Compare the two shells' PIDs and `tty` values; displaying a preexisting window did not create another shell. Use Ctrl-A then uppercase `Q` to retain only the current region; use window selection to confirm the other window still exists. Removing a region is not the same as exiting a window. Layout behavior on reattach can vary; do not rely on a particular arrangement.

### S4 — Bounded work during detachment

Return to the original verified lab window and run the common task below. Detach with Ctrl-A then `d`, list the private directory and reattach with the exact `full_id`. Record actual overlap and completion evidence as for T4. Do not intentionally disconnect an actual SSH connection for this lesson.

#### Common task for T4 and S4

At the idle inner shell, confirm `pwd -P` equals the lab path; `logs/task.log` must be absent. Run this finite workload (the subshell limits noclobber to the task):

```bash
(set -C; { printf 'START\n' && sleep 8 && cat -- input/sample.txt && printf 'COMPLETE\n'; } > logs/task.log)
worker_status=$?
printf 'worker_status=%s\n' "$worker_status"
```

The foreground workload lasts roughly eight seconds plus execution overhead; it is not a background daemon. The multiplexer can accept its own detach prefix even while the foreground application is running. The first line starts the log, `&&` prevents the final marker after a failed earlier command, and noclobber protects a preexisting regular log from replacement. Capture the status in the same shell immediately (the next two lines above). If detaching before the assignment, enter the remaining two lines upon return as soon as the prompt appears, before any other command. If you pasted all three lines, the shell may have already executed the assignment and print by the time you return; inspect the saved value. Do not assume a fixed timing.

At the same shell, after the task finishes:

```bash
cat -- logs/task.log
printf 'saved_status=%s\n' "$worker_status"
wc -l -c -- logs/task.log
```

Expected log (not observed):

```text
START
alpha
beta
gamma
COMPLETE
```

Expected status 0, five lines, 32 bytes: `START\n` = 6, source = 17, `COMPLETE\n` = 9. The marker and counts do not alone establish content validity; compare all lines with the expected sequence. If the source disappears, the task fails and may leave a partial log without `COMPLETE`. Do not relaunch into that file. Preserve failure evidence, investigate, and use a fresh fixture for retry. This finite task is a teaching example, not an atomic production publication protocol.

### S5 — Terminate only the owned windows

Confirm worker completion and capture the evidence. Exit each of the two idle inner shells normally, switching to the remaining window if necessary. At the outer prompt use `screen -ls` and immediately capture its status with `printf 'list_status=%s\n' "$?"`. Expect no active session for this private directory; if a dead socket remains, record it and stop for authorized diagnosis rather than removing it or using blanket wipe commands. Finish with section 10.

## 8. Documented simulation, recovery and troubleshooting

### 8.1 When the tool is missing

Complete this paper exercise for both tools (or for the unavailable one). Do not execute unavailable commands, fabricate transcripts, or count a Bash background job as multiplexer verification.

| Step | tmux expected state | Screen expected state |
|---|---|---|
| Before creation | No session on fresh private socket | No session in private directory |
| Create unique session | Client attached, one window/pane | Display attached, one window |
| Set marker and record PID | Inner shell retains state | Inner shell retains state |
| Detach | Client exits, session persists | Display detaches, session persists |
| List | Named session visible | Full ID visible, detached |
| Reattach | Same shell/PTY if unchanged | Same shell/window if unchanged |
| Add second view | Window or new pane, separate shell | Window creates shell; region shows window |
| Run finite task and detach | Task can continue | Task can continue |
| Return | Check status, exact file and marker | Check status, exact file and marker |
| Exit all owned shells | Normally no session/server | Normally no session |

Annotate each state as a prediction, not an observation. Draw the client/server/PTY relationship, then explain what changes when the host fails. You may run the common task once in ordinary clean Bash using a private fixture to practise status and output validation; that is **not** evidence of multiplexer persistence. Mark T1–T5 or S1–S5 live verification pending until an approved installed tool is available.

### 8.2 Reconnecting after an unexpected disconnection

1. Re-establish authorized access through the existing approved login procedure; do not configure new SSH access here.
2. Confirm the same execution host, account and lab path. A local shell or different VM/container may look identical but use a different socket namespace.
3. Recover the recorded private socket path (tmux) or `SCREENDIR` and full ID (Screen); check directory ownership and integrity. Inspect the exact listing. Never attach to an unknown session or guess a partial name.
4. If the expected session is present and detached, attach with the exact target as in T1/S1. If an old client is still attached or the target is missing, investigate without forced detachment or starting duplicate work.
5. Inspect the worker status/output/checkpoint independently. If the host or server failed, recover only from validated durable artifacts through the workload's own restart policy.

If the lab is missing, a socket is inaccessible, or there is unexpected state, stop rather than using elevated permissions or changing socket permissions. A surviving server on one host is not accessible merely because a new client is running on another host.

### 8.3 Common errors

| Symptom | Likely distinction / next safe check |
|---|---|
| Command not found | Tool unavailable or PATH problem; use lesson 13 and simulation. |
| Terminal open failed / unknown TERM | Verify actual interactive terminal, terminfo and local documentation; do not invent TERM values. |
| Prefix does not work | Check attached status, binding configuration and focus; use the tool's local help. |
| No sessions / no server | Wrong host/socket, session ended, or server absent; inspect recorded identity. |
| Duplicate or ambiguous names | Use exact tmux name (`=NAME`) or verified full Screen identifier; never attach by guessing. |
| Permission or socket-path errors | Check approved ownership, path length and private namespace; never chmod shared sockets or use root. |
| Session present, log incomplete | Task may be running, stopped or failed; verify in the correct shell, preserve logs. |
| Scrollback no longer shows output | History may be bounded; check explicit log files. |
| Pane/region disappears | Determine whether process exited or just display changed. |
| Existing sessions unexpectedly listed | Stop. Namespace isolation failed or path is not yours. |

## 9. Engineering applications and trade-offs

| Engineering use | Useful interactive workflow | Production boundary |
|---|---|---|
| Software/backend engineering | One window for a build, another for log inspection | CI and service supervision own release and uptime. |
| Data engineering | Bounded dataset sample check plus inspection | Scheduler controls retry, lineage and atomic publication. |
| ML/AI engineering | One pane for a small experiment, one for metric/log inspection | Training jobs require resource requests, checkpointing, artifact tracking. |
| MLOps/DevOps/SRE | Authorized remote debugging while preserving terminal context | Monitoring, incident audit, process supervisor and controlled rollouts remain necessary. |
| AI infrastructure | Compare a worker's logs and resource observations in distinct terminals | Multiplexers do not grant GPUs, enforce quotas, or restart workloads after node loss. |

Worked reasoning: two independent 8-second tasks could finish in roughly 8 seconds rather than 16 if they run concurrently with sufficient resources. That is an idealized 2× improvement, not a guarantee; the multiplexer only offers independent terminals. CPU, memory, GPU, disk and scheduler constraints determine actual throughput. Four tmux panes are four virtual terminal contexts, not four dedicated compute allocations; multiple Screen regions may even display the same window. Detached jobs can continue consuming paid cloud compute. Closing a laptop display does not stop a remote billable workload. Keep resource limits, completion criteria and stop procedures explicit.

Use a multiplexer for interactive continuity and ad hoc inspection. Prefer a durable job runner, service manager or scheduler when execution must survive failures, restart automatically or meet audit and resource requirements. Production orchestration belongs to later modules. Never share sockets, enable multiuser access or export terminal captures containing credentials. Scrollback, logs and clipboard data can retain secrets; synthetic files only in this lab. Treat a terminal session as equivalent to access to the processes and data it controls.

## 10. Evidence, cleanup and mastery

Record an evidence table for each live experiment or simulated step:

| ID | Tool/version and exact private identity | Predicted state | Observed state or simulation | Status/log evidence | Cleanup result |
|---|---|---|---|---|---|
| T1 or S1 | Fill locally | Fill locally | Fill locally | Fill locally | Fill locally |

Capture only synthetic evidence, never real terminal history, credentials or session/socket details from shared environments. A successful client operation alone does not demonstrate a worker's result. Record whether the actual worker was active during detachment; distinguish observed from expected. Preserve evidence in your approved learner notes before cleanup.

After the last owned shell is closed, verify the exact private listing shows no active session (or tmux reports no server on the recorded private socket). For simulation only, if no multiplexer was launched, record that fact instead of running an unavailable listing command. Check `ls -la -- "$lab" "$lab/logs" "$lab/screen-sockets"`. If a socket or unknown file remains, do not remove it; record unresolved cleanup and obtain authorized assistance. Verify `lab` is still the exact authorized directory; if it is unset, altered, or not your own fixture, stop. From the outer prompt, after evidence preservation:

```bash
cd -- "$lab" && pwd -P
```

Continue only on success and exact path match. Inspect named files; if `logs/task.log` exists, remove that one synthetic log only. A missing optional log is acceptable in simulation; stop for unexpected entries, including a symlink or nonregular log. Confirm the original input and empty configuration are regular synthetic files, not symlinks.

```bash
if test -f logs/task.log && test ! -L logs/task.log; then
  rm -- logs/task.log
fi
rm -- input/sample.txt empty.conf &&
rmdir -- input logs screen-sockets &&
cd -- "$HOME" && rmdir -- "$lab"
```

`rmdir` refuses nonempty directories. Never substitute recursive removal, kill-all commands, stale-socket wiping, or another user's session path. Exit the disposable outer shell after cleanup; its temporary `SCREENDIR` assignment does not modify the original shell. Leave normal user configurations and unrelated processes unchanged.

### 10.1 Independent practice (no solutions before attempting)

Use fresh fixtures for independent attempts; if no tool is installed, produce state diagrams and predicted transcripts marked simulated. Do not use real services or long jobs.

1. Explain why a terminal emulator and a multiplexer client are not identical; draw both sides of a PTY.
2. Create a unique session with your installed tool and establish identity using a shell variable and PID, then detach and recover it.
3. Compare two independently created windows. Predict what happens to an unexported variable and test your prediction.
4. Design a two-view layout for a finite validation task and output inspection; explain the difference between a tmux pane and Screen region.
5. Show evidence that a worker completed while detached, or explicitly explain why your timing did not establish that fact.
6. Predict a safe recovery procedure when the expected session is missing after reconnecting to a different host.
7. Use a fresh fixture to test a failed bounded task caused by a missing synthetic input; record status, partial output and why retrying into that log is unsafe.
8. Compare `nohup`, `disown`, tmux and Screen for one-off interactive work versus durable production execution.
9. Given two simultaneous 8-second tasks and a resource bottleneck that serializes them, calculate the idealized elapsed time and explain why the display count is irrelevant.
10. Close only the owned windows, verify the correct namespace has no active session, preserve evidence and clean up with explicit paths.

### 10.2 Mastery gate

| Competency | Required evidence |
|---|---|
| Conceptual reasoning | Explain client/server/PTY, window versus pane/region, host versus display failure without notes. |
| Live operation | One approved installed tool: create, detach, list, reattach, prove same shell, manage multiple views and terminate safely. |
| Workload verification | Exact output, saved status, overlap evidence or an honest limitation; diagnose controlled failure. |
| Operational judgment | Recover by exact identity; reject unsafe attach, force-detach and global termination. |
| Safety | No real config modifications, secrets, unrelated session access, unbounded workloads or residual lab processes. |
| Cleanup | Verify no owned sessions remain, preserve evidence, remove only known files and empty directories. |

All safety and conceptual competencies must be met. Live operation and workload evidence are mandatory for full mastery on at least one tool. Simulation satisfies conceptual practice only; mark live mastery **pending** when neither tool is available or isolation fails. Revisit lesson 25 if job, process and terminal boundaries remain unclear. Repeat a failed competency with a fresh fixture before claiming mastery.

## 11. Key takeaways and next lesson

Detach a client, not a workload. A multiplexer keeps virtual terminals accessible while its server and the execution host survive. Session names and socket namespaces are part of target identity. A window, pane or region is not a scheduler or resource allocation. Check actual task completion independently and close only the sessions you created.

Later, apply these skills in [Lab 05 — Persistent terminal session and background job](../Labs/05-persistent-terminal-session-and-background-job-lab.md) and the [reliable command-line job runner project](../Projects/03-reliable-command-line-job-runner-with-logs-and-exit-codes.md). Next: [27 — Date, cal, time zones, and timestamps](27-date-cal-timezones-and-timestamps.md), which introduces reproducible time representation for engineering logs.
