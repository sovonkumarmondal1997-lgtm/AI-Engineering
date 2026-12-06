# 32 — systemd timers, `at`, and time-based job management

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `02-Linux-Filesystem-and-System-Administration/`  
**Subcategory:** `SC07-Scheduled-Jobs-Time-and-Host-Configuration/`  
**Scheduled file:** 34/70 · Lesson identifier: 32

## 1. Purpose, prerequisites and learning objectives

A scheduled job needs more than an expression describing when to run. It needs an execution identity, a well-defined environment, a bounded workload, observable results and a cancellation procedure. This lesson extends the recurring cron model into service-manager-controlled timers and queued one-time jobs. It prepares you to operate small local maintenance and data-processing tasks, not to administer a distributed scheduler.

Before starting, revise:

| Prerequisite | What you must already be able to do |
|---|---|
| [Cron and crontab](31-cron-crontab-and-scheduling-syntax.md) | Interpret a five-field expression; separate scheduling, process exit and output correctness; explain overlap. |
| [Service units](../SC06-Systemd-Services-and-Logging/27-systemd-service-units-and-systemctl-status-start-stop.md) and [service lifecycle](../SC06-Systemd-Services-and-Logging/28-systemctl-enable-disable-restart-and-daemon-reload.md) | Identify manager scope, activation state, enablement and configuration reload. |
| [Custom service units](../SC06-Systemd-Services-and-Logging/47-custom-systemd-service-unit-configuration.md) | Read `[Service]`, `Type=oneshot`, `ExecStart` and `WorkingDirectory`; explain why shell syntax is not automatically interpreted. |
| [Journal inspection](../SC06-Systemd-Services-and-Logging/29-journalctl-filtering-boot-unit-time-and-priority.md) | Filter by unit, boot and time; distinguish missing logs from successful execution. |
| Stage 1 overview, Module 01 shell and script lessons | Quote paths, capture exit status immediately, use a private fixture and follow guest admission and recovery requirements. |
| [Permissions and ownership](../SC02-Users-Groups-Permissions-and-Privilege-Management/06-ownership-chown-chgrp-and-permissions-chmod.md) | Verify that a job can traverse directories and write only where intended. |

If a prerequisite is missing, revise it before attempting the live lab. The examples below use only a POSIX shell, basic file operations and familiar service commands. No Python, ML frameworks, GPU, paid cloud or additional hardware is needed.

By the end, you should independently be able to:

- Describe timer-to-service activation and distinguish a one-shot service from a one-time timer.
- Interpret calendar and monotonic schedules; calculate nominal trigger times and explain precision, sleep and missed-run limitations.
- Explain persistence, overlap, execution identity and logging.
- Validate a candidate unit pair, install and start one authorized user timer, inspect both units and verify a fresh output marker.
- Submit, identify, inspect and cancel an authorized one-time `at` job where the utility and daemon are available.
- Inventory scheduled work within the correct user/system scope, choose a scheduling mechanism, diagnose failures and remove only your own changes.

Suggested study approach: theory → schedule prediction → offline validation → guided VM practice → independent exercise → evidence review. An estimated 2–3 active hours is a planning aid, not a required completion time or mastery threshold.

**Evidence convention:** D = documented behavior; I = illustrative configuration, calculation or output; S = simulation; E = your actual recorded execution; P = pending. All example outcomes here are expected/illustrative unless explicitly recorded by you. Never mark a live competency as E simply because a command is written here.

## 2. The architecture of time-based activation

A timer is a scheduling unit managed by systemd. A service is the executable workload description. A `.timer` file does not normally contain the command that performs the work; a matching `.service` file does.

```text
                      systemd manager (system or user)
                   ┌──────────────────────────────────┐
 Time / clock ────>│ example.timer                     │
                   │ schedule + activation policy      │
                   └─────────────┬────────────────────┘
                                 │ start request when due
                   ┌─────────────▼────────────────────┐
                   │ example.service                   │
                   │ identity, directory, command,      │
                   │ timeout, process and exit status  │
                   └─────────────┬────────────────────┘
                                 │ execute process
                                 ▼
                   workload ──> output / journal / status
                                 │
                                 ▼
                         independent result check
```

In the common paired naming scheme `example.timer` activates `example.service`. The timer may explicitly name another activation target with `Unit=`, but this lesson uses a matching pair. Calendar timers receive ordering relationships with system time targets; that ordering alone does not prove the clock is synchronized. The manager loads unit configuration, calculates a due time, monitors appropriate clock events and submits an activation request. The service manager applies dependencies and execution settings, starts the process and tracks its result. The kernel schedules the resulting processes; a timer does not reserve CPU, memory or I/O capacity, nor does it supply a hard real-time execution guarantee.

Contrast with cron: its daemon evaluates a crontab and invokes a command, normally through a shell. A systemd timer delegates process supervision to a separately configured unit. Neither mechanism validates whether a dataset, backup or report is correct by itself.

### 2.1 System manager versus user manager

| Scope | Typical local configuration | Inspection | Execution identity |
|---|---|---|---|
| System manager | `/etc/systemd/system/` for administrator-owned local units | `systemctl list-timers --all` | A system service may default to root unless explicitly configured otherwise. |
| Per-user manager | `~/.config/systemd/user/` on a default XDG configuration | `systemctl --user list-timers --all` | The user owning the manager; no root elevation needed. |

Other directories (vendor, runtime, generator and XDG paths) also participate in unit loading. Use `systemctl cat` and `FragmentPath` to identify the effective configuration instead of assuming a path. A user manager can be absent, can stop when sessions end, and may not run while the user is logged out. Persistent user-manager availability depends on local policy and configuration. Do not enable lingering or change login policy for this lesson. A system timer and a user timer of the same name are distinct objects; `sudo systemctl` is not the cure for inspecting the wrong manager.

### 2.2 Five different states to observe

1. **Installed/loaded:** the manager knows the unit definition.
2. **Enabled:** install-time links or policy arrange future activation, commonly through a target. This does not necessarily mean started.
3. **Timer waiting:** the timer is armed and has a future trigger.
4. **Service activation/result:** the manager attempted work and observed a process or unit outcome.
5. **Functional result:** the expected fresh, correct artifact was created or the intended condition was independently verified.

These are not interchangeable. A timer can be enabled but stopped, waiting while its previous workload failed, or elapsed while a one-shot service is inactive after successful completion. `LAST` in a timer listing is a trigger observation, not proof that a report was correct. Starting a timer successfully does not establish that its service has run.

## 3. Calendar and monotonic time

**Wall-clock (realtime) time** represents a date and time; it can be adjusted by time synchronization, administrator changes or other clock corrections. A time zone controls its local representation. **Monotonic time** measures elapsed time from a system-dependent reference without ordinary wall-clock jumps. The normal Linux monotonic clock excludes suspended time; a boot-time clock can include it. This distinction matters when a laptop sleeps. The next lesson studies system time and synchronization in depth; here we use the concepts without modifying any clock.

| Requirement | Appropriate starting model |
|---|---|
| Every day at 02:15 UTC | Calendar schedule (`OnCalendar=`). |
| 15 seconds after the timer is started | Monotonic schedule (`OnActiveSec=`). |
| 5 minutes after boot | `OnBootSec=`; check late-start behavior. |
| 10 minutes after the user manager starts | `OnStartupSec=`. |
| 30 minutes from the previous service activation | `OnUnitActiveSec=`. |
| 10 minutes after the previous service finishes/deactivates | `OnUnitInactiveSec=` for a bounded service. |

