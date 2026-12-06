# 26 — dmesg, journalctl, Kernel and Hardware Errors

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `05-Linux-Performance-Monitoring-and-Troubleshooting/`  
**Subcategory:** `SC05-Hardware-Inventory-Kernel-Errors-and-Device-Health/`  
**Study sequence:** Original lesson 26; scheduled file 20 of 66.  
**Level:** Beginner to advanced foundational Linux operations.

## 1. Purpose, prerequisites and outcomes

Imagine an AI training worker that periodically stops making progress while saving checkpoints. CPU usage drops, the application reports a write timeout, and a kernel message appears near the same time. Is a physical disk failing? Not necessarily. A storage controller, network-backed volume, virtual host, filesystem, application timeout or a failing device could contribute. This lesson teaches you to turn these observations into a defensible incident timeline without mistaking a warning for a diagnosis.

Reuse the Stage 0 system-boot, memory, hardware and virtualization foundations; Module 02 owns systemd service administration and the lesson `29-journalctl-filtering-boot-unit-time-and-priority.md`. Do not redesign units, log rotation or permissions here. Review shell pipeline exit statuses and UTC timestamps from Module 01.

| Previous lesson | Reuse here |
|---|---|
| [02 — Measurement baselines](../SC01-Performance-Fundamentals-and-System-Baselines/02-measurement-baselines-units-sampling-and-observer-overhead.md) | Evidence labels, scope, sampling and time |
| [03 — Uptime, load and pressure](../SC01-Performance-Fundamentals-and-System-Baselines/03-uptime-w-load-average-and-linux-pressure.md) | Boot-relative observations and pressure |
| [10 — Memory and swap](../SC03-CPU-Memory-and-System-Activity-Monitoring/10-free-available-memory-page-cache-and-swap.md) | Memory pressure versus capacity |
| [14 — Historical metrics](../SC03-CPU-Memory-and-System-Activity-Monitoring/14-sar-system-activity-and-historical-metrics.md) | Historical availability and retention |
| [15 — Device I/O](../SC04-Storage-IO-Open-Files-and-File-Descriptors/15-iostat-device-latency-utilization-and-throughput.md) | Device mapping, latency and queues |
| [17 — Hardware inventory](17-lsblk-lspci-lsusb-and-hardware-inventory.md) | Device visibility and driver association |

By the end, independently explain the kernel buffer, severity and journal retention; distinguish boot-relative and wall-clock timestamps; collect bounded read-only evidence in an admitted VM; interpret representative hardware, driver and OOM events; construct a sanitized two-source incident timeline; propose competing hypotheses, safe next checks and escalation criteria. A denied collector is not a learning failure: execute the simulated route and retain the live gate as pending.

## 2. Internal mechanisms: from kernel event to diagnostic evidence

The kernel manages CPU scheduling, virtual memory, devices, filesystems and network interfaces. Kernel code and drivers can emit diagnostic messages, often through `printk()` or helper functions. A message is a report generated at a particular code path, not a complete record of everything happening on the computer. Applications separately emit logs describing their own observations.

```text
  Device / driver / kernel subsystem
                 |
           kernel message
                 v
       finite kernel log ring
         |                  |
    dmesg reads        journal collector (if present)
         |                  v
         |             journal storage
         |                  |
         v                  v
    current buffer     journalctl query
         |                  |
         +--------+---------+
                  v
       sanitized incident timeline <-- application log / metrics
```

The kernel log buffer holds a finite history; older records may be overwritten as newer ones arrive. `dmesg` normally accesses the kernel message interface (modern util-linux commonly uses `/dev/kmsg`, with the older syslog interface also supported). It is not a reader of all application logs. Its console-related and destructive options are not needed for diagnosis. Printing to a console and recording in the buffer are different operations; a message not printed to the console may still be recorded.

On a system with systemd-journald, the journal can collect kernel records, service output and other sources and attach structured metadata. Kernel logs can therefore appear in both tools. These are two representations of potentially the same underlying event, not two independent confirmations. An application error or independently measured device latency is a different evidence source. Journald may use volatile storage (typically `/run/log/journal`) or persistent storage (typically `/var/log/journal`); installation, configuration, rotation, storage availability and namespace determine the actual coverage. A directory existing does not prove that records were collected or that the caller can read them.

### 2.1 What happens during boot?

