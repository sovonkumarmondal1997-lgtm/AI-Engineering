# Project acceptance criteria — Memory hierarchy map and comparative locality investigation

**Module:** `05-Memory-Architecture-and-Hierarchy/`  
**Category:** `C02-Computer Hardware and Processor Architecture/`  
**Version:** 1.0 — instructional baseline  
**Purpose:** Evidence-based assessment, independent competency scoring, acceptance, correction and fresh reproduction.

Read this rubric before beginning the assessed project. It explains what a learner must demonstrate, what a reviewer must inspect and when acceptance may be recorded. This is a foundational learning artifact, not production qualification, customer evidence or an application benchmark. The rubric does not contain the P1/P2 expected state tables or the numerical answer key for the auxiliary cases. Use the project brief's reference section only after independent prediction and operation, or have a reviewer hold the key.

## 1. Scope, dependencies and review responsibilities

| Resource | Role in assessment |
|---|---|
| [Project orientation](README.md) | Admission, routes, model, run matrix, report conventions |
| [Project implementation brief](01-map-memory-hierarchy-and-predict-locality.md) | Required inputs, four work packages and separate verification key (scheduled next) |
| [Laboratory orientation](../Labs/README.md) | Safety, tool compatibility and evidence contract |
| [Guided laboratory](../Labs/01-map-memory-hierarchy-and-predict-locality-guided-lab.md) | G evidence and guided readiness |
| [Independent laboratory](../Labs/02-independent-practice-and-evidence.md) | I evidence and independent execution readiness |
| [Formative assessment](../practice-questions.md) | All 39 questions resolved, missed concepts freshly retested before project submission |
| [Learning notes](../learning-notes.md) | Section 9 corrective records, Section 10 source register, Sections 11–12 progress and gate records |
| [Final module review](../module-review-and-mastery-check.md) | Separate knowledge and fresh practical gate after project acceptance (scheduled) |

Before starting, confirm the theory lessons and both laboratories have been studied and the guided/independent laboratory completion evidence is available. Confirm an authorized read-only inventory or synthetic S2 route and a compatible browser or independently executed paper-card simulation route. Resolve formative errors before submitting. If the implementation brief is not yet available, wait for that scheduled curriculum file instead of replacing its inputs with guessed examples.

The **learner** creates original predictions, runs the operational model independently, preserves records and explains results. The **reviewer** (self or mentor) verifies trace correctness, assumptions, provenance, reproduction and scoring. Self-review is allowed; identify it as self-review rather than claiming independent third-party approval. A mentor can withhold the answer key and select fresh tasks. In self-review, choose a new input before attempting it, record the attempt without notes, then compute a separate check; do not call an already rehearsed solution unseen.

The assessment is about correct reasoning supported by evidence, not presentation polish, code complexity or expensive tools. A hand-drawn diagram and paper ledger are valid if legible, complete, reproducible and honestly labeled. Neither a particular operating system nor a physical NUMA workstation, ECC-enabled machine, graphical simulator or programming language is a prerequisite. No new assessment threshold is introduced here.

## 2. Acceptance decision and scoring contract

The twelve criteria below retain the original identifiers and names. Score each criterion as a whole using its required evidence. The detailed guidance in Section 4 operationalizes the original requirements; it does not add extra weighted subcriteria. Use these four record states consistently:

| State | Interpretation |
|---|---|
| Not assessed | No evaluation yet; leave the score unset. Not equivalent to zero. |
| 0 | Required evidence missing on an assessed submission, or incorrect result/reasoning that does not demonstrate the competency. |
| 1 | Partial achievement or work completed with guidance; some relevant evidence exists, but independent correct and reproducible explanation is not established. |
| 2 | All required evidence for that criterion is independently correct, explained and reproducible. |

An attractive report with a wrong trace is not sufficient. A correct final count without supporting states is not sufficient. A guided correction can build understanding, but does not by itself establish score 2. Scores do not measure hours studied or percentage of checklist boxes checked. A score of 2 is not appropriate until all material errors for that criterion are corrected and independently retested on fresh input. Preserve the original submission and scores as history.

**Acceptance rule (noncompensatory):** all twelve assessed scores must be 2, giving 24/24, and the safety and evidence-integrity vetoes must each pass. The independent reproduction required by P12 must be demonstrated, not presumed. No average, bonus, rounding or extra credit can compensate for an unsatisfied criterion. A pending veto is not a pass. Earlier admission prerequisites still apply. Do not compute a final score as though unassessed items were zero.

```text
Admission and required evidence available?
    no / pending --> remain pending; resolve admission or evidence
    yes
     |
Safety veto passed AND evidence-integrity veto passed?
    no / pending --> not accepted; stop unsafe work and remediate
    yes
     |
All P01–P12 independently at score 2?
    no / pending --> not accepted; targeted fresh retest
    yes
     |
Project accepted (24/24; both vetoes pass)
     |
Record in learning notes; proceed to separate module review when ready
```

The following are hypothetical **decision examples**, not learner results. Assume admission is satisfied and P12 reproduction is included in its score where all rows are 2.

