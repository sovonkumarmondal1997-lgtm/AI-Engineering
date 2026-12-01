# Module Review and Mastery Check — Memory Architecture and Hierarchy

**Module 05 | Version 1.0 | Summative assessment | Independent foundation-level competency**

**Curriculum:** `01-Computer Fundamentals/` → `01-Computer & Digital Foundation/` → `C02-Computer Hardware and Processor Architecture/` → `05-Memory-Architecture-and-Hierarchy/`.

**Purpose:** Establish independent evidence of readiness for `06-Storage-Devices-and-Data-Persistence/`. This is the module exit assessment, not another guided exercise, a Stage 0 exit examination, an external qualification, or a demonstration of production engineering proficiency. A completed instructional file is not evidence of learner mastery.

## 1. Admission and assessment agreement

Read the [module entry guide](README.md) and [learning notes workbook](learning-notes.md). Confirm that all thirteen theoretical lessons have been studied, required core competencies are independently demonstrated or ready to be assessed, and the prerequisites below are evidenced. Do not use the answer key to prepare a supposedly independent attempt. If an assessor is available, ask them to retain Section 7 and select equivalent fresh inputs for any retests. In self-study, hide Section 7 and the original roadmap's reference tables until the attempts and runs have been recorded. A calculator and blank paper are sufficient. Calculator use is permitted for arithmetic, not for generating the conceptual answers or replacing independent trace execution.

| Admission requirement | Required evidence | Evidence reference / status |
|---|---|---|
| Entry safety and authorized environment | Read-only or synthetic route; approved simulation route | ___ / Not assessed |
| Theory 01–13 and workbook | Lesson records, explanations, fresh calculations | ___ / Not assessed |
| Guided laboratory G | Accepted guided evidence and reconciled required D/A runs | ___ / Not assessed |
| Independent laboratory I | Accepted independent D/A/F evidence and corrections | ___ / Not assessed |
| Formative assessment | All 39 questions eventually correct; missed concepts independently remediated | ___ / Not assessed |
| Assessed project | All P01–P12 at 2, 24/24, fresh reproduction under P12, both vetoes passed | ___ / Not assessed |
| Safety and evidence integrity | No unresolved veto, no fabricated observations | ___ / Not assessed |

Use [Labs/README.md](Labs/README.md), the [guided laboratory](Labs/01-map-memory-hierarchy-and-predict-locality-guided-lab.md), the [independent laboratory](Labs/02-independent-practice-and-evidence.md), [formative questions](practice-questions.md), the [project orientation](Projects/README.md), the [acceptance rubric](Projects/project-acceptance-criteria.md), and the [project instructions](Projects/01-map-memory-hierarchy-and-predict-locality.md) to locate original records. Missing prerequisites remain pending: do not give yourself a pass by extrapolating from reading the files. Remediate the missing phase before starting the summative attempt.

### 1.1 Assessment sequence and evidence boundaries

```text
Admission and safety check
    -> independent knowledge attempt (20 questions)
    -> independent practical predictions (T-D, T-A, T-F)
    -> actual cold-start operational runs (all three)
    -> complete practical supporting calculations and explanations
    -> record original evidence and seal attempt
    -> consult reference key, reconcile, score and diagnose gaps
    -> fresh independent retests for any failed competency
    -> final mastery review + both vetoes + explicit handoff
```

A reviewer may administer the knowledge and practical sections separately but must preserve independence. Use fresh fixture T, not G, I, P1 or P2. The project rubric remains the project rubric; this assessment does not replace it or add project points to the knowledge score.

| Evidence class | Example in this assessment |
|---|---|
| Synthetic input | S3, invented layout, ECC sample, fixture T |
| Predicted | Your calculated trace before execution |
| Simulator observation | Genuine paper-card or compatible browser execution with recorded states |
| Reference-model output | Section 7 expected transitions; never learner observations |
| Hardware observation | Authorized read-only inventory, if actually inspected |
| Vendor-reported | Documented properties for an exact identified platform |
| Measured | Timing or throughput from an actual defined measurement; not required here |
| Unknown | Missing configured rate, topology or error report |

Record date, attempt identifier, method, model version, assumptions, original inputs and evidence location. No learner scores or observations are pre-filled. Mark unavailable fields `unknown`; do not turn missing data into zero or a fabricated default. Keep reference answers separate from original work. Do not overwrite a failed attempt with a corrected version. Store evidence locally in your notes or project evidence folder; filenames are suggestions, not extra curriculum entries.

### 1.2 Mandatory safety restrictions

Use only bounded synthetic addresses and normal authorized read-only inventory. No administrator/root escalation, hardware disassembly, reseating DIMMs, BIOS/UEFI changes, changing NUMA policies, processor affinity or memory configuration, raw physical memory inspection, other-process memory access, stress tests, large allocations, physical ECC fault injection, deliberate power loss, paid cloud resources, or exposure of serial numbers, hostnames, private paths or credentials. S3 is sufficient for every required calculation; a real machine is unnecessary. If an environment or tool is unavailable or incompatible, document the limitation and use paper cards. Stop an unsafe action rather than trying to obtain evidence by bypassing restrictions. Both safety and evidence-integrity vetoes apply across the module; a numerical score cannot override them.

## 2. Knowledge assessment contract

Attempt all 20 questions independently. Each question is one correctness unit: all required subparts and reasoning must be correct for one point; an incomplete or guided answer is not an independent correct answer. The original proposed threshold adopted by this module is **at least 18/20 and all critical items Q01–Q04, Q07–Q14 and Q17–Q20 independently correct** (16 critical items). Q05, Q06, Q15 and Q16 are noncritical for this threshold, not optional questions. Every missed concept, including noncritical items, still requires a fresh independent correction before exit. Report the original score and retest evidence separately; do not silently change the original score. A threshold failure or missed critical item blocks the knowledge gate until a verified fresh reassessment of the relevant items establishes the required independent standard. Do not average attempts. A reviewer can choose a complete equivalent fresh test if needed; fresh targeted questions are acceptable for remediation. Merely repeating an exposed answer is not sufficient.

For quantitative items show formula, substituted values, units, result and an independent reasonableness check. For mechanisms explain the causal steps and limitations. For trace questions retain per-step state, not just final counters. Use the declared fictional layout rules in Q17; do not assume that they describe Python object memory or every C ABI. A field written `size/alignment` uses bytes for both quantities. Treat MB and GB/s as decimal; MiB and GiB as binary. Use inclusive address ends unless explicitly requested otherwise. H = hit, M = miss; M as a model name is distinct from the miss-count variable. Do not consult the answer key during the knowledge attempt; the prescribed model definition below is an input specification, not a worked answer.

### 2.1 Model M input contract (knowledge and practical)

| Parameter | Value |
|---|---|
| Address space | 9-bit unsigned byte addresses 0–511 inclusive; 512 B backing memory |
| Cache | Single data-only level, 16 B data capacity excluding metadata |
| Line size | 4 B, four total lines |
| Requests | One-byte reads, serial, complete before next |
| Initial state | All entries invalid, counters zero at start of each run |
| Placement | D: 4 sets × 1 way; A: 2 sets × 2 ways; F: 1 set × 4 ways |
| Replacement | Exact LRU; hit promotes to MRU; invalid slot preferred before valid victim |
| Exclusions | No writes, prefetch, timing simulation, coherence, OS paging, external invalidation or automatic reset between requests |

