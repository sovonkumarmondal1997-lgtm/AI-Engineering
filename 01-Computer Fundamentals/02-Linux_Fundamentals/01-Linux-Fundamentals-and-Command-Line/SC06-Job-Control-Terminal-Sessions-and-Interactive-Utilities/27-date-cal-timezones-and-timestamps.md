# 27 — Date, cal, Time Zones, and Timestamps

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `01-Linux-Fundamentals-and-Command-Line/`  
**Subcategory:** `SC06-Job-Control-Terminal-Sessions-and-Interactive-Utilities/`

## 1. Purpose and learning objectives

An inference service records an error at midnight UTC. An engineer in India sees a log at 05:30, while another engineer in New York sees a record on the previous calendar day. These may describe the same instant. Without a shared time representation, incident analysis, dataset partitioning and experiment comparison become unreliable.

After this lesson, you should be able to:

- Distinguish an instant, a clock reading, a calendar date, a duration, a time zone and a locale.
- Use GNU `date` to inspect the current time and format fixed historical or future instants without changing the system clock.
- Interpret and convert Unix epoch seconds, including the epoch origin and negative values where supported.
- Apply `TZ`, UTC, numeric offsets and explicit input-zone information correctly.
- Explain how zone rules and daylight saving can produce repeated or nonexistent local times.
- Inspect a month using `cal` if available; distinguish a calendar grid from a timestamp.
- Produce consistent UTC timestamps and use status checks before writing a synthetic experiment log.
- Explain why wall-clock readings do not guarantee monotonic elapsed-time measurements, and why timestamps are not unique identifiers.

This lesson is about read-only time inspection and private synthetic logs. It does not configure clocks, synchronization services, operating-system time zones, package installation, scheduled jobs or production monitoring.

## 2. Prerequisites and study method

| Prior lesson | Knowledge reused |
|---|---|
| [04 — Command syntax and exit status](../SC01-Linux-Architecture-Environment-and-Command-Basics/04-command-syntax-options-arguments-and-exit-status.md) | Options, operands and success checks. |
| [05 — Command help](../SC01-Linux-Architecture-Environment-and-Command-Basics/05-help-man-info-apropos-whatis-and-command-help.md) | Installed utility documentation. |
| [09 — Temporary workspaces](../SC02-Filesystem-Navigation-and-Safe-File-Operations/09-mkdir-rmdir-touch-and-mktemp.md) | Private synthetic workspace. |
| [12 — Metadata and paths](../SC02-Filesystem-Navigation-and-Safe-File-Operations/12-file-stat-readlink-and-realpath.md) | File modification time versus application event time. |
| [13 — Command discovery](../SC03-Command-Resolution-Expansion-and-Quoting/13-which-type-command-whereis-and-path.md) | Check actual utility availability. |
| [15 — Quoting](../SC03-Command-Resolution-Expansion-and-Quoting/15-single-double-quotes-escaping-and-whitespace.md) | Preserve a date string or format as one argument. |
| [17 — Redirection](../SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/17-redirection-append-here-documents-and-here-strings.md) | Safe output destinations and noclobber. |
| [19 — Status and chaining](../SC04-Standard-Streams-Redirection-Pipes-and-Command-Chaining/19-exit-status-and-command-chaining-and-or-semicolon.md) | Gate dependent actions. |
| [20 — Shell environment](../SC05-Shell-Environment-Configuration-and-Productivity/20-shell-variables-export-env-printenv-and-unset.md) | One-command environment overrides. |
| [21 — PATH, HOME and locale](../SC05-Shell-Environment-Configuration-and-Productivity/21-path-home-shell-and-locale-configuration.md) | Locale precedence. |
| [24 — Substitution and arithmetic](../SC05-Shell-Environment-Configuration-and-Productivity/24-command-substitution-and-arithmetic-expansion.md) | Capture output and calculate bounded integer differences. |

