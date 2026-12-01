# Memory hierarchy map and comparative locality investigation

**Module:** `05-Memory-Architecture-and-Hierarchy/`  
**Category:** `C02-Computer Hardware and Processor Architecture/`  
**Version:** 1.0 — instructional baseline  
**Project type:** Independently assessed engineering investigation and technical report.

## 1. Engineering brief and outcomes

A team needs to understand why memory-intensive workloads can behave differently on a processor. It has specifications for a memory hierarchy but cannot assume that advertised capacities or interface rates establish application performance. Your job is to produce an evidence-based report that connects an architectural map, a controlled cache experiment, mathematical calculations and a defensible recommendation. You are not building a production application, implementing a processor or estimating real AI application savings. The project is small enough to complete entirely on paper, yet requires the same discipline of assumptions, fair comparison and reproducibility used in professional engineering.

By the end, independently demonstrate that you can distinguish capacity, latency and bandwidth; interpret hardware scope and provenance; calculate address fields and line boundaries; compare three equally sized caches; trace replacement and recency; explain spatial/temporal locality and miss categories; account for data movement and synthetic AMAT; reason about write policies, layout, NUMA and ECC; and make a recommendation that does not exceed the evidence. Each outcome requires a traceable result, not just a definition.

### 1.1 Entry conditions and navigation

| Resource | Required preparation |
|---|---|
| [Module README](../README.md) | Study all thirteen theory lessons and scope boundaries. |
| [Learning notes](../learning-notes.md) | Use formula, trace, inventory and correction worksheets. |
| [Laboratory orientation](../Labs/README.md) | Review admitted tools, preflight, safety and evidence definitions. |
| [Guided lab G](../Labs/01-map-memory-hierarchy-and-predict-locality-guided-lab.md) | Complete required guided prediction and operation. |
| [Independent lab I](../Labs/02-independent-practice-and-evidence.md) | Complete independent D/A/F execution and reconciliation. |
| [Formative practice](../practice-questions.md) | Correct all missed concepts before project submission. |
| [Project orientation](README.md) | Establish routes, scope and evidence plan. |
| [Acceptance rubric](project-acceptance-criteria.md) | Read P01–P12 and both vetoes before starting. |

Confirm theory readiness, G and I completion, safety and evidence integrity before work. Correct any formative mistakes before submission and retain fresh retest evidence. If a concept is weak, revisit its lesson rather than looking ahead to the answers. The project is independent: the previous labs are preparation, not substitutes for P1/P2. No programming, paid service, specialized physical machine or mandatory browser is required. A mentor may hold Section 7 (the reference key); if self-reviewing, hide that section until your original predictions and runs are recorded. If you already saw the answers, disclose that fact and demonstrate independent reasoning on unseen variations as required by the rubric.

## 2. Admission, safety and evidence contract

Select one baseline inventory route and an operational route. For inventory, use S2 or ordinary-account, authorized read-only inventory following the guided lab. Reuse a prior inventory only with original date, source and limitations. If a field cannot be obtained safely, leave it unknown or use S2 with explicit synthetic provenance. For operational work choose the documented educational simulator or paper cards. Both routes are equivalent for acceptance if the required live transitions are independently recorded. All read runs contain sixteen synthetic single-byte requests; the write exercise uses a separate five-operation paper ledger. Keep workload bounded to these fixtures and fresh short checks. No physical memory addresses, real application data or private credentials are required.

Do not escalate privileges, bypass restrictions, change firmware or hardware, alter NUMA policy/affinity, access other processes or raw physical memory, perform real stress benchmarks, allocate large amounts of memory, inject real ECC faults, or expose private system details. Do not install unapproved tools. Stop unsafe activity, preserve a non-sensitive issue record and use the approved alternative. Real incidents must be handled through authorized support rather than experimental remediation. No actual performance benchmark is part of this module.

| Evidence class | How to use it |
|---|---|
| Synthetic input | S2, model M, fixture addresses and stipulated latency/error scenarios. |
| Predicted | Independently calculated before operation; preserve the original. |
| Reference-model output | Section 7 expected results; never label as your observation. |
| Simulator observation | Actual educational browser or paper-card execution, recorded as it occurs. |
| Hardware observation | Authorized read-only inventory, with date and visibility limitations. |
| Vendor-reported | Documentation for the exact hardware or a technical principle. |
| Measured | Quantity obtained using a defined measurement procedure; not required here. |
| Unknown | Insufficient evidence; not zero and not a negative finding. |

Record admission date, reviewer (self/mentor), prerequisite evidence IDs, chosen routes, safety confirmation and outstanding gaps. All fields start blank or pending. Redact serial numbers, usernames, device IDs, private host names and unrelated personal information. Do not create fictional paths, logs, timestamps or screenshots. Store private evidence in an authorized learner workspace, separate from the curriculum tree. A paper worksheet can be evidence without photographs; label page numbers or other actual identifiers.

## 3. Work package 1 — scope and baseline

### 3.1 Charter and source inventory

Write one paragraph stating the engineering question, source environment, fixed comparison, success gates and exclusions. A possible question is whether increasing placement flexibility at equal data capacity changes locality outcomes for two controlled access patterns. Identify model M as distinct from the hardware map, choose a baseline, state P01–P12 and both vetoes as acceptance gates, and exclude measured speed, cost reduction and production qualification. Use your own wording. Record assumptions before examining results.

| Field | Value or unknown | Scope | Evidence class | Date/version and source | Limitation |
|---|---|---|---|---|---|
| Processor and cores | ___ | ___ | ___ | ___ | ___ |
| Registers, L1I/L1D, L2, L3 | ___ | ___ | ___ | ___ | ___ |
| Memory modules, channels and rate | ___ | ___ | ___ | ___ | ___ |
| Installed/usable RAM | ___ | ___ | ___ | ___ | ___ |
| NUMA and ECC | ___ | ___ | ___ | ___ | ___ |
| Persistent storage | ___ | ___ | ___ | ___ | ___ |

### 3.2 Original synthetic specification S2

S2 is not a commercial machine, measured system or claim of actual topology. Use this exact specification if hardware inventory is unavailable. Even when using real inventory, use S2 for the stipulated NUMA exercise and keep actual and synthetic conclusions separate.

| Field | S2 supplied assumption |
|---|---|
| CPU topology | Two NUMA nodes; each with 4 cores, private L1I/L1D 32 KiB each and private L2 512 KiB per core; 16 MiB L3 shared by cores of each node |
| RAM | 32 GiB per node; each node has two active 64-bit aggregate DDR5-5600 paths (four 32-bit subchannels), independent controllers by assumption |
| Cache-line size | 64 B all CPU caches in this hypothetical system |
| Storage | 1 TB decimal SSD, persistent, OS-mediated access |
| ECC | host-visible SECDED capability assumed for protected codewords; current error counts unknown; no additional guarantees |
| OS-visible memory / clock / actual throughput | not supplied |

