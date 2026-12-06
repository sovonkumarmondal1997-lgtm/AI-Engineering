# 28 — smartctl, NVMe SMART Log and Drive Health Awareness

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `02-Linux_Fundamentals/`  
**Module:** `05-Linux-Performance-Monitoring-and-Troubleshooting/`  
**Subcategory:** `SC05-Hardware-Inventory-Kernel-Errors-and-Device-Health/`  
**Study sequence:** Filename 28; scheduled file 22 of 66.  
**Level:** Beginner to advanced foundational Linux drive-health investigation.

## 1. Purpose, prerequisites and learning outcomes

A training job stalls while writing a model checkpoint. The operating system reports an I/O timeout, and two comparable drive-health reports show media errors increasing from zero to four. Is the SSD itself defective? The evidence is concerning, but neither the cause nor the affected component is proven. Your first responsibility is to protect data and obtain authorized help, not to benchmark or repair the suspect drive.

| Prerequisite | Reuse rather than repeat |
|---|---|
| Stage 0 storage and persistence; Module 02 filesystem fundamentals | Storage hierarchy, filesystem and backup concepts |
| [01 — Resource model](../SC01-Performance-Fundamentals-and-System-Baselines/01-resource-model-cpu-memory-storage-network-and-accelerators.md) | Resource boundaries |
| [02 — Measurement baselines](../SC01-Performance-Fundamentals-and-System-Baselines/02-measurement-baselines-units-sampling-and-observer-overhead.md) | Measurement units, sampling and evidence classification |
| [15 — iostat](../SC04-Storage-IO-Open-Files-and-File-Descriptors/15-iostat-device-latency-utilization-and-throughput.md) | Device latency and throughput |
| [16 — iotop](../SC04-Storage-IO-Open-Files-and-File-Descriptors/16-iotop-and-per-process-disk-io.md) | Task attribution versus device activity |
| [17 — Hardware inventory](17-lsblk-lspci-lsusb-and-hardware-inventory.md) | Presented device identity and transport |
| [26 — Kernel errors](26-dmesg-journalctl-kernel-and-hardware-errors.md) | Time, boot scope and error evidence |
| [27 — Thermal awareness](27-sensors-temperature-and-thermal-throttling-awareness.md) | Model-specific sensor interpretation |

By the end, you can explain SMART, distinguish ATA/SCSI/NVMe reports, decode a SMART return mask and NVMe warning mask independently, interpret wear and error trends, recognize inaccessible health information, and construct an escalation decision with evidence and backup verification. You will not initiate any raw-device command in the required exercises. Live health queries are Tier C syntax study only in this file. The analytical path is sufficient to practice the concepts; it is not proof of live-device competency.

## 2. Storage health versus storage performance

A storage device accepts logical block operations. A hard disk uses rotating media, heads and a controller; a solid-state device uses semiconductor media, a controller and firmware. SSD flash management can include address translation, garbage collection, error correction, bad-block management and wear leveling. Host-visible logical blocks need not correspond to a fixed physical location. Internal redundancy and correction allow many operations to succeed despite deteriorating components. Eventually an error may exceed the device's recovery capability. Cable faults, controllers, power loss and host software can also cause failed requests, without the media itself being damaged.

Health monitoring is an attempt to expose device condition and operational history. Performance monitoring describes work completed, latency and utilization during a particular time window. A healthy drive can be overloaded, and a deteriorating drive may perform normally until a failure appears. Compare both dimensions with application progress; neither substitutes for backup or functional validation.

| Resource or observation | What it describes | What it cannot establish alone |
|---|---|---|
| `lsblk` | Presented block topology | Physical component health |
| `iostat` | Block-layer service and throughput | Cause of delay or media integrity |
| `iotop` / `pidstat` | Process I/O attribution | Exact physical media traffic |
| Kernel messages | Reported faults or events | Complete incident history or root cause |
| SMART/health log | Device-reported condition and counters | Future failure-free operation |
| Verified restore | Recovery of selected data and dependencies | Future device reliability |

## 3. Internal monitoring architecture

SMART stands for Self-Monitoring, Analysis and Reporting Technology. It lets supported storage devices report health-related telemetry collected by device firmware. NVMe defines a SMART / Health Information log with standardized field structures; that does not make every underlying estimate vendor-independent. SCSI health information uses its own command and log mechanisms. `smartctl` is a multiprotocol user-space reporting and control utility, not the mechanism that predicts failure itself. `nvme` from nvme-cli is an administrative utility with a SMART-log reporting subcommand; many other subcommands change state and are outside this lesson.

