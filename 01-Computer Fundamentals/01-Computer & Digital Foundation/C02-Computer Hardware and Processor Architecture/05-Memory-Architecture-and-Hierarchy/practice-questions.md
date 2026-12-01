# Practice Questions — Memory Architecture and Hierarchy

**File:** `practice-questions.md`  
**Module:** 05 — Memory Architecture and Hierarchy  
**Discipline:** 01-Computer Fundamentals  
**Stage:** 01-Computer & Digital Foundation  
**Category:** C02-Computer Hardware and Processor Architecture  
**Version:** 1.0 — formative instructional baseline

## 1. Purpose and prerequisite gate

This is the formative assessment after the theoretical lessons and guided and independent laboratories, before the assessed project. It contains the original 39 questions, three per theoretical lesson. The purpose is to reveal gaps in mathematical reasoning, architectural understanding and practical interpretation, not to produce an external credential or an aggregate passing grade.

Before beginning, complete the relevant theoretical work, the [guided laboratory](Labs/01-map-memory-hierarchy-and-predict-locality-guided-lab.md) and the [independent laboratory](Labs/02-independent-practice-and-evidence.md). Revisit the [module overview](README.md), [laboratory safety contract](Labs/README.md) and [learning-notes workbook](learning-notes.md) when needed. If a prerequisite is incomplete, record it as pending and complete it before claiming progression. Formative practice may still be used to diagnose the missing prerequisite; it cannot substitute for operational laboratory evidence.

### 1.1 How to attempt the assessment

1. Keep Section 5 (worked solutions) out of view. If self-studying, open only the question section first or have a reviewer retain the key.
2. Record date, attempt identifier, question ID, any permitted tools and whether help was used. A calculator, paper, pencil and ordinary offline arithmetic are enough. No hardware access is required.
3. For numerical questions, show inputs, formula, substitution, intermediate steps, units, result and an independent check. For explanations, state the mechanism and relevant limitation in your own words. For diagrams, label the resources and arrows. For traces, record all requested state transitions, including recency and evicted block IDs when relevant.
4. Preserve the first attempt before checking answers. Mark missing or uncertain components, not just the final number. A correct number reached by incorrect reasoning still requires correction.
5. Compare against Section 5. Record the first incorrect rule or state, correct it, and solve a genuinely fresh variant independently. Use Section 6 to design a new problem with the same skill, not simply repeat a memorized answer.
6. The recommended formative target is all 39 questions eventually correct with explanation and fresh retesting of every missed concept. Do not advance to project submission with unresolved formative errors. There is no newly imposed percentage cutoff for this file.

### 1.2 Safety and evidence

All addresses, bit strings, timings and hardware configurations in the questions are synthetic or stipulated teaching inputs. Do not treat them as measurements. Use only paper, an editable state grid or an authorized ordinary-account educational simulator if wanted; no administrator/root access, stress testing, large memory allocations, raw physical-memory access, other-process inspection, hardware or firmware changes, NUMA changes, physical ECC error injection or power interruption. Do not collect private identifiers. Q36 and Q39 ask you to interpret supplied observations, not to run a command or change hardware. If a real specification is unavailable, label it unknown. Keep prediction, reference-model output, simulator observation, hardware observation, vendor-reported information and measurements distinct. Never label copied solutions as learner evidence.

## 2. Assessment contract and notation

### 2.1 Shared read-only cache model M

Use M only where a question calls for it. Byte addresses are unsigned nine-bit integers from 0 to 511; backing memory has 512 B. Cache data capacity C = 16 B (metadata excluded), line size L = 4 B, and all reads are single-byte. Each separate sequence starts cold (all entries invalid and counters zero). Use exact LRU within the selected set: promote on hit; on miss use an invalid entry if available, otherwise evict the least recently used valid block in that set. Fill the whole line on a miss. No prefetching, timing overlap, writes or coherence traffic in M.

| Configuration | Sets S | Ways W | Tag bits | Index bits | Offset bits |
|---|---:|---:|---:|---:|---:|
| D — direct mapped | 4 | 1 | 5 | 2 | 2 |
| A — two-way set associative | 2 | 2 | 6 | 1 | 2 |
| F — fully associative | 1 | 4 | 7 | 0 | 2 |

All three have four resident line slots. Recency lists in the key use block IDs in MRU-to-LRU order, not addresses or physical way numbers. For Q17, the sequence fits a single resident line in any M configuration; compare independently from cold. Q24 uses F and its own cold start. When classifying misses, the first reference to a block is compulsory; a later miss also missing in the equal-capacity F LRU reference is capacity; otherwise it is conflict under the module's teaching convention. A hit is not assigned a miss category.

### 2.2 Separate write model W

Q26 uses W, the direct-mapped extension of M with initially zero backing bytes, cold cache, one-byte reads and stores, write-back (WB) with write allocation. A miss fills 4 B; a store to a resident line modifies its byte and marks the line dirty; a dirty victim writes back all 4 B before the incoming fill. Clean victims require no writeback. No automatic final flush, background propagation, write merging, timing overlap or other requester exists. All other sets stay unchanged unless accessed. R0 means read address 0; W0=3 means write value 3 to address 0. W is not a new physical CPU model.

