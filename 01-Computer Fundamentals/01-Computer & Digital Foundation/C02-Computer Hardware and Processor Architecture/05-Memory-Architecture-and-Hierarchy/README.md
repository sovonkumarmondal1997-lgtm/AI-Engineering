# 05-Memory-Architecture-and-Hierarchy

**Module entry guide | Version 1.0 | Level: complete beginner with the preceding foundations**

| Curriculum level | Original directory |
|---|---|
| Discipline | `01-Computer Fundamentals/` |
| Stage | `01-Computer & Digital Foundation/` |
| Category | `C02-Computer Hardware and Processor Architecture/` |
| Module | `05-Memory-Architecture-and-Hierarchy/` |

**Previous module:** `04-CPU-Organization-and-Instruction-Execution/`.

**Next module after demonstrated mastery:** `06-Storage-Devices-and-Data-Persistence/`.

## 1. Start here — purpose and how to study

A processor can perform operations only when the required instructions and values are available to it. A computer needs a way to retain those values and retrieve them efficiently. Memory architecture is the organization of the resources and paths that make this possible. Rather than make all storage equally large, fast and expensive, a system uses several layers with different properties.

Think of a desk, a nearby shelf and a storage room. The desk can hold a few frequently used items, the shelf more, and the storage room much more. Retrieving an item depends on where it is and whether it is already nearby. This analogy explains the motivation, not a precise hardware implementation. In a computer, registers provide operands to execution units; hardware caches retain selected memory blocks; main memory holds working data; and secondary storage usually retains files across power loss. Data movement between these layers is not always managed by the same mechanism.

You will learn to reason about **addresses, capacity, locality, access time, data movement and reliability**, and to test your reasoning with a small, fully specified cache model. You will not need to build a physical memory circuit or write a program to complete this module. Your final output is a reproducible investigation report, not a benchmark or a claim that you optimized an actual processor.

Follow the route in Section 5. Begin with the readiness check, choose a safe study route and set up the notes ledger. Study topics 01–13 in order, then the guided lab, independent lab, formative questions, project (read rubric first) and fresh module review. Record your predictions before consulting answer keys. Only advance after actual demonstrated mastery, not after reading every file.

**Navigation status:** this release develops only the root `README.md`. The other 22 entries are the prescribed planned files. Their relative Markdown links are intentional future navigation targets, not claims that those files already exist. Once each file is delivered, place it at its exact path; do not rename it to make the link work. This file is distinct from `Labs/README.md` and `Projects/README.md`.

## 2. Learning outcomes and appropriate depth

By the end, independently:

1. Calculate address counts, abstract byte capacities, inclusive address ranges, line offsets, aligned starts and exact storage conversions.
2. Draw a conceptual hierarchy from processor registers and execution units through caches, memory controller and main memory to secondary storage. Explain register-only operations and the software/I/O boundary.
3. Distinguish volatility, persistence, durability and backup; explain SRAM, DRAM and periodic refresh without using universal timing assumptions.
4. Interpret capacity, DIMMs, channels, payload widths and effective data rates; calculate theoretical memory bandwidth and distinguish it from achieved measurements.
5. Identify spatial and temporal locality, predict cold-cache hits/misses and calculate local and global rates with correct denominators.
6. Decode tag, set index and byte offset, compare direct-mapped, two-way and fully associative organizations at equal data capacity, and track valid entries, victims and LRU (least recently used) state.
7. Explain write-through/write-back and write allocation; track a dirty-line eviction; distinguish coherence from memory consistency and crash durability.
8. Calculate simplified average memory access time (AMAT), bandwidth and transfer duration under explicit assumptions; explain why these are not measured performance.
9. Draw assumed aligned layouts including internal and tail padding, explain stride and contiguity; distinguish virtual and physical address-space organization.
10. Explain memory controllers, NUMA (non-uniform memory access), local versus remote paths and ECC (error-correcting code) coverage/limitations. Calculate illustrative reliability overhead and weighted latency without claiming actual system values.
11. Produce a reproducible source-labeled hierarchy map, independently predicted and executed model traces, comparison, corrections and defensible conclusions.

### 2.1 Depth contract

| Depth | Required now | Examples |
|---|---|---|
| Core mastery (M) | Explain and independently calculate/trace as applicable | Lessons 01–11; controller/NUMA/ECC core conceptual and specified calculations in 12–13 |
| Introductory awareness (I) | Recognize mechanisms and limitations, not implementation | Cache inclusion, prefetch, channel interleaving, DRAM commands, coherence protocols, address translation, advanced ECC codes |
| Deferred (D) | Know which later module owns the subject | Electrical/timing standards, semiconductor design, detailed controller scheduling, complete coherence protocols, OS paging, real microbenchmarks, GPU VRAM, distributed NUMA tuning |

Do not treat an illustrative cache as the architecture of every CPU. L3 is optional; line sizes, sharing, topology, write policies and replacement policies vary. The 9-bit/16 B teaching cache used later is deliberately small, not a recommendation for building a real processor. Hardware-specific behavior must be tied to an exact documented or observed environment. No actual production performance claim is required.

## 3. Entry prerequisites and readiness

### 3.1 Required background from modules 00–04

Use actual work or assessment records, not the existence of a roadmap, to decide readiness.

