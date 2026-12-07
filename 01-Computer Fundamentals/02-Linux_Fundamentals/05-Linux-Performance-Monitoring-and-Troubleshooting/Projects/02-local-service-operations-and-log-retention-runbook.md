# Project 02 — Local Service Operations and Log Retention Runbook

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `02-Linux-Filesystem-and-System-Administration/`  
**Directory:** `Projects/`  
**Scheduled file:** 61/70  
**Type:** Integrated practical project — operations, controlled incident, recovery and technical defense  
**Suggested effort:** 4–6 active hours, excluding guest setup/remediation  
**Environment:** Authorized disposable Linux VM with a working systemd user manager and accessible journal  
**Resources:** CPU only; synthetic text, no network listener, GPU or paid service

## 1. Project brief and learning outcomes

A small data engineering team needs a local maintenance job that validates a synthetic request, records a success marker and leaves an auditable log. The operator needs to distinguish successful activation from correct work, investigate a controlled failure, schedule exactly one additional run, manage file log growth and document safe recovery. You will build the service, not merely describe it. It deliberately has no web endpoint, real dataset, credentials or external side effects.

At completion you should be able to:

- Choose a least-privilege execution identity and verify its actual context.
- Prepare a trusted toolchain and validate a user service and its executable.
- Explain the unit lifecycle, activation, enablement, stop, restart, reload and manager configuration reload.
- Correlate service results, application output, UTC timestamps, journal records and functional artifacts.
- Diagnose a known nonzero exit and recover using a verified configuration without broadening access or disabling security controls.
- Configure and observe one bounded timer activation, then remove its schedule.
- Design, debug and, when admitted, exercise a private log rotation policy with independent integrity and capacity checks.
- Produce a reproducible operational runbook, patch plan, incident timeline and cleanup evidence.

### 1.1 Success contract

| Requirement | Independent oracle |
|---|---|
| Valid request `ok run01` | Exact token, `result=ok`, intended UID and UTC timestamp in newly produced marker; result success and exit 0 |
| Controlled request `fail run02` | Service reports failure and exit 42; failed token in logs; prior successful marker unchanged |
| Remediation `ok run03` | Fresh marker for run03 and success; failed condition no longer present in current invocation |
| Timer `ok timer01` | Exactly one new success event for timer01 and matching marker; timer stopped after observation |
| Log retention | Private policy validates; actual rotation, if attempted, preserves previous bytes and restrictive mode; count and budget explained |
| Cleanup | No project activation or enablement remains; only exact owned artifacts removed after evidence export |

These are expected results, not observed evidence. A successful `systemctl` command alone is never the functional oracle.

## 2. Curriculum integration and prerequisite admission

| Upstream reference | Reuse |
|---|---|
| `01-Computer & Digital Foundation/` | Process identity, OS lifecycle, storage, clock and VM isolation |
| `00-Stage-1-Overview/` | Safe-command policy, lab setup, version register and mastery gates |
| `01-Linux-Fundamentals-and-Command-Line/` | Quoting, Bash functions, traps, file operations, exit status and debugging |
| SC01–SC04 | File paths, metadata, modes, capacity, checksums and comparisons |
| SC05, 24–26, 40 | Trusted packages and patch planning |
| SC06, 27–30, 47 | Service units, lifecycle, journal and logrotate |
| SC07, 31–34 | Timers, time synchronization, locale/host awareness |
| SC08, 35–36, 48 | Bounded resource use; no kernel changes |
| SC09, 37, 41–42, 49 | Credential hygiene, DAC/MAC diagnostics |
| SC10, 38–39 | Last-good copy and rollback reasoning |
| `Labs/05-package-installation-and-repository-inspection.md` | Reuse package provenance and transaction evidence |
| `Labs/06-systemd-service-status-and-journal-investigation.md` | Reuse successful/failed service and journal evidence |
| `Labs/07-scheduled-job-with-cron-or-systemd-timer.md` | Reuse bounded scheduling and cancellation evidence |
| `Projects/01-secure-shared-data-and-model-workspace.md` | Reuse identity and permission reasoning, not its shared directories or accounts |

Retrieve actual prerequisite records. If missing, revisit the corresponding lesson or lab. Do not claim that a filename or previous generated document establishes mastery. Later modules own advanced text processing, remote administration, performance monitoring, distributed observability and production platform engineering. Project 03 owns multi-generation backup and disaster recovery; the small rollback copy here is not that project.

### 2.1 Entry diagnostic (without AI)

Explain why root is unnecessary, why `systemctl --user` and system-wide `systemctl` address different managers, what a nonzero process exit means, why a directory needs execute permission to traverse, and what `df` versus `du` measures. Predict the effects of `umask 077` and of a rename-based rotation. Demonstrate a safe private file and immediate exit-status capture. If any answer is unclear, remediate before modifying a guest.

## 3. Safety, environment and change contract

| Class | Allowed in this project |
|---|---|
| R — read-only | Version, identity, bounded local logs, status, mount and capacity inspection |
| F — fixture-only | Private Bash script, synthetic request/marker/log, candidate unit files, private logrotate config/state |
| V — admitted disposable guest | Dedicated account provisioning, approved package install, loading/starting/stopping only named user units |
| H — high impact | Not executed: system-wide journal changes, kernel settings, storage mounts, reboot, system service changes, security policy changes |

Use a supported Ubuntu LTS or equivalent systemd-based disposable guest with a Linux-native home, hypervisor console, snapshot and independently readable backup as appropriate. No shared host folders, passed-through devices, customer data, real keys or production systems. Use one guest and one service; maximum planned 20 activations, each at most 15 seconds, a few KiB of synthetic data per run, and less than 1 MiB project logical data. Allow at least 16 MiB free space and 100 free inodes on the target as a conservative lab admission floor; stop if host/guest storage is constrained. Those thresholds are teaching choices, not universal production sizing or hard resource caps. Account/package setup has its own reviewed resource budget. No new cloud account or spend.