### 2.3 Other assumptions

- B means byte, one byte = eight bits. KiB and GiB denote binary units; MB and GB denote decimal units. MT/s is already effective transfers per second. Exclude check bits from user payload width. Use the stated active paths and rates rather than assuming all physical modules operate at the advertised rate.
- Each address space is independent. Do not apply M's address width to Q1–Q3 or M's line size to Q16/Q33. Access width is positive and contiguous; the bounded model does not silently wrap at the highest address.
- Q11 uses a single synthetic bank and an already counted unavailable duration; assume no other unavailability. Q20 forwards L1 demand misses serially to L2. Q28 adds a distinct, nonoverlapping startup delay. Q29 uses additional miss penalty, not total miss duration. Q35 uses fixed class durations and request fractions, not traffic-byte fractions.
- Q32 uses an invented natural-alignment record model: fields in given order, minimal padding, base aligned to record alignment, total rounded to record alignment. No claim about every language or ABI. Q38 asks about SECDED under its defined codeword/error assumptions, not a guarantee inferred solely from bit count.

## 3. Competency mapping and recording sheet

Each row identifies the remediation lesson and evidence expected. These are qualitative formative requirements, not externally calibrated scores. All cells are blank because no learner attempt has been assessed.

| Topic and question IDs | Revisit lesson | Evidence to demonstrate | Status |
|---|---|---|---|
| Addresses and addressability, Q01–Q03 | [Lesson 01](01-memory-addresses-address-space-and-addressability.md) | Capacity, bounds and correct hexadecimal representation | Not assessed |
| Memory hierarchy, Q04–Q06 | [Lesson 02](02-registers-cache-ram-and-secondary-storage-hierarchy.md) | Labeled data path and architecture-dependent topology | Not assessed |
| Volatility and durability, Q07–Q09 | [Lesson 03](03-volatile-versus-nonvolatile-memory.md) | Classification, persistence boundary and backup reasoning | Not assessed |
| SRAM, DRAM and refresh, Q10–Q12 | [Lesson 04](04-sram-dram-and-memory-refresh.md) | Cell diagrams, refresh availability and density trade-off | Not assessed |
| RAM capacity and bandwidth, Q13–Q15 | [Lesson 05](05-ram-capacity-memory-channels-and-bandwidth.md) | Payload arithmetic, DDR subchannel equivalence and units | Not assessed |
| Cache lines and locality, Q16–Q18 | [Lesson 06](06-cache-lines-and-spatial-temporal-locality.md) | Block boundaries, temporal/spatial reasoning and conflict example | Not assessed |
| Cache hits and misses, Q19–Q21 | [Lesson 07](07-l1-l2-l3-cache-and-cache-hits-misses.md) | Correct denominators, rates, and undefined zero-request case | Not assessed |
| Cache mapping and associativity, Q22–Q24 | [Lesson 08](08-cache-mapping-associativity-and-eviction-intuition.md) | Address reconstruction, complete LRU ledgers and miss classification | Not assessed |
| Write policies and coherence, Q25–Q27 | [Lesson 09](09-write-through-write-back-and-cache-coherence-intuition.md) | Policy distinction, dirty-state ledger and coherence limitations | Not assessed |
| Latency and bandwidth, Q28–Q30 | [Lesson 10](10-memory-latency-versus-bandwidth.md) | Transfer-time arithmetic, AMAT and dependency reasoning | Not assessed |
| Alignment and layout, Q31–Q33 | [Lesson 11](11-alignment-padding-and-contiguous-memory.md) | Alignment, byte layout, range and virtual/physical distinction | Not assessed |
| Memory controllers and NUMA, Q34–Q36 | [Lesson 12](12-memory-controllers-and-numa-awareness.md) | Labeled remote path, weighted mean and guest topology limitation | Not assessed |
| ECC and reliability, Q37–Q39 | [Lesson 13](13-ecc-memory-and-memory-reliability.md) | Parity, overhead denominators and qualified reliability claim | Not assessed |

Use one row per original attempt and a distinct correction record per gap. Record partial components instead of overwriting the initial result.

| Q ID | Date / attempt | Answer/evidence location | Original score/status | Missed component or assumption | Fresh retest ID / result | Final status |
|---|---|---|---|---|---|---|
| ___ | ___ | ___ | Not assessed | ___ | ___ | ___ |

Inherited scale: **0** = incorrect or insufficient evidence on an assessed attempt; **1** = partial or guided; **2** = independently correct, explained and reproducibly verified. Not assessed is not the same as 0. Do not average original and corrected attempts, assign 2 to copied answers or use a numerical score to compensate for an incomplete safety or evidence gate.

## 4. Original formative questions — attempt all 39 before the key

The original IDs and prompt wording are retained. Where a prompt is compact, apply Section 2's stated assumptions. Write your answers separately.

### 4.1 Lesson 01 — Addresses and addressability

**Q01.** How many bytes and last hex address in a 10-bit byte-addressable model?

**Q02.** 10-bit addresses of 4 B units: capacity? Explain why not necessarily installed memory.

**Q03.** Does a 4 B access starting at decimal 254 fit a bounded 8-bit byte memory? Show range.

Attempt evidence location: ____________________

