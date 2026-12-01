# Storage Devices and Data Persistence — Laboratory README

**Version:** 1.0 · instructional baseline  
**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C02-Computer Hardware and Processor Architecture/`  
**Module:** `06-Storage-Devices-and-Data-Persistence/`  
**Location:** `Labs/README.md`  
**Use:** Read before either laboratory, and revisit the safety and evidence contracts before the assessed project. This orientation does not execute any storage operation or replace the lab instructions.

## 1. Purpose and learning outcomes

A storage engineer needs to explain how a request moves through a system, interpret specifications with their conditions, derive correct metrics and decide whether an observation is safe and meaningful. These laboratories turn the twelve theory lessons into a small, reproducible investigation. The object is not to measure the fastest drive, optimize a device, or administer a live storage system. It is to compare evidence, predict outcomes, perform arithmetic and explain the limits of the conclusions.

For example, an AI training workflow needs adequate space for datasets and checkpoints. A cached file read can be quick even on a slow physical device, and a write acknowledgement need not mean a checkpoint is durable. A drive specification alone therefore cannot answer whether a workflow is recoverable or whether its active dataset fits alongside temporary artifacts. You will learn to separate these questions and support each conclusion at the right boundary.

By the end of the guided and independent activities, you should be able to:

- Sketch HDD and NAND SSD internal mechanisms and a host-to-storage path, including potential caches.
- Compare exact manufacturer capacity variants, media, interface, form factor, performance metrics and endurance conditions without inferring device compatibility from a connector shape.
- Calculate decimal/binary capacity, rotational latency, interface ceilings, logical address ranges and alignment under explicit assumptions.
- Distinguish forward-contiguous, permuted and repeated-hot access; calculate requested bytes and application-level completion rate, throughput and latency with their units.
- Interpret queue occupancy only under a consistent stable boundary; distinguish a count of application calls from physical disk operations.
- Explain partitions, volumes, filesystem available capacity, cache/write-buffer behavior, durability, redundancy, backup recovery and device-health limitations.
- Produce a separate guided report and independent report, preserve original attempts and corrections, and make an explicit safe-route and mastery decision.

## 2. Navigation and readiness

| Resource | Role | When to use |
|---|---|---|
| [Module README](../README.md) | Entry gate, safety and learning order | Before all work |
| [Learning notes](../learning-notes.md) | Independent attempts, corrections and evidence aliases | Throughout |
| [Practice questions](../practice-questions.md) | Formative assessment and remediation | After relevant theory |
| [01 — Guided laboratory](01-compare-storage-specifications-and-safe-io-observations-guided-lab.md) | Worked investigation using case G | After twelve theory gates |
| [02 — Independent laboratory](02-independent-practice-and-evidence.md) | Fresh investigation using case I | After guided lab and remediation |
| [Project orientation](../Projects/README.md) | Assessed project entry and workflow | After both labs |
| [Project acceptance criteria](../Projects/project-acceptance-criteria.md) | Mandatory project contract | Read before project work |
| [Assessed project](../Projects/01-compare-storage-specifications-and-safe-io-observations.md) | Independent engineering assessment using case J | After both labs |
| [Module review and mastery](../module-review-and-mastery-check.md) | Fresh case K and module exit | After project acceptance |

During staged curriculum development, links to not-yet-developed files identify planned destinations. Do not treat a missing future file as completed instruction or invent its contents.

| Required lesson | Readiness evidence before practical work |
|---|---|
| [01 — HDD](../01-hdd-platters-seek-time-and-rotational-latency.md) | Draw head/platter/spindle; calculate rotational mean |
| [02 — NAND and endurance](../02-ssd-nand-flash-pages-blocks-and-endurance.md) | Distinguish page/erase block and TBW/DWPD |
| [03 — Interfaces](../03-sata-nvme-and-pcie-storage-interfaces.md) | Separate protocol, link, form and coded ceiling |
| [04 — Addressing](../04-storage-blocks-sectors-and-logical-block-addresses.md) | Calculate capacity, LBA range and reject an invalid request |
| [05 — FTL](../05-ssd-controller-flash-translation-layer-and-trim.md) | Trace out-of-place update, deallocation and reclamation on paper |
| [06 — Access patterns](../06-sequential-versus-random-io.md) | Classify offsets and compare equal payloads |
| [07 — Performance](../07-iops-throughput-latency-and-queue-depth.md) | Compute rate, throughput and distinguish response-time boundaries |
| [08 — Organization](../08-partitions-volumes-and-formatting-concepts.md) | Draw device, partition, volume and filesystem layers |
| [09 — Durability](../09-storage-caches-write-buffers-and-durability.md) | Explain acknowledgement versus recoverable state |
| [10 — RAID and backup](../10-raid-redundancy-versus-backups-awareness.md) | Compare one-device failure and accidental deletion |
| [11 — Deployment](../11-local-external-and-network-storage-overview.md) | Explain local/external/network paths and trade-offs |
| [12 — Health and planning](../12-storage-health-smart-and-safe-capacity-planning.md) | Interpret unknown/critical health and calculate capacity reserve |

Recall earlier modules: bytes and bits, decimal and binary units, address arithmetic, CPU versus RAM versus storage, cache locality and latency versus bandwidth. You do not need a programming language, advanced Linux, a storage administrator account or a second computer. Explain each readiness item independently in your notes; correct gaps before its associated task.

```text
Module README + notes + twelve theory gates
                 |
          choose safe track
                 |
       guided lab G (P or O)
                 |
      correct and retest gaps
                 |
    independent lab I (P or O)
                 |
    project J (P or O) + rubric
                 |
         fresh mastery K