**Stop** if a path/identity is ambiguous, the target exists unexpectedly, the session is privileged, the user manager is unavailable, a command fails unexpectedly, log files are not private regular files, a timer repeats, MAC denies access, or recovery is not possible. Do not retry by adding sudo, changing global journald/logrotate settings, enabling linger, disabling MAC, or switching to a system service. A snapshot may not cover host shares or secondary disks. Preserve evidence before resetting a failed unit or reverting.

| Platform | Decision |
|---|---|
| Admitted systemd VM | Full track after capability checks |
| WSL 2 | Read-only or private script/rotation comparison if authorized; do not change WSL settings; full VM gate remains pending if user manager/journal cannot be verified |
| Native workstation | Private non-root script/rotation only; no system/account changes |
| Restricted container | Private non-root script and static candidate validation if supported; do not mount host sockets or use privileged containers |
| No manager/journal | Simulate lifecycle on paper, test script independently; label live gates P (pending) |

### 3.1 Dedicated account

Use a pre-provisioned, dedicated local **non-administrative** guest login `svcproj02` with home `/home/svcproj02`. It is both the lab operator and service identity; in production those roles are usually separated. This account needs a normal interactive guest console login for its user manager. Do not use a production daemon identity or assign administrative groups. If the account is absent, an authorized guest administrator may provision it after checking that `getent passwd svcproj02` and `getent group svcproj02` report no existing records (normally status 2), and that `/home/svcproj02` is absent including symlinks. Stop on name/path collisions or lookup ambiguity. Example for Ubuntu/shadow-utils only, after verifying local manuals and approval:

```bash
sudo useradd --create-home --user-group --shell /bin/bash svcproj02
sudo passwd svcproj02
```

Run these separately in the admitted administrator console and check each result. Set a unique lab-only password interactively; never record it or pass it as an argument. Verify `getent passwd svcproj02`, `id svcproj02`, the home ownership and group membership; audit privileges using the administrator's authorized `sudo -l -U svcproj02` and local policy. No sudoers modifications. Use the guest console to log in directly as the dedicated user, not a root shell, `su` session or `sudo systemctl --user`. Do not grant journal groups just to make the exercise work. If access is restricted, mark that portion pending. Account deletion is unnecessary: discard the admitted guest after exporting evidence.

### 3.2 Trusted software and environment inventory

Required: Bash, GNU coreutils, util-linux, systemd, journalctl, logrotate and a supported filesystem. Inspect installed tools first; installation is conditional. As the admitted operator:

```bash
id
printf 'Home: %s\n' "$HOME"
cat /etc/os-release
uname -r
ps -p 1 -o comm=
for cmd in bash stat date mktemp mv grep cmp sha256sum df du findmnt systemctl journalctl systemd-analyze logrotate; do
    command -v "$cmd" || printf 'Missing: %s\n' "$cmd"
done
systemctl --version
logrotate --version
findmnt --target "$HOME"
df -h -- "$HOME"
df -i -- "$HOME"
```

Check identity and policy before continuing. On Debian/Ubuntu, a missing `logrotate` is the only optional installation in this plan. In the authorized administrator session, inspect `apt-cache policy logrotate`, `apt-cache show logrotate`, approved sources and `apt-get -s install logrotate`. Record candidate/version, origin, authentication policy, dependencies and size. If a repository refresh is needed, use only the approved distribution repository and authorized update procedure from Lab 05; do not bypass signature failures, add unknown keys or auto-confirm changes. If explicitly approved, `sudo apt-get install logrotate` (no `-y`); review transaction before confirming. Verify with `dpkg-query -W logrotate` and `logrotate --version`. Fedora/RHEL equivalents: review `dnf info logrotate` and `dnf --assumeno install logrotate` (decline status can be nonzero), then approved `sudo dnf install logrotate`, `rpm -q logrotate`. Do not install a second init system in a container. Package changes and any new default rotation timer are guest-level effects; record them, do not alter the distro's rotation schedule. Guest rollback is safer than speculative package removal/downgrade.

### 3.3 Manager and time checks

```bash
systemctl --user show-environment >/dev/null
systemctl --user is-system-running
systemctl --user show -p Version
journalctl --user -n 0 --no-pager
date -u '+%Y-%m-%dT%H:%M:%SZ'
timedatectl status
```

Check status immediately after each command if assessing it; `is-system-running` can report degraded for unrelated failures. Do not repair unrelated units. No full environment dump is needed. UTC avoids local-time ambiguity; a clock display does not prove synchronization. Record synchronization state if available; if unknown or inconsistent, do not make precise cross-host timing claims. `OnActiveSec` uses a relative monotonic timer, not a wall-clock calendar schedule; journal and application wall-clock timestamps can still jump. No time/hostname/locale changes are needed. Record local `man systemd.service`, `man systemd.exec`, `man systemd.timer`, `man systemctl`, `man journalctl`, `man logrotate` versions in a private source/version record. Verify directives against installed versions before executing.

## 4. Design and architecture

```text
Dedicated non-root account (interactive guest session)
    |
    +-- systemd user manager
    |       +-- project02.service (one-shot, no restart loop)
    |       |       +-- /bin/bash -> run.sh -> validated request
    |       |       |     +-- successful atomic replacement -> health.txt
    |       |       |     +-- append synthetic events -> service.log
    |       |       +-- stdout/stderr -> accessible systemd journal
    |       +-- project02.timer (one relative activation, then stop)
    |
    +-- private logrotate config + independent state (manual execution)
    +-- private evidence and last-good request copy (not rotated)
```

The kernel executes the process with its credentials; the user manager supervises the process and records exit information. `Type=oneshot` means a task finishes rather than runs continuously. With `RemainAfterExit=no`, successful completion normally returns to `inactive/dead`. The correct success signal is the specific completed invocation and its functional artifact, not a permanently active service. A journal entry is a diagnostic clue; the independently checked marker proves the requested synthetic action. A private marker is not tamper-proof against the same account or root. The log is written once per event, with no continuous writer; rotation is performed only while service/timer are stopped. No global `/var/log` edits or journal vacuum.

