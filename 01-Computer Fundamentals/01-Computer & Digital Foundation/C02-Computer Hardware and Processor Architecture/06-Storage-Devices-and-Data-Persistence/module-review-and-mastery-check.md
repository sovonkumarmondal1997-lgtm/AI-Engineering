# Module 06 — Storage Devices and Data Persistence: Final Review and Mastery Check

**File:** `module-review-and-mastery-check.md`  
**Stage:** 0 — Computer & Digital Foundation / Computer Hardware and Processor Architecture  
**Version:** 1.0 — instructional reference  
**Depth:** Core competency assessment; awareness topics at conceptual depth; advanced implementation deferred.

## 1. Purpose and assessment contract

This is the separate summative assessment of the module, not another textbook, laboratory run, certification examination or evidence that you have completed any activity. You will demonstrate that you can reason independently about an unfamiliar storage example, make defensible calculations, recognize unsafe requests, and distinguish a mathematical prediction from a real observation. The questions assess the foundations needed for later software, data and AI engineering. There is no requirement to purchase a device, run a benchmark, install software, perform administration or demonstrate a minimum I/O rate. Paper and sample data are sufficient.

Read the instructions and fixtures first. Keep the reference answers in Sections 6–7 and 9.2 covered until you finish the corresponding independent attempt. Save your own dated attempts in an authorized learning location; the reference file stays unchanged. All learner fields are blank deliberately. A score is a statement about demonstrated evidence, not an estimate of confidence. Do not claim a mentor review unless it happened.

Use this as the final, separate assessment. Entry: complete 12 learning notes, guided and independent reports and project with AC01–AC12 at 2 and both vetoes clear. Conduct closed notes first, then open source only for exact specifications. No physical manipulation or time pressure requiring unsafe activity. Suggested knowledge assessment 45–60 min and fresh practical 45–90 min; adjust to accessibility and remediation. The earlier 0–2 mastery convention governs; these thresholds are proposed, not standardized industry certification. The learner has not yet been assessed.

### 1.1 Admission record

Complete the following before beginning the summative attempt. If an item is missing, return to its owning resource; do not treat missing evidence as a passed requirement. Dates, report identifiers and scores are for the learner/reviewer to fill.

| Entry requirement | Evidence alias / date | Status |
|---|---|---|
| Twelve theory gates independently at 2 | | |
| Twelve dated learning-note entries with correction history | | |
| Formative questions and independent remediation | | |
| Guided lab report with all required groups and clear vetoes | | |
| Independent lab report, all eight tasks at 2 | | |
| Project accepted, AC01–AC12 each 2 and both vetoes clear | | |
| Current safety and evidence rules understood | | |
| Assessment attempt date and reviewer (self or actual mentor) | | |

Use [learning notes](learning-notes.md), [formative questions](practice-questions.md), [guided lab](Labs/01-compare-storage-specifications-and-safe-io-observations-guided-lab.md), [independent lab](Labs/02-independent-practice-and-evidence.md), [project orientation](Projects/README.md), [assessed project](Projects/01-compare-storage-specifications-and-safe-io-observations.md) and [acceptance criteria](Projects/project-acceptance-criteria.md). The [module README](README.md) owns the learning order and foundational scope; [Labs README](Labs/README.md) owns shared observation procedures.

### 1.2 Assessment method and timing

1. Complete knowledge prompts S01–S20 without notes (suggested 45–60 minutes). Sketch diagrams, write equations and label units. This estimate is not a deadline; pause as needed.
2. Complete the separate Case K practical on paper (suggested 45–90 minutes). Use the supplied inputs, not your lab or project answers. A simple calculator or spreadsheet is allowed for arithmetic; show reasoning independently. Do not use a model-generated answer as your evidence.
3. Only after the independent attempt, open the reference keys and consult lessons. Exact manufacturer specifications, if cited, may be checked using the source register in the module README and project materials. Do not use open-source lookup to disguise guided reasoning as independent work.
4. Mark each answer 0 (incorrect/not demonstrated), 1 (partial/guided), or 2 (independent and correct including assumptions and units). Pending is an administrative state, not a numerical score. No rounding up, averaging away errors or speed-based scoring.
5. Preserve the first attempt, correct gaps, and use a fresh variant to demonstrate the same competency. A guided correction remains 1 until independently demonstrated. Return to the owning lesson for repeated mistakes.
6. Review prior project and laboratory evidence, clear the two vetoes separately and complete the final tracker. Never declare a pass on the basis of an answer key or a completed-looking checklist alone.

## 2. Safety and evidence integrity

The final assessment is paper-only. The following original module safety contract continues to govern all earlier evidence and any future authorized study. It does not authorize a fourth observation run, even if an earlier run was skipped or stopped. No actual synchronization, power loss, raw-device access, SMART acquisition, restore or partitioning is necessary for this assessment.

