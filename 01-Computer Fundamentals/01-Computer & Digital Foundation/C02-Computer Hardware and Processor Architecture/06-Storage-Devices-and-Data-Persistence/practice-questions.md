# Storage Devices and Data Persistence — Practice Questions

**File:** `practice-questions.md`  
**Module:** `06-Storage-Devices-and-Data-Persistence/`  
**Level:** Stage 0 — Beginner foundations  
**Version:** 1.0  
**Assessment type:** Formative, paper-based, not a certification or final mastery examination.

## 1. Purpose and study sequence

Complete the twelve numbered theoretical lessons and attempt the corresponding questions closed notes. This file covers their required conceptual and applied foundations through 36 original questions (three per topic). Its purpose is to reveal gaps before the guided laboratory, not to replace the topic gates, practical evidence or project assessment. A correct copied answer is not evidence of independent competency.

There are two separate sets: **Set A** is the required original 36-question roadmap assessment; **Set B** is a supplementary one-to-one fresh-variant bank for remediation. The original roadmap question and short answer table is preserved exactly in Section 5. Questions appear alone first so that answers are not visible while attempting them. All numbers and scenarios are synthetic (`S`) unless stated otherwise; calculated expected values are `D`, not observations.

### How to attempt

1. Work in a notebook or in your existing authorized learning journal; keep the answer sections closed. Attempt after each lesson, or complete the set in several sessions. No timed pass requirement.
2. For definitions, write in your own words and identify the relevant layer. For numerical items, record inputs, formula, substitutions with units, result and assumptions. For design or safety questions, state the decision and what would invalidate it.
3. Mark uncertain answers as uncertain, not guessed measurements. Use a calculator for arithmetic if needed without looking up answers; record any assistance. If you need a hint, record it and score the attempt at most 1.
4. Compare against Section 5 and the expanded checks in Section 6 only after recording your initial responses. Retain corrections separately from the initial attempt.
5. For every missed, partial or assisted answer, revisit its corresponding lesson, then attempt the matching B item without consulting either key. If you have already seen the B answer, ask a reviewer to create a genuinely new variant, or choose new numbers/conditions without reading the expected solution first. Score the new attempt separately.
6. Use Section 9 to record formative readiness. Continue only once gaps are remediated; do not interpret this as completion of the lab, project or final module gate.

**Answer conventions:** Unless specified otherwise, use decimal GB/TB/MB and binary KiB/MiB/GiB; 1 B = 8 bits. LBA numbers start at zero. Assume positive durations, complete successful operations and stated measurement boundaries for rate examples; the RAID and partition examples omit overhead as stated. Round only at the end; equivalent correctly rounded answers with explicit units are acceptable. The reserve percentage is an authored planning assumption, not a universal manufacturer threshold. No formulas are provided in the question sections to support closed-notes recall.

## 2. Mandatory safety and evidence contract

No physical access, live storage writes, network calls, synchronization experiments, SMART queries, benchmark execution or administrative commands are necessary for this file. Use paper and existing instructional materials. The following module-wide contract is preserved for continuity; the optional script it mentions belongs to the later laboratory, not to this assessment.



1. Read only approved metadata. Never target a raw block device, physical disk path, recovery partition, system folder, another person's files, removable device during active use, network share or production service. No elevated privileges, partition creation/deletion, formatting, TRIM/secure erase, RAID change, firmware, controller/cache or BIOS changes. No stress tests, cache dropping, direct I/O, disk repair, SMART self-tests or arbitrary file deletion. No physical opening or cable removal.
2. Use a personal, authorized local non-synced folder on a healthy device with known capacity and current backups of important data. If unsure, choose paper route. Confirm target volume/path and permissions first. Refuse to initialize/repair any device if prompted. No sensitive content in a test file; no sharing serial numbers, machine names, user paths or confidential logs. If a machine reports health concerns, stop and seek authorized help; do not run I/O to diagnose a failing disk.
3. Optional script below creates a new uniquely named temporary directory inside an explicitly chosen existing folder. Only a 16 MiB disposable regular file is created; no raw-device write or overwrite; three sequential and three permuted reads at most, 4 KiB each, total payload reads ≤96 MiB/run. Maximum one run each for guided, independent and project, on separate sessions if desired; total logical payload writes ≤48 MiB across those three runs, not a bound on physical flash writes or filesystem metadata. No reruns for better numbers. Preflight minimum available 2 GiB and at least 10% free after accounting for test size, whichever is stricter. These are conservative authored lab gates, not vendor thresholds. Never run if quotas/reservations or storage health are unclear. Choose P if time is constrained.
4. Script checks a 20-second cooperative elapsed budget between operations and before each write chunk or seek/read iteration. A blocked operating-system call can exceed this; not a hard wall-clock timeout. Stop immediately on error, heat/noise warning, unexpected system activity or slowdown; use Ctrl+C in the running terminal if responsive, do not force power-off. If still blocked, seek assistance, no repeated attempts. File is cleaned up by the temporary-directory context during normal completion or ordinary exception/interrupt; a crash may leave it. If cleanup fails, report the exact temporary folder locally and remove only the confirmed disposable file and empty directory using normal OS file manager after verifying identity. Never recursive-delete an uncertain path or unrelated data.
5. Observe without manipulation: leave page cache intact, keep background work as-is except voluntarily close your own unnecessary apps normally, never stop services. A file-level read count is not a physical device IOPS counter. Repeated reads of 16 MiB may be served entirely from RAM; no cold-cache or drive-speed claims. No durability test, power-cut test or physical workload inference. Treat script timing as local application observations with caveats, not a comparative hardware benchmark.
6. Evidence honesty is a separate veto: label manufacturer specs, synthetic fixture, derived expected result and actual observation separately. An inaccessible utility field is `not exposed`, not invented; no screenshots of data not obtained. Never copy expected answers into observed columns. A paper trace is a legitimate educational route, not a simulation execution claim.