| Prior module | Required evidence | Check before starting |
|---|---|---|
| `00-Stage-0-Overview/` | Safe lab rules, evidence recording, 0/1/2 scoring | Can stop at a permission boundary and select an authorized alternative. |
| `01-Computer-Systems-and-Digital-Literacy/` | CPU, RAM, storage, OS and hardware specifications | Can distinguish installed RAM from disk capacity. |
| `02-Number-Systems-and-Digital-Data-Representation/` | Bases, widths, bits/bytes, binary prefixes, byte order | Can convert a hexadecimal value, calculate capacity and identify byte count. |
| `03-Digital-Logic-and-Computer-Building-Blocks/` | Registers, control, decoder and sequential state | Can explain register load versus hold. |
| `04-CPU-Organization-and-Instruction-Execution/` | Load/store, effective address, datapath and clock/CPI | Can identify source register, offset, target byte range and destination register. |

### 3.2 Diagnostic — attempt before reading the answers

Record your reasoning in your notes, not just a confidence rating.

1. An inventory command unexpectedly requests administrator privileges. What do you do?
2. Does a specification of 16 GiB RAM establish the same SSD capacity? Explain.
3. Convert `0x2C` to decimal, convert `2^10 B` to KiB, and express 32 bits in bytes.
4. What happens to a register on its specified clock edge when load is enabled, and what happens when hold is selected?
5. Under the previously studied RV32I model, given `x6 = 0x100`, identify the effective address, byte range and destination for `lw x5, 8(x6)`. Assume valid access.
6. Divide 29 by 4 and state the integer quotient and remainder. Convert 3/8 to a percentage. Express 1 ns in seconds.

**Expected answers — read only after attempting:**

1. Stop; do not elevate. Use authorized read-only documentation or supplied sample data. Record why the tool route is blocked.
2. No. RAM and SSD are different resources with separate roles and capacities.
3. `0x2C = 2 × 16 + 12 = 44`; `2^10 B = 1024 B = 1 KiB`; `32 / 8 = 4 B`.
4. On the specified enabled edge, the register captures its input according to the model; in hold state it retains its prior state.
5. `0x100 + 0x8 = 0x108`; four bytes `0x108` through `0x10B` inclusive; the loaded word is written to `x5` under the instruction semantics if access is valid. The address is not the loaded value.
6. `29 = 4 × 7 + 1`; `3 ÷ 8 × 100 = 37.5%`; `1 ns = 10^-9 s`.

### 3.3 Arithmetic and notation refresher

| Symbol / term | Meaning and quick check |
|---|---|
| `0x` | Prefix indicating hexadecimal; `0x10` is decimal 16. |
| `2^n` | Two raised to n; `2^4 = 16`. |
| `floor(a/L)` | Round quotient down; `floor(29/4)=7`. |
| `a mod L` | Nonnegative remainder for our nonnegative inputs and positive L; `29 mod 4=1`. |
| `ceil(a/k)` | Round quotient up; `ceil(29/4)=8`. |
| `log2(x)` | Power of two giving x; `log2(16)=4`. |
| B, KiB, MiB, GiB | Byte (8 bits), then 1024 B, 1024² B, 1024³ B. |
| kB, MB, GB | Decimal 1000 B, 1000² B, 1000³ B; rates in GB/s use decimal units. |
| ns, µs, ms, s | Nanosecond, microsecond, millisecond, second; 1 ms=10^-3 s, 1 µs=10^-6 s, 1 ns=10^-9 s. |
| MT/s | Million transfers per second, not necessarily MHz clock frequency. |

Example: A teaching space of 8-bit byte addresses has 2^8=256 possible addresses, from 0 through 255 inclusive. This is 256 B of abstract byte capacity, not a hardware inventory. A 2 B access starting at 254 uses addresses 254 and 255; starting at 255 would cross the modeled boundary. Verify by counting a smaller 2-bit space (0,1,2,3). This example assumes all bit patterns usable in the bounded teaching space and does not assume real access permissions or wrapping.

If any diagnostic is weak, revisit the relevant prior topic and try different values before marking it independently correct. Vocabulary gaps can be reviewed alongside lesson 01; safety is a mandatory precondition for any practical activity. Do not use these answers as evidence of independent readiness.

## 4. Original module tree and folder responsibilities

The following is the exact required tree. There are 13 theoretical files, 3 laboratory files, 3 project files and 4 root support/assessment files, totaling 23. The roadmap itself is an external design reference, not a 24th module file.

```text
05-Memory-Architecture-and-Hierarchy/
├── 01-memory-addresses-address-space-and-addressability.md
├── 02-registers-cache-ram-and-secondary-storage-hierarchy.md
├── 03-volatile-versus-nonvolatile-memory.md
├── 04-sram-dram-and-memory-refresh.md
├── 05-ram-capacity-memory-channels-and-bandwidth.md
├── 06-cache-lines-and-spatial-temporal-locality.md
├── 07-l1-l2-l3-cache-and-cache-hits-misses.md
├── 08-cache-mapping-associativity-and-eviction-intuition.md
├── 09-write-through-write-back-and-cache-coherence-intuition.md
├── 10-memory-latency-versus-bandwidth.md
├── 11-alignment-padding-and-contiguous-memory.md
├── 12-memory-controllers-and-numa-awareness.md
├── 13-ecc-memory-and-memory-reliability.md
├── Labs/
│   ├── 01-map-memory-hierarchy-and-predict-locality-guided-lab.md
│   ├── 02-independent-practice-and-evidence.md
│   └── README.md
├── Projects/
│   ├── 01-map-memory-hierarchy-and-predict-locality.md
│   ├── README.md
│   └── project-acceptance-criteria.md
├── README.md
├── learning-notes.md
├── module-review-and-mastery-check.md
└── practice-questions.md
```

