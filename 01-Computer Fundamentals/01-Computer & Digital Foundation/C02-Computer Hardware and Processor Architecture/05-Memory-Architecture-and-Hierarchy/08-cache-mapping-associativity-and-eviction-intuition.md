# 08 — Cache Mapping, Associativity and Eviction Intuition

**Module:** `05-Memory-Architecture-and-Hierarchy/`  
**Category:** `C02-Computer Hardware and Processor Architecture/`  
**Version:** 1.0 — instructional baseline  
**Depth:** Core manual mapping, exact LRU state tracing and equal-capacity comparison; introductory replacement-policy and miss-classification trade-offs.

Read the [module README](README.md), use the [learning-notes workbook](learning-notes.md), and revise [lesson 01 — addresses](01-memory-addresses-address-space-and-addressability.md), [lesson 06 — cache lines and locality](06-cache-lines-and-spatial-temporal-locality.md) and [lesson 07 — hit/miss accounting](07-l1-l2-l3-cache-and-cache-hits-misses.md). This lesson uses synthetic addresses only. No programming, arbitrary memory access, privileged utilities, hardware modification, or real-processor benchmarking is required.

## 1. Introduction — where can a block live?

Imagine a small shelf with four spaces and a large collection of books. If you can put any book anywhere, you must search more locations to find it. If each book has exactly one assigned space, finding it is easy, but two frequently used books assigned to the same space can continually displace one another even when the other spaces are empty. Grouping the four spaces into two pairs provides a middle ground: each book belongs to a pair but may use either space in that pair.

A cache is a hardware-managed collection of memory blocks. Lesson 06 established that the requested address identifies a byte within a block. Lesson 07 established that a cache hit requires a valid resident block matching the request. We now need the missing mechanism: how the address determines the candidate locations and how the cache selects an existing line to remove when necessary. This is the design problem of placement and replacement.

An engineer who can reason about these rules can distinguish a genuinely oversized working set from a poor placement pattern. This distinction matters when reviewing data layout, repeated array access, model-weight streaming and system performance. A high-level cache miss count alone does not reveal its cause. The simple model used here gives you a controlled way to derive a cause from the complete access history.

## 2. Learning objectives and scope

By the end, independently:

- Define placement, associativity, set, way, tag, offset, validity, replacement, eviction and LRU.
- Derive the number of lines and sets at fixed data capacity; calculate bit widths and reconstruct addresses.
- Explain direct-mapped (D), two-way set-associative (A) and fully associative (F) placement using the same data capacity.
- Trace reads from a cold initial state, including valid checks, hits, misses, fills, valid victims and recency updates on hits.
- Contrast exact LRU with FIFO, and distinguish compulsory, conflict and capacity misses under the declared reference convention.
- Correctly decode six fresh addresses, reconstruct two addresses and independently match every state in an eight-access D and A trace.
- Compare designs without changing capacity or workload and explain at least one hardware trade-off.

| Depth | Content |
|---|---|
| Core | Model M; address fields; placement, LRU, read traces and equal-capacity comparison; miss causes. |
| Introductory | FIFO, approximate LRU, hardware comparator cost, reference-relative 3C classification. |
| Deferred | Write allocation, dirty lines and coherence (09); AMAT (10); virtual/physical cache indexing, real performance counters, prefetch and hardware timing (later modules). |

## 3. Prerequisite diagnostic

Cover the answer column before attempting. If any question is unclear, revisit the corresponding lesson and answer a fresh variation.

| Prompt | Expected reasoning |
|---|---|
| How many possible unsigned 9-bit addresses? | 512, from 0 through 511. |
| Divide 45 by 4, with quotient and remainder. | 11 remainder 1. |
| Convert decimal 45 to hexadecimal and 9-bit binary. | `0x2D`, `000101101`. |
| Which addresses belong to 4 B block 2? | 8 through 11 inclusive. |
| Does an invalid line containing old tag bits establish a hit? | No. Validity must be established as well as tag match. |
| A read sequence gives three hits and five misses. Find hit rate. | 3/8 = 37.5%. |

Recall `floor(x)` rounds down; `mod` returns the nonnegative remainder here; `log2(8)=3` because 2³=8. All addresses in traces are decimal unless explicitly prefixed with `0x`. A number like `16` in a trace is a byte address, not block 16 or hexadecimal 0x16.

## 4. Terminology and internal organization

| Term | Meaning in this lesson |
|---|---|
| Memory block | Fixed aligned interval of backing-memory bytes, identified by block number. |
| Cache line / entry | A slot holding one block's data and associated metadata when valid. |
| Data capacity C | Number of data bytes the cache can hold, excluding metadata. |
| Set | Group of eligible cache entries selected by address mapping. |
| Way | One candidate entry within a set. |
| Associativity W | Number of ways in each set. |
| Set index i | Identifier of the set to search. |
| Tag t | Identifies the block within its selected set. |
| Offset o | Identifies the desired byte inside a block. |
| Valid bit | Indicates whether an entry holds usable data in this model. |
| Placement | Rule determining where a block is eligible to reside. |
| Replacement | Rule choosing a resident victim when an eligible set is full. |
| Eviction | Removal of an existing valid resident; filling an invalid entry is not eviction. |
| Recency | Relative time of most recent access; MRU = most recent, LRU = least recent. |

Data and metadata have different functions. A cache may use SRAM arrays for data and tag storage; metadata includes validity and state used for policy decisions. Comparators check tags, selection logic selects the matching data and offset, and control logic coordinates fills and replacement. Real architectures can pipeline or overlap operations. The teaching model counts only data bytes in C; it does not claim that tag bits, control logic or replacement state occupy zero hardware area.

A block is not tied permanently to a cache line. A line can hold different blocks over time, but at any instant it represents at most one valid block in M. Two byte addresses within one block have the same set and tag, and differ only in offset. Equal data contents in different blocks do not establish a hit.

## 5. Canonical teaching model M

Use this contract for every trace unless a variant is explicitly named. It is a mathematical, single-level data-only cache, not an actual CPU.

| Parameter | Value or assumption |
|---|---|
| Address width | 9-bit unsigned byte address, 0–511 |
| Backing memory | 512 B, all addresses valid in this model |
| Data capacity C | 16 B, excluding metadata |
| Line size L | 4 B |
| Number of data lines | C/L = 4 |
| Request | One single-byte read, any byte address in range |
| Initial state | Cold: all valid bits 0 |
| Fill | Read miss fetches the full 4 B block into an eligible entry |
| Replacement | Exact deterministic least recently used (LRU) within selected set |
| Invalid entries | Prefer invalid slot; no valid eviction when one is available |
| Recency | Every hit and fill marks its block MRU within that set |
| Excluded | Writes, dirty state, coherence, prefetch, other requesters, timings and actual byte values |

There is no alignment restriction for a one-byte request here. A wider real load may cross a line or be subject to other constraints; do not apply one-byte trace results to it without changing the model. All data values are irrelevant to predicting read hits. Use whole block numbers to record residents. For physical way labels, choose the lowest-numbered invalid way if desired; the logical state and victim are what matter. Recency lists are always MRU → LRU, left to right.

