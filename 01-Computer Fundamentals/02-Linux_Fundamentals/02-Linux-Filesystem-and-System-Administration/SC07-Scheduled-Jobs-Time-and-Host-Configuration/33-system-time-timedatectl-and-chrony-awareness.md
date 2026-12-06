# 33 — System time, `timedatectl`, and chrony awareness

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `02-Linux-Filesystem-and-System-Administration/`  
**Subcategory:** `SC07-Scheduled-Jobs-Time-and-Host-Configuration/`  
**Scheduled file:** 35/70 · Lesson identifier: 33

## 1. Purpose, prerequisites and learning objectives

Imagine two services processing the same dataset. The first records a request at 10:00:05; the second records its response at 10:00:03. Did the response arrive before the request? Perhaps the machines disagree about time. A second possibility is that the log viewer displays different time zones. These are different faults, and neither is solved by randomly setting the clock.

A Linux administrator needs to know what a timestamp means, how the kernel measures time, how a network time client corrects it, and which evidence supports a diagnosis. This lesson builds on local scheduling and service operations. It teaches observational time administration and safe reasoning about configuration, not production time-server deployment or distributed clock algorithms.

| Prerequisite | Reuse rather than relearn |
|---|---|
| [Cron and crontab](31-cron-crontab-and-scheduling-syntax.md) | Calendar fields, daemon timezone, missed or repeated local times, dispatch vs job success. |
| [Systemd timers and at](32-systemd-timers-at-and-time-based-job-management.md) | Calendar vs relative activation; service result and persistence. |
| [Service status](../SC06-Systemd-Services-and-Logging/27-systemd-service-units-and-systemctl-status-start-stop.md) | Active service vs healthy function; manager availability. |
| [Journal inspection](../SC06-Systemd-Services-and-Logging/29-journalctl-filtering-boot-unit-time-and-priority.md) | Unit, boot, time filters and bounded evidence. |
| [Privilege management](../SC02-Users-Groups-Permissions-and-Privilege-Management/10-sudo-su-least-privilege-and-safe-visudo-concepts.md) | Authorization, non-root inspection and recovery gates. |
| Stage 0 OS, networking and virtualization; Stage 1 overview and Module 01 | Process vs kernel, client/server, VM vs container, `date`, shell variables, quoting, exit status, safe fixtures. |

Entry diagnostic: explain what `date -u` changes (display, not the clock); predict the local hour for 00:00 UTC in Kolkata; distinguish daemon running from successful synchronization; show how to capture an exit status. If you cannot, revise these prerequisites before live inspection.

After studying, you should independently be able to:

- Draw the relationship between the hardware RTC, kernel clocks, timezone database, applications and network time daemon.
- Select wall-clock, monotonic or suspend-aware time for a task and explain their limits.
- Convert UTC/local timestamps in both directions, including date boundaries; calculate drift, NTP offset and delay.
- Inspect time configuration and synchronization using `timedatectl` and the correct provider-specific tools; interpret chrony tracking and source quality without conflating daemon activity with accuracy.
- Explain why incorrect time affects schedules, logs, authentication, TLS, data processing and distributed services.
- Conduct a bounded read-only investigation; record uncertainty, propose a safe correction plan and verify the appropriate evidence without modifying the primary system.

Suggested approach: theory → predictions → fixed-instant shell experiments → provider observation → simulated incident → independent exercises → mastery review. Suggested 2–3 active hours, adjustable; this is a planning estimate, not a required threshold. No GPU, paid cloud or extra hardware required.

**Evidence convention:** D = documented behavior; I = illustrative output/configuration/calculation; S = simulation; E = actual observation you record; P = pending verification. The sample outputs below are I or S, not results from your machine. Successful shell commands are not proof of clock accuracy. The live tasks do not set any clock, enable any daemon, or change the host timezone.

## 2. What time means inside a computer

### 2.1 Hardware RTC versus system clock

A real-time clock (RTC) is a hardware timekeeping device, often battery-backed on physical computers. It can retain time while a machine is powered off. Virtual machines may emulate an RTC; some environments have no usable RTC. An RTC is not the CPU's instruction clock or a guarantee of accurate UTC. When the machine starts, platform and OS boot mechanisms establish initial system time, often from the RTC or another available reference. Later, synchronization can improve that estimate.

The kernel system clock is software-maintained. It derives elapsed time using a hardware/virtual clocksource and kernel timekeeping mechanisms. The clocksource is a counter, not necessarily a calendar clock. The kernel converts counter progression into time units, tracks an offset to calendar time, and can adjust the rate or wall-clock value. User-space programs generally obtain time through interfaces such as `clock_gettime()`; the operating system may optimize this access. The time daemon does not independently update each application's logs: it disciplines the shared system clock, and applications read it when needed.

```text
  RTC or boot-time reference                 trusted time source(s)
       │ initial estimate                         │ network samples
       ▼                                          ▼
  ┌───────────────────────────────────┐     ┌──────────────────┐
  │ Linux kernel timekeeping          │◄────│ time-sync daemon │
  │ clocksource + conversion + offset │     │ estimates errors │
  │ realtime / monotonic / boottime   │     │ adjusts clock    │
  └──────────┬────────────────────────┘     └──────────────────┘
             │ system clock APIs                     │ status queries
             ▼                                       ▼
  application timestamp or duration             timedatectl / chronyc
             │
             ▼  timezone rules + formatting
  human-visible calendar representation
```

The diagram is conceptual, not a fixed boot sequence for every platform. The kernel may synchronize an RTC back from disciplined system time when a supported mechanism is configured. The direction of synchronization matters: writing a stale RTC into the system clock can introduce error; updating an RTC from a wrong system clock can preserve error through reboot.

### 2.2 Wall-clock versus monotonic time

| Linux clock | Meaning | Manual wall-clock jump | Suspend | Suitable use |
|---|---|---|---|---|
| `CLOCK_REALTIME` | Calendar-related system time, usually represented as Unix time | Can jump forward/backward | Normally advances across suspend through timekeeping recovery | Log/event timestamps, expiration, calendar schedules |
| `CLOCK_MONOTONIC` | Nondecreasing elapsed time on Linux since boot, excluding suspended time | No discontinuous jump from setting realtime; rate can be adjusted by NTP | Excludes suspend | Measuring request latency, elapsed runtime, relative timeout |
| `CLOCK_BOOTTIME` | Monotonic-like clock including suspend | Not subject to realtime steps | Includes suspend | Suspend-aware elapsed interval |
| `CLOCK_MONOTONIC_RAW` | Raw hardware-based elapsed clock, without NTP rate adjustments | Not subject to realtime steps | Excludes suspend | Specialized measurement awareness; not the default timer choice |

Monotonic values need not increase on every read (two reads may have equal values). They do not carry a portable calendar date and must not be compared as timestamps across independent machines or boots. The CPU time used by a process is yet another measure; a process waiting for disk I/O can consume little CPU time while a wall-clock duration grows. Do not confuse these concepts with the OS process scheduler.