### 4.2 Lesson 02 — Memory hierarchy

**Q04.** Trace a cacheable load that misses L1D but hits L2; contrast a register-only add.

**Q05.** Why doesn't an ordinary L3 miss automatically read an SSD?

**Q06.** Give two reasons to avoid claiming that every system has a shared L3.

Attempt evidence location: ____________________

### 4.3 Lesson 03 — Volatility and durability

**Q07.** Classify SRAM, DRAM, flash, HDD. Does a UPS change the classification?

**Q08.** Explain why a program update in volatile memory isn't durable.

**Q09.** Is a nonvolatile drive a substitute for backups? Why?

Attempt evidence location: ____________________

### 4.4 Lesson 04 — SRAM, DRAM and refresh

**Q10.** Draw powered feedback versus capacitor storage; which requires refresh?

**Q11.** If a toy bank unavailable 9 cycles in 300, what fraction is available?

**Q12.** Why is DRAM typically main memory rather than all SRAM? State a trade-off and caveat.

Attempt evidence location: ____________________

### 4.5 Lesson 05 — RAM capacity and bandwidth

**Q13.** DDR4-2666, two active 64-bit channels: decimal peak?

**Q14.** 2 × 16 GiB capacity; DDR5-6000 on two 64-bit aggregate paths (4×32). Compute peak two ways.

**Q15.** At 40 GB/s achieved and 64 GB/s comparable peak, utilization relative to peak? Is this CPU utilization?

Attempt evidence location: ____________________

### 4.6 Lesson 06 — Cache lines and locality

**Q16.** 16 B line: for 0x2F, block, offset and inclusive line range?

**Q17.** Compare sequences 4,5,6,7 and 4,4,4,4 with M. Which locality and H/M?

**Q18.** Why might alternating addresses 0 and 16 miss despite reuse in D?

Attempt evidence location: ____________________

### 4.7 Lesson 07 — Cache hits and misses

**Q19.** 24 hits of 32 requests: H/M counts/rates; what if no requests?

**Q20.** 100 L1 requests, 60 hits, L2 hits 30 of remaining. L2 local hit rate, global hit contribution and miss-both rate?

**Q21.** Why can cache inclusion or sharing not be assumed from level name?

Attempt evidence location: ____________________

### 4.8 Lesson 08 — Cache mapping and associativity

**Q22.** M D: map decimal 63 to block/offset/set/tag and reconstruct.

**Q23.** M A: trace `0,8,0,16,8` and give victims on full sets.

**Q24.** Under M F, trace `0,4,8,12,16,0`; explain last miss classification.

Attempt evidence location: ____________________

### 4.9 Lesson 09 — Write policies and coherence

**Q25.** Distinguish write-hit policy from write-miss allocation.

**Q26.** WB W model: cold `R0,W0=3,R16,R0`; H/M, when does backing change?

**Q27.** Why does coherence not imply correct synchronization or disk durability?

Attempt evidence location: ____________________

### 4.10 Lesson 10 — Latency and bandwidth

**Q28.** Transfer 96 MB at ideal 12 GB/s; extra startup 4 µs; total time?

**Q29.** 3 ns lookup, 10% misses, 70 ns additional penalty; AMAT?

**Q30.** Which is usually more latency-sensitive: serial pointer-dependent loads or a large independent sequential stream? Explain caveat.

Attempt evidence location: ____________________

### 4.11 Lesson 11 — Alignment and layout

**Q31.** Next 8-byte aligned address at or above 27? Padding?

**Q32.** Record size/alignment fields 1/1, 4/4, record align 4: offsets, size, padding and second start at base 16?

**Q33.** 8 B access at 60 with 64 B lines: range and lines? Does virtual contiguity imply physical contiguity?

Attempt evidence location: ____________________

### 4.12 Lesson 12 — Memory controllers and NUMA

**Q34.** Draw two-node example and label remote path from node 1 to RAM 0.

**Q35.** 60% local at 60 ns, 40% remote at 110 ns; average in serial model?

**Q36.** What can one conclude if `lscpu` reports one visible NUMA node in a VM?

Attempt evidence location: ____________________

### 4.13 Lesson 13 — ECC and reliability

**Q37.** Even parity for 1000; detect a single flip? Can detect all pairs of flips?

**Q38.** 64 data + 8 check bits: overhead relative to data and fraction of total? SECDED guarantee?

**Q39.** DDR5 on-die ECC reported; host ECC and error counts not provided. What claims are permissible?

Attempt evidence location: ____________________

---

## 5. Worked solutions — open only after recording the independent attempt

The following are authored mathematical and conceptual references. They are not recorded learner observations. Equivalent valid reasoning is acceptable, provided the stated assumptions and required components are preserved. The short checks help diagnose an incorrect answer, not replace the initial derivation.

### Q01 — Ten-bit byte-addressed capacity

Ten binary positions have two possible values each. There are `2^10 = 1,024` distinct addresses. A byte-addressable unit contains one byte, so the modeled capacity is `1,024 × 1 B = 1,024 B = 1 KiB`. The range starts at zero; the final address is `2^10 − 1 = 1,023 = 0x3FF`. Check: `3×256 + 15×16 + 15 = 1,023`. The final address is not the count. Full credit requires both capacity and last hexadecimal address.