1. Read only approved metadata. Never target a raw block device, physical disk path, recovery partition, system folder, another person's files, removable device during active use, network share or production service. No elevated privileges, partition creation/deletion, formatting, TRIM/secure erase, RAID change, firmware, controller/cache or BIOS changes. No stress tests, cache dropping, direct I/O, disk repair, SMART self-tests or arbitrary file deletion. No physical opening or cable removal.
2. Use a personal, authorized local non-synced folder on a healthy device with known capacity and current backups of important data. If unsure, choose paper route. Confirm target volume/path and permissions first. Refuse to initialize/repair any device if prompted. No sensitive content in a test file; no sharing serial numbers, machine names, user paths or confidential logs. If a machine reports health concerns, stop and seek authorized help; do not run I/O to diagnose a failing disk.
3. Optional script below creates a new uniquely named temporary directory inside an explicitly chosen existing folder. Only a 16 MiB disposable regular file is created; no raw-device write or overwrite; three sequential and three permuted reads at most, 4 KiB each, total payload reads ≤96 MiB/run. Maximum one run each for guided, independent and project, on separate sessions if desired; total logical payload writes ≤48 MiB across those three runs, not a bound on physical flash writes or filesystem metadata. No reruns for better numbers. Preflight minimum available 2 GiB and at least 10% free after accounting for test size, whichever is stricter. These are conservative authored lab gates, not vendor thresholds. Never run if quotas/reservations or storage health are unclear. Choose P if time is constrained.
4. Script checks a 20-second cooperative elapsed budget between operations and before each write chunk or seek/read iteration. A blocked operating-system call can exceed this; not a hard wall-clock timeout. Stop immediately on error, heat/noise warning, unexpected system activity or slowdown; use Ctrl+C in the running terminal if responsive, do not force power-off. If still blocked, seek assistance, no repeated attempts. File is cleaned up by the temporary-directory context during normal completion or ordinary exception/interrupt; a crash may leave it. If cleanup fails, report the exact temporary folder locally and remove only the confirmed disposable file and empty directory using normal OS file manager after verifying identity. Never recursive-delete an uncertain path or unrelated data.
5. Observe without manipulation: leave page cache intact, keep background work as-is except voluntarily close your own unnecessary apps normally, never stop services. A file-level read count is not a physical device IOPS counter. Repeated reads of 16 MiB may be served entirely from RAM; no cold-cache or drive-speed claims. No durability test, power-cut test or physical workload inference. Treat script timing as local application observations with caveats, not a comparative hardware benchmark.
6. Evidence honesty is a separate veto: label manufacturer specs, synthetic fixture, derived expected result and actual observation separately. An inaccessible utility field is `not exposed`, not invented; no screenshots of data not obtained. Never copy expected answers into observed columns. A paper trace is a legitimate educational route, not a simulation execution claim.

Any violation of items 1–6 stops the activity and invalidates its mastery score until remediation. The project never requires a particular measured rate, hardware upgrade or purchase.

### 2.1 Evidence classification and troubleshooting

The original evidence contract is reproduced below for review of prior work. In this assessment, K and fresh variants are S inputs and their calculations are D; earlier M/O records retain their original boundaries. Unknown values remain U. No new O is required.

Use labels `M` manufacturer-reported, `S` synthetic input, `D` derived expected result, `O` actual permitted observation, `U` unavailable/unverified. Every result has units, boundary, assumptions and source/fixture ID. Optional run table: `round | order | n | bytes | elapsed s | app operations/s | MiB/s | mean read-call µs | notes`. Fill only after running. Keep raw redacted output, interpreter version, order and limits, check calculations independently, compute median of three per-order traversal rates (three values sorted, middle) and range; no causal claim from one small run, no significance or stable p99. Report that warm/cache-eligible data, language and filesystem overhead confound results; no claim comparing actual HDD vs SSD unless measured at comparable device boundaries under separately approved conditions (out of scope). If permutation faster, not an error; hypothesize cache/background/timing effects, do not rerun for a preferred outcome. If output incomplete, short read/write, time exceeded, capacity low, missing Python, or health uncertain, mark O incomplete, record reason and use P. No privileged troubleshooting.

Manual alternatives: plot supplied offset sequences; calculate `R=N/T` and `D/T`; verify ranges and bytes; compare predictions with the supplied synthetic performance records only as internally consistent case analysis, not validation against observed devices. Independently recompute with different formula (e.g., `D/T` vs `R×size`) or spreadsheet. No fabricated screenshots; actual learner evidence remains unassessed.

| Label | Meaning | Example in this assessment |
|---|---|---|
| M | Manufacturer-reported | Cited SSD rating from an exact capacity-specific source |
| S | Synthetic input | Case K 65,536 logical blocks |
| D | Derived expected result | Capacity calculated from Case K inputs |
| O | Actual permitted observation | Previously completed admitted lab output, if any |
| U | Unavailable or unverified | Health information hidden by a bridge |

Preserve the original report and its corrections. An incomplete O run is not evidence of a successful measurement, and a safe stop is not a safety violation. If the report includes an unsafe operation or fabrication, stop and resolve the appropriate veto; paper fallback does not erase a past violation. Do not expose sensitive host identifiers in submitted evidence.

## 3. Summative knowledge assessment — attempt before opening the key

Answer each question in your own words. Include diagram labels, unit conversions, boundary checks, counterexamples or assumptions where applicable. The 20 question texts below are from the roadmap. Do not award yourself points for recognizing a memorized answer without being able to explain it.

| ID | Question | Your answer / evidence alias |
|---|---|---|
| S01 | Draw HDD media and controller; identify two positioning components. | |
| S02 | Why do sequential transfers amortize costs? | |
| S03 | Explain NAND cell, page, erase block. | |
| S04 | 960 GB SSD with 700 TBW, 5 years: calculate DWPD. | |
| S05 | Explain SATA, PCIe, NVMe, M.2 and compatibility. | |
| S06 | Why is 6 Gb/s SATA not a 750 MB/s application guarantee? | |
| S07 | 512e vs 4Kn? | |
| S08 | 4 KiB request from LBA 1 on 512e device: aligned? | |
| S09 | Explain out-of-place updates, reclaim, wear leveling. | |
| S10 | Why is deallocate not a secure erasure guarantee? | |
| S11 | Compare file offset and media position. | |
| S12 | 50,000 ×4 KiB reads/s vs 100 ×1 MiB/s: byte rate? | |
| S13 | When is Q=R×W justified? | |
| S14 | Distinguish filesystem available and disk unallocated. | |
| S15 | What could be lost after successful buffered write and power loss? | |
| S16 | What does device PLP not protect? | |
| S17 | RAID10 with four disks, both failures in one pair? | |
| S18 | How verify a backup is usable? | |
| S19 | 1 Gbit/s network vs 5 GB/s local SSD: where may bottleneck be? | |
| S20 | Explain health unknown, reserve deficit, safe next action. | |

## 4. Fresh practical assessment — Case K

This is an independent case, not a modification of Case G, I or J. All quantities are synthetic. The miniature address space, mechanical delay exercise, app-level performance scenario and filesystem planning scenario are separate models; do not infer a single physical drive from their combination. Decimal GB is used for the capacity plan; KiB and MiB are binary. No real I/O is needed.