| Directory or document | Role |
|---|---|
| Root `README.md` | Orientation, prerequisite gates, navigation, boundaries and readiness. |
| Root `learning-notes.md` | Active recall, formula sheet, evidence ledger and corrections. |
| Lessons 01–13 | Theory, worked examples, practical reasoning and fresh mastery checks. |
| `Labs/` | One guided lab G, one independent lab I and their separate orientation guide. |
| `Projects/` | One assessed project (P1/P2), not three projects; separate orientation, brief and rubric. |
| `practice-questions.md` | 39 formative questions, three per lesson, independent remediation. |
| `module-review-and-mastery-check.md` | 20-question knowledge test, fresh fixture T and final exit decision. |

Do not add a curriculum file for every learner worksheet. Put your own reports, calculations and evidence in a separate authorized private working area, outside the canonical tree.

## 5. Study sequence and dependency map

### 5.1 Phases and planned study time

| Phase | Content | Evidence to retain | Focused hours (estimate) |
|---|---|---|---:|
| 0 | Orientation and readiness | Diagnostic, safety contract and evidence workspace | 1–2 |
| 1 | 01–04: addresses, hierarchy, volatility, cells | Address worksheets, hierarchy/cell diagrams | 5–8 |
| 2 | 05–07: channels, bandwidth, locality, hits | Bandwidth calculations, line ranges and hit/miss traces | 5–8 |
| 3 | 08–09: mapping, LRU, writes and coherence | Address fields, equal-capacity comparison and dirty ledger | 5–9 |
| 4 | 10–13: latency, alignment, NUMA and ECC | AMAT, layout and reliability interpretations | 5–8 |
| 5 | Guided and independent labs, formative questions | G/I evidence, fresh variations and discrepancy log | 5–8 |
| 6 | Assessed project and final module review | Accepted project, fresh knowledge/practical evidence | 5–8 |
| Total | Excluding remediation | Time is a planning estimate, not mastery | 31–51 |

### 5.2 Dependency diagram

```text
00–04: prior readiness + safety
               |
01 addresses -> 02 hierarchy -> 03 volatility -> 04 SRAM/DRAM
     |               |                               |
     |               +------------------------------>05 capacity/channels
     +------------------->06 lines/locality -> 07 hit/miss
                                  |               |
                                  +-------------->08 mapping/LRU
                                                   |
                                                   v
                                                09 writes/coherence
05 + 07 + 08 ----------------------------------->10 latency/bandwidth
01 + 06 ---------------------------------------->11 layouts
05 + 10 ---------------------------------------->12 controllers/NUMA
03 + 04 ---------------------------------------->13 ECC
All core topics -> guided G -> independent I -> formative review
                 -> rubric + assessed P1/P2 -> final knowledge + T -> 06
```

Arrows are pedagogical prerequisites, not a physical circuit. Follow the lesson numbers even when a topic has multiple inputs. Revisit a prerequisite if you cannot independently apply it.

### 5.3 Exact study and development navigation

This order follows the roadmap phases, not alphabetical folder listing. Planned links are not yet verified as existing files. The project rubric is read before implementation even though the tree lists files differently.