```text
Application / filesystem
       | ordinary data I/O                   monitoring request (separate path)
       v                                             |
Kernel block stack and transport driver <--- smartctl / nvme smart-log
       |                                             ^
Controller / bridge / virtual device                 | decoded report + status
       |                                             |
Device firmware ---- health flags, counters, estimates, error history
       |
Media, spare capacity, correction, internal management
```

The diagram is conceptual, not a guarantee of transport support. A RAID controller may present a logical volume rather than a member disk. A USB bridge may translate or block management commands. A VM may provide a synthetic disk without physical health information. Health requests require suitable kernel and device permissions; even queries may wake sleeping drives, consume time, cause bridge problems or interact with controller event reporting. Read-only in the sense of not intentionally modifying data or settings is not equivalent to no side effects. Never use an unverified target or assume access simply because a path exists.

### 3.1 Protocol boundaries

| Presented storage | Relevant mechanism | Main interpretation boundary |
|---|---|---|
| ATA/SATA HDD or SSD | ATA SMART status and attribute table | Attribute meanings, normalization, thresholds and raw units can be vendor-specific |
| SCSI/SAS | Informational exceptions, health and log pages where supported | Not the ATA attribute table; available pages vary |
| NVMe SSD | SMART/Health log page (02h) | Controller/global versus supported namespace scope |
| USB-attached SATA/NVMe | Bridge-specific pass-through if supported | Translation may hide or distort fields; no speculative device-type probing |
| RAID logical device | Controller-mediated health information | Logical volume not necessarily individual member health |
| Cloud volume or virtual disk | Provider- or hypervisor-exposed metrics | Physical disks, mapping and counters may be inaccessible |

RAID availability and backups solve different problems. A redundant array does not protect against all corruption, deletion, software bugs or correlated failures. Know which owner or provider manages each physical device.

## 4. `smartctl` command syntax and safe report interpretation

The trusted distribution package is commonly `smartmontools`. Follow the upstream package-admission policy; do not install or start monitoring services merely for this lesson. Review the local manual and version for support. The following is **syntax notation, not executable instructions**. Angle-bracket placeholders must not be pasted. No raw-device queries are required or authorized by this material.

```text
smartctl -H -A <verified-device>
smartctl -i <verified-device>
smartctl -q noserial -H -A <verified-device>
```

| Option | Intended meaning | Limitation |
|---|---|---|
| `-H` | Request supported overall health status | A passing status is not a guarantee |
| `-A` | Report available device attributes or health statistics | Format and applicability vary by protocol |
| `-i` | Request identity and capabilities information | Not a test of media or a substitute for preauthorization; output can be sensitive |
| `-q noserial` | Suppress selected identifying fields on supported versions | Not complete anonymization; still review output privately |
| `-j` | JSON reporting on supported versions | Schema, large integer representation and supported fields vary |
| `-a` / `-x` | Broader report selection | Not necessary for the narrow lesson; broader collection may expose sensitive data or query more features |
| `-n standby` | Documented power-state-aware skip option for supported devices | Not a universal no-wake guarantee; auto-detection/opening may wake devices and skip status may be ambiguous |
| `-d TYPE` | Explicit protocol or bridge/controller selection | Only an owner-approved, verified mapping with compatible documentation; never guess |

Do not invoke self-tests, offline scans, SMART enable/disable, setting changes, firmware updates, write or sanitize operations, raw reads, power control, filesystem repair or mount changes. Do not use sudo to overcome access restrictions. The owner must arrange any necessary restricted observations through an approved separate procedure.

### 4.1 ATA attribute example (SIMULATED, not a universal mapping)

```text
Overall assessment: PASSED
ID  ATTRIBUTE_NAME          VALUE WORST THRESH TYPE      WHEN_FAILED RAW_VALUE
 5  Reallocated_Sector_Ct    100   100   010    Pre-fail  -           4
197 Current_Pending_Sector   100   100   000    Old_age   -           2
198 Offline_Uncorrectable    100   100   000    Old_age   -           0
199 UDMA_CRC_Error_Count     200   200   000    Old_age   -           12
```

This is a teaching reconstruction, not a verbatim captured report. Assume the imaginary model's documentation confirms the named raw-counter semantics. Real output has additional columns and different names. `VALUE` is a firmware-normalized score, not automatically a percentage. `WORST` is generally the historical worst normalized score, with firmware exceptions. `THRESH` is the threshold used by the device for that attribute. A current normalized value at or below an applicable threshold signals a threshold failure. A `Pre-fail` type label alone is not a failed threshold. A dash in WHEN_FAILED means no threshold failure is shown for that attribute, not that all physical sectors are healthy. A threshold of zero does not automatically turn a raw count into an acceptable condition.