**Worked scenario (I):** a job starts with realtime 10:00:00 and monotonic 500 s. After 3 elapsed seconds, an authorized system correction moves realtime backward 5 s. The job finishes after another 2 s. Ignoring rate adjustment for this example, final realtime = 10:00:00 + 5 s − 5 s = 10:00:00. Realtime subtraction reports 0 s, but monotonic = 505 − 500 = 5 s. A latency metric based on wall-clock subtraction could be wrong. Never reproduce this by changing your actual clock.

### 2.3 Resolution, accuracy, precision and drift

- Resolution is the granularity of a clock interface; printing nine decimal digits is not evidence of nanosecond accuracy.
- Accuracy describes how close the time estimate is to a trusted reference. Precision/repeatability concerns the spread of observations; a precise clock can be consistently wrong.
- Offset is the difference between clocks at a particular instant. Frequency error is the rate at which their readings diverge, commonly expressed in parts per million (ppm). Drift is commonly used for this changing offset or rate error; identify the quantity and units rather than relying on the word alone.
- Jitter describes variation in measured timing; network delay variation affects estimates. Synchronization reduces error, not all uncertainty.

A clock running 25 ppm fast without correction gains about 25 microseconds per second. Over one hour: `25 × 3600 / 1,000,000 = 0.09 s = 90 ms`. Over one day: `25 × 86400 / 1,000,000 = 2.16 s`. These are theoretical values assuming constant frequency error and no correction. Temperature, hardware and virtualization can change the actual rate. Correcting offset once does not remove the underlying rate error.

## 3. UTC, Unix time and time zones

UTC is the common civil-time reference used to compare instants internationally. A timezone maps an instant into a local calendar date and clock reading using offset rules, including historical changes and daylight-saving transitions where applicable. `Asia/Kolkata` currently uses UTC+05:30. A timezone is not a time synchronization service. Two machines can use different zones and agree on the same instant, or use the same zone and have clocks seconds apart.

Unix/POSIX timestamps generally express seconds relative to 1970-01-01 00:00:00 UTC, with POSIX's conventional handling of days and leap seconds; do not treat them as an exact count of all SI seconds across leap-second events. Fractional seconds may be stored in milliseconds, microseconds or nanoseconds. Always identify units (a 13-digit millisecond value is not a 13-digit seconds value). UTC's leap seconds, leap smearing and clock behavior can differ by provider; do not mix policies without reviewing the clock contract. This lesson does not implement leap-second handling.

Use unambiguous timestamps for records: `2026-12-06T23:00:00Z` explicitly represents UTC, while `2026-12-07T04:30:00+05:30` represents the same instant with an offset. `2026-12-07 04:30` alone lacks timezone information. Abbreviations such as IST can be ambiguous internationally. An IANA zone name additionally identifies rules for future calendar scheduling; a numeric offset identifies an instant in combination with its local date/time but not a zone's future rules.

### 3.1 Worked conversions

For a known applicable offset, local = UTC + offset; UTC = local − offset. Carry across midnight, month and year as required.

| Input | Calculation | Result |
|---|---|---|
| 2026-12-06 00:00 UTC | + 5 h 30 min | 2026-12-06 05:30 +05:30 |
| 2026-12-06 23:00 UTC | + 5 h 30 min = 28:30 | 2026-12-07 04:30 +05:30 |
| 2026-12-07 02:15 +05:30 | − 5 h 30 min = −03:15 | 2026-12-06 20:45 UTC |
| 2026-12-31 21:45 UTC | + 5 h 30 min = 27:15 | 2027-01-01 03:15 +05:30 |

A weekday job scheduled for Monday 02:15 Kolkata corresponds to Sunday 20:45 UTC. Moving only the hour and ignoring the weekday is a scheduling bug. For timezone rules that change seasonally, a fixed UTC schedule and a fixed local-hour schedule can differ during the year. Follow the chosen scheduler's documented DST behavior rather than assuming an hour always occurs exactly once.

### 3.2 Observe time safely

Read-only shell examples (R), using GNU `date` where indicated:

```bash
date -u '+%Y-%m-%dT%H:%M:%SZ'
date '+%Y-%m-%d %H:%M:%S %z %Z'
date '+%s'
TZ=Asia/Kolkata date '+%Y-%m-%d %H:%M:%S %z'
```

`-u` formats UTC; `+FORMAT` controls output, `%Y` year, `%m` month, `%d` day, `%H` hour (24 h), `%M` minute, `%S` second, `%z` numeric offset, `%Z` abbreviation, `%s` Unix seconds. The literal `Z` in the first command is correct because `-u` is specified. Do not append `Z` to a local timestamp. `TZ=...` before a command sets its environment for that invocation, not `/etc/localtime` and not the system clock. Installed zoneinfo is required for reliable named-zone results. Observe the offset rather than assume it; invalid/missing zone rules may produce misleading results. `date` reads the local clock, not a remote authoritative clock. Success means the utility produced a result, not that the clock is correct.

`date -d '...'` parses a time string with GNU date; it does not set the clock. Other implementations may not accept `-d`, `@seconds`, `%s` or identical formats. `date -s` or `--set` are clock-changing commands, not used here. Check `date --version` on GNU systems and `man date`.

## 4. Why synchronization is necessary and how NTP works

A machine without an external reference may be internally consistent yet slowly diverge from UTC. NTP (Network Time Protocol) is a network-based system for measuring time differences and disciplining clocks. A normal client communicates with configured sources, commonly using UDP destination port 123 for NTP exchanges. An organization may use internal servers or a provider-approved source. Do not contact arbitrary public servers for this exercise. Accurate time depends on the quality, freshness and trust of source samples, network behavior and the local clock's stability.

### 4.1 Reference hierarchy and source selection

```text
Reference clocks (e.g., disciplined GNSS / atomic reference)
              │ local reference input
              ▼
     stratum 1 network time servers
              │ NTP
              ▼
     stratum 2 servers / clients
              │ NTP
              ▼
     downstream clients and applications
```

This is a simplified hierarchy: peers, multiple sources and alternative references exist. Stratum expresses logical distance from a primary reference, not measured accuracy. Lower is not automatically better; a low-stratum server on an asymmetric or unstable network can be a poor choice. Stratum 16 in NTP indicates unsynchronized status; a reference clock displayed by chrony may use stratum 0. Local reference modes can intentionally make a system appear synchronized without externally traceable UTC. Verify configuration and actual source selection.

A time daemon repeatedly measures sources, rejects unsuitable samples, estimates offset and rate error, selects/combines acceptable measurements and adjusts the clock. A daemon merely running is not sufficient evidence of this process succeeding. Different implementations use different algorithms and policies.

### 4.2 Four-timestamp calculation

Suppose a client sends a packet and a server replies. Each endpoint timestamps its own send and receive using its clock.

```text
Client                                      Server
 t1 ───────────── request ────────────────► t2
                                             │ server processing
 t4 ◄──────────── response ──────────────── t3
```