| Order | Original relative file | Purpose | Development status at this release |
|---:|---|---|---|
| 01 | `README.md` (this file) | Orient, pass the entry and safety checks, and choose the evidence route. | Current |
| 02 | [learning-notes.md](learning-notes.md) | Create the reusable reasoning and evidence ledger; update throughout study. | Planned |
| 03 | [01-memory-addresses-address-space-and-addressability.md](01-memory-addresses-address-space-and-addressability.md) | Calculate abstract address spaces and exact address ranges. | Planned |
| 04 | [02-registers-cache-ram-and-secondary-storage-hierarchy.md](02-registers-cache-ram-and-secondary-storage-hierarchy.md) | Draw the CPU-to-memory hierarchy and distinguish persistent I/O. | Planned |
| 05 | [03-volatile-versus-nonvolatile-memory.md](03-volatile-versus-nonvolatile-memory.md) | Classify retention and explain why volatility differs from durability. | Planned |
| 06 | [04-sram-dram-and-memory-refresh.md](04-sram-dram-and-memory-refresh.md) | Explain powered feedback, capacitor storage and refresh. | Planned |
| 07 | [05-ram-capacity-memory-channels-and-bandwidth.md](05-ram-capacity-memory-channels-and-bandwidth.md) | Compute capacity and ideal payload bandwidth under explicit channel assumptions. | Planned |
| 08 | [06-cache-lines-and-spatial-temporal-locality.md](06-cache-lines-and-spatial-temporal-locality.md) | Find line boundaries and predict spatial and temporal reuse. | Planned |
| 09 | [07-l1-l2-l3-cache-and-cache-hits-misses.md](07-l1-l2-l3-cache-and-cache-hits-misses.md) | Explain hits/misses and calculate local and global rates. | Planned |
| 10 | [08-cache-mapping-associativity-and-eviction-intuition.md](08-cache-mapping-associativity-and-eviction-intuition.md) | Compute tag/index/offset and trace D/A/F with exact LRU. | Planned |
| 11 | [09-write-through-write-back-and-cache-coherence-intuition.md](09-write-through-write-back-and-cache-coherence-intuition.md) | Trace write policies and distinguish coherence, ordering and durability. | Planned |
| 12 | [10-memory-latency-versus-bandwidth.md](10-memory-latency-versus-bandwidth.md) | Calculate AMAT and transfer duration; separate modeled from measured. | Planned |
| 13 | [11-alignment-padding-and-contiguous-memory.md](11-alignment-padding-and-contiguous-memory.md) | Draw aligned records, padding, stride and line crossings. | Planned |
| 14 | [12-memory-controllers-and-numa-awareness.md](12-memory-controllers-and-numa-awareness.md) | Explain controllers and local/remote NUMA paths. | Planned |
| 15 | [13-ecc-memory-and-memory-reliability.md](13-ecc-memory-and-memory-reliability.md) | Interpret parity, SECDED and protection limits. | Planned |
| 16 | [Labs/README.md](Labs/README.md) | Admit the lab environment and learn the operational verification contract. | Planned |
| 17 | [Labs/01-map-memory-hierarchy-and-predict-locality-guided-lab.md](Labs/01-map-memory-hierarchy-and-predict-locality-guided-lab.md) | Build the inventory map and perform guided fixture G predictions and runs. | Planned |
| 18 | [Labs/02-independent-practice-and-evidence.md](Labs/02-independent-practice-and-evidence.md) | Independently solve fixture I with all three configurations. | Planned |
| 19 | [practice-questions.md](practice-questions.md) | Attempt the 39 formative questions and remediate gaps. | Planned |
| 20 | [Projects/README.md](Projects/README.md) | Understand the one-project scope and deliverables. | Planned |
| 21 | [Projects/project-acceptance-criteria.md](Projects/project-acceptance-criteria.md) | Read all 12 criteria before beginning independent project implementation. | Planned |
| 22 | [Projects/01-map-memory-hierarchy-and-predict-locality.md](Projects/01-map-memory-hierarchy-and-predict-locality.md) | Complete P1/P2 comparisons, all six runs, auxiliary cases and report. | Planned |
| 23 | [module-review-and-mastery-check.md](module-review-and-mastery-check.md) | Complete the 20-question knowledge test, fixture T and all exit gates. | Planned |

## 6. Architectural orientation — the memory hierarchy

The following is a conceptual example; the physical arrangement of any given processor can differ.

```text
       CPU core
 registers <----> execution units (register-only operation)
                       |
                load/store path
                       v
                 L1 data cache      (L1 instruction cache may be separate)
                       |
                      L2
                       |
                 L3 if present
                       |
                memory controller
                       |
                  main RAM (DRAM)
                       ^
                       | software / I/O-mediated data transfers
                       v
                 SSD / HDD storage
```

A load requests data at a memory address; a hit can return data from an appropriate cache, while a miss may be supplied by a lower cache or memory, depending on the implementation. A register-only instruction does not need an ordinary data load for its register operands. The SSD is not automatically read after each CPU cache miss. Software can initiate I/O to make file-backed data available to computation. Exact page handling belongs to later OS modules.

| Resource | General role | Typical technology / characteristic | Common misconception |
|---|---|---|---|
| Registers | Named operands and state | Small, volatile | All operands always require a cache lookup. |
| L1/L2/L3 | Retain selected blocks | Usually SRAM, volatile; topology varies | Every level is present and shared identically. |
| Main memory | Working data and instructions | Commonly DRAM, volatile | Installed capacity equals address-space size. |
| Secondary storage | Retains files/blocks | SSD flash or HDD magnetic storage | A saved file is always crash-durable. |

General trends: smaller, nearer resources tend to have lower latency and higher cost per bit; larger resources are often cheaper per bit and farther from execution. These are qualitative trends, not a guarantee of any exact latency, bandwidth, capacity or power consumption. The engineering trade-off is balancing the size and cost of a fast working set with the cost of retrieving data from farther levels.

## 7. Common calculation and cache-model contract

### 7.1 Orientation formula sheet

Use this sheet as a map; individual lessons teach derivations and boundary conditions. Use units on every intermediate result. All quantities in these models are synthetic unless explicitly sourced.