| Model | Ways W | Sets S | Offset bits | Index bits | Tag bits | Data capacity |
|---|---:|---:|---:|---:|---:|---:|
| D (direct mapped) | 1 | 4 | 2 | 2 | 5 | 16 B |
| A (two-way) | 2 | 2 | 2 | 1 | 6 | 16 B |
| F (fully associative) | 4 | 1 | 2 | 0 | 7 | 16 B |

All three have four data lines. D provides four sets with one way each; A provides two sets with two ways each; F provides a single set with four ways. Associativity is not capacity. A change from D to A changes the set mapping even though the data capacity remains 16 B.

```text
D: four sets, one way each       A: two sets, two ways each
        way 0                      way 0     way 1
set 0   [4 B]              set 0   [4 B]     [4 B]
set 1   [4 B]              set 1   [4 B]     [4 B]
set 2   [4 B]
set 3   [4 B]              F: one set, four ways
                           set 0   [4 B] [4 B] [4 B] [4 B]
```

Each slot includes metadata in addition to the indicated payload. This is an organization diagram, not a chip floor plan. In D a full eligible set has one possible victim. In A the selected set allows two candidates. In F any of the four entries may hold the block. The rule that every set has an equal power-of-two number of ways is specific to this model, not a constraint on all real caches.

## 6. Mathematical foundations — decode the address

### 6.1 Derive the set count

Let C be cache data capacity in bytes, L the line size in bytes, W the number of ways per set, S the number of sets. Each set contains W lines, each line contains L data bytes. Thus `C=S×W×L`; rearrange to obtain:

$$S=\frac{C}{L\times W}$$

For A, `S=16/(4×2)=2`. The total line count is `16/4=4`; two sets times two ways is four lines. Always check that S is a positive integer. For bit slicing here, L and S are powers of two; do not round logarithms to force a configuration that does not satisfy those assumptions.

### 6.2 Derive block, offset, index and tag

For address a, split a into the number of complete L-byte blocks before it and the remaining bytes. Divide the block number again by S: the remainder determines which set it belongs to and the quotient identifies the block among those mapped to that set.

| Symbol | Formula | Meaning |
|---|---|---|
| b | `floor(a/L)` | Block number |
| o | `a mod L` | Offset in bytes, 0 through L−1 |
| i | `b mod S` | Set index, 0 through S−1 |
| t | `floor(b/S)` | Tag |
| a | `(t×S+i)×L+o` | Reconstructed byte address |
| Block range | `b×L` through `b×L+L−1` | Inclusive byte addresses |

These are two applications of integer division with remainder: `a=bL+o`, `b=tS+i`. Substitution yields the reconstruction formula. The quotient and remainder uniquely identify the original integer when the divisor is positive and the remainder is in range. A tag alone may identify several blocks across different sets. In A, tag 5 means block 10 in set 0 or block 11 in set 1. In F, there is just one set, so the tag equals the block number.

For an n-bit address with power-of-two L and S:

- Offset bits = `log2(L)`; index bits = `log2(S)`; tag bits = `n−log2(L)−log2(S)`.
- Model M uses n=9, L=4; all configurations therefore have two offset bits. D uses two index bits; A uses one; F uses zero. With zero index bits, the set is 0 by definition; do not write an extra zero bit into the address.
- Valid tag ranges are 0–31 in D, 0–63 in A and 0–127 in F. The maximum block is 127 (addresses 508–511).

```text
D, 9-bit address: [ tag 8:4 ][ index 3:2 ][ offset 1:0 ]
A, 9-bit address: [ tag 8:3 ][ index 2   ][ offset 1:0 ]
F, 9-bit address: [ tag 8:2 ][ offset 1:0 ]

Two-way cache (A), each box = 4 data bytes plus metadata
                 way 0                 way 1
 set 0      [valid/tag/data]      [valid/tag/data]
 set 1      [valid/tag/data]      [valid/tag/data]
                ^ select set, compare tags of valid ways
```

The bit labels count from bit 0 at the least significant position. The arrows in the second diagram indicate the lookup concept; only the selected set is examined. In a fully associative cache, all four ways are eligible in this model.

## 7. Worked mapping example — address 0x2D

`0x2D = 2×16+13 = 45`. Pad binary to nine bits: `000101101`. Divide 45 by 4: quotient 11, remainder 1. Thus b=11, o=1, line range 44–47 decimal (`0x2C–0x2F`).

| Configuration | Division of block 11 | Set i | Tag t | Nine-bit field split |
|---|---|---:|---:|---|
| D | 11 = 2×4+3 | 3 | 2 | `00010 / 11 / 01` (see diagram below) |
| A | 11 = 5×2+1 | 1 | 5 | `000101 / 1 / 01` (see diagram below) |
| F | 11 = 11×1+0 | 0 | 11 | `0001011 / 01` (no index field) |

```text
D: 00010 | 11 | 01
A: 000101 | 1 | 01
F: 0001011 | 01
```

Independent reconstruction: D `(2×4+3)×4+1=45`; A `(5×2+1)×4+1=45`; F `(11×1+0)×4+1=45`. Both field slicing and division give the same result. The mapping tells us where to look, not whether address 45 hits. With a cold cache, all three miss on the first access.

### 7.1 Original roadmap boundary practice, worked reference

Attempt addresses 0, 3, 4, 15, 16, 511 in D before reading the following table. The A/F columns extend the same cases for comparison.


| Decimal a | Hex | 9-bit binary | b | o | D set | D tag | A set | A tag | F set | F tag |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 0 | `0x000` | `000000000` | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 3 | `0x003` | `000000011` | 0 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| 4 | `0x004` | `000000100` | 1 | 0 | 1 | 0 | 1 | 0 | 0 | 1 |
| 15 | `0x00F` | `000001111` | 3 | 3 | 3 | 0 | 1 | 1 | 0 | 3 |
| 16 | `0x010` | `000010000` | 4 | 0 | 0 | 1 | 0 | 2 | 0 | 4 |
| 511 | `0x1FF` | `111111111` | 127 | 3 | 3 | 31 | 1 | 63 | 0 | 127 |


For 511, `511=127×4+3` and `127=31×4+3`; D reconstruction gives `(31×4+3)×4+3=511`. It is the final valid byte; 512 is the exclusive boundary and must be rejected before mapping. Addresses 0 and 3 share block 0 even though their offsets differ. Address 4 starts block 1. Address 16 starts block 4 and competes with block 0 in D. This is why knowing the block identity is essential.

## 8. Lookup, placement and replacement — step by step

```text
Read address a
     |
     v
Compute block, offset, set index and tag
     |
     v
Select set i; compare tag of each valid eligible way
     |
     +--- valid matching way ----> HIT: choose requested byte; mark MRU
     |
     +--- no matching valid way -> MISS
                                    |
                              eligible invalid entry?
                                /             \
                             yes               no
                              |                 |
                        fill free entry     evict LRU resident
                              |                 |
                              +------ fill -----+
                                         |
                                mark new block MRU
                                         |
                               return requested byte
```