The relative directives refer to different events, not interchangeable elapsed durations. A timer that activates a service five minutes after **timer start** is not necessarily five minutes after **boot**. In containers, the system manager's `OnBootSec=` is treated like `OnStartupSec=`. When `OnBootSec=` or `OnStartupSec=` is already in the past at activation, it can trigger immediately. Other monotonic directives do not have that same documented past-due rule.

## 4. Calendar expressions: syntax and worked examples

Systemd calendar syntax is different from five-field cron syntax. Its general shape is:

```text
[weekday] year-month-day hour:minute:second [time-zone]
```

Brackets in this diagram mean optional parts, not literal characters to type. Use English weekday abbreviations, `*` for unconstrained values, commas for alternatives, `..` for ranges, and `/` for repetition within a field. The year-month-day fields are separated by hyphens; the time fields use colons. Calendar expressions are parsed by systemd, not expanded by the shell; quote them when using a terminal command.

| Calendar expression (I) | Intended nominal matches |
|---|---|
| `*-*-* 02:15:00` | Daily at 02:15 in the local zone. |
| `*-*-* 02:15:00 UTC` | Daily at 02:15 UTC. |
| `Mon..Fri *-*-* 09:30:00` | Weekdays at 09:30 local time. |
| `Mon,Wed,Fri *-*-* 08:00:00` | Monday, Wednesday and Friday at 08:00. |
| `*-*-01 03:00:00` | First day of each month, at 03:00. |
| `Mon *-*-01 03:00:00` | First day of a month **only when it is Monday**. |
| `*-*-* 09..11:00/15:00 UTC` | At 00, 15, 30 and 45 minutes of hours 09, 10 and 11 UTC. |
| `daily` | Calendar shorthand for daily midnight in local time. |
| `hourly` | Calendar shorthand for the start of each hour. |

The weekday constraint and the date constraints in the same expression must match together. In particular, the sixth example is not equivalent to the common cron OR interpretation when both day-of-month and day-of-week are restricted. Multiple separate `OnCalendar=` assignments instead provide alternative trigger expressions, not a conjunction. A coincident match is not a request for separate job instances.

### 4.1 Calculations

**Example A — repeated fields.** In `*-*-* 09..11:00/15:00 UTC`, the hour values are 9, 10 and 11 (three hours). The minute values are 0, 15, 30 and 45 (four per hour). There are `3 × 4 = 12` nominal occurrences per ordinary UTC day. The first is 09:00 and the last is 11:45; 12:00 is outside the range. A count of occurrences is not a count of successful executions.

**Example B — time zone conversion.** 02:15 UTC plus India's UTC+05:30 offset gives 07:45 local time in `Asia/Kolkata`, on the same date. Conversely, 02:15 in Kolkata minus 05:30 gives 20:45 UTC on the preceding date. Use the correct date when reconciling log records. Regions with DST can have ambiguous or absent local wall-clock times. UTC schedules avoid DST ambiguity in the schedule itself, but may shift relative to local business hours. Use the installed timezone database and validate dates around transitions; do not infer universally how repeated local times are handled.

**Example C — intervals and workload completion.** Imagine a timer starts at elapsed time 0, `OnActiveSec=2min`, and `OnUnitInactiveSec=5min`. Its first ideal activation is at 2 minutes. If the service exits successfully 40 seconds later, it deactivates at 2:40. Its next ideal activation is 7:40, then 13:20 if each run lasts exactly 40 seconds. The finish-relative schedule spaces workload completion and the next start by five minutes. Real manager delays and accuracy windows can shift these times. A service that never deactivates does not provide the expected finish-relative event.

### 4.2 Validate without installing a schedule

These commands parse expressions; they do not start a service, change system time or install any job. Use a non-root shell. Check `command -v systemd-analyze` and `systemd-analyze --version` first. Record the local version and time zone; use the UTC examples for reproducible comparison. Inspect the local `man systemd.time` and `man systemd-analyze` for supported syntax/options.

```bash
systemd-analyze calendar '*-*-* 02:15:00 UTC'
systemd-analyze calendar --iterations=4 'Mon..Fri *-*-* 09:30:00 UTC'
systemd-analyze calendar --base-time='2026-12-07 08:59:00 UTC' --iterations=4 '*-*-* 09..11:00/15:00 UTC'
systemd-analyze timespan '2min 40s'
```

`--base-time` fixes the reference point for a reproducible paper exercise; it does not change the system clock. The expected first four calendar matches in the third command are 09:00, 09:15, 09:30 and 09:45 UTC on 7 December 2026. The timespan equals `2 × 60 + 40 = 160 seconds`. The normalized form, next occurrence and iteration output may differ in representation across versions and zones. If your version lacks the option, calculate on paper and use the available parser with its current reference time. Never substitute an untrusted online scheduler with confidential expressions.

A useful negative test (read-only):

```bash
systemd-analyze calendar '*-*-* 25:00:00'
printf 'parser exit=%s\n' "$?"
```

Expected: an invalid calendar diagnostic and nonzero exit status; exact wording/status depends on version. Run in a dedicated shell without automatic exit on expected failure. A valid parse is evidence of grammar, not of the running manager's execution.

## 5. Timer configuration and operational semantics

A timer unit uses `[Unit]` for description and relationships, `[Timer]` for trigger settings, and optional `[Install]` for enablement. The associated service defines work. Use `man systemd.timer`, `man systemd.service`, `man systemd.exec` and `man systemd.unit` on the target environment.

### 5.1 Key directives

| Directive | Interpretation and important limitation |
|---|---|
| `OnCalendar=` | Wall-clock recurrence or a specific calendar instant. |
| `OnActiveSec=15s` | Single relative trigger 15 seconds after timer activation, absent other trigger expressions. |
| `OnBootSec=5min` | Relative to boot (container caveat above). |
| `OnStartupSec=5min` | Relative to manager startup, not necessarily machine startup. |
| `OnUnitActiveSec=30min` | Relative to the activated unit's last activation. Pair with an initial trigger if needed. |
| `OnUnitInactiveSec=10min` | Relative to the activated unit's last deactivation; use a service that finishes. |
| `Unit=example.service` | Selects the target unit; matching basename is the default. |
| `AccuracySec=1s` | Permitted coalescing window after nominal due time; default commonly one minute. Not a service-start deadline. |
| `RandomizedDelaySec=5min` | Adds a delay to spread triggers and reduce simultaneous load. |
| `Persistent=true` | Records trigger history for calendar schedules to catch up on activation after missed occurrences. |
| `WakeSystem=true` | Can request wake from suspend if hardware/privileges support it; changes monotonic clock treatment. Not used in the lab. |
| `RemainAfterElapse=` | Controls whether an elapsed timer stays loaded. Default true; simply starting a still-loaded elapsed one-shot timer again may do nothing. |

When multiple trigger directives are present, either kind of trigger may request activation. Resetting trigger directives with an empty assignment can reset the entire configured trigger list, including calendar and monotonic expressions; review effective units and drop-ins before editing. Keep default dependencies unless you understand and have authorization for special boot-time behavior.

### 5.2 Precision, jitter and resource cost

