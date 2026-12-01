# Assessed Project — Compare Storage Specifications and Safe I/O Observations

**Module:** `06-Storage-Devices-and-Data-Persistence/`  
**Parent:** C02 — Computer Hardware and Processor Architecture  
**Discipline:** Computer Fundamentals / Computer & Digital Foundation  
**Level:** Stage 0 — beginner integration of Topics 01–12  
**Version:** 1.0 — instructional project specification  
**Status:** Assignment and reference key; learner execution and mastery not assessed.

## 1. Purpose, prerequisites and success contract

This project integrates the entire module into a small, reproducible engineering assessment. You are not being asked to write a storage engine, configure infrastructure, purchase equipment, or demonstrate production performance. Your deliverable is your own engineering decision report. Use the project [orientation](README.md), the [acceptance contract](project-acceptance-criteria.md), your [learning notes](../learning-notes.md), and both completed laboratory reports. Keep the report separate from frozen instructional material. A handwritten worksheet, Markdown report or accessible equivalent is sufficient. No new official curriculum files are required.

Before beginning, confirm that each of Topics 01–12 and the guided and independent lab gates have been independently demonstrated at the required depth, that formative practice and corrections are complete, and that both safety and evidence vetoes are clear. Keep the independent Case I report available, but derive Case J from its own inputs. Reserve 3–5 hours including review, adjustable for accessibility. Time and observed throughput are not assessment thresholds. Read the acceptance criteria before planning but keep the reference answers covered until your independent attempt is recorded.

**Core:** explain and apply device architecture, capacity, address ranges, workload metrics, storage organization, durability, backups, health and planning. **Awareness:** interfaces, controller-managed flash, queueing, remote storage, recovery objectives and PLP. **Deferred:** actual provisioning, advanced RAID algorithms, filesystem implementation, database crash recovery, benchmark certification, production infrastructure design and advanced programming.

### 1.1 Original roadmap project specification (Section 8.2)

The following scenario, objectives and implementation sequence are reproduced from the supplied roadmap. Section 11 there refers to its source register; the required manufacturer links are supplied in Section 3 below. The exact numbers appearing in the prescribed steps are anchors, not a substitute for derivation. Record your own calculations and reasoning first.

**Scenario:** a small AI engineering team needs an active workspace for model artifacts and dataset staging, a larger archive, and a recoverable copy of important checkpoints. You are asked to produce an engineering assessment of storage choices, not provision infrastructure. Assume the team has local space constraints, a mixed scan/lookup workload, and must tolerate single-device loss and accidental deletion. Use the sourced devices M-H, M-S, M-N for comparative reasoning, not as an actual shopping list. No price claims. Case J provides independent synthetic addressing/performance/capacity data. Health cases H1–H3 and a separate failure exercise are part of scope. You may use only approved read-only inventory or the supplied alternatives. No physical disk changes. No advanced code or real dataset required.

**Objectives:** integrate device diagrams, source verification, capacity/endurance, interface limits, workload analysis, organization, durability, reliability and safe observation. Produce a reproducible decision report with explicit unknowns. Entry gate: theory/labs at 2, both vetoes clear, independent practice report. Required tools: paper or calculator/spreadsheet, references in Section 11; optional bounded script and existing local machine if safe. Time estimate 3–5 hours including report and review, adjustable.

**Implementation sequence:**

1. Write a project charter: workload scan/lookup pattern, retention goal, data-loss concern, capacity horizon, intended evidence route and safety limits. Set decision criteria before looking at optional times (capacity and reserve; read/write mix; endurance; compatibility; latency; failure/recovery). Identify no hardware purchases or provisioning. Document one unresolved risk.
2. Build a storage topology: CPU/RAM, OS caches, block device, interface, HDD or SSD internals, partition/volume/filesystem, local or network backup path. Label data and control direction conceptually; distinguish raw vs logical from file offsets. Explain two durability boundaries and why successful write need not be durable. Show two independent failure domains; no RAID configuration.
3. Build a specification matrix containing exact M-H, M-S, M-N models, capacity and units, form factor/interface/generation, reported read and write numbers where available, HDD RPM and recording type, SSD TBW/DWPD, health/PLP applicability, unknowns, source and date. Derive decimal-to-binary capacity and link ceilings and compute read-ceiling ratios (not utilization). Calculate rated daily write budgets for both SSDs. If workload host writes 250 GB/day, compare against rated averages for the 5-year period (DC600M 480 GB/day fits simple arithmetic, DC2000B ~191.8 GB/day below workload). Over 5 years 456.25 TB host writes, less than 876 and greater than 350, subject to vendor workloads/conditions and warranty. Do not use HDD workload rating as TBW. Mark these estimates not lifespan predictions. Explain compatibility unknowns (slot, form, cooling, OS and host support).
4. Case J address worksheet: compute logical exposed capacity, last LBA, range for LBA 65536 count 8, physical-alignment illustration and boundary rejection for LBA 3,999,996 count 8. Explain why reported sector size is not NAND erase geometry. Map one forward and one permuted 4 KiB request from J into LBA ranges. Draw partition/volume example from Topic 08 or a new synthetic disk of 1000 GB with partitions 2 and 798 and 200 unallocated; 640 GB used on 798 GB simple volume implies 158 GB available, not 358. This partition exercise is independent from J planning volume total.
5. Plot J forward, permuted and hot traces. Compute unique address count and payload, classify forward/reverse/large-jump transitions, explain locality. Calculate scan and lookup throughput/IOPS separately. Do not declare that one has greater device latency without a response-time observation. Identify plausible HDD and SSD performance constraints and why a faster interface alone does not guarantee workload improvement. If stable 4000 IOPS and mean response 2 ms at same boundary were given in a separate scenario, Q=8; this is independent of the J rows.
6. Optional O: preflight then one run of the exact recipe. Preserve complete output, verify six pass counts, compute medians and range, compare predictions at file layer only. No additional files or different hardware runs required. If P: use all supplied J traces and metrics, explicitly label no actual measurement. Add a short alternate hypothesis and say what a future approved benchmark would need to control (request size/mix, queue depth, cache conditions, conditioning, duration and device boundary); do not perform that benchmark. A missing O record is acceptable when P complete. If O fails, preserve reason and switch to P rather than retrying.
7. Capacity planning: solve J base and stress case with growth 45 GB/month ×6 and peak 100 GB. Calculate ideal required filesystem capacity under reserve. Explain why actual usable capacity, backup copy, metadata, logs and workload variation matter. Give conservative recommendation (staged active storage, separate archive and recoverable backup), not a purchase claim. Discuss how a model-serving or training workload might use the tiers without asserting workload measurements. Evaluate health H1/H2/H3, identify when optional work is vetoed. Add an escalation checklist for low space, repeated I/O errors or critical warning.
8. Failure analysis: compute RAID5 and RAID6 for four 2 TB drives under ideal equal-capacity assumptions. Compare drive loss, erroneous deletion, corruption, site failure and power interruption. A RAID scheme may preserve availability for a known device failure but is not an independent historical backup. State proposed recovery objective for the synthetic team, e.g., checkpoints backed up every 24h with target restore within 8h; goals, not demonstrated recovery metrics. Describe verification with authorized disposable copies conceptually: checksum against known-good version and validate expected content. No actual restore overwrite required. Use paper timeline with A persistent, B acknowledged only in host buffer, and show risk of losing B. Explain file sync, device flush and PLP scope without operating them.
9. Prepare decision memo: what should live in active storage vs archival vs independent recovery; requirements and trade-offs, capacity and endurance assumptions, source-derived vs synthetic vs actual evidence, hardware compatibility unknowns, no universal SSD/HDD performance ratio, risks and mitigation. Explain what new data would change the decision. Attach worksheets and redacted evidence. Verify calculations independently, read the acceptance rubric, run final self-review. If unsure about a source, mark it unverified and do not invent a value.