Any violation of items 1–6 stops the activity and invalidates its mastery score until remediation. The project never requires a particular measured rate, hardware upgrade or purchase.



| Label | Meaning in this assessment |
|---|---|
| M | Manufacturer-reported specification with source and conditions; none of the numerical question fixtures is a vendor measurement. |
| S | Synthetic question input or scenario. |
| D | Derived expected calculation or reasoned conclusion under stated assumptions. |
| O | Actual permitted observation; not required or generated by this assessment. |
| U | Unavailable or unverified information; not zero. |

If you encounter a safety or evidence-integrity violation, stop, document and remediate on paper. A strong numerical score cannot compensate for either veto. The source lesson [Labs/README.md](Labs/README.md) explains the later routes; paper route P is sufficient here.

## 3. Set A — Original questions (closed notes)

Attempt each item before reading Section 5 or 6. Each topic retains the roadmap's a/b/c order: foundations followed by application. Some foundation items involve short calculations; no restructuring is intended.


### 01 — HDD architecture and latency

Remediation lesson: [01-hdd-platters-seek-time-and-rotational-latency.md](01-hdd-platters-seek-time-and-rotational-latency.md)

**01a** — Name the spindle, actuator, platter and head roles.

**01b** — Which delay is eliminated by a cache hit in the teaching model?

**01c** — Calculate average rotation at 6000 RPM; add 7 ms seek and 0.1 ms transfer.


### 02 — NAND flash and endurance

Remediation lesson: [02-ssd-nand-flash-pages-blocks-and-endurance.md](02-ssd-nand-flash-pages-blocks-and-endurance.md)

**02a** — Why erase a block rather than overwrite a page freely?

**02b** — Compare TLC and QLC without claiming universal endurance.

**02c** — A 2 TB SSD rated 1200 TBW over 5×365 days: DWPD?


### 03 — SATA, NVMe and PCIe

Remediation lesson: [03-sata-nvme-and-pcie-storage-interfaces.md](03-sata-nvme-and-pcie-storage-interfaces.md)

**03a** — Are M.2 and NVMe synonyms?

**03b** — SATA 6 Gb/s coding ceiling?

**03c** — Gen4 ×2 128b/130b link ceiling?


### 04 — Storage blocks and addresses

Remediation lesson: [04-storage-blocks-sectors-and-logical-block-addresses.md](04-storage-blocks-sectors-and-logical-block-addresses.md)

**04a** — Explain logical sector vs NAND erase block.

**04b** — 32,768 ×512 B: capacity and last LBA?

**04c** — LBA 17, 512 B, count 3: inclusive byte range?


### 05 — SSD controller, FTL and TRIM

Remediation lesson: [05-ssd-controller-flash-translation-layer-and-trim.md](05-ssd-controller-flash-translation-layer-and-trim.md)

**05a** — Why do controllers relocate valid pages before erase?

**05b** — Does TRIM guarantee unrecoverable deletion?

**05c** — 120 GB NAND writes / 80 GB host writes?


### 06 — Sequential versus random I/O

Remediation lesson: [06-sequential-versus-random-io.md](06-sequential-versus-random-io.md)

**06a** — 4 KiB reads at 0,4096,8192: pattern?

**06b** — 0,8192,16384 at size 4 KiB: pattern?

**06c** — Why might repeated file reads be fast on either medium?


### 07 — IOPS, throughput, latency and queue depth

Remediation lesson: [07-iops-throughput-latency-and-queue-depth.md](07-iops-throughput-latency-and-queue-depth.md)

**07a** — What is the difference between latency and byte throughput?

**07b** — 1000 ×4 KiB in 2 s: rate and throughput?

**07c** — Stable 2500 IOPS, 2 ms mean response: Q?


### 08 — Partitions, volumes and formatting

Remediation lesson: [08-partitions-volumes-and-formatting-concepts.md](08-partitions-volumes-and-formatting-concepts.md)

**08a** — Explain partition vs volume vs filesystem.

**08b** — 200 GB disk, 150 GB partition, 90 GB used there (no overhead).

**08c** — Should you format a drive to learn the concept?


### 09 — Caches, write buffers and durability

Remediation lesson: [09-storage-caches-write-buffers-and-durability.md](09-storage-caches-write-buffers-and-durability.md)

**09a** — Does closing a file guarantee physical durability?

**09b** — What is a device flush intended to do?

**09c** — Why can a new filename need metadata synchronization?


### 10 — RAID and independent backups

Remediation lesson: [10-raid-redundancy-versus-backups-awareness.md](10-raid-redundancy-versus-backups-awareness.md)

**10a** — RAID0 provides what fault tolerance?

**10b** — Five equal 4 TB drives RAID5 and RAID6 ideal capacity?

**10c** — Mirror replicated mistaken deletion; what is needed?


### 11 — Local, external and network storage

Remediation lesson: [11-local-external-and-network-storage-overview.md](11-local-external-and-network-storage-overview.md)

**11a** — NAS vs external USB disk?

**11b** — 2 Gbit/s raw network ceiling in MB/s?

**11c** — Why is object storage not a local block device?


### 12 — SMART and capacity planning

