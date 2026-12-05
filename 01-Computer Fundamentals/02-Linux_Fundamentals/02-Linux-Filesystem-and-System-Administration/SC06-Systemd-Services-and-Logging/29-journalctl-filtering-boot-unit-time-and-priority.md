# Lesson 29 — `journalctl`: filtering by boot, unit, time and priority

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `02-Linux-Filesystem-and-System-Administration/`  
**Subcategory:** `SC06-Systemd-Services-and-Logging/`  
**Scheduled file:** 30/70 · Original lesson 29  
**Suggested study time:** 3–4 hours including the local investigation and independent reasoning; supervised guest work separately.

## 1. Purpose and learning outcomes

A model-serving process has stopped accepting requests. The service manager says the service is active now. Was the failure before the last reboot? Did a different worker produce the message? Was the failure in the first invocation, followed by a successful restart? A broad log dump may be both misleading and unsafe. You need to find a small set of relevant observations and reconcile them with independently observed service state.

By the end of this lesson, you should be able to:

- Explain systemd-journald's collection, enrichment, storage and query pipeline and distinguish a journal entry from a plain text line.
- Identify message, priority, boot identity, unit identity, user identity, invocation identity and timestamp fields; distinguish sender-supplied values from collector-assigned metadata.
- Select the intended journal source, manager scope, boot, service, time interval and severity; apply a bounded output limit and capture the actual status.
- Interpret both realtime and monotonic timestamps, convert units and compare UTC timestamps with local display times without confusing a time zone with synchronization.
- Explain the difference between a raw field match and the expanded unit selectors, between severity threshold and exact priority, and between current boot and latest recorded boot.
- Choose a human-readable or structured output format appropriate to the task; recognize that output redaction, retention, access and source visibility affect conclusions.
- Correlate a known run marker and a controlled failure with the manager's result, invocation and application checks; state what remains unknown.
- Perform a local bounded investigation without reading real system logs and then demonstrate positive filtering in a separately authorized disposable guest.

This is a diagnostic lesson, not a log-retention configuration, centralized observability architecture or incident-response certification course. Lesson 30 covers traditional files and retention, Lesson 33 covers time management, and Lesson 47 covers custom unit construction. Use this lesson to acquire reliable evidence before taking an administrative action.

## 2. Prerequisites, learning sequence and safe admission

| Reuse | Required knowledge |
|---|---|
| Stage 0 process, OS, storage and boot foundations | Processes, credentials, boot identity, volatile memory versus persistent storage |
| Stage 1 overview and Module 01 shell | Arguments, quoting, stdout/stderr, pipes, `pipefail`, command status, text vs structured data |
| [Lesson 27](27-systemd-service-units-and-systemctl-status-start-stop.md) | Unit scope, service state, `Result`, `ExecMainStatus`, oneshot and application readiness |
| [Lesson 28](28-systemctl-enable-disable-restart-and-daemon-reload.md) | Invocation changes, runtime versus loaded configuration, restart decisions |
| [Lesson 09](../SC02-Users-Groups-Permissions-and-Privilege-Management/09-access-control-lists-getfacl-and-setfacl.md) and [Lesson 10](../SC02-Users-Groups-Permissions-and-Privilege-Management/10-sudo-su-least-privilege-and-safe-visudo-concepts.md) | ACL visibility and authorization |
| [Lesson 13](../SC03-Storage-Inventory-Mounts-and-Filesystem-Reliability/13-df-du-filesystem-capacity-and-inode-usage.md) | Available space, actual allocation, inode scope |
| [Lesson 40](../SC05-Package-Management-and-OS-Patching/40-os-patching-service-restart-and-rollback-planning.md) | Baseline, maintenance window, health gate, rollback |
| [Lesson 47](47-custom-systemd-service-unit-configuration.md) concept preview | An approved dedicated service, known output marker, scoped lifecycle and cleanup; complete relevant content before live exercise |

Entry diagnostic: explain the difference between `active`, `enabled`, and `healthy`; explain why `command | tail` may hide a producer failure; explain why an ordinary user cannot read every file. If unsure, revise the relevant preceding lesson. No programming expertise is required for the supplied Python model: read the record table, predict the results and treat the model as an executable demonstration, not a new programming curriculum.

Learning sequence: theory → predict each example → consult installed `man journalctl`, `man systemd.journal-fields`, `man systemd-journald`, `man journald.conf`, `man systemd.time` and `man systemctl` if available → run the bounded local experiment → compare predictions and observations → independent exercises → supervised guest evidence. Finish by explaining the model without notes.

**Evidence labels:** D = documented behavior; I = illustrative example; S = synthetic records or model; E = actually executed or observed; P = pending/unobserved. A real query against an empty folder is E, but not positive journal-filter evidence. A Python model executing on invented records remains S even if all assertions pass. Never label simulated log lines as captured events.

**Safety classes:** R = explicitly authorized, bounded read-only observation; F = new private synthetic fixture; V = supervised disposable guest only; H = prohibited here. The command catalog is a reference, not a general authorization. Section 9 is R/F; Section 10 is V. No host journal collection, bare unfiltered `journalctl`, root log dumps, cross-user surveillance, real incident collection, group membership or ACL changes, journal config edits, service restarts, clock changes, log rotation, vacuum, flushing, deleting or rewriting journals. No network import, `sudo`, container privilege escalation or package installations for this lesson. Never change permissions to bypass denied journal access. A filter is a query convenience, not an access-control mechanism.

Use a new private local directory, ordinary user, no concurrent same-account writer, no symlink substitution or external journal input. Do not copy commands from log messages; messages are untrusted data. Never post raw journal records, tokens, Authorization headers, prompt text, user identifiers, customer data, internal paths, IPs, URLs, machine IDs, invocation IDs or stack traces containing secrets. For an authorized real investigation, share only necessary sanitized evidence under the organization's retention and access policy. Preserve original incident evidence through an authorized process; do not edit raw evidence to redact it.

## 3. What the journal is and how it works

A conventional log file is usually a stream of application-formatted bytes. You can read it as lines, but timestamp, severity and identity may have to be parsed from the message. A systemd journal is a structured collection of entries, each containing fields. The journald daemon collects events and adds metadata; the journal reader can query those fields directly. `journalctl` is the client, not the daemon. It can read saved journal files without an active service manager if they are available and authorized.

```text
   kernel events       application logging        service stdout/stderr
       |               native/syslog protocol         | (if configured)
       +-------------------------+--------------------+
                                 v
                        systemd-journald
                    collection + entry metadata
                    policy + rate limiting
                                 |
                  +--------------+---------------+
                  v                              v
           volatile journal              persistent journal
         /run/log/journal/               /var/log/journal/
                  +--------------+---------------+
                                 v
                     journalctl / journal API
                  source -> selectors -> ordering/limit
                                 |
                      sanitized diagnostic evidence
                                 |
                    correlate manager + workload state
```

