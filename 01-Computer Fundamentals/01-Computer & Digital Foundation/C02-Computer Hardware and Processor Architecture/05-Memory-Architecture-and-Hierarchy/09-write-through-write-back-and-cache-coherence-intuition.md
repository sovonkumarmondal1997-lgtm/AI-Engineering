# 09 — Write-Through, Write-Back and Cache Coherence Intuition

**Module:** `05-Memory-Architecture-and-Hierarchy/`  
**Category:** `C02-Computer Hardware and Processor Architecture/`  
**Version:** 1.0 — instructional baseline  
**Depth:** Core manual write-policy and dirty-eviction reasoning; introductory cache coherence and memory consistency.

Use the [module README](README.md), [learning-notes workbook](learning-notes.md), [lesson 01 — addressing](01-memory-addresses-address-space-and-addressability.md), [lesson 03 — volatility](03-volatile-versus-nonvolatile-memory.md), [lesson 07 — hit/miss rates](07-l1-l2-l3-cache-and-cache-hits-misses.md) and [lesson 08 — mapping and eviction](08-cache-mapping-associativity-and-eviction-intuition.md). This is a paper-based lesson. No programming, privileged operations, direct physical memory access, cache flushing on a real machine, stress testing or hardware changes are required.

## 1. Introduction — what happens when a processor changes data?

Suppose you keep a small notebook on your desk and a larger master notebook in a cupboard. Reading an item already copied to your desk is fast. Changing an item creates a different problem: should you immediately update the master notebook, or keep the new value at the desk and update the master later? What if someone else also has a copy? When can they safely use it?

A CPU cache is not a notebook, but the analogy introduces three separate engineering questions: where a store places its data; when the modification is sent to the next memory level; and how multiple caches agree on which value is current. A fourth question is whether the value survives a power loss. The first three concern ordinary memory-system operation; the fourth is durability, which requires a separate contract.

In lessons 06–08 every request was a read. A line fill copied a block into the cache, and discarding a clean copy was harmless because its contents already existed below. Stores introduce modified state. A controller cannot discard the only current version of a modified byte. It needs rules for propagation, write misses and eviction.

## 2. Learning objectives and depth boundaries

After this lesson you should independently:

- Distinguish write-through (WT), write-back (WB), write-allocate (WA) and no-write-allocate (NWA).
- Draw valid, tag, data and dirty fields and explain clean and dirty eviction.
- Trace byte reads and stores in model W, predict read values and update backing bytes in the correct order.
- Calculate fills, hit/miss counts, downstream write operations and payload bytes separately; compare equal workloads and initial states.
- Explain a write-miss bypass and why allocation and propagation are independent choices.
- Explain coherence using a two-core invalidation example; distinguish coherence, permitted memory ordering, software synchronization and persistence.
- Complete two fresh write ledgers, verify every transition and explain the three independent concepts in plain language.

| Depth | Required treatment |
|---|---|
| Core | All four policy choices, model W, state transitions, write traffic, two fresh ledgers and plain-language explanations |
| Introductory | Write buffers, cache-to-cache forwarding, ownership, false sharing, coherence versus consistency |
| Deferred | Exact MESI state machines, bus protocols, directory implementations, atomic instructions, language memory models, barriers, DMA maintenance, OS page writeback, storage durability APIs, performance instrumentation |

Do not infer a real processor's write policy, line size, ordering rules or performance from the synthetic model. Lesson 10 will introduce average memory access time (AMAT); it is not needed to pass this lesson.

## 3. Prerequisite diagnostic

Answer before reading further. Revise the relevant lesson if a concept is unfamiliar.

| Question | Expected answer (cover until attempted) |
|---|---|
| What does a CPU store do? | Updates addressed memory according to the instruction and access permissions; a cache may handle the operation. |
| In a 4 B block, which block and offset contain address 13? | 13 = 3×4+1; block 3, offset 1. |
| For four direct-mapped sets, which set/tag does block 5 use? | Set 1, tag 1. |
| Does a matching tag alone prove a hit? | No; the entry must be valid, and appropriate access conditions must be met. |
| Is an invalid entry a valid victim? | No. Filling an invalid entry does not evict a resident block. |
| Is ordinary DRAM durable storage? | No; ordinary DRAM depends on power. |

Refresh integer division, modulo, byte-value ranges 0–255, and the difference between a register value and a memory address. In this file `R16` means a read of byte address 16 (decimal); `W16=8` means a store of decimal value 8 to decimal byte address 16. Neither notation is an instruction to run on your computer.

## 4. Fundamental vocabulary and state

| Term | Meaning in this lesson |
|---|---|
| Store | A request to change addressed data |
| Load | A request to obtain addressed data |
| Next level | The lower level to which a cache forwards or writes data; not necessarily DRAM |
| Backing memory | The explicit 512 B lower-level byte array in model W |
| Fill | Fetch a memory block into a cache slot |
| Valid bit | Indicates that a slot holds a meaningful resident block |
| Dirty bit | Indicates that a resident WB line requires propagation; the contents may differ from backing |
| Clean line | Valid line without pending modification relative to backing in W |
| Eviction | Removal of a valid resident to make room for another block |
| Writeback | Propagation of modified data to a lower level |
| Write buffer | Temporary queue for outgoing writes; excluded from W |
| Invalidation | Mark a copy unusable; a protocol must preserve current dirty data as required |
| Ownership / write permission | Protocol-granted authority to modify a shared line |

A dirty line is not corrupt. It contains data that the cache is responsible for propagating when required. Even writing a byte with its existing value may set the dirty bit: our model does not compare old and new values to optimize away stores. Valid and dirty are different pieces of state. A valid clean line can be read; a valid dirty line can also be read. An invalid slot holds no usable block, regardless of leftover physical bits.

```text
Direct-mapped WB cache slot (conceptual, not physical layout)
+-------+-------+----------+-----------------------+
| valid | dirty | tag      | four data bytes       |
| 1 bit | 1 bit | 5 bits   | [d0][d1][d2][d3]     |
+-------+-------+----------+-----------------------+
                  identity    byte offset selects
```

The four data bytes count toward nominal data capacity. Tags and status bits do not. An actual cache may encode state differently, e.g. with coherence states rather than a separate dirty bit. In model W, a clean line exactly matches its backing block at each completed step because no other agent changes it.

## 5. Write propagation and allocation are two independent decisions

### 5.1 Write-through

On a hit, modify the cache bytes and send the store to the next level. In the ideal no-buffer model, both are current after each completed operation. Actual hardware may buffer outgoing writes: the store can complete from a processor's viewpoint before all downstream effects finish. A buffer may merge writes or cause stalls when full. Do not use the ideal ledger to infer exact completion timing.

```text
Write-through (store hit)
CPU store --> cached byte changed --> next-level write
                        cache copy    backing copy
```

Advantages include relatively straightforward propagation bookkeeping and no dirty writeback for a clean victim in W. Drawback: repeated stores can create repeated lower-level traffic. A next-level cache can itself be write-back, so writing through one level does not imply that DRAM is already updated.