Required roadmap prerequisites are 04, 20 and 21; the other links are reuse points. Apply Stage 0 operating-system, numeric-representation and file-metadata knowledge. Review the Stage 1 admission and safe-command policies. Predict the instant, display zone, output format, expected status and side effects before executing each experiment. The outputs in this lesson are **expected examples**, not measurements of your machine. Fixed dates are deliberately synthetic and independent of today's date.

## 3. Mental model — one instant, many representations

### 3.1 How time reaches a command

A computer maintains time through operating-system timekeeping. Hardware timing sources, boot-time initialization and clock synchronization may contribute to that state. The Linux kernel exposes clocks through interfaces such as `clock_gettime`; a user-space utility can read the real-time clock and convert its value into calendar fields using time-zone rules and a formatting library. This is a conceptual model, not a promise that every invocation uses a particular syscall (some reads may use a kernel-provided user-space fast path).

```text
Hardware timing / synchronization inputs
                   |
            OS timekeeping
                   |
            wall-clock instant
                   |
         date / user-space conversion
             /               \
     zone rules (TZ)       locale / format
             \               /
              printable timestamp
```

| Concept | Meaning | Example |
|---|---|---|
| Instant | Point on a timeline | 2026-12-05 00:00:00 UTC |
| Wall clock | System's estimate of civil time | Clock may be corrected |
| Unix timestamp | Numeric representation on the POSIX-style epoch scale | `1796428800` seconds |
| Calendar date | Civil year, month and day | 2026-12-05 in UTC |
| Local time | Calendar fields under zone rules | 05:30 in Kolkata at that instant |
| UTC offset | Difference between local representation and UTC | `+05:30` |
| Time zone | Rules mapping instants to local time, potentially changing by date | `Asia/Kolkata` |
| Locale | Language and presentation conventions | C locale or installed localized month names |
| Duration | Interval between two points | 90 seconds |

Changing representation does not move the instant. Changing locale does not select a time zone. Changing a time-zone environment variable does not set the kernel clock.

### 3.2 UTC, Unix time and precision

UTC is the usual reference for interoperable operational timestamps. Unix/POSIX-style time uses the epoch at 1970-01-01 00:00:00 UTC. Under ordinary Linux/POSIX time conventions, days count as 86,400 seconds and leap seconds are not individually counted on this scale. This is not a count of every physical SI second elapsed through historical leap seconds.

```text
1969-12-31 23:59:59 UTC  ->          -1
1970-01-01 00:00:00 UTC  ->           0
1970-01-01 00:01:00 UTC  ->          60
1970-01-02 00:00:00 UTC  ->       86400
2026-12-05 00:00:00 UTC  ->  1796428800
```

Negative timestamps and large future dates depend on representation and implementation limits. A signed 32-bit seconds representation reaches its maximum at 2147483647 (2038-01-19 03:14:07 UTC); that is not a universal modern Linux limit. A system with wider time representations can support later dates.

Keep units explicit. Seconds and milliseconds differ by a factor of 1000: `1796428800 s` corresponds to `1796428800000 ms`. More digits do not guarantee greater accuracy; a nanosecond-formatted field does not prove the clock was accurate to one nanosecond. Do not guess timestamp units from magnitude alone; follow the source schema.

### 3.3 Wall clock versus elapsed time

Linux `CLOCK_REALTIME` represents wall-clock time and can jump due to adjustments. NTP-style synchronization can also change its rate. Linux `CLOCK_MONOTONIC` is designed not to go backwards, but successive readings may be equal and it generally excludes suspend time. Use the appropriate monotonic timer for elapsed-time measurements; detailed performance timing is deferred to the performance module.

For a fictional trace, two readings of 100 and 190 seconds differ by 90 seconds. If a clock correction occurs between measurements, the wall-clock difference need not equal the actual elapsed duration. A wall clock also cannot establish a total causal order between different hosts. Use request/run identifiers and sequence evidence alongside timestamps.

## 4. GNU date — inspect and format

### 4.1 Safe inspection forms

