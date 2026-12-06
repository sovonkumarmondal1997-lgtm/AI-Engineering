# Lab 06 — systemd Service Status and Journal Investigation

**Parent discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `02-Linux-Filesystem-and-System-Administration/`  
**Path:** `Labs/06-systemd-service-status-and-journal-investigation.md`  
**Suggested duration:** 4–6 hours (including supervised guest work).  
**Scope:** SC06 application; read-only observation, offline rehearsal and an approved disposable guest's unprivileged user manager.

## 1. Mission, prerequisites and learning outcomes

You are responsible for a small synthetic data-processing job that emits a completion marker. Your assignment is to prove whether the service configuration is valid, whether the job actually completes, whether it emits the intended output, and whether an intentional failure can be diagnosed and corrected without compromising unrelated services or logs. You will also evaluate a file-log retention candidate without rotating any actual system log. In an AI engineering team, a batch preprocessing service may finish in seconds and disappear from the process list. An inactive unit does not necessarily indicate a failed job. Likewise, a green process status does not prove that a dataset was produced correctly. This lab turns those distinctions into evidence rather than assumptions.

### Associated lessons and prerequisite checkpoints

| Lesson | Reuse rather than re-teach |
|---|---|
| [27 — service units and status](../SC06-Systemd-Services-and-Logging/27-systemd-service-units-and-systemctl-status-start-stop.md) | Unit and service state, manager scope, start/stop semantics |
| [28 — enablement, restart and reload](../SC06-Systemd-Services-and-Logging/28-systemctl-enable-disable-restart-and-daemon-reload.md) | Persistence versus activation, configuration reload versus application reload |
| [29 — journal filtering](../SC06-Systemd-Services-and-Logging/29-journalctl-filtering-boot-unit-time-and-priority.md) | Unit, boot, timestamp, priority, bounded output |
| [30 — file logs and logrotate](../SC06-Systemd-Services-and-Logging/30-var-log-logs-logrotate-and-retention.md) | File-log rotation and retention versus journal storage |
| [47 — custom unit configuration](../SC06-Systemd-Services-and-Logging/47-custom-systemd-service-unit-configuration.md) | Candidate unit design, execution identity and configuration validation |
| [Lab 02](02-users-groups-permissions-and-acl-lab-in-disposable-vm.md), [Lab 04](04-archive-checksum-and-restore-verification.md) | Identity, safe workspaces, byte comparisons and evidence |
| [Lab 05](05-package-installation-and-repository-inspection.md) | Trusted guest preparation if tools are missing |
| [Labs README](README.md) | Mandatory common environment, safety and evidence requirements; read before formal execution |

You should already be able to use Bash variables, quoting, pipelines, command exit statuses and redirections; explain the difference between a PID and a user identity; create a private scratch directory; and interpret a simple INI-style unit. If you cannot predict which shell receives an exit status or explain why a user service is not a system service, revisit the relevant lessons before attempting guest operations. No networking, service exposure, GPU or database installation is needed.

After completion you must be able to: (1) identify manager scope and availability; (2) validate a candidate before loading it; (3) distinguish static validation, actual manager execution and functional acceptance; (4) use bounded journal filters and interpret missing evidence; (5) diagnose a deliberate nonzero oneshot and restore a known-good configuration; (6) distinguish `daemon-reload`, `reload`, `restart`, `start`, `stop`, and enablement; (7) preview a logrotate policy and independently prove debug mode did not rotate; (8) produce a reproducible evidence record with negative tests and verified cleanup; (9) independently adapt the design without unnecessary privileges.

## 2. Environment admission, resources and safety

Two routes are deliberately separate. Complete A–D and G in a private ordinary-user scratch environment; complete E–F in a **dedicated disposable Linux VM**, logged in as its designated ordinary laboratory user, with a working systemd user manager and access to the corresponding journal. A container, WSL environment, or restricted shell may support only the offline route. Do not try to make a container act as a complete guest by enabling privileged nesting, mounting host resources, starting a host manager, changing PAM or editing the journal configuration. If a tool or capability is unavailable, record the blocked check, use the supplied synthetic case, and retain the live gate as pending. Offline success does not substitute for live verification.

| Resource | Admission requirement |
|---|---|
| User | Non-root; dedicated guest account for live lifecycle operations, no sudo or privilege escalation in this lab |
| Guest | Instructor-approved disposable VM, known-good snapshot, verified recovery console, no important workloads, no host directory passthrough |
| Workspace | Local private scratch `/tmp/lab56.XXXXXXXX` created by `mktemp`; no shared or preexisting contents; no untrusted concurrent writers |
| Tools | Bash, coreutils (`id`, `mktemp`, `stat`, `cmp`, `sha256sum`, `wc`, `sort`, `timeout`, `date`, `cp`, `rm`, `rmdir`), `awk`, `grep`, `df`, `ps`, `sed`, `head`, `tr`, `cat`, `findmnt`, `systemctl`, `systemd-analyze`, `journalctl`, `logrotate` |
| Guest tools | Same plus `install`, `mkdir`, working user bus, systemd user journal visibility, known `/usr/bin/printf` and `/usr/bin/false`; mentor verifies unit lookup paths |
| Suggested budget | 16 MiB free scratch, at least 64 available inodes where finite/reportable; synthetic payload 3 KiB plus small configs, no large output; 15-second timeout for offline verify/debug queries, 5-second timeout for unit startup; no restart policy or timer |

The free-capacity checks below are admission screens, not quotas. Confirm the scratch parent is approved local storage (not an automount or a remote mount) and that tools are installed from trusted sources. Use an ordinary Bash session in the admitted environment. Run the fenced Bash blocks **in order in the same dedicated shell**, not as a root user, and stop after an unexpected nonzero status. The live procedure is separately labeled and must not be executed as part of an offline batch. `set -euo pipefail` in the dedicated offline shell catches many errors but is not a proof of correctness; conditionals explicitly capture expected failures. If a command exits the shell before cleanup, preserve the workspace path recorded in A and use the recovery instructions in G. Never run generic recursive deletion against a variable or change permissions outside the fixture. Use no real logs, service tokens, hostnames, customer identifiers or credentials in your evidence. The only live logs you may query are the named lab units. Do not query all system logs, restart journald, use journal vacuum, force rotation, modify `/etc/logrotate.conf`, `/etc/systemd`, vendor units, system targets, other user managers or real application services. Do not enable these candidates, change linger or introduce a repeating timer. Do not disable security controls to make a test pass.

### Evidence vocabulary

- **Observed:** command actually executed, its output and status captured in this environment.
- **Expected:** prediction made before running the operation. Never paste expected lines as observations.
- **Simulated:** supplied fabricated rows, used for reasoning and testing a filter; not actual journal entries.
- **Pending:** environment lacks a required capability; no invented success.

Use UTC for journal windows and record manager scope and boot identity in redacted form. Preserve errors as well as successful outputs. An exit status from `systemctl start` measures the job request and its completion semantics; the unit's `ExecMainStatus` describes the recorded process exit status. A journal line is evidence about a specific invocation, not proof that every downstream application action succeeded. Establish the exact marker and compare it against a separate expected value.

```text
candidate file -> offline parser / unit verifier
                        |
                  approved user manager (guest only)
                        |
             start job -> execution -> main exit status
                        |                   |
                stdout/stderr -> journal    | -> Result, state
                        |                   |
                    bounded query + independent expected marker
                                      |
                            accept / diagnose / recover

file-log fixture -> logrotate debug -> predicted rotation decision
                            | -> byte and inventory preservation checks
```

## 3. Activity A — environment and private workspace

Before executing, predict whether installed systemd utilities imply a live manager. They do not. Identify PID 1 and query the user-manager state; PID 1 alone does not establish that the user manager is reachable. An offline manager status or bus error must not be classified as a service failure. The command is deliberately read-only. Do not display unrelated journals to check access. The live route uses only the approved unit filters in E–F.