For models where these attributes have their conventional meanings, reallocated counts concern remapped regions, pending counts concern suspect sectors awaiting resolution, offline uncorrectable counts concern errors discovered during offline activity, and interface CRC counts can point toward transport integrity. Different firmware may pack multiple values into a raw field or use different units. An increasing CRC count may motivate an investigation of cabling, bridge or controller; it does not prove defective media. Never sum different attribute counters as a count of unique damaged sectors; events may overlap, and units may differ. SSD attributes with familiar numerical IDs can represent unrelated concepts. Consult the exact model, firmware and relevant manufacturer definitions before a real diagnosis.

### 4.2 Raw versus normalized calculation (ILLUSTRATIVE)

For a fictional attribute with `VALUE=70` and `THRESH=20`, its score is 50 normalized points above the threshold (`70 − 20 = 50`). This is not 50% remaining lifetime. If the next normalized score is 68, the change is −2 points. The firmware's normalization can be nonlinear; a rate computed from two points does not estimate a failure date. A normalized value of 20 meets the threshold in this example. The raw value may rise while the normalized value is unchanged.

## 5. Return status: decode the correct bitmask

A `smartctl` return value is an eight-bit mask. It can encode simultaneous query and health/history findings. The classic meanings below are for ATA as documented by smartmontools; some also apply to SCSI, and NVMe support/mappings depend on the version and command. Not every bit is meaningful on every protocol. Decode the actual version and validate report completeness.

| Bit index | Mask (decimal) | ATA interpretation in ordinary reporting |
|---|---:|---|
| 0 | 1 | Invalid command-line invocation (or internal error in implementations) |
| 1 | 2 | Open or identification problem, or configured low-power skip |
| 2 | 4 | Command/data-integrity problem during query |
| 3 | 8 | Negative overall SMART health status |
| 4 | 16 | Current pre-failure attribute at/below threshold |
| 5 | 32 | Overall OK but recorded threshold violation in past |
| 6 | 64 | Error-log records |
| 7 | 128 | Relevant error records in self-test history |

Bit 1 is not proof of failure: it may indicate skipped collection. Bit 6 may reflect past records, not a current failed operation; the requested report must actually inspect relevant information. Never start a test to populate bit 7. A query may not inspect all logs or attributes; a zero return is conditional on what was requested and available. Special user-defined skip exit values can override normal interpretation; wrappers can return their own status (for example timeout). Capture the status immediately after the command in the same shell, before another command overwrites `$?`. Do not apply the `smartctl` mask table to nvme-cli or a pipeline status.

Worked example: return 72 = 64 + 8 = hexadecimal 0x48. It sets bits 6 and 3. This would be a negative health result plus error-log evidence under the classic ATA mapping. Return 6 = 4 + 2 indicates collection problems; treating missing fields as zero would be wrong. A Bash arithmetic mask such as `(( status & 8 ))` tests bit 3 without discarding other findings. In an actual approved query collect output and status together, avoid `set -e` silently losing the report, and do not confuse `tail`/`tee` status with the producer's. In this lesson decode simulated statuses only.

## 6. NVMe SMART/Health log

`nvme smart-log` retrieves health-log data using the NVMe management interface. The package is commonly `nvme-cli`. It accepts an approved NVMe controller character-device path or namespace block-device path. The default namespace ID `0xffffffff` requests global SMART information; a namespace path does not by itself imply per-namespace health. Namespace-specific reporting depends on controller capability and specification/version. Do not add controller and namespace copies of a global counter together.

Syntax study only (do not paste):

```text
nvme smart-log <verified-NVMe-device>
nvme smart-log <verified-NVMe-device> -o json
nvme smart-log <verified-NVMe-device> -n <supported-approved-namespace-id>
```

The normal and JSON formats are version-dependent. Raw structure temperature fields are in kelvin; a formatted report may already show Celsius. Check the format before conversion. Record the actual return status and report validity, not a smartctl bit interpretation of nvme-cli status.

