# 06-Storage-Devices-and-Data-Persistence — Module README

**Version:** 1.0 — reviewed instructional baseline  
**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C02-Computer Hardware and Processor Architecture/`  
**Module:** `06-Storage-Devices-and-Data-Persistence/`  
**Audience:** Beginner with the prerequisite competencies listed below.  
**Use:** Read before Topic 01 and revisit before any laboratory or project. This is the module entry point, not a substitute for the lessons or final assessment.

## 1. Why this module matters

A program can calculate a value in CPU registers and keep it in RAM, but the value may disappear when power is removed. A storage system gives programs a way to retain data beyond the lifetime of their immediate working state. A hard disk drive (HDD) uses magnetic recording and mechanical positioning; a solid-state drive (SSD) commonly uses NAND flash and electronic control. The operating system and device controller mediate how a program's request becomes a storage operation. This means that a successful file read, a device command, a logical block address and a physical location are not interchangeable concepts.

Imagine a training application that reads a dataset, produces a checkpoint and later resumes from it. The dataset must fit, reads must serve the computation at a suitable rate, the checkpoint must be recoverable, and the workload must not consume more space or endurance than planned. A fast advertised drive alone cannot establish any of those outcomes. This module teaches you to explain the data path, do the arithmetic, identify the assumptions and defend a decision with evidence.

```text
CPU registers / working state <--> RAM (ordinary volatile working memory)
                                    |
                           operating system / buffers
                                    |
                           storage interface / controller
                                    |
                              persistent media
                                    |
                    independent recoverable copy (separate plan)