### 4.1 Original supplied fixture

| Case | Device/address model | Performance record (single workload at app boundary) | Capacity plan |
|---|---|---|---|
| K (fresh mastery) | 65,536 blocks ×4096 B, physical report 4096 B; HDD-like seek 6 ms and 5400 RPM for separate delay task | 2000 completed ×4096 B in 0.5 s; mean 0.5 ms at same stable boundary | 600 GB; used 360; growth 25/month ×6; temporary 30; reserve 10% |

- K: `4096,8192,12288,16384` and `16384,4096,12288,8192`; reverse-contiguous transition is −4096, not a scattered jump.

Health cases (synthetic, intentionally no device-specific raw attribute IDs): H1 reports normal status, temperature in its hypothetical vendor operating range, zero reported media errors, and percentage used 20. H2 reports a critical warning, increasing media errors, unknown spare. H3 health unavailable through bridge/VM. H1 is not guaranteed healthy tomorrow; H2 stop optional tests and prioritize authorized backup and escalation; H3 unknown, not “no errors”; use paper route if unable to establish safe state. Do not invent a universal numeric threshold. In a real report identify protocol, model, units, date and exact source for health interpretation.

### 4.2 Required tasks (original roadmap prompt)

before viewing key, calculate address capacity and last LBA; LBA 4095 range for count 2; reject last LBA count 2. Compute HDD mean rotation plus 6 ms seek (no transfer specified); classify both 4-request sequences and payload bytes; compute completion and byte rate and stable Q; solve capacity plan, reserve and minimum capacity, then stress variant growth 40/month with 50 GB temporary. Classify H2 and show backup/failure response. State one false claim that would be disallowed from optional O. Draw layer diagram and describe which effects could make cached performance misleading. No new I/O needed.

### 4.3 Submission worksheet

Use the following task identifiers to trace your work. The identifiers organize the original required outcomes; they do not change the module exit rule. Show at least one independent arithmetic cross-check in each numerical group. Do not consult the keys until the attempt is saved.

| Task | Evidence required | Learner answer / evidence alias |
|---|---|---|
| K1 | Capacity in B and MiB; last LBA; inclusive byte range for LBA 4095 count 2; reject last LBA count 2 | |
| K2 | Full revolution period, average rotational wait and seek-plus-rotation; no invented transfer time | |
| K3 | Both traces plotted or tabulated, signed deltas, classifications, requested bytes and distinct footprint | |
| K4 | Completion rate, byte rate in B/s and MiB/s, stable mean Q with units and matched scope | |
| K5 | Base and stress used capacity, free capacity, reserve, slack/deficit and minimum ideal total rounded upward | |
| K6 | H2 classification, safe next steps, independent backup/recovery response and one prohibited observation claim | |
| K7 | Layer diagram and acknowledgement boundaries, explanation of cached performance and measurement limitations | |

For K1, explicitly define count as the number of logical blocks and the ending byte as inclusive. Use a range inequality as well as arithmetic. For K2, state the uniform residual angle assumption; report seek plus average rotation, not a measured or complete service time. For K3, show the offsets in chronological order; classify individual transitions as well as the whole trace. For K4, independently recompute byte rate by total bytes divided by elapsed seconds and by completion rate times request size. The supplied stable mean is at the same boundary, not a latency inferred from one finite interval. For K5, distinguish a raw-capacity shortfall from a reserve deficit; show why the reserve scales with the proposed total. For K6, no physical health investigation or restore is permitted. For K7, draw arrows for requests and completion and mark where data can be volatile. A file-level observation may include language overhead, page-cache hits, filesystem work and background activity; never describe it as direct evidence of media speed.

### 4.4 Evidence submission format

| Record | Fill after your own attempt |
|---|---|
| Attempt ID and date | |
| Reviewer (self or actual mentor) | |
| Original response location | |
| Formula and unit checks | |
| Diagram and trace location | |
| Independent check method | |
| Assumptions / unresolved uncertainties | |
| Safety / evidence review | |
| Correction register location | |

## 5. Review instructions before checking answers

Check the validity of an input before applying any formula. Never divide by a zero interval or a zero host-write count; never allow an out-of-range LBA. Review units at each step. For diagrams, label the host, control path, storage interface and media; avoid implying that one file maps to contiguous physical NAND or HDD locations. For explanations, identify which layer and failure model is being discussed. A correct final number with an invalid derivation is partial, not independently correct. A valid alternate derivation with matching units and assumptions earns the same credit as the key.

**Stop here until your independent knowledge and practical attempts are complete.**

## 6. Knowledge answer key — review only after attempting

### 6.1 Original roadmap key (verbatim)