### 4.1 Workspace and permission model

```text
/home/svcproj02/linux-service-project02/  (0700)
    bin/run.sh                     (0700)
    request.txt                    (0600)
    state/health.txt               (0600, created on success)
    logs/service.log               (0600)
    rotation.conf                  (0600)
    rotate.state                   (private, created by logrotate)
    candidates/                    (0700)
    evidence/                      (0700)
    recovery/request.good          (0600)
~/.config/systemd/user/project02.service
~/.config/systemd/user/project02.timer
```

Owner `svcproj02`; no shared writable code or world-readable logs. The service and operator share an identity, so this is a lab convention, not strong role separation. `umask 077` gives `0666 & ~0077 = 0600` for ordinary newly requested files, `0777 & ~0077 = 0700` for ordinary directories (assuming no overriding default ACL). Inspect actual modes, ACLs if available, and path traversal rather than relying on the calculation alone. Existing modes are not changed by umask. The program has no input from an untrusted actor, no secrets and no network.

## 5. Guided implementation

Run blocks individually in the same dedicated non-root Bash session. Do not paste the entire chapter as a script. Where a command unexpectedly fails, stop; never proceed to the next block on failed setup. `&&` chains below prevent dependent commands after a failure. Record actual status and evidence. All literal paths below assume the admitted `svcproj02` login with standard XDG config location; if this differs, adapt and revalidate before running anything.

### 5.1 Create a fresh private fixture

```bash
# Admission check; this block does not create accounts or change system files.
test "$(id -un)" = svcproj02 && test "$(id -u)" -ne 0 &&
    test "$HOME" = /home/svcproj02 && test ! -L "$HOME"
```

Continue only on status 0, after confirming physical home, mount, no host share, manager, authorization and available resources. If `XDG_CONFIG_HOME` is set to a different directory, stop; do not change it to hide a mismatch with the manager.

```bash
umask 077
P="$HOME/linux-service-project02"
U="$HOME/.config/systemd/user"
S=project02.service
T=project02.timer
# Inspect existing config ancestors and resolve path physically before any write.
# Stop if either name is known to the manager, or any ancestor is a symlink.
namei -l "$HOME/.config/systemd/user"
systemctl --user show "$S" "$T" -p Id -p LoadState -p FragmentPath
```

Both names must be unused (`LoadState=not-found`, empty fragment); if a query fails for another reason, stop. Missing config descendants can be created; existing components must be owned/controlled by the account, not externally writable or symlinks. Check the home is private; do not change an existing unrelated home or config directory to make this lab work. Verify that candidate unit paths and workspace are absent, including dangling symlinks.

```bash
test ! -e "$P" && test ! -L "$P" &&
    test ! -e "$U/$S" && test ! -L "$U/$S" &&
    test ! -e "$U/$T" && test ! -L "$U/$T" &&
    mkdir -m 700 -- "$P" &&
    mkdir -m 700 -- "$P/bin" "$P/state" "$P/logs" "$P/candidates" "$P/evidence" "$P/recovery" &&
    mkdir -p -- "$U" &&
    printf 'ok run01\n' > "$P/request.txt" &&
    cp -- "$P/request.txt" "$P/recovery/request.good" &&
    touch -- "$P/logs/service.log"
```

Inspect `stat -c '%a %U %G %F %n'` on the workspace, request, log and subdirectories. Check no unexpected ACL or mount boundary. Use `df -h -- "$P"`, `df -i -- "$P"` and `du -sh -- "$P"` for baseline; use `date -u` and record it. If a directory or mode is unexpected, discard the new fixture or safely correct only its explicitly identified objects. Do not recursively chmod a home.

### 5.2 Implement a bounded workload

Create `$P/bin/run.sh` using the following block. It checks a single line with mode and short alphanumeric token, records a start event, returns 42 for the intentional failure, and publishes a new health marker only on the success path. Log and marker failures are treated as failures. No `eval`, no untrusted shell evaluation, no endless loop.

```bash
cat > "$P/bin/run.sh" <<'SCRIPT'
#!/bin/bash
# Private fixture, admitted non-root identity, no concurrent operator edits.
set -u
umask 077
export LC_ALL=C
if (( $# != 1 )) || (( EUID == 0 )); then
    printf 'invalid arguments or privileged identity\n' >&2
    exit 64
fi
base=$1
req="$base/request.txt"
log="$base/logs/service.log"
marker="$base/state/health.txt"
if [[ ! -f "$req" || -L "$req" || ! -f "$log" || -L "$log" || -L "$marker" ]]; then
    printf 'unsafe or missing fixture object\n' >&2
    exit 65
fi
# Bound the amount of input read. The operator owns the entire fixture.
bytes=$(stat -c %s -- "$req") || exit 74
if (( bytes > 64 )); then
    printf 'request too large\n' >&2
    exit 65
fi
mapfile -t lines < "$req" || exit 74
if (( ${#lines[@]} != 1 )) || [[ ! ${lines[0]} =~ ^(ok|fail)\ ([a-zA-Z0-9_-]{1,24})$ ]]; then
    printf 'invalid request format\n' >&2
    exit 65
fi
mode=${BASH_REMATCH[1]}
token=${BASH_REMATCH[2]}
log_event() {
    local ts msg
    ts=$(date -u '+%Y-%m-%dT%H:%M:%SZ') || return 74
    msg="$ts token=$token uid=$EUID event=$1"
    printf '%s\n' "$msg" >> "$log" || return 74
    printf '%s\n' "$msg" || return 74
}
log_event start || exit 74
if [[ "$mode" == fail ]]; then
    log_event controlled_failure || exit 74
    printf 'controlled failure token=%s exit=42\n' "$token" >&2
    exit 42
fi
# Create the temporary file on the same filesystem as the marker.
tmp=$(mktemp -- "$base/state/.health.XXXXXXXX") || exit 74
trap 'rm -f -- "$tmp"' EXIT
stamp=$(date -u '+%Y-%m-%dT%H:%M:%SZ') || exit 74
printf 'token=%s\nresult=ok\nuid=%s\nutc=%s\n' "$token" "$EUID" "$stamp" > "$tmp" || exit 74
mv -T -- "$tmp" "$marker" || exit 74
# A marker without a successful service result is not a completed run.
log_event success || exit 74
exit 0
SCRIPT
chmod 0700 -- "$P/bin/run.sh" && bash -n "$P/bin/run.sh"
```