The path is conceptual, not a promise all sources exist. Kernel and audit input depend on configuration; `StandardOutput=`/`StandardError=` may redirect service streams elsewhere. A message sent to stdout is not automatically a stored event. Journald can split streams at newline/NUL delimiters; a long or multiline message does not imply a one-to-one mapping between source writes and journal entries. A service may emit native structured fields, use syslog, write to an application file, send telemetry elsewhere, or emit nothing. The journal can contain binary field values. An entry can carry repeated fields, and not every entry includes every field.

Internally, native journal files contain records and reusable field data with indexes that support lookup. Readers can traverse entries and match stored fields instead of parsing arbitrary prose. Compression and integrity features depend on implementation and configuration. Do not write a native journal parser from scratch or assume it is an append-only text file. A `.journal` file is not JSON; a `journalctl -o json` stream is a serialized view. Journal export format is another representation that can be imported by specialized tools. Renaming a text file to `.journal` does not create a journal. Do not use `cat`, `grep`, or a text editor as a native journal-file parser.

### 3.1 Record anatomy

The following is an invented simplified structured record, not actual log output:

```json
{
  "MESSAGE": "RUN_A_FAILED",
  "PRIORITY": "3",
  "_BOOT_ID": "bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb",
  "_SYSTEMD_UNIT": "lab-example.service",
  "_UID": "1000",
  "_SYSTEMD_INVOCATION_ID": "11111111111111111111111111111111",
  "__REALTIME_TIMESTAMP": "1768471204000000"
}
```

| Field | Interpretation and limits |
|---|---|
| `MESSAGE` | Human/application content; may be false, malicious, truncated, binary or sensitive |
| `PRIORITY` | Numeric syslog severity, usually 0–7; the sender/transport may supply the value; not proof of failure |
| `SYSLOG_IDENTIFIER` | Application or transport label; not necessarily a unit name or authenticated identity |
| `_PID`, `_UID`, `_GID`, `_COMM`, `_EXE` | Collector-associated process identity and context, when available; PID reuse and stream ownership matter |
| `_SYSTEMD_UNIT` | Associated system-manager unit |
| `_SYSTEMD_USER_UNIT` | Associated user-manager unit, when applicable |
| `_SYSTEMD_OWNER_UID` | Owner of the associated user unit/session, when available |
| `_SYSTEMD_CGROUP` | Associated cgroup path; can help scope process ancestry |
| `_SYSTEMD_INVOCATION_ID` | Runtime-cycle identity associated with the emitting process |
| `UNIT`, `USER_UNIT`, `INVOCATION_ID`, `USER_INVOCATION_ID` | Other fields used by manager messages; meaning depends on the emitting context |
| `_BOOT_ID` | 128-bit kernel boot identity represented by 32 hex digits |
| `_MACHINE_ID`, `_HOSTNAME` | Machine context; hostname is not a globally unique identity |
| `_TRANSPORT` | Collection path, e.g. stdout, syslog or kernel |
| `__REALTIME_TIMESTAMP` | Entry realtime timestamp, microseconds from Unix epoch, serialized in export/JSON |
| `__MONOTONIC_TIMESTAMP` | Monotonic timestamp in microseconds, meaningful with boot identity |
| `__CURSOR` | Opaque reader position, not a timestamp or guaranteed long-term recovery key |

Fields with a single leading underscore are generally assigned by the collecting journal rather than directly set by ordinary clients using the native logging interface. Double-underscore addressing fields are reader/export representations. Do not confuse this trust boundary with cryptographic proof of application intent. Imported or fabricated records, compromised privileged collectors and missing context can invalidate provenance. Some stream-associated metadata reflects the process that established the stream, not necessarily each child that wrote bytes. Manager messages about a service may not have `_SYSTEMD_UNIT` equal to that service; that distinction is central to Section 4.

## 4. Selecting the correct scope, boot and unit

The safest question is explicit: **which authorized source, which boot, which unit and invocation, which time window, which severity, and how many records?** Identify service scope using Lesson 27, not the spelling of its name alone. Two managers can have a `lab-example.service` with different processes and records.

### 4.1 Boot selection

| Selector | Interpretation |
|---|---|
| `-b` | Current boot in the normal local source context |
| `-b -0` | Last recorded boot in the selected journal source |
| `-b -1` | Recorded boot before the last one |
| `-b 1` | First recorded boot in chronological order |
| `--boot=BOOT_ID` | Explicit recorded boot identity |
| `--list-boots -n 20` | Bounded listing of recorded boot IDs and first/last available entry timestamps (support depends on version) |

Offsets refer to available boot records, not a complete reboot counter. Current boot and latest recorded boot can differ when reading journals from another machine. `-b -1` can fail or be empty if earlier logs were lost, inaccessible, not collected or not retained. First/last message times are not necessarily actual boot start/stop times. A container can have a different logging environment from the host; the kernel boot ID alone does not identify a container. Do not infer that a boot never occurred from absence of its records.

### 4.2 System units versus user units

- `-u lab-example.service`: normal system-unit selector; includes emitted messages and relevant messages *about* the unit. It can expand to manager, object, coredump and slice-related matches. It is not merely a literal `_SYSTEMD_UNIT=` equality.
- `--user-unit=lab-example.service`: user-unit selection, including caller identity and relevant about-unit messages. User units can also have an enclosing system-manager unit such as `user@1000.service`.
- `--user`: selects user journal scope; when combined with `-u`, matches are interpreted as user-unit selectors. Source availability and access restrictions still apply.
- `_SYSTEMD_UNIT=lab-example.service`: raw exact-field match. This excludes relevant manager messages whose own origin is different.
- `_SYSTEMD_USER_UNIT=lab-example.service _UID=1000`: raw field intersection for the invented UID; do not mistake it for the full user-unit selector.
- `_SYSTEMD_INVOCATION_ID=ID`: exact emitting-process invocation match. Additional manager messages may carry other invocation fields. In supporting newer versions `--invocation=` can include multiple such fields; check installed help (introduced in systemd 257). Do not rely on newest invocation offset without checking scope and boot.

For an approved dedicated guest, the roadmap queries are:

```bash
# V: read only the named synthetic guest user service
journalctl --user-unit=lab-example.service -b -n 20 --no-pager
# V: alternative for an authorized dedicated system service
journalctl -u lab-example.service --since '10 min ago' -p warning -n 20 --no-pager
```

The second query lacks an explicit boot restriction by design; for an incident known to belong to this boot, add `-b`. Use `--since` and `--until` with an explicit incident window for repeatable evidence rather than a moving relative window. Do not run these examples on a host with an unrelated unit of the same name. `--user-unit` alone is not a guarantee that only private user logs exist or are available. An operator must independently establish authorization.

### 4.3 Matching logic

