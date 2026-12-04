# 14 — sar: System Activity and Historical Metrics

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `05-Linux-Performance-Monitoring-and-Troubleshooting/`  
**Subcategory:** `SC03-CPU-Memory-and-System-Activity-Monitoring/`  
**Study sequence:** Lesson 14 of 46; scheduled file 14 of 66.  
**Level:** Beginner to advanced within foundational Linux performance engineering.

## 1. Purpose, prerequisites and learning outcomes

At 10:14 a training job slows down. At 10:30 the host appears quiet. A current snapshot cannot show what actually happened sixteen minutes earlier. Historical monitoring helps answer that question only when trustworthy observations were collected, retained and aligned with the affected workload. This lesson introduces the sysstat reporting ecosystem and teaches evidence-based investigation of past system activity.

Revisit [02 — baselines and sampling](../SC01-Performance-Fundamentals-and-System-Baselines/02-measurement-baselines-units-sampling-and-observer-overhead.md), [03 — load and pressure](../SC01-Performance-Fundamentals-and-System-Baselines/03-uptime-w-load-average-and-linux-pressure.md), [08 — CPU availability](08-lscpu-nproc-and-cpu-topology.md), [09 — procfs](09-proc-cpuinfo-meminfo-and-process-status.md), [10 — memory and swap](10-free-available-memory-page-cache-and-swap.md), [11 — vmstat](11-vmstat-memory-paging-run-queue-and-io-wait.md), [12 — pidstat](12-pidstat-per-process-cpu-memory-and-io.md) and [13 — mpstat](13-mpstat-per-core-utilization-and-cpu-imbalance.md). Reuse Module 02 scheduling, log retention, access-control and filesystem skills. Verify those prerequisites yourself; file existence is not mastery.

After completing the lesson, you should independently:

- Explain why present-time telemetry cannot reconstruct an unobserved historical window.
- Distinguish the collector, scheduling mechanism, binary data archive, human report and structured export.
- Choose bounded `sar` views for CPU, memory, paging, swapping, load, storage and network activity.
- Read an approved compatible history file without modifying it, and identify its date, scope, timezone, collection interval and restart boundaries.
- Reconcile percentages, rates and gauges using defensible denominators; distinguish a missing record from zero.
- Build a timestamped evidence timeline and test at least two competing hypotheses using workload progress and other metrics.
- Complete either live admitted exercises or a clearly labeled simulated alternative; keep unavailable live competencies pending.

Scope: introductory historical host monitoring. Enterprise telemetry pipelines, distributed tracing, alerting platform deployment, service configuration changes and long-running collectors are outside this lesson. No sudo, paid resources, production archives or intentional contention are required.

## 2. Current snapshots versus historical monitoring

A metric has an observation time, scope, unit, measurement method and provenance. The value alone is insufficient. A gauge such as available memory describes an observed state; a cumulative counter such as CPU execution time measures accumulated activity; an interval rate is derived from counter differences over elapsed time. Reuse Lesson 02's counter/reset and baseline rules rather than treating every reported value as a direct measurement.

| Method | Question answered | Limitation |
|---|---|---|
| `free`, `ps` | What is the current state? | Cannot reconstruct earlier states |
| `vmstat`, `mpstat`, `pidstat` with interval | What changes during observation? | Ends when collector stops; scopes differ |
| `sar` live | How is aggregate system activity changing now? | No persistence unless data is saved or separately collected |
| `sar` archive replay | What was recorded during the selected historical window? | Coverage depends on collection, compatible archive and retention |
| Application records | Which requests, batches or training steps were affected? | Need matching clock, workload identity and context |

Example: an archive has an interval ending 10:10 and another ending 10:20. That does not establish the utilization at exactly 10:14. A gauge may reflect the 10:20 sample, while a rate may describe an interval ending at 10:20. Identify report semantics before overlaying them with events. Never assign an interval mean to each instant inside the interval.

## 3. Sysstat architecture and internal mechanisms

```text
Linux kernel accounting interfaces
  CPU counters, memory state, paging, block devices, network interfaces
                         |
                         v
             sysstat collector (sadc)
               |                   |
       scheduled collection    bounded sar live invocation
               |                   |
               v                   v
       binary activity archive   live report / explicit private archive
               |
          +----+-----------------+
          |                      |
          v                      v
       sar reports          sadf structured export
          |                      |
          +-----------+----------+
                      v
        matched time windows + application progress
                      |
              hypothesis and verification
```

The collector samples operating-system accounting interfaces and records statistics. `sar` selects and formats activity reports, including live measurements and previously saved records. It can invoke the collector for live work. `sadf` translates compatible recorded data into formats useful for further analysis. The archive is not a process log, packet capture or record of every application event.

On many distributions, `sa1` is a wrapper used to record activity periodically, and `sa2` produces daily text reports and handles age-based cleanup. Cron jobs or systemd timers may invoke the collection/report scripts; package names, service names, configuration paths and schedules vary. A service marked inactive at inspection time may be a completed one-shot service, not evidence that collection never occurred. An installed utility is not proof that its historical collection is enabled. Conversely, a recorded file may remain after collection is disabled.