For model W in Q13, use D placement and write-back with write allocate. Backing bytes initially zero; every store is one byte; misses allocate a whole 4 B line, dirty eviction writes 4 B to backing before replacement, clean eviction writes none, and a resident store marks the line dirty. No automatic flush, coherence, merging or write buffering. This is a separate model, never mix its counters or state into M. A read returns the requested byte; a store replaces only the specified byte. All addresses are within the model.

## 3. Original fresh knowledge test

**Stop before Section 7 until the complete original attempt and practical runs are recorded.** Critical item identifiers are listed in Section 2; the following questions preserve the roadmap's original wording and order.

1. In a 14-bit byte-addressable model, give capacity and last address in hex.

2. A 12-bit unit-address space with 8 B units: calculate capacity; explain difference from installed RAM.

3. Draw a typical CPU load path with L1D miss, L2 miss, L3 optional, DRAM, and OS-mediated SSD boundary; identify register-only path.

4. Explain how SRAM and DRAM differ and why volatile is not the same as refresh-required.

5. Toy bank unavailable for refresh 7 cycles out of 140, rest usable: availability?

6. Explain DIMM versus channel and why two modules don't guarantee dual-channel operation.

7. DDR5-5200, two aggregate 64-bit paths (four 32-bit subchannels), 2×16 GiB: capacity and ideal bandwidth.

8. For L=16 B, a=0x5E: block, offset, inclusive line range.

9. M D: for a=0x1AB, give block, offset, set, tag and address reconstruction.

10. M A trace `4,12,4,20,12` from cold. H/M and victims in order.

11. 120 L1 requests, 90 hits; L2 hits 24 of 30 remaining: L1 hit, conditional L2 hit, both miss fraction.

12. Explain a cold miss versus a conflict miss using M D and F; give a case of capacity miss in F.

13. WB model W: `W0=8,R0,R16,R0` with write allocate, cold. When does backing memory byte0 change? H/M?

14. Distinguish cache coherence, ordering between different addresses, and crash durability.

15. 180 MB at ideal 30 GB/s plus 3 µs startup: elapsed time?

16. AMAT: lookup 2 ns, total miss time 62 ns, miss rate 10%. Compute without double counting.

17. Layout fields 2/2, 8/8, 1/1, record alignment8 and base32: offsets, padding, size and next record address.

18. Local latency 90 ns, remote 150 ns, 30% remote: expected serial average; explain not a hardware measurement.

19. Give SECDED guarantee and distinguish on-die ECC from system protection; what if error report unavailable?

20. A simulator reports 75% hits; a real application has no timing measurements. Can you claim 75% faster inference? Explain comparison/evidence needed.

### 3.1 Blank knowledge attempt record

Attempt ID: ___   Date: ___   Reviewer/self-review: ___   Evidence location: ___

Record the original answer in your own evidence file or paper notebook and reference its location below. Leave the outcome blank until review. An independent correct answer is `1`; a wrong, incomplete or guided answer is `0` on the knowledge correctness ledger. Use `Not assessed` until attempted. The mastery competency scale in Section 8 is a different 0/1/2 scale.

| ID | Critical | Original evidence | Correctness | Gap / feedback | Fresh retest evidence / result |
| --- | --- | --- | --- | --- | --- |
| Q01 | Yes | ___ | Not assessed | ___ | ___ |
| Q02 | Yes | ___ | Not assessed | ___ | ___ |
| Q03 | Yes | ___ | Not assessed | ___ | ___ |
| Q04 | Yes | ___ | Not assessed | ___ | ___ |
| Q05 | No | ___ | Not assessed | ___ | ___ |
| Q06 | No | ___ | Not assessed | ___ | ___ |
| Q07 | Yes | ___ | Not assessed | ___ | ___ |
| Q08 | Yes | ___ | Not assessed | ___ | ___ |
| Q09 | Yes | ___ | Not assessed | ___ | ___ |
| Q10 | Yes | ___ | Not assessed | ___ | ___ |
| Q11 | Yes | ___ | Not assessed | ___ | ___ |
| Q12 | Yes | ___ | Not assessed | ___ | ___ |
| Q13 | Yes | ___ | Not assessed | ___ | ___ |
| Q14 | Yes | ___ | Not assessed | ___ | ___ |
| Q15 | No | ___ | Not assessed | ___ | ___ |
| Q16 | No | ___ | Not assessed | ___ | ___ |
| Q17 | Yes | ___ | Not assessed | ___ | ___ |
| Q18 | Yes | ___ | Not assessed | ___ | ___ |
| Q19 | Yes | ___ | Not assessed | ___ | ___ |
| Q20 | Yes | ___ | Not assessed | ___ | ___ |

Original correct count: ___ / 20. Original independently correct critical count: ___ / 16. Threshold and critical condition: ___. Remediated gaps: ___ . Knowledge gate after independent review: Not assessed / Pending / Pass.

## 4. Fresh practical assessment — fixture T

Complete all tasks below independently. This practical requires correct predictions AND genuine separate operational runs. Reference data in Section 7 are author-generated expected outputs only. A fully correct prediction copied into the operational ledger is not an execution. A paper-card run is a valid operational model observation if actually executed step by step with a fresh state and logged. A browser is optional. If neither route is genuinely executed, the practical gate remains pending.

### 4.1 T inputs and pre-execution hypothesis

Original fixture T (decimal byte addresses, in order):

```text
32, 33, 48, 32, 48, 36, 52, 36, 53, 32
```

Use model M exactly as declared. You must run D, A and F independently, each cold, with identical line size and total capacity. Do not sort, deduplicate or group requests. Do not count an invalid-slot fill as a valid eviction. Identify victims by block ID, not by tag or requested address. Write a short hypothesis before calculating: which accesses show nearby-byte use, which show reuse, and why might placement change the outcome? Do not assume every nearby access hits, or that increasing associativity always improves all traces. State what must remain fixed for a fair comparison.

For each run record every request: step, byte address (decimal; hex optional), block, offset, set, tag, selected set before and after, hit/miss, evicted block or none, and all sets after the operation in MRU-to-LRU order. Record all invalid ways explicitly or use empty entries with a declared fixed slot count. An ordered list represents logical recency, not a physical movement of data between ways. Record the miss category independently using the cold fully associative LRU reference: first reference to a block is compulsory; a repeated target miss that also misses F is capacity under this teaching convention; a repeated target miss that hits F is conflict. On a hit record no miss category. F has no conflict miss under the specified convention. Classification is diagnostic, not a separate hardware counter.

### 4.2 Prediction ledger (blank)

Produce a separate copy of this sheet for each of D, A and F. Predict every transition before executing or looking at the reference. Record complete initial and final states; keep the original prediction even if later corrected.