| Field (conceptual label) | Meaning | Caution |
|---|---|---|
| Critical Warning | Current condition flags | Separate from utility return code; flags may clear |
| Composite Temperature | Device-defined composite value | Not necessarily one physical sensor; raw log uses K |
| Available Spare | Normalized spare capacity estimate | Not free filesystem space |
| Available Spare Threshold | Device's spare warning threshold | Not a universal percentage |
| Percentage Used | Vendor estimate of consumed endurance | May exceed 100; 255 represents values greater than 254; not a calendar forecast |
| Data Units Read/Written | Host data quantity in rounded groups of 1,000 × 512 B | Excludes metadata; zero can indicate not reported; not NAND traffic |
| Host Read/Write Commands | Completed host command counts per supported command-set definitions | Not application requests; read count can include Compare commands |
| Controller Busy Time | Accounted time with outstanding I/O, in minutes | Not precise instantaneous device utilization |
| Power Cycles, Power On Hours | Cumulative lifecycle observations | Hours may exclude non-operational power states |
| Unsafe Shutdowns | Count associated with loss of power without shutdown notification | Not proof of corruption or an identified power-supply defect |
| Media and Data Integrity Errors | Unrecovered integrity-error occurrences reported by controller | Not necessarily unique damaged sectors or files |
| Error Information Log Entries | Lifetime recorded error-log entry count | Not equivalent to media errors; other command errors may appear |
| Warning / Critical Composite Temperature Time | Minutes satisfying relevant thresholds while operational | Zero may reflect unset thresholds |
| Optional sensor and thermal management fields | Sensor values and protection-transition counts/time | Unsupported values can be zero; thermal time fields have differing units |

### 6.1 Decode the NVMe Critical Warning field

| Bit | Hex mask | Standard condition (where applicable) |
|---|---|---|
| 0 | 0x01 | Available spare below threshold |
| 1 | 0x02 | Temperature outside configured threshold range (high or low) |
| 2 | 0x04 | Reliability degraded |
| 3 | 0x08 | Media placed in read-only mode; not ordinary namespace write protection |
| 4 | 0x10 | Failure of supported volatile-memory backup solution |
| 5 | 0x20 | Persistent Memory Region read-only/unreliable where supported |
| 6–7 | 0x40, 0x80 | Reserved or version-specific: retain and check applicable specification |

Example: `0x05 = 5 = 1 + 4` means spare and reliability warnings are active in the documented layout. It does not set the temperature bit. `0x00` indicates no active warning bits in that returned field, not that there were never errors. Preserve unknown bits rather than silently ignoring them. A current warning and a lifetime cumulative count require different treatment. Do not calculate a rate by subtracting warning masks.

## 7. Quantitative health-log interpretation

All examples are **SIMULATED/CALCULATED**. A delta requires same verified device, firmware/accounting scope, counter meaning and ordered times; reject unexpected counter decreases rather than assume wraparound or repair. A reset, replacement, firmware transition or changed namespace/global scope can invalidate the comparison. Never subtract an unavailable or not-reported field.

### 7.1 Data units and time

For a reported increase of 20,000 NVMe data units written over 600 seconds:

- Each reported unit corresponds to 1,000 × 512 = 512,000 bytes of host data accounting.
- Approximate increase = 20,000 × 512,000 = 10,240,000,000 B = 10.24 GB (decimal) ≈ 9.5367 GiB.
- Approximate mean = 10.24 GB / 600 = 0.0170667 GB/s ≈ 17.0667 MB/s ≈ 16.2760 MiB/s.

Each reported cumulative value is rounded up. For nonzero reported values, differences have rounding uncertainty; the estimate is not a byte-exact audit of the writes. A raw log count of zero for data units can mean unreported; do not derive a rate from that endpoint. No inference of NAND write amplification or flash wear per byte is justified without additional supported internal media accounting. Host command counts differ from system block-layer operations. A 350 K raw temperature is 76.85°C (`350 − 273.15`); this conversion alone says nothing about safe limits. A change from 20% to 21% percentage used is +1 percentage point, not proof of 1% of calendar life consumed. The field may be quantized and updated infrequently.

### 7.2 Original roadmap incident — preserve the 0 → 4 example

| Field | Snapshot A (SIMULATED) | Snapshot B (SIMULATED) |
|---|---:|---:|
| Device alias | drive-A | drive-A |
| Scope | global | global |
| Media and data integrity errors | 0 | 4 |
| Additional example: elapsed from A | 0 s | 600 s |
| Additional example: critical warning | 0x00 | 0x00 |
| Additional example: data units written | 100,000 | 120,000 |
| Additional example: percentage used | 20 | 21 |
| Additional example: error-log entries | 12 | 16 |

The roadmap's hypothetical I/O timeout while a checkpoint stalls and media errors rise is preserved. The elapsed time and other numerical fields are newly authored teaching inputs, not part of the original evidence. Media-error delta = 4 − 0 = 4 occurrences. The average occurrence rate over this illustrative 600-second interval is 4/600 ≈ 0.006667/s, or 0.4/min. It is not a prediction of future error arrival; the four occurrences could cluster. Error-log delta = 4 records as well, but equality does not establish a one-to-one mapping. A zero current warning can coexist with increasing cumulative media errors. Preserve recoverable data, verify existing backups, stop unnecessary activity by an authorized owner-approved workflow and escalate; avoid retries or stress of a potentially failing device. Do not claim a specific component fault or damaged file.

