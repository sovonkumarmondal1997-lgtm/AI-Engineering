# Projects — Memory Architecture and Hierarchy

**Module:** `05-Memory-Architecture-and-Hierarchy/`  
**Category:** `C02-Computer Hardware and Processor Architecture/`  
**Version:** 1.0 — instructional baseline  
**Assessed project:** Memory hierarchy map and comparative locality investigation  
**Purpose:** Project admission, scope, execution plan, evidence contract, acceptance navigation and independent review.

This is the entry guide for **one assessed engineering project**. It is not a completed project report, a second guided lab, a software application specification or a processor-design assignment. You will use the knowledge and evidence practices established in lessons 01–13, guided fixture G, independent fixture I and the formative assessment. The final work must be independently defensible. No programming, paid compute, specialized hardware, physical memory changes or stress tests are required.

Read this file first, then the [project acceptance criteria](project-acceptance-criteria.md), and only then the [project brief](01-map-memory-hierarchy-and-predict-locality.md). Do not consult expected trace tables until your own predictions and operational runs are recorded. A reviewer may keep the reference answers separate. Later links are scheduled curriculum targets; if a file has not yet been supplied, do not begin the assessed implementation or invent a replacement rubric.

## 1. Engineering context and learning outcomes

Imagine a software team investigating why memory-intensive operations show different behavior. Before suggesting a cache optimization, the team needs to know what resources the system has, what is merely assumed, what access pattern is being compared, and whether the comparison is reproducible. A specification sheet can establish a supported configuration, not the actual throughput of a workload. A cache simulator can establish what happens under its rules, not the execution time of a real application.

Your task is to produce a technical report that distinguishes those boundaries. Begin with a known memory hierarchy, compare two fixed read traces under three equally sized cache organizations, calculate metrics under explicit assumptions and explain the architectural mechanisms that account for the results. Demonstrate the complementary layout, write-policy, NUMA and reliability concepts. End with a recommendation supported by your evidence and a statement of what would still need to be measured in a future, authorized study.

The engineering question is not “which cache is always best?” It is “under these stated inputs and placement rules, what changes, why, and what evidence is sufficient to support a limited conclusion?” Treat a result contrary to your hypothesis as useful evidence, not something to hide or adjust away.

On completion you should be able to:

- Interpret a dated, authorized hardware inventory or supplied synthetic specification; distinguish registers, cache levels, memory controllers, RAM and persistent storage, including scope and sharing.
- Explain addressability, installed capacity, effective transfer rates, payload width and theoretical bandwidth without confusing them with actual resource availability or measured speed.
- Construct cache organizations at equal data capacity and independently derive block, offset, set and tag fields.
- Predict spatial and temporal locality; execute and reconcile direct-mapped, two-way and fully associative simulations; explain compulsory, conflict and capacity misses using the stipulated reference.
- Calculate hits, misses, rates, fill traffic and hypothetical AMAT, distinguishing arithmetic, predictions and observed model transitions.
- Interpret record alignment, dirty evictions, write allocation, coherence versus consistency, NUMA locality and the limits of ECC protection.
- Present a reproducible report with assumptions, evidence provenance, discrepancies, limitations, engineering trade-offs and a scoped recommendation.

This project prepares you for later profiling, systems engineering, data layout optimization, ML workload analysis and infrastructure reliability work. It does not establish production readiness or estimate savings for an actual AI application.

## 2. Navigation and prerequisite gate

### 2.1 Directory responsibilities

```text
05-Memory-Architecture-and-Hierarchy/
└── Projects/
    ├── README.md
    ├── project-acceptance-criteria.md
    └── 01-map-memory-hierarchy-and-predict-locality.md
```

The ordering above is the intended reading sequence, not a change to the original tree. These three entries support one project. Suggested learner report filenames in Section 8 belong only in a private evidence workspace, not in this curriculum tree.

| Order | File | Role |
|---:|---|---|
| 1 | [Module README](../README.md) | Check scope, prerequisites and progression. |
| 2 | [Learning notes](../learning-notes.md) | Reuse formula sheets, trace schemas and competency/evidence records. |
| 3 | [Laboratory orientation](../Labs/README.md) | Review admitted tools, inventory and operational routes. |
| 4 | [Guided lab G](../Labs/01-map-memory-hierarchy-and-predict-locality-guided-lab.md) | Verify required guided evidence is complete. |
| 5 | [Independent lab I](../Labs/02-independent-practice-and-evidence.md) | Verify fresh independent D/A/F execution and reconciliation are complete. |
| 6 | [Formative practice](../practice-questions.md) | Identify gaps across all thirteen lessons and correct missed concepts. |
| 7 | `Projects/README.md` (this file) | Establish scope, route, work packages and evidence plan. |
| 8 | [Project acceptance criteria](project-acceptance-criteria.md) | Review P01–P12, scoring and both vetoes before implementing. |
| 9 | [Project brief](01-map-memory-hierarchy-and-predict-locality.md) | Complete the four work packages, preserving independent evidence. |
| 10 | [Module review and mastery check](../module-review-and-mastery-check.md) | Attempt fresh assessment only after project acceptance and other entry gates. |

