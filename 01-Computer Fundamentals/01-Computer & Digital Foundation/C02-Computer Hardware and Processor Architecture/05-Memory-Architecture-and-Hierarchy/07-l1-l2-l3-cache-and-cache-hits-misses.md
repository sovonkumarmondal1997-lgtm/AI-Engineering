# 07 — L1, L2, L3 Cache and Cache Hits/Misses

**Module:** `05-Memory-Architecture-and-Hierarchy/`  
**Category:** `C02-Computer Hardware and Processor Architecture/`  
**Version:** 1.0 — instructional baseline  
**Depth:** Core cache hierarchy, validity and hit/miss accounting; introductory cache sharing, inclusion, prefetch and coherence awareness.

Read the [module README](README.md), review [lesson 02 — memory hierarchy](02-registers-cache-ram-and-secondary-storage-hierarchy.md) and complete [lesson 06 — cache lines and locality](06-cache-lines-and-spatial-temporal-locality.md). Record your work in the [learning-notes workbook](learning-notes.md), particularly the lesson 07 entry and the read-cache ledger. All configurations, traces and counters in this lesson are explicitly synthetic. No processor configuration, physical memory inspection, administrative permission or benchmark is required.

## 1. Introduction — why use multiple caches?

Imagine looking for a frequently used book. First check the desk, then a shelf nearby, then a larger library. If the desk already holds the book, going to the library is unnecessary. If the desk is full, the shelf may hold some of the books that no longer fit on the desk. The analogy describes a hierarchy of opportunities to find something, not the exact physical implementation of a CPU.

From lesson 02, registers are directly named operands in instructions; caches retain selected memory blocks to reduce the cost of retrieving instructions and data. From lesson 06, one byte request can use a whole resident cache line. The cache has a finite capacity, so it cannot retain every block. A nearby cache may be small and fast, while a larger cache farther from the execution unit can retain more blocks. Different sizes and designs provide different trade-offs between latency, capacity, area, cost and energy.

A **hit** tells us that the requested information can be supplied by the cache being checked. A **miss** tells us that the required valid information is not available there. In a hierarchy, the same request can miss L1 and hit L2. These are two different outcomes at two different levels, not a contradiction. Understanding exactly which requests reach each level is the purpose of this lesson.

## 2. Learning objectives and scope

By completion, independently:

- Draw a representative cache hierarchy including L1 instruction and data paths, L2, optional L3, memory controller and DRAM.
- Explain valid-bit and tag-match conditions and why a matching stored data value is not a hit test.
- Explain lookup, hit, miss, fill, eviction and return paths for a cacheable data load.
- Determine hit and miss counts and fractions, including the undefined result for no accesses.
- Distinguish local rates, global contributions, conditional miss fractions and cumulative hit coverage.
- Calculate and verify two-level counts and rates for three fresh cases, and explain a hardware-dependent caveat.
- Extend the same accounting to an illustrative L3 without claiming universal hierarchy organization.
- Explain why hit rate alone cannot establish latency, runtime, bandwidth, or a guaranteed benefit from larger cache capacity.

| Depth | Scope |
|---|---|
| Core | L1/L2/L3 roles, hit/miss conditions, request accounting, local/global denominators, zero-access case, two-level calculation and verification. |
| Introductory | Third-level extension, private/shared caches, inclusive/exclusive/noninclusive relationships, prefetch and coherence awareness. |
| Deferred | Tag/index/way arithmetic and exact LRU (08), write policies and coherence (09), AMAT and latency/bandwidth mathematics (10), detailed processor-specific counters and measurements (module 17), OS memory translation (module 09). |

## 3. Prerequisite diagnostic

Answer before reading the right column. Revisit the indicated topic if you cannot explain your answer.

| Prompt | Expected reasoning |
|---|---|
| Does an arithmetic instruction using register operands necessarily perform a data load? | No; instruction fetch is separate. Review lesson 02. |
| For a 4 B line, which block and offset contain address 10? | Block 2, offset 2, since 10 = 2 × 4 + 2. Review lesson 06. |
| Do addresses 3 and 4 belong to the same 4 B block? | No; blocks are 0–3 and 4–7. |
| What does a cold cache mean in model M? | Every slot is initially invalid. It does not mean a particular electrical temperature. |
| Convert 3/8 to a percentage. | 3 ÷ 8 = 0.375, then ×100 = 37.5%. |
| Can nearby repeated accesses always hit? | No; a line may be absent, evicted or invalidated. |

If a concept is missing, perform a different example rather than memorizing the right column. Know the difference between address labels and contents, and between bytes and byte-transfer rates. No programming is needed.

## 4. What L1, L2 and L3 mean

### 4.1 A representative logical hierarchy

L1 means first-level cache: a cache near the core on the relevant access path. L2 is a second level, and L3 a third level where present. The level number describes the logical hierarchy, not a universal physical position, capacity or fixed access latency. Many processors have distinct L1 instruction and data caches (L1I and L1D). A later cache can hold both kinds of blocks, called a unified cache. A core may have a private L2 or share L2 with other cores; L3 may be shared among some or all cores, distributed across slices, or absent. Additional levels are possible.

The following is a representative diagram. It is not a mandatory circuit topology or a timing diagram.

```text
                  CPU core
        +-----------------------------+
        | instruction fetch | data LSU|
        | registers <--> execution    |
        +---------+------------+------+
                  |            |
                L1I           L1D
                  |            |
                  +-----+------+
                        |
                       L2        private or shared; may be unified
                        |
                       L3        if present; sharing varies
                        |
                  memory controller
                        |
                       DRAM
             - - software / I/O boundary - -
                      SSD/HDD
```

LSU = load/store unit, the functional part of a CPU that handles data loads and stores. The arrows indicate conceptual lookup/request paths; responses travel toward the requester. Register operands do not automatically go through L1D. Instruction fetch, translation and data lookup can overlap depending on the processor. Secondary storage is not the next hardware cache after a DRAM miss: software and I/O arrange access to file-backed data as explained in lesson 02.

### 4.2 Characteristics and roles