| Step | Byte address | Block | Offset | Set | Tag | Set before | H/M | Victim | Set after | All sets after | Miss class |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 32 | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ |
| 2 | 33 | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ |
| 3 | 48 | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ |
| 4 | 32 | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ |
| 5 | 48 | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ |
| 6 | 36 | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ |
| 7 | 52 | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ |
| 8 | 36 | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ |
| 9 | 53 | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ |
| 10 | 32 | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ |

### 4.3 Operational run: choose one approved route

**Paper-card route:** prepare four cards, each representing one valid/invalid line and its block identity. Arrange them into four sets of one, two sets of two, or one set of four according to the chosen configuration. Label sets and ways. Start with every card invalid. For each request independently decode the address, select only its set, check valid entries and tags, and either mark a hit and update recency or fill an invalid card; if the selected set is full choose its LRU resident and record the victim before replacement. Record the full state immediately after each request. Maintain a separate MRU→LRU list; do not treat moving a paper card as a physical memory operation. On completion record counters, then reset all cards, counters and recency before changing configuration. Execute the whole sequence again for each remaining configuration. Date the actual paper run and retain the ledger; photographs are optional and must be privacy-safe. Do not simply transfer the prediction table to the observed record.

**Optional browser route:** follow the operational route in [Labs/README.md](Labs/README.md), using the prescribed byte-addressed Michigan simulator (not a similarly named word-addressed tool). Verify that 512 B backing, 4 B blocks, set count and blocks/set match M and that replacement is LRU. Confirm with the documented preflight that the input syntax accepts decimal byte addresses. If the tool cannot represent the contract or expose sufficient state for verification, use paper instead; never change the fixture to fit a different simulator. Use one `ld` per request; no store or loop is needed. Reset and verify cold state and zero counters before each run. Step through and record states; a GUI screenshot of final counts alone is insufficient. Use the browser only as a bounded educational simulation, not hardware measurement.

```text
ld 32
ld 33
ld 48
ld 32
ld 48
ld 36
ld 52
ld 36
ld 53
ld 32
```

Run ID: ___; configuration: ___; method and tool version (if known): ___; date: ___; initial state confirmed: ___; instruction/address unit: ___; evidence path: ___; model deviations: ___ . If a deviation prevents equivalent operation, retain the failed preflight separately and repeat using an approved route.

### 4.4 Operational ledger (blank)

Make a separate sheet for each run. Record the actual transitions as they occur; the expected tables must not populate this ledger. Use the same field meanings as Section 4.2.

| Step | Byte address | Block | Offset | Set | Tag | Set before | H/M | Victim | Set after | All sets after | Observation reference |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 32 | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ |
| 2 | 33 | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ |
| 3 | 48 | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ |
| 4 | 32 | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ |
| 5 | 48 | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ |
| 6 | 36 | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ |
| 7 | 52 | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ |
| 8 | 36 | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ |
| 9 | 53 | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ |
| 10 | 32 | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ |

### 4.5 Quantitative comparison

Compute the hit and miss counts, rates, valid evictions, first-reference/conflict/capacity counts, requested payload bytes, and whole-line fill bytes for each of the three runs. For the stipulated serial timing model, lookup time is `h=2 ns` on every request; `p=40 ns` is an **additional** miss penalty, not the full miss duration. Calculate AMAT using your counts, and independently compute the same mean from the sum of the hit-path and miss-path durations divided by ten. These are analytical predictions, not elapsed simulator time or measured processor performance.

| Run | H | M | Hit % | Miss % | Valid evictions | Compulsory | Conflict | Capacity | Fill B | AMAT ns |
|---|---|---|---|---|---|---|---|---|---|---|
| T-D | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ |
| T-A | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ |
| T-F | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ |

Use counts before rounding; all denominators are ten requests, except a category percentage if you choose to compute one (declare its denominator). Validate conservation of requests, conservation of miss categories and bounds on occupancy. Compare the per-request differences between D and A/F. Identify which same-block reuse succeeds and which is prevented by conflicts. Explain why a greater hit rate in this toy trace does not prove a percentage improvement in real model inference. Distinguish data requested from line-fill traffic and describe why neither measures the physical memory bus.

### 4.6 Independent address reconstruction

With D, decode fresh address `a=511` into block, offset, set and tag. Give the nine-bit binary field partition and reconstruct the original decimal and hexadecimal address from those fields. Show the line's inclusive boundaries. Explain why the exclusive end address is not another valid byte in M. Do not access actual memory at that address.

### 4.7 Synthetic S3 capacity, bandwidth and hierarchy map

S3 stipulates two 8 GiB DDR4-2400 modules, assumed two active 64-bit payload paths operating at the stipulated rate for the calculation. Actual configured rate, achieved bandwidth, cache sizes, core count, topology, usable memory and system-level ECC are unknown. The original specification is synthetic; neither module population nor nameplate rate establishes an actual operating configuration.

Calculate installed capacity in GiB and bytes, ideal per-path and aggregate bandwidth in decimal GB/s, and explain the distinction between the theoretical figure and actual bandwidth. Explain why the abstract 9-bit model and Q01/Q02 address spaces are separate from S3 installed RAM. Draw a representative load path including register-only execution, L1I/L1D distinction where applicable, L2, optional L3, controller, DRAM, and OS/I/O-mediated secondary storage. Show the two assumed payload paths. Label unspecified cache sizes and topology unknown instead of inventing hardware facts; any illustrative topology must be explicitly labeled conceptual. Identify volatility, persistence and durability boundaries. Explain the possible additional remote path in a NUMA system without claiming S3 is NUMA. An authorized inventory may be attached as supplemental evidence only; it does not replace the S3 exercise.

### 4.8 Fresh layout and reliability cases

In an invented layout model, fields in declaration order have size/alignment `1/1` and `8/8` bytes, record alignment 8 bytes, and base address 64. Calculate relative offsets, absolute address ranges, internal and tail padding, total size, array stride and next record address. Draw a byte grid and independently verify that the start of the second record also satisfies the record alignment. State what assumption would have to be checked before applying the result to a real compiler or binary protocol.

Interpret two synthetic reliability samples; neither describes your actual computer. Sample C: a protected codeword with one erroneous bit has been corrected by a stipulated SECDED decoder and a corrected event is reported. Sample U: a protected codeword with two erroneous bits has been detected but not corrected by that decoder. Explain what the protection guarantee covers, what the report does and does not establish, what a responsible engineer would investigate or escalate through authorized channels, and why neither sample proves that other memory is error-free. Contrast on-die ECC with system-level protection; report unavailable error telemetry as unknown. Do not perform real fault injection. Explain briefly how coherence, memory ordering and durability are separate properties, and why an uncorrectable event cannot be treated as a successful data correction.

## 5. Practical evidence acceptance and reconciliation

Every requested row and metric must be correct independently. The following practical checklist operationalizes the original requirements; it does not introduce a numerical pass threshold. Keep the prediction, actual observation, reference and corrective retest separate. For each D/A/F run inspect the complete ledgers, comparing step by step, including pre-state, selected set, resident identity, replacement, result, recency and state of unaffected sets. If a mismatch appears at step k, check the state immediately before k; later mismatches may be consequences, not independent causes. Identify the first divergence, state which assumption or operation failed, fix the method, then rerun from cold with fresh inputs as appropriate. Never patch the observed log merely to match the expected table.