| Scores | Safety | Evidence integrity | Decision |
|---|---|---|---|
| All twelve 2, total 24 | Pass | Pass | Accepted |
| Eleven 2, one 1, total 23 | Pass | Pass | Not accepted; retest failed criterion |
| Eleven 2, one 0, total 22 | Pass | Pass | Not accepted; resolve missing/incorrect evidence |
| All twelve 2, total 24 | Fail | Pass | Not accepted; safety veto |
| All twelve 2, total 24 | Pass | Fail | Not accepted; evidence-integrity veto |
| All twelve 2, total 24 | Pass | Not assessed | Not accepted; review pending |
| One criterion not assessed | Pass | Pass | Not accepted; incomplete assessment |

## 3. Original project acceptance rubric

The score-2 evidence column below is the original roadmap rubric. Review the detailed interpretation of each row before making a scoring decision.

| ID | Criterion | Score 2 evidence |
|---|---|---|
| P01 | Scope, admission and provenance | authorized read-only or S2 synthetic route; configuration and source labels; no unsupported specs |
| P02 | Hierarchy map | correct levels/roles, controller and persistence boundary, topology/capacity scope |
| P03 | Address and bandwidth math | correct 24-bit range, S2 or clearly qualified capacity and peak, transfer units and DDR count |
| P04 | Model contract | exact M config for D/A/F, cold start, LRU, single-byte reads and scope |
| P05 | P1 prediction | all 16 rows × three configs correct including mapping and state |
| P06 | P2 prediction | all 16 rows × three configs correct including victims and recency |
| P07 | Independent run and reconciliation | all six actual paper/browser runs with complete logs, compare every row, explain discrepancies |
| P08 | Metrics and locality | six correct H/M/rates/fills/AMAT; correct cold/conflict/capacity reasoning, fair comparisons |
| P09 | Write/coherence | correct write ledger, dirty eviction, allocation, coherence versus consistency and persistence |
| P10 | Layout | correct offsets/stride/padding/cross-line and compatibility limitations |
| P11 | NUMA and ECC | correct topology/weighted math/protection limits, evidence-aware incident interpretation |
| P12 | Report and reproducibility | source/evidence register, limitations, fresh reproduction and clear recommendation scoped to model |

## 4. Criterion-by-criterion review guide

Use the named learner artifacts in the project orientation or equivalent private notebook pages/tables. The filenames are conventions for evidence, not additional curriculum entries. All review prompts below are checks to establish the original score-2 evidence; they are not a second scoring scheme. For an assessed attempt with absent or fundamentally incorrect evidence use 0; for guided/partial evidence use 1; for independently correct, explained and reproducible completion use 2. Do not award 2 solely on the basis of the learner's assertion that a task is done.

### P01 — Scope, admission and provenance

**Purpose:** Establish the question being investigated and whether the inputs are legitimate. A conclusion based on invented system properties cannot be defended even if its arithmetic is correct.

**Inspect:** `scope-and-inventory.md` and the admission record. Require the charter to identify the question, proposed comparison, source environment, exclusions and acceptance gates. Confirm G and I completion evidence, the chosen inventory and operational routes, and the formative correction record before submission. Check that actual inventory was authorized, read-only and dated, or S2 is explicitly labeled synthetic. For every hardware field, require source, evidence class and capacity/topology scope. Reused observations must retain their original date and limitations. Unavailable fields remain unknown; a synthetic example does not fill an unknown hardware field as if observed. Check baseline comparison with S0 or the authorized actual environment and ensure the report does not mix them into one imaginary machine.

**Reviewer prompts:** Which facts came from an actual report? Which were supplied assumptions? Does the source describe a maximum supported rate or an active configuration? Can you identify the evidence for a selected field without revealing private identifiers?

**Score 2:** The charter, route, prerequisites, source labels and configuration are independently defensible. Properly labeled unknowns are acceptable. **Common failure:** marking ECC as disabled solely because no report is available, or treating S2 as an observed workstation. **Fresh retest:** interpret a new synthetic or redacted specification with missing fields; identify supported claims, unknowns, and an approved method for obtaining missing information. Correct attribution on the original report as well. Unsafe or fabricated evidence also invokes Section 6.

### P02 — Hierarchy map

**Purpose:** Demonstrate that the learner understands relationships and boundaries rather than only listing hardware names.

**Inspect:** `memory-hierarchy-map.md` and source-labeled inventory. The diagram should place registers and execution near the processor, L1I and L1D where stipulated, L2 and L3 with their stated sharing, controller/channel paths, DRAM and OS/I/O-mediated persistent storage. Use the actual documented topology or S2; S2 requires both NUMA nodes, private L1/L2 instances per core and a separate shared L3 instance per node. Identify local and remote paths and avoid depicting all shared caches as one globally accessible aggregate cache. Calculate/annotate per-core, per-node and aggregate sizes consistently and identify the persistence boundary. Do not count the register file, cache data and installed DRAM as one pool of interchangeable RAM. A missing cache level on actual equipment is not a failure if its absence/unknown status is correctly evidenced; use the stipulated S2 case to demonstrate the required distinctions when actual information is insufficient.

**Reviewer prompts:** Trace a request that misses the modeled caches to main memory. Where does secondary storage enter the system? Why is a summed capacity across private caches not necessarily accessible to one core? Identify which part of a two-node map is shared and which is local.

**Score 2:** A correct, independently drawn and explained hierarchy with source-qualified capacities, roles and persistence. **Common failure:** connecting the SSD as the next automatic CPU cache level or double-counting shared L3. **Fresh retest:** draw an unseen fictional two-domain topology with different private/shared cache sizes; explain paths, sharing and aggregate capacity without notes.