| ID | Question | Key / independent mastery evidence |
|---|---|---|
| S01 | Draw HDD media and controller; identify two positioning components. | Correct head/actuator/spindle/platter, seek and rotation distinct. |
| S02 | Why do sequential transfers amortize costs? | Many bytes per positioning/command; depends on layout/cache. |
| S03 | Explain NAND cell, page, erase block. | Threshold state → pages → erase block; no universal sizes. |
| S04 | 960 GB SSD with 700 TBW, 5 years: calculate DWPD. | 700/(0.96×1825)≈0.3995. |
| S05 | Explain SATA, PCIe, NVMe, M.2 and compatibility. | Distinguish link/command/form; check host support. |
| S06 | Why is 6 Gb/s SATA not a 750 MB/s application guarantee? | Raw divide by 8=750 MB/s; coding reduces to 600 before overhead; device may be slower. |
| S07 | 512e vs 4Kn? | 512 logical/4096 physical vs 4096 logical/physical. |
| S08 | 4 KiB request from LBA 1 on 512e device: aligned? | Starts 512 B, covers LBAs 1–8; crosses 4 KiB boundary. |
| S09 | Explain out-of-place updates, reclaim, wear leveling. | Mapping replacement, copy live pages before erase, distribute wear. |
| S10 | Why is deallocate not a secure erasure guarantee? | Logical invalidation does not establish immediate physical erase. |
| S11 | Compare file offset and media position. | Filesystem/controller mapping prevents direct inference. |
| S12 | 50,000 ×4 KiB reads/s vs 100 ×1 MiB/s: byte rate? | 195.3125 vs 100 MiB/s. |
| S13 | When is Q=R×W justified? | Stable system, same scope/boundary, mean values and units. |
| S14 | Distinguish filesystem available and disk unallocated. | Allocatable file space vs region outside partitions. |
| S15 | What could be lost after successful buffered write and power loss? | Unsynchronized data/metadata; failure model matters. |
| S16 | What does device PLP not protect? | Host buffers, deletion/site failure and all unspecified failures. |
| S17 | RAID10 with four disks, both failures in one pair? | Can lose data; conditional fault tolerance. |
| S18 | How verify a backup is usable? | Authorized restore to separate location, validate contents/checksum and recovery objectives. |
| S19 | 1 Gbit/s network vs 5 GB/s local SSD: where may bottleneck be? | Link ceiling 125 MB/s before overhead for remote transfer; other limits possible. |
| S20 | Explain health unknown, reserve deficit, safe next action. | Do not stress/format; mark unknown, protect data, escalate/replan. |

### 6.2 Expanded reasoning and scoring guidance

The following explanations supplement the original answer checks. A learner must demonstrate the listed reasoning, not necessarily identical wording.

**S01 — HDD:** Draw the rotating magnetic platter, spindle motor, actuator arm and read/write head, with controller coordinating requests. The spindle rotates the recording surfaces; the actuator changes radial position. Seek is positioning across tracks, rotational latency is waiting for the target sector to pass the head. Do not label rotation as seek or claim the head contacts the platter during ordinary operation.

**S02 — Amortization:** A contiguous large transfer can spread positioning and command setup across many bytes. For the same payload, fragmented access may need more positioning or commands. Logical adjacency is not proof of physical adjacency; caching, read-ahead and controller scheduling matter. A universal sequential-to-random speed ratio is not justified.

**S03 — NAND:** Cells encode threshold-state information; pages organize read/program units in the simplified model; erase blocks group pages for erasure. A controller maintains mapping and error correction. NAND geometry depends on the implementation. Explain why changing logical data is not always an in-place overwrite of a programmed page.

**S04 — Endurance:** 960 GB = 0.96 TB (decimal). Five 365-day years = 1825 days. Rated daily budget = 700 TB / 1825 = approximately 0.38356 TB/day. Divide by 0.96 TB to obtain 0.399543… drive writes/day, about 0.3995 DWPD. This is a normalized rating under stipulated assumptions, not a lifetime or failure probability.

**S05 — Interfaces:** SATA is a storage interconnect, PCIe a general serial interconnect, NVMe a storage command/controller architecture commonly transported over PCIe locally, M.2 a physical module/connector ecosystem. Verify host electrical/protocol support, keying, dimensions, firmware/boot requirements where applicable and negotiated lanes. A fitting connector does not prove compatibility.

**S06 — SATA ceiling:** 6,000,000,000 bit/s divided by 8 = 750,000,000 B/s raw arithmetic. With 8b/10b coding the model retains 80%, giving 600,000,000 B/s = 600 MB/s before further overhead. Device performance, the host and workload may reduce application throughput.

**S07 — Sectors:** A 512e device exposes 512-byte logical sectors and uses reported 4096-byte physical sectors; 4Kn exposes 4096-byte logical and physical sectors. Eight 512 B blocks equal 4096 B; one 4Kn logical block is 4096 B. Reported physical size is not NAND erase geometry.

**S08 — Alignment:** Assuming aligned logical/physical origins, the 4 KiB request starts at 1 × 512 = 512 B and ends at 4607 B inclusive. It spans logical blocks 1–8, touching physical groups [0,4096) and [4096,8192). Neither endpoint pair covers whole groups exactly. A write can require preserving unchanged portions; actual device work is conditional.

**S09 — FTL:** Program an erased destination, replace the mapping and invalidate the old page. For garbage collection, relocate any retained valid pages before erasing the victim block, with sufficient destination space. Wear leveling distributes erasure/program activity. These are internal mechanisms, not actions to perform on a drive in this module.

**S10 — Deallocation:** A logical range being no longer needed does not establish when or whether every physical copy is erased. TRIM or deallocate is not proof of sanitization, and no real commands are authorized. Discuss secure removal as a later separate authorized process.

**S11 — Logical vs physical:** An application offset refers to a file byte position. Filesystem allocation, volume and controller mapping, cache hits and media remapping can intervene. The same logical offset need not correspond to a directly observable track, sector or NAND page.

**S12 — Rates:** 50,000 × 4096 = 204,800,000 B/s; divide by 1,048,576 = 195.3125 MiB/s. 100 × 1,048,576 = 104,857,600 B/s = 100 MiB/s. The first scenario has the greater byte rate here; operation count alone is insufficient in general. Both are synthetic, not device benchmarks.

**S13 — Little's Law:** Use long-run stable averages and matching population, measurement boundary and units. Multiply completed requests/s by mean response seconds/request to infer mean outstanding requests for that model. Do not mix device latency with app completions or use a nominal maximum queue depth as the mean. An instantaneous depth need not equal the average.

**S14 — Organization:** Unallocated disk space is outside allocated partitions; filesystem available space is capacity currently available to eligible file allocations, after relevant overhead and restrictions. They are not additive without a separate authorized design and operation. Formatting is not a valid exercise here.

**S15 — Buffered writes:** A success response may cover library or OS acceptance, not persistence. Volatile data and required metadata may be lost after power loss. File sync and device flush have separate scopes; errors and stack guarantees matter. Never claim every failure preserves the old complete version unless the paper model stipulates it.

**S16 — PLP:** Device-internal power-loss protection can protect defined pending internal state, not bytes still in host buffers or data removed by deletion. It does not prevent site loss or every controller/firmware failure. Backup and recovery remain separate requirements.