### 5.2 Write-back

On a hit, update the selected bytes and mark the resident line dirty. Do not immediately send a lower-level write in W. Later, when a conflicting request needs that slot, preserve dirty data by writing the entire victim line back before replacing it. Real systems may propagate at other times, such as coherence intervention or explicit cache maintenance, and may queue a victim's data safely in a buffer; W models none of those mechanisms.

```text
Write-back (store hit)                 Later dirty replacement
CPU store --> cache [dirty = 1]        dirty victim --> next level
                 |                           then install new block
                 + no immediate write in W
```

Repeated changes may be combined into one writeback. But a whole-line transfer can contain bytes that were never changed. Dirty tracking, preserving the victim address, buffering and coherence all add complexity.

### 5.3 What to do when a store misses?

A read miss fills a line in all of our models. A store miss presents a choice:

- **Write-allocate:** fetch the target block, install it, then apply the byte store under the selected propagation policy. On a partial-line store, preserving neighboring bytes matters. Some actual systems optimize complete-line stores, but W always fills first.
- **No-write-allocate:** forward the missed store without installing that block; the currently resident slot, if any, remains unchanged in our variant. A later load of the missed block can still miss. On a hit, apply the chosen propagation policy normally.

```text
Store request -> valid matching block?
    yes -> modify cached byte -> WT forward / WB mark dirty
    no  -> allocation policy?
               WA  -> preserve dirty victim if any -> fill -> apply store
               NWA -> forward byte -> leave local cache unchanged
```

| Policy pair | Store hit | Store miss (teaching rule) |
|---|---|---|
| WT + WA | Update cache and backing | Fill, then update cache and backing |
| WT + NWA | Update cache and backing | Forward byte only |
| WB + WA | Update cache and mark dirty | Write back dirty victim if needed, fill, then mark dirty |
| WB + NWA | Update cache and mark dirty | Forward byte only; do not evict unrelated resident |

These are policy axes, not four claims about particular processor implementations. WB + WA and WT + NWA are common design combinations, but other pairs are possible. An allocation decision affects the hit/miss history; a propagation decision alone does not change placement in the simple model with identical allocation.

## 6. Canonical teaching model W — complete contract

W extends **D**, the direct-mapped geometry of M. It does not change the read-only model M used earlier. Reset both cache and backing memory before each comparison.

| Parameter | Value / assumption |
|---|---|
| Address width | 9-bit unsigned byte addresses, decimal 0–511 |
| Backing memory | 512 B, every byte initially 0 |
| Cache data capacity | 16 B (metadata excluded) |
| Line size L | 4 B |
| Associativity | One way; four sets |
| Initial cache | All invalid; no dirty residents |
| Operations | One-byte reads and stores; byte values 0–255 |
| Main comparison | WA for both WT and WB; read miss always fills |
| Fill payload | Exactly 4 B per fill |
| WT store | Exactly 1 B written to backing on each store |
| WB dirty eviction | Exactly 4 B written to backing per dirty victim |
| Clean eviction | No writeback |
| Excluded | Other cores, prefetch, write buffers, merging, final flush, timing, bus overhead, background traffic |
| Separate NWA variant | Forward 1 B on a store miss; no fill, no replacement |

All steps are completed sequentially. A hit/miss is counted once for the original request, not once for its internal fill. Backing memory is ordinary synthetic volatile memory, not disk. Do not automatically write dirty lines at the end of a trace. A line that remains dirty still has outstanding propagation. If comparing a different endpoint that requires all modifications in backing, explicitly specify a new model and count that additional work; it is not W.

### 6.1 Mapping recap

For address `a`, block `b = floor(a/4)`, offset `o = a mod 4`, set `i = b mod 4`, tag `t = floor(b/4)`. Here floor means integer rounding down, mod is the nonnegative remainder. The address is `(t×4+i)×4+o`. A slot holds one block, so its victim address is reconstructed from the **old** tag and selected set, not the requested tag.

```text
9-bit address: [ tag bits 8:4 ][ index bits 3:2 ][ offset bits 1:0 ]
block 0: addresses 0..3   -> set 0, tag 0
block 4: addresses 16..19 -> set 0, tag 1
block 1: addresses 4..7   -> set 1, tag 0
block 5: addresses 20..23 -> set 1, tag 1
```

For address 17, 17 = 4×4+1, block 4 and offset 1; 4 = 1×4+0, set 0 and tag 1. If the old tag is 0, the old resident is block `0×4+0=0`. The victim base is 0, not 16. Writeback using the new tag would overwrite the wrong memory region.

### 6.2 Operational rules for an independent ledger

1. Decode the request. Select set i. Inspect the valid bit and tag before doing anything else.
2. Record H for a valid match, M otherwise. Do not change this result after a fill.
3. On a miss that allocates (all reads or WA stores), record the previous valid resident as victim, if any. If WB and dirty, write the old four-byte data to its old backing range and count 4 B; otherwise count zero writeback bytes. Fetch target four bytes and install a valid clean line; count 4 B fill.
4. On an NWA store miss, change backing at the requested address only. Count 1 B write, no fill, no victim. The selected slot remains as it was. Finish the request.
5. On a read, return the selected cached byte. Do not alter dirty state. On a WT store, update the selected cached byte and its backing byte; count 1 B write. On a WB store, change the cached byte and mark dirty; no immediate write.
6. Record the full selected slot after the step, other slots unchanged, backing values, read value, fill/write bytes. Never assume a dirty line must be evicted merely because a later request misses in another set.

A useful invariant: the most recent logical byte value is in the matching resident if one exists; otherwise it is in backing. In W a dirty victim is written back before it disappears. This invariant explains why all correct policy variants return the same values for single-requester loads, even with different traffic and timing of backing updates.

## 7. Mathematical accounting — count first, then calculate

Let N be CPU data requests, H hits, M misses, F fills, E valid evictions, D dirty evictions (in this paragraph D is a count, not the D configuration name), S_w byte-store requests, U bypassed store misses and L line size in bytes. To avoid name collision with the set count, use `S_w` only for stores. In W with WA, F=M. An NWA variant has F=M−U. Every dirty eviction is a valid eviction, but not every eviction is dirty. The cache data capacity remains 16 B regardless of writes.

| Metric | Formula | Interpretation |
|---|---|---|
| Request conservation | N = H+M | One result per CPU request |
| Hit rate | H/N | Undefined for N=0 |
| Miss rate | M/N | Undefined for N=0 |
| Fill payload | F×L | B transferred into cache |
| WT write payload | S_w×1 B | All stores, including bypasses |
| WB write payload, WA | D×L | Dirty victims only |
| WB write payload, NWA variant | D×L + U×1 B | Dirty victims plus forwarded misses |
| Modeled payload total | Fill payload + write payload | Both directions, not bus time |
| WT outgoing write count | S_w | One per store under no merging |
| WB outgoing write count, WA | D | One per dirty line eviction |
| WB outgoing write count, NWA variant | D+U | Two kinds of write events |