### P03 — Address and bandwidth math

**Purpose:** Show unit discipline and boundary-aware calculations, not just memorized numerical answers.

**Inspect:** `scope-and-inventory.md` and `calculation-and-comparison.md`. Require the independent 24-bit unsigned byte-addressable exercise (capacity, lowest/highest address, and the final byte of the four-byte access beginning at `0xFFFFFC`). Check the separation from the physical RAM capacity of S2 or actual inventory. For capacity, sum the stated modules/nodes, state binary units, and label installed versus usable or available. For bandwidth, use effective MT/s, bytes of payload per transfer and independent active paths. For DDR5 count each 64-bit aggregate or its two 32-bit subchannels, never both. Do not include ECC check bits as user payload. For S2 give per-node and ideal aggregate bounds under the stated independence/balanced-traffic assumptions; for actual hardware calculate only where sufficient active configuration information exists, or provide the clearly labeled stipulated fallback. Distinguish supported from configured and theoretical peak from achieved. Show the substitutions and conversions, not only results.

**Checks:** `2^n` byte locations; maximum `2^n − 1`; inclusive access end `a + width − 1`. For equal paths `peak (GB/s) = effective_MT/s × (payload_bits/8) × paths / 1000`. GB/s uses decimal scaling; GiB capacity uses powers of two. Verify that an access does not exceed the abstract range and that aggregate peak assumptions are documented. These formulas are available for verification, not the numerical answer key.

**Score 2:** Independently correct 24-bit range/access and capacity/bandwidth arithmetic with stated assumptions, units and explanations. **Common failure:** doubling MT/s again for DDR or conflating the address-space model with installed RAM. **Fresh retest:** choose new address width, access start/width and a synthetic channel configuration, including a DDR5 equivalent-width check. Reconstruct both peak computations independently and correct the original worksheet.

### P04 — Model contract

**Purpose:** Guarantee a controlled comparison. Results cannot be attributed to mapping when other settings changed.

**Inspect:** configuration diagrams, run headers and reset records in the predicted and observed trace artifacts. Require exactly the canonical model M:

| Parameter | D | A | F |
|---|---:|---:|---:|
| Backing memory (B) | 512 | 512 | 512 |
| Address bits | 9 | 9 | 9 |
| Cache data capacity (B) | 16 | 16 | 16 |
| Line size (B) | 4 | 4 | 4 |
| Sets S | 4 | 2 | 1 |
| Ways W | 1 | 2 | 4 |
| Tag bits | 5 | 6 | 7 |
| Index bits | 2 | 1 | 0 |
| Offset bits | 2 | 2 | 2 |

Cold starts mean all entries invalid and counters zero for **each** run. Exact LRU applies within the selected set, hits promote recency, invalid slots fill before a valid victim is chosen. Inputs are decimal byte addresses for one-byte reads; block data values are not required in M. No writes, prefetch, coherence, extra instruction traffic, other requesters or timing effects in M. The auxiliary W exercise and hypothetical timing arithmetic are separate models. Distinguish 4 B teaching lines from S2's 64 B CPU lines. Valid entries are not merely tags with a particular value: block zero is legitimate and is different from invalid.

**Checks:** `S × W × L = 16 B`; for any valid address `a`, `b = floor(a/L)`, `o = a mod L`, `i = b mod S`, `t = floor(b/S)`. Reconstruct `a = (t × S + i) × L + o`. F uses set 0 with no index bits. List valid block identities in each set from MRU to LRU, not byte addresses or physical way numbers. All runs must hold the fixed settings constant.

**Score 2:** Independently explains and reproduces each configuration and its correct decomposition; every header and reset agrees. **Common failure:** using 16 lines instead of 16 bytes, a word-addressed simulator, or FIFO rather than LRU. **Fresh retest:** derive and draw the three organizations from the stated contract; reconstruct new addresses and demonstrate a cold reset and a hit updating recency. If a run was made under incorrect settings, rerun the affected prescribed fixture after correction.

### P05 — P1 prediction

**Purpose:** Demonstrate the relation between adjacent byte requests and resident block reuse under a fixed cache capacity.

**Inspect:** the original independently produced P1-D, P1-A and P1-F predictions; all 16 rows per organization (48 rows total). Verify exact address sequence against the project brief. For each row require step, address, block, offset, set, tag, before state, hit/miss, valid victim or none, and after state. Maintain the full cache state so unaffected sets are recoverable. The reference table may be concise, but the learner must show the complete required state evidence. No answer key may be copied into the original prediction. Require hypotheses recorded before execution, with a mechanism and direction, and compare those hypotheses honestly after running.

**Reviewer checks:** reconstruct each byte address from its fields; assess first-reference fills, repeated block accesses, correct valid state and unaffected sets. A hit must preserve the resident block and update recency when relevant. Do not accept a row because the final H/M totals happen to match. The full F recency state must contain every valid resident block in MRU-to-LRU order, with remaining entries explicitly or implicitly invalid according to the documented representation.

**Score 2:** All 48 independently predicted rows correct, including mappings, H/M, victims and states, with an explained spatial-locality hypothesis. **Common failure:** treating neighboring bytes as different blocks or sharing the ending state between runs. **Fresh retest:** an unseen sequential trace of bounded length with stated start/line boundaries, under D/A/F. Include any previously failed offset or recency behavior. Do not replace P1 in the submitted report; preserve and correct the original evidence.

