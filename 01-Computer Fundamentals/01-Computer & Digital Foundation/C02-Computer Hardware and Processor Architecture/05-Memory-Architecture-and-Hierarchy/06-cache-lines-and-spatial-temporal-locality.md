# 06 — Cache Lines and Spatial/Temporal Locality

**Module:** `05-Memory-Architecture-and-Hierarchy/`  
**Category:** `C02-Computer Hardware and Processor Architecture/`  
**Version:** 1.0 — instructional baseline  
**Depth:** Core block boundaries, offsets, locality, line-fill accounting and conditional hit/miss prediction; introductory placement and eviction intuition.

Read the [module README](README.md), revisit [lesson 01](01-memory-addresses-address-space-and-addressability.md) and [lesson 02](02-registers-cache-ram-and-secondary-storage-hierarchy.md), and complete [lesson 05](05-ram-capacity-memory-channels-and-bandwidth.md). Use the [learning-notes workbook](learning-notes.md) for your predictions, calculations, observations and corrections. All traces in this lesson are synthetic. Addresses are mathematical labels, not instructions to access real computer memory. No programming, installations, administrative access or physical hardware work is required.

## 1. Introduction — why fetch more than one byte?

Suppose you need one page from a book on a distant shelf. Bringing the entire book to your desk costs more effort initially than bringing only one page, but the next few pages may then be readily available. If you read the same page repeatedly, keeping the book nearby also helps. If you continually request pages in unrelated books, however, the books may crowd one another off the desk.

A processor faces a related problem. It needs instructions and data quickly, whereas a lower level of its memory hierarchy may take longer to supply them. Instead of independently retrieving every byte from a distant level, a hardware cache commonly holds groups of consecutive memory bytes. A cache line is such a group in the cache. Bringing a group into the cache on a miss is called a **line fill**.

Programs often revisit information or access nearby information. This regularity is called **locality of reference**. Caching exploits locality but cannot guarantee that a future request will hit: the line must still be available, valid and eligible for lookup when the request occurs. A cache is neither an unlimited copy of memory nor persistent storage.

The distinction is central to performance engineering. Two programs can request the same total number of bytes and still generate very different traffic at a lower memory level. The sequence of addresses, the size of a cache line and the cache's organization all matter.

## 2. Learning objectives and scope

After studying this lesson, independently:

- Distinguish a memory byte address, a memory block, a resident cache line and a cache slot.
- Use quotient and remainder to calculate a block number, byte offset, inclusive range and exclusive end.
- Reconstruct an address from its block number and offset and explain the offset bits for power-of-two line sizes.
- Recognize spatial locality, temporal locality, sequential, repeated, strided and irregular accesses.
- Predict read hits and misses under explicitly declared initial state, placement, capacity and fill rules.
- Calculate requested bytes, distinct requested bytes, line fills and transferred payload separately.
- Explain why a request crossing a line boundary differs from a one-byte request, and why locality alone cannot establish hits.
- Compare line-size trade-offs without changing capacity accidentally or claiming an actual processor benchmark.
- Compute five fresh line boundary/offset cases and explain both kinds of locality with a conflict counterexample.

| Depth | Included treatment |
|---|---|
| Core | Byte-addressed block partition; quotient/remainder; traces; transfer accounting; locality and boundary cases. |
| Introductory | Validity, line fills, conflicts, simple working-set reasoning, larger-line trade-offs and prefetch awareness. |
| Deferred | Multi-level rate accounting (07); full tag/index/way decomposition and LRU (08); writes/coherence (09); AMAT and measured performance (10 and module 17); alignment/padding (11); virtual-cache design and OS translation (later modules). |

## 3. Prerequisite diagnostic

Before proceeding, answer these without looking at the answers. Use ordinary integer arithmetic.

| Prompt | Expected reasoning after your attempt |
|---|---|
| Convert `0x0A` to decimal. | 10, since A represents ten in hexadecimal. |
| Divide 19 by 4, giving a quotient and remainder. | Quotient 4, remainder 3; 19 = 4 × 4 + 3. |
| How many bytes are in a 32-bit data value? | 4 B, since one byte contains 8 bits. |
| What is the inclusive range of a 4 B access starting at address 12? | 12–15, since the last address is 12 + 4 − 1. |
| What is the role of a cache in the hierarchy? | It keeps selected copies of memory data for nearby access, usually in volatile storage. |
| Is 16 B capacity a data-transfer rate? | No. Capacity is an amount; a rate needs a time denominator such as B/s. |

If a conversion or endpoint calculation is unclear, revisit lesson 01 and the number-system module. If the difference between cache and RAM is unclear, revisit lesson 02. Treat safety as a prerequisite for any later practical activity; nothing in this lesson requires actual memory probing.

## 4. From byte addresses to memory blocks

### 4.1 Four related ideas

A **byte address** identifies one byte in a byte-addressable model. An **aligned memory block** is a fixed-length consecutive range of byte addresses whose start is a multiple of the block size. A **cache line** holds a block plus associated management information (metadata) such as a valid bit and an identifying tag. The line's data size is the number of bytes of block data; metadata is excluded from the data-capacity calculations in this module. A **slot** is a physical or modeled place where a line can reside. When a different block replaces the old one, the slot remains, but its resident block identity changes.

In common usage the words block and line are often interchangeable; for our trace worksheets, use block number to name a range in backing memory and resident line to describe what the cache currently holds. Never identify the block by its data value. Two blocks may contain identical data and still represent distinct addresses.