Common binary archive naming conventions are `saDD` (day of month) and `saYYYYMMDD`. Human-readable summaries may use `sarDD` or `sarYYYYMMDD`; they are not interchangeable with the binary files. Common directories include `/var/log/sa` and `/var/log/sysstat`, but verify local configuration with the owner. Archive name alone does not identify a date or boot. Optional metric groups may not have been collected; a CPU report can work even when detailed disk metrics are absent. Reader and writer formats must be compatible.

**Data lifecycle:** collection → archive creation → rollover → retention/compression → authorized analysis → approved deletion. Do not start timers, change cron, source configuration files as shell code, edit retention settings or delete shared archives as part of this lesson. Ask the administrator for collection metadata or a bounded, approved copy instead.

## 4. Command syntax and report selection

General forms (check the installed manual):

```text
sar [activity-options] interval count
sar [activity-options] -f absolute-approved-file [-s start] [-e end]
sar [activity-options] -o new-private-file interval count
sadf [format-options] approved-file -- sar-activity-options
```

`interval` is in seconds and `count` is the number of reports in a normal live invocation. Always specify both in a lab. With an interval but no count a collector can continue indefinitely. An interval of zero requests a since-startup average for applicable statistics, not a new measurement interval. Unlike the standard `vmstat` first report, a positive-interval live `sar` invocation normally uses differences between collected samples for rate/CPU reports. A summary labelled `Average` is not an extra interval. Inspect headers, timestamps and versions before counting rows.

| Command (authorized lab) | Selects | Typical use |
|---|---|---|
| `sar -V` | Version | Record exact implementation |
| `sar -u 1 3` | Aggregate CPU | Current CPU accounting |
| `sar -u ALL 1 3` | Extended CPU categories | Guest/interrupt breakdown where supported |
| `sar -u -P ALL 1 3` | CPU rows plus aggregate | Per-logical-CPU distribution |
| `sar -r 1 3` | Memory gauges | Available memory and cache |
| `sar -B 1 3` | Paging and reclamation | Faults and page activity |
| `sar -S 1 3` | Swap capacity/occupancy | Amount stored in swap |
| `sar -W 1 3` | Swap page traffic | Current swap-in/out rates |
| `sar -q 1 3` | Run queue/load and related metrics | Runnable demand and blocked tasks where present |
| `sar -w 1 3` | Task creation/context switches | Scheduling activity |
| `sar -b 1 3` | Overall transfer activity | Aggregate storage I/O overview |
| `sar -d 1 3` | Device statistics | Device-specific latency, traffic and queue |
| `sar -n DEV 1 3` | Network interfaces | Packet/byte rates |
| `sar -n EDEV 1 3` | Network errors | Error/drop activity |
| `sar -u -f "$history"` | Replay CPU from an explicit archive | Read an approved file, not current counters |
| `sadf -d "$history" -- -u` | Delimited CPU export | Machine-oriented output (inspect delimiter/schema) |

These are selection examples, not an instruction to run every command. Use the bounded scripts in Sections 10–12. Avoid broad `-A` exports, which increase overhead and collect unnecessary topology/interface information. Use `man sar`, `man sadf` and `man sysstat` locally when available. Some keyword variants require newer sysstat versions; an unsupported option must be recorded, not silently mapped to zero. History replay without a count can print every selected record: only use a small approved file or a verified bounded time window.

## 5. CPU, load and process-related reports

The standard CPU report normally includes `%user`, `%nice`, `%system`, `%iowait`, `%steal`, and `%idle`. Interpret them as CPU-time categories in the selected accounting scope, not application throughput.

| Field | Meaning and caution |
|---|---|
| `%user` | User-mode accounting including guest time in the ordinary report |
| `%nice` | User-mode work with adjusted niceness |
| `%system` | Kernel accounting, including interrupt handling in the ordinary report |
| `%iowait` | CPU idle accounting associated with outstanding I/O; not device latency or task waiting time |
| `%steal` | Virtual CPU time withheld by hypervisor scheduling |
| `%idle` | Idle accounting excluding the I/O-wait category |

Extended reports may separate `%usr`, `%sys`, `%irq`, `%soft`, `%guest` and `%gnice`; do not add extended components to already inclusive ordinary categories. See Lesson 13 for guest double-counting rules. In this lesson define **execution share** for a standard six-category report as `%user + %nice + %system`, or equivalently `100 − %idle − %iowait − %steal` apart from rounding. Always label the definition; `100 − %idle` includes non-execution categories.

**Illustrative** interval: `%user=40`, `%nice=2`, `%system=8`, `%iowait=15`, `%steal=5`, `%idle=30`. The total is 100%; execution share = 50%, non-idle share = 70%. With four equally available logical CPUs and a 60-second interval, the arithmetic execution estimate is `4 × 60 × 0.50 = 120 CPU-seconds`. It is not 120 seconds of wall-clock time, and neither physical CPU throughput nor a guaranteed allocation follows from the result.

