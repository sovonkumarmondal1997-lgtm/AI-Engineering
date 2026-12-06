# 31 — Cron, crontab and scheduling syntax

| Curriculum identity | Value |
|---|---|
| Discipline | `01-Computer Fundamentals/` |
| Stage | `02-Linux_Fundamentals/` |
| Module | `02-Linux-Filesystem-and-System-Administration/` |
| Subcategory | `SC07-Scheduled-Jobs-Time-and-Host-Configuration/` |
| Scheduled file | 33 of 70 (lesson number 31) |
| Learning scope | Foundational to advanced local scheduling judgment |
| Suggested study effort | 2–3 active hours, plus environment setup/remediation (not a mandatory duration) |

## 1. Purpose and learning outcomes

Imagine that a data engineer needs to generate a small dataset inventory at 02:15 every morning. Running a command manually each morning is repetitive and unreliable. A scheduler remembers when the command should be launched, so the engineer can focus on whether it produces a valid inventory. Cron is a common Linux mechanism for this type of recurring local task.

By the end of this lesson, you should be able to:

- Explain how a cron daemon uses a crontab to launch a process under an account.
- Interpret and construct five-field schedules, including ranges, lists, steps and day-field interactions.
- Distinguish user crontabs from system-level configuration and identify execution identity.
- Predict the consequences of a minimal execution environment, absolute paths, working directory, shell parsing, time zones and clock changes.
- Configure one authorized, bounded job in a disposable VM, collect evidence of its execution and restore the original scheduler state.
- Diagnose missing, duplicated, failed or overlapping executions using evidence, not assumptions.
- Select cron for suitable local tasks and recognize when a different scheduling mechanism is necessary.

**Boundary:** this lesson covers local recurring cron jobs, not CPU scheduling, distributed job orchestration, production workflow engines or Kubernetes CronJobs. Systemd timers and one-time `at` jobs belong to the next lesson; clock management belongs to lesson 33.

### Prerequisites and revision checkpoints

| Reuse | Check yourself before live work |
|---|---|
| Stage 0 OS and process foundations | Explain program, process, parent process and exit status. |
| Module 01 Bash, streams, quoting, PATH, dates and scripts | Explain `"$HOME"`, `2>&1`, `$?`, absolute paths and noninteractive shells. |
| [Users and identity](../SC02-Users-Groups-Permissions-and-Privilege-Management/04-users-groups-uids-gids-and-id-groups-getent.md), [permissions](../SC02-Users-Groups-Permissions-and-Privilege-Management/06-ownership-chown-chgrp-and-permissions-chmod.md), [umask](../SC02-Users-Groups-Permissions-and-Privilege-Management/07-symbolic-and-octal-permissions-and-umask.md), [least privilege](../SC02-Users-Groups-Permissions-and-Privilege-Management/10-sudo-su-least-privilege-and-safe-visudo-concepts.md) | Explain whose permissions a process uses, and how to create a private file. |
| [Services](../SC06-Systemd-Services-and-Logging/27-systemd-service-units-and-systemctl-status-start-stop.md), [journal](../SC06-Systemd-Services-and-Logging/29-journalctl-filtering-boot-unit-time-and-priority.md), [retention](../SC06-Systemd-Services-and-Logging/30-var-log-logs-logrotate-and-retention.md) | Distinguish a running daemon from a successful application result; retrieve bounded logs. |
| Stage 1 overview and safe-command policy | Identify host vs guest, verify recovery access, and explain when to stop. |

If you cannot explain a checkpoint, revise its prerequisite before scheduling anything. Study theory, predict schedules, inspect local documentation, execute guided activities, then attempt the independent tasks without a supplied solution.

## 2. Mental model: scheduling is not execution success

A **job** is a command or script representing a unit of work. A **schedule** specifies the intended times to launch it. **Cron** is the recurring scheduling mechanism; `cron` or `crond` commonly names its background daemon. A **crontab** (cron table) is a configuration containing schedules and commands; `crontab` is also the utility used to manage a user's table.

```text
Administrator or normal user (authorized)
         |
         | crontab utility / approved system configuration
         v
  Schedule configuration  ---> cron daemon loads rules
                                      |
                              calendar-time match
                                      |
                              launch under job account
                                      v
                            noninteractive shell
                                      |
                              command / script
                              /              \
                     exit status         output / effects
                              \              /
                           independent verification
```

The daemon usually starts through the operating system's service manager, stays available in the background, and evaluates the calendar at minute resolution. Traditional implementations load user and system tables and detect changes using file metadata or mechanisms such as inotify. The daemon determines whether a rule matches the current minute, then launches a child execution context under the designated user's credentials, typically invoking a shell to interpret the command. Account policy, PAM and security controls may affect launch. The kernel still schedules the actual processes and enforces permissions; cron does not allocate CPU time or reserve resources.

Three separate questions must be answered:

1. Is the schedule installed and correct?
2. Did the scheduler actually dispatch the job at the intended time?
3. Did the job finish and produce the required result?

A listed crontab answers only the first question. A service log showing launch does not prove a successful dataset, backup or model artifact. A process exit code helps, but output correctness requires independent checks.

### Why use recurring jobs?

| Mechanism | Suitable example | Important limit |
|---|---|---|
| Manual command | One-off experiment | Depends on human intervention. |
| Cron | Daily small local inventory | Normally depends on machine and daemon availability. |
| Systemd timer | Host-managed task needing service lifecycle integration | Requires compatible systemd environment. |
| `at` | A single future execution | Needs compatible queue daemon. |
| Distributed workflow orchestrator | Multi-stage, multi-host data pipeline | Outside this lesson; dependencies, retries and state need separate engineering. |