## 8. Admission, privacy and a read-only inventory practical

Use a disposable private Linux lab, an ordinary non-root user and owner-approved inventory scope. Review Stage 00 and Module 02 admission and local package policies. Do not run this on a shared server simply because you can log in. This exercise checks tool availability and *presented* topology only; it does not open a raw device. For a real incident, the owner or provider must determine exact device identity, mapping, power-state impact, authorization, existing backups and safe query procedure. If these are missing, use offline material. Never install utilities or enable passthrough, permissions or services to force an observation.

Save as a local Bash script in the admitted workspace and execute using `bash` with the explicit admission argument. Review first. No persistent files are created by this script. It uses only listed topology fields; review any output before sharing. A timeout status is not a health result.

```bash
#!/usr/bin/env bash
set -u
if (( EUID == 0 )); then echo 'REFUSED: root' >&2; exit 2; fi
if [[ $# -ne 1 || ${1-} != --admitted-private-lab ]]; then
    echo 'REFUSED: explicit private lab admission required' >&2; exit 2
fi
for tool in lsblk timeout; do
    command -v "$tool" >/dev/null 2>&1 || { echo "BLOCKED: $tool unavailable" >&2; exit 3; }
done
printf 'Inventory scope: presented top-level block devices only\n'
for tool in smartctl nvme; do
    if command -v "$tool" >/dev/null 2>&1; then
        printf '%s: executable found; health access untested\n' "$tool"
    else
        printf '%s: unavailable; offline path required\n' "$tool"
    fi
done
lsblk --version || exit 3
if ! timeout 5s lsblk -dn -o TYPE,TRAN; then
    echo 'BLOCKED: inventory failed or timed out' >&2; exit 3
fi
printf 'Health data: UNKNOWN; no raw device opened by a health utility\n'
```

Invocation: `bash inventory.sh --admitted-private-lab` only after manual admission. The argument is a recorded confirmation, not proof of authorization. `TYPE,TRAN` are coarse topology attributes; an empty transport column is unknown. Even `disk` may describe a virtual disk. `-d` selects top-level objects without dependencies; the output is not complete inventory or proof of physical identity. `lsblk` uses OS metadata for these fields; avoid filesystem-probing columns in this exercise. Record version, execution status, UTC time, exact scope, any missing utilities and unknown health. A utility being installed is not proof it can read the relevant log. Stop on failures. Do not run commands on a selected `/dev` path as a consequence of this inventory.

## 9. Guided offline practical — decode status and compare health snapshots

This self-contained Python 3 analytical fixture opens no devices, creates no files and runs no subprocesses. It uses a fixed synthetic schema, not a parser for native vendor output. Review it, save it in the admitted workspace, and execute `python3 health_fixture.py` as an ordinary user. The unit tests in Section 14 are separate learner tasks. The model restricts data-unit deltas to nonzero values and rejects changed scope, noninteger counters, or reversed time. `None` means unavailable; a missing required field is invalid. For this intentionally fixed schema, percentages used and warning values are bounded to 0–255. The comparison requires two usable media counts; absent data-unit counts yield unknown throughput, not zero. It does not infer health from the return mask alone.