`-q` commonly displays `runq-sz`, `plist-sz`, `ldavg-1`, `ldavg-5`, `ldavg-15` and `blocked`. Load averages are smoothed task demand, not percentages; Current sysstat documentation defines `runq-sz` as tasks running or waiting for run time. Older documentation/implementations may differ; compare with `vmstat r` only after checking version, sampling instant and scope. `plist-sz` is a task-list size rather than a count of actively executing tasks. `blocked` is a count of tasks waiting for I/O as exposed by the tool. Version-specific queue/pressure extensions may add columns. `-w` can show `proc/s` (task creation) and `cswch/s` (context switches). High creation or switching rate can be normal for a workload; compare progress and baseline. A system report cannot name a historical offending PID without separately collected process records.

## 6. Memory, paging and swap reports

| View / field examples | Unit | Interpretation |
|---|---|---|
| `-r`: `kbmemfree`, `kbavail`, `kbmemused` | KiB | Current memory accounting; available is estimated and version/kernel dependent |
| `-r`: `%memused` | % | Ratio using that tool's memory-used definition; verify version |
| `-r`: `kbbuffers`, `kbcached`, `kbdirty` (where shown) | KiB | Kernel/cache categories; overlap must be respected |
| `-r`: `kbcommit`, `%commit` | KiB, % | Commit accounting relative to RAM + swap; not resident use or guaranteed allocation |
| `-B`: `pgpgin/s`, `pgpgout/s` | KiB/s | Paging traffic, not identical to swap traffic |
| `-B`: `fault/s`, `majflt/s` | faults/s | Total faults and major faults; minor faults need not require storage I/O |
| `-B`: `pgscank/s`, `pgscand/s`, `pgsteal/s` | pages/s | Scan/reclaim activity; direct reclaim can stall a task |
| `-S`: `kbswpfree`, `kbswpused`, `%swpused` | KiB, % | Swap occupancy; no traffic inference |
| `-W`: `pswpin/s`, `pswpout/s` | pages/s | Swap traffic; multiply by actual page size to get bytes/s |

Modern sysstat documentation defines used RAM from total minus available, but check installed version and archive semantics. Older releases may calculate differently; unavailable `MemAvailable` may be replaced by free memory by a particular tool. Never silently recalculate a recorded column using a different definition. See Lesson 10 for overlapping cache and RSS categories.

Illustrative: 8 GiB total and 2 GiB available imply 25% available and 6 GiB estimated unavailable (75%) under total-minus-available accounting. With 4 KiB pages, `pswpin/s=256` means 1,024 KiB/s = 1 MiB/s. `pgpgin/s=256` already means 256 KiB/s, so multiplying that field by page size is wrong. Swap 1 GiB occupied with zero traffic over the observed window does not demonstrate thrashing. A rise in faults and a drop in available memory suggest investigating pressure, not necessarily a leak. Container memory limits may differ from system totals.

## 7. Storage and network reports

| View / field | Typical unit | Diagnostic boundary |
|---|---|---|
| `-b`: `tps`, `rtps`, `wtps` | transfers/s | Device requests may merge; transfers are not files or app operations |
| `-d`: `rkB/s`, `wkB/s` | KiB/s | Device-layer traffic, not app bytes |
| `-d`: `await` | ms | Mean completion time including queue and service; not tail latency |
| `-d`: `aqu-sz` | requests | Average queue length |
| `-d`: `%util` | % | Activity-time measure; not universal device capacity/saturation |
| `-n DEV`: `rxpck/s`, `txpck/s` | packets/s | Interface packet activity |
| `-n DEV`: `rxkB/s`, `txkB/s` | KiB/s | Interface accounting; avoid summing stacked interfaces indiscriminately |
| `-n DEV`: `%ifutil` (if supported) | % | Depends on reported speed/duplex; may be unavailable or misleading in VMs |
| `-n EDEV`: `rxerr/s`, `txerr/s`, `rxdrop/s`, `txdrop/s` | events/s | Correlate errors/drops with workload impact; not all loss is visible here |

Detailed disk metrics require appropriate collection support/options. Interface names, devices and virtual layers can change during a day; match identity across samples. Do not combine physical, partition and mapped-device totals without understanding overlap. Storage diagnosis is expanded in Lesson 15; network diagnosis reuses Module 04.

Illustrative `rkB/s=8192` for 10 seconds at a stable mean implies `8192 × 10 / 1024 = 80 MiB` read at the measured layer. `rxkB/s=6103.515625` (unrounded fixture) converts to `6103.515625 × 1024 × 8 / 1,000,000 = 50 Mbit/s`; a displayed rounded value yields an approximate result. It is not evidence of 50 Mbit/s application payload or link saturation. For 200 IOPS with 25 ms mean completion time, the stationary queue estimate is `200 × 0.025 = 5` requests. This approximation assumes a stable matching population and window, not a proof of a disk failure.