| Calculation | Formula | Assumptions and symbol meanings |
|---|---|---|
| Address space | `2^n × u B` | n address bits, u bytes per addressable unit, all patterns usable in model. |
| Inclusive byte range | `a` through `a+k−1` | a start byte address, k positive byte width, no silent wrap. |
| Ideal bandwidth | `r × (w/8) × c / 1000 GB/s` | r effective MT/s per equal active path, w payload bits per transfer per path, c independent equal paths. Do not double-count DDR or subchannels. |
| Block and offset | `b=floor(a/L)`, `o=a mod L` | L positive line size in bytes, a byte address. |
| Cache sets | `S=C/(L×W)` | C data capacity, L line size, W ways per set, integral S. |
| Set and tag | `i=b mod S`, `t=floor(b/S)` | b block number, S sets; reconstruction `(t×S+i)×L+o`. |
| Hit and miss rates | `H/N`, `M/N`, `N=H+M` | Same counted population; undefined for N=0. |
| Modeled fill bytes | `M×L` | One line fill per miss, no extra traffic in read-only model. |
| AMAT | `h+m×p` | h lookup/hit time; m miss fraction; p additional miss penalty; simplified serial model. |
| Transfer duration | `D/B` | D bytes, B sustained bytes per second, constant rate; add separate startup only if not included. |
| Next aligned address | `ceil(a/k)×k` | k positive alignment in bytes; padding is aligned address minus a. |
| Weighted NUMA average | `(1−f)×local + f×remote` | f remote fraction; stipulated local and remote latencies, no overlap. |

For an orientation-only example, assume 2000 MT/s and one active 64-bit payload path. Each transfer carries 64/8=8 B. The ideal payload rate is `2000×10^6×8=16×10^9 B/s=16 GB/s`. This is not a benchmark, and no actual product is specified. If a comparable achieved rate were 8 GB/s, it would be 50% of that stipulated peak, not 50% CPU utilization. Verify units by canceling transfers and bytes. A real configuration may operate at a lower speed or have other constraints.

### 7.2 Canonical read model M (introduced fully in lesson 08)

| Property | Fixed value or rule |
|---|---|
| Address width / backing store | 9-bit unsigned byte addresses (0–511), 512 B backing memory |
| Cache | One data-only cache, 16 B data capacity (metadata excluded) |
| Line size | 4 B; each read requests exactly one byte |
| Initial state | Every way invalid, all counts zero, separately reset for every run |
| Replacement | Exact LRU; on miss prefer invalid entry, else evict least recently accessed way of selected set; hit promotes recency |
| Exclusions | No writes, prefetch, coherence, other requesters or timings in the read traces |

| Organization | Sets | Ways per set | Offset bits | Index bits | Tag bits | Data capacity |
|---|---:|---:|---:|---:|---:|---:|
| D — direct mapped | 4 | 1 | 2 | 2 | 5 | 16 B |
| A — two-way set associative | 2 | 2 | 2 | 1 | 6 | 16 B |
| F — fully associative | 1 | 4 | 2 | 0 | 7 | 16 B |

```text
D: [tag 5 bits][index 2 bits][offset 2 bits]
A: [tag 6 bits][index 1 bit ][offset 2 bits]
F: [tag 7 bits]             [offset 2 bits]
```

All organizations have four lines and identical data capacity. A set is a group of eligible slots (ways). An offset identifies the requested byte within a line. A tag identifies the block within the chosen set. Valid means a slot holds a legitimate resident block. An eviction occurs only when replacing a valid resident. A fully associative model has one set and no index bits, not an undefined set. LRU in this module is exact, not a claim about actual processors. The separate write model W extends D with explicitly declared write rules in lesson 09; do not mix its traffic into M read-only traces.

Tiny orientation example: decimal address 14 in M. `14=3×4+2`, so block=3 and offset=2. In D, `3=0×4+3`, so tag=0 and set=3. Reconstruct `(0×4+3)×4+2=14`. In A, `3=1×2+1`, so tag=1 and set=1. In F, tag=3 and set=0. These are mapping calculations, not observed cache contents. You must know validity and history before deciding hit or miss. The later lesson gives full trace procedures.

## 8. Choose your study environment and stay within the safety boundary

### 8.1 Required versus optional tools

| Tool/route | Requirement and purpose | Safety and limits |
|---|---|---|
| Paper/cards or local text table | Required baseline: calculations, predictions, state ledgers | A real independently executed card simulation is an acceptable operational model run; copying a reference answer is not. |
| Calculator and plain-text editor or notebook | Required ability to calculate and preserve reasoning; use available tools | No installation, account, online converter or cloud expense required. |
| Local spreadsheet | Optional; plain cells/tables and formulas | No macros or third-party downloads. Separate prediction from operational trace. |
| University of Michigan EECS 370 cache simulator | Optional browser route; documented 512 B memory, address fields, `ld` and configuration controls, LRU | Verify required selectors, cold reset, units and one-step behavior; if unavailable use cards. No browser/client availability assumption. |
| Windows Task Manager / read-only CIM | Optional authorized inventory | Use normal account, collect limited fields; missing values remain unknown. |
| Linux `lscpu`, `free`, `/proc/meminfo` | Optional read-only inventory on compatible system | Cache scope and memory totals depend on version and environment; container/VM/WSL view is not necessarily host topology. |
| macOS read-only `sysctl` queries | Optional authorized inventory | Keys may be unavailable or platform-specific; do not modify settings. |
| Ripes | Optional extension if already available and compatible | Later lab guide explains documented constraints; no installation or assembly programming required. No true memory timing measurement. |
| S0/S1/S2/S3 supplied synthetic specs | Authorized alternative to unavailable hardware facts | Declare assumptions and source; do not claim they describe a commercial machine. |

Choose a private workspace on your owned or explicitly authorized machine, or a paper folder. Use a non-administrator account. Keep any learner-generated records outside the 23-file source tree. A table on paper is sufficient for manual and operational model work; use a fresh state ledger for each actual run. A managed device's restrictions are not permission to circumvent them.