Draw each node separately. Include registers, private instruction/data caches, L2, shared L3, local fabric and controller, local memory and inter-node link. Mark multiplicities and capacity scopes. Draw secondary storage as software/I/O-mediated, not an automatic cache level. Explain why a register operation need not access RAM and why even a cache miss need not go to an SSD. Label the source of each annotation and unknown fields. Use the following conceptual skeleton, not as your completed diagram:

```text
Node 0                                  Node 1
cores and private caches                cores and private caches
       |                                       |
node-shared cache                       node-shared cache
       |                                       |
local fabric <------ interconnect -----> local fabric
       |                                       |
controller -> local RAM                 controller -> local RAM

OS / storage I/O path -> persistent SSD (separate resource)
```

Calculate aggregate core count, L1I and L1D separately, L2, L3 over both instances, installed RAM, peak bandwidth per node and conditional ideal aggregate. Show the 64-bit-path and 32-bit-subchannel calculations and confirm equality; MT/s already includes double-data-rate transfers. Use decimal GB/s and binary GiB for capacity, never add check bits to payload width. For actual inventory, calculate only supported quantities: unknown active width or rate means unknown peak. You may separately calculate a conditional scenario, explicitly labeled. Do not infer usable RAM or actual transfer rate from installed capacity. Compare S2 (or actual baseline) with S0 or your actual inventory using like units and matching scopes; identify at least three meaningful differences or unknowns. A sum of separate L3 capacities does not create a single cache available to all cores. Independence, traffic distribution and interconnect limitations matter to aggregate bandwidth.

### 3.3 Abstract address model

Independently derive the number of byte locations, capacity in bytes and MiB, first and last addresses in hexadecimal for a 24-bit unsigned byte-addressable model. Check the inclusive byte range of a 4 B access starting at `0xFFFFFC`. Explain why this separate address exercise neither limits S2 installed RAM nor establishes S2's physical or virtual address width. In particular, keep it separate from the nine-bit model M and from a real application's address mapping.

Record each calculation as input, formula, substitution, unit, result and independent check. Compare the highest address plus one with the number of locations; for memory bandwidth cancel transfers and payload units explicitly. Do not read the key to fill the worksheet.

## 4. Work package 2 — hypotheses and controlled trace comparison

### 4.1 Model contract and experiment design

| Item | Model M |
|---|---|
| Backing memory | 512 B; unsigned nine-bit byte addresses 0–511 |
| Cache | One data-only level, 16 B data capacity excluding metadata |
| Line size | 4 B, one block per line |
| Request | One-byte read, no straddling; decimal addresses |
| Initial state | Every entry invalid, counters zero at start of each run |
| Placement | Block modulo number of sets |
| Replacement | Exact LRU within selected set; update recency on every hit and fill; invalid slot preferred |
| Exclusions | Writes, dirty traffic, data values, instruction fetches, prefetch, coherence, timing and speculative effects |

| Config | Sets | Ways | Tag bits | Index bits | Offset bits |
|---|---:|---:|---:|---:|---:|
| D | 4 | 1 | 5 | 2 | 2 |
| A | 2 | 2 | 6 | 1 | 2 |
| F | 1 | 4 | 7 | 0 | 2 |

Here D means direct mapped, A two-way set associative, F fully associative. Draw each organization with four valid/tag/data entries initially invalid. Keep the data capacity, line size, request width, trace and starting state fixed. Only placement flexibility changes. No inference about physical S2 cache configuration is warranted.

For address `a`, line size `L=4`, set count `S` and way count `W`, compute:

- `C = S × W × L = 16 B`.
- `b = floor(a/L)`, `o = a mod L`, `i = b mod S`, `t = floor(b/S)`.
- Check `a = (t × S + i) × L + o`. For F the set index is 0, with no encoded index bits.
- On a hit promote the matching valid block to MRU. On a miss fill an invalid slot if possible; otherwise evict the selected set's LRU block. Other sets are unchanged. Use block IDs (not byte addresses) in recency lists.

### 4.2 Original project fixtures

| Fixture | Exact sequence (decimal single-byte reads) | Hypothesis to investigate |
|---|---|---|
| P1 sequential | `0,1,2,3,4,5,6,7,8,9,10,11,12,13,14,15` | Adjacent reads within each line reuse its fill; fixed capacity sufficient for four distinct blocks. |
| P2 mixed/conflict | `0,16,32,0,16,32,4,20,4,20,0,32,48,64,0,32` | Some conflicts and some capacity pressure; 2-way may relieve selected conflicts but fully associative also has a capacity limit. |

Before calculating outcomes, write your own hypotheses for each fixture: expected direction for hits, why spatial or temporal locality may be present, placement limitations and what would disprove your hypothesis. Distinguish locality in the input from hits realized under a particular model. Do not assume associativity guarantees monotonically better performance. A hypothesis may be wrong; retain it and explain the result.

| Run ID | Fixture | Configuration | Prediction record ID | Actual run record ID | Reconciled? |
|---|---|---|---|---|---|
| P1-D | P1 | D | ___ | ___ | Pending |
| P1-A | P1 | A | ___ | ___ | Pending |
| P1-F | P1 | F | ___ | ___ | Pending |
| P2-D | P2 | D | ___ | ___ | Pending |
| P2-A | P2 | A | ___ | ___ | Pending |
| P2-F | P2 | F | ___ | ___ | Pending |

### 4.3 Prediction procedure

Before any operational run, calculate all sixteen rows for each configuration (96 rows in total). Prepare a fresh sheet per run. For each row record the exact address, block, offset, set, tag, selected-set pre-state, H/M, valid victim or none, and complete post-state. F has one set with four logical way tokens; show MRU to LRU, using an invalid placeholder for each unused entry. A has two sets. The lists represent recency ranks rather than physical slot IDs. Mark invalid slots separately; never evict an invalid entry as if it were a valid victim. Reconstruct the address before proceeding. Do not copy a prior fixture or reference ledger.

| Step | Address | Block | Offset | Set | Tag | Selected set before | H/M | Victim | All sets after (MRU→LRU) |
|---:|---:|---:|---:|---:|---:|---|---|---|---|
| ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ |

Copy the blank row sixteen times per run. Include run header: fixture, configuration, date, model contract, initial state and evidence class `Predicted`. Preserve the original predictions separately before looking at observations. For a hit, the block must already be in the eligible valid set. For a miss in a full set, identify the least recently used resident; a miss in a set with an invalid slot does not evict a valid block. Verify no block is duplicated and total valid count never exceeds four.

