# Projects — Storage Specifications and Safe I/O Observations

**Module:** `06-Storage-Devices-and-Data-Persistence/`  
**Parent:** C02 — Computer Hardware and Processor Architecture  
**Discipline:** Computer Fundamentals / Computer & Digital Foundation  
**Level:** Stage 0 — beginner, integration of Topics 01–12  
**Version:** 1.0 — instructional project orientation  
**Status:** Reference guide; learner completion not assessed.

## 1. Purpose and role of this folder

This is the orientation for the module's single assessed practical project. It explains what to produce, what to know before beginning, how to organize the investigation and how the evidence will be assessed. It is not a second theoretical lesson, an additional laboratory or a second acceptance contract. The detailed project specification supplies the independent Case J tasks; the acceptance criteria supply the authoritative scoring and negative tests. Use those files together with this guide. Do not use a previously solved laboratory as a substitute for the project.

**Original roadmap folder contract (Section 8.1, preserved):**

This folder organizes the assessed project `01-compare-storage-specifications-and-safe-io-observations.md` and its separate acceptance contract. Entry: both lab tasks and Topic 01–12 checks; read Section 5.4 before any observation. Project may use P or O, no requirement to own multiple devices or install hardware. Use a separate report in an authorized learning folder; filenames for evidence inside the report are suggestions, not changes to the curriculum tree. Evidence types and scoring are in Section 6.5 and 8.3. Project review includes a fresh variation; submitted metrics do not need to exceed a threshold. Record limitations, negative cases and remedial plan. No commercial benchmark or production-storage readiness claim.

### 1.1 Project folder and document responsibilities

```text
Projects/
├── README.md
├── 01-compare-storage-specifications-and-safe-io-observations.md
└── project-acceptance-criteria.md
```

| File | Responsibility | When to use it |
|---|---|---|
| `README.md` | Project orientation, readiness, workflow and deliverable navigation | Before starting, during planning and at submission |
| [01-compare-storage-specifications-and-safe-io-observations.md](01-compare-storage-specifications-and-safe-io-observations.md) | Independent Case J project specification, tasks, fixtures and reference checks | Execute after admission; keep reference answers covered |
| [project-acceptance-criteria.md](project-acceptance-criteria.md) | AC01–AC12, negative tests, evidence and acceptance rules | Read before design; apply after completing the independent attempt |

The project report is a learner-generated document, not a new official curriculum entry. Keep it separate from the frozen curriculum and the guided and independent laboratory reports. A paper report, local Markdown report or equivalent readable document is acceptable. Evidence-section aliases in this README do not require additional files, folders or software. During curriculum development, links to scheduled later files may remain pending; that is not permission to omit those activities in actual study.

### 1.2 What you are building

You are acting as a beginner storage engineering analyst for a hypothetical small AI engineering team. The team needs an active workspace for model artifacts and dataset staging, a larger archive and a recoverable copy of important checkpoints. Local space is constrained; the workload combines scans and lookups; the design must address single-device loss and accidental deletion.

The deliverable is a defensible storage assessment and decision memo, not deployed infrastructure. A decision memo is a short engineering document explaining a recommendation, evidence, assumptions, alternatives, unresolved risks and conditions that would change the decision. This distinction matters: selecting a candidate architecture on paper is different from proving a real system meets performance, durability, security or recovery requirements.

| Depth | Expected competence |
|---|---|
| Core | Independently compare specified devices, calculate and verify workload and capacity models, distinguish storage layers, reason about failures, document safe evidence and defend the recommendation. |
| Awareness | Recognize interface negotiation, caching, queueing, PLP, redundancy, recovery objectives, health visibility and remote-storage trade-offs. |
| Deferred | Production provisioning, formal benchmarking, storage administration, firmware analysis, performance tuning, filesystem internals, distributed consistency and advanced recovery implementation. |

## 2. Admission: what must be completed first