Units check: `(fills) × (bytes/fill) = bytes`. Do not confuse number of requests with number of bytes. For WT + WA and WB + WA on the same trace, fill traffic is equal in W. The write byte comparison reduces to S_w versus 4D. If S_w > 4D, WB writes fewer bytes in this model; if S_w < 4D, WT writes fewer bytes; equality is possible. An unflushed dirty ending state must be disclosed. These comparisons are not latency, bandwidth or energy measurements. Actual transfer sizes may be bursts, include metadata or be merged; multiple levels may see different traffic.

## 8. Original roadmap worked trace — compare WT and WB fairly

Trace `R0, W0=7, W1=9, R16, R0` (all addresses and values decimal). Start both runs cold and zeroed. Steps 1–3 use block 0, set 0, tag 0. `R16` requests block 4, set 0, tag 1. Final `R0` needs block 0 again. Only set 0 is touched.

At step 1, R0 misses and fills four zero bytes. Steps 2 and 3 hit the same line; WB holds [7,9,0,0] dirty, WT has already written the first two bytes to backing. At step 4, the read of address 16 misses. In WB, block 0 must write back all four bytes to addresses 0–3 before its slot is reused; WT's victim is clean. Both fill block 4 and return 0. At step 5 both evict clean block 4, fill block 0 from backing and return 7.

The original compact comparison is reproduced below; backing values refer only to bytes 0 and 1.

| Step | H/M | D set 0 block after | WB dirty | WB backing [0,1] | WT backing [0,1] |
|---|---|---:|---|---|---|
| R0 | M | 0 | no | [0,0] | [0,0] |
| W0=7 | H | 0 | yes | [0,0] | [7,0] |
| W1=9 | H | 0 | yes | [0,0] | [7,9] |
| R16 | M | 4 | no | [7,9] | [7,9] |
| R0 | M | 0 | no | [7,9] | [7,9] |

The detailed ledgers below use `b` for resident block, C for clean and D for dirty; `invalid` is an empty slot. Arrays contain four decimal data bytes in increasing address order. b/i/t/o means requested block/set/tag/offset. The watched backing pair is explicitly [address 0,address 1]. The other three slots stay invalid. These are expected calculations, not observed hardware output.

### 8.1 Write-back + write-allocate

| # / request | b / i / t / o | H/M | Selected slot before → after | Victim | Backing watched bytes after | Read value | Fill B | Write B |
|---|---|---|---|---|---|---:|---:|---:|
| 1 / `R0` | 0 / 0 / 0 / 0 | M | invalid → b0 [0,0,0,0] C | — | [0,0] | 0 | 4 | 0 |
| 2 / `W0=7` | 0 / 0 / 0 / 0 | H | b0 [0,0,0,0] C → b0 [7,0,0,0] D | — | [0,0] | — | 0 | 0 |
| 3 / `W1=9` | 0 / 0 / 0 / 1 | H | b0 [7,0,0,0] D → b0 [7,9,0,0] D | — | [0,0] | — | 0 | 0 |
| 4 / `R16` | 4 / 0 / 1 / 0 | M | b0 [7,9,0,0] D → b4 [0,0,0,0] C | b0 D | [7,9] | 0 | 4 | 4 |
| 5 / `R0` | 0 / 0 / 0 / 0 | M | b4 [0,0,0,0] C → b0 [7,9,0,0] C | b4 C | [7,9] | 7 | 4 | 0 |

Result: `M H H M M`; 2 hits / 5 requests; 3 misses; 2 valid evictions (1 dirty); 12 B fills + 4 B writes = 16 B modeled payload traffic. Final residents: set 0: b0 [7,9,0,0] C; set 1: invalid; set 2: invalid; set 3: invalid.

### 8.2 Write-through + write-allocate

| # / request | b / i / t / o | H/M | Selected slot before → after | Victim | Backing watched bytes after | Read value | Fill B | Write B |
|---|---|---|---|---|---|---:|---:|---:|
| 1 / `R0` | 0 / 0 / 0 / 0 | M | invalid → b0 [0,0,0,0] C | — | [0,0] | 0 | 4 | 0 |
| 2 / `W0=7` | 0 / 0 / 0 / 0 | H | b0 [0,0,0,0] C → b0 [7,0,0,0] C | — | [7,0] | — | 0 | 1 |
| 3 / `W1=9` | 0 / 0 / 0 / 1 | H | b0 [7,0,0,0] C → b0 [7,9,0,0] C | — | [7,9] | — | 0 | 1 |
| 4 / `R16` | 4 / 0 / 1 / 0 | M | b0 [7,9,0,0] C → b4 [0,0,0,0] C | b0 C | [7,9] | 0 | 4 | 0 |
| 5 / `R0` | 0 / 0 / 0 / 0 | M | b4 [0,0,0,0] C → b0 [7,9,0,0] C | b4 C | [7,9] | 7 | 4 | 0 |

Result: `M H H M M`; 2 hits / 5 requests; 3 misses; 2 valid evictions (0 dirty); 12 B fills + 2 B writes = 14 B modeled payload traffic. Final residents: set 0: b0 [7,9,0,0] C; set 1: invalid; set 2: invalid; set 3: invalid.

### 8.3 Explain the results

Both have 2/5 = 40% hits and 3/5 = 60% misses; both fetch 3×4 = 12 B. WB has one dirty writeback (4 B), WT has two byte writes (2 B). WB total = 16 B, WT total = 14 B. There are two valid evictions in each run, but only one WB victim is dirty. Both end with a clean block 0 and no outstanding dirty lines. WT is smaller by 2 B in this narrow accounting, while WB sends one rather than two outgoing writes. Neither fact alone establishes performance. This is the key counterexample to a universal claim that write-back always transfers fewer bytes.

```text
After W1=9 (step 3)
WB slot 0: block 0, [7 9 0 0], dirty     backing 0..3: [0 0 0 0]
WT slot 0: block 0, [7 9 0 0], clean     backing 0..3: [7 9 0 0]

After R16 (step 4)
WB slot 0: block 4, [0 0 0 0], clean     backing 0..3: [7 9 0 0]
WT slot 0: block 4, [0 0 0 0], clean     backing 0..3: [7 9 0 0]
```

## 9. Worked policy variants and boundary cases

### 9.1 Original second WB trace

`R4, W4=5, R20, R4`. Watch backing addresses 4 and 5. Both blocks 1 and 5 map to set 1. Other sets remain invalid.

| # / request | b / i / t / o | H/M | Selected slot before → after | Victim | Backing watched bytes after | Read value | Fill B | Write B |
|---|---|---|---|---|---|---:|---:|---:|
| 1 / `R4` | 1 / 1 / 0 / 0 | M | invalid → b1 [0,0,0,0] C | — | [0,0] | 0 | 4 | 0 |
| 2 / `W4=5` | 1 / 1 / 0 / 0 | H | b1 [0,0,0,0] C → b1 [5,0,0,0] D | — | [0,0] | — | 0 | 0 |
| 3 / `R20` | 5 / 1 / 1 / 0 | M | b1 [5,0,0,0] D → b5 [0,0,0,0] C | b1 D | [5,0] | 0 | 4 | 4 |
| 4 / `R4` | 1 / 1 / 0 / 0 | M | b5 [0,0,0,0] C → b1 [5,0,0,0] C | b5 C | [5,0] | 5 | 4 | 0 |