## 8. Time, interval, coverage and historical aggregation

Use a full date and offset. A time-only label such as `01:30:00` is ambiguous across dates, timezone changes and daylight-saving transitions. Record source host alias, original date/timezone, reader timezone, boot segment, collector cadence, actual window if known and report format. Prefer UTC in sanitized evidence. For example, an event at `2026-12-04T15:00:00Z` is `2026-12-04T20:30:00+05:30`. Both refer to the same instant; neither is a conversion of elapsed duration. Do not assume a reader's local time is the source machine's local time.

In modern `sar`, `-t` requests original creator-local timestamps for historical records; without it the report uses reader-local time. `TZ=UTC` can standardize reader-local formatting; confirm output with known metadata. `S_TIME_FORMAT=ISO` changes formatting, not necessarily timezone; `S_TIME_DEF_TIME=UTC` concerns daily-file selection/collection time conventions, not a guarantee that printed times are UTC. `sadf` supports UTC output by default, `-T` for reader-local time, `-t` for creator-local time and `-U` for epoch seconds on supported formats. Verify local behavior. `-s`/`-e` select record timestamps; the first selected rate can describe a window that begins before the selected start. Some versions support epoch arguments; do not assume availability. `-i` selects historical records at approximately the requested interval, not creation of new higher-resolution data.

### Worked example A — hidden burst

Suppose 10 seconds of a 60-second interval have execution share 100%, and the other 50 seconds average 16%. The displayed interval mean is `(10×100 + 50×16)/60 = 30%` under equal CPU denominators. This proves only that such a burst is compatible with the mean, not that a burst actually occurred. A historical maximum of sampled interval means is not the instantaneous peak. Do not infer tail latency or p99 from mean CPU.

### Worked example B — unequal windows and missing coverage

Three expected nonoverlapping windows have durations 10, 20 and 30 seconds; the first mean is 80%, the second 20%, and the third is missing. For identical CPU accounting capacity, the known-duration mean = `(80×10 + 20×20)/(10+20) = 40%`. The arithmetic mean of the two observed means is 50%, wrong for duration weighting. Coverage = `(10+20)/60 = 50%`. Reporting 20% for the entire minute would silently substitute zero for the missing 30 seconds. The full-minute mean is unknown; if the missing share is bounded 0–100%, its possible full-minute mean ranges from 20% to 70%. These are calculated bounds, not measured values. If CPU count changes, use the actual accounted CPU-time denominator, not duration alone.

A restart can reset counters; split the series at boot boundaries and never subtract counters across different boot segments. Scheduled jobs may be skipped, suspended, delayed or lost to storage limits. A long gap between adjacent samples may still yield a long-interval rate if valid counters bridge it, but it cannot reconstruct the finer missing intervals. A missing optional metric is different from a missing entire record. Track statuses `OBSERVED`, `SIMULATED`, `MISSING`, `UNAVAILABLE`, `PERMISSION_DENIED`, `INVALID` and `PARTIAL` separately. Zero requires a valid measurement. An empty historical query is not evidence of no activity; inspect file date, filter, permissions, collection and format.

## 9. Lab admission and safety

Use an explicitly authorized, disposable, private Linux VM or isolated local lab. Do not run on a shared server or collect unknown third-party telemetry. Start a fresh non-root Bash session. Confirm at least 64 MiB free workspace storage, at least 100 free inodes and 256 MiB available memory (conservative instructional minima, not capacity guarantees); consider cgroup limits and existing workload health. If uncertain, use the paper fixture. Use a local private directory with `umask 077`, no credentials, no network traffic generation, no stress or intentional cache clearing. Do not install packages, enable collection services, edit cron/systemd, change retention or read unauthorized daily logs in this exercise. Ask for an admitted sysstat-equipped image if needed.

Each script uses a fresh invocation and is bounded. Before each live run record date, versions, scope and available resources; stop on errors or unexpected impact. Raw `sar` reports can expose hostname, kernel version, interface names and device names; keep private, share only sanitized selected fields. A timeout limits the foreground collector, not every possible failure in an unhealthy system. Do not repeat a stuck operation. Keep only the bounded evidence you need and clean only the exact private paths you created. No administrator-enforced restriction should be bypassed.

## 10. Guided practical A — bounded live sar reports

Save the exact block as `sar-live.sh` in your private workspace and run `bash sar-live.sh` without sudo. This executes only three CPU, three memory and three network reports, sequentially. The three views are **different** time windows. If sar is absent, exit 2 means live execution pending; use Section 12.

