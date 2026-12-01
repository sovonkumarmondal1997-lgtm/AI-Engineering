# Learning Notes — Storage Devices and Data Persistence

**Version:** 1.0 · editable learner journal (instructional template)  
**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C02-Computer Hardware and Processor Architecture/`  
**Module:** `06-Storage-Devices-and-Data-Persistence/`

Start with the [module README](README.md). This is your own working learning record, not a second textbook and not a completed assessment. All blanks, unchecked items, dates, scores and evidence locations belong to you. The goals, prompts and illustrative examples are supplied for learning; none is an assertion of your progress, equipment, measurements or mastery. Use a personal authorized learning copy and keep your original attempts and corrections. Do not replace the reference lesson files with your notes.

## 1. How to maintain this journal

The purpose of note-taking here is to explain a mechanism from memory, calculate a result with units, make an explicit prediction and test your reasoning. A copied definition or correct numerical answer obtained by guessing is not sufficient. Follow the numbered lessons in order; return to the corresponding row after reading each lesson. Begin by recalling the prerequisite, not by memorizing the answer key.

1. Set a date and goal. Read the lesson and close its worked examples. Write an explanation in your own words that covers what the component or metric means, why it matters and how it interacts with its neighbors.
2. Draw your own small labeled diagram or write a formula with definitions. Record the observation boundary, device/workload assumptions and units before arithmetic. If the task is qualitative, explain the failure or data-flow boundary instead of inventing numbers.
3. Attempt the fresh prompt before using any solution or mentor guidance. Record intermediate steps and the initial result. The prompts in Section 4 are supplied synthetic exercises; you may instead use a fresh equivalent from the lesson if you record its inputs and source.
4. Independently check the attempt with an alternative derivation, calculator, labeled diagram, or documented source. If you discover an error, retain the original attempt. Append the correction, cause and new independent test; link to the error register.
5. Attach a relative evidence alias (for example `E-N07-01`, not a private filesystem path). Record evidence type, source ID and exact device/model/version where appropriate. Explain missing information; never assume it is zero.
6. Assign an honest 0–2 self-score using Section 8. Mark pending if not assessed. Schedule retrieval after 1–3 days, and revisit relevant notes before labs, project and the later capstone. On each retry use new numbers or a new reasoning scenario; do not promote guided work directly to score 2.

Write short paragraphs and units in the tables. For multi-line sketches or detailed derivations, put the content in the expandable journal area for that topic and record its local heading/alias in the master row. Markdown tables are intentionally editable; a wide table is a compact index, not a requirement to fit the full reasoning into one cell. Avoid using literal vertical bars inside cells unless escaped. Keep additions in a learner-owned working copy.

### 1.1 Prerequisite recall record

| Date | Prerequisite recall | My independent attempt / explanation | Correction or fresh variant | Score (0–2 or pending) | Evidence alias |
|---|---|---|---|---|---|
| | Safety, authorization, and source evaluation | | | | |
| | CPU, RAM, controller, secondary storage | | | | |
| | Bytes/bits, decimal and binary units | | | | |
| | Stored state and volatility | | | | |
| | Byte addresses and load/store | | | | |
| | Locality, latency and bandwidth | | | | |

Consult the module README diagnostic before proceeding. Any weak core prerequisite is remediated before the related lesson. No calendar deadline overrides safety or readiness.

## 2. Evidence, sources and safety

Use the exact evidence labels below for each result. The route selection (P or O) is separate from the label on an individual record. Use S for an input and D for your prediction/calculation from that input; do not put D in an O column. A device datasheet claim is M, not O. A paper-only report is valid; no observation is mandatory. A date or device detail that has not been obtained must stay blank or U. Do not assign a source ID to a source you did not actually consult.

| Label | Meaning | What to record |
|---|---|---|
| M | Manufacturer-reported | Exact part number, capacity variant, document/revision, row/footnote, conditions, date and unit. No measured claim. |
| S | Synthetic input | Fixture ID or all invented inputs, including boundaries and assumptions. |
| D | Derived expected result | Calculation or reasoned prediction, inputs, steps, units, verification method and limitations. |
| O | Actual permitted observation | Actual redacted output, date, authorized method/version, boundary, workload and limitations. Only after execution. |
| U | Unavailable/unverified | Field, reason, scope, and what would be required to resolve it; never substitute zero. |

**Safety contract:** read [README.md](README.md) and [Labs/README.md](Labs/README.md) before any practical activity. This journal requires no commands or I/O execution. Prefer paper track P if health, backup, permissions, space or tool availability is uncertain. The optional O route is allowed only under every preflight condition in the README and laboratory instructions. No physical opening, raw device access/writes, elevated privileges, formatting, repartitioning, repair, SMART self-tests, firmware/cache changes, direct I/O, cache eviction, destructive operations, power-cut experiments or production/network targets. Never use important files. Record the stop reason and switch to P instead of trying again for a better timing. Do not change existing settings to obtain a missing field. Review exact model/vendor definitions when interpreting health; a reported pass is not a guarantee.

For O only, the approved lab recipe creates a uniquely named temporary directory in an authorized existing local non-synced folder: at most one run per guided lab, independent lab and project, 16 MiB disposable logical payload write/run, 96 MiB logical payload reads/run (three forward and three permuted traversals, 4096 reads of 4 KiB each), at most 48 MiB cumulative logical payload writes. Free space after accounting for the file must be at least 2 GiB or 10% of filesystem capacity, whichever is stricter. Cooperative budget 20 seconds (a blocked OS call can exceed it). These are instructional limits, not physical NAND-write guarantees. Do not run the recipe from this journal or run additional tests for notes; record only authorized observations already obtained in the designated practical files. If an operation fails or health is uncertain, stop and seek authorized help rather than escalating privilege. Protect important data and redact personal paths, device serial numbers, hostnames, private logs and credentials.

### 2.1 Source and evidence register (editable)

Suggested R-identifiers appear in Section 4 and correspond to the parent roadmap's Section 11. They are navigation cues only, not evidence of consultation. Record an actual source or fixture identifier and precise locator in the following table once you have used it. Exact model/version is necessary for a device-specific claim; use `N/A — synthetic` for a purely paper case. Record conflicting specifications separately with their conditions, not an average. Source identifiers in the journal are necessary for traceability, not a bibliography of research performed by the learner.

| Record ID | Date accessed / observed | Source ID, title or fixture | Exact model/capacity and document/tool version | Row, section, footnote or evidence alias | Evidence label | Value, unit, scope and workload | Limitations / unresolved field |
|---|---|---|---|---|---|---|---|
| | | | | | | | |
| | | | | | | | |
| | | | | | | | |

### 2.2 Example of correct evidence separation (illustrative only)

The following is the roadmap's example of a corrected note, not your work or a hardware result: “06/07, 2000 operations/s ×4096 B =8.192 MB/s, synthetic calculation, not measured; initially forgot bytes; corrected.”

| Record | Label | Statement |
|---|---|---|
| DEMO-S | S | Synthetic rate 2000 completed operations/s; fixed full request size 4096 B at the same application boundary. |
| DEMO-D | D | 2000 ops/s × 4096 B/op = 8,192,000 B/s = 8.192 MB/s = 7.8125 MiB/s. |
| DEMO-U | U | Actual drive IOPS, measured byte rate, cache state and device identity not obtained. |

The check is to multiply the decimal MB/s by 1,000,000 and binary MiB/s by 1,048,576 to recover the same byte rate. Record the initial omission of units without deleting it; use a fresh count and request size for the next independent attempt. Do not insert DEMO records into your assessed tracker as personal evidence.

## 3. Master topic log — one dated row per topic

Use the fields below for all twelve topics. A brief entry or alias may point to the corresponding detailed worksheet; a heading link alone does not establish that a field is complete. The filename and goal are supplied, while all learner-specific cells are deliberately empty. Add new dated rows if you revisit a topic rather than overwriting the first attempt. If a source or observation is not applicable, say why in the row. Self-score only after checking the attempt.

| Date | Filename | Goal | Own explanation | Diagram or formula | Assumptions and units | Worked attempt (before answer) | Correction | Source ID and exact model/version | Evidence type | Remaining question | Revisit trigger | Self-score 0–2 | Evidence location |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
|  | [01-hdd-platters-seek-time-and-rotational-latency.md](01-hdd-platters-seek-time-and-rotational-latency.md) | Explain mechanical positioning and estimate access time. |  |  |  |  |  |  |  |  |  |  |  |
|  | [02-ssd-nand-flash-pages-blocks-and-endurance.md](02-ssd-nand-flash-pages-blocks-and-endurance.md) | Explain NAND organization and rated write endurance. |  |  |  |  |  |  |  |  |  |  |  |
|  | [03-sata-nvme-and-pcie-storage-interfaces.md](03-sata-nvme-and-pcie-storage-interfaces.md) | Distinguish form factor, link and command protocol; calculate coded ceiling. |  |  |  |  |  |  |  |  |  |  |  |
|  | [04-storage-blocks-sectors-and-logical-block-addresses.md](04-storage-blocks-sectors-and-logical-block-addresses.md) | Use zero-based LBA, byte ranges and sector alignment. |  |  |  |  |  |  |  |  |  |  |  |
|  | [05-ssd-controller-flash-translation-layer-and-trim.md](05-ssd-controller-flash-translation-layer-and-trim.md) | Trace out-of-place writes, deallocation and reclamation. |  |  |  |  |  |  |  |  |  |  |  |
|  | [06-sequential-versus-random-io.md](06-sequential-versus-random-io.md) | Classify file-offset patterns under equal payload conditions. |  |  |  |  |  |  |  |  |  |  |  |
|  | [07-iops-throughput-latency-and-queue-depth.md](07-iops-throughput-latency-and-queue-depth.md) | Compute rate, byte throughput and mean occupancy with explicit scope. |  |  |  |  |  |  |  |  |  |  |  |
|  | [08-partitions-volumes-and-formatting-concepts.md](08-partitions-volumes-and-formatting-concepts.md) | Separate disk allocation, volume, filesystem and available space. |  |  |  |  |  |  |  |  |  |  |  |
|  | [09-storage-caches-write-buffers-and-durability.md](09-storage-caches-write-buffers-and-durability.md) | Distinguish acknowledgement, persistence and failure assumptions. |  |  |  |  |  |  |  |  |  |  |  |
|  | [10-raid-redundancy-versus-backups-awareness.md](10-raid-redundancy-versus-backups-awareness.md) | Reason about ideal capacity, failure tolerance and restore. |  |  |  |  |  |  |  |  |  |  |  |
|  | [11-local-external-and-network-storage-overview.md](11-local-external-and-network-storage-overview.md) | Choose placement/access semantics and identify failure/bottleneck boundaries. |  |  |  |  |  |  |  |  |  |  |  |
|  | [12-storage-health-smart-and-safe-capacity-planning.md](12-storage-health-smart-and-safe-capacity-planning.md) | Interpret health cautiously; calculate base/stress plan and reserve. |  |  |  |  |  |  |  |  |  |  |  |

## 4. Detailed topic journal pages

Complete after the relevant lesson, not before. Each prompt is an authored educational fixture (S) and not a device specification or actual observation. Answers are intentionally not supplied here: derive them first, compare with a second method, then record correction and fresh retry. For a concept or a diagram, compare every arrow, layer, assumption and boundary with the lesson rather than claiming simulation. The source cues map to the roadmap register; fill actual consulted source and version yourself. The 12 prompts below do not replace the individual theory gates, formative assessment, laboratories or final project.

### 01. [01-hdd-platters-seek-time-and-rotational-latency.md](01-hdd-platters-seek-time-and-rotational-latency.md)

**Target:** Explain mechanical positioning and estimate access time.

**Architecture/reasoning prompt:** Draw platter, spindle, actuator, head, track, sector and controller. Narrate the seek, rotational wait and transfer; distinguish logical location from head position.

**Independent practice (S):** An assumed 6000 RPM HDD-like model has a 7 ms seek and a 32 KiB uncached transfer at 128 MB/s. Assume uniform independent target angle and no queueing or other delays. Find full rotation, mean rotation, transfer time and total modeled service time.

**How to check:** Convert minutes to seconds and bytes to B; check mean rotation is half the period. Explain what the estimate omits and why it is not a benchmark.

**Suggested source IDs:** R01, R02 (consult and record exact locator/version if used).

| Journal field | My entry |
|---|---|
| Study date / attempt ID | |
| My goal / prerequisite recall | |
| Own-language explanation (what, why, how) | |
| My labeled diagram or formula | |
| Assumptions, units and observation boundary | |
| Original independent attempt (steps and result before answer) | |
| Verification method and comparison | |
| Correction / reason for discrepancy (retain first attempt) | |
| Fresh retry (new inputs, date and result) | |
| Source ID, exact model/version or N/A with reason | |
| Evidence type (M/S/D/O/U) | |
| Remaining question | |
| Revisit trigger / planned date | |
| Self-score 0–2 or pending | |
| Evidence location (relative alias) | |

**Working space:** append your own labeled drawing, calculation or timeline here. Preserve the first version and add a new dated correction below it.

- First attempt / evidence alias:
- Correction / evidence alias:
- Fresh variant / evidence alias:

### 02. [02-ssd-nand-flash-pages-blocks-and-endurance.md](02-ssd-nand-flash-pages-blocks-and-endurance.md)

**Target:** Explain NAND organization and rated write endurance.

**Architecture/reasoning prompt:** Draw cell → page → erase block → die/package → channels/controller; distinguish host write, page programming and block erase. Describe density and finite endurance without promising lifespan.

**Independent practice (S):** Assume 8 KiB pages, 512 pages/block, no spare bytes in the model. Compute data bytes per erase block. For a synthetic 2 TB SSD rated 730 TBW over 5×365 days, calculate DWPD and average rated GB/day.

**How to check:** Multiply page size by page count; invert DWPD to recover TBW. Explain why host-write rating must not be multiplied by internal write amplification.

**Suggested source IDs:** R01, R03–R06 (consult and record exact locator/version if used).

| Journal field | My entry |
|---|---|
| Study date / attempt ID | |
| My goal / prerequisite recall | |
| Own-language explanation (what, why, how) | |
| My labeled diagram or formula | |
| Assumptions, units and observation boundary | |
| Original independent attempt (steps and result before answer) | |
| Verification method and comparison | |
| Correction / reason for discrepancy (retain first attempt) | |
| Fresh retry (new inputs, date and result) | |
| Source ID, exact model/version or N/A with reason | |
| Evidence type (M/S/D/O/U) | |
| Remaining question | |
| Revisit trigger / planned date | |
| Self-score 0–2 or pending | |
| Evidence location (relative alias) | |

**Working space:** append your own labeled drawing, calculation or timeline here. Preserve the first version and add a new dated correction below it.

- First attempt / evidence alias:
- Correction / evidence alias:
- Fresh variant / evidence alias:

### 03. [03-sata-nvme-and-pcie-storage-interfaces.md](03-sata-nvme-and-pcie-storage-interfaces.md)

**Target:** Distinguish form factor, link and command protocol; calculate coded ceiling.

**Architecture/reasoning prompt:** Draw application → OS/driver → SATA or PCIe/NVMe → controller/media. Explain why M.2 shape does not guarantee compatibility.

**Independent practice (S):** For a synthetic PCIe Gen 4 ×2 link, use 16 GT/s per lane per direction, NRZ signaling and 128b/130b coding. Compute one-direction coded GB/s before transaction overhead; compare with a hypothetical 2 GB/s device result without claiming a measured efficiency.

**How to check:** Check transfer-to-bit assumption is specific to the generation; divide by eight, multiply lane count, do not sum directions. List two additional compatibility checks.

**Suggested source IDs:** R03, R07–R09 (consult and record exact locator/version if used).

| Journal field | My entry |
|---|---|
| Study date / attempt ID | |
| My goal / prerequisite recall | |
| Own-language explanation (what, why, how) | |
| My labeled diagram or formula | |
| Assumptions, units and observation boundary | |
| Original independent attempt (steps and result before answer) | |
| Verification method and comparison | |
| Correction / reason for discrepancy (retain first attempt) | |
| Fresh retry (new inputs, date and result) | |
| Source ID, exact model/version or N/A with reason | |
| Evidence type (M/S/D/O/U) | |
| Remaining question | |
| Revisit trigger / planned date | |
| Self-score 0–2 or pending | |
| Evidence location (relative alias) | |

**Working space:** append your own labeled drawing, calculation or timeline here. Preserve the first version and add a new dated correction below it.

- First attempt / evidence alias:
- Correction / evidence alias:
- Fresh variant / evidence alias:

### 04. [04-storage-blocks-sectors-and-logical-block-addresses.md](04-storage-blocks-sectors-and-logical-block-addresses.md)

**Target:** Use zero-based LBA, byte ranges and sector alignment.

**Architecture/reasoning prompt:** Sketch an exposed logical space and a simple 512e grouping. Distinguish logical block, physical sector report, file offset and raw NAND erase block.

**Independent practice (S):** A synthetic 2048-block device exposes 512 B logical and 4096 B physical sectors. Calculate capacity, last LBA, inclusive byte range for LBA 17 count 8, whether it crosses a physical-sector boundary, and whether last LBA count 2 is valid.

**How to check:** Verify end minus start plus one equals payload; reject if start plus count exceeds block count. State that no real LBA is accessed.

**Suggested source IDs:** R02, R10, R11 (consult and record exact locator/version if used).

| Journal field | My entry |
|---|---|
| Study date / attempt ID | |
| My goal / prerequisite recall | |
| Own-language explanation (what, why, how) | |
| My labeled diagram or formula | |
| Assumptions, units and observation boundary | |
| Original independent attempt (steps and result before answer) | |
| Verification method and comparison | |
| Correction / reason for discrepancy (retain first attempt) | |
| Fresh retry (new inputs, date and result) | |
| Source ID, exact model/version or N/A with reason | |
| Evidence type (M/S/D/O/U) | |
| Remaining question | |
| Revisit trigger / planned date | |
| Self-score 0–2 or pending | |
| Evidence location (relative alias) | |

**Working space:** append your own labeled drawing, calculation or timeline here. Preserve the first version and add a new dated correction below it.

- First attempt / evidence alias:
- Correction / evidence alias:
- Fresh variant / evidence alias:

### 05. [05-ssd-controller-flash-translation-layer-and-trim.md](05-ssd-controller-flash-translation-layer-and-trim.md)

**Target:** Trace out-of-place writes, deallocation and reclamation.

**Architecture/reasoning prompt:** Draw host LBA → FTL → page; annotate E (erased), V (valid), I (invalid), mapping changes and copy-before-erase order.

**Independent practice (S):** Paper model: A has L0 at A0, L1 at A1, two erased pages A2/A3; B has four erased pages. One logical block per page. Update L0 to A2, update L1 to A3, deallocate L0, move remaining valid page to B0 and erase A. Count host updates and physical page programs excluding initial programs and erase.

**How to check:** Verify each retained logical block maps to exactly one valid page; distinguish invalid from erased and calculate physical/host program ratio. Explain why deallocation is not secure erase.

**Suggested source IDs:** R01, R03, R09, R10 (consult and record exact locator/version if used).

| Journal field | My entry |
|---|---|
| Study date / attempt ID | |
| My goal / prerequisite recall | |
| Own-language explanation (what, why, how) | |
| My labeled diagram or formula | |
| Assumptions, units and observation boundary | |
| Original independent attempt (steps and result before answer) | |
| Verification method and comparison | |
| Correction / reason for discrepancy (retain first attempt) | |
| Fresh retry (new inputs, date and result) | |
| Source ID, exact model/version or N/A with reason | |
| Evidence type (M/S/D/O/U) | |
| Remaining question | |
| Revisit trigger / planned date | |
| Self-score 0–2 or pending | |
| Evidence location (relative alias) | |

**Working space:** append your own labeled drawing, calculation or timeline here. Preserve the first version and add a new dated correction below it.

- First attempt / evidence alias:
- Correction / evidence alias:
- Fresh variant / evidence alias:

### 06. [06-sequential-versus-random-io.md](06-sequential-versus-random-io.md)

**Target:** Classify file-offset patterns under equal payload conditions.

**Architecture/reasoning prompt:** Plot request index versus byte offset. Label forward-contiguous, reverse-contiguous, strided, permuted or repeated-hot as appropriate; do not infer head motion.

**Independent practice (S):** Four 4 KiB requests: pattern A offsets 4096,8192,12288,16384; pattern B offsets 12288,4096,16384,8192. Compute deltas, total requested bytes and distinct footprint for both. Contrast an HDD-like uncached scenario and a cache-eligible application read.

**How to check:** Sort offset lists to verify equal footprints; compute counts × size; state boundary, caching and at least two alternative explanations of performance.

**Suggested source IDs:** R01, R03, R12 (consult and record exact locator/version if used).

| Journal field | My entry |
|---|---|
| Study date / attempt ID | |
| My goal / prerequisite recall | |
| Own-language explanation (what, why, how) | |
| My labeled diagram or formula | |
| Assumptions, units and observation boundary | |
| Original independent attempt (steps and result before answer) | |
| Verification method and comparison | |
| Correction / reason for discrepancy (retain first attempt) | |
| Fresh retry (new inputs, date and result) | |
| Source ID, exact model/version or N/A with reason | |
| Evidence type (M/S/D/O/U) | |
| Remaining question | |
| Revisit trigger / planned date | |
| Self-score 0–2 or pending | |
| Evidence location (relative alias) | |

**Working space:** append your own labeled drawing, calculation or timeline here. Preserve the first version and add a new dated correction below it.

- First attempt / evidence alias:
- Correction / evidence alias:
- Fresh variant / evidence alias:

### 07. [07-iops-throughput-latency-and-queue-depth.md](07-iops-throughput-latency-and-queue-depth.md)

**Target:** Compute rate, byte throughput and mean occupancy with explicit scope.

**Architecture/reasoning prompt:** Draw submission → wait → processing → completion; identify where response time starts and ends. Distinguish configured maximum queue depth from measured mean Q.

**Independent practice (S):** Synthetic stable application-boundary workload: 1500 completed 8 KiB reads in 3 s, mean response 4 ms under a stipulated consistent stable model. Calculate IOPS, B/s, MB/s, MiB/s and mean Q.

**How to check:** Cross-check bytes/time against IOPS×size. Convert ms to seconds before Q=R×W. Explain why the count interval alone does not demonstrate stability.

**Suggested source IDs:** R01, R12, R13 (consult and record exact locator/version if used).

| Journal field | My entry |
|---|---|
| Study date / attempt ID | |
| My goal / prerequisite recall | |
| Own-language explanation (what, why, how) | |
| My labeled diagram or formula | |
| Assumptions, units and observation boundary | |
| Original independent attempt (steps and result before answer) | |
| Verification method and comparison | |
| Correction / reason for discrepancy (retain first attempt) | |
| Fresh retry (new inputs, date and result) | |
| Source ID, exact model/version or N/A with reason | |
| Evidence type (M/S/D/O/U) | |
| Remaining question | |
| Revisit trigger / planned date | |
| Self-score 0–2 or pending | |
| Evidence location (relative alias) | |

**Working space:** append your own labeled drawing, calculation or timeline here. Preserve the first version and add a new dated correction below it.

- First attempt / evidence alias:
- Correction / evidence alias:
- Fresh variant / evidence alias:

### 08. [08-partitions-volumes-and-formatting-concepts.md](08-partitions-volumes-and-formatting-concepts.md)

**Target:** Separate disk allocation, volume, filesystem and available space.

**Architecture/reasoning prompt:** Draw disk → partition or allocation → volume → filesystem → access path; mark unallocated versus free within the filesystem.

**Independent practice (S):** Paper model: 240 GB disk, P1=2 GB, P2=198 GB, rest unallocated. P2 filesystem total 198 GB, used 123 GB, no extra reservations. Compute unallocated disk space and P2 available capacity. Explain whether the values may be added as immediately available space.

**How to check:** Check partition sizes sum with unallocated to disk total; check used plus available equals simplified P2 total. No format, repair or resize.

**Suggested source IDs:** R01, R14, R15 (consult and record exact locator/version if used).

| Journal field | My entry |
|---|---|
| Study date / attempt ID | |
| My goal / prerequisite recall | |
| Own-language explanation (what, why, how) | |
| My labeled diagram or formula | |
| Assumptions, units and observation boundary | |
| Original independent attempt (steps and result before answer) | |
| Verification method and comparison | |
| Correction / reason for discrepancy (retain first attempt) | |
| Fresh retry (new inputs, date and result) | |
| Source ID, exact model/version or N/A with reason | |
| Evidence type (M/S/D/O/U) | |
| Remaining question | |
| Revisit trigger / planned date | |
| Self-score 0–2 or pending | |
| Evidence location (relative alias) | |

**Working space:** append your own labeled drawing, calculation or timeline here. Preserve the first version and add a new dated correction below it.

- First attempt / evidence alias:
- Correction / evidence alias:
- Fresh variant / evidence alias:

### 09. [09-storage-caches-write-buffers-and-durability.md](09-storage-caches-write-buffers-and-durability.md)

**Target:** Distinguish acknowledgement, persistence and failure assumptions.

**Architecture/reasoning prompt:** Draw application buffer → OS cache/filesystem → driver/controller → persistent media; mark acknowledgement, sync/flush and failure boundary.

**Independent practice (S):** Paper only: persistent A; B is acknowledged but remains solely in volatile host cache; power fails before synchronization. Compare a second branch where synchronization succeeds through an assumed honest stack and needed metadata is durable for that failure model. Explain new-name/directory and error caveats.

**How to check:** List which data is durable at each event under the assumptions, not universal guarantees. Distinguish host cache, device PLP and recoverable copy. Do not perform a power-cut or sync experiment.

**Suggested source IDs:** R16–R18, R01, R09 (consult and record exact locator/version if used).

| Journal field | My entry |
|---|---|
| Study date / attempt ID | |
| My goal / prerequisite recall | |
| Own-language explanation (what, why, how) | |
| My labeled diagram or formula | |
| Assumptions, units and observation boundary | |
| Original independent attempt (steps and result before answer) | |
| Verification method and comparison | |
| Correction / reason for discrepancy (retain first attempt) | |
| Fresh retry (new inputs, date and result) | |
| Source ID, exact model/version or N/A with reason | |
| Evidence type (M/S/D/O/U) | |
| Remaining question | |
| Revisit trigger / planned date | |
| Self-score 0–2 or pending | |
| Evidence location (relative alias) | |

**Working space:** append your own labeled drawing, calculation or timeline here. Preserve the first version and add a new dated correction below it.

- First attempt / evidence alias:
- Correction / evidence alias:
- Fresh variant / evidence alias:

### 10. [10-raid-redundancy-versus-backups-awareness.md](10-raid-redundancy-versus-backups-awareness.md)

**Target:** Reason about ideal capacity, failure tolerance and restore.

**Architecture/reasoning prompt:** Draw stripes, mirror and parity; separate array members from an independent recoverable backup; show a failure-domain boundary.

**Independent practice (S):** Six equal 3 TB members, no overhead/spares: calculate RAID 0, 5, 6 and 10 ideal usable capacities; also calculate a two-way 3 TB mirror. Explain two failures in the same RAID10 pair and accidental deletion. Reconstruct missing D0 from D1=0011 and parity P=1010 using XOR.

**How to check:** Recheck capacities against raw total and minimum member constraints. Verify reconstructed D0 XOR D1 equals parity; explain one restore validation step without restoring real files.

**Suggested source IDs:** R01, R19 (consult and record exact locator/version if used).

| Journal field | My entry |
|---|---|
| Study date / attempt ID | |
| My goal / prerequisite recall | |
| Own-language explanation (what, why, how) | |
| My labeled diagram or formula | |
| Assumptions, units and observation boundary | |
| Original independent attempt (steps and result before answer) | |
| Verification method and comparison | |
| Correction / reason for discrepancy (retain first attempt) | |
| Fresh retry (new inputs, date and result) | |
| Source ID, exact model/version or N/A with reason | |
| Evidence type (M/S/D/O/U) | |
| Remaining question | |
| Revisit trigger / planned date | |
| Self-score 0–2 or pending | |
| Evidence location (relative alias) | |

**Working space:** append your own labeled drawing, calculation or timeline here. Preserve the first version and add a new dated correction below it.

- First attempt / evidence alias:
- Correction / evidence alias:
- Fresh variant / evidence alias:

### 11. [11-local-external-and-network-storage-overview.md](11-local-external-and-network-storage-overview.md)

**Target:** Choose placement/access semantics and identify failure/bottleneck boundaries.

**Architecture/reasoning prompt:** Draw local, external bridge and network paths; distinguish file, block and object interfaces; annotate permissions and failure domains.

**Independent practice (S):** Synthetic 200 Mbit/s link, 1.5 GB decimal payload, ideal one-direction saturation before overhead. Find byte-rate ceiling and transfer-only time. Compare with a stipulated application rate of 20 MB/s.

**How to check:** Convert bits to bytes before dividing capacity by rate; do not assume a fast local SSD removes the network limit. Explain a suitable independent backup placement.

**Suggested source IDs:** R01, R20 (consult and record exact locator/version if used).

| Journal field | My entry |
|---|---|
| Study date / attempt ID | |
| My goal / prerequisite recall | |
| Own-language explanation (what, why, how) | |
| My labeled diagram or formula | |
| Assumptions, units and observation boundary | |
| Original independent attempt (steps and result before answer) | |
| Verification method and comparison | |
| Correction / reason for discrepancy (retain first attempt) | |
| Fresh retry (new inputs, date and result) | |
| Source ID, exact model/version or N/A with reason | |
| Evidence type (M/S/D/O/U) | |
| Remaining question | |
| Revisit trigger / planned date | |
| Self-score 0–2 or pending | |
| Evidence location (relative alias) | |

**Working space:** append your own labeled drawing, calculation or timeline here. Preserve the first version and add a new dated correction below it.

- First attempt / evidence alias:
- Correction / evidence alias:
- Fresh variant / evidence alias:

### 12. [12-storage-health-smart-and-safe-capacity-planning.md](12-storage-health-smart-and-safe-capacity-planning.md)

**Target:** Interpret health cautiously; calculate base/stress plan and reserve.

**Architecture/reasoning prompt:** Draw volume boundary and separate backup domain. Label reported capacity, used, growth, temporary peak, reserve and slack. Contrast warning and unknown health.

**Independent practice (S):** Paper case: 750 GB filesystem, used 430 GB, growth 25 GB/month for 6 months, temporary 45 GB, reserve 12%; repeat with growth 35 GB/month and temporary 70 GB. Find projected used, remaining, reserve/slack and minimum ideal total in stress case. A synthetic critical warning occurs: decide safe action.

**How to check:** Verify used+remaining=total even if deficit; reserve is based on proposed new capacity when sizing. Round up minimum capacity. Unknown health is U, not zero; stop optional I/O.

**Suggested source IDs:** R04–R06, R09, R21 (consult and record exact locator/version if used).

| Journal field | My entry |
|---|---|
| Study date / attempt ID | |
| My goal / prerequisite recall | |
| Own-language explanation (what, why, how) | |
| My labeled diagram or formula | |
| Assumptions, units and observation boundary | |
| Original independent attempt (steps and result before answer) | |
| Verification method and comparison | |
| Correction / reason for discrepancy (retain first attempt) | |
| Fresh retry (new inputs, date and result) | |
| Source ID, exact model/version or N/A with reason | |
| Evidence type (M/S/D/O/U) | |
| Remaining question | |
| Revisit trigger / planned date | |
| Self-score 0–2 or pending | |
| Evidence location (relative alias) | |

**Working space:** append your own labeled drawing, calculation or timeline here. Preserve the first version and add a new dated correction below it.

- First attempt / evidence alias:
- Correction / evidence alias:
- Fresh variant / evidence alias:

## 5. Error register and remediation

An error register is a history of incorrect reasoning and repair, not a list of embarrassing mistakes. Every significant error gets a unique alias, initial reasoning, cause, corrected rule, a new independent case and a check. Do not erase the first attempt or mark an error resolved merely because you have read the answer. If the correction was guided, score it 1 until a fresh independent attempt is correct with an explanation. For safety and evidence violations, stop practical work and remediate the veto separately. A missing observation is not a mathematical error and does not require rerunning I/O.

| Error category | Diagnostic question | Required corrective action |
|---|---|---|
| Unit mistake | Did I convert b/B, GB/GiB, MB/MiB, ms/s, or RPM correctly? | Rewrite with units, cancel dimensions, compute a new case. |
| Layer mistake | Am I confusing an LBA, filesystem allocation, file offset, NAND page or physical location? | Redraw the layers and label the addressing boundary. |
| Metric/assumption mistake | Are request counts, size, rate, latency, queue and cache conditions from the same scope? | Recompute from completed operations and consistent units; document unknown conditions. |
| Endurance mistake | Have I confused host TBW, NAND writes, warranty or lifespan? | Identify rating conditions and denominator; distinguish forecast from guarantee. |
| Ambiguous health field | Is the protocol, exact model, unit or definition missing? | Mark U; consult authorized documentation; stop optional observation if safety uncertain. |
| Durability/protection mistake | Have I equated acknowledgement, RAID, synchronization or backup with a universal recovery guarantee? | Name failure model, durable state, recovery copy and restore check. |
| Unsafe impulse | Did I consider raw I/O, reformatting, privileged access, stress testing, repeated runs or a real power-loss test? | Stop. Select P, re-explain boundaries and seek authorized assistance when required. |
| Evidence-integrity mistake | Did I label an expectation as actual, guess a missing value, leak sensitive data or claim an unperformed test? | Stop, correct the report honestly, retain correction trail and reassess before clearing veto. |

| Error ID / date | Topic / evidence alias | Original error and cause | Corrected reasoning and units | Fresh variant | Independent check / result | Resolution date and score |
|---|---|---|---|---|---|---|
| | | | | | | |
| | | | | | | |
| | | | | | | |

## 6. Revisit plan and retrieval log

Revisit each completed topic after 1–3 days as required by the roadmap. This is a planning window, not an experimentally optimized interval for every learner. Use a blank page, recall the explanation, redraw one diagram or solve a fresh problem, then compare. Schedule further reviews when the score is below 2, a dependency is unclear, a new source revision changes a fact, or before the integrated capstone. Before lab/project, revisit the topics that feed its specific calculations and safety decisions. When an answer has already been seen, change the operands, capacities, workload, failure scenario or boundary rather than repeat it by memory. No new hardware run is needed to revisit notes.

| Topic | First attempt date | Revisit due (1–3 days) | Fresh retrieval task / alias | Actual review date | Current score | Next trigger / action |
|---|---|---|---|---|---|---|
| 01 | | | | | | |
| 02 | | | | | | |
| 03 | | | | | | |
| 04 | | | | | | |
| 05 | | | | | | |
| 06 | | | | | | |
| 07 | | | | | | |
| 08 | | | | | | |
| 09 | | | | | | |
| 10 | | | | | | |
| 11 | | | | | | |
| 12 | | | | | | |

| Cross-topic review | Trigger | Date / evidence | Remaining gap / next action |
|---|---|---|---|
| Before guided laboratory | Media, interfaces, addressing, patterns, metrics, safety | | |
| Before independent laboratory | Guided corrections, capacity and recovery, evidence honesty | | |
| Before assessed project | All 12 topic gates, two lab reports and acceptance criteria | | |
| Before module mastery assessment | Formative remediation and accepted project | | |
| Before integrated capstone | Revisit storage boundaries, metrics, durability and safe planning | | |

## 7. Practical learning and engineering evidence handoff

Read [Labs/README.md](Labs/README.md), then complete the [guided laboratory](Labs/01-compare-storage-specifications-and-safe-io-observations-guided-lab.md) and [independent laboratory](Labs/02-independent-practice-and-evidence.md) in order. Read [project acceptance criteria](Projects/project-acceptance-criteria.md) before starting the assessed project. Use [Projects/README.md](Projects/README.md) for orientation and [project instructions](Projects/01-compare-storage-specifications-and-safe-io-observations.md) for the actual report. Finish [practice questions](practice-questions.md) and use [module review](module-review-and-mastery-check.md) for separate summative assessment. Links to scheduled files refer to their prescribed locations; they do not assert those files already exist.

The journal does not replace lab reports or the project submission. Record only aliases and summaries; store the actual learner evidence in an authorized learning location. The roadmap uses case G for the guided lab, I for the independent lab, J for the project and K for fresh mastery. Keep these cases separate. Their address spaces and capacity-planning volumes are distinct simplified models, not an actual disk inventory. Do not copy keys into observed fields. The paper-only route (P) remains equally acceptable, and completion depends on reasoning and evidence quality, not speed or access to hardware.

| Activity | Route P or O | Date / fixture ID | Independent reasoning and evidence aliases | Corrections / blockers | Status |
|---|---|---|---|---|---|
| Guided laboratory (G) | | | | | |
| Independent laboratory (I) | | | | | |
| Assessed project (J) | | | | | |
| Fresh mastery (K; no new I/O needed) | | | | | |

### 7.1 Optional observation bookkeeping — only for designated activities

Do not execute extra I/O to populate this section. If P is selected, use the reason field and mark O unavailable/not attempted, then complete required paper reasoning. If an approved O run was attempted, record the run reference and completion/cleanup status without private paths. If incomplete, keep the actual partial evidence and fall back to P, not a repeat run. Keep raw redacted logs separate from expectations.

| Activity | Preflight/safe target alias | Run attempted? (max 1 each) | Logical payload write/read from actual report | Elapsed budget / incomplete reason | Cleanup status / evidence |
|---|---|---|---|---|---|
| Guided lab | | | | | |
| Independent lab | | | | | |
| Project | | | | | |

| Round / order | Completed operations | Completed bytes | Elapsed s | App operations/s | MiB/s | Mean read-call µs | Notes / evidence label |
|---|---|---|---|---|---|---|---|
| | | | | | | | |

Use only after actual run for O, or label synthetic-derived entries D and keep them separate. Refer to the lab's actual complete traversal records. Calculate medians and ranges of the three per-order rates if complete; no credible p99 from these small run groups and no physical-drive performance inference. Cache-eligible data, language overhead, seek calls, OS and background activity can confound results. One observed faster permutation is not evidence of a defective drive or an invitation to rerun. For a source spec, retain the original measurement conditions; do not compare unrelated maxima as an application speedup.

## 8. Self-assessment and learning-notes gate

| Score | Interpretation |
|---|---|
| 0 | Not demonstrated, incorrect or unable to explain independently. |
| 1 | Guided/partial success or incomplete independent reasoning. |
| 2 | Correct independently, explains why, records required evidence and passes the applicable fresh check. |
| Pending | Not attempted/assessed, or required evidence is missing. |

This journal has its own gate: all 12 dated topic entries contain an own-language explanation and at least one independent calculation or reasoning item, with assumptions and units, corrections preserved, source/evidence classification and no falsely claimed results. Review after 1–3 days and before the capstone. The tracker below is for topic-level readiness; an incomplete row cannot be offset by another high score. Do not declare module mastery from this journal alone. The separate final assessment requires every core competency 2, all AC01–AC12 project criteria at 2 (24/24), all 20 knowledge questions independently correct after remediation, fresh practical case K and both vetoes clear. Paper track satisfies the practical path when the required paper evidence is complete; no hardware benchmark or optional I/O is required.

| Topic | Required independent evidence cue | Self-score | Evidence location | Remaining gap / next fresh test |
|---|---|---|---|---|
| 01 | Explain mechanical positioning and estimate access time. | | | |
| 02 | Explain NAND organization and rated write endurance. | | | |
| 03 | Distinguish form factor, link and command protocol; calculate coded ceiling. | | | |
| 04 | Use zero-based LBA, byte ranges and sector alignment. | | | |
| 05 | Trace out-of-place writes, deallocation and reclamation. | | | |
| 06 | Classify file-offset patterns under equal payload conditions. | | | |
| 07 | Compute rate, byte throughput and mean occupancy with explicit scope. | | | |
| 08 | Separate disk allocation, volume, filesystem and available space. | | | |
| 09 | Distinguish acknowledgement, persistence and failure assumptions. | | | |
| 10 | Reason about ideal capacity, failure tolerance and restore. | | | |
| 11 | Choose placement/access semantics and identify failure/bottleneck boundaries. | | | |
| 12 | Interpret health cautiously; calculate base/stress plan and reserve. | | | |

### 8.1 Journal completion checklist (learner fills)

- [ ] Twelve dated rows completed in my own words with a diagram or formula where relevant.
- [ ] Twelve independent calculation/reasoning attempts with inputs, units and assumptions recorded before answers.
- [ ] Corrections retained, error causes understood and fresh retests completed for mistakes.
- [ ] Every result is correctly labeled M/S/D/O/U; exact source/fixture and model/version where needed.
- [ ] Remaining questions and revisit triggers recorded; review 1–3 days after initial study and before capstone.
- [ ] No sensitive identifiers or private paths in shared evidence; no fabricated observations or invented specifications.
- [ ] Safety and evidence-integrity vetoes reviewed separately; unsafe or incomplete observation switched to paper track.

| Gate | Decision (pending / clear / fail as appropriate) | Date | Evidence / unresolved action |
|---|---|---|---|
| Journal completeness (12/12) | | | |
| Safety veto | | | |
| Evidence-integrity veto | | | |
| Topic readiness for practical work | | | |

Record date, reviewer (self/mentor only if actually involved), evidence and next action. If a source is unavailable, preserve the U record and a valid paper alternative. If an error persists, return to its lesson and solve a new case. If safety or integrity fails, stop the activity, correct the record and independently demonstrate the relevant rules before resuming. No score, clearance or completion is preassigned.

## 9. Personal reflection and next learning resource

Answer in your own words after the relevant study block: What did I misunderstand about capacity, performance or persistence? Which assumptions most influenced my reasoning? Which concept would I need to explain to a teammate choosing storage for a dataset or checkpoint? What evidence would be needed to strengthen my conclusion? What is still unknown? Keep your answer separate from manufacturer claims and do not claim production readiness.

| Reflection date | What changed in my understanding | Remaining uncertainty | Next independent task / evidence alias |
|---|---|---|---|
| | | | |

**Next resource:** [Labs/README.md](Labs/README.md), which defines the safe guided and independent practical routes. Keep this journal active as you progress through all twelve numbered lessons and return to it before practical work, the module review and later capstone. Advance in the prescribed learning order and only after the applicable learning gate is demonstrated.

