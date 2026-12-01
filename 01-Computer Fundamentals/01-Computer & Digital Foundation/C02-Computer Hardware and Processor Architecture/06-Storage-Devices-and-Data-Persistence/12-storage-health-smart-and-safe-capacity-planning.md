# 12 — Storage health, SMART and safe capacity planning

**Module:** `06-Storage-Devices-and-Data-Persistence/`  
**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C02-Computer Hardware and Processor Architecture/`  
**Version:** 1.0 · foundational instructional baseline  
**Depth:** Core — interpret reported health with limitations, plan capacity and endurance, recognize stop conditions. Awareness — SMART attributes, NVMe health logs, monitoring, alert thresholds and endurance estimates. Deferred — firmware diagnostics, predictive failure models, storage administration and enterprise observability implementation.  
**Previous:** [11 — Local, external and network storage overview](11-local-external-and-network-storage-overview.md)  
**Next:** [Practice questions](practice-questions.md)

## 1. Introduction and learning objectives

Imagine a model-training job that downloads a dataset, transforms it into temporary shards and periodically saves checkpoints. Its SSD is advertised as 500 GB, the operating system reports 220 GB available, and an existing health screen reports no current warning. Is the job safe to run for the next six months? You cannot answer from these three facts alone. You need to know the relevant filesystem capacity, the growth of retained data, the maximum temporary overlap, the workload's host writes, the recovery design and what the health report actually covers.

Storage health describes reported evidence about a device's operating condition. Capacity planning estimates whether a workload will fit within a defined storage boundary now and over a chosen horizon. Endurance planning compares cumulative write activity with a specified write rating. They are related but independent: a nearly empty SSD can fail, a healthy drive can run out of space, and a workload that consumes little permanent space can still write large quantities of data every day. Backup planning is a fourth concern: none of those three checks establishes that an independent recoverable copy exists.

By the end of this lesson you should be able to:

- Explain ATA SMART and NVMe SMART/Health Information at architectural awareness depth, including the limitations of reported indicators.
- Distinguish raw and normalized values, units, vendor thresholds, current warnings, cumulative counters and unavailable fields.
- Interpret H1, H2 and H3 safely and choose paper route P when optional observation cannot be admitted.
- Distinguish advertised device capacity, allocated logical capacity, filesystem total, used and available capacity.
- Build base and stress plans using consistent units, net growth, simultaneous temporary peaks and an explicit reserve.
- Derive a minimum ideal filesystem total when the reserve is a fraction of the proposed capacity, not a fixed number of bytes.
- Compare rated and projected host writes without equating TBW with life expectancy or filesystem growth.
- Document assumptions, evidence, unknowns, escalation triggers and a review date, and independently pass the four topic mastery requirements.

## 2. Prerequisites, units and safety

### 2.1 Diagnostic readiness

| Earlier topic | Check before proceeding | Expected explanation |
|---|---|---|
| 01 HDD | What is an HDD seek? | Positioning heads, not a SMART health score. |
| 02 NAND | What does TBW describe? | A stated cumulative host-write endurance rating under conditions. |
| 03–04 interfaces and addressing | Can an exposed virtual block device identify its physical medium? | Not necessarily; mappings and intermediaries intervene. |
| 05 FTL | Are host and NAND writes always equal? | No; internal relocation and other work may add writes. |
| 06–07 patterns and metrics | Can repeated file reads prove health? | No; cache and measurement boundaries matter. |
| 08 organization | Is unallocated disk space available inside a filesystem? | Not automatically. |
| 09 durability | Does successful write completion prove persistence? | No; acknowledgement scope matters. |
| 10–11 protection and placement | Are two volumes on one disk independent backups? | No; a device failure may affect both. |

Revisit any topic that you cannot explain. You need addition, subtraction, multiplication, division, fractions, percentages and unit conversion. No advanced programming or physical disk access is required.

### 2.2 Units and evidence conventions

Use decimal GB and TB in the planning worksheets: 1 GB = 1,000,000,000 B, 1 TB = 1000 GB. Binary units are different: 1 GiB = 1,073,741,824 B and 1 MiB = 1,048,576 B. A reported number without a unit is not sufficient evidence. Percentages in equations are fractions: 15% = 0.15 = 15/100. Growth expressed in GB/month is multiplied by months; writes expressed in GB/day are multiplied by days. Never add percentages directly to byte quantities.

| Label | Meaning | Example in this lesson |
|---|---|---|
| M | Manufacturer-reported | Rated 876 TBW for the DC600M 480 GB model. |
| S | Synthetic supplied or authored input | A fictional 500 GB filesystem with 280 GB used. |
| D | Derived expected result | Projected usage 392 GB from that synthetic plan. |
| O | Actually obtained permitted observation | A redacted filesystem total already obtained through an authorized inventory. |
| U | Unavailable or unverified | Spare capacity field not exposed through a bridge. |

Do not copy expected numbers into observed columns. A paper exercise is sufficient. Record timestamps only for observations actually obtained; a hypothetical day in a trace is not a real measurement date.

### 2.3 Non-negotiable safety

The following is the module-wide safety contract. It applies to the later labs and project too. Reading this topic does not authorize running their optional script. Here the exercises are paper-only, with optional existing read-only inventory if independently authorized.

1. Read only approved metadata. Never target a raw block device, physical disk path, recovery partition, system folder, another person's files, removable device during active use, network share or production service. No elevated privileges, partition creation/deletion, formatting, TRIM/secure erase, RAID change, firmware, controller/cache or BIOS changes. No stress tests, cache dropping, direct I/O, disk repair, SMART self-tests or arbitrary file deletion. No physical opening or cable removal.
2. Use a personal, authorized local non-synced folder on a healthy device with known capacity and current backups of important data. If unsure, choose paper route. Confirm target volume/path and permissions first. Refuse to initialize/repair any device if prompted. No sensitive content in a test file; no sharing serial numbers, machine names, user paths or confidential logs. If a machine reports health concerns, stop and seek authorized help; do not run I/O to diagnose a failing disk.
3. Optional script below creates a new uniquely named temporary directory inside an explicitly chosen existing folder. Only a 16 MiB disposable regular file is created; no raw-device write or overwrite; three sequential and three permuted reads at most, 4 KiB each, total payload reads ≤96 MiB/run. Maximum one run each for guided, independent and project, on separate sessions if desired; total logical payload writes ≤48 MiB across those three runs, not a bound on physical flash writes or filesystem metadata. No reruns for better numbers. Preflight minimum available 2 GiB and at least 10% free after accounting for test size, whichever is stricter. These are conservative authored lab gates, not vendor thresholds. Never run if quotas/reservations or storage health are unclear. Choose P if time is constrained.
4. Script checks a 20-second cooperative elapsed budget between operations and before each write chunk or seek/read iteration. A blocked operating-system call can exceed this; not a hard wall-clock timeout. Stop immediately on error, heat/noise warning, unexpected system activity or slowdown; use Ctrl+C in the running terminal if responsive, do not force power-off. If still blocked, seek assistance, no repeated attempts. File is cleaned up by the temporary-directory context during normal completion or ordinary exception/interrupt; a crash may leave it. If cleanup fails, report the exact temporary folder locally and remove only the confirmed disposable file and empty directory using normal OS file manager after verifying identity. Never recursive-delete an uncertain path or unrelated data.
5. Observe without manipulation: leave page cache intact, keep background work as-is except voluntarily close your own unnecessary apps normally, never stop services. A file-level read count is not a physical device IOPS counter. Repeated reads of 16 MiB may be served entirely from RAM; no cold-cache or drive-speed claims. No durability test, power-cut test or physical workload inference. Treat script timing as local application observations with caveats, not a comparative hardware benchmark.
6. Evidence honesty is a separate veto: label manufacturer specs, synthetic fixture, derived expected result and actual observation separately. An inaccessible utility field is `not exposed`, not invented; no screenshots of data not obtained. Never copy expected answers into observed columns. A paper trace is a legitimate educational route, not a simulation execution claim.

A warning is a stop condition, not permission to perform more diagnostics. If important data is on a suspected failing device, avoid unnecessary activity and seek authorized assistance to determine a safe recovery or backup procedure; do not improvise a heavy copy, scan or repair. If the only copy is irreplaceable, expert recovery advice takes priority over experiments. A lab gate is an educational admission rule, not a vendor guarantee of safe operation.

## 3. Storage health: what is actually being reported?

### 3.1 Monitoring architecture

A drive controller observes aspects of its own operation. The device may track corrected or uncorrectable errors, thermal conditions, wear, remapping events and write activity. It makes selected information available through a protocol. The operating system, a bridge or a management service may translate it into higher-level status. Applications and monitoring systems see what this chain exposes, not direct measurements of every physical cell or platter.

```text
Recording medium / sensors / controller bookkeeping
                    |
                    v
     Device firmware and health information
            /                       \
    ATA SMART data            NVMe health log
            \                       /
        Host controller / driver / optional bridge
                    |
         OS storage provider or permitted inventory
                    |
    Reported values + model + units + time + limitations
                    |
    Human review: continue paper study, stop or escalate