```text
Byte-addressable synthetic memory, L = 4 B
                  byte offset within block
                       0    1    2    3
Block 0 (base 0):     [00] [01] [02] [03]
Block 1 (base 4):     [04] [05] [06] [07]
Block 2 (base 8):     [08] [09] [0A] [0B]
Block 3 (base 12):    [0C] [0D] [0E] [0F]
```

Labels inside brackets are hexadecimal byte **addresses**, not stored values. Every row contains four consecutive bytes; the next row starts four addresses after the preceding row. For example, `0x03` and `0x04` are adjacent addresses in different blocks. Blocks begin at multiples of four, not at whichever address a load happens to request.

A cache line may contain, for example, the block covering addresses 8–11:

```text
Illustrative valid cache slot
+-------+------------------+-------------------------+
| valid | block identity*  | four data bytes         |
|   1   | block 2          | d[8] d[9] d[10] d[11]  |
+-------+------------------+-------------------------+
                              0    1     2     3
                                   byte offsets
* The full block identity is a paper-model label; real hardware
  commonly stores a tag and infers part of the identity from placement.
```

A valid bit of 0 means the slot cannot supply a hit even if old data bits happen to be present. The tag and placement identify which addresses its data represent. Lesson 08 explains the exact tag and index calculation. The data values `d[a]` do not need to be known to predict read hits in the declared model.

### 4.2 Physical and architectural context

Many modern processors use 64 B cache lines at relevant data-cache levels, but this is not universal. A 4 B line is deliberately chosen for the hand calculations here. Line size can vary by processor and hierarchy level; verify the precise hardware documentation or mark it unknown. A line is not necessarily a bus transaction, a DRAM row, a disk block, an operating-system page or a CPU register. These are different organizational units. Real hardware may transfer a line in multiple beats or return a requested part before the entire fill completes. Our model counts a completed full-line fill as one logical event, not the number or timing of electrical transfers.

## 5. Mathematical foundation — quotient, remainder and boundaries

Assume a zero-based byte-addressable backing memory, valid integer byte address `a`, positive integer line size `L` in bytes, and a memory size that is a multiple of `L`. For all lesson calculations the sizes are powers of two. These assumptions partition memory into nonoverlapping complete blocks.

| Symbol | Meaning | Unit |
|---|---|---|
| `a` | Requested byte address | byte address (integer label) |
| `L` | Bytes of data in one line | B |
| `b` | Zero-based block number | dimensionless integer |
| `o` | Byte offset within its block | B from start |
| `s` | First byte address in the block | byte address |
| `e` | Last byte address in the block | byte address |
| `x` | Exclusive block end | byte address boundary |

Use integer division. `floor` means round down; `mod` means the nonnegative remainder here. Dividing an address by line size tells us how many complete blocks precede it. The leftover bytes tell us how far into the selected block it lies.

$$b=\left\lfloor\frac{a}{L}\right\rfloor,\qquad o=a\bmod L$$

$$s=bL=a-o,\qquad e=bL+L-1,\qquad x=bL+L$$

The constraints and reconstruction are:

$$0\leq o<L,\qquad s\leq a\leq e,\qquad a=bL+o$$

The inclusive length is `e − s + 1 = L`. The exclusive interval is `[s, x)`, which includes `s` and excludes `x`. It has length `x − s = L`. The next block begins at `x`. An exclusive end at the very end of backing memory is a mathematical boundary, not an accessible byte.

### 5.1 Worked example: the original 4 B line

Given `a = 0x0A` and `L = 4 B`:

1. Convert `0x0A` to decimal 10.
2. Compute `10 ÷ 4 = 2 remainder 2`.
3. The block number is 2 and byte offset is 2.
4. Start = `2 × 4 = 8` (`0x08`).
5. Inclusive end = `8 + 4 − 1 = 11` (`0x0B`); exclusive end = 12 (`0x0C`).
6. Reconstruct `2 × 4 + 2 = 10`. Check `8 ≤ 10 ≤ 11` and `0 ≤ 2 < 4`.

The same block covers 8, 9, 10 and 11. Address 10 is the **third** byte of the block because offsets start at zero.

### 5.2 Additional boundary examples

| Line size | Address (decimal) | Block | Offset | Inclusive byte range |
|---:|---:|---:|---:|---|
| 4 B | 0 | 0 | 0 | 0–3 |
| 4 B | 3 | 0 | 3 | 0–3 |
| 4 B | 4 | 1 | 0 | 4–7 |
| 4 B | 15 | 3 | 3 | 12–15 |
| 4 B | 16 | 4 | 0 | 16–19 |
| 4 B | 511 | 127 | 3 | 508–511 |
| 64 B | 127 (`0x7F`) | 1 | 63 | 64–127 |
| 64 B | 128 (`0x80`) | 2 | 0 | 128–191 |

The last two rows are the roadmap's 64 B boundary example. Since `127 = 1 × 64 + 63`, the offset is the highest possible one. Increasing the address by one crosses the boundary. There is no rule saying consecutive addresses always belong to the same line.

### 5.3 Offset bits — a useful independent check

For `L = 2^k`, the lowest `k` bits of the unsigned byte address encode the byte offset. `k = log2(L)` means the power of two that equals `L`. Shifting off these `k` low-order bits gives the block number. This is just the binary version of dividing by `2^k`; it does not change the stored bytes or their byte order.