## 3. Where scheduling rules live and who runs them

| Location or interface | Format and execution identity | Safety boundary |
|---|---|---|
| `crontab -e` / `crontab -l` | Per-user table; five calendar fields then command; jobs run as owner | Use only dedicated guest account for this exercise. |
| `/etc/crontab` | Common system table; five fields, username, command | Administrator-owned; observational only here. |
| `/etc/cron.d/` | Common system drop-in files with username field | Ownership, naming and mode rules vary; no edits here. |
| `/etc/cron.hourly/`, `/etc/cron.daily/`, `/etc/cron.weekly/`, `/etc/cron.monthly/` | Common periodic script directories invoked by distribution configuration, sometimes anacron or timers | Not universally present; names and actual execution time depend on distribution. |
| `/var/spool/cron/crontabs/` or `/var/spool/cron/` | Implementation-dependent user table storage | Do not edit or copy private spool files directly. |
| `/etc/cron.allow`, `/etc/cron.deny` | May control who can use crontab; local PAM/policy can also apply | Do not edit or bypass. Existing job execution restrictions differ by implementation. |

Illustrative user table (not installed):

```cron
15 2 * * * /home/labuser/admin-lab/task.sh
```

Illustrative system table (not installed):

```cron
15 2 * * * labuser /home/labuser/admin-lab/task.sh
```

Both intend a launch at 02:15 daily, but the second explicitly selects `labuser`. Placing the system form in a user table would make `labuser` part of the shell command, not an identity field. Placing the user form in the system file would omit the required user field. Never use root merely because a job fails with ordinary permissions.

### `crontab` command reference

| Command | Purpose | Class / interpretation |
|---|---|---|
| `crontab -l` | List own current table | R; output may contain private commands. Nonzero can mean absent table or another error. |
| `crontab -e` | Edit own current table with configured editor | V; editor exit may install changes. Review diff and keep backup. |
| `crontab FILE` | Install candidate as entire own table | V; replaces previous table, not an append operation. Use reviewed file only. |
| `crontab -r` | Remove entire own table | V, high caution; only for dedicated lab rollback when baseline was explicitly confirmed absent. |
| `crontab -i -r` | Interactive removal where supported | V; prompts before removing whole table; still not a normal way to delete one entry. |
| `crontab -u USER ...` | Select another account on implementations supporting it | Privileged/authorized administration; syntax awareness only. |
| `crontab -T FILE` | Syntax check on Cronie versions that support it | R; not portable; not proof of executable success. |

Success of `crontab FILE` means installation succeeded, not that the next run succeeded. On failure read diagnostics and compare installed state to baseline. `man 1 crontab`, `man 5 crontab`, `man 8 cron` or `man 8 crond` distinguish command, file format and daemon. Use local docs for options and exit codes; do not assume GNU-style `--version` or `--help` exists.

## 4. Decode the five time fields

```text
 minute  hour  day-of-month  month  day-of-week   command
   |       |        |          |         |          |
   15      2        *          *         *      /path/to/task
```

| Field | Range (common Linux cron) | Meaning |
|---|---|---|
| Minute | 0–59 | Minute within the hour |
| Hour | 0–23 | Hour in 24-hour time |
| Day of month | 1–31 | Calendar date within month |
| Month | 1–12 | January through December |
| Day of week | 0–7 | 0 and commonly 7 = Sunday; 1 = Monday through 6 = Saturday |

Three-letter names such as `MON` or `JAN` are supported by many Linux implementations. Combinations of named ranges/lists differ; numeric fields are a safer baseline. There is no seconds or year field in the conventional five-field user format. A Quartz or other application cron expression is not automatically Linux-compatible.

### 4.1 Wildcards, lists, ranges and steps

| Expression in a field | Expansion | Meaning |
|---|---|---|
| `*` (minute) | 0 through 59 | Every allowed value |
| `5,20,45` (minute) | 5, 20, 45 | Selected values |
| `9-12` (hour) | 9, 10, 11, 12 | Inclusive range |
| `*/15` (minute) | 0, 15, 30, 45 | Step through entire field |
| `10-30/10` (minute) | 10, 20, 30 | Step anchored to lower bound |
| `1-5` (weekday) | Monday through Friday | Weekdays |

Steps and mixed range/list syntax are common Linux extensions, not guaranteed across all cron implementations. Do not add spaces inside a field. `24` is invalid as an hour; use `0` at midnight. `*/0` is invalid; use a positive step supported by the local parser.

### 4.2 Worked schedules (paper examples only)

Each expression below needs a command to become an actual entry. Do not install these schedules as part of the exercise.

| Expression | Intended matching times |
|---|---|
| `* * * * *` | Every minute while scheduling conditions are satisfied |
| `15 2 * * *` | Every day at 02:15 |
| `0 9 * * 1-5` | 09:00 Monday through Friday |
| `30 8,17 * * *` | 08:30 and 17:30 daily |
| `0 0 1 * *` | Midnight on the first of each month |
| `0 0 29 2 *` | Midnight on February 29 in leap years |
| `*/15 9-11 * * 1-5` | At 00, 15, 30, 45 minutes of hours 9, 10, 11 on weekdays |
| `10-30/10 8,17 * * *` | At 08:10, 08:20, 08:30, 17:10, 17:20, 17:30 daily |
| `0 0 31 * *` | Midnight on the 31st in months that have that date; not the last day of every month |

Worked example A — count potential launches for `*/15 9-11 * * 1-5`:

1. Minutes: 0, 15, 30, 45 → four per hour.
2. Hours: 9, 10, 11 → three hours.
3. Four × three = 12 on each weekday.
4. Five weekdays × 12 = 60 per complete ordinary week, assuming no outage, clock adjustment, skipped/failed launch or implementation-specific behavior.
5. The last match is 11:45, not 12:00.

Worked example B — `*/35 * * * *` is **not** a constant 35-minute interval. Minute field matches 00 and 35; at 10:00, 10:35, 11:00, 11:35 the gaps are 35, 25, 35 minutes. This is a field-based rule, not elapsed-time arithmetic. Similarly, `*/2` in the day-of-month field starts at 1 and selects odd dates; it does not guarantee a two-day interval across month boundaries.

Worked example C — `0 */6 * * *` has four daily calendar matches, 00:00, 06:00, 12:00 and 18:00. A host outage at 06:00 may mean that match never runs. A later boot does not generally replay all missed regular cron events.

### 4.3 Day-of-month and day-of-week interaction

For common Vixie-derived cron, minute, hour and month must match. For ordinary expressions in which both day fields are explicitly restricted (e.g. `1` and `1`), either day condition may satisfy the rule. If one day field is `*`, the other restricted field controls the day. A useful mental model for these ordinary forms:

```text
minute AND hour AND month
           AND
    day condition:
      both unrestricted -> any valid calendar day
      only DOM restricted -> DOM match
      only DOW restricted -> DOW match
      both restricted -> DOM match OR DOW match
```

`0 9 1 * 1` means 09:00 on every first of the month OR every Monday, not just a first-of-month Monday. If the first is Monday, the single entry has one match at 09:00, not two. In a hypothetical 30-day month beginning on Monday, Mondays occur on dates 1, 8, 15, 22, 29; the first is already included, giving five matching dates. If the first is Tuesday with Mondays on 7, 14, 21, 28, it gives five dates including the first.

To express “first Monday” under this behavior, schedule Mondays and use a reviewed script to proceed only when the day-of-month is 1–7, in the same intended schedule time zone. Do not use `0 9 1-7 * 1` for that intersection. Some parsers classify step expressions that begin with `*` specially; avoid reasoning about unusual day-field combinations without checking the exact implementation. Other scheduling products can use different day-field semantics.

### 4.4 Special forms and parsing rules

Many Vixie-derived implementations recognize `@reboot`, `@daily`, `@midnight`, `@hourly`, `@weekly`, `@monthly`, `@yearly` or `@annually`. Verify support and mapping locally. `@reboot` refers to daemon startup semantics, not application readiness or an exactly-once machine boot guarantee. Do not install it for this lab. Extensions such as Cronie's random-delay options are not portable; advanced dependency/retry handling is deferred.

A crontab may contain blank lines, full-line comments starting with `#`, environment assignments and job lines. Keep comments on their own lines; inline comments are not portable crontab comments. Ensure a final newline and Unix line endings. Environment assignments are not general shell scripts; variable expansion in assignment values is implementation-dependent, so use literal values such as `PATH=/usr/bin:/bin`.

In traditional Debian cron and Cronie, an unescaped `%` in the command is processed by cron before the shell sees it: the first separates the command from input, and following percent signs become newline characters in the input. Shell quotes alone do not suppress this parsing. For example, an inline `date +%F` can break. Use a properly escaped percent where documented, or put date formatting inside a separately invoked script. The latter is easier to read and test. The lab uses no percent characters in the actual cron command.

## 5. The cron execution environment

Interactive terminals often source shell configuration, set a large PATH, activate Python virtual environments, and begin in a project directory. Cron typically starts a noninteractive shell with a smaller or different environment; aliases, terminal input, activated environments and desktop sessions should not be assumed. Standard defaults in many implementations include `SHELL=/bin/sh`, `HOME` and login identity derived from the account. `LOGNAME` may not be overridable. PAM and distribution configuration can supply additional values. Do not rely on exact PATH or working directory even when an implementation normally starts in the user's home.

| Concern | Fragile approach | Reliable approach |
|---|---|---|
| Executable resolution | Assume terminal's PATH | Verify installed executable path; set a known literal PATH. |
| Working directory | Relative `data/input.csv` without explicit `cd` | Enter intended directory and stop if `cd` fails; quote paths. |
| Shell dialect | Bash-only syntax interpreted by `/bin/sh` | Use POSIX shell syntax or explicit verified Bash interpreter. |
| Identity | Assume administrator privileges | Verify actual UID, directory traversal and file access. |
| Python or ML environment | Assume virtualenv is activated | Use the intended environment's interpreter by absolute path, with required config; actual Python work belongs later. |
| User interaction | Password prompt or interactive menu | Noninteractive authorized task, no sudo prompts. |
| Locale/time | Assume terminal settings | Explicit stable locale where needed, log UTC and document schedule zone. |
| Credentials | Put token in schedule or arguments | No secrets in lab; production uses approved scoped secret mechanism. |

Illustrative environment header:

```cron
SHELL=/bin/sh
PATH=/usr/bin:/bin
MAILTO=""
```

`MAILTO=""` disables cron output mail where supported; use deliberate local output capture instead. Never add this globally to an existing table without considering all jobs. Cron output mail is not an assured alert channel; a mail transport may not be installed. Environment settings apply according to local table parsing. Do not copy your full environment into a job or diagnostic report.

## 6. Time zones, clocks and daylight saving