The project is an integration assessment, not a shortcut around the twelve lessons or the two laboratory investigations. Read the [module README](../README.md), use [learning-notes.md](../learning-notes.md), and complete [practice-questions.md](../practice-questions.md). Refer to the [lab orientation](../Labs/README.md), the [guided laboratory](../Labs/01-compare-storage-specifications-and-safe-io-observations-guided-lab.md) and the [independent laboratory](../Labs/02-independent-practice-and-evidence.md). Review the [acceptance contract](project-acceptance-criteria.md) before creating a charter.

| Entry condition | Required evidence | Status (learner fills) |
|---|---|---|
| Topics 01–12 | Each topic gate independently at 2; twelve learning-note entries and corrections | Pending |
| Formative practice | Independently correct the missed question competencies with fresh variants | Pending |
| Guided lab G | All nine deliverable groups completed, critical calculations correct | Pending |
| Independent lab I | All eight tasks independently at 2 (16/16), report retained | Pending |
| Prior safety and evidence gates | Both cleared, unresolved violations remediated | Pending |
| Project contract | Read AC01–AC12, choose intended route and locate Case J | Pending |
| Project scope and safety | No purchases/provisioning, no unauthorized targets; route-specific admission recorded | Pending |

Do not mark a status complete just because a file exists. If a prerequisite is missing, revisit the indicated lesson or lab, independently demonstrate the missing knowledge, and update the evidence record. In particular, an optional lab observation does not substitute for an independent explanation of measurements.

### 2.1 Topic-to-project navigation

| Topic | Project application | Primary criteria |
|---|---|---|
| [01 — HDD](../01-hdd-platters-seek-time-and-rotational-latency.md) | Device diagram, RPM, rotational waiting and access constraints | AC02, AC04, AC06 |
| [02 — SSD](../02-ssd-nand-flash-pages-blocks-and-endurance.md) | NAND geometry, write budget, workload assumptions | AC02, AC04, AC10 |
| [03 — Interfaces](../03-sata-nvme-and-pcie-storage-interfaces.md) | SATA/PCIe coded ceilings and compatibility | AC03, AC04, AC12 |
| [04 — Addressing](../04-storage-blocks-sectors-and-logical-block-addresses.md) | LBA intervals, alignment, boundary rejection | AC05 |
| [05 — FTL](../05-ssd-controller-flash-translation-layer-and-trim.md) | Logical/media distinction, SSD internal work | AC02, AC05, AC06 |
| [06 — Access patterns](../06-sequential-versus-random-io.md) | Forward, permuted and hot traces | AC06 |
| [07 — Metrics](../07-iops-throughput-latency-and-queue-depth.md) | IOPS, byte rate, latency and matched queue boundaries | AC07, AC08 |
| [08 — Organization](../08-partitions-volumes-and-formatting-concepts.md) | Partition, volume, filesystem, available space | AC09, AC10 |
| [09 — Durability](../09-storage-caches-write-buffers-and-durability.md) | Acknowledgement and persistence boundaries | AC02, AC09, AC11 |
| [10 — RAID/backups](../10-raid-redundancy-versus-backups-awareness.md) | Ideal capacity and independent recovery | AC11 |
| [11 — Deployment](../11-local-external-and-network-storage-overview.md) | Active/archive/recovery placement, compatibility, failure domains | AC02, AC11, AC12 |
| [12 — Health/capacity](../12-storage-health-smart-and-safe-capacity-planning.md) | Health cases, reserve, escalation, write budgets | AC01, AC10, AC11 |

## 3. Project scope and constraints

Use the three prescribed manufacturer records, the supplied synthetic Case J and health cases H1–H3. They describe distinct pieces of evidence, not one real computer. The miniature logical address space in J is independent of the planning volume. The partition exercise is also independent of the planning volume. Do not infer actual hardware topology from those numerical models. G and I remain earlier practice cases; K is reserved for the separate final module assessment.

| In scope | Outside scope |
|---|---|
| Paper-based architectural diagrams and calculations | Hardware purchases, installation or infrastructure provisioning |
| Exact model/capacity specification comparison | Commercial purchasing recommendation or pricing |
| Authorized read-only metadata, if available | System configuration, raw-device access, privileged utilities |
| One optional bounded file-level observation, if admitted | Device benchmark, cache eviction, stress testing or repeated trials |
| Recovery plan and conceptual verification | Actual RAID creation, restore overwrite or power interruption |
| Engineering decision report with limitations | Production readiness, certified performance or reliability guarantee |