Result: `M H M M`; 1 hits / 4 requests; 3 misses; 2 valid evictions (1 dirty); 12 B fills + 4 B writes = 16 B modeled payload traffic. Final residents: set 0: invalid; set 1: b1 [5,0,0,0] C; set 2: invalid; set 3: invalid.

The dirty block 1 is written once, at R20; R4 returns 5 on the final miss. The backing byte becomes 5 only when the dirty victim is propagated. The clean replacement at final R4 does not write back.

### 9.2 Original allocation comparison

Compare the cold trace `W8=3,R8` under the two allocation choices. Hold propagation policy fixed as WB. Watch addresses 8 and 9.

**WB + WA:**

| # / request | b / i / t / o | H/M | Selected slot before → after | Victim | Backing watched bytes after | Read value | Fill B | Write B |
|---|---|---|---|---|---|---:|---:|---:|
| 1 / `W8=3` | 2 / 2 / 0 / 0 | M | invalid → b2 [3,0,0,0] D | — | [0,0] | — | 4 | 0 |
| 2 / `R8` | 2 / 2 / 0 / 0 | H | b2 [3,0,0,0] D → b2 [3,0,0,0] D | — | [0,0] | 3 | 0 | 0 |

Result: `M H`; 1 hits / 2 requests; 1 misses; 0 valid evictions (0 dirty); 4 B fills + 0 B writes = 4 B modeled payload traffic. Final residents: set 0: invalid; set 1: invalid; set 2: b2 [3,0,0,0] D; set 3: invalid.

**WB + NWA:**

| # / request | b / i / t / o | H/M | Selected slot before → after | Victim | Backing watched bytes after | Read value | Fill B | Write B |
|---|---|---|---|---|---|---:|---:|---:|
| 1 / `W8=3` | 2 / 2 / 0 / 0 | M | invalid → invalid | — | [3,0] | — | 0 | 1 |
| 2 / `R8` | 2 / 2 / 0 / 0 | M | invalid → b2 [3,0,0,0] C | — | [3,0] | 3 | 4 | 0 |

Result: `M M`; 0 hits / 2 requests; 2 misses; 0 valid evictions (0 dirty); 4 B fills + 1 B writes = 5 B modeled payload traffic. Final residents: set 0: invalid; set 1: invalid; set 2: b2 [3,0,0,0] C; set 3: invalid.

WA produces M,H; NWA produces M,M. Both return 3. WA's backing byte is still zero because its final line is dirty; NWA forwards the write and the read fetches current backing. Both fill 4 B in this particular trace; NWA writes 1 B, WA writes 0 B during the measured interval. Under WT + WA, the same trace produces M,H, 4 B fill and 1 B write, ending clean; under WT + NWA it produces M,M, 4 B fill and 1 B write, ending clean. This comparison demonstrates that propagation and allocation are different choices.

### 9.3 Repeated stores can favor WB

For `W0=1,W0=2,W0=3,W0=4,W0=5,W0=6,R16` with WA, the first write misses and fills; the next five stores hit; final R16 misses and displaces the modified line. WT sends six 1 B writes, WB sends one 4 B write. Both fill 8 B and end clean. In this model WT totals 14 B, WB totals 12 B. The resulting backing byte 0 is 6 in both. Actual hardware might merge writes, so the result is not a universal performance comparison.

### 9.4 Pending dirty state, clean eviction and identical-value store

For `W0=8,R0` (WB + WA), H/M is M,H, fill 4 B, write 0 B. R0 returns 8, backing[0] is still 0 and the line is dirty at the endpoint. It would be misleading to say the update has reached backing. For `W0=0,R16`, W marks the line dirty even though the value is unchanged; the subsequent eviction writes 4 B. A dirty bit is a conservative propagation obligation, not a proof of a numerically different byte. For `R0,R16` under either WA policy, both miss, fill 8 B and write 0 B because the victim is clean.

### 9.5 Different sets and the upper boundary

`W0=5,W4=6,R16,R4` (WB + WA) touches sets 0 and 1. R16 evicts dirty block 0; it does not evict block 1. Final R4 hits and returns 6 even though backing[4] is still 0. Totals: M,M,M,H; 12 B fills, 4 B writes; block 1 remains dirty. The largest address 511 is block 127, set 3, tag 31, offset 3. `W511=255,R15,R511` is M,M,M: both blocks map to set 3, and R15 writes back old block 127 (addresses 508–511). Final read returns 255. Fills 12 B, writes 4 B. No out-of-bounds access is implied; every request is exactly one byte.

## 10. Cache coherence — multiple copies of shared memory

W has one requester and no other caches. Do not introduce coherence traffic into its ledger. Now consider a separate conceptual system with two cores, each with its own cache, ordinary coherent shared memory, and a single location X initially 0. Assume the accesses are appropriately ordered by synchronization, no other writer, and that the simplified invalidation protocol completes each action before the next. Both cores first read X=0. Without a mechanism to coordinate copies, A might change its cache to 1 while B keeps reading its old copy 0. That is the stale-copy problem.

A write-invalidate coherence protocol grants the writer permission and makes conflicting copies unusable. This is not a physical deletion of the other cache's data bits; its old copy is no longer valid for supplying X. On B's later ordered read, the memory system obtains current data, possibly from A or a shared lower cache. It need not read stale DRAM. The purpose is agreement about writes to a location, not simultaneous identical physical contents in every storage tier.

```text
(1) Both read X = 0
  Core A cache [X=0 valid]       Core B cache [X=0 valid]
                  \              /
                   shared memory X=0

(2) A obtains write permission; B's copy is invalidated
  Core A cache [X=1 current] ---> Core B cache [invalid]
                   shared backing X may still be 0

(3) B reads X after synchronization, no intervening writer
  Core A or coherent lower level --> B receives X=1
```

| Step | A's cached X | B's cached X | Permitted result under declared sequence |
|---|---|---|---|
| Both read X | 0, valid | 0, valid | Each read gets 0 |
| A writes X=1 | 1, current | Invalid | B cannot use its old 0 copy |
| B reads X after synchronization | Protocol-dependent state | 1, current | B gets 1 |

The third step does not prescribe exact permission states, backing update time or bus messages. Different coherent systems can use snooping (agents observe relevant coherence transactions), directories (metadata identifies where copies may reside), or other interconnect designs. A protocol often operates on whole lines even when a store changes one byte. A dirty cache may supply updated bytes without first making DRAM current. A cache cannot simply discard the only current dirty copy without transferring responsibility or preserving the data. The exact MESI protocol (Modified, Exclusive, Shared, Invalid) and its variants are deferred; the illustration does not specify a complete protocol.