Follow these rules in the given order: validate the address, calculate b/o/i/t, inspect all valid ways in set i, and choose the outcome. On a hit, there is no line fill or eviction in M, but recency changes. On a miss, transfer one line from backing memory. If the set has an invalid entry, occupy it without removing a valid resident. Otherwise remove the LRU resident within that set only. An empty way elsewhere in the cache cannot be used when the mapping forbids it. There is no writeback because M contains only clean read data. Record the new block at the front of the selected set's MRU→LRU list; other sets are unchanged.

Example validity check: a row contains tag bits `00000` but its valid bit is 0. Request 0 has a matching tag in D set 0, yet it is a miss because the row is invalid. After the fill, a subsequent request 3 uses the same resident block and is a hit. A set number is not a way number; a way is chosen by matching tag or replacement, not by another group of address bits.

Exact LRU is one policy, not a universal hardware rule. FIFO selects the entry that was inserted earliest; a hit does not change FIFO insertion order. Approximate LRU and other policies can reduce bookkeeping, at the cost of different victim choices. This lesson uses exact LRU so the manual state trace is reproducible.

## 9. Original equal-capacity conflict example — 0,16,0,16

Each row represents a one-byte read. The cache is reset separately for D, A and F. Block numbers are 0,4,0,4; both blocks map to set 0 in D and A. With D, only one of them can remain resident at any time. With A, both fit in set 0. With F, both fit in the single set.

### 9.1 D trace


| Step | Address a | Block b | Offset o | Set i | Tag t | Selected set before | H/M | Victim block | All sets after |
|---:|---:|---:|---:|---:|---:|---|:---:|---|---|
| 1 | 0 | 0 | 0 | 0 | 0 | `[]` | M | None | `S0=[0]; S1=[]; S2=[]; S3=[]` |
| 2 | 16 | 4 | 0 | 0 | 1 | `[0]` | M | 0 | `S0=[4]; S1=[]; S2=[]; S3=[]` |
| 3 | 0 | 0 | 0 | 0 | 0 | `[4]` | M | 4 | `S0=[0]; S1=[]; S2=[]; S3=[]` |
| 4 | 16 | 4 | 0 | 0 | 1 | `[0]` | M | 0 | `S0=[4]; S1=[]; S2=[]; S3=[]` |

**Result:** `M M M M`; 0 hits, 4 misses, 3 valid evictions; hit rate 0%; 16 B of line fills.


### 9.2 A trace


| Step | Address a | Block b | Offset o | Set i | Tag t | Selected set before | H/M | Victim block | All sets after |
|---:|---:|---:|---:|---:|---:|---|:---:|---|---|
| 1 | 0 | 0 | 0 | 0 | 0 | `[]` | M | None | `S0=[0]; S1=[]` |
| 2 | 16 | 4 | 0 | 0 | 2 | `[0]` | M | None | `S0=[4,0]; S1=[]` |
| 3 | 0 | 0 | 0 | 0 | 0 | `[4,0]` | H | None | `S0=[0,4]; S1=[]` |
| 4 | 16 | 4 | 0 | 0 | 2 | `[0,4]` | H | None | `S0=[4,0]; S1=[]` |

**Result:** `M M H H`; 2 hits, 2 misses, 0 valid evictions; hit rate 50%; 8 B of line fills.


### 9.3 F trace


| Step | Address a | Block b | Offset o | Set i | Tag t | Selected set before | H/M | Victim block | All sets after |
|---:|---:|---:|---:|---:|---:|---|:---:|---|---|
| 1 | 0 | 0 | 0 | 0 | 0 | `[]` | M | None | `S0=[0]` |
| 2 | 16 | 4 | 0 | 0 | 4 | `[0]` | M | None | `S0=[4,0]` |
| 3 | 0 | 0 | 0 | 0 | 0 | `[4,0]` | H | None | `S0=[0,4]` |
| 4 | 16 | 4 | 0 | 0 | 4 | `[0,4]` | H | None | `S0=[4,0]` |

**Result:** `M M H H`; 2 hits, 2 misses, 0 valid evictions; hit rate 50%; 8 B of line fills.


### 9.4 Compare results


| Model | H/M sequence | H | M | Evictions | Hit rate | Fill payload |
|---|---|---:|---:|---:|---:|---:|
| D | `M M M M` | 0 | 4 | 3 | 0% | 16 B |
| A | `M M H H` | 2 | 2 | 0 | 50% | 8 B |
| F | `M M H H` | 2 | 2 | 0 | 50% | 8 B |


The difference in miss count is caused by placement, not more data capacity. D evicts a valid resident three times even though sets 1, 2 and 3 remain unused. A never evicts on this trace. F also never evicts. The two first references miss in every organization; later D misses would have hit in F. More ways can help a frequently reused working set when blocks compete for one set, but this is not a general promise of faster execution. Counts omit actual memory timing, parallelism and traffic from other cores.

## 10. Exact LRU, FIFO and eviction intuition

### 10.1 Original A trace — 0,8,0,16,8

The five requests identify blocks 0,2,0,4,2. Since all are even, all map to set 0 of A. Only two can be resident simultaneously. At step 3 the read of block 0 is a hit and changes recency; this is essential for the next victim decision.


| Step | Address a | Block b | Offset o | Set i | Tag t | Selected set before | H/M | Victim block | All sets after |
|---:|---:|---:|---:|---:|---:|---|:---:|---|---|
| 1 | 0 | 0 | 0 | 0 | 0 | `[]` | M | None | `S0=[0]; S1=[]` |
| 2 | 8 | 2 | 0 | 0 | 1 | `[0]` | M | None | `S0=[2,0]; S1=[]` |
| 3 | 0 | 0 | 0 | 0 | 0 | `[2,0]` | H | None | `S0=[0,2]; S1=[]` |
| 4 | 16 | 4 | 0 | 0 | 2 | `[0,2]` | M | 2 | `S0=[4,0]; S1=[]` |
| 5 | 8 | 2 | 0 | 0 | 1 | `[4,0]` | M | 0 | `S0=[2,4]; S1=[]` |

**Result:** `M M H M M`; 1 hit, 4 misses, 2 valid evictions; hit rate 20%; 16 B of line fills.


At step 4, the older block 2 is evicted, not block 0. At step 5, block 2 returns, so the least-recent block 0 is evicted. Set 1 is empty throughout. A replacement rule applies within the eligible set, not to every line in the cache. Notice how the hit at step 3 prevents block 0 from being selected at step 4.

### 10.2 Same access sequence under FIFO — a declared policy variant

Reset the cache to cold and use A with FIFO instead of LRU. The order below is newest insertion → oldest insertion, not MRU → LRU. On a hit, do not move a resident block. Everything else stays identical.


| Step | Address a | Block b | Offset o | Set i | Tag t | Selected set before | H/M | Victim block | All sets after |
|---:|---:|---:|---:|---:|---:|---|:---:|---|---|
| 1 | 0 | 0 | 0 | 0 | 0 | `[]` | M | None | `S0=[0]; S1=[]` |
| 2 | 8 | 2 | 0 | 0 | 1 | `[0]` | M | None | `S0=[2,0]; S1=[]` |
| 3 | 0 | 0 | 0 | 0 | 0 | `[2,0]` | H | None | `S0=[2,0]; S1=[]` |
| 4 | 16 | 4 | 0 | 0 | 2 | `[2,0]` | M | 0 | `S0=[4,2]; S1=[]` |
| 5 | 8 | 2 | 0 | 0 | 1 | `[4,2]` | H | None | `S0=[4,2]; S1=[]` |