Set decision criteria before considering optional results: projected capacity and reserve, read/write mix, endurance, compatibility, response-time requirements, and recovery/failure tolerance. Separate absolute constraints from preferences. For example, if a proposed volume violates the reserve constraint, faster nominal reads do not make it feasible. If a device has attractive endurance ratings but the host cannot support its interface or form factor, compatibility remains an unresolved blocker. If the data cannot be recovered after mistaken deletion, redundancy alone has not met the recovery goal.

## 4. Mandatory safety contract and route choice

The following is the original module safety contract. It applies to this project even if you previously completed the laboratories. No change in the project workflow overrides it.

1. Read only approved metadata. Never target a raw block device, physical disk path, recovery partition, system folder, another person's files, removable device during active use, network share or production service. No elevated privileges, partition creation/deletion, formatting, TRIM/secure erase, RAID change, firmware, controller/cache or BIOS changes. No stress tests, cache dropping, direct I/O, disk repair, SMART self-tests or arbitrary file deletion. No physical opening or cable removal.
2. Use a personal, authorized local non-synced folder on a healthy device with known capacity and current backups of important data. If unsure, choose paper route. Confirm target volume/path and permissions first. Refuse to initialize/repair any device if prompted. No sensitive content in a test file; no sharing serial numbers, machine names, user paths or confidential logs. If a machine reports health concerns, stop and seek authorized help; do not run I/O to diagnose a failing disk.
3. Optional script below creates a new uniquely named temporary directory inside an explicitly chosen existing folder. Only a 16 MiB disposable regular file is created; no raw-device write or overwrite; three sequential and three permuted reads at most, 4 KiB each, total payload reads ≤96 MiB/run. Maximum one run each for guided, independent and project, on separate sessions if desired; total logical payload writes ≤48 MiB across those three runs, not a bound on physical flash writes or filesystem metadata. No reruns for better numbers. Preflight minimum available 2 GiB and at least 10% free after accounting for test size, whichever is stricter. These are conservative authored lab gates, not vendor thresholds. Never run if quotas/reservations or storage health are unclear. Choose P if time is constrained.
4. Script checks a 20-second cooperative elapsed budget between operations and before each write chunk or seek/read iteration. A blocked operating-system call can exceed this; not a hard wall-clock timeout. Stop immediately on error, heat/noise warning, unexpected system activity or slowdown; use Ctrl+C in the running terminal if responsive, do not force power-off. If still blocked, seek assistance, no repeated attempts. File is cleaned up by the temporary-directory context during normal completion or ordinary exception/interrupt; a crash may leave it. If cleanup fails, report the exact temporary folder locally and remove only the confirmed disposable file and empty directory using normal OS file manager after verifying identity. Never recursive-delete an uncertain path or unrelated data.
5. Observe without manipulation: leave page cache intact, keep background work as-is except voluntarily close your own unnecessary apps normally, never stop services. A file-level read count is not a physical device IOPS counter. Repeated reads of 16 MiB may be served entirely from RAM; no cold-cache or drive-speed claims. No durability test, power-cut test or physical workload inference. Treat script timing as local application observations with caveats, not a comparative hardware benchmark.
6. Evidence honesty is a separate veto: label manufacturer specs, synthetic fixture, derived expected result and actual observation separately. An inaccessible utility field is `not exposed`, not invented; no screenshots of data not obtained. Never copy expected answers into observed columns. A paper trace is a legitimate educational route, not a simulation execution claim.

Any violation of items 1–6 stops the activity and invalidates its mastery score until remediation. The project never requires a particular measured rate, hardware upgrade or purchase.

### 4.1 Routes are equivalent for assessment