### 10.1 False sharing intuition

Imagine two counters X and Y placed in different bytes of the same coherent line. Core A updates X, core B updates Y. The variables are logically separate, but ownership may move at line granularity. Each writer can cause invalidations of the other's line, creating traffic even without true data sharing. This is called false sharing. Whether it matters depends on actual layout, protocol, workload and measurements. A padded layout can sometimes reduce it but consumes memory; alignment and padding are taught in lesson 11. No benchmark or hardware adjustment is needed here.

## 11. Coherence, memory consistency, synchronization and durability

| Concept | Question answered | Not guaranteed by it alone |
|---|---|---|
| Write policy | When does a cache propagate modified data? | Correct coordination of multiple agents |
| Coherence | How are writes/reads to an individual location serialized and copies coordinated? | A single universal order of operations across all locations |
| Memory consistency model | Which orderings and values of memory operations may be observed? | Correctness of arbitrary unsynchronized code |
| Software synchronization | How do cooperating threads establish ordering or protect shared updates? | Power-loss durability |
| Durability | Which accepted updates survive a defined failure? | Correct concurrent coordination |

A two-location example explains why coherence is insufficient. Suppose A writes data X=42 and then a flag Y=1. B reads Y then X. A programmer wants seeing Y=1 to imply seeing X=42. Coherence handles the values of X and Y individually; it does not by itself provide the cross-location ordering required by this message-passing pattern. The ISA and programming language define allowed observations, and software must use the appropriate synchronization primitives. Do not assert that any particular unsynchronized outcome is allowed on every CPU, or model real language data races with this paper example. Correct synchronization will be taught later. A lock or atomic operation has a defined contract, not a generic magic cache flush.

Sequential consistency is a stronger conceptual ordering property: operations appear in a single order consistent with each participant's program order. Modern architectures may provide other ordering rules. Coherence alone does not imply sequential consistency. Nor does coherence make compound operations atomic: a read, calculation and store are separate unless a specified mechanism makes the combined operation indivisible. If two workers independently read counter 0 then compute 1 and store 1, the final result can be 1 in a conceptual interleaving despite coherent writes; a correct synchronization scheme is needed to implement increment safely. This is not executable concurrency code or a claim about a particular language's race semantics.

Finally, ordinary SRAM/DRAM are volatile. A store becoming visible to another core, a line becoming clean relative to a lower cache or a WB eviction reaching DRAM does not establish crash durability on persistent media. Revisit lesson 03's application-buffer-storage contract. CPU cache writeback is different from filesystem writeback, database log durability and backup. Persistent-memory platforms have specific contracts not covered here.

## 12. Engineering trade-offs and downstream relevance

| Decision | Potential benefit | Cost or limitation |
|---|---|---|
| WT | Downstream updates are propagated per store | Repeated stores can create traffic; buffers may fill |
| WB | Amortize repeated updates and reduce outgoing write count | Dirty tracking, victim transfer and protocol complexity; byte savings not universal |
| WA | Retain neighboring data for later access | Fill traffic and possible displacement on streaming stores |
| NWA | Avoid filling for some streaming writes | Subsequent accesses may miss; bypass still writes downstream |
| Coherence | Shared-memory programmability and current-data forwarding | Ownership messages, invalidations and scalability cost |
| Separate frequently written shared objects | Can reduce false sharing | Memory overhead, layout dependency, need measurement |

In software engineering, understand shared state and race prevention before attempting performance optimizations. In data engineering, distinguish an in-memory mutation from a durable checkpoint, and use the storage system's acknowledgement semantics. In backend systems, a hardware cache is not a distributed application cache; a service cache may require explicit invalidation policies with completely different failure and consistency contracts. In ML preprocessing, repeated updates to adjacent array elements may exploit locality or cause false sharing if threads share a line; actual layout and workload matter. In AI infrastructure, memory traffic competes for bandwidth, but a cache hit rate cannot establish tokens/s, GPU performance or inference cost. GPU-specific memory hierarchy, profiling and synchronization are deferred. In MLOps, a model parameter updated in RAM does not become a recoverable model checkpoint without a persistence procedure. Distinguish the location, data ownership, traffic metric and failure model whenever reviewing a design.

## 13. Guided practical activity — paper-card write ledger

**Purpose:** execute W by hand independently of the worked table, preserving data values and propagation evidence. Required tools: paper or a local blank worksheet, pencil and optionally a calculator; no coding. Limit to the supplied five requests; draw four slots and only backing blocks touched. The other bytes are implicitly zero. Never run the notation as a shell command or access arbitrary addresses on a real system. Do not change cache or firmware settings, intentionally cut power, exhaust memory or run stress tests. Stop if any external tool requests privileges; use this paper route instead. Evidence must exclude identifiers and confidential information.

Use `R5, W5=11, W6=12, R21, R6`. All decimal. Reset backing and slots before each run. Watch backing 5,6,21,22. First predict the full H/M sequence, return values, victims and totals. Then make physical cards (or drawn movable tokens) with block number, tag, four bytes, valid and dirty states. Execute separately for WB+WA and WT+WA, using the steps in Section 6.2, without looking at the worked answer. Preserve the original prediction even if wrong.

| Step/request | b,i,t,o | H/M | Slot before | Victim/dirty | Slot after | Backing watched before → after | Read | Fill B | Write B |
|---|---|---|---|---|---|---|---|---:|---:|
| 1 R5 | | | | | | | | | |
| 2 W5=11 | | | | | | | | | |
| 3 W6=12 | | | | | | | | | |
| 4 R21 | | | | | | | | | |
| 5 R6 | | | | | | | | | |

Duplicate the table for the second policy. Keep a separate diagram of all four slots, even if only one changes. After every step reconstruct the resident block base from tag/set, then compare the selected byte using the offset. Independently keep a simple logical-memory list of the latest written value at each address. It should match every returned read; it is not the same as the backing ledger. Sum fill and write counts from the actual recorded rows and compare with the formulas in Section 7.

**Expected reference (open only after executing):** watched pair [5,6] changes to [11,12] at R21 for WB and progressively on the two stores for WT. Both final R6 reads 12. The other watched bytes stay zero. The following two ledgers are calculated keys, not learner observations.

| # / request | b / i / t / o | H/M | Selected slot before → after | Victim | Backing watched bytes after | Read value | Fill B | Write B |
|---|---|---|---|---|---|---:|---:|---:|
| 1 / `R5` | 1 / 1 / 0 / 1 | M | invalid → b1 [0,0,0,0] C | — | [0,0,0,0] | 0 | 4 | 0 |
| 2 / `W5=11` | 1 / 1 / 0 / 1 | H | b1 [0,0,0,0] C → b1 [0,11,0,0] D | — | [0,0,0,0] | — | 0 | 0 |
| 3 / `W6=12` | 1 / 1 / 0 / 2 | H | b1 [0,11,0,0] D → b1 [0,11,12,0] D | — | [0,0,0,0] | — | 0 | 0 |
| 4 / `R21` | 5 / 1 / 1 / 1 | M | b1 [0,11,12,0] D → b5 [0,0,0,0] C | b1 D | [11,12,0,0] | 0 | 4 | 4 |
| 5 / `R6` | 1 / 1 / 0 / 2 | M | b5 [0,0,0,0] C → b1 [0,11,12,0] C | b5 C | [11,12,0,0] | 12 | 4 | 0 |