The kernel enumerates devices, initializes subsystems, matches drivers and exposes interfaces. Logs may include CPU initialization, memory-map information, filesystem mounting, storage-controller discovery, network-interface initialization and driver messages. These are diagnostic milestones. Seeing an initialization message does not verify later runtime access, application compatibility or sustained health. An informational driver message may be expected; missing messages may reflect log level, retention, architecture or firmware behavior.

Compare records only within a known boot unless intentionally reconstructing a cross-boot incident. The kernel ring normally describes the current kernel lifetime. Journals can retain previous boots if configured and retained. A VM or container may expose only a portion of the hardware or logging scope; container logs do not automatically provide host kernel evidence.

## 3. Kernel priorities and filter semantics

Lower numeric severity means higher priority in the conventional kernel/syslog scale. Severity is a producer-assigned classification, not a probability of hardware failure or business impact.

| Value | Name | Typical meaning |
|---:|---|---|
| 0 | emerg | Emergency condition |
| 1 | alert | Immediate attention |
| 2 | crit | Critical condition |
| 3 | err | Error |
| 4 | warning (warn in dmesg) | Warning |
| 5 | notice | Significant normal condition |
| 6 | info | Informational event |
| 7 | debug | Diagnostic detail |

Two commonly confused filters:

- `dmesg --level=err,warn` selects exactly error and warning levels (3 and 4), not all more severe messages. `--level=emerg,alert,crit,err,warn` explicitly selects all five; verify local support for shorthand such as `warn+` before using it.
- `journalctl -p warning` selects priorities 0 through 4; `-p err..warning` selects the inclusive range 3 through 4. `-k` limits the source to kernel transport. `-b` selects the current boot by default when used without an argument; `-b -1` selects the preceding available boot relative to the journal's boot list, not necessarily yesterday.

A filter can hide useful initialization and recovery context at info or notice level. Use narrow severity triage first, then request an authorized narrow time window without the priority filter when context is required. Never infer health solely from an empty filtered result. A message containing the word 'error' is not necessarily assigned error priority; text matching is not a substitute for source metadata.

## 4. Using dmesg safely

The examples below are read-only, but kernel logs themselves can disclose sensitive details. Run only after admission in section 8; otherwise study syntax without executing. Use a normal user, explicit scope and local help. Do not add elevated privileges when denied.

| Option / pattern | Purpose | Caution |
|---|---|---|
| `dmesg --version` | Tool version | Not an access test |
| `dmesg --level=err,warn` | Filter exact levels | Excludes critical, alert and emergency |
| `dmesg --level=emerg,alert,crit,err,warn` | Include 0–4 | Still excludes context |
| `dmesg -x` | Decode facility/priority | Not a hardware-health test |
| `dmesg --time-format=raw` | Boot-relative display | Record boot scope |
| `dmesg --time-format=iso` or `dmesg -T` | Converted civil time | Conversion may be inaccurate |
| `dmesg --since=... --until=...` | Time selection if supported | Depends on timestamp conversion |
| `... | tail -n 20` | Limit displayed lines | Does not limit underlying buffer read |

`-T` uses a conversion to wall-clock time. Suspend/resume and time corrections can make earlier converted timestamps inaccurate. The native relative timestamp is often preferable for ordering events within the same boot; do not pretend it is a globally synchronized clock. A raw timestamp of 125.200 seconds is an elapsed-style kernel timestamp, not 00:02:05.200 UTC. `dmesg --level` and `--time-format` availability varies by implementation (for example, a minimal BusyBox environment). Consult `man dmesg` and the installed version.

Avoid `dmesg -w` in this lab (unbounded follow), `-c` or `-C` (clears messages), `-n` (changes console level), `-D`/`-E` (changes console printing), and `--noescape` (disables normal escaping). Never write to `/dev/kmsg` or alter `kernel.dmesg_restrict`. Reading `/proc/kmsg` directly is not a substitute for a bounded non-destructive query.

### 4.1 The pipeline status trap

In Bash, `dmesg ... | tail -n 20` may report the last command's success even when dmesg failed. Save the entire `PIPESTATUS` array immediately after the pipeline, before running another command. A successful tail does not imply permission to read the ring. `set -o pipefail` is also useful for detecting a failed pipeline, but individual statuses are more informative. The practical below captures both statuses and keeps partial output private.

## 5. Using journalctl for kernel evidence