```bash
# A — ordinary user, dedicated Bash shell
set -euo pipefail
export LC_ALL=C TZ=UTC
umask 077
[[ $EUID -ne 0 ]] || { printf 'STOP: root prohibited\n' >&2; exit 64; }
for tool in id mktemp stat cmp sha256sum wc sort timeout date cp rm rmdir awk grep df ps sed head tr cat findmnt systemctl systemd-analyze journalctl logrotate; do
    command -v "$tool" >/dev/null || { printf 'BLOCKED: %s missing\n' "$tool" >&2; exit 64; }
done
[[ -x /usr/bin/printf && -x /usr/bin/false ]] || exit 64
avail=$(df -B1 --output=avail /tmp | awk 'NR==2 {print $1}')
inos=$(df --output=iavail /tmp | awk 'NR==2 {print $1}')
[[ $avail =~ ^[0-9]+$ && $inos =~ ^[0-9]+$ ]] || { printf 'STOP: capacity not established\n' >&2; exit 64; }
(( avail >= 16777216 && inos >= 64 )) || exit 64
lab=$(mktemp -d /tmp/lab56.XXXXXXXX)
[[ -d $lab && ! -L $lab && $(stat -c '%u:%a' -- "$lab") == "$EUID:700" ]] || exit 64
printf 'LAB=%s\n' "$lab"
id -u
ps -p 1 -o comm=
systemd-analyze --version | sed -n '1p'
logrotate --version | sed -n '1p'
if timeout 15s systemctl --user is-system-running >"$lab/manager.out" 2>&1; then manager_rc=0; else manager_rc=$?; fi
printf 'manager query status=%s\n' "$manager_rc"
# Inspect only this short state/error record; redact paths before submission.
head -c 512 "$lab/manager.out"; printf '\n'
```

Expected: nonzero UID, new mode-0700 directory, installed tool versions and a manager-state observation. `is-system-running` can return nonzero for degraded or other non-running states; record the output, not just status. Even if it says running, do not attempt live work here unless the VM admission has been independently confirmed. A timeout status is not a diagnosis. A shell PID 1 such as `supervisord` suggests container-style setup but does not prove what is installed on the host.

**Checkpoint:** record the path privately, the tool versions, the visible PID 1 and the actual status. Explain why `systemctl --user` queries your user manager and why omitting `--user` could query the wrong manager. If capacity is unknown, do not create more data. If a tool is missing, record the missing tool; don't install anything on the primary machine.

## 4. Activity B — unit candidates and direct command oracle

Build the roadmap's `lab-example.service` as an ordinary file. Add explicit journal output, no restart and a timeout; these are bounded lab constraints. No `[Install]` section is needed because the unit is started manually and must not be enabled. An additional `lab56-fail.service` prints a distinct failure marker, then deliberately runs `/usr/bin/false`. Multiple `ExecStart=` lines are valid for `Type=oneshot`; the second nonzero command makes this activation fail. A third candidate is intentionally invalid for offline validation only, referring to a nonexistent executable under our own empty fixture path. It must never be installed. A recovery candidate is preserved separately as an ordinary file; its marker is different from the failure marker.

```bash
# B — create only private candidate files; nothing is loaded
cat >"$lab/lab-example.service" <<'UNIT'
[Unit]
Description=Bounded Linux administration lab marker
[Service]
Type=oneshot
ExecStart=/usr/bin/printf "LAB_MARKER\n"
NoNewPrivileges=yes
TimeoutStartSec=5s
Restart=no
StandardOutput=journal
StandardError=journal
UNIT
cat >"$lab/lab56-fail.service" <<'UNIT'
[Unit]
Description=Bounded deliberate failure
[Service]
Type=oneshot
ExecStart=/usr/bin/printf "LAB56_FAIL\n"
ExecStart=/usr/bin/false
NoNewPrivileges=yes
TimeoutStartSec=5s
Restart=no
StandardOutput=journal
StandardError=journal
UNIT
cat >"$lab/lab56-recovered.service" <<'UNIT'
[Unit]
Description=Bounded corrected candidate
[Service]
Type=oneshot
ExecStart=/usr/bin/printf "LAB56_RECOVERED\n"
NoNewPrivileges=yes
TimeoutStartSec=5s
Restart=no
StandardOutput=journal
StandardError=journal
UNIT
printf '[Unit]\nDescription=Invalid offline candidate\n[Service]\nType=oneshot\nExecStart=%s/absent-executable\n' "$lab" >"$lab/lab56-invalid.service"
printf 'LAB_MARKER\n' >"$lab/expected.txt"
printf 'LAB56_RECOVERED\n' >"$lab/expected-recovered.txt"
/usr/bin/printf 'LAB_MARKER\n' >"$lab/direct.txt"
/usr/bin/printf 'LAB56_RECOVERED\n' >"$lab/direct-recovered.txt"
cmp -- "$lab/expected.txt" "$lab/direct.txt"
cmp -- "$lab/expected-recovered.txt" "$lab/direct-recovered.txt"
if /usr/bin/false; then false_rc=0; else false_rc=$?; fi
[[ $false_rc == 1 ]]
printf 'Direct marker bytes: '; wc -c <"$lab/direct.txt"
printf 'Direct false exit=%s\n' "$false_rc"
(cd "$lab" && sha256sum lab-example.service lab56-fail.service lab56-recovered.service lab56-invalid.service expected.txt expected-recovered.txt > candidates.sha256)
```

The direct execution uses the known literal commands, not `eval` or a parser that runs arbitrary `ExecStart=` lines. It proves only that the selected executables produce the intended local output/status. The candidate unit contains a systemd string escape for newline; it is not a shell command line. `ExecStart=` is interpreted by systemd according to its own quoting, escape and specifier rules; shell redirections and pipelines would require an explicit shell, which is unnecessary here. `NoNewPrivileges=yes` constrains gaining new privileges via exec, but is not complete sandboxing. User units normally execute as the manager's user; do not add `User=root` or grant capabilities. `TimeoutStartSec=5s` is a small startup deadline for this synthetic task, not a recommended limit for actual model loading. `Restart=no` prevents automatic retries. All candidate files are private due to umask. The known-good digests detect accidental changes relative to a local reference; they do not establish provenance if both references and candidates are compromised.

| Candidate | Static expectation | Runtime expectation in admitted guest |
|---|---|---|
| `lab-example.service` | Valid | Start success, marker, `Result=success`, main status 0; may be inactive/dead after exit |
| `lab56-fail.service` | Valid | Start job fails; marker preceding failing command, `Result=exit-code`, main status 1 |
| `lab56-recovered.service` | Valid | Corrected marker, main status 0 |
| `lab56-invalid.service` | Missing executable detected | Never loaded or started |

**Checkpoint:** Before moving on, explain why an intentionally failing service can still have a valid unit file. Explain why the direct marker is not a live unit result. Predict the length of `LAB_MARKER` with its newline (11 bytes).

## 5. Activity C — offline configuration verification

Use `systemd-analyze verify` on candidates outside unit directories. The intended live validation is `systemd-analyze --user verify FILE...`. Some restricted environments cannot initialize the user verification context. In that case use ordinary offline verification as a **limited syntax/executable/dependency check**, not as equivalent verification of the user manager's graph. `verify` may report errors from other units in its search path, so inspect actual diagnostics; success is not a guarantee of runtime behavior. Timeouts and unsupported flags are blocked, not successful negative tests.