`mapfile` is Bash-specific; the regex constrains values used in logs. Exit codes are project-defined: 64 invalid identity/arguments, 65 bad fixture/input, 74 I/O or timestamp failure, 42 intentional failure, 0 success. `mv -T` is GNU-specific and prevents treating a directory as the destination. Rename makes replacement atomic for same-filesystem readers, not crash-durable; there is no fsync-based durability claim. The trap removes only the exact temporary filename generated in the private directory. No concurrent writer is permitted. File ownership/parent controls are still essential; a shell script is not a race-resistant sandbox for hostile inputs.

### 5.3 Create and validate candidate unit and timer

Create these candidates before installing into the user manager search path. `%h` expands to the user home in a user manager; systemd does not interpret `ExecStart` as an ordinary shell command line. Explicit `/bin/bash` runs the script. The timer has no calendar, periodic or boot triggers.

```bash
cat > "$P/candidates/$S" <<'UNIT'
[Unit]
Description=Project 02 synthetic local maintenance task

[Service]
Type=oneshot
WorkingDirectory=%h/linux-service-project02
ExecStart=/bin/bash %h/linux-service-project02/bin/run.sh %h/linux-service-project02
RemainAfterExit=no
Restart=no
TimeoutStartSec=15s
UMask=0077
NoNewPrivileges=yes
StandardOutput=journal
StandardError=journal
UNIT
cat > "$P/candidates/$T" <<'UNIT'
[Unit]
Description=Project 02 single bounded activation

[Timer]
OnActiveSec=20s
AccuracySec=1s
RandomizedDelaySec=0
RemainAfterElapse=yes
Unit=project02.service
UNIT
systemd-analyze --user verify "$P/candidates/$S" "$P/candidates/$T"
```

No `[Install]` section: both are deliberately static (manual/timer activation only). No boot/login enablement link is required or created. `NoNewPrivileges=yes` restricts gaining new privilege through execution; it is not a full sandbox and must be supported locally. The timeout is a supervisor safeguard, not a guarantee against all resource problems. Timer accuracy is a window, not an exact deadline; the system may be delayed by scheduling. `RemainAfterElapse=yes` retains the elapsed timer state, not repeated activation. `Persistent=` is relevant to calendar timers, not required for this relative timer. An absent user manager or static validation error blocks live work. Review diagnostics even if validation exits 0. Check actual absolute executable and `bash -n` separately.

Install exact candidate copies only after checking the two destinations are still absent:

```bash
test ! -e "$U/$S" && test ! -L "$U/$S" &&
    test ! -e "$U/$T" && test ! -L "$U/$T" &&
    install -m 0600 -- "$P/candidates/$S" "$U/$S" &&
    install -m 0600 -- "$P/candidates/$T" "$U/$T" &&
    systemctl --user daemon-reload
```

```bash
systemctl --user cat "$S" "$T"
systemctl --user show "$S" "$T" -p Id -p FragmentPath -p DropInPaths -p LoadState -p UnitFileState
systemctl --user is-enabled "$S" "$T"
```

Verify fragment paths match exact files and no unexpected drop-ins, `LoadState=loaded`, static unit-file state; `is-enabled` returns status according to the installed systemctl semantics (static can be success), not a Boolean proof of boot activation. Inspect listed units and timers for just these names. Stop if unexpected aliases, dependencies or overrides appear.

## 6. Lifecycle and functional verification

| Operation | Meaning |
|---|---|
| `start` | Request activation now; oneshot waits for completion unless nonblocking options used |
| `stop` | Cancel/stop that unit; stopping a timer does not automatically stop its already activated service |
| `restart` | Stop then start (also starts an inactive unit) |
| `reload` | Ask a running service to reload app configuration if implemented; not supported by this unit |
| `daemon-reload` | User manager rereads definitions; does not restart the service |
| `enable`/`disable` | Manage activation links; not the same as start/stop; no enablement is needed here |
| `reset-failed` | Clear failure/rate-limit state, not repair the underlying fault |

### 6.1 Positive run

```bash
systemctl --user start "$S"
rc=$?
printf 'start command status=%s\n' "$rc"
systemctl --user show "$S" -p ActiveState -p SubState -p Result -p ExecMainCode -p ExecMainStatus
systemctl --user status "$S" --no-pager -n 8
```

Expected: start status 0, Result=success, ExecMainStatus=0; inactive/dead after completed oneshot. `status` or `is-active` may return nonzero for inactive even though the task succeeded. Do not mistake that for a failed invocation. Now check the actual artifact separately:

```bash
grep -Fx 'token=run01' "$P/state/health.txt" &&
    grep -Fx 'result=ok' "$P/state/health.txt" &&
    grep -Fx "uid=$(id -u)" "$P/state/health.txt" &&
    grep -Ex 'utc=[0-9]{4}-[0-9]{2}-[0-9]{2}T[0-9]{2}:[0-9]{2}:[0-9]{2}Z' "$P/state/health.txt" &&
    test "$(wc -l < "$P/state/health.txt")" -eq 4 &&
    test "$(stat -c %a "$P/state/health.txt")" = 600
```

Check UTC is within the observed start/end interval and record the fresh marker and invocation outcome; regex alone does not prove a valid time. Confirm private ownership with stat. Save the prior marker and a private hash after verification:

```bash
cp -- "$P/state/health.txt" "$P/evidence/health.run01" &&
    sha256sum -- "$P/evidence/health.run01" > "$P/evidence/health.run01.sha256"
journalctl --user -u "$S" -b --utc -o short-iso-precise -n 20 --no-pager
tail -n 10 -- "$P/logs/service.log"
```