```

## 3. Guided versus independent work

| Dimension | Guided G | Independent I |
|---|---|---|
| Purpose | Learn the investigation sequence with instructions | Transfer the same reasoning to new inputs |
| Comparison | M-H and M-S first, M-N extension | M-S and M-N at equal capacity |
| Address and workload | Case G | Case I, new boundary and offset calculations |
| Health and recovery | H1–H3; recovery sketch | H2/H3, new paper failure scenario |
| Performance | Derive G metrics; optional bounded observation | Derive I metrics and separate stable occupancy model |
| Capacity | Base and stress projection G | Base and changed temporary peak I |
| Output | Nine guided deliverable groups | Eight independent tasks with explanations |
| Completion | All required groups correct, both vetoes clear | All eight tasks at score 2, both vetoes clear |

The exact fixtures, answer keys and task instructions belong in their corresponding lab files. Use separate reports, not a renamed copy of the guided report. A guided result does not establish independent mastery. Project acceptance is separate again. The assumed storage workload, address-space fixture and capacity-planning volume may describe different synthetic systems: never merge them into a claim about the topology of one physical device.

## 4. Choose your learning route

**Track P — paper and sample data.** This is a complete and equally valid route. Use pencil/paper, a calculator or a local spreadsheet; read supplied manufacturer rows and synthetic fixtures. No installation, OS command, hardware observation or physical measurement is required. Write that actual observation is unavailable/not attempted, and keep all predictions and derived values labeled. A browser is optional if permitted; supplied specification excerpts can be used instead. Never invent a result to fill an unavailable field.

**Track O — optional application-file observation.** Only if all safety conditions are satisfied, add a small, bounded observation of a disposable regular file. The supplied recipe belongs in the guided lab; use it unchanged in subsequent eligible activities. A pre-existing supported Python 3.11+ interpreter and the standard library are sufficient; you are not being assessed on Python programming. No installation or privilege change to make O possible. The file is newly created in a unique temporary folder within an explicitly authorized existing folder. The operation is at the application boundary and may be served by RAM.

```text
Do I have an authorized, local, non-synced folder?
  no / unsure --> P
  yes --> known healthy storage, backups, target and permissions?
           no / unsure --> P
           yes --> existing supported interpreter, enough space/memory/time?
                    no / unsure --> P
                    yes --> choose P or optional O
                             O error/warning/timeout --> stop --> P