An illustrative daily job has nominal due time 02:00 UTC, `RandomizedDelaySec=5min`, `AccuracySec=30s`. The random delay can add 0 to 300 seconds and the coalescing window can add up to 30 seconds. For a running manager with an otherwise normal clock, the planned timer-expiry window is roughly 02:00:00–02:05:30 UTC. Actual workload start can occur later because of dependencies, system load, scheduling latency, sleep or catch-up behavior. This is not an SLA. Tightening `AccuracySec` may increase wakeups and power use; spreading work reduces peaks but adds delay. Choose timing relative to the business deadline and measured workload duration, not simply the smallest possible interval.

### 5.3 Persistence, missed events and overlap

Consider a daily 02:15 UTC schedule, stopped after Monday's run and activated on Thursday at 09:00 UTC. Tuesday, Wednesday and Thursday's scheduled times have passed. If recorded trigger history and the timer's calendar configuration support catch-up, `Persistent=true` requests a catch-up activation, potentially delayed by jitter. It is not a replay queue containing three independent jobs. It remembers triggering, not successful processing. With `Persistent=false`, a calendar timer does not obtain this particular inactive-period catch-up behavior. Ordinary sleep while the manager remains active is a different case: elapsed calendar events can be handled on resume, with multiple events for a timer coalesced into one activation. Normal monotonic timing pauses during suspend unless the appropriate wake/clock configuration changes it.

A successful catch-up job can still leave missing partitions. An application that must process every date needs a verified record of completed work and a bounded reconciliation strategy. For example, compare expected partition IDs to actual committed outputs and process only missing ones; do not infer all data is present because a timer triggered.

If the same target unit is already active, a timer does not start another instance of it just because the timer elapses. `Type=oneshot` without `RemainAfterExit=yes` is usually suitable for finite batch work; with `RemainAfterExit=yes`, the service remains active even after its process exits, preventing ordinary repeated activation. Long-running jobs can miss nominal triggers, and a calendar schedule whose interval is shorter than the service runtime can trigger again shortly after completion, depending on version/settings (systemd 257 introduced `DeferReactivation=` for this case). Do not assume automatic queuing, retry or a strict start-to-start interval. Different units, cron jobs, manual invocations, hosts and background processes can still overlap. Use bounded runtime, appropriate local locking if shared writers exist, idempotent operations and independent output checks. The lab below has a single authorized writer per output and no concurrent manual runs.

### 5.4 Configuration examples (study only)

The following are alternative `[Timer]` sections, not files to install on your host. A complete unit needs the associated service and context. Do not combine these without intentionally designing the combined schedule.

```ini
[Timer]
OnCalendar=*-*-* 02:15:00 UTC
Persistent=true
AccuracySec=1min
RandomizedDelaySec=5min
```

Use for a recurring local report whose processing can reconcile missed days. If the job requires strictly 02:15 start, jitter may be inappropriate; even without jitter the timer does not offer a hard guarantee.

```ini
[Timer]
OnActiveSec=2min
OnUnitInactiveSec=5min
AccuracySec=1s
```

Use for a finite local polling operation with an initial delay, then spacing relative to completion. Neither example is used for continuous live execution in the guided exercise. When a persistent calendar test is separately approved, stop the timer, preserve relevant evidence, and consult `systemctl clean --what=state` for removing only that timer's persistent timestamp state before uninstalling the unit. Do not clean existing timers or use a broad state cleanup command. This lesson's actual one-shot timer uses no persistence and requires no such deletion.

## 6. Command reference and scheduled-job inventory

Commands here are written for user scope. Omit `--user` only when inspecting an authorized system manager; do not turn a user example into a privileged system change.

| Command | Purpose / interpretation |
|---|---|
| `systemctl --user list-timers --all --no-pager` | Loaded timers, including inactive ones; next/last times and target units. Not exhaustive installed-file inventory. |
| `systemctl --user list-unit-files --type=timer --no-pager` | Installed timer unit files and unit-file states. |
| `systemctl --user cat NAME.timer NAME.service` | Effective file fragments and drop-ins; inspect only known test units. |
| `systemctl --user show NAME.timer -p LoadState -p ActiveState -p SubState -p LastTriggerUSec` | Selected timer properties, useful alongside list-timers. |
| `systemctl --user show NAME.service -p Result -p ExecMainCode -p ExecMainStatus` | Service result/exit information, which may reflect an earlier invocation. |
| `systemd-analyze --user verify FILE.timer FILE.service` | Candidate validation; no activation; can require local dependencies/user-manager setup. |
| `systemctl --user daemon-reload` | Re-read manager unit definitions; not a service restart. |
| `systemctl --user start NAME.timer` | Arm a timer; state-changing, guest-only. |
| `systemctl --user stop NAME.timer` | Disarm timer; does not generally stop already activated service. |
| `systemctl --user enable NAME.timer` | Arrange future activation via install links; no immediate start unless combined with `--now`. |
| `systemctl --user disable NAME.timer` | Remove install links; no general immediate stop. |
| `journalctl --user-unit=NAME.service -b -n 20 --no-pager` | Bounded current-boot service logs if accessible. |

`NAME` and `FILE` are explanatory placeholders in this table, not commands to paste unchanged. `systemctl is-active` reports activation and has a meaningful nonzero status for inactive units; it is not a generic success test. `systemctl show` success means properties were queried, not that the service performed useful work. `ExecMainCode` distinguishes ordinary exit from signal termination; interpret `ExecMainStatus` together with the code and `Result`, not always as an ordinary exit code.

A complete *local scope* inventory may require all of: user/system timer lists, unit-file inventory, authorized cron tables (lesson 31), `atq`, and authorized distribution-specific mechanisms. User output cannot prove that other accounts or schedulers are absent. Do not enumerate or publish other users' jobs, environment, paths or logs without authorization. Use local man pages and record only redacted, relevant evidence.

## 7. Guided lab A — a single systemd user timer

### 7.1 Safety contract and admission (read before any change)

**Class R:** observation or offline parsing. **Class F:** private synthetic fixture changes. **Class V:** installing unit files, reloading a manager, starting/stopping a timer or queueing/cancelling a job. V is restricted to an explicitly authorized disposable Linux VM with a dedicated unprivileged lab login, console access, recoverable snapshot and no host shares. Verify snapshot/recovery before changes. Record the pre-lab unit and queue inventory as the configuration baseline; there are no existing target files to back up because the lab requires unused unit names and an empty queue. No production, personal workstation scheduling, system timer modifications, root account, automatic package installation, enabling boot schedules, clock changes or disabling security controls. Use a supported Ubuntu/Debian or other compatible systemd distribution, Linux-native home storage and a functioning user manager. No secrets in environment, commands, units or outputs. Stop on unfamiliar paths, permission errors, unknown units, missing tools or unexpected existing data. Do not try to repair the host to make a lesson run.

Budget: two small unit files, one small shell script, one single-line marker per guided mode, at most one queued job at a time; service timeout 10 seconds and stop timeout 5 seconds. No real data, network or expensive computation. Reserve up to 60 seconds to observe the timer; this is a lab observation bound, not a guaranteed trigger time. Stop/disarm if it has not executed; diagnose rather than wait indefinitely. Avoid concurrent editors or other sessions changing the same units. If the VM cannot be admitted, perform sections 4 and 9 only and record live competence pending.

Inspect, as the normal lab user in a dedicated Bash session:

```bash
id -u
ps -p 1 -o comm=
command -v systemctl systemd-analyze journalctl
systemctl --version
systemctl --user list-timers --all --no-pager
systemctl --user list-unit-files --type=timer --no-pager
printf 'HOME=%s\n' "$HOME"
(cd -- "$HOME" && pwd -P)
```

Confirm UID is nonzero, the home is a private Linux-native path in the admitted guest, the user manager responds, and `/bin/sh`, `/usr/bin/date`, `/usr/bin/timeout`, `/usr/bin/mv`, `/usr/bin/mktemp` and `/usr/bin/rm` exist as trusted executables (check `test -x` and local package provenance). The lesson assumes the usual XDG config path. If `XDG_CONFIG_HOME` is set to a different location or the user manager uses a nonstandard home, stop and adapt under supervision rather than write files blindly. For a supported default path confirm no symlink or unexpected writable ancestor. Ensure `~/.config/systemd/user` is a private normal directory path under the lab account's ownership; missing components can be created after inspection.

### 7.2 Create the fixture and task

The fixed name is deliberate for easy cleanup and candidate verification. It must be absent before setup. If the name is already in use, stop; do not reuse or overwrite it. Run the following only after admission. If a command fails, stop the sequence, not merely the individual command.

```bash
# New dedicated lab shell; no root.
test "$(id -u)" -ne 0 || exit 1
umask 077
LAB="$HOME/.linux-admin-timer32"
UNITDIR="$HOME/.config/systemd/user"
test ! -e "$LAB" && test ! -L "$LAB" || exit 1
mkdir -m 700 -- "$LAB" || exit 1
cd -- "$LAB" || exit 1
```

Create `task.sh` in this directory using your editor (exact contents below). The program accepts only two named synthetic modes and creates a fresh timestamped output via a temporary file in the same private directory. The exit status is checked, and the script emits a small success message. There is no deletion of existing data or unbounded append. Repeating a mode replaces only that mode's lab marker; this is a latest-result marker, not a run ledger. Retain evidence before any rerun. The program assumes sole authorized writer and trusted private paths; it is not a production multi-writer transaction.

```sh
#!/bin/sh
# Task script: exact lab implementation.
PATH=/usr/bin:/bin
export PATH
umask 077
case "${1-}" in
    timer|at) mode=$1 ;;
    *) printf 'invalid lab mode\n' >&2; exit 2 ;;
esac
# This script expects the reviewed private fixture as its working directory.
if [ -e fail.request ]; then
    printf 'synthetic failure requested\n' >&2
    exit 42
fi
stamp=$(/usr/bin/date -u '+%Y-%m-%dT%H:%M:%SZ') || exit 1
tmp=$(/usr/bin/mktemp "./.${mode}.XXXXXXXX") || exit 1
trap '/usr/bin/rm -f -- "$tmp"' EXIT
trap 'exit 1' HUP INT TERM
printf 'mode=%s utc=%s result=ok\n' "$mode" "$stamp" > "$tmp" || exit 1
/usr/bin/mv -T -- "$tmp" "./${mode}.done" || exit 1
printf 'LAB32 mode=%s completed\n' "$mode"
```

`mv -T` and `mktemp` usage here assume GNU Coreutils; `-T` prevents treating the destination as a directory. The temporary file and destination are on the same filesystem. Rename publishes the completed marker as one pathname change, not a crash-durability guarantee. The trap removes only the newly created temporary path; interruption at an uncatchable signal can leave a small scratch file. No user-controlled paths or real credentials enter the script. A failure exits nonzero and leaves the previous marker unchanged, so an old marker must never be mistaken for the current run. The synthetic `fail.request` sentinel supports a controlled negative test. Do not create it for the positive run.

```bash
chmod 600 -- "$LAB/task.sh"
/bin/sh -n "$LAB/task.sh"
ls -ld -- "$LAB"
ls -l -- "$LAB/task.sh"
```

The service invokes the shell explicitly; execute permission on the script is not necessary. Syntax validation is not a run. Ensure no `timer.done`, `at.done` or `fail.request` exists (including dangling symlinks). Do not manually invoke `timer` mode before observing the first scheduled run.

### 7.3 Write candidate unit pair (not installed yet)

Save these two files beside the script using the exact names shown. `%h` is a systemd specifier for the home directory of the user-manager context, not a Bash variable. Use the default home configuration described above; the service deliberately does not use an interactive shell startup file.

`linux-admin-lesson32.service`:

```ini
[Unit]
Description=Linux admin lesson 32 bounded task

[Service]
Type=oneshot
WorkingDirectory=%h/.linux-admin-timer32
ExecStart=/bin/sh %h/.linux-admin-timer32/task.sh timer
Environment=PATH=/usr/bin:/bin
UMask=0077
NoNewPrivileges=yes
TimeoutStartSec=10s
TimeoutStopSec=5s
RemainAfterExit=no
Restart=no
StandardOutput=journal
StandardError=journal
```

The service specifies a finite workload, timeout and no automatic retries. `NoNewPrivileges` restricts gaining additional privilege through execution; it is not complete sandboxing. `%h` is resolved by the manager. `ExecStart` is parsed by systemd and invokes `/bin/sh` with the script as an argument. It does not evaluate arbitrary pipes, redirections or shell variables unless a shell is explicitly invoked to do so. If your home has unusual whitespace or special characters, use a simple dedicated test account or review quoting/specifier behavior with the local manual before proceeding.

`linux-admin-lesson32.timer`:

```ini
[Unit]
Description=Linux admin lesson 32 single delayed activation

[Timer]
OnActiveSec=15s
AccuracySec=1s
Unit=linux-admin-lesson32.service
Persistent=false

[Install]
WantedBy=timers.target
```

Only one relative trigger is configured, with a short accuracy window. The optional install section illustrates future activation configuration but **do not enable it**. The single trigger is intentionally not a 15-second repeating task. Verify candidates:

```bash
systemd-analyze --user verify "$LAB/linux-admin-lesson32.service" "$LAB/linux-admin-lesson32.timer"
printf 'verify exit=%s\n' "$?"
```

Review warnings and errors as well as exit status; some verifier diagnostics come from dependencies or an unavailable user-manager environment. If validation fails, stop. Do not suppress diagnostics or substitute a system-scope validation result for user-scope runtime evidence. Inspect both files and compare to the intended task.

### 7.4 Install and arm only the new units

Confirm both names are unused in the manager (not merely in the destination directory). Query the exact names:

```bash
systemctl --user list-unit-files 'linux-admin-lesson32.*' --no-pager
systemctl --user show linux-admin-lesson32.timer -p LoadState -p ActiveState -p FragmentPath
systemctl --user show linux-admin-lesson32.service -p LoadState -p ActiveState -p FragmentPath
```

Expect no existing installed definitions, no active units, and `LoadState=not-found` (queries may return nonzero for absent units). If any other result, ambiguity, bus failure or conflicting drop-in appears, stop. Verify the destination path and absence of both names, including links, before installation. The only intended writes outside the fixture are the two new user-unit files and any absent private configuration directory components. Record which directories already existed; do not remove preexisting directories later.

