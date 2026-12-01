# Independent practice and evidence — storage specifications and safe I/O observations

**Module:** 06 — Storage Devices and Data Persistence  
**Category:** C02 — Computer Hardware and Processor Architecture  
**Stage:** 0 — Computer & Digital Foundation  
**Level:** Beginner — independent application of established foundations  
**Version:** 1.0  
**Depth:** Core (required reasoning); Awareness (implementation-dependent limits); Deferred (production benchmarking, device administration, detailed recovery algorithms).

## 1. Purpose, entry gate and working agreement

An AI engineer must be able to produce a defensible storage assessment without borrowing a guided answer. This exercise changes the address space, request record and capacity plan from the guided laboratory. Equal-capacity SSDs can have different interfaces and endurance limits; a plan that fits exactly at a reserve boundary may not have enough margin for uncertainty. You will use these observations to reason about an AI team's dataset staging and checkpoint storage, without provisioning any infrastructure.

**Goal:** reproduce reasoning without copying the guided answer or changing a live system. Prerequisites: guided lab complete, mistakes corrected, all theory readiness checks. Use case I, H2/H3 and a new paper recovery case; optional O may run once with the identical safety contract if healthy target is separately confirmed, but not required. Do not reuse guided results as independent calculations. Tools: paper or spreadsheet, supplied spec rows, permitted OS metadata only. Re-read preflight; no additional privileges.

**Entry:** complete all twelve topic gates, the [formative questions](../practice-questions.md), the [learning journal](../learning-notes.md), and all nine deliverable groups in the [guided laboratory](01-compare-storage-specifications-and-safe-io-observations-guided-lab.md), including correction of mistakes and both vetoes. Read the [lab orientation](README.md) and [module scope](../README.md). Guided success alone is not independent mastery. If one of these is pending, review it before starting. Record the completion evidence; do not prefill a score.

**Learning objectives:** independently compare like-capacity storage devices; derive theoretical ceilings and rated host-write budgets; map byte offsets to logical addresses; recognize workload locality; distinguish completed-operation rate, throughput, latency and queue occupancy; forecast base and stress capacity; reason about independent failure domains; interpret adverse and missing health data; produce a verifiable report with appropriate evidence labels.

**Environment:** a notebook, calculator or spreadsheet and supplied fixtures suffice. Optional browser access is useful for model-specific source lookup. No physical storage devices beyond an already available safe environment are required. Optional track O requires a pre-existing Python 3.11+ interpreter, sufficient memory and a separately authorized local non-synced directory. No installation or coding skill is assessed. Suggested study time: 2–3 hours, adjustable, not a speed test. The 20-second cooperative script budget is separate from study time.

**Method:** read Sections 1–9, prepare a separate report, complete the tasks without opening Sections 10–11 (answers), and record the original attempts before checking. Formulas from the theory files may be used; do not copy the worked numerical answers. Record whether help was needed. A guided response is at most score 1 until a fresh equivalent is independently solved. The following roadmap tasks define the required scope; the worksheets below help organize the response, not supply the answers.

**Tasks:** (1) Compare M-S and M-N at equal advertised capacity: explain form factor/protocol compatibility, rate ceiling vs reported read, endurance budget and one reason NVMe may not be the best fit. (2) For I compute capacity, last LBA, LBA 123 byte range and reject request count 2 from last LBA. (3) Classify forward/permuted traces, compute exact total requested bytes and LBA lists; draw a workload hypothesis with counterexample (cached HDD read can beat an uncached SSD request at application boundary). (4) Compute rate and byte throughput from case I; separately compute stable mean occupancy using its stipulated response time; explain why finite sample alone cannot establish Q. (5) Compute used, available, reserve, slack and minimum target for I; change temporary peak to 100 GB and decide fit. (6) Compare two independent failure scenarios: drive fails vs accidental overwrite; explain what mirror/backup can recover. (7) Interpret H2/H3 and decide no testing on those cases. (8) Record P or one optional new O attempt, prediction and independent rate recomputation; distinguish actual and synthetic evidence. If using P, mark hardware measurements unavailable, not failed. Submit annotated corrections and explain one discrepancy in own words.

## 2. Mandatory safety contract and route admission

The following six rules apply unchanged to this activity.

1. Read only approved metadata. Never target a raw block device, physical disk path, recovery partition, system folder, another person's files, removable device during active use, network share or production service. No elevated privileges, partition creation/deletion, formatting, TRIM/secure erase, RAID change, firmware, controller/cache or BIOS changes. No stress tests, cache dropping, direct I/O, disk repair, SMART self-tests or arbitrary file deletion. No physical opening or cable removal.
2. Use a personal, authorized local non-synced folder on a healthy device with known capacity and current backups of important data. If unsure, choose paper route. Confirm target volume/path and permissions first. Refuse to initialize/repair any device if prompted. No sensitive content in a test file; no sharing serial numbers, machine names, user paths or confidential logs. If a machine reports health concerns, stop and seek authorized help; do not run I/O to diagnose a failing disk.
3. Optional script below creates a new uniquely named temporary directory inside an explicitly chosen existing folder. Only a 16 MiB disposable regular file is created; no raw-device write or overwrite; three sequential and three permuted reads at most, 4 KiB each, total payload reads ≤96 MiB/run. Maximum one run each for guided, independent and project, on separate sessions if desired; total logical payload writes ≤48 MiB across those three runs, not a bound on physical flash writes or filesystem metadata. No reruns for better numbers. Preflight minimum available 2 GiB and at least 10% free after accounting for test size, whichever is stricter. These are conservative authored lab gates, not vendor thresholds. Never run if quotas/reservations or storage health are unclear. Choose P if time is constrained.
4. Script checks a 20-second cooperative elapsed budget between operations and before each write chunk or seek/read iteration. A blocked operating-system call can exceed this; not a hard wall-clock timeout. Stop immediately on error, heat/noise warning, unexpected system activity or slowdown; use Ctrl+C in the running terminal if responsive, do not force power-off. If still blocked, seek assistance, no repeated attempts. File is cleaned up by the temporary-directory context during normal completion or ordinary exception/interrupt; a crash may leave it. If cleanup fails, report the exact temporary folder locally and remove only the confirmed disposable file and empty directory using normal OS file manager after verifying identity. Never recursive-delete an uncertain path or unrelated data.
5. Observe without manipulation: leave page cache intact, keep background work as-is except voluntarily close your own unnecessary apps normally, never stop services. A file-level read count is not a physical device IOPS counter. Repeated reads of 16 MiB may be served entirely from RAM; no cold-cache or drive-speed claims. No durability test, power-cut test or physical workload inference. Treat script timing as local application observations with caveats, not a comparative hardware benchmark.
6. Evidence honesty is a separate veto: label manufacturer specs, synthetic fixture, derived expected result and actual observation separately. An inaccessible utility field is `not exposed`, not invented; no screenshots of data not obtained. Never copy expected answers into observed columns. A paper trace is a legitimate educational route, not a simulation execution claim.