Cron's normal schedule is interpreted using the daemon's applicable calendar time zone. The timestamp generated by a script is a separate concern: a script can print UTC while being triggered in local time. Some implementations (notably Cronie) support `CRON_TZ` to choose a table's schedule zone; `TZ` passed to a process may affect its displayed time without changing the daemon's schedule. Debian's traditional cron schedules in the daemon's zone; verify the actual installed variant before relying on any per-table zone.

Worked conversion: if the scheduler uses UTC, a daily 02:15 UTC launch corresponds to 07:45 in Asia/Kolkata (UTC+05:30). If the requirement is 02:15 Asia/Kolkata, that corresponds to 20:45 UTC on the previous calendar date. Thus a daily UTC rule is `45 20 * * *`, but for a weekday-specific local requirement the weekday also shifts: Monday 02:15 in Kolkata is Sunday 20:45 UTC. Do not change the system time zone to perform the exercise.

Daylight saving transitions can skip or repeat local wall-clock times. For example, a clock jumping from 01:59 to 03:00 has no 02:15 that day. A backward shift may repeat 01:30. Exact behavior depends on the daemon: Debian traditional cron documents special compensation for small clock changes for fixed-time jobs, with different behavior for wildcard schedules. Cronie documentation also describes special handling for small changes in its daemon manual while its format manual warns about nonexistent and repeated matching times. Check the installed daemon, version, expression type and applicable zone; never infer a universal guarantee from the expression alone. Large clock corrections, system suspension and outages add other uncertainties. Prefer explicit schedule-zone requirements, idempotent work and recorded UTC timestamps when correctness matters.

This is calendar scheduling, not a monotonic elapsed-time timer. Lesson 33 covers time synchronization; clock changes are prohibited in this lab.

## 7. Reliability: overlap, failure, missed runs and cost

Cron usually attempts to launch each matching entry independently; it does not inherently wait for the previous instance. If a data inventory takes 90 seconds but is scheduled every minute, overlapping work can occur at minute 1 while the first is still running.

```text
Time (seconds)  0           60          120         180
Job A           [=================]  ends at 90
Job B                       [=================] ends at 150
Job C                                   [=================]
                         overlap -> duplicated resource use
```

For 90-second work every 60 seconds, average required concurrent execution under ideal constant arrivals is 90/60 = 1.5; maximum simultaneous jobs is two under that simplified example. If each requests 500 MiB, overlap can require approximately 1,000 MiB for the two jobs, excluding other overhead. Real runtimes vary; queues, hangs and contention change the estimate.

**Design controls:**

- **Bound execution:** GNU `timeout -k 2s 10s command` requests termination after ten seconds and sends a kill signal two seconds later if needed. It is not a complete process-tree/resource sandbox or a guarantee that every I/O operation is interruptible.
- **Prevent concurrent work:** `flock -n` attempts a nonblocking advisory lock on a shared local lock file; `-E 75` assigns 75 to lock contention. All participating writers must cooperate on the same lock inode. Do not unlink or replace the lock while a worker might hold it. Some network filesystems have different lock support; use native local storage here.
- **Make retries safe:** idempotency means repeating the same logical operation does not duplicate its intended effect. Use a completion record keyed by the intended job period in production; the tiny lab uses a single marker for a single experiment. A lock does not alone guarantee exactly-once delivery or successful work.
- **Observe failures:** record timestamps, expected output, status and a bounded error log. `0` commonly means success for the command, not proof of correct output. Nonzero has command-specific meaning. GNU timeout commonly reports 124 for timeout, 125 for wrapper failure, 126/127 for invocation/not-found problems, and 137 when killed with SIGKILL. Do not interpret 75 globally; here it is assigned to lock contention (or another lock error if diagnostics establish it).
- **Plan missed executions:** cron generally has no durable backlog for regular missed occurrences. If recovery/catch-up matters, maintain appropriate job state or choose a scheduler designed for it. The next lesson introduces timer persistence and one-time queues.
- **Limit resource cost:** define maximum runtime, frequency, logs and storage, and avoid expensive retraining or cloud calls in frequent jobs. Stagger independent jobs where appropriate; do not hide failures by redirecting everything to `/dev/null`.

## 8. Guided practical — one bounded cron execution

### 8.1 Admission and tool inventory

**R** = read-only; **F** = own private fixture modification; **V** = authorized guest scheduler change. All V steps require a disposable Linux VM (preferred supported Ubuntu/Debian-family guest, or compatible Fedora/RHEL guest), dedicated normal test account, snapshot, independently readable configuration backup where applicable, separate recovery console, no host shares, no production data, no real secrets, and explicit owner authorization. No paid service or GPU required. Never modify your primary OS scheduler, WSL configuration, root crontab, system cron files or critical daemon. If no admitted guest, perform paper activities and non-root private fixture tests only; live scheduler mastery remains pending.

In a normal guest shell, inspect locally (R):

```bash
id -u
id -un
cat /etc/os-release
ps -p 1 -o comm=
command -v crontab
command -v cron || command -v crond
command -v flock
command -v timeout
command -v date
```

Confirm the UID is not zero, the correct dedicated account, and trusted tools are present. If systemd is active and the distro's unit name is known, query the relevant service (R), not both blindly:

```bash
# Debian/Ubuntu typical unit
systemctl is-active cron.service
# Fedora/RHEL Cronie typical unit (alternative)
systemctl is-active crond.service
```