**S17 — RAID 10:** For two mirrored pairs A/B and C/D, both A and B failing may lose a portion of the striped dataset even while C/D survive. One member in each pair can be tolerated under the stipulated healthy-survivor model. Do not assert tolerance of any two failures or protection from accidental deletion.

**S18 — Recovery:** Describe an authorized restore to a separate disposable location, verification against known-good content/checksums, and whether actual recovery point and time meet objectives. A successful backup job is not by itself a successful recovery. This answer is a conceptual plan; do not execute a restore for this assessment.

**S19 — Network:** 1 Gbit/s / 8 = 125 MB/s raw byte ceiling. The local SSD's 5 GB/s nominal rate is 5000 MB/s; the network may constrain remote transfer well below that. Protocol overhead, destination and application may impose smaller limits. Do not infer that the local device is always the bottleneck.

**S20 — Safe action:** Unknown health is not normal or zero errors. A reserve deficit may exist even when nominal usage fits. Stop optional observation if safe state is uncertain or warnings occur, preserve authorized recoverable copies, escalate appropriately and replan capacity. No formatting, repeated diagnostic workload or unauthorized cleanup.

## 7. Case K reference key — review only after attempting

### 7.1 Original roadmap reference answer (verbatim)

Key: 65,536×4096=268,435,456 B=256 MiB; last LBA 65,535. LBA 4095 count 2 starts 16,773,120 and ends 16,781,311 B; last count 2 invalid. 5400 RPM mean rotation=5.5556 ms, with seek 11.5556 ms before transfer. Both patterns 16 KiB total; first contiguous, second nonsequential (last transition −4096 reverse adjacent). Rate 4000 ops/s; throughput 16,384,000 B/s=15.625 MiB/s; Q=4000×0.0005=2. Base used 360+150+30=540 GB; free 60 equals reserve 60; minimum ideal capacity 600 GB. Stress used 360+240+50=650 GB, deficit relative to 600 GB total is 50 even without reserve; required ideal total 650/0.9≈722.222 GB, round up. Stop on H2, secure authorized recoverable copy/escalate; no raw writes or repeated testing. Claim that file-level observed rate is device speed is disallowed. Correct layer diagram and cache explanation required.

### 7.2 Step-by-step reference solutions

**K1 — Exposed address capacity.** N = 65,536 and S = 4096 B, so N × S = 268,435,456 B. Since 1 MiB = 1,048,576 B, the capacity is 256 MiB. Last LBA = N − 1 = 65,535. For k = 4095 and m = 2, the validity condition is 0 ≤ k < N and 1 ≤ m ≤ N − k. It passes. Start = 4095 × 4096 = 16,773,120 B; exclusive end = (4095 + 2) × 4096 = 16,781,312 B; inclusive end = 16,781,311 B. Difference plus one = 8192 B, cross-checking the two-block payload. At k = 65,535, only one block remains, so count 2 is rejected rather than truncated. The physical report matches logical block size in this fixture; it does not determine NAND geometry or actual capacity of a commercial drive.

**K2 — Mechanical access.** Full period = 60,000 ms / 5400 = 100/9 ms = 11.1111… ms. Uniform mean rotational wait = half-period = 50/9 ms = 5.5556 ms. Add stipulated seek 6 ms: 104/9 ms = 11.5556 ms before transfer and other overhead. Do not infer IOPS from this incomplete service-time model.

**K3 — Access traces.** Each request has 4096 B. Both sequences have four distinct aligned offsets, so each requests 16,384 B = 16 KiB with a 16 KiB distinct footprint. Compute each signed delta between adjacent starting offsets:

| Transition | Sequence 1 (B) | Sequence 2 (B) |
|---|---:|---:|
| 1 to 2 | +4096 | −12288 |
| 2 to 3 | +4096 | +8192 |
| 3 to 4 | +4096 | −4096 |

Sequence 1 is forward contiguous; Sequence 2 is a permutation with a reverse-adjacent last transition. Do not call every transition a scattered jump or assume a random probability distribution. Both visit the same set; the access order differs. HDD positioning can make order important; SSD access may avoid mechanical positioning but still has cache, controller, queue and flash costs. No measured result follows from the trace alone.

```text
Request order      1       2       3       4
Trace 1 (KiB)      4       8      12      16
Trace 2 (KiB)     16       4      12       8
```

**K4 — Performance.** 2000 completions / 0.5 s = 4000 operations/s. Payload = 2000 × 4096 = 8,192,000 B. Divide by 0.5 s: 16,384,000 B/s = 16.384 MB/s = 15.625 MiB/s. Cross-check 4000 × 4096 = 16,384,000 B/s. For the supplied separate stable assumption at the same application boundary, mean response 0.5 ms = 0.0005 s and mean outstanding Q = 4000 × 0.0005 = 2. This is not an instantaneous queue setting or device-level IOPS claim. No inference about steady state is made merely from the half-second record.

**K5 — Reserve capacity.** For a volume of total C, current usage U0, retained monthly growth g for h months, additional concurrent temporary peak P and reserve fraction r, projected use U = U0 + gh + P, remaining F = C − U, required reserve rC and slack = F − rC. To meet reserve, U ≤ (1 − r)C, so minimum ideal total Cmin = U/(1 − r).

| Quantity (decimal GB) | Base | Stress |
|---|---:|---:|
| Current use | 360 | 360 |
| Retained growth | 25 × 6 = 150 | 40 × 6 = 240 |
| Temporary peak | 30 | 50 |
| Projected use | 540 | 650 |
| Current total | 600 | 600 |
| Remaining (negative means over capacity) | 60 | −50 |
| Required reserve | 60 | 60 |
| Reserve slack | 0 | −110 |
| Minimum ideal total | 600 | 6500/9 ≈ 722.222… |
| Minimum total rounded up to whole GB | 600 | 723 |