| Practical component | Acceptance evidence | Status / reference |
|---|---|---|
| T input and model contract | Exact T sequence, correct D/A/F configuration, cold resets | Not assessed / ___ |
| Independent predictions | Three complete 10-row ledgers | Not assessed / ___ |
| Operational execution | Three genuine 10-row observation ledgers, method recorded | Not assessed / ___ |
| Reconciliation | All 30 rows agree with validated reference or discrepancies corrected and independently retested | Not assessed / ___ |
| Metrics and locality | All three counts, rates, fill traffic and AMAT correct; classification and limits explained | Not assessed / ___ |
| Fresh address | 511 decomposition, reconstruction, range | Not assessed / ___ |
| S3 and map | Capacity and bandwidth, annotated hierarchy, unknowns and address-space distinction | Not assessed / ___ |
| Fresh layout | Offsets, absolute ranges, padding, size, stride and next record | Not assessed / ___ |
| Coherence/NUMA/ECC | Clear protection and locality boundaries, correct synthetic reliability interpretation | Not assessed / ___ |
| Provenance and safety | Genuine separated evidence, both vetoes passed | Not assessed / ___ |

For a reviewer-substituted equivalent trace/configuration, record the original requirement being tested and the complete new contract, generate and independently verify a separate reference key **before grading**, require independent prediction and all applicable operational runs, and preserve the original and replacement evidence. No easier substitute that omits associativity, eviction reasoning or a required competency. If self-assessing, keep the fresh key hidden until completion. Do not reuse a known trace solely to obtain a memorized pass. Use a fresh bounded variant of T for failed trace competencies. If a model contract changes, recalculate field widths and metrics rather than compare to T's reference.

### 5.1 Discrepancy and remediation record (blank)

| Attempt / run | Step / item | Predicted | Observed | Reference | First cause | Correction | Fresh evidence / date | Result |
|---|---|---|---|---|---|---|---|---|
| ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ |

If no discrepancies were found, explicitly state that all rows were compared and provide the comparison record; an empty table alone is not evidence of verification. Suggested check methods: quotient/remainder plus address reconstruction; set membership plus independent reuse-distance reasoning; count-conservation plus weighted-path timing; explicit byte grid plus rounding formula. Check actual evidence rather than report author-side test counts as your own.

## 6. Submission and reviewer workflow (before opening the key)

Submit the admission record, original 20 answers, critical question checklist, original T predictions, actual D/A/F execution ledgers, metrics, S3 calculations/map, independent reconstruction, layout, reliability interpretation, evidence source labels, discrepancy record and all fresh retests. Preserve original dates and method/version details; no software installation or actual hardware test is mandatory. Use the workbook Sections 9, 11 and 12 for cross-references, gaps and phase status. The reviewer may be another learner or mentor who understands the declared model, or a carefully separated self-review. The reviewer evaluates evidence and reasoning, not merely matching numbers. A correct number without an independent explanation is not adequate for competency score 2.

Reviewer order: confirm admission; check safety/evidence integrity; inspect sealed original knowledge attempt; inspect predictions and observed logs separately; compare references; inspect mathematical derivations and architecture; identify gaps; specify fresh tests; reassess critical items and practical requirements; complete the sixteen mastery rows and vetoes. If the reference key itself appears inconsistent, preserve the suspected discrepancy, recompute independently from the contract and resolve before grading; never alter a correct learner result to fit an erroneous key. Record uncertainty rather than guessing. A self-review using visible answers cannot be called independent; use new inputs and a fresh verified key instead.

---

## 7. Verification reference and worked answer key — open only after independent attempt

**Reference-model output and expected answers, not learner observations.** If you have not recorded all original answers, predictions and actual operational runs, stop reading here. The original knowledge answer key is expanded below with reasoning and grading requirements; valid equivalent explanations or calculations are acceptable.

### Q01 — worked answer (critical)

A 14-bit unsigned byte address can select 2^14 = 16,384 byte locations, i.e. 16 KiB. Valid decimal addresses are 0 through 16,383; the last is `0x3FFF` (hex). Check: 0x4000 = 16,384 is the exclusive end, not a valid address. Require capacity and last address with byte addressability.

### Q02 — worked answer (critical)

There are 2^12 = 4,096 addressable units. Each unit holds 8 B, so capacity is 4,096 × 8 = 32,768 B = 32 KiB. Address values identify units, not individual bytes in this stipulated space. Physical installed RAM is a hardware capacity, and mappings, reservations and implementation can differ from the abstract addressable range. Require both arithmetic and distinction.

### Q03 — worked answer (critical)

One representative path (not a universal physical pipeline):

```text
Register operands --> execution unit --> register result
                       |
                       | load effective address / data request
                       v
                     L1D --miss--> L2 --miss--> optional L3
                                                    | unresolved miss
                                                    v
                                          memory controller --> DRAM

OS / filesystem / I/O-mediated storage transfer <--> working memory
```

If L3 is absent, proceed from unresolved L2 miss toward the memory subsystem. An ordinary cache miss is not a disk read; storage involvement requires a separate OS/I/O mechanism. Register-only arithmetic need not issue a data-memory access, though instruction fetch is separate. Require optional L3, DRAM/controller, separate storage boundary and register-only explanation.

### Q04 — worked answer (critical)

Ordinary SRAM uses powered feedback to maintain a bistable state and does not need periodic DRAM-style refresh. DRAM stores information as charge on a capacitor accessed by a transistor; leakage requires refresh, with sensing/restoration in the access mechanism. Both lose ordinary stored state without power. Volatile describes retention without power, not refresh necessity. Require the two mechanisms and the distinction.

### Q05 — worked answer

Usable cycles = 140 − 7 = 133. Availability = 133/140 = 0.95 = 95%. The other 5% is stipulated refresh unavailability. This is a toy single-resource availability ratio, not achieved bandwidth.

### Q06 — worked answer

A DIMM is a physical memory module contributing capacity; a channel is an independently serviceable controller interface/data path. Two modules could occupy slots sharing a channel or operate with a platform-specific population and rate. Controller support, routing and configured operation establish active channels; module count alone does not. No physical reseating is required.

### Q07 — worked answer (critical)

Installed capacity = 2 × 16 GiB = 32 GiB. Payload bytes per aggregate path = 64/8 = 8; peak = 5200 × 10^6 × 8 × 2 B/s = 83.2 GB/s. Equivalently 5200 × 4 × 4 / 1000 = 83.2 GB/s. The rate already counts DDR transfers; do not double again or count both subchannel and aggregate widths simultaneously. This is an ideal bound.

### Q08 — worked answer (critical)

`0x5E` = 94. Divide by 16: quotient 5, remainder 14. Block 5 begins at 5×16 = 80 and ends at 95 inclusive (`0x50–0x5F`). Reconstruct 80+14=94. Require block, offset and range.

### Q09 — worked answer (critical)

`0x1AB` = 427 = `110101011` in nine bits. Divide 427 by 4: block 106, offset 3. Divide 106 by 4 sets: tag 26, set 2. Binary fields `11010 | 10 | 11` (the bars are field separators). Reconstruction `(26×4+2)×4+3=427`. Require all fields and reconstruction.