```

This is a newly authored conceptual diagram, not a wiring schematic. Some devices expose additional logs, some hide fields, and a virtual device may report only guest-visible status. The arrow describes information flow, not an instruction to poll a physical device. Monitoring can detect some deteriorating conditions but does not observe all possible failure mechanisms.

### 3.2 ATA SMART and NVMe health information

SMART means Self-Monitoring, Analysis and Reporting Technology. In ATA devices, SMART information may include attributes, overall status and vendor-specific interpretations. A normalized value can be an encoded health indicator, while a raw field can be a count or a packed value. A raw number is not necessarily a decimal count of bad sectors. A normalized value of 100 is not universally 100% health, and a larger number is not universally better. The exact model documentation is needed to decode a field and its threshold.

NVMe defines a SMART/Health Information log with named fields and defined reporting semantics. An operating-system provider might rename or aggregate them. The standard reporting structure does not make all physical implementations or lifetime predictions identical. An NVMe controller can expose a composite temperature rather than a single physical sensor reading. Availability and scope of namespace-specific reporting depend on the implementation and specification. Do not equate an operating-system generic wear field with the raw NVMe field without confirming its definition.

| Reported indicator | Conceptual interpretation | Limitation / response |
|---|---|---|
| Overall SMART status | Device-reported health assessment | Normal is not a guarantee; failed status calls for escalation. |
| Temperature | Reported sensor or composite value | Confirm units and model-specific limits; no universal cutoff. |
| Reallocated sectors (certain ATA devices) | Locations remapped because the original location was unsuitable | Raw meaning depends on model; changes may warrant review. |
| Pending sectors (certain ATA devices) | Locations awaiting resolution after problematic access | Not identical to the reallocated count; avoid tests to force resolution. |
| Corrected errors | Errors handled by a correction mechanism | Some correction is part of normal operation; vendor definition matters. |
| Uncorrectable or media integrity errors | Reported events not recovered by the device | Increasing counts, current warnings or I/O errors warrant escalation. |
| Available Spare (NVMe) | Normalized remaining internal spare capacity | Not the number of filesystem GB available to applications. |
| Critical Warning (NVMe) | Current controller warning conditions | Interpret named condition; stop optional I/O if concerning. |
| Percentage Used (NVMe) | Vendor estimate of endurance consumption | May exceed 100; not a failure probability or precise remaining years. |
| Data Units Written (NVMe) | Host-to-controller write accounting | Defined units and rounding; not direct NAND programmed bytes. |
| Power-on hours | Reported powered operating time | Reporting conventions and low-power periods can differ. |
| Error log entries | Recorded command or other error events | Not synonymous with uncorrected media errors. |

An individual field cannot by itself prove that a device is safe. A counter may be cumulative; a warning can be current and transient; a temperature can change with environment and workload. Multiple warning conditions can coexist. A vendor threshold, application alert threshold and lab-admission rule are different types of limit.

### 3.3 Missing data is not zero

Consider an external enclosure or VM that exposes a logical disk but hides underlying health data. The correct result is U, not exposed. Zero is a numeric report only when a field is present and its definition supports that meaning. A field can also be unsupported, access-denied, stale or ambiguous. Do not elevate privileges, connect unfamiliar hardware, install tools, or change bridge settings just to obtain it. Choose paper route P when the health state is unclear.

| Evidence received | Record | What not to conclude |
|---|---|---|
| Media error count explicitly 0 | O, 0 with field scope and date if actually observed | No failures can ever occur. |
| Blank cell in health provider | U, not exposed | Error count equals 0. |
| SMART normal on VM volume | O for reported guest status only | All physical host disks are healthy. |
| Screenshot supplied as a fictional exercise | S | Your own drive reports these values. |
| Undecoded manufacturer-specific raw number | U interpretation; preserve allowed value only if useful | It is a bad-sector count. |

### 3.4 Reading a trend without overclaiming

A trend compares the same field from the same device and accounting boundary across known times. For a cumulative counter with unchanged semantics and no reset or wraparound, the difference is meaningful. In a synthetic example, media error count rises from 2 to 5 across seven days. Difference = 3 reported events. The rate is 3/7 ≈ 0.429 events per day over that interval, not a prediction of future errors. This warning evidence is a reason to stop optional work, not to collect another stressful sample. If a counter decreases unexpectedly, do not label the negative difference as a negative number of errors: identity, reset, wrap, provider scope and reporting must be checked by an authorized operator. Preserve the uncertainty.

NVMe Percentage Used 20 means the device's estimate is 20% of its rated endurance consumption according to the relevant implementation. It does not mean 80% of filesystem capacity is free or 80% chance of surviving a year. At 105, the endurance estimate has exceeded its nominal 100 mark; failure timing is not determined. Review and escalate rather than conducting experiments. Do not convert it into a calendar-life prediction by subtracting from 100.

## 4. Health decision cases and safe escalation

### 4.1 Original roadmap cases H1–H3

Health cases (synthetic, intentionally no device-specific raw attribute IDs): H1 reports normal status, temperature in its hypothetical vendor operating range, zero reported media errors, and percentage used 20. H2 reports a critical warning, increasing media errors, unknown spare. H3 health unavailable through bridge/VM. H1 is not guaranteed healthy tomorrow; H2 stop optional tests and prioritize authorized backup and escalation; H3 unknown, not “no errors”; use paper route if unable to establish safe state. Do not invent a universal numeric threshold. In a real report identify protocol, model, units, date and exact source for health interpretation.

| Case | Evidence classification | Decision | Reasoning |
|---|---|---|---|
| H1 | S, normal report; D interpretation | Paper route remains valid; optional route only after every admission condition independently clears | Limited favorable indicators do not prove future health, capacity or permission. |
| H2 | S, critical warning and rising errors; U spare | Stop optional I/O, notify authorized owner, prioritize safe backup/recovery assistance | Concerning evidence overrides any apparent capacity headroom. |
| H3 | S scenario; U health values | Choose P if safe state cannot be established | Unknown physical health cannot be treated as normal. |

### 4.2 Decision process

```text
Start with authorized existing metadata or synthetic fixture
   |
   +-- No permission / unknown identity / unclear health? --> Paper P
   |
   +-- Warning, repeated errors, heat/noise or slowdown? --> Stop optional I/O
   |                                                        -> Authorized help
   |
   +-- No concerning reported state? --> Check all other admission rules
                                             |
                              Any missing requirement? --> P
                                             |
                          All conditions established? --> O may be eligible
                                                         P remains equally valid