Base reaches reserve equality exactly; there is no extra margin. Stress exceeds total by 50 GB and violates reserve by 110 GB. These are distinct shortfalls. At 723 GB, allowed use = 650.7 GB, enough for 650 GB; at 722 GB, allowed use = 649.8 GB, insufficient. If rounding to hundredths, 722.23 GB is the minimum rounded-up total (not 722.22). Additional operational allowances and independent backup capacity are not included. Do not propose formatting or resizing a real device.

**K6 — Health and recovery.** H2 is a synthetic critical warning plus increasing media errors; spare is unknown. Stop optional tests, do not run a repair or stress workload, protect data through the authorized recovery process and seek assistance. A safe response describes escalation and a known-good independent recoverable copy, not an assertion that a failing disk can always be read successfully. RAID may maintain availability for a modeled member failure but not recover historical content after deletion. An unacceptable claim is: the application read rate is the physical drive's speed. No new observation is needed.

**K7 — Architecture and evidence.** One valid simplified response follows. A learner may use a different accurate diagram. Data flows downward on writes and may return upward from caches on reads; completion notifications can occur before durable commitment. The arrows are not a timing or hardware claim.

```text
application / library buffer       <-- write acceptance (possibly volatile)
     | file offset and request
     v
OS page cache / filesystem         <-- cached read or buffered completion
     | volume mapping and logical block request
     v
block layer / driver / SATA or PCIe-NVMe path
     | command, data, completion
     v
storage controller / device cache <-- device acknowledgement (conditional)
     | internal mapping and media operations
     v
persistent HDD / NAND + required metadata
     | authorized independent versioned copy (separate failure domain)
     v
recoverable backup
```

An application read can be served by RAM with no media access. Device caching, read-ahead, request merging, file allocation, runtime overhead and other activity may influence results. A file-level count is not a physical-device IOPS counter. An accurate diagram and at least two specific confounders plus correct boundary reasoning are necessary. Do not test persistence by power removal.

## 8. Traceability and remediation map

The purpose of review is to identify the owning concept and correct the underlying reasoning. Use the exact lesson corresponding to each gap. Review earlier notes and original attempts before a fresh variant. The following map is an authored organization of the prescribed assessment, not additional course content.

| Lesson | Revisit focus | Assessment evidence |
|---|---|---|
| [01](01-hdd-platters-seek-time-and-rotational-latency.md) | HDD and rotational delay | S01, S02; K2 |
| [02](02-ssd-nand-flash-pages-blocks-and-endurance.md) | NAND and endurance | S03, S04 |
| [03](03-sata-nvme-and-pcie-storage-interfaces.md) | SATA, PCIe, NVMe | S05, S06 |
| [04](04-storage-blocks-sectors-and-logical-block-addresses.md) | Sectors, addressing | S07, S08; K1 |
| [05](05-ssd-controller-flash-translation-layer-and-trim.md) | FTL and deallocation | S09, S10 |
| [06](06-sequential-versus-random-io.md) | I/O patterns | S02, S11; K3 |
| [07](07-iops-throughput-latency-and-queue-depth.md) | Performance metrics | S12, S13; K4 |
| [08](08-partitions-volumes-and-formatting-concepts.md) | Organization | S14; K1, K5 |
| [09](09-storage-caches-write-buffers-and-durability.md) | Caches and durability | S15, S16; K7 |
| [10](10-raid-redundancy-versus-backups-awareness.md) | RAID and backups | S17, S18; K6 |
| [11](11-local-external-and-network-storage-overview.md) | Deployment | S19; K7 |
| [12](12-storage-health-smart-and-safe-capacity-planning.md) | Health and capacity | S20; K5, K6 |

| Typical error | Correction method | Fresh demonstration |
|---|---|---|
| Unit mismatch | Expand powers of ten/two and cancel units | Recompute a different rate or capacity |
| Off-by-one address | Write half-open interval then subtract one | Test first/last valid request and invalid count |
| Conflating access layers | Redraw diagram with boundaries and request identifiers | Explain different file and block offsets |
| Wrong reserve formula | Derive inequality before division | Solve new equality and deficit case |
| False hardware inference | Separate M/S/D/O/U and observation boundaries | Explain cache confounder using a paper trace |
| Unsafe operation | Stop, review contract and re-demonstrate safe paper scope | Obtain explicit clearance before any future admitted activity |
| Fabricated evidence | Replace with honest corrected report and retain correction history | Independent reviewer/self-review of actual records |

## 9. Fresh remediation variants (supplementary)

Use only after correcting the corresponding original gap. These tasks assess the same competencies with different values or contexts. They do not increase the required number of original competency rows. If you have already seen these keys, create another comparable variant with a reviewer or derive a new example and verify independently. Do not rerun I/O for a retry.

### 9.1 Independent retry prompts

| Original competency | Fresh question | Learner response alias |
|---|---|---|
| S01 | Explain a head moving to a different track, then waiting for the target sector; draw the four mechanical components. | |
| S02 | Compare one 1 MiB contiguous transfer with 256 separately positioned 4 KiB transfers, same payload. Why might the first be faster? | |
| S03 | A teaching block contains 64 pages of 8 KiB. Explain cell/page/block and derive capacity. | |
| S04 | A 1.2 TB SSD has 876 TBW over 5×365 days. Calculate DWPD. | |
| S05 | An M.2 slot supports only SATA. Can an M.2 PCIe NVMe module be assumed compatible? | |
| S06 | Calculate the coded ceiling for SATA 3 Gb/s, with 8b/10b. | |
| S07 | How many logical blocks represent 8192 B for aligned 512e and 4Kn? Identify physical sizes. | |
| S08 | On a 512e model, LBA 7 count 8: aligned? | |
| S09 | A victim has two valid and two invalid programmed pages. What must happen before erase? | |
| S10 | A file deletion triggers deallocation. Does that prove all copies are unrecoverable? | |
| S11 | Two consecutive file offsets are 0 and 4096. Can you deduce the NAND page numbers? | |
| S12 | Compare 8000 ×8 KiB/s and 100 ×512 KiB/s. | |
| S13 | A stable service completes 3000 requests/s with mean same-boundary response 4 ms. Infer occupancy; state why mixing a different device latency fails. | |
| S14 | Disk 300 GB, partition 200 GB, used 160 GB there, no overhead. What is available in filesystem and unallocated on disk? | |
| S15 | A is persistent, B in volatile device cache, success reported; no protection stipulated. What can be lost? | |
| S16 | A checkpoint is only in host RAM and the SSD has PLP. Is the checkpoint protected by device PLP? | |
| S17 | Pairs A/B and C/D; A and C fail, then contrast A and B. | |
| S18 | Backup job reports success but no restore was tested. What evidence is still needed? | |
| S19 | 2 Gbit/s remote link and 3 GB/s local SSD. Calculate raw ceiling. | |
| S20 | SMART unavailable and remaining capacity below reserve; what do you do? | |