### Q10 — worked answer (critical)

All blocks map to A set 1. The correct state transitions (MRU→LRU):

| Step | Address | Block | Tag | Before | H/M | Victim | After |
|---|---|---|---|---|---|---|---|
| 1 | 4 | 1 | 0 | [] | M | — | [1] |
| 2 | 12 | 3 | 1 | [1] | M | — | [3, 1] |
| 3 | 4 | 1 | 0 | [3, 1] | H | — | [1, 3] |
| 4 | 20 | 5 | 2 | [1, 3] | M | 3 | [5, 1] |
| 5 | 12 | 3 | 1 | [5, 1] | M | 1 | [3, 5] |

Set 0 stays empty. H/M is `M M H M M`; victims 3 then 1. A hit promotes recency at step 3; evicting block 1 at step 4 would be FIFO-like, not LRU. Require correct decisions and victim identities.

### Q11 — worked answer (critical)

L1 rate = 90/120 = 75%; L1 misses = 30. Conditional L2 hit rate = 24/30 = 80%; L2 misses = 6. Both-miss fraction = 6/120 = 5%, also (30/120)(6/30)=0.05. L2 global contribution is 24/120=20%, not 80%. Require the three requested rates with denominators.

### Q12 — worked answer (critical)

The first reference to a block in a cold run is compulsory. For `0,16,0,16`, blocks 0 and 4 share D set 0, so D is M M M M, whereas F is M M H H. The repeated D misses are conflicts under the F reference convention. For `0,4,8,12,16,0`, five different blocks compete for F’s four lines; after block 4 is inserted, block 0 has been evicted, so the final reference misses F and is capacity. Require first-reference definition, a conflict comparison and a valid capacity example.

### Q13 — worked answer (critical)

In W (write-back, write allocate), backing bytes initially zero. All operations use set 0:

| Operation | H/M | Valid victim | Resident block / bytes after | Dirty after | Backing byte 0 | Read value | Fill B | Write B |
|---|---|---|---|---|---|---|---|---|
| W0=8 | M | — | 0 / [8,0,0,0] | Yes | 0 | — | 4 | 0 |
| R0 | H | — | 0 / [8,0,0,0] | Yes | 0 | 8 | 0 | 0 |
| R16 | M | 0 dirty | 4 / [0,0,0,0] | No | 8 | 0 | 4 | 4 |
| R0 | M | 4 clean | 0 / [8,0,0,0] | No | 8 | 8 | 4 | 0 |

H/M is `M H M M`; backing byte 0 first changes to 8 at R16 when dirty block 0 is written back. Require both the timing of propagation and correct trace. The final read retrieves the updated value, not stale zero. No final flush is assumed.

### Q14 — worked answer (critical)

Coherence coordinates accesses and copies of the same memory location, including invalidating or supplying current copies as required. A memory consistency/ordering model constrains how operations on different locations may be observed; correct concurrent software still needs appropriate synchronization. Crash durability concerns surviving a stated failure after a persistence commitment. Coherent or write-through data may still be volatile. Require all three boundaries, not a claim that coherence guarantees all cross-address orderings or durable writes.

### Q15 — worked answer

180 MB = 180×10^6 B, 30 GB/s = 30×10^9 B/s. Transfer duration = 0.006 s = 6 ms. Separate startup = 3 µs = 0.003 ms. Total = 6.003 ms assuming nonoverlapping overhead and constant ideal rate.

### Q16 — worked answer

The 62 ns is the total miss time, already including the 2 ns lookup. AMAT = 0.9×2 + 0.1×62 = 1.8+6.2 = 8 ns. Equivalently additional penalty = 62−2=60 ns, so 2+0.1×60=8 ns. Do not use 2+0.1×62.

### Q17 — worked answer (critical)

Use aligned record base 32 and field order as given. Relative and absolute ranges:

| Item | Offsets | Absolute bytes | Size B |
|---|---|---|---|
| First field | 0–1 | 32–33 | 2 |
| Internal padding | 2–7 | 34–39 | 6 |
| Second field | 8–15 | 40–47 | 8 |
| Third field | 16 | 48 | 1 |
| Tail padding | 17–23 | 49–55 | 7 |

Payload 11 B; padding 6+7=13 B; total 24 B. The next record starts at 32+24=56, divisible by 8. Require all offsets, padding and size/next start; actual ABI may differ.

### Q18 — worked answer (critical)

Expected serial mean = 0.7×90+0.3×150=63+45=108 ns. Also 90+0.3×(150−90)=108 ns. Both endpoint latencies and the request fraction are stipulated, so this is a modeled average, not an instrumented hardware measurement or parallel runtime.

### Q19 — worked answer (critical)

For a specified protected codeword and SECDED error model: correct any single-bit error and detect any double-bit error; larger patterns are not generally guaranteed. On-die ECC protects an internal device domain and does not establish external transfer protection, host visibility or system-level ECC enablement. If the report is unavailable, record unknown (not zero errors). Require guarantee, protection-boundary distinction and honest handling of unavailable evidence.

### Q20 — worked answer (critical)

No. A 75% cache hit ratio describes one modeled request population, not a 75% speedup of an actual application. A valid inference performance comparison needs a documented baseline, same workload, model/quality target, hardware and software configuration, controlled conditions, repeated timing observations and appropriate metrics such as latency or throughput. State what changed and what did not; separate simulated predictions from measured results. Require rejection of the unsupported claim and relevant evidence.

### 7.1 Fixture T complete expected state transitions

Each row below is a reference-model output, not a browser screenshot or learner evidence. States list block IDs in MRU→LRU order, with `[]` indicating no valid entries. An empty victim field (shown as —) indicates no valid eviction. The prior state in the first row is entirely cold; unaffected sets are unchanged. The table gives both the selected set before and all sets after. A classification of `—` means a hit, not a miss category.

#### T-D expected ledger

| Step | Address | Block | Offset | Set | Tag | Set before | H/M | Victim | Set after | All sets after | Class |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 32 | 8 | 0 | 0 | 2 | [] | M | — | [8] | S0=[8] ; S1=[] ; S2=[] ; S3=[] | Compulsory |
| 2 | 33 | 8 | 1 | 0 | 2 | [8] | H | — | [8] | S0=[8] ; S1=[] ; S2=[] ; S3=[] | — |
| 3 | 48 | 12 | 0 | 0 | 3 | [8] | M | 8 | [12] | S0=[12] ; S1=[] ; S2=[] ; S3=[] | Compulsory |
| 4 | 32 | 8 | 0 | 0 | 2 | [12] | M | 12 | [8] | S0=[8] ; S1=[] ; S2=[] ; S3=[] | Conflict |
| 5 | 48 | 12 | 0 | 0 | 3 | [8] | M | 8 | [12] | S0=[12] ; S1=[] ; S2=[] ; S3=[] | Conflict |
| 6 | 36 | 9 | 0 | 1 | 2 | [] | M | — | [9] | S0=[12] ; S1=[9] ; S2=[] ; S3=[] | Compulsory |
| 7 | 52 | 13 | 0 | 1 | 3 | [9] | M | 9 | [13] | S0=[12] ; S1=[13] ; S2=[] ; S3=[] | Compulsory |
| 8 | 36 | 9 | 0 | 1 | 2 | [13] | M | 13 | [9] | S0=[12] ; S1=[9] ; S2=[] ; S3=[] | Conflict |
| 9 | 53 | 13 | 1 | 1 | 3 | [9] | M | 9 | [13] | S0=[12] ; S1=[13] ; S2=[] ; S3=[] | Conflict |
| 10 | 32 | 8 | 0 | 0 | 2 | [12] | M | 12 | [8] | S0=[8] ; S1=[13] ; S2=[] ; S3=[] | Conflict |