| Level or role | Typical role | Design considerations (not guarantees) |
|---|---|---|
| L1I | Instruction blocks for the core's fetch path | Close to fetch logic; often small and low-latency. |
| L1D | Data blocks for load/store access | Close to execution; low latency and sufficient throughput are important. |
| L2 | Retain additional blocks that may not fit L1 | Commonly larger; often slower to access than L1; sharing varies. |
| L3 | Further cache capacity, where provided | Commonly larger/shared in some fashion; communication and contention can matter. |
| Memory controller | Coordinate requests toward main memory | Schedules access to memory devices; not a cache level by definition. |
| DRAM | Resident working instructions/data | Larger capacity, usually greater latency than close caches. |

The caches are commonly SRAM-based and volatile, but specialized implementations exist. Never infer precise timing, cache sizes, sharing or inclusion from the label L2 or L3 alone. A processor without an L3 can still have an effective hierarchy. If a specification reports only a total L3 size, the sharing topology, active capacity and latency may still be unknown.

### 4.3 Private, shared and unified are different descriptions

A private cache is dedicated to a core or specified requester in the stated topology; a shared cache serves more than one requester. A unified cache can handle instruction and data blocks. Private/shared answers who uses it; unified/split answers what kinds of requests it handles. A private unified L2 is possible. A shared unified L3 is also possible. Neither label by itself establishes an inclusion policy.

For a fictional two-core processor, assume each core has its own L1I, L1D and L2, and both cores use one shared L3. Core 0 and core 1 can have separate L1D hits on their own blocks; both may subsequently generate traffic to the shared L3. A counter that includes both cores is not automatically a valid denominator for a core-0-only numerator. Do not infer the actual hardware layout from this example.

```text
 Core 0                   Core 1
 L1I  L1D                 L1I  L1D
   \  /                     \  /
    L2                       L2
       \                   /
            shared L3
                |
             controller
                |
               DRAM
```

## 5. Internal working mechanisms — identifying a hit

### 5.1 Validity and identity

A cache line holds data and management information. A valid indicator tells the lookup mechanism whether the entry represents usable information. A tag is an address-derived identifier compared with the requested block's tag among the eligible locations. A matching tag in an invalid entry does not count as a hit. Nor is a valid entry with the wrong tag sufficient. In the simplified read model, where no permission or coherence complications exist, a hit requires an eligible valid entry with the matching tag. In a real processor, access type, coherence state and other conditions can affect whether a request can be supplied.

| Eligible entry valid? | Tag matches requested tag? | Simple read outcome |
|---|---|---|
| No | No | Miss |
| No | Yes | Miss |
| Yes | No | Miss |
| Yes | Yes | Hit |

If several entries are eligible, any valid matching entry can supply the requested block in the teaching model. The byte offset selects the requested byte inside the matching line. The tag plus the placement context identifies the memory block, not the tag alone. Exact set/tag/way calculation belongs to lesson 08.

Example: a cache slot is valid and contains block 2, covering decimal addresses 8–11. A read of 10 is a hit if that slot is eligible. A read of 24 needs block 6, covering 24–27; a valid line for block 2 does not establish a hit, even if those blocks contain identical bytes. If the slot for block 2 becomes invalid, a read of 10 is no longer a hit solely because its old tag remains in the metadata.

### 5.2 Lookup, fill and response

Use the roadmap's conceptual serial lookup path:

```text
request -> L1D lookup -- hit --> return data
                |
               miss
                v
            L2 lookup -- hit --> fill/respond
                |
               miss
                v
            L3 (if present) --> ... --> memory controller --> DRAM
```

In our serial read-only teaching scenario, a request begins at L1D. The cache checks the eligible entry or entries and validity. On a hit it selects the requested bytes and returns them. On a miss it requests the block from the next modeled level. A successful lower-level lookup or DRAM response supplies the missing data; a fill installs a line where the declared fill policy requires it, possibly evicting an existing line. The response returns to the core. Exact timing, parallel lookup, critical-word forwarding and replacement details are not assumed.

| Scenario | L1D lookup | L2 lookup | L3 lookup (present) | Source for modeled demand |
|---|---|---|---|---|
| Nearby valid copy | H | Not reached | Not reached | L1D |
| L1D absent, L2 supplies | M | H | Not reached | L2 |
| L1D/L2 absent, L3 supplies | M | M | H | L3 |
| All modeled caches miss | M | M | M | DRAM under stated assumptions |

H = hit, M = miss. A level that is not reached does not have a miss for that request. It has no counted lookup. This distinction will matter in every rate calculation. In real systems other caches, translation, memory-mapped I/O, noncacheable requests and prefetch can create different paths; the table describes only the declared model of resident cacheable data loads.

### 5.3 Relationship between levels — inclusion awareness

An inclusive relationship means the relevant upper-level resident blocks must also be represented at the lower level under the specified inclusion policy. An exclusive relationship generally keeps data blocks in distinct levels according to the design rather than duplicating them across the related levels. A noninclusive/nonexclusive organization imposes neither strict inclusion nor strict exclusion. These are conceptual descriptions of particular cache relationships, not universal guarantees about all metadata or transient coherence states.

A fill can copy or move data according to the implementation. Some policies can require invalidation of an upper-level line when a lower-level line is removed. Other policies can avoid that dependency. Because the same block may be present in multiple caches, adding their nominal capacities does not establish the amount of unique data retained. Conversely, a cache may serve requests from other levels or cores. We do not impose an inclusion policy on the single-level model M or on the supplied count-only hierarchy exercises. The latter specify observed-in-model outcomes, not concrete placement states.

Prefetching means retrieving data before an explicit demand request needs it. Coherence manages shared cached copies so they obey the required rules. Both may affect what is resident and which lower-level traffic occurs. The detailed protocols and consistency distinctions are postponed to lesson 09; no actual prefetch or coherence actions occur in our read-only exercises.

## 6. Mathematical foundations — counting before dividing

Let `N` be the number of counted lookups at one specified cache level for one specified request population. Let `H` be its hit count and `M` its miss count. In this binary-outcome teaching model each counted lookup is classified once and only once:

- `N = H + M`, with nonnegative integer counts.
- Hit fraction `h = H/N` and miss fraction `m = M/N`, only for `N > 0`.
- Hit percentage = `100 × H/N`; miss percentage = `100 × M/N`.
- When `N > 0`, `h + m = 1` (or 100%).

A fraction is dimensionless because the unit requests cancels: 8 hits / 12 lookups. A percentage expresses the same fraction per hundred. Do not multiply by 100 twice. Keep exact fractions until the final display; rounded rates can sum to slightly more or less than 100%.