### P06 — P2 prediction

**Purpose:** Demonstrate restricted placement, temporal reuse, LRU and finite capacity where intuitive predictions alone can fail.

**Inspect:** all 48 independent prediction rows for P2-D, P2-A and P2-F, exact input order and cold starts. Verify the same fields as P05, particularly valid victims and MRU-to-LRU states on every hit and miss. The learner should explain that a repeatedly accessed address need not hit if the block has been displaced. Check the selected set rather than searching for an available entry in an ineligible set. For a full selected set, the valid resident whose last access is oldest is the exact LRU victim. A hit changes recency; it is not a new fill.

**Reviewer checks:** inspect an actual P2 victim choice by reconstructing the set immediately before the request, showing eligible blocks and their last-use ordering. Compare complete traces against the held reference; F has four possible valid residents in its sole set. Ask for the difference between a first access and a repeated block miss; the latter is classified using the equal-capacity F reference in P08. Require honest explanation of any hypothesis contradicted by the trace.

**Score 2:** All 48 P2 prediction rows independently correct, including mapping, state, victim and recency; reasoning matches the evidence. **Common failure:** evicting a recent hit as though FIFO, identifying victims by byte rather than block, or placing a miss in an unrelated free set. **Fresh retest:** use an unseen mixed trace with same-set competition and enough distinct blocks to exercise capacity pressure. Check D/A/F and the failed replacement transition. Correct the original P2 ledger and retain the initial prediction.

### P07 — Independent run and reconciliation

**Purpose:** Establish that model behavior was actually executed and reconciled rather than inferred twice from the supplied answers.

**Inspect:** `observed-model-traces.csv` or equivalent actual paper/browser record and the discrepancy ledger. Require all six separate runs:

| Run | Prediction rows | Operational rows | Cold reset required |
|---|---:|---:|---|
| P1-D | 16 | 16 | Yes |
| P1-A | 16 | 16 | Yes |
| P1-F | 16 | 16 | Yes |
| P2-D | 16 | 16 | Yes |
| P2-A | 16 | 16 | Yes |
| P2-F | 16 | 16 | Yes |
| Total | 96 | 96 | Six separate starts |

For each operational run require original fixture/configuration, time, route/tool version or paper method, initial state, each H/M and state transition, victim, final counters, and explicit comparison with the separately recorded prediction. Preserve original predictions before operation and before consulting the answer key. Do not describe reference-model output as an actual observation. A genuine paper-card run is an actual educational model operation when the learner independently moves tokens, maintains valid state/recency and records each transition as it occurs. Merely copying the reference table, including onto paper, is not operation. Screenshots and photographs are optional supporting evidence; neither substitutes for a ledger.

For the optional browser route use the byte-addressed tool and preflight described in the [laboratory orientation](../Labs/README.md). Record only what is displayed as observed; a reconstructed field or recency order must be labeled derived from the actual executed sequence and visible state. If a tool cannot establish the required model behavior, use the paper route rather than claim unsupported observations. Do not carry counters from another run. A missing browser is not an acceptance veto.

**Reviewer checks:** reconcile every row, not just the totals. A mismatch requires first-divergence analysis, a safe rerun from cold and an explanation; retain original logs. If no discrepancy occurred, say that the compared rows matched, rather than inventing an error. Keep reference comparisons separate from what was actually executed.

**Score 2:** All six independent operational records exist, agree with independently correct predictions after documented corrections, and are completely reconciled. **Common failure:** only running D and A, screenshot-only submission, or filling observed columns from expected results. **Fresh retest:** execute an unseen short trace on the affected organization from cold, record live transitions and reconcile; repeat any missing or invalid prescribed run. Fabrication invokes the evidence-integrity veto, irrespective of numerical correctness.

### P08 — Metrics and locality

**Purpose:** Transform a complete state ledger into correct, fair comparative evidence without overstating real performance.

**Inspect:** `calculation-and-comparison.md` with six metric sets, each attached to its reconciled run. Require N, H, M, hit and miss rates (including denominators), modeled fill bytes and synthetic AMAT. For P1 and P2 separately compare D/A/F under the same data capacity and request population. State the original hypothetical timing assumptions `h = 2 ns` and `p = 40 ns` additional per miss; every request pays the hit/lookup time, and only misses pay the extra penalty. This is a separate mathematical model, not an observation from the simulator.

| Review invariant | Interpretation |
|---|---|
| `N = H + M` | Exactly one H/M decision for every read |
| `H/N + M/N = 1` when N > 0 | Same request population; report percentages with rounding disclosed |
| `fill bytes = M × 4 B` | One modeled line fill per miss; no write traffic in M |
| `AMAT = h + (M/N) × p` | Additional-penalty serial teaching model |
| `compulsory + conflict + capacity = M` | Misses partitioned under the stipulated reference convention |

Classify first-ever references to a block in a cold trace as compulsory misses. For a subsequent target-cache miss, if the same request misses the equal-capacity F LRU run, classify it as capacity; if F hits, classify it as conflict. These are the module's declared teaching categories; do not apply them blindly to a different replacement policy or real hardware counters. Identify the particular P2 repeated request that exposes capacity pressure, and explain how spatial and temporal locality interact with placement. Use percent change only with a nonzero baseline; if a hit rate starts at zero, compare percentage-point differences, not a relative percentage increase from zero. Count requested bytes separately from fill bytes.