Define `t1` client send, `t2` server receive, `t3` server send, `t4` client receive. In the elementary exchange model, estimated server-minus-client offset θ = `((t2 − t1) + (t3 − t4)) / 2`; round-trip network delay δ = `(t4 − t1) − (t3 − t2)` (the server processing duration is subtracted). All timestamps must be in consistent units. This estimate assumes sufficiently stable clocks during the exchange and is affected by unequal path delays. It is not a proof of exact one-way latency.

Worked example (I): t1 = 1000 ms, t2 = 1040 ms, t3 = 1050 ms, t4 = 1070 ms. Offset = `(40 + (−20)) / 2 = +10 ms`. Delay = `70 − 10 = 60 ms`. With the symmetry approximation, the server clock is 10 ms ahead of the client and estimated one-way delay is 30 ms. The client would need to correct toward the server's time. Chrony's `sources` displayed offset has a different stated sign convention (local minus source); do not copy this formula's sign into that column.

For a second example, suppose the true offset is zero but outbound delay is 80 ms, inbound 20 ms and server processing 10 ms: t1 = 0, t2 = 80, t3 = 90, t4 = 110. θ = `(80 − 20)/2 = 30 ms` even with equal true clocks. δ = 100 ms. Asymmetry biases the offset estimate by half the directional-delay difference. Multiple samples and sources help, but cannot guarantee elimination of persistent asymmetric delay.

### 4.3 Slew versus step and synchronization limitations

A step changes wall-clock time discontinuously; a slew adjusts the clock rate so that accumulated error gradually reduces. A large correction by stepping can cause repeated or skipped apparent timestamps. Slewing avoids an abrupt wall-clock jump but leaves a residual offset while convergence occurs. Some daemons allow steps during startup or configured conditions; do not assume all corrections are slews. A recently booted machine or resumed VM may need time before synchronization converges. On loss of references, a disciplined oscillator may maintain a useful estimate temporarily, but uncertainty grows; this is holdover, not proof of continuing external synchronization.

Operational trade-off: immediate correction reduces offset quickly at the cost of time discontinuity; gradual correction protects some time-dependent workloads but may leave authentication or strict timing requirements unmet for a period. Never force a step as a generic response to an unsynchronized indicator. Review application impact, service owner, current offset, approved source, expected convergence and recovery plan. Accurate network time does not replace monotonic duration measurement or distributed ordering mechanisms.

## 5. Inspecting time configuration with `timedatectl`

On systems with systemd's time-date service and working system D-Bus, `timedatectl` queries and manages system time settings. It is a client tool, not itself the network time daemon. It may be installed in a container or WSL even though the corresponding service/bus is unavailable. Do not start or enable services just to make an inspection command succeed.

### 5.1 Read-only inventory and interpretation

Run individually on an admitted guest (R). Inspect help for installed version first; these commands do not intentionally alter clock configuration.

```bash
ps -p 1 -o comm=
command -v timedatectl
timedatectl --version
timedatectl status
```

Example (I; simplified hypothetical system whose local RTC is UTC, not a capture):

```text
               Local time: Sun 2026-12-06 17:30:00 IST
           Universal time: Sun 2026-12-06 12:00:00 UTC
                 RTC time: Sun 2026-12-06 12:00:00
                Time zone: Asia/Kolkata (IST, +0530)
System clock synchronized: yes
              NTP service: active
          RTC in local TZ: no
```

| Field | Interpretation / limit |
|---|---|
| Local time | Current system realtime rendered using system timezone. Not necessarily same formatting as a shell with `TZ` override. |
| Universal time | Same system clock expressed in UTC. Not an independent reference. |
| RTC time | Reported hardware/virtual RTC reading where exposed. May be absent or differ. |
| Time zone | Configured system zone; rule identity and current offset. |
| System clock synchronized | Reported system synchronization indication. Not a numeric accuracy guarantee or proof of fresh trusted samples. |
| NTP service | Reported status of known synchronization service(s), depends on installed integration. Active does not mean converged; inactive or unavailable does not prove no other synchronization mechanism exists. |
| RTC in local TZ | Whether RTC is treated as local rather than UTC. UTC RTC is generally preferred to avoid DST and timezone ambiguities; dual-boot and platform policies must be reviewed. |

If PID 1 is not systemd, a manager may be unavailable; do not infer from this alone that system time is wrong. If `timedatectl status` fails, capture exit status immediately, report diagnostic and use `date`/approved provider information. A failed query means unknown status, not necessarily unsynchronized time.

For structured inspection (where supported):

```bash
timedatectl show -p Timezone -p NTPSynchronized -p NTP -p LocalRTC
timedatectl show -p NTPSynchronized --value
```

`show` returns properties suitable for programmatic inspection; `-p` selects fields, `--value` omits property names. Confirm fields and behavior locally. In a shell, capture exit status immediately (`rc=$?`), verify expected property presence and distinguish `no` from empty/failed output. An unavailable property must not silently become `yes` or `no`. For manual study of names, `timedatectl list-timezones` can be long; use local `man timedatectl` and inspect a bounded subset if needed.

`timedatectl timesync-status` and `timedatectl show-timesync` report **systemd-timesyncd** information, not general chrony health. Only use them on an admitted system whose active provider is timesyncd. `systemd-timesyncd` is a lightweight SNTP client, not a full chrony replacement for all workloads. It can correct time by stepping or adjusting it depending on offset. If its status query succeeds, read server, poll interval, stratum, offset, delay, jitter and packet count where present; compare against policy and freshness. Use the chrony tools below if chrony is the provider. Do not require both clients to be installed or enabled.

### 5.2 Configuration awareness and risk classification (not commands to run)

| Mechanism | Purpose | Class and caution |
|---|---|---|
| `/etc/localtime` | System zone selection, commonly a link into `/usr/share/zoneinfo` | R inspect known path; configuration changes V in approved guest only. Some distributions maintain additional files. |
| `timedatectl set-timezone ZONE` | Change system zone configuration | V; impacts local schedules, logging, display, potentially local RTC handling. `ZONE` is a placeholder, not a lab command. |
| `timedatectl set-time TIME` | Set realtime, also updates RTC where applicable | H; affects authentication, jobs, timestamps, external systems. Not part of live lesson. |
| `timedatectl set-local-rtc BOOL` | Change RTC UTC/local interpretation and may adjust RTC/system clock depending on options | H; no live demonstration. |
| `timedatectl set-ntp BOOL` | Enable/start or disable/stop known time sync service(s), integration-dependent | V/H operational impact; does not universally select chrony or prove convergence. No live demonstration. |
| `hwclock --show` | Read accessible RTC with util-linux on appropriate host | R, may require privilege or fail if no RTC; optional awareness only, never elevate to force it. |
| timesyncd config and drop-ins | Configured approved sources and service-specific timing policy | V; paths/precedence depend on installed systemd and distro. No edits or reloads. |