#### T-A expected ledger

| Step | Address | Block | Offset | Set | Tag | Set before | H/M | Victim | Set after | All sets after | Class |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 32 | 8 | 0 | 0 | 4 | [] | M | — | [8] | S0=[8] ; S1=[] | Compulsory |
| 2 | 33 | 8 | 1 | 0 | 4 | [8] | H | — | [8] | S0=[8] ; S1=[] | — |
| 3 | 48 | 12 | 0 | 0 | 6 | [8] | M | — | [12, 8] | S0=[12, 8] ; S1=[] | Compulsory |
| 4 | 32 | 8 | 0 | 0 | 4 | [12, 8] | H | — | [8, 12] | S0=[8, 12] ; S1=[] | — |
| 5 | 48 | 12 | 0 | 0 | 6 | [8, 12] | H | — | [12, 8] | S0=[12, 8] ; S1=[] | — |
| 6 | 36 | 9 | 0 | 1 | 4 | [] | M | — | [9] | S0=[12, 8] ; S1=[9] | Compulsory |
| 7 | 52 | 13 | 0 | 1 | 6 | [9] | M | — | [13, 9] | S0=[12, 8] ; S1=[13, 9] | Compulsory |
| 8 | 36 | 9 | 0 | 1 | 4 | [13, 9] | H | — | [9, 13] | S0=[12, 8] ; S1=[9, 13] | — |
| 9 | 53 | 13 | 1 | 1 | 6 | [9, 13] | H | — | [13, 9] | S0=[12, 8] ; S1=[13, 9] | — |
| 10 | 32 | 8 | 0 | 0 | 4 | [12, 8] | H | — | [8, 12] | S0=[8, 12] ; S1=[13, 9] | — |

#### T-F expected ledger

| Step | Address | Block | Offset | Set | Tag | Set before | H/M | Victim | Set after | All sets after | Class |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 32 | 8 | 0 | 0 | 8 | [] | M | — | [8] | S0=[8] | Compulsory |
| 2 | 33 | 8 | 1 | 0 | 8 | [8] | H | — | [8] | S0=[8] | — |
| 3 | 48 | 12 | 0 | 0 | 12 | [8] | M | — | [12, 8] | S0=[12, 8] | Compulsory |
| 4 | 32 | 8 | 0 | 0 | 8 | [12, 8] | H | — | [8, 12] | S0=[8, 12] | — |
| 5 | 48 | 12 | 0 | 0 | 12 | [8, 12] | H | — | [12, 8] | S0=[12, 8] | — |
| 6 | 36 | 9 | 0 | 0 | 9 | [12, 8] | M | — | [9, 12, 8] | S0=[9, 12, 8] | Compulsory |
| 7 | 52 | 13 | 0 | 0 | 13 | [9, 12, 8] | M | — | [13, 9, 12, 8] | S0=[13, 9, 12, 8] | Compulsory |
| 8 | 36 | 9 | 0 | 0 | 9 | [13, 9, 12, 8] | H | — | [9, 13, 12, 8] | S0=[9, 13, 12, 8] | — |
| 9 | 53 | 13 | 1 | 0 | 13 | [9, 13, 12, 8] | H | — | [13, 9, 12, 8] | S0=[13, 9, 12, 8] | — |
| 10 | 32 | 8 | 0 | 0 | 8 | [13, 9, 12, 8] | H | — | [8, 13, 9, 12] | S0=[8, 13, 9, 12] | — |

### 7.2 T quantitative verification

| Run | Hits | Misses | Hit rate | Miss rate | Evictions | Compulsory | Conflict | Capacity | Fill B | AMAT |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| D | 1 | 9 | 10% | 90% | 7 | 4 | 5 | 0 | 36 | 38 ns |
| A | 6 | 4 | 60% | 40% | 0 | 4 | 0 | 0 | 16 | 18 ns |
| F | 6 | 4 | 60% | 40% | 0 | 4 | 0 | 0 | 16 | 18 ns |

Each run requests 10 B in ten single-byte reads (not ten distinct bytes). D: 1 hit and 9 misses, 36 B fills; AMAT = 2 + (9/10)×40 = 38 ns. Independently `(1×2+9×42)/10=380/10=38 ns`. A and F: 6 hits and 4 misses, 16 B fills; AMAT = 2+(4/10)×40=18 ns; `(6×2+4×42)/10=180/10=18 ns`. Both have four compulsory misses and no repeated misses. D has five conflict misses, no capacity misses and seven valid evictions because only sets 0 and 1 become occupied; two of the nine misses fill previously invalid lines. A/F have no valid evictions. All three see four distinct blocks (8, 12, 9, 13). D set 0 can retain only one of 8 and 12, set 1 only one of 9 and 13. In A each pair fits; F holds all four blocks. The adjacent request 33 after 32 hits in every configuration; the request 53 after intervening 36 misses D although its block was recently used. Repeated 32 and 48 illustrate temporal reuse, which does not guarantee residency. No actual memory performance claim follows from these reference calculations.

### 7.3 Fresh address reconstruction reference

For 511: `0x1FF` = `111111111` (9 bits). Block = floor(511/4)=127; offset=3. D set = 127 mod 4=3; tag=floor(127/4)=31. Binary fields `11111 | 11 | 11`. Reconstruction `(31×4+3)×4+3=511`. Block 127 occupies 508–511 inclusive (`0x1FC–0x1FF`); 512 is the exclusive end and outside M. Check that 4×127+3=511.

### 7.4 S3 reference calculations and representative diagram

Installed capacity = 2×8 GiB = 16 GiB = 17,179,869,184 B. Each assumed 64-bit path transfers 8 payload bytes per transfer, so 2400×10^6×8 = 19.2×10^9 B/s = 19.2 GB/s per path. Two paths give 38.4 GB/s ideal aggregate peak. No extra DDR factor; active operation at that rate is a stipulated model input, actual configured speed and achieved rate remain unknown. Usable capacity may differ from installed capacity. Do not infer actual NUMA nodes or ECC from the module names.

```text
CPU register operands --> execution units --> register result

CPU instruction fetch      CPU load/store request
              |                 |
            L1I               L1D       (representative split L1)
              \                 /
               L2 (topology unspecified)
                     |
              L3 if present
                     |
              memory controller
                 /          \
        64-bit path       64-bit path    (assumed for S3 arithmetic)
        DDR4-2400 8 GiB   DDR4-2400 8 GiB

Software / OS / I/O <--> RAM and persistent storage
```

