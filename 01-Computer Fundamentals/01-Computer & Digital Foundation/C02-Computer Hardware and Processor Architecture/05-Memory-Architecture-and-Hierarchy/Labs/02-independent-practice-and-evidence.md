# Independent laboratory — Independent practice and evidence

**File:** `Labs/02-independent-practice-and-evidence.md`  
**Module:** `05-Memory-Architecture-and-Hierarchy/`  
**Version:** 1.0 — instructional baseline  
**Activity:** Independent laboratory I (eligible for score 2 only after independent correct reproduction)  
**Suggested working time:** Two focused sessions, adaptable to the learner; no timed grading or hardware benchmark.

Complete the [guided laboratory G](01-map-memory-hierarchy-and-predict-locality-guided-lab.md) and its discrepancy-resolution requirements first. Use [Labs/README.md](README.md) for admission, tool selection, safety and the operational model contract. Keep your evidence in the [learning-notes workbook](../learning-notes.md) or a learner-owned notebook. Do not modify the instructional source files to record your results.

> **Independent-attempt rule:** Sections 1–10 are the assignment and blank worksheets. Section 11 contains the reference key. Do not open section 11 or the roadmap's section 5.4 fixture I until you have recorded your own predictions, all three independently executed cold runs and calculations. Ideally, have a reviewer hold the key. If you have already seen it, use a fresh reviewer-provided equivalent trace for the independent mastery decision. Correctly copying the answers is not independent work.

## 1. Purpose and learning outcomes

The guided laboratory demonstrated how to map a representative computer's memory hierarchy and reason about locality in a small cache. Here you must transfer that method to a new set of memory specifications and requests, with less guidance. The task is not to find a fast configuration of a real machine. It is to establish a valid model, predict its behavior, execute it, compare records, diagnose an inconsistency and defend a bounded engineering conclusion.

At the end, demonstrate that you can:

- Draw a conceptual CPU-to-storage memory hierarchy from memory, correctly separate instruction/data caches where applicable, indicate the memory controller and show that storage is accessed through software and I/O.
- Calculate an abstract byte-addressable space independently of physical installed RAM; interpret a DDR5 data rate and payload width and derive a theoretical bandwidth bound.
- Calculate a record's field alignment, offsets, internal and tail padding, record size and array stride without accessing real memory.
- Interpret spatial and temporal locality as properties of the input sequence, then distinguish them from hits or misses, which depend on cache state and mapping.
- Independently predict and execute all three organizations D, A and F in model M, retaining complete trace evidence from separate runs.
- Compare counts, rates, fill bytes and synthetic AMAT; use the equal-capacity fully associative LRU reference for the module's three-category miss classification.
- Diagnose the first divergent row in an erroneous paper trace, preserve the original, correct the procedure and execute a fresh test.
- Report assumptions, source scope, actual model observations and limitations without claiming unmeasured hardware performance.

### Working sequence

| Phase | Independent task | Record before proceeding |
|---|---|---|
| Admission | Confirm guided completion and safety | Admission and route record |
| A | Recall hierarchy and identify missing specifications | Diagram and source-labeled inventory |
| B | Solve S1, abstract address space and record layout | Calculations with units and checks |
| C | Analyze fixture I and predict D/A/F | Three frozen prediction sheets |
| D | Execute D, A, F independently from cold | Three separate operational ledgers |
| E | Calculate metrics, compare and diagnose | Summary, discrepancies and retest plan |
| F | Open key; reconcile and independently reproduce | Corrective evidence and short report |

The sequence matters. A prediction is recorded before execution; a reference answer is consulted afterward. A browser run with missing observations is not automatically more reliable than an accurately executed paper run. Do not skip the operational runs simply because you already have a correct theoretical ledger.

## 2. Prerequisites and admission

You should have completed the thirteen theory files at least at guided level, reviewed the model M assumptions, and completed G with its discrepancies resolved. Revisit the following only if needed before making your independent attempt:

| Topic | Prior lesson |
|---|---|
| Address width and range | [01 — addresses and addressability](../01-memory-addresses-address-space-and-addressability.md) |
| Hierarchy and persistence | [02 — memory hierarchy](../02-registers-cache-ram-and-secondary-storage-hierarchy.md), [03 — volatility](../03-volatile-versus-nonvolatile-memory.md) |
| SRAM, DRAM and refresh | [04 — SRAM and DRAM](../04-sram-dram-and-memory-refresh.md) |
| Rate, width, channels | [05 — RAM capacity and bandwidth](../05-ram-capacity-memory-channels-and-bandwidth.md) |
| Locality, mapping and rates | [06 — locality](../06-cache-lines-and-spatial-temporal-locality.md), [07 — hits and misses](../07-l1-l2-l3-cache-and-cache-hits-misses.md), [08 — mapping and eviction](../08-cache-mapping-associativity-and-eviction-intuition.md) |
| Timing and layout | [10 — latency and bandwidth](../10-memory-latency-versus-bandwidth.md), [11 — alignment and padding](../11-alignment-padding-and-contiguous-memory.md) |
| Controller and reliability | [12 — NUMA awareness](../12-memory-controllers-and-numa-awareness.md), [13 — ECC](../13-ecc-memory-and-memory-reliability.md) |

The following is a self-admission check, not an additional passing percentage. Close notes and explain the differences between a byte address and stored data, a memory block and a cache slot, a set and a way, a valid entry and a matching tag, installed capacity and peak transfer rate, and a modeled result and an actual hardware measurement. Explain how an LRU hit changes state and how a clean cold run begins. If you cannot explain a distinction, remediate it using a different example before recording the independent attempt.

| Admission field | Learner record |
|---|---|
| Guided G completed and evidence path/date | ___ |
| Guided discrepancies resolved or remaining gaps | ___ |
| Safety diagnostic completed | ___ |
| Fresh hierarchy drawing route: authorized inventory, S0 or conceptual | ___ |
| S1 supplied separately from observed hardware | ___ |
| Operational route: browser or paper cards | ___ |
| Tool/version/access date or paper method | ___ |
| Reviewer holding answer key, if available | ___ |
| Independence status: key not viewed / key exposed / fresh retest required | ___ |
| Admission decision and unresolved prerequisite | ___ |

A prior guided score of 1 is not evidence of independent score 2. If the guided exercise is incomplete, complete it first. If prior exposure makes I unsuitable as an unseen exercise, preserve the original result as guided or partial evidence and request a different trace before claiming independent competence.

## 3. Environment, tools and safety boundaries