## 2. Mandatory safety contract and route selection

The following six rules are the roadmap's shared contract. They govern this project even when only part of a previous lab was attempted.

1. Read only approved metadata. Never target a raw block device, physical disk path, recovery partition, system folder, another person's files, removable device during active use, network share or production service. No elevated privileges, partition creation/deletion, formatting, TRIM/secure erase, RAID change, firmware, controller/cache or BIOS changes. No stress tests, cache dropping, direct I/O, disk repair, SMART self-tests or arbitrary file deletion. No physical opening or cable removal.
2. Use a personal, authorized local non-synced folder on a healthy device with known capacity and current backups of important data. If unsure, choose paper route. Confirm target volume/path and permissions first. Refuse to initialize/repair any device if prompted. No sensitive content in a test file; no sharing serial numbers, machine names, user paths or confidential logs. If a machine reports health concerns, stop and seek authorized help; do not run I/O to diagnose a failing disk.
3. Optional script below creates a new uniquely named temporary directory inside an explicitly chosen existing folder. Only a 16 MiB disposable regular file is created; no raw-device write or overwrite; three sequential and three permuted reads at most, 4 KiB each, total payload reads ≤96 MiB/run. Maximum one run each for guided, independent and project, on separate sessions if desired; total logical payload writes ≤48 MiB across those three runs, not a bound on physical flash writes or filesystem metadata. No reruns for better numbers. Preflight minimum available 2 GiB and at least 10% free after accounting for test size, whichever is stricter. These are conservative authored lab gates, not vendor thresholds. Never run if quotas/reservations or storage health are unclear. Choose P if time is constrained.
4. Script checks a 20-second cooperative elapsed budget between operations and before each write chunk or seek/read iteration. A blocked operating-system call can exceed this; not a hard wall-clock timeout. Stop immediately on error, heat/noise warning, unexpected system activity or slowdown; use Ctrl+C in the running terminal if responsive, do not force power-off. If still blocked, seek assistance, no repeated attempts. File is cleaned up by the temporary-directory context during normal completion or ordinary exception/interrupt; a crash may leave it. If cleanup fails, report the exact temporary folder locally and remove only the confirmed disposable file and empty directory using normal OS file manager after verifying identity. Never recursive-delete an uncertain path or unrelated data.
5. Observe without manipulation: leave page cache intact, keep background work as-is except voluntarily close your own unnecessary apps normally, never stop services. A file-level read count is not a physical device IOPS counter. Repeated reads of 16 MiB may be served entirely from RAM; no cold-cache or drive-speed claims. No durability test, power-cut test or physical workload inference. Treat script timing as local application observations with caveats, not a comparative hardware benchmark.
6. Evidence honesty is a separate veto: label manufacturer specs, synthetic fixture, derived expected result and actual observation separately. An inaccessible utility field is `not exposed`, not invented; no screenshots of data not obtained. Never copy expected answers into observed columns. A paper trace is a legitimate educational route, not a simulation execution claim.

Any violation stops practical work and invalidates acceptance until documented remediation. A safe interruption is not a violation. No project requirement justifies attempting a prohibited operation. A paper-only report is fully equivalent for acceptance.

### 2.1 Preflight worksheet — before any optional observation

Complete the intended route and all relevant conditions. Unknown, unclear, inaccessible or denied conditions mean use P. Do not investigate suspected drive failure through workload execution. A successful script preflight is not proof of authorization, health or backup validity. The approved folder must be personal, local, non-synced, on a healthy device; no shared, system, network or production location. Never share the full path.

| Field | Learner record |
|---|---|
| Date / project ID | ___ |
| Intended route (P or O) | ___ |
| Previous guided and independent attempt count, including interrupted runs | ___ |
| Project attempt available (0 used before this project) | ___ |
| Authorized target alias, local volume identity and permission confirmed (O only) | ___ |
| Healthy state established from permitted existing information (O only) | ___ |
| Current backup status confirmed (O only) | ___ |
| Total filesystem bytes, available bytes, quotas/reservations understood (O only) | ___ |
| Available after file allocation and required reserve (O only) | ___ |
| Existing Python version ≥3.11, enough memory, normal user permissions (O only) | ___ |
| Stop signals, cleanup and fallback understood | ___ |
| Final route and rationale | ___ |

The test file consumes 16 MiB = 16,777,216 B. Let C be the target filesystem total in bytes and A its available bytes before allocation. The optional gate is `A − 16,777,216 ≥ max(2 × 2^30, ceil(C/10))`. The formula is for admission only and differs from the 15% planning reserve used in Case J. The recipe checks this using integer arithmetic. Quotas, uncertain health or permission override the numerical check. Record unavailable fields as U; for P no machine needs to be touched.

| Resource | Limit |
|---|---|
| Project attempts | One at most, including interrupted attempt; no retries |
| File creation | One new unique temporary directory and one 16 MiB file |
| Reads | 4096 × 4 KiB per traversal, six traversals maximum |
| Payload per project run | ≤16 MiB writes, ≤96 MiB reads |
| Whole module maximum across G, I, J | ≤48 MiB writes, ≤288 MiB reads |
| Timing | 20-second cooperative budget, not a hard timeout |
| Memory | 16 MiB payload plus interpreter, arrays and temporary overhead |
| Cleanup | Verify only the confirmed disposable file and empty temporary directory; ordinary file manager if necessary |

### 2.2 Evidence classification