Before any future authorized change, document current system zone, active provider, synchronization status/offset, RTC policy, active schedules, workloads and dependencies. Review exact release-specific manuals, approval and backup of configuration including drop-ins; snapshot disposable guest, ensure independent recovery and console access. Define expected state and a stop criterion. Time rollback is not simply setting an old displayed clock value: elapsed time has passed and already-created logs, expired credentials or job side effects remain. Restore approved configuration/provider under supervision, re-establish synchronization and verify dependent workloads and historical evidence. Never change the primary system clock, timezone, RTC, Windows host or WSL host settings for this lesson. Prefer per-command `TZ` for demonstration.

## 6. Chrony architecture and operational awareness

Chrony is a suite for clock synchronization. `chronyd` is the daemon that processes time measurements and may discipline the kernel clock; depending on configuration it may also provide time to clients. `chronyc` is the command-line client for querying and controlling the daemon. `chronyc` does not automatically synchronize the clock simply by being installed. Its monitoring queries normally talk to the local daemon; control operations can require authorized socket access. A local query may fail if daemon/socket/permissions are missing. No privileged access or daemon startup is required for the theory exercises.

```text
  approved time source A ─┐
  approved time source B ─┼─► chronyd: measure/filter/select/estimate
  approved time source C ─┘           │               │
                                   clock control   tracking state
                                       ▼               ▼
                                    kernel          chronyc
                                       │
                                 application time
```

Typical installed service names include `chrony.service` on Debian-family distributions and `chronyd.service` on RPM-family distributions; verify actual names, versions and package metadata rather than assume. Configuration is often `/etc/chrony/chrony.conf` or `/etc/chrony.conf`, plus included files or provider-managed drop-ins. Package names and defaults may change. Use the trusted repository workflow from SC05 if an instructor provisions a disposable guest, but do not install packages on your primary system or install a second time daemon to complete this lesson. An existing chrony guest is enough; if none, use supplied simulation and mark live interpretation P.

### 6.1 Configuration concepts

The following is a **paper-only** excerpt, not a deployable configuration. Commented names are conceptual placeholders, not real servers to query. No file needs to be created or loaded.

```conf
# Conceptual chrony.conf fragment — do not install or apply
# server ntp1.example.net iburst
# server ntp2.example.net iburst
# driftfile <distribution-approved-state-path>
# makestep 1.0 3
# rtcsync
```

| Directive | Meaning / engineering impact |
|---|---|
| `server` / `pool` | Define a specific source or a pool from which sources can be resolved. Choose only approved sources; pool resolution can change members. |
| `iburst` | Requests an initial rapid burst to help obtain measurements sooner; not continuous high-rate polling. |
| `driftfile` | Stores estimated frequency information for future startup/operation; path and permissions are deployment-specific. |
| `makestep 1.0 3` | Example permits a step for corrections exceeding 1 second during the first three clock updates (consult version-specific exact policy). Not a universal recommendation. |
| `rtcsync` | On Linux enables the mechanism by which synchronized system time is periodically copied to RTC, where supported. Not the same as estimating RTC drift with `rtcfile`. |
| `nts` (source option) | Requests Network Time Security for compatible sources; uses cryptographic authentication mechanisms. Requires compatible configuration and trust. |
| `local` | Can advertise/use a local reference mode without external synchronization. Use only under intentional isolated-network policy; not a way to claim accurate UTC. |

Traditional NTP without appropriate authentication does not prove the time source's identity. NTS uses TLS-based key establishment and authenticated NTP exchanges; it does not eliminate network delay attacks/asymmetry or guarantee a trustworthy source. Do not disable certificate validation or substitute arbitrary sources to fix connectivity. Do not run control commands such as `chronyc makestep`, `chronyc offline`, `chronyc online`, `chronyc add server`, or restart chronyd for this lab. These affect runtime state and may require privileges. Config restoration cannot undo historical clock jumps. Only the authorized time-service owner should decide on production changes.

### 6.2 Inspecting provider state

On a preconfigured authorized disposable Linux guest, first establish the actual daemon identity through local documentation and service inventory. Use only the relevant unit query (R):

```bash
systemctl status chrony.service --no-pager -n 5
# Or on a system that uses this unit:
systemctl status chronyd.service --no-pager -n 5
```

A unit may not exist; a nonzero status can indicate inactive, missing or inaccessible state. Check the diagnostic, not just the number. If systemd absent use the platform's approved service inspection or paper evidence. Don't switch providers or start a missing daemon. If `chronyc` is installed, run:

```bash
command -v chronyc
chronyc -v
chronyc -n tracking
chronyc -n sources
chronyc -n sourcestats
```

`-n` avoids reverse name resolution in report display, not all potential network activity of the existing daemon. Use local query defaults; do not pass a remote host or change the daemon's configuration. Each command reports its own status. `tracking` gives local clock estimates; `sources` shows source state; `sourcestats` describes per-source estimation statistics. Query output can contain internal IP addresses, reference IDs and topology; redact before sharing. If the query cannot connect, record P (no live evidence), not a fabricated table. A successful monitoring command need not mean the clock is synchronized.

### 6.3 Interpret `chronyc tracking`

Illustrative subset (I; fabricated values for reasoning, not observed):

```text
Reference ID    : C000020A (192.0.2.10)
Stratum         : 3
Ref time (UTC)  : Sun Dec 06 12:00:00 2026
System time     : 0.000400000 seconds fast of NTP time
Last offset     : -0.000150000 seconds
RMS offset      : 0.000600000 seconds
Frequency       : 12.000 ppm slow
Residual freq   : 0.030 ppm
Skew            : 0.080 ppm
Root delay      : 0.020000000 seconds
Root dispersion : 0.003000000 seconds
Update interval : 64.0 seconds
Leap status     : Normal
```

| Field | Reasoning |
|---|---|
| Reference ID, Stratum | Identity of current reference and position in hierarchy. Redact real IDs. Local-reference configurations can complicate claims of external traceability. |
| Ref time (UTC) | Time of the last processed reference measurement; compare with observation time and expected polling, not just calendar date. |
| System time | Remaining difference between system clock and chronyd's estimate of true time; here 0.4 ms fast. Distinct from `Last offset`. |
| Last offset / RMS offset | Latest estimated local-clock offset at last update and longer-term RMS estimate; neither is a standalone certified maximum. Interpret sign according to the installed tracking documentation. |
| Frequency | Estimated uncorrected clock rate error; here 12 ppm slow. This is not the current wall-clock offset. |
| Residual freq | Remaining frequency estimate relative to applied correction based on current source. |
| Skew | Estimated error bound on frequency (ppm), not milliseconds of wall-clock error. |
| Root delay / root dispersion | Accumulated network delay toward reference hierarchy and accumulated uncertainty estimate respectively. |
| Update interval | Interval between last clock updates, not a promise of next update or same as every source poll. |
| Leap status | Normal, insert/delete second or not synchronized depending on state. Normal alone is insufficient to establish accuracy or external traceability. |