Journal access/storage depends on configuration; stdout and stderr are routed to the journal, while the script appends events separately to the file. A stderr line is not guaranteed to be journal priority error simply because it was written to stderr. Do not fabricate a missing journal result. Use `journalctl --user -u "$S" -b -p warning -n 10 --no-pager` to compare severity filtering (it may omit application failure text); use unfiltered bounded unit output for primary diagnosis. Filter a known run with an exact token and inspect surrounding lines. No need for global journal vacuum or retention changes.

### 6.2 Controlled failure and incident timeline

Predict what will happen before editing. Ensure timer is not active and no service invocation is in progress. Only change the private request:

```bash
printf 'fail run02\n' > "$P/request.txt"
systemctl --user start "$S"
rc=$?
printf 'start command status=%s (nonzero expected)\n' "$rc"
systemctl --user show "$S" -p ActiveState -p SubState -p Result -p ExecMainCode -p ExecMainStatus
journalctl --user -u "$S" -b --utc -n 20 --no-pager
tail -n 10 -- "$P/logs/service.log"
```

Expected: nonzero client status (not necessarily 42), `Result=exit-code`, `ExecMainStatus=42`, failed state, matching `controlled_failure` event. The marker must still match run01 byte for byte:

```bash
sha256sum -c -- "$P/evidence/health.run01.sha256" &&
    cmp -- "$P/evidence/health.run01" "$P/state/health.txt" &&
    grep -Fx 'token=run01' "$P/state/health.txt"
grep -E ' token=run02 uid=[0-9]+ event=controlled_failure$' "$P/logs/service.log"
```

Absence of a new marker is intentional. A stale success artifact would falsely pass a health check that does not compare the requested token. Record actual failure before resetting it. Use a timeline with UTC event time, observed time, source, request token, invocation result and confidence. Compare both log streams; a missing record could mean journal access/rate limit, file I/O failure or incorrect filter. Do not declare a service healthy on logs alone.

### 6.3 Remediate and verify restart/stop

Preserve evidence and restore the known-good request structure with a fresh token to prove new work. `cp` first restores the last-good input, then the new token is an explicit reviewed fixture edit, not evidence of an untouched configuration.

```bash
cp -- "$P/recovery/request.good" "$P/request.txt" &&
    cmp -- "$P/recovery/request.good" "$P/request.txt" &&
    printf 'ok run03\n' > "$P/request.txt"
systemctl --user reset-failed "$S" && systemctl --user restart "$S"
rc=$?
printf 'recovery command status=%s\n' "$rc"
systemctl --user show "$S" -p ActiveState -p Result -p ExecMainStatus
grep -Fx 'token=run03' "$P/state/health.txt" && grep -Fx 'result=ok' "$P/state/health.txt"
```

Repeat UID/time/mode checks with the fresh token. A reset alone is not a repair. Observe the exact unit after `systemctl --user stop "$S"`; a completed oneshot is already inactive. If any unexpected process is still running, investigate before changing files. Editing request data does not require daemon-reload; editing a unit definition does. Do not test reload on unrelated services.

## 7. Schedule exactly one additional run

Stop the test timer and service if they are active; record state. Review the unit again, set the fresh token, then start only the timer. Do not start the service manually during the window or restart the timer to hurry it. Use an external watch or clock, not an unbounded polling loop.

```bash
printf 'ok timer01\n' > "$P/request.txt"
T0=$(date -u '+%Y-%m-%dT%H:%M:%SZ') && printf 'timer start=%s\n' "$T0"
systemctl --user start "$T"
systemctl --user list-timers --all "$T" --no-pager
systemctl --user show "$T" -p ActiveState -p SubState -p NextElapseUSecMonotonic -p LastTriggerUSec
```

Wait locally until the relative delay has elapsed (about 20 seconds plus timer accuracy and scheduling; allow a bounded 60-second observation window). Inspect the following once. If the expected result is not present, stop the timer and diagnose rather than scheduling repeatedly.

```bash
systemctl --user show "$T" -p ActiveState -p SubState -p LastTriggerUSec -p NextElapseUSecMonotonic
systemctl --user show "$S" -p ActiveState -p Result -p ExecMainStatus
journalctl --user -u "$S" -b --utc -n 20 --no-pager
grep -Fx 'token=timer01' "$P/state/health.txt" && grep -Fx 'result=ok' "$P/state/health.txt"
grep -Ec ' token=timer01 uid=[0-9]+ event=success$' "$P/logs/service.log"
```

Expected count exactly 1 in the fresh, not-yet-rotated log. Also count one `event=start` for timer01 and inspect the recorded time against activation; duplicate success is a failure. Verify UID/time/mode as before. Even if timer remains loaded/elapsed, it must not have a future scheduled activation. Stop timer first and service second, then verify no future activation. The stop command may not cancel an already enqueued service job; inspect jobs, service state and log again. Do not proceed to rotation if activity is uncertain.

```bash
systemctl --user stop "$T" && systemctl --user stop "$S"
systemctl --user show "$T" "$S" -p Id -p ActiveState -p SubState -p Job
systemctl --user list-timers --all "$T" --no-pager
systemctl --user list-jobs --no-pager
```

Record no project job and no next trigger; avoid exporting unrelated job names. No linger, enablement, cron or `at` jobs are needed. Explain why a repeating calendar timer or cron would require extra overlap, cancellation and time-zone controls.

## 8. Log retention engineering and controlled rotation

### 8.1 Policy and calculations

Choose a 4 KiB size threshold, three retained generations, no compression, no postrotate hook, and a manually invoked private policy. Journal retention remains system-managed. This is a training policy, not a production compliance or retention guarantee. If exactly four files were at most 4 KiB, the logical payload would be `4 × 4096 = 16,384 bytes = 16 KiB`. This is an illustrative target, not a cap: size is checked only when logrotate executes, the active file may grow beyond the threshold, rotated generations can be larger, metadata and blocks add overhead, and journal/evidence are separate. With an illustrative 100 bytes/event, 4 KiB holds about 40 whole events (`floor(4096/100)=40`); two events/run yields about 20 normal runs per threshold. Actual byte counts vary; verify with `stat`, `du` and `df`.