| Counts | Hit fraction | Miss fraction | Explanation |
|---|---|---|---|
| H=8, M=4, N=12 | 8/12=2/3 ≈ 66.67% | 4/12=1/3 ≈ 33.33% | Roadmap single-level example. |
| H=4, M=0, N=4 | 1 = 100% | 0 = 0% | Every counted lookup hit. |
| H=0, M=4, N=4 | 0 = 0% | 1 = 100% | Every counted lookup missed. |
| H=0, M=0, N=0 | Undefined | Undefined | No lookups; 0/0 is undefined. |

If no accesses occurred at a level, record count 0 and rate undefined (not 0%, not 100%). If an instrument lacks the required counter or population, record unknown instead of inventing a zero count. Undefined means a fraction cannot be evaluated for the given denominator; unknown means necessary evidence was not supplied. They are different conditions.

### 6.1 Rate versus count and byte volume

A hit count is not a percentage and neither count is a byte count. In model M, each one-byte read is one request; every miss fills exactly one 4 B line. Thus for 12 such requests and four misses, requested payload is 12 B and read-fill payload at the modeled interface is 4 × 4 = 16 B. Distinct requested bytes must be counted separately. This does not establish traffic at DRAM in a real multi-level system. A wider request spanning lines may lead to multiple counted lookups and different counting rules; do not mix those counts with our one-byte demand model.

### 6.2 Define the population before interpreting rates

Write down the cache level, core or requester, access type (data loads, instruction fetches, etc.), observation interval or synthetic trace, initial state if tracing, and whether the count includes prefetch, stores, writebacks, retries or speculative traffic. For this lesson's multi-level examples, every original CPU data demand generates exactly one L1D lookup; only misses proceed to the next modeled level. There is no extra traffic. Every event in the count worksheet is a modeled request, not a hardware counter measurement.

For example, suppose a data-cache ledger reports 80 hits among 100 data lookups, and a separate instruction-cache ledger reports 180 hits among 200 instruction lookups. The data hit rate is 80/100 = 80%. The instruction hit rate is 180/200 = 90%. Only if intentionally reporting a combined population with compatible event definitions may one calculate (80+180)/(100+200) = 260/300 ≈ 86.67%. This is not the data-only hit rate. Averaging the two percentages gives 85%, which is not the combined fraction because the two populations differ in size.

## 7. Single-level ledger — from addresses to counts

Use the canonical read model M, configuration D, introduced in lesson 06: 9-bit byte addresses 0–511 decimal, 512 B backing, 16 B data capacity, four slots holding 4 B lines, direct mapped, cold (all invalid), one-byte reads, no timing, prefetch, writes, coherence or other requester. The eligible slot is the block number modulo 4; exact LRU is trivial with one slot per set. On a miss, install the block in its eligible slot. This is one cache only; do not rename the backing memory as L2.

Trace decimal addresses `0,1,2,3,4,5,6,7,8,9,12,13`. Compute block number by integer division by 4 and compare the eligible resident. Write the state as block numbers; `—` means invalid.

| Step | Address | Block | Offset | Slot | H/M | State after request [0,1,2,3] |
|---:|---:|---:|---:|---:|---|---|
| 1 | 0 | 0 | 0 | 0 | M | [0,—,—,—] |
| 2 | 1 | 0 | 1 | 0 | H | [0,—,—,—] |
| 3 | 2 | 0 | 2 | 0 | H | [0,—,—,—] |
| 4 | 3 | 0 | 3 | 0 | H | [0,—,—,—] |
| 5 | 4 | 1 | 0 | 1 | M | [0,1,—,—] |
| 6 | 5 | 1 | 1 | 1 | H | [0,1,—,—] |
| 7 | 6 | 1 | 2 | 1 | H | [0,1,—,—] |
| 8 | 7 | 1 | 3 | 1 | H | [0,1,—,—] |
| 9 | 8 | 2 | 0 | 2 | M | [0,1,2,—] |
| 10 | 9 | 2 | 1 | 2 | H | [0,1,2,—] |
| 11 | 12 | 3 | 0 | 3 | M | [0,1,2,3] |
| 12 | 13 | 3 | 1 | 3 | H | [0,1,2,3] |

First derive counts from the table: four misses on first accesses to blocks 0, 1, 2 and 3, and eight hits. Independently group the addresses by their block ranges: four requests in block 0 (one miss, three hits), four in block 1 (one miss, three hits), two each in blocks 2 and 3 (one miss, one hit per block). The groups map to distinct slots, so none is evicted. Both methods give H=8 and M=4. This is an example that realizes the roadmap's 8/4 count. A grouping shortcut without checking eviction would not be valid for arbitrary traces.

## 8. Two-level hierarchy — local and global accounting

### 8.1 Define the serial demand-only model Serial-2

Model Serial-2 is an additional count-only worksheet, not a new canonical cache model. It has two cache levels L1D and L2. All original data read requests are for valid resident-memory addresses; each request fits within one line for the purposes of counting, and receives exactly one classified lookup at L1D. Each L1D miss produces exactly one L2 lookup for that demand. Each L2 miss passes beyond the two caches; if there is no further cache or alternative source and DRAM supplies all residual demands, that count is the modeled DRAM-demand count. No prefetch, writeback, instruction fetch, speculation, retries, coalescing, coherence or other requester contributes traffic. Capacities, line sizes, tags and initial contents are unspecified because the input counts are supplied, not inferred from addresses. No concrete cache trace or latency measurement is implied.

Define `N0` as original requests, `N1` as L1 lookups, `N2` as L2 lookups, `H1, H2` as hits at each level, and `M1, M2` as misses at each level. Subscript 1 or 2 identifies the level; the count-only model is named Serial-2. Then:

- `N1 = N0`, `N1 = H1 + M1`.
- `N2 = M1`, `N2 = H2 + M2`.
- `N0 = H1 + H2 + M2` (conservation of original demands).

The last equation is a partition of original requests by where the request is supplied or whether it misses both. Each demand belongs to exactly one outcome group. It is not a sum of all cache lookups. The total lookups across both levels are `N1 + N2`, which can exceed `N0`.

```text
N0 original requests
  |-- H1 supplied by L1
  `-- M1 = N2 requests reach L2
          |-- H2 supplied by L2
          `-- M2 miss both levels
```