| Form | Meaning |
|---|---|
| `date` | Current wall-clock display in the active zone and locale. |
| `date -u` | Display in UTC. |
| `date '+%F %T %z'` | Select explicit date, time and offset fields. |
| `date +%s` | Current epoch seconds on GNU date. |
| `date -d '@0' '+%F %T %Z'` | GNU parsing of a fixed epoch instant; display in selected zone. |
| `date -d '2026-12-05 00:00:00 UTC' +%s` | Convert explicit civil-time input to epoch seconds. |
| `TZ=Asia/Kolkata date -d '@0' '+%F %T %z'` | Display the same instant using a named zone. |

`date -d` parses and displays; it does not set the clock. Use only the demonstrated display forms. GNU date also has clock-setting interfaces; never invoke them in this lesson, including bare numeric date operands. Do not use elevated privileges or change `/etc/localtime`, `/etc/timezone`, synchronization settings or system services. Check `date --help`, `man date` and `info coreutils 'date invocation'` where available. GNU/BSD/BusyBox option support is not identical.

### 4.2 Output format fields

The leading `+` marks an output format operand. The percent directives below belong to `date`, not Bash. Quote the entire operand, especially if it contains spaces or shell metacharacters.

| Directive | Meaning | Fixed UTC example |
|---|---|---|
| `%Y` | Calendar year | 2026 |
| `%m`, `%d` | Month and day | 12, 05 |
| `%H`, `%M`, `%S` | Hour (24h), minute, second | 00, 00, 00 |
| `%F` | Date equivalent to `%Y-%m-%d` | 2026-12-05 |
| `%T` | Time equivalent to `%H:%M:%S` | 00:00:00 |
| `%s` | Epoch seconds (GNU) | 1796428800 |
| `%z` | Numeric UTC offset, without colon | +0000 |
| `%:z` | Numeric UTC offset, with colon (GNU extension) | +00:00 |
| `%Z` | Zone abbreviation/name, not necessarily unique | UTC (in the UTC example) |
| `%a`, `%b` | Locale-dependent abbreviated weekday and month | Sat, Dec in C locale |
| `%N` | Nanosecond field (GNU extension) | 000000000 for a whole-second fixed instant |
| `%%` | Literal percent sign | % |

Remember `%m` is month, `%M` is minute. `%Y` is calendar year; ISO week-numbering years can differ near the year boundary, so do not substitute week-year fields without a specific contract.

For machine-oriented logs, `date -u '+%Y-%m-%dT%H:%M:%SZ'` emits a UTC timestamp with second precision. The final `Z` is a literal UTC designator, so use it only when the representation is actually UTC. If preserving local time, include a numeric offset, e.g. `+%FT%T%:z`. An offset describes the instant's relationship to UTC; it does not contain a named zone's historical or future rules.

## 5. Time zones, locale and calendar inspection

### 5.1 Named zones and temporary settings

Named zones such as `Asia/Kolkata` and `America/New_York` are generally provided by installed zoneinfo data. Rules can change with law and database updates. In a typical GNU/Linux system, applications use the system's default zone (often `/etc/localtime`) unless an environment override or application configuration supplies another. GNU `date` honors `TZ`; `TZ=UTC0` specifies fixed zero offset under POSIX-style TZ syntax. `TZ=UTC` is the roadmap's UTC example and is supported in the intended environment. Check local support, especially for named zones. An invalid zone can silently fall back to an unintended display; success alone is not zone validation.

```text
Instant: 2026-12-05T00:00:00Z
     |-- UTC              2026-12-05 00:00:00 +0000
     |-- Asia/Kolkata     2026-12-05 05:30:00 +0530
     `-- America/New_York 2026-12-04 19:00:00 -0500