```text
9-bit address 0x00A = decimal 10 = 000001010₂
4 B line = 2² B: split after the lowest two bits
                 0000010 | 10
                 block 2 | offset 2
Clear those two offset bits to get 000001000₂ = 8 (line start).
```

For 64 B lines, six offset bits are needed (`2^6 = 64`): 127 in nine bits is `001111111`, split as `001 | 111111`, block 1, offset 63. Address 128 is `010 | 000000`, block 2, offset 0. Check via quotient/remainder, not only bit manipulation. The entire high portion here names the block, not necessarily the hardware tag; set mapping will further partition it in lesson 08.

### 5.4 Wider accesses: count covered blocks, not transactions

The main trace contract uses one-byte reads so a request cannot span two lines. To reason about a wider, valid contiguous request of `k` bytes, first calculate its last byte `a+k−1` (lesson 01). The number of covered blocks is

$$\left\lfloor\frac{a+k-1}{L}\right\rfloor-\left\lfloor\frac{a}{L}\right\rfloor+1.$$

For `L=4`, a 2 B read at address 11 covers bytes 11 and 12: block 2 and block 3. The formula gives `3 − 2 + 1 = 2`. At address 10 the same width covers 10 and 11, both in block 2. For 64 B lines, a 4 B request at 62 covers 62–65, blocks 0 and 1. Validate the whole range against backing memory before calculating blocks. No wraparound is implied by this bounded model. These are geometric coverage calculations only. Actual instructions may impose alignment or permission rules, split the access, or use other mechanisms; do not interpret the block count as a measured number of hardware transactions or mix it into the single-byte hit/miss ledgers below.

## 6. Internal working mechanism — the read and fill path

The simplified cache lookup works as follows. A load's effective address has already been generated and is valid under the model. The cache determines the block containing that address, finds the allowed cache location(s), tests validity and the identifying information, and selects the requested byte at its offset if the block is resident. Otherwise, it fetches the line from the next supplying level, installs it in an eligible slot, and returns the requested byte. If a valid old block occupied that slot it may be evicted. A fill into an invalid slot is not an eviction.

```text
Single-byte load with valid address a
              |
              v
  Find memory block b and offset o
              |
              v
  Is an eligible line valid and matching?
           /                  \
         yes                   no
          |                     |
          v                     v
       HIT (H)                MISS (M)
          |                     |
          |              fetch full block
          |              install line (may evict)
          |                     |
          +--------+------------+
                   v
        return requested byte at offset o
```

In an actual hierarchy, a miss at one level may be satisfied by another cache rather than DRAM. Instruction fetch, coherence, stores, address translation, speculative requests, prefetch, concurrent fills and electrical timings are outside this single-data-cache model. A line can cease to be usable because it is replaced or invalidated; the latter can occur in systems with shared data (lesson 09). Do not equate a past fill with permanent residency.

## 7. Canonical read model M and controlled variants

Use the same model as the module README and learning notes. Later lessons, labs and project use the full comparison of D, A and F. For this lesson most traces use D alone. Keeping the geometry fixed helps isolate access-pattern effects.

| Property | Model M contract |
|---|---|
| Addresses | 9-bit unsigned byte addresses 0–511 decimal; backing memory 512 B. |
| Cache | One data-only cache, 16 B data capacity, excluding metadata. |
| Line size | 4 B, so four resident line slots in total. |
| Requests | One byte per read; use decimal addresses unless explicitly prefixed `0x`. |
| Initial state | Cold: all slots invalid; counters zero for each independent run. |
| Replacement | Exact LRU within the allowed set; prefer an invalid slot first; hits update recency. |
| Fill and traffic | One complete 4 B fill per miss; no writes or writeback. |
| Exclusions | No prefetch, coherence, other requesters, background traffic or timing. |

D (direct mapped) has four sets and one slot per set. Use just the placement rule `slot = b mod 4`, where `b` is the memory block number. All other details of associativity and tags are deferred. The complete model also defines A (two sets × two ways) and F (one set × four ways); all have the same 16 B data capacity and 4 B lines. You do not need to calculate their replacement state in this lesson. Because D has only one eligible slot per block, LRU has no choice to make when that slot is full.

A separate model **P64** illustrates 64 B lines: 512 B backing memory, 9-bit byte addresses, 256 B cache data capacity, four direct-mapped slots, `slot = b mod 4`, cold at start, one-byte reads, and identical read-only exclusions. Every miss fills 64 B. It is not model M and is not a representation of a particular CPU. Do not compare these two models to isolate the effect of line size at fixed cache capacity; both line size and capacity differ. Section 10 gives a separate fixed-capacity comparison.

## 8. Spatial and temporal locality

**Spatial locality** describes a tendency to access addresses close to other recently accessed addresses. A sequential walk through a contiguous buffer is an example. Fetching the neighboring bytes with a line may turn later accesses into hits. **Temporal locality** describes a tendency to reuse a recently accessed location; repeating an access to the same byte in a loop is an example. A workload can exhibit both, either, or neither strongly over a specified observation window. There is no universal distance or time threshold for calling a pattern local; use the scale and purpose of your analysis.

| Pattern | Example (decimal) | Locality reasoning |
|---|---|---|
| Sequential | 8, 9, 10, 11 | Adjacent addresses; all within one 4 B block. |
| Repeated | 8, 8, 8, 8 | Exact byte reuse; strong temporal locality. |
| Strided | 0, 4, 8, 12 | Constant spacing of 4 B; one address per 4 B block, no reuse in this trace. |
| Irregular | 2, 41, 5, 98 | Nonconstant differences; determine locality from actual addresses, not the label. |
| Boundary-crossing | 3, 4, 5 | Adjacent addresses, but the first two use different lines. |
| Conflict-prone reuse | 8, 24, 8, 24 | Repeated addresses, but both blocks have one shared eligible slot in D. |

