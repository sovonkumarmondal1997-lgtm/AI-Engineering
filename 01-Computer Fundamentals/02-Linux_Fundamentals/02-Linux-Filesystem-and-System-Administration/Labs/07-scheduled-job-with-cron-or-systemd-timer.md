# Lab 07 — Scheduled job with cron or systemd timer

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `02-Linux-Filesystem-and-System-Administration/`  
**Location:** `Labs/07-scheduled-job-with-cron-or-systemd-timer.md`  
**Level:** Beginner to intermediate administration, with independent operational reasoning  
**Suggested duration:** 3–4 hours, excluding guest provisioning.  
**Environment:** A normal-user Linux rehearsal; an authorized disposable systemd guest for the primary live exercise. Cron is an alternative when supported.

## 1. Mission, prerequisites and learning outcomes

You are responsible for a recurring dataset-validation job on an engineering workstation. Before scheduling a real pipeline, demonstrate that an isolated, low-cost marker job can be configured, triggered, independently verified and removed. The marker stands in for a validation report or small checkpoint completion record. It never reads a real dataset, sends a request, changes the system clock or starts a training workload. The central lesson is that the scheduler's successful activation, the program's successful exit, and the existence of a correct current output are separate facts.

Read [Labs README](README.md) before formal execution. Complete [Lab 06](06-systemd-service-status-and-journal-investigation.md) or demonstrate equivalent knowledge of unit and journal inspection. Review the following associated lessons rather than repeating their full theory:

| Prerequisite | Reuse in this laboratory |
|---|---|
| [31 — cron and crontab](../SC07-Scheduled-Jobs-Time-and-Host-Configuration/31-cron-crontab-and-scheduling-syntax.md) | Five fields, user scope, environment, schedule removal |
| [32 — timers and at](../SC07-Scheduled-Jobs-Time-and-Host-Configuration/32-systemd-timers-at-and-time-based-job-management.md) | Timer/service pairs, calendar versus elapsed-time scheduling, one-time jobs |
| [33 — clocks and synchronization](../SC07-Scheduled-Jobs-Time-and-Host-Configuration/33-system-time-timedatectl-and-chrony-awareness.md) | UTC, time zones, wall versus monotonic clock, synchronization uncertainty |
| [34 — host and locale](../SC07-Scheduled-Jobs-Time-and-Host-Configuration/34-hostnamectl-localectl-and-host-configuration.md) | Explicit locale, environment variability; no host settings changes |
| [47 — custom service units](../SC06-Systemd-Services-and-Logging/47-custom-systemd-service-unit-configuration.md) | Oneshot service, absolute paths, static verification |
| [29 — journal filtering](../SC06-Systemd-Services-and-Logging/29-journalctl-filtering-boot-unit-time-and-priority.md) | Bounded, current-invocation evidence |
| [37 — local secret hygiene](../SC09-System-Security-Secrets-and-Mandatory-Access-Control/37-ssh-key-file-permissions-and-local-secrets-hygiene.md) | Private output, no sensitive environment dump |

By the end you should be able to interpret a schedule and predict its next eligible time, choose the appropriate scheduler and scope, construct a safe unit pair or dedicated user crontab, distinguish interactive and scheduled environments, control duplicate work with a cooperating lock and completion marker, produce UTC-stamped results under the intended identity, diagnose a missing PATH or working directory, verify the actual result independently, and disarm and remove only the lab schedule. Explain these steps without a copied transcript. An offline rehearsal does not satisfy the actual scheduler execution gate.

### The result contract

| Property | Expected behavior |
|---|---|
| Input | Only the generated fixture, no real data |
| Identity | Intended ordinary lab UID; never root |
| Scope | One private directory and one selected user scheduler |
| Output | One complete line: mode, UTC epoch seconds, ISO UTC timestamp, UID, result |
| Success evidence | Status zero, current success marker and independently parsed timestamp/UID |
| Duplicate | No modification of existing marker, explicit skip message |
| Contention | Immediate status 75 from the nonblocking lock |
| Controlled error | Status 42 with no new marker on failure sentinel; wrong CWD rejected |
| Cleanup | No future activation, no surviving lab job; original scheduler state restored |

```
  schedule expression / elapsed-time trigger
                     |
       selected ordinary-user scheduler
                     |
     explicit working directory + environment
                     |
       task.sh -> lock -> check existing marker
                     |                 |
            new work permitted      skip duplicate
                     |
           UTC + UID + synthetic result
                     |
          private temporary -> final marker
                     |
   independent timestamp, bytes, mode, identity checks
                     |
          disarm -> remove -> verify baseline
```

The lock is advisory: all participating writers must cooperate, and the lock inode must stay stable. This is one completion per experiment, not exactly-once distributed delivery. A scheduler can trigger repeatedly even when the payload is a no-op. A marker is not a queue or transaction database. A crash after publication but before logging is possible; a crash before publication may leave a temporary file. Never equate the number of log lines with the number of committed records.

## 2. Environment admission, resources and safety

Classify operations before executing: **R** read-only observation, **F** bounded private fixture writes, **V** authorized disposable guest operations, **H** prohibited host or shared-environment changes. Activities A–D and G are R/F. E–F are V and require a dedicated, non-production VM, ordinary user, verified recovery console, baseline snapshot and explicit permission. Do not run V steps in a container, WSL installation, work laptop, cloud training server, shared account or primary host merely because it has `systemctl` or `crontab`. No sudo is required for the primary user-timer path. If guest setup requires a privileged administrator, have the mentor prepare it separately. Never enable lingering, start a system service, alter global cron files, edit PAM or disable security controls to make the lab work.

### Tools and environment

Use GNU Bash, GNU Coreutils (`date`, `stat`, `mktemp`, `cmp`, `mv`, `sha256sum`, `timeout`), `awk`, `find`, `flock` and `findmnt` on a Linux-native local scratch filesystem. `systemd-analyze`, `systemctl`, `journalctl` are required for the systemd path; `cron` or `crond` plus `crontab` are required for the cron alternative. Do not install missing software on the current machine for this exercise. A dedicated guest with preinstalled tools is preferred. Inspect the distribution and utility versions; BusyBox and BSD interfaces are not interchangeable. Use an authorized local `/tmp` with no mount-triggering paths, not NFS, SMB or a production shared volume. The fixed prefix is for scope checking, not proof of ownership. A private directory prevents ordinary other users from writing; it is not protection from the administrator or another process running as your UID.

Reserve at least 16 MiB and 64 free inodes for the tiny rehearsal; expected files are individually under 8 KiB, except that a diagnostic output may be larger; do not collect unbounded output. Use timeouts for local queries and at most one scheduled completion, with a 90-second observation deadline. No busy loops, process floods, artificial clock changes, repeated schedules left unattended or long-running compute. A real clock correction, suspended VM or manager restart invalidates elapsed-time comparisons; stop and report rather than tuning the clock. Avoid running another instance of this lab concurrently. Keep a second console available in the guest. Capture only lab-specific fields and redact usernames, absolute paths and machine identifiers when sharing. Never dump `env` or `printenv` wholesale, real crontabs, secrets or unrelated journal contents.