**Result:** `M M H M H`; 2 hits, 3 misses, 1 valid eviction; hit rate 40%; 12 B of line fills.


FIFO evicts block 0 at step 4; block 2 therefore hits at step 5. This is not a contradiction. LRU uses access history as a heuristic to predict future reuse; FIFO uses insertion history. Neither rule has access to future requests. A trace can favor either policy, and no claim about universal superiority follows from these five reads. In D, replacement has only one possible resident victim, so changing FIFO/LRU cannot alter victim choice.

## 11. Compulsory, conflict and capacity misses (three Cs)

Use the roadmap's convention: classify each miss in a cold read run by tracking both a seen-block set and an independent fully associative LRU reference F of equal data capacity and line size. Both consume the entire original sequence, including target hits. Start both cold. Decide the target classification using the **pre-access** history and the reference's H/M on that same request; then update history and advance. The reference is a mathematical diagnostic tool, not a second hardware cache level.

1. If the target hits, label Hit; it is not a miss to classify.
2. If the target misses and the block has not been referenced earlier in this run, label Compulsory (cold).
3. Otherwise, if F hits, label Conflict under this convention.
4. Otherwise, if F misses, label Capacity under this convention.

A first reference is compulsory even if the fill evicts another valid block. An eviction is a state transition, whereas a miss class describes the current lookup. A later miss can be caused by an earlier eviction. A capacity miss does not mean the computer ran out of installed RAM. It means the reference cache cannot retain the required reuse under the prescribed LRU convention. Different replacement assumptions can change the classification; this is not an optimal-replacement proof. Coherence, prefetch, nonallocating reads and other implementation-specific causes are excluded here.

### 11.1 Conflict classification on the original D trace


| Step | Address | Block | Target H/M | F H/M | Target classification |
|---:|---:|---:|:---:|:---:|---|
| 1 | 0 | 0 | M | M | Compulsory |
| 2 | 16 | 4 | M | M | Compulsory |
| 3 | 0 | 0 | M | H | Conflict |
| 4 | 16 | 4 | M | H | Conflict |


Two compulsory and two conflict misses. There are no capacity misses because the equal-size F reference retains both blocks. Do not simply subtract total F misses from total target misses as a general per-event classifier: the target may hit on an access where F misses, depending on mapping and replacement behavior.

### 11.2 Capacity example — five blocks in a four-line cache

Use the synthetic decimal read sequence `0,4,8,12,16,0`, with F (four ways, one set). The first five references identify blocks 0,1,2,3,4. All are compulsory. At step 5 there are four valid residents; block 0 is the LRU victim. The final read of block 0 is a non-first reference that misses in F; label it capacity under the convention. Work the ledger and verify the set never contains more than four blocks.


| Step | Address a | Block b | Offset o | Set i | Tag t | Selected set before | H/M | Victim block | All sets after |
|---:|---:|---:|---:|---:|---:|---|:---:|---|---|
| 1 | 0 | 0 | 0 | 0 | 0 | `[]` | M | None | `S0=[0]` |
| 2 | 4 | 1 | 0 | 0 | 1 | `[0]` | M | None | `S0=[1,0]` |
| 3 | 8 | 2 | 0 | 0 | 2 | `[1,0]` | M | None | `S0=[2,1,0]` |
| 4 | 12 | 3 | 0 | 0 | 3 | `[2,1,0]` | M | None | `S0=[3,2,1,0]` |
| 5 | 16 | 4 | 0 | 0 | 4 | `[3,2,1,0]` | M | 0 | `S0=[4,3,2,1]` |
| 6 | 0 | 0 | 0 | 0 | 0 | `[4,3,2,1]` | M | 1 | `S0=[0,4,3,2]` |

**Result:** `M M M M M M`; 0 hits, 6 misses, 2 valid evictions; hit rate 0%; 24 B of line fills.


| Step | Address | Block | Target H/M | F H/M | Target classification |
|---:|---:|---:|:---:|:---:|---|
| 1 | 0 | 0 | M | M | Compulsory |
| 2 | 4 | 1 | M | M | Compulsory |
| 3 | 8 | 2 | M | M | Compulsory |
| 4 | 12 | 3 | M | M | Compulsory |
| 5 | 16 | 4 | M | M | Compulsory |
| 6 | 0 | 0 | M | M | Capacity |


The six misses consist of five compulsory and one capacity miss. A larger cache might retain all five blocks, but actual performance also depends on latency and other traffic. Cache miss class is not a measurement of execution time.

## 12. Equal-capacity trade-offs and nonmonotonic behavior

### 12.1 More ways do not guarantee fewer misses

Consider a fresh decimal sequence `8,0,16,8`, blocks 2,0,4,2. D places block 2 in set 2 and blocks 0 and 4 in set 0, so block 2 survives. A merges the even blocks into set 0. Its two ways fill with blocks 2 and 0, and the arrival of block 4 evicts the older block 2. F holds all three. The cache capacity and line size are unchanged in every case.


| Model | H/M sequence | H | M | Evictions | Hit rate | Fill payload |
|---|---|---:|---:|---:|---:|---:|
| D | `M M M H` | 1 | 3 | 1 | 25% | 12 B |
| A | `M M M M` | 0 | 4 | 2 | 0% | 16 B |
| F | `M M M H` | 1 | 3 | 0 | 25% | 12 B |


D gives one hit; A gives zero; F gives one. This is a constructive counterexample to the statement that increasing associativity at fixed capacity always improves every access trace. In this particular example changing set count changes which blocks compete, and LRU operates on those groups. It does not imply direct mapping is generally preferable. Do not use this single trace as a representative benchmark.

### 12.2 Comparison and engineering design considerations

| Design | Benefit | Limitation |
|---|---|---|
| D | One candidate tag; simple selection and replacement. | Blocks sharing an index cannot coexist, even when other sets are empty. |
| A | Multiple eligible ways; can reduce selected placement conflicts. | More tag checks and recency state, smaller set count at fixed C. |
| F | Flexible placement, no set-index placement restriction. | More candidate comparisons and global replacement state; still finite capacity. |

A representative parallel tag-check design uses up to W eligible tag comparisons per lookup. More ways may increase area, control complexity, energy or hit latency; actual designs vary. At fixed capacity, wider tags in A/F also change tag storage. For M, ignoring all other metadata, D has four 5-bit tags plus four valid bits = 24 metadata bits; A has four 6-bit tags plus four valid bits = 28 bits; F has four 7-bit tags plus four valid bits = 32 bits. Data bits remain `16×8=128` in all cases. These are toy accounting totals, not physical SRAM area or total overhead; LRU bookkeeping, circuitry and implementation overhead are excluded. Real caches may use hashing, banking, approximate replacement, different address translation relationships and other designs. Actual processor specifications cannot be inferred from model M.