### 8.1 Original worked trace — adjacent reads

In D, start cold and read 8, 9, 10, 11 in order. All four have block number 2 and map to slot 2. At the first request the slot is invalid, so it misses and fills block 2. The subsequent three requests find the resident block, and use different offsets. No other request interferes.

| Step | Address | Block | Offset | Slot 2 before | H/M | Slot 2 after | Fill B |
|---:|---:|---:|---:|---|---|---|---:|
| 1 | 8 | 2 | 0 | Invalid | M | 2 | 4 |
| 2 | 9 | 2 | 1 | 2 | H | 2 | 0 |
| 3 | 10 | 2 | 2 | 2 | H | 2 | 0 |
| 4 | 11 | 2 | 3 | 2 | H | 2 | 0 |

Results: `M H H H`. One fill retrieves 4 B, and four one-byte requests deliver 4 B of payload in total. All four distinct bytes in the line are requested. Spatial locality amortizes the line fill across several requests; this does not imply that each later access has zero latency.

### 8.2 Original worked trace — temporal reuse

Reset D to cold. Read 8, 8, 8, 8. The first access fills block 2 and all subsequent requests hit offset zero in that same block. Again the sequence is `M H H H`, with four requested bytes counting repeated requests, one distinct requested byte and four transferred fill bytes. The other three bytes are not requested during this trace. The equal hit counts do not imply equal locality mechanisms: this time the benefit is repeated reuse of the same byte.

### 8.3 Original conflict counterexample

Reset D to cold. Read 8, 24, 8, 24. Division gives block 2 for 8 and block 6 for 24, offset zero in both. `2 mod 4 = 2` and `6 mod 4 = 2`. Both must use slot 2, which can contain only one block. Slots 0, 1 and 3 remain invalid throughout this trace.

| Step | Address | Block | Eligible slot | Before | H/M | Evicted block | After | Fill B |
|---:|---:|---:|---:|---|---|---|---|---:|
| 1 | 8 | 2 | 2 | Invalid | M | None | 2 | 4 |
| 2 | 24 | 6 | 2 | 2 | M | 2 | 6 | 4 |
| 3 | 8 | 2 | 2 | 6 | M | 6 | 2 | 4 |
| 4 | 24 | 6 | 2 | 2 | M | 2 | 6 | 4 |

The same two bytes recur, but no reuse hits in this configuration. There are two distinct blocks, fewer than the four total slots, yet placement causes conflicts. This is not evidence that temporal locality is absent or that total capacity is insufficient. With two eligible slots for these blocks, and no interference, both could remain resident after their first fills. Lesson 08 formalizes the alternatives.

### 8.4 Comparing several patterns under the same contract

Each row below is an independent cold run of D. Predict first, then inspect the key. All sequences are decimal byte addresses.

| Trace | Block sequence | H/M sequence | Hits | Misses | Fill bytes |
|---|---|---|---:|---:|---:|
| 0,1,2,3,4,5,6,7 | 0,0,0,0,1,1,1,1 | M H H H M H H H | 6 | 2 | 8 |
| 0,4,8,12 | 0,1,2,3 | M M M M | 0 | 4 | 16 |
| 0,2,4,6,8,10,12,14 | 0,0,1,1,2,2,3,3 | M H M H M H M H | 4 | 4 | 16 |
| 3,4,5 | 0,1,1 | M M H | 1 | 2 | 8 |
| 2,41,5,98,2 | 0,10,1,24,0 | M M M M M | 0 | 5 | 20 |
| 0,1,4,5,0,1 | 0,0,1,1,0,0 | M H M H H H | 4 | 2 | 8 |

For the irregular trace, block 24 maps to slot 0 and evicts block 0 before the final read of address 2. For the last row, neighboring bytes benefit from spatial locality and the final visits to 0 and 1 benefit from temporal reuse; blocks 0 and 1 occupy different slots. Compare the block identities and slot states rather than trying to infer hits from address differences alone.

## 9. Requested bytes versus transferred bytes

Count distinct addresses separately from the number of requests. Let `N` be the number of one-byte demand reads, `H` the hits, `M` the misses (the symbol M here is a miss count, not the model name), and `L` the line size. In the declared read-only model:

$$N=H+M,\qquad D_{\mathrm{req}}=N\times1\text{ B},\qquad D_{\mathrm{fill}}=ML.$$

The total fill bytes count transfers from the supplying level into this cache; they include repeated fills of a block. They do not count metadata, request headers, instructions, writeback, background traffic or bus signaling. Requested bytes count repeated demand bytes as often as requested. Distinct requested bytes count each address once. A ratio `D_req / D_fill` is not necessarily a physical bandwidth utilization fraction; repeated cache hits can make requested bytes exceed fill bytes. When fill bytes are zero, that ratio is undefined. When describing the fraction of fetched bytes eventually used, track distinct byte offsets **per fill residency episode** rather than dividing total repeated requests by fill bytes.

### 9.1 Original 64 B line examples

In model P64, read 64, 65, 66, 67 from cold. Every address is in block 1, offsets 0–3. The sequence is `M H H H`. One full 64 B line is transferred, four bytes are requested, four distinct bytes are used during this trace, and 60 bytes are not requested. The fraction of that particular fill used is `4/64 = 6.25%`; later reads might use more.