If a command fails unexpectedly, stop and preserve evidence; do not paste subsequent commands. Each fenced Bash block is run in the same dedicated shell in sequence. Exit from a failed guard means stop this lab shell. The guest command examples in E/F are not part of the offline sequence. For an offline-only session perform A–D then G, record the live gate as pending. For a live session perform A–D in the admitted guest, then E/F, then G after the scheduler is independently confirmed removed. Do not remove the workspace while the timer or cron entry could still reference it. Do not manually invoke the `scheduled` mode: its fresh marker must be attributable to the chosen scheduler.

## 3. Activity A — environment and private workspace (R/F)

Predict the effective UID, distribution family, available scheduler, UTC representation and containing mount. An installed executable does not establish a running manager. If the user-manager query fails, record the actual failure without attempting to repair the system. Check ordinary-user status before any writes. The following creates a unique fixture only after tool and capacity checks; it does not arm a scheduler.

```bash
# A: dedicated Bash session, run as ordinary user
set -o pipefail
export LC_ALL=C
umask 077
[ "$(id -u)" -ne 0 ] || { echo 'REFUSE: root' >&2; exit 64; }
for tool in bash sh id date stat mktemp cmp mv sha256sum timeout awk find findmnt flock df sort wc rm rmdir chmod cat grep uname env; do
    command -v "$tool" >/dev/null || { echo "missing $tool" >&2; exit 2; }
done
for tool in /usr/bin/date /usr/bin/id /usr/bin/stat /usr/bin/flock /usr/bin/mktemp /usr/bin/mv /usr/bin/rm; do
    [ -x "$tool" ] || exit 2
done
printf 'uid=%s utc=%s\n' "$(id -u)" "$(date -u +%FT%TZ)"
uname -r
if [ -r /etc/os-release ]; then grep '^PRETTY_NAME=' /etc/os-release; fi
findmnt -n -o FSTYPE,TARGET -T /tmp || exit 2
avail=$(df -B1 --output=avail /tmp | awk 'NR==2 {print $1}') || exit 2
inodes=$(df --output=iavail /tmp | awk 'NR==2 {print $1}') || exit 2
[[ $avail =~ ^[0-9]+$ && $inodes =~ ^[0-9]+$ ]] || exit 2
[ "$avail" -ge 16777216 ] && [ "$inodes" -ge 64 ] || exit 2
if command -v systemctl >/dev/null; then
    timeout 5s systemctl --user is-system-running; printf 'manager query status=%s\n' "$?"
fi
for tool in systemd-analyze crontab cron crond; do
    if command -v "$tool" >/dev/null; then printf '%s available\n' "$tool"; else printf '%s unavailable\n' "$tool"; fi
done
LAB=$(mktemp -d /tmp/linux-lab57.XXXXXXXX) || exit 2
[[ $LAB =~ ^/tmp/linux-lab57\.[A-Za-z0-9]{8}$ ]] || exit 2
[ "$(stat -c '%u:%a' -- "$LAB")" = "$(id -u):700" ] || exit 2
LAB_MOUNT=$(findmnt -n -o ID -T "$LAB") || exit 2
[ -n "$LAB_MOUNT" ] || exit 2
cd -- "$LAB" || exit 2
printf 'private workspace=%s\n' "$LAB"
```

`df` is a coarse admission screen, not a quota or write-success guarantee. `findmnt` confirms the visible containing mount; it does not authorize a filesystem. Inspect the actual type before creating the directory, and stop if this is a shared or automounted path. A status of `offline` or a bus error means the live path cannot be used in this environment. Record it as unavailable. The expected workspace is mode 0700, owned by your current UID; the exact pathname is random. The selected mount ID is used again before cleanup. The fixture exists only in this session; copy a redacted evidence sheet by hand, not the entire scratch directory.

## 4. Activity B — construct and verify the bounded marker job (F)

The payload uses explicit command paths, a fixed PATH and locale, and the working directory supplied by the reviewed unit or cron line. It accepts only `manual` or `scheduled` and the exact private path. The precreated lock is never removed or replaced while a scheduler can run. Both modes use it. A temporary file is published by same-directory rename, avoiding a partially written visible marker under ordinary execution. This does not guarantee crash durability; production durable records require a stronger protocol. The script exits immediately on contention; no sleeps or background jobs. For a deliberately failed run, the sentinel is recognized before any new marker is published.

```bash
# B: create only the private fixture, then syntax-check
cd -- "$LAB" || exit 2
cat > task.sh <<'TASK'
#!/bin/sh
PATH=/usr/bin:/bin
LC_ALL=C
export PATH LC_ALL
umask 077
[ "$(/usr/bin/id -u)" -ne 0 ] || exit 64
[ "$#" -eq 2 ] || exit 64
case "$1" in manual|scheduled) mode=$1 ;; *) exit 64 ;; esac
case "$2" in /tmp/linux-lab57.*) expected=$2 ;; *) exit 64 ;; esac
[ "$(pwd -P)" = "$expected" ] || { printf 'wrong working directory\n' >&2; exit 20; }
[ ! -L "$expected" ] && [ "$(/usr/bin/stat -c '%u:%a' -- .)" = "$(/usr/bin/id -u):700" ] || exit 64
[ -f run.lock ] && [ ! -L run.lock ] && [ "$(/usr/bin/stat -c '%u:%a:%h' -- run.lock)" = "$(/usr/bin/id -u):600:1" ] || exit 64
exec 9<>run.lock || exit 21
/usr/bin/flock -n -E 75 9 || exit "$?"
marker=$mode.done
if [ -e "$marker" ] || [ -L "$marker" ]; then
    [ -f "$marker" ] && [ ! -L "$marker" ] && [ "$(/usr/bin/stat -c '%u:%a:%h' -- "$marker")" = "$(/usr/bin/id -u):600:1" ] || exit 64
    printf 'LAB57 %s duplicate skipped\n' "$mode"
    exit 0
fi
if [ -e fail.request ] || [ -L fail.request ]; then
    printf 'LAB57 controlled failure\n' >&2
    exit 42
fi
stamp=$(/usr/bin/date -u '+%s %Y-%m-%dT%H:%M:%SZ') || exit 22
uid=$(/usr/bin/id -u) || exit 23
tmp=$(/usr/bin/mktemp './.marker.XXXXXXXX') || exit 24
trap '/usr/bin/rm -f -- "$tmp"' EXIT
trap 'exit 1' HUP INT TERM
printf 'mode=%s epoch=%s utc=%s uid=%s result=ok\n' "$mode" "${stamp%% *}" "${stamp#* }" "$uid" > "$tmp" || exit 25
/usr/bin/mv -T -- "$tmp" "$marker" || exit 26
printf 'LAB57 %s published\n' "$mode"
TASK
chmod 600 task.sh || exit 2
: > run.lock || exit 2
chmod 600 run.lock || exit 2
/bin/sh -n task.sh || exit 2
sha256sum task.sh > task.sha256 || exit 2
printf 'task and lock created; no completion marker yet\n'
[ ! -e manual.done ] && [ ! -e scheduled.done ] || exit 2
```