`active` is daemon state only. An inactive daemon, missing manager, denied scheduler access or missing utilities is a stop condition; ask the authorized lab owner to provision the guest using trusted packages (`cron` or `cronie` as appropriate, `util-linux`, GNU coreutils). Use lesson 24/25 package review and approval; do not install or start anything on your host. Check exact installed package/version through `dpkg-query` or `rpm -q` as appropriate and record local man pages. The selected lab assumes `/bin/sh`, `/usr/bin/timeout` and the listed utilities resolve in `/usr/bin:/bin`. If not, adapt only after checking trusted absolute paths and validating again. Use a private Linux-native home; confirm with `pwd -P` and `findmnt --target .` if available.

### 8.2 Create a private fixture (F)

Run in a dedicated Bash lab shell without automatic exit-on-error (`set -e`), after inspecting the actual directory. The examples explicitly capture expected nonzero statuses; use a separate lab shell, not your normal work session. Stop on any failure; do not reuse a pre-existing path. Use the exact directory name for all later steps. The test account must be controlled by you alone during the exercise.

```bash
test "$(id -u)" -ne 0 || exit 1
cd "$HOME" || exit 1
pwd -P
# Visually confirm authorized Linux-native home before continuing.
umask 077
LAB="$HOME/cron-lesson-31"
mkdir "$LAB" || exit 1
cd "$LAB" || exit 1
```

The script below creates one short completion marker under that directory. Before writing it, confirm that all paths are newly created regular files or absent and that no other user can modify the private fixture. It does not run a real data pipeline. `task.sh` uses `/bin/sh`, so no Bash-only syntax is needed; invocation through the interpreter does not require its executable bit. The lock file and marker are private. The temporary file and final marker are on the same local filesystem; rename avoids exposing a partially written marker during ordinary execution, but is not a crash-durability guarantee (lesson 18).

```sh
#!/bin/sh
# Save as task.sh in the newly created private lab directory.
PATH=/usr/bin:/bin
export PATH
umask 077
cd "$HOME/cron-lesson-31" || exit 20
exec 9>run.lock || exit 21
flock -n -E 75 9 || exit "$?"
# One completion per experiment, including repeated invocations.
if [ -f completed.txt ]; then
    exit 0
fi
stamp=$(date -u '+%Y-%m-%dT%H:%M:%SZ') || exit 22
uid=$(id -u) || exit 23
printf 'timestamp=%s uid=%s result=complete\n' "$stamp" "$uid" > completed.tmp || exit 24
mv -- completed.tmp completed.txt || exit 25
printf 'marker published\n'
```

Save the script using your editor. If you use the final `printf` status, note it is the script's exit status after publication; failure to report the marker does not undo the file creation. Verify both the marker and status. Temporary leftovers after a crash require inspection, not blind deletion. Do not run any unreviewed script merely because it is scheduled.

Explanation of the implementation:

| Line group | Why it matters |
|---|---|
| `PATH`, `umask`, `cd` | Predictable tools, private creation permissions and target directory. |
| `exec 9>run.lock` | Opens a dedicated lock file through descriptor 9. It remains the same inode across runs. |
| `flock -n -E 75 9` | Acquires the lock without waiting; another cooperating process causes immediate refusal. Descriptor closure releases the lock when no holder remains. |
| `if [ -f completed.txt ]` | Repeated runs after the marker exists are harmless no-ops for this single experiment. |
| `date -u`, `id -u` | Record UTC execution time and actual process identity. |
| `printf` then `mv` | Prepare a complete record before publishing. Explicit failures have distinct codes. |

### 8.3 Test the script independently before scheduling (F)

```bash
/bin/sh -n "$LAB/task.sh"
# Only continue if syntax check succeeds.
env -i HOME="$HOME" PATH=/usr/bin:/bin LOGNAME="$(id -un)" \
    /usr/bin/timeout -k 2s 10s /bin/sh "$LAB/task.sh"
rc=$?
printf 'exit=%s\n' "$rc"
cat "$LAB/completed.txt"
stat -c '%a %s %n' "$LAB/completed.txt"
```

`env -i` approximates a minimal environment; it does not reproduce actual cron/PAM identity setup, timezone selection or policy. Verify the first exit is 0, the marker is one short line with current UTC timestamp and correct UID, mode is normally 600 (subject to filesystem/default ACL), and no files outside the lab were intended to change. Illustrative output, not a recorded execution:

```text
marker published
exit=0
timestamp=2026-01-12T09:15:00Z uid=1001 result=complete
600 56 /home/labuser/cron-lesson-31/completed.txt
```

Byte count and UID are illustrative; verify actual content rather than matching those numbers. Repeat the same invocation; compare the marker before and after with `sha256sum` or `cmp` of a saved copy. It should be unchanged; no second completion. Preserve manual marker separately before live work:

```bash
# In the fresh fixture, confirm manual-completed.txt does not exist.
test ! -e "$LAB/manual-completed.txt" || exit 1
mv -- "$LAB/completed.txt" "$LAB/manual-completed.txt" || exit 1
```

Optional controlled negative test, before installing anything (F). In the same dedicated Bash shell, hold the lock in a subshell and run the task while holding it. The child should exit 75 without producing a marker. The subshell automatically closes its file descriptor on exit; do not remove the lock file.

```bash
(
  exec 8>"$LAB/run.lock" || exit 1
  flock -n 8 || exit 1
  /usr/bin/timeout -k 2s 10s /bin/sh "$LAB/task.sh"
  rc=$?
  printf 'contended exit=%s\n' "$rc"
  test "$rc" -eq 75 && test ! -e "$LAB/completed.txt"
)
```

If this fails, stop and investigate. Do not proceed to scheduler mutation. This proves one local cooperating lock behavior, not every application or filesystem.

### 8.4 Save and classify baseline before any scheduling change (R/F)

In the same dedicated account and fixture:

```bash
crontab -l > "$LAB/baseline.cron" 2> "$LAB/baseline.err"
rc=$?
printf 'listing exit=%s\n' "$rc"
cat "$LAB/baseline.err"
```

Do not interpret nonzero as automatic permission to overwrite. Confirm through local diagnostic, documentation and authorized administrator that it means **no crontab**, not permission denied, backend failure or another error. Record baseline state separately in evidence. If listing succeeds, inspect the complete baseline privately. This guided exercise permits only an absent or truly empty (zero-byte) dedicated user table. If any existing contents are present (including comments/settings), stop and provision a fresh dedicated account. Never overwrite or delete unrelated jobs, even in a guest. A zero-byte file produced by a failed redirection is not proof of an installed empty table. Record a verified independent backup and maintain recovery console/snapshot; no other person may edit the table concurrently. If backup, restore procedure or baseline classification is uncertain, stop.

### 8.5 Prepare, review and install one candidate (F then V)

Create the candidate in the private fixture. The following is a file, not a shell command. Use your editor; ensure the final newline and Unix line endings.

```cron
# CRON-LESSON-31-ONLY
SHELL=/bin/sh
PATH=/usr/bin:/bin
MAILTO=""
* * * * * /usr/bin/timeout -k 2s 10s /bin/sh "$HOME/cron-lesson-31/task.sh" > "$HOME/cron-lesson-31/latest.log" 2>&1; rc=$?; echo "exit=$rc" > "$HOME/cron-lesson-31/latest.status" || exit 1; exit "$rc"
```

Save as `candidate.cron`. Explain each field before continuing. `>` overwrites the small latest-run log, limiting accumulated data for this task; it is not general log rotation. `2>&1` sends stderr to the same file. The shell saves the timeout wrapper's status immediately and writes it to `latest.status`, then exits with that status. If writing the status file fails, the job reports failure. Repeated no-op invocations may overwrite latest evidence, so collect the first result promptly. No secret or percent character is embedded in the schedule command. A nonzero status alone does not prove the daemon will email or alert you. This wrapper records only the latest attempt; do not generalize it to a production audit log.

Review candidate contents, confirm exactly one job, compare with baseline, and manually evaluate the time fields. On Cronie, if installed documentation explicitly supports `-T`, use `crontab -T "$LAB/candidate.cron"` to check syntax; otherwise use manual review and the installer diagnostics. Never use an unknown validation option or a production table as a test. Confirm that `completed.txt`, `latest.log` and `latest.status` are absent before the scheduled run. Record installation start time using UTC. Reserve a maximum three-minute supervised observation window. Keep the cleanup section available before proceeding. If you must leave, rollback first.

**V — install only after admission and baseline checks:**

```bash
crontab "$LAB/candidate.cron"
rc=$?
printf 'install exit=%s\n' "$rc"
```

If installation reports failure, stop and inspect current table rather than retrying blindly. Confirm that no unintended change occurred and use the appropriate rollback if needed. After success:

```bash
crontab -l > "$LAB/installed.cron"
# Only compare after successful listing.
diff -u "$LAB/candidate.cron" "$LAB/installed.cron"
```

Some implementations add/omit header metadata; investigate any difference. Verify exact job line, expected assignments, no other jobs, and same account. Do not restart daemon just to load a table: supported traditional implementations generally detect table changes automatically. If there is no observed launch by the three-minute deadline, remove the test schedule and investigate using the table and logs. Do not extend the recurring job unattended.

### 8.6 Observe actual results (R)

At the next matching minute(s), check the private result. Do not manually invoke the script while awaiting cron, because that would contaminate the scheduler evidence.

```bash
date -u '+%Y-%m-%dT%H:%M:%SZ'
ls -l "$LAB"
# Read these only after they appear.
cat "$LAB/completed.txt"
cat "$LAB/latest.status"
cat "$LAB/latest.log"
```

A successful observation requires the installed rule, UTC time after installation and matching an eligible minute (allow scheduling/recording latency), expected account UID, exact result content, and status 0. A separate daemon dispatch record is useful where available: on the guest with authorized journal access use the relevant unit only, for example `journalctl -u cron.service --since '3 min ago' -n 20 --no-pager` or substitute `crond.service` for the verified alternative. Traditional cron messages may instead be in distribution-specific syslog or `/var/log/cron`. Lack of access or no entry in a selected log does not prove non-execution. Use a bounded, authorized view; no root log dumps. Record whether scheduler dispatch could be corroborated, and redact identities and private paths before sharing.

Expected evidence (I, not actual): marker created in the scheduled window, `exit=0`, `marker published` on first run or empty latest log on subsequent no-op. If no marker or incorrect content, do not mark success. A file alone does not prove timing or origin; compare before/after, manual marker, scheduler listing, status and authorized dispatch evidence. Preserve small copies of first observed files in new private evidence filenames before the next minute if feasible; never overwrite the originals. Then roll back promptly.

### 8.7 Remove only the test schedule and verify restoration (V)

For this guided lab, the verified baseline was either absent or installed empty. There should be no other jobs and no concurrent editor. Before changing, list current table and confirm the exact candidate is still the only configuration. If unrelated changes appear, stop, coordinate with the account owner and remove only the authorized lab entry/header settings without losing unrelated work; do not overwrite another writer's changes.