```bash
# C — local validation, no unit installed or started
if timeout 15s systemd-analyze --user verify "$lab/lab-example.service" "$lab/lab56-fail.service" "$lab/lab56-recovered.service" >"$lab/verify-user.out" 2>&1; then
    verify_rc=0; verify_scope=user
else
    verify_rc=$?; verify_scope=offline-system
fi
printf 'User verification status=%s; selected scope=%s\n' "$verify_rc" "$verify_scope"
if [[ $verify_scope == user ]]; then
    verify=(systemd-analyze --user verify)
else
    verify=(systemd-analyze verify)
fi
if timeout 15s "${verify[@]}" "$lab/lab-example.service" "$lab/lab56-fail.service" "$lab/lab56-recovered.service" >"$lab/verify-good.out" 2>&1; then good_rc=0; else good_rc=$?; fi
if timeout 15s "${verify[@]}" "$lab/lab56-invalid.service" >"$lab/verify-bad.out" 2>&1; then bad_rc=0; else bad_rc=$?; fi
printf 'Good status=%s; missing executable status=%s\n' "$good_rc" "$bad_rc"
[[ $good_rc == 0 && $bad_rc != 0 && $bad_rc != 124 && $bad_rc != 125 && $bad_rc != 126 && $bad_rc != 127 && $bad_rc != 137 ]]
grep -F -- "$lab/absent-executable" "$lab/verify-bad.out"
(cd "$lab" && sha256sum -c candidates.sha256)
```

Expected: valid candidate verification status 0 in the selected verification context, nonzero for the missing executable, with a diagnostic naming the missing path. A user-context failure is a separate observation, even if offline verification passes. If either result differs, do not install the candidate; inspect the saved diagnostic, exact executable path and supported version. `verify` is not a full safety validator; it cannot prove intended identity, correct data, service readiness, successful dependency activation or application behavior. It may warn without returning a nonzero status depending on version and diagnostic class. The deliberately failing candidate must pass static checks because `false` exists; the invalid candidate must be caught because its program cannot be found. Do not repair by disabling failure checking. Record each result separately.

### Reading lifecycle evidence

| Command / field | Question answered | Common error |
|---|---|---|
| `systemctl --user cat UNIT` | What backing files and drop-ins exist? | Assuming on-disk content equals manager-loaded interpretation |
| `systemctl --user show UNIT -p LoadState -p FragmentPath` | What does the manager report it loaded? | Treating a file's existence as proof of manager access |
| `systemctl --user status UNIT --no-pager -n 5` | Human-oriented current state and recent logs | Treating nonzero for inactive as proof of unsuccessful past job |
| `systemctl --user show UNIT -p Result -p ExecMainCode -p ExecMainStatus` | Recorded service/process outcome | Confusing request exit with process exit, or stale result with current run |
| `systemctl --user is-enabled UNIT` | Unit-file enablement status | Treating enabled as currently running; manual-only unit may be static |
| `systemctl --user start UNIT` | Request activation | Assuming zero guarantees correct output |
| `systemctl --user stop UNIT` | Request deactivation | Assuming all unit history or journal records are deleted |
| `systemctl --user restart UNIT` | Stop/start or start if inactive | Assuming configuration file edits were loaded |
| `systemctl --user daemon-reload` | Reload manager's configuration | Confusing it with application reload or automatic restart |
| `systemctl --user reload UNIT` | Request application-specific reload if supported | Assuming all services implement it; our oneshots do not |

`enable` creates activation links according to installation instructions; `disable` removes such links. Neither necessarily starts or stops a service without `--now` or other actions. No enable/disable operations are needed for this lab. `RemainAfterExit=yes` can keep a completed oneshot logically active; this lab uses the default no so successful completion can return inactive. A unit can be unloaded by garbage collection, so capture the relevant properties promptly; a missing property/history is missing evidence, not evidence of success. Do not repeatedly start a unit just to recreate a lost observation.

## 6. Activity D — simulated journal investigation and file-log retention preview

### D1. Filter a fabricated event table

The table is a tiny TSV file, not a binary journal or output from journald. Its columns are event ID, symbolic boot, UTC timestamp, unit, numeric priority and marker. The priority values follow ordinary syslog ordering: 0 emergency, 1 alert, 2 critical, 3 error, 4 warning, 5 notice, 6 info, 7 debug. A single priority threshold such as `-p warning` in `journalctl` includes priorities 0–4. Use a fixed-width UTC timestamp for lexical comparison in this restricted fixture; do not generalize lexical comparisons to arbitrary time zones or formats. All records below are fictional, not real logs. Query B selects both warning and error for a single unit/boot/time interval. This illustrates why filtering by just one criterion can mix unrelated events. Use independently predicted IDs rather than checking only line counts.

```bash
# D1 — simulate service, boot, time and priority filtering
printf '%s\n' \
 $'e1\tB0\t2026-01-01T09:00:00Z\tlab-example.service\t6\tOLD_MARKER' \
 $'e2\tB1\t2026-01-02T09:00:00Z\tlab-example.service\t6\tLAB_MARKER' \
 $'e3\tB1\t2026-01-02T09:01:00Z\tlab56-fail.service\t6\tLAB56_FAIL' \
 $'e4\tB1\t2026-01-02T09:01:01Z\tlab56-fail.service\t3\texit-status-1' \
 $'e5\tB1\t2026-01-02T09:01:02Z\tother.service\t2\tunrelated' \
 $'e6\tB1\t2026-01-02T09:02:00Z\tlab56-fail.service\t4\treview-required' \
 $'e7\tB1\t2026-01-02T09:03:00Z\tlab56-fail.service\t6\tLAB56_RECOVERED' \
 $'e8\tB1\t2026-01-02T09:04:00Z\tlab56-fail.service\t7\tdebug-example' >"$lab/events.tsv"
filter_events() {
    [[ $# == 5 && $5 =~ ^[0-7]$ ]] || return 64
    awk -F '\t' -v boot="$1" -v unit="$2" -v lo="$3" -v hi="$4" -v max="$5" '
      NF != 6 || $5 !~ /^[0-7]$/ { bad=1; next }
      $2==boot && $4==unit && $3>=lo && $3<=hi && $5+0<=max+0 {print $1}
      END {if (bad) exit 2}
    ' "$lab/events.tsv"
}
lo=2026-01-02T09:00:00Z; hi=2026-01-02T09:04:00Z
filter_events B1 lab-example.service "$lo" "$hi" 7 >"$lab/query-a.txt"
filter_events B1 lab56-fail.service "$lo" "$hi" 4 >"$lab/query-b.txt"
filter_events B1 lab56-fail.service 2026-01-02T09:02:00Z 2026-01-02T09:03:00Z 7 >"$lab/query-c.txt"
filter_events B9 lab-example.service "$lo" "$hi" 7 >"$lab/query-empty.txt"
printf 'e2\n' >"$lab/expected-a.txt"
printf 'e4\ne6\n' >"$lab/expected-b.txt"
printf 'e6\ne7\n' >"$lab/expected-c.txt"
cmp -- "$lab/query-a.txt" "$lab/expected-a.txt"
cmp -- "$lab/query-b.txt" "$lab/expected-b.txt"
cmp -- "$lab/query-c.txt" "$lab/expected-c.txt"
[[ ! -s $lab/query-empty.txt ]]
if filter_events B1 lab56-fail.service "$lo" "$hi" 9; then filter_rc=0; else filter_rc=$?; fi
[[ $filter_rc == 64 ]]
printf 'Synthetic query IDs: A='; tr '\n' ' ' <"$lab/query-a.txt"; printf ' B='; tr '\n' ' ' <"$lab/query-b.txt"; printf ' C='; tr '\n' ' ' <"$lab/query-c.txt"; printf '\n'
```

The expected IDs are A=e2, B=e4/e6, C=e6/e7, and the fourth query has zero records with status 0. The last test rejects out-of-range priority 9. The function is deliberately a bounded exercise: it expects the supplied six-field, fixed-date format; it does not validate all possible dates or represent the journal's full matching semantics. If it detects malformed row shape or priority, discard any partially produced result and investigate. `awk`'s status 2 in this specific function is not a universal journalctl status. In real journals, manager-generated messages associated with a unit may also match unit filters, and a service's exit status is not automatically the log record's priority. A warning-priority query that returns nothing does not prove no failure occurred. For example, the `LAB56_FAIL` marker printed to stdout may be informational even though the process later exits nonzero. Use the full unit-scoped time window, then priority as an additional filter.