The script is invoked through `/bin/sh`; it needs read permission, not execute permission. Its mode must not be broadened. The lock preflight checks type, UID, mode and link count; it is not a race-proof security sandbox. Trust the dedicated directory and sole authorized writer. The fixed prefix and physical CWD check prevent accidental work in another directory; they do not authenticate an arbitrary directory whose name resembles the fixture. Never invoke the task with unreviewed paths. The mode is a fixed enumeration, not shell code. All status codes are local to this script: 20 wrong CWD, 21 lock open, 22–26 publication preparation, 42 planned failure, 64 unsafe input or scope, 75 lock contention. `flock` may return other failures. A log message failure after marker publication is not a rollback. Inspect marker and status independently.

## 5. Activity C — negative, positive and duplicate-run verification (F)

Before any scheduler is installed, prove the job works directly. Use `manual` mode only. A clean environment tests that a login shell is not an undeclared dependency. A missing PATH example uses a known command name in an intentionally nonexistent PATH; no real PATH setting is changed. The working-directory failure runs the task from the wrong directory with an otherwise legitimate argument. These are independent failure hypotheses; do not change both at once in a real incident. Hold the lock in a subshell for the contention test and release it automatically at subshell exit. There is no second persistent process and no wait loop.

```bash
# C: predictable failures and direct manual success
cd -- "$LAB" || exit 2
expect_status() {
    local expected=$1 actual
    shift
    if "$@"; then actual=0; else actual=$?; fi
    printf 'expected=%s actual=%s\n' "$expected" "$actual"
    [ "$actual" -eq "$expected" ]
}
expect_status 127 /usr/bin/env -i PATH=/nonexistent /bin/sh -c 'date -u' || exit 2
expect_status 20 /bin/sh -c 'cd /tmp && /bin/sh "$1/task.sh" manual "$1"' sh "$LAB" || exit 2
expect_status 64 /bin/sh task.sh invalid "$LAB" || exit 2
: > fail.request || exit 2
expect_status 42 /bin/sh task.sh manual "$LAB" || exit 2
[ ! -e manual.done ] || exit 2
rm -- fail.request || exit 2
(
    exec 8<>run.lock || exit 2
    flock -n 8 || exit 2
    expect_status 75 /bin/sh task.sh manual "$LAB" || exit 2
) || exit 2
[ ! -e manual.done ] || exit 2
manual_before=$(date -u +%s) || exit 2
/usr/bin/env -i PATH=/nonexistent /bin/sh task.sh manual "$LAB" || exit 2
manual_after=$(date -u +%s) || exit 2
[ "$manual_after" -ge "$manual_before" ] || exit 2
cat manual.done || exit 2
# Independent parser: reconstruct expected line using date conversion, UID and epoch bounds.
verify_marker() {
    local m=$1 lo=$2 hi=$3 line epoch utc uid canonical n
    case "$m" in manual|scheduled) ;; *) return 64 ;; esac
    [[ $lo =~ ^[0-9]{1,12}$ && $hi =~ ^[0-9]{1,12}$ ]] || return 64
    [ -f "$m.done" ] && [ ! -L "$m.done" ] || return 1
    [ "$(stat -c '%u:%a:%h' -- "$m.done")" = "$(id -u):600:1" ] || return 1
    n=$(stat -c %s -- "$m.done") || return 2
    [ "$n" -le 256 ] || return 1
    line=$(cat -- "$m.done") || return 2
    [[ $line =~ ^mode=(manual|scheduled)\ epoch=([0-9]{1,12})\ utc=([0-9]{4}-[0-9]{2}-[0-9]{2}T[0-9]{2}:[0-9]{2}:[0-9]{2}Z)\ uid=([0-9]+)\ result=ok$ ]] || return 1
    [ "${BASH_REMATCH[1]}" = "$m" ] || return 1
    epoch=${BASH_REMATCH[2]}; utc=${BASH_REMATCH[3]}; uid=${BASH_REMATCH[4]}
    [ "$uid" = "$(id -u)" ] || return 1
    [ "$epoch" -ge "$lo" ] && [ "$epoch" -le "$hi" ] || return 1
    canonical=$(date -u -d "@$epoch" +%FT%TZ) || return 2
    [ "$canonical" = "$utc" ] || return 1
    printf 'mode=%s epoch=%s utc=%s uid=%s result=ok\n' "$m" "$epoch" "$canonical" "$uid" | cmp -s - "$m.done" || return 1
    printf 'verified %s uid=%s epoch=%s\n' "$m" "$uid" "$epoch"
}
verify_marker manual "$manual_before" "$manual_after" || exit 2
sha256sum manual.done > manual.sha256 || exit 2
/bin/sh task.sh manual "$LAB" || exit 2
sha256sum -c manual.sha256 || exit 2
[ ! -e scheduled.done ] && [ ! -L scheduled.done ] || exit 2
```

Expected output includes statuses 127, 20, 64, 42 and 75, followed by `LAB57 manual published`, a timestamped marker and `LAB57 manual duplicate skipped`. The exact timestamp and UID are dynamic. The parser validates a strict line, identity, mode, size, timestamp conversion and bounds; it checks exact bytes including the final newline. Its result is stronger than testing file existence. The second direct run preserves the digest. The scheduled marker remains absent. If the clock moves backward or the window is inconsistent, stop; widening the window after the fact hides evidence. A missing command in the intentionally bad PATH shows how a job can fail before useful work. The real task sets PATH itself and uses explicit absolute tools; the clean environment does not assert that every real scheduler supplies the same variables.

A legitimate output line may look like `mode=manual epoch=1764583200 utc=2025-12-01T10:00:00Z uid=1001 result=ok` (illustrative only). The expected actual UID is obtained from `id -u`, not from this example. No real credential, account database or scheduler configuration is touched by C.

## 6. Activity D — schedule interpretation and offline candidate validation (R/F)

### D1. Predict before parsing

A cron expression is normally five time fields followed by a command in a user table. A system crontab additionally specifies the executing user; do not copy a system line into a user table. For these examples, assume a UTC scheduler and an ordinary day with no wall-clock jumps. An ISO timestamp in output does not change the scheduler's timezone. The timer calendar examples explicitly include UTC. Cron timezone controls depend on implementation; do not assume `CRON_TZ` exists. In Debian cron, setting `TZ` for a command is not sufficient to change the daemon's scheduling timezone. Inspect the actual guest clock and implementation.

| User cron fields | Calendar equivalent for this example | Prediction after 2026-01-05 09:07:00 UTC |
|---|---|---|
| `*/15 * * * *` | `*-*-* *:00/15:00 UTC` | 09:15, 09:30, 09:45 |
| `0 9 * * 1-5` | `Mon..Fri *-*-* 09:00:00 UTC` | Tuesday 09:00 UTC |
| `30 2 * * *` | `*-*-* 02:30:00 UTC` | Tuesday 02:30 UTC |
| `0 0 1 * *` | `*-*-01 00:00:00 UTC` | February 1 00:00 UTC |

The base is fictional and fixed for reproducibility. January 5, 2026 is Monday. In a common Vixie-style cron implementation, restricting both day-of-month and day-of-week generally gives OR matching, not an intersection. A calendar expression combining weekday and date constraints requires both to match. Do not translate such expressions mechanically. Cron steps are within the field, not arbitrary elapsed intervals: `*/15` in the minute field selects minute 0, 15, 30 and 45. `*/35` does not mean a 35-minute gap across an hour boundary. A percent in a cron command may be interpreted specially by cron; keep date formatting inside the script. The job does not rely on tilde or variable expansion in scheduler environment assignments.