The following controlled comparison is a reusable engineering method: hold the trace, line size, data capacity, initial state, request type and excluded traffic constant; change only the intended design parameter; record counts and states, then explain differences. If changing line size or capacity, call it a different experiment. Hit rate may improve without runtime improving proportionally. Lesson 10 owns latency and bandwidth calculations.

## 13. Guided practical activity — paper-card execution

**Purpose:** Reproduce a bounded operational cache simulation independently of the worked prediction. Paper cards and a pencil are sufficient. The browser route is optional; this lesson does not require a real processor or a particular browser.

**Materials:** four blank cards, two paper set labels for A (four labels for D, one for F), a paper ledger or local notes, and a calculator if needed. Use the supplied addresses only. Do not allocate memory on a real system or attempt to read physical addresses. Keep each run to eight or fewer requests for this activity. If an approved educational browser is unavailable, use paper; do not circumvent restrictions or elevate permissions.

**Input:** fresh guided trace `1,5,17,2,9,18,4,1` (decimal). Make a prediction for D and A without reading the answer tables. The block sequence is not supplied here; calculate it. Preserve a separate prediction sheet. Draw four slots according to the model, leaving every slot invalid.

Execution procedure:

1. Write the fixture ID `L08-Guided`, date, model, initial state and evidence type (paper-card operational simulation). Record 9-bit addressing, 4 B line, 16 B data capacity and exact LRU.
2. For each request, independently calculate b/o/i/t, then select the relevant set. Compare the block number against every card in that set. On hit, move the card to the MRU position. On miss with space, insert a new card; on full-set miss, remove the rightmost LRU card first and record its block number as victim.
3. Write the set before, H/M, victim or None, and every set after each operation. A card represents a block, not a single requested byte. Leave other sets untouched. Reset before switching to A.
4. Verify using the tag/index reconstruction and a second ledger with last-access step numbers. On each miss with full eligible set, select the resident with the lowest last-access step. Do not copy your predicted decisions into this ledger; recompute them. Compare full states row by row.
5. Calculate H+M=N, hit rate H/N, miss rate M/N, fill volume 4M bytes, and eviction count. Mark these as predicted or operational paper results depending on origin. Record the first mismatch, its cause, correction, and fresh retest. If none occurs, record that outcome honestly; do not manufacture a discrepancy.

| Step | a | b | o | i | t | Selected set before | H/M | Victim | All sets after |
|---:|---|---|---|---|---|---|---|---|---|
| 1 | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ |
| 2 | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ |
| 3 | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ |
| 4 | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ |
| 5 | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ |
| 6 | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ |
| 7 | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ |
| 8 | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ |

### Optional browser verification

Use the precise byte-addressed 512 B educational simulator identified as R17 in the module guide, not a word-addressed tool with similar branding. Check that it exposes 4 B block size, four sets/one block per set for D and two sets/two blocks per set for A; confirm the address unit and exact LRU behavior first. If these assumptions cannot be established, do not label its results as model M. On an approved browser, enter one `ld` instruction per supplied decimal byte address (for example `ld 1`); use the tool's documented Verify and Step controls and a reset between runs. Check empty initial state and counters before starting. No installation, login, real memory inspection, loops or code execution on hardware is required. A simulator's output is an observation only if you actually ran it; note tool/configuration/date and record unavailable fields explicitly. The paper route remains sufficient for this lesson. The browser route is not a latency or bandwidth benchmark.

### Guided reference — open only after prediction and execution


### D expected ledger
| Step | Address a | Block b | Offset o | Set i | Tag t | Selected set before | H/M | Victim block | All sets after |
|---:|---:|---:|---:|---:|---:|---|:---:|---|---|
| 1 | 1 | 0 | 1 | 0 | 0 | `[]` | M | None | `S0=[0]; S1=[]; S2=[]; S3=[]` |
| 2 | 5 | 1 | 1 | 1 | 0 | `[]` | M | None | `S0=[0]; S1=[1]; S2=[]; S3=[]` |
| 3 | 17 | 4 | 1 | 0 | 1 | `[0]` | M | 0 | `S0=[4]; S1=[1]; S2=[]; S3=[]` |
| 4 | 2 | 0 | 2 | 0 | 0 | `[4]` | M | 4 | `S0=[0]; S1=[1]; S2=[]; S3=[]` |
| 5 | 9 | 2 | 1 | 2 | 0 | `[]` | M | None | `S0=[0]; S1=[1]; S2=[2]; S3=[]` |
| 6 | 18 | 4 | 2 | 0 | 1 | `[0]` | M | 0 | `S0=[4]; S1=[1]; S2=[2]; S3=[]` |
| 7 | 4 | 1 | 0 | 1 | 0 | `[1]` | H | None | `S0=[4]; S1=[1]; S2=[2]; S3=[]` |
| 8 | 1 | 0 | 1 | 0 | 0 | `[4]` | M | 4 | `S0=[0]; S1=[1]; S2=[2]; S3=[]` |

**Result:** `M M M M M M H M`; 1 hit, 7 misses, 4 valid evictions; hit rate 12.5%; 28 B of line fills.


### A expected ledger
| Step | Address a | Block b | Offset o | Set i | Tag t | Selected set before | H/M | Victim block | All sets after |
|---:|---:|---:|---:|---:|---:|---|:---:|---|---|
| 1 | 1 | 0 | 1 | 0 | 0 | `[]` | M | None | `S0=[0]; S1=[]` |
| 2 | 5 | 1 | 1 | 1 | 0 | `[]` | M | None | `S0=[0]; S1=[1]` |
| 3 | 17 | 4 | 1 | 0 | 2 | `[0]` | M | None | `S0=[4,0]; S1=[1]` |
| 4 | 2 | 0 | 2 | 0 | 0 | `[4,0]` | H | None | `S0=[0,4]; S1=[1]` |
| 5 | 9 | 2 | 1 | 0 | 1 | `[0,4]` | M | 4 | `S0=[2,0]; S1=[1]` |
| 6 | 18 | 4 | 2 | 0 | 2 | `[2,0]` | M | 0 | `S0=[4,2]; S1=[1]` |
| 7 | 4 | 1 | 0 | 1 | 0 | `[1]` | H | None | `S0=[4,2]; S1=[1]` |
| 8 | 1 | 0 | 1 | 0 | 0 | `[4,2]` | M | 2 | `S0=[0,4]; S1=[1]` |

**Result:** `M M M H M M H M`; 2 hits, 6 misses, 3 valid evictions; hit rate 25%; 24 B of line fills.


The answer tables are derived expected results, not actual learner observations. A correct summary with an incorrect intermediate recency order is not a successful trace. Record your original prediction and separately executed evidence, then compare both to the reference. Use `learning-notes.md` lesson 08 and the read ledger; preserve all discrepancies and corrections.

## 14. Engineering applications and downstream relevance