### Q02 — Four-byte addressable units

There are still 1,024 distinct address values, but each selects a 4 B unit: `1,024 × 4 = 4,096 B = 4 KiB`. This is the capacity of the declared abstract address space. Physical memory may be smaller or larger than a particular mapped address space, with unmapped holes, reservations, devices or translation. Do not multiply by four when the addressable unit is already a byte. Check: 4 KiB = 4 × 1,024 B.

### Q03 — Bounded access

An eight-bit byte address has inclusive bounds 0–255. Four requested bytes starting at 254 occupy `254,255,256,257` (inclusive end `254+4−1=257`). Only two addresses fit; the access as a whole does not fit. It is invalid in the stated bounded model. Do not silently reduce 256 and 257 modulo 256. Check the range contains exactly four bytes; the actual ISA's response is outside this model.

### Q04 — L2 hit versus register add

```text
Cacheable load: calculate address / applicable translation
       -> L1D lookup: miss -> L2 lookup: hit
       <- data returned (fill upper level as policy dictates)
       -> destination register
Register add: register operands -> ALU -> destination register
```

An L1D miss does not mean every cache missed. In the declared example L2 supplies the requested data; the upper cache may receive a line according to the implementation. A register-only add does not perform an ordinary architectural data-memory load or store; instruction fetch and unrelated hardware activity are separate. Do not claim all processors implement a strictly serial lookup path. Credit requires both paths and their distinction.

### Q05 — Why an L3 miss does not automatically read an SSD

A CPU cache miss normally seeks the corresponding memory block from another permitted cache or the memory subsystem. An SSD is persistent storage accessed through separate I/O and OS/device mechanisms. An access requiring a page not resident in RAM may cause a translation-related fault and OS handling, potentially storage I/O, but this is not the ordinary consequence of a last-level cache miss. A cache line and an OS page are different abstractions. Verify the answer separates DRAM service from storage operations.

### Q06 — L3 topology is not universal

First, some processors lack L3 altogether. Second, where present, L3 may be shared among all cores, partitioned among groups, or private in a particular design. The level label conveys hierarchy position, not exact ownership, inclusion rules or capacity. Check vendor documentation or authorized inventory for the specific platform; report unknown if evidence is missing.

### Q07 — Volatility classification

| Technology | Ordinary retention class |
|---|---|
| SRAM | Volatile |
| DRAM | Volatile |
| Flash | Nonvolatile |
| HDD magnetic media | Nonvolatile |

A UPS maintains electrical supply for some time. It does not turn ordinary SRAM or DRAM into nonvolatile media. Nonvolatile does not mean invulnerable to device failure, data corruption or eventual retention limits. A powered DRAM bank also needs refresh; volatility and refresh are separate ideas.

### Q08 — Volatile program updates and durability

An application can change a variable in RAM or create a pending buffered write without completing a durable storage operation. Loss of process state, system crash or power failure can destroy the update. Durability requires a defined failure model and a completed persistence procedure consistent with the software, OS, controller and storage guarantees. A successful cached store or an application-visible buffered write alone does not establish that guarantee. Do not perform a power-loss experiment to prove this.

### Q09 — Nonvolatile drive versus backup

No. Nonvolatile media retains information without continuous operating power, but a single device may fail, be erased, be corrupted or lose the only copy. A backup is a separately recoverable copy appropriate to the failure model, with tested restoration and suitable version history. A drive's nonvolatility is a property, not a backup strategy. Redundancy and ECC are not replacements for recoverable backups either.

### Q10 — Feedback storage versus capacitor storage

```text
SRAM concept: two powered inverters in a feedback loop
             Q -> [NOT] -> Q_bar
             Q <- [NOT] <- Q_bar
             Access circuitry connects the cell to bit lines.
DRAM concept: bit line -- [access switch] -- storage node
                            ^                    |
                         word line           capacitor
                                                 |
                                           reference node
```

The powered SRAM feedback maintains one of two stable complementary logic states. Ordinary SRAM needs power but no periodic DRAM-style refresh. The DRAM capacitor's charge leaks; sensing and restoration and periodic refresh preserve its encoded state. Both are volatile. The diagram is a concept sketch, not a complete transistor schematic or actual device timing specification. The word line controls the switch, rather than being the data path.

### Q11 — Refresh availability

Available cycles = `300 − 9 = 291`. Fraction available = `291/300 = 97/100 = 0.97 = 97%`. Unavailable fraction is 3%, and the two sum to 100%. The nine cycles are assumed to be the already counted blocked duration for one bank with no other unavailability. This does not directly measure bandwidth, latency, whole-device availability or a real refresh schedule.

### Q12 — DRAM versus SRAM trade-off

DRAM normally has a compact storage cell and lower cost per bit, allowing high main-memory capacity. SRAM's feedback-based cells generally require more area per bit but offer low-latency storage, useful for many caches. DRAM incurs refresh, sensing, restoration and command/timing overhead. Actual density, cost, speed and organization depend on fabrication and design, so these are typical trade-offs rather than universal timing or cost rules.

### Q13 — DDR4-2666 peak