Use a one-shot elapsed timer for the live lab rather than an ongoing minute schedule. `OnActiveSec=30s` means 30 seconds relative to activation of that timer unit, not 30 seconds after editing its file. `AccuracySec=1s` allows coalescing within an accuracy window; it is not a deadline guarantee. `RandomizedDelaySec=0` removes an intentional extra random delay. There is no `OnUnitActiveSec`, `OnCalendar` or `Persistent=true` in the live candidate. The calendar exercise is purely offline. A timer with `OnCalendar` uses wall time; `Persistent=true` can catch up a missed calendar activation when the timer becomes active again, not replay each missed run. Do not enable persistence for this one-run experiment. If a service remains active, systemd does not start a second instance of that same service on timer elapse. A normal successful oneshot without `RemainAfterExit=yes` returns to inactive; an inactive unit after completion is not necessarily a failure. Cron has no equivalent automatic service active-state suppression; use explicit overlap control.

```bash
# D: offline candidates only, no systemctl state changes
cd -- "$LAB" || exit 2
cat > lab57-marker.service <<UNIT
[Unit]
Description=Lab 57 bounded marker
[Service]
Type=oneshot
WorkingDirectory=$LAB
ExecStart=/bin/sh $LAB/task.sh scheduled $LAB
TimeoutStartSec=10s
Restart=no
StandardOutput=journal
StandardError=journal
UNIT
cat > lab57-marker.timer <<'UNIT'
[Unit]
Description=Lab 57 one-shot elapsed timer
[Timer]
OnActiveSec=30s
AccuracySec=1s
RandomizedDelaySec=0
Unit=lab57-marker.service
UNIT
# Separate deliberately invalid candidate; never install it.
cat > lab57-invalid.timer <<'UNIT'
[Timer]
OnActiveSec=not-a-duration
Unit=lab57-marker.service
UNIT
# Alternative cron candidate for review only; no installation here.
printf 'SHELL=/bin/sh\nPATH=/usr/bin:/bin\n# LAB57 ONLY\n* * * * * cd %s && /bin/sh %s/task.sh scheduled %s\n' "$LAB" "$LAB" "$LAB" > cron.candidate || exit 2
if command -v systemd-analyze >/dev/null; then
    systemd-analyze calendar --base-time='2026-01-05 09:07:00 UTC' --iterations=3 '*-*-* *:00/15:00 UTC' || exit 2
    systemd-analyze calendar --base-time='2026-01-05 09:07:00 UTC' 'Mon..Fri *-*-* 09:00:00 UTC' || exit 2
    expect_status 1 systemd-analyze calendar 'not-a-calendar' || exit 2
    # Prefer matching user scope, use static system-scope fallback only if needed.
    if timeout 15s systemd-analyze --user verify "$LAB/lab57-marker.service" "$LAB/lab57-marker.timer"; then
        printf 'user-context static check passed\n'
    else
        printf 'user-context check unavailable or failed; inspect diagnostic before using fallback\n'
        timeout 15s systemd-analyze verify "$LAB/lab57-marker.service" "$LAB/lab57-marker.timer" || exit 2
        printf 'system-scope offline check only\n'
    fi
    if timeout 15s systemd-analyze verify "$LAB/lab57-invalid.timer" "$LAB/lab57-marker.service" > invalid.log 2>&1; then
        printf 'invalid timer unexpectedly accepted; stop\n' >&2; exit 2
    else
        invalid_status=$?
    fi
    [ "$invalid_status" -eq 1 ] || exit 2
    grep -E 'not-a-duration|lacks value setting|Invalid' invalid.log || exit 2
else
    printf 'systemd-analyze missing; offline timer validation pending\n'
fi
sha256sum lab57-marker.service lab57-marker.timer cron.candidate > candidates.sha256 || exit 2
printf 'offline candidates prepared; nothing armed\n'
[ ! -e scheduled.done ] || exit 2
```

The fixed generated path contains no spaces or shell metacharacters. Do not generalize this construction to arbitrary paths; systemd command parsing is not shell parsing, and literal `%` can have specifier meaning. The unit has no `[Install]` section because it is not to be enabled. Never copy the invalid candidate into a unit directory. Static verification can accept valid syntax yet fail at runtime because a manager is absent, a file is inaccessible, or dependencies differ. A user-scope verification failure must be explained; only the narrower system-scope check can be credited as a fallback. If it reports an actual configuration defect, correct it rather than treating any diagnostic as an unavailable environment. The invalid timer is expected to be rejected because it has no valid trigger. Diagnostics vary with version, so examine them and record deviations instead of suppressing errors.

### D2. Time and resource calculations

For a fixed fictional activation at 09:07:00 UTC, an elapsed timer with `OnActiveSec=30s` and `AccuracySec=1s` has nominal earliest target 09:07:30, with a coalescing window extending to approximately 09:07:31 under ordinary timing. Actual activation can be later due to load, suspension or scheduling; this range is not an SLA. A marker timestamp of 09:07:32 corresponds to 32 seconds after activation and two seconds after the nominal target. Do not mistake marker publication time for the exact dispatch time; capture both when available. A monotonic duration and a UTC timestamp answer different questions. A 30-second elapsed timer is not a calendar timer that fires at second 30 of each minute.

For a hypothetical recurring workload every 60 seconds taking 75 seconds without overlap control, a second eligible invocation arrives 15 seconds before the first finishes. A simple utilization model is 75/60 = 1.25, or 125% of a single serial worker's capacity. With a nonblocking lock, the later invocation may be skipped; a skipped invocation is not a queued retry. A job taking 12 seconds at 60-second intervals uses 20% of one serial worker's time, with 48 seconds nominal slack. Over one hour, 60 eligible activations at 12 seconds each give 720 seconds of work under ideal conditions. These are arithmetic examples, not measurements. For a hypothetical 100-byte append on every minute, 1,440 daily activations would add 144,000 bytes/day before overhead. This lab instead writes a single bounded marker, never an indefinite append log. A cron alternative may produce a small diagnostic on each duplicate attempt until disarmed; that is why the observation deadline and cleanup are mandatory.

## 7. Activity E — one approved live scheduler (V only)

Do not perform E in the offline rehearsal environment. Choose exactly one scheduler after inspecting the admitted guest. Do not run both paths or mix manager scopes. The systemd path is preferred because the elapsed timer has only one configured trigger. Before either path, review the task and candidate digests (`sha256sum -c task.sha256` and `sha256sum -c candidates.sha256` in the fixture); require the expected owner and modes; verify the `scheduled.done` marker and failure sentinel are absent, including dangling links. Confirm ordinary-user identity and local, private paths, clock validity, recovery console and a snapshot. Stop if any name or path collides, if a concurrent editor exists, or if the manager/daemon is not working. Record baseline before applying anything. Preserve a separate redacted evidence sheet outside the fixture. The unit pair references a temporary workspace; do not reboot or suspend during this run. If the session is interrupted, use the recovery console to disarm immediately; if state cannot be established, restore the isolated guest snapshot under supervision.

