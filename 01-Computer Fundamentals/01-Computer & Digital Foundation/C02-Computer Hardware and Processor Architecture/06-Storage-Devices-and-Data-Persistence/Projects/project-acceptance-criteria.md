# Project acceptance criteria — storage specifications and safe I/O observations

**Version:** 1.0 · instructional assessment baseline (editable assessment records; not learner completion evidence)  
**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C02-Computer Hardware and Processor Architecture/`  
**Module:** `06-Storage-Devices-and-Data-Persistence/`  
**File:** `Projects/project-acceptance-criteria.md`

## 1. Purpose and assessment scope

This is the acceptance contract for the assessed project **Compare storage specifications and safe I/O observations**. Read it before beginning project design, use it to plan what evidence to collect, and return to it during final self-review. It specifies what you must demonstrate and how to decide whether your work is complete; the actual project instructions belong in the separate project file. Do not mistake completion of this document's reading for acceptance of your project.

The project is a local, introductory engineering assessment for a hypothetical AI team with an active model-artifact and dataset-staging workspace, a larger archive, and an independent recoverable copy of important checkpoints. You are to reason about storage choices, capacity, performance, compatibility, endurance, durability and recovery. You are not asked to purchase hardware, provision infrastructure, configure RAID, benchmark physical drives or certify a production system. A correct decision may be to decline an unsafe test or defer a recommendation until evidence is available.

The authoritative assessment contract is AC01–AC12 below. These are educational, noncompensatory criteria, not externally accredited standards or a professional certification. Track P (paper and sample data) is as valid as Track O (optional observation). Both require all source, calculation, architectural, safety and independent-reasoning deliverables. Neither track earns extra credit for achieving a particular speed.

### 1.1 Required learning dependencies and navigation

| Resource | When to use it |
|---|---|
| [Module README](../README.md) | Entry gate, notation, safe learning route and module scope |
| [Learning notes](../learning-notes.md) | Own-language notes, calculations, source IDs, corrections and self-assessment |
| [Laboratory orientation](../Labs/README.md) | Safety contract, tools, resource limits and evidence labels |
| [Guided lab](../Labs/01-compare-storage-specifications-and-safe-io-observations-guided-lab.md) | Guided Case G and evidence methodology |
| [Independent lab](../Labs/02-independent-practice-and-evidence.md) | Case I, fresh reasoning and correction |
| [Project orientation](README.md) | Project run order, deliverables and navigation |
| [Assessed project](01-compare-storage-specifications-and-safe-io-observations.md) | Exact scenario, Case J inputs, project phases and reference keys |
| [Practice questions](../practice-questions.md) | Remediate specific conceptual and arithmetic gaps |
| [Module review](../module-review-and-mastery-check.md) | Separate summative knowledge, fresh practical and module exit |

Links to scheduled files become usable when those files are developed; they are not an assertion that the file exists at this moment.

## 2. Entry conditions and assessment workflow

You must have independently passed the twelve topic checks, completed the guided laboratory and all eight independent laboratory tasks at score 2, corrected identified gaps, and cleared the two safety and evidence-integrity vetoes. Keep the independent laboratory report distinct from this project. The project is assessed separately using Case J, the three specified manufacturer capacity rows, H1–H3, and fresh variants. Do not reuse Case G or I as a substitute for J. The following record is deliberately empty.

| Admission condition | Evidence alias/date | Status |
|---|---|---|
| Twelve theoretical topic gates at 2 | ___ | pending |
| Twelve learning-note entries, corrections retained | ___ | pending |
| Guided lab: all nine deliverable groups complete, critical checks correct | ___ | pending |
| Independent lab: eight tasks at 2 | ___ | pending |
| Both prior activity vetoes clear | ___ | pending |
| Case J and manufacturer source pack located | ___ | pending |
| Read this contract before project design | ___ | pending |
| Chosen P or O and safety preflight recorded | ___ | pending |

```text
Read contract and prerequisites
              |
              v
       Choose safe route
       P             O (only after all checks)
       |             |
       |        authorized bounded observation
       |             |  if unsafe/incomplete: stop -> P
       +-------------+
              v
     Derive and assemble report
              v
     Review AC01–AC12 independently
              v
     All 12 = 2 AND both vetoes clear?
          no: remediate and fresh retry
          yes: project accepted -> separate module review