A software engineer working with arrays may notice that strided accesses repeatedly compete for a small set of cache entries. Changing data layout can change line reuse and placement, but only a controlled experiment can show a real benefit. Data engineering pipelines often process large batches: contiguous traversal can exploit line fills, while an oversized working set can still exceed cache capacity. Backend services may reuse frequently accessed metadata; such reuse is a software behavior, not a guarantee of hardware-cache residency. CPU cache mapping is distinct from application key-value cache policies.

In machine learning, a tensor can contain adjacent FP32 values, four bytes each, but actual layouts depend on tensor strides, dtype and framework. Under a hypothetical 64 B line, a fully contained aligned contiguous region could hold 16 raw FP32 values (`64/4`). This does not establish that all kernels read entire lines, that a particular tensor is contiguous, or that GPU cache organization matches a CPU. A bandwidth-bound operation may benefit from reduced data movement; detailed profiling and GPU memory architecture are later topics. MLOps and infrastructure engineers should preserve hardware model, configuration, workload and measurement method when comparing performance. A synthetic trace is a reference exercise, not a benchmark suitable for a capacity purchase or cloud instance decision.

A useful reasoning workflow: establish workload and memory model → calculate block identities → identify potential reuse → simulate placement and replacement → separate cold, conflict and capacity effects → propose a controlled change → measure later with approved methods. Do not optimize based on hit rate alone or assume larger cache always improves performance.

## 15. Common mistakes and systematic troubleshooting

| Mistake | Correction and verification |
|---|---|
| Divide by W when finding set index. | Divide the block number by S. Check S=C/(LW). |
| Use byte address directly for set index. | First calculate b=floor(a/L); use b mod S. |
| Treat tag as globally unique in D/A. | Compare only within the selected set; reconstruct b=tS+i. |
| Treat tag match in invalid entry as hit. | Require valid state too. |
| Treat adjacent addresses as different cache lines. | Compute block identities; compare offsets separately. |
| Change capacity when increasing ways. | Keep S×W×L=16 B; adjust S. |
| Use a free slot in another set. | Only the mapped set is eligible. |
| Record a fill into an invalid entry as an eviction. | Victim exists only if a valid resident is removed. |
| Forget to move a hit to MRU. | Check last-access step, not first-insertion step. |
| Evict the MRU rather than the LRU. | Keep the ordering convention explicit; remove the rightmost card. |
| Classify every eviction as a conflict miss. | Classify the current target miss via history and independent F reference. |
| Multiply miss count by requested width instead of line size. | Fill payload is 4M B in M; requested payload is N B. |
| Count no accesses as 0% hit rate. | N=0 makes H/N undefined. |
| Treat simulation as actual hardware measurement. | Record the evidence class; no physical performance conclusions. |

When two ledgers disagree, find the first divergent row, not the final count. Recheck radix and bounds; reconstruct the address; check mapped set and tag; confirm previous validity and residents; compare recency before the transition; recompute victim and state; reset and replay. A different physical way label can be acceptable if valid membership, victim and recency are identical. Different logical membership cannot be excused as a way-label difference. Correct a mistaken rule and solve a genuinely fresh variant before assigning mastery 2.

## 16. Independent practice — attempt before the key

All questions use M unless stated otherwise. Record units and show intermediate reasoning. No marks are preassigned; these are lesson exercises, not the module's 39-question formative bank.

1. Explain placement, associativity, replacement and eviction in your own words.
2. Explain how 16 B of data capacity yields four data lines and how many sets each of D, A and F has.
3. Explain why address 0 and address 3 have different offsets but identical block number, tag and set in any one organization.
4. Decode decimal 29 in D and A: b, o, i, t, line range and binary field split.
5. Decode address `0x12A` in F and reconstruct it. How many index bits are present?
6. In A, reconstruct an address from tag 21, set 1 and offset 2; provide decimal and hex.
7. A D entry in set 0 is invalid but tag bits equal the request. Is it a hit? What changes when the requested block is filled?
8. Trace `3,4,5,19,0` in D from cold. State all sets after every read, victims, H/M and fill bytes.
9. Trace `4,12,4,20,12` in A from cold. Which block is evicted after the fourth request?
10. Repeat question 9 under FIFO; explain the difference.
11. Compare D/A/F on `0,16,32,0,16,32`; calculate hits, misses, evictions and fill volume.
12. For D on `0,16,0,16`, classify each miss using F as reference.
13. For F on `0,4,8,12,16,0`, explain the final miss and why it is not a conflict miss.
14. Use `8,0,16,8` to refute the universal claim that increasing ways at fixed capacity always reduces misses.
15. A 16 B cache with 4 B lines is configured with four sets and two ways. Explain the inconsistency and how to correct it without changing capacity or line size.
16. If a model uses 32 B data capacity, 8 B lines and two ways with 9-bit addresses, calculate sets and all bit lengths. This is a separate hypothetical variant, not M.
17. Calculate raw data bits and tag-plus-valid bits for M/A; explain why the sum is not full hardware area.
18. A programmer claims a measured fourfold speedup because the paper model produced four times fewer misses. Identify the invalid inference and what additional evidence is required.

## 17. Worked answers and independent verification

1. Placement restricts eligible cache locations; associativity counts candidate ways per set; replacement selects a valid victim when the eligible set is full; eviction is removing that valid resident. Filling a vacant entry is not eviction.
2. `16/4=4` lines. D `4/1=4` sets; A `4/2=2`; F `4/4=1`. Each gives `S×W×4=16 B`.
3. `0=0×4+0`; `3=0×4+3`. Both belong to block 0, hence index 0 and tag 0 in D, A and F. Offset selects a byte, not a candidate set.
4. `29=7×4+1`; b=7, o=1, range 28–31. D: `7=1×4+3`, t=1, i=3, split `00001 / 11 / 01`. A: `7=3×2+1`, t=3, i=1, split `000011 / 1 / 01`. Reconstruct `(1×4+3)×4+1=29` and `(3×2+1)×4+1=29`.
5. `0x12A=298=74×4+2`. F: t=74, i=0 (zero index bits), o=2. Nine-bit binary `100101010`, split `1001010 / 10`. Reconstruction `(74×1+0)×4+2=298`, range 296–299.
6. `(21×2+1)×4+2=43×4+2=174=0xAE`. Independent division: 174/4 gives 43 remainder 2; 43/2 gives 21 remainder 1.
7. Miss: valid bit 0 means old tag bits do not represent a resident. Fill the block, set its tag and valid bit, make it MRU. No valid victim exists; a subsequent same-block read can hit.

### Question 8 — D


| Step | Address a | Block b | Offset o | Set i | Tag t | Selected set before | H/M | Victim block | All sets after |
|---:|---:|---:|---:|---:|---:|---|:---:|---|---|
| 1 | 3 | 0 | 3 | 0 | 0 | `[]` | M | None | `S0=[0]; S1=[]; S2=[]; S3=[]` |
| 2 | 4 | 1 | 0 | 1 | 0 | `[]` | M | None | `S0=[0]; S1=[1]; S2=[]; S3=[]` |
| 3 | 5 | 1 | 1 | 1 | 0 | `[1]` | H | None | `S0=[0]; S1=[1]; S2=[]; S3=[]` |
| 4 | 19 | 4 | 3 | 0 | 1 | `[0]` | M | 0 | `S0=[4]; S1=[1]; S2=[]; S3=[]` |
| 5 | 0 | 0 | 0 | 0 | 0 | `[4]` | M | 4 | `S0=[0]; S1=[1]; S2=[]; S3=[]` |