| Command (admitted private VM only) | Interpretation |
|---|---|
| `journalctl -k -b -p warning -n 20 --no-pager` | Last up to 20 matching entries in this boot, priorities 0–4 |
| `journalctl -k -b -n 20 --no-pager -o short-monotonic` | Boot-relative journal presentation |
| `journalctl -k -b -n 20 --no-pager --utc -o short-iso-precise` | UTC display with fine timestamp precision |
| `journalctl -k -b -1 -n 20 --no-pager` | Previous retained boot, if available |
| `journalctl --list-boots --no-pager` | Retained boot coverage (inspect privately) |
| `journalctl -k -b --since "$start" --until "$end" -n 20 --no-pager --utc -o short-iso-precise` | Explicit incident bounds; last matching records only |

Define `start` and `end` from the actual incident, using explicit timestamps with UTC designations accepted by the local version, e.g. `2026-01-01 10:00:00 UTC` (illustrative only). Do not run an unrestricted query simply because the command is installed. `--utc` changes display, not the meaning of a timestamp input lacking its timezone. A final `-n 20` truncates the window's result; it is not evidence that there were only 20 records. Do not use `--follow`, rotation, vacuum or service restarts to investigate. Avoid exporting full JSON records with hidden identifiers; select necessary fields privately if authorized.

Useful journal metadata (field availability varies): `_TRANSPORT` (source channel), `_BOOT_ID` (boot identity), `PRIORITY` (message severity), `MESSAGE` (text), `__REALTIME_TIMESTAMP` (journal reception wall-clock microseconds), `__MONOTONIC_TIMESTAMP` (journal reception monotonic microseconds, paired with boot ID), and source timestamps where provided. The journal receipt time is not necessarily the exact device-event time. Precision is not accuracy. Boot identifiers, machine IDs, paths and device identifiers must remain private; assign consistent aliases in reports. In an admitted guest, privately compare `/proc/sys/kernel/random/boot_id` with the journal boot identity (normalize hyphens if needed); do not publish the value. Record UNKNOWN if comparison cannot be made. A kernel message need not carry a service unit; do not expect `-u application.service` to retrieve every kernel event.

## 6. Timestamp reconciliation and mathematical examples

A diagnostic time window should record the machine/guest scope, boot alias, time basis (UTC, local offset or monotonic), window endpoints, collection time and clock uncertainty. If a timestamp is local, normalize using the actual offset at that time, including daylight saving where relevant. Repeated local clock times at DST changes are ambiguous without offset. Use a verified same-boot anchor only if clocks are stable enough; do not fabricate cross-boot mappings.

**Example 1 — same boot (SIMULATED):** a kernel event has relative timestamp 125.250 s and a second kernel event 128.750 s. Difference = 3.500 s. If the records are from different boots, this subtraction is not meaningful as incident elapsed time.

**Example 2 — UTC normalization (SIMULATED):** an application event at `2026-01-01T15:30:05+05:30` corresponds to `2026-01-01T10:00:05Z`. A journal receipt at `10:00:07Z` is 2 seconds later in wall-clock time. If both time sources have uncertainty ±1.5 s, the worst-case difference uncertainty is ±3 s, giving an interval from −1 s to +5 s. Ordering cannot be established confidently from these timestamps alone. This is a conservative bound, not a statistical confidence interval.

**Example 3 — anchor (SIMULATED):** assume a reliable same-boot reference pairs relative time 100.000 s with `10:00:00Z`. An event at 106.250 s would map approximately to `10:00:06.250Z` if no suspend or clock adjustment invalidates the anchor. Do not apply an anchor across reboots or clock discontinuities. Record the source and estimated uncertainty; prefer native journal UTC when available.

**Example 4 — microseconds:** 2,500,000 µs / 1,000,000 = 2.5 s; 2,500,000 µs / 1,000 = 2,500 ms. Subtract two monotonic values with the same boot identity, then convert. Never subtract a boot-relative value from Unix epoch time directly.

## 7. Interpreting hardware and kernel messages

All message fragments in this table are illustrative patterns, not exact strings guaranteed by a driver. Do not generate these errors to practice.