Chrony's documented conditional estimate for clock error uses `abs(System time offset) + Root dispersion + 0.5 × Root delay`, assuming the primary reference is correct and the error-estimation assumptions hold. For this illustrative case: `0.0004 + 0.003 + 0.010 = 0.0134 s = 13.4 ms`. If an application requires a conservative 5 ms tolerance, this evidence does not demonstrate compliance, even though system time reports only 0.4 ms fast. If reference trust or freshness is unknown, do not call the estimate a guaranteed absolute bound. Never use the example's tolerance as a universal production threshold.

### 6.4 Interpret `chronyc sources`

Illustrative output (I; documentation-only IPv4 addresses, never use as actual NTP endpoints):

```text
MS Name/IP address         Stratum Poll Reach LastRx Last sample
===============================================================================
^* 192.0.2.10                    2   6   377     20   +200us[ +180us] +/- 13ms
^+ 192.0.2.11                    2   6   377     18   -100us[ -120us] +/- 15ms
^? 192.0.2.12                    0   6     0      -       +0ns[   +0ns] +/- 0ns
```

The two characters encode source mode and selection status: `^` server, `=` peer, `#` reference clock. `*` selected source; `+` combined acceptable source; `-` not combined; `?` not currently selectable (several causes including reachability, insufficient samples or failed tests); `x` inconsistent source/falseticker; `~` excessive variability. Exact displays and selection details depend on version. A `?` does not establish the cause on its own.

- Poll is a base-2 exponent in seconds: `6 → 2^6 = 64 s`; `10 → 1024 s = 17 min 4 s`. Actual polling behavior can vary.
- Reach is an eight-bit history printed in octal. `377` = `3×64 + 7×8 + 7 = 255 = 11111111₂`, indicating valid replies/samples for the last eight polls. `17` octal = `15` decimal = `00001111₂`, the last four polls valid in this simplified interpretation. `0` indicates no valid replies/samples represented in the register. Reach does not prove every valid reply is good enough for synchronization. Do not treat 377 as 377 replies or 100% accuracy.
- LastRx indicates age of last usable sample, usually seconds; suffixes can indicate larger units. Compare with poll and actual observation window; `-` means no displayed usable sample here. Stale measurements undermine confidence even if service remains active.
- Last sample shows offset adjusted for slews since measurement, followed by measured offset in brackets, then estimated uncertainty/root distance. Positive offsets in this report mean local clock ahead of source. `+200us` = +0.2 ms; `+/- 13ms` is much larger than the offset estimate. Do not treat displayed zeroes on an unavailable source as perfect accuracy.

`chronyc sourcestats` offers more context: sample count (NP), residual runs (NR), span of observations, estimated frequency and skew, offset and standard deviation. A single short sample set cannot establish long-term stability. Compare trend and spread over an appropriate approved observation period. Do not loop rapidly or trigger extra network measurements.

### 6.5 Distinguish status from evidence

| Evidence | What it establishes | What it does not establish |
|---|---|---|
| `date` success | Clock can be read | UTC accuracy |
| systemd daemon active | Service manager sees active unit | Valid sources or clock accuracy |
| `timedatectl` reports synchronized | System-level indication | Exact offset or fresh authenticated reference |
| chrony selected source, recent measurement, normal leap status | Useful evidence of local synchronization state | Guaranteed correctness of source, all hosts synchronized |
| Offset, uncertainty, freshness and trusted-source policy jointly reviewed | Evidence supporting a bounded application requirement | Absolute certainty or correct application behavior |

Evaluate against application-specific service objectives, provider and network topology. A time service dashboard must distinguish measurement unavailable, unsynchronized, synchronized but outside tolerance, and within policy. Never substitute `0` for missing data.

## 7. Guided practical — fixed instants and safe local inspection

### 7.1 Admission and safety contract

Use a non-root Linux shell on an authorized system. Read-only date queries are acceptable on your existing Linux environment; provider inspection is intended for an already provisioned disposable VM with approved data and working service manager. No packages, daemon changes, credentials, network probes, reboot, suspension or clock writes are necessary. The fixture exercises below create only a handful of synthetic records (well under 10 KiB). Use a Linux-native private home, not a Windows/host-mounted share. Record distro, version of date and applicable tools, PID 1 and environment type; redact private paths and topology before publishing. Stop if a permission prompt, unexpected output or unexpected target arises; do not use sudo to get around it.

Safety classes follow the roadmap: R = observation, F = private fixture changes, V = authorized disposable guest service/configuration changes, H = high-impact system operations. Only R and F are executed here. V/H are planning awareness only. No clock or time-zone restoration should be needed because none are changed. If your inspection unexpectedly triggers an external policy change, stop and escalate to the environment owner rather than try to repair the clock yourself.

### 7.2 Experiment A — same instant, different representations (R)

Predict results first, then use GNU date with the **fixed input**, not the current clock:

```bash
date -u -d '2026-12-06 00:00:00 UTC' '+%F %T %z'
TZ=Asia/Kolkata date -d '2026-12-06 00:00:00 UTC' '+%F %T %z'
TZ=Asia/Kolkata date -d '2026-12-06 23:00:00 UTC' '+%F %T %z'
date -u -d '2026-12-07T02:15:00+05:30' '+%F %T %z'
TZ=Asia/Kolkata date -d '2026-12-31 21:45:00 UTC' '+%F %T %z'
```

Expected (I), with the installed applicable Kolkata rules:

```text
2026-12-06 00:00:00 +0000
2026-12-06 05:30:00 +0530
2026-12-07 04:30:00 +0530
2026-12-06 20:45:00 +0000
2027-01-01 03:15:00 +0530
```

Verify the first two are the same instant by converting both to epoch seconds, and compare numeric results. A date parser's success alone is not the comparison:

```bash
a=$(date -u -d '2026-12-06 23:00:00 UTC' +%s) || exit 1
b=$(date -u -d '2026-12-07T04:30:00+05:30' +%s) || exit 1
printf 'UTC=%s local-with-offset=%s\n' "$a" "$b"
if [ "$a" = "$b" ]; then
    printf 'Same represented instant\n'
else
    printf 'Unexpected mismatch; stop\n' >&2
fi
```

Use a dedicated lab shell because `exit` terminates that shell. A passing equality test confirms representation agreement, not UTC accuracy of a physical clock. `date -u -d @0 '+%FT%TZ'` should give `1970-01-01T00:00:00Z`. For an invalid fixed input `date -u -d '2026-02-30 00:00:00 UTC' '+%FT%TZ'`, expect a diagnostic and nonzero exit; immediately use `printf 'status=%s\n' "$?"`. Do not suppress errors and then interpret empty output as zero.

### 7.3 Experiment B — DST ambiguity without clock changes (R)

Use a zone with a fall-back transition solely to observe formatting; no need to adopt it as system timezone. With applicable America/New_York rules, two distinct instants on November 1, 2026 map to the same local clock reading but different offsets:

```bash
TZ=America/New_York date -d '2026-11-01 05:30:00 UTC' '+%F %T %z'
TZ=America/New_York date -d '2026-11-01 06:30:00 UTC' '+%F %T %z'
```