Each active 64-bit path carries 8 B per transfer. The effective rate is 2,666 million transfers/s, already including DDR transfer opportunities. For two equal active paths:

`Bpeak = 2666 × 10^6 × 8 × 2 = 42,656,000,000 B/s = 42.656 GB/s`.

Check: one path gives 21.328 GB/s, twice that is 42.656 GB/s. This is an ideal payload peak at the stipulated effective rate, not a measured rate; the nominal input is treated as exact for the exercise.

### Q14 — DDR5 capacity and equivalent subchannel accounting

Installed capacity = `2 × 16 GiB = 32 GiB = 34,359,738,368 B`. With 6,000 MT/s on the specified paths:

- Aggregate paths: `6000 × 8 B × 2 / 1000 = 96 GB/s`.
- Subchannels: `6000 × 4 B × 4 / 1000 = 96 GB/s`.

Both use 128 aggregate payload bits per transfer. Do not multiply by two again for DDR or count the four subchannels in addition to two full-width paths. Usable RAM and achieved bandwidth remain unknown. The two rate calculations must agree.

### Q15 — Achieved relative to peak

`40 GB/s / 64 GB/s = 5/8 = 0.625 = 62.5%`. The units cancel. This is achieved payload bandwidth divided by an assumed comparable peak, not CPU utilization, memory occupancy or a direct measure of application efficiency. The comparison requires comparable boundaries, transfer direction and payload accounting.

### Q16 — Block and line boundary

`0x2F = 2×16+15 = 47`. With L = 16 B, quotient and remainder are `47 = 2×16+15`. Block ID = 2, offset = 15, start = 32, inclusive end = `32+16−1=47`. In hex, the line is `0x20–0x2F`. Check that it contains 16 addresses and offset 15 is the last byte. The next byte 48 starts a different block.

### Q17 — Spatial and temporal access patterns

Both independent cold runs use block 1, whose addresses are 4–7. The first run traverses nearby bytes (spatial locality); the second repeats the same byte (temporal locality). Under M, the first miss fills the line and no other block is accessed, so both have `M H H H`.

| Step | Spatial address | Offset | H/M | Temporal address | Offset | H/M |
|---|---:|---:|---|---:|---:|---|
| 1 | 4 | 0 | M | 4 | 0 | M |
| 2 | 5 | 1 | H | 4 | 0 | H |
| 3 | 6 | 2 | H | 4 | 0 | H |
| 4 | 7 | 3 | H | 4 | 0 | H |

Each requests 4 B total, has one fill (4 B) and 75% hits. Distinct requested bytes differ: four versus one. Locality describes the request pattern; a hit depends on residency. Neither run may inherit the other run's state.

### Q18 — Conflict despite reuse

In D, addresses 0 and 16 map to blocks 0 and 4. Both have set `b mod 4 = 0`, with different tags (0 and 1). Starting cold, `0,16,0,16` produces M M M M. Each after the first evicts the other resident block, although other sets can remain invalid. The first references are compulsory; subsequent misses are conflicts because an equal-capacity F can retain both blocks. The repeated address pattern has temporal reuse but not realized hits here.

### Q19 — Counts, rates and zero denominator

`H=24`, `M=32−24=8`. Hit rate = `24/32=75%`; miss rate = `8/32=25%`. Check: counts sum to 32 and rates sum to 100%. If N=0, both counts are zero and the rates are undefined (0/0). An undefined rate is not a measured zero-percent hit rate.

### Q20 — Local and global denominators

| Level | Lookups | Hits | Misses |
|---|---:|---:|---:|
| L1 | 100 | 60 | 40 |
| L2 | 40 | 30 | 10 |

L2 local hit rate = `30/40=75%`; L2 global hit contribution = `30/100=30%`; miss both = `10/100=10%`. The global accounting is 60% L1 + 30% L2 + 10% neither = 100%. Equivalently, local miss rates multiply: `0.40 × 0.25 = 0.10` under serial demand forwarding. The local L2 hit rate is not an additional 75% of the original population.

### Q21 — Level names, sharing and inclusion

A level identifies a position in a hierarchy. Inclusion concerns which resident blocks also appear at other levels; sharing concerns which cores or requesters use the cache. A processor may use inclusive, exclusive or other relationships, and private or shared caches in different groupings. Neither property follows from the name L1, L2 or L3. Consult specific platform documentation and avoid inferring usable combined unique capacity by merely adding inclusive caches.

### Q22 — Direct-mapped address decomposition

Decimal 63 = `0x03F` = nine-bit `000111111`. Divide by L=4: `b=15, o=3`. For D, S=4: `i=15 mod 4=3`, `t=floor(15/4)=3`. The bit split is `00011 | 11 | 11` (5 tag, 2 index, 2 offset). Reconstruction: `(3×4+3)×4+3=63`. The line is 60–63. The mapping alone does not say whether the tag is resident.

### Q23 — Two-way LRU trace

All blocks are even and map to set 0 of A. Set 1 remains empty. Record MRU first and LRU last. A dash means no valid eviction.