| Category | Possible clue | What it supports | Competing causes / next evidence |
|---|---|---|---|
| Boot/init | controller initialized; device enumerated | Device or subsystem seen then | Inventory, driver link, expected runtime access |
| Driver | probe failed, firmware unavailable | Initialization or compatibility investigation | Exact hardware/driver/firmware compatibility; logs around probe |
| Storage | I/O error, timeout, reset, filesystem error | Storage-path investigation | Device identity, latency, queue, health counters, host/storage service, application retry logs |
| Memory integrity | EDAC corrected or uncorrected event | Memory-path integrity investigation | ECC support, repeated counter changes, platform owner/vendor diagnostics |
| PCIe | AER corrected/nonfatal/fatal report | PCIe path investigation | Affected endpoint/root port, recurrence, firmware/provider evidence |
| Network | link down, TX timeout, reset | Interface/driver/path investigation | Interface counters, application retry, link/provider state |
| GPU/accelerator | driver-reported error, reset, vendor-specific code | Accelerator-path investigation | Vendor/model/driver/runtime docs, GPU metrics, job progress, host evidence |
| OOM | out of memory / killed process | Memory allocation pressure and possible OOM kill | cgroup memory limit/events, workload identity, allocator errors, exit status, system memory |
| Thermal | throttling or critical-temperature event | Thermal-protection investigation | Model-specific limits, sensor reliability, frequency, power and workload |

### 7.1 Storage and driver incidents

A timeout may mean a command did not complete before a deadline; it does not prove a mechanical failure. A filesystem remount read-only may reflect a protective response; do not remount read-write or run repair commands on an active filesystem merely to recover. Identify the affected layer using the inventory lesson and collect existing `iostat`/historical samples where available. Multiple messages can describe one retry sequence. Error counts are message counts unless events have been deduplicated by an appropriate correlation identity.

### 7.2 Memory integrity versus memory exhaustion

ECC corrected errors and uncorrected errors are different from ordinary allocation failures. Corrected reports do not necessarily imply data corruption, and a trend still deserves owner review. An OOM event concerns inability to satisfy allocation under relevant constraints, not necessarily damaged RAM. It can occur inside a memory-limited cgroup despite substantial system MemAvailable. A process can exit from application-level allocation failure without a kernel OOM kill, or be killed for another reason. A shell exit code 137 is consistent with SIGKILL under common Bash conventions; it does not prove OOM. Later cgroup and OOM lessons own detailed counter interpretation and recovery.

### 7.3 Network, GPU and PCIe events

A link-down message at shutdown can be expected; link flapping during a request burst merits investigation. Kernel driver logs are not a substitute for transport or application-layer tests. GPU errors are vendor/version specific; do not translate all reset codes into one universal root cause. PCIe AER can report link or transaction errors and recovery activity, not exclusively a failing accelerator. Gather the relevant version, sanitized device alias and impact; involve the platform owner if evidence points beyond the guest. Never induce a reset, stress the device, alter power settings or unload drivers.

## 8. Admission and safety contract

Use only a disposable or explicitly approved private Linux VM, as an ordinary user, with permission to inspect the whole visible kernel-log scope. Shared hosts, production and unknown container/host views are not admitted. Existing tool access is not equivalent to authorization. Do not use sudo, change group membership, weaken kernel restrictions, manipulate logs or generate failures. If the current scope is uncertain or access denied, use section 10.

For the live collector, confirm sufficient private workspace (at least 16 MiB free), availability of Bash and GNU timeout, and no inherited execution policies that forbid reading logs. Run once; bounded queries only. It creates a mode-restricted temporary directory, caps output files using Bash's file-size limit, never publishes log text, and removes the files on normal completion or handled interruption. A file-size limit is per file, not a total-space quota. Timeout is best effort (e.g. a kernel-blocked task may not exit promptly). Do not repeat a blocked operation. Stop if any unexpected scope or privacy problem occurs. Each separately authorized collector may return a permission failure; do not retry or elevate, and treat that source as blocked. The script queries both independent interfaces once within the same admitted scope. Keep only sanitized summaries, not raw diagnostic output, for the learning submission. If actual incident evidence must be preserved, follow the owner's approved evidence-preservation procedure outside this lab.

## 9. Guided practical A — bounded authorized inspection

**Objective:** collect bounded kernel records and distinguish command failure, successful retrieval, and missing coverage. The script displays statuses only. For an admitted VM, inspect selected private results locally during the script's explicit review step; do not share raw text. Use local documentation to interpret `--level` and `-p`. The script refuses root or absent admission. Save as `kernel-log-lab.sh`, review it, then run `LAB_KERNEL_LOGS=YES bash kernel-log-lab.sh` only when the contract is satisfied. `YES` is an explicit assertion of permission, not automatic verification of isolation.

