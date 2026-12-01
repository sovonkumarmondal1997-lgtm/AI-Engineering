# Labs — Memory Architecture and Hierarchy

**Module:** `05-Memory-Architecture-and-Hierarchy/`  
**Category:** `C02-Computer Hardware and Processor Architecture/`  
**Version:** 1.0 — instructional baseline  
**Purpose:** Laboratory orientation, safe environment admission, common simulation contract, reproducible evidence and progression gates.

This is the laboratory entry guide, not the root module README, a completed lab report, or the project acceptance rubric. Read the [module README](../README.md) and use the [learning-notes workbook](../learning-notes.md) alongside it. Complete the two laboratory exercises in their prescribed order. No programming, dedicated server, paid service, hardware purchase or hardware modification is necessary.

## 1. Purpose and practical learning outcomes

In the theory lessons you learned how addresses identify bytes, why a CPU uses several levels of memory, how cache lines and placement affect reuse, and how memory performance and reliability depend on architectural assumptions. In the laboratory phase you will turn those concepts into evidence. You will construct a memory hierarchy diagram from known specifications, make a prediction about a small access sequence, execute a separate operational model, compare the states and explain any discrepancy.

A good engineer does not infer that an application is slow because a computer has little RAM, or that a cache is efficient because it has more ways. The claim needs a defined metric, configuration, workload and evidence. In these exercises you can establish exactly what happens in a small mathematical cache model; you cannot establish real application latency or real hardware cache behavior from that model alone.

By the end of the two labs you should independently be able to:

- Identify CPU registers, cache levels, controller, DRAM main memory and persistent storage; distinguish volatile working state from persistent storage and durability.
- Interpret memory capacities, address width, data width, effective transfer rates and channel configuration, preserving units and scope.
- Compute line boundaries, block numbers, offsets, sets and tags; explain valid bits and replacement order.
- Predict spatial and temporal reuse, compare direct-mapped, two-way and fully associative organizations at equal data capacity, and calculate hits, misses, rates and modeled fill traffic.
- Perform a separate operational run using the same inputs and assumptions, preserve state transitions, and diagnose the first differing row rather than matching a final count by chance.
- Apply capacity, theoretical bandwidth, AMAT and record-layout calculations to supplied cases. Explain controller locality and ECC limitations without inferring unknown hardware properties.
- Produce a concise report with provenance, limitations, corrections and evidence suitable for later project review.

The labs do not teach hardware configuration, real cache benchmarking, DRAM timing adjustment, concurrent programming, physical memory access or ECC fault injection. Those activities are outside the admitted environment. Introductory theory from lessons 09 and 12–13 informs interpretation; the required cache runs remain read-only model M, not the write model W.

## 2. Navigation and order

| Order | File | Role |
|---:|---|---|
| 1 | `Labs/README.md` (this file) | Admit environment, verify prerequisites, prepare ledger and understand common model. |
| 2 | [01-map-memory-hierarchy-and-predict-locality-guided-lab.md](01-map-memory-hierarchy-and-predict-locality-guided-lab.md) | Guided lab G: inventory or S0; diagram, calculations, separate D and A runs; F optional. |
| 3 | [02-independent-practice-and-evidence.md](02-independent-practice-and-evidence.md) | Independent lab I: fresh hierarchy explanation, S1, record layout, mandatory D/A/F runs, reconciliation and report. |
| 4 | [practice-questions.md](../practice-questions.md) | Formative review of all thirteen lessons; correct every gap and retest. |
| 5 | [Projects/README.md](../Projects/README.md) | Project orientation, assessed work and rubric navigation. |
| 6 | [module-review-and-mastery-check.md](../module-review-and-mastery-check.md) | Fresh knowledge and practical assessment, including fixture T, after the project is accepted. |

The links to later files are prescribed navigation targets. If a scheduled file has not yet been delivered, wait for its development rather than creating a substitute or changing its name. The two lab prompts hold the task instructions and their separated verification material. Do not read the roadmap reference tables or subsequent answer sections before completing predictions and operational logs.

```text
Prior readiness + lessons 01–13 (at least guided)
                        |
            Safety and environment admission
                        |
           Guided G: inventory + D and A runs
                        |
       Reconcile required runs (optional F)
                        |
                  G completion
                        |
     Independent I: S1 + fresh D, A and F runs
                        |
       Formative review and fresh remediation
                        |
        Assessed project (P1/P2, rubric)
                        |
       Fresh knowledge + operational fixture T
                        |
                  Module exit gate
```

For planning, the roadmap allocates approximately 5–8 focused hours to guided lab, independent lab and formative practice together; the guided lab suggests two sessions of roughly 1–2 hours each. These are estimates, not a time limit or a criterion for passing. Use shorter sessions if accuracy declines. Preserve the work and restart from a known model state when returning.

## 3. Prerequisites and admission diagnostic

The fifteen preceding files (root README, workbook and lessons 01–13) provide the learning sequence. File delivery is not evidence that you learned the content. Before the labs, complete each of the thirteen theoretical lessons at least at guided level and record its current competency in workbook section 12. Revisit weak topics using the links below.