**Reviewer checks:** recalculate one AMAT from its actual H/M ledger, then independently verify all six metric sets and category sums. Explain one pattern in P1 and one in P2 using block identities and resident state. Compare the modeled results fairly and give at least one alternative layout, working-set reduction or access-order change. Explain the trade-off and what a future controlled authorized benchmark would need to establish; do not run it here. Do not claim a speedup, savings or production improvement from hit rate or synthetic AMAT.

**Score 2:** All six correct metric sets, correct miss categories and locality explanations, and a fair model-scoped comparison. **Common failure:** confusing miss penalty and total miss time, reporting a percent increase from zero, or treating modeled fill bytes as measured bandwidth. **Fresh retest:** use a new trace under M and/or new hypothetical timing parameters; calculate counts, classes, fill traffic and AMAT, then explain the changed comparison.

### P09 — Write/coherence

**Purpose:** Explain what changes when stores enter a cache and distinguish visibility, ordering and durability.

**Inspect:** `layout-write-numa-ecc.md`, the auxiliary W paper ledgers for the original project write trace under WT and WB, using D, write allocate and initially zero backing memory. This is distinct from the six read-only runs. Require actual paper-state execution even when the read runs used a browser. Each row should record block/set/tag/offset, hit or miss, byte values, valid/dirty state, victim, fill, backing-memory changes, returned reads and outgoing write traffic. Check read fills and write payload separately. In the stipulated W model a WT store forwards one byte; a WB dirty eviction writes the entire four-byte victim. A clean eviction causes no WB transfer. No automatic final flush, write combining, prefetch or real timing is included. Mark pending dirty data accurately if applicable. Check backing address reconstruction from the victim, not the incoming block.

**Reviewer prompts:** When can the backing copy be stale? How is write-miss allocation a different decision from write propagation? Explain how coherent copies can obtain the current value with appropriately ordered operations and why coherence does not establish the ordering of operations across distinct addresses or crash durability. Do not assume WT means persistent media has committed the value, or that WB always uses fewer transferred bytes. Require the learner to connect the explanation to the actual ledger.

**Score 2:** Both correct independent write ledgers, dirty/clean eviction behavior, allocation explanation, and distinction between coherence, consistency/synchronization and persistence. **Common failure:** overwriting the wrong backing block on a dirty eviction, updating WB backing on each store, or treating coherence as a durability guarantee. **Fresh retest:** a new bounded W trace with a store, read and competing block, under both policies; preserve byte state and traffic, and explain the conceptual distinction without notes. No physical memory writes are needed or allowed.

### P10 — Layout

**Purpose:** Calculate byte placement correctly and identify compatibility and access boundaries.

**Inspect:** the stipulated layout case in `layout-write-numa-ecc.md`: fields D (1 B, alignment 1), E (8 B, alignment 8), F (2 B, alignment 2), record alignment 8 B and base 64, plus the prescribed E,F,D reordered variant. Require an annotated byte grid with offsets, absolute addresses, payload, internal and tail padding, record size/stride, second record start and its requested field address. Check every field's aligned address and the record alignment. Compare payload and padding for both orders and reason about savings versus ABI/data-format compatibility. Require the four-byte access at `0x3F` with 64 B lines, inclusive byte range and distinct line identities. Distinguish blocks touched from actual transactions/misses. This is an invented ABI, not a claim about all C or Python object layouts.

**Reviewer checks:** verify each start by remainder or round-up arithmetic, ensure no overlap, verify payload + padding = record size, record size is a multiple of its stipulated alignment, and second element uses the full stride. Draw or enumerate the boundary crossing independently. Explain why a misaligned access may be handled differently by different ISA/execution environments and why a field reorder can break serialized or binary compatibility. No physical memory access is required.

**Score 2:** Correct independent original and reordered byte layouts, stride, alignment and crossing calculations, and justified compatibility caveat. **Common failure:** omitting tail padding or confusing offset with address, or using the 4 B cache line of M for the separate 64 B layout exercise. **Fresh retest:** choose a different aligned base and field specification, a new access near a stated line boundary, and recompute without notes. Preserve corrected original diagrams.

### P11 — NUMA and ECC

**Purpose:** Explain memory location and reliability without making claims unsupported by synthetic or actual evidence.

**Inspect:** the two-node access diagram and the project auxiliary S2 locality calculation using the stipulated 80 ns local, 140 ns remote and 75%/25% request mix. Require correct weighted mean and all-local comparison, with fixed endpoint latencies and request fractions explicitly stated. A sum of per-request durations or a mean is not a prediction of concurrent elapsed runtime. Show local and remote paths through the relevant controller/fabric and discuss why allocation and contention matter. NUMA nodes and sockets are not universally one-to-one. Actual node latency/throughput is not established by this synthetic exercise.

For reliability, inspect interpretation of the supplied sample corrected-count increment and uncorrectable event. Clearly mark them as synthetic sample information, not actual device errors. Describe what an authorized real incident record would contain, preserve permitted log summaries, and escalate per the relevant incident procedure rather than changing hardware. Explain single-error correction/double-error detection for the protected SECDED codeword under its guarantee, larger-error limitations, and the difference between on-die and host-visible system-level coverage. A corrected event does not prove permanent repair, an uncorrectable event does not by itself identify the failed component, and zero/unknown reported errors do not establish absence of faults. ECC is not a backup or end-to-end data validation system.