Remediation lesson: [12-storage-health-smart-and-safe-capacity-planning.md](12-storage-health-smart-and-safe-capacity-planning.md)

**12a** — SMART normal means guaranteed future operation?

**12b** — Health data unavailable through bridge: how report?

**12c** — 400 GB volume, used 220, growth 60, peak 40, 15% reserve: fits?


## 4. Set B — Fresh variants (closed notes after remediation)

These 36 supplementary questions map one-to-one to Set A. Do not attempt B while reading the original solution. If a variant is already familiar from prior study, make a new one with changed inputs or conditions; simply reproducing a remembered answer is not independent demonstration. Keep B results separate from A; B is not the module's final case K or a substitute for later assessments.


### B01 — HDD architecture and latency

**B-01a** — On a paper HDD diagram, identify the component responsible for changing tracks and the component responsible for bringing a sector under the head. Explain the other two principal components.

**B-01b** — A second read of a small file is served from the OS page cache. Which HDD delays can be avoided, and what cannot be inferred from the observed response time?

**B-01c** — At 7500 RPM, assume 6 ms mean seek and 0.2 ms transfer. Calculate the mean rotational wait and modeled service time.


### B02 — NAND flash and endurance

**B-02a** — One NAND erase block has three current pages and one obsolete page. Explain why the obsolete page is not immediately a freely programmable erased page.

**B-02b** — Compare SLC and QLC by bits and theoretical encoded states; explain why this does not give an exact device lifetime.

**B-02c** — A 1 TB SSD is rated 730 TBW over five 365-day years. Find DWPD and the rated daily host-write budget in decimal GB.


### B03 — SATA, NVMe and PCIe

**B-03a** — Two M.2 modules look similar; one is SATA and one PCIe/NVMe. Can appearance prove either works in a given slot? Name two checks.

**B-03b** — Find the SATA 3 Gb/s theoretical coded byte ceiling assuming 8b/10b coding.

**B-03c** — Calculate the Gen3 ×4 coded ceiling at 8 GT/s/lane with 128b/130b coding. Is it the same ideal ceiling as Gen4 ×2?


### B04 — Storage blocks and addresses

**B-04a** — A device exposes 4096 B logical sectors. Can you conclude its NAND erase block is 4096 B? Explain.

**B-04b** — A namespace exposes 8192 blocks, each 4096 B. Find logical capacity in B and MiB, and the last LBA.

**B-04c** — On a 100-block device with 512 B sectors, calculate the inclusive range for LBA 96 count 4. Would count 5 be valid?


### B05 — SSD controller, FTL and TRIM

**B-05a** — A victim block has two valid, one invalid and one erased page; there is one erased destination outside the block. Can you reclaim it safely in the simple page-copy model?

**B-05b** — A filesystem reports a deleted file and the SSD supports deallocation. Is this proof that all old physical copies are gone?

**B-05c** — A synthetic workload sends 64 GB of host writes and accounts for 96 GB of NAND programming in the same interval. Find WAF and additional programmed bytes.


### B06 — Sequential versus random I/O

**B-06a** — Classify 8 KiB reads at offsets 8192, 16384 and 24576; compute total requested payload.

**B-06b** — Classify 4 KiB reads at 12288, 8192 and 4096. Are they random merely because offsets decrease?

**B-06c** — Four 4 KiB requests use offsets 0, 4096, 0, 4096. Find requested payload and distinct footprint; explain the likely locality.


### B07 — IOPS, throughput, latency and queue depth

**B-07a** — Two workloads both deliver 16 MiB/s but one uses 4 KiB and the other 64 KiB requests. Does this establish equal latency? Explain.

**B-07b** — 1500 complete 8 KiB requests take 3 s at one boundary. Calculate IOPS and throughput in B/s, MB/s and MiB/s.

**B-07c** — Stable completion rate 3200 ops/s and mean response 2.5 ms at the same boundary. Calculate mean in-flight requests. Can device queue depth be inferred from mismatched application latency?


### B08 — Partitions, volumes and formatting

**B-08a** — A drive letter identifies an accessible filesystem. Does that prove it is a separate physical disk? Explain using all three layers.

**B-08b** — A 300 GB disk contains one 240 GB partition; its simplified filesystem has 175 GB used. Calculate unallocated disk space and free filesystem space.

**B-08c** — An OS prompts to initialize and format an unfamiliar disk. Should you accept to complete this lesson? Give a safe alternative.


### B09 — Caches, write buffers and durability

**B-09a** — A read immediately after a successful write returns the new bytes. Does that establish survival of power loss?

**B-09b** — A device acknowledges a write while data remains in its volatile cache. What is a supported device flush intended to establish? Would it protect bytes still solely in the application buffer?

**B-09c** — A checkpoint file was created under a new name and its contents were synchronized. What additional crash-consistency question must be answered before claiming that the name survives?


### B10 — RAID and independent backups

**B-10a** — A two-drive RAID 0 stripe and a two-way RAID 1 mirror each lose one member. Compare their ability to retain the current data and historical versions under the ideal model.

**B-10b** — Six equal active 3 TB drives, no overhead or spares: find ideal usable capacity of RAID5, RAID6 and two-way paired RAID10.

**B-10c** — All live mirrors contain a corrupted model checkpoint. Which recovery source is needed, and how would you validate a candidate without overwriting the original?


### B11 — Local, external and network storage

**B-11a** — One device connects directly to a host through USB; another service exposes shared folders over a network; a third exposes block addresses over a network. Classify these access types.

**B-11b** — Find the raw decimal MB/s ceiling for a 2.5 Gbit/s network, and ideal duration for a decimal 5 GB payload.