- **Baseline was installed empty:** restore the verified `baseline.cron` with `crontab "$LAB/baseline.cron"` if local implementation supports an empty installed table. Verify listing succeeds and matches baseline (consider only documented headers). If restoring empty is unsupported, use the authorized guest recovery procedure rather than claiming exact restoration.
- **Baseline was genuinely absent:** after re-confirming the lab-only table, remove the entire dedicated lab table with `crontab -r` (or documented interactive `crontab -i -r`). This is the exceptional case where whole-table removal is appropriate. Never use it for a shared/existing table. Verify `crontab -l` produces the locally documented no-table diagnostic, not an unrelated failure.

Capture each operation's exit status and actual resulting table state. If rollback fails, preserve evidence and use the authorized recovery console/snapshot; do not leave a recurring job active. Removing a schedule prevents new matching dispatches after the daemon reloads it; it does not necessarily stop an already launched job. Allow the bounded job to finish; verify the known lab process is gone through the dedicated account's process inventory and confirm no new dispatch/status modification over at least two subsequent minute boundaries after reload. If dispatch persists or process state is uncertain, escalate and use authorized guest recovery; do not kill unrelated processes. A two-minute observation is limited evidence, not proof of perpetual inactivity. Retain private evidence, remove only known owned fixture files after verifying no remaining process/schedule references them, then remove the empty directory with `rmdir`, or discard the disposable guest after evidence preservation. Keep lock inode until all holders are gone. Do not use recursive deletion or change the host.

## 9. Troubleshooting: a disciplined decision tree

```text
Job output absent or wrong
  |
  +-- Is expected schedule present under the correct account?
  |      no -> inspect candidate, install status, permission/policy
  |
  +-- Is the relevant daemon available and running?
  |      no -> escalate to authorized lab owner
  |
  +-- Was the expected minute eligible in the scheduler's zone?
  |      no -> correct rule/zone after review; do not change clock
  |
  +-- Is there evidence of dispatch?
  |      unknown -> inspect permitted logs and retention limits
  |
  +-- Did the command start and return its expected status?
  |      no -> verify shell, PATH, cwd, access, timeout and lock
  |
  +-- Does independent result match the required output?
         no -> investigate task logic, inputs and partial effects
         yes -> record evidence, then verify rollback
```

| Symptom | Plausible causes | Safe diagnostic / corrective reasoning |
|---|---|---|
| `crontab` not found | Missing package, different implementation | Check command inventory and local distro docs; provision approved guest, not host. |
| `no crontab` / denied | Absent table, allow/deny or PAM policy | Inspect exact diagnostic, distinguish cases, no policy bypass. |
| Bad minute / bad command | Out-of-range field, wrong table format, CRLF, missing newline | Count five fields; review candidate and local parser. |
| Works interactively, fails in cron | Different PATH, cwd, shell, account or locale | Reproduce with minimal env and explicit interpreter; check traversal and executable path. |
| `date` format fails inline | Percent preprocessing | Move formatting into reviewed script. |
| Job runs at wrong hour | Wrong zone, 24-hour confusion, DST/clock change | Compare UTC/local time and actual daemon configuration. |
| Unexpected extra runs | Day-field OR, duplicate entries, overlapping jobs | Expand calendar and inspect exact table; add controlled lock/idempotency. |
| Exit 75 in this lab | Lock contention or lock error | Read diagnostics and identify own holder; never delete active lock file. |
| Exit 124 or 137 | Timeout or kill signal | Inspect actual wrapper result, duration and workload; do not simply raise limits. |
| No log or mail | Output redirection, no mail transport, retention or permissions | Check private status and output independently; never expose credentials or global logs. |
| Marker exists but incorrect | Manual contamination, stale marker, script bug | Compare installation time, UID and input/output requirements; use fresh fixture. |
| Jobs still running after removal | Already launched process or stale configuration | Verify table and bounded process state, wait for documented limit, escalate if necessary. |

Illustrative incident: a task reports `python: not found` when launched by cron but succeeds in a terminal. A terminal may have activated an environment that adds a directory to PATH. Determine intended interpreter from the approved interactive environment, verify it exists and is executable by the job account, specify its absolute path, set working directory, test with minimal environment, then perform a reviewed scheduling change. Do not install arbitrary Python packages or grant root access as a workaround.

## 10. Industry applications and trade-offs

| Engineering domain | Appropriate local cron example | Independent success check |
|---|---|---|
| Software/backend | Small daily local report generation | Expected output, counts, status and timestamp |
| Data engineering | Inventory of a synthetic dataset or staging directory | Source count, schema/count checks at appropriate layer |
| DevOps/SRE/platform | Bounded local health snapshot, housekeeping | Compare actual artifact/metric to expectation and alert owner on failure |
| ML/MLOps | Validate expected checkpoint presence or generate manifest | File identity, checksum from trusted expectation and completion record |
| GenAI/AI infrastructure | Local API usage-report export from already available synthetic data | Correct aggregation and privacy; no live model/API calls in this lab |
| Cloud/distributed systems | Small per-host task with explicit ownership | Avoid duplicate across hosts; distributed coordination is separate |

Cron is lightweight and familiar but has limited workflow state, dependency management and missed-run handling. Use least privilege, explicit resource limits, reviewed schedules and observability. A nightly backup schedule alone is not disaster recovery; restore testing is required (lessons 38–39). A nightly model job alone is not an ML pipeline. High-cost GPU jobs, customer data processing, multi-host workflow dependencies, retries with backoff, centralized monitoring and secret distribution need later engineering designs. Do not infer that cron is obsolete or universally sufficient.

## 11. Compatibility and fallback learning