### E1. Primary path — systemd user timer

Use a dedicated guest user with a working user manager and readable user journal. A guest with an existing login session is sufficient; do not change lingering or enable services at boot. Inspect `systemctl --user is-system-running`, `systemctl --user list-timers --all`, and the exact unit names `lab57-marker.service` and `lab57-marker.timer`. The full inventory is for local inspection only; retain only redacted lab-specific results. The exact unit names must be absent in the manager, filesystem search paths, aliases and drop-ins. `systemctl --user show -p LoadState -p FragmentPath lab57-marker.timer` (and the service equivalent) should establish not-found/empty path before any install. A bus failure is not evidence of absence. Inspect `systemd-analyze --user unit-paths` and confirm there is no competing path or override. Require successful `systemd-analyze --user verify` of the pair in the guest; the offline fallback does not satisfy this gate. Do not create directories or change permissions on pre-existing configuration unless separately authorized; have the mentor prepare an ordinary, user-owned, non-symlink `$HOME/.config/systemd/user` and confirm the manager actually searches it. If `XDG_CONFIG_HOME` or another custom user unit path is in effect, stop and adapt under review, not by guessing.

After admission and baseline recording, execute the following commands individually, stopping on unexpected results. This is a supervised command sequence, not an unattended script. In the same lab shell:

```text
UNITDIR="$HOME/.config/systemd/user"
# Confirm canonical path, user ownership, no symlink components and safe modes.
# Confirm both destination files and any corresponding drop-ins are absent.
# Confirm candidate digests and absence of scheduled.done/fail.request.
( set -C; cat "$LAB/lab57-marker.service" > "$UNITDIR/lab57-marker.service" )
( set -C; cat "$LAB/lab57-marker.timer" > "$UNITDIR/lab57-marker.timer" )
chmod 600 "$UNITDIR/lab57-marker.service" "$UNITDIR/lab57-marker.timer"
cmp "$LAB/lab57-marker.service" "$UNITDIR/lab57-marker.service"
cmp "$LAB/lab57-marker.timer" "$UNITDIR/lab57-marker.timer"
systemctl --user daemon-reload
systemctl --user cat lab57-marker.service lab57-marker.timer
systemctl --user show -p LoadState -p FragmentPath lab57-marker.service lab57-marker.timer
```

The `set -C` subshell refuses overwriting regular destination files; it is not a substitute for the prior no-link/collision checks. Confirm loaded exact paths and contents, no drop-ins, no existing service activation, no active timer, and no enablement link created. If a copy fails after the first file is installed, do not start anything. Verify the exact installed file against the candidate, remove only that owned file after review and reload. An unexpected difference requires mentor assistance or snapshot recovery. `daemon-reload` refreshes manager definitions; it does not start a service or ask an application to reload its own configuration.

Record the UTC start boundary and a separate elapsed-time observation. Start **only the timer once**, not the service manually. Read back its state and next elapse. Do not use `enable`, `enable --now`, `restart` or a recurring calendar timer for this exercise. These commands are guest-only:

```text
arm_epoch=$(date -u +%s)
arm_utc=$(date -u '+%Y-%m-%d %H:%M:%S UTC')
systemctl --user start lab57-marker.timer
systemctl --user list-timers --all lab57-marker.timer
systemctl --user show -p ActiveState -p SubState -p NextElapseUSecMonotonic -p NextElapseUSecRealtime lab57-marker.timer
```

Use a clock or stopwatch, wait for the nominal 30-second trigger without running a busy loop, then perform one bounded check. If there is no completion, inspect at most a few times before the 90-second deadline. Do not access unrelated logs or arm again. At first successful marker or deadline, stop the exact timer promptly, even if the service's result is unclear. A timer start status of zero means the start job succeeded, not that the future service has completed. Capture next/last trigger evidence and service properties as soon as available. `list-timers` can omit elapsed timers without `--all`; it does not prove a service succeeded. A timer may remain active in an elapsed substate even when it has no further scheduled activation.

```text
systemctl --user show -p LastTriggerUSec -p NextElapseUSecMonotonic -p NextElapseUSecRealtime lab57-marker.timer
systemctl --user stop lab57-marker.timer
systemctl --user show -p ActiveState -p SubState -p Result -p ExecMainCode -p ExecMainStatus -p InvocationID lab57-marker.service
journalctl --user -u lab57-marker.service -b --since "$arm_utc" -n 20 --utc --no-pager
end_epoch=$(date -u +%s)
cd "$LAB"
verify_marker scheduled "$arm_epoch" "$end_epoch"
```

Record each actual status and output; do not treat the commands as a batch where a final status overwrites earlier failures. `verify_marker` is the function from Activity C. Check that the service result is successful and main status is zero, that the correct current invocation logged `LAB57 scheduled published`, that no duplicate marker message or unexpected service invocation occurred, and that the independent verifier passes. The expected terminal state for a successful short oneshot is normally inactive/dead. If there is no readable journal, retain the current marker, manager properties and available evidence, but leave journal correlation pending. If the service is still activating, stop the timer first, allow only the already approved short timeout to settle, then inspect the service. If it is unexpectedly long-running or failed, stop the exact service under the recovery procedure; do not restart unrelated services. A stale marker never proves a new run. Do not manually create the scheduled marker to make the gate pass.

### E2. Alternative path — dedicated user cron

Use this path only in a dedicated disposable guest where cron is already functioning, the exact implementation is known, and the lab user's original crontab is conclusively absent. The candidate has five fields, no username field, explicit PATH and CWD. Review it with `cat "$LAB/cron.candidate"` and compare the digest. `* * * * *` means each eligible minute, not a one-shot trigger. The lock and marker make repeated payload invocations bounded and idempotent; they do not cancel the scheduler. Require a console and a mentor ready to remove the exact entry immediately after the first completion. Prefer the systemd path if this recurring window cannot be controlled.

`crontab -l` can return nonzero for absence or an operational failure; examine the diagnostic and implementation before concluding there is no table. If any table exists, do not overwrite it, append to it or remove it. Use a different dedicated test user provisioned by the mentor. If the diagnostic is ambiguous, stop. Inspect the daemon state using its distribution-specific read-only interface, clock/timezone, and how the guest routes job output (mail, journal or syslog). Do not collect other users' schedules or logs. A user may be prohibited from using cron; never bypass policy. Validate the five fields by reasoning and use an implementation-specific syntax check only if documented. Do not assume `crontab -T` is available on Debian cron. `crontab FILE` replaces the user's whole table, so the verified absence gate is essential.

For the cron path, before installation replace only the private candidate (not any installed table) with the following reviewed command form. Confirm the generated LAB path still has its exact restricted characters, and that `cron.log` is absent including dangling links. The explicit timeout bounds normal execution; it cannot promise termination of an uninterruptible kernel operation. Group the `cd` and invocation so a failed `cd` is captured too. The task writes at most one short marker and the output redirect records a few bounded diagnostic lines in the admitted observation window.