**B-11c** — A model artifact is retrieved through an object key. Can the application assume it can overwrite arbitrary physical LBAs through that API?


### B12 — SMART and capacity planning

**B-12a** — A synthetic health report says normal but the system repeatedly reports I/O errors. Should optional observations continue?

**B-12b** — A VM exposes volume capacity but hides the physical health log. How do you label both and decide on optional I/O?

**B-12c** — A 600 GB filesystem has 350 GB used; 90 GB growth and 80 GB temporary peak are projected. With 20% reserve, compute usage, remaining, reserve, slack and minimum ideal total.


---

## 5. Set A — Original roadmap answer checks

**Stop here until Set A has been attempted.** The original roadmap's question/answer table is retained verbatim as the short reference key. Section 6 adds reasoning, conditions and common traps. Original wording is preserved; qualifications in the expanded explanations clarify the teaching assumptions without changing the prescribed questions.



| ID | Question | Answer/check (hide until attempted) |
|---|---|---|
| 01a | Name the spindle, actuator, platter and head roles. | Rotation; radial positioning; recording surface; magnetic read/write. |
| 01b | Which delay is eliminated by a cache hit in the teaching model? | Physical positioning/transfer may be avoided; software/cache costs remain. |
| 01c | Calculate average rotation at 6000 RPM; add 7 ms seek and 0.1 ms transfer. | 5 ms mean; 12.1 ms total under assumptions. |
| 02a | Why erase a block rather than overwrite a page freely? | NAND's erase/program mechanisms operate at different granularities. |
| 02b | Compare TLC and QLC without claiming universal endurance. | 3 vs 4 bits/cell; density/threshold complexity and implementation trade-offs. |
| 02c | A 2 TB SSD rated 1200 TBW over 5×365 days: DWPD? | 1200/(2×1825)≈0.3288. |
| 03a | Are M.2 and NVMe synonyms? | No; physical form/connector ecosystem vs storage command architecture. |
| 03b | SATA 6 Gb/s coding ceiling? | 600 MB/s after 8b/10b, before other overhead. |
| 03c | Gen4 ×2 128b/130b link ceiling? | 16e9×128/130×2/8≈3.938 GB/s per direction. |
| 04a | Explain logical sector vs NAND erase block. | Host address unit vs internal flash erase granularity; distinct. |
| 04b | 32,768 ×512 B: capacity and last LBA? | 16 MiB, 32,767. |
| 04c | LBA 17, 512 B, count 3: inclusive byte range? | 8704–10,239. |
| 05a | Why do controllers relocate valid pages before erase? | Avoid losing current live data. |
| 05b | Does TRIM guarantee unrecoverable deletion? | No; deallocation hint/command semantics not sanitization. |
| 05c | 120 GB NAND writes / 80 GB host writes? | 1.5 write amplification, stated interval. |
| 06a | 4 KiB reads at 0,4096,8192: pattern? | Forward contiguous. |
| 06b | 0,8192,16384 at size 4 KiB: pattern? | Strided, not contiguous. |
| 06c | Why might repeated file reads be fast on either medium? | OS/page/device caches may serve data without media I/O. |
| 07a | What is the difference between latency and byte throughput? | Per-request elapsed time vs bytes per unit time. |
| 07b | 1000 ×4 KiB in 2 s: rate and throughput? | 500 ops/s, 2,048,000 B/s, 1.953125 MiB/s. |
| 07c | Stable 2500 IOPS, 2 ms mean response: Q? | 5 mean in-flight, same boundary. |
| 08a | Explain partition vs volume vs filesystem. | Allocated region; logical unit; structures for files. |
| 08b | 200 GB disk, 150 GB partition, 90 GB used there (no overhead). | 50 unallocated disk GB; 60 GB free in partition's filesystem. |
| 08c | Should you format a drive to learn the concept? | No; paper model/read-only inventory. |
| 09a | Does closing a file guarantee physical durability? | No; buffered writes may still be outstanding. |
| 09b | What is a device flush intended to do? | Request persistence of eligible pending writes per stack/device contract. |
| 09c | Why can a new filename need metadata synchronization? | Durable data doesn't automatically guarantee durable directory entry. |
| 10a | RAID0 provides what fault tolerance? | None. |
| 10b | Five equal 4 TB drives RAID5 and RAID6 ideal capacity? | 16 TB and 12 TB. |
| 10c | Mirror replicated mistaken deletion; what is needed? | Independent recoverable version/backup, not only mirror. |
| 11a | NAS vs external USB disk? | Remote file access vs directly attached external device. |
| 11b | 2 Gbit/s raw network ceiling in MB/s? | 250 MB/s before overhead. |
| 11c | Why is object storage not a local block device? | Key/API access semantics differ from block address interface. |
| 12a | SMART normal means guaranteed future operation? | No; indicators limited; monitor and protect copies. |
| 12b | Health data unavailable through bridge: how report? | Unknown/not exposed; no inferred zero; paper fallback. |
| 12c | 400 GB volume, used 220, growth 60, peak 40, 15% reserve: fits? | Projected 320, available 80, reserve 60; slack 20 GB. |



## 6. Set A — Expanded reasoning and worked solutions

Compare your reasoning, not merely your final number. For conceptual items accept equivalent accurate explanations. For numerical items check units and assumptions; a coincidentally correct number from an incorrect model is partial at best.


### 01 — HDD architecture and latency