```bash
#!/usr/bin/env bash
set -u
if (( EUID == 0 )) || [[ ${LAB_KERNEL_LOGS:-NO} != YES ]]; then
  printf 'REFUSED: non-root authorized private VM required\n' >&2
  exit 2
fi
for tool in timeout mktemp rm rmdir tail date wc cat dmesg journalctl df awk; do
  command -v "$tool" >/dev/null || { printf 'BLOCKED: missing %s\n' "$tool"; exit 3; }
done
umask 077
base=${TMPDIR:-/tmp}
if ! df -Pk -- "$base" | awk 'NR==2 && $4 ~ /^[0-9]+$/ && $4>=16384 {ok=1} END {exit !ok}'; then
  printf 'BLOCKED: capacity not confirmed\n'; exit 3
fi
work=$(mktemp -d -- "$base/kernel-log-lab.XXXXXXXX") || exit 3
cleanup() { rm -f -- "$work/ring.txt" "$work/ring.err" "$work/journal.txt" "$work/journal.err"; rmdir -- "$work"; }
trap cleanup EXIT
trap 'exit 130' INT
trap 'exit 143' TERM
ulimit -f 2048 || exit 3
export LC_ALL=C
printf 'start_utc=%s\n' "$(date -u +%FT%TZ)"
dmesg --version
journalctl --version | { IFS= read -r first; printf '%s\n' "$first"; cat >/dev/null; }
timeout -k 1s 5s dmesg --level=err,warn --time-format=raw --color=never 2>"$work/ring.err" | tail -n 20 >"$work/ring.txt"
status=("${PIPESTATUS[@]}")
# Copy immediately: any subsequent command changes PIPESTATUS.
timeout -k 1s 5s journalctl -k -b -p warning -n 20 --no-pager --utc -o short-iso-precise >"$work/journal.txt" 2>"$work/journal.err"
jrc=$?
printf 'dmesg_status=%s tail_status=%s journal_status=%s\n' "${status[0]}" "${status[1]}" "$jrc"
printf 'ring_output_lines=%s journal_output_lines=%s\n' "$(wc -l <"$work/ring.txt")" "$(wc -l <"$work/journal.txt")"
printf 'end_utc=%s\n' "$(date -u +%FT%TZ)"
if [[ -t 0 && -t 1 ]]; then
  printf 'Private outputs at %s; inspect only authorized necessary records in another private terminal.\n' "$work"
  printf 'Review window: press Enter when finished (maximum 30 seconds). No raw output printed.\n'
  IFS= read -r -t 30 _ || :
fi
if (( status[0] != 0 || status[1] != 0 || jrc != 0 )); then
  printf 'PARTIAL/BLOCKED: use fixture; do not elevate.\n'; exit 4
fi
printf 'QUERIES_RETURNED: coverage and permission warnings require independent review; not a health finding.\n'
```

The journal output line count is not an entry count (headers, multi-line messages or a no-entry notification can affect it). Neither successful return code establishes full visibility. Review stderr privately for permission warnings, truncated writes, timeouts or unsupported flags; record a status for each source. In noninteractive runs the script cleans the data without an inspection pause; retain only its status report and mark content review pending. No automatic hardware diagnosis is made. For independent verification, compare a selected same-boot event with an authorized application record or an existing metric sample; do not treat ring and journal copies of one message as independent sources. If no relevant record exists, state that no matching evidence was retrieved within the stated filters and scope.

**Expected outcomes (DOCUMENTED/ILLUSTRATIVE, not a promised live result):** successful queries may show initialization, warnings, no entries or permission warnings. A nonzero status is a collector failure, not evidence of a hardware fault. On completion ensure the private directory is gone; if interruption leaves it behind, remove only your own named fixture files after verifying identity. Never delete a journal file.

## 10. Guided practical B — Fixture C reconstruction

This is the fully offline alternative. The eight lines below are the original supplied roadmap Fixture C, deliberately simulated. `P` is symbolic. No actual service, journal, listener or hardware event is created. The script uses Python only for a fixed, small teaching dataset; review the timestamps and calculations manually first. Save as `fixture-c.py` and run `python3 fixture-c.py`. It writes no files and accesses no system logs.