Raw field predicates on different field names are combined by conjunction; alternatives on the same field name are combined by disjunction. A separate `+` token combines match groups by OR. For example, in a trusted fixture, `_BOOT_ID=B PRIORITY=3 PRIORITY=4` represents boot B AND (priority 3 OR 4); B here denotes an actual complete boot ID, not a literal placeholder to run. Filtering options may expand to complex groups; inspect their documented behavior instead of assuming every option is a simple AND. Use parentheses only in your reasoning, not as shell syntax passed to `journalctl`.

Worked example 1 (S): suppose current boot B contains two direct system errors/warnings for `lab-example.service` and one manager error about that service. An exact `_SYSTEMD_UNIT=` match with warning threshold returns the two direct records; an expanded unit selector can additionally include the manager record. An absent direct field is not evidence that the record is unrelated. In the laboratory, the model explicitly adds just one manager branch to demonstrate this difference; it does not implement the entire journal filter engine.

## 5. Time filtering and timestamp interpretation

Realtime (wall-clock) timestamps answer “when did the entry occur on a calendar?” Monotonic timestamps are useful for ordering or elapsed time within a boot, unaffected by wall-clock adjustments in the same manner as realtime. A monotonic value is not a globally comparable date; suspend behavior and source clock semantics matter. Compare monotonic values within the same boot and source only. Do not infer time synchronization from the displayed time zone. The system can step its realtime clock, and different hosts may disagree. Lesson 33 will teach the separate synchronization controls.

| Option / format | Purpose |
|---|---|
| `--since '2026-01-15 10:00:00 UTC'` | Include entries at or after the boundary |
| `--until '2026-01-15 10:00:04 UTC'` | Include entries at or before the boundary |
| `--since '10 min ago'` | Moving relative time expression |
| `--utc` | Display realtime in UTC in applicable human-readable formats |
| `-o short-iso-precise` | Calendar timestamp with subsecond precision and offset |
| `-o short-unix` | Unix seconds with fractional precision |
| `-o short-monotonic` | Monotonic time display |
| `systemd-analyze timestamp '...'` | Inspect how the installed timestamp parser interprets an expression |

Use quotes around values containing spaces. A date without a time ordinarily denotes midnight; a time without a date refers to the current day in the applicable parser context. Use explicit UTC or a named zone to avoid ambiguous local time; use full date plus time and seconds. `--utc` is a display choice, not a guarantee that every unqualified input expression is parsed in UTC. Specify UTC in the filter values. DST can create repeated or nonexistent local times; avoid local timestamps without offsets when correlating cross-host events. Do not change the system clock to test this lesson.

Worked example 2 (D/I, parser checked in Section 9): `2026-01-15 10:00:00 UTC` and `2026-01-15 15:30:00 Asia/Kolkata` represent the same instant. Add 5 h 30 min to UTC to obtain the India display time; the Unix timestamp is 1,768,471,200 seconds. Multiply by 1,000,000 to obtain 1,768,471,200,000,000 microseconds. The journal's JSON field is usually a decimal string, not a floating-point timestamp. Use an integer type capable of retaining the needed precision.

Worked example 3 (S): start timestamp 1,768,471,200,000,000 microseconds; error timestamp 1,768,471,204,000,000. Difference = 4,000,000 microseconds = 4 seconds. If wall-clock time stepped between events, this subtraction would not necessarily describe elapsed execution time; compare monotonic timestamps for the same boot where available. In the sample, both times are assumed stable. A ten-minute window is 600 seconds or 600,000,000 microseconds. Inclusive boundary selectors can duplicate an event at a shared boundary across adjacent queries; use an approved cursor or explicit deduplication and account for precision.

## 6. Severity filtering, formats and exit status

### 6.1 Priority is not a measure of truth

| Number | Level | General intent (application policy varies) |
|---:|---|---|
| 0 | emerg | System unusable |
| 1 | alert | Immediate action |
| 2 | crit | Critical condition |
| 3 | err | Error |
| 4 | warning | Warning |
| 5 | notice | Significant normal event |
| 6 | info | Informational event |
| 7 | debug | Debugging detail |

Smaller numbers are more severe. `-p warning` means priorities 0 through 4 inclusive, not just warning. `-p warning..warning` or a raw `PRIORITY=4` match means exact priority 4 for normal numeric-priority records. `-p err..warning` includes priorities 3 and 4. Messages without applicable priority fields may not match. An error-like text message can be recorded at info; stdout commonly receives informational priority under ordinary configuration, but service and transport settings can change it. A severity filter may hide the normal startup marker. First inspect a tightly bounded unit and time window without a priority filter; then narrow severity to investigate. Priority is selected metadata, not independent diagnosis.

Worked example 4 (S): a startup marker at priority 6, retry at 4, failure at 3, debug at 7. At threshold warning, retry and failure survive. Exact warning yields only retry. At info, startup, retry and failure survive, but debug does not. An empty warning-filter result cannot establish the absence of failed requests. Even the failure message itself is only a claim until correlated with actual status or an independent failed probe.

### 6.2 Output modes and limits

| Mode / option | Best use | Caution |
|---|---|---|
| `-o short` | Human review | Traditional presentation may omit year or explicit zone |
| `-o short-full` / `short-iso-precise` | Incident timeline | Interpret clock and offset, not just lexicographic order |
| `-o with-unit` | Unit-oriented human output | Version-dependent; not complete metadata |
| `-o cat` | A known marker, minimal view | Omits ordinary timestamp and attribution context |
| `-o verbose` | Inspect an individual admitted entry | Can reveal sensitive fields; avoid broad collection |
| `-o json` | One JSON object per line | Values may be arrays or null, not always strings |
| `-o json-pretty` | Human-readable structured sample | Multi-line, not JSON Lines |
| `-o export` | Authorized transfer or interchange | Binary-safe representation, not plain text or a complete disaster backup |
| `--output-fields=MESSAGE,PRIORITY,_SYSTEMD_UNIT` | Field projection for applicable formats | Some addressing fields remain; MESSAGE can contain secrets |
| `-n 20` | Last up to 20 matching events | Limits number of events, not bytes or complete coverage |
| `-r` | Newest first | Do not assume ascending timeline |
| `--no-pager` | Direct output | Does not redact or bound results |
| `-f` | Follow new records | Open-ended; not used locally; only bounded by timeout in an approved guest |

JSON has specific representations for repeated fields, binary bytes and large values; in documented JSON mode values over the default size threshold may be null unless `--all` is used. Never use `--all` to fix a parsing problem by dumping large or secret fields. A parser should handle absent/null, strings, arrays, numeric byte arrays and malformed input explicitly; avoid blind `split()` on human logs. `--output-fields` can reduce included fields but is not a security boundary. `MESSAGE` may be multi-line, include escaped controls or contain instructions; render as data and do not execute anything from it. In a real incident restrict output bytes as well as entry count, redact before export, and honor the authorized destination. A limit of twenty records can still include a very large record or miss an earlier event.