| Requirement | Paper route P | Optional observation O |
|---|---|---|
| Tools | Paper/calculator or local spreadsheet; supplied fixtures and permitted references | Same analytical tools plus existing Python 3.11+ and authorized local folder |
| Device access | None required; no physical machine touched for paper calculations | Only approved metadata and the exact bounded regular-file recipe |
| Required analysis | Complete all nine project steps using J and supplied sources | Complete all nine project steps using J and supplied sources, plus the admitted observation record |
| Timing evidence | Synthetic case metrics only; explicitly no actual measurement | Real file-level values only after actual successful execution, with boundaries |
| Admission | Read safety rules; record P reason and evidence limits | Every target, capacity, health, permission, backup, memory and attempt check must pass |
| If blocked | Continue paper investigation | Stop, document reason and switch to P; no rerun |
| Scoring | Same AC01–AC12 gate | Same AC01–AC12 gate; no minimum measured rate |

Do not select O because it appears more advanced. It offers optional exposure to local application timing, not a higher score. No requirement to own multiple drives or to use a second device. If uncertain about target identity, access permissions, health, available capacity, quotas, reservations, backups, memory, interpreter or time, choose P. A correctly stopped run may be followed by P with the stop reason recorded. A safety violation is different: it invalidates the activity until remediation. Do not hide either case.

### 4.2 Optional resource limits (reference, not permission)

| Item | Bound |
|---|---:|
| Disposable file | 16 MiB |
| Individual read request | 4 KiB |
| Complete operations per traversal | 4096 |
| Maximum traversals per admitted run | 3 forward + 3 seeded-permuted |
| Maximum completed read calls per run | 24,576 |
| Maximum logical read payload per run | 96 MiB |
| Maximum logical write payload per run | 16 MiB |
| Project attempts | 1 maximum; none required |
| Across guided, independent and project activities | At most 3 runs, 48 MiB logical writes, 288 MiB logical reads |
| Cooperative elapsed budget | 20 seconds; not a hard timeout |
| Minimum free space after test allocation | max(2 GiB, 10% of filesystem total) |

The memory payload itself needs 16 MiB plus overhead. The payload totals exclude filesystem metadata, physical-media amplification and temporary runtime overhead. The capacity check concerns the selected local filesystem, not total installed disk capacity. Do not run if the filesystem's reporting or reservation state is unclear. At the exact numeric boundary, all other safety conditions still have to pass. A synthetic worksheet is never proof of actual target admission.

Example for understanding the rule (S/D, not an observation): for a hypothetical 40 GiB filesystem, the reserve is 4 GiB. Starting with 5 GiB available, after allocating 16 MiB = 0.015625 GiB the remainder is 4.984375 GiB. The numerical condition is satisfied, but health, authorization and the other admission checks are still required. Starting with exactly 4 GiB available would fail after test allocation. No device access is needed for this example.

For the optional procedure, use the exact recipe in the [guided laboratory](../Labs/01-compare-storage-specifications-and-safe-io-observations-guided-lab.md) and the designated project task; do not copy a modified variant from elsewhere. Inspect its inputs and limits, not its algorithmic implementation depth. The script is an approved teaching aid, not a programming assignment. Do not install software solely to make O possible. No code is required for P.

## 5. Execution workflow and time allocation

```text
Prerequisites + acceptance contract
             |
             v
      Charter and criteria
             |
             v
 Topology / source matrix / J analysis
             |
             v
     Select evidence route
       /                 \
      P                  O (all checks pass)
      |                  | stop safely -> P if incomplete
       \                /
        v              v
      Capacity / health / recovery
             |
             v
        Decision memo
             |
             v
  Independent review + fresh defense
       |                    |
       v                    v
   Remediate         All 12 at 2 + vetoes clear
   and retry                |
   on paper                 v
                    Separate module review
```

The roadmap suggests 3–5 hours including report and review. The following allocation is an adjustable planning aid, not a deadline or a scored speed requirement. Pause for remediation or accessibility needs; choose P if time is constrained. The 20-second optional script budget is a different constraint and must not be increased.