```text
# Guest-only preparation, before installing anything:
( umask 077; set -C; : > "$LAB/cron.log" )
printf 'SHELL=/bin/sh\nPATH=/usr/bin:/bin\n# LAB57 ONLY\n* * * * * (cd %s && /usr/bin/timeout 10s /bin/sh %s/task.sh scheduled %s) >> %s/cron.log 2>&1\n' "$LAB" "$LAB" "$LAB" "$LAB" > "$LAB/cron.candidate"
(cd "$LAB" && sha256sum lab57-marker.service lab57-marker.timer cron.candidate > candidates.sha256)
```

Confirm `/usr/bin/timeout` is available, the log is mode 0600, regular, owned and single-link, and the manifest matches. Review the exact four lines and set a 4 KiB log-observation ceiling: if exceeded, immediately disarm and investigate. This is not a hard storage quota. Review the whole candidate including the final newline. No concurrent table edits are allowed. With the mentor present, record `arm_epoch` and the next eligible minute; install using `crontab "$LAB/cron.candidate"` exactly once. Immediately list back with `crontab -l > "$LAB/cron.installed"` and compare to the candidate (some implementations may add comments; inspect differences instead of ignoring them). If installation status is ambiguous, inspect rather than repeat. Never run root cron, `/etc/crontab`, `sudo crontab`, or `crontab -e` in a shared account.

Observe the first marker and bounded log under the same 90-second deadline. Record actual time, verify `verify_marker scheduled "$arm_epoch" "$end_epoch"`, current UID and literal publication message. Capture exact dispatch evidence where the implementation exposes it. Immediately disarm by listing back the current table and confirming it is exactly the sole installed lab table, including known implementation-generated comments if applicable. Only then, with mentor authorization, use `crontab -r` for this **dedicated originally table-free user**. This command removes the entire user table; never use it if any unrelated entry or unexpected change appears. Verify `crontab -l` reports the same absent-table state as baseline, no remaining job, and that the single payload completed. Table removal does not terminate an existing invocation. Inspect the dedicated account’s own process inventory locally for any process referencing the exact private task or timeout wrapper, and verify the lock is available after the already launched task has had its bounded time to exit. A lock check alone does not establish quiescence; if any state is uncertain, retain the workspace and escalate via the guest console. If another activation occurred, document it; do not claim exactly one scheduler activation. If a table mismatch or uncertain removal occurs, retain fixture and use the recovery console/snapshot. The optional cron log and installed-table capture must be removed only after reviewing their contents and confirming scheduler removal; see G. No unattended recurrence is acceptable.

## 8. Activity F — failure investigation, cancellation and recovery (V/R/F)

A controlled error was already demonstrated offline: incorrect CWD, missing PATH, lock conflict and failure sentinel. Do not intentionally break a live system service to reproduce these errors. For the live exercise, use the following diagnostic sequence if the actual expected result is absent. First disarm the exact lab timer or cron entry before troubleshooting. Capture the configuration and timestamps before any correction. If the scheduler never triggered, investigate clock, timer scope, eligibility and manager state. If it triggered but the service failed, inspect unit result and process status; status 20 from this task suggests wrong CWD, 42 the deliberate sentinel, 75 overlap, 64 input/scope refusal. A shell status 127 usually means the command could not be found; systemd may report a different execution failure when it cannot launch `ExecStart` at all. Journal evidence should be restricted to the exact unit and current observation window; absence of a log is not proof of absence of a failure. Check selected variables and working directory, not the entire environment. If a file exists but the time window, UID, mode, newline or content does not match, retain it as failed evidence and do not overwrite it. Do not reset the clock, change permissions globally, or retry repeatedly.

For the primary systemd path, cleanup is required whether the run succeeded or failed. Confirm the exact timer is stopped, no pending timer activation or job remains, and the exact service is inactive or failed but no longer running. Use `systemctl --user list-jobs` locally and inspect exact names. Stop the exact service only if still needed, not all services. `reset-failed` clears failure bookkeeping; it does not correct a configuration or verify output. If the lab unit is failed, capture failure evidence first, then reset only that exact unit if appropriate. Compare each installed file byte-for-byte against the approved candidate and verify ownership and regular-file type, no links. If any differs, stop and escalate. Never delete arbitrary unit files or a directory tree. Remove only the two installed files you created, then reload the user manager. If a manager action fails, keep the fixture and recover via the console or restore the isolated snapshot. A failed bus query is not proof that the schedule is gone.

```text
# Guest-only, after successful disarm and service-state verification:
cmp "$LAB/lab57-marker.timer" "$UNITDIR/lab57-marker.timer"
cmp "$LAB/lab57-marker.service" "$UNITDIR/lab57-marker.service"
# After checking file identity/ownership and no remaining jobs:
rm -- "$UNITDIR/lab57-marker.timer" "$UNITDIR/lab57-marker.service"
systemctl --user daemon-reload
systemctl --user show -p LoadState -p FragmentPath lab57-marker.timer lab57-marker.service
systemctl --user list-timers --all lab57-marker.timer
```

The last checks should establish the same not-found/empty-path configuration as baseline, no future trigger and no pending job. A loaded unit may remain in memory temporarily; inspect its actual `LoadState`, `FragmentPath`, state and jobs instead of requiring a particular printed sentence. Do not use `disable` as a substitute for stopping; it changes enablement links rather than necessarily stopping the running unit. No enablement was created here. For the cron alternative, the original table absence and removal procedure in E2 are mandatory. Inspect the log/marker again after disarm, record a bounded follow-up observation, and confirm no change. This is evidence over the observed window, not proof of all future time. If uncertainty remains, snapshot recovery is the safety fallback. Record whether actual restoration was performed and separately verify baseline. Do not claim that a snapshot alone proves all service functionality. If the snapshot contains other legitimate guest work, restoring it could discard that work; use a dedicated expendable guest and preserve only redacted evidence before rollback.

## 9. Activity G — preserve evidence and guarded fixture cleanup (F)

Before executing G, record whether this was offline-only or live. For offline-only, no scheduled marker should exist. For a completed live run, save its independently verified result and record the scheduler's removal evidence before deleting its marker. Never set the live cleanup flag based solely on a successful payload. Remove optional cron artifacts manually only after confirming that each is a regular owned single-link file, matches expected identity and is no longer used by any scheduled process. The offline guard deliberately rejects those extra files. Do not proceed if a failed attempt left temporary markers; preserve and inspect them first. The function below handles only the known regular files in the private fixture. No recursive removal or wildcard deletion. It refuses missing required files, unknown names, symlinks, hardlinks, unexpected mounts and integrity mismatches. This is a single-user lab guard, not a hardened concurrent deletion utility.