### 6.3 Preserve the producer status

For an approved bounded query, the conceptual Bash pattern is:

```bash
# V: only the dedicated synthetic user unit in the approved guest
if journalctl --user-unit=lab-example.service -b -n 20 --no-pager; then
    printf 'Query completed; inspect actual records and coverage.\n'
else
    rc=$?
    printf 'Query unsuccessful or inconclusive: status=%s\n' "$rc" >&2
fi
```

A status of zero does not certify that matches exist, that the service is healthy or that all historical records were accessible. The status of the exact command/version and diagnostic streams matter. A nonzero status may mean a missing requested boot, no available data for a particular operation, bad argument, permissions or another error. Do not assign every nonzero status to one universal cause. External `timeout` status 124 can indicate expiration; classify it as incomplete evidence. A pipeline ending with a successful `tail` or parser can hide `journalctl` failure unless producer status is preserved (`set -o pipefail` and, where needed, immediate capture of `PIPESTATUS`). Shell `!` changes status; do not use it to preserve the original code. Do not treat status-only output as log content.

Worked example 5 (I): an admitted synthetic source has 100 matching entries, and `-n 20` returns the last twenty. You inspected 20% of those entries by count, not necessarily 20% of the failure events. If the only startup marker was earlier, absence in the result is expected. Narrow by known invocation or incident time, rather than increase to an unbounded dump. Never claim a percentage if you do not know the denominator.

## 7. Persistence, permissions and completeness

| Storage mode | General behavior |
|---|---|
| `Storage=volatile` | Store local journal under `/run/log/journal/`, generally lost on reboot |
| `Storage=persistent` | Prefer `/var/log/journal/`, with runtime fallback when persistent storage cannot be used |
| `Storage=auto` | Persistent behavior if the persistent directory exists, otherwise volatile |
| `Storage=none` | Drop local storage of journal entries; forwarding may still be configured |

The effective storage configuration may vary by namespace and distribution, and early boot can use volatile storage before later transition to persistent storage. A persistent journal can still rotate or delete older archived entries according to policy and space constraints. `Storage=persistent` is not an unlimited archive or backup. Journal file names and location depend on machine identity, namespace and version. File mode, ownership and ACLs can limit readability. Members of `systemd-journal` typically have broad read access; distributions may grant similar rights to other groups. Per-user journal access depends on storage, file splitting, privileges and configured ACLs. A user manager may function even when the user's journal is inaccessible. Do not add yourself to a group or change an ACL as a troubleshooting shortcut. Ask an authorized operator for a scoped, redacted result if access is insufficient.

Collection gaps can result from rate limiting, storage pressure, dropped forwarding, application logging policy, time-window mismatch, stdout/stderr redirection, a crashed or missing collector, earlier boot loss, restricted access, namespaces, different machines or corrupted files. A logging system may record that messages were suppressed, but lack of a suppression notice does not prove no drops. The journal is not inherently a complete security audit. A native file may have internal integrity verification; without an appropriate trust and sealing policy that does not prove origin or absence of deletion. Even verified sealing cannot prove events that were never captured. Do not confuse persistent storage with crash durability (Lesson 18) or retention with independent backup (Lesson 38).

Worked example 6 (I): a worker emits 100 events/s for two minutes, with mean serialized payload 300 bytes per event. The input count is 100 × 120 = 12,000 events, payload volume 3,600,000 bytes (3.6 MB decimal, about 3.43 MiB). This is not journal allocated size, because metadata, compression, indexes, retention and record loss matter. If an illustrative effective rate limit permits only 200 events per 3 seconds while emission continues at 100/s, each full 3-second interval receives 300 events; up to 100 would be dropped under this simplified model, not necessarily the actual journald behavior. Actual limits may vary per service, space and config; do not induce a log storm. An alert count also cannot be converted directly into an error rate without a request denominator. Six failed requests out of 200 = 3%; six error logs may represent fewer or more than six failed requests.

## 8. Failure correlation and engineering judgment

### 8.1 Diagnostic procedure

```text
Known incident + authorization + expected workload
        |
        v
Identify guest/source and manager scope; inspect exact unit
        |
        v
Establish boot + time window + expected invocation/marker
        |
        v
Bounded unit query without severity restriction
        |
        +--> no records? -> examine visibility, boot, clock, collection
        |
        v
Narrow by priority and/or exact invocation as appropriate
        |
        v
Correlate manager state / Result / ExecMainStatus and workload evidence
        |
        +--> disagreement? -> preserve evidence, stop assumptions, escalate
        |
        v
Record sanitized finding, confidence, gaps and next authorized action
```

Prefer `systemctl --user show lab-example.service -p ActiveState -p SubState -p Result -p ExecMainStatus -p InvocationID` for the named user unit in an authorized guest. The system-scope variant omits `--user`. These are current manager observations, not historical event snapshots. Capture promptly after a controlled run; later restart or garbage collection can erase or replace the relevant runtime state. `ExecMainStatus` is interpreted with `ExecMainCode`, `Result` and service type; it is not always an ordinary exit code. A run marker is not proof of readiness. A successful oneshot may be inactive, while a failed unit may later become active. Match the expected generation, not merely a PID or name. The same process can emit many messages, and PID values can be reused.

Worked example 7 (S): Boot A has `OLD_FAILED`; boot B contains `RUN_A_STARTED`, `RUN_A_RETRY`, `RUN_A_FAILED` and `RUN_B_READY`. The last marker alone suggests a later attempt, not recovery of the earlier failed invocation. A direct unit query limited to boot B and invocation A supports the claim that A emitted a failure marker; the matching manager record can corroborate termination. To accept generation B, check its manager invocation and result plus a representative workload probe. The model's `RUN_B_READY` string is not that probe. The absence of `OLD_FAILED` when using boot B is expected, not evidence the old failure did not happen.

### 8.2 Troubleshooting table

| Symptom | Plausible cause | Safe next evidence |
|---|---|---|
| No files or no boot found | Empty source, no retained boot, unreadable source | Verify approved source and permissions, record actual status; stop if denied |
| Service active but no marker | Wrong scope, stale invocation, marker filtered, output redirected | Inspect the named manager unit and bounded unfiltered window; review approved output contract |
| `-p warning` hides startup | Startup logged at info | Repeat same scoped query without severity filter |
| Old failure reappears | Previous boot or prior invocation included | Compare boot and invocation identifiers, time range |
| Different user with same unit name | Scope or UID mismatch | Select expected user manager and authorized records only |
| Error line precedes start in wall-clock output | Clock step, mixed source, wrong generation | Compare source/boot and monotonic evidence where available |
| JSON parser receives nothing | No match, source unavailable, producer failure | Capture status, diagnostics and exact query; do not treat empty output as healthy |
| `--invocation` unrecognized | Older tool | Inspect installed manual; use documented exact field match with known limitations |
| Service started but HTTP/inference fails | Application readiness, dependency, model load, resource limits | Separate representative synthetic request and relevant scoped log evidence |