Result: `M H H M M`; 2 hits / 5 requests; 3 misses; 2 valid evictions (1 dirty); 12 B fills + 4 B writes = 16 B modeled payload traffic. Final residents: set 0: invalid; set 1: b1 [0,11,12,0] C; set 2: invalid; set 3: invalid.

| # / request | b / i / t / o | H/M | Selected slot before → after | Victim | Backing watched bytes after | Read value | Fill B | Write B |
|---|---|---|---|---|---|---:|---:|---:|
| 1 / `R5` | 1 / 1 / 0 / 1 | M | invalid → b1 [0,0,0,0] C | — | [0,0,0,0] | 0 | 4 | 0 |
| 2 / `W5=11` | 1 / 1 / 0 / 1 | H | b1 [0,0,0,0] C → b1 [0,11,0,0] C | — | [11,0,0,0] | — | 0 | 1 |
| 3 / `W6=12` | 1 / 1 / 0 / 2 | H | b1 [0,11,0,0] C → b1 [0,11,12,0] C | — | [11,12,0,0] | — | 0 | 1 |
| 4 / `R21` | 5 / 1 / 1 / 1 | M | b1 [0,11,12,0] C → b5 [0,0,0,0] C | b1 C | [11,12,0,0] | 0 | 4 | 0 |
| 5 / `R6` | 1 / 1 / 0 / 2 | M | b5 [0,0,0,0] C → b1 [0,11,12,0] C | b5 C | [11,12,0,0] | 12 | 4 | 0 |

Result: `M H H M M`; 2 hits / 5 requests; 3 misses; 2 valid evictions (0 dirty); 12 B fills + 2 B writes = 14 B modeled payload traffic. Final residents: set 0: invalid; set 1: b1 [0,11,12,0] C; set 2: invalid; set 3: invalid.

**Evidence:** record model W version 1.0, policy/allocate choice, input, timestamp, prediction, actual paper-card transitions, calculated reference, discrepancy and correction in the learning-notes workbook. A genuinely executed paper-card activity is operational evidence; copying this key is not. A paper observation is not a hardware observation or an interactive simulator result. If a result differs, stop at the first divergent step, check mapping/validity/victim base, correct the rule and execute a fresh variation (different addresses and values). Never overwrite the initial attempt. This is a guided exercise, not the assessed project or proof of module mastery.

## 14. Common mistakes and systematic troubleshooting

| Symptom / mistaken claim | Diagnostic and correction |
|---|---|
| Store miss counted as hit after fill | Determine the result before allocation. Internal fill does not change original H/M. |
| WB writeback counted on every store | Update cached bytes and dirty state, not backing, until a modeled dirty eviction. |
| Dirty victim written to new address | Reconstruct old block using old tag and selected set. |
| Every miss evicts something | A fill into an invalid slot has no valid victim; NWA miss may bypass. |
| Every eviction writes 4 B | Only a dirty WB victim does in W. |
| Read of dirty line clears dirty | Reads do not propagate modifications or clear dirty state in W. |
| Dirty data means corruption | Dirty records a propagation obligation. |
| WB means write-allocate | Allocation and propagation decisions are separate. |
| Backing always contains latest data | Current values can reside in dirty lines; keep distinct logical/backing records. |
| More writes means more bytes | Multiply by actual modeled transfer size. |
| End of trace flushes cache | No final flush in W; record dirty endpoints. |
| Coherence means all caches always equal | Invalid copies are unusable; current data may live in one cache. |
| Coherence guarantees correct concurrent increment | Correctness also requires atomicity/ordering/synchronization. |
| Cache writeback is durable file save | Different layers and failure guarantees. |

A disciplined debug order: validate input domain; declare geometry and policy; calculate block/set/tag/offset; inspect pre-state; identify hit/miss; classify victim; propagate old dirty data using its old address; fill if needed; apply the current operation; check data and counts; compare independent reference; document discrepancy. Never infer real hardware behavior from a disagreement with a paper answer.

## 15. Independent practice questions

Attempt these without the key. Declare policy, initial state and unit in each numerical answer. For every trace, show the selected slot before/after, dirty flag, victim, backing and read result. All traces use W unless a variant is explicitly stated. Preserve the initial work and independently check it.

1. Define WT and WB in your own words. What does a write buffer change about the ideal WT description?
2. Define WA and NWA. Are they the same decision as WT and WB?
3. Explain valid versus dirty; can a dirty line be read? Does a same-value store necessarily stay clean in W?
4. Decode address 17 into b/i/t/o, and reconstruct the old victim base if the set holds tag 0.
5. State the backing and cached byte after `W0=8,R0` under WB+WA. Include hit/miss sequence, returned value and traffic.
6. Trace `R4,W4=5,R20,R4` under WB+WA. Identify the dirty victim and last returned value.
7. Compare cold `W8=3,R8` under WT+WA and WT+NWA. Give H/M, fill and write bytes.
8. Compare the same trace under WB+WA and WB+NWA, including final dirty status and backing byte 8.
9. Trace `W0=1,W0=2,W0=3,W0=4,W0=5,W0=6,R16` under WB+WA and WT+WA. Compare byte volume, outgoing write events and endpoint.
10. In WB+WA, `W0=0,R16`: does the victim need writeback in this model? Explain.
11. Trace `W0=5,W4=6,R16,R4` under WB+WA. Which backing byte is still outdated, and why does R4 return 6?
12. Trace `W511=255,R15,R511` under WB+WA. Include the dirty victim's full backing address range.
13. If 10 requests include 4 fills, 3 dirty evictions, 6 stores and one bypassed store miss under WB+NWA, find misses, hits, hit rate, modeled payload bytes. Is this possible with a cold four-slot cache? Explain any inconsistency rather than force the answer.
14. Explain why an invalid entry with a matching tag cannot produce a hit and why an NWA miss may leave a valid unrelated entry unchanged.
15. Draw the two-core invalidation sequence for X=0, both read, A writes 1, B reads after synchronization. Can B obtain current data from a cache rather than DRAM?
16. Explain why coherence does not establish the desired order of X data and Y flag in a message-passing scenario. What extra contract is required?
17. Explain the risk of false sharing and one trade-off of changing layout. Why is the explanation not a benchmark result?
18. A teammate says WB wrote back a line to DRAM, so the model checkpoint is safe after power loss. Diagnose the misunderstanding; contrast durability and backups.

## 16. Worked answers and independent verification

Open only after the independent attempt. These are reference answers. If read before solving, generate fresh variations and use those for independent evidence.