**Result:** `M M H M M`; 1 hit, 4 misses, 2 valid evictions; hit rate 20%; 16 B of line fills.


### Question 9 — A (LRU)
| Step | Address a | Block b | Offset o | Set i | Tag t | Selected set before | H/M | Victim block | All sets after |
|---:|---:|---:|---:|---:|---:|---|:---:|---|---|
| 1 | 4 | 1 | 0 | 1 | 0 | `[]` | M | None | `S0=[]; S1=[1]` |
| 2 | 12 | 3 | 0 | 1 | 1 | `[1]` | M | None | `S0=[]; S1=[3,1]` |
| 3 | 4 | 1 | 0 | 1 | 0 | `[3,1]` | H | None | `S0=[]; S1=[1,3]` |
| 4 | 20 | 5 | 0 | 1 | 2 | `[1,3]` | M | 3 | `S0=[]; S1=[5,1]` |
| 5 | 12 | 3 | 0 | 1 | 1 | `[5,1]` | M | 1 | `S0=[]; S1=[3,5]` |

**Result:** `M M H M M`; 1 hit, 4 misses, 2 valid evictions; hit rate 20%; 16 B of line fills.


Block 3 is evicted at step 4. The hit at step 3 makes block 1 newer.

### Question 10 — A (FIFO; newest insertion first)
| Step | Address a | Block b | Offset o | Set i | Tag t | Selected set before | H/M | Victim block | All sets after |
|---:|---:|---:|---:|---:|---:|---|:---:|---|---|
| 1 | 4 | 1 | 0 | 1 | 0 | `[]` | M | None | `S0=[]; S1=[1]` |
| 2 | 12 | 3 | 0 | 1 | 1 | `[1]` | M | None | `S0=[]; S1=[3,1]` |
| 3 | 4 | 1 | 0 | 1 | 0 | `[3,1]` | H | None | `S0=[]; S1=[3,1]` |
| 4 | 20 | 5 | 0 | 1 | 2 | `[3,1]` | M | 1 | `S0=[]; S1=[5,3]` |
| 5 | 12 | 3 | 0 | 1 | 1 | `[5,3]` | H | None | `S0=[]; S1=[5,3]` |

**Result:** `M M H M H`; 2 hits, 3 misses, 1 valid eviction; hit rate 40%; 12 B of line fills.


FIFO evicts block 1 at step 4 because it was inserted first; block 3 remains for the final hit.

### Question 11 — equal-capacity comparison
| Model | H/M sequence | H | M | Evictions | Hit rate | Fill payload |
|---|---|---:|---:|---:|---:|---:|
| D | `M M M M M M` | 0 | 6 | 5 | 0% | 24 B |
| A | `M M M M M M` | 0 | 6 | 4 | 0% | 24 B |
| F | `M M M H H H` | 3 | 3 | 0 | 50% | 12 B |


All three blocks map to D set 0 and A set 0. A has only two ways, so this cycle of three blocks continually displaces the next required block. F can hold all three. Check every row independently if your summary differs.

12. D classifications: compulsory, compulsory, conflict, conflict. F trace M M H H. See Section 11 for the history test.
13. First five blocks fill/replace in the four-line F cache; the fifth evicts block 0. Final request is a repeat that misses in F, classified capacity under the equal-size LRU convention. F has no set restriction beyond its finite line count.
14. D: M M M H; A: M M M M; F: M M M H. D keeps block 2 in set 2, while A's three even blocks compete in set 0. The altered mapping, not capacity, causes the difference.
15. `4×2×4=32 B`, which contradicts 16 B. Keep two ways and change sets to two, or keep four sets and change ways to one. Both restore four lines and 16 B.
16. `S=32/(8×2)=2`; offset `log2(8)=3`, index `log2(2)=1`, tag `9−3−1=5`. Check `2×2×8=32 B` and `5+1+3=9` bits.
17. Data bits `16×8=128`. Four 6-bit tags plus four valid bits = `4×(6+1)=28` metadata bits, excluding recency and other state. Sum 156 represented bits, not physical area, power or total hardware storage.
18. Miss counts are predictions for a toy cache, not actual elapsed time. A real speedup claim needs a controlled workload, hardware configuration, measurement methodology and reproducible observations. Timing, parallelism, prefetch, other traffic and hierarchy policies may change the outcome.

## 18. Fresh mastery assessment — independent gate

Perform after guided work and independent practice. Do not read the assessor key until you have recorded a complete attempt. Use fresh equivalents if you have seen the key. No programming is required. The original roadmap requires six fresh address decodes, two reconstructions, and every state correct in an eight-access D and A trace; all are required rather than a compensatory average.

**Task M1 — six fresh address decodes.** For decimal addresses `6,19,58,129,254,510`, calculate b, o, inclusive line range, D/A/F set and tag, and 9-bit field splits in each configuration. Show two independent methods on at least two addresses (division/remainder and bit slicing). Explicitly reject a hypothetical address 512.

**Task M2 — two address reconstructions.** In D, tag 17, set 2, offset 3. In A, tag 37, set 1, offset 0. Reconstruct decimal and hex addresses and verify by reverse decoding.

**Task M3 — eight-access independent trace.** Use decimal one-byte reads `2,10,3,18,11,6,22,2`, first in D, then reset and repeat in A. Produce both full ledgers using the canonical MRU→LRU convention, with before/after states, H/M, victim and address reconstruction in each row. Independently use last-access timestamps to verify every transition. Calculate hits, misses, valid evictions, rates and line-fill bytes. Explain why a hit may change the next victim even when no bytes are transferred from backing memory. Identify at least one placement or capacity distinction and one hardware limitation.

**Task M4 — fresh policy and classification reasoning.** On paper explain why FIFO can select a different victim after a hit, give a fresh counterexample (not copied from the lesson), and demonstrate cold versus conflict versus capacity under the equal-size F reference. Explain why the model is not a hardware measurement and why you must not access arbitrary physical addresses.

### Assessor reference — open after independent attempt

**M1:**


| Decimal a | Hex | 9-bit binary | b | o | D set | D tag | A set | A tag | F set | F tag |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 6 | `0x006` | `000000110` | 1 | 2 | 1 | 0 | 1 | 0 | 0 | 1 |
| 19 | `0x013` | `000010011` | 4 | 3 | 0 | 1 | 0 | 2 | 0 | 4 |
| 58 | `0x03A` | `000111010` | 14 | 2 | 2 | 3 | 0 | 7 | 0 | 14 |
| 129 | `0x081` | `010000001` | 32 | 1 | 0 | 8 | 0 | 16 | 0 | 32 |
| 254 | `0x0FE` | `011111110` | 63 | 2 | 3 | 15 | 1 | 31 | 0 | 63 |
| 510 | `0x1FE` | `111111110` | 127 | 2 | 3 | 31 | 1 | 63 | 0 | 127 |