| Prior learning | Required knowledge for the lab | Revisit |
|---|---|---|
| Modules 00–04 | Safe lab habits, computer components, units/bases, registers, decoder/state, CPU loads and stores | Actual preceding study records; module README section 3 |
| 01 | Addressability, address range, byte values | [Addresses](../01-memory-addresses-address-space-and-addressability.md) |
| 02–04 | Hierarchy, retention, SRAM versus DRAM, refresh | [Hierarchy](../02-registers-cache-ram-and-secondary-storage-hierarchy.md), [Volatility](../03-volatile-versus-nonvolatile-memory.md), [Cells](../04-sram-dram-and-memory-refresh.md) |
| 05 | Capacity, channels, DIMMs, MT/s, peak bandwidth | [Capacity and bandwidth](../05-ram-capacity-memory-channels-and-bandwidth.md) |
| 06–08 | Blocks, locality, hit/miss counts, mapping, LRU | [Cache lines](../06-cache-lines-and-spatial-temporal-locality.md), [Cache levels](../07-l1-l2-l3-cache-and-cache-hits-misses.md), [Mapping](../08-cache-mapping-associativity-and-eviction-intuition.md) |
| 09 | Allocation and propagation, dirty data, coherence versus ordering | [Write policies](../09-write-through-write-back-and-cache-coherence-intuition.md) |
| 10–11 | Time and rate, additional miss penalty, layout and stride | [Latency](../10-memory-latency-versus-bandwidth.md), [Alignment](../11-alignment-padding-and-contiguous-memory.md) |
| 12–13 | Controller, NUMA, ECC protection boundaries | [Controller and NUMA](../12-memory-controllers-and-numa-awareness.md), [ECC](../13-ecc-memory-and-memory-reliability.md) |

### 3.1 Diagnostic before admission

Attempt on paper before looking at the checks. These are orientation questions, not fixture G, I, P1, P2 or T. They supplement, not replace, the preceding lesson records.

1. Convert `0x35` to decimal; express 4 KiB in bytes. For a 9-bit byte-addressed memory, give the first and last addresses and the total capacity.
2. Sketch a CPU data read that hits L1 and another that requires main memory. Explain why an SSD is not an additional ordinary CPU cache level.
3. Explain why SRAM and DRAM normally lose logical state without power; explain why refresh does not write a persistent file.
4. Two independently active 64-bit payload paths operate at 2400 MT/s. Calculate ideal aggregate bandwidth. Does the presence of two modules alone establish the two-path premise?
5. In a 4 B line, compute the block and offset of decimal address 23. Give its inclusive byte range.
6. In model M, two-way configuration A, a selected set has block IDs `[4, 0]` in MRU-to-LRU order. Read a byte of block 0; what is the order? Now miss on block 2 in the same set; which resident is evicted?
7. An illustrative run has 8 reads, 3 hits, a 4 B line, a 1 ns lookup and an additional 16 ns miss penalty. Find misses, fill bytes and AMAT in the simple serial model.
8. Can a reported DDR5 generation, cache size or one visible NUMA node by itself establish ECC enablement, actual cache performance or physical socket topology? Explain.
9. An inspection program requests administrator credentials. A browser simulator lacks the required 4 B line option. An inventory field is missing. State the appropriate action in each case.
10. You accidentally looked at the answer table for a fresh trace before attempting it. What evidence can still be honestly reported, and what is required for independent mastery?

### 3.2 Check after attempt

| Question | Expected reasoning |
|---:|---|
| 1 | 53 decimal; 4096 B; 0–511 inclusive; 512 B. |
| 2 | L1 can supply a hit; lower caches/controller/DRAM can supply a miss. Access to files involves software and I/O, not another ordinary transparent cache level for every CPU load. |
| 3 | SRAM depends on powered feedback; DRAM depends on charge and periodic restoration. Refresh preserves DRAM state while powered and is not storage flushing. |
| 4 | `2400 × 10^6 × 8 × 2 = 38.4 × 10^9 B/s = 38.4 GB/s`. Module count alone does not establish active channels. |
| 5 | Block 5, offset 3, range 20–23. |
| 6 | Hit promotes block 0: `[0, 4]`. Miss on block 2 evicts block 4; new order `[2, 0]`. |
| 7 | 5 misses; 20 B fill payload; `1 + (5/8) × 16 = 11 ns`. |
| 8 | No. Device generation, cache capacity and OS-visible topology are separate from these stronger claims. Record unknown and seek appropriate documentation if necessary. |
| 9 | Cancel elevation; choose paper route instead of changing the model; mark the field unknown or not available with reason. Use S0 for fully specified calculations. |
| 10 | Record the work as answer-assisted/guided (at most score 1), preserve the original evidence and arrange a fresh independent variation without the key. |

Remediate incorrect prerequisite answers with different values, not memorized answers. Safety answers must be correct before practical work begins. Other conceptual gaps should be resolved to at least guided competence before G. Record the result and date. `Not assessed` is distinct from a failed or incorrect assessed attempt. A self-reported checklist is not evidence by itself.

## 4. Environment and safety contract

### 4.1 Minimum resources and selection

A pencil, a few pieces of paper, a calculator or manual arithmetic, and a way to retain the results are sufficient. If working digitally, use a plain-text editor or a local spreadsheet with simple cells and formulas, without macros. A browser is optional. Actual hardware inventory is optional; S0 is a fully valid substitute. Neither missing equipment nor a managed browser justifies bypassing controls.

Use only a personally owned or explicitly authorized computer, normally under a standard user account. On a shared, school or employer machine, obtain authorization for any inventory and evidence collection; do not include confidential specifications in a shared report. If authorization is unclear, choose synthetic specifications and the paper route. The entire lab can be completed offline.