1. WT propagates each store to the next level as well as updating a resident copy; WB modifies the cache and propagates dirty contents when required. A buffer decouples sending from completion and may merge traffic. W excludes buffers.
2. WA fills on a store miss; NWA forwards the missed store without filling. These choices are independent of when a resident store propagates.
3. Valid means usable resident identity; dirty means pending propagation obligation. A valid dirty line is readable. W marks every WB store to a resident line dirty even if its value did not change.
4. 17 = 4×4+1, b=4, o=1; 4=1×4+0, i=0,t=1. Old tag 0, set 0: old block 0, base 0. Do not write old data to base 16.
5. M,H; R0=8, cached [8,0,0,0] dirty, backing[0]=0. 4 B fill, 0 B write; one dirty endpoint, no victim.
6. M,H,M,M; at R20 victim b1 dirty, write addresses 4–7. Final R4 reads 5. 12 B fills, 4 B writes. See Section 9.1 after checking your own table.
7. WA: M,H; NWA: M,M. Both read 3, both fill 4 B and write 1 B; both end with a clean block 2. In NWA first store does not fill, second request does.
8. WA: M,H; fills 4 B, writes 0 B, block 2 dirty, backing[8]=0. NWA: M,M, fills 4 B, writes 1 B, block 2 clean, backing[8]=3. Both read 3. See Section 9.2.
9. M,H,H,H,H,H,M for both, fills 8 B, one valid victim. WT writes 6 B in 6 outgoing writes; WB writes 4 B in 1 outgoing write. Final backing[0]=6, resident block 4 clean. Totals 14 and 12 B respectively. No ending dirty state.
10. Yes. W marks the store dirty despite its value matching backing. M,M; fills 8 B, writes 4 B, one dirty eviction. Real implementations may optimize differently.
11. M,M,M,H; set 0 block 0 dirty is evicted at R16; set 1 block 1 remains dirty. Backing[0]=5, backing[4]=0, R4 reads cached 6. Fill 12 B, write 4 B. Only one valid eviction.
12. M,M,M; address 511 has b127,i3,t31,o3. R15 has b3,i3,t0,o3. First eviction writes block 127 to addresses 508–511, last R511 returns 255. Final cache block 127 clean. Fill 12 B, write 4 B.
13. Algebraically F=M−U, so M=5, H=5, hit rate 50%. Fills 16 B, WB writes 3×4+1=13 B; total 29 B. The counts are feasible in a cold direct-mapped four-slot cache if all four fills target one set and the first three residents become dirty before replacement. Example: `W0=1,W16=2,W32=3,W48=4` cannot serve as the four allocating fills in NWA because cold stores bypass. Instead, use `R0,W0=1,R16,W16=2,R32,W32=3,R48,W48=4,W48=5,W64=6`: four read fills, five store hits, one bypass; the first three victims dirty, last line dirty. This gives the requested counts. The exercise deliberately checks feasibility rather than assuming four cold fills must occupy four different sets.
14. Validity is a required condition. Bypass does not install the missed target, so it need not remove any resident. This is separate from WB or WT hit behavior.
15. Draw both caches holding X=0, then A receiving write permission and B invalidated, then B's ordered read obtaining 1. Current data can be supplied by a coherent cache; backing might not yet contain 1. Exact protocol states not specified.
16. Per-location serialization does not establish the cross-location relation between X and Y. Use synchronization with the ordering contract of the ISA and language. Do not assume a specific outcome of an unsynchronized real program.
17. Separate variables in the same line may compete for ownership and trigger invalidations. Separating frequently written objects can reduce that traffic at the cost of extra space. Confirm with actual layout, workload and appropriate measurement later.
18. DRAM is volatile. Cache propagation is not persistence. A recoverable checkpoint requires a storage/durability contract covering the relevant failure and an independently recoverable backup where needed. A copy in the same failing device is not adequate protection against that device failing.

## 17. Fresh mastery assessment — independent gate

Complete both ledgers from cold with 512 B zero backing, four invalid 4 B lines, one-byte requests, no buffers or final flush. Write the full state of the selected slot, all relevant backing values, hit/miss, valid/dirty status, victim and old base, read values, fill/write bytes after each step. Keep other slots unchanged. Declare the policy explicitly. Do not consult the answer section until your evidence is preserved.

**M1 — WB + WA:** `W12=4, R13, W13=6, R28, W29=9, R12, R29`. Watch addresses 12,13,28,29. This checks write misses, partial-line data preservation, consecutive dirty replacements, clean replacement and reloaded data. Explain whether a dirty line remains.

**M2 — WT + WA:** `W9=2, R8, W10=3, R24, W24=7, R9`. Watch 8,9,10,24. Explain why none of the valid victims needs a dirty writeback.

**M3 — Allocation reasoning (additional transfer check):** compare WB+WA and WB+NWA for `R0,W16=8,R0,R16`. Explain the difference in victim history and final read results. Do not use the optional case as a substitute for either mandatory ledger.

**M4 — Explain independently:** draw the write-through and write-back paths and the write-miss choice. Then draw the two-core X example with a different initial value and store value. Explain (i) write policy, (ii) coherence, (iii) memory ordering in plain language. Explain why correct synchronization and crash durability are separate. Include one trade-off of WT versus WB, one of WA versus NWA, and one coherence limitation. No actual multicore experiment required.

### Mastery reference — keep closed until attempt is complete

M1 — watched addresses [12,13,28,29]:

| # / request | b / i / t / o | H/M | Selected slot before → after | Victim | Backing watched bytes after | Read value | Fill B | Write B |
|---|---|---|---|---|---|---:|---:|---:|
| 1 / `W12=4` | 3 / 3 / 0 / 0 | M | invalid → b3 [4,0,0,0] D | — | [0,0,0,0] | — | 4 | 0 |
| 2 / `R13` | 3 / 3 / 0 / 1 | H | b3 [4,0,0,0] D → b3 [4,0,0,0] D | — | [0,0,0,0] | 0 | 0 | 0 |
| 3 / `W13=6` | 3 / 3 / 0 / 1 | H | b3 [4,0,0,0] D → b3 [4,6,0,0] D | — | [0,0,0,0] | — | 0 | 0 |
| 4 / `R28` | 7 / 3 / 1 / 0 | M | b3 [4,6,0,0] D → b7 [0,0,0,0] C | b3 D | [4,6,0,0] | 0 | 4 | 4 |
| 5 / `W29=9` | 7 / 3 / 1 / 1 | H | b7 [0,0,0,0] C → b7 [0,9,0,0] D | — | [4,6,0,0] | — | 0 | 0 |
| 6 / `R12` | 3 / 3 / 0 / 0 | M | b7 [0,9,0,0] D → b3 [4,6,0,0] C | b7 D | [4,6,0,9] | 4 | 4 | 4 |
| 7 / `R29` | 7 / 3 / 1 / 1 | M | b3 [4,6,0,0] C → b7 [0,9,0,0] C | b3 C | [4,6,0,9] | 9 | 4 | 0 |