### 8.2 Prohibited activities

- Do not install or remove RAM, open hardware, alter voltage, overclock, change BIOS/UEFI, or modify memory timings or refresh controls.
- Do not require root/admin elevation, bypass permissions, modify a kernel, change NUMA affinity/memory policies, or change system settings.
- Do not read arbitrary physical addresses, other processes' memory, memory dumps or restricted data. Synthetic addresses are mathematical labels only.
- Do not allocate large memory deliberately, exhaust RAM, run stress tests or intrusive benchmarks, inject ECC faults, or disable reliability controls.
- Do not perform real power-loss tests, execute downloaded binaries, expose private hardware identifiers or share unredacted machine records.
- No paid services, external compute, specialized server, GPU, programming or hardware disassembly is necessary.

### 8.3 Stop and fallback procedure

| Trigger | Required response |
|---|---|
| Tool missing, browser blocked or selector unavailable | Record limitation; choose independently executed paper-card model. Do not change the canonical cache configuration to make an answer match. |
| Permission or admin prompt | Cancel; use authorized documentation, sample specification or paper route. |
| Unexpected resource use, tool failure or instability | Stop the activity; preserve safe relevant evidence; do not repeatedly retry a risky operation. Seek authorized support if needed. |
| Unknown RAM topology, speed, ECC or cache scope | Record unknown; use S0 or another explicitly supplied model for calculations, with separate provenance. |
| Prediction differs from run | Locate first divergent row; recheck radix, line size, sets, ways, validity, cold start and recency; rerun from cold after correction. |

The safe inventory procedures belong in the laboratory files. Do not execute commands merely because their names appear here. Consult the local version's documentation and the lab instructions first. No tool is mandatory when a valid synthetic inventory and independently recorded paper simulation satisfy the prescribed competency. If neither route can be completed, keep practical mastery pending.

## 9. Evidence and active learning workflow

### 9.1 Study method

For each theory topic: recall the prerequisite → understand the concept → draw and label a diagram → derive the formula → solve a worked example → predict a fresh case → independently verify → explain a trade-off → record the evidence → remediate and retest. The notes file is a reasoning ledger, not a copy of lecture text. Use your own words and keep the original calculation if it was wrong.

Before any trace run, save your prediction. Execute the model independently (browser or paper tokens) from cold, with the same input and configuration. Compare row by row. Do not change prediction or tool output to fit a key. If you have already seen the key, use a new variation selected before obtaining its expected output, and document the provenance.

### 9.2 Evidence classes

| Evidence class | Meaning | Example or limitation |
|---|---|---|
| Supplied / synthetic | Authored educational input, not a real device specification | Fixture G or synthetic specification S0. |
| Predicted | Calculated before an independent run | Expected H/M sequence with written rationale. |
| Reference-model output | Result from an algorithmic cross-check or supplied key | Cannot be a substitute for your operational run. |
| Simulator observation | An actual run with configuration, tool/version or paper route, timestamp and recorded transitions | Browser output and independently executed card logs are model evidence; paper run must be labeled as such. |
| Hardware observation | Actual authorized read-only inventory result | OS-visible cache info is scoped to the observed environment. |
| Vendor-reported | Documented claim for exact device/model/revision | Not measured speed and not evidence that the host uses that configuration. |
| Measured | Explicit instrument, workload, conditions and method | Not required here. A model AMAT or calculated ideal peak is not measured. |
| Unknown / unavailable | Necessary evidence missing or not applicable | No ECC report is not proof of disabled ECC or zero errors. |

Synthetic describes input origin; prediction describes reasoning; observed describes an actual action. A live paper model run on synthetic addresses can be a genuine model observation without being a hardware observation. A supplied answer table is neither an operational run nor a benchmark. Preserve those distinctions in every report.

### 9.3 Minimum record template

```text
Date/time and original relative filename:
Environment (physical/VM/WSL/container/synthetic/paper):
Authorized route, tool and version (or paper method):
Source, fixture ID/version, provenance and date:
Claim, evidence class and scope (per core/node/system as relevant):
Configuration: address width/addressability, C, L, W, S, initial state, policy:
Manual calculation with units and assumptions:
Prediction saved before run (location):
Actual operational transition / observation (location or not available):
Second method and comparison:
First divergent row / mistaken assumption:
Correction, fresh retest input and result:
Remaining limitations or unknown information:
Mastery score/status and evidence path:
```

For a cache trace include at least step, decimal byte address, block, offset, set, tag, hit/miss, evicted block (if any), and affected set state MRU→LRU (most to least recently used). Keep running counts. A separate state log is necessary for the operational run. Counts alone do not establish that each transition is correct.

Protect privacy: record only relevant nonidentifying fields. Redact user names, hostnames, serials, asset tags, personal paths and confidential data. Reuse previous inventory only with the original date/provenance and a check that it is still relevant. Label absent information unknown rather than zero. Do not manufacture logs, screenshots, timing or assessment scores.

## 10. Labs, project and assessment route

### 10.1 Laboratory progression