### D2. File log rotation preview

Journald retains its own journal files according to configuration. `logrotate` generally manages conventional files, not journal databases. We will use a private 3,072-byte synthetic file, a private candidate configuration and a private state file. The absolute log path is constructed from the `mktemp` directory. There are no include directives, scripts, `postrotate` hooks or real log paths. `size 1k` means rotation is considered based on size when logrotate runs; it is not a continuously enforced cap. `rotate 2` retains two old generations under normal successful rotation; it does not impose a total byte ceiling. `compress` is applied to rotated files when rotation actually occurs; debug mode does not compress. `missingok` and `notifempty` have the usual meaning of tolerating a missing log and skipping empty logs. They can conceal absence in an acceptance workflow unless you separately verify expected log existence.

```bash
# D2 — private logrotate debug only; no rotation or global state
for ((i=0; i<96; i++)); do printf '%031d\n' "$i"; done >"$lab/demo.log"
[[ $(stat -c %s -- "$lab/demo.log") == 3072 ]]
printf '%s {\n    size 1k\n    rotate 2\n    missingok\n    notifempty\n    compress\n}\n' "$lab/demo.log" >"$lab/rotate.conf"
printf '%s {\n    rotate nonsense\n}\n' "$lab/demo.log" >"$lab/rotate-bad.conf"
printf 'logrotate state -- version 2\n' >"$lab/rotate.state"
cp -- "$lab/rotate.state" "$lab/state-before.txt"
(cd "$lab" && sha256sum demo.log rotate.conf rotate-bad.conf rotate.state > rotate.sha256)
if timeout 15s logrotate -d -s "$lab/rotate.state" "$lab/rotate.conf" >"$lab/rotate-good.out" 2>&1; then rotate_rc=0; else rotate_rc=$?; fi
if timeout 15s logrotate -d -s "$lab/rotate.state" "$lab/rotate-bad.conf" >"$lab/rotate-bad.out" 2>&1; then rotate_bad_rc=0; else rotate_bad_rc=$?; fi
printf 'logrotate debug good=%s bad=%s\n' "$rotate_rc" "$rotate_bad_rc"
[[ $rotate_rc == 0 && $rotate_bad_rc != 0 && $rotate_bad_rc != 124 && $rotate_bad_rc != 125 && $rotate_bad_rc != 126 && $rotate_bad_rc != 127 && $rotate_bad_rc != 137 ]]
(cd "$lab" && sha256sum -c rotate.sha256)
cmp -- "$lab/rotate.state" "$lab/state-before.txt"
[[ ! -e $lab/demo.log.1 && ! -L $lab/demo.log.1 && ! -e $lab/demo.log.1.gz && ! -L $lab/demo.log.1.gz ]]
printf 'log bytes after debug=%s\n' "$(stat -c %s -- "$lab/demo.log")"
```

Review the two debug outputs locally. Expect the good configuration to report a rotation consideration (the synthetic log is larger than 1024 bytes), and the bad configuration to report a malformed rotation-count value. Exact diagnostic wording depends on version. Record whether the decision aligns with the size threshold. Both runs are debug-only: the original log, candidate and state file should match their digests, the state bytes remain unchanged, and no rotated generation should exist. The final cleanup inventory check in G will catch any unexpected additional file, not just `.1`. If the debug command is unavailable, no live rotation substitute is authorized; record the missing capability. Do not replace the debug flag with `-f` or remove it.

Illustrative capacity calculation: assume a file writes 200 KiB/hour, a rotation check occurs once each hour, the threshold is 1 MiB, two uncompressed old generations are retained, and no exceptional bursts, failure or compression. After five hours, 1000 KiB is below threshold; after six hours, 1200 KiB exceeds it. If each generation is approximately 1200 KiB and the current log has reached 1000 KiB before the next check, the three files total 3400 KiB (~3.32 MiB). This is an example of why `size 1M` with `rotate 2` is not a strict 3 MiB cap. In production, check cadence, growth, compression, state, reopen behavior and retention policies determine usage. Rotation is not archive backup; a deleted old generation is no longer available unless independently retained. Applications with open descriptors may need a documented reopen mechanism; do not send signals to unrelated processes or use `copytruncate` as a default fix (there can be a loss window between copy and truncate).

## 7. Activity E — supervised guest: inspect, load and start the successful unit

**Do not execute this activity in the offline-only environment.** Use the dedicated ordinary account in the authorized disposable VM. The mentor must have confirmed recovery access, snapshot coverage, user-manager availability, journal access, the precise unit search path and the absence of pre-existing units under the proposed names. Complete A–D in that guest first so the candidates and manifest belong to that guest's private workspace. Keep the offline workspace until F finishes. Use a separate interactive Bash shell without `errexit` for E–F so expected status failures can be recorded rather than silently ending the session. Transfer only the exact `lab` path from A into that shell, verify its ownership, mode, expected path format and candidate digests, and re-check non-root identity. Never source an unknown environment file. A failed admission check ends the live exercise. The following commands are intentionally provided as individually reviewed reference steps, not a single unattended administrative script.

### E1. Establish a baseline and confirm namespace of management

1. Record `id -u`, `ps -p 1 -o comm=`, `systemctl --version` and `systemctl --user is-system-running` with statuses. The mentor verifies that this is the designated guest account, not a host account, and that the manager is functioning. A degraded manager requires diagnosis and explicit review; do not proceed by ignoring failures.
2. Run `systemd-analyze --user unit-paths`. Review the actual lookup path with the mentor. Confirm that `${XDG_CONFIG_HOME:-$HOME/.config}/systemd/user` is the intended owned user configuration directory, is within the dedicated guest home and has no unexpected symbolic links or external mappings. If the environment differs, stop and have the mentor adapt the procedure. Record the directory metadata and relevant baseline. Do not create user-unit files in a shared, vendor, system or unrelated path.
3. Confirm **both** `lab-example.service` and `lab56-fail.service` are absent from the loaded manager, all relevant unit lookup paths (including drop-ins and aliases), and activation links. Inspect `systemctl --user list-unit-files lab-example.service lab56-fail.service --no-pager` and `systemctl --user show lab-example.service -p LoadState -p FragmentPath` (repeat for fail). Capture output/status. A `not-found` result can be expected for a genuinely absent name, but cannot distinguish a failed bus query or an inaccessible file on its own. Use a successful manager query plus independent path review; if any collision or uncertainty exists, stop and use a fresh approved guest. Do not overwrite someone else's unit or resolve a collision by deleting it.
4. Confirm the journal has appropriate access and storage for this guest user. The mentor may check whether the guest retains a user journal and confirm query support, without exposing unrelated contents. `journalctl --user --list-boots --no-pager` may report no user boots, especially if persistent user journals are unavailable; limit output to an approved guest with no sensitive data. In this case do not elevate privileges, change storage, or assume that the service never ran. Record missing evidence; the journal gate stays pending. No reboot is required to produce multiple historical boots: if only the current boot is available, use D for the older-boot exercise.
5. Record expected behavior, a rollback plan and approval for precisely two manual user services. Verify the candidate digests with `(cd "$lab" && sha256sum -c candidates.sha256)`. Re-run `systemd-analyze --user verify "$lab/lab-example.service" "$lab/lab56-fail.service" "$lab/lab56-recovered.service"`. Inspect warnings and status. Do not fall back to system-mode verification to authorize a live start. The invalid candidate is excluded.

### E2. Load one exact approved file