```bash
#!/usr/bin/env bash
set -u
export LC_ALL=C TZ=UTC S_TIME_FORMAT=ISO
umask 077
if (( EUID == 0 )); then printf 'REFUSED: non-root required\n' >&2; exit 1; fi
read -r -p 'Private admitted lab, authorized aggregate metrics, capacity checked? Type yes: ' answer
[[ $answer == yes ]] || { printf 'REFUSED: admission\n' >&2; exit 1; }
for tool in sar timeout date; do
  command -v "$tool" >/dev/null || { printf 'UNAVAILABLE: %s\n' "$tool" >&2; exit 2; }
done
sar -V || exit 2
for view in cpu memory network; do
  printf '\nVIEW=%s START=' "$view"; date -u +%FT%TZ || exit 1
  case $view in
    cpu) timeout 8s sar -u 1 3 ;;
    memory) timeout 8s sar -r 1 3 ;;
    network) timeout 8s sar -n DEV 1 3 ;;
  esac
  rc=$?
  printf 'VIEW=%s EXIT=%s END=' "$view" "$rc"; date -u +%FT%TZ || exit 1
  (( rc == 0 )) || { printf 'PARTIAL: view failed; stop\n' >&2; exit 2; }
done
```

Expected: each successful invocation produces three sampling reports, potentially multiple rows per timestamp for network interfaces, followed by a summary where applicable. Count distinct interval timestamps, not total lines or headers. Check that date/time is consistent with the bracketed UTC clock readings; report any mismatch. Read CPU execution share, available memory and one approved interface's rates. Compare CPU share with the same-scope baseline, not with a later memory/network value as though simultaneous. No specific numerical outcome is required. Record actual start/end, requested interval, displayed timestamps, count, version and collector status. If errors occur, preserve only sanitized evidence and mark the failed and unattempted views separately.

## 11. Guided practical B — capture then replay a small approved archive

A historical file can be a newly created recording: after collection ends, its earlier observations can be replayed. This demonstrates mechanics, not past production activity. Use only the admitted VM with sysstat already installed and capacity checked. The following creates a new private archive, replays CPU with an explicit filename, and checks that replay did not alter bytes. The shell file is disposable; save as `sar-replay.sh`. No standard daily archive is used. The 8-second limits cover each invocation. Archive size is checked after capture; the separate file-size limit below is a per-file cap; avoid running on large hosts with many devices/interfaces. An `ulimit -f` child-shell limit bounds file growth to at most 4 MiB on typical Bash Linux units (blocks of 1024 bytes, or 512 in POSIX mode); capture fails rather than increasing the limit. An optional supplied history is analyzed separately below.

```bash
#!/usr/bin/env bash
set -u
export LC_ALL=C TZ=UTC S_TIME_FORMAT=ISO
umask 077
(( EUID != 0 )) || { echo 'REFUSED: root' >&2; exit 1; }
read -r -p 'Private admitted VM, authorized capture, capacity checked? Type yes: ' answer
[[ $answer == yes ]] || { echo 'REFUSED: admission' >&2; exit 1; }
for tool in sar timeout mktemp sha256sum stat rm rmdir date cat; do
  command -v "$tool" >/dev/null || { echo "UNAVAILABLE: $tool" >&2; exit 2; }
done
work=$(mktemp -d ./sar-private.XXXXXXXX) || exit 1
history="$work/activity.bin"
cleanup() {
  local rc=$?
  rm -f -- "$history" "$work/live.txt" "$work/replay.txt" && rmdir -- "$work" || { printf 'Cleanup incomplete: inspect private directory\n' >&2; exit 1; }
  exit "$rc"
}
trap cleanup EXIT
trap 'exit 130' INT
trap 'exit 143' TERM
printf 'CAPTURE_START='; date -u +%FT%TZ || exit 1
( ulimit -f 4096 || exit 1; timeout 8s sar -u -o "$history" 1 3 ) > "$work/live.txt" || exit 2
printf 'CAPTURE_END='; date -u +%FT%TZ || exit 1
[[ -f $history && ! -L $history && -s $history ]] || { echo 'INVALID_ARCHIVE'; exit 2; }
bytes=$(stat -c %s -- "$history") || exit 2
[[ $bytes =~ ^[0-9]+$ ]] && (( bytes <= 4194304 )) || exit 2
before=$(sha256sum -- "$history") || exit 2
# Explicit filename and time limit; only our tiny recording is read.
( ulimit -f 4096 || exit 1; timeout 8s sar -u -f "$history" ) > "$work/replay.txt" || exit 2
after=$(sha256sum -- "$history") || exit 2
[[ $before == "$after" ]] || { echo 'ARCHIVE_CHANGED'; exit 2; }
printf 'Archive bytes=%s; archive hash unchanged\n' "$bytes"
printf '\nLIVE (private):\n'; cat -- "$work/live.txt" || exit 2
printf '\nREPLAY (private):\n'; cat -- "$work/replay.txt" || exit 2
printf 'Compare recorded timestamps and CPU fields; no numerical equivalence claimed automatically.\n'
```