| Tool or route | Role and prerequisites | Admission / limitations |
|---|---|---|
| Paper cards or local text table | Baseline arithmetic, manual prediction and separate operational execution | No external tool required. Use four tokens/slots and finite prescribed reads. Live state movement is evidence; copying a key is not. |
| Calculator, notebook or text editor | Integer division, fractions, unit conversions and reproducible reasoning | No online account, download or macro needed. Keep work in learner-owned location. |
| Local spreadsheet | Optional arithmetic and ledger representation | Formulas may assist block/set arithmetic; maintain separate operational state transitions. No external scripts or macros. |
| Michigan EECS 370 byte-addressed cache simulator (R17) | Optional browser model; needs network access, JavaScript and permitted site access | Public documented 512 B memory, byte line sizes, sets and ways, load syntax, verify and step controls and LRU. Exact browser versions and selector behavior must be checked locally; use cards if unavailable. |
| Ripes (R20) | Optional extension if already available, with compatible release and supported operating system | Single-cycle processor and supplied RV32I examples only. Separate instruction/data cache models, word-based configuration, different trace accounting and no actual cache-latency simulation. Not an oracle for M. No new installation required. |
| Windows Task Manager / built-in CIM (R15) | Authorized read-only CPU, cache and RAM inventory; normal account with tools available | Values may be omitted or aggregated. Check field units, scope and documentation. No elevation. |
| Linux `lscpu`, `free`, `/proc/meminfo` (R16) | Authorized read-only OS-visible cache, topology and memory inventory; existing utilities and procfs | Minimal systems may omit tools; VM, WSL and container views do not prove host hardware. |
| macOS read-only `sysctl` (R16a) | Authorized OS-reported memory/cache keys in Terminal | Keys vary by platform and performance level. Missing key is not proof of missing hardware. Never use write options. |
| Supplied synthetic S0/S1 | Workstation and independent calculation cases | No physical host necessary. Clearly label fictional assumptions and avoid inventing measurements. |

Ripes is an optional conceptual extension only, not an additional lab gate. Its documented implementation may count repeated accesses in stalled pipelines and may show modified data in its memory view even when configured for write-back. Use the single-cycle model if reviewing its examples; do not equate Ripes output with model W's backing bytes or derive real processor timing from Ripes. If you do not already have a compatible installation, omit this extension.

### 4.2 Prohibited activities and why

| Do not perform | Reason and safe replacement |
|---|---|
| Open the computer, remove/install RAM, alter voltage, overclock, change BIOS/UEFI, timings or refresh settings | Physical risk or instability. Use supplied specifications and diagrams. |
| Elevate permissions, bypass restrictions, modify OS/kernel settings, affinity or NUMA policy | Not necessary and may affect other workloads. Use normal account or paper. |
| Read arbitrary physical addresses, memory dumps, other processes' data or restricted regions | Privacy, integrity and authorization risk. Addresses in M are invented numbers. |
| Allocate large buffers, exhaust RAM, stress memory or run intrusive performance benchmarks | Resource exhaustion, interference and system instability. Calculate from small synthetic inputs. |
| Disable reliability controls or inject physical ECC errors | Potential corruption and disruption. Use lesson 13's synthetic bit exercises. |
| Intentionally interrupt electrical power or test crash durability on a real machine | Potential data loss. Use lesson 03's conceptual models. |
| Execute unknown binaries, install tools to overcome restrictions, use paid cloud compute or upload sensitive system data | Unnecessary operational and privacy risk. Use existing admitted tools and offline route. |

Keep each operational run limited to the fixture in its lab: G and I each have twelve single-byte requests per configuration. The preliminary example in section 7 uses three reads. Never substitute a loop that allocates real memory or performs physical-address operations. Paper cards represent block IDs, not memory contents read from a computer. Avoid sustained or repeated retries of a failing graphical tool. Stop at an unexpected state and inspect safely. No actual performance measurement is required or implied.

### 4.3 Stop, recovery and fallback decision

```text
Permission to inspect a real host?
  no / uncertain --> S0 synthetic inventory
  yes            --> read-only minimal fields OR S0 by choice
                         |
                 Required cache configuration available?
                   no --> paper-card operational run
                   yes -> optional browser preflight
                         |
                 Unexpected error or unsafe prompt?
                   yes -> stop, record, choose safe fallback
                   no  -> predict, cold reset, execute, reconcile
```

If a device shows instability, stop the activity and preserve only relevant safe evidence. Do not repeatedly run a failed command, change privileges or alter the system to make the lab work. If assistance is needed, contact the authorized owner or administrator through normal channels; use S0 meanwhile. If no safe operational route is available, the practical gate remains pending. Missing real hardware information is not itself a lab failure.

## 5. Inventory and hierarchy mapping orientation

Real inventory is an observation of a particular environment, not a complete hardware specification. A virtual machine can expose synthetic processor and memory properties. A single cache-size field might describe one instance or an aggregate. A speed field might describe a rated or configured value. Even if every field looks plausible, do not combine them into unsupported topology claims.

Use the detailed read-only commands in the guided lab only after admission. On Windows, prefer the visible CPU/Memory Performance fields and the explicitly selected CIM properties, not full machine exports. `Capacity` is reported in bytes by the memory class; check the documented units and meanings for `Speed` and `ConfiguredClockSpeed` rather than blindly applying a DDR multiplier. Width differences may suggest check bits, but do not establish enabled end-to-end ECC. On Linux, `lscpu` reports the visible CPU/cache topology; cache size reporting differs across versions. If cache instance and aggregate columns are exposed, distinguish them. `free -b` and `MemTotal` describe OS-visible usable memory rather than proving installed module capacities. `MemAvailable` is an estimate of memory available for new work, not total capacity. On macOS, use only the specific read-only hardware keys in the guided lab; cache keys can depend on architecture and performance level. Missing properties remain unknown.

For a vendor specification, record exact model, relevant revision, section and access date. A supported maximum is not necessarily the configured rate. If installed capacity is unknown, do not infer it from usable RAM. If line size, active channels or configured effective rate are unknown, do not produce an actual peak-bandwidth claim. Instead label the S0 calculation as a separate synthetic model.

### 5.1 Architecture template