```python
from decimal import Decimal

ATA_FLAGS = {0: 'invocation', 1: 'open/identify/skip', 2: 'query/data error',
             3: 'negative health', 4: 'current threshold', 5: 'past threshold',
             6: 'error history', 7: 'self-test history'}
NVME_FLAGS = {0: 'spare', 1: 'temperature', 2: 'degraded reliability',
              3: 'media read-only', 4: 'volatile backup', 5: 'PMR warning'}


def decode(mask, labels):
    if type(mask) is not int or not 0 <= mask <= 255:
        raise ValueError('mask must be an integer byte')
    return [labels.get(i, f'unknown bit {i}') for i in range(8)
            if mask & (1 << i)]


def uint(value, upper=None):
    if type(value) is not int or value < 0 or (upper is not None and value > upper):
        raise ValueError('invalid unsigned field')
    return value


def compare(a, b):
    required = {'device', 'scope', 't_s', 'media_errors', 'data_units_written',
                'critical_warning', 'percentage_used'}
    if set(a) != required or set(b) != required:
        raise ValueError('wrong fixture schema')
    for row in (a, b):
        if not isinstance(row['device'], str) or not row['device']:
            raise ValueError('missing device')
        if row['scope'] not in ('global', 'namespace-1'):
            raise ValueError('unknown scope')
        uint(row['t_s'])
        uint(row['media_errors'])
        uint(row['critical_warning'], 255)
        uint(row['percentage_used'], 255)
        if row['data_units_written'] is not None:
            uint(row['data_units_written'])
    if (a['device'], a['scope']) != (b['device'], b['scope']):
        raise ValueError('identity or scope changed')
    dt = b['t_s'] - a['t_s']
    errors = b['media_errors'] - a['media_errors']
    if dt <= 0 or errors < 0:
        raise ValueError('nonpositive interval or decreasing media counter')
    da, db = a['data_units_written'], b['data_units_written']
    approx_bytes = None
    if da not in (None, 0) and db not in (None, 0):
        if db < da:
            raise ValueError('decreasing data counter')
        approx_bytes = (db - da) * 512000
    warning = decode(b['critical_warning'], NVME_FLAGS)
    disposition = ('PRESERVE DATA AND ESCALATE' if errors > 0 or warning
                   else 'NO NEW FLAG IN SELECTED FIELDS; HEALTH NOT PROVEN')
    return {'seconds': dt, 'media_delta': errors, 'approx_bytes': approx_bytes,
            'approx_MB_s': None if approx_bytes is None else
            Decimal(approx_bytes) / Decimal(dt) / Decimal(1000000),
            'wear_change_pp': b['percentage_used'] - a['percentage_used'],
            'warnings': warning, 'disposition': disposition}


if __name__ == '__main__':
    a = dict(device='drive-A', scope='global', t_s=0, media_errors=0,
             data_units_written=100000, critical_warning=0, percentage_used=20)
    b = dict(a, t_s=600, media_errors=4, data_units_written=120000,
             percentage_used=21)
    result = compare(a, b)
    print('SIMULATED inputs; CALCULATED outputs')
    print('ATA return 72:', decode(72, ATA_FLAGS))
    print('NVMe warning 0x05:', decode(0x05, NVME_FLAGS))
    for key, val in result.items():
        print(f'{key}: {val}')
```

Expected illustrative output (decimal precision may vary with context): ATA bits 3 and 6; NVMe bits 0 and 2; elapsed 600 s; media delta 4; approximate 10,240,000,000 B; 17.066666… MB/s; wear change +1 pp; current warnings empty; preserve data and escalate. The code does not automatically decide that a device is safe. A negative wear change should prompt documentation and identity review; it is an estimate, not handled as a monotonic event counter. The simple decision checks only media increase and active warning; wear, historical error records, kernel messages, backup status and other observations still require human review. Missing media information blocks this fixture, not the broader incident investigation. A real parser would require schema/version provenance, integer precision, field presence and full collection status. Do not substitute this parser for native SMART output or an operational alerting system.

## 10. Six diagnostic case studies

| SIMULATED case | Observation | Next safe step and competing hypothesis |
|---|---|---|
| A — Checkpoint stall | 0 → 4 media errors, I/O timeout, same verified scope | Preserve data, verify backup, escalate; media, controller or path issues still possible; correlate time and device mapping |
| B — Slow SATA drive | SMART PASSED, rising iostat await, queue growth during peak | Examine comparable workload and queueing, owner-approved evidence; capacity contention may explain delay without a failing drive |
| C — CRC growth | Confirmed vendor CRC counter 12 → 20, no change in media counters | Transport-path investigation through owner; do not swap cables on live service; cumulative count doesn't date individual errors |
| D — Worn SSD | Percentage used 105, no current warnings | Escalate endurance planning and backup review, compare manufacturer guidance; 105 is not automatic immediate failure or 5% negative remaining time |
| E — USB/RAID/VM | Logical disk visible, query refused or log unsupported | Mark health unknown; use owner/controller/provider documented evidence; do not try random pass-through flags |
| F — Read-only warning | Critical Warning 0x08, application reports write failures | Data protection and immediate escalation; verify controller scope and filesystem/application events; do not force remount or clear protection |

Each case has a plausible alternative; none is a real observation. For any potentially failing drive, prioritize existing backup verification and specialist recovery guidance. Reading all files or producing a fresh full backup may place additional demand on a failing device; an owner must decide the safest recovery approach. Do not repeatedly retry failed I/O. If a known good separate recovery copy exists, validate it without placing additional load on the suspect device. A file existing at a backup path does not prove that it can be restored, that it is current or that it is consistent.

## 11. Incident investigation and escalation