Check that the replay contains records from the capture interval and not from replay time; compare row timestamps and CPU columns (not the report header or localized summary). A matching hash establishes unchanged archive bytes, not successful statistical equivalence. Record any missing fields, record-count differences or parse errors. The script removes its exact private files on normal exit or handled interruption; verify the unique directory has disappeared. Save sanitized notes before closing the terminal. If a known supplied archive is available instead, first verify its exact absolute path, provenance, read authorization, compatible version, size, date and boot metadata. Do not use arbitrary paths or standard daily files by default. For a small approved regular file only, set `history` to that exact path, verify `[[ -f $history && -r $history && ! -L $history ]]`, and use `timeout 8s sar -u -f "$history"`; for larger files seek an owner-prepared bounded excerpt. A date-matched filter such as `-s 10:00:00 -e 10:15:00` uses the verified report timezone. If replay fails, record unavailable/incompatible/permission/invalid as applicable. Do not modify the supplied source or enable collection to fill the gap retroactively.

## 12. Guided practical C — historical CSV fallback using roadmap Fixture A

This path requires only Bash and standard local utilities. It does not invoke `sar` or claim actual history. The roadmap's Fixture A contains independent one-second teaching scenarios. For historical reasoning, copy **only** the baseline and serial case values into a fictional timeline and insert one missing observation between them. The timestamps and ordering are newly invented teaching metadata; the source cases are not evidence of a real consecutive incident.

| Source row | Source busy CPU % | Max logical CPU busy % | r | b | Available MiB | Swap in/out KiB/s | IOPS | await ms | Queue | Progress records/s |
|---|---:|---:|---:|---:|---:|---|---:|---:|---:|---:|
| A-baseline | 25 | 40 | 1 | 0 | 5000 | 0/0 | 100 | 2 | 0.2 | 100 |
| A-serial | 26 | 100 | 1 | 0 | 4980 | 0/0 | 100 | 2 | 0.2 | 45 |

The fictional VM has four entitled logical CPUs and 8 GiB RAM; the source fixture defines busy as excluding idle and iowait. It does not provide steal separately, so preserve its own definition rather than assume exact equivalence to our standard sar execution formula. The CSV uses only selected metrics. Each timestamp denotes the end of a one-second synthetic interval. `MISSING` denotes no data; all metric fields are empty. Save as `sar-fixture.sh` and run in an admitted private workspace. The script validates exact schema, row order, status, timestamps and numeric ranges, reports coverage and mean, and cleans up only its own fixture.

```bash
#!/usr/bin/env bash
set -u
export LC_ALL=C
umask 077
(( EUID != 0 )) || { echo 'REFUSED: root' >&2; exit 1; }
read -r -p 'Private workspace, capacity checked? Type yes: ' answer
[[ $answer == yes ]] || { echo 'REFUSED: admission' >&2; exit 1; }
for tool in mktemp awk cat rm rmdir; do
  command -v "$tool" >/dev/null || { echo "UNAVAILABLE: $tool" >&2; exit 2; }
done
work=$(mktemp -d ./sar-fixture.XXXXXXXX) || exit 1
csv="$work/history.csv"
cleanup() {
  local rc=$?
  rm -f -- "$csv" && rmdir -- "$work" || { echo "Cleanup incomplete" >&2; exit 1; }
  exit "$rc"
}
trap cleanup EXIT
trap 'exit 130' INT
trap 'exit 143' TERM
cat > "$csv" <<'CSV'
end_utc,scope,window_s,status,cpu_busy_pct,max_cpu_busy_pct,available_mib,progress_records_s
2026-01-15T10:00:01Z,fictional-vm-A,1,SIMULATED,25,40,5000,100
2026-01-15T10:00:02Z,fictional-vm-A,1,MISSING,,,,
2026-01-15T10:00:03Z,fictional-vm-A,1,SIMULATED,26,100,4980,45
CSV
[[ $? == 0 ]] || exit 2
awk -F, '
  function fail(msg) { print "INVALID: " msg > "/dev/stderr"; bad=1; exit 2 }
  function num(x) { return x ~ /^[0-9]+([.][0-9]+)?$/ }
  NR==1 {
    if ($0 != "end_utc,scope,window_s,status,cpu_busy_pct,max_cpu_busy_pct,available_mib,progress_records_s") fail("header")
    next
  }
  {
    if (NF!=8 || NR>4 || $1!=sprintf("2026-01-15T10:00:0%dZ",NR-1) || $2!="fictional-vm-A" || $3!="1") fail("row or scope")
    expected++
    if ($4=="MISSING") {
      if (NR!=3 || $5!="" || $6!="" || $7!="" || $8!="") fail("missing row contains values or wrong position")
      missing++; next
    }
    if ($4!="SIMULATED" || NR==3) fail("status")
    for (i=5;i<=8;i++) if (!num($i)) fail("non-numeric value")
    if ($5>100 || $6>100 || $6<$5 || $7>8192) fail("range")
    seen++; total+=$5
  }
  END {
    if (bad) exit 2
    if (NR!=4 || expected!=3 || seen!=2 || missing!=1) fail("coverage")
    printf "SIMULATED: known=%d missing=%d expected=%d coverage=%.2f%%\n",seen,missing,expected,100*seen/expected
    printf "Known-window CPU mean=%.2f%%; full-window mean=UNKNOWN\n",total/seen
  }
' "$csv" || exit 2
cat -- "$csv" || exit 2
```