Result: `M H H M H M M`; 3 hits / 7 requests; 4 misses; 3 valid evictions (2 dirty); 16 B fills + 8 B writes = 24 B modeled payload traffic. Final residents: set 0: invalid; set 1: invalid; set 2: invalid; set 3: b7 [0,9,0,0] C.

M2 — watched addresses [8,9,10,24]:

| # / request | b / i / t / o | H/M | Selected slot before → after | Victim | Backing watched bytes after | Read value | Fill B | Write B |
|---|---|---|---|---|---|---:|---:|---:|
| 1 / `W9=2` | 2 / 2 / 0 / 1 | M | invalid → b2 [0,2,0,0] C | — | [0,2,0,0] | — | 4 | 1 |
| 2 / `R8` | 2 / 2 / 0 / 0 | H | b2 [0,2,0,0] C → b2 [0,2,0,0] C | — | [0,2,0,0] | 0 | 0 | 0 |
| 3 / `W10=3` | 2 / 2 / 0 / 2 | H | b2 [0,2,0,0] C → b2 [0,2,3,0] C | — | [0,2,3,0] | — | 0 | 1 |
| 4 / `R24` | 6 / 2 / 1 / 0 | M | b2 [0,2,3,0] C → b6 [0,0,0,0] C | b2 C | [0,2,3,0] | 0 | 4 | 0 |
| 5 / `W24=7` | 6 / 2 / 1 / 0 | H | b6 [0,0,0,0] C → b6 [7,0,0,0] C | — | [0,2,3,7] | — | 0 | 1 |
| 6 / `R9` | 2 / 2 / 0 / 1 | M | b6 [7,0,0,0] C → b2 [0,2,3,0] C | b6 C | [0,2,3,7] | 2 | 4 | 0 |

Result: `M H H M H M`; 3 hits / 6 requests; 3 misses; 2 valid evictions (0 dirty); 12 B fills + 3 B writes = 15 B modeled payload traffic. Final residents: set 0: invalid; set 1: invalid; set 2: b2 [0,2,3,0] C; set 3: invalid.

M3 — watched addresses [0,16]. WA:

| # / request | b / i / t / o | H/M | Selected slot before → after | Victim | Backing watched bytes after | Read value | Fill B | Write B |
|---|---|---|---|---|---|---:|---:|---:|
| 1 / `R0` | 0 / 0 / 0 / 0 | M | invalid → b0 [0,0,0,0] C | — | [0,0] | 0 | 4 | 0 |
| 2 / `W16=8` | 4 / 0 / 1 / 0 | M | b0 [0,0,0,0] C → b4 [8,0,0,0] D | b0 C | [0,0] | — | 4 | 0 |
| 3 / `R0` | 0 / 0 / 0 / 0 | M | b4 [8,0,0,0] D → b0 [0,0,0,0] C | b4 D | [0,8] | 0 | 4 | 4 |
| 4 / `R16` | 4 / 0 / 1 / 0 | M | b0 [0,0,0,0] C → b4 [8,0,0,0] C | b0 C | [0,8] | 8 | 4 | 0 |

Result: `M M M M`; 0 hits / 4 requests; 4 misses; 3 valid evictions (1 dirty); 16 B fills + 4 B writes = 20 B modeled payload traffic. Final residents: set 0: b4 [8,0,0,0] C; set 1: invalid; set 2: invalid; set 3: invalid.

NWA:

| # / request | b / i / t / o | H/M | Selected slot before → after | Victim | Backing watched bytes after | Read value | Fill B | Write B |
|---|---|---|---|---|---|---:|---:|---:|
| 1 / `R0` | 0 / 0 / 0 / 0 | M | invalid → b0 [0,0,0,0] C | — | [0,0] | 0 | 4 | 0 |
| 2 / `W16=8` | 4 / 0 / 1 / 0 | M | b0 [0,0,0,0] C → b0 [0,0,0,0] C | — | [0,8] | — | 0 | 1 |
| 3 / `R0` | 0 / 0 / 0 / 0 | H | b0 [0,0,0,0] C → b0 [0,0,0,0] C | — | [0,8] | 0 | 0 | 0 |
| 4 / `R16` | 4 / 0 / 1 / 0 | M | b0 [0,0,0,0] C → b4 [8,0,0,0] C | b0 C | [0,8] | 8 | 4 | 0 |

Result: `M M H M`; 1 hits / 4 requests; 3 misses; 1 valid evictions (0 dirty); 8 B fills + 1 B writes = 9 B modeled payload traffic. Final residents: set 0: b4 [8,0,0,0] C; set 1: invalid; set 2: invalid; set 3: invalid.

Both M3 runs return 0 for the third request R0 and 8 for final R16. With WA the store evicts a clean block and installs a dirty block 4; the next read of block 0 writes that dirty victim back. With NWA the store bypasses, leaving block 0 resident; the third request hits. M4 has many acceptable phrasings: the reasoning must distinguish the three concepts and show that B obtains the new value after the declared synchronization, not that all backing levels must be immediately updated.

### Mastery rubric and remediation

| Competency | Evidence required for score 2 | Status |
|---|---|---|
| Policy concepts | Correct independent explanation of WT/WB and WA/NWA, including separate decisions | Not assessed |
| WB ledger | All seven M1 rows accurate, dirty states, values, victims and traffic | Not assessed |
| WT ledger | All six M2 rows accurate, values, victims and traffic | Not assessed |
| Coherence and ordering | Plain-language distinct explanations of write policy, coherence and memory ordering; synchronized example | Not assessed |
| Engineering reasoning | Correct durability distinction and limitations; independent verification, fresh variation if needed | Not assessed |
| Safety and evidence | No unauthorized operations; honest original attempt, operational record and correction | Not assessed |

The original roadmap requires two correct write ledgers and three distinct plain-language explanations. Use the established scale 0 = not yet demonstrated; 1 = guided or incomplete independent evidence; 2 = independently correct with explanation and verification. No score is prefilled. For an error, identify its first affected state, explain the faulty rule, redo a fresh equivalent trace and retain original and corrected evidence. Do not average away a failed core competency. The safety and evidence-integrity vetoes, assessed project and final module check remain separate.

## 18. Summary and next-lesson handoff

A cache store requires decisions about propagation and allocation. WT sends the store downstream; WB defers propagation and tracks dirty lines. WA fetches a missing block; NWA forwards a missing store without installing it in the stated model. A clean eviction has no writeback in W; a dirty eviction preserves the old block using its old address. A miss is not a guarantee of a valid eviction. Count fill bytes and write bytes separately, disclose pending dirty state and compare identical configurations. Coherence coordinates shared copies, consistency constrains allowed observations, synchronization establishes the required program-level relationships, and durability concerns survival under a failure contract.

Record your two independent ledgers and conceptual explanations in `learning-notes.md`. Next scheduled file: `10-memory-latency-versus-bandwidth.md`. It develops latency, bandwidth, transfer duration and average memory access time under stated assumptions. Do not convert W's traffic volume into actual time or performance without a timing model. Do not proceed to the next lesson until instructed and ready.