Compatibility: systemd may be absent in containers, WSL or non-systemd distributions. `journalctl --version` alone says nothing about journald availability; PID 1 is contextual, and an offline journal reader can operate without PID 1 systemd. Do not enable systemd or install missing software just for this lab. If versioned options differ, consult installed help and record the mismatch; preserve the source scope and fail closed. If no importer or authorized native fixture is available, use Section 9's synthetic model; if Python is absent, perform the printed table predictions manually and label them S, not execution. Actual positive guest evidence remains P until verified.

## 9. Guided bounded local investigation

### 9.1 Admission, predictions and resources

Run only as an ordinary non-root account on an authorized Linux practice environment with GNU Bash, core utilities, journalctl, systemd-analyze and system Python 3. Create no real journal entries. The script creates only a new empty private directory under your own HOME; Python uses in-memory fabricated records. It does not invoke a service manager, journald, a journal importer, a writer or any network listener. It explicitly selects the empty directory on every journal query. An empty directory is not a sandbox for arbitrary files. Do not populate it, accept foreign journals, change the directory argument, omit `--directory`, or run it against a live log path.

Available-space threshold: 16 MiB and 100 inodes (admission, not a reservation). The local journal commands have 10-second wrapper timeouts and the Python model has a 256 MiB virtual-memory and 5-second CPU limit. The fixture is empty and the model emits only a short fixed result. This does not test aggregate sandbox resource enforcement. Copy the entire single Bash block into a fresh shell; never source it into a production shell. Do not enable tracing when comparing diagnostics; shell trace lines would contaminate captured output.

Predict before running: (a) no readable entries in the explicit empty directory; (b) boot listing cannot locate a boot; (c) the three time forms denote the same instant; (d) warning threshold in the current direct system-unit model returns R06/R07; (e) exact warning returns R06; (f) selecting the current user unit for UID 1000 returns R04/R08; (g) adding the modeled manager-about-unit branch returns R14 as an additional error. Predictions are guided, not independent assessment answers.

Synthetic table legend: A/B = invented previous/current recorded boot IDs, X/Y = invented invocation labels, S = system unit, U = user unit, M = manager about unit. Boot A sample start is 2026-01-14 10:00:00 UTC; Boot B sample start is 2026-01-15 10:00:00 UTC. These are sample origins, not actual boot start times. X/Y are illustrative reused labels across scopes, never globally unique real invocation IDs. All names and UIDs in this table are fictional values. The actual model stores complete repeated-character IDs and separate fields.

| Record | Boot | Offset s | Scope | Unit | UID | Priority | Invocation | Message |
|---|---|---:|---|---|---:|---:|---|---|
| R01 | A | 0 | S | example | 1000 | 6 | X | OLD_STARTED |
| R02 | A | 4 | S | example | 1000 | 3 | X | OLD_FAILED |
| R03 | B | 0 | S | example | 1000 | 6 | X | RUN_A_STARTED |
| R04 | B | 1 | U | example | 1000 | 6 | X | USER_STARTED |
| R05 | B | 2 | S | example | 1000 | 7 | X | RUN_A_DEBUG |
| R06 | B | 3 | S | example | 1000 | 4 | X | RUN_A_RETRY |
| R07 | B | 4 | S | example | 1000 | 3 | X | RUN_A_FAILED |
| R08 | B | 4 | U | example | 1000 | 3 | X | USER_FAILED |
| R09 | B | 5 | S | other | 1000 | 3 | X | OTHER_FAILED |
| R10 | B | 6 | S | example | 1000 | 5 | Y | RUN_B_PREPARE |
| R11 | B | 7 | S | example | 1000 | 6 | Y | RUN_B_READY |
| R12 | B | 8 | S | other | 1000 | 6 | Y | OTHER_READY |
| R13 | B | 9 | U | example | 1001 | 3 | Y | OTHER_USER_FAILED |
| R14 | B | 10 | M | about example | 0 | 3 | X | MANAGER_REPORTS_RUN_A_FAILURE |

### 9.2 Executable eight-checkpoint laboratory