Expected (I): `2026-11-01 01:30:00 -0400` and `2026-11-01 01:30:00 -0500`. They differ by 3600 seconds despite identical local hour/minute. A spring-forward transition may instead skip a range of local times. If zone data is missing or different, record the observed rules or mark P; do not change host timezone or install packages to force this example. Use explicit UTC instants and offsets, not ambiguous local input. Link the result to Files 31 and 32: whether a real schedule dispatches once, twice or later is scheduler-specific, not established by the display experiment.

### 7.4 Experiment C — normalize a synthetic service timeline (F)

Problem: a local data ingestion worker emits timestamps in UTC, while a report exporter emits local timestamps with offsets. You need a small, independently verifiable timeline before investigating a failure. Use the following fresh fixture in a dedicated admitted Bash shell; first inspect the physical home and confirm it is within the approved Linux environment. `umask 077` is scoped to this dedicated shell.

```bash
# Run the first three lines, then visually confirm the approved location.
test "$(id -u)" -ne 0 || exit 1
cd -- "$HOME" || exit 1
pwd -P
```

```bash
umask 077
LAB=$(mktemp -d -- "$HOME/time-lab.XXXXXXXX") || exit 1
cd -- "$LAB" || exit 1
printf 'ingest.start|2026-12-06T23:00:00Z\nexport.done|2026-12-07T04:30:02+05:30\n' > events.txt
cat events.txt
```

The two records are entirely synthetic, with a two-second separation. Create a small script with a quoted heredoc or editor. It consumes the known delimiter format, rejects empty fields, invalid labels and failed date parsing, and stages its output so a parse failure does not publish an apparently complete timeline. This is a small fixture example, not a general CSV parser, arbitrary timestamp validator, or durable distributed transaction.

```bash
cat > normalize.sh <<'SCRIPT'
#!/bin/sh
# Input: exactly two synthetic records, label|timestamp.
# Intended for invocation from the newly created private fixture only.
set -u
umask 077
export LC_ALL=C
[ "$#" -eq 0 ] || exit 2
[ -f events.txt ] || exit 2
stage=$(mktemp ./normalized.XXXXXXXX) || exit 1
trap 'rm -f -- "$stage"' EXIT
trap 'exit 1' HUP INT TERM
count=0
while IFS='|' read -r label stamp; do
    case "$count:$label" in 0:ingest.start|1:export.done) ;; *) exit 2 ;; esac
    case "$stamp" in *Z|*+05:30) ;; *) exit 2 ;; esac
    utc=$(date -u -d "$stamp" '+%FT%TZ') || exit 2
    epoch=$(date -u -d "$stamp" '+%s') || exit 2
    printf '%s|%s|%s\n' "$label" "$utc" "$epoch" >> "$stage" || exit 1
    count=$((count + 1))
    [ "$count" -le 2 ] || exit 2
done < events.txt
[ "$count" -eq 2 ] || exit 2
mv -f -- "$stage" normalized.txt || exit 1
exit 0
SCRIPT
sh -n normalize.sh || exit 1
sh normalize.sh
rc=$?
printf 'normalize status=%s\n' "$rc"
```

Expected exit 0 for the supplied input. The output format is `label|UTC timestamp|Unix seconds`. The stage is in the same private directory and is renamed on success; this prevents a failed parse from publishing partial output, but does not guarantee crash durability. This lesson uses known input and a fresh isolated directory; real untrusted parsing needs strict schema, size and record-identity checks beyond this example. A previous successful file may remain after a failed run; always check status and freshness. Do not run the script in an existing shared workspace. The trap removes only its own created staging file. No `chmod` is needed to invoke the file using `sh`.

Independently verify with a fixed expected output (I):

```bash
cat > expected.txt <<'EXPECTED'
ingest.start|2026-12-06T23:00:00Z|1796598000
export.done|2026-12-06T23:00:02Z|1796598002
EXPECTED
cmp normalized.txt expected.txt
rc=$?
printf 'comparison status=%s\n' "$rc"
```

Only status 0 plus matching semantics establishes the expected fixture result. The last columns differ by 2 seconds. Here both timestamps were constructed from one synthetic time basis; in a real multi-host system, subtraction alone is not reliable evidence of network latency. If both clocks have unknown offsets, your time-order inference has unknown error.

**Controlled failure/recovery:** Save the original fixture input and current output using `cp` (F), change only the private input to an impossible timestamp, and rerun. The invalid date should return status 2 from the script without replacing the earlier normalized file. Confirm unchanged bytes with `cmp`; restore the original test input and rerun to verify recovery. Use the exact commands below only if the positive test succeeded and the shell is still in the newly created lab directory.

```bash
cp -- events.txt events.good || exit 1
cp -- normalized.txt normalized.good || exit 1
printf 'ingest.start|2026-02-30T00:00:00Z\nexport.done|2026-12-07T04:30:02+05:30\n' > events.txt
sh normalize.sh
rc=$?
printf 'expected failure status=%s\n' "$rc"
[ "$rc" -eq 2 ] || exit 1
cmp normalized.txt normalized.good || exit 1
cp -- events.good events.txt || exit 1
sh normalize.sh || exit 1
cmp normalized.txt expected.txt || exit 1
```

This exercise tests bounded local timestamp interpretation, status handling and recovery of the fixture. It does not validate clock synchronization or daemon functionality. Before cleanup, record exact output/status, predicted result, difference from expected and the private path locally. Inspect the fixture directory. If it contains only the known files and no unexpected objects, remove those exact owned files and the empty directory; or keep it temporarily for review and remove after. Avoid recursive deletion. Do not use a stale `$LAB` from another session.

```bash
# Only after confirming pwd -P equals the recorded fresh LAB path.
rm -- events.txt normalize.sh normalized.txt expected.txt events.good normalized.good || exit 1
cd -- "$HOME" || exit 1
rmdir -- "$LAB"
```

If cleanup fails, inspect the error, preserve evidence and remove only identified owned fixture objects or discard the guest. Never remove an unrelated file or use recursive deletion to force completion. If the failure exercise was skipped, absent `.good` files are expected; clean only the files actually created.

### 7.5 Experiment D — provider-specific inspection (R; live guest or simulation)

1. Record guest identity (redacted), PID 1 and installed versions. Record UTC and local time plus offset. Predict the timezone relationship, allowing seconds to advance between successive commands.
2. If systemd's system bus works, run `timedatectl status` and `timedatectl show` as in §5. Record return code, timezone and NTP indication. If not available, use date-only evidence and mark provider status unknown/P. Do not force D-Bus startup.
3. Identify approved provider: inspect the known service from local guest documentation and use its status query. If timesyncd, inspect `timedatectl timesync-status`; if chrony, inspect `chronyc -n tracking` and `chronyc -n sources`, and optionally `sourcestats`. Record query status, selected source (redacted), reference time, offset, uncertainty and sample age. Query once or a second time after an appropriate normal polling interval; no rapid loops, manual synchronization or outbound test requests.
4. Evaluate against an **explicit hypothetical** tolerance (e.g., 100 ms for a local report; this is an exercise assumption, not a global SLA). Is the provider known? Is the source trusted and recent? Is available uncertainty evidence consistent with that requirement? If missing, conclusion = insufficient evidence, not pass. Record local measurements as E only if actually seen.
5. Compare a scheduled-job UTC timestamp (from your own previously completed Lab/lesson fixture if available) with its intended calendar zone. If there is no actual job evidence, use the synthetic timeline above. Do not create or restart a job here. Distinguish a schedule mismatch from clock skew.
6. Record final unchanged configuration observation using the same read-only status query. Natural progression of clock, measurements and service state is expected; no state-changing action to reverse. If a pre-existing daemon is absent or unsynchronized, document and escalate instead of installing/reconfiguring it.