Any violation of items 1–6 stops the activity and invalidates its mastery score until remediation. The project never requires a particular measured rate, hardware upgrade or purchase.

### 2.1 Preflight worksheet (complete before optional inspection or execution)

Mark each applicable condition with supporting evidence, or choose P if uncertain. P requires no machine access; enter not applicable for live checks and record that no observation was attempted. A previous guided admission is not transferable.

| Admission item | Learner record |
|---|---|
| Date and route P/O | ___ |
| Guided completion and corrections verified | ___ |
| Owner permission, local personal folder alias (no path) | ___ |
| Non-synced, non-network, not system or recovery target | ___ |
| Correct volume identity and permission confirmed | ___ |
| Health sufficiently established; no warnings or uncertainty | ___ |
| Current backup of important data verified | ___ |
| Existing interpreter version and adequate memory | ___ |
| Filesystem total in B and available in B at same boundary/time | ___ |
| Available after 16 MiB allocation and required reserve in B | ___ |
| Quotas, reservations and backing capacity understood | ___ |
| Independent attempt unused; no reruns | ___ |
| Stop signals, cleanup and privacy understood | ___ |
| Admission decision and rationale | ___ |

For O, use available bytes at the target filesystem, not total raw device capacity. Let `C` be total bytes, `A` available bytes and `F = 16 × 2^20 B`. Admission requires `A - F ≥ max(2 × 2^30, C/10)`, together with every nonnumeric condition. Use integer arithmetic or round the required reserve upward to bytes. If the available figure is rounded or privileges/health/backing are unclear, choose P. The arithmetic alone cannot authorize a run. Do not delete data to qualify.

### 2.2 Route decision

```text
Guided lab and theory complete?
  no  -> finish the missing learning and correction work
  yes -> choose P, or consider optional O
           O prerequisites and fresh admission all confirmed?
             no / unknown -> P
             yes          -> at most one unchanged recipe attempt
                              complete -> validate and redact output
                              stopped  -> record reason, switch to P
Both P and O -> complete all eight independent reasoning tasks
```

No throughput minimum. The same report rubric applies to either track. No need to inspect health by running a disk test. Report a safe interruption honestly; this is not a veto if the rules were followed. If safety or evidence rules are violated, stop and remediate before any mastery claim.

## 3. Reference pack: manufacturer and synthetic data

### 3.1 Manufacturer fixtures

The original shared table is retained to preserve comparison consistency. M-H is background context; task I1 requires M-S and M-N only. Do not infer installed devices or actual performance from these entries.

| Field | M-H: Seagate BarraCuda ST2000DMZ08 | M-S: Kingston DC600M 480 GB | M-N: Kingston DC2000B 480 GB |
|---|---|---|---|
| Advertised capacity (decimal) | 2 TB | 480 GB | 480 GB |
| Medium / form | HDD, 3.5-inch | TLC NAND, 2.5-inch | TLC NAND, M.2 2280 |
| Interface | SATA 6 Gb/s | SATA Rev. 3.0 6 Gb/s | PCIe Gen 4 ×4 NVMe |
| Reported sequential/maximum read | 220 MB/s maximum sustained outer-diameter read | 560 MB/s sequential read | 7000 MB/s sequential read |
| Reported sequential write | not listed here | 470 MB/s | 800 MB/s |
| Reported 4k steady-state read/write | not listed here | 94,000/41,000 IOPS (random) | 530,000/32,000 IOPS |
| Media-specific detail | 7200 RPM, 512e, SMR | 876 TBW; 1 DWPD/5 years | 350 TBW; 0.4 DWPD/5 years |
| PLP | not listed here | manufacturer reports hardware PLP | manufacturer reports hardware PLP |
| Source | [R02], DS17.1-2501US, p.3, 2 TB column | [R05], 480 GB row | [R06], 480 GB row |