| Phase | Suggested minutes | Output |
|---|---:|---|
| Charter and admission | 15–25 | Scope, requirements, constraints, selected route |
| Topology and manufacturer matrix | 35–55 | Diagrams, source records and assumptions |
| Address and workload analysis | 35–55 | J address worksheet, traces and metrics |
| Route record | 15–25 | P record or admitted O evidence and cleanup status |
| Capacity, health and recovery | 35–55 | Base/stress planning, risk and failure matrix |
| Memo, verification and defense | 45–85 | Report, corrections, independent review and gate decision |
| Total | 180–300 | 3–5 hours, adjustable |

### 5.1 Nine project steps and acceptance traceability

This is a navigation summary of Section 8.2; the detailed task statement and fixtures belong to the project specification. Work through all nine in order. Select P/O during the charter and reconfirm the choice before optional execution.

| Step | Work product | Verification question | Criteria |
|---|---|---|---|
| 1. Charter | Scope, workload, retention, risk and decision criteria | Is the scope assessment only and are safety/route choices explicit? | AC01, AC12 |
| 2. Topology | HDD and SSD diagrams, host path, volume and recovery path | Are file offsets, logical blocks, media, cache and durability boundaries distinct? | AC02, AC09, AC11 |
| 3. Specification matrix | Three exact model/capacity rows and calculations | Are units, conditions, endurance and source provenance explicit? | AC03, AC04, AC10 |
| 4. Addressing | Case J capacity, ranges, alignment and partition exercise | Are invalid ranges rejected and separate models kept separate? | AC05, AC09 |
| 5. Workload | Three access traces and scan/lookup metrics | Are requested bytes, distinct footprint and measurement boundaries correct? | AC06, AC07 |
| 6. Evidence route | P worksheet or complete admitted O log | Are all limits, actual/synthetic labels, caveats and stop decisions correct? | AC01, AC08 |
| 7. Planning | Base/stress capacity, endurance, health cases and escalation | Does the design meet reserve, workload and safety constraints? | AC10, AC11 |
| 8. Recovery | RAID arithmetic, failure matrix, paper timeline and recovery goals | Can the plan distinguish redundancy, durable state and independent recovery? | AC09, AC11 |
| 9. Decision memo | Recommendation, alternatives, risk and evidence register | Can another reader reproduce reasoning and identify remaining uncertainty? | AC12 and all related criteria |

## 6. Reference packs and engineering reasoning

### 6.1 Manufacturer records (M)

Locate the exact model and capacity column, not merely the product family name or a URL's selected default capacity. The following source locators are supplied so the independent comparison can be reproduced. Refer to the shared manufacturer pack in the guided and independent labs for the complete fixture and conditions. This table is a source index, not a completed learner specification matrix.