After the mentor confirms the path, assign `unitdir=${XDG_CONFIG_HOME:-$HOME/.config}/systemd/user` in the guest shell. Record the exact directory and ensure the approved dedicated account owns it. If it does not exist, the mentor may approve creating just that user directory with `mkdir -p -- "$unitdir"`; independently check parents, owner, mode and no symlink redirection. Preserve a record of directories created by this exercise so only empty newly created directories may later be removed. Do not chmod a pre-existing directory merely to make a test work.

The exact target `$unitdir/lab-example.service` must be absent (`test ! -e` and `test ! -L`), and the mentor must confirm no concurrent edits. Use `install -m 0600 -- "$lab/lab-example.service" "$unitdir/lab-example.service"` only after those conditions are met. `install` copies the candidate; it does not start the service. Immediately check `cmp -- "$lab/lab-example.service" "$unitdir/lab-example.service"` and `stat -c '%u %a %h' -- "$unitdir/lab-example.service"` (owner must equal your UID, 600 mode, one hard link). Verify the destination is a regular non-symlink file. A mismatched copy stops the experiment before manager reload. No force flag or automatic activation is necessary.

Run `systemctl --user daemon-reload`, review its status and diagnostics, and then use `systemctl --user cat lab-example.service --no-pager` and `systemctl --user show lab-example.service -p LoadState -p FragmentPath -p DropInPaths -p UnitFileState`. The manager must report the intended fragment and no unexpected drop-ins. The `cat` output alone is not enough because the disk may differ from the manager's loaded view. `daemon-reload` affects this dedicated user manager's unit configuration, not the system manager; this is why the guest must not contain other important services. It is not equivalent to a restart. If the manager reports something unexpected, remove only the verified lab-owned file with mentor approval and reload; use snapshot recovery if the correct baseline cannot be established.

### E3. Start once and verify three independent evidence classes

Record a UTC start boundary `start_utc=$(date -u '+%Y-%m-%d %H:%M:%S UTC')` and current guest boot identity (redact the identifier in submitted evidence). Start exactly the named unit once: `systemctl --user start lab-example.service`. Immediately record its status with `start_rc=$?` before running another command. `start_rc=0` is expected. Do not use `--no-block`, because this exercise relies on waiting for the oneshot activation job to complete. The 5-second service startup timeout is not a total wall-clock bound for all possible dependency jobs; in this isolated guest no extra dependencies are introduced. If the command stalls, use the recovery console and ask the mentor to inspect the specific job; do not start more requests, kill arbitrary processes or forcibly reboot.

Immediately query `systemctl --user show lab-example.service -p LoadState -p ActiveState -p SubState -p Result -p ExecMainCode -p ExecMainStatus -p InvocationID` and record actual values. Use `systemctl --user status lab-example.service --no-pager -n 5` for human-readable context, recording its exit separately. `inactive/dead` after a successful oneshot is normal, and `status` can be nonzero in that state. `Result=success`, main status 0 and the exact marker are the expected evidence. Garbage collection can remove historical state; if that occurs, report it rather than fabricating a property or automatically repeating starts. Use a fresh approved attempt only if needed and record it separately.

After the start request and state observations, record the end boundary `end_utc=$(date -u -d '+1 second' '+%Y-%m-%d %H:%M:%S UTC')`. The extra second avoids excluding subsecond records at the end of the last observed second; it uses GNU date. If the message is delayed, make at most one additional bounded query after a short mentor-approved observation interval and recalculate the end boundary explicitly. Do not begin a second activation until the preceding recorded window has ended. The following journal filters are scoped to the exact lab unit and boot. The start/end strings are variables from this run, not the dates from D.

```text
journalctl --user-unit=lab-example.service -b --since="$start_utc" --until="$end_utc" -n 20 --no-pager --utc -o short-iso
journalctl --user-unit=lab-example.service -b --since="$start_utc" --until="$end_utc" -n 20 --no-pager -o cat
journalctl --user-unit=lab-example.service -b --since="$start_utc" --until="$end_utc" -p warning -n 20 --no-pager --utc
```

These are actual command forms for the admitted guest; they are not fabricated outputs. Some installations provide `--user -u UNIT` as the equivalent user-unit selector. Consult local `journalctl --help` and verify semantics before adapting. If the query requires privileges you do not have, stop; do not use sudo to read system journals. `--since` and `--until` narrow time; `-b` restricts to current boot, `--user-unit` limits related messages to the selected user service, `-n 20` bounds output and `--no-pager` avoids a pager. A single priority `warning` includes more severe records. When a prior boot really exists and is accessible, use `-b -1` with the exact same unit, a relevant prior time window and bounded output; no records may be a valid outcome. `--list-boots` is a list of boots for available records, not proof of every boot since installation. Never reboot the guest just to create history for this exercise. Current boot IDs and timestamp window disambiguate repeated starts; if a valid invocation ID is available, it can further isolate application records using `_SYSTEMD_INVOCATION_ID=...` (manager messages may have different fields). Record the exact ID locally and redact it later. Time boundaries alone cannot prove invocation identity if multiple activations overlap. This lab avoids overlap.

For functional acceptance capture the successful `-o cat` query output into a new private evidence file (outside the A–D flat fixture, in a separate mentor-approved private evidence directory). Check command status **before** using its output. Find an exact literal line with `grep -Fx -- 'LAB_MARKER' FILE` where FILE is that actual saved evidence path; count matches separately and expect one marker from this single activation. For example, compare the selected marker line to the separately generated `expected.txt` using `cmp`. Do not assert success from a substring, from a manual `printf`, or from old output. If the marker is absent, check the query status, time window, current boot and invocation identity; distinguish unavailable journal from actual service malfunction. The independent byte expectation is generated before loading the unit in B. In a real service, replace the simple marker with a functional check against an independent contract: expected dataset row count and checksum, model artifact identity, application response schema, or checkpoint transaction record. Here the marker is the deliberately small functional output.

### E4. Stop and inspect enablement without changing it

`systemctl --user is-enabled lab-example.service` may report `static` because there is no installation section. Record actual output and status; static means not installable by ordinary enablement, not that manual start is impossible. Do not enable it. Ask the mentor to confirm the single oneshot finished, then run `systemctl --user stop lab-example.service`. Record status and query `ActiveState`, `SubState`, `MainPID` promptly. Expected: no running job or persistent daemon (inactive or unloaded, `MainPID=0` when the property is available). Since this is a short oneshot, the stop request may be a no-op on an already inactive unit. This verifies lifecycle handling, not a long-running daemon's graceful signal protocol. Do not confuse `stop` with deleting a unit file or clearing log history. No actual service reload operation is attempted because the unit has no reload implementation. Explain which of `reload`, `daemon-reload` and `restart` would apply to an edited unit versus an application configuration change. If a mentor wants a live restart demonstration, use the single recovery restart in F rather than adding repeated activations.

## 8. Activity F — deliberate failure, investigation, correction and guest cleanup

### F1. Load the separate failing candidate

Re-check the dedicated guest manager, absence of `lab56-fail.service` and its destination, no existing aliases/drop-ins, and the preserved candidate digest. Follow the same guarded procedure as E2 but copy `$lab/lab56-fail.service` to `$unitdir/lab56-fail.service`. Verify ownership, mode, regular-file identity and exact bytes; review the user-scope verification output before `daemon-reload`. Confirm the loaded fragment and no unexpected drop-ins. The good `lab-example.service` remains unchanged and must not be restarted during this failure test.

Record a new UTC boundary, then run `systemctl --user start lab56-fail.service` exactly once. Expect nonzero status because the second executable exits 1. Capture the status immediately, even if the command reports a failure message. Do not assume systemctl's nonzero value equals the child program's exit code. Query `Result`, `ExecMainCode`, `ExecMainStatus`, `ActiveState`, `SubState` and `InvocationID`; capture the current failure evidence before resetting it. Expected `Result=exit-code`, failed state and status 1 from `/usr/bin/false`. Confirm the process-exit nature using the actual diagnostic and fields rather than treating every status 1 as a configuration problem.