### 2.2 Admission diagnostic

Complete the theory lessons and both labs before starting. A guided score of 1 is evidence of guided progress, not independent mastery. Correct formative mistakes before project submission; use the formative practice remediation process and retain original and fresh records. Admission requires safety and evidence integrity to pass. If one prerequisite is missing, identify the exact lesson or lab and complete the missing work instead of treating the report as a shortcut.

Without notes, explain each of the following. Compare your answer with the relevant lesson only after writing it. The diagnostic is a readiness check, not a new graded exam or numerical threshold.

| Readiness prompt | Where to revise |
|---|---|
| How does an abstract byte address identify data, and how does it differ from installed RAM? | [01 — Addressability](../01-memory-addresses-address-space-and-addressability.md) |
| Draw a register/cache/DRAM/SSD hierarchy and explain the persistence boundary. | [02 — Hierarchy](../02-registers-cache-ram-and-secondary-storage-hierarchy.md), [03 — Volatility](../03-volatile-versus-nonvolatile-memory.md) |
| Why does conventional DRAM need refresh while ordinary SRAM does not? | [04 — SRAM and DRAM](../04-sram-dram-and-memory-refresh.md) |
| How do MT/s and payload widths determine a theoretical peak? | [05 — Capacity and bandwidth](../05-ram-capacity-memory-channels-and-bandwidth.md) |
| Distinguish nearby-byte reuse from a guaranteed hit; state the correct denominator for a local hit rate. | [06 — Locality](../06-cache-lines-and-spatial-temporal-locality.md), [07 — Cache rates](../07-l1-l2-l3-cache-and-cache-hits-misses.md) |
| How do you select a set, check valid tags and choose an exact LRU victim? | [08 — Mapping](../08-cache-mapping-associativity-and-eviction-intuition.md) |
| Explain dirty data, write allocation, coherence and consistency. | [09 — Writes and coherence](../09-write-through-write-back-and-cache-coherence-intuition.md) |
| What is additional miss penalty, and how does AMAT differ from throughput? | [10 — Latency and bandwidth](../10-memory-latency-versus-bandwidth.md) |
| Explain field alignment, internal/tail padding and line crossing. | [11 — Layout](../11-alignment-padding-and-contiguous-memory.md) |
| Explain local/remote NUMA and what a controller does. | [12 — NUMA](../12-memory-controllers-and-numa-awareness.md) |
| What does SECDED guarantee, and why does on-die ECC not establish system-level ECC? | [13 — ECC](../13-ecc-memory-and-memory-reliability.md) |

Record the evidence location for guided G, independent I and the formative correction register. Use learning-notes Sections 11–12 for status, Section 6.1 for trace sheets, Section 7 for architecture worksheets and Section 9 for discrepancies. Do not mark a gate passed simply because a file was delivered or a question was read.

## 3. Environment, authorization and safety

### 3.1 Choose two independent routes

Choose one inventory route and one execution route. Neither selection changes the mathematical requirements or acceptance threshold.

| Area | Option | Conditions |
|---|---|---|
| Inventory | Authorized read-only inventory | Ordinary account; previous lab inventory may be reused with its original date, scope and limitations. Recollect only permitted fields when necessary. |
| Inventory | Supplied synthetic S2 | Fully valid when real inspection is unavailable, restricted or unnecessary; label as synthetic throughout. |
| Operational trace | Browser educational simulator | Use only an exact model-compatible, permitted simulator; preflight settings, reset and logging. |
| Operational trace | Paper cards or local editable state grid | Fully valid; independently move tokens/modify state at every step and log transitions as they occur. |
| Auxiliary write model W | Paper ledger | Required even if the read runs use a graphical tool. |
| Report | Paper notebook, plain text, Markdown or equivalent local table | No compulsory spreadsheet, coding, cloud upload or account. |

