# Learning notes — Memory Architecture and Hierarchy

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C02-Computer Hardware and Processor Architecture/`  
**Module:** `05-Memory-Architecture-and-Hierarchy/`  
**Version:** 1.0 — instructional learning-record template  
**Learner status:** Not assessed.

## 1. Purpose and how to use this record

Read the root [README.md](README.md) first. This is an active-recall notebook, calculation register, diagram workbook, evidence ledger and correction log. It is not a replacement for lessons 01–13, a completed lab report, a performance benchmark or evidence that you have mastered the module. Start now and update it after each topic, lab, practice attempt, project milestone and final assessment. Use the templates in a private learner-owned working copy or a paper notebook, leaving the canonical instructional file unchanged. Do not add learner files to the required 23-file curriculum tree.

Your goal is to be able to explain why a result follows from a stated model and independently reproduce it on fresh inputs. For example, memorizing that one cache configuration yields more hits on one trace is not the same as predicting the cache state at each request. A hardware specification describes a particular device or configuration, not the behavior of every workload. Keep the distinction in every record.

### 1.1 Entry and study routine

| Step | What to do | Record before moving on |
|---|---|---|
| 1 — Recall | Recall the prerequisite without reading the solution. | What you remembered, what is missing. |
| 2 — Explain | Define the topic in your own words, then explain why it matters. | A definition and an engineering reason. |
| 3 — Draw | Draw the relevant memory or state model. | Labels, units, direction and assumptions. |
| 4 — Calculate | Derive the relationship and solve a worked problem manually. | Symbols, substitution, intermediate values and units. |
| 5 — Predict | Select a different input and commit a prediction before verification. | New input, model, predicted result and time. |
| 6 — Verify | Check with another method or an actual independent operational run. | Raw evidence, method, outcome and any first divergent step. |
| 7 — Correct | Preserve the original error, explain its cause, retest on fresh input. | Correction and independent retest, not merely the edited answer. |
| 8 — Transfer | Connect the idea to a workload and identify one trade-off and limitation. | What would require a later lesson or measurement. |
| 9 — Revisit | Assign a provisional competency score using evidence. | Score/status, evidence path and next revisit date. |

Before every practical activity pass the safety diagnostic in the README. Reuse actual prerequisite evidence from modules 00–04 with its original provenance and date; roadmap availability alone is not evidence of competence. Review powers of two, hexadecimal, quotient and remainder, percentages, byte units, registers and load/store instructions when needed. Use a calculator to check arithmetic, not to replace reasoning. For an independent example, choose values not already answered in a worked example or provided key.

## 2. Workspace, safety and evidence rules

Use paper/cards, an offline calculator and a text editor or notebook. An optional local spreadsheet may use ordinary formulas without macros. An approved browser-based cache simulator may be used on the same bounded synthetic inputs; an independently executed paper-card run is an equally valid operational model route under this module's rules. The paper route does not count as actual browser or hardware observation. If a required model setting is unavailable, use the paper route; do not silently change the model. A supplied hardware specification may replace unavailable inventory, but does not become observed hardware evidence.

Only inspect a personally owned or explicitly authorized host using nonprivileged read-only tools described in the lab guide. Do not disassemble or alter RAM, BIOS/UEFI, voltage, clocks, refresh, ECC or OS policies. Do not dump memory, inspect unrelated processes or physical addresses, allocate excessive RAM, run stress tests, deliberately cause power loss, inject faults or bypass a permission prompt. Do not download or execute unrelated binaries. No paid services, programming, GPU, enterprise hardware or administrator access is required. Stop on errors, resource instability or uncertain authorization; choose a safe alternative and record the limitation. Addresses in this workbook are mathematical labels, never permission to dereference a real address.

Keep evidence private; omit serial numbers, device identifiers, usernames, private paths and confidential contents from shared excerpts. Preserve the raw result in an authorized place if permitted and record a redacted copy with its redaction status. Use bounded traces (the supplied exercise lengths) and small paper diagrams, not large workloads. Review the lab guide before using any tool; this notebook does not provide installation or system-modification instructions.

### 2.1 Evidence vocabulary and boundaries

| Evidence class | What qualifies | Example (illustrative only) | What it does not establish |
|---|---|---|---|
| Supplied/synthetic | Given input or a deliberately invented configuration. | A stated 16 B cache model. | That any physical CPU has that configuration. |
| Predicted | Calculation written before checking or running. | Predict a block and set from a new address. | That a simulator actually returned a hit. |
| Reference-model output | Independent algorithmic calculation or provided expected key. | An expected LRU transition from a reference table. | An actual learner run or independent mastery by copying. |
| Simulator observation | Actual operational model run, with configuration and time. | Recorded transitions from a browser simulator or separately executed paper cards (identify route). | Physical CPU cache contents, timings or throughput. |
| Hardware observation | Actual authorized read-only inventory. | An OS-visible cache capacity from an inspected host. | Exact physical topology when OS scope is unclear, or measured performance. |
| Vendor-reported | Exact model/revision and documentation scope. | A supported transfer rate on a device datasheet. | Currently configured rate or achieved bandwidth. |
| Measured | Actual defined workload, instrument, units, start/end and method. | Reserved here as a classification; no benchmark is required. | Universal behavior, causality or untested performance claims. |
| Derived | Result calculated from explicitly identified inputs. | A capacity conversion from supplied bytes. | Greater certainty than the input evidence supports. |
| Unknown / unavailable | Necessary information not exposed or not verified. | ECC status is not exposed by the permitted inventory. | Zero errors, absence of ECC, or an assumed negative answer. |

Use a primary evidence label and, where necessary, a separate input provenance label. A calculation from a vendor figure is derived from vendor-reported input; it is not measured. A paper model may be an actual model execution if you really manipulate fresh cards/state independently after prediction. A copied expected sequence is reference output, not an execution. Do not promote one evidence class to another just because values agree.

### 2.2 Blank evidence manifest

Choose private logical references such as `L05/attempt-01`, `G/run-D`, `I/retake-02` or `P2/trace-A`. They are examples for your private record, not extra curriculum files. For paper, use page and row references instead of file paths. Do not write imaginary paths as if evidence exists.

| Evidence ID | Date/time and zone | Topic/task and fixture version | Input provenance | Evidence class | Environment, method or tool/version | Private location/page | Limitation/redaction |
|---|---|---|---|---|---|---|---|
| ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ |
| ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ |

## 3. Reusable active-recall entry

Use the following template once for each numbered lesson and again for each lab, project milestone and assessment attempt. Write the prediction in a separate record before revealing any key. An entry is complete only when the reasoning, independent example, verification, correction status, engineering application and evidence are present or honestly marked pending. Do not assign yourself score 2 because the template is filled.

```text
Date / original relative filename:
Attempt ID / independent or guided / reviewer (if any):
Prerequisite recalled / confidence / gap:
Concept in my words and why:
Diagram / assumptions (address width, line size, capacity, units, scope):
Formula with symbol meanings / manual calculation / result:
Fresh variant (different input; source and contract):
Prediction (before run):
Independent observation (tool/version/route, evidence path, timestamp):
Second check / independent method / result:
Discrepancy / first divergent row / root cause / correction / retest:
Engineering use / trade-off / limitation:
Scope deferred (where deeper treatment belongs):
Source ID and exact relevant section / date:
Score 0/1/2 / evidence path / next revisit date:
```

If no observation is appropriate for a theory calculation, record `not performed — mathematical verification only`. If there is no discrepancy, record `none found in checked cases`, not an invented error. You still need at least one documented correction across the module; a deliberately controlled paper-trace error labeled as such is permitted. Keep initial attempts and corrected versions separate.

### 3.1 Worked miniature entry (author illustration, not learner evidence)

**Topic:** lesson 01, addressability. **Assumptions:** a toy 5-bit byte-addressable memory with all address patterns usable; no real host mapping or permissions are implied. **Concept:** an address names a location, even when two locations contain the same byte. **Prediction:** there are 2^5 = 32 addresses, from 0 through 31 (hex 0x00 through 0x1F). Each identifies 1 B, so abstract capacity = 32 B. A 3 B access starting at 29 occupies 29–31 and fits; starting at 30 would require 30–32 and cross the bound.

```text
Address:  28   29   30   31  | 32 (outside model)
          [ ]  [ ]  [ ]  [ ] |
                <---3 B---> |