```text
CPU core(s)
  registers / execution  <-->  L1 data cache (typical)
  instruction fetch      <-->  L1 instruction cache (typical)
                                  |
                          L2 and optional L3
                                  |
                         fabric / controller
                                  |
                          DRAM main memory
                                  |
           OS / filesystem / driver / I/O path (conceptual)
                                  |
                         persistent SSD / HDD
```

This is a relationship diagram, not a literal pipeline. Cache levels may be shared or private, split or unified. A register-only instruction need not make an architectural data-memory request. Storage access is software-mediated, not a direct continuation of each CPU load beyond DRAM. In a NUMA design a request may need to traverse an interconnect. Typical registers/cache/DRAM are volatile; SSD/HDD media are nonvolatile, subject to the persistence contract and limitations taught in lesson 03.

### 5.2 Synthetic specification S0 — for guided orientation

These are the roadmap's stipulated values, not a product specification, and not the earlier lesson 02's illustrative machine. In S0 the private L2 is 256 KiB per core. Use S0 if the host is inaccessible or insufficiently specified, and keep it separate from any real-host inventory.

| Characteristic | Assumed value | Scope |
|---|---|---|
| CPU | 4 cores, 1 hardware thread per core | Synthetic machine |
| Registers | General-purpose integer register file, size unspecified | Per core |
| L1I and L1D | 32 KiB each | Private, per core |
| L2 | 256 KiB | Private, per core |
| L3 | 8 MiB | Shared by four cores, counted once |
| Cache line | 64 B | All three modeled levels |
| Installed RAM | 2 × 8 GiB DDR4-3200 | Two active 64-bit payload channels by stipulation |
| Usable RAM | Not provided | Unknown |
| NUMA | One visible node | Synthetic stipulation |
| ECC | Not specified | Unknown |
| Secondary storage | 512 GB SSD | Decimal capacity; separate from RAM |

Calculate aggregate cache capacities, installed memory and theoretical bandwidth during G before consulting its answer section. Do not sum register capacity, cache capacity, DRAM and storage into one RAM number. Do not multiply a shared L3 by number of cores. The 64 B S0 hardware-model line size and the 4 B line in M are distinct assumptions. M is independent of the CPU and memory specifications in S0. The independent lab supplies S1 and a separate 20-bit teaching address space; it is not the actual hardware address width of S1.

## 6. Canonical cache model M — common contract for both laboratories

The following model is exactly the read-only model introduced in lesson 08 and the workbook section 6. It is a small, deterministic educational abstraction. It is not a physical CPU, not Ripes' processor model, and not a multilevel timing simulation.

| Parameter | Required value |
|---|---|
| Address width | 9-bit unsigned byte addresses |
| Range | 0–511 decimal inclusive |
| Backing memory | 512 B, 128 blocks of 4 B |
| Cache capacity C | 16 B data only, excluding all metadata |
| Line size L | 4 B, four data lines total |
| Request type | Single-byte read, decimal addresses unless explicitly otherwise stated |
| Cold start | All ways invalid, H = M = 0; no cached blocks |
| Placement | Exactly one selected set, any eligible way in that set |
| Replacement | Invalid way preferred; exact LRU among valid ways of full selected set |
| Hit | Valid matching tag; promotes block to most recently used |
| Exclusions | No writes, prefetch, other requesters, coherence, timings or background traffic |

| Configuration | Sets S | Ways W | Offset bits | Index bits | Tag bits | Data capacity |
|---|---:|---:|---:|---:|---:|---:|
| D — direct mapped | 4 | 1 | 2 | 2 | 5 | 16 B |
| A — two-way | 2 | 2 | 2 | 1 | 6 | 16 B |
| F — fully associative | 1 | 4 | 2 | 0 | 7 | 16 B |

```text
D: [ tag 8:4 ][ index 3:2 ][ offset 1:0 ]
A: [ tag 8:3 ][ index 2   ][ offset 1:0 ]
F: [ tag 8:2 ]             [ offset 1:0 ]

D               A                    F
set 0 [ ]       set 0 [ ][ ]         set 0 [ ][ ][ ][ ]
set 1 [ ]       set 1 [ ][ ]
set 2 [ ]
set 3 [ ]
```

Every `[ ]` is an invalid line at the beginning of a run. A line can hold four consecutive data bytes and metadata. Fully associative means one set and four ways, not zero sets. Keep the data capacity and line size constant when comparing organizations. Changing the number of sets while holding ways constant can change capacity and invalidate a fair comparison. `M` denotes the model in prose and the miss count in arithmetic when used with H and N; the context distinguishes them.

### 6.1 Mathematical contract and self-checks

For byte address `a`, line size `L`, sets `S`, ways `W`:

```text
C = S × W × L
b = floor(a / L)      block number
o = a mod L           byte offset
i = b mod S           selected set index
t = floor(b / S)      tag
start = b × L
last = start + L - 1
a = (t × S + i) × L + o
```

Here `floor` rounds downward, and `mod` is the nonnegative remainder for the valid integers in M. All line sizes and set counts in M are powers of two. Offset bits = log2(L); index bits = log2(S); tag bits = 9 − offset bits − index bits. Check `0 ≤ a ≤ 511`, `0 ≤ o < L`, `0 ≤ i < S` and reconstruct the address every time you are uncertain. A tag identifies the block within the selected set, not across all sets by itself.