Reset P64 and read 0, 64, 128, 192. These addresses start four different blocks, with offset zero each. The sequence is `M M M M`, so four one-byte requests cause 256 B of modeled fill payload. Only 4 B of these four fills are requested, or `4/256 = 1.5625%`. This comparison holds the P64 configuration fixed. It illustrates why different address sequences affect lower-level traffic even when demand payload is identical. It is not a measured memory bandwidth or a guaranteed time ratio.

| P64 cold trace | Requested B | Distinct requested B | Fills | Fill B | Distinct requested offsets per fill, summed |
|---|---:|---:|---:|---:|---:|
| 64,65,66,67 | 4 | 4 | 1 | 64 | 4 |
| 0,64,128,192 | 4 | 4 | 4 | 256 | 4 |
| 64,64,64,64 | 4 | 1 | 1 | 64 | 1 |

### 9.2 How to read a repeated-fill ledger

Return to the conflict trace 8,24,8,24 in D. Four demand reads request 4 B and address only two distinct bytes globally. Four misses transfer 16 B. In each residency episode, one offset is used, so summed usage per fill is four byte positions out of 16 fetched positions. The distinct-address count (2) and summed used offsets across fill episodes (4) answer different questions. Keep both definitions explicit if analyzing usage. If ten reads of one byte from cold hit nine times, requested bytes = 10 B and fill bytes = 4 B in D. This does not mean 250% of a line's physical bytes were utilized. It means the cache served repeated requests without retrieving additional lines.

## 10. Working sets, stride and line-size trade-offs

A **working set** is the collection of data locations actively used during a stated interval or phase of a workload. We can describe it in distinct bytes or distinct blocks; these are not equivalent amounts. Four scattered byte addresses can require four 4 B lines even though the explicitly requested distinct payload is only 4 B. A compact working set may fit in a cache's data capacity but still encounter placement conflicts. A stream may show good spatial locality while having little exact-byte temporal reuse. A repeated sequence may have strong temporal locality but a reuse interval too long for the cache to retain its blocks.

A **stride** is the constant difference between successive addresses in a regular sequence. When addresses refer to the first byte of each equally sized contiguous element, stride equals the element size. For 4 B elements, their starting addresses might be 0,4,8,12, and so on. Under a 64 B line and an aligned start, the first 16 element starting addresses 0–60 (in steps of 4) are in one line. This is only a statement about element starts; to reason about full elements, include all their bytes and check boundaries. A strided traversal of an array can skip over many otherwise useful bytes.

### 10.1 A fair comparison at fixed data capacity

For this subsection only, compare two separate direct-mapped synthetic configurations on 512 B backing memory. Both start cold, have 16 B data capacity, one-byte reads, and the same exclusions as M. Case L4 is D itself; case L8 has 8 B lines, two slots and `slot=b mod 2`. Only line size and its necessary slot-count consequence change. These are not a replacement for model M.

| Trace (decimal) | L4 hits/misses | L4 fill B | L8 hits/misses | L8 fill B |
|---|---|---:|---|---:|
| 0,1,2,3,4,5,6,7 | 6 H / 2 M | 8 | 7 H / 1 M | 8 |
| 0,1,0,1 | 3 H / 1 M | 4 | 3 H / 1 M | 8 |
| 0,8,16,24,0,8,16,24 | 0 H / 8 M | 32 | 0 H / 8 M | 64 |

The first trace benefits from fetching a larger block at once, though both move 8 B. The second gets no additional hits yet moves more data with the larger line. In the last trace, D uses slots 0 and 2 repeatedly with conflicts; L8 also alternates between blocks that share each of its two slots. More bytes fetched per miss may not help. Neither a higher hit count nor smaller fill volume alone determines total runtime.

Line-size trade-offs include neighbor reuse, wasted payload, fewer resident blocks at fixed capacity, metadata overhead per data byte, fill latency and interactions with other requesters. Hardware prefetching can proactively request future lines when patterns are predictable; it can also fetch unnecessary data. Prefetching is disabled in our model, so a first reference to a distinct block in a cold run always misses. In real systems the first *demand* access to a block can hit if it was prefetched or accessed by other activity. More detailed prefetch implementations and measured performance are deferred.

## 11. Guided practical activity — paper-card trace

**Goal:** Verify predictions without running a program or touching real memory. Allocate four paper slots numbered 0–3, some slips of paper, a pencil and a small ledger. Use only model D, with addresses from the exercise. Budget about 20–30 minutes; stop if the evidence becomes confusing, reset the paper state and retry. The activity is non-destructive and bounded to eight reads per run. No system monitoring, benchmarking, memory allocation, cache flushing or hardware access is required.

**Step 1 — Predict.** Write the contract in your notes and calculate block IDs and offsets for trace `5,6,21,5,22,6,7,4` (decimal). Predict the H/M sequence independently on a separate sheet. Draw line boundaries for blocks 1 and 5. Save the initial prediction before continuing.

**Step 2 — Prepare.** Make slips marked with each required block number and its four addresses. Draw four slots; leave all invalid (empty). Use the formula `slot=b mod 4` to identify the allowed position.

**Step 3 — Execute.** Read the next address from the supplied trace. Find its block and slot; check the paper slip currently present. If valid and matching, record H; if not, record M and place the requested block slip into that slot. Record the identity of a replaced valid slip, or `none` if empty. Return the requested offset verbally or point at the corresponding cell on the slip. Record the complete state after every row. Do not carry state from any other example.