Minimum materials: a few sheets of paper, four reusable cards or an equivalent grid, pen, arithmetic calculator and a private evidence record. A text editor or spreadsheet is convenient but optional. A browser, network access and JavaScript are relevant only for the optional graphical route. Exact graphical-client minimum browser versions and selector availability must be checked by preflight, not assumed.

### 3.2 Non-negotiable safety boundary

Use the safe inventory procedures in the guided lab, not new system commands obtained from random websites. The purpose is to identify existing specifications, not to tune the workstation. Use read-only screens or documented ordinary-account queries; if a field is hidden, record `unknown` or use S2. Do not interpret a permission error as a challenge to bypass access controls.

Prohibited: arbitrary physical or other-process memory access; privileged changes to bypass restrictions; large allocations, exhaustion tests, stress testing or intrusive benchmarks; memory-module installation/removal; BIOS/UEFI, firmware, voltage, frequency or timing changes; kernel or NUMA-policy changes; ECC disabling or physical fault injection; access to employer/customer information without authorization; and disclosure of private identifiers or logs. No paid compute, purchased hardware or live production traffic is needed.

The read model contains only 512 synthetic bytes and four line entries. Each project read run consists of 16 single-byte requests. The write case uses a separate five-operation paper ledger. Work in short manageable sessions and restart from a known cold state if interrupted; do not increase workload size to obtain a measurement. If a tool requests elevation, an installation you cannot authorize, personal data or a payment, stop and use the paper route. If the environment becomes unstable, stop, close only your learning tool if safe, preserve a non-sensitive issue summary, and seek authorized support rather than experimenting further. Suspected real memory errors belong to the authorized incident process, not a classroom fault-injection experiment.

### 3.3 Blank admission record

| Item | Learner record |
|---|---|
| Date, private project ID, environment scope | ___ |
| Theory, guided G and independent I evidence | ___ |
| Formative gaps and correction status | ___ |
| Inventory route, source/date or S2 | ___ |
| Operational route, tool/version or paper method | ___ |
| Authorization and data-redaction boundaries | ___ |
| Safety gate | Not assessed |
| Evidence-integrity gate | Not assessed |
| Rubric read before implementation | Not assessed |

Do not fill the last three entries as passed without supporting evidence. Retain original dates on reused inventory; a report date is not a new observation date.

## 4. Project scope and baseline

### 4.1 Charter and source plan

Write a one-paragraph charter in your own words. It must identify the engineering question, chosen inventory source, comparison using the P1/P2 traces and D/A/F, acceptance criteria, and exclusions. A charter limits what can be claimed before any result is known. It also tells a reviewer what was controlled and what was not.

Use this blank scaffold if needed: “I will investigate ___ using ___ (source/date/scope). I will compare ___ under the fixed model ___ while keeping ___ constant. I will assess ___ through ___ and the P01–P12 rubric. I exclude ___; unknown fields remain ___.” Replace each placeholder with your actual plan. Do not use a guided result as an independent result.

### 4.2 Supplied synthetic specification S2

S2 is not a commercial product and is not a hardware observation. The following inputs are stipulated by the project; calculate derived quantities independently in the project brief. If you choose authorized inventory, use its qualified fields for the real baseline and still use the supplied S2 assumptions for the required synthetic NUMA exercise.

| Field | S2 supplied assumption |
|---|---|
| CPU topology | Two NUMA nodes; each with 4 cores, private L1I/L1D 32 KiB each and private L2 512 KiB per core; 16 MiB L3 shared by cores of each node |
| RAM | 32 GiB per node; each node has two active 64-bit aggregate DDR5-5600 paths (four 32-bit subchannels), independent controllers by assumption |
| Cache-line size | 64 B all CPU caches in this hypothetical system |
| Storage | 1 TB decimal SSD, persistent, OS-mediated access |
| ECC | host-visible SECDED capability assumed for protected codewords; current error counts unknown; no additional guarantees |
| OS-visible memory / clock / actual throughput | not supplied |

Your architecture map should depict each node separately. Draw per-core registers and private L1I/L1D/L2, node-shared L3, local controller and memory, and the inter-node fabric. Represent persistent storage as an OS/I/O-mediated resource, not the next automatic cache level. Annotate scope, capacities and unspecified properties. Do not combine separate caches into a single usable cache merely because their capacities can be summed. Similarly, the ideal sum of independent controller peaks is conditional on sufficient balanced traffic and no smaller shared bottleneck.