Register/cache/ordinary DRAM state is volatile; storage media retain data without normal power but accepted writes are not necessarily crash durable until the relevant persistence protocol succeeds. A NUMA system may route an unresolved miss over a fabric to a remote memory controller; S3 topology is not known. The memory path diagram is conceptual, not observed. The toy 512 B address space and independent knowledge-test spaces are mathematical models, not S3 physical address limits.

### 7.5 Fresh record layout reference

| Item | Relative offsets | Absolute byte addresses | Size B |
|---|---|---|---|
| First field | 0 | 64 | 1 |
| Internal padding | 1–7 | 65–71 | 7 |
| Second field | 8–15 | 72–79 | 8 |
| Tail padding | none | none | 0 |

```text
relative: 00 01 02 03 04 05 06 07 08 09 10 11 12 13 14 15
content :  A  p  p  p  p  p  p  p  B  B  B  B  B  B  B  B
```

Record size and array stride are 16 B; next record starts at 80, which is divisible by 8. Payload 9 B + padding 7 B = 16 B; end before rounding is already 16. The layout follows the given fictional field sizes, alignments and order, not an inferred compiler implementation. Virtual contiguity does not prove physical contiguity. A separate fresh crossing example from lesson 11 may be used to demonstrate the checklist row if not otherwise evidenced.

### 7.6 Reliability and architecture reference

Sample C is a corrected error within the stipulated single-bit SECDED protection. The corrected result does not prove permanent fault repair or absence of future errors; record the event and refer recurring events to authorized reliability monitoring. Sample U is a detected uncorrectable double-bit error in that codeword; do not treat its data as valid corrected output. Follow the platform's documented error-handling and recovery procedures under authorization; an uncorrectable event need not have identical consequences on all platforms. Missing logs mean unknown. Both samples are invented; no real event counts are established. On-die ECC is internal to DRAM and not proof of host-path protection. Coherence coordinates copies of a location; cross-address ordering and software synchronization are separate; crash durability requires a defined persistence/failure boundary. NUMA locality is requester/target dependent. No physical experiments or policy changes are needed.

## 8. Competency scoring, remediation and final mastery decision

The original competency rows are preserved below. Score **0** = cannot do/explain or assessed evidence insufficient; **1** = guided or partial; **2** = independently correct, explained and reproducibly evidenced. `Not assessed` is a pending state, not an assessed zero. Every core row must achieve 2; awareness items require only their prescribed awareness depth, not advanced implementation. Use original and fresh retest scores separately; no average. Evidence from earlier phases may support a row, but the fresh knowledge/practical tests remain mandatory and must be independently passed. A raw knowledge score is not a substitute for the competency matrix.

| Competency | Evidence required | Score 0/1/2 |
|---|---|---|
| Addresses and data values | fresh range, capacity and byte layout calculations | ___ |
| Hierarchy and persistence | accurate diagram and explanation, source-labeled inventory | ___ |
| SRAM/DRAM and refresh | independent conceptual mechanism and arithmetic | ___ |
| Capacity/channels/bandwidth | two fresh computations, DDR5 count distinction | ___ |
| Lines/locality | independent range and pattern explanation | ___ |
| Hit/miss and nested rates | fresh count and denominator calculations | ___ |
| Mapping, replacement, eviction | independent D/A/F traces, valid/tag/LRU | ___ |
| Writes/coherence | separate write ledger and conceptual differences | ___ |
| Latency/throughput | calculations and peak/achieved distinction | ___ |
| Alignment and contiguity | fresh layout, stride, crossing example | ___ |
| Controller/NUMA | diagram, weighted calculation and topology caveat | ___ |
| ECC/reliability | protected error class, limitations and evidence handling | ___ |
| Lab and independent execution | G and I evidence, safe method, retest log | ___ |
| Assessed project | 12/12 rows at 2 plus both vetoes | ___ |
| Knowledge test | threshold and critical items correct, all gaps remediated | ___ |
| Fresh practical | T independent operational runs, complete correct evidence | ___ |

### 8.1 Evidence and retest worksheet

Complete one row for each competency. Record the evidence path, original date, score, gap, fresh task and recheck date; use the workbook to retain original and corrected evidence.

| ID | Competency | Evidence path | Date | Original score | Gap | Fresh task / evidence | Recheck date | Verified score |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| C01 | Addresses and data values | ___ | ___ | Not assessed | ___ | ___ | ___ | ___ |
| C02 | Hierarchy and persistence | ___ | ___ | Not assessed | ___ | ___ | ___ | ___ |
| C03 | SRAM/DRAM and refresh | ___ | ___ | Not assessed | ___ | ___ | ___ | ___ |
| C04 | Capacity/channels/bandwidth | ___ | ___ | Not assessed | ___ | ___ | ___ | ___ |
| C05 | Lines/locality | ___ | ___ | Not assessed | ___ | ___ | ___ | ___ |
| C06 | Hit/miss and nested rates | ___ | ___ | Not assessed | ___ | ___ | ___ | ___ |
| C07 | Mapping, replacement, eviction | ___ | ___ | Not assessed | ___ | ___ | ___ | ___ |
| C08 | Writes/coherence | ___ | ___ | Not assessed | ___ | ___ | ___ | ___ |
| C09 | Latency/throughput | ___ | ___ | Not assessed | ___ | ___ | ___ | ___ |
| C10 | Alignment and contiguity | ___ | ___ | Not assessed | ___ | ___ | ___ | ___ |
| C11 | Controller/NUMA | ___ | ___ | Not assessed | ___ | ___ | ___ | ___ |
| C12 | ECC/reliability | ___ | ___ | Not assessed | ___ | ___ | ___ | ___ |
| C13 | Lab and independent execution | ___ | ___ | Not assessed | ___ | ___ | ___ | ___ |
| C14 | Assessed project | ___ | ___ | Not assessed | ___ | ___ | ___ | ___ |
| C15 | Knowledge test | ___ | ___ | Not assessed | ___ | ___ | ___ | ___ |
| C16 | Fresh practical | ___ | ___ | Not assessed | ___ | ___ | ___ | ___ |

### 8.2 Targeted fresh reassessment guide

Select new inputs, not memorized answers. The reviewer generates a verified key before grading; these are retest design recipes, not already administered tests. For self-study choose changed values without opening the original key, complete the new attempt, then verify independently. If the item cannot be verified, leave it pending. Each failed competency needs a fresh task with equivalent depth and independent evidence; the required original fixture and project evidence remain in the record.