Use the same three bounded journal query forms as E3 with **only** `lab56-fail.service`, the failure run's UTC window and current boot. Check the journal result before matching the literal `LAB56_FAIL` marker. The first `ExecStart=` command printed the marker; the second failed. The marker appearing by itself is insufficient for functional acceptance: it is a failure marker, not a success marker. A priority-filtered journal may omit the stdout marker; check full unit-scoped records first. The recovery marker must not appear for the failed invocation. Save redacted evidence before stopping or resetting the unit. Do not run `reset-failed` first; it clears recorded failed state and start-rate counters but does not fix the underlying defect. Do not change `SuccessExitStatus`, prefix the failing executable with `-`, disable journaling, hide stderr, or configure automatic restart simply to make the state green. Those changes would obscure the deliberate failure contract.

### F2. Diagnose using a reproducible hypothesis

Fill out the following before editing:

| Evidence | Expected or observed? | Diagnostic interpretation |
|---|---|---|
| Candidate verifier success | Observed in this guest if executed | Executable exists and unit checks pass; runtime still can fail |
| Start job nonzero | Observed if executed | Activation failed; exact cause requires service evidence |
| `Result=exit-code`, main status 1 | Expected until collected | Consistent with `/usr/bin/false`; other nonzero commands can also fail |
| Failure marker | Expected until collected | First command executed; not proof of successful completion |
| Unchanged good unit | Must compare independently | Failure is confined to the separate named lab unit |
| Candidate digest and `cat` | Must compare | Confirms which approved configuration was tested |

Check the exact loaded unit and actual runtime evidence; inspect only the known candidates and relevant lab logs. The minimal correction is to substitute the already reviewed `lab56-recovered.service` content for the failing unit in this isolated exercise. Keep the original failing candidate in `$lab` and its digest, not an overwritten reference. The recovery candidate has one successful `ExecStart=`, the same bounded safety directives and the distinct marker. Do not copy the intentionally invalid candidate into any manager.

### F3. Apply and verify a controlled recovery

With approval, stop the failed named unit (`systemctl --user stop lab56-fail.service`) and verify no running main process or active job. Capture all necessary failure evidence first. Check that `$unitdir/lab56-fail.service` is still exactly the file created by this exercise, owned by your account with one hard link and no symlink. If any discrepancy exists, do not overwrite; use the recovery plan. Re-check the manifest and verify the corrected candidate under `--user`. Copy the reviewed recovered bytes into the same approved destination with `install -m 0600 -- "$lab/lab56-recovered.service" "$unitdir/lab56-fail.service"` (only after identity and approval checks). Compare installed bytes to the recovery reference and inspect mode. Run `systemctl --user daemon-reload` and confirm `cat`, `FragmentPath`, `DropInPaths` and no unexpected loaded configuration. If failed state remains or the manager reports a rate-limit condition, use `systemctl --user reset-failed lab56-fail.service` only after preserving evidence and explicitly confirming the exact failed unit; never issue an unqualified reset of all units. Reset is not itself recovery.

Wait until the preceding recorded query window has ended, then record a fresh UTC boundary. Request **one** `systemctl --user restart lab56-fail.service` (on an inactive unit, restart starts it); capture status, immediately read result and process fields, and query the distinct new journal window. Expect result success, main status 0 and one exact `LAB56_RECOVERED` marker, no `LAB56_FAIL` in that invocation. Compare the recovered marker to `expected-recovered.txt` from B. If the query includes messages from the previous failed run, narrow by invocation and boot rather than deleting history. If the marker or property is missing, classify as unresolved; don't manufacture a clean result. Confirm `cmp` still matches the good installed unit to `lab-example.service`. The failed artifact and its digest remain unchanged in the private workspace.

Acceptance is based on (1) correct configuration, (2) actual runtime result, (3) exact independently predicted functional output, (4) absence of unintended side effects on the protected lab baseline, and (5) preserved failure evidence. A single successful restart is not a guarantee of long-term availability. No live root unit, application reload, network service or automatic activation is required. This lab is intentionally a short batch-job lifecycle, not an uptime experiment.

### F4. Restore the guest baseline

Before cleanup, preserve redacted unit files, verify diagnostics, both run outcomes, relevant bounded journal excerpts, actual status fields, timestamps, observed/expected marker comparisons, and your approval record outside the disposable guest through the approved evidence channel. Do not include unrelated logs, boot IDs, private paths or user identifiers. Then, under supervision:

- Stop both exact lab user units one at a time; record each status and verify no active jobs or processes. If stop fails, do not delete the unit file while it might still be running; investigate and invoke the guest recovery plan.
- Verify neither unit was enabled and no new activation links or drop-ins were created. If any unexpected links exist, stop and have the mentor identify their owner. Do not run unqualified `disable`, `mask` or `reset-failed` operations.
- Verify the installed fragment paths and file identities are the two exact lab-owned regular files, with expected bytes (`lab-example` and recovered candidate). Only then remove those two explicit file paths. Do not remove user-unit directories recursively or delete any pre-existing file. If a newly created directory is empty and the baseline records it as absent, remove it with `rmdir` only after verifying emptiness.
- Run `systemctl --user daemon-reload` in the same guest manager. Query the two names and confirm no loaded active services and no configuration fragments or activation links remain. An absent unit may produce nonzero `status`; distinguish this expected state from a bus failure. Preserve logs; do not vacuum them. Reconcile changes with the baseline and document the fact that legitimate journal history remains until guest reset/retention.
- Complete G to remove the offline fixture in the guest. End the dedicated login; restore the original guest snapshot under mentor supervision when required. Verify boot, console access, expected account and original configuration state after restoration; a snapshot operation alone does not prove recovery. Never restore a host snapshot or a snapshot with uncovered mounted data. Keep the redacted evidence outside the guest before revert.

If anything differs from the approved baseline, hold acceptance and use the recovery console or guest snapshot. Do not escalate privileges or attempt generic production service repair. If no functional user manager or journal is available, the synthetic D investigation is the permitted fallback for learning, but E/F and their live acceptance gates must be marked pending. No change to PAM, root units, user lingering or global journal settings is necessary to unblock the lesson.

## 9. Activity G — evidence preservation and controlled offline cleanup

Before removing the offline fixture, copy a **redacted evidence record** into a separate approved private submission location (not inside the scratch directory). Do not copy the entire journal or system logs; the only log fixture here is synthetic. Include the static validator statuses, direct marker comparisons, event IDs, debug decision and before/after digests. If you have performed the guest route, record the live results separately. If the live route remains pending, explicitly say so. In the original dedicated offline shell, ensure the recorded path and `lab` still refer to the directory created in A, with no concurrent writer or nested mount. The cleanup operates only on the exact flat fixture inventory; it refuses unknown entries rather than deleting them. Do not use it on a directory that has been reused for another task. A successful negative test is evidence, not permission to delete unrelated objects.