After topics 01–13 are at least at guided level, read `Labs/README.md` and pass its safety/admission requirements. Lab G combines an authorized or synthetic hierarchy inventory with 12 single-byte accesses: independently predict D and A, execute and compare each, optionally run F. Its guided result is at most score 1. Independent I uses a fresh 12-access sequence, S1 calculations and D/A/F predictions plus separately executed operational runs; all three configurations are mandatory for the independent lab. The aim is transfer, not memorization.

Use a fresh state and counters for every configuration. Paper cards and a graphical browser are alternative operational model routes; both require real recorded transitions. No external simulator is mandatory. Do not substitute a different line size or cache capacity. Record a discrepancy and retest where needed, and retain initial evidence.

### 10.2 Formative assessment

Attempt the 39 questions (three per theory lesson) after the relevant lesson and again before the project/review. Write the reasoning without the answer key; correct every missed concept on a fresh variant. The roadmap recommends eventual correctness of all questions with explanations, not a specific first-attempt aggregate cutoff. Record both first attempt and remediation. A practice pass is not project acceptance.

### 10.3 Assessed project

Read `Projects/README.md` and `Projects/project-acceptance-criteria.md` before starting `Projects/01-map-memory-hierarchy-and-predict-locality.md`. The folder contains **one project** with two independent project traces (P1 and P2). Use an authorized read-only inventory or S2 synthetic baseline; establish a charter, hierarchy map, address/bandwidth calculations and fair hypotheses. For two 16-request traces and three configurations, predict and execute six runs, each starting cold. Retain full rows, metrics and explanations. Complete layout, write-policy, NUMA and ECC auxiliary work, verification, limitations and scoped recommendation. Do not infer real performance or cost savings from model hit rates.

The rubric contains twelve criteria P01–P12, each scored 0/1/2. Acceptance requires all twelve at 2 (24/24), both mandatory vetoes passed and fresh independent reproduction evidence as prescribed. Missing hardware values are not a reason to fabricate them; a correctly documented synthetic route is valid. An unresolved material discrepancy or copied key cannot establish independent acceptance.

### 10.4 Fresh final module review

Complete `module-review-and-mastery-check.md` only after the project is accepted, labs completed and formative gaps remediated. The knowledge test contains 20 questions, with proposed minimum 18/20 **and** Q1–4, Q7–14 and Q17–20 all independently correct (16 critical questions). Every missed concept still requires a fresh retest to reach independent score 2. The practical uses separate fixture T (10 requests) plus S3 calculations, layout and reliability interpretation. Execute all three cache configurations independently from cold, record exact state and metrics, and show correct reasoning. A real paper-card run is valid; merely reading the key is not. No separate mandatory live hardware or graphical-tool requirement is imposed by this module.

## 11. Mastery and noncompensatory exit gates

| Score | Meaning |
|---:|---|
| 0 | Cannot independently explain or perform, or incorrect/missing evidence. |
| 1 | Partial understanding or guided/assisted performance. |
| 2 | Independently correct, explained and supported by reproducible evidence. |

Not assessed is not a zero score. The safety veto fails if an activity breaches authorization, hardware safety, non-destructive boundaries or privacy. The evidence-integrity veto fails if a synthetic/reference value is claimed as an observation, a log is fabricated, a key is copied as independent work or a material discrepancy is concealed. Stop, document and remediate; retest on fresh safe inputs. Neither veto can be waived by scoring well elsewhere.

| Mandatory exit requirement | Evidence | Status at start |
|---|---|---|
| All core theory competencies at 2 | Fresh address, hierarchy, cache, timing, layout, controller and ECC tasks | Not assessed |
| Guided and independent labs complete | G and I reports, actual model runs and retest log | Not assessed |
| Formative remediation complete | 39-question record, corrections and fresh variations | Not assessed |
| Project accepted | P01–P12 each at 2, 24/24, both vetoes, reproducibility | Not assessed |
| Knowledge threshold | At least 18/20, all 16 critical questions correct, gaps remediated | Not assessed |
| Fresh practical | T D/A/F independent runs and complete correct auxiliary evidence | Not assessed |
| Safety veto | Pass; authorized and non-destructive activity | Not assessed |
| Evidence-integrity veto | Pass; honest source labels, no concealed discrepancy | Not assessed |

All rows must be satisfied. Do not average scores across requirements to compensate for a missing competency. If a real independent run cannot be executed by either available route, keep that practical gate pending. Module mastery is not certification, production-readiness proof or Stage 0 completion. Stage 0 exit remains the integrated capstone in module 19.

## 12. Engineering relevance, boundaries and next-module handoff

| Downstream topic or discipline | Transfer now | Depth deferred |
|---|---|---|
| Module 06 — storage and persistence | Distinguish RAM, I/O and persistent media; exact capacity units | HDD/SSD internals, durability and block I/O |
| Modules 07, 08, 09, 10, 12 | Controller awareness, memory resources, virtual/physical distinction, layouts | Buses/boot, scheduling, pages/TLBs, filesystem and language/runtime semantics |
| Modules 11, 14, 15, 18 | Safe inventory, access limits, error evidence, environment scope | Shell administration, security, resource isolation and workstation setup |
| Modules 16, 17, 19 | Locality, capacity, latency/bandwidth, evidence | GPU memory architecture, instrumented benchmarking and integrated stage assessment |
| Software, data and backend engineering | Access order, working sets, data layout and resource calculations | Language-specific optimizations, real pipeline tuning, distributed memory and storage design |
| DevOps, SRE, platform and cloud | Separate installed/usable/available capacity, peak/achieved, source and scope | Operational telemetry, capacity planning, tenancy and benchmarking |
| ML/DL, MLOps and AI infrastructure | Raw element storage, locality and data movement, resource reliability | Tensor/activation/optimizer and KV-cache sizing, quantization, GPU kernels and real inference benchmarking |
| Agentic and full-stack AI | Worker memory budgets, state versus persistence | Actual concurrency, orchestration, service profiling and durability design |
| AI solution engineering and architecture | Defensible trade-offs, reproducibility and limits | Cost planning with validated workloads and production acceptance |