```

Do not run new SMART self-tests, reset counters, clear warnings, update firmware, modify caches, scan media or attempt repair. Do not conclude that a normal report overrides warnings noticed elsewhere. A healthy state is only an admission input; it cannot replace current backups, sufficient capacity, permission or the later laboratory's specific resource limits.

A useful escalation note states what was observed, when, at which boundary, what was stopped, whether recovery copies are known, and who is authorized to decide the next action. Use redacted aliases instead of hardware serial numbers and paths. If safety is uncertain, the note should explicitly say so. Do not make a purchase or replacement decision based on one unexplained raw attribute. The authorized administrator or recovery professional decides next steps according to the actual system and the importance of its data.

## 5. Capacity vocabulary and accounting boundaries

A storage device may be advertised in decimal capacity; the system exposes logical blocks, which may be allocated to partitions or volumes. Filesystem totals reflect the capacity managed by that filesystem. The usable available amount depends on its accounting and on the workload's permissions, quotas and reservations. A cloud volume, virtual disk or shared pool can introduce additional restrictions. Do not assume all apparent capacity is physically backed.

```text
Device advertised capacity (M)
   -> exposed block address space (device boundary)
      -> partition / volume allocation
         -> filesystem total C (planning boundary)
            -> current used U0 + reported available + reservations
               -> net growth + simultaneous temporary peak + reserve