For a future production policy choose retention by incident investigation window, privacy/legal requirements, write rate, disk budgets, compression CPU cost and archive ownership. A long-running writer may continue writing to a renamed inode; proper reopen or service-specific rotation is required. `copytruncate` can lose records between copying and truncating; it is not used. This service opens its log on each append and is stopped before rotation. Neither rotation count nor `size` is automatic unless an invocation schedule exists; we do not configure one. A global journal size/age setting could affect unrelated services; keep it unchanged.

### 8.2 Generate private configuration and validate

Ensure all project jobs are stopped, no other writers exist, log and state paths are owned, no symlinks or unexpected archives. Use the fixed absolute fixture path from the admitted account. The config is not installed in `/etc/logrotate.d`.

```bash
cat > "$P/rotation.conf" <<'ROTATE'
/home/svcproj02/linux-service-project02/logs/service.log {
    size 4k
    rotate 3
    missingok
    notifempty
    nocompress
    create 0600
}
ROTATE
logrotate -d -s "$P/rotate.state" "$P/rotation.conf"
```

`-d` prints diagnostics without changing logs/state; `-s` isolates rotation state. `missingok` avoids error for a missing log, but a missing expected file is still a project failure; `notifempty` prevents empty rotation. `create 0600` creates a replacement with restrictive mode and inherited original owner/group unless otherwise specified. No `su` directive or privileged execution is needed for the owning non-root account. Verify exact path, state and diagnostics. Debug mode does not demonstrate real retention. Keep the global distro logrotate timer and files untouched.

### 8.3 Actual bounded rotation test (optional only when admitted)

The ordinary log is tiny; force a single rotation of this synthetic fixture to test rename/create independently of threshold. This tests rotation mechanics, not automatic threshold enforcement. Stop timer/service and ensure no project jobs. Inspect only the exact log directory; any pre-existing rotated files require review, not deletion. Confirm `service.log` is nonempty, private regular file, no symlink; `.1` through `.3` and state file are absent for this first test (state may exist after a previous actual run; do not overwrite it unexpectedly). If a real rotation test cannot run, report debug-only and live retention pending as applicable.

```bash
test -f "$P/logs/service.log" && test ! -L "$P/logs/service.log" &&
    test -s "$P/logs/service.log" &&
    test ! -e "$P/logs/service.log.1" && test ! -L "$P/logs/service.log.1" &&
    test ! -e "$P/logs/service.log.2" && test ! -L "$P/logs/service.log.2" &&
    test ! -e "$P/logs/service.log.3" && test ! -L "$P/logs/service.log.3" &&
    test ! -e "$P/rotate.state" && test ! -L "$P/rotate.state" &&
    cp -- "$P/logs/service.log" "$P/evidence/log.before-rotation" &&
    sha256sum -- "$P/evidence/log.before-rotation" > "$P/evidence/log.before-rotation.sha256"
```

Only after status 0 and state/path review:

```bash
logrotate -v -f -s "$P/rotate.state" "$P/rotation.conf"
rc=$?
printf 'rotation status=%s\n' "$rc"
```

Do not retry blindly on a nonzero status: logrotate can partially change files/state even when it fails. Verify before touching anything. Positive oracle:

```bash
sha256sum -c -- "$P/evidence/log.before-rotation.sha256" &&
    cmp -- "$P/evidence/log.before-rotation" "$P/logs/service.log.1" &&
    test -f "$P/logs/service.log" && test ! -L "$P/logs/service.log" &&
    test ! -s "$P/logs/service.log" &&
    test "$(stat -c %a "$P/logs/service.log")" = 600
stat -c '%a %U %G %s %n' -- "$P/logs/service.log" "$P/logs/service.log.1" "$P/rotate.state"
```

Record owners and compare against intended UID/GID; check state privacy. Start a final synthetic run `ok rotate01` only after proving the new file is correct; verify new event in active log, exact marker/result, and unchanged archive using `cmp`. Stop the service again. The project intentionally does not repeatedly force rotation to delete old records. Count retention is configured, not proven across four generations; independent retention verification can be done in a separate newly created scratch fixture, preserving the last-good copy. Never rotate real logs to test the count.

### 8.4 Independent threshold test (safe extension)

In a separate private fixture with a reviewed exact absolute config path, write a bounded 5 KiB synthetic file (not the project service log). Use `head -c 5120 /dev/zero` only as a bounded fixture generator, or 80 lines of 64 ASCII bytes. Check `stat` size, prepare a private state file path, debug and run logrotate without `-f`; compare bytes, new mode and archive count. If below 4096 bytes, rotation is not expected solely from size. Preserve previous good generation and evidence; no large files or real logs. Never claim `size` limits instantaneous use. This extension is separate from required project evidence.

### 8.5 Capacity monitoring

```bash
df -h -- "$P"
df -i -- "$P"
du -sh -- "$P/logs" "$P/evidence" "$P"
stat -c '%s bytes %n' -- "$P/logs/service.log"
```

`df` describes the containing filesystem, not just this service; `du` is allocated space, and `stat %s` is apparent bytes. GNU du may avoid double-counting child directories across operands; inspect separate directories in separate invocations if reconciling totals. Journal bytes are not included in this directory's total; record only authorized scope, no broad inspection. If growth exceeds the lab budget, stop new runs and investigate. Do not deliberately fill a filesystem or vacuum the journal. Deleted-but-open log files can retain blocks; escalate actual inspection to Module 05 if beyond known fixture.

## 9. Operational runbook (complete and adapt to observed evidence)