A toy cache hit-rate improvement is a hypothesis about the toy model, not a measured inference speedup. Hardware CPU caching is distinct from software caches, including LLM KV caches. Explain what evidence would be needed for a real system claim rather than assuming one. Do not enter the later modules to finish this one.

After all gates pass and the next instruction is given, proceed to the sibling [06-Storage-Devices-and-Data-Persistence/](../06-Storage-Devices-and-Data-Persistence/) (planned handoff; its existence/content is not verified here). Retain the hierarchy map, calculation ledger, controlled trace procedure, limitations and source register for later storage, OS, accelerator and performance modules.

## 13. Authoritative learning resources and how to use them

The roadmap explicitly names R01–R03 and R17 for this entry guide. Use the relevant portions, not the entire course, and record the source ID, exact section and access date in your notes. Treat university examples as conceptual teaching examples rather than current hardware specifications. Detailed device and platform sources are introduced in their applicable lessons/labs; the module roadmap maintains the full reference register.

| ID | Resource | Learning use |
|---|---|---|
| R01 | [MIT OpenCourseWare 6.004 — 14.1 Caches and the Memory Hierarchy](https://ocw.mit.edu/courses/6-004-computation-structures-spring-2017/pages/c14/c14s1/) | Hierarchy, locality, mapping, replacement and basic performance reasoning. |
| R02 | [MIT OpenCourseWare 6.004 — 5.1 Sequential Logic](https://ocw.mit.edu/courses/6-004-computation-structures-spring-2017/pages/c5/c5s1/) | Conceptual powered feedback and capacitor storage; defer electrical details. |
| R03 | [Cornell CS 3410 — Caches](https://courses.cs.cornell.edu/cs3410/2026sp/notes/caches.html) | Address splits, hits/misses, associativity and write policies. |
| R17 | [University of Michigan EECS 370 — Cache Simulator](https://vhosts.eecs.umich.edu/370simulators/cache/simulator.html) | Optional model operation; read help and validate exact configuration before using. |

Use the earlier module 02 for number-system/units review, module 03 for storage state and module 04 for load/store reasoning. For actual hardware properties, use exact product documentation or authorized inventory; record unknown when absent. Simulator output does not establish physical performance. No tool download or account required for the paper route.

## 14. Orientation practice and completion checklist

### 14.1 Navigation task — without help

Close this guide's navigation section and write the relative path to lesson 08, the guided lab, the project rubric and the formative practice bank. For each, explain the purpose in one sentence. Draw the original root and the two subfolders, then list all 23 files in their correct locations. State which guides must be read before each practical activity. Compare with Sections 4–5 only after attempting; correct any mismatch and try again.

Expected navigation paths (do not consult before attempting): `08-cache-mapping-associativity-and-eviction-intuition.md`; `Labs/01-map-memory-hierarchy-and-predict-locality-guided-lab.md`; `Projects/project-acceptance-criteria.md`; `practice-questions.md`. Lesson 08 teaches mapping and LRU; guided lab teaches the integrated method; the rubric defines acceptance before project work; practice questions identify and remediate gaps.

### 14.2 Readiness checklist (all initially unchecked)

- [ ] Identify the correct discipline, stage, category and module.
- [ ] Identify all 23 planned paths and both subfolders; distinguish all three README purposes.
- [ ] Complete the six diagnostic items; document any prerequisite remediation or pending retest.
- [ ] Explain safety boundaries and choose an authorized study workspace or paper folder.
- [ ] Distinguish required and optional tools, and explain paper/synthetic fallback.
- [ ] Explain the conceptual hierarchy and identify at least two architecture-dependent assumptions.
- [ ] Explain core, introductory and deferred scope; identify at least three deferred topics.
- [ ] Distinguish predictions, reference output, model observations, hardware observations, vendor-reported and measured evidence; label unknowns correctly.
- [ ] Understand the equal-capacity model M comparison and explain why its results are not actual performance measurements.
- [ ] Locate lesson 08, guided lab, project rubric and practice questions without help.
- [ ] Explain the 0/1/2 scoring scheme, both vetoes and final noncompensatory gates.
- [ ] Start a private notes/evidence ledger, or plan to use the scheduled `learning-notes.md` immediately when delivered.

Completion of this orientation means you can follow the sequence, select safe tools and correctly record evidence. It does not mark theory, practical work, project or mastery complete. If a prerequisite gap remains, record a specific next action and retest; never waive a safety failure. The next scheduled instructional file is `learning-notes.md`. After it is supplied, begin lesson 01. Do not proceed to later file development without explicit instruction.