```python
from datetime import datetime

FIXTURE = '''2026-01-01T10:00:00Z lab-perf baseline: health=ok, configured port P, response contract satisfied
2026-01-01T10:00:05Z lab-perf change: synthetic config points to an absent fixture path
2026-01-01T10:00:06Z lab-perf result=exit-code, exit=1, message="missing fixture"
2026-01-01T10:00:07Z client: connection refused on expected private loopback port
2026-01-01T10:00:10Z inventory: no listener on port P, own path check fails
2026-01-01T10:00:15Z remediation: restore known-good synthetic path
2026-01-01T10:00:16Z lab-perf result=success, listener returns expected JSON
2026-01-01T10:00:20Z independent client: 5/5 health checks pass, no new lab errors'''


def analyze(text):
    rows = []
    for line in text.splitlines():
        stamp, sep, message = line.partition(' ')
        if not sep or not message.strip() or len(stamp) != 20 or not stamp.endswith('Z'):
            raise ValueError('invalid UTC row')
        timestamp = datetime.fromisoformat(stamp[:-1] + '+00:00')
        if timestamp.strftime('%Y-%m-%dT%H:%M:%SZ') != stamp:
            raise ValueError('noncanonical timestamp')
        if rows and timestamp <= rows[-1][0]:
            raise ValueError('non-increasing time')
        rows.append((timestamp, message))
    # This is a fixture-specific replay, not a general log parser.
    expected = ('lab-perf baseline:', 'lab-perf change:', 'lab-perf result=exit-code,',
                'client: connection refused', 'inventory:', 'remediation:',
                'lab-perf result=success,', 'independent client: 5/5 health checks pass')
    if len(rows) != len(expected) or any(not m.startswith(p) for (_, m), p in zip(rows, expected)):
        raise ValueError('unexpected fixture structure')
    t = [r[0] for r in rows]
    seconds = lambda a, b: (t[b] - t[a]).total_seconds()
    return {'records': len(rows), 'baseline_to_last_s': seconds(0, 7),
            'change_to_exit_s': seconds(1, 2), 'exit_to_refusal_s': seconds(2, 3),
            'refusal_to_first_reported_success_s': seconds(3, 6),
            'restore_to_reported_success_s': seconds(5, 6),
            'success_to_final_check_s': seconds(6, 7)}

if __name__ == '__main__':
    print('SIMULATED input; CALCULATED elapsed times, not live observations')
    for key, value in analyze(FIXTURE).items():
        print(f'{key}={value}')
```

| Event pair | Calculation | Result |
|---|---|---:|
| Baseline to final check | 20 − 0 | 20 s |
| Change to reported exit | 6 − 5 | 1 s |
| Reported exit to refused connection | 7 − 6 | 1 s |
| Refusal to first reported success | 16 − 7 | 9 s |
| Restore to reported success | 16 − 15 | 1 s |
| Success to final check | 20 − 16 | 4 s |

The last row reports 5 successful checks out of 5: 5/5 × 100 = 100% for that supplied check population only. The first recorded failure and first reported success delimit observed events; 9 seconds is not proven outage duration or a general recovery-time guarantee. The exact onset and full recovery may lie between observations. The sample supports an absent-path hypothesis rather than a hardware hypothesis. The fixture reports a matching path check, restore action, subsequent expected JSON and independent check. A real investigation must verify actual configured path and ownership, preserve the original configuration and test the same contract before and after a separately approved fix. An alternate branch with a verified listener occupying P and EADDRINUSE would require port-conflict investigation instead. There is no kernel record in the eight-line service fixture, so do not invent one.

### 10.1 Separate hardware-awareness branch of Fixture C

The roadmap separately describes a hypothetical kernel I/O timeout near a checkpoint pause and SMART media-error counters rising from 0 to 4. For timing practice only, extend that description with the following invented times; this is a **separate SIMULATED incident**, not part of the eight-line original service timeline.

| UTC (synthetic) | Source | Evidence |
|---|---|---|
| 10:01:00 | Application | checkpoint starts |
| 10:01:03 | Kernel | I/O timeout on device alias D |
| 10:01:05 | Application | checkpoint progress stalls |
| 10:01:10 | Device-health report | same device's media-error count 4, prior 0 |

Assume same guest/boot and known time alignment for this exercise only. Kernel timeout to reported stall = 5 − 3 = 2 seconds. Counter difference = 4 − 0 = 4 additional counted errors if the same metric, identity and reset-free interval are verified. No percentage growth from zero is defined. Do not call this four distinct failed writes, a measured error rate (prior sample time absent), or proof of a failed physical disk. Investigate storage mapping, workload latency, driver/provider logs and the meaning of the exact health counter. Confirm backups through the authorized owner and escalate. A separate illustrative temperature of 75°C, with no model-specific limit or throttling evidence, proves neither excessive temperature nor throttling; lesson 27 handles thermal interpretation. Do not run SMART tests or alter hardware here.

## 11. Six diagnostic case studies (SIMULATED)

### A. Checkpoint pause and I/O timeout