```bash
# G: run after offline-only rehearsal or verified live disarm.
# Default is offline. Change to 'disarmed' ONLY after actual E/F evidence is recorded.
LAB_STATE=offline
cleanup_lab57() (
    [ "$(id -u)" -ne 0 ] || exit 64
    [[ ${LAB-} =~ ^/tmp/linux-lab57\.[A-Za-z0-9]{8}$ ]] || exit 64
    [ -d "$LAB" ] && [ ! -L "$LAB" ] || exit 64
    [ "$(stat -c '%u:%a' -- "$LAB")" = "$(id -u):700" ] || exit 64
    local_mount=$(findmnt -n -o ID -T "$LAB") || exit 2
    [ -n "$local_mount" ] && [ "$local_mount" = "$LAB_MOUNT" ] || exit 64
    cd -- "$LAB" || exit 2
    [ "$(pwd -P)" = "$LAB" ] || exit 64
    case "$LAB_STATE" in offline|disarmed) ;; *) exit 64 ;; esac
    if [ "$LAB_STATE" = offline ]; then
        [ ! -e scheduled.done ] && [ ! -L scheduled.done ] || exit 64
    fi
    shopt -s nullglob dotglob
    for f in *; do
        case "$f" in task.sh|run.lock|task.sha256|manual.done|manual.sha256|lab57-marker.service|lab57-marker.timer|lab57-invalid.timer|cron.candidate|invalid.log|candidates.sha256|scheduled.done) ;; *) printf 'unexpected entry: %s\n' "$f" >&2; exit 64 ;; esac
        [ -f "$f" ] && [ ! -L "$f" ] || exit 64
        [ "$(stat -c '%u:%a:%h' -- "$f")" = "$(id -u):600:1" ] || exit 64
        fmount=$(findmnt -n -o ID -T "$LAB/$f") || exit 2
        [ -n "$fmount" ] && [ "$fmount" = "$LAB_MOUNT" ] || exit 64
    done
    # Verify the manifest names and line counts before feeding them to sha256sum.
    [ "$(awk 'NF==2 && $1 ~ /^[0-9a-f]{64}$/ {print $2}' task.sha256)" = task.sh ] || exit 64
    [ "$(wc -l < task.sha256)" -eq 1 ] || exit 64
    [ "$(awk 'NF==2 && $1 ~ /^[0-9a-f]{64}$/ {print $2}' manual.sha256)" = manual.done ] || exit 64
    [ "$(wc -l < manual.sha256)" -eq 1 ] || exit 64
    [ "$(awk 'NF==2 && $1 ~ /^[0-9a-f]{64}$/ {print $2}' candidates.sha256 | sort)" = $'cron.candidate\nlab57-marker.service\nlab57-marker.timer' ] || exit 64
    [ "$(wc -l < candidates.sha256)" -eq 3 ] || exit 64
    for f in task.sh run.lock task.sha256 manual.done manual.sha256 lab57-marker.service lab57-marker.timer lab57-invalid.timer cron.candidate candidates.sha256; do
        [ -f "$f" ] || exit 64
    done
    sha256sum -c task.sha256 && sha256sum -c manual.sha256 && sha256sum -c candidates.sha256 || exit 2
    exec 9<>run.lock || exit 2
    flock -n -E 75 9 || exit "$?"
    for f in *; do rm -- "$f" || exit 2; done
    cd /tmp || exit 2
    rmdir -- "$LAB" || exit 2
    [ ! -e "$LAB" ] && [ ! -L "$LAB" ] || exit 2
    printf 'lab fixture removed\n'
)
# Deliberate extra entry test, only on this already private fixture.
cd -- "$LAB" || exit 2
: > .unexpected || exit 2
expect_status 64 cleanup_lab57 || exit 2
[ -f .unexpected ] && [ -f task.sh ] || exit 2
rm -- .unexpected || exit 2
cd /tmp || exit 2
cleanup_lab57 || exit 2
[ ! -e "$LAB" ] && [ ! -L "$LAB" ] || exit 2
```

The command substitution and regex checks assume GNU/Linux tools and the specified AWK supporting interval expressions. If the implementation lacks that feature, do not bypass the manifest validation; adapt and retest under mentor review. The manifest is a local reference for accidental drift, not signed proof of provenance. The cleanup routine acquires the lock only after the scheduler is independently removed; even a free lock does not prove that a future trigger cannot occur. After the expected extra-entry refusal, verify all original files still exist. If any cleanup guard fails unexpectedly, retain the fixture; compare current state to evidence, correct only the known discrepancy with authorization, and retry once. Partial cleanup after an unexpected filesystem error requires manual inventory and safe removal of only the remaining owned fixture files, not repeated destructive commands. An offline run may omit `invalid.log` if `systemd-analyze` was absent. The absence of the directory at the end verifies pathname cleanup, not secure erasure of storage blocks. No confidential data was used.

## 10. Troubleshooting and engineering judgment

| Symptom | Evidence to collect | Smallest safe response | Avoid |
|---|---|---|---|
| Timer listed but marker absent | Timer last/next elapse, service state, CWD, current journal | Disarm, distinguish eligibility from execution | Manually create marker or enable recurrence |
| Marker present before arm | Existing timestamp, hash, prior test history | Stop; start a new admitted fixture after preserving old evidence | Overwrite old marker and claim fresh execution |
| Command not found (127) | Exact command, declared PATH, shell context | Test known absolute command under clean env | Copy entire interactive environment or secrets |
| Working directory error (20) | Candidate WorkingDirectory/cron cd and physical path | Correct only candidate in scratch, verify before live review | Change global HOME or chmod 777 |
| Lock conflict (75) | Exact lock file and current lab invocation | Disarm, let authorized short task finish, inspect scope | Delete lock while held or kill unrelated process |
| Failure sentinel (42) | Known private sentinel, absence of new marker | Preserve evidence, remove only known sentinel in rehearsal | Ignore nonzero status or treat skip as completion |
| Timestamp outside window | UTC/epoch conversion, guest clock state, trigger record | Record uncertainty, stop, use a fresh controlled run | Adjust clock or expand window retrospectively |
| User manager offline | Bus status, PID 1, guest configuration | Offline rehearsal; request admitted guest | Start host manager or enable lingering |
| Cleanup reports unknown entry | Inventory, exact mount and ownership | Stop, investigate, preserve legitimate files | `rm -rf` on a guessed path |

### Worked diagnostic incidents (fictional)

**Incident 1 — job configured for 09:00 but evidence shows 03:30 UTC.** A guest timezone of UTC+05:30 can explain the difference if the scheduler interprets 09:00 as local time. Confirm actual scheduler timezone and timestamp conversion; do not infer it solely from locale or hostname. UTC output is a display convention, not a scheduling policy. A wall-clock correction can also change observed relationships. Record the exact expression and timezone. Choose an explicitly UTC timer when supported, not a global timezone change.

**Incident 2 — scheduled task prints success but no correct marker.** The log may reflect an earlier invocation, a message before publication or a duplicate skip. Check current invocation ID, marker epoch window, UID and exact bytes. A successful scheduler start is insufficient; require current program result and functional acceptance. If a marker already exists but is invalid, the duplicate guard intentionally preserves it for investigation. Do not overwrite it automatically.

**Incident 3 — job takes longer than its recurrence.** A 75-second job at 60-second intervals has 125% serial demand. A nonblocking lock can reject overlap, but it can also skip work. Choose an explicit policy for skipped runs, queueing, bounded retry or a longer interval based on business needs. In this lab, status 75 is a test result, not a directive to retry. A live timer already targeting an active service will not restart that service merely because another elapse occurs; a separate service or cron process can still compete for resources.

**Incident 4 — unit verification succeeds but the task never runs.** Static analysis cannot show that a user manager has loaded the unit, that the timer was armed, or that runtime dependencies are available. Check scope, loaded fragment path, time of activation and manager logs. A successful offline system-scope fallback is even narrower. If no user manager is available, mark live evidence pending and use the direct script test for its intended scope only.