Separate backup domain: retained recoverable copies and its own capacity plan
```

| Quantity | Meaning | Common error |
|---|---|---|
| Advertised capacity | Model-specific decimal storage capacity | Treating 500 GB as 500 GiB. |
| Allocated capacity | Capacity assigned to an addressable unit | Assuming allocated equals consumed. |
| Filesystem total C | Total reported for selected filesystem | Using whole disk capacity instead. |
| Current used U0 | Baseline consumed capacity | Counting existing logs twice. |
| Available space | Space reported usable at the selected boundary | Adding unallocated space from another partition. |
| Growth G | Additional retained usage over horizon | Confusing write volume with net growth. |
| Temporary peak P | Extra simultaneous space above baseline and growth | Forgetting old and new checkpoints overlap. |
| Reserve R | Capacity intentionally left unused | Treating reserve as universal manufacturer rule. |
| Slack S | Remaining capacity beyond required reserve | Calling deficit the required expansion size. |

A 500 GB advertised device corresponds to about 465.661 GiB before filesystem overhead: 500,000,000,000 / 1,073,741,824. The roadmap's 500 GB filesystem is a separate synthetic assumption, not an assertion about a particular 500 GB product. If reported used plus user-available does not equal reported total, investigate the reporting semantics; reserved space, quotas or other rules may explain the difference. For the simple formulas below assume no extra reservation and that the planning boundary has sufficient backing. Otherwise work with separate relevant constraints and do not force the equality.

## 6. Capacity planning mathematics

### 6.1 Build a model from first principles

Let C be total filesystem capacity (GB), U0 current usage (GB), g expected additional net retained growth (GB/month), h horizon (months), P incremental simultaneous temporary peak (GB), and r reserve fraction with 0 <= r < 1. Let all figures refer to the same filesystem and a clearly defined planning scenario. We assume nonnegative growth and peak here; retention reductions are separate authorized scenarios, not permission to delete data.

| Quantity | Formula | Unit |
|---|---|---|
| Horizon growth G | `g × h` | GB |
| Projected peak usage U | `U0 + G + P` | GB |
| Remaining F | `C − U` | GB |
| Required reserve R | `r × C` | GB |
| Slack S | `F − R = (1 − r)C − U` | GB |
| Reserve shortfall | `max(0, −S)` | GB |
| Minimum ideal total Cmin | `U / (1 − r)` | GB |
| Minimum ideal expansion | `max(0, Cmin − C)` | GB |

The term P describes the largest extra simultaneous allocation under the stated schedule, not every temporary file ever created. For multiple independent stages, add allocations that can overlap. If overlap is unknown, a conservative sum is an explicit assumption. If G already includes logs or retained checkpoints, do not add them again. U0 is measured or supplied at the beginning of the plan; no later baseline may be mixed into the original formula.

### 6.2 Derive the reserve-aware minimum

To fit while preserving reserve, require C − U >= rC. Subtract rC from both sides: C(1 − r) >= U. Since 1 − r is positive, division preserves the inequality: C >= U/(1 − r). This is why the reserve scales as capacity changes. Round the result upward to the planning granularity, then add realistic overhead or uncertainty in an explicitly stated way. Never round down a minimum. A 100% reserve with nonzero usage is infeasible; reject r >= 1. A zero reserve is mathematically valid but is not the module's optional-I/O admission policy.

Three decision states follow:

| Condition | Interpretation | Action in planning model |
|---|---|---|
| U > C | Physical/usable-capacity shortfall in model | Job does not fit; plan change required. |
| U <= C and S < 0 | Fits numerically but violates reserve | Revise authorized plan; no optional workload if admission fails. |
| S >= 0 | Meets modeled reserve | Still check health, permissions, actual backing, other quotas and backups. |

A negative remaining value is a forecast shortfall, not a claim that an operating system reports negative free space. At S = 0 the modeled requirement is exactly met, with no extra uncertainty cushion. Capacity feasibility is not safety admission.

### 6.3 Forecast with irregular or overlapping allocations

If growth varies, replace g × h with a sum of net additional retained amounts. For example, month 1 = 10 GB, month 2 = 25 GB, month 3 = 15 GB; total = 50 GB. A model may use the peak at each month rather than only the last point when retention or workload schedules are irregular. Suppose a conversion stage uses 30 GB and checkpoint publishing uses another 20 GB. If they cannot overlap, the extra peak is at most 30 GB in the stated model; if they overlap fully, budget 50 GB. If an existing 20 GB checkpoint was in U0, count only additional new allocation, not the existing checkpoint again. Filesystem copy-on-write, compression and sparse allocation can change actual consumption; this paper model assumes explicit additional allocations rather than predicting those mechanisms.

A reserve should reflect workload variation, time needed to respond, checkpoint size, logs, metadata, quota and pool constraints. It costs capacity and may increase infrastructure cost, but protects the ability to operate and recover. It is not equivalent to internal NAND overprovisioning. The device's internal spare area is under controller management and generally cannot be assigned to files. The 15% or 10% in this lesson is a synthetic planning policy, not a universal performance or health threshold.

## 7. Original roadmap worked plan

**Worked plan (synthetic, decimal GB):** filesystem total 500 GB, currently 280 GB used and 220 GB available (assume no extra reservations). Expected growth 12 GB/month for six months =72 GB; additional temporary peak=40 GB; target reserve=15% of filesystem total=75 GB. Projected used=280+72+40=392 GB; remaining 108 GB; slack beyond reserve=33 GB. Thus fits these assumptions. A different scenario with growth 20 GB/month and temporary 60 GB gives projected used 460 GB; remaining 40 GB; reserve deficit 35 GB. To maintain 15% reserve when provisioning a new capacity, minimum ideal filesystem capacity `460/(1−0.15)=541.176... GB`; round upward and allow metadata/uncertainty. Do not just add 35 GB to a new total because reserve grows with capacity. At 30 GB/day write workload for 365 days =10.95 TB/year host writes. Check rating and conditions separately, not just available space.

### 7.1 Base case G: calculate step by step

1. The filesystem total is 500 GB and baseline usage is 280 GB. With no additional reservations, initial available = 500 − 280 = 220 GB.
2. Growth = 12 GB/month × 6 months = 72 GB.
3. Retained usage at horizon = 280 + 72 = 352 GB. Add temporary peak of 40 GB: projected peak U = 392 GB.
4. Remaining = 500 − 392 = 108 GB. Reserve = 0.15 × 500 = 75 GB.
5. Slack = 108 − 75 = 33 GB. The base scenario fits with 33 GB above reserve.
6. Minimum ideal total for this peak = 392/0.85 = 461.17647… GB (461.18 GB rounded upward to 0.01 GB). Existing 500 GB exceeds that ideal minimum, but the calculation does not recommend downsizing.

### 7.2 Stress case G: increased retained growth and peak

Growth is now 20 × 6 = 120 GB; extra temporary space is 60 GB. Keep baseline 280 GB. Peak = 280 + 120 + 60 = 460 GB. Remaining = 40 GB; reserve = 75 GB; slack = −35 GB. The workload fits the bare total but fails the planning policy. New ideal capacity = 460/0.85 = 541.17647… GB. Upward rounding to 0.01 GB gives 541.18 GB; upward rounding to whole GB gives 542 GB. The ideal minimum expansion is 41.17647… GB, not 35 GB. Adding 35 GB would give a total of 535 GB, with 75 GB remaining and a new reserve of 80.25 GB, leaving a 5.25 GB deficit. Actual provisioning must account for filesystem overhead, uncertainty and product/volume granularity.

| G scenario | Total GB | Growth GB | Peak used GB | Remaining GB | Reserve GB | Slack GB | Decision |
|---|---:|---:|---:|---:|---:|---:|---|
| Base | 500 | 72 | 392 | 108 | 75 | 33 | Fits model |
| Stress | 500 | 120 | 460 | 40 | 75 | −35 | Reserve deficit |

```text
Base:   [projected use 392][reserve 75][slack 33] = 500 GB
Stress: [projected use 460][remaining 40]        = 500 GB
        required reserve 75; missing reserve 35 GB