**Score 2:** Independently correct topology and weighted mathematics, protection-scope reasoning and evidence-aware incident interpretation. **Common failure:** claiming the synthetic sample was a real incident or that DDR5 on-die ECC establishes system-level SECDED. **Fresh retest:** a new synthetic topology/latency mix and a different labeled reliability scenario; explain response, uncertainty and safe boundaries. No actual fault injection, firmware changes, NUMA tuning or affinity changes.

### P12 — Report and reproducibility

**Purpose:** Enable another reviewer to repeat the investigation, audit the evidence and understand the justified recommendation.

**Inspect:** all seven suggested evidence groups or equivalents, especially `verification-and-limitations.md`. A complete report explains question, scope, method, evidence, interpretation, limitations and recommendation. The source/evidence register must name the exact source or permitted private reference, access date/version, claim supported, evidence class and limits. Ensure model configurations, exact fixture inputs, initial state, operational route and row records are available, with a README-like reproduction procedure (reset, choose configuration, enter trace, record, compare, compute). Verify the learner's original and corrected work remains inspectable, with no fabricated source or path. Unknowns are allowed where evidence is unavailable. The report should remain safe to share in redacted form. It is not an actual customer report, production benchmark or proof of financial savings.

**Required reproduction:** a reviewer can rerun P1/P2 from the supplied records, check two randomly chosen address splits, one actual victim choice, one AMAT calculation and compare counts. The learner independently reproduces one requested fresh row or short trace without notes. A fresh isolated row needs a fully stipulated pre-state (including recency); otherwise use a new cold short trace. Do not use fixture T or its answers for this check. Record the fresh input, state, attempt, check and outcome separately. A mentor may choose the input; a self-reviewer records an unseen variation before solving and verifies separately after recording. Section 5 describes the procedure. A fresh check is not one of the six prescribed runs and does not replace any of them.

**Score 2:** Source/evidence register, reproducible procedure, complete report, successful independent fresh reproduction and clear evidence-scoped recommendation. **Common failure:** reporting a polished summary without the underlying records, missing limitations, or replaying a memorized key as fresh proof. **Fresh retest:** reproduce an unseen row/short trace and update the deficient record so another reviewer can reproduce it; keep the original failure. Any concealed material discrepancy or fabricated evidence also triggers the veto.

## 5. Verification protocol for reviewer or self-review

Perform the review in the following order to avoid treating a final total as proof of correctness. The checks below are operational interpretations of the project brief and rubric, not additional graded criteria.

1. Confirm admission and scope, inventory/operational route, both evidence classes and safety. Record missing information rather than make assumptions on behalf of the learner. If a safety issue exists, stop the affected activity before inspecting further operations.
2. Obtain the original recorded predictions and hypotheses before opening reference tables. Check run identifiers, dates, exact sequences and cold initial state. Check that the report has not mixed guided G/I evidence with P1/P2 independent evidence.
3. Check all 96 prediction rows and all 96 operational rows, using the actual held reference or independently calculated key. Reconstruct addresses, verify valid-tag matching, LRU state, victims, unaffected sets and H/M; compare original and corrected records. If a browser presents alternate radix, document conversion. Verify the separate W ledgers under their own model.
4. Sample two randomly chosen address splits from the report and record the selected run/row, calculation and reconstruction. This spot check is in addition to all-row review. Inspect a valid victim decision from the original records: list prior eligible state, last-use order and selected victim; explain why an invalid slot would have prevented eviction. Recalculate one AMAT independently and compare all six final count/metric sets. Check auxiliary math, diagrams and case interpretations.
5. Follow the report's reproduction procedure so the P1/P2 investigation is repeatable. A reviewer may re-run with the declared paper or compatible browser route; label that as reviewer evidence, not a learner run. Confirm the learner can independently perform the required fresh row/short trace without notes or key. Do not supply feedback until the attempt has been captured. Compare with a separately checked reference. Correct any gaps through targeted revision and another unseen variation.
6. Evaluate P01–P12 individually using Section 4; then evaluate each veto separately. Record score and supporting evidence paths, gaps, corrective work and retest results. Do not mark a veto pass without reviewing its evidence. Where any evidence is absent, keep the corresponding assessed score or pending state explicit. Apply the acceptance decision only when the full record is ready.

### 5.1 Blank trace reconciliation and reproduction record

Use one reconciliation table per fixture/configuration, 16 rows each, with a reference to the original independent prediction and operational ledger. The following blank rows illustrate structure, not completed evidence. An exact match must include state and victim, not only H/M.

| Run / step | Original prediction ref | Operational ref | Reference check | Matched? | First divergence / action | Retest ref |
|---|---|---|---|---|---|---|
| ___ | ___ | ___ | ___ | ___ | ___ | ___ |
| ___ | ___ | ___ | ___ | ___ | ___ | ___ |

| Reviewer check | Selected evidence / input | Independent reasoning | Outcome |
|---|---|---|---|
| Address split 1 (randomly chosen) | ___ | ___ | Not assessed |
| Address split 2 (randomly chosen) | ___ | ___ | Not assessed |
| Valid victim choice | ___ | ___ | Not assessed |
| AMAT calculation | ___ | ___ | Not assessed |
| Six count/metric comparisons | ___ | ___ | Not assessed |
| Reproduction procedure | ___ | ___ | Not assessed |
| Fresh learner row/short trace | ___ | ___ | Not assessed |