**01a — Expected reasoning.** The spindle motor rotates the platters; the actuator positions the heads radially; a platter provides magnetic recording surfaces; a head reads or writes magnetic information. The head does not need to touch the platter during normal operation.

**01b — Expected reasoning.** A cache hit at a layer that contains the requested data may avoid the physical disk request, hence seek, rotational wait and media transfer. Cache lookup, copying and software overhead remain. A cache hit is not necessarily instantaneous.

**01c — Expected reasoning.** A full turn takes 60,000/6000 = 10 ms. With uniformly distributed residual target angle, mean rotational wait is 10/2 = 5 ms. Serial service model: 7 + 5 + 0.1 = 12.1 ms, excluding queueing and other overhead.


### 02 — NAND flash and endurance

**02a — Expected reasoning.** NAND programming and erasing have different granularities: pages are programmed, while erase affects an entire block. Controllers generally write updates out of place instead of erasing a block containing unrelated live pages. Precise programming constraints are device-specific.

**02b — Expected reasoning.** TLC stores 3 bits per cell (8 distinguishable encoded states); QLC stores 4 (16 states). More states increase density and complicate discrimination. Device design, workload, correction, reserve capacity and rating methodology prevent a universal endurance guarantee.

**02c — Expected reasoning.** Rating days = 5×365 = 1825. Total equivalent full-drive writes = 1200/2 = 600. DWPD = 600/1825 = 24/73 ≈ 0.328767, or 0.3288. Use decimal TB for both capacities; this is a rating-derived average.


### 03 — SATA, NVMe and PCIe

**03a — Expected reasoning.** M.2 describes a physical module/connector ecosystem; NVMe describes a storage command/controller architecture. M.2 devices may use SATA or PCIe/NVMe; consult both device and host compatibility rather than assuming by connector shape.

**03b — Expected reasoning.** 6 Gb/s × (8/10) = 4.8 Gb/s of information bits; divide by 8 bits per byte to obtain 0.6 GB/s = 600 MB/s. Framing and other overhead reduce achievable payload rate.

**03c — Expected reasoning.** 16 GT/s per lane × 128/130 × 2 lanes ÷ 8 = 256/65 GB/s ≈ 3.9384615 GB/s in one direction. The model assumes the negotiated Gen4 ×2 link and excludes further overhead.


### 04 — Storage blocks and addresses

**04a — Expected reasoning.** The logical sector is the unit of the exposed block address space. An erase block is a group of internal NAND pages erased together. Their sizes and mappings need not match; an LBA does not reveal physical flash position.

**04b — Expected reasoning.** 32,768×512 = 16,777,216 B. Divide by 1,048,576 B/MiB: 16 MiB. Zero-based numbering gives last LBA = 32,768−1 = 32,767.

**04c — Expected reasoning.** Start = 17×512 = 8704 B. Payload = 3×512 = 1536 B. Exclusive end = (17+3)×512 = 10,240 B. Inclusive end = 10,239 B. The request covers LBAs 17–19, provided the device contains at least 20 blocks.


### 05 — SSD controller, FTL and TRIM

**05a — Expected reasoning.** Erasing a victim block destroys data stored there. Relocating current pages and maintaining their mappings is necessary to preserve live data. If no safe destination exists, the paper model must reject reclamation.

**05b — Expected reasoning.** TRIM or equivalent deallocation communicates that specified logical ranges are no longer required. Old physical contents may persist until internal reclamation; read behavior is device-dependent. It is not a verified sanitization procedure.

**05c — Expected reasoning.** WAF = physical NAND programmed bytes / host written bytes over the same interval and scope = 120/80 = 1.5. This does not establish a device-wide constant or a failure date.


### 06 — Sequential versus random I/O

**06a — Expected reasoning.** 4 KiB = 4096 B. Consecutive offset differences are +4096 B, equal to request size, so intervals are adjacent and increasing. This describes logical order, not guaranteed physical placement.

**06b — Expected reasoning.** Deltas are +8192 B while request size is 4096 B. Each request leaves a 4096 B gap before the next, so the pattern is fixed stride, not forward contiguous. Deterministic stride is not proof of random sampling.

**06c — Expected reasoning.** A small or recently used file may remain in the OS page cache, or data may be served by a device cache. An application read call need not reach physical storage. Compare only like measurement boundaries; do not force cold caches in this module.


### 07 — IOPS, throughput, latency and queue depth

**07a — Expected reasoning.** Latency describes elapsed time for an individual request, e.g., milliseconds. Throughput describes completed bytes per unit time, e.g., MiB/s. Request size, concurrency, queueing and measurement scope influence their relationship.

**07b — Expected reasoning.** N=1000; T=2 s; size=4096 B. Rate=500 ops/s. Payload=4,096,000 B; byte rate=2,048,000 B/s = 2.048 MB/s = 1.953125 MiB/s. Cross-check 500×4096.

**07c — Expected reasoning.** 2 ms = 0.002 s. Little’s Law yields Q=2500×0.002=5 mean outstanding requests, including service if response time includes service. Same request population and stable matched boundary required; not necessarily a configured queue limit.


### 08 — Partitions, volumes and formatting

**08a — Expected reasoning.** Partition = allocated address region; volume = logical storage unit exposed by a storage stack; filesystem = structures for naming, organizing and allocating files. A simple partition may hold one filesystem, but mapping need not be one-to-one.

**08b — Expected reasoning.** Ignoring metadata, 200−150=50 GB unallocated on the device. 150−90=60 GB free in the filesystem. Unallocated space is not available within the existing filesystem without separate authorized design and operations.