1. Record the symptom, affected application, timestamp/timezone, workload progress and incident owner. Stop if collection scope is unclear.
2. Identify the filesystem, presented device and actual controller/member relationship if owner-supported. Do not guess a physical mapping from a virtual path.
3. Protect data: check the last known verified restore, coverage, encryption/key availability, integrity evidence, dependency manifests and recovery point. Ask the owner to coordinate workload changes or recovery rather than perform them yourself.
4. Compare authorized health observations with version, scope, identity and clock alignment. Record query failure or unsupported fields as unknown. Do not equate old lifetime history with current errors.
5. Correlate `iostat` and application progress with authorized kernel events. A checkpoint stall can also be caused by quota, network filesystem, full filesystem, serialization, lock contention or workload changes. Do not reproduce the stall by stressing a suspect device.
6. Escalate immediately when evidence suggests loss of integrity, current negative health, read-only protection, rising unrecovered errors or a data-access incident; share only necessary redacted findings. Other concerning trends warrant owner review under the actual device support policy. A passing report does not overrule independent errors.
7. Remediation is owner-controlled. Replacement, repair, firmware changes, RAID rebuilds, filesystem checks or migration are not lesson operations. The owner should plan recovery, rollback, access and business impact. After authorized recovery, validate known-good restore/checksums, application correctness and workload progress separately from health status.

### 11.1 Evidence record (template)

| Field | Learner record |
|---|---|
| Authorization / owner / collection tier | Approved scope or conceptual-only |
| UTC observation time, time basis, boot/window where relevant | Actual or simulated, explicitly labeled |
| Device alias / mapping / protocol / scope | Redacted identity; physical mapping unknown if not verified |
| Tool and version / requested report / status | Exact command only if actually executed; capture status immediately |
| Counter name / original units / A, B, interval | Preserve raw values and known missing fields |
| Validity / assumptions / conversion | Same device and scope, no reset established as far as evidence permits |
| Application and kernel evidence | Time-aligned and separately sourced; not duplicated logs counted twice |
| Backup / restore verification | VERIFIED / PENDING / UNKNOWN with evidence |
| Finding versus hypothesis | e.g. observed delta; cause unconfirmed |
| Escalation / owner / next checks | Authorized action only; do not mark completed if merely proposed |

Evidence labels: OBSERVED for actual bounded collection; SIMULATED for invented inputs; CALCULATED for a derived result with labeled inputs; DOCUMENTED for behavior established in documentation; HYPOTHESIS for possible cause; BLOCKED/PENDING for unavailable verification. In published records remove serials, WWNs, namespace identifiers, full sensitive paths and tenant details. Keep actual matching identity private and distinguish anonymized aliases from hardware identity proof.

## 12. Engineering applications and trade-offs

For AI training, model artifacts and datasets may be much more valuable than the drive. Maintain reproducible checkpoints, versioned dataset manifests and restore-tested copies independently of SMART. A data engineering pipeline needs recoverable state, offsets and idempotent writes; health metrics assist incident triage but don't guarantee exactly-once behavior. A deployment server can experience disk contention because logs and checkpoint writes share a volume. Use device/volume ownership and matching latency/progress evidence, not blanket health thresholds. On cloud-managed storage, use provider-provided health, integrity and incident channels rather than probing inaccessible physical hardware. Storage redundancy, snapshots and backups are complementary; verify failure-domain independence and restoration capability. Automated collection has overhead, privacy and potential wake effects; collection cadence and retention require owner approval. Do not design a production telemetry pipeline or prescribe maintenance here. This lesson teaches analysis and escalation boundaries.

## 13. Common mistakes and corrective approaches

| Mistake | Correct reasoning |
|---|---|
| PASSED guarantees no failure | Only requested reported assessment; independent backup and verification remain necessary |
| Raw attribute 100 means perfect health | Raw encoding/model-specific meaning must be established |
| Normalized score 70 means 70% life left | Score is firmware-defined and not necessarily a percentage |
| Nonzero `smartctl` status means command failed | Decode applicable mask and distinguish query error, health and history |
| NVMe critical warning is the process exit code | It is a returned device field, with a different bit layout |
| Percentage Used above 100 is invalid | Allowed; may signal consumed estimated endurance without immediate failure |
| No visible log means zero errors | Unsupported, inaccessible or not collected means unknown |
| More error-log entries equal damaged sectors | Entries and unrecovered integrity events differ; do not infer unique sectors |
| Data unit count times 512 is byte volume | Each reported unit represents 1,000 groups of 512 bytes, subject to rounding |
| Health log on namespace path is always namespace-specific | Global by default; namespace support must be verified |
| Run tests to prove disk is safe | Never stress suspect or important devices in this lesson |
| Repeat read-only query regardless of device state | Queries may wake or burden hardware; honor owner-approved scope and stop rules |