```

**Second check:** count the inclusive range `31−0+1=32`; for the access starting at 29 use exclusive end `29+3=32`, which equals capacity and is permitted for this bounded example. At 30, `30+3=33`, outside the model. **Fresh variant prompt:** choose a different width, byte width and near-end start; do not use the above answer as independent evidence. **Engineering use:** distinguish buffer bounds from installed memory; access permissions and translation are deferred. **Source for concept:** R01/R13 and lesson 01 when available. **Evidence class:** synthetic and derived; no hardware or simulator run. **Learner score:** not assessed.

## 4. Technical glossary and own-word revision

Short definitions below are reference cues. Rewrite them in your own language and add your own example after the associated lesson. Acronyms alone do not demonstrate understanding. Values in examples are synthetic unless stated otherwise.

| Term | Meaning | Small example or contrast |
|---|---|---|
| Address | Identifier for an addressable location, not the contents. | Two byte locations can both store `0x7A`. |
| Addressability | Size of the unit named by one address. | Byte addressing names 1 B; a 4 B unit model names 4 B. |
| Address space | Set/range of representable addresses under a stated model. | 8-bit unsigned byte addresses give 256 possible locations, not necessarily mapped RAM. |
| Register | Small named processor state or operand storage. | An add can use two already-loaded registers without a new ordinary data load. |
| Cache line | Block of data held/transferred as a cache unit in a model. | A 4 B line starting at 12 contains addresses 12–15. |
| Hit | A requested block is valid and resident in the checked cache. | A second byte of a retained line may hit. |
| Miss | The requested block is absent from the checked cache. | First access to a block in a cold cache misses. |
| Locality | Tendency to reuse data soon or access neighboring data. | Repeated 12 is temporal; 12,13,14 is spatial. |
| Tag | Identifier distinguishing resident blocks within a chosen set. | In model D, block 5 has tag 1 and set 1. |
| Index | Set number chosen by the placement rule. | Block 5 mod 4 = set 1 in D. |
| Offset | Position within a line or another stated unit. | Address 13 has offset 1 within a 4 B line. |
| Way | One candidate slot in a cache set. | A two-way set has two eligible entries. |
| Set | Group of candidate slots for a mapped block. | D has four sets, each one way. |
| Valid | Metadata indicating a resident entry is meaningful. | An invalid slot with matching tag is not a hit. |
| Dirty | In write-back, cached data has changes that require propagation under the policy. | A byte store may mark a line dirty; not data corruption. |
| LRU | Least recently used replacement; victim is the least recently accessed eligible resident. | A hit makes its block most recent in the exact teaching model. |
| SRAM | Static random-access memory, commonly powered feedback storage. | Typically used in CPU caches; volatile. |
| DRAM | Dynamic random-access memory, commonly capacitor-based bit storage. | Main RAM typically uses cells whose charge must be restored. |
| Refresh | Periodic restoration of DRAM state even without software reads. | Refresh is not disk flushing. |
| DIMM | Dual in-line memory module, a physical module. | Two modules do not alone establish two active channels. |
| Channel | Controller data-transfer interface/path to memory. | One assumed 64-bit payload path transfers 8 B per transfer. |
| MT/s | Million transfers per second, effective transfer rate. | 2000 MT/s is 2 billion transfers/s, not another DDR multiplier. |
| Alignment | Requirement that a start address be divisible by a specified byte boundary. | Address 20 is aligned to 4 B. |
| Padding | Unused bytes inserted according to layout rules. | A 1 B field before a 4 B aligned field may need 3 B padding. |
| NUMA | Non-uniform memory access: access costs depend on CPU/memory location. | A node may access its local RAM or another node's RAM. |
| ECC | Error-correcting code, redundant check information protecting a defined error model. | An appropriate code may correct certain errors, not every corruption. |
| SECDED | Single-error correction, double-error detection for a specified codeword/error model. | Correct one flipped bit; detect two without promising double-bit correction. |
| AMAT | Average memory access time in a specified timing model. | Hit time plus miss fraction times additional miss penalty. |
| Volatile | Logical contents need sustaining power. | Ordinary DRAM; this is not a forensic-erasure guarantee. |
| Nonvolatile | Retains information without sustaining power under specified conditions. | Flash storage; retention is not a backup guarantee. |
| Persistence | Durability under a stated failure model. | A store to volatile cache alone is not crash-durable. |
| Coherence | Per-location agreement/serialization of shared cached data. | Another core can obtain updated data via a coherent path. |
| Memory consistency | Permitted ordering and observation of memory operations. | Coherence alone does not guarantee sequential consistency or synchronization. |
| Bandwidth | Amount of transferred data per time under a defined scope. | 8 GB/s = 8 billion B/s. |
| Latency | Duration of one operation between defined endpoints. | 20 ns per modeled access, not an application response time. |
| Memory controller | Coordinates memory requests, timing, refresh and device interfaces. | Controller services reads and writes across supported channels. |

## 5. Formula and unit register

This is a reference sheet for checking your own derivations after studying the relevant lesson. It does not imply every formula applies to every hardware architecture. Before applying any expression, write its inputs, units, assumptions and source. Use decimal MB/GB for powers of 1000 and binary MiB/GiB for powers of 1024. `B` means byte; `bit` means bit. In formulas below, `B_rate` is a byte rate, not the unit symbol B. `floor` rounds down, `ceil` rounds up, `mod` is nonnegative remainder for our nonnegative inputs. `log2` counts bits in power-of-two fields.

| Calculation | Formula and symbols | Conditions / independent check |
|---|---|---|
| Bits and bytes | 1 B = 8 bits; `bytes=bits/8` for whole bytes | For minimum whole-byte storage use `ceil(bits/8)`. |
| Binary/decimal units | 1 KiB=1024 B; 1 MiB=2^20 B; 1 GiB=2^30 B; 1 kB=1000 B; 1 MB=10^6 B; 1 GB=10^9 B | Convert through bytes; keep bits/s and B/s distinct. |
| Address count and capacity | `2^n` locations; `2^n×u` B; n bits, u B per unit | All patterns usable in abstract model. Count last−first+1. |
| Access boundary | Byte addresses `a..a+k−1`; `a+k ≤ N` in zero-based N-byte memory | Positive k, a≥0, no wrap; alignment and access rights separate. |
| Refresh availability | `(T−r)/T` with T total period, r unavailable time | Same time units; stipulated nonoverlap; not a universal DRAM timing. |
| Installed capacity | `m×q` for m identical modules of q bytes | For unequal modules sum capacities; OS usable may differ. |
| Ideal payload peak | `r×10^6×(w/8)×c` B/s, r MT/s, w data bits/path, c equal independent active paths | DDR rate already effective; sum per-path rates if unequal; ECC check bits excluded. |
| Peak utilization | `achieved/peak×100%` | Same direction, payload scope, configuration and units; not CPU utilization. |
| Block / offset | `b=floor(a/L)`, `o=a mod L`; line `bL..bL+L−1` | L bytes per line, a byte address; reconstruct `bL+o`. |
| Sets and ways | `S=C/(L×W)` | C data capacity in bytes, W ways, integral positive S; not metadata. |
| Tag / index | `i=b mod S`, `t=floor(b/S)` | `a=(tS+i)L+o`; F has set 0, no index bits. |
| Address bit split | offset `log2(L)`, index `log2(S)`, tag `n−offset−index` | Power-of-two teaching model; bit lengths sum to n. |
| Hit/miss rate | `H/N`, `M/N`; N=H+M | N positive, same access population; if N=0 both undefined. |
| Two-level serial misses | `m1×m2` | m2 conditional on an L1 miss; one L2 lookup per L1 miss, no extra traffic. |
| Read fill volume | `M×L` B | One full-line fill/miss in read-only M; no other traffic. |
| Write traffic | Model W: `Fills×L`, `WT byte stores×1 B` or `WB dirty evictions×L` | Track fills and writes separately; no flush/merge/background traffic in W. |
| AMAT | `h+m×p` | h lookup/hit time, m miss fraction, p additional miss penalty; serial model. If miss time is total use `(1−m)h+m×total_miss`. |
| Transfer duration | `D/B_rate` seconds | D bytes, B_rate sustained B/s; constant rate; separate startup if not included. |
| Bandwidth | `D/time` B/s | Positive elapsed seconds, same direction and payload; a modeled rate is not a measurement. |
| Time units | 1 s=10^3 ms=10^6 µs=10^9 ns | Convert before summing or dividing. |
| Alignment and padding | aligned start `ceil(a/k)×k`, padding `(k−a mod k) mod k` | k positive byte boundary; do not add padding to already aligned start. |
| Array position | `base+i×stride` for zero-based element i | Stride includes tail padding where appropriate; contiguous within declared address space. |
| NUMA serial weighted mean | `(1−f)×local+f×remote` | f remote fraction; local/remote latencies stipulated; no overlap. |
| Even parity | check bit = ones count mod 2 | Detects odd-number flips, not correction or all even-number errors. |
| ECC redundancy | check/data ×100%; check/(data+check) ×100% | Different denominators; hypothetical codeword, not universal module widths. |

### 5.1 Blank calculation register

| Topic / evidence ID | Input / units / assumptions | Formula / symbols | Substitution and intermediate values | Exact result and rounded display | Independent check | Status |
|---|---|---|---|---|---|---|
| ___ | ___ | ___ | ___ | ___ | ___ | ___ |
| ___ | ___ | ___ | ___ | ___ | ___ | ___ |

When an intermediate ratio is a fraction, retain exact numerator and denominator; round only the final display where needed. For example, a synthetic 7 hits out of 12 is exactly 7/12 and approximately 58.33%. The five misses give 5/12 ≈ 41.67%. Check 7+5=12 and that exact fractions sum to 1. Display rounding can cause apparent tiny differences in other examples; do not force a rounded total.

## 6. Cache model, diagrams and trace records

The canonical read model M below is the shared contract from the roadmap and README. Use it in the later guided and independent lab, project and fresh assessment. It is introduced fully in lesson 08. Do not alter capacity or line size when comparing associativity.

| Model property | Contract |
|---|---|
| Addresses | 9-bit unsigned byte addresses, 0–511 decimal, backing memory 512 B. |
| Cache data capacity | 16 B, excluding tags, valid bits and other metadata. |
| Line size | 4 B, four total lines, one byte requested per read. |
| Initial state | Cold, every way invalid, counts zero for each run. |
| Placement and replacement | Select set, compare valid tags; prefer invalid slot on miss, else exact LRU victim; hit updates recency. |
| Exclusions | No writes, prefetch, coherence, other requesters, timings or background traffic in read traces. |

| Organization | Sets S | Ways W | Tag bits | Index bits | Offset bits |
|---|---:|---:|---:|---:|---:|
| D — direct mapped | 4 | 1 | 5 | 2 | 2 |
| A — two-way set associative | 2 | 2 | 6 | 1 | 2 |
| F — fully associative | 1 | 4 | 7 | 0 | 2 |

```text
D: [ tag 8:4 ][ index 3:2 ][ offset 1:0 ]
A: [ tag 8:3 ][ index 2   ][ offset 1:0 ]
F: [ tag 8:2 ]             [ offset 1:0 ]
```

In F there are zero index bits and one set, not zero sets. Draw four line slots for every organization. The blocks, not individual byte addresses, are stored in the ledger. Every row must state the selected set, whether its matching entry is valid, the H/M decision, any valid resident evicted and the new state. For LRU state lists, choose MRU→LRU order (most recently used to least recently used) and keep it fixed. Invalid slots can be left empty; filling one is not eviction. If tracking physical ways, state your choice of invalid way; differences in way labels alone do not alter membership or recency.

### 6.1 Prediction and independent operational run sheets

**Run header (repeat per run):** fixture ID/version ___; ordered addresses/radix ___; M or other explicitly stipulated model ___; config D/A/F ___; n ___; L ___; C ___; W ___; S ___; cold reset confirmed ___; policy ___; request width ___; excluded traffic ___; prediction timestamp ___; independent route (paper cards/browser) ___; tool/version/access date ___; actual run time ___; evidence reference ___.

First calculate the predicted ledger. Hide it, reset all sets and counters, then perform a separate operational run (e.g. physically move cards or use an approved simulator). Do not just recopy your prediction. For a browser run, use the documented settings and preflight in the lab, not guessed commands. For a card run, draw the sets and ways, keep each set's ordered list, move a hit to the front, and remove the last valid resident only when no empty eligible slot exists. A record of actual transitions is required even on paper.

| Step | Address (radix) | Block b | Offset o | Set i | Tag t | Selected set before (MRU→LRU) | H/M | Victim block or none | All sets after (MRU→LRU) |
|---:|---|---|---|---|---|---|---|---|---|
| 1 | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ |
| 2 | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ |
| … | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ |

Use separate copies for prediction and observed operational state. A second ledger comparison should identify the first divergent row, not merely final counts. For every row independently reconstruct `a=(t×S+i)×L+o`. Check `0≤o<L`, `0≤i<S`, correct set membership, maximum W entries per set and no repeated resident block within a set. H+M=N; fills=M in M. The LRU list ordering is evidence of the replacement decision.

| Fixture / config | H | M | N | Hit rate | Miss rate | Fills / bytes | Predicted or observed route | AMAT assumptions / value if requested |
|---|---|---|---|---|---|---|---|---|
| ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ |

### 6.2 Required lesson-08 notes exercise

After lesson 08, explain why decimal byte addresses 0 and 16 map to the same set in D but can both remain resident in A. Start from cold, trace `0,16,0,16`, and explain the distinction between placement, validity, hit, replacement and eviction. Check the stated roadmap example only after attempting it. **Reference reasoning (not a run):** blocks 0 and 4, offset 0; D sets `0 mod 4=0`, `4 mod 4=0`, distinct tags 0 and 1, one eligible way, so alternating misses (M M M M). A maps both to set 0 (`0 mod 2=0`, `4 mod 2=0`), tags 0 and 2, two eligible ways, so M M H H; F also M M H H. The third different block mapped to the same full A set could evict a resident. This is a specific trace in M, not a universal monotonic improvement guarantee.

**Fresh exercise:** select a different pair of valid byte addresses that map to the same D set and distinct blocks; explain whether both fit A. Choose the values before checking. Write a trace including a repeated address and a nearby byte in the same line; compute predictions and then independently execute it from cold in D and A. For additional verification, try F. Record the difference between reuse potential and actual hits, and check your mapping by reconstruction. Do not reuse the reference trace as your independent evidence.

### 6.3 Separate write model W (lesson 09 only)

Do not mix read-only M metrics with W. For W use D's geometry, byte reads/stores, initially zero backing bytes, cold cache, write-allocate for both comparison policies, fill before writing on a miss. Each fill is 4 B; WT sends one byte per store, WB writes 4 B per dirty eviction. Ignore merging, buffers, final flush and other traffic. A no-write-allocate case must be separately declared; it forwards a store miss without a line fill. These are pedagogical rules, not physical bus-transaction measurements.

| Step / R or W | Address / store value | Set/tag and H/M | Resident block before→after | Valid/dirty before→after | Victim / writeback | Backing values before→after | Fill bytes | Write bytes |
|---|---|---|---|---|---|---|---:|---:|
| ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ |

Use separate ledgers for WT and WB, and reset backing bytes for each run. Explain why dirty means modified, not corrupted; why a clean eviction requires no writeback in W; why number of transfers and bytes are different metrics. Verify final backing bytes against the last propagated writes, not automatically all cached values. Keep coherence, memory consistency and durability as different concepts.

## 7. Architecture and inventory notebook

Use these diagrams as conceptual scaffolds. Recreate them independently with meaningful labels, not as vendor diagrams. The root README and later lessons explain the mechanisms. Hardware levels, sharing and device routing can differ.

```text
Register operands <--> execution units
                           |
                      load/store path
                           v
                 L1D -> L2 -> L3 (if present)
                           |
                     memory controller
                           |
                          DRAM
                           ^
                           | software/I/O-mediated transfer
                           v
                         SSD/HDD