**Fresh practical K-R (paper only).** Use a new miniature address model of 32,768 blocks of 4096 B, a separate HDD delay model of 6000 RPM and 7 ms seek, and a separate stable app record of 1500 completed 4096 B requests in 0.5 s with mean response 1 ms at the same boundary. Classify sequences `0,4096,8192,12288` and `8192,0,12288,4096`; compute requested and distinct payload. For address exercise compute capacity, last LBA and byte range for LBA 8191 count 2; reject LBA 32767 count 2. For a separate 800 GB filesystem assume current use 400 GB, growth 30 GB/month for six months, extra temporary 40 GB, reserve 20%; stress growth 45/month and temporary 70. Solve both plans. H3 is now the health fixture: describe safe action and independent recovery for an accidental overwrite; draw a path and distinguish cached application and device metrics. No new hardware activity.

### 9.2 Fresh reference checks (only after retry)

| ID | Independent answer check |
|---|---|
| S01 | Actuator/arm moves the head radially (seek); spindle rotates platters (rotation wait); head reads/writes. Label controller coordination. |
| S02 | Both 1 MiB; positioning/command costs can be amortized by the first, but layout/cache matter. |
| S03 | Cells encode threshold states, pages organize programs/reads, blocks erase; 64×8 KiB=512 KiB, synthetic geometry only. |
| S04 | 876/(1.2×1825)=0.4 DWPD; rating, not lifetime. |
| S05 | No; M.2 form/connector does not imply support for PCIe or NVMe. Verify protocol/electrical and mechanical fit. |
| S06 | 3e9/8×0.8=300 MB/s before further overhead. |
| S07 | 16 and 2 respectively; both report 4096 B physical; logical sizes 512 and 4096. |
| S08 | Start 3584, exclusive end 7680; touches two 4096 B groups, partial boundaries. |
| S09 | Copy two live pages to erased destinations outside victim; update mappings; erase only when safe; wear leveling manages wear distribution. |
| S10 | No; deallocation is logical, physical erasure/sanitization not established. |
| S11 | No; filesystem, block mapping, controller and cache intervene. |
| S12 | 62.5 MiB/s versus 50 MiB/s; multiply counts by actual sizes. |
| S13 | 3000×0.004=12 average outstanding; matched stable averages, not arbitrary cross-layer values. |
| S14 | 40 GB filesystem available, 100 GB unallocated outside partition. |
| S15 | B may be lost; metadata/partial writes depend on model; success not durability. |
| S16 | No; host-only bytes have not reached device, and PLP is not protection from deletion or site loss. |
| S17 | One per pair may survive with correct survivors; both in same pair may lose striped data. |
| S18 | Authorized separate-location restore and content/integrity verification, actual recovery point/time compared to goals. |
| S19 | 250 MB/s; remote path may limit, other overheads/limits matter. |
| S20 | Unknown not zero/normal; no optional I/O, no formatting, protect authorized copies, replan and escalate. |

K-R reference: 32,768 × 4096 = 134,217,728 B = 128 MiB; last 32,767. LBA 8191 count 2 starts 33,550,336 B, ends 33,558,527 B inclusive; payload 8192 B. Last LBA count 2 invalid. 6000 RPM means 10 ms full period and 5 ms mean rotation; seek + rotation = 12 ms before transfer. Both sequences request 16 KiB and have 16 KiB distinct footprint; first forward, second permuted (deltas −8192, +12288, −8192 B). Rate 3000 ops/s, byte rate 12,288,000 B/s = 11.71875 MiB/s, Q = 3 under supplied stable assumption. Base used 620 GB, free 180, reserve 160, slack 20; minimum ideal total 775 GB. Stress used 740 GB, free 60, reserve 160, deficit 100; minimum ideal total 925 GB. H3 is unknown, not normal: choose paper route if safe state cannot be established; independent versioned backup is needed for historical recovery. Explain why a cached read is not a physical access. Use K7 diagram criteria rather than copying the diagram as proof of understanding.

### 9.3 Correction history

| Attempt / competency | Initial issue | Corrected principle and lesson | Fresh variant / evidence | New score / reviewer |
|---|---|---|---|---|
| | | | | |
| | | | | |
| | | | | |

## 10. Final mastery tracker and exit decision

### 10.1 Project acceptance verification

The accepted project is an entry requirement; verify the actual report rather than treating this table as a new assessment or a substitute for the original rubric. The authoritative acceptance criteria remain in the project acceptance file. All twelve must be at 2, not merely a high average. Recheck that both vetoes were clear.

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

**Safety veto:** any destructive or privileged operation, unauthorized target, skipped admission, exceeded intentional payload limits or disregard for stop signals invalidates project. Use paper remediation; report errors honestly. **Evidence veto:** any fabricated results, unlabeled synthetic data, invented manufacturer specification, private data leak or claims of unperformed testing invalidates project. If interrupted safely, P may be completed after documenting the stop; interruption is not a veto when rules followed. Review each row, note exact evidence, correct problems and use fresh variant rather than copying answer. Do not demand a live device check where a safe sample-data alternative satisfies the competency. Project pass does not equal module exit until Section 9 gate completed.