### 8.2 Local fractions, global fractions and cumulative coverage

| Quantity | Formula | Denominator meaning |
|---|---|---|
| L1 local hit | H1/N1 | All original requests in Serial-2. |
| L1 local miss | M1/N1 | All original requests in Serial-2. |
| L2 local hit | H2/N2 | Only demands reaching L2. |
| L2 local miss | M2/N2 | Only demands reaching L2. |
| L2 reach fraction | N2/N0 | All original requests. |
| L2 global hit contribution | H2/N0 | Fraction of original requests supplied at L2, after L1 miss. |
| Global miss through L2 | M2/N0 | Fraction of original requests missing both. |
| Cumulative hit through L2 | (H1+H2)/N0 | Fraction supplied by either cache. |

All fractions require their specific denominator to be positive. In Serial-2 the L1 local and global rates coincide because every original request reaches L1. We explicitly use *global hit contribution* to mean the fraction of original demands served at that level, and *cumulative hit* to mean served at that level or any earlier one. Different documents may use different terminology; read definitions, not just the label. Local L2 miss is conditional on reaching L2; it does not mean the miss fraction of all original CPU demands.

For positive `N0` and `N2`, the conditional rule follows directly from cancellation:

```text
m1 = M1/N0
m2 = M2/N2
N2 = M1
m1 × m2 = (M1/N0) × (M2/M1) = M2/N0
```

The product does not assume that L1 and L2 misses are statistically independent. The second fraction is taken among the L1 misses, not among all CPU requests. Similarly, if `h2 = H2/N2`, then the L2 global hit contribution is `m1 × h2`. The cumulative hit rate is `h1 + m1 × h2`, equivalent to `1 − m1 × m2` when both local miss fractions are defined. These identities apply to the stated serial population only.

If `N0 > 0` but `N2=0`, then `M1=0` and `H2=M2=0`. L2 local rates are undefined. Its global hit contribution and global miss-through-L2 fraction are both 0/N0=0. Cumulative hit is 100%. Do not multiply zero by an undefined local fraction; use the counts directly. If `N0=0`, all global rates are undefined too.

## 9. Worked two-level examples — exact roadmap counts

### 9.1 Example A — 100 requests

The CPU issues 100 modeled data requests. L1 supplies 80 and misses on 20. L2 handles exactly those 20 requests, supplying 15 and missing five. No additional traffic. The counts are:

| Level | Reached N | Hits H | Misses M | Local hit | Local miss |
|---|---:|---:|---:|---:|---:|
| L1D | 100 | 80 | 20 | 80% | 20% |
| L2 | 20 | 15 | 5 | 75% | 25% |

Step 1: L1 hit fraction = 80/100=0.8, or 80%; miss fraction = 20/100=0.2, or 20%.

Step 2: L2 receives the 20 misses, not all 100 requests. Local L2 hit fraction = 15/20=0.75, or 75%; local miss fraction = 5/20=0.25, or 25%.

Step 3: express every terminal outcome using the original denominator of 100. L1 contributes 80/100=80%; L2 contributes 15/100=15%; both miss on 5/100=5%. Cumulative hit through L2 = (80+15)/100=95%.

Step 4: verify conservation: 80+15+5=100. Independently use conditional products: 0.20×0.75=0.15 and 0.20×0.25=0.05. Their sum plus 0.80 is exactly 1. The 120 total cache lookups (100+20) are not 120 original requests.

```text
100 original CPU data requests
  +-- 80 L1 hits ------------------> 80% of original
  +-- 20 L1 misses -> L2 lookups
       +-- 15 L2 hits -------------> 15% of original
       `--  5 L2 misses ----------->  5% of original
                         total: 80 + 15 + 5 = 100
```

Do not add 80%+75%=155%; the local percentages use different denominators. If L3 exists, the five residual demands may reach it; they are not automatically five physical DRAM transactions.

### 9.2 Example B — 200 requests

Original requests = 200, L1 hits =160, remaining L1 misses =40, L2 hits=30, L2 misses=10. Derive the rates from scratch:

| Quantity | Calculation | Result |
|---|---|---|
| L1 hit | 160/200 | 80% |
| L1 miss | 40/200 | 20% |
| L2 local hit | 30/40 | 75% |
| L2 local miss | 10/40 | 25% |
| L2 global hit contribution | 30/200 | 15% |
| Miss through L2 | 10/200 | 5% |
| Cumulative hit | 190/200 | 95% |

Verification: 160+30+10=200, and `(40/200) × (10/40)=10/200`. The fractions match Example A because every count doubled. The absolute number of residual requests doubled from five to ten; equal rates do not mean equal traffic or runtime.

### 9.3 Example C — reverse reasoning from conditional rates

Assume `N0=400`, L1 hit fraction=0.70, L2 local miss fraction=0.25. Treat these as exact fractions, not rounded measurements. L1 hits = 400×0.70=280, misses=120. L2 receives 120, misses=120×0.25=30 and hits=90. Global miss through L2=30/400=7.5%. L2 global hit contribution=90/400=22.5%. Cumulative hit=370/400=92.5%. Independent check: 0.30×0.25=0.075; 280+90+30=400. If percentages are rounded in an actual report, they may not determine unique integer counts; request the raw counts instead of manufacturing precision.

## 10. Extend the model to L3 (illustrative)

Model Serial-3 extends Serial-2 with L3. The same demand-only assumptions apply and each L2 miss leads to exactly one L3 lookup, `N3=M2`. Let `H3` and `M3` denote L3 hit and miss counts. Then `N3=H3+M3` and `N0=H1+H2+H3+M3`. If DRAM is the only remaining source, `M3` is the count of original demands that reach DRAM in the model. It is not a physical DRAM command count. If any reached level has zero lookups, its local fractions are undefined; use count conservation rather than multiplying by undefined quantities.

Example: 1,000 original data demands; 850 L1 hits; 100 L2 hits; 40 L3 hits. Calculate the rest.

| Level | N | H | M | Local hit | Local miss | Global hit contribution |
|---|---:|---:|---:|---:|---:|---:|
| L1D | 1000 | 850 | 150 | 85% | 15% | 85% |
| L2 | 150 | 100 | 50 | 2/3 ≈ 66.67% | 1/3 ≈ 33.33% | 10% |
| L3 | 50 | 40 | 10 | 80% | 20% | 4% |

The residual count is 10, so miss through all three =10/1000=1%. Cumulative hit through L2=950/1000=95%; cumulative hit through L3=990/1000=99%. Check 850+100+40+10=1000. Using exact conditional fractions, `(150/1000) × (50/150) × (10/50)=10/1000`. There are 1000+150+50=1200 modeled cache lookups, not 1200 demands. Again, this calculation assumes serial demand forwarding, not a particular L3 size, tag structure, inclusion relationship or cache line size.

```text
1,000 original demands
  850 served at L1        85%
  100 served at L2        10%  (100 of 150 reached)
   40 served at L3         4%  (40 of 50 reached)
   10 miss all             1%
  ---------------------------