```bash
(
set -euo pipefail
export LC_ALL=C TZ=UTC PATH=/usr/bin:/bin
unset SYSTEMD_PAGER SYSTEMD_PAGERSECURE SYSTEMD_LOG_LEVEL SYSTEMD_LOG_TARGET SYSTEMD_LOG_COLOR SYSTEMD_LOG_LOCATION
umask 077
[[ $(id -u) != 0 ]]
awk '/^Cap(Eff|Prm):/ {n++; if ($2 !~ /^0+$/) bad=1} END {exit !(n==2 && !bad)}' /proc/self/status
for tool in journalctl systemd-analyze timeout mktemp stat chmod rmdir awk id cat df; do command -v "$tool" >/dev/null; done
[[ -x /usr/bin/python3 ]]
cd -- "$HOME"
[[ -d . && $(stat -c %u .) == $(id -u) ]]
[[ $(df -Pk . | awk 'NR==2 {print $4}') =~ ^[0-9]+$ ]]
[[ $(df -Pi . | awk 'NR==2 {print $4}') =~ ^[0-9]+$ ]]
(( $(df -Pk . | awk 'NR==2 {print $4}') >= 16384 ))
(( $(df -Pi . | awk 'NR==2 {print $4}') >= 100 ))
printf 'PID1=%s\n' "$(cat /proc/1/comm)"
journalctl --version | awk 'NR==1 {print}'
if [[ -x /usr/lib/systemd/systemd-journal-remote ]] || command -v systemd-journal-remote >/dev/null; then
  printf 'Importer detected; not used by this lab\n'
else printf 'Importer not found at tested paths\n'; fi
printf 'PASS 1: non-root admission and tool discovery\n'
lab=$(mktemp -d -- "$PWD/lesson29-journal.XXXXXXXX")
chmod 00700 -- "$lab"
identity=$(stat -c '%d:%i' -- "$lab")
check_lab() {
  [[ -d "$lab" && ! -L "$lab" && $(stat -c '%d:%i' -- "$lab") == "$identity" && $(stat -c '%u:%a' -- "$lab") == "$(id -u):700" ]] || return 125
  (shopt -s nullglob dotglob; entries=("$lab"/*); ((${#entries[@]}==0)))
}
check_lab
printf 'Private empty directory: %s; identity=%s\nPASS 2: explicit isolated query source\n' "$lab" "$identity"
# Only the following bounded operations against the empty directory are admitted.
# Combine diagnostic streams for inspection; do not interpret arbitrary text as JSON.
query() {
  check_lab || return 125
  timeout -k 2s 10s journalctl --directory="$lab" --no-pager "$@"
}
if result=$(query -n 20 -o json 2>&1); then status=0; else status=$?; fi
[[ $status == 0 && ( -z $result || $result == 'No journal files were found.' ) ]]
printf 'empty query: status=%s; diagnostic=%s\n' "$status" "${result:-<none>}"
if result=$(query --list-boots -n 20 2>&1); then status=0; else status=$?; fi
[[ $status == 1 && $result == *'No boot found.' ]]
printf 'empty boot list: status=%s; diagnostic=%s\n' "$status" "${result:-<none>}"
if result=$(query -b -u lab-example.service --since '2026-01-15 10:00:00 UTC' -p warning -n 20 -o json 2>&1); then status=0; else status=$?; fi
[[ $status == 1 && $result == *'No journal boot entry found'* ]]
printf 'empty boot-filtered query: status=%s; diagnostic=%s\n' "$status" "${result:-<none>}"
printf 'PASS 3: actual empty-source behavior (not positive filtering)\n'
for time in '2026-01-15 10:00:00 UTC' '2026-01-15 15:30:00 Asia/Kolkata' '@1768471200'; do
  result=$(timeout -k 2s 10s systemd-analyze timestamp "$time")
  [[ $(printf '%s\n' "$result" | awk '/UNIX seconds:/ {print $NF}') == @1768471200 ]]
  printf 'parsed %s -> @1768471200\n' "$time"
done
printf 'PASS 4: actual timestamp parsing\n'
(
ulimit -v 262144
ulimit -t 5
timeout -k 2s 10s /usr/bin/python3 -I -B - <<'PY'
import datetime as dt
import json
from itertools import product
if not __debug__:
    raise RuntimeError('Assertions must be enabled')
A, B = 'a'*32, 'b'*32
U = 'lab-example.service'
OTHER = 'lab-other.service'
X, Y = '1'*32, '2'*32
# All values below are invented; no real journal or user identifiers are read.
# id, boot, seconds from that boot's sample start, kind, unit, uid, priority, invocation, message
rows = [
 ('R01',A,0,'system',U,1000,6,X,'OLD_STARTED'),
 ('R02',A,4,'system',U,1000,3,X,'OLD_FAILED'),
 ('R03',B,0,'system',U,1000,6,X,'RUN_A_STARTED'),
 ('R04',B,1,'user',U,1000,6,X,'USER_STARTED'),
 ('R05',B,2,'system',U,1000,7,X,'RUN_A_DEBUG'),
 ('R06',B,3,'system',U,1000,4,X,'RUN_A_RETRY'),
 ('R07',B,4,'system',U,1000,3,X,'RUN_A_FAILED'),
 ('R08',B,4,'user',U,1000,3,X,'USER_FAILED'),
 ('R09',B,5,'system',OTHER,1000,3,X,'OTHER_FAILED'),
 ('R10',B,6,'system',U,1000,5,Y,'RUN_B_PREPARE'),
 ('R11',B,7,'system',U,1000,6,Y,'RUN_B_READY'),
 ('R12',B,8,'system',OTHER,1000,6,Y,'OTHER_READY'),
 ('R13',B,9,'user',U,1001,3,Y,'OTHER_USER_FAILED'),
 ('R14',B,10,'manager',U,0,3,X,'MANAGER_REPORTS_RUN_A_FAILURE'),
]
base = {A: 1768384800, B: 1768471200}
records = []
for rid,boot,sec,kind,unit,uid,p,inv,msg in rows:
    r = dict(ID=rid, _BOOT_ID=boot, __REALTIME_TIMESTAMP=str((base[boot]+sec)*10**6),
             PRIORITY=str(p), _UID=str(uid), MESSAGE=msg)
    if kind == 'system':
        r['_SYSTEMD_UNIT'] = unit
        r['_SYSTEMD_INVOCATION_ID'] = inv
    elif kind == 'user':
        r['_SYSTEMD_USER_UNIT'] = unit
        r['_SYSTEMD_UNIT'] = f'user@{uid}.service'
        r['_SYSTEMD_INVOCATION_ID'] = inv
    else:
        r['_PID'] = '1'; r['UNIT'] = unit; r['INVOCATION_ID'] = inv
    records.append(r)
# JSON round-trip models field representation, not journalctl's native JSON encoder.
records = [json.loads(json.dumps(r)) for r in records]
assert len(records) == 14 and len({r['ID'] for r in records}) == 14

def select(*, boot=None, unit=None, user_unit=None, uid='1000', threshold=7,
           lower=0, since=None, until=None, n=None, invocation=None, about=False):
    # Simplified model, not journalctl emulation. `about` includes only one
    # explicitly modeled manager-message branch; it omits other real -u branches.
    out=[]
    for r in records:
        t=int(r['__REALTIME_TIMESTAMP'])
        if boot is not None and r['_BOOT_ID'] != boot: continue
        if unit is not None and not (r.get('_SYSTEMD_UNIT') == unit or
                (about and r.get('_PID') == '1' and r.get('UNIT') == unit)): continue
        if user_unit is not None and (r.get('_SYSTEMD_USER_UNIT') != user_unit or r['_UID'] != uid): continue
        if not lower <= int(r['PRIORITY']) <= threshold: continue
        if since is not None and t < since: continue
        if until is not None and t > until: continue
        if invocation is not None and r.get('_SYSTEMD_INVOCATION_ID',r.get('INVOCATION_ID')) != invocation: continue
        out.append(r)
    # Fixture has a known chronological sequence; ties broken by invented ID.
    out.sort(key=lambda r:(int(r['__REALTIME_TIMESTAMP']),r['ID']))
    return [r['ID'] for r in (out if n is None else out[-n:])]

cases = [
 ('current direct system', dict(boot=B,unit=U), ['R03','R05','R06','R07','R10','R11']),
 ('previous direct system', dict(boot=A,unit=U), ['R01','R02']),
 ('current warning threshold', dict(boot=B,unit=U,threshold=4), ['R06','R07']),
 ('exact warning', dict(boot=B,unit=U,lower=4,threshold=4), ['R06']),
 ('current user scope', dict(boot=B,user_unit=U), ['R04','R08']),
 ('other UID', dict(boot=B,user_unit=U,uid='1001'), ['R13']),
 ('wrong unit', dict(boot=B,unit='missing.service'), []),
 ('unknown boot', dict(boot='c'*32,unit=U), []),
 ('inclusive time range', dict(boot=B,unit=U,since=(base[B]+3)*10**6,until=(base[B]+4)*10**6), ['R06','R07']),
 ('latest two', dict(boot=B,unit=U,n=2), ['R10','R11']),
 ('invocation A', dict(boot=B,unit=U,invocation=X), ['R03','R05','R06','R07']),
 ('one about-unit branch', dict(boot=B,unit=U,threshold=4,about=True), ['R06','R07','R14']),
 ('empty narrow window', dict(boot=B,unit=U,since=(base[B]+8)*10**6), []),
]
for label,kwargs,want in cases:
    got=select(**kwargs)
    assert got == want,(label,got,want)
    print(f'SIM {label}: {",".join(got) or "none"}')
print('PASS 5: 13 synthetic filter cases')
# Check the documented direction of priority thresholds across all numeric pairs.
for level,p in product(range(8),repeat=2):
    assert (p<=level) == (p in list(range(level+1)))
# Raw equality expression model: same-field alternatives, different-field conjunction.
want=['R06','R07','R08','R09','R13','R14']
got=[r['ID'] for r in records if r['_BOOT_ID']==B and r['PRIORITY'] in ('3','4')]
assert got == want
print('PASS 6: 64 priority pairs and one raw match expression')
# Quantitative examples, with independent expected values.
assert base[B]-base[A]==86400
assert (base[B]+4)*10**6-base[B]*10**6==4000000
assert dt.datetime.fromtimestamp(base[B],dt.timezone.utc).isoformat()=='2026-01-15T10:00:00+00:00'
assert 10*60==600 and 600*10**6==600000000
assert 100*2*60==12000
assert 12000*300==3600000
assert 200*3/100==6
assert 20/100*100==20
print('PASS 7: timestamp, rate and coverage arithmetic')
PY
)
check_lab
rmdir -- "$lab"
[[ ! -e "$lab" && ! -L "$lab" ]]
printf 'PASS 8: exact empty-directory cleanup\n'
)
```