```

This is a conceptual layered view, not a universal physical wiring diagram. Data may be temporarily buffered at several layers. The independent copy is a separate recovery process, not an automatic consequence of writing the original file. Detailed CPU and memory mechanisms belong to the previous modules; filesystem and recovery implementation belong to later ones.

### 1.1 Learning objectives

By module exit, independently demonstrate the ability to:

- Draw and explain HDD mechanical access, NAND flash organization and the host-to-storage data path.
- Compute rotational latency, transfer duration, decimal/binary capacity, logical address ranges, interface ceilings and rated write budgets with units and assumptions.
- Explain the roles of the storage controller, flash translation layer (FTL), garbage collection, wear leveling and deallocation.
- Classify I/O patterns and calculate completed operations per second, byte throughput, latency and mean occupancy without mixing boundaries or claiming physical performance from file observations.
- Distinguish disk, partition, volume, filesystem and access path; describe buffering, write acknowledgement and durability under a stated failure model.
- Reason about RAID, recoverable backups, deployment choices, health indicators and capacity/endurance plans, including stress and reserve.
- Produce safe, reproducible evidence using either paper/sample data or a strictly bounded optional observation, identify errors, correct them and demonstrate a fresh independent calculation.

## 2. Curriculum structure and source-tree provenance

The supplied Module 06 learning roadmap is the authoritative instructional-design reference for this file. Its tree identifies the supplied `Computer_Fundamentals(1).md` index as its original authority. The target tree is reproduced without renaming, regrouping or adding curriculum files. The tree lists the intended deliverables; a listed filename does not establish that its content has already been developed. The learning sequence is different from the directory listing. This README is delivered first; the remaining links are planned destinations until their files exist.

```text
06-Storage-Devices-and-Data-Persistence/
├── 01-hdd-platters-seek-time-and-rotational-latency.md
├── 02-ssd-nand-flash-pages-blocks-and-endurance.md
├── 03-sata-nvme-and-pcie-storage-interfaces.md
├── 04-storage-blocks-sectors-and-logical-block-addresses.md
├── 05-ssd-controller-flash-translation-layer-and-trim.md
├── 06-sequential-versus-random-io.md
├── 07-iops-throughput-latency-and-queue-depth.md
├── 08-partitions-volumes-and-formatting-concepts.md
├── 09-storage-caches-write-buffers-and-durability.md
├── 10-raid-redundancy-versus-backups-awareness.md
├── 11-local-external-and-network-storage-overview.md
├── 12-storage-health-smart-and-safe-capacity-planning.md
├── Labs/
│   ├── 01-compare-storage-specifications-and-safe-io-observations-guided-lab.md
│   ├── 02-independent-practice-and-evidence.md
│   └── README.md
├── Projects/
│   ├── 01-compare-storage-specifications-and-safe-io-observations.md
│   ├── README.md
│   └── project-acceptance-criteria.md
├── README.md
├── learning-notes.md
├── module-review-and-mastery-check.md
└── practice-questions.md
```

## 3. Prerequisite and readiness gate

You do not need a storage administration background, a programming course, calculus, cloud access or an enterprise storage array. You do need the preceding foundations. Recall the following before beginning the relevant lesson.

| Earlier module | Required recall | Quick check |
|---|---|---|
| `00-Stage-0-Overview/` | Safety, source evaluation, evidence, 0–2 mastery | Explain why unknown commands and privileged changes are prohibited. |
| `01-Computer-Systems-and-Digital-Literacy/` | CPU, RAM, disk, controller, OS | Identify RAM vs disk from a specification. |
| `02-Number-Systems-and-Digital-Data-Representation/` | Bytes, bits, decimal/binary units, hexadecimal, integer arithmetic | Convert 4 KiB to 4096 B and 32768 bits. |
| `03-Digital-Logic-and-Computer-Building-Blocks/` | State, control signals, stored bits | Explain why temporary circuit state is not a backup. |
| `04-CPU-Organization-and-Instruction-Execution/` | Load/store, byte address, controller boundary, clock/time | Calculate the next 4-byte-aligned address after 0x1000. |
| `05-Memory-Architecture-and-Hierarchy/` | Volatility, cache, locality, latency vs bandwidth | Explain why a repeated read can be served without reading the storage medium. |

### 3.1 Entry diagnostic (attempt before reading the key)

Use paper or an ordinary calculator. Write units at each step; do not inspect a live machine to answer these hypothetical questions.

| ID | Question | Your answer / score |
|---|---|---|
| E01 | How many bytes are in 1 GB? | |
| E02 | How many bytes are in 1 GiB? | |
| E03 | Express 1 ms in seconds. | |
| E04 | How many bytes are in 8 groups of 512 B? | |
| E05 | Calculate 60 seconds divided by 7200 revolutions. | |
| E06 | What is 20% of 500 GB? | |
| E07 | Express 4 KiB in bytes and bits. | |
| E08 | Give the next 4-byte-aligned address after 0x1000. | |
| E09 | Draw CPU → RAM → storage. Identify where working data can be lost after power failure. | |
| E10 | Why might a repeated read not contact the storage medium? | |
| E11 | Explain why an unknown command, privilege escalation or a physical disk experiment is prohibited here. | |

**Review only after your own attempt.** E01: 1,000,000,000 B (10^9). E02: 1,073,741,824 B (2^30). E03: 0.001 s. E04: 4096 B. E05: 60/7200 = 1/120 s/rev = 0.008333… s/rev (8.333… ms/rev). E06: 0.20 × 500 = 100 GB. E07: 4 × 1024 = 4096 B; ×8 = 32,768 bits. E08: 0x1004; advance four bytes. E09: ordinary registers/RAM are volatile; buffered data not yet durable can be lost even if a write was acknowledged. E10: cache may satisfy it at a higher layer. E11: target and consequences may be unknown; the exercise does not justify risking data, privileges or hardware.

A score of 0 means not demonstrated/incorrect; 1 means partial or guided; 2 means correct independently with explanation. An unattempted item remains pending. Remediate any relevant core prerequisite below 2 before the dependent lesson. Use a fresh variant, not a memorized response: for instance, calculate 2 GiB in bytes, 3 ms in seconds, 16 × 512 B and 15% of 800 GB. Fresh checks: 2,147,483,648 B; 0.003 s; 8192 B; 120 GB. If you still cannot explain units, return to Module 02. If you cannot explain volatility or caching, return to Modules 01 and 05. Do not declare readiness on the basis of a copied answer.

## 4. Notation and essential distinctions

| Symbol | Meaning |
|---|---|
| b, B | bit, byte (8 bits) |
| kB, MB, GB, TB | decimal: 10³, 10⁶, 10⁹, 10¹² bytes |
| KiB, MiB, GiB, TiB | binary: 2¹⁰, 2²⁰, 2³⁰, 2⁴⁰ bytes |
| s, ms, µs | second, 10⁻³ second, 10⁻⁶ second |
| LBA | logical block address, starting at zero in our examples |
| S | logical block size in bytes; not necessarily request size |
| N | number of blocks or requests, as labeled |
| Q | mean number of outstanding requests at a specified boundary |
| R | completed requests per second (IOPS) |
| W | mean elapsed response time per request, seconds |
| T | elapsed interval, seconds |
| D | total bytes transferred at the stated observation boundary |

Keep the letter case: Gb/s is gigabits per second, GB/s is gigabytes per second, and GiB/s is gibibytes per second. In this module 1 B = 8 b. A decimal manufacturer capacity, a binary conversion of that capacity and filesystem space available to a particular workload are three different quantities. An example may stipulate no metadata/reservations; a real volume need not satisfy that assumption.

| Distinction | Reason to care |
|---|---|
| Address vs contents | An LBA identifies an addressable unit, not the value stored there or its physical location. |
| Logical sector vs physical sector vs I/O size | The address increment, reported device granularity and application request can differ. |
| Interface vs protocol vs form factor | A connector or shape cannot establish compatible command transport or throughput. |
| Capacity vs endurance | Stored bytes at a time are not accumulated lifetime host writes. |
| Latency vs throughput vs IOPS | Per-request duration, bytes per time and completed requests per time answer different questions. |
| Specified vs achieved rate | A link ceiling or vendor rating under particular conditions does not establish observed workload performance. |
| Persistence vs durability | Retention without ordinary power differs from survival of specified failures. |
| Redundancy vs backup | A mirrored current state may repeat deletion; independent recoverable versions address historical loss. |
| Health vs guarantee | Normal indicators cannot promise future reliability; missing indicators are unknown. |

## 5. Recommended learning sequence

Read this README once, initialize [learning-notes.md](learning-notes.md), then read the [Labs orientation](Labs/README.md) and the [project acceptance criteria](Projects/project-acceptance-criteria.md) to understand evidence and boundaries before practical work. Study the numbered lessons in order. Attempt each relevant formative question after its lesson; complete the remaining practice and corrections before beginning the guided lab. Guided practice precedes independent practice. Read the Projects orientation before the assessed project. Review and mastery come last.

| Block | Files | Core learning | Suggested hours (planning estimate) | Exit evidence |
|---|---|---|---:|---|
| A | 01–02 | Media and endurance | 3–5 | Two mechanism diagrams and rated-budget calculation |
| B | 03–05 | Interfaces, addressing, FTL | 4–6 | Compatibility table, LBA boundary and mapping trace |
| C | 06–07 | Workload and performance | 3–5 | Equal-size trace and metrics worksheet |
| D | 08–09 | Organization and durability | 3–4 | Layer diagram and failure timeline |
| E | 10–12 | Protection, deployment, health | 4–6 | RAID and recovery reasoning, capacity plan |
| F | Labs and Projects | Guided → independent → assessed | 5–8 | Reproducible report and separate fixtures |
| G | Practice, review | Fresh assessment and correction | 3–5 | All core rows 2; safety/evidence vetoes clear |

**Total planning estimate: 25–39 hours.** The durations are authored planning estimates, not mandatory time limits. Pause and remediate when a prerequisite or core gate is not demonstrated; do not rush hardware work to meet a schedule.

```text
00–05 prerequisites
  |-- 01 HDD --+--> 03 interfaces --> 04 LBA --> 05 FTL
  |-- 02 NAND -+                                  |
                                                  v
                                      06 patterns --> 07 metrics
                                                  |
                                      08 organization --> 09 durability
                                                  |
                                      10 RAID/backups --> 11 deployment --> 12 health/capacity
                                                  |
                                       guided lab -> independent -> project -> review