| Metric | Formula and boundary |
|---|---|
| Total completed reads | N = H + M |
| Hit and miss fractions | H/N and M/N, only if N > 0 |
| Line fills | M in model M (one fill per miss) |
| Modeled fill traffic | 4 × M bytes (not measured bus traffic) |
| Requested bytes | N bytes in M, counting repeat reads |
| Simple serial AMAT | h + (M/N) × p; h is lookup time, p additional miss penalty, N > 0; use stipulated synthetic timing only |
| Capacity of m identical modules | m × capacity per module, in consistent units |
| Peak memory payload bandwidth | r × 10^6 × (w/8) × c B/s; r in MT/s, w payload bits/path, c equal active paths; divide by 10^9 for GB/s |
| Record alignment | padding = (k − a mod k) mod k, round member/record according to the declared layout model |

For unequal paths sum their separate ideal rates. Count DDR5 32-bit subchannels or aggregate 64-bit paths exactly once. Do not count ECC check bits as user payload. The formulas are for their stated models, not benchmarks. N = 0 gives undefined hit/miss rates and AMAT from that empty sample, not zero percent or zero time.

### 6.2 Cache transition rules

On each read, calculate `b`, `o`, `i`, `t`. Look only in set `i` for a valid matching tag. If found, report H and promote the existing block to the front of the selected set's ordered resident list. Do not insert a duplicate block or increase line-fill count. If not found, report M. Fill an invalid slot if one exists; otherwise remove the last entry (least recently used) and record its block ID as victim. Insert the incoming block at the front. A miss into an invalid slot is not a valid eviction. All other sets stay unchanged. Invalid entries are not members of the recency list.

The recency list is a logical record from most recently used to least recently used (MRU→LRU), not necessarily a physical way numbering. If a graphical simulator assigns a different empty way, compare valid membership, recency and victims before declaring a discrepancy. If a simulator cannot expose enough information to reconstruct those states, use a paper run to complete the required evidence.

Classify each first-reference miss as compulsory. For later misses, compare with an equal-capacity fully associative LRU run over the identical complete sequence: if F misses, classify as capacity; if F hits, classify as conflict, under this module's convention. Do not classify a miss merely from the distance between addresses. G requires D and A operational runs; F is optional there, so use a separately reasoned F reference/prediction if you discuss miss categories without running F, and label it as such. I requires operational F in addition to D and A. More associativity does not guarantee a better hit rate on every sequence; changed set mappings and replacement behavior can matter.

Model W from lesson 09 adds byte stores, dirty state and backing updates. Do not mix its traffic rules into M. None of the required G/I requests is a store. No real processor latency can be obtained from the number of steps or wall time taken to manipulate cards.

## 7. Operational route selection and preflight

Both operational routes are valid. Paper is the baseline and fully sufficient; a supported browser is optional. In both cases the prediction and operational execution must be distinct records. The steps below prepare the learner for the actual lab; they do not expose G/I outputs.

### 7.1 Browser route A