1,000                    100%
```

If a real CPU has no L3, do not report its L3 hit rate as 0%. Mark L3 absent/not applicable when supported by the specification, or unknown when the specification is missing. An existing L3 that receives no demands has zero lookups and undefined local hit rate; that is different from absence.

## 11. Boundary cases, engineering trade-offs and limitations

### 11.1 Denominator traps and inconsistent data

| Input in Serial-2 | Correct interpretation |
|---|---|
| N0=64, H1=64, N2=0 | L1 hit 100%; L2 local undefined; zero global miss, cumulative hit 100%. |
| N0=64, H1=0, H2=48 | N2=64; L2 local/global hit 75%; miss both 25%. |
| N0=0, H1=0, H2=0 | Both local and all global fractions undefined. |
| N0=100, H1=90, H2=12 | Invalid Serial-2 input: L2 receives only 10, so cannot have 12 hits. Do not compute a negative miss rate. |
| N0=100, H1=90, actual mixed L2 lookups=25 | The declared Serial-2 assumptions do not fit the data; identify extra traffic or event definitions before applying conditional products. |

If the original count and per-level counts do not conserve demands, first verify the source and assumptions. A real profiler may count instruction requests, prefetches, line fills, stores, outstanding/coalesced requests, speculative accesses or other cores; some counters count events per instruction rather than per lookup. Different time windows or reset points can also matter. Do not claim that a hardware counter is broken just because it does not fit our simplified worksheet. A measured rate must have a documented event definition, workload and method. Those topics belong to module 17.

### 11.2 Why L2 local hit rate can be misleading

Compare these two hypothetical runs under Serial-2, each with 1000 original data requests. These are supplied count sets, not measurements of an upgraded processor.

| Run | L1 hits | L2 reached | L2 hits | L2 local hit | Miss through L2 | Cumulative hit |
|---|---:|---:|---:|---:|---:|---:|
| A | 900 | 100 | 40 | 40% | 60/1000=6% | 94% |
| B | 600 | 400 | 320 | 80% | 80/1000=8% | 92% |

Run B has a higher local L2 hit fraction but more original requests miss both. L1 filters the request population differently. Thus comparing one local rate cannot alone establish the end-to-end result. A useful investigation reports counts at each level, reach fractions, cumulative hit coverage and relevant latency/traffic evidence.

### 11.3 Design trade-offs

More capacity at a later level can retain additional blocks and reduce misses to expensive sources, but only for workloads and placements that benefit. Larger or additional caches consume hardware area and energy and may add lookup/interconnect overhead. A shared cache can allow flexible use of capacity but may introduce interference or contention. Private caches can offer closer access but may duplicate data and need coordination. Prefetch can increase useful hits but may also generate extra traffic and evictions. More layers can reduce downstream demands while also adding complexity. A higher hit rate need not yield proportionally lower runtime: hit time, miss cost, overlapping requests, bandwidth, computation and workload behavior matter. Average memory access time (AMAT) and transfer duration are studied in lesson 10; no timing is calculated here.

An L3 capacity advertised as twice another processor's does not justify a claim that a program runs twice as fast. Installed RAM capacity likewise does not guarantee a higher cache hit rate. Never add cache data capacity to installed RAM or treat it as persistent backup.

## 12. Guided practical activity — paper-card and demand ledger

**Purpose:** independently predict one-cache outcomes and reconcile a two-level count worksheet. **Materials:** paper, pencil, optional calculator. Use only synthetic byte addresses, four paper slots and a tally sheet. Limit the activity to the twelve requests below, one reset and a short arithmetic worksheet. No hardware access, simulator installation, elevated commands, cache disabling, stress testing or memory allocation experiments. An optional graphical simulator is addressed by the later lab; paper is sufficient for this lesson.

### 12.1 Run a fresh single-cache trace

Use model M configuration D exactly as in Section 7. Start cold. Decimal single-byte reads: `8,9,24,25,8,12,13,24,28,29,12,12`. Before moving any cards, write the block IDs, expected H/M and expected counts. Then on a separate sheet draw four slots labelled 0–3; for each read compute the eligible slot, inspect the resident card, record H or M, replace only on a miss, and record the resulting slot state. Use block cards, not actual stored values. Repeat with an empty state if you need to debug; never quietly reuse a warmed state.

| Step | Address | Block/offset | Eligible slot | Prior resident | Predicted H/M | Paper-run H/M | State after |
|---:|---:|---|---|---|---|---|---|
| 1 | 8 | — | — | — | — | — | — |
| 2 | 9 | — | — | — | — | — | — |
| 3 | 24 | — | — | — | — | — | — |
| 4 | 25 | — | — | — | — | — | — |
| 5 | 8 | — | — | — | — | — | — |
| 6 | 12 | — | — | — | — | — | — |
| 7 | 13 | — | — | — | — | — | — |
| 8 | 24 | — | — | — | — | — | — |
| 9 | 28 | — | — | — | — | — | — |
| 10 | 29 | — | — | — | — | — | — |
| 11 | 12 | — | — | — | — | — | — |
| 12 | 12 | — | — | — | — | — | — |

Save your prediction and paper-run record before comparing with this expected key:

```text
M H M H M M H M M H M H
final slots [invalid, invalid, block 6, block 3]
```

Expected H=5, M=7, N=12; hit fraction 5/12≈41.67%, miss fraction 7/12≈58.33%. Requested payload=12 B; fill payload=28 B. Why more misses than distinct blocks? Blocks 2 and 6 compete for slot 2; blocks 3 and 7 compete for slot 3. Verify by grouping accesses per slot in chronological order (not just unique block count), then recombine counts. Each previously unseen block first causes a miss; a displaced block can also miss on a later reference. Full miss taxonomy belongs to lesson 08.

### 12.2 Reconcile a separate two-level count worksheet

This is model Serial-2, not a continuation of the paper trace. Take 240 original demands, 180 L1 hits and 45 L2 hits. Independently predict N2 and M2, compute all local/global rates, draw a nested request tree, then verify with conservation and conditional products.

Expected (after attempt): N1=240, M1=N2=60, H2=45, M2=15; local L1 hit/miss 75%/25%; local L2 hit/miss 75%/25%; global L2 hit contribution 18.75%; miss both 6.25%; cumulative hit 93.75%. The three terminal counts sum to 240, and 0.25×0.25=0.0625. L1 and L2 having identical local rates does not mean that both serve 75% of original demands.

### 12.3 Evidence and remediation

In the learning-notes file record date, exact relative filename, model/configuration, decimal addresses, initial state, expected result before the run, paper-run result actually obtained, and independent check. Distinguish supplied counts, predictions, reference-model outputs and actual paper-card executions. No hardware observations or measured timing were produced by this activity. If you only read the expected key, mark the independent run pending. If your prediction and paper run disagree, preserve both and identify the first divergent row. Check address base, block range, slot, validity, state update and then denominators. Correct the rule and execute a fresh trace, e.g. `0,1,16,17,0,2` from cold in model D, before consulting the answer in Section 15. Reuse the same process on newly chosen counts for Serial-2.

## 13. Engineering applications and transfer

| Discipline | Application of this lesson | Boundary and evidence |
|---|---|---|
| Software engineering | Repeated traversal and memory layouts affect locality and cache pressure. | Establish workload and actual measurements before optimizing. |
| Data engineering | Sequential batches and repeated transformations can have different cache behavior. | Disk throughput and CPU cache hit rate are different metrics. |
| Backend/distributed systems | Reason about layered lookups and denominator filtering. | Application caches and CPU hardware caches differ in semantics; do not transfer policies blindly. |
| DevOps/SRE/platform engineering | Interpret counters and compare like-for-like workloads. | Observability, profiler setup and incident diagnosis are later modules. |
| ML/deep learning | Repeated operations on weights or tensors may exploit reuse; streaming can create traffic. | Raw tensor size alone cannot predict hits; GPU memory hierarchy differs. |
| MLOps/AI infrastructure | Investigate host-side input preparation and cache-sensitive serving workloads. | Latency and throughput require actual workload evidence, not cache-size marketing. |

A practical question to ask is: which requests reach each level, and what data do they actually reuse? For example, a data preprocessing loop that revisits a small buffer may benefit from reuse, whereas a large one-pass stream can fill and displace cache lines. But a small working set can still conflict in a restricted placement model. The appropriate optimization depends on data layout, instructions, concurrency, hardware and measurements. Do not claim a particular workload is memory-bound solely from this lesson's calculations. Detailed layouts are in lesson 11; detailed cache placement is next.

## 14. Common mistakes and troubleshooting

| Mistake | Correct rule and verification |
|---|---|
| Valid bit set means any requested data hits | Also require a matching identity in the eligible location(s). |
| Matching tag in an invalid slot is a hit | Invalid metadata cannot establish a resident block. |
| L1 miss is a DRAM access | Check whether a lower cache supplies the request first. |
| L2 not reached counts as L2 miss | It is no lookup, so exclude it from both L2 H and M. |
| Divide L2 hits by original demands to obtain local rate | Use L2 lookups; original denominator gives global hit contribution. |
| Add local hit percentages | Partition original requests and add global contributions instead. |
| Divide 0 by 0 and report 0% | Undefined; use a blank/undefined marker for local rate. |
| Multiply conditional rates without checking routing | Verify each next-level lookup count equals prior misses. |
| Compare rates from unequal workloads as if identical | Record absolute counts, access populations, time interval and conditions. |
| Every L3 is shared by all cores | Topology varies; obtain actual specification or mark unknown. |
| A cache hit means zero access time | Hits still require lookup and data retrieval; timing is deferred. |
| More RAM or cache capacity guarantees speed | Capacity is not a benchmark; examine workload and actual performance. |

When debugging, establish the first step where your model diverges, not merely the final percentage. Confirm that no counts are negative or exceed their denominators; check every level's `N=H+M`; check forwarding equalities; reconstruct the global partition. If rounding changes a displayed total, retain exact fractions in the notes. If a hardware detail is missing, mark unknown. Do not seek administrator permissions or change system settings to force a result.

## 15. Independent practice — attempt before reading the key

Write your reasoning in the lesson 07 learning-notes entry. For each rate, state its numerator, denominator and meaning. For each trace declare its starting state, record H/M by request and verify by an independent check. All counts below are synthetic. Use Serial-2 or Serial-3 only where explicitly stated. The practice questions are not the final module assessment.

| ID | Question |
|---|---|
| Q01 | Draw the instruction and data paths from a CPU core to DRAM. Where are L1I and L1D? Is L3 mandatory? |
| Q02 | A valid eligible entry has the wrong tag. Another entry has a matching tag but is invalid. Does either alone establish a hit? Explain. |
| Q03 | Explain an L1D miss followed by an L2 hit. Which cache levels were reached? Must DRAM supply the demand? |
| Q04 | Distinguish private/shared and split/unified. Explain why adding L1 and L2 sizes need not give unique resident data capacity. |
| Q05 | A single cache sees 48 lookups, 36 hits. Compute misses and rates. |
| Q06 | A single cache sees zero lookups. What are the counts and rates? What if the counters were not provided? |
| Q07 | Model M, D, cold: `0,1,16,17,0,2`. Record the six H/M outcomes, final slots, H/M counts, rates and fill bytes. |
| Q08 | Model M, D, cold: `4,5,6,7,8,9,4,8`. Determine H/M, state, requested payload and fill payload. |
| Q09 | Serial-2: N0=120, H1=90, H2=18. Derive every count, L1 and L2 local rates, L2 global hit, miss both and cumulative hit. |
| Q10 | Serial-2: N0=500, L1 hit fraction=0.60, L2 local hit fraction=0.80. Derive counts, global outcomes and cumulative hit. |
| Q11 | Serial-2: N0=80, H1=80. Explain all rates, including undefined and defined zeros. |
| Q12 | Serial-2: N0=96, H1=0, H2=72. Compare L2 local and global hit fractions and compute miss both. |
| Q13 | Serial-2: N0=100, H1=75, H2=30. Identify the inconsistency and state the correct response. |
| Q14 | Serial-3: N0=800, H1=600, H2=120, H3=60. Compute N1,N2,N3, misses per level, local rates, global contributions, miss all and cumulative hit. |
| Q15 | A data-only ledger shows 45/60 hits; an instruction-only ledger shows 54/60. Find their separate fractions and the deliberately combined fraction, assuming compatible counting. |
| Q16 | A hardware report says 20 L1D demand misses and 33 L2 total lookups. Does Serial-2 necessarily apply? Identify two possible explanations and evidence needed. |
| Q17 | A processor has no L3; another has an L3 with no requests during the interval. How should their L3 local rates be recorded? |
| Q18 | Explain three reasons why an increase in cache hit rate need not produce the same percentage reduction in runtime. |

### 15.1 Worked answers and independent checks

**Q01.** Draw separate instruction-fetch and data load/store paths leading through L1I and L1D in the representative split-L1 model. Both may access L2, then L3 if present, then the controller and DRAM. Registers are used by execution; storage I/O is a separate software-mediated path. L3 is optional. Verify by explaining the register-only arithmetic, L1D-hit and lower-cache-hit paths without the drawing.

**Q02.** Neither condition alone is sufficient: the first entry does not represent the requested block; the second cannot supply usable valid data. In our simple model the hit test is `eligible AND valid AND matching identity`. Check all four validity/tag combinations in Section 5.1. Actual coherence and permissions can add conditions.

**Q03.** L1D receives and misses the request; L2 receives and supplies it. L3 and DRAM are not required to supply that modeled demand. A line may be filled above according to policy. Verify that one original demand contributes one L1 miss and one L2 hit but only one terminal served-by outcome.

**Q04.** Private/shared describes requester membership, split/unified describes instruction/data organization. An inclusive relationship can duplicate data blocks across levels; even without strict inclusion, overlap may be present. Nominal capacity excludes metadata under the lesson's data-capacity definition and is not unique payload across the hierarchy. Verify with a paper example: one block copied into both levels represents two resident copies of one distinct block.

**Q05.** M=48−36=12; h=36/48=3/4=75%; m=12/48=1/4=25%. Check 36+12=48 and 75%+25%=100%.

**Q06.** H=M=N=0 if the zero-lookup condition is known. Both local rates are undefined; 0/0 has no unique quotient. Missing counters are unknown, not proof of zero events. Verify by distinguishing a positive-denominator zero hit count from a zero denominator.

**Q07.** Block identities are 0,0,4,4,0,0; all use slot 0. Starting invalid, the first 0 misses; second hits; block 4 misses and evicts 0; second 4 hits; block 0 misses and evicts 4; last 0 hits. `M H M H M H`; final slots `[0,—,—,—]`. H=3, M=3, N=6; 50% each. Fill=3×4=12 B, requested=6 B. Verify by running the chronological slot sequence of block identities and counting changes including initial invalid-to-valid.

**Q08.** Block identities 1,1,1,1,2,2,1,2; slots 1 and 2 do not conflict. `M H H H M H H H`; final `[—,1,2,—]`; H=6, M=2, N=8, 75% hits and 25% misses. Requested=8 B and fills=8 B. Verify that each distinct block is first loaded exactly once and remains resident; all later accesses hit. Equal byte totals do not mean each one-byte request fetched a line.

**Q09.** N1=120, H1=90, M1=N2=30, H2=18, M2=12. Local L1 h=90/120=75%, m=25%; local L2 h=18/30=60%, m=40%. Global contribution of L2=18/120=15%, miss both=12/120=10%, cumulative=(90+18)/120=90%. Check 90+18+12=120 and 0.25×0.40=0.10.

**Q10.** N1=500; H1=500×0.60=300, M1=N2=200. H2=200×0.80=160, M2=40. Local L1 60%/40%, local L2 80%/20%. Global hit contributions 60%, 32%; miss both 8%; cumulative 92%. Verify 300+160+40=500 and 0.40×0.20=0.08. These exact given fractions give integer counts.

**Q11.** N1=80, M1=0, N2=0, H2=M2=0. L1 hit=100%, miss=0%. L2 local hit and miss undefined; global L2 hit contribution=0/80=0%, miss through L2=0%, cumulative=100%. Verify count conservation. The conditional product is not used with undefined L2 rates.

**Q12.** N1=96, M1=N2=96, H2=72, M2=24. L1 hit=0%, miss=100%; local L2 hit=72/96=75%, equal to global L2 hit because all demands reach it. L2 miss local/global=25%; cumulative hit=75%. Check 0+72+24=96.

**Q13.** M1=N2=25 but H2=30>N2. In Serial-2 this is invalid; do not compute M2=−5 as a real miss count. Confirm input and population or revise the model if extra traffic exists. Check the general invariant `0 ≤ H2 ≤ N2` before dividing.

**Q14.** N1=800, M1=200=N2; M2=200−120=80=N3; M3=80−60=20. Local L1=75% hit/25% miss; local L2=60%/40%; local L3=75%/25%. Global hit contributions=600/800=75%, 120/800=15%, 60/800=7.5%; miss all=20/800=2.5%; cumulative through L2=90%, through L3=97.5%. Verify 600+120+60+20=800 and 0.25×0.40×0.25=0.025.

**Q15.** Data=45/60=75%, instruction=54/60=90%; deliberate combined fraction=(45+54)/(60+60)=99/120=82.5%. Equal denominators happen to make the unweighted mean equal to the combined fraction here; that is not true for unequal denominators. Verify by combining 99 hits and 21 misses into 120 total events. The data-only fraction remains 75%.

**Q16.** No: Serial-2 requires N2 to equal M1 for the same population. L2 may also count instruction-cache misses, prefetch, writes or other cores; alternatively, counters may use different event definitions or observation windows. Obtain the exact event definitions, request type, core scope and same-window counts, and then determine whether a compatible subset can be constructed. Do not subtract invented extra events to force a match.

**Q17.** Absent L3: not applicable, if confirmed by specification. Present but unaccessed L3: N=0, local rates undefined. Unknown topology or counts: unknown. Verify that the reason for the status is recorded with the source.

**Q18.** Higher hit rates may occur at a slower cache, miss costs can differ, and processors can overlap memory activity with computation or other requests. Workload and bandwidth can also change. Any three correctly explained reasons suffice. A hit rate is a dimensionless fraction, not a duration. A later timing model must explicitly state its assumptions; real runtime claims need measurement.

## 16. Fresh mastery assessment — three two-level cases

Keep the worked key hidden until completing your own written response. Each case uses the count-only serial demand model Serial-2. For all three, compute N1,H1,M1,N2,H2,M2; local hit and miss rates; global L1 and L2 hit contributions, global miss through L2 and cumulative hit. Write intermediate calculations, verify conservation and use a conditional-product second check wherever defined. Mark undefined results correctly. These are not the project or final module assessment fixtures.

| Case | Fresh input |
|---|---|
| M1 | 320 original demands, 224 L1 hits and 72 L2 hits. |
| M2 | 240 original demands, exact L1 miss fraction 3/8 and exact local L2 hit fraction 2/3. |
| M3 | 128 original demands, all hit L1; L2 present, no extra traffic. |

Additional conceptual demonstration: explain why zero local L2 lookups makes its local rates undefined while its global miss contribution can be zero; then give one specific hardware-dependent caveat that can invalidate the serial forwarding relation. Draw an L1 hit and L1 miss/L2 hit path and state which cache is reached. These demonstrations are part of independent mastery, not bonus points to compensate for a wrong calculation.

### 16.1 Assessor key — only after a saved attempt

| Case | N1 | H1 | M1 | N2 | H2 | M2 |
|---|---:|---:|---:|---:|---:|---:|
| M1 | 320 | 224 | 96 | 96 | 72 | 24 |
| M2 | 240 | 150 | 90 | 90 | 60 | 30 |
| M3 | 128 | 128 | 0 | 0 | 0 | 0 |

| Case | L1 local hit/miss | L2 local hit/miss | L1 global hit | L2 global hit | Miss both | Cumulative hit |
|---|---|---|---|---|---|---|
| M1 | 70% / 30% | 75% / 25% | 70% | 22.5% | 7.5% | 92.5% |
| M2 | 62.5% / 37.5% | 2/3 / 1/3 | 62.5% | 25% | 12.5% | 87.5% |
| M3 | 100% / 0% | Undefined / undefined | 100% | 0% | 0% | 100% |

M1: `320−224=96`; `96−72=24`; `224+72+24=320`. Conditional miss check `(96/320) × (24/96)=24/320=0.075`. L2 local hit is 72/96, not 72/320.

M2: `240×3/8=90` misses L1, so L1 hits=150. L2 supplies `90×2/3=60`, leaving 30. `150+60+30=240`; `(3/8)×(1/3)=1/8=12.5%`. The local L2 hit/miss percentages are approximately 66.67%/33.33%; use exact fractions in multiplication.

M3: every original demand was supplied at L1. `128+0+0=128`; the global fractions have denominator 128 but the local L2 fractions have denominator 0. Count-based reasoning suffices; the conditional product involving undefined L2 fraction is not valid.

Conceptual demonstration: a hardware-dependent caveat can be a shared L2 receiving another core's requests, a unified L2 receiving instruction misses, or prefetch traffic. Any such example needs the explanation that the count N2 may no longer be M1 for the selected L1D demand population. Architecture-specific sharing and policies vary. A simple L1 hit does not need an L2 lookup for that demand in Serial-2; the miss/L2-hit case needs one each. Do not confuse a lower-level request with a second original CPU demand.

### 16.2 Evidence and scoring

Use the inherited 0/1/2 mastery scale: 0 = absent, incorrect or unable to demonstrate; 1 = partial or assisted performance; 2 = independently correct, explained and supported by reproducible evidence. Each of the three cases must independently reach 2, as must the zero-access and hardware-caveat explanation. Do not average scores to waive an error. Preserve the first attempt before consulting the key. If you needed the key, create new counts with the same constraints and retest without help. Record notes and correction history, and use the same scale for your conceptual and practical work. Do not prefill mastery.

| Competency | Required evidence | Score/status | Evidence location / retest |
|---|---|---|---|
| Hierarchy and hit/miss conditions | L1I/L1D, L2, optional L3, two demand paths and valid/tag explanation | Not assessed | — |
| Single-level accounting | Independent paper trace and rates, exact state transitions | Not assessed | — |
| M1 | Full correct nested counts and rates, independent check | Not assessed | — |
| M2 | Correct reverse calculation from exact fractions | Not assessed | — |
| M3 and zero access | Correct undefined local rates, defined global fractions, explanation | Not assessed | — |
| Hardware caveat | Specific reason a different real population violates Serial-2 | Not assessed | — |
| Evidence integrity | Predictions and actual paper execution separated, correction/retest if needed | Not assessed | — |

A fresh variant can be built by selecting a positive integer N0, selecting H1 between 0 and N0, then choosing H2 between 0 and N0−H1. Compute using exact fractions before rounding. Also construct a variant in which H1=N0. Save the new attempt before independently checking the results. If you do not yet have an independent example, leave the status pending rather than claiming success.

## 17. Summary and next-lesson handoff

A hit is local to the cache and population being checked. A miss at one level can be a hit at another. Level numbers and sharing arrangements are architecture-specific. Every lookup in the declared binary-outcome model counts once, so N=H+M. Local rates use the lookup count at that level; global contributions use the original demand count. In a serial hierarchy the misses at one level form the lookup population of the next. Local miss fractions multiply only when those populations match and the denominators are nonzero. Zero lookups give undefined local rates; missing information stays unknown. Always partition original requests by the terminal source or residual miss. Count results do not establish performance without timing and workload evidence.

Before proceeding, complete the lesson 07 independent example and ledger in `learning-notes.md`, complete the three fresh cases and conceptual demonstrations, and resolve errors with fresh tests. The next scheduled lesson is `08-cache-mapping-associativity-and-eviction-intuition.md`: calculate tag/index/offset fields, determine eligible sets and ways, compare equal-capacity direct, two-way and fully associative organizations, and independently trace LRU eviction. It is a planned destination; do not assume it exists until developed. Write policies and coherence follow in 09, and latency/bandwidth and AMAT in 10. No prerequisite to these later topics requires privileged hardware operations.