```

Core = independently explain and solve a fresh problem. Awareness = explain the purpose, assumptions and limitations without implementing the underlying technology. Deferred = return in the named later module. Work in the sequence predict → explain → calculate → compare → record → correct → retest.

### 5.1 Theory navigation — twelve lessons

| Order | Instructional file | Focus | Evidence of learning |
|---:|---|---|---|
| 01 | [01-hdd-platters-seek-time-and-rotational-latency.md](01-hdd-platters-seek-time-and-rotational-latency.md) | HDD media and access latency | Draw platter, spindle, actuator, head and controller; calculate rotation and distinguish seek, rotational delay and transfer. |
| 02 | [02-ssd-nand-flash-pages-blocks-and-endurance.md](02-ssd-nand-flash-pages-blocks-and-endurance.md) | NAND SSD and endurance | Explain cells/pages/erase blocks, out-of-place writes and rated TBW/DWPD; calculate a budget, not a lifespan. |
| 03 | [03-sata-nvme-and-pcie-storage-interfaces.md](03-sata-nvme-and-pcie-storage-interfaces.md) | Storage communication | Distinguish SATA, PCIe, NVMe and M.2; calculate coding-adjusted link ceilings and identify compatibility unknowns. |
| 04 | [04-storage-blocks-sectors-and-logical-block-addresses.md](04-storage-blocks-sectors-and-logical-block-addresses.md) | Addressable blocks | Calculate capacity, zero-based LBA ranges, inclusive endpoints, and alignment; reject invalid ranges. |
| 05 | [05-ssd-controller-flash-translation-layer-and-trim.md](05-ssd-controller-flash-translation-layer-and-trim.md) | Flash management | Trace logical-to-physical mapping, invalidation, reclamation and write amplification; distinguish deallocation from sanitization. |
| 06 | [06-sequential-versus-random-io.md](06-sequential-versus-random-io.md) | Access order | Plot equal-size request traces and distinguish forward, reverse, scattered and hot patterns at the named layer. |
| 07 | [07-iops-throughput-latency-and-queue-depth.md](07-iops-throughput-latency-and-queue-depth.md) | Performance metrics | Calculate completed IOPS, byte throughput, latency and mean occupancy only under justified assumptions. |
| 08 | [08-partitions-volumes-and-formatting-concepts.md](08-partitions-volumes-and-formatting-concepts.md) | Storage organization | Identify disk, partition, volume, filesystem and access path; distinguish unallocated and available capacity. |
| 09 | [09-storage-caches-write-buffers-and-durability.md](09-storage-caches-write-buffers-and-durability.md) | Write durability | Trace buffers, acknowledgements, synchronization and failure boundaries without performing crash experiments. |
| 10 | [10-raid-redundancy-versus-backups-awareness.md](10-raid-redundancy-versus-backups-awareness.md) | Redundancy and recovery | Calculate ideal RAID capacities; distinguish conditional member-failure tolerance from independent recoverable backups. |
| 11 | [11-local-external-and-network-storage-overview.md](11-local-external-and-network-storage-overview.md) | Storage deployment | Compare local, external, network file/block and object storage; calculate ideal transfer ceilings. |
| 12 | [12-storage-health-smart-and-safe-capacity-planning.md](12-storage-health-smart-and-safe-capacity-planning.md) | Health and planning | Interpret health with vendor context; calculate growth, peak usage, reserve and endurance plans; recognize stop signals. |

### 5.2 Supporting files and practical order

| Order / use | File | Purpose |
|---|---|---|
| Entry | [README.md](README.md) | Orientation, scope, readiness, safety and completion rules. |
| Entry and continuous | [learning-notes.md](learning-notes.md) | Own-language explanations, formulas, independent attempts, corrections and evidence. |
| Before practical work | [Labs/README.md](Labs/README.md) | Route selection and laboratory evidence rules. |
| Before project design | [Projects/project-acceptance-criteria.md](Projects/project-acceptance-criteria.md) | Read the 12 criteria and two vetoes before building a report. |
| After corresponding lessons | [practice-questions.md](practice-questions.md) | Formative practice, independent correction and fresh retries. |
| Guided | [Guided laboratory](Labs/01-compare-storage-specifications-and-safe-io-observations-guided-lab.md) | Guided specification comparison, case G, health cases and safe observation or paper analysis. |
| Independent | [Independent laboratory](Labs/02-independent-practice-and-evidence.md) | Case I, transfer of reasoning, new calculations and corrected evidence. |
| Before assessed project | [Projects/README.md](Projects/README.md) | Project orientation, charter, deliverables and acceptance pathway. |
| Assessed project | [Storage comparison and safe I/O project](Projects/01-compare-storage-specifications-and-safe-io-observations.md) | Case J, source-backed recommendation, failure reasoning and reproducibility. |
| Exit | [module-review-and-mastery-check.md](module-review-and-mastery-check.md) | Fresh 20-question knowledge assessment, case K, competency tracker and exit decision. |

Development schedule (not learner progress): README → learning notes → Labs README → project acceptance criteria → Topics 01–12 → practice questions → guided lab → independent lab → Projects README → assessed project → module review. The early acceptance document sets expectations; it is not a premature project attempt. All files remain at their exact tree paths. The Stage 0 progress tracker is maintained in its existing location, not added to this module's tree.

## 6. Mandatory storage, data and system safety contract

Read these rules before any activity and again before optional observation. They apply even if the operation looks simple. Paper analysis is a complete and valid learning route. The following contract is reproduced from the roadmap without relaxing its requirements.

1. Read only approved metadata. Never target a raw block device, physical disk path, recovery partition, system folder, another person's files, removable device during active use, network share or production service. No elevated privileges, partition creation/deletion, formatting, TRIM/secure erase, RAID change, firmware, controller/cache or BIOS changes. No stress tests, cache dropping, direct I/O, disk repair, SMART self-tests or arbitrary file deletion. No physical opening or cable removal.
2. Use a personal, authorized local non-synced folder on a healthy device with known capacity and current backups of important data. If unsure, choose paper route. Confirm target volume/path and permissions first. Refuse to initialize/repair any device if prompted. No sensitive content in a test file; no sharing serial numbers, machine names, user paths or confidential logs. If a machine reports health concerns, stop and seek authorized help; do not run I/O to diagnose a failing disk.
3. Optional script below creates a new uniquely named temporary directory inside an explicitly chosen existing folder. Only a 16 MiB disposable regular file is created; no raw-device write or overwrite; three sequential and three permuted reads at most, 4 KiB each, total payload reads ≤96 MiB/run. Maximum one run each for guided, independent and project, on separate sessions if desired; total logical payload writes ≤48 MiB across those three runs, not a bound on physical flash writes or filesystem metadata. No reruns for better numbers. Preflight minimum available 2 GiB and at least 10% free after accounting for test size, whichever is stricter. These are conservative authored lab gates, not vendor thresholds. Never run if quotas/reservations or storage health are unclear. Choose P if time is constrained.
4. Script checks a 20-second cooperative elapsed budget between operations and before each write chunk or seek/read iteration. A blocked operating-system call can exceed this; not a hard wall-clock timeout. Stop immediately on error, heat/noise warning, unexpected system activity or slowdown; use Ctrl+C in the running terminal if responsive, do not force power-off. If still blocked, seek assistance, no repeated attempts. File is cleaned up by the temporary-directory context during normal completion or ordinary exception/interrupt; a crash may leave it. If cleanup fails, report the exact temporary folder locally and remove only the confirmed disposable file and empty directory using normal OS file manager after verifying identity. Never recursive-delete an uncertain path or unrelated data.
5. Observe without manipulation: leave page cache intact, keep background work as-is except voluntarily close your own unnecessary apps normally, never stop services. A file-level read count is not a physical device IOPS counter. Repeated reads of 16 MiB may be served entirely from RAM; no cold-cache or drive-speed claims. No durability test, power-cut test or physical workload inference. Treat script timing as local application observations with caveats, not a comparative hardware benchmark.
6. Evidence honesty is a separate veto: label manufacturer specs, synthetic fixture, derived expected result and actual observation separately. An inaccessible utility field is `not exposed`, not invented; no screenshots of data not obtained. Never copy expected answers into observed columns. A paper trace is a legitimate educational route, not a simulation execution claim.

Any violation of items 1–6 stops the activity and invalidates its mastery score until remediation. The project never requires a particular measured rate, hardware upgrade or purchase.

### 6.1 Select your route before touching a system

| Condition | Decision |
|---|---|
| No suitable authorized local folder, no supported interpreter, unclear device health/permissions/quotas, uncertain backups, insufficient free space, memory pressure or unfamiliar command | Choose P — paper/sample-data route. |
| Warning, critical health indicator, repeated I/O errors, heat/noise, abnormal slowdown or other stop signal | Stop optional work; record the category; prioritize authorized data protection and expert assistance. Use P. |
| All preflight requirements confirmed, voluntary observation desired | O — optional bounded application-file observation, using only the supplied recipe in its designated lab/project. |

```text
Read safety contract -> can confirm ALL admission conditions?
                           | no / uncertain -> P (complete supplied case)
                           | yes -> choose P or optional O
                                        | O error / stop -> record -> P
                           P or completed O -> independent reasoning + evidence