| Step | Address | Block | Offset | Slot | H/M | Evicted | State slots 0–3 after | Fill B |
|---:|---:|---|---|---|---|---|---|---|
| 1 | 5 | — | — | — | — | — | — | — |
| 2 | 6 | — | — | — | — | — | — | — |
| 3 | 21 | — | — | — | — | — | — | — |
| 4 | 5 | — | — | — | — | — | — | — |
| 5 | 22 | — | — | — | — | — | — | — |
| 6 | 6 | — | — | — | — | — | — | — |
| 7 | 7 | — | — | — | — | — | — | — |
| 8 | 4 | — | — | — | — | — | — | — |

**Step 4 — Verify.** Independently reconstruct each address with `bL+o`. Check the block's range, valid resident identity and placement. Check `H+M=N` and fill volume `M×L`. Compare the actual paper-card execution with the separate prediction row by row. Locate the *first* discrepancy, even if the totals happen to agree.

**Step 5 — Reflect and retest.** Explain where spatial or temporal reuse occurs and why some requests still miss. If a discrepancy remains, keep it as unresolved rather than editing the original prediction. Reset the cards and generate a new short trace using two adjacent bytes and two blocks that map to one slot. Verify it without the worked key. Record the run as a paper-model observation only if you actually execute it. It is not a hardware or browser-simulator observation.

**Guided key (read after execution):**

| Step | a | b | o | Slot | H/M | Evicted | Slots 0–3 after | Fill B |
|---:|---:|---:|---:|---:|---|---|---|---:|
| 1 | 5 | 1 | 1 | 1 | M | None | –,1,–,– | 4 |
| 2 | 6 | 1 | 2 | 1 | H | None | –,1,–,– | 0 |
| 3 | 21 | 5 | 1 | 1 | M | 1 | –,5,–,– | 4 |
| 4 | 5 | 1 | 1 | 1 | M | 5 | –,1,–,– | 4 |
| 5 | 22 | 5 | 2 | 1 | M | 1 | –,5,–,– | 4 |
| 6 | 6 | 1 | 2 | 1 | M | 5 | –,1,–,– | 4 |
| 7 | 7 | 1 | 3 | 1 | H | None | –,1,–,– | 0 |
| 8 | 4 | 1 | 0 | 1 | H | None | –,1,–,– | 0 |

Expected derived counts: 3 H, 5 M, 20 B fills, 8 B demanded, six distinct addresses (4,5,6,7,21,22). The sequence uses blocks 1 and 5; both map to slot 1. This explains misses on later requests to previously accessed blocks. The key is a reference prediction, not your observation.

## 12. Engineering applications and scope boundaries

| Discipline | Application of locality reasoning | Limitation at this stage |
|---|---|---|
| Software engineering | Traversing contiguous arrays and reusing small active structures. | Language representation and compiler effects are taught later. |
| Data engineering | Processing contiguous batches rather than repeatedly gathering scattered fields. | Storage format, compression and I/O behavior can change the result. |
| Backend/distributed systems | Reasoning about in-process data reuse and working sets. | A distributed application cache has different units, failure modes and protocols from CPU caches. |
| DevOps/SRE | Distinguishing memory traffic from capacity or latency when investigating resource bottlenecks. | A hypothesis needs actual workload-specific evidence before operational changes. |
| ML/deep learning | Walking contiguous tensor elements, reusing activations or repeatedly reading weights. | Actual strides depend on layout; training/inference kernels and GPU memory are deferred. |
| MLOps and AI infrastructure | Interpreting memory-bound pipelines and evaluating configuration trade-offs. | CPU cache behavior alone cannot predict end-to-end inference latency or accelerator throughput. |

Example: imagine a large contiguous vector of FP32 elements, each 4 B, beginning on a 64 B line boundary. In an ideal read-only walk of its first 16 elements, all 64 bytes occupy one block. A hypothetical read of one byte per element at starts 0,4,...,60 in P64 produces one miss followed by 15 hits. If reading full elements instead, 16 four-byte requests cover the same 64 B, but the per-request traffic and hit accounting require a different request contract. Do not claim a measured speedup from this geometric reasoning. For a second pass, whether the blocks still reside in cache depends on intervening activity and placement. Tensors may have strides, views, padding, noncontiguous storage or device-specific organization. Those engineering details belong to later stages.

## 13. Common mistakes and systematic troubleshooting

| Mistake | Why it fails | Corrective action |
|---|---|---|
| Treating `a` as the block number | A block contains multiple byte addresses. | Divide by L, reconstruct with remainder. |
| Using `a mod C` as the offset | Cache capacity is not line size. | Offset is `a mod L`. |
| Using the starting request as the line start | Blocks begin on multiples of L. | Compute `a−o`. |
| Using `start+L` as inclusive end | Includes one byte in the next block. | Subtract 1, or label the end exclusive. |
| Assuming adjacent addresses always share a line | They can cross a boundary. | Compute both block numbers. |
| Calling every previously seen address a hit | Its block might be evicted or invalid. | Inspect actual valid resident identity at the current step. |
| Counting an invalid-slot fill as eviction | No valid block was displaced. | Record none for victim. |
| Equating fills with requested bytes | Each miss can transfer multiple bytes. | Keep request and fill payload ledgers separate. |
| Claiming a locality pattern guarantees performance | Placement, timing and other traffic matter. | State assumptions and verify the outcome. |
| Comparing different line sizes and capacities without disclosure | More than one variable changed. | Hold data capacity and other policies fixed for a line-size comparison. |
| Treating a paper run as a benchmark | It has no physical measurement. | Label prediction, reference output or actual paper execution correctly. |