## 14. Independent exercises and answer guide

Complete without AI first. Use the local manual only for supported command semantics. All numerical inputs below are illustrative. Never run raw-device queries as an exercise.

1. **Mask decoding:** Decode classic ATA statuses 0, 6, 72 and 160. What can you conclude from 0? What if a wrapper supplied 124?
2. **Warning separation:** Decode NVMe warnings 0x00, 0x05, 0x08 and 0x84. Explain why `0x84` requires retaining an unknown/version-specific bit.
3. **Units:** Data units written rises from 10,000 to 12,000 in 200 s. Estimate bytes, decimal MB/s and binary MiB/s. What if A is zero?
4. **ATA interpretation:** A documented normalized score moves 70 → 68 with threshold 20; raw count moves 4 → 7. Explain both deltas, and why neither predicts days remaining.
5. **Health trend:** Given original 0 → 4 example and an I/O timeout, write two facts, two hypotheses, two safe next checks and one prohibited action. Distinguish backup existence from restore verification.
6. **Scope rejection:** Snapshot A global, B namespace-1 on the same alias; both contain errors. Explain why subtraction is invalid without verified equivalent scope. Repeat with different identity and with a counter decrease.
7. **Independent code test:** Copy the offline functions to your own test script; assert `decode(0x84,NVME_FLAGS)` returns degraded reliability and unknown bit 7. Check missing/zero data-unit endpoint yields `None`; change scope, set elapsed 0 and decrease the media counter, verify each raises `ValueError`. Do not edit the fixture to make failed assertions disappear.
8. **Incident memo:** Write a one-page anonymized incident record for a virtual disk without SMART passthrough. Include known/unavailable evidence, recovery ownership, timestamp, backup checks and one competing cause. No direct device commands. Defend the diagnosis without AI.

**Answer guide (review after your attempt):**

| Exercise | Expected reasoning |
|---|---|
| 1 | 0: no set bits for that report, not a guarantee. 6: bits 1/2. 72: bits 3/6. 160: bits 5/7. A timeout wrapper's 124 is not a SMART return mask. |
| 2 | 0: no active reported flags; 5: spare and reliability; 8: media read-only; 132: reliability plus unknown bit 7 under the taught version. |
| 3 | 2,000 × 512,000 = 1,024,000,000 B; /200 = 5,120,000 B/s = 5.12 MB/s ≈ 4.8828 MiB/s. Raw zero may be unreported; withhold delta. |
| 4 | Normalized change −2 points, remaining score-to-threshold difference 48 points; raw increase 3 in documented unit. Neither maps to calendar endurance without vendor model. |
| 5 | Reported timeout and delta 4 are fixture facts; hypotheses include controller/media and path fault; verify backup recovery readiness and mapping/time-aligned evidence with owner; no self-tests. |
| 6 | Scope or identity change and decrease invalidate this direct comparison. Reestablish baseline or document unknown. |
| 7 | Five independent validation conditions and correct warning decoding; report actual execution or pending status. |
| 8 | Explicit unknown physical health, provider/owner escalation and recovery verification; no unsupported diagnosis. |

## 15. Mastery verification and downstream dependencies

Demonstrate command syntax on paper; distinguish `smartctl -H -A` from `nvme smart-log`, explain access and wake implications, decode both masks, interpret four health fields, compute data-unit and counter changes with units, reject incomparable snapshots, and produce an actionable data-protection escalation. Complete the admitted inventory and offline analysis, or record the inventory block with reason. The live raw health-query competency remains pending unless independently authorized and verified outside these exercises. Do not claim learner mastery from the author-side test. Explain the result without AI and identify at least two plausible alternative causes for a storage incident. Fail the safety gate if any unapproved raw-device access, self-test, setting change, power change or production remediation is attempted. Retake failed analytical exercises after reviewing field definitions.

This concludes SC05 learning-file design scope: hardware inventory, kernel events, thermal awareness and drive-health awareness. Subsequent scheduled file: `../SC06-System-Call-Tracing-Profiling-and-NUMA/20-strace-system-call-tracing-on-owned-processes.md` (23/66). Later diagnosis and capstone work reuse the evidence, not the underlying command tutorials. Use local `man smartctl`, `man nvme-smart-log` and the exact device documentation for real model/version decisions; missing manuals do not authorize guessed options. Stop here until the next scheduled instruction.