```text
Node 0                                     Node 1
cores / private caches                     cores / private caches
        |                                          |
node-shared L3                             node-shared L3
        |                                          |
local fabric endpoint <--- interconnect ---> local fabric endpoint
        |                                          |
controller -> local RAM 0                  controller -> local RAM 1

OS / I/O-mediated storage access -> persistent SSD (not another cache level)
```

This is a conceptual scaffold to redraw and annotate, not a completed architecture submission. The two node IDs do not specify physical socket count. Local/remote refers to the requester and target, and these paths concern requests that reach main memory. The 64 B physical-system line assumption of S2 is deliberately separate from the 4 B lines of M. The 24-bit abstract addressability exercise in the brief is also independent of the installed memory of S2. Do not infer a physical address width from that exercise.

For the baseline comparison use S0 from the guided lab or authorized actual inventory. Preserve differing dates, sources and scope; compare like quantities only. If the real system's configured memory transfer rate or active width is unknown, its peak is unknown, even if installed capacity is known. You may calculate a clearly conditional hypothetical peak separately. An OS-visible single NUMA node or an absent ECC field is not proof of physical uniformity or lack of ECC.

## 5. Controlled cache investigation

### 5.1 Canonical model M

| Property | Required setting |
|---|---|
| Address space | Unsigned 9-bit byte addresses, decimal 0–511, backing memory 512 B |
| Data capacity | 16 B; excludes tags, validity and replacement metadata |
| Line size and request width | 4 B lines, one byte per read |
| Initial state | All entries invalid and counters zero at the start of every run |
| Replacement | Exact LRU within the selected set; hits update recency; use invalid entry before evicting a valid block |
| Excluded behavior | Writes, prefetch, coherence, other requesters, instruction fetches, background traffic and timing in M |

| Organization | Sets S | Ways W | Tag bits | Index bits | Offset bits |
|---|---:|---:|---:|---:|---:|
| D — direct mapped | 4 | 1 | 5 | 2 | 2 |
| A — two-way set associative | 2 | 2 | 6 | 1 | 2 |
| F — fully associative | 1 | 4 | 7 | 0 | 2 |

```text
D: set 0 [ ]   set 1 [ ]   set 2 [ ]   set 3 [ ]
A: set 0 [ ][ ]            set 1 [ ][ ]
F: set 0 [ ][ ][ ][ ]

D: [ tag 8:4 ][ index 3:2 ][ offset 1:0 ]
A: [ tag 8:3 ][ index 2   ][ offset 1:0 ]
F: [ tag 8:2 ]             [ offset 1:0 ]
```

All three organizations have four data lines, because `C = S × W × L = 16 B`. An empty token represents an invalid entry, not a resident block numbered zero. Fully associative F has one set and zero index bits. Within each set list valid block IDs in MRU→LRU order, most recently used first; the list positions are not physical way numbers. The tag identifies a block within its selected set.

### 5.2 Fixed project inputs and run matrix

Use the exact ordered input sequences below. They are neither fixture G nor I. Do not replace or reorder them for the assessed comparison. Record hypotheses before reading any reference counts. P1 is sequential and P2 contains repeated, separated addresses; investigate how block reuse, restricted placement and capacity pressure affect each configuration rather than claiming that one cache is always faster.

| Fixture | Decimal single-byte read sequence |
|---|---|
| P1 sequential | `0,1,2,3,4,5,6,7,8,9,10,11,12,13,14,15` |
| P2 mixed/conflict | `0,16,32,0,16,32,4,20,4,20,0,32,48,64,0,32` |

| Run ID | Fixture | Organization | Prediction | Independent operation |
|---|---|---|---|---|
| P1-D | P1 | D | Not assessed | Not assessed |
| P1-A | P1 | A | Not assessed | Not assessed |
| P1-F | P1 | F | Not assessed | Not assessed |
| P2-D | P2 | D | Not assessed | Not assessed |
| P2-A | P2 | A | Not assessed | Not assessed |
| P2-F | P2 | F | Not assessed | Not assessed |

The six required runs yield 96 prediction rows and 96 separately executed operational rows (2 fixtures × 3 configurations × 16 requests). Every row must be compared; matching final counters alone is not sufficient. Optional verification runs or fresh retests are in addition to these six, not substitutes.

### 5.3 Formula register for independent calculations

Use the workbook and lessons for derivations. These formulas specify the quantities you need, not the project answers.