Open the exact [University of Michigan EECS 370 byte-addressed cache simulator (R17)](https://vhosts.eecs.umich.edu/370simulators/cache/simulator.html) if permitted. Read its help for Instructions, Cache Configuration and Memory. It documents 512 B byte-addressable memory and nine-bit address fields. Do not use a differently named word-addressed simulator or an unrelated online cache tool with different rules. No account, upload of host information or installation is intended. Browser compatibility and the available controls may vary; do not attempt to alter managed-device settings.

Before a fixture, choose the appropriate configuration: Block Size 4 B, #Sets 4/2/1 for D/A/F, Blocks/Set 1/2/4 respectively. Verify the actual displayed values and calculate `4 × S × W = 16 B`. Use the documented `ld` syntax with decimal addresses, one instruction per line. For a separate short admission test (not a scored fixture), enter:

```text
ld 36
ld 37
ld 52
```

Select D for this preflight. Verify, confirm all ways invalid and zero counters, then Step once for each instruction. Compare the expected three results in section 7.3 only after recording. Check that exactly one read is counted per step and the address split matches your model. Use the documented hover/state information and color legend, not a guessed meaning for colors. To proceed to the actual lab, reset or reload as necessary and confirm cold state again after setting the requested configuration and entering the fixture. A tool's button name alone is not evidence that state was reset. If the options, reset, radix, LRU or state display do not match M, record the mismatch and use route B. Never alter M or the reference answer to accommodate a tool limitation.

The browser help is sufficient to describe the documented features but does not establish that all controls work on every system. The exact selector options, client execution and browser minimum versions are not assumed. Do not run `st`, arbitrary scripts, unbounded loops or requests outside the modeled range for G/I.

### 7.2 Paper-card route B

Prepare four small cards or four slots in a local table. Mark invalid slots clearly. Draw one row per set, with W places per row. Draw a separate MRU→LRU order for valid blocks, or place the cards in that order. For D there is one slot per set, so recency has no choice. For A there are two per set; F has one row of four. Use scrap paper and a pencil or a simple editable local table; no real memory operations are needed.

1. Prepare the ordered address list and calculate a prediction separately. Record its date/time and hide it. Do not look at the expected result table.
2. Initialize all sets empty, counters zero, and a blank operational ledger. Draw the configuration and verify the four slots.
3. For each byte address in order, locate its block on a block ID chart (or independently compute quotient/remainder), locate its eligible set, and compare against the resident cards. Record the state before movement.
4. Move a matching card to the MRU position and add a hit. On a miss use an empty position, or remove the LRU card if the set is full; record the victim before inserting the incoming block as MRU. Add one miss and one fill. Record every set's state after the movement, including unchanged sets.
5. Repeat to the final request. Record counts, rates, fill bytes and final state. Do not adjust the log to match a prediction. Preserve any erroneous attempt.
6. Reset all cards and counts before another configuration. After the actual run is recorded, uncover the prediction and compare row by row. Only then consult the appropriate reference key.

When using an editable table, enact the state updates one at a time on a separate table and retain the rows. A spreadsheet that prints the predicted answer alone is not independent operational execution. A typed reconstruction of a genuine paper run is acceptable if identified as such; preserve the original ledger where possible. Photograph or scan a paper record only if safe and useful, and avoid personal identifiers. Paper observation is observation of an educational model, not hardware.

### 7.3 Small preflight verification (not a fixture key)

For D and the three fresh decimal requests `36, 37, 52`, the expected reference-model outcome is:

| Step | Address | Block | Offset | Set | Tag | Selected set before | H/M | Victim | Selected set after |
|---:|---:|---:|---:|---:|---:|---|---|---|---|
| 1 | 36 | 9 | 0 | 1 | 2 | [] | M | None | [9] |
| 2 | 37 | 9 | 1 | 1 | 2 | [9] | H | None | [9] |
| 3 | 52 | 13 | 0 | 1 | 3 | [9] | M | 9 | [13] |

All other sets stay invalid. H = 1, M = 2, N = 3; modeled fill traffic = 8 B. The first two addresses belong to the same block (36–39); block 13 occupies addresses 52–55. This checks radix, line size, placement, valid eviction and hit counting. It does not verify all LRU behavior: D has no replacement choice. For A or F, review the recency-update rule and check it in the actual lab. If you read this key first, the test is guided practice only. This example is a reference prediction, not a claim that a graphical simulator has been executed or a learner has passed admission.

## 8. Evidence and reporting contract

### 8.1 Evidence classes

Keep claims and evidence separate. Use the following vocabulary throughout the labs and later project.

| Class | Meaning | Example of a legitimate record |
|---|---|---|
| Synthetic input | Explicitly invented teaching data | S0, S1, model M or a fixture prompt |
| Predicted | Calculated before an operational run | A handwritten predicted H/M and victim ledger |
| Reference-model output | Computed independently according to a specified model, including supplied keys | A checked expected state table, not an observation |
| Simulator observation | Actual educational model run with date, config, inputs and states | Browser state log or genuinely executed paper-card transition log, route identified |
| Hardware observation | Actual authorized read-only inventory in a specified environment | A redacted OS-reported cache field with scope and date |
| Vendor-reported | Property taken from the exact relevant documentation | Stated supported interface width from a model-specific data sheet |
| Measured | Instrument, workload, methodology and actual observed value identified | Not required in these labs; do not describe calculated AMAT as measured |
| Unknown / not available | Missing, ambiguous, inaccessible or unsupported value | ECC enablement not exposed; explain why no inference follows |

An expected value never becomes an observation merely because it appears in a table. A comparison with a reference key never proves that a run occurred. A hardware observation can be a correct report of what the OS displayed without establishing physical topology or product conformance. Record the source and scope of every value. Preserve exact units as displayed, and show conversions separately. If a relevant property is missing, mark it `unknown` or `not available` with reason, not zero. Separate S0/S1 calculations from real-host observations.

### 8.2 Evidence workspace and privacy

Use a learner-owned folder outside the 23-file instructional source tree or a paper binder. The following names are merely suggestions for personal records; they are not additional curriculum files. `G-inventory`, `G-prediction-D`, `G-run-D`, `G-prediction-A`, `G-run-A`, `G-summary`, `I-calculations`, `I-prediction-F`, `I-run-F`, `I-report` and `discrepancy-log` are sensible labels. Use separate copies of the same ledger template and stable identifiers. Retain original and corrected results; never overwrite the only record of a failed attempt. No external upload or cloud account is needed.

Capture only relevant nonidentifying fields. Remove serial numbers, service tags, hostnames, usernames, asset tags, private paths, IP/network data and any confidential system information. Prefer a hand-transcribed minimal table over a full dump or screenshot. If a screenshot is useful, crop/redact it before sharing and include a label with fixture, configuration and step. Do not redact a required result in a way that obscures the claim; if sensitive evidence cannot safely be shared, replace the inventory case with S0 and record that decision. A screenshot of a final count without configuration, trace or intermediate states is insufficient by itself.

### 8.3 Blank environment and inventory record

| Field | Learner entry |
|---|---|
| Record ID / date and time | ___ |
| Fixture and task | ___ |
| Authorized environment type (physical/VM/WSL/container/synthetic) | ___ |
| Permission and safety diagnostic status | ___ |
| Inventory route (authorized observation, S0 or S1) | ___ |
| Operational route (paper or browser) | ___ |
| Tool name and version/access date, or paper | ___ |
| Restrictions / fallback reason | ___ |
| Redaction check / evidence location | ___ |

| Property | Value and original unit | Scope | Evidence class | Source/version/date | Uncertainty |
|---|---|---|---|---|---|
| CPU / cores / threads | ___ | ___ | ___ | ___ | ___ |
| Registers | ___ | ___ | ___ | ___ | ___ |
| L1I / L1D | ___ | ___ | ___ | ___ | ___ |
| L2 / L3 (optional) | ___ | ___ | ___ | ___ | ___ |
| Cache-line size | ___ | ___ | ___ | ___ | ___ |
| Installed / usable / available RAM (separate rows if needed) | ___ | ___ | ___ | ___ | ___ |
| Active channels, configured MT/s, payload width | ___ | ___ | ___ | ___ | ___ |
| NUMA / ECC | ___ | ___ | ___ | ___ | ___ |
| Persistent storage | ___ | ___ | ___ | ___ | ___ |

### 8.4 Blank prediction and operational trace header

Copy for each D/A/F run. Preserve the prediction and actual execution in separate records.

| Header field | Learner entry |
|---|---|
| Fixture ID, ordered input and radix | ___ |
| Model M, D/A/F | ___ |
| n, backing capacity, C, L, S, W | ___ |
| Request width, operation and replacement policy | ___ |
| Excluded mechanisms | ___ |
| Cold start verified (every way invalid, counts zero) | ___ |
| Prediction date/time and record ID | ___ |
| Run date/time and record ID | ___ |
| Tool/version/access date or paper route | ___ |
| Configuration/state evidence location | ___ |

| Step | a (radix) | b | o | i | t | Selected set before (MRU→LRU) | H/M | Victim block or none | All sets after (MRU→LRU) | Running H | Running M |
|---:|---|---:|---:|---:|---:|---|---|---|---|---:|---:|
| 1 | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ |
| 2 | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ |
| … | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ |

Use `[ ]` for empty valid-resident lists. List all sets after each step, in stable set-number order. In an independent browser or paper log you may derive fields not directly displayed from the recorded states and address, but label derived fields separately; don't fabricate displayed observations. For F, set index 0 and zero index bits; record no victim for an invalid fill. In workbook section 6.1 the corresponding template omits running counts; the two additional columns here are a convenience and do not change the model or evidence requirements.

| Fixture / config / route | H | M | N | Hit rate | Miss rate | Fill count / bytes | AMAT assumptions and result if requested | Evidence location |
|---|---:|---:|---:|---|---|---|---|---|
| ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ |

For rate calculations keep the exact fraction until the final display. Do not round intermediate rates before AMAT. Compare only like configurations and the same request population; a browser run time is not AMAT. Summaries must agree with the final running counts and the complete trace.

## 9. Verification and troubleshooting procedure

Do not aim to force agreement with an answer. Aim to locate the cause of every disagreement. Compare in the following order: exact fixture and configuration; initial state; each address mapping; eligible set membership before lookup; validity/tag test; hit/miss; selected victim; recency and full resulting state; running counters; final rates and interpretation. Stop on the first divergence. Later incorrect rows can be consequences of the first error rather than independent errors.

| Symptom | Diagnostic | Safe correction |
|---|---|---|
| First read unexpectedly hits | Warm initial state, not all invalid | Cold reset; verify zero counters and empty sets before rerun. |
| Adjacent byte incorrectly treated as another line | Byte versus word units, wrong line size or boundary | Recompute quotient/remainder in bytes; confirm 4 B selector. |
| Same block has different predicted tags | Wrong radix, set count or address split | Check reconstruction formula and configuration. |
| More than W valid residents in a set | Confusion between sets and ways, missing eviction | Check C = S×W×L and replace only within full selected set. |
| Victim reported on an invalid fill | Invalid slot treated as valid | Mark validity explicitly, victim none. |
| Wrong victim after hit | Recency not updated or FIFO substituted | Promote on every hit, evict least recently used only when full. |
| Summary counts agree but intermediate states differ | Chance agreement or different replacement choices | Compare full rows and recency; physical way labels alone are not a difference. |
| H + M does not equal number of reads | Missing/duplicate count, tool step mismatch | Verify one completed read per step; restart or use cards. |
| Bandwidth result unexpectedly doubled | MT/s counted twice, subchannels double-counted or ECC check bits included | Recheck configured rate, payload width and independent paths. |
| Average latency exceeds both modeled path durations | Added total miss time twice or wrong denominator | Recompute using extra penalty and weighted-average check. |
| Host topology or ECC unclear | Missing property or unsupported inference | Mark unknown, use stipulated S0/S1 rather than guess. |
| Browser cannot meet contract | Incompatible model, blocked page, missing option or inaccessible state | Preserve limitation record and perform paper route. |

A corrected run must begin cold and use the original inputs and assumptions. Preserve both runs and record the first divergent row, cause (or remaining uncertainty), change made and result. Do not delete real evidence or replace an observation with an answer-key number. For independent mastery after guided correction or key exposure, use a fresh equivalent variation without answers; distinguish the original score and retest score. A deliberate paper mistake for I is a separately labeled demonstration and must not be presented as genuine erroneous hardware evidence or used to tamper with a run log.

| Discrepancy ID / fixture / config | First divergent row | Expected vs recorded | Cause or uncertainty | Correction | Cold rerun ID / outcome | Fresh retest / status |
|---|---|---|---|---|---|---|
| ___ | ___ | ___ | ___ | ___ | ___ | ___ |

Invariants: each valid resident belongs to its indexed set; there is no duplicate resident block in a set; occupancy is at most W; nonselected sets are unchanged; H+M equals completed requests; fills equal misses in M; each valid eviction corresponds to a miss with no eligible invalid way. At the end of a cold run, valid evictions = fills − final valid-resident count. Independently recompute fill bytes, reconstruct addresses, and compare all state transitions. If no discrepancy was found, record that comparison was performed and no divergence was found, rather than inventing an error. I additionally requires the separately labeled deliberate error exercise in its prompt.

## 10. Deliverables and progression gates

### 10.1 Guided laboratory G

The guided task combines inventory/hierarchy mapping and locality prediction. Required evidence: a source-labeled diagram and inventory/assumption table; the S0 theoretical bandwidth or a fully supported actual-specification calculation (use S0 separately if actual fields are missing); manual D and A predictions; separate cold operational D and A ledgers; summary counts/rates/fill bytes and locality reasoning; discrepancy and correction record; source list. F is optional for operational comparison in G. The guided exercise's complete requirements and expected observations belong in its own file. A correct guided run establishes at most score 1; it is required groundwork, not proof of independent mastery. No unresolved configuration errors or unsafe procedures are acceptable.

### 10.2 Independent laboratory I

After completing G, independently draw the hierarchy, identify missing information and explain why it is unknown. Complete S1 and the separate abstract address-space calculation, record layout, locality hypotheses and D/A/F predictions and independently executed operational runs. Calculate exact counts, rates, fill bytes and stipulated AMAT for D and A; compare and reconcile, include the deliberate paper-error diagnosis separately, and explain the limits of the model. Submit the concise report required by the independent lab. All three operational configurations are mandatory. The same trace copied from a key or only calculated by hand without a separate run does not fulfill this gate. A properly recorded independent paper-card run is just as admissible as the optional browser route.

| Completion requirement | G | I |
|---|---|---|
| Safe procedure / admitted route | Required | Required |
| Hierarchy and sourced assumptions | Required | Fresh explanation required |
| Calculations and predictions before execution | Required | Required independently |
| Separate operational D and A runs | Required | Required independently |
| Separate operational F run | Optional | Required independently |
| Reconciliation and retained evidence | Required | Required, including fresh remediation if necessary |
| Appropriate interpretation and limitations | Required | Required independently |
| Maximum score for completed work | 1 (guided) | 2, only if independently correct and reproducible |

### 10.3 Inherited scoring and noncompensatory gates

| Status | Meaning |
|---|---|
| Not assessed | No assessed attempt or evidence yet; do not treat as score 0 or mastery. |
| 0 | Cannot explain/perform, incorrect or missing evidence on an assessed attempt. |
| 1 | Partial or guided competence, including correct work with answer assistance. |
| 2 | Independently correct, explained and reproducibly verified; requires actual evidence. |

Safety and evidence integrity are separate vetoes. Unsafe procedures or fabricated observations block completion regardless of score. A legitimate paper or synthetic route is not an evidence-integrity failure. Missing browser access is not a blocker if the independently executed paper route meets requirements. If no actual operational run is available, keep the practical gate pending. Do not average guided and independent scores or count a copied key as score 2. Record original and retest status separately in workbook sections 11 and 12.

Lab completion is not module exit. The later formative review requires all 39 questions eventually correct with explanations and fresh remediation. The assessed project requires all 12 criteria at score 2 (24/24), both vetoes cleared and fresh reproduction. The final module review has its own knowledge threshold/critical questions and fresh practical T, with all required operational runs and core competencies at score 2. Use the dedicated project and module review files for exact gates rather than replacing them with a new lab aggregate. No score or completion status is preassigned to the learner here.

## 11. Tool documentation and learning resources

These are the roadmap's operational references, supplied so that the learner can inspect the correct tool and property meanings before using them. They are not an extra reading requirement for the paper/synthetic route. Record the version and access date of any documentation actually used in the source register of the workbook (section 10). Technical fact-checking and author verification remain separate from this guide.

| Roadmap ID | Documentation | Use |
|---|---|---|
| R17 | [University of Michigan EECS 370 Cache Simulator](https://vhosts.eecs.umich.edu/370simulators/cache/simulator.html) | Exact byte-addressed teaching tool; inspect help, units, LRU and controls. |
| R20 | [Ripes cache simulation](https://github.com/mortbopet/Ripes/blob/master/docs/cache_sim.md), [release notes](https://github.com/mortbopet/Ripes/releases) | Optional extension; check current release/OS compatibility and documented trace limitations. |
| R15 | [Win32_Processor](https://learn.microsoft.com/en-us/windows/win32/cimwin32prov/win32-processor), [Win32_PhysicalMemory](https://learn.microsoft.com/en-us/windows/win32/cimwin32prov/win32-physicalmemory) | Field meanings and units for permitted Windows inventory. |
| R16 | [lscpu(1)](https://man7.org/linux/man-pages/man1/lscpu.1.html), [free(1)](https://man7.org/linux/man-pages/man1/free.1.html), [proc_meminfo(5)](https://man7.org/linux/man-pages/man5/proc_meminfo.5.html) | Read-only Linux inventory, version-dependent fields and OS-visible memory meaning. |
| R16a | [Apple: determining system capabilities](https://developer.apple.com/documentation/kernel/1387446-sysctlbyname/determining_system_capabilities) | Hardware/cache keys and performance-level distinctions; check platform support. |

Use the root README section 13 for conceptual university learning sources. Use exact vendor documentation for device-dependent claims and keep supported/rated/configured/achieved values distinct. If any optional resource is unavailable, use the instructions and supplied synthetic model instead of guessing or bypassing restrictions.

## 12. Admission checklist and next scheduled file

Complete and record this checklist before opening the guided exercise. It is an entry checklist, not an assessment of independent module mastery.

- [ ] All thirteen theoretical lessons reached at least guided level; remaining weaknesses recorded and addressed for lab admission.
- [ ] Prior-module diagnostic reviewed; safety diagnostic answered correctly.
- [ ] Chosen authorized real inventory or synthetic S0 route; no unsupported hardware inference.
- [ ] Chosen paper or eligible browser operational route; fallback understood.
- [ ] Model M configuration, cold state, byte addressing and recency rules understood.
- [ ] Browser preflight completed if using the browser route; paper practice example recommended, not an additional scored gate. Any discrepancy resolved or paper fallback selected.
- [ ] Separate prediction, operational ledger, summary and discrepancy templates prepared in learner-owned workspace.
- [ ] Evidence classes and privacy requirements understood; missing values can be recorded as unknown.
- [ ] Aware that answer keys must remain closed until prediction and run are recorded, that G is guided, and that I requires independent D/A/F execution.

**Current learner admission status:** Not assessed.  
**Next scheduled file:** `Labs/01-map-memory-hierarchy-and-predict-locality-guided-lab.md`.

Proceed to the guided lab only after admission and when its instructional file is available. Retain the completed admission record and bring the hierarchy, units and cache-model worksheets from the learning-notes workbook. Do not start the independent exercise or the project until the required preceding work is complete.