### 4.4 Independent operational simulation

Hide the predictions and Section 7. Execute six independent cold runs, not just the configuration that supports your hypothesis. Record live state changes as `Simulator observation (paper)` or `Simulator observation (browser)`. No simulation result is a measurement of hardware. If you switch route, record the reason and repeat the entire affected run from cold. Do not carry resident states or counts between runs.

**Paper route:** use four reusable cards or a grid. Draw sets and allocate exactly W cards per set. Each initially displays invalid. Label the run and initial counters. For each address, select the set using quotient/remainder or binary fields; look at the actual cards in that set and check valid matching tags. If present, mark hit and move that card to the MRU end. If absent, mark miss, choose an invalid card or remove the LRU valid card, write the new block/tag and mark it valid at MRU. Record victim, pre-state, post-state and cumulative counts at the moment of operation. Leave the other sets unchanged. At the end count hits and misses directly from the ledger, then preserve it. Repeat with a blank grid for every run. This is a genuine operational exercise only when actually executed and recorded independently; a copied answer table is not evidence.

**Browser route:** follow the preflight in [Labs README](../Labs/README.md). Use the [University of Michigan byte-addressed cache simulator](https://vhosts.eecs.umich.edu/370simulators/cache/simulator.html), not a similarly named word-addressed tool. Read its help and check that memory is 512 B, line size is in bytes, and exact LRU, reset and required configurations are available. Set line size 4 B, sets and blocks per set as in the table. Reset, check all invalid and counters zero. Enter one `ld decimal_address` per row, replacing the placeholder with the actual integer (for example `ld 0` is syntax, not an observed result). Use Verify and step one instruction at a time. Record H/M, pre/post states, victim, recency and counters; convert displayed radix where necessary. If any essential setting or state is unavailable or cannot be reliably established, use paper. Do not reinterpret a word address as a byte address or silently change replacement policy. No actual machine addresses are entered. Record tool URL/version or access date, route and any limitations.

Use the same ledger schema as in 4.3 but in a separate record with evidence class, timestamp/run ID and cumulative counters. A browser screenshot alone does not establish every transition; a final count cannot replace a state ledger. Use paper if the interface cannot support the required evidence.

### 4.5 Reconciliation, miss classes and metrics

After prediction and operation, compare every corresponding row: address, block, offset, index, tag, before/after, H/M and victim. Confirm recency on hits. Do not change original entries. Locate the first divergence; verify trace order, cold reset, units, cache organization, invalid preference, LRU and tag reconstruction. Record the discrepancy and correction, rerun from cold, preserve the failed evidence and compare again. Only then consult the reference key or reviewer. A match between two incorrect records is not adequate; compare to the verified reference too.

| Run/step | Original prediction | Operational result | Reference check | Root cause and correction | Retest ID and result |
|---|---|---|---|---|---|
| ___ | ___ | ___ | ___ | ___ | ___ |

Classify each miss under the roadmap's teaching convention using the independently executed equal-capacity F reference at the same step: first reference to a block = compulsory; nonfirst miss with F miss = capacity; nonfirst miss with F hit = conflict. A hit has no miss class. The first reference is to a block, not an individual byte. An eviction on a first-reference miss is still compulsory; it may nevertheless reveal capacity pressure. A full selected set alone is not a classification. Mark the P2 repeated access that exposes capacity pressure and distinguish it from first references that evict residents.

Compute for each run `N=H+M`, `H/N`, `M/N`, `4 × M` B line-fill payload, number of valid evictions and counts of each miss class. All rates use N=16. Requested payload is sixteen bytes (including repeats); distinct requested bytes may be fewer. The model counts full fills, not all system traffic. Calculate a separate illustrative AMAT with hit time `h=2 ns` and additional miss penalty `p=40 ns`: `AMAT = h + (M/N) × p`. Cross-check with `(H × h + M × (h+p))/N`. This timing model is separate from M and assumes fixed serial costs; do not time the simulator or claim CPU cycles/runtime from it.

| Run | N | H | M | Hit % | Miss % | Fill B | Valid evictions | Compulsory/conflict/capacity | AMAT ns |
|---|---|---|---|---|---|---|---|---|---|
| P1-D | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ |
| P1-A | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ |
| P1-F | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ |
| P2-D | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ |
| P2-A | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ |
| P2-F | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ |

Check percentages sum to 100% (allow displayed rounding); miss classes sum to M; fill bytes are a multiple of four; all rates have the same denominator. Compare P2 D with A using percentage-point difference for hit rates and relative fill-byte reduction where baseline is nonzero; a percentage increase from zero is undefined. Explain P1 compared to P2, the role of spatial versus temporal locality, and why extra placement flexibility may not matter for a stream that already fits. Recommend at least one alternative design (access layout, access order or working-set size), with a trade-off. A future authorized real benchmark would need identical hardware/software environment and workload, correctness checks, warm/cold definition, repeated measurements, throughput/latency metrics, relevant counters and uncertainty; defer execution to module 17. Do not claim real speedups or costs saved.

## 5. Work package 3 — auxiliary architectural analysis

### 5.1 Memory layout and line crossings (P10)

In the fictional ABI, use field D (1 B, alignment 1), E (8 B, alignment 8), F (2 B, alignment 2), record alignment 8 and base address 64. Place fields in D,E,F order. Calculate each field offset and absolute start/end, internal padding, tail padding, payload, total size and array stride. Calculate second record start and its E address. Draw each byte, labeling field or padding. Reorder E,F,D under the same model and repeat; compute savings per record. Verify each field start is divisible by its alignment, no overlap, record stride multiple of eight and payload plus padding equals total size. Discuss ABI and binary-format compatibility: layout changes may require migration or reserialization; smaller records need not improve every workload. No compiler layout or real memory access is required.

For a 4 B access at `0x3F`, line size 64 B, calculate inclusive range, first/last block and the byte intersection in each line. A block crossing is not necessarily a cache miss or a fixed transaction count. Actual instruction legality, alignment and handling depend on ISA and platform. This illustrative access is not a model M one-byte request.

### 5.2 Write-policy case (P09)

Use W from [lesson 09](../09-write-through-write-back-and-cache-coherence-intuition.md), not the read-only M trace. D configuration, 4 B lines, 16 B data capacity, cold state, backing all zero, write allocate for both policies; one-byte reads/stores, no write merging, buffers, coherence traffic or final flush. Exact sequence `R8, W8=11, W9=12, R24, R8`. Values are decimal bytes. Execute independently on paper twice: write-through (WT) and write-back (WB). Predict first and preserve each ledger. On a miss with allocation fetch full block; on a dirty WB eviction write the full victim block to backing before the new fill. On WT stores update both resident byte and backing; on WB stores update resident byte and mark dirty. A clean eviction writes nothing. A read returns cached byte; do not update backing simply because of a read hit.

| Step | Operation | Block/set/tag | H/M | Victim and prior dirty | Resident data after | Dirty after | Backing bytes 8,9 | Read result | Fill B | Write B |
|---|---|---|---|---|---|---|---|---|---|---|
| ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ |

Record all five rows per policy including actual paper transitions, write-operation count, fill bytes, outgoing write bytes and total payload. Explain why fewer write transactions need not mean fewer bytes. Write allocation governs store misses independently of write propagation; no-write-allocate would bypass a missed store rather than fill in this simplified model. Explain dirty vs corrupt; coherence vs memory ordering vs synchronization; and why propagation into volatile RAM does not establish crash durability. Draw a two-core invalidation scenario with an appropriately synchronized later read and explain that coherence may supply modified data without first updating DRAM. Do not execute concurrency experiments or physical memory writes.

### 5.3 NUMA (P11)

Use S2's two nodes. For a request needing DRAM service, draw node 0 to local controller/RAM and node 0 through fabric to node 1 controller/RAM. Stipulate local latency 80 ns, remote 140 ns and 75% local/25% remote, with fixed serial latencies. Compute weighted mean and compare to all-local 80 ns; use counts or fractions. Explain why memory allocation and controller contention can change the observed fraction or access costs and why the synthetic mean is not throughput or a real benchmark. Do not change OS policies.

### 5.4 Reliability (P11)

S2 assumes hypothetical host-visible SECDED capability, not proven enablement or fault-free operation. Interpret a sample corrected-count increment of 1 and a sample uncorrectable event. Both are synthetic inputs, not your system's logs. For actual authorized logs preserve only permitted redacted summaries and escalate through the incident procedure; do not perform stress tests, injection or firmware changes. Explain single-bit correction and double-bit detection per supported codeword and limits for larger errors. Distinguish DDR5 on-die protection from broader host-visible ECC, capability from enabled reporting, and zero reported events from absence of faults. ECC cannot restore deleted files, fix software errors or replace backups. Record unknown actual error counts separately from these fictional cases. The recommended response is evidence-preserving escalation, not an invented diagnosis of a particular failing DIMM.

## 6. Work package 4 — deliverables, reproducibility and review

Create an independently defensible technical report. The following seven names are suggested evidence conventions only, not additions to the curriculum tree. Equivalent notebook pages, plain text or Markdown tables are valid. CSV is comma-separated values; quote list-valued fields containing commas. Use the original schema below and retain full state records as supporting evidence.

| Suggested artifact | Required content |
|---|---|
| `scope-and-inventory.md` | Charter, date/source per field, admission, baseline comparison, assumptions and unknowns |
| `memory-hierarchy-map.md` | Annotated topology, cache scopes, controller paths, persistence boundary |
| `predicted-traces.csv` | 96 independently calculated rows and hypotheses, original predictions preserved |
| `observed-model-traces.csv` | 96 separately executed rows, resets, route/version, timestamps, reconciliation |
| `calculation-and-comparison.md` | Address/bandwidth, six metric sets, class counts, AMAT, locality, alternatives |
| `layout-write-numa-ecc.md` | Complete auxiliary calculations, actual paper write ledger, case reasoning |
| `verification-and-limitations.md` | Reproduction instructions, source register, corrections, fresh check, limitations and recommendation |

```text
fixture,config,step,address_decimal,block,offset,set,tag,predicted_hit,observed_hit,evicted_block,affected_set_mru_to_lru,evidence_class
```

Use additional columns or linked ledgers for selected-set pre-state, all-set post-state, victim comparison, run ID, timestamps and counter history. Do not fill an observed field until execution. For a list with multiple entries use CSV quoting such as `"[7, 3]"`; that is a formatting example, not a result. Evidence IDs must identify actual records. Include separate source/assumptions table with exact links or private references, access dates, evidence class, supported claim and limits. Use [learning notes](../learning-notes.md) Sections 9–12 for correction, sources and progression.

| Claim/field | Evidence class | Exact source or actual record | Date/version | Scope/uncertainty |
|---|---|---|---|---|
| ___ | ___ | ___ | ___ | ___ |

Report structure: engineering question and scope; architecture and source inventory; method and hypotheses; predictions and independent observations; metrics and comparative interpretation; auxiliary analysis; limitations and alternatives; reproducibility and review. Every numerical claim should point to a ledger or calculation. State that the report does not establish actual hardware latency, bandwidth, speedup, financial savings or production readiness. Include what would need future measurement, not an unperformed benchmark result. Avoid overstating certainty when sources are incomplete.

For reproducibility, describe how to reset the exact model, select configuration, enter exact fixture, step and record each request, reconcile and calculate. Reviewer (self or mentor) can rerun P1/P2, check two randomly chosen address splits and their reconstruction, a valid victim choice from the pre-state, an AMAT calculation and all six counts. Record selection and result; these spot checks do not replace complete comparison. Learner must independently reproduce one requested fresh row with explicit pre-state and recency or a fresh short cold trace, without notes. Mentor can supply it; for self-review choose a genuinely new input before solving and check separately afterward. Do not use fixture T or a rehearsed answer. Preserve original failures and corrective evidence; retest failed criteria on unseen variations as the rubric requires.

| Review record | Input/evidence ID | Result | Correction/retest ID |
|---|---|---|---|
| Address split 1 | ___ | Not assessed | ___ |
| Address split 2 | ___ | Not assessed | ___ |
| Victim check | ___ | Not assessed | ___ |
| AMAT check | ___ | Not assessed | ___ |
| Counts and full row review | ___ | Not assessed | ___ |
| Fresh reproduction | ___ | Not assessed | ___ |

Apply [the original acceptance rubric](project-acceptance-criteria.md). Score each P01–P12 independently 0 (missing/incorrect), 1 (guided/partial), or 2 (independent, correct, explained, reproducible). Unassessed is not zero. Only accept with all 12 at 2 (24/24), both safety and evidence-integrity vetoes passed, admission and P12 reproduction evidenced. No averaging or overriding a veto. A paper route is valid if independently executed and recorded. For failed/pending criteria record issues, corrective action, unseen retest, date/reviewer and approval status. Preserve prior failure records. The initial project state is not assessed; this instructional file does not record learner achievement.

## 7. Verification reference — open only after prediction and execution

**Stop here until the original independent predictions and actual runs have been recorded.** A reviewer may withhold this section. The following values are reference-model outputs, not learner observations. The completed reference tables cannot serve as operational evidence. Compare them to your separate ledgers and record discrepancies honestly. In the case of an early answer exposure, disclose it and follow fresh independent verification procedures.

### 7.1 Baseline and address calculations

S2: 2 × 4 = 8 cores. Aggregate L1I = 8 × 32 KiB = 256 KiB; L1D independently = 256 KiB. L2 = 8 × 512 KiB = 4096 KiB = 4 MiB. L3 = 2 × 16 MiB = 32 MiB across two distinct instances, not a single 32 MiB cache. RAM = 2 × 32 GiB = 64 GiB = 68,719,476,736 B installed. SSD = 1,000,000,000,000 B decimal persistent storage, not RAM. Per-node peak = 5600 × 8 × 2 / 1000 = 89.6 GB/s, equivalently 5600 × 4 × 4 / 1000. Ideal aggregate = 179.2 GB/s if independent paths are sufficiently utilized with no shared smaller bottleneck. This is a theoretical payload bound, not achieved bandwidth or simultaneous independent read/write peaks. No clock, usable memory, actual throughput or actual ECC error count is supplied. Compare S0: 4 cores, L2 256 KiB/core, one shared 8 MiB L3, 16 GiB installed RAM, stipulated 51.2 GB/s peak, one visible node. These are synthetic comparisons, not measurements; visibility of one node does not prove physical UMA.

24-bit model: 2^24 locations = 16,777,216 B = 16 MiB. First 0x000000, last 0xFFFFFF (16,777,215). Access beginning 0xFFFFFC ends at 0xFFFFFF because width 4 includes start plus 3. Next byte is outside this abstract range. S2 and M are independent models, so the capacity difference is not contradictory.

### 7.2 Complete P1/P2 reference ledgers

Each row records mapping and full pre/post state; states list sets in ascending order and block IDs in MRU→LRU order. `-` inside a list is an invalid slot; `—` as victim or classification means none. These are logical recency tokens, not physical way numbers. For each cold run N=16. Reconstruct each address with the formula in 4.1.

#### P1-D

| Step | Address | Block | Offset | Set/tag | All sets before | H/M | Victim | All sets after | Miss class |
|---:|---:|---:|---:|---|---|---|---|---|---|
| 1 | 0 | 0 | 0 | 0/0 | [-]; [-]; [-]; [-] | M | — | [0]; [-]; [-]; [-] | Compulsory |
| 2 | 1 | 0 | 1 | 0/0 | [0]; [-]; [-]; [-] | H | — | [0]; [-]; [-]; [-] | — |
| 3 | 2 | 0 | 2 | 0/0 | [0]; [-]; [-]; [-] | H | — | [0]; [-]; [-]; [-] | — |
| 4 | 3 | 0 | 3 | 0/0 | [0]; [-]; [-]; [-] | H | — | [0]; [-]; [-]; [-] | — |
| 5 | 4 | 1 | 0 | 1/0 | [0]; [-]; [-]; [-] | M | — | [0]; [1]; [-]; [-] | Compulsory |
| 6 | 5 | 1 | 1 | 1/0 | [0]; [1]; [-]; [-] | H | — | [0]; [1]; [-]; [-] | — |
| 7 | 6 | 1 | 2 | 1/0 | [0]; [1]; [-]; [-] | H | — | [0]; [1]; [-]; [-] | — |
| 8 | 7 | 1 | 3 | 1/0 | [0]; [1]; [-]; [-] | H | — | [0]; [1]; [-]; [-] | — |
| 9 | 8 | 2 | 0 | 2/0 | [0]; [1]; [-]; [-] | M | — | [0]; [1]; [2]; [-] | Compulsory |
| 10 | 9 | 2 | 1 | 2/0 | [0]; [1]; [2]; [-] | H | — | [0]; [1]; [2]; [-] | — |
| 11 | 10 | 2 | 2 | 2/0 | [0]; [1]; [2]; [-] | H | — | [0]; [1]; [2]; [-] | — |
| 12 | 11 | 2 | 3 | 2/0 | [0]; [1]; [2]; [-] | H | — | [0]; [1]; [2]; [-] | — |
| 13 | 12 | 3 | 0 | 3/0 | [0]; [1]; [2]; [-] | M | — | [0]; [1]; [2]; [3] | Compulsory |
| 14 | 13 | 3 | 1 | 3/0 | [0]; [1]; [2]; [3] | H | — | [0]; [1]; [2]; [3] | — |
| 15 | 14 | 3 | 2 | 3/0 | [0]; [1]; [2]; [3] | H | — | [0]; [1]; [2]; [3] | — |
| 16 | 15 | 3 | 3 | 3/0 | [0]; [1]; [2]; [3] | H | — | [0]; [1]; [2]; [3] | — |

#### P1-A

| Step | Address | Block | Offset | Set/tag | All sets before | H/M | Victim | All sets after | Miss class |
|---:|---:|---:|---:|---|---|---|---|---|---|
| 1 | 0 | 0 | 0 | 0/0 | [-, -]; [-, -] | M | — | [0, -]; [-, -] | Compulsory |
| 2 | 1 | 0 | 1 | 0/0 | [0, -]; [-, -] | H | — | [0, -]; [-, -] | — |
| 3 | 2 | 0 | 2 | 0/0 | [0, -]; [-, -] | H | — | [0, -]; [-, -] | — |
| 4 | 3 | 0 | 3 | 0/0 | [0, -]; [-, -] | H | — | [0, -]; [-, -] | — |
| 5 | 4 | 1 | 0 | 1/0 | [0, -]; [-, -] | M | — | [0, -]; [1, -] | Compulsory |
| 6 | 5 | 1 | 1 | 1/0 | [0, -]; [1, -] | H | — | [0, -]; [1, -] | — |
| 7 | 6 | 1 | 2 | 1/0 | [0, -]; [1, -] | H | — | [0, -]; [1, -] | — |
| 8 | 7 | 1 | 3 | 1/0 | [0, -]; [1, -] | H | — | [0, -]; [1, -] | — |
| 9 | 8 | 2 | 0 | 0/1 | [0, -]; [1, -] | M | — | [2, 0]; [1, -] | Compulsory |
| 10 | 9 | 2 | 1 | 0/1 | [2, 0]; [1, -] | H | — | [2, 0]; [1, -] | — |
| 11 | 10 | 2 | 2 | 0/1 | [2, 0]; [1, -] | H | — | [2, 0]; [1, -] | — |
| 12 | 11 | 2 | 3 | 0/1 | [2, 0]; [1, -] | H | — | [2, 0]; [1, -] | — |
| 13 | 12 | 3 | 0 | 1/1 | [2, 0]; [1, -] | M | — | [2, 0]; [3, 1] | Compulsory |
| 14 | 13 | 3 | 1 | 1/1 | [2, 0]; [3, 1] | H | — | [2, 0]; [3, 1] | — |
| 15 | 14 | 3 | 2 | 1/1 | [2, 0]; [3, 1] | H | — | [2, 0]; [3, 1] | — |
| 16 | 15 | 3 | 3 | 1/1 | [2, 0]; [3, 1] | H | — | [2, 0]; [3, 1] | — |

#### P1-F

| Step | Address | Block | Offset | Set/tag | All sets before | H/M | Victim | All sets after | Miss class |
|---:|---:|---:|---:|---|---|---|---|---|---|
| 1 | 0 | 0 | 0 | 0/0 | [-, -, -, -] | M | — | [0, -, -, -] | Compulsory |
| 2 | 1 | 0 | 1 | 0/0 | [0, -, -, -] | H | — | [0, -, -, -] | — |
| 3 | 2 | 0 | 2 | 0/0 | [0, -, -, -] | H | — | [0, -, -, -] | — |
| 4 | 3 | 0 | 3 | 0/0 | [0, -, -, -] | H | — | [0, -, -, -] | — |
| 5 | 4 | 1 | 0 | 0/1 | [0, -, -, -] | M | — | [1, 0, -, -] | Compulsory |
| 6 | 5 | 1 | 1 | 0/1 | [1, 0, -, -] | H | — | [1, 0, -, -] | — |
| 7 | 6 | 1 | 2 | 0/1 | [1, 0, -, -] | H | — | [1, 0, -, -] | — |
| 8 | 7 | 1 | 3 | 0/1 | [1, 0, -, -] | H | — | [1, 0, -, -] | — |
| 9 | 8 | 2 | 0 | 0/2 | [1, 0, -, -] | M | — | [2, 1, 0, -] | Compulsory |
| 10 | 9 | 2 | 1 | 0/2 | [2, 1, 0, -] | H | — | [2, 1, 0, -] | — |
| 11 | 10 | 2 | 2 | 0/2 | [2, 1, 0, -] | H | — | [2, 1, 0, -] | — |
| 12 | 11 | 2 | 3 | 0/2 | [2, 1, 0, -] | H | — | [2, 1, 0, -] | — |
| 13 | 12 | 3 | 0 | 0/3 | [2, 1, 0, -] | M | — | [3, 2, 1, 0] | Compulsory |
| 14 | 13 | 3 | 1 | 0/3 | [3, 2, 1, 0] | H | — | [3, 2, 1, 0] | — |
| 15 | 14 | 3 | 2 | 0/3 | [3, 2, 1, 0] | H | — | [3, 2, 1, 0] | — |
| 16 | 15 | 3 | 3 | 0/3 | [3, 2, 1, 0] | H | — | [3, 2, 1, 0] | — |

#### P2-D

| Step | Address | Block | Offset | Set/tag | All sets before | H/M | Victim | All sets after | Miss class |
|---:|---:|---:|---:|---|---|---|---|---|---|
| 1 | 0 | 0 | 0 | 0/0 | [-]; [-]; [-]; [-] | M | — | [0]; [-]; [-]; [-] | Compulsory |
| 2 | 16 | 4 | 0 | 0/1 | [0]; [-]; [-]; [-] | M | 0 | [4]; [-]; [-]; [-] | Compulsory |
| 3 | 32 | 8 | 0 | 0/2 | [4]; [-]; [-]; [-] | M | 4 | [8]; [-]; [-]; [-] | Compulsory |
| 4 | 0 | 0 | 0 | 0/0 | [8]; [-]; [-]; [-] | M | 8 | [0]; [-]; [-]; [-] | Conflict |
| 5 | 16 | 4 | 0 | 0/1 | [0]; [-]; [-]; [-] | M | 0 | [4]; [-]; [-]; [-] | Conflict |
| 6 | 32 | 8 | 0 | 0/2 | [4]; [-]; [-]; [-] | M | 4 | [8]; [-]; [-]; [-] | Conflict |
| 7 | 4 | 1 | 0 | 1/0 | [8]; [-]; [-]; [-] | M | — | [8]; [1]; [-]; [-] | Compulsory |
| 8 | 20 | 5 | 0 | 1/1 | [8]; [1]; [-]; [-] | M | 1 | [8]; [5]; [-]; [-] | Compulsory |
| 9 | 4 | 1 | 0 | 1/0 | [8]; [5]; [-]; [-] | M | 5 | [8]; [1]; [-]; [-] | Conflict |
| 10 | 20 | 5 | 0 | 1/1 | [8]; [1]; [-]; [-] | M | 1 | [8]; [5]; [-]; [-] | Conflict |
| 11 | 0 | 0 | 0 | 0/0 | [8]; [5]; [-]; [-] | M | 8 | [0]; [5]; [-]; [-] | Capacity |
| 12 | 32 | 8 | 0 | 0/2 | [0]; [5]; [-]; [-] | M | 0 | [8]; [5]; [-]; [-] | Conflict |
| 13 | 48 | 12 | 0 | 0/3 | [8]; [5]; [-]; [-] | M | 8 | [12]; [5]; [-]; [-] | Compulsory |
| 14 | 64 | 16 | 0 | 0/4 | [12]; [5]; [-]; [-] | M | 12 | [16]; [5]; [-]; [-] | Compulsory |
| 15 | 0 | 0 | 0 | 0/0 | [16]; [5]; [-]; [-] | M | 16 | [0]; [5]; [-]; [-] | Conflict |
| 16 | 32 | 8 | 0 | 0/2 | [0]; [5]; [-]; [-] | M | 0 | [8]; [5]; [-]; [-] | Conflict |

#### P2-A

| Step | Address | Block | Offset | Set/tag | All sets before | H/M | Victim | All sets after | Miss class |
|---:|---:|---:|---:|---|---|---|---|---|---|
| 1 | 0 | 0 | 0 | 0/0 | [-, -]; [-, -] | M | — | [0, -]; [-, -] | Compulsory |
| 2 | 16 | 4 | 0 | 0/2 | [0, -]; [-, -] | M | — | [4, 0]; [-, -] | Compulsory |
| 3 | 32 | 8 | 0 | 0/4 | [4, 0]; [-, -] | M | 0 | [8, 4]; [-, -] | Compulsory |
| 4 | 0 | 0 | 0 | 0/0 | [8, 4]; [-, -] | M | 4 | [0, 8]; [-, -] | Conflict |
| 5 | 16 | 4 | 0 | 0/2 | [0, 8]; [-, -] | M | 8 | [4, 0]; [-, -] | Conflict |
| 6 | 32 | 8 | 0 | 0/4 | [4, 0]; [-, -] | M | 0 | [8, 4]; [-, -] | Conflict |
| 7 | 4 | 1 | 0 | 1/0 | [8, 4]; [-, -] | M | — | [8, 4]; [1, -] | Compulsory |
| 8 | 20 | 5 | 0 | 1/2 | [8, 4]; [1, -] | M | — | [8, 4]; [5, 1] | Compulsory |
| 9 | 4 | 1 | 0 | 1/0 | [8, 4]; [5, 1] | H | — | [8, 4]; [1, 5] | — |
| 10 | 20 | 5 | 0 | 1/2 | [8, 4]; [1, 5] | H | — | [8, 4]; [5, 1] | — |
| 11 | 0 | 0 | 0 | 0/0 | [8, 4]; [5, 1] | M | 4 | [0, 8]; [5, 1] | Capacity |
| 12 | 32 | 8 | 0 | 0/4 | [0, 8]; [5, 1] | H | — | [8, 0]; [5, 1] | — |
| 13 | 48 | 12 | 0 | 0/6 | [8, 0]; [5, 1] | M | 0 | [12, 8]; [5, 1] | Compulsory |
| 14 | 64 | 16 | 0 | 0/8 | [12, 8]; [5, 1] | M | 8 | [16, 12]; [5, 1] | Compulsory |
| 15 | 0 | 0 | 0 | 0/0 | [16, 12]; [5, 1] | M | 12 | [0, 16]; [5, 1] | Conflict |
| 16 | 32 | 8 | 0 | 0/4 | [0, 16]; [5, 1] | M | 16 | [8, 0]; [5, 1] | Conflict |

#### P2-F

| Step | Address | Block | Offset | Set/tag | All sets before | H/M | Victim | All sets after | Miss class |
|---:|---:|---:|---:|---|---|---|---|---|---|
| 1 | 0 | 0 | 0 | 0/0 | [-, -, -, -] | M | — | [0, -, -, -] | Compulsory |
| 2 | 16 | 4 | 0 | 0/4 | [0, -, -, -] | M | — | [4, 0, -, -] | Compulsory |
| 3 | 32 | 8 | 0 | 0/8 | [4, 0, -, -] | M | — | [8, 4, 0, -] | Compulsory |
| 4 | 0 | 0 | 0 | 0/0 | [8, 4, 0, -] | H | — | [0, 8, 4, -] | — |
| 5 | 16 | 4 | 0 | 0/4 | [0, 8, 4, -] | H | — | [4, 0, 8, -] | — |
| 6 | 32 | 8 | 0 | 0/8 | [4, 0, 8, -] | H | — | [8, 4, 0, -] | — |
| 7 | 4 | 1 | 0 | 0/1 | [8, 4, 0, -] | M | — | [1, 8, 4, 0] | Compulsory |
| 8 | 20 | 5 | 0 | 0/5 | [1, 8, 4, 0] | M | 0 | [5, 1, 8, 4] | Compulsory |
| 9 | 4 | 1 | 0 | 0/1 | [5, 1, 8, 4] | H | — | [1, 5, 8, 4] | — |
| 10 | 20 | 5 | 0 | 0/5 | [1, 5, 8, 4] | H | — | [5, 1, 8, 4] | — |
| 11 | 0 | 0 | 0 | 0/0 | [5, 1, 8, 4] | M | 4 | [0, 5, 1, 8] | Capacity |
| 12 | 32 | 8 | 0 | 0/8 | [0, 5, 1, 8] | H | — | [8, 0, 5, 1] | — |
| 13 | 48 | 12 | 0 | 0/12 | [8, 0, 5, 1] | M | 1 | [12, 8, 0, 5] | Compulsory |
| 14 | 64 | 16 | 0 | 0/16 | [12, 8, 0, 5] | M | 5 | [16, 12, 8, 0] | Compulsory |
| 15 | 0 | 0 | 0 | 0/0 | [16, 12, 8, 0] | H | — | [0, 16, 12, 8] | — |
| 16 | 32 | 8 | 0 | 0/8 | [0, 16, 12, 8] | H | — | [8, 0, 16, 12] | — |

### 7.3 Metrics and interpretation

| Run | N | H | M | Hit % | Miss % | Fill B | Valid evictions | Compulsory | Conflict | Capacity | AMAT ns |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| P1-D | 16 | 12 | 4 | 75.00 | 25.00 | 16 | 0 | 4 | 0 | 0 | 12 |
| P1-A | 16 | 12 | 4 | 75.00 | 25.00 | 16 | 0 | 4 | 0 | 0 | 12 |
| P1-F | 16 | 12 | 4 | 75.00 | 25.00 | 16 | 0 | 4 | 0 | 0 | 12 |
| P2-D | 16 | 0 | 16 | 0.00 | 100.00 | 64 | 14 | 7 | 8 | 1 | 42 |
| P2-A | 16 | 3 | 13 | 18.75 | 81.25 | 52 | 9 | 7 | 5 | 1 | 34.5 |
| P2-F | 16 | 8 | 8 | 50.00 | 50.00 | 32 | 4 | 7 | 0 | 1 | 22 |

P1 visits sixteen distinct bytes in four blocks, each first reference misses and next three hit. Four lines fit under all configurations, no valid evictions; 16 B fills match the sixteen unique requested bytes. Example AMAT = 2 + 4/16 × 40 = 12 ns; weighted check (12×2 + 4×42)/16 = 12 ns. P2 repeats addresses but competes for selected sets. The first three distinct blocks (0,4,8) target set 0 in D and A, so even A cannot retain all three. A can keep blocks 1 and 5 in its other set, gaining hits on steps 9 and 10, and on step 12 reusing block 8 in set 0. F avoids many placement conflicts, but has only four resident slots. Step 8 first references block 5 and evicts block 0 in F: it is compulsory despite capacity pressure. At step 11 the repeated block 0 misses even in F, a capacity miss in all three configurations by the stated convention. Steps 13 and 14 are first-reference misses, not capacity-class misses; F subsequently hits on steps 15 and 16. P2 has seven distinct blocks and seven distinct requested byte addresses; total requested payload still 16 B. F has four valid evictions, not eight; first four fills occupied invalid entries. P2 D AMAT = 2+40=42 ns; A = 2+(13/16)×40=34.5 ns; F = 2+(8/16)×40=22 ns. A gains 18.75 percentage points over D; relative hit-rate increase from zero is undefined. Fill traffic drops 64→52 B, (64−52)/64=18.75% fewer modeled bytes; F fills 32 B. These are model-specific calculations, not timing observations. P1 requires no added associativity to obtain the modeled hits; P2 can benefit from avoiding conflicts but capacity pressure remains. Reordering work to reuse a small group before moving on could improve locality, but may alter algorithm order or add copying/complexity. Actual improvements must be measured in a later authorized benchmark with correct outputs and controlled inputs.

### 7.4 Layout reference

Original D,E,F at base 64: D offset 0/address 64; internal padding offsets 1–7; E offsets 8–15/addresses 72–79; F offsets 16–17/80–81; tail padding offsets 18–23. Payload 1+8+2=11 B, padding 7+6=13 B, total/stride 24 B. Second record base 88, E at 96. Reordered E,F,D: E offsets 0–7/64–71, F 8–9/72–73, D 10/74, tail 11–15; 16 B stride, 5 B padding, 8 B savings per record. Both bases and E starts are divisible by eight; F starts are divisible by two. Confirm using explicit byte grids (I internal, T tail):

```text
Offsets  00 01 02 03 04 05 06 07 08 09 10 11 12 13 14 15 16 17 18 19 20 21 22 23
D E F    D  I  I  I  I  I  I  I  E  E  E  E  E  E  E  E  F  F  T  T  T  T  T  T
E F D    E  E  E  E  E  E  E  E  F  F  D  T  T  T  T  T
```

Reordering is not a safe drop-in replacement for an existing ABI or stored format. At 0x3F (63), four bytes cover 63–66; block 0 (0–63) contributes one byte, block 1 (64–127) contributes three. That geometric fact does not establish access legality, cache residency or transaction count.

### 7.5 Write-policy reference

All operations target set 2; block 2 has tag 0, block 6 tag 1. Remaining sets stay invalid. Read return `—` for stores. Rows are reference outputs; independently executed paper ledgers must be retained.

#### WT with write allocate

| Step | Operation | H/M | Victim | Resident block | Data after | Dirty after | Backing 8,9 | Read | Fill B | Write B |
|---:|---|---|---|---:|---|---|---|---|---:|---:|
| 1 | R8 | M | — | 2 | [0, 0, 0, 0] | 0 | [0, 0] | 0 | 4 | 0 |
| 2 | W8=11 | H | — | 2 | [11, 0, 0, 0] | 0 | [11, 0] | — | 0 | 1 |
| 3 | W9=12 | H | — | 2 | [11, 12, 0, 0] | 0 | [11, 12] | — | 0 | 1 |
| 4 | R24 | M | 2 | 6 | [0, 0, 0, 0] | 0 | [11, 12] | 0 | 4 | 0 |
| 5 | R8 | M | 6 | 2 | [11, 12, 0, 0] | 0 | [11, 12] | 11 | 4 | 0 |

#### WB with write allocate

| Step | Operation | H/M | Victim | Resident block | Data after | Dirty after | Backing 8,9 | Read | Fill B | Write B |
|---:|---|---|---|---:|---|---|---|---|---:|---:|
| 1 | R8 | M | — | 2 | [0, 0, 0, 0] | 0 | [0, 0] | 0 | 4 | 0 |
| 2 | W8=11 | H | — | 2 | [11, 0, 0, 0] | 1 | [0, 0] | — | 0 | 0 |
| 3 | W9=12 | H | — | 2 | [11, 12, 0, 0] | 1 | [0, 0] | — | 0 | 0 |
| 4 | R24 | M | 2 | 6 | [0, 0, 0, 0] | 0 | [11, 12] | 0 | 4 | 4 |
| 5 | R8 | M | 6 | 2 | [11, 12, 0, 0] | 0 | [11, 12] | 11 | 4 | 0 |

Both have M,H,H,M,M and read values 0,0,11. Three fills × 4 B = 12 B. WB first writes back the dirty block 2 at R24; backing 8,9 becomes 11,12, and later clean eviction of block 6 writes nothing. WT forwards each one-byte store: 2 write operations, 2 B vs WB one writeback, 4 B. Total 14 B WT, 16 B WB in this particular toy model. Final resident block 2 clean, no pending dirty lines. Real transfer granularity/buffers may differ. Coherence concerns sharing and current copies of a location; consistency specifies allowed observation/order of memory operations; synchronization makes coordination correct. Neither write policy guarantees crash durability. In a synchronized conceptual two-core example both initially read 0, A obtains write permission and invalidates B's old line, A writes 1, and B's later ordered read obtains 1 via coherence. DRAM may temporarily remain stale under WB; details depend on protocol.

### 7.6 NUMA and reliability reference

Mean = 0.75×80 + 0.25×140 = 60+35 = 95 ns, 15 ns above all-local 80 ns. This is an arithmetic request mean, not elapsed concurrent runtime. For 100 synthetic requests the total individual durations are 75×80+25×140=9500 ns; dividing by 100 yields the same 95 ns. Node 0 local path stays in its domain; remote crosses the interconnect to node 1 controller and memory. Controller queueing, placement and shared fabric can change both latency and achieved bandwidth. S2 actual values unknown.

A corrected count increment of one is a synthetic indication of a reported corrected event, not evidence of a specific failing component or guarantee against future errors. The synthetic uncorrectable report requires preservation and escalation through authorized incident procedures; handling depends on platform and severity. Do not inject faults. SECDED guarantees correction of a single-bit error and detection of a double-bit error within a supported codeword and declared error model, not arbitrary multi-bit errors. On-die ECC protects an internal device boundary, not by itself the external data path or host-visible reporting. Zero reported events could reflect missing visibility or no observed errors, not proof of fault-free operation. Backups, validation and incident procedures remain essential. No actual logs or hardware outcomes are asserted.

## 8. Completion and final assessment handoff

Before submission verify the charter and evidence sources; hierarchy diagram and scope; 24-bit arithmetic and bandwidth; all six predictions and operational logs (96 rows each); six metric sets and miss classes; two actual paper write runs; layout, NUMA and reliability reasoning; source register, limitations, correction history and fresh reproduction. Record P01–P12, both veto outcomes, date, reviewer, evidence path and approval decision in the acceptance rubric and learning-notes Sections 11–12. The score remains pending until evidence is assessed. If any criterion is below 2 or any veto fails/pends, acceptance is blocked. Correct gaps and independently retest unseen inputs, retaining the original work. Do not claim mastery merely because the reference key agrees with an answer you copied.

After project acceptance and other entry gates, proceed to [module-review-and-mastery-check.md](../module-review-and-mastery-check.md), the separate fresh knowledge and practical assessment. This file is scheduled next. Do not reuse the project traces as the final practical test. Project acceptance does not by itself establish module mastery or production engineering readiness.