| Quantity | Calculation and interpretation |
|---|---|
| Address space | `2^n` bytes for n-bit unsigned byte addressing; maximum address `2^n − 1`. |
| Block and offset | `b = floor(a/L)`, `o = a mod L`. |
| Set and tag | `i = b mod S`, `t = floor(b/S)`. |
| Independent reconstruction | `a = (t × S + i) × L + o`. |
| Equal-path peak | `r × 10^6 × (w/8) × c` B/s, with r effective MT/s, w payload bits per path, c independent equal paths. Divide by 10^9 for GB/s. |
| Rates | `H/N` and `M/N`, N = H + M; multiply by 100 for percentage. Zero N gives undefined rates. |
| Read-fill payload | `M × L` bytes in this model (one full fill per miss). |
| Hypothetical AMAT | `h + (M/N) × p`, h = 2 ns, p = 40 ns additional miss penalty, not total miss duration. |
| Alignment | `a mod k = 0`; round up using `a + (k − a mod k) mod k`. |
| Inclusive final accessed byte | `a + width − 1`; compute first and last line IDs by division. |
| NUMA mean | `(1 − f) × local_latency + f × remote_latency` with f a request fraction and fixed stipulated endpoints. |

Use decimal GB/s for bandwidth and explicitly convert binary capacities (GiB, MiB, KiB) to bytes where needed. An effective rate in MT/s already accounts for DDR; do not double it again. Count each DDR5 payload path once, whether as 64-bit aggregate or two 32-bit subchannels. The single-level timing formula is a separate hypothetical calculation, not a simulator measurement.

## 6. Execution workflow

### 6.1 Four work packages

| Package | Required activity | Why it matters |
|---|---|---|
| 1 — Scope and baseline | Charter, inventory/S2, annotated hierarchy, S0/actual comparison, 24-bit address-range and peak calculations | Establish provenance and prevent invalid comparisons. |
| 2 — Hypotheses and controlled trace comparison | Predict, independently execute and reconcile all six P1/P2 runs; calculate rates, traffic, miss categories and AMAT; explain trade-offs | Isolate placement effects with equal data capacity and fixed inputs. |
| 3 — Auxiliary analysis | Record layout/reordering and line crossing; separate W write-policy ledger; S2 NUMA mean and ECC sample-event interpretation | Connect the read-only model to broader architectural constraints. |
| 4 — Report and verification | Seven evidence artifacts or equivalent, sources/assumptions, reproduction procedure, limitations, recommendation, independent fresh reproduction | Make results inspectable and defensible. |

The detailed inputs for layout, W, NUMA and reliability are in the project brief. This orientation does not substitute for those requirements or disclose their answer keys. Use the exact brief inputs, not invented variants, for the assessed work.

### 6.2 Ordered operating procedure

```text
Read acceptance criteria -> admit routes and write charter
             -> collect baseline and draw architecture
             -> lock M settings and original fixtures
             -> write hypotheses and six prediction ledgers
             -> hide predictions and run six cold operational models
             -> compare rows, diagnose and retest if necessary
             -> calculate metrics, complete auxiliary cases
             -> compile report, check provenance and reproduce fresh input
             -> evaluate P01-P12 and both vetoes
             -> accepted project -> fresh module review
```

1. Record hypotheses with a predicted direction and mechanism. For example, explain what would happen if adjacent requests used one resident line, and what would happen if multiple blocks competed for a full eligible set. Do not assume monotonic improvement with associativity. Commit the hypotheses before execution, even if uncertain.
2. For each fixture/configuration calculate mapping fields, selected set before, hit or miss, victim (if any) and all sets after in MRU→LRU order. Check reconstruction and retain your original prediction. Do not classify a miss as conflict solely because a set was full: use the stipulated equal-capacity F reference after completing the trace.
3. Hide predictions. Select a cold configuration and execute the exact fixture with either approved route below. Make a new record of live state transitions. Repeat for every configuration and both fixtures. Do not carry over resident blocks or counters when changing configuration.
4. Compare every operational row to prediction. If they disagree, preserve both and find the first divergence. Do not change a predicted ledger in place to manufacture agreement. Resolve configuration and reasoning issues, then start a new cold run; note the corrected record and original failure.
5. After independent prediction and execution, compare to the reference key. A reviewer can hold the key and give only the first failing row. Keep reference-model output distinct from simulator observation. If you have seen the key before doing the work, disclose it and demonstrate independent reasoning on a fresh variation; do not claim a copied answer as independent.
6. Complete metrics for all six runs. For first references to blocks, classify misses as compulsory. Under the module convention, classify a repeated target miss as capacity if equal-capacity F also misses on that request, and otherwise conflict. Use block history, not byte-address history. Verify H + M = N, sum of miss classes = M and fill bytes = 4 × M. Report percentage-point differences separately from relative percentages; a relative increase from a zero baseline is undefined.
7. Complete the four auxiliary analyses from the brief. W has different rules from M and separate backing data; no writes belong in P1/P2. Layout is an invented ABI, not universal language behavior. NUMA latencies are stipulated, not measured; synthetic ECC events are not actual error logs.
8. Write the report, include source scope and uncertainty, and provide reproduction steps that another learner or reviewer could use. Give a limited recommendation from the model, identify at least one alternative access-layout/order/working-set design and explain what evidence a future controlled real benchmark would require. Defer the benchmark itself to module 17; do not run it here.