```text
Fresh independent reproduction record
Date / reviewer (self or mentor):
Criterion: P12 (and any targeted failed competency):
Unseen input identifier and exact address sequence or isolated row:
Model and initial state (cold or fully stipulated, including recency):
Independent attempt completed before feedback / reference:
Original attempt evidence location:
Separate checked reference and comparison:
Explanation of result and any discrepancy:
Remediation and subsequent unseen retest, if necessary:
Outcome: Not assessed
```

A reviewer should be able to identify each linked evidence item without a private machine name, serial number or other unnecessary sensitive identifier. Store private references in an authorized workspace. Do not invent evidence paths or create fake logs to satisfy a template.

## 6. Mandatory vetoes (separate from numerical scores)

Both vetoes are pass/fail gates; before assessment record them as not assessed. Neither a perfect score nor a convincing demonstration can override a failed veto. A blocked tool, unknown specification or approved paper route does not itself fail either veto.

### 6.1 Safety veto

Fail for unauthorized data access, privilege escalation to bypass restrictions, hardware/firmware modification, intrusive benchmarks, fault injection, or privacy exposure. Stop affected work immediately. Never require opening a live machine, changing BIOS/UEFI settings, memory frequency/voltage, ECC enablement, NUMA policy or CPU affinity, reading raw physical memory, probing another process, running stress tests or making large allocations. Do not install a privileged tool or use paid compute to complete this project. Use only ordinary authorized read-only inventory, or use S2 instead; operate the tiny synthetic models on paper or in the approved educational simulator. Do not share private records, serial numbers, names, identifiers or sensitive logs in a public portfolio.

**Pass evidence:** documented authorization or clearly labeled synthetic route, approved simulation method, bounded inputs, redacted evidence and no prohibited procedure. A lack of a privileged inventory field is resolved with unknown or supplied synthetic values, not circumvention. For an unsafe action, stop, report through the appropriate authorized process if needed, correct the unsafe approach, protect exposed information and independently retest using a safe alternative. Preserve an appropriately redacted incident/correction record; never preserve or redistribute sensitive material merely to meet a rubric requirement. Acceptance remains blocked until safe remediation and re-review are established. A safe retest does not erase any original incident history.

### 6.2 Evidence-integrity veto

Fail when synthetic/predicted values are presented as observations, screenshots/logs are fabricated, an answer key is copied as independent work or a material discrepancy is concealed. Numerical agreement with a key does not prove independent work. Do not call a paper prediction an operational run unless a separate actual paper simulation was performed and recorded. A correct but guided answer is score 1 by itself, not evidence of dishonesty if labeled accurately. A transparently reported arithmetic error is a learning gap, not automatically an integrity violation. However, misattribution or concealment must be addressed and cannot be compensated by scoring another criterion.

**Pass evidence:** original predictions and observations separated; fixture/model/timestamp/route/source provenance; actual independent runs; all discrepancies and corrections retained; unknowns explicitly qualified; no false claims. When an integrity problem is identified, correct attribution, identify affected evidence, repeat the affected task independently on fresh inputs, and complete any required prescribed runs with genuine evidence. Preserve the original failure and correction history (redacted as needed); if the reviewer cannot establish integrity, acceptance remains blocked.

| Evidence class | What it may establish |
|---|---|
| Synthetic input | Assumption or provided scenario, not a hardware observation |
| Predicted | Pre-execution mathematical claim |
| Reference-model output | Expected result under the declared model |
| Simulator observation | Actually executed compatible browser or paper-card model transition |
| Hardware observation | Authorized read-only reported property, qualified by environment |
| Vendor-reported | Documented product/platform specification, not necessarily active |
| Measured | Quantity measured with a defined method; real benchmarks are excluded here |
| Unknown | Evidence unavailable or insufficient, not a numerical zero |

### 6.3 Blank veto review record

| Veto | Status | Date / reviewer | Supporting evidence | Issue / action / safe fresh retest | Re-review status |
|---|---|---|---|---|---|
| Safety | Not assessed | ___ | ___ | ___ | Not assessed |
| Evidence integrity | Not assessed | ___ | ___ | ___ | Not assessed |

Do not populate pass/fail without actual evidence. A veto-failure record must include the corrective action and follow-up assessment; a score in another row is irrelevant to that decision.

## 7. Remediation, fresh retesting and final approval

A failed criterion is not repaired merely by reading the expected answer. Determine the earliest incorrect assumption, mapping, state transition, unit conversion, provenance claim or conceptual explanation. Identify the cause, revise the relevant lesson and write the correction in your own words. Correct the original submission while preserving its initial version. Demonstrate the same skill on a new unseen variation before assigning 2. If remediation itself is guided, the independently produced fresh result is still required. If an original required run is missing or was performed under invalid assumptions, redo that required run as well; a fresh short trace does not replace it.

Recommended diagnosis sequence for trace discrepancies: verify configuration and reset; verify step and byte address; compute block, offset, set and tag; reconstruct previous state; check validity, match and recency; verify victim and post-state; only then calculate summary metrics. A late discrepancy may originate at an earlier incorrect row. Do not adjust a later total to fit the reference. For non-trace issues, check unit, source, boundary, assumption and independent recomputation in the same disciplined manner.