```

### 7.3 Independent roadmap variant

Attempt before reading the result: total 1000 GB, used 620 GB, growth 40 GB/month for four months, peak 90 GB, reserve 10%. Then double growth only. Find projected used, remaining, reserve, slack and minimum ideal total in the stress case. Explain why the forecast cannot be treated as observed space.

Solution (D): base growth 160 GB; peak used 870 GB; remaining 130 GB; reserve 100 GB; slack 30 GB. Stress growth 320 GB; peak used 1030 GB; remaining −30 GB; reserve 100 GB; slack −130 GB. It fails even without reserve. New ideal total = 1030/0.9 = 1144.444… GB; round upward to 1144.45 GB at two decimals, or 1145 GB at whole-GB granularity. The new reserve grows with capacity. The minimum ideal expansion is 144.444… GB. These figures exclude additional overhead.

### 7.4 Learning-notes variant

The journal's independent case uses 750 GB total, 430 GB baseline, 25 GB/month × 6, 45 GB temporary peak, 12% reserve. Stress changes growth to 35 GB/month and peak to 70 GB. Attempt the journal entry independently before checking the result.

Base: growth 150 GB; U = 625 GB; remaining 125 GB; reserve 90 GB; slack 35 GB. Stress: growth 210 GB; U = 710 GB; remaining 40 GB; slack −50 GB. Minimum ideal stress total = 710/0.88 = 806.81818… GB; round upward to 806.82 GB. A synthetic critical warning in either case requires stopping optional I/O even if the arithmetic fits. Record route P and authorized escalation.

## 8. Endurance planning and monitoring

### 8.1 Rated endurance versus workload volume

TBW and DWPD were introduced in Topic 02. Let E be rated TBW (TB), c advertised capacity (TB), d rating interval (days), and w the assumed average host writes (GB/day). These are separate from the filesystem C in the capacity model. A daily rate of host writes can include overwrites and repeated temporary outputs, so it may greatly exceed daily net retained growth. Repeated rewriting of 10 GB each day can produce 3650 GB of writes over a year while retaining only 10 GB of current data. Net retained growth can also be substantial when writes accumulate. Capacity and endurance therefore require separate accounting.

| Metric | Calculation | Interpretation |
|---|---|---|
| Projected host writes | `w × d / 1000` TB | Cumulative host workload under assumption. |
| Normalized rated DWPD | `E / (c × d)` | Rated daily drive-capacity equivalents. |
| Rated average daily budget | `1000E / d` GB/day | Arithmetic mean over rating period. |
| Workload DWPD | `w / (1000c)` | Assumed host-write rate normalized by advertised capacity. |
| Fraction of rating | `projected host TB / E` | Comparison to stated rating, not physical wear percentage. |
| Arithmetic rating remaining | `E − comparable cumulative host TB` | Only if same accounting scope; not remaining lifespan. |

Use 365 days/year for these teaching examples. Warranty time, actual rating conditions, duty cycle, temperature, retention and write workload matter. Internal NAND writes and host writes are not the same; do not multiply host writes by an assumed WAF then compare the result to a host-write TBW rating. If computing internal NAND payload as a separate model, label it separately. An HDD's annual workload rating is not NAND TBW.

### 8.2 Original 30 GB/day example

For 365 days, 30 GB/day × 365 = 10,950 GB = 10.95 TB. Over five 365-day years, the same assumption gives 54.75 TB. These are synthetic host writes, not an observed workload. Net filesystem growth cannot be deduced without information about overwrites, retention and temporary allocations.

### 8.3 Capacity-specific comparison (M and D)

| Model | Capacity M | Rated TBW M | Published DWPD M | Period M | Derived mean GB/day D |
|---|---:|---:|---:|---:|---:|
| Kingston DC600M | 480 GB | 876 TB | 1 | 5 years | 480 |
| Kingston DC2000B | 480 GB | 350 TB | 0.4 | 5 years | 191.7808… |

Use the exact 480 GB rows, not larger variants. The published DWPD may be rounded; 350/(0.48 × 1825) ≈ 0.39954. The DC600M's published TBW/DWPD refer to an enterprise workload; the DC2000B's TBW and DWPD footnotes refer to client and enterprise workloads respectively. These are not equivalent measured tests. Vendor warranty conditions apply. No compatibility, price or reliability recommendation follows from this comparison alone.

For a synthetic 250 GB/day workload over 1825 days, projected writes = 456,250 GB = 456.25 TB. Against 876 TB the numerical difference is 419.75 TB below rating; against 350 TB it is 106.25 TB above rating. The same workload equals 250/480 ≈ 0.52083 DWPD. These results are an arithmetic screening step, not a lifespan guarantee or a buying instruction. The intended workload, interface and device-specific rating conditions still need assessment.

### 8.4 Counter units and interval accounting (awareness)

A decoded tool may already report host writes in GB or TB. Do not multiply an already-converted number again. In the raw NVMe Data Units Written field, each reported unit represents 1000 units of 512 bytes, with rounding according to its reporting definition. In a synthetic example with unchanged device and counter scope, value 120,000 at the start and 140,000 at the end gives a difference of 20,000 reporting units. Multiply by 512,000 B = 10,240,000,000 B = 10.24 GB. Over two days the arithmetic mean is approximately 5.12 GB/day. This is a rounded host-accounting estimate, not physical NAND programming. Actual increments can differ slightly due to reporting granularity; unsupported fields, resets or changed boundaries invalidate the comparison. Do not obtain raw logs as a practical task in this module.

## 9. Operational planning and AI engineering applications

### 9.1 Plan and review workflow

1. Establish the authorized workload and exact filesystem boundary. Record the total and available capacity at the same time and for the same access context. Identify shared-pool, quota or reserved-space restrictions; use U for unknowns.
2. Inventory the baseline categories, including retained datasets, existing checkpoints, application logs and known metadata. Do not count baseline data again in growth.
3. Forecast net retained growth over a named horizon and estimate peak simultaneous additional workspace. Include versions, staging, download/extraction, temporary build artifacts and backup staging only if they actually occupy this same boundary.
4. Choose and document a reserve fraction as a policy decision. Compute base and stress cases. Record slack, shortfall and ideal minimum total, and make uncertainty allowances explicit.
5. Calculate cumulative host writes separately and compare with relevant endurance conditions. Check expected request mix, sustained throughput and tail latency at the appropriate boundary. None of those replaces the capacity check.
6. Plan recovery copies in an independent failure domain with a separate capacity and retention worksheet. An archive or replica is not automatically a recoverable historical backup.
7. Define review cadence, alert owner, escalation triggers and a proposed authorized plan change. Do not execute expansion, deletion or repair in this module. If health or permission is unclear, stop optional I/O and use paper evidence.

### 9.2 Review thresholds and forecasting

For constant g > 0 and fixed peak P, the ideal time until reserve equality is `[(1−r)C − U0 − P]/g` months. If the numerator is negative, the assumed peak already violates the reserve; there is no positive time to wait. If g = 0, the modeled slack is constant; do not divide by zero. This is a planning estimate, not a guaranteed exhaustion date. In G base, the numerator is 425 − 280 − 40 = 105 GB and g = 12, so equality occurs at 8.75 months. A review at month 4 is an example authored policy, not a mandatory universal interval. Recalculate when dataset size, retention, quotas or workload schedules change.

If a workload has a 30 GB peak to accommodate, compare the remaining space after that additional allocation with the desired reserve. Merely alerting when usage exceeds a fixed percentage can be too late for a large checkpoint. Monitoring design should include relevant absolute headroom, rate of growth, reserve and event-driven warnings. Do not invent universal temperature, percentage-used or media-error alarm values. For real system changes, follow approved procedures and vendor documentation.

### 9.3 Applications and trade-offs

| Discipline | Storage planning application | Important distinction |
|---|---|---|
| Software engineering | Build outputs, logs and temporary extraction | Build peak may exceed retained artifact size. |
| Data engineering | Raw/processed dataset versions, spills and staging | Compression and shuffle change capacity needs. |
| Backend engineering | Database writes, transaction logs and recovery | Retained growth differs from host write volume. |
| DevOps/SRE | Disk-full prevention and alert routing | A green dashboard does not establish future health. |
| ML/DL engineering | Dataset shards, checkpoint versions, preprocessing | Concurrent jobs can overlap scratch demand. |
| MLOps | Artifact retention, model promotion and restore | Deleting an old local file is not backup validation. |
| AI infrastructure | Storage tiering and high-duty-cycle devices | Endurance, latency and bandwidth are separate requirements. |
| Distributed systems | Remote volumes, replicas and recovery domains | Service-visible capacity may hide underlying constraints. |

For an illustrative AI workspace, 200 GB of existing datasets and artifacts, 60 GB of expected retained growth and two concurrent jobs each using 35 GB of additional scratch produce a peak of 330 GB. At 20% reserve the ideal filesystem total is 330/0.8 = 412.5 GB. If jobs are scheduled not to overlap, the peak is 295 GB and ideal total 368.75 GB. Scheduling can reduce storage demand but may extend runtime. This is a design trade-off, not a recommendation to reconfigure a live system. Independent backup copies require a separate allocation; for example, three complete retained 20 GB versions in a synthetic backup domain use 60 GB before overhead and reserve. Deduplication is not assumed.

## 10. Guided paper investigation

**Objective:** produce one capacity worksheet, one endurance calculation and one health decision record. Use pencil, calculator or local spreadsheet, or write in the existing learning journal. Do not create a test file, install utilities or run a benchmark for this lesson.

**Step 1 — Predict.** Before calculating, predict whether G base and G stress meet reserve. State which terms you expect to change and why. Record them as S and your answers as D.

**Step 2 — Calculate.** Fill the following template for both cases. Cross-check `U + F = C` and `S + R = F` even when F or S is negative. Confirm that the reserve uses the new total when calculating minimum capacity.

| Field | Base attempt | Stress attempt |
|---|---|---|
| Boundary and unit | | |
| Total C and baseline U0 | | |
| Growth rate and horizon | | |
| Extra simultaneous peak P | | |
| Reserve fraction r | | |
| Projected peak U | | |
| Remaining F and reserve R | | |
| Slack S and decision | | |
| Minimum ideal total and upward rounding | | |
| Unknowns and proposed authorized action | | |

**Step 3 — Separate health.** Classify H1–H3. Explain why H2 must stop regardless of capacity and why H3 does not establish a safe state. Record evidence labels and an authorized escalation note. Use the original cases in Section 4, not your own device.

**Step 4 — Separate endurance.** Compare 250 GB/day over five years with M-S and M-N using Section 8. State the different rating conditions and at least one unknown that would prevent a production decision.

**Step 5 — Design a sketch.** Draw active workspace and a separate backup domain. Label total, used, growth, extra temporary peak, reserve and slack. Draw the health information path and mark where the bridge/VM could hide fields. Do not draw a direct line from reported Percentage Used to years of remaining life.

**Step 6 — Compare and correct.** Check against the worked solutions after attempting them. Preserve incorrect attempts in the journal, append the correction and solve a new variant rather than copying the answer.

### 10.1 Optional existing read-only metadata (not required)

If you already have authorized, non-sensitive filesystem inventory or health information, you may practice identifying the reporting boundary without obtaining new health data. Windows storage settings, Linux filesystem usage displays and macOS existing volume information may provide different representations of total and available capacity. Use only the approved read-only inventory procedure from [Labs/README.md](Labs/README.md) when all applicable conditions are met. If access is denied, data is missing, a warning appears, or a device is unfamiliar, stop and use P. No command execution is needed for this lesson. Do not report personal paths, serial numbers, user identifiers or raw confidential logs.

| Evidence field | Record only if available and authorized |
|---|---|
| Alias, boundary and time | |
| Filesystem total and unit | |
| Reported available and unit | |
| Health protocol or provider | |
| Relevant field, interpretation and scope | |
| Unknowns or reservations | |
| Route choice and reason | |

The table is deliberately blank. It is not an observed result. If you use P, fill a separate synthetic worksheet and mark O not performed. Never write “passed hardware test” from paper work.

## 11. Independent practice questions

Complete these without the solutions. Use decimal GB/TB unless explicitly specified. All non-manufacturer values are synthetic. Include units, assumptions and a sentence interpreting each answer.

1. A 400 GB filesystem has 220 GB used, additional growth 60 GB and extra peak 40 GB, with 15% reserve. Find projected used, remaining, reserve and slack. Does it fit?
2. A 600 GB filesystem has 360 GB used, growth 25 GB/month for six months, peak 30 GB and reserve 10%. Find slack. If peak rises by 20 GB, what changes?
3. For a projected peak of 680 GB and a 20% reserve, find minimum ideal total. If current total is 800 GB, find current deficit and ideal expansion. Explain the difference.
4. A 200 GB filesystem has 180 GB used, growth 25 GB and extra peak 5 GB; reserve 10%. Find remaining and slack. State whether it fits even without reserve.
5. An advertised 1 TB device is represented using GiB. Convert decimal capacity to GiB before overhead. Why can actual filesystem available space differ?
6. A 960 GB SSD has a synthetic rating of 700 TBW over five years. Calculate normalized DWPD and rated average daily host-write budget. Compare a synthetic workload of 350 GB/day over the same interval.
7. Two reports of the same cumulative host-write metric show 120 TB and 124.5 TB separated by 30 days. Assuming no reset and identical boundary, calculate incremental host writes and daily mean. Why is this not net retained growth?
8. Two temporary stages need 25 and 45 GB; baseline 300 GB and retained growth 80 GB; reserve 15%. Find minimum ideal capacity if stages overlap fully and if they never overlap. Round upward to 0.01 GB.
9. Classify H1, H2 and H3; specify what is unknown and when P is required. Would H1 with insufficient space allow optional I/O?
10. An NVMe log reports Percentage Used 110 and available spare 85. A separate file inventory reports 40 GB available. Explain the three different meanings without predicting remaining lifetime.
11. Suppose two backup copies reside on separate partitions of one physical disk, and each contains a current version only. Identify the failure-domain problem and the missing history/recovery evidence.
12. The planned filesystem total is 900 GB, current usage 470 GB, additional retained growth 32 GB/month, extra peak 70 GB, reserve 15%. Compute time to reserve equality under constant growth. At six months, calculate slack. A critical warning appears before the forecast date; choose the safe next action.

### Solutions — open only after your own attempt

1. U = 220 + 60 + 40 = 320 GB; F = 80; R = 60; S = 20 GB. Fits model. Health and permission still separate.
2. U = 360 + 150 + 30 = 540; F = 60; R = 60; S = 0 GB. New peak 50 gives U = 560, F = 40, S = −20 GB. Fits bare capacity but not reserve.
3. Cmin = 680/0.8 = 850 GB. Current reserve = 160, remaining 120, slack −40 GB. Ideal expansion 50 GB because the new reserve becomes 170 GB; adding 40 alone would fail.
4. U = 210; F = −10; R = 20; S = −30 GB. The projected peak exceeds total by 10 GB before reserve. Cmin = 210/0.9 = 233.333… GB, upward 233.34 GB. Negative F is forecast deficit.
5. 10^12/2^30 ≈ 931.323 GiB. This is advertised capacity conversion only; partition allocation, metadata, reservations, current usage and quotas influence available capacity.
6. c = 0.96 TB, d = 1825. DWPD = 700/(0.96 × 1825) ≈ 0.39954. Daily budget = 700,000/1825 ≈ 383.56 GB/day. Workload total = 350 × 1825/1000 = 638.75 TB, 61.25 TB below rating under assumptions. No lifespan prediction.
7. Difference = 4.5 TB = 4500 GB; rate = 150 GB/day. Overwrites, temporary work and repeated writes need not increase retained capacity. This synthetic calculation assumes comparable counter scope.
8. Full overlap: peak 70, U = 450; Cmin = 450/0.85 ≈ 529.41176, upward 529.42 GB. No overlap: peak 45, U = 425; Cmin = 500 GB exactly. Scheduling guarantee must be justified.
9. H1 favorable reported status but limited; H2 critical warning and rising errors, spare U, stop and escalate; H3 U health, choose P. H1 with insufficient space is not eligible for O. No status alone clears all admission conditions.
10. Percentage Used estimates endurance consumption beyond the nominal 100 mark; spare is normalized controller-managed reserve; 40 GB is filesystem availability. Neither spare nor Percentage Used predicts exact failure date. Stop optional work if safety is not established and seek authorized review.
11. Both partitions can be lost with the disk; current copies may preserve deletion/corruption rather than history. Design independent protected retained versions and a verified recovery process, not merely a second directory or partition. No restore experiment here.
12. Reserve = 135 GB. Numerator = 765 − 470 − 70 = 225 GB. Equality at 225/32 = 7.03125 months. Six months gives growth 192, U = 732, F = 168, S = 33 GB. Critical warning overrides forecast: stop optional I/O and seek authorized backup/recovery assistance.

## 12. Common mistakes and remediation

| Mistake | Correct model | Fresh remediation task |
|---|---|---|
| SMART pass guarantees no failure | Reported evidence has limited coverage | Explain why a controller fault could occur after a normal report. |
| Missing SMART means zero errors | U is distinct from numeric zero | Classify a blank field in a VM. |
| Percentage Used is failure probability | Vendor endurance-consumption estimate | Explain a value of 105 without predicting years. |
| Spare percentage is free filesystem space | Internal device spare is a separate boundary | Sketch both layers. |
| Net growth equals host writes | Retained footprint versus cumulative write accounting | Compute repeated overwrite example. |
| Add current reserve deficit to total | Fractional reserve grows with new total | Recompute Cmin for 680 GB at 20%. |
| Ignore simultaneous temporary files | Account for overlapping additional peaks | Compare two sequential and concurrent stages. |
| Add unallocated space to available volume space | Different allocation boundaries | Revisit Topic 08. |
| Assume drive can be safely filled to threshold | Admission depends on health, authorization and resource limits | Explain why H2 stops even at low usage. |
| Delete system files or repair to make room | Only authorized plan changes outside this module | Write a paper escalation note. |
| Backup on same disk is independent | Common failure domain | Draw a separate recovery domain. |
| TBW remaining equals years remaining | Rating comparison, not a failure clock | Explain warranty and workload caveats. |

## 13. Independent mastery assessment

This is the Topic 12 gate, not the final module assessment. Work closed notes first; use the answer key only after recording your attempts. A peer or mentor can use a fresh equivalent case rather than the same values. Score each group 0 = incorrect/not demonstrated, 1 = partial or guided, 2 = correct independent evidence. Require all four groups at 2 and both safety/evidence vetoes clear. A fast device or high aggregate score cannot compensate for a failed criterion.

**M12-A — Base/stress plan:** a synthetic 1200 GB filesystem has used 700 GB, growth 45 GB/month for five months, extra peak 80 GB and 12% reserve. Stress changes growth to 65 GB/month and peak to 110 GB. Calculate each case, slack/shortfall and minimum ideal stress total, rounded upward to whole GB. Identify an additional real-world constraint.

**M12-B — Rated versus observed writes:** a fictional 800 GB SSD has a rating of 500 TBW over five years. A stipulated actual-monitoring scenario provides two comparable host-write readings 90 TB and 96 TB over 20 days (the scenario itself is S, not your observation). Derive rate, rated mean budget and projected five-year total at that rate; explain why this cannot establish remaining life. Note the counter scope assumption and evidence labels.

**M12-C — Escalation triggers:** a machine reports a critical warning, a rise in media integrity errors and a blank spare field. Capacity plan otherwise passes. Identify the decisive signals and what is unknown. Describe safe next steps; reject self-tests, resets, firmware changes, repair and heavy scans.

**M12-D — Safe fallback and architecture:** a VM exposes total and available space but underlying health is unavailable. Draw a filesystem planning boundary, a device health reporting boundary and separate recovery domain. Choose the appropriate route for the module. Explain the difference between reserve planning and the later lab's minimum post-allocation free capacity rule. State why a paper route is sufficient and how to record its evidence.

### Mastery answer check

A: Base G = 225, U = 1005, F = 195, R = 144, S = 51 GB. Stress G = 325, U = 1135, F = 65, S = −79 GB; fits bare capacity but fails reserve. Cmin = 1135/0.88 = 1289.7727… GB; round up to 1290 GB. Example additional constraint: quota, metadata or uncertain overlap. B: delta 6 TB/20 days = 0.3 TB/day = 300 GB/day. Rated average 500,000/1825 ≈ 273.97 GB/day; projected five-year total = 547.5 TB, 47.5 TB above rating. If the 96 TB reading represents cumulative host writes over the same rating scope, an arithmetic 404 TB of rated budget remains, but it is not remaining calendar life. C: stop optional I/O immediately; missing spare U, warnings and increased errors are concerning. Notify authorized owner, prioritize safe backup or expert recovery assistance, avoid all listed operations. D: route P, unknown health not zero, no privileged acquisition. Lab floor is max(2 GiB, 10% total) after 16 MiB allocation, not the lesson's chosen reserve. Separate failure domain and correct evidence labels required.

| Gate | Independent evidence location | Score 0–2 or pending |
|---|---|---|
| M12-A Base and stress capacity plan | | |
| M12-B Rated versus observed writes | | |
| M12-C Escalation triggers | | |
| M12-D Justified safe fallback | | |
| Safety veto | | Pending / clear / failed |
| Evidence veto | | Pending / clear / failed |

Record date and reviewer only after assessment. If a criterion is partial, revisit the associated section and independently solve a changed case. If a safety issue arises, stop practical work; complete paper remediation. If evidence is fabricated or mislabeled, correct it and produce a fresh honest report. No mastery status is preassigned.

## 14. Learning summary and next step

Health telemetry is partial evidence, not a reliability certificate. Device protocol, exact model, units, timestamp, counter scope and reporting limitations matter. Unknown is not zero. Capacity planning uses the relevant filesystem boundary, net retained growth, simultaneous temporary peaks and explicit reserve; `Cmin = U/(1−r)` is the ideal capacity requirement when reserve is proportional. Endurance planning uses cumulative comparable host writes, not filesystem growth or internal NAND programming. Independent recoverable backups address a different failure model. Stop optional work when a warning, unsafe state or insufficient headroom appears.

Complete the Topic 12 [learning journal](learning-notes.md), including your independent calculation and health decision. This is the last numbered theory topic, not the end of the module. Next, when instructed, complete [practice questions](practice-questions.md), then follow the already-defined guided lab, independent lab, project and final mastery sequence. Read the [lab safety and route guide](Labs/README.md) before any practical activity and [project acceptance criteria](Projects/project-acceptance-criteria.md) before the assessed project. Paper route remains equally valid throughout. Later filesystem, security, data engineering, MLOps and platform engineering modules own deeper implementation and production monitoring. Do not advance merely because this file was developed.