### 6.3 Optional browser route

Follow the [laboratory tool preflight](../Labs/README.md) and the exact [University of Michigan byte-addressed cache simulator](https://vhosts.eecs.umich.edu/370simulators/cache/simulator.html). This is the documented 512 B, nine-bit version with block size in bytes. Do not use the similarly named 64-word version, which has a different address unit and width. No real hardware addresses or private data should be entered.

Read the help, select 4 B block size and the specified sets/blocks per set, verify data capacity and exact LRU behavior, then reset. Enter each address as a separate `ld decimal_address` instruction (replace the placeholder by the supplied integer). Use Verify and step one instruction at a time; record counters and states at each step, converting displayed radix if necessary. If the tool does not expose required settings, reset or recency evidence, document the limitation and execute the paper route. Do not quietly substitute a different model. The public page describes the controls; exact browser options and interactive runtime are not guaranteed by this README.

### 6.4 Paper-card route (fully accepted)

Draw the selected number of sets, each with W slots, and create four tokens or editable cells. Begin with all invalid. For each read, compute block and set from the original address, search only that set for a matching valid block, and move the matching token to MRU on a hit. On a miss, add the block if an invalid slot exists; otherwise remove the LRU block, record its ID and insert the new block at MRU. Record the actual state immediately, including the unaffected sets. Reset all tokens and counters before every new run. A paper run does not mean copying a theoretical state table; the observed educational state transitions must arise from independently operating the cards or grid. Mark this evidence as `simulator observation — paper route`, not hardware observation or timing measurement.

## 7. Verification, evidence integrity and troubleshooting

### 7.1 Preserve evidence classes and provenance

| Evidence class | Meaning and example |
|---|---|
| Synthetic input | S2 specification, project fixture and stipulated timing constants. |
| Predicted | Your pre-run address and hit/miss/state calculations. |
| Reference-model output | Supplied expected table or separately computed mathematical check. |
| Simulator observation | Actually executed browser or independently operated paper state transitions. |
| Hardware observation | Authorized dated read-only inventory, limited to what the system reports. |
| Vendor-reported | Exact documented platform specification with product/version scope. |
| Measured | A defined measurement of a real quantity; no real performance benchmark is required or permitted here. |
| Unknown | Insufficient evidence, inaccessible fields or unsupported inference. |

A number may be correct in a synthetic model and still be false as a hardware observation. For instance, a stipulated cache-line size does not establish the line size on your own machine. A zero reported error count does not establish that no errors occurred. Never convert missing information to zero or claim a manufacturer's supported maximum is the actual configured speed.

### 7.2 Row verification and first-divergence procedure

For every row verify that the address reconstructs, offset is within the line, selected set index is legal, all resident blocks map to their recorded set, no set has more than W residents, and a victim is present only for a valid eviction. A hit changes recency in A/F without adding a fill; a miss using an invalid entry does not evict. At a valid full-set miss check that the victim really was least recently used. Compare all sets after the row, not just the selected set; two erroneous transitions may coincidentally lead to the same final hit count.

| Symptom | Investigate first | Safe corrective action |
|---|---|---|
| Incorrect address split | Byte vs word units; radix; L or S mismatch | Recompute quotient/remainder and reconstruct address. |
| Unexpected initial hit | Warm state, stale counters, block zero mistaken for invalid | Reset and confirm invalid entries/counters. |
| Incorrect victim | Hit recency not updated; FIFO used; physical slot mistaken for recency rank | Reconstruct pre-state order and replay from cold. |
| Different browser counters | Selector values, reset, request syntax, unsupported display | Preserve discrepancy; switch to exact paper model if unresolved. |
| Incorrect traffic/AMAT | Miss count, fill width or total versus extra miss time | Recompute from row counts with declared timing constants. |
| Missing topology/ECC field | Unsupported or restricted inventory, virtualization | Mark unknown or use clearly synthetic S2; no escalation. |
| Report claims a speedup | Model metric confused with measurement | Rewrite claim and describe future benchmark requirements. |

Blank discrepancy record:

| Run/row | Original prediction | Observation | Cause and correction | Cold retest ID/date | Retest result/evidence |
|---|---|---|---|---|---|
| ___ | ___ | ___ | ___ | ___ | ___ |

If no discrepancies occur, explicitly record “none found in row-by-row comparison” only after actually comparing all rows. If a material discrepancy remains, the relevant rubric criterion is not independently satisfied; keep the gate pending. Do not erase failed rows. Follow learning-notes Section 9 for a corrective retest with fresh input.

## 8. Deliverables and report conventions

The following seven names are suggested evidence conventions from the roadmap, not new curriculum entries. Use separate private working documents, notebook pages or equivalent tables if easier. You do not need to create files with these names in the project tree. Each artifact should have a date, identifier, relevant assumptions and links or private page references to its supporting evidence.

| Suggested learner artifact | Required content | Related rubric |
|---|---|---|
| `scope-and-inventory.md` | Charter, route, source/date, actual or S2 fields, unknowns, authorization, baseline comparison | P01–P03 |
| `memory-hierarchy-map.md` | Annotated diagram, private/shared/node scope, memory and persistence boundary | P02–P03 |
| `predicted-traces.csv` | Original 96 predicted rows, D/A/F mappings, states, victims, hypotheses and timestamps | P04–P06 |
| `observed-model-traces.csv` | Independent 96 operational rows, cold resets, route, recency and comparison references | P07 |
| `calculation-and-comparison.md` | Address/bandwidth calculations, six metric sets, locality/miss categories, hypothetical AMAT and trade-offs | P03, P08 |
| `layout-write-numa-ecc.md` | Four auxiliary cases and their assumptions, ledgers, architectural diagrams and reliability interpretation | P09–P11 |
| `verification-and-limitations.md` | Reproduction steps, source/evidence register, discrepancies, fresh retest, recommendation, limitations and reviewer record | P07, P12 |

The report should have a concise question and result summary, methods, evidence and interpretation, limitations and recommendation. Do not report a numerical real-world improvement or financial savings on the basis of modeled hit rates. A good summary states the fixture and configuration, names the metric and its denominator, and points to the supporting rows. It also identifies what is not established, for example real hit latency, prefetch behavior, memory-controller contention or software scheduling.

### 8.1 Run record template (one per run, separate copies)

```text
Fixture / configuration:
Original ordered input and radix:
Model M version / source:
Address width, backing size, C, L, S, W, policy:
Cold reset / initial state:
Prediction date/time and evidence reference:
Operational route / tool version or paper method:
Operational date/time and evidence reference:
Excluded traffic and timing:
Discrepancy and retest references:
```

| Step | Address | Block | Offset | Set | Tag | Set before | H/M | Victim | All sets after (MRU→LRU) |
|---:|---|---|---|---|---|---|---|---|---|
| 1 | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ |
| … | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ |
| 16 | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ |

Use 16 rows for each fixture/config and separate predicted/observed records. When reconciling, the original roadmap suggests the following minimum combined CSV fields; also preserve complete pre-state and all-set post-state in your underlying ledgers:

```text
fixture,config,step,address_decimal,block,offset,set,tag,predicted_hit,observed_hit,evicted_block,affected_set_mru_to_lru,evidence_class
```

CSV means comma-separated values. Quote a list containing commas (for example `"[7, 3]"`), or use Markdown tables with one column per field. The example is only a formatting illustration, not a fixture result. Never create an evidence path or log that does not exist. A reviewer should be able to locate the original row without guessing which run it belongs to.

### 8.2 Source and reproduction record

| Claim/field | Evidence class | Exact source link or private reference | Date/version | Scope and limitations |
|---|---|---|---|---|
| ___ | ___ | ___ | ___ | ___ |

Record exact links and access dates for sources used. Reuse the authorized documentation references in the lab and workbook. Do not claim a source was consulted if you did not consult it. Screenshots or paper photographs are optional; never publish serial numbers, device IDs, machine names, personal information, internal identifiers or confidential system records. Redact before sharing, retain appropriate private records only with authorization, and use S2 when disclosure is restricted.

A reproducibility procedure must let someone else choose the exact configuration, reset, enter the exact trace, record each result, compare and calculate. Record both prediction and actual execution route, version or paper method, date and outcomes. A reviewer should be able to rerun P1/P2, check two randomly chosen address splits, one victim choice, an AMAT calculation and final counts. The learner must independently reproduce one requested fresh row or short trace without notes. Use a new unseen input with stated starting state; do not call a repeat of a memorized key fresh. Keep the fresh reproduction separate from the six prescribed runs.

## 9. Acceptance and progression

Read the dedicated [acceptance criteria](project-acceptance-criteria.md) before implementation. The following overview is a navigation aid, not a substitute for the detailed rubric.

| ID | Criterion | Evidence focus |
|---|---|---|
| P01 | Scope, admission and provenance | Authorized inventory or S2, exact configuration and source labels |
| P02 | Hierarchy map | Levels, roles, sharing, controller, persistence boundary |
| P03 | Address and bandwidth math | Correct 24-bit range and qualified capacity/peak calculations |
| P04 | Model contract | Exact M, cold start, equal capacity and LRU |
| P05 | P1 prediction | 16 rows × 3 configurations |
| P06 | P2 prediction | 16 rows × 3 configurations, victims and recency |
| P07 | Independent run and reconciliation | Six actual runs, complete row comparison and correction |
| P08 | Metrics and locality | Six metric sets, miss categories and fair interpretation |
| P09 | Write/coherence | W ledger, dirty eviction, allocation and ordering/persistence distinctions |
| P10 | Layout | Offsets, stride, padding, crossings and compatibility |
| P11 | NUMA and ECC | Topology, weighted math, protection limitations and incident interpretation |
| P12 | Report and reproducibility | Provenance, limitations, fresh reproduction and scoped recommendation |

The scale is 0 = missing/incorrect, 1 = partial or guided, 2 = independently correct, explained and reproducible. The project requires **all twelve criteria at 2 (24/24), plus both vetoes passed**. Any score below 2 blocks acceptance. Scores cannot offset one another or override a veto. Unassessed criteria stay unassessed until evidence exists; no learner scores are supplied in this guide.

- Safety veto fails for unauthorized access, privilege escalation to bypass restrictions, hardware/firmware modifications, intrusive benchmarks, physical fault injection or privacy exposure. Stop, remediate and retest safely.
- Evidence-integrity veto fails for synthetic/predicted values mislabeled as observations, fabricated screenshots/logs, copying the key as independent work or concealing material discrepancies. Correct attribution and repeat on fresh input.

If a criterion fails, record date, reviewer (self or mentor), original score/evidence, issue, action, fresh retest, new evidence and approval status. Preserve the earlier record. Missing graphical access is not a veto if a genuine paper run meets requirements. Unknown hardware properties may remain unknown with proper provenance; do not invent values to make the report appear complete.

The project is a foundational educational artifact. Project acceptance is not final module mastery: the later fresh knowledge test and practical T have their own gates. Complete the formative corrections before submission and record the project acceptance in learning-notes Sections 11–12. Only after the applicable entry gates have passed should you attempt the final review. Do not use P1/P2 as the fresh practical fixture.

## 10. Project readiness and submission checklist

Before implementing:

- [ ] Theory lessons and guided G / independent I evidence reviewed; formative gaps recorded for remediation before submission.
- [ ] Dedicated rubric read; safety and evidence integrity passed for the planned environment.
- [ ] Inventory and operational routes chosen; authorized scope, source dates and limitations recorded.
- [ ] Project brief available and read without consulting reference answers.
- [ ] Blank prediction, operation, source and discrepancy ledgers prepared; original fixtures and model M locked.

Before requesting acceptance:

- [ ] Charter, hierarchy diagram, baseline comparison, address and bandwidth math complete.
- [ ] All six prediction and all six independently executed operational records complete, with every row reconciled.
- [ ] Metrics, miss categories, hypothetical AMAT and four auxiliary cases complete.
- [ ] Source and evidence classes correct; privacy preserved; limitations and scoped recommendation documented.
- [ ] All formative gaps resolved independently; fresh reproduction recorded; original failures and retests retained.
- [ ] Reviewer evaluates every criterion at score 2 and both vetoes separately before marking accepted.

All boxes begin unchecked. This file is guidance, not evidence that any learner has completed the project.

## 11. Next scheduled file

`project-acceptance-criteria.md` — read the detailed scoring rubric before beginning the independent project implementation. The subsequent scheduled file is `01-map-memory-hierarchy-and-predict-locality.md`. Do not advance to the next file development without explicit instruction. The project report and evidence records are learner outputs, not additional curriculum files.