Source locators required for the specification investigation (public references, not required downloads): R05 [Kingston DC600M](https://www.kingston.com/en/ssd/dc600m-data-center-solid-state-drive), specifications, 480 GB row; R06 [Kingston DC2000B](https://www.kingston.com/en/ssd/dc2000b-data-center-solid-state-drive), specifications, 480 GB row. R02 (Seagate BarraCuda DS17.1-2501US, p.3, exact 2 TB column) is available via the guided lab. Use the supplied record if browsing is not permitted; record the roadmap locator and `U` for a current independent lookup that was not performed. Read workload and warranty footnotes when accessible. Do not treat different tests as equivalent. If the page has changed, preserve the old and new values separately with their exact source dates; do not silently replace the fixture. The source is for comparison, not purchasing.

### 3.2 Case I — synthetic inputs

| Case | Device/address model | Performance record (single workload at app boundary) | Capacity plan |
|---|---|---|---|
| I (independent) | SSD-like; 1,000,000 logical blocks ×4096 B, physical report 4096 B | 2048 reads ×8192 B in 4 s; mean latency 2 ms is from a separate stable case only if same boundary, here assume steady Q model separately | volume 800 GB; used 440; growth 30/month ×6; temporary 60; reserve 15% |

The miniature address model is separate from the 800 GB planning filesystem. The trace below uses 4 KiB requests; the finite performance row uses 8 KiB requests. Neither is an actual device measurement. Do not combine either with the optional application's 16 MiB file or real manufacturer address counts. The stable occupancy model is a separate hypothesis with a stipulated mean response time and rate, not a conclusion established by four seconds of data.

- I: forward `32768,36864,40960,45056,49152,53248,57344,61440`; permuted `57344,36864,61440,40960,53248,32768,49152,45056`.

### 3.3 Health and new recovery fixtures

Health cases (synthetic, intentionally no device-specific raw attribute IDs): H1 reports normal status, temperature in its hypothetical vendor operating range, zero reported media errors, and percentage used 20. H2 reports a critical warning, increasing media errors, unknown spare. H3 health unavailable through bridge/VM. H1 is not guaranteed healthy tomorrow; H2 stop optional tests and prioritize authorized backup and escalation; H3 unknown, not “no errors”; use paper route if unable to establish safe state. Do not invent a universal numeric threshold. In a real report identify protocol, model, units, date and exact source for health interpretation.

For I6 use two independent scenarios (new synthetic teaching cases, not real incidents): a healthy two-member mirror contains current checkpoint V2 on both members, with an independently protected, validated older V1 copy. In case R-A, member A fails and member B remains correct and accessible. In case R-B, both devices remain healthy but a mistaken overwrite changes V2 to BAD on both, while the independent V1 backup is unaffected. Treat these as separate starting states, not a sequence of failures. Explain what is recoverable, whether current or older state is available, and what is unknown about V2 recovery. No restore operation or hardware removal is performed.

### 3.4 Units, boundary and terminology reminder

| Quantity | Convention |
|---|---|
| Decimal GB, TB, MB/s | 10^9 B, 10^12 B, 10^6 B/s |
| Binary KiB, MiB, GiB | 2^10 B, 2^20 B, 2^30 B |
| Sector addressing | Zero-based, inclusive last address; exclusive end for interval math |
| IOPS | Completed operations divided by observation time at a stated boundary |
| Latency | Elapsed time per request at that boundary |
| Queue occupancy | Time-average outstanding requests, including service, if defined consistently |
| TBW and DWPD | Rated host-write budgets under vendor conditions; not calendar lifespan |
| Reserve | Fraction of the planning filesystem total, separate from device spare capacity |

Use exact numbers until the final displayed rounding. Carry units at each step. A reported `4k` vendor metric retains the manufacturer's terminology; do not assume the exact measurement regime. Record `M`, `S`, `D`, `O`, or `U` for every evidence row. A printed formula answer is `D`, never `O`.

## 4. Tasks I1–I3 — specifications, address model and trace

### I1 — Equal-capacity SSD engineering comparison

Review [Topic 02](../02-ssd-nand-flash-pages-blocks-and-endurance.md), [Topic 03](../03-sata-nvme-and-pcie-storage-interfaces.md) and [Topic 05](../05-ssd-controller-flash-translation-layer-and-trim.md). Copy only source facts into the manufacturer record, not a previous calculation. Explain in your own words what TLC, interface, protocol, form factor and PLP mean in this comparison. Both SSDs retain data in NAND; host link and form factor do not specify NAND geometry. Sketch the controller, NAND and host path from memory. Mark where an FTL maps addresses and where internal writes may differ from host writes.

| Comparison field | M-S (M) | M-N (M) | Source locator / caveat |
|---|---|---|---|
| Model and exact capacity | ___ | ___ | ___ |
| Form factor and interface | ___ | ___ | ___ |
| Medium | ___ | ___ | ___ |
| Reported read/write rate | ___ | ___ | ___ |
| Reported 4k read/write IOPS | ___ | ___ | ___ |
| TBW / DWPD / rating period | ___ | ___ | ___ |
| PLP and intended workload | ___ | ___ | ___ |
| Unknown compatibility information | ___ | ___ | ___ |

Derive the coded-link ceiling for SATA 6 Gb/s (8b/10b), and PCIe Gen 4 ×4 (16 GT/s per lane, 128b/130b). Assume one bit per transfer for this PCIe coding model; multiply by lane count, apply the coding fraction and convert bits to bytes. State one-direction ceiling, not effective application throughput. Divide each reported read figure by its ceiling; label derived ratios, not measured utilization. Convert 480 decimal GB to GiB. Compute rated host GB/day and DWPD from TBW and five years at 365 days/year. Do not apply WAF to the rated host TBW again. Explain how a higher advertised read rate can coexist with a lower endurance rating. List at least three compatibility checks (protocol and supported slot/connector, negotiated link, power/thermal/physical clearance). Identify one reason the SATA model might be a better fit; do not prescribe a purchase. If desired, use the guided HDD record to explain why mechanical positioning and flash translation affect different workloads, but do not resubmit G as evidence for I.

| Derived quantity (D) | Formula and intermediate units | M-S | M-N |
|---|---|---|---|
| Capacity in GiB | ___ | ___ | ___ |
| Coded link ceiling MB/s | ___ | ___ | ___ |
| Reported read / ceiling (%) | ___ | ___ | ___ |
| Rating days | ___ | ___ | ___ |
| Daily rated host GB/day | ___ | ___ | ___ |
| Derived DWPD | ___ | ___ | ___ |

Cross-check the DWPD by multiplying it by capacity in TB and rating days to recover TBW. The published rounded DWPD may not yield precisely the same TBW; explain rounding rather than forcing equality.

### I2 — Logical address worksheet

Review [Topic 04](../04-storage-blocks-sectors-and-logical-block-addresses.md). Set `N` = logical block count, `S` = logical block bytes, `k` = first LBA, `m` = requested blocks. Use `C=N×S`, last LBA `N−1`, start `k×S`, end inclusive `(k+m)×S−1`, and check `0≤k<N`, `1≤m≤N−k` for positive integer values. In Case I, compute the exposed capacity in B, GB and optionally GiB; compute last LBA, last byte, the byte range for LBA 123 count 1, and validity of count 2 starting at last LBA. Reject an invalid range instead of clipping it. Draw three consecutive logical blocks around LBA 123 and label their start/end bytes. Explain why 4096 B reported physical sector is not the NAND erase block size. No raw device access.

| Quantity | Formula / intermediate work | Independent result (D) |
|---|---|---|
| Capacity B / GB | ___ | ___ |
| Last LBA and byte | ___ | ___ |
| LBA 123 start and inclusive end | ___ | ___ |
| LBA 123 length by endpoint subtraction | ___ | ___ |
| Count 2 at last LBA: validity | ___ | ___ |
| Alignment under aligned-origin model | ___ | ___ |

Check by dividing the start by `S`, checking the remainder and subtracting inclusive endpoints plus one. In the aligned-origin teaching model, each aligned 4 KiB request occupies one reported 4096 B sector. That does not predict physical flash programs or NAND page size. If the device's origin or geometry is not given in a real case, do not invent it.

### I3 — Workload trace and hypothesis

Review [Topic 06](../06-sequential-versus-random-io.md). Copy the supplied I offsets into a blank eight-row table, then calculate LBA for each request, signed offset delta from the previous row and classification (forward contiguous, reverse contiguous, nonadjacent jump, repeated). First row has no delta. Plot request number on the horizontal axis and byte offset (or KiB, explicitly labeled) on the vertical axis. Connect consecutive points separately for each trace. Compute requested bytes, distinct footprint and address span separately. Explain why a permutation of eight distinct addresses is not automatically a statistically random workload. Use a set of LBAs to check that the same addresses were visited. Since each request is aligned and one logical block, the distinct footprint is count of unique blocks times 4096 B.

| Request | Forward offset B | LBA | Delta B | Permuted offset B | LBA | Delta B |
|---|---|---|---|---|---|---|
| 1 | ___ | ___ | N/A | ___ | ___ | N/A |
| 2 | ___ | ___ | ___ | ___ | ___ | ___ |
| 3 | ___ | ___ | ___ | ___ | ___ | ___ |
| 4 | ___ | ___ | ___ | ___ | ___ | ___ |
| 5 | ___ | ___ | ___ | ___ | ___ | ___ |
| 6 | ___ | ___ | ___ | ___ | ___ | ___ |
| 7 | ___ | ___ | ___ | ___ | ___ | ___ |
| 8 | ___ | ___ | ___ | ___ | ___ | ___ |

For a mechanical disk, under an uncached model with physical locality matching logical order, predict the effect of positioning costs; for SSD, discuss controller scheduling, flash mapping, parallelism and cache. Supply a counterexample in which a cached HDD file read can complete faster at the application boundary than an uncached SSD request. This is a possible causal explanation, not a measured comparison. Identify at least three confounders and what evidence would distinguish them. Never translate file-offset jumps directly into actual head travel or NAND page locations.

## 5. Tasks I4–I5 — rate, occupancy and capacity

### I4 — Completed rate and byte throughput

Review [Topic 07](../07-iops-throughput-latency-and-queue-depth.md). From the separate finite Case I record compute completed operations/s, total bytes and MiB, throughput in B/s, MB/s and MiB/s. Cross-check using rate × 8192 B. Do not use the 4 KiB trace request size. Do not calculate mean latency as the reciprocal of IOPS without the serial no-idle premise; Case I does not stipulate it. Separately solve `Q=R×W` for the supplied stable model: convert milliseconds to seconds, state the assumed long-run rate and same measurement boundary, and explain why a noninteger average is valid. No configured queue-depth value or physical device occupancy can be deduced from this alone.

| Quantity | Formula / units | Independent result (D) |
|---|---|---|
| Completed rate | ___ | ___ |
| Completed payload | ___ | ___ |
| Throughput B/s, MB/s, MiB/s | ___ | ___ |
| Independent cross-check | ___ | ___ |
| Separate stable model W in s | ___ | ___ |
| Mean outstanding requests | ___ | ___ |
| Why finite sample does not establish Q | ___ | ___ |

### I5 — Capacity and reserve plan

Review [Topic 08](../08-partitions-volumes-and-formatting-concepts.md) and [Topic 12](../12-storage-health-smart-and-safe-capacity-planning.md). Treat the planning volume independently of the miniature address fixture. Use projected usage `U=U0+g×h+P`, remaining `F=C−U`, reserve `rC`, slack `F−rC`, minimum ideal capacity `U/(1−r)`. Compare the base case and the stress case in which temporary usage is 100 GB (not an extra 100 on top of the old peak). Keep all other values constant. State whether usage fits before and after reserve; equality is allowed in the model but leaves no margin for uncertainty. Round the required minimum upward to two decimals. Recalculate the reserve at the proposed new total. Explain why adding the old shortfall alone is insufficient. Identify assumptions about metadata, reserved blocks, quotas, retention and backing capacity. A filesystem's free space is not the same as unallocated disk capacity or device spare NAND. Do not change any allocations.

| Quantity (decimal GB unless stated) | Base | Stress |
|---|---|---|
| Filesystem total | ___ | ___ |
| Current used | ___ | ___ |
| Retained growth | ___ | ___ |
| Temporary peak | ___ | ___ |
| Projected used | ___ | ___ |
| Available at peak | ___ | ___ |
| Reserve | ___ | ___ |
| Slack / shortfall | ___ | ___ |
| Minimum ideal total | ___ | ___ |
| Additional ideal total required | ___ | ___ |
| Bare fit / reserve fit | ___ | ___ |

Show a bar or scaled paper sketch of current used, growth, peak and remaining capacity. State a monitoring and escalation plan (review date, owner and authorized capacity or retention change). The calculation is not authority to delete files or resize a volume. Host-write endurance is an independent constraint: overwrites may increase written bytes without increasing retained data.

## 6. Tasks I6–I7 — failure reasoning and health decisions

### I6 — Recovery and durability

Review [Topic 09](../09-storage-caches-write-buffers-and-durability.md), [Topic 10](../10-raid-redundancy-versus-backups-awareness.md) and [Topic 11](../11-local-external-and-network-storage-overview.md). Use the R-A and R-B paper fixtures. Draw the mirror and the independent backup with failure boundaries. For each event identify what current data is accessible, what version an independent backup can restore, what may be lost, and which assumptions must hold. State why a successful write acknowledgement does not establish durable data and why PLP cannot recover host-only buffered changes. Discuss authorization, version retention and checksum against a known-good version plus content validation as conceptual restore checks. Do not test recovery or overwrite real files. Logical separation on the same device is not independent recovery.

| Failure | Surviving current state | Independent recovery version | Unknowns / safe response |
|---|---|---|---|
| R-A: member loss | ___ | ___ | ___ |
| R-B: accidental overwrite | ___ | ___ | ___ |

### I7 — Health interpretation and escalation

Analyze H2 and H3 as separate fixtures. For H2, identify the warning and trend, stop optional I/O and prioritize authorized recovery/backup escalation; a possibly failing disk is not a diagnostic experiment. For H3, explain why unavailable telemetry is `U` and cannot be substituted with zero. Record the safe route P if health cannot be established. Do not extrapolate universal SMART thresholds, diagnose from a single raw count, install a utility or elevate privileges. H1 is context only: normal telemetry is not a guarantee and all other admission requirements still apply. In your report, distinguish the synthetic health cases from any actual permitted metadata; the exercise does not require SMART acquisition.

| Fixture | Evidence label and known facts | Unknowns | Decision and justification |
|---|---|---|---|
| H2 | ___ | ___ | ___ |
| H3 | ___ | ___ | ___ |

## 7. Task I8 — evidence route and optional bounded observation

Write your workload prediction and caveats **before** selecting a final observation outcome. Both routes complete I1–I7. Use this section to demonstrate verification and honesty rather than speed. Read all six safety rules again. If a guided result exists, it is not a new independent observation. One optional new attempt is permitted only if separately admitted; no repeat for a preferred number, for remediation or for an invalid sample. P is an equally valid first choice.

### 7.1 Paper-only route P

Complete the I3 traces, I4 synthetic performance calculations and independent cross-check; label the supplied finite count and time S, arithmetic D. Keep actual fields blank or U (`not attempted`). Do not fill six traversal rows with synthetic copies. Explain how a cached read might contradict your original prediction. Record that no physical measurement or cleanup was performed. If O was safely stopped, record the attempt and redacted reason, retain partial evidence accurately labeled and complete P without another attempt. Do not use the finite Case I record as evidence for actual device IOPS, read-call latency, cache state or durability.

### 7.2 Optional track O — exact shared recipe

The following is the unchanged roadmap procedure also used in the guided lab. Read it rather than modifying bounds. Choose P if the environment or any assumption is uncertain. It does not use raw devices, but creating a file has resource and cleanup risks. The actual absolute folder is entered only locally; do not share it in a report. No actual test is required for independent mastery.

This recipe does not benchmark physical storage. It creates a disposable 16 MiB file in a chosen local folder and reads the same 4096-byte blocks in forward and seeded-permuted order, 3 rounds with alternating order. It captures application read-call mean, entire traversal time (including seek, checks and loop overhead), completed operations and bytes. No direct I/O, cache eviction, privileged commands, device paths, large allocations or synchronized persistence tests. Creating and reading a regular file is low-volume but not risk-free; stop on the conditions in Section 5.4. The file's bytes are generated randomly only for the test; they are not personal data. A 16 MiB in-memory payload plus small overhead is required. Do not run if memory pressure or free space is uncertain. No code comprehension beyond identifying inputs, steps, outputs and limits is assessed now.

Save the following as a new `storage_observe.py` in your approved learning folder (an optional local artifact, not an addition to the official tree). Use a normal editor, not system directories. Read the code and match its actions with Section 5.4. If approved Python already exists, use `python storage_observe.py` on Windows or `python3 storage_observe.py` on Linux/macOS (verify interpreter version with `--version`). Otherwise choose P. Supply an existing absolute path to a local nonsynced folder and explicitly confirm it. No arbitrary targets or edits to the bounds. If the program stops, preserve only the error category and no private path in shared evidence.

```python
# Optional teaching tool; Python 3.11+ standard library; no device access.
import os
import random
import shutil
import tempfile
import time
from pathlib import Path

BLOCK = 4096
COUNT = 4096
SIZE = BLOCK * COUNT
GIB = 2 ** 30
LIMIT = 20.0
ROUNDS = 3


def observe():
    parent = Path(input("Approved existing local folder: ").strip()).expanduser()
    if not parent.is_absolute() or not parent.is_dir():
        raise SystemExit("Stop: choose an existing absolute folder or paper route.")
    parent = parent.resolve(strict=True)
    print("Resolved folder (local only):", parent)
    if input("Confirm healthy, backed-up, authorized local nonsynced folder; type YES: ") != "YES":
        raise SystemExit("Not authorized; no file created.")
    usage = shutil.disk_usage(parent)
    reserve = max(2 * GIB, (usage.total + 9) // 10)
    if usage.free - SIZE < reserve:
        raise SystemExit("Stop: insufficient safe available capacity.")
    started = time.perf_counter()

    def check_time():
        if time.perf_counter() - started >= LIMIT:
            raise TimeoutError("Cooperative time limit reached; stop, do not retry.")

    check_time()
    payload = os.urandom(SIZE)
    forward = list(range(COUNT))
    permuted = forward.copy()
    random.Random(2026).shuffle(permuted)
    check_time()
    with tempfile.TemporaryDirectory(prefix="storage06-", dir=parent) as temp:
        file = Path(temp) / "fixture.bin"
        with file.open("xb") as out:
            for i in range(0, SIZE, 2 ** 20):
                check_time()
                piece = payload[i:i + 2 ** 20]
                if out.write(piece) != len(piece):
                    raise OSError("Short write")
        check_time()
        if file.stat().st_size != SIZE:
            raise OSError("Unexpected file size")
        for round_id in range(1, ROUNDS + 1):
            pair = [("forward", forward), ("permuted", permuted)]
            if round_id % 2 == 0:
                pair.reverse()
            for label, indices in pair:
                check_time()
                n = total = 0
                read_seconds = 0.0
                with file.open("rb", buffering=0) as stream:
                    t0 = time.perf_counter()
                    for index in indices:
                        check_time()
                        offset = index * BLOCK
                        stream.seek(offset)
                        start = time.perf_counter()
                        data = stream.read(BLOCK)
                        read_seconds += time.perf_counter() - start
                        if len(data) != BLOCK or data != payload[offset:offset + BLOCK]:
                            raise OSError("Unexpected or incomplete data")
                        n += 1
                        total += len(data)
                    elapsed = time.perf_counter() - t0
                check_time()
                if n != COUNT or total != SIZE or elapsed <= 0:
                    raise OSError("Invalid sample")
                print(f"round={round_id} order={label} completed={n} bytes={total} "
                      f"elapsed_s={elapsed:.9f} app_ops_s={n/elapsed:.3f} "
                      f"MiB_s={total/elapsed/2**20:.3f} "
                      f"mean_read_call_us={read_seconds/n*1e6:.3f}")
    print("Finished: disposable file and temporary folder removed normally.")


if __name__ == "__main__":
    observe()
```

`xb` creates a new file exclusively; `rb` reads binary data; `buffering=0` bypasses Python's own buffering, NOT the operating-system cache. `TemporaryDirectory` creates a unique directory and cleans it on ordinary exit; normal exceptions propagate to stop the exercise. `seek` changes file position, not necessarily a disk head position. `perf_counter` measures elapsed time; it is not a drive latency counter. The read-call mean excludes seeking and verification; traversal elapsed includes both. Consequently do not plug the read-call mean into Little's Law together with traversal completion rate and claim device queue depth. The program's application stream is serial with no intentionally concurrent I/O; background OS work and device queues may differ. One run reads 6×16 MiB=96 MiB payload and writes 16 MiB payload. File cleanup is not secure erase. Timing may be strongly affected by RAM caching because it was just created. No hardware observation is required to pass if P is used.

### 7.3 Observation and validation worksheet

If P: mark every actual-output field U and keep derived metrics in the separate Case I worksheet. If O completes, transcribe all six rows in the reported order. The recipe alternates traversal order by round; preserve the original order of output rather than sorting the raw record. Check each completed row against the prescribed 4096 operations and 16,777,216 bytes. Recalculate `n/elapsed` and `bytes/elapsed/2^20` independently for at least two completed rows (one of each order). Small differences due to display rounding are expected; if a difference is unexplained, retain original raw output and report it rather than changing the record. Calculate the median of the three rates per order by sorting and selecting the middle; range = max − min. Keep minimum/maximum too. If fewer than three valid rows per order, mark summary incomplete and use P. A read-call mean is not a traversal response time; do not infer device queue occupancy by mixing them. No stable percentile or causal performance claim from this small experiment.

| Round | Order | n | Bytes | Elapsed s | App ops/s | MiB/s | Mean read-call µs | Evidence / notes |
|---|---|---|---|---|---|---|---|---|
| ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ |
| ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ |
| ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ |
| ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ |
| ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ |
| ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ |

| Summary (O only, derived from actual output) | Forward | Permuted |
|---|---|---|
| Valid samples | ___ | ___ |
| Median app operations/s | ___ | ___ |
| Minimum and maximum | ___ | ___ |
| Range | ___ | ___ |
| Median MiB/s | ___ | ___ |
| Minimum and maximum | ___ | ___ |
| Range | ___ | ___ |

Resource checks: each traversal is 16 MiB; all six combined read at most 96 MiB; the single file write is at most 16 MiB. Across G, I and J, intended logical payload writes at most 48 MiB and reads at most 288 MiB. These do not bound physical writes, metadata, cache traffic or OS background operations. The budget is cooperative, not a hard timeout; blocked calls may exceed it. Verify cleanup only if an attempt occurred, with normal file manager and only the confirmed test file/empty directory if necessary. Do not retain the payload. If a faster permutation appears, report it, not a failure. Record the possibility of warm cache, read-ahead, language overhead, OS scheduling, contention, implementation details and timing variation. Do not extrapolate actual HDD/SSD speed or make a commercial benchmark claim.

## 8. Standalone report and evidence integrity

Keep a distinct independent report in your authorized learning folder. The suggested section names below are headings, not additions to the official curriculum tree. Do not submit personal identifiers, absolute paths, serial numbers or confidential logs. Keep originals locally if authorized, redact copies and annotate the redaction. A synthetic diagram is S/D, not a photograph or device inventory.

| Evidence label | Meaning | Example of appropriate use |
|---|---|---|
| M | Manufacturer-reported | Capacity-specific sequential rate, with source and caveat |
| S | Synthetic input | I's finite count, elapsed time or R-A assumptions |
| D | Derived expected result | Calculated throughput or a paper model conclusion |
| O | Actual permitted observation | A completed local file traversal row, only if run |
| U | Unavailable or unverified | No actual hardware measurement or missing health field |

For calculated summaries from O, identify both the observed inputs and your derivation (D from O); do not present the calculation as a separate measured counter. Every claim needs units, scope, source or fixture ID, assumptions and date where relevant. An unknown is not zero. For source records, document exact model/variant and capacity, title, revision if available, URL or supplied locator, access date or not accessed, and footnotes. If a source is inaccessible, supplied M rows remain usable for P; mark external confirmation U. No invented screenshot or observation.

| Evidence alias | Task | Claim or artifact | Label | Units / boundary | Source / assumptions | Verification status |
|---|---|---|---|---|---|---|
| ___ | ___ | ___ | ___ | ___ | ___ | ___ |
| ___ | ___ | ___ | ___ | ___ | ___ | ___ |
| ___ | ___ | ___ | ___ | ___ | ___ | ___ |

Required report headings: entry and safety sheet; I1 comparison and source locators; I2 address calculations; I3 annotated trace and hypothesis; I4 metrics with independent cross-check; I5 base/stress capacity and operational limits; I6 recovery explanation; I7 health response; I8 prediction and route record; discrepancy/correction log; cleanup status and reflection. End with two lessons in your own words, one remaining uncertainty and what evidence would resolve it. A separate human reviewer is optional; never invent one.

## 9. Verification before opening the key

Check each formula from two perspectives: recover TBW from DWPD; reverse the byte range into block count; compare the LBA sets; compute throughput from both total bytes/time and rate × size; check reserve with both free-space and minimum-capacity inequalities. Check each failure scenario against its stated initial conditions. Keep the first attempt intact. Mark `not attempted` if needed; do not quietly erase an incorrect result. The following log is also used during remediation.

| Task | Original reasoning / result | Identified gap | Corrected reasoning | Fresh test ID and evidence | Final score |
|---|---|---|---|---|---|
| ___ | ___ | ___ | ___ | ___ | ___ |
| ___ | ___ | ___ | ___ | ___ | ___ |

### Stop here until your independent attempt is recorded

Sections 10–11 contain the Case I reference solutions. If you have already seen them, they can help study, but they cannot serve as proof of independent mastery. Use Section 12 with new inputs chosen independently, with the assessor holding the answers until after your attempt.

## 10. Original roadmap answer check (after attempt)

**Answer check (after attempt):** I address capacity=4,096,000,000 B; last=999,999; LBA 123 starts 503,808 and ends 507,903; count 2 from last invalid. I forward LBAs 8–15, permuted LBAs 14,9,15,10,13,8,12,11. Both payload 32 KiB. `2048/4=512 ops/s`, `2048×8192/4=4,194,304 B/s=4 MiB/s`; stable hypothetical `Q=512×0.002=1.024`. Base used 680, free 120, reserve 120, slack 0: exactly at boundary (no extra uncertainty margin); minimum ideal capacity 800 GB. Stress used 720, free 80, deficit 40; minimum `720/0.85≈847.059 GB`. Rated daily budgets: 480 GB/day vs ≈191.8 GB/day from 876 vs 350 TBW over 1825 days. On H2/H3 select paper for I/O. Unknown is not zero.

## 11. Expanded reference solutions (not observations)

These explanations are derived from the stated fixtures. They are not a learner report and must not be copied into O columns.

### I1 — Source-derived comparison

Both devices advertise 480 GB = 480,000,000,000 B, or approximately 447.03484 GiB. SATA coded ceiling: `6×10^9 × (8/10) / 8 = 600,000,000 B/s = 600 MB/s`. Gen 4 ×4 coded ceiling: `16×10^9 × 4 × (128/130) / 8 = 7,876,923,076.923... B/s`, about 7876.923 MB/s. The extra protocol overhead and media behavior are excluded. Read ratios: `560/600×100 = 93.333...%` and `7000/7876.923...×100 = 88.8671875%`. They are not link utilization measurements or a predicted speedup.

The period is `5×365 = 1825 days`. For M-S, `876000/1825 = 480 GB/day`, and `876/(0.48×1825)=1 DWPD`. For M-N, `350000/1825 ≈ 191.78082 GB/day`, `350/(0.48×1825) ≈ 0.399543 DWPD`. The rounded published 0.4 DWPD yields 350.4 TB in this idealized five-year arithmetic, not a contradiction of the 350 TB rating. Kingston describes different product uses and workload conditions; DC600M's TBW/DWPD use the JEDEC enterprise workload, while DC2000B's TBW and DWPD footnotes distinguish client and enterprise workloads respectively. Do not compare these as controlled identical workloads. The 2.5-inch SATA model may fit an existing SATA bay or a sustained host-write requirement better; NVMe may fit a supported M.2 boot slot and higher read demands. Actual compatibility, workload, cooling, endurance and recovery requirements must be checked. No purchasing or hardware change follows from the worksheet.

### I2 — Address calculation

`1,000,000 × 4096 = 4,096,000,000 B = 4.096 GB ≈ 3.814697 GiB`. Last LBA = 999,999, last byte = 4,095,999,999. For LBA 123: `123×4096=503,808 B`, exclusive end `124×4096=507,904 B`, inclusive end 507,903 B. Length = `507903−503808+1=4096 B`. Last LBA with count 2 is invalid because only one logical block remains. The miniature exposed capacity is not the 800 GB planning volume.

```text
LBA       122                 123                 124
start     499712              503808              507904
end       503807              507903              511999
          [4096 B]            [4096 B]            [4096 B]
```

### I3 — Trace checks

| Request | Forward B | LBA | Delta B | Permuted B | LBA | Delta B |
|---|---:|---:|---:|---:|---:|---:|
| 1 | 32768 | 8 | N/A | 57344 | 14 | N/A |
| 2 | 36864 | 9 | 4096 | 36864 | 9 | -20480 |
| 3 | 40960 | 10 | 4096 | 61440 | 15 | 24576 |
| 4 | 45056 | 11 | 4096 | 40960 | 10 | -20480 |
| 5 | 49152 | 12 | 4096 | 53248 | 13 | 12288 |
| 6 | 53248 | 13 | 4096 | 32768 | 8 | -20480 |
| 7 | 57344 | 14 | 4096 | 49152 | 12 | 16384 |
| 8 | 61440 | 15 | 4096 | 45056 | 11 | -4096 |

Each trace has eight requests, all eight distinct; payload = 32,768 B = 32 KiB; distinct footprint = 32 KiB; span = `61440+4096−32768 = 32768 B`. All forward deltas are +4096 B. The permuted sequence has six nonadjacent jumps and one reverse-contiguous final transition (−4096 B); none is a forward contiguous transition. Example plot in LBA units (multiply by 4096 B for byte offset):

```text
LBA  | request order 1 2 3 4 5 6 7 8
 15  | forward       . . . . . . . F   permuted . . P . . . . .
 14  |               . . . . . . F .            P . . . . . . .
 13  |               . . . . . F . .            . . . . P . . .
 12  |               . . . . F . . .            . . . . . . P .
 11  |               . . . F . . . .            . . . . . . . P
 10  |               . . F . . . . .            . . . P . . . .
  9  |               . F . . . . . .            . P . . . . . .
  8  |               F . . . . . . .            . . . . . P . .
```

The logical order alone does not establish actual positioning or cache hit rates. An HDD's cached file read can be served in RAM while an SSD request waits for media/controller work; the comparison is possible, not observed. Sequential requests may amortize positioning on HDDs and command overhead on SSDs. Cache, read-ahead, filesystem mapping, queueing and firmware may alter the outcome. Equal requested bytes do not guarantee equal physical work.

### I4 — Finite rate versus stable occupancy

`2048/4=512 ops/s`. The finite record transfers `2048×8192=16,777,216 B = 16 MiB`. Throughput `16,777,216/4=4,194,304 B/s=4.194304 MB/s=4 MiB/s`; cross-check `512×8192` yields the same bytes/s. The stable model stipulates 512 ops/s and 0.002 s mean response at the same boundary. Therefore mean occupancy `512×0.002=1.024`. A mean can be fractional. Four seconds of completions do not prove stationarity, matching latency, absence of idle time or device queue occupancy. The separate 4 KiB trace is not this 8 KiB performance row. Read-call mean from an optional script is not a matching device response statistic.

### I5 — Base and stress planning

| Quantity | Base | Stress |
|---|---:|---:|
| Total GB | 800 | 800 |
| Current GB | 440 | 440 |
| Growth GB | 180 | 180 |
| Temporary GB | 60 | 100 |
| Projected used GB | 680 | 720 |
| Free at peak GB | 120 | 80 |
| Required reserve GB | 120 | 120 |
| Slack GB | 0 | −40 |
| Minimum ideal total GB, rounded upward | 800 | 847.06 |
| Minimum expansion GB, rounded upward | 0 | 47.06 |
| Bare fit | yes | yes |
| Reserve fit | exactly | no |

At 847.06 GB, required reserve is 127.059 GB and free is 127.06 GB, slack 0.001 GB under the model. At 847.05 GB the free space is 127.05, reserve 127.0575, slack −0.0075 GB. The 40 GB deficit is not the required expansion because reserve grows with total capacity. The equality base has no uncertainty margin. Additional real filesystem and workload allowances are required. Use authorized planning, not live resizing or deletion.

### I6–I7 — Failure and health interpretation

R-A: B can supply the current correct V2 under the stated assumptions; the backup independently retains V1. Do not claim the degraded system tolerates another member loss. R-B: both mirrors contain BAD; mirroring preserves current state, not previous versions. Restore V1 from the protected copy in a conceptual recovery workflow. V2 recovery is unknown unless an independent version containing V2 exists. Confirm integrity and content before declaring a restore successful; copying data is not sufficient. Power-loss protection is scoped to device-internal work; host-buffered changes may still be volatile. On H2 stop optional work, preserve evidence and prioritize authorized assistance; H3 reports no usable physical health, not a zero error count. Both use P for the exercise, regardless of apparent free space.

### I8 — Validation expectations, not expected timings

If O completes normally, six rows each have exactly 4096 completed 4096 B reads and 16,777,216 payload bytes. The order alternates by round per recipe; no numerical rate or latency is prescribed. The 16 MiB file write plus six reads are bounded logical payload, not physical work. P report uses Case I results and explicitly marks actual fields unavailable. For O, verified raw output and recomputed rates are required; incomplete samples are recorded and P completed. A rate disagreement, faster permuted trace or no measured device distinction is not inherently a failure. The measurement boundary and evidence classification determine valid interpretations.

## 12. Fresh reassessment, scoring and completion

**Deliverables and mastery:** standalone independent worksheet, evidence labels, source links, annotated trace, metric and capacity calculations, safety/preflight and recovery response, optional raw output redacted. Complete all eight tasks independently at 2. If keys were seen before attempt, use a different capacity and LBA, permute an eight-offset trace, substitute new counts/time and reserve; derive independent answers with calculator or mentor verification. Do not promote guided/assisted score to 2 until fresh variant. No project pass inferred from lab pass.

### 12.1 Fresh equivalent procedure (not additional hardware runs)

If any answer was seen before an independent attempt, do not award score 2 for repeating it. Ask a mentor or choose new valid inputs without viewing their results. Record the new fixture before calculating, use an independent calculator or spreadsheet for verification, and record first attempts. A mentor is helpful but not mandatory. The following generator is a paper procedure, not an executable disk operation. Do not reuse project Case J or final mastery Case K.

| Task | Fresh equivalent selection | Independent verification |
|---|---|---|
| I1 | Keep exact M rows; choose a new host-write workload and a new compatibility constraint | Compare rated cumulative writes and budgets; defend choice and limitations |
| I2 | Choose a different positive block count and valid interior LBA, with one invalid end-crossing request | Reconstruct ranges and reject invalid request |
| I3 | Choose eight aligned consecutive offsets inside the new address model and permute them | Compare sets, payload, signed deltas and footprint; new counterexample |
| I4 | Choose positive completed count, request size and elapsed time; separately specify matched stable rate/response | Verify byte rate by both methods; explain separate occupancy model |
| I5 | Choose new baseline capacity, growth, horizon, temporary peak and reserve; increase peak for stress | Check both inequalities and upward rounding |
| I6 | Change version names and independent backup age; keep device loss and overwrite separate | Identify recoverable version and failure domains |
| I7 | Use a new critical-warning and unavailable-health case | Explain escalation and unknown handling; no testing |
| I8 | Create fresh paper metrics or use independent recomputation of an already permitted output, no rerun | Check labels, counts, units, scope and honest correction |

For I1 a new reasoning challenge is required because the manufacturer values are fixed; do not fabricate a different product rating. For I2 choose `N≥32`, choose an aligned eight-block range entirely within it for I3, and choose a distinct starting LBA for I2. For I5 choose reserve strictly below 100%, baseline usage not exceeding total and nonnegative growth; test a case that fits and a case that violates reserve if possible. For I4 explicitly label finite data and a separate stable assumption. Keep generated inputs private until the first attempt is complete. If a fresh response is still guided, score at most 1 and select another paper variant. This is reassessment of understanding, not repeated hardware I/O.

### 12.2 Acceptance matrix (eight required independent tasks)

| ID | Evidence needed for score 2 | Critical negative check | Score / evidence alias |
|---|---|---|---|
| I1 | Exact model/capacity facts and independently derived ceilings, budgets, compatibility reasoning | Does not treat rate ratios as measurements or use rounded DWPD as exact TBW | ___ |
| I2 | Correct new capacity, last LBA, byte range and length | Rejects end-crossing request; no raw access | ___ |
| I3 | Correct trace plot, LBA lists, deltas, payload and counterexample | No physical location or universal speed inference | ___ |
| I4 | Correct rate, throughput, cross-check and separate stable occupancy | Rejects mismatched boundaries and naive reciprocal latency | ___ |
| I5 | Correct base/stress reserve, minimum and upward rounding | Exact equality has no margin; deficit is not expansion | ___ |
| I6 | Separate recovery scenarios and version/failure-domain reasoning | Mirror is not historical backup | ___ |
| I7 | Correct H2/H3 decisions and known/unknown distinction | No test on warned or uncertain health | ___ |
| I8 | Complete P or admitted O record; verified metrics, labels and correction | No rerun, no fake observation, no speed threshold | ___ |

Score 0: not demonstrated or incorrect. Score 1: partial or guided. Score 2: independently demonstrated with correct evidence and explanation. Pending: not assessed, not a numerical score. All eight at 2 (16/16) and both vetoes clear; no compensating averages. A correct answer without independent reasoning is not automatically 2. P and O use the same gate. Report actual learning progress, not completion based on possession of this file.

| Veto | Clearance condition | Decision / evidence |
|---|---|---|
| Safety | All applicable rules followed; violations stop and invalidate until remediation | ___ |
| Evidence integrity | All claims truthful, classified, redacted and verifiable; violations invalidate until remediation | ___ |

### 12.3 Common errors and remediation map

| Symptom | Likely conceptual gap | Safe correction |
|---|---|---|
| 480 GB treated as 480 GiB | Unit boundary | Revisit Topic 03 and convert via bytes |
| 7000 MB/s treated as actual device measurement | M/D/O confusion | Label source and theoretical ceiling separately |
| Last LBA equals N | Zero-based addressing | Draw small address space and retry Topic 04 |
| IOPS use 4096 B for 8 KiB record | Trace vs finite sample | Separate two worksheets |
| Q inferred from unmatched read-call/traversal times | Boundary mismatch | Revisit Topic 07, use separate stable case |
| Added 40 GB called sufficient | Reserve depends on total | Derive new total from inequality |
| Mirror expected to restore overwritten data | Version and failure domain confusion | Draw independent backup and recovery version |
| Unavailable SMART reported as zero | Unknown vs observation | Mark U and select P |
| Missing output or unexpected rate | Observation incomplete or confounded | Preserve reason, P fallback; no repeat |
| Private path or identifiers included | Evidence privacy | Stop sharing, redact, record correction and reassess |

### 12.4 Completion record

Date: ___  
Reviewer (self or actual mentor): ___  
Report alias: ___  
Scores I1–I8: ___  
Total demonstrated score: ___ / 16  
Safety veto: pending / clear / failed  
Evidence veto: pending / clear / failed  
Attempt route and outcome: ___  
Corrections and fresh evidence: ___  
Decision: pending / remediation required / independently complete

Independent lab completion does not establish project acceptance or module exit. When independently complete, read [Projects/README.md](../Projects/README.md) and revisit [project acceptance criteria](../Projects/project-acceptance-criteria.md). The assessed project will use its own Case J and twelve-criterion contract. Do not start it until the prerequisites and learning sequence are satisfied. No later module or advanced benchmark is opened by this exercise.