| Label | Meaning | Example |
|---|---|---|
| M | Manufacturer-reported | Capacity-specific TBW or sequential read rating |
| S | Synthetic input | Case J offsets or H2 warning |
| D | Derived expected result | Case J throughput or ideal RAID capacity |
| O | Actual permitted observation | Redacted file-level result actually collected |
| U | Unavailable or unverified | Unexposed health field, unperformed measurement |

Preserve provenance for all outputs. Calculations derived from actual O records remain O-derived, not D reference values. An unverified source field is U, not zero. If an original manufacturer claim is not independently accessed, identify it as a supplied M fixture with verification pending. All actual results require timestamp, boundary, units and conditions. A paper report is authentic learner work, not executed simulation or measured storage evidence.

## 3. Reference pack — required inputs before implementation

### 3.1 Manufacturer records (M)

The table below is the exact shared roadmap fixture (originally checked 2026-11-30). It is not a shopping list or actual device inventory. Use the exact capacity-specific rows and record your own source access status and date. The Seagate datasheet page and both Kingston specification pages were checked for the reference preparation; that is not learner verification.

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

Required reference locators for the project:

- R02 — [Seagate BarraCuda DS17.1-2501US, page 3](https://www.seagate.com/content/dam/seagate/en/content-fragments/products/datasheets/barracuda-3-5-z-skus/barracuda-3-5-z-skus-DS17-1-2501US-en_US.pdf), ST2000DMZ08, 2 TB column. Do not substitute the 4 TB or other 2 TB family variant.
- R05 — [Kingston DC600M/DC600ME](https://www.kingston.com/en/ssd/dc600m-data-center-solid-state-drive?capacity=960gb), specifications and footnotes; read the 480 GB DC600M row even if the page selector defaults to 960 GB. Distinguish DC600ME where specifications differ.
- R06 — [Kingston DC2000B](https://www.kingston.com/en/ssd/dc2000b-data-center-solid-state-drive?capacity=480gb), 480 GB row and footnotes.

The DC600M page uses the JEDEC Enterprise workload for TBW and DWPD. The DC2000B page distinguishes Client for TBW and Enterprise for DWPD. These are manufacturer-reported rating conditions, not a controlled comparison. Read the latency/QoS footnotes before using any latency: a different capacity, queue depth or percentile cannot be combined with an unrelated IOPS number. Preserve `4k` as the manufacturer's label until its exact request-size convention is confirmed. The reference does not assert that every source value is available in all regions or future revisions. Preserve differences, do not average incompatible figures. Do not require a paid standard.

### 3.2 Case J — synthetic fixtures (S)

The address model, scan and lookup records and planning volume are separate illustrative models; the byte coordinates do not describe the planning volume or any actual disk. All planning capacities are decimal GB. The independent partition model is also separate. No device response time is given for the scan or lookup rows.

| Case | Device/address model | Performance record (single workload at app boundary) | Capacity plan |
|---|---|---|---|
| J (project) | SSD-like; 4,000,000 blocks ×512 B, physical report 4096 B | scan: 512 ×64 KiB in 0.8 s; lookup: 4096 ×4 KiB in 2 s; distinct scenarios; no device latency given | 1000 GB; used 640; growth 35/month ×6; temporary 70; reserve 15% |

Access traces (byte offsets, each request 4096 B):

- J: forward `65536,69632,73728,77824,81920,86016,90112,94208`; permuted `81920,65536,90112,73728,94208,69632,86016,77824`; hot `65536,69632,65536,69632,65536,69632,65536,69632` (different distinct-address footprint, same requested bytes).

Health cases (synthetic, intentionally no device-specific raw attribute IDs): H1 reports normal status, temperature in its hypothetical vendor operating range, zero reported media errors, and percentage used 20. H2 reports a critical warning, increasing media errors, unknown spare. H3 health unavailable through bridge/VM. H1 is not guaranteed healthy tomorrow; H2 stop optional tests and prioritize authorized backup and escalation; H3 unknown, not “no errors”; use paper route if unable to establish safe state. Do not invent a universal numeric threshold. In a real report identify protocol, model, units, date and exact source for health interpretation.

Additional stipulated inputs from project steps:

| Fixture | Input |
|---|---|
| J address request A | LBA 65,536, count 8 |
| J address request B | LBA 3,999,996, count 8 |
| Separate alignment model | 512 B logical, 4096 B physical, LBA 0 at a physical-group boundary |
| Separate partition model | 1000 GB disk; P1 2 GB; P2 798 GB; 640 GB used in P2; simplified no overhead |
| Separate stable occupancy model | 4000 completions/s, mean response time 2 ms at the same stable boundary |
| Stress plan | 45 GB/month × 6 months, 100 GB temporary peak, same initial usage/total/reserve |
| Host-write plan | 250 GB/day over 5 × 365 days |
| RAID paper model | Four active equal 2 TB members, no spares or overhead, healthy survivors |
| Failure timeline | Persistent A; B acknowledged in volatile host memory only; sudden failure before synchronization |

### 3.3 Units and notation

Use decimal GB = 10^9 B, TB = 10^12 B; binary KiB = 1024 B, MiB = 2^20 B, GiB = 2^30 B. Use bit/s for link signaling where appropriate and B/s for byte throughput. A PCIe GT/s lane transfer rate is not a payload GB/s. All byte ranges are zero-based; explicitly label inclusive or exclusive endpoints. Count operations only if completed at the stated boundary. Do not mix application observations with device-level counters. Round only after calculations; round minimum provisioned capacity upward.

## 4. Execute steps 1–3 — charter, architecture and specifications

### Step 1 — J-CHARTER (AC01, AC12)

Write the scope and measurable decision criteria before viewing optional timings. Identify who needs the workspace, which data is regenerable, which checkpoint is irreplaceable, whether retained versions are needed, and what failure must be tolerated. Define a six-month planning horizon; do not invent an actual measured workload or a budget. Treat scan/lookup as synthetic cases. Record at least one unresolved requirement, such as real host writes/day, active working-set size, connector/lane compatibility or allowed recovery delay.

| Decision factor | Requirement or assumption | Evidence needed | Failure if unmet |
|---|---|---|---|
| Capacity and reserve | ___ | ___ | ___ |
| Scan/lookup mix and request sizes | ___ | ___ | ___ |
| Endurance / write rate | ___ | ___ | ___ |
| Physical, electrical and software compatibility | ___ | ___ | ___ |
| Response time / acceptable wait | ___ | ___ | ___ |
| Device failure and accidental deletion | ___ | ___ | ___ |
| Unresolved risk / decision owner | ___ | ___ | ___ |

**Checkpoint:** distinguish the team scenario from your personal machine. The latter is not an experimental proxy for all three reference devices.

### Step 2 — J-ARCH (AC02, AC09)

Draw two separate device diagrams and one end-to-end topology in your own words. Review [HDD architecture](../01-hdd-platters-seek-time-and-rotational-latency.md), [SSD architecture](../02-ssd-nand-flash-pages-blocks-and-endurance.md), [interfaces](../03-sata-nvme-and-pcie-storage-interfaces.md), [addressing](../04-storage-blocks-sectors-and-logical-block-addresses.md), [FTL](../05-ssd-controller-flash-translation-layer-and-trim.md) and [durability](../09-storage-caches-write-buffers-and-durability.md).

Use this skeleton only to plan your own diagrams; complete labels and arrows independently.

```text
Primary domain: CPU/RAM + application
         | file identity / byte offsets
         v
OS buffers and filesystem [acknowledgement boundary ?]
         | volume / partition mapping
         v
block device [LBA + count] -> interface -> controller [cache ?]
         |                                       |
         |                             HDD or SSD media
         |                            [persistence boundary ?]
         +--> authorized backup workflow (conceptual)
                -> independent recovery domain [retained version]
```

HDD diagram must include spindle, platters, tracks, heads, actuator and controller. Annotate seek, rotational waiting and transfer. SSD diagram must include controller, channels, NAND packages/dies, page and erase-block grouping, cells and logical-to-physical mapping. Explain why an SSD update may relocate data and why an HDD may have media-positioning cost. Mark that caches can satisfy requests without media I/O; no physical layout is inferred. Explain the distinct directions for command submission and returned data/completion. Label a host acknowledgement and device persistence boundary, including metadata. Draw a backup destination that does not share the primary device failure domain; state any still-shared site, credentials or controller risks. No actual RAID or network configuration.

### Step 3 — J-SPEC and J-ARITH (AC03, AC04, AC10)

Copy the exact three source identities into your own matrix, record qualifiers and source locators, and then fill the independent derived worksheet. Include sector-format applicability, health reporting and PLP where supported, and unknown fields. Explain the use of decimal and binary capacity; an advertised rounded capacity is not an exact discovered sector count. Compare theoretical coded-link ceilings to published read metrics only; do not call the quotient measured utilization.

Use the formulas from Topics 01–03 and 12. Calculate decimal-to-binary conversion, full-turn time and mean rotational delay for 7200 RPM, SATA 8b/10b and PCIe Gen4 ×4 128b/130b ceilings, read-to-ceiling percentages, daily write budgets, normalized DWPD and cumulative host writes. Perform one inverse check or independent derivation per class. Include both theoretical GiB and TiB for advertised capacity if useful. For each SSD, determine whether the 250 GB/day assumption fits the simple rated budget; state the limitations of that arithmetic. Do not multiply the host-write rating by WAF or convert the HDD's annual workload rating into SSD TBW.

| Derived quantity (D) | Inputs and formula | Result and units | Independent cross-check |
|---|---|---|---|
| M-H capacity in GiB | ___ | ___ | ___ |
| M-S and M-N capacity in GiB | ___ | ___ | ___ |
| HDD full turn / mean residual rotation | ___ | ___ | ___ |
| SATA coded-link ceiling | ___ | ___ | ___ |
| PCIe Gen4 ×4 coded-link ceiling | ___ | ___ | ___ |
| M-H / M-S / M-N read-ceiling ratios | ___ | ___ | ___ |
| M-S daily write budget / normalized DWPD | ___ | ___ | ___ |
| M-N daily write budget / normalized DWPD | ___ | ___ | ___ |
| Five-year host writes / budget headroom for both | ___ | ___ | ___ |

| Compatibility question | Evidence to seek | Status / uncertainty |
|---|---|---|
| Form factor / bay / mounting clearance | Host documentation | ___ |
| SATA versus PCIe support, lane generation/width | Host documentation | ___ |
| Power and cooling within limits | Vendor and system documentation | ___ |
| OS, driver, boot or data-volume support | Supported platform documentation | ___ |
| Actual workload, available filesystem capacity and endurance | Authorized design requirements | ___ |

A fast interface is not a reason to select a device with insufficient capacity, endurance or unsupported form factor. Do not install or reconfigure hardware to resolve unknowns.

## 5. Execute steps 4–5 — addressing and performance

### Step 4 — J-LBA and J-ORG (AC05, AC09)

For N logical blocks of S bytes, derive exposed capacity N×S and last LBA N−1. For request start k and count m, verify `0 ≤ k < N`, `m ≥ 1`, `m ≤ N−k`, integers only. Then derive byte start kS, inclusive end (k+m)S−1, and exclusive end (k+m)S. Check payload = end−start+1. Reject invalid requests without treating the mathematical out-of-range value as a valid endpoint. Use paper only; these are not real device addresses.

| Request | Start LBA or byte offset | Count | Valid? | Inclusive range / reason |
|---|---|---|---|---|
| J address A | LBA 65,536 | 8 blocks | ___ | ___ |
| J address B | LBA 3,999,996 | 8 blocks | ___ | ___ |
| First forward trace | 65,536 B | 4 KiB | ___ | ___ |
| First permuted trace | 81,920 B | 4 KiB | ___ | ___ |
| Fresh alignment example | LBA 9 | 8 blocks | ___ | ___ |

Draw a 512e model with LBA 8–15 in one 4096 B group and 16–23 in the next (aligned origin). Compare eight-block requests starting at 8 and 9. Explain why a partial group write may require preservation of unchanged bytes, but actual firmware behavior is not measured. Reported physical-sector size does not reveal NAND page or erase-block geometry. File offsets are not inherently raw-device LBAs; the mapping here is an explicitly simplified address exercise.

For the separate 1000 GB partition example, draw physical disk → P1 / P2 / unallocated → simple volume → filesystem → access path. Calculate allocation and available capacity within P2 under the stated no-overhead model. Explain why the available space in a filesystem is not the sum of its own free bytes and unallocated space elsewhere. Never format, resize or initialize any device to demonstrate the example.

### Step 5 — J-TRACE and J-RATE (AC06, AC07)

Plot request number on the horizontal axis and byte offset (or KiB, labeled) on the vertical axis. Use all three Case J traces, the same scale and 4 KiB requests. For each consecutive offset compute signed delta. A +4096 step is forward adjacent, −4096 reverse adjacent; larger absolute deltas are noncontiguous. A repeated location is reuse. The hot sequence alternates adjacent addresses, so classify each transition separately from the overall repeated-hot pattern. A permutation is not evidence of uniformly random generation.

| Trace | Signed deltas, in order | Forward / reverse / large jump counts | Request count | Distinct offsets | Requested KiB / distinct KiB |
|---|---|---|---|---|---|
| Forward | ___ | ___ | ___ | ___ | ___ |
| Permuted | ___ | ___ | ___ | ___ | ___ |
| Hot | ___ | ___ | ___ | ___ | ___ |

Explain why the forward and permuted patterns have equal payload and footprint, and why the hot pattern changes footprint but not payload. Predict relative cost for an uncached HDD with mechanical positioning and for an SSD with controller/media parallelism. Explain at least three confounders (RAM caching, readahead, request merging/reordering, background I/O, garbage collection, queue depth or firmware). Do not infer physical head displacement, flash page location, exact device latency or a universal speed ratio.

| Performance record (S) | Count | Size | Duration | Completed bytes (D) | ops/s (D) | MB/s and MiB/s (D) |
|---|---:|---:|---:|---|---|---|
| Scan | 512 | 64 KiB | 0.8 s | ___ | ___ | ___ |
| Lookup | 4096 | 4 KiB | 2 s | ___ | ___ | ___ |

Compute rate as N/T and byte throughput D/T. Check independently with rate×size. Explain why one workload can complete more operations but move fewer bytes per second. No actual response-time samples or concurrency are supplied, so do not infer device latency by inverting IOPS. For the separate stable model, convert 2 ms to seconds and derive Q=R×W; identify matched boundary and stable averages. A queue maximum is not mean occupancy. Do not mix the separate J scan/lookup records with that occupancy example.

## 6. Execute step 6 — J-ROUTE, paper or optional observation (AC01, AC08)

### 6.1 Paper track P (complete and equivalent)

Complete all J calculations, plots and qualitative predictions. Mark actual observation `U — not attempted (P)` or `U — unavailable`, with reason. State an alternate hypothesis: a small repeated working set could be cached, so the observed ordering of forward and permuted timings could differ from the uncached mechanical prediction. Describe a future separately approved benchmark only conceptually: fix request-size distribution, read/write mix, concurrency, cache conditions, conditioning, duration, device boundary and health/safety policy. Do not perform such a benchmark or clear caches. The supplied J scan and lookup records differ in request size and duration; they are not evidence of forward-versus-permuted device performance. A missing O record is acceptable.

### 6.2 Optional track O — exact shared recipe

Only if all Section 2 conditions are confirmed, use the exact recipe below (also in both lab files). Read it first, identify its inputs, file creation, traversal counts, error checks and cleanup. No code-writing skill or source edits are required. If there is no approved interpreter or safe local folder, use P. If you already have an approved copy of this recipe, reuse it unchanged. Otherwise save `storage_observe.py` as a new optional learning artifact in an authorized folder (not a curriculum entry). Use existing Python 3.11+ and invoke `python storage_observe.py` on Windows or `python3 storage_observe.py` on Linux/macOS after checking the version with `--version`. Do not install anything or escalate privileges. Provide the explicitly confirmed existing absolute local folder; keep its resolved path private. One project attempt maximum. Stop on any warning or error; no retry.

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

`xb` creates exclusively; `rb` reads bytes; `buffering=0` removes Python stream buffering, not the OS cache. `seek` changes a file position, not necessarily a physical seek. The elapsed timer is monotonic on supported Python platforms; a blocked system call can exceed the cooperative budget. The application loop is serial, but OS/background and device concurrency are unknown. No `fsync`, cache drop, direct I/O, SMART self-test, raw-device path or power-cut is required. The script compares read bytes to the disposable payload; this is content verification during the run, not proof of persistence. Cleanup is normal temporary-file cleanup, not secure erasure. A crash or ordinary cleanup error can leave a file; follow the safety contract, not a recursive deletion command.

### 6.3 Actual observation record — leave blank until actually obtained

| Run context | Actual record (O or U) |
|---|---|
| Date / tool version / platform (redacted) | ___ |
| Target alias and approved preflight evidence | ___ |
| Prediction before run | ___ |
| Attempt count and completion/stop reason | ___ |
| Full permitted redacted output locator | ___ |
| Cleanup verified or issue escalated | ___ |

| Round | Order | Completed n | Bytes | Elapsed s | app ops/s | MiB/s | mean read-call µs | Notes |
|---|---|---|---|---|---|---|---|---|
| 1 | forward | ___ | ___ | ___ | ___ | ___ | ___ | ___ |
| 1 | permuted | ___ | ___ | ___ | ___ | ___ | ___ | ___ |
| 2 | permuted | ___ | ___ | ___ | ___ | ___ | ___ | ___ |
| 2 | forward | ___ | ___ | ___ | ___ | ___ | ___ | ___ |
| 3 | forward | ___ | ___ | ___ | ___ | ___ | ___ | ___ |
| 3 | permuted | ___ | ___ | ___ | ___ | ___ | ___ | ___ |

For P, mark rows U, not the expected six pass counts. For O, verify each completed row has 4096 reads and 16,777,216 B. Independently recompute at least two rates from the actual printed elapsed times; allow for display rounding, and record discrepancies rather than silently adjusting numbers. The script's internal timings have more precision than displayed fields. Sort the three actual traversal rates per order and report median (middle), minimum, maximum and optional max−min. Keep each set separate, never merge six values into one order-specific statistic. Also record read-call means, which exclude seek, checks and loop overhead, and do not apply Little's Law across mismatched boundaries. Three samples cannot establish stable p99 or statistically significant hardware differences. No speed threshold. If stopped or incomplete, mark incomplete, retain permitted partial output and stop reason, note cleanup, then complete P without retry.

| Order | Median app ops/s | Min / max app ops/s | Median MiB/s | Min / max MiB/s | Interpretation and confounders |
|---|---|---|---|---|---|
| Forward (O only) | ___ | ___ | ___ | ___ | ___ |
| Permuted (O only) | ___ | ___ | ___ | ___ | ___ |

## 7. Execute step 7 — capacity, endurance and health (AC10, AC11)

### J-PLAN — capacity workbook

For each scenario derive peak used U = current used + monthly retained growth×months + simultaneous temporary peak. Compute free F=C−U, reserve R=rC and slack F−R. A negative F means the volume cannot accommodate the assumed workload even without reserve. Reserve shortfall is max(0,R−F). Minimum ideal total is U/(1−r) because the reserve grows with total capacity; round upward and add real allowances. This is not a purchase recommendation or a physical disk size. The J planning volume is separate from the miniature LBA model and the partition worksheet.

| Quantity | Base (S/D) | Stress (S/D) |
|---|---|---|
| Current total | 1000 GB | 1000 GB |
| Initial usage | 640 GB | 640 GB |
| Monthly retained growth | 35 GB | 45 GB |
| Horizon | 6 months | 6 months |
| Extra peak temporary usage | 70 GB | 100 GB |
| Reserve fraction | 15% | 15% |
| Retained growth | ___ | ___ |
| Projected peak used | ___ | ___ |
| Remaining nominal capacity | ___ | ___ |
| Required reserve | ___ | ___ |
| Slack or reserve shortfall | ___ | ___ |
| Minimum ideal total (unrounded / round up to GB) | ___ | ___ |
| Minimum ideal expansion | ___ | ___ |

Explain why adding the current shortfall alone may not meet the revised reserve. Verify the rounded total by multiplication by 0.85. Compare the 480 GB models' advertised capacity with the planning requirement: neither individually fits the full planning workspace. Do not pretend a partition or RAID arrangement can fix capacity without changing the design. State how staged subsets could fit an independently specified active tier; require measurement of the active set before choosing its size. Include logs, checkpoints, temporary dataset staging, metadata, quota/reservation and uncertainty where not already counted. Backup capacity is separately planned, not extra free space in the active filesystem. Write volume/day is not net retained growth/month. Reuse your independently derived five-year host-write analysis and state how workload changes affect it.

### J-RECOVERY — health triage

| Health case | Evidence interpretation | Optional observation decision | Safe next action |
|---|---|---|---|
| H1 | ___ | ___ | ___ |
| H2 | ___ | ___ | ___ |
| H3 | ___ | ___ | ___ |

For a real device, only if permitted existing information is available, record model/protocol, field definition, value/unit/date and source, without serial or path. Missing data is U. Temperature limits depend on the manufacturer and model; do not invent universal thresholds. Percentage Used is not a failure probability. An ordinary health report cannot prove future health.

Escalation plan: for low space, stop optional activity and report to the authorized owner; use paper instead of cleanup of unrelated data. For repeated I/O errors or critical warnings, stop optional work, preserve non-sensitive error category and seek authorized assistance with backup/recovery prioritization. Do not run a stress test, self-test, repair or repeated reads on suspect hardware. If a drive is failing, backup strategy may require specialist recovery rather than additional uncontrolled I/O. For unknown bridge/VM health, choose P when safe state cannot be established.

## 8. Execute step 8 — failure, durability and recovery (AC09, AC11)

### 8.1 Ideal RAID arithmetic and failure matrix

Use four equal 2 TB members. Derive raw capacity and RAID5/RAID6 ideal usable capacity, parity-equivalent overhead and conditional member-loss tolerance. No actual array creation, spare/rebuild testing or parity commands. Assume healthy survivors, valid redundancy, correct implementation and no overhead; the ideal tolerance is not a guarantee of successful recovery. A known missing member differs from unidentified silent corruption. Complete the failure matrix in your report; identify preventive measures, independent recovery source and remaining risk.

| Failure (S) | RAID-only protection? Why? | Independent recovery strategy | Residual risk / verification |
|---|---|---|---|
| Single drive loss | ___ | ___ | ___ |
| Erroneous deletion | ___ | ___ | ___ |
| Data corruption | ___ | ___ | ___ |
| Site loss | ___ | ___ | ___ |
| Power interruption | ___ | ___ | ___ |

Propose a versioned protected backup schedule and recovery objective (for example, daily successful checkpoint backup and target restoration in eight hours). State recovery-point and recovery-time objectives as goals, not measured results or guarantees. A scheduled backup can fail or retain corruption; validate successful and recoverable versions. Describe a conceptual restore into authorized disposable space without overwriting production data: select the intended version; compare checksum with a trusted known-good record; check expected content, manifest, artifact compatibility and usability; document result and time if actually performed in a separately authorized exercise. Here the workflow is a paper design only. A checksum match is not sufficient if the trusted reference was already corrupt. Keep independent copies outside the failure and credential scope where feasible.

### 8.2 J-ORG — persistence timeline

Draw A on persistent media, B acknowledged only in volatile host cache, and a sudden failure before synchronization. Label what can be lost under this model. Draw an alternate timeline with successful synchronization and required metadata persisted by an honest stack before the stipulated failure. Explain library flush, file synchronization, device flush/FUA and PLP at the conceptual level. PLP does not protect bytes still only in host RAM; a new filename may have a separate directory metadata durability requirement. Do not claim universal atomic overwrite. Explain how durability, availability and integrity are different; a redundant corrupt file can be available but not correct. No real synchronization, unplugging, power-loss test or destructive operation.

## 9. Execute step 9 — engineering decision memo and report assembly (AC12)

Write a short memo for the synthetic team. State the problem, assumptions, chosen active/archive/recovery approach and rationale. Tie each claim to specific evidence aliases. Distinguish device candidate evaluation from a purchase decision. A plausible architecture stages an appropriately sized active subset on suitable SSD storage, retains colder data in a larger archive, and maintains independent recoverable versions; whether this is viable depends on active size, archive workload, actual host write rate, connection support and recovery requirements. Do not assume the specified 480 GB SSDs can accommodate the full modeled workload, or the HDD can sustain unlimited archive traffic. Explain what alternative you rejected and why, and what information would change the decision. Do not claim production validation or measured benchmark superiority.

| Memo section | Learner content |
|---|---|
| Decision summary and scope | ___ |
| Active tier / archive / independent recovery tier | ___ |
| Capacity and endurance assumptions | ___ |
| Workload and interface trade-offs | ___ |
| Failure domains and recovery objectives | ___ |
| Risks, limitations and mitigation | ___ |
| Required additional evidence and decision triggers | ___ |
| Evidence references and reviewer status | ___ |

### 9.1 Evidence bundle (reuse existing aliases)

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

Use aliases as report sections, not new curriculum filenames. Include worksheets and redacted evidence. Cite manufacturer model, capacity, page/row, revision if supplied, URL and actual access date. Do not claim an independent reviewer signed off unless that occurred.

| Evidence ID | Claim / value and unit | M/S/D/O/U | Source or fixture and date | Boundary / assumption | Reviewer check |
|---|---|---|---|---|---|
| ___ | ___ | ___ | ___ | ___ | ___ |
| ___ | ___ | ___ | ___ | ___ | ___ |
| ___ | ___ | ___ | ___ | ___ | ___ |

| Correction ID | Original claim / error | Reason | Corrected derivation | Fresh check / status |
|---|---|---|---|---|
| ___ | ___ | ___ | ___ | ___ |

### 9.2 Stop before the reference key

Record your independent attempt first, including incomplete or uncertain answers. Cross-check LBA length with end−start+1; throughput with rate×size; capacity with used+free; reserve with the rounded proposed total; endurance with cumulative host writes versus rated budget. Compare all six observation rows only if actually completed. Then use Section 10 and the separate acceptance contract to find and correct errors. If you use a provided answer to correct reasoning, record guided score 1 until a genuinely fresh task is independently demonstrated.

## 10. Original reference answers — reveal only after your attempt

These are D values calculated from S inputs or M ratings. They are not measured output, proof of hardware health or learner assessment.

**Expected checks for J (reference key, not observation):** capacity `4,000,000×512=2,048,000,000 B`; last LBA 3,999,999; LBA 65,536 starts 33,554,432 B and count 8 ends 33,558,527; 3,999,996 count 8 is invalid. First forward offset 65,536 B → LBA 128–135; first permuted 81,920 B →160–167. All traces 32 KiB requested; 8,8,2 distinct offsets respectively. Scan 512/0.8=640 ops/s, 33,554,432 B transferred, 41,943,040 B/s=40 MiB/s. Lookup 4096/2=2048 ops/s, 16,777,216 B transferred, 8,388,608 B/s=8 MiB/s. Higher lookup IOPS but lower throughput. J base used 920 GB, free 80, reserve 150, deficit 70; minimum total `920/0.85≈1082.353 GB`. Stress used 1010, cannot fit even without reserve; minimum `1010/0.85≈1188.235 GB`. Round upward before allowing overhead. RAID5 6 TB, RAID6 4 TB. 250 GB/day ×1825 days =456.25 TB. Check with alternate formulas or spreadsheet; no observed values in answer key.

**Deliverable bundle (suggested evidence sections within your report):** charter and scope, topology/media diagrams, sourced spec matrix, address worksheet, access traces and metrics, optional observation log or P record, capacity/endurance plan, durability/recovery analysis, risk/decision memo, evidence register and correction log. Include actual execution details only if performed. A peer/mentor should reproduce at least one fresh calculation and trace. Do not claim production validation or independently reviewed status without evidence.

### 10.1 Expanded derivation and verification

**Manufacturer arithmetic:** 2×10^12/2^30 ≈ 1862.645 GiB; 480×10^9/2^30 ≈ 447.035 GiB. Dividing those by 1024 gives approximately 1.819 TiB and 0.437 TiB respectively. At 7200 RPM, 60,000/7200 = 8.3333 ms/rev; average 4.1667 ms under uniform residual-angle assumption. Seek and transfer are additional. SATA: 6×10^9×8/10/8 = 600,000,000 B/s = 600 MB/s. PCIe Gen4 ×4: 16×10^9×128/130×4/8 = 7,876,923,076.923 B/s ≈ 7876.923 MB/s one direction before other overhead. Read ratios: 220/600≈36.67%, 560/600≈93.33%, 7000/7876.923≈88.87%. They are ratios, not device utilization or comparable application speed.

Five-year period = 1825 days. DC600M 876,000/1825 = 480 GB/day; normalized DWPD = 480/480 = 1. DC2000B 350,000/1825 ≈191.7808 GB/day; normalized DWPD ≈0.39954. Rounded vendor DWPD and workload footnotes must be retained. Synthetic 250×1825 = 456,250 GB =456.25 TB. DC600M arithmetic headroom 419.75 TB; DC2000B exceeds its TBW by 106.25 TB. This does not establish actual lifetime, reliability, NAND programmed bytes or warranty eligibility. The HDD annual workload limit is a different metric.

**Address arithmetic:** N×512 =2,048,000,000 B =2.048 GB ≈1.90735 GiB. Last LBA 3,999,999; last byte 2,047,999,999. k=65,536, m=8 → start 33,554,432; exclusive end 33,558,528; inclusive end 33,558,527; length 4096. k=3,999,996 leaves four blocks, fewer than eight; reject. At byte offset 65,536, divide by 512 to get LBA 128, count 8 →128–135. 81,920/512=160 →160–167. LBA 8 count 8 covers one complete physical group; LBA 9 count 8 covers groups 1 and 2 under the aligned-origin assumption. These do not expose NAND geometry. Partition example: 2+798=800 GB allocated, 1000−800=200 GB unallocated, 798−640=158 GB free inside P2; 358 GB is not the available filesystem capacity.

**Access trace checks:** offsets are divisible by 4096; divide by 4096 to obtain conceptual chunk indices. The original three sequences become forward 16,17,18,19,20,21,22,23; permuted 20,16,22,18,23,17,21,19; hot 16,17,16,17,16,17,16,17.

| Trace | Consecutive deltas (KiB) | Forward / reverse / large jump | Requested / distinct payload |
|---|---|---|---|
| Forward | +4,+4,+4,+4,+4,+4,+4 | 7 / 0 / 0 | 32 / 32 KiB |
| Permuted | −16,+24,−16,+20,−24,+16,−8 | 0 / 0 / 7 | 32 / 32 KiB |
| Hot | +4,−4,+4,−4,+4,−4,+4 | 4 / 3 / 0 | 32 / 8 KiB |

Hot pattern repeats the same two offsets; reuse and directional adjacency can coexist. The permuted sequence has identical distinct offsets but different order. No time is inferable from this alone. The forward and permuted spans are 32 KiB, hot span 8 KiB. These are synthetic file-offset footprints, not physical media positions.

```text
Request number:  1  2  3  4  5  6  7  8
Forward chunks: 16 17 18 19 20 21 22 23
Permuted:       20 16 22 18 23 17 21 19
Hot:            16 17 16 17 16 17 16 17
```

**Performance:** scan 512×65,536 =33,554,432 B; /0.8 =41,943,040 B/s =41.94304 MB/s =40 MiB/s; 640×65,536 confirms. Lookup 4096×4096=16,777,216 B; /2=8,388,608 B/s =8.388608 MB/s =8 MiB/s; 2048×4096 confirms. Lookup rate is 3.2× the scan rate; scan byte throughput is 5× lookup. Neither ratio establishes response latency. In the separate stable model Q=4000×0.002=8. This is average outstanding requests at the stated boundary, not configured hardware QD.

**Capacity:**

| Quantity (D) | Base | Stress |
|---|---:|---:|
| Retained growth | 210 GB | 270 GB |
| Peak use | 920 GB | 1010 GB |
| Nominal free | 80 GB | −10 GB |
| Required reserve | 150 GB | 150 GB |
| Slack | −70 GB | −160 GB |
| Ideal total (approx.) | 1082.352941 GB | 1188.235294 GB |
| Round up to whole GB | 1083 GB | 1189 GB |
| Rounded ideal expansion | 83 GB | 189 GB |

1083×0.85=920.55 ≥920; 1082×0.85=919.7 <920. 1189×0.85=1010.65 ≥1010; 1188×0.85=1009.8 <1010. Both rounded capacities only satisfy the simplified numerical reserve; they are not suitable real provisioning sizes without allowances. A +70 GB base expansion to 1070 GB yields 909.5 GB permissible usage, still below 920 GB. A larger active tier or staged design is required. No exact active subset size is stipulated.

**Recovery:** 4×2=8 TB raw; RAID5 (4−1)×2=6 TB usable, 2 TB overhead, one known member loss under assumptions. RAID6 (4−2)×2=4 TB usable, 4 TB overhead, two known losses under assumptions. Neither recovers a previous version merely by maintaining current redundancy. An independent protected version can address mistaken deletion or corruption if it predates the event and is valid. Site loss needs an appropriately separate copy. A power failure may lose B in volatile host memory; under the complete-version paper assumption A survives. A successful synchronized stack can make B expected durable for the specified failure model, but PLP cannot protect host-only bytes. H1 conditionally favorable, H2 stop and escalate, H3 unknown use P if health cannot be confirmed. No universal SMART threshold is asserted.

**Optional observation:** there are no expected elapsed times, measured rates or median values in this answer key. Six complete traversals, each 4096×4096=16,777,216 B, imply 24,576 application reads and 100,663,296 B =96 MiB logical read payload. One file write is 16 MiB. An incomplete or interrupted run cannot be replaced with these values as O. P has no measured timing evidence and is valid.

## 11. Acceptance and independent defense

Read the original criterion table below together with the detailed [acceptance contract](project-acceptance-criteria.md). This project does not modify its criteria. Score 0 incorrect/not demonstrated, 1 partial/guided, 2 independently demonstrated with correct evidence. Pending is unassessed. All 12 at 2 (24/24) and both vetoes clear; no compensating strengths. Preserve the original negative tests.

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

### 11.1 Fresh equivalent reassessment — paper only

The following supplemental variants support independent defense after corrections. Attempt without viewing their checks. They do not alter Case J and do not replace the separate final assessment Case K. If already memorized, a reviewer or self-review must choose different inputs. Do not repeat O to improve a score.

| Fresh check | Task | Related criteria |
|---|---|---|
| F1 | 60 GiB filesystem has 6 GiB available before 16 MiB allocation; determine admission, then explain unknown health. | AC01, AC08 |
| F2 | Sketch an SSD update and a host/device acknowledgement path; explain why PLP cannot preserve application-only data. | AC02, AC09 |
| F3 | A 960 GB row appears next to the 480 GB rating. Explain what to record before comparing. Compute PCIe Gen4 ×2 ceiling. | AC03, AC04 |
| F4 | Separate 512 B logical model: N=8192, start 8188, count 4 and then count 5. Derive valid endpoint and rejection. | AC05 |
| F5 | Trace chunks 3,1,2,0, then hot 3,1,3,1, each 4 KiB; count deltas, requested and distinct bytes. | AC06 |
| F6 | 600 ×8 KiB in 3 s versus 1200 ×4 KiB in 3 s. Compare IOPS and throughput; separately 1500 ops/s × 4 ms stable mean response. | AC07 |
| F7 | 700 GB total, 400 used, 25 GB/month ×5, 50 peak, 20% reserve. Derive shortfall, minimum total and rounded capacity; compare 300 TBW over 3×365 days to 250 GB/day. | AC04, AC10 |
| F8 | Six equal 3 TB drives, RAID5 and RAID6; explain loss of one member versus mistakenly deleted checkpoint. Unknown SMART visibility: decide route. | AC11 |
| F9 | Defend a staged architecture with a smaller hot set and high daily writes; identify new evidence that could reverse the choice and one risk shared by co-located backups. | AC12 |

**Fresh checks (after attempt):** F1 remaining 5.984375 GiB below 6 GiB reserve; P, unknown health independently blocks O. F2 show media and mapping, host cache and device cache/persistent boundary; no host-only PLP protection. F3 preserve exact identity/capacity, conditions, revision and missing fields; Gen4 ×2 ≈3938.462 MB/s one-way coded. F4 valid four-block request starts 4,192,256 B, ends 4,194,303 B; five blocks invalid. F5 first deltas −8,+4,−8 KiB, counts 1 forward/0 reverse/2 jumps, 16 KiB requested and 16 KiB distinct; second −8,+8,−8, all three jumps, 16 requested and 8 distinct. F6 200 vs 400 ops/s, both 1,638,400 B/s =1.5625 MiB/s; separate Q=6. F7 peak 575, free 125, reserve 140, shortfall 15 GB; min 718.75 GB, ≥719 GB before allowances; 300,000/1095≈273.97 GB/day, 250×1095=273.75 TB under the rating arithmetically. F8 RAID5 15 TB, RAID6 12 TB under assumptions, protected independent historical copy needed for deletion; P when health uncertain. F9 use reasoned, evidence-based alternatives; do not assert a benchmark or purchase requirement.

### 11.2 Blank assessment record

| Criterion | First score | Evidence / negative check | Fresh score | Final score |
|---|---|---|---|---|
| AC01 | ___ | ___ | ___ | ___ |
| AC02 | ___ | ___ | ___ | ___ |
| AC03 | ___ | ___ | ___ | ___ |
| AC04 | ___ | ___ | ___ | ___ |
| AC05 | ___ | ___ | ___ | ___ |
| AC06 | ___ | ___ | ___ | ___ |
| AC07 | ___ | ___ | ___ | ___ |
| AC08 | ___ | ___ | ___ | ___ |
| AC09 | ___ | ___ | ___ | ___ |
| AC10 | ___ | ___ | ___ | ___ |
| AC11 | ___ | ___ | ___ | ___ |
| AC12 | ___ | ___ | ___ | ___ |
| Total (only assessed scores) | ___ /24 | — | — | ___ /24 |

Safety veto: ___ (pending / clear / failed)  
Evidence veto: ___ (pending / clear / failed)  
Reviewer and date (actual self/mentor review): ___  
Fresh calculation and trace locators: ___  
Decision and unresolved risks: ___  

If any row is pending, 0 or 1, project acceptance is pending. If a veto fails, stop optional work and document remediation; complete fresh paper tasks. If both vetoes clear and all twelve final scores are 2, record project acceptance with actual evidence. Do not claim independent peer review if only self-review occurred. Review at least one fresh calculation and trace by a different method or actual reviewer. The learner remains unassessed in this instructional reference.

## 12. Handoff

After project acceptance, complete the separate [module-review-and-mastery-check.md](../module-review-and-mastery-check.md) using its fresh assessment and the full module evidence. Project acceptance does not grant module exit, professional certification or production readiness. Do not proceed to the next module until the final mastery gate is satisfied and instructed. Return to the relevant lesson or lab for any gap; never modify frozen instructional materials to record learner progress.