| Step | Address | Block | Set | Tag | Before | H/M | Victim block | After |
|---|---:|---:|---:|---:|---|---|---|---|
| 1 | 0 | 0 | 0 | 0 | [] | M | — | [0] |
| 2 | 8 | 2 | 0 | 1 | [0] | M | — | [2,0] |
| 3 | 0 | 0 | 0 | 0 | [2,0] | H | — | [0,2] |
| 4 | 16 | 4 | 0 | 2 | [0,2] | M | 2 | [4,0] |
| 5 | 8 | 2 | 0 | 1 | [4,0] | M | 0 | [2,4] |

H/M = M M H M M; one hit, four misses; valid victims block 2 then block 0. The hit at step 3 promotes block 0, which is why block 2 is evicted next. Fill bytes = 16, no writes. Check recency and victims, not just the final hit count.

### Q24 — Fully associative capacity miss

All requests map to F's one set; its capacity is four lines. Recency is MRU→LRU.

| Step | Address | Block/tag | Before | H/M | Victim | After |
|---|---:|---:|---|---|---|---|
| 1 | 0 | 0 | [] | M | — | [0] |
| 2 | 4 | 1 | [0] | M | — | [1,0] |
| 3 | 8 | 2 | [1,0] | M | — | [2,1,0] |
| 4 | 12 | 3 | [2,1,0] | M | — | [3,2,1,0] |
| 5 | 16 | 4 | [3,2,1,0] | M | 0 | [4,3,2,1] |
| 6 | 0 | 0 | [4,3,2,1] | M | 1 | [0,4,3,2] |

Six misses, no hits. The first five are first references to distinct blocks. The final access is a repeat; block 0 is absent even in equal-capacity fully associative LRU, so this is a capacity miss under M's convention. Four distinct other blocks intervene between the two references to block 0. No conflict category is needed for the F reference. The initial fill into invalid entries is not eviction.

### Q25 — Write propagation versus allocation

Write-through propagates cached stores to the next level; write-back retains modified cached data with dirty-state tracking and propagates later when required. Write-allocate fills a block on a store miss; no-write-allocate forwards that store without installing the missed block. These are separate choices; a particular implementation may pair them. A write-hit policy does not determine the miss-allocation policy. Real buffering and granularity are implementation-dependent.

### Q26 — W write-back trace

All requests map to set 0. Backing bytes initially zero. Cache block data is listed in ascending byte-offset order. Each step records state after completion.

| Step | Request | H/M | Resident block | Data bytes | Dirty | Victim | Backing byte 0 | Read result | Fill B | Write B |
|---|---|---|---:|---|---|---|---:|---|---:|---:|
| 1 | R0 | M | 0 | [0,0,0,0] | No | — | 0 | 0 | 4 | 0 |
| 2 | W0=3 | H | 0 | [3,0,0,0] | Yes | — | 0 | — | 0 | 0 |
| 3 | R16 | M | 4 | [0,0,0,0] | No | 0 dirty | 3 | 0 | 4 | 4 |
| 4 | R0 | M | 0 | [3,0,0,0] | No | 4 clean | 3 | 3 | 4 | 0 |

M H M M. At R16, dirty block 0 is written to backing addresses 0–3 before block 4 is filled. Byte 0 becomes 3 at that step, not at the store. The final read returns 3 from the reloaded block. Totals: one hit, three misses, 12 B fills, 4 B outgoing writes and no dirty resident at the end. These are modeled bytes, not real DRAM transactions. Other sets stay invalid.

### Q27 — Coherence, ordering and durability

Coherence coordinates cached copies and accesses to a given memory location, including obtaining the current data according to the protocol. Memory consistency defines allowed observations/orderings across memory operations. Correct concurrent programs need appropriate synchronization, atomics or language-level ordering rules; coherence alone does not make arbitrary concurrent code correct. Nor does bringing cores' views into agreement commit data to a persistent device. Durability is a separate contract over failures and persistence boundaries.

### Q28 — Startup and transfer duration

`D=96×10^6 B`, rate `=12×10^9 B/s`. Transfer time `=D/rate=0.008 s=8 ms`. Startup `4 µs=0.004 ms`. With no overlap, total `8+0.004=8.004 ms`. Check: 12 GB/s × 0.008 s = 96 MB. Do not use binary MiB conversion for MB or charge the startup twice. This is an ideal model, not a timing measurement.

### Q29 — Average memory access time

Lookup time h = 3 ns; local miss fraction m = 0.10; additional penalty p = 70 ns. `AMAT=h+mp=3+0.10×70=10 ns`. Independent weighted path check: hit total 3 ns, miss total 73 ns; `0.9×3+0.1×73=2.7+7.3=10 ns`. Treating 70 ns as total miss duration would answer a different question. AMAT is an average, not every request's latency or elapsed application time.

### Q30 — Latency-sensitive versus streaming workloads

Serial pointer-dependent loads usually have limited independent memory-level parallelism because a returned pointer is required before the next address can be known. They are often more latency-sensitive. A large independent sequential stream may overlap requests, use prefetching and eventually be constrained by sustained bandwidth. Actual behavior depends on cache residency, dependency chains, contention, compute work, hardware and workload size. Neither label is guaranteed for every execution.

### Q31 — Round up to an eight-byte alignment