Use the separate hardware branch above. Hypotheses: a device/path error, virtual storage backpressure, or an unrelated application pause. Test the alignment of the affected device and checkpoint target, then examine existing interval latency/queue evidence and provider status. Do not assume disk replacement is required. Preserve evidence before approved failover or reboot; owner verifies backup and functional recovery.

### B. A service refuses connections after configuration change

Use original Fixture C. Hypothesis: missing input path causes startup failure; alternative: port conflict or distinct dependency failure. The supplied path check and restore outcome support the first explanation within the simulated incident. Absence of a listener alone cannot distinguish all startup failures. Verify with service logs and independent expected response, not kernel hardware assumptions.

### C. Training worker exits with status 137

Simulated system memory appears available; a cgroup event counter for OOM kills increased by one in the relevant scope. Candidate hypothesis: memory limit triggered OOM kill. Check exact PID/job identity, timing, memory limits, event scope, application exit and kernel logs if authorized; another process may have been killed. Alternative: external cancellation. No action to raise limits without capacity review and owner approval. A kernel memory-integrity warning would be a different line of investigation.

### D. GPU job stalls after PCIe report

Simulated driver error follows a corrected AER event, and GPU progress falls. Hypotheses include PCIe path issue, driver/runtime incompatibility, or application synchronization delay. Compare device identity, vendor code and driver/runtime versions, job progress and host evidence. Corrected error alone is not proof of GPU failure. Stop hazardous work and escalate to device/platform owner as appropriate.

### E. Network warning during API retries

Simulated network link-down/up events bracket repeated client timeouts. Verify same interface, route and workload time, interface counters and application-layer request evidence. Other explanations include remote dependency delay or DNS failure; log time correlation is not sufficient. Do not disable an interface or reset networking for this exercise.

### F. No kernel errors, poor throughput

Simulated `journalctl -k -b -p warning` returns no entries after reboot, but the incident was before reboot and previous journal coverage is unknown. Mark the requested interval unavailable. Alternatives: previous logs lost, filtered messages, access restrictions, or no kernel-reported error. Use retained application records and historical metrics; ask authorized platform owner for earlier boot evidence. Do not assert that hardware is healthy.

## 12. Incident workflow, evidence and trade-offs

1. Define symptom, expected behavior and user/workload impact. Record UTC start/end and boot/scope; distinguish collection time from event time.
2. Confirm scope, authorization, tool version and retention before collecting. Use the least necessary query; record exact filters and status including stderr warnings.
3. Build a chronological timeline for aligned sources. Keep original raw evidence private under approved retention; share only sanitized aliases and necessary facts. Preserve ordering uncertainty and distinguish repeated reports of the same event.
4. Compare affected and healthy baseline windows where meaningful; seek independently measured progress and resource counters. A symptom, hypothesis, verified finding and root cause are separate conclusions.
5. Form at least two explanations and choose a safe discriminating check. If the evidence is insufficient, state unknown. A hardware error that may endanger data or safety warrants prompt escalation rather than repeated load tests.
6. Before owner-approved mitigation, preserve necessary evidence, verify backups when relevant, plan rollback and specify functional recovery criteria. This lesson authorizes no real changes. After approved mitigation elsewhere, confirm application correctness and comparable metrics, not merely the absence of new warnings.

| Evidence field | Example (SIMULATED unless supplied by your admitted collection) |
|---|---|
| Evidence class | SIMULATED / OBSERVED / DOCUMENTED / CALCULATED / HYPOTHESIS / VERIFIED FINDING / BLOCKED |
| Scope | private guest A, boot B, application worker W |
| Time basis | UTC receipt time, known ± uncertainty, separate native relative time |
| Collection | command/version, filters, limit, exit statuses, permission/retention gaps |
| Finding | kernel reported timeout near application stall; physical cause unknown |
| Independent check | aligned existing progress and device latency; mapping verified or unknown |
| Action | notify authorized owner; preserve evidence; no unapproved changes |

Logs are useful for discrete events, not a continuous measure of utilization. High message volume can increase collection cost, I/O and storage; retention trades historical coverage against capacity, and filters trade detail against privacy and noise. Do not infer logging overhead from this lesson's timing. Long-term telemetry architecture belongs to later monitoring/operations work. Hardware-specific codes require the exact driver/model documentation. For local syntax use `man dmesg`, `man journalctl`, `man systemd.journal-fields` where available; no package installation or configuration change is required to complete the offline route.

## 13. Common mistakes