```

P is not a failed lab, a lower score or a substitute for thinking. It uses documented manufacturer values, supplied cases and independently derived calculations without contacting a storage device for testing. O adds local application-level observations only; it never replaces the required synthetic exercises. A paper report explicitly marks actual measurements unavailable/not attempted. No additional observation is needed for the final assessment.

### 6.2 Resource limits at a glance (optional O only)

| Property | Limit or admission requirement |
|---|---|
| Target | Existing authorized, healthy, backed-up, local non-synced folder; no raw device or network target. |
| Interpreter | Pre-existing supported Python 3.11+ with standard library; no required installation. |
| Payload per file | 16 MiB = 16,777,216 B; unique temporary regular file. |
| Request size and count | 4096 B, 4096 completed reads per complete traversal. |
| Traversals per run | Three forward and three permuted; six total. |
| Logical payload | At most 16 MiB written and 96 MiB read per run. |
| Runs | At most one per guided, independent and project activity; no reruns for better numbers. |
| Total logical payload writes | At most 48 MiB across three optional runs (not physical NAND writes or metadata). |
| Remaining free space | After accounting for the test file: at least 2 GiB AND at least 10% of filesystem total; use the stricter requirement. |
| Time budget | 20 seconds cooperative elapsed checks; an OS call can block longer. Not a hard timeout. |
| Cleanup | Ordinary temporary-directory cleanup; on failure stop and verify identity before removing only confirmed disposable artifacts. |

Example admission arithmetic (synthetic, binary units): a volume reports 40 GiB total and 4 GiB available. The stricter reserve is 4 GiB (10% of 40, rather than 2 GiB). Writing 16 MiB leaves 4 − 16/1024 = 3.984375 GiB, below 4 GiB: select P. With 5 GiB available the arithmetic gives 4.984375 GiB, which meets this space check only; all other gates still need to be satisfied. Do not delete files to make the test fit. These margins are conservative teaching choices, not universal health or performance thresholds.

## 7. Tools, observations and evidence boundaries

For P use this module, paper or a local calculator/spreadsheet. A browser may help retrieve manufacturer documents if permitted; supplied specification excerpts are acceptable. No purchase, programming, installation or specialized hardware is necessary. If using O, first follow the complete preflight in the lab; never improvise a workload. Reading this README does not authorize running a command.

| Platform | Permitted inspection route (only if authorized and safe) | Limitations |
|---|---|---|
| Windows | Settings storage view; optional documented Storage PowerShell inspection of reported physical disk and volume objects. | Provider and permission dependent; virtual media and missing fields possible. Do not elevate. |
| Linux | Documented `lsblk` inventory and `df` filesystem space query exactly as specified in the lab. | Reported media/transport hints and filesystem space, not physical performance or SMART. |
| macOS | Disk Utility: View → Show All Devices, inspect existing device/volume information; Finder Get Info for a chosen local volume. | APFS shared space and incomplete device information; do not run First Aid, erase or initialize. |
| Restricted or unknown | Supplied manufacturer and synthetic records. | Label as M/S, not personal hardware observations. |

The device comparison uses three capacity-specific manufacturer rows (M-H, M-S, M-N), not three devices you must own. The detailed model, rating conditions, unit values, source details and unknowns belong in the practical files. Do not assume a family-level figure applies to every capacity. The supplied G, I, J and K address fixtures are separate from the planning-volume sizes in those cases; they are not a real device's topology.

| Fixture | Purpose |
|---|---|
| G | Guided synthetic addressing, patterns, metrics and capacity plan. |
| I | Independent synthetic variant and fresh reasoning. |
| J | Assessed project: scan, lookup and hot traces, capacity/endurance and storage decision. |
| K | Fresh module-exit practical assessment; no additional I/O required. |
| H1/H2/H3 | Hypothetical normal indicators, warning and unavailable health; no actual hardware claim. |

### 7.1 Evidence labels — apply to every result

| Label | Meaning | Example |
|---|---|---|
| M | Manufacturer-reported | Exact capacity row and workload conditions from a datasheet, not measured. |
| S | Synthetic input | Hypothetical count, capacity, latency or offset sequence supplied for practice. |
| D | Derived expected result | A calculation or prediction from explicit inputs and assumptions. |
| O | Actual permitted observation | A recorded result from an actual authorized run, with date, boundary and method. |
| U | Unavailable/unverified | A property not exposed or a source value not verified; never assume zero. |

The letter O denotes both the optional route and actual observations; label the route separately from each evidence row. A paper route may have M, S, D and U records, but no invented O record. Log the exact model/capacity, source document/revision, row/footnote, access date and units when interpreting specifications. Keep observed columns blank until execution. Redact serials, personal paths, hostnames, private logs and other sensitive identifiers. If a source disagrees, retain both with their conditions rather than averaging.

Illustration: synthetic 2000 completed 4 KiB requests per second transfer 2000 × 4096 = 8,192,000 B/s = 8.192 MB/s = 7.8125 MiB/s. This is D from S, not a drive observation. In a serial file exercise repeated reads may be cache-eligible. A timed application read call is not the same boundary as device service latency; throughput derived from whole traversal cannot be combined with a mismatched latency measurement to infer device queue depth. No stable tail estimates or causal rankings from a small optional run.

## 8. Expected outputs and engineering workflow

| Stage | Required evidence and outcome |
|---|---|
| Readiness | Independent prerequisite attempts and corrected weak areas. |
| Twelve theory lessons | Own diagrams or explanations, relevant calculations, assumptions, independent topic gates at 2. |
| Learning notes | All 12 dated entries, own-language explanation and at least one independent calculation/reasoning item per topic; preserve corrections. |
| Formative practice | Topic exercises attempted before key; errors corrected with fresh variants. |
| Guided lab | All nine required deliverable groups: safety sheet; diagrams; source comparison/calculations; G address worksheet; traces/predictions; metrics; partition/health/capacity/recovery explanation; P or O record; discrepancies and cleanup. |
| Independent lab | Eight tasks at 2, standalone I worksheet, safety and recovery response, trace and calculations, evidence labels, corrections, optional redacted output if performed. |
| Assessed project | J report: charter, diagrams, exact three source rows, address worksheet, patterns/metrics, P or O record, capacity/endurance, durability/recovery, decision memo, evidence and correction register. |
| Final review | 20 knowledge prompts, fresh K practical, complete competency tracker, review date and honest reviewer identity/role. |

For each topic: read the objective, recall prerequisites, predict on paper, explain mechanism with labeled diagram, calculate with unit cancellation, independently cross-check, then review the supplied answer. If wrong, name the type of error (unit, layer, assumption, boundary, arithmetic or unsupported claim), preserve your first attempt and redo a fresh variant. Revisit notes after 1–3 days and before capstone. For practical work define scope/decision criteria before looking at optional timings; compare like with like and keep source, synthetic, derived and observation records distinct. Reproduce at least one fresh calculation and trace; self/mentor review must be recorded accurately, not invented.

Example entry template (blank; fill yourself in the learning-notes file):

| Date | File | Goal / own explanation | Formula, assumptions and units | First attempt | Correction / fresh result | Evidence type / location | Score / revisit |
|---|---|---|---|---|---|---|---|
| | | | | | | | |

## 9. Mastery and completion rules

The module's assessment uses non-compensatory competency gates. A high aggregate score, attractive report or fast measurement cannot replace a missing core competency or a safety/evidence requirement. All gates are initially pending; this document does not assert learner progress.

| Score | Meaning |
|---|---|
| 0 | Incorrect or not independently demonstrated. |
| 1 | Correct only with guidance, or partial reasoning/evidence. |
| 2 | Independently correct, with explanation and required evidence. |
| Pending | Not yet attempted/assessed or evidence missing. |

| Gate | Required outcome |
|---|---|
| Entry | Relevant prerequisite core items at 2; understand safety and route selection. |
| Theory and formative practice | All applicable core topic gates at 2 after fresh remediation. |
| Guided laboratory | All nine deliverable groups complete, critical checks correct and vetoes clear. |
| Independent laboratory | All eight tasks independently at 2; guided results alone do not qualify. |
| Assessed project | AC01–AC12 individually at 2 (24/24); both vetoes clear. |
| Final knowledge | All 20 original questions independently correct after remediation; no partial aggregate exemption. |
| Fresh practical | All K outcomes correct, independently reasoned; no new I/O needed. |
| Module exit | Every core competency at 2, project and final assessments complete, both vetoes clear; review date and evidence recorded. |

**Safety veto:** destructive or privileged operation, unauthorized target, skipped admission, intentional payload-limit violation or disregarding stop signals invalidates the relevant activity. Stop, report honestly, and remediate with paper-only boundary reasoning. A safe stop followed by complete P is not itself a veto.

**Evidence veto:** fabricated measurements, copied expectations labeled as observations, invented specifications, unlabeled synthetic data, private data leak or unsupported claims of testing invalidate acceptance. Correct with a new honest report and independent reassessment. Do not average away either veto.

Project acceptance is a separate evaluation, not automatic module exit. Completion of the instructional files is not evidence of learner mastery. This module does not award professional certification or guarantee production readiness. Advance only after verified completion and explicit instruction.

### 9.1 Orientation checkpoint (before Topic 01; repeat before lab)

| Check | Demonstrate independently | Score / evidence |
|---|---|---|
| O1 | Identify the module's hierarchy, entry gate and exit gate. | |
| O2 | Locate the first theory lesson, learning notes, Labs README and project acceptance criteria. | |
| O3 | Explain why P is equally valid and choose the correct route for unknown health or inadequate space. | |
| O4 | State payload, run and cooperative time limits for O; distinguish application observation from a physical benchmark. | |
| O5 | Explain the five evidence labels and why a supplied answer is never observed evidence. | |

After answering, compare with Sections 2–9. All five should reach 2 before related work; both vetoes must be clear. If unsure about safety choose P rather than trying to resolve uncertainty through invasive testing. This checkpoint is an orientation aid; it does not replace the original topic, project or exit assessments.

## 10. Technical scope and later ownership

This module covers foundational mechanisms and reasoning, not production storage administration. No physical disk opening, firmware modification, raw block access, filesystem repair, formatting, RAID configuration, enterprise arrays, advanced programming, destructive benchmarks or forced power-loss experiments. Study conceptual failure timelines and paper models instead. Detailed flash circuit design, SSD firmware, filesystem implementation, transaction algorithms, advanced SMART diagnosis and controlled hardware performance benchmarking are deferred.

| Later module | What transfers from here | Deferred technical ownership |
|---|---|---|
| 07 — Motherboard, buses, devices and system boot | Host link, controller, SATA/PCIe and compatibility | Bus signaling, device discovery, DMA, interrupts and boot. |
| 08–09 — Operating systems and memory management | I/O waits, buffers, cache and volatile state | Syscalls, scheduling, virtual memory and paging. |
| 10 — Filesystems, files and data formats | Logical blocks, partitions, volumes and durability boundaries | Allocation, metadata, journaling, file formats. |
| 11–12 — Terminal and runtime foundations | Target identity, safe inventory and program buffering | Command fluency, permissions, runtime file APIs. |
| 13–15 — Networking, security and cloud foundations | Network storage, recovery domains and logical allocation | Protocol internals, access control, backup audits, virtual/cloud storage. |
| 16 — GPU and AI accelerator architecture | Dataset staging, storage-to-compute rate limits | Host/device data transfer and GPU memory; storage is not VRAM. |
| 17–19 — Performance, workstation and capstone | Metrics, bottlenecks, capacity and safe evidence | Controlled profiling, setup and integrated troubleshooting. |
| Linux Fundamentals discipline | Read-only inventory, distinctions and operational caution | Authorized filesystem administration and storage troubleshooting at the later scope. |

For software/backend engineering, this helps reason about persistent state and data loss. For data engineering, understand bulk scans, indexed lookups and staging capacity. For DevOps/SRE/platform engineering, identify space pressure, storage dependencies and recovery risk. For ML, MLOps and AI infrastructure, distinguish compute speed from dataset/checkpoint movement, choose active vs archive tiers and plan write budgets. These are foundations for later design, not claims that this module teaches distributed storage or production AI infrastructure end to end.

## 11. Before starting

- Read the safety contract, solve the diagnostic and locate the learning-notes file.
- Mark every readiness item as pending until you demonstrate it; remediate weak prerequisites.
- Select P by default if any observation condition is uncertain. Do not execute a lab or purchase hardware now.
- Revisit this README before practical activities and use the acceptance file and final review to assess mastery.

Next learning resource: [learning-notes.md](learning-notes.md). Once the orientation and supporting governance files are available, begin [Topic 01 — HDD platters, seek time and rotational latency](01-hdd-platters-seek-time-and-rotational-latency.md). The next module after verified exit is `07-Motherboard-Buses-Devices-and-System-Boot/`, only on explicit instruction.