```

With offset +05:30, local display = UTC + 5 × 3600 + 30 × 60 seconds = UTC + 19,800 seconds. An offset of -05:00 subtracts 18,000 seconds. The previous-day result is not a different event. Do not manually apply one fixed offset to a named zone across all dates.

A zone-less input string is interpreted under applicable default rules. To avoid ambiguity, specify UTC or a numeric offset in the *input* and choose the desired output zone separately. `LC_ALL=C` makes the examples independent of installed language formatting; it does not itself set UTC. `LC_TIME` controls date/time language and conventions unless a higher-priority locale setting overrides it (lesson 21).

### 5.2 Daylight-saving ambiguity

Under the installed rules for New York, the local 01:30 on 2026-11-01 occurs twice:

| UTC instant | Local display |
|---|---|
| 2026-11-01 05:30:00 UTC | 01:30:00 -0400 (EDT) |
| 2026-11-01 06:30:00 UTC | 01:30:00 -0500 (EST) |

The instants differ by 3600 seconds. During a spring-forward transition, some local clock readings do not exist. A parser may reject, normalize or choose an interpretation for ambiguous/nonexistent values according to its rules. Do not rely on guessing. Prefer explicit offsets or UTC for event ingestion; retain source zone information when business rules depend on local civil time. Abbreviations such as IST are ambiguous internationally; use named zones and numeric offsets.

### 5.3 Calendar inspection with cal

`cal` provides a human-readable calendar, not a timestamp or duration calculation. With no operands it normally displays the current month; `cal 12 2026` requests December 2026. `cal 2026` normally requests the full year. Inspect `man cal` for the installed implementation; flags and week layout vary between util-linux and BSD-derived versions. Historic calendar-reform behavior also differs. Never assume a grid has fixed columns or is a machine-readable data contract. If unavailable, perform the documented calendar activity and mark live verification pending. Do not install it for this exercise.

Illustrative Sunday-first modern Gregorian layout (spacing/highlighting may differ):

```text
    December 2026
Su Mo Tu We Th Fr Sa
       1  2  3  4  5
 6  7  8  9 10 11 12