`27 mod 8=3`. Padding `=(8−3) mod 8=5`. Next aligned address `=27+5=32`. Check: 32 mod 8 = 0 and 24 < 27, so 32 is the smallest acceptable address. No real memory allocation is implied.

### Q32 — Record layout and array stride

Field A has size/alignment 1/1, B has 4/4. A begins at relative offset 0; the cursor becomes 1. B requires alignment 4, so pad offsets 1–3 and place B at offsets 4–7. Cursor 8 is already aligned to 4, so no tail padding. Record size 8 B, payload 5 B, internal padding 3 B, tail padding 0 B. At base 16:

```text
relative:   0  1  2  3  4  5  6  7
absolute:  16 17 18 19 20 21 22 23
content:    A  P  P  P  B  B  B  B
next record start: 24 (16 + 8)
```

Both A and B satisfy required alignment; 5+3=8. The next record begins at 24, not 21 or 23. These are the supplied model's layout rules, not a universal ABI promise.

### Q33 — Crossing cache-line boundaries and contiguity

Eight bytes beginning at 60 occupy addresses 60–67. For L=64, first block = `floor(60/64)=0`, last block = `floor(67/64)=1`. The lines span 0–63 and 64–127. Four requested bytes lie in each. Two intersected lines does not necessarily mean two misses or two physical transactions. Virtually consecutive pages may map to nonconsecutive physical page frames; virtual contiguity alone does not guarantee physical contiguity. Do not inspect real page mappings for this exercise.

### Q34 — Two-node remote access path

```text
Node 1                                Node 0
CPU1 / caches                         CPU0 / caches
     |                                     |
fabric endpoint 1 <--------------> fabric endpoint 0
     |                                     |
controller 1                          controller 0
     |                                     |
RAM 1                                 RAM 0
Remote request: CPU1 -> endpoint 1 -> inter-node fabric
                -> endpoint 0 -> controller 0 -> RAM 0
```

The response returns through the relevant fabric. Node 1's access to RAM 1 would be local in this model. Assume that caches do not already supply the request. Exact controller placement and topology vary; a node is not always one socket. Label both local memories, request origin, destination and the remote fabric traversal.

### Q35 — Weighted serial access latency

`Lavg=0.60×60 ns+0.40×110 ns=36+44=80 ns`. Check using a synthetic 100-request population: `(60×60+40×110)/100=8,000/100=80 ns`. This lies between 60 and 110 ns. The fractions are request fractions and the class latencies are stipulated. The mean alone is not a tail latency, throughput or real runtime measurement.

### Q36 — A single visible NUMA node in a VM

The guest's `lscpu` output reports the topology visible in that environment. A hypervisor may expose one virtual node even when the host has multiple physical locality domains. Thus the observation establishes one guest-visible node at the time of inspection, not the host's socket count, physical memory layout or uniformity of latency. Do not infer or change host configuration. Record host topology as unknown without appropriate evidence.

### Q37 — Even parity

Data `1000` has one 1. Add parity bit 1 so the stored codeword (parity appended) is `10001` with two ones. Flipping any one bit in the protected word changes parity to odd and is detected, but does not identify the erroneous bit. Flipping two distinct bits leaves parity even, so parity alone cannot detect any such pair. For example, flipping the first two data positions produces `01001`, still two ones. This is a synthetic exercise, not physical fault injection.

### Q38 — ECC overhead and guarantee

Encoded size `64+8=72 bits`. Redundancy relative to payload `8/64=12.5%`. Check-bit fraction of total `8/72=1/9≈11.11%`; data fraction `64/72≈88.89%`. The latter two add to 100%. SECDED means correction of any single-bit error and detection (not guaranteed correction) of any double-bit error within the defined protected codeword and error model. It does not guarantee arbitrary multi-bit errors are detected or corrected. Eight check bits alone do not prove that a particular implementation uses a SECDED code or that a product is enabled for system-level ECC.

### Q39 — Qualified ECC claims

The supplied report supports the claim of on-die ECC as documented: protection inside the DRAM device under its specified scheme. It does not establish system-level ECC across the external memory path, controller support/enablement or availability of host error reporting. Actual corrected and uncorrectable event counts remain unknown; no report is not proof of zero errors. Do not infer error-free operation or test the hardware by injecting faults. Record the supplied feature report separately from actual measurements.


## 6. Gap diagnosis and fresh retest design

For each incorrect or partially explained component, return to its mapped lesson and learning-notes worksheet. Preserve the original response. Locate the first incorrect assumption, arithmetic operation, address split or state transition; explain the correct rule and then apply it to a different input. Ask a reviewer to set fresh numbers or a fresh scenario where feasible. If self-studying, choose a variant before opening its solution or computing a reference, then keep prediction and verification separate.

The following are **retest design recipes**, not extra primary questions and not additional gates. Generate a different instance for each missed component. Do not use G, I, P1, P2 or T as substitutes for the fresh retest. For a trace, reset from cold and preserve the original model; an alternative valid sequence must exercise the same failure mechanism. A reviewer can verify the new answer using the rule in the last column. Avoid a variant whose answer is already memorized.