Required materials: paper or a plain-text editor, four small cards/tokens or an equivalent editable grid, and ordinary arithmetic or a calculator. A local spreadsheet without macros may assist calculations. An approved web browser is optional. No programming, new hardware, paid compute, account creation, software installation or privileged access is needed. A standard browser with JavaScript and access to the Michigan university site may be used only if permitted; if it is unavailable or its configuration is incompatible, use the paper route.

The synthetic data are intentionally small: the abstract address-space exercise is arithmetic only, not an allocation; M has 512 B of conceptual backing memory, four cache entries, and a twelve-read primary fixture. Do not allocate memory equal to the S1 capacity, run stress tests or attempt to benchmark memory throughput. Do not use the supplied addresses as pointers in an actual program. Restrict any compatibility preflight to the short exercise in the laboratory README; reset before each assessed run. A fresh reviewer-assigned retest is similarly short and bounded.

### Safety and evidence rules

- Only use a personally owned or explicitly authorized environment and read-only inventory methods already taught in the guided lab. Do not elevate privileges, bypass device/network restrictions, alter BIOS/UEFI or firmware, change memory modules, timings or voltage, overclock, modify affinity/NUMA policies, disable ECC, inject hardware errors, inspect another process, read arbitrary physical memory, collect memory dumps, or conduct intrusive benchmarks.
- If the host or tool becomes unstable or a command is denied, stop the activity. Do not repeatedly retry a restricted command. Use S0/S1 and the paper route; if ordinary authorized support is required, seek it without modifying the managed environment.
- Collect only the relevant nonidentifying hardware fields. Redact usernames, hostnames, serial numbers, asset tags, private paths and network or account identifiers. No full hardware dumps or screenshots containing confidential information. Synthetic cases need no hardware disclosure.
- Do not invent a value for an unavailable property. Record `unknown` or `not available` and why. Do not turn a reported value into a physical topology claim. Do not call a reference value a measurement.
- Preserve original prediction sheets and observed logs, even when wrong. Make corrections in a separate dated record. Never edit a screenshot or a model ledger to make it agree with the key.

### Evidence classification

| Class | Use in this laboratory |
|---|---|
| Synthetic input | S0/S1, fictional record specification, M and fixture I |
| Predicted | Your calculation or manually reasoned state before execution |
| Reference-model output | Supplied key or computed oracle, not your run |
| Simulator observation | Actual stepwise paper or browser model execution, with route and date |
| Hardware observation | Authorized read-only system inventory, if you chose that route |
| Vendor-reported | Manufacturer claim for a specified product or platform, if applicable |
| Measured | Actual measured result with defined method; not required here |
| Unknown | Missing or insufficiently established property |

For a paper run, the recorded movement of the cards constitutes an observation of the educational model. A formula-generated table alone does not count as an operational run. For a browser run, distinguish fields shown directly by the interface from derived annotations. Never report that the simulator displayed a value it did not expose.

## 4. Part A — Independent hierarchy mapping

Without notes, draw a new hierarchy map. Start from a CPU operand and trace where the processor obtains a register value, where a memory load might be satisfied, and how a request that misses the modeled caches can reach DRAM. Show the controller and the memory paths. Add a separate software/I/O-mediated path to persistent storage; the SSD is not simply the next hardware cache level. Show optional L3 and explain which caches may be private or shared; do not assume that every CPU has the same cache organization. Label registers, ordinary SRAM caches and DRAM as volatile, and the storage medium as nonvolatile. Distinguish persistence of the medium from durability of uncommitted writes.