## 8. Diagnostic reasoning and simulated incidents

Use a hypothesis-driven workflow: identify scope → verify representation → verify provider and samples → examine clock quality → correlate workload evidence → propose scoped change → independently verify. Do not jump to a fix before distinguishing these layers.

| Symptom | Hypothesis | Safe observation / decision |
|---|---|---|
| Local display differs by 5 h 30 min | UTC vs Kolkata formatting | Compare fixed instant with explicit offsets and configured zone; no correction if equal epoch. |
| UTC is wrong relative to trusted independent reference | Actual realtime offset | Inspect provider state and freshness; verify reference quality and uncertainty. |
| `timedatectl` reports no bus | Container, WSL, non-systemd or unavailable manager | Check environment and approved provider; query status unknown, not proof clock is wrong. |
| NTP active but synchronized=no | Initialization, no usable reference, network/policy fault | Review provider-specific state and bounded logs; don't enable competing daemon. |
| `chronyc` cannot connect | Missing daemon/socket or permission | Check installed tool and known unit; do not elevate or start unapproved service. |
| Sources `?`, reach 0 | No valid samples represented; possible resolution/reachability/policy issue | Check actual configured source and timestamp; coordinate network owner. No arbitrary NTP server or firewall change. |
| Reach 377 but no selected source | Replies received but poor quality/selection policy | Inspect source selection codes and uncertainty, source stats, configured trust. |
| Leap status normal but local reference mode | Isolated system may report synchronization without UTC traceability | Review reference ID and intended source policy; do not infer absolute UTC. |
| Logs appear reversed | Wrong zone, clock skew, different event semantics or ingest delays | Normalize to UTC, inspect per-host time quality and trace IDs; UTC alone doesn't restore causality. |
| TLS certificate not yet valid or expired | Clock error or genuine cert problem | Compare approved clock evidence with certificate validity and ownership; never bypass TLS checks. |
| Job missed after suspend/reboot | Timer/scheduler policy, clock initialization, service failure | Reuse Files 31–32; inspect trigger, service result and independent artifact, not just time. |
| Large clock correction proposed | Serious clock discrepancy | Escalate; assess database, queue, lease, authentication and running workload impacts before approved intervention. |

For an authorized systemd guest, a bounded log query for the already identified provider could be `journalctl -u chrony.service -b -n 20 --utc --no-pager -o short-iso-precise` (replace the literal unit only with the actual known provider unit). It reads log history; does not force synchronization. A missing or restricted journal is not proof nothing happened. Inspect only your authorized service scope, redact server addresses and identities, record exit status and observed timestamp convention. Log messages may have been generated before the clock correction, and application timestamps embedded inside message text are not necessarily normalized by `--utc`. Use same-boot monotonic journal output where appropriate (`-o short-monotonic`), not across boots/hosts.

### 8.1 Guided simulated incident (S)

An isolated report worker is expected to run at 02:15 Kolkata Monday. Its scheduler uses UTC. The operator entered Monday 02:15 UTC. Logs show a completion at Monday 02:15 UTC. The service is active, chrony reports a selected source with fresh samples and an estimated error of 13.4 ms; no evidence of gross time error.

First convert desired schedule: Sunday 20:45 UTC. Actual run: Monday 07:45 Kolkata. Difference = 5 h 30 min. The evidence is consistent with a timezone/weekday configuration error, not evidence that the system clock needs a 5.5-hour adjustment. Confirm actual daemon schedule semantics and approved intended schedule, review job outcome and missing work, then propose a reviewed schedule correction in an admitted guest. Do not reschedule live here. After any authorized future change, verify next expected calendar match and actual bounded job completion, plus no duplicate or missed work. Record source version and rollback; avoid changing clocks to match a job expression.

### 8.2 Guided simulated time incident (S)

A service has an active time daemon, but `tracking` says `Leap status: Not synchronised`, no selected source, `Reach=0`, and LastRx unavailable. Another service rejects an expiring signed token. Conclude **time quality unverified**, not that time is definitely wrong by a particular amount or that the token is valid. Inspect local daemon and configured source, approved reachability evidence, and an independent trusted reference through the environment owner. Separate authentication configuration from time health. If confirmed offset exceeds the application's tolerance, the service owner and infrastructure owner must determine safe correction, possibly draining or pausing affected work according to their runbook. Recovery requires checking fresh samples, residual error, successful legitimate authentication and impact of already rejected operations. Never extend token lifetimes or disable verification just to make a test pass.

## 9. Compatibility, safety and engineering trade-offs

| Environment | What you can demonstrate | Limitations and fallback |
|---|---|---|
| Native supported Linux | Non-root `date` and private fixture; approved read-only status | No host settings or privileged RTC access. |
| Disposable VM | Full read-only inspection of its already configured provider | Virtual RTC, guest pause/resume and hypervisor integration affect time. A guest snapshot is not evidence of accurate current time; never alter host time. |
| WSL 2 | Linux shell formatting and fixture in Linux home; manager queries where supported | Clock behavior depends on Windows/VM integration and release; do not alter Windows or WSL settings. If bus/provider absent, mark live provider competency pending. |
| Container | Formatting and private fixture, often shared host realtime | Linux time namespaces do not virtualize CLOCK_REALTIME; they can offset certain monotonic/boottime clocks. Never give privileged capabilities or run a time daemon with host clock-write access for practice. |
| No manager/chrony utility | Fixed-instant calculations and simulated status interpretation | Cannot demonstrate live provider status or source freshness. |
| Cloud guest | Same observation with approved platform time provider | Follow platform guidance for source, leap policy, time service ownership and VM integration; no paid instance required here. |

Choose only necessary tools: a lightweight existing client may be sufficient for ordinary workloads; chrony provides richer measurements and policies for more demanding environments. Requirements differ by workload, approved source availability, hardware and uncertainty. Multiple competing clock controllers can interfere; identify the owner rather than enabling an extra daemon. No universal precision claim is made. Use the local release documentation (`man timedatectl`, `man chronyc`, `man chrony.conf`, `man clock_gettime`, `man hwclock`, `man date`) where installed; consult the already configured distro/guest owner when missing. Do not buy a hardware clock or provision a second VM just to compare outputs.

## 10. Industry applications — where this foundation matters