```bash
# After path/ownership/symlink inspection and absence checks above.
mkdir -p -- "$UNITDIR" || exit 1
for f in linux-admin-lesson32.service linux-admin-lesson32.timer; do
    test ! -e "$UNITDIR/$f" && test ! -L "$UNITDIR/$f" || exit 1
done
# Noclobber protects these new destinations in the dedicated, non-concurrent account.
( set -C; cat "$LAB/linux-admin-lesson32.service" > "$UNITDIR/linux-admin-lesson32.service" ) || exit 1
( set -C; cat "$LAB/linux-admin-lesson32.timer" > "$UNITDIR/linux-admin-lesson32.timer" ) || exit 1
systemctl --user daemon-reload || exit 1
systemctl --user cat linux-admin-lesson32.timer linux-admin-lesson32.service
```

Before starting, compare effective contents with the reviewed candidates; confirm both `FragmentPath` values point to your files and there are no unexpected drop-ins. Check that the service is inactive, marker absent and timer not enabled. Stop on any mismatch. If installation partly fails, leave it disarmed, record what was created and follow cleanup for only those files; do not blindly repeat the setup.

```bash
systemctl --user show linux-admin-lesson32.timer -p FragmentPath -p ActiveState -p UnitFileState
systemctl --user show linux-admin-lesson32.service -p FragmentPath -p ActiveState
# Record this UTC time as the start boundary for evidence.
date -u '+%Y-%m-%dT%H:%M:%SZ'
systemctl --user start linux-admin-lesson32.timer
printf 'start exit=%s\n' "$?"
systemctl --user list-timers --all linux-admin-lesson32.timer --no-pager
```

A nonzero start status is a stop condition; do not start the service manually to manufacture a scheduled success. After successful start, expect the timer to be waiting initially, then elapse around the planned 15-second delay. Inspect again after that delay, with a total observation limit of 60 seconds. There is no need for a busy loop. Do not leave the lab unattended.

### 7.5 Verify independently and interpret results

```bash
systemctl --user list-timers --all linux-admin-lesson32.timer --no-pager
systemctl --user show linux-admin-lesson32.timer -p ActiveState -p SubState -p LastTriggerUSec
systemctl --user show linux-admin-lesson32.service -p ActiveState -p Result -p ExecMainCode -p ExecMainStatus
journalctl --user-unit=linux-admin-lesson32.service -b -n 20 --no-pager
ls -l -- "$LAB/timer.done"
cat -- "$LAB/timer.done"
```

Only read the known synthetic marker; if it does not exist, record absence and diagnose. Expected illustrative evidence: timer elapsed, a recent `LAST` trigger, `Result=success`, a normal process exit with `ExecMainStatus=0`, and a private file containing `mode=timer utc=2026-12-07T02:15:15Z result=ok` (timestamp is illustrative, not what your machine must produce). The service may be inactive and the one-shot timer may remain active in elapsed state; neither means another run is due. Service properties can reset after garbage collection, so correlate current invocation logs and marker with the recorded start boundary, not an old default success property. User journal access can be missing; record this limitation and retain the private marker and available manager evidence. Without evidence linking the invocation to the timer, report partial verification.

For the functional test, the marker must have been absent before start, contain exactly one line in the expected format, report mode `timer`, and have a timestamp consistent with the observed trigger and current clock. Confirm the file belongs to the lab user, is a regular file and has no group/other access. Compare its timestamp with the known start time and `LAST`; explain any discrepancy instead of assuming synchronized clocks. Record before/after, exit statuses, bounded logs and actual result in your evidence notes.

### 7.6 Controlled failure demonstration (optional, guest only)

First stop the timer and confirm the service is no longer running; no queued activation may remain. Save the positive marker and its checksum in your notes. In the private fixture create the synthetic `fail.request` file, then explicitly start the service (not the timer). This is a manual failure test, not a scheduled run. Capture the expected nonzero `systemctl start` status and inspect `Result`, `ExecMainCode`, `ExecMainStatus` (expect normal exit code 42), journal and unchanged marker checksum. If the failure does not match, stop and investigate. Remove only your sentinel and, once the service is stopped, optionally invoke the service manually to confirm recovery, recording this as a manual test. Do not enable retry loops or disable security settings. An existing good marker must not turn the failed attempt into a pass. `systemctl --user reset-failed linux-admin-lesson32.service` is appropriate only for this owned test unit after collecting failure evidence; it clears failed state, not the underlying cause.

### 7.7 Disarm, rollback and cleanup

Class V; same admitted guest, same user and exact installed names. Stop the timer **first**, then the service; stopping the timer alone may leave an already-started job executing. Inspect manager jobs and both unit states. If stop fails or a task is still active, preserve evidence and use the approved guest recovery plan; do not delete its executable or force-kill unrelated processes.

```bash
systemctl --user stop linux-admin-lesson32.timer || exit 1
systemctl --user stop linux-admin-lesson32.service || exit 1
systemctl --user show linux-admin-lesson32.timer -p ActiveState -p SubState -p UnitFileState
systemctl --user show linux-admin-lesson32.service -p ActiveState
systemctl --user list-jobs --no-pager
```

Confirm no relevant pending jobs, no active/activating unit, and no enablement. A failed but stopped unit is not a running process; retain its diagnostic evidence before clearing it. The exercise never enables the timer. If you independently enabled it, disable only this owned timer after reviewing the enablement links and confirming the intended scope. Review exact files and compare to candidates before deleting; if they differ unexpectedly, stop and escalate. For partial installation, remove only files you can prove you created. In the ordinary complete case:

```bash
cmp -- "$LAB/linux-admin-lesson32.service" "$UNITDIR/linux-admin-lesson32.service" || exit 1
cmp -- "$LAB/linux-admin-lesson32.timer" "$UNITDIR/linux-admin-lesson32.timer" || exit 1
rm -- "$UNITDIR/linux-admin-lesson32.timer" "$UNITDIR/linux-admin-lesson32.service" || exit 1
systemctl --user daemon-reload || exit 1
systemctl --user list-unit-files 'linux-admin-lesson32.*' --no-pager
systemctl --user list-timers --all linux-admin-lesson32.timer --no-pager
```

Confirm there is no installed definition, no future scheduled activation and no relevant queued job. A manager may retain an unloaded/not-found or historical failed object briefly; interpret `LoadState`, state and job listing, rather than require every historical trace to vanish. Retain private fixture for the next guided activity, not as a live schedule. Remove only directories created by this lab if empty and appropriate. Never remove the entire user configuration directory. If uncertain, revert the authorized guest snapshot only after preserving needed evidence and confirming its recovery scope.

## 8. Guided lab B — one-time scheduling with `at`

### 8.1 Architecture and commands

`at` submits shell commands for a later time. On common Linux implementations the submission utility stores a job in a protected spool; `atd` checks due work and dispatches it under the submitting account's authorized execution context. The submitting command can finish and the terminal can close while the queued job remains. The spool is not a place for manual editing. `at` is not recurring cron and does not require a paired service file. The daemon, scheduler permission policy and execution environment still matter.

```text
 at command / reviewed input file
                |
                v
    protected queue (job ID, time, script/environment)
                |
              atd  ---- due time ----> noninteractive /bin/sh
                                             |
                                  output / status / side effects
```