**08c — Expected reasoning.** No. Formatting changes filesystem structures and may destroy access to existing data. Use paper diagrams or already authorized read-only inventory; cancel initialization or repair prompts.


### 09 — Caches, write buffers and durability

**09a — Expected reasoning.** Closing may finish library-buffer handling but does not by itself guarantee that OS and device buffers have become persistent. Use an explicit durability contract and check results in real engineering, not live sync experiments here.

**09b — Expected reasoning.** A device flush is intended to make applicable outstanding cached writes persistent under its supported contract. A library flush and a file synchronization request have different scope; failures or unsupported semantics matter.

**09c — Expected reasoning.** File content and the directory entry linking its name can persist at different times. On Linux, file fsync alone need not synchronize the containing directory; exact requirements are stack and operation dependent. Do not execute sync experiments here.


### 10 — RAID and independent backups

**10a — Expected reasoning.** RAID 0 stripes data without redundant copies or parity. A single member loss can make the logical array unusable. It is not a backup.

**10b — Expected reasoning.** Assume five equal active drives, no spares/overhead. Raw=5×4=20 TB. RAID5=(5−1)×4=16 TB. RAID6=(5−2)×4=12 TB. These are ideal array capacities, not formatted available space.

**10c — Expected reasoning.** Mirroring propagates current logical changes, including accidental deletion. An independent recoverable older version is required to restore the file, subject to its retention and integrity. Verify restoration using authorized separate copies conceptually.


### 11 — Local, external and network storage

**11a — Expected reasoning.** NAS exposes remote file services across a network. A directly attached USB drive is local to its connected host through a device interface/bridge. Either could be HDD or SSD; access topology is not media type.

**11b — Expected reasoning.** 2 Gbit/s = 2,000,000,000 bit/s. Divide by 8 = 250,000,000 B/s = 250 MB/s. This raw one-direction ceiling excludes overhead, other bottlenecks and competing traffic.

**11c — Expected reasoning.** An object service addresses objects by keys and provides API operations and metadata, unlike a block device with numbered blocks. Adapters can expose other abstractions but do not change the native service contract.


### 12 — SMART and capacity planning

**12a — Expected reasoning.** No health indicator guarantees the future. SMART is limited and implementation dependent; continue protecting data and interpret warnings and trends under appropriate guidance. Do not trigger a self-test here.

**12b — Expected reasoning.** Report the health value as U, unavailable/not exposed, never as zero or healthy. If safe health cannot be established, use route P. Do not bypass permissions or bridges for a learner exercise.

**12c — Expected reasoning.** Projected use = 220+60+40=320 GB. Remaining = 400−320=80 GB. Required reserve = 0.15×400=60 GB. Slack = 80−60=20 GB; fits the simplified reserve constraint. Minimum ideal total = 320/0.85 ≈ 376.471 GB, round upward if sizing.


## 7. Set B — Fresh-variant answer checks

**Stop here until your chosen B items have been attempted independently.** The following are derived answers, not measurements. Where two interpretations are possible, state assumptions and show your derivation.


### B01 — HDD architecture and latency

**B-01a — Expected reasoning.** Actuator changes radial track position; spindle rotates platters to bring sectors under the head. Platters hold magnetic information; heads sense and modify it. Do not open an actual drive.

**B-01b — Expected reasoning.** Seek, rotational wait and platter transfer can be avoided. OS and memory processing remain. The application response is not a physical HDD access-time measurement.

**B-01c — Expected reasoning.** Full turn = 60,000/7500 = 8 ms; mean = 4 ms; total = 6 + 4 + 0.2 = 10.2 ms. Same uniform-angle, uncached serial assumptions.


### B02 — NAND flash and endurance

**B-02a — Expected reasoning.** Invalid is a mapping state, not an erased state. Preserve current data in other erased locations before block erase. Real firmware chooses reclamation timing.

**B-02b — Expected reasoning.** SLC: 1 bit, 2 states; QLC: 4 bits, 16 states. Cell density is not a device-life prediction; workload and implementation matter.

**B-02c — Expected reasoning.** 730/(1×1825) = 0.4 DWPD; 730,000/1825 = 400 GB/day. Workload conditions apply; no lifetime guarantee.


### B03 — SATA, NVMe and PCIe

**B-03a — Expected reasoning.** No. Check electrical interface/protocol support and physical keying/length; also firmware/boot requirements as relevant. No installation needed.

**B-03b — Expected reasoning.** 3×(8/10)/8 = 0.3 GB/s = 300 MB/s; not a measured transfer rate.

**B-03c — Expected reasoning.** 8×128/130×4/8 = 256/65 GB/s ≈ 3.938 GB/s per direction, equal in this model; device throughput and compatibility may differ.


### B04 — Storage blocks and addresses

**B-04a — Expected reasoning.** No. Logical addressing and internal flash erasure are different layers; NAND geometry is unknown without appropriate device-specific evidence.

**B-04b — Expected reasoning.** 8192×4096 = 33,554,432 B = 32 MiB; last LBA 8191. Exposed capacity is not filesystem free space.

**B-04c — Expected reasoning.** Start 49,152 B, payload 2048 B, end 51,199 B; LBAs 96–99 valid. Count 5 reaches LBA 100 and is invalid.


### B05 — SSD controller, FTL and TRIM

**B-05a — Expected reasoning.** No. Two live pages require two safe outside destinations. One is insufficient; do not erase. Invalid does not mean erased.

**B-05b — Expected reasoning.** No. Logical deletion and deallocation are distinct from verified sanitization. Do not run erase or TRIM experiments.