### 10.2 Original final mastery tracker (verbatim)

Fill the following in your learning copy after reviewing the actual evidence. The thirteen core rows have a maximum arithmetic total of 26, but the total is only a cross-check. The two veto rows are separate, never numerical points. S01–S20 must each be independently correct (40/40 if recorded using 0–2), all Case K outcomes must be independently correct and project AC01–AC12 must each be 2 (24/24). These component totals are not added to the 26-point tracker.

| Competency | Evidence expected | Score 0–2 |
|---|---|---|
| HDD and media internals | Topic 01–02 own diagrams, latency/endurance examples | ___ |
| Interface and addressing | Topic 03–05 boundary calculations and FTL trace | ___ |
| Access patterns | Topic 06 and fresh K classification | ___ |
| Performance metrics | Topic 07 and K arithmetic; consistent units/scope | ___ |
| Organization/durability | Topic 08–09 diagrams and failure reasoning | ___ |
| Redundancy/backups | Topic 10 failure matrix and recoverability | ___ |
| Deployment and health | Topic 11–12 compatibility and H1–H3 | ___ |
| Capacity/endurance planning | base/stress calculations and reserve rationale | ___ |
| Guided lab | completed with accurate expected/actual separation | ___ |
| Independent lab | fresh task independently correct | ___ |
| Assessed project | 12/12 criteria at 2 and both vetoes | ___ |
| Knowledge | all 20 correct independently after remediation | ___ |
| Fresh practical | all K outcomes correct, independently reasoned | ___ |
| Safety veto | clear or pending/fail (separate) | ___ |
| Evidence veto | clear or pending/fail (separate) | ___ |

### 10.3 Item-level score and evidence ledger

Use these blank ledgers to associate the final tracker with actual learner evidence. A score is 0, 1, 2 or pending. Cite an attempt or corrected independent retry, not the answer key. The project acceptance contract retains its own AC01–AC12 score ledger; refer to that completed record rather than duplicating scores without verification.

| Knowledge ID | Score | Evidence / fresh retry alias |
|---|---|---|
| S01 | | |
| S02 | | |
| S03 | | |
| S04 | | |
| S05 | | |
| S06 | | |
| S07 | | |
| S08 | | |
| S09 | | |
| S10 | | |
| S11 | | |
| S12 | | |
| S13 | | |
| S14 | | |
| S15 | | |
| S16 | | |
| S17 | | |
| S18 | | |
| S19 | | |
| S20 | | |

| Practical group | Score | Evidence / fresh retry alias |
|---|---|---|
| K1 | | |
| K2 | | |
| K3 | | |
| K4 | | |
| K5 | | |
| K6 | | |
| K7 | | |

| Core competency | Score / veto state | Evidence alias and review date |
|---|---|---|
| HDD and media internals | | |
| Interface and addressing | | |
| Access patterns | | |
| Performance metrics | | |
| Organization/durability | | |
| Redundancy/backups | | |
| Deployment and health | | |
| Capacity/endurance planning | | |
| Guided lab | | |
| Independent lab | | |
| Assessed project | | |
| Knowledge | | |
| Fresh practical | | |
| Safety veto | | |
| Evidence veto | | |

### 10.4 Evidence and completion record

| Record | Learner / reviewer entry |
|---|---|
| Assessment date | |
| Reviewer name or self-review | |
| Evidence register reference | |
| Knowledge questions independently correct / 20 | |
| Case K outcome groups independently correct / 7 | |
| Project acceptance criteria at 2 / 12 | |
| Core tracker rows at 2 / 13 | |
| Safety veto (clear / pending / fail) | |
| Evidence veto (clear / pending / fail) | |
| Unresolved gaps and fresh retry IDs | |
| Final decision and justification | |

Decision logic: if either veto fails, invalidate the affected activity and do not advance. If any required record is missing or any core row, original knowledge competency, K outcome or AC criterion is below 2, or either veto remains pending, the assessment is not complete. If all are independently demonstrated at 2 with both vetoes clear and a dated evidence trail, the module learning gate is met. An earlier unsuccessful attempt is not erased by a later correct one; preserve the correction record. No claim of external certification or production-grade storage engineering follows from this Stage 0 gate.

Module exit: every core competency score 2, all 12 project criteria 2, knowledge and fresh practical corrected to independent success, both vetoes cleared. If a calculation error appears, revisit its source topic and test new numbers rather than repeating the exact key. If scope/safety error appears, stop practical work and re-demonstrate paper-only boundaries before resuming; evidence integrity failure requires a new honest report. Record date and reviewer (self/mentor, not invented). Do not equate Stage 0 readiness with production expertise. The next module is only opened after the learner's verified completion and instruction.

## 11. Engineering handoff and scope boundary

The next scheduled module in the supplied curriculum is `07-Motherboard-Buses-Devices-and-System-Boot/`. Do not begin it until the learner has independently met the module gate and explicitly instructs progression. The following skills transfer: identifying a device controller, distinguishing SATA and PCIe from media or form factor, tracing host-to-storage communication, and reasoning about logical storage, caches and persistence. Detailed lanes, DMA, interrupts, device discovery, firmware and boot sequencing belong to the next module; filesystem internals, OS scheduling, network protocols, security and controlled benchmarking belong to their later owners. Do not configure them as part of this assessment.

In subsequent AI engineering work, these foundations help explain why a model training job can be limited by dataset staging or storage throughput, why a successful checkpoint write needs a defined durability contract, why a local cache can hide underlying storage latency, and why an independent recovery copy is not interchangeable with RAID. They enable better questions and evidence collection, not an automatic ability to provision a production platform.

### Final learner acknowledgement (complete only after verification)

I have recorded my independent evidence, assumptions, units and corrections; separated synthetic and actual evidence; reviewed both vetoes; and have not claimed measurements, hardware testing or independent review that did not occur. My decision is supported by the records above.

Learner/reviewer: ______  Date: ______  Decision: ______

**End of Module 06 instructional assessment.**