| Runbook field | Project-specific procedure |
|---|---|
| Owner and scope | Dedicated guest operator; local test only; exact project02 units and private paths |
| Preconditions | Non-root login; authorized VM/snapshot; installed tools; verified unit/identity; sufficient capacity; no external data or running timer |
| Startup | Inspect request and validate candidate; reload manager if unit changed; start exact service; capture result; verify fresh marker |
| Shutdown | Stop timer first, service second; check job/state and no future activation |
| Health | Match token, result, UID, UTC, permissions, invocation exit and bounded logs; do not treat inactive oneshot as broken |
| Incident | Capture UTC and exact status/exit; inspect unit/config/identity/path/permissions and logs; hypothesize and test smallest safe change |
| Recovery | Stop schedule, preserve evidence; restore reviewed last-good request/unit, validate, reload manager only if unit changed, restart exact service, verify fresh token and negative condition resolved |
| Rotation | Confirm stopped writers; debug private config; approved actual run; compare archive bytes, permissions and new-write behavior |
| Escalation | Unexpected identity, unrelated state, denied MAC, missing journal capability, uncontrolled schedule, storage constraint or unknown failure: stop and preserve evidence |
| Evidence | Private run manifest, before/after, raw status, bounded log, independent verification, reviewer and cleanup; no real credentials |

### 9.1 Troubleshooting decision tree

```text
Unexpected result
  -> Is target/unit/manager/identity correct? no -> stop, correct admission
  -> Unit load/validation error? yes -> inspect candidate and drop-ins
  -> Process exit nonzero? yes -> record exact ExecMainStatus and logs
       -> 42? deliberate failed request; preserve prior marker; restore known-good input
       -> 65? invalid input/fixture; inspect known file, mode and token
       -> 74? I/O or logging; inspect file and filesystem capacity/permissions
       -> unknown? examine bounded logs and installed docs; escalate if unsafe
  -> Process success but marker wrong/stale? -> functional failure; compare fresh token/time
  -> Timer did not run or ran twice? -> stop timer, inspect last/next trigger, jobs and log count
  -> Rotation error? -> stop writer; compare current/archive/state before remedial action
  -> Retest positive AND negative contracts; record recovery or pending state
```

| Symptom | Safe first check | Avoid |
|---|---|---|
| `Failed to connect to bus` | Actual user login session and user manager availability | `sudo systemctl --user`, changing linger or mounting host bus |
| Unit not found | Exact fragment path, name and daemon-reload | Editing `/etc/systemd/system` |
| `203/EXEC` or working directory failure | ExecStart path, executable interpreter, permission/traversal, installed manual | `chmod 777`, running as root |
| Unexpected permission denied | `id`, `namei -l`, `stat`, optional `getfacl` on fixture; inspect available policy denial evidence | Disabling SELinux/AppArmor or relabeling unrelated paths |
| Journal empty | Correct user manager, unit, boot/time/priority filters and local policy | Global journal changes or fabricated records |
| Timer elapsed but marker absent | Last trigger, service Result and request token; timer may have found service already active | Repeated starts |
| Rotation permission/state error | Exact private config/state, ownership, lock and archive names | `sudo logrotate /etc/logrotate.conf` or skipping locks |
| Space low | `df`, `df -i`, bounded `du`; stop generation and escalate | Filling disks, deleting arbitrary logs |

### 9.2 Patch and maintenance plan (planning exercise)

Record versions and sources, reason for update, consumer dependencies, maintenance owner/window, before baseline, approved package transaction and possible service/reboot effect. Check relevant distro security/update guidance and simulate the exact transaction. Preserve unit/script/request/rotation policy and last-good artifact outside the live target within approved backup scope, confirm readable copies and console access. Stop project timer and service, confirm no jobs. A real patch is not needed here; if approved separately under Lab 05/lesson 40, run only the reviewed package transaction in guest, validate versions, unit, interpreter and health, then repeat negative and timer checks as applicable. Never use full upgrade, unattended restart, generic downgrade or reboot recipe. A prior package may be unavailable or incompatible with changed data/config. Prefer restoring a verified guest snapshot plus independent backup as needed; preserve evidence first. Record residual risks and rollback decision. No production patch, availability or RTO claim.

## 10. Independent challenge and evidence dossier

Without AI or copying the success output, select a different valid token (e.g. `independent01`) and a distinct deliberate failure (e.g. malformed single line `bad independent02`, expected script exit 65 rather than 42). Predict state and logs; malformed input is rejected before file logging, so expect journal stderr rather than a `controlled_failure` file event. Compare previous marker and health after remediation using a new token. Do not change the program to make a failing test pass. Reuse the same admitted isolated fixture only after timer/rotation activity has stopped; if a fresh guest is used, rerun admission. Explain how to prove a timer event was not a manual start. An independent reviewer should reconstruct the timeline from evidence without knowing the guided answers. Do not publish raw hostnames, real IDs or paths outside the synthetic lab, environment dumps or credentials.

### 10.1 Evidence template

Use D=documented behavior, I=illustrative expectation/calculation, S=simulation, E=actually observed in identified environment, P=pending. No prefilled pass marks. Redact before exporting; preserve private originals if needed.

| Test ID | Predicted invariant | Actual result/status | Independent oracle/artifact | Evidence class | Pass/fail/pending |
|---|---|---|---|---|---|
| A01 | Nonroot identity, private path and approved toolchain | | identity/mode/version | | |
| U01 | Candidate and loaded fragment match; static units | | verify/cat/show | | |
| H01 | run01 success and correct marker | | exact token, UID/time/mode | | |
| F01 | run02 fails with 42, marker unchanged | | cmp, journal/file timeline | | |
| R01 | run03 recovery | | fresh marker + result | | |
| T01 | timer01 exactly once, no future activation | | count, timestamps, jobs | | |
| L01 | Rotation debug no mutations | | before/after paths and hash | | |
| L02 | Actual rotation if admitted | | archive cmp, new mode/write | | |
| C01 | Capacity within agreed budget | | df/du/stat | | |
| I01 | Independent changed input and failure | | new prediction and observation | | |
| X01 | Project units removed, no activation | | exact unit/job check | | |