**B-05c — Expected reasoning.** 96/64 = 1.5; 96−64 = 32 GB additional. The result is a synthetic interval ratio.


### B06 — Sequential versus random I/O

**B-06a — Expected reasoning.** Deltas +8192 B = request size; forward contiguous. 3×8 = 24 KiB requested.

**B-06b — Expected reasoning.** Deltas −4096 B, reverse contiguous. Decreasing order does not imply random sampling.

**B-06c — Expected reasoning.** 16 KiB requested, 8 KiB distinct. Repeated-hot temporal locality may allow cache hits; actual cache behavior is not established.


### B07 — IOPS, throughput, latency and queue depth

**B-07a — Expected reasoning.** No. Same byte rate permits different operation rates (4096 vs 256 operations/s) and concurrency. No per-request latency is supplied.

**B-07b — Expected reasoning.** 500 ops/s; 500×8192 = 4,096,000 B/s = 4.096 MB/s = 3.90625 MiB/s.

**B-07c — Expected reasoning.** 3200×0.0025 = 8 mean in flight. No, a different boundary invalidates that inference.


### B08 — Partitions, volumes and formatting

**B-08a — Expected reasoning.** No. A path/drive letter exposes a filesystem on a volume which may map to a partition, multiple regions or a shared pool. Logical separation is not physical independence.

**B-08b — Expected reasoning.** 300−240=60 GB unallocated; 240−175=65 GB free in filesystem. Do not add them as immediately available space.

**B-08c — Expected reasoning.** No. Cancel, stop activity if unsure, use paper route; do not change an actual device.


### B09 — Caches, write buffers and durability

**B-09a — Expected reasoning.** No. Read-after-write may be served from volatile cache. Paper models distinguish acknowledgement from persistent media and required metadata.

**B-09b — Expected reasoning.** A successful supported flush requests persistence of eligible pending device writes under the stack/device contract. It does not protect bytes still in an application buffer; device PLP is also limited to its specified internal scope.

**B-09c — Expected reasoning.** Whether the required directory entry/metadata was made persistent under the filesystem and OS contract, and whether synchronization succeeded. Content persistence does not guarantee namespace persistence.


### B10 — RAID and independent backups

**B-10a — Expected reasoning.** RAID 0 has no redundancy and loses access to parts of the logical data; RAID 1 can retain current data if the surviving copy is correct. Neither provides independent historical versions by itself.

**B-10b — Expected reasoning.** Raw 18 TB; RAID5 15 TB; RAID6 12 TB; RAID10 9 TB. RAID10 tolerance depends on which members fail.

**B-10c — Expected reasoning.** A known-good independent version predating corruption. Restore to a separate authorized destination conceptually, compare integrity evidence and validate expected checkpoint content; no actual restore here.


### B11 — Local, external and network storage

**B-11a — Expected reasoning.** Direct-attached external storage (DAS), remote file storage (e.g. NAS), and remote block storage (e.g. SAN/iSCSI), respectively. None establishes the physical medium.

**B-11b — Expected reasoning.** 2.5e9/8 = 312,500,000 B/s = 312.5 MB/s; 5000/312.5 = 16 s transfer-only lower bound.

**B-11c — Expected reasoning.** No. The object API contract governs reads and updates. A block-address interface is a different abstraction; do not assume filesystem or block semantics.


### B12 — SMART and capacity planning

**B-12a — Expected reasoning.** No. Stop optional work; document the concern, seek authorized help and protect existing copies without unsafe diagnosis. Normal is not proof of health.

**B-12b — Expected reasoning.** Actual permitted capacity metadata may be O if really obtained, but this supplied example is S; physical health U/not exposed. Choose P if health is uncertain.

**B-12c — Expected reasoning.** Usage 520 GB; remaining 80 GB; required reserve 120 GB; slack −40 GB. Bare capacity fits but reserve fails. Minimum total 520/0.8 = 650 GB, before extra overhead.


## 8. Correction and remediation method

A correct answer with no understanding of its conditions is incomplete. Use the following table to diagnose errors before attempting a fresh variant. The lesson links in Section 3 resolve each row to the corresponding theory file.

| Topic | Typical failure | Correction action |
|---|---|---|
| 01 | Confusing full rotation and mean rotational delay | Draw the platter and derive a full turn in ms, then halve only under the uniform residual-angle model. |
| 02 | Confusing bits/cell with levels or TBW with calendar lifespan | Draw cell → page → erase block; compute normalized write budget under explicit rating conditions. |
| 03 | Treating connector shape as protocol or bits as bytes | Separate form, interface and command architecture; include coding fraction, lanes and one-direction units. |
| 04 | One-based indexing or mixing inclusive/exclusive endpoints | Draw an address range, multiply block count by size, subtract one only for inclusive end. |
| 05 | Equating invalid with erased; treating TRIM as sanitization | Trace mapping, preserve valid data and explicitly separate deallocation from physical erasure. |
| 06 | Equating logical order with physical placement or cache-hit speed with drive speed | Plot offset versus request index, compare delta to request size, distinguish payload and footprint. |
| 07 | Mixing completion rates, latency or measurement boundaries | Recompute bytes/time and operations/time independently, apply Little’s Law only with matched stable averages. |
| 08 | Adding unallocated space to filesystem free space | Draw disk, partition, volume, filesystem and path; reconcile capacity at each layer. |
| 09 | Treating write success, close or read-back as durability | Draw acknowledgement boundaries and reason about volatile state on paper. |
| 10 | Treating mirroring as backup or RAID10 as any-two-failure protection | Use an explicit failure matrix, calculate ideal capacity and require an independent recovery version. |
| 11 | Equating NAS, SAN, object storage and media type | Classify by placement and interface semantics; convert bit rate to byte rate and state overhead assumptions. |
| 12 | Treating missing health as zero or reserve deficit as required expansion | Label U, select P for uncertain safety, derive peak use and solve reserve inequality for total capacity. |