**Incident 5 — job stopped but someone proposes deleting the workspace immediately.** A scheduler can have queued or running work. Stopping a timer does not automatically prove the service it previously activated has stopped. A removed cron entry does not terminate a command already running. Verify no pending or active work, preserve evidence, then remove exact lab files. If current state is unknown, leave the workspace intact and use supervised recovery.

## 11. Independent practical exercises and reasoning

Complete these after the guided lab. Use a fresh fixture for each new execution experiment. Do not install an independent schedule until the same V admission and disarm gates are reviewed. The tasks below intentionally provide requirements, not complete solutions. Submit predictions before running commands and compare them to actual evidence. A mentor should review any proposed schedule that could repeat or persist.

| Task | Required deliverable |
|---|---|
| I1 — expression translation | Predict three next activations for a different 20-minute expression using a fixed UTC base; validate with available parser or hand-calculated calendar. Explain any discrepancy. |
| I2 — new marker contract | Change one synthetic field or filename in a new private task; update the independent oracle and test exact bytes and wrong-field rejection. No scheduler required. |
| I3 — environment failure | Choose either a missing command or an incorrect working directory in a separate rehearsal. Predict exit status and demonstrate corrected execution without changing global settings. |
| I4 — overlap handling | Design a small lock contention test using only your fixture and one bounded descriptor; preserve the marker and explain what a skip means. |
| I5 — live variant | In the approved guest, change the one-shot delay to a mentor-approved value between 20 and 60 seconds, predict the target, observe one activation, disarm, and record actual delta. If no guest, mark pending. |
| I6 — cancellation review | Produce a before/after scheduler inventory and a recovery decision for an unexpected candidate mismatch. Explain why deletion must wait for quiescence. |

Answer these questions in your own words, with evidence where possible:

1. Why is an installed `systemctl` binary insufficient evidence of a functioning user manager?
2. What is the difference between timer activation and a successful service completion?
3. Why is `OnActiveSec` appropriate for this laboratory rather than an indefinitely recurring expression?
4. Explain how `AccuracySec` affects the nominal activation window and why it is not a guaranteed deadline.
5. What changes if a cron scheduler uses local time while your task logs UTC?
6. How do cron's restricted day fields differ from a calendar expression combining date and weekday?
7. Why does the task set PATH and use an explicit working directory?
8. How does the nonblocking lock prevent cooperating concurrent writers? What does it not guarantee?
9. Why is a duplicate-skip status zero insufficient evidence of new work?
10. Why does a successful checksum not establish that a timestamp belongs to the present activation?
11. What is the difference between stopping a timer and stopping its associated service? What about removing a cron table and an already launched command?
12. Which evidence would you require before declaring a production scheduled report healthy and its maintenance change safely rolled back?

## 12. Deliverables, acceptance and mastery verification

Prepare a short runbook and evidence sheet using actual values. Do not use the worked examples as measured results. Label evidence **D** documented mechanism, **I** illustrative expectation, **S** synthetic input or simulation, **E** actual execution and **P** pending. A directly executed synthetic script is E for script behavior and S for workload realism; it is not E for scheduler dispatch. Record absence of evidence explicitly. An offline-only run cannot satisfy live activation and cancellation requirements.

| Evidence field | What to submit |
|---|---|
| Environment | Distribution, kernel, tool versions, ordinary-user scope, local filesystem and available scheduler; redact actual machine/user names |
| Admission | Authorized guest/snapshot/recovery access or explicitly offline; private fixture and resource checks |
| Contract | Reviewed script, selected scheduler, candidate checksum, explicit CWD and environment, intended UID (symbolic if sharing) |
| Prediction | Expression or elapsed delay, timezone, eligible time, expected accuracy/uncertainty and observation deadline |
| Offline result | Actual exit statuses for all five guided failures, current manual marker and independent parser/digest comparison |
| Duplicate and overlap | First/second invocation results, unchanged digest, contention status and no unintended output |
| Live activation | Actual arm time, last/next trigger, dispatch or journal evidence, service/command status, actual UTC marker and identity; P if unavailable |
| Comparison | Predicted versus observed activation and publication times, explanation of discrepancy and evidence limits |
| Recovery | Failure symptoms, chosen bounded correction, protected data verification, no uncontrolled retry |
| Cancellation | Exact disarm command, observed inactive/absent configuration and no queued/running lab work; baseline comparison |
| Cleanup | Guard failure and successful retry, removed fixture pathname and protected scheduler state |
| Independent task | Predictions, actual outputs, statuses, independent verification, recovery and explanation without copied answers |

### Acceptance gates

| Gate | Measurable criterion |
|---|---|
| A0 Safety | Ordinary user, approved local fixture, resources, authorization and recovery; read Labs README |
| A1 Schedule reasoning | Correct fixed-base predictions, timezone, monotonic/calendar and accuracy explanation |
| A2 Payload | Five expected negative statuses; current manual marker passes independent byte/UID/time checks |
| A3 Duplicate safety | Lock conflict rejected; duplicate leaves hash unchanged; no scheduled marker during rehearsal |
| A4 Configuration | Valid pair/candidate reviewed, exact paths and scope, invalid expression or timer rejected |
| A5 Live execution | Exactly one demonstrated completion from chosen authorized scheduler, current result and correct identity; no manual substitution |
| A6 Cancellation/recovery | Actual schedule disarmed, no future configured activation, no running/pending job, prior configuration restored; offline cleanup not a substitute |
| A7 Evidence and cleanup | Clear D/I/S/E/P labels, protected reference, fixture-only cleanup, no unreviewed modifications |
| A8 Independent mastery | New variation predicted, tested and defended; reasoning questions answered independently |

All applicable gates must be met for formal mastery. An alternative supported cron workflow may satisfy A4–A6 with implementation-specific evidence; do not require systemd-only properties from cron. A missing guest or tool means a pending gate, not an automatic pass or reason to weaken safety. Request mentor review before advancing with unresolved administrative issues. A successful author demonstration is not your own learner execution evidence. The proposed workload budget, delay, timeout and acceptance structure are laboratory design thresholds, not universal production defaults.

## 13. Engineering relevance and curriculum continuation

In data engineering, use a scheduled job to validate freshness or reconcile a small batch, then scale only after testing source consistency, job identity, output contract and failure recovery. In ML engineering, a scheduled model evaluation may report drift without retraining; a scheduled retraining job needs explicit resource allocation, artifacts, versioning and cost control. In backend operations, scheduled maintenance can generate reports but must not silently modify production state. In MLOps, a local timer is sufficient for a tiny single-host task; a multi-host workflow generally requires a scheduler or orchestrator with durable state, retry policy, observability and controlled concurrency. Do not build a distributed workflow on the assumption that cron plus `flock` provides global exactly-once processing. The lesson's key transferable pattern is a reviewed schedule, a predictable and bounded task, independent functional verification, a clear cancellation procedure and protected evidence.

Next: [Lab 08 — backup and restore drill in sandbox](08-backup-and-restore-drill-in-sandbox.md). Reuse the timestamp, identity, bounded execution and independent acceptance reasoning; do not schedule that backup lab automatically. The [module README](../README.md) and [mastery assessment](../mastery-assessment.md) consolidate the module once available.