```bash
# G — verify references and remove only the exact regular-file fixture
[[ $EUID -ne 0 && ${lab:-} =~ ^/tmp/lab56\.[A-Za-z0-9]{8}$ && -d $lab && ! -L $lab ]] || exit 64
[[ $(stat -c '%u:%a' -- "$lab") == "$EUID:700" ]] || exit 64
allowed=(manager.out lab-example.service lab56-fail.service lab56-recovered.service lab56-invalid.service
 expected.txt expected-recovered.txt direct.txt direct-recovered.txt candidates.sha256
 verify-user.out verify-good.out verify-bad.out events.tsv query-a.txt query-b.txt query-c.txt query-empty.txt
 expected-a.txt expected-b.txt expected-c.txt demo.log rotate.conf rotate-bad.conf rotate.state state-before.txt
 rotate.sha256 rotate-good.out rotate-bad.out)
shopt -s nullglob dotglob
entries=("$lab"/*)
shopt -u nullglob dotglob
[[ ${#entries[@]} == ${#allowed[@]} ]] || { printf 'STOP: unexpected inventory\n' >&2; exit 64; }
# No subdirectories, symlinks, special files or hard-linked entries; same mount as scratch root.
root_dev=$(stat -c %d -- "$lab")
for name in "${allowed[@]}"; do
    path="$lab/$name"
    [[ -f $path && ! -L $path ]] || { printf 'STOP: unexpected type or missing %s\n' "$name" >&2; exit 64; }
    metadata=$(stat -c '%u:%h:%d' -- "$path")
    [[ $metadata == "$EUID:1:$root_dev" ]] || exit 64
    # Compare mount identities separately, so a failed empty query cannot match another failure.
    root_mount=$(findmnt -n -T "$lab" -o ID) || exit 64
    file_mount=$(findmnt -n -T "$path" -o ID) || exit 64
    [[ -n $root_mount && $file_mount == "$root_mount" ]] || exit 64
done
(cd "$lab" && sha256sum -c candidates.sha256 && sha256sum -c rotate.sha256) || exit 64
cmp -- "$lab/expected.txt" "$lab/direct.txt" || exit 64
cmp -- "$lab/expected-recovered.txt" "$lab/direct-recovered.txt" || exit 64
cmp -- "$lab/query-a.txt" "$lab/expected-a.txt" || exit 64
cmp -- "$lab/query-b.txt" "$lab/expected-b.txt" || exit 64
cmp -- "$lab/query-c.txt" "$lab/expected-c.txt" || exit 64
cmp -- "$lab/rotate.state" "$lab/state-before.txt" || exit 64
[[ ! -s $lab/query-empty.txt ]] || exit 64
for name in "${allowed[@]}"; do rm -- "$lab/$name" || exit 64; done
rmdir -- "$lab" || exit 64
[[ ! -e $lab && ! -L $lab ]] || exit 64
printf 'Verified offline fixture cleanup\n'
```

If the cleanup stops, preserve the evidence and investigate the mismatch. The guard is intended for a private lab directory without concurrent writers, not hostile or multi-tenant deletion. It does not give an atomic guarantee against racing changes. Never use a forced recursive delete as a fallback. For an interrupted partial run, the complete-inventory guard correctly refuses cleanup; ask the mentor to compare the actual remaining entries with the original creation record and remove only confirmed lab files individually, then use `rmdir` on the verified empty directory. If a nested mount is unexpectedly detected, do not unmount it yourself. If an original reference has changed, do not generate a replacement checksum to make the cleanup or acceptance pass. Preserve the discrepancy, establish a known-good source independently, and follow the approved recovery plan.

## 10. Troubleshooting and engineering judgment

Use this sequence when a test fails: reproduce the exact request and scope; capture actual status and stderr; inspect the smallest relevant unit/config/log; form a hypothesis; compare against an independent known-good contract; approve the narrow correction; re-run positive and negative checks; record limitations. Stop rather than attempt a broad administrative action when identity or authorization is unclear.

| Symptom | Distinguish | Safe next action |
|---|---|---|
| `Failed to connect to bus` | Installed utilities vs functioning user manager | Verify identity, guest session and support; use offline route if unavailable |
| Unit file exists but unit not found | File path, manager scope, missing reload | Inspect exact unit search path and fragment; use approved user `daemon-reload` only |
| `verify` warns or returns nonzero | Missing binary, invalid directive, dependency issue, context problem | Read named diagnostic, verify supported version; correct candidate offline |
| `start` returns 0 but `status` nonzero | Successful oneshot can become inactive | Inspect recorded result, process status, invocation marker; no automatic retries |
| `Result=exit-code` with status 1 | Runtime program failure vs parser error | Compare command and journal context; preserve failed state before correction |
| No journal entries | Wrong scope, window, boot, priority, permissions, retention or delayed delivery | Check status and exact query; don't widen to unrelated logs or change journal policy |
| Marker present but task failed | Partial work, stale log or later command failure | Require both result and current invocation marker; test the functional contract |
| `reload` unsupported | Unit has no application reload implementation | Don't invent `ExecReload`; choose supported manager reload and reviewed restart if appropriate |
| `logrotate -d` says log needs rotation but no `.1` | Debug previews, does not rotate | Check before/after log, state and directory inventory; this is expected |
| No rotation despite size | Wrong path, threshold, state, empty file, config or version | Inspect exact private config and diagnostic, not global rotation |
| Cleanup guard rejects fixture | Extra file, missing file, changed reference, link, mount or query failure | Preserve baseline; remove only confirmed lab additions with approval |

### Worked diagnostic incidents

**Case 1 — Inactive is not automatically unhealthy.** A preprocessing batch service starts with status 0, exits main status 0, emits a fresh `LAB_MARKER`, and immediately becomes inactive. The expected contract is one completed batch, not a permanent listener. Treat that state as consistent with success after verifying the exact marker and invocation. A monitor that alerts on inactive alone would be inappropriate. For a long-running API, the same inactive state could be a failure; the contract is the difference.

**Case 2 — Static valid, runtime failed.** A unit containing a valid executable returns a nonzero job result. Offline parsing passes. The journal has a marker from the first step followed by a nonzero exit from the second. The narrow correction is to fix the underlying command or approved input, not to mark the status as successful. Record the actual failure, then validate and execute a corrected candidate once. The failure marker must be absent from the corrected invocation.

**Case 3 — Empty warning query.** A user starts a oneshot, but `-p warning` returns no records. An informational marker can be omitted by the filter; the journal may also be inaccessible or missing. Capture the query status and use an unfiltered priority range for the exact unit, boot and time window. Do not infer no errors from empty output. Use the expected exact marker and manager status as independent acceptance evidence. The supplied synthetic event table demonstrates this selection effect without pretending to be a real journal.

**Case 4 — Log growth exceeds a nominal threshold.** A file log has a 1 MiB size policy, but it is checked only hourly. A burst can exceed the threshold before the next rotation. Retention by generation count does not bound total bytes. Check invocation cadence, actual size, rotation outcomes and writer reopen behavior. If your proposed retention policy is too costly, reduce unnecessary application log volume using approved logging design rather than deleting evidence or disabling security logging. Debug mode previews a candidate but cannot prove the post-rotation application will continue writing correctly.

**Case 5 — Configuration changed but running behavior did not.** A developer edited a user unit and saw the new content with `systemctl cat`; the loaded manager may still use the old definition. Establish the approved candidate's bytes, validate, reload the manager, inspect fragment and properties, and perform a reviewed restart when the service needs new execution settings. Application reload, where actually supported, has a different contract. Do not assume `daemon-reload` restarts a job. Do not apply any of these actions to production or unrelated user services in this lab.

### Compatibility notes

Systemd's options and diagnostic text can change with releases. Offline `systemd-analyze verify` may run without the system manager; user verification may still depend on available runtime paths. Non-systemd Linux systems, containers without user managers, WSL configurations without systemd, and minimal distributions may not support the live route. A successful offline check in system scope does not certify a user manager's runtime graph. User journal visibility depends on journald storage and access policy. On systems with only volatile journals, previous-boot history and separate user journal availability may be limited. Do not adjust permissions, group membership or journald storage policy to force a result. `logrotate` availability and debug wording differ by version. Validate exact installed command help and use the fixture-only policy. None of these limitations justifies replacing actual runtime evidence with simulated results. The correct engineering outcome can be a documented blocker.

## 11. Independent practical exercises and reasoning questions

Complete these after guided work. Predict the outcome first, then execute only inside the same admitted boundaries. Do not copy guided results as your own. No complete solutions are supplied. Ask the mentor to review any guest changes before execution; the first three tasks can be performed entirely offline.