| Environment | What to do |
|---|---|
| Debian/Ubuntu traditional cron | Check `cron` package, unit, `crontab(5)` and `cron(8)`; schedule zone and DST rules are implementation-specific. |
| Fedora/RHEL Cronie | Check `cronie`, `crond.service`, `CRON_TZ`, optional parser test and local policy. |
| Native Linux primary workstation | Read-only authorized inventory; private non-root script tests only. No scheduler changes. |
| WSL 2 | Service availability depends on distro and WSL systemd configuration; do not change Windows or WSL settings; do not assume background jobs persist when instance stops. |
| Restricted container | May not have scheduler, init manager, mail or usable logs. Use isolated shell fixture; do not launch privileged daemon, attach host mounts or change host. |
| No live VM / missing tool | Work schedule examples and simulated evidence; record live install, dispatch, log corroboration and rollback as pending. |

Manual command references: `man 1 crontab`, `man 5 crontab`, `man 8 cron`/`man 8 crond`, `man 1 flock`, `man 1 timeout`, `man 1 date`, local package documentation and Stage 1 safety policy. They are functional references, not a substitute for actual execution evidence.

## 12. Independent practice (attempt before requesting feedback)

### Beginner — calendar interpretation

1. Explain cron, crontab, daemon, job and actual execution result in your own words.
2. Expand `5,35 6-8 * * 1-5`. List all match times on a Tuesday and count the matches in an ordinary five-day workweek.
3. Construct a rule for 18:45 on Saturday and Sunday; explain the timezone assumption.
4. Diagnose why a five-field schedule with an hour of 25 is invalid.

### Intermediate — reasoning and debugging

5. Predict consecutive matches of `*/40 * * * *` across two hours. Explain why gaps differ.
6. Explain the actual day logic of `0 10 15 * 3`. Design a safe method to require both the fifteenth and Wednesday without changing the original calendar semantics.
7. A script is scheduled in UTC but the stakeholder specifies a weekday schedule in Asia/Kolkata. Choose a time that crosses a UTC date boundary and calculate both clock time and weekday mapping.
8. Given synthetic diagnostics `exit=127`, `cron.service active`, no output marker, propose at least three checks in a safe order. Distinguish proof from hypothesis.
9. Explain why a log line showing dispatch, a nonzero status and a partial file can all be true simultaneously.

### Advanced within this lesson — independent practical challenge

10. In a newly admitted disposable guest account and fresh private fixture, design a one-minute bounded job that writes a single short synthetic inventory result (no actual datasets, credentials or network). Define a completion condition, runtime bound, non-overlap control, meaningful exit status and independent content check. Use the same baseline/rollback contract. Do not copy the guided script verbatim; explain your own implementation.
11. Demonstrate one safe failure (e.g. missing synthetic input) using manual minimal-environment invocation before scheduling; predict status and ensure no misleading completion marker. Correct it and retest. Never break a real service or change system time.
12. Write a short decision note: when would a calendar schedule be insufficient for an engineering task with missed-run recovery or dependency requirements? Identify the next lesson to consult.

No complete solutions are supplied to these independent tasks. Use local documentation and prerequisite lessons for remediation, then repeat with a new example without AI assistance.

## 13. Evidence, acceptance criteria and mastery gate

Use the following evidence record for each guided or independent activity. D = documented behavior; I = illustrative calculation/output; S = simulation; E = actually observed execution; P = pending live verification. Do not relabel simulated or predicted output as E.

| Evidence field | Your record |
|---|---|
| File, environment and version | |
| Account type and authorization (redacted) | |
| Host/guest boundary, safety class, recovery access | |
| Intended schedule, time zone and predicted next matches | |
| Baseline state, backup and candidate review | |
| Manual positive/negative test and actual status | |
| Installed rule and actual dispatch time/evidence | |
| Expected and observed marker content, status and permissions | |
| Overlap or duplicate test and independent comparator | |
| Discrepancy, diagnostic steps and corrective action | |
| Restored table, process state and post-removal observations | |
| Evidence class and pending items | |

Mandatory proposed lesson acceptance checks (not a numeric curriculum score):

- Explain the architecture and correctly construct/interpret new rules including wildcard/list/range/step and DOM/DOW logic.
- Identify correct execution identity, environment, schedule zone and implementation-specific limits.
- Demonstrate a bounded positive test and safe negative/overlap test with actual evidence.
- In an authorized guest, preserve the baseline, install only the intended test entry, verify dispatch/result separately and restore prior scheduler state. If independent dispatch logs are unavailable, record that limitation and use the remaining actual evidence; do not claim log corroboration.
- Protect account data, keep security controls intact, avoid uncontrolled writes and confirm no continuing test job.
- Explain why the observed evidence supports the result, what remains uncertain and when to escalate.

If only theory/simulation is possible, mark the associated live gate pending. Reading this lesson or seeing an example is not proof of skill. If a check fails, revisit sections 3–7 for conceptual errors, section 8 for safe procedure and section 9 for diagnosis, then repeat with a different synthetic case. Record mastery only after independent demonstration.

## 14. Recap and curriculum handoff

Cron evaluates calendar rules, not task correctness. A reliable local job needs explicit identity, environment, time zone, bounded execution, evidence and safe cancellation. Keep the table and the work separate; preserve configuration before changes and verify actual output and rollback afterward.

- Next lesson: [32 — systemd timers, at and time-based job management](32-systemd-timers-at-and-time-based-job-management.md).
- Subsequent clock lesson: [33 — system time, timedatectl and chrony](33-system-time-timedatectl-and-chrony-awareness.md).
- Integrated practice: [Lab 07 — scheduled job with cron or systemd timer](../Labs/07-scheduled-job-with-cron-or-systemd-timer.md).
- Reuse in later backup, data processing and operational projects; detailed distributed orchestration remains downstream.