| Command | Meaning on typical Debian/Linux `at` |
|---|---|
| `at 14:30` | Read commands from stdin; schedule at 14:30 (usually next day if today's time has passed). End interactive input with Ctrl-D. |
| `at now + 10 minutes` | Submit for a time roughly ten minutes ahead, subject to scheduler resolution and clock. |
| `at -f FILE now + 2 minutes` | Submit commands from a reviewed file rather than interactive stdin. |
| `at -t [[CC]YY]MMDDhhmm[.ss]` | Numeric timestamp syntax where documented by the installed implementation; brackets denote optional parts. |
| `atq` or `at -l` | List pending jobs visible to the current account. |
| `atrm JOBID` or `at -d JOBID` | Cancel an identified job by numeric ID, normally before dispatch. |
| `at -c JOBID` | Display stored job script on implementations that support it; may reveal captured environment and secrets. Do not use on real jobs here. |
| `batch` | Queue load-dependent work; load policy and daemon options vary. Awareness only. |

`FILE` and `JOBID` are placeholders. Do not submit the table's examples as a batch. In Debian's implementation, explicit past timestamps may run as soon as possible, so confirm the queued date rather than relying on a remembered expression. Jobs are typically interpreted by `/bin/sh`; Bash syntax requires an explicit Bash invocation. The submission environment, working directory and umask are commonly captured with documented exclusions. This is **different from cron's usual small environment**, but not equivalent to a full interactive shell session. Captured variables can become stale or disclose credentials. Do not submit from a session containing tokens or real secrets. Mail delivery of stdout/stderr depends on configured local mail infrastructure; a missing email is not proof of failure or success.

On Debian, `/etc/at.allow` (if present) takes precedence over `/etc/at.deny`; with only the latter present, unlisted users are allowed, and with neither, only root may submit. Other releases or security layers may differ. Inspect local documentation and escalate a denial to the authorized administrator; do not edit these files, inspect protected spool contents or bypass account policy. An available `at` executable does not prove `atd` is active.

### 8.2 Preconditions and safe submission

The class V admission in section 7.1 also applies here. Finish the timer cleanup before queueing work. Use the same private fixture, an authorized dedicated account with no existing queued jobs and no secrets. Confirm no `fail.request` or `at.done` exists. If `at` or `atd` is unavailable, do the paper simulation in section 9; the live competency stays pending. Installation or enabling a daemon requires separate approved guest administration using lessons 24–28; do not install or start it simply to force completion of this exercise. The typical service name is `atd.service`; verify the actual name on your guest.

```bash
command -v at atq atrm
systemctl is-active atd.service
atq
```

This uses system-manager observation for daemon status, not a privileged mutation. Confirm each utility exists at its reviewed trusted location and the daemon is active. Check the local `man at`, `man atd` and `man at.allow`. An empty queue after successful `atq` is required for this exercise. If access is denied or the query fails, stop. Do not assume that no output means success. Use one job at a time. Budget: one tiny marker, one small status file, one small log, no networking, maximum task timeout 10 seconds plus termination grace. The queue itself may persist while a machine is off; never discard the fixture or shut down a guest with an outstanding test job unless reverting to a verified pre-lab snapshot.

Create `$LAB/at-job.sh` using your editor. This is the exact input file to submit; it is not an executable requiring chmod +x. Use a clean shell environment for the submission and a trusted absolute working directory inside the private guest home. The wrapper has explicit output and status capture; the `at` submission exit code only reports queue acceptance, not the future task result.

```sh
#!/bin/sh
# at input wrapper: exact lab implementation.
PATH=/usr/bin:/bin
export PATH
umask 077
cd -- "$HOME/.linux-admin-timer32" || exit 1
/usr/bin/timeout -k 2s 10s /bin/sh ./task.sh at > ./at.log 2>&1
rc=$?
printf 'exit=%s\n' "$rc" > ./at.status || exit 1
exit "$rc"
```

The command redirects both output streams to the private `at.log`; `at.status` records the actual wrapper exit status. GNU `timeout` normally returns 124 on timeout, and signal termination or forced kill can produce other nonzero values. A zero wrapper status still needs the correct fresh marker. The timeout constrains this known tiny task; it is not a general guarantee that arbitrary background descendants are cleaned up. Verify that the lab script has no such descendants. Do not use `at -c` to prove no secrets were captured; use a clean dedicated account, reviewed input and an explicit environment allowlist at submission.

```bash
chmod 600 -- "$LAB/at-job.sh"
/bin/sh -n "$LAB/at-job.sh"
AT_BIN=$(command -v at) || exit 1
# Confirm AT_BIN is the reviewed absolute executable, not an alias/function.
# Submit exactly once; do not repeat if the response is ambiguous.
(cd -- "$LAB" && umask 077 &&
    /usr/bin/env -i HOME="$HOME" PATH=/usr/bin:/bin \
      LOGNAME="$(id -un)" USER="$(id -un)" SHELL=/bin/sh \
      "$AT_BIN" -f "$LAB/at-job.sh" now + 2 minutes)
printf 'submission exit=%s\n' "$?"
atq
```

Record the actual assigned numeric job ID, time and owner from the response and `atq`. If submission reports an error or uncertain output, inspect the queue before any retry; a job may already have been accepted. The `env -i` allowlist limits inherited variables; `at` itself may add defaults. The wrapper explicitly sets PATH, uses a private directory, does not assume inherited current directory, and uses a UTC timestamp for its output. The displayed queue time may be local. Do not post real account names or paths. If the scheduled time is unexpectedly in the past, cancel the owned pending job if possible and check whether dispatch already occurred.

Wait only within the approved observation window: the recorded due time plus 60 seconds. Inspect once before due time and once after; do not continually poll. If not executed by the observation boundary, cancel a still-pending owned job and diagnose. No unattended retries.

### 8.3 Verify the one-time job

```bash
atq
ls -l -- "$LAB/at.done" "$LAB/at.status" "$LAB/at.log"
cat -- "$LAB/at.status" "$LAB/at.done" "$LAB/at.log"
```

Read only files that exist and are known synthetic. Expected I: the recorded job is no longer pending, `at.status` contains `exit=0`, `at.done` contains exactly one `mode=at utc=... result=ok` line with an appropriate fresh timestamp, and `at.log` contains the expected small completion message. Verify ownership, mode and file type; correlate with the recorded job ID/time. Queue disappearance is not enough: it could have been cancelled or already dispatched with a failure. A nonzero status or missing marker means the workload has not passed the functional check. Inspect bounded `journalctl -u atd.service --since '10 min ago' -n 20 --no-pager` only if authorized on the guest; daemon logs and local mail availability vary. Do not expose unrelated job data. If no reliable dispatch evidence exists, describe the available evidence accurately.

### 8.4 Cancellation exercise

First confirm the prior job is no longer pending or running; preserve its result and checksum. For this cancellation drill use a *different* reviewed input file that would produce a distinct `cancelled.done` marker if wrongly dispatched. Create `$LAB/cancel-job.sh` with these exact contents:

```sh
#!/bin/sh
umask 077
cd -- "$HOME/.linux-admin-timer32" || exit 1
printf 'unexpected execution\n' > ./cancelled.done || exit 1
```

This bounded test would have only one synthetic side effect. Confirm the marker is absent and the queue empty, then submit once with ample time to cancel:

```bash
chmod 600 -- "$LAB/cancel-job.sh"
/bin/sh -n "$LAB/cancel-job.sh"
(cd -- "$LAB" && umask 077 &&
    /usr/bin/env -i HOME="$HOME" PATH=/usr/bin:/bin \
      LOGNAME="$(id -un)" USER="$(id -un)" SHELL=/bin/sh \
      "$AT_BIN" -f "$LAB/cancel-job.sh" now + 10 minutes)
printf 'submission exit=%s\n' "$?"
atq
```

Record the actual numeric job ID from this submission. Before issuing a removal, verify the exact ID, owner and intended future time against the successful queue listing. Use `atrm` with that ID only. The following commands are a guarded interactive example, not an automatic queue-wide deletion:

```bash
read -r -p 'Enter the confirmed lab cancellation job ID: ' JOBID
case "$JOBID" in ''|*[!0-9]*) printf 'Invalid ID; stop\n' >&2; exit 1 ;; esac
# Confirm once more that this exact ID is the pending lab job you just submitted.
atq
# Continue only after that human verification.
atrm "$JOBID"
printf 'cancellation exit=%s\n' "$?"
atq
```

Immediately verify the same ID is absent from a successful queue listing and the cancellation marker is absent. This verifies queue removal before the observed due time, not that no process could ever run: cancellation can race with dispatch. If the ID disappeared before removal or removal fails, check the marker and actual job state; do not assume `atrm` stops a running process. A running job requires a separate authorized process-level diagnosis; never kill arbitrary processes by name. For stronger independent evidence, retain the fixture in the admitted guest and inspect the marker after its recorded due time, or mark that observation pending. Do not queue another job just to recreate the cancellation.

### 8.5 Final cleanup and recovery

No test job should be pending or running, and both timer units must already be removed/disarmed. Check queue, service jobs, unit-file list and relevant state again. Preserve redacted evidence before deleting anything. Review the exact fixture path, ownership and names, then remove only known lab files that you actually created, using explicit paths (for example `rm -- "$LAB/at-job.sh"`); use `rmdir -- "$LAB"` only when it is empty. Do not use recursive deletion, wildcards or remove preexisting configuration directories. Inspect and remove only known temporary scratch files left by your own interrupted run. If cancellation/stop cannot be verified, keep the fixture intact, isolate the guest from any real workload and use the approved snapshot recovery procedure. A snapshot restore may revert newer local work; confirm its scope. No configuration changes to host or daemon policy are needed for this lesson.

## 9. When a live environment is unavailable

| Environment | Appropriate learning route |
|---|---|
| Disposable VM with systemd and login user manager | Preferred route for Lab A. `atd` must separately be installed, active and authorized for Lab B. |
| Native Linux workstation | Only authorized read-only inspections and offline calendar parsing; no schedule installation here. |
| WSL 2 | Some configurations support systemd; user-manager/session and distro shutdown behavior differ. Use offline parsing or admitted guest, not host config changes. |
| Container | May not have systemd as PID 1, user bus, `atd`, or usable journal. Use offline parser and script fixture only. Do not start privileged containers or mount host control sockets. |
| Missing tools/manager | Use manual-derived schedule calculation, candidate units on paper, and simulated records below. Record live checks as P. |

**Simulation S — timer incident:** Suppose the timer listing shows `LAST=02:15:00`, service result `exit-code`, `ExecMainStatus=42`, and the private marker still contains yesterday's time. This is evidence of a trigger and a failed invocation; no new successful output is demonstrated. Identify the exact unit, inspect bounded logs, verify the failure sentinel or documented cause, and remove it only if it is your own authorized test artifact. Repeat a separately approved bounded test and compare the fresh result. Do not change the schedule merely because the workload failed.

**Simulation S — queued job:** Suppose `atq` at 10:00 shows job 17 due 10:10, cancellation at 10:01 is successful, a second `atq` has no 17, and the distinct marker is absent at 10:11. This illustrates a cancelled-before-dispatch case. It is not actual scheduler evidence. If the marker had appeared, queue removal alone would not have prevented execution. Never run `atrm 17` based on this illustrative ID.

If your environment lacks a manager or daemon, you can still explain architecture, validate syntax where tools exist, and reason from these records. Neither a direct shell invocation nor a simulation demonstrates live unit activation, queue execution, cancellation or cleanup.

## 10. Troubleshooting systematically

Start with the question: **did the intended scheduler request the intended job in the intended scope, and did that job produce the intended new outcome?** Work down the chain; do not change unrelated services.

| Symptom | Evidence to inspect | Reasoned next action |
|---|---|---|
| `Failed to connect to bus` | PID 1, session/user manager, manager query | Use an admitted compatible environment. Do not add sudo or start arbitrary systemd instances. |
| Timer not found | `list-unit-files`, `FragmentPath`, candidate filename, correct scope | Check paths, ownership and approved `daemon-reload`; don't overwrite a vendor unit. |
| Timer has no next time | `SubState`, `LastTriggerUSec`, actual directives | One-shot elapsed may be normal; check calendar grammar and whether the schedule has future matches. |
| Enabled but no job | `is-enabled`, `is-active`, manager uptime | Enablement is not activation; check actual manager availability. |
| Timer elapsed, service failed | service `Result`, exit code, journal, working directory and executable | Diagnose the service, not the calendar. Review path access, environment and synthetic failure. |
| Service inactive after a run | result, process exit and fresh marker | A successful oneshot may be inactive. No need for `RemainAfterExit=yes`. |
| Schedule fires later than expected | zone, clock, next/last, accuracy, random delay, load | Compare nominal and actual time; don't claim precise real-time guarantee. |
| Repeated timer not rerunning | target active, oneshot behavior, interval vs runtime | Review bounded work and deactivation; do not set restart loops. |
| Missed dates after shutdown | persistent calendar state, job completion ledger | Reconcile missing artifacts; persistence is not a replay queue. |
| `at` denied | `atq` result, daemon availability, local manual and authorization | Escalate through legitimate admin; no root workaround or permission weakening. |
| Queued but no output | queue ID/time, daemon, job wrapper/status/marker, directory | Check dispatch and failure; don't blindly resubmit. |
| Job absent after queue query | actual query status, cancellation log, marker | Distinguish pending, dispatched, failed and cancelled. |
| Log missing or permission denied | journal scope, retention, identity and private marker | Use permitted alternative evidence; never dump all logs or disable security. |
| Cleanup fails | pending jobs, active service, effective config and ownership | Preserve state, disarm own schedule, escalate or recover approved guest. |

When a command fails, capture status immediately. An error from `systemctl` can describe manager communication, missing unit, invalid configuration or failed activation. Read its diagnostic and relevant scoped evidence before interpreting numbers. For `at`, a submission return of zero is not the future process exit status. Some status codes vary by implementation; use local manuals instead of memorizing unsupported universal tables. Keep sensitive paths, usernames, service arguments and logs private. If mandatory access controls appear involved, follow the later denial diagnosis lesson rather than weakening policy.

## 11. Selecting cron, systemd timers or `at`

| Dimension | Cron | systemd timer | `at` |
|---|---|---|---|
| Typical workload | Recurring calendar job | Calendar or elapsed-time local workload, managed as a unit | One-time deferred action |
| Configuration | Cron table and command | Timer + service unit | Queued shell input/job ID |
| Execution management | Cron daemon; job script handles much of the lifecycle | Unit state, dependencies, timeouts and scoped journal integration | `atd` dispatch and shell wrapper |
| Timing resolution | Usually minute-based | Time syntax includes seconds/subseconds; accuracy and actual dispatch vary | Implementation/daemon dependent, often minute-scale |
| Inactive-period catch-up | Ordinary cron has no generic replay of missed shutdown intervals; extensions differ | `Persistent=true` for calendar activation, not replay or success tracking | A queued overdue job may execute after daemon resumes; verify local behavior |
| Concurrent work | Separate matching launches can overlap | Same active target not restarted; other paths can overlap | Separate job IDs may execute concurrently |
| Environment | Typically small, configured explicitly | Unit execution settings and manager environment | Commonly captured submission environment/cwd, with exclusions |
| Cancellation | Remove specific recurring entry; running process separate | Stop exact timer, separately stop target if appropriate; disable only if enabled | `atrm` exact pending ID; running process separate |
| Portability | Widely available but implementation differences | Requires compatible systemd manager | Optional package/daemon and policy |

**Software/backend:** a recurring local cleanup report may suit cron; a finite service health snapshot with explicit identity and timeout may suit a timer. Do not let a scheduler stand in for actual application-health tests.

**Data engineering:** a daily partition inventory at a specified timezone benefits from calendar scheduling. A persistent timer can request catch-up after downtime, but a data job must reconcile missing partitions and verify counts/checksums. A high-volume DAG belongs to subsequent orchestration topics.

**DevOps/SRE/platform engineering:** schedule a bounded local maintenance check under a supervised unit, distribute start times when simultaneous launches cause load, and correlate trigger and work outcomes. Never schedule an uncontrolled patch, restart or destructive cleanup.

**ML/MLOps/AI infrastructure:** a small metadata or checksum check on model artifacts can be periodic; a one-time synthetic inspection may use `at`. Use CPU-only mock files here. A timer is not a GPU allocator, workflow dependency engine, model training platform or budget controller. Actual training jobs require later workload/resource controls and a reliable job record. Avoid triggering paid inference calls in this lesson.

**Trade-offs:** cron is compact and familiar, but lifecycle visibility may require more wrapper logic. A timer separates policy from workload at the cost of manager-specific configuration and dependency knowledge. `at` is convenient for a single action, but queued work and captured environment require audit and cancellation discipline. Local tools have no automatic distributed exactly-once execution guarantee. Choose the least complex mechanism satisfying verified requirements and recovery constraints.

## 12. Independent practice — attempt before requesting solutions

These are independent tasks. The guided examples above teach the mechanics; do not copy them verbatim as an assessment submission. Do not install recurring schedules for practice. Record predictions, actual observations and discrepancies separately.

### Foundation

1. Draw the flow from calendar expression to service execution and marker. Explain what the timer knows and what it does not know.
2. Interpret `Tue,Thu *-*-* 16:45:00 UTC`, `*-*-15 01:00:00`, and `OnActiveSec=90s`. Distinguish trigger times from service exit.
3. Compare a one-shot timer with a `Type=oneshot` service. Explain why the terms are related but not equivalent.

### Intermediate

4. Design a paper calendar expression for weekdays at 06:20 UTC. Calculate the corresponding Kolkata times and verify three matches using the installed parser when available.
5. A job begins at elapsed minute 3, runs 70 seconds, and the next start is 4 minutes after completion. Predict the next two ideal starts; describe why observed times could differ.
6. Write a paper timer/service pair for a private checksum inventory, specifying identity, working directory, timeout, no secrets, and functional verification. Do not install it. Use local unit validation where available.
7. A weekly calendar task missed two weeks while the timer was inactive. Explain the expected limitation of persistence and design a record of missing work rather than assume two replays.

### Advanced within this module

8. In an admitted disposable guest with an unused unit name and a fresh private fixture, implement an independently designed **one-time** timer that creates a small synthetic report. Establish a before/after oracle, validate both units, record the timer and service result, then remove the schedule. Use a different marker and a reasonable observation limit. No root, enablement or repeated triggers.
9. Where `atd` is available, schedule one harmless independent marker task and demonstrate cancellation of a distinct future job. Prove job identity and cancellation evidence without using a real or guessed job ID.
10. Given a simulated timer in elapsed state with failed service result and an older marker, propose read-only checks in order, a narrowly scoped remediation, and a negative test. Do not propose a global restart or MAC change.
11. Compare mechanisms for a daily local dataset inventory, a single future lab notification and a finite job with a delay after completion. Defend each decision, including recovery and scope limitations.

If live tools are absent, submit calculations and clearly labeled simulations for knowledge review. Tasks 8–9 remain live-evidence pending. No full solutions are included here.

## 13. Evidence, acceptance and mastery

Record a compact evidence sheet for each attempt:

| Field | What to record |
|---|---|
| Lesson and activity | Exact file, guided or independent task, date |
| Environment | Guest/distribution, systemd and at versions, manager scope, non-root identity confirmation (redacted) |
| Admission | Approved environment, snapshot, tool/daemon availability, safety class, resource budget |
| Prediction | Nominal due time/zone, intended unit/job ID, output and stop condition |
| Configuration | Reviewed candidate contents and validation result, or simulated config marked I/S |
| Observation | Actual query status, trigger, process result, fresh output and timestamps (E only if observed) |
| Independent oracle | Marker absence before run, correct contents, ownership/mode, status/log correlation |
| Negative test | Expected failure or cancellation and actual outcome; no fabricated evidence |
| Cleanup | No future owned schedule, no pending job, no active target, removal of owned artifacts only |
| Gap and remediation | Unavailable evidence (P), discrepancy and next safe revision task |

Suggested nonnumeric mastery gate (lesson-level, not a replacement for module assessment): explain architecture and time models without notes; correctly calculate and validate expressions; distinguish a trigger from correct output; complete safe live timer activation and cleanup in an admitted guest; complete one-time job dispatch and cancellation where available; diagnose a failed workload with evidence; defend scheduler choice and constraints; demonstrate independent variation. A safety violation, unexplained mismatch or missing required practical evidence prevents that competency from being marked demonstrated. Repeat only the missing skill in a safe environment. Reading this lesson, a successful parser result or a direct shell test is not mastery of a live scheduler. If the optional `at` utility is missing, mark the specific at competency P rather than fail the conceptual study.

## 14. Consolidation and curriculum handoff

Remember: time policy belongs to the scheduler, execution belongs to the service/process, and correctness belongs to independent verification. A calendar timer expresses a date/time; a monotonic timer expresses time relative to an event. A user timer requires its user manager; enabling and starting are different. Persistence catches up calendar triggers rather than restoring every job result. A queued `at` job must be identified, verified and cancelled separately from any running process.

Next, study [system time, timedatectl and chrony](33-system-time-timedatectl-and-chrony-awareness.md) to understand clock accuracy, zones and synchronization more deeply. Then integrate the schedule and evidence contract in [Lab 07 — scheduled job with cron or systemd timer](../Labs/07-scheduled-job-with-cron-or-systemd-timer.md). Later [resource limits](../SC08-Resource-Limits-Kernel-Parameters-and-Isolation/35-ulimit-prlimit-and-resource-limits.md), [secret hygiene](../SC09-System-Security-Secrets-and-Mandatory-Access-Control/37-ssh-key-file-permissions-and-local-secrets-hygiene.md) and [backup and restore](../SC10-Backups-Synchronization-and-Restore/38-backup-copy-rotation-restore-and-verification.md) extend operational safeguards; they do not require changing those policies in this lesson. The subsequent Linux data processing and performance modules will reuse the scheduling and evidence model without duplicating it.