| Fixture | Required device | Source locator |
|---|---|---|
| M-H | Seagate BarraCuda ST2000DMZ08, 2 TB | [R02 — DS17.1-2501US datasheet](https://www.seagate.com/content/dam/seagate/en/content-fragments/products/datasheets/barracuda-3-5-z-skus/barracuda-3-5-z-skus-DS17-1-2501US-en_US.pdf), page 3 exact model column |
| M-S | Kingston DC600M, 480 GB (not DC600ME) | [R05 — product specifications](https://www.kingston.com/en/ssd/dc600m-data-center-solid-state-drive), 480 GB row and applicable footnotes |
| M-N | Kingston DC2000B, 480 GB | [R06 — product specifications](https://www.kingston.com/en/ssd/dc2000b-data-center-solid-state-drive?capacity=480gb), 480 GB row and applicable footnotes |

Record exact identifier, capacity, revision or page title, row, access date, units, reported performance boundary, relevant conditions and unknown fields. Manufacturer records can change. Preserve the roadmap fixture and identify any discrepancy separately rather than silently replacing values; do not average incompatible conditions. If browsing is unavailable, use supplied excerpts with their original source locator and mark independent re-verification unavailable. Do not invent access dates, exact part numbers, sector sizes or unsupported performance values. A manufacturer-reported figure is not an actual device observation. A ratio of reported read rate to coded-link ceiling is not measured utilization. Do not use HDD workload-rate limits as SSD TBW or compare unlike vendor latency statistics as if they had the same workload and percentile. Record exact rating footnotes, including any JEDEC workload differences. PLP claims concern the device and specified conditions, not host-buffer durability or independent backup.

### 6.2 Case J and independent evidence boundaries

| Fixture group | Required purpose | Boundary caution |
|---|---|---|
| J address model | Exposed bytes, last LBA, valid and invalid ranges, alignment | Separate miniature device; do not equate it with the planning volume |
| J traces | Forward, permuted and repeated-hot patterns | Logical byte offsets, not physical media addresses |
| J scan and lookup | Independently derive rates and payloads | Separate synthetic workload records, no device response latency supplied |
| Separate stable queue model | Practice Little's Law with matched averages | Do not combine with J finite scan/lookup records |
| J planning volume | Base/stress retained growth, temporary peak, reserve | Separate filesystem model; not partition exercise or device LBA capacity |
| H1–H3 | Health interpretation and escalation | Synthetic evidence, not actual SMART output |
| Failure and RAID exercise | Redundancy, recovery point and durability timeline | Idealized assumptions, not actual restore tests |

Derive each result before inspecting the reference key. Use the exact Case J values supplied in the project specification, not G, I or K. A calculation must have units, an input locator, assumptions, intermediate work and an independent cross-check. For example, cross-check throughput with both bytes divided by elapsed seconds and completed operations per second multiplied by mean completed request size. For a valid LBA interval, check that the inclusive length agrees with the count times logical-sector size. For capacity planning, substitute the proposed total back into the reserve inequality; if rounding, round the minimum upward. These are verification methods, not the Case J answers.

### 6.3 Architectural trade-offs to address in the memo

| Decision | Explain why | Avoid |
|---|---|---|
| Active workspace placement | Access pattern, request size, endurance, capacity and host compatibility | Selecting a drive by maximum sequential read rate alone |
| Archive placement | Retention growth, infrequent access, staging time and network constraints | Assuming archival storage is inherently a backup |
| Recovery copy | Independent failure domains, protected historical versions and restore validation | Assuming a mirror protects against deletion or ransomware |
| Capacity and headroom | Peak simultaneous allocations, reserve fraction, metadata, backup scope | Adding unallocated disk capacity to filesystem free space |
| Durability boundary | Host buffer, filesystem metadata, device cache, sync/flush/PLP scope | Treating a successful write or read-back as proof of durability |
| Health and escalation | Device-specific indicators, uncertainty and authorized response | Running more I/O to diagnose a warned or unknown-health drive |

Describe the proposed recovery objective in the hypothetical team's terms (e.g., target checkpoint interval and target restore duration). These are design goals, not measured RPO/RTO compliance. Explain how a future authorized recovery test could check expected content against a trusted known-good checksum and validate usability. Do not run that recovery test here. Separate the cost of maintaining headroom and copies from benefits in recoverability; no current pricing or purchasing claim is required. If a real constraint is missing, state what evidence would be needed to resolve it.

## 7. Evidence and report organization

### 7.1 Evidence labels

| Label | Meaning | Example use |
|---|---|---|
| M | Manufacturer-reported | Published exact capacity-row rating |
| S | Synthetic input | Case J trace or hypothetical health case |
| D | Derived expected result | Calculated byte range or modeled reserve |
| O | Actual permitted observation | A redacted value actually obtained through an admitted file-level run or read-only observation |
| U | Unavailable/unverified | Health field not exposed, unsupported spec or incomplete verification |

Use a separate row for each claim with different provenance. U is not zero, normal or false. Derived outputs from actual O records must retain their O provenance and be identified as calculations from actual observations, not mixed with D reference-key answers. Keep the original redacted record, unit, timestamp, boundary, assumptions and calculation method. Do not invent output, screenshots or reviewer decisions. Do not include serial numbers, personal paths, machine names or confidential logs in shared evidence. The paper route is real learner work with synthetic inputs, not a claim of hardware measurement.

If using O, preserve the complete permitted output and all six pass records if completed. Verify counts and bytes, compute per-order medians (middle of three sorted values) and ranges (report min and max, optionally max minus min), and distinguish mean read-call latency from elapsed traversal rate. The timing boundary includes application/file-system effects and may involve only RAM for repeated reads. Do not combine the two boundaries in a Little's Law calculation. A permuted traversal being faster is not a reason to rerun. If output is partial, mark incomplete, preserve the permitted portion and reason, and complete P instead. The observation is not a comparative hardware benchmark.

### 7.2 Suggested report sections (reuse existing acceptance-contract aliases)

| Evidence alias | Required report content | Criterion links |
|---|---|---|
| J-CHARTER | Scope, requirements, constraints, route, preflight and decision criteria | AC01, AC12 |
| J-ARCH | Device diagrams, complete layered topology, caches and failure domains | AC02, AC09 |
| J-SPEC | Three exact source rows, caveats, access date and unknowns | AC03, AC04 |
| J-ARITH | Capacity/RPM/interface ratios/endurance arithmetic | AC04, AC10 |
| J-LBA | Valid range, invalid boundary, alignment, layer distinctions | AC05 |
| J-TRACE | Traces, signed deltas, counts, footprints and predictions | AC06 |
| J-RATE | Separate scan/lookup metrics and independent queue example | AC07 |
| J-ROUTE | P record or admitted O output, limitations and cleanup record | AC01, AC08 |
| J-ORG | Separate partition example and durability timeline | AC09 |
| J-PLAN | Base/stress forecast, reserve, endurance and compatibility | AC10 |
| J-RECOVERY | Health decisions, RAID arithmetic, failure matrix and recovery goals | AC11 |
| J-MEMO | Evidence-backed recommendation, alternatives, risks and defense | AC12 |
| J-REGISTER | Evidence index, discrepancy/correction log and assessment | All |

Use these aliases as headings or identifiers within one report, or as paper worksheet labels. No additional curriculum files are required. The following blank templates are deliberately unfilled.

| Claim ID | Evidence label | Input/locator and date | Result, units and boundary | Assumptions, limits and independent check |
|---|---|---|---|---|
| ___ | ___ | ___ | ___ | ___ |
| ___ | ___ | ___ | ___ | ___ |

| Risk or unknown | Potential impact | Proposed mitigation | Evidence needed before real deployment |
|---|---|---|---|
| ___ | ___ | ___ | ___ |

| Original answer / claim | Discrepancy | Correction and reasoning | Fresh variation / evidence | Review status |
|---|---|---|---|---|
| ___ | ___ | ___ | ___ | Pending |

### 7.3 Decision memo structure

- State the scenario and the decision in one paragraph. Explain the actual scope: design assessment, not provisioning.
- Identify the candidate active, archive and recovery tiers, and the evidence used to support each one. If no candidate can meet a condition, state that rather than forcing a selection.
- Explain capacity and endurance constraints, compatibility unknowns, performance boundaries and health decisions.
- Explain failure coverage, recovery objectives and how protected historical copies would be verified in a future approved test.
- State the most material unresolved risk, alternate workload hypothesis, limitations, and the new data that would change the decision.
- Link each conclusion to an evidence ID; attach the worksheets and correction log. State whether the work was self-reviewed or independently reviewed, accurately.

## 8. Review, acceptance and remediation

The detailed [project acceptance contract](project-acceptance-criteria.md) is the authority. This README summarizes the process without adding new scored requirements. It is not sufficient to produce a visually attractive report, copy a reference key or obtain a high file-level timing result.

| Score | Meaning |
|---|---|
| Pending | Not yet assessed |
| 0 | Not demonstrated or incorrect |
| 1 | Partial or guided |
| 2 | Independently demonstrated with correct evidence |

| ID | Competency | Score (pending until reviewed) | Evidence alias / review date |
|---|---|---|---|
| AC01 | Charter, scope and safe route | Pending | ___ |
| AC02 | Device and layered diagrams | Pending | ___ |
| AC03 | Exact capacity-specific source rows | Pending | ___ |
| AC04 | Capacity, RPM, interface and endurance arithmetic | Pending | ___ |
| AC05 | Logical addresses and alignment | Pending | ___ |
| AC06 | Access traces, footprint and payload | Pending | ___ |
| AC07 | IOPS, throughput and matched queue reasoning | Pending | ___ |
| AC08 | Reproducible safe O or complete P | Pending | ___ |
| AC09 | Organization and durability | Pending | ___ |
| AC10 | Base/stress capacity and rated-write plan | Pending | ___ |
| AC11 | Health, redundancy and recovery | Pending | ___ |
| AC12 | Recommendation, limitations, remediation and fresh defense | Pending | ___ |

Acceptance is noncompensatory: all twelve at 2 (24/24) AND safety veto clear AND evidence veto clear. A pending veto is not clear. A total of 23/24 cannot pass; 24/24 with either veto failed or pending cannot pass. Both P and O use the same gate. Safety violations and fabricated or misclassified evidence invalidate the activity until remediation as prescribed in the acceptance contract. A safely stopped O followed by a complete P record is not itself a violation.

Before opening the key, save your independent attempt and assumptions. Review each row against the exact evidence and negative test in the acceptance contract. Correct errors and use a fresh equivalent variant rather than merely copying a key. A peer or mentor should reproduce at least one fresh calculation and one fresh trace; if no reviewer is available, document self-review honestly and do not claim independent external review. Use only paper-based fresh variations; no extra optional runs. If your calculation or scope is disputed, retain the original and corrected work. Never invent a reviewer, score or verification event.

| Example gap | Remediation |
|---|---|
| Interface rate confused with application rate | Revisit Topic 03, rederive a coded ceiling with new inputs, explain omitted overhead |
| Off-by-one LBA range or physical misinterpretation | Revisit Topic 04, independently solve valid and rejected intervals |
| Equal requested bytes mistaken for equal footprint | Revisit Topic 06, plot a fresh trace with repeated offsets |
| Rate combined with unrelated latency | Revisit Topic 07, state boundary before calculating stable occupancy |
| Reserve deficit mistaken for required expansion | Revisit Topic 12, solve new base/stress cases and substitute the minimum back |
| Redundancy mistaken for historical recovery | Revisit Topics 09–11, explain a fresh failure case and backup independence |
| Safety or evidence violation | Stop, document accurately, use paper remediation and re-demonstrate boundaries; no repeat O attempt |

### 8.1 Submission checklist

- [ ] Admission requirements recorded and AC01–AC12 read.
- [ ] Every project step completed with separate Case J worksheets.
- [ ] Exact manufacturer sources, conditions, units and unknowns recorded.
- [ ] Architecture, workload, capacity and recovery reasoning reviewed against the negative tests.
- [ ] P or admitted O evidence complete; incomplete O reason and fallback documented where relevant.
- [ ] Evidence labels, redactions, assumptions and correction history complete.
- [ ] Fresh calculation and trace defended; reviewer status truthful.
- [ ] All twelve criteria independently at 2 and both vetoes clear, or unresolved remediation explicitly recorded.

| Final record | Learner/reviewer entry |
|---|---|
| Report identifier / date | ___ |
| Route P or O (or O stopped → P) | ___ |
| Independent score / 24 | Pending |
| Safety veto | Pending |
| Evidence integrity veto | Pending |
| Review type and date | ___ |
| Project acceptance decision | Pending |
| Open risks, corrections or next reassessment | ___ |

## 9. Handoff after project acceptance

Proceed to the [module review and mastery check](../module-review-and-mastery-check.md) only after the project acceptance contract is satisfied, the theory and lab evidence is complete, and the two vetoes are clear. The final module assessment uses separate knowledge and fresh practical checks. Project acceptance is not automatically module exit; it does not establish production engineering readiness or standardized industry certification. Do not proceed to the next module until the required final gate has been independently demonstrated and the learner explicitly instructs the next step.

**Next instructional file in the development sequence:** `Projects/01-compare-storage-specifications-and-safe-io-observations.md` — the assessed Case J project specification. Read this README and the acceptance contract before attempting that project; do not begin a live observation solely because the README is present.