Expected: known=2, missing=1, expected=3, coverage=66.67%, known-window mean 25.50%. Recalculate `(25+26)/2=25.5%`, `2/3×100=66.666…%`; missing row is excluded. The two known progress rates differ by 55 records/s, or 55% relative to baseline. Max CPU changes from 40% to 100%, a rise of 60 percentage points, while aggregate busy rises by 1 percentage point. A serial phase or affinity restriction is a hypothesis for the second case; the missing interval means onset and transition are unknown. There are only two known records, not sufficient for a trend or causal finding. Check that the fixture directory is gone. Mark live `sar`, actual archive replay and incident reconstruction as pending. This parser intentionally validates a fixed simple CSV without quoted fields; do not reuse it as a general CSV or sar parser. For independent negative tests modify a copy of the fixture in the script, never the roadmap: use a numeric zero in a missing row, alter the scope, remove the last row, and replace a percentage with a non-number. Expect refusal rather than a reported mean.

## 13. Incident reconstruction and engineering scenarios

Use the workflow: define symptom and impact → establish event time and scope → inventory recorded data and gaps → normalize comparable windows → formulate alternatives → seek independent supporting or disconfirming evidence → record unknowns → recommend a safe next investigation. Never modify workload priorities, caches or system configuration just to improve a graph. For each of the following teaching scenarios all values are hypothetical unless explicitly sourced from Fixture A.

| Case | Available evidence | Hypothesis and competing explanation | Next checks |
|---|---|---|---|
| 1. Serial preprocessing | Fixture A serial: aggregate 26%, max CPU 100%, progress 45/s vs baseline 100/s | Serial stage or affinity; also downstream wait could limit progress | Matched `mpstat` and `pidstat` if available; stage timings and CPU entitlement |
| 2. Storage waiting | Fixture A I/O: CPU 12%, blocked 5, 200 IOPS, 25 ms await, queue 5, progress 30/s | Storage-related waiting; could be unrelated shared device traffic | Device mapping, device intervals, application read latency, PSI where available |
| 3. Memory pressure | Fixture A memory: available 150 MiB, swap in/out 4096/2048 KiB/s, progress 20/s | Reclaim or swapping; could be unrelated workload or cgroup limit | Memory events, paging rates, task RSS trend, workload allocation changes |
| 4. Inference latency burst | 30% historical mean CPU; latency rises for ten seconds | Hidden CPU burst or upstream dependency latency | Request log timestamps, shorter available samples, per-worker progress; don't invent the peak |
| 5. Network degradation | Interface drops rise while transfer throughput falls | Congestion, driver/virtual interface issues or peer-side throttling | Same-scope error counters, link metadata, application request times; no traffic generation |
| 6. Missing historical coverage | Timer status unknown; archive has a boot boundary and no records for the incident | Collection absent, expired, disabled, delayed or incompatible | Ask owner for retained copies, source date and collection metadata; leave past values unknown |

An incident report should separate symptom, affected population, evidence, hypotheses, confidence and next discriminating test. Example for case 2: the illustrative queue estimate of five matches `200 × 0.025`, but that agreement does not prove that the application uses the measured device, or that the disk is defective. A storage bottleneck is only established when scope and application progress corroborate the lead and plausible alternatives are considered. Do not claim the source fixture scenarios occurred sequentially.

## 14. Evidence documentation, retention and trade-offs

Record one line of metadata per metric/window: `timestamp_start, timestamp_end, timezone, source_alias, boot_segment, scope, metric, value, unit, denominator, source_version, status, evidence_id`. Preserve raw outputs privately; export only authorized sanitized values and relative references. Label arithmetic derived from simulated inputs as calculated-from-simulated. A zero measurement has an evidence ID; missing values have a reason, not a zero. Keep a command manifest with exact commands, statuses and start/end timestamps, actual interval limitations, safety admission, archive size/hash where relevant, and cleanup result. Do not claim that a clock bracket is a precise monotonic per-field sample duration.

Retention and resolution trade off against resource cost. Illustrative capacity budget: 10-second cadence gives `86400/10=8640` expected records/day; 2 KiB/record gives 17,280 KiB/day = 16.875 MiB/day; 14 days gives 236.25 MiB before headers, compression, indexes, filesystem overhead and gaps. At 60-second cadence, 1,440 records/day and 2.8125 MiB/day under the same size assumption. These are estimates, not sysstat archive sizes; measure an approved representative file before making a real retention recommendation. Higher resolution can expose shorter changes, but cannot guarantee visibility of every peak. More devices and report groups can increase size and processing cost. Record observer overhead, storage usage, missing collection and retention policy; do not turn on continuous high-frequency collection on the primary system.