| Original IDs | Change the inputs or scenario | Independent verification method |
|---|---|---|
| Q01–Q03 | Change address width, addressable unit, start and access width; include a boundary-crossing case when bounds were missed. | Count all units, check last index, reconstruct hex, enumerate requested bytes. |
| Q04–Q06 | Use a different cache hit level and register-only operation; contrast a hypothetical architecture without L3 and one with grouped sharing. | Label actual modeled data source, separate instruction fetch and storage I/O; check topology claims against stated configuration. |
| Q07–Q09 | Replace the volatile update scenario with a pending write and a power failure or accidental deletion; distinguish UPS and backup. | Identify the retention, persistence and recovery boundaries separately. |
| Q10–Q12 | Redraw the cell diagram without copying; choose a different positive bank period and blocked duration; explain a different density/cost scenario. | Check feedback and capacitor paths, compute available fraction by counting remaining cycles; avoid universal technology claims. |
| Q13–Q15 | Change rate, capacity or active path count; use equivalent DDR5 widths; choose a new achieved/peak pair. | Compute bytes/s directly and by aggregate bit width; verify binary capacity and comparable denominators. |
| Q16–Q18 | Use a different line size/address; choose a new in-line sequence, repeated byte and conflicting pair (e.g. blocks separated by S in D). | Enumerate exact boundaries, offsets, and cold resident states; compare with equal-capacity F. |
| Q19–Q21 | Change total/hit counts, including a zero-lookup case; specify different L1 and L2 counts and sharing rules. | Conserve counts, use matching local and global denominators; do not divide by zero. |
| Q22–Q24 | Choose another nine-bit address and distinct block trace that exercises LRU promotion, full-set eviction or repeat beyond F capacity. | Reconstruct address; simulate by cards and independently compare last-access order or same-set distinct reuse distance. |
| Q25–Q27 | Change policy case, byte value and same-set victim addresses; use a different concurrent or persistent-storage scenario. | Check allocation separately; compare resident and backing byte arrays after every step; distinguish coherence, synchronization and durability. |
| Q28–Q30 | Use different decimal payload/rate/startup and AMAT inputs; compare a dependent chain with an independent stream in a fresh scenario. | Convert through bytes and seconds; verify AMAT by weighted hit and miss paths, explicitly state timing assumptions. |
| Q31–Q33 | Change starting address, alignment, record field order and base; choose a new access spanning a boundary. | Draw a byte grid, check field and stride alignment, count block intersections by enumeration. |
| Q34–Q36 | Reverse the remote direction or change nodes, durations and fractions; use a different hypothetical guest topology report. | Draw labeled request route, calculate mean by explicit request counts, distinguish visible from physical topology. |
| Q37–Q39 | Choose another four-bit word, simulate one and two flips on paper, change check/data counts, or use a different feature-only ECC report. | Count parity directly, check percentage denominators; qualify code guarantee and keep missing telemetry unknown. |

### 6.1 Correction record

| Correction ID | Original Q / evidence | First error and cause | Correct rule | New input / prediction | Independent check and result | Retest score/date |
|---|---|---|---|---|---|---|
| ___ | ___ | ___ | ___ | ___ | ___ | ___ |

For a state error, preserve the first divergent row even when total hit counts happen to match. For a safety issue, stop and use the safe alternative; never repeat an unauthorized operation. For a missing or unverifiable observation, relabel it or leave it unknown; do not fabricate results. Use learning-notes Sections 9, 11 and 12 to record corrections and the formative gate.

### 6.2 Common error patterns

| Symptom | Diagnose before retest |
|---|---|
| Address count confused with maximum | Check inclusive zero-based range and addressable-unit size. |
| DDR result twice the correct value | Confirm MT/s is effective and subchannels were not double-counted. |
| Correct H/M total but wrong victim | Compare MRU order after each hit and select only within the mapped set. |
| Wrong local rate | Identify the population actually reaching that level. |
| Backing byte updated immediately in W | Distinguish dirty cache state from propagation to backing memory. |
| AMAT off by hit-time contribution | Identify whether supplied miss time is additional or total. |
| Misaligned next record | Round up final cursor to record alignment, including tail padding. |
| ECC or topology certainty without evidence | Restrict the claim to the reported feature or guest-visible topology. |

## 7. Formative completion and project handoff

Use the following review checklist after completing all attempts and fresh retests. It records learner status; it does not pre-certify competence.

- [ ] All 39 original questions attempted independently and saved before opening solutions.
- [ ] Every numerical answer includes units, reasoning and verification.
- [ ] All required diagrams and state-transition ledgers are complete and correctly labeled.
- [ ] Every missed component corrected, independently retested on fresh input and documented.
- [ ] All questions eventually correct with explanation; no unresolved formative errors.
- [ ] Guided and independent lab evidence accepted under their own requirements.
- [ ] Safety and evidence integrity requirements satisfied.
- [ ] Learning-notes formative gate and next review updated; no copied key presented as independent work.

Completion of this formative assessment is not module exit, project acceptance, or a replacement for the fresh practical and knowledge assessment. The project has its own twelve-criterion 24/24 gate and separate vetoes, and the summative assessment has its own independent criteria; do not import these as grading thresholds for formative practice. Read the scheduled `Projects/README.md` and project acceptance criteria before commencing assessed project execution. The next instructional file in the development sequence is `Projects/README.md`.