| a | Inclusive line range | D fields (tag / index / offset) | A fields | F fields (tag / offset) |
|---:|---|---|---|---|
| 6 | 4–7 | `00000 / 01 / 10` | `000000 / 1 / 10` | `0000001 / 10` |
| 19 | 16–19 | `00001 / 00 / 11` | `000010 / 0 / 11` | `0000100 / 11` |
| 58 | 56–59 | `00011 / 10 / 10` | `000111 / 0 / 10` | `0001110 / 10` |
| 129 | 128–131 | `01000 / 00 / 01` | `010000 / 0 / 01` | `0100000 / 01` |
| 254 | 252–255 | `01111 / 11 / 10` | `011111 / 1 / 10` | `0111111 / 10` |
| 510 | 508–511 | `11111 / 11 / 10` | `111111 / 1 / 10` | `1111111 / 10` |


512 is outside 0–511 and must be rejected, not truncated or wrapped to 0. Check each address by reconstructing from t, i and o. **M2:** D `(17×4+2)×4+3=70×4+3=283=0x11B`; A `(37×2+1)×4+0=75×4=300=0x12C`. Reverse: 283/4 gives 70 remainder 3, 70/4 gives 17 remainder 2; 300/4 gives 75 remainder 0, 75/2 gives 37 remainder 1.

**M3 D expected:**


| Step | Address a | Block b | Offset o | Set i | Tag t | Selected set before | H/M | Victim block | All sets after |
|---:|---:|---:|---:|---:|---:|---|:---:|---|---|
| 1 | 2 | 0 | 2 | 0 | 0 | `[]` | M | None | `S0=[0]; S1=[]; S2=[]; S3=[]` |
| 2 | 10 | 2 | 2 | 2 | 0 | `[]` | M | None | `S0=[0]; S1=[]; S2=[2]; S3=[]` |
| 3 | 3 | 0 | 3 | 0 | 0 | `[0]` | H | None | `S0=[0]; S1=[]; S2=[2]; S3=[]` |
| 4 | 18 | 4 | 2 | 0 | 1 | `[0]` | M | 0 | `S0=[4]; S1=[]; S2=[2]; S3=[]` |
| 5 | 11 | 2 | 3 | 2 | 0 | `[2]` | H | None | `S0=[4]; S1=[]; S2=[2]; S3=[]` |
| 6 | 6 | 1 | 2 | 1 | 0 | `[]` | M | None | `S0=[4]; S1=[1]; S2=[2]; S3=[]` |
| 7 | 22 | 5 | 2 | 1 | 1 | `[1]` | M | 1 | `S0=[4]; S1=[5]; S2=[2]; S3=[]` |
| 8 | 2 | 0 | 2 | 0 | 0 | `[4]` | M | 4 | `S0=[0]; S1=[5]; S2=[2]; S3=[]` |

**Result:** `M M H M H M M M`; 2 hits, 6 misses, 3 valid evictions; hit rate 25%; 24 B of line fills.


**M3 A expected:**
| Step | Address a | Block b | Offset o | Set i | Tag t | Selected set before | H/M | Victim block | All sets after |
|---:|---:|---:|---:|---:|---:|---|:---:|---|---|
| 1 | 2 | 0 | 2 | 0 | 0 | `[]` | M | None | `S0=[0]; S1=[]` |
| 2 | 10 | 2 | 2 | 0 | 1 | `[0]` | M | None | `S0=[2,0]; S1=[]` |
| 3 | 3 | 0 | 3 | 0 | 0 | `[2,0]` | H | None | `S0=[0,2]; S1=[]` |
| 4 | 18 | 4 | 2 | 0 | 2 | `[0,2]` | M | 2 | `S0=[4,0]; S1=[]` |
| 5 | 11 | 2 | 3 | 0 | 1 | `[4,0]` | M | 0 | `S0=[2,4]; S1=[]` |
| 6 | 6 | 1 | 2 | 1 | 0 | `[]` | M | None | `S0=[2,4]; S1=[1]` |
| 7 | 22 | 5 | 2 | 1 | 2 | `[1]` | M | None | `S0=[2,4]; S1=[5,1]` |
| 8 | 2 | 0 | 2 | 0 | 0 | `[2,4]` | M | 4 | `S0=[0,2]; S1=[5,1]` |

**Result:** `M M H M M M M M`; 1 hit, 7 misses, 3 valid evictions; hit rate 12.5%; 28 B of line fills.


**M4:** A valid fresh example must identify the exact policy, initial state and eligible set, and demonstrate the victim difference by using a hit that changes LRU but not FIFO insertion order. Classify misses on fresh inputs against F with the same capacity and line size, using the first-reference history. Many correct answers exist; do not score by resemblance to an illustrative answer. Explain that paper-card operations and mathematical predictions are not processor measurements. The assessment does not require hardware access.

### Mastery rubric and remediation

| Competency | Evidence required for score 2 | Status |
|---|---|---|
| Mapping | Six fresh complete decodes, both reverse checks, correct boundary handling | Not assessed |
| Reconstruction | Both M2 addresses with independent reverse checks | Not assessed |
| D trace | All eight rows correct, including states and victims | Not assessed |
| A trace | All eight rows correct, including hit recency and victims | Not assessed |
| Policy and miss reasoning | Correct fresh example, reference convention, design trade-off and limitations | Not assessed |
| Evidence and safety | Independent prediction and execution records, honest labels, no unauthorized operations | Not assessed |

Use the module's 0/1/2 scale: 0 = cannot yet demonstrate correctly; 1 = correct with guidance or incomplete independent evidence; 2 = correct independently with explanation and verification. Guided success alone is at most 1. If any core requirement fails, identify the first incorrect step, correct the rule, solve fresh inputs and retain both original and corrected evidence. Do not claim a learner score before the work is performed. The module's final assessment and project remain separate, as do the mandatory safety and evidence-integrity vetoes.

Record your fixture, assumptions, calculations, prediction, operational ledger, independent check, discrepancy and corrected retest in the learning-notes workbook. If a browser is blocked, a genuinely executed paper-card run is legitimate; copied worked tables are not independent evidence. Proceed only when all lesson requirements are demonstrated.

## 19. Summary and next-lesson handoff

Placement restricts where a block may live; associativity counts ways per set. At fixed data capacity, D/A/F contain the same number of lines but different grouping. Calculate block and offset by division by L, then set and tag by division by S. The tag identifies a block within a set; validity and a matching tag establish a modeled hit. Read misses fill one line; a valid eviction is necessary only when the eligible set is full. LRU updates on every access, including hits; FIFO does not update insertion age on hits. Use an equally sized F reference and seen-block history for the stated three-C classification. Never equate model hit rates with measured performance.

Next scheduled lesson: `09-write-through-write-back-and-cache-coherence-intuition.md`. It introduces writes, allocation, dirty state, writeback, coherence and memory consistency. Keep the read-only M ledger separate from the upcoming write model W; do not infer persistent storage durability from a cache store. Detailed implementation remains deferred to the appropriate later modules. Do not proceed until instructed and ready.