Compatibility: Linux distribution packaging differs; WSL, containers and VMs may expose partial or host-like accounting. Sysstat can be absent or archive readers incompatible. Architecture, hotplug, scheduler/virtualization and cgroup scope affect denominators. Kernel support and collector selections determine which fields exist. CPU, memory, I/O and interface histories do not automatically share a single synchronized measurement boundary. On a host with no permitted archive, use the synthetic exercise and request access to an approved image rather than install packages or broaden permissions. The next lesson develops storage device-level observation; detailed cgroups and PSI are deferred to Lessons 24–25.

## 15. Common mistakes and corrective approaches

| Mistake | Correction |
|---|---|
| Assuming sar installation means data exists | Verify actual retained records and metric coverage |
| Running an unbounded interval command | Specify count, timeout and authorized scope |
| Reading a random saDD file as today's history | Verify full source date, boot and compatibility |
| Treating every displayed value as a rate | Distinguish gauges, cumulative counters and derived rates |
| Counting Average as another sample | Exclude summary lines and repeated header rows |
| Filling a gap with 0 or interpolating silently | Preserve missing status and report coverage |
| Averaging unequal windows without weights | Use matched accounted-time denominators |
| Treating 100−idle as execution | State treatment of iowait and steal |
| Multiplying pgpgin/s by page size | It is already KiB/s; swap page rates differ |
| Assuming high await or utilization proves a storage fault | Correlate application impact, device scope and latency distribution |
| Claiming historical process identity from aggregate history | Require independently collected task records |
| Enabling collection to recover yesterday's data | Collect only prospectively after approval; yesterday stays unknown |

## 16. Independent exercises

Complete independently before comparing with a peer or mentor. No answer key is supplied for these exercises. Use synthetic data where live tools are unavailable.

1. A 90-second window contains 15 seconds at 96% execution and 75 seconds at 12%. Compute the mean and explain why a historical mean cannot prove a peak. Identify the CPU-denominator assumption.
2. A standard CPU report has user 28%, nice 4%, system 12%, iowait 18%, steal 8%, idle 30%. Calculate execution and non-idle shares; explain the difference. What would change in an extended report?
3. Four equal-duration records have available memory values 3, 2, missing, 1 GiB. Report coverage, mean of known values and what cannot be concluded about the missing instant. Distinguish zero and absent memory readings.
4. A swap report has 128 pages/s at 16 KiB/page. A paging report has pgpgin/s=128. Convert both to MiB/s and explain why they are not interchangeable.
5. Convert `2026-01-15T23:55:00-05:00` to UTC. Explain the archive date boundary and why using only an `sa15` name may be wrong. Propose how to handle a reboot between the two relevant samples.
6. An archive shows 50 Mbit/s interface traffic, a 200 Mbit/s advertised link and increased request latency. List two alternative hypotheses, the limits of advertised speed, and the additional evidence needed. Do not claim a network bottleneck.
7. Perform the four negative fixture tests described in Section 12 using private copies of the script. Record exit statuses, verify no invalid mean is published, and check cleanup. Add a valid numeric zero to an observed row and explain how that differs from missing.
8. Build a sanitized incident timeline for one of the six cases. Include event start/end, metric scope, at least one unavailable metric, one competing explanation, a discriminating next check and a limitation statement. If sysstat is present in an admitted VM, execute both live exercises and compare actual replay timestamps; otherwise explicitly record the live gate as pending.

## 17. Mastery verification and transition

| Gate | Evidence required | Acceptance condition |
|---|---|---|
| Knowledge | Explain collection/reporting/retention architecture | Distinguish live data, archive, report and missing history |
| Calculation | Exercises 1–5 with units and working | Correct denominator, weighting, conversions and time boundaries |
| Historical analysis | Fixture CSV and independent timeline | Preserve simulated labels, missing row, scope and coverage |
| Safety (mandatory) | Admission record and cleanup | No root, unauthorized logs, system changes, uncontrolled collector or secret disclosure |
| Live collection | Actual bounded CPU, memory and network reports | Correct count/windows and status, or explicitly pending |
| Live replay | Approved small archive, timestamp comparison and unchanged hash | Recorded time matches capture; no fabricated historical data; pending if unavailable |
| Diagnosis | Competing hypotheses and next checks | Evidence supports claims at the appropriate confidence level |

A missing live tool is not a failure of conceptual understanding, but it is not a live pass either. Repeat the failed component after correction; do not move from design completion to learner mastery automatically. Review Lessons 02 and 11–13 if you confuse sample types, CPU denominators or scope. On completing this lesson and its applicable gates, proceed to `SC04-Storage-IO-Open-Files-and-File-Descriptors/15-iostat-device-latency-utilization-and-throughput.md`. Reuse your time-window, I/O-unit and evidence-integrity contract in the subsequent storage investigation, labs and capstone. Keep the missing historical interval visible in all downstream reports.