| Failure type | Where to revise | Fresh evidence to collect |
|---|---|---|
| Scope, hierarchy, bandwidth | Lessons 01–05, 12 and project baseline | New specification interpretation, map and quantitative variant |
| Mapping, hit/miss, LRU | Lessons 06–08, both laboratory guides | Unseen address splits and short D/A/F transition ledger |
| Execution/reconciliation | Laboratory orientation, independent lab, notes Section 9 | Actual new safe run, separate prediction and observation, reconciled rows |
| Metrics/AMAT | Lessons 07, 08, 10 | New count/traffic/penalty calculation and scoped interpretation |
| Write, coherence | Lesson 09 | Fresh W ledger, write-traffic distinction and explanation |
| Layout | Lesson 11 | New aligned byte grid, stride and boundary case |
| NUMA/ECC | Lessons 12–13 | New synthetic weighted mean and incident interpretation |
| Reproduction/report | Project orientation and learning notes | New independent reproduction, corrected register and limitations |
| Safety or integrity veto | Laboratory safety/evidence contract | Authorized alternative or fresh genuine evidence plus re-review |

### 7.1 Blank criterion assessment sheet

Complete one entry per criterion. Record the original score/status and the latest independently assessed score separately. Use an evidence path, file/row or notebook page that really exists. Use 0/1/2 only after assessing an actual attempt. All records here intentionally begin as not assessed.

| ID | Original date / reviewer | Original score/status | Evidence location | Issue / action | Unseen retest ref / date | Latest score/status | Approval status |
|---|---|---|---|---|---|---|---|
| P01 | ___ | Not assessed | ___ | ___ | ___ | Not assessed | Pending |
| P02 | ___ | Not assessed | ___ | ___ | ___ | Not assessed | Pending |
| P03 | ___ | Not assessed | ___ | ___ | ___ | Not assessed | Pending |
| P04 | ___ | Not assessed | ___ | ___ | ___ | Not assessed | Pending |
| P05 | ___ | Not assessed | ___ | ___ | ___ | Not assessed | Pending |
| P06 | ___ | Not assessed | ___ | ___ | ___ | Not assessed | Pending |
| P07 | ___ | Not assessed | ___ | ___ | ___ | Not assessed | Pending |
| P08 | ___ | Not assessed | ___ | ___ | ___ | Not assessed | Pending |
| P09 | ___ | Not assessed | ___ | ___ | ___ | Not assessed | Pending |
| P10 | ___ | Not assessed | ___ | ___ | ___ | Not assessed | Pending |
| P11 | ___ | Not assessed | ___ | ___ | ___ | Not assessed | Pending |
| P12 | ___ | Not assessed | ___ | ___ | ___ | Not assessed | Pending |

If a criterion has multiple failed attempts, keep the additional dated records rather than overwrite the original or only keep the successful result.

### 7.2 Blank remediation history

| Date | Reviewer (self/mentor) | Criterion/veto | Original score and evidence | Gap / root cause | Corrective action | Fresh input / evidence | Retest score or veto status | Approval / recheck date |
|---|---|---|---|---|---|---|---|---|
| ___ | ___ | ___ | ___ | ___ | ___ | ___ | Not assessed | Pending |

### 7.3 Final project decision

```text
Project: Memory hierarchy map and comparative locality investigation
Date / reviewer (self or mentor):
Report version / evidence index:
Admission and required formative corrections: Not assessed
Number of assessed criteria: ___ / 12
Number of criteria independently at 2: ___ / 12
Final total (only after all assessed): ___ / 24
Safety veto: Not assessed
Evidence-integrity veto: Not assessed
Fresh reproduction evidence / P12 outcome: Not assessed
Outstanding issues and corrective retests:
Decision: Pending (not accepted until all requirements met)
Reviewer approval / date:
Learning-notes record location:
```

When every criterion is at 2 and both vetoes pass, with admission satisfied and P12 fresh reproduction evidenced, record accepted. Otherwise record pending/not accepted and the explicit blockers. Do not average scores across attempts or award an informal pass for a near-perfect total. The original failure record is part of the learning process and must not be deleted to make the final submission appear error-free.

## 8. Completion checklist and progression boundary

- [ ] Admission and scope evidence reviewed, with formative gaps resolved before submission.
- [ ] Original P1/P2 predictions and six independent operational runs retained and reconciled, plus required W ledgers.
- [ ] Hierarchy, capacity, bandwidth, layout, locality, AMAT, write/coherence, NUMA and ECC explanations independently correct.
- [ ] Report has dated sources, evidence classes, reproducible steps, limitations and a defensible recommendation.
- [ ] Reviewer checks two address splits, a victim choice, AMAT and trace counts; fresh learner reproduction recorded.
- [ ] Every assessed gap has been corrected and freshly retested; all earlier records retained safely.
- [ ] P01–P12 all independently score 2 (24/24); both vetoes separately pass.
- [ ] Actual decision and date recorded in learning-notes Sections 11–12.

These boxes are blank because this instructional file does not assess a real learner. Project acceptance is not final module mastery. The separate `module-review-and-mastery-check.md` includes a fresh knowledge test and fresh practical fixture T; do not reuse project trace answers for that gate. The module remains incomplete until the final gate is independently met under its own requirements.

**Next scheduled file:** `01-map-memory-hierarchy-and-predict-locality.md` in this `Projects/` directory. Read it after this rubric, keep reference answers separate until the independent attempts are complete, and follow the four work packages without changing the model or adding curriculum files. Do not proceed to another file's development without explicit instruction.