| Discipline | Practical example | Evidence and boundary |
|---|---|---|
| Software engineering / backend | Request duration, timeout, certificate validation | Monotonic elapsed time; UTC event time; validate certificates without disabling checks. |
| Data engineering | Daily partition naming, data freshness, late-arriving records | Explicit event time vs ingestion time; UTC plus business timezone rules; partition completeness independent of schedule. |
| DevOps / SRE | Incident timeline and maintenance jobs | Correlate bounded logs, time-provider status, boot IDs and trace IDs; measure quality, not daemon activity. |
| MLOps / ML engineering | Model-version creation timestamps and periodic checkpoint inventory | Use UTC and version IDs, check actual artifact/digest; timestamps alone do not establish reproducibility or correctness. |
| Generative AI / AI infrastructure | API request latency, usage accounting, training job evidence | Monotonic latency and UTC reporting, request IDs and explicit billing windows; no paid requests for this lesson. |
| Distributed systems / cloud | Token validity, leases, time-based coordination and cross-host event ordering | Time uncertainty and skew budgets; protocol-specific guarantees. Clock agreement alone cannot establish causal ordering or exactly-once execution. |

Imagine two hosts with clock errors bounded by ±10 ms and ±20 ms respectively under an accepted time policy. The difference between their recorded timestamps may have up to 30 ms of clock error by triangle inequality, even if they report the same timezone. A recorded 12 ms gap is insufficient to prove event order by clocks alone; a gap exceeding the combined bound can establish chronological order of the timestamped events under those assumptions, not causality or end-to-end execution correctness. Use trace/request identifiers and ordering protocols in later engineering modules. For cost accounting, align billing window definitions and do not mistake host timestamps for provider-authoritative metering.

## 11. Independent exercises (no complete solutions)

### Beginner — explain and calculate

1. Draw hardware RTC, clocksource, kernel realtime, monotonic clock and timezone conversion. Explain which values a reboot can affect and why an RTC can be wrong.
2. Convert 2026-12-08 21:50 UTC to Kolkata and convert 2026-12-09 01:10 Kolkata back to UTC. Specify dates, offsets and weekday if used in a schedule.
3. Explain why changing the display zone cannot fix incorrect UTC. Explain why two timestamp strings without offsets may be ambiguous.
4. A clock runs 18 ppm slow for six hours without correction. Calculate offset accumulation and state the assumption. Distinguish this from a measured `Last offset`.

### Intermediate — apply and interpret

5. Compute offset and delay for t1=2000 ms, t2=2045 ms, t3=2055 ms, t4=2080 ms. State sign convention and one uncertainty source. Show each calculation.
6. A source reports `Poll=8`, `Reach=177`, `LastRx=500`, state `?`. Convert poll and reach, explain what the evidence does and does not establish; do not assume the cause of `?`.
7. Tracking shows system time 0.0015 s slow, root delay 0.030 s, root dispersion 0.006 s. Compute the conditional error estimate in ms and compare with an assumed 10 ms target. Identify conditions needed to trust the estimate.
8. Given two distinct explicit-offset timestamps around a DST change, construct a small independent GNU date comparison and verify epoch ordering. Use a different fixed date from the guided exercise. Do not change system settings.

### Advanced within scope — troubleshoot and defend

9. Independently conduct a read-only status inspection of an approved guest, with the actually installed provider. Record freshness, offset, uncertainty and version. If unavailable, interpret an instructor-supplied synthetic report and mark live evidence pending. Do not install or reconfigure services. Defend your conclusion without merely citing `active`.
10. Design a private synthetic log-normalization exercise with a different pair of events, one valid input and one invalid input. Predict statuses, verify exact output, preserve previous successful output on error, recover and clean up. Use your own implementation and no actual customer data.
11. A scheduled job ran two hours late after a VM resumed. Construct at least three hypotheses (schedule zone, clock accuracy, scheduler/service state) and an evidence-based investigation. Explain when to escalate instead of correcting time.
12. Two nodes report a request event and a response event with nearly equal timestamps; their stated uncertainty exceeds the gap. Explain whether chronological or causal order follows and identify additional evidence needed. Propose a minimal operational time-quality gate for a local service, specifying source trust, freshness, tolerance and unknown-state behavior, not a universal number.

Hints only: use explicit UTC offsets; compute signed differences with consistent units; decode octal in eight binary positions; separate query success, daemon status, sample freshness and measurement quality; preserve independent result oracles and use unique synthetic fixtures. Review full solutions only after your own attempt with your mentor.

## 12. Evidence, acceptance and mastery verification

Maintain a small evidence record for each exercise. The following is a template, not completed evidence.

| Field | Record your result |
|---|---|
| Lesson and environment | File 33; native/VM/container/WSL; distro, versions; authorized scope |
| Safety class and target | R or F; private fixture; no clock/daemon changes |
| Prediction | Expected offset, date rollover, query or script status, sample interpretation |
| Observed result | Actual output/status, reference/sample age; redact host details |
| Independent check | Manual calculation, expected byte comparison, explicit epoch equality, provider-specific cross-check |
| Discrepancy | Why it differs; unknown/unsupported fields; stop or remediation |
| Recovery and cleanup | Evidence fixture removed or retained under control, no unauthorized changes |
| Evidence class and mastery decision | D/I/S/E/P; demonstrated, pending or needs remediation |

Suggested lesson-level acceptance (proposed, not a replacement for module-level mastery): explain the three clock roles without notes; accurately convert timestamps including boundary cases; correctly calculate ppm, NTP offset/delay and conditional uncertainty; distinguish time display and synchronization; interpret chrony status and source states; produce a successful and negative fixed-instant/fixture test with independent checks; inspect an actual provider in an authorized guest, or explicitly mark that live skill P; diagnose at least one incident independently and defend a safe plan. No uncontrolled clock writes, root escalation, unapproved network tests, or disclosure of private logs. A safety violation or unexplained mismatch prevents marking the affected skill demonstrated. Correct the reasoning and retest safely. Simulation proves reasoning, not live daemon competence; this lesson does not require intentional loss of synchronization, clock adjustment or provider reconfiguration.

## 13. Knowledge consolidation and handoff

Remember the separation: RTC helps initialize or retain time; kernel realtime supplies calendar timestamps; monotonic clocks measure intervals; timezone rules render instants; a time daemon estimates and disciplines the shared clock; provider status and uncertainty provide evidence, not a universal guarantee. A service being active is not proof of clock accuracy. UTC is useful for correlation but not a distributed ordering protocol.

Proceed to [34 — hostnamectl, localectl and host configuration](34-hostnamectl-localectl-and-host-configuration.md), which owns host identity and locale. Integrate time-zone and execution evidence in [Lab 07 — scheduled job with cron or systemd timer](../Labs/07-scheduled-job-with-cron-or-systemd-timer.md) and later [Project 02 — local service operations and log retention runbook](../Projects/02-local-service-operations-and-log-retention-runbook.md). Subsequent Linux networking and performance modules own remote diagnostics and detailed measurement; distributed time protocols, enterprise fleet policy and advanced infrastructure engineering belong downstream. No earlier file or original numbering is changed.