13 14 15 16 17 18 19
20 21 22 23 24 25 26
27 28 29 30 31
```

A daily partition or business deadline still needs an explicit zone and policy. A local day may not be 24 elapsed hours during a clock transition.

## 6. Laboratory admission and standard fixture

Use the admitted normal-user GNU/Linux Bash lab from lesson 02, not a production system, shared host mount or privileged shell. Confirm effective UID is nonzero, `$HOME` is the authorized physical Linux home (not a symlink), and tools are trusted. Use a dedicated lab shell with known startup configuration; do not source unknown configuration files. Before each independent experiment, create a fresh private directory. Stop on any unexpected status or path; inspect files before cleanup. The convention is not a security sandbox.

Preflight (read-only):

```bash
id -u
bash --version
command -v date
date --version
command -v cal || printf '%s\n' 'cal unavailable: documented exercise only'
locale -a
```

Check `/usr/share/zoneinfo/Asia/Kolkata` and `/usr/share/zoneinfo/America/New_York` are readable before named-zone exercises; if your installation stores zone data differently, use the approved documentation and verify the appropriate rules. If unavailable, record the expected table and leave named-zone live checks pending. UTC exercises remain independent.

```bash
umask 077
lab=$(mktemp -d -- "$HOME/linux-cli.XXXXXXXX") && cd -- "$lab" && pwd -P
```

Only after success and physical-path verification, initialize the standard synthetic fixture. Stop if any command fails.

```bash
mkdir -- input output logs
printf 'alpha\nbeta\ngamma\n' > input/sample.txt
printf 'one\n' > 'input/with space.txt'
printf 'hidden\n' > input/.hidden
printf 'dash\n' > input/-note.txt
```

Check these are the expected regular non-symlink files, with private permissions. `output/` and `logs/` must be empty. All experiments below are independent. Recreate the fixture rather than rerunning write commands against existing logs. Read-only activities still use the same admission boundary.

## 7. Guided practical experiments

### Experiment 1 — Roadmap baseline

Predict which outputs vary with current time, which are fixed and what happens when `cal` is unavailable.

```bash
date -u '+%Y-%m-%dT%H:%M:%SZ'
date +%s
TZ=UTC date -d '@0' '+%Y-%m-%d %H:%M:%S %Z'
if command -v cal >/dev/null; then cal 12 2026; fi
```

Expected: current UTC timestamp and current integer epoch seconds (separate reads, not necessarily identical to the second); `1970-01-01 00:00:00 UTC`; calendar only if available. A skipped branch does not establish calendar mastery. Observe status immediately when executing each command individually.

### Experiment 2 — Fixed formatting and units

```bash
LC_ALL=C date -u -d '@1796428800' '+%F %T %z %Z'
LC_ALL=C date -u -d '@1796428800' '+%a %b %d %Y %%'
LC_ALL=C date -u -d '@1796428800' '+%s %N'
```

Expected lines: `2026-12-05 00:00:00 +0000 UTC`, `Sat Dec 05 2026 %`, `1796428800 000000000`. Identify month vs minute and whole-second vs nanosecond field. The input integer is seconds, not milliseconds.

### Experiment 3 — Epoch conversion and round trip

```bash
(
  stamp=$(LC_ALL=C date -u -d '2026-12-05 00:00:00 UTC' +%s) || exit 1
  printf 'epoch=%s\n' "$stamp"
  LC_ALL=C date -u -d "@$stamp" '+%FT%TZ'
)
```

Expected: `epoch=1796428800`, then `2026-12-05T00:00:00Z`. Explain why the `@` prefix denotes epoch input instead of a civil-date string. The guard prevents decoding failed output. This uses trusted fixed input; lesson 24 covers validation of arbitrary numeric text.

### Experiment 4 — Epoch boundaries

```bash
LC_ALL=C date -u -d '@-1' '+%FT%TZ'
LC_ALL=C date -u -d '@86400' '+%FT%TZ'
LC_ALL=C date -u -d '@2147483647' '+%FT%TZ'
LC_ALL=C date -u -d '@2147483648' '+%FT%TZ'
```

Expected on a supporting GNU/Linux time representation: `1969-12-31T23:59:59Z`, `1970-01-02T00:00:00Z`, `2038-01-19T03:14:07Z`, `2038-01-19T03:14:08Z`. The final two differ by one second. A failure on a narrower representation is evidence of a compatibility limit, not permission to change system settings.

### Experiment 5 — One instant in three zones

Run if both named zone files are readable; otherwise use the documented table in section 5.1.

```bash
LC_ALL=C TZ=UTC0 date -d '@1796428800' '+%F %T %z %s'
LC_ALL=C TZ=Asia/Kolkata date -d '@1796428800' '+%F %T %z %s'
LC_ALL=C TZ=America/New_York date -d '@1796428800' '+%F %T %z %s'
```

Expected, with the stated rules:

```text
2026-12-05 00:00:00 +0000 1796428800
2026-12-05 05:30:00 +0530 1796428800
2026-12-04 19:00:00 -0500 1796428800
```

Observe the identical epoch and different local dates. Verify the numeric offsets; do not trust an abbreviation alone.

### Experiment 6 — Input offsets and temporary overrides

```bash
(
  export TZ=UTC0 LC_ALL=C
  date -d '2026-12-05 05:30:00 +0530' '+%FT%TZ %s' || exit 1
  TZ=Asia/Kolkata date -d '2026-12-05 00:00:00 UTC' '+%FT%T%:z' || exit 1
  printf 'parent-zone=%s\n' "$TZ"
  date -d '2026-12-05 05:30:00' '+%FT%TZ %s'
)
```

Expected if the named zone is available:

```text
2026-12-05T00:00:00Z 1796428800
2026-12-05T05:30:00+05:30
parent-zone=UTC0
2026-12-05T05:30:00Z 1796448600
```

The first and last civil input strings differ only in zone specification; their instants differ by 19,800 seconds. The one-command override leaves the enclosing subshell's TZ unchanged, and the entire subshell leaves the learner's parent environment unchanged.

### Experiment 7 — Repeated local hour

Run only with the named New York zone available.

```bash
LC_ALL=C TZ=America/New_York date -d '2026-11-01 05:30:00 UTC' '+%F %T %z %s'
LC_ALL=C TZ=America/New_York date -d '2026-11-01 06:30:00 UTC' '+%F %T %z %s'
```

Expected:

```text
2026-11-01 01:30:00 -0400 1793511000
2026-11-01 01:30:00 -0500 1793514600
```

Explain why a bare local timestamp cannot distinguish these events. Compute the epoch difference and verify it equals 3600 seconds. This tests conversion of unambiguous UTC inputs, not a parser's policy for ambiguous local inputs.

### Experiment 8 — Calendar availability and weekday check

```bash
if command -v cal >/dev/null; then
  LC_ALL=C TZ=UTC0 cal 12 2026