When a trace disagrees, first verify address base and line size; then quotient/remainder, the selected slot, prior validity and resident identity; finally examine replacement and counter updates. Correct the first divergent step and recompute later states. A final total may agree by accident, so compare full ledgers. If a tool is unavailable in a later lab, use the authorized paper route rather than changing machine settings. If it asks for elevated permissions, stop and record the limitation.

## 14. Independent practice questions — attempt before the key

Unless specified otherwise, use model D from cold for each trace; addresses are decimal. Show the calculation or state transition, not just a conclusion. Record corrections and independent checks in the learning-notes workbook.

1. Explain the difference between a byte address, memory block and cache slot.
2. For `L=4`, calculate the block, offset, inclusive range and exclusive end of `0x1D`.
3. For `L=4`, locate addresses 31 and 32. Are they in the same block?
4. For `L=64`, locate `0xBF` and reconstruct its address from block and offset.
5. For `L=64`, locate decimal 255 and 256. Explain the boundary.
6. With `L=8` in a separate 512 B address space, determine the block and offset of 73 using both division and the 9-bit address representation.
7. A 4 B request begins at 13 in a 4 B line model. Give the byte range and covered block count. Can it be included as one ordinary row of D's one-byte trace?
8. Determine whether a 2 B request starting at 511 is valid in the bounded 512 B model; explain why simply wrapping to 0 is wrong here.
9. Trace `12,13,14,15,12` under D; count hits, misses and fill bytes. Explain spatial and temporal locality.
10. Trace `1,5,9,13` under D; compare requested bytes with transferred payload.
11. Trace `4,20,4,20` under D and explain why reuse fails.
12. Trace `7,8,9,7` under D. Identify which adjacent pair crosses a boundary and whether the last request hits.
13. Trace `0,1,0,16,1` under D. Show victim and resulting slot for the last two reads.
14. In P64 from cold, read `128,129,130,191,192`. Find the block sequence, H/M sequence, fill bytes and distinct requested bytes.
15. For a cold D trace with ten reads of address 3, compute H, M, requested bytes and fill bytes. Explain why their ratio is not a fraction of bytes utilized in the line.
16. At fixed 32 B cache data capacity, how many resident slots are possible with 4 B and 8 B lines? Explain two trade-offs of larger lines.
17. A report says: “These addresses repeat, so hit rate is necessarily high.” Identify at least three missing facts and a counterexample.
18. A contiguous 64 B payload starts at address 16 rather than a 64 B boundary. How many 64 B blocks does it cover? Does this determine the number of actual memory transactions?

## 15. Worked answers and independent verification

1. An address names a byte. A block names a range of bytes; a resident line stores that block, and a slot is a place a line can occupy. Two different blocks can occupy the same slot at different times.
2. `0x1D=29`; `29=7×4+1`. Block 7, offset 1, range 28–31, exclusive end 32. Check `28+1=29` and range length `31−28+1=4`.
3. `31=7×4+3`, range 28–31; `32=8×4+0`, range 32–35. Adjacent but different blocks. The remainder resets to zero at a multiple of four.
4. `0xBF=191`; `191=2×64+63`. Block 2, offset 63, range 128–191. Reconstruct 191. In nine bits `010 | 111111` independently confirms block 2 and offset 63.
5. `255=3×64+63`, range 192–255; `256=4×64`, range 256–319. Consecutive addresses cross a block boundary.
6. `73=9×8+1`. Range 72–79. Nine bits: `001001 | 001` (six block bits, three offset bits); block binary `001001=9`, remainder `001=1`. Zeroing the final three bits yields 72.
7. Bytes 13–16, blocks 3 and 4. `floor(16/4)−floor(13/4)+1=2`. This is not a single-byte trace request; do not invent hit accounting for a wider operation.
8. It would cover 511 and 512. The latter lies outside the backing store; exclusive end 513 exceeds 512. Reject in the model; actual architecture semantics are not inferred from arithmetic wraparound.
9. All block 3, slot 3; `M H H H H`. H=4, M=1, fill=4 B. Neighboring bytes and the repeated 12 exploit spatial and temporal locality; verify slot 3 remains unchanged after its first fill.
10. Blocks 0,1,2,3 in distinct slots. `M M M M`. Demand 4 B, fill 16 B; 4 distinct offsets used across the four fills.
11. Blocks 1 and 5 both map to slot 1. `M M M M`; alternating valid residents 1,5,1,5; three evictions and 16 B fills. Temporal reuse occurs but the eligible slot is overwritten.
12. Blocks 1,2,2,1; slots 1,2,2,1. `M M H H`. Pair 7,8 crosses the boundary. Last 7 hits because block 1 remains valid in slot 1. Two fills, 8 B.
13. Blocks 0,0,0,4,0 all map to slot 0. `M H H M M`. Step 4 evicts block 0 and installs 4; step 5 evicts 4 and installs 0. H=2, M=3, fill 12 B. Reconstruct 16 from block 4 and offset 0.
14. Blocks 2,2,2,2,3; `M H H H M`. H=3, M=2, fill=128 B, five distinct requested bytes. 191 is the last byte of block 2; 192 begins block 3.
15. `M` then nine `H`: H=9, M=1, demand=10 B, fill=4 B. Ratio 2.5 counts repeated demands; only offset 3 of the fill is requested, so 1 of 4 unique positions is used during its residency.
16. `32/4=8` slots versus `32/8=4` slots. Larger lines may bring useful neighboring bytes and reduce misses for nearby accesses, but fewer slots at the same capacity and unused fill bytes can hurt other patterns.
17. Need initial cache state, line size, placement/capacity, replacement/invalidation rules and intervening accesses. Example D trace 8,24,8,24 misses every time despite repeated addresses. Locality is a pattern, not a hit guarantee.
18. Range 16–79. Blocks 0 and 1, since `floor(79/64)−floor(16/64)+1=2`. The geometric range does not specify actual instruction grouping, cache residency, alignment legality, prefetch or transaction count.