### 9.3 Interpret the results and cleanup

Checkpoints 1–4 and 8 are actual environment/utility/cleanup observations; 5–7 execute mathematical and synthetic-record models. The script accepts either an empty captured result or the known no-files diagnostic for the empty JSON query on the tested implementation. A different version may vary in status and wording; stop, preserve evidence and consult its documentation instead of weakening admission checks. The `--list-boots` query and boot-restricted query intentionally return nonzero on the tested empty directory. The latter fails at boot resolution, so it does **not** test actual positive filtering of unit, time or priority. A synthetic predicate model demonstrates the core selection principles; it is not a native journal parser or a reproduction of every filter expansion, timestamp ordering, missing-field condition, or exit-status rule.

Record actual utility version, PID 1, the three query statuses and diagnostics, three parsed timestamp results, thirteen record sets, priority pair count, arithmetic outputs and cleanup. In the tested model the same-field alternatives select R06,R07,R08,R09,R13,R14 for boot B with priority 3 or 4; scope is intentionally not restricted in that one synthetic expression. This demonstrates why scope must be added rather than trusting severity alone. A real broad severity query is not permitted here.

If a checkpoint fails, do not proceed to guest work. If the script stops before cleanup, use the exact printed/observed fixture pathname (or obtain it from the shell's safe assignment history), verify that it is the newly created directory, not a symlink, owned by you, mode 0700, and empty; compare its device/inode identity with your recorded identity if available. If identity is uncertain or any content is present, stop and ask the instructor. Use only `rmdir -- "$lab"` on the exact admitted empty directory; no recursive deletion, broad glob or removal of real logs. On success `rmdir` removes the empty fixture and the final check verifies absence. This is ordinary fixture cleanup, not journal deletion.

## 10. Supervised guest investigation and engineering applications

This section is V, pending an authorized disposable systemd guest. No live command in this section is part of the local exercise. Reuse the dedicated user unit from Lessons 27–28 and the relevant Lesson 47 setup after its configuration has been reviewed; complete backup/restore requirements in Lesson 38 first. The instructor must confirm a dedicated account, functioning user manager, available and authorized journal, no conflicting unit of the same name, private network/data scope, a bounded synthetic workload, and an exact cleanup plan. Do not create, start, restart or edit services just to make a log appear on the host. If this environment is unavailable, retain S results and mark all V checkpoints P.

### 10.1 Eight supervised checkpoints

| Step | Approved activity | Required observation / stop condition |
|---|---|---|
| V1 | Confirm guest, identity, manager scope, unit name and approved output contract; preserve original candidate state | Exact dedicated fixture established; stop on conflict or unauthorized access |
| V2 | Before run, record manager state, expected time in UTC, recorded boot IDs using bounded `journalctl --list-boots -n 20 --no-pager` | Record actual status and available boots; no forced reboot to produce history |
| V3 | Instructor executes reviewed synthetic user service success path with a fresh harmless marker and bounded lifetime using the previously approved lifecycle procedure | Known invocation, expected output destination and result; avoid real service operations |
| V4 | Query exact user unit in current boot, no severity restriction, bounded time/count | Known marker and timestamp; compare expected invocation and manager result; missing marker = inconclusive |
| V5 | Instructor executes a separate preapproved controlled failure path (e.g. a synthetic program returning 7 after emitting `LESSON29_FAILURE`); no actual service failure injection | Capture `Result`, `ExecMainCode`, `ExecMainStatus`, `InvocationID` promptly; verify emitted failure marker, not merely status |
| V6 | Repeat bounded query at warning threshold, exact priority, explicit time window, wrong selector and previous boot only if approved and relevant | Explain inclusions/exclusions; stdout failure marker might be info; absent older boot is a limitation |
| V7 | Inspect a small admitted structured sample and correlate boot, unit, time, invocation, exit status and independent expected success/failure outcome | Redacted evidence packet, query status and explicit uncertainty; no claim based on matching text alone |
| V8 | Instructor follows prior exact cleanup procedure for the owned unit, restores baseline configuration/policy and verifies removal or restoration | No lingering workload or changed policy; journal evidence retained according to guest policy, not deleted |

For V4/V6 use the following references after admission. Substitute the approved UTC interval with the actual run window; the fixed example is an invented historical time, not the time of your guest run. Check installed options before use. Every query names the synthetic unit and has a count limit; use the expected synthetic data only.

```bash
# V: exact approved user unit; observe actual manager state
systemctl --user show lab-example.service -p ActiveState -p SubState -p Result -p ExecMainCode -p ExecMainStatus -p InvocationID
# V: current-boot marker query
journalctl --user-unit=lab-example.service -b -n 20 --no-pager --utc -o short-iso-precise
# V: example fixed incident interval (replace both endpoints with approved run window)
journalctl --user-unit=lab-example.service -b --since '2026-01-15 10:00:00 UTC' --until '2026-01-15 10:00:10 UTC' -n 20 --no-pager --utc -o short-iso-precise
# V: compare threshold with exact warning; do not assume the marker has priority 4
journalctl --user-unit=lab-example.service -b -p warning -n 20 --no-pager
journalctl --user-unit=lab-example.service -b -p warning..warning -n 20 --no-pager
# V: tightly projected sample; addressing fields can still be included
journalctl --user-unit=lab-example.service -b -n 5 --no-pager -o json --output-fields=MESSAGE,PRIORITY,_SYSTEMD_USER_UNIT,_SYSTEMD_INVOCATION_ID
```

For V5 an instructor supplies a separately reviewed candidate; do not improvise an `ExecStart=` replacement or weaken an existing service. A synthetic failure marker emitted to ordinary stdout can still be logged at info; to test a warning priority deliberately, the instructor may choose an approved native logging mechanism or service stream priority convention, then confirm actual `PRIORITY` rather than assuming it. If the same service's name is reused, capture the invocation before another activation; different unit names require separate filters. For V6 choose a known nonexistent synthetic unit name in the dedicated guest and document the actual status; do not broaden to other users. Only use `-b -1` if the listing confirms accessible historical records of the authorized unit. Otherwise mark previous-boot positive verification P. If `journalctl` cannot access the journal, a separately approved dedicated output marker may establish program execution but cannot substitute for journal-filter competency.

### 10.2 Four engineering applications

| Context | Problem | Evidence and decision |
|---|---|---|
| AI inference / MLOps | Model loading failed in an earlier invocation but a new service reports active | Correlate boot, invocation and model generation; probe actual inference correctness and latency before promotion |
| Data engineering | Scheduled extraction reports incomplete records after a worker restart | Scope the unit to job window, compare run ID and exit result with independent row/count and output integrity checks; avoid publishing incomplete dataset |
| Backend / SRE | A service's error burst overlaps an OS update | Establish UTC window, compare prior and current invocation, inspect only relevant errors and healthy baseline; stop rollout if workload checks fail |
| Platform / security | Historical evidence missing after reboot | Report retention/access/collection uncertainty; use approved centralized evidence where available; request scoped access, never weaken journal permissions |

Trade-offs: more detailed logging aids diagnosis but consumes storage, CPU, bandwidth and operator attention; excessive detail increases privacy risk. Narrow queries minimize disclosure but may omit causal context. A structured log model reduces parsing ambiguity but still needs a schema, time correlation, source identity and independent metrics. A local journal may be excellent for host diagnosis yet inadequate for long-term fleet-wide compliance. Do not solve distributed telemetry, log aggregation or alerting architecture here; reuse these fundamentals in subsequent engineering modules.

## 11. Independent practice — attempt before requesting solutions

Use new invented records and no real log input. For guest questions, write a plan if the required environment is unavailable. Do not run additional commands on the host to answer these exercises. Do not look at the guided model's expected lists while designing your own cases.

1. Draw the collection architecture from a service stdout stream to a stored entry and bounded query. Identify three possible collection gaps.
2. Given an invented service name occurring in two user managers and a system manager, propose selectors and evidence that distinguish the intended source. Explain what a raw field match can miss.
3. Construct an eight-entry fixture with two recorded boots and a previous failure; predict the records selected by current boot and by an explicit old boot ID. Discuss a missing boot.
4. Design a priority test containing levels 2, 4, 5 and 7 plus an absent priority field. Predict threshold and exact-range outcomes.
5. Calculate two UTC-to-local conversions (one crossing midnight) and two microsecond-to-second differences. State when monotonic evidence is required.
6. Choose a bounded query for a known synthetic incident spanning six minutes and one boot; justify your count and time bounds and how you would detect truncation.
7. Construct a synthetic record from a manager about a unit and one emitted by the unit itself; explain why their raw field matches differ.
8. Extend the synthetic model in a separate scratch context to test a third invocation and a missing field, without reading actual journals; write expected results before testing.
9. Explain why status 0 with no records and status 1 with a missing boot should not be collapsed into a single healthy outcome. Design a producer-status-safe pseudocode workflow.
10. Given a 90-second log burst at 80 events/s and mean payload 240 bytes, estimate decimal payload volume. Identify why that is not actual journal disk use.
11. Create an invented sensitive log record; design a redacted evidence entry retaining diagnostic meaning without revealing credentials or personal identifiers. Do not use a real secret.
12. Design a supervised guest procedure to identify one known success marker and one failure marker; include manager result, actual priority, boot and invocation evidence, exact cleanup and fallback if journal unavailable.
13. Write a short incident decision memo for an inference worker that is active after restart but missing its expected marker. Separate facts, hypotheses, limitations, next authorized test and escalation criteria.

## 12. Evidence, mastery and handoff

Keep a record of what you actually observed, not just what the example predicted. Use this schema for each approved query or simulation; keep identifiers synthetic or redact them for real authorized evidence.

| Evidence item | Learner record |
|---|---|
| Environment and tool versions | |
| Evidence type D/I/S/E/P, safety class R/F/V | |
| Authorized source, scope, boot and invocation (sanitized) | |
| Exact command/options and intended time window with zone | |
| Expected record IDs / marker and actual matches | |
| Exit status and diagnostic summary | |
| Number of returned records and known limits | |
| Correlated manager and workload result | |
| Gaps, hypotheses, confidence and next authorized step | |
| Fixture cleanup/restoration evidence | |

Proposed lesson rubric (20 points, instructor may align to module policy): journal architecture and field interpretation 4; scope, boot and time selection 4; priority, output and status semantics 4; actual/synthetic evidence separation and correlation 4; security, permissions and retention reasoning 4. Suggested theory/model gate 16/20 with no safety-critical mistake; any unsafe scope broadening, secret disclosure, fabricated evidence or conflation of simulation with live evidence requires remediation irrespective of score. Positive live user/system journal competency is a separate mandatory guest gate when applicable: one known marker and one known failure located and correlated, missing/wrong selector explained, bounded evidence preserved, cleanup verified. Pending guest work cannot be marked complete by a high theory score. No learner results are prefilled.

Explain without notes: why warning threshold can hide a failure marker; why `-u` and `_SYSTEMD_UNIT=` are different; why current boot and previous retained boot are distinct; why zero matches does not prove healthy; why journal timestamps and time-zone display are not proof of clock synchronization; why a structured journal is not a complete security audit. If any explanation is weak, revise Sections 3–8 and repeat the bounded model.

**Next learning file:** [Lesson 30 — var/log, logs, logrotate and retention](30-var-log-logs-logrotate-and-retention.md). Reuse the distinction between stored records, visibility and retention; learn file-based rotation without altering system logs. [Lesson 33](../SC07-Scheduled-Jobs-Time-and-Host-Configuration/33-system-time-timedatectl-and-chrony-awareness.md) extends time reasoning; [Lesson 37](../SC09-System-Security-Secrets-and-Mandatory-Access-Control/37-ssh-key-file-permissions-and-local-secrets-hygiene.md) extends secret hygiene; [Lesson 38](../SC10-Backups-Synchronization-and-Restore/38-backup-copy-rotation-restore-and-verification.md) extends recovery. Reuse these observations in [Lab 06](../Labs/06-systemd-service-status-and-journal-investigation.md) and [Project 02](../Projects/02-local-service-operations-and-log-retention-runbook.md). Record progress in [learning notes](../learning-notes.md) and consult [mastery assessment](../mastery-assessment.md) when available. Future links intentionally follow the original project tree; their contents must not be assumed authored or approved yet.