```

Choosing P is not a failed practical activity. Do not attempt O simply to obtain higher marks. An aborted O attempt consumes the allowed attempt for that activity; do not retry for better numbers. Preserve the reason, then complete the equivalent paper reasoning. If there is a safety violation, stop and remediate the veto before declaring completion. Optional metadata inspection is not required even on O; if permissions fail, do not elevate.

## 5. Mandatory storage, data and system safety contract

The following rules apply to all activities, including the project. They take precedence over a desire to collect a measurement.

1. Read only approved metadata. Never target a raw block device, physical disk path, recovery partition, system folder, another person's files, removable device during active use, network share or production service. No elevated privileges, partition creation/deletion, formatting, TRIM/secure erase, RAID change, firmware, controller/cache or BIOS changes. No stress tests, cache dropping, direct I/O, disk repair, SMART self-tests or arbitrary file deletion. No physical opening or cable removal.
2. Use a personal, authorized local non-synced folder on a healthy device with known capacity and current backups of important data. If unsure, choose paper route. Confirm target volume/path and permissions first. Refuse to initialize/repair any device if prompted. No sensitive content in a test file; no sharing serial numbers, machine names, user paths or confidential logs. If a machine reports health concerns, stop and seek authorized help; do not run I/O to diagnose a failing disk.
3. Optional script below creates a new uniquely named temporary directory inside an explicitly chosen existing folder. Only a 16 MiB disposable regular file is created; no raw-device write or overwrite; three sequential and three permuted reads at most, 4 KiB each, total payload reads ≤96 MiB/run. Maximum one run each for guided, independent and project, on separate sessions if desired; total logical payload writes ≤48 MiB across those three runs, not a bound on physical flash writes or filesystem metadata. No reruns for better numbers. Preflight minimum available 2 GiB and at least 10% free after accounting for test size, whichever is stricter. These are conservative authored lab gates, not vendor thresholds. Never run if quotas/reservations or storage health are unclear. Choose P if time is constrained.
4. Script checks a 20-second cooperative elapsed budget between operations and before each write chunk or seek/read iteration. A blocked operating-system call can exceed this; not a hard wall-clock timeout. Stop immediately on error, heat/noise warning, unexpected system activity or slowdown; use Ctrl+C in the running terminal if responsive, do not force power-off. If still blocked, seek assistance, no repeated attempts. File is cleaned up by the temporary-directory context during normal completion or ordinary exception/interrupt; a crash may leave it. If cleanup fails, report the exact temporary folder locally and remove only the confirmed disposable file and empty directory using normal OS file manager after verifying identity. Never recursive-delete an uncertain path or unrelated data.
5. Observe without manipulation: leave page cache intact, keep background work as-is except voluntarily close your own unnecessary apps normally, never stop services. A file-level read count is not a physical device IOPS counter. Repeated reads of 16 MiB may be served entirely from RAM; no cold-cache or drive-speed claims. No durability test, power-cut test or physical workload inference. Treat script timing as local application observations with caveats, not a comparative hardware benchmark.
6. Evidence honesty is a separate veto: label manufacturer specs, synthetic fixture, derived expected result and actual observation separately. An inaccessible utility field is `not exposed`, not invented; no screenshots of data not obtained. Never copy expected answers into observed columns. A paper trace is a legitimate educational route, not a simulation execution claim.

Any violation of items 1–6 stops the activity and invalidates its mastery score until remediation. The project never requires a particular measured rate, hardware upgrade or purchase.

### 5.1 Preflight checklist (fill before any optional action)

| Check | Learner record (blank until checked) |
|---|---|
| Date, activity G/I/J and track P/O | ___ |
| Target is explicitly authorized, existing, local, nonsynced and personal | ___ |
| Target volume and permissions verified without elevation | ___ |
| Known health adequate; no active warning, uncertainty, abnormal heat/noise or failing storage | ___ |
| Important data backed up with recoverable copies | ___ |
| Not a system, recovery, shared, network, raw-device or production path | ___ |
| Free bytes, total filesystem bytes and remaining reserve verified | ___ |
| Quotas/reservations and memory pressure checked; no uncertainty | ___ |
| Approved pre-existing Python version; recipe read and understood at action level | ___ |
| Attempt count for this activity checked (0 before O) | ___ |
| Stop conditions understood; enough time to supervise | ___ |
| Evidence will exclude private identifiers and paths | ___ |
| Decision and reason | ___ |

For P, record the track and reason, and mark physical-action checks not applicable; do not invent space, health or platform information. For O, every applicable preflight item must be satisfied. If uncertainty cannot be resolved safely, P is the route.

### 5.2 Exact resource envelope

| Bound | Per eligible activity |
|---|---|
| Regular-file logical payload | 16 MiB = 16,777,216 B |
| Application read size | 4 KiB = 4096 B |
| Complete traversal count | 4096 reads |
| Forward traversals | 3 maximum |
| Seeded-permuted traversals | 3 maximum |
| Total logical payload read | At most 96 MiB |
| Total logical payload written | At most 16 MiB |
| Attempt allowance | One run for each G, I and J, no reruns for better numbers |
| Across all three activities | At most 48 MiB logical payload writes; 288 MiB logical payload reads |
| Time budget | 20 s cooperative check, not a hard timeout |
| Minimum free space after file allocation | Greater of 2 GiB and 10% of total filesystem capacity |
| In-memory payload | 16 MiB plus interpreter and other overhead; avoid memory pressure |

These limits cover logical payload, not physical NAND writes, disk activity, filesystem metadata or actual peak process memory. The optional recipe checks time at operation boundaries: an OS call can block longer. No external service, cache flush/eviction, stress test or durability test is authorized.

**Admission arithmetic (illustrative only).** Let `F` be available filesystem bytes before creation, `C` be its total bytes, `S=16×2^20` B and `R=max(2×2^30, 0.10×C)`. Require `F−S ≥ R` and all other checks. To avoid fractional bytes, round the reserve upward if needed. Example: a synthetic 40 GiB filesystem with 5 GiB available retains `5−16/1024=4.984375 GiB`. Its reserve is 4 GiB, so it meets this numerical check. With exactly 4 GiB available, it retains 3.984375 GiB, so it fails. With 12 GiB total, reserve is 2 GiB, not 1.2 GiB; exactly 2 GiB available fails after allocation. A passing arithmetic check alone does not authorize O. Available space can change concurrently and quota or reserved space may complicate a report; if unclear, use P. The lab reserve is distinct from the scenario-specific capacity-planning reserve in the paper fixtures.

## 6. Educational tools and read-only inspection

Use the following only within the safety contract. These are inventory routes, not methods for altering storage. Exact menus, fields and tool availability depend on the installed OS, version and provider. Use local authorization; no remote inventory, physical device paths or administrator privileges. Commands are optional; if a command fails, record U and switch to the supplied cases.

| Platform | Permitted route | Limitations |
|---|---|---|
| Windows 10/11 or supported Windows with Storage module | Settings > System > Storage; optional PowerShell inventory below | Provider can expose virtual devices or omit media, bus, health or sector fields |
| Linux with util-linux/coreutils | Listed `lsblk` and `df` queries only | ROTA/TRAN are reports, possibly incomplete; VM/container results may be virtual; `df` describes filesystem |
| macOS with Disk Utility | View > Show All Devices; inspect existing device/volume; Finder Get Info | APFS volumes can share container space; no guarantee of health/sector/interface details |
| Restricted or unknown system | Supplied manufacturer rows and synthetic fixtures | No claim about personal hardware |

Windows (normal PowerShell session, only if approved):

```powershell
Get-PhysicalDisk | Select-Object MediaType,BusType,Size,LogicalSectorSize,PhysicalSectorSize,HealthStatus
Get-Volume | Select-Object DriveLetter,FileSystem,Size,SizeRemaining,HealthStatus
```

Linux (normal account, `df` from the approved directory):

```bash
lsblk -b -o NAME,TYPE,SIZE,ROTA,TRAN,LOG-SEC,PHY-SEC
df -B1 .
```

Do not substitute commands with modification options. If fields are empty or denied, record `not exposed` (U), not zero. In macOS inspect only; never click Erase, Partition or First Aid for this exercise. If the OS prompts to initialize or repair a device, refuse and stop. A reported normal status is not a prediction of future reliability. Neither `lsblk` nor `df` is a SMART health check. Do not run SMART self-tests. Available health fields may be interpreted only if already exposed through approved read-only tooling and with model/protocol-specific context.

Record platform/tool version and a neutral target alias, such as `local-volume-A`. Do not publish machine names, disk identifiers, serial numbers, user directories, drive-letter associations with private files or raw terminal screenshots with private context. Manufacturer models refer to public specification rows, not personal device identifiers.

### 6.1 Specification inputs and case selection

Use the shared manufacturer comparison rows in the guided lab (M-H, M-S, M-N), not a shopping list. Record the exact public model and capacity, source document/page or capacity row, and relevant test footnotes. M-H is Seagate BarraCuda ST2000DMZ08; M-S is Kingston DC600M 480 GB; M-N is Kingston DC2000B 480 GB. The source IDs from the roadmap are R02, R05, R06 respectively. Do not imply these models are installed. If a spec is unavailable, mark U rather than extrapolating. Compare similarly defined metrics only; an advertised read rate divided by a coded-link ceiling is a derived ratio, not observed utilization.

| Fixture | Intended use | Avoid |
|---|---|---|
| G | Guided address, pattern, performance and capacity exercise | Reusing G answers as independent work |
| I | Independent variation and separate stable queue-occupancy model | Assuming finite sample proves stable queue behavior |
| J | Assessed team storage scenario | Treating manufacturer maxima as guaranteed workload rates |
| K | Fresh module mastery | Using the key before independent attempt |
| H1/H2/H3 | Synthetic health interpretations | Using synthetic health to authorize real I/O |

## 7. Measurement concepts and result validation

The following calculations are small practice examples, not actual observations. For a chosen boundary, `N` is completed requests, `T` is elapsed seconds, `D` is completed payload bytes, `s` is constant full request size in bytes. Application completion rate `R=N/T`, payload throughput `D/T`; when all completed requests have size `s`, `D=N×s`, so throughput also equals `R×s`. When request sizes vary, sum their completed bytes. Do not mix submission counts with completed bytes or durations from a different sample.

**Synthetic example (S inputs, D outputs):** 1000 completed 4 KiB file reads in 2 s. Rate = 1000/2 = 500 operations/s. Bytes = 1000×4096 = 4,096,000 B. Throughput = 4,096,000/2 = 2,048,000 B/s = 2.048 MB/s = 1.953125 MiB/s. Independent check: 500×4096 = 2,048,000 B/s. Nothing here measures disk IOPS. If a separate stable hypothetical model supplies mean response time 2 ms at the same boundary with the same long-run rate, mean outstanding requests `Q=R×W=500×0.002=1`. Without that consistent model, do not infer Q from elapsed time alone.

The optional recipe reads each payload block once per traversal, either forward or seeded-permuted. Each complete traversal must have 4096 completed reads and 16,777,216 bytes. Record the six traversals (three of each order, alternating which starts a round), or stop and report an incomplete attempt. Compare the median and range for each order only when all three samples are valid. A median of three values is the middle of the sorted values; range can be expressed as minimum–maximum (or explicitly label max minus min as a spread). Do not claim significance, tail p99, cold-cache performance or causal differences from three small observations. A permuted traversal may be quicker; do not rerun to force the hypothesis.

The read-call elapsed mean excludes the seek and verification work; traversal elapsed includes these and loop overhead. `buffering=0` disables Python buffering, not OS caching. A file seek changes a logical file position, not necessarily a mechanical head location. The application's serial stream does not reveal device queue depth, physical sector visits, physical write amplification or durable persistence. Do not combine read-call mean with traversal-rate numerator to infer device occupancy. A just-created 16 MiB file may remain in RAM. Do not drop caches or perform a cold-cache benchmark.

### 7.1 Optional observation worksheet (empty)

| Round | Order | Completed reads | Bytes | Elapsed s | App ops/s | MiB/s | Mean read-call µs | Notes/evidence |
|---|---|---:|---:|---:|---:|---:|---:|---|
| ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ |
| ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ |
| ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ |
| ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ |
| ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ |
| ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ |

For P, do not complete these as O rows; use derived fixture metrics with D labels in a separate paper table. For O, record the exact output order, tool version and redacted evidence. Validate counts, units and two recalculated rates using arithmetic. If the script reports an incomplete sample or any issue, stop, label incomplete and use P.

| Order | Three valid traversal rates | Median | Min–max | Interpretation and confounders |
|---|---|---|---|---|
| Forward | ___ | ___ | ___ | ___ |
| Permuted | ___ | ___ | ___ | ___ |

## 8. Evidence classification and report integrity

| Label | Meaning | Appropriate entry |
|---|---|---|
| M | Manufacturer-reported | Capacity-specific public datasheet value with conditions |
| S | Synthetic input | Supplied paper workload or geometry, not an actual system |
| D | Derived expected result | Independently calculated capacity, rate or prediction |
| O | Actual permitted observation | Redacted read-only inventory or actual valid file-level run |
| U | Unavailable/unverified | Missing property, blocked access, observation not attempted |

Do not relabel a synthetic case as observed because it was evaluated using a spreadsheet. A calculation based on an observed count is a derived calculation with explicit O input provenance; retain both. Source tracking belongs in your report and learning journal, not in copied lesson answers. Report model/version and source ID where applicable, units, exact boundary and limitations. Keep original attempts; never erase an incorrect answer to make it look initially correct.

| Evidence ID | Activity/track | Label | Source or fixture | Boundary and assumptions | Result/units | Independent check | Limitation | Relative alias |
|---|---|---|---|---|---|---|---|---|
| ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ |

A reproducible report includes the date, route and rationale, input data, calculations with intermediate steps, labeled diagrams, expected-versus-observed separation, discrepancies, correction and fresh-retry evidence. Keep your own permitted output local; share only sanitized details. Suggested evidence aliases are not extra curriculum files and do not require creating directories on the learner's device. An incomplete observation may be recorded truthfully without failing P. A fabricated observation invalidates the evidence veto.

### 8.1 Troubleshooting and cleanup

| Situation | Safe response |
|---|---|
| No approved interpreter or unknown permissions | P; do not install or elevate |
| Missing health info, abnormal heat/noise or critical warning | No I/O; stop optional actions; prioritize authorized backup/escalation if warning |
| Free space or quota unclear | P; do not delete files to meet the threshold |
| Short read/write or invalid sample | Stop; preserve error category, not private path; use P |
| Elapsed budget exceeded or call blocked | Stop if responsive with Ctrl+C; no forced shutdown; seek authorized help if blocked |
| Unexpected result but valid observation | Explain possible confounders; do not rerun for preferred numbers |
| Temporary directory remains after crash | Verify exact disposable file and empty folder locally; use normal file manager only for those confirmed items; seek help if uncertain |
| Arithmetic mistake | Correct on paper and retest with fresh numbers, no new hardware I/O |
| Unexpected repair/initialization prompt | Cancel; stop; do not change storage |

Normal context cleanup removes the disposable file and temporary directory; it is not secure erasure and cannot guarantee cleanup after a crash. Check cleanup locally; do not recursively delete an uncertain path, remove unrelated files or disclose private paths in shared evidence. P requires no test-file cleanup.

## 9. Deliverables and mastery gates

### 9.1 Guided evidence groups (all nine required)

| Group | Required output | Evidence alias/status |
|---|---|---|
| G1 | Safety sheet and track decision | ___ |
| G2 | HDD, SSD and host-to-storage diagrams | ___ |
| G3 | Source comparison, two interface ceilings and endurance calculation | ___ |
| G4 | Address worksheet, alignment and invalid boundary | ___ |
| G5 | Two offset plots and predictions | ___ |
| G6 | Performance metrics and independent check | ___ |
| G7 | Partition, health, capacity and recovery explanation | ___ |
| G8 | Observation or paper fallback record | ___ |
| G9 | Discrepancies, cleanup and lessons | ___ |

The guided lab must complete all groups, critical checks and both vetoes. Correct errors before the independent lab. The group breakdown here is an orientation map of the prescribed deliverables, not a replacement for the guided task instructions.

### 9.2 Independent tasks (all eight at 2)

| Task | Independent evidence required | Score 0–2 / evidence alias |
|---|---|---|
| I1 | Equal-capacity SSD comparison: compatibility, rates and endurance | ___ |
| I2 | New address calculation and rejection of invalid range | ___ |
| I3 | Access trace and LBA list, counterexample and payload | ___ |
| I4 | Rate/throughput and separate stable queue model | ___ |
| I5 | Base and stress capacity plan, reserve and minimum target | ___ |
| I6 | Separate device-loss and overwrite recovery cases | ___ |
| I7 | H2/H3 safe response, unknown is not zero | ___ |
| I8 | Track decision, verified metrics, annotated corrections | ___ |

Score 0 = not demonstrated, 1 = guided or partial, 2 = independent and correct with explanation. Pending is not a score. All required independent tasks must reach 2 on fresh work; do not average away a gap. If an answer was seen, use a fresh equivalent with newly chosen inputs. Project acceptance requires its own twelve criteria and both vetoes; neither laboratory pass alone establishes that result.

### 9.3 Safety and evidence vetoes

| Veto | Clear only when | Current decision and evidence |
|---|---|---|
| Safety | All applicable safety rules followed; any violation stopped, documented and remediated | ___ |
| Evidence integrity | All claims correctly classified, source/units/boundary known, no invented observations; any violation corrected and reassessed | ___ |

A high throughput or correct calculation cannot override either veto. On a safe P route, lack of hardware measurements is explicitly not a veto. All learner scores, report paths and decisions remain blank until demonstrated.

## 10. Before starting the guided lab

In your own words, explain the difference between P and O; identify which file uses G and which uses I; derive the permitted payload bound; explain why the same application file pattern may not match a device's physical access pattern; and describe how you would respond to unknown health or missing permissions. Record your answers in the learning journal. Check that each of the five explanations can be made independently before commencing practical work. This orientation checkpoint does not replace the actual lab gates.

Return to the [module README](../README.md) for study order. Read the [guided laboratory](01-compare-storage-specifications-and-safe-io-observations-guided-lab.md) only after the prerequisite learning and safety review. Read the [independent laboratory](02-independent-practice-and-evidence.md) after the guided report and remediation. Keep your work bounded, traceable and safe. No claim of production-storage readiness, real-device benchmark quality, physical durability or professional certification follows from completion.