```

Record a register-only operation separately from a cacheable load. Draw a hit and miss path; do not assert that every miss reaches DRAM or SSD. Mark volatile and nonvolatile resources and show a persistence boundary without claiming an ordinary store is durable.

| Level / feature | Value and displayed unit | Scope (per core/cluster/socket/node/system) | Environment (physical/VM/WSL/container/supplied) | Source and evidence class | Uncertainty / not exposed |
|---|---|---|---|---|---|
| Registers (conceptual) | ___ | ___ | ___ | ___ | ___ |
| L1I / L1D | ___ | ___ | ___ | ___ | ___ |
| L2 / L3 if present | ___ | ___ | ___ | ___ | ___ |
| Cache-line size | ___ | ___ | ___ | ___ | ___ |
| Installed/usable RAM | ___ | ___ | ___ | ___ | ___ |
| Memory module(s), active rate and channel scope | ___ | ___ | ___ | ___ | ___ |
| Controller / NUMA nodes | ___ | ___ | ___ | ___ | ___ |
| ECC capability / enabled / reporting | ___ | ___ | ___ | ___ | ___ |
| Secondary storage | ___ | ___ | ___ | ___ | ___ |

Keep per-level totals and scope separate; never add cache size to installed RAM. Rate labels may differ by tool. Do not assume a DIMM count reveals active channel configuration or that an OS-reported topology is the host's physical topology. Label unknown fields separately. If using a supplied S0/S1/S2/S3 case, record its version/source rather than relabeling it as an observed machine. Do not merge synthetic and real values into one invented machine.

### 7.1 Layout, bandwidth, locality and reliability worksheets

| Layout field | Size B | Alignment B | Unaligned next free offset | Aligned offset | Internal padding B | Inclusive byte range |
|---|---:|---:|---:|---:|---:|---|
| ___ | ___ | ___ | ___ | ___ | ___ | ___ |

Record base ___; record alignment ___; tail padding ___; total size/stride ___; payload bytes ___; next record address ___; line size ___; crossing example ___; virtual/physical scope ___. Verify no gaps except padding, no overlap, size=payload+internal+tail padding, and each field starts at the required alignment. The toy ABI is not a universal language layout.

| Capacity/rate case | Module sizes and scope | Rated vs configured rate (MT/s) | Active independent paths / payload bits | Calculated peak and units | Achieved rate if genuinely known | Limitation |
|---|---|---|---|---|---|---|
| ___ | ___ | ___ | ___ | ___ | ___ | ___ |

| Locality or latency case | Sequence / access assumptions | Spatial/temporal explanation | Counts and denominator | h, p or sustained bandwidth | Derived result and units | What is not measured |
|---|---|---|---|---|---|---|
| ___ | ___ | ___ | ___ | ___ | ___ | ___ |

| ECC / reliability case | Protection scope and stated code | Reported event or synthetic input | Expected detection/correction | What is unknown | Safe action / reason |
|---|---|---|---|---|---|
| ___ | ___ | ___ | ___ | ___ | ___ |

### 7.2 Required lesson-13 notes exercise

After lesson 13, explain why an unavailable ECC status is not evidence of non-ECC memory. Distinguish hardware capability, enabled system protection, reporting coverage and on-die ECC. Explain how a zero reported corrected-error count differs from an unknown reporting facility. Record an independently constructed synthetic case involving a corrected error and a detected uncorrectable error, including the assumed protected codeword and appropriate escalation (not a claim about actual hardware). No fault injection or configuration changes. Record the source ID and evidence class, then write a fresh explanation without looking at the reference.

## 8. Lesson-by-lesson active-recall register

Use the original file paths below. At this release lesson files 01–13 are scheduled, not completed. These prompts are starter questions and planning cues, not substitutes for their eventual full explanations or fresh mastery tests. Complete one independent example for each lesson using the template in Section 3, including a diagram where applicable, source, second method, trade-off and deferred depth. Avoid assessment fixtures G, I, P1/P2 and T for your own warm-up examples; use fresh small inputs.

### 8.1 `01-memory-addresses-address-space-and-addressability.md`

**Recall:** Address versus contents; address width versus addressability.

**Independent example to construct:** Choose a fresh width and multi-byte access near the end of a bounded space; calculate count, abstract capacity and boundary.

**Verification cue:** Draw labeled boxes; check last−first+1 and exclusive end.

**Depth boundary:** Virtual translation and real mapping in later OS memory management.

**Source IDs:** R01, R03, R13, R14. Record exact consulted section and access date in Section 10.

**Your record:** attempt/evidence ___; formula or diagram reference ___; prediction ___; second check ___; error/correction ___; engineering use and trade-off ___; score/status ___; revisit ___.

### 8.2 `02-registers-cache-ram-and-secondary-storage-hierarchy.md`

**Recall:** Registers, cache, RAM and persistent storage; representative hit and miss paths.

**Independent example to construct:** Draw a fictitious hierarchy and distinguish register-only instruction, cacheable load and file-backed I/O.

**Verification cue:** Explain two paths aloud; label optional L3 and volatile levels.

**Depth boundary:** Detailed I/O, paging and specific cache topology.

**Source IDs:** R01, R02, R03. Record exact consulted section and access date in Section 10.

**Your record:** attempt/evidence ___; formula or diagram reference ___; prediction ___; second check ___; error/correction ___; engineering use and trade-off ___; score/status ___; revisit ___.

### 8.3 `03-volatile-versus-nonvolatile-memory.md`

**Recall:** Volatility, retention, durability and backup.

**Independent example to construct:** Create a fresh hypothetical unsaved-update/failure scenario and classify storage technologies.

**Verification cue:** Explain where the data exists and what is guaranteed versus unknown.

**Depth boundary:** Filesystem/device flush semantics and recovery protocols.

**Source IDs:** R01, R02. Record exact consulted section and access date in Section 10.

**Your record:** attempt/evidence ___; formula or diagram reference ___; prediction ___; second check ___; error/correction ___; engineering use and trade-off ___; score/status ___; revisit ___.

### 8.4 `04-sram-dram-and-memory-refresh.md`

**Recall:** Powered feedback, capacitor charge, read/restore and refresh.

**Independent example to construct:** Choose a new hypothetical refresh-unavailable period and calculate availability.

**Verification cue:** Draw both cells conceptually; cross-check available plus unavailable equals total.

**Depth boundary:** JEDEC timings and transistor sizing.

**Source IDs:** R01, R02, R05. Record exact consulted section and access date in Section 10.

**Your record:** attempt/evidence ___; formula or diagram reference ___; prediction ___; second check ___; error/correction ___; engineering use and trade-off ___; score/status ___; revisit ___.

### 8.5 `05-ram-capacity-memory-channels-and-bandwidth.md`

**Recall:** Capacity, modules, channels, MT/s and payload width.

**Independent example to construct:** Choose a new synthetic population and rate; calculate total capacity and ideal peak, compare equivalent subchannel accounting.

**Verification cue:** Check dimensions, bytes per transfer and no DDR multiplier twice.

**Depth boundary:** Detailed DRAM addressing and scheduling.

**Source IDs:** R04, R05, R06, R14. Record exact consulted section and access date in Section 10.

**Your record:** attempt/evidence ___; formula or diagram reference ___; prediction ___; second check ___; error/correction ___; engineering use and trade-off ___; score/status ___; revisit ___.

### 8.6 `06-cache-lines-and-spatial-temporal-locality.md`

**Recall:** Cache lines, spatial/temporal reuse and potential eviction.

**Independent example to construct:** Choose fresh addresses and line size, find ranges and offsets and compare neighboring/repeated/strided access.

**Verification cue:** Reconstruct addresses and trace a line boundary.

**Depth boundary:** Prefetch implementation and workload measurement.

**Source IDs:** R01, R03, R17. Record exact consulted section and access date in Section 10.

**Your record:** attempt/evidence ___; formula or diagram reference ___; prediction ___; second check ___; error/correction ___; engineering use and trade-off ___; score/status ___; revisit ___.

### 8.7 `07-l1-l2-l3-cache-and-cache-hits-misses.md`

**Recall:** Hit/miss and conditional denominators.

**Independent example to construct:** Invent a nested count with consistent total and determine local/global rates.

**Verification cue:** Verify conservation of requests and zero-access undefined rates.

**Depth boundary:** Multi-level inclusion and speculation mechanisms.

**Source IDs:** R01, R03, R17. Record exact consulted section and access date in Section 10.

**Your record:** attempt/evidence ___; formula or diagram reference ___; prediction ___; second check ___; error/correction ___; engineering use and trade-off ___; score/status ___; revisit ___.

### 8.8 `08-cache-mapping-associativity-and-eviction-intuition.md`

**Recall:** Placement, valid/tag check, associativity, exact LRU and eviction.

**Independent example to construct:** Complete Section 6.2, then trace a fresh pair/sequence in M with D/A/F at equal data capacity.

**Verification cue:** Reconstruct addresses, check per-set capacity and independently update recency.

**Depth boundary:** Hardware replacement approximations and timing.

**Source IDs:** R01, R03, R17. Record exact consulted section and access date in Section 10.

**Your record:** attempt/evidence ___; formula or diagram reference ___; prediction ___; second check ___; error/correction ___; engineering use and trade-off ___; score/status ___; revisit ___.

### 8.9 `09-write-through-write-back-and-cache-coherence-intuition.md`

**Recall:** Write policy, allocation, dirty evictions, coherence and consistency.

**Independent example to construct:** Choose a new bounded W trace; independently compare WT/WB, and separately a store-miss allocation case.

**Verification cue:** Track backing bytes, dirty victims and write/fill traffic.

**Depth boundary:** Detailed coherence protocols and language memory models.

**Source IDs:** R03, R07, R08, R16, R20. Record exact consulted section and access date in Section 10.

**Your record:** attempt/evidence ___; formula or diagram reference ___; prediction ___; second check ___; error/correction ___; engineering use and trade-off ___; score/status ___; revisit ___.

### 8.10 `10-memory-latency-versus-bandwidth.md`

**Recall:** Latency, bandwidth, transfer duration, AMAT and workload assumptions.

**Independent example to construct:** Choose distinct synthetic transfer and timing inputs; compare serial dependent and streaming workloads.

**Verification cue:** Verify units, conditional miss penalty and weighted-average equivalence.

**Depth boundary:** Advanced microbenchmarking and timing models.

**Source IDs:** R01, R03, R04, R14. Record exact consulted section and access date in Section 10.

**Your record:** attempt/evidence ___; formula or diagram reference ___; prediction ___; second check ___; error/correction ___; engineering use and trade-off ___; score/status ___; revisit ___.

### 8.11 `11-alignment-padding-and-contiguous-memory.md`

**Recall:** Alignment, padding, stride and contiguity.

**Independent example to construct:** Invent a fresh explicitly assumed ABI record with different fields and compare an allowed reordered variant.

**Verification cue:** Verify alignment, total size and next record start, plus line crossing.

**Depth boundary:** Actual compiler ABI, physical mapping and tensor library layouts.

**Source IDs:** R13, R12, R03. Record exact consulted section and access date in Section 10.

**Your record:** attempt/evidence ___; formula or diagram reference ___; prediction ___; second check ___; error/correction ___; engineering use and trade-off ___; score/status ___; revisit ___.

### 8.12 `12-memory-controllers-and-numa-awareness.md`

**Recall:** Controller roles and local/remote NUMA access.

**Independent example to construct:** Draw a new synthetic node diagram and calculate weighted average for a stipulated remote fraction.

**Verification cue:** Check weights sum to 1 and result lies between endpoint latencies.

**Depth boundary:** OS allocation policy and NUMA tuning.

**Source IDs:** R05, R09, R10, R15. Record exact consulted section and access date in Section 10.

**Your record:** attempt/evidence ___; formula or diagram reference ___; prediction ___; second check ___; error/correction ___; engineering use and trade-off ___; score/status ___; revisit ___.

### 8.13 `13-ecc-memory-and-memory-reliability.md`

**Recall:** Parity, ECC, SECDED and protection scope.

**Independent example to construct:** Complete Section 7.2 and choose fresh parity and check-bit overhead examples.

**Verification cue:** Count ones and compare check/data versus check/total; classify unknown separately.

**Depth boundary:** Detailed code design, error injection and recovery mechanisms.

**Source IDs:** R05, R11, R18, R19. Record exact consulted section and access date in Section 10.

**Your record:** attempt/evidence ___; formula or diagram reference ___; prediction ___; second check ___; error/correction ___; engineering use and trade-off ___; score/status ___; revisit ___.

## 9. Discrepancy, correction and fresh retest

Do not erase an initial mistake. Identify the first place where your reasoning or operational result differs, explain the cause, correct the rule and solve a fresh problem. A correction can be a controlled mistake deliberately introduced in a paper trace, clearly labeled as such. This does not count as a real learner error unless you made it yourself. One documented correction is a minimum across the notebook; every actual unresolved discrepancy requires remediation.

| Error category | Diagnostic question | Safe correction method |
|---|---|---|
| Address/radix/width | Did I treat hex as decimal or confuse count and last address? | Reconvert, check inclusive/exclusive bounds and reconstruct. |
| Capacity and units | Did I use GB where GiB was intended or bits where bytes were required? | Normalize through B and time in seconds. |
| Channels/rate | Did I infer active channels from module count, double DDR, or count subchannels twice? | Re-establish payload width and active path assumptions. |
| Cache geometry | Did I change C or L between runs or divide by ways instead of sets? | Recompute sets, ways, bit split, and reset every run. |
| Block identity / valid | Did I compare byte addresses or accept an invalid tag? | Use block number, set and valid/tag comparison. |
| Recency and eviction | Did I update LRU only on misses or evict an invalid entry? | Compare first divergent row and redo ordered state. |
| Rate / timing | Did I mix local/global populations or total/additional miss penalty? | Write denominator and time endpoints explicitly. |
| Writes | Did I assume every eviction writes back or combine WT/WB totals? | Reset, declare allocation and track dirty backing state. |
| Layout | Did I omit tail padding or assume virtual equals physical contiguity? | Recompute each aligned field and stride. |
| Reliability | Did I infer no ECC from missing data or equate on-die and host ECC? | Record unknown and exact protection/reporting scope. |
| Evidence | Did I call a prediction, supplied spec or answer key a measurement? | Relabel evidence, preserve raw record and perform fresh independent work. |

### 9.1 Controlled correction illustration (not a learner run)

For an invented M/A trace `12,20,12,28`, blocks are 3,5,3,7, all set 1. A careless paper algorithm that forgets to update recency on hits might evict block 3 at step 4. Correct MRU→LRU states are `[3]`, `[5,3]`, `[3,5]`, `[7,3]`; the final victim is block 5. Correct H/M is M M H M. The divergence is at step 3 (recency), even though the H/M sequence can still match. At step 4, the wrong victim exposes the hidden error. Reconstruct block 7's address `7×4+0=28`. This is an authored controlled illustration, not observed simulator evidence or a completed correction for the learner. Use a genuinely fresh trace to establish your own correction and verify full state, not just counts.

| Correction ID / date | Original attempt reference | Wrong assumption/result | First divergent step | Correct rule and revised result | Fresh input and prediction | Independent retest evidence | Status / next review |
|---|---|---|---|---|---|---|---|
| ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ |
| ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ |

For an unsafe condition, stop and record the incident and safe remediation, not a second unauthorized attempt. No score compensates for safety or evidence-integrity failure.

## 10. Source and verification register

The roadmap maintains R01–R20 (R16a is a platform subentry). The notes file explicitly requires source IDs and exact relevant sections. Use the necessary lesson-linked sources, not a whole standard as a beginner. The entries below retain the roadmap's identifiers and resource titles/links for lookup. Record what you actually read, version and access date; do not mark consultation complete because a link is listed. Device-specific facts need exact model/firmware/OS scope. Verify the local version of any approved tool before use. University concepts and vendor descriptions are not measurements of your host or proof of full standards conformance.

| ID | Reference (roadmap lookup) |
|---|---|
| R16 | util-linux / procps / Linux man-pages via man7.org, [lscpu(1)](https://man7.org/linux/man-pages/man1/lscpu.1.html), [free(1)](https://man7.org/linux/man-pages/man1/free.1.html), [proc_meminfo(5)](https://man7.org/linux/man-pages/man5/proc_meminfo.5.html) |
| R01 | MIT OpenCourseWare, 6.004 Computation Structures (Spring 2017), [14.1 Annotated Slides](https://ocw.mit.edu/courses/6-004-computation-structures-spring-2017/pages/c14/c14s1/) |
| R02 | MIT OpenCourseWare, 6.004 (Spring 2017), [5.1 Annotated Slides](https://ocw.mit.edu/courses/6-004-computation-structures-spring-2017/pages/c5/c5s1/) |
| R03 | Cornell CS 3410 (Spring 2026), [Caches](https://courses.cs.cornell.edu/cs3410/2026sp/notes/caches.html) |
| R04 | Intel support, [Theoretical Maximum Memory Bandwidth for Intel Core X-Series Processors](https://www.intel.com/content/www/us/en/support/articles/000056722/processors/intel-core-processors.html) |
| R05 | Micron, [DDR5 DRAM technology and feature comparison](https://www.micron.com/products/memory/dram-components/ddr5-sdram) |
| R06 | Kingston, [DDR4 vs DDR5 DRAM: Differences in Performance, Compatibility, and Platform Support](https://www.kingston.com/en/blog/pc-performance/ddr-memory-generation-differences) |
| R07 | Arm Community, [Memory access ordering — an introduction](https://developer.arm.com/community/arm-community-blogs/b/architectures-and-processors-blog/posts/memory-access-ordering---an-introduction) |
| R08 | Linux kernel documentation, [Memory barriers](https://docs.kernel.org/core-api/wrappers/memory-barriers.html) |
| R09 | Linux kernel documentation, [What is NUMA?](https://docs.kernel.org/mm/numa.html) |
| R10 | Linux kernel documentation, [NUMA Memory Policy](https://docs.kernel.org/admin-guide/mm/numa_memory_policy.html) |
| R11 | Linux kernel documentation, [Error Detection and Correction Devices](https://docs.kernel.org/driver-api/edac.html) |
| R12 | Microsoft Learn, [x64 ABI conventions](https://learn.microsoft.com/en-us/cpp/build/x64-software-conventions) |
| R13 | RISC-V International, [RV32I Base Integer Instruction Set, Version 2.1](https://docs.riscv.org/reference/isa/unpriv/rv32) |
| R14 | NIST, [Binary prefixes](https://physics.nist.gov/cuu/Units/binary.html) |
| R15 | Microsoft Learn, [Win32_Processor](https://learn.microsoft.com/en-us/windows/win32/cimwin32prov/win32-processor), [Win32_PhysicalMemory](https://learn.microsoft.com/en-us/windows/win32/cimwin32prov/win32-physicalmemory) |
| R16a | Apple Developer, [Determining system capabilities](https://developer.apple.com/documentation/kernel/1387446-sysctlbyname/determining_system_capabilities), [Addressing architectural differences in macOS code](https://developer.apple.com/documentation/Apple-Silicon/addressing-architectural-differences-in-your-macos-code) |
| R17 | University of Michigan EECS 370, [Cache Simulator](https://vhosts.eecs.umich.edu/370simulators/cache/simulator.html) |
| R18 | Micron, [What is ECC memory?](https://www.micron.com/about/micron-glossary/ecc-memory) |
| R19 | Linux kernel documentation, [Scrub Control](https://docs.kernel.org/edac/scrub.html) |
| R20 | Ripes official repository, [Cache simulation documentation](https://github.com/mortbopet/Ripes/blob/master/docs/cache_sim.md), [Release notes and downloads](https://github.com/mortbopet/Ripes/releases) |

### 10.1 Blank source record

| Claim / formula / evidence ID | Source ID and exact section | Source revision / access date | What the source supports | Independent check | Limits or unresolved question |
|---|---|---|---|---|---|
| ___ | ___ | ___ | ___ | ___ | ___ |
| ___ | ___ | ___ | ___ | ___ | ___ |

Record the prior module evidence and learning method when reused; record its original date and location. A source may support a formula but cannot certify your substitution or arithmetic. Retain both source check and calculation check. If a source is unavailable, state that fact and use a relevant authorized alternative; never invent a reference or treat unknown as fact.

## 11. Lab, project and assessment records

Use the same entry template and ledgers for each activity; preserve supplied fixtures and metadata. The separate files provide their full procedures and keys. These are planned targets at this release, not a report of completed work.

| Activity | Original file | Evidence to record | Status |
|---|---|---|---|
| Lab orientation | `Labs/README.md` | Safe route, tool preflight or paper fallback, environment and evidence scope | Not assessed |
| Guided lab G | `Labs/01-map-memory-hierarchy-and-predict-locality-guided-lab.md` | Hierarchy map, predictions, actual operational traces, corrections | Not assessed |
| Independent lab I | `Labs/02-independent-practice-and-evidence.md` | Independent D/A/F runs, state/victim ledgers, metrics, retest | Not assessed |
| Formative | `practice-questions.md` | All 39 first attempts, missed concepts, fresh explained retests | Not assessed |
| Project orientation | `Projects/README.md` | Scope, prerequisites, required deliverables | Not assessed |
| Project rubric | `Projects/project-acceptance-criteria.md` | P01–P12 evidence and separate vetoes | Not assessed |
| Assessed project P1/P2 | `Projects/01-map-memory-hierarchy-and-predict-locality.md` | All six runs, comparisons, auxiliary cases, fresh reproduction and report | Not assessed |
| Final assessment T | `module-review-and-mastery-check.md` | Fresh knowledge questions and three independently executed operational traces, auxiliary evidence, exit record | Not assessed |

The project requires all twelve criteria at 2 (24/24), both safety and evidence-integrity vetoes passed, and fresh independent reproduction as prescribed by its rubric. Guided work is at most score 1 by itself. For formative practice, all 39 questions should eventually be correct with explanation and fresh retesting of misses; an aggregate alone is insufficient. Final mastery has independent gates, not an average of notebook marks. Actual authorized hardware inventory is optional; a supplied hardware case is legitimate if clearly labeled. The operational practical runs are mandatory, but either the approved browser or an independently executed paper-card route is acceptable. If neither genuine route is completed, the practical gate remains pending.

## 12. Competency tracker, phase reviews and completion

Use the inherited scale consistently: 0 = cannot explain/perform or incorrect/missing evidence on an assessed attempt; 1 = partial or guided; 2 = independently correct, explained and reproducibly verified. `Not assessed` is distinct from 0. Record original and fresh retest scores separately; do not average them or assign score 2 to a copied key. The notes are a support record, not a substitute for the assessment file.

| Lesson | Independent example location | Verification location | Original score/status | Gap / fresh retest reference | Retest score/date | Next review |
|---|---|---|---|---|---|---|
| 01 — memory addresses address space and addressability | ___ | ___ | Not assessed | ___ | ___ | ___ |
| 02 — registers cache ram and secondary storage hierarchy | ___ | ___ | Not assessed | ___ | ___ | ___ |
| 03 — volatile versus nonvolatile memory | ___ | ___ | Not assessed | ___ | ___ | ___ |
| 04 — sram dram and memory refresh | ___ | ___ | Not assessed | ___ | ___ | ___ |
| 05 — ram capacity memory channels and bandwidth | ___ | ___ | Not assessed | ___ | ___ | ___ |
| 06 — cache lines and spatial temporal locality | ___ | ___ | Not assessed | ___ | ___ | ___ |
| 07 — l1 l2 l3 cache and cache hits misses | ___ | ___ | Not assessed | ___ | ___ | ___ |
| 08 — cache mapping associativity and eviction intuition | ___ | ___ | Not assessed | ___ | ___ | ___ |
| 09 — write through write back and cache coherence intuition | ___ | ___ | Not assessed | ___ | ___ | ___ |
| 10 — memory latency versus bandwidth | ___ | ___ | Not assessed | ___ | ___ | ___ |
| 11 — alignment padding and contiguous memory | ___ | ___ | Not assessed | ___ | ___ | ___ |
| 12 — memory controllers and numa awareness | ___ | ___ | Not assessed | ___ | ___ | ___ |
| 13 — ecc memory and memory reliability | ___ | ___ | Not assessed | ___ | ___ | ___ |

### 12.1 Module-level gate record

| Gate | Evidence location / date | Status |
|---|---|---|
| Prior readiness and safety | ___ | Not assessed |
| Thirteen core lesson competencies (at prescribed depth) | ___ | Not assessed |
| Guided and independent labs | ___ | Not assessed |
| Formative gaps resolved | ___ | Not assessed |
| Project acceptance and fresh reproduction | ___ | Not assessed |
| Fresh knowledge test and critical questions | ___ | Not assessed |
| Fresh practical T, all required operational runs | ___ | Not assessed |
| Safety veto | ___ | Not assessed |
| Evidence-integrity veto | ___ | Not assessed |
| Final module exit decision | ___ | Not assessed |

Use the detailed final assessment rules in the scheduled mastery file rather than inventing new passing thresholds. Safety and evidence integrity are separate pass/fail gates. For every gap record a targeted correction and retest on fresh input, preserve both original and corrected evidence, and obtain authorized alternatives if tools are blocked. No real learner scores are pre-filled.

### 12.2 Review cadence (suggested study habit, not an added gate)

At the end of each session, recall definitions without notes, reconstruct one diagram, recompute one calculation, classify evidence, and schedule the next revisit. On the next study day, retest the weakest concept with changed inputs. After each roadmap phase, review the corresponding entries and choose a fresh transfer problem. Before the independent lab, project and final assessment, inspect unresolved gaps and practice the required method rather than memorizing the provided keys. Keep notes short enough to retrieve quickly yet detailed enough for someone else to reproduce each important calculation.

| Phase | Review focus | Date / unresolved gap / next retest |
|---|---|---|
| 0 | Safety, entry diagnostic, working record | ___ |
| 1 | 01–04 address, hierarchy, volatility, cell mechanisms | ___ |
| 2 | 05–07 capacity, channels, locality, rates | ___ |
| 3 | 08–09 mapping, LRU, writes/coherence | ___ |
| 4 | 10–13 timing, alignment, NUMA, ECC | ___ |
| 5 | Guided/independent operational evidence and formative gaps | ___ |
| 6 | Project acceptance and fresh mastery assessment | ___ |

### 12.3 Notes completion checklist

- [ ] Thirteen theory entries contain at least one independently solved example each, with intermediate values and units.
- [ ] Relevant diagrams, assumptions, terminology and equations are understandable in my own words.
- [ ] Every calculation is labeled and checked independently; unknowns and limitations remain visible.
- [ ] Lesson 08 required conflict example and a fresh address-pair verification are documented.
- [ ] Lesson 13 required unknown-ECC explanation and fresh reliability reasoning are documented.
- [ ] Predictions, reference outputs, actual model observations and any authorized hardware observations remain separate.
- [ ] At least one correction is documented, and all actual errors have fresh retests or are explicitly pending.
- [ ] Source IDs, exact sections, dates and actual private evidence locations are recorded.
- [ ] Lab, project and assessment records use the required separate fixtures and preserve independence.
- [ ] No copied key is claimed as independent work, no observation is invented, and safety is maintained.

Completing these records supports later assessment but does not itself establish mastery. Final module readiness requires all prescribed independent competencies and gates, including actual operational model execution, project acceptance and cleared vetoes. Only after those are satisfied and explicit instruction is given should the learner proceed to `06-Storage-Devices-and-Data-Persistence/`. Stage 0 is not complete at this module.

## 13. Next scheduled instructional file

`01-memory-addresses-address-space-and-addressability.md` — learn to distinguish addresses from stored data and compute address-space capacity, addressable units, byte access ranges and boundary conditions. Keep this notebook active throughout all thirteen lessons. Return to the module [README.md](README.md) for the study order. Do not alter the canonical curriculum or begin the next file without explicit instruction.