Use at least two checks: integer division/reconstruction for addresses; a separate paper slot ledger for hit/miss cases; exact unit multiplication for fill bytes. Do not count reading this key as independent verification. If you already saw the answer, make a new case with different addresses and solve it before comparing.

## 16. Fresh mastery assessment and remediation

This is the lesson-level gate, not the project or final module assessment. Score using the inherited method: 0 = absent, incorrect or cannot demonstrate; 1 = partial or assisted; 2 = independently correct, explained and reproducibly verified. Leave the score not assessed before attempting. All core competencies must reach 2; no averaging away a boundary or locality misconception.

### 16.1 Five fresh boundary/offset problems

For each row, calculate the block number, offset, inclusive start/end and exclusive end, and reconstruct the original address. Backing memory is the synthetic 512 B address space. Draw at least one boundary on a number line.

| Case | Line size | Byte address |
|---|---:|---|
| A | 4 B | `0x2B` |
| B | 4 B | `0x2C` |
| C | 8 B | 119 decimal |
| D | 64 B | `0x12D` |
| E | 64 B | 448 decimal |

### 16.2 Pattern distinction and conflict counterexample

In separately cold runs of D, trace `28,29,30,31`, `28,28,28,28` and `28,44,28,44`. Explain the pattern in each, H/M sequence, filled bytes and whether locality becomes actual hits. For the conflict trace, draw all four slots and show each victim. Independently generate a new pair of blocks that contend for one D slot and verify it on paper. Explain why larger lines do not always improve results.

### 16.3 Self-check key (only after saving your attempt)

| Case | Block | Offset | Inclusive range (decimal) | Exclusive end |
|---|---:|---:|---|---:|
| A (43) | 10 | 3 | 40–43 | 44 |
| B (44) | 11 | 0 | 44–47 | 48 |
| C (119) | 14 | 7 | 112–119 | 120 |
| D (301) | 4 | 45 | 256–319 | 320 |
| E (448) | 7 | 0 | 448–511 | 512 |

For the three traces: first, block 7 throughout, `M H H H`, 4 B fills, spatial locality; second, same block and same byte, `M H H H`, 4 B fills, temporal locality; third, blocks 7 and 11 both in slot 3, `M M M M`, 16 B fills, temporal reuse but no hits. Victims are none, 7, 11, 7 in order. The first two sequences have the same hit/miss totals but distinct reasons. An original fresh pair must be generated independently; do not simply copy these operands.

### 16.4 Blank evidence and competency record

| Competency | Required independent evidence | Score/status |
|---|---|---|
| Line boundaries and offsets | All five fresh cases with reconstruction and labeled boundary | Not assessed |
| Spatial and temporal locality | Correct explanations and comparison of both patterns | Not assessed |
| Conflict counterexample | Complete ledger plus independently generated fresh pair | Not assessed |
| Requested versus transferred bytes | Correct fill and request counts, explicit assumptions | Not assessed |
| Trade-offs and limitations | Explain at least two larger-line trade-offs and no measured-performance claim | Not assessed |
| Evidence integrity and safety | Original attempt, correction trail, actual paper execution if claimed, no unsafe access | Not assessed |

Record date, model configuration, initial prediction, verification method, actual execution result (if performed), evidence location and correction in `learning-notes.md`. For every missed case, identify the cause (base conversion, quotient, remainder, boundary, placement, residency or traffic), explain the rule, and solve a fresh case before assigning 2. If no independent reviewer is available, save the attempt before opening the key and perform a second method on different inputs. Keep safety and honesty mandatory; a copied key is never a pass. Do not claim readiness for the next lesson until the five calculations and the locality/conflict reasoning are independently correct.

## 17. Summary and next-lesson handoff

A cache line is the unit of stored block data in a cache. A byte address determines a block and offset by division with remainder. A line fill can serve later requests to nearby or repeated bytes, but only while the right line is valid and available. Spatial locality describes nearby references; temporal locality describes reuse over time. Requested payload, distinct addresses, and fill traffic are different quantities. Larger lines can help regular traversals and hurt patterns that waste transfer capacity or need many distinct resident blocks. State the model and verify the ledger before making a conclusion.

Before progressing, check that you can reconstruct a block's address interval, explain both kinds of locality without relying on a memorized hit rate, execute a paper trace and demonstrate a conflict counterexample. Record the completed evidence and unresolved gaps in the workbook. The source lookup for this lesson is already in the module's learning-notes register; detailed research commentary is not part of this instructional topic file.

**Next scheduled lesson:** `07-l1-l2-l3-cache-and-cache-hits-misses.md` (planned). It develops hierarchical cache lookup, access counting, hit and miss rates, local versus global denominators and their limitations. Detailed associativity and replacement follow in lesson 08. Progress only after the required evidence and your explicit next instruction.