else
  printf '%s\n' 'cal unavailable: use the documented calendar grid'
fi
LC_ALL=C date -u -d '2026-12-01 00:00:00 UTC' '+%F %A'
LC_ALL=C date -u -d '2026-12-31 00:00:00 UTC' '+%F %A'
```

Expected: a December 2026 calendar if available, otherwise the explicit fallback message; Tuesday for December 1 and Thursday for December 31. Compare section 5.3. The two weekday queries cross-check the calendar endpoints but do not exercise `cal`. If available, record its implementation and the actual first weekday/layout separately.

### Experiment 9 — Invalid input and guarded processing

```bash
(
  if stamp=$(LC_ALL=C date -u -d '2026-02-30 00:00:00 UTC' +%s 2> logs/invalid.err); then
    printf 'unexpected timestamp=%s\n' "$stamp"
    exit 1
  else
    rc=$?
    printf 'parse-failed status=%s\n' "$rc"
    test -f logs/invalid.err && test -s logs/invalid.err || exit 1
  fi
)
```

Expected: `parse-failed status=1` for GNU date 9.7; the private diagnostic file is nonempty and no accepted timestamp is produced. Exact wording can vary. The diagnostic redirection is inside the substitution, as required by lesson 24. The demonstration wrapper returns success only if the expected failure and its diagnostic are observed; it does not pretend the original parse succeeded.

### Experiment 10 — Integrated timestamped experiment log

Use one fixed instant and one trusted run ID. The fixed timestamp makes byte-for-byte replay possible. In actual applications, a captured current timestamp would represent the time of that capture; a timestamp alone is not evidence that the experiment completed.

```bash
(
  set -o noclobber
  stamp=$(LC_ALL=C date -u -d '@1796428800' '+%FT%TZ') || exit 1
  records=$(wc -l < input/sample.txt) || exit 1
  printf '%s run=%s records=%s\n' "$stamp" demo-001 "$records" > logs/run.log || exit 1
  cat -- logs/run.log
)
```

Expected output and log content (including one final newline): `2026-12-05T00:00:00Z run=demo-001 records=3`. Expected 44 bytes. Check `wc -c` on the file as a supervised verification recipe. Repeat only this experiment's block in the same unchanged fixture as a deliberate overwrite-refusal test; expect nonzero status and original bytes preserved. For a missing-source test, use a fresh fixture and temporarily rename only `input/sample.txt` to `input/sample.saved` after verifying the destination is absent. Expect nonzero status and no `logs/run.log`; restore the exact synthetic source before cleanup. Do not apply this procedure to real logs or datasets.

The line count is a property of this known newline-delimited fixture, not a general count of records in arbitrary formats. Noclobber here is protection against ordinary existing regular files, not a defense against hostile filesystem changes or a transactional publication guarantee.

## 8. Troubleshooting, safety and compatibility

| Symptom | Likely cause | Safe verification or response |
|---|---|---|
| UTC and local show different dates | Offset crosses midnight | Compare fixed epoch values and numeric offsets. |
| Minute appears where month belongs | `%M` and `%m` confused | Read format fields; test fixed input. |
| A local timestamp ends in `Z` | Literal marker added without UTC | Use `-u` for Z output; otherwise use explicit offset. |
| Same local time occurs twice | DST fallback or other rule change | Use original offset/epoch; retain named zone. |
| Time appears thousands of years away or fails | Milliseconds interpreted as seconds | Consult schema and convert using verified units. |
| Unrecognized named zone seems to succeed | Missing/invalid zone data, implementation fallback | Verify available data and expected offset at fixed instant. |
| Format differs between hosts | Locale, implementation, zone database or clock configuration | Record versions, explicit format, zone and locale. |
| `date -d` or `%:z` unsupported | Non-GNU implementation | Inspect local manual; translate only in a separately verified environment. |
| `cal` not found | Optional utility absent | Use documented grid; leave live check pending. |
| Local days are not all 24 elapsed hours | Civil zone transition | Use explicit calendar semantics or elapsed-time APIs as appropriate. |
| Negative apparent elapsed time | Clock correction or mixed hosts/units | Use monotonic measurements for durations; investigate synchronization separately. |
| Existing output refused | Noclobber protected earlier evidence | Inspect and retain it; use a new workspace. |

Do not use real secrets, sensitive incident logs, personal calendar data, privileged time changes, or unrestricted input to a date parser in these exercises. If a clock or zone appears misconfigured, record evidence and refer the issue to the authorized administrator. Avoid blindly copying a free-form input parser into automation; validate against an explicit schema and handle parse failure before publishing output. `date` can parse many relative expressions, but these depend on the reference clock and zone; avoid them in deterministic fixtures. BSD/macOS and BusyBox may use different parsing flags and supported directives. Read the installed manuals instead of assuming a substitute command is equivalent.

## 9. Engineering applications and trade-offs

| Application | Recommended contract | Trade-off / failure boundary |
|---|---|---|
| ML experiment logs | UTC text timestamp, run ID, dataset/version evidence | Readable UTC is not a unique run identifier or proof of reproducibility. |
| Distributed incident analysis | Preserve event time, offset/source zone if relevant, request ID and ingestion time | Host clock skew and buffering affect apparent order. |
| Data pipelines | Declare event-time schema, units and partition-zone policy | UTC partitions and local business-day partitions are different contracts. |
| AI inference benchmarking | Wall-clock UTC for event correlation; monotonic timer for latency | Timestamp subtraction can misstate elapsed time. |
| Automation / CI | Explicit format and locale, fixed input in tests, check status before writing | GNU options may require a declared toolchain. |
| Artifact naming | Timestamp plus independent run ID; refuse overwrites | Second-resolution names collide under concurrency. |

For fixed-width UTC timestamps with equal precision in the same year-width convention, lexical ordering corresponds to chronological order for the ordinary dates used here. This is not true in general for mixed offsets, variable precision or inconsistent formats. Normalize before comparison; do not silently discard offset or precision from source records.

Worked trace: an event at `2026-12-05T00:00:00Z` and another at `2026-12-05T00:01:30Z` have epoch values 1796428800 and 1796428890. Their difference is 90 seconds on the epoch scale. Treat it as an apparent event-time difference, not measured model latency. A source reporting the same instant in milliseconds would multiply its seconds by 1000; a consumer must know that contract before comparing them.

## 10. Independent practice

Attempt independently before consulting the guided examples again. Use fresh fixtures, make predictions, record actual output/status, explain failures and clean up. No real clock changes are permitted.

1. Produce a current UTC log timestamp and a current epoch reading. Explain why they may not correspond to the same second.
2. Choose a different fixed date, format it with year, month, day, hour, minute, second and numeric offset, then verify its epoch round trip.
3. Convert a fixed small negative epoch value and explain the meaning of the sign.
4. Render one fixed instant in UTC and two available named zones. Include an example that crosses midnight; compare the epoch values.
5. Design an experiment demonstrating that a temporary `TZ` change does not persist in its caller. Record before/after state without dumping unrelated environment variables.
6. Investigate a different known DST transition using verified installed rules. Compare two explicit UTC inputs and explain local-clock ambiguity or discontinuity; document if the zone is unavailable.
7. Inspect February in a leap year using `cal` if installed. Verify the first and last weekdays with fixed `date` queries. If missing, provide an explicitly documented grid and leave live mastery pending.
8. Select an invalid civil date and design a guarded capture with a private diagnostic file. Show that no acceptance marker is written.
9. Given two synthetic event-time fields whose declared units differ, normalize their units and calculate the apparent difference. Explain why a monotonic timer is needed for benchmark latency.
10. Design a timestamped local run-log contract with fixed replay input, unique run ID, explicit format/zone, status checks and overwrite refusal. Verify exact bytes and a controlled missing-source failure using your own synthetic files.

## 11. Evidence, explicit cleanup and mastery gate

Record the Bash and date versions, relevant zone-data version if discoverable through authorized local inventory, available calendar utility, synthetic fixture identity, each predicted and actual result, immediate status, and any deviations. Distinguish documented from observed output. For named-zone tests include zone, explicit offset and epoch; for the calendar exercise record live or documented-only. Retain sanitized notes outside the disposable workspace using the approved learning-evidence process. Do not share personal machine identifiers or logs.

Cleanup for the guided experiments: verify the saved physical lab directory and that the inventory contains only the original fixtures and any expected `logs/invalid.err` or `logs/run.log`. If you performed the missing-source variant, restore the original synthetic source first. Stop on unexpected files or links. The following is for the exact guided fixture, not arbitrary independent exercise outputs. Remove any additional independent synthetic files by their exact verified names before directory removal. `rm -f` below is restricted to the two named optional log files; it tolerates their absence. Do not use recursive removal.

```bash
rm -f -- logs/invalid.err logs/run.log &&
rm -- input/sample.txt 'input/with space.txt' input/.hidden input/-note.txt &&
rmdir -- input output logs &&
cd -- "$HOME" &&
rmdir -- "$lab"
```

Verify success and absence of the exact lab path. If any command fails, stop and inspect; do not broaden deletion. Close the dedicated shell after evidence collection.

| Gate | Required demonstration |
|---|---|
| Conceptual | Explain instant, zone, offset, locale, epoch, wall clock and monotonic clock without notes. |
| Core practical | Format, round-trip, and compare a fixed instant with explicit UTC and available local zones; check statuses. |
| Compatibility | Explain GNU-specific syntax and optional `cal`; record a real calendar grid if available, otherwise mark that live gate pending. |
| Engineering | Construct and verify a timestamped synthetic log; handle invalid input and overwrite refusal. |
| Safety | No privileged actions, system clock/zone changes, unauthorized files or secret data; explicit cleanup verified. |
| Transfer | Explain DST ambiguity, unit mismatch, clock adjustment and collision risks using a new scenario. |

All applicable gates must pass; never average away a safety failure. Remediate incorrect predictions and rerun on a fresh fixture. Unavailable utilities/zone data leave the corresponding live gate pending; documentation exercises are useful but do not substitute for actual execution. Do not claim mastery until required evidence is reviewed.

## 12. Key takeaways and next lesson

- The system clock supplies an estimated instant; zone rules and locale determine its presentation.
- GNU `date` can format and convert instants without setting the clock; make input zone, output zone and units explicit.
- `cal` is an optional human calendar view, not an elapsed-time tool.
- Use UTC for interoperable logs, preserve source context where needed, and verify successful parsing before writing results.
- Wall-clock time can jump; latency requires appropriate monotonic measurement.

Next: [28 — printf, echo, read, and terminal input](28-printf-echo-read-and-terminal-input.md). Reuse fixed-format logging and argument-boundary principles; the next lesson explains output formatting and input handling in detail.