Also submit architecture diagram, account/privilege and version register, package/patch plan, unit/timer/config copies, script, journal excerpt, rotation budget, incident timeline, runbook, rollback/cleanup record, and brief technical defense. For source/version register record title, installed release, local manual section, verified feature, compatibility limitation and verification date. Include explicit pending status for skipped operations. Do not mark an illustrative transcript as actual.

## 11. Recovery and cleanup

Before teardown export redacted evidence through an approved mechanism (no host share added for this lab). For rollback of a changed unit, stop schedule/service, compare last-good candidate, validate and install only into the already verified project path, reload, then test. If rotation failed, preserve current log, archive and state in independently named private locations; do not overwrite a newer log with old bytes or discard last-good archive. Reconstruct in a separate location and compare. Do not claim crash-safe recovery from rename or local copy.

After all tests, in the same dedicated user session verify exact fragment paths and ownership. Stop only the two named units; no global restart, timer cancellation or systemctl wildcard. There is no enablement in this design; if unexpected links exist, investigate and remove only authorized project links after reviewing cause. Do not delete unrelated config directories.

```bash
systemctl --user stop "$T" && systemctl --user stop "$S"
systemctl --user show "$T" "$S" -p Id -p ActiveState -p Job -p FragmentPath -p UnitFileState
systemctl --user list-timers --all "$T" --no-pager
systemctl --user list-jobs --no-pager
```

Only if no project job, paths are exactly the installed two owned regular files and evidence preserved:

```bash
# Compare before removal; a discrepancy requires review, not blind removal.
cmp -- "$P/candidates/$S" "$U/$S" &&
    cmp -- "$P/candidates/$T" "$U/$T" &&
    rm -- "$U/$T" "$U/$S" &&
    systemctl --user daemon-reload
```

```bash
systemctl --user show "$S" "$T" -p Id -p LoadState -p ActiveState -p FragmentPath
systemctl --user list-unit-files "$S" "$T" --no-pager
systemctl --user list-timers --all "$T" --no-pager
systemctl --user list-jobs --no-pager
```

Expected no project activation, no timer schedule, no loaded project fragment or unit file; not-found queries may return nonzero. Failed unit state can persist in manager memory; if observed for the exact removed unit, record then reset that unit's failed state only, check again. Do not reset all units. If uncertain, stop and use approved guest rollback. Unit deletion is not journal deletion; retained journal entries remain subject to the system's existing policy. Leave fixture private until evidence retention is approved; discard the disposable guest after exporting evidence or remove exact verified owned fixture files individually and empty directories with `rmdir`. No recursive deletion recipe. Any package/account changes remain recorded and are handled by approved guest lifecycle, not blind uninstall/user deletion.

## 12. Acceptance, mastery and technical defense

Use the roadmap's proposed project rubric; the future `Projects/project-acceptance-criteria.md` has not been assumed finalized. All mandatory gates must pass independently of score.

| Criterion | Points |
|---|---:|
| Correct design and mechanisms (units, identity, timing, retention) | 25 |
| Independently reproduced functional and failure tests | 25 |
| Safety, least privilege and data protection | 20 |
| Recovery and cleanup | 15 |
| Evidence integrity and runbook quality | 15 |
| Total | 100 |

Suggested threshold 80/100 **and** mandatory gates: authorized environment; no unrelated mutation/disclosure; real success/failure and fresh health oracle; one actual timer activation and cancellation; accessible bounded journal evidence; private rotation config validated, scope of real versus debug-only rotation recorded truthfully; recovery, cleanup and independent variation demonstrated. If full live capabilities are unavailable, mark corresponding requirements pending; do not award mastery from simulation. If actual rotation is not performed, debug validation is acceptable as design evidence only, not verified live retention. Unsafe work or false evidence vetoes acceptance. Fix gaps and rerun only the affected tests; preserve original failed evidence. Reviewer records date, score and open issues.

Technical defense (answer without AI):

1. Why can a successful oneshot be inactive? How is client exit different from ExecMainStatus?
2. Why does a stale run01 marker not establish run02 health? What happens if marker replacement succeeds but final logging fails?
3. Why is a static timer startable without being enabled? What is the difference between manager reload and service restart?
4. Why use a relative monotonic trigger rather than a calendar schedule here? How do you show exactly one invocation?
5. Why does the file log exist separately from the journal? Can stderr alone prove a priority level?
6. What does `rotate 3` guarantee under successful policy executions, and what does it not guarantee about disk use or time retention?
7. How does rename affect an open file descriptor? Why avoid copytruncate here?
8. What do `umask 077` and `NoNewPrivileges=yes` protect? What do they not protect against?
9. How do you recover safely from rotation failure or an incompatible patch? Why not immediately downgrade or delete logs?
10. What evidence demonstrates no future activation after cleanup? Which capabilities are still unverified?

## 13. Industry relevance and downstream handoff

The same patterns apply to a dataset-validation task, model artifact check, local batch inference preflight, ETL maintenance job, backend worker smoke test or MLOps artifact integrity check. In real systems separate deployer/operator/service identities, enforce immutable code and least privilege, set operational SLOs and retention requirements, monitor disk pressure and log pipeline health, and use reviewed release/rollback automation. This exercise does not establish production reliability, distributed scheduling, high availability, full observability or enterprise compliance. Reuse the runbook and sanitized timeline in `03-Linux-Text-and-Data-Processing/`, `04-Linux-Networking-and-Remote-Server-Management/`, `05-Linux-Performance-Monitoring-and-Troubleshooting/` and `06-Integrated-Capstone-and-Linux-Readiness/` as appropriate. The next project, `03-verified-dataset-backup-and-disaster-recovery-drill.md`, develops independent backup generations and measured restore evidence; do not confuse local log archives or snapshots with disaster recovery.

**Completion rule:** preserve the runbook and evidence, record pending capabilities, and move on only according to the module's mastery and safety gates. This project document is not evidence of learner execution.