| Mistake | Correct approach |
|---|---|
| Treat all warnings as failing hardware | Interpret source, severity, repetition and independently verified impact |
| Treat no records as no errors | Check access, filter, time window, retention and boot |
| Equate `dmesg --level=err,warn` to `journalctl -p warning` | Exact levels versus threshold |
| Compare raw timestamps across reboots | Use boot identity and a reliable cross-boot time basis |
| Interpret `dmesg -T` as exact historical UTC | Account for conversion and clock/suspend limitations |
| Use tail success as collection success | Capture both pipeline statuses |
| Count ring and journal copies as separate incidents | Deduplicate and seek independent sources |
| Diagnose OOM from SIGKILL alone | Correlate kernel/cgroup evidence and workload identity |
| Publish device IDs or full logs | Retain approved private evidence; sanitize shared summaries |
| Clear logs, reboot, repair or elevate to obtain evidence | Preserve evidence and escalate within authority |

## 14. Independent exercises and answer guide

Complete without copying the answers first. All supplied numbers and events are simulated. No live hardware fault injection is allowed.

1. Given priorities 0–7, list the results of the two filters in section 3; explain why neither retrieves all records.
2. Two same-boot relative timestamps are 46.200 s and 49.750 s. Calculate the difference. What changes if boot aliases differ?
3. Normalize `2026-01-01T15:30:08+05:30` to UTC and compare to `10:00:05Z`. If each clock has ±2 s uncertainty, can ordering be confirmed?
4. A pipeline produces `PIPESTATUS=(1 0)` and zero displayed lines. Classify the observation and provide the permitted fallback.
5. Reconstruct Fixture C manually. Calculate exit-to-refusal, refusal-to-reported-success and the independent check success fraction. Explain why this is not a measured outage duration.
6. A device-health counter rises 0→4 near a checkpoint pause. List two competing explanations for the pause and two independent checks; identify the undefined calculation.
7. A worker exits 137 with available system RAM. Give a cgroup-related hypothesis and another explanation; identify evidence needed to distinguish them without generating OOM.
8. Draft a sanitized two-source timeline for case E or F. Include scope, timestamps, evidence status, gaps, two hypotheses, safe check and recovery criteria. If attempting live collection, record admission and permission status; do not fabricate records.

### Answer guide

1. dmesg exact 3,4; journal threshold 0,1,2,3,4; lower-priority context omitted, and retention/access may further limit results.
2. 49.750−46.200 = 3.550 s. Different boots invalidate that elapsed comparison.
3. 10:00:08Z; nominal difference +3 s; combined worst-case ±4 s yields −1 to +7 s; no confident ordering.
4. Collector failed even though tail succeeded. Missing/blocked evidence, not zero errors; use Fixture C or owner-authorized retained evidence.
5. 1 s, 9 s, 100% (five of five). Observations do not establish exact outage boundaries or uninterrupted health.
6. Device/path failure versus virtual storage or application backpressure, among others; verify mapping and aligned latency/progress or provider evidence. Count difference 4, percentage growth from zero undefined. Verify backups and escalate.
7. Memory limit versus external kill; correlate same cgroup and job, memory.events semantics, kernel record where authorized, application/service exit reason. Exit alone insufficient.
8. Assess whether the report separates observed/simulated data, known time scope and hypotheses, includes at least two genuinely different sources or explicitly unavailable evidence, and proposes a safe validation and functional recovery check.

## 15. Mastery and downstream dependencies

To pass the formative lesson, demonstrate: (a) correct severity and source selection, (b) same-boot and UTC time reconciliation with uncertainty, (c) correct evidence classification for permission failure and missing history, (d) sanitized two-source timeline using the supplied hardware branch or admitted existing evidence, (e) two competing hypotheses and a non-destructive discriminating check, and (f) clear escalation/recovery criteria. Explain why an OOM report differs from ECC errors and why inventory or a driver message is not a health certificate. Complete all eight exercises and correct mistakes without relying on tool output alone.

Live collection remains a separate practical gate: if denied or unavailable, mark PENDING/BLOCKED and complete the simulated route. Never bypass restrictions for a mastery check. Preserve only sanitized submission, document cleanup, and mark learner mastery separately from file-design completion.

Next lessons: `27-sensors-temperature-and-thermal-throttling-awareness.md` adds sensor/model limits; `28-smartctl-nvme-smart-log-and-drive-health-awareness.md` adds supported health-counter inspection; later cgroup/PSI and OOM lessons deepen memory-limit diagnosis, SC08 covers accelerator tools and SC11 service incident correlation. Do not run these later practicals prematurely.