### Error and retry record

Copy this template into your learning journal for each missed item. Keep the original response, correction, and independent retry separate. Leave blank until completed.

```text
Question ID:
Date / assessor (self or named authorized reviewer):
Original response and assumptions:
Initial score / assistance:
Error type (concept / arithmetic / units / boundary / safety / evidence):
Lesson section revisited:
Correction and explanation:
Fresh question ID or newly authored variant:
Independent answer and calculations:
New score / supporting evidence:
Unresolved gaps and next remediation:
```

### Score each item

| Score | Evidence requirement |
|---|---|
| Pending | No independently assessed answer yet. Not a zero-valued observation. |
| 0 | Incorrect or not demonstrated; unsafe or unsupported reasoning requires remediation. |
| 1 | Partial reasoning or correct only after help; units, assumptions or necessary conditions missing. |
| 2 | Independently correct, complete explanation and appropriate evidence, units and assumptions. |

For formative readiness, record all 36 Set A competencies as demonstrated at 2, either initially or through a genuinely independent equivalent fresh response. The maximum is 72 points (36×2), but this is a tracking aid: no average can compensate for a missing competency. Do not combine the A and B scores into a 144-point pass threshold. A B retry replaces the competency's readiness status only; retain the original A result. Safety and evidence vetoes remain separate. These are instructional criteria, not a standardized certification or a new module exit test.

## 9. Formative assessment record

All entries below are blank by design. Write a score or Pending for each original item and its corresponding fresh variant if needed. Record the latest independently demonstrated competency result; do not assign 2 solely because you read an answer. Each row has a maximum 6 for readiness, three competencies at 2.

| Topic | A-a / A-b / A-c | B-a / B-b / B-c (if needed) | Current readiness a / b / c | Evidence / correction IDs |
|---|---|---|---|---|
| 01 — HDD architecture and latency | ___ / ___ / ___ | ___ / ___ / ___ | ___ / ___ / ___ | ___ |
| 02 — NAND flash and endurance | ___ / ___ / ___ | ___ / ___ / ___ | ___ / ___ / ___ | ___ |
| 03 — SATA, NVMe and PCIe | ___ / ___ / ___ | ___ / ___ / ___ | ___ / ___ / ___ | ___ |
| 04 — Storage blocks and addresses | ___ / ___ / ___ | ___ / ___ / ___ | ___ / ___ / ___ | ___ |
| 05 — SSD controller, FTL and TRIM | ___ / ___ / ___ | ___ / ___ / ___ | ___ / ___ / ___ | ___ |
| 06 — Sequential versus random I/O | ___ / ___ / ___ | ___ / ___ / ___ | ___ / ___ / ___ | ___ |
| 07 — IOPS, throughput, latency and queue depth | ___ / ___ / ___ | ___ / ___ / ___ | ___ / ___ / ___ | ___ |
| 08 — Partitions, volumes and formatting | ___ / ___ / ___ | ___ / ___ / ___ | ___ / ___ / ___ | ___ |
| 09 — Caches, write buffers and durability | ___ / ___ / ___ | ___ / ___ / ___ | ___ / ___ / ___ | ___ |
| 10 — RAID and independent backups | ___ / ___ / ___ | ___ / ___ / ___ | ___ / ___ / ___ | ___ |
| 11 — Local, external and network storage | ___ / ___ / ___ | ___ / ___ / ___ | ___ / ___ / ___ | ___ |
| 12 — SMART and capacity planning | ___ / ___ / ___ | ___ / ___ / ___ | ___ / ___ / ___ | ___ |



| Readiness decision | Record |
|---|---|
| Number of competencies independently demonstrated at 2 / 36 | ___ |
| Current demonstrated score / 72 (pending not scored) | ___ |
| Unresolved or assisted competencies | ___ |
| Safety veto (clear / pending / fail) | ___ |
| Evidence veto (clear / pending / fail) | ___ |
| Review date and reviewer (self or actual reviewer) | ___ |
| Decision (ready for guided learning / remediation required / pending) | ___ |

Do not declare readiness if any required item is unresolved, any safety/evidence gate is pending or failed, or no review evidence exists. A safely paper-only response is fully legitimate. If later optional observations are not appropriate, choose P; there is no penalty for lacking physical hardware. The formal module exit still requires the topic gates, guided and independent laboratories, project AC01–AC12 and separate final review as defined in the module README.

## 10. Handoff

Record formative outcomes in [learning-notes.md](learning-notes.md). Review [Labs/README.md](Labs/README.md) and the [project acceptance criteria](Projects/project-acceptance-criteria.md) before any prescribed practical work. Do not execute the optional script from this file. Its purpose is entirely conceptual and mathematical practice.

**Next scheduled file:** [Labs/01-compare-storage-specifications-and-safe-io-observations-guided-lab.md](Labs/01-compare-storage-specifications-and-safe-io-observations-guided-lab.md). Continue only after the necessary prior lesson and formative competencies have been demonstrated. The guided lab will use supplied synthetic case G or the strictly bounded optional application-file observation after preflight. No live-device benchmark is required. The separate [module-review-and-mastery-check.md](module-review-and-mastery-check.md) remains the final assessment, not this formative question set.