```

Use prediction → independent derivation → compare → record → correct → retest. Save your original answer, then inspect the relevant key, and preserve both versions. An attractive document, correct copied table, or quick observation is not independent mastery. Use a local calculator or spreadsheet if helpful; no programming skill is required. Review the exact assumptions rather than trusting a number alone.

## 3. Scoring and acceptance rule

Score each criterion 0 (not demonstrated/incorrect), 1 (partial or guided), 2 (independently demonstrated with correct evidence). An unattempted or unreviewed row is pending; do not substitute zero or silently count it as passed. A criterion at 2 must include a correct explanation of why the evidence satisfies it, not only the numerical output. If the key was already visible, a fresh variation is required. The maximum is 24 points, but the sum is a reporting convenience: every row must reach 2 separately, and both vetoes must clear.

| Score/status | Meaning | Action |
|---|---|---|
| pending | No adequate assessment decision yet | Gather evidence; do not count as a pass |
| 0 | Missing after assessment or materially incorrect | Relearn prerequisite and reconstruct the task |
| 1 | Partial result or reliance on supplied key/guidance | Correct the weakness and solve a fresh variant independently |
| 2 | Correct and independently explained, with traceable evidence | Record evidence and reviewer decision |

**Original acceptance rubric (preserved):**

| ID | Acceptance criterion at score 2 | Evidence and negative test |
|---|---|---|
| AC01 | Complete charter, scope, preflight and route selection | Correctly chooses P for unknown health/space; no unauthorized activity |
| AC02 | Correct device and layered diagrams | HDD/SSD mechanisms, cache and persistence boundaries distinct |
| AC03 | Three exact capacity-specific source rows | Source, date, units, test caveats, unknowns not fabricated |
| AC04 | All capacity, RPM, interface and endurance arithmetic correct | Check rate vs link ceiling; rated vs actual lifespan |
| AC05 | Valid logical addressing and alignment calculations | Reject out-of-range request; distinguish file offset, LBA and NAND |
| AC06 | Correct trace classification and unique/payload counts | Forward vs permuted vs hot; same bytes not same physical behavior |
| AC07 | Correct IOPS/byte throughput and queue reasoning | Cross-check by bytes/time; reject mismatched latency/QD inference |
| AC08 | Reproducible safe observation OR complete paper route | O counts/limits/caveats or P synthetic calculations; no speed threshold |
| AC09 | Correct organization and durability explanation | Unallocated ≠ free space; write completion ≠ durability; no destructive actions |
| AC10 | Base/stress capacity and rated-write plan | Explicit reserve and backup scope; insufficient space correctly flagged |
| AC11 | Health, redundancy and recovery reasoning | H2/H3 correct; RAID vs independent recoverable copies; failure matrix |
| AC12 | Evidence-backed recommendation, limitations, remediation and fresh defense | Source labels, uncertainty, independent reproducibility, no benchmark claim |

The two vetoes are additional requirements; they are not two more scored criteria. For example, 23/24 cannot pass, 24/24 with evidence integrity pending cannot pass, and 24/24 with safety failed is invalid. Conversely, 24/24 with complete P evidence and both vetoes clear is accepted. Neither a benchmark result nor access to optional hardware information can change this rule.

## 4. Detailed reviewer checks for the twelve criteria

Use the following descriptions to understand what counts as evidence at score 2. They expand the original rubric without changing it. Required project data and worked reference results are provided in the project file; do your own work first. The prompts below can be used by a mentor or by a learner doing an honest self-review. A fresh case must not simply reproduce an answer memorized from another file.

### AC01 — Charter, scope, preflight and route selection

Submit a short charter with scan/lookup workload, retention goal, capacity horizon, loss concerns and decision criteria. Include at least one unresolved risk. State that this is an engineering assessment of a synthetic team and not a deployment. Identify the intended route, the limits, permitted target alias (only for O), known health, backups and stop policy. The route P needs no access to an actual device. For O, verify every admission condition before creating the disposable file; an unknown health or free-space state is sufficient reason to choose P. A successful space calculation alone does not authorize a run.

**Fresh defense:** a 40 GiB filesystem has 4 GiB free before creating a 16 MiB file. Can you use O? Demonstrate the free-after-file calculation and explain which other safety checks matter. A report choosing P on uncertain health is correct. Do not attempt I/O to resolve uncertain health. A claimed authorization with no preflight evidence is not score 2.

### AC02 — Device and layered architecture diagrams

Supply two labeled media diagrams plus one layered topology. HDD: platter, spindle, tracks, head, actuator, controller, seek/rotational/transfer distinctions. SSD: controller, channels, package/die, cells, pages and erase blocks; read/program versus block erase, FTL mapping and internal movement. Topology: application, CPU/RAM, OS/page cache, filesystem, partition/volume, block address space, interface/controller, media and independent backup path. Show possible volatile buffers and at least two acknowledgement/persistence boundaries, and two distinct failure domains. Use logical arrows, not a claim to know actual NAND placement.

Explain in your own words why file-level addresses, device LBAs and raw media locations differ, and why data in RAM can vanish despite a successful return. Do not label an M.2 connector as a protocol or equate a cache hit with media I/O. Your drawing need not conform to a professional circuit notation standard; it must show accurate component roles and boundaries. Review Topics 01–05, 08–11 for correction.

### AC03 — Exact model-specific specifications

Compare only the required source identities: M-H Seagate BarraCuda ST2000DMZ08 2 TB (R02, DS17.1-2501US p.3); M-S Kingston DC600M 480 GB (R05); M-N Kingston DC2000B 480 GB (R06). Use the capacity-specific source rows provided in the practical reference pack and the original document where available. Record model, capacity, form factor, interface/generation, read/write metrics and qualifiers, RPM/recording type for HDD, TBW/DWPD for SSD, PLP and health reporting where listed, and source revision/date/row/footnote. Source IDs identify the roadmap register, not a claim that you opened a source. Record direct source links in your own report as needed for reproducibility.

Use M for published figures; separate S and D for invented input or a calculation using them. Mark missing fields U or not listed; do not invent an exact LBA count from rounded marketing capacity. A different capacity can have different endurance and performance. Distinguish outer-diameter maximum sustained read, sequential read/write and vendor 4k random/steady-state conditions; preserve the original 4k label until the byte definition is confirmed. Treat different workloads and queue depths as incomparable without conditions. A manufacturer's hardware PLP claim does not guarantee application-level durability. A fresh defense is to identify why the 960 GB version's numbers cannot silently be substituted for 480 GB.

### AC04 — Capacity, rotational delay, interfaces and endurance

Compute each advertised capacity in binary units without equating it with filesystem free space. Calculate mean and full-turn HDD rotational time using the uniform-angular-position assumption, and distinguish seek/transfer. Use SATA 6 Gb/s with 8b/10b coding and PCIe Gen4 ×4 with 128b/130b coding, one direction, before other protocol overhead. Compute reported read divided by coded-link ceiling for all three records; a dimensionless ratio is not measured utilization. Derive both SSDs' rated daily host-write budget and DWPD over the rated five-year period, and compare the hypothetical 250 GB/day workload. State warranty and workload constraints; do not infer device lifespan. Preserve decimal GB/TB for endurance and convert carefully when other inputs are binary.

Show a second independent way to check each class of result (unit cancellation, multiplication inverse, or spreadsheet). Do not multiply host-write rating by write amplification, equate HDD workload-rate limit with TBW, compare GT/s with GB/s directly, or add both PCIe directions to claim one-way bandwidth. Fresh defense: recompute the Gen4 coded ceiling for two lanes or an average daily write budget with a new rating. Review Topics 01–04 and 12.

### AC05 — Addressing, alignment and layer separation

Use J's miniature address space, 4,000,000 logical blocks of 512 B with reported physical size 4096 B. Derive exposed bytes and inclusive LBA bounds, compute byte range for starting LBA 65,536 and count 8, reject LBA 3,999,996 count 8, and identify the LBA intervals for the first forward and first permuted trace requests. Show one aligned and one unaligned 4 KiB request in the simplified 512e geometry. For a nonempty request, require integer k ≥ 0, m ≥ 1, and k+m ≤ N. A last valid LBA is N−1. Check an inclusive endpoint using length = end−start+1. Use paper only for these coordinates; do not issue raw-device operations. Do not combine this miniature address space with the 1000 GB planning volume.

Fresh defense: choose an unseen start/count at the boundary and show why a valid last LBA does not imply that a multiblock request starting there fits. Explain why a reported physical sector is not a raw NAND erase block.

### AC06 — Access patterns and counts

Plot J's forward, permuted and hot traces from the project. For each consecutive transition calculate the signed offset difference; at 4 KiB request size a +4096 difference is forward adjacent, −4096 is reverse adjacent, larger absolute gaps are noncontiguous. A repeated location is a reuse pattern; do not call any noncontiguous trace a uniformly random workload. Count completed requests, requested payload and distinct offsets/footprint separately. The hot trace has the same requested bytes but fewer distinct offsets. Compare cache potential, HDD positioning, SSD controller/media parallelism and garbage collection in context. These traces are file/logical offsets, not observed head or NAND motion.

Fresh defense: permute the same eight distinct offsets or build a different hot pattern; identify which quantities stay fixed and which may change. No device time is inferred from the trace alone.

### AC07 — Performance metrics and queue reasoning

Calculate J scan and lookup separately from their stipulated completion counts, sizes and elapsed times. Rate = count/time, byte throughput = total completed bytes/time, and for equal full-size requests cross-check against rate × request size. State decimal versus binary units explicitly. Explain why lookup may have higher IOPS while scan has higher throughput, without asserting which has longer actual response time. Use the separate steady model 4000 operations/s and mean response 2 ms only at a consistent boundary, Q=R×W; it is not a measurement of either J workload. A configured queue maximum is not mean occupancy. Never combine a read-call-only mean with a whole-traversal rate to infer physical device QD; units can match even when boundaries do not. Avoid claiming stable tail latency from a small sample.

Fresh defense: change request size and completion interval; calculate both metrics and show that equal throughput can coexist with unequal IOPS. Identify the assumptions for using Little's Law. Review Topics 06–07.

### AC08 — Route-equivalent safe observation or paper reasoning

P: submit J's three offset traces, calculations, predictions, alternate hypothesis, limitations and explicit U for actual measurement not attempted or unavailable. Describe what a future authorized comparable benchmark would need to control (size, mix, cache, queue, conditioning, duration and boundary), but do not run it. No hardware purchase or test is needed. O: in addition to the project reasoning, use only the exact approved recipe from the guided lab after a new preflight. Record date, platform/tool version, approved target alias, prediction, full redacted output and six traversal rows if complete. Verify each count and byte total, recompute at least two rates independently, find median and range for each order, and report confounders. Report the separate mean read-call time and full traversal time correctly. If O stops safely, record reason and cleanup status and finish P; do not retry. It is not a score penalty to choose P or make a safe fallback.

A row labeled O must be an actual permitted observation with evidence; supplied fixtures or expected counts are not timings. No minimum performance and no physical-device benchmark claims. Show that the optional limits have not been exceeded intentionally. Review the entire safety contract below before any observation.

### AC09 — Organization, caching and durability

Provide the independent partition exercise from the project: disk capacity, partitions, unallocated disk space, volume allocation, used and free space. Explain why unallocated space is not automatically free space inside an existing filesystem. Draw the conceptual path for a write through host buffers, OS cache, interface, device controller/cache and persistent media. Use the A persistent / B only host-buffer-acknowledged timeline, with loss risk if power fails. Explain a file synchronization request, device flush and device power loss protection at conceptual depth; actual persistence depends on complete stack, device behavior and metadata requirements. Do not execute sync or power interruption as an experiment. Distinguish availability, integrity and durability. Formatting/repartitioning and cache changes are prohibited. Fresh defense: a successful application write returns before its volatile buffer reaches persistent storage; identify what remains uncertain.

### AC10 — Base/stress capacity and rated-write plan

Use J's separate decimal planning volume: total 1000 GB, current used 640 GB, growth 35 GB/month over six months, temporary peak 70 GB and 15% reserve. Stress uses 45 GB/month and 100 GB temporary peak. Compute projected used, remaining space (negative means not enough space), reserve, slack/deficit and minimum ideal total = projected used/(1−reserve fraction). Round up, then allow real overhead and uncertainty. Do not double-count or omit logs, staging, metadata, growth and backup scope. A separate recovery copy consumes capacity in its own failure domain; not an extra free-space amount on the active volume. Explain why a base case that fits nominal capacity can still violate reserve. Include endurance reasoning from AC04 for intended active writes; avoid a universal write budget for all workloads.

Fresh defense: change horizon, growth or peak and recompute. Keep the paper scenario reserve distinct from the optional observation admission gate (2 GiB or 10%, whichever is greater after the test file). Addressing fixtures do not describe the capacity-planning volume's actual topology.

### AC11 — Health, redundancy and recovery

Interpret all three synthetic health cases: H1 normal readings do not guarantee future operation; H2 critical warning/increasing errors demands stopping optional I/O and authorized backup/escalation; H3 unavailable through bridge or virtual environment is unknown, not a zero or a pass. Do not run a self-test, repair, or a workload to investigate suspect hardware. Record source/model/protocol and units for real health fields only when already available without unauthorized work. Compute ideal RAID5/RAID6 capacities for four equal 2 TB drives, including parity overhead; explain failure tolerance under assumptions without promising real availability. Build a failure matrix covering drive loss, accidental deletion, corruption, site failure and power interruption. Mirror or parity redundancy may replicate mistakes or share a failure domain. Propose independent recoverable versions and recovery objectives (targets, not measurements); outline restore validation using authorized disposable copies conceptually. No real array or restore overwrite required.

Fresh defense: compare loss of one drive with accidental deletion of the same file on a mirror. Which separate copy is needed and how would you verify the correct version? Do not interpret absence of SMART visibility as healthy.

### AC12 — Recommendation, reproducibility and fresh defense

Deliver a decision memo tied to the scenario, including a recommendation for active workspace, archive and recovery copy; explain capacity, endurance, workload, compatibility, latency, failure/recovery and outstanding uncertainties. Identify what new information might alter the decision, not a universal SSD/HDD ranking or product purchase instruction. Provide labeled evidence, source/fixture IDs and dates, independent derivations, assumptions, corrections and a reproducible report. A self-review with a genuinely fresh variant is acceptable; if a peer or mentor reviews it, record the actual reviewer and date, never invent a sign-off. A reviewer should be able to reproduce at least one fresh calculation and trace without relying on memorized values. Distinguish report acceptance from physical validation or production readiness. All preceding criteria must independently pass; AC12 is not an aggregate substitute.

## 5. Mandatory safety and evidence contracts

Read this complete contract before all project activities. The original safety rules are retained below. The phrase “script below” refers to the approved recipe in the guided laboratory, not to a second script in this assessment file. Do not write or modify a recipe for the assessment.

1. Read only approved metadata. Never target a raw block device, physical disk path, recovery partition, system folder, another person's files, removable device during active use, network share or production service. No elevated privileges, partition creation/deletion, formatting, TRIM/secure erase, RAID change, firmware, controller/cache or BIOS changes. No stress tests, cache dropping, direct I/O, disk repair, SMART self-tests or arbitrary file deletion. No physical opening or cable removal.
2. Use a personal, authorized local non-synced folder on a healthy device with known capacity and current backups of important data. If unsure, choose paper route. Confirm target volume/path and permissions first. Refuse to initialize/repair any device if prompted. No sensitive content in a test file; no sharing serial numbers, machine names, user paths or confidential logs. If a machine reports health concerns, stop and seek authorized help; do not run I/O to diagnose a failing disk.
3. Optional script below creates a new uniquely named temporary directory inside an explicitly chosen existing folder. Only a 16 MiB disposable regular file is created; no raw-device write or overwrite; three sequential and three permuted reads at most, 4 KiB each, total payload reads ≤96 MiB/run. Maximum one run each for guided, independent and project, on separate sessions if desired; total logical payload writes ≤48 MiB across those three runs, not a bound on physical flash writes or filesystem metadata. No reruns for better numbers. Preflight minimum available 2 GiB and at least 10% free after accounting for test size, whichever is stricter. These are conservative authored lab gates, not vendor thresholds. Never run if quotas/reservations or storage health are unclear. Choose P if time is constrained.
4. Script checks a 20-second cooperative elapsed budget between operations and before each write chunk or seek/read iteration. A blocked operating-system call can exceed this; not a hard wall-clock timeout. Stop immediately on error, heat/noise warning, unexpected system activity or slowdown; use Ctrl+C in the running terminal if responsive, do not force power-off. If still blocked, seek assistance, no repeated attempts. File is cleaned up by the temporary-directory context during normal completion or ordinary exception/interrupt; a crash may leave it. If cleanup fails, report the exact temporary folder locally and remove only the confirmed disposable file and empty directory using normal OS file manager after verifying identity. Never recursive-delete an uncertain path or unrelated data.
5. Observe without manipulation: leave page cache intact, keep background work as-is except voluntarily close your own unnecessary apps normally, never stop services. A file-level read count is not a physical device IOPS counter. Repeated reads of 16 MiB may be served entirely from RAM; no cold-cache or drive-speed claims. No durability test, power-cut test or physical workload inference. Treat script timing as local application observations with caveats, not a comparative hardware benchmark.
6. Evidence honesty is a separate veto: label manufacturer specs, synthetic fixture, derived expected result and actual observation separately. An inaccessible utility field is `not exposed`, not invented; no screenshots of data not obtained. Never copy expected answers into observed columns. A paper trace is a legitimate educational route, not a simulation execution claim.

Any violation of items 1–6 stops the activity and invalidates its mastery score until remediation. The project never requires a particular measured rate, hardware upgrade or purchase.

### 5.1 Optional observation admission and limits

Use paper if any item is unknown. Let C be filesystem total capacity in bytes, F the reported available bytes, and S = 16 × 2^20 B. Require F−S ≥ max(2 × 2^30 B, ceil(C/10)). These gates are educational limits, not universal device-health thresholds. Free space changes; quotas and reserved capacity can make this arithmetic insufficient. Confirm permission, backups, health, local nonsynced folder identity, memory, time and existing approved Python 3.11+ before O. Do not delete files, install software, elevate permissions or change settings just to meet a gate.

| Limit | Required condition |
|---|---|
| New disposable regular file | 16 MiB, unique temporary directory in approved existing folder |
| Individual read | 4 KiB = 4096 B |
| Full traversal | 4096 completions = 16,777,216 B |
| Traversals | Three forward and three seeded-permuted at most |
| Logical writes/reads per attempt | ≤16 MiB / ≤96 MiB |
| Attempts | Maximum one per guided lab, independent lab and project; safe interruption still consumes attempt |
| Aggregate logical payload | ≤48 MiB written / ≤288 MiB read across three activities |
| Execution budget | 20 s cooperative, not hard timeout |
| Remaining filesystem free space | ≥2 GiB and ≥10% after accounting for file |
| Stop rule | Stop on any warning/error, no forced power-off or repeated attempt |

Use the normal file manager only to remove the confirmed disposable leftover file and then its empty temporary directory if cleanup did not occur. Do not use recursive deletion of uncertain targets. Preserve only redacted output. No physical-device observations are mandated, even if prior lab used O. A safe P alternative satisfies AC08.

### 5.2 Evidence labels and audit trail

| Label | Meaning | Example or required handling |
|---|---|---|
| M | Manufacturer-reported specification | Exact model/capacity and document reference, date, test condition |
| S | Synthetic input/fixture | Case J counts, offsets and capacity plan |
| D | Derived expected result | Calculated bytes, rates or budget; link to input evidence |
| O | Actual permitted observation | Redacted tool output collected in authorized run only |
| U | Unavailable/unverified | Not exposed, not attempted, or unresolved; never invent zero |

Label the inputs and derived values separately even when deriving a rate from an actual observation. For example, raw elapsed time can be O, independently calculated rate is D derived from that O, and a printed rate from the actual output is O. Record boundary, time, units, method and source/fixture. No names of devices containing serial numbers, machine names, personal paths, private logs, screenshots of uncollected output or confidential data. A sample vendor source is not a personal-hardware identification. Record corrections rather than overwriting evidence.

### 5.3 Veto decision (original rule)

**Safety veto:**any destructive or privileged operation, unauthorized target, skipped admission, exceeded intentional payload limits or disregard for stop signals invalidates project. Use paper remediation; report errors honestly. **Evidence veto:** any fabricated results, unlabeled synthetic data, invented manufacturer specification, private data leak or claims of unperformed testing invalidates project. If interrupted safely, P may be completed after documenting the stop; interruption is not a veto when rules followed. Review each row, note exact evidence, correct problems and use fresh variant rather than copying answer. Do not demand a live device check where a safe sample-data alternative satisfies the competency. Project pass does not equal module exit until Section 9 gate completed.

| Disposition | Safety | Evidence integrity |
|---|---|---|
| Clear | All rules satisfied, or compliant safe fallback documented | Claims labeled, traceable and truthful; privacy protected |
| Pending | Insufficient preflight/decision evidence | Insufficient proof or classification not yet reviewed |
| Failed | Any veto-triggering action | Fabrication, privacy leak or another evidence veto trigger |

A failed veto invalidates the current submission. Stop, preserve an honest record without sharing private data, remediate on paper, and submit a fresh corrected assessment where appropriate. A safe stop does not require unsafe re-execution to clear the gate. Do not delete an inconvenient result. If there is a real device concern, seek authorized support rather than continuing. If an error involves private data, protect it locally and share a redacted correction; do not reproduce it in reports.

## 6. Deliverable bundle and traceability

The following section aliases are suggested report sections in an authorized learner workspace, not additional curriculum files or required filesystem operations. The report may be Markdown, a paper report, or an equivalent readable local format; all content must remain independently reproducible. Attach only permissible evidence. Do not create more observation files or runs.

| Evidence alias | Required content | Criteria |
|---|---|---|
| J-CHARTER | Scenario, scope, constraints, decision criteria, preflight and route | AC01, AC12 |
| J-ARCH | HDD and SSD diagrams, full layered topology, caches, failure domains | AC02, AC09 |
| J-SPEC | Three exact model/capacity source rows, conditions, unknowns and source date | AC03, AC04 |
| J-ARITH | Capacity, RPM, interface ceiling/ratio, endurance and host-write worksheet | AC04, AC10 |
| J-LBA | Case J address ranges, alignment, invalid boundary and logical/media distinction | AC05 |
| J-TRACE | Forward/permuted/hot offsets, deltas, counts, footprint and hypotheses | AC06 |
| J-RATE | Scan/lookup rates, independent check, separate queue example | AC07 |
| J-ROUTE | P record or O output and preflight, limitations, stop/cleanup record | AC01, AC08 |
| J-ORG | Partition model, cache/durability timeline, write acknowledgement explanation | AC09 |
| J-PLAN | Base/stress capacity, reserve and rated host-write plan, compatibility | AC10 |
| J-RECOVERY | H1–H3, RAID arithmetic, failure matrix, backup and recovery goals | AC11 |
| J-MEMO | Evidence-backed recommendation, risks, uncertainty and fresh defense | AC12 |
| J-REGISTER | Evidence index, discrepancy, correction, fresh-retry and assessment decisions | All |

### 6.1 Editable evidence register

| ID | Date / revision | Source or fixture | Type | Value/claim and unit | Boundary and assumptions | Location alias | Verification / limitation |
|---|---|---|---|---|---|---|---|
| ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ |
| ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ |

### 6.2 Optional observation record (only fill O fields after execution)

| Round | Order | Completed operations | Bytes | Elapsed s | App ops/s | MiB/s | Mean read-call µs | Evidence / caveats |
|---|---|---|---|---|---|---|---|---|
| ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ |

Replicate a row for each completed traversal. Use U for unavailable observations and D separately for derived fixture results. Record the six actual rows only if obtained; no timing defaults. Compute medians (middle of three sorted values) and ranges after a completed run; if interrupted, do not pretend six complete rows exist. Record the interruption, the cleanup check and switch to P without another attempt.

### 6.3 Correction and remediation register

| Criterion / evidence ID | Original attempt | Error type and why | Correction with reasoning | Fresh variant ID and result | Recheck date / reviewer |
|---|---|---|---|---|---|
| ___ | ___ | ___ | ___ | ___ | ___ |

Keep original errors visible. Typical classes: decimal/binary unit error; wrong layer; model variant; arithmetic; invalid range; inconsistent metric boundary; endurance interpretation; unsafe assumption; evidence classification. Correct the cause and re-test an unseen number or scenario, not just change the final cell. Do not rerun O to fix arithmetic. A blocked O may be replaced with P, which is not an invalid observation claim if recorded honestly.

## 7. Reviewer reference checks (hide until independent attempt is recorded)

These are D expected values based on the stipulated Case J and supplied source numbers, not new hardware observations. They are anchors to diagnose mistakes, not a substitute for the project worksheet or a complete answer to all twelve criteria. Read after your attempt. A fresh defense requires new inputs and explanatory reasoning.

| Check | Expected derived value / interpretation |
|---|---|
| 2 TB / 480 GB decimal capacity in GiB | ≈1862.65 / 447.03 GiB; neither equals usable free space |
| 7200 RPM | Full revolution ≈8.3333 ms; mean angular wait ≈4.1667 ms under uniform-angle assumption |
| Coded-link ceiling SATA / Gen4 ×4 | 600 MB/s / ≈7876.923 MB/s per direction before further overhead |
| Reported read / link ceiling M-H / M-S / M-N | ≈36.7% / 93.3% / 88.9%; not measured utilization |
| M-S / M-N daily rated write budget | 480 / ≈191.8 GB/day (five years, 365 days/year); ≈1 / 0.3995 DWPD from TBW |
| 250 GB/day over 1825 days | 456.25 TB host writes; below 876 TBW, above 350 TBW; rated conditions still apply |
| J exposed address space | 2,048,000,000 B; last LBA 3,999,999 |
| LBA 65,536 count 8 | Inclusive offsets 33,554,432–33,558,527 B; LBA 3,999,996 count 8 invalid |
| First J forward / permuted 4 KiB request | LBA 128–135 / 160–167 |
| All three J traces | 8 requests × 4096 B = 32 KiB requested each; distinct offsets 8, 8, 2; distinct footprint 32, 32, 8 KiB |
| Scan | 640 ops/s, 33,554,432 B, 41,943,040 B/s = 40 MiB/s |
| Lookup | 2048 ops/s, 16,777,216 B, 8,388,608 B/s = 8 MiB/s |
| Independent steady model | Q=4000 × 0.002=8 mean outstanding, same boundary |
| Separate partition model | 200 GB unallocated; 158 GB free inside 798 GB simple volume (640 used) |
| Base planning | Used 920 GB; free 80; reserve 150; deficit 70; minimum ≈1082.353 GB, round up to ≥1083 GB before additional allowance |
| Stress planning | Used 1010 GB; nominal capacity exceeded by 10 GB; reserve deficit 160 GB; minimum ≈1188.235 GB, round up to ≥1189 GB before allowance |
| Four equal 2 TB drives | Ideal RAID5 6 TB, RAID6 4 TB, before metadata/overhead; not backups |
| AC01 fresh admission example | 4 − 16/1024 = 3.984375 GiB < 4 GiB reserve: P |

For the scan, for instance, rate check: 512 / 0.8 = 640 ops/s; 64 KiB = 65,536 B; 640 × 65,536 = 41,943,040 B/s. Independently, divide 33,554,432 B by 0.8 s. For base planning, 640 + 35×6 + 70 = 920 GB; 1000 − 920 = 80 GB, below required 150 GB. Dividing 920 by 0.85 gives the ideal total, not an observed filesystem size. These demonstrate the verification pattern. All project tasks, including qualitative explanation, must still be performed.

## 8. Final review record and acceptance decision

Fill the following table after reviewing each criterion. A score is not pre-assigned. Record an actual reviewer (self or mentor), actual date and evidence alias; do not invent independent review. Attach correction/retry history as needed.

| ID | Current score (pending/0/1/2) | Evidence alias | Fresh check or limitation | Reviewer/date |
|---|---|---|---|---|
| AC01 | pending | ___ | ___ | ___ |
| AC02 | pending | ___ | ___ | ___ |
| AC03 | pending | ___ | ___ | ___ |
| AC04 | pending | ___ | ___ | ___ |
| AC05 | pending | ___ | ___ | ___ |
| AC06 | pending | ___ | ___ | ___ |
| AC07 | pending | ___ | ___ | ___ |
| AC08 | pending | ___ | ___ | ___ |
| AC09 | pending | ___ | ___ | ___ |
| AC10 | pending | ___ | ___ | ___ |
| AC11 | pending | ___ | ___ | ___ |
| AC12 | pending | ___ | ___ | ___ |

| Total (only after all assessed) | ___ / 24 | | | |

| Separate decision | Disposition (pending/clear/failed) | Evidence/notes |
|---|---|---|
| Safety veto | pending | ___ |
| Evidence-integrity veto | pending | ___ |

| Final project record | Value |
|---|---|
| Report revision and date | ___ |
| Selected route and any safe fallback | ___ |
| Independent reproduction case | ___ |
| Reviewer (self or actual mentor) | ___ |
| All twelve criteria independently at 2? | ___ |
| Both vetoes cleared? | ___ |
| Outstanding remediation and fresh recheck date | ___ |
| Project acceptance decision | pending |

Decision procedure: if any veto is failed, invalidate the current submission and remediate. If either veto or a score is pending, the decision is pending. If all rows are assessed but any criterion is 0 or 1, return to the relevant lesson and complete a new independent exercise. Accept only when every AC01–AC12 is 2 and both vetoes are clear. Score 24/24 never overrides either veto. A complete P report can pass without actual hardware observation. Report the distinction between an educational accepted project and verified operational infrastructure. The module itself is not yet passed: proceed to the separate [module review and mastery check](../module-review-and-mastery-check.md), after the remaining learning activities are complete and only when instructed. No learner result has been presumed.