| Independent task | Required submission (not the solution) |
|---|---|
| I1 — New synthetic event fixture | Add a different unit and a prior boot with overlapping timestamps; predict three exact query ID sets, including one empty set; test and explain |
| I2 — New unit validation failure | Design a fresh offline candidate with a harmless missing dependency or executable, verify rejection and repair; never load invalid candidate |
| I3 — Retention candidate variation | Change only an admitted synthetic log threshold and retain count; calculate expected debug decision, verify log/state unchanged and explain why no cap is guaranteed |
| I4 — New functional marker | Design a distinct short guest oneshot, validate scope and candidate, prove marker plus process outcome; actual live work pending unless admitted |
| I5 — New failure variant | Choose one controlled nonzero exit distinct from the guided example; design expected failure and corrected marker, test with evidence in approved guest or mark live pending |
| I6 — Operational mini-runbook | Write a one-page incident response for a batch job with ambiguous status, including independent output verification, safe rollback and cleanup; distinguish available vs missing evidence |

Do not run all variants on the same manager in parallel. Each must use an unused exact unit name confirmed by the mentor, a new private scratch directory, bounded data and no auto-enable or restart policy. Preserve original artifacts and references for independent comparison. If an exercise requires extra tooling, discuss prerequisites instead of installing it on an unapproved machine.

Answer the following in your own words after performing the guided exercise:

1. Why can `systemctl --version` succeed while the user manager is unavailable?
2. Which checks distinguish a file on disk, a loaded unit and a running service?
3. Why does a oneshot with `RemainAfterExit=no` become inactive even when the main program returns 0?
4. Explain why `enable`, `start`, `daemon-reload`, `reload` and `restart` solve different problems.
5. Why is an offline verifier unable to predict the runtime exit of `/usr/bin/false` as a configuration error?
6. What is the difference between the status returned by `systemctl start` and `ExecMainStatus`?
7. Why can a log marker appear before an activation ultimately fails?
8. Why is a priority-filtered empty journal query not sufficient to prove health?
9. How do boot, timestamp, unit and invocation identity reduce false correlations? What evidence can remain missing?
10. Why does debug mode in logrotate not prove rotation or successful application reopening?
11. Why can two retained old generations and a 1 MiB threshold consume more than 3 MiB?
12. Which checks are still pending if the environment offers only offline validation and fabricated log rows?

## 12. Deliverables, evidence, acceptance and mastery

Submit one redacted Markdown evidence record, not raw system journals or a dump of your entire home directory. The evidence is a learner artifact separate from this lab file. The table below is a template, not filled-in results. Record real output and status, and label all simulations. For live operations include mentor approval and guest identity in a non-sensitive form. For each check preserve command, context, exact scope, expected output/status, observed output/status, independent oracle, discrepancy, corrective action and final result. Record command versions and timestamps with time zone; distinguish shell direct execution from manager execution. Store the evidence in a private approved location, and record whether a snapshot was restored after retaining the evidence.

| Record | Required evidence |
|---|---|
| Admission | Normal user, guest/scratch identity, available tools, capacity screen, authorization, baseline, recovery route |
| Candidate configuration | Exact candidate unit contents, digest, actual user/offline verify output and status, missing-executable diagnostic |
| Functional oracle | Expected marker bytes and comparison; direct command status explicitly not manager result |
| Synthetic queries | Predicted event IDs, actual query outputs and statuses, empty query and invalid priority behavior |
| Rotation preview | Private config, 3 KiB log, valid/invalid debug statuses, before/after log and state digests, absent rotated files |
| Live success | Installed fragment, manager scope, load and start status, Result and main status, exact current-invocation marker |
| Live failure/recovery | Separate failed unit evidence, correction approval, recovered marker, preserved good unit, negative check |
| Live cleanup | Specific stops/removals/reload, absence of active jobs, baseline reconciliation, snapshot recovery status |
| Offline cleanup | Expected inventory, status, exact scratch absence, all discrepancies recorded |
| Independent mastery | New variant predictions, actual evidence, rationale, limitations and explanation without guided notes |

### Mandatory acceptance gates

| Gate | Acceptance evidence | Consequence if absent |
|---|---|---|
| A0 — Safety admission | Approved environment, ordinary user, bounded fixture, recovery access for live route, README consulted | Stop; no operations outside approved scope |
| A1 — Static validation | Good and deliberate-failure units pass selected check; invalid missing executable rejected with matching diagnostic; actual user verification for live route | Offline gate only if system-scope fallback; do not authorize live load |
| A2 — Synthetic evidence | Both direct marker byte comparisons, expected false status, all four query results and invalid-input rejection | Diagnose and repeat bounded test |
| A3 — Rotation preview | Valid debug result, invalid candidate rejected, original log/state and digests preserved, no rotation | Hold; investigate without executing rotation |
| A4 — Actual lifecycle | Approved guest user manager, exact unit, start/stop and actual state/result/enablement evidence | Pending if no functioning manager |
| A5 — Actual journal and function | Bounded actual current-boot unit/time/priority filters, correct marker and result; prior boot if available, otherwise explain | Pending if no readable journal; simulation is not a substitute |
| A6 — Actual failure and recovery | Deliberate failed oneshot, preserved diagnosis, reviewed correction/reload/restart, recovered marker and unchanged good unit | Pending if no admitted guest |
| A7 — Cleanup and protection | Exact offline cleanup and live guest baseline restoration when applicable; no unauthorized changes or secret exposure | Hold acceptance and recover |
| A8 — Independent mastery | Independently designed variant, predicted and observed outcomes, defended reasoning, documented limits | Learner not yet mastered |

All gates are mandatory for full lab completion except the prior-boot query when no historical boot exists, for which the roadmap permits a documented synthetic demonstration. If only the offline route is possible, A0–A3 and the applicable offline portions of A7/A8 can be completed, while A4–A6 and live cleanup remain pending. Do not mark the full lab accepted or award live mastery based on offline or author-supplied examples. A safety violation, unknown administrative target, uncontrolled repetition, privilege escalation, disabling logging or destruction of reference evidence invalidates the affected attempt. Stop, report, recover, and obtain new authorization. No fixed numerical score can override a missing mandatory gate.

The mentor may ask you to demonstrate the meaning of any command or field without consulting the guided solution, predict a fresh filter result, explain a conflicting observation, and independently reconstruct the smallest safe recovery sequence. You should be able to explain which evidence supports which claim. In a production context this is the difference between reporting an actual incident resolution and reporting only a plausible configuration change. Record final state as completed, partial or blocked with the exact reason, not a binary pass based on a command returning 0.

## 13. Engineering applications and curriculum continuation

For data engineering, a one-shot ingestion or transformation job needs exact output and exit evidence rather than a perpetual active state. For traditional ML engineering, the completion marker may accompany a model-evaluation artifact and independently verified metrics; a logger's success message alone cannot establish model correctness. For generative AI engineering, a service that starts successfully may still fail to load an index or serve a valid response, so application-level readiness and an independent smoke test matter. For infrastructure engineering, manager scope, retention, rollback, and clear evidence prevent a minor configuration change from affecting unrelated services. The lab does not teach distributed orchestration, system hardening architecture, observability pipelines or cloud services; those belong to later modules. Use these same principles when you encounter them.

Continue to [Lab 07 — scheduled job with cron or systemd timer](07-scheduled-job-with-cron-or-systemd-timer.md) only after documenting the current gate status; a timer may trigger a service but does not prove that the underlying task succeeded. The later [local service operations and log retention runbook project](../Projects/02-local-service-operations-and-log-retention-runbook.md) integrates service lifecycle, scheduling and retention. Reuse your verified evidence conventions rather than duplicating the guided examples. The module-level assessment will require independent operation and reasoning, not merely reproducing command output.