You may draw a generic conceptual map, use a different drawing of supplied S0 (the guided laboratory's synthetic specification), or use a small authorized inventory. If you use S0, produce a different drawing from your guided submission rather than copying it. If you use real hardware, label each observed property and its source and scope. S1 below supplies only RAM details; it does not establish actual core counts, L1/L2/L3 sizes, NUMA nodes, controller routing beyond the stipulation, or storage capacity. Do not merge S0 and S1 into one claimed actual machine.

**Task A1.** Draw the hierarchy without consulting the reference. Include the distinction between an instruction fetch and a data load, where appropriate. Explain how a register operand differs from a memory load and how storage-mediated data may enter memory. Mark the volatile/persistent boundary and label the controller/OS/I/O roles. Use arrows and legends rather than assuming every reference traverses all levels.

**Task A2.** Identify one unavailable specification and explain why inference is unjustified. For example, a module count alone is not enough to prove active channel routing; an absent ECC field is not proof of disabled ECC. Use a different unavailable property if that is appropriate to your chosen source. Label optional values as such. If you cannot obtain an authorized field, keep it unknown; no hardware inspection is mandatory.

**Task A3.** Explain two engineering implications of the hierarchy: the difference between keeping repeatedly accessed information near the processor and increasing installed RAM, and why persistent storage does not substitute for fast working memory. Include one limitation of your drawing. Do not assign real latencies unless supported by evidence and a defined population.

### Hierarchy evidence worksheet

| Resource or relationship | Value or role | Scope (per core/shared/system/model) | Evidence class | Source or reason unknown |
|---|---|---|---|---|
| Register operand path | ___ | ___ | ___ | ___ |
| L1 instruction/data or unified | ___ | ___ | ___ | ___ |
| L2 | ___ | ___ | ___ | ___ |
| Optional L3 | ___ | ___ | ___ | ___ |
| Memory controller/channel routing | ___ | ___ | ___ | ___ |
| DRAM capacity/technology | ___ | ___ | ___ | ___ |
| Usable or available RAM | ___ | ___ | ___ | ___ |
| NUMA topology | ___ | ___ | ___ | ___ |
| System-level ECC | ___ | ___ | ___ | ___ |
| Persistent storage and I/O path | ___ | ___ | ___ | ___ |

The diagram and the table are separate evidence: the diagram explains mechanism, the table identifies known facts and assumptions. Do not add cache capacity and SSD capacity to RAM, or treat a cache size reported for multiple cores as the amount available to one core. If the actual host is a VM, container or WSL environment, label its exposed view rather than claiming host topology.

## 5. Part B — Independent quantitative exercises

### B1. Abstract 20-bit byte-addressable space

Assume an unsigned 20-bit address, one byte per address, and no holes in this abstract teaching model. Calculate the number of distinct addresses, the first and last legal decimal and hexadecimal addresses, and the address-space capacity in bytes and binary units. Explain why it is independent of S1's installed RAM. Check the inclusive endpoint rule and show how the count differs from the last address.

### B2. Synthetic machine S1 (not a product specification)

| Supplied property | Stipulation |
|---|---|
| Installed modules | Two 16 GiB modules |
| Memory technology | DDR5-4800 |
| Effective transfer rate used in this model | 4800 MT/s on every active modeled path |
| Aggregate payload paths | Two independent 64-bit paths, one per module by stipulation |
| Subchannels | Four independent 32-bit payload subchannels in total (two per aggregate path) |
| Usable/available capacity | Unknown |
| Actual firmware-configured rate on a real host | Unknown; no real host is specified |
| System-level ECC and reporting | Unknown |
| Cache hierarchy, NUMA topology, storage | Not supplied by S1 |

Calculate installed capacity (GiB and bytes). Calculate the theoretical peak payload bandwidth in decimal GB/s using both aggregate-path and subchannel accounting, and verify equality. Show each intermediate quantity and explain why doubling the stated MT/s again is wrong. Use only payload width, excluding check bits. The two active paths are given assumptions, not inferred from module count. Explain how firmware reporting might differ due to clock versus transfer-rate labels, platform limits or negotiated speed, and why DDR5 on-die protection does not prove host-visible system-level ECC. Explain why the answer is not a measured bandwidth and why two independent paths are an assumption.

### B3. Fictional record layout at base 80

Use the exact invented layout convention from lesson 11. The record's fields are declared in order A, B, C; the base address is decimal 80. Sizes and alignment requirements are independently stipulated (bytes). Place each field at the earliest valid offset after the preceding field and round final size to the maximum required field alignment. Assume a tightly packed array of these padded records, with no extra gap between records. This is a mathematical ABI model, not a statement about all languages or actual compilers.

| Field | Size (B) | Required alignment (B) | Offset (derive) | Absolute byte range (derive) |
|---|---:|---:|---|---|
| A | 2 | 2 | ___ | ___ |
| B | 1 | 1 | ___ | ___ |
| C | 4 | 4 | ___ | ___ |

Draw a byte grid beginning at address 80. Mark payload bytes, internal padding and any tail padding separately. Determine the record alignment, payload size, padding counts, record size and stride, second record start and the absolute address of the second record's C field. Verify alignment of both records and that no fields overlap. Explain why physical contiguity is not established by this invented array layout. All operations are arithmetic; do not access a real address.

### Calculation evidence sheet

| Item | Inputs / assumptions | Formula or method | Intermediate calculation | Exact result + unit | Independent check |
|---|---|---|---|---|---|
| B1 address count and last address | ___ | ___ | ___ | ___ | ___ |
| B1 binary capacity | ___ | ___ | ___ | ___ | ___ |
| B2 installed RAM | ___ | ___ | ___ | ___ | ___ |
| B2 peak using aggregate paths | ___ | ___ | ___ | ___ | ___ |
| B2 peak using subchannels | ___ | ___ | ___ | ___ | ___ |
| B3 field layout and padding | ___ | ___ | ___ | ___ | ___ |
| B3 stride and second record | ___ | ___ | ___ | ___ | ___ |

Keep exact integer or fraction results before any rounding. Write your own formulas and cancel units. If a result seems inconsistent, stop and identify the assumption or arithmetic error before proceeding. Do not open section 11 yet.

## 6. Part C — Fixture I, hypotheses and canonical model M

### Fixture I input (unchanged)

```text
8, 9, 24, 8, 24, 12, 28, 12, 29, 8, 9, 24
```

These are twelve ordered decimal byte addresses, each a single-byte read. There is no final flush, no writes, prefetch, coherence invalidation, virtual translation, timing overlap, or other traffic in M. You are modeling a single data cache, not S1's actual DRAM, an instruction cache or a multilevel hardware hierarchy. The toy 4 B lines are not hardware cache specifications.

| Parameter | Model value |
|---|---|
| Address width | 9 unsigned bits |
| Addressable backing memory | 512 B; addresses 0–511 |
| Data-only cache capacity C | 16 B, metadata excluded |
| Line size L | 4 B |
| Cache entries | 4 lines |
| Replacement | Exact LRU within the selected set |
| Initial state | Every entry invalid; zero counters; cold start for every run |
| Access type | Single-byte read |

| Config | Sets S | Ways W | Offset bits | Index bits | Tag bits |
|---|---:|---:|---:|---:|---:|
| D (direct mapped) | 4 | 1 | 2 | 2 | 5 |
| A (two-way) | 2 | 2 | 2 | 1 | 6 |
| F (fully associative) | 1 | 4 | 2 | 0 | 7 |

A hit requires a valid matching block in the eligible set. On a hit the resident becomes MRU; on a miss fill an invalid slot if possible, otherwise evict the LRU valid resident of the selected set, then insert the new block as MRU. Keep block identifiers in MRU-to-LRU lists, not byte addresses, tags alone or physical way order. The victim is a block ID; an invalid fill is not a valid eviction. In F, the sole set has index 0 and no index bits in the binary address field.

### C1. Locality prediction before simulation

Annotate the ordered addresses with block IDs and byte offsets. Mark requests to neighboring bytes of the same block, exact-address repeats, repeated blocks at different byte offsets, and any adjacent-address boundary concerns. Decide which pairs compete for eligible sets in D and A, and which may remain simultaneously resident in F. Write a hypothesis about which organization will have more hits for this specific sequence and explain what could disprove it. Do not assume a universal monotonic improvement from more ways: use the actual placement rules and trace order. Equal data capacity does not imply equal hit rate; locality does not guarantee residency.

### C2. Three independently calculated prediction ledgers

Use the mapping equations from lesson 08 and learning-notes section 6.1; derive them yourself. For each of the twelve requests, calculate the block, offset, set and tag and reconstruct the original address. Start each organization with all ways invalid. Use a separate sheet for D, A and F. Record selected set before lookup and all sets after the request, hit/miss decision, valid victim and running totals. Explain recency changes and why the first visit to each block must miss in a cold run. Do not consult reference answers.

A completed prediction is a theoretical statement. Sign/date the three records or save a separate immutable copy before any operational run. A prediction may be wrong; preserving it makes diagnosis possible. Hide it during actual execution.

### Blank ledger template (copy six times)

Use three copies for prediction and three separate copies for operational observation. Use stable set-number order for the state column. `[]` means no valid resident; use `—` when no valid block was evicted. Include the complete state even when an unaffected set does not change. Use the header on every copy.

```text
Fixture/version: I / 1.0
Ordered addresses and radix: ____________________
Configuration: D / A / F; S: ____; W: ____; C: ____; L: ____
Record type: predicted / simulator observation
Date/time: ____; route and version: ____; cold reset evidence: ____
All ways invalid? ____; H=M=0? ____; exact LRU? ____
Single-byte reads only? ____; assumptions/exclusions: ____
Evidence reference: ____; observer/learner label (nonidentifying): ____
```

| Step | Address (dec) | b | o | i | t | Selected set before | H/M | Victim block | All sets after (MRU→LRU) | Running H/M |
|---:|---:|---|---|---|---|---|---|---|---|---|
| 1 | 8 | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ |
| 2 | 9 | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ |
| 3 | 24 | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ |
| 4 | 8 | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ |
| 5 | 24 | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ |
| 6 | 12 | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ |
| 7 | 28 | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ |
| 8 | 12 | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ |
| 9 | 29 | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ |
| 10 | 8 | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ |
| 11 | 9 | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ |
| 12 | 24 | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ |


## 7. Part D — Independently execute all three configurations

An independent operational run is required for D, A **and F**. Use either of the two approved routes. F is mandatory here even though it was optional as an operational run in the guided laboratory. Do not substitute a copied theoretical table for an actual operational simulation. Record each configuration's actual reset, tool/version or route and stepwise results. No requirement to use both routes if one works.

### D1. Route A: byte-addressed browser simulation (optional)

Use the exact [University of Michigan EECS 370 Cache Simulator](https://vhosts.eecs.umich.edu/370simulators/cache/simulator.html), if available and permitted. Read the page's help and complete the compatibility preflight in [Labs/README.md](README.md) if not already confirmed for your environment. Its documentation describes 512 B byte-addressed memory, load syntax, block-size/set/blocks-per-set selectors and LRU. If exact choices, byte interpretation, cold reset or state display cannot be established, record the mismatch and use route B. Do not change model M to accommodate the tool. No login, upload of private data, installation or permission escalation is needed.

Use the documented `ld` input, one request per step:

```text
ld 8
ld 9
ld 24
ld 8
ld 24
ld 12
ld 28
ld 12
ld 29
ld 8
ld 9
ld 24
```

Configure D (4 B block, 4 sets, 1 block per set); verify that data capacity is 16 B. Verify the input, confirm invalid entries and zero counters, step once per request, and record the actual state and H/M. Use documented colors and hover details if they help, but do not invent recency or display values. Derive an unshown field from recorded address/entries and label it derived. Repeat from a verified cold state for A (2 sets, 2 blocks/set) and F (1 set, 4 blocks/set), always 4 B lines. Do not carry state or counters forward. If a run is interrupted, start it again from cold and preserve the incomplete log as such.

### D2. Route B: actual paper-card or editable-grid simulation (fully valid)

Prepare four empty cards (or four writable slots). Group them by set for the configuration being run, and create a blank state sheet. The tokens represent block IDs and their validity; there is no actual data read. A paper run has a different physical record from your frozen prediction sheet. Keep the latter closed.

For each request, determine its block and eligible set using the model. Inspect that set's live cards. On a match, record a hit and promote the card to the MRU end. Otherwise record a miss, use an empty card when available or remove the LRU card of the selected set and record its block ID as victim; place the new block at the MRU end. Record the live pre-state, action, full post-state and counters as you actually move the tokens. Do not copy the reference or prediction results. A typed transcription of a real paper log is allowed; label the route and preserve the original if possible. An editable grid qualifies when you enact each update and capture each row independently. It is not enough to generate the predicted answers in a spreadsheet and relabel them as observations.

Cold-state layouts (each dot is one invalid way, not a data byte):

```text
D: set 0 [.]   A: set 0 [. .]   F: set 0 [. . . .]
   set 1 [.]      set 1 [. .]
   set 2 [.]
   set 3 [.]
```

Recreate the cards and clear every counter before changing configurations. Execute the full fixture separately for all three organizations, with date/time and route labels. Keep MRU→LRU order visible in each selected set. If you do not physically move cards or enact an editable live state, mark the operational gate pending instead of claiming a run.

### D3. Evidence integrity and reset checks

Before each run, record a cold-state snapshot or a written assertion supported by the actual reset. At each row, record whether the action was derived or observed; ensure `running H + running M = step`. After twelve steps, freeze that run's log before looking at a prediction sheet or key. If a browser run is incompatible, preserve its limitations, switch to paper and perform a new cold run; do not mix incompatible state histories. A local handwritten ledger needs no screenshot, but it must document the live transitions.

## 8. Part E — Metrics, miss categories and engineering interpretation

### E1. Calculate separately from each completed run

For D, A and F calculate total requests N, hit and miss counts H and M, exact hit and miss fractions, percentages rounded only for presentation, valid evictions, line fills and fill bytes. Each miss fills one 4 B line in this read-only model. Distinguish requests (one byte each) from fill volume at this one modeled cache boundary. There is no write traffic in this experiment. Note that the number of distinct requested bytes is not the same as total requested bytes or the amount filled. The counter invariant is `H + M = N`; the filled-byte count is `M × L`. Do not infer actual bus transactions or real elapsed time.

Use the module's three-category convention: a first reference to a block that misses is compulsory. A subsequent miss in a target cache is capacity under this teaching convention if the equal-capacity F exact-LRU reference also misses at that same row; otherwise it is conflict. Hits are not miss categories. Classify every miss in your target traces, compare counts and explain how equal capacity and different mapping can produce distinct outcomes. Use the complete independent F run, not a guessed global working-set count. This is the declared comparative model, not a hardware PMU classification standard.

### E2. Synthetic timing case for D and A only

Assume fixed hit/lookup time h = 2 ns and **additional** miss penalty p = 40 ns. Use the single-level serial model from lesson 10. Derive AMAT for D and A using `h + (M/N) × p`; verify by computing the weighted hit path and total miss path. Preserve exact fractions first; round decimal ns to two places for reporting. The miss path includes lookup, so do not use 40 ns as total miss duration. Treat all timing parameters as synthetic inputs. Do not calculate actual execution time, real cache latency, or claim speedup from AMAT alone. No timing value is prescribed for F in this exercise.

### E3. Summary sheets (one predicted, one operational)

| Config | N | H | M | H/N exact | M/N exact | Hit % | Miss % | Valid evictions | Fills | Fill bytes | Synthetic AMAT (D/A) |
|---|---|---|---|---|---|---|---|---|---|---|---|
| D | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ |
| A | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ |
| F | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | Not required |

| Config | Compulsory | Conflict | Capacity | Sum = misses? | Evidence / explanation |
|---|---|---|---|---|---|
| D | ___ | ___ | ___ | ___ | ___ |
| A | ___ | ___ | ___ | ___ | ___ |
| F | ___ | ___ | ___ | ___ | ___ |

Answer in your own words before opening the key:

1. Which accesses show same-line spatial reuse? Which show temporal reuse? Which local patterns fail to produce a hit, and why?
2. Which blocks compete for each D set? How does A redistribute or retain them? Why do unused entries in another set not rescue a direct-mapped conflict?
3. Does A improve this particular trace at equal capacity? What evidence supports your claim? Why does the result not generalize to every workload or prove lower hardware execution time?
4. How do the modeled fill traffic and synthetic AMAT change? How do they differ from achieved DRAM bandwidth and whole-application latency?
5. Explain one downstream application: for example, why a data pipeline or ML tensor traversal may benefit from locality, or why memory-placement assumptions must be established before optimizing inference. Include one trade-off and a statement about what cannot be concluded from I.

## 9. Part F — Reconciliation, first-divergence diagnosis and retesting

### F1. Compare independent records before consulting the key

Place the prediction and the genuine operational log side by side. Check initial conditions and exact request order first. Compare each row in order: byte address, block and offset, set and tag, reconstruction, selected-set pre-state, valid match, H/M, victim, recency, all sets after, running counts and then final metrics. The first mismatch is more informative than a different final total. An equal final H count does not prove the same sequence or state.

| Verification question | Record |
|---|---|
| Same fixture, radix, order and request width? | ___ |
| Same S/W/L/C and exact LRU policy? | ___ |
| Cold invalid state and zero counters? | ___ |
| First divergent row, field and pre-state (or none found)? | ___ |
| Independent reconstruction checks completed? | ___ |
| Corrected calculation or procedure? | ___ |
| Preserved original and corrected records? | ___ |

For every row, reconstruct the byte address from tag, set, line size and offset. Ensure the number of valid residents never exceeds W per set, every resident maps to its set, no duplicate block occurs within a set, and only a selected full set can produce a valid victim. A hit must preserve the resident membership while updating exact recency. These checks catch mistakes even if two erroneous counts happen to cancel each other.

### F2. Required controlled paper error comparison

This is a **deliberate synthetic error**, separate from your original run. Never tamper with actual evidence. Use a new short paper sheet starting with cold D and a single read of byte address 24. Enact one error-free operation, then create a separate deliberately flawed prediction that labels the read a hit even though the selected set is initially invalid. Record both. Identify the first divergent row and field, the pre-state that proves the hit cannot occur, and how the wrong label would corrupt later counters/state. Correct the erroneous procedure, reset and rerun this isolated example. The example is not an additional assessed fixture and must not be passed off as a real learner mistake or hardware error. Its purpose is to demonstrate diagnosis, not to trick a real tool.

If your actual I records differ, separately record the real discrepancy. If there are no real discrepancies, explicitly record that none were found and use the controlled example to meet the correction exercise. Do not invent a genuine error just to fill the report.

### F3. Discrepancy and corrective-retest sheet

| Field | Learner entry |
|---|---|
| Record type (genuine mismatch / deliberate synthetic error) | ___ |
| Configuration and source record | ___ |
| First divergent row and field | ___ |
| Expected/predicted value and actual value | ___ |
| Validated pre-state and mapping | ___ |
| Root cause or unresolved uncertainty | ___ |
| Correction performed | ___ |
| Cold rerun input and date | ___ |
| Retest evidence path and result | ___ |
| Reviewer decision or self-check status | ___ |

### F4. Troubleshooting guidance (use after independent attempt)

| Symptom | Check and corrective action |
|---|---|
| Same-block requests unexpectedly use different block IDs | Recalculate quotient/remainder with 4 B lines and decimal addresses. |
| Same block appears in multiple sets | Check set index using the current S and compare tag with validity. |
| Empty fill recorded as eviction | Re-examine the selected set's valid-entry count before lookup. |
| Hit ignored in recency ordering | Promote the hit block to MRU; distinguish LRU from FIFO. |
| F uses index bits | F has one set, index numerically 0, no index field bits. |
| Counts start above zero | Clear all cache state and counters; preserve incomplete run and restart. |
| Derived row and browser display differ | Check exact model compatibility; if unknown, document and execute paper route. |
| DDR5 result is unexpectedly doubled | Check whether the stated MT/s or aggregate subchannel width has been counted twice. |
| Layout stride equals only payload | Account for internal padding and round record size to record alignment. |
| AMAT uses 40 ns total miss time | Review definition of additional penalty and check weighted path. |
| Host ECC or topology not reported | Mark unknown; do not infer absence or alter settings. |

Once the independent attempt and comparison are recorded, consult section 11. If any answer differs, identify the exact first divergent row or arithmetic step, explain the cause, correct it, then perform a fresh cold test. Do not discard the first attempt. A repeat of I after reading its key is useful practice but not fresh independent evidence by itself.

### F5. Fresh independent reproduction if needed

Ask a reviewer to choose a new bounded sequence (for example, twelve decimal byte reads in 0–511, with same-line adjacency, at least one repeat, blocks competing for a set and ideally a capacity-pressure example). Keep model M, the configuration dimensions and the evidence contract fixed. The reviewer should independently compute the expected trace and hold it until the learner records predictions and operational D/A/F runs. For missed non-trace calculations, request a new address width, stipulated module/transfer-width case or fictional record layout at a suitable aligned base, with comparable difficulty. Do not reuse G, I, P1, P2 or T as a supposedly unseen retest. If no reviewer is available, keep fresh work and its reference check clearly labeled; do not assert an independent reviewer approved it. Without fresh reproducible evidence of corrected reasoning, the score remains partial or guided. Do not generate a new official curriculum fixture or alter the roadmap's project/final assessment inputs.

## 10. Technical deliverables, completion gates and workbook handoff

Submit a concise report with evidence attached or referenced. It can be plain text or a notebook. The deliverables are not additional instructional files and no software project or formal benchmarking is required.

| Deliverable | Required evidence / acceptance condition |
|---|---|
| Admission and provenance | Guided lab and discrepancy resolution recorded; approved route; safe, redacted or synthetic sources |
| Independent hierarchy | Fresh diagram and roles, volatility, optional L3, controller and OS/I/O boundary; missing spec explained |
| B1 address space | Correct range, capacity and units; independent from physical RAM |
| S1 calculation | Correct installed capacity, both equivalent bandwidth methods, rate and ECC caveats |
| B3 layout | Correct aligned byte grid, padding, stride, second record and field address |
| I prediction | Three complete pre-run ledgers, D/A/F, frozen before execution |
| I operational | Three independently executed cold runs with complete live state, victims, recency and counters |
| Metrics and reasoning | Counts, rates, fill bytes and classification for each; synthetic AMAT for D/A; bounded locality explanation |
| Verification | Full row comparison, genuine discrepancy or explicit none, controlled error and correction, fresh retest where needed |
| Report and sources | Clear purpose, tools/config, assumptions, predictions, observed model logs, comparison, interpretation, source list, at least one limitation and mistake/correction test |

### Short report template

```text
Independent laboratory I — date / status: __________
Purpose and scope:
Prerequisites and safety admission:
Inventory source / missing properties / evidence classes:
Fresh memory hierarchy diagram and explanation:
S1 and abstract model calculations (with units and assumptions):
Record layout and stride:
Model M configuration and fixture I input:
Pre-run hypotheses and prediction references D/A/F:
Actual operational route, reset and observed ledger references D/A/F:
Counts, rates, line fills, valid evictions and modeled AMAT:
Reference comparison and locality / conflict / capacity interpretation:
First divergence, mistake or controlled error, correction and retest:
Engineering application, trade-off and at least one limitation:
Sources (ID/title, relevant section, version or access date):
Safety and evidence-integrity review:
Score/status and fresh-reproduction record:
```

Record sources in the learning-notes source register. Necessary operational documentation is linked in the lab README and the browser instructions above. Record the version or access date of any source you actually used, not a date borrowed from an answer. No measured performance is required or claimed by this exercise. Include missing observations with reasons; a synthetic or paper route is legitimate when clearly labeled.

### Evaluation and mastery

Use the inherited scale: 0 = cannot explain/perform or incorrect/missing evidence on an assessed attempt; 1 = partial or guided; 2 = independently correct, explained and reproducibly verified. `Not assessed` is distinct from 0. Score 2 is eligible only if every required component above is independently correct and reproducible without answers, all three operational runs occurred and both vetoes pass. A guided correction alone establishes at most 1; a fresh equivalent reproduction is needed after key exposure or failed independent work. There is no new percentage or average that overrides these gates.

| Gate | Status (not pre-filled) | Evidence or gap |
|---|---|---|
| Guided prerequisite and independent attempt | ___ | ___ |
| Hierarchy and S1/layout/address calculations | ___ | ___ |
| Independent prediction and operational D | ___ | ___ |
| Independent prediction and operational A | ___ | ___ |
| Independent prediction and operational F | ___ | ___ |
| Metrics, explanation and comparison | ___ | ___ |
| Error diagnosis and corrective retest | ___ | ___ |
| Reproduction without answers | ___ | ___ |
| Safety veto (pass/fail/pending) | ___ | ___ |
| Evidence-integrity veto (pass/fail/pending) | ___ | ___ |
| Independent laboratory score/status | ___ | ___ |

Unsafe procedure or fabricated observation vetoes completion regardless of numerical correctness. Missing browser access is not a blocker if the paper route is actually executed and recorded. Missing genuine operational evidence leaves the practical gate pending. Keep original and retest scores separately. Update workbook sections 6.1 (trace), 7 and 7.1 (architecture/calculations), 9 (correction), 10 (sources), 11 (lab record) and 12 (competency/gates). Do not assign overall module mastery from this laboratory; formative practice, assessed project and fresh final mastery remain separate requirements.

---

## 11. Verification reference — open only after prediction and execution

**STOP if your independent records are incomplete.** This entire section is a reference-model answer key, not learner observations. Ideally, have a reviewer retain it until the learner has completed sections 1–10 through the comparison. When using this key, preserve your own logs and reconcile differences; do not replace them with the tables below. The examples do not establish real hardware behavior.

### 11.1 Hierarchy reference checks

Your own drawing need not match the reference's layout. It should show the following conceptual relationships, with implementation-specific topology explicitly qualified:

```text
CPU register operands / execution           instruction fetch
             |                                       |
        data request                         instruction cache path
             |                                       |
        L1D (or unified cache)               L1I (if split)
             +-------------> further cache(s) <------+
                              L2, optional L3
                                     |
                            interconnect / controller
                                     |
                                  DRAM
                                     ^
                          software + OS / I/O path
                                     |
                         persistent storage medium
```

The register-only operation need not fetch an architectural data operand from main memory. A load may hit a cache; not every request reaches DRAM. Caches may be shared or private, and actual data can be supplied by other mechanisms not modeled here. The storage path is conceptual: it involves software and I/O and is not a serial cache-fill step. Registers, ordinary SRAM caches and DRAM are volatile; SSD storage media are nonvolatile, subject to durability and failure limitations. The hierarchy can be correctly drawn with unknown sizes. S1 does not establish cache capacities, visible NUMA topology or installed storage. One valid missing-property explanation is: S1 does not state controller-supported and enabled system-level ECC or host reporting, and DDR5 on-die ECC is not sufficient to infer those properties.

### 11.2 Abstract capacity and S1 reference calculations

**20-bit byte-address model (not S1 hardware address width):**

```text
Number of addresses = 2^20 = 1,048,576
First address        = 0 = 0x00000
Last address         = 2^20 - 1 = 1,048,575 = 0xFFFFF
Capacity             = 1,048,576 × 1 B = 1,048,576 B = 1 MiB
Inclusive check      = 1,048,575 - 0 + 1 = 1,048,576
```

The size of a mathematical address space does not tell us how much physical RAM is present. The 20-bit width is independent of S1 and M. It would be a mistake to infer a 20-bit CPU memory interface or to use this limit for S1's installed capacity.

**S1 installed capacity:** `2 × 16 GiB = 32 GiB = 32 × 2^30 B = 34,359,738,368 B`. Usable/available RAM is unspecified and may be less than installed capacity depending on reservations and operating conditions.

**S1 ideal peak payload bandwidth:**

```text
Effective transfers per second per active path = 4800 × 10^6
Aggregate method:
  64 payload bits / 8 = 8 bytes per transfer per aggregate path
  4800 × 10^6 × 8 × 2 = 76,800,000,000 B/s = 76.8 GB/s
Subchannel method:
  32 payload bits / 8 = 4 bytes per transfer per subchannel
  4800 × 10^6 × 4 × 4 = 76,800,000,000 B/s = 76.8 GB/s
Width check: 2 × 64 = 4 × 32 = 128 aggregate payload bits
```

Both methods describe the same physical payload-width assumption and must not be multiplied together. The stated transfer rate is already effective, not a raw clock frequency. In the simplified DDR interface explanation, 4800 MT/s corresponds to a 2400 MHz data clock; reports may label rates differently, and a configured speed can be lower than a rated or supported rate. The peak is calculated for the stipulated active paths and does not establish achieved or simultaneous full-rate bidirectional throughput. Real performance depends on scheduling, refresh, read/write mix, contention, locality and other bottlenecks. Check bits are not user-data width. On-die ECC protects internal device data under specified conditions; it does not by itself establish system-level ECC coverage, enablement or reporting.

### 11.3 Record-layout reference at base 80

| Field | Size B | Alignment B | Offset | Absolute address range |
|---|---:|---:|---:|---:|
| A | 2 | 2 | 0 | 80–81 |
| B | 1 | 1 | 2 | 82 |
| Internal padding | 1 | — | 3 | 83 |
| C | 4 | 4 | 4 | 84–87 |

```text
Offset:      0  1  2  3  4  5  6  7
Address:    80 81 82 83 84 85 86 87
Contents:    A  A  B  P  C  C  C  C
Next record starts at 88 (C at 92–95).
```

The required maximum field alignment is 4 B. Base 80 satisfies it. After placing A and B, offset 3 must round up to 4 for C. The end-exclusive offset is 8, already a multiple of 4. Payload = 2 + 1 + 4 = 7 B; internal padding = 1 B; tail padding = 0 B; total = 8 B. The second record starts at 80 + 8 = 88; its C field begins at 88 + 4 = 92 and occupies 92–95. Both base addresses satisfy 4-byte alignment. Within each modeled record the byte ranges are contiguous, but a virtual contiguous array need not correspond to contiguous physical pages. This calculation is not a compiler observation.

### 11.4 Complete reference ledgers for fixture I

The following tables are expected reference-model outputs. The selected-set state before the request and all sets after it are given as lists of block IDs in MRU→LRU order, with set numbers in order. `—` means no valid eviction. All start cold. Classification is given for misses only. For example, `[x, y]` means block x is MRU and y is LRU; it is not a numbered physical way layout. Full state is required in the learner's operational evidence even if the interface only displays the affected set. The exact fixture and original reference rows have not been changed.

#### Configuration D — 4 set(s), 1 way(s)

| Step | Address | b | o | i | t | Selected set before | H/M | Victim | All sets after (MRU→LRU) | Running H/M | Miss category |
|---:|---:|---:|---:|---:|---:|---|---|---|---|---|---|
| 1 | 8 | 2 | 0 | 2 | 0 | [] | M | — | 0:[]; 1:[]; 2:[2]; 3:[] | 0/1 | compulsory |
| 2 | 9 | 2 | 1 | 2 | 0 | [2] | H | — | 0:[]; 1:[]; 2:[2]; 3:[] | 1/1 | — |
| 3 | 24 | 6 | 0 | 2 | 1 | [2] | M | 2 | 0:[]; 1:[]; 2:[6]; 3:[] | 1/2 | compulsory |
| 4 | 8 | 2 | 0 | 2 | 0 | [6] | M | 6 | 0:[]; 1:[]; 2:[2]; 3:[] | 1/3 | conflict |
| 5 | 24 | 6 | 0 | 2 | 1 | [2] | M | 2 | 0:[]; 1:[]; 2:[6]; 3:[] | 1/4 | conflict |
| 6 | 12 | 3 | 0 | 3 | 0 | [] | M | — | 0:[]; 1:[]; 2:[6]; 3:[3] | 1/5 | compulsory |
| 7 | 28 | 7 | 0 | 3 | 1 | [3] | M | 3 | 0:[]; 1:[]; 2:[6]; 3:[7] | 1/6 | compulsory |
| 8 | 12 | 3 | 0 | 3 | 0 | [7] | M | 7 | 0:[]; 1:[]; 2:[6]; 3:[3] | 1/7 | conflict |
| 9 | 29 | 7 | 1 | 3 | 1 | [3] | M | 3 | 0:[]; 1:[]; 2:[6]; 3:[7] | 1/8 | conflict |
| 10 | 8 | 2 | 0 | 2 | 0 | [6] | M | 6 | 0:[]; 1:[]; 2:[2]; 3:[7] | 1/9 | conflict |
| 11 | 9 | 2 | 1 | 2 | 0 | [2] | H | — | 0:[]; 1:[]; 2:[2]; 3:[7] | 2/9 | — |
| 12 | 24 | 6 | 0 | 2 | 1 | [2] | M | 2 | 0:[]; 1:[]; 2:[6]; 3:[7] | 2/10 | conflict |

#### Configuration A — 2 set(s), 2 way(s)

| Step | Address | b | o | i | t | Selected set before | H/M | Victim | All sets after (MRU→LRU) | Running H/M | Miss category |
|---:|---:|---:|---:|---:|---:|---|---|---|---|---|---|
| 1 | 8 | 2 | 0 | 0 | 1 | [] | M | — | 0:[2]; 1:[] | 0/1 | compulsory |
| 2 | 9 | 2 | 1 | 0 | 1 | [2] | H | — | 0:[2]; 1:[] | 1/1 | — |
| 3 | 24 | 6 | 0 | 0 | 3 | [2] | M | — | 0:[6, 2]; 1:[] | 1/2 | compulsory |
| 4 | 8 | 2 | 0 | 0 | 1 | [6, 2] | H | — | 0:[2, 6]; 1:[] | 2/2 | — |
| 5 | 24 | 6 | 0 | 0 | 3 | [2, 6] | H | — | 0:[6, 2]; 1:[] | 3/2 | — |
| 6 | 12 | 3 | 0 | 1 | 1 | [] | M | — | 0:[6, 2]; 1:[3] | 3/3 | compulsory |
| 7 | 28 | 7 | 0 | 1 | 3 | [3] | M | — | 0:[6, 2]; 1:[7, 3] | 3/4 | compulsory |
| 8 | 12 | 3 | 0 | 1 | 1 | [7, 3] | H | — | 0:[6, 2]; 1:[3, 7] | 4/4 | — |
| 9 | 29 | 7 | 1 | 1 | 3 | [3, 7] | H | — | 0:[6, 2]; 1:[7, 3] | 5/4 | — |
| 10 | 8 | 2 | 0 | 0 | 1 | [6, 2] | H | — | 0:[2, 6]; 1:[7, 3] | 6/4 | — |
| 11 | 9 | 2 | 1 | 0 | 1 | [2, 6] | H | — | 0:[2, 6]; 1:[7, 3] | 7/4 | — |
| 12 | 24 | 6 | 0 | 0 | 3 | [2, 6] | H | — | 0:[6, 2]; 1:[7, 3] | 8/4 | — |

#### Configuration F — 1 set(s), 4 way(s)

| Step | Address | b | o | i | t | Selected set before | H/M | Victim | All sets after (MRU→LRU) | Running H/M | Miss category |
|---:|---:|---:|---:|---:|---:|---|---|---|---|---|---|
| 1 | 8 | 2 | 0 | 0 | 2 | [] | M | — | 0:[2] | 0/1 | compulsory |
| 2 | 9 | 2 | 1 | 0 | 2 | [2] | H | — | 0:[2] | 1/1 | — |
| 3 | 24 | 6 | 0 | 0 | 6 | [2] | M | — | 0:[6, 2] | 1/2 | compulsory |
| 4 | 8 | 2 | 0 | 0 | 2 | [6, 2] | H | — | 0:[2, 6] | 2/2 | — |
| 5 | 24 | 6 | 0 | 0 | 6 | [2, 6] | H | — | 0:[6, 2] | 3/2 | — |
| 6 | 12 | 3 | 0 | 0 | 3 | [6, 2] | M | — | 0:[3, 6, 2] | 3/3 | compulsory |
| 7 | 28 | 7 | 0 | 0 | 7 | [3, 6, 2] | M | — | 0:[7, 3, 6, 2] | 3/4 | compulsory |
| 8 | 12 | 3 | 0 | 0 | 3 | [7, 3, 6, 2] | H | — | 0:[3, 7, 6, 2] | 4/4 | — |
| 9 | 29 | 7 | 1 | 0 | 7 | [3, 7, 6, 2] | H | — | 0:[7, 3, 6, 2] | 5/4 | — |
| 10 | 8 | 2 | 0 | 0 | 2 | [7, 3, 6, 2] | H | — | 0:[2, 7, 3, 6] | 6/4 | — |
| 11 | 9 | 2 | 1 | 0 | 2 | [2, 7, 3, 6] | H | — | 0:[2, 7, 3, 6] | 7/4 | — |
| 12 | 24 | 6 | 0 | 0 | 6 | [2, 7, 3, 6] | H | — | 0:[6, 2, 7, 3] | 8/4 | — |

### 11.5 Metrics and interpretation

| Configuration | N | H | M | Hit fraction | Miss fraction | Hit rate | Miss rate | Valid evictions | Fills | Fill bytes |
|---|---:|---:|---:|---|---|---:|---:|---:|---:|---:|
| D | 12 | 2 | 10 | 1/6 | 5/6 | 16.67% | 83.33% | 8 | 10 | 40 B |
| A | 12 | 8 | 4 | 2/3 | 1/3 | 66.67% | 33.33% | 0 | 4 | 16 B |
| F | 12 | 8 | 4 | 2/3 | 1/3 | 66.67% | 33.33% | 0 | 4 | 16 B |

| Configuration | Compulsory | Conflict | Capacity | Sum of misses |
|---|---:|---:|---:|---:|
| D | 4 | 6 | 0 | 10 |
| A | 4 | 0 | 0 | 4 |
| F | 4 | 0 | 0 | 4 |

**Why:** The four distinct blocks are 2 (8–11), 6 (24–27), 3 (12–15) and 7 (28–31). First references occur at steps 1, 3, 6 and 7. Addresses 8 and 9 demonstrate within-line spatial reuse, and the repeated references to 8, 24 and 12 demonstrate temporal reuse. At step 9, address 29 is adjacent to the earlier address 28 and is in block 7; nevertheless D misses because step 8 installed block 3 in the same sole eligible slot. A and F retain block 7, so they hit. At step 11 address 9 follows 8 and all three hit. Address 9 is not a different block merely because its offset differs. The repeated 24 at step 12 conflicts in D after block 2 was installed at step 10.

D maps blocks 2 and 6 to set 2, blocks 3 and 7 to set 3. Sets 0 and 1 remain unused even though other sets experience repeated conflicts. A maps the first pair to set 0 and second pair to set 1, with two ways available per pair. F can retain all four blocks in its only set. No configuration has capacity misses under the specified equal-capacity F-LRU convention in I. D misses at steps 4, 5, 8, 9, 10 and 12 are conflict misses because F hits at those same rows. A and F differ in recency scope even when their aggregate counts agree.

The requested payload is 12 bytes across all twelve reads; there are six distinct byte addresses (8, 9, 24, 12, 28, 29). Fill bytes differ because the cache fetches blocks on misses and may fetch the same block more than once. Relative to D, A has six additional hits, six fewer misses and 24 fewer fill bytes. Its hit rate improves by 50 percentage points (2/3 − 1/6 = 1/2), not merely a 50% relative increase. The modeled fill volume drops by 24/40 = 60%. These are specific to the trace and teaching model. No physical bandwidth or runtime was measured. Equal capacity is held constant; associativity, not RAM capacity, changes the placements. Larger associativity can also cost extra lookup logic and change timing, and a different set mapping can sometimes reduce hits for another trace.

**Synthetic AMAT** (h = 2 ns, additional penalty = 40 ns):

```text
D: 2 + (10/12) × 40 = 106/3 ns ≈ 35.33 ns
   independent weighted check: (2 × 2 + 10 × 42)/12 = 424/12 = 106/3 ns
A: 2 + (4/12) × 40 = 46/3 ns ≈ 15.33 ns
   independent weighted check: (8 × 2 + 4 × 42)/12 = 184/12 = 46/3 ns
Difference = (106 - 46)/3 ns = 20 ns
```

The times are modeled averages under equal hit time and penalty assumptions, not actual processor measurements. The additional penalty is incurred after the initial lookup. Do not extrapolate the difference to an application without a validated workload and timing model.

### 11.6 Controlled error reference

For an isolated cold D read of address 24, block = 6, offset = 0, set = 2, tag = 1. The selected set begins empty, so it cannot contain a valid matching tag. The correct action is a miss, invalid fill with no valid victim, set 2 becomes `[6]`, running H/M = 0/1. A deliberate incorrect entry of H is already wrong at the first row (hit/miss decision); if used to avoid filling, the post-state would also be wrong. Do not continue a corrupted trace. Record the mismatch and rerun from cold. This checks the error diagnosis; it is not evidence of your actual card movement or browser run.

## 12. After the laboratory

Use the key only to verify, not to create a retroactive prediction or operational log. Complete any required fresh reproduction with a reviewer-held answer where feasible, update the learning-notes workbook and record separate original and retest status. If all prescribed evidence is independently correct and both vetoes pass, mark the independent laboratory competency at score 2. If any required evidence is missing, mark its status accurately and resolve it before advancing. No new official curriculum files have been prescribed here.

Next scheduled instructional file: `practice-questions.md` (root of this module). It provides the separate formative review of all thirteen lessons. The project and final mastery assessment follow in the roadmap's specified order.