| Gap / question IDs | Return to | Fresh retest design and independent check |
|---|---|---|
| Q01–02: capacity and address range | Lessons 01, 05 | Change address width and unit size; reconstruct last address from binary/hex, compare abstract capacity with distinct installed capacity. |
| Q03: hierarchy | Lessons 02, 07 | Draw a different load-path topology, optional L3 and separate storage route; explain register-only arithmetic. |
| Q04–05: cell and refresh | Lessons 03–04 | Explain cell retention without notes; change blocked cycles and denominator, verify complement. |
| Q06–07: channels | Lesson 05 | Change module capacity and effective rate; compute bandwidth two equivalent ways with stated payload widths. |
| Q08: line bounds | Lesson 06 | Choose fresh valid address near a boundary and power-of-two line size; verify range and offset by enumeration. |
| Q09–10, Q12: mapping and replacement | Lesson 08 | Choose fresh valid addresses that repeat, compete and exercise LRU. Independently decode/reconstruct and trace all relevant configurations. |
| Q11: denominators | Lesson 07 | Choose new consistent integer counts, compute local/global rates and conserve requests. |
| Q13–14: write and coherence | Lesson 09 | Change stored byte/address, include a dirty conflict eviction and later read; separately explain same-location coherence and cross-location ordering. |
| Q15–16: timing | Lesson 10 | Change payload/rate/startup, then calculate AMAT with total miss duration and verify via additional penalty. |
| Q17: layout | Lesson 11 | Change field order/sizes/alignments and aligned base; build explicit byte grid and calculate next record, compare crossing if required. |
| Q18: NUMA | Lesson 12 | Change fixed local/remote latencies and fraction; verify weighted mean by counts and endpoint difference. |
| Q19: ECC | Lesson 13 | Change synthetic event wording and report visibility; state scope and safe interpretation, never perform real injection. |
| Q20: evidence | Lesson 10 and workbook | Evaluate a different unsupported performance claim; specify a fair measurement design and evidence classes. |
| T, S3, layout or supporting practical | Relevant lesson and Labs/README.md | Change inputs at equivalent depth, independently predict, execute required model runs from cold, reconcile all rows, calculate metrics and document provenance. |
| Project or labs evidence | Original lab/project file and rubric | Remediate the failed required criterion using its prescribed fresh-retest protocol; do not waive the inherited acceptance gate. |

Use the module's complete instructional sequence and workbook for revisiting weak topics; the following navigation is provided for targeted remediation, not a second course.

- Lesson 01: [memory addresses address space and addressability](01-memory-addresses-address-space-and-addressability.md)

- Lesson 02: [registers cache ram and secondary storage hierarchy](02-registers-cache-ram-and-secondary-storage-hierarchy.md)

- Lesson 03: [volatile versus nonvolatile memory](03-volatile-versus-nonvolatile-memory.md)

- Lesson 04: [sram dram and memory refresh](04-sram-dram-and-memory-refresh.md)

- Lesson 05: [ram capacity memory channels and bandwidth](05-ram-capacity-memory-channels-and-bandwidth.md)

- Lesson 06: [cache lines and spatial temporal locality](06-cache-lines-and-spatial-temporal-locality.md)

- Lesson 07: [l1 l2 l3 cache and cache hits misses](07-l1-l2-l3-cache-and-cache-hits-misses.md)

- Lesson 08: [cache mapping associativity and eviction intuition](08-cache-mapping-associativity-and-eviction-intuition.md)

- Lesson 09: [write through write back and cache coherence intuition](09-write-through-write-back-and-cache-coherence-intuition.md)

- Lesson 10: [memory latency versus bandwidth](10-memory-latency-versus-bandwidth.md)

- Lesson 11: [alignment padding and contiguous memory](11-alignment-padding-and-contiguous-memory.md)

- Lesson 12: [memory controllers and numa awareness](12-memory-controllers-and-numa-awareness.md)

- Lesson 13: [ecc memory and memory reliability](13-ecc-memory-and-memory-reliability.md)

### 8.3 Final noncompensatory gate

| Mandatory gate | Pass condition | Evidence / status |
|---|---|---|
| Admission | Prior foundations and required phases established | ___ / Not assessed |
| Guided/independent labs | Both accepted; genuine G and I records | ___ / Not assessed |
| Formative remediation | All missed concepts corrected independently | ___ / Not assessed |
| Project | P01–P12 each score 2, 24/24, P12 fresh reproduction, both vetoes pass | ___ / Not assessed |
| Knowledge | At least 18/20 independently correct and all 16 critical items correct; all gaps freshly remediated | ___ / Not assessed |
| Fresh practical | T-D/A/F genuine separate runs and every required item independently correct | ___ / Not assessed |
| Core competencies | All sixteen rows independently at 2 | ___ / Not assessed |
| Safety veto | Passed independently | ___ / Not assessed |
| Evidence-integrity veto | Passed independently | ___ / Not assessed |

The gate is a logical AND, not a weighted mean. If any gate is missing, pending or failed, the exit decision is not passed. For example, a 19/20 original score with a missed critical item blocks the knowledge gate; an 18/20 score with all critical correct meets the numerical condition but missed concepts still need fresh correction; a 20/20 score and complete project cannot replace an unexecuted T-F run. Even correct computations cannot override unsafe procedures or false observation claims. Do not infer mastery from instructional file delivery. A safety or integrity failure must be resolved with safe, genuine replacement evidence before the relevant veto is cleared.

Final review date: ___ . Reviewer or self-review identity/role (non-sensitive): ___ . Evidence index: ___ . Original knowledge score: ___ . Critical count: ___ . Fresh reassessment references: ___ . Project acceptance reference: ___ . T practical reference: ___ . Both veto results: ___ . Remaining gaps: ___ . Final exit decision: **Not assessed** (replace only when genuinely reviewed). Next review date: ___ .

## 9. Downstream handoff and scope boundary

Only after the mastery gate passes and an explicit next instruction is given, proceed to `06-Storage-Devices-and-Data-Persistence/` in the same hardware and processor architecture category. It begins with `01-hdd-platters-seek-time-and-rotational-latency.md` in the parent curriculum tree. Do not start that file within this assessment. Carry forward the source-labeled hierarchy diagram, corrected calculations, trace procedure, independent evidence and limitation register. Use the volatile/persistent and durability distinctions when learning storage internals, device interfaces, logical blocks, write buffers, backups and storage performance. Storage is not another ordinary CPU cache level.

| Later curriculum area | Reusable foundation | Deferred depth |
|---|---|---|
| Module 06 — Storage Devices and Data Persistence | Byte units, persistence, buffers, latency and throughput | HDD/SSD internals, storage interfaces, I/O, endurance and durability |
| Module 07 — Motherboard, Buses, Devices and System Boot | Controller and channel relationships | Bus, firmware and device architecture |
| Module 09 — Operating System Memory Management | Address-space reasoning, virtual/physical distinction | Pages, TLB, allocation, swapping and isolation |
| Module 16 — GPU and AI Accelerator Architecture | Data movement, locality, bandwidth and capacity | VRAM, HBM, accelerator execution and profiling |
| Module 17 — System Performance Measurement and Troubleshooting | Hypotheses, denominators, modeled vs measured results | Controlled actual benchmarking and counters |
| Module 19 — Integrated Capstone and Programming Readiness | Reproducible evidence and safe reasoning | Integrated Stage 0 exit assessment |
| Downstream software, data, ML/MLOps and AI infrastructure | Memory footprints, locality, capacity planning and reliability | Production profiling, runtime-specific layouts, model/activation sizing, measured deployment trade-offs |

Stage 0 completion belongs to module 19, not module 05. Actual production readiness requires subsequent learning and demonstrated engineering outcomes. No real inference speedup, hardware performance or error-free operation is established by this module's toy simulations. This is the final instructional entry in the 23-file module tree; learner completion depends on the recorded gates, not the existence of those files.
